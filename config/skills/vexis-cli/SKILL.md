---
name: vexis-cli
description: Operate the Vexis Trading Agents CLI (`vexis`) from an AI agent with safe execution defaults, command construction, JSON output handling, and live-trading guardrails. Use when the user asks to run, validate, monitor, or troubleshoot Vexis commands (`run`, `runner`, `ops`, `health`, `account`, `spot`, `futures`, `env`, `doctor`) in this repository.
---

# Vexis CLI

## Overview

Run Vexis CLI tasks reliably from terminal-first AI agents.  
Prefer safe paper/diagnostic flows first, then escalate to live exchange commands only when the user explicitly asks.

## Workflow

1. Confirm repository and runtime
- Work from the repo root.
- Check Node version (`>=20`) and install dependencies if needed.
- Build before runtime commands that depend on `dist/cli.js`.

2. Run preflight checks
- Run `npm run build`.
- Run `node dist/cli.js env check` (or `vexis env check` if globally installed).
- Run `node dist/cli.js validate` for end-to-end sanity checks.

3. Execute requested operation
- Default command form (local): `node dist/cli.js <command> --json`.
- Prefer `--json` for machine-readable output.
- For environment-specific execution, add `--env-file <path>`.

4. Apply trading safety guardrails
- Default to `run --mode paper` unless user explicitly requests live exchange actions.
- Treat `spot`/`futures` order commands as live actions.
- Before live orders: verify symbol, side, type, amount, and required price/leverage params.

5. Report outcome clearly
- Return command executed, key result fields, and any failure cause.
- If a command fails, run nearest diagnostic (`doctor`, `env check`, `health`) and summarize next fix.

## Command Patterns

- Single cycle (safe default):
```bash
node dist/cli.js run --mode paper --asset SOL/USDT --timeframe 1h --limit 50 --json
```

- Observability tail:
```bash
node dist/cli.js ops tail --limit 50 --json
```

- Health:
```bash
node dist/cli.js health --json
```

- Spot quote (read-only):
```bash
node dist/cli.js spot quote --symbol BTC/USDT --depth 5 --json
```

- Futures positions (read-only):
```bash
node dist/cli.js futures positions --scope usdm --symbol BTC/USDT:USDT --json
```

## Live Action Policy

- Consider these commands live-impacting: `spot buy/sell`, `futures buy/sell`, order cancel flows.
- Run live-impacting commands only if user intent is explicit.
- If intent is ambiguous, stay on read-only or paper mode and explain the safer command used.

## References

- Load [references/commands.md](references/commands.md) for quick command matrix and common troubleshooting checks.
