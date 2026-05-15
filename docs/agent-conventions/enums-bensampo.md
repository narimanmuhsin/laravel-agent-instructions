# Enums — `bensampo/laravel-enum`

This project uses **`bensampo/laravel-enum`** for all enums. **Do not** use native PHP 8.1 `enum` syntax.

Loaded when defining or using enums. Called from `agent-instructions.md` routing table.

---

## Define an Enum

Generate: `php artisan make:enum OrderStatus`

```php
use BenSampo\Enum\Enum;
use BenSampo\Enum\Contracts\LocalizedEnum;

/**
 * @method static self Pending()
 * @method static self Processing()
 * @method static self Completed()
 * @method static self Cancelled()
 */
final class OrderStatus extends Enum implements LocalizedEnum
{
    public const Pending = 'pending';
    public const Processing = 'processing';
    public const Completed = 'completed';
    public const Cancelled = 'cancelled';

    public static function getDescription(mixed $value): string
    {
        return match ($value) {
            self::Pending => 'Pending',
            self::Processing => 'Processing',
            self::Completed => 'Completed',
            self::Cancelled => 'Cancelled',
            default => parent::getDescription($value),
        };
    }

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

---

## API Cheat-Sheet

| Operation | Syntax |
|---|---|
| Instantiate | `OrderStatus::Pending()` (with parentheses) |
| Get value | `$status->value` |
| Get key | `$status->key` |
| Get description | `$status->description` |
| Compare | `$status->is(OrderStatus::Pending)` or `$status->in([...])` |
| From value | `OrderStatus::fromValue('pending')` |
| All values | `OrderStatus::getValues()` |
| All keys | `OrderStatus::getKeys()` |
| All instances | `OrderStatus::getInstances()` |
| For `<select>` | `OrderStatus::asSelectArray()` |

---

## Eloquent Cast

Add to the model's `$casts`:

```php
protected $casts = [
    'status' => OrderStatus::class,
];
```

Then:

```php
$order->status = OrderStatus::Pending();
$order->status->is(OrderStatus::Pending);  // true
$order->status->in([OrderStatus::Pending, OrderStatus::Processing]);  // true
```

For queries, the constant value works directly (DB stores the string):

```php
Order::where('status', OrderStatus::Pending)->get();
```

---

## Form Request Validation

Use the package's `EnumValue` / `EnumKey` rules:

```php
use BenSampo\Enum\Rules\EnumValue;

public function rules(): array
{
    return [
        'status' => ['required', new EnumValue(OrderStatus::class)],
    ];
}
```

---

## Localization

Place translations in `lang/{locale}/enums.php`:

```php
return [
    OrderStatus::class => [
        OrderStatus::Pending => 'Pending',
        OrderStatus::Processing => 'Processing',
        OrderStatus::Completed => 'Completed',
        OrderStatus::Cancelled => 'Cancelled',
    ],
];
```

Access via `$status->description` (routes through `LocalizedEnum`).

---

## Migrations with Enums

Default to **string** column for enum values, validated by the cast at the model layer:

```php
$table->string('status')->default(OrderStatus::Pending);
$table->index('status');
```

Avoid `enum` MySQL column type — it's hard to migrate.

---

## Anti-Patterns

- ❌ `OrderStatus::Pending` used **as an instance** — that's a constant string. Use `OrderStatus::Pending()`.
- ❌ Native `enum OrderStatus: string { case Pending = 'pending'; }` — wrong package style.
- ❌ Mixing native enums and `bensampo` enums in the same project.
- ❌ Comparing with `===` (compares object identity, not value) — use `->is()` or `->in()`.
- ❌ Hard-coding the string value in business code (`'pending'`) — use `OrderStatus::Pending`.
- ❌ Forgetting the `@method static self X()` PHPDoc — IDE autocompletion breaks without it.
