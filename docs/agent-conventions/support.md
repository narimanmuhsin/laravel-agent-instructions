# Support — DI, Traits, Comments, Tooling

Service container, traits & composition, comment policy, packages, static analysis.

Loaded when working on DI bindings, traits, comments, or tooling setup. Called from `agent-instructions.md` routing table.

---

## Service Container & Dependency Injection

- Use **constructor injection** as the primary mechanism.
- Bind interfaces to implementations in dedicated service providers.
- Use interfaces for services that may have multiple implementations or need mocking.
- Prefer **contextual binding** when different classes need different implementations.
- Use `app()->make()` / `resolve()` **only** when you genuinely can't inject (e.g., inside a static method).
- Register **singletons** only for stateless services.
- **Never** use the service locator pattern (`app('SomeService')` inside business logic).

```php
// AppServiceProvider::register()
$this->app->bind(PaymentGateway::class, StripePaymentGateway::class);

// Contextual binding
$this->app->when(SubscriptionService::class)
    ->needs(PaymentGateway::class)
    ->give(StripePaymentGateway::class);

// Singleton (stateless only)
$this->app->singleton(IdempotencyKeyGenerator::class);
```

---

## Traits & Composition

- Use traits to share **stateless** behavior across unrelated classes.
- Naming: `HasUuid`, `Searchable`, `InteractsWithQueue`.
- Place traits in `app/Traits/` or `app/Concerns/`.
- Keep each trait focused on **one** behavior.
- **Avoid state** in traits — prefer stateless helpers.
- Document trait requirements via abstract methods or `@phpstan-require-implements`.
- Prefer **composition over inheritance**; only use inheritance for true "is-a".

### When to use what

| Need | Use |
|---|---|
| Shared cross-cutting behavior | Trait |
| Pluggable algorithm | Composition (inject a strategy interface) |
| True parent-child taxonomy | Inheritance (rare) |

---

## Comments & PHPDoc Policy

**Default: write no comments.** Names and types explain *what*. Comments explain *why*.

### Write a comment when

- The **why** is non-obvious: a hidden constraint, subtle invariant, workaround for a specific bug, surprising behavior.
- You're encoding a business rule the code alone can't express ("Must run before 2026-01-01 — regulatory deadline.").
- You're warning a future reader off a tempting-but-wrong refactor.

### Do NOT write a comment that

- Restates the code (`// increment counter`).
- Describes what well-named code already says.
- References the current task, PR, or caller (rots quickly).
- Is a TODO without a date/owner/issue link.

### PHPDoc — write when

- The type system can't express it: `@return Collection<int, User>`, `@param array<string, mixed>`.
- Documenting public API surface in a package or library.
- A method throws — document `@throws SpecificException`.

### PHPDoc — do NOT write when

- All info is already in PHP 8.4 native types.
- It just duplicates the method signature.

```php
// ❌ Useless
/**
 * Get the user by ID.
 *
 * @param int $id
 * @return User
 */
public function getById(int $id): User

// ✅ Useful — adds collection generics
/** @return Collection<int, User> */
public function listActive(): Collection
```

---

## Tooling & CI

### Format & analysis

- **Laravel Pint** — formatting (opinionated PSR-12).
- **PHPStan / Larastan** — level 8 (new projects), level 6+ (legacy).
- **Rector** — automated upgrades and refactors (optional).
- **IDE Helper** (`barryvdh/laravel-ide-helper`) — autocompletion.

### CI pipeline

```bash
composer validate --strict
./vendor/bin/pint --test
./vendor/bin/phpstan analyse
./vendor/bin/pest --coverage --min=80
php artisan config:cache && php artisan route:cache && php artisan view:cache
```

- **Fix** PHPStan errors — never suppress with `@phpstan-ignore` unless documented inline.

---

## Feature Flags

Use **Laravel Pennant** for feature flags. Use them for gradual rollout, A/B testing, dark launches, and killing features without a deploy.

### Define

```php
// AppServiceProvider::boot()
Feature::define('new-checkout', function (User $user) {
    return match (true) {
        $user->isInternal() => true,
        $user->beta_optin => true,
        default => Lottery::odds(1, 100), // 1% rollout
    };
});
```

### Check

```php
if (Feature::active('new-checkout')) {
    return $this->newCheckoutAction->execute($order);
}

return $this->legacyCheckoutAction->execute($order);
```

### Blade

```blade
@feature('new-checkout')
    <x-checkout-v2 :order="$order" />
@else
    <x-checkout-v1 :order="$order" />
@endfeature
```

### Rules

- **Name flags by intent**, not implementation: `new-checkout`, not `use-stripe-v3`.
- Use **`kebab-case`** for flag names.
- Document each flag's owner, target rollout date, and removal plan in code or a registry.
- **Remove flags** after full rollout — never leave permanent flags as code config (use `config()` for that).
- Don't nest flag checks ≥ 2 levels deep — refactor to strategy pattern instead.

### When to use config vs feature flag

| Concern | Use |
|---|---|
| "On/off across all users" | **config** |
| "Gradual rollout, A/B test" | **feature flag** |
| "Internal only" | **feature flag** scoped by user |
| "Per-tenant on/off, set in admin UI" | **DB column** (not a flag) |

---

## Recommended Packages

### First-party Laravel

- **Sanctum** — API token auth
- **Horizon** — queue dashboard
- **Telescope** — dev debugging
- **Pulse** — production observability
- **Scout** — full-text search
- **Cashier** — subscription billing
- **Socialite** — OAuth

### Third-party

- **spatie/laravel-data** — DTOs with validation & transformation
- **bensampo/laravel-enum** — enums (see `enums-bensampo.md`)
- **larastan/larastan** — Laravel static analysis
- **spatie/laravel-permission** — roles & permissions
- **spatie/laravel-medialibrary** — file attachments
- **spatie/laravel-activitylog** — audit log
- **spatie/laravel-query-builder** — filtered API endpoints
- **Guzzle** — outbound HTTP (or Laravel's HTTP client)
- **Pest** — testing

---

## Anti-Patterns

- ❌ `app('SomeService')` inside business code — inject instead.
- ❌ Static facades in classes that could inject the dependency.
- ❌ Registering stateful services as `singleton`.
- ❌ Trait with mutable state shared across classes.
- ❌ Deep inheritance hierarchies (3+ levels) — flatten via composition.
- ❌ Comments that restate the code or document the obvious.
- ❌ Suppressing PHPStan errors without explanation.
- ❌ Skipping `composer validate` in CI.
