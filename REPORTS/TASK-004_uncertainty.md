# TASK-004 · Check the inference protocol across every Qwen endpoint before adding MedGemma

## Check the inference protocol across every Qwen endpoint before adding MedGemma · 2026-12-17T01:12:49Z

The 24 Qwen clinical comparisons all reproduce their original first-answer estimates. The exploratory probability for the Derm7pt balanced accuracy change is 0.012470 before adjustment. The final analysis applies a single Holm correction across all 48 Qwen and MedGemma comparisons. The Qwen preflight contains no corrected decisions. This sensitivity analysis was designed after seeing the Qwen clinical results. No predictions, checkpoints or endpoints will change.

Each row compares CVC with Outcome. Changes use percentage points. The intervals are the original 95% paired bootstrap intervals without a multiplicity correction. The two-sided probabilities come from a different procedure. Each paired randomization test assumes both systems' predictions are exchangeable under the null in the independent evaluation units. A single swap applies to every associated question from a given lesion, content group or study. Dependence across the 48 tests is allowed by the Holm adjustment. These assumptions do not cover hidden patient linkage, training variation, comparisons with other methods or selection among experimental designs.

| Backbone | Panel | Measure | Change [95% CI] | Unadjusted p |
| --- | --- | --- | ---: | ---: |
| Qwen3.5-9B | Derm7pt | Accuracy | +1.01 [-1.01, +3.04] | 0.503886 |
| Qwen3.5-9B | Derm7pt | Balanced acc. | +6.02 [+1.75, +10.98] | 0.012470 |
| Qwen3.5-9B | Derm7pt | Macro F1 | +5.66 [+0.98, +10.94] | 0.037096 |
| Qwen3.5-9B | Derm7pt | Melanoma recall | -3.96 [-9.90, +0.99] | 0.289088 |
| Qwen3.5-9B | Derm7pt_findings | Positive F1 | -4.66 [-7.33, -2.21] | 0.000159 |
| Qwen3.5-9B | Derm7pt_findings | Specificity | +4.50 [+3.44, +5.59] | 0.000001 |
| Qwen3.5-9B | SkinCon | Positive F1 | -0.67 [-1.16, -0.17] | 0.006624 |
| Qwen3.5-9B | SkinCon | Specificity | -0.34 [-0.45, -0.24] | 0.000001 |
| Qwen3.5-9B | SkinCon_seen | Positive F1 | -0.90 [-1.38, -0.42] | 0.000202 |
| Qwen3.5-9B | SkinCon_seen | Specificity | -0.38 [-0.51, -0.26] | 0.000001 |
| Qwen3.5-9B | SkinCon_unseen | Positive F1 | +3.35 [+0.27, +6.78] | 0.043492 |
| Qwen3.5-9B | SkinCon_unseen | Specificity | -0.19 [-0.38, +0.00] | 0.080690 |
| Qwen3.5-9B | DDI | Accuracy | -1.98 [-4.57, +0.61] | 0.165428 |
| Qwen3.5-9B | DDI | Balanced acc. | -2.10 [-5.16, +0.80] | 0.169606 |
| Qwen3.5-9B | DDI | Malig. recall | -2.34 [-7.55, +2.63] | 0.503445 |
| Qwen3.5-9B | DDI-V-VI | Accuracy | -0.48 [-5.31, +4.35] | 1.000000 |
| Qwen3.5-9B | DDI-V-VI | Balanced acc. | -1.77 [-8.17, +4.57] | 0.624574 |
| Qwen3.5-9B | DDI-V-VI | Malig. recall | -4.17 [-15.79, +7.41] | 0.726562 |
| Qwen3.5-9B | Fitzpatrick17k | Accuracy | +1.27 [+0.30, +2.23] | 0.014092 |
| Qwen3.5-9B | Fitzpatrick17k | Balanced acc. | +1.27 [+0.28, +2.24] | 0.014092 |
| Qwen3.5-9B | Fitzpatrick17k | Malig. recall | +2.27 [+0.73, +3.79] | 0.004786 |
| Qwen3.5-9B | MedThinkVQA | Accuracy | +1.81 [+0.42, +3.19] | 0.019157 |
| Qwen3.5-9B | IU-Xray | Positive F1 | +0.00 [+0.00, +0.00] | 1.000000 |
| Qwen3.5-9B | IU-Xray | Specificity | +0.00 [+0.00, +0.00] | 1.000000 |

The table counts resampling groups whose vector of sufficient statistics differs, including changes that leave one particular measure unchanged. Identical or opposite vectors share a binomial frequency cell. For each panel the last column is either the total number of enumerated frequency combinations or the number of random assignments. The sampled calculation includes one additional observed assignment, so the smallest sampled p is 0.000001. Zero-width differences yield a two-sided probability of one if both systems have identical aggregate scores.

| Backbone | Panel | Units | Changed counts | Distinct vectors up to sign | Calculation | Combinations or draws |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Derm7pt | 395 | 26 | 12 | Sampled | 999999 |
| Qwen3.5-9B | Derm7pt_findings | 395 | 149 | 12 | Sampled | 999999 |
| Qwen3.5-9B | SkinCon | 644 | 220 | 10 | Sampled | 999999 |
| Qwen3.5-9B | SkinCon_seen | 644 | 199 | 6 | Sampled | 999999 |
| Qwen3.5-9B | SkinCon_unseen | 644 | 48 | 5 | Enumerated | 3648 |
| Qwen3.5-9B | DDI | 656 | 75 | 2 | Enumerated | 1176 |
| Qwen3.5-9B | DDI-V-VI | 207 | 27 | 2 | Enumerated | 180 |
| Qwen3.5-9B | Fitzpatrick17k | 3000 | 228 | 2 | Enumerated | 12649 |
| Qwen3.5-9B | MedThinkVQA | 720 | 27 | 1 | Enumerated | 28 |
| Qwen3.5-9B | IU-Xray | 338 | 0 | 0 | Enumerated | 1 |

[Analysis and assumptions](https://github.com/yuhos16/CausalDDx/blob/e104c13/docs/ACL_SPRINT2.md#post-hoc-check-for-multiple-clinical-comparisons). Local summary /225045038/CausalDDx/outputs/acl_paper/mult_q9.json has digest 530947ab56e87069f4bc1241e5dfffbc0aa7e4677cb1c0c35b337e9f0e243e68. Four cohort settings passed 367 tests each. These include exhaustive checks for grouped binary answers and five-class diagnoses with invalid predictions.

## Account for all 48 paired first-answer comparisons · 2026-12-17T02:16:47Z

At a joint Holm threshold of 0.05 across 48 measures, 1 differences favored CVC and 10 favored Outcome. For Derm7pt balanced accuracy, Qwen and MedGemma had adjusted p values of 0.423980 and 1.000000. The complete analysis recovered every Qwen preflight value and every original clinical point estimate. This is an exploratory analysis of the frozen policies.

Each row compares CVC with Outcome. Changes use percentage points. The intervals are the original 95% paired bootstrap intervals without a multiplicity correction. The two-sided probabilities come from a different procedure. Each paired randomization test assumes both systems' predictions are exchangeable under the null in the independent evaluation units. A single swap applies to every associated question from a given lesion, content group or study. Dependence across the 48 tests is allowed by the Holm adjustment. These assumptions do not cover hidden patient linkage, training variation, comparisons with other methods or selection among experimental designs.

| Backbone | Panel | Measure | Change [95% CI] | Unadjusted p | Holm p |
| --- | --- | --- | ---: | ---: | ---: |
| Qwen3.5-9B | Derm7pt | Accuracy | +1.01 [-1.01, +3.04] | 0.503886 | 1.000000 |
| Qwen3.5-9B | Derm7pt | Balanced acc. | +6.02 [+1.75, +10.98] | 0.012470 | 0.423980 |
| Qwen3.5-9B | Derm7pt | Macro F1 | +5.66 [+0.98, +10.94] | 0.037096 | 1.000000 |
| Qwen3.5-9B | Derm7pt | Melanoma recall | -3.96 [-9.90, +0.99] | 0.289088 | 1.000000 |
| Qwen3.5-9B | Derm7pt_findings | Positive F1 | -4.66 [-7.33, -2.21] | 0.000159 | 0.006201 |
| Qwen3.5-9B | Derm7pt_findings | Specificity | +4.50 [+3.44, +5.59] | 0.000001 | 0.000048 |
| Qwen3.5-9B | SkinCon | Positive F1 | -0.67 [-1.16, -0.17] | 0.006624 | 0.231840 |
| Qwen3.5-9B | SkinCon | Specificity | -0.34 [-0.45, -0.24] | 0.000001 | 0.000048 |
| Qwen3.5-9B | SkinCon_seen | Positive F1 | -0.90 [-1.38, -0.42] | 0.000202 | 0.007676 |
| Qwen3.5-9B | SkinCon_seen | Specificity | -0.38 [-0.51, -0.26] | 0.000001 | 0.000048 |
| Qwen3.5-9B | SkinCon_unseen | Positive F1 | +3.35 [+0.27, +6.78] | 0.043492 | 1.000000 |
| Qwen3.5-9B | SkinCon_unseen | Specificity | -0.19 [-0.38, +0.00] | 0.080690 | 1.000000 |
| Qwen3.5-9B | DDI | Accuracy | -1.98 [-4.57, +0.61] | 0.165428 | 1.000000 |
| Qwen3.5-9B | DDI | Balanced acc. | -2.10 [-5.16, +0.80] | 0.169606 | 1.000000 |
| Qwen3.5-9B | DDI | Malig. recall | -2.34 [-7.55, +2.63] | 0.503445 | 1.000000 |
| Qwen3.5-9B | DDI-V-VI | Accuracy | -0.48 [-5.31, +4.35] | 1.000000 | 1.000000 |
| Qwen3.5-9B | DDI-V-VI | Balanced acc. | -1.77 [-8.17, +4.57] | 0.624574 | 1.000000 |
| Qwen3.5-9B | DDI-V-VI | Malig. recall | -4.17 [-15.79, +7.41] | 0.726562 | 1.000000 |
| Qwen3.5-9B | Fitzpatrick17k | Accuracy | +1.27 [+0.30, +2.23] | 0.014092 | 0.465039 |
| Qwen3.5-9B | Fitzpatrick17k | Balanced acc. | +1.27 [+0.28, +2.24] | 0.014092 | 0.465039 |
| Qwen3.5-9B | Fitzpatrick17k | Malig. recall | +2.27 [+0.73, +3.79] | 0.004786 | 0.177092 |
| Qwen3.5-9B | MedThinkVQA | Accuracy | +1.81 [+0.42, +3.19] | 0.019157 | 0.593876 |
| Qwen3.5-9B | IU-Xray | Positive F1 | +0.00 [+0.00, +0.00] | 1.000000 | 1.000000 |
| Qwen3.5-9B | IU-Xray | Specificity | +0.00 [+0.00, +0.00] | 1.000000 | 1.000000 |
| MedGemma-4B | Derm7pt | Accuracy | -1.52 [-4.30, +1.27] | 0.377157 | 1.000000 |
| MedGemma-4B | Derm7pt | Balanced acc. | +4.40 [-1.12, +10.47] | 0.153365 | 1.000000 |
| MedGemma-4B | Derm7pt | Macro F1 | +0.99 [-4.09, +6.33] | 0.716709 | 1.000000 |
| MedGemma-4B | Derm7pt | Melanoma recall | -0.99 [-4.95, +2.97] | 1.000000 | 1.000000 |
| MedGemma-4B | Derm7pt_findings | Positive F1 | -2.27 [-4.35, -0.32] | 0.022703 | 0.681090 |
| MedGemma-4B | Derm7pt_findings | Specificity | +1.16 [+0.38, +1.97] | 0.005390 | 0.194040 |
| MedGemma-4B | SkinCon | Positive F1 | -7.07 [-7.86, -6.31] | 0.000001 | 0.000048 |
| MedGemma-4B | SkinCon | Specificity | -3.19 [-3.41, -2.97] | 0.000001 | 0.000048 |
| MedGemma-4B | SkinCon_seen | Positive F1 | -2.74 [-3.34, -2.14] | 0.000001 | 0.000048 |
| MedGemma-4B | SkinCon_seen | Specificity | -1.50 [-1.67, -1.34] | 0.000001 | 0.000048 |
| MedGemma-4B | SkinCon_unseen | Positive F1 | -11.28 [-14.94, -7.67] | 0.000001 | 0.000048 |
| MedGemma-4B | SkinCon_unseen | Specificity | -9.27 [-10.11, -8.45] | 0.000001 | 0.000048 |
| MedGemma-4B | DDI | Accuracy | +0.61 [-2.13, +3.51] | 0.752033 | 1.000000 |
| MedGemma-4B | DDI | Balanced acc. | +1.74 [-1.50, +5.00] | 0.315931 | 1.000000 |
| MedGemma-4B | DDI | Malig. recall | +4.09 [-1.71, +9.73] | 0.229523 | 1.000000 |
| MedGemma-4B | DDI-V-VI | Accuracy | +1.93 [-2.90, +7.25] | 0.571588 | 1.000000 |
| MedGemma-4B | DDI-V-VI | Balanced acc. | +1.26 [-5.25, +7.76] | 0.752145 | 1.000000 |
| MedGemma-4B | DDI-V-VI | Malig. recall | +0.00 [-11.76, +11.63] | 1.000000 | 1.000000 |
| MedGemma-4B | Fitzpatrick17k | Accuracy | -0.07 [-1.07, +0.93] | 0.947896 | 1.000000 |
| MedGemma-4B | Fitzpatrick17k | Balanced acc. | -0.07 [-1.07, +0.93] | 0.947896 | 1.000000 |
| MedGemma-4B | Fitzpatrick17k | Malig. recall | +0.67 [-0.92, +2.25] | 0.462550 | 1.000000 |
| MedGemma-4B | MedThinkVQA | Accuracy | +0.42 [-1.53, +2.36] | 0.783846 | 1.000000 |
| MedGemma-4B | IU-Xray | Positive F1 | +1.77 [+0.00, +4.68] | 0.500000 | 1.000000 |
| MedGemma-4B | IU-Xray | Specificity | +0.36 [+0.00, +0.91] | 0.500000 | 1.000000 |

The table counts resampling groups whose vector of sufficient statistics differs, including changes that leave one particular measure unchanged. Identical or opposite vectors share a binomial frequency cell. For each panel the last column is either the total number of enumerated frequency combinations or the number of random assignments. The sampled calculation includes one additional observed assignment, so the smallest sampled p is 0.000001. Zero-width differences yield a two-sided probability of one if both systems have identical aggregate scores.

| Backbone | Panel | Units | Changed counts | Distinct vectors up to sign | Calculation | Combinations or draws |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Derm7pt | 395 | 26 | 12 | Sampled | 999999 |
| Qwen3.5-9B | Derm7pt_findings | 395 | 149 | 12 | Sampled | 999999 |
| Qwen3.5-9B | SkinCon | 644 | 220 | 10 | Sampled | 999999 |
| Qwen3.5-9B | SkinCon_seen | 644 | 199 | 6 | Sampled | 999999 |
| Qwen3.5-9B | SkinCon_unseen | 644 | 48 | 5 | Enumerated | 3648 |
| Qwen3.5-9B | DDI | 656 | 75 | 2 | Enumerated | 1176 |
| Qwen3.5-9B | DDI-V-VI | 207 | 27 | 2 | Enumerated | 180 |
| Qwen3.5-9B | Fitzpatrick17k | 3000 | 228 | 2 | Enumerated | 12649 |
| Qwen3.5-9B | MedThinkVQA | 720 | 27 | 1 | Enumerated | 28 |
| Qwen3.5-9B | IU-Xray | 338 | 0 | 0 | Enumerated | 1 |
| MedGemma-4B | Derm7pt | 395 | 40 | 18 | Sampled | 999999 |
| MedGemma-4B | Derm7pt_findings | 395 | 98 | 7 | Sampled | 999999 |
| MedGemma-4B | SkinCon | 644 | 516 | 16 | Sampled | 999999 |
| MedGemma-4B | SkinCon_seen | 644 | 318 | 11 | Sampled | 999999 |
| MedGemma-4B | SkinCon_unseen | 644 | 365 | 8 | Sampled | 999999 |
| MedGemma-4B | DDI | 656 | 90 | 2 | Enumerated | 1716 |
| MedGemma-4B | DDI-V-VI | 207 | 28 | 2 | Enumerated | 189 |
| MedGemma-4B | Fitzpatrick17k | 3000 | 234 | 2 | Enumerated | 12835 |
| MedGemma-4B | MedThinkVQA | 720 | 53 | 1 | Enumerated | 54 |
| MedGemma-4B | IU-Xray | 338 | 2 | 1 | Enumerated | 3 |

[Analysis and assumptions](https://github.com/yuhos16/CausalDDx/blob/e104c13/docs/ACL_SPRINT2.md#post-hoc-check-for-multiple-clinical-comparisons). Local summary /225045038/CausalDDx/outputs/acl_paper/mult_acl.json has digest 1ce4acd544507b3611e8d964ee65078099d043e2e0f822c3afbf82c1b2cb6e03. Four cohort settings passed 367 tests each. These include exhaustive checks for grouped binary answers and five-class diagnoses with invalid predictions.
