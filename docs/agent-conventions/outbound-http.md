# Outbound HTTP

Laravel HTTP client — timeouts, retries, circuit breaking, logging, mocking.

Loaded when integrating third-party APIs or sending HTTP requests. Called from `agent-instructions.md` routing table.

---

## Core Rules

1. **Always set a timeout.** Default `30s` is too long. Pick a value matching the SLA.
2. **Always retry** on transient failures (5xx, network). **Never** retry on `4xx`.
3. **Always log** the request + response status + latency.
4. **Always mock** in tests — never hit real APIs.
5. **Always wrap** third-party calls behind an injectable client class — never call `Http::` directly from business code.

---

## Basic Usage

```php
$response = Http::timeout(10)
    ->connectTimeout(3)
    ->retry(3, 500, throw: false)
    ->withHeaders(['Accept' => 'application/json'])
    ->post('https://api.example.com/v1/widgets', $payload);

if ($response->failed()) {
    throw new ExternalServiceException('widget API failed', previous: $response->toException());
}

return $response->json();
```

### Timeouts

| Setting | Default | Recommended |
|---|---|---|
| `connectTimeout` | 10s | **3s** |
| `timeout` (total) | 30s | **10s** (interactive), **30s** (batch) |

```php
Http::timeout(10)->connectTimeout(3)->get($url);
```

### Retries

Exponential-ish backoff in milliseconds:

```php
Http::retry(times: 3, sleepMilliseconds: 500, when: function ($exception, $request) {
    return $exception instanceof ConnectionException
        || $exception->response?->status() >= 500;
})->get($url);
```

Rules:
- Retry **3 times** by default.
- Backoff: `500ms`, `1000ms`, `2000ms` (or use `fn ($attempt) => 1000 * $attempt`).
- Retry on: connection errors, `5xx`, `408`, `429` (with backoff per `Retry-After`).
- **Don't retry** on `4xx` other than `408`/`429` — those are client errors and won't recover.
- Always honor `Retry-After` header on `429`/`503`.

---

## Wrap in an Injectable Client

Never call `Http::` directly from Actions/Services. Wrap each third-party API in a typed client.

```php
final readonly class StripeClient
{
    public function __construct(
        private string $apiKey,
        private string $baseUrl,
    ) {}

    public function createCharge(array $payload): array
    {
        $response = $this->http()->post('/v1/charges', $payload);

        if ($response->failed()) {
            throw $this->mapError($response);
        }

        return $response->json();
    }

    private function http(): PendingRequest
    {
        return Http::baseUrl($this->baseUrl)
            ->withToken($this->apiKey)
            ->acceptJson()
            ->asForm()
            ->timeout(10)
            ->connectTimeout(3)
            ->retry(3, 500, when: $this->shouldRetry(...))
            ->withMiddleware($this->loggingMiddleware());
    }

    private function shouldRetry(Throwable $e): bool
    {
        return $e instanceof ConnectionException
            || ($e instanceof RequestException && $e->response->status() >= 500);
    }

    private function mapError(Response $response): Throwable
    {
        return match (true) {
            $response->status() === 401 => new StripeUnauthorizedException(),
            $response->status() === 402 => new StripePaymentRequiredException($response->json()),
            $response->status() === 429 => new StripeRateLimitedException(),
            default => new StripeApiException($response->status(), $response->body()),
        };
    }
}
```

Bind in a Service Provider:

```php
$this->app->singleton(StripeClient::class, fn () => new StripeClient(
    apiKey: config('payments.gateways.stripe.secret'),
    baseUrl: config('payments.gateways.stripe.base_url'),
));
```

Inject in Actions/Services:

```php
public function __construct(private readonly StripeClient $stripe) {}
```

---

## Authentication Headers

```php
Http::withToken($apiKey)                       // Bearer
Http::withBasicAuth($user, $password)
Http::withHeaders(['X-API-Key' => $apiKey])
Http::withDigestAuth($user, $password)
```

- Inject the key from **config**, never `env()` directly.
- Never log auth headers — see *Logging* below.

---

## Logging

Log every outbound request with: URL, method, status, latency, request ID.
**Never** log bodies that may contain secrets / PII.

```php
final readonly class HttpLogger
{
    public function __invoke(callable $handler): callable
    {
        return function (RequestInterface $request, array $options) use ($handler) {
            $start = microtime(true);

            return $handler($request, $options)->then(
                function (ResponseInterface $response) use ($request, $start) {
                    Log::channel('outbound_http')->info('HTTP request', [
                        'method' => $request->getMethod(),
                        'host' => $request->getUri()->getHost(),
                        'path' => $request->getUri()->getPath(),
                        'status' => $response->getStatusCode(),
                        'latency_ms' => (int) ((microtime(true) - $start) * 1000),
                    ]);
                    return $response;
                },
            );
        };
    }
}
```

---

## Circuit Breaker

For unreliable third parties, wrap calls in a circuit breaker. After N consecutive failures, **short-circuit** for a cooldown period (fail fast, don't pile up retries).

Use `ackintosh/ganesha` or roll a simple version with Redis:

```php
final readonly class CircuitBreaker
{
    public function __construct(
        private string $service,
        private int $threshold = 5,
        private int $cooldownSeconds = 60,
    ) {}

    public function call(callable $fn): mixed
    {
        if ($this->isOpen()) {
            throw new CircuitOpenException($this->service);
        }

        try {
            $result = $fn();
            $this->recordSuccess();
            return $result;
        } catch (Throwable $e) {
            $this->recordFailure();
            throw $e;
        }
    }

    private function isOpen(): bool
    {
        return Cache::get("circuit:{$this->service}:open") === true;
    }

    private function recordFailure(): void
    {
        $failures = Cache::increment("circuit:{$this->service}:failures");

        if ($failures >= $this->threshold) {
            Cache::put("circuit:{$this->service}:open", true, $this->cooldownSeconds);
        }
    }

    private function recordSuccess(): void
    {
        Cache::forget("circuit:{$this->service}:failures");
    }
}
```

Apply only to **truly external** dependencies — not internal services or Laravel's queue.

---

## Idempotency for Outbound Mutations

When calling an external API to **create** a resource (charge, order, refund), include an idempotency key so retries don't double-charge:

```php
$response = Http::withHeaders([
    'Idempotency-Key' => (string) Str::uuid(),
])->post($url, $payload);
```

- Generate the key **once** per business operation (store in DB if needed for retry on a queued Job).
- Most modern APIs (Stripe, Square, Shopify) support `Idempotency-Key`.

---

## Pooled / Concurrent Requests

For fan-out reads:

```php
$responses = Http::pool(fn (Pool $pool) => [
    $pool->as('users')->get('https://api.example.com/users'),
    $pool->as('orders')->get('https://api.example.com/orders'),
    $pool->as('products')->get('https://api.example.com/products'),
]);

$users = $responses['users']->json();
```

Use sparingly — concurrent calls can DoS the third party. Respect their rate limits.

---

## Testing — Always Mock

```php
beforeEach(function () {
    Http::preventStrayRequests();  // fail if any unmocked HTTP call happens
});

it('charges via Stripe', function () {
    Http::fake([
        'api.stripe.com/v1/charges' => Http::response(['id' => 'ch_123', 'status' => 'succeeded'], 200),
    ]);

    $charge = app(StripeClient::class)->createCharge([...]);

    expect($charge['id'])->toBe('ch_123');

    Http::assertSent(fn (Request $req) =>
        $req->url() === 'https://api.stripe.com/v1/charges'
        && $req->method() === 'POST'
        && $req['amount'] === 2500
    );
});

it('handles 5xx with retry', function () {
    Http::fakeSequence()
        ->push('error', 500)
        ->push('error', 500)
        ->push(['ok' => true], 200);

    $result = app(StripeClient::class)->createCharge([...]);

    expect($result['ok'])->toBeTrue();
});
```

---

## Health Check / Status

For critical providers, expose an internal health check:

```php
final class StripeHealthCheck
{
    public function __construct(private StripeClient $client) {}

    public function isHealthy(): bool
    {
        try {
            $this->client->ping(); // GET /v1/account or similar
            return true;
        } catch (Throwable) {
            return false;
        }
    }
}
```

Run via scheduled command; alert on consecutive failures.

---

## Anti-Patterns

- ❌ Calling `Http::get()` / `Http::post()` directly from controllers/Actions.
- ❌ No timeout — request hangs forever, blocks queue worker.
- ❌ No retries on transient `5xx`.
- ❌ Retrying on `4xx` errors (won't recover).
- ❌ Ignoring `Retry-After` header on `429`.
- ❌ Logging auth headers / bearer tokens / request bodies with PII.
- ❌ Synchronous external API call in HTTP request — queue it.
- ❌ Hardcoded API keys / URLs — use config.
- ❌ Letting an external dependency take down your app — use circuit breaker.
- ❌ No idempotency key on retry-prone mutations (double-charge risk).
- ❌ Hitting real external APIs in tests.
- ❌ Catching `RequestException` and swallowing it (`catch (Exception $e) {}`).
- ❌ Trusting `$response->json()` to parse without checking `$response->successful()`.
