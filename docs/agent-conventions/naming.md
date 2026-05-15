# Naming Conventions

Names reveal **intent**. They describe **what**, not **how** or implementation details.

Loaded by `agent-instructions.md` routing table when working on naming any element.

---

## Full Convention Table

| Element | Convention | Example |
|---|---|---|
| Class | PascalCase, singular noun | `UserService`, `OrderRepository` |
| Interface | PascalCase, no `I` prefix | `PaymentGateway`, not `IPaymentGateway` |
| Trait | PascalCase, `Has`/`Is`/`Can` prefix or `-able` suffix | `HasUuid`, `Searchable` |
| Abstract class | PascalCase, `Abstract` prefix optional | `AbstractRepository` |
| Method | camelCase, verb-first | `createUser()`, `findById()` |
| Boolean method | `is`/`has`/`can`/`should` prefix | `isActive()`, `canEdit()` |
| Property | camelCase, noun | `$firstName`, `$createdAt` |
| Constant | SCREAMING_SNAKE_CASE | `MAX_RETRY_ATTEMPTS` |
| Enum class | PascalCase, singular noun | `OrderStatus`, `UserRole` |
| Enum case (constant) | PascalCase | `OrderStatus::Pending` |
| Database table | snake_case, plural | `users`, `order_items` |
| Database column | snake_case | `first_name`, `created_at` |
| Pivot table | snake_case, singular, alphabetical | `role_user`, `category_product` |
| Foreign key | `{singular_table}_id` | `user_id`, `order_id` |
| Route name | snake_case, dot-separated | `users.show`, `orders.items.store` |
| Route URL | kebab-case | `/order-items`, `/password-reset` |
| Blade file | kebab-case | `user-card.blade.php` |
| Config key | snake_case | `config('payments.default_gateway')` |
| Action class | verb + noun + `Action` | `CreateOrderAction`, `CancelSubscriptionAction` |
| Service class | noun + `Service` | `PaymentService`, `NotificationService` |
| Repository | model + `Repository` | `UserRepository` |
| Event | past tense | `UserRegistered`, `OrderCancelled` |
| Listener | verb + noun | `SendWelcomeEmail`, `LogOrderCreation` |
| Job | verb + noun + `Job` | `ProcessPaymentJob`, `SyncUserDataJob` |
| Observer | model + `Observer` | `UserObserver` |
| Policy | model + `Policy` | `OrderPolicy` |
| Request | verb + model + `Request` | `StoreUserRequest`, `UpdateOrderRequest` |
| Resource | model + `Resource` | `UserResource`, `OrderResource` |
| Exception | noun + `Exception` | `InsufficientBalanceException` |
| Middleware | verb-phrase, **no** `Middleware` suffix | `EnsureUserIsAdmin`, `LogRequestResponse` |
| Validation rule | adjective/noun | `ValidPhoneNumber`, `StrongPassword` |
| Migration (create) | `create_{table}_table` | `create_users_table` |
| Migration (add col) | `add_{column}_to_{table}_table` | `add_email_to_users_table` |
| Migration (drop col) | `remove_{column}_from_{table}_table` | `remove_email_from_users_table` |
| Migration (modify) | `modify_{column}_in_{table}_table` | `modify_email_in_users_table` |
| Migration (index) | `add_index_to_{table}_table` | `add_index_to_users_table` |
| Test class | PascalCase + `Test` | `UserServiceTest`, `OrderApiTest` |
| Test method | snake_case, descriptive | `it_creates_a_user_with_valid_data` |

---

## Universal Rules

- Names describe **what**, not **how**. `formatPhoneNumber` ✅, `regexReplacePhone` ❌.
- **No abbreviations** except universal ones (`id`, `url`, `api`, `db`, `http`, `dto`).
- Booleans never start with **negation**: `isVisible` ✅, `isNotHidden` ❌.
- **Plural** for collections/arrays, **singular** for single items.
- Avoid generic suffixes like `Manager`, `Handler`, `Processor` — they hide intent.
- Avoid vague verbs in methods: `process()`, `handle()` alone are weak unless they're well-defined contract methods (e.g., Job `handle()`).

---

## Examples

### ❌ Weak names

```php
$d = new DateTime();
function process($x) { ... }
class DataManager { ... }
$flag = true;
function check() { ... }
```

### ✅ Intent-revealing names

```php
$createdAt = CarbonImmutable::now();
function chargeOverdueInvoice(Invoice $invoice): PaymentResult { ... }
class InvoiceReminderScheduler { ... }
$isEligibleForRefund = true;
function isPaymentOverdue(Invoice $invoice): bool { ... }
```

---

## Anti-Patterns

- ❌ Hungarian notation: `$strName`, `$intCount`.
- ❌ Abbreviations: `$usr`, `$ctrl`, `$mgr`, `$cfg`.
- ❌ Negated booleans: `$isNotActive`, `$hasNoErrors`.
- ❌ Tautological names: `$userUser`, `OrderOrderService`.
- ❌ Implementation in name: `$userArray`, `$ordersList` (use `$users`, `$orders`).
- ❌ Vague class names: `Manager`, `Handler`, `Helper`, `Util` without specific noun.
