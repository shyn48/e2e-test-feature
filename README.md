# e2e-test-feature

A [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills) that guides Claude through writing a comprehensive Node.js end-to-end test for a VPay / Veil backend feature — API endpoints, database records, worker logic, and Redis streams — against either a local stack or the team dev servers via SSH tunnels.

## What it does

When you ask Claude to "write e2e tests" / "e2e test this feature" inside a `vpay-backend` or `veil-backend` checkout, this skill takes over and:

1. **Asks where to run** — local stack or dev server (and collects SSH / port / credential details if dev server).
2. **Explores the feature** — handlers, queries, migrations, workers, Redis streams, route registration.
3. **Generates a test script** under `test-scripts/e2e-<feature>/` with `pg` + `ioredis`, admin JWT auth, and DB/Redis cleanup.
4. **Sets up infra** — SSH tunnels (with the correct `0.0.0.0` vs `127.0.0.1` quirk per backend), live-fetches the server's JWT private key with your permission, mints an admin token.
5. **Iterates until green** — with a built-in gotchas table (pgx JSONB quirks, enum LIKE casts, bigint handling, FK constraints, etc.).

## Installation

Drop the `SKILL.md` into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/e2e-test-feature
curl -fsSL https://raw.githubusercontent.com/shyn48/e2e-test-feature/main/SKILL.md \
  -o ~/.claude/skills/e2e-test-feature/SKILL.md
```

Or clone:

```bash
git clone https://github.com/shyn48/e2e-test-feature.git ~/.claude/skills/e2e-test-feature
```

Restart Claude Code (or start a new session) — the skill is auto-discovered from the directory.

## Before you use it

The published `SKILL.md` has team-specific secrets redacted. You'll need to fill in your own values, either inline or by exporting them as environment variables before invoking the skill:

| Placeholder | What it is | Where to get it |
|-------------|------------|-----------------|
| `<DB_PASSWORD>` | Postgres password for the dev server | Team password vault |
| `<REDIS_PASSWORD>` | Redis password for the dev server | Team password vault |
| `<ADMIN_API_KEY>` | Admin API key used by core-api | Backend `.env.local` |
| `<ADMIN_USER_ID>` | A valid admin user ID on the target backend | DB or team lead |
| `<ADMIN_EMAIL>` | Email field for the minted JWT | DB or team lead |

You'll also need SSH access configured as the host aliases `vpay` and `veil-dev` in `~/.ssh/config`, plus the corresponding private keys.

## How to invoke

Any of these in Claude Code inside a backend repo will trigger it:

- "Write e2e tests for the referral cap feature"
- "e2e test what we just built"
- "End to end test this flow"

The skill will ask you local vs dev server before doing anything else.

## License

MIT
