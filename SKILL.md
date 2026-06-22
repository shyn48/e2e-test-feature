---
name: e2e-test-feature
description: Use when user says "e2e test", "end to end test", "write e2e tests", "test the feature", or wants a comprehensive JS-based e2e test script that validates APIs, DB records, worker behavior, and Redis streams for a VPay/Veil backend feature
---

# E2E Feature Test Generator

## Overview

Write a comprehensive Node.js e2e test script that validates a backend feature end-to-end: API endpoints, database record changes, worker logic simulation, and Redis stream interactions. The test connects directly to the dev server DB via SSH tunnel and exercises the real system.

There are **two separate backend repositories and dev servers**:
- **vpay** (`vpay-backend`, SSH host `vpay`) — main VPay application
- **veil** (`veil-backend`, SSH host `veil-dev`) — separate service with its own server

Each has its own SSH key, database, and JWT key pair. The correct server is determined by which repo you're working in.

## When to Use

- "e2e test", "end to end test", "write e2e tests for X"
- "test the feature", "test what we just built"
- After completing a feature that involves APIs + workers + DB changes
- When user wants to verify the full flow before merging

**When NOT to use:** Unit tests, Go integration tests, quick API smoke tests.

## Workflow

```dot
digraph e2e_flow {
  "User requests e2e test" [shape=doublecircle];
  "Ask: local or dev server?" [shape=diamond];
  "Collect dev server config" [shape=box];
  "Identify backend (vpay vs veil)" [shape=box];
  "Explore feature" [shape=box];
  "Identify test surface" [shape=box];
  "Write test script" [shape=box];
  "Set up infra (local or SSH tunnels)" [shape=box];
  "Run tests" [shape=box];
  "Fix failures" [shape=box];
  "All green" [shape=doublecircle];

  "User requests e2e test" -> "Ask: local or dev server?";
  "Ask: local or dev server?" -> "Collect dev server config" [label="dev server"];
  "Ask: local or dev server?" -> "Identify backend (vpay vs veil)" [label="local"];
  "Collect dev server config" -> "Identify backend (vpay vs veil)";
  "Identify backend (vpay vs veil)" -> "Explore feature";
  "Explore feature" -> "Identify test surface";
  "Identify test surface" -> "Write test script";
  "Write test script" -> "Set up infra (local or SSH tunnels)";
  "Set up infra (local or SSH tunnels)" -> "Run tests";
  "Run tests" -> "Fix failures" [label="failures"];
  "Run tests" -> "All green" [label="pass"];
  "Fix failures" -> "Run tests";
}
```

## Phase 0: Choose Test Target (REQUIRED FIRST STEP)

**Before doing anything else** — including feature exploration — ask the user where the tests should run. Use the `AskUserQuestion` tool (do NOT assume or default).

**Question 1 — Target environment:**

> Where should the e2e tests run?
> - **Local** — Postgres, Redis, and the API all running on this machine (docker-compose or natively). No SSH tunnels needed.
> - **Dev server** — Connect to the remote dev DB/Redis via SSH tunnels and either run the API locally against the tunnel (vpay) or hit the remote API via tunnel (veil).

**If the user picks "dev server"**, ask a follow-up to collect what's needed. Before asking, check whether the defaults in Phase 3 still apply (SSH host in `~/.ssh/config`, DB password, admin user IDs) — if so, present them as defaults the user can confirm or override rather than re-entering from scratch.

**Question 2 (dev server only) — Connection details:**

Ask for each item the skill cannot infer:
- **SSH host alias** (default: `vpay` or `veil-dev` depending on backend — confirm)
- **Local tunnel ports** if defaults clash (default: `15434` for Postgres, `16379` for Redis, `18085` for veil API)
- **DB password / Redis password** if rotated since this skill was written
- **Which admin user ID** to mint the JWT for (default: first ID listed in Phase 3 for that backend)
- **Whether to fetch the JWT private key live** from the server (required for veil; required for vpay unless one is already on disk)

Record the answers and use them when filling in `CONFIG` in Phase 2 and the tunnel commands in Phase 3.

**If the user picks "local"**, skip the SSH tunnel section of Phase 3 entirely and point `CONFIG` at the local services (typically `localhost:5432` Postgres, `localhost:6379` Redis, `localhost:8080` API). Admin JWT can be minted with the local dev key.

**Do NOT skip Phase 0.** Defaulting to dev server has caused wasted setup time and accidental writes to staging data. Always ask.

## Phase 1: Feature Discovery

Before writing any test code, thoroughly explore the feature:

1. **Which backend** — Check the working directory path to determine vpay vs veil. Use the correct server config from Phase 3.

2. **API Endpoints** — Read the handler file(s) to understand:
   - Request/response shapes
   - Validation rules
   - Auth requirements (JWT vs API key vs public)
   - Error codes returned

3. **Database Changes** — Check:
   - New migrations (what tables/columns/enums were added)
   - SQL queries in `shared/db/queries/` for the feature
   - Foreign key constraints (critical for test data)
   - Enum types (need `::text` cast for LIKE in Postgres)

4. **Workers** — If the feature has background processing:
   - What Redis stream/consumer group it uses
   - What job payload shape it expects
   - What DB records it creates/updates
   - What external services it calls (need to simulate or skip)

5. **Route Registration** — Check `core-api/internal/handler/register.go`:
   - Which middleware group the routes are under
   - Admin routes need JWT — valid admin user IDs differ per backend (see Phase 3)
   - API key auth only works on specific routes (not the admin group)

## Phase 2: Test Script Structure

Place tests in `test-scripts/e2e-{feature-name}/`:

```
test-scripts/e2e-{feature-name}/
├── package.json          (pg, ioredis as deps, type: module)
├── test-{feature}.js     (main test script)
└── README.md             (how to run)
```

### Template Structure

Use the correct DB name and API URL for the backend (see Phase 3 for per-backend values):

```javascript
import pg from 'pg';
import Redis from 'ioredis';
const { Pool } = pg;

const CONFIG = {
  apiUrl: process.env.API_URL || 'http://localhost:8080',
  adminToken: process.env.ADMIN_JWT_TOKEN || '<generate — see Phase 3>',
  databaseUrl: process.env.DATABASE_URL || 'postgres://postgres:<password>@localhost:15434/<dbname>?sslmode=disable',
  redisHost: process.env.REDIS_HOST || 'localhost',
  redisPort: parseInt(process.env.REDIS_PORT || '16379'),
  redisPassword: process.env.REDIS_PASSWORD || '<redis-password>',
};
```

### Key Patterns

- **Admin auth**: Use JWT Bearer token (not API key — admin group requires JWT)
- **JWT token**: Must be signed with the server's own RSA private key — see Phase 3 for how to fetch it
- **DB bigint handling**: Always `Number()` wrap pg bigint results before using in API requests
- **Enum LIKE queries**: Use `column::text LIKE 'pattern%'` (not bare LIKE on enums)
- **FK constraints**: Use real IDs from existing data, don't invent fake numeric IDs
- **Cleanup**: Always DELETE test records in finally/cleanup blocks
- **Skip gracefully**: Throw `new Error('SKIP: reason')` when preconditions aren't met

## Phase 3: Infrastructure Setup

### Identify the Backend

| Repo path contains | Backend | SSH host | Admin user IDs |
|--------------------|---------|----------|----------------|
| `vpay-backend` | vpay | `vpay` | _(ask your team lead — see `local.env.example`)_ |
| `veil-backend` | veil | `veil-dev` | _(ask your team lead — see `local.env.example`)_ |

---

### vpay Backend

SSH host `vpay` is defined in `~/.ssh/config` — key at `~/.ssh/vpay-dev`.

**SSH Tunnels:**
```bash
# Postgres (Docker maps 5432 → 5434 on all interfaces, 0.0.0.0 is the correct tunnel target)
ssh -f -N -L 15434:0.0.0.0:5434 vpay

# Redis
ssh -f -N -L 16379:0.0.0.0:6379 vpay
```

**DB connection:**
```
postgres://postgres:<DB_PASSWORD>@localhost:15434/vpay?sslmode=disable
```

**Redis password:** `<REDIS_PASSWORD>`

**API:** Run core-api locally connected to the tunnel:
```bash
set -a && source .env.local && set +a
export DATABASE_URL="postgres://postgres:<DB_PASSWORD>@localhost:15434/vpay?sslmode=disable"
export REDIS_HOST=localhost REDIS_PORT=16379 REDIS_PASSWORD=<REDIS_PASSWORD>
export SERVER_PORT=8080
export ADMIN_API_KEY=<ADMIN_API_KEY>
go run ./core-api/cmd/api
```
`CONFIG.apiUrl = 'http://localhost:8080'`

---

### veil Backend

SSH host `veil-dev` is defined in `~/.ssh/config` — key at `~/.ssh/veil-dev`.

**SSH Tunnels:**
```bash
# Postgres (bound to 127.0.0.1 on the remote — use 127.0.0.1 as tunnel target, NOT 0.0.0.0)
ssh -f -N -L 15434:127.0.0.1:5434 veil-dev

# Redis
ssh -f -N -L 16379:localhost:6379 veil-dev

# API (port 8085 is firewalled externally — MUST tunnel, cannot hit it directly)
ssh -f -N -L 18085:localhost:8085 veil-dev
```

**DB connection:**
```
postgres://postgres:<DB_PASSWORD>@localhost:15434/veil?sslmode=disable
```

**Redis password:** `<REDIS_PASSWORD>`

**API:** The veil API runs on the remote server via Docker (not locally). After the tunnel above:
`CONFIG.apiUrl = 'http://localhost:18085'`

The compose file is `docker-compose.dev.yml`, service `veil-core-api` (container `veil-core-api-dev`).
To restart after a code push: `ssh veil-dev "cd veil-backend && git pull && sudo docker compose -f docker-compose.dev.yml up -d --build veil-core-api"`

---

### Generating Admin JWT Token

**IMPORTANT:** The token MUST be signed with the server's own RSA private key. Tokens generated with local dev keys are rejected by the remote server. Never hardcode or save the private key — always fetch it live from the server with explicit user permission:

```bash
# Ask the user for permission first, then fetch:
ssh <host> "sudo cat /path/to/keys/private.pem" > /tmp/server_private.pem
```

Key paths:
- **vpay**: `/home/vpay/vpay-backend/keys/private.pem` (or check `~/.env.local` for `JWT_PRIVATE_KEY_PATH`)
- **veil**: `/home/fmd/veil-backend/keys/private.pem`

After fetching the key, write a token generator at `/tmp/gen_admin_token.go` and run it from the repo root:

**vpay token generator:**
```go
// /tmp/gen_admin_token.go
package main

import (
  "fmt"
  "time"
  jwtlib "github.com/golang-jwt/jwt/v5"
  "github.com/VPay-Fund/vpay-backend/shared/pkg/jwt"
)

func main() {
  signer, _ := jwt.NewRSASigner("/tmp/server_private.pem")
  svc := jwt.New(jwt.Config{Signer: signer, AccessTTL: 24 * time.Hour})
  claims := jwt.Claims{
    UserID: <ADMIN_USER_ID>, Username: "admin", Email: "<ADMIN_EMAIL>",
    RegisteredClaims: jwtlib.RegisteredClaims{
      ExpiresAt: jwtlib.NewNumericDate(time.Now().Add(24 * time.Hour)),
    },
  }
  access, _, _ := svc.IssuePair(claims)
  fmt.Print(access)
}
```

**veil token generator:**
```go
// /tmp/gen_admin_token.go
package main

import (
  "fmt"
  "time"
  jwtlib "github.com/golang-jwt/jwt/v5"
  "github.com/VPay-Fund/vpay-backend/shared/pkg/jwt"
)

func main() {
  signer, _ := jwt.NewRSASigner("/tmp/server_private.pem")
  svc := jwt.New(jwt.Config{Signer: signer, AccessTTL: 24 * time.Hour})
  claims := jwt.Claims{
    UserID: <ADMIN_USER_ID>, Username: "admin", Email: "<ADMIN_EMAIL>",
    RegisteredClaims: jwtlib.RegisteredClaims{
      ExpiresAt: jwtlib.NewNumericDate(time.Now().Add(24 * time.Hour)),
    },
  }
  access, _, _ := svc.IssuePair(claims)
  fmt.Print(access)
}
```

Run from repo root (so go.work resolves): `go run /tmp/gen_admin_token.go`

Delete the key file after token generation: `rm /tmp/server_private.pem`

## Phase 4: Test Categories

Every e2e test should cover these dimensions:

### API Contract Tests
- Happy path (200/201 responses)
- Validation errors (400)
- Auth errors (401/403)
- Not found (404)
- Conflict/duplicate (409)
- Response shape matches expected

### Database Verification
- Records created with correct values
- Status transitions happen correctly
- Constraints enforced (unique, FK, check)
- Cleanup doesn't leave orphaned data

### Worker Logic Simulation
- Replicate the worker's calculation at DB level
- Verify the math (amounts, percentages, caps)
- Test edge cases (zero values, negative guards, null handling)
- Publish test messages to Redis streams and clean up

### Integration Tests
- Multiple components working together
- One operation doesn't break another
- Revocation/removal properly cascades

## Phase 5: Running & Iterating

1. Run the tests: `node test-{feature}.js`
2. Fix failures iteratively (common issues below)
3. Commit when all pass
4. Push and note any skipped tests with reason

### Common Gotchas

| Issue | Fix |
|-------|-----|
| 401 on admin endpoints | Use JWT Bearer (not API key) — admin group requires JWT middleware |
| 401 even with valid-looking JWT | Token was signed with local keys, not server's key — re-fetch server key and regenerate |
| `column does not exist` | Migration not applied — run the SQL manually on staging |
| `operator ~~ unknown` | Enum type needs `::text` cast for LIKE |
| bigint as string from pg | Wrap with `Number()` before passing to JSON bodies |
| FK constraint violation | Use real IDs from existing transactions/users |
| `UNIQUE constraint` | Clean up test data from previous runs before inserting |
| Card status mismatch | DB uses 'approved' not 'ACTIVE' — check actual values |
| Referral pair has no topups | Query for pairs WITH topups using JOIN |
| DB connection refused on veil | Use `127.0.0.1:5434` as tunnel target (not `0.0.0.0`) — veil postgres is bound to 127.0.0.1 only |
| API connection refused on veil | Port 8085 is firewalled — must SSH tunnel: `ssh -f -N -L 18085:localhost:8085 veil-dev` |
| Wrong database on veil tunnel | DB name is `veil` (not `vpay`) — check connection string |
| Stale container after push | veil runs in Docker, must `docker compose up -d --build` after `git pull` on the server |
| pgx JSONB `->` returns wrong type | pgx v5 returns JSONB from `->` as `map[string]interface{}`, not `[]byte` — handle in type switch with `json.Marshal` fallback |
| Unknown JSON keys silently accepted | `echo.Bind()` drops unknown fields — use `json.RawMessage` + `ParseBenefits` for extensible JSONB fields |

## Checklist

Before marking the skill complete:

- [ ] **Phase 0 done:** Asked the user local vs dev server; if dev server, collected SSH host / ports / passwords / admin user ID / JWT key handling
- [ ] Backend identified (vpay vs veil) — correct server, DB name, admin user IDs
- [ ] Feature explored (APIs, DB, workers, routes)
- [ ] Test script created in `test-scripts/e2e-{name}/`
- [ ] package.json with `pg` and `ioredis` deps (+ `type: module`)
- [ ] README.md with setup + run instructions
- [ ] SSH tunnels established and verified (DB, Redis, and API if veil)
- [ ] User permission granted to read server JWT private key via SSH
- [ ] Admin JWT token generated with server's own RSA key, temp key file deleted after
- [ ] All tests passing (0 failures)
- [ ] Test data cleaned up after each test (including leaked data from failed runs)
- [ ] Committed to the branch
