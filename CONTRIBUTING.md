# Contributing

Thanks for considering a contribution. These instructions are opinionated by design — they exist to give AI agents a consistent target. PRs are welcome when they sharpen, correct, or extend the rules in a way that survives across projects.

## What belongs here

- **Yes** — clarifying an ambiguous rule, fixing a wrong example, adding a missing convention that recurs across Laravel projects, or filling a gap in the routing table.
- **No** — team- or project-specific conventions (fork it instead), highly experimental patterns, vendor lock-in to packages outside the existing stack.

## Layout rules

- **Top file (`agent-instructions.md`)** is always loaded by the agent. Keep it lean. Add detail to a sub-doc and link from the routing table instead of expanding the core.
- **Sub-docs (`docs/agent-conventions/*.md`)** — one topic per file. If a new topic doesn't fit any existing file, propose a new sub-doc and add a row to the routing table in `agent-instructions.md`.
- Cross-link between sub-docs with relative paths so the agent can follow references on its own.

## File style

- Markdown only. No HTML unless absolutely necessary.
- Lead each section with the rule. Then show a short do/don't example. Then the rationale.
- Examples should be the smallest snippet that demonstrates the rule. No full Laravel apps.
- Avoid duplicating content between files. Link instead.

## Proposing a change

1. Fork and create a topic branch.
2. Make the change in the smallest possible diff. If you're adding a new convention, add it to **one** sub-doc and link from the core only if it's globally relevant.
3. Open a PR with:
   - **What** changed and **why** (link the upstream Laravel/PHP doc or the failure pattern that motivated it).
   - A before/after snippet if the rule has a code example.
4. If the change touches the always-loaded core, justify why it can't live in a sub-doc instead.

## Local check

There's nothing to compile. Before opening a PR, just make sure:
- Markdown renders correctly on GitHub.
- All relative links resolve.
- The routing table in `agent-instructions.md` matches the actual files in `docs/agent-conventions/`.

## License

By contributing you agree your changes are licensed under the [MIT License](LICENSE).
