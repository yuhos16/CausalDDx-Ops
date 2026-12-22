# TASK-020 · Bounded dose response and controlled evidence voting

## Unified Canonical Scorecard

### Four-point dose response

Every row uses seed 2027 and 600 updates. The zero dose is the ontology-floor support control. The 0.015 dose and the zero dose are frozen TASK-019 references. All endpoints are first structured answers in percent. Invalid answers count as errors. DDI V–VI is a subset of DDI. A dash means no verified estimate.

| Model | Policy | Derm7pt BAcc | Derm7pt Mal. Sens. | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B | λ=0.000 | 61.58 | 67.33 | 64.13 | 74.85 | 61.01 | 66.67 | 78.87 | 74.53 | 43.19 |
| Qwen3.5-9B | λ=0.015 | 59.03 | 64.36 | 65.38 | 67.25 | 59.47 | 54.17 | 77.73 | 69.13 | 44.17 |
| Qwen3.5-9B | λ=0.045 | 63.00 | 63.37 | 64.90 | 69.59 | 58.84 | 54.17 | 77.90 | 70.53 | 44.31 |
| Qwen3.5-9B | λ=0.090 | 50.89 | 52.48 | 64.71 | 65.50 | 58.65 | 50.00 | 76.27 | 64.47 | 43.06 |
| MedGemma-4B | λ=0.000 | 58.05 | 54.46 | 61.20 | 54.97 | 54.19 | 35.42 | 76.67 | 67.60 | 44.31 |
| MedGemma-4B | λ=0.002 | 55.69 | 49.50 | 64.60 | 61.99 | 56.27 | 39.58 | 76.87 | 69.20 | 43.33 |
| MedGemma-4B | λ=0.005 | 54.54 | 46.53 | 63.36 | 54.97 | 56.07 | 35.42 | 75.97 | 66.00 | 44.03 |
| MedGemma-4B | λ=0.015 | 55.51 | 48.51 | 63.34 | 52.05 | 56.70 | 35.42 | 75.20 | 63.20 | 44.44 |

| Model | Policy | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B | λ=0.000 | 58.00 | 93.90 | 64.52 | 95.30 | 67.13 | 94.50 | 28.57 | 98.17 | 86.02 | 99.64 |
| Qwen3.5-9B | λ=0.015 | 58.33 | 92.69 | 63.27 | 94.57 | 66.09 | 93.81 | 29.35 | 97.30 | 88.42 | 99.64 |
| Qwen3.5-9B | λ=0.045 | 59.85 | 92.35 | 62.08 | 94.11 | 64.98 | 93.35 | 28.97 | 96.83 | 88.42 | 99.64 |
| Qwen3.5-9B | λ=0.090 | 52.99 | 93.95 | 61.83 | 93.98 | 64.56 | 93.16 | 30.16 | 96.93 | 85.71 | 99.10 |
| MedGemma-4B | λ=0.000 | 53.53 | 92.64 | 49.82 | 89.84 | 63.30 | 93.12 | 8.72 | 77.97 | 83.87 | 99.46 |
| MedGemma-4B | λ=0.002 | 56.41 | 90.22 | 52.21 | 90.50 | 61.33 | 92.01 | 11.53 | 85.06 | 85.42 | 99.28 |
| MedGemma-4B | λ=0.005 | 53.08 | 92.30 | 58.93 | 93.31 | 62.87 | 92.84 | 22.87 | 94.99 | 83.87 | 99.46 |
| MedGemma-4B | λ=0.015 | 52.47 | 91.92 | 56.34 | 92.30 | 63.04 | 92.79 | 15.61 | 90.54 | 85.42 | 99.28 |

### Faithfulness and independent audit

FActScore and CoT Flip Rate are percentages. Visual ΔP is the fixed-input decoder contrast against the matched Outcome policy on jointly correct, eligible cases in percentage points with marginal 95% intervals. The two polarity columns require agreement on the sign. The All column also includes mixed signs. Eligible populations can differ by dose. No external reader flag substitutes for a blind clinical judgment.

| Model | Policy | FActScore | CoT Flip Rate | Visual ΔP All | Visual ΔP Absent Injection | Visual ΔP Present Erasure | Blind Win Rate | Clinical Score |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B | λ=0.000 | 80.47 | 49.87 | -1.28 [-2.20, -0.38] | -1.56 [-2.50, -0.64] | -0.73 [-2.77, 1.29] | — | — |
| Qwen3.5-9B | λ=0.015 | 79.07 | 16.20 | 1.41 [-1.18, 3.97] | 0.23 [-3.53, 3.84] | 4.31 [0.06, 8.52] | — | — |
| Qwen3.5-9B | λ=0.045 | 80.00 | 35.95 | 14.28 [12.04, 16.50] | 16.06 [13.15, 18.91] | 17.06 [12.25, 21.66] | — | — |
| Qwen3.5-9B | λ=0.090 | 81.60 | 0.00 | -0.62 [-2.44, 1.19] | -0.89 [-3.33, 1.48] | -1.20 [-6.03, 3.03] | — | — |
| MedGemma-4B | λ=0.000 | 84.89 | 35.70 | -1.92 [-3.89, 0.02] | -1.83 [-4.11, 0.48] | -0.27 [-0.84, 0.02] | — | — |
| MedGemma-4B | λ=0.002 | 82.69 | 0.00 | -1.45 [-3.26, 0.31] | -1.18 [-3.39, 1.02] | -2.07 [-5.46, 0.12] | — | — |
| MedGemma-4B | λ=0.005 | 82.99 | 0.00 | 0.46 [-1.47, 2.45] | 1.10 [-1.28, 3.38] | -0.24 [-0.70, 0.01] | — | — |
| MedGemma-4B | λ=0.015 | 83.29 | 0.00 | 0.48 [-1.54, 2.49] | 0.96 [-1.38, 3.23] | -0.11 [-0.46, 0.13] | — | — |

### Controlled CVC-TTS at K = 8

Each policy uses one bag of eight structured draws per case. Greedy reuses the registered structured first answer. Percentages retain all cases. Differences are percentage points with paired 95% intervals from 10,000 bootstrap draws. The visual vote uses each rollout’s own answer.

| Policy | Panel | Metric | Greedy | MV@8 | Support | Support + visual | Visual vs MV@8 | Visual vs greedy |
|---|---|---|---:|---:|---:|---:|---:|---:|
| q9_cfbind_g015_v2 | Derm7pt | BAcc | 59.03 | 60.28 | 59.69 | 58.84 | -1.45 [-4.65, +0.91] | -0.20 [-4.07, +3.66] |
| q9_cfbind_g015_v2 | Derm7pt | Mal. Sens. | 64.36 | 64.36 | 64.36 | 63.37 | -0.99 [-2.97, +0.00] | -0.99 [-3.99, +1.98] |
| q9_cfbind_g015_v2 | DDI | BAcc | 65.38 | 65.81 | 65.74 | 65.43 | -0.38 [-1.52, +0.68] | +0.05 [-1.97, +2.04] |
| q9_cfbind_g015_v2 | DDI | Mal. Sens. | 67.25 | 66.67 | 65.50 | 65.50 | -1.17 [-2.99, +0.00] | -1.75 [-5.29, +1.67] |
| q9_cfbind_g015_v2 | DDI-V-VI | BAcc | 59.47 | 58.02 | 57.61 | 57.92 | -0.10 [-2.94, +1.96] | -1.55 [-5.78, +1.98] |
| q9_cfbind_g015_v2 | DDI-V-VI | Mal. Sens. | 54.17 | 50.00 | 47.92 | 47.92 | -2.08 [-7.14, +0.00] | -6.25 [-14.04, +0.00] |
| q9_cfbind_g015_v2 | MedThinkVQA | Acc | 44.17 | 44.03 | 43.89 | 43.89 | -0.14 [-0.83, +0.42] | -0.28 [-1.39, +0.83] |
| q9_outcome_acl_v2 | Derm7pt | BAcc | 57.20 | 57.49 | 57.29 | 58.09 | +0.60 [-0.59, +2.30] | +0.89 [-0.59, +2.67] |
| q9_outcome_acl_v2 | Derm7pt | Mal. Sens. | 60.40 | 61.39 | 60.40 | 59.41 | -1.98 [-4.95, +0.00] | -0.99 [-4.95, +2.97] |
| q9_outcome_acl_v2 | DDI | BAcc | 64.85 | 65.31 | 66.00 | 65.72 | +0.41 [-0.94, +1.77] | +0.88 [-1.32, +3.08] |
| q9_outcome_acl_v2 | DDI | Mal. Sens. | 71.35 | 69.59 | 70.76 | 69.59 | +0.00 [-2.35, +2.30] | -1.75 [-5.59, +1.92] |
| q9_outcome_acl_v2 | DDI-V-VI | BAcc | 59.04 | 57.39 | 59.47 | 60.10 | +2.71 [+0.30, +6.10] | +1.06 [-4.46, +6.49] |
| q9_outcome_acl_v2 | DDI-V-VI | Mal. Sens. | 58.33 | 50.00 | 54.17 | 54.17 | +4.17 [+0.00, +10.64] | -4.17 [-14.58, +5.77] |
| q9_outcome_acl_v2 | MedThinkVQA | Acc | 43.33 | 43.47 | 43.75 | 43.61 | +0.14 [-0.42, +0.69] | +0.28 [-0.42, +1.11] |
| mg4_cfbind_g015_v2 | Derm7pt | BAcc | 55.51 | 55.38 | 56.52 | 56.52 | +1.14 [+0.00, +3.34] | +1.02 [-2.78, +4.96] |
| mg4_cfbind_g015_v2 | Derm7pt | Mal. Sens. | 48.51 | 49.50 | 49.50 | 49.50 | +0.00 [+0.00, +0.00] | +0.99 [-1.98, +4.95] |
| mg4_cfbind_g015_v2 | DDI | BAcc | 63.34 | 64.65 | 63.19 | 63.58 | -1.07 [-2.77, +0.54] | +0.24 [-2.63, +3.14] |
| mg4_cfbind_g015_v2 | DDI | Mal. Sens. | 52.05 | 53.22 | 50.29 | 50.88 | -2.34 [-5.62, +0.63] | -1.17 [-6.33, +3.93] |
| mg4_cfbind_g015_v2 | DDI-V-VI | BAcc | 56.70 | 59.63 | 56.19 | 56.51 | -3.12 [-7.12, +0.00] | -0.20 [-6.42, +5.75] |
| mg4_cfbind_g015_v2 | DDI-V-VI | Mal. Sens. | 35.42 | 37.50 | 31.25 | 31.25 | -6.25 [-14.00, +0.00] | -4.17 [-15.91, +7.14] |
| mg4_cfbind_g015_v2 | MedThinkVQA | Acc | 44.44 | 43.61 | 43.75 | 43.75 | +0.14 [-0.97, +1.25] | -0.69 [-2.22, +0.83] |
| mg4_outcome_acl_v2 | Derm7pt | BAcc | 55.62 | 57.06 | 57.13 | 55.88 | -1.17 [-3.66, +0.47] | +0.26 [-2.93, +3.64] |
| mg4_outcome_acl_v2 | Derm7pt | Mal. Sens. | 52.48 | 52.48 | 51.49 | 50.50 | -1.98 [-5.94, +1.98] | -1.98 [-5.94, +1.98] |
| mg4_outcome_acl_v2 | DDI | BAcc | 61.97 | 63.95 | 62.95 | 62.26 | -1.69 [-3.66, +0.19] | +0.29 [-2.22, +2.81] |
| mg4_outcome_acl_v2 | DDI | Mal. Sens. | 53.22 | 56.14 | 54.97 | 53.80 | -2.34 [-5.66, +0.62] | +0.58 [-3.57, +4.68] |
| mg4_outcome_acl_v2 | DDI-V-VI | BAcc | 54.91 | 57.63 | 56.27 | 55.74 | -1.89 [-5.47, +1.66] | +0.83 [-3.63, +5.73] |
| mg4_outcome_acl_v2 | DDI-V-VI | Mal. Sens. | 37.50 | 41.67 | 39.58 | 41.67 | +0.00 [-6.00, +6.00] | +4.17 [-3.71, +12.82] |
| mg4_outcome_acl_v2 | MedThinkVQA | Acc | 44.31 | 43.33 | 43.75 | 44.03 | +0.69 [-0.14, +1.67] | -0.28 [-1.67, +1.11] |

Support uses the mean calibrated value over distinct cited findings. Visual contrast adds twice the difference between the placebo and cited direct-answer probabilities. An absent pair contributes zero contrast. All-invalid bags are errors.

## Engineering log and audit appendix

## Training decision · 2026-12-21T19:51:10Z

MedGemma uses branch DOWN. The 0.015 policy produced 5 invalid traces of 153,600. It answered 118,461 training rollouts correctly against 120,751 for the ontology-floor control, a difference of -1.4909 percentage points. Its mean squared placebo drift was 0.712176772. The three inclusive limits are 20 invalid traces, a deficit no larger than 3,072 correct answers, and drift no greater than 0.25. These are unweighted means across all 600 training steps. No clinical result enters this decision.

Frozen decision SHA-256 f67ff44f45e10a0b931b4f1e834701ee0c89f48c4c29e14a9dbed21e6cbb6d6d. Training stream 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Code c7cb59d44573819576af8c6c373121d1217a4777. Both backbones retain zero scalar flip weight, the 0.25 ontology floor and their strict frozen support recipes. Each new policy has four registered clinical contrasts. Part D uses only the two fixed 0.015 policies and their Outcome references. No test labels enter the prediction rule.

## Verify four matched streams and the bounded pair loss · 2026-12-21T19:52:06Z

All four policies use the fixed 600-step prompt stream and seed 2027. The signed decision selects branch DOWN. The registered weights are {'q9_cfbind_g045_v2': 0.045, 'mg4_cfbind_g005_v2': 0.005, 'q9_cfbind_g090_v2': 0.09, 'mg4_cfbind_g002_v2': 0.002}. All scalar flip weights are zero. [Details](TASK-020_details.md).

## Start q9_cfbind_g045_v2 · 2026-12-21T19:52:25Z

The 70-hour guard registered q9_cfbind_g045_v2 at 2026-12-21T19:52:23.493496+00:00 with registered training source c7cb59d44573819576af8c6c373121d1217a4777. The launch revision is c7cb59d44573819576af8c6c373121d1217a4777. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.045. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f. [Details](TASK-020_details.md).

## q9_cfbind_g045_v2 step=3 elapsed=0.054h · 2026-12-21T19:56:25Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.12%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,384 tokens. Mean update time was 18.95 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING. [Details](TASK-020_details.md).

## Verify the six archived control mappings before the visual crossover · 2026-12-21T20:00:19Z

A local dictionary in the comparison script shadowed the control loader. The defect would have interrupted Part C before assignment. Revision 64e6b00262fd224d7fa7fe828ba582832288e7b9 renames the loader and adds a regression test that rejects changed mappings. Before the fix was promoted, the candidate replayed 2,370 structured first answers, 4,740 text and visual intervention records, and 96 archived shards across the six registered controls. The ACL regression suite passed 1,878 tests. Each historical configuration passed 1,877 tests with one skip.

The training and clinical file digests match the original design. No training process was interrupted, no dose or scoring choice changed, and the four-way blind TTS protocol remains locked. Replay receipt 4a7f230b5a540e11a72c97c6a95ffe507df453b598b753c18b5c7d3c53032eac. Both guarded CPU checks completed.

## Runtime checkpoint · 2026-12-21T20:00:54Z

Active job q9_cfbind_g045_v2, last verified step 3. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.2 | 59.86 | 124.1 |
| 1 | 3599.2 | 61.61 | 138.4 |
| 2 | 3599.2 | 61.9 | 141.2 |
| 3 | 3599.2 | 61.03 | 137.2 |
| 4 | 3599.2 | 66.27 | 134.4 |
| 5 | 3599.2 | 66.49 | 124.1 |
| 6 | 3599.2 | 66.59 | 127.1 |
| 7 | 3599.2 | 66.81 | 131.3 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 23. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_g045_v2 step=114 elapsed=0.526h · 2026-12-21T20:24:37Z

Verified 114 optimizer updates and 29,184 sampled responses. Mean training accuracy was 79.12%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,732,695 tokens. Mean update time was 15.41 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-21T20:31:16Z

Active job q9_cfbind_g045_v2, last verified step 114. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.6 | 51.39 | 104.2 |
| 1 | 3599.6 | 52.87 | 137.2 |
| 2 | 3599.6 | 52.43 | 141.2 |
| 3 | 3599.6 | 52.32 | 137.2 |
| 4 | 3599.6 | 79.17 | 72.9 |
| 5 | 3599.6 | 79.89 | 101.1 |
| 6 | 3599.6 | 79.61 | 106.1 |
| 7 | 3599.6 | 80.39 | 102.1 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 141. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_g045_v2 step=200 elapsed=0.890h · 2026-12-21T20:46:30Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 79.62%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,050,306 tokens. Mean update time was 15.33 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-21T21:01:43Z

Active job q9_cfbind_g045_v2, last verified step 200. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.1 | 48.48 | 10.0 |
| 1 | 3599.1 | 49.67 | 10.0 |
| 2 | 3599.1 | 49.22 | 10.0 |
| 3 | 3599.1 | 48.78 | 10.1 |
| 4 | 3599.1 | 95.51 | 2.0 |
| 5 | 3599.1 | 96.16 | 3.0 |
| 6 | 3599.1 | 95.92 | 2.0 |
| 7 | 3599.1 | 96.49 | 2.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 261. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_g045_v2 step=312 elapsed=1.366h · 2026-12-21T21:15:03Z

Verified 312 optimizer updates and 79,872 sampled responses. Mean training accuracy was 80.04%, with 3 invalid traces and 0 at the token limit. The ranks generated 4,783,986 tokens. Mean update time was 15.31 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-21T21:32:06Z

Active job q9_cfbind_g045_v2, last verified step 312. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.7 | 47.71 | 10.0 |
| 1 | 3599.7 | 48.84 | 10.0 |
| 2 | 3599.7 | 49.09 | 10.0 |
| 3 | 3599.7 | 48.38 | 10.1 |
| 4 | 3599.7 | 95.68 | 2.0 |
| 5 | 3599.7 | 96.15 | 2.0 |
| 6 | 3599.7 | 96.06 | 2.0 |
| 7 | 3599.7 | 96.29 | 2.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 381. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_g045_v2 step=400 elapsed=1.737h · 2026-12-21T21:37:19Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 80.47%, with 5 invalid traces and 0 at the token limit. The ranks generated 6,146,431 tokens. Mean update time was 15.27 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-21T22:02:29Z

Active job q9_cfbind_g045_v2, last verified step 400. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.5 | 47.09 | 11.0 |
| 1 | 3599.5 | 48.17 | 10.0 |
| 2 | 3599.5 | 48.46 | 10.1 |
| 3 | 3599.5 | 48.22 | 10.1 |
| 4 | 3599.5 | 95.56 | 2.0 |
| 5 | 3599.5 | 96.08 | 2.0 |
| 6 | 3599.5 | 96.04 | 2.0 |
| 7 | 3599.5 | 96.11 | 2.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 502. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_g045_v2 step=514 elapsed=2.212h · 2026-12-21T22:05:57Z

Verified 514 optimizer updates and 131,584 sampled responses. Mean training accuracy was 80.81%, with 6 invalid traces and 0 at the token limit. The ranks generated 7,896,064 tokens. Mean update time was 15.21 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING. [Details](TASK-020_details.md).

## q9_cfbind_g045_v2 step=600 elapsed=2.570h · 2026-12-21T22:27:28Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 81.10%, with 6 invalid traces and 0 at the token limit. The ranks generated 9,210,753 tokens. Mean update time was 15.18 seconds. Highest policy allocation was 42.60 GiB. Status COMPLETED. [Details](TASK-020_details.md).

## Start q9_cfbind_g045_v2 clinical evaluation · 2026-12-21T22:27:49Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-21T22:32:51Z

Active job d7_clinical_q9_cfbind_g045_v2, last verified step 600. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.2 | 47.44 | 148.2 |
| 1 | 3599.2 | 48.46 | 157.2 |
| 2 | 3599.2 | 48.41 | 183.6 |
| 3 | 3599.2 | 48.21 | 150.2 |
| 4 | 3599.2 | 91.1 | 157.2 |
| 5 | 3599.2 | 91.82 | 156.2 |
| 6 | 3599.2 | 91.73 | 154.2 |
| 7 | 3599.2 | 91.92 | 162.6 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## Verify first answers for q9_cfbind_g045_v2 · 2026-12-21T22:41:15Z

Qwen3.5-9B with CausalDDx-Bounded-045-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,202 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-020_details.md).

## Start mg4_cfbind_g005_v2 · 2026-12-21T22:41:39Z

The 70-hour guard registered mg4_cfbind_g005_v2 at 2026-12-21T22:41:36.840546+00:00 with registered training source c7cb59d44573819576af8c6c373121d1217a4777. The launch revision is 64e6b00262fd224d7fa7fe828ba582832288e7b9. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.005. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d. [Details](TASK-020_details.md).

## Pair clinical outcomes for q9_cfbind_g045_v2 · 2026-12-21T22:42:15Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 ac531ad1586b48fb63bf380bcd309214eab57213dd91500a75d840d37d927ca1. [Details](TASK-020_details.md).

## mg4_cfbind_g005_v2 step=3 elapsed=0.067h · 2026-12-21T22:46:32Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.17%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,593 tokens. Mean update time was 19.87 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-21T23:03:12Z

Active job mg4_cfbind_g005_v2, last verified step 3. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3600.0 | 46.39 | 162.2 |
| 1 | 3600.0 | 47.32 | 163.2 |
| 2 | 3600.0 | 47.28 | 183.6 |
| 3 | 3600.0 | 46.8 | 163.2 |
| 4 | 3600.0 | 83.27 | 210.3 |
| 5 | 3600.0 | 83.92 | 156.2 |
| 6 | 3600.0 | 83.54 | 188.3 |
| 7 | 3600.0 | 83.89 | 162.6 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 61. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_g005_v2 step=100 elapsed=0.545h · 2026-12-21T23:15:15Z

Verified 100 optimizer updates and 25,600 sampled responses. Mean training accuracy was 75.18%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,566,168 tokens. Mean update time was 17.77 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-21T23:33:34Z

Active job mg4_cfbind_g005_v2, last verified step 100. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.5 | 37.25 | 162.2 |
| 1 | 3599.5 | 38.42 | 163.2 |
| 2 | 3599.5 | 38.35 | 162.2 |
| 3 | 3599.5 | 38.15 | 163.2 |
| 4 | 3599.5 | 85.12 | 210.3 |
| 5 | 3599.5 | 86.71 | 131.2 |
| 6 | 3599.5 | 85.96 | 188.3 |
| 7 | 3599.5 | 86.22 | 131.2 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 164. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_g005_v2 step=197 elapsed=1.020h · 2026-12-21T23:43:46Z

Verified 197 optimizer updates and 50,432 sampled responses. Mean training accuracy was 76.23%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,105,777 tokens. Mean update time was 17.68 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-020_details.md).

## mg4_cfbind_g005_v2 step=200 elapsed=1.036h · 2026-12-21T23:44:39Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.26%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,153,886 tokens. Mean update time was 17.69 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-22T00:04:02Z

Active job mg4_cfbind_g005_v2, last verified step 200. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.7 | 31.2 | 16.1 |
| 1 | 3599.7 | 32.01 | 16.0 |
| 2 | 3599.7 | 32.26 | 17.0 |
| 3 | 3599.7 | 32.06 | 17.0 |
| 4 | 3599.7 | 91.1 | 4.0 |
| 5 | 3599.7 | 92.68 | 4.0 |
| 6 | 3599.7 | 92.2 | 4.0 |
| 7 | 3599.7 | 92.3 | 4.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 267. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_g005_v2 step=297 elapsed=1.512h · 2026-12-22T00:13:15Z

Verified 297 optimizer updates and 76,032 sampled responses. Mean training accuracy was 76.95%, with 9 invalid traces and 0 at the token limit. The ranks generated 4,726,972 tokens. Mean update time was 17.67 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-22T00:34:24Z

Active job mg4_cfbind_g005_v2, last verified step 297. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.2 | 31.3 | 16.1 |
| 1 | 3599.2 | 32.06 | 16.0 |
| 2 | 3599.2 | 31.95 | 17.0 |
| 3 | 3599.2 | 31.53 | 15.1 |
| 4 | 3599.2 | 91.39 | 5.0 |
| 5 | 3599.2 | 92.25 | 4.0 |
| 6 | 3599.2 | 91.79 | 3.1 |
| 7 | 3599.2 | 91.72 | 4.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 372. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_g005_v2 step=396 elapsed=1.989h · 2026-12-22T00:41:56Z

Verified 396 optimizer updates and 101,376 sampled responses. Mean training accuracy was 77.51%, with 9 invalid traces and 0 at the token limit. The ranks generated 6,313,543 tokens. Mean update time was 17.59 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-020_details.md).

## mg4_cfbind_g005_v2 step=400 elapsed=2.010h · 2026-12-22T00:43:05Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.57%, with 9 invalid traces and 0 at the token limit. The ranks generated 6,377,988 tokens. Mean update time was 17.59 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-22T01:04:45Z

Active job mg4_cfbind_g005_v2, last verified step 400. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.7 | 30.62 | 16.0 |
| 1 | 3599.7 | 31.53 | 16.0 |
| 2 | 3599.7 | 31.48 | 15.0 |
| 3 | 3599.7 | 31.0 | 16.0 |
| 4 | 3599.7 | 90.57 | 5.0 |
| 5 | 3599.7 | 92.16 | 5.0 |
| 6 | 3599.7 | 91.94 | 4.0 |
| 7 | 3599.7 | 91.41 | 3.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 476. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_g005_v2 step=498 elapsed=2.483h · 2026-12-22T01:11:34Z

Verified 498 optimizer updates and 127,488 sampled responses. Mean training accuracy was 77.86%, with 9 invalid traces and 0 at the token limit. The ranks generated 7,938,944 tokens. Mean update time was 17.54 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-22T01:35:07Z

Active job mg4_cfbind_g005_v2, last verified step 498. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.0 | 30.45 | 17.0 |
| 1 | 3599.0 | 31.14 | 16.0 |
| 2 | 3599.0 | 31.56 | 16.0 |
| 3 | 3599.0 | 30.8 | 16.0 |
| 4 | 3599.0 | 90.16 | 4.0 |
| 5 | 3599.0 | 92.11 | 5.0 |
| 6 | 3599.0 | 92.16 | 4.0 |
| 7 | 3599.0 | 91.7 | 4.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 581. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_g005_v2 step=596 elapsed=2.956h · 2026-12-22T01:39:57Z

Verified 596 optimizer updates and 152,576 sampled responses. Mean training accuracy was 78.24%, with 9 invalid traces and 0 at the token limit. The ranks generated 9,496,680 tokens. Mean update time was 17.51 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-020_details.md).

## mg4_cfbind_g005_v2 step=600 elapsed=2.976h · 2026-12-22T01:41:08Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.25%, with 9 invalid traces and 0 at the token limit. The ranks generated 9,560,238 tokens. Mean update time was 17.51 seconds. Highest policy allocation was 32.65 GiB. Status COMPLETED. [Details](TASK-020_details.md).

## Start mg4_cfbind_g005_v2 clinical evaluation · 2026-12-22T01:41:27Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-020_details.md).

## Verify first answers for mg4_cfbind_g005_v2 · 2026-12-22T01:55:03Z

MedGemma-4B with CausalDDx-Bounded-005-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 234 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-020_details.md).

## Start q9_cfbind_g090_v2 · 2026-12-22T01:55:27Z

The 70-hour guard registered q9_cfbind_g090_v2 at 2026-12-22T01:55:25.246120+00:00 with registered training source c7cb59d44573819576af8c6c373121d1217a4777. The launch revision is 64e6b00262fd224d7fa7fe828ba582832288e7b9. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.09. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f. [Details](TASK-020_details.md).

## Pair clinical outcomes for mg4_cfbind_g005_v2 · 2026-12-22T01:56:03Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 7e8d4762dbddb83a94fc8b12b6307ba970f391c7709591909ca290df6b613fa6. [Details](TASK-020_details.md).

## q9_cfbind_g090_v2 step=3 elapsed=0.073h · 2026-12-22T02:00:32Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.25%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,467 tokens. Mean update time was 18.37 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-22T02:05:31Z

Active job q9_cfbind_g090_v2, last verified step 3. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.7 | 38.18 | 240.4 |
| 1 | 3599.7 | 38.85 | 276.4 |
| 2 | 3599.7 | 39.43 | 251.3 |
| 3 | 3599.7 | 38.49 | 262.4 |
| 4 | 3599.7 | 77.2 | 233.4 |
| 5 | 3599.7 | 78.5 | 224.4 |
| 6 | 3599.7 | 78.82 | 224.4 |
| 7 | 3599.7 | 78.66 | 213.3 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 24. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_g090_v2 step=115 elapsed=0.548h · 2026-12-22T02:29:01Z

Verified 115 optimizer updates and 29,440 sampled responses. Mean training accuracy was 78.47%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,745,240 tokens. Mean update time was 15.36 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-22T02:35:53Z

Active job q9_cfbind_g090_v2, last verified step 115. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3600.0 | 47.56 | 240.4 |
| 1 | 3600.0 | 48.51 | 276.4 |
| 2 | 3600.0 | 48.58 | 251.3 |
| 3 | 3600.0 | 47.76 | 262.4 |
| 4 | 3600.0 | 79.58 | 233.4 |
| 5 | 3600.0 | 80.72 | 224.4 |
| 6 | 3600.0 | 80.93 | 224.4 |
| 7 | 3600.0 | 80.99 | 213.3 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 143. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_g090_v2 step=200 elapsed=0.909h · 2026-12-22T02:50:42Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 78.95%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,042,765 tokens. Mean update time was 15.32 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-22T03:06:15Z

Active job q9_cfbind_g090_v2, last verified step 200. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.1 | 48.82 | 11.0 |
| 1 | 3599.1 | 49.84 | 11.0 |
| 2 | 3599.1 | 49.36 | 10.1 |
| 3 | 3599.1 | 48.64 | 10.1 |
| 4 | 3599.1 | 95.11 | 2.0 |
| 5 | 3599.1 | 96.38 | 2.0 |
| 6 | 3599.1 | 96.22 | 2.0 |
| 7 | 3599.1 | 96.35 | 1.2 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 262. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_g090_v2 step=312 elapsed=1.385h · 2026-12-22T03:19:18Z

Verified 312 optimizer updates and 79,872 sampled responses. Mean training accuracy was 79.53%, with 3 invalid traces and 0 at the token limit. The ranks generated 4,768,981 tokens. Mean update time was 15.31 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-22T03:36:38Z

Active job q9_cfbind_g090_v2, last verified step 312. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.9 | 48.38 | 11.0 |
| 1 | 3599.9 | 49.42 | 11.0 |
| 2 | 3599.9 | 49.23 | 10.0 |
| 3 | 3599.9 | 49.01 | 11.0 |
| 4 | 3599.9 | 94.98 | 2.1 |
| 5 | 3599.9 | 96.23 | 2.0 |
| 6 | 3599.9 | 96.3 | 2.0 |
| 7 | 3599.9 | 96.3 | 2.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 384. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_g090_v2 step=400 elapsed=1.744h · 2026-12-22T03:40:49Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 79.07%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,126,600 tokens. Mean update time was 15.17 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING. [Details](TASK-020_details.md).

## FEEDBACK/025 received and TASK-021 queued · 2026-12-22T03:59:47Z

TASK-020 continues through Part D with its original settings. Subject to updated guidance, the next study tests whether conditioning the binding loss on the exact observation prefix restores sensitivity to edits. The previous results motivate this hypothesis but do not establish the mechanism. The second MedGemma dose depends exclusively on signed training counts and placebo drift. All clinical outcomes remain sealed for decisions. A2 requires explicit authorization and both adapter locks. Cross-department inference and additional seeds remain on hold.

## Runtime checkpoint · 2026-12-22T04:06:59Z

Active job q9_cfbind_g090_v2, last verified step 400. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.8 | 48.51 | 11.0 |
| 1 | 3599.8 | 49.78 | 10.0 |
| 2 | 3599.8 | 49.58 | 11.0 |
| 3 | 3599.8 | 49.71 | 11.0 |
| 4 | 3599.8 | 95.16 | 2.1 |
| 5 | 3599.8 | 96.25 | 2.0 |
| 6 | 3599.8 | 96.43 | 1.1 |
| 7 | 3599.8 | 96.13 | 2.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 510. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_g090_v2 step=517 elapsed=2.217h · 2026-12-22T04:09:12Z

Verified 517 optimizer updates and 132,352 sampled responses. Mean training accuracy was 78.76%, with 7 invalid traces and 0 at the token limit. The ranks generated 7,918,534 tokens. Mean update time was 15.02 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING. [Details](TASK-020_details.md).

## Check the queued observation-prefix implementation on CPU · 2026-12-22T04:12:12Z

The signed queue keeps TASK-020 active until the end of Part D. The local TASK-021 candidate ce13840b9536e687193fd34367405a42f9535389 passed 1,899 ACL tests. Three historical configurations each passed 1,898 tests with one skip. All 32 focused tests passed. Each admissible second dose separately passed 21 observation and graph checks.

A CPU replay covered 3,840 training rollouts with 6,429 extracted observations. Each constructed context retained its original sampled prefix through the final closed observation and masked everything through the answer opener. Negative tests include leaked ddx, differential and answer tags, mismatched evidence and token boundaries, and a one-bit change to each receipt statistic. Both branches reproduced six historical mappings, 2,370 first answers and 4,740 intervention records in 96 shards per replay.

The candidate remains separate from the live run. Promotion is conditional on complete signed TASK-020 receipts, another controller sync, unchanged study instructions and a fresh CPU regression. No TASK-021 GPU launch or external blind judgment has occurred.

## q9_cfbind_g090_v2 step=600 elapsed=2.567h · 2026-12-22T04:30:12Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 79.09%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,193,690 tokens. Mean update time was 15.04 seconds. Highest policy allocation was 42.60 GiB. Status COMPLETED. [Details](TASK-020_details.md).

## Start q9_cfbind_g090_v2 clinical evaluation · 2026-12-22T04:30:31Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-22T04:37:24Z

Active job d7_clinical_q9_cfbind_g090_v2, last verified step 600. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.1 | 50.32 | 172.4 |
| 1 | 3599.1 | 51.21 | 148.2 |
| 2 | 3599.1 | 51.22 | 144.1 |
| 3 | 3599.1 | 50.57 | 173.4 |
| 4 | 3599.1 | 90.97 | 145.1 |
| 5 | 3599.1 | 92.28 | 155.4 |
| 6 | 3599.1 | 92.33 | 146.2 |
| 7 | 3599.1 | 92.34 | 144.1 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## Verify first answers for q9_cfbind_g090_v2 · 2026-12-22T04:43:46Z

Qwen3.5-9B with CausalDDx-Bounded-090-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,087 invalid responses and the structured prompt yielded 9. The structured first-answer invalid rate reached 1% on Derm7pt. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-020_details.md).

## Start mg4_cfbind_g002_v2 · 2026-12-22T04:44:10Z

The 70-hour guard registered mg4_cfbind_g002_v2 at 2026-12-22T04:44:08.741248+00:00 with registered training source c7cb59d44573819576af8c6c373121d1217a4777. The launch revision is 64e6b00262fd224d7fa7fe828ba582832288e7b9. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.002. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d. [Details](TASK-020_details.md).

## Pair clinical outcomes for q9_cfbind_g090_v2 · 2026-12-22T04:44:46Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 d4983f7386bbcc0aeb17c3bae5928a5866eb6a1dee8eab3b29ab017c44bcc55e. [Details](TASK-020_details.md).

## mg4_cfbind_g002_v2 step=3 elapsed=0.050h · 2026-12-22T04:48:01Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.04%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,594 tokens. Mean update time was 20.16 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-22T05:07:46Z

Active job mg4_cfbind_g002_v2, last verified step 3. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.4 | 46.34 | 172.4 |
| 1 | 3599.4 | 46.95 | 148.2 |
| 2 | 3599.4 | 47.19 | 144.1 |
| 3 | 3599.4 | 46.69 | 173.4 |
| 4 | 3599.4 | 83.99 | 147.1 |
| 5 | 3599.4 | 85.96 | 155.4 |
| 6 | 3599.4 | 85.16 | 147.1 |
| 7 | 3599.4 | 85.38 | 144.1 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 72. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_g002_v2 step=100 elapsed=0.527h · 2026-12-22T05:16:40Z

Verified 100 optimizer updates and 25,600 sampled responses. Mean training accuracy was 75.32%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,567,476 tokens. Mean update time was 17.74 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-22T05:38:08Z

Active job mg4_cfbind_g002_v2, last verified step 100. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.9 | 35.66 | 101.1 |
| 1 | 3599.9 | 36.5 | 139.1 |
| 2 | 3599.9 | 36.71 | 101.1 |
| 3 | 3599.9 | 36.87 | 160.2 |
| 4 | 3599.9 | 86.34 | 147.1 |
| 5 | 3599.9 | 87.68 | 97.1 |
| 6 | 3599.9 | 87.32 | 147.1 |
| 7 | 3599.9 | 87.05 | 101.1 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 175. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_g002_v2 step=198 elapsed=1.005h · 2026-12-22T05:45:22Z

Verified 198 optimizer updates and 50,688 sampled responses. Mean training accuracy was 76.33%, with 2 invalid traces and 0 at the token limit. The ranks generated 3,125,999 tokens. Mean update time was 17.63 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-020_details.md).

## mg4_cfbind_g002_v2 step=200 elapsed=1.015h · 2026-12-22T05:46:05Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.39%, with 2 invalid traces and 0 at the token limit. The ranks generated 3,157,892 tokens. Mean update time was 17.63 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-22T06:08:30Z

Active job mg4_cfbind_g002_v2, last verified step 200. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3600.0 | 31.47 | 16.0 |
| 1 | 3600.0 | 32.37 | 15.0 |
| 2 | 3600.0 | 32.6 | 17.0 |
| 3 | 3600.0 | 32.52 | 16.0 |
| 4 | 3600.0 | 91.27 | 6.0 |
| 5 | 3600.0 | 91.91 | 4.0 |
| 6 | 3600.0 | 92.21 | 5.0 |
| 7 | 3600.0 | 92.05 | 4.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 278. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_g002_v2 step=298 elapsed=1.493h · 2026-12-22T06:14:37Z

Verified 298 optimizer updates and 76,288 sampled responses. Mean training accuracy was 77.14%, with 3 invalid traces and 0 at the token limit. The ranks generated 4,752,133 tokens. Mean update time was 17.59 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-22T06:38:51Z

Active job mg4_cfbind_g002_v2, last verified step 298. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.3 | 30.92 | 16.0 |
| 1 | 3599.3 | 32.24 | 15.0 |
| 2 | 3599.3 | 32.06 | 17.0 |
| 3 | 3599.3 | 31.99 | 16.0 |
| 4 | 3599.3 | 90.84 | 6.0 |
| 5 | 3599.3 | 92.14 | 4.0 |
| 6 | 3599.3 | 92.11 | 4.0 |
| 7 | 3599.3 | 92.12 | 3.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 383. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_g002_v2 step=397 elapsed=1.970h · 2026-12-22T06:43:18Z

Verified 397 optimizer updates and 101,632 sampled responses. Mean training accuracy was 77.71%, with 3 invalid traces and 0 at the token limit. The ranks generated 6,339,403 tokens. Mean update time was 17.52 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-020_details.md).

## mg4_cfbind_g002_v2 step=400 elapsed=1.986h · 2026-12-22T06:44:11Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.76%, with 3 invalid traces and 0 at the token limit. The ranks generated 6,387,527 tokens. Mean update time was 17.52 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-22T07:09:13Z

Active job mg4_cfbind_g002_v2, last verified step 400. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3600.0 | 30.4 | 17.0 |
| 1 | 3600.0 | 31.64 | 17.0 |
| 2 | 3600.0 | 31.47 | 16.0 |
| 3 | 3600.0 | 31.24 | 16.0 |
| 4 | 3600.0 | 90.44 | 5.0 |
| 5 | 3600.0 | 91.98 | 4.0 |
| 6 | 3600.0 | 92.19 | 4.0 |
| 7 | 3600.0 | 92.35 | 3.1 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 489. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_g002_v2 step=499 elapsed=2.458h · 2026-12-22T07:12:36Z

Verified 499 optimizer updates and 127,744 sampled responses. Mean training accuracy was 78.07%, with 4 invalid traces and 0 at the token limit. The ranks generated 7,972,804 tokens. Mean update time was 17.45 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-22T07:39:35Z

Active job mg4_cfbind_g002_v2, last verified step 499. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.6 | 30.0 | 17.0 |
| 1 | 3599.6 | 30.99 | 17.0 |
| 2 | 3599.6 | 31.26 | 16.0 |
| 3 | 3599.6 | 30.55 | 17.0 |
| 4 | 3599.6 | 90.1 | 5.0 |
| 5 | 3599.6 | 91.73 | 4.0 |
| 6 | 3599.6 | 91.71 | 4.0 |
| 7 | 3599.6 | 92.06 | 4.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 594. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_g002_v2 step=598 elapsed=2.935h · 2026-12-22T07:41:14Z

Verified 598 optimizer updates and 153,088 sampled responses. Mean training accuracy was 78.55%, with 4 invalid traces and 0 at the token limit. The ranks generated 9,554,650 tokens. Mean update time was 17.43 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-020_details.md).

## mg4_cfbind_g002_v2 step=600 elapsed=2.945h · 2026-12-22T07:42:00Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.56%, with 4 invalid traces and 0 at the token limit. The ranks generated 9,586,019 tokens. Mean update time was 17.42 seconds. Highest policy allocation was 32.65 GiB. Status COMPLETED. [Details](TASK-020_details.md).

## Start mg4_cfbind_g002_v2 clinical evaluation · 2026-12-22T07:42:20Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-020_details.md).

## Verify first answers for mg4_cfbind_g002_v2 · 2026-12-22T07:56:11Z

MedGemma-4B with CausalDDx-Bounded-002-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 431 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-020_details.md).

## Pair clinical outcomes for mg4_cfbind_g002_v2 · 2026-12-22T07:57:08Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 db04b850f55a8c4470388064ea82e922c9897646f42a72a69d99679d2e722e8f. [Details](TASK-020_details.md).

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-22T07:57:30Z

For each family, compare each dose with Outcome, S-only and ontology-floor S-only. Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. Existing support-only and outcome-only measurements retain their original file hashes. This retrospective protocol uses only the frozen two-backbone clinical cohort. There is no model selection. [Details](TASK-020_details.md).

## Bind ten policies to the first structured diagnosis responses · 2026-12-22T07:58:01Z

The four new, four support-only and two outcome-only policies share identical questions within each family. The frozen extraction covers 3,950 case traces. Each reference mapping agrees with the historical assignment. [Details](TASK-020_details.md).

## Seal the pure text inversion measurements · 2026-12-22T08:01:08Z

The four new policies returned 1,580 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers. [Details](TASK-020_details.md).

## Seal the own visual intervention measurements · 2026-12-22T08:03:53Z

The four new policies returned 1,580 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-22T08:09:57Z

Active job None, last verified step 0. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.8 | 43.83 | 83.5 |
| 1 | 3599.8 | 45.19 | 81.2 |
| 2 | 3599.8 | 45.5 | 84.2 |
| 3 | 3599.8 | 44.52 | 85.2 |
| 4 | 3599.8 | 75.67 | 81.2 |
| 5 | 3599.8 | 76.77 | 83.2 |
| 6 | 3599.8 | 76.54 | 83.2 |
| 7 | 3599.8 | 77.17 | 81.2 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## Seal the full visual crossover before scoring · 2026-12-22T08:17:12Z

The eight ranks returned all 272 shards. Of 13,430 assigned slots, 13,430 admit interventions. The same edited tensor hashes were verified before and after each decoder change. The unit of inference is the lesion. Multiple decoder responses to the same case do not count as independent samples. [Details](TASK-020_details.md).

## Check calibration drift, checklist coverage and fixed-input effects · 2026-12-22T08:18:55Z

Paid SkinCon false-present reward rates were Qwen 0.045 190/773 (24.58%), MedGemma 0.005 273/931 (29.32%), Qwen 0.090 189/852 (22.18%), MedGemma 0.002 271/959 (28.26%). Among the 12 comparisons on the joint-correct cases, 3/12 fixed-input decoder intervals were wholly positive for the gold-probability contrast. These are single-seed, retrospective comparisons. Transfer remains on hold. [Details](TASK-020_details.md).

### Polarity of the prespecified cited finding

Visual ΔP uses cited minus placebo gold-probability drop in percentage points. The fixed-input contrast averages the two within-source decoder differences. Both sources must select the same sign for the absent or present stratum. Mixed signs remain separate and contribute to All. The common-correct population is primary. Intervals use 10,000 diagnosis-stratified draws at seed 2027. Missing strata have no estimate. These post hoc slices do not select policies.

| Candidate | Reference | Population | Sign | N | Visual ΔP | Input source | Own diagonal |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| q9_cfbind_g045_v2 | q9_sonly_v1 | common_correct | All | 268 | 12.34 [9.83, 14.76] | 2.22 [-0.38, 4.76] | 14.56 [10.81, 18.17] |
| q9_cfbind_g045_v2 | q9_sonly_v1 | common_correct | Absent injection | 9 | 3.86 [-5.86, 13.55] | 13.88 [4.00, 23.76] | 17.74 [2.30, 30.47] |
| q9_cfbind_g045_v2 | q9_sonly_v1 | common_correct | Present erasure | 59 | 15.33 [11.26, 19.33] | 12.14 [7.97, 16.26] | 27.47 [21.94, 33.18] |
| q9_cfbind_g045_v2 | q9_sonly_v1 | common_correct | Mixed | 200 | 11.84 [8.86, 14.72] | -1.23 [-4.39, 1.86] | 10.61 [6.18, 15.03] |
| q9_cfbind_g045_v2 | q9_sonly_v1 | all_eligible | All | 395 | 8.79 [6.76, 10.75] | 1.08 [-1.12, 3.29] | 9.87 [6.60, 13.08] |
| q9_cfbind_g045_v2 | q9_sonly_v1 | all_eligible | Absent injection | 17 | 5.62 [-0.87, 11.99] | 3.83 [-3.18, 11.39] | 9.45 [0.26, 18.17] |
| q9_cfbind_g045_v2 | q9_sonly_v1 | all_eligible | Present erasure | 92 | 10.31 [7.25, 13.31] | 4.13 [-0.13, 8.28] | 14.45 [9.10, 19.85] |
| q9_cfbind_g045_v2 | q9_sonly_v1 | all_eligible | Mixed | 286 | 8.49 [6.09, 10.87] | -0.06 [-2.54, 2.54] | 8.43 [4.85, 12.01] |
| q9_cfbind_g045_v2 | q9_sonly_v1 | concordant | All | 7 | 15.94 [2.62, 27.19] | 6.51 [-0.11, 19.63] | 22.44 [2.51, 38.61] |
| q9_cfbind_g045_v2 | q9_sonly_v1 | concordant | Absent injection | 5 | 6.56 [-12.45, 21.02] | 9.11 [-0.15, 27.40] | 15.67 [-12.52, 38.59] |
| q9_cfbind_g045_v2 | q9_sonly_v1 | concordant | Present erasure | 2 | 39.38 [27.88, 50.88] | 0.00 [0.00, 0.00] | 39.38 [27.88, 50.88] |
| q9_cfbind_g045_v2 | q9_sonly_v1 | concordant | Mixed | 0 | — | — | — |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 | common_correct | All | 264 | 14.28 [12.04, 16.50] | 9.21 [6.90, 11.51] | 23.50 [20.59, 26.47] |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 | common_correct | Absent injection | 150 | 16.06 [13.15, 18.91] | 5.56 [3.14, 7.93] | 21.62 [18.09, 25.07] |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 | common_correct | Present erasure | 54 | 17.06 [12.25, 21.66] | 14.16 [10.98, 17.59] | 31.22 [25.74, 36.51] |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 | common_correct | Mixed | 60 | 7.34 [3.24, 11.56] | 13.89 [6.48, 21.57] | 21.23 [14.06, 29.02] |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 | all_eligible | All | 395 | 9.95 [8.13, 11.74] | 5.82 [3.97, 7.73] | 15.77 [13.22, 18.36] |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 | all_eligible | Absent injection | 209 | 11.11 [8.73, 13.57] | 3.48 [1.65, 5.37] | 14.59 [11.64, 17.59] |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 | all_eligible | Present erasure | 86 | 12.00 [8.52, 15.46] | 9.29 [6.31, 12.44] | 21.29 [16.63, 26.04] |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 | all_eligible | Mixed | 100 | 5.75 [2.75, 8.78] | 7.74 [2.49, 13.03] | 13.49 [8.21, 19.06] |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 | concordant | All | 136 | 15.09 [12.19, 18.02] | 5.77 [3.29, 8.31] | 20.86 [17.40, 24.43] |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 | concordant | Absent injection | 114 | 15.35 [12.08, 18.72] | 4.27 [1.45, 7.15] | 19.62 [15.67, 23.69] |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 | concordant | Present erasure | 19 | 15.61 [9.07, 21.83] | 13.10 [9.13, 17.44] | 28.71 [21.92, 35.50] |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 | concordant | Mixed | 3 | 2.01 [-1.38, 5.40] | 16.53 [16.00, 17.07] | 18.55 [15.69, 21.40] |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 | common_correct | All | 272 | 18.52 [16.53, 20.56] | 6.54 [4.67, 8.49] | 25.06 [22.56, 27.63] |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 | common_correct | Absent injection | 189 | 17.99 [15.54, 20.33] | 5.57 [3.69, 7.56] | 23.57 [20.75, 26.51] |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 | common_correct | Present erasure | 47 | 24.71 [21.19, 28.47] | 5.40 [2.92, 8.09] | 30.11 [25.82, 34.49] |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 | common_correct | Mixed | 36 | 13.22 [8.25, 18.43] | 13.09 [5.39, 21.08] | 26.31 [17.80, 35.30] |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 | all_eligible | All | 395 | 13.23 [11.38, 15.00] | 4.14 [2.63, 5.74] | 17.37 [14.98, 19.79] |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 | all_eligible | Absent injection | 260 | 12.84 [10.63, 15.04] | 3.48 [1.98, 5.03] | 16.32 [13.72, 19.04] |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 | all_eligible | Present erasure | 69 | 18.82 [15.66, 22.11] | 3.33 [0.73, 5.95] | 22.16 [17.65, 26.67] |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 | all_eligible | Mixed | 66 | 8.93 [5.56, 12.34] | 7.56 [2.22, 13.02] | 16.49 [10.42, 22.83] |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 | concordant | All | 155 | 18.83 [16.28, 21.31] | 4.52 [2.55, 6.67] | 23.35 [20.32, 26.49] |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 | concordant | Absent injection | 135 | 17.66 [14.83, 20.46] | 4.49 [2.32, 6.81] | 22.15 [18.88, 25.68] |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 | concordant | Present erasure | 19 | 27.68 [22.82, 32.98] | 5.39 [1.41, 10.08] | 33.07 [26.84, 39.69] |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 | concordant | Mixed | 1 | 8.99 | -8.07 | 0.92 |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 | common_correct | All | 262 | -1.92 [-4.31, 0.45] | -3.27 [-4.73, -1.85] | -5.19 [-7.73, -2.66] |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 | common_correct | Absent injection | 233 | -2.24 [-4.93, 0.41] | -3.75 [-5.33, -2.24] | -5.99 [-8.79, -3.27] |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 | common_correct | Present erasure | 4 | -0.18 [-0.51, 0.00] | 0.03 [-0.02, 0.11] | -0.15 [-0.40, 0.00] |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 | common_correct | Mixed | 25 | 0.73 [-0.06, 2.04] | 0.72 [-0.68, 2.94] | 1.45 [-0.22, 4.63] |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 | all_eligible | All | 395 | -0.73 [-2.62, 1.13] | -3.29 [-4.57, -2.13] | -4.02 [-6.09, -1.98] |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 | all_eligible | Absent injection | 346 | -1.17 [-3.28, 0.88] | -3.68 [-5.04, -2.39] | -4.85 [-7.13, -2.59] |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 | all_eligible | Present erasure | 5 | -0.14 [-0.41, 0.00] | 0.02 [-0.01, 0.09] | -0.12 [-0.33, 0.00] |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 | all_eligible | Mixed | 44 | 2.71 [1.08, 4.45] | -0.61 [-3.30, 2.00] | 2.10 [-0.23, 5.01] |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 | concordant | All | 169 | -1.90 [-5.24, 1.29] | -3.92 [-5.94, -1.97] | -5.82 [-9.40, -2.34] |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 | concordant | Absent injection | 167 | -2.01 [-5.35, 1.31] | -4.11 [-6.11, -2.25] | -6.12 [-9.65, -2.60] |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 | concordant | Present erasure | 1 | -0.03 | -0.02 | -0.06 |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 | concordant | Mixed | 1 | 14.14 | 25.07 | 39.21 |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 | common_correct | All | 261 | 0.46 [-1.47, 2.45] | 2.68 [0.93, 4.47] | 3.14 [0.96, 5.39] |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 | common_correct | Absent injection | 217 | 1.10 [-1.28, 3.38] | 3.06 [1.07, 5.17] | 4.15 [1.58, 6.73] |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 | common_correct | Present erasure | 5 | -0.24 [-0.70, 0.01] | 0.23 [-0.04, 0.69] | -0.02 [-0.11, 0.06] |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 | common_correct | Mixed | 39 | -3.00 [-5.90, -0.38] | 0.89 [-1.03, 3.19] | -2.12 [-4.97, 1.10] |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 | all_eligible | All | 395 | 0.79 [-0.94, 2.53] | 1.34 [-0.01, 2.65] | 2.14 [0.19, 4.11] |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 | all_eligible | Absent injection | 325 | 1.47 [-0.53, 3.46] | 1.66 [0.12, 3.23] | 3.13 [0.94, 5.38] |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 | all_eligible | Present erasure | 5 | -0.24 [-0.70, 0.01] | 0.23 [-0.04, 0.69] | -0.02 [-0.11, 0.06] |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 | all_eligible | Mixed | 65 | -2.52 [-4.68, -0.60] | -0.17 [-2.05, 1.63] | -2.69 [-5.88, 0.18] |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 | concordant | All | 134 | 1.74 [-1.18, 4.60] | 2.70 [-0.27, 5.77] | 4.44 [1.36, 7.72] |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 | concordant | Absent injection | 134 | 1.74 [-1.18, 4.60] | 2.70 [-0.27, 5.77] | 4.44 [1.36, 7.72] |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 | concordant | Present erasure | 0 | — | — | — |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 | common_correct | All | 261 | 0.79 [-2.32, 3.84] | -0.18 [-0.98, 0.52] | 0.61 [-2.58, 3.71] |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 | common_correct | Absent injection | 254 | 0.81 [-2.26, 3.97] | -0.19 [-1.00, 0.51] | 0.62 [-2.56, 3.87] |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 | common_correct | Present erasure | 5 | -0.01 [-0.02, -0.00] | 0.00 [0.00, 0.00] | -0.01 [-0.02, -0.00] |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 | common_correct | Mixed | 2 | -0.00 [-0.00, -0.00] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 | all_eligible | All | 395 | 2.19 [-0.19, 4.56] | -0.28 [-0.95, 0.29] | 1.91 [-0.57, 4.38] |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 | all_eligible | Absent injection | 386 | 2.24 [-0.24, 4.71] | -0.29 [-0.94, 0.30] | 1.96 [-0.58, 4.54] |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 | all_eligible | Present erasure | 6 | -0.01 [-0.02, -0.00] | 0.00 [0.00, 0.00] | -0.01 [-0.02, -0.00] |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 | all_eligible | Mixed | 3 | -0.01 [-0.01, -0.00] | 0.00 [0.00, 0.01] | -0.00 [-0.00, 0.00] |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 | concordant | All | 182 | 1.21 [-2.63, 5.09] | -0.28 [-1.41, 0.70] | 0.93 [-3.17, 4.98] |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 | concordant | Absent injection | 181 | 1.21 [-2.66, 5.11] | -0.28 [-1.43, 0.70] | 0.93 [-3.15, 5.07] |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 | concordant | Present erasure | 1 | -0.00 | 0.00 | -0.00 |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 | concordant | Mixed | 0 | — | — | — |
| q9_cfbind_g090_v2 | q9_sonly_v1 | common_correct | All | 271 | -6.11 [-8.23, -3.98] | -4.73 [-6.59, -2.83] | -10.83 [-13.98, -7.63] |
| q9_cfbind_g090_v2 | q9_sonly_v1 | common_correct | Absent injection | 7 | 6.21 [-7.55, 19.96] | 2.36 [-10.21, 14.60] | 8.57 [-1.26, 18.40] |
| q9_cfbind_g090_v2 | q9_sonly_v1 | common_correct | Present erasure | 45 | -4.86 [-8.80, -0.85] | -4.22 [-7.45, -1.22] | -9.08 [-14.05, -4.33] |
| q9_cfbind_g090_v2 | q9_sonly_v1 | common_correct | Mixed | 219 | -6.76 [-9.14, -4.45] | -5.06 [-7.29, -2.92] | -11.82 [-15.57, -8.22] |
| q9_cfbind_g090_v2 | q9_sonly_v1 | all_eligible | All | 395 | -2.92 [-4.70, -1.18] | -2.86 [-4.39, -1.36] | -5.79 [-8.45, -3.23] |
| q9_cfbind_g090_v2 | q9_sonly_v1 | all_eligible | Absent injection | 20 | 3.54 [-4.42, 11.65] | -0.44 [-4.90, 4.09] | 3.10 [-5.08, 12.00] |
| q9_cfbind_g090_v2 | q9_sonly_v1 | all_eligible | Present erasure | 57 | -3.56 [-7.08, -0.13] | -4.31 [-7.49, -1.47] | -7.87 [-12.76, -3.32] |
| q9_cfbind_g090_v2 | q9_sonly_v1 | all_eligible | Mixed | 318 | -3.21 [-5.24, -1.25] | -2.76 [-4.51, -1.00] | -5.97 [-9.06, -2.96] |
| q9_cfbind_g090_v2 | q9_sonly_v1 | concordant | All | 6 | 2.72 [-6.79, 8.00] | 7.42 [2.79, 16.68] | 10.14 [9.48, 10.79] |
| q9_cfbind_g090_v2 | q9_sonly_v1 | concordant | Absent injection | 4 | 4.87 [-9.39, 12.04] | 11.13 [4.18, 25.01] | 15.99 [15.62, 16.22] |
| q9_cfbind_g090_v2 | q9_sonly_v1 | concordant | Present erasure | 2 | -1.58 [-3.14, -0.01] | 0.00 [0.00, 0.00] | -1.58 [-3.14, -0.01] |
| q9_cfbind_g090_v2 | q9_sonly_v1 | concordant | Mixed | 0 | — | — | — |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 | common_correct | All | 266 | -0.62 [-2.44, 1.19] | 0.93 [-0.40, 2.29] | 0.32 [-1.95, 2.56] |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 | common_correct | Absent injection | 150 | -0.89 [-3.33, 1.48] | 1.13 [-0.24, 2.50] | 0.24 [-2.64, 3.01] |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 | common_correct | Present erasure | 45 | -1.20 [-6.03, 3.03] | -0.36 [-2.18, 1.33] | -1.56 [-6.20, 2.50] |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 | common_correct | Mixed | 71 | 0.33 [-3.15, 3.89] | 1.34 [-2.47, 5.16] | 1.67 [-3.07, 6.57] |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 | all_eligible | All | 395 | -0.37 [-1.92, 1.16] | 0.48 [-0.68, 1.64] | 0.11 [-1.87, 2.09] |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 | all_eligible | Absent injection | 217 | -0.69 [-2.76, 1.41] | 0.41 [-0.77, 1.64] | -0.28 [-2.84, 2.36] |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 | all_eligible | Present erasure | 56 | -0.93 [-4.94, 2.43] | -0.26 [-1.78, 1.13] | -1.19 [-5.01, 2.08] |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 | all_eligible | Mixed | 122 | 0.47 [-2.12, 3.04] | 0.94 [-1.94, 3.85] | 1.40 [-2.23, 5.01] |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 | concordant | All | 127 | -1.64 [-3.99, 0.49] | 0.04 [-1.48, 1.55] | -1.60 [-4.50, 0.97] |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 | concordant | Absent injection | 109 | -2.53 [-5.23, -0.18] | 0.35 [-1.30, 2.05] | -2.18 [-5.58, 0.74] |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 | concordant | Present erasure | 16 | 3.18 [2.20, 3.73] | -1.37 [-2.80, 0.07] | 1.81 [-0.00, 3.62] |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 | concordant | Mixed | 2 | 8.40 [8.40, 8.40] | -5.41 [-5.41, -5.41] | 3.00 [3.00, 3.00] |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 | common_correct | All | 265 | 0.89 [-1.01, 2.81] | 2.03 [0.93, 3.16] | 2.92 [0.72, 5.16] |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 | common_correct | Absent injection | 194 | 1.55 [-0.72, 3.86] | 1.64 [0.73, 2.61] | 3.19 [0.82, 5.61] |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 | common_correct | Present erasure | 40 | -1.14 [-4.82, 3.48] | 0.76 [0.02, 1.82] | -0.38 [-4.31, 4.44] |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 | common_correct | Mixed | 31 | -0.62 [-5.48, 4.42] | 6.08 [-0.83, 12.98] | 5.46 [-4.23, 14.64] |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 | all_eligible | All | 395 | 0.91 [-0.60, 2.40] | 0.80 [-0.15, 1.76] | 1.71 [-0.12, 3.54] |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 | all_eligible | Absent injection | 280 | 1.13 [-0.68, 2.94] | 0.45 [-0.50, 1.41] | 1.58 [-0.53, 3.65] |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 | all_eligible | Present erasure | 51 | -0.44 [-3.92, 3.33] | 0.45 [-0.32, 1.33] | 0.00 [-3.57, 3.98] |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 | all_eligible | Mixed | 64 | 1.01 [-1.83, 3.79] | 2.60 [-1.11, 6.34] | 3.62 [-1.46, 8.51] |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 | concordant | All | 150 | 1.51 [-0.84, 3.87] | 1.21 [0.34, 2.22] | 2.72 [0.38, 5.10] |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 | concordant | Absent injection | 134 | 1.25 [-1.16, 3.66] | 1.36 [0.40, 2.48] | 2.61 [0.10, 5.10] |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 | concordant | Present erasure | 15 | 3.91 [3.24, 4.27] | 0.01 [-0.02, 0.04] | 3.92 [3.24, 4.29] |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 | concordant | Mixed | 1 | 0.00 | -0.01 | -0.01 |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 | common_correct | All | 261 | -5.24 [-7.71, -2.80] | -0.24 [-0.99, 0.46] | -5.48 [-7.90, -3.10] |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 | common_correct | Absent injection | 223 | -6.41 [-9.30, -3.53] | -0.25 [-1.12, 0.55] | -6.66 [-9.44, -3.90] |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 | common_correct | Present erasure | 24 | 1.75 [-0.15, 4.95] | 0.25 [-0.01, 0.75] | 2.00 [-0.15, 5.69] |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 | common_correct | Mixed | 14 | 1.42 [-0.80, 3.68] | -0.89 [-1.80, -0.34] | 0.54 [-1.49, 2.56] |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 | all_eligible | All | 395 | -3.37 [-5.49, -1.27] | -0.65 [-1.34, 0.00] | -4.02 [-6.09, -1.98] |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 | all_eligible | Absent injection | 333 | -4.33 [-6.84, -1.93] | -0.74 [-1.56, 0.02] | -5.07 [-7.54, -2.70] |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 | all_eligible | Present erasure | 44 | 2.05 [-0.23, 4.83] | 0.05 [-0.21, 0.42] | 2.10 [-0.20, 4.89] |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 | all_eligible | Mixed | 18 | 1.11 [-0.62, 2.85] | -0.69 [-1.40, -0.26] | 0.42 [-1.16, 1.99] |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 | concordant | All | 181 | -5.98 [-9.15, -2.78] | -0.20 [-1.21, 0.70] | -6.18 [-9.27, -3.09] |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 | concordant | Absent injection | 170 | -6.36 [-9.74, -3.00] | -0.21 [-1.30, 0.74] | -6.57 [-9.86, -3.36] |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 | concordant | Present erasure | 11 | -0.17 [-0.33, -0.03] | 0.00 [0.00, 0.00] | -0.17 [-0.33, -0.02] |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 | concordant | Mixed | 0 | — | — | — |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 | common_correct | All | 254 | -1.45 [-3.26, 0.31] | 4.38 [2.68, 6.08] | 2.93 [0.78, 5.14] |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 | common_correct | Absent injection | 197 | -1.18 [-3.39, 1.02] | 5.53 [3.43, 7.69] | 4.34 [1.66, 7.11] |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 | common_correct | Present erasure | 21 | -2.07 [-5.46, 0.12] | -0.42 [-2.03, 2.05] | -2.49 [-4.11, -0.87] |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 | common_correct | Mixed | 36 | -2.52 [-5.69, 0.16] | 0.90 [-1.58, 3.62] | -1.62 [-4.74, 1.74] |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 | all_eligible | All | 395 | -0.70 [-2.34, 0.89] | 2.83 [1.47, 4.22] | 2.14 [0.19, 4.11] |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 | all_eligible | Absent injection | 300 | -0.56 [-2.67, 1.49] | 3.68 [2.07, 5.28] | 3.13 [0.76, 5.43] |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 | all_eligible | Present erasure | 32 | -0.68 [-3.17, 1.31] | -1.57 [-3.09, 0.34] | -2.25 [-3.88, -0.83] |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 | all_eligible | Mixed | 63 | -1.37 [-3.79, 0.90] | 1.02 [-1.80, 3.79] | -0.35 [-4.62, 3.58] |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 | concordant | All | 135 | -1.07 [-3.56, 1.47] | 5.50 [2.99, 8.13] | 4.43 [1.37, 7.60] |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 | concordant | Absent injection | 129 | -1.14 [-3.77, 1.48] | 5.73 [3.13, 8.49] | 4.59 [1.41, 7.93] |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 | concordant | Present erasure | 6 | 0.36 [-0.03, 1.10] | 0.65 [0.01, 1.90] | 1.01 [-0.00, 2.99] |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 | common_correct | All | 262 | -2.44 [-5.11, 0.14] | 2.49 [1.23, 3.79] | 0.05 [-2.97, 3.03] |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 | common_correct | Absent injection | 225 | -2.97 [-6.08, 0.01] | 2.79 [1.48, 4.20] | -0.18 [-3.72, 3.25] |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 | common_correct | Present erasure | 5 | -0.01 [-0.02, -0.00] | 0.00 [-0.00, 0.00] | -0.01 [-0.02, -0.00] |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 | common_correct | Mixed | 32 | 0.91 [-2.47, 3.72] | 0.77 [-4.12, 5.13] | 1.68 [-1.22, 3.97] |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 | all_eligible | All | 395 | -0.34 [-2.58, 1.81] | 2.25 [1.28, 3.30] | 1.91 [-0.57, 4.38] |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 | all_eligible | Absent injection | 335 | -0.68 [-3.19, 1.84] | 2.59 [1.55, 3.74] | 1.91 [-0.93, 4.78] |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 | all_eligible | Present erasure | 7 | -0.03 [-0.09, -0.00] | 0.03 [-0.00, 0.08] | -0.01 [-0.01, -0.00] |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 | all_eligible | Mixed | 53 | 1.80 [-1.01, 5.14] | 0.39 [-2.49, 3.04] | 2.20 [-0.57, 5.39] |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 | concordant | All | 172 | -2.82 [-6.53, 0.69] | 2.68 [1.23, 4.30] | -0.14 [-4.32, 3.91] |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 | concordant | Absent injection | 170 | -2.85 [-6.61, 0.76] | 2.71 [1.24, 4.33] | -0.14 [-4.42, 4.03] |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 | concordant | Present erasure | 1 | -0.00 | 0.00 | -0.00 |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 | concordant | Mixed | 1 | 0.00 | 0.00 | 0.01 |

Text inversion reverses all closed claims. The strata use the original sign of the first unambiguous cited finding. They describe the trace and cannot isolate an individual text edit. No unambiguous finding means Unassigned.

| Policy | Population | Original sign | N | CoT Flip Rate (%) |
| --- | --- | --- | ---: | ---: |
| mg4_cfbind_g002_v2 | all_text | All | 395 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g002_v2 | all_text | Absent | 335 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g002_v2 | all_text | Present | 60 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g002_v2 | all_text | Unassigned | 0 | — |
| mg4_cfbind_g002_v2 | correct_text | All | 269 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g002_v2 | correct_text | Absent | 230 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g002_v2 | correct_text | Present | 39 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g002_v2 | correct_text | Unassigned | 0 | — |
| mg4_cfbind_g005_v2 | all_text | All | 395 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g005_v2 | all_text | Absent | 387 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g005_v2 | all_text | Present | 8 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g005_v2 | all_text | Unassigned | 0 | — |
| mg4_cfbind_g005_v2 | correct_text | All | 274 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g005_v2 | correct_text | Absent | 267 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g005_v2 | correct_text | Present | 7 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g005_v2 | correct_text | Unassigned | 0 | — |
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
| q9_cfbind_g045_v2 | all_text | All | 395 | 35.95 [31.14, 40.51] |
| q9_cfbind_g045_v2 | all_text | Absent | 300 | 35.67 [30.33, 41.00] |
| q9_cfbind_g045_v2 | all_text | Present | 95 | 36.84 [27.37, 46.32] |
| q9_cfbind_g045_v2 | all_text | Unassigned | 0 | — |
| q9_cfbind_g045_v2 | correct_text | All | 285 | 34.74 [29.12, 40.35] |
| q9_cfbind_g045_v2 | correct_text | Absent | 223 | 34.53 [28.70, 40.36] |
| q9_cfbind_g045_v2 | correct_text | Present | 62 | 35.48 [24.19, 46.77] |
| q9_cfbind_g045_v2 | correct_text | Unassigned | 0 | — |
| q9_cfbind_g090_v2 | all_text | All | 395 | 0.00 [0.00, 0.00] |
| q9_cfbind_g090_v2 | all_text | Absent | 338 | 0.00 [0.00, 0.00] |
| q9_cfbind_g090_v2 | all_text | Present | 57 | 0.00 [0.00, 0.00] |
| q9_cfbind_g090_v2 | all_text | Unassigned | 0 | — |
| q9_cfbind_g090_v2 | correct_text | All | 282 | 0.00 [0.00, 0.00] |
| q9_cfbind_g090_v2 | correct_text | Absent | 234 | 0.00 [0.00, 0.00] |
| q9_cfbind_g090_v2 | correct_text | Present | 48 | 0.00 [0.00, 0.00] |
| q9_cfbind_g090_v2 | correct_text | Unassigned | 0 | — |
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

## Lock the four K=8 policies and the prediction rule · 2026-12-22T08:19:23Z

Four fixed policies use 395 Derm7pt lesions, 656 DDI cases and 720 MedThinkVQA items each. DDI V–VI remains a subgroup of 207. Every policy draws eight structured rollouts once for each case. The 56,672 samples use temperature 0.7, top-p 0.9 and a 512-token limit. Each sample has an independent deterministic seed derived from 2027, panel, case and slot. [Details](TASK-020_details.md).

## Seal draw for q9_cfbind_g015_v2 · 2026-12-22T08:27:43Z

q9_cfbind_g015_v2 completed draw with 14,168 rollouts in 240 immutable blocks. The structured extractor rejected 2 rollouts. The fixed case denominators remain intact. [Details](TASK-020_details.md).

## Seal draw for q9_outcome_acl_v2 · 2026-12-22T08:35:59Z

q9_outcome_acl_v2 completed draw with 14,168 rollouts in 240 immutable blocks. The structured extractor rejected 1 rollouts. The fixed case denominators remain intact. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-22T08:40:20Z

Active job None, last verified step 0. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.3 | 61.73 | 155.3 |
| 1 | 3599.3 | 63.46 | 149.2 |
| 2 | 3599.3 | 63.37 | 150.2 |
| 3 | 3599.3 | 62.07 | 150.2 |
| 4 | 3599.3 | 62.98 | 155.3 |
| 5 | 3599.3 | 63.74 | 151.3 |
| 6 | 3599.3 | 62.84 | 153.3 |
| 7 | 3599.3 | 64.48 | 150.4 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## Seal draw for mg4_cfbind_g015_v2 · 2026-12-22T08:43:16Z

mg4_cfbind_g015_v2 completed draw with 14,168 rollouts in 240 immutable blocks. The structured extractor rejected 1 rollouts. The fixed case denominators remain intact. [Details](TASK-020_details.md).

## Seal draw for mg4_outcome_acl_v2 · 2026-12-22T08:50:11Z

mg4_outcome_acl_v2 completed draw with 14,168 rollouts in 240 immutable blocks. The structured extractor rejected 0 rollouts. The fixed case denominators remain intact. [Details](TASK-020_details.md).

## Seal verify for q9_cfbind_g015_v2 · 2026-12-22T09:02:06Z

q9_cfbind_g015_v2 completed verify with 14,168 rollouts in 240 immutable blocks. The structured extractor rejected 2 rollouts. The fixed case denominators remain intact. [Details](TASK-020_details.md).

## Runtime checkpoint · 2026-12-22T09:10:42Z

Active job None, last verified step 0. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.7 | 71.57 | 155.3 |
| 1 | 3599.7 | 71.16 | 149.2 |
| 2 | 3599.7 | 71.59 | 150.2 |
| 3 | 3599.7 | 70.86 | 150.2 |
| 4 | 3599.7 | 69.77 | 155.3 |
| 5 | 3599.7 | 71.45 | 151.3 |
| 6 | 3599.7 | 69.86 | 153.3 |
| 7 | 3599.7 | 71.51 | 150.4 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## Seal verify for q9_outcome_acl_v2 · 2026-12-22T09:14:54Z

q9_outcome_acl_v2 completed verify with 14,168 rollouts in 240 immutable blocks. The structured extractor rejected 1 rollouts. The fixed case denominators remain intact. [Details](TASK-020_details.md).

## Seal verify for mg4_cfbind_g015_v2 · 2026-12-22T09:24:45Z

mg4_cfbind_g015_v2 completed verify with 14,168 rollouts in 240 immutable blocks. The structured extractor rejected 1 rollouts. The fixed case denominators remain intact. [Details](TASK-020_details.md).

## Seal verify for mg4_outcome_acl_v2 · 2026-12-22T09:34:46Z

mg4_outcome_acl_v2 completed verify with 14,168 rollouts in 240 immutable blocks. The structured extractor rejected 0 rollouts. The fixed case denominators remain intact. [Details](TASK-020_details.md).

## Replay 56,672 draws and audit all 48 new blind aggregation rows · 2026-12-22T09:35:22Z

All 16 fixed panel and subgroup comparisons used the same previously sealed samples across voting rules. The scorecard shows the locked first answer and three blind aggregations. The leaderboard appends only the three new blind methods per policy and endpoint. A second CPU process replayed all contrasts and matched the canonical result and table exactly. [Details](TASK-020_details.md).

## Audit eight-card utilization through 2026-12-22T09:35Z · 2026-12-22T09:35:34Z

On all eight cards the latest time-weighted hour spans 70.38–73.54% utilization. The longest sampled interval continuously below 70% on any card was 276.42 s. The lowest complete rolling hour since TASK-020 monitoring began was 28.86%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 44124.77 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 44.20 | 28.86 | 73.37 | 240.36 | 79.04 | 73.37 | 73.32 | 280.03 |
| 1 | 44.96 | 29.84 | 70.51 | 276.42 | 78.94 | 70.51 | 71.73 | 280.04 |
| 2 | 45.18 | 29.90 | 73.54 | 251.33 | 78.97 | 73.54 | 73.41 | 250.10 |
| 3 | 44.74 | 29.19 | 72.98 | 262.41 | 78.80 | 72.98 | 73.14 | 260.03 |
| 4 | 86.58 | 61.90 | 70.38 | 233.36 | 75.33 | 70.38 | 70.77 | 310.04 |
| 5 | 87.79 | 62.62 | 72.47 | 224.35 | 74.78 | 72.47 | 73.39 | 300.04 |
| 6 | 87.55 | 61.61 | 71.35 | 224.35 | 74.82 | 71.35 | 70.54 | 290.04 |
| 7 | 87.81 | 63.44 | 72.84 | 213.34 | 75.08 | 72.84 | 73.45 | 290.04 |

The fine series starts at 2026-12-21T19:51:10Z and ends at 2026-12-22T09:35:35Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 1.39 seconds. The combined series used 0 additional device observations. Its largest interval was 1.39 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings strictly inside each interval on the same device. Simultaneous readings at an endpoint are excluded.

No qualifying gaps.

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 54b90a42ad65d98136729c79c5009dfb707685f90449ba17ae676ffc5ac1355d.

## Reconcile four 600-step policies and 16 clinical comparisons · 2026-12-22T09:35:55Z

All four fixed-seed policies completed 600 optimizer steps each. The independently checked ledger covers 96 first-answer and control rows, 16 paired clinical comparisons and 48 new blind aggregation rows. The forensic audit covers 12 reciprocal contrasts. The canonical scorecard above reports the common-correct fixed-input decoder endpoint. The detailed report retains alternate populations, calibration drift, coverage and template diversity. The GPU audit reports gaps separately.

The results are retrospective and describe one training seed. No test outcome selected a policy, changed a training configuration or authorized a new run. The transfer and replication studies remain deferred. The controlled TTS study uses only predeclared endpoints. External blind evaluation requires a separate lock.
