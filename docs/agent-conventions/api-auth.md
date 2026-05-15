# API Authentication

Sanctum, Passport, JWT — token management, scopes, lifecycle.

Loaded when working on API auth, tokens, login, or session security. Called from `agent-instructions.md` routing table.

---

## Pick One — Decision

| Need | Use |
|---|---|
| First-party SPA / mobile app | **Sanctum** |
| Simple API tokens for service-to-service or personal access | **Sanctum** (token abilities) |
| OAuth2 server (third-party apps consume your API) | **Passport** |
| Stateless JWT across microservices | **tymon/jwt-auth** or **Passport** with client credentials |
| Pure web sessions (cookie-based) | Laravel's built-in session auth |

**Default to Sanctum** unless you specifically need OAuth2.

---

## Sanctum — SPA Auth (cookie + CSRF)

For first-party SPAs on the same root domain.

### Setup

```php
// config/sanctum.php
'stateful' => explode(',', env('SANCTUM_STATEFUL_DOMAINS', 'localhost')),
'guard' => ['web'],
```

```php
// bootstrap/app.php
->withMiddleware(function (Middleware $middleware) {
    $middleware->statefulApi();
})
```

### Login flow

```php
final class LoginController
{
    public function __invoke(LoginRequest $request): JsonResponse
    {
        if (! Auth::attempt($request->only('email', 'password'), $request->boolean('remember'))) {
            throw ValidationException::withMessages(['email' => __('auth.failed')]);
        }

        $request->session()->regenerate();

        return response()->json(['user' => UserResource::make($request->user())]);
    }
}
```

- Client first fetches `/sanctum/csrf-cookie`, then POSTs to `/login`.
- Cookie is `HttpOnly`, `Secure`, `SameSite=Lax`.
- No bearer tokens involved — pure cookie auth.

---

## Sanctum — API Tokens (mobile / service)

For mobile apps, CLI tools, service-to-service.

### Issue

```php
$token = $user->createToken(
    name: 'iOS app — iPhone 15',
    abilities: ['orders:read', 'orders:write'],
    expiresAt: now()->addDays(30),
);

return response()->json(['token' => $token->plainTextToken]);
```

- **Always set `abilities`** — never grant `*`.
- **Always set `expiresAt`** — long-lived tokens are a footgun.
- The plain text token is **shown once**. Store hashed.

### Consume

Client sends `Authorization: Bearer {plainTextToken}`.

### Check abilities

```php
Route::middleware(['auth:sanctum', 'abilities:orders:write'])
    ->post('/orders', StoreOrderController::class);

// Or in code:
if (! $request->user()->tokenCan('orders:write')) {
    abort(403);
}
```

### Revoke

```php
$user->currentAccessToken()->delete();  // logout this device
$user->tokens()->delete();              // logout all devices
$user->tokens()->where('name', 'iOS')->delete();
```

### Lifecycle

- Set **expiration**: typical mobile token = 30 days; service token = 90 days.
- Implement a **refresh endpoint** if you want sliding expiration:
  ```php
  // POST /api/auth/refresh — exchange current token for a new one
  ```
- Force re-auth on **sensitive actions** (change email, delete account) — even with a valid token.

---

## Passport — OAuth2

Use when **third-party apps** consume your API.

- Authorization Code flow with PKCE for SPAs/mobile.
- Client Credentials for service-to-service.
- Personal Access Tokens for first-party (but prefer Sanctum for that).

Setup:

```bash
composer require laravel/passport
php artisan passport:install
php artisan passport:keys
```

Register guard:

```php
// config/auth.php
'guards' => [
    'api' => [
        'driver' => 'passport',
        'provider' => 'users',
    ],
],
```

Define scopes:

```php
// AuthServiceProvider::boot()
Passport::tokensCan([
    'orders:read' => 'Read orders',
    'orders:write' => 'Create and update orders',
]);
```

Lifecycle:

```php
Passport::tokensExpireIn(now()->addHours(2));
Passport::refreshTokensExpireIn(now()->addDays(14));
Passport::personalAccessTokensExpireIn(now()->addDays(30));
```

---

## Token Storage (client-side)

| Storage | Use |
|---|---|
| **HttpOnly cookie** (Sanctum SPA) | ✅ Best — inaccessible to JS, immune to XSS |
| **iOS Keychain / Android EncryptedSharedPreferences** | ✅ Best for native mobile |
| **`localStorage`** | ⚠️ Vulnerable to XSS — avoid for tokens |
| **`sessionStorage`** | ⚠️ Same as localStorage but session-scoped |
| **In-memory only** | ✅ Best for short-lived SPAs |

---

## Two-Factor Authentication (2FA)

Use **Laravel Fortify** (already includes 2FA flows) or `pragmarx/google2fa-laravel`.

- TOTP for app-based (Google Authenticator, Authy, 1Password).
- Backup codes (one-time, hashed in DB).
- SMS only as fallback — never primary (SIM-swap risk).
- Require 2FA re-entry for **sensitive operations** (password change, withdrawal).

---

## Password Reset

- Use Laravel's built-in `Password::sendResetLink()`.
- Tokens are single-use, time-limited (default 60 minutes).
- Always send via email link with signed URL.
- Rate-limit reset requests per email and per IP.
- Log every reset attempt (`security` channel — see `logging-config.md`).

---

## Standard Auth Endpoints

```
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/logout
POST   /api/auth/refresh
GET    /api/auth/me
POST   /api/auth/password/forgot
POST   /api/auth/password/reset
POST   /api/auth/email/verify/{id}/{hash}
POST   /api/auth/email/verification-notification
POST   /api/auth/2fa/enable
POST   /api/auth/2fa/confirm
POST   /api/auth/2fa/disable
POST   /api/auth/2fa/challenge
```

- Apply **rate limits** (see `rate-limiting.md`).
- Apply **CSRF** on stateful endpoints.
- **Don't** disclose whether an email exists in forgot-password responses.

---

## Audit Events to Log

Log to the `security` channel:

- Login success / failure (with IP, user-agent)
- Logout
- Password change
- 2FA enable / disable
- Token created / revoked
- Email change confirmed
- Account locked / unlocked
- Permission elevation

```php
Log::channel('security')->info('Login success', [
    'user_id' => $user->id,
    'ip' => $request->ip(),
    'user_agent' => $request->userAgent(),
]);
```

---

## Anti-Patterns

- ❌ Tokens without **expiration**.
- ❌ Tokens with **`*`** ability — grant minimum scopes.
- ❌ Storing plain text tokens in the DB (Sanctum hashes by default — don't override).
- ❌ Returning tokens in URLs (logged in proxies, browser history).
- ❌ Storing tokens in `localStorage` for sensitive apps.
- ❌ Same token type (PAT) for first-party and third-party.
- ❌ No rate limit on `/login`, `/register`, `/password/forgot`.
- ❌ Disclosing "email not found" vs "wrong password" — use generic "invalid credentials".
- ❌ Auto-login a user immediately after registration with no email verification.
- ❌ Long-lived refresh tokens never rotated.
- ❌ Skipping 2FA for admin / privileged accounts.
- ❌ Trusting `$request->user_id` from the body instead of `$request->user()->id`.
