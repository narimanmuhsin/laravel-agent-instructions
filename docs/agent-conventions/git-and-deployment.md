# Git, PR Workflow & Deployment

Commit conventions, branch naming, code review checklist, environment management, deployment.

Loaded when committing, opening PRs, or deploying. Called from `agent-instructions.md` routing table.

---

## Branch Naming

Format: `{type}/{scope}-{short-description}`

| Type | Use |
|---|---|
| `feature/` | New functionality |
| `fix/` | Bug fix |
| `refactor/` | Code restructure, no behavior change |
| `chore/` | Tooling, deps, config |
| `docs/` | Documentation only |
| `test/` | Test-only changes |
| `hotfix/` | Production emergency, from `main` |

Examples:

```
feature/orders-cancel-flow
fix/auth-expired-token-redirect
refactor/extract-payment-action
chore/upgrade-larastan-3
```

- Lowercase, kebab-case.
- Include a ticket reference when relevant: `feature/PROJ-123-cancel-flow`.

---

## Commit Convention — Conventional Commits

Format: `{type}({scope}): {subject}`

```
feat(orders): add cancel endpoint with refund flow
fix(auth): handle expired tokens during password reset
refactor(payments): extract Stripe gateway behind interface
chore(deps): bump larastan to 3.0
docs(architecture): clarify Action vs Service distinction
test(orders): cover cancellation edge cases
```

| Type | Use |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `refactor` | No behavior change |
| `perf` | Performance improvement |
| `test` | Adding/updating tests |
| `docs` | Documentation only |
| `style` | Formatting only |
| `chore` | Tooling, deps |
| `build` | Build system changes |
| `ci` | CI config |
| `revert` | Reverts a previous commit |

### Subject rules

- Imperative mood: "add" not "added".
- Lowercase, no trailing period.
- ≤ 72 characters.
- Optional body explains **why**, not what.
- Optional `BREAKING CHANGE:` footer for breaking changes.

```
feat(api): bump orders endpoint to v2

v2 changes the response envelope from `success: true` to standard
JSON:API. v1 remains supported for 90 days per deprecation policy.

BREAKING CHANGE: response shape changed; clients must migrate.
```

---

## Pull Request Template

```markdown
## Summary
Brief description of what this PR does and why.

## Changes
- Bullet list of major changes
- One per concept

## Testing
- How to test manually
- Which automated tests were added

## Screenshots / Recordings
(For UI changes)

## Checklist
- [ ] Tests added/updated
- [ ] Documentation updated (if needed)
- [ ] No secrets / debug code committed
- [ ] Migrations reversible
- [ ] No breaking API changes (or documented in BREAKING CHANGES)
- [ ] Self-reviewed
- [ ] `pint --test` passes
- [ ] `phpstan analyse` passes
- [ ] `pest` passes
```

---

## Code Review Checklist

Reviewers verify:

**Correctness**
- [ ] Does it solve the stated problem?
- [ ] Are edge cases handled?
- [ ] Are error paths exercised by tests?

**Architecture**
- [ ] Right layer (Controller / Action / Service / Job)?
- [ ] No business logic in controllers / observers / middleware?
- [ ] Dependencies injected, not located?

**Readability**
- [ ] Methods ≤ 20 lines? Classes ≤ 250 lines?
- [ ] Names reveal intent?
- [ ] Guard clauses used; no deep nesting?
- [ ] No unnecessary comments?

**Types**
- [ ] All parameters and returns typed?
- [ ] `final` on classes by default?
- [ ] `declare(strict_types=1);` present?

**Security**
- [ ] Input validated via Form Request?
- [ ] Authorization via Policy/Gate?
- [ ] No secrets in code, no `env()` outside config?
- [ ] No sensitive data in logs / responses?

**Performance**
- [ ] No N+1?
- [ ] Lists paginated?
- [ ] Indexes on new query columns?
- [ ] Async for slow work?

**Testing**
- [ ] Coverage meaningful (not just lines)?
- [ ] External services mocked at boundary?
- [ ] Test names describe behavior?

---

## Environment

### `.env` rules

- **`.env`** committed: never (git-ignore it).
- **`.env.example`** committed: yes, with every key but no real secret values.
- Update `.env.example` in the **same PR** that adds a new env var.
- Group keys with comments:

```dotenv
# === App ===
APP_NAME=Laravel
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost

# === Database ===
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_DATABASE=
DB_USERNAME=
DB_PASSWORD=

# === Payments ===
PAYMENT_GATEWAY=stripe
STRIPE_KEY=
STRIPE_SECRET=
STRIPE_WEBHOOK_SECRET=
```

### Secrets management

- Production secrets: secret manager (AWS Secrets Manager, Vault, GCP Secret Manager) → injected at boot.
- Staging: same provider, separate namespace.
- Local dev: `.env.local` (also git-ignored).
- **Never** put real secrets in `.env.example`, CI logs, or commit history.
- Rotate on compromise; document rotation procedure.

---

## Deployment

### Pre-deploy checks

```bash
composer install --no-dev --optimize-autoloader
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan event:cache
```

- Run **after** dependencies are in place.
- Re-cache on every deploy.

### Migration safety

- Run `php artisan migrate --force` only after the new code is deployed.
- For zero-downtime: use the **expand–contract** pattern:
  1. **Expand**: add nullable columns / new tables (backward-compatible).
  2. **Deploy** new code that writes both old and new.
  3. **Backfill** data via Job.
  4. **Contract**: remove old columns in a later release.

### Zero-downtime deploys

- Use atomic deploys (symlink swap, `php artisan octane:reload`, container rolling update).
- Drain queue workers before swapping (`queue:restart`).
- Health check endpoints (`/up`) for load balancer.

### Post-deploy

```bash
php artisan migrate --force
php artisan queue:restart
php artisan horizon:terminate  # if using Horizon
```

### Rollback

- Tag releases (`v1.2.3`) before deploying.
- Migrations must be **reversible** for safe rollback.
- Document the rollback procedure per environment.

---

## Anti-Patterns

### Git / PR

- ❌ Commit messages like `"fix"`, `"wip"`, `"updates"`.
- ❌ Multi-purpose commits (mix `feat` + `refactor` + `fix`).
- ❌ Force-push to shared branches without coordination.
- ❌ Branches named `narimans-branch` / `temp` / `test`.
- ❌ Skipping CI checks by merging via admin override.
- ❌ Committing `.env`, real secrets, or build artifacts.

### Environment

- ❌ Hardcoded credentials in code "just for testing".
- ❌ Missing keys in `.env.example` when adding new env vars.
- ❌ Using prod secrets in staging.
- ❌ `APP_DEBUG=true` in production.
- ❌ Sharing `.env` files over chat / email.

### Deployment

- ❌ Running migrations before deploying compatible code.
- ❌ Skipping `config:cache` (or any cache) in production.
- ❌ Deploying without health checks.
- ❌ Irreversible migrations without a documented forward-fix.
- ❌ Direct DB edits on production.
