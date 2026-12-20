# TASK-018 · Training controls and external reference

## Unified Canonical Scorecard

### A1 · Local training controls

Values are percentages on explicit training findings answered by both readers. These in-sample controls provide no held-out or external comparison. All accounting, missingness and secondary diagnostics appear in the audit appendix.

| Training reader | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon Pos. F1 | SkinCon Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B | 76.54 | 94.77 | 63.13 | 91.65 | 97.17 | 99.72 |
| MedGemma-4B | 61.54 | 91.37 | 59.96 | 90.74 | 94.74 | 99.30 |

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
