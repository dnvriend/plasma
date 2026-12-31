# AGENTS.md — Plasma

Native **Blood `0.0.28`** Colab GPU daemon, pure-Blood `bsqlite` WAL cell-ticket queue, and stdio MCP server.

## Layout & Capabilities

- `pkg/core/` (`plasma_core`, **`caps: []`**) — pure domain logic: greedy GPU ladder (`G4 -> H100 -> A100:HIGHMEM -> A100:STANDARD -> L4 -> T4:HIGHMEM`), T4 retry policy, quota rolling windows (`2/min`, `8/4h`, `20/day`), GCS `colab-staging/` guard, secret redaction, VM cleanup cell builder, and formatters.
- `apps/cli/` (`plasma_cli`, `caps: [.Stdio, .Env, .Fs, .Clock, .Process, .Random]`) — `bsqlite` WAL database (`~/.config/plasma/plasma.db`), `gcloud`/`curl`/`colab` subprocess adapters, central daemon loop, stdio MCP server (`mcp` + `mcp.stdio`), and agent-first CLI.

## Verification Pipeline

Always run before installing or committing:

```sh
make pipeline
make install
```

## Non-Negotiable Operational Invariants

1. **Greedy Hold:** NEVER disconnect an `L4`, `A100`, `H100`, or `G4` runtime without explicit user approval (`--i-have-user-approval` / `confirm_user_approved: true`).
2. **T4 Floor & Upgrade Retry:** `T4` is the lowest GPU tier ever acquired (never CPU). On getting `T4`, the daemon retries the `L4+` ladder periodically when idle unless `--allow-t4-stay` is set.
3. **Mandatory VM Cleanup:** Every submitted job runs in `/content/plasma/jobs/JOB-<n>` and automatically appends a trailing cleanup cell (`rm -rf` work dir, `gc.collect()` + `torch.cuda.empty_cache()`, VRAM check -> auto kernel restart on leak).
4. **GCS Prefix Isolation:** Only `colab-staging/` prefixes are permitted; any prefix outside `colab-staging/` and `..` traversal are rejected.
