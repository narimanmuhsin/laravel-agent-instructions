# Permissions & Roles

Authorization model using `spatie/laravel-permission` + Laravel Policies.

Loaded when working on roles, permissions, or authorization logic. Called from `agent-instructions.md` routing table.

---

## Mental Model

- **Permission** = a single action (`orders.create`, `users.delete`, `reports.export`).
- **Role** = a named bundle of permissions (`admin`, `editor`, `support`).
- A **User** has roles → derives permissions; can also have **direct permissions**.
- **Policies** check business-rule authorization given the user's permissions.

```
User → Roles → Permissions
       ↓        ↓
       └→ Direct Permissions ─→ Policy.canX() → allow / deny
```

---

## Setup

```bash
composer require spatie/laravel-permission
php artisan vendor:publish --provider="Spatie\Permission\PermissionServiceProvider"
php artisan migrate
```

On the User model:

```php
use Spatie\Permission\Traits\HasRoles;

final class User extends Authenticatable
{
    use HasRoles;
    // ...
}
```

---

## Naming Conventions

### Permissions

Format: `{domain}.{action}` — lowercase, dot-separated, snake_case within parts.

```
orders.view
orders.create
orders.update
orders.delete
orders.refund
users.invite
users.suspend
reports.export
billing.manage
```

- Use **specific actions**, not CRUD abstractions like `manage`.
- Group by **domain**, not by role.
- Plural for resource domain (`orders`, not `order`).
- One permission per discrete capability.

### Roles

Format: snake_case, descriptive role names.

```
admin
super_admin
editor
support
customer
billing_manager
```

- Avoid hierarchical names (`level_3`) — use intent (`editor`).
- Keep the number of roles small (< 10 ideally).

---

## Seeding

Always seed permissions and roles via a dedicated seeder. **Never** create them ad-hoc from the UI in code paths.

```php
final class RolesAndPermissionsSeeder extends Seeder
{
    public function run(): void
    {
        app(PermissionRegistrar::class)->forgetCachedPermissions();

        $permissions = [
            'orders.view', 'orders.create', 'orders.update', 'orders.delete', 'orders.refund',
            'users.invite', 'users.suspend',
            'reports.export',
            'billing.manage',
        ];

        foreach ($permissions as $name) {
            Permission::firstOrCreate(['name' => $name, 'guard_name' => 'web']);
        }

        $admin = Role::firstOrCreate(['name' => 'admin', 'guard_name' => 'web']);
        $admin->syncPermissions($permissions);

        $support = Role::firstOrCreate(['name' => 'support', 'guard_name' => 'web']);
        $support->syncPermissions(['orders.view', 'users.invite']);
    }
}
```

Run on every deploy via post-deploy command — idempotent (`firstOrCreate`, `syncPermissions`).

---

## Assigning Roles & Permissions

```php
// Roles
$user->assignRole('admin');
$user->syncRoles(['editor', 'support']);
$user->removeRole('editor');

// Direct permissions (use sparingly — prefer roles)
$user->givePermissionTo('reports.export');
$user->revokePermissionTo('reports.export');
```

---

## Checking — in Code

Prefer **Policies** in business code; use direct checks at the auth boundary (middleware / Form Request).

```php
// Direct check (Form Request authorize())
public function authorize(): bool
{
    return $this->user()->can('orders.refund');
}

// Or via role
if ($user->hasRole('admin')) { ... }

// Combined
if ($user->hasAnyRole(['admin', 'billing_manager'])) { ... }
```

### Policy Integration

```php
final class OrderPolicy
{
    public function view(User $user, Order $order): bool
    {
        return $user->can('orders.view') && (
            $user->id === $order->user_id || $user->hasRole('admin')
        );
    }

    public function refund(User $user, Order $order): bool
    {
        return $user->can('orders.refund') && $order->isRefundable();
    }
}
```

Policies own **business rules** (ownership, state checks); permissions own **capabilities**. Always combine both.

---

## Routes & Middleware

```php
Route::middleware(['auth', 'role:admin'])
    ->prefix('admin')
    ->group(function () {
        // admin-only routes
    });

Route::post('/orders/{order}/refund', RefundOrderController::class)
    ->middleware('can:refund,order');
```

---

## Blade

```blade
@can('orders.create')
    <a href="{{ route('orders.create') }}">{{ __('orders.create_button') }}</a>
@endcan

@role('admin')
    <x-admin-tools />
@endrole

@hasanyrole('admin|billing_manager')
    <x-billing-panel />
@endhasanyrole
```

---

## Multi-Tenancy / Per-Team Permissions

For per-team or per-tenant permissions, enable team support in `config/permission.php`:

```php
'teams' => true,
```

Then set context:

```php
app(PermissionRegistrar::class)->setPermissionsTeamId($team->id);
```

Better: wrap in a middleware that sets team context from the request, before permission checks.

---

## Cache

`spatie/laravel-permission` caches permissions in memory and via `cache.permission` store.

- TTL configured in `config/permission.php` (default 24h).
- **Invalidate** after role/permission mutations:

```php
app(PermissionRegistrar::class)->forgetCachedPermissions();
```

- Always invalidate in seeders and admin tooling.

---

## Exposing to the Frontend

For SPAs that need to enable/disable UI elements:

```php
// In UserResource::toArray()
return [
    'id' => $this->id,
    'name' => $this->name,
    'roles' => $this->roles->pluck('name'),
    'permissions' => $this->getAllPermissions()->pluck('name'),
];
```

- **Never trust** frontend permission checks — they're UX, not security.
- Always re-check on the server.

---

## Audit / Logging

Log every **permission elevation** event to the `security` channel:

```php
Log::channel('security')->info('Role assigned', [
    'target_user_id' => $target->id,
    'role' => 'admin',
    'assigned_by_user_id' => $request->user()->id,
    'ip' => $request->ip(),
]);
```

Mirror events for `removeRole`, `givePermissionTo`, `revokePermissionTo`.

---

## Anti-Patterns

- ❌ Permission names with vague verbs (`manage`, `access`) — be specific.
- ❌ Roles encoded as ints in the user table (`role: 1`) — use spatie's relation tables.
- ❌ Checking roles inside business logic everywhere — use Policies.
- ❌ Hardcoded `if ($user->id === 1)` for super-admin — assign a `super_admin` role.
- ❌ Frontend permissions as the only check.
- ❌ Granting `*` or wildcard permissions — explicit list only.
- ❌ Creating permissions / roles at runtime from user input.
- ❌ Forgetting to clear the cache after seed/migration changes.
- ❌ Tight coupling between role name and code (`if ($user->hasRole('lvl3'))`) — check permissions instead.
- ❌ No audit log when sensitive permissions are granted.
- ❌ One mega-role with everything (`super_admin`) used as a workaround — design proper roles.
