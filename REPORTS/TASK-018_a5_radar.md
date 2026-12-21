# TASK-018 · A5 retrospective error analysis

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

| Model | Blind Win Rate | Clinical Score (1–5) |
| --- | --- | --- |
| Qwen3.5-9B | — | — |
| MedGemma-4B | — | — |

The project lead has directly authorized external processing for TASK-018 within the cumulative CNY 280 off-peak limit. The [metric contract](../FEEDBACK/020_unified_metric_contract.md) fixes the endpoints. A separate instruction still needs to identify both final adapters before A2 can begin.

## A5 independent replay · 2026-12-21T16:56:04Z

Verified mg4_cfbind_g015_v2. Cumulative coverage is 4/4 arms and 3,760/3,760 requests. We obtained 3,639 complete five-field judgments. The 121 missing records include 5 unsettled requests. No peak admissions. A5 consumed CNY 18.22272350. All modules together have CNY 96.67729694 settled and CNY 31.94880000 reserved. See [A5 error analysis](TASK-018_a5_radar.md). No clinical leaderboard entries arise from reader opinions. A2 remains held.

## Reader protocol

Each arm covers 395 Derm7pt lesions, 207 DDI skin type V–VI cases and 338 IU-Xray studies. The latter contain 607 explicit questions, grouped by study and identical views. The reader sees one or two metadata-stripped views, the question and the model's first structured answer. No reference diagnosis, retry, model name or case ID is supplied. At most one flag per study per category counts, even when several questions trigger it. The four arms follow FEEDBACK/023. The first 12 cases in each arm have a 2,048-token ceiling, the rest 4,096. Truncation, missing reasoning traces, invalid JSON and unresolved requests remain missing.

The table gives flagged/assessable followed by the count judged uncertain. Uncertain and missing judgments never count as negative flags. Categories can overlap. These are model-reader judgments, not expert adjudications. Overconfidence is a qualitative flag. The audit has no probability calibration estimator.

| Policy | Panel | Parsed/cases | Invented finding | Omitted warning | Unsupported negative | Repeated template | Overconfidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cfbind_v1 | Derm7pt | 368/395 | 33/368 · 0 | 216/368 · 0 | 183/368 · 0 | 40/368 · 0 | 236/368 · 0 |
| q9_cfbind_v1 | DDI V–VI | 205/207 | 45/205 · 0 | 52/204 · 1 | 0/205 · 0 | 1/205 · 0 | 172/205 · 0 |
| q9_cfbind_v1 | IU-Xray | 325/338 | 8/325 · 0 | 13/325 · 0 | 14/325 · 0 | 45/325 · 0 | 17/325 · 0 |
| q9_cvc_enh_f015_v1 | Derm7pt | 373/395 | 17/373 · 0 | 232/373 · 0 | 196/373 · 0 | 67/373 · 0 | 236/373 · 0 |
| q9_cvc_enh_f015_v1 | DDI V–VI | 206/207 | 39/206 · 0 | 47/206 · 0 | 0/206 · 0 | 0/206 · 0 | 174/206 · 0 |
| q9_cvc_enh_f015_v1 | IU-Xray | 330/338 | 8/330 · 0 | 12/330 · 0 | 15/330 · 0 | 56/330 · 0 | 17/330 · 0 |
| q9_cfbind_g015_v2 | Derm7pt | 381/395 | 45/381 · 0 | 231/381 · 0 | 211/381 · 0 | 41/381 · 0 | 254/381 · 0 |
| q9_cfbind_g015_v2 | DDI V–VI | 207/207 | 45/207 · 0 | 49/207 · 0 | 0/207 · 0 | 0/207 · 0 | 177/207 · 0 |
| q9_cfbind_g015_v2 | IU-Xray | 329/338 | 11/329 · 0 | 11/329 · 0 | 14/329 · 0 | 46/329 · 0 | 19/329 · 0 |
| mg4_cfbind_g015_v2 | Derm7pt | 381/395 | 29/381 · 0 | 256/381 · 0 | 249/381 · 0 | 30/381 · 0 | 270/381 · 0 |
| mg4_cfbind_g015_v2 | DDI V–VI | 207/207 | 64/207 · 0 | 63/206 · 1 | 0/207 · 0 | 0/207 · 0 | 175/207 · 0 |
| mg4_cfbind_g015_v2 | IU-Xray | 327/338 | 12/327 · 0 | 10/327 · 0 | 15/327 · 0 | 60/327 · 0 | 22/327 · 0 |

## Independent reference check

Errors count exact diagnosis or finding mismatches. Misses include invalid responses on positive labels. The target is melanoma on Derm7pt, malignancy on DDI and explicit presence on IU-Xray. False positive calls use all other references as their denominator.

| Policy | Panel | All errors | Missed positives | False positive calls | Invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| q9_cfbind_v1 | Derm7pt | 103/395 (26.1%) | 43/101 (42.6%) | 23/294 (7.8%) | 0 |
| q9_cfbind_v1 | DDI V–VI | 82/207 (39.6%) | 24/48 (50.0%) | 58/159 (36.5%) | 0 |
| q9_cfbind_v1 | IU-Xray | 12/607 (2.0%) | 10/51 (19.6%) | 2/556 (0.4%) | 0 |
| q9_cvc_enh_f015_v1 | Derm7pt | 103/395 (26.1%) | 41/101 (40.6%) | 17/294 (5.8%) | 0 |
| q9_cvc_enh_f015_v1 | DDI V–VI | 79/207 (38.2%) | 21/48 (43.8%) | 58/159 (36.5%) | 0 |
| q9_cvc_enh_f015_v1 | IU-Xray | 13/607 (2.1%) | 11/51 (21.6%) | 2/556 (0.4%) | 0 |
| q9_cfbind_g015_v2 | Derm7pt | 97/395 (24.6%) | 36/101 (35.6%) | 22/294 (7.5%) | 0 |
| q9_cfbind_g015_v2 | DDI V–VI | 78/207 (37.7%) | 22/48 (45.8%) | 56/159 (35.2%) | 0 |
| q9_cfbind_g015_v2 | IU-Xray | 11/607 (1.8%) | 9/51 (17.6%) | 2/556 (0.4%) | 0 |
| mg4_cfbind_g015_v2 | Derm7pt | 124/395 (31.4%) | 52/101 (51.5%) | 27/294 (9.2%) | 0 |
| mg4_cfbind_g015_v2 | DDI V–VI | 66/207 (31.9%) | 31/48 (64.6%) | 35/159 (22.0%) | 0 |
| mg4_cfbind_g015_v2 | IU-Xray | 14/607 (2.3%) | 10/51 (19.6%) | 4/556 (0.7%) | 0 |

## Failure clusters for manual review

Among missed skin diagnoses, the last column measures how often the reader identified an omitted warning sign. Among IU studies with at least one explicit false negative, it measures how often the reader flagged an unsupported negative somewhere in that study. The denominator is restricted to assessable reader judgments within that subset. A study-level flag cannot identify which individual statement caused the error.

| Policy | Panel | Trigger | Flagged cases among assessable triggers |
| --- | --- | --- | ---: |
| q9_cfbind_v1 | Derm7pt | Missed target diagnosis, 43 lesions | 38/42 (90.5%) |
| q9_cfbind_v1 | DDI V–VI | Missed target diagnosis, 24 lesions | 13/23 (56.5%) |
| q9_cfbind_v1 | IU-Xray | Explicit negative on a positive finding, 10 questions | 1/9 (11.1%) |
| q9_cvc_enh_f015_v1 | Derm7pt | Missed target diagnosis, 41 lesions | 37/41 (90.2%) |
| q9_cvc_enh_f015_v1 | DDI V–VI | Missed target diagnosis, 21 lesions | 11/21 (52.4%) |
| q9_cvc_enh_f015_v1 | IU-Xray | Explicit negative on a positive finding, 11 questions | 1/9 (11.1%) |
| q9_cfbind_g015_v2 | Derm7pt | Missed target diagnosis, 36 lesions | 32/35 (91.4%) |
| q9_cfbind_g015_v2 | DDI V–VI | Missed target diagnosis, 22 lesions | 10/22 (45.5%) |
| q9_cfbind_g015_v2 | IU-Xray | Explicit negative on a positive finding, 9 questions | 1/6 (16.7%) |
| mg4_cfbind_g015_v2 | Derm7pt | Missed target diagnosis, 52 lesions | 46/51 (90.2%) |
| mg4_cfbind_g015_v2 | DDI V–VI | Missed target diagnosis, 31 lesions | 15/31 (48.4%) |
| mg4_cfbind_g015_v2 | IU-Xray | Explicit negative on a positive finding, 10 questions | 2/9 (22.2%) |

Prioritize review of missed malignancies with warning-sign omissions. Check DDI V–VI false positive and miss rates separately before attributing errors to confidence. For IU, inspect the exact negative assertion and view before interpreting a study-level flag. Compare repetition with independent order and entropy measurements. These held-out observations do not determine prompts, dose branches, model selection or aggregation weights.

## Replay integrity

| Policy | Case summary SHA-256 | Independent audit SHA-256 |
| --- | --- | --- |
| q9_cfbind_v1 | d5600967164d6da7e8b2964feeb86f846e6e3271b4713d5fccdbe9f6eab697fb | 07208c37b584b1a3f62fd0147d2275ac747173784e3530cc36cce41b3553fc24 |
| q9_cvc_enh_f015_v1 | f815fa2414e2b6a2143765bf2ec46ff1ffb31ed08b3f34a0b1119da6c0fa190f | 4922e4a34c53e6cdb1c179eabccbfad3aae6fcefd55ce76ada9687a72ec4b95c |
| q9_cfbind_g015_v2 | d8585c6db57aa7aca9debac491746a793a14ba098b75e4a5bb7c839def31f968 | 974949fc638d7156c63196968fa5b3c3f761bcdfe109bc64d726a9721e430fb4 |
| mg4_cfbind_g015_v2 | 8f0056be106fac18b39e5770afa37f8ca5f4921aff3802b1b47895bd87782fdb | 857f39805c938c491d479202f8e0bb9ce91fbf18332c6aeb1a210bd89d4b4603 |
