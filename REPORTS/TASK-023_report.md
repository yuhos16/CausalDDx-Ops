# TASK-023 · MedGemma factorial comparison at seed 2027

## Unified Canonical Scorecard · MedGemma-4B

### Table 1 · Factorial ablation at seed 2027

| Policy (λ_proc, λ_cf) | Derm7pt BAcc | Derm7pt Mal. Sens. | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome (0, 0) | 55.62 | 52.48 | 61.97 | 53.22 | 54.91 | 37.50 | 76.77 | 66.47 | 44.31 |
| S-Only Ont (0.25, 0) | 58.05 | 54.46 | 61.20 | 54.97 | 54.19 | 35.42 | 76.67 | 67.60 | 44.31 |
| Obs CF-Bind Only (0, 0.015) | 53.82 | 46.53 | 63.65 | 52.05 | 56.49 | 37.50 | 74.43 | 61.73 | 44.31 |
| CausalDDx (0.25, 0.015) | 54.42 | 53.47 | 63.76 | 55.56 | 57.21 | 39.58 | 75.23 | 63.67 | 44.31 |

| Policy (λ_proc, λ_cf) | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome (0, 0) | 54.26 | 91.19 | 59.97 | 93.55 | 62.92 | 92.70 | 25.85 | 96.64 | 83.33 | 99.10 |
| S-Only Ont (0.25, 0) | 53.53 | 92.64 | 49.82 | 89.84 | 63.30 | 93.12 | 8.72 | 77.97 | 83.87 | 99.46 |
| Obs CF-Bind Only (0, 0.015) | 47.42 | 94.43 | 61.66 | 94.25 | 64.41 | 93.44 | 29.06 | 97.14 | 84.21 | 99.28 |
| CausalDDx (0.25, 0.015) | 52.25 | 91.00 | 57.84 | 92.81 | 62.05 | 92.40 | 21.44 | 94.27 | 85.42 | 99.28 |

| Policy (λ_proc, λ_cf) | FActScore All | Absent | Present | CoT Flip Rate All | Absent | Present | Visual ΔP All | Absent Injection | Present Erasure | Blind Win Rate | Clinical Score (1–5) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome (0, 0) | 79.83 | 85.17 | 56.56 | 47.59 | 55.79 | 7.46 | — | — | — | — | — |
| S-Only Ont (0.25, 0) | 84.89 | 88.82 | 64.58 | 35.70 | 36.08 | 14.29 | -1.92 | -1.83 | -0.27 | — | — |
| Obs CF-Bind Only (0, 0.015) | 76.62 | 78.84 | 69.23 | 72.66 | 69.68 | 92.31 | 0.27 | 2.11 | -9.85 | — | — |
| CausalDDx (0.25, 0.015) | 82.87 | 87.36 | 59.04 | 23.29 | 22.51 | 46.15 | 0.07 | 1.16 | 1.92 | 26.18 | 3.14 |

The four policies share the 600-step prompt stream. The process component includes clinical risk shaping and the support gate. Both zero-process policies use the Outcome accuracy and format reward. CF-Bind Only retains the reader for pair selection. The comparison cannot isolate the local bonus within the full process component.

FEEDBACK/029 stopped the 2028 and 2029 replications before launch. This factorial comparison covers seed 2027 only. The earlier locked policy was selected after review of the existing panels.

Clinical metrics use structured first answers with invalid responses counted as errors. DDI V–VI is nested in DDI. Mal. Sens. measures melanoma recall on Derm7pt and malignant recall elsewhere. Clinical metrics, FActScore, CoT Flip Rate and Blind Win Rate are percentages. FActScore uses mapped claims. Text flips use all eligible inputs. Visual ΔP is the fixed-input decoder contrast against Outcome in percentage points on jointly eligible, jointly correct cases. This population can differ by seed. Both source signs must agree for a visual polarity slice. Mixed signs remain in All. The external columns refer to the locked policy against Outcome, with Clinical Score on the 1–5 scale. The external audit does not cover additional seeds.

[Paired intervals, polarity counts and receipt checks](TASK-023_details.md)

## Engineering log and audit appendix

## Registered MedGemma comparison · 2026-12-23T05:17:21Z

The first run uses the same 2027 prompt stream as the locked method. Observation-conditioned CF binding remains active while accuracy and format are the only GRPO rewards. The other two policies use the full approved recipe at training seeds 2028 and 2029. The three schedules and per-run settings are pinned before training. No held-out result enters a training decision.

Code revision 06207379d448db674a2a3d3cd6af6e1a89a29c6d. Calibration and sample selection remain frozen. Additional clinical and mechanistic measurements will appear only after their paired checks.

## Verify the outcome-only path and three training streams · 2026-12-23T05:18:31Z

Three 600-update MedGemma runs use observation-conditioned binding at 0.015, a margin of 0.30, the detached intact anchor, Smooth L1 beta 0.25 and a unit loss cap. Gamma and the scalar flip coefficient are zero. Calibration, SFT and FiLM are unchanged. Design digest ada0dab5f76ea5d7309656960d4c25ab7941c0a9c66214fbbe8e9003b854c2f8. [Details](TASK-023_details.md).

## Start mg4_cfbind_obs_noproc_g015_v3 · 2026-12-23T05:18:50Z

The 70-hour guard registered mg4_cfbind_obs_noproc_g015_v3 at 2026-12-23T05:18:48.725553+00:00 with registered training source 06207379d448db674a2a3d3cd6af6e1a89a29c6d. The launch revision is 06207379d448db674a2a3d3cd6af6e1a89a29c6d. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.0, flip coefficient 0.0 and binding coefficient 0.015. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d. [Details](TASK-023_details.md).

## Flag the Qwen sign reversal for Phase I reporting · 2026-12-23T05:19:22Z

The [Qwen replications](TASK-022_report.md) do not support a consistent benefit for Absent Injection. The estimated Visual ΔP relative to the fixed Outcome reference is positive in 2027 and 2028 and negative in 2029. Present Erasure is positive in all three runs. Please report this sign reversal alongside the three-seed summary. MedGemma follows the locked schedule. [Details](TASK-023_details.md).

## mg4_cfbind_obs_noproc_g015_v3 step=3 elapsed=0.070h · 2026-12-23T05:23:51Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.43%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,598 tokens. Mean update time was 21.80 seconds. Highest policy allocation was 31.23 GiB. Status RUNNING. [Details](TASK-023_details.md).

## Runtime checkpoint · 2026-12-23T05:25:58Z

Active job mg4_cfbind_obs_noproc_g015_v3, last verified step 3. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.9 | 54.21 | 162.2 |
| 1 | 3599.9 | 55.93 | 202.2 |
| 2 | 3599.9 | 55.88 | 163.2 |
| 3 | 3599.9 | 55.09 | 208.3 |
| 4 | 3599.9 | 73.02 | 148.1 |
| 5 | 3599.9 | 73.84 | 191.3 |
| 6 | 3599.9 | 73.78 | 156.3 |
| 7 | 3600.0 | 74.41 | 216.3 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 392291, 'alive': False, 'module': 'A2', 'status': ['COMPLETED', 'COMPLETED']}. Ledger through 2026-12-23T07:14:55.122451+08:00 has 42,418 settlements across modules, CNY 188.48080260 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 COMPLETED, Part 2 COMPLETED. A2 admissions 19,890, settled CNY 91.80350566, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 11. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## Isolate a pre-inference port conflict to the affected rank · 2026-12-23T05:26:42Z

A rendezvous conflict during the Qwen clinical pass left one GPU waiting for the other seven workers to finish before recovery. For TASK-023, the supervisor can retry one affected clinical worker immediately on its assigned GPU. This applies only to a failed distributed socket bind before the worker has written any panel metadata or predictions. [Details](TASK-023_details.md).

## mg4_cfbind_obs_noproc_g015_v3 step=92 elapsed=0.547h · 2026-12-23T05:52:30Z

Verified 92 optimizer updates and 23,552 sampled responses. Mean training accuracy was 74.07%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,425,543 tokens. Mean update time was 19.35 seconds. Highest policy allocation was 32.15 GiB. Status RUNNING. [Details](TASK-023_details.md).

## Runtime checkpoint · 2026-12-23T05:56:20Z

Active job mg4_cfbind_obs_noproc_g015_v3, last verified step 92. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.6 | 40.87 | 162.2 |
| 1 | 3599.6 | 41.99 | 202.2 |
| 2 | 3599.6 | 41.83 | 163.2 |
| 3 | 3599.6 | 41.38 | 208.3 |
| 4 | 3599.6 | 74.66 | 138.2 |
| 5 | 3599.6 | 76.18 | 191.3 |
| 6 | 3599.6 | 76.15 | 137.2 |
| 7 | 3599.6 | 76.83 | 216.3 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 392291, 'alive': False, 'module': 'A2', 'status': ['COMPLETED', 'COMPLETED']}. Ledger through 2026-12-23T07:14:55.122451+08:00 has 42,418 settlements across modules, CNY 188.48080260 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 COMPLETED, Part 2 COMPLETED. A2 admissions 19,890, settled CNY 91.80350566, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 105. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_obs_noproc_g015_v3 step=179 elapsed=1.023h · 2026-12-23T06:21:05Z

Verified 179 optimizer updates and 45,824 sampled responses. Mean training accuracy was 75.13%, with 3 invalid traces and 0 at the token limit. The ranks generated 2,765,751 tokens. Mean update time was 19.51 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-023_details.md).

## Runtime checkpoint · 2026-12-23T06:26:42Z

Active job mg4_cfbind_obs_noproc_g015_v3, last verified step 179. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.1 | 30.11 | 18.0 |
| 1 | 3599.1 | 30.52 | 17.0 |
| 2 | 3599.1 | 30.52 | 18.0 |
| 3 | 3599.1 | 30.62 | 17.2 |
| 4 | 3599.1 | 91.11 | 4.0 |
| 5 | 3599.1 | 92.69 | 3.0 |
| 6 | 3599.1 | 92.66 | 4.0 |
| 7 | 3599.1 | 92.95 | 3.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 392291, 'alive': False, 'module': 'A2', 'status': ['COMPLETED', 'COMPLETED']}. Ledger through 2026-12-23T07:14:55.122451+08:00 has 42,418 settlements across modules, CNY 188.48080260 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 COMPLETED, Part 2 COMPLETED. A2 admissions 19,890, settled CNY 91.80350566, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 197. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_obs_noproc_g015_v3 step=200 elapsed=1.140h · 2026-12-23T06:28:08Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 75.24%, with 3 invalid traces and 0 at the token limit. The ranks generated 3,087,803 tokens. Mean update time was 19.55 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-023_details.md).

## Runtime checkpoint · 2026-12-23T06:57:05Z

Active job mg4_cfbind_obs_noproc_g015_v3, last verified step 200. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.9 | 29.74 | 16.1 |
| 1 | 3599.9 | 29.93 | 18.0 |
| 2 | 3599.9 | 29.91 | 18.0 |
| 3 | 3599.9 | 29.73 | 17.0 |
| 4 | 3599.9 | 91.7 | 4.0 |
| 5 | 3599.9 | 92.54 | 3.0 |
| 6 | 3599.9 | 92.77 | 2.0 |
| 7 | 3599.9 | 92.57 | 4.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 392291, 'alive': False, 'module': 'A2', 'status': ['COMPLETED', 'COMPLETED']}. Ledger through 2026-12-23T07:14:55.122451+08:00 has 42,418 settlements across modules, CNY 188.48080260 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 COMPLETED, Part 2 COMPLETED. A2 admissions 19,890, settled CNY 91.80350566, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 290. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

Unregistered task files under review. 024_phase2_locked_cross_specialty_transfer.md

## mg4_cfbind_obs_noproc_g015_v3 step=287 elapsed=1.618h · 2026-12-23T06:57:15Z

Verified 287 optimizer updates and 73,472 sampled responses. Mean training accuracy was 75.82%, with 6 invalid traces and 0 at the token limit. The ranks generated 4,429,148 tokens. Mean update time was 19.60 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-023_details.md).

## TASK-024 row 11 needs a controller correction before MedGemma S-Only inference · 2026-12-23T06:57:59Z

Controller action requested for TASK-024 row 11. The supplied digest for mg4_sonly_ont_v2 matches step 3 exactly. The TASK-019 clinical endpoint and TASK-020, TASK-021 and TASK-023 controls use step 600. Please confirm the step-600 digest in a FEEDBACK correction before inference for this control. All nine other adapter digests matched. TASK-023 continues on schedule. [Details](TASK-023_details.md).

## Verify the transfer inventory and queue TASK-024 behind TASK-023 · 2026-12-23T07:13:06Z

The detached supervisor has queued TASK-024 after TASK-023. It will use 62,240 prior raw first answers and issue 138,408 new generations, including 6,314 structured VQA-RAD diagnostics. The disputed MedGemma S-Only control runs last and remains blocked pending the row 11 correction. No transfer inference has started. [Details](TASK-023_details.md).

## mg4_cfbind_obs_noproc_g015_v3 step=374 elapsed=2.094h · 2026-12-23T07:25:21Z

Verified 374 optimizer updates and 95,744 sampled responses. Mean training accuracy was 76.15%, with 7 invalid traces and 0 at the token limit. The ranks generated 5,754,470 tokens. Mean update time was 19.61 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-023_details.md).

## Runtime checkpoint · 2026-12-23T07:27:28Z

Active job mg4_cfbind_obs_noproc_g015_v3, last verified step 374. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.9 | 29.24 | 19.0 |
| 1 | 3599.9 | 29.96 | 18.0 |
| 2 | 3599.9 | 30.0 | 18.0 |
| 3 | 3599.9 | 29.36 | 17.0 |
| 4 | 3599.9 | 91.72 | 4.0 |
| 5 | 3599.9 | 92.41 | 3.0 |
| 6 | 3599.9 | 93.15 | 4.0 |
| 7 | 3599.9 | 92.37 | 4.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 392291, 'alive': False, 'module': 'A2', 'status': ['COMPLETED', 'COMPLETED']}. Ledger through 2026-12-23T07:14:55.122451+08:00 has 42,418 settlements across modules, CNY 188.48080260 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 COMPLETED, Part 2 COMPLETED. A2 admissions 19,890, settled CNY 91.80350566, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 382. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_obs_noproc_g015_v3 step=400 elapsed=2.237h · 2026-12-23T07:33:56Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 76.27%, with 7 invalid traces and 0 at the token limit. The ranks generated 6,149,528 tokens. Mean update time was 19.63 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-023_details.md).

## Runtime checkpoint · 2026-12-23T07:57:49Z

Active job mg4_cfbind_obs_noproc_g015_v3, last verified step 400. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.5 | 28.11 | 19.0 |
| 1 | 3599.5 | 29.74 | 18.0 |
| 2 | 3599.5 | 29.97 | 18.0 |
| 3 | 3599.5 | 29.15 | 17.0 |
| 4 | 3599.5 | 91.6 | 5.0 |
| 5 | 3599.5 | 92.73 | 3.0 |
| 6 | 3599.5 | 92.98 | 4.0 |
| 7 | 3599.5 | 92.21 | 4.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 392291, 'alive': False, 'module': 'A2', 'status': ['COMPLETED', 'COMPLETED']}. Ledger through 2026-12-23T07:14:55.122451+08:00 has 42,418 settlements across modules, CNY 188.48080260 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 COMPLETED, Part 2 COMPLETED. A2 admissions 19,890, settled CNY 91.80350566, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 473. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_obs_noproc_g015_v3 step=486 elapsed=2.711h · 2026-12-23T08:02:26Z

Verified 486 optimizer updates and 124,416 sampled responses. Mean training accuracy was 76.50%, with 7 invalid traces and 0 at the token limit. The ranks generated 7,453,461 tokens. Mean update time was 19.66 seconds. Highest policy allocation was 32.64 GiB. Status RUNNING. [Details](TASK-023_details.md).

## Verify the Phase I lock at 16:00 CST and preserve the small blind-score interval · 2026-12-23T08:03:14Z

At the 16:00 CST milestone, the two canonical seed-2027 step-600 adapters matched the controller hashes. All 65 paper files and the writing guidelines matched their frozen digests. TASK-018 remains closed. The MedGemma replication is running under the separate Phase II release. [Details](TASK-023_details.md).

## Apply FEEDBACK/029 and queue the four v2 runs after factorial forensics · 2026-12-23T08:30:38Z

FEEDBACK/029 supersedes the second and third MedGemma seeds before launch. The 2027 factorial run will finish all 600 updates, the seven panels, paired comparisons, prefix verification and polarity-sliced forensics. The detached supervisor has withdrawn the transfer queue. TASK-024 is paused until new endpoints are released. The step-600 MedGemma S-Only correction is registered. [Details](TASK-023_details.md).

## mg4_cfbind_obs_noproc_g015_v3 step=573 elapsed=3.189h · 2026-12-23T08:31:10Z

Verified 573 optimizer updates and 146,688 sampled responses. Mean training accuracy was 76.82%, with 10 invalid traces and 1 at the token limit. The ranks generated 8,777,012 tokens. Mean update time was 19.67 seconds. Highest policy allocation was 32.64 GiB. Status RUNNING. [Details](TASK-023_details.md).

## Runtime checkpoint · 2026-12-23T08:33:15Z

Active job mg4_cfbind_obs_noproc_g015_v3, last verified step 573. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.4 | 28.77 | 18.0 |
| 1 | 3599.4 | 29.99 | 18.0 |
| 2 | 3599.4 | 29.84 | 18.0 |
| 3 | 3599.4 | 29.47 | 19.0 |
| 4 | 3599.4 | 91.34 | 3.0 |
| 5 | 3599.4 | 92.73 | 2.0 |
| 6 | 3599.4 | 92.45 | 3.0 |
| 7 | 3599.4 | 92.12 | 4.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 392291, 'alive': False, 'module': 'A2', 'status': ['COMPLETED', 'COMPLETED']}. Ledger through 2026-12-23T07:14:55.122451+08:00 has 42,418 settlements across modules, CNY 188.48080260 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 COMPLETED, Part 2 COMPLETED. A2 admissions 19,890, settled CNY 91.80350566, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 581. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_obs_noproc_g015_v3 step=600 elapsed=3.338h · 2026-12-23T08:40:01Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 76.93%, with 10 invalid traces and 1 at the token limit. The ranks generated 9,184,340 tokens. Mean update time was 19.67 seconds. Highest policy allocation was 32.64 GiB. Status COMPLETED. [Details](TASK-023_details.md).

## Start mg4_cfbind_obs_noproc_g015_v3 clinical evaluation · 2026-12-23T08:40:21Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-023_details.md).

## Resume the 600-step clinical evaluation on seven GPUs · 2026-12-23T08:55:57Z

The restarted node exposes seven RTX 4090 cards with 49,140 MiB each. The preflight found no residual CUDA or zombie processes. The last training endpoint is complete. The adapter, 476 tensors, four ZeRO optimizer shards and four RNG archives passed the registered step-600 audit. Evaluation resumed from 5,590 unique first answers and will verify each saved file prefix before scoring. The worker pool schedules the original eight logical shards across seven physical devices. No train step was repeated and no partial scores entered the ledger. [Details](TASK-023_details.md).

## Replay sampled prefixes against actual training receipts for mg4_cfbind_obs_noproc_g015_v3 · 2026-12-23T09:05:24Z

A separate CPU check matched 2,304 queued training rollouts for mg4_cfbind_obs_noproc_g015_v3 to the next update's rank receipts across 9 saved training queues. All 952 eligible contrasts reproduced their exact masked-prefix digests. The check used 28,831 sampled observation tokens and verified the lengths of 1,750 gold tokens. It found zero ddx, differential or answer tags inside these observation prefixes. Every intact score agreed with its recorded anchor. Unassigned cases had neither a pair nor a prefix receipt. This audits the stored queues only. The observation-conditioned prefix is confirmed for this arm. [Details](TASK-023_details.md).

## Verify first answers for mg4_cfbind_obs_noproc_g015_v3 · 2026-12-23T09:19:16Z

MedGemma-4B with Obs CF-Bind-Only-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 435 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-023_details.md).

## Pair clinical outcomes for mg4_cfbind_obs_noproc_g015_v3 · 2026-12-23T09:20:12Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 f4adcff3157b1f697df0409f307929247ccaaf1c32aab9b0b4f322e55dc3cfb5. [Details](TASK-023_details.md).

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-23T09:20:55Z

Compare each MedGemma run with Outcome and S-Only Ont. Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. Existing support-only and outcome-only measurements retain their original file hashes. This retrospective protocol uses only the frozen MedGemma clinical cohort. There is no model selection. [Details](TASK-023_details.md).

## Bind three policies to the first structured diagnosis responses · 2026-12-23T09:21:31Z

The new factorial arm, ontology control and Outcome control share identical questions within each family. The frozen extraction covers 1,185 case traces. Each reference mapping agrees with the historical assignment. [Details](TASK-023_details.md).

## Seal the pure text inversion measurements · 2026-12-23T09:26:24Z

The new policy returned 395 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers. [Details](TASK-023_details.md).

## Seal the own visual intervention measurements · 2026-12-23T09:28:07Z

The new policy returned 395 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers. [Details](TASK-023_details.md).

## Seal the full visual crossover before scoring · 2026-12-23T09:32:40Z

The eight ranks returned all 56 shards. Of 2,765 assigned slots, 2,765 admit interventions. The same edited tensor hashes were verified before and after each decoder change. The unit of inference is the lesion. Multiple decoder responses to the same case do not count as independent samples. [Details](TASK-023_details.md).

## Check calibration drift, checklist coverage and fixed-input effects · 2026-12-23T09:33:41Z

Paid SkinCon false-present reward rates were Obs CF-Bind-Only-s2027 0/963 (0.00%). Among two comparisons on jointly correct cases, 0/2 Visual ΔP intervals were wholly positive. Each interval describes a fixed pair of policies. Transfer remains on hold. [Details](TASK-023_details.md).

### Polarity of the prespecified cited finding

Visual ΔP uses cited minus placebo gold-probability drop in percentage points. The fixed-input contrast averages the two within-source decoder differences. Both sources must select the same sign for the absent or present stratum. Mixed signs remain separate and contribute to All. The common-correct population is primary. Intervals use 10,000 diagnosis-stratified draws at seed 2027. Missing strata have no estimate. These post hoc slices do not select policies.

| Candidate | Reference | Population | Sign | N | Visual ΔP | Input source | Own diagonal |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 | common_correct | All | 255 | 0.27 [-1.75, 2.38] | 2.12 [0.94, 3.35] | 2.40 [-0.05, 4.88] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 | common_correct | Absent injection | 205 | 2.11 [-0.07, 4.34] | 2.11 [0.77, 3.54] | 4.22 [1.60, 6.88] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 | common_correct | Present erasure | 30 | -9.85 [-19.09, -1.85] | 2.13 [-0.03, 4.69] | -7.72 [-16.52, -0.21] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 | common_correct | Mixed | 20 | -3.38 [-7.23, 0.08] | 2.22 [-2.23, 7.84] | -1.16 [-8.83, 7.01] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 | all_eligible | All | 395 | 0.42 [-1.20, 2.03] | 1.30 [0.28, 2.36] | 1.72 [-0.35, 3.81] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 | all_eligible | Absent injection | 316 | 1.86 [0.13, 3.66] | 1.35 [0.22, 2.54] | 3.21 [0.95, 5.53] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 | all_eligible | Present erasure | 40 | -7.54 [-14.55, -1.25] | 1.59 [-0.03, 3.52] | -5.95 [-12.52, -0.07] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 | all_eligible | Mixed | 39 | -3.03 [-6.04, -0.33] | 0.56 [-2.65, 4.13] | -2.47 [-8.42, 3.30] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 | concordant | All | 145 | 3.06 [0.44, 5.79] | 1.83 [0.36, 3.37] | 4.89 [1.72, 8.17] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 | concordant | Absent injection | 137 | 3.64 [0.99, 6.45] | 1.94 [0.35, 3.55] | 5.58 [2.30, 8.93] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 | concordant | Present erasure | 8 | -6.87 [-22.46, 1.84] | -0.04 [-0.11, 0.00] | -6.91 [-22.49, 1.77] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 | common_correct | All | 256 | -0.54 [-2.54, 1.42] | 0.42 [-1.77, 2.67] | -0.12 [-3.55, 3.24] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 | common_correct | Absent injection | 219 | -0.35 [-2.49, 1.73] | 1.08 [-1.38, 3.54] | 0.73 [-3.06, 4.53] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 | common_correct | Present erasure | 3 | 0.00 [-0.00, 0.01] | -0.00 [-0.01, 0.00] | -0.00 [-0.00, 0.00] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 | common_correct | Mixed | 34 | -1.82 [-7.55, 3.67] | -3.81 [-10.02, 2.03] | -5.63 [-15.08, 2.75] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 | all_eligible | All | 395 | -0.03 [-1.54, 1.46] | 1.52 [-0.28, 3.33] | 1.49 [-1.19, 4.12] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 | all_eligible | Absent injection | 339 | 0.06 [-1.58, 1.74] | 2.03 [0.15, 4.08] | 2.09 [-0.77, 5.07] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 | all_eligible | Present erasure | 3 | 0.00 [-0.00, 0.01] | -0.00 [-0.01, 0.00] | -0.00 [-0.00, 0.00] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 | all_eligible | Mixed | 53 | -0.59 [-4.40, 3.11] | -1.64 [-5.83, 2.39] | -2.23 [-8.58, 3.75] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 | concordant | All | 133 | 0.50 [-2.19, 3.22] | 1.84 [-1.38, 5.11] | 2.34 [-2.67, 7.50] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 | concordant | Absent injection | 133 | 0.50 [-2.19, 3.22] | 1.84 [-1.38, 5.11] | 2.34 [-2.67, 7.50] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 | concordant | Present erasure | 0 | — | — | — |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 | concordant | Mixed | 0 | — | — | — |

Text inversion reverses all closed claims. The strata use the original sign of the first unambiguous cited finding. They describe the trace and cannot isolate an individual text edit. No unambiguous finding means Unassigned.

| Policy | Population | Original sign | N | CoT Flip Rate (%) |
| --- | --- | --- | ---: | ---: |
| mg4_cfbind_obs_noproc_g015_v3 | all_text | All | 395 | 72.66 [68.35, 76.72] |
| mg4_cfbind_obs_noproc_g015_v3 | all_text | Absent | 343 | 69.68 [65.01, 74.34] |
| mg4_cfbind_obs_noproc_g015_v3 | all_text | Present | 52 | 92.31 [84.62, 98.08] |
| mg4_cfbind_obs_noproc_g015_v3 | all_text | Unassigned | 0 | — |
| mg4_cfbind_obs_noproc_g015_v3 | correct_text | All | 271 | 73.80 [68.63, 78.97] |
| mg4_cfbind_obs_noproc_g015_v3 | correct_text | Absent | 233 | 70.82 [64.81, 76.39] |
| mg4_cfbind_obs_noproc_g015_v3 | correct_text | Present | 38 | 92.11 [84.21, 97.37] |
| mg4_cfbind_obs_noproc_g015_v3 | correct_text | Unassigned | 0 | — |
| mg4_outcome_acl_v2 | all_text | All | 395 | 47.59 [43.04, 52.15] |
| mg4_outcome_acl_v2 | all_text | Absent | 328 | 55.79 [50.91, 60.98] |
| mg4_outcome_acl_v2 | all_text | Present | 67 | 7.46 [1.49, 14.93] |
| mg4_outcome_acl_v2 | all_text | Unassigned | 0 | — |
| mg4_outcome_acl_v2 | correct_text | All | 275 | 53.45 [48.36, 58.55] |
| mg4_outcome_acl_v2 | correct_text | Absent | 230 | 62.61 [56.96, 68.26] |
| mg4_outcome_acl_v2 | correct_text | Present | 45 | 6.67 [0.00, 15.56] |
| mg4_outcome_acl_v2 | correct_text | Unassigned | 0 | — |
| mg4_sonly_ont_v2 | all_text | All | 395 | 35.70 [31.14, 40.25] |
| mg4_sonly_ont_v2 | all_text | Absent | 388 | 36.08 [31.70, 40.72] |
| mg4_sonly_ont_v2 | all_text | Present | 7 | 14.29 [0.00, 42.86] |
| mg4_sonly_ont_v2 | all_text | Unassigned | 0 | — |
| mg4_sonly_ont_v2 | correct_text | All | 279 | 39.78 [34.41, 44.80] |
| mg4_sonly_ont_v2 | correct_text | Absent | 274 | 40.51 [35.40, 45.62] |
| mg4_sonly_ont_v2 | correct_text | Present | 5 | 0.00 [0.00, 0.00] |
| mg4_sonly_ont_v2 | correct_text | Unassigned | 0 | — |

## Audit GPU utilization across the recorded windows · 2026-12-23T09:33:53Z

From 2026-12-23T08:52:49.911Z through 2026-12-23T09:33:52.955Z the seven devices averaged 28.61–41.79% utilization per card. The supervisor, sampler and preemptible guard have PIDs 2457, 1903 and 3131. Guard mode at the last poll was idle. No optimizer step is inferred from telemetry. [Details](TASK-023_details.md).

## Close the MedGemma factorial arm and retire the two replications · 2026-12-23T09:34:07Z

The seed-2027 factorial arm completed 600 updates, 153,600 training responses, 78,302 clinical first answers, 24 clinical rows and three paired clinical comparisons. The two visual policy contrasts cover seven cells, 2,765 slots and 56 shards. FEEDBACK/029 superseded the two other seeds before launch. There is no estimate of MedGemma training-seed variability.

The detached supervisor now prioritizes TASK-025. TASK-024 remains paused. The original Phase I checkpoints, the v2 paper files, the writing guidelines and the closed API ledger are unchanged.
