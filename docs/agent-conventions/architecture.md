# Architecture & Responsibility Boundaries

Single Responsibility is enforced by **layer**. Each layer has exactly one job.

---

## Decision Tree (canonical)

```
Is it HTTP-shaped? (routing, validation, response shaping)
├── Yes → Controller / Form Request / Resource / Middleware
└── No
    Single atomic business operation?
    ├── Yes → Action
    └── No
        Orchestrates multiple Actions / external systems?
        ├── Yes → Service
        └── No
            Side effect of a model lifecycle?
            ├── Yes → Observer → delegates to Action
            └── No
                Async / slow / retryable?
                ├── Yes → Job (delegates to Action)
                └── No
                    Domain event others react to?
                    ├── Yes → Event + Listener(s)
                    └── No → Support helper or model method
```

**Rule of thumb**: If the code can be described as *"do X"*, it's an **Action**. If it's *"manage the lifecycle of X"*, it's a **Service**.

---

## Action — one verb, one method

An atomic business operation. Idempotent where possible.

- Naming: verb + noun + `Action` (`CreateOrderAction`, `CancelSubscriptionAction`).
- Exposes exactly **one public method**: `execute()`, `handle()`, or `__invoke()`.
- Receives a DTO (or primitives) + the acting `User`; returns a domain object or DTO.
- Owns a `DB::transaction()` boundary if multi-step.
- Composes **other Actions** — never composes Services.
- Side effects (events, notifications) dispatched at the end.

```php
final readonly class CreateOrderAction
{
    public function __construct(
        private CreateOrderItemsAction $createOrderItemsAction,
        private PaymentGateway $payment,
    ) {}

    public function execute(OrderData $data, User $user): Order
    {
        return DB::transaction(function () use ($data, $user) {
            $order = Order::create([
                'user_id' => $user->id,
                'total' => $data->total,
                'status' => OrderStatus::Pending(),
            ]);

            $this->createOrderItemsAction->execute($order, $data->items);
            $this->payment->charge($order);

            event(new OrderPlaced($order));

            return $order;
        });
    }
}
```

---

## Service — orchestrator

Coordinates Actions and external systems for one **bounded context**.

- Naming: noun + `Service` (`OrderService`, `PaymentService`, `NotificationService`).
- May expose several public methods — all related to one bounded context.
- Calls Actions, dispatches Events/Jobs, talks to external APIs.
- Stateless; safe to register as `singleton`.
- Holds no request-scoped state.

```php
final readonly class UserService
{
    public function __construct(
        private CreateUserAction $createUserAction,
        private SendWelcomeEmailAction $sendWelcomeEmailAction,
    ) {}

    public function register(UserData $data): User
    {
        $user = $this->createUserAction->execute($data);
        $this->sendWelcomeEmailAction->execute($user);

        return $user;
    }

    public function suspend(User $user, string $reason): void
    {
        $user->update(['status' => UserStatus::Suspended(), 'suspended_reason' => $reason]);

        event(new UserSuspended($user, $reason));
    }
}
```

---

## Job — async wrapper around an Action

- Implements `ShouldQueue`.
- `handle()` injects the Action and delegates.
- Configures `$tries`, `$backoff`, `$timeout`.
- Use `ShouldBeUnique` when the same entity must not be processed concurrently.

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

    public function uniqueId(): string
    {
        return (string) $this->order->id;
    }
}
```

Full details: `async.md`

---

## Observer — model lifecycle hook

- Tied to **one model**.
- Reacts to Eloquent events: `creating`, `created`, `updating`, `updated`, `deleting`, `deleted`, `restored`, `forceDeleted`.
- **Never** contains business logic — delegates to Actions.
- Registered via `#[ObservedBy(...)]` attribute (Laravel 11+).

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

## Listener — domain event reactor

- Reacts to a domain Event that may originate anywhere in the app.
- Implements `ShouldQueue` if it performs I/O.
- **One responsibility** per Listener — if you need two things on the same event, write two listeners.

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

## Decision Quick Table

| Need | Use |
|---|---|
| React to model `saved`/`deleted` | Observer → Action |
| React to "user registered" from anywhere | Event + Listener(s) |
| Send email after operation | Event + queued Listener |
| Background-process a large file | Job (dispatched, delegates to Action) |
| Atomic business operation | Action |
| Coordinate across a bounded context | Service |

---

## Anti-Patterns

- ❌ **God controller**: business logic inside controller methods.
- ❌ **`UserService` with 30 methods** — split by sub-domain or break into Actions.
- ❌ **Action that calls a Service** — invert; Service composes Actions.
- ❌ **Observer with 50 lines of business logic** — move to Action; Observer just calls it.
- ❌ **Cyclic dependencies**: Service A → Service B → Service A.
- ❌ **Service locator** in business code: `app('OrderService')` inside an Action.
- ❌ **Static facades inside Actions/Services** when the dependency could be injected.
- ❌ **Fat Job** containing the full logic — make Jobs thin wrappers.
- ❌ **Reusing Form Requests** across endpoints with different rules.
