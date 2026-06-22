---
name: e2e-test-feature
description: Use when user says "e2e test", "end to end test", "write e2e tests", "test the feature", or wants a comprehensive script that validates APIs, DB records, worker behavior, and message-queue interactions for a backend feature. Self-configures per project on first use.
---

# E2E Feature Test Generator

## Overview

Write a comprehensive end-to-end test script that validates a backend feature: API endpoints, database record changes, worker logic, and message-queue interactions (Redis streams, Kafka, RabbitMQ, etc.).

**Self-configuring:** on first use in a new project, the skill interviews the user and auto-explores the repo to build a project-specific config file. On subsequent uses it reads the file and runs the workflow without re-asking.

## When to Use

- "e2e test", "end to end test", "write e2e tests for X"
- "test the feature", "test what we just built"
- After completing a feature that touches APIs + workers + DB
- When verifying a full flow before merging

**When NOT to use:** unit tests, single-layer integration tests, quick API smoke tests.

## Workflow

```dot
digraph e2e_flow {
  "User requests e2e test" [shape=doublecircle];
  "Project config exists?" [shape=diamond];
  "Bootstrap: explore + interview" [shape=box];
  "Write project config file" [shape=box];
  "Ask: local or dev server?" [shape=diamond];
  "Collect dev server config" [shape=box];
  "Explore feature" [shape=box];
  "Write test script" [shape=box];
  "Set up infra" [shape=box];
  "Run tests" [shape=box];
  "Fix failures" [shape=box];
  "All green" [shape=doublecircle];

  "User requests e2e test" -> "Project config exists?";
  "Project config exists?" -> "Bootstrap: explore + interview" [label="no"];
  "Project config exists?" -> "Ask: local or dev server?" [label="yes"];
  "Bootstrap: explore + interview" -> "Write project config file";
  "Write project config file" -> "Ask: local or dev server?";
  "Ask: local or dev server?" -> "Collect dev server config" [label="dev server"];
  "Ask: local or dev server?" -> "Explore feature" [label="local"];
  "Collect dev server config" -> "Explore feature";
  "Explore feature" -> "Write test script";
  "Write test script" -> "Set up infra";
  "Set up infra" -> "Run tests";
  "Run tests" -> "Fix failures" [label="failures"];
  "Run tests" -> "All green" [label="pass"];
  "Fix failures" -> "Run tests";
}
```

## Phase 0: Load or Bootstrap Project Config

**Always run first.** Determine the project slug and config path:

```bash
SLUG=$(basename "$(git rev-parse --show-toplevel 2>/dev/null || pwd)")
CONFIG=~/.claude/skills/e2e-test-feature/projects/$SLUG.md
```

**If the file exists:** read it, hold its contents in mind, and skip to Phase 0.5.

**If it does NOT exist:** run the bootstrap interview below, then write the file, then continue.

### Bootstrap: Auto-Explore First

Before asking the user anything, scan the repo to make educated guesses (`ls`, `grep`, read package manifests). Aim to *confirm* findings with the user rather than ask blind questions.

Detect:
- **Stack** — look for `go.mod`, `package.json`, `pyproject.toml`, `Cargo.toml`, `Gemfile`, `pom.xml`.
- **Web framework** — grep the entry point for `echo`, `gin`, `fiber`, `express`, `fastapi`, `axum`, etc.
- **Handlers / routes directory** — `find . -type d -name 'handler*' -o -name 'route*' -o -name 'controller*'`.
- **Migrations directory** — look for `migrations/`, `db/migrate/`, `*.sql` with sequential prefixes.
- **DB driver** — grep imports for `pgx`, `pg`, `psycopg`, `sqlx`, `sqlalchemy`, etc.
- **Queue / streams** — grep for `redis`, `ioredis`, `kafka`, `nats`, `rabbit`, `sqs`.
- **Existing test scripts** — `find . -type d -name 'test-scripts' -o -name 'e2e' -o -name 'integration'`.
- **Auth scheme** — grep for `jwt`, `Bearer`, `API_KEY`, `Authorization`.

### Bootstrap: Interview

Use `AskUserQuestion` for each section. Use auto-explore findings as defaults. Group related questions to keep it short.

Ask for:

1. **Test target options** — does this project have both local and remote (dev/staging) test targets, or only one?
2. **Dev server access (if applicable)** — SSH host alias in `~/.ssh/config`, key path, what services need tunnels (DB, Redis, API?), default tunnel ports.
3. **Database** — driver, connection string template (use `$DB_PASSWORD` style env-var refs, **never inline secrets**), name of the DB on the dev server.
4. **Queue / streams** — host, port, password env var name, stream / topic naming conventions.
5. **API** — base URL for local and remote, port.
6. **Auth** — admin auth scheme (JWT? API key? both?). If JWT: signing algorithm, where the signing key lives on the dev server, which user IDs are admins.
7. **Test script conventions** — where they live in the repo (`test-scripts/e2e-{feature}/`?), language (JS / Python / Go?), test runner.
8. **Known gotchas** — anything the user already knows trips up e2e tests in this codebase (enum quirks, FK ordering, DB driver quirks, status string casing, etc.). One free-text question.

### Bootstrap: Write the Config File

Write to `~/.claude/skills/e2e-test-feature/projects/<slug>.md` using this template. Create the parent dir if needed.

```markdown
# e2e-test-feature config — <slug>

Generated by the e2e-test-feature skill. Safe to edit by hand; the skill re-reads it every run.

## Stack
- Language: <go|node|python|...>
- Web framework: <echo|express|fastapi|...>
- DB driver: <pgx|pg|psycopg|...>
- Queue: <redis-streams|kafka|...>

## Paths
- Handlers: `<path>`
- Route registration: `<path>`
- Migrations: `<path>`
- Queries: `<path>`
- Test scripts: `<path>` (convention: `<path>/e2e-{feature}/`)

## Test target: local
- API: `http://localhost:<port>`
- DB connection: `<connection string with $ENV_VARS>`
- Queue host/port: `localhost:<port>`
- Notes: <how to start the local stack>

## Test target: dev server
- SSH host alias: `<alias>`
- SSH key: `~/.ssh/<key>`
- Tunnels:
  - DB: `ssh -f -N -L <local>:<remote_host>:<remote_port> <alias>`
  - Queue: `ssh -f -N -L <local>:<remote_host>:<remote_port> <alias>`
  - API (if firewalled): `ssh -f -N -L <local>:localhost:<remote_port> <alias>`
- DB connection: `<connection string with $ENV_VARS>`
- Queue host/port: `localhost:<tunnel_port>`, password env: `$QUEUE_PASSWORD`
- API: `http://localhost:<tunnel_or_local_port>`

## Auth
- Admin scheme: <jwt|api-key|both>
- Admin user IDs: <list>
- (JWT) Signing algorithm: <RS256|HS256|...>
- (JWT) Server signing key path: `<path on dev server>`
- (JWT) Token generator: <inline code snippet or path>

## Required env vars
- `DB_PASSWORD` — Postgres password
- `QUEUE_PASSWORD` — Redis/Kafka/etc password
- `ADMIN_API_KEY` — admin API key (if used)
- _(add any others — never inline secrets in this file)_

## Known gotchas
- <bullet list of project-specific quirks>
```

Confirm the file path with the user after writing.

## Phase 0.5: Choose Test Target

**Always ask, even if a config exists** — the project may support both. Use `AskUserQuestion`:

> Where should the e2e tests run?
> - **Local** — services on this machine
> - **Dev server** — connect via SSH tunnels (per the config file)

If dev server, surface the values from the config file as defaults the user can confirm or override (ports, SSH host, admin user ID to mint JWT for, whether to fetch the JWT signing key live).

**Do NOT skip Phase 0.5.** Defaulting silently to one target has caused wasted setup and accidental writes to staging data.

## Phase 1: Feature Discovery

Using paths from the config file, read the feature's:

1. **API handlers** — request/response shapes, validation, auth requirements, error codes.
2. **Database changes** — new migrations, queries, FK constraints, enum types (Postgres enums need `::text` cast for `LIKE`).
3. **Workers** — queue/stream + consumer group, payload shape, side effects, external calls (to simulate or skip).
4. **Route registration** — which middleware group, which auth scheme applies.

## Phase 2: Test Script Structure

Place tests in the configured test-scripts directory under `e2e-{feature-name}/`. Minimum files:

```
e2e-{feature-name}/
├── <manifest>             (package.json / requirements.txt / etc)
├── test-{feature}.<ext>   (main test script)
└── README.md              (how to run)
```

**Universal patterns:**

- **Read secrets from env vars** matching the names in the config file. Never inline.
- **Use real foreign-key references** — query the DB for existing IDs rather than inventing them.
- **Cast enums to text** in `LIKE` queries on Postgres.
- **Wrap bigint** results from the DB driver in `Number()` / equivalent before sending in JSON.
- **Cleanup** test rows in `finally` / equivalent. Always.
- **Skip gracefully** with a clear "SKIP: <reason>" message when preconditions aren't met.
- **Mint admin auth** using the recipe in the config file. If JWT signing requires the server's key, **ask the user for permission** before SSH'ing to fetch it, and delete the local copy immediately after use.

## Phase 3: Infrastructure Setup

Drive everything from the config file.

- **Local:** start the project's local stack per its README; verify each service is reachable.
- **Dev server:** open each tunnel listed in the config; verify with a `psql` / `redis-cli` / `curl` probe before running the test.

Never commit fetched signing keys, tunnel scripts containing passwords, or generated JWTs.

## Phase 4: Test Categories

Every e2e test covers:

- **API contract** — happy path, validation errors (400), auth errors (401/403), not-found (404), conflicts (409), response shape.
- **DB verification** — records created with correct values, status transitions, constraints enforced (unique, FK, check), no orphaned data after cleanup.
- **Worker logic** — replicate the worker's calculation at DB level; verify math (amounts, percentages, caps); edge cases (zero, negative guards, null); publish test messages to the queue and clean up.
- **Integration** — multiple components together; one operation doesn't break another; revocation cascades properly.

## Phase 5: Running & Iterating

1. Run the script with env vars exported.
2. Fix failures one at a time. Add any new project-specific gotcha you discover to the **Known gotchas** section of the project config file — this is how the skill learns over time.
3. Commit only when all pass.

## Updating the Project Config

The config file is editable by hand and re-read every run. If the user says "the SSH host changed" or "we moved migrations" or "add this gotcha":

1. Open the project config file.
2. Make the targeted edit.
3. Continue.

No regeneration needed.

## Checklist

- [ ] **Phase 0:** Project config file located (or bootstrapped and written, with user-confirmed path)
- [ ] **Phase 0.5:** Asked user local vs dev server; collected per-run overrides
- [ ] Feature explored using paths from config
- [ ] Test script created in the configured directory
- [ ] All secrets read from env vars (none inlined)
- [ ] Infra reachable (local services or SSH tunnels probed)
- [ ] Admin auth minted per the config's recipe; any fetched signing key deleted
- [ ] All tests passing (0 failures)
- [ ] Test data cleaned up
- [ ] New gotchas (if any) appended to the project config file
- [ ] Committed to the branch
