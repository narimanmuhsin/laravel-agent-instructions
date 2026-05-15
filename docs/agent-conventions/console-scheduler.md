# Console Commands & Scheduler

Artisan command structure + scheduled task patterns.

Loaded when writing CLI commands or scheduling recurring tasks. Called from `agent-instructions.md` routing table.

---

## Artisan Commands

- Place in `app/Console/Commands/`.
- Naming: PascalCase, verb-first (`PruneStaleOrders`, `SyncStripeCustomers`).
- Signature uses **kebab-case** with namespacing: `orders:prune-stale`.
- **Thin commands** — delegate work to an Action or Service.
- Always return a status int (`self::SUCCESS`, `self::FAILURE`).

```php
final class PruneStaleOrders extends Command
{
    protected $signature = 'orders:prune-stale
                            {--days=30 : Orders older than N days are pruned}
                            {--dry-run : Show what would be pruned without deleting}';

    protected $description = 'Cancel pending orders older than the threshold.';

    public function __construct(
        private readonly PruneStaleOrdersAction $action,
    ) {
        parent::__construct();
    }

    public function handle(): int
    {
        $days = (int) $this->option('days');
        $dryRun = (bool) $this->option('dry-run');

        $count = $this->action->execute($days, $dryRun);

        $this->info("Pruned {$count} stale orders" . ($dryRun ? ' (dry run)' : ''));

        return self::SUCCESS;
    }
}
```

---

## Options & Flags

- Use **named options** (`--days=30`), not positional args, for anything non-essential.
- Always provide a `--dry-run` flag for destructive commands.
- Document each option in the signature.
- Use `--force` to skip interactive confirmation in non-TTY contexts.

```php
if (! $this->option('force') && ! $this->confirm('Really delete?')) {
    return self::SUCCESS;
}
```

---

## Output

- `$this->info()` — green, normal success.
- `$this->warn()` — yellow, attention.
- `$this->error()` — red, error.
- `$this->line()` — plain.
- Use **progress bars** for long-running iterations:

```php
$bar = $this->output->createProgressBar($users->count());
$bar->start();
foreach ($users as $user) {
    $this->sync->execute($user);
    $bar->advance();
}
$bar->finish();
$this->newLine();
```

---

## Scheduler

Define schedules in `routes/console.php` (Laravel 11+) or `app/Console/Kernel.php`.

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('orders:prune-stale')
    ->dailyAt('03:00')
    ->withoutOverlapping()
    ->onOneServer()
    ->runInBackground()
    ->emailOutputOnFailure(config('mail.ops_address'));

Schedule::job(new GenerateDailyReportJob)
    ->dailyAt('06:00')
    ->onOneServer();
```

### Required guards

- **`withoutOverlapping()`** — prevents two instances colliding.
- **`onOneServer()`** — ensures only one server in a cluster runs it.
- **`runInBackground()`** — long-running tasks don't block other scheduled work.
- **`emailOutputOnFailure()`** / `onFailure()` callback — alert on failure.

### Idempotency

Scheduled tasks **must be idempotent** — running twice (e.g., after a missed cron tick) must produce the same end state.

```php
// ✅ Idempotent: only process orders not yet pruned
Order::where('status', OrderStatus::Pending)
    ->where('placed_at', '<', now()->subDays(30))
    ->each(fn ($o) => $o->cancel());

// ❌ Not idempotent: increments every run
User::query()->increment('login_count');
```

---

## Cron Expressions

Prefer Laravel's fluent methods over raw cron strings:

| Need | Method |
|---|---|
| Every 5 minutes | `everyFiveMinutes()` |
| Hourly at :15 | `hourlyAt(15)` |
| Daily at 03:00 | `dailyAt('03:00')` |
| Weekdays at 09:00 | `weekdays()->at('09:00')` |
| First day of month | `monthlyOn(1, '00:00')` |
| Custom | `cron('*/10 * * * *')` |

---

## Time Zones

Set explicit timezone for human-meaningful schedules:

```php
Schedule::command('reports:generate')
    ->dailyAt('06:00')
    ->timezone('America/New_York');
```

Default cron uses `app.timezone`. See `dates-and-money.md` for time zone policy.

---

## Long-Running Commands

For commands that take > 1 minute:

- Use `runInBackground()` in scheduler.
- Process in chunks (`chunkById`, `lazyById`).
- Log progress with structured context.
- Implement a way to resume (use `Cache` or DB checkpoints).
- Honor signals via `pcntl_async_signals()` for graceful shutdown.

---

## Anti-Patterns

- ❌ Business logic inside `handle()` — delegate to an Action.
- ❌ Scheduled commands without `withoutOverlapping()`.
- ❌ Non-idempotent scheduled work that breaks on retry.
- ❌ Destructive commands without `--dry-run`.
- ❌ Hardcoded time / count thresholds — use options.
- ❌ Forgetting `onOneServer()` in clustered deployments.
- ❌ Using `dd()` / `dump()` in command output — use `$this->info()`.
- ❌ Commands that don't return a status int.
- ❌ No `--force` flag for non-interactive use.
