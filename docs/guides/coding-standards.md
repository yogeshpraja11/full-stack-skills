# Coding Standards

> Tier: living · Owner: eng · Update when: a stack or library choice changes, or a new ADR lands
> Scope: repo-wide. The non-negotiable subset lives in `AGENTS.md §2` — keep the two in sync.

The implementation rules code in this repository must follow. This is the **detail**; `AGENTS.md §2`
carries only the handful an agent must never violate.

## How to fill this in

1. Pick a preset from `docs/guides/presets/` if one fits your stack, name it in
   `harness.config.md §8`, and copy the rules you want into the sections below.
2. Delete what doesn't apply. A rule nobody follows trains agents to ignore the whole file.
3. Prefer a lint rule over a written rule wherever a linter can express it — written rules are for
   what tooling can't check.

Available presets: [`typescript-fullstack`](./presets/typescript-fullstack.md).

---

## Global rules

- `<language and toolchain — what the executable standard is: linter, formatter, type checker>`
- **Keep generated code untouched.** Regenerate instead of editing. Paths: `harness.config.md §6`.
- **Reuse the existing structure** before introducing a new abstraction.
- **Avoid new dependencies** unless the existing stack cannot solve the problem cleanly — see
  `docs/guides/tech-stack.md`.
- `<naming conventions that actually matter here>`
- `<file size / complexity limits, if any>`

### Comments

- **Comment only the non-obvious "why"** — an invariant, a race, a workaround. Never restate what
  the code, types, or names already say.
- **No story/ticket IDs in code or test names.** Traceability lives in the story packet; refs in
  comments go stale. Name the rule, not the ticket.

## Frontend conventions

- **Component library / design system:** `<what to consume, and what not to reintroduce>`
- **Architecture & layering:** `<the layer order, and the import direction>` — see
  `docs/guides/folder-structure.md`.
- **Routing:** `<router, and where path constants live>`
- **Server state / caching:** `<the data layer, and the cache-invalidation policy>`
- **Forms & validation:** `<form library + schema library; one schema per shape>`
- **Imports:** `<path aliases, and the public-API boundary rule>`

## Backend conventions

- **Architecture:** `<where feature logic lives; one folder per what>`
- **Dependency injection / composition:** `<the pattern>`
- **Database & ORM:** `<where entities, migrations, and seeds live>`
- **API contracts:** `<contract source of truth, and what regenerates from it>`
- **Error handling:** `<the envelope, and which layer maps domain errors to transport errors>`

## Environment & configuration

- `<source of truth for env>`
- `<how backend code reads config>`
- `<how frontend code reads config>`

## Testing & quality

- `<which layer proves what — the cheapest layer that proves the claim>`
- `<what must be run before a task is considered done>` (mirror it into `harness.config.md §3`)

## What not to do

- Don't create a parallel architecture system inside one app.
- Don't bypass shared modules with copy-pasted logic.
- Don't move generated files into handwritten folders.
- `<the project-specific footgun that keeps happening>`

---

A filled-in example: `examples/reference-project/docs/guides/coding-standards.md`.
