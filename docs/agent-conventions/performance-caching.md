# Performance & Caching

Avoiding N+1, indexing, chunking, and effective cache strategy.

Loaded when optimizing queries, working on cache, or batch processing. Called from `agent-instructions.md` routing table.

---

## Query Performance

- **Eager load** relationships to avoid N+1 (`with()`, `withCount()`, `loadMissing()`).
- Use **chunking** for large datasets: `chunk()`, `chunkById()`, `lazy()`, `lazyById()`.
- **Paginate** any user-facing list — never `->get()` on unbounded data.
- Use **`select()`** to limit columns when memory matters.
- Use **`exists()`** instead of `count() > 0` and `first() !== null`.
- Use **`pluck()`** to extract a single column into an array/collection.

```php
// ❌ N+1
$orders = Order::all();
foreach ($orders as $order) {
    echo $order->user->name;
}

// ✅ Eager load
$orders = Order::with('user')->get();
foreach ($orders as $order) {
    echo $order->user->name;
}

// ✅ Use withCount instead of loading just to count
$users = User::withCount('orders')->get();
```

---

## Chunking large datasets

```php
User::query()->chunkById(500, function ($users) {
    foreach ($users as $user) {
        // process
    }
});

foreach (User::lazyById(500) as $user) {
    // process
}
```

---

## Indexing

Add **indexes** for:

- Every foreign key column.
- Columns used in `WHERE`, `ORDER BY`, `GROUP BY`, `JOIN ON`.
- Soft-delete columns (`deleted_at`).
- Composite indexes for multi-column WHERE clauses (order matters: most-selective first).

```php
$table->index(['user_id', 'status']);
$table->index('placed_at');
$table->unique(['team_id', 'slug']);
```

---

## Async Boundaries

**Queue anything > 200ms**:

- Email / SMS / push notifications
- PDF / image processing
- External API calls (non-blocking)
- Bulk imports/exports
- Search index updates

See `async.md` for Job patterns.

---

## Profiling

Use during development:

- **Laravel Telescope** — request, query, cache, queue inspection.
- **Laravel Pulse** — production-friendly observability.
- **Clockwork** — browser-integrated profiler.
- **Laravel Debugbar** — quick query/log overview.

Always measure before optimizing.

---

## Caching Strategy

Cache reads that are **frequent**, **expensive**, and **slow to change**.

### Rules

- Always include a **TTL**; never cache without expiry unless explicitly invalidated.
- Use **tagged caches** (Redis/Memcached) for group invalidation.
- Use **cache keys** that include version + entity ID + locale where relevant.
- Invalidate cache on writes via Observers or domain Events.
- Prefer **`Cache::remember()`** over manual get/set.

### Pattern

```php
final readonly class GetActivePromotionsAction
{
    public function execute(): Collection
    {
        return Cache::tags(['promotions'])->remember(
            key: 'promotions:active:v1',
            ttl: now()->addMinutes(15),
            callback: fn () => Promotion::active()->get(),
        );
    }
}
```

### Cache key conventions

```
{domain}:{entity}:{identifier}:v{version}
```

Examples:
- `users:active:list:v1`
- `orders:user:42:recent:v2`
- `promotions:tenant:tnt_abc:active:v1`

### Invalidation

```php
final class PromotionObserver
{
    public function saved(Promotion $promotion): void
    {
        Cache::tags(['promotions'])->flush();
    }
}
```

### Cache stampede protection

When many requests rebuild the same key concurrently:

```php
Cache::lock('promotions:rebuild', 10)->block(5, function () {
    return Cache::remember('promotions:active:v1', 900, fn () => /* ... */);
});

Cache::flexible('promotions:active:v1', [60, 900], fn () => Promotion::active()->get());
```

---

## Anti-Patterns

- ❌ `User::all()` then filter in PHP — filter in SQL.
- ❌ `count($users)` on huge collections — use `Model::count()`.
- ❌ `$user->posts->count()` after `with('posts')` — use `withCount`.
- ❌ Synchronous emails / external API calls in HTTP requests.
- ❌ Caching the entire response body when only one piece is expensive.
- ❌ No TTL + no invalidation → stale forever.
- ❌ Caching authorization-sensitive data without per-user keys.
- ❌ Premature optimization — measure first.
