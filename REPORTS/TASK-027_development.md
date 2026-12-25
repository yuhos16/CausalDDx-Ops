# CausalDDx · Screened development comparison

**All six TASK-026 and TASK-027 adapters and six controls have completed the development comparison. The TASK-026 results below match the previous release exactly.**

This internal handoff contains development estimates and adapter identities only. The fixed row order follows the registered plan. Occlusion-GRPO uses the image occlusion V-PMI reward. CausalDDx-GRPO-only uses the ontology reward. The controller fixed both CausalDDx endpoints before this comparison.

## Reading the tables

Each policy answered the same 1,840 questions from 573 screened cases at step 600. The first structured answer counts. An invalid response stays in its original class and counts as an error. Point estimates are percentages. Differences are the candidate minus the specified control in percentage points, with paired 95% percentile intervals in brackets.

The 181 Derm7pt lesions include 56 melanomas, 88 nevi, 7 basal cell carcinomas, 8 seborrheic keratoses and 22 other diagnoses. BAcc averages recall over those five classes. Each lesion also contributes seven checklist questions. SkinCon covers 301 seen-concept questions. IU-Xray covers 91 questions with just 13 positive findings. This reused fold offers no estimate of performance on unseen SkinCon concepts or other specialties.

The same 10,000 bootstrap draws at seed 2027 apply across policies. Resampling is stratified by diagnosis for Derm7pt, keeping each lesion's checklist together, and by finding polarity elsewhere. Intervals are marginal and unadjusted for multiple comparisons. A difference spanning zero leaves the direction uncertain. Different training configurations can change several factors together.

## MedGemma-4B

### Derm7pt diagnosis

| Policy | Acc | BAcc | Macro-F1 | Melanoma sens. | Invalid across 1,840 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Outcome-GRPO | 67.96 | 60.58 | 54.85 | 51.79 | 0 |
| Occlusion-GRPO | 67.40 | 57.24 | 51.73 | 58.93 | 32 |
| CausalDDx-GRPO-only | 70.72 | 61.92 | 58.20 | 62.50 | 0 |
| CausalDDx | 70.17 | 56.01 | 56.54 | 66.07 | 1 |

### Finding verification

| Policy | Checklist Pos. F1 | Neg. Spec. | SkinCon Pos. F1 | Neg. Spec. | IU-Xray Pos. F1 | Neg. Spec. |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Outcome-GRPO | 52.56 | 88.37 | 87.36 | 88.96 | 88.00 | 98.72 |
| Occlusion-GRPO | 43.82 | 88.81 | 86.23 | 88.34 | 78.26 | 98.72 |
| CausalDDx-GRPO-only | 50.77 | 89.56 | 88.00 | 90.18 | 88.00 | 98.72 |
| CausalDDx | 44.24 | 91.28 | 86.64 | 88.34 | 88.00 | 98.72 |

### Paired changes in diagnosis

Melanoma gains count cases correct only for the candidate. Losses count cases correct only for the control.

| Candidate | Control | Δ BAcc | Δ melanoma sens. | Gains / losses |
| --- | --- | ---: | ---: | ---: |
| CausalDDx | Outcome-GRPO | -4.58 [-13.02, +3.83] | +14.29 [+5.36, +25.00] | 8 / 0 |
| CausalDDx | Occlusion-GRPO | -1.23 [-10.62, +8.25] | +7.14 [+1.79, +14.29] | 4 / 0 |
| CausalDDx | CausalDDx-GRPO-only | -5.91 [-13.44, +0.58] | +3.57 [0.00, +8.93] | 2 / 0 |

### Paired changes in findings

Each cell gives Δ Pos. F1 followed by Δ Neg. Spec.

| Candidate | Control | Checklist | SkinCon | IU-Xray |
| --- | --- | ---: | ---: | ---: |
| CausalDDx | Outcome-GRPO | -8.32 [-12.33, -4.69] · +2.91 [+1.69, +4.15] | -0.72 [-2.36, +0.81] · -0.61 [-1.84, 0.00] | 0.00 [0.00, 0.00] · 0.00 [0.00, 0.00] |
| CausalDDx | Occlusion-GRPO | +0.42 [-3.68, +4.31] · +2.48 [+1.09, +3.96] | +0.41 [-0.97, +1.93] · 0.00 [-2.45, +2.45] | +9.74 [-4.19, +28.04] · 0.00 [-3.85, +3.85] |
| CausalDDx | CausalDDx-GRPO-only | -6.53 [-10.56, -2.58] · +1.72 [+0.53, +2.94] | -1.36 [-3.22, +0.28] · -1.84 [-4.29, 0.00] | 0.00 [0.00, 0.00] · 0.00 [0.00, 0.00] |

### Sensitivity to repeated image views

Five lesions used the same image twice. The restricted comparison retains 176 lesions, including 54 melanomas, and 1,232 checklist questions.

| Candidate | Control | Δ BAcc | Δ melanoma sens. | Δ checklist Pos. F1 |
| --- | --- | ---: | ---: | ---: |
| CausalDDx | Outcome-GRPO | -4.19 [-12.77, +4.24] | +14.81 [+5.56, +24.07] | -8.44 [-12.53, -4.65] |
| CausalDDx | Occlusion-GRPO | -0.61 [-10.03, +9.00] | +7.41 [+1.85, +14.81] | +0.14 [-3.91, +4.03] |
| CausalDDx | CausalDDx-GRPO-only | -6.03 [-13.69, +0.51] | +3.70 [0.00, +9.26] | -6.80 [-10.96, -2.85] |

## Qwen3.5-9B

### Derm7pt diagnosis

| Policy | Acc | BAcc | Macro-F1 | Melanoma sens. | Invalid across 1,840 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Outcome-GRPO | 70.72 | 61.30 | 57.64 | 57.14 | 0 |
| Occlusion-GRPO | 70.72 | 59.29 | 55.58 | 60.71 | 0 |
| CausalDDx-GRPO-only | 66.85 | 56.79 | 51.85 | 60.71 | 0 |
| CausalDDx | 72.38 | 62.08 | 62.41 | 57.14 | 0 |

### Finding verification

| Policy | Checklist Pos. F1 | Neg. Spec. | SkinCon Pos. F1 | Neg. Spec. | IU-Xray Pos. F1 | Neg. Spec. |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Outcome-GRPO | 64.15 | 88.05 | 88.57 | 88.96 | 91.67 | 100.00 |
| Occlusion-GRPO | 66.49 | 81.70 | 88.50 | 86.50 | 91.67 | 100.00 |
| CausalDDx-GRPO-only | 58.64 | 92.79 | 89.05 | 91.41 | 91.67 | 100.00 |
| CausalDDx | 62.06 | 90.20 | 89.68 | 89.57 | 91.67 | 100.00 |

### Paired changes in diagnosis

Melanoma gains count cases correct only for the candidate. Losses count cases correct only for the control.

| Candidate | Control | Δ BAcc | Δ melanoma sens. | Gains / losses |
| --- | --- | ---: | ---: | ---: |
| CausalDDx | Outcome-GRPO | +0.78 [-6.17, +6.27] | 0.00 [-5.36, +5.36] | 1 / 1 |
| CausalDDx | Occlusion-GRPO | +2.79 [-5.19, +10.55] | -3.57 [-8.93, 0.00] | 0 / 2 |
| CausalDDx | CausalDDx-GRPO-only | +5.29 [-3.51, +14.09] | -3.57 [-10.71, +3.57] | 1 / 3 |

### Paired changes in findings

Each cell gives Δ Pos. F1 followed by Δ Neg. Spec.

| Candidate | Control | Checklist | SkinCon | IU-Xray |
| --- | --- | ---: | ---: | ---: |
| CausalDDx | Outcome-GRPO | -2.09 [-5.13, +0.58] · +2.15 [+1.08, +3.29] | +1.11 [-0.32, +2.78] · +0.61 [-1.23, +2.45] | 0.00 [0.00, 0.00] · 0.00 [0.00, 0.00] |
| CausalDDx | Occlusion-GRPO | -4.43 [-8.09, -0.94] · +8.50 [+6.63, +10.47] | +1.18 [-0.72, +3.11] · +3.07 [+0.61, +6.13] | 0.00 [0.00, 0.00] · 0.00 [0.00, 0.00] |
| CausalDDx | CausalDDx-GRPO-only | +3.42 [+0.98, +5.88] · -2.58 [-3.65, -1.61] | +0.63 [-1.43, +2.78] · -1.84 [-4.91, +0.61] | 0.00 [0.00, 0.00] · 0.00 [0.00, 0.00] |

### Sensitivity to repeated image views

Five lesions used the same image twice. The restricted comparison retains 176 lesions, including 54 melanomas, and 1,232 checklist questions.

| Candidate | Control | Δ BAcc | Δ melanoma sens. | Δ checklist Pos. F1 |
| --- | --- | ---: | ---: | ---: |
| CausalDDx | Outcome-GRPO | -0.75 [-7.43, +4.58] | 0.00 [-5.56, +5.56] | -2.10 [-5.14, +0.61] |
| CausalDDx | Occlusion-GRPO | +1.23 [-6.45, +8.78] | -3.70 [-9.26, 0.00] | -4.33 [-8.16, -0.91] |
| CausalDDx | CausalDDx-GRPO-only | +3.45 [-5.25, +12.14] | -3.70 [-11.11, +3.70] | +3.42 [+1.02, +5.92] |

## Historical comparisons

The archived configurations below use the same development questions, contrasts, units and resampling rules as the headline tables.

### MedGemma-4B · Derm7pt diagnosis

| Policy | Acc | BAcc | Macro-F1 | Melanoma sens. | Invalid across 1,840 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Historical · Hybrid 0.020 | 63.54 | 56.59 | 51.63 | 50.00 | 1 |
| Historical · Hybrid 0.040 | 65.19 | 58.21 | 51.33 | 53.57 | 2 |

### MedGemma-4B · Finding verification

| Policy | Checklist Pos. F1 | Neg. Spec. | SkinCon Pos. F1 | Neg. Spec. | IU-Xray Pos. F1 | Neg. Spec. |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Historical · Hybrid 0.020 | 45.95 | 92.36 | 86.64 | 88.34 | 88.00 | 98.72 |
| Historical · Hybrid 0.040 | 49.29 | 90.64 | 87.68 | 89.57 | 91.67 | 100.00 |

### MedGemma-4B · Paired changes in diagnosis

| Candidate | Control | Δ BAcc | Δ melanoma sens. | Gains / losses |
| --- | --- | ---: | ---: | ---: |
| Historical · Hybrid 0.020 | Outcome-GRPO | -3.99 [-8.47, +0.16] | -1.79 [-10.71, +5.36] | 2 / 3 |
| Historical · Hybrid 0.020 | Occlusion-GRPO | -0.65 [-6.01, +5.84] | -8.93 [-17.86, 0.00] | 1 / 6 |
| Historical · Hybrid 0.020 | CausalDDx-GRPO-only | -5.32 [-11.49, +2.08] | -12.50 [-21.43, -5.31] | 0 / 7 |
| Historical · Hybrid 0.040 | Outcome-GRPO | -2.37 [-6.49, +1.62] | +1.79 [-5.36, +8.93] | 3 / 2 |
| Historical · Hybrid 0.040 | Occlusion-GRPO | +0.97 [-4.84, +7.86] | -5.36 [-16.07, +5.36] | 3 / 6 |
| Historical · Hybrid 0.040 | CausalDDx-GRPO-only | -3.70 [-9.64, +3.80] | -8.93 [-17.86, -1.79] | 0 / 5 |

### MedGemma-4B · Paired changes in findings

| Candidate | Control | Checklist | SkinCon | IU-Xray |
| --- | --- | ---: | ---: | ---: |
| Historical · Hybrid 0.020 | Outcome-GRPO | -6.61 [-10.85, -2.75] · +3.98 [+2.31, +5.73] | -0.72 [-2.38, +0.80] · -0.61 [-1.84, 0.00] | 0.00 [0.00, 0.00] · 0.00 [0.00, 0.00] |
| Historical · Hybrid 0.020 | Occlusion-GRPO | +2.13 [-1.44, +5.36] · +3.55 [+2.05, +5.17] | +0.41 [-0.96, +1.93] · 0.00 [-2.45, +2.45] | +9.74 [-4.19, +28.04] · 0.00 [-3.85, +3.85] |
| Historical · Hybrid 0.020 | CausalDDx-GRPO-only | -4.82 [-8.95, -0.91] · +2.80 [+1.30, +4.29] | -1.36 [-2.84, -0.31] · -1.84 [-4.29, 0.00] | 0.00 [0.00, 0.00] · 0.00 [0.00, 0.00] |
| Historical · Hybrid 0.040 | Outcome-GRPO | -3.27 [-7.37, +0.69] · +2.26 [+0.83, +3.74] | +0.32 [-0.91, +1.65] · +0.61 [0.00, +1.84] | +3.67 [0.00, +10.29] · +1.28 [0.00, +3.85] |
| Historical · Hybrid 0.040 | Occlusion-GRPO | +5.47 [+1.48, +9.27] · +1.83 [+0.33, +3.51] | +1.45 [-0.32, +3.39] · +1.23 [-1.84, +4.29] | +13.41 [0.00, +30.77] · +1.28 [0.00, +3.85] |
| Historical · Hybrid 0.040 | CausalDDx-GRPO-only | -1.48 [-5.55, +2.55] · +1.08 [-0.33, +2.60] | -0.32 [-1.38, +0.65] · -0.61 [-2.47, +1.23] | +3.67 [0.00, +10.29] · +1.28 [0.00, +3.85] |

### MedGemma-4B · Sensitivity to repeated image views

| Candidate | Control | Δ BAcc | Δ melanoma sens. | Δ checklist Pos. F1 |
| --- | --- | ---: | ---: | ---: |
| Historical · Hybrid 0.020 | Outcome-GRPO | -4.44 [-9.33, +0.29] | -1.85 [-11.11, +5.56] | -6.77 [-11.13, -2.66] |
| Historical · Hybrid 0.020 | Occlusion-GRPO | -0.86 [-6.43, +5.82] | -9.26 [-18.52, 0.00] | +1.81 [-1.71, +5.03] |
| Historical · Hybrid 0.020 | CausalDDx-GRPO-only | -6.28 [-12.81, +1.40] | -12.96 [-22.22, -5.56] | -5.13 [-9.43, -1.22] |
| Historical · Hybrid 0.040 | Outcome-GRPO | -2.64 [-7.17, +1.85] | +1.85 [-5.56, +9.26] | -3.22 [-7.33, +0.83] |
| Historical · Hybrid 0.040 | Occlusion-GRPO | +0.93 [-5.09, +8.01] | -5.56 [-16.67, +5.56] | +5.36 [+1.47, +9.06] |
| Historical · Hybrid 0.040 | CausalDDx-GRPO-only | -4.49 [-10.70, +2.81] | -9.26 [-18.52, -1.85] | -1.58 [-5.70, +2.44] |

### Qwen3.5-9B · Derm7pt diagnosis

| Policy | Acc | BAcc | Macro-F1 | Melanoma sens. | Invalid across 1,840 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Historical · Direct 0.045 | 72.38 | 62.53 | 60.21 | 55.36 | 0 |
| Historical · Hybrid 0.045 | 71.82 | 60.71 | 58.77 | 55.36 | 0 |

### Qwen3.5-9B · Finding verification

| Policy | Checklist Pos. F1 | Neg. Spec. | SkinCon Pos. F1 | Neg. Spec. | IU-Xray Pos. F1 | Neg. Spec. |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Historical · Direct 0.045 | 59.56 | 91.71 | 88.89 | 89.57 | 91.67 | 100.00 |
| Historical · Hybrid 0.045 | 57.71 | 93.65 | 89.21 | 90.18 | 91.67 | 100.00 |

### Qwen3.5-9B · Paired changes in diagnosis

| Candidate | Control | Δ BAcc | Δ melanoma sens. | Gains / losses |
| --- | --- | ---: | ---: | ---: |
| Historical · Direct 0.045 | Outcome-GRPO | +1.23 [-0.62, +3.60] | -1.79 [-5.36, 0.00] | 0 / 1 |
| Historical · Direct 0.045 | Occlusion-GRPO | +3.25 [-0.97, +9.19] | -5.36 [-12.50, 0.00] | 0 / 3 |
| Historical · Direct 0.045 | CausalDDx-GRPO-only | +5.75 [-0.19, +12.82] | -5.36 [-12.50, 0.00] | 0 / 3 |
| Historical · Hybrid 0.045 | Outcome-GRPO | -0.58 [-6.59, +3.96] | -1.79 [-5.36, 0.00] | 0 / 1 |
| Historical · Hybrid 0.045 | Occlusion-GRPO | +1.43 [-1.20, +4.51] | -5.36 [-12.50, 0.00] | 0 / 3 |
| Historical · Hybrid 0.045 | CausalDDx-GRPO-only | +3.93 [-0.81, +10.19] | -5.36 [-12.50, 0.00] | 0 / 3 |

### Qwen3.5-9B · Paired changes in findings

| Candidate | Control | Checklist | SkinCon | IU-Xray |
| --- | --- | ---: | ---: | ---: |
| Historical · Direct 0.045 | Outcome-GRPO | -4.59 [-8.26, -1.30] · +3.66 [+2.26, +5.22] | +0.32 [-1.58, +2.21] · +0.61 [-1.23, +2.45] | 0.00 [0.00, 0.00] · 0.00 [0.00, 0.00] |
| Historical · Direct 0.045 | Occlusion-GRPO | -6.93 [-11.21, -2.84] · +10.01 [+7.84, +12.31] | +0.39 [-1.81, +2.54] · +3.07 [+0.61, +6.13] | 0.00 [0.00, 0.00] · 0.00 [0.00, 0.00] |
| Historical · Direct 0.045 | CausalDDx-GRPO-only | +0.92 [-1.56, +3.47] · -1.08 [-1.91, -0.32] | -0.16 [-2.48, +2.20] · -1.84 [-4.91, +0.61] | 0.00 [0.00, 0.00] · 0.00 [0.00, 0.00] |
| Historical · Hybrid 0.045 | Outcome-GRPO | -6.44 [-10.52, -2.69] · +5.60 [+4.04, +7.30] | +0.64 [-1.34, +2.68] · +1.23 [-1.23, +3.68] | 0.00 [0.00, 0.00] · 0.00 [0.00, 0.00] |
| Historical · Hybrid 0.045 | Occlusion-GRPO | -8.79 [-13.58, -4.18] · +11.95 [+9.65, +14.36] | +0.71 [-1.53, +2.95] · +3.68 [+1.23, +6.75] | 0.00 [0.00, 0.00] · 0.00 [0.00, 0.00] |
| Historical · Hybrid 0.045 | CausalDDx-GRPO-only | -0.93 [-3.88, +1.86] · +0.86 [0.00, +1.72] | +0.16 [-2.13, +2.45] · -1.23 [-3.68, +1.23] | 0.00 [0.00, 0.00] · 0.00 [0.00, 0.00] |

### Qwen3.5-9B · Sensitivity to repeated image views

| Candidate | Control | Δ BAcc | Δ melanoma sens. | Δ checklist Pos. F1 |
| --- | --- | ---: | ---: | ---: |
| Historical · Direct 0.045 | Outcome-GRPO | +1.36 [-0.60, +4.07] | -1.85 [-5.56, 0.00] | -4.74 [-8.43, -1.42] |
| Historical · Direct 0.045 | Occlusion-GRPO | +3.35 [-0.94, +9.26] | -5.56 [-12.96, 0.00] | -6.97 [-11.37, -2.88] |
| Historical · Direct 0.045 | CausalDDx-GRPO-only | +5.56 [-0.38, +12.69] | -5.56 [-12.96, 0.00] | +0.79 [-1.69, +3.30] |
| Historical · Hybrid 0.045 | Outcome-GRPO | -1.36 [-7.19, +3.01] | -1.85 [-5.56, 0.00] | -6.83 [-10.96, -3.03] |
| Historical · Hybrid 0.045 | Occlusion-GRPO | +0.62 [-1.68, +3.47] | -5.56 [-12.96, 0.00] | -9.06 [-13.93, -4.55] |
| Historical · Hybrid 0.045 | CausalDDx-GRPO-only | +2.84 [-1.71, +8.80] | -5.56 [-12.96, 0.00] | -1.30 [-4.26, +1.43] |

## Engineering appendix · Adapter identities

Every digest below was checked against the development binding and the local step-600 adapter. Direct scores the diagnosis immediately after the answer tag. Hybrid puts the answer tag after the sampled observations. First mention scores the first literal occurrence of the reference diagnosis in the sampled differential when it can be aligned, with a direct fallback. All three use a direct prefix for binary findings. The number following a route is its active counterfactual weight. MedGemma first mention uses process weight 0.125. The remaining full configurations use 0.25.

| Backbone | Configuration | Step-600 run | Adapter SHA-256 |
| --- | --- | --- | ---: |
| MedGemma-4B | Historical · Hybrid 0.020 | `mg4_anchor_hybrid_g020` | `e5f6a8b659b8325bc11683ad38ab10ed2cb992e1d8b39e44afb1f1f7d455cac8` |
| MedGemma-4B | Historical · Hybrid 0.040 | `mg4_anchor_hybrid_g040` | `6c6b4b3bba19f37dfef39fa7b170d4c92d80375c28e4110fba722f78bd2c8fe5` |
| MedGemma-4B | CausalDDx | `mg4_ddx_anchor_p125_g025` | `088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde` |
| Qwen3.5-9B | Historical · Direct 0.045 | `q9_anchor_direct_g045` | `279abcfe4821d08b5616c2c1730b2065a471b11ea203602c530920adb222ca63` |
| Qwen3.5-9B | Historical · Hybrid 0.045 | `q9_anchor_hybrid_g045` | `e85718a41c425ffe535874444a59f0a282e9dfae39cb73385ce54ce953ba8be5` |
| Qwen3.5-9B | CausalDDx | `q9_ddx_anchor_p250_g045` | `2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7` |

## Verification

The source archive contains 192 point estimates and 384 paired differences. Two implementations verified the original results. The tables here focus on the registered controls. Every estimate comes from the screened development fold.

| Receipt | SHA-256 |
| --- | ---: |
| Development plan | `c86652c77b62fde134b93561a331926132d2fada0c4d3d24596a5182b882305c` |
| Whole-case screen | `27f8c8ca95f3a8151ab672a879a270001a0e5bf7202448b1a3fa13e564c773be` |
| Question projection | `18b91954b02635d52c6efec6702bde7e61c9f45ff7e56852872264f682e11940` |
| Estimates | `f970d3b1141aa58d374f89048f9ee6268267e1a0634cc60971bb6dee03b22c78` |
| Independent check | `8d9add502002d1d2ee31847dc632a40897849332b650fa3c3db7cd0cefa10777` |
