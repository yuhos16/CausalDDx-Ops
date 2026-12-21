# TASK-019 · Gentle binding and ontology controls

## Unified Canonical Scorecard

### Clinical diagnosis, medical VQA and finding verification

Structured first answers in percent. All invalid responses count as errors. DDI V–VI is nested within DDI. Unavailable estimates use a dash.

| Model | Policy | Derm7pt BAcc | Derm7pt Mal. Sens. | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B | Outcome | 57.20 | 60.40 | 64.85 | 71.35 | 59.04 | 58.33 | 77.67 | 70.20 | 43.33 |
| Qwen3.5-9B | Step label | 58.75 | 63.37 | 62.37 | 67.84 | 52.57 | 47.92 | 77.47 | 70.60 | 43.33 |
| Qwen3.5-9B | Legacy v4 | 60.73 | 62.38 | 64.95 | 67.84 | 58.02 | 50.00 | 78.27 | 70.40 | 45.14 |
| Qwen3.5-9B | S-only | 60.13 | 64.36 | 63.64 | 70.18 | 57.47 | 58.33 | 78.60 | 71.93 | 43.47 |
| Qwen3.5-9B | Contrast 0.50 | 55.56 | 61.39 | 64.59 | 69.59 | 57.59 | 54.17 | 78.57 | 71.20 | 43.61 |
| Qwen3.5-9B | Binding | 58.90 | 57.43 | 64.09 | 69.01 | 56.76 | 50.00 | 76.93 | 66.67 | 43.33 |
| Qwen3.5-9B | Hybrid | 58.85 | 67.33 | 65.19 | 66.67 | 58.02 | 50.00 | 75.97 | 64.27 | 43.33 |
| Qwen3.5-9B | Scalar 0.15 | 56.80 | 59.41 | 66.10 | 70.76 | 59.89 | 56.25 | 78.03 | 71.00 | 43.47 |
| Qwen3.5-9B | Gentle binding | 59.03 | 64.36 | 65.38 | 67.25 | 59.47 | 54.17 | 77.73 | 69.13 | 44.17 |
| Qwen3.5-9B | S-only with ontology floor | 61.58 | 67.33 | 64.13 | 74.85 | 61.01 | 66.67 | 78.87 | 74.53 | 43.19 |
| MedGemma-4B | Outcome | 55.62 | 52.48 | 61.97 | 53.22 | 54.91 | 37.50 | 76.77 | 66.47 | 44.31 |
| MedGemma-4B | Step label | 61.71 | 44.55 | 63.65 | 55.56 | 56.68 | 41.67 | 75.83 | 65.53 | 43.75 |
| MedGemma-4B | Legacy v4 | 59.88 | 57.43 | 64.19 | 54.97 | 55.35 | 33.33 | 76.53 | 65.20 | 44.44 |
| MedGemma-4B | S-only | 57.14 | 50.50 | 63.09 | 60.82 | 58.45 | 45.83 | 78.07 | 70.60 | 44.17 |
| MedGemma-4B | Contrast 0.50 | 54.56 | 50.50 | 63.69 | 57.89 | 54.82 | 35.42 | 77.20 | 67.33 | 44.17 |
| MedGemma-4B | Binding | 28.62 | 1.98 | 61.45 | 42.69 | 59.94 | 37.50 | 70.33 | 54.13 | 43.06 |
| MedGemma-4B | Scalar 0.15 | 56.69 | 48.51 | 64.09 | 61.99 | 55.64 | 39.58 | 77.50 | 70.07 | 44.03 |
| MedGemma-4B | Gentle binding | 55.51 | 48.51 | 63.34 | 52.05 | 56.70 | 35.42 | 75.20 | 63.20 | 44.44 |
| MedGemma-4B | S-only with ontology floor | 58.05 | 54.46 | 61.20 | 54.97 | 54.19 | 35.42 | 76.67 | 67.60 | 44.31 |

| Model | Policy | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B | Outcome | 61.98 | 89.21 | 62.85 | 94.42 | 65.59 | 93.58 | 28.28 | 97.44 | 86.02 | 99.64 |
| Qwen3.5-9B | Step label | 60.21 | 89.11 | 63.17 | 94.50 | 65.83 | 93.64 | 28.95 | 97.58 | 87.23 | 99.64 |
| Qwen3.5-9B | Legacy v4 | 57.75 | 93.42 | 62.85 | 94.36 | 65.56 | 93.52 | 29.01 | 97.41 | 86.02 | 99.64 |
| Qwen3.5-9B | S-only | 58.99 | 93.80 | 64.00 | 95.13 | 66.71 | 94.35 | 27.59 | 97.98 | 86.02 | 99.64 |
| Qwen3.5-9B | Contrast 0.50 | 57.32 | 94.19 | 64.45 | 95.16 | 67.07 | 94.39 | 29.94 | 97.96 | 86.02 | 99.64 |
| Qwen3.5-9B | Binding | 54.74 | 93.76 | 60.91 | 93.41 | 63.48 | 92.53 | 32.10 | 96.60 | 87.23 | 99.64 |
| Qwen3.5-9B | Hybrid | 55.04 | 93.80 | 60.81 | 93.41 | 63.38 | 92.51 | 31.42 | 96.69 | 86.02 | 99.64 |
| Qwen3.5-9B | Scalar 0.15 | 54.04 | 94.48 | 64.22 | 95.06 | 66.77 | 94.26 | 30.42 | 97.96 | 86.02 | 99.64 |
| Qwen3.5-9B | Gentle binding | 58.33 | 92.69 | 63.27 | 94.57 | 66.09 | 93.81 | 29.35 | 97.30 | 88.42 | 99.64 |
| Qwen3.5-9B | S-only with ontology floor | 58.00 | 93.90 | 64.52 | 95.30 | 67.13 | 94.50 | 28.57 | 98.17 | 86.02 | 99.64 |
| MedGemma-4B | Outcome | 54.26 | 91.19 | 59.97 | 93.55 | 62.92 | 92.70 | 25.85 | 96.64 | 83.33 | 99.10 |
| MedGemma-4B | Step label | 46.10 | 94.72 | 61.12 | 94.03 | 64.62 | 93.43 | 24.63 | 96.18 | 84.21 | 99.28 |
| MedGemma-4B | Legacy v4 | 52.39 | 92.64 | 49.82 | 89.24 | 60.23 | 91.47 | 10.61 | 81.17 | 83.33 | 99.10 |
| MedGemma-4B | S-only | 47.74 | 94.63 | 57.38 | 92.91 | 64.06 | 93.37 | 15.56 | 91.25 | 83.87 | 99.46 |
| MedGemma-4B | Contrast 0.50 | 54.38 | 90.42 | 48.41 | 88.80 | 62.52 | 92.68 | 9.53 | 74.79 | 84.54 | 99.10 |
| MedGemma-4B | Binding | 10.64 | 58.86 | 44.11 | 92.91 | 53.30 | 94.77 | 9.36 | 86.23 | 74.07 | 100.00 |
| MedGemma-4B | Scalar 0.15 | 58.02 | 74.73 | 49.11 | 89.08 | 62.25 | 92.52 | 10.17 | 76.63 | 83.33 | 99.10 |
| MedGemma-4B | Gentle binding | 52.47 | 91.92 | 56.34 | 92.30 | 63.04 | 92.79 | 15.61 | 90.54 | 85.42 | 99.28 |
| MedGemma-4B | S-only with ontology floor | 53.53 | 92.64 | 49.82 | 89.84 | 63.30 | 93.12 | 8.72 | 77.97 | 83.87 | 99.46 |

### Faithfulness and independent audit

FActScore and CoT Flip Rate are percentages. Visual ΔP uses the common-correct fixed-input decoder difference with a 95% paired interval. A2 awaits a separate final lock.

| Model | Policy | FActScore | CoT Flip Rate | Visual ΔP vs Outcome (pp) | Visual ΔP vs S-only (pp) | Blind Win Rate | Clinical Score (1–5) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B | Outcome | 78.82 | 17.97 | — | — | — | — |
| Qwen3.5-9B | Step label | — | — | — | — | — | — |
| Qwen3.5-9B | Legacy v4 | — | — | — | — | — | — |
| Qwen3.5-9B | S-only | 75.43 | 15.19 | — | — | — | — |
| Qwen3.5-9B | Contrast 0.50 | 86.50 | 51.90 | -0.80 [-1.60, +0.01] | -1.06 [-1.91, -0.22] | — | — |
| Qwen3.5-9B | Binding | 79.24 | 40.76 | +23.60 [+21.27, +25.87] | +11.63 [+9.34, +13.82] | — | — |
| Qwen3.5-9B | Hybrid | 86.50 | 29.11 | +2.15 [+0.39, +3.85] | -2.51 [-4.70, -0.44] | — | — |
| Qwen3.5-9B | Scalar 0.15 | 86.58 | 55.70 | -2.10 [-3.10, -1.11] | -2.18 [-3.30, -1.10] | — | — |
| Qwen3.5-9B | Gentle binding | 79.07 | 16.20 | +1.41 [-1.18, +3.97] | +1.45 [-0.70, +3.61] | — | — |
| Qwen3.5-9B | S-only with ontology floor | 80.47 | 49.87 | -1.28 [-2.20, -0.38] | -0.82 [-1.89, +0.25] | — | — |
| MedGemma-4B | Outcome | 79.83 | 47.59 | — | — | — | — |
| MedGemma-4B | Step label | — | — | — | — | — | — |
| MedGemma-4B | Legacy v4 | — | — | — | — | — | — |
| MedGemma-4B | S-only | 88.07 | 38.99 | — | — | — | — |
| MedGemma-4B | Contrast 0.50 | 88.14 | 35.70 | -0.85 [-2.53, +0.78] | +0.15 [-2.15, +2.51] | — | — |
| MedGemma-4B | Binding | 82.45 | 0.00 | +0.08 [-2.39, +2.52] | -3.20 [-6.20, -0.30] | — | — |
| MedGemma-4B | Scalar 0.15 | 88.62 | 15.70 | +0.16 [-1.69, +2.11] | -0.93 [-2.85, +0.93] | — | — |
| MedGemma-4B | Gentle binding | 83.29 | 0.00 | +0.48 [-1.54, +2.49] | -1.84 [-4.19, +0.49] | — | — |
| MedGemma-4B | S-only with ontology floor | 84.89 | 35.70 | -1.92 [-3.89, +0.02] | +0.07 [-1.14, +1.24] | — | — |

## Engineering log and audit appendix

## Reference statistics · 2026-12-21T09:12:47Z

[Derm7pt rule-out statistics and IU-Xray explicit findings](TASK-019_absence_ground_truth.md) use separate train and test denominators. No model outputs or thresholds enter these descriptive calculations. All four runs and 18 clinical comparisons were fixed before this report. The adapter for A2 remains unlocked and no A2 requests are permitted.

## Runtime checkpoint · 2026-12-21T09:13:24Z

Active job None, last verified step 0. Supervisor {'pid': 2221, 'alive': True}, idle guard PID 22760 (keepalive), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.5 | 59.32 | 125.1 |
| 1 | 3599.5 | 61.34 | 129.3 |
| 2 | 3599.5 | 61.75 | 129.3 |
| 3 | 3599.5 | 60.6 | 124.1 |
| 4 | 3599.5 | 68.99 | 126.1 |
| 5 | 3599.5 | 70.04 | 125.1 |
| 6 | 3599.5 | 69.41 | 126.1 |
| 7 | 3599.5 | 70.95 | 126.1 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. A4 completed and its ten audited rows are already in the ledger. Ledger through 2026-12-21T13:21:11.536290+08:00 has 18,773 settlements across modules, CNY 78.45457344 settled and CNY 26.62400000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results.

## Verify four matched streams and the bounded pair loss · 2026-12-21T09:13:40Z

All four policies use the fixed 600-step prompt stream and seed 2027. The dose is 0.015 in the two binding arms and zero for the corresponding support-only controls. All scalar flip weights are zero. [Details](TASK-019_cfbind_v2_details.md).

## Start q9_cfbind_g015_v2 · 2026-12-21T09:13:59Z

The 70-hour guard registered q9_cfbind_g015_v2 at 2026-12-21T09:13:57.783455+00:00 with registered training source 60d1201a00c0637f400e714d6fe42c734674bdb6. The launch revision is 60d1201a00c0637f400e714d6fe42c734674bdb6. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.015. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f. [Details](TASK-019_cfbind_v2_details.md).

## q9_cfbind_g015_v2 step=3 elapsed=0.053h · 2026-12-21T09:17:52Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.12%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,461 tokens. Mean update time was 18.59 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING. [Details](TASK-019_cfbind_v2_details.md).

## Runtime checkpoint · 2026-12-21T09:43:45Z

Active job q9_cfbind_g015_v2, last verified step 3. Supervisor {'pid': 2221, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.5 | 53.94 | 137.3 |
| 1 | 3599.5 | 55.3 | 138.3 |
| 2 | 3599.5 | 55.04 | 137.3 |
| 3 | 3599.5 | 54.46 | 138.3 |
| 4 | 3599.5 | 74.22 | 103.2 |
| 5 | 3599.5 | 75.1 | 106.2 |
| 6 | 3599.5 | 74.31 | 103.2 |
| 7 | 3599.5 | 76.09 | 106.2 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. A4 completed and its ten audited rows are already in the ledger. Ledger through 2026-12-21T13:21:11.536290+08:00 has 18,773 settlements across modules, CNY 78.45457344 settled and CNY 26.62400000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 105. Only audited snapshots are eligible for resume.

## q9_cfbind_g015_v2 step=114 elapsed=0.527h · 2026-12-21T09:46:14Z

Verified 114 optimizer updates and 29,184 sampled responses. Mean training accuracy was 79.77%, with 0 invalid traces and 0 at the token limit. The ranks generated 1,731,683 tokens. Mean update time was 15.44 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-019_cfbind_v2_details.md).

## Runtime checkpoint · 2026-12-21T12:50:25Z

Active job q9_cfbind_g015_v2, last verified step 114. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (keepalive), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.4 | 60.64 | 47.0 |
| 1 | 3599.4 | 62.44 | 30.0 |
| 2 | 3599.4 | 63.38 | 23.0 |
| 3 | 3599.4 | 63.06 | 36.0 |
| 4 | 3599.4 | 61.8 | 39.0 |
| 5 | 3599.4 | 62.26 | 34.0 |
| 6 | 3599.4 | 61.99 | 22.0 |
| 7 | 3599.4 | 63.93 | 35.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. A4 completed and its ten audited rows are already in the ledger. Ledger through 2026-12-21T13:21:11.536290+08:00 has 18,773 settlements across modules, CNY 78.45457344 settled and CNY 26.62400000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 600. Only audited snapshots are eligible for resume.

Unregistered task files under review. 020_cfbind_v2_dose_pareto_and_cvctts_verification.md

## q9_cfbind_g015_v2 step=200 elapsed=0.890h · 2026-12-21T12:50:45Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 80.79%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,046,476 tokens. Mean update time was 15.32 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-019_cfbind_v2_details.md).

## q9_cfbind_g015_v2 step=312 elapsed=1.363h · 2026-12-21T12:50:55Z

Verified 312 optimizer updates and 79,872 sampled responses. Mean training accuracy was 81.36%, with 4 invalid traces and 0 at the token limit. The ranks generated 4,777,335 tokens. Mean update time was 15.28 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-019_cfbind_v2_details.md).

## q9_cfbind_g015_v2 step=400 elapsed=1.732h · 2026-12-21T12:51:03Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 81.75%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,133,755 tokens. Mean update time was 15.24 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-019_cfbind_v2_details.md).

## q9_cfbind_g015_v2 step=514 elapsed=2.206h · 2026-12-21T12:51:11Z

Verified 514 optimizer updates and 131,584 sampled responses. Mean training accuracy was 82.16%, with 7 invalid traces and 0 at the token limit. The ranks generated 7,875,601 tokens. Mean update time was 15.17 seconds. Highest policy allocation was 42.61 GiB. Status RUNNING. [Details](TASK-019_cfbind_v2_details.md).

## Acknowledge FEEDBACK 023 and queue TASK-020 after all four policies · 2026-12-21T12:51:17Z

The feedback check paused publication after step 114. The first gentle Qwen trainer completed step 600 at 11:48:04 UTC. The prior supervisor exited at 11:48:19 UTC. The idle process remained active, but that interval provided no research throughput. The replacement supervisor started at 12:50:09 UTC and rechecked the stored snapshots without rerunning training. It retains all four TASK-019 arms and the full polarity analysis.

FEEDBACK/023 specifies four fixed A5 decoders. No candidate ranking will be used. The two completed TASK-017 arms can proceed first. The other two enter only after independent clinical verification. Each has 940 cases. Reservations count against both the CNY 25 module limit and the existing CNY 280 ceiling. A1 remains an external control. A2 awaits an explicit lock on both final adapters.

TASK-020 is next. Only the signed 600-step MedGemma training records enter the branch. All doses use the strict recipes, bounded loss and zero scalar flip weight. For Part D, held-out diagnoses must never enter deployable voting. We will separate a label-blind candidate-answer contrast from any retrospective gold-label analysis, with results and limitations labelled separately. Controller clarification is welcome before Part D. The primary evaluation will never choose answers with the reference labels.

## q9_cfbind_g015_v2 step=600 elapsed=2.562h · 2026-12-21T12:51:25Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 82.48%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,190,493 tokens. Mean update time was 15.13 seconds. Highest policy allocation was 42.61 GiB. Status COMPLETED. [Details](TASK-019_cfbind_v2_details.md).

## Start q9_cfbind_g015_v2 clinical evaluation · 2026-12-21T12:51:44Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-019_cfbind_v2_details.md).

## Reconcile detached workers and active receipts after session handoff · 2026-12-21T13:02:50Z

The current server session is intact. The original 70-hour clock still applies. Seven live job guards match the local processes. Detached supervisor 75723, idle guard 22760 (dormant), API supervisor 83064, sampler 3810 and heartbeat 9944 have independent sessions and null input. No healthy process was restarted. Eight vLLM engines own the clinical evaluation. The scan covered 1523 manifests and 475 snapshots in 66 training directories. Two obsolete TASK-017 wrapper records still read RUNNING with no matching process. Their children are complete. No current policy needs a restart.

The active run is d7_clinical_q9_cfbind_g015_v2. All five completed TASK-017 policies and the first TASK-019 policy match their audited step-600 digests. TASK-020 remains queued. The paper title is *When Absence Is Evidence: Latent Counterfactual Reinforcement Learning for Faithful Medical Diagnosis*. The v2 writing guidelines remain unchanged.

A5 admitted 245 cases including outstanding requests. Five unresolved requests at reconnect remain reserved and will never be replayed over the network. The CPU worker now establishes reusable TLS connections before admission and limits concurrency to five. CNY 79.58499208 settled across modules and CNY 37.27360000 held including active requests. Zero peak admissions. A2 remains locked.

## Verify first answers for q9_cfbind_g015_v2 · 2026-12-21T13:05:06Z

Qwen3.5-9B with CausalDDx-Gentle-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,069 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-019_cfbind_v2_details.md).

## Start mg4_cfbind_g015_v2 · 2026-12-21T13:05:28Z

The 70-hour guard registered mg4_cfbind_g015_v2 at 2026-12-21T13:05:25.926220+00:00 with registered training source 60d1201a00c0637f400e714d6fe42c734674bdb6. The launch revision is 60d1201a00c0637f400e714d6fe42c734674bdb6. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.015. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d. [Details](TASK-019_cfbind_v2_details.md).

## Pair clinical outcomes for q9_cfbind_g015_v2 · 2026-12-21T13:06:04Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 1d08ab541b3da4ededd8b7f352dfe822b967b0fceaaddab37c6a6175acffc171. [Details](TASK-019_cfbind_v2_details.md).

## mg4_cfbind_g015_v2 step=3 elapsed=0.056h · 2026-12-21T13:09:37Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 78.91%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,554 tokens. Mean update time was 20.19 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING. [Details](TASK-019_cfbind_v2_details.md).

## Runtime checkpoint · 2026-12-21T13:20:46Z

Active job mg4_cfbind_g015_v2, last verified step 3. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.4 | 55.76 | 210.4 |
| 1 | 3599.4 | 57.38 | 139.2 |
| 2 | 3599.4 | 57.14 | 158.3 |
| 3 | 3599.4 | 57.31 | 144.2 |
| 4 | 3599.4 | 68.75 | 116.2 |
| 5 | 3599.4 | 68.83 | 117.2 |
| 6 | 3599.4 | 68.99 | 214.4 |
| 7 | 3599.4 | 69.8 | 118.2 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 83064, 'alive': False, 'module': 'A5', 'status': 'IN_PROGRESS', 'signed_cases': 940}. Ledger through 2026-12-21T21:20:24.176885+08:00 has 19,762 settlements across modules, CNY 83.49509186 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 42. Only audited snapshots are eligible for resume. A5 admitted 994/3,760 cases, including any unsettled requests. Full independent replay covers 940 cases. A5 settlements total CNY 5.04051842.

## Runtime checkpoint · 2026-12-21T13:24:36Z

Active job mg4_cfbind_g015_v2, last verified step 3. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.8 | 53.92 | 210.4 |
| 1 | 3599.8 | 55.64 | 139.2 |
| 2 | 3599.8 | 55.37 | 158.3 |
| 3 | 3599.8 | 55.51 | 144.2 |
| 4 | 3599.8 | 70.49 | 116.2 |
| 5 | 3599.8 | 70.8 | 117.2 |
| 6 | 3599.8 | 70.85 | 214.4 |
| 7 | 3599.8 | 71.66 | 118.2 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 95352, 'alive': True, 'module': 'A5', 'status': 'IN_PROGRESS', 'signed_cases': 940}. Ledger through 2026-12-21T21:24:35.791254+08:00 has 19,931 settlements across modules, CNY 84.17292398 settled and CNY 37.27360000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 55. Only audited snapshots are eligible for resume. A5 admitted 1,168/3,760 cases, including any unsettled requests. Full independent replay covers 940 cases. A5 settlements total CNY 5.71835054.

## Check the queued dose and K=8 code without changing the running study · 2026-12-21T13:35:40Z

A local worktree at ac88b95e8c5ea5019e19a4a47a1a90869006e3fd is ready for the next stage. The active code remains pinned to 60d1201a00c0637f400e714d6fe42c734674bdb6. Both repositories must sync and all four TASK-019 policies and forensic checks must pass before the supervisor promotes the candidate. No dose has been selected and no TASK-020 GPU job has started.

The ACL regression suite passed 1,877 tests. Three older cohorts each passed 1,876 with one skip. Prompt identity, token alignment and extraction were exercised on four historical structured responses per panel and backbone, 24 examples in all. Synthetic likelihoods tested the voting logic. End-to-end CUDA verification remains pending. The guarded jobs are 02c79754a0e2133796cf07b61644ff3a1d8907dd68aee387810bb661c4ada871 and 930d45264683196f4797cb671d384deb3afdf3a7bfe956398596ab4494c6157e.

The proposed K=8 protocol freezes all four blind prediction sets before the target join. The deployable vote conditions visual contrast on the sampled answer. The requested reference-answer weighting will be reported as a separate retrospective diagnostic with paired intervals. It cannot participate in model selection or the blind leaderboard. The pending A2 track still requires explicit instructions locking both final adapters.

## mg4_cfbind_g015_v2 step=100 elapsed=0.532h · 2026-12-21T13:38:16Z

Verified 100 optimizer updates and 25,600 sampled responses. Mean training accuracy was 74.77%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,565,352 tokens. Mean update time was 17.71 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-019_cfbind_v2_details.md).

## Runtime checkpoint · 2026-12-21T13:56:11Z

Active job mg4_cfbind_g015_v2, last verified step 100. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.6 | 39.77 | 210.4 |
| 1 | 3599.6 | 40.65 | 139.2 |
| 2 | 3599.6 | 40.15 | 158.3 |
| 3 | 3599.6 | 40.59 | 144.2 |
| 4 | 3599.6 | 86.0 | 116.2 |
| 5 | 3599.6 | 87.09 | 117.2 |
| 6 | 3599.6 | 87.32 | 214.4 |
| 7 | 3599.6 | 87.11 | 118.2 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 95352, 'alive': True, 'module': 'A5', 'status': 'IN_PROGRESS', 'signed_cases': 1880}. Ledger through 2026-12-21T21:56:08.917126+08:00 has 21,496 settlements across modules, CNY 91.63719388 settled and CNY 37.27360000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 163. Only audited snapshots are eligible for resume. A5 admitted 2,733/3,760 cases, including any unsettled requests. Full independent replay covers 1,880 cases. A5 settlements total CNY 13.18262044.

## mg4_cfbind_g015_v2 step=198 elapsed=1.009h · 2026-12-21T14:06:53Z

Verified 198 optimizer updates and 50,688 sampled responses. Mean training accuracy was 75.57%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,113,769 tokens. Mean update time was 17.59 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-019_cfbind_v2_details.md).

## mg4_cfbind_g015_v2 step=200 elapsed=1.019h · 2026-12-21T14:07:35Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 75.62%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,145,241 tokens. Mean update time was 17.59 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-019_cfbind_v2_details.md).

## Runtime checkpoint · 2026-12-21T14:26:33Z

Active job mg4_cfbind_g015_v2, last verified step 200. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.4 | 32.14 | 17.0 |
| 1 | 3599.4 | 32.81 | 15.0 |
| 2 | 3599.4 | 32.9 | 15.0 |
| 3 | 3599.4 | 32.65 | 16.1 |
| 4 | 3599.4 | 90.2 | 4.0 |
| 5 | 3599.4 | 92.35 | 4.0 |
| 6 | 3599.4 | 92.29 | 4.0 |
| 7 | 3599.4 | 91.63 | 4.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 95352, 'alive': True, 'module': 'A5', 'status': 'IN_PROGRESS', 'signed_cases': 2820}. Ledger through 2026-12-21T21:58:30.231397+08:00 has 21,588 settlements across modules, CNY 92.25976828 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 267. Only audited snapshots are eligible for resume. A5 admitted 2,820/3,760 cases, including any unsettled requests. Full independent replay covers 2,820 cases. A5 settlements total CNY 13.80519484.

## mg4_cfbind_g015_v2 step=298 elapsed=1.494h · 2026-12-21T14:36:00Z

Verified 298 optimizer updates and 76,288 sampled responses. Mean training accuracy was 76.14%, with 3 invalid traces and 0 at the token limit. The ranks generated 4,712,665 tokens. Mean update time was 17.53 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-019_cfbind_v2_details.md).

## Runtime checkpoint · 2026-12-21T14:56:55Z

Active job mg4_cfbind_g015_v2, last verified step 298. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.3 | 31.62 | 17.0 |
| 1 | 3599.3 | 32.39 | 16.0 |
| 2 | 3599.3 | 32.57 | 15.0 |
| 3 | 3599.3 | 31.91 | 16.0 |
| 4 | 3599.3 | 90.57 | 4.0 |
| 5 | 3599.3 | 91.93 | 4.0 |
| 6 | 3599.3 | 92.0 | 4.0 |
| 7 | 3599.3 | 91.6 | 4.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 95352, 'alive': True, 'module': 'A5', 'status': 'IN_PROGRESS', 'signed_cases': 2820}. Ledger through 2026-12-21T21:58:30.231397+08:00 has 21,588 settlements across modules, CNY 92.25976828 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 372. Only audited snapshots are eligible for resume. A5 admitted 2,820/3,760 cases, including any unsettled requests. Full independent replay covers 2,820 cases. A5 settlements total CNY 13.80519484.

## mg4_cfbind_g015_v2 step=396 elapsed=1.968h · 2026-12-21T15:04:26Z

Verified 396 optimizer updates and 101,376 sampled responses. Mean training accuracy was 76.50%, with 4 invalid traces and 0 at the token limit. The ranks generated 6,276,976 tokens. Mean update time was 17.49 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-019_cfbind_v2_details.md).

## mg4_cfbind_g015_v2 step=400 elapsed=1.988h · 2026-12-21T15:05:38Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 76.53%, with 4 invalid traces and 0 at the token limit. The ranks generated 6,341,053 tokens. Mean update time was 17.50 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-019_cfbind_v2_details.md).

## Runtime checkpoint · 2026-12-21T15:27:18Z

Active job mg4_cfbind_g015_v2, last verified step 400. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.9 | 31.34 | 16.0 |
| 1 | 3599.9 | 32.19 | 16.0 |
| 2 | 3599.9 | 32.43 | 16.0 |
| 3 | 3599.9 | 31.75 | 16.0 |
| 4 | 3599.9 | 91.06 | 4.0 |
| 5 | 3599.9 | 92.12 | 4.0 |
| 6 | 3599.9 | 91.82 | 4.0 |
| 7 | 3599.9 | 91.61 | 4.1 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 95352, 'alive': True, 'module': 'A5', 'status': 'IN_PROGRESS', 'signed_cases': 2820}. Ledger through 2026-12-21T21:58:30.231397+08:00 has 21,588 settlements across modules, CNY 92.25976828 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 476. Only audited snapshots are eligible for resume. A5 admitted 2,820/3,760 cases, including any unsettled requests. Full independent replay covers 2,820 cases. A5 settlements total CNY 13.80519484.

## mg4_cfbind_g015_v2 step=498 elapsed=2.462h · 2026-12-21T15:34:08Z

Verified 498 optimizer updates and 127,488 sampled responses. Mean training accuracy was 76.76%, with 4 invalid traces and 0 at the token limit. The ranks generated 7,894,023 tokens. Mean update time was 17.48 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-019_cfbind_v2_details.md).

## Runtime checkpoint · 2026-12-21T15:57:40Z

Active job mg4_cfbind_g015_v2, last verified step 498. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.1 | 30.88 | 15.0 |
| 1 | 3599.1 | 31.85 | 16.0 |
| 2 | 3599.1 | 32.22 | 16.0 |
| 3 | 3599.1 | 31.46 | 15.0 |
| 4 | 3599.1 | 90.85 | 4.0 |
| 5 | 3599.1 | 92.3 | 5.0 |
| 6 | 3599.1 | 92.04 | 4.0 |
| 7 | 3599.1 | 91.86 | 4.1 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 95352, 'alive': True, 'module': 'A5', 'status': 'IN_PROGRESS', 'signed_cases': 2820}. Ledger through 2026-12-21T21:58:30.231397+08:00 has 21,588 settlements across modules, CNY 92.25976828 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 581. Only audited snapshots are eligible for resume. A5 admitted 2,820/3,760 cases, including any unsettled requests. Full independent replay covers 2,820 cases. A5 settlements total CNY 13.80519484.

## mg4_cfbind_g015_v2 step=597 elapsed=2.940h · 2026-12-21T16:02:50Z

Verified 597 optimizer updates and 152,832 sampled responses. Mean training accuracy was 77.12%, with 5 invalid traces and 0 at the token limit. The ranks generated 9,468,352 tokens. Mean update time was 17.45 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-019_cfbind_v2_details.md).

## mg4_cfbind_g015_v2 step=600 elapsed=2.955h · 2026-12-21T16:03:43Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 77.12%, with 5 invalid traces and 0 at the token limit. The ranks generated 9,515,455 tokens. Mean update time was 17.45 seconds. Highest policy allocation was 32.65 GiB. Status COMPLETED. [Details](TASK-019_cfbind_v2_details.md).

## Start mg4_cfbind_g015_v2 clinical evaluation · 2026-12-21T16:04:04Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-019_cfbind_v2_details.md).

## Verify first answers for mg4_cfbind_g015_v2 · 2026-12-21T16:18:19Z

MedGemma-4B with CausalDDx-Gentle-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 598 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-019_cfbind_v2_details.md).

## Start q9_sonly_ont_v2 · 2026-12-21T16:18:42Z

The 70-hour guard registered q9_sonly_ont_v2 at 2026-12-21T16:18:40.362542+00:00 with registered training source 60d1201a00c0637f400e714d6fe42c734674bdb6. The launch revision is 60d1201a00c0637f400e714d6fe42c734674bdb6. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.0. Reader support. The paired intervention flag is False. The training recipe is a2b43d6436d739628117046cc316dea12ab26a9a80acc3391fbba71c11fa316c. [Details](TASK-019_cfbind_v2_details.md).

## Pair clinical outcomes for mg4_cfbind_g015_v2 · 2026-12-21T16:19:18Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 cf4547d2bb2635e5b82befde5d584fec59f5338b8b04c8e2e3d6172fbc4982dc. [Details](TASK-019_cfbind_v2_details.md).

## q9_sonly_ont_v2 step=3 elapsed=0.048h · 2026-12-21T16:22:12Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 80.99%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,372 tokens. Mean update time was 11.23 seconds. Highest policy allocation was 41.80 GiB. Status RUNNING. [Details](TASK-019_cfbind_v2_details.md).

## Runtime checkpoint · 2026-12-21T16:28:14Z

Active job q9_sonly_ont_v2, last verified step 3. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.0 | 43.73 | 140.4 |
| 1 | 3599.0 | 44.06 | 142.4 |
| 2 | 3599.0 | 44.47 | 141.4 |
| 3 | 3599.0 | 43.72 | 141.4 |
| 4 | 3599.0 | 76.45 | 104.3 |
| 5 | 3599.0 | 77.74 | 83.1 |
| 6 | 3599.0 | 77.99 | 126.3 |
| 7 | 3599.0 | 78.53 | 105.3 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 95352, 'alive': True, 'module': 'A5', 'status': 'IN_PROGRESS', 'signed_cases': 2820}. Ledger through 2026-12-22T00:28:09.159523+08:00 has 22,004 settlements across modules, CNY 94.15397368 settled and CNY 35.14368000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 46. Only audited snapshots are eligible for resume. A5 admitted 3,239/3,760 cases, including any unsettled requests. Full independent replay covers 2,820 cases. A5 settlements total CNY 15.69940024.

## Acknowledge FEEDBACK-024 and enforce only four blind voting rules · 2026-12-21T16:41:55Z

FEEDBACK/024 supersedes the earlier plan for an additional retrospective vote. That proposal is withdrawn. No real K=8 draws or intervention weights were computed. The four registered methods are greedy first answer, MV@8, support-only and support plus the sampled answer's visual contrast. Each intervention pair scores only its sampled candidate. The four policy manifests include all greedy and aggregated answers. All are sealed before joining any reference targets. Subsequent scoring is read-only and cannot invoke the voting function.

The signed 600-step MedGemma binding history has unweighted squared placebo drift 0.712176772, above 0.25. We expect DOWN, with 0.005 and 0.002 on MedGemma and 0.045 and 0.090 on Qwen. The final branch program will require the complete paired training histories and must reproduce this direction. The MedGemma run had 5 malformed training traces among 153,600 and zero invalid structured first responses at evaluation. The training and clinical denominators are distinct.

The queued revision c7cb59d44573819576af8c6c373121d1217a4777 supersedes the earlier local candidate. The ACL suite passed 1,877 tests. Three historical configurations passed 1,876 each with one skip. All four fixed endpoints matched the historical first-answer manifests across 1,771 cases each. GPU verification remains queued behind both support controls and the TASK-019 crossover. Current code 60d1201a00c0637f400e714d6fe42c734674bdb6 is unchanged.

The new instruction paused A5 at admission 3,564. The replacement worker PID 126531 verified the existing ledger and recovered cached work without submitting settled or unresolved requests. A2 remains held pending an explicit two-adapter lock and release in FEEDBACK/025 or later. Feedback SHA-256 1f373ac2a5e2f2bb2a6333e823f46e1fe7a753aaa29f07e4d6546613fd5972a7.

## q9_sonly_ont_v2 step=200 elapsed=0.515h · 2026-12-21T16:50:15Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 81.21%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,053,686 tokens. Mean update time was 8.57 seconds. Highest policy allocation was 42.20 GiB. Status RUNNING. [Details](TASK-019_cfbind_v2_details.md).

## Runtime checkpoint · 2026-12-21T16:58:37Z

Active job q9_sonly_ont_v2, last verified step 200. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.1 | 72.31 | 140.4 |
| 1 | 3599.1 | 73.25 | 142.4 |
| 2 | 3599.1 | 72.82 | 141.4 |
| 3 | 3599.1 | 72.29 | 141.4 |
| 4 | 3599.1 | 70.5 | 104.3 |
| 5 | 3599.1 | 71.34 | 83.1 |
| 6 | 3599.1 | 71.99 | 126.3 |
| 7 | 3599.1 | 72.5 | 105.3 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 263. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_sonly_ont_v2 step=400 elapsed=0.973h · 2026-12-21T17:17:47Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 82.13%, with 7 invalid traces and 0 at the token limit. The ranks generated 6,145,368 tokens. Mean update time was 8.40 seconds. Highest policy allocation was 42.20 GiB. Status RUNNING. [Details](TASK-019_cfbind_v2_details.md).

## Runtime checkpoint · 2026-12-21T17:28:59Z

Active job q9_sonly_ont_v2, last verified step 400. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.2 | 86.48 | 3.0 |
| 1 | 3599.2 | 89.18 | 3.0 |
| 2 | 3599.2 | 88.77 | 3.0 |
| 3 | 3599.2 | 88.11 | 3.0 |
| 4 | 3599.2 | 79.2 | 4.0 |
| 5 | 3599.2 | 78.96 | 4.2 |
| 6 | 3599.2 | 79.76 | 4.1 |
| 7 | 3599.2 | 79.74 | 4.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 487. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_sonly_ont_v2 step=600 elapsed=1.417h · 2026-12-21T17:44:26Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 82.79%, with 8 invalid traces and 0 at the token limit. The ranks generated 9,182,892 tokens. Mean update time was 8.26 seconds. Highest policy allocation was 42.20 GiB. Status COMPLETED. [Details](TASK-019_cfbind_v2_details.md).

## Start q9_sonly_ont_v2 clinical evaluation · 2026-12-21T17:44:45Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-019_cfbind_v2_details.md).

## Verify first answers for q9_sonly_ont_v2 · 2026-12-21T17:58:04Z

Qwen3.5-9B with S-Only-Ontology-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,159 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-019_cfbind_v2_details.md).

## Start mg4_sonly_ont_v2 · 2026-12-21T17:58:27Z

The 70-hour guard registered mg4_sonly_ont_v2 at 2026-12-21T17:58:25.567504+00:00 with registered training source 60d1201a00c0637f400e714d6fe42c734674bdb6. The launch revision is 60d1201a00c0637f400e714d6fe42c734674bdb6. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.0. Reader support. The paired intervention flag is False. The training recipe is f4b3761f7314a1a77ed6c720bd26c4c389b47552f113e3163adc0e87fa411747. [Details](TASK-019_cfbind_v2_details.md).

## Pair clinical outcomes for q9_sonly_ont_v2 · 2026-12-21T17:59:12Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 4535a493b5fbebf92c2bad0a918ccc225130bbf7c250b188fae070d7099db26d. [Details](TASK-019_cfbind_v2_details.md).

## Runtime checkpoint · 2026-12-21T17:59:24Z

Active job mg4_sonly_ont_v2, last verified step 0. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.4 | 81.8 | 142.2 |
| 1 | 3599.4 | 83.78 | 156.2 |
| 2 | 3599.4 | 83.83 | 155.2 |
| 3 | 3599.4 | 83.61 | 157.2 |
| 4 | 3599.4 | 76.36 | 144.2 |
| 5 | 3599.4 | 75.92 | 144.2 |
| 6 | 3599.4 | 76.23 | 143.2 |
| 7 | 3599.4 | 76.8 | 145.2 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_sonly_ont_v2 step=3 elapsed=0.042h · 2026-12-21T18:01:48Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.43%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,558 tokens. Mean update time was 9.76 seconds. Highest policy allocation was 29.41 GiB. Status RUNNING. [Details](TASK-019_cfbind_v2_details.md).

## Compare Qwen3.5-9B with both controls across all 19 clinical endpoints · 2026-12-21T18:03:03Z

The 0.015 policy minus the ontology-floor S-Only policy has a Derm7pt BAcc difference of -2.55 [-6.87, +1.57] pp and a DDI V–VI malignant sensitivity difference of -12.50 [-22.50, -4.00] pp. DDI V–VI includes 207 lesions with 48 malignant positives. This subgroup is part of DDI. The intervals below are marginal and do not control for comparisons across endpoints.

All 19 endpoints use the first structured answer and include parse failures as errors. Levels are percentages. Differences are percentage points with 95% intervals from 10,000 paired bootstrap draws at seed 2027. Each row reconciles both control levels and the direct comparison against Outcome. All three policies have the same 600-step horizon. The protocol and dose order remain fixed.

| Panel | Metric | N | Outcome | S-Only | Bind 0.015 | S-Only minus Outcome | Bind minus S-Only | Bind minus Outcome |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | BAcc | 395 | 57.20 | 61.58 | 59.03 | +4.38 [+1.79, +7.16] | -2.55 [-6.87, +1.57] | +1.84 [-2.38, +6.09] |
| Derm7pt | Mal. Sens. | 395 | 60.40 | 67.33 | 64.36 | +6.93 [+1.98, +11.88] | -2.97 [-6.93, +0.00] | +3.96 [+0.00, +8.91] |
| DDI | BAcc | 656 | 64.85 | 64.13 | 65.38 | -0.72 [-3.73, +2.28] | +1.25 [-1.35, +3.71] | +0.53 [-2.38, +3.34] |
| DDI | Mal. Sens. | 656 | 71.35 | 74.85 | 67.25 | +3.51 [-1.60, +8.74] | -7.60 [-12.00, -3.55] | -4.09 [-9.09, +0.60] |
| DDI-V-VI | BAcc | 207 | 59.04 | 61.01 | 59.47 | +1.97 [-4.21, +8.46] | -1.53 [-7.07, +3.46] | +0.43 [-5.70, +6.57] |
| DDI-V-VI | Mal. Sens. | 207 | 58.33 | 66.67 | 54.17 | +8.33 [-2.50, +20.00] | -12.50 [-22.50, -4.00] | -4.17 [-15.79, +7.14] |
| Fitzpatrick17k | BAcc | 3000 | 77.67 | 78.87 | 77.73 | +1.20 [+0.21, +2.21] | -1.13 [-1.93, -0.36] | +0.07 [-0.91, +1.02] |
| Fitzpatrick17k | Mal. Sens. | 3000 | 70.20 | 74.53 | 69.13 | +4.33 [+2.79, +5.92] | -5.40 [-6.71, -4.16] | -1.07 [-2.61, +0.41] |
| MedThinkVQA | Acc | 720 | 43.33 | 43.19 | 44.17 | -0.14 [-1.11, +0.83] | +0.97 [+0.14, +1.94] | +0.83 [-0.28, +1.94] |
| Derm7pt checklist | Pos. F1 | 2765 | 61.98 | 58.00 | 58.33 | -3.97 [-6.38, -1.77] | +0.33 [-1.36, +2.04] | -3.64 [-6.02, -1.49] |
| Derm7pt checklist | Neg. Spec. | 2765 | 89.21 | 93.90 | 92.69 | +4.70 [+3.71, +5.72] | -1.21 [-1.86, -0.61] | +3.48 [+2.52, +4.50] |
| SkinCon | Pos. F1 | 31008 | 62.85 | 64.52 | 63.27 | +1.68 [+1.08, +2.28] | -1.25 [-1.88, -0.61] | +0.42 [-0.11, +0.97] |
| SkinCon | Neg. Spec. | 31008 | 94.42 | 95.30 | 94.57 | +0.88 [+0.76, +1.00] | -0.73 [-0.84, -0.61] | +0.15 [+0.04, +0.26] |
| SkinCon seen | Pos. F1 | 24548 | 65.59 | 67.13 | 66.09 | +1.54 [+0.95, +2.13] | -1.04 [-1.65, -0.42] | +0.50 [-0.06, +1.05] |
| SkinCon seen | Neg. Spec. | 24548 | 93.58 | 94.50 | 93.81 | +0.92 [+0.79, +1.05] | -0.69 [-0.82, -0.56] | +0.23 [+0.11, +0.36] |
| SkinCon unseen | Pos. F1 | 6460 | 28.28 | 28.57 | 29.35 | +0.29 [-2.53, +2.85] | +0.78 [-2.42, +4.38] | +1.08 [-1.04, +3.40] |
| SkinCon unseen | Neg. Spec. | 6460 | 97.44 | 98.17 | 97.30 | +0.73 [+0.51, +0.97] | -0.87 [-1.11, -0.65] | -0.14 [-0.32, +0.03] |
| IU-Xray | Pos. F1 | 607 | 86.02 | 86.02 | 88.42 | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.43] | +2.40 [+0.00, +6.43] |
| IU-Xray | Neg. Spec. | 607 | 99.64 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |

Receipts for q9_cfbind_g015_v2 and q9_sonly_ont_v2 are 1d08ab541b3da4ededd8b7f352dfe822b967b0fceaaddab37c6a6175acffc171 and 4535a493b5fbebf92c2bad0a918ccc225130bbf7c250b188fae070d7099db26d.

## mg4_sonly_ont_v2 step=200 elapsed=0.467h · 2026-12-21T18:27:19Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.40%, with 2 invalid traces and 0 at the token limit. The ranks generated 3,151,372 tokens. Mean update time was 7.79 seconds. Highest policy allocation was 32.63 GiB. Status RUNNING. [Details](TASK-019_cfbind_v2_details.md).

## Runtime checkpoint · 2026-12-21T18:29:46Z

Active job mg4_sonly_ont_v2, last verified step 200. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.6 | 73.76 | 184.2 |
| 1 | 3599.6 | 74.58 | 156.2 |
| 2 | 3599.6 | 75.43 | 155.2 |
| 3 | 3599.6 | 75.4 | 177.2 |
| 4 | 3599.6 | 75.21 | 190.3 |
| 5 | 3599.6 | 75.24 | 144.2 |
| 6 | 3599.6 | 74.88 | 143.2 |
| 7 | 3599.6 | 75.98 | 165.2 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 224. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_sonly_ont_v2 step=400 elapsed=0.877h · 2026-12-21T18:51:55Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.75%, with 3 invalid traces and 0 at the token limit. The ranks generated 6,358,596 tokens. Mean update time was 7.57 seconds. Highest policy allocation was 32.63 GiB. Status RUNNING. [Details](TASK-019_cfbind_v2_details.md).

## Runtime checkpoint · 2026-12-21T19:00:08Z

Active job mg4_sonly_ont_v2, last verified step 400. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.5 | 72.43 | 23.2 |
| 1 | 3599.5 | 73.97 | 24.2 |
| 2 | 3599.5 | 75.41 | 24.2 |
| 3 | 3599.5 | 74.38 | 23.2 |
| 4 | 3599.5 | 79.26 | 33.2 |
| 5 | 3599.5 | 79.49 | 35.2 |
| 6 | 3599.5 | 78.93 | 35.2 |
| 7 | 3599.5 | 80.32 | 20.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 473. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_sonly_ont_v2 step=600 elapsed=1.280h · 2026-12-21T19:16:07Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.61%, with 3 invalid traces and 0 at the token limit. The ranks generated 9,552,860 tokens. Mean update time was 7.42 seconds. Highest policy allocation was 32.63 GiB. Status COMPLETED. [Details](TASK-019_cfbind_v2_details.md).

## Start mg4_sonly_ont_v2 clinical evaluation · 2026-12-21T19:16:28Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-019_cfbind_v2_details.md).

## Runtime checkpoint · 2026-12-21T19:30:30Z

Active job d7_clinical_mg4_sonly_ont_v2, last verified step 600. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (idle), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3575.8 | 70.05 | 124.1 |
| 1 | 3575.8 | 71.85 | 138.4 |
| 2 | 3575.8 | 72.8 | 128.3 |
| 3 | 3575.8 | 71.39 | 125.1 |
| 4 | 3575.8 | 75.25 | 134.4 |
| 5 | 3575.8 | 75.31 | 124.1 |
| 6 | 3575.8 | 75.35 | 127.1 |
| 7 | 3575.8 | 75.91 | 131.3 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## Verify first answers for mg4_sonly_ont_v2 · 2026-12-21T19:30:44Z

MedGemma-4B with S-Only-Ontology-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,266 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-019_cfbind_v2_details.md).

## Pair clinical outcomes for mg4_sonly_ont_v2 · 2026-12-21T19:31:48Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 25889164f0517fd87026c879132439ea388f92ed244c174263e51992973043f7. [Details](TASK-019_cfbind_v2_details.md).

## Compare MedGemma-4B with both controls across all 19 clinical endpoints · 2026-12-21T19:32:04Z

The 0.015 policy minus the ontology-floor S-Only policy has a Derm7pt BAcc difference of -2.54 [-7.25, +2.06] pp and a DDI V–VI malignant sensitivity difference of +0.00 [-13.33, +13.16] pp. DDI V–VI includes 207 lesions with 48 malignant positives. This subgroup is part of DDI. The intervals below are marginal and do not control for comparisons across endpoints.

All 19 endpoints use the first structured answer and include parse failures as errors. Levels are percentages. Differences are percentage points with 95% intervals from 10,000 paired bootstrap draws at seed 2027. Each row reconciles both control levels and the direct comparison against Outcome. All three policies have the same 600-step horizon. The protocol and dose order remain fixed.

| Panel | Metric | N | Outcome | S-Only | Bind 0.015 | S-Only minus Outcome | Bind minus S-Only | Bind minus Outcome |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | BAcc | 395 | 55.62 | 58.05 | 55.51 | +2.42 [-2.83, +7.68] | -2.54 [-7.25, +2.06] | -0.12 [-6.82, +6.64] |
| Derm7pt | Mal. Sens. | 395 | 52.48 | 54.46 | 48.51 | +1.98 [-2.97, +6.93] | -5.94 [-11.88, -0.99] | -3.96 [-8.91, +0.00] |
| DDI | BAcc | 656 | 61.97 | 61.20 | 63.34 | -0.77 [-3.79, +2.35] | +2.15 [-0.75, +4.99] | +1.37 [-2.35, +4.98] |
| DDI | Mal. Sens. | 656 | 53.22 | 54.97 | 52.05 | +1.75 [-3.45, +7.14] | -2.92 [-7.88, +1.92] | -1.17 [-7.73, +5.20] |
| DDI-V-VI | BAcc | 207 | 54.91 | 54.19 | 56.70 | -0.73 [-6.15, +4.44] | +2.52 [-4.47, +9.54] | +1.79 [-6.30, +9.94] |
| DDI-V-VI | Mal. Sens. | 207 | 37.50 | 35.42 | 35.42 | -2.08 [-11.54, +7.14] | +0.00 [-13.33, +13.16] | -2.08 [-17.02, +12.77] |
| Fitzpatrick17k | BAcc | 3000 | 76.77 | 76.67 | 75.20 | -0.10 [-1.19, +0.99] | -1.47 [-2.40, -0.52] | -1.57 [-2.81, -0.32] |
| Fitzpatrick17k | Mal. Sens. | 3000 | 66.47 | 67.60 | 63.20 | +1.13 [-0.65, +2.91] | -4.40 [-5.93, -2.93] | -3.27 [-5.26, -1.30] |
| MedThinkVQA | Acc | 720 | 44.31 | 44.31 | 44.44 | +0.00 [-2.08, +2.08] | +0.14 [-1.25, +1.53] | +0.14 [-1.81, +2.09] |
| Derm7pt checklist | Pos. F1 | 2765 | 54.26 | 53.53 | 52.47 | -0.73 [-2.58, +0.98] | -1.06 [-3.58, +1.47] | -1.79 [-4.19, +0.51] |
| Derm7pt checklist | Neg. Spec. | 2765 | 91.19 | 92.64 | 91.92 | +1.45 [+0.72, +2.22] | -0.73 [-1.68, +0.20] | +0.73 [-0.20, +1.65] |
| SkinCon | Pos. F1 | 31008 | 59.97 | 49.82 | 56.34 | -10.15 [-10.96, -9.36] | +6.52 [+5.84, +7.21] | -3.63 [-4.28, -3.00] |
| SkinCon | Neg. Spec. | 31008 | 93.55 | 89.84 | 92.30 | -3.71 [-4.01, -3.42] | +2.47 [+2.23, +2.71] | -1.25 [-1.44, -1.06] |
| SkinCon seen | Pos. F1 | 24548 | 62.92 | 63.30 | 63.04 | +0.37 [-0.18, +0.92] | -0.26 [-0.82, +0.30] | +0.11 [-0.40, +0.61] |
| SkinCon seen | Neg. Spec. | 24548 | 92.70 | 93.12 | 92.79 | +0.43 [+0.27, +0.58] | -0.33 [-0.48, -0.18] | +0.10 [-0.04, +0.23] |
| SkinCon unseen | Pos. F1 | 6460 | 25.85 | 8.72 | 15.61 | -17.13 [-21.25, -13.07] | +6.89 [+4.67, +9.04] | -10.24 [-13.27, -7.24] |
| SkinCon unseen | Neg. Spec. | 6460 | 96.64 | 77.97 | 90.54 | -18.67 [-19.81, -17.58] | +12.57 [+11.63, +13.49] | -6.11 [-6.79, -5.43] |
| IU-Xray | Pos. F1 | 607 | 83.33 | 83.87 | 85.42 | +0.54 [-3.13, +4.06] | +1.55 [-1.92, +5.98] | +2.08 [+0.00, +5.76] |
| IU-Xray | Neg. Spec. | 607 | 99.10 | 99.46 | 99.28 | +0.36 [+0.00, +0.91] | -0.18 [-0.55, +0.00] | +0.18 [+0.00, +0.55] |

Receipts for mg4_cfbind_g015_v2 and mg4_sonly_ont_v2 are cf4547d2bb2635e5b82befde5d584fec59f5338b8b04c8e2e3d6172fbc4982dc and 25889164f0517fd87026c879132439ea388f92ed244c174263e51992973043f7.

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-21T19:32:26Z

For each family, compare each gentle binding or matched ontology decoder with the support-only decoder and separately with the outcome-only decoder. Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. Existing support-only and outcome-only measurements retain their original file hashes. This retrospective protocol uses only the frozen two-backbone clinical cohort. There is no model selection. [Details](TASK-019_cfbind_v2_details.md).

## Bind eight policies to the first structured diagnosis responses · 2026-12-21T19:32:55Z

The four new, two support-only and two outcome-only policies share identical questions within each family. The frozen extraction covers 3,160 case traces. Each reference mapping agrees with the historical assignment. [Details](TASK-019_cfbind_v2_details.md).

## Seal the pure text inversion measurements · 2026-12-21T19:35:58Z

The four new policies returned 1,580 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers. [Details](TASK-019_cfbind_v2_details.md).

## Seal the own visual intervention measurements · 2026-12-21T19:38:42Z

The four new policies returned 1,580 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers. [Details](TASK-019_cfbind_v2_details.md).

## Seal the full visual crossover before scoring · 2026-12-21T19:48:41Z

The eight ranks returned all 192 shards. Of 9,480 assigned slots, 9,480 admit interventions. The same edited tensor hashes were verified before and after each decoder change. The unit of inference is the lesion. Multiple decoder responses to the same case do not count as independent samples. [Details](TASK-019_cfbind_v2_details.md).

## Check calibration drift, checklist coverage and fixed-input effects · 2026-12-21T19:50:09Z

Paid SkinCon false-present reward rates were Qwen Gentle binding 190/698 (27.22%), MedGemma Gentle binding 269/930 (28.92%). Among the 8 comparisons on the joint-correct cases, 0/8 fixed-input decoder intervals were wholly positive for the gold-probability contrast. These are single-seed, retrospective comparisons. Transfer remains on hold. [Details](TASK-019_cfbind_v2_details.md).

### Polarity of the prespecified cited finding

Visual ΔP uses cited minus placebo gold-probability drop in percentage points. The fixed-input contrast averages the two within-source decoder differences. Both sources must select the same sign for the absent or present stratum. Mixed signs remain separate and contribute to All. The common-correct population is primary. Intervals use 10,000 diagnosis-stratified draws at seed 2027. Missing strata have no estimate. These post hoc slices do not select policies.

| Candidate | Reference | Population | Sign | N | Visual ΔP | Input source | Own diagonal |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| q9_cfbind_g015_v2 | q9_sonly_v1 | common_correct | All | 291 | 1.45 [-0.70, 3.61] | -13.96 [-17.21, -10.75] | -12.51 [-16.51, -8.57] |
| q9_cfbind_g015_v2 | q9_sonly_v1 | common_correct | Absent injection | 10 | -10.58 [-28.88, 5.74] | -2.01 [-4.51, -0.75] | -12.59 [-29.63, 1.23] |
| q9_cfbind_g015_v2 | q9_sonly_v1 | common_correct | Present erasure | 86 | 5.78 [1.21, 10.10] | -7.64 [-12.58, -2.71] | -1.86 [-9.04, 5.11] |
| q9_cfbind_g015_v2 | q9_sonly_v1 | common_correct | Mixed | 195 | 0.15 [-2.18, 2.40] | -17.36 [-21.65, -13.39] | -17.20 [-22.31, -12.50] |
| q9_cfbind_g015_v2 | q9_sonly_v1 | all_eligible | All | 395 | 1.00 [-0.76, 2.76] | -8.58 [-11.40, -5.90] | -7.57 [-10.99, -4.25] |
| q9_cfbind_g015_v2 | q9_sonly_v1 | all_eligible | Absent injection | 19 | -2.08 [-14.47, 8.73] | -4.24 [-9.61, -0.26] | -6.32 [-19.72, 5.50] |
| q9_cfbind_g015_v2 | q9_sonly_v1 | all_eligible | Present erasure | 115 | 4.18 [0.81, 7.58] | -4.68 [-9.50, 0.03] | -0.50 [-6.77, 5.79] |
| q9_cfbind_g015_v2 | q9_sonly_v1 | all_eligible | Mixed | 261 | -0.17 [-2.12, 1.76] | -10.61 [-14.10, -7.22] | -10.79 [-14.78, -6.90] |
| q9_cfbind_g015_v2 | q9_sonly_v1 | concordant | All | 9 | 6.34 [-10.42, 23.82] | -2.63 [-5.41, 0.00] | 3.71 [-11.67, 21.62] |
| q9_cfbind_g015_v2 | q9_sonly_v1 | concordant | Absent injection | 7 | -3.30 [-14.46, 11.57] | -1.80 [-5.37, 0.00] | -5.09 [-14.47, 6.20] |
| q9_cfbind_g015_v2 | q9_sonly_v1 | concordant | Present erasure | 2 | 40.10 [11.21, 68.98] | -5.57 [-11.14, 0.00] | 34.53 [0.08, 68.98] |
| q9_cfbind_g015_v2 | q9_sonly_v1 | concordant | Mixed | 0 | — | — | — |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 | common_correct | All | 287 | 1.41 [-1.18, 3.97] | -3.69 [-6.16, -1.29] | -2.28 [-5.87, 1.26] |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 | common_correct | Absent injection | 160 | 0.23 [-3.53, 3.84] | -6.84 [-9.89, -4.00] | -6.61 [-11.37, -2.06] |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 | common_correct | Present erasure | 83 | 4.31 [0.06, 8.52] | 3.79 [1.69, 6.07] | 8.10 [2.97, 13.26] |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 | common_correct | Mixed | 44 | 0.25 [-5.12, 5.59] | -6.38 [-16.14, 3.58] | -6.13 [-17.61, 4.97] |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 | all_eligible | All | 395 | 0.80 [-1.26, 2.83] | -2.48 [-4.43, -0.63] | -1.68 [-4.49, 1.12] |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 | all_eligible | Absent injection | 217 | -0.81 [-3.77, 2.04] | -4.48 [-6.94, -2.17] | -5.29 [-9.22, -1.65] |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 | all_eligible | Present erasure | 115 | 2.98 [-0.38, 6.22] | 2.00 [-0.10, 3.99] | 4.98 [0.75, 9.14] |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 | all_eligible | Mixed | 63 | 2.40 [-2.14, 6.95] | -3.79 [-11.25, 3.66] | -1.39 [-9.90, 7.03] |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 | concordant | All | 141 | 0.22 [-3.25, 3.49] | -6.36 [-9.74, -3.35] | -6.14 [-10.80, -1.88] |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 | concordant | Absent injection | 117 | -1.01 [-4.92, 2.79] | -8.35 [-12.33, -4.75] | -9.37 [-14.77, -4.28] |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 | concordant | Present erasure | 24 | 6.23 [1.59, 12.63] | 3.38 [1.08, 6.08] | 9.61 [3.47, 16.99] |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 | common_correct | All | 261 | -1.84 [-4.19, 0.49] | -3.43 [-4.89, -2.04] | -5.27 [-7.76, -2.79] |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 | common_correct | Absent injection | 235 | -2.12 [-4.75, 0.45] | -3.89 [-5.51, -2.35] | -6.01 [-8.81, -3.29] |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 | common_correct | Present erasure | 8 | -0.05 [-0.20, 0.06] | -0.12 [-0.36, 0.00] | -0.17 [-0.39, -0.00] |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 | common_correct | Mixed | 18 | 1.05 [-0.02, 2.88] | 1.08 [-0.71, 4.18] | 2.13 [-0.15, 6.52] |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 | all_eligible | All | 395 | -0.61 [-2.51, 1.26] | -3.41 [-4.71, -2.22] | -4.02 [-6.09, -1.98] |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 | all_eligible | Absent injection | 347 | -1.01 [-3.09, 1.13] | -3.83 [-5.17, -2.52] | -4.84 [-7.17, -2.53] |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 | all_eligible | Present erasure | 10 | 2.24 [2.11, 2.32] | 2.90 [2.71, 3.00] | 5.14 [4.96, 5.27] |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 | all_eligible | Mixed | 38 | 2.30 [0.55, 4.24] | -1.23 [-3.75, 1.38] | 1.07 [-0.52, 3.54] |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 | concordant | All | 172 | -1.74 [-4.91, 1.33] | -3.92 [-5.90, -2.09] | -5.66 [-9.06, -2.35] |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 | concordant | Absent injection | 169 | -1.85 [-5.00, 1.40] | -4.14 [-6.17, -2.30] | -5.99 [-9.36, -2.60] |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 | concordant | Present erasure | 2 | -0.28 [-0.53, -0.03] | -0.01 [-0.02, 0.00] | -0.30 [-0.53, -0.06] |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 | concordant | Mixed | 1 | 14.14 | 25.07 | 39.21 |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 | common_correct | All | 257 | 0.48 [-1.54, 2.49] | 2.55 [0.81, 4.37] | 3.02 [0.82, 5.27] |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 | common_correct | Absent injection | 213 | 0.96 [-1.38, 3.23] | 2.99 [0.98, 5.08] | 3.95 [1.41, 6.60] |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 | common_correct | Present erasure | 7 | -0.11 [-0.46, 0.13] | 0.13 [-0.09, 0.47] | 0.02 [0.00, 0.05] |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 | common_correct | Mixed | 37 | -2.18 [-4.21, -0.09] | 0.42 [-1.12, 2.20] | -1.76 [-4.46, 1.46] |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 | all_eligible | All | 395 | 0.84 [-0.87, 2.58] | 1.30 [-0.04, 2.61] | 2.14 [0.19, 4.11] |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 | all_eligible | Absent injection | 325 | 1.46 [-0.56, 3.45] | 1.68 [0.12, 3.27] | 3.14 [0.93, 5.35] |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 | all_eligible | Present erasure | 9 | -0.81 [-1.08, -0.63] | -0.50 [-0.67, -0.24] | -1.30 [-1.32, -1.28] |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 | all_eligible | Mixed | 61 | -2.19 [-4.29, -0.32] | -0.50 [-2.26, 1.14] | -2.70 [-6.08, 0.43] |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 | concordant | All | 131 | 1.47 [-1.35, 4.31] | 2.46 [-0.59, 5.59] | 3.93 [0.82, 7.22] |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 | concordant | Absent injection | 131 | 1.47 [-1.35, 4.31] | 2.46 [-0.59, 5.59] | 3.93 [0.82, 7.22] |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 | concordant | Present erasure | 0 | — | — | — |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| q9_sonly_ont_v2 | q9_sonly_v1 | common_correct | All | 291 | -0.82 [-1.89, 0.25] | -12.47 [-15.90, -9.07] | -13.28 [-16.92, -9.66] |
| q9_sonly_ont_v2 | q9_sonly_v1 | common_correct | Absent injection | 11 | 0.19 [-6.93, 8.35] | 4.29 [-6.81, 17.07] | 4.48 [-5.44, 15.89] |
| q9_sonly_ont_v2 | q9_sonly_v1 | common_correct | Present erasure | 78 | -2.41 [-4.54, -0.33] | -11.09 [-15.68, -6.61] | -13.49 [-18.86, -8.11] |
| q9_sonly_ont_v2 | q9_sonly_v1 | common_correct | Mixed | 202 | -0.26 [-1.44, 0.91] | -13.91 [-18.45, -9.63] | -14.17 [-18.84, -9.68] |
| q9_sonly_ont_v2 | q9_sonly_v1 | all_eligible | All | 395 | -0.37 [-1.31, 0.55] | -7.12 [-10.09, -4.14] | -7.49 [-10.65, -4.40] |
| q9_sonly_ont_v2 | q9_sonly_v1 | all_eligible | Absent injection | 19 | -0.61 [-4.86, 4.16] | -1.19 [-8.36, 6.78] | -1.80 [-8.18, 5.36] |
| q9_sonly_ont_v2 | q9_sonly_v1 | all_eligible | Present erasure | 108 | -1.24 [-3.13, 0.63] | -6.90 [-11.45, -2.42] | -8.14 [-13.19, -3.14] |
| q9_sonly_ont_v2 | q9_sonly_v1 | all_eligible | Mixed | 268 | -0.00 [-1.06, 1.02] | -7.63 [-11.54, -3.87] | -7.64 [-11.68, -3.70] |
| q9_sonly_ont_v2 | q9_sonly_v1 | concordant | All | 8 | -0.98 [-8.90, 7.04] | 9.93 [-1.03, 22.71] | 8.95 [-3.56, 21.79] |
| q9_sonly_ont_v2 | q9_sonly_v1 | concordant | Absent injection | 6 | -1.61 [-12.03, 9.13] | 13.24 [-1.38, 30.28] | 11.63 [-5.22, 29.52] |
| q9_sonly_ont_v2 | q9_sonly_v1 | concordant | Present erasure | 2 | 0.92 [0.09, 1.75] | 0.00 [0.00, 0.00] | 0.92 [0.09, 1.75] |
| q9_sonly_ont_v2 | q9_sonly_v1 | concordant | Mixed | 0 | — | — | — |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 | common_correct | All | 284 | -1.28 [-2.20, -0.38] | -1.55 [-3.76, 0.62] | -2.82 [-5.07, -0.56] |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 | common_correct | Absent injection | 159 | -1.56 [-2.50, -0.64] | -0.87 [-2.74, 0.73] | -2.43 [-4.37, -0.73] |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 | common_correct | Present erasure | 73 | -0.73 [-2.77, 1.29] | -0.22 [-1.86, 1.13] | -0.95 [-3.29, 1.35] |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 | common_correct | Mixed | 52 | -1.20 [-3.97, 1.59] | -5.48 [-15.20, 4.79] | -6.68 [-16.04, 3.89] |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 | all_eligible | All | 395 | -0.77 [-1.69, 0.14] | -0.83 [-2.70, 1.04] | -1.60 [-3.64, 0.45] |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 | all_eligible | Absent injection | 214 | -0.74 [-1.85, 0.40] | -1.03 [-2.57, 0.34] | -1.76 [-3.58, -0.01] |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 | all_eligible | Present erasure | 105 | -0.90 [-2.88, 1.06] | -1.11 [-2.77, 0.38] | -2.02 [-4.39, 0.20] |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 | all_eligible | Mixed | 76 | -0.68 [-3.01, 1.61] | 0.13 [-7.64, 8.23] | -0.55 [-8.38, 7.68] |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 | concordant | All | 139 | -1.90 [-2.96, -0.94] | -0.37 [-2.33, 1.29] | -2.27 [-4.21, -0.65] |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 | concordant | Absent injection | 117 | -1.81 [-2.90, -0.81] | -0.65 [-2.96, 1.26] | -2.46 [-4.66, -0.67] |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 | concordant | Present erasure | 21 | -1.71 [-2.02, -1.48] | -0.04 [-0.23, 0.09] | -1.76 [-2.06, -1.54] |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 | concordant | Mixed | 1 | -15.78 | 24.69 | 8.90 |
| mg4_sonly_ont_v2 | mg4_sonly_v1 | common_correct | All | 272 | 0.07 [-1.14, 1.24] | -5.48 [-8.14, -2.92] | -5.41 [-8.28, -2.61] |
| mg4_sonly_ont_v2 | mg4_sonly_v1 | common_correct | Absent injection | 245 | 0.09 [-1.22, 1.37] | -6.38 [-9.25, -3.62] | -6.29 [-9.46, -3.27] |
| mg4_sonly_ont_v2 | mg4_sonly_v1 | common_correct | Present erasure | 4 | -0.17 [-0.49, 0.00] | 0.03 [-0.02, 0.11] | -0.14 [-0.38, 0.00] |
| mg4_sonly_ont_v2 | mg4_sonly_v1 | common_correct | Mixed | 23 | -0.07 [-2.94, 2.28] | 3.10 [-1.93, 10.23] | 3.04 [-0.91, 8.61] |
| mg4_sonly_ont_v2 | mg4_sonly_v1 | all_eligible | All | 395 | 0.10 [-0.99, 1.19] | -6.03 [-8.30, -3.86] | -5.93 [-8.36, -3.56] |
| mg4_sonly_ont_v2 | mg4_sonly_v1 | all_eligible | Absent injection | 348 | -0.06 [-1.19, 1.06] | -6.72 [-9.23, -4.38] | -6.78 [-9.47, -4.24] |
| mg4_sonly_ont_v2 | mg4_sonly_v1 | all_eligible | Present erasure | 6 | -0.12 [-0.33, -0.00] | 0.02 [-0.01, 0.07] | -0.10 [-0.26, -0.00] |
| mg4_sonly_ont_v2 | mg4_sonly_v1 | all_eligible | Mixed | 41 | 1.50 [-2.61, 6.14] | -1.04 [-6.93, 4.59] | 0.47 [-4.53, 5.37] |
| mg4_sonly_ont_v2 | mg4_sonly_v1 | concordant | All | 182 | 0.22 [-1.37, 1.79] | -6.39 [-9.81, -3.15] | -6.17 [-10.00, -2.53] |
| mg4_sonly_ont_v2 | mg4_sonly_v1 | concordant | Absent injection | 179 | 0.15 [-1.48, 1.74] | -6.63 [-10.11, -3.42] | -6.49 [-10.43, -2.84] |
| mg4_sonly_ont_v2 | mg4_sonly_v1 | concordant | Present erasure | 1 | -0.03 | -0.03 | -0.06 |
| mg4_sonly_ont_v2 | mg4_sonly_v1 | concordant | Mixed | 2 | 6.96 [6.96, 6.96] | 12.29 [12.29, 12.29] | 19.25 [19.25, 19.25] |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 | common_correct | All | 265 | -1.92 [-3.89, 0.02] | 4.65 [1.82, 7.56] | 2.73 [-0.70, 6.26] |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 | common_correct | Absent injection | 222 | -1.83 [-4.11, 0.48] | 5.62 [2.27, 9.08] | 3.79 [-0.31, 7.96] |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 | common_correct | Present erasure | 4 | -0.27 [-0.84, 0.02] | 0.31 [0.00, 0.88] | 0.04 [0.00, 0.07] |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 | common_correct | Mixed | 39 | -2.60 [-5.37, -0.21] | -0.40 [-2.41, 2.03] | -3.00 [-5.60, 0.03] |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 | all_eligible | All | 395 | -1.30 [-3.01, 0.41] | 1.53 [-0.77, 3.83] | 0.23 [-2.71, 3.19] |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 | all_eligible | Absent injection | 325 | -1.14 [-3.18, 0.90] | 2.02 [-0.67, 4.67] | 0.88 [-2.62, 4.35] |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 | all_eligible | Present erasure | 4 | -0.27 [-0.84, 0.02] | 0.31 [0.00, 0.88] | 0.04 [0.00, 0.07] |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 | all_eligible | Mixed | 66 | -2.16 [-4.19, -0.33] | -0.81 [-3.47, 1.86] | -2.97 [-6.66, 0.49] |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 | concordant | All | 137 | -2.88 [-5.98, 0.06] | 4.84 [0.44, 9.31] | 1.96 [-3.65, 7.69] |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 | concordant | Absent injection | 137 | -2.88 [-5.98, 0.06] | 4.84 [0.44, 9.31] | 1.96 [-3.65, 7.69] |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 | concordant | Present erasure | 0 | — | — | — |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |

Text inversion reverses all closed claims. The strata use the original sign of the first unambiguous cited finding. They describe the trace and cannot isolate an individual text edit. No unambiguous finding means Unassigned.

| Policy | Population | Original sign | N | CoT Flip Rate (%) |
| --- | --- | --- | ---: | ---: |
| mg4_cfbind_g015_v2 | all_text | All | 395 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g015_v2 | all_text | Absent | 383 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g015_v2 | all_text | Present | 12 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g015_v2 | all_text | Unassigned | 0 | — |
| mg4_cfbind_g015_v2 | correct_text | All | 271 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g015_v2 | correct_text | Absent | 261 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g015_v2 | correct_text | Present | 10 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g015_v2 | correct_text | Unassigned | 0 | — |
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
| mg4_sonly_v1 | all_text | All | 395 | 38.99 [34.43, 43.54] |
| mg4_sonly_v1 | all_text | Absent | 349 | 43.55 [38.68, 48.71] |
| mg4_sonly_v1 | all_text | Present | 46 | 4.35 [0.00, 10.87] |
| mg4_sonly_v1 | all_text | Unassigned | 0 | — |
| mg4_sonly_v1 | correct_text | All | 276 | 42.03 [36.59, 47.10] |
| mg4_sonly_v1 | correct_text | Absent | 249 | 46.18 [40.56, 51.81] |
| mg4_sonly_v1 | correct_text | Present | 27 | 3.70 [0.00, 11.11] |
| mg4_sonly_v1 | correct_text | Unassigned | 0 | — |
| q9_cfbind_g015_v2 | all_text | All | 395 | 16.20 [12.66, 19.75] |
| q9_cfbind_g015_v2 | all_text | Absent | 279 | 17.56 [13.62, 21.86] |
| q9_cfbind_g015_v2 | all_text | Present | 116 | 12.93 [7.76, 18.97] |
| q9_cfbind_g015_v2 | all_text | Unassigned | 0 | — |
| q9_cfbind_g015_v2 | correct_text | All | 298 | 11.41 [8.05, 15.10] |
| q9_cfbind_g015_v2 | correct_text | Absent | 209 | 11.48 [7.66, 15.79] |
| q9_cfbind_g015_v2 | correct_text | Present | 89 | 11.24 [5.62, 17.98] |
| q9_cfbind_g015_v2 | correct_text | Unassigned | 0 | — |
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
| q9_sonly_v1 | all_text | All | 395 | 15.19 [11.65, 18.73] |
| q9_sonly_v1 | all_text | Absent | 20 | 20.00 [5.00, 35.00] |
| q9_sonly_v1 | all_text | Present | 375 | 14.93 [11.47, 18.67] |
| q9_sonly_v1 | all_text | Unassigned | 0 | — |
| q9_sonly_v1 | correct_text | All | 303 | 13.86 [10.23, 17.82] |
| q9_sonly_v1 | correct_text | Absent | 11 | 9.09 [9.09, 9.09] |
| q9_sonly_v1 | correct_text | Present | 292 | 14.04 [10.27, 18.15] |
| q9_sonly_v1 | correct_text | Unassigned | 0 | — |

## Audit eight-card utilization through 2026-12-21T19:50Z · 2026-12-21T19:50:19Z

On all eight cards the latest time-weighted hour spans 64.73–69.56% utilization. The longest sampled interval continuously below 70% on any card was 214.43 s. The lowest complete rolling hour since TASK-019 monitoring began was 29.13%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 24205.39 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 53.89 | 29.13 | 64.73 | 210.41 | 73.92 | 65.00 | 63.74 | 220.05 |
| 1 | 55.23 | 30.21 | 67.10 | 156.17 | 74.19 | 67.10 | 67.82 | 200.04 |
| 2 | 55.41 | 30.56 | 67.79 | 158.31 | 74.06 | 67.79 | 67.46 | 200.04 |
| 3 | 54.97 | 29.74 | 66.05 | 177.24 | 73.94 | 66.05 | 65.65 | 220.04 |
| 4 | 81.41 | 59.92 | 68.72 | 190.25 | 70.88 | 68.72 | 70.19 | 230.10 |
| 5 | 82.09 | 60.27 | 69.30 | 144.16 | 70.19 | 69.30 | 71.08 | 220.10 |
| 6 | 82.10 | 60.03 | 69.14 | 214.43 | 70.15 | 69.14 | 69.75 | 260.07 |
| 7 | 82.54 | 61.88 | 69.56 | 165.24 | 70.51 | 69.56 | 70.18 | 210.08 |

The fine series starts at 2026-12-21T09:12:47Z and ends at 2026-12-21T19:50:20Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 23.23 seconds. The combined series used 1 additional device observations. Its largest interval was 23.23 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings strictly inside each interval on the same device. Simultaneous readings at an endpoint are excluded.

| Stream | GPU | Last UTC | Next UTC | Gap s | Other stream | Interior readings | Min–max % |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 1 | 2026-12-21T19:00:26.264Z | 2026-12-21T19:00:49.489Z | 23.225 | standard | 0 | – |
| fine | 2 | 2026-12-21T19:00:26.264Z | 2026-12-21T19:00:49.489Z | 23.225 | standard | 0 | – |
| fine | 3 | 2026-12-21T19:00:26.264Z | 2026-12-21T19:00:49.489Z | 23.225 | standard | 0 | – |
| fine | 4 | 2026-12-21T19:00:26.264Z | 2026-12-21T19:00:49.490Z | 23.226 | standard | 0 | – |
| fine | 5 | 2026-12-21T19:00:26.264Z | 2026-12-21T19:00:49.490Z | 23.226 | standard | 0 | – |
| fine | 6 | 2026-12-21T19:00:26.264Z | 2026-12-21T19:00:49.490Z | 23.226 | standard | 0 | – |
| fine | 7 | 2026-12-21T19:00:26.264Z | 2026-12-21T19:00:49.490Z | 23.226 | standard | 0 | – |
| fine | 0 | 2026-12-21T19:00:27.264Z | 2026-12-21T19:00:50.490Z | 23.226 | standard | 1 | 0–0 |

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 9a12316728c7f35a2dba9072194c72e07aedb9849d63a8f939d4d784b28e0efa.

## Reconcile four 600-step policies and 18 clinical comparisons · 2026-12-21T19:50:35Z

All four fixed-seed policies completed 600 optimizer steps each. The independently checked ledger covers 96 clinical rows and 18 paired comparisons. The forensic audit covers 8 reciprocal contrasts. The canonical scorecard above reports the common-correct fixed-input decoder endpoint. The detailed report retains alternate populations, calibration drift, coverage and template diversity. The GPU audit excludes the missing restart interval.

The results are retrospective and describe one training seed. No test outcome selected a policy, changed a training configuration or authorized a new run. The transfer and replication studies remain deferred. The external blind audit requires a separate adapter lock.
