# Testing Standards

Pest (preferred) or PHPUnit. AAA structure. Mock at the boundary.

Loaded when writing tests. Called from `agent-instructions.md` routing table.

---

## Setup

- Use **Pest** (preferred) or **PHPUnit**.
- Place tests in:
  - `tests/Feature/` — HTTP + DB integration tests.
  - `tests/Unit/` — isolated unit tests.
- One test class per production class.
- Test file naming: `{ProductionClass}Test.php`.
- Test names describe **behavior**: `it_creates_an_order_with_valid_data()`.
- Follow **AAA** structure: Arrange / Act / Assert — separated by blank lines.

---

## Factories

- Use **factories** (`UserFactory`, `OrderFactory`) — never raw `DB::insert` in tests.
- Use `RefreshDatabase` for DB tests.
- Compose with `for()`, `has()`, `state()`.

```php
$order = Order::factory()
    ->for(User::factory()->state(['email' => 'foo@example.com']))
    ->has(OrderItem::factory()->count(3))
    ->create(['status' => OrderStatus::Pending()]);
```

---

## Mocking External Services

Mock at the **boundary** — HTTP clients, queues, mail, broadcasts, events.

```php
Http::fake([
    'api.stripe.com/*' => Http::response(['id' => 'ch_123'], 200),
]);

Queue::fake();
Mail::fake();
Bus::fake();
Event::fake([OrderPlaced::class]);
Notification::fake();
Storage::fake('s3');
```

---

## Coverage Targets

- **Critical paths**: 100% (auth, payment, checkout).
- **Overall**: ≥ 80%.
- **Actions and Services**: required to have unit tests.
- **Controllers**: feature tests covering status, body shape, auth, validation.

---

## Test Layering

| Layer | Test type | Verify |
|---|---|---|
| Action | Unit | Calls collaborators with right args, returns correct result |
| Service | Unit | Orchestrates Actions/Events as expected |
| Controller | Feature | HTTP status, response shape, auth, validation |
| Job | Unit | Delegates to Action; `failed()` handles error |
| Observer | Feature | Lifecycle hooks trigger expected effects |
| Policy | Unit | Authorization decisions for each role |
| Form Request | Feature | Validation rules + `authorize()` |
| Resource | Unit | Output shape matches contract |

---

## Pest examples

```php
use App\Actions\Orders\CreateOrderAction;
use App\Data\OrderData;
use App\Models\User;

it('creates an order for the user with provided items', function () {
    $user = User::factory()->create();
    $data = OrderData::from([
        'total' => 99.50,
        'items' => [
            ['product_id' => 1, 'qty' => 2],
            ['product_id' => 2, 'qty' => 1],
        ],
    ]);

    $order = app(CreateOrderAction::class)->execute($data, $user);

    expect($order->user_id)->toBe($user->id)
        ->and($order->items)->toHaveCount(2)
        ->and($order->status->is(OrderStatus::Pending))->toBeTrue();
});

it('rolls back when payment fails', function () {
    Event::fake();

    $action = app(CreateOrderAction::class);

    expect(fn () => $action->execute($data, $user))
        ->toThrow(PaymentDeclinedException::class);

    expect(Order::count())->toBe(0);
});

it('returns 422 when email is missing', function () {
    $response = $this->postJson('/api/v1/users', ['name' => 'Foo']);

    $response->assertStatus(422)
        ->assertJsonValidationErrors(['email']);
});
```

---

## Datasets (Pest)

Use datasets to test multiple inputs against the same expectation.

```php
it('rejects invalid phone numbers', function (string $phone) {
    $rule = new ValidPhoneNumber();
    $failed = false;
    $rule->validate('phone', $phone, function () use (&$failed) { $failed = true; });

    expect($failed)->toBeTrue();
})->with([
    'too short' => '+12',
    'letters' => '+1abc1234567',
    'empty' => '',
]);
```

---

## Anti-Patterns

- ❌ Asserting on private implementation details (`assertCalledOnce` everywhere).
- ❌ Tests depending on execution order or shared state.
- ❌ One huge `it_works()` covering 10 behaviors.
- ❌ Mocking the system under test.
- ❌ Skipping tests for "trivial" logic — that's where bugs hide.
- ❌ Hitting real external services (use `Http::fake()`, etc.).
- ❌ Using `sleep()` to wait for async work — use `Queue::fake()` and assert.
- ❌ Production fixtures committed in tests (use factories).
- ❌ No isolation: tests that pass alone but fail in suite.
