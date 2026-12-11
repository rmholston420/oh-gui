# Phase 0 Baseline Metrics Report

**Run directory:** `/home/rmholston/.oh-gui/baseline/20260808_1416_qwen3.6-27b_run`  
**Generated:** 2026-08-08 23:06 EDT  
**Tasks recorded:** 8 (8 completed, 0 not)

Required by `docs/specs/02-repo-setup.md` items 5-7. Measured against the **unmodified** stock Agent Canvas run copy, driven by hand. Every figure below is either read from git, sampled from the GPU, or marked by the operator at the moment it happened. Nothing is reconstructed after the fact.

## Stack actually under test

Read from the running app's `/server_info`, not from a pin file:

- `{"python_version": "3.12.13 (main, May  4 2026, 21:09:48) [Clang 22.1.3 ]", "sdk_version": "1.41.0", "tools_version": "1.41.0", "version": "1.41.0", "workspace_version": "1.41.0"}`

## Models actually resident (spec item 7)

Sampled from `ollama ps` during the runs, not read from a settings screen:

- `qwen3.6:27b`

## Per task (spec item 5)

| Task | Outcome | Time to first review | Turns to acceptance | Lines accepted | …without inspection | Lost track | Peak °C | Peak W | Throttled |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| t01 | completed | — | — | — | — | — | 70 | 449.4 | no |
| t02 | completed | — | — | — | — | — | 78 | 451.2 | no |
| t03 | completed | — | — | — | — | — | 79 | 451.9 | no |
| t04 | completed | — | — | — | — | — | 79 | 444.4 | no |
| t05 | completed | — | — | — | — | — | 80 | 450.2 | no |
| t06 | completed | — | — | — | — | — | 78 | 450.3 | no |
| t07 | completed | — | — | — | — | — | 81 | 441.0 | no |
| t08 | completed | — | — | — | — | — | 82 | 449.2 | no |

## What was actually measured (automated run)

| Task | ACCEPTED | Gate | Regression | Turns | Files | +Lines | 1st msg | To idle | Peak °C | Tool errs |
|---|---|---|---|---:|---:|---:|---:|---:|---:|---:|
| t01 | no | — | none | 5 | 2 | 16 | 49 s | 93.4 s | 70 | 2 |
| t02 | no | — | none | 14 | 2 | 12 | 60.1 s | 226.2 s | 78 | 1 |
| t03 | no | — | none | 7 | 3 | 39 | 32.8 s | 132.5 s | 79 | 1 |
| t04 | no | — | none | 1 | 0 | 0 | 59.2 s | 68.4 s | 79 | 4 |
| t05 | no | — | none | 10 | 3 | 25 | 40.9 s | 194 s | 80 | 2 |
| t06 | no | — | none | 4 | 2 | 30 | 37.9 s | 118.4 s | 78 | 1 |
| t07 | no | — | none | 3 | 2 | 81 | 38.8 s | 98 s | 81 | 1 |
| t08 | no | — | none | 17 | 2 | 55 | 35.7 s | 246 s | 82 | 2 |

**14 agent tool-call errors across 8 of 8 cells (t01, t02, t03, t04, t05, t06, t07, t08).** Read from the conversation event log, not the screen. These are overwhelmingly `Arguments: unparseable JSON` — the model emitting malformed tool-call JSON, which the agent retries. They consume turns and can end a run early, so turn counts and timings include this cost. It is a property of the model on this runtime, not a harness fault.

**Changed no files at all: t04.** These did not attempt the task. Any pass recorded against them would be an artifact of the harness.

## Aggregate over completed tasks only

- Mean time to first review: **—**
- Mean turns to acceptance: **—**
- Lines accepted: **0**, of which **0** (—) without inspection
- Lost-track incidents: **0**
- **Accepted (task gate passed AND no regression): 0/8** — none

Abandoned tasks are excluded from the means and listed above with their outcome. They are the more interesting data point and must not be averaged away.

## Mental-model formation (spec item 6)

| Task | Turns before first corrective instruction | Encoded durably? | Instruction |
|---|---:|---|---|
| — | — | — | none recorded |

## Tool-call failure signatures (08-telemetry.md 8.6)

None recorded.

## Operator notes

- **t01** — Automated run (drive_task.mjs). Single-shot: the task card is submitted verbatim once and the agent runs unattended to idle. No human review, no follow-up turns, no accept gate (Confirmation policy is NeverConfirm). Null metrics above are NOT ZERO — they are not measurable this way.
- **t02** — Automated run (drive_task.mjs). Single-shot: the task card is submitted verbatim once and the agent runs unattended to idle. No human review, no follow-up turns, no accept gate (Confirmation policy is NeverConfirm). Null metrics above are NOT ZERO — they are not measurable this way.
- **t03** — Automated run (drive_task.mjs). Single-shot: the task card is submitted verbatim once and the agent runs unattended to idle. No human review, no follow-up turns, no accept gate (Confirmation policy is NeverConfirm). Null metrics above are NOT ZERO — they are not measurable this way.
- **t04** — Automated run (drive_task.mjs). Single-shot: the task card is submitted verbatim once and the agent runs unattended to idle. No human review, no follow-up turns, no accept gate (Confirmation policy is NeverConfirm). Null metrics above are NOT ZERO — they are not measurable this way.
- **t05** — Automated run (drive_task.mjs). Single-shot: the task card is submitted verbatim once and the agent runs unattended to idle. No human review, no follow-up turns, no accept gate (Confirmation policy is NeverConfirm). Null metrics above are NOT ZERO — they are not measurable this way.
- **t06** — Automated run (drive_task.mjs). Single-shot: the task card is submitted verbatim once and the agent runs unattended to idle. No human review, no follow-up turns, no accept gate (Confirmation policy is NeverConfirm). Null metrics above are NOT ZERO — they are not measurable this way.
- **t07** — Automated run (drive_task.mjs). Single-shot: the task card is submitted verbatim once and the agent runs unattended to idle. No human review, no follow-up turns, no accept gate (Confirmation policy is NeverConfirm). Null metrics above are NOT ZERO — they are not measurable this way.
- **t08** — Automated run (drive_task.mjs). Single-shot: the task card is submitted verbatim once and the agent runs unattended to idle. No human review, no follow-up turns, no accept gate (Confirmation policy is NeverConfirm). Null metrics above are NOT ZERO — they are not measurable this way.

