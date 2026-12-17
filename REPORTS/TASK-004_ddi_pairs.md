# TASK-004 · Paired DDI errors for Qwen3.5-9B

## Paired DDI errors for Qwen3.5-9B · 2026-12-16T20:33:24Z

On the 171 malignant DDI images, Qwen3.5-9B CVC corrected 8 Outcome-GRPO errors and lost 12 previously correct decisions. The corresponding counts in V–VI were 3 and 5 of 48. The difference in recall changes between V–VI and I–IV was -2.54 [-15.50, +9.86] percentage points.

### Paired decisions

The reference column identifies the starting arm. The ending arm is always CVC. Gained / lost counts include failed parses as errors. Explicit counts restrict transitions to those between a correct answer and the opposite label. Invalid counts are before / after. An incorrect-to-incorrect transition is never a gain.

| Reference | DDI subset | Malignant | Gained / lost | Explicit | Invalid | Benign | Gained / lost | Explicit | Invalid |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT-Only | DDI | 171 | 7 / 20 | 7 / 20 | 0 / 0 | 485 | 90 / 19 | 90 / 19 | 0 / 0 |
| SFT-Only | V–VI | 48 | 0 / 8 | 0 / 8 | 0 / 0 | 159 | 35 / 2 | 35 / 2 | 0 / 0 |
| Outcome-GRPO | DDI | 171 | 8 / 12 | 8 / 12 | 0 / 0 | 485 | 23 / 32 | 23 / 32 | 0 / 0 |
| Outcome-GRPO | V–VI | 48 | 3 / 5 | 3 / 5 | 0 / 0 | 159 | 10 / 9 | 10 / 9 | 0 / 0 |
| Occlusion-VPMI-GRPO | DDI | 171 | 14 / 8 | 14 / 8 | 0 / 0 | 485 | 26 / 48 | 26 / 48 | 0 / 0 |
| Occlusion-VPMI-GRPO | V–VI | 48 | 6 / 3 | 6 / 3 | 0 / 0 | 159 | 12 / 18 | 12 / 18 | 0 / 0 |
| VALOR (DermLIP) | DDI | 171 | 17 / 11 | 17 / 11 | 0 / 0 | 485 | 32 / 65 | 32 / 65 | 0 / 0 |
| VALOR (DermLIP) | V–VI | 48 | 8 / 3 | 8 / 3 | 0 / 0 | 159 | 18 / 22 | 18 / 22 | 0 / 0 |
| VGRefine (SFT) | DDI | 171 | 7 / 21 | 7 / 21 | 0 / 0 | 485 | 86 / 21 | 86 / 21 | 0 / 0 |
| VGRefine (SFT) | V–VI | 48 | 0 / 8 | 0 / 8 | 0 / 0 | 159 | 33 / 3 | 33 / 3 | 0 / 0 |
| w/o gating and flip | DDI | 171 | 6 / 5 | 6 / 5 | 0 / 0 | 485 | 10 / 31 | 10 / 31 | 0 / 0 |
| w/o gating and flip | V–VI | 48 | 2 / 1 | 2 / 1 | 0 / 0 | 159 | 4 / 10 | 4 / 10 | 0 / 0 |
| w/o risk penalty | DDI | 171 | 4 / 2 | 4 / 2 | 0 / 0 | 485 | 8 / 10 | 8 / 10 | 0 / 0 |
| w/o risk penalty | V–VI | 48 | 1 / 0 | 1 / 0 | 0 / 0 | 159 | 4 / 4 | 4 / 4 | 0 / 0 |

### Changes from Outcome-GRPO to CVC

| Subset | Malignant | Gained / lost | Recall change | Benign | Gained / lost | Specificity change | BAcc change |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 8 / 12 | -2.34 [-7.60, +2.92] | 485 | 23 / 32 | -1.86 [-4.74, +1.03] | -2.10 [-5.00, +0.79] |
| I-II | 49 | 2 / 2 | +0.00 [-8.16, +8.16] | 159 | 7 / 14 | -4.40 [-10.06, +1.26] | -2.20 [-7.07, +2.67] |
| III-IV | 74 | 3 / 5 | -2.70 [-10.81, +4.09] | 167 | 6 / 9 | -1.80 [-6.59, +2.40] | -2.25 [-6.68, +2.10] |
| I-IV | 123 | 5 / 7 | -1.63 [-7.32, +4.07] | 326 | 13 / 23 | -3.07 [-6.75, +0.61] | -2.35 [-5.56, +0.86] |
| V-VI | 48 | 3 / 5 | -4.17 [-16.67, +6.25] | 159 | 10 / 9 | +0.63 [-5.03, +5.66] | -1.77 [-8.24, +4.58] |

### Change in the V–VI minus I–IV gap

The skin-tone groups in this contrast are disjoint. For each metric the estimate is the CVC change in V–VI minus the CVC change in I–IV. A positive sign indicates a more favorable change in V–VI. It can arise from deterioration in I–IV.

| Reference | Recall | Specificity | BAcc |
| --- | ---: | ---: | ---: |
| SFT-Only | -12.60 [-25.36, -0.56] | +9.10 [+0.68, +17.49] | -1.75 [-9.29, +5.81] |
| Outcome-GRPO | -2.54 [-15.50, +9.86] | +3.70 [-2.81, +10.23] | +0.58 [-6.65, +7.65] |
| Occlusion-VPMI-GRPO | +3.81 [-9.50, +17.13] | +1.13 [-6.67, +8.88] | +2.47 [-5.16, +10.12] |
| VALOR (DermLIP) | +9.60 [-4.88, +24.54] | +6.38 [-2.69, +15.12] | +7.99 [-0.25, +16.62] |
| VGRefine (SFT) | -11.79 [-25.00, +0.61] | +8.13 [-0.21, +16.58] | -1.83 [-9.60, +5.75] |
| w/o gating and flip | +2.08 [-6.15, +10.77] | +0.83 [-4.79, +6.43] | +1.46 [-3.39, +6.59] |
| w/o risk penalty | +1.27 [-3.25, +7.06] | +0.61 [-3.18, +4.66] | +0.94 [-2.19, +4.43] |

These exploratory estimates use the original structured predictions and no conditional retries. Every row uses the same cases and prompt digests in both arms. Differences are percentage points with 95% percentile intervals from 10,000 paired draws within the six skin tone and diagnosis strata, seed 2027. The primary paired report resamples all included cases without this stratification. Interval endpoints can therefore differ. No adjustment was made for multiple comparisons or training randomness. The data lack shared patient identifiers. The small number of V–VI malignancies limits interpretation. No clinical safety conclusion follows from the subgroup analysis.

Source [audit method](https://github.com/yuhos16/CausalDDx/blob/main/docs/ACL_SPRINT2.md#secondary-paired-ddi-errors). Aggregate SHA-256 cf96821dbfdc371c050f5d7bf258b4c31fb4df8d82cc72afe36f296a5395b9b4. Local file /225045038/CausalDDx/outputs/acl_paper/ddi_q9.json.

## Paired DDI errors for MedGemma-4B · 2026-12-17T02:08:24Z

On the 171 malignant DDI images, MedGemma-4B CVC corrected 16 Outcome-GRPO errors and lost 9 previously correct decisions. The corresponding counts in V–VI were 4 and 4 of 48. The difference in recall changes between V–VI and I–IV was -5.69 [-18.90, +7.27] percentage points.

### Paired decisions

The reference column identifies the starting arm. The ending arm is always CVC. Gained / lost counts include failed parses as errors. Explicit counts restrict transitions to those between a correct answer and the opposite label. Invalid counts are before / after. An incorrect-to-incorrect transition is never a gain.

| Reference | DDI subset | Malignant | Gained / lost | Explicit | Invalid | Benign | Gained / lost | Explicit | Invalid |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT-Only | DDI | 171 | 27 / 23 | 27 / 23 | 0 / 0 | 485 | 71 / 39 | 71 / 39 | 0 / 0 |
| SFT-Only | V–VI | 48 | 4 / 12 | 4 / 12 | 0 / 0 | 159 | 30 / 9 | 30 / 9 | 0 / 0 |
| Outcome-GRPO | DDI | 171 | 16 / 9 | 16 / 9 | 0 / 0 | 485 | 31 / 34 | 31 / 34 | 0 / 0 |
| Outcome-GRPO | V–VI | 48 | 4 / 4 | 4 / 4 | 0 / 0 | 159 | 12 / 8 | 12 / 8 | 0 / 0 |

### Changes from Outcome-GRPO to CVC

| Subset | Malignant | Gained / lost | Recall change | Benign | Gained / lost | Specificity change | BAcc change |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 16 / 9 | +4.09 [-1.17, +9.94] | 485 | 31 / 34 | -0.62 [-3.92, +2.68] | +1.74 [-1.43, +5.00] |
| I-II | 49 | 4 / 3 | +2.04 [-8.16, +12.24] | 159 | 9 / 14 | -3.14 [-8.82, +2.52] | -0.55 [-6.60, +5.49] |
| III-IV | 74 | 8 / 2 | +8.11 [+0.00, +16.22] | 167 | 10 / 12 | -1.20 [-6.59, +4.19] | +3.46 [-1.27, +8.33] |
| I-IV | 123 | 12 / 5 | +5.69 [-0.81, +12.20] | 326 | 19 / 26 | -2.15 [-6.13, +1.84] | +1.77 [-1.95, +5.64] |
| V-VI | 48 | 4 / 4 | +0.00 [-12.50, +10.42] | 159 | 12 / 8 | +2.52 [-3.14, +8.18] | +1.26 [-5.09, +7.75] |

### Change in the V–VI minus I–IV gap

The skin-tone groups in this contrast are disjoint. For each metric the estimate is the CVC change in V–VI minus the CVC change in I–IV. A positive sign indicates a more favorable change in V–VI. It can arise from deterioration in I–IV.

| Reference | Recall | Specificity | BAcc |
| --- | ---: | ---: | ---: |
| SFT-Only | -26.42 [-44.61, -8.43] | +9.83 [+1.06, +18.85] | -8.29 [-18.47, +1.77] |
| Outcome-GRPO | -5.69 [-18.90, +7.27] | +4.66 [-2.19, +11.58] | -0.51 [-7.90, +6.97] |

These exploratory estimates use the original structured predictions and no conditional retries. Every row uses the same cases and prompt digests in both arms. Differences are percentage points with 95% percentile intervals from 10,000 paired draws within the six skin tone and diagnosis strata, seed 2027. The primary paired report resamples all included cases without this stratification. Interval endpoints can therefore differ. No adjustment was made for multiple comparisons or training randomness. The data lack shared patient identifiers. The small number of V–VI malignancies limits interpretation. No clinical safety conclusion follows from the subgroup analysis.

Source [audit method](https://github.com/yuhos16/CausalDDx/blob/main/docs/ACL_SPRINT2.md#secondary-paired-ddi-errors). Aggregate SHA-256 66e066854bc5884d95c83fae07cbe6e9be9ac0a316dc3df9911469216746d90e. Local file /225045038/CausalDDx/outputs/acl_paper/ddi_mg4.json.
