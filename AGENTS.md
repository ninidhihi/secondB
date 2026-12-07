# AGENTS.md

Constitution for every agent working in secondB (Claude Code and Antigravity). Architecture decisions live in [HANDOVER_DECISION.md](HANDOVER_DECISION.md), and the module map in [docs/GRAPH.md](docs/GRAPH.md). Read both before changing a package boundary, the schema, or a domain interface.

## Invariants

- **$0 cost.** Use only browser compute and Cloudflare free tiers (Pages, Workers, D1, R2). Every capability ships as client-side code or a free-tier binding.
- **Local-first privacy.** Personal data lives in the device's SQLite database and OPFS. Data leaves the device only as an explicitly published map, or later as AES-256-GCM ciphertext for sync.
- **UX is a gate.** Every UI change meets the [UX budgets](#ux-budgets), respects `prefers-reduced-motion`, meets WCAG 2.2 AA, and works by touch on a phone.

## Code craft

- **Self-documenting code.** Intent lives in names, types and small functions. Source files contain **zero comments**: no inline, block, doc or TODO comments, and no `eslint-disable` directives. When code needs explaining, rename or extract until it doesn't.
- **Deep modules.** Narrow, pure interfaces over rich internals. The domain is a plain readonly data model. Side effects stay in adapters at the edges.
- **SOLID, restrained.** Depend on `packages/domain` interfaces and wire concrete adapters only in `apps/web`. Write the simplest idiomatic code a staff engineer would: no wrapper layers, factories or abstractions without a second caller.
- **Strict types.** `strict`, `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes` are on. Model unknown input as `unknown` and narrow it with valibot or type guards. `any` is banned.
- **Delete on replace.** When code is superseded, remove it in the same commit, along with its imports, types, helpers, tests, config, and the tables or columns it used (through a new migration). Leave no shims, aliases or tombstones.
- **Schema hygiene.** Use plural `snake_case` table names and `<entity>_id` foreign keys. Every relationship has an explicit FK with an `ON DELETE` rule. Enums are `CHECK` constraints. Every lookup path has an index. Migrations are forward-only, numbered SQL files and are never edited after merge.

## Testing

- **Red-green-refactor** through the `tdd` skill for every behaviour.
- Tests exercise **real engines**: SQLite-WASM (in memory under Node, OPFS in Vitest browser mode), the real intelligence algorithms on note fixtures, and the real snapshot validator. Fake only the network edges (`fetch`, Cloudflare bindings through Miniflare).
- Tests assert behaviour through public interfaces, never internals.

## Ownership

| Claude Code | Antigravity |
|---|---|
| `packages/domain`, `packages/storage`, `packages/graph-intelligence`, `packages/published-map`, `workers/share-api`, root config | `apps/web`, `packages/graph-viewport`, `packages/capture` |

- An agent edits only the packages it owns. A change to an interface goes in its own `packages/domain` PR, merged before any work depends on it.
- Each dependency addition is its own commit. After rebasing, regenerate `pnpm-lock.yaml` with `pnpm install` rather than merging it by hand.

## UX budgets

Measured on a mid-range Android phone over throttled 4G. CI fails on any regression.

| Moment | Budget |
|---|---|
| Viewer first graph visible (LCP) | < 1.0 s |
| Installed app usable | < 1.5 s |
| Capture → note visible | < 50 ms (optimistic) |
| Interaction latency (INP) | < 100 ms |
| Graph pan, zoom and pinch at 5,000 nodes | 60 fps |
| Main bundle, gzipped | ≤ 200 KB |
| Viewer bundle, gzipped | ≤ 150 KB |

## Workflow

1. **Branch per slice** from `main`: `feat/<slice>`, `fix/<topic>` or `chore/<topic>`.
2. **Atomic commits** at each green unit, using Conventional Commits.
3. **Full gate run before every push:** `pnpm check` (typecheck, lint, knip, dependency-cruiser, unit and browser tests, size-limit). Once the slice has UI, also run Playwright end-to-end and Lighthouse.
4. **Reviewer gate.** Run the `reviewer` subagent ([.claude/agents/reviewer.md](.claude/agents/reviewer.md)) on the branch diff. Fix every finding, re-run it until it reports `PASS`, and post the verdict on the PR.
5. **Merge** by rebase onto `main` only when every check is green and the reviewer reports `PASS`.
