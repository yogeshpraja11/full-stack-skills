@./AGENTS.md

## Project profile

Project-specific values (scopes, commands, paths, branch model) live in `harness.config.md`.
Read it before running a command or writing to a doc path.

## Agent skills

Skills live in `.agents/skills/`. Invoke with `/<skill-name>`.

### Harness workflow

| Skill | Use for |
|---|---|
| `/harness-init` | Fill in `harness.config.md` for this project by interviewing + reading the repo |
| `/epic-init` | Define an epic's goals, then break it into one-line stories |
| `/story-authoring` | Write one story packet (interview → story file) |
| `/story-impl` | Implement a written story through implement → validate → fix |
| `/story-review` | Gate a story before it is marked Done |
| `/commit-proposal` | Propose a commit, wait for approval, then commit |
| `/worktree` | Create/list/remove isolated git worktrees with isolated env + ports |
| `/handoff` | Write the end-of-session handoff |

### Planning & discovery — two start flows

Every feature starts one of two ways. Pick by whether the route to the destination is already
visible.

| Start flow | Use when | Path |
|---|---|---|
| **`/grill-with-docs`** | The shape is graspable in one sitting — one grilling settles it | `/grill-with-docs` → `/to-spec` → `/epic-init` |
| **`/wayfinder`** | Too big for one session; needs grilling **several times** over many decisions | `/wayfinder` charts a map of decision tickets → resolve one per session → `/to-spec` → `/epic-init` |

Both converge on `/to-spec`, so the story spine downstream is identical.

| Supporting skill | Use for |
|---|---|
| `/to-spec` | Synthesise the conversation into a spec in the requirements root — feeds `/epic-init` |
| `/grilling` | Relentless interview on one decision. Driven by `/wayfinder`; also fine standalone |
| `/domain-modeling` | Sharpen terminology and record ADRs as decisions land |
| `/research` | Background agent investigates against primary sources, writes findings to a file |
| `/prototype` | Throwaway artifact to answer a design question |

### Frontend & design

Two skills own UI/UX quality. They do **not** compete — pick by surface.

| Skill | Use for | Shape |
|---|---|---|
| `/impeccable` | Product UI, app shells, dashboards, components, forms, onboarding, empty states — and any ongoing design craft | Stateful design system: 23 sub-commands, a detector CLI, live in-browser iteration. Writes `PRODUCT.md` + `DESIGN.md` |
| `/taste-skill` | Landing pages, portfolios, marketing sites, one-shot redesigns | Single-pass anti-slop generator. No state, no setup. Explicitly **not** for dashboards, data tables, or multi-step product UI |

Rules of engagement in this harness:

- **Design work still rides the story spine.** These skills produce the UI *inside* `/story-impl`;
  they do not replace `/story-authoring` or the `/story-review` gate.
- **`/impeccable` needs one setup call per session** — `node .agents/skills/impeccable/scripts/context.mjs`
  (add `--target <path>`), run from the project root. Do not rerun it.
- **`/prototype` still owns "which direction?"** Use it to put 3 structurally different variants in
  front of a human, then hand the winner to `/impeccable` or `/taste-skill` to build for real.
- **Its hooks are not installed.** `/impeccable`'s pre-edit hook and Live Mode are opt-in; wiring
  them touches `.claude/settings.json`, so a human does that. See
  `.agents/skills/impeccable/reference/hooks.md` and `reference/live-setup.md`.
- `PRODUCT.md` / `DESIGN.md` are **product truth** — they answer to `AGENTS.md §5` like any other
  doc, and `DESIGN.md` changes that set a precedent still want an ADR.

### Engineering

`/tdd` · `/diagnose` · `/triage` · `/zoom-out` · `/improve-codebase-architecture`
· `/request-refactor-plan` · `/design-an-interface` · `/playwright-cli` · `/teach` · `/caveman`

### Skill support docs

- **Issue tracker** — issues & specs as local markdown under `.scratch/<feature>/`. See `docs/agents/issue-tracker.md`.
- **Triage labels** — five canonical roles recorded as a `Status:` line per issue. See `docs/agents/triage-labels.md`.
- **Domain docs** — `CONTEXT-MAP.md` → per-context `CONTEXT.md`, plus ADRs. See `docs/agents/domain.md`.
