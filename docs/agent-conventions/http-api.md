# HTTP & API Layer

Controllers, Form Requests, Resources, Middleware, API versioning.

Loaded when working on the HTTP boundary. Called from `agent-instructions.md` routing table.

---

## Controllers

- **Thin**: max 5 public methods, max 15 lines per method.
- Use **constructor injection**.
- Use **Form Requests** for validation — never validate inline.
- Return **typed responses** (`JsonResponse`, `RedirectResponse`, `View`).
- Use **Resource classes** for API responses.
- **Never** contain business logic — delegate to Services/Actions.
- Use **route model binding** where possible, including scoped bindings.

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

## Form Requests

- Place in `app/Http/Requests/`.
- Naming: verb + model + `Request` (`StoreUserRequest`, `UpdateOrderRequest`).
- Implement `authorize()` and `rules()`.
- Use `messages()` for custom error messages.
- One Form Request per endpoint — **never** reuse across endpoints with different rules.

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

## API Resources

- Place in `app/Http/Resources/`.
- Naming: model + `Resource` (`UserResource`, `OrderResource`).
- Use `whenLoaded()` to avoid N+1.
- Format dates as ISO 8601 (`toIso8601String()`).
- Never return raw Eloquent models from controllers.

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

## Middleware

- Place in `app/Http/Middleware/`.
- One responsibility per middleware.
- Naming: descriptive verb-phrase, **no** `Middleware` suffix (`EnsureUserIsAdmin`, `LogRequestResponse`).
- Register in `bootstrap/app.php` via `->withMiddleware()`.
- Use middleware groups (`api`, `web`, `admin`) for related concerns.
- Use route-level aliases: `Route::middleware('admin')`.
- **No heavy logic** in middleware — delegate to a Service.
- Use `terminate()` for post-response tasks (analytics, logging).

---

## API Versioning

- **URL-based**: `/api/v1/`, `/api/v2/`.
- Versioned routes: `routes/api/v1/*.php`.
- Versioned controllers: `app/Http/Controllers/Api/V1/`.
- Maintain backward compatibility **within** a major version.
- Document breaking changes when bumping.

---

## HTTP Status Codes

| Code | Use |
|---|---|
| `200` | GET success |
| `201` | POST created |
| `204` | No content (e.g., DELETE) |
| `400` | Malformed request |
| `401` | Unauthenticated |
| `403` | Forbidden (authenticated but not authorized) |
| `404` | Not found |
| `409` | Conflict (e.g., duplicate) |
| `422` | Validation failed |
| `429` | Rate-limited |
| `500` | Server error |

---

## Response Envelopes

Always use a consistent JSON shape.

### Single resource

```json
{ "data": { "id": 1, "name": "..." } }
```

### Paginated collection

```json
{
  "data": [...],
  "meta": { "current_page": 1, "per_page": 15, "total": 200 },
  "links": { "first": "...", "last": "...", "next": "...", "prev": null }
}
```

### Error

```json
{
  "message": "Human-readable error message",
  "errors": { "field": ["Validation error"] },
  "code": "ERROR_CODE"
}
```

---

## Pagination

- Always paginate index endpoints.
- Default `per_page=15`, max `100`.
- Use `paginate()` or `cursorPaginate()` (cursor for very large datasets).
- Never return unbounded `->get()` on user-facing collections.

---

## Idempotency Keys

For non-idempotent endpoints (POST, PATCH, DELETE) that may be retried by the client (network failure, double-click, queue retry), require an `Idempotency-Key` header.

### Pipeline

```
Request arrives with Idempotency-Key
├── Key seen, succeeded → return cached response
├── Key seen, in-flight → return 409 Conflict
└── New key → process, store result, return
```

### Implementation

```php
final class IdempotencyMiddleware
{
    public function handle(Request $request, Closure $next): mixed
    {
        if (! in_array($request->method(), ['POST', 'PATCH', 'PUT', 'DELETE'], true)) {
            return $next($request);
        }

        $key = $request->header('Idempotency-Key');

        if ($key === null) {
            return $next($request);
        }

        $cacheKey = "idempotency:{$request->user()->id}:{$key}";

        $cached = Cache::get($cacheKey);
        if ($cached !== null) {
            return response($cached['body'], $cached['status'])
                ->withHeaders($cached['headers']);
        }

        $response = $next($request);

        Cache::put($cacheKey, [
            'status' => $response->status(),
            'headers' => $response->headers->all(),
            'body' => $response->content(),
        ], now()->addHours(24));

        return $response;
    }
}
```

### Rules

- TTL: **24 hours** typical.
- Scope by **user** to prevent cross-user collisions.
- Use a **lock** (`Cache::lock`) to prevent two concurrent retries from both processing:

```php
$lock = Cache::lock("idempotency-lock:{$cacheKey}", 10);
if (! $lock->get()) {
    return response()->json(['code' => 'IDEMPOTENT_IN_PROGRESS'], 409);
}
try {
    // process
} finally {
    $lock->release();
}
```

- Return the **same response** (status, body) on retry — bit-for-bit if possible.
- Document the key format (recommend UUIDv4) in API docs.

### When to require idempotency keys

- Payment endpoints (create charge, create refund).
- Resource creation that's expensive or has external side effects (create order, send email).
- Anything the client will retry on network failure.

For pure-read endpoints (GET), idempotency is inherent — no key needed.

---

## Anti-Patterns

- ❌ Returning Eloquent models directly from controllers (use Resources).
- ❌ Inline validation inside controllers — use Form Requests.
- ❌ Business logic in controllers.
- ❌ Mixing snake_case and camelCase in the same JSON payload.
- ❌ Exposing internal IDs that leak information you don't want public.
- ❌ Heavy logic in middleware.
- ❌ Reusing one Form Request across endpoints with different rules.
- ❌ Returning 200 for errors with `success: false` in the body — use proper status codes.
