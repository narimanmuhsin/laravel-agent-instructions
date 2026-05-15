# Dates & Money

Time zones, immutability, monetary values, decimal precision.

Loaded when working with timestamps or monetary amounts. Called from `agent-instructions.md` routing table.

---

## Date / Time Policy

### 1. Store UTC

- DB columns store **UTC** always. Never store local times.
- `app.timezone` config: **`UTC`**.
- Migrations: `$table->timestamp('created_at')` — UTC by default.

### 2. Convert at boundaries

- **Input**: accept ISO 8601 from clients (`2026-05-15T13:45:00+03:00`). Cast to UTC for storage.
- **Output**: serialize as ISO 8601 with offset (`$date->toIso8601String()`).
- **Display**: convert to user's timezone (`$user->timezone`) only in the view/Resource layer.

### 3. Use `CarbonImmutable`

Always prefer `CarbonImmutable` over `Carbon`. Mutable date objects cause subtle bugs.

```php
protected $casts = [
    'created_at' => 'immutable_datetime',
    'placed_at' => 'immutable_datetime',
    'expires_at' => 'immutable_datetime',
];

// Date-only fields
protected $casts = [
    'birth_date' => 'immutable_date',
];
```

### 4. Type hints

Always type-hint as `CarbonImmutable`, not `DateTimeInterface` or `Carbon`:

```php
public function __construct(
    public readonly CarbonImmutable $occurredAt,
) {}
```

### 5. Now

Use **`now()`** in Laravel code or **`CarbonImmutable::now()`** in libraries. Both return immutable instances when `Date::use(CarbonImmutable::class)` is set in `AppServiceProvider`:

```php
// AppServiceProvider::register()
Date::use(CarbonImmutable::class);
```

### 6. Date Math

- Use Carbon's fluent API: `now()->addDays(7)`, `$date->subMonths(3)`.
- For business-day math, use a dedicated package or a Service.
- Be explicit about boundaries: `startOfDay()`, `endOfMonth()`.

### 7. Time Zones in Schedules

See `console-scheduler.md`. Always specify timezone for human-meaningful schedules:

```php
Schedule::command('reports:generate')
    ->dailyAt('06:00')
    ->timezone('America/New_York');
```

### 8. User Time Zones

- Store `users.timezone` as IANA name (`'America/New_York'`).
- Validate on input against `DateTimeZone::listIdentifiers()`.
- Apply at display time only.

---

## Money Policy

Never use **float** for money. Floats lose precision and accumulate error.

### Pick one and use it consistently

| Approach | When |
|---|---|
| **Integer minor units** (cents) | Simple apps, single currency, fast |
| **`decimal:2` cast** | Multi-currency display, simple Laravel apps |
| **`brick/money`** | Multi-currency arithmetic, FX, rounding rules |

### Option A — Integer minor units (recommended for simple cases)

Store as `bigInteger`. `100` = 1 USD. Convert at display:

```php
Schema::create('orders', function (Blueprint $table) {
    $table->bigInteger('total_minor');  // 12500 = $125.00
    $table->string('currency', 3);       // ISO 4217: USD, EUR, GBP
});
```

```php
final readonly class Money
{
    public function __construct(
        public int $minor,
        public string $currency,
    ) {}

    public function asDecimal(): float
    {
        return $this->minor / 100;
    }

    public function format(string $locale = 'en_US'): string
    {
        $fmt = new NumberFormatter($locale, NumberFormatter::CURRENCY);
        return $fmt->formatCurrency($this->asDecimal(), $this->currency);
    }
}
```

### Option B — `decimal:2` cast

```php
protected $casts = [
    'total' => 'decimal:2',
    'tax' => 'decimal:4',
];
```

DB column: `$table->decimal('total', 10, 2)` (precision 10, scale 2).

### Option C — `brick/money`

```php
use Brick\Money\Money;

$total = Money::of('125.00', 'USD');
$total->plus(Money::of('25.00', 'USD')); // exact arithmetic
```

Best for: tax/shipping calculation, currency conversion, complex rounding.

---

## Currency

- Always store the **currency code** alongside the amount (`USD`, `EUR`).
- Use **ISO 4217** 3-letter codes — never symbols (`$`, `€`).
- Validate currency input against a supported list (config).

```php
'currency' => ['required', 'string', 'size:3', 'in:USD,EUR,GBP'],
```

---

## Rounding

Be **explicit** about rounding mode. Different domains require different rules:

- **Tax**: usually round half-up at the line item.
- **Display**: round to 2 decimals, half-up.
- **FX conversion**: round-half-even (banker's rounding).

```php
$total = round($amount, 2, PHP_ROUND_HALF_UP);
```

When using `brick/money`:

```php
$converted = $money->convertedTo('EUR', '0.92', RoundingMode::HALF_EVEN);
```

---

## Anti-Patterns

### Dates

- ❌ Storing local times in the DB.
- ❌ Using `Carbon` (mutable) instead of `CarbonImmutable`.
- ❌ Converting timezone in the controller instead of the view/Resource.
- ❌ Comparing `Carbon` instances across timezones without normalizing.
- ❌ Hardcoded `+03:00` offsets — use IANA names.
- ❌ `date('Y-m-d')` instead of `now()->toDateString()`.
- ❌ Schedules without explicit timezone for human-meaningful times.

### Money

- ❌ Using **float** to store money.
- ❌ Storing amount without currency.
- ❌ Currency stored as symbol (`$`) instead of code (`USD`).
- ❌ Mixing integer-minor-units and decimal storage in the same app.
- ❌ Implicit rounding (default behavior may not match domain rules).
- ❌ Computing taxes / discounts on display values — compute on stored canonical units.
- ❌ Concatenating currency symbol manually — use `NumberFormatter`.
