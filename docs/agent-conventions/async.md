# Async — Queues, Jobs, Events, Listeners, Observers

Background processing and event-driven side effects.

Loaded when working on Jobs, Events, Listeners, or Observers. Called from `agent-instructions.md` routing table.

---

## Jobs

- Place in `app/Jobs/`.
- Implement `ShouldQueue` for async processing.
- Use `ShouldBeUnique` when same entity must not be processed concurrently.
- Configure `$tries = 3`, `$backoff = [30, 60, 120]`, `$timeout = 60` by default.
- Implement `failed(Throwable $e): void` for graceful failure.
- **Jobs are thin wrappers** — delegate work to an Action.
- Use **Job Middleware** for cross-cutting concerns (`WithoutOverlapping`, `RateLimited`).
- Log job start/completion with correlation ID for tracing.

### Job pattern

```php
final class ProcessPaymentJob implements ShouldQueue, ShouldBeUnique
{
    use Queueable;

    public int $tries = 3;
    public array $backoff = [30, 60, 120];
    public int $timeout = 60;

    public function __construct(public readonly Order $order) {}

    public function handle(ProcessPaymentAction $action): void
    {
        $action->execute($this->order);
    }

    public function failed(Throwable $exception): void
    {
        Log::error('Payment processing failed', [
            'order_id' => $this->order->id,
            'error' => $exception->getMessage(),
        ]);
    }

    public function uniqueId(): string
    {
        return (string) $this->order->id;
    }

    public function middleware(): array
    {
        return [new WithoutOverlapping($this->uniqueId())];
    }
}
```

### Job chaining vs batching

```php
// Sequential dependent steps
Bus::chain([
    new GenerateInvoiceJob($order),
    new SendInvoiceEmailJob($order),
    new ScheduleFollowUpJob($order),
])->dispatch();

// Parallel independent steps with completion callback
Bus::batch([
    new ResizeImageJob($image, '256'),
    new ResizeImageJob($image, '512'),
    new ResizeImageJob($image, '1024'),
])
    ->then(fn ($batch) => Notification::send($user, new ImagesReadyNotification()))
    ->dispatch();
```

---

## Events

- Place in `app/Events/`.
- Naming: **past tense** (`UserRegistered`, `OrderCancelled`, `PaymentReceived`).
- Use Events for **decoupling** — multiple listeners can react.
- Events are data carriers; keep them small (readonly props).

```php
final class OrderPlaced
{
    public function __construct(public readonly Order $order) {}
}
```

---

## Listeners

- Place in `app/Listeners/`.
- Naming: verb + noun (`SendWelcomeEmail`, `LogOrderCreation`).
- **One responsibility per Listener** — if two things happen on the same event, write two listeners.
- Implement `ShouldQueue` for I/O-heavy work.
- Delegate non-trivial work to Actions.

```php
final class SendWelcomeEmail implements ShouldQueue
{
    public function __construct(private readonly Mailer $mailer) {}

    public function handle(UserRegistered $event): void
    {
        $this->mailer->to($event->user)->send(new WelcomeMail($event->user));
    }
}
```

---

## Observers

- Place in `app/Observers/`.
- Tied to **one model**, reacts to Eloquent lifecycle events.
- Register via `#[ObservedBy]` attribute (Laravel 11+).
- **Never** put business logic in Observers — delegate to Actions.

```php
#[ObservedBy(OrderObserver::class)]
final class Order extends Model { /* ... */ }

final class OrderObserver
{
    public function __construct(
        private readonly GenerateOrderNumberAction $generateOrderNumber,
        private readonly NotifyOrderPlacedAction $notifyOrderPlaced,
    ) {}

    public function creating(Order $order): void
    {
        $order->number ??= $this->generateOrderNumber->execute();
    }

    public function created(Order $order): void
    {
        $this->notifyOrderPlaced->execute($order);
    }
}
```

---

## Decision Quick Table

| Need | Use |
|---|---|
| React to model `saved` / `deleted` | Observer → Action |
| React to "user registered" from anywhere | Event + Listener(s) |
| Send email after operation | Event + queued Listener |
| Background-process a large file | Job (delegates to Action) |
| Multi-step parallel work with completion | Job Batch |
| Multi-step sequential dependent work | Job Chain |

---

## Anti-Patterns

- ❌ **Fat Job** — full logic inside `handle()` instead of delegating to an Action.
- ❌ **Business logic in Observers** — delegate to Actions.
- ❌ **Listener with multiple responsibilities** — split into two listeners.
- ❌ **Synchronous I/O** (mail, HTTP) in `handle()` of a non-queued Listener.
- ❌ **No `failed()` method** on Jobs that touch external systems.
- ❌ **Unbounded retries** — always set `$tries` and `$backoff`.
- ❌ **No `uniqueId()`** when concurrent execution would corrupt state.
- ❌ **Logging sensitive data** in failure handlers.
