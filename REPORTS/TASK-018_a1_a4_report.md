# TASK-018 · Training controls and external reference

## Unified Canonical Scorecard

### A1 · Training controls on common answered findings

All values are percentages on explicit training annotations with answers from all three readers. The external reader had lower Pos. F1 and Neg. Spec. on each of the three domains. The two local SFT models were trained on these sources. Selective coverage and training exposure preclude conclusions about generalization.

| Training reader | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon Pos. F1 | SkinCon Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B | 77.37 | 95.01 | 74.45 | 83.10 | 97.67 | 99.85 |
| MedGemma-4B | 63.10 | 92.44 | 71.92 | 81.15 | 95.35 | 99.55 |
| deepseek-flash | 54.97 | 60.32 | 61.00 | 67.63 | 69.23 | 97.75 |

### A4 · External clinical reference

First answers in percent. Checklist and SkinCon use packed questions. The other panels use raw prompts. Invalid responses count as errors. No endpoint informed training or selection.

| Model | Policy | Derm7pt BAcc | Derm7pt Mal. Sens. | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| deepseek-flash | Zero-shot | 37.17 | 58.42 | 57.37 | 59.06 | 48.53 | 35.42 | 76.57 | 73.27 | 53.33 |

| Model | Policy | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| deepseek-flash | Zero-shot | 49.92 | 68.05 | 25.28 | 76.46 | 27.61 | 75.19 | 11.34 | 81.06 | 48.78 | 92.45 |

### A2 · Blind audit

| Backbone | Control | Paired cases | Blind Win Rate (%) | Clinical Score (1–5) | Control score (1–5) |
| --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B | Outcome | 1,939/1,989 | 25.37 [23.52, 27.28] | 3.23 [3.20, 3.25] | 3.13 [3.10, 3.15] |
| Qwen3.5-9B | Occlusion | 1,920/1,989 | 42.14 [40.21, 44.11] | 3.29 [3.27, 3.31] | 3.02 [2.99, 3.05] |
| Qwen3.5-9B | S-Only Ont | 1,922/1,989 | 13.79 [12.28, 15.35] | 3.17 [3.14, 3.19] | 3.15 [3.13, 3.18] |
| MedGemma-4B | Outcome | 1,914/1,989 | 26.18 [24.35, 28.06] | 3.14 [3.11, 3.17] | 3.11 [3.08, 3.13] |
| MedGemma-4B | Occlusion | 1,850/1,989 | 70.16 [68.27, 72.05] | 3.29 [3.26, 3.31] | 2.26 [2.23, 2.29] |

The blinded reader is deepseek-flash. Percentages include ties in the denominator. The four rubric dimensions and both positions receive equal weight within a case. Brackets give 95% case bootstrap intervals. A dash denotes unavailable data. [Paired review, subgroup estimates and coverage](TASK-018_a2_blind_judge.md).

## Engineering log and audit appendix

## A1 · Frozen local readers · 2026-12-20T07:55:24Z

These in-sample diagnostics use 2,778 labelled training cases. The 341 Derm7pt cases contribute 2,387 explicit findings, the 1,968 SkinCon cases 74,784 and the 469 IU-Xray cases 841. The other chest observations have no binary target. Repeated questions and multiple views do not multiply a case. The 9,600 Derm1M images have no controls here. No external teacher was called. These figures cannot establish generalization or change the policy.

For each known training finding we compare the two frozen support values S(+1) and S(−1). Here S(s) = min(s × binary, s × native). The larger value determines the sign. A tie is an abstention. We fitted no thresholds. A separate replay classified by the sign of binary plus native, reconstructed all confusion matrices and matched all 16 rows against scikit-learn to less than 1e−12. This rule describes annotation accuracy and does not reproduce a reward threshold.

All metrics are percentages among answered findings. Present precision uses TP/(TP+FP) and specificity uses TN/(TN+FP). Macro-F1 averages the positive and negative class F1. Mean concept Pos F1 assigns equal weight to each domain-specific concept with at least one answered positive reference. Pooled metrics weight each known answered finding equally before scoring, so SkinCon dominates the pool.

### Common answered findings

| Train panel | SFT | Answered / known | Present precision | Neg. Spec. | Pos F1 | Macro-F1 | Mean concept Pos F1 | Concepts |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | q9 | 2,353/2,387 | 81.09 | 94.77 | 76.54 | 84.89 | 73.62 | 7 |
| Derm7pt | mg4 | 2,353/2,387 | 67.09 | 91.37 | 61.54 | 75.40 | 54.94 | 7 |
| SkinCon | q9 | 74,345/74,784 | 47.44 | 91.65 | 63.13 | 79.28 | 35.23 | 38 |
| SkinCon | mg4 | 74,345/74,784 | 44.37 | 90.74 | 59.96 | 77.40 | 29.42 | 38 |
| IU-Xray | q9 | 841/841 | 98.36 | 99.72 | 97.17 | 98.34 | 95.24 | 13 |
| IU-Xray | mg4 | 841/841 | 95.90 | 99.30 | 94.74 | 96.92 | 81.83 | 13 |
| Pooled | q9 | 77,539/78,012 | 49.43 | 91.81 | 64.40 | 79.90 | 53.31 | 58 |
| Pooled | mg4 | 77,539/78,012 | 45.78 | 90.84 | 60.52 | 77.63 | 44.25 | 58 |

### Each reader's coverage

| Train panel | SFT | Answered / known | Present precision | Neg. Spec. | Pos F1 | Macro-F1 | Mean concept Pos F1 | Concepts |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | q9 | 2,372/2,387 | 81.23 | 94.73 | 76.54 | 84.83 | 73.61 | 7 |
| Derm7pt | mg4 | 2,367/2,387 | 66.53 | 91.12 | 60.98 | 74.98 | 54.38 | 7 |
| SkinCon | q9 | 74,534/74,784 | 47.24 | 91.59 | 62.93 | 79.15 | 35.17 | 38 |
| SkinCon | mg4 | 74,594/74,784 | 44.04 | 90.61 | 59.63 | 77.20 | 29.36 | 38 |
| IU-Xray | q9 | 841/841 | 98.36 | 99.72 | 97.17 | 98.34 | 95.24 | 13 |
| IU-Xray | mg4 | 841/841 | 95.90 | 99.30 | 94.74 | 96.92 | 81.83 | 13 |
| Pooled | q9 | 77,747/78,012 | 49.26 | 91.75 | 64.22 | 79.79 | 53.27 | 58 |
| Pooled | mg4 | 77,802/78,012 | 45.44 | 90.71 | 60.18 | 77.42 | 44.14 | 58 |

The Qwen reader abstained on 35 known positives and 230 known negatives. MedGemma abstained on 30 and 180, respectively. A future teacher comparison must recompute the intersection with that teacher, preserving unknown gold labels and omitted teacher findings as missing. The present comparison concerns only the two local readers.

### Reproducibility

Code 51bc07715e380ef327d79f60e703303df13a287c. Both support archives were checked against the frozen training manifests. Label digest 8b412c48d0d274d8258e9dc4e712af1ffb03e457f5dba0e3ebb4fd8f00025a39. Aggregate digest 9b6ab62e4ac5766ad900505f74dd29e5f4ad98db3a83d1f27dc81e131a705516. Verification script digest 790f469571dc916fe22d94421fb6b683762bf670d2cfa258b299c3032b0f4445. The committed audit script emits only aggregate counts and metrics. All 18 dedicated tests passed.

| Job | Guard SHA-256 | Log SHA-256 |
| --- | ---: | ---: |
| support_control_tests | 2ae89442a8a4a39c0ba3f272e350635ec858c174cb9c19628f15df385d68c090 | 88291c6407affd4af87dce96b7e13e6448bd8633f28eea51148711b9b0ddb10c |
| support_control_replay | fb49ca6127c3feb16a3d138cdae5cb53e26e6863f0c97db56fe2d02b2ab8ae42 | b64a19adbdd5c8804b8262a95e9e2be1329623b15a43c99997d7ec06e68b0c41 |
| training_support_controls | 806f924b2236792d716b39f46b7d10c544b95e4e033d8d16badbb65586344271 | b64a19adbdd5c8804b8262a95e9e2be1329623b15a43c99997d7ec06e68b0c41 |
| support_independent | c0c2ea7a16ff9074e48400bda59a54a1d1f3c79a4853b7ae421e2fe2e3c71d55 | c1fc699f5edbb441fd9733053aade12007d9ec9d2c8122561600488f78cc79f1 |

| Cohort | Passed | Log SHA-256 |
| --- | ---: | ---: |
| derm7pt_acl_v1 | 1760 | d07a906a06dcbc49d74c02365d624f001443f3a5f377cb70102316bf759206fe |
| derm7pt_v1 | 1759 | 67f73cb47da4cd2b6d5092087b38c572db8fbb837fb99694f3d92b46d713c3ff |
| train_filtered_v1 | 1759 | 91d7c4acc552927563fda258de0d397a3a54a0730768f7d5ca83ec0be50dbc6d |
| original | 1759 | 9163d8c27ecf928bde208859b64edba74149ad77545f3f82bfb1f3c982020961 |

## A4 · External reference

No requests or results. No external processing or billing has occurred.


## Register the unified endpoint contract · 2026-12-20T08:04:37Z

[Feedback 020](../FEEDBACK/020_unified_metric_contract.md) fixes the primary columns across both backbones. The shared renderer reconstructs 19 endpoints from ten clinical slices and uses the fixed-input decoder effect on common-correct cases. Secondary metrics remain in the audit records. Training order, model selection rules and the frozen v2 manuscript are unchanged. The audit passed all 17 dedicated tests and 1777 ACL regression tests. Code 6ab3b2334fb21119a1326763589b620623273acd. Contract SHA-256 681529184a7e18b98b9c3289fd7c17d0c4f76e3a855d0e7fb0ee035c24479d44.

## External processing authorization · 2026-12-20T08:06:55Z

The project lead confirmed TASK-018 data transfer to DeepSeek and the CNY 280 cumulative ceiling in the active session. The amount includes the single-image verification. Only deepseek-flash is eligible. All workers use the restricted Asia/Shanghai windows and the shared reservation ledger. No image or service credential belongs in Git. A1 must begin with one training view before any parallel traffic. A4 follows A1. A5 depends on the candidate runs, and A2 still requires an explicit final adapter lock. Feedback 020 changed the metric contract only.

## Register the A4 first-answer protocol · 2026-12-20T08:27:57Z

No A4 prediction has been requested. The A1 control replay rebuilt all first 1,000 request IDs and matched the 16 pilot records. One ID in that prefix remains reserved without an authenticated response. The current signed cost snapshot covers 2,408 A1 settlements, including verification, totalling CNY 10.97729776. Open reservations number 17. No peak-window requests. Ledger prefix 4e36141ede1a754f35f961ded57f68041f448e5e0f4fd8b1fb3479a916ceb9d6 over 1,621,642 bytes.

A local construction check reproduced all 39,151 questions in 6,419 requests from frozen manifests. The first local check stopped because the checklist shares the Derm7pt image index. The corrected check verifies equality with that image set and an independent checklist prompt hash. The [official vision limits](https://api-docs.deepseek.com/zh-cn/guides/vision/) allow the observed maximum of 47 views per case and 1,939,753 bytes per request. No view was dropped. The 15 dedicated tests and 1824 ACL regressions passed. Code 85bf97fc35f466802b8989e6f84d470d715b262d.

A4 uses the original raw question after the case views on Derm7pt diagnosis, DDI, Fitzpatrick17k, IU-Xray and MedThinkVQA. It uses numbered original questions with an ordered JSON response list for 395 checklist cases with seven entries each and 646 SkinCon images with 48 entries each. We use the local pixel budget, strip metadata and re-encode JPEGs. Thinking is enabled at low effort with a 4,096-token completion limit. The registered first-answer extractor handles each answer. Invalid, unfinished and missing answers are errors. No corrective model call is allowed.

All ten historical controls are fixed before data collection. For each backbone they are Outcome, S-only, Contrast 0.50, legacy v4 and Step label. Paired estimates use the same cases, 10,000 resamples and seed 2027. The primary comparison uses each local structured first answer. The local raw prompt is an appendix check. The external and local response formats differ, so these are end-to-end comparisons. The external reference cannot be used for model selection.

## A1 · Training annotation control audit · 2026-12-20T08:32:16Z

Across all three training sources, the intersection comprises 21,093 of 78,012 labelled findings (27.04%). Averaged by pooling those cells, Pos. F1 was 60.52% for deepseek-flash, 75.02% for Qwen and 71.67% for MedGemma. Corresponding Neg. Spec. was 68.26%, 84.71% and 82.78%. All 96 scikit-learn checks agreed with the counting implementation to a maximum error of 0. These are descriptive estimates. The fixed TASK-017 training stream does not consume teacher labels.

Of the 2,778 cases, 2,659 returned a complete schema-valid record. One unresolved training request remains reserved. Incomplete or malformed records and unmentioned findings supply no sign. We did not turn omitted findings into negatives. Outside-gold counts include concepts that lack an explicit annotation for the case. No held-out reference enters this comparison. The preceding two-reader comparison retains its original, larger denominator.

| Source | Cases | Valid | Unsettled | Teacher answered / known | Missing + | Missing − | Common n (%) | Outside gold |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Derm7pt | 341 | 322 | 1 | 1,785/2,387 | 124 | 478 | 1,761 (73.77%) | 2971 |
| SkinCon | 1968 | 1876 | 0 | 18,738/74,784 | 1582 | 54464 | 18,579 (24.84%) | 4535 |
| IU-Xray | 469 | 461 | 0 | 753/841 | 38 | 50 | 753 (89.54%) | 3130 |
| Pooled | 2778 | 2659 | 1 | 21,276/78,012 | 1744 | 54992 | 21,093 (27.04%) | 10636 |

The individual rows score each reader on its own signed answers. The paired rows restrict all readers to the same positions. Coverage depends on the reader and can also depend on case difficulty. The individual rows cannot be compared as if the denominators matched.

| Panel | Reader | Scope | TP | FP | FN | TN | Present precision | Neg. Spec. | Pos. F1 | Macro-F1 | Mean concept Pos. F1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Derm7pt | Qwen3.5-9B | paired | 318 | 66 | 120 | 1257 | 82.81 | 95.01 | 77.37 | 85.24 | 73.06 |
| Derm7pt | Qwen3.5-9B | individual | 411 | 95 | 157 | 1709 | 81.23 | 94.73 | 76.54 | 84.83 | 73.61 |
| Derm7pt | MedGemma-4B | paired | 248 | 100 | 190 | 1223 | 71.26 | 92.44 | 63.10 | 76.25 | 56.13 |
| Derm7pt | MedGemma-4B | individual | 318 | 160 | 247 | 1642 | 66.53 | 91.12 | 60.98 | 74.98 | 54.38 |
| Derm7pt | deepseek-flash | paired | 365 | 525 | 73 | 798 | 41.01 | 60.32 | 54.97 | 63.86 | 50.23 |
| Derm7pt | deepseek-flash | individual | 380 | 530 | 74 | 801 | 41.76 | 60.18 | 55.72 | 64.17 | 50.68 |
| SkinCon | Qwen3.5-9B | paired | 3803 | 2475 | 135 | 12166 | 60.58 | 83.10 | 74.45 | 82.38 | 47.91 |
| SkinCon | Qwen3.5-9B | individual | 5199 | 5806 | 319 | 63210 | 47.24 | 91.59 | 62.93 | 79.15 | 35.17 |
| SkinCon | MedGemma-4B | paired | 3761 | 2760 | 177 | 11881 | 57.68 | 81.15 | 71.92 | 80.46 | 41.00 |
| SkinCon | MedGemma-4B | individual | 5102 | 6483 | 424 | 62585 | 44.04 | 90.61 | 59.63 | 77.20 | 29.36 |
| SkinCon | deepseek-flash | paired | 3808 | 4739 | 130 | 9902 | 44.55 | 67.63 | 61.00 | 70.63 | 37.80 |
| SkinCon | deepseek-flash | individual | 3829 | 4827 | 132 | 9950 | 44.24 | 67.33 | 60.70 | 70.37 | 37.66 |
| IU-Xray | Qwen3.5-9B | paired | 84 | 1 | 3 | 665 | 98.82 | 99.85 | 97.67 | 98.69 | 97.68 |
| IU-Xray | Qwen3.5-9B | individual | 120 | 2 | 5 | 714 | 98.36 | 99.72 | 97.17 | 98.34 | 95.24 |
| IU-Xray | MedGemma-4B | paired | 82 | 3 | 5 | 663 | 96.47 | 99.55 | 95.35 | 97.37 | 82.72 |
| IU-Xray | MedGemma-4B | individual | 117 | 5 | 8 | 711 | 95.90 | 99.30 | 94.74 | 96.92 | 81.83 |
| IU-Xray | deepseek-flash | paired | 54 | 15 | 33 | 651 | 78.26 | 97.75 | 69.23 | 82.84 | 47.04 |
| IU-Xray | deepseek-flash | individual | 54 | 15 | 33 | 651 | 78.26 | 97.75 | 69.23 | 82.84 | 47.04 |
| Pooled | Qwen3.5-9B | paired | 4205 | 2542 | 258 | 14088 | 62.32 | 84.71 | 75.02 | 82.99 | 62.78 |
| Pooled | Qwen3.5-9B | individual | 5730 | 5903 | 481 | 65633 | 49.26 | 91.75 | 64.22 | 79.79 | 53.27 |
| Pooled | MedGemma-4B | paired | 4091 | 2863 | 372 | 13767 | 58.83 | 82.78 | 71.67 | 80.58 | 52.66 |
| Pooled | MedGemma-4B | individual | 5537 | 6648 | 679 | 64938 | 45.44 | 90.71 | 60.18 | 77.42 | 44.14 |
| Pooled | deepseek-flash | paired | 4227 | 5279 | 236 | 11351 | 44.47 | 68.26 | 60.52 | 70.49 | 41.61 |
| Pooled | deepseek-flash | individual | 4263 | 5372 | 239 | 11402 | 44.24 | 67.97 | 60.31 | 70.28 | 41.57 |

All 2,778 request identities were rebuilt from the training inputs and independently matched to a signed ledger prefix. No second call was made for this audit. Request set 48f9c26d46575e8b1bbfcc46e48c999c88bade90665ccf3e9ade32fd36140abd. Guard 3875bf816920c2f1c5e4ceddc4da333f5981d55435f88598244b3659baeaa9bb. Log 35552081d48f403daf5239dcc7eb324c807ba52e2397e0a8ca345be1a7831b20. Replay program a0c79f20e98f480ba336e35b3797831b772f0c9f2158a9fd1f32f1f2d05ef0a1.

## A1 cache verification · 2026-12-20T10:47:39Z

All 12,378 training cases were accounted for. Of the 9,600 Derm1M cases, 9,108 had a valid response, 8,748 included a positive finding and 8,930 included an explicit negative. There were 38,980 positive and 67,688 negative claims. These counts describe coverage. Derm1M has no paired reference here. The three-reader comparison on 2,778 labelled controls reproduced every prior cell. Invalid responses and omissions supply no polarity. The TASK-017 policies use no external labels.

The authenticated A1 ledger includes 12,354 settlements including the connection check, CNY 52.20318516 settled, 25 unresolved requests and CNY 26.62400000 reserved. There were no peak-window admissions. No unresolved request was retried. Independent reconstruction matched every request and cached row. Cache SHA-256 f5d11e342cf8821841983ef28ea036a751fcff310ceda622a8ce8002d5a9e1f8. Ledger SHA-256 4f98345b22fae05ad9142556b46218536b8d3f6243ff0fccef41f99c522b61cb.

| Training source | Cases | Valid | Unresolved | With claims | With positive | With negative | Positive claims | Negative claims |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm1M | 9600 | 9108 | 24 | 8932 | 8748 | 8930 | 38980 | 67688 |
| Derm7pt | 341 | 322 | 1 | 322 | 322 | 322 | 2346 | 2410 |
| IU-Xray | 469 | 461 | 0 | 461 | 214 | 461 | 519 | 3364 |
| SkinCon | 1968 | 1876 | 0 | 1876 | 1867 | 1876 | 8957 | 14316 |

## A4 archive recovery · 2026-12-21T04:40:47Z

The previous job stopped at its format check. The transport attempted to decode ordinary short text as JSON before caching it. Among 111 settled A4 calls, 79 records lack the answer text and three more are incomplete. Missing first answers stay in all denominators as errors, including each constituent question of a packed call. These transport failures limit interpretation of the external reference. No request will be repeated to fill a missing response. No labels were accessed for the repair.

Revision a5d4f6a68685c523fed3c26e68405fb4b35fba4b restricts the JSON verification to the smoke test. All 44 offline gate and replay tests passed. The new 10% format check applies to post-repair traffic. The frozen request map, extraction, charging rules, off-peak lock, A2 hold and cumulative ceiling are unchanged. A4 previously settled CNY 0.56181700. In total CNY 52.76500216 settled and CNY 26.62400000 remained reserved for 25 A1 calls. No peak admissions.

## A4 format review · 2026-12-21T04:47:57Z

The local format alarm fired at 80 invalid first answers out of 750 after repair. All 765 post-repair receipts including the in-flight tail contain a response field and thinking metadata. Among them 34 were incomplete, the remainder completed. The review found unparseable model output as well as generation cutoffs. These are measurement failures. None is a reason to replace a first answer. All 876 paid request IDs remain locked. The cumulative A4 charge was CNY 4.60762840, with zero peak admissions.

Continue the complete frozen panel without modifying a prompt, extractor, generation cap, model or label. Keep reporting every 10% invalid-rate alert. Stop on missing transport metadata or a greater than 10% incomplete-response rate. This separates response transport from the clinical endpoint, which charges all invalid first answers. Record each alert and the original transport limitation in the final audit. A2 remains locked.

## A4 first answers · 2026-12-21T05:24:56Z

Replayed 6,419 requests and 39,151 questions against the authenticated archive. All ten comparisons agree on the same external point estimates. The external response format differs from the local structured first answers. The paired comparisons measure end-to-end performance. A5 requires the candidate runs and A2 remains on hold.

A4 settled CNY 26.25138828 with CNY 0.00000000 reserved. Total settled CNY 78.45457344, total reserved CNY 26.62400000, no peak admissions. Replay SHA-256 1f6295484978e9e99175e1391796b7e35ecd9d40441466a588e2f462cf073cc2. Ledger SHA-256 714c4437caee8d542dc04d1e9fc0c203507b2e49f0f679aa4c87b0ec5dff750f.

| Slice | Questions | Invalid |
| --- | ---: | ---: |
| Derm7pt | 395 | 130 |
| DDI | 656 | 26 |
| DDI-V-VI | 207 | 14 |
| Fitzpatrick17k | 3000 | 49 |
| MedThinkVQA | 720 | 76 |
| IU-Xray | 607 | 26 |
| Derm7pt_findings | 2765 | 168 |
| SkinCon | 31008 | 4896 |
| SkinCon_seen | 24548 | 3876 |
| SkinCon_unseen | 6460 | 1020 |

### External minus local structured first answers

Differences and marginal 95% interval limits are percentage points from 10,000 paired draws at seed 2027. The structured comparison is primary. The raw comparison checks prompt sensitivity.

| Reference | Panel | Metric | N | External % | Local % | Delta | Lower | Upper |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_outcome_acl_v2 | Derm7pt | BAcc | 395 | 37.17 | 57.20 | -20.03 | -29.03 | -10.65 |
| q9_outcome_acl_v2 | Derm7pt | Mal. Sens. | 395 | 58.42 | 60.40 | -1.98 | -13.86 | +9.90 |
| q9_outcome_acl_v2 | DDI | BAcc | 656 | 57.37 | 64.85 | -7.48 | -12.10 | -2.98 |
| q9_outcome_acl_v2 | DDI | Mal. Sens. | 656 | 59.06 | 71.35 | -12.28 | -20.00 | -4.57 |
| q9_outcome_acl_v2 | DDI-V-VI | BAcc | 207 | 48.53 | 59.04 | -10.51 | -19.66 | -1.09 |
| q9_outcome_acl_v2 | DDI-V-VI | Mal. Sens. | 207 | 35.42 | 58.33 | -22.92 | -39.62 | -5.77 |
| q9_outcome_acl_v2 | Fitzpatrick17k | BAcc | 3000 | 76.57 | 77.67 | -1.10 | -2.76 | +0.58 |
| q9_outcome_acl_v2 | Fitzpatrick17k | Mal. Sens. | 3000 | 73.27 | 70.20 | +3.07 | +0.57 | +5.55 |
| q9_outcome_acl_v2 | Derm7pt_findings | Pos. F1 | 2765 | 49.92 | 61.98 | -12.06 | -16.01 | -8.14 |
| q9_outcome_acl_v2 | Derm7pt_findings | Neg. Spec. | 2765 | 68.05 | 89.21 | -21.15 | -23.96 | -18.42 |
| q9_outcome_acl_v2 | SkinCon | Pos. F1 | 31008 | 25.28 | 62.85 | -37.57 | -40.26 | -34.61 |
| q9_outcome_acl_v2 | SkinCon | Neg. Spec. | 31008 | 76.46 | 94.42 | -17.96 | -20.56 | -15.42 |
| q9_outcome_acl_v2 | SkinCon_seen | Pos. F1 | 24548 | 27.61 | 65.59 | -37.99 | -40.72 | -35.00 |
| q9_outcome_acl_v2 | SkinCon_seen | Neg. Spec. | 24548 | 75.19 | 93.58 | -18.39 | -20.95 | -15.89 |
| q9_outcome_acl_v2 | SkinCon_unseen | Pos. F1 | 6460 | 11.34 | 28.28 | -16.94 | -22.62 | -11.03 |
| q9_outcome_acl_v2 | SkinCon_unseen | Neg. Spec. | 6460 | 81.06 | 97.44 | -16.38 | -19.16 | -13.66 |
| q9_outcome_acl_v2 | IU-Xray | Pos. F1 | 607 | 48.78 | 86.02 | -37.24 | -50.59 | -25.15 |
| q9_outcome_acl_v2 | IU-Xray | Neg. Spec. | 607 | 92.45 | 99.64 | -7.19 | -9.24 | -5.24 |
| q9_outcome_acl_v2 | MedThinkVQA | Acc | 720 | 53.33 | 43.33 | +10.00 | +5.14 | +14.86 |
| q9_sonly_v1 | Derm7pt | BAcc | 395 | 37.17 | 60.13 | -22.96 | -32.67 | -13.25 |
| q9_sonly_v1 | Derm7pt | Mal. Sens. | 395 | 58.42 | 64.36 | -5.94 | -17.82 | +5.94 |
| q9_sonly_v1 | DDI | BAcc | 656 | 57.37 | 63.64 | -6.28 | -10.77 | -1.78 |
| q9_sonly_v1 | DDI | Mal. Sens. | 656 | 59.06 | 70.18 | -11.11 | -18.67 | -3.64 |
| q9_sonly_v1 | DDI-V-VI | BAcc | 207 | 48.53 | 57.47 | -8.94 | -17.69 | -0.02 |
| q9_sonly_v1 | DDI-V-VI | Mal. Sens. | 207 | 35.42 | 58.33 | -22.92 | -38.46 | -6.98 |
| q9_sonly_v1 | Fitzpatrick17k | BAcc | 3000 | 76.57 | 78.60 | -2.03 | -3.67 | -0.41 |
| q9_sonly_v1 | Fitzpatrick17k | Mal. Sens. | 3000 | 73.27 | 71.93 | +1.33 | -1.14 | +3.76 |
| q9_sonly_v1 | Derm7pt_findings | Pos. F1 | 2765 | 49.92 | 58.99 | -9.08 | -13.50 | -4.52 |
| q9_sonly_v1 | Derm7pt_findings | Neg. Spec. | 2765 | 68.05 | 93.80 | -25.75 | -28.59 | -23.04 |
| q9_sonly_v1 | SkinCon | Pos. F1 | 31008 | 25.28 | 64.00 | -38.72 | -41.47 | -35.74 |
| q9_sonly_v1 | SkinCon | Neg. Spec. | 31008 | 76.46 | 95.13 | -18.67 | -21.27 | -16.12 |
| q9_sonly_v1 | SkinCon_seen | Pos. F1 | 24548 | 27.61 | 66.71 | -39.10 | -41.89 | -36.09 |
| q9_sonly_v1 | SkinCon_seen | Neg. Spec. | 24548 | 75.19 | 94.35 | -19.16 | -21.72 | -16.66 |
| q9_sonly_v1 | SkinCon_unseen | Pos. F1 | 6460 | 11.34 | 27.59 | -16.24 | -22.01 | -10.31 |
| q9_sonly_v1 | SkinCon_unseen | Neg. Spec. | 6460 | 81.06 | 97.98 | -16.92 | -19.73 | -14.20 |
| q9_sonly_v1 | IU-Xray | Pos. F1 | 607 | 48.78 | 86.02 | -37.24 | -50.59 | -25.15 |
| q9_sonly_v1 | IU-Xray | Neg. Spec. | 607 | 92.45 | 99.64 | -7.19 | -9.24 | -5.24 |
| q9_sonly_v1 | MedThinkVQA | Acc | 720 | 53.33 | 43.47 | +9.86 | +5.00 | +14.72 |
| q9_cvc_enh_v1 | Derm7pt | BAcc | 395 | 37.17 | 55.56 | -18.39 | -27.42 | -8.94 |
| q9_cvc_enh_v1 | Derm7pt | Mal. Sens. | 395 | 58.42 | 61.39 | -2.97 | -15.84 | +9.90 |
| q9_cvc_enh_v1 | DDI | BAcc | 656 | 57.37 | 64.59 | -7.22 | -11.78 | -2.63 |
| q9_cvc_enh_v1 | DDI | Mal. Sens. | 656 | 59.06 | 69.59 | -10.53 | -18.40 | -2.50 |
| q9_cvc_enh_v1 | DDI-V-VI | BAcc | 207 | 48.53 | 57.59 | -9.06 | -18.57 | +0.49 |
| q9_cvc_enh_v1 | DDI-V-VI | Mal. Sens. | 207 | 35.42 | 54.17 | -18.75 | -35.90 | -1.85 |
| q9_cvc_enh_v1 | Fitzpatrick17k | BAcc | 3000 | 76.57 | 78.57 | -2.00 | -3.63 | -0.37 |
| q9_cvc_enh_v1 | Fitzpatrick17k | Mal. Sens. | 3000 | 73.27 | 71.20 | +2.07 | -0.39 | +4.51 |
| q9_cvc_enh_v1 | Derm7pt_findings | Pos. F1 | 2765 | 49.92 | 57.32 | -7.40 | -11.96 | -2.79 |
| q9_cvc_enh_v1 | Derm7pt_findings | Neg. Spec. | 2765 | 68.05 | 94.19 | -26.14 | -28.97 | -23.40 |
| q9_cvc_enh_v1 | SkinCon | Pos. F1 | 31008 | 25.28 | 64.45 | -39.17 | -41.90 | -36.20 |
| q9_cvc_enh_v1 | SkinCon | Neg. Spec. | 31008 | 76.46 | 95.16 | -18.70 | -21.30 | -16.15 |
| q9_cvc_enh_v1 | SkinCon_seen | Pos. F1 | 24548 | 27.61 | 67.07 | -39.46 | -42.21 | -36.46 |
| q9_cvc_enh_v1 | SkinCon_seen | Neg. Spec. | 24548 | 75.19 | 94.39 | -19.20 | -21.75 | -16.69 |
| q9_cvc_enh_v1 | SkinCon_unseen | Pos. F1 | 6460 | 11.34 | 29.94 | -18.60 | -24.51 | -12.42 |
| q9_cvc_enh_v1 | SkinCon_unseen | Neg. Spec. | 6460 | 81.06 | 97.96 | -16.91 | -19.70 | -14.18 |
| q9_cvc_enh_v1 | IU-Xray | Pos. F1 | 607 | 48.78 | 86.02 | -37.24 | -50.59 | -25.15 |
| q9_cvc_enh_v1 | IU-Xray | Neg. Spec. | 607 | 92.45 | 99.64 | -7.19 | -9.24 | -5.24 |
| q9_cvc_enh_v1 | MedThinkVQA | Acc | 720 | 53.33 | 43.61 | +9.72 | +4.86 | +14.58 |
| q9_cvc_acl_v4 | Derm7pt | BAcc | 395 | 37.17 | 60.73 | -23.56 | -32.58 | -14.10 |
| q9_cvc_acl_v4 | Derm7pt | Mal. Sens. | 395 | 58.42 | 62.38 | -3.96 | -15.84 | +7.92 |
| q9_cvc_acl_v4 | DDI | BAcc | 656 | 57.37 | 64.95 | -7.58 | -12.01 | -3.13 |
| q9_cvc_acl_v4 | DDI | Mal. Sens. | 656 | 59.06 | 67.84 | -8.77 | -16.30 | -1.16 |
| q9_cvc_acl_v4 | DDI-V-VI | BAcc | 207 | 48.53 | 58.02 | -9.49 | -18.14 | -0.81 |
| q9_cvc_acl_v4 | DDI-V-VI | Mal. Sens. | 207 | 35.42 | 50.00 | -14.58 | -30.19 | +0.00 |
| q9_cvc_acl_v4 | Fitzpatrick17k | BAcc | 3000 | 76.57 | 78.27 | -1.70 | -3.40 | -0.04 |
| q9_cvc_acl_v4 | Fitzpatrick17k | Mal. Sens. | 3000 | 73.27 | 70.40 | +2.87 | +0.34 | +5.28 |
| q9_cvc_acl_v4 | Derm7pt_findings | Pos. F1 | 2765 | 49.92 | 57.75 | -7.83 | -12.33 | -3.26 |
| q9_cvc_acl_v4 | Derm7pt_findings | Neg. Spec. | 2765 | 68.05 | 93.42 | -25.36 | -28.25 | -22.60 |
| q9_cvc_acl_v4 | SkinCon | Pos. F1 | 31008 | 25.28 | 62.85 | -37.57 | -40.28 | -34.61 |
| q9_cvc_acl_v4 | SkinCon | Neg. Spec. | 31008 | 76.46 | 94.36 | -17.90 | -20.49 | -15.34 |
| q9_cvc_acl_v4 | SkinCon_seen | Pos. F1 | 24548 | 27.61 | 65.56 | -37.95 | -40.68 | -34.98 |
| q9_cvc_acl_v4 | SkinCon_seen | Neg. Spec. | 24548 | 75.19 | 93.52 | -18.33 | -20.89 | -15.81 |
| q9_cvc_acl_v4 | SkinCon_unseen | Pos. F1 | 6460 | 11.34 | 29.01 | -17.67 | -23.15 | -11.96 |
| q9_cvc_acl_v4 | SkinCon_unseen | Neg. Spec. | 6460 | 81.06 | 97.41 | -16.35 | -19.13 | -13.63 |
| q9_cvc_acl_v4 | IU-Xray | Pos. F1 | 607 | 48.78 | 86.02 | -37.24 | -50.59 | -25.15 |
| q9_cvc_acl_v4 | IU-Xray | Neg. Spec. | 607 | 92.45 | 99.64 | -7.19 | -9.24 | -5.24 |
| q9_cvc_acl_v4 | MedThinkVQA | Acc | 720 | 53.33 | 45.14 | +8.19 | +3.33 | +13.06 |
| q9_steplabel_acl_v4 | Derm7pt | BAcc | 395 | 37.17 | 58.75 | -21.58 | -31.08 | -11.83 |
| q9_steplabel_acl_v4 | Derm7pt | Mal. Sens. | 395 | 58.42 | 63.37 | -4.95 | -16.83 | +6.93 |
| q9_steplabel_acl_v4 | DDI | BAcc | 656 | 57.37 | 62.37 | -5.00 | -9.47 | -0.56 |
| q9_steplabel_acl_v4 | DDI | Mal. Sens. | 656 | 59.06 | 67.84 | -8.77 | -16.57 | -1.14 |
| q9_steplabel_acl_v4 | DDI-V-VI | BAcc | 207 | 48.53 | 52.57 | -4.05 | -13.64 | +5.55 |
| q9_steplabel_acl_v4 | DDI-V-VI | Mal. Sens. | 207 | 35.42 | 47.92 | -12.50 | -29.63 | +4.55 |
| q9_steplabel_acl_v4 | Fitzpatrick17k | BAcc | 3000 | 76.57 | 77.47 | -0.90 | -2.55 | +0.75 |
| q9_steplabel_acl_v4 | Fitzpatrick17k | Mal. Sens. | 3000 | 73.27 | 70.60 | +2.67 | +0.20 | +5.16 |
| q9_steplabel_acl_v4 | Derm7pt_findings | Pos. F1 | 2765 | 49.92 | 60.21 | -10.29 | -14.33 | -6.22 |
| q9_steplabel_acl_v4 | Derm7pt_findings | Neg. Spec. | 2765 | 68.05 | 89.11 | -21.06 | -23.83 | -18.34 |
| q9_steplabel_acl_v4 | SkinCon | Pos. F1 | 31008 | 25.28 | 63.17 | -37.89 | -40.61 | -34.90 |
| q9_steplabel_acl_v4 | SkinCon | Neg. Spec. | 31008 | 76.46 | 94.50 | -18.04 | -20.63 | -15.49 |
| q9_steplabel_acl_v4 | SkinCon_seen | Pos. F1 | 24548 | 27.61 | 65.83 | -38.23 | -40.98 | -35.21 |
| q9_steplabel_acl_v4 | SkinCon_seen | Neg. Spec. | 24548 | 75.19 | 93.64 | -18.45 | -21.02 | -15.96 |
| q9_steplabel_acl_v4 | SkinCon_unseen | Pos. F1 | 6460 | 11.34 | 28.95 | -17.61 | -23.37 | -11.65 |
| q9_steplabel_acl_v4 | SkinCon_unseen | Neg. Spec. | 6460 | 81.06 | 97.58 | -16.53 | -19.31 | -13.79 |
| q9_steplabel_acl_v4 | IU-Xray | Pos. F1 | 607 | 48.78 | 87.23 | -38.45 | -51.96 | -26.27 |
| q9_steplabel_acl_v4 | IU-Xray | Neg. Spec. | 607 | 92.45 | 99.64 | -7.19 | -9.24 | -5.22 |
| q9_steplabel_acl_v4 | MedThinkVQA | Acc | 720 | 53.33 | 43.33 | +10.00 | +5.14 | +14.72 |
| mg4_outcome_acl_v2 | Derm7pt | BAcc | 395 | 37.17 | 55.62 | -18.45 | -27.82 | -9.20 |
| mg4_outcome_acl_v2 | Derm7pt | Mal. Sens. | 395 | 58.42 | 52.48 | +5.94 | -5.94 | +17.82 |
| mg4_outcome_acl_v2 | DDI | BAcc | 656 | 57.37 | 61.97 | -4.60 | -9.33 | +0.20 |
| mg4_outcome_acl_v2 | DDI | Mal. Sens. | 656 | 59.06 | 53.22 | +5.85 | -2.45 | +14.10 |
| mg4_outcome_acl_v2 | DDI-V-VI | BAcc | 207 | 48.53 | 54.91 | -6.39 | -15.79 | +3.01 |
| mg4_outcome_acl_v2 | DDI-V-VI | Mal. Sens. | 207 | 35.42 | 37.50 | -2.08 | -18.87 | +14.82 |
| mg4_outcome_acl_v2 | Fitzpatrick17k | BAcc | 3000 | 76.57 | 76.77 | -0.20 | -1.87 | +1.53 |
| mg4_outcome_acl_v2 | Fitzpatrick17k | Mal. Sens. | 3000 | 73.27 | 66.47 | +6.80 | +4.16 | +9.38 |
| mg4_outcome_acl_v2 | Derm7pt_findings | Pos. F1 | 2765 | 49.92 | 54.26 | -4.34 | -8.71 | +0.17 |
| mg4_outcome_acl_v2 | Derm7pt_findings | Neg. Spec. | 2765 | 68.05 | 91.19 | -23.14 | -26.02 | -20.22 |
| mg4_outcome_acl_v2 | SkinCon | Pos. F1 | 31008 | 25.28 | 59.97 | -34.69 | -37.47 | -31.68 |
| mg4_outcome_acl_v2 | SkinCon | Neg. Spec. | 31008 | 76.46 | 93.55 | -17.09 | -19.70 | -14.53 |
| mg4_outcome_acl_v2 | SkinCon_seen | Pos. F1 | 24548 | 27.61 | 62.92 | -35.32 | -38.11 | -32.32 |
| mg4_outcome_acl_v2 | SkinCon_seen | Neg. Spec. | 24548 | 75.19 | 92.70 | -17.51 | -20.05 | -15.00 |
| mg4_outcome_acl_v2 | SkinCon_unseen | Pos. F1 | 6460 | 11.34 | 25.85 | -14.51 | -19.70 | -9.28 |
| mg4_outcome_acl_v2 | SkinCon_unseen | Neg. Spec. | 6460 | 81.06 | 96.64 | -15.59 | -18.40 | -12.87 |
| mg4_outcome_acl_v2 | IU-Xray | Pos. F1 | 607 | 48.78 | 83.33 | -34.55 | -47.70 | -22.15 |
| mg4_outcome_acl_v2 | IU-Xray | Neg. Spec. | 607 | 92.45 | 99.10 | -6.65 | -8.78 | -4.61 |
| mg4_outcome_acl_v2 | MedThinkVQA | Acc | 720 | 53.33 | 44.31 | +9.03 | +4.03 | +14.03 |
| mg4_sonly_v1 | Derm7pt | BAcc | 395 | 37.17 | 57.14 | -19.97 | -29.15 | -10.89 |
| mg4_sonly_v1 | Derm7pt | Mal. Sens. | 395 | 58.42 | 50.50 | +7.92 | -4.95 | +20.79 |
| mg4_sonly_v1 | DDI | BAcc | 656 | 57.37 | 63.09 | -5.72 | -10.46 | -0.86 |
| mg4_sonly_v1 | DDI | Mal. Sens. | 656 | 59.06 | 60.82 | -1.75 | -10.00 | +6.51 |
| mg4_sonly_v1 | DDI-V-VI | BAcc | 207 | 48.53 | 58.45 | -9.93 | -19.72 | -0.01 |
| mg4_sonly_v1 | DDI-V-VI | Mal. Sens. | 207 | 35.42 | 45.83 | -10.42 | -28.21 | +7.84 |
| mg4_sonly_v1 | Fitzpatrick17k | BAcc | 3000 | 76.57 | 78.07 | -1.50 | -3.20 | +0.21 |
| mg4_sonly_v1 | Fitzpatrick17k | Mal. Sens. | 3000 | 73.27 | 70.60 | +2.67 | +0.13 | +5.18 |
| mg4_sonly_v1 | Derm7pt_findings | Pos. F1 | 2765 | 49.92 | 47.74 | +2.17 | -2.87 | +7.47 |
| mg4_sonly_v1 | Derm7pt_findings | Neg. Spec. | 2765 | 68.05 | 94.63 | -26.57 | -29.44 | -23.78 |
| mg4_sonly_v1 | SkinCon | Pos. F1 | 31008 | 25.28 | 57.38 | -32.10 | -34.90 | -29.12 |
| mg4_sonly_v1 | SkinCon | Neg. Spec. | 31008 | 76.46 | 92.91 | -16.45 | -19.06 | -13.89 |
| mg4_sonly_v1 | SkinCon_seen | Pos. F1 | 24548 | 27.61 | 64.06 | -36.45 | -39.24 | -33.51 |
| mg4_sonly_v1 | SkinCon_seen | Neg. Spec. | 24548 | 75.19 | 93.37 | -18.19 | -20.74 | -15.68 |
| mg4_sonly_v1 | SkinCon_unseen | Pos. F1 | 6460 | 11.34 | 15.56 | -4.22 | -7.86 | -0.50 |
| mg4_sonly_v1 | SkinCon_unseen | Neg. Spec. | 6460 | 81.06 | 91.25 | -10.20 | -13.13 | -7.36 |
| mg4_sonly_v1 | IU-Xray | Pos. F1 | 607 | 48.78 | 83.87 | -35.09 | -48.17 | -23.29 |
| mg4_sonly_v1 | IU-Xray | Neg. Spec. | 607 | 92.45 | 99.46 | -7.01 | -9.11 | -5.03 |
| mg4_sonly_v1 | MedThinkVQA | Acc | 720 | 53.33 | 44.17 | +9.17 | +4.31 | +14.03 |
| mg4_cvc_enh_v1 | Derm7pt | BAcc | 395 | 37.17 | 54.56 | -17.39 | -26.43 | -8.46 |
| mg4_cvc_enh_v1 | Derm7pt | Mal. Sens. | 395 | 58.42 | 50.50 | +7.92 | -4.95 | +19.80 |
| mg4_cvc_enh_v1 | DDI | BAcc | 656 | 57.37 | 63.69 | -6.32 | -11.02 | -1.55 |
| mg4_cvc_enh_v1 | DDI | Mal. Sens. | 656 | 59.06 | 57.89 | +1.17 | -7.10 | +9.41 |
| mg4_cvc_enh_v1 | DDI-V-VI | BAcc | 207 | 48.53 | 54.82 | -6.29 | -15.93 | +3.53 |
| mg4_cvc_enh_v1 | DDI-V-VI | Mal. Sens. | 207 | 35.42 | 35.42 | +0.00 | -17.39 | +17.78 |
| mg4_cvc_enh_v1 | Fitzpatrick17k | BAcc | 3000 | 76.57 | 77.20 | -0.63 | -2.30 | +1.06 |
| mg4_cvc_enh_v1 | Fitzpatrick17k | Mal. Sens. | 3000 | 73.27 | 67.33 | +5.93 | +3.23 | +8.56 |
| mg4_cvc_enh_v1 | Derm7pt_findings | Pos. F1 | 2765 | 49.92 | 54.38 | -4.47 | -8.79 | +0.10 |
| mg4_cvc_enh_v1 | Derm7pt_findings | Neg. Spec. | 2765 | 68.05 | 90.42 | -22.36 | -25.36 | -19.40 |
| mg4_cvc_enh_v1 | SkinCon | Pos. F1 | 31008 | 25.28 | 48.41 | -23.13 | -25.90 | -20.21 |
| mg4_cvc_enh_v1 | SkinCon | Neg. Spec. | 31008 | 76.46 | 88.80 | -12.34 | -14.99 | -9.79 |
| mg4_cvc_enh_v1 | SkinCon_seen | Pos. F1 | 24548 | 27.61 | 62.52 | -34.92 | -37.71 | -31.97 |
| mg4_cvc_enh_v1 | SkinCon_seen | Neg. Spec. | 24548 | 75.19 | 92.68 | -17.49 | -20.08 | -14.96 |
| mg4_cvc_enh_v1 | SkinCon_unseen | Pos. F1 | 6460 | 11.34 | 9.53 | +1.81 | -0.89 | +4.71 |
| mg4_cvc_enh_v1 | SkinCon_unseen | Neg. Spec. | 6460 | 81.06 | 74.79 | +6.27 | +3.25 | +9.21 |
| mg4_cvc_enh_v1 | IU-Xray | Pos. F1 | 607 | 48.78 | 84.54 | -35.76 | -48.05 | -24.56 |
| mg4_cvc_enh_v1 | IU-Xray | Neg. Spec. | 607 | 92.45 | 99.10 | -6.65 | -8.77 | -4.56 |
| mg4_cvc_enh_v1 | MedThinkVQA | Acc | 720 | 53.33 | 44.17 | +9.17 | +4.31 | +14.03 |
| mg4_cvc_acl_v4 | Derm7pt | BAcc | 395 | 37.17 | 59.88 | -22.71 | -32.35 | -13.17 |
| mg4_cvc_acl_v4 | Derm7pt | Mal. Sens. | 395 | 58.42 | 57.43 | +0.99 | -11.88 | +13.86 |
| mg4_cvc_acl_v4 | DDI | BAcc | 656 | 57.37 | 64.19 | -6.82 | -11.47 | -2.26 |
| mg4_cvc_acl_v4 | DDI | Mal. Sens. | 656 | 59.06 | 54.97 | +4.09 | -3.90 | +12.00 |
| mg4_cvc_acl_v4 | DDI-V-VI | BAcc | 207 | 48.53 | 55.35 | -6.82 | -15.37 | +1.63 |
| mg4_cvc_acl_v4 | DDI-V-VI | Mal. Sens. | 207 | 35.42 | 33.33 | +2.08 | -12.50 | +17.07 |
| mg4_cvc_acl_v4 | Fitzpatrick17k | BAcc | 3000 | 76.57 | 76.53 | +0.03 | -1.65 | +1.72 |
| mg4_cvc_acl_v4 | Fitzpatrick17k | Mal. Sens. | 3000 | 73.27 | 65.20 | +8.07 | +5.42 | +10.74 |
| mg4_cvc_acl_v4 | Derm7pt_findings | Pos. F1 | 2765 | 49.92 | 52.39 | -2.47 | -7.13 | +2.40 |
| mg4_cvc_acl_v4 | Derm7pt_findings | Neg. Spec. | 2765 | 68.05 | 92.64 | -24.59 | -27.51 | -21.74 |
| mg4_cvc_acl_v4 | SkinCon | Pos. F1 | 31008 | 25.28 | 49.82 | -24.54 | -27.31 | -21.60 |
| mg4_cvc_acl_v4 | SkinCon | Neg. Spec. | 31008 | 76.46 | 89.24 | -12.77 | -15.37 | -10.22 |
| mg4_cvc_acl_v4 | SkinCon_seen | Pos. F1 | 24548 | 27.61 | 60.23 | -32.62 | -35.35 | -29.64 |
| mg4_cvc_acl_v4 | SkinCon_seen | Neg. Spec. | 24548 | 75.19 | 91.47 | -16.28 | -18.82 | -13.78 |
| mg4_cvc_acl_v4 | SkinCon_unseen | Pos. F1 | 6460 | 11.34 | 10.61 | +0.73 | -2.00 | +3.70 |
| mg4_cvc_acl_v4 | SkinCon_unseen | Neg. Spec. | 6460 | 81.06 | 81.17 | -0.11 | -3.10 | +2.82 |
| mg4_cvc_acl_v4 | IU-Xray | Pos. F1 | 607 | 48.78 | 83.33 | -34.55 | -47.70 | -22.15 |
| mg4_cvc_acl_v4 | IU-Xray | Neg. Spec. | 607 | 92.45 | 99.10 | -6.65 | -8.78 | -4.61 |
| mg4_cvc_acl_v4 | MedThinkVQA | Acc | 720 | 53.33 | 44.44 | +8.89 | +3.89 | +13.89 |
| mg4_steplabel_acl_v4 | Derm7pt | BAcc | 395 | 37.17 | 61.71 | -24.54 | -33.30 | -15.84 |
| mg4_steplabel_acl_v4 | Derm7pt | Mal. Sens. | 395 | 58.42 | 44.55 | +13.86 | +0.99 | +26.73 |
| mg4_steplabel_acl_v4 | DDI | BAcc | 656 | 57.37 | 63.65 | -6.29 | -11.03 | -1.48 |
| mg4_steplabel_acl_v4 | DDI | Mal. Sens. | 656 | 59.06 | 55.56 | +3.51 | -4.62 | +11.83 |
| mg4_steplabel_acl_v4 | DDI-V-VI | BAcc | 207 | 48.53 | 56.68 | -8.16 | -17.66 | +1.50 |
| mg4_steplabel_acl_v4 | DDI-V-VI | Mal. Sens. | 207 | 35.42 | 41.67 | -6.25 | -23.41 | +11.11 |
| mg4_steplabel_acl_v4 | Fitzpatrick17k | BAcc | 3000 | 76.57 | 75.83 | +0.73 | -0.99 | +2.45 |
| mg4_steplabel_acl_v4 | Fitzpatrick17k | Mal. Sens. | 3000 | 73.27 | 65.53 | +7.73 | +5.05 | +10.36 |
| mg4_steplabel_acl_v4 | Derm7pt_findings | Pos. F1 | 2765 | 49.92 | 46.10 | +3.82 | -1.04 | +8.92 |
| mg4_steplabel_acl_v4 | Derm7pt_findings | Neg. Spec. | 2765 | 68.05 | 94.72 | -26.67 | -29.48 | -23.92 |
| mg4_steplabel_acl_v4 | SkinCon | Pos. F1 | 31008 | 25.28 | 61.12 | -35.84 | -38.66 | -32.83 |
| mg4_steplabel_acl_v4 | SkinCon | Neg. Spec. | 31008 | 76.46 | 94.03 | -17.57 | -20.17 | -15.01 |
| mg4_steplabel_acl_v4 | SkinCon_seen | Pos. F1 | 24548 | 27.61 | 64.62 | -37.01 | -39.81 | -34.02 |
| mg4_steplabel_acl_v4 | SkinCon_seen | Neg. Spec. | 24548 | 75.19 | 93.43 | -18.24 | -20.81 | -15.73 |
| mg4_steplabel_acl_v4 | SkinCon_unseen | Pos. F1 | 6460 | 11.34 | 24.63 | -13.29 | -18.11 | -8.30 |
| mg4_steplabel_acl_v4 | SkinCon_unseen | Neg. Spec. | 6460 | 81.06 | 96.18 | -15.13 | -17.95 | -12.42 |
| mg4_steplabel_acl_v4 | IU-Xray | Pos. F1 | 607 | 48.78 | 84.21 | -35.43 | -48.66 | -23.82 |
| mg4_steplabel_acl_v4 | IU-Xray | Neg. Spec. | 607 | 92.45 | 99.28 | -6.83 | -8.93 | -4.84 |
| mg4_steplabel_acl_v4 | MedThinkVQA | Acc | 720 | 53.33 | 43.75 | +9.58 | +4.72 | +14.44 |

### External minus local raw first answers

Differences and marginal 95% interval limits are percentage points from 10,000 paired draws at seed 2027. The structured comparison is primary. The raw comparison checks prompt sensitivity.

| Reference | Panel | Metric | N | External % | Local % | Delta | Lower | Upper |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_outcome_acl_v2 | Derm7pt | BAcc | 395 | 37.17 | 9.56 | +27.61 | +20.07 | +35.34 |
| q9_outcome_acl_v2 | Derm7pt | Mal. Sens. | 395 | 58.42 | 9.90 | +48.51 | +37.62 | +59.41 |
| q9_outcome_acl_v2 | DDI | BAcc | 656 | 57.37 | 62.49 | -5.13 | -9.69 | -0.50 |
| q9_outcome_acl_v2 | DDI | Mal. Sens. | 656 | 59.06 | 70.76 | -11.70 | -19.51 | -3.82 |
| q9_outcome_acl_v2 | DDI-V-VI | BAcc | 207 | 48.53 | 54.44 | -5.92 | -16.08 | +4.36 |
| q9_outcome_acl_v2 | DDI-V-VI | Mal. Sens. | 207 | 35.42 | 54.17 | -18.75 | -36.73 | +0.00 |
| q9_outcome_acl_v2 | Fitzpatrick17k | BAcc | 3000 | 76.57 | 75.63 | +0.93 | -0.81 | +2.64 |
| q9_outcome_acl_v2 | Fitzpatrick17k | Mal. Sens. | 3000 | 73.27 | 67.20 | +6.07 | +3.39 | +8.73 |
| q9_outcome_acl_v2 | Derm7pt_findings | Pos. F1 | 2765 | 49.92 | 61.95 | -12.04 | -15.96 | -8.09 |
| q9_outcome_acl_v2 | Derm7pt_findings | Neg. Spec. | 2765 | 68.05 | 88.00 | -19.94 | -22.79 | -17.18 |
| q9_outcome_acl_v2 | SkinCon | Pos. F1 | 31008 | 25.28 | 62.00 | -36.72 | -39.41 | -33.76 |
| q9_outcome_acl_v2 | SkinCon | Neg. Spec. | 31008 | 76.46 | 94.04 | -17.58 | -20.18 | -15.03 |
| q9_outcome_acl_v2 | SkinCon_seen | Pos. F1 | 24548 | 27.61 | 64.91 | -37.31 | -40.05 | -34.32 |
| q9_outcome_acl_v2 | SkinCon_seen | Neg. Spec. | 24548 | 75.19 | 93.25 | -18.06 | -20.63 | -15.55 |
| q9_outcome_acl_v2 | SkinCon_unseen | Pos. F1 | 6460 | 11.34 | 28.04 | -16.70 | -21.98 | -11.19 |
| q9_outcome_acl_v2 | SkinCon_unseen | Neg. Spec. | 6460 | 81.06 | 96.90 | -15.84 | -18.62 | -13.13 |
| q9_outcome_acl_v2 | IU-Xray | Pos. F1 | 607 | 48.78 | 87.23 | -38.45 | -51.96 | -26.27 |
| q9_outcome_acl_v2 | IU-Xray | Neg. Spec. | 607 | 92.45 | 99.64 | -7.19 | -9.24 | -5.22 |
| q9_outcome_acl_v2 | MedThinkVQA | Acc | 720 | 53.33 | 5.28 | +48.06 | +44.17 | +51.94 |
| q9_sonly_v1 | Derm7pt | BAcc | 395 | 37.17 | 15.66 | +21.51 | +14.00 | +29.24 |
| q9_sonly_v1 | Derm7pt | Mal. Sens. | 395 | 58.42 | 20.79 | +37.62 | +25.74 | +48.51 |
| q9_sonly_v1 | DDI | BAcc | 656 | 57.37 | 57.58 | -0.21 | -4.95 | +4.62 |
| q9_sonly_v1 | DDI | Mal. Sens. | 656 | 59.06 | 66.08 | -7.02 | -15.25 | +1.22 |
| q9_sonly_v1 | DDI-V-VI | BAcc | 207 | 48.53 | 48.68 | -0.16 | -9.87 | +9.76 |
| q9_sonly_v1 | DDI-V-VI | Mal. Sens. | 207 | 35.42 | 52.08 | -16.67 | -34.69 | +1.82 |
| q9_sonly_v1 | Fitzpatrick17k | BAcc | 3000 | 76.57 | 74.37 | +2.20 | +0.50 | +3.91 |
| q9_sonly_v1 | Fitzpatrick17k | Mal. Sens. | 3000 | 73.27 | 66.80 | +6.47 | +3.83 | +9.00 |
| q9_sonly_v1 | Derm7pt_findings | Pos. F1 | 2765 | 49.92 | 59.23 | -9.32 | -13.65 | -4.94 |
| q9_sonly_v1 | Derm7pt_findings | Neg. Spec. | 2765 | 68.05 | 92.88 | -24.83 | -27.64 | -22.13 |
| q9_sonly_v1 | SkinCon | Pos. F1 | 31008 | 25.28 | 63.46 | -38.18 | -40.93 | -35.15 |
| q9_sonly_v1 | SkinCon | Neg. Spec. | 31008 | 76.46 | 94.79 | -18.33 | -20.91 | -15.78 |
| q9_sonly_v1 | SkinCon_seen | Pos. F1 | 24548 | 27.61 | 66.30 | -38.70 | -41.48 | -35.67 |
| q9_sonly_v1 | SkinCon_seen | Neg. Spec. | 24548 | 75.19 | 94.06 | -18.87 | -21.43 | -16.37 |
| q9_sonly_v1 | SkinCon_unseen | Pos. F1 | 6460 | 11.34 | 29.01 | -17.67 | -23.27 | -11.81 |
| q9_sonly_v1 | SkinCon_unseen | Neg. Spec. | 6460 | 81.06 | 97.41 | -16.35 | -19.14 | -13.63 |
| q9_sonly_v1 | IU-Xray | Pos. F1 | 607 | 48.78 | 87.23 | -38.45 | -51.52 | -26.74 |
| q9_sonly_v1 | IU-Xray | Neg. Spec. | 607 | 92.45 | 99.64 | -7.19 | -9.29 | -5.23 |
| q9_sonly_v1 | MedThinkVQA | Acc | 720 | 53.33 | 3.33 | +50.00 | +46.25 | +53.89 |
| q9_cvc_enh_v1 | Derm7pt | BAcc | 395 | 37.17 | 10.26 | +26.91 | +19.40 | +34.40 |
| q9_cvc_enh_v1 | Derm7pt | Mal. Sens. | 395 | 58.42 | 13.86 | +44.55 | +33.66 | +55.45 |
| q9_cvc_enh_v1 | DDI | BAcc | 656 | 57.37 | 59.42 | -2.05 | -6.70 | +2.83 |
| q9_cvc_enh_v1 | DDI | Mal. Sens. | 656 | 59.06 | 66.67 | -7.60 | -15.64 | +0.61 |
| q9_cvc_enh_v1 | DDI-V-VI | BAcc | 207 | 48.53 | 49.84 | -1.32 | -11.09 | +8.37 |
| q9_cvc_enh_v1 | DDI-V-VI | Mal. Sens. | 207 | 35.42 | 50.00 | -14.58 | -31.91 | +2.86 |
| q9_cvc_enh_v1 | Fitzpatrick17k | BAcc | 3000 | 76.57 | 75.20 | +1.37 | -0.36 | +3.04 |
| q9_cvc_enh_v1 | Fitzpatrick17k | Mal. Sens. | 3000 | 73.27 | 67.13 | +6.13 | +3.50 | +8.64 |
| q9_cvc_enh_v1 | Derm7pt_findings | Pos. F1 | 2765 | 49.92 | 58.57 | -8.66 | -13.11 | -4.15 |
| q9_cvc_enh_v1 | Derm7pt_findings | Neg. Spec. | 2765 | 68.05 | 93.51 | -25.46 | -28.30 | -22.70 |
| q9_cvc_enh_v1 | SkinCon | Pos. F1 | 31008 | 25.28 | 63.84 | -38.56 | -41.27 | -35.57 |
| q9_cvc_enh_v1 | SkinCon | Neg. Spec. | 31008 | 76.46 | 94.86 | -18.40 | -20.98 | -15.85 |
| q9_cvc_enh_v1 | SkinCon_seen | Pos. F1 | 24548 | 27.61 | 66.65 | -39.05 | -41.79 | -36.07 |
| q9_cvc_enh_v1 | SkinCon_seen | Neg. Spec. | 24548 | 75.19 | 94.14 | -18.95 | -21.50 | -16.44 |
| q9_cvc_enh_v1 | SkinCon_unseen | Pos. F1 | 6460 | 11.34 | 29.67 | -18.33 | -23.92 | -12.51 |
| q9_cvc_enh_v1 | SkinCon_unseen | Neg. Spec. | 6460 | 81.06 | 97.46 | -16.40 | -19.17 | -13.68 |
| q9_cvc_enh_v1 | IU-Xray | Pos. F1 | 607 | 48.78 | 87.23 | -38.45 | -51.52 | -26.74 |
| q9_cvc_enh_v1 | IU-Xray | Neg. Spec. | 607 | 92.45 | 99.64 | -7.19 | -9.29 | -5.23 |
| q9_cvc_enh_v1 | MedThinkVQA | Acc | 720 | 53.33 | 2.64 | +50.69 | +47.08 | +54.44 |
| q9_cvc_acl_v4 | Derm7pt | BAcc | 395 | 37.17 | 1.67 | +35.50 | +28.32 | +42.92 |
| q9_cvc_acl_v4 | Derm7pt | Mal. Sens. | 395 | 58.42 | 1.98 | +56.44 | +46.53 | +66.34 |
| q9_cvc_acl_v4 | DDI | BAcc | 656 | 57.37 | 57.44 | -0.07 | -4.75 | +4.55 |
| q9_cvc_acl_v4 | DDI | Mal. Sens. | 656 | 59.06 | 63.74 | -4.68 | -12.57 | +3.16 |
| q9_cvc_acl_v4 | DDI-V-VI | BAcc | 207 | 48.53 | 46.72 | +1.81 | -8.36 | +11.80 |
| q9_cvc_acl_v4 | DDI-V-VI | Mal. Sens. | 207 | 35.42 | 43.75 | -8.33 | -26.47 | +10.20 |
| q9_cvc_acl_v4 | Fitzpatrick17k | BAcc | 3000 | 76.57 | 71.17 | +5.40 | +3.61 | +7.23 |
| q9_cvc_acl_v4 | Fitzpatrick17k | Mal. Sens. | 3000 | 73.27 | 61.80 | +11.47 | +8.78 | +14.13 |
| q9_cvc_acl_v4 | Derm7pt_findings | Pos. F1 | 2765 | 49.92 | 58.47 | -8.55 | -12.93 | -4.08 |
| q9_cvc_acl_v4 | Derm7pt_findings | Neg. Spec. | 2765 | 68.05 | 92.59 | -24.54 | -27.42 | -21.73 |
| q9_cvc_acl_v4 | SkinCon | Pos. F1 | 31008 | 25.28 | 62.51 | -37.23 | -39.92 | -34.29 |
| q9_cvc_acl_v4 | SkinCon | Neg. Spec. | 31008 | 76.46 | 94.11 | -17.65 | -20.23 | -15.09 |
| q9_cvc_acl_v4 | SkinCon_seen | Pos. F1 | 24548 | 27.61 | 65.33 | -37.72 | -40.46 | -34.77 |
| q9_cvc_acl_v4 | SkinCon_seen | Neg. Spec. | 24548 | 75.19 | 93.30 | -18.12 | -20.68 | -15.62 |
| q9_cvc_acl_v4 | SkinCon_unseen | Pos. F1 | 6460 | 11.34 | 29.31 | -17.97 | -23.23 | -12.49 |
| q9_cvc_acl_v4 | SkinCon_unseen | Neg. Spec. | 6460 | 81.06 | 97.01 | -15.95 | -18.74 | -13.24 |
| q9_cvc_acl_v4 | IU-Xray | Pos. F1 | 607 | 48.78 | 86.02 | -37.24 | -50.59 | -25.15 |
| q9_cvc_acl_v4 | IU-Xray | Neg. Spec. | 607 | 92.45 | 99.64 | -7.19 | -9.24 | -5.24 |
| q9_cvc_acl_v4 | MedThinkVQA | Acc | 720 | 53.33 | 2.08 | +51.25 | +47.64 | +55.00 |
| q9_steplabel_acl_v4 | Derm7pt | BAcc | 395 | 37.17 | 13.96 | +23.21 | +15.79 | +30.77 |
| q9_steplabel_acl_v4 | Derm7pt | Mal. Sens. | 395 | 58.42 | 16.83 | +41.58 | +30.69 | +52.48 |
| q9_steplabel_acl_v4 | DDI | BAcc | 656 | 57.37 | 60.67 | -3.30 | -7.93 | +1.34 |
| q9_steplabel_acl_v4 | DDI | Mal. Sens. | 656 | 59.06 | 69.59 | -10.53 | -18.24 | -2.73 |
| q9_steplabel_acl_v4 | DDI-V-VI | BAcc | 207 | 48.53 | 51.10 | -2.57 | -12.28 | +7.29 |
| q9_steplabel_acl_v4 | DDI-V-VI | Mal. Sens. | 207 | 35.42 | 50.00 | -14.58 | -31.71 | +2.78 |
| q9_steplabel_acl_v4 | Fitzpatrick17k | BAcc | 3000 | 76.57 | 75.17 | +1.40 | -0.33 | +3.09 |
| q9_steplabel_acl_v4 | Fitzpatrick17k | Mal. Sens. | 3000 | 73.27 | 66.47 | +6.80 | +4.15 | +9.38 |
| q9_steplabel_acl_v4 | Derm7pt_findings | Pos. F1 | 2765 | 49.92 | 60.36 | -10.44 | -14.45 | -6.37 |
| q9_steplabel_acl_v4 | Derm7pt_findings | Neg. Spec. | 2765 | 68.05 | 88.48 | -20.43 | -23.24 | -17.68 |
| q9_steplabel_acl_v4 | SkinCon | Pos. F1 | 31008 | 25.28 | 62.46 | -37.18 | -39.88 | -34.23 |
| q9_steplabel_acl_v4 | SkinCon | Neg. Spec. | 31008 | 76.46 | 94.17 | -17.71 | -20.30 | -15.17 |
| q9_steplabel_acl_v4 | SkinCon_seen | Pos. F1 | 24548 | 27.61 | 65.35 | -37.74 | -40.50 | -34.77 |
| q9_steplabel_acl_v4 | SkinCon_seen | Neg. Spec. | 24548 | 75.19 | 93.37 | -18.19 | -20.74 | -15.68 |
| q9_steplabel_acl_v4 | SkinCon_unseen | Pos. F1 | 6460 | 11.34 | 28.23 | -16.89 | -22.36 | -11.23 |
| q9_steplabel_acl_v4 | SkinCon_unseen | Neg. Spec. | 6460 | 81.06 | 97.04 | -15.99 | -18.76 | -13.26 |
| q9_steplabel_acl_v4 | IU-Xray | Pos. F1 | 607 | 48.78 | 88.42 | -39.64 | -52.72 | -27.72 |
| q9_steplabel_acl_v4 | IU-Xray | Neg. Spec. | 607 | 92.45 | 99.64 | -7.19 | -9.29 | -5.23 |
| q9_steplabel_acl_v4 | MedThinkVQA | Acc | 720 | 53.33 | 5.97 | +47.36 | +43.33 | +51.25 |
| mg4_outcome_acl_v2 | Derm7pt | BAcc | 395 | 37.17 | 1.65 | +35.52 | +27.70 | +43.46 |
| mg4_outcome_acl_v2 | Derm7pt | Mal. Sens. | 395 | 58.42 | 1.98 | +56.44 | +46.53 | +66.34 |
| mg4_outcome_acl_v2 | DDI | BAcc | 656 | 57.37 | 45.32 | +12.05 | +6.87 | +17.06 |
| mg4_outcome_acl_v2 | DDI | Mal. Sens. | 656 | 59.06 | 19.30 | +39.77 | +30.86 | +48.31 |
| mg4_outcome_acl_v2 | DDI-V-VI | BAcc | 207 | 48.53 | 43.22 | +5.31 | -4.18 | +14.75 |
| mg4_outcome_acl_v2 | DDI-V-VI | Mal. Sens. | 207 | 35.42 | 22.92 | +12.50 | -4.08 | +28.57 |
| mg4_outcome_acl_v2 | Fitzpatrick17k | BAcc | 3000 | 76.57 | 54.73 | +21.83 | +19.88 | +23.74 |
| mg4_outcome_acl_v2 | Fitzpatrick17k | Mal. Sens. | 3000 | 73.27 | 29.93 | +43.33 | +40.54 | +46.15 |
| mg4_outcome_acl_v2 | Derm7pt_findings | Pos. F1 | 2765 | 49.92 | 56.15 | -6.23 | -10.42 | -1.79 |
| mg4_outcome_acl_v2 | Derm7pt_findings | Neg. Spec. | 2765 | 68.05 | 88.82 | -20.76 | -23.76 | -17.75 |
| mg4_outcome_acl_v2 | SkinCon | Pos. F1 | 31008 | 25.28 | 58.12 | -32.84 | -35.60 | -29.84 |
| mg4_outcome_acl_v2 | SkinCon | Neg. Spec. | 31008 | 76.46 | 92.71 | -16.25 | -18.86 | -13.69 |
| mg4_outcome_acl_v2 | SkinCon_seen | Pos. F1 | 24548 | 27.61 | 60.76 | -33.16 | -35.90 | -30.21 |
| mg4_outcome_acl_v2 | SkinCon_seen | Neg. Spec. | 24548 | 75.19 | 91.67 | -16.48 | -19.04 | -13.98 |
| mg4_outcome_acl_v2 | SkinCon_unseen | Pos. F1 | 6460 | 11.34 | 27.13 | -15.79 | -21.03 | -10.40 |
| mg4_outcome_acl_v2 | SkinCon_unseen | Neg. Spec. | 6460 | 81.06 | 96.47 | -15.41 | -18.20 | -12.67 |
| mg4_outcome_acl_v2 | IU-Xray | Pos. F1 | 607 | 48.78 | 85.71 | -36.93 | -49.59 | -24.92 |
| mg4_outcome_acl_v2 | IU-Xray | Neg. Spec. | 607 | 92.45 | 99.10 | -6.65 | -8.74 | -4.62 |
| mg4_outcome_acl_v2 | MedThinkVQA | Acc | 720 | 53.33 | 18.89 | +34.44 | +30.14 | +38.75 |
| mg4_sonly_v1 | Derm7pt | BAcc | 395 | 37.17 | 0.40 | +36.77 | +29.49 | +44.11 |
| mg4_sonly_v1 | Derm7pt | Mal. Sens. | 395 | 58.42 | 1.98 | +56.44 | +46.53 | +66.34 |
| mg4_sonly_v1 | DDI | BAcc | 656 | 57.37 | 44.66 | +12.70 | +7.74 | +17.65 |
| mg4_sonly_v1 | DDI | Mal. Sens. | 656 | 59.06 | 13.45 | +45.61 | +37.14 | +54.02 |
| mg4_sonly_v1 | DDI-V-VI | BAcc | 207 | 48.53 | 39.37 | +9.16 | +0.20 | +18.26 |
| mg4_sonly_v1 | DDI-V-VI | Mal. Sens. | 207 | 35.42 | 14.58 | +20.83 | +5.40 | +36.36 |
| mg4_sonly_v1 | Fitzpatrick17k | BAcc | 3000 | 76.57 | 52.23 | +24.33 | +22.35 | +26.29 |
| mg4_sonly_v1 | Fitzpatrick17k | Mal. Sens. | 3000 | 73.27 | 25.13 | +48.13 | +45.28 | +50.93 |
| mg4_sonly_v1 | Derm7pt_findings | Pos. F1 | 2765 | 49.92 | 50.75 | -0.84 | -5.58 | +4.15 |
| mg4_sonly_v1 | Derm7pt_findings | Neg. Spec. | 2765 | 68.05 | 93.13 | -25.07 | -28.02 | -22.23 |
| mg4_sonly_v1 | SkinCon | Pos. F1 | 31008 | 25.28 | 59.23 | -33.95 | -36.72 | -30.99 |
| mg4_sonly_v1 | SkinCon | Neg. Spec. | 31008 | 76.46 | 93.36 | -16.90 | -19.50 | -14.36 |
| mg4_sonly_v1 | SkinCon_seen | Pos. F1 | 24548 | 27.61 | 62.16 | -34.56 | -37.31 | -31.59 |
| mg4_sonly_v1 | SkinCon_seen | Neg. Spec. | 24548 | 75.19 | 92.49 | -17.30 | -19.86 | -14.79 |
| mg4_sonly_v1 | SkinCon_unseen | Pos. F1 | 6460 | 11.34 | 26.05 | -14.71 | -19.78 | -9.44 |
| mg4_sonly_v1 | SkinCon_unseen | Neg. Spec. | 6460 | 81.06 | 96.48 | -15.43 | -18.20 | -12.71 |
| mg4_sonly_v1 | IU-Xray | Pos. F1 | 607 | 48.78 | 85.11 | -36.33 | -50.00 | -24.45 |
| mg4_sonly_v1 | IU-Xray | Neg. Spec. | 607 | 92.45 | 99.46 | -7.01 | -9.11 | -4.99 |
| mg4_sonly_v1 | MedThinkVQA | Acc | 720 | 53.33 | 17.50 | +35.83 | +31.39 | +40.14 |
| mg4_cvc_enh_v1 | Derm7pt | BAcc | 395 | 37.17 | 9.53 | +27.64 | +18.46 | +36.61 |
| mg4_cvc_enh_v1 | Derm7pt | Mal. Sens. | 395 | 58.42 | 16.83 | +41.58 | +29.70 | +52.48 |
| mg4_cvc_enh_v1 | DDI | BAcc | 656 | 57.37 | 46.14 | +11.23 | +6.33 | +16.16 |
| mg4_cvc_enh_v1 | DDI | Mal. Sens. | 656 | 59.06 | 12.28 | +46.78 | +38.25 | +55.03 |
| mg4_cvc_enh_v1 | DDI-V-VI | BAcc | 207 | 48.53 | 42.51 | +6.01 | -3.12 | +15.31 |
| mg4_cvc_enh_v1 | DDI-V-VI | Mal. Sens. | 207 | 35.42 | 14.58 | +20.83 | +5.17 | +36.36 |
| mg4_cvc_enh_v1 | Fitzpatrick17k | BAcc | 3000 | 76.57 | 51.90 | +24.67 | +22.80 | +26.54 |
| mg4_cvc_enh_v1 | Fitzpatrick17k | Mal. Sens. | 3000 | 73.27 | 19.40 | +53.87 | +51.07 | +56.64 |
| mg4_cvc_enh_v1 | Derm7pt_findings | Pos. F1 | 2765 | 49.92 | 47.52 | +2.39 | -2.74 | +7.89 |
| mg4_cvc_enh_v1 | Derm7pt_findings | Neg. Spec. | 2765 | 68.05 | 93.61 | -25.56 | -28.54 | -22.65 |
| mg4_cvc_enh_v1 | SkinCon | Pos. F1 | 31008 | 25.28 | 59.73 | -34.45 | -37.22 | -31.45 |
| mg4_cvc_enh_v1 | SkinCon | Neg. Spec. | 31008 | 76.46 | 93.45 | -16.99 | -19.60 | -14.44 |
| mg4_cvc_enh_v1 | SkinCon_seen | Pos. F1 | 24548 | 27.61 | 62.51 | -34.90 | -37.66 | -31.92 |
| mg4_cvc_enh_v1 | SkinCon_seen | Neg. Spec. | 24548 | 75.19 | 92.55 | -17.36 | -19.92 | -14.84 |
| mg4_cvc_enh_v1 | SkinCon_unseen | Pos. F1 | 6460 | 11.34 | 27.33 | -15.99 | -21.09 | -10.70 |
| mg4_cvc_enh_v1 | SkinCon_unseen | Neg. Spec. | 6460 | 81.06 | 96.72 | -15.67 | -18.44 | -12.95 |
| mg4_cvc_enh_v1 | IU-Xray | Pos. F1 | 607 | 48.78 | 83.87 | -35.09 | -48.17 | -23.29 |
| mg4_cvc_enh_v1 | IU-Xray | Neg. Spec. | 607 | 92.45 | 99.46 | -7.01 | -9.11 | -5.03 |
| mg4_cvc_enh_v1 | MedThinkVQA | Acc | 720 | 53.33 | 30.00 | +23.33 | +18.61 | +28.19 |
| mg4_cvc_acl_v4 | Derm7pt | BAcc | 395 | 37.17 | 3.23 | +33.94 | +26.02 | +41.98 |
| mg4_cvc_acl_v4 | Derm7pt | Mal. Sens. | 395 | 58.42 | 9.90 | +48.51 | +36.63 | +59.41 |
| mg4_cvc_acl_v4 | DDI | BAcc | 656 | 57.37 | 48.48 | +8.89 | +3.81 | +13.73 |
| mg4_cvc_acl_v4 | DDI | Mal. Sens. | 656 | 59.06 | 13.45 | +45.61 | +37.22 | +53.80 |
| mg4_cvc_acl_v4 | DDI-V-VI | BAcc | 207 | 48.53 | 44.93 | +3.60 | -5.12 | +12.56 |
| mg4_cvc_acl_v4 | DDI-V-VI | Mal. Sens. | 207 | 35.42 | 12.50 | +22.92 | +8.33 | +37.74 |
| mg4_cvc_acl_v4 | Fitzpatrick17k | BAcc | 3000 | 76.57 | 52.93 | +23.63 | +21.79 | +25.46 |
| mg4_cvc_acl_v4 | Fitzpatrick17k | Mal. Sens. | 3000 | 73.27 | 21.07 | +52.20 | +49.38 | +54.97 |
| mg4_cvc_acl_v4 | Derm7pt_findings | Pos. F1 | 2765 | 49.92 | 54.38 | -4.46 | -8.89 | +0.17 |
| mg4_cvc_acl_v4 | Derm7pt_findings | Neg. Spec. | 2765 | 68.05 | 90.80 | -22.75 | -25.69 | -19.83 |
| mg4_cvc_acl_v4 | SkinCon | Pos. F1 | 31008 | 25.28 | 55.46 | -30.18 | -32.91 | -27.23 |
| mg4_cvc_acl_v4 | SkinCon | Neg. Spec. | 31008 | 76.46 | 91.45 | -14.99 | -17.60 | -12.44 |
| mg4_cvc_acl_v4 | SkinCon_seen | Pos. F1 | 24548 | 27.61 | 58.73 | -31.12 | -33.87 | -28.14 |
| mg4_cvc_acl_v4 | SkinCon_seen | Neg. Spec. | 24548 | 75.19 | 90.63 | -15.44 | -18.00 | -12.94 |
| mg4_cvc_acl_v4 | SkinCon_unseen | Pos. F1 | 6460 | 11.34 | 24.79 | -13.45 | -17.72 | -9.00 |
| mg4_cvc_acl_v4 | SkinCon_unseen | Neg. Spec. | 6460 | 81.06 | 94.43 | -13.38 | -16.21 | -10.62 |
| mg4_cvc_acl_v4 | IU-Xray | Pos. F1 | 607 | 48.78 | 84.85 | -36.07 | -48.37 | -24.51 |
| mg4_cvc_acl_v4 | IU-Xray | Neg. Spec. | 607 | 92.45 | 98.92 | -6.47 | -8.61 | -4.41 |
| mg4_cvc_acl_v4 | MedThinkVQA | Acc | 720 | 53.33 | 22.50 | +30.83 | +26.25 | +35.28 |
| mg4_steplabel_acl_v4 | Derm7pt | BAcc | 395 | 37.17 | 0.79 | +36.38 | +29.13 | +43.91 |
| mg4_steplabel_acl_v4 | Derm7pt | Mal. Sens. | 395 | 58.42 | 3.96 | +54.46 | +43.56 | +65.35 |
| mg4_steplabel_acl_v4 | DDI | BAcc | 656 | 57.37 | 41.52 | +15.85 | +10.72 | +20.95 |
| mg4_steplabel_acl_v4 | DDI | Mal. Sens. | 656 | 59.06 | 15.20 | +43.86 | +35.00 | +52.47 |
| mg4_steplabel_acl_v4 | DDI-V-VI | BAcc | 207 | 48.53 | 37.26 | +11.26 | +1.85 | +20.60 |
| mg4_steplabel_acl_v4 | DDI-V-VI | Mal. Sens. | 207 | 35.42 | 16.67 | +18.75 | +2.38 | +35.29 |
| mg4_steplabel_acl_v4 | Fitzpatrick17k | BAcc | 3000 | 76.57 | 53.23 | +23.33 | +21.40 | +25.26 |
| mg4_steplabel_acl_v4 | Fitzpatrick17k | Mal. Sens. | 3000 | 73.27 | 29.20 | +44.07 | +41.29 | +46.83 |
| mg4_steplabel_acl_v4 | Derm7pt_findings | Pos. F1 | 2765 | 49.92 | 50.40 | -0.48 | -5.09 | +4.35 |
| mg4_steplabel_acl_v4 | Derm7pt_findings | Neg. Spec. | 2765 | 68.05 | 92.88 | -24.83 | -27.68 | -22.04 |
| mg4_steplabel_acl_v4 | SkinCon | Pos. F1 | 31008 | 25.28 | 59.64 | -34.36 | -37.16 | -31.34 |
| mg4_steplabel_acl_v4 | SkinCon | Neg. Spec. | 31008 | 76.46 | 93.37 | -16.91 | -19.51 | -14.35 |
| mg4_steplabel_acl_v4 | SkinCon_seen | Pos. F1 | 24548 | 27.61 | 62.57 | -34.96 | -37.76 | -31.95 |
| mg4_steplabel_acl_v4 | SkinCon_seen | Neg. Spec. | 24548 | 75.19 | 92.48 | -17.29 | -19.85 | -14.79 |
| mg4_steplabel_acl_v4 | SkinCon_unseen | Pos. F1 | 6460 | 11.34 | 25.95 | -14.61 | -19.75 | -9.27 |
| mg4_steplabel_acl_v4 | SkinCon_unseen | Neg. Spec. | 6460 | 81.06 | 96.56 | -15.51 | -18.31 | -12.78 |
| mg4_steplabel_acl_v4 | IU-Xray | Pos. F1 | 607 | 48.78 | 84.54 | -35.76 | -48.64 | -24.50 |
| mg4_steplabel_acl_v4 | IU-Xray | Neg. Spec. | 607 | 92.45 | 99.10 | -6.65 | -8.79 | -4.63 |
| mg4_steplabel_acl_v4 | MedThinkVQA | Acc | 720 | 53.33 | 24.72 | +28.61 | +24.03 | +33.19 |

## A2 Part 1 · 2026-12-22T22:10:04Z

Authenticated 11,934 of 11,934 scheduled requests. All order pairs were reconciled with their offline commitments. Cumulative TASK-018 settlements total CNY 144.35281532 with CNY 31.94880000 reserved, including all unresolved transmissions. No peak admissions. [Review aggregate estimates and unassessable cases](TASK-018_a2_blind_judge.md).

## A2 Part 2 · 2026-12-22T23:16:29Z

Authenticated 7,956 of 7,956 scheduled requests. All order pairs were reconciled with their offline commitments. Cumulative TASK-018 settlements total CNY 188.48080260 with CNY 31.94880000 reserved, including all unresolved transmissions. No peak admissions. [Review aggregate estimates and unassessable cases](TASK-018_a2_blind_judge.md).
