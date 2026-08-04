# Preset — TypeScript Full-Stack

> Tier: append-only · Owner: eng · Update when: never in place — fork it into `docs/guides/coding-standards.md` and edit there

An opt-in rule set for a **TypeScript React frontend + TypeScript Node backend**. Battle-tested on a
two-product monorepo (React 18 + Vite + Redux Toolkit / NestJS + MikroORM + PostgreSQL), but most of
it holds for any TS full-stack shape.

**To adopt:** set `Active preset: typescript-fullstack` in `harness.config.md §8`, copy the rules you
want into `docs/guides/coding-standards.md`, and lift the handful that must never be violated into
`AGENTS.md §2.2`. Delete what doesn't apply — a rule nobody follows is worse than no rule.

---

## Strict TypeScript rules (`.ts`, `.tsx`)

1. **Extract constants** — no inline magic strings or numbers; put them in a dedicated constants file.
2. **No `switch` statements** — use object-key maps. Prefer `as const` object maps over `enum`.
3. **Extract declarations** — types and interfaces live in a `.type.ts` / `.types.ts` file.
4. **Centralise messages & errors** — key-value maps in a `.message.ts` file, not string literals at
   the throw site.
5. **No nested ternaries** — move complex conditions into descriptive, typed helper functions.
6. **Clean imports** — remove unused imports before finishing a file.
7. **Line limits** — `.ts` under 250 lines, `.tsx` under 400. Over the limit → extract modules.
8. **Named exports** for reusable modules; default exports only where a framework demands them.

## React rules (`.tsx`)

1. **No nested ternaries** for dynamic `className` or style — use a lookup map or a helper.
2. **`Readonly` props** — `({ label }: Readonly<ButtonProps>)`.
3. **Thin route components** — composition only; no business logic in a route/page component.
4. **Forms** — one schema (Zod) feeds both the form resolver and the request shape. Don't maintain
   two definitions of the same shape.

## Comments & traceability

- **Comment only the non-obvious "why"** — an invariant, a race, a workaround. Never restate the
  code: `// add isActive filter` above `isActive: true` earns its deletion.
- **No `US-x.y` / `AC n` refs in code or test names.** Story traceability lives in the story packet;
  ticket refs in comments and `describe`/`it` titles go stale. Name the rule, not the ticket —
  `"active-only: archived facilities excluded"`, not `"per US-8.9 / AC 1"`.

## Frontend architecture (Feature-Sliced Design)

Layering, strictly top-down:

```text
app → (pages|routes) → widgets → features → entities → shared
```

- **Never import upward.** `shared` must never import a business layer.
- **Cross-slice imports go through the slice's `index.ts`** — never reach into another slice's
  internals.
- Use path aliases (`@/shared/…`, `@/entities/…`, `@/features/…`) rather than deep relative chains.
- Generated REST clients live in the entity API layer and are never handwritten.

## Backend architecture

- **Feature logic under `src/api/<feature>`**, one folder per use case, DTOs beside the use case
  (`request.dto.ts`, `response.dto.ts`).
- Keep bootstrapping in `main.ts` / `app.module.ts`.
- Use the framework's DI consistently; inject the ORM's entity manager rather than reaching for a
  global.
- **Never read env vars directly in business modules** — go through the config service.
- Entities, migrations, and seeders each get one home, and the migration flow is not reinvented
  per feature.

## API contracts

- Swagger/OpenAPI decorators and DTOs must stay accurate — client codegen depends on them.
- On a contract change: update the DTOs, verify the generated schema, regenerate the FE client, fix
  the type errors, then run lint + typecheck. See `docs/guides/migration.md`.
- Shared FE↔BE contracts (Zod schemas) live in one package, not duplicated per app.

## Server cache (RTK Query / TanStack Query)

Lean on lifecycle refetch rather than an exhaustive invalidation map: enable refetch on mount/arg
change, on window focus, and on reconnect **globally**, so a query refreshes whenever its screen is
re-entered. A missed invalidation then degrades to a slightly-late refetch instead of a silent bug.

Still set a mutation's `invalidatesTags` for the entity it writes, so the *current* screen updates
instantly (a deleted row vanishes without a remount). You do not need a cross-entity tag map. Reach
for per-endpoint cache control only when a screen genuinely needs it.

## Generated code

Never hand-edit generated clients, models, route trees, or schema types. Regenerate. List the exact
paths in `harness.config.md §6` so the rule is enforceable rather than aspirational.

## Environment & configuration

- One `.env` at the root is the source of truth; per-app `.env` files are derived, not hand-maintained.
- Backend reads config through the config service; frontend env reads are funnelled through one
  `shared/config` module, never `import.meta.env` scattered across components.

## Formatting baseline

Prettier as the executable standard: `singleQuote: true` · `tabWidth: 2` · `semi: true` ·
`trailingComma: all` · `printWidth: 80`. ESLint enforces the rest — a rule that can be linted should
be linted rather than written down here.

## What not to do

- Don't create a parallel architecture system inside one app.
- Don't bypass shared packages with copy-pasted UI or config logic.
- Don't move generated files into handwritten folders.
- Don't introduce a second component library alongside the design system.
- Don't add a dependency the existing stack can already handle cleanly.
