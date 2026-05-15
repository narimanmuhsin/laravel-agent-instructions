# Rate Limiting

Per-endpoint, per-user, per-IP throttling — named limiters, custom keys, tiered limits.

Loaded when configuring throttling, abuse prevention, or quota enforcement. Called from `agent-instructions.md` routing table.

---

## Core Rules

1. **Always rate-limit** auth, password-reset, OTP, signup, and any expensive endpoint.
2. Use **named limiters** in a Service Provider — never inline `throttle:60,1` strings.
3. Key by **user ID** when authenticated, **IP** when not — never just by IP for authenticated users (multiple users behind NAT collide).
4. Return **`429`** with `Retry-After`, `X-RateLimit-Limit`, `X-RateLimit-Remaining` headers.
5. **Different tiers** for different user plans / token types — drive from config or the user model.

---

## Named Limiters

Define in `App\Providers\AppServiceProvider::boot()` (or a dedicated `RateLimitServiceProvider`):

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Support\Facades\RateLimiter;

public function boot(): void
{
    // Public API — by IP
    RateLimiter::for('api', fn (Request $request) =>
        Limit::perMinute(60)->by($request->user()?->id ?: $request->ip())
    );

    // Auth endpoints — strict per IP + email combo
    RateLimiter::for('auth', fn (Request $request) => [
        Limit::perMinute(5)->by($request->ip()),
        Limit::perMinute(5)->by($request->input('email') ?? $request->ip()),
    ]);

    // Password reset — even stricter
    RateLimiter::for('password-forgot', fn (Request $request) =>
        Limit::perMinute(2)->by($request->ip())
            ->response(fn () => response()->json([
                'message' => __('auth.throttle'),
                'code' => 'TOO_MANY_REQUESTS',
            ], 429))
    );

    // Tier-aware
    RateLimiter::for('orders', function (Request $request) {
        $user = $request->user();

        return match ($user?->plan) {
            'enterprise' => Limit::perMinute(1000)->by($user->id),
            'pro' => Limit::perMinute(300)->by($user->id),
            'free' => Limit::perMinute(60)->by($user->id),
            default => Limit::perMinute(20)->by($request->ip()),
        };
    });

    // Webhook receive — by signature/key
    RateLimiter::for('webhooks', fn (Request $request) =>
        Limit::perMinute(120)->by($request->header('Stripe-Signature') ?? $request->ip())
    );
}
```

Apply to routes:

```php
Route::middleware('throttle:api')->group(function () {
    Route::apiResource('orders', OrderController::class);
});

Route::post('/login', LoginController::class)->middleware('throttle:auth');
Route::post('/password/forgot', ForgotPasswordController::class)->middleware('throttle:password-forgot');
```

---

## Default Tiers (suggested baseline)

| Endpoint class | Anonymous | Free user | Pro user | Enterprise |
|---|---|---|---|---|
| Read (`GET`) | 30 / min | 120 / min | 600 / min | 3000 / min |
| Write (`POST/PUT/DELETE`) | 5 / min | 60 / min | 300 / min | 1000 / min |
| Auth | 5 / min per IP+email | — | — | — |
| Password reset | 2 / min per IP | 2 / min | 2 / min | 2 / min |
| Signup | 3 / hour per IP | — | — | — |
| OTP / 2FA | 5 / 5 min per user | — | — | — |
| File upload | 1 / min | 10 / min | 60 / min | 300 / min |
| Export / report | 1 / hour | 5 / hour | 30 / hour | 200 / hour |

Adjust per your domain; codify in config.

---

## Keying Strategy

### Authenticated requests

Key by **user ID** (or token ID for service tokens):

```php
Limit::perMinute(60)->by($request->user()->id);
```

### Anonymous requests

Key by IP, but be aware of:
- NAT / corporate proxies → many real users share one IP.
- Mobile carriers → entire region behind one IP.
- IPv6 → key by `/64` prefix, not full address.

```php
Limit::perMinute(60)->by(
    $request->user()?->id
        ?? $this->ipv6Prefix($request->ip())
        ?? $request->ip()
);
```

### Action-specific keys

For "X per resource per user" (e.g., 3 password attempts per email):

```php
Limit::perMinute(5)->by("login:{$request->input('email')}");
```

---

## Composite Limits

Multiple buckets must all pass:

```php
RateLimiter::for('auth', fn (Request $request) => [
    Limit::perMinute(5)->by($request->ip()),
    Limit::perMinute(10)->by($request->input('email') ?? $request->ip()),
    Limit::perHour(50)->by($request->ip()),
]);
```

Use for endpoints where one bucket isn't enough (e.g., spread attack across multiple emails from one IP).

---

## Programmatic Rate Limiting

For non-HTTP contexts (queue jobs, Artisan commands) or finer-grained control:

```php
$executed = RateLimiter::attempt(
    key: "send-sms:{$user->id}",
    maxAttempts: 5,
    callback: fn () => $this->sms->send($user, $message),
    decaySeconds: 60,
);

if (! $executed) {
    throw new RateLimitedException();
}
```

Or `tooManyAttempts()` / `hit()` for custom logic:

```php
if (RateLimiter::tooManyAttempts("send-sms:{$user->id}", 5)) {
    abort(429);
}

RateLimiter::hit("send-sms:{$user->id}", 60);
$this->sms->send($user, $message);
```

---

## Response Headers

Laravel sets these automatically when using `throttle` middleware:

```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 42
Retry-After: 13
```

For programmatic limits, set them yourself:

```php
return response()->json($body, 429)
    ->withHeaders([
        'Retry-After' => RateLimiter::availableIn($key),
        'X-RateLimit-Limit' => 5,
        'X-RateLimit-Remaining' => max(0, 5 - RateLimiter::attempts($key)),
    ]);
```

---

## 429 Response Body

```json
{
  "message": "Too many requests. Please try again in 13 seconds.",
  "code": "TOO_MANY_REQUESTS",
  "retry_after_seconds": 13
}
```

Localize the `message`; keep `code` stable for client logic.

---

## DDoS / Burst Protection

Application-level rate limiting is not a substitute for **edge / CDN protection** (Cloudflare, AWS WAF, fastly). Use both:

- **Edge**: blocks volumetric attacks before they reach Laravel.
- **Application**: enforces fair-use, prevents brute force, protects expensive paths.

For burst protection (short windows), use shorter buckets:

```php
RateLimiter::for('search', fn (Request $request) => [
    Limit::perSecond(2)->by($request->user()->id),     // burst
    Limit::perMinute(30)->by($request->user()->id),    // sustained
]);
```

---

## Monitoring

Log throttle events to surface abuse patterns:

```php
RateLimiter::for('auth', function (Request $request) {
    return Limit::perMinute(5)
        ->by($request->ip())
        ->response(function (Request $request) {
            Log::channel('security')->warning('Auth rate-limited', [
                'ip' => $request->ip(),
                'email' => $request->input('email'),
                'user_agent' => $request->userAgent(),
            ]);

            return response()->json([
                'message' => __('auth.throttle'),
                'code' => 'TOO_MANY_REQUESTS',
            ], 429);
        });
});
```

Alert when one IP / user trips limits repeatedly.

---

## Testing

```php
it('rate-limits after 5 login attempts', function () {
    for ($i = 0; $i < 5; $i++) {
        $this->postJson('/api/auth/login', [
            'email' => 'foo@example.com',
            'password' => 'wrong',
        ]);
    }

    $this->postJson('/api/auth/login', [
        'email' => 'foo@example.com',
        'password' => 'wrong',
    ])->assertStatus(429)
      ->assertHeader('Retry-After');
});

afterEach(function () {
    RateLimiter::clear('login:foo@example.com');
});
```

---

## Anti-Patterns

- ❌ Inline `throttle:60,1` strings scattered across routes — use named limiters.
- ❌ No rate limit on `/login`, `/register`, `/password/forgot`, `/api/contact`.
- ❌ Keying authenticated requests by IP only (NAT collisions).
- ❌ Same limit for all user tiers — burns paying customers.
- ❌ Returning `200` with `success: false` on rate-limit — use `429`.
- ❌ No `Retry-After` header — clients can't back off correctly.
- ❌ Disclosing whether the user exists in throttle messages.
- ❌ Trusting `X-Forwarded-For` without configuring `TrustProxies` middleware.
- ❌ Rate-limiting via in-memory store on multi-server deploys (use Redis).
- ❌ No logging when throttling triggers — can't detect attacks.
- ❌ Relying only on app-level throttling for DDoS — pair with edge protection.
