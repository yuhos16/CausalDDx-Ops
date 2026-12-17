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
