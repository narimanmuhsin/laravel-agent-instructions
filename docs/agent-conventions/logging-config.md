# Logging & Configuration

Structured logging + config file patterns.

Loaded when working on logging or configuration. Called from `agent-instructions.md` routing table.

---

## Log Levels

Use the appropriate level — agents commonly over-use `error`.

| Level | When to use |
|---|---|
| `emergency` | System is unusable. |
| `alert` | Immediate action required (e.g., data loss imminent). |
| `critical` | Critical conditions (e.g., component unavailable). |
| `error` | Runtime errors that don't require immediate action. |
| `warning` | Unusual but non-error events (e.g., deprecated feature used). |
| `notice` | Normal but significant events. |
| `info` | Routine business events (login, order placed). |
| `debug` | Detailed dev-only info. |

---

## Structured Logging

Always include context as an array.

```php
Log::error('Payment failed', [
    'user_id' => $user->id,
    'order_id' => $order->id,
    'amount' => $amount,
    'currency' => $currency,
    'error' => $exception->getMessage(),
]);
```

- Use **structured logging** for machine-parseable output (JSON via `Monolog\Formatter\JsonFormatter`).
- Include a **correlation ID** for distributed traces (request ID, job ID).

---

## Channels

Configure **separate channels** for distinct concerns:

- `payments`
- `api`
- `queue`
- `security` (auth events)
- `audit` (mutation events)

```php
Log::channel('payments')->info('Charge succeeded', ['order_id' => $order->id]);
```

Configure per-environment log levels (debug in dev, warning+ in prod) in `config/logging.php`.

---

## What NOT to Log

- ❌ Passwords, password hashes
- ❌ API tokens, session tokens
- ❌ Credit card numbers, CVVs (full PAN)
- ❌ Government IDs (SSN, etc.)
- ❌ Unredacted PII (email may be OK; phone, address, DOB redact)
- ❌ Request bodies that may contain any of the above

When in doubt, **redact** rather than log raw.

---

## Configuration Patterns

- Place custom config in `config/`.
- Descriptive filenames: `config/payments.php`, `config/features.php`, `config/services.php` (Laravel default).
- Always provide sensible **defaults**: `env('KEY', 'default')`.
- Access via **`config('file.key')`** — never `env()` outside config files.
- Cache config in production: `php artisan config:cache`.
- Group related settings; document keys with comments.

### Example

```php
// config/payments.php
return [
    'default_gateway' => env('PAYMENT_GATEWAY', 'stripe'),
    'currency' => env('PAYMENT_CURRENCY', 'USD'),

    'gateways' => [
        'stripe' => [
            'key' => env('STRIPE_KEY'),
            'secret' => env('STRIPE_SECRET'),
            'webhook_secret' => env('STRIPE_WEBHOOK_SECRET'),
        ],
    ],

    'retry' => [
        'max_attempts' => env('PAYMENT_RETRY_MAX', 3),
        'backoff_seconds' => [30, 60, 120],
    ],
];
```

Access:

```php
$gateway = config('payments.default_gateway');
$stripeKey = config('payments.gateways.stripe.key');
```

---

## Anti-Patterns

- ❌ `env('STRIPE_KEY')` outside `config/*.php` (breaks `config:cache`).
- ❌ Hard-coded values in code that should be config (`max_attempts = 3`).
- ❌ Empty `Log::error('something failed')` with no context.
- ❌ Logging entire request bodies without sanitization.
- ❌ Mixing log levels (`Log::error` for a routine event).
- ❌ One log channel for everything — separate concerns.
- ❌ `dd()` / `dump()` left in production code.
- ❌ `var_dump`-style debug output instead of structured logs.
