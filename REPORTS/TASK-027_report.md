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

Pending sealed inference.

### Signature C2 · Retrospective rule-out and risk escalation

Pending sealed inference.

[Clinical intervals, polarity counts, training and audit receipts](TASK-027_details.md)

## Engineering log and audit appendix

<!-- archived comparisons start -->

<details><summary>Historical comparisons</summary>

The following tables preserve the earlier schedules and the original MedGemma process comparison. CausalDDx-v1 used (0.25, 0.015) on MedGemma and (0.25, 0.045) on Qwen. The C1 and C2 companion rows use the same panels and definitions as the main estimates. Unabridged scorecard source SHA-256 3352490543472794a3fb96ac195898edf9bdadcc6132bf3ccc6d250f629b4ae5.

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
