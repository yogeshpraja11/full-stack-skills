# Migrations & Contract Changes

> Tier: living · Owner: eng · Update when: the migration flow or the codegen pipeline changes

Two workflows that break things when done out of order: **database migrations** and **FE↔BE contract
changes**. Both are "change the source, regenerate the derivatives, verify" — never the reverse.

## Database migrations

### Creating one

```bash
<create migration command>
```

Rules:

- **Generated migrations get reviewed, not trusted.** Read the SQL before running it. Generators
  routinely emit destructive column drops for a rename.
- **Never edit a migration that has run anywhere but your machine.** Write a new one.
- **A migration that loses data needs a plan** — a backfill, a two-phase deploy, or an explicit
  decision from the user. Say so before writing it.
- Name it for what it does, not for the story it came from.

### Running

```bash
<run migrations>
<seed>
<reset — DESTRUCTIVE>
```

### Two-phase changes

Renaming or dropping a column that running code still reads breaks the deploy. Split it:

1. **Expand** — add the new shape, write to both, read from the old.
2. **Migrate** — backfill, then switch reads to the new shape.
3. **Contract** — stop writing the old, then drop it in a later deploy.

Anything the app reads at request time needs this. Say which phase a story is in.

## Contract changes (FE ↔ BE)

The order that keeps the two sides in sync:

1. **Change the contract source** — backend DTOs/controllers/schemas, or the shared contract package.
   Never the generated client.
2. **Verify the source of truth updated** — the OpenAPI doc, the schema output, the generated types.
   If it didn't change, nothing downstream will either.
3. **Regenerate consumers:**
   ```bash
   <codegen command>
   ```
4. **Fix the type errors** in consuming code. Type errors here are the feature working as intended —
   they are the list of call sites that need attention.
5. **Run lint + typecheck + tests** before declaring done.

### Breaking a published contract

If a client you don't control consumes it, additive-only is the default: new optional fields, new
endpoints. A breaking change needs a version, a deprecation window, or an explicit decision from
the user — and an ADR.

## Rollback

| Change | How to undo it |
|---|---|
| Migration | `<down migration / restore-from-backup policy>` |
| Contract change | `<regenerate from the previous contract; revert the deploy>` |

Know the answer before you run the thing, not after.

---

A filled-in example: `examples/reference-project/docs/guides/migration.md`.
