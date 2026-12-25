# CausalDDx · Screened development comparison

**The four TASK-026 adapters and six controls have completed the development comparison. The two TASK-027 adapters are pending. Both sets of first answers must be sealed together before the new development labels are joined.**

This internal handoff contains development estimates and adapter identities only. The fixed row order follows the registered plan. The comparison leaves model selection and transfer authorization to the controller.

## Reading the tables

Each policy answered the same 1,840 questions from 573 screened cases at step 600. The first structured answer counts. An invalid response stays in its original class and counts as an error. Point estimates are percentages. Differences are the candidate minus the specified control in percentage points, with paired 95% percentile intervals in brackets.

The 181 Derm7pt lesions include 56 melanomas, 88 nevi, 7 basal cell carcinomas, 8 seborrheic keratoses and 22 other diagnoses. BAcc averages recall over those five classes. Each lesion also contributes seven checklist questions. SkinCon covers 301 seen-concept questions. IU-Xray covers 91 questions with just 13 positive findings. This reused fold offers no estimate of performance on unseen SkinCon concepts or other specialties.

The same 10,000 bootstrap draws at seed 2027 apply across policies. Resampling is stratified by diagnosis for Derm7pt, keeping each lesion's checklist together, and by finding polarity elsewhere. Intervals are marginal and unadjusted for multiple comparisons. A difference spanning zero leaves the direction uncertain. Different training configurations can change several factors together.

## MedGemma-4B

### Derm7pt diagnosis

| Policy | Acc | BAcc | Macro-F1 | Melanoma sens. | Invalid across 1,840 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Outcome-GRPO | 67.96 | 60.58 | 54.85 | 51.79 | 0 |
| Occlusion-VPMI-GRPO | 67.40 | 57.24 | 51.73 | 58.93 | 32 |
| CausalDDx-GRPO-only (ontology) | 70.72 | 61.92 | 58.20 | 62.50 | 0 |
| CausalDDx · Hybrid 0.020 | 63.54 | 56.59 | 51.63 | 50.00 | 1 |
| CausalDDx · Hybrid 0.040 | 65.19 | 58.21 | 51.33 | 53.57 | 2 |

### Finding verification

| Policy | Checklist Pos. F1 | Neg. Spec. | SkinCon Pos. F1 | Neg. Spec. | IU-Xray Pos. F1 | Neg. Spec. |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Outcome-GRPO | 52.56 | 88.37 | 87.36 | 88.96 | 88.00 | 98.72 |
| Occlusion-VPMI-GRPO | 43.82 | 88.81 | 86.23 | 88.34 | 78.26 | 98.72 |
| CausalDDx-GRPO-only (ontology) | 50.77 | 89.56 | 88.00 | 90.18 | 88.00 | 98.72 |
| CausalDDx · Hybrid 0.020 | 45.95 | 92.36 | 86.64 | 88.34 | 88.00 | 98.72 |
| CausalDDx · Hybrid 0.040 | 49.29 | 90.64 | 87.68 | 89.57 | 91.67 | 100.00 |

### Paired changes in diagnosis

Melanoma gains count cases correct only for the candidate. Losses count cases correct only for the control.

| Candidate | Control | Δ BAcc | Δ melanoma sens. | Gains / losses |
| --- | --- | ---: | ---: | ---: |
| CausalDDx · Hybrid 0.020 | Outcome-GRPO | -3.99 [-8.47, +0.16] | -1.79 [-10.71, +5.36] | 2 / 3 |
| CausalDDx · Hybrid 0.020 | Occlusion-VPMI-GRPO | -0.65 [-6.01, +5.84] | -8.93 [-17.86, 0.00] | 1 / 6 |
| CausalDDx · Hybrid 0.020 | CausalDDx-GRPO-only (ontology) | -5.32 [-11.49, +2.08] | -12.50 [-21.43, -5.31] | 0 / 7 |
| CausalDDx · Hybrid 0.040 | Outcome-GRPO | -2.37 [-6.49, +1.62] | +1.79 [-5.36, +8.93] | 3 / 2 |
| CausalDDx · Hybrid 0.040 | Occlusion-VPMI-GRPO | +0.97 [-4.84, +7.86] | -5.36 [-16.07, +5.36] | 3 / 6 |
| CausalDDx · Hybrid 0.040 | CausalDDx-GRPO-only (ontology) | -3.70 [-9.64, +3.80] | -8.93 [-17.86, -1.79] | 0 / 5 |

### Paired changes in findings

Each cell gives Δ Pos. F1 followed by Δ Neg. Spec.

| Candidate | Control | Checklist | SkinCon | IU-Xray |
| --- | --- | ---: | ---: | ---: |
| CausalDDx · Hybrid 0.020 | Outcome-GRPO | -6.61 [-10.85, -2.75] · +3.98 [+2.31, +5.73] | -0.72 [-2.38, +0.80] · -0.61 [-1.84, 0.00] | 0.00 [0.00, 0.00] · 0.00 [0.00, 0.00] |
| CausalDDx · Hybrid 0.020 | Occlusion-VPMI-GRPO | +2.13 [-1.44, +5.36] · +3.55 [+2.05, +5.17] | +0.41 [-0.96, +1.93] · 0.00 [-2.45, +2.45] | +9.74 [-4.19, +28.04] · 0.00 [-3.85, +3.85] |
| CausalDDx · Hybrid 0.020 | CausalDDx-GRPO-only (ontology) | -4.82 [-8.95, -0.91] · +2.80 [+1.30, +4.29] | -1.36 [-2.84, -0.31] · -1.84 [-4.29, 0.00] | 0.00 [0.00, 0.00] · 0.00 [0.00, 0.00] |
| CausalDDx · Hybrid 0.040 | Outcome-GRPO | -3.27 [-7.37, +0.69] · +2.26 [+0.83, +3.74] | +0.32 [-0.91, +1.65] · +0.61 [0.00, +1.84] | +3.67 [0.00, +10.29] · +1.28 [0.00, +3.85] |
| CausalDDx · Hybrid 0.040 | Occlusion-VPMI-GRPO | +5.47 [+1.48, +9.27] · +1.83 [+0.33, +3.51] | +1.45 [-0.32, +3.39] · +1.23 [-1.84, +4.29] | +13.41 [0.00, +30.77] · +1.28 [0.00, +3.85] |
| CausalDDx · Hybrid 0.040 | CausalDDx-GRPO-only (ontology) | -1.48 [-5.55, +2.55] · +1.08 [-0.33, +2.60] | -0.32 [-1.38, +0.65] · -0.61 [-2.47, +1.23] | +3.67 [0.00, +10.29] · +1.28 [0.00, +3.85] |

### Sensitivity to repeated image views

Five lesions used the same image twice. The restricted comparison retains 176 lesions, including 54 melanomas, and 1,232 checklist questions.

| Candidate | Control | Δ BAcc | Δ melanoma sens. | Δ checklist Pos. F1 |
| --- | --- | ---: | ---: | ---: |
| CausalDDx · Hybrid 0.020 | Outcome-GRPO | -4.44 [-9.33, +0.29] | -1.85 [-11.11, +5.56] | -6.77 [-11.13, -2.66] |
| CausalDDx · Hybrid 0.020 | Occlusion-VPMI-GRPO | -0.86 [-6.43, +5.82] | -9.26 [-18.52, 0.00] | +1.81 [-1.71, +5.03] |
| CausalDDx · Hybrid 0.020 | CausalDDx-GRPO-only (ontology) | -6.28 [-12.81, +1.40] | -12.96 [-22.22, -5.56] | -5.13 [-9.43, -1.22] |
| CausalDDx · Hybrid 0.040 | Outcome-GRPO | -2.64 [-7.17, +1.85] | +1.85 [-5.56, +9.26] | -3.22 [-7.33, +0.83] |
| CausalDDx · Hybrid 0.040 | Occlusion-VPMI-GRPO | +0.93 [-5.09, +8.01] | -5.56 [-16.67, +5.56] | +5.36 [+1.47, +9.06] |
| CausalDDx · Hybrid 0.040 | CausalDDx-GRPO-only (ontology) | -4.49 [-10.70, +2.81] | -9.26 [-18.52, -1.85] | -1.58 [-5.70, +2.44] |

## Qwen3.5-9B

### Derm7pt diagnosis

| Policy | Acc | BAcc | Macro-F1 | Melanoma sens. | Invalid across 1,840 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Outcome-GRPO | 70.72 | 61.30 | 57.64 | 57.14 | 0 |
| Occlusion-VPMI-GRPO | 70.72 | 59.29 | 55.58 | 60.71 | 0 |
| CausalDDx-GRPO-only (ontology) | 66.85 | 56.79 | 51.85 | 60.71 | 0 |
| CausalDDx · Direct 0.045 | 72.38 | 62.53 | 60.21 | 55.36 | 0 |
| CausalDDx · Hybrid 0.045 | 71.82 | 60.71 | 58.77 | 55.36 | 0 |

### Finding verification

| Policy | Checklist Pos. F1 | Neg. Spec. | SkinCon Pos. F1 | Neg. Spec. | IU-Xray Pos. F1 | Neg. Spec. |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Outcome-GRPO | 64.15 | 88.05 | 88.57 | 88.96 | 91.67 | 100.00 |
| Occlusion-VPMI-GRPO | 66.49 | 81.70 | 88.50 | 86.50 | 91.67 | 100.00 |
| CausalDDx-GRPO-only (ontology) | 58.64 | 92.79 | 89.05 | 91.41 | 91.67 | 100.00 |
| CausalDDx · Direct 0.045 | 59.56 | 91.71 | 88.89 | 89.57 | 91.67 | 100.00 |
| CausalDDx · Hybrid 0.045 | 57.71 | 93.65 | 89.21 | 90.18 | 91.67 | 100.00 |

### Paired changes in diagnosis

Melanoma gains count cases correct only for the candidate. Losses count cases correct only for the control.

| Candidate | Control | Δ BAcc | Δ melanoma sens. | Gains / losses |
| --- | --- | ---: | ---: | ---: |
| CausalDDx · Direct 0.045 | Outcome-GRPO | +1.23 [-0.62, +3.60] | -1.79 [-5.36, 0.00] | 0 / 1 |
| CausalDDx · Direct 0.045 | Occlusion-VPMI-GRPO | +3.25 [-0.97, +9.19] | -5.36 [-12.50, 0.00] | 0 / 3 |
| CausalDDx · Direct 0.045 | CausalDDx-GRPO-only (ontology) | +5.75 [-0.19, +12.82] | -5.36 [-12.50, 0.00] | 0 / 3 |
| CausalDDx · Hybrid 0.045 | Outcome-GRPO | -0.58 [-6.59, +3.96] | -1.79 [-5.36, 0.00] | 0 / 1 |
| CausalDDx · Hybrid 0.045 | Occlusion-VPMI-GRPO | +1.43 [-1.20, +4.51] | -5.36 [-12.50, 0.00] | 0 / 3 |
| CausalDDx · Hybrid 0.045 | CausalDDx-GRPO-only (ontology) | +3.93 [-0.81, +10.19] | -5.36 [-12.50, 0.00] | 0 / 3 |

### Paired changes in findings

Each cell gives Δ Pos. F1 followed by Δ Neg. Spec.

| Candidate | Control | Checklist | SkinCon | IU-Xray |
| --- | --- | ---: | ---: | ---: |
| CausalDDx · Direct 0.045 | Outcome-GRPO | -4.59 [-8.26, -1.30] · +3.66 [+2.26, +5.22] | +0.32 [-1.58, +2.21] · +0.61 [-1.23, +2.45] | 0.00 [0.00, 0.00] · 0.00 [0.00, 0.00] |
| CausalDDx · Direct 0.045 | Occlusion-VPMI-GRPO | -6.93 [-11.21, -2.84] · +10.01 [+7.84, +12.31] | +0.39 [-1.81, +2.54] · +3.07 [+0.61, +6.13] | 0.00 [0.00, 0.00] · 0.00 [0.00, 0.00] |
| CausalDDx · Direct 0.045 | CausalDDx-GRPO-only (ontology) | +0.92 [-1.56, +3.47] · -1.08 [-1.91, -0.32] | -0.16 [-2.48, +2.20] · -1.84 [-4.91, +0.61] | 0.00 [0.00, 0.00] · 0.00 [0.00, 0.00] |
| CausalDDx · Hybrid 0.045 | Outcome-GRPO | -6.44 [-10.52, -2.69] · +5.60 [+4.04, +7.30] | +0.64 [-1.34, +2.68] · +1.23 [-1.23, +3.68] | 0.00 [0.00, 0.00] · 0.00 [0.00, 0.00] |
| CausalDDx · Hybrid 0.045 | Occlusion-VPMI-GRPO | -8.79 [-13.58, -4.18] · +11.95 [+9.65, +14.36] | +0.71 [-1.53, +2.95] · +3.68 [+1.23, +6.75] | 0.00 [0.00, 0.00] · 0.00 [0.00, 0.00] |
| CausalDDx · Hybrid 0.045 | CausalDDx-GRPO-only (ontology) | -0.93 [-3.88, +1.86] · +0.86 [0.00, +1.72] | +0.16 [-2.13, +2.45] · -1.23 [-3.68, +1.23] | 0.00 [0.00, 0.00] · 0.00 [0.00, 0.00] |

### Sensitivity to repeated image views

Five lesions used the same image twice. The restricted comparison retains 176 lesions, including 54 melanomas, and 1,232 checklist questions.

| Candidate | Control | Δ BAcc | Δ melanoma sens. | Δ checklist Pos. F1 |
| --- | --- | ---: | ---: | ---: |
| CausalDDx · Direct 0.045 | Outcome-GRPO | +1.36 [-0.60, +4.07] | -1.85 [-5.56, 0.00] | -4.74 [-8.43, -1.42] |
| CausalDDx · Direct 0.045 | Occlusion-VPMI-GRPO | +3.35 [-0.94, +9.26] | -5.56 [-12.96, 0.00] | -6.97 [-11.37, -2.88] |
| CausalDDx · Direct 0.045 | CausalDDx-GRPO-only (ontology) | +5.56 [-0.38, +12.69] | -5.56 [-12.96, 0.00] | +0.79 [-1.69, +3.30] |
| CausalDDx · Hybrid 0.045 | Outcome-GRPO | -1.36 [-7.19, +3.01] | -1.85 [-5.56, 0.00] | -6.83 [-10.96, -3.03] |
| CausalDDx · Hybrid 0.045 | Occlusion-VPMI-GRPO | +0.62 [-1.68, +3.47] | -5.56 [-12.96, 0.00] | -9.06 [-13.93, -4.55] |
| CausalDDx · Hybrid 0.045 | CausalDDx-GRPO-only (ontology) | +2.84 [-1.71, +8.80] | -5.56 [-12.96, 0.00] | -1.30 [-4.26, +1.43] |

## Adapter identities

Every digest below was checked against the development binding and the local step-600 adapter. Direct scores the diagnosis immediately after the answer tag. Hybrid puts the answer tag after the sampled observations. First mention scores the first literal occurrence of the reference diagnosis in the sampled differential when it can be aligned, with a direct fallback. All three use a direct prefix for binary findings. The number following a route is its active counterfactual weight. MedGemma first mention uses process weight 0.125. The remaining full configurations use 0.25.

| Backbone | Configuration | Step-600 run | Adapter SHA-256 |
| --- | --- | --- | ---: |
| MedGemma-4B | CausalDDx · Hybrid 0.020 | `mg4_anchor_hybrid_g020` | `e5f6a8b659b8325bc11683ad38ab10ed2cb992e1d8b39e44afb1f1f7d455cac8` |
| MedGemma-4B | CausalDDx · Hybrid 0.040 | `mg4_anchor_hybrid_g040` | `6c6b4b3bba19f37dfef39fa7b170d4c92d80375c28e4110fba722f78bd2c8fe5` |
| Qwen3.5-9B | CausalDDx · Direct 0.045 | `q9_anchor_direct_g045` | `279abcfe4821d08b5616c2c1730b2065a471b11ea203602c530920adb222ca63` |
| Qwen3.5-9B | CausalDDx · Hybrid 0.045 | `q9_anchor_hybrid_g045` | `e85718a41c425ffe535874444a59f0a282e9dfae39cb73385ce54ce953ba8be5` |

## Verification

The source archive contains 160 point estimates and 224 paired differences. Two implementations verified the original results. The tables here focus on the registered controls. Every estimate comes from the screened development fold.

| Receipt | SHA-256 |
| --- | ---: |
| Development plan | `c86652c77b62fde134b93561a331926132d2fada0c4d3d24596a5182b882305c` |
| Whole-case screen | `27f8c8ca95f3a8151ab672a879a270001a0e5bf7202448b1a3fa13e564c773be` |
| Question projection | `18b91954b02635d52c6efec6702bde7e61c9f45ff7e56852872264f682e11940` |
| Estimates | `3b86510260d0daff92a343c8f0bfdc9eca3d33a988e7967f8b87f955be2c7fad` |
| Independent check | `cb27fbcf74e394c47e45b367b4c67adfb5a98e8727d73fe88ecd130426777403` |
