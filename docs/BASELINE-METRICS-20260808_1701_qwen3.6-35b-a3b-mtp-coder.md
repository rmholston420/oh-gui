# Phase 0 Baseline Metrics Report

**Run directory:** `/home/rmholston/.oh-gui/baseline/20260808_1701_qwen3.6-35b-a3b-mtp-coder_run`  
**Generated:** 2026-08-08 23:06 EDT  
**Tasks recorded:** 8 (8 completed, 0 not)

Required by `docs/specs/02-repo-setup.md` items 5-7. Measured against the **unmodified** stock Agent Canvas run copy, driven by hand. Every figure below is either read from git, sampled from the GPU, or marked by the operator at the moment it happened. Nothing is reconstructed after the fact.

## Stack actually under test

Read from the running app's `/server_info`, not from a pin file:

- `{"python_version": "3.12.13 (main, May  4 2026, 21:09:48) [Clang 22.1.3 ]", "sdk_version": "1.41.0", "tools_version": "1.41.0", "version": "1.41.0", "workspace_version": "1.41.0"}`

## Models actually resident (spec item 7)

Sampled from `ollama ps` during the runs, not read from a settings screen:

- `qwen3.6:35b-a3b-mtp-coder`

## Per task (spec item 5)

| Task | Outcome | Time to first review | Turns to acceptance | Lines accepted | …without inspection | Lost track | Peak °C | Peak W | Throttled |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| t01 | completed | — | — | — | — | — | 75 | 435.5 | no |
| t02 | completed | — | — | — | — | — | 75 | 434.7 | no |
| t03 | completed | — | — | — | — | — | 74 | 434.6 | no |
| t04 | completed | — | — | — | — | — | 74 | 440.9 | no |
| t05 | completed | — | — | — | — | — | 69 | 383.4 | no |
| t06 | completed | — | — | — | — | — | 69 | 397.8 | no |
| t07 | completed | — | — | — | — | — | 69 | 385.1 | no |
| t08 | completed | — | — | — | — | — | 72 | 408.6 | no |

## What was actually measured (automated run)

| Task | ACCEPTED | Gate | Regression | Turns | Files | +Lines | 1st msg | To idle | Peak °C | Tool errs |
|---|---|---|---|---:|---:|---:|---:|---:|---:|---:|
| t01 | **yes** | pass | none | 3 | 2 | 17 | 21.9 s | 37.7 s | 75 | 2 |
| t02 | **yes** | pass | none | 8 | 2 | 9 | 8.5 s | 29.2 s | 75 | 2 |
| t03 | **yes** | pass | none | 4 | 3 | 42 | 11.5 s | 33.1 s | 74 | 2 |
| t04 | **yes** | pass | none | 5 | 2 | 17 | 13.8 s | 28.4 s | 74 | 2 |
| t05 | **yes** | pass | none | 3 | 2 | 19 | 15 s | 28.3 s | 69 | 4 |
| t06 | **yes** | pass | none | 6 | 2 | 23 | 7.6 s | 31.4 s | 69 | 3 |
| t07 | no | fail | none | 1 | 0 | 0 | 14.8 s | 21.9 s | 69 | 2 |
| t08 | **yes** | pass | none | 7 | 1 | 38 | 33.3 s | 84.1 s | 72 | 3 |

**20 agent tool-call errors across 8 of 8 cells (t01, t02, t03, t04, t05, t06, t07, t08).** Read from the conversation event log, not the screen. These are overwhelmingly `Arguments: unparseable JSON` — the model emitting malformed tool-call JSON, which the agent retries. They consume turns and can end a run early, so turn counts and timings include this cost. It is a property of the model on this runtime, not a harness fault.

**Changed no files at all: t07.** These did not attempt the task. Any pass recorded against them would be an artifact of the harness.

Acceptance gates ran on Python 3.14.4. If this differs from the agent's runtime, annotation semantics differ (PEP 649) and results are suspect.

## Aggregate over completed tasks only

- Mean time to first review: **—**
- Mean turns to acceptance: **—**
- Lines accepted: **0**, of which **0** (—) without inspection
- Lost-track incidents: **0**
- **Accepted (task gate passed AND no regression): 7/8** — t01, t02, t03, t04, t05, t06, t08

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

