# Commands

> Tier: living · Owner: eng · Update when: any script is added, renamed, or removed

Every command an agent or a human may need. Keep the canonical short list in
`harness.config.md §3`; this file carries the full reference and the caveats.

**Rule:** if a command is not in this file or the config, an agent must not claim it exists or that
it passed. Add it here when you add it to the project.

## Setup

```bash
<install dependencies>
<bootstrap local services / db>
<copy or generate env files>
```

Prerequisites: `<runtime versions, docker, any global CLI>`

## Development

```bash
<run everything>
<run one app>
```

| App / scope | Command | URL |
|---|---|---|
| `—` | `—` | `—` |

## Quality gate

The one command that must pass before anything is called done:

```bash
<lint + typecheck + unit tests>
```

Individually:

```bash
<lint>          # add :fix variant if there is one
<typecheck>
<unit tests>
```

## Tests

```bash
<unit>
<integration>    # prerequisites: <db running, seeded, …>
<e2e>            # prerequisites: <app running, browsers installed, …>
<one file / one test>
```

## Database

```bash
<create migration>
<run migrations>
<seed>
<reset>          # DESTRUCTIVE — say so plainly, and never run it unprompted
```

## Codegen

```bash
<regenerate API client / types / routes>
```

Source of truth: `<OpenAPI URL, schema file, or generator config>`.
Never hand-edit the output — see `harness.config.md §6`.

## Build & release

```bash
<build>
<preview production build>
<version bump>
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| `—` | `—` |

Record the fix the second time someone hits the same problem.

---

A filled-in example: `examples/reference-project/docs/guides/commands.md`.
