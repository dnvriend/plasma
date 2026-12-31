# Plasma

Native macOS **Blood `0.0.28`** daemon, embedded pure-Blood SQLite 3 WAL (`bsqlite`) cell-ticket queue, and stdio **MCP server** for sharing a persistent high-tier **Google Colab GPU** across multiple AI coding agents.

## Why Plasma

- **Bypasses `google-colab-cli 0.8.1`'s 30 s HTTP 503 timeout:** Provisions GPUs asynchronously through Google's Colab Public API (`POST /v1beta/runtimes` + LRO `:wait?timeout=30s`), then executes cells over Jupyter WebSocket via `colab --auth=adc --public-api exec`.
- **Single-slot GPU sharing (`bsqlite` WAL):** Multiple local agents (Antigravity, Claude Code, subagents, Makefiles) query live GPU status and enqueue cell-based tickets (`JOB-1`, `JOB-2`, …) concurrently without colliding on the single Jupyter kernel or triggering HTTP 412/429.
- **Greedy GPU ladder + T4 upgrade retry:** Always aims highest tier first (`G4` → `H100` → `A100:HIGHMEM` → `A100:STANDARD` → `L4` → `T4:HIGHMEM`). `T4` is the absolute floor (never CPU); landing on `T4` automatically retries the `L4+` ladder when idle unless `--allow-t4-stay` is specified.
- **Greedy hold & user-approved disconnect:** `L4`, `A100`, `H100`, and `G4` runtimes are kept hot with 15-minute token refreshes + `nvidia-smi` heartbeats and are **never disconnected** without explicit user approval (`--i-have-user-approval` / `confirm_user_approved: true`).
- **Mandatory VM cleanup invariant:** Every ticket runs in `/content/plasma/jobs/JOB-<n>` and automatically executes a final `_plasma_cleanup` cell (`rm -rf` work dir, `gc.collect()` + `torch.cuda.empty_cache()`, VRAM leak check → automatic `colab restart-kernel` if VRAM stays `> 2048 MiB`, preserving the VM).
- **Out-of-band GCS staging + secret redaction:** Enforces `colab-staging/` prefix isolation, mints a fresh short-lived `GCS_ACCESS_TOKEN` per job via `gcloud` (never stored in SQLite or process argv), and redacts OAuth/Bearer/API tokens from all logs.

## GPU Ladder

| Rung | Tier | Hardware | VRAM | RT / OptiX |
|---:|---|---|---|---|
| 1 | `G4` | NVIDIA RTX PRO 6000 Blackwell | 96 GB GDDR7 | 188 4th-gen RT + 4× NVENC |
| 2 | `H100` | NVIDIA H100 (Hopper) | 80 GB HBM3 | CUDA |
| 3 | `A100:HIGHMEM` | NVIDIA A100 80 GB (Ampere) | 80 GB HBM2e | CUDA |
| 4 | `A100:STANDARD` | NVIDIA A100 40 GB (Ampere) | 40 GB HBM2e | CUDA |
| 5 | `L4` | NVIDIA L4 (Ada Lovelace) | 24 GB GDDR6 | 58 3rd-gen RT + 4× NVENC |
| 6 | `T4:HIGHMEM` | NVIDIA Tesla T4 (Turing, floor) | 16 GB GDDR6 | 1st-gen RT |

## Prerequisites

1. **Blood `0.0.28`**, **`gcloud`**, **`colab`** (`google-colab-cli`), and system **`curl`**.
2. ADC credentials with the `colaboratory` scope and a GCP quota project with `colaboratory.googleapis.com` enabled:
   ```sh
   gcloud auth application-default login \
     --scopes=openid,https://www.googleapis.com/auth/cloud-platform,https://www.googleapis.com/auth/userinfo.email,https://www.googleapis.com/auth/colaboratory
   gcloud auth application-default set-quota-project <YOUR_PROJECT_ID>
   gcloud services enable colaboratory.googleapis.com --project=<YOUR_PROJECT_ID>
   ```

## Build & Install

```sh
make pipeline   # doctor, lock, check, lint --dead, bandage, test --guard, build, dist, dist-verify, security
make install    # installs signed arm64 binary to ~/.local/bin/plasma
```

## Quick Start

```sh
# 1. Start the central daemon (boots: PREFLIGHT -> ADOPT_OR_ACQUIRE -> PROBE_VM -> READY_HOT)
plasma daemon start --profile modeling

# 2. Check live daemon phase, GPU telemetry, queue, and 2/min · 8/4h · 20/day create quota
plasma status --json
plasma quota --json

# 3. Schedule a cell-based GPU ticket (auto-appends mandatory VM cleanup cell)
export PLASMA_GCS_BUCKET=my-staging-bucket
plasma submit --title "OptiX Bake" --file bake.py --min-tier L4 --optix \
  --gcs-prefix colab-staging/my-job/ --json

# 4. Poll progress & logs
plasma jobs --json
plasma job JOB-1 --json
plasma logs JOB-1 --tail 80
plasma wait JOB-1 --json

# 5. Terminate GPU ONLY with explicit user approval
plasma disconnect --i-have-user-approval --reason "Done with modeling batch"
```

## MCP Server (`plasma mcp`)

Point any MCP client at `plasma mcp` (see [`.mcp.json`](.mcp.json)). Exposes 9 strict-schema tools:

| Tool | Purpose |
|---|---|
| `gpu_status` | Live daemon phase, GPU tier/VRAM/temp/OptiX, burn rate, active job, queue & quota |
| `quota_status` | Rolling 1m/4h/24h `create_runtime_requests` headroom & CU balance |
| `submit_job` | Enqueue a 1..N cell job ticket (`JOB-n`) with automatic trailing cleanup cell |
| `list_jobs` | Filterable queue/history with status counts (default `limit=20`) |
| `get_job` | Ticket detail, per-cell exit codes/durations, GCS manifest & cleanup verification |
| `get_job_logs` | Paginated stdout/stderr logs (`tail_lines=80` default) |
| `cancel_job` | Cancel queued job or skip remaining cells and run cleanup on running job |
| `request_upgrade` | Ask daemon to retry the `L4+` ladder when idle on temporary `T4` |
| `approve_disconnect` | User-approval-gated runtime termination (`confirm_user_approved: true` required) |

## Companion Menu Bar App ([PlasmaUI](https://github.com/dnvriend/plasma-ui))

**[PlasmaUI](https://github.com/dnvriend/plasma-ui)** is a native macOS top-right menu bar companion app (`LSUIElement`, zero Dock icon) built 100% in pure Blood `0.0.28` + [Visual Blood](https://github.com/dnvriend/visual-blood):

- Full-color Retina **pie chart** of scheduled jobs (Running / Succeeded / Failed / Cancelled / Queued) plus configurable stat readout (defaults to **queued jobs + acquired GPU tier**, e.g. `19 · L4`).
- Click popover with live GPU telemetry, VRAM/GPU gauges, Swift Charts donut breakdown, Colab quota headroom, and filterable job table.
- Dedicated **Job Log & Error Viewer** (`TLogViewer`) with ANSI-stripped tracebacks, silent-failure detection, and **Antigravity (`agy`) session ID attribution**.
- macOS System Settings-aligned **Config…** panel persisted at `~/.config/plasma-ui/config.json`.


## Companion Menu Bar App ([PlasmaUI](https://github.com/dnvriend/plasma-ui))

Monitor your live Plasma Colab GPU and job queue directly from the macOS top-right menu bar with **[`dnvriend/plasma-ui`](https://github.com/dnvriend/plasma-ui)** (100% pure Blood `0.0.28` + [Visual Blood](https://github.com/dnvriend/visual-blood)):

- Full-color Retina pie chart menu bar icon + configurable stat readout (**default: queued job count + acquired GPU tier**, e.g. `19 · L4`), zero Dock icon (`LSUIElement`).
- Live popover with acquired GPU instance details, VRAM/GPU gauges, Scheduled Jobs donut chart, Colab quota headroom, and filterable job table.
- Built-in **Job Log & Error Viewer** (`TLogViewer`) with ANSI-stripped tracebacks, silent-error extraction, and automatic **Antigravity (`agy`) session ID attribution** (powered by Plasma's automatic `ANTIGRAVITY_CONVERSATION_ID` capture + retroactive transcript correlation).
- Native macOS System Settings-aligned **Config** panel (`TSettingsGroup`, persisted at `~/.config/plasma-ui/config.json`).
