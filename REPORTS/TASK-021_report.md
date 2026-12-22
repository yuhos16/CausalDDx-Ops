# TASK-021 · Observation-conditioned binding

## Unified Canonical Scorecard

### Clinical diagnosis, medical VQA and finding verification

Direct uses the original question and answer prefix. Obs adds the sampled observations up to the last closing tag. S-only ontology uses the same vocabulary floor without binding. All policies use seed 2027 and 600 updates. The numbers after Direct and Obs give the binding weight. First structured answers are scored in percent, with invalid answers counted as errors. DDI V–VI is a subset of DDI. A dash indicates an unavailable estimate.

| Model | Policy | Derm7pt BAcc | Derm7pt Mal. Sens. | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B | S-only ontology | 61.58 | 67.33 | 64.13 | 74.85 | 61.01 | 66.67 | 78.87 | 74.53 | 43.19 |
| Qwen3.5-9B | Direct 0.045 | 63.00 | 63.37 | 64.90 | 69.59 | 58.84 | 54.17 | 77.90 | 70.53 | 44.31 |
| Qwen3.5-9B | Obs 0.045 | 60.38 | 52.48 | 64.62 | 68.42 | 56.13 | 50.00 | 76.97 | 67.73 | 43.06 |
| MedGemma-4B | S-only ontology | 58.05 | 54.46 | 61.20 | 54.97 | 54.19 | 35.42 | 76.67 | 67.60 | 44.31 |
| MedGemma-4B | Direct 0.015 | 55.51 | 48.51 | 63.34 | 52.05 | 56.70 | 35.42 | 75.20 | 63.20 | 44.44 |
| MedGemma-4B | Obs 0.015 | 54.42 | 53.47 | 63.76 | 55.56 | 57.21 | 39.58 | 75.23 | 63.67 | 44.31 |
| MedGemma-4B | Obs 0.005 | 51.83 | 53.47 | 64.60 | 58.48 | 57.43 | 37.50 | 76.37 | 67.13 | 43.33 |

| Model | Policy | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B | S-only ontology | 58.00 | 93.90 | 64.52 | 95.30 | 67.13 | 94.50 | 28.57 | 98.17 | 86.02 | 99.64 |
| Qwen3.5-9B | Direct 0.045 | 59.85 | 92.35 | 62.08 | 94.11 | 64.98 | 93.35 | 28.97 | 96.83 | 88.42 | 99.64 |
| Qwen3.5-9B | Obs 0.045 | 52.48 | 95.74 | 61.97 | 94.05 | 64.65 | 93.21 | 30.07 | 97.09 | 86.02 | 99.64 |
| MedGemma-4B | S-only ontology | 53.53 | 92.64 | 49.82 | 89.84 | 63.30 | 93.12 | 8.72 | 77.97 | 83.87 | 99.46 |
| MedGemma-4B | Direct 0.015 | 52.47 | 91.92 | 56.34 | 92.30 | 63.04 | 92.79 | 15.61 | 90.54 | 85.42 | 99.28 |
| MedGemma-4B | Obs 0.015 | 52.25 | 91.00 | 57.84 | 92.81 | 62.05 | 92.40 | 21.44 | 94.27 | 85.42 | 99.28 |
| MedGemma-4B | Obs 0.005 | 56.16 | 87.22 | 52.92 | 90.91 | 62.08 | 92.40 | 11.82 | 85.53 | 84.21 | 99.28 |

### Faithfulness and polarity

FActScore and CoT Flip Rate are percentages. Text flips use all eligible text edits. Visual ΔP compares decoders on fixed inputs against Outcome among jointly correct eligible cases. Units are percentage points. Intervals are marginal 95% bootstrap intervals. Each visual polarity slice requires both policies to assign the same sign. All includes mixed signs. Each contrast can have a different eligible population. Blind judgments are pending a separate release.

| Model | Policy | FActScore All | Absent | Present | CoT Flip Rate All | Absent | Present | Visual ΔP All | Absent Injection | Present Erasure | Blind Win Rate | Clinical Score |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B | S-only ontology | 80.47 | 81.45 | 76.42 | 49.87 [45.32, 54.68] (n=395) | 63.64 [58.39, 68.88] (n=286) | 13.76 [8.26, 20.18] (n=109) | -1.28 [-2.20, -0.38] (n=284) | -1.56 [-2.50, -0.64] (n=159) | -0.73 [-2.77, 1.29] (n=73) | — | — |
| Qwen3.5-9B | Direct 0.045 | 80.00 | 82.52 | 70.93 | 35.95 [31.14, 40.51] (n=395) | 35.67 [30.33, 41.00] (n=300) | 36.84 [27.37, 46.32] (n=95) | 14.28 [12.04, 16.50] (n=264) | 16.06 [13.15, 18.91] (n=150) | 17.06 [12.25, 21.66] (n=54) | — | — |
| Qwen3.5-9B | Obs 0.045 | 77.72 | 77.98 | 76.07 | 15.19 [12.15, 18.23] (n=395) | 5.28 [3.23, 7.62] (n=341) | 77.78 [70.37, 85.19] (n=54) | 3.95 [2.00, 5.96] (n=279) | -0.49 [-2.78, 1.75] (n=159) | 24.70 [18.79, 30.11] (n=42) | — | — |
| MedGemma-4B | S-only ontology | 84.89 | 88.82 | 64.58 | 35.70 [31.14, 40.25] (n=395) | 36.08 [31.70, 40.72] (n=388) | 14.29 [0.00, 42.86] (n=7) | -1.92 [-3.89, 0.02] (n=265) | -1.83 [-4.11, 0.48] (n=222) | -0.27 [-0.84, 0.02] (n=4) | — | — |
| MedGemma-4B | Direct 0.015 | 83.29 | 88.49 | 58.13 | 0.00 [0.00, 0.00] (n=395) | 0.00 [0.00, 0.00] (n=383) | 0.00 [0.00, 0.00] (n=12) | 0.48 [-1.54, 2.49] (n=257) | 0.96 [-1.38, 3.23] (n=213) | -0.11 [-0.46, 0.13] (n=7) | — | — |
| MedGemma-4B | Obs 0.015 | 82.87 | 87.36 | 59.04 | 23.29 [19.24, 27.59] (n=395) | 22.51 [18.59, 26.44] (n=382) | 46.15 [23.08, 69.23] (n=13) | 0.07 [-2.28, 2.43] (n=242) | 1.16 [-1.41, 3.71] (n=199) | 1.92 [-6.63, 10.61] (n=7) | — | — |
| MedGemma-4B | Obs 0.005 | 86.62 | 91.58 | 60.42 | 25.82 [21.77, 29.87] (n=395) | 29.23 [24.62, 34.15] (n=325) | 10.00 [4.29, 17.14] (n=70) | -0.35 [-2.63, 2.07] (n=258) | -1.19 [-3.61, 1.22] (n=196) | 1.93 [-8.43, 12.80] (n=23) | — | — |

### Prespecified checks

These checks use unrounded point estimates. Qwen is compared with the observed BAcc of its direct 0.045 policy. The second MedGemma run changes both the prefix and the binding weight relative to direct 0.015. Only the equal-weight comparison isolates the training change. These checks do not establish a mechanism or select a model.

| Model | Policy | CoT flip > 25% | Visual ΔP > 0 | Absent ΔP > 0 | Derm7pt BAcc ≥ direct 0.045 |
| --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B | Obs 0.045 | — | — | — | No |
| MedGemma-4B | Obs 0.015 | No | Yes | Yes | — |
| MedGemma-4B | Obs 0.005 | Yes | No | No | — |

## Engineering log and audit appendix

## Registered observation experiment · 2026-12-22T09:36:32Z

Training first measures MedGemma at 0.015. Run 2 uses 0.045 only if the signed step-600 history has at most 20 invalid traces, the correct count is within 3,840 of the ontology-floor control or higher, and mean squared drift is at most 0.50. Otherwise it uses 0.005. The choice is sealed before clinical evaluation. Qwen 0.045 runs last. No other dose or seed is authorized.

The hypothesis is that training without observations can weaken a policy's sensitivity to observation edits. A direct comparison tests the change at equal binding weight. All other training settings, including frozen FiLM, remain fixed. The new training run starts from the same SFT policy. Revision ce13840b9536e687193fd34367405a42f9535389. Training stream 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5.

## Verify prefix exclusion and registered training streams · 2026-12-22T09:37:31Z

The four registered configurations cover three training runs. MedGemma 0.015 comes first. The signed training rule will allow one of 0.045 and 0.005. Qwen 0.045 comes last. Each uses seed 2027 and the same 600-step prompt stream. Design digest f7fe8489fb08b6f05f412ae6d6a60e6dd971d37f2219275a2d8a367120a36b00. [Details](TASK-021_details.md).

## Start mg4_cfbind_obs_g015_v3 · 2026-12-22T09:37:50Z

The 70-hour guard registered mg4_cfbind_obs_g015_v3 at 2026-12-22T09:37:48.710816+00:00 with registered training source ce13840b9536e687193fd34367405a42f9535389. The launch revision is ce13840b9536e687193fd34367405a42f9535389. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.015. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d. [Details](TASK-021_details.md).

## Runtime checkpoint · 2026-12-22T09:41:12Z

Active job mg4_cfbind_obs_g015_v3, last verified step 0. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.7 | 71.96 | 133.3 |
| 1 | 3599.7 | 69.32 | 126.7 |
| 2 | 3599.7 | 72.27 | 121.1 |
| 3 | 3599.7 | 71.63 | 136.3 |
| 4 | 3599.7 | 70.0 | 126.3 |
| 5 | 3599.7 | 72.08 | 126.3 |
| 6 | 3599.7 | 71.01 | 145.3 |
| 7 | 3599.7 | 72.36 | 123.3 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 3. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_obs_g015_v3 step=3 elapsed=0.051h · 2026-12-22T09:41:51Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.30%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,591 tokens. Mean update time was 21.97 seconds. Highest policy allocation was 31.23 GiB. Status RUNNING. [Details](TASK-021_details.md).

## Replay sampled prefixes against actual training receipts for mg4_cfbind_obs_g015_v3 · 2026-12-22T09:43:04Z

A separate CPU check matched 256 queued training rollouts for mg4_cfbind_obs_g015_v3 to the next update's rank receipts across 1 saved training queues. All 101 eligible contrasts reproduced their exact masked-prefix digests. The check used 3,280 sampled observation tokens and verified the lengths of 167 gold tokens. It found zero ddx, differential or answer tags inside these observation prefixes. Every intact score agreed with its recorded anchor. Unassigned cases had neither a pair nor a prefix receipt. This audits the stored queues only. [Details](TASK-021_details.md).

## FEEDBACK/026 locks Qwen and queues TASK-022 · 2026-12-22T09:57:46Z

The four named Qwen adapter digests match the step-600 files. The controller locked q9_cfbind_g045_v2 after reviewing the reported outcomes. The same clinical panels are retrospective for this choice. Additional seeds quantify training variability. They cannot provide independent confirmation on an untouched cohort. Local execution uses frozen settings and only training receipts for the pending MedGemma decision.

TASK-021 continues unchanged. TASK-022 will test the process ablation at seed 2027 and replicate direct binding at seeds 2028 and 2029 after the complete crossover. No further CVC-TTS runs are scheduled. The sealed K=8 analysis remains available for the appendix. Transfer remains paused.

The controller approved the Qwen portion of A2. The user requires both final adapters to be explicitly locked before any A2 call. MedGemma remains undecided. Qwen preparation is offline pending the second lock or a direct user exception. No A2 requests have been sent.

## mg4_cfbind_obs_g015_v3 step=93 elapsed=0.526h · 2026-12-22T10:10:13Z

Verified 93 optimizer updates and 23,808 sampled responses. Mean training accuracy was 73.30%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,450,876 tokens. Mean update time was 19.05 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-021_details.md).

## Runtime checkpoint · 2026-12-22T10:11:36Z

Active job mg4_cfbind_obs_g015_v3, last verified step 93. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.2 | 47.34 | 133.3 |
| 1 | 3599.2 | 46.37 | 126.7 |
| 2 | 3599.2 | 49.01 | 96.3 |
| 3 | 3599.2 | 48.41 | 136.3 |
| 4 | 3599.2 | 78.51 | 97.7 |
| 5 | 3599.2 | 79.75 | 82.5 |
| 6 | 3599.2 | 79.65 | 145.3 |
| 7 | 3599.2 | 80.03 | 97.1 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 99. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## Verified A2 inputs offline and checked the TASK-022 training streams · 2026-12-22T10:12:04Z

A2 remains held. The offline manifest commits to all 11,934 Qwen requests over 1,989 cases in both presentation orders. Rebuilding every message produced the same manifest SHA-256 \`873ae23bc1d139305a32cc290cf003802be030d04428c5b8509006ed772a4c8c\`. All 42 local budget, release, time-window and payload checks passed. No A2 calls were sent. [Details](TASK-021_details.md).

## TASK-022 handoff passes the isolated training and evaluation checks · 2026-12-22T10:20:12Z

The isolated Python candidate f113a2472f1a551db34874f27de04384769c7469 is queued locally. Production stays at ce13840b9536e687193fd34367405a42f9535389 throughout TASK-021. The controller will receive the candidate after TASK-021 completion and another instruction check. [Details](TASK-021_details.md).

## MedGemma timing for the midnight review and A2 readiness · 2026-12-22T10:25:29Z

The second MedGemma clinical result may arrive after the planned midnight review. At step 141, the preceding 90 training steps averaged 19.48 s. At this pace the second clinical evaluation would finish near 2026-12-23 00:43 Beijing time. This planning estimate allows 34 minutes for both evaluations and stage transitions. Check the signed receipts before locking that adapter. If the second result is pending at midnight, an additional review around 01:00 or after the paired results would leave more time in the authorized off-peak window. The dose decision remains restricted to the completed first training history.

All 53 offline A2 checks passed, including strict order reversal, missing comparisons, clustered intervals, subgroup accounting and report rendering. No live A2 calls have been admitted. The direct user requirement to lock both adapters remains in effect. A2 can start only after both final adapters and the matching judge release are explicit, or after a specific direct user exception. No change to the GPU order is required.

## mg4_cfbind_obs_g015_v3 step=180 elapsed=1.002h · 2026-12-22T10:38:48Z

Verified 180 optimizer updates and 46,080 sampled responses. Mean training accuracy was 74.50%, with 4 invalid traces and 0 at the token limit. The ranks generated 2,819,621 tokens. Mean update time was 19.35 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-021_details.md).

## Runtime checkpoint · 2026-12-22T10:41:58Z

Active job mg4_cfbind_obs_g015_v3, last verified step 180. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.7 | 29.81 | 18.0 |
| 1 | 3599.7 | 30.34 | 17.1 |
| 2 | 3599.7 | 30.81 | 19.0 |
| 3 | 3599.7 | 30.63 | 18.0 |
| 4 | 3599.7 | 92.24 | 4.0 |
| 5 | 3599.7 | 92.86 | 3.0 |
| 6 | 3599.7 | 92.9 | 3.0 |
| 7 | 3599.7 | 92.46 | 3.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 HELD, Part 2 HELD. A2 admissions 0, settled CNY 0.00000000, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 191. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_obs_g015_v3 step=200 elapsed=1.111h · 2026-12-22T10:45:24Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 74.66%, with 4 invalid traces and 0 at the token limit. The ranks generated 3,133,535 tokens. Mean update time was 19.37 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-021_details.md).

## Runtime checkpoint · 2026-12-22T11:12:20Z

Active job mg4_cfbind_obs_g015_v3, last verified step 200. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.8 | 28.91 | 18.0 |
| 1 | 3599.8 | 29.42 | 17.1 |
| 2 | 3599.8 | 30.03 | 19.0 |
| 3 | 3599.8 | 29.53 | 18.1 |
| 4 | 3599.8 | 91.57 | 4.0 |
| 5 | 3599.8 | 92.49 | 3.0 |
| 6 | 3599.8 | 92.61 | 3.0 |
| 7 | 3599.8 | 92.72 | 3.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 HELD, Part 2 HELD. A2 admissions 0, settled CNY 0.00000000, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 284. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_obs_g015_v3 step=288 elapsed=1.589h · 2026-12-22T11:14:05Z

Verified 288 optimizer updates and 73,728 sampled responses. Mean training accuracy was 75.18%, with 14 invalid traces and 0 at the token limit. The ranks generated 4,531,315 tokens. Mean update time was 19.42 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-021_details.md).

## mg4_cfbind_obs_g015_v3 step=376 elapsed=2.066h · 2026-12-22T11:42:40Z

Verified 376 optimizer updates and 96,256 sampled responses. Mean training accuracy was 75.58%, with 14 invalid traces and 0 at the token limit. The ranks generated 5,931,968 tokens. Mean update time was 19.43 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-021_details.md).

## Runtime checkpoint · 2026-12-22T11:42:51Z

Active job mg4_cfbind_obs_g015_v3, last verified step 376. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.5 | 28.14 | 18.0 |
| 1 | 3599.5 | 29.06 | 18.0 |
| 2 | 3599.5 | 29.29 | 18.2 |
| 3 | 3599.5 | 28.61 | 18.1 |
| 4 | 3599.5 | 91.05 | 4.0 |
| 5 | 3599.5 | 92.13 | 3.0 |
| 6 | 3599.5 | 92.57 | 3.0 |
| 7 | 3599.5 | 92.57 | 3.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 HELD, Part 2 HELD. A2 admissions 0, settled CNY 0.00000000, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 378. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_obs_g015_v3 step=400 elapsed=2.196h · 2026-12-22T11:50:29Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 75.70%, with 14 invalid traces and 0 at the token limit. The ranks generated 6,312,191 tokens. Mean update time was 19.43 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-021_details.md).

## Runtime checkpoint · 2026-12-22T12:13:13Z

Active job mg4_cfbind_obs_g015_v3, last verified step 400. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.6 | 27.91 | 19.1 |
| 1 | 3599.6 | 28.71 | 18.0 |
| 2 | 3599.6 | 28.62 | 18.2 |
| 3 | 3599.6 | 28.07 | 19.0 |
| 4 | 3599.6 | 91.53 | 4.0 |
| 5 | 3599.6 | 92.18 | 3.0 |
| 6 | 3599.6 | 92.65 | 3.0 |
| 7 | 3599.6 | 92.3 | 3.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 HELD, Part 2 HELD. A2 admissions 0, settled CNY 0.00000000, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 471. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_obs_g015_v3 step=488 elapsed=2.674h · 2026-12-22T12:19:14Z

Verified 488 optimizer updates and 124,928 sampled responses. Mean training accuracy was 75.88%, with 14 invalid traces and 0 at the token limit. The ranks generated 7,703,707 tokens. Mean update time was 19.44 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-021_details.md).

## Runtime checkpoint · 2026-12-22T12:43:34Z

Active job mg4_cfbind_obs_g015_v3, last verified step 488. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.3 | 27.79 | 19.1 |
| 1 | 3599.3 | 28.4 | 18.0 |
| 2 | 3599.3 | 28.33 | 17.1 |
| 3 | 3599.3 | 27.96 | 19.0 |
| 4 | 3599.3 | 91.45 | 3.0 |
| 5 | 3599.3 | 92.18 | 3.0 |
| 6 | 3599.3 | 92.66 | 3.0 |
| 7 | 3599.3 | 92.35 | 3.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 HELD, Part 2 HELD. A2 admissions 0, settled CNY 0.00000000, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 565. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_obs_g015_v3 step=576 elapsed=3.150h · 2026-12-22T12:47:47Z

Verified 576 optimizer updates and 147,456 sampled responses. Mean training accuracy was 76.16%, with 14 invalid traces and 0 at the token limit. The ranks generated 9,107,678 tokens. Mean update time was 19.45 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-021_details.md).

## mg4_cfbind_obs_g015_v3 step=600 elapsed=3.280h · 2026-12-22T12:55:35Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 76.26%, with 15 invalid traces and 0 at the token limit. The ranks generated 9,486,895 tokens. Mean update time was 19.44 seconds. Highest policy allocation was 32.65 GiB. Status COMPLETED. [Details](TASK-021_details.md).

## Seal the training-only MedGemma decision · 2026-12-22T12:55:53Z

Run 2 is mg4_cfbind_obs_g005_v3. The first MedGemma run has 15 invalid traces, 117,130 correct responses against 120,751 for the control, and mean squared drift 15.447992624. Both training histories contain 153,600 responses. Training accuracy differs by -2.3574 percentage points. The three inclusive thresholds are 20 invalid traces, a maximum deficit of 3,840 correct answers and a drift ceiling of 0.50. [Details](TASK-021_details.md).

## Start mg4_cfbind_obs_g015_v3 clinical evaluation · 2026-12-22T12:56:16Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-021_details.md).

## Replay sampled prefixes against actual training receipts for mg4_cfbind_obs_g015_v3 · 2026-12-22T12:56:31Z

A separate CPU check matched 2,304 queued training rollouts for mg4_cfbind_obs_g015_v3 to the next update's rank receipts across 9 saved training queues. All 939 eligible contrasts reproduced their exact masked-prefix digests. The check used 29,098 sampled observation tokens and verified the lengths of 1,716 gold tokens. It found zero ddx, differential or answer tags inside these observation prefixes. Every intact score agreed with its recorded anchor. Unassigned cases had neither a pair nor a prefix receipt. This audits the stored queues only. [Details](TASK-021_details.md).

## Verify first answers for mg4_cfbind_obs_g015_v3 · 2026-12-22T13:09:52Z

MedGemma-4B with CausalDDx-Obs-015-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 209 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-021_details.md).

## Start mg4_cfbind_obs_g005_v3 · 2026-12-22T13:10:17Z

The 70-hour guard registered mg4_cfbind_obs_g005_v3 at 2026-12-22T13:10:14.909704+00:00 with registered training source ce13840b9536e687193fd34367405a42f9535389. The launch revision is ce13840b9536e687193fd34367405a42f9535389. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.005. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d. [Details](TASK-021_details.md).

## Pair clinical outcomes for mg4_cfbind_obs_g015_v3 · 2026-12-22T13:10:52Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 4838861f8ff6cf8ec36a5605a82db304bcd9ba2d11e549245d5c5711162009b5. [Details](TASK-021_details.md).

## Runtime checkpoint · 2026-12-22T13:13:57Z

Active job mg4_cfbind_obs_g005_v3, last verified step 0. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.2 | 34.5 | 194.5 |
| 1 | 3599.2 | 35.82 | 180.4 |
| 2 | 3599.2 | 35.53 | 147.5 |
| 3 | 3599.2 | 35.09 | 155.5 |
| 4 | 3599.2 | 79.57 | 107.4 |
| 5 | 3599.2 | 80.15 | 104.4 |
| 6 | 3599.2 | 80.18 | 102.4 |
| 7 | 3599.2 | 80.68 | 174.5 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 HELD, Part 2 HELD. A2 admissions 0, settled CNY 0.00000000, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 4. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_obs_g005_v3 step=3 elapsed=0.052h · 2026-12-22T13:14:11Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.04%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,589 tokens. Mean update time was 21.56 seconds. Highest policy allocation was 31.34 GiB. Status RUNNING. [Details](TASK-021_details.md).

## Replay sampled prefixes against actual training receipts for mg4_cfbind_obs_g005_v3 · 2026-12-22T13:14:59Z

A separate CPU check matched 256 queued training rollouts for mg4_cfbind_obs_g005_v3 to the next update's rank receipts across 1 saved training queues. All 102 eligible contrasts reproduced their exact masked-prefix digests. The check used 3,300 sampled observation tokens and verified the lengths of 169 gold tokens. It found zero ddx, differential or answer tags inside these observation prefixes. Every intact score agreed with its recorded anchor. Unassigned cases had neither a pair nor a prefix receipt. This audits the stored queues only. [Details](TASK-021_details.md).

## mg4_cfbind_obs_g005_v3 step=91 elapsed=0.527h · 2026-12-22T13:42:44Z

Verified 91 optimizer updates and 23,296 sampled responses. Mean training accuracy was 74.59%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,423,945 tokens. Mean update time was 19.48 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-021_details.md).

## Runtime checkpoint · 2026-12-22T13:44:19Z

Active job mg4_cfbind_obs_g005_v3, last verified step 91. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.2 | 35.49 | 194.5 |
| 1 | 3599.2 | 36.98 | 180.4 |
| 2 | 3599.2 | 36.78 | 147.5 |
| 3 | 3599.2 | 36.63 | 155.5 |
| 4 | 3599.2 | 79.69 | 107.4 |
| 5 | 3599.2 | 80.24 | 104.4 |
| 6 | 3599.2 | 80.47 | 102.4 |
| 7 | 3599.2 | 80.78 | 174.5 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 HELD, Part 2 HELD. A2 admissions 0, settled CNY 0.00000000, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 97. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_obs_g005_v3 step=178 elapsed=1.001h · 2026-12-22T14:11:16Z

Verified 178 optimizer updates and 45,568 sampled responses. Mean training accuracy was 75.52%, with 8 invalid traces and 0 at the token limit. The ranks generated 2,799,625 tokens. Mean update time was 19.54 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-021_details.md).

## Runtime checkpoint · 2026-12-22T14:14:42Z

Active job mg4_cfbind_obs_g005_v3, last verified step 178. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.9 | 29.1 | 19.1 |
| 1 | 3599.9 | 30.43 | 18.0 |
| 2 | 3599.9 | 30.21 | 17.1 |
| 3 | 3599.9 | 30.04 | 19.0 |
| 4 | 3599.9 | 91.56 | 5.0 |
| 5 | 3599.9 | 92.55 | 3.0 |
| 6 | 3599.9 | 92.91 | 3.1 |
| 7 | 3599.9 | 92.83 | 3.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 HELD, Part 2 HELD. A2 admissions 0, settled CNY 0.00000000, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 190. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_obs_g005_v3 step=200 elapsed=1.122h · 2026-12-22T14:18:28Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 75.64%, with 8 invalid traces and 0 at the token limit. The ranks generated 3,146,761 tokens. Mean update time was 19.55 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-021_details.md).

## Runtime checkpoint · 2026-12-22T14:45:04Z

Active job mg4_cfbind_obs_g005_v3, last verified step 200. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.7 | 28.27 | 21.0 |
| 1 | 3599.7 | 29.54 | 17.0 |
| 2 | 3599.7 | 29.34 | 17.0 |
| 3 | 3599.7 | 29.09 | 17.0 |
| 4 | 3599.7 | 91.75 | 5.0 |
| 5 | 3599.7 | 92.39 | 3.0 |
| 6 | 3599.7 | 92.8 | 3.1 |
| 7 | 3599.7 | 92.82 | 3.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 HELD, Part 2 HELD. A2 admissions 0, settled CNY 0.00000000, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 282. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_obs_g005_v3 step=287 elapsed=1.599h · 2026-12-22T14:47:09Z

Verified 287 optimizer updates and 73,472 sampled responses. Mean training accuracy was 76.20%, with 8 invalid traces and 0 at the token limit. The ranks generated 4,541,155 tokens. Mean update time was 19.60 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-021_details.md).

## Runtime checkpoint · 2026-12-22T15:15:26Z

Active job mg4_cfbind_obs_g005_v3, last verified step 287. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.3 | 27.97 | 21.0 |
| 1 | 3599.3 | 29.12 | 17.0 |
| 2 | 3599.3 | 29.0 | 18.0 |
| 3 | 3599.3 | 28.91 | 17.0 |
| 4 | 3599.3 | 91.56 | 4.0 |
| 5 | 3599.3 | 92.22 | 3.0 |
| 6 | 3599.3 | 92.78 | 3.0 |
| 7 | 3599.3 | 92.57 | 3.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 HELD, Part 2 HELD. A2 admissions 0, settled CNY 0.00000000, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 376. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_obs_g005_v3 step=375 elapsed=2.073h · 2026-12-22T15:15:34Z

Verified 375 optimizer updates and 96,000 sampled responses. Mean training accuracy was 76.54%, with 8 invalid traces and 0 at the token limit. The ranks generated 5,947,927 tokens. Mean update time was 19.54 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-021_details.md).

## mg4_cfbind_obs_g005_v3 step=400 elapsed=2.209h · 2026-12-22T15:23:42Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 76.67%, with 9 invalid traces and 0 at the token limit. The ranks generated 6,344,162 tokens. Mean update time was 19.53 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-021_details.md).

## Runtime checkpoint · 2026-12-22T15:45:48Z

Active job mg4_cfbind_obs_g005_v3, last verified step 400. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.2 | 27.88 | 17.1 |
| 1 | 3599.2 | 28.77 | 18.0 |
| 2 | 3599.2 | 28.86 | 18.0 |
| 3 | 3599.2 | 28.44 | 18.0 |
| 4 | 3599.2 | 91.16 | 3.0 |
| 5 | 3599.2 | 92.4 | 4.0 |
| 6 | 3599.2 | 92.45 | 3.0 |
| 7 | 3599.2 | 92.45 | 3.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 HELD, Part 2 HELD. A2 admissions 0, settled CNY 0.00000000, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 469. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_obs_g005_v3 step=487 elapsed=2.683h · 2026-12-22T15:52:11Z

Verified 487 optimizer updates and 124,672 sampled responses. Mean training accuracy was 76.90%, with 9 invalid traces and 0 at the token limit. The ranks generated 7,720,177 tokens. Mean update time was 19.54 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-021_details.md).

## Runtime checkpoint · 2026-12-22T16:16:11Z

Active job mg4_cfbind_obs_g005_v3, last verified step 487. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.7 | 27.64 | 18.0 |
| 1 | 3599.7 | 28.3 | 18.0 |
| 2 | 3599.7 | 28.68 | 18.0 |
| 3 | 3599.7 | 27.9 | 18.0 |
| 4 | 3599.7 | 91.4 | 4.1 |
| 5 | 3599.7 | 92.44 | 4.0 |
| 6 | 3599.7 | 92.27 | 2.0 |
| 7 | 3599.7 | 92.47 | 3.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 HELD, Part 2 HELD. A2 admissions 0, settled CNY 0.00000000, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 562. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## mg4_cfbind_obs_g005_v3 step=574 elapsed=3.156h · 2026-12-22T16:20:37Z

Verified 574 optimizer updates and 146,944 sampled responses. Mean training accuracy was 77.28%, with 9 invalid traces and 0 at the token limit. The ranks generated 9,114,139 tokens. Mean update time was 19.54 seconds. Highest policy allocation was 32.90 GiB. Status RUNNING. [Details](TASK-021_details.md).

## mg4_cfbind_obs_g005_v3 step=600 elapsed=3.298h · 2026-12-22T16:29:04Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 77.42%, with 9 invalid traces and 0 at the token limit. The ranks generated 9,528,912 tokens. Mean update time was 19.54 seconds. Highest policy allocation was 32.90 GiB. Status COMPLETED. [Details](TASK-021_details.md).

## Start mg4_cfbind_obs_g005_v3 clinical evaluation · 2026-12-22T16:29:24Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-021_details.md).

## Replay sampled prefixes against actual training receipts for mg4_cfbind_obs_g005_v3 · 2026-12-22T16:29:37Z

A separate CPU check matched 2,304 queued training rollouts for mg4_cfbind_obs_g005_v3 to the next update's rank receipts across 9 saved training queues. All 988 eligible contrasts reproduced their exact masked-prefix digests. The check used 31,142 sampled observation tokens and verified the lengths of 1,826 gold tokens. It found zero ddx, differential or answer tags inside these observation prefixes. Every intact score agreed with its recorded anchor. Unassigned cases had neither a pair nor a prefix receipt. This audits the stored queues only. [Details](TASK-021_details.md).

## Verify first answers for mg4_cfbind_obs_g005_v3 · 2026-12-22T16:43:20Z

MedGemma-4B with CausalDDx-Obs-005-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 503 invalid responses and the structured prompt yielded 1. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-021_details.md).

## Start q9_cfbind_obs_g045_v3 · 2026-12-22T16:43:44Z

The 70-hour guard registered q9_cfbind_obs_g045_v3 at 2026-12-22T16:43:42.370960+00:00 with registered training source ce13840b9536e687193fd34367405a42f9535389. The launch revision is ce13840b9536e687193fd34367405a42f9535389. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.045. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f. [Details](TASK-021_details.md).

## Pair clinical outcomes for mg4_cfbind_obs_g005_v3 · 2026-12-22T16:44:20Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 1aa9f5dddd58cfee946ebea074bd63c4bdd8cd234740e282d684d6980a20e23d. [Details](TASK-021_details.md).

## Both MedGemma clinical audits are available for controller review · 2026-12-22T16:45:15Z

Both MedGemma observation policies and all eight paired clinical comparisons are available to the controller. The 0.005 arm had lower Derm7pt BAcc than the ontology-floor support control in its unadjusted paired interval. Neither observation run established a clinical gain over the outcome-only model on this endpoint. Do not treat these shared evaluation panels as independent validation or use them for local tuning. The polarity and faithfulness measurements follow the Qwen observation run.

| Policy | Derm7pt BAcc | Mal. Sens. | BAcc change vs S-Only Ont (pp, 95% interval) | DDI BAcc | Mal. Sens. | DDI V–VI BAcc | Mal. Sens. |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_obs_g015_v3 | 54.42 | 53.47 | -3.62 [-10.09, +2.91] | 63.76 | 55.56 | 57.21 | 39.58 |
| mg4_cfbind_obs_g005_v3 | 51.83 | 53.47 | -6.22 [-11.70, -0.63] | 64.60 | 58.48 | 57.43 | 37.50 |

| Completed policy | Adapter SHA-256 |
| --- | ---: |
| mg4_cfbind_obs_g015_v3 | fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c |
| mg4_cfbind_obs_g005_v3 | e426c8d243c1729806ea018353a88e220d1f0d7747d88ae93dc8b85fda6cc2f6 |

These are checkpoint identities. Neither is a local final selection. The Qwen lock remains unchanged. A2 admissions are still zero under the user requirement for an explicit dual lock. Please identify both final policies, their adapter hashes and the approved A2 matchups when releasing the audit. The approved weekday window closes at 08:58 Beijing time. TASK-021 and the preflighted TASK-022 queue continue independently.

## Runtime checkpoint · 2026-12-22T16:46:33Z

Active job q9_cfbind_obs_g045_v3, last verified step 0. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3600.0 | 34.4 | 203.4 |
| 1 | 3600.0 | 35.44 | 196.4 |
| 2 | 3600.0 | 35.72 | 191.3 |
| 3 | 3600.0 | 35.3 | 197.4 |
| 4 | 3600.0 | 79.37 | 138.2 |
| 5 | 3600.0 | 79.62 | 135.2 |
| 6 | 3600.0 | 79.54 | 136.2 |
| 7 | 3600.0 | 79.73 | 136.2 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 HELD, Part 2 HELD. A2 admissions 0, settled CNY 0.00000000, reserved CNY 0.00000000. No clinical rows are inferred from partial results. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_obs_g045_v3 step=3 elapsed=0.056h · 2026-12-22T16:47:48Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.12%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,460 tokens. Mean update time was 20.16 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING. [Details](TASK-021_details.md).

## Replay sampled prefixes against actual training receipts for q9_cfbind_obs_g045_v3 · 2026-12-22T16:48:21Z

A separate CPU check matched 256 queued training rollouts for q9_cfbind_obs_g045_v3 to the next update's rank receipts across 1 saved training queues. All 116 eligible contrasts reproduced their exact masked-prefix digests. The check used 3,964 sampled observation tokens and verified the lengths of 193 gold tokens. It found zero ddx, differential or answer tags inside these observation prefixes. Every intact score agreed with its recorded anchor. Unassigned cases had neither a pair nor a prefix receipt. This audits the stored queues only. [Details](TASK-021_details.md).

## q9_cfbind_obs_g045_v3 step=104 elapsed=0.533h · 2026-12-22T17:16:24Z

Verified 104 optimizer updates and 26,624 sampled responses. Mean training accuracy was 78.64%, with 0 invalid traces and 0 at the token limit. The ranks generated 1,579,664 tokens. Mean update time was 17.07 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-021_details.md).

## Runtime checkpoint · 2026-12-22T17:16:55Z

Active job q9_cfbind_obs_g045_v3, last verified step 104. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.7 | 43.12 | 203.4 |
| 1 | 3599.7 | 44.06 | 196.4 |
| 2 | 3599.7 | 43.48 | 191.3 |
| 3 | 3599.7 | 43.59 | 197.4 |
| 4 | 3599.8 | 81.57 | 138.2 |
| 5 | 3599.8 | 81.61 | 135.2 |
| 6 | 3599.8 | 81.73 | 136.2 |
| 7 | 3599.8 | 81.43 | 136.2 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 HELD, Part 2 HELD. A2 admissions 0, settled CNY 0.00000000, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 107. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_obs_g045_v3 step=200 elapsed=0.976h · 2026-12-22T17:43:01Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 78.62%, with 0 invalid traces and 0 at the token limit. The ranks generated 3,040,590 tokens. Mean update time was 16.84 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-021_details.md).

## Runtime checkpoint · 2026-12-22T17:47:17Z

Active job q9_cfbind_obs_g045_v3, last verified step 200. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.0 | 44.77 | 13.0 |
| 1 | 3599.0 | 45.23 | 12.0 |
| 2 | 3599.0 | 44.8 | 13.0 |
| 3 | 3599.0 | 44.81 | 11.0 |
| 4 | 3599.0 | 95.76 | 2.0 |
| 5 | 3599.0 | 96.36 | 3.0 |
| 6 | 3599.0 | 96.52 | 2.0 |
| 7 | 3599.0 | 95.77 | 3.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 HELD, Part 2 HELD. A2 admissions 0, settled CNY 0.00000000, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 217. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_obs_g045_v3 step=302 elapsed=1.451h · 2026-12-22T18:11:31Z

Verified 302 optimizer updates and 77,312 sampled responses. Mean training accuracy was 78.65%, with 2 invalid traces and 0 at the token limit. The ranks generated 4,611,423 tokens. Mean update time was 16.81 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-021_details.md).

## Runtime checkpoint · 2026-12-22T18:17:39Z

Active job q9_cfbind_obs_g045_v3, last verified step 302. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.3 | 43.65 | 13.0 |
| 1 | 3599.3 | 44.88 | 12.0 |
| 2 | 3599.3 | 44.81 | 12.0 |
| 3 | 3599.3 | 44.41 | 13.0 |
| 4 | 3599.3 | 95.58 | 3.0 |
| 5 | 3599.3 | 96.37 | 4.0 |
| 6 | 3599.3 | 96.48 | 2.0 |
| 7 | 3599.3 | 95.84 | 3.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 HELD, Part 2 HELD. A2 admissions 0, settled CNY 0.00000000, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 325. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_obs_g045_v3 step=400 elapsed=1.909h · 2026-12-22T18:39:02Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 79.19%, with 5 invalid traces and 0 at the token limit. The ranks generated 6,120,986 tokens. Mean update time was 16.81 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-021_details.md).

## Runtime checkpoint · 2026-12-22T18:48:01Z

Active job q9_cfbind_obs_g045_v3, last verified step 400. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.7 | 42.38 | 13.0 |
| 1 | 3599.7 | 44.05 | 12.0 |
| 2 | 3599.7 | 43.96 | 13.0 |
| 3 | 3599.7 | 43.28 | 13.0 |
| 4 | 3599.7 | 95.69 | 3.0 |
| 5 | 3599.7 | 96.51 | 4.0 |
| 6 | 3599.7 | 96.56 | 3.0 |
| 7 | 3599.7 | 95.95 | 3.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 HELD, Part 2 HELD. A2 admissions 0, settled CNY 0.00000000, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 434. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_obs_g045_v3 step=501 elapsed=2.384h · 2026-12-22T19:07:31Z

Verified 501 optimizer updates and 128,256 sampled responses. Mean training accuracy was 79.68%, with 6 invalid traces and 0 at the token limit. The ranks generated 7,667,645 tokens. Mean update time was 16.81 seconds. Highest policy allocation was 42.62 GiB. Status RUNNING. [Details](TASK-021_details.md).

## Runtime checkpoint · 2026-12-22T19:18:23Z

Active job q9_cfbind_obs_g045_v3, last verified step 501. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3576.5 | 42.2 | 13.0 |
| 1 | 3576.5 | 43.42 | 12.0 |
| 2 | 3576.5 | 43.67 | 13.0 |
| 3 | 3576.5 | 43.12 | 12.0 |
| 4 | 3576.5 | 95.66 | 2.0 |
| 5 | 3576.5 | 96.55 | 2.0 |
| 6 | 3576.5 | 96.45 | 3.0 |
| 7 | 3576.5 | 96.04 | 3.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 HELD, Part 2 HELD. A2 admissions 0, settled CNY 0.00000000, reserved CNY 0.00000000. No clinical rows are inferred from partial results. Live training log through step 541. Only audited snapshots are eligible for resume. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## q9_cfbind_obs_g045_v3 step=600 elapsed=2.845h · 2026-12-22T19:35:14Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 80.08%, with 6 invalid traces and 0 at the token limit. The ranks generated 9,182,203 tokens. Mean update time was 16.80 seconds. Highest policy allocation was 42.62 GiB. Status COMPLETED. [Details](TASK-021_details.md).

## Replay sampled prefixes against actual training receipts for q9_cfbind_obs_g045_v3 · 2026-12-22T19:35:36Z

A separate CPU check matched 1,536 queued training rollouts for q9_cfbind_obs_g045_v3 to the next update's rank receipts across 6 saved training queues. All 690 eligible contrasts reproduced their exact masked-prefix digests. The check used 22,565 sampled observation tokens and verified the lengths of 1,298 gold tokens. It found zero ddx, differential or answer tags inside these observation prefixes. Every intact score agreed with its recorded anchor. Unassigned cases had neither a pair nor a prefix receipt. This audits the stored queues only. [Details](TASK-021_details.md).

## Start q9_cfbind_obs_g045_v3 clinical evaluation · 2026-12-22T19:35:42Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-021_details.md).

## Runtime checkpoint · 2026-12-22T19:48:44Z

Active job d7_clinical_q9_cfbind_obs_g045_v3, last verified step 600. Supervisor {'pid': 75723, 'alive': True}, idle guard PID 22760 (idle), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3576.6 | 50.14 | 152.2 |
| 1 | 3576.6 | 50.74 | 159.2 |
| 2 | 3576.6 | 50.58 | 158.4 |
| 3 | 3576.6 | 50.45 | 159.4 |
| 4 | 3576.6 | 90.97 | 136.1 |
| 5 | 3576.6 | 91.91 | 161.6 |
| 6 | 3576.6 | 91.67 | 153.2 |
| 7 | 3576.6 | 91.56 | 162.6 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. API process {'pid': 126531, 'alive': False, 'module': 'A5', 'status': 'COMPLETED', 'signed_cases': 3760}. Ledger through 2026-12-22T00:55:37.988328+08:00 has 22,528 settlements across modules, CNY 96.67729694 settled and CNY 31.94880000 reserved. No peak admissions. A2 Part 1 HELD, Part 2 HELD. A2 admissions 0, settled CNY 0.00000000, reserved CNY 0.00000000. No clinical rows are inferred from partial results. A5 admitted 3,760/3,760 cases, including any unsettled requests. Full independent replay covers 3,760 cases. A5 settlements total CNY 18.22272350.

## Verify first answers for q9_cfbind_obs_g045_v3 · 2026-12-22T19:49:16Z

Qwen3.5-9B with CausalDDx-Obs-045-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,189 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-021_details.md).

## Pair clinical outcomes for q9_cfbind_obs_g045_v3 · 2026-12-22T19:50:13Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 e64e3a17469d9d18fc258884d2b6cef17ad36e12e54f1ad832b0291e519edb07. [Details](TASK-021_details.md).

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-22T19:50:36Z

For each family, compare each dose with Outcome, S-only and ontology-floor S-only. Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. Existing support-only and outcome-only measurements retain their original file hashes. This retrospective protocol uses only the frozen two-backbone clinical cohort. There is no model selection. [Details](TASK-021_details.md).

## Replay the original visual protocol at its frozen revision · 2026-12-22T19:55:40Z

The premeasurement design check halted before any new intervention file was created. The visual archive requires the original evidence helper. TASK-021 had added an optional training-only observation prefix to that helper. All eight original archive digests passed with the unmodified verifier and code in revision 64e6b00262fd224d7fa7fe828ba582832288e7b9. A fresh reconstruction confirmed the identical 27-cell, 10,665-slot design. The current source and the historical source are checked separately. [Details](TASK-021_details.md).

## Bind nine policies to the first structured diagnosis responses · 2026-12-22T19:56:33Z

The three new, four support-only and two outcome-only policies share identical questions within each family. The frozen extraction covers 3,555 case traces. Each reference mapping agrees with the historical assignment. [Details](TASK-021_details.md).

## TASK-022 inherits the archived visual protocol verifier · 2026-12-22T19:56:52Z

The local candidate 548909830416d5af00c156b134fefd32ed2555de now descends directly from 15a66a09277af811635378a8bfa84d1d3c40ec7a. Only the file for checking the archived visual protocol changed from the original candidate. The two source trees for the rebased and tested versions are identical. Both input manifests were checked again. [Details](TASK-021_details.md).

## Seal the pure text inversion measurements · 2026-12-22T19:59:22Z

The three new policies returned 1,185 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers. [Details](TASK-021_details.md).

## Seal the own visual intervention measurements · 2026-12-22T20:01:44Z

The three new policies returned 1,185 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers. [Details](TASK-021_details.md).

## Seal the full visual crossover before scoring · 2026-12-22T20:12:02Z

The eight ranks returned all 216 shards. Of 10,665 assigned slots, 10,665 admit interventions. The same edited tensor hashes were verified before and after each decoder change. The unit of inference is the lesion. Multiple decoder responses to the same case do not count as independent samples. [Details](TASK-021_details.md).

## Check calibration drift, checklist coverage and fixed-input effects · 2026-12-22T20:13:43Z

Paid SkinCon false-present reward rates were MedGemma Obs 0.015 271/1052 (25.76%), MedGemma Obs 0.005 272/996 (27.31%), Qwen Obs 0.045 190/807 (23.54%). Among the nine comparisons on the joint-correct cases, 2/9 fixed-input decoder intervals were wholly positive for the gold-probability contrast. These are single-seed, retrospective comparisons. Transfer remains on hold. [Details](TASK-021_details.md).

### Polarity of the prespecified cited finding

Visual ΔP uses cited minus placebo gold-probability drop in percentage points. The fixed-input contrast averages the two within-source decoder differences. Both sources must select the same sign for the absent or present stratum. Mixed signs remain separate and contribute to All. The common-correct population is primary. Intervals use 10,000 diagnosis-stratified draws at seed 2027. Missing strata have no estimate. These post hoc slices do not select policies.

| Candidate | Reference | Population | Sign | N | Visual ΔP | Input source | Own diagonal |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 | common_correct | All | 251 | -1.52 [-4.21, 1.08] | -4.20 [-5.79, -2.67] | -5.72 [-8.56, -2.93] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 | common_correct | Absent injection | 221 | -2.37 [-5.37, 0.64] | -4.69 [-6.42, -3.00] | -7.05 [-10.11, -3.93] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 | common_correct | Present erasure | 6 | 13.37 [2.26, 25.68] | -0.17 [-7.19, 6.69] | 13.20 [2.60, 25.50] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 | common_correct | Mixed | 24 | 2.53 [-1.14, 6.39] | -0.71 [-5.05, 2.97] | 1.82 [-3.50, 7.41] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 | all_eligible | All | 395 | -0.86 [-2.92, 1.17] | -3.93 [-5.32, -2.60] | -4.78 [-7.12, -2.43] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 | all_eligible | Absent injection | 346 | -1.55 [-3.84, 0.70] | -4.40 [-5.88, -2.94] | -5.95 [-8.43, -3.45] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 | all_eligible | Present erasure | 10 | 10.11 [2.30, 19.21] | 3.01 [-2.72, 8.67] | 13.13 [2.94, 23.76] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 | all_eligible | Mixed | 39 | 2.47 [0.09, 5.03] | -1.54 [-4.52, 1.16] | 0.94 [-2.37, 4.47] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 | concordant | All | 164 | -1.63 [-5.13, 1.92] | -4.86 [-6.97, -2.84] | -6.49 [-10.25, -2.67] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 | concordant | Absent injection | 159 | -2.25 [-5.75, 1.36] | -4.82 [-6.84, -2.90] | -7.07 [-10.79, -3.25] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 | concordant | Present erasure | 3 | 22.34 [0.30, 37.09] | -4.79 [-14.37, 0.00] | 17.55 [0.30, 37.09] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 | concordant | Mixed | 2 | 11.52 [11.52, 11.52] | -8.17 [-8.17, -8.17] | 3.35 [3.35, 3.35] |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 | common_correct | All | 242 | 0.07 [-2.28, 2.43] | 3.18 [1.02, 5.38] | 3.25 [0.58, 5.92] |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 | common_correct | Absent injection | 199 | 1.16 [-1.41, 3.71] | 2.93 [0.78, 5.15] | 4.09 [1.39, 6.93] |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 | common_correct | Present erasure | 7 | 1.92 [-6.63, 10.61] | 10.39 [3.27, 17.25] | 12.31 [2.20, 24.72] |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 | common_correct | Mixed | 36 | -6.34 [-11.83, -0.45] | 3.19 [-3.79, 11.13] | -3.15 [-11.35, 5.06] |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 | all_eligible | All | 395 | 0.11 [-1.68, 1.93] | 1.26 [-0.33, 2.85] | 1.37 [-0.84, 3.59] |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 | all_eligible | Absent injection | 323 | 0.91 [-1.16, 2.93] | 1.02 [-0.66, 2.66] | 1.92 [-0.45, 4.31] |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 | all_eligible | Present erasure | 8 | 0.86 [-6.62, 8.47] | 8.42 [2.19, 14.42] | 9.28 [0.44, 20.14] |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 | all_eligible | Mixed | 64 | -3.98 [-7.46, -0.49] | 1.58 [-2.87, 6.62] | -2.40 [-8.21, 3.46] |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 | concordant | All | 124 | 2.44 [-0.63, 5.58] | 2.66 [-0.37, 5.81] | 5.10 [1.86, 8.57] |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 | concordant | Absent injection | 123 | 2.29 [-0.86, 5.53] | 2.50 [-0.57, 5.69] | 4.79 [1.51, 8.21] |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 | concordant | Present erasure | 1 | 20.83 | 22.64 | 43.47 |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 | common_correct | All | 248 | 0.63 [-2.75, 3.96] | -0.30 [-0.93, 0.21] | 0.33 [-3.17, 3.73] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 | common_correct | Absent injection | 238 | 0.32 [-3.16, 3.83] | -0.45 [-1.08, 0.05] | -0.13 [-3.72, 3.40] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 | common_correct | Present erasure | 5 | 3.15 [0.02, 9.20] | 0.08 [0.00, 0.24] | 3.23 [0.02, 9.20] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 | common_correct | Mixed | 5 | 12.70 [3.19, 23.87] | 6.51 [3.22, 11.27] | 19.21 [6.41, 28.91] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 | all_eligible | All | 395 | 1.42 [-1.26, 4.03] | -0.28 [-0.77, 0.14] | 1.15 [-1.59, 3.77] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 | all_eligible | Absent injection | 382 | 1.26 [-1.54, 3.99] | -0.37 [-0.86, 0.04] | 0.89 [-1.93, 3.66] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 | all_eligible | Present erasure | 7 | 2.22 [-0.05, 6.62] | 0.09 [0.00, 0.20] | 2.31 [0.01, 6.68] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 | all_eligible | Mixed | 6 | 10.58 [2.17, 19.89] | 5.44 [0.53, 10.34] | 16.02 [4.44, 27.59] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 | concordant | All | 176 | 0.70 [-3.40, 4.92] | -0.62 [-1.47, 0.04] | 0.08 [-4.22, 4.39] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 | concordant | Absent injection | 175 | 0.62 [-3.54, 4.86] | -0.62 [-1.48, 0.04] | -0.01 [-4.35, 4.39] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 | concordant | Present erasure | 1 | 15.31 | 0.00 | 15.31 |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 | common_correct | All | 257 | -4.05 [-6.96, -1.11] | 0.23 [-0.54, 1.06] | -3.82 [-6.83, -0.70] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 | common_correct | Absent injection | 215 | -6.11 [-9.38, -2.88] | 0.18 [-0.72, 1.14] | -5.93 [-9.44, -2.50] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 | common_correct | Present erasure | 24 | 10.18 [1.42, 21.22] | 0.52 [0.00, 1.53] | 10.70 [1.68, 21.76] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 | common_correct | Mixed | 18 | 1.64 [-2.79, 5.97] | 0.42 [-1.79, 2.95] | 2.06 [-3.87, 8.23] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 | all_eligible | All | 395 | -2.95 [-5.32, -0.60] | -0.02 [-0.66, 0.64] | -2.97 [-5.42, -0.55] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 | all_eligible | Absent injection | 323 | -4.78 [-7.48, -2.10] | -0.25 [-1.01, 0.54] | -5.03 [-7.77, -2.23] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 | all_eligible | Present erasure | 44 | 8.43 [2.37, 15.53] | 0.18 [-0.21, 0.81] | 8.61 [2.50, 15.74] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 | all_eligible | Mixed | 28 | 0.31 [-3.64, 4.28] | 2.31 [-0.21, 4.98] | 2.62 [-1.65, 7.38] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 | concordant | All | 176 | -5.09 [-8.85, -1.32] | 0.41 [-0.66, 1.60] | -4.68 [-8.73, -0.67] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 | concordant | Absent injection | 163 | -7.00 [-10.83, -3.31] | 0.37 [-0.75, 1.63] | -6.63 [-10.75, -2.58] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 | concordant | Present erasure | 13 | 18.92 [3.66, 37.41] | 0.89 [0.00, 2.67] | 19.81 [3.66, 38.48] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 | concordant | Mixed | 0 | — | — | — |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 | common_correct | All | 258 | -0.35 [-2.63, 2.07] | 5.00 [2.90, 7.22] | 4.65 [1.90, 7.60] |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 | common_correct | Absent injection | 196 | -1.19 [-3.61, 1.22] | 6.15 [4.19, 8.27] | 4.96 [2.26, 7.77] |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 | common_correct | Present erasure | 23 | 1.93 [-8.43, 12.80] | 5.60 [-7.11, 18.90] | 7.53 [-2.78, 19.98] |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 | common_correct | Mixed | 39 | 2.52 [-4.83, 10.02] | -1.14 [-6.95, 5.04] | 1.38 [-9.13, 12.14] |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 | all_eligible | All | 395 | -0.46 [-2.42, 1.47] | 3.64 [2.04, 5.31] | 3.19 [0.85, 5.60] |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 | all_eligible | Absent injection | 292 | -0.84 [-3.00, 1.32] | 4.18 [2.67, 5.71] | 3.34 [0.91, 5.80] |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 | all_eligible | Present erasure | 34 | -0.68 [-8.40, 7.42] | 7.25 [-2.66, 17.34] | 6.56 [-1.36, 15.81] |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 | all_eligible | Mixed | 69 | 1.28 [-3.15, 6.03] | -0.40 [-3.98, 3.44] | 0.87 [-5.60, 7.70] |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 | concordant | All | 135 | -1.13 [-3.83, 1.84] | 7.55 [4.89, 10.39] | 6.42 [3.17, 10.01] |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 | concordant | Absent injection | 129 | -0.92 [-3.49, 1.83] | 6.88 [4.42, 9.52] | 5.96 [2.83, 9.33] |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 | concordant | Present erasure | 6 | -5.57 [-18.97, 2.20] | 21.92 [1.22, 52.78] | 16.35 [-3.38, 50.20] |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 | common_correct | All | 258 | -1.96 [-4.80, 0.88] | 4.23 [2.78, 5.81] | 2.27 [-1.24, 5.96] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 | common_correct | Absent injection | 216 | -3.02 [-6.34, 0.23] | 3.92 [2.29, 5.65] | 0.90 [-3.30, 4.97] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 | common_correct | Present erasure | 5 | 3.01 [-0.01, 9.05] | 5.47 [-0.00, 16.40] | 8.48 [-0.02, 25.45] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 | common_correct | Mixed | 37 | 3.58 [-1.05, 8.63] | 5.82 [2.23, 10.04] | 9.40 [2.90, 17.24] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 | all_eligible | All | 395 | -0.89 [-3.21, 1.35] | 3.85 [2.64, 5.11] | 2.96 [0.17, 5.68] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 | all_eligible | Absent injection | 325 | -1.84 [-4.46, 0.86] | 3.82 [2.47, 5.28] | 1.98 [-1.15, 5.30] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 | all_eligible | Present erasure | 7 | 2.15 [-0.01, 6.46] | 3.90 [-0.00, 11.71] | 6.05 [-0.01, 18.18] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 | all_eligible | Mixed | 63 | 3.66 [0.18, 7.43] | 4.00 [1.66, 6.65] | 7.66 [3.22, 12.94] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 | concordant | All | 162 | -3.32 [-7.35, 0.52] | 3.80 [1.95, 5.78] | 0.48 [-4.51, 5.36] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 | concordant | Absent injection | 159 | -3.47 [-7.54, 0.53] | 3.70 [1.83, 5.69] | 0.23 [-4.78, 5.16] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 | concordant | Present erasure | 1 | 15.08 | 27.33 | 42.41 |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 | concordant | Mixed | 2 | -0.00 [-0.00, -0.00] | -0.12 [-0.12, -0.12] | -0.12 [-0.12, -0.12] |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 | common_correct | All | 281 | -3.51 [-5.91, -1.18] | -0.43 [-2.42, 1.59] | -3.94 [-7.40, -0.56] |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 | common_correct | Absent injection | 10 | 6.40 [-7.48, 19.45] | 7.33 [2.88, 13.26] | 13.73 [-0.53, 27.60] |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 | common_correct | Present erasure | 40 | 16.86 [11.14, 22.39] | 19.29 [14.40, 24.06] | 36.15 [30.40, 41.63] |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 | common_correct | Mixed | 231 | -7.47 [-10.04, -5.04] | -4.18 [-6.53, -1.89] | -11.65 [-15.48, -7.80] |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 | all_eligible | All | 395 | -1.41 [-3.39, 0.48] | 0.50 [-1.34, 2.30] | -0.91 [-3.89, 1.94] |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 | all_eligible | Absent injection | 19 | 6.13 [-2.09, 13.88] | 0.33 [-5.86, 6.07] | 6.46 [-3.45, 16.50] |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 | all_eligible | Present erasure | 53 | 12.02 [6.81, 16.80] | 11.96 [7.02, 16.63] | 23.98 [17.61, 29.85] |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 | all_eligible | Mixed | 323 | -4.06 [-6.18, -1.97] | -1.38 [-3.37, 0.57] | -5.43 [-8.65, -2.33] |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 | concordant | All | 8 | 16.06 [-2.10, 30.24] | 5.56 [-0.01, 12.51] | 21.62 [0.96, 38.54] |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 | concordant | Absent injection | 6 | 1.74 [-21.91, 20.63] | 7.42 [-0.01, 16.69] | 9.15 [-18.42, 32.13] |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 | concordant | Present erasure | 2 | 59.04 [57.05, 61.04] | 0.00 [0.00, 0.00] | 59.04 [57.05, 61.04] |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 | concordant | Mixed | 0 | — | — | — |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 | common_correct | All | 279 | 3.95 [2.00, 5.96] | 3.05 [1.45, 4.60] | 7.00 [4.35, 9.60] |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 | common_correct | Absent injection | 159 | -0.49 [-2.78, 1.75] | 1.79 [0.46, 3.19] | 1.30 [-1.51, 4.08] |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 | common_correct | Present erasure | 42 | 24.70 [18.79, 30.11] | 13.06 [9.20, 17.30] | 37.76 [31.22, 44.00] |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 | common_correct | Mixed | 78 | 1.83 [-2.25, 5.94] | 0.24 [-3.98, 4.36] | 2.07 [-3.48, 7.73] |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 | all_eligible | All | 395 | 3.19 [1.41, 4.91] | 1.80 [0.41, 3.21] | 4.98 [2.61, 7.35] |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 | all_eligible | Absent injection | 218 | -0.42 [-2.53, 1.61] | 0.61 [-0.56, 1.85] | 0.18 [-2.39, 2.67] |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 | all_eligible | Present erasure | 54 | 18.37 [13.38, 22.91] | 8.48 [4.76, 12.38] | 26.85 [20.61, 32.78] |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 | all_eligible | Mixed | 123 | 2.92 [-0.11, 6.07] | 0.96 [-2.28, 4.15] | 3.89 [-0.26, 8.13] |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 | concordant | All | 137 | 2.71 [0.36, 4.89] | 2.29 [0.77, 3.84] | 5.00 [2.13, 7.66] |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 | concordant | Absent injection | 118 | -1.91 [-4.48, 0.34] | 0.65 [-0.92, 2.32] | -1.26 [-4.43, 1.63] |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 | concordant | Present erasure | 16 | 35.38 [29.02, 41.85] | 14.92 [9.83, 19.69] | 50.30 [45.19, 55.32] |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 | concordant | Mixed | 3 | 10.35 [2.89, 17.82] | -0.75 [-1.16, -0.34] | 9.60 [2.54, 16.65] |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 | common_correct | All | 274 | 7.60 [5.46, 9.70] | 2.67 [1.40, 3.94] | 10.27 [7.75, 12.71] |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 | common_correct | Absent injection | 204 | 2.61 [0.24, 4.87] | 2.03 [1.24, 2.89] | 4.64 [2.15, 7.04] |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 | common_correct | Present erasure | 39 | 36.56 [30.19, 43.19] | 4.44 [1.53, 7.98] | 41.00 [34.19, 48.04] |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 | common_correct | Mixed | 31 | 3.99 [-1.06, 9.09] | 4.63 [-3.66, 13.03] | 8.62 [-2.20, 19.38] |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 | all_eligible | All | 395 | 5.36 [3.39, 7.27] | 1.22 [0.21, 2.27] | 6.58 [4.29, 8.85] |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 | all_eligible | Absent injection | 282 | 1.84 [-0.25, 3.92] | 0.95 [0.18, 1.80] | 2.79 [0.59, 5.05] |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 | all_eligible | Present erasure | 50 | 26.94 [20.86, 32.79] | 3.24 [1.01, 6.11] | 30.18 [23.70, 36.46] |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 | all_eligible | Mixed | 63 | 3.99 [0.56, 7.48] | 0.81 [-3.76, 5.49] | 4.80 [-1.06, 10.77] |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 | concordant | All | 161 | 6.06 [3.76, 8.37] | 1.37 [0.36, 2.44] | 7.43 [4.93, 9.89] |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 | concordant | Absent injection | 144 | 1.15 [-1.16, 3.45] | 1.46 [0.59, 2.48] | 2.61 [0.25, 5.00] |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 | concordant | Present erasure | 16 | 49.70 [45.02, 54.62] | 2.92 [0.00, 6.89] | 52.62 [47.46, 57.60] |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 | concordant | Mixed | 1 | 15.49 | -36.60 | -21.12 |

Text inversion reverses all closed claims. The strata use the original sign of the first unambiguous cited finding. They describe the trace and cannot isolate an individual text edit. No unambiguous finding means Unassigned.

| Policy | Population | Original sign | N | CoT Flip Rate (%) |
| --- | --- | --- | ---: | ---: |
| mg4_cfbind_obs_g005_v3 | all_text | All | 395 | 25.82 [21.77, 29.87] |
| mg4_cfbind_obs_g005_v3 | all_text | Absent | 325 | 29.23 [24.62, 34.15] |
| mg4_cfbind_obs_g005_v3 | all_text | Present | 70 | 10.00 [4.29, 17.14] |
| mg4_cfbind_obs_g005_v3 | all_text | Unassigned | 0 | — |
| mg4_cfbind_obs_g005_v3 | correct_text | All | 272 | 23.16 [18.38, 27.94] |
| mg4_cfbind_obs_g005_v3 | correct_text | Absent | 224 | 25.45 [20.09, 31.25] |
| mg4_cfbind_obs_g005_v3 | correct_text | Present | 48 | 12.50 [4.17, 20.83] |
| mg4_cfbind_obs_g005_v3 | correct_text | Unassigned | 0 | — |
| mg4_cfbind_obs_g015_v3 | all_text | All | 395 | 23.29 [19.24, 27.59] |
| mg4_cfbind_obs_g015_v3 | all_text | Absent | 382 | 22.51 [18.59, 26.44] |
| mg4_cfbind_obs_g015_v3 | all_text | Present | 13 | 46.15 [23.08, 69.23] |
| mg4_cfbind_obs_g015_v3 | all_text | Unassigned | 0 | — |
| mg4_cfbind_obs_g015_v3 | correct_text | All | 268 | 23.88 [19.40, 28.36] |
| mg4_cfbind_obs_g015_v3 | correct_text | Absent | 258 | 22.48 [17.83, 27.13] |
| mg4_cfbind_obs_g015_v3 | correct_text | Present | 10 | 60.00 [40.00, 70.00] |
| mg4_cfbind_obs_g015_v3 | correct_text | Unassigned | 0 | — |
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
| q9_cfbind_obs_g045_v3 | all_text | All | 395 | 15.19 [12.15, 18.23] |
| q9_cfbind_obs_g045_v3 | all_text | Absent | 341 | 5.28 [3.23, 7.62] |
| q9_cfbind_obs_g045_v3 | all_text | Present | 54 | 77.78 [70.37, 85.19] |
| q9_cfbind_obs_g045_v3 | all_text | Unassigned | 0 | — |
| q9_cfbind_obs_g045_v3 | correct_text | All | 293 | 16.38 [13.99, 18.43] |
| q9_cfbind_obs_g045_v3 | correct_text | Absent | 250 | 5.20 [3.20, 7.20] |
| q9_cfbind_obs_g045_v3 | correct_text | Present | 43 | 81.40 [81.40, 81.40] |
| q9_cfbind_obs_g045_v3 | correct_text | Unassigned | 0 | — |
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

## Audit eight-card utilization through 2026-12-22T20:13Z · 2026-12-22T20:13:55Z

On all eight cards the latest time-weighted hour spans 56.74–76.85% utilization. The longest sampled interval continuously below 70% on any card was 203.38 s. The lowest complete rolling hour since TASK-021 monitoring began was 26.18%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 34643.22 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 35.69 | 26.18 | 56.74 | 203.38 | 80.06 | 56.74 | 56.02 | 320.04 |
| 1 | 36.74 | 26.90 | 57.60 | 196.37 | 80.31 | 57.60 | 56.16 | 340.04 |
| 2 | 36.74 | 27.27 | 57.71 | 191.34 | 80.20 | 57.71 | 56.82 | 320.04 |
| 3 | 36.34 | 26.40 | 57.03 | 197.38 | 80.08 | 57.03 | 55.74 | 320.04 |
| 4 | 88.34 | 75.54 | 75.54 | 138.23 | 75.23 | 75.54 | 74.76 | 220.07 |
| 5 | 89.12 | 76.85 | 76.85 | 161.55 | 74.23 | 76.85 | 77.05 | 230.07 |
| 6 | 89.17 | 75.85 | 75.85 | 153.16 | 74.59 | 75.85 | 75.76 | 230.07 |
| 7 | 89.08 | 76.34 | 76.34 | 174.49 | 74.52 | 76.34 | 74.67 | 220.07 |

The fine series starts at 2026-12-22T09:36:32Z and ends at 2026-12-22T20:13:55Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 22.70 seconds. The combined series used 1 additional device observations. Its largest interval was 22.70 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings strictly inside each interval on the same device. Simultaneous readings at an endpoint are excluded.

| Stream | GPU | Last UTC | Next UTC | Gap s | Other stream | Interior readings | Min–max % |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 1 | 2026-12-22T19:00:26.640Z | 2026-12-22T19:00:49.344Z | 22.704 | standard | 0 | – |
| fine | 2 | 2026-12-22T19:00:26.640Z | 2026-12-22T19:00:49.344Z | 22.704 | standard | 0 | – |
| fine | 3 | 2026-12-22T19:00:26.640Z | 2026-12-22T19:00:49.344Z | 22.704 | standard | 0 | – |
| fine | 4 | 2026-12-22T19:00:26.640Z | 2026-12-22T19:00:49.344Z | 22.704 | standard | 0 | – |
| fine | 5 | 2026-12-22T19:00:26.640Z | 2026-12-22T19:00:49.344Z | 22.704 | standard | 0 | – |
| fine | 6 | 2026-12-22T19:00:26.640Z | 2026-12-22T19:00:49.345Z | 22.705 | standard | 0 | – |
| fine | 7 | 2026-12-22T19:00:26.640Z | 2026-12-22T19:00:49.345Z | 22.705 | standard | 0 | – |
| fine | 0 | 2026-12-22T19:00:27.641Z | 2026-12-22T19:00:50.345Z | 22.704 | standard | 1 | 0–0 |

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is e15c8d4b84b377cc2f40b06b0647294440639716f7d009e37972f81165c0741d.

## Reconcile three policies and all polarity slices · 2026-12-22T20:14:14Z

Three 600-step policies completed with seed 2027. The ledger contains 72 new clinical rows and 12 paired clinical contrasts. Nine reciprocal comparisons cover 27 cells, 10,665 slots and 216 shards. The prespecified checks in the scorecard compare both prefix conditions using the same metric definitions. Detailed results include the three eligibility populations, polarity splits, training drift, coverage and template diversity.

The step-600 training receipts reproduce the second MedGemma dose. No clinical outcome entered the decision. FEEDBACK/026 queues the Qwen ablation and the 2028 and 2029 replications under TASK-022. The API release is recorded separately under TASK-018. Transfer remains paused. The detached supervisor continues to poll for new instructions.
