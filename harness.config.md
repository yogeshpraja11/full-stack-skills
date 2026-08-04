# Harness Config

> Tier: living · Owner: eng · Update when: the project's name, scopes, commands, paths, or branch model change

**The one file you fill in to adopt this harness.** Every skill and guide resolves project-specific
values from here instead of hardcoding them, so the same skills work on a Next.js app, a Django +
React repo, a Rails monolith, or a Turborepo with six apps.

Fill in the tables below. Leave a row as `—` and agents fall back to the **Default** column. If a
row is `—` and no default fits, an agent must **ask** rather than guess.

---

## 1. Project

| Key | Value | Default if `—` |
|---|---|---|
| Project name | `—` | the repo directory name |
| One-line description | `—` | — |
| Repo shape | `—` | `single-app` · other options: `monorepo`, `multi-repo` |
| Package manager | `—` | detected from the lockfile (`pnpm-lock.yaml` → pnpm, `package-lock.json` → npm, `yarn.lock` → yarn, `uv.lock` → uv, `poetry.lock` → poetry, `Gemfile.lock` → bundler, `go.sum` → go) |
| Primary languages | `—` | detected from the source tree |

## 2. Scopes

A **scope** is an independently workable slice of the repo — one product, one app, or the whole
repo when it is small. Scopes are what `/story-authoring`, `/story-impl`, `/epic-init`,
`/commit-proposal`, and `/worktree` are parameterised by.

Single-app project: keep one row named `app` and ignore the rest.

| Scope | Code paths | Story root | Dev command | Quality gate |
|---|---|---|---|---|
| `app` | `.` | `docs/stories/` | `—` | `—` |

> Add a row per product/app for a monorepo, e.g.
> `web` · `apps/web` · `docs/products/web/stories/` · `pnpm dev:web` · `pnpm check:web`.
> A `platform` / `shared` scope for cross-cutting package work is a common extra row.

## 3. Commands

Commands agents may run unattended. Anything not listed is not assumed to exist — an agent must
never claim a gate passed by running a command it invented.

| Purpose | Command | Notes |
|---|---|---|
| Install | `—` | |
| Run the app | `—` | |
| Quality gate (must pass before "done") | `—` | lint + typecheck + unit tests |
| Lint | `—` | |
| Typecheck | `—` | |
| Unit tests | `—` | |
| Integration tests | `—` | note any service/DB prerequisites |
| E2E tests | `—` | |
| Build | `—` | |
| DB migrate | `—` | |
| DB seed | `—` | |
| Codegen (API client, types, routes) | `—` | see §6 |

## 4. Branch & commit model

| Key | Value | Default if `—` |
|---|---|---|
| Base branch for new work | `—` | the repo's default branch |
| Branch naming | `—` | `<type>/<slug>` where type ∈ feat, fix, refactor, docs, test, chore, perf |
| Ticket ID in branch | `—` | none — omit the ticket scope from commit titles |
| Commit convention | `—` | Conventional Commits: `<type>(<scope>): <subject>` |
| Git is human-driven | `yes` | `yes` — agents propose commits and never push; set `no` only if you want agents committing directly |
| Worktree directory | `—` | sibling `<repo>-worktrees/` |

## 5. Documentation roots

| Concern | Path | Default if `—` |
|---|---|---|
| Product contracts | `—` | `docs/product/` (one file per domain) |
| Story packets | `—` | `docs/stories/` (per-scope override in §2) |
| Story-authoring rules | `docs/guides/story-authoring.md` | |
| Story template | `docs/templates/story.md` | |
| High-risk story template | `docs/templates/high-risk-story/` | |
| Architecture decisions (ADRs) | `—` | `docs/decisions/` (conventions in its README) |
| ADR template | `docs/templates/decision.md` | |
| Requirements (BRD/FRD/PRD) | `—` | `docs/requirements/` |
| Domain language | `CONTEXT-MAP.md` → per-context `CONTEXT.md` | |
| Test matrix | `docs/TEST_MATRIX.md` | |
| Harness backlog | `docs/HARNESS_BACKLOG.md` | |
| Issue tracker | `—` | local markdown under `.scratch/<feature>/` — see `docs/agents/issue-tracker.md` |

## 6. Workflow toggles

| Toggle | Value | What it changes |
|---|---|---|
| Story-first | `ask` | `always` · `ask` · `never`. Whether a feature needs a written story before implementation. |
| Contract-first | `—` | `yes` when the API contract (DTOs/schema/OpenAPI) is designed and approved before BE logic and FE work start in parallel. Sets the task vocabulary in stories. |
| Generated code | `—` | Paths that are generated and must never be hand-edited, e.g. `src/__generated__/`, `**/routeTree.gen.ts`, `schema.d.ts`. Regenerate instead. |
| Browser validation | `—` | `yes` if user-facing stories must be verified in a real browser (see the `playwright-cli` skill). |
| Test strategy doc | `—` | Path to the doc that decides which test layer proves what. |

## 7. Environment & services

| Key | Value |
|---|---|
| Env file layout | `—` |
| Config access rule | `—` (e.g. "backend reads env through `ConfigService` only; never `process.env` in app code") |
| Local services | `—` (e.g. `docker compose up -d` → postgres, redis) |
| API docs URL | `—` (e.g. `http://localhost:4000/docs`) |

## 8. Coding standards preset

Which rule set applies. Presets live in `docs/guides/presets/`; the active one is summarised in
`AGENTS.md §2` and detailed in `docs/guides/coding-standards.md`.

| Key | Value |
|---|---|
| Active preset | `—` (e.g. `typescript-fullstack`, or `none` and write your own) |
| Deviations from the preset | `—` |

---

## Filling this in

Two ways:

- **Interview** — ask an agent to run `/harness-init` (or just "set up the harness config"); it will
  read the repo, propose values, and ask about anything it cannot infer.
- **By hand** — replace every `—` you care about. Partial is fine; agents ask about the gaps.

A worked, fully-filled example of a harness on a real project is in `examples/reference-project/`.
