# e2e-test-feature

A [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills) that guides Claude through writing a comprehensive end-to-end test for a backend feature — API endpoints, database records, worker logic, and message-queue interactions — against either a local stack or a remote dev server via SSH tunnels.

**Self-configuring.** On first use in a new project, the skill auto-explores the repo, asks a short interview, and writes a project-specific config file to `~/.claude/skills/e2e-test-feature/projects/<repo>.md`. Every later run reads that file and skips straight to the test. No global placeholders to fill in.

## What it does

When you ask Claude to "write e2e tests" / "e2e test this feature" inside any backend repo, this skill takes over and:

1. **Loads or bootstraps the project config** — detects stack (Go / Node / Python / …), framework, handler/migration paths, DB driver, queue, auth scheme. Confirms findings with you and saves them.
2. **Asks where to run** — local stack or dev server (SSH tunnels per your config).
3. **Explores the feature** — handlers, queries, migrations, workers, queue streams, route registration.
4. **Generates a test script** in the conventional directory for your project, reading all secrets from env vars (never inlined).
5. **Sets up infra** — opens and probes tunnels, mints admin auth per your config (with permission to fetch server signing keys live, if needed).
6. **Iterates until green** — and appends any new project-specific gotchas to your config so the skill gets smarter over time.

## Installation

Drop `SKILL.md` into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/e2e-test-feature
curl -fsSL https://raw.githubusercontent.com/shyn48/e2e-test-feature/main/SKILL.md \
  -o ~/.claude/skills/e2e-test-feature/SKILL.md
```

Or clone:

```bash
git clone https://github.com/shyn48/e2e-test-feature.git ~/.claude/skills/e2e-test-feature
```

Restart Claude Code (or start a new session) — the skill is auto-discovered.

## First-run experience

1. In any backend repo, ask Claude: *"write e2e tests for X"*.
2. The skill detects no project config exists, scans the repo, and asks you ~8 short questions (stack confirmation, paths, dev server SSH alias, auth scheme, known gotchas).
3. It writes `~/.claude/skills/e2e-test-feature/projects/<your-repo>.md`.
4. From then on, every `"e2e test …"` request reuses that file. The interview never repeats unless you delete the file.

## Subsequent runs

Just say *"e2e test feature X"* — the skill reads your project config, asks only the per-run question (local vs dev server), and goes.

To update the config (host changed, you discovered a new gotcha, paths moved), edit the markdown file by hand. It's re-read every run.

## Secrets policy

The project config file is designed to be safe to commit if you want — it contains **no secrets**, only env-var references like `$DB_PASSWORD`. You're expected to export those before running a test.

If you'd rather not commit it, the default location (`~/.claude/skills/...`) is outside the repo anyway.

## Trigger phrases

Any of these in Claude Code inside a backend repo will invoke the skill:

- "Write e2e tests for the referral cap feature"
- "e2e test what we just built"
- "End to end test this flow"

## License

MIT
