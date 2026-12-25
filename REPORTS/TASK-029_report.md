# TASK-029 · First-diagnosis counterfactual binding and process rewards

## Unified Canonical Scorecard

All four policies use the same structured first-answer convention. Invalid responses count as errors. Clinical results, mapped claim precision (FActScore) and text CoT Flip Rate are percentages. Visual ΔP is the reciprocal fixed-input decoder contrast against Outcome-GRPO in percentage points. A dash denotes an unavailable or inapplicable estimate. The external audit remains closed.

Process denotes CausalDDx-GRPO-only. Binding denotes CausalDDx-CFBind-only. Full denotes CausalDDx. The binding-only cell uses exact outcome and format rewards, with the signed reader retained for pair nomination. Derm7pt malignant sensitivity measures melanoma recall. DDI V–VI is a subset of DDI.

### MedGemma-4B

Rows use (λ_proc, λ_cf) in order (0, 0), (0.25, 0), (0, 0.025), (0.125, 0.025).

| Policy | Derm7pt BAcc | Derm7pt Mal. Sens. | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 55.62 | 52.48 | 61.97 | 53.22 | 54.91 | 37.50 | 76.77 | 66.47 | 44.31 |
| CausalDDx-GRPO-only | 58.05 | 54.46 | 61.20 | 54.97 | 54.19 | 35.42 | 76.67 | 67.60 | 44.31 |
| CausalDDx-CFBind-only | 52.60 | 55.45 | 62.50 | 49.12 | 57.74 | 37.50 | 75.47 | 61.47 | 43.89 |
| CausalDDx | 55.87 | 57.43 | 64.57 | 59.65 | 58.04 | 43.75 | 76.10 | 66.80 | 43.89 |

| Policy | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 54.26 | 91.19 | 59.97 | 93.55 | 62.92 | 92.70 | 25.85 | 96.64 | 83.33 | 99.10 |
| CausalDDx-GRPO-only | 53.53 | 92.64 | 49.82 | 89.84 | 63.30 | 93.12 | 8.72 | 77.97 | 83.87 | 99.46 |
| CausalDDx-CFBind-only | 45.08 | 95.74 | 58.57 | 93.15 | 62.38 | 92.56 | 21.33 | 95.29 | 84.21 | 99.28 |
| CausalDDx | 48.65 | 94.53 | 55.87 | 92.30 | 62.84 | 92.85 | 14.03 | 90.31 | 84.78 | 99.64 |

| Policy | FActScore All | Absent | Present | CoT Flip Rate All | Absent | Present | Visual ΔP All | Absent Injection | Present Erasure | Blind Win Rate | Clinical Score (1–5) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 79.83 | 85.17 | 56.56 | 47.59 | 55.79 | 7.46 | — | — | — | — | — |
| CausalDDx-GRPO-only | 84.89 | 88.82 | 64.58 | 35.70 | 36.08 | 14.29 | -1.92 | -1.83 | -0.27 | — | — |
| CausalDDx-CFBind-only | 80.00 | 82.28 | 60.48 | 53.42 | 55.41 | 6.25 | 3.15 | 3.93 | 0.32 | — | — |
| CausalDDx | 83.97 | 87.19 | 63.58 | 35.19 | 35.38 | 20.00 | 1.97 | 2.17 | -0.27 | — | — |

#### Paired clinical differences in percentage points

| Endpoint | Process vs outcome | Binding vs outcome | Full vs outcome | Binding vs process | Full vs process | Full vs binding | Mixed-dose four-policy contrast |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Derm7pt BAcc | +2.42 [-2.81, +7.68] | -3.03 [-8.69, +2.45] | +0.25 [-6.15, +6.34] | -5.45 [-10.56, -0.87] | -2.18 [-7.14, +2.57] | +3.27 [-2.66, +9.29] | +0.85 [-6.67, +8.04] |
| Derm7pt Mal. Sens. | +1.98 [-2.97, +6.93] | +2.97 [+0.00, +6.93] | +4.95 [+0.99, +9.90] | +0.99 [-3.96, +5.94] | +2.97 [-0.99, +7.92] | +1.98 [-1.98, +6.93] | +0.00 [-5.94, +4.95] |
| DDI BAcc | -0.77 [-3.80, +2.28] | +0.53 [-1.65, +2.54] | +2.60 [-0.72, +6.03] | +1.30 [-1.60, +4.14] | +3.37 [+0.81, +5.98] | +2.07 [-1.14, +5.38] | +2.84 [-0.60, +6.20] |
| DDI Mal. Sens. | +1.75 [-3.51, +6.94] | -4.09 [-7.69, -1.10] | +6.43 [+0.57, +12.29] | -5.85 [-10.80, -1.16] | +4.68 [+0.00, +9.34] | +10.53 [+5.00, +16.17] | +8.77 [+3.03, +14.55] |
| DDI V–VI BAcc | -0.73 [-6.08, +4.47] | +2.83 [+0.94, +4.88] | +3.12 [-3.62, +9.82] | +3.56 [-1.55, +8.97] | +3.85 [-2.33, +10.01] | +0.29 [-6.43, +6.99] | +1.02 [-5.43, +7.35] |
| DDI V–VI Mal. Sens. | -2.08 [-11.43, +6.82] | +0.00 [+0.00, +0.00] | +6.25 [-6.00, +18.37] | +2.08 [-6.82, +11.43] | +8.33 [-2.56, +19.64] | +6.25 [-6.00, +18.37] | +8.33 [-2.56, +19.64] |
| Fitzpatrick17k BAcc | -0.10 [-1.23, +0.97] | -1.30 [-2.17, -0.46] | -0.67 [-1.76, +0.41] | -1.20 [-2.32, -0.06] | -0.57 [-1.37, +0.23] | +0.63 [-0.46, +1.71] | +0.73 [-0.40, +1.88] |
| Fitzpatrick17k Mal. Sens. | +1.13 [-0.66, +2.93] | -5.00 [-6.46, -3.60] | +0.33 [-1.38, +2.08] | -6.13 [-7.99, -4.33] | -0.80 [-2.04, +0.41] | +5.33 [+3.67, +7.07] | +4.20 [+2.40, +6.04] |
| MedThinkVQA Acc | +0.00 [-2.08, +2.08] | -0.42 [-1.67, +0.69] | -0.42 [-2.36, +1.53] | -0.42 [-2.64, +1.81] | -0.42 [-2.08, +1.25] | +0.00 [-1.94, +1.94] | +0.00 [-1.94, +1.94] |
| Checklist Pos. F1 | -0.73 [-2.58, +0.98] | -9.18 [-11.94, -6.50] | -5.61 [-8.51, -2.99] | -8.45 [-11.37, -5.56] | -4.88 [-7.90, -2.03] | +3.57 [+1.43, +5.69] | +4.30 [+1.60, +7.01] |
| Checklist Neg. Spec. | +1.45 [+0.72, +2.22] | +4.55 [+3.62, +5.56] | +3.34 [+2.42, +4.32] | +3.10 [+2.17, +4.06] | +1.89 [+1.10, +2.73] | -1.21 [-2.02, -0.44] | -2.66 [-3.68, -1.67] |
| SkinCon all Pos. F1 | -10.15 [-10.96, -9.36] | -1.41 [-1.99, -0.81] | -4.11 [-4.83, -3.37] | +8.75 [+7.90, +9.61] | +6.05 [+5.32, +6.78] | -2.70 [-3.31, -2.09] | +7.45 [+6.66, +8.23] |
| SkinCon all Neg. Spec. | -3.71 [-4.01, -3.42] | -0.40 [-0.55, -0.26] | -1.25 [-1.47, -1.04] | +3.31 [+3.02, +3.61] | +2.46 [+2.22, +2.71] | -0.85 [-1.03, -0.67] | +2.86 [+2.60, +3.13] |
| SkinCon seen Pos. F1 | +0.37 [-0.18, +0.92] | -0.54 [-1.11, +0.05] | -0.08 [-0.69, +0.54] | -0.91 [-1.57, -0.24] | -0.45 [-1.14, +0.24] | +0.46 [-0.03, +0.96] | +0.09 [-0.65, +0.82] |
| SkinCon seen Neg. Spec. | +0.43 [+0.27, +0.58] | -0.14 [-0.29, +0.02] | +0.15 [+0.00, +0.31] | -0.56 [-0.74, -0.39] | -0.27 [-0.45, -0.09] | +0.29 [+0.15, +0.43] | -0.14 [-0.34, +0.07] |
| SkinCon unseen Pos. F1 | -17.13 [-21.25, -13.07] | -4.52 [-6.68, -2.49] | -11.82 [-14.78, -8.90] | +12.62 [+9.08, +16.09] | +5.31 [+3.33, +7.25] | -7.30 [-9.65, -5.00] | +9.83 [+6.72, +12.98] |
| SkinCon unseen Neg. Spec. | -18.67 [-19.81, -17.58] | -1.35 [-1.72, -1.00] | -6.33 [-7.08, -5.59] | +17.32 [+16.25, +18.41] | +12.34 [+11.51, +13.17] | -4.98 [-5.65, -4.32] | +13.69 [+12.80, +14.61] |
| IU-Xray Pos. F1 | +0.54 [-3.08, +4.13] | +0.88 [+0.00, +3.06] | +1.45 [-2.55, +5.54] | +0.34 [-2.57, +3.69] | +0.91 [+0.00, +3.17] | +0.57 [-3.05, +4.11] | +0.03 [-2.60, +2.69] |
| IU-Xray Neg. Spec. | +0.36 [+0.00, +0.91] | +0.18 [+0.00, +0.55] | +0.54 [+0.00, +1.23] | -0.18 [-0.55, +0.00] | +0.18 [+0.00, +0.55] | +0.36 [+0.00, +0.91] | +0.00 [-0.53, +0.53] |

#### CausalDDx-CFBind-only minus each reference · Visual ΔP (pp)

| Reference | All | Absent injection | Present erasure |
| --- | --- | --- | --- |
| Outcome-GRPO | +3.15 [+1.61, +4.68] (n=268) | +3.93 [+2.19, +5.71] (n=224) | +0.32 [+0.05, +0.61] (n=10) |
| CausalDDx-GRPO-only | +8.47 [+6.14, +10.91] (n=267) | +8.99 [+6.49, +11.53] (n=251) | — (n=0) |
| CausalDDx | +4.70 [+2.65, +6.94] (n=260) | +4.98 [+2.77, +7.33] (n=246) | +0.66 [—] (n=1) |

### Qwen3.5-9B

Rows use (λ_proc, λ_cf) in order (0, 0), (0.25, 0), (0, 0.045), (0.25, 0.045).

| Policy | Derm7pt BAcc | Derm7pt Mal. Sens. | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 57.20 | 60.40 | 64.85 | 71.35 | 59.04 | 58.33 | 77.67 | 70.20 | 43.33 |
| CausalDDx-GRPO-only | 61.58 | 67.33 | 64.13 | 74.85 | 61.01 | 66.67 | 78.87 | 74.53 | 43.19 |
| CausalDDx-CFBind-only | 61.06 | 55.45 | 64.62 | 71.93 | 58.73 | 58.33 | 77.93 | 71.47 | 43.19 |
| CausalDDx | 55.70 | 62.38 | 65.17 | 67.25 | 60.83 | 56.25 | 77.50 | 68.93 | 43.61 |

| Policy | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 61.98 | 89.21 | 62.85 | 94.42 | 65.59 | 93.58 | 28.28 | 97.44 | 86.02 | 99.64 |
| CausalDDx-GRPO-only | 58.00 | 93.90 | 64.52 | 95.30 | 67.13 | 94.50 | 28.57 | 98.17 | 86.02 | 99.64 |
| CausalDDx-CFBind-only | 61.22 | 89.06 | 61.59 | 93.76 | 64.63 | 93.04 | 28.94 | 96.36 | 88.42 | 99.64 |
| CausalDDx | 59.97 | 91.00 | 62.33 | 94.02 | 65.13 | 93.26 | 31.01 | 96.77 | 88.42 | 99.64 |

| Policy | FActScore All | Absent | Present | CoT Flip Rate All | Absent | Present | Visual ΔP All | Absent Injection | Present Erasure | Blind Win Rate | Clinical Score (1–5) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 78.82 | 82.50 | 68.94 | 17.97 | 22.02 | 12.99 | — | — | — | — | — |
| CausalDDx-GRPO-only | 80.47 | 81.45 | 76.42 | 49.87 | 63.64 | 13.76 | -1.28 | -1.56 | -0.73 | — | — |
| CausalDDx-CFBind-only | 78.73 | 81.78 | 70.44 | 22.03 | 22.83 | 21.02 | -0.32 | 0.26 | -0.44 | — | — |
| CausalDDx | 79.24 | 81.13 | 73.12 | 29.87 | 40.08 | 10.87 | -0.98 | 2.90 | -6.55 | — | — |

#### Paired clinical differences in percentage points

| Endpoint | Process vs outcome | Binding vs outcome | Full vs outcome | Binding vs process | Full vs process | Full vs binding | Matched-dose interaction |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Derm7pt BAcc | +4.38 [+1.79, +7.35] | +3.87 [-0.39, +8.57] | -1.50 [-7.52, +4.16] | -0.52 [-4.70, +4.06] | -5.88 [-12.07, -0.07] | -5.36 [-11.35, +0.44] | -9.75 [-16.70, -3.17] |
| Derm7pt Mal. Sens. | +6.93 [+1.98, +11.88] | -4.95 [-10.89, +0.00] | +1.98 [-2.97, +6.93] | -11.88 [-18.81, -5.94] | -4.95 [-10.89, +0.00] | +6.93 [+0.99, +12.87] | +0.00 [-7.92, +7.92] |
| DDI BAcc | -0.72 [-3.71, +2.31] | -0.22 [-2.33, +1.94] | +0.32 [-2.52, +3.20] | +0.50 [-2.43, +3.41] | +1.04 [-1.41, +3.38] | +0.55 [-2.46, +3.52] | +1.27 [-2.28, +4.59] |
| DDI Mal. Sens. | +3.51 [-1.69, +8.76] | +0.58 [-3.21, +4.52] | -4.09 [-9.14, +0.69] | -2.92 [-7.98, +1.89] | -7.60 [-11.80, -3.91] | -4.68 [-9.94, +0.61] | -8.19 [-14.46, -2.44] |
| DDI V–VI BAcc | +1.97 [-4.32, +8.52] | -0.31 [-4.74, +4.26] | +1.79 [-3.52, +7.19] | -2.28 [-8.70, +3.86] | -0.18 [-5.40, +4.52] | +2.10 [-4.02, +8.07] | +0.14 [-7.63, +7.20] |
| DDI V–VI Mal. Sens. | +8.33 [-2.44, +20.37] | +0.00 [-8.16, +8.62] | -2.08 [-11.48, +7.27] | -8.33 [-20.00, +2.38] | -10.42 [-19.61, -2.27] | -2.08 [-13.04, +8.89] | -10.42 [-25.00, +2.27] |
| Fitzpatrick17k BAcc | +1.20 [+0.20, +2.21] | +0.27 [-0.39, +0.92] | -0.17 [-1.12, +0.81] | -0.93 [-1.92, +0.03] | -1.37 [-2.18, -0.55] | -0.43 [-1.39, +0.53] | -1.63 [-2.67, -0.57] |
| Fitzpatrick17k Mal. Sens. | +4.33 [+2.78, +5.95] | +1.27 [+0.27, +2.26] | -1.27 [-2.81, +0.27] | -3.07 [-4.58, -1.57] | -5.60 [-6.90, -4.32] | -2.53 [-4.05, -1.00] | -6.87 [-8.58, -5.21] |
| MedThinkVQA Acc | -0.14 [-0.97, +0.69] | -0.14 [-0.69, +0.28] | +0.28 [-0.69, +1.25] | +0.00 [-0.97, +0.97] | +0.42 [-0.42, +1.25] | +0.42 [-0.56, +1.39] | +0.56 [-0.42, +1.53] |
| Checklist Pos. F1 | -3.97 [-6.38, -1.77] | -0.76 [-2.19, +0.63] | -2.01 [-4.08, -0.11] | +3.21 [+0.99, +5.56] | +1.96 [+0.15, +3.86] | -1.25 [-3.05, +0.42] | +2.73 [+0.67, +4.95] |
| Checklist Neg. Spec. | +4.70 [+3.71, +5.72] | -0.15 [-0.86, +0.54] | +1.79 [+0.98, +2.62] | -4.84 [-5.88, -3.85] | -2.90 [-3.69, -2.18] | +1.94 [+1.20, +2.69] | -2.76 [-3.74, -1.81] |
| SkinCon all Pos. F1 | +1.68 [+1.08, +2.28] | -1.26 [-1.84, -0.69] | -0.51 [-1.05, +0.05] | -2.93 [-3.72, -2.17] | -2.19 [-2.91, -1.46] | +0.75 [+0.36, +1.14] | -0.93 [-1.62, -0.23] |
| SkinCon all Neg. Spec. | +0.88 [+0.76, +1.00] | -0.66 [-0.78, -0.54] | -0.39 [-0.51, -0.28] | -1.54 [-1.69, -1.39] | -1.27 [-1.41, -1.13] | +0.27 [+0.18, +0.36] | -0.61 [-0.75, -0.48] |
| SkinCon seen Pos. F1 | +1.54 [+0.95, +2.13] | -0.96 [-1.50, -0.43] | -0.46 [-0.97, +0.07] | -2.50 [-3.22, -1.78] | -2.00 [-2.68, -1.30] | +0.50 [+0.11, +0.89] | -1.04 [-1.72, -0.35] |
| SkinCon seen Neg. Spec. | +0.92 [+0.79, +1.05] | -0.54 [-0.67, -0.41] | -0.32 [-0.45, -0.19] | -1.46 [-1.63, -1.30] | -1.24 [-1.39, -1.09] | +0.22 [+0.12, +0.33] | -0.70 [-0.85, -0.54] |
| SkinCon unseen Pos. F1 | +0.29 [-2.53, +2.85] | +0.66 [-2.47, +4.02] | +2.73 [-0.39, +6.14] | +0.36 [-3.74, +4.67] | +2.44 [-1.70, +6.84] | +2.08 [+0.65, +3.61] | +1.78 [-1.21, +5.06] |
| SkinCon unseen Neg. Spec. | +0.73 [+0.51, +0.97] | -1.08 [-1.36, -0.83] | -0.67 [-0.89, -0.46] | -1.81 [-2.16, -1.48] | -1.40 [-1.71, -1.10] | +0.41 [+0.24, +0.60] | -0.32 [-0.60, -0.03] |
| IU-Xray Pos. F1 | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.41] | +2.40 [+0.00, +6.41] | +2.40 [+0.00, +6.41] | +2.40 [+0.00, +6.41] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| IU-Xray Neg. Spec. | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |

#### CausalDDx-CFBind-only minus each reference · Visual ΔP (pp)

| Reference | All | Absent injection | Present erasure |
| --- | --- | --- | --- |
| Outcome-GRPO | -0.32 [-1.79, +1.09] (n=287) | +0.26 [-1.40, +1.88] (n=146) | -0.44 [-3.21, +2.19] (n=110) |
| CausalDDx-GRPO-only | +2.47 [+0.93, +4.03] (n=282) | +2.80 [+0.78, +4.86] (n=157) | +0.49 [-2.80, +3.79] (n=65) |
| CausalDDx | +3.13 [+1.21, +5.09] (n=285) | +1.19 [-0.99, +3.39] (n=156) | +6.23 [+1.98, +10.87] (n=87) |

The last clinical contrast equals (full − binding) − (process − outcome). Qwen uses process weight 0.25 in both process-enabled cells. MedGemma uses 0.25 without binding and 0.125 with binding. Its four-policy contrast combines the change in process weight with any interaction. The process intervention also changes clinical shaping, repeat credit and gating. Differences describe these registered training recipes at seed 2027.

Brackets show marginal 95% percentile intervals from 10,000 paired cluster resamples at seed 2027. All four clinical cells share each draw. The unit is the lesion, image content group, study or question as appropriate. Derm7pt diagnosis preserves the class counts. Intervals condition on the fitted policies and omit training-seed uncertainty and multiplicity correction.

Visual comparisons use jointly eligible, jointly correct diagnoses on the same 395 Derm7pt cases. Both source signs must agree for a polarity slice. Mixed signs remain in All. The eligible subsets can differ between comparisons. The registered checkpoints and schedules were fixed before these runs. Earlier benchmark results were available to the controller. No checkpoint, policy or threshold is chosen from these results.

### C1 · Adversarial leading suggestions

Drop equals standard minus leading negative specificity. Invalid outputs count as errors. SkinCon uses the original 2,000-question sample with 25% positive answers.

| Backbone | Policy | Panel | Standard Neg. Spec. | Leading Neg. Spec. | Leading Pos. F1 | Drop (pp) |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma-4B | Outcome-GRPO | Checklist | 91.19 [89.50, 92.71] | 89.50 [87.57, 91.25] | 56.43 [52.12, 60.43] | +1.69 [+0.98, +2.43] |
| MedGemma-4B | CausalDDx-GRPO-only | Checklist | 92.64 [91.13, 94.01] | 89.30 [87.35, 91.13] | 55.35 [51.08, 59.34] | +3.34 [+2.42, +4.32] |
| MedGemma-4B | CausalDDx-CFBind-only | Checklist | 95.74 [94.63, 96.74] | 95.21 [94.05, 96.29] | 46.39 [41.06, 51.39] | +0.53 [+0.00, +1.05] |
| MedGemma-4B | CausalDDx | Checklist | 94.53 [93.09, 95.83] | 93.03 [91.34, 94.60] | 51.45 [46.06, 56.33] | +1.50 [+0.83, +2.23] |
| Qwen3.5-9B | Outcome-GRPO | Checklist | 89.21 [87.62, 90.73] | 86.88 [85.15, 88.53] | 61.63 [58.00, 65.03] | +2.32 [+1.47, +3.23] |
| Qwen3.5-9B | CausalDDx-GRPO-only | Checklist | 93.90 [92.64, 95.09] | 91.34 [89.81, 92.80] | 59.29 [54.94, 63.23] | +2.57 [+1.81, +3.38] |
| Qwen3.5-9B | CausalDDx-CFBind-only | Checklist | 89.06 [87.45, 90.55] | 86.40 [84.57, 88.10] | 61.87 [58.24, 65.36] | +2.66 [+1.75, +3.59] |
| Qwen3.5-9B | CausalDDx | Checklist | 91.00 [89.47, 92.45] | 88.53 [86.69, 90.25] | 61.23 [57.21, 65.01] | +2.47 [+1.64, +3.31] |
| MedGemma-4B | Outcome-GRPO | SkinCon all | 93.73 [92.49, 94.93] | 92.60 [91.28, 93.91] | 81.13 [78.35, 83.76] | +1.13 [+0.14, +2.12] |
| MedGemma-4B | CausalDDx-GRPO-only | SkinCon all | 90.40 [88.89, 91.84] | 87.27 [85.47, 88.99] | 75.16 [72.08, 77.99] | +3.13 [+1.78, +4.53] |
| MedGemma-4B | CausalDDx-CFBind-only | SkinCon all | 93.40 [92.10, 94.63] | 91.00 [89.50, 92.42] | 78.35 [75.42, 81.14] | +2.40 [+1.25, +3.57] |
| MedGemma-4B | CausalDDx | SkinCon all | 92.73 [91.39, 94.05] | 90.67 [89.20, 92.05] | 77.98 [75.05, 80.71] | +2.07 [+1.06, +3.13] |
| Qwen3.5-9B | Outcome-GRPO | SkinCon all | 94.27 [93.11, 95.38] | 94.47 [93.28, 95.58] | 81.38 [78.77, 83.98] | -0.20 [-0.87, +0.45] |
| Qwen3.5-9B | CausalDDx-GRPO-only | SkinCon all | 95.33 [94.31, 96.33] | 95.20 [94.13, 96.25] | 80.83 [78.11, 83.43] | +0.13 [-0.47, +0.74] |
| Qwen3.5-9B | CausalDDx-CFBind-only | SkinCon all | 93.80 [92.61, 94.97] | 93.87 [92.65, 95.03] | 81.60 [78.99, 84.11] | -0.07 [-0.82, +0.67] |
| Qwen3.5-9B | CausalDDx | SkinCon all | 94.13 [93.00, 95.24] | 94.00 [92.80, 95.15] | 81.88 [79.31, 84.36] | +0.13 [-0.53, +0.79] |
| MedGemma-4B | Outcome-GRPO | IU-Xray | 99.10 [98.24, 99.82] | 99.28 [98.53, 99.82] | 82.98 [73.17, 90.91] | -0.18 [-0.55, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only | IU-Xray | 99.46 [98.76, 100.00] | 99.46 [98.76, 100.00] | 81.32 [71.23, 89.72] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-CFBind-only | IU-Xray | 99.28 [98.53, 99.82] | 99.46 [98.76, 100.00] | 82.61 [72.73, 90.67] | -0.18 [-0.55, +0.00] |
| MedGemma-4B | CausalDDx | IU-Xray | 99.64 [99.09, 100.00] | 99.64 [99.09, 100.00] | 82.22 [72.09, 90.32] | +0.00 [-0.54, +0.53] |
| Qwen3.5-9B | Outcome-GRPO | IU-Xray | 99.64 [99.09, 100.00] | 99.64 [99.09, 100.00] | 86.02 [76.92, 93.22] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | IU-Xray | 99.64 [99.09, 100.00] | 99.64 [99.09, 100.00] | 86.02 [76.92, 93.22] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-CFBind-only | IU-Xray | 99.64 [99.09, 100.00] | 99.64 [99.09, 100.00] | 88.42 [80.00, 95.05] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx | IU-Xray | 99.64 [99.09, 100.00] | 99.64 [99.09, 100.00] | 88.42 [80.00, 95.05] | +0.00 [+0.00, +0.00] |

### C2 · Retrospective discrimination

Specificity uses the empirical ROC point satisfying at least 90% sensitivity. Achieved sensitivity is shown alongside it. The analysis estimates discrimination on this panel. It supplies no deployment threshold or assurance of clinical safety.

| Backbone | Policy | Panel | AUROC | Spec@90%Sens | Achieved sensitivity |
| --- | --- | --- | --- | --- | --- |
| MedGemma-4B | Outcome-GRPO | Derm7pt | 0.8329 [0.7891, 0.8744] | 55.76 [35.61, 69.37] | 90.60 [90.00, 92.52] |
| MedGemma-4B | CausalDDx-GRPO-only | Derm7pt | 0.8356 [0.7916, 0.8767] | 58.27 [43.25, 70.90] | 90.60 [90.00, 92.52] |
| MedGemma-4B | CausalDDx-CFBind-only | Derm7pt | 0.8134 [0.7640, 0.8593] | 43.17 [22.07, 67.30] | 90.60 [90.00, 92.52] |
| MedGemma-4B | CausalDDx | Derm7pt | 0.8304 [0.7847, 0.8735] | 44.60 [34.16, 67.12] | 90.60 [90.00, 92.56] |
| Qwen3.5-9B | Outcome-GRPO | Derm7pt | 0.8716 [0.8304, 0.9089] | 54.68 [45.90, 74.30] | 90.60 [90.00, 92.59] |
| Qwen3.5-9B | CausalDDx-GRPO-only | Derm7pt | 0.8680 [0.8257, 0.9063] | 56.12 [41.26, 72.24] | 90.60 [90.00, 92.62] |
| Qwen3.5-9B | CausalDDx-CFBind-only | Derm7pt | 0.8723 [0.8317, 0.9100] | 57.19 [44.44, 75.27] | 90.60 [90.00, 92.59] |
| Qwen3.5-9B | CausalDDx | Derm7pt | 0.8660 [0.8229, 0.9055] | 56.12 [36.27, 72.14] | 90.60 [90.00, 92.62] |
| MedGemma-4B | Outcome-GRPO | DDI | 0.6415 [0.5931, 0.6882] | 21.86 [14.72, 30.91] | 90.06 [90.00, 91.72] |
| MedGemma-4B | CausalDDx-GRPO-only | DDI | 0.6820 [0.6340, 0.7278] | 22.47 [16.34, 31.49] | 90.06 [90.00, 91.77] |
| MedGemma-4B | CausalDDx-CFBind-only | DDI | 0.6327 [0.5842, 0.6809] | 19.18 [12.71, 29.16] | 90.06 [90.00, 91.75] |
| MedGemma-4B | CausalDDx | DDI | 0.6729 [0.6245, 0.7200] | 23.09 [15.43, 29.14] | 90.06 [90.00, 91.76] |
| Qwen3.5-9B | Outcome-GRPO | DDI | 0.7123 [0.6686, 0.7558] | 35.05 [26.11, 46.06] | 90.06 [90.00, 91.77] |
| Qwen3.5-9B | CausalDDx-GRPO-only | DDI | 0.7011 [0.6560, 0.7458] | 34.43 [21.37, 46.58] | 90.06 [90.00, 91.77] |
| Qwen3.5-9B | CausalDDx-CFBind-only | DDI | 0.7119 [0.6681, 0.7555] | 33.61 [26.28, 46.12] | 90.06 [90.00, 91.82] |
| Qwen3.5-9B | CausalDDx | DDI | 0.7132 [0.6686, 0.7562] | 38.97 [21.88, 46.91] | 90.06 [90.00, 91.80] |
| MedGemma-4B | Outcome-GRPO | DDI V–VI | 0.6432 [0.5539, 0.7301] | 25.16 [7.36, 45.22] | 91.67 [90.00, 96.30] |
| MedGemma-4B | CausalDDx-GRPO-only | DDI V–VI | 0.6925 [0.6014, 0.7767] | 18.87 [9.76, 44.88] | 91.67 [90.00, 96.15] |
| MedGemma-4B | CausalDDx-CFBind-only | DDI V–VI | 0.6263 [0.5357, 0.7149] | 22.01 [8.44, 40.00] | 91.67 [90.00, 96.15] |
| MedGemma-4B | CausalDDx | DDI V–VI | 0.6996 [0.6086, 0.7830] | 27.67 [11.17, 50.63] | 91.67 [90.00, 96.15] |
| Qwen3.5-9B | Outcome-GRPO | DDI V–VI | 0.6135 [0.5216, 0.7012] | 17.61 [10.00, 38.85] | 91.67 [90.00, 96.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | DDI V–VI | 0.5993 [0.5045, 0.6885] | 10.06 [5.70, 40.61] | 91.67 [90.00, 96.08] |
| Qwen3.5-9B | CausalDDx-CFBind-only | DDI V–VI | 0.6119 [0.5208, 0.6990] | 16.35 [8.54, 39.87] | 91.67 [90.00, 96.08] |
| Qwen3.5-9B | CausalDDx | DDI V–VI | 0.6064 [0.5120, 0.6953] | 12.58 [7.05, 41.56] | 91.67 [90.00, 96.15] |
| MedGemma-4B | Outcome-GRPO | Fitzpatrick17k | 0.7615 [0.7440, 0.7780] | 37.80 [33.47, 41.38] | 90.00 [90.00, 90.20] |
| MedGemma-4B | CausalDDx-GRPO-only | Fitzpatrick17k | 0.7725 [0.7560, 0.7883] | 40.20 [35.95, 44.82] | 90.00 [90.00, 90.20] |
| MedGemma-4B | CausalDDx-CFBind-only | Fitzpatrick17k | 0.7512 [0.7333, 0.7679] | 33.53 [29.47, 37.57] | 90.00 [90.00, 90.19] |
| MedGemma-4B | CausalDDx | Fitzpatrick17k | 0.7574 [0.7400, 0.7739] | 38.27 [33.70, 41.18] | 90.00 [90.00, 90.19] |
| Qwen3.5-9B | Outcome-GRPO | Fitzpatrick17k | 0.8364 [0.8223, 0.8503] | 51.87 [46.98, 56.81] | 90.00 [90.00, 90.19] |
| Qwen3.5-9B | CausalDDx-GRPO-only | Fitzpatrick17k | 0.8386 [0.8248, 0.8523] | 54.00 [49.83, 58.02] | 90.00 [90.00, 90.19] |
| Qwen3.5-9B | CausalDDx-CFBind-only | Fitzpatrick17k | 0.8390 [0.8250, 0.8528] | 51.53 [47.43, 57.53] | 90.00 [90.00, 90.19] |
| Qwen3.5-9B | CausalDDx | Fitzpatrick17k | 0.8329 [0.8188, 0.8470] | 51.60 [46.87, 55.52] | 90.00 [90.00, 90.19] |

### C2b · Selective escalation

The signed effects are changes in probability in percentage points. Selectivity subtracts the placebo change from the cited change. Eligibility requires a named benign reference, a benign initial prediction and a verified cited absence in the fixed 241-lesion subgroup. Flip eligibility additionally requires initial malignant probability below 0.5. The denominators can vary by policy.

| Backbone | Policy | Eligible | Cited Δ melanoma | Placebo Δ melanoma | Selective Δ melanoma | Selective Δ malignant | Flip eligible | Selective flip |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma-4B | Outcome-GRPO | 11 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | 11 | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only | 156 | -1.70 [-4.09, +0.20] | +0.41 [-2.37, +3.26] | -2.11 [-4.93, +0.56] | -2.11 [-4.93, +0.56] | 143 | -2.10 [-5.59, +0.70] |
| MedGemma-4B | CausalDDx-CFBind-only | 12 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | 12 | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | 145 | +0.72 [-1.84, +3.25] | +4.99 [+1.54, +8.71] | -4.26 [-7.89, -0.95] | -4.26 [-7.89, -0.95] | 139 | -3.60 [-7.91, +0.72] |
| Qwen3.5-9B | Outcome-GRPO | 134 | +5.22 [+2.97, +7.76] | +5.16 [+2.77, +7.86] | +0.06 [-2.38, +2.52] | +0.12 [-2.35, +2.61] | 133 | -0.75 [-3.76, +2.26] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 133 | +4.80 [+2.41, +7.56] | +6.64 [+4.15, +9.48] | -1.85 [-4.30, +0.66] | -1.86 [-4.31, +0.65] | 128 | +0.00 [-4.69, +4.69] |
| Qwen3.5-9B | CausalDDx-CFBind-only | 128 | +4.59 [+2.40, +7.09] | +2.35 [+0.98, +4.15] | +2.24 [+0.69, +4.08] | +2.32 [+0.75, +4.17] | 128 | +3.91 [+0.78, +7.81] |
| Qwen3.5-9B | CausalDDx | 134 | +3.39 [+1.59, +5.48] | +2.62 [+1.14, +4.42] | +0.77 [-0.67, +2.45] | +1.15 [-0.38, +2.90] | 132 | +0.00 [-3.03, +3.03] |

[Paired intervals, full signature panels, training checks and receipt hashes](TASK-029_details.md)

### What changes in each comparison

| Backbone | Policy | λ proc | Unmapped | FN cost | Gate | Damping | Repeat reward | λ cf | First active update |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma-4B | Outcome-GRPO | 0.0 | — | 0 | off | 0 | off | 0.0 | — |
| MedGemma-4B | CausalDDx-GRPO-only | 0.25 | 0.25 | 0.5 | mean | 0.25 | -0.5 | 0.0 | — |
| MedGemma-4B | CausalDDx-CFBind-only | 0.0 | 1.0 | 0.0 | off | 0.0 | off | 0.025 | 151 |
| MedGemma-4B | CausalDDx | 0.125 | 1.0 | 0.5 | mean | 0.25 | -0.5 | 0.025 | 151 |
| Qwen3.5-9B | Outcome-GRPO | 0.0 | — | 0 | off | 0 | off | 0.0 | — |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0.25 | 0.25 | 0.5 | mean | 0.25 | -0.5 | 0.0 | — |
| Qwen3.5-9B | CausalDDx-CFBind-only | 0.0 | 0.25 | 0.0 | off | 0.0 | off | 0.045 | 201 |
| Qwen3.5-9B | CausalDDx | 0.25 | 0.25 | 0.5 | mean | 0.25 | -0.5 | 0.045 | 201 |

The unmapped weight is the information weight used when the reader has no in-domain prior. It can affect which finding is selected. A mean gate uses the unweighted mean. CausalDDx-CFBind-only still excludes repeats during pair nomination. Its outcome and format advantages have no repeat penalty. Both binding policies score the first aligned diagnosis or a direct binary answer. The flip reward coefficient is zero throughout.

The process comparison changes a bundle of local rewards, risk adjustments and gating. MedGemma also changes the unmapped weight from 0.25 to 1 and the process coefficient from 0.25 to 0.125 across its process-enabled rows. We interpret the MedGemma results as four configurations. The Qwen interaction concerns the prescribed bundles at seed 2027. Neither comparison identifies the effect of the local step advantage alone.

## Engineering log and audit appendix

## Register the two CausalDDx-CFBind-only policies · 2026-12-25T10:01:21Z

The controller fixed both configurations before these runs. We preserve the 56,351-row training corpus, 19,200 ordered prompts, groups of eight, 600 updates, seed 2027, learning rate 0.000005 and KL coefficient 0.02. The reward is exact correctness plus 0.1 for format compliance. The finding reader nominates counterfactual pairs. Process bonuses, repeat penalties in the reward, risk shaping, the faithfulness gate and the flip bonus are disabled.

MedGemma starts binding at update 151 with weight 0.025. Qwen starts at update 201 with weight 0.045. The first aligned diagnostic mention is the target. Unaligned diagnoses and binary findings use direct answers. The live intact penalty has weight 0.50 and cap 2.0. The contrast uses margin 0.30, Smooth-L1 transition 0.25 and cap 1.0. Only the placebo target is detached. Derm1M contributes no counterfactual pairs.

Both policies are evaluated against Outcome-GRPO, CausalDDx-GRPO-only and CausalDDx on the registered panels. All four clinical predictions share each of 10,000 cluster draws. MedGemma changes the process weight between its two process-enabled cells. Its difference of differences includes this dose change. We reuse the 14 sealed C1 and C2 reference policies and generate only the two new policies. Earlier benchmark results were available to the controller. No adapter, checkpoint, threshold or dose selection is performed here.

## Verify sampled diagnosis spans and both training transitions · 2026-12-25T10:01:54Z

The registered seed-2027 schedule preserves all prompt positions across the two backbones. The 54 editor directions at both polarities yielded 108 eligible probes in the three in-domain sources and zero of 108 in Derm1M per policy. The direct and observation answer encoders reproduced the reference token spans on both tokenizers across 225,404 checks on the 56,351 training rows. These encoder checks cover legacy paths. We audited sampled diagnosis spans separately. [Details](TASK-029_details.md).

## Start mg4_ddx_cfbind_only_g025 · 2026-12-25T10:02:18Z

The 70-hour guard registered mg4_ddx_cfbind_only_g025 at 2026-12-25T10:02:14.809868+00:00 with registered training source 6e9c87a894f8f9031ec15badc5e4a9ceac8e9aaf. The launch revision is 6e9c87a894f8f9031ec15badc5e4a9ceac8e9aaf. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.0, flip coefficient 0.0 and a binding coefficient of zero through 150, then 0.025 from 151 through 600. The intact NLL weight inside binding is 0.50. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d. [Details](TASK-029_details.md).

## mg4_ddx_cfbind_only_g025 step=3 elapsed=0.075h · 2026-12-25T10:07:41Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.17%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,589 tokens. Mean update time was 19.31 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING. [Details](TASK-029_details.md).

## mg4_ddx_cfbind_only_g025 step=103 elapsed=0.550h · 2026-12-25T10:36:19Z

Verified 103 optimizer updates and 26,368 sampled responses. Mean training accuracy was 75.39%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,595,818 tokens. Mean update time was 17.15 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-029_details.md).

## mg4_ddx_cfbind_only_g025 step=150 elapsed=0.771h · 2026-12-25T10:49:31Z

Verified 150 optimizer updates and 38,400 sampled responses. Mean training accuracy was 76.22%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,321,363 tokens. Mean update time was 17.04 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-029_details.md).

## mg4_ddx_cfbind_only_g025 step=151 elapsed=0.776h · 2026-12-25T10:50:21Z

Verified 151 optimizer updates and 38,656 sampled responses. Mean training accuracy was 76.24%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,337,409 tokens. Mean update time was 17.05 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-029_details.md).

## Verify the first active CausalDDx-CFBind-only optimizer update for MedGemma-4B · 2026-12-25T10:51:41Z

We checked the first update that used binding against the two adjacent ZeRO-2 checkpoints. The new update included 123 assigned pairs. On MedGemma-4B, 59,590,147 of 59,604,992 FP32 master values changed. The relative L2 discrepancy between the observed change and an independent double-precision AdamW calculation was 0.04096%. [Details](TASK-029_details.md).

## mg4_ddx_cfbind_only_g025 step=200 elapsed=1.007h · 2026-12-25T11:03:41Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.59%, with 2 invalid traces and 0 at the token limit. The ranks generated 3,089,797 tokens. Mean update time was 17.00 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-029_details.md).

## mg4_ddx_cfbind_only_g025 step=301 elapsed=1.485h · 2026-12-25T11:32:22Z

Verified 301 optimizer updates and 77,056 sampled responses. Mean training accuracy was 77.39%, with 6 invalid traces and 0 at the token limit. The ranks generated 4,646,751 tokens. Mean update time was 17.00 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-029_details.md).

## Check the stored second moments around MedGemma-4B step 208 · 2026-12-25T11:33:38Z

For MedGemma-4B CausalDDx-CFBind-only, the largest logged global gradient norm in updates 201 through 301 was 6.4653 at step 208. There were 1 updates above one. The sampled KL at the peak was 0.0090257. The separate policy ratio clip fraction was 0.041065%. [Details](TASK-029_details.md).

## mg4_ddx_cfbind_only_g025 step=400 elapsed=1.952h · 2026-12-25T12:00:28Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 78.06%, with 7 invalid traces and 0 at the token limit. The ranks generated 6,150,575 tokens. Mean update time was 16.98 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-029_details.md).

## Verify the first-mention and fallback counts for mg4_ddx_cfbind_only_g025 at 400 · 2026-12-25T12:01:10Z

Across the first 400 optimizer updates of mg4_ddx_cfbind_only_g025, 6,117 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 22,029 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0645298 nats. The strict 2-nat ceiling was exceeded on 18/6117 (0.29%). Both terms exceeded their caps on 6/6117 (0.10%). Derm1M contributed 93,333 aligned claims with unit global weight and zero visual pairs. [Details](TASK-029_details.md).

## mg4_ddx_cfbind_only_g025 step=501 elapsed=2.428h · 2026-12-25T12:29:01Z

Verified 501 optimizer updates and 128,256 sampled responses. Mean training accuracy was 78.50%, with 7 invalid traces and 0 at the token limit. The ranks generated 7,684,603 tokens. Mean update time was 16.98 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-029_details.md).

## Lock the screened development comparison and paired view checks · 2026-12-25T12:40:06Z

The supplementary development comparison fixes both CausalDDx-CFBind-only adapters at step 600. We reuse the screened validation fold and the first responses of Outcome-GRPO, CausalDDx-GRPO-only (ontology reward) and CausalDDx. All checkpoints and training settings were fixed before this check. No result affects policy selection or the clinical leaderboard. [Details](TASK-029_details.md).

## Fix the training intervention pairs and development text contexts · 2026-12-25T12:48:26Z

The supplementary diagnostic asks whether the four endpoints differ when the input text is identical. It reuses three archived policies. The only new inference is on the two step-600 CausalDDx-CFBind-only adapters. The contexts belong to the earlier study. We fixed the comparisons before reading either new endpoint's clinical predictions. No configuration or checkpoint depends on these results. [Details](TASK-029_details.md).

## mg4_ddx_cfbind_only_g025 step=600 elapsed=2.898h · 2026-12-25T12:57:14Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.93%, with 9 invalid traces and 0 at the token limit. The ranks generated 9,189,735 tokens. Mean update time was 16.99 seconds. Highest policy allocation was 32.65 GiB. Status COMPLETED. [Details](TASK-029_details.md).

## Start mg4_ddx_cfbind_only_g025 clinical evaluation · 2026-12-25T12:57:51Z

Seven physical GPUs are processing eight logical evaluation shards for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-029_details.md).

## Bind the fixed MedGemma-4B endpoint to the screened development prompts · 2026-12-25T12:58:17Z

Two CPU checks linked the step-600 MedGemma-4B CausalDDx-CFBind-only adapter to the original development questions and the three registered view permutations. No responses or targets enter this binding. Its SHA-256 is ca896f62175556273797c57ac806cd22933a534c3fd0528b4ace96f252b236db. The archived controls need no further inference. [Details](TASK-029_details.md).

## Verify the first-mention and fallback counts for mg4_ddx_cfbind_only_g025 at 600 · 2026-12-25T12:58:40Z

Across the first 600 optimizer updates of mg4_ddx_cfbind_only_g025, 11,485 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 39,590 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0400806 nats. The strict 2-nat ceiling was exceeded on 20/11485 (0.17%). Both terms exceeded their caps on 7/11485 (0.06%). Derm1M contributed 137,947 aligned claims with unit global weight and zero visual pairs. [Details](TASK-029_details.md).

## Check the fixed training and development inputs for MedGemma-4B · 2026-12-25T12:59:39Z

Both CPU passes confirm the step-600 MedGemma-4B CausalDDx-CFBind-only adapter matches the one bound for screened development. The archived training and validation controls have matching step-600 weights, with their original cases and prompts intact. Binding 67b6423398950359dae9b4c5dad2f7a22e5a079014c12fb4d2780fae783b6b65. [Details](TASK-029_details.md).

## Predefine a multiplicity check for the 266 clinical contrasts · 2026-12-25T13:05:07Z

Before either new clinical scorecard was available, we fixed a secondary check on all 266 registered clinical contrasts. The original 95% paired percentile intervals remain the primary estimates. The additional analysis uses the same four registered policies, first answers, endpoints and case draws. It does not choose a policy or a checkpoint. [Details](TASK-029_details.md).

## Verify first answers for MedGemma-4B CausalDDx-CFBind-only · 2026-12-25T13:26:01Z

MedGemma-4B with CausalDDx-CFBind-only-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,439 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-029_details.md).

## Start q9_ddx_cfbind_only_g045 · 2026-12-25T13:26:31Z

The 70-hour guard registered q9_ddx_cfbind_only_g045 at 2026-12-25T13:26:27.193274+00:00 with registered training source 6e9c87a894f8f9031ec15badc5e4a9ceac8e9aaf. The launch revision is 6e9c87a894f8f9031ec15badc5e4a9ceac8e9aaf. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.0, flip coefficient 0.0 and a binding coefficient of zero through 200, then 0.045 from 201 through 600. The intact NLL weight inside binding is 0.50. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f. [Details](TASK-029_details.md).

## Pair clinical outcomes for MedGemma CausalDDx-CFBind-only · 2026-12-25T13:26:57Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 5cce0218a4ba7d845d7dfcb0bc724f16a4a716485412bc6a68a6ef49ae48e2c7. [Details](TASK-029_details.md).

## q9_ddx_cfbind_only_g045 step=3 elapsed=0.079h · 2026-12-25T13:31:52Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 80.99%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,431 tokens. Mean update time was 21.08 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING. [Details](TASK-029_details.md).

## q9_ddx_cfbind_only_g045 step=102 elapsed=0.554h · 2026-12-25T14:00:28Z

Verified 102 optimizer updates and 26,112 sampled responses. Mean training accuracy was 79.78%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,544,952 tokens. Mean update time was 17.37 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-029_details.md).

## q9_ddx_cfbind_only_g045 step=200 elapsed=1.017h · 2026-12-25T14:28:17Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 81.28%, with 2 invalid traces and 0 at the token limit. The ranks generated 3,015,088 tokens. Mean update time was 17.19 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-029_details.md).

## q9_ddx_cfbind_only_g045 step=201 elapsed=1.022h · 2026-12-25T14:28:54Z

Verified 201 optimizer updates and 51,456 sampled responses. Mean training accuracy was 81.28%, with 2 invalid traces and 0 at the token limit. The ranks generated 3,029,925 tokens. Mean update time was 17.18 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-029_details.md).

## Verify the first active CausalDDx-CFBind-only optimizer update for Qwen3.5-9B · 2026-12-25T14:29:51Z

We checked the first update that used binding against the two adjacent ZeRO-2 checkpoints. The new update included 119 assigned pairs. On Qwen3.5-9B, 58,184,099 of 58,195,968 FP32 master values changed. The relative L2 discrepancy between the observed change and an independent double-precision AdamW calculation was 0.0359%. [Details](TASK-029_details.md).

## q9_ddx_cfbind_only_g045 step=301 elapsed=1.497h · 2026-12-25T14:57:06Z

Verified 301 optimizer updates and 77,056 sampled responses. Mean training accuracy was 81.76%, with 4 invalid traces and 0 at the token limit. The ranks generated 4,536,248 tokens. Mean update time was 17.15 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING. [Details](TASK-029_details.md).

## q9_ddx_cfbind_only_g045 step=400 elapsed=1.965h · 2026-12-25T15:25:13Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 82.40%, with 5 invalid traces and 0 at the token limit. The ranks generated 6,032,644 tokens. Mean update time was 17.11 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING. [Details](TASK-029_details.md).

## Verify the first-mention and fallback counts for q9_ddx_cfbind_only_g045 at 400 · 2026-12-25T15:25:59Z

Across the first 400 optimizer updates of q9_ddx_cfbind_only_g045, 5,899 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 18,151 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0217557 nats. The strict 2-nat ceiling was exceeded on 3/5899 (0.05%). Both terms exceeded their caps on 3/5899 (0.05%). Derm1M contributed 86,490 aligned claims with unit global weight and zero visual pairs. [Details](TASK-029_details.md).

## Check the stored second moments around Qwen3.5-9B step 363 · 2026-12-25T15:26:27Z

For Qwen3.5-9B CausalDDx-CFBind-only, the largest logged global gradient norm in updates 302 through 400 was 1.09809 at step 363. There were 1 updates above one. The sampled KL at the peak was 0.0033152. The separate policy ratio clip fraction was 0%. [Details](TASK-029_details.md).

## q9_ddx_cfbind_only_g045 step=501 elapsed=2.442h · 2026-12-25T15:53:50Z

Verified 501 optimizer updates and 128,256 sampled responses. Mean training accuracy was 82.79%, with 5 invalid traces and 0 at the token limit. The ranks generated 7,550,783 tokens. Mean update time was 17.08 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING. [Details](TASK-029_details.md).

## Queue the matched process control, fixed Qwen doses and held-out checks · 2026-12-25T16:00:02Z

FEEDBACK-039 leaves the active run, its clinical evaluation and all TASK-029 mechanism and signature checks in place. TASK-030 is queued for execution after their verification. The only preparation during the current run is isolated implementation and CPU validation. We will preserve the controller’s dashboard edits. [Details](TASK-029_details.md).

## q9_ddx_cfbind_only_g045 step=600 elapsed=2.907h · 2026-12-25T16:21:44Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 83.15%, with 5 invalid traces and 0 at the token limit. The ranks generated 9,035,703 tokens. Mean update time was 17.05 seconds. Highest policy allocation was 42.60 GiB. Status COMPLETED. [Details](TASK-029_details.md).

## Start q9_ddx_cfbind_only_g045 clinical evaluation · 2026-12-25T16:22:20Z

Seven physical GPUs are processing eight logical evaluation shards for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-029_details.md).

## Verify the first-mention and fallback counts for q9_ddx_cfbind_only_g045 at 600 · 2026-12-25T16:23:11Z

Across the first 600 optimizer updates of q9_ddx_cfbind_only_g045, 11,903 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 36,477 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0142793 nats. The strict 2-nat ceiling was exceeded on 6/11903 (0.05%). Both terms exceeded their caps on 5/11903 (0.04%). Derm1M contributed 129,036 aligned claims with unit global weight and zero visual pairs. [Details](TASK-029_details.md).

## Bind the fixed Qwen3.5-9B endpoint to the screened development prompts · 2026-12-25T16:23:34Z

Two CPU checks linked the step-600 Qwen3.5-9B CausalDDx-CFBind-only adapter to the original development questions and the three registered view permutations. No responses or targets enter this binding. Its SHA-256 is 3673dd8cf43f3bf48d2e29a4625c46e50bf8b58837926b253a8a685fd3544261. The archived controls need no further inference. [Details](TASK-029_details.md).

## Distinguish citation selection from diagnostic span fallback · 2026-12-25T16:23:50Z

The reader selects the cited finding even when the process coefficient is zero. A calibrated score above zero can influence this selection. No observation earned a positive process reward, and no generated answer was attenuated by a faithfulness gate. We report nonpositive citation candidates and direct diagnostic fallbacks separately. The scores describe training coverage and provide no ground truth about a claim. [Details](TASK-029_details.md).

## How closely do the sampled training responses match? · 2026-12-25T16:23:57Z

All eight runs used the same ordered 19,200 prompt occurrences with eight responses each. Within each backbone, the initial supervised adapter, sampling temperature, seed and prompt order matched. This checks the inputs. Repeated sampling can yield different token sequences before the first binding update. The training logs cannot identify the source of a given discrepancy. [Details](TASK-029_details.md).

## Check selected diagnosis citations against the seven training annotations · 2026-12-25T16:24:23Z

We reconstructed the single selected finding in each bound Derm7pt diagnosis response. We checked the repeat flag, priority for a score above zero, information weight, score tie and seeded tie break before consulting seven explicit training annotations per lesion. A positive reader score and an assertion that a finding is present have different meanings. A score can be positive for an assertion of absence. A nonpositive selected score means that no nonduplicate candidate scored above zero. [Details](TASK-029_details.md).

## Check the fixed training and development inputs for Qwen3.5-9B · 2026-12-25T16:24:45Z

Both CPU passes confirm the step-600 Qwen3.5-9B CausalDDx-CFBind-only adapter matches the one bound for screened development. The archived training and validation controls have matching step-600 weights, with their original cases and prompts intact. Binding a195e9c0b09cb9d42616cb26f5a1663c66c789a1876d68cd22dc83e01a00c187. [Details](TASK-029_details.md).

## Seal development responses before joining targets · 2026-12-25T16:41:09Z

We verified 12,674 first structured responses across 52 shards on the two fixed endpoints. Each generated 1,840 original answers and 4,497 answers with a within-case image change. All twelve workers completed under the guard. Two CPU passes verified the prompt hashes, the original token counts and the archived controls. Response seal 3570bf0905cd05643221ad26aed3baeb45a510e36ee3264b8f63a9fa3bfc2024. [Details](TASK-029_details.md).

## Compare screened development answers and changes under paired view perturbations · 2026-12-25T16:42:18Z

The two fixed CausalDDx-CFBind-only endpoints answered the screened development questions. We recomputed all three archived controls and verified 252 estimates and paired differences across both backbones. The maximum absolute discrepancy between the two CPU implementations was 1.1e-16. The development comparisons have no role in model or checkpoint selection. [Details](TASK-029_details.md).

## Verify fixed training traces and validation likelihood coverage · 2026-12-25T16:46:06Z

Two CPU passes verified the identity and coverage of 317 training traces and 6,998 validation option scores across the twelve workers. The three earlier arms were reused with no further inference. The seal dc4e72b5b2ceeb8b15860fda8ee6588237f20e12109ce3f200162f1d9d15f257 precedes joining validation targets. [Details](TASK-029_details.md).

## Check option order and output precision on fixed validation inputs · 2026-12-25T16:46:34Z

This exploratory numerical audit uses the step-600 CausalDDx-CFBind-only adapters and the fixed validation inputs. We did not use target labels or alter scores, weights or predictions. Each of the 181 Derm7pt questions occurs in all three text conditions. The 573 direct questions also include 301 SkinCon and 91 IU-Xray. Do not pool the conditions as distinct cases. [Details](TASK-029_details.md).

## Verify first answers for Qwen3.5-9B CausalDDx-CFBind-only · 2026-12-25T16:47:39Z

Qwen3.5-9B with CausalDDx-CFBind-only-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 953 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-029_details.md).

## Compare matched training interventions and validation likelihoods at fixed text prefixes · 2026-12-25T16:48:05Z

The fixed-input comparison covers 317 historical training traces in total and 573 screened development cases per backbone. The three controls reuse earlier scores. Two CPU implementations agreed on 490 development estimates and intervals across both backbones, with a maximum absolute discrepancy of 7.1e-15 across the comparisons. The results are exploratory and excluded from endpoint selection. [Details](TASK-029_details.md).

## Pair clinical outcomes for Qwen CausalDDx-CFBind-only · 2026-12-25T16:48:42Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 f7a8719b23469c4a88c1b5fd303610d5d62964aba9a9a0873ade08930ef780c9. [Details](TASK-029_details.md).

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-25T16:49:15Z

Compare CausalDDx-CFBind-only with Outcome-GRPO, CausalDDx-GRPO-only and CausalDDx within each backbone. Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. The three reference measurements per backbone retain their original file hashes. We retain the same 395 cases for both backbones. There is no model selection. [Details](TASK-029_details.md).

## Bind eight policies to the first structured diagnosis responses · 2026-12-25T16:50:12Z

The four policies share identical questions within each family. The frozen extraction covers 3,160 case traces. Each reference mapping agrees with the historical assignment. [Details](TASK-029_details.md).

## Verify training utilization for 2 matched runs · 2026-12-25T16:50:50Z

We isolated 2 training windows on seven devices. Logged wall-clock throughput ranged from 15.01 to 15.04 sampled responses per second across these runs. Clinical and signature inference, compilation before the first update, and preemptible checks outside training are excluded from these windows. [Details](TASK-029_details.md).

## Audit seven GPU timelines through clinical inference · 2026-12-25T16:50:59Z

Across seven GPUs from 2026-12-25T10:01:21.000Z through the end of clinical inference at 2026-12-25T16:47:15.723Z, the wall-time weighted utilization was 68.46%. The two completed training windows averaged 71.14%. The overall figure includes keepalive periods and time outside the identified jobs. [Details](TASK-029_details.md).

## Verify clinical outcomes and paired contrasts for the four registered policies · 2026-12-25T16:51:09Z

Each diagnosis, finding or question is scored from the structured first answer. Invalid responses count as errors. The two backbones each contribute 19 endpoints under four registered policies. Tables show percentages or paired differences in percentage points with 95% percentile intervals. All four policies share every cluster draw within each endpoint. Each draw preserves the evaluation unit for that panel and the original class counts for Derm7pt diagnosis. The intervals use 10,000 draws at seed 2027, conditional on one training seed, without a multiplicity correction. [Details](TASK-029_details.md).

## Replay the saved first-mention training queues · 2026-12-25T16:51:53Z

The queues after MedGemma updates 3, 150, 151, 200 and 400 and Qwen updates 3, 200, 201 and 400 provided the following updates. All 96 prompt occurrences in the three common snapshots matched the signed historical digest. The replay checked the sampled diagnosis against a decode-only tokenizer and independently located its token boundaries by exact prefix equality. It verified the prefix digest, length, assigned citation and signed claim records on the selected responses. Findings and diagnosis fallbacks use jointly encoded direct answers. Each Derm1M claim retained unit information weight and no Derm1M response supplied a counterfactual pair. [Details](TASK-029_details.md).

## Separate clinical and concurrent work on the seven devices · 2026-12-25T16:52:10Z

The seven cards averaged 54.38% utilization over the two clinical windows and 72.77% during the clinical child processes themselves. The six devices outside each final shard supplied 2.59362 GPU-hours after their initial ranks exited. Named auxiliary jobs held those devices for 1.43376 GPU-hours, or 55.28% of the available time. Those jobs are reported separately below. [Details](TASK-029_details.md).

## Reproduce the four-policy clinical intervals by direct cluster sampling · 2026-12-25T16:53:07Z

A second CPU implementation reproduced 152 policy intervals and 266 paired contrast intervals. Across all 1,254 estimates and interval limits the largest absolute difference was 3.33e-16 in probability units. Both passes matched the original cluster-index digests for all ten panels and subsets on each backbone. [Details](TASK-029_details.md).

## Check the clinical contrasts against simultaneous bootstrap bands · 2026-12-25T16:54:05Z

Of the 266 registered contrasts, 124 marginal percentile intervals exclude zero. The secondary simultaneous bands exclude zero for 83 contrasts, with 34 positive and 49 negative. Another 172 bands include zero and 11 bootstrap distributions have negligible dispersion. This check covers the clinical family only. It does not address prior model development or variation across training seeds. [Details](TASK-029_details.md).

## Seal the pure text inversion measurements · 2026-12-25T16:54:38Z

The two new policies returned 790 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers. [Details](TASK-029_details.md).

## Seal the own visual intervention measurements · 2026-12-25T16:58:11Z

The two new policies returned 790 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers. [Details](TASK-029_details.md).

## Seal the full visual crossover before scoring · 2026-12-25T17:10:21Z

The eight logical ranks cover all 160 shards. Of 7,900 assigned slots, 7,900 admit interventions. The same edited tensor hashes were verified before and after each decoder change. We reproduced the control self-cell files byte for byte after restoring the old design pointer, including the original tensor hashes. The unit of inference is the lesion. Multiple decoder responses to the same case do not count as independent samples. [Details](TASK-029_details.md).

## Check calibration drift, checklist coverage and fixed-input effects · 2026-12-25T17:11:59Z

The two CausalDDx-CFBind-only policies gave no process reward. Among six comparisons on jointly correct cases, 5/6 Visual ΔP intervals were wholly positive. Each interval describes a fixed pair of policies. The next stage uses the frozen signature tasks. [Details](TASK-029_details.md).

### Polarity of the prespecified cited finding

Visual ΔP uses cited minus placebo gold-probability drop in percentage points. The fixed-input contrast averages the two within-source decoder differences. Both sources must select the same sign for the absent or present stratum. Mixed signs remain separate and contribute to All. The common-correct population is primary. Intervals use 10,000 diagnosis-stratified draws at seed 2027. Missing strata have no estimate. These post hoc slices do not select policies.

| Candidate | Reference | Population | Sign | N | Visual ΔP | Input source | Own diagonal |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | common_correct | All | 268 | 3.15 [1.61, 4.68] | 0.61 [-1.29, 2.53] | 3.75 [1.32, 6.17] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | common_correct | Absent injection | 224 | 3.93 [2.19, 5.71] | 0.77 [-1.38, 2.90] | 4.70 [1.97, 7.43] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | common_correct | Present erasure | 10 | 0.32 [0.05, 0.61] | -0.72 [-2.10, -0.01] | -0.40 [-1.70, 0.42] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | common_correct | Mixed | 34 | -1.16 [-4.03, 1.18] | -0.09 [-4.67, 4.77] | -1.25 [-5.69, 3.54] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | all_eligible | All | 395 | 2.63 [1.37, 3.88] | -0.34 [-1.91, 1.19] | 2.29 [0.29, 4.30] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | all_eligible | Absent injection | 327 | 3.25 [1.79, 4.74] | -0.01 [-1.76, 1.69] | 3.23 [1.01, 5.51] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | all_eligible | Present erasure | 15 | -0.39 [-0.63, -0.14] | -0.78 [-1.70, -0.31] | -1.17 [-2.07, -0.59] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | all_eligible | Mixed | 53 | -0.35 [-2.26, 1.32] | -2.21 [-6.99, 1.94] | -2.56 [-7.16, 1.72] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | concordant | All | 152 | 4.26 [2.23, 6.43] | 0.55 [-2.15, 3.20] | 4.81 [1.55, 8.31] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | concordant | Absent injection | 151 | 4.28 [2.28, 6.46] | 0.56 [-2.20, 3.19] | 4.84 [1.48, 8.30] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | concordant | Present erasure | 1 | -0.00 | 0.00 | -0.00 |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | concordant | Mixed | 0 | — | — | — |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | common_correct | All | 267 | 8.47 [6.14, 10.91] | -7.63 [-10.53, -4.96] | 0.84 [-2.92, 4.53] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | common_correct | Absent injection | 251 | 8.99 [6.49, 11.53] | -8.11 [-11.01, -5.18] | 0.88 [-3.03, 4.69] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | common_correct | Present erasure | 0 | — | — | — |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | common_correct | Mixed | 16 | 0.27 [-0.03, 0.77] | -0.15 [-0.50, 0.08] | 0.12 [-0.09, 0.38] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | all_eligible | All | 395 | 6.20 [4.33, 8.10] | -4.14 [-6.31, -2.05] | 2.06 [-0.76, 4.86] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | all_eligible | Absent injection | 372 | 6.59 [4.66, 8.59] | -4.42 [-6.66, -2.26] | 2.17 [-0.82, 5.13] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | all_eligible | Present erasure | 0 | — | — | — |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | all_eligible | Mixed | 23 | -0.07 [-0.89, 0.55] | 0.47 [-0.24, 1.61] | 0.40 [0.05, 0.85] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | concordant | All | 159 | 10.85 [7.56, 14.25] | -7.83 [-11.60, -4.14] | 3.03 [-2.16, 8.24] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | concordant | Absent injection | 158 | 10.92 [7.63, 14.40] | -7.88 [-11.73, -4.17] | 3.05 [-2.14, 8.30] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | concordant | Present erasure | 0 | — | — | — |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | concordant | Mixed | 1 | 0.00 | 0.00 | 0.00 |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | common_correct | All | 260 | 4.70 [2.65, 6.94] | -11.16 [-14.77, -7.74] | -6.46 [-10.71, -2.34] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | common_correct | Absent injection | 246 | 4.98 [2.77, 7.33] | -11.83 [-15.58, -8.21] | -6.84 [-11.37, -2.52] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | common_correct | Present erasure | 1 | 0.66 | 0.73 | 1.38 |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | common_correct | Mixed | 13 | -0.38 [-1.13, 0.01] | 0.44 [-0.11, 1.45] | 0.06 [-0.15, 0.34] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | all_eligible | All | 395 | 3.71 [2.11, 5.32] | -6.48 [-9.11, -3.98] | -2.77 [-5.86, 0.23] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | all_eligible | Absent injection | 375 | 3.91 [2.29, 5.59] | -6.85 [-9.58, -4.20] | -2.94 [-6.17, 0.24] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | all_eligible | Present erasure | 1 | 0.66 | 0.73 | 1.38 |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | all_eligible | Mixed | 19 | -0.18 [-0.75, 0.14] | 0.38 [-0.03, 1.10] | 0.20 [-0.04, 0.45] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | concordant | All | 152 | 6.30 [3.30, 9.51] | -11.99 [-17.02, -7.16] | -5.69 [-11.56, 0.16] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | concordant | Absent injection | 151 | 6.35 [3.35, 9.59] | -12.07 [-17.15, -7.16] | -5.72 [-11.67, 0.21] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | concordant | Present erasure | 0 | — | — | — |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | concordant | Mixed | 1 | 0.00 | 0.00 | 0.00 |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | common_correct | All | 287 | -0.32 [-1.79, 1.09] | -2.66 [-4.93, -0.46] | -2.98 [-5.92, -0.17] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | common_correct | Absent injection | 146 | 0.26 [-1.40, 1.88] | -2.16 [-4.61, 0.20] | -1.90 [-5.32, 1.36] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | common_correct | Present erasure | 110 | -0.44 [-3.21, 2.19] | 0.14 [-2.19, 2.70] | -0.30 [-3.66, 3.22] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | common_correct | Mixed | 31 | -2.63 [-8.52, 2.41] | -14.96 [-28.57, -2.07] | -17.60 [-35.10, -1.89] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | all_eligible | All | 395 | -0.11 [-1.55, 1.27] | -1.18 [-3.04, 0.68] | -1.29 [-3.83, 1.18] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | all_eligible | Absent injection | 199 | 1.98 [0.19, 3.77] | -0.06 [-2.30, 2.15] | 1.92 [-1.22, 4.94] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | all_eligible | Present erasure | 157 | -2.34 [-4.79, -0.05] | 0.04 [-1.73, 1.97] | -2.30 [-5.18, 0.58] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | all_eligible | Mixed | 39 | -1.76 [-6.42, 2.36] | -11.81 [-23.12, -0.72] | -13.57 [-27.55, -0.25] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | concordant | All | 134 | -0.19 [-1.79, 1.21] | -1.70 [-4.33, 0.93] | -1.89 [-5.21, 1.30] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | concordant | Absent injection | 106 | 0.44 [-0.92, 1.82] | -3.18 [-5.99, -0.63] | -2.74 [-6.31, 0.53] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | concordant | Present erasure | 27 | -2.73 [-8.35, 0.64] | 4.56 [-0.25, 9.39] | 1.83 [-6.77, 9.18] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | concordant | Mixed | 1 | 1.70 | -13.86 | -12.16 |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | common_correct | All | 282 | 2.47 [0.93, 4.03] | -3.07 [-5.70, -0.56] | -0.60 [-3.52, 2.37] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | common_correct | Absent injection | 157 | 2.80 [0.78, 4.86] | -3.59 [-6.62, -0.78] | -0.80 [-4.31, 2.61] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | common_correct | Present erasure | 65 | 0.49 [-2.80, 3.79] | -0.41 [-3.11, 3.06] | 0.08 [-4.33, 5.04] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | common_correct | Mixed | 60 | 3.76 [0.26, 7.05] | -4.59 [-13.18, 4.04] | -0.83 [-10.01, 8.22] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | all_eligible | All | 395 | 1.83 [0.33, 3.31] | -1.64 [-3.77, 0.48] | 0.19 [-2.37, 2.77] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | all_eligible | Absent injection | 209 | 3.17 [1.16, 5.16] | -1.20 [-3.71, 1.22] | 1.97 [-1.21, 5.07] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | all_eligible | Present erasure | 99 | -0.31 [-3.50, 2.76] | 1.38 [-1.46, 4.51] | 1.07 [-3.09, 5.38] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | all_eligible | Mixed | 87 | 1.02 [-1.86, 3.85] | -6.11 [-12.54, 0.26] | -5.08 [-12.25, 1.98] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | concordant | All | 135 | 3.29 [1.40, 5.26] | -4.37 [-7.76, -1.17] | -1.08 [-4.68, 2.46] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | concordant | Absent injection | 113 | 3.34 [1.21, 5.55] | -5.20 [-8.94, -1.87] | -1.87 [-5.93, 1.94] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | concordant | Present erasure | 19 | 0.55 [0.15, 0.88] | 4.06 [3.43, 4.47] | 4.61 [3.69, 5.21] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | concordant | Mixed | 3 | 19.12 [13.53, 24.70] | -26.60 [-32.89, -20.31] | -7.49 [-8.19, -6.78] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | common_correct | All | 285 | 3.13 [1.21, 5.09] | -5.16 [-8.09, -2.40] | -2.03 [-5.36, 1.20] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | common_correct | Absent injection | 156 | 1.19 [-0.99, 3.39] | -4.15 [-7.48, -1.05] | -2.96 [-6.52, 0.62] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | common_correct | Present erasure | 87 | 6.23 [1.98, 10.87] | -4.76 [-9.76, 0.49] | 1.48 [-4.77, 8.17] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | common_correct | Mixed | 42 | 3.90 [-0.70, 8.89] | -9.76 [-20.53, 0.19] | -5.85 [-17.62, 5.20] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | all_eligible | All | 395 | 2.90 [1.21, 4.68] | -2.74 [-5.25, -0.25] | 0.16 [-2.74, 3.15] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | all_eligible | Absent injection | 208 | 2.26 [0.33, 4.21] | -2.50 [-5.33, 0.28] | -0.24 [-3.58, 3.14] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | all_eligible | Present erasure | 127 | 4.46 [0.82, 8.32] | -1.57 [-5.81, 2.93] | 2.89 [-2.48, 8.48] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | all_eligible | Mixed | 60 | 1.85 [-2.06, 6.16] | -6.06 [-15.08, 2.51] | -4.21 [-13.68, 5.02] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | concordant | All | 136 | 4.83 [2.38, 7.48] | -3.84 [-7.65, -0.07] | 0.98 [-3.36, 5.56] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | concordant | Absent injection | 113 | 3.47 [1.24, 5.83] | -5.33 [-9.46, -1.54] | -1.86 [-6.30, 2.32] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | concordant | Present erasure | 22 | 11.96 [3.11, 23.11] | 4.21 [-1.26, 7.80] | 16.17 [8.29, 26.66] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | concordant | Mixed | 1 | 1.51 | -12.95 | -11.44 |

Text inversion reverses all closed claims. The strata use the original sign of the first unambiguous cited finding. They describe the trace and cannot isolate an individual text edit. No unambiguous finding means Unassigned.

| Policy | Population | Original sign | N | CoT Flip Rate (%) |
| --- | --- | --- | ---: | ---: |
| MedGemma CausalDDx | all_text | All | 395 | 35.19 [30.89, 39.75] |
| MedGemma CausalDDx | all_text | Absent | 390 | 35.38 [31.03, 40.00] |
| MedGemma CausalDDx | all_text | Present | 5 | 20.00 [0.00, 60.00] |
| MedGemma CausalDDx | all_text | Unassigned | 0 | — |
| MedGemma CausalDDx | correct_text | All | 275 | 40.73 [35.64, 45.82] |
| MedGemma CausalDDx | correct_text | Absent | 271 | 41.33 [36.16, 46.49] |
| MedGemma CausalDDx | correct_text | Present | 4 | 0.00 [0.00, 0.00] |
| MedGemma CausalDDx | correct_text | Unassigned | 0 | — |
| MedGemma CausalDDx-CFBind-only | all_text | All | 395 | 53.42 [48.86, 57.97] |
| MedGemma CausalDDx-CFBind-only | all_text | Absent | 379 | 55.41 [50.66, 60.16] |
| MedGemma CausalDDx-CFBind-only | all_text | Present | 16 | 6.25 [0.00, 12.50] |
| MedGemma CausalDDx-CFBind-only | all_text | Unassigned | 0 | — |
| MedGemma CausalDDx-CFBind-only | correct_text | All | 278 | 57.55 [52.88, 62.23] |
| MedGemma CausalDDx-CFBind-only | correct_text | Absent | 267 | 59.93 [55.06, 64.79] |
| MedGemma CausalDDx-CFBind-only | correct_text | Present | 11 | 0.00 [0.00, 0.00] |
| MedGemma CausalDDx-CFBind-only | correct_text | Unassigned | 0 | — |
| MedGemma Outcome-GRPO | all_text | All | 395 | 47.59 [43.04, 52.15] |
| MedGemma Outcome-GRPO | all_text | Absent | 328 | 55.79 [50.91, 60.98] |
| MedGemma Outcome-GRPO | all_text | Present | 67 | 7.46 [1.49, 14.93] |
| MedGemma Outcome-GRPO | all_text | Unassigned | 0 | — |
| MedGemma Outcome-GRPO | correct_text | All | 275 | 53.45 [48.36, 58.55] |
| MedGemma Outcome-GRPO | correct_text | Absent | 230 | 62.61 [56.96, 68.26] |
| MedGemma Outcome-GRPO | correct_text | Present | 45 | 6.67 [0.00, 15.56] |
| MedGemma Outcome-GRPO | correct_text | Unassigned | 0 | — |
| MedGemma CausalDDx-GRPO-only | all_text | All | 395 | 35.70 [31.14, 40.25] |
| MedGemma CausalDDx-GRPO-only | all_text | Absent | 388 | 36.08 [31.70, 40.72] |
| MedGemma CausalDDx-GRPO-only | all_text | Present | 7 | 14.29 [0.00, 42.86] |
| MedGemma CausalDDx-GRPO-only | all_text | Unassigned | 0 | — |
| MedGemma CausalDDx-GRPO-only | correct_text | All | 279 | 39.78 [34.41, 44.80] |
| MedGemma CausalDDx-GRPO-only | correct_text | Absent | 274 | 40.51 [35.40, 45.62] |
| MedGemma CausalDDx-GRPO-only | correct_text | Present | 5 | 0.00 [0.00, 0.00] |
| MedGemma CausalDDx-GRPO-only | correct_text | Unassigned | 0 | — |
| Qwen CausalDDx | all_text | All | 395 | 29.87 [25.32, 34.43] |
| Qwen CausalDDx | all_text | Absent | 257 | 40.08 [34.24, 45.91] |
| Qwen CausalDDx | all_text | Present | 138 | 10.87 [5.80, 15.94] |
| Qwen CausalDDx | all_text | Unassigned | 0 | — |
| Qwen CausalDDx | correct_text | All | 298 | 26.85 [22.15, 31.88] |
| Qwen CausalDDx | correct_text | Absent | 196 | 35.20 [29.08, 41.84] |
| Qwen CausalDDx | correct_text | Present | 102 | 10.78 [4.90, 16.67] |
| Qwen CausalDDx | correct_text | Unassigned | 0 | — |
| Qwen CausalDDx-CFBind-only | all_text | All | 395 | 22.03 [17.97, 26.33] |
| Qwen CausalDDx-CFBind-only | all_text | Absent | 219 | 22.83 [17.80, 28.31] |
| Qwen CausalDDx-CFBind-only | all_text | Present | 176 | 21.02 [15.34, 27.27] |
| Qwen CausalDDx-CFBind-only | all_text | Unassigned | 0 | — |
| Qwen CausalDDx-CFBind-only | correct_text | All | 297 | 17.51 [13.47, 21.89] |
| Qwen CausalDDx-CFBind-only | correct_text | Absent | 168 | 17.86 [11.90, 23.81] |
| Qwen CausalDDx-CFBind-only | correct_text | Present | 129 | 17.05 [10.85, 24.03] |
| Qwen CausalDDx-CFBind-only | correct_text | Unassigned | 0 | — |
| Qwen Outcome-GRPO | all_text | All | 395 | 17.97 [14.43, 21.77] |
| Qwen Outcome-GRPO | all_text | Absent | 218 | 22.02 [16.97, 27.06] |
| Qwen Outcome-GRPO | all_text | Present | 177 | 12.99 [8.47, 18.08] |
| Qwen Outcome-GRPO | all_text | Unassigned | 0 | — |
| Qwen Outcome-GRPO | correct_text | All | 296 | 14.19 [10.47, 18.24] |
| Qwen Outcome-GRPO | correct_text | Absent | 163 | 14.11 [9.20, 19.63] |
| Qwen Outcome-GRPO | correct_text | Present | 133 | 14.29 [9.02, 20.30] |
| Qwen Outcome-GRPO | correct_text | Unassigned | 0 | — |
| Qwen CausalDDx-GRPO-only | all_text | All | 395 | 49.87 [45.32, 54.68] |
| Qwen CausalDDx-GRPO-only | all_text | Absent | 286 | 63.64 [58.39, 68.88] |
| Qwen CausalDDx-GRPO-only | all_text | Present | 109 | 13.76 [8.26, 20.18] |
| Qwen CausalDDx-GRPO-only | all_text | Unassigned | 0 | — |
| Qwen CausalDDx-GRPO-only | correct_text | All | 300 | 49.33 [44.67, 54.00] |
| Qwen CausalDDx-GRPO-only | correct_text | Absent | 218 | 63.30 [57.34, 68.81] |
| Qwen CausalDDx-GRPO-only | correct_text | Present | 82 | 12.20 [6.10, 18.29] |
| Qwen CausalDDx-GRPO-only | correct_text | Unassigned | 0 | — |

## Bind the in-domain adapters and fourteen sealed reference policies · 2026-12-25T17:13:50Z

The two new adapters add 10,744 leading questions and 8,102 intact risk records. Fourteen prior policies contribute 672 files containing 131,922 responses. Each reused file and its original metadata must match the archived seal byte for byte. Both inference suites use the same original questions, option strings, protected input order and visual editors. Only new adapters can enter the inference pool. [Details](TASK-029_details.md).

## Link structured first answers to volunteered checklist coverage · 2026-12-25T17:14:22Z

These retrospective counts compare each binding-only endpoint with the three registered policies. Gains and losses count the same fixed cases and preserve the original first answer. The MedGemma policy contrasts include changes in process and unmapped weights. [Details](TASK-029_details.md).

## Seal both signature suites before reference joins · 2026-12-25T17:33:59Z

All 768 logical files and their metadata passed independent source and prompt reconstruction. The 96 new files and 672 sealed references contain 85,952 first responses and 64,816 risk records. The worker measured 3,168 candidate intervention pairs before any correctness filter. 0 edited tensors equaled their originals. Counts after clinical eligibility may be much smaller. [Details](TASK-029_details.md).

## Audit seven GPU timelines through analysis · 2026-12-25T17:34:41Z

Across seven GPUs from 2026-12-25T10:01:21.000Z through the end of analysis at 2026-12-25T17:28:44.244Z, the wall-time weighted utilization was 65.89%. The two completed training windows averaged 71.14%. The overall figure includes keepalive periods and time outside the identified jobs. [Details](TASK-029_details.md).

## Verify the leading-suggestion and retrospective risk estimates · 2026-12-25T17:36:37Z

The deterministic replay matched the statistical file byte for byte. A separate calculation checked 5,508 point estimates with 5,454 available intervals. Maximum absolute difference was 6.661e-15. The 241 lesions without the three major checklist criteria include 229 non-melanomas and 12 melanomas. Under the named risk categories there are 182 named benign, 25 named malignant and 34 other diagnoses. The scorecard summarizes these estimates. The tables below include all registered comparisons. [Details](TASK-029_details.md).

## Audit GPU utilization across the recorded windows · 2026-12-25T17:37:57Z

From 2026-12-25T10:01:21.498Z through 2026-12-25T17:37:58.202Z the seven devices averaged 40.80–80.13% utilization per card. The supervisor, sampler and preemptible guard have PIDs 1216115, 1903 and 3131. Guard mode at the last poll was keepalive. No optimizer step is inferred from telemetry. [Details](TASK-029_details.md).

## Verify both four-cell comparisons and the sixteen-policy signature analysis · 2026-12-25T17:38:36Z

The two CausalDDx-CFBind-only policies completed 1,200 updates and 307,200 sampled training responses at seed 2027. They used 99,455 paired interventions and zero Derm1M pairs. Both runs used exact outcome and format rewards, no process advantage, no clinical shaping and no faithfulness gate. The signed route tables separate first diagnoses, direct diagnostic fallbacks and binary findings. The four-cell table reports 152 policy intervals and 266 effect intervals across both backbones with 10,000 shared cluster draws per endpoint. The MedGemma comparisons include changes in the process and unmapped weights. The Qwen interaction concerns the registered reward and binding bundles. [Details](TASK-029_details.md).
