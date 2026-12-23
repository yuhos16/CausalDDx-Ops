# TASK-022 · Qwen factorial comparison and three seeds

## Unified Canonical Scorecard · Qwen3.5-9B

### Table 1 · Factorial ablation at seed 2027

| Policy (λ_proc, λ_cf) | Derm7pt BAcc | Derm7pt Mal. Sens. | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome (0, 0) | 57.20 | 60.40 | 64.85 | 71.35 | 59.04 | 58.33 | 77.67 | 70.20 | 43.33 |
| S-Only Ont (0.25, 0) | 61.58 | 67.33 | 64.13 | 74.85 | 61.01 | 66.67 | 78.87 | 74.53 | 43.19 |
| CF-Bind Only (0, 0.045) | 55.91 | 58.42 | 64.83 | 71.93 | 57.68 | 56.25 | 76.97 | 68.53 | 44.03 |
| CausalDDx (0.25, 0.045) | 63.00 | 63.37 | 64.90 | 69.59 | 58.84 | 54.17 | 77.90 | 70.53 | 44.31 |

| Policy (λ_proc, λ_cf) | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome (0, 0) | 61.98 | 89.21 | 62.85 | 94.42 | 65.59 | 93.58 | 28.28 | 97.44 | 86.02 | 99.64 |
| S-Only Ont (0.25, 0) | 58.00 | 93.90 | 64.52 | 95.30 | 67.13 | 94.50 | 28.57 | 98.17 | 86.02 | 99.64 |
| CF-Bind Only (0, 0.045) | 61.26 | 89.98 | 61.92 | 93.94 | 64.74 | 93.16 | 30.18 | 96.76 | 87.50 | 99.46 |
| CausalDDx (0.25, 0.045) | 59.85 | 92.35 | 62.08 | 94.11 | 64.98 | 93.35 | 28.97 | 96.83 | 88.42 | 99.64 |

| Policy (λ_proc, λ_cf) | FActScore All | Absent | Present | CoT Flip Rate All | Absent | Present | Visual ΔP All | Absent Injection | Present Erasure | Blind Win Rate | Clinical Score (1–5) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome (0, 0) | 78.82 | 82.50 | 68.94 | 17.97 | 22.02 | 12.99 | — | — | — | — | — |
| S-Only Ont (0.25, 0) | 80.47 | 81.45 | 76.42 | 49.87 | 63.64 | 13.76 | -1.28 | -1.56 | -0.73 | — | — |
| CF-Bind Only (0, 0.045) | 78.65 | 79.19 | 76.84 | 20.51 | 21.76 | 18.59 | 1.62 | 3.63 | -0.97 | — | — |
| CausalDDx (0.25, 0.045) | 80.00 | 82.52 | 70.93 | 35.95 | 35.67 | 36.84 | 14.28 | 16.06 | 17.06 | 25.37 | 3.23 |

The four policies share the 600-step prompt stream. The process component includes clinical risk shaping and the support gate. Both zero-process policies use the Outcome accuracy and format reward. CF-Bind Only retains the reader for pair selection. The comparison cannot isolate the local bonus within the full process component.

### Table 2 · CausalDDx stability across three seeds

| Seed | Derm7pt BAcc | Derm7pt Mal. Sens. | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2027 | 63.00 | 63.37 | 64.90 | 69.59 | 58.84 | 54.17 | 77.90 | 70.53 | 44.31 |
| 2028 | 56.10 | 55.45 | 63.45 | 66.08 | 56.35 | 47.92 | 77.43 | 66.07 | 44.03 |
| 2029 | 58.27 | 49.50 | 63.63 | 67.25 | 56.45 | 50.00 | 78.03 | 68.33 | 43.47 |
| Mean ± SD | 59.12 ± 3.52 | 56.11 ± 6.95 | 63.99 ± 0.79 | 67.64 ± 1.79 | 57.21 ± 1.41 | 50.69 ± 3.18 | 77.79 ± 0.32 | 68.31 ± 2.23 | 43.94 ± 0.42 |

| Seed | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2027 | 59.85 | 92.35 | 62.08 | 94.11 | 64.98 | 93.35 | 28.97 | 96.83 | 88.42 | 99.64 |
| 2028 | 53.43 | 94.53 | 63.12 | 94.64 | 65.90 | 93.90 | 29.85 | 97.31 | 88.42 | 99.64 |
| 2029 | 54.10 | 94.68 | 62.70 | 94.20 | 65.40 | 93.39 | 30.62 | 97.12 | 87.50 | 99.46 |
| Mean ± SD | 55.80 ± 3.53 | 93.85 ± 1.30 | 62.63 ± 0.52 | 94.32 ± 0.28 | 65.43 ± 0.46 | 93.55 ± 0.30 | 29.81 ± 0.83 | 97.09 ± 0.24 | 88.11 ± 0.53 | 99.58 ± 0.10 |

| Seed | FActScore All | Absent | Present | CoT Flip Rate All | Absent | Present | Visual ΔP All | Absent Injection | Present Erasure | Blind Win Rate | Clinical Score (1–5) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2027 | 80.00 | 82.52 | 70.93 | 35.95 | 35.67 | 36.84 | 14.28 | 16.06 | 17.06 | 25.37 | 3.23 |
| 2028 | 79.07 | 79.88 | 75.00 | 18.23 | 20.35 | 5.36 | 7.17 | 3.55 | 25.58 | — | — |
| 2029 | 78.82 | 78.68 | 79.75 | 5.57 | 0.29 | 39.62 | -1.45 | -5.21 | 15.57 | — | — |
| Mean ± SD | 79.30 ± 0.62 | 80.36 ± 1.97 | 75.23 ± 4.41 | 19.92 ± 15.26 | 18.77 ± 17.74 | 27.27 ± 19.03 | 6.67 ± 7.88 | 4.80 ± 10.69 | 19.40 ± 5.40 | — | — |

Each seed uses its own training order and rollout draws. Means are unweighted and SD uses two degrees of freedom. A dash denotes an unavailable or inapplicable measurement. A summary needs all three estimates. The controller reviewed these clinical panels before selecting the 2027 configuration. Replication measures training variability on the same panels.

Clinical metrics use structured first answers with invalid responses counted as errors. DDI V–VI is nested in DDI. Mal. Sens. measures melanoma recall on Derm7pt and malignant recall elsewhere. Clinical metrics, FActScore, CoT Flip Rate and Blind Win Rate are percentages. FActScore uses mapped claims. Text flips use all eligible inputs. Visual ΔP is the fixed-input decoder contrast against Outcome in percentage points on jointly eligible, jointly correct cases. This population can differ by seed. Both source signs must agree for a visual polarity slice. Mixed signs remain in All. The external columns refer to the locked policy against Outcome, with Clinical Score on the 1–5 scale. The external audit does not cover additional seeds.

[Paired intervals, polarity counts and receipt checks](TASK-022_details.md)

## Engineering log and audit appendix

## Registered Qwen comparison · 2026-12-22T20:14:48Z

The first run uses the same 2027 prompt stream as the locked method. Direct CF binding remains active while accuracy and format are the only GRPO rewards. The other two policies use the full approved recipe at training seeds 2028 and 2029. The three schedules and per-run settings are pinned before training. No held-out result enters a training decision.

Code revision 548909830416d5af00c156b134fefd32ed2555de. Calibration and sample selection remain frozen. Additional clinical and mechanistic measurements will appear only after their paired checks.

## Verify the outcome-only path and three training streams · 2026-12-22T20:15:46Z

Three 600-update Qwen runs use direct binding at 0.045, a margin of 0.30, the detached intact anchor, Smooth L1 beta 0.25 and a unit loss cap. Gamma and the scalar flip coefficient are zero. Calibration, SFT and FiLM are unchanged. Design digest 64fdd4528bd1346ff134db819002115196adce98569b81bb998710ce376c49d8. [Details](TASK-022_details.md).

## Start q9_cfbind_noproc_g045_v2 · 2026-12-22T20:16:06Z

The 70-hour guard registered q9_cfbind_noproc_g045_v2 at 2026-12-22T20:16:04.269693+00:00 with registered training source 548909830416d5af00c156b134fefd32ed2555de. The launch revision is 548909830416d5af00c156b134fefd32ed2555de. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.0, flip coefficient 0.0 and binding coefficient 0.045. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f. [Details](TASK-022_details.md).

## Runtime checkpoint · 2026-12-22T20:19:10Z

Active job q9_cfbind_noproc_g045_v2, last verified step 0. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.4 | 56.18 | 152.2 |
| 1 | 3599.4 | 57.16 | 159.2 |
| 2 | 3599.4 | 57.16 | 158.4 |
| 3 | 3599.4 | 56.34 | 159.4 |
| 4 | 3599.4 | 70.2 | 136.1 |
| 5 | 3599.4 | 71.33 | 161.6 |
| 6 | 3599.4 | 70.26 | 153.2 |
| 7 | 3599.4 | 70.99 | 162.6 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 HELD, Part 2 HELD. A2 admissions 0, settled CNY 0.00000000, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 1. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_noproc_g045_v2 step=3 elapsed=0.054h · 2026-12-22T20:20:05Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 80.47%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,402 tokens. Mean update time was 18.59 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING. [Details](TASK-022_details.md).

## q9_cfbind_noproc_g045_v2 step=114 elapsed=0.527h · 2026-12-22T20:48:22Z

Verified 114 optimizer updates and 29,184 sampled responses. Mean training accuracy was 79.17%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,726,082 tokens. Mean update time was 15.41 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-022_details.md).

## Runtime checkpoint · 2026-12-22T20:49:31Z

Active job q9_cfbind_noproc_g045_v2, last verified step 114. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3600.0 | 52.79 | 143.3 |
| 1 | 3600.0 | 53.38 | 143.3 |
| 2 | 3600.0 | 54.01 | 141.2 |
| 3 | 3600.0 | 52.81 | 142.2 |
| 4 | 3600.0 | 75.65 | 104.2 |
| 5 | 3600.0 | 76.85 | 110.2 |
| 6 | 3600.0 | 75.85 | 78.1 |
| 7 | 3600.0 | 76.78 | 109.2 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 HELD, Part 2 HELD. A2 admissions 0, settled CNY 0.00000000, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 120. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## Acknowledge both adapter locks, release A2 and queue TASK-023 · 2026-12-22T20:57:29Z

FEEDBACK/027 locked q9_cfbind_g045_v2 and mg4_cfbind_obs_g015_v3 and released all five paired evaluations. All seven adapter digests and their first-answer records matched. The full 53-test offline suite passed. TASK-022 continues undisturbed. TASK-023 will replicate the three streams on MedGemma with the observation prefix enabled. Cross-specialty inference remains paused. [Details](TASK-022_details.md).

## Commit the MedGemma A2 frame before opening its request queue · 2026-12-22T21:00:28Z

Both blind evaluation plans cover the same 1,989 cases in five panels. The 7,956 MedGemma request digests and 11,934 Qwen digests are disjoint. The MedGemma lane waits until Qwen has a signed aggregate. No request is repeated for a missing or invalid answer. [Details](TASK-022_details.md).

## Validate the MedGemma factorial design in isolation · 2026-12-22T21:06:17Z

TASK-023 is queued after the last signed TASK-022 comparison. The tested candidate c6b4af866ed0bece6427f2617c70b5f37e5c917b stays local during TASK-022. The active programs remain at 548909830416d5af00c156b134fefd32ed2555de. The isolated rehearsal rejected early activation and accepted all three commands in sequence after simulated completion. [Details](TASK-022_details.md).

## q9_cfbind_noproc_g045_v2 step=200 elapsed=0.896h · 2026-12-22T21:10:30Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 79.82%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,022,058 tokens. Mean update time was 15.42 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-022_details.md).

## Runtime checkpoint · 2026-12-22T21:19:54Z

Active job q9_cfbind_noproc_g045_v2, last verified step 200. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3600.0 | 49.67 | 11.0 |
| 1 | 3600.0 | 49.76 | 11.0 |
| 2 | 3600.0 | 50.08 | 11.0 |
| 3 | 3600.0 | 49.36 | 10.0 |
| 4 | 3600.0 | 95.36 | 2.0 |
| 5 | 3600.0 | 96.28 | 2.0 |
| 6 | 3600.0 | 96.12 | 2.0 |
| 7 | 3600.0 | 96.43 | 2.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 390864, 'alive': True, 'module': 'A2', 'status': ['IN_PROGRESS', 'HELD']}. Ledger through 2026-12-23T05:19:54.058458+08:00 has 26,084 settlements across modules, CNY 111.56770014 settled and CNY 44.72832000 reserved. No peak admissions. A2 Part 1 IN_PROGRESS, Part 2 HELD. A2 admissions 3,568, settled CNY 14.89040320, reserved CNY 12.77952000. No clinical rows are inferred from partial results. Live training log through step 238. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_noproc_g045_v2 step=310 elapsed=1.369h · 2026-12-22T21:38:56Z

Verified 310 optimizer updates and 79,360 sampled responses. Mean training accuracy was 80.23%, with 3 invalid traces and 0 at the token limit. The ranks generated 4,687,400 tokens. Mean update time was 15.44 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-022_details.md).

## Runtime checkpoint · 2026-12-22T21:50:15Z

Active job q9_cfbind_noproc_g045_v2, last verified step 310. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.7 | 48.42 | 11.0 |
| 1 | 3599.7 | 49.62 | 11.0 |
| 2 | 3599.7 | 49.46 | 11.0 |
| 3 | 3599.7 | 48.68 | 11.0 |
| 4 | 3599.7 | 95.74 | 2.0 |
| 5 | 3599.7 | 96.07 | 3.0 |
| 6 | 3599.7 | 96.03 | 2.0 |
| 7 | 3599.7 | 96.53 | 2.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 390864, 'alive': True, 'module': 'A2', 'status': ['IN_PROGRESS', 'HELD']}. Ledger through 2026-12-23T05:50:15.599257+08:00 has 31,467 settlements across modules, CNY 133.27287150 settled and CNY 44.72832000 reserved. No peak admissions. A2 Part 1 IN_PROGRESS, Part 2 HELD. A2 admissions 8,951, settled CNY 36.59557456, reserved CNY 12.77952000. No clinical rows are inferred from partial results. Live training log through step 355. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_noproc_g045_v2 step=400 elapsed=1.759h · 2026-12-22T22:02:28Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 80.76%, with 5 invalid traces and 0 at the token limit. The ranks generated 6,057,688 tokens. Mean update time was 15.47 seconds. Highest policy allocation was 42.61 GiB. Status RUNNING. [Details](TASK-022_details.md).

## Begin the two MedGemma comparisons under FEEDBACK/027 · 2026-12-22T22:10:23Z

Qwen has a verified aggregate and the ledger contains no MedGemma requests. The next two comparisons cover 7,956 requests. The runner rechecks the time window, both locks and available credit before admission. Previously unsettled transmissions retain their reservations. [Details](TASK-022_details.md).

## Runtime checkpoint · 2026-12-22T22:20:37Z

Active job q9_cfbind_noproc_g045_v2, last verified step 400. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.7 | 48.2 | 11.0 |
| 1 | 3599.7 | 49.59 | 11.0 |
| 2 | 3599.7 | 49.77 | 11.0 |
| 3 | 3599.7 | 49.06 | 11.0 |
| 4 | 3599.7 | 95.7 | 2.0 |
| 5 | 3599.7 | 95.9 | 3.0 |
| 6 | 3599.7 | 96.01 | 2.0 |
| 7 | 3599.7 | 96.58 | 1.1 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 392291, 'alive': True, 'module': 'A2', 'status': ['COMPLETED', 'IN_PROGRESS']}. Ledger through 2026-12-23T06:20:37.666349+08:00 has 35,652 settlements across modules, CNY 151.32271628 settled and CNY 44.72832000 reserved. No peak admissions. A2 Part 1 COMPLETED, Part 2 IN_PROGRESS. A2 admissions 13,136, settled CNY 54.64541934, reserved CNY 12.77952000. No clinical rows are inferred from partial results. Live training log through step 472. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_noproc_g045_v2 step=511 elapsed=2.235h · 2026-12-22T22:30:59Z

Verified 511 optimizer updates and 130,816 sampled responses. Mean training accuracy was 81.20%, with 5 invalid traces and 0 at the token limit. The ranks generated 7,736,380 tokens. Mean update time was 15.46 seconds. Highest policy allocation was 42.61 GiB. Status RUNNING. [Details](TASK-022_details.md).

## Runtime checkpoint · 2026-12-22T22:51:00Z

Active job q9_cfbind_noproc_g045_v2, last verified step 511. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.2 | 47.71 | 10.2 |
| 1 | 3599.2 | 48.95 | 16.1 |
| 2 | 3599.2 | 49.17 | 15.1 |
| 3 | 3599.2 | 48.75 | 15.1 |
| 4 | 3599.2 | 95.06 | 7.0 |
| 5 | 3599.2 | 96.05 | 3.0 |
| 6 | 3599.2 | 96.32 | 2.0 |
| 7 | 3599.2 | 96.51 | 1.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 392291, 'alive': True, 'module': 'A2', 'status': ['COMPLETED', 'IN_PROGRESS']}. Ledger through 2026-12-23T06:51:00.356799+08:00 has 39,447 settlements across modules, CNY 173.61363320 settled and CNY 44.72832000 reserved. No peak admissions. A2 Part 1 COMPLETED, Part 2 IN_PROGRESS. A2 admissions 16,931, settled CNY 76.93633626, reserved CNY 12.77952000. No clinical rows are inferred from partial results. Live training log through step 590. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_noproc_g045_v2 step=600 elapsed=2.621h · 2026-12-22T22:54:12Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 81.52%, with 5 invalid traces and 0 at the token limit. The ranks generated 9,080,290 tokens. Mean update time was 15.48 seconds. Highest policy allocation was 42.61 GiB. Status COMPLETED. [Details](TASK-022_details.md).

## Start q9_cfbind_noproc_g045_v2 clinical evaluation · 2026-12-22T22:54:30Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-022_details.md).

## Start q9_cfbind_noproc_g045_v2 clinical evaluation · 2026-12-22T23:07:29Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-022_details.md).

## Verify first answers for q9_cfbind_noproc_g045_v2 · 2026-12-22T23:20:13Z

Qwen3.5-9B with CF-Bind-Only-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 977 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-022_details.md).

## Reconcile the two clinical launch records for the 2027 ablation · 2026-12-22T23:20:32Z

Rank 7 failed to open a local rendezvous port before loading the model. The original seven ranks finished 49 shards with 68,518 first responses. The second launch verified and skipped all seven completed ranks. Each of those 49 files still matches its original digest. Rank 7 supplied 9,784 first responses across the seven remaining shards. The final audit covers all 78,302 first responses once. [Details](TASK-022_details.md).

## Start q9_cfbind_g045_s2028 · 2026-12-22T23:20:41Z

The 70-hour guard registered q9_cfbind_g045_s2028 at 2026-12-22T23:20:39.112310+00:00 with registered training source 548909830416d5af00c156b134fefd32ed2555de. The launch revision is 548909830416d5af00c156b134fefd32ed2555de. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2028. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.045. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f. [Details](TASK-022_details.md).

## Pair clinical outcomes for q9_cfbind_noproc_g045_v2 · 2026-12-22T23:21:05Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 c0f0911b2dc9306cba6c124ac67052d9f065ae4230e057857a3188dc28f4059f. [Details](TASK-022_details.md).

## Runtime checkpoint · 2026-12-22T23:21:23Z

Active job q9_cfbind_g045_s2028, last verified step 0. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3600.0 | 42.14 | 877.9 |
| 1 | 3600.0 | 43.29 | 860.8 |
| 2 | 3600.0 | 42.83 | 868.9 |
| 3 | 3600.0 | 43.19 | 864.9 |
| 4 | 3600.0 | 68.2 | 865.9 |
| 5 | 3600.0 | 69.03 | 863.8 |
| 6 | 3600.0 | 69.1 | 867.9 |
| 7 | 3600.0 | 69.21 | 884.6 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 392291, 'alive': False, 'module': 'A2', 'status': ['COMPLETED', 'COMPLETED']}. Ledger through 2026-12-23T07:14:55.122451+08:00 has 42,418 settlements across modules, CNY 188.48080260 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 COMPLETED, Part 2 COMPLETED. A2 admissions 19,890, settled CNY 91.80350566, reserved CNY 0.00000000. No clinical rows are inferred from partial results. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## Validate the registered comparisons against fixed seed-2027 controls · 2026-12-22T23:24:29Z

The protocol pairs identical evaluation cases. Both additional training seeds have two scheduled references, Outcome and S-Only Ont trained at seed 2027. The inherited equality check on training seeds would have rejected those four contrasts. Revision 567521e7d2637407487e898f5e1c891074ee1e11 allows exactly those cross-seed pairings while preserving the existing comparison list, panel identities, endpoint checks, first-answer scoring and 10,000 paired bootstrap draws. No seed-2028 or seed-2029 clinical output existed when this check changed. These estimates include differences in training draws. They cannot separate the effect of the method from training-seed variation. [Details](TASK-022_details.md).

## q9_cfbind_g045_s2028 step=3 elapsed=0.076h · 2026-12-22T23:25:52Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.69%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,833 tokens. Mean update time was 19.34 seconds. Highest policy allocation was 42.22 GiB. Status RUNNING. [Details](TASK-022_details.md).

## Runtime checkpoint · 2026-12-22T23:51:45Z

Active job q9_cfbind_g045_s2028, last verified step 3. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.8 | 40.59 | 1045.1 |
| 1 | 3599.8 | 42.09 | 1027.0 |
| 2 | 3599.8 | 41.55 | 1035.1 |
| 3 | 3599.8 | 42.33 | 1031.0 |
| 4 | 3599.8 | 63.39 | 989.0 |
| 5 | 3599.8 | 63.81 | 987.0 |
| 6 | 3599.8 | 63.68 | 991.0 |
| 7 | 3599.8 | 64.04 | 884.6 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 392291, 'alive': False, 'module': 'A2', 'status': ['COMPLETED', 'COMPLETED']}. Ledger through 2026-12-23T07:14:55.122451+08:00 has 42,418 settlements across modules, CNY 188.48080260 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 COMPLETED, Part 2 COMPLETED. A2 admissions 19,890, settled CNY 91.80350566, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 105. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_g045_s2028 step=115 elapsed=0.553h · 2026-12-22T23:54:32Z

Verified 115 optimizer updates and 29,440 sampled responses. Mean training accuracy was 78.84%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,760,049 tokens. Mean update time was 15.42 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING. [Details](TASK-022_details.md).

## q9_cfbind_g045_s2028 step=200 elapsed=0.913h · 2026-12-23T00:16:06Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 79.41%, with 3 invalid traces and 0 at the token limit. The ranks generated 3,065,348 tokens. Mean update time was 15.33 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING. [Details](TASK-022_details.md).

## Runtime checkpoint · 2026-12-23T00:22:07Z

Active job q9_cfbind_g045_s2028, last verified step 200. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.7 | 46.72 | 122.9 |
| 1 | 3599.7 | 48.74 | 121.9 |
| 2 | 3599.7 | 48.09 | 121.9 |
| 3 | 3599.7 | 48.25 | 121.9 |
| 4 | 3599.7 | 91.54 | 78.9 |
| 5 | 3599.7 | 92.05 | 78.9 |
| 6 | 3599.7 | 92.1 | 78.9 |
| 7 | 3599.7 | 92.42 | 77.9 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 392291, 'alive': False, 'module': 'A2', 'status': ['COMPLETED', 'COMPLETED']}. Ledger through 2026-12-23T07:14:55.122451+08:00 has 42,418 settlements across modules, CNY 188.48080260 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 COMPLETED, Part 2 COMPLETED. A2 admissions 19,890, settled CNY 91.80350566, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 225. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_g045_s2028 step=313 elapsed=1.387h · 2026-12-23T00:44:35Z

Verified 313 optimizer updates and 80,128 sampled responses. Mean training accuracy was 80.31%, with 4 invalid traces and 0 at the token limit. The ranks generated 4,784,357 tokens. Mean update time was 15.24 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING. [Details](TASK-022_details.md).

## Runtime checkpoint · 2026-12-23T00:52:29Z

Active job q9_cfbind_g045_s2028, last verified step 313. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.1 | 47.25 | 11.0 |
| 1 | 3599.1 | 49.05 | 11.0 |
| 2 | 3599.1 | 48.74 | 11.0 |
| 3 | 3599.1 | 48.1 | 10.0 |
| 4 | 3599.1 | 95.7 | 3.0 |
| 5 | 3599.1 | 96.01 | 2.0 |
| 6 | 3599.1 | 96.0 | 2.0 |
| 7 | 3599.1 | 96.16 | 3.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 392291, 'alive': False, 'module': 'A2', 'status': ['COMPLETED', 'COMPLETED']}. Ledger through 2026-12-23T07:14:55.122451+08:00 has 42,418 settlements across modules, CNY 188.48080260 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 COMPLETED, Part 2 COMPLETED. A2 admissions 19,890, settled CNY 91.80350566, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 346. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_g045_s2028 step=400 elapsed=1.750h · 2026-12-23T01:06:24Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 80.71%, with 4 invalid traces and 0 at the token limit. The ranks generated 6,103,373 tokens. Mean update time was 15.20 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING. [Details](TASK-022_details.md).

## Runtime checkpoint · 2026-12-23T01:22:51Z

Active job q9_cfbind_g045_s2028, last verified step 400. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.7 | 46.87 | 11.0 |
| 1 | 3599.7 | 48.26 | 11.0 |
| 2 | 3599.7 | 47.9 | 11.0 |
| 3 | 3599.7 | 47.84 | 11.0 |
| 4 | 3599.7 | 95.65 | 3.0 |
| 5 | 3599.7 | 95.98 | 2.0 |
| 6 | 3599.7 | 95.97 | 2.0 |
| 7 | 3599.7 | 96.08 | 3.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 392291, 'alive': False, 'module': 'A2', 'status': ['COMPLETED', 'COMPLETED']}. Ledger through 2026-12-23T07:14:55.122451+08:00 has 42,418 settlements across modules, CNY 188.48080260 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 COMPLETED, Part 2 COMPLETED. A2 admissions 19,890, settled CNY 91.80350566, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 467. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_g045_s2028 step=513 elapsed=2.223h · 2026-12-23T01:34:49Z

Verified 513 optimizer updates and 131,328 sampled responses. Mean training accuracy was 81.24%, with 5 invalid traces and 0 at the token limit. The ranks generated 7,819,673 tokens. Mean update time was 15.17 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING. [Details](TASK-022_details.md).

## Runtime checkpoint · 2026-12-23T01:53:13Z

Active job q9_cfbind_g045_s2028, last verified step 513. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.3 | 46.49 | 11.0 |
| 1 | 3599.3 | 48.18 | 11.0 |
| 2 | 3599.3 | 47.76 | 10.0 |
| 3 | 3599.3 | 47.6 | 11.0 |
| 4 | 3599.3 | 95.23 | 2.0 |
| 5 | 3599.3 | 96.06 | 2.0 |
| 6 | 3599.3 | 96.18 | 2.0 |
| 7 | 3599.3 | 96.16 | 2.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 392291, 'alive': False, 'module': 'A2', 'status': ['COMPLETED', 'COMPLETED']}. Ledger through 2026-12-23T07:14:55.122451+08:00 has 42,418 settlements across modules, CNY 188.48080260 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 COMPLETED, Part 2 COMPLETED. A2 admissions 19,890, settled CNY 91.80350566, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 589. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_g045_s2028 step=600 elapsed=2.586h · 2026-12-23T01:56:34Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 81.57%, with 5 invalid traces and 0 at the token limit. The ranks generated 9,152,960 tokens. Mean update time was 15.14 seconds. Highest policy allocation was 42.60 GiB. Status COMPLETED. [Details](TASK-022_details.md).

## Start q9_cfbind_g045_s2028 clinical evaluation · 2026-12-23T01:56:52Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-022_details.md).

## Verify first answers for q9_cfbind_g045_s2028 · 2026-12-23T02:10:15Z

Qwen3.5-9B with CausalDDx-Bounded-045-s2028 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,045 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-022_details.md).

## Start q9_cfbind_g045_s2029 · 2026-12-23T02:10:38Z

The 70-hour guard registered q9_cfbind_g045_s2029 at 2026-12-23T02:10:36.406349+00:00 with registered training source 548909830416d5af00c156b134fefd32ed2555de. The launch revision is 567521e7d2637407487e898f5e1c891074ee1e11. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2029. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.045. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f. [Details](TASK-022_details.md).

## Pair clinical outcomes for q9_cfbind_g045_s2028 · 2026-12-23T02:10:55Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 f7ab117d5b82deeb71ea33077c2daecdecbef41939ed2ada471dadf09ec8e88e. [Details](TASK-022_details.md).

## q9_cfbind_g045_s2029 step=3 elapsed=0.054h · 2026-12-23T02:14:35Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 77.86%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,039 tokens. Mean update time was 19.53 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING. [Details](TASK-022_details.md).

## Runtime checkpoint · 2026-12-23T02:23:36Z

Active job q9_cfbind_g045_s2029, last verified step 3. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.9 | 51.45 | 191.6 |
| 1 | 3599.9 | 53.07 | 143.1 |
| 2 | 3599.9 | 52.77 | 173.3 |
| 3 | 3599.9 | 52.67 | 149.2 |
| 4 | 3599.9 | 85.97 | 146.1 |
| 5 | 3599.9 | 86.75 | 144.1 |
| 6 | 3599.9 | 86.6 | 144.1 |
| 7 | 3599.9 | 86.81 | 146.1 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 392291, 'alive': False, 'module': 'A2', 'status': ['COMPLETED', 'COMPLETED']}. Ledger through 2026-12-23T07:14:55.122451+08:00 has 42,418 settlements across modules, CNY 188.48080260 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 COMPLETED, Part 2 COMPLETED. A2 admissions 19,890, settled CNY 91.80350566, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 39. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_g045_s2029 step=114 elapsed=0.529h · 2026-12-23T02:43:03Z

Verified 114 optimizer updates and 29,184 sampled responses. Mean training accuracy was 78.96%, with 4 invalid traces and 0 at the token limit. The ranks generated 1,740,057 tokens. Mean update time was 15.50 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING. [Details](TASK-022_details.md).

## Runtime checkpoint · 2026-12-23T02:53:58Z

Active job q9_cfbind_g045_s2029, last verified step 114. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.4 | 52.77 | 191.6 |
| 1 | 3599.4 | 53.75 | 143.1 |
| 2 | 3599.4 | 53.34 | 173.3 |
| 3 | 3599.4 | 53.69 | 149.2 |
| 4 | 3599.4 | 86.09 | 146.1 |
| 5 | 3599.4 | 86.68 | 144.1 |
| 6 | 3599.4 | 86.59 | 144.1 |
| 7 | 3599.4 | 86.94 | 146.1 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 392291, 'alive': False, 'module': 'A2', 'status': ['COMPLETED', 'COMPLETED']}. Ledger through 2026-12-23T07:14:55.122451+08:00 has 42,418 settlements across modules, CNY 188.48080260 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 COMPLETED, Part 2 COMPLETED. A2 admissions 19,890, settled CNY 91.80350566, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 158. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_g045_s2029 step=200 elapsed=0.896h · 2026-12-23T03:05:05Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 79.78%, with 5 invalid traces and 0 at the token limit. The ranks generated 3,056,605 tokens. Mean update time was 15.44 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING. [Details](TASK-022_details.md).

## Runtime checkpoint · 2026-12-23T03:24:20Z

Active job q9_cfbind_g045_s2029, last verified step 200. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.9 | 48.27 | 11.0 |
| 1 | 3599.9 | 49.08 | 10.0 |
| 2 | 3599.9 | 48.6 | 11.0 |
| 3 | 3599.9 | 48.83 | 10.1 |
| 4 | 3599.9 | 95.09 | 2.0 |
| 5 | 3599.9 | 96.12 | 2.2 |
| 6 | 3599.9 | 96.24 | 2.0 |
| 7 | 3599.9 | 96.34 | 2.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 392291, 'alive': False, 'module': 'A2', 'status': ['COMPLETED', 'COMPLETED']}. Ledger through 2026-12-23T07:14:55.122451+08:00 has 42,418 settlements across modules, CNY 188.48080260 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 COMPLETED, Part 2 COMPLETED. A2 admissions 19,890, settled CNY 91.80350566, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 277. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_g045_s2029 step=313 elapsed=1.372h · 2026-12-23T03:33:38Z

Verified 313 optimizer updates and 80,128 sampled responses. Mean training accuracy was 80.41%, with 7 invalid traces and 0 at the token limit. The ranks generated 4,777,711 tokens. Mean update time was 15.32 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING. [Details](TASK-022_details.md).

## Runtime checkpoint · 2026-12-23T03:54:42Z

Active job q9_cfbind_g045_s2029, last verified step 313. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.9 | 47.96 | 10.1 |
| 1 | 3599.9 | 48.58 | 10.0 |
| 2 | 3599.9 | 48.42 | 10.0 |
| 3 | 3599.9 | 47.78 | 11.0 |
| 4 | 3599.9 | 94.94 | 2.0 |
| 5 | 3599.9 | 96.18 | 2.0 |
| 6 | 3599.9 | 96.26 | 2.0 |
| 7 | 3599.9 | 96.05 | 2.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 392291, 'alive': False, 'module': 'A2', 'status': ['COMPLETED', 'COMPLETED']}. Ledger through 2026-12-23T07:14:55.122451+08:00 has 42,418 settlements across modules, CNY 188.48080260 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 COMPLETED, Part 2 COMPLETED. A2 admissions 19,890, settled CNY 91.80350566, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 400. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_g045_s2029 step=400 elapsed=1.730h · 2026-12-23T03:55:15Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 80.33%, with 7 invalid traces and 0 at the token limit. The ranks generated 6,101,373 tokens. Mean update time was 15.22 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING. [Details](TASK-022_details.md).

## q9_cfbind_g045_s2029 step=514 elapsed=2.205h · 2026-12-23T04:23:38Z

Verified 514 optimizer updates and 131,584 sampled responses. Mean training accuracy was 80.38%, with 7 invalid traces and 0 at the token limit. The ranks generated 7,837,892 tokens. Mean update time was 15.16 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING. [Details](TASK-022_details.md).

## Runtime checkpoint · 2026-12-23T04:25:06Z

Active job q9_cfbind_g045_s2029, last verified step 514. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.7 | 48.04 | 10.1 |
| 1 | 3599.7 | 48.77 | 11.0 |
| 2 | 3599.7 | 48.63 | 10.1 |
| 3 | 3599.7 | 47.7 | 11.0 |
| 4 | 3599.7 | 94.85 | 2.0 |
| 5 | 3599.7 | 96.16 | 2.0 |
| 6 | 3599.7 | 96.27 | 3.0 |
| 7 | 3599.7 | 96.09 | 2.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 392291, 'alive': False, 'module': 'A2', 'status': ['COMPLETED', 'COMPLETED']}. Ledger through 2026-12-23T07:14:55.122451+08:00 has 42,418 settlements across modules, CNY 188.48080260 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 COMPLETED, Part 2 COMPLETED. A2 admissions 19,890, settled CNY 91.80350566, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 522. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_g045_s2029 step=600 elapsed=2.561h · 2026-12-23T04:45:05Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 80.71%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,149,312 tokens. Mean update time was 15.12 seconds. Highest policy allocation was 42.60 GiB. Status COMPLETED. [Details](TASK-022_details.md).

## Start q9_cfbind_g045_s2029 clinical evaluation · 2026-12-23T04:45:25Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-022_details.md).

## Runtime checkpoint · 2026-12-23T04:55:30Z

Active job d7_clinical_q9_cfbind_g045_s2029, last verified step 600. Supervisor {'pid': 369201, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.8 | 51.81 | 153.3 |
| 1 | 3599.8 | 53.17 | 154.3 |
| 2 | 3599.8 | 52.88 | 152.2 |
| 3 | 3599.8 | 52.34 | 149.2 |
| 4 | 3599.8 | 91.05 | 148.1 |
| 5 | 3599.8 | 92.01 | 149.2 |
| 6 | 3599.8 | 92.25 | 156.3 |
| 7 | 3599.8 | 92.29 | 149.2 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 392291, 'alive': False, 'module': 'A2', 'status': ['COMPLETED', 'COMPLETED']}. Ledger through 2026-12-23T07:14:55.122451+08:00 has 42,418 settlements across modules, CNY 188.48080260 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 COMPLETED, Part 2 COMPLETED. A2 admissions 19,890, settled CNY 91.80350566, reserved CNY 0.00000000. No clinical rows are inferred from partial results. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## Verify first answers for q9_cfbind_g045_s2029 · 2026-12-23T04:58:38Z

Qwen3.5-9B with CausalDDx-Bounded-045-s2029 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 779 invalid responses and the structured prompt yielded 4. The structured first-answer invalid rate reached 1% on Derm7pt. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-022_details.md).

## Pair clinical outcomes for q9_cfbind_g045_s2029 · 2026-12-23T04:59:17Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 8f95a1e0f5f803c7491da89deec27ff1e892cdea86adfab5a9cb260a4f68b0c9. [Details](TASK-022_details.md).

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-23T04:59:40Z

Compare each Qwen run with Outcome and S-Only Ont. Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. Existing support-only and outcome-only measurements retain their original file hashes. This retrospective protocol uses only the frozen Qwen clinical cohort. There is no model selection. [Details](TASK-022_details.md).

## Bind five policies to the first structured diagnosis responses · 2026-12-23T05:00:14Z

The three new, one ontology-floor and one outcome-only policies share identical questions within each family. The frozen extraction covers 1,975 case traces. Each reference mapping agrees with the historical assignment. [Details](TASK-022_details.md).

## Seal the pure text inversion measurements · 2026-12-23T05:03:06Z

The three new policies returned 1,185 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers. [Details](TASK-022_details.md).

## Seal the own visual intervention measurements · 2026-12-23T05:05:38Z

The three new policies returned 1,185 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers. [Details](TASK-022_details.md).

## Seal the full visual crossover before scoring · 2026-12-23T05:14:53Z

The eight ranks returned all 136 shards. Of 6,715 assigned slots, 6,715 admit interventions. The same edited tensor hashes were verified before and after each decoder change. The unit of inference is the lesion. Multiple decoder responses to the same case do not count as independent samples. [Details](TASK-022_details.md).

## Check calibration drift, checklist coverage and fixed-input effects · 2026-12-23T05:16:10Z

Paid SkinCon false-present reward rates were CF-Bind-Only-s2027 0/851 (0.00%), CausalDDx-Bounded-045-s2028 151/715 (21.12%), CausalDDx-Bounded-045-s2029 181/736 (24.59%). Among the six comparisons on the joint-correct cases, 3/6 fixed-input decoder intervals were wholly positive for the gold-probability contrast. Each interval describes a fixed pair of policies. Transfer remains on hold. [Details](TASK-022_details.md).

### Polarity of the prespecified cited finding

Visual ΔP uses cited minus placebo gold-probability drop in percentage points. The fixed-input contrast averages the two within-source decoder differences. Both sources must select the same sign for the absent or present stratum. Mixed signs remain separate and contribute to All. The common-correct population is primary. Intervals use 10,000 diagnosis-stratified draws at seed 2027. Missing strata have no estimate. These post hoc slices do not select policies.

| Candidate | Reference | Population | Sign | N | Visual ΔP | Input source | Own diagonal |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 | common_correct | All | 280 | 1.62 [-0.54, 3.78] | -1.91 [-3.70, -0.03] | -0.29 [-3.06, 2.43] |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 | common_correct | Absent injection | 149 | 3.63 [1.35, 5.96] | -0.43 [-2.32, 1.84] | 3.19 [0.07, 6.33] |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 | common_correct | Present erasure | 100 | -0.97 [-5.72, 3.68] | -0.67 [-3.03, 1.95] | -1.64 [-6.39, 2.99] |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 | common_correct | Mixed | 31 | 0.32 [-5.03, 5.61] | -12.97 [-22.27, -4.00] | -12.65 [-23.99, -1.26] |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 | all_eligible | All | 395 | 0.43 [-1.49, 2.32] | -0.81 [-2.36, 0.82] | -0.38 [-2.73, 2.06] |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 | all_eligible | Absent injection | 207 | 0.79 [-1.61, 3.16] | -0.24 [-1.95, 1.58] | 0.55 [-2.41, 3.53] |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 | all_eligible | Present erasure | 145 | -0.06 [-3.57, 3.23] | 0.72 [-1.34, 2.98] | 0.66 [-2.93, 4.16] |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 | all_eligible | Mixed | 43 | 0.31 [-4.96, 5.50] | -8.72 [-16.26, -1.58] | -8.41 [-17.72, 0.67] |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 | concordant | All | 130 | 0.01 [-2.21, 2.21] | -1.39 [-3.34, 0.77] | -1.37 [-4.25, 1.34] |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 | concordant | Absent injection | 105 | 1.91 [-0.47, 4.21] | -1.93 [-3.63, -0.38] | -0.02 [-3.07, 2.62] |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 | concordant | Present erasure | 23 | -8.54 [-15.73, -3.14] | 2.53 [-2.37, 7.41] | -6.02 [-14.96, 2.01] |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 | concordant | Mixed | 2 | -0.88 [-1.20, -0.55] | -17.96 [-28.09, -7.83] | -18.84 [-29.30, -8.38] |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 | common_correct | All | 273 | 4.73 [2.68, 6.87] | -1.39 [-3.35, 0.58] | 3.34 [0.64, 6.00] |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 | common_correct | Absent injection | 161 | 6.78 [4.35, 9.33] | -0.82 [-3.07, 1.18] | 5.96 [3.05, 9.06] |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 | common_correct | Present erasure | 66 | 0.65 [-4.23, 5.46] | -0.56 [-3.76, 3.45] | 0.09 [-5.61, 5.94] |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 | common_correct | Mixed | 46 | 3.39 [-1.71, 8.35] | -4.57 [-11.23, 2.19] | -1.17 [-9.28, 6.88] |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 | all_eligible | All | 395 | 2.44 [0.62, 4.25] | -1.23 [-2.83, 0.40] | 1.21 [-1.18, 3.62] |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 | all_eligible | Absent injection | 225 | 3.27 [0.89, 5.61] | -0.96 [-2.77, 0.82] | 2.31 [-0.47, 5.06] |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 | all_eligible | Present erasure | 95 | 1.96 [-2.02, 5.84] | 0.86 [-2.15, 4.30] | 2.82 [-1.95, 7.68] |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 | all_eligible | Mixed | 75 | 0.57 [-3.47, 4.59] | -4.71 [-9.54, 0.21] | -4.14 [-10.51, 2.10] |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 | concordant | All | 139 | 5.50 [2.95, 8.25] | -1.23 [-3.56, 1.36] | 4.27 [1.11, 7.70] |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 | concordant | Absent injection | 115 | 6.29 [3.57, 9.20] | -1.61 [-3.81, 0.42] | 4.68 [1.66, 7.86] |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 | concordant | Present erasure | 21 | -0.00 [-7.50, 8.05] | 4.02 [2.01, 6.00] | 4.02 [-3.92, 12.90] |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 | concordant | Mixed | 3 | 13.39 [12.33, 14.45] | -23.15 [-29.72, -16.58] | -9.76 [-15.27, -4.25] |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 | common_correct | All | 280 | 7.17 [5.13, 9.25] | 4.82 [2.62, 7.02] | 11.99 [9.33, 14.64] |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 | common_correct | Absent injection | 156 | 3.55 [0.82, 6.52] | 1.29 [-1.64, 4.14] | 4.84 [1.52, 8.24] |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 | common_correct | Present erasure | 43 | 25.58 [21.42, 29.76] | 18.18 [13.81, 22.34] | 43.75 [38.40, 48.65] |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 | common_correct | Mixed | 81 | 4.35 [1.07, 7.55] | 4.55 [-0.02, 9.05] | 8.90 [3.98, 13.83] |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 | all_eligible | All | 395 | 5.76 [3.81, 7.73] | 3.27 [1.37, 5.15] | 9.03 [6.33, 11.69] |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 | all_eligible | Absent injection | 217 | 3.53 [0.89, 6.20] | -0.33 [-2.59, 1.92] | 3.20 [-0.04, 6.46] |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 | all_eligible | Present erasure | 55 | 19.30 [15.15, 23.36] | 13.71 [9.70, 17.55] | 33.02 [27.42, 38.18] |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 | all_eligible | Mixed | 123 | 3.65 [0.65, 6.71] | 4.95 [1.33, 8.63] | 8.60 [4.19, 13.14] |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 | concordant | All | 137 | 7.23 [4.40, 10.18] | 3.02 [-0.21, 6.17] | 10.25 [6.86, 13.67] |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 | concordant | Absent injection | 117 | 3.64 [0.54, 6.86] | -0.83 [-4.48, 2.66] | 2.81 [-1.03, 6.57] |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 | concordant | Present erasure | 17 | 32.02 [26.61, 38.02] | 27.71 [22.12, 33.05] | 59.73 [53.78, 65.61] |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 | concordant | Mixed | 3 | 6.80 [4.25, 9.34] | 13.55 [13.54, 13.56] | 20.34 [17.81, 22.88] |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 | common_correct | All | 273 | 11.16 [9.00, 13.31] | 4.34 [2.62, 6.09] | 15.50 [12.82, 18.20] |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 | common_correct | Absent injection | 200 | 5.74 [3.32, 8.18] | 2.48 [1.17, 3.84] | 8.22 [5.54, 11.00] |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 | common_correct | Present erasure | 40 | 42.21 [37.30, 47.29] | 7.41 [2.34, 12.50] | 49.63 [43.91, 55.06] |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 | common_correct | Mixed | 33 | 6.38 [1.05, 11.62] | 11.84 [4.75, 19.23] | 18.22 [9.15, 27.37] |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 | all_eligible | All | 395 | 8.09 [5.96, 10.19] | 2.54 [1.17, 3.97] | 10.63 [7.97, 13.32] |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 | all_eligible | Absent injection | 283 | 4.67 [2.22, 7.08] | 0.87 [-0.27, 2.02] | 5.54 [2.79, 8.31] |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 | all_eligible | Present erasure | 53 | 29.42 [24.57, 34.34] | 5.45 [1.32, 9.49] | 34.87 [29.23, 40.25] |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 | all_eligible | Mixed | 59 | 5.36 [1.54, 9.02] | 7.89 [2.47, 13.59] | 13.25 [6.41, 20.32] |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 | concordant | All | 161 | 9.95 [7.49, 12.35] | 2.77 [1.15, 4.48] | 12.72 [9.96, 15.67] |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 | concordant | Absent injection | 142 | 4.72 [2.20, 7.24] | 1.74 [0.19, 3.36] | 6.46 [3.57, 9.59] |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 | concordant | Present erasure | 18 | 51.56 [46.02, 57.47] | 11.10 [3.98, 19.50] | 62.67 [56.87, 68.43] |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 | concordant | Mixed | 1 | 2.38 | 0.17 | 2.55 |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 | common_correct | All | 271 | -1.45 [-4.08, 1.13] | 5.85 [4.10, 7.65] | 4.40 [1.30, 7.43] |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 | common_correct | Absent injection | 153 | -5.21 [-8.18, -2.29] | 5.95 [4.50, 7.52] | 0.74 [-2.22, 3.69] |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 | common_correct | Present erasure | 43 | 15.57 [5.78, 26.19] | 9.24 [3.51, 15.85] | 24.81 [12.29, 37.95] |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 | common_correct | Mixed | 75 | -3.53 [-7.44, 0.30] | 3.69 [-0.56, 7.85] | 0.16 [-4.81, 5.24] |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 | all_eligible | All | 395 | -0.65 [-2.69, 1.41] | 3.58 [2.07, 5.10] | 2.93 [0.41, 5.39] |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 | all_eligible | Absent injection | 215 | -3.18 [-5.75, -0.71] | 2.90 [1.42, 4.36] | -0.29 [-2.94, 2.31] |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 | all_eligible | Present erasure | 50 | 13.06 [4.17, 22.08] | 7.87 [2.92, 13.78] | 20.93 [9.89, 32.43] |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 | all_eligible | Mixed | 130 | -1.73 [-4.48, 1.01] | 3.04 [0.04, 6.14] | 1.31 [-2.15, 4.81] |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 | concordant | All | 128 | -4.61 [-7.98, -1.16] | 6.39 [4.36, 8.77] | 1.78 [-1.97, 5.71] |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 | concordant | Absent injection | 111 | -7.87 [-11.20, -4.83] | 6.01 [4.28, 7.89] | -1.86 [-5.21, 1.21] |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 | concordant | Present erasure | 16 | 16.87 [2.25, 34.85] | 10.31 [0.67, 25.43] | 27.18 [8.01, 48.03] |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 | concordant | Mixed | 1 | 14.16 | -14.15 | 0.01 |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 | common_correct | All | 268 | -0.30 [-3.14, 2.59] | 7.30 [5.66, 9.04] | 7.00 [4.01, 10.07] |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 | common_correct | Absent injection | 197 | -5.01 [-7.63, -2.35] | 8.30 [6.56, 10.14] | 3.29 [0.83, 5.77] |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 | common_correct | Present erasure | 41 | 23.98 [11.63, 36.65] | 3.12 [0.29, 6.82] | 27.10 [13.94, 40.77] |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 | common_correct | Mixed | 30 | -2.56 [-6.75, 1.40] | 6.43 [-0.86, 13.75] | 3.86 [-5.76, 13.12] |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 | all_eligible | All | 395 | 0.09 [-2.02, 2.28] | 4.43 [3.17, 5.72] | 4.52 [2.21, 6.91] |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 | all_eligible | Absent injection | 281 | -3.66 [-5.81, -1.51] | 5.14 [3.77, 6.60] | 1.48 [-0.65, 3.67] |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 | all_eligible | Present erasure | 48 | 20.71 [10.26, 31.65] | 2.66 [0.26, 5.83] | 23.38 [11.96, 35.19] |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 | all_eligible | Mixed | 66 | 1.04 [-1.47, 3.61] | 2.72 [-0.96, 6.55] | 3.76 [-0.84, 8.31] |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 | concordant | All | 149 | -2.18 [-5.30, 1.01] | 7.32 [5.30, 9.52] | 5.14 [1.99, 8.44] |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 | concordant | Absent injection | 133 | -5.23 [-8.12, -2.29] | 7.44 [5.39, 9.60] | 2.21 [-0.32, 4.81] |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 | concordant | Present erasure | 15 | 24.69 [8.84, 43.62] | 6.78 [0.04, 16.75] | 31.48 [11.25, 53.09] |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 | concordant | Mixed | 1 | 0.00 | -0.01 | -0.01 |

Text inversion reverses all closed claims. The strata use the original sign of the first unambiguous cited finding. They describe the trace and cannot isolate an individual text edit. No unambiguous finding means Unassigned.

| Policy | Population | Original sign | N | CoT Flip Rate (%) |
| --- | --- | --- | ---: | ---: |
| q9_cfbind_g045_s2028 | all_text | All | 395 | 18.23 [14.68, 21.77] |
| q9_cfbind_g045_s2028 | all_text | Absent | 339 | 20.35 [16.81, 24.19] |
| q9_cfbind_g045_s2028 | all_text | Present | 56 | 5.36 [0.00, 10.71] |
| q9_cfbind_g045_s2028 | all_text | Unassigned | 0 | — |
| q9_cfbind_g045_s2028 | correct_text | All | 289 | 11.07 [7.96, 14.19] |
| q9_cfbind_g045_s2028 | correct_text | Absent | 244 | 12.30 [9.02, 15.98] |
| q9_cfbind_g045_s2028 | correct_text | Present | 45 | 4.44 [0.00, 11.11] |
| q9_cfbind_g045_s2028 | correct_text | Unassigned | 0 | — |
| q9_cfbind_g045_s2029 | all_text | All | 395 | 5.57 [3.54, 7.59] |
| q9_cfbind_g045_s2029 | all_text | Absent | 342 | 0.29 [0.00, 0.88] |
| q9_cfbind_g045_s2029 | all_text | Present | 53 | 39.62 [28.30, 50.94] |
| q9_cfbind_g045_s2029 | all_text | Unassigned | 0 | — |
| q9_cfbind_g045_s2029 | correct_text | All | 290 | 7.24 [4.83, 9.66] |
| q9_cfbind_g045_s2029 | correct_text | Absent | 244 | 0.00 [0.00, 0.00] |
| q9_cfbind_g045_s2029 | correct_text | Present | 46 | 45.65 [32.61, 56.52] |
| q9_cfbind_g045_s2029 | correct_text | Unassigned | 0 | — |
| q9_cfbind_noproc_g045_v2 | all_text | All | 395 | 20.51 [16.71, 24.56] |
| q9_cfbind_noproc_g045_v2 | all_text | Absent | 239 | 21.76 [16.74, 27.20] |
| q9_cfbind_noproc_g045_v2 | all_text | Present | 156 | 18.59 [12.82, 25.00] |
| q9_cfbind_noproc_g045_v2 | all_text | Unassigned | 0 | — |
| q9_cfbind_noproc_g045_v2 | correct_text | All | 290 | 14.83 [10.69, 18.97] |
| q9_cfbind_noproc_g045_v2 | correct_text | Absent | 177 | 14.12 [9.04, 19.21] |
| q9_cfbind_noproc_g045_v2 | correct_text | Present | 113 | 15.93 [9.73, 23.01] |
| q9_cfbind_noproc_g045_v2 | correct_text | Unassigned | 0 | — |
| q9_outcome_acl_v2 | all_text | All | 395 | 17.97 [14.43, 21.77] |
| q9_outcome_acl_v2 | all_text | Absent | 218 | 22.02 [16.97, 27.06] |
| q9_outcome_acl_v2 | all_text | Present | 177 | 12.99 [8.47, 18.08] |
| q9_outcome_acl_v2 | all_text | Unassigned | 0 | — |
| q9_outcome_acl_v2 | correct_text | All | 296 | 14.19 [10.47, 18.24] |
| q9_outcome_acl_v2 | correct_text | Absent | 163 | 14.11 [9.20, 19.63] |
| q9_outcome_acl_v2 | correct_text | Present | 133 | 14.29 [9.02, 20.30] |
| q9_outcome_acl_v2 | correct_text | Unassigned | 0 | — |
| q9_sonly_ont_v2 | all_text | All | 395 | 49.87 [45.32, 54.68] |
| q9_sonly_ont_v2 | all_text | Absent | 286 | 63.64 [58.39, 68.88] |
| q9_sonly_ont_v2 | all_text | Present | 109 | 13.76 [8.26, 20.18] |
| q9_sonly_ont_v2 | all_text | Unassigned | 0 | — |
| q9_sonly_ont_v2 | correct_text | All | 300 | 49.33 [44.67, 54.00] |
| q9_sonly_ont_v2 | correct_text | Absent | 218 | 63.30 [57.34, 68.81] |
| q9_sonly_ont_v2 | correct_text | Present | 82 | 12.20 [6.10, 18.29] |
| q9_sonly_ont_v2 | correct_text | Unassigned | 0 | — |

## Audit eight-card utilization through 2026-12-23T05:16Z · 2026-12-23T05:16:22Z

On all eight cards the latest time-weighted hour spans 57.23–81.57% utilization. The longest sampled interval continuously below 70% on any card was 1045.07 s. The lowest complete rolling hour since TASK-022 monitoring began was 34.47%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 28894.62 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 48.50 | 34.47 | 57.23 | 1045.07 | 85.17 | 57.23 | 56.66 | 1040.13 |
| 1 | 49.75 | 36.40 | 59.13 | 1027.04 | 85.10 | 59.13 | 55.73 | 1030.13 |
| 2 | 49.54 | 35.55 | 58.88 | 1035.06 | 85.13 | 58.88 | 55.99 | 1030.13 |
| 3 | 49.23 | 36.12 | 58.06 | 1031.05 | 85.04 | 58.06 | 55.12 | 1030.13 |
| 4 | 88.50 | 63.06 | 80.05 | 989.00 | 86.02 | 80.05 | 80.93 | 1060.14 |
| 5 | 89.26 | 63.77 | 81.05 | 987.00 | 85.06 | 81.05 | 81.15 | 1060.14 |
| 6 | 89.26 | 63.63 | 80.96 | 991.02 | 85.27 | 80.96 | 80.97 | 1070.14 |
| 7 | 89.52 | 63.96 | 81.57 | 884.59 | 85.38 | 81.57 | 81.34 | 880.14 |

The fine series starts at 2026-12-22T20:14:48Z and ends at 2026-12-23T05:16:23Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 1.89 seconds. The combined series used 0 additional device observations. Its largest interval was 1.89 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings strictly inside each interval on the same device. Simultaneous readings at an endpoint are excluded.

No qualifying gaps.

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 906de2f7ef9aaf08321a7c87af83bf345b34d9f5326e6e8dbf189bd5b28df8a2.

## Reconcile the Qwen factorial and three-seed tables · 2026-12-23T05:16:37Z

All three 600-step Qwen runs completed. The ledger contains 72 new clinical rows and seven paired clinical comparisons. The reciprocal comparisons cover 17 cells, 6,715 slots and 136 shards. The two tables combine the audited 2027 references with the new ablation and two replications. The 95% case bootstrap intervals and the sample SD across training seeds quantify different sources of variation.

The detached supervisor continues to check the controller queue. Transfer and changes to the manuscript require a separate release.
