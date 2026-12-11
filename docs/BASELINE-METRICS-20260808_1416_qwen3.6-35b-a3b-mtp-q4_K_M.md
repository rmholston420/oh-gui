# Phase 0 Baseline Metrics Report

**Run directory:** `/home/rmholston/.oh-gui/baseline/20260808_1416_qwen3.6-35b-a3b-mtp-q4_K_M_run`  
**Generated:** 2026-08-08 23:06 EDT  
**Tasks recorded:** 8 (8 completed, 0 not)

Required by `docs/specs/02-repo-setup.md` items 5-7. Measured against the **unmodified** stock Agent Canvas run copy, driven by hand. Every figure below is either read from git, sampled from the GPU, or marked by the operator at the moment it happened. Nothing is reconstructed after the fact.

## Stack actually under test

Read from the running app's `/server_info`, not from a pin file:

- `{"python_version": "3.12.13 (main, May  4 2026, 21:09:48) [Clang 22.1.3 ]", "sdk_version": "1.41.0", "tools_version": "1.41.0", "version": "1.41.0", "workspace_version": "1.41.0"}`

## Models actually resident (spec item 7)

Sampled from `ollama ps` during the runs, not read from a settings screen:

- `qwen3.6:35b-a3b-mtp-q4_K_M`

## Per task (spec item 5)

| Task | Outcome | Time to first review | Turns to acceptance | Lines accepted | …without inspection | Lost track | Peak °C | Peak W | Throttled |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| t01 | completed | — | — | — | — | — | 76 | 434.7 | no |
| t02 | completed | — | — | — | — | — | 75 | 448.7 | no |
| t03 | completed | — | — | — | — | — | 75 | 440.7 | no |
| t04 | completed | — | — | — | — | — | 74 | 440.2 | no |
| t05 | completed | — | — | — | — | — | 71 | 379.0 | no |
| t06 | completed | — | — | — | — | — | 69 | 383.2 | no |
| t07 | completed | — | — | — | — | — | 73 | 445.4 | no |
| t08 | completed | — | — | — | — | — | 71 | 392.9 | no |

## What was actually measured (automated run)

| Task | ACCEPTED | Gate | Regression | Turns | Files | +Lines | 1st msg | To idle | Peak °C | Tool errs |
|---|---|---|---|---:|---:|---:|---:|---:|---:|---:|
| t01 | no | — | none | 7 | 2 | 17 | 23.7 s | 44.3 s | 76 | 2 |
| t02 | no | — | none | 13 | 2 | 12 | 7.3 s | 92.2 s | 75 | 4 |
| t03 | no | — | fail | 3 | 2 | 29 | 14 s | 34.8 s | 75 | 4 |
| t04 | no | — | none | 7 | 2 | 14 | 23.6 s | 53.1 s | 74 | 1 |
| t05 | no | — | none | 9 | 3 | 25 | 15.9 s | 61.3 s | 71 | 2 |
| t06 | no | — | none | 5 | 2 | 23 | 26.7 s | 86.8 s | 69 | 4 |
| t07 | no | — | none | 9 | 4 | 117 | 20 s | 124.4 s | 73 | 3 |
| t08 | no | — | none | 10 | 1 | 41 | 10.2 s | 61.1 s | 71 | 3 |

**23 agent tool-call errors across 8 of 8 cells (t01, t02, t03, t04, t05, t06, t07, t08).** Read from the conversation event log, not the screen. These are overwhelmingly `Arguments: unparseable JSON` — the model emitting malformed tool-call JSON, which the agent retries. They consume turns and can end a run early, so turn counts and timings include this cost. It is a property of the model on this runtime, not a harness fault.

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

