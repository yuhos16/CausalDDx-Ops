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

A dash means the external service has supplied no measurement. The clinical columns are fixed across reference models, ablations and replications.

| Model | Policy | Derm7pt BAcc | Derm7pt Mal. Sens. | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| deepseek-flash | Zero-shot | — | — | — | — | — | — | — | — | — |

| Model | Policy | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| deepseek-flash | Zero-shot | — | — | — | — | — | — | — | — | — | — |

### A2 · Blind audit

| Model | Blind Win Rate | Clinical Score (1–5) |
| --- | --- | --- |
| Qwen3.5-9B | — | — |
| MedGemma-4B | — | — |

The project lead has directly authorized external processing for TASK-018 within the cumulative CNY 280 off-peak limit. The [metric contract](../FEEDBACK/020_unified_metric_contract.md) fixes the endpoints. A separate instruction still needs to identify both final adapters before A2 can begin.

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
