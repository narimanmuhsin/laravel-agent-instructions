# Observability

Error tracking, distributed tracing, request IDs, metrics.

Loaded when working on observability, error reporting, or production diagnostics. Called from `agent-instructions.md` routing table.

---

## The Three Pillars

| Pillar | What | Tools |
|---|---|---|
| **Logs** | What happened (text) | Monolog → Loki / CloudWatch / Datadog |
| **Metrics** | How much / how often (numbers) | Prometheus / StatsD / Pulse |
| **Traces** | Why (causal chain across services) | OpenTelemetry → Jaeger / Tempo / Honeycomb |

See `logging-config.md` for log conventions.

---

## Error Tracking — Sentry / Bugsnag

Install **`sentry/sentry-laravel`** (or Bugsnag).

### Setup

```php
// config/sentry.php (excerpt)
return [
    'dsn' => env('SENTRY_LARAVEL_DSN'),
    'traces_sample_rate' => (float) env('SENTRY_TRACES_SAMPLE_RATE', 0.1),
    'profiles_sample_rate' => (float) env('SENTRY_PROFILES_SAMPLE_RATE', 0.1),
    'send_default_pii' => false,
    'before_send' => fn ($event) => /* scrub PII */ $event,
];
```

### Rules

- Set `send_default_pii = false`.
- Add a `before_send` hook to **scrub PII** from event payloads.
- Capture user ID (not email) for correlation.
- Sample traces in production (10–20% is typical).
- Set release version on every deploy:

```bash
php artisan sentry:publish
SENTRY_RELEASE=$(git rev-parse --short HEAD)
```

### What to capture

- Uncaught exceptions (auto).
- Custom domain exceptions on `report()`.
- Failed jobs (auto with sentry-laravel).
- Long requests (via traces).

### What NOT to capture

- Validation failures (`ValidationException`).
- 404s (unless investigating an attack).
- Routine `AuthenticationException`.

Configure in `bootstrap/app.php`:

```php
->withExceptions(function (Exceptions $exceptions) {
    $exceptions->dontReport([
        ValidationException::class,
        AuthenticationException::class,
    ]);
});
```

---

## Request IDs

Tag every request with a unique correlation ID so logs/traces across services link.

```php
final class AssignRequestId
{
    public function handle(Request $request, Closure $next): mixed
    {
        $requestId = $request->header('X-Request-Id') ?? (string) Str::uuid();

        $request->attributes->set('request_id', $requestId);

        Log::shareContext(['request_id' => $requestId]);

        $response = $next($request);
        $response->headers->set('X-Request-Id', $requestId);

        return $response;
    }
}
```

Propagate to:
- **Logs** — included in every log line via `shareContext`.
- **Jobs** — pass into the job constructor; restore context in `handle`.
- **Outbound HTTP** — forward as `X-Request-Id` header.
- **Sentry** — set as a tag.

---

## OpenTelemetry (OTel)

Use `open-telemetry/opentelemetry-laravel` (or auto-instrumentation) for distributed tracing.

### What gets traced

- HTTP requests (entry span).
- DB queries.
- Outbound HTTP.
- Queue jobs.
- Cache operations.

### Manual spans for business operations

```php
use OpenTelemetry\API\Trace\TracerInterface;

final readonly class PlaceOrderAction
{
    public function __construct(private TracerInterface $tracer) {}

    public function execute(OrderData $data, User $user): Order
    {
        $span = $this->tracer->spanBuilder('order.place')->startSpan();

        try {
            $span->setAttribute('user.id', $user->id);
            $span->setAttribute('order.total', $data->total);

            // work...
            return $order;
        } catch (Throwable $e) {
            $span->recordException($e);
            throw $e;
        } finally {
            $span->end();
        }
    }
}
```

### Exporter

Configure to ship traces to your backend (Tempo, Jaeger, Honeycomb, Datadog, Grafana Cloud).

---

## Metrics

### Application metrics — Laravel Pulse

Use **Pulse** for production-friendly observability of:
- Slow queries
- Slow requests
- Failed jobs
- Cache hit rate
- Server load

```bash
php artisan pulse:install
```

### Custom counters / gauges — Prometheus

Use `promphp/prometheus_client_php`. Expose `/metrics` endpoint.

```php
$counter = $registry->getOrRegisterCounter('app', 'orders_placed_total', 'Orders placed');
$counter->inc(['currency' => $order->currency]);
```

Cardinality rule: **never** use unbounded values (user IDs, timestamps) as label values.

---

## Health Checks

Expose `/up` for load balancer / orchestrator:

```php
Route::get('/up', function () {
    return response()->json([
        'status' => 'ok',
        'version' => config('app.release'),
        'time' => now()->toIso8601String(),
    ]);
});
```

For deeper checks (DB, cache, queue), add `/health/ready` — but keep it fast (< 100ms).

---

## What to Monitor (SLOs)

| Signal | Typical target |
|---|---|
| Request latency p95 | < 300ms |
| Request latency p99 | < 1s |
| Error rate | < 0.1% |
| Job success rate | > 99.5% |
| Queue wait time | < 30s |
| DB connection saturation | < 70% |

Alert on **deviation from baseline**, not on every error.

---

## Anti-Patterns

- ❌ Sending PII / passwords to Sentry (configure `before_send` scrubbing).
- ❌ 100% trace sampling in production (cost + noise).
- ❌ No release tagging — can't correlate errors to deploys.
- ❌ Logging without a `request_id` — can't follow a request across services.
- ❌ Capturing every exception (including expected `ValidationException`).
- ❌ Manual span creation around every method — let auto-instrumentation handle it.
- ❌ Unbounded Prometheus label cardinality (`user_id`, `order_id` as labels).
- ❌ `/up` doing expensive checks (DB, external HTTP) — keep it cheap.
- ❌ Alerting on individual errors instead of error rates.
- ❌ Logging the full request body without sanitization.
