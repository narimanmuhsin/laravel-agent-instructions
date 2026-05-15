# Database, Eloquent & Repositories

Models, migrations, queries, scopes, and when to use Repository / Query Objects.

Loaded when working on models, migrations, queries, or persistence. Called from `agent-instructions.md` routing table.

---

## Eloquent Models

- Use `$fillable` (**whitelist**). **Never** use `$guarded = []`.
- Always declare `protected $casts` for date, boolean, JSON, decimal, and enum columns.
- Use **accessors & mutators** via PHP 8.1+ `Attribute` syntax.
- **Avoid raw SQL** unless absolutely necessary. If raw, parameter-bind always.
- Use `DB::transaction()` for multi-statement writes.
- Prefer **`firstOrCreate` / `updateOrCreate`** over check-then-write idioms.
- Keep model files lean — under 250 lines. Extract heavy logic to Services/Actions.

### Model conventions

```php
final class Order extends Model
{
    use HasFactory;

    protected $fillable = [
        'user_id', 'total', 'status', 'placed_at',
    ];

    protected $casts = [
        'total' => 'decimal:2',
        'status' => OrderStatus::class, // bensampo/laravel-enum auto-casts
        'placed_at' => 'immutable_datetime',
        'metadata' => 'array',
    ];

    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }

    public function items(): HasMany
    {
        return $this->hasMany(OrderItem::class);
    }

    public function isCancellable(): bool
    {
        return $this->status->in([OrderStatus::Pending, OrderStatus::Processing]);
    }
}
```

---

## Migrations

- Always use migrations for schema changes; never edit prod schema manually.
- Include proper constraints: foreign keys, unique indexes, not-null where applicable.
- Default to **`bigIncrements`** IDs. Use ULIDs/UUIDs only when public-facing IDs leak ordering info.
- Always specify `onDelete` / `onUpdate` on foreign keys.
- Add **indexes** for: foreign keys, columns used in `WHERE`/`ORDER BY`, soft-delete columns.
- Reversible migrations: every `up()` has a matching `down()`.

### Migration naming

| Action | Pattern | Example |
|---|---|---|
| Create table | `create_{table}_table` | `create_users_table` |
| Add column | `add_{column}_to_{table}_table` | `add_email_to_users_table` |
| Drop column | `remove_{column}_from_{table}_table` | `remove_email_from_users_table` |
| Modify column | `modify_{column}_in_{table}_table` | `modify_email_in_users_table` |
| Add index | `add_index_to_{table}_table` | `add_index_to_users_table` |
| Pivot | `create_{a}_{b}_table` alphabetical, singular | `create_role_user_table` |

---

## Eloquent Scopes

- Use **local scopes** for reusable query constraints.
- Naming: `scopeActive`, `scopePublished`, `scopeForUser`.
- Use **global scopes** sparingly; prefer local for flexibility.
- Chain scopes: `User::active()->verified()->recent()->get()`.

```php
public function scopeActive(Builder $query): Builder
{
    return $query->where('status', UserStatus::Active);
}

public function scopeForUser(Builder $query, User $user): Builder
{
    return $query->where('user_id', $user->id);
}
```

### Conditional queries with `when()`

```php
$orders = Order::query()
    ->when($status, fn ($q, $status) => $q->where('status', $status))
    ->when($userId, fn ($q, $userId) => $q->where('user_id', $userId))
    ->latest()
    ->paginate();
```

---

## Repository Pattern — when to use

Use repositories **only when justified**. Default to Eloquent + scopes.

**Use a Repository when**:
- You need to **swap data sources** (DB ↔ external API ↔ cache aggregation).
- You have **complex multi-table queries** reused across the app.
- You want to test code **without** touching Eloquent.

**Do NOT use a Repository when**:
- Simple CRUD on a single model — Eloquent already is your repository.
- One-off complex queries — use a **Query Object** instead.

### Repository example

```php
interface OrderRepository
{
    public function findById(int $id): ?Order;
    public function listForUser(User $user, int $perPage = 15): LengthAwarePaginator;
    public function listPendingOlderThan(CarbonImmutable $threshold): Collection;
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

    public function listPendingOlderThan(CarbonImmutable $threshold): Collection
    {
        return Order::query()
            ->where('status', OrderStatus::Pending)
            ->where('placed_at', '<', $threshold)
            ->get();
    }
}
```

---

## Query Object — for complex one-offs

When a complex query isn't reused enough to justify a Repository, use a Query Object.

```php
final readonly class StaleOrdersQuery
{
    public function __construct(
        private CarbonImmutable $threshold,
    ) {}

    public function get(): Collection
    {
        return Order::query()
            ->where('status', OrderStatus::Pending)
            ->where('placed_at', '<', $this->threshold)
            ->with('user')
            ->get();
    }
}
```

---

## Transactions & Locking

Use `DB::transaction()` for multi-statement writes. Action classes typically own the transaction.

```php
return DB::transaction(function () use ($data, $user) {
    $order = Order::create([...]);
    $this->createOrderItems->execute($order, $data->items);
    $this->payment->charge($order);
    return $order;
});
```

### Rules

- Keep transactions **short** — minimize lock time.
- Never call **external APIs** inside a transaction (HTTP latency holds locks).
- Defer **events / notifications** until after commit:

```php
DB::afterCommit(function () use ($order) {
    event(new OrderPlaced($order));
});
```

- For Laravel's auto-retry on deadlock, pass the retry count:

```php
DB::transaction(fn () => /* ... */, attempts: 3);
```

### Pessimistic Locking (`lockForUpdate`)

Lock rows for the duration of the transaction when concurrent writers would corrupt state (account balances, inventory counts):

```php
DB::transaction(function () use ($accountId, $amount) {
    $account = Account::lockForUpdate()->findOrFail($accountId);

    if ($account->balance < $amount) {
        throw new InsufficientBalanceException(...);
    }

    $account->decrement('balance', $amount);
});
```

- Use **`lockForUpdate()`** when you'll modify the row.
- Use **`sharedLock()`** when you only need to prevent writes during read.
- Always inside `DB::transaction()` — locks release on commit/rollback.
- Lock rows in a **consistent order** (e.g., ascending ID) across operations to avoid deadlocks.

### Optimistic Locking (version column)

For low-contention scenarios where retries are cheap, use a `version` column:

```php
$updated = Order::where('id', $order->id)
    ->where('version', $order->version)
    ->update([
        'status' => OrderStatus::Completed(),
        'version' => $order->version + 1,
    ]);

if ($updated === 0) {
    throw new ConcurrentModificationException();
}
```

### Choosing pessimistic vs optimistic

| Use | When |
|---|---|
| **Pessimistic** | Money, inventory, high contention, must-not-conflict |
| **Optimistic** | Documents, profiles, low contention, retries acceptable |

### Deadlock Handling

- Lock rows in **consistent order** across operations.
- Keep transactions short.
- Use `DB::transaction(..., attempts: 3)` to auto-retry on deadlock.
- Log deadlocks (don't silently retry forever).

```php
try {
    DB::transaction($work, attempts: 3);
} catch (QueryException $e) {
    if ($e->getCode() === '40001') { // deadlock
        Log::warning('Deadlock after retries', ['operation' => 'transfer']);
    }
    throw $e;
}
```

---

## Soft Deletes

Use Laravel's `SoftDeletes` trait for records that may need recovery or audit history.

```php
final class Order extends Model
{
    use SoftDeletes;

    protected $casts = [
        'deleted_at' => 'immutable_datetime',
    ];
}
```

Migration:

```php
$table->softDeletes();
$table->index('deleted_at');  // queries filter on it constantly
```

### When to use soft deletes

- Records referenced by other records (foreign keys, history).
- Records that may need recovery within a retention window.
- Records subject to audit / compliance requirements.

### When NOT to use soft deletes

- Truly ephemeral records (tokens, sessions, cache).
- High-volume tables where index size matters.
- When GDPR / right-to-erasure requires hard delete.

### Query behavior

```php
Order::all();              // excludes soft-deleted (default)
Order::withTrashed()->get(); // include all
Order::onlyTrashed()->get(); // only deleted
$order->restore();
$order->forceDelete();     // hard delete
```

### Cascading soft deletes

Laravel does **not** cascade soft deletes by default. Either:

- Use **observers** on the parent model to soft-delete children:

```php
public function deleting(Order $order): void
{
    $order->items()->delete();
}
```

- Use **`spatie/laravel-soft-cascade`** for declarative cascading.

### Foreign key constraints

`onDelete('cascade')` triggers on **hard delete only** — not on soft delete. Document this explicitly when designing schemas.

---

## Anti-Patterns

- ❌ `protected $guarded = [];` (mass-assignment bomb).
- ❌ `Model::all()` then filter in PHP — filter in SQL.
- ❌ Querying inside a loop (`foreach ($users as $u) { $u->orders; }`) — eager-load.
- ❌ Logic-heavy models with 500+ lines — extract to Services or value objects.
- ❌ Raw SQL with string interpolation: `DB::select("SELECT * FROM users WHERE id = $id")`.
- ❌ Migrations without `down()`.
- ❌ Missing indexes on foreign keys / commonly queried columns.
- ❌ `count($users)` on huge collections — use `Model::count()`.
- ❌ `$user->posts->count()` after `with('posts')` for counting — use `withCount`.
- ❌ Using `->withTrashed()` by default in user-facing queries.
