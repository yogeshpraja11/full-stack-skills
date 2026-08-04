# Folder Structure

> Tier: living · Owner: eng · Update when: the layout or the import-direction rules change

Where new code goes, and which direction imports are allowed to flow. This is the file an agent
reads before creating any file it hasn't created before.

## The tree

```text
<paste the real tree here — one or two levels deep, with a comment per directory saying
 what belongs in it. Keep it short enough that it stays true.>

.
├── <apps or src>/
├── <packages or lib>/
├── docs/
└── .agents/skills/
```

## Placement rules

Answer "where does X go?" for the things people actually create:

| I'm adding… | It goes in… | Because |
|---|---|---|
| a new page/route | `<path>` | |
| a reusable UI component | `<path>` | |
| a component used by exactly one feature | `<path>` | |
| a backend endpoint / use case | `<path>` | |
| a database entity | `<path>` | |
| a migration | `<path>` | |
| a shared type used by FE and BE | `<path>` | |
| a pure helper with no dependencies | `<path>` | |
| a test | `<path>` | |
| a script | `<path>` | |

## Import direction

The one rule that keeps the structure from rotting.

```text
<outer> → … → <inner>
```

- Imports flow **one way only**. Never import upward.
- `<the bottom layer>` must never import a business layer.
- Cross-slice/module imports go through the module's public entry point (`index.ts`, `__init__.py`,
  the package's exported surface) — never reach into another module's internals.
- `<how this is enforced: eslint-plugin-boundaries, import-linter, dependency-cruiser, a test, or
  code review>`

## When the structure doesn't fit

If a new piece of code has no obvious home, that is a signal — either it belongs in an existing
place you haven't found, or the structure needs a decision. **Do not invent a parallel structure.**
Raise it, decide it, record it as an ADR, then update this file.

---

A filled-in example (FSD frontend + feature-folder backend):
`examples/reference-project/docs/guides/folder-structure.md`.
