# Security & Error Handling

Authentication, authorization, input sanitization, secrets, and custom exceptions.

Loaded when working on security-sensitive code, auth flows, or exception handling. Called from `agent-instructions.md` routing table.

---

## Input & Output

- **Never** trust user input; always validate via Form Requests.
- Use **prepared statements** via Eloquent/Query Builder; never interpolate user input into SQL.
- Use Laravel's built-in **CSRF**, **XSS escaping** (Blade `{{ }}`), and **encryption**.
- Apply **`->withTrashed()`** intentionally; never by default in user-facing queries.

---

## Secrets & Configuration

- Store secrets in `.env`; **never** commit secrets.
- Use **`config()`** in business code; `env()` lives only in `config/*.php`.
- Production caches config (`php artisan config:cache`) — direct `env()` calls break.
- Use **`Crypt::encryptString()`** for at-rest sensitive data.

---

## Authentication & Authorization

- Apply **authorization** at the boundary: Policies, Gates, or `authorize()` in Form Requests.
- Follow **principle of least privilege** for DB users, API tokens, role permissions.
- **Hash passwords** with `Hash::make()` (bcrypt/argon2); never md5/sha1.
- Use **rate limiting** on auth, password reset, OTP, and expensive endpoints.
- Trust `$request->user()->id` — **never** `$request->user_id` from input.
- Log authentication events: login, logout, password change, 2FA enable/disable.

---

## File Uploads

- Validate **MIME type**, **extension**, **size**, and (if user-facing) virus scan.
- **Sanitize filenames** — never use raw user-supplied filenames on the filesystem.
- Store uploads outside the public webroot when sensitive; use signed URLs for access.

---

## Tokens & Signatures

- Use **timing-safe comparison** (`hash_equals`) for tokens and signatures.
- Verify webhook signatures before processing payloads.
- Rotate API tokens regularly; revoke on suspicion.

---

## Security Headers

Set on responses (via middleware or config):

- `Strict-Transport-Security` (HSTS)
- `Content-Security-Policy` (CSP)
- `X-Frame-Options: DENY`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`

---

## Custom Exceptions

- Place in `app/Exceptions/`.
- Naming: noun + `Exception` (`InsufficientBalanceException`, `OrderNotCancellableException`).
- Extend `Exception`, `RuntimeException`, or `DomainException`.
- Implement `Renderable` for exceptions that produce HTTP responses.
- Carry **structured context** as readonly props.
- Use `report()` for non-fatal logging.
- Use `abort(404)` / `abort(403)` helpers for quick HTTP errors.

### Exception hierarchy template

```
DomainException                # base for business-rule violations
├── OrderException
│   ├── OrderAlreadyPaidException
│   └── OrderNotCancellableException
└── PaymentException
    ├── InsufficientBalanceException
    └── PaymentGatewayException
```

### Renderable example

```php
final class InsufficientBalanceException extends DomainException implements Renderable
{
    public function __construct(
        public readonly User $user,
        public readonly int $required,
        public readonly int $available,
    ) {
        parent::__construct("Insufficient balance: required {$required}, available {$available}");
    }

    public function render(Request $request): JsonResponse
    {
        return response()->json([
            'message' => 'Insufficient balance to complete this transaction.',
            'code' => 'INSUFFICIENT_BALANCE',
            'required' => $this->required,
            'available' => $this->available,
        ], Response::HTTP_PAYMENT_REQUIRED);
    }
}
```

### Consistent error envelope

```json
{
  "message": "Human-readable error message",
  "errors": { "field": ["Validation error"] },
  "code": "ERROR_CODE"
}
```

---

## Production Response Safety

- **Never** expose stack traces, SQL, file paths, or credentials in production responses.
- Render generic error messages for 5xx in production.
- Log full details server-side with correlation IDs.

---

## Anti-Patterns

- ❌ `DB::select("SELECT * FROM users WHERE id = $id")` — SQL injection.
- ❌ `{!! $userInput !!}` in Blade — XSS.
- ❌ `env('STRIPE_KEY')` outside `config/*.php` — breaks `config:cache`.
- ❌ Returning password hashes or tokens in API responses.
- ❌ Logging tokens, passwords, full card numbers, or unredacted PII.
- ❌ Storing plaintext secrets in DB.
- ❌ Trusting `$request->user_id` instead of `$request->user()->id`.
- ❌ Skipping rate limits on auth endpoints.
- ❌ Comparing tokens with `===` instead of `hash_equals()`.
- ❌ Empty `catch` blocks that silently swallow security exceptions.
