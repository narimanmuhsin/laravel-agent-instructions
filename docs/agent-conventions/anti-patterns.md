# Anti-Patterns — Never Do This

Explicit "no-go" patterns. If you find yourself generating any of these, stop and refactor.

Loaded when verifying what NOT to do. Called from `agent-instructions.md` routing table.

---

## Architecture

- ❌ **God controller**: business logic inside controller methods.
- ❌ **Service with 30 methods** — split by sub-domain or break into Actions.
- ❌ **Anemic Service / fat Action**: an Action that calls 10 collaborators (split it).
- ❌ **Action that calls a Service** — invert; Service composes Actions.
- ❌ **Observer with 50 lines of business logic** — move to Action; Observer delegates.
- ❌ **Fat Job** containing the full logic — Jobs should be thin wrappers over Actions.
- ❌ **Cyclic dependencies**: Service A → Service B → Service A.
- ❌ **Service locator** in business code: `app('OrderService')` inside an Action.
- ❌ **Static facades inside Actions/Services** when the dependency could be injected.
- ❌ **Reusing Form Requests across endpoints** with different rules.
- ❌ **Listener with multiple responsibilities** — split into separate listeners.

---

## PHP / OOP

- ❌ Missing `declare(strict_types=1);`.
- ❌ `class Foo {}` without `final` (unless extension is the documented contract).
- ❌ Returning `mixed` from a public method without good reason.
- ❌ Using `array` for structured data — use a DTO or value object.
- ❌ `if/elseif/elseif/elseif/else` chains on a single value — use `match` or polymorphism.
- ❌ Mutable global state, `static` mutable properties.
- ❌ Inheritance to share behavior — use traits or composition.
- ❌ Default-true booleans in constructors / methods — invert or use enums.
- ❌ Boolean parameters: `createUser($data, true, false)` → use named args or enums.
- ❌ `if ($x === null) { return null; } return $x->bar();` → use `$x?->bar()`.
- ❌ Empty `catch` blocks that silently swallow exceptions.
- ❌ Method longer than 20 lines.
- ❌ 5+ positional parameters — use a DTO.
- ❌ Nesting deeper than 3 levels — use guard clauses.

---

## Naming

- ❌ Hungarian notation: `$strName`, `$intCount`.
- ❌ Abbreviations: `$usr`, `$ctrl`, `$mgr`, `$cfg`.
- ❌ Negated booleans: `$isNotActive`, `$hasNoErrors`.
- ❌ Tautological names: `$userUser`, `OrderOrderService`.
- ❌ Implementation in name: `$userArray`, `$ordersList`.
- ❌ Vague suffixes: `Manager`, `Handler`, `Helper`, `Util` without specific noun.
- ❌ Vague method names: `process()`, `handle()` outside well-defined contract methods.

---

## Eloquent / DB

- ❌ `protected $guarded = []` (mass-assignment bomb).
- ❌ `Model::all()` followed by PHP-side filtering — filter in SQL.
- ❌ N+1: accessing relations inside a loop without eager loading.
- ❌ Raw SQL with string interpolation of user input.
- ❌ Migrations without `down()`.
- ❌ Missing indexes on foreign keys / commonly queried columns.
- ❌ `count($users)` on huge collections — use `Model::count()`.
- ❌ `$user->posts->count()` after `with('posts')` — use `withCount`.
- ❌ Using `->withTrashed()` by default in user-facing queries.
- ❌ Heavy logic on models (500+ lines) — extract.

---

## HTTP / API

- ❌ Returning Eloquent models directly from controllers — use Resources.
- ❌ Inline validation inside controllers — use Form Requests.
- ❌ Business logic in controllers.
- ❌ Mixing snake_case and camelCase in the same JSON payload.
- ❌ Exposing internal IDs that leak information you don't want public.
- ❌ Returning 200 for errors with `success: false` — use proper status codes.
- ❌ Heavy logic in middleware.
- ❌ No pagination on list endpoints.

---

## Security

- ❌ Logging tokens, passwords, full card numbers, unredacted PII.
- ❌ `env()` calls outside `config/*.php`.
- ❌ Storing plaintext secrets in DB.
- ❌ Trusting `$request->user_id` instead of `$request->user()->id`.
- ❌ Comparing tokens with `===` instead of `hash_equals()`.
- ❌ Skipping rate limits on auth endpoints.
- ❌ Exposing stack traces or SQL in production responses.
- ❌ Hardcoded credentials in code.
- ❌ Using `md5`/`sha1` for passwords (use `Hash::make()`).

---

## Enums (bensampo)

- ❌ `OrderStatus::Pending` used as an instance — that's a constant string. Use `OrderStatus::Pending()`.
- ❌ Native `enum OrderStatus: string { case Pending = 'pending'; }` — wrong package style.
- ❌ Mixing native enums and `bensampo` enums in the same project.
- ❌ Comparing with `===` — use `->is()` or `->in()`.
- ❌ Hard-coding string values (`'pending'`) — use `OrderStatus::Pending`.

---

## Testing

- ❌ One huge `it_works()` covering 10 behaviors.
- ❌ Asserting on private implementation details.
- ❌ Tests that depend on execution order or shared state.
- ❌ Mocking the class under test.
- ❌ Skipping tests because "it's just a getter."
- ❌ Hitting real external services in tests.
- ❌ Using `sleep()` to wait for async work — use `Queue::fake()`.
- ❌ Production fixtures committed in tests (use factories).

---

## Caching

- ❌ Caching without TTL and without invalidation → stale forever.
- ❌ Caching authorization-sensitive data without per-user keys.
- ❌ Caching the entire response body when only one piece is expensive.
- ❌ Premature optimization — measure first.

---

## Logging

- ❌ `Log::error('something failed')` with no context.
- ❌ Logging entire request bodies without sanitization.
- ❌ Wrong log levels (`Log::error` for routine events).
- ❌ One log channel for everything.
- ❌ `dd()` / `dump()` left in production code.

---

## Comments / Docs

- ❌ Comments that restate the code.
- ❌ PHPDoc duplicating native types.
- ❌ TODOs without a date, owner, and ticket reference.
- ❌ Comments referencing PRs / tasks that rot over time.
- ❌ Commented-out code left in the codebase.

---

## DI / Container

- ❌ `app('SomeService')` inside business code — inject instead.
- ❌ Registering stateful services as singletons.
- ❌ Service locator pattern via static facades when DI is possible.
- ❌ Resolving via container inside loops.

---

## General Smells

- ❌ Premature abstractions ("might need this later").
- ❌ Adding features beyond what the task requires.
- ❌ Reinventing what Laravel already provides.
- ❌ Copy-pasting instead of extracting (after the 2nd duplication).
- ❌ Magic numbers / strings instead of constants, config, or enums.
- ❌ "Just one more parameter" pushing methods past 4 params.
- ❌ Skipping the self-check before output.
