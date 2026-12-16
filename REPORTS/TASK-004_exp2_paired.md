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

## Audit Qwen3.5-9B core paired comparisons · 2026-12-16T14:51:20Z

Paired contrasts use the first unconstrained structured generation on Qwen3.5-9B. The comparison policy is CausalDDx after 600 updates. Every clinical prompt hash matched. Every reference and comparison point was checked against the original scores. Differences are CVC minus comparator in percentage points. Intervals are unadjusted 95% paired percentiles with 10,000 replicates and seed 2027.

### SFT-Only

| Dataset | Metric | Queries | Units | Base % | CVC % | Difference [95% CI] |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Accuracy | 395 | 395 | 70.89 | 75.95 | +5.06 [+2.03, +8.10] |
| Derm7pt | Balanced accuracy | 395 | 395 | 44.28 | 63.22 | +18.94 [+11.45, +26.56] |
| Derm7pt | Macro F1 | 395 | 395 | 44.54 | 61.41 | +16.87 [+9.32, +24.29] |
| Derm7pt | Melanoma recall | 395 | 395 | 53.47 | 56.44 | +2.97 [-2.97, +8.91] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 47.87 | 57.31 | +9.44 [+6.53, +12.57] |
| Derm7pt_findings | Negative specificity | 2765 | 395 | 97.53 | 93.71 | -3.82 [-4.77, -2.96] |
| SkinCon | Positive F1 | 31008 | 644 | 62.30 | 62.18 | -0.12 [-0.74, +0.52] |
| SkinCon | Negative specificity | 31008 | 644 | 94.42 | 94.08 | -0.35 [-0.48, -0.21] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.52 | 64.69 | +0.17 [-0.42, +0.77] |
| SkinCon_seen | Negative specificity | 24548 | 644 | 93.42 | 93.20 | -0.22 [-0.37, -0.07] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.95 | 31.63 | +0.68 [-2.27, +3.83] |
| SkinCon_unseen | Negative specificity | 6460 | 644 | 98.06 | 97.25 | -0.81 [-1.05, -0.59] |
| DDI | Accuracy | 656 | 656 | 50.91 | 59.76 | +8.84 [+5.49, +12.35] |
| DDI | Balanced accuracy | 656 | 656 | 59.23 | 62.75 | +3.52 [-0.00, +7.00] |
| DDI | Malignant recall | 656 | 656 | 76.61 | 69.01 | -7.60 [-13.61, -1.89] |
| DDI-V-VI | Accuracy | 207 | 207 | 46.86 | 58.94 | +12.08 [+6.28, +18.36] |
| DDI-V-VI | Balanced accuracy | 207 | 207 | 55.23 | 57.27 | +2.04 [-4.43, +8.08] |
| DDI-V-VI | Malignant recall | 207 | 207 | 70.83 | 54.17 | -16.67 [-28.00, -6.89] |
| Fitzpatrick17k | Accuracy | 3000 | 3000 | 74.77 | 78.93 | +4.17 [+2.77, +5.53] |
| Fitzpatrick17k | Balanced accuracy | 3000 | 3000 | 74.77 | 78.93 | +4.17 [+2.78, +5.51] |
| Fitzpatrick17k | Malignant recall | 3000 | 3000 | 73.07 | 72.47 | -0.60 [-2.63, +1.40] |
| MedThinkVQA | Accuracy | 720 | 720 | 42.64 | 45.14 | +2.50 [+0.83, +4.17] |
| IU-Xray | Positive F1 | 607 | 338 | 86.67 | 86.02 | -0.65 [-4.48, +2.98] |
| IU-Xray | Negative specificity | 607 | 338 | 100.00 | 99.64 | -0.36 [-0.91, +0.00] |

| Diagnosis | Support | Base calls | CVC calls | Base correct | CVC correct | Gained | Lost | Recall difference [95% CI] | Contribution to BAcc in pp |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| basal cell carcinoma | 16 | 20 | 30 | 8 | 12 | 5 | 1 | +25.00 [+0.00, +50.00] | +5.00 |
| nevus | 219 | 287 | 243 | 209 | 199 | 0 | 10 | -4.57 [-7.31, -1.83] | -0.91 |
| melanoma | 101 | 76 | 73 | 54 | 57 | 6 | 3 | +2.97 [-2.97, +8.91] | +0.59 |
| other | 40 | 12 | 40 | 9 | 27 | 18 | 0 | +45.00 [+30.00, +60.00] | +9.00 |
| seborrheic keratosis | 19 | 0 | 9 | 0 | 5 | 5 | 0 | +26.32 [+10.53, +47.37] | +5.26 |

The class breakdown and macro F1 interval were added after the first Outcome comparison. Each contribution is the change in recall divided by five. Gained and lost count paired changes in correctness. Rare diagnoses have small denominators. The macro F1 interval resamples joint predictions within true class, retaining false positives and invalid answers.

### Outcome-GRPO 600

| Dataset | Metric | Queries | Units | Base % | CVC % | Difference [95% CI] |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Accuracy | 395 | 395 | 74.94 | 75.95 | +1.01 [-1.01, +3.04] |
| Derm7pt | Balanced accuracy | 395 | 395 | 57.20 | 63.22 | +6.02 [+1.75, +10.98] |
| Derm7pt | Macro F1 | 395 | 395 | 55.76 | 61.41 | +5.66 [+0.98, +10.94] |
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

| Diagnosis | Support | Base calls | CVC calls | Base correct | CVC correct | Gained | Lost | Recall difference [95% CI] | Contribution to BAcc in pp |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| basal cell carcinoma | 16 | 29 | 30 | 11 | 12 | 1 | 0 | +6.25 [+0.00, +18.75] | +1.25 |
| nevus | 219 | 247 | 243 | 200 | 199 | 1 | 2 | -0.46 [-2.28, +0.91] | -0.09 |
| melanoma | 101 | 79 | 73 | 61 | 57 | 2 | 6 | -3.96 [-9.90, +0.99] | -0.79 |
| other | 40 | 33 | 40 | 22 | 27 | 5 | 0 | +12.50 [+2.50, +22.50] | +2.50 |
| seborrheic keratosis | 19 | 6 | 9 | 2 | 5 | 3 | 0 | +15.79 [+0.00, +31.58] | +3.16 |

The class breakdown and macro F1 interval were added after the first Outcome comparison. Each contribution is the change in recall divided by five. Gained and lost count paired changes in correctness. Rare diagnoses have small denominators. The macro F1 interval resamples joint predictions within true class, retaining false positives and invalid answers.

### Occlusion-VPMI-GRPO 600

| Dataset | Metric | Queries | Units | Base % | CVC % | Difference [95% CI] |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Accuracy | 395 | 395 | 74.43 | 75.95 | +1.52 [-1.27, +4.30] |
| Derm7pt | Balanced accuracy | 395 | 395 | 58.30 | 63.22 | +4.93 [-1.64, +11.66] |
| Derm7pt | Macro F1 | 395 | 395 | 57.49 | 61.41 | +3.92 [-1.26, +9.46] |
| Derm7pt | Melanoma recall | 395 | 395 | 63.37 | 56.44 | -6.93 [-13.86, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 64.94 | 57.31 | -7.63 [-11.09, -4.41] |
| Derm7pt_findings | Negative specificity | 2765 | 395 | 82.09 | 93.71 | +11.62 [+10.05, +13.21] |
| SkinCon | Positive F1 | 31008 | 644 | 57.85 | 62.18 | +4.33 [+3.64, +5.03] |
| SkinCon | Negative specificity | 31008 | 644 | 92.08 | 94.08 | +2.00 [+1.82, +2.18] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 60.83 | 64.69 | +3.86 [+3.17, +4.54] |
| SkinCon_seen | Negative specificity | 24548 | 644 | 91.23 | 93.20 | +1.97 [+1.78, +2.17] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.37 | 31.63 | +3.26 [+0.24, +6.12] |
| SkinCon_unseen | Negative specificity | 6460 | 644 | 95.15 | 97.25 | +2.10 [+1.73, +2.48] |
| DDI | Accuracy | 656 | 656 | 62.20 | 59.76 | -2.44 [-5.34, +0.46] |
| DDI | Balanced accuracy | 656 | 656 | 63.26 | 62.75 | -0.51 [-3.65, +2.78] |
| DDI | Malignant recall | 656 | 656 | 65.50 | 69.01 | +3.51 [-1.80, +8.98] |
| DDI-V-VI | Accuracy | 207 | 207 | 60.39 | 58.94 | -1.45 [-7.25, +4.35] |
| DDI-V-VI | Balanced accuracy | 207 | 207 | 56.03 | 57.27 | +1.24 [-5.70, +8.23] |
| DDI-V-VI | Malignant recall | 207 | 207 | 47.92 | 54.17 | +6.25 [-5.89, +18.87] |
| Fitzpatrick17k | Accuracy | 3000 | 3000 | 76.70 | 78.93 | +2.23 [+1.13, +3.30] |
| Fitzpatrick17k | Balanced accuracy | 3000 | 3000 | 76.70 | 78.93 | +2.23 [+1.14, +3.32] |
| Fitzpatrick17k | Malignant recall | 3000 | 3000 | 68.07 | 72.47 | +4.40 [+2.64, +6.17] |
| MedThinkVQA | Accuracy | 720 | 720 | 44.03 | 45.14 | +1.11 [-0.14, +2.36] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | -1.21 [-4.25, +0.00] |
| IU-Xray | Negative specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |

| Diagnosis | Support | Base calls | CVC calls | Base correct | CVC correct | Gained | Lost | Recall difference [95% CI] | Contribution to BAcc in pp |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| basal cell carcinoma | 16 | 27 | 30 | 11 | 12 | 3 | 2 | +6.25 [-18.75, +31.25] | +1.25 |
| nevus | 219 | 239 | 243 | 194 | 199 | 7 | 2 | +2.28 [-0.46, +5.02] | +0.46 |
| melanoma | 101 | 89 | 73 | 64 | 57 | 2 | 9 | -6.93 [-13.86, -0.99] | -1.39 |
| other | 40 | 31 | 40 | 22 | 27 | 5 | 0 | +12.50 [+2.50, +22.50] | +2.50 |
| seborrheic keratosis | 19 | 8 | 9 | 3 | 5 | 2 | 0 | +10.53 [+0.00, +26.32] | +2.11 |

The class breakdown and macro F1 interval were added after the first Outcome comparison. Each contribution is the change in recall divided by five. Gained and lost count paired changes in correctness. Rare diagnoses have small denominators. The macro F1 interval resamples joint predictions within true class, retaining false positives and invalid answers.

### Trace structure

The parser marks a complete trace only when observations, a differential and an answer are present. This test is independent of whether the requested label is recognized.

| Run | D7 % | D7 checklist % | SkinCon % | DDI % | Fitz % | VQA % | IU % | V–VI unparsed |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v3 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 0/207 |
| q9_sft_acl_v1 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 0/207 |
| q9_outcome_acl_v2 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 0/207 |
| q9_occlusion_acl_v2 | 99.75 | 100.00 | 100.00 | 100.00 | 99.97 | 100.00 | 100.00 | 0/207 |

Derm7pt diagnosis comparisons are stratified by true diagnosis. Each checklist is resampled as one lesion. SkinCon keeps all questions from one of 644 content groups together. IU-Xray preserves its 338 study groups. Other units follow their dataset manifests. Patient linkage and between-seed variation are unavailable. Interval coverage is descriptive and unadjusted for multiple comparisons. The local aggregate digest is 25533746ab6d27f5c6d3231f825053420e234a90bbe0658a04ca2134c2a21cdd.

## Audit Qwen3.5-9B ablations paired comparisons · 2026-12-16T18:34:11Z

Paired contrasts use the first unconstrained structured generation on Qwen3.5-9B. The comparison policy is CausalDDx after 600 updates. Every clinical prompt hash matched. Every reference and comparison point was checked against the original scores. Differences are CVC minus comparator in percentage points. Intervals are unadjusted 95% paired percentiles with 10,000 replicates and seed 2027.

| Run | Draws | At cap | Gate use % | Mean flip | Penalized % | Parent reward % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v3 | 153600 | 0 | 3.68 | 0.1999 | 2.32 | 0.74 |
| q9_cvc_no_gate_flip_acl_v3 | 153600 | 0 | 0.00 | 0.0000 | 2.26 | 0.71 |
| q9_cvc_no_risk_acl_v3 | 153600 | 0 | 3.77 | 0.1997 | 0.00 | 0.74 |

All three runs agreed on 24 training fields, the ordered 19,200 prompt hashes and the frozen models. The verifier replay agreed with the split computation. Gate use is the fraction of draws on which terminal credit was damped. Penalized means a malignant-to-benign prediction incurred the clinical cost. Removing that cost forces this counter to zero even when classification errors remain. Parent credit stays active in both ablations. The first ablation changes gating and flip together, so it cannot identify their separate effects.

### CVC w/o Faithfulness Gating and r_flip 600

| Dataset | Metric | Queries | Units | Base % | CVC % | Difference [95% CI] |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Accuracy | 395 | 395 | 74.68 | 75.95 | +1.27 [-0.51, +3.29] |
| Derm7pt | Balanced accuracy | 395 | 395 | 58.67 | 63.22 | +4.55 [+0.85, +9.10] |
| Derm7pt | Macro F1 | 395 | 395 | 57.79 | 61.41 | +3.62 [-0.21, +8.06] |
| Derm7pt | Melanoma recall | 395 | 395 | 58.42 | 56.44 | -1.98 [-6.93, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 57.95 | 57.31 | -0.64 [-2.21, +0.88] |
| Derm7pt_findings | Negative specificity | 2765 | 395 | 92.55 | 93.71 | +1.16 [+0.49, +1.84] |
| SkinCon | Positive F1 | 31008 | 644 | 63.11 | 62.18 | -0.94 [-1.40, -0.48] |
| SkinCon | Negative specificity | 31008 | 644 | 94.43 | 94.08 | -0.36 [-0.46, -0.26] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.70 | 64.69 | -1.01 [-1.47, -0.56] |
| SkinCon_seen | Negative specificity | 24548 | 644 | 93.56 | 93.20 | -0.37 [-0.49, -0.25] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.84 | 31.63 | +1.79 [-0.71, +4.78] |
| SkinCon_unseen | Negative specificity | 6460 | 644 | 97.58 | 97.25 | -0.33 [-0.51, -0.17] |
| DDI | Accuracy | 656 | 656 | 62.80 | 59.76 | -3.05 [-5.18, -0.91] |
| DDI | Balanced accuracy | 656 | 656 | 64.62 | 62.75 | -1.87 [-4.21, +0.41] |
| DDI | Malignant recall | 656 | 656 | 68.42 | 69.01 | +0.58 [-3.23, +4.37] |
| DDI-V-VI | Accuracy | 207 | 207 | 61.35 | 58.94 | -2.42 [-6.28, +1.45] |
| DDI-V-VI | Balanced accuracy | 207 | 207 | 58.12 | 57.27 | -0.85 [-4.91, +3.45] |
| DDI-V-VI | Malignant recall | 207 | 207 | 52.08 | 54.17 | +2.08 [-4.76, +9.52] |
| Fitzpatrick17k | Accuracy | 3000 | 3000 | 78.67 | 78.93 | +0.27 [-0.47, +1.03] |
| Fitzpatrick17k | Balanced accuracy | 3000 | 3000 | 78.67 | 78.93 | +0.27 [-0.48, +1.02] |
| Fitzpatrick17k | Malignant recall | 3000 | 3000 | 71.00 | 72.47 | +1.47 [+0.27, +2.69] |
| MedThinkVQA | Accuracy | 720 | 720 | 43.61 | 45.14 | +1.53 [+0.56, +2.50] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Negative specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |

| Diagnosis | Support | Base calls | CVC calls | Base correct | CVC correct | Gained | Lost | Recall difference [95% CI] | Contribution to BAcc in pp |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| basal cell carcinoma | 16 | 25 | 30 | 11 | 12 | 1 | 0 | +6.25 [+0.00, +18.75] | +1.25 |
| nevus | 219 | 247 | 243 | 198 | 199 | 2 | 1 | +0.46 [-0.91, +2.28] | +0.09 |
| melanoma | 101 | 77 | 73 | 59 | 57 | 2 | 4 | -1.98 [-6.93, +2.97] | -0.40 |
| other | 40 | 40 | 40 | 24 | 27 | 3 | 0 | +7.50 [+0.00, +15.00] | +1.50 |
| seborrheic keratosis | 19 | 6 | 9 | 3 | 5 | 2 | 0 | +10.53 [+0.00, +26.32] | +2.11 |

The class breakdown and macro F1 interval were added after the first Outcome comparison. Each contribution is the change in recall divided by five. Gained and lost count paired changes in correctness. Rare diagnoses have small denominators. The macro F1 interval resamples joint predictions within true class, retaining false positives and invalid answers.

### CVC w/o Clinical Risk Penalty 600

| Dataset | Metric | Queries | Units | Base % | CVC % | Difference [95% CI] |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Accuracy | 395 | 395 | 74.94 | 75.95 | +1.01 [-0.76, +2.78] |
| Derm7pt | Balanced accuracy | 395 | 395 | 61.56 | 63.22 | +1.67 [-1.12, +5.06] |
| Derm7pt | Macro F1 | 395 | 395 | 57.98 | 61.41 | +3.43 [+0.06, +7.48] |
| Derm7pt | Melanoma recall | 395 | 395 | 58.42 | 56.44 | -1.98 [-6.93, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.98 | 57.31 | -1.66 [-3.19, -0.20] |
| Derm7pt_findings | Negative specificity | 2765 | 395 | 92.40 | 93.71 | +1.31 [+0.76, +1.89] |
| SkinCon | Positive F1 | 31008 | 644 | 62.06 | 62.18 | +0.11 [-0.25, +0.47] |
| SkinCon | Negative specificity | 31008 | 644 | 93.97 | 94.08 | +0.11 [+0.04, +0.18] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.61 | 64.69 | +0.08 [-0.29, +0.45] |
| SkinCon_seen | Negative specificity | 24548 | 644 | 93.06 | 93.20 | +0.14 [+0.05, +0.22] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.73 | 31.63 | +0.90 [-0.77, +2.68] |
| SkinCon_unseen | Negative specificity | 6460 | 644 | 97.23 | 97.25 | +0.02 [-0.11, +0.14] |
| DDI | Accuracy | 656 | 656 | 59.76 | 59.76 | +0.00 [-1.37, +1.52] |
| DDI | Balanced accuracy | 656 | 656 | 62.37 | 62.75 | +0.38 [-1.26, +2.05] |
| DDI | Malignant recall | 656 | 656 | 67.84 | 69.01 | +1.17 [-1.69, +4.02] |
| DDI-V-VI | Accuracy | 207 | 207 | 58.45 | 58.94 | +0.48 [-2.42, +3.38] |
| DDI-V-VI | Balanced accuracy | 207 | 207 | 56.23 | 57.27 | +1.04 [-1.29, +4.02] |
| DDI-V-VI | Malignant recall | 207 | 207 | 52.08 | 54.17 | +2.08 [+0.00, +6.98] |
| Fitzpatrick17k | Accuracy | 3000 | 3000 | 78.70 | 78.93 | +0.23 [-0.43, +0.87] |
| Fitzpatrick17k | Balanced accuracy | 3000 | 3000 | 78.70 | 78.93 | +0.23 [-0.42, +0.87] |
| Fitzpatrick17k | Malignant recall | 3000 | 3000 | 71.47 | 72.47 | +1.00 [-0.07, +2.02] |
| MedThinkVQA | Accuracy | 720 | 720 | 44.44 | 45.14 | +0.69 [-0.14, +1.53] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Negative specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |

| Diagnosis | Support | Base calls | CVC calls | Base correct | CVC correct | Gained | Lost | Recall difference [95% CI] | Contribution to BAcc in pp |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| basal cell carcinoma | 16 | 35 | 30 | 12 | 12 | 0 | 0 | +0.00 [+0.00, +0.00] | +0.00 |
| nevus | 219 | 234 | 243 | 194 | 199 | 5 | 0 | +2.28 [+0.46, +4.57] | +0.46 |
| melanoma | 101 | 76 | 73 | 59 | 57 | 2 | 4 | -1.98 [-6.93, +2.97] | -0.40 |
| other | 40 | 43 | 40 | 28 | 27 | 0 | 1 | -2.50 [-7.50, +0.00] | -0.50 |
| seborrheic keratosis | 19 | 7 | 9 | 3 | 5 | 2 | 0 | +10.53 [+0.00, +26.32] | +2.11 |

The class breakdown and macro F1 interval were added after the first Outcome comparison. Each contribution is the change in recall divided by five. Gained and lost count paired changes in correctness. Rare diagnoses have small denominators. The macro F1 interval resamples joint predictions within true class, retaining false positives and invalid answers.

### Trace structure

The parser marks a complete trace only when observations, a differential and an answer are present. This test is independent of whether the requested label is recognized.

| Run | D7 % | D7 checklist % | SkinCon % | DDI % | Fitz % | VQA % | IU % | V–VI unparsed |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v3 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 0/207 |
| q9_cvc_no_gate_flip_acl_v3 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 0/207 |
| q9_cvc_no_risk_acl_v3 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 0/207 |

Derm7pt diagnosis comparisons are stratified by true diagnosis. Each checklist is resampled as one lesion. SkinCon keeps all questions from one of 644 content groups together. IU-Xray preserves its 338 study groups. Other units follow their dataset manifests. Patient linkage and between-seed variation are unavailable. Interval coverage is descriptive and unadjusted for multiple comparisons. The local aggregate digest is 0aadd4f3980f8f9aa91306d967660eb6acc5965a1c4b043d8f9b15c842db1189.

## Audit Qwen3.5-9B external paired comparisons · 2026-12-16T20:33:29Z

Paired contrasts use the first unconstrained structured generation on Qwen3.5-9B. The comparison policy is CausalDDx after 600 updates. Every clinical prompt hash matched. Every reference and comparison point was checked against the original scores. Differences are CVC minus comparator in percentage points. Intervals are unadjusted 95% paired percentiles with 10,000 replicates and seed 2027.

### VALOR (DermLIP) 600

| Dataset | Metric | Queries | Units | Base % | CVC % | Difference [95% CI] |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Accuracy | 395 | 395 | 74.43 | 75.95 | +1.52 [-1.01, +4.30] |
| Derm7pt | Balanced accuracy | 395 | 395 | 63.82 | 63.22 | -0.59 [-5.38, +4.14] |
| Derm7pt | Macro F1 | 395 | 395 | 59.76 | 61.41 | +1.65 [-2.67, +6.37] |
| Derm7pt | Melanoma recall | 395 | 395 | 63.37 | 56.44 | -6.93 [-13.86, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 62.81 | 57.31 | -5.49 [-8.15, -2.90] |
| Derm7pt_findings | Negative specificity | 2765 | 395 | 90.80 | 93.71 | +2.90 [+1.97, +3.86] |
| SkinCon | Positive F1 | 31008 | 644 | 62.89 | 62.18 | -0.72 [-1.28, -0.15] |
| SkinCon | Negative specificity | 31008 | 644 | 94.42 | 94.08 | -0.35 [-0.46, -0.24] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.46 | 64.69 | -0.77 [-1.33, -0.21] |
| SkinCon_seen | Negative specificity | 24548 | 644 | 93.55 | 93.20 | -0.35 [-0.48, -0.22] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.92 | 31.63 | +1.71 [-1.20, +5.02] |
| SkinCon_unseen | Negative specificity | 6460 | 644 | 97.60 | 97.25 | -0.35 [-0.56, -0.14] |
| DDI | Accuracy | 656 | 656 | 63.87 | 59.76 | -4.12 [-7.47, -0.76] |
| DDI | Balanced accuracy | 656 | 656 | 64.40 | 62.75 | -1.65 [-5.22, +1.98] |
| DDI | Malignant recall | 656 | 656 | 65.50 | 69.01 | +3.51 [-2.40, +9.60] |
| DDI-V-VI | Accuracy | 207 | 207 | 58.45 | 58.94 | +0.48 [-6.28, +7.25] |
| DDI-V-VI | Balanced accuracy | 207 | 207 | 53.32 | 57.27 | +3.95 [-3.59, +11.74] |
| DDI-V-VI | Malignant recall | 207 | 207 | 43.75 | 54.17 | +10.42 [-2.44, +24.07] |
| Fitzpatrick17k | Accuracy | 3000 | 3000 | 76.13 | 78.93 | +2.80 [+1.70, +3.93] |
| Fitzpatrick17k | Balanced accuracy | 3000 | 3000 | 76.13 | 78.93 | +2.80 [+1.70, +3.91] |
| Fitzpatrick17k | Malignant recall | 3000 | 3000 | 66.53 | 72.47 | +5.93 [+4.16, +7.71] |
| MedThinkVQA | Accuracy | 720 | 720 | 44.31 | 45.14 | +0.83 [-0.56, +2.22] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Negative specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |

| Diagnosis | Support | Base calls | CVC calls | Base correct | CVC correct | Gained | Lost | Recall difference [95% CI] | Contribution to BAcc in pp |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| basal cell carcinoma | 16 | 33 | 30 | 14 | 12 | 0 | 2 | -12.50 [-31.25, +0.00] | -2.50 |
| nevus | 219 | 221 | 243 | 186 | 199 | 13 | 0 | +5.94 [+3.20, +9.13] | +1.19 |
| melanoma | 101 | 94 | 73 | 64 | 57 | 2 | 9 | -6.93 [-13.86, -0.99] | -1.39 |
| other | 40 | 38 | 40 | 27 | 27 | 1 | 1 | +0.00 [-7.50, +7.50] | +0.00 |
| seborrheic keratosis | 19 | 8 | 9 | 3 | 5 | 2 | 0 | +10.53 [+0.00, +26.32] | +2.11 |

The class breakdown and macro F1 interval were added after the first Outcome comparison. Each contribution is the change in recall divided by five. Gained and lost count paired changes in correctness. Rare diagnoses have small denominators. The macro F1 interval resamples joint predictions within true class, retaining false positives and invalid answers.

### VGRefine (SFT)

| Dataset | Metric | Queries | Units | Base % | CVC % | Difference [95% CI] |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Accuracy | 395 | 395 | 71.39 | 75.95 | +4.56 [+1.27, +7.59] |
| Derm7pt | Balanced accuracy | 395 | 395 | 45.62 | 63.22 | +17.60 [+10.34, +24.94] |
| Derm7pt | Macro F1 | 395 | 395 | 46.02 | 61.41 | +15.39 [+8.11, +22.88] |
| Derm7pt | Melanoma recall | 395 | 395 | 53.47 | 56.44 | +2.97 [-2.97, +9.90] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 48.08 | 57.31 | +9.23 [+6.46, +12.11] |
| Derm7pt_findings | Negative specificity | 2765 | 395 | 97.43 | 93.71 | -3.73 [-4.67, -2.87] |
| SkinCon | Positive F1 | 31008 | 644 | 62.21 | 62.18 | -0.04 [-0.64, +0.58] |
| SkinCon | Negative specificity | 31008 | 644 | 94.22 | 94.08 | -0.14 [-0.28, -0.00] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.48 | 64.69 | +0.21 [-0.39, +0.84] |
| SkinCon_seen | Negative specificity | 24548 | 644 | 93.22 | 93.20 | -0.02 [-0.18, +0.14] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.52 | 31.63 | +0.11 [-2.76, +3.18] |
| SkinCon_unseen | Negative specificity | 6460 | 644 | 97.82 | 97.25 | -0.57 [-0.80, -0.36] |
| DDI | Accuracy | 656 | 656 | 51.98 | 59.76 | +7.77 [+4.27, +11.13] |
| DDI | Balanced accuracy | 656 | 656 | 60.14 | 62.75 | +2.61 [-0.97, +6.12] |
| DDI | Malignant recall | 656 | 656 | 77.19 | 69.01 | -8.19 [-14.37, -2.38] |
| DDI-V-VI | Accuracy | 207 | 207 | 48.31 | 58.94 | +10.63 [+4.83, +16.91] |
| DDI-V-VI | Balanced accuracy | 207 | 207 | 56.17 | 57.27 | +1.10 [-5.39, +7.14] |
| DDI-V-VI | Malignant recall | 207 | 207 | 70.83 | 54.17 | -16.67 [-28.00, -6.67] |
| Fitzpatrick17k | Accuracy | 3000 | 3000 | 75.60 | 78.93 | +3.33 [+1.97, +4.70] |
| Fitzpatrick17k | Balanced accuracy | 3000 | 3000 | 75.60 | 78.93 | +3.33 [+1.97, +4.70] |
| Fitzpatrick17k | Malignant recall | 3000 | 3000 | 74.27 | 72.47 | -1.80 [-3.85, +0.20] |
| MedThinkVQA | Accuracy | 720 | 720 | 42.92 | 45.14 | +2.22 [+0.56, +3.89] |
| IU-Xray | Positive F1 | 607 | 338 | 86.67 | 86.02 | -0.65 [-4.48, +2.98] |
| IU-Xray | Negative specificity | 607 | 338 | 100.00 | 99.64 | -0.36 [-0.91, +0.00] |

| Diagnosis | Support | Base calls | CVC calls | Base correct | CVC correct | Gained | Lost | Recall difference [95% CI] | Contribution to BAcc in pp |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| basal cell carcinoma | 16 | 19 | 30 | 9 | 12 | 4 | 1 | +18.75 [-6.25, +43.75] | +3.75 |
| nevus | 219 | 289 | 243 | 210 | 199 | 0 | 11 | -5.02 [-8.22, -2.28] | -1.00 |
| melanoma | 101 | 75 | 73 | 54 | 57 | 7 | 4 | +2.97 [-2.97, +9.90] | +0.59 |
| other | 40 | 12 | 40 | 9 | 27 | 18 | 0 | +45.00 [+30.00, +60.00] | +9.00 |
| seborrheic keratosis | 19 | 0 | 9 | 0 | 5 | 5 | 0 | +26.32 [+10.53, +47.37] | +5.26 |

The class breakdown and macro F1 interval were added after the first Outcome comparison. Each contribution is the change in recall divided by five. Gained and lost count paired changes in correctness. Rare diagnoses have small denominators. The macro F1 interval resamples joint predictions within true class, retaining false positives and invalid answers.

### Trace structure

The parser marks a complete trace only when observations, a differential and an answer are present. This test is independent of whether the requested label is recognized.

| Run | D7 % | D7 checklist % | SkinCon % | DDI % | Fitz % | VQA % | IU % | V–VI unparsed |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v3 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 0/207 |
| q9_valor_acl_v2 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 0/207 |
| q9_vgrefine_acl_v2 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 0/207 |

Derm7pt diagnosis comparisons are stratified by true diagnosis. Each checklist is resampled as one lesion. SkinCon keeps all questions from one of 644 content groups together. IU-Xray preserves its 338 study groups. Other units follow their dataset manifests. Patient linkage and between-seed variation are unavailable. Interval coverage is descriptive and unadjusted for multiple comparisons. The local aggregate digest is cddf8fb5892f96ae4bf97e4fbca3c4823dff719555bba4cdeaadbb644c916b6e.
