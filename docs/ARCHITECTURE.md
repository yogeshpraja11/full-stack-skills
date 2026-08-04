# Architecture

> Tier: stable · Owner: eng · Update when: topology, boundaries, or layering rules change

Two parts: **this project's shape** (fill in), and the **boundary rules** that hold regardless of
stack (keep).

---

## Part 1 — This project

### Discovery before shape

Before proposing an implementation shape, identify:

- **Surfaces** — browser, mobile, desktop, CLI, API, worker, service.
- **Runtime stack** — language, framework, database, queues, providers, hosting.
- **Core domains** — the product concepts that deserve stable names and contracts.
- **Boundary inputs** — user input, API requests, webhooks, jobs, files, credentials, provider
  payloads, environment configuration.
- **Validation ladder** — the smallest set of checks that can prove this stack.

Record stack choices that constrain future work as ADRs.

### Topology

```text
<the real tree: apps, services, packages, and what each one is>
```

### Sharing map

What is **shared** (platform) versus **owned** (product/app). This table is the boundary that decides
where new code goes, so it earns its keep in a multi-app repo. Delete it in a single-app project.

| Shared between | What is shared | Lives in | Decision |
|---|---|---|---|
| `—` | `—` | `—` | ADR `—` |

### External systems

| System | We read | We write | Coupling |
|---|---|---|---|
| `—` | `—` | `—` | `<HTTP client, event, mirrored table, shared DB>` |

---

## Part 2 — Boundary rules (stack-independent)

### Default layering

```text
domain
  <- application
      <- infrastructure
          <- interface
              <- app surfaces
```

Adapt the names to your stack; keep the direction.

### Dependency rule

Inner layers must not depend on outer layers.

| Layer | May depend on | Must not depend on |
|---|---|---|
| domain | nothing external except tiny pure utilities | framework, database, UI, provider, process/env |
| application | domain | framework, UI, provider, concrete database clients |
| infrastructure | domain, application | interface controllers or UI |
| interface | all backend layers | UI state, platform shell assumptions |
| app surfaces | API contracts and app-facing clients | domain internals directly |

### Parse-first boundary rule

Unknown data is parsed at the boundary before it reaches inner code. Boundaries include: HTTP
bodies, params, and query strings; session payloads and identity claims; environment variables; rows
from external clients; deep links, tokens, and signed URLs; provider webhooks and async payloads.

```text
unknown input → parser → typed DTO/command → use case → domain object
```

Inner layers should work with meaningful types (`UserId`, `EmailNormalised`, `BookingWindow`) rather
than re-validating raw strings at every call site.

### Command/query boundary

Keep reads and writes separated at the code level even when storage is simple:

- **Commands** mutate state and own their audit side effects.
- **Queries** read state and shape it for consumers.
- Shared rules live in the domain/application layer, never in a controller.

### Observability contract

One canonical structured log line per request: timestamp, level, request id, user id when known,
action, duration, status code, message.

**Audit logs are product records. Application logs are operational records.** Never substitute one
for the other — an audit trail that lives in a log aggregator with a 14-day retention is not an
audit trail.

### Scaffolding rule

Structure arrives when a story needs it. Create the folder, the config, the CI job, or the migration
in the change that first requires it — not speculatively, and not because the tree "looks
incomplete".

---

A filled-in example (monorepo, two products, shared package substrate):
`examples/reference-project/docs/ARCHITECTURE.md`.
