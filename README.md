# Laravel Agent Instructions

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?logo=laravel)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.4+-777BB4?logo=php)](https://www.php.net)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Stars](https://img.shields.io/github/stars/narimanmuhsin/laravel-agent-instructions?style=flat&logo=github)](https://github.com/narimanmuhsin/laravel-agent-instructions/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/narimanmuhsin/laravel-agent-instructions)](https://github.com/narimanmuhsin/laravel-agent-instructions/commits/main)
[![Discussions](https://img.shields.io/github/discussions/narimanmuhsin/laravel-agent-instructions)](https://github.com/narimanmuhsin/laravel-agent-instructions/discussions)

**Agents supported:**
[![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?logo=anthropic&logoColor=white)](https://www.claude.com/product/claude-code)
[![GitHub Copilot](https://img.shields.io/badge/GitHub_Copilot-24292F?logo=github&logoColor=white)](https://github.com/features/copilot)
[![Cursor](https://img.shields.io/badge/Cursor-000?logo=cursor&logoColor=white)](https://cursor.sh)
[![Windsurf](https://img.shields.io/badge/Windsurf-09B6A2?logoColor=white)](https://codeium.com/windsurf)
[![Aider](https://img.shields.io/badge/Aider-14B8A6)](https://aider.chat)

Production-grade coding standards for **Laravel 13 + PHP 8.4+**, written as instructions for AI coding agents (Claude Code, GitHub Copilot, Cursor, Windsurf, Aider, etc.).

The goal: give any agent enough context to produce code that is readable, reusable, secure, well-typed, and consistent — without re-explaining conventions in every prompt.

---

## What's inside

- **[`agent-instructions.md`](agent-instructions.md)** — the always-loaded core: top 10 non-negotiable rules, project structure, decision tree, naming quick reference, and a routing table to the sub-docs.
- **[`docs/agent-conventions/`](docs/agent-conventions/)** — 27 focused topic files. Agents load them on demand based on the current task.

The split keeps the always-loaded context small while letting agents pull in deep detail only when it's relevant.

---

## How to use it

Point your agent at `agent-instructions.md` as the primary context. It tells the agent which sub-doc to load for any given task.

**Claude Code** — copy `agent-instructions.md` into your project's `CLAUDE.md`, or reference it directly:

```text
@agent-instructions.md
```

**GitHub Copilot** — rename/copy `agent-instructions.md` to `.github/copilot-instructions.md`.

**Cursor / Windsurf** — add as a project rule (`.cursorrules` / Windsurf rules) or reference in your prompt.

**Any agent** — paste the contents of `agent-instructions.md` into the system/context window. When the agent starts work, it will load the relevant sub-doc from `docs/agent-conventions/` based on the task.

---

## File map

| Topic | File |
| --- | --- |
| Architecture (Action / Service / Job / Observer) | [`architecture.md`](docs/agent-conventions/architecture.md) |
| Naming conventions | [`naming.md`](docs/agent-conventions/naming.md) |
| PHP types, SRP methods, exceptions | [`php-and-types.md`](docs/agent-conventions/php-and-types.md) |
| Database, models, migrations, queries | [`database.md`](docs/agent-conventions/database.md) |
| Controllers, Form Requests, Resources, API versioning | [`http-api.md`](docs/agent-conventions/http-api.md) |
| Security, headers, exception rendering | [`security.md`](docs/agent-conventions/security.md) |
| API auth (Sanctum / Passport), tokens, 2FA | [`api-auth.md`](docs/agent-conventions/api-auth.md) |
| Roles, permissions, spatie/laravel-permission | [`permissions-roles.md`](docs/agent-conventions/permissions-roles.md) |
| Outbound HTTP, retries, circuit breaker | [`outbound-http.md`](docs/agent-conventions/outbound-http.md) |
| Rate limiting, throttling | [`rate-limiting.md`](docs/agent-conventions/rate-limiting.md) |
| Eager loading, caching, race conditions | [`performance-caching.md`](docs/agent-conventions/performance-caching.md) |
| Queues, Jobs, Events, Listeners, Observers | [`async.md`](docs/agent-conventions/async.md) |
| Testing (Pest / PHPUnit) | [`testing.md`](docs/agent-conventions/testing.md) |
| Enums (bensampo/laravel-enum) | [`enums-bensampo.md`](docs/agent-conventions/enums-bensampo.md) |
| Form Requests, custom validation rules | [`validation-rules.md`](docs/agent-conventions/validation-rules.md) |
| Logging, config patterns | [`logging-config.md`](docs/agent-conventions/logging-config.md) |
| DI, traits, comments policy, feature flags | [`support.md`](docs/agent-conventions/support.md) |
| File uploads, Storage, signed URLs | [`file-storage.md`](docs/agent-conventions/file-storage.md) |
| Notifications, Mailables | [`notifications-mail.md`](docs/agent-conventions/notifications-mail.md) |
| Localization (spatie/laravel-translatable) | [`localization.md`](docs/agent-conventions/localization.md) |
| Artisan commands, scheduler | [`console-scheduler.md`](docs/agent-conventions/console-scheduler.md) |
| Webhooks (inbound + outbound) | [`webhooks.md`](docs/agent-conventions/webhooks.md) |
| Dates, time zones, money, decimals | [`dates-and-money.md`](docs/agent-conventions/dates-and-money.md) |
| Git, branches, PR, env, deployment | [`git-and-deployment.md`](docs/agent-conventions/git-and-deployment.md) |
| Observability (Sentry, OTel, metrics) | [`observability.md`](docs/agent-conventions/observability.md) |
| Canonical code examples | [`code-examples.md`](docs/agent-conventions/code-examples.md) |
| What NOT to do | [`anti-patterns.md`](docs/agent-conventions/anti-patterns.md) |

---

## Core principles (TL;DR)

When rules conflict: **Correctness > Readability > SRP > Performance > Cleverness.**

Top non-negotiables (the full list is in `agent-instructions.md`):

1. `declare(strict_types=1);` at the top of every PHP file.
2. `final class` by default.
3. Form Requests validate; controllers never inline-validate.
4. Controllers return `JsonResource`, never raw Eloquent models.
5. `bensampo/laravel-enum` — no native PHP 8.1 `enum`.
6. `$fillable` whitelist only; never `$guarded = []`.
7. `config()` not `env()` outside `config/*.php`.
8. Business logic lives in Actions / Services; controllers stay thin.
9. Method ≤ 20 lines, class ≤ 250 lines, ≤ 4 params, nesting ≤ 3.
10. Constructor-inject dependencies — no `app()` / `resolve()` / facades in business code.

---

## Tooling assumed

Laravel Pint · Larastan/PHPStan (level 8 new, 6+ legacy) · Pest · spatie/laravel-data · bensampo/laravel-enum · spatie/laravel-translatable · spatie/laravel-permission.

CI gates: `composer validate --strict` · `pint --test` · `phpstan analyse` · `pest --coverage --min=80`.

---

## Customizing for your team

Fork it. The rules are opinionated — adjust the parts that don't fit your house style, but keep the **structure**: one always-loaded core + on-demand sub-docs. That's what keeps the agent's context budget small while still giving it deep references when it needs them.

When you change a rule, change it in one place. The core file links out to sub-docs, so there's no duplication to drift.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE).
