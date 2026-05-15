# Webhooks

Inbound and outbound webhook patterns: signature verification, idempotency, replay protection, retry.

Loaded when receiving or sending webhooks. Called from `agent-instructions.md` routing table.

---

## Inbound Webhooks (we receive)

### Pipeline

```
HTTP request → [verify signature] → [idempotency check] → [respond 200 fast] → [queued processing]
```

The controller's job is to **verify and acknowledge**, not to process. Processing happens in a Job.

```php
final class StripeWebhookController extends Controller
{
    public function __invoke(
        Request $request,
        StripeSignatureVerifier $verifier,
        StoreWebhookEventAction $storeEvent,
    ): Response {
        $payload = $request->getContent();
        $signature = $request->header('Stripe-Signature') ?? '';

        if (! $verifier->verify($payload, $signature)) {
            abort(401, 'Invalid signature');
        }

        $event = $storeEvent->execute(
            provider: 'stripe',
            payload: $payload,
            externalId: $request->json('id'),
        );

        ProcessStripeWebhookJob::dispatch($event);

        return response()->noContent(); // 204
    }
}
```

---

### 1. Signature Verification

Always verify cryptographic signatures **before** doing anything else.

```php
final readonly class StripeSignatureVerifier
{
    public function __construct(
        private string $secret,
    ) {}

    public function verify(string $payload, string $signature): bool
    {
        $expected = hash_hmac('sha256', $payload, $this->secret);

        return hash_equals($expected, $signature);
    }
}
```

- Use **`hash_equals`** for timing-safe comparison.
- Compare against the **raw body**, not Laravel's parsed input.
- Reject if header missing or empty.

---

### 2. Idempotency

Webhook providers retry on failure. The same event may arrive multiple times.

- Store every received event in a `webhook_events` table with `(provider, external_id)` unique index.
- Skip processing if already seen.

```php
final readonly class StoreWebhookEventAction
{
    public function execute(string $provider, string $payload, string $externalId): WebhookEvent
    {
        return WebhookEvent::firstOrCreate(
            ['provider' => $provider, 'external_id' => $externalId],
            ['payload' => $payload, 'received_at' => now()],
        );
    }
}
```

The Job then checks `$event->processed_at` before processing.

---

### 3. Replay Protection

Reject events older than a threshold (e.g., 5 minutes) when the provider includes a timestamp:

```php
$timestamp = $this->extractTimestamp($signature);

if (now()->diffInMinutes($timestamp) > 5) {
    abort(401, 'Stale request');
}
```

---

### 4. Fast Response

Return `204 No Content` (or `200 OK`) within **< 500ms**. Provider retry windows are tight.

- **Never** call external APIs or heavy DB writes in the controller.
- Defer all real work to a queued Job.

---

### 5. Processing Job

```php
final class ProcessStripeWebhookJob implements ShouldQueue
{
    use Queueable;

    public int $tries = 5;
    public array $backoff = [60, 300, 900, 1800, 3600];

    public function __construct(public readonly WebhookEvent $event) {}

    public function handle(StripeWebhookHandler $handler): void
    {
        if ($this->event->processed_at !== null) {
            return; // Already processed (idempotent retry).
        }

        $handler->handle($this->event);

        $this->event->update(['processed_at' => now()]);
    }
}
```

---

## Outbound Webhooks (we send)

### Pipeline

```
Domain event → queue WebhookDelivery → POST with signature → retry on failure
```

### Structure

```php
final readonly class SendWebhookAction
{
    public function __construct(
        private Http $http,
        private WebhookSignatureSigner $signer,
    ) {}

    public function execute(WebhookEndpoint $endpoint, array $payload): WebhookDelivery
    {
        $body = json_encode($payload, JSON_THROW_ON_ERROR);
        $signature = $this->signer->sign($body, $endpoint->secret);

        $response = $this->http
            ->withHeaders([
                'X-Webhook-Signature' => $signature,
                'X-Webhook-Timestamp' => (string) now()->timestamp,
                'X-Webhook-Id' => Str::uuid()->toString(),
            ])
            ->timeout(10)
            ->retry(3, 500)
            ->post($endpoint->url, $payload);

        return WebhookDelivery::create([
            'endpoint_id' => $endpoint->id,
            'status_code' => $response->status(),
            'attempted_at' => now(),
            'succeeded' => $response->successful(),
        ]);
    }
}
```

### Send rules

- Always sign outbound payloads (HMAC-SHA256).
- Include `X-Webhook-Id` for consumer idempotency.
- Include `X-Webhook-Timestamp` for replay protection.
- Bounded timeout (10s default).
- Retry with exponential backoff on `5xx` / network failures, **not** on `4xx`.
- Log every delivery (status, latency).
- Dead-letter after N failures; surface in admin UI.

---

## Database Schema (suggestion)

```php
// webhook_events (inbound)
Schema::create('webhook_events', function (Blueprint $table) {
    $table->id();
    $table->string('provider');
    $table->string('external_id');
    $table->jsonb('payload');
    $table->timestamp('received_at');
    $table->timestamp('processed_at')->nullable();
    $table->timestamps();

    $table->unique(['provider', 'external_id']);
    $table->index('processed_at');
});

// webhook_deliveries (outbound)
Schema::create('webhook_deliveries', function (Blueprint $table) {
    $table->id();
    $table->foreignId('endpoint_id')->constrained('webhook_endpoints');
    $table->jsonb('payload');
    $table->integer('status_code')->nullable();
    $table->boolean('succeeded')->default(false);
    $table->integer('attempt')->default(1);
    $table->timestamp('attempted_at');
    $table->timestamps();
});
```

---

## Anti-Patterns

- ❌ Processing the webhook in the controller — always queue.
- ❌ Skipping signature verification.
- ❌ Comparing signatures with `===` (timing attack) — use `hash_equals`.
- ❌ Verifying signatures against Laravel's parsed body (modifications break HMAC).
- ❌ No idempotency check — duplicate processing.
- ❌ Returning `200` immediately without recording the event (lost on retry).
- ❌ Synchronous outbound webhooks blocking user requests.
- ❌ Sending outbound webhooks without retries.
- ❌ Retrying on `4xx` (consumer rejection is permanent).
- ❌ Logging full webhook payloads with secrets / PII unredacted.
