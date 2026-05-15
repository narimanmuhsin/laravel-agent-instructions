# Canonical Code Patterns

Reference implementations for every layer. Copy these shapes; adapt the contents.

Loaded when looking up canonical pattern examples. Called from `agent-instructions.md` routing table.

---

## Controller

```php
final class UserController extends Controller
{
    public function __construct(
        private readonly UserService $userService,
    ) {}

    public function store(StoreUserRequest $request): JsonResponse
    {
        $userData = UserData::from($request->validated());
        $user = $this->userService->register($userData);

        return UserResource::make($user)
            ->response()
            ->setStatusCode(Response::HTTP_CREATED);
    }
}
```

---

## Service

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
}
```

---

## Action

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

            return $order;
        });
    }
}
```

---

## DTO (spatie/laravel-data)

```php
final class UserData extends Data
{
    public function __construct(
        public readonly string $name,
        public readonly string $email,
        #[WithCast(DateTimeInterfaceCast::class)]
        public readonly ?CarbonImmutable $birthDate = null,
    ) {}
}
```

---

## Form Request

```php
final class StoreUserRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('create', User::class);
    }

    /** @return array<string, array<int, mixed>> */
    public function rules(): array
    {
        return [
            'name' => ['required', 'string', 'max:255'],
            'email' => ['required', 'email', 'unique:users,email'],
            'password' => ['required', 'string', 'min:8', 'confirmed', new StrongPassword()],
        ];
    }

    /** @return array<string, string> */
    public function messages(): array
    {
        return [
            'email.unique' => 'An account with this email already exists.',
        ];
    }
}
```

---

## API Resource

```php
final class UserResource extends JsonResource
{
    /** @return array<string, mixed> */
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'email' => $this->email,
            'created_at' => $this->created_at->toIso8601String(),
            'profile' => ProfileResource::make($this->whenLoaded('profile')),
        ];
    }
}
```

---

## Enum (bensampo/laravel-enum)

```php
use BenSampo\Enum\Enum;

/**
 * @method static self Pending()
 * @method static self Processing()
 * @method static self Completed()
 * @method static self Cancelled()
 */
final class OrderStatus extends Enum
{
    public const Pending = 'pending';
    public const Processing = 'processing';
    public const Completed = 'completed';
    public const Cancelled = 'cancelled';

    public function color(): string
    {
        return match ($this->value) {
            self::Pending => 'yellow',
            self::Processing => 'blue',
            self::Completed => 'green',
            self::Cancelled => 'red',
        };
    }

    public function isTerminal(): bool
    {
        return in_array($this->value, [self::Completed, self::Cancelled], true);
    }
}
```

See `enums-bensampo.md` for full usage.

---

## Job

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
}
```

---

## Custom Exception

```php
final class InsufficientBalanceException extends DomainException implements Renderable
{
    public function __construct(
        public readonly User $user,
        public readonly int $required,
        public readonly int $available,
    ) {
        parent::__construct("Insufficient balance: required {$required}, available {$available}");
    }

    public function render(Request $request): JsonResponse
    {
        return response()->json([
            'message' => 'Insufficient balance to complete this transaction.',
            'code' => 'INSUFFICIENT_BALANCE',
            'required' => $this->required,
            'available' => $this->available,
        ], Response::HTTP_PAYMENT_REQUIRED);
    }
}
```

---

## Observer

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

## Event

```php
final class OrderPlaced
{
    public function __construct(public readonly Order $order) {}
}
```

---

## Listener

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

## Custom Validation Rule

```php
final class ValidPhoneNumber implements ValidationRule
{
    public function validate(string $attribute, mixed $value, Closure $fail): void
    {
        if (! preg_match('/^\+?[1-9]\d{7,14}$/', (string) $value)) {
            $fail('The :attribute must be a valid phone number.');
        }
    }
}
```

---

## Policy

```php
final class OrderPolicy
{
    public function view(User $user, Order $order): bool
    {
        return $user->id === $order->user_id || $user->isAdmin();
    }

    public function update(User $user, Order $order): bool
    {
        return $user->id === $order->user_id && $order->isCancellable();
    }
}
```

---

## Repository (interface + implementation)

```php
interface OrderRepository
{
    public function findById(int $id): ?Order;
    public function listForUser(User $user, int $perPage = 15): LengthAwarePaginator;
}

final class EloquentOrderRepository implements OrderRepository
{
    public function findById(int $id): ?Order
    {
        return Order::with('items', 'user')->find($id);
    }

    public function listForUser(User $user, int $perPage = 15): LengthAwarePaginator
    {
        return Order::query()
            ->where('user_id', $user->id)
            ->latest()
            ->paginate($perPage);
    }
}
```
