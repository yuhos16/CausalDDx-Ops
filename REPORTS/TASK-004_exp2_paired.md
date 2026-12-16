# TASK-004 · Audit Qwen3.5-9B initial paired comparisons

## Audit Qwen3.5-9B initial paired comparisons · 2026-12-16T13:17:35Z

Paired contrasts use the first unconstrained structured generation on Qwen3.5-9B. The comparison policy is CausalDDx after 600 updates. Every clinical prompt hash matched. Every reference and comparison point was checked against the original scores. Differences are CVC minus comparator in percentage points. Intervals are unadjusted 95% paired percentiles with 10,000 replicates and seed 2027.

### Outcome-GRPO 600

| Dataset | Metric | Queries | Units | Base % | CVC % | Difference [95% CI] |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Accuracy | 395 | 395 | 74.94 | 75.95 | +1.01 [-1.01, +3.04] |
| Derm7pt | Balanced accuracy | 395 | 395 | 57.20 | 63.22 | +6.02 [+1.75, +10.98] |
| Derm7pt | Melanoma recall | 395 | 395 | 60.40 | 56.44 | -3.96 [-9.90, +0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.98 | 57.31 | -4.66 [-7.33, -2.21] |
| Derm7pt_findings | Negative specificity | 2765 | 395 | 89.21 | 93.71 | +4.50 [+3.44, +5.59] |
| SkinCon | Positive F1 | 31008 | 644 | 62.85 | 62.18 | -0.67 [-1.16, -0.17] |
| SkinCon | Negative specificity | 31008 | 644 | 94.42 | 94.08 | -0.34 [-0.45, -0.24] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.59 | 64.69 | -0.90 [-1.38, -0.42] |
| SkinCon_seen | Negative specificity | 24548 | 644 | 93.58 | 93.20 | -0.38 [-0.51, -0.26] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.28 | 31.63 | +3.35 [+0.27, +6.78] |
| SkinCon_unseen | Negative specificity | 6460 | 644 | 97.44 | 97.25 | -0.19 [-0.38, +0.00] |
| DDI | Accuracy | 656 | 656 | 61.74 | 59.76 | -1.98 [-4.57, +0.61] |
| DDI | Balanced accuracy | 656 | 656 | 64.85 | 62.75 | -2.10 [-5.16, +0.80] |
| DDI | Malignant recall | 656 | 656 | 71.35 | 69.01 | -2.34 [-7.55, +2.63] |
| DDI-V-VI | Accuracy | 207 | 207 | 59.42 | 58.94 | -0.48 [-5.31, +4.35] |
| DDI-V-VI | Balanced accuracy | 207 | 207 | 59.04 | 57.27 | -1.77 [-8.17, +4.57] |
| DDI-V-VI | Malignant recall | 207 | 207 | 58.33 | 54.17 | -4.17 [-15.79, +7.41] |
| Fitzpatrick17k | Accuracy | 3000 | 3000 | 77.67 | 78.93 | +1.27 [+0.30, +2.23] |
| Fitzpatrick17k | Balanced accuracy | 3000 | 3000 | 77.67 | 78.93 | +1.27 [+0.28, +2.24] |
| Fitzpatrick17k | Malignant recall | 3000 | 3000 | 70.20 | 72.47 | +2.27 [+0.73, +3.79] |
| MedThinkVQA | Accuracy | 720 | 720 | 43.33 | 45.14 | +1.81 [+0.42, +3.19] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Negative specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |

### Trace structure

The parser marks a complete trace only when observations, a differential and an answer are present. This test is independent of whether the requested label is recognized.

| Run | D7 % | D7 checklist % | SkinCon % | DDI % | Fitz % | VQA % | IU % | V–VI unparsed |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v3 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 0/207 |
| q9_outcome_acl_v2 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 0/207 |

Derm7pt diagnosis comparisons are stratified by true diagnosis. Each checklist is resampled as one lesion. SkinCon keeps all questions from one of 644 content groups together. IU-Xray preserves its 338 study groups. Other units follow their dataset manifests. Patient linkage and between-seed variation are unavailable. Interval coverage is descriptive and unadjusted for multiple comparisons. The local aggregate digest is 5bd03031b96701e9e47a31dc3804cffbec41ab21d9b93a3d3ac65dee0108764a.

## Explain the Qwen balanced accuracy difference by diagnosis · 2026-12-16T13:20:25Z

For Qwen, CVC versus Outcome changed five-way Derm7pt balanced accuracy by +6.02 [+1.75, +10.98] pp, macro F1 by +5.66 [+0.98, +10.94] pp and accuracy by +1.01 [-1.01, +3.04] pp. The net change was four correct answers in 395. Three additional correct decisions in 19 seborrheic keratoses accounted for 3.16 pp of balanced accuracy and five additional correct Other answers for 2.50 pp. The five-class average hides a net loss of four correct melanoma decisions. Among 101 melanomas, CVC recovered two and lost six. These decisions do not support a general melanoma safety benefit.

| Diagnosis | Support | Outcome calls | CVC calls | Outcome correct | CVC correct | Gained | Lost | BAcc contribution in pp |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| basal cell carcinoma | 16 | 29 | 30 | 11 | 12 | 1 | 0 | +1.25 |
| nevus | 219 | 247 | 243 | 200 | 199 | 1 | 2 | -0.09 |
| melanoma | 101 | 79 | 73 | 61 | 57 | 2 | 6 | -0.79 |
| other | 40 | 33 | 40 | 22 | 27 | 5 | 0 | +2.50 |
| seborrheic keratosis | 19 | 6 | 9 | 2 | 5 | 3 | 0 | +3.16 |

The class breakdown and the interval on macro F1 follow the initial paired comparison. Support counts the true class. Calls count all responses with that label. Each contribution is the paired recall change divided by five. The missing Outcome answer remains an error. The 10,000 paired resamples preserve true strata and keep both predicted labels including invalid responses. The unadjusted 95% intervals omit training variability. Every originally reported metric and interval was unchanged on replay. The complete class report is local at /225045038/CausalDDx/outputs/acl_paper/q9_split.json with SHA-256 886870fca87c0ee7a311e96d1f24e10d367d44cf9a151fd36d79f13986519081.
