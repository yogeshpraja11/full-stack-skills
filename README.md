# Full-Stack Agent Harness

> Tier: stable · Owner: eng · Update when: project scope or the harness's contents change

A stack-agnostic operating harness for building full-stack products with coding agents.

**The app is what users touch. The harness is what agents touch.** This repo ships the harness:
an agent entry point, a feature-intake gate with risk lanes, story packets, decision records, a
test matrix, and a set of skills that drive the write-a-story → implement → review → commit loop.

It carries no product code and no opinion about your stack. Drop it into a Next.js app, a Django +
React repo, a Rails monolith, or a twelve-app Turborepo; fill in one config file; go.

## Adopt it in three steps

1. **Copy the harness into your project** — `AGENTS.md`, `CLAUDE.md`, `harness.config.md`,
   `CONTEXT-MAP.md`, `docs/`, `.agents/`, `.claude/`. (Or start your project from this repo.)
2. **Fill in [`harness.config.md`](./harness.config.md)** — the one file that carries your project's
   name, scopes, commands, paths, and branch model. Every skill and guide reads it, so nothing else
   needs to know your stack. Run `/harness-init` and an agent will interview you and fill it in.
3. **Start working** — `/epic-init` → `/story-authoring` → `/story-impl` → `/story-review` →
   `/commit-proposal`.

> 📖 **[`USAGE.md`](./USAGE.md) is the in-depth guide** — full setup, which files you edit, which
> skills you invoke vs which the agent reaches for on its own, the build flow stage by stage, a
> worked example, and troubleshooting. Start there.

## What's inside

| Path | What |
|---|---|
| `AGENTS.md` | Agent entry point: routing, hard rules, task loop, git policy |
| `CLAUDE.md` | Claude Code shim — imports `AGENTS.md`, indexes the skills |
| `harness.config.md` | **The one file you fill in.** Project name, scopes, commands, paths, branch model |
| `SCOPE.AGENTS.template.md` | Template for a per-app/per-product `AGENTS.md` in a monorepo |
| `CONTEXT-MAP.md` | Domain-language index → per-context `CONTEXT.md` files |
| `CONTRIBUTING.md` | Branch → environment model, release and hotfix flow |
| `SPEC.TEMPLATE.md` | Template for the spec that seeds a new project |
| `docs/` | The knowledge base — see below |
| `.agents/skills/` | The skills (harness workflow + planning + engineering + frontend design) |
| `.claude/` | Hooks and settings for Claude Code |
| `examples/reference-project/` | A frozen, fully filled-in harness from a real project — read it, then delete it |

### `docs/`

| Path | What |
|---|---|
| `HARNESS.md` | The human ↔ agent operating model |
| `FEATURE_INTAKE.md` | How a prompt becomes tiny / normal / high-risk work |
| `ARCHITECTURE.md` | Layering, boundaries, and the rules that survive any stack |
| `TEST_MATRIX.md` | Living map of behaviour → proof |
| `HARNESS_BACKLOG.md` | Harness gaps found while working |
| `GLOSSARY.md` | Shared terms |
| `product/` | Product contracts, one file per domain — starts empty by design |
| `guides/` | Operational guides: folder structure, coding standards, tech stack, commands, migration, story authoring, implementation workflow, codegraph |
| `guides/presets/` | Opt-in coding-standard rule sets (e.g. `typescript-fullstack`) |
| `templates/` | Spec intake, story, high-risk story, decision, validation report |
| `stories/` | Story packets and backlog |
| `decisions/` | ADRs — append-only and numbered |
| `agents/` | How skills consume this repo: issue tracker, triage labels, domain docs |

## The loop

```text
prompt
  → /harness-init         (once, per project)
  → intake: classify + pick a risk lane      docs/FEATURE_INTAKE.md
  → /epic-init            goals, then one-line stories
  → /story-authoring      one story packet, ACs, validation plan
  → /worktree             optional: isolated branch + env + ports
  → /story-impl           implement → validate → fix, max 3 rounds
  → /story-review         gate before Done (human confirms)
  → /commit-proposal      propose → approve → commit
  → /handoff              end-of-session context + changed files
```

Two outputs from every task: a **product delta** (code, tests, contracts, product docs) and a
**harness delta** (docs, templates, validation expectations, decisions) that makes the next task
easier. The harness grows from friction.

## Ground rules worth knowing up front

- **Git is human-driven.** Agents never push. They propose commits and wait for approval.
- **Agents never mark a story Done.** They report that ACs are met; a human flips the status.
- **No claiming unrun commands.** If a validation command does not exist yet, that is a finding, not
  a pass.
- **Nothing is scaffolded ahead of a story.** Folders, CI, and infrastructure arrive when a story
  needs them.

## Frontend design

The harness has no opinion about your stack, but it does have one about UI quality. Two vendored
design skills cover it, split by surface:

| Skill | Surface | What it is |
|---|---|---|
| `/impeccable` | Product UI — dashboards, app shells, components, forms, onboarding | A design *system*: 23 sub-commands (`critique`, `audit`, `polish`, `animate`, `typeset`…), a deterministic anti-slop detector, optional Live Mode. Writes `PRODUCT.md` + `DESIGN.md` as durable design truth |
| `/taste-skill` | Landing pages, portfolios, marketing sites, one-shot redesigns | A single-pass anti-slop generator. Reads the brief, states a design read, then builds. No state, no setup |

Both slot into `/story-impl`; neither replaces `/story-authoring` or the `/story-review` gate.
`/prototype` still answers *which direction* — these answer *make it good*. Full guidance:
[`USAGE.md` § Frontend & design](./USAGE.md#frontend--design--the-agent-reaches-for-these-on-any-ui-work).

> `/impeccable`'s pre-edit hook and Live Mode are **opt-in and deliberately not wired here** — both
> touch `.claude/settings.json` or start a local server, so a human installs them. See
> `.agents/skills/impeccable/reference/hooks.md` and `reference/live-setup.md`.

## Credits

The engineering, planning, and discovery skills are vendored from
[mattpocock/skills](https://github.com/mattpocock/skills). The frontend design skills are vendored
from [pbakaus/impeccable](https://github.com/pbakaus/impeccable) (Apache-2.0) and
[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) (MIT) — each keeps its upstream
`LICENSE` alongside its `SKILL.md`. The harness workflow skills
(`/harness-init`, `/epic-init`, `/story-*`, `/commit-proposal`, `/worktree`) and all the docs are
this repo's own.

[`skills-lock.json`](./skills-lock.json) splits them three ways:

| Section | Meaning | On a skills sync |
|---|---|---|
| `skills` | Upstream-tracked, unmodified | May be updated |
| `forked` | Vendored, then adapted for this harness | **Untracked on purpose** — a sync cannot clobber the adaptations |
| `firstParty` | This repo's own | Never vendored |

Five skills are forked: `to-spec` (writes to the requirements root, not `.scratch/`);
`grill-with-docs`, `domain-modeling`, and `setup-matt-pocock-skills` (ADR root repointed to
`docs/decisions/`); and `taste-skill` (frontmatter renamed from `design-taste-frontend` so the
skill id matches its directory — body verbatim). Re-check those against upstream by hand.

`impeccable` is tracked unmodified in `skills`, pinned to an upstream commit and skill version.

Entries with `computedHash: null` were added by hand and need a re-lock before the vendoring tool
can verify them.
