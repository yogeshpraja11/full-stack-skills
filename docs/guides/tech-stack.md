# Tech Stack

> Tier: living · Owner: eng · Update when: a dependency or stack choice changes (+ an ADR if architectural)

What this project is built from, and the rule for adding to it.

## The stack

| Layer | Choice | Why / decision |
|---|---|---|
| Language(s) | `—` | |
| Frontend framework | `—` | |
| Build tool | `—` | |
| Routing | `—` | |
| Server state / data layer | `—` | |
| UI / design system | `—` | ADR `—` |
| Forms & validation | `—` | |
| Backend framework | `—` | |
| Database | `—` | |
| ORM / data access | `—` | ADR `—` |
| Cache / queue | `—` | |
| Auth | `—` | ADR `—` |
| Testing | `—` | |
| Package manager / monorepo tool | `—` | |
| CI / CD | `—` | |
| Hosting | `—` | |

## Adding a dependency

Before adding anything, in order:

1. **Can the existing stack do it cleanly?** If yes, use that. "Cleanly" means without a hack you'd
   have to explain twice.
2. **Is it already a transitive dependency you could depend on directly?** Check before adding a
   second library that does the same job.
3. **What does it cost?** Bundle size for frontend, maintenance burden, security surface, and how
   hard it would be to remove in a year.
4. **Does it overlap something we already have?** Two libraries solving one problem is how a
   codebase ends up with three date formatters. Replace, don't accumulate.

Then: propose it to the user with the alternatives you rejected and why. A dependency that changes
the architecture (a new state manager, a new ORM, a new router) needs an **ADR**, not just approval.

## Banned / discouraged

| Thing | Status | Why |
|---|---|---|
| `—` | banned | `<the decision that banned it>` |
| `—` | discouraged | `<what to use instead>` |

Record these as you make them. A ban with no recorded reason gets reversed by the next agent.

## Version policy

- `<how you handle major upgrades, LTS, and lockfile updates>`
- `<who decides, and what proof is required>`

---

A filled-in example: `examples/reference-project/docs/guides/tech-stack.md`.
