# Agent Instructions — Laravel 13 + PHP 8.4+

**Audience**: AI coding agents (Claude Code, Copilot, Cursor, etc.)
**Goal**: Produce production-quality Laravel 13 / PHP 8.4+ code that is readable, reusable, secure, and follows single-responsibility design.

> This is the **always-loaded** core. For details, load the relevant sub-doc from `docs/agent-conventions/` — see the [routing table](#when-to-load-which-sub-doc) below.

---

## ⚠️ Top 10 Non-Negotiable Rules

Apply to every file you generate. No exceptions without explicit user override.

1. **`declare(strict_types=1);`** — first line after `<?php` in every PHP file.
2. **`final class`** by default. Only omit when extension is the documented contract.
3. **Form Requests validate** — never inline validation in controllers. Use `app/Http/Requests/`.
4. **Resources shape JSON** — controllers return `JsonResource`, never raw Eloquent models.
5. **`bensampo/laravel-enum`** — extend `BenSampo\Enum\Enum`. **No** native PHP 8.1 `enum` syntax. Compare with `->is()` / `->in()`.
6. **`$fillable` whitelist only** — never `protected $guarded = []`.
7. **`config()` not `env()`** — `env()` lives only in `config/*.php`. Production caches config and breaks direct `env()` use.
8. **Business logic in Actions/Services** — controllers thin, models lean, observers delegate.
9. **Method ≤ 20 lines, class ≤ 250 lines, ≤ 4 params, nesting ≤ 3** — refactor before output.
10. **Constructor inject dependencies** — no `app()`, no `resolve()`, no facade calls inside business code.

---

## Core Principles

When rules conflict, prioritize in this order:

**Correctness > Readability > SRP > Performance > Cleverness**

1. **Correctness** — solves the actual problem; no off-by-one or hidden bugs.
2. **Readability** — next reader (human or agent) understands it in 30 seconds.
3. **Single Responsibility** — one class, one method, one concern.
4. **Reusability** — extract on the second duplication, not preemptively.
5. **Testability** — pure functions, injected dependencies, no hidden state.
6. **Security** — validate at input, escape at output, authorize at boundary.
7. **Performance** — measured, not assumed; avoid N+1 and unbounded queries.

---

## Project Structure

```
app/
├── Actions/             # Single-purpose business operations
├── Console/Commands/    # Artisan commands
├── Data/                # DTOs (spatie/laravel-data)
├── Enums/               # bensampo/laravel-enum classes
├── Events/
├── Exceptions/
├── Http/
│   ├── Controllers/
│   │   ├── Api/V1/, V2/ # Versioned API
│   │   └── Dashboard/
│   ├── Middleware/
│   ├── Requests/        # Form Requests
│   └── Resources/       # API Resources
├── Jobs/
├── Listeners/
├── Models/
├── Observers/
├── Policies/
├── Providers/
├── Repositories/        # Only when justified
├── Rules/               # Custom validation rules
├── Services/            # Domain/orchestration services
├── Support/             # Helpers, value objects
└── Traits/              # Reusable behavior (Concerns also acceptable)

routes/
├── api/v1/, v2/         # Versioned route files by section
└── dashboard/

resources/views/         # Sectioned (e.g., dashboard/users/...)
tests/Feature/, tests/Unit/
```

---

## Where Does This Code Go? — Decision Tree

```
Is it HTTP-shaped? (routing, validation, response)
├── Yes → Controller / Form Request / Resource / Middleware
└── No
    Single atomic business operation?
    ├── Yes → Action
    └── No
        Orchestrates multiple Actions / external systems?
        ├── Yes → Service
        └── No
            Side effect of model lifecycle?
            ├── Yes → Observer → delegates to Action
            └── No
                Async / slow / retryable?
                ├── Yes → Job (delegates to Action)
                └── No
                    Domain event others react to?
                    ├── Yes → Event + Listener(s)
                    └── No → Support helper or model method
```

**Action** = one verb, one `execute()` method. *"do X"*.
**Service** = orchestrator. *"manage lifecycle of X"*.
**Job** = queued wrapper around an Action.
**Observer** = model lifecycle hook (delegates to Action).
**Listener** = reacts to domain Event (one responsibility).

Full rules: `docs/agent-conventions/architecture.md`

---

## Method & Class Limits (hard thresholds)

| Metric | Max |
|---|---|
| Method length | 20 lines (excluding signature/braces) |
| Method parameters | 4 (else DTO) |
| Cyclomatic complexity | 8 |
| Nesting depth | 3 (else guard clauses) |
| Class public methods | 7 (controllers: 5) |
| Class total lines | 250 |

Use guard clauses + early returns. **One level of abstraction per method**.

Details + examples: `docs/agent-conventions/php-and-types.md`

---

## Naming Quick Reference

| Element | Convention | Example |
|---|---|---|
| Class | PascalCase, singular | `UserService` |
| Method | camelCase, verb-first | `createUser()` |
| Boolean | `is`/`has`/`can`/`should` | `isActive()` |
| Action | verb + noun + `Action` | `CreateOrderAction` |
| Service | noun + `Service` | `PaymentService` |
| Event | past tense | `UserRegistered` |
| Listener | verb + noun | `SendWelcomeEmail` |
| Job | verb + noun + `Job` | `ProcessPaymentJob` |
| Observer | model + `Observer` | `UserObserver` |
| Policy | model + `Policy` | `OrderPolicy` |
| Request | verb + model + `Request` | `StoreUserRequest` |
| Resource | model + `Resource` | `UserResource` |
| Exception | noun + `Exception` | `InsufficientBalanceException` |
| Middleware | verb-phrase (no `Middleware` suffix) | `EnsureUserIsAdmin` |
| DB table | snake_case, plural | `order_items` |
| Route URL | kebab-case | `/order-items` |
| Route name | snake_case.dot | `orders.items.store` |

Full table: `docs/agent-conventions/naming.md`

---

## When to Load Which Sub-Doc

Load the sub-doc that matches your current task. **Don't pre-load everything.**

| Working on... | Load |
|---|---|
| Action vs Service vs Job vs Observer decisions | `docs/agent-conventions/architecture.md` |
| Naming any element (full table) | `docs/agent-conventions/naming.md` |
| PHP types, return types, null handling, exceptions, SRP methods | `docs/agent-conventions/php-and-types.md` |
| Models, migrations, queries, repositories, scopes, transactions, locking, soft deletes | `docs/agent-conventions/database.md` |
| Controllers, Form Requests, Resources, middleware, API versioning, idempotency keys | `docs/agent-conventions/http-api.md` |
| Authentication, authorization, security headers, exception rendering | `docs/agent-conventions/security.md` |
| API auth (Sanctum/Passport), tokens, scopes, 2FA, password reset | `docs/agent-conventions/api-auth.md` |
| Roles, permissions, spatie/laravel-permission, policy integration | `docs/agent-conventions/permissions-roles.md` |
| Outbound HTTP, third-party API clients, timeouts, retries, circuit breaker | `docs/agent-conventions/outbound-http.md` |
| Rate limiting, throttling, named limiters, tiered limits | `docs/agent-conventions/rate-limiting.md` |
| Eager loading, indexing, caching strategy, chunking, race conditions | `docs/agent-conventions/performance-caching.md` |
| Queues, Jobs, Events, Listeners, Observers | `docs/agent-conventions/async.md` |
| Writing tests (Pest/PHPUnit, AAA, mocking) | `docs/agent-conventions/testing.md` |
| Defining or using enums | `docs/agent-conventions/enums-bensampo.md` |
| Form Requests, custom validation rules | `docs/agent-conventions/validation-rules.md` |
| Logging standards, config file patterns | `docs/agent-conventions/logging-config.md` |
| DI bindings, traits, composition, comments policy, feature flags | `docs/agent-conventions/support.md` |
| Uploads, Storage facade, disks, signed URLs | `docs/agent-conventions/file-storage.md` |
| Notifications, Mailables, email templates | `docs/agent-conventions/notifications-mail.md` |
| Translations (UI strings via lang/, model attributes via spatie/laravel-translatable) | `docs/agent-conventions/localization.md` |
| Artisan commands, scheduled tasks | `docs/agent-conventions/console-scheduler.md` |
| Inbound/outbound webhooks, signature verification, idempotency | `docs/agent-conventions/webhooks.md` |
| Date/time handling, time zones, monetary values, decimal precision | `docs/agent-conventions/dates-and-money.md` |
| Git commits, branches, PR template, env, deployment | `docs/agent-conventions/git-and-deployment.md` |
| Sentry, OpenTelemetry, request IDs, metrics, health checks | `docs/agent-conventions/observability.md` |
| Looking up canonical code patterns | `docs/agent-conventions/code-examples.md` |
| Verifying what NOT to do | `docs/agent-conventions/anti-patterns.md` |

---

## Tooling Defaults

- **Format**: Laravel Pint (opinionated PSR-12).
- **Static analysis**: Larastan/PHPStan level 8 (new projects), level 6+ (legacy).
- **Tests**: Pest preferred.
- **DTOs**: spatie/laravel-data.
- **Enums**: bensampo/laravel-enum.
- **CI gates**: `composer validate --strict` · `pint --test` · `phpstan analyse` · `pest --coverage --min=80`.

Details: `docs/agent-conventions/support.md`

---

## Agent Self-Check Before Output

Before producing final code, mentally verify:

**Structure**
- [ ] `declare(strict_types=1);` present?
- [ ] Class is `final` (or extension justified)?
- [ ] Correct directory per project structure?

**SRP & Readability**
- [ ] Each method ≤ 20 lines, one level of abstraction?
- [ ] Each class ≤ 250 lines, single responsibility?
- [ ] Nesting ≤ 3 (else guard clauses)?
- [ ] Methods have ≤ 4 params (else DTO)?

**Architecture**
- [ ] Controller thin? Business logic in Action/Service?
- [ ] Validation in Form Request? Response via Resource?
- [ ] Async work in Job (thin Job → Action)?

**Types & Naming**
- [ ] All parameters & returns typed?
- [ ] Booleans named `is*/has*/can*/should*`?
- [ ] Names reveal intent, no abbreviations?

**Eloquent / Enums**
- [ ] `$fillable` whitelist (not `$guarded = []`)?
- [ ] Enums use bensampo (`->is()`/`->in()`, not `===`)?
- [ ] No N+1? Lists paginated?

**Security**
- [ ] User input validated? Authorized via Policy/Gate?
- [ ] `config()` not `env()` in business code?
- [ ] No secrets / PII in logs or responses?

**Tests & Comments**
- [ ] New Action/Service/Controller has a test?
- [ ] Comments only where *why* is non-obvious?

---

## References

- [PSR-12](https://www.php-fig.org/psr/psr-12/) · [Laravel Docs](https://laravel.com/docs) · [PHP 8.4](https://www.php.net/releases/8.4/en.php)
- [bensampo/laravel-enum](https://github.com/BenSampo/laravel-enum) · [spatie/laravel-data](https://spatie.be/docs/laravel-data) · [Pest](https://pestphp.com) · [Larastan](https://github.com/larastan/larastan)
