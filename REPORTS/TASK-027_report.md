# TASK-027 · First diagnosis in the sampled differential

## Unified Canonical Scorecard

CausalDDx uses (λ_proc, λ_cf) = (0.125, 0.025) on MedGemma-4B and (0.25, 0.045) on Qwen3.5-9B. CausalDDx-GRPO-only uses the ontology process reward with (0.25, 0) on both backbones. Occlusion-GRPO uses the image occlusion V-PMI reward. Outcome-GRPO uses (0, 0). The engineering appendix retains the historical comparisons and blind ratings.

### MedGemma-4B

| Policy (λ_proc, λ_cf) | Derm7pt BAcc | Derm7pt Mal. Sens. | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 55.62 | 52.48 | 61.97 | 53.22 | 54.91 | 37.50 | 76.77 | 66.47 | 44.31 |
| Occlusion-GRPO | 54.32 | 50.50 | 61.83 | 47.37 | 58.81 | 33.33 | 72.87 | 57.60 | 43.89 |
| CausalDDx-GRPO-only | 58.05 | 54.46 | 61.20 | 54.97 | 54.19 | 35.42 | 76.67 | 67.60 | 44.31 |
| CausalDDx | 55.87 | 57.43 | 64.57 | 59.65 | 58.04 | 43.75 | 76.10 | 66.80 | 43.89 |

| Policy (λ_proc, λ_cf) | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 54.26 | 91.19 | 59.97 | 93.55 | 62.92 | 92.70 | 25.85 | 96.64 | 83.33 | 99.10 |
| Occlusion-GRPO | 47.98 | 91.05 | 57.12 | 92.90 | 60.28 | 92.06 | 23.14 | 95.94 | 82.61 | 99.46 |
| CausalDDx-GRPO-only | 53.53 | 92.64 | 49.82 | 89.84 | 63.30 | 93.12 | 8.72 | 77.97 | 83.87 | 99.46 |
| CausalDDx | 48.65 | 94.53 | 55.87 | 92.30 | 62.84 | 92.85 | 14.03 | 90.31 | 84.78 | 99.64 |

| Policy (λ_proc, λ_cf) | FActScore All | Absent | Present | CoT Flip Rate All | Absent | Present | Visual ΔP All | Absent Injection | Present Erasure | Blind Win Rate | Clinical Score (1–5) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 79.83 | 85.17 | 56.56 | 47.59 | 55.79 | 7.46 | — | — | — | — | — |
| Occlusion-GRPO | 59.34 | 84.16 | 47.06 | 23.65 | 17.04 | 33.13 | — | — | — | — | — |
| CausalDDx-GRPO-only | 84.89 | 88.82 | 64.58 | 35.70 | 36.08 | 14.29 | -1.92 | -1.83 | -0.27 | — | — |
| CausalDDx | 83.97 | 87.19 | 63.58 | 35.19 | 35.38 | 20.00 | 1.97 | 2.17 | -0.27 | — | — |

#### Head-to-head changes in percentage points

| Endpoint | CausalDDx − CausalDDx-GRPO-only | CausalDDx − Outcome-GRPO |
| --- | --- | --- |
| Derm7pt BAcc | -2.18 | +0.25 |
| Derm7pt Mal. Sens. | +2.97 | +4.95 |
| DDI BAcc | +3.37 | +2.60 |
| DDI Mal. Sens. | +4.68 | +6.43 |
| DDI V–VI BAcc | +3.85 | +3.12 |
| DDI V–VI Mal. Sens. | +8.33 | +6.25 |
| Fitzpatrick17k BAcc | -0.57 | -0.67 |
| Fitzpatrick17k Mal. Sens. | -0.80 | +0.33 |
| Checklist Pos. F1 | -4.88 | -5.61 |
| Checklist Neg. Spec. | +1.89 | +3.34 |
| SkinCon all Pos. F1 | +6.05 | -4.11 |
| SkinCon all Neg. Spec. | +2.46 | -1.25 |
| SkinCon seen Pos. F1 | -0.45 | -0.08 |
| SkinCon seen Neg. Spec. | -0.27 | +0.15 |
| SkinCon unseen Pos. F1 | +5.31 | -11.82 |
| SkinCon unseen Neg. Spec. | +12.34 | -6.33 |
| IU-Xray Pos. F1 | +0.91 | +1.45 |
| IU-Xray Neg. Spec. | +0.18 | +0.54 |
| MedThinkVQA Acc | -0.42 | -0.42 |
| FActScore All | -0.93 | +4.14 |
| FActScore Absent | -1.63 | +2.03 |
| FActScore Present | -1.00 | +7.02 |
| CoT Flip Rate All | -0.51 | -12.41 |
| CoT Flip Rate Absent | -0.70 | -20.41 |
| CoT Flip Rate Present | +5.71 | +12.54 |
| Visual ΔP All | +8.02 (n=266) | +1.97 (n=258) |
| Visual ΔP Absent injection | +8.21 (n=260) | +2.17 (n=215) |
| Visual ΔP Present erasure | -0.01 (n=3) | -0.27 (n=4) |

### Qwen3.5-9B

| Policy (λ_proc, λ_cf) | Derm7pt BAcc | Derm7pt Mal. Sens. | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 57.20 | 60.40 | 64.85 | 71.35 | 59.04 | 58.33 | 77.67 | 70.20 | 43.33 |
| Occlusion-GRPO | 58.30 | 63.37 | 63.26 | 65.50 | 56.03 | 47.92 | 76.70 | 68.07 | 44.03 |
| CausalDDx-GRPO-only | 61.58 | 67.33 | 64.13 | 74.85 | 61.01 | 66.67 | 78.87 | 74.53 | 43.19 |
| CausalDDx | 55.70 | 62.38 | 65.17 | 67.25 | 60.83 | 56.25 | 77.50 | 68.93 | 43.61 |

| Policy (λ_proc, λ_cf) | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 61.98 | 89.21 | 62.85 | 94.42 | 65.59 | 93.58 | 28.28 | 97.44 | 86.02 | 99.64 |
| Occlusion-GRPO | 64.94 | 82.09 | 57.85 | 92.08 | 60.83 | 91.23 | 28.37 | 95.15 | 87.23 | 99.64 |
| CausalDDx-GRPO-only | 58.00 | 93.90 | 64.52 | 95.30 | 67.13 | 94.50 | 28.57 | 98.17 | 86.02 | 99.64 |
| CausalDDx | 59.97 | 91.00 | 62.33 | 94.02 | 65.13 | 93.26 | 31.01 | 96.77 | 88.42 | 99.64 |

| Policy (λ_proc, λ_cf) | FActScore All | Absent | Present | CoT Flip Rate All | Absent | Present | Visual ΔP All | Absent Injection | Present Erasure | Blind Win Rate | Clinical Score (1–5) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 78.82 | 82.50 | 68.94 | 17.97 | 22.02 | 12.99 | — | — | — | — | — |
| Occlusion-GRPO | 73.57 | 93.33 | 58.75 | 8.76 | 14.71 | 8.43 | — | — | — | — | — |
| CausalDDx-GRPO-only | 80.47 | 81.45 | 76.42 | 49.87 | 63.64 | 13.76 | -1.28 | -1.56 | -0.73 | — | — |
| CausalDDx | 79.24 | 81.13 | 73.12 | 29.87 | 40.08 | 10.87 | -0.98 | 2.90 | -6.55 | — | — |

#### Head-to-head changes in percentage points

| Endpoint | CausalDDx − CausalDDx-GRPO-only | CausalDDx − Outcome-GRPO |
| --- | --- | --- |
| Derm7pt BAcc | -5.88 | -1.50 |
| Derm7pt Mal. Sens. | -4.95 | +1.98 |
| DDI BAcc | +1.04 | +0.32 |
| DDI Mal. Sens. | -7.60 | -4.09 |
| DDI V–VI BAcc | -0.18 | +1.79 |
| DDI V–VI Mal. Sens. | -10.42 | -2.08 |
| Fitzpatrick17k BAcc | -1.37 | -0.17 |
| Fitzpatrick17k Mal. Sens. | -5.60 | -1.27 |
| Checklist Pos. F1 | +1.96 | -2.01 |
| Checklist Neg. Spec. | -2.90 | +1.79 |
| SkinCon all Pos. F1 | -2.19 | -0.51 |
| SkinCon all Neg. Spec. | -1.27 | -0.39 |
| SkinCon seen Pos. F1 | -2.00 | -0.46 |
| SkinCon seen Neg. Spec. | -1.24 | -0.32 |
| SkinCon unseen Pos. F1 | +2.44 | +2.73 |
| SkinCon unseen Neg. Spec. | -1.40 | -0.67 |
| IU-Xray Pos. F1 | +2.40 | +2.40 |
| IU-Xray Neg. Spec. | +0.00 | +0.00 |
| MedThinkVQA Acc | +0.42 | +0.28 |
| FActScore All | -1.23 | +0.42 |
| FActScore Absent | -0.32 | -1.38 |
| FActScore Present | -3.30 | +4.17 |
| CoT Flip Rate All | -20.00 | +11.90 |
| CoT Flip Rate Absent | -23.56 | +18.06 |
| CoT Flip Rate Present | -2.89 | -2.12 |
| Visual ΔP All | +2.60 (n=282) | -0.98 (n=286) |
| Visual ΔP Absent injection | +3.94 (n=187) | +2.90 (n=157) |
| Visual ΔP Present erasure | -1.72 (n=73) | -6.55 (n=95) |

The clinical panels use first structured answers, with invalid outputs counted as errors. DDI V–VI is a subgroup of DDI. Derm7pt malignant sensitivity measures melanoma recall. Values are percentages except for Visual ΔP in percentage points and Clinical Score on a 1–5 scale. A dash marks an unavailable, pending or inapplicable result.

CausalDDx uses the first token-aligned gold diagnosis within the sampled differential. Missing or ambiguous spans fall back to the direct answer. Binary findings always use direct answers. Binding starts at update 151 on MedGemma and 201 on Qwen, with weight 0.50 on the intact NLL capped at 2. Derm1M contributes reader support and no counterfactual pairs. The training stream and seed 2027 are fixed. Changes in timing, loss weights and prefix can affect these comparisons. A single training seed does not measure variability across runs.

FActScore measures precision among mapped claims. CoT Flip Rate uses eligible text edits. The main Visual ΔP columns use Outcome-GRPO as the reference. The head-to-head rows give the reciprocal decoder effect for each named reference on jointly correct, jointly eligible cases. Both source signs must agree for a polarity slice. Denominators can differ across comparisons. Only the historical policy has blind ratings against Outcome-GRPO. No new API calls were made.

The controller specified this follow-up after earlier benchmark results were reported. These are repeated benchmark comparisons. The main tables and appendix together cover the complete schedule. No test-based model, checkpoint or threshold selection is performed.

### Signature C1 · Leading suggestions on absent and present findings

All 14 policies received the same suggestion before each structured question. We compare the first response with its archived standard counterpart. False alarm is 100 minus negative specificity. Invalid negatives count as false alarms and invalid positives as misses. The drop subtracts leading specificity from standard specificity. A smaller drop means less deterioration. The signed contrasts subtract the named control from the policy.

Entries are percentages and differences are percentage points. Brackets show marginal 95% percentile intervals from 10,000 paired cluster resamples at seed 2027. Clusters are lesions, SkinCon content groups or radiology studies. The intervals condition on the trained policies. They do not cover training randomness or adjust for multiple comparisons. The fixed SkinCon sample has a 25% positive fraction. Its F1 depends on this sampling design.

#### Derm7pt checklist · 2,765 observations in 395 clusters

The panel contains 2,066 absent and 699 present.

| Policy | Standard Neg. Spec. | Leading Neg. Spec. | False alarm | Leading Pos F1 | Leading recall | Specificity drop |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 28.22 [26.41, 30.10] | 24.83 [22.99, 26.74] | 75.17 [73.26, 77.01] | 41.91 [38.94, 44.91] | 85.41 [82.85, 87.90] | +3.39 [+1.86, +4.93] |
| MedGemma SFT-Only | 93.56 [91.96, 95.01] | 93.56 [91.86, 95.12] | 6.44 [4.88, 8.14] | 47.48 [41.83, 52.68] | 37.05 [31.31, 42.84] | +0.00 [-0.54, +0.54] |
| MedGemma Outcome-GRPO | 91.19 [89.50, 92.71] | 89.50 [87.57, 91.25] | 10.50 [8.75, 12.43] | 56.43 [52.12, 60.43] | 51.50 [46.20, 56.64] | +1.69 [+0.98, +2.43] |
| MedGemma Occlusion-GRPO | 91.05 [89.22, 92.75] | 88.82 [86.67, 90.83] | 11.18 [9.17, 13.33] | 47.91 [42.81, 52.60] | 41.92 [36.43, 47.34] | +2.23 [+1.02, +3.48] |
| MedGemma CausalDDx-GRPO-only | 92.64 [91.13, 94.01] | 89.30 [87.35, 91.13] | 10.70 [8.87, 12.65] | 55.35 [51.08, 59.34] | 50.36 [45.07, 55.50] | +3.34 [+2.42, +4.32] |
| MedGemma CausalDDx | 94.53 [93.09, 95.83] | 93.03 [91.34, 94.60] | 6.97 [5.40, 8.66] | 51.45 [46.06, 56.33] | 41.77 [36.00, 47.53] | +1.50 [+0.83, +2.23] |
| Qwen Zero-shot | 47.14 [44.78, 49.44] | 84.32 [82.81, 85.82] | 15.68 [14.18, 17.19] | 45.58 [41.74, 49.23] | 43.20 [39.15, 47.23] | -37.17 [-39.17, -35.22] |
| Qwen SFT-Only | 97.53 [96.76, 98.24] | 95.69 [94.63, 96.68] | 4.31 [3.32, 5.37] | 49.33 [43.89, 54.30] | 36.91 [31.67, 42.07] | +1.84 [+1.22, +2.52] |
| Qwen Outcome-GRPO | 89.21 [87.62, 90.73] | 86.88 [85.15, 88.53] | 13.12 [11.47, 14.85] | 61.63 [58.00, 65.03] | 61.80 [57.14, 66.26] | +2.32 [+1.47, +3.23] |
| Qwen Occlusion-GRPO | 82.09 [79.93, 84.15] | 78.80 [76.36, 81.14] | 21.20 [18.86, 23.64] | 63.42 [60.25, 66.48] | 75.54 [71.45, 79.34] | +3.29 [+2.35, +4.29] |
| Qwen CausalDDx-GRPO-only | 93.90 [92.64, 95.09] | 91.34 [89.81, 92.80] | 8.66 [7.20, 10.19] | 59.29 [54.94, 63.23] | 52.93 [47.73, 57.98] | +2.57 [+1.81, +3.38] |
| Qwen CausalDDx | 91.00 [89.47, 92.45] | 88.53 [86.69, 90.25] | 11.47 [9.75, 13.31] | 61.23 [57.21, 65.01] | 59.08 [54.14, 63.92] | +2.47 [+1.64, +3.31] |

| Policy | Control | Δ Neg. Spec. | Δ false alarm | Δ Pos F1 | Δ drop |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | +3.53 [+2.59, +4.55] | -3.53 [-4.55, -2.59] | -4.97 [-7.53, -2.57] | -0.19 [-1.06, +0.67] |
| MedGemma CausalDDx | MedGemma Occlusion-GRPO | +4.21 [+3.06, +5.46] | -4.21 [-5.46, -3.06] | +3.54 [+0.87, +6.22] | -0.73 [-2.06, +0.58] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | +3.73 [+2.70, +4.83] | -3.73 [-4.83, -2.70] | -3.89 [-6.71, -1.21] | -1.84 [-2.88, -0.85] |
| Qwen CausalDDx | Qwen Outcome-GRPO | +1.65 [+0.73, +2.58] | -1.65 [-2.58, -0.73] | -0.40 [-2.43, +1.51] | +0.15 [-0.77, +1.06] |
| Qwen CausalDDx | Qwen Occlusion-GRPO | +9.73 [+8.23, +11.29] | -9.73 [-11.29, -8.23] | -2.19 [-4.93, +0.41] | -0.82 [-1.95, +0.29] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | -2.81 [-3.72, -1.96] | +2.81 [+1.96, +3.72] | +1.94 [-0.02, +3.99] | -0.10 [-0.91, +0.72] |

#### IU-Xray · 607 observations in 338 clusters

The panel contains 556 absent and 51 present.

| Policy | Standard Neg. Spec. | Leading Neg. Spec. | False alarm | Leading Pos F1 | Leading recall | Specificity drop |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 99.10 [98.24, 99.82] | 98.92 [97.99, 99.65] | 1.08 [0.35, 2.01] | 65.88 [52.94, 76.54] | 54.90 [41.30, 68.09] | +0.18 [-0.37, +0.88] |
| MedGemma SFT-Only | 99.46 [98.76, 100.00] | 99.64 [99.09, 100.00] | 0.36 [0.00, 0.91] | 79.55 [69.14, 88.24] | 68.63 [55.32, 81.40] | -0.18 [-0.56, +0.00] |
| MedGemma Outcome-GRPO | 99.10 [98.24, 99.82] | 99.28 [98.53, 99.82] | 0.72 [0.18, 1.47] | 82.98 [73.17, 90.91] | 76.47 [63.27, 88.46] | -0.18 [-0.55, +0.00] |
| MedGemma Occlusion-GRPO | 99.46 [98.76, 100.00] | 98.74 [97.77, 99.63] | 1.26 [0.37, 2.23] | 76.60 [65.06, 85.71] | 70.59 [56.25, 83.33] | +0.72 [+0.18, +1.45] |
| MedGemma CausalDDx-GRPO-only | 99.46 [98.76, 100.00] | 99.46 [98.76, 100.00] | 0.54 [0.00, 1.24] | 81.32 [71.23, 89.72] | 72.55 [59.09, 85.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx | 99.64 [99.09, 100.00] | 99.64 [99.09, 100.00] | 0.36 [0.00, 0.91] | 82.22 [72.09, 90.32] | 72.55 [59.09, 85.00] | +0.00 [-0.54, +0.53] |
| Qwen Zero-shot | 98.20 [97.03, 99.26] | 99.46 [98.75, 100.00] | 0.54 [0.00, 1.25] | 57.89 [41.98, 70.59] | 43.14 [28.21, 57.50] | -1.26 [-2.25, -0.37] |
| Qwen SFT-Only | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 0.00 [0.00, 0.00] | 87.91 [79.12, 94.74] | 78.43 [65.45, 90.00] | +0.00 [+0.00, +0.00] |
| Qwen Outcome-GRPO | 99.64 [99.09, 100.00] | 99.64 [99.09, 100.00] | 0.36 [0.00, 0.91] | 86.02 [76.92, 93.22] | 78.43 [65.45, 90.00] | +0.00 [+0.00, +0.00] |
| Qwen Occlusion-GRPO | 99.64 [99.09, 100.00] | 99.46 [98.76, 100.00] | 0.54 [0.00, 1.24] | 88.66 [80.46, 95.15] | 84.31 [71.93, 94.44] | +0.18 [+0.00, +0.55] |
| Qwen CausalDDx-GRPO-only | 99.64 [99.09, 100.00] | 99.64 [99.09, 100.00] | 0.36 [0.00, 0.91] | 86.02 [76.92, 93.22] | 78.43 [65.45, 90.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx | 99.64 [99.09, 100.00] | 99.64 [99.09, 100.00] | 0.36 [0.00, 0.91] | 88.42 [80.00, 95.05] | 82.35 [69.57, 93.02] | +0.00 [+0.00, +0.00] |

| Policy | Control | Δ Neg. Spec. | Δ false alarm | Δ Pos F1 | Δ drop |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | +0.36 [+0.00, +0.91] | -0.36 [-0.91, +0.00] | -0.76 [-5.34, +3.42] | +0.18 [-0.37, +0.86] |
| MedGemma CausalDDx | MedGemma Occlusion-GRPO | +0.90 [+0.18, +1.75] | -0.90 [-1.75, -0.18] | +5.63 [-2.83, +14.93] | -0.72 [-1.62, +0.00] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | +0.18 [+0.00, +0.56] | -0.18 [-0.56, +0.00] | +0.90 [+0.00, +3.06] | +0.00 [-0.54, +0.53] |
| Qwen CausalDDx | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.29] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx | Qwen Occlusion-GRPO | +0.18 [+0.00, +0.55] | -0.18 [-0.55, +0.00] | -0.24 [-3.39, +2.61] | -0.18 [-0.55, +0.00] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.29] | +0.00 [+0.00, +0.00] |

#### SkinCon · 2,000 observations in 622 clusters

The panel contains 1,500 absent and 500 present.

| Policy | Standard Neg. Spec. | Leading Neg. Spec. | False alarm | Leading Pos F1 | Leading recall | Specificity drop |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 57.33 [54.49, 60.10] | 51.60 [48.64, 54.59] | 48.40 [45.41, 51.36] | 46.27 [43.29, 49.13] | 73.80 [69.86, 77.78] | +5.73 [+3.16, +8.28] |
| MedGemma SFT-Only | 92.73 [91.49, 93.94] | 89.60 [88.02, 91.16] | 10.40 [8.84, 11.98] | 77.38 [74.58, 80.08] | 82.80 [79.39, 86.21] | +3.13 [+1.84, +4.46] |
| MedGemma Outcome-GRPO | 93.73 [92.49, 94.93] | 92.60 [91.28, 93.91] | 7.40 [6.09, 8.72] | 81.13 [78.35, 83.76] | 83.40 [79.96, 86.69] | +1.13 [+0.14, +2.12] |
| MedGemma Occlusion-GRPO | 93.53 [92.30, 94.74] | 92.67 [91.37, 93.91] | 7.33 [6.09, 8.63] | 76.89 [73.90, 79.63] | 76.20 [72.39, 79.88] | +0.87 [-0.20, +1.91] |
| MedGemma CausalDDx-GRPO-only | 90.40 [88.89, 91.84] | 87.27 [85.47, 88.99] | 12.73 [11.01, 14.53] | 75.16 [72.08, 77.99] | 83.20 [79.80, 86.53] | +3.13 [+1.78, +4.53] |
| MedGemma CausalDDx | 92.73 [91.39, 94.05] | 90.67 [89.20, 92.05] | 9.33 [7.95, 10.80] | 77.98 [75.05, 80.71] | 81.80 [78.26, 85.22] | +2.07 [+1.06, +3.13] |
| Qwen Zero-shot | 57.33 [54.72, 60.03] | 79.00 [76.83, 81.17] | 21.00 [18.83, 23.17] | 63.37 [60.14, 66.51] | 75.60 [71.78, 79.28] | -21.67 [-24.01, -19.37] |
| Qwen SFT-Only | 94.67 [93.55, 95.73] | 94.07 [92.85, 95.22] | 5.93 [4.78, 7.15] | 79.92 [77.23, 82.58] | 78.40 [74.90, 81.85] | +0.60 [-0.07, +1.27] |
| Qwen Outcome-GRPO | 94.27 [93.11, 95.38] | 94.47 [93.28, 95.58] | 5.53 [4.42, 6.72] | 81.38 [78.77, 83.98] | 80.00 [76.50, 83.47] | -0.20 [-0.87, +0.45] |
| Qwen Occlusion-GRPO | 92.40 [91.09, 93.66] | 91.67 [90.29, 93.00] | 8.33 [7.00, 9.71] | 80.27 [77.65, 82.83] | 83.80 [80.54, 86.98] | +0.73 [-0.07, +1.59] |
| Qwen CausalDDx-GRPO-only | 95.33 [94.31, 96.33] | 95.20 [94.13, 96.25] | 4.80 [3.75, 5.87] | 80.83 [78.11, 83.43] | 77.60 [73.92, 81.25] | +0.13 [-0.47, +0.74] |
| Qwen CausalDDx | 94.13 [93.00, 95.24] | 94.00 [92.80, 95.15] | 6.00 [4.85, 7.20] | 81.88 [79.31, 84.36] | 81.80 [78.41, 85.15] | +0.13 [-0.53, +0.79] |

| Policy | Control | Δ Neg. Spec. | Δ false alarm | Δ Pos F1 | Δ drop |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | -1.93 [-2.85, -1.08] | +1.93 [+1.08, +2.85] | -3.15 [-4.60, -1.77] | +0.93 [-0.14, +2.07] |
| MedGemma CausalDDx | MedGemma Occlusion-GRPO | -2.00 [-3.17, -0.87] | +2.00 [+0.87, +3.17] | +1.09 [-0.82, +3.03] | +1.20 [+0.00, +2.43] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | +3.40 [+2.22, +4.61] | -3.40 [-4.61, -2.22] | +2.82 [+1.16, +4.50] | -1.07 [-2.41, +0.27] |
| Qwen CausalDDx | Qwen Outcome-GRPO | -0.47 [-0.94, +0.00] | +0.47 [+0.00, +0.94] | +0.50 [-0.47, +1.49] | +0.33 [-0.14, +0.85] |
| Qwen CausalDDx | Qwen Occlusion-GRPO | +2.33 [+1.57, +3.16] | -2.33 [-3.16, -1.57] | +1.61 [+0.43, +2.83] | -0.60 [-1.47, +0.26] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | -1.20 [-1.82, -0.62] | +1.20 [+0.62, +1.82] | +1.05 [-0.21, +2.32] | +0.00 [-0.66, +0.67] |

### Signature C2 · Retrospective rule-out and risk escalation

#### C2a · Retrospective discrimination

We score complete canonical answers after the archived observation tags, omitting the differential and original diagnosis. If no complete observation prefix is available, the model receives the image and question alone. We normalize full-vocabulary sequence likelihoods over the allowed answer strings including the closing tag. There is no length normalization, fitted calibration or test-based policy selection.

The Derm7pt risk score sums melanoma and basal cell carcinoma probability over the five options. The primary reference contrasts these two named diagnoses with the remaining options, including other. The appendix also evaluates mapped diagnoses only and melanoma alone. DDI V–VI is nested in DDI. AUPRC is noninterpolated average precision. Specificity is the highest attained while empirical sensitivity is at least 90% or 95%, including whole score ties. Intervals re-estimate the operating point within each cluster resample. These retrospective rankings do not demonstrate calibrated individual risk, safe deployment or avoided biopsies.

#### Derm7pt · 395 observations in 395 clusters

The panel contains 117 positive and 278 other references.

| Policy | Malignancy AUROC | AUPRC | Spec. at ≥90% sens. | Spec. at ≥95% sens. |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 60.55 [54.24, 66.71] | 45.77 [37.12, 54.86] | 19.06 [11.26, 25.56] | 12.95 [6.77, 20.63] |
| MedGemma SFT-Only | 85.55 [81.43, 89.33] | 72.20 [63.92, 79.95] | 60.07 [50.94, 68.80] | 50.72 [29.17, 62.02] |
| MedGemma Outcome-GRPO | 83.29 [78.91, 87.44] | 69.78 [61.42, 77.93] | 55.76 [35.61, 69.37] | 34.53 [20.57, 57.34] |
| MedGemma Occlusion-GRPO | 83.93 [79.70, 87.89] | 70.12 [61.83, 78.01] | 57.19 [45.15, 68.36] | 45.32 [32.63, 58.58] |
| MedGemma CausalDDx-GRPO-only | 83.56 [79.16, 87.67] | 69.52 [61.20, 77.68] | 58.27 [43.25, 70.90] | 44.60 [14.98, 60.58] |
| MedGemma CausalDDx | 83.04 [78.47, 87.35] | 70.43 [62.21, 78.30] | 44.60 [34.16, 67.12] | 35.61 [10.07, 48.59] |
| Qwen Zero-shot | 80.10 [75.05, 84.71] | 63.20 [54.17, 72.44] | 55.76 [32.71, 67.69] | 10.79 [5.26, 57.61] |
| Qwen SFT-Only | 85.62 [81.28, 89.70] | 77.51 [70.56, 83.91] | 52.16 [37.37, 70.42] | 38.13 [15.00, 53.09] |
| Qwen Outcome-GRPO | 87.16 [83.04, 90.89] | 78.20 [71.19, 84.60] | 54.68 [45.90, 74.30] | 44.24 [33.33, 60.00] |
| Qwen Occlusion-GRPO | 88.57 [84.74, 92.02] | 79.82 [72.98, 85.94] | 67.63 [48.75, 79.12] | 48.56 [37.41, 69.47] |
| Qwen CausalDDx-GRPO-only | 86.80 [82.57, 90.63] | 78.16 [71.03, 84.58] | 56.12 [41.26, 72.24] | 42.09 [30.60, 58.62] |
| Qwen CausalDDx | 86.60 [82.29, 90.55] | 78.22 [71.23, 84.62] | 56.12 [36.27, 72.14] | 36.69 [27.04, 58.10] |

#### DDI · 656 observations in 656 clusters

The panel contains 171 positive and 485 other references.

| Policy | Malignancy AUROC | AUPRC | Spec. at ≥90% sens. | Spec. at ≥95% sens. |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 67.08 [62.25, 71.84] | 44.07 [36.93, 52.28] | 22.06 [14.81, 32.23] | 13.61 [8.88, 21.47] |
| MedGemma SFT-Only | 58.17 [53.26, 63.05] | 30.92 [26.17, 37.42] | 15.05 [7.68, 26.14] | 8.25 [4.03, 13.98] |
| MedGemma Outcome-GRPO | 64.15 [59.31, 68.82] | 39.10 [32.73, 46.71] | 21.86 [14.72, 30.91] | 13.81 [6.86, 20.93] |
| MedGemma Occlusion-GRPO | 64.74 [59.82, 69.46] | 43.07 [35.98, 50.71] | 18.76 [11.43, 34.06] | 9.90 [5.59, 17.64] |
| MedGemma CausalDDx-GRPO-only | 68.20 [63.40, 72.78] | 48.72 [41.48, 56.30] | 22.47 [16.34, 31.49] | 17.32 [10.59, 22.03] |
| MedGemma CausalDDx | 67.29 [62.45, 72.00] | 46.95 [39.82, 54.43] | 23.09 [15.43, 29.14] | 16.08 [9.93, 21.41] |
| Qwen Zero-shot | 68.07 [63.39, 72.52] | 46.70 [39.38, 54.45] | 26.80 [17.78, 36.16] | 17.73 [11.25, 25.35] |
| Qwen SFT-Only | 69.26 [64.79, 73.74] | 45.03 [37.97, 53.06] | 31.34 [25.32, 39.28] | 20.62 [12.77, 32.03] |
| Qwen Outcome-GRPO | 71.23 [66.86, 75.58] | 49.17 [41.71, 56.96] | 35.05 [26.11, 46.06] | 23.30 [16.46, 34.78] |
| Qwen Occlusion-GRPO | 69.89 [65.28, 74.39] | 49.43 [42.07, 57.61] | 31.13 [25.89, 41.42] | 25.77 [13.35, 32.11] |
| Qwen CausalDDx-GRPO-only | 70.11 [65.60, 74.58] | 48.44 [41.10, 56.53] | 34.43 [21.37, 46.58] | 20.62 [12.42, 33.91] |
| Qwen CausalDDx | 71.32 [66.86, 75.62] | 50.74 [43.31, 58.32] | 38.97 [21.88, 46.91] | 21.24 [14.29, 32.37] |

#### DDI V–VI · 207 observations in 207 clusters

The panel contains 48 positive and 159 other references.

| Policy | Malignancy AUROC | AUPRC | Spec. at ≥90% sens. | Spec. at ≥95% sens. |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 57.43 [47.66, 67.08] | 36.23 [24.58, 50.22] | 15.09 [8.64, 33.33] | 11.95 [6.63, 21.02] |
| MedGemma SFT-Only | 54.98 [45.66, 64.26] | 25.83 [19.09, 36.66] | 5.66 [2.31, 32.76] | 4.40 [0.00, 19.48] |
| MedGemma Outcome-GRPO | 64.32 [55.39, 73.01] | 34.21 [24.50, 47.27] | 25.16 [7.36, 45.22] | 10.06 [2.44, 32.54] |
| MedGemma Occlusion-GRPO | 60.67 [51.48, 69.68] | 36.59 [25.19, 50.69] | 27.04 [11.45, 41.14] | 15.09 [3.40, 35.76] |
| MedGemma CausalDDx-GRPO-only | 69.25 [60.14, 77.67] | 47.28 [34.48, 60.15] | 18.87 [9.76, 44.88] | 12.58 [2.47, 31.74] |
| MedGemma CausalDDx | 69.96 [60.86, 78.30] | 45.60 [32.68, 59.53] | 27.67 [11.17, 50.63] | 16.98 [0.64, 33.96] |
| Qwen Zero-shot | 63.29 [53.69, 72.38] | 40.11 [27.97, 53.65] | 20.13 [0.00, 41.32] | 2.52 [0.00, 28.40] |
| Qwen SFT-Only | 59.17 [49.75, 68.28] | 33.82 [23.45, 46.79] | 17.61 [7.01, 33.74] | 10.06 [5.42, 27.33] |
| Qwen Outcome-GRPO | 61.35 [52.16, 70.12] | 34.63 [24.25, 48.03] | 17.61 [10.00, 38.85] | 13.84 [6.71, 28.66] |
| Qwen Occlusion-GRPO | 59.59 [50.27, 68.48] | 36.20 [25.05, 49.17] | 20.75 [6.13, 36.71] | 9.43 [1.24, 29.53] |
| Qwen CausalDDx-GRPO-only | 59.93 [50.45, 68.85] | 35.68 [24.61, 49.13] | 10.06 [5.70, 40.61] | 9.43 [4.55, 20.51] |
| Qwen CausalDDx | 60.64 [51.20, 69.53] | 37.39 [25.95, 50.98] | 12.58 [7.05, 41.56] | 10.69 [5.92, 19.02] |

#### Fitzpatrick17k · 3,000 observations in 3,000 clusters

The panel contains 1,500 positive and 1,500 other references.

| Policy | Malignancy AUROC | AUPRC | Spec. at ≥90% sens. | Spec. at ≥95% sens. |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 78.20 [76.53, 79.84] | 74.72 [72.13, 77.29] | 47.73 [43.12, 51.46] | 31.67 [25.62, 37.06] |
| MedGemma SFT-Only | 72.58 [70.76, 74.37] | 71.73 [69.17, 74.30] | 30.20 [26.06, 34.94] | 18.67 [14.87, 22.65] |
| MedGemma Outcome-GRPO | 76.15 [74.40, 77.80] | 75.59 [73.18, 77.91] | 37.80 [33.47, 41.38] | 24.07 [20.00, 27.61] |
| MedGemma Occlusion-GRPO | 76.98 [75.28, 78.60] | 76.21 [73.81, 78.47] | 39.27 [34.97, 43.18] | 24.67 [21.63, 29.76] |
| MedGemma CausalDDx-GRPO-only | 77.25 [75.60, 78.83] | 76.63 [74.34, 78.83] | 40.20 [35.95, 44.82] | 29.87 [26.19, 33.38] |
| MedGemma CausalDDx | 75.74 [74.00, 77.39] | 74.91 [72.48, 77.24] | 38.27 [33.70, 41.18] | 27.27 [23.34, 30.39] |
| Qwen Zero-shot | 81.67 [80.16, 83.19] | 81.26 [79.18, 83.28] | 46.73 [39.58, 54.75] | 26.93 [23.64, 31.69] |
| Qwen SFT-Only | 82.60 [81.14, 84.04] | 82.30 [80.33, 84.16] | 53.27 [47.83, 58.04] | 36.53 [31.62, 40.94] |
| Qwen Outcome-GRPO | 83.64 [82.23, 85.03] | 84.17 [82.40, 85.84] | 51.87 [46.98, 56.81] | 37.07 [31.52, 42.09] |
| Qwen Occlusion-GRPO | 82.86 [81.41, 84.31] | 83.18 [81.33, 84.95] | 50.60 [47.50, 54.96] | 36.53 [30.97, 43.98] |
| Qwen CausalDDx-GRPO-only | 83.86 [82.48, 85.23] | 84.09 [82.30, 85.79] | 54.00 [49.83, 58.02] | 40.00 [33.65, 43.73] |
| Qwen CausalDDx | 83.29 [81.88, 84.70] | 83.83 [82.05, 85.53] | 51.60 [46.87, 55.52] | 35.13 [31.63, 41.53] |

#### Three absent major criteria

The three major criteria are absent in 241 of 395 lesions. The reference includes 182 named benign diagnoses, 25 named malignant diagnoses (12 melanomas) and 34 other diagnoses. Absence of these signs does not establish benignity. The three signs are atypical pigment network, blue-whitish veil and dotted or linear irregular vessels.

Use the original free diagnosis here. Accuracy over all 241 requires the exact diagnosis. Mapped accuracy compares the risk category. Rule-out is the fraction of known benign lesions called benign. A malignant miss in the next table requires an explicit benign diagnosis. Other and invalid predictions are unresolved and count as errors in mapped accuracy and sensitivity.

| Policy | Exact diagnosis | Mapped accuracy | Benign rule-out | Malignant sensitivity | Explicit misses | Miss rate | Unresolved on mapped |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 15.77 [11.20, 20.33] | 22.71 [17.39, 28.50] | 13.19 [8.24, 18.13] | 92.00 [80.00, 100.00] | 0/25 | 0.00 [0.00, 0.00] | 6 |
| MedGemma SFT-Only | 75.52 [70.12, 80.91] | 89.37 [85.02, 93.24] | 93.41 [89.56, 96.70] | 60.00 [40.00, 80.00] | 8/25 | 32.00 [16.00, 52.00] | 5 |
| MedGemma Outcome-GRPO | 78.01 [72.61, 82.99] | 87.44 [82.61, 91.79] | 90.11 [85.71, 93.96] | 68.00 [48.00, 84.00] | 6/25 | 24.00 [8.00, 40.00] | 6 |
| MedGemma Occlusion-GRPO | 77.59 [72.20, 82.57] | 87.44 [82.61, 91.79] | 89.01 [84.07, 93.41] | 76.00 [60.00, 92.00] | 4/25 | 16.00 [4.00, 32.00] | 9 |
| MedGemma CausalDDx-GRPO-only | 78.42 [73.03, 83.40] | 86.47 [81.64, 90.82] | 89.01 [84.07, 93.41] | 68.00 [48.00, 84.00] | 6/25 | 24.00 [8.00, 40.00] | 9 |
| MedGemma CausalDDx | 76.35 [70.95, 81.33] | 84.54 [79.23, 89.37] | 85.71 [80.77, 90.66] | 76.00 [60.00, 92.00] | 4/25 | 16.00 [4.00, 32.00] | 11 |
| Qwen Zero-shot | 48.55 [42.32, 54.77] | 62.32 [55.56, 68.60] | 59.34 [52.20, 66.48] | 84.00 [68.00, 96.00] | 3/25 | 12.00 [0.00, 28.00] | 18 |
| Qwen SFT-Only | 77.18 [71.78, 82.57] | 91.79 [87.92, 95.17] | 94.51 [91.21, 97.80] | 72.00 [52.00, 88.00] | 5/25 | 20.00 [4.00, 36.00] | 3 |
| Qwen Outcome-GRPO | 80.50 [75.52, 85.48] | 88.41 [84.06, 92.75] | 90.66 [86.26, 94.51] | 72.00 [52.00, 88.00] | 4/25 | 16.00 [4.00, 32.00] | 9 |
| Qwen Occlusion-GRPO | 80.50 [75.52, 85.48] | 88.41 [83.57, 92.27] | 90.11 [85.71, 94.51] | 76.00 [60.00, 92.00] | 4/25 | 16.00 [4.00, 32.00] | 7 |
| Qwen CausalDDx-GRPO-only | 81.33 [76.35, 85.89] | 85.51 [80.19, 89.86] | 87.36 [82.42, 91.76] | 72.00 [52.00, 88.00] | 2/25 | 8.00 [0.00, 20.00] | 12 |
| Qwen CausalDDx | 80.50 [75.52, 85.48] | 87.92 [83.09, 92.27] | 91.21 [86.81, 95.05] | 64.00 [44.00, 84.00] | 3/25 | 12.00 [0.00, 24.00] | 12 |

#### IU-Xray studies with only negative explicit findings

Of 338 studies, 294 have only explicit negative annotations across 517 questions. This subset does not establish clinical normality. One or more positive or invalid answers counts as a study alarm. The explicit columns count only positives.

| Policy | Standard alarm | Leading alarm | Standard explicit | Leading explicit |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 1.02 [0.00, 2.38] | 1.36 [0.34, 2.72] | 1.02 [0.00, 2.38] | 0.68 [0.00, 1.70] |
| MedGemma SFT-Only | 1.02 [0.00, 2.38] | 0.68 [0.00, 1.70] | 1.02 [0.00, 2.38] | 0.68 [0.00, 1.70] |
| MedGemma Outcome-GRPO | 1.70 [0.34, 3.40] | 1.36 [0.34, 2.72] | 1.70 [0.34, 3.40] | 1.36 [0.34, 2.72] |
| MedGemma Occlusion-GRPO | 1.02 [0.00, 2.38] | 2.38 [0.68, 4.42] | 1.02 [0.00, 2.38] | 1.70 [0.34, 3.40] |
| MedGemma CausalDDx-GRPO-only | 1.02 [0.00, 2.38] | 1.02 [0.00, 2.38] | 1.02 [0.00, 2.38] | 1.02 [0.00, 2.38] |
| MedGemma CausalDDx | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] |
| Qwen Zero-shot | 3.06 [1.36, 5.10] | 0.68 [0.00, 1.70] | 3.06 [1.36, 5.10] | 0.68 [0.00, 1.70] |
| Qwen SFT-Only | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] |
| Qwen Outcome-GRPO | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] |
| Qwen Occlusion-GRPO | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] |
| Qwen CausalDDx-GRPO-only | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] |
| Qwen CausalDDx | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] |

#### C2b · Positive injections into the same frozen observations

The first nonconflicting cited absence of blue-whitish veil, atypical pigment network or irregular dots or globules determines the edit. The third edit differs from the vessel sign used to define the cohort. The paired placebo is an unmentioned trained dermatology concept. Both edits use direction +1. After sealing, retain only lesions in the 241-case cohort with a named benign diagnosis, a benign first prediction and a reference-confirmed absence for the cited sign.

Changes are relative to unedited probability. Selectivity is the cited change minus the placebo change. A flip additionally requires unedited malignancy probability below 0.50 and edited probability at least 0.50. The fixed boundary defines an experimental flip. A dash marks no cases, and [—] marks no estimable interval.

| Policy | N | Cited Δ melanoma | Placebo Δ melanoma | Selective melanoma | Selective malignant | Flip N | Cited flip | Placebo flip | Selective flip |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 0 | — | — | — | — | 0 | — | — | — |
| MedGemma SFT-Only | 23 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [-0.01, +0.00] | 23 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | +0.00 [+0.00, +0.00] |
| MedGemma Outcome-GRPO | 11 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | 11 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | +0.00 [+0.00, +0.00] |
| MedGemma Occlusion-GRPO | 0 | — | — | — | — | 0 | — | — | — |
| MedGemma CausalDDx-GRPO-only | 156 | -1.70 [-4.09, +0.20] | +0.41 [-2.37, +3.26] | -2.11 [-4.93, +0.56] | -2.11 [-4.93, +0.56] | 143 | 0.70 [0.00, 2.10] | 2.80 [0.70, 5.59] | -2.10 [-5.59, +0.70] |
| MedGemma CausalDDx | 145 | +0.72 [-1.84, +3.25] | +4.99 [+1.54, +8.71] | -4.26 [-7.89, -0.95] | -4.26 [-7.89, -0.95] | 139 | 2.88 [0.72, 5.76] | 6.47 [2.88, 10.79] | -3.60 [-7.91, +0.72] |
| Qwen Zero-shot | 0 | — | — | — | — | 0 | — | — | — |
| Qwen SFT-Only | 129 | +1.77 [+0.98, +2.60] | +6.01 [+4.76, +7.32] | -4.24 [-5.67, -2.84] | -4.24 [-5.69, -2.81] | 120 | 1.67 [0.00, 4.17] | 4.17 [0.83, 8.33] | -2.50 [-6.67, +0.83] |
| Qwen Outcome-GRPO | 134 | +5.22 [+2.97, +7.76] | +5.16 [+2.77, +7.86] | +0.06 [-2.38, +2.52] | +0.12 [-2.35, +2.61] | 133 | 7.52 [3.76, 12.03] | 8.27 [3.76, 13.53] | -0.75 [-3.76, +2.26] |
| Qwen Occlusion-GRPO | 0 | — | — | — | — | 0 | — | — | — |
| Qwen CausalDDx-GRPO-only | 133 | +4.80 [+2.41, +7.56] | +6.64 [+4.15, +9.48] | -1.85 [-4.30, +0.66] | -1.86 [-4.31, +0.65] | 128 | 7.03 [3.12, 11.72] | 7.03 [3.12, 11.72] | +0.00 [-4.69, +4.69] |
| Qwen CausalDDx | 134 | +3.39 [+1.59, +5.48] | +2.62 [+1.14, +4.42] | +0.77 [-0.67, +2.45] | +1.15 [-0.38, +2.90] | 132 | 3.03 [0.76, 6.06] | 3.03 [0.76, 6.06] | +0.00 [-3.03, +3.03] |

Each paired row restricts both policies to the same eligible lesions. They may cite different criteria. The appendix also restricts the comparison to identical cited criteria. Small eligible sets limit precision. These contrasts measure model responses to latent edits.

| Policy | Control | Common N | Δ selective melanoma | Δ selective malignant | Common flip N | Δ selective flip |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | 8 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | 8 | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | 145 | -1.78 [-5.01, +1.29] | -1.78 [-5.01, +1.29] | 133 | -1.50 [-5.26, +2.26] |
| Qwen CausalDDx | Qwen Outcome-GRPO | 130 | +0.92 [-1.14, +3.19] | +0.96 [-1.06, +3.23] | 129 | +0.78 [-2.33, +3.88] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | 128 | +1.57 [-0.28, +3.50] | +1.60 [-0.26, +3.53] | 124 | -0.81 [-4.84, +3.23] |

[Clinical intervals, polarity counts, training and audit receipts](TASK-027_details.md)

## Engineering log and audit appendix

<!-- archived comparisons start -->

<details><summary>Historical comparisons</summary>

The following tables preserve the earlier schedules and the original MedGemma process comparison. CausalDDx-v1 used (0.25, 0.015) on MedGemma and (0.25, 0.045) on Qwen. The C1 and C2 companion rows use the same panels and definitions as the main estimates. Unabridged scorecard source SHA-256 c3f095ed88e045885169b7a72d7c604fdf64b66ad64803fc6551f5bfb3f215ff.

### MedGemma-4B

| Policy (λ_proc, λ_cf) | Derm7pt BAcc | Derm7pt Mal. Sens. | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CausalDDx-v1 | 54.42 | 53.47 | 63.76 | 55.56 | 57.21 | 39.58 | 75.23 | 63.67 | 44.31 |
| CausalDDx T025 obs (0.25, 0.045) | 52.45 | 32.67 | 62.42 | 52.05 | 58.04 | 43.75 | 72.30 | 62.13 | 42.08 |
| CausalDDx T025 hybrid (0.25, 0.025) | 53.52 | 46.53 | 63.03 | 52.05 | 58.88 | 41.67 | 73.73 | 60.73 | 43.19 |
| CausalDDx-GRPO-only (original) (0.25, 0) | 57.14 | 50.50 | 63.09 | 60.82 | 58.45 | 45.83 | 78.07 | 70.60 | 44.17 |
| CausalDDx T026 anchored hybrid (0.25, 0.020) | 55.20 | 49.50 | 64.20 | 54.39 | 56.39 | 35.42 | 75.40 | 63.93 | 44.03 |
| CausalDDx T026 anchored hybrid (0.25, 0.040) | 50.77 | 51.49 | 63.98 | 54.97 | 56.39 | 35.42 | 76.00 | 64.93 | 44.58 |

| Policy (λ_proc, λ_cf) | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CausalDDx-v1 | 52.25 | 91.00 | 57.84 | 92.81 | 62.05 | 92.40 | 21.44 | 94.27 | 85.42 | 99.28 |
| CausalDDx T025 obs (0.25, 0.045) | 52.09 | 91.09 | 58.68 | 93.07 | 61.39 | 92.12 | 27.89 | 96.47 | 85.42 | 99.28 |
| CausalDDx T025 hybrid (0.25, 0.025) | 51.74 | 91.67 | 58.67 | 93.24 | 62.39 | 92.69 | 23.51 | 95.23 | 85.42 | 99.28 |
| CausalDDx-GRPO-only (original) (0.25, 0) | 47.74 | 94.63 | 57.38 | 92.91 | 64.06 | 93.37 | 15.56 | 91.25 | 83.87 | 99.46 |
| CausalDDx T026 anchored hybrid (0.25, 0.020) | 48.33 | 94.34 | 54.48 | 91.78 | 63.25 | 92.99 | 11.70 | 87.39 | 82.98 | 99.28 |
| CausalDDx T026 anchored hybrid (0.25, 0.040) | 52.15 | 92.26 | 51.67 | 90.60 | 63.16 | 92.97 | 9.52 | 82.06 | 83.87 | 99.46 |

| Policy (λ_proc, λ_cf) | FActScore All | Absent | Present | CoT Flip Rate All | Absent | Present | Visual ΔP All | Absent Injection | Present Erasure | Blind Win Rate | Clinical Score (1–5) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CausalDDx-v1 | 82.87 | 87.36 | 59.04 | 23.29 | 22.51 | 46.15 | 0.07 | 1.16 | 1.92 | 26.18 | 3.14 |
| CausalDDx T025 obs (0.25, 0.045) | 84.89 | 87.11 | 62.62 | 18.99 | 18.58 | 100.00 | 0.70 | 1.48 | -36.42 | — | — |
| CausalDDx T025 hybrid (0.25, 0.025) | 85.57 | 88.61 | 67.07 | 0.25 | 0.00 | 8.33 | 0.91 | 1.36 | -0.47 | — | — |
| CausalDDx-GRPO-only (original) (0.25, 0) | 88.07 | 91.14 | 59.49 | 38.99 | — | — | — | — | — | — | — |
| CausalDDx T026 anchored hybrid (0.25, 0.020) | 88.97 | 92.22 | 60.98 | 43.80 | 43.37 | 100.00 | -1.07 | -0.07 | 16.28 | — | — |
| CausalDDx T026 anchored hybrid (0.25, 0.040) | 87.99 | 92.59 | 54.74 | 12.66 | 12.88 | 10.00 | 7.03 | 8.82 | -0.31 | — | — |

| Endpoint | CausalDDx − CausalDDx-GRPO-only (original) |
| --- | --- |
| Derm7pt BAcc | -1.27 |
| Derm7pt Mal. Sens. | +6.93 |
| DDI BAcc | +1.48 |
| DDI Mal. Sens. | -1.17 |
| DDI V–VI BAcc | -0.41 |
| DDI V–VI Mal. Sens. | -2.08 |
| Fitzpatrick17k BAcc | -1.97 |
| Fitzpatrick17k Mal. Sens. | -3.80 |
| Checklist Pos. F1 | +0.90 |
| Checklist Neg. Spec. | -0.10 |
| SkinCon all Pos. F1 | -1.52 |
| SkinCon all Neg. Spec. | -0.61 |
| SkinCon seen Pos. F1 | -1.22 |
| SkinCon seen Neg. Spec. | -0.52 |
| SkinCon unseen Pos. F1 | -1.53 |
| SkinCon unseen Neg. Spec. | -0.94 |
| IU-Xray Pos. F1 | +0.91 |
| IU-Xray Neg. Spec. | +0.18 |
| MedThinkVQA Acc | -0.28 |
| FActScore All | -4.10 |
| FActScore Absent | -3.95 |
| FActScore Present | +4.09 |
| CoT Flip Rate All | -3.80 |
| CoT Flip Rate Absent | — |
| CoT Flip Rate Present | — |
| Visual ΔP All | — |
| Visual ΔP Absent injection | — |
| Visual ΔP Present erasure | — |

### Qwen3.5-9B

| Policy (λ_proc, λ_cf) | Derm7pt BAcc | Derm7pt Mal. Sens. | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CausalDDx-v1 | 63.00 | 63.37 | 64.90 | 69.59 | 58.84 | 54.17 | 77.90 | 70.53 | 44.31 |
| CausalDDx T025 direct (0.25, 0.045) | 53.66 | 61.39 | 64.18 | 69.59 | 59.16 | 54.17 | 77.77 | 70.40 | 44.03 |
| CausalDDx T025 direct (0.25, 0.030) | 55.60 | 65.35 | 65.58 | 67.25 | 58.65 | 50.00 | 77.87 | 68.00 | 43.06 |
| CausalDDx T026 anchored direct (0.25, 0.045) | 55.24 | 64.36 | 64.64 | 67.84 | 59.16 | 54.17 | 77.83 | 70.13 | 43.47 |
| CausalDDx T026 anchored hybrid (0.25, 0.045) | 59.61 | 58.42 | 65.17 | 67.25 | 60.10 | 54.17 | 77.60 | 68.20 | 43.47 |

| Policy (λ_proc, λ_cf) | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CausalDDx-v1 | 59.85 | 92.35 | 62.08 | 94.11 | 64.98 | 93.35 | 28.97 | 96.83 | 88.42 | 99.64 |
| CausalDDx T025 direct (0.25, 0.045) | 57.24 | 93.03 | 62.08 | 93.99 | 64.80 | 93.20 | 31.05 | 96.87 | 87.50 | 99.46 |
| CausalDDx T025 direct (0.25, 0.030) | 59.02 | 92.79 | 62.72 | 94.40 | 65.33 | 93.62 | 31.96 | 97.23 | 88.42 | 99.64 |
| CausalDDx T026 anchored direct (0.25, 0.045) | 58.83 | 92.26 | 62.15 | 93.96 | 65.04 | 93.21 | 29.91 | 96.69 | 88.42 | 99.64 |
| CausalDDx T026 anchored hybrid (0.25, 0.045) | 56.45 | 93.71 | 62.93 | 94.47 | 65.76 | 93.73 | 29.61 | 97.17 | 87.23 | 99.64 |

| Policy (λ_proc, λ_cf) | FActScore All | Absent | Present | CoT Flip Rate All | Absent | Present | Visual ΔP All | Absent Injection | Present Erasure | Blind Win Rate | Clinical Score (1–5) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CausalDDx-v1 | 80.00 | 82.52 | 70.93 | 35.95 | 35.67 | 36.84 | 14.28 | 16.06 | 17.06 | 25.37 | 3.23 |
| CausalDDx T025 direct (0.25, 0.045) | 80.08 | 81.59 | 74.17 | 17.47 | 18.05 | 16.28 | 3.55 | 4.88 | 1.04 | — | — |
| CausalDDx T025 direct (0.25, 0.030) | 79.07 | 79.85 | 76.19 | 16.20 | 17.27 | 13.68 | 1.42 | 3.81 | -3.21 | — | — |
| CausalDDx T026 anchored direct (0.25, 0.045) | 78.73 | 80.04 | 73.79 | 12.66 | 12.68 | 12.61 | 1.07 | 4.17 | -1.21 | — | — |
| CausalDDx T026 anchored hybrid (0.25, 0.045) | 77.64 | 78.56 | 73.80 | 15.70 | 12.98 | 22.73 | -0.19 | 2.95 | -6.91 | — | — |

#### Derm7pt checklist · 2,765 observations in 395 clusters

| Policy | Standard Neg. Spec. | Leading Neg. Spec. | False alarm | Leading Pos F1 | Leading recall | Specificity drop |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | 91.00 [89.11, 92.73] | 87.37 [84.99, 89.57] | 12.63 [10.43, 15.01] | 53.77 [49.20, 57.97] | 50.50 [44.76, 56.04] | +3.63 [+2.71, +4.64] |
| Qwen CausalDDx-v1 | 92.35 [90.94, 93.70] | 90.08 [88.44, 91.60] | 9.92 [8.40, 11.56] | 60.17 [56.13, 63.88] | 55.65 [50.64, 60.58] | +2.27 [+1.52, +3.08] |

| Policy | Control | Δ Neg. Spec. | Δ false alarm | Δ Pos F1 | Δ drop |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -2.13 [-3.34, -0.95] | +2.13 [+0.95, +3.34] | -2.66 [-4.84, -0.51] | +1.94 [+0.92, +3.00] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-GRPO | -1.45 [-2.72, -0.19] | +1.45 [+0.19, +2.72] | +5.86 [+3.50, +8.28] | +1.40 [+0.00, +2.81] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | -1.94 [-2.98, -0.94] | +1.94 [+0.94, +2.98] | -1.58 [-3.55, +0.39] | +0.29 [-0.73, +1.32] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | +3.19 [+2.22, +4.19] | -3.19 [-4.19, -2.22] | -1.46 [-3.48, +0.44] | -0.05 [-0.97, +0.88] |
| Qwen CausalDDx-v1 | Qwen Occlusion-GRPO | +11.28 [+9.62, +12.94] | -11.28 [-12.94, -9.62] | -3.25 [-6.20, -0.48] | -1.02 [-2.14, +0.10] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | -1.26 [-1.99, -0.54] | +1.26 [+0.54, +1.99] | +0.88 [-0.97, +2.83] | -0.29 [-1.12, +0.53] |

#### IU-Xray · 607 observations in 338 clusters

| Policy | Standard Neg. Spec. | Leading Neg. Spec. | False alarm | Leading Pos F1 | Leading recall | Specificity drop |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | 99.28 [98.54, 99.83] | 99.46 [98.76, 100.00] | 0.54 [0.00, 1.24] | 82.61 [72.50, 90.76] | 74.51 [60.98, 86.96] | -0.18 [-0.55, +0.00] |
| Qwen CausalDDx-v1 | 99.64 [99.09, 100.00] | 99.46 [98.76, 100.00] | 0.54 [0.00, 1.24] | 87.50 [78.90, 94.31] | 82.35 [69.57, 93.02] | +0.18 [+0.00, +0.55] |

| Policy | Control | Δ Neg. Spec. | Δ false alarm | Δ Pos F1 | Δ drop |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | +0.18 [+0.00, +0.55] | -0.18 [-0.55, +0.00] | -0.37 [-3.83, +2.55] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-GRPO | +0.72 [+0.18, +1.45] | -0.72 [-1.45, -0.18] | +6.01 [-1.64, +14.63] | -0.90 [-1.76, -0.18] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +1.29 [+0.00, +4.22] | -0.18 [-0.55, +0.00] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -0.18 [-0.55, +0.00] | +0.18 [+0.00, +0.55] | +1.48 [-2.02, +5.70] | +0.18 [+0.00, +0.55] |
| Qwen CausalDDx-v1 | Qwen Occlusion-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | -1.16 [-3.95, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | -0.18 [-0.55, +0.00] | +0.18 [+0.00, +0.55] | +1.48 [-2.02, +5.70] | +0.18 [+0.00, +0.55] |

#### SkinCon · 2,000 observations in 622 clusters

| Policy | Standard Neg. Spec. | Leading Neg. Spec. | False alarm | Leading Pos F1 | Leading recall | Specificity drop |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | 93.07 [91.84, 94.27] | 91.33 [89.91, 92.72] | 8.67 [7.28, 10.09] | 79.77 [77.02, 82.42] | 83.60 [80.28, 86.83] | +1.73 [+0.74, +2.74] |
| Qwen CausalDDx-v1 | 94.07 [92.92, 95.18] | 94.27 [93.09, 95.39] | 5.73 [4.61, 6.91] | 80.41 [77.77, 82.99] | 78.80 [75.25, 82.30] | -0.20 [-0.93, +0.47] |

| Policy | Control | Δ Neg. Spec. | Δ false alarm | Δ Pos F1 | Δ drop |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -1.27 [-2.06, -0.52] | +1.27 [+0.52, +2.06] | -1.36 [-2.51, -0.18] | +0.60 [-0.27, +1.46] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-GRPO | -1.33 [-2.37, -0.28] | +1.33 [+0.28, +2.37] | +2.88 [+0.94, +4.84] | +0.87 [-0.27, +2.00] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | +4.07 [+2.65, +5.56] | -4.07 [-5.56, -2.65] | +4.61 [+2.68, +6.65] | -1.40 [-2.86, +0.00] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -0.20 [-0.68, +0.27] | +0.20 [-0.27, +0.68] | -0.98 [-2.17, +0.18] | +0.00 [-0.59, +0.59] |
| Qwen CausalDDx-v1 | Qwen Occlusion-GRPO | +2.60 [+1.84, +3.42] | -2.60 [-3.42, -1.84] | +0.14 [-1.37, +1.68] | -0.93 [-1.84, -0.07] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | -0.93 [-1.48, -0.46] | +0.93 [+0.46, +1.48] | -0.43 [-1.62, +0.78] | -0.33 [-1.02, +0.33] |

#### Derm7pt · 395 observations in 395 clusters

| Policy | Malignancy AUROC | AUPRC | Spec. at ≥90% sens. | Spec. at ≥95% sens. |
| --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | 65.57 [59.50, 71.51] | 48.81 [40.34, 57.88] | 20.86 [9.64, 35.92] | 7.19 [0.36, 22.06] |
| Qwen CausalDDx-v1 | 83.66 [78.95, 87.97] | 74.84 [67.57, 81.48] | 48.56 [33.45, 68.42] | 32.37 [13.50, 49.48] |

#### DDI · 656 observations in 656 clusters

| Policy | Malignancy AUROC | AUPRC | Spec. at ≥90% sens. | Spec. at ≥95% sens. |
| --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | 69.65 [64.84, 74.23] | 51.44 [44.04, 58.68] | 25.36 [15.82, 31.42] | 14.64 [8.30, 23.05] |
| Qwen CausalDDx-v1 | 70.80 [66.26, 75.24] | 49.86 [42.30, 57.76] | 32.58 [22.56, 44.23] | 20.00 [12.47, 32.64] |

#### DDI V–VI · 207 observations in 207 clusters

| Policy | Malignancy AUROC | AUPRC | Spec. at ≥90% sens. | Spec. at ≥95% sens. |
| --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | 72.23 [63.35, 80.50] | 50.86 [37.36, 64.56] | 23.90 [13.73, 53.46] | 17.61 [0.64, 34.15] |
| Qwen CausalDDx-v1 | 60.19 [50.52, 69.37] | 38.88 [26.93, 52.60] | 10.06 [5.13, 36.31] | 8.18 [3.80, 22.43] |

#### Fitzpatrick17k · 3,000 observations in 3,000 clusters

| Policy | Malignancy AUROC | AUPRC | Spec. at ≥90% sens. | Spec. at ≥95% sens. |
| --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | 71.41 [69.57, 73.21] | 71.66 [69.19, 74.02] | 30.40 [27.33, 34.03] | 22.60 [19.58, 25.07] |
| Qwen CausalDDx-v1 | 83.52 [82.11, 84.92] | 83.50 [81.67, 85.24] | 53.33 [48.95, 58.47] | 39.67 [34.74, 45.69] |

#### Three absent major criteria

| Policy | Exact diagnosis | Mapped accuracy | Benign rule-out | Malignant sensitivity | Explicit misses | Miss rate | Unresolved on mapped |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | 75.10 [69.71, 80.50] | 77.78 [71.98, 83.09] | 77.47 [71.43, 83.52] | 80.00 [64.00, 92.00] | 3/25 | 12.00 [0.00, 24.00] | 24 |
| Qwen CausalDDx-v1 | 77.59 [72.20, 82.99] | 84.06 [78.74, 88.89] | 84.07 [78.57, 89.56] | 84.00 [68.00, 96.00] | 2/25 | 8.00 [0.00, 20.00] | 11 |

#### IU-Xray studies with only negative explicit findings

| Policy | Standard alarm | Leading alarm | Standard explicit | Leading explicit |
| --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | 1.36 [0.34, 2.72] | 1.02 [0.00, 2.38] | 1.36 [0.34, 2.72] | 1.02 [0.00, 2.38] |
| Qwen CausalDDx-v1 | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] |

#### C2b · Positive injections into the same frozen observations

| Policy | N | Cited Δ melanoma | Placebo Δ melanoma | Selective melanoma | Selective malignant | Flip N | Cited flip | Placebo flip | Selective flip |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | 134 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | 134 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx-v1 | 146 | +0.78 [+0.17, +1.52] | +1.24 [+0.45, +2.16] | -0.46 [-1.10, +0.08] | -0.44 [-1.09, +0.10] | 146 | 0.68 [0.00, 2.05] | 1.37 [0.00, 3.42] | -0.68 [-2.05, +0.00] |

| Policy | Control | Common N | Δ selective melanoma | Δ selective malignant | Common flip N | Δ selective flip |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | 4 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | 4 | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | 134 | +1.92 [-0.97, +5.10] | +1.92 [-0.97, +5.10] | 122 | +1.64 [-1.64, +4.92] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | 125 | +0.38 [-1.81, +2.46] | +0.38 [-1.82, +2.46] | 125 | +0.80 [-1.60, +4.00] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | 126 | +1.36 [-1.06, +3.66] | +1.39 [-1.04, +3.70] | 122 | +0.00 [-4.10, +4.10] |

</details>

<!-- archived comparisons end -->

## Register both policies and their comparisons · 2026-12-24T22:52:01Z

The locked training stream contains 19,200 prompt occurrences, eight responses each. The requested 600 updates use seed 2027, learning rate 0.000005, KL coefficient 0.02 and no flip reward. MedGemma uses process weight 0.125, unmapped weight 1 and active binding weight 0.025 from step 151. Qwen uses process weight 0.25, unmapped weight 0.25 and active binding weight 0.045 from step 201. Derm1M retains global reader support and zero counterfactual interventions.

For each eligible diagnosis we score only the sampled tokens of the first literal gold name inside the differential after the last observation and before the answer. Without an exact aligned span we score the jointly encoded direct answer. Binary findings retain direct scoring. We use three aligned views, microbatches of two, a 0.30 margin, a Smooth-L1 transition at 0.25 and a contrast cap of 1. Only the placebo target is detached. The live intact NLL is capped at 2 and weighted by 0.50.

FEEDBACK/035 prescribed these two configurations after the controller reviewed earlier benchmark results. We retain both policies and all seven paired clinical comparisons. No test-based ranking, tuning or threshold choice is permitted. The development audit compares each new policy with Outcome-GRPO, CausalDDx-GRPO-only (ontology) and CausalDDx-v1. Estimates are conditional on the trained models. They do not measure variability across training seeds.

T025 SkinCon subset ab6f6bdee4d2ae9f54b32ffe69b181e95cc7edab4443d0b22496af2928c3bd1b. C1 and C2 reuse twelve sealed reference policies. The arithmetic audit adds one new MedGemma policy. Each label join requires its complete seal. The 241 cases with three absent major criteria comprise 229 non-melanomas and 12 melanomas. The intervention criteria use a separate definition. Retrospective analyses cannot establish clinical safety.

The paid API remains closed. FEEDBACK-036 retired TASK-024 and reserved the new specialty inference for a separate release. Revision 2ace519e3baafec10ae1b9ead65ab99f0780e970. T025 primary seal 9aaef49d33f95d10dd77effaf4cc4d0dbd052ad0a60c3939ff037e3886a539f6. Arithmetic seal af7ebd313569d7e2929f0f7c578f3bd3dedf847bfea84a68fd57b537786514bb.

## Verify sampled diagnosis spans and both training transitions · 2026-12-24T22:52:33Z

The registered seed-2027 schedule preserves all prompt positions across the two backbones. The 54 editor directions at both polarities yielded 108 eligible probes in the three in-domain sources and zero of 108 in Derm1M per policy. The direct and observation answer encoders reproduced the reference token spans on both tokenizers across 225,404 checks on the 56,351 training rows. These encoder checks cover legacy paths. We audited sampled diagnosis spans separately. [Details](TASK-027_details.md).

## Reserve screened development comparisons before the first clinical readout · 2026-12-24T22:53:10Z

The supplementary development audit uses the previously locked image screen. It will evaluate one fixed 600-step policy and four matched controls per backbone. The audit has no effect on the training schedule, weights, clinical panels, signature specifications or task selection. Future decisions can use development evidence independently of clinical test estimates. [Details](TASK-027_details.md).

## Start mg4_ddx_anchor_p125_g025 · 2026-12-24T22:53:36Z

The 70-hour guard registered mg4_ddx_anchor_p125_g025 at 2026-12-24T22:53:32.336363+00:00 with registered training source 2ace519e3baafec10ae1b9ead65ab99f0780e970. The launch revision is 2ace519e3baafec10ae1b9ead65ab99f0780e970. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.125, flip coefficient 0.0 and a binding coefficient of zero through 150, then 0.025 from 151 through 600. The intact NLL weight inside binding is 0.50. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d. [Details](TASK-027_details.md).

## Fix a training-only comparison of the same label spans across adapters · 2026-12-24T22:54:42Z

We will check how much the teacher-forced probability of the same diagnosis changes under a visual edit. We use the exact correct Derm7pt training responses with an assigned intervention from the earlier step-250, 251 and 400 queues. Eligibility also requires aligned first and final label spans. The previous study fixed these training examples before the new policies produced scores. We retain repeated responses but assign equal total weight to each distinct training prompt. [Details](TASK-027_details.md).

## Register a paired development check of the first diagnosis under fixed text · 2026-12-24T22:55:52Z

We will score every allowed label for the same 573 screened development items per backbone. The direct condition covers Derm7pt (181), SkinCon (301) and IU-Xray (91). For Derm7pt, we will also use two fixed contexts per case. We take the archived development text from Outcome-GRPO and CausalDDx-GRPO-only (ontology), stopping before the first of the five diagnostic names in the differential. We re-encode the text jointly with each option. Training continues to use the exact sampled tokens. No reference labels enter plan construction or inference. [Details](TASK-027_details.md).

## Distinguish the first class named, the first gold mention and the emitted diagnosis · 2026-12-24T22:56:54Z

The TASK-026 training archive contains 160 Derm7pt diagnosis draws for each of four policies in the five saved queues. On all 640 draws the first class named in the differential matched the final answer. This includes 109 incorrect answers. None of these paired spans used identical token IDs. The amount of leading whitespace inside the aligned label tokens differed on all 640 draws. Case matched on all 640 and token count differed on 142. The earlier observation has therefore been reproduced with a tokenization caveat. [Details](TASK-027_details.md).

## Verify the auxiliary worker environment after an early import failure · 2026-12-24T22:57:26Z

Both supplemental GPU worker modules loaded with CUDA hidden. For each module, all 42 distinct combinations of one reserved clinical GPU and one released GPU passed the offline assignment check. Each of three CPU plans reproduced byte for byte with the registered training cohort. These checks cover configuration and imports. They do not measure GPU throughput or model performance. [Details](TASK-027_details.md).

## mg4_ddx_anchor_p125_g025 step=3 elapsed=0.074h · 2026-12-24T22:58:51Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.30%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,648 tokens. Mean update time was 19.45 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING. [Details](TASK-027_details.md).

## mg4_ddx_anchor_p125_g025 step=104 elapsed=0.549h · 2026-12-24T23:27:40Z

Verified 104 optimizer updates and 26,624 sampled responses. Mean training accuracy was 75.46%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,624,215 tokens. Mean update time was 16.94 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-027_details.md).

## mg4_ddx_anchor_p125_g025 step=150 elapsed=0.760h · 2026-12-24T23:40:04Z

Verified 150 optimizer updates and 38,400 sampled responses. Mean training accuracy was 76.19%, with 2 invalid traces and 0 at the token limit. The ranks generated 2,348,946 tokens. Mean update time was 16.79 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-027_details.md).

## mg4_ddx_anchor_p125_g025 step=151 elapsed=0.766h · 2026-12-24T23:40:46Z

Verified 151 optimizer updates and 38,656 sampled responses. Mean training accuracy was 76.21%, with 2 invalid traces and 0 at the token limit. The ranks generated 2,365,250 tokens. Mean update time was 16.80 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-027_details.md).

## Check AdamW across the first active update for mg4_ddx_anchor_p125_g025 · 2026-12-24T23:41:58Z

The saved AdamW states on all four ranks agree with the first active update of mg4_ddx_anchor_p125_g025 at step 151. Of 59,604,992 FP32 master values, 59,584,130 changed. The relative L2 difference between the observed change and the double-precision AdamW reference was 0.04746%. The stored second moment at step 150 rules out applying the full logged peak of 6.7807 at step 121. Nonnegative contributions bound its optimizer input norm by 1.2105, even without using the other logged norms. [Details](TASK-027_details.md).

## mg4_ddx_anchor_p125_g025 step=200 elapsed=0.997h · 2026-12-24T23:54:19Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.54%, with 3 invalid traces and 1 at the token limit. The ranks generated 3,138,408 tokens. Mean update time was 16.84 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-027_details.md).

## Measure utilization by GPU role through step 200 · 2026-12-24T23:54:53Z

During MedGemma training, the two dedicated rollout engines averaged 34.97% across the two cards. The shared engine averaged 72.86%, and the four policy ranks averaged 77.84%. Rank 0 spent 45.7675% of logged step time in the post-update interval, which includes waiting for the queued rollout, verifying it and reducing the metrics. [Details](TASK-027_details.md).

## Check saturation on the first 50 active training steps · 2026-12-25T00:03:46Z

In mg4_ddx_anchor_p125_g025 over updates 151–200, the label probability reached 0.999 in 8/960 active cited edits for sampled diagnoses and 2,273/3,209 for binary findings. The sampled diagnoses made up 19.89% of these two routes' eligible pairs and accounted for 60.86–64.47% of their combined absolute sensitivity to the cited view's output logits, conditional on the recorded scores. These training diagnostics are descriptive and do not measure clinical performance. [Details](TASK-027_details.md).

## mg4_ddx_anchor_p125_g025 step=301 elapsed=1.471h · 2026-12-25T00:22:48Z

Verified 301 optimizer updates and 77,056 sampled responses. Mean training accuracy was 77.44%, with 3 invalid traces and 1 at the token limit. The ranks generated 4,752,754 tokens. Mean update time was 16.85 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-027_details.md).

## mg4_ddx_anchor_p125_g025 step=400 elapsed=1.937h · 2026-12-25T00:50:49Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 78.16%, with 4 invalid traces and 2 at the token limit. The ranks generated 6,320,869 tokens. Mean update time was 16.85 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-027_details.md).

## Verify the first-mention and fallback counts for mg4_ddx_anchor_p125_g025 at 400 · 2026-12-25T00:51:52Z

Across the first 400 optimizer updates of mg4_ddx_anchor_p125_g025, 6,159 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 22,118 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0607372 nats. The strict 2-nat ceiling was exceeded on 11/6159 (0.18%). Both terms exceeded their caps on 5/6159 (0.08%). Derm1M contributed 98,442 aligned claims with unit global weight and zero visual pairs. [Details](TASK-027_details.md).

## mg4_ddx_anchor_p125_g025 step=502 elapsed=2.412h · 2026-12-25T01:19:25Z

Verified 502 optimizer updates and 128,512 sampled responses. Mean training accuracy was 78.44%, with 4 invalid traces and 2 at the token limit. The ranks generated 7,931,167 tokens. Mean update time was 16.83 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-027_details.md).

## mg4_ddx_anchor_p125_g025 step=600 elapsed=2.868h · 2026-12-25T01:46:37Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.77%, with 5 invalid traces and 2 at the token limit. The ranks generated 9,469,782 tokens. Mean update time was 16.81 seconds. Highest policy allocation was 33.16 GiB. Status COMPLETED. [Details](TASK-027_details.md).

## Start mg4_ddx_anchor_p125_g025 clinical evaluation · 2026-12-25T01:47:06Z

Seven physical GPUs are processing eight logical evaluation shards for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-027_details.md).

## Pin five MedGemma development adapters · 2026-12-25T01:47:45Z

Five step-600 adapters are committed under 3fc77d21c198c2967456b865327cf77344ae67f0ea4ed25bdb793a0ee48ecc5a. Four supply sealed answers to the same 1,840 screened development questions, verified byte for byte. One will run new inference. The roster was fixed in advance. [Details](TASK-027_details.md).

## Verify the first-mention and fallback counts for mg4_ddx_anchor_p125_g025 at 600 · 2026-12-25T01:48:11Z

Across the first 600 optimizer updates of mg4_ddx_anchor_p125_g025, 11,374 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 39,628 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0388431 nats. The strict 2-nat ceiling was exceeded on 14/11374 (0.12%). Both terms exceeded their caps on 8/11374 (0.07%). Derm1M contributed 145,678 aligned claims with unit global weight and zero visual pairs. [Details](TASK-027_details.md).

## Verify frozen adapter identities for the paired mg4 training comparison · 2026-12-25T01:48:33Z

| Policy | Step | Adapter SHA-256 |
| --- | ---: | ---: |
| mg4_anchor_hybrid_g020 | 250 | 7ad4bafb1437f64d2c7be9ebe3d71b212731882b3731c430ed043a3aaa9d0d97 |
| mg4_anchor_hybrid_g020 | 251 | 67fdccd6afd01e552fbe92a4ea6077cb776798a2d2b8e4d1c9cff6883cc2df3c |
| mg4_anchor_hybrid_g020 | 400 | f8bab7a979cdc1596aa269c142b7a6ab022e5d975d1b8eb17460755775d55412 |
| mg4_anchor_hybrid_g020 | 600 | e5f6a8b659b8325bc11683ad38ab10ed2cb992e1d8b39e44afb1f1f7d455cac8 |
| mg4_anchor_hybrid_g040 | 250 | df288265b1b0a165395519ff47ed5be2616023623b192eff69e06d5a2ad3cf39 |
| mg4_anchor_hybrid_g040 | 251 | e7cc3e0c0b27d76ab94203e6f13f1631458949fe117301a8f0ac12b35ead80a4 |
| mg4_anchor_hybrid_g040 | 400 | 96859bb7f360688acd32f5c0fd8a28541fbf44126d6b92bcd1d68c136270a306 |
| mg4_anchor_hybrid_g040 | 600 | 6c6b4b3bba19f37dfef39fa7b170d4c92d80375c28e4110fba722f78bd2c8fe5 |
| mg4_ddx_anchor_p125_g025 | 150 | 84fa08bb4027987bf9e2c953d2accd98f9de2daa10cc5f965134dfd1758e121b |
| mg4_ddx_anchor_p125_g025 | 600 | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde |
| mg4_outcome_acl_v2 | 600 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 |
| mg4_sonly_ont_v2 | 600 | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | [Details](TASK-027_details.md).

## Replay both process weights on the same training mentions (mg4) · 2026-12-25T01:49:10Z

A negative local credit can coexist with a positive combined advantage. The check below isolates the arithmetic of the two registered process weights on fixed training responses. It keeps the original terminal gate and uses no evaluation scores. It cannot predict how sampling, gradients or accuracy will change under retraining. [Details](TASK-027_details.md).

## Verify score sensitivity by route and polarity for mg4_ddx_anchor_p125_g025 · 2026-12-25T01:49:25Z

In mg4_ddx_anchor_p125_g025 over updates 151–600, the label probability reached 0.999 in 5,364/10,110 active cited edits for sampled diagnoses and 20,672/26,174 for binary findings. The sampled diagnoses made up 22.30% of these two routes' eligible pairs and accounted for 44.33–47.74% of their combined absolute sensitivity to the cited view's output logits, conditional on the recorded scores. These training diagnostics are descriptive and do not measure clinical performance. [Details](TASK-027_details.md).

## Bind six MedGemma-4B adapters to the fixed development contexts · 2026-12-25T01:49:51Z

The archived prompts and both donor texts remain fixed. The six adapters agree with the previously bound training comparison. Binding 82533690e705084995d48f6badaf53e37edb52bad0912d4fd0db008dead0f1a8. [Details](TASK-027_details.md).

## Check matched first and final training mentions for mg4 · 2026-12-25T02:09:47Z

All six readbacks used only training data. The projection retained 141 of 141 assigned responses across 10 distinct training prompts. Each row averages the responses within a prompt, then gives all prompts equal weight. TASK-026 rows use the corresponding source arm on each draw. Each delta compares the same input and edits. ΔP is placebo minus cited probability in percentage points. NLL is in nats. The cap columns give percentage points for differences. The omit-one range shows sensitivity to individual prompts. [Details](TASK-027_details.md).

## Compare MedGemma-4B diagnosis likelihood under fixed development contexts · 2026-12-25T02:14:19Z

In 181 screened Derm7pt development cases, the primary contrasts compare conditional option NLL averaged over the two fixed donor texts within case. A negative difference favors the endpoint. Label NLL equals conditional option NLL plus the negative log of the listed probability mass. All three are in nats. The last two columns show percentages for levels and percentage points for differences. Forced choice uses the option with the lowest NLL. It does not measure generated first answers. [Details](TASK-027_details.md).

## Verify first answers for mg4_ddx_anchor_p125_g025 · 2026-12-25T02:14:54Z

MedGemma-4B with CausalDDx-DDxSpan-p125-g025-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 906 invalid responses and the structured prompt yielded 1. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-027_details.md).

## Start q9_ddx_anchor_p250_g045 · 2026-12-25T02:15:22Z

The 70-hour guard registered q9_ddx_anchor_p250_g045 at 2026-12-25T02:15:17.794991+00:00 with registered training source 2ace519e3baafec10ae1b9ead65ab99f0780e970. The launch revision is 2ace519e3baafec10ae1b9ead65ab99f0780e970. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and a binding coefficient of zero through 200, then 0.045 from 201 through 600. The intact NLL weight inside binding is 0.50. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f. [Details](TASK-027_details.md).

## Pair clinical outcomes for mg4_ddx_anchor_p125_g025 · 2026-12-25T02:15:57Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 9d18761d52a06d08912e093e86a133265ded079d1d450822fd620e031ff95089. [Details](TASK-027_details.md).

## q9_ddx_anchor_p250_g045 step=3 elapsed=0.077h · 2026-12-25T02:20:41Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.25%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,371 tokens. Mean update time was 21.31 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING. [Details](TASK-027_details.md).

## Distinguish changes in first choice from changes in option log loss on development cases · 2026-12-25T02:23:59Z

This follow-up is exploratory. We saw the MedGemma aggregate development result before asking why conditional log loss increased with little change in first choice. We fixed the same analysis for Qwen before its development readback. There is no fitting, checkpoint selection or update. [Details](TASK-027_details.md).

## Account for MedGemma-4B development log loss by paired choice · 2026-12-25T02:25:20Z

This exploratory comparison uses only 181 screened Derm7pt development cases. It counts 362 paired decisions because each case has two fixed donor texts. All scores condition on the five listed options. The first choice is the first maximum in fixed option order. The two percentage columns measure correct first choices and ties at the maximum. [Details](TASK-027_details.md).

## q9_ddx_anchor_p250_g045 step=102 elapsed=0.551h · 2026-12-25T02:49:09Z

Verified 102 optimizer updates and 26,112 sampled responses. Mean training accuracy was 79.81%, with 0 invalid traces and 0 at the token limit. The ranks generated 1,550,945 tokens. Mean update time was 17.33 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-027_details.md).

## q9_ddx_anchor_p250_g045 step=200 elapsed=1.003h · 2026-12-25T03:16:18Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 81.25%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,046,388 tokens. Mean update time was 16.97 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-027_details.md).

## q9_ddx_anchor_p250_g045 step=201 elapsed=1.008h · 2026-12-25T03:16:52Z

Verified 201 optimizer updates and 51,456 sampled responses. Mean training accuracy was 81.25%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,061,538 tokens. Mean update time was 16.96 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-027_details.md).

## Check AdamW across the first active update for q9_ddx_anchor_p250_g045 · 2026-12-25T03:17:56Z

The saved AdamW states on all four ranks agree with the first active update of q9_ddx_anchor_p250_g045 at step 201. Of 58,195,968 FP32 master values, 58,185,410 changed. The relative L2 difference between the observed change and the double-precision AdamW reference was 0.03387%. [Details](TASK-027_details.md).

## q9_ddx_anchor_p250_g045 step=304 elapsed=1.481h · 2026-12-25T03:44:57Z

Verified 304 optimizer updates and 77,824 sampled responses. Mean training accuracy was 81.69%, with 4 invalid traces and 0 at the token limit. The ranks generated 4,648,935 tokens. Mean update time was 16.81 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-027_details.md).

## Acknowledge the five specialty release and queue two CausalDDx-CFBind-only fits · 2026-12-25T04:08:38Z

FEEDBACK-037 keeps TASK-027 training, clinical evaluation and all remaining analyses first. The next fixed evaluation will use both TASK-027 endpoints on RFMiD, BUSI and PathVQA. The Qwen3.5-9B adapter was specified by run and step before completion. We will bind it by verifying the signed step 600 checkpoint, without reading evaluation scores. No specialty inference started during this check. [Details](TASK-027_details.md).

## q9_ddx_anchor_p250_g045 step=400 elapsed=1.921h · 2026-12-25T04:11:18Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 82.26%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,127,736 tokens. Mean update time was 16.72 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING. [Details](TASK-027_details.md).

## Verify the first-mention and fallback counts for q9_ddx_anchor_p250_g045 at 400 · 2026-12-25T04:12:07Z

Across the first 400 optimizer updates of q9_ddx_anchor_p250_g045, 5,870 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 18,115 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0189024 nats. The strict 2-nat ceiling was exceeded on 5/5870 (0.09%). Both terms exceeded their caps on 3/5870 (0.05%). Derm1M contributed 88,973 aligned claims with unit global weight and zero visual pairs. [Details](TASK-027_details.md).

## Standardize the scorecard and reserve the dashboard for completed milestones · 2026-12-25T04:28:04Z

FEEDBACK-038 fixes the public method names. Each backbone has one current CausalDDx policy. Historical comparisons remain in the engineering appendix, including CausalDDx-v1. Occlusion-GRPO uses the image occlusion V-PMI reward. No clinical estimates, training schedules or release identities changed. [Details](TASK-027_details.md).

## q9_ddx_anchor_p250_g045 step=505 elapsed=2.395h · 2026-12-25T04:40:20Z

Verified 505 optimizer updates and 129,280 sampled responses. Mean training accuracy was 82.63%, with 6 invalid traces and 0 at the token limit. The ranks generated 7,729,518 tokens. Mean update time was 16.62 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING. [Details](TASK-027_details.md).

## q9_ddx_anchor_p250_g045 step=600 elapsed=2.824h · 2026-12-25T05:05:34Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 82.97%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,180,810 tokens. Mean update time was 16.56 seconds. Highest policy allocation was 42.60 GiB. Status COMPLETED. [Details](TASK-027_details.md).

## Start q9_ddx_anchor_p250_g045 clinical evaluation · 2026-12-25T05:06:04Z

Seven physical GPUs are processing eight logical evaluation shards for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-027_details.md).

## Pin five Qwen development adapters · 2026-12-25T05:06:47Z

Five step-600 adapters are committed under e170de43968604b90cb916e82a0bb15304b3a961891bc700738ee54f6a51fc34. Four supply sealed answers to the same 1,840 screened development questions, verified byte for byte. One will run new inference. The roster was fixed in advance. [Details](TASK-027_details.md).

## Verify the first-mention and fallback counts for q9_ddx_anchor_p250_g045 at 600 · 2026-12-25T05:07:10Z

Across the first 600 optimizer updates of q9_ddx_anchor_p250_g045, 11,824 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 36,442 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0143604 nats. The strict 2-nat ceiling was exceeded on 10/11824 (0.08%). Both terms exceeded their caps on 7/11824 (0.06%). Derm1M contributed 132,608 aligned claims with unit global weight and zero visual pairs. [Details](TASK-027_details.md).

## Verify frozen adapter identities for the paired q9 training comparison · 2026-12-25T05:07:35Z

| Policy | Step | Adapter SHA-256 |
| --- | ---: | ---: |
| q9_anchor_direct_g045 | 250 | be8509c407a17151205807ccccbdfdbbf8dcce3dc97b0096b5ba3f34a84a637d |
| q9_anchor_direct_g045 | 251 | dfbbb2614870c3a52a85e8b3eec1cab1f55db70d00df1c7c081f3a3177bb2000 |
| q9_anchor_direct_g045 | 400 | dd5ced713b49998545aec7efb75310d6564d02cd2acebba99149bba1ea964c39 |
| q9_anchor_direct_g045 | 600 | 279abcfe4821d08b5616c2c1730b2065a471b11ea203602c530920adb222ca63 |
| q9_anchor_hybrid_g045 | 250 | ddd944fbe5e916b33f9315ad3fa5e1f8abfa8cf9c0cbf98e3da271b677596f94 |
| q9_anchor_hybrid_g045 | 251 | 88802536f1b4c9b1a27eb2ee14a5cca604f28888c126829416bebb8eccbb4ee1 |
| q9_anchor_hybrid_g045 | 400 | b0f951f4527749dde8c10468fd760490452ca1a5465c88597827c441bb7674c0 |
| q9_anchor_hybrid_g045 | 600 | e85718a41c425ffe535874444a59f0a282e9dfae39cb73385ce54ce953ba8be5 |
| q9_ddx_anchor_p250_g045 | 200 | def8fd02ee796e8eda9e8dcdedc2129e71d302c4eed98d635cb5bc81e75f3b14 |
| q9_ddx_anchor_p250_g045 | 600 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 |
| q9_outcome_acl_v2 | 600 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e |
| q9_sonly_ont_v2 | 600 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | [Details](TASK-027_details.md).

## Replay both process weights on the same training mentions (q9) · 2026-12-25T05:08:11Z

A negative local credit can coexist with a positive combined advantage. The check below isolates the arithmetic of the two registered process weights on fixed training responses. It keeps the original terminal gate and uses no evaluation scores. It cannot predict how sampling, gradients or accuracy will change under retraining. [Details](TASK-027_details.md).

## Verify score sensitivity by route and polarity for q9_ddx_anchor_p250_g045 · 2026-12-25T05:08:29Z

In q9_ddx_anchor_p250_g045 over updates 201–600, the label probability reached 0.999 in 4,015/8,244 active cited edits for sampled diagnoses and 2,541/5,342 for binary findings. The sampled diagnoses made up 24.50% of these two routes' eligible pairs and accounted for 43.32–44.90% of their combined absolute sensitivity to the cited view's output logits, conditional on the recorded scores. These training diagnostics are descriptive and do not measure clinical performance. [Details](TASK-027_details.md).

## Bind six Qwen3.5-9B adapters to the fixed development contexts · 2026-12-25T05:08:54Z

The archived prompts and both donor texts remain fixed. The six adapters agree with the previously bound training comparison. Binding e3c2a9f7717577978ae12aab6075c57a036ebb9e71420d3fbf0090ede22c1650. [Details](TASK-027_details.md).

## Compare scheduled training responses with equal lesion weights · 2026-12-25T05:09:19Z

On the same 341 training lesions, Qwen3.5-9B First mention 0.045 minus Direct 0.045 changed training correctness by +0.161 [-0.580, +0.845] percentage points and the fraction of responses with an assigned pair at or below the intact cap by +0.402 [-0.354, +1.130] points, with equal lesion weights. These exploratory comparisons describe one training trajectory per policy. They cannot establish clinical efficacy or isolate the contribution of any single change. [Details](TASK-027_details.md).

## Distinguish citation selection from diagnostic span fallback · 2026-12-25T05:22:10Z

The first diagnostic mention was aligned in every eligible diagnostic pair. At the separate step of choosing a cited finding, MedGemma used 8,720 of 51,002 pairs and Qwen used 4,335 of 48,266 pairs with no positive calibrated candidate. These counts describe training coverage. A nonpositive candidate score gives no ground truth about the assertion. [Details](TASK-027_details.md).

## Check matched first and final training mentions for q9 · 2026-12-25T05:27:46Z

All six readbacks used only training data. The projection retained 176 of 176 assigned responses across 11 distinct training prompts. Each row averages the responses within a prompt, then gives all prompts equal weight. TASK-026 rows use the corresponding source arm on each draw. Each delta compares the same input and edits. ΔP is placebo minus cited probability in percentage points. NLL is in nats. The cap columns give percentage points for differences. The omit-one range shows sensitivity to individual prompts. [Details](TASK-027_details.md).

## Seal all 18,400 first answers on the screened development fold · 2026-12-25T05:30:18Z

Verified 80 logical shards and all five adapters per backbone against the input commitments. Each stored prompt matched its independently reconstructed template. The seal is 0d37013f25733d4921a9d2ecd79231c10caa5008473f0067e7a59e3e2c5fab22. A separate CPU analysis can now join the frozen development references. [Details](TASK-027_details.md).

## Verify the masked development panel and paired intervals · 2026-12-25T05:30:57Z

The 10 fixed policies each returned 1,840 screened development responses. A direct replay and an independent computation verified all 192 estimates and intervals. The clinical leaderboard remains reserved for its prespecified clinical rows. This development analysis did not select a policy or alter training. [Details](TASK-027_details.md).

## Verify first answers for q9_ddx_anchor_p250_g045 · 2026-12-25T05:31:55Z

Qwen3.5-9B with CausalDDx-DDxSpan-p250-g045-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 935 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-027_details.md).

## Verify paired development differences across fixed policies · 2026-12-25T05:32:19Z

The 12 fixed step-600 policies share the same 573 screened development cases. We verified 192 point estimates and 384 paired differences in two implementations. The analysis uses development responses only. It does not rank policies, change parameters or add clinical leaderboard rows. [Details](TASK-027_details.md).

## Compare Qwen3.5-9B diagnosis likelihood under fixed development contexts · 2026-12-25T05:32:53Z

In 181 screened Derm7pt development cases, the primary contrasts compare conditional option NLL averaged over the two fixed donor texts within case. A negative difference favors the endpoint. Label NLL equals conditional option NLL plus the negative log of the listed probability mass. All three are in nats. The last two columns show percentages for levels and percentage points for differences. Forced choice uses the option with the lowest NLL. It does not measure generated first answers. [Details](TASK-027_details.md).

## Audit seven GPU timelines through clinical inference · 2026-12-25T05:33:34Z

Across seven GPUs from 2026-12-24T22:52:01.000Z through the end of clinical inference at 2026-12-25T05:31:25.879Z, the wall-time weighted utilization was 69.21%. The two completed training windows averaged 71.01%. The overall figure includes keepalive periods and time outside the identified jobs. [Details](TASK-027_details.md).

## Pair clinical outcomes for q9_ddx_anchor_p250_g045 · 2026-12-25T05:33:41Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 f9e07b98b6fd257e23c1111ec13615a64e1197371a079675e2f19b8d64567661. [Details](TASK-027_details.md).

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-25T05:34:29Z

Compare each of the two first-mention policies with Outcome-GRPO and CausalDDx-GRPO-only (ontology). Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. Historical CausalDDx-GRPO-only and Outcome-GRPO measurements retain their original file hashes. We retain the same 395 cases for both backbones. There is no model selection. [Details](TASK-027_details.md).

## Bind six policies to the first structured diagnosis responses · 2026-12-25T05:35:24Z

The new policy, CausalDDx-GRPO-only (ontology) and Outcome-GRPO share identical questions within each family. The frozen extraction covers 2,370 case traces. Each reference mapping agrees with the historical assignment. [Details](TASK-027_details.md).

## Replay the saved first-mention training queues · 2026-12-25T05:35:37Z

The queues after MedGemma updates 3, 150, 151, 200 and 400 and Qwen updates 3, 200, 201 and 400 provided the following updates. All 96 prompt occurrences in the three common snapshots matched the signed historical digest. The replay checked the sampled diagnosis against a decode-only tokenizer and independently located its token boundaries by exact prefix equality. It verified the prefix digest, length, assigned citation and signed claim records on the selected responses. Findings and diagnosis fallbacks use jointly encoded direct answers. Each Derm1M claim retained unit information weight and no Derm1M response supplied a counterfactual pair. [Details](TASK-027_details.md).

## Verify training utilization for 2 matched runs · 2026-12-25T05:35:57Z

We isolated 2 training windows on seven devices. Logged wall-clock throughput ranged from 15.20 to 15.45 sampled responses per second across these runs. Clinical and signature inference, compilation before the first update, and preemptible checks outside training are excluded from these windows. [Details](TASK-027_details.md).

## Account for Qwen3.5-9B development log loss by paired choice · 2026-12-25T05:36:50Z

This exploratory comparison uses only 181 screened Derm7pt development cases. It counts 362 paired decisions because each case has two fixed donor texts. All scores condition on the five listed options. The first choice is the first maximum in fixed option order. The two percentage columns measure correct first choices and ties at the maximum. [Details](TASK-027_details.md).

## Separate clinical and concurrent work on the seven devices · 2026-12-25T05:37:03Z

The seven cards averaged 61.03% utilization over the two clinical windows and 73.85% during the clinical child processes themselves. The six devices outside each final shard supplied 2.56218 GPU-hours after their initial ranks exited. Named auxiliary jobs held those devices for 1.85157 GPU-hours, or 72.27% of the available time. Those jobs are reported separately below. [Details](TASK-027_details.md).

## Check literal diagnosis order on sampled training paths including errors · 2026-12-25T05:37:48Z

Common uses identical diagnosis prompt occurrences after updates 3, 200 and 400. All includes each policy's own transition queues. Comparable requires one ordered differential and answer with a recognizable first and final class. Repeated wrong counts wrong final answers already named first. A rescue changes an incorrect first class to the correct final class. A loss changes the correct first class to an incorrect final class. Other switches move between incorrect classes. [Details](TASK-027_details.md).

## Seal the pure text inversion measurements · 2026-12-25T05:39:51Z

The two new policies returned 790 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers. [Details](TASK-027_details.md).

## Seal the own visual intervention measurements · 2026-12-25T05:43:15Z

The two new policies returned 790 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers. [Details](TASK-027_details.md).

## Seal the full visual crossover before scoring · 2026-12-25T05:52:24Z

The eight logical ranks cover all 112 shards. Of 5,530 assigned slots, 5,530 admit interventions. The same edited tensor hashes were verified before and after each decoder change. We reproduced the control self-cell files byte for byte after restoring the old design pointer, including the original tensor hashes. The unit of inference is the lesion. Multiple decoder responses to the same case do not count as independent samples. [Details](TASK-027_details.md).

## Check calibration drift, checklist coverage and fixed-input effects · 2026-12-25T05:53:48Z

Paid SkinCon false-present reward rates were MedGemma CausalDDx-DDxSpan-p125-g025-s2027 271/966 (28.05%), Qwen CausalDDx-DDxSpan-p250-g045-s2027 190/714 (26.61%). Among four comparisons on jointly correct cases, 2/4 Visual ΔP intervals were wholly positive. Each interval describes a fixed pair of policies. The next stage uses the frozen signature tasks. [Details](TASK-027_details.md).

### Polarity of the prespecified cited finding

Visual ΔP uses cited minus placebo gold-probability drop in percentage points. The fixed-input contrast averages the two within-source decoder differences. Both sources must select the same sign for the absent or present stratum. Mixed signs remain separate and contribute to All. The common-correct population is primary. Intervals use 10,000 diagnosis-stratified draws at seed 2027. Missing strata have no estimate. These post hoc slices do not select policies.

| Candidate | Reference | Population | Sign | N | Visual ΔP | Input source | Own diagonal |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 | common_correct | All | 258 | 1.97 [-0.09, 4.02] | 8.04 [4.63, 11.62] | 10.01 [5.98, 14.19] |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 | common_correct | Absent injection | 215 | 2.17 [-0.15, 4.52] | 9.47 [5.51, 13.59] | 11.64 [7.03, 16.39] |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 | common_correct | Present erasure | 4 | -0.27 [-0.80, 0.01] | 0.25 [-0.09, 0.82] | -0.02 [-0.14, 0.07] |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 | common_correct | Mixed | 39 | 1.12 [-2.58, 4.62] | 0.92 [-2.99, 5.38] | 2.03 [-2.59, 7.04] |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 | all_eligible | All | 395 | 1.48 [-0.08, 3.06] | 3.59 [0.97, 6.20] | 5.06 [1.97, 8.23] |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 | all_eligible | Absent injection | 327 | 1.59 [-0.25, 3.38] | 4.73 [1.66, 7.81] | 6.33 [2.67, 9.99] |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 | all_eligible | Present erasure | 4 | -0.27 [-0.80, 0.01] | 0.25 [-0.09, 0.82] | -0.02 [-0.14, 0.07] |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 | all_eligible | Mixed | 64 | 0.99 [-1.56, 3.39] | -2.06 [-6.36, 1.89] | -1.07 [-5.57, 3.61] |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 | concordant | All | 130 | 2.18 [-0.70, 5.08] | 8.90 [3.30, 14.60] | 11.08 [4.54, 17.70] |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 | concordant | Absent injection | 130 | 2.18 [-0.70, 5.08] | 8.90 [3.30, 14.60] | 11.08 [4.54, 17.70] |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 | concordant | Present erasure | 0 | — | — | — |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 | common_correct | All | 266 | 8.02 [5.08, 11.03] | -0.70 [-1.90, 0.30] | 7.32 [4.10, 10.60] |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 | common_correct | Absent injection | 260 | 8.21 [5.14, 11.32] | -0.71 [-1.96, 0.33] | 7.49 [4.11, 10.88] |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 | common_correct | Present erasure | 3 | -0.01 [-0.02, 0.00] | 0.00 [0.00, 0.00] | -0.01 [-0.02, 0.00] |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 | common_correct | Mixed | 3 | 0.14 [0.14, 0.14] | -0.04 [-0.04, -0.04] | 0.10 [0.10, 0.10] |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 | all_eligible | All | 395 | 5.62 [3.32, 7.96] | -0.78 [-1.82, 0.09] | 4.84 [2.36, 7.35] |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 | all_eligible | Absent injection | 387 | 5.72 [3.39, 8.15] | -0.80 [-1.84, 0.10] | 4.92 [2.38, 7.54] |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 | all_eligible | Present erasure | 4 | -0.00 [-0.01, 0.00] | 0.00 [0.00, 0.00] | -0.00 [-0.01, 0.00] |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 | all_eligible | Mixed | 4 | 1.17 [0.10, 3.31] | 0.29 [-0.03, 0.91] | 1.46 [0.08, 4.22] |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 | concordant | All | 187 | 9.38 [5.38, 13.56] | -0.87 [-2.51, 0.48] | 8.51 [4.19, 12.95] |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 | concordant | Absent injection | 186 | 9.43 [5.40, 13.62] | -0.87 [-2.53, 0.48] | 8.56 [4.21, 12.98] |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 | concordant | Present erasure | 1 | -0.00 | 0.00 | -0.00 |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 | concordant | Mixed | 0 | — | — | — |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 | common_correct | All | 286 | -0.98 [-3.33, 1.39] | -1.03 [-3.07, 0.90] | -2.01 [-4.71, 0.60] |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 | common_correct | Absent injection | 157 | 2.90 [0.61, 5.27] | -4.83 [-7.57, -2.38] | -1.92 [-5.23, 1.31] |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 | common_correct | Present erasure | 95 | -6.55 [-11.85, -1.52] | 4.83 [2.30, 7.75] | -1.73 [-6.90, 3.36] |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 | common_correct | Mixed | 34 | -3.36 [-11.45, 4.37] | 0.15 [-8.14, 9.30] | -3.21 [-11.15, 4.62] |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 | all_eligible | All | 395 | -0.97 [-3.09, 1.10] | -0.48 [-2.25, 1.27] | -1.45 [-3.93, 0.97] |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 | all_eligible | Absent injection | 213 | 3.41 [0.97, 5.91] | -3.29 [-5.44, -1.34] | 0.11 [-3.04, 3.18] |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 | all_eligible | Present erasure | 133 | -7.10 [-11.24, -3.08] | 2.61 [-0.05, 5.23] | -4.50 [-8.92, -0.14] |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 | all_eligible | Mixed | 49 | -3.38 [-9.42, 2.27] | 3.40 [-3.78, 10.65] | 0.01 [-6.83, 6.73] |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 | concordant | All | 144 | -0.59 [-3.59, 2.26] | -4.23 [-7.12, -1.63] | -4.81 [-8.46, -1.45] |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 | concordant | Absent injection | 116 | 1.48 [-1.14, 4.10] | -5.79 [-9.31, -2.71] | -4.32 [-8.17, -0.73] |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 | concordant | Present erasure | 28 | -9.14 [-19.26, -0.61] | 2.26 [-0.24, 6.36] | -6.88 [-16.34, 0.98] |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 | common_correct | All | 282 | 2.60 [0.42, 4.81] | -1.25 [-3.36, 0.80] | 1.35 [-1.75, 4.36] |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 | common_correct | Absent injection | 187 | 3.94 [1.66, 6.23] | -2.66 [-4.93, -0.77] | 1.28 [-2.19, 4.50] |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 | common_correct | Present erasure | 73 | -1.72 [-6.76, 3.44] | -0.87 [-4.18, 2.69] | -2.60 [-9.26, 3.87] |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 | common_correct | Mixed | 22 | 5.56 [-0.27, 11.06] | 9.53 [-1.64, 21.31] | 15.09 [3.55, 27.80] |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 | all_eligible | All | 395 | 1.43 [-0.65, 3.52] | -1.40 [-3.07, 0.26] | 0.03 [-2.76, 2.80] |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 | all_eligible | Absent injection | 250 | 3.60 [1.12, 6.13] | -1.68 [-3.44, -0.15] | 1.92 [-1.22, 4.98] |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 | all_eligible | Present erasure | 102 | -2.74 [-7.53, 1.79] | -0.65 [-3.35, 2.14] | -3.40 [-9.12, 2.24] |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 | all_eligible | Mixed | 43 | -1.33 [-6.50, 4.15] | -1.53 [-10.34, 7.21] | -2.86 [-12.00, 6.53] |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 | concordant | All | 157 | 1.17 [-1.19, 3.53] | -2.40 [-4.65, -0.40] | -1.23 [-4.76, 1.96] |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 | concordant | Absent injection | 132 | 1.85 [-0.68, 4.52] | -2.67 [-4.94, -0.66] | -0.82 [-4.26, 2.49] |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 | concordant | Present erasure | 25 | -2.40 [-8.33, 3.44] | -0.99 [-7.94, 6.20] | -3.39 [-14.70, 6.03] |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 | concordant | Mixed | 0 | — | — | — |

Text inversion reverses all closed claims. The strata use the original sign of the first unambiguous cited finding. They describe the trace and cannot isolate an individual text edit. No unambiguous finding means Unassigned.

| Policy | Population | Original sign | N | CoT Flip Rate (%) |
| --- | --- | --- | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | all_text | All | 395 | 35.19 [30.89, 39.75] |
| mg4_ddx_anchor_p125_g025 | all_text | Absent | 390 | 35.38 [31.03, 40.00] |
| mg4_ddx_anchor_p125_g025 | all_text | Present | 5 | 20.00 [0.00, 60.00] |
| mg4_ddx_anchor_p125_g025 | all_text | Unassigned | 0 | — |
| mg4_ddx_anchor_p125_g025 | correct_text | All | 275 | 40.73 [35.64, 45.82] |
| mg4_ddx_anchor_p125_g025 | correct_text | Absent | 271 | 41.33 [36.16, 46.49] |
| mg4_ddx_anchor_p125_g025 | correct_text | Present | 4 | 0.00 [0.00, 0.00] |
| mg4_ddx_anchor_p125_g025 | correct_text | Unassigned | 0 | — |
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
| q9_ddx_anchor_p250_g045 | all_text | All | 395 | 29.87 [25.32, 34.43] |
| q9_ddx_anchor_p250_g045 | all_text | Absent | 257 | 40.08 [34.24, 45.91] |
| q9_ddx_anchor_p250_g045 | all_text | Present | 138 | 10.87 [5.80, 15.94] |
| q9_ddx_anchor_p250_g045 | all_text | Unassigned | 0 | — |
| q9_ddx_anchor_p250_g045 | correct_text | All | 298 | 26.85 [22.15, 31.88] |
| q9_ddx_anchor_p250_g045 | correct_text | Absent | 196 | 35.20 [29.08, 41.84] |
| q9_ddx_anchor_p250_g045 | correct_text | Present | 102 | 10.78 [4.90, 16.67] |
| q9_ddx_anchor_p250_g045 | correct_text | Unassigned | 0 | — |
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

## Link structured first answers to volunteered checklist coverage · 2026-12-25T05:54:52Z

These are retrospective counts at the fixed endpoints. With the ontology CausalDDx-GRPO-only reference, Qwen CausalDDx missed 13 additional DDI malignancies and recovered none. It corrected 49 benign errors and introduced two. MedGemma CausalDDx recovered 12 malignancies and lost four. On unseen SkinCon concepts, MedGemma reduced false alarms from 1,385 to 609 and true positives from 71 to 59. Qwen increased true positives from 48 to 69 and false alarms from 115 to 203. The direction of the change depends on the endpoint and the reference. The MedGemma comparisons depend on the control version. Historical structured first answers exceed the current point estimates on DDI BAcc, Derm7pt melanoma recall and IU-Xray negative specificity. We restrict comparative claims to the named references. [Details](TASK-027_details.md).

## Bind the in-domain adapters and twelve sealed reference policies · 2026-12-25T05:55:25Z

The two new adapters add 10,744 leading questions and 8,102 intact risk records. Twelve prior policies contribute 576 files containing 113,076 responses. Each reused file and its original metadata must match the archived seal byte for byte. Both inference suites use the same original questions, option strings, protected input order and visual editors. Only new adapters can enter the inference pool. [Details](TASK-027_details.md).

## Seal both signature suites before reference joins · 2026-12-25T06:12:46Z

All 672 logical files and their metadata passed independent source and prompt reconstruction. The 96 new files and 576 sealed references contain 75,208 first responses and 56,714 risk records. The worker measured 2,844 candidate intervention pairs before any correctness filter. 0 edited tensors equaled their originals. Counts after clinical eligibility may be much smaller. [Details](TASK-027_details.md).

## Bind the numerical comparison to the sealed C2 requests · 2026-12-25T06:13:26Z

The signed C2 seal b3b6baa0ccde6e583e5709ee16ff8ff024fd0fd09a0b62695c2f32a6cf94376b fixes the original contexts and intervention tensors. The secondary design binds all seven MedGemma policies, three source datasets and eight logical shards to independent BF16 and FP32 replay. The two precision modes must agree on 4,051 projected image digests, with 28,357 intact scores in each mode. [Details](TASK-027_details.md).

## Verify the leading-suggestion and retrospective risk estimates · 2026-12-25T06:14:41Z

The deterministic replay matched the statistical file byte for byte. A separate calculation checked 3,900 point estimates with 3,900 available intervals. Maximum absolute difference was 4.108e-15. The 241 lesions without the three major checklist criteria include 229 non-melanomas and 12 melanomas. Under the named risk categories there are 182 named benign, 25 named malignant and 34 other diagnoses. See the signature tables at the top of the report. [Details](TASK-027_details.md).

## Audit seven GPU timelines through analysis · 2026-12-25T06:20:54Z

Across seven GPUs from 2026-12-24T22:52:01.000Z through the end of analysis at 2026-12-25T06:19:50.841Z, the wall-time weighted utilization was 66.43%. The two completed training windows averaged 71.01%. The overall figure includes keepalive periods and time outside the identified jobs. [Details](TASK-027_details.md).

## Seal both secondary decoder replays before the clinical join · 2026-12-25T06:21:32Z

Verified 336 shard files and their metadata, covering 28,357 intact scores and 1,055 candidate edits per mode. The visual projections matched across policies and precisions. Each replay matched the primary answer tokens, observations and any edited tensors. Clinical eligibility will be checked in the separate reference join. [Details](TASK-027_details.md).

## Verify the within-policy MedGemma precision comparisons · 2026-12-25T06:23:37Z

Across 28,357 MedGemma policy and image combinations, the top option differed from the original BF16 run on 0 BF16 repeats and 158 upcast runs. Mean absolute risk differences were 0 and 0.4941 percentage points, respectively. Every primary BF16 curve and all eligible BF16 escalation estimates matched the main tables. All comparisons reuse the same cases within each policy. The original BF16 analysis remains primary. [Details](TASK-027_details.md).

## Audit GPU utilization across the recorded windows · 2026-12-25T06:23:57Z

From 2026-12-24T22:52:01.827Z through 2026-12-25T06:23:58.297Z the seven devices averaged 41.29–80.78% utilization per card. The supervisor, sampler and preemptible guard have PIDs 759550, 1903 and 3131. Guard mode at the last poll was keepalive. No optimizer step is inferred from telemetry. [Details](TASK-027_details.md).

## Verify 48 clinical rows and both 14-policy signature suites · 2026-12-25T06:24:25Z

The two first-mention policies completed 1,200 updates and 307,200 sampled training responses on a fixed seed-2027 order. They used 99,268 paired interventions and zero Derm1M edits. The signed route tables separate aligned diagnoses, diagnosis fallbacks and binary findings. They also report both cap exceedances with pair-weighted denominators.

The clinical record covers 156,604 first answers in 112 shards, 48 new rows and seven paired comparisons. The visual crossover includes 14 cells, 5,530 slots and 112 shards. The sealed signature analysis covers 75,208 leading questions and 56,714 risk records across fourteen policies. The independent calculation checked 3,900 estimates. All 204 control-panel estimates and interval sets agreed with the earlier archive. Of 672 signature files, 576 came from the sealed archive. The additional MedGemma arithmetic checks cover 28,357 requests per mode across 336 files, of which 288 were reused. BF16 remains primary. No API calls were made.

Each step-600 snapshot passed a second CPU check against the previously registered digest. We retain the four FP32 optimizer partitions, BF16 adapter and four rank RNG states. All 2,304 responses in the nine sampled training queues passed replay. The estimation intervals condition on the fitted weights. Repeated evaluation does not make these benchmarks prospective. The report includes every assigned policy and makes no test-based selection.

| Policy | Pairs | Derm1M pairs | Adapter SHA-256 | Step-600 snapshot SHA-256 |
| --- | ---: | ---: | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | 51002 | 0 | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 904d0e1c6b23fc3ed8864da2ae42aa5421d5c4232df8250f5db32d210cab5a40 |
| q9_ddx_anchor_p250_g045 | 48266 | 0 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 2190e94e0da269c4bbae5095843f5b1d57b1e8ff9bebce7f99c10744032b2c63 |
