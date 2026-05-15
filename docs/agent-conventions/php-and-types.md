# PHP 8.4+ Types, Null Handling & SRP

Modern PHP type discipline + method-level Single Responsibility rules.

Loaded when working on PHP types, return types, null handling, exceptions, or method-level SRP. Called from `agent-instructions.md` routing table.

---

## PHP 8.4+ Required Practices

- **`declare(strict_types=1);`** as the first line of every PHP file.
- Mark classes **`final`** by default. Only omit when extension is the documented contract.
- Use **`readonly` properties** for immutability.
- Use **`readonly` classes** for DTOs, value objects, and stateless services.
- Use **Constructor Property Promotion** for all DI and value-object construction.
- Use **Union Types**, **Intersection Types**, and **`true`/`false`/`never`** for strict typing.
- Use **`static`** return type for fluent interfaces and named constructors.
- Use **First-class callable syntax**: `User::create(...)` instead of `fn ($x) => User::create($x)`.
- Use **Named Arguments** when calling functions with 3+ params or any boolean flag.
- Use **Nullsafe Operator (`?->`)** for optional chaining — but never to hide a bug.
- Use **Property Hooks** (PHP 8.4) for computed properties and inline validation.
- Use **Asymmetric Visibility** (PHP 8.4) — `public private(set)` — for read-only-from-outside properties.
- Prefer **`match`** over `switch` for value-returning branches.
- **Enums**: use `bensampo/laravel-enum`, not native PHP 8.1 enums. See `enums-bensampo.md`.

---

## Method-Level SRP & Readability (hard thresholds)

| Metric | Max | Why |
|---|---|---|
| Method length | **20 lines** (excluding signature/braces) | Forces extraction |
| Method parameters | **4** | Use DTO if more |
| Cyclomatic complexity | **8** | Branches × loops |
| Nesting depth | **3 levels** | Use guard clauses |
| Class public methods | **7** (controllers: 5) | Splits responsibilities |
| Class total lines | **250** | Suggests god-class |

---

## Guard Clauses & Early Returns

```php
// ❌ Nested, hard to scan
public function process(Order $order): Result
{
    if ($order->isValid()) {
        if ($order->user->hasFunds()) {
            if (! $order->isExpired()) {
                return $this->charge($order);
            }
        }
    }
    return Result::failure();
}

// ✅ Flat, intent-revealing
public function process(Order $order): Result
{
    if (! $order->isValid()) {
        return Result::failure('invalid_order');
    }

    if (! $order->user->hasFunds()) {
        return Result::failure('insufficient_funds');
    }

    if ($order->isExpired()) {
        return Result::failure('order_expired');
    }

    return $this->charge($order);
}
```

---

## Extract Intent into Named Helpers

If a boolean expression has 2+ operators, extract to a named method.

```php
// ❌
if ($user->is_active && ! $user->is_banned && $user->email_verified_at !== null) { ... }

// ✅
if ($user->canPerformActions()) { ... }
```

---

## One Level of Abstraction per Method

A method either **orchestrates** (calls other methods) or **executes** (low-level operations) — never both.

```php
// ❌ Mixed levels
public function createOrder(OrderData $data): Order
{
    $order = Order::create([...]);
    foreach ($data->items as $item) {
        $product = Product::find($item->productId);
        if ($product->stock < $item->qty) {
            throw new OutOfStockException();
        }
        $product->decrement('stock', $item->qty);
        OrderItem::create([...]);
    }
    Mail::to($order->user)->send(new OrderConfirmation($order));
    return $order;
}

// ✅ One level of abstraction
public function createOrder(OrderData $data): Order
{
    $order = $this->persistOrder($data);
    $this->reserveStockFor($order);
    $this->notifyCustomer($order);

    return $order;
}
```

---

## Return Types & Null Handling

Always declare return types. Use `void`, `never`, `static`, `self` where appropriate.

| Method intent | Return | Example |
|---|---|---|
| Lookup, may not exist | nullable | `findById(int $id): ?User` |
| Lookup, must exist (HTTP) | non-null + 404 | `getOrFail(int $id): User` |
| Mutation, single outcome | domain object | `create(UserData $d): User` |
| Mutation, multiple outcomes | Result/Enum | `register(...): RegistrationResult` |
| Side effect only | `void` | `notify(User $u): void` |
| Predicate | `bool` | `canEdit(User $u): bool` |
| Collection | `Collection<int, T>` | `listActive(): Collection` |

- Prefer **exceptions** over nullable returns for **exceptional** cases.
- Use **nullable returns** for "not found by lookup" cases (`findBy*` methods).
- Use **`firstOrFail` / `findOrFail`** in HTTP contexts (Laravel renders 404).
- Use **result/option objects** for operations with multiple non-exceptional outcomes.

---

## Never Silently Swallow Exceptions

```php
// ❌
try { $this->process(); } catch (Exception $e) {}

// ✅
try {
    $this->process();
} catch (PaymentDeclinedException $e) {
    Log::warning('Payment declined', ['reason' => $e->getMessage()]);
    throw $e;
}
```

If you truly need to ignore an exception, name it and document **why** in a comment.

---

## Anti-Patterns

- ❌ `class Foo {}` without `final` (unless explicitly meant for extension).
- ❌ Boolean parameters: `createUser($data, true, false)` → use named args or enums.
- ❌ `if ($x === null) { return null; } return $x->bar();` → use `$x?->bar()`.
- ❌ Returning `mixed` from public methods without good reason.
- ❌ Using `array` for structured data — use a DTO or value object.
- ❌ `if/elseif/elseif/elseif/else` chains on a single value — use `match` or polymorphism.
- ❌ Mutable global state, `static` mutable properties.
- ❌ Inheritance to share behavior — use traits or composition.
- ❌ Default-true booleans in constructors / methods — invert or use enums.
- ❌ Method longer than 20 lines — refactor.
- ❌ 5+ positional parameters — use a DTO.
