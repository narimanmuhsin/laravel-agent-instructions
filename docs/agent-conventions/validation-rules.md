# Validation Rules

Form Requests + custom validation rules.

Loaded when working on input validation. Called from `agent-instructions.md` routing table.

---

## Form Requests

- Place in `app/Http/Requests/`.
- One Form Request per endpoint — never share across endpoints with different rules.
- Naming: verb + model + `Request` (`StoreUserRequest`, `UpdateOrderRequest`).
- Implement `authorize()`, `rules()`, optionally `messages()`, `attributes()`, `prepareForValidation()`.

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
            'role' => ['required', new EnumValue(UserRole::class)],
        ];
    }

    /** @return array<string, string> */
    public function messages(): array
    {
        return [
            'email.unique' => 'An account with this email already exists.',
        ];
    }

    /** @return array<string, string> */
    public function attributes(): array
    {
        return [
            'email' => 'email address',
        ];
    }

    protected function prepareForValidation(): void
    {
        $this->merge([
            'email' => strtolower($this->input('email', '')),
        ]);
    }
}
```

---

## Custom Validation Rules

- Place in `app/Rules/`.
- Generate with `php artisan make:rule RuleName`.
- Implement `Illuminate\Contracts\Validation\ValidationRule`.
- Naming: descriptive (`ValidPhoneNumber`, `StrongPassword`, `UniqueForUser`).
- One concern per rule; compose multiple rules in Form Requests.
- Provide clear, user-facing error messages.

```php
final class ValidPhoneNumber implements ValidationRule
{
    public function validate(string $attribute, mixed $value, Closure $fail): void
    {
        if (! preg_match('/^\+?[1-9]\d{7,14}$/', (string) $value)) {
            $fail('The :attribute must be a valid phone number.');
        }
    }
}
```

### Rule with parameters

```php
final readonly class UniqueForUser implements ValidationRule
{
    public function __construct(
        private string $table,
        private int $userId,
    ) {}

    public function validate(string $attribute, mixed $value, Closure $fail): void
    {
        $exists = DB::table($this->table)
            ->where('user_id', $this->userId)
            ->where($attribute, $value)
            ->exists();

        if ($exists) {
            $fail("The :attribute is already in use.");
        }
    }
}

// Usage:
'slug' => ['required', new UniqueForUser('projects', $request->user()->id)],
```

---

## Rule Composition

Combine rules in Form Requests — never combine logic inside a single rule:

```php
'password' => [
    'required',
    'string',
    'min:8',
    'confirmed',
    new StrongPassword(),
    new NotInPasswordHistory($user),
],
```

---

## Validating Enums

Use the bensampo package's rule:

```php
use BenSampo\Enum\Rules\EnumValue;

'status' => ['required', new EnumValue(OrderStatus::class)],
```

See `enums-bensampo.md`.

---

## Validating Nested / Array Input

```php
'items' => ['required', 'array', 'min:1'],
'items.*.product_id' => ['required', 'integer', 'exists:products,id'],
'items.*.quantity' => ['required', 'integer', 'min:1'],
```

---

## Anti-Patterns

- ❌ Inline validation in controller (`$this->validate($request, [...])`).
- ❌ Reusing one Form Request across `store` and `update` — they have different rules.
- ❌ Mixing authorization with validation rules in `rules()` — use `authorize()`.
- ❌ Custom rule that performs business logic (e.g., creating records).
- ❌ Vague error messages: `'The data is invalid.'`.
- ❌ Hardcoded magic numbers in rule constants — extract to config or constants.
