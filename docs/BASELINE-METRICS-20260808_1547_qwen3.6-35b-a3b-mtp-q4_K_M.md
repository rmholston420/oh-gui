# Phase 0 Baseline Metrics Report

**Run directory:** `/home/rmholston/.oh-gui/baseline/20260808_1547_qwen3.6-35b-a3b-mtp-q4_K_M_run`  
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
| t01 | completed | — | — | — | — | — | 75 | 434.6 | no |
| t02 | completed | — | — | — | — | — | 74 | 433.1 | no |
| t03 | completed | — | — | — | — | — | 74 | 435.3 | no |
| t04 | completed | — | — | — | — | — | 73 | 434.9 | no |
| t05 | completed | — | — | — | — | — | 68 | 375.9 | no |
| t06 | completed | — | — | — | — | — | 71 | 382.8 | no |
| t07 | completed | — | — | — | — | — | 68 | 374.2 | no |
| t08 | completed | — | — | — | — | — | 65 | 343.0 | no |

## What was actually measured (automated run)

| Task | ACCEPTED | Gate | Regression | Turns | Files | +Lines | 1st msg | To idle | Peak °C | Tool errs |
|---|---|---|---|---:|---:|---:|---:|---:|---:|---:|
| t01 | **yes** | pass | none | 6 | 2 | 18 | 21.7 s | 42.9 s | 75 | 2 |
| t02 | **yes** | pass | none | 13 | 2 | 14 | 9.2 s | 62.7 s | 74 | 3 |
| t03 | **yes** | pass | none | 3 | 2 | 48 | 30.5 s | 47.6 s | 74 | 2 |
| t04 | **yes** | pass | none | 4 | 2 | 13 | 31.1 s | 46.5 s | 73 | 2 |
| t05 | **yes** | pass | none | 8 | 2 | 18 | 10.4 s | 39.1 s | 68 | 2 |
| t06 | **yes** | pass | none | 1 | 2 | 23 | 70.1 s | 77.3 s | 71 | 4 |
| t07 | **yes** | pass | none | 4 | 3 | 75 | 27.5 s | 46 s | 68 | 1 |
| t08 | no | fail | none | 1 | 0 | 0 | 17 s | 24.1 s | 65 | 3 |

**19 agent tool-call errors across 8 of 8 cells (t01, t02, t03, t04, t05, t06, t07, t08).** Read from the conversation event log, not the screen. These are overwhelmingly `Arguments: unparseable JSON` — the model emitting malformed tool-call JSON, which the agent retries. They consume turns and can end a run early, so turn counts and timings include this cost. It is a property of the model on this runtime, not a harness fault.

**Changed no files at all: t08.** These did not attempt the task. Any pass recorded against them would be an artifact of the harness.

Acceptance gates ran on Python 3.14.4. If this differs from the agent's runtime, annotation semantics differ (PEP 649) and results are suspect.

## Aggregate over completed tasks only

- Mean time to first review: **—**
- Mean turns to acceptance: **—**
- Lines accepted: **0**, of which **0** (—) without inspection
- Lost-track incidents: **0**
- **Accepted (task gate passed AND no regression): 7/8** — t01, t02, t03, t04, t05, t06, t07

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

