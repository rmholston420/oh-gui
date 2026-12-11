# Phase 0 Baseline Metrics Report

**Run directory:** `/home/rmholston/.oh-gui/baseline/20260808_1015_run`  
**Generated:** 2026-08-08 23:06 EDT  
**Tasks recorded:** 1 (0 completed, 1 not)

Required by `docs/specs/02-repo-setup.md` items 5-7. Measured against the **unmodified** stock Agent Canvas run copy, driven by hand. Every figure below is either read from git, sampled from the GPU, or marked by the operator at the moment it happened. Nothing is reconstructed after the fact.

## Stack actually under test

Read from the running app's `/server_info`, not from a pin file:

- `{"python_version": "3.12.13 (main, May  4 2026, 21:09:48) [Clang 22.1.3 ]", "sdk_version": "1.40.1", "tools_version": "1.40.1", "version": "1.40.1", "workspace_version": "1.40.1"}`

## Models actually resident (spec item 7)

Sampled from `ollama ps` during the runs, not read from a settings screen:

- `qwen3-embedding:4b`
- `qwen3.6:27b`
- `qwen3.6:27b-mtp-coder`
- `qwen3.6:27b-mtp-q4_K_M`
- `qwen3.6:35b-a3b-mtp-coder`
- `qwen3.6:35b-a3b-mtp-q4_K_M`

## Per task (spec item 5)

| Task | Outcome | Time to first review | Turns to acceptance | Lines accepted | …without inspection | Lost track | Peak °C | Peak W | Throttled |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| t01 | abandoned | — | — | 0 | 0 | 0 | 82 | 453.5 | no |

## What was actually measured (automated run)

| Task | ACCEPTED | Gate | Regression | Turns | Files | +Lines | 1st msg | To idle | Peak °C | Tool errs |
|---|---|---|---|---:|---:|---:|---:|---:|---:|---:|
| t01 | no | — | — | 0 | — | — | — | — | 82 | ? |

## Aggregate over completed tasks only

- Mean time to first review: **—**
- Mean turns to acceptance: **—**
- Lines accepted: **0**, of which **0** (—) without inspection
- Lost-track incidents: **0**
- **Accepted (task gate passed AND no regression): 0/1** — none

Abandoned tasks are excluded from the means and listed above with their outcome. They are the more interesting data point and must not be averaged away.

## Mental-model formation (spec item 6)

| Task | Turns before first corrective instruction | Encoded durably? | Instruction |
|---|---:|---|---|
| — | — | — | none recorded |

## Tool-call failure signatures (08-telemetry.md 8.6)

None recorded.

