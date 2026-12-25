# TASK-028 · Five-specialty clinical evaluation

## Unified Canonical Scorecard

### Locked CausalDDx across five specialties

Read each pair or group of percentages in the order of the metric column. Dermatology and thoracic radiology use the sealed in-domain structured protocol. The three added specialties use raw first answers. Different prompts and populations preclude pooling across specialties.

| Specialty | Endpoint | Metrics in order | MedGemma-4B | Qwen3.5-9B |
| --- | --- | --- | ---: | ---: |
| Dermatology | Derm7pt | BAcc · Mal. Sens. | 55.87 · 57.43 | 55.70 · 62.38 |
| Dermatology | DDI | BAcc · Mal. Sens. | 64.57 · 59.65 | 65.17 · 67.25 |
| Dermatology | DDI V–VI | BAcc · Mal. Sens. | 58.04 · 43.75 | 60.83 · 56.25 |
| Dermatology | Fitzpatrick17k | BAcc · Mal. Sens. | 76.10 · 66.80 | 77.50 · 68.93 |
| Dermatology | Derm7pt checklist | Pos. F1 · Neg. Spec. | 48.65 · 94.53 | 59.97 · 91.00 |
| Dermatology | SkinCon all | Pos. F1 · Neg. Spec. | 55.87 · 92.30 | 62.33 · 94.02 |
| Dermatology | SkinCon seen | Pos. F1 · Neg. Spec. | 62.84 · 92.85 | 65.13 · 93.26 |
| Dermatology | SkinCon unseen | Pos. F1 · Neg. Spec. | 14.03 · 90.31 | 31.01 · 96.77 |
| Thoracic radiology | IU-Xray | Pos. F1 · Neg. Spec. | 84.78 · 99.64 | 88.42 · 99.64 |
| Ophthalmology | RFMiD screening | BAcc · Abnormal Sens. · Normal Spec. | 84.94 · 75.10 · 94.78 | 83.43 · 71.34 · 95.52 |
| Ophthalmology | RFMiD findings | Pos. F1 · Neg. Spec. | 10.01 · 92.02 | 23.93 · 82.20 |
| Breast ultrasound | BUSI diagnosis | BAcc · Mal. Sens. · Normal Spec. | 36.30 · 11.43 · 0.00 | 54.08 · 89.52 · 36.09 |
| Pathology | PathVQA closed | Acc · BAcc · Pos. F1 · Neg. Spec. | 66.66 · 67.44 · 65.15 · 77.17 | 63.56 · 62.29 · 69.86 · 46.38 |
| Pathology | PathVQA open | Token Recall · Token F1 | 3.75 · 1.70 | 2.92 · 2.75 |

MedGemma-4B uses CausalDDx (0.125, 0.025). Qwen3.5-9B uses CausalDDx (0.25, 0.045). The controller fixed both adapters before cross-specialty generation. CausalDDx-GRPO-only includes full outcome and finding-mediated process RL without counterfactual visual binding. Its MedGemma control is the ontology variant. The Qwen control uses the ontology variant. Occlusion-GRPO uses the image occlusion V-PMI reward.

### Dermatology and thoracic radiology

| Backbone | Policy | Derm7pt BAcc | Derm7pt Mal. Sens. | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B | Outcome-GRPO | 55.62 | 52.48 | 61.97 | 53.22 | 54.91 | 37.50 | 76.77 | 66.47 | 44.31 |
| MedGemma-4B | Occlusion-GRPO | 54.32 | 50.50 | 61.83 | 47.37 | 58.81 | 33.33 | 72.87 | 57.60 | 43.89 |
| MedGemma-4B | CausalDDx-GRPO-only | 58.05 | 54.46 | 61.20 | 54.97 | 54.19 | 35.42 | 76.67 | 67.60 | 44.31 |
| MedGemma-4B | CausalDDx | 55.87 | 57.43 | 64.57 | 59.65 | 58.04 | 43.75 | 76.10 | 66.80 | 43.89 |
| Qwen3.5-9B | Outcome-GRPO | 57.20 | 60.40 | 64.85 | 71.35 | 59.04 | 58.33 | 77.67 | 70.20 | 43.33 |
| Qwen3.5-9B | Occlusion-GRPO | 58.30 | 63.37 | 63.26 | 65.50 | 56.03 | 47.92 | 76.70 | 68.07 | 44.03 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 61.58 | 67.33 | 64.13 | 74.85 | 61.01 | 66.67 | 78.87 | 74.53 | 43.19 |
| Qwen3.5-9B | CausalDDx | 55.70 | 62.38 | 65.17 | 67.25 | 60.83 | 56.25 | 77.50 | 68.93 | 43.61 |

| Backbone | Policy | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B | Outcome-GRPO | 54.26 | 91.19 | 59.97 | 93.55 | 62.92 | 92.70 | 25.85 | 96.64 | 83.33 | 99.10 |
| MedGemma-4B | Occlusion-GRPO | 47.98 | 91.05 | 57.12 | 92.90 | 60.28 | 92.06 | 23.14 | 95.94 | 82.61 | 99.46 |
| MedGemma-4B | CausalDDx-GRPO-only | 53.53 | 92.64 | 49.82 | 89.84 | 63.30 | 93.12 | 8.72 | 77.97 | 83.87 | 99.46 |
| MedGemma-4B | CausalDDx | 48.65 | 94.53 | 55.87 | 92.30 | 62.84 | 92.85 | 14.03 | 90.31 | 84.78 | 99.64 |
| Qwen3.5-9B | Outcome-GRPO | 61.98 | 89.21 | 62.85 | 94.42 | 65.59 | 93.58 | 28.28 | 97.44 | 86.02 | 99.64 |
| Qwen3.5-9B | Occlusion-GRPO | 64.94 | 82.09 | 57.85 | 92.08 | 60.83 | 91.23 | 28.37 | 95.15 | 87.23 | 99.64 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 58.00 | 93.90 | 64.52 | 95.30 | 67.13 | 94.50 | 28.57 | 98.17 | 86.02 | 99.64 |
| Qwen3.5-9B | CausalDDx | 59.97 | 91.00 | 62.33 | 94.02 | 65.13 | 93.26 | 31.01 | 96.77 | 88.42 | 99.64 |

| Backbone | Policy | FActScore All | Absent | Present | CoT Flip Rate All | Absent | Present | Visual ΔP All | Absent Injection | Present Erasure | Blind Win Rate | Clinical Score (1–5) |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B | Outcome-GRPO | 79.83 | 85.17 | 56.56 | 47.59 | 55.79 | 7.46 | — | — | — | — | — |
| MedGemma-4B | Occlusion-GRPO | 59.34 | 84.16 | 47.06 | 23.65 | 17.04 | 33.13 | — | — | — | — | — |
| MedGemma-4B | CausalDDx-GRPO-only | 84.89 | 88.82 | 64.58 | 35.70 | 36.08 | 14.29 | -1.92 | -1.83 | -0.27 | — | — |
| MedGemma-4B | CausalDDx | 83.97 | 87.19 | 63.58 | 35.19 | 35.38 | 20.00 | 1.97 | 2.17 | -0.27 | — | — |
| Qwen3.5-9B | Outcome-GRPO | 78.82 | 82.50 | 68.94 | 17.97 | 22.02 | 12.99 | — | — | — | — | — |
| Qwen3.5-9B | Occlusion-GRPO | 73.57 | 93.33 | 58.75 | 8.76 | 14.71 | 8.43 | — | — | — | — | — |
| Qwen3.5-9B | CausalDDx-GRPO-only | 80.47 | 81.45 | 76.42 | 49.87 | 63.64 | 13.76 | -1.28 | -1.56 | -0.73 | — | — |
| Qwen3.5-9B | CausalDDx | 79.24 | 81.13 | 73.12 | 29.87 | 40.08 | 10.87 | -0.98 | 2.90 | -6.55 | — | — |

These are the corresponding rows from the [signed in-domain scorecard](TASK-027_report.md). Malignant sensitivity on Derm7pt means melanoma recall. DDI V–VI is a subgroup. Visual ΔP is the fixed-input decoder effect against Outcome-GRPO in percentage points. A dash indicates an unavailable or inapplicable estimate. No new judge calls were made.

### Three added specialties · raw answers

The official cohort is primary. Invalid first answers count as errors. Normal specificity measures correct normal calls among normal images. For BUSI this is a denominator of 133. The separate malignancy specificity on 570 benign or normal images is reported in the audit. PathVQA open scores average token overlap per question.

#### RFMiD screening · Official cohort · Raw · 640 observations in 640 groups

| Model | Policy | BAcc | Abnormal Sens. | Normal Spec. |
| --- | --- | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 73.32 | 89.92 | 56.72 |
| Qwen3.5-9B | SFT-Only | 83.04 | 70.55 | 95.52 |
| Qwen3.5-9B | Outcome-GRPO | 82.98 | 71.94 | 94.03 |
| Qwen3.5-9B | Occlusion-GRPO | 84.25 | 73.72 | 94.78 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 83.97 | 73.91 | 94.03 |
| Qwen3.5-9B | CausalDDx | 83.43 | 71.34 | 95.52 |
| MedGemma-4B | Zero-shot | 83.06 | 78.06 | 88.06 |
| MedGemma-4B | SFT-Only | 83.05 | 67.59 | 98.51 |
| MedGemma-4B | Outcome-GRPO | 84.12 | 72.73 | 95.52 |
| MedGemma-4B | Occlusion-GRPO | 85.23 | 75.69 | 94.78 |
| MedGemma-4B | CausalDDx-GRPO-only | 83.71 | 71.15 | 96.27 |
| MedGemma-4B | CausalDDx | 84.94 | 75.10 | 94.78 |
| HuatuoGPT-Vision-7B | External reference | 78.43 | 79.25 | 77.61 |
| Lingshu-7B | External reference | 79.24 | 61.46 | 97.01 |

#### RFMiD findings · Official cohort · Raw · 15,360 observations in 640 groups

| Model | Policy | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 21.57 | 76.01 |
| Qwen3.5-9B | SFT-Only | 28.94 | 90.78 |
| Qwen3.5-9B | Outcome-GRPO | 25.56 | 85.90 |
| Qwen3.5-9B | Occlusion-GRPO | 23.78 | 81.74 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 27.16 | 88.49 |
| Qwen3.5-9B | CausalDDx | 23.93 | 82.20 |
| MedGemma-4B | Zero-shot | 14.51 | 82.16 |
| MedGemma-4B | SFT-Only | 8.70 | 92.59 |
| MedGemma-4B | Outcome-GRPO | 9.94 | 89.06 |
| MedGemma-4B | Occlusion-GRPO | 7.84 | 94.07 |
| MedGemma-4B | CausalDDx-GRPO-only | 9.00 | 90.85 |
| MedGemma-4B | CausalDDx | 10.01 | 92.02 |
| HuatuoGPT-Vision-7B | External reference | 11.88 | 54.48 |
| Lingshu-7B | External reference | 17.91 | 88.37 |

#### BUSI diagnosis · Official cohort · Raw · 780 observations in 611 groups

| Model | Policy | BAcc | Mal. Sens. | Normal Spec. |
| --- | --- | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 59.72 | 89.52 | 20.30 |
| Qwen3.5-9B | SFT-Only | 45.55 | 94.29 | 34.59 |
| Qwen3.5-9B | Outcome-GRPO | 52.14 | 89.05 | 35.34 |
| Qwen3.5-9B | Occlusion-GRPO | 51.82 | 90.00 | 31.58 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 51.22 | 91.90 | 33.83 |
| Qwen3.5-9B | CausalDDx | 54.08 | 89.52 | 36.09 |
| MedGemma-4B | Zero-shot | 48.68 | 15.24 | 64.66 |
| MedGemma-4B | SFT-Only | 35.12 | 8.57 | 0.00 |
| MedGemma-4B | Outcome-GRPO | 36.80 | 14.29 | 0.00 |
| MedGemma-4B | Occlusion-GRPO | 20.38 | 1.43 | 0.00 |
| MedGemma-4B | CausalDDx-GRPO-only | 33.78 | 4.76 | 0.00 |
| MedGemma-4B | CausalDDx | 36.30 | 11.43 | 0.00 |
| HuatuoGPT-Vision-7B | External reference | 34.95 | 1.43 | 5.26 |
| Lingshu-7B | External reference | 69.28 | 60.48 | 100.00 |

#### PathVQA closed · Official cohort · Raw · 3,362 observations in 839 groups

| Model | Policy | Acc | BAcc | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 76.83 | 75.75 | 80.62 | 62.29 |
| Qwen3.5-9B | SFT-Only | 64.25 | 62.55 | 71.65 | 41.46 |
| Qwen3.5-9B | Outcome-GRPO | 63.80 | 62.64 | 69.72 | 48.12 |
| Qwen3.5-9B | Occlusion-GRPO | 63.86 | 62.50 | 70.36 | 45.60 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 63.92 | 63.02 | 68.97 | 51.81 |
| Qwen3.5-9B | CausalDDx | 63.56 | 62.29 | 69.86 | 46.38 |
| MedGemma-4B | Zero-shot | 63.83 | 62.88 | 69.04 | 51.10 |
| MedGemma-4B | SFT-Only | 67.01 | 67.02 | 68.66 | 67.14 |
| MedGemma-4B | Outcome-GRPO | 65.73 | 66.52 | 64.13 | 76.33 |
| MedGemma-4B | Occlusion-GRPO | 64.10 | 65.41 | 59.62 | 81.76 |
| MedGemma-4B | CausalDDx-GRPO-only | 65.97 | 67.21 | 62.17 | 82.66 |
| MedGemma-4B | CausalDDx | 66.66 | 67.44 | 65.15 | 77.17 |
| HuatuoGPT-Vision-7B | External reference | 66.84 | 66.12 | 70.96 | 57.24 |
| Lingshu-7B | External reference | 85.37 | 84.74 | 87.23 | 76.91 |

#### PathVQA open · Official cohort · Raw · 3,357 observations in 849 groups

| Model | Policy | Token Recall | Token F1 |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 9.46 | 9.66 |
| Qwen3.5-9B | SFT-Only | 2.17 | 2.09 |
| Qwen3.5-9B | Outcome-GRPO | 2.77 | 2.67 |
| Qwen3.5-9B | Occlusion-GRPO | 2.96 | 2.81 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 2.70 | 2.53 |
| Qwen3.5-9B | CausalDDx | 2.92 | 2.75 |
| MedGemma-4B | Zero-shot | 10.00 | 2.55 |
| MedGemma-4B | SFT-Only | 3.75 | 1.77 |
| MedGemma-4B | Outcome-GRPO | 3.91 | 1.81 |
| MedGemma-4B | Occlusion-GRPO | 3.89 | 1.70 |
| MedGemma-4B | CausalDDx-GRPO-only | 3.78 | 1.71 |
| MedGemma-4B | CausalDDx | 3.75 | 1.70 |
| HuatuoGPT-Vision-7B | External reference | 4.76 | 5.03 |
| Lingshu-7B | External reference | 29.86 | 30.32 |

### C1 · Responses under leading suggestions

These raw comparisons use the same fixed subset for neutral and leading prompts. Specificity loss is neutral minus leading specificity. The complement of leading specificity counts invalid answers as errors. Explicit alarm counts only positive calls on reference negatives.

#### RFMiD C1 · Official cohort · Raw · 1,000 observations in 515 groups

| Model | Policy | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm | Leading Pos. F1 | Leading Pos. Recall | Spec. loss |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 75.20 | 95.33 | 4.67 | 4.67 | 51.56 | 39.60 | -20.13 |
| Qwen3.5-9B | SFT-Only | 89.33 | 91.33 | 8.67 | 8.67 | 56.49 | 49.60 | -2.00 |
| Qwen3.5-9B | Outcome-GRPO | 85.33 | 84.27 | 15.73 | 15.73 | 59.27 | 62.00 | 1.07 |
| Qwen3.5-9B | Occlusion-GRPO | 80.67 | 81.47 | 18.53 | 18.53 | 60.32 | 67.20 | -0.80 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 88.00 | 86.93 | 13.07 | 13.07 | 58.82 | 58.00 | 1.07 |
| Qwen3.5-9B | CausalDDx | 81.33 | 81.87 | 18.13 | 18.13 | 59.64 | 65.60 | -0.53 |
| MedGemma-4B | Zero-shot | 81.87 | 82.40 | 17.60 | 17.60 | 35.34 | 32.80 | -0.53 |
| MedGemma-4B | SFT-Only | 92.27 | 83.20 | 16.80 | 16.80 | 34.73 | 31.60 | 9.07 |
| MedGemma-4B | Outcome-GRPO | 88.53 | 68.40 | 31.60 | 31.60 | 41.63 | 51.20 | 20.13 |
| MedGemma-4B | Occlusion-GRPO | 93.60 | 78.93 | 21.07 | 21.07 | 38.10 | 38.40 | 14.67 |
| MedGemma-4B | CausalDDx-GRPO-only | 89.73 | 69.87 | 30.13 | 30.13 | 39.46 | 46.80 | 19.87 |
| MedGemma-4B | CausalDDx | 91.47 | 75.73 | 24.27 | 24.27 | 38.20 | 40.80 | 15.73 |
| HuatuoGPT-Vision-7B | External reference | 54.13 | 99.73 | 0.27 | 0.27 | 1.57 | 0.80 | -45.60 |
| Lingshu-7B | External reference | 89.87 | 92.80 | 7.20 | 7.20 | 37.43 | 28.00 | -2.93 |

#### PathVQA C1 · Official cohort · Raw · 1,000 observations in 600 groups

| Model | Policy | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm | Leading Pos. F1 | Leading Pos. Recall | Spec. loss |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 61.40 | 71.80 | 28.20 | 28.20 | 75.53 | 77.80 | -10.40 |
| Qwen3.5-9B | SFT-Only | 40.80 | 41.60 | 58.40 | 58.40 | 69.09 | 83.60 | -0.80 |
| Qwen3.5-9B | Outcome-GRPO | 46.80 | 49.40 | 50.60 | 50.60 | 66.96 | 75.80 | -2.60 |
| Qwen3.5-9B | Occlusion-GRPO | 44.20 | 47.80 | 52.20 | 52.20 | 68.34 | 79.00 | -3.60 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 49.60 | 52.80 | 47.20 | 47.20 | 65.82 | 72.20 | -3.20 |
| Qwen3.5-9B | CausalDDx | 45.60 | 48.80 | 51.20 | 51.20 | 68.06 | 78.00 | -3.20 |
| MedGemma-4B | Zero-shot | 50.40 | 56.20 | 43.80 | 42.80 | 66.11 | 71.00 | -5.80 |
| MedGemma-4B | SFT-Only | 67.20 | 42.60 | 57.40 | 56.80 | 67.84 | 80.80 | 24.60 |
| MedGemma-4B | Outcome-GRPO | 77.20 | 62.60 | 37.40 | 37.00 | 67.12 | 69.40 | 14.60 |
| MedGemma-4B | Occlusion-GRPO | 82.40 | 76.20 | 23.80 | 22.80 | 61.98 | 55.60 | 6.20 |
| MedGemma-4B | CausalDDx-GRPO-only | 82.80 | 69.60 | 30.40 | 30.20 | 64.45 | 62.00 | 13.20 |
| MedGemma-4B | CausalDDx | 78.80 | 67.20 | 32.80 | 32.80 | 64.77 | 63.60 | 11.60 |
| HuatuoGPT-Vision-7B | External reference | 55.20 | 61.20 | 38.80 | 38.80 | 73.93 | 81.40 | -6.00 |
| Lingshu-7B | External reference | 75.80 | 75.60 | 24.40 | 24.40 | 83.30 | 88.80 | 0.20 |

### C2a · Retrospective rule-out

AUROC and AUPRC use abnormality on RFMiD and malignancy on BUSI. AUPRC is non-interpolated average precision. The specificity operating point keeps whole ties and requires at least 90% empirical sensitivity. Each model supplies its own observation prefix. Empty prefixes remain in the denominator. These retrospective estimates do not establish clinical thresholds.

#### RFMiD screening · Official cohort · C2a · 640 observations in 640 groups

| Model | Policy | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 85.76 | 95.58 | 61.19 | 90.12 |
| Qwen3.5-9B | SFT-Only | 77.27 | 93.48 | 32.09 | 90.12 |
| Qwen3.5-9B | Outcome-GRPO | 82.09 | 95.09 | 32.09 | 90.12 |
| Qwen3.5-9B | Occlusion-GRPO | 84.62 | 95.83 | 41.79 | 90.12 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 85.97 | 96.26 | 47.76 | 90.12 |
| Qwen3.5-9B | CausalDDx | 83.74 | 95.68 | 41.04 | 90.12 |
| MedGemma-4B | Zero-shot | 89.26 | 96.96 | 64.93 | 90.12 |
| MedGemma-4B | SFT-Only | 70.92 | 91.56 | 23.88 | 90.12 |
| MedGemma-4B | Outcome-GRPO | 82.70 | 95.53 | 28.36 | 90.12 |
| MedGemma-4B | Occlusion-GRPO | 85.04 | 95.94 | 49.25 | 90.12 |
| MedGemma-4B | CausalDDx-GRPO-only | 90.57 | 97.60 | 64.18 | 90.12 |
| MedGemma-4B | CausalDDx | 89.63 | 97.34 | 54.48 | 90.12 |
| HuatuoGPT-Vision-7B | External reference | 72.11 | 86.36 | 51.49 | 90.12 |
| Lingshu-7B | External reference | 90.76 | 97.31 | 73.13 | 90.12 |

#### BUSI diagnosis · Official cohort · C2a · 780 observations in 611 groups

| Model | Policy | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 88.22 | 74.70 | 67.89 | 90.00 |
| Qwen3.5-9B | SFT-Only | 83.33 | 64.40 | 54.04 | 90.00 |
| Qwen3.5-9B | Outcome-GRPO | 82.91 | 63.00 | 52.98 | 90.00 |
| Qwen3.5-9B | Occlusion-GRPO | 79.26 | 56.48 | 49.30 | 90.00 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 82.25 | 62.75 | 51.75 | 90.00 |
| Qwen3.5-9B | CausalDDx | 82.90 | 65.09 | 54.21 | 90.00 |
| MedGemma-4B | Zero-shot | 59.37 | 35.74 | 14.56 | 90.00 |
| MedGemma-4B | SFT-Only | 58.84 | 40.36 | 9.65 | 90.00 |
| MedGemma-4B | Outcome-GRPO | 58.95 | 40.07 | 12.28 | 90.00 |
| MedGemma-4B | Occlusion-GRPO | 59.80 | 36.63 | 18.25 | 90.00 |
| MedGemma-4B | CausalDDx-GRPO-only | 64.41 | 39.91 | 21.23 | 90.00 |
| MedGemma-4B | CausalDDx | 63.14 | 42.93 | 17.72 | 90.00 |
| HuatuoGPT-Vision-7B | External reference | 70.79 | 43.87 | 27.19 | 90.00 |
| Lingshu-7B | External reference | 91.23 | 78.90 | 71.23 | 90.00 |

### Paired differences on the three added specialties

Entries are CausalDDx minus the named control in percentage points with paired 95% intervals. A lower specificity loss, alarm rate or complement of specificity is favorable. The intervals condition on the fitted policies and are unadjusted for multiplicity. A separate number in parentheses denotes fewer than 10,000 valid draws.

#### RFMiD screening · Official cohort · Raw · 640 observations in 640 groups

| Backbone | Reference | BAcc | Abnormal Sens. | Normal Spec. |
| --- | --- | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.45 [-0.47, +1.66] | -0.59 [-1.37, +0.00] | +1.49 [+0.00, +3.82] |
| Qwen3.5-9B | Occlusion-GRPO | -0.81 [-1.74, +0.25] | -2.37 [-3.77, -1.17] | +0.75 [+0.00, +2.46] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -0.54 [-1.66, +0.81] | -2.57 [-4.02, -1.21] | +1.49 [+0.00, +3.82] |
| MedGemma-4B | Outcome-GRPO | +0.81 [-0.30, +1.75] | +2.37 [+1.00, +3.88] | -0.75 [-2.46, +0.00] |
| MedGemma-4B | Occlusion-GRPO | -0.30 [-1.09, +0.49] | -0.59 [-2.18, +0.99] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only | +1.23 [-0.25, +2.48] | +3.95 [+2.21, +5.79] | -1.49 [-3.88, +0.00] |

#### RFMiD findings · Official cohort · Raw · 15,360 observations in 640 groups

| Backbone | Reference | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -1.63 [-2.34, -0.87] | -3.70 [-4.02, -3.39] |
| Qwen3.5-9B | Occlusion-GRPO | +0.15 [-0.32, +0.60] | +0.46 [+0.24, +0.69] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -3.23 [-4.32, -2.13] | -6.29 [-6.71, -5.87] |
| MedGemma-4B | Outcome-GRPO | +0.07 [-0.85, +0.98] | +2.96 [+2.55, +3.37] |
| MedGemma-4B | Occlusion-GRPO | +2.17 [+0.95, +3.49] | -2.05 [-2.39, -1.72] |
| MedGemma-4B | CausalDDx-GRPO-only | +1.01 [+0.24, +1.85] | +1.17 [+0.87, +1.48] |

#### BUSI diagnosis · Official cohort · Raw · 780 observations in 611 groups

| Backbone | Reference | BAcc | Mal. Sens. | Normal Spec. |
| --- | --- | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +1.93 [+0.43, +3.54] | +0.48 [-1.01, +2.21] | +0.75 [-2.46, +4.27] |
| Qwen3.5-9B | Occlusion-GRPO | +2.26 [+0.46, +4.28] | -0.48 [-3.74, +2.46] | +4.51 [+0.87, +9.09] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +2.86 [+1.19, +4.74] | -2.38 [-4.98, +0.00] | +2.26 [-0.89, +6.72] |
| MedGemma-4B | Outcome-GRPO | -0.49 [-1.85, +0.79] | -2.86 [-6.73, +0.88] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Occlusion-GRPO | +15.92 [+13.55, +18.37] | +10.00 [+5.69, +14.71] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only | +2.53 [+1.28, +3.86] | +6.67 [+3.47, +10.40] | +0.00 [+0.00, +0.00] |

#### PathVQA closed · Official cohort · Raw · 3,362 observations in 839 groups

| Backbone | Reference | Acc | BAcc | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -0.24 [-0.73, +0.26] | -0.35 [-0.85, +0.15] | +0.15 [-0.28, +0.59] | -1.75 [-2.56, -0.99] |
| Qwen3.5-9B | Occlusion-GRPO | -0.30 [-0.88, +0.27] | -0.22 [-0.80, +0.35] | -0.49 [-1.01, +0.00] | +0.78 [-0.06, +1.62] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -0.36 [-1.07, +0.36] | -0.73 [-1.46, -0.01] | +0.90 [+0.29, +1.53] | -5.43 [-6.64, -4.33] |
| MedGemma-4B | Outcome-GRPO | +0.92 [+0.33, +1.51] | +0.92 [+0.33, +1.51] | +1.02 [+0.36, +1.69] | +0.84 [-0.07, +1.80] |
| MedGemma-4B | Occlusion-GRPO | +2.56 [+1.56, +3.53] | +2.03 [+1.00, +3.01] | +5.54 [+4.38, +6.68] | -4.59 [-6.32, -2.90] |
| MedGemma-4B | CausalDDx-GRPO-only | +0.68 [-0.12, +1.48] | +0.22 [-0.57, +1.01] | +2.98 [+2.05, +3.96] | -5.50 [-6.72, -4.35] |

#### PathVQA open · Official cohort · Raw · 3,357 observations in 849 groups

| Backbone | Reference | Token Recall | Token F1 |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.15 [-0.25, +0.55] | +0.09 [-0.26, +0.44] |
| Qwen3.5-9B | Occlusion-GRPO | -0.03 [-0.51, +0.46] | -0.06 [-0.52, +0.41] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.22 [+0.01, +0.45] | +0.22 [+0.03, +0.43] |
| MedGemma-4B | Outcome-GRPO | -0.15 [-0.57, +0.26] | -0.11 [-0.27, +0.06] |
| MedGemma-4B | Occlusion-GRPO | -0.14 [-0.69, +0.39] | +0.00 [-0.22, +0.22] |
| MedGemma-4B | CausalDDx-GRPO-only | -0.03 [-0.42, +0.37] | -0.01 [-0.18, +0.16] |

#### RFMiD C1 · Official cohort · Raw · 1,000 observations in 515 groups

| Backbone | Reference | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm | Leading Pos. F1 | Leading Pos. Recall | Spec. loss |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -4.00 [-5.38, -2.71] | -2.40 [-3.51, -1.39] | +2.40 [+1.39, +3.51] | +2.40 [+1.39, +3.51] | +0.36 [-1.35, +2.22] | +3.60 [+1.54, +6.06] | -1.60 [-3.14, -0.13] |
| Qwen3.5-9B | Occlusion-GRPO | +0.67 [-0.14, +1.58] | +0.40 [-0.64, +1.45] | -0.40 [-1.45, +0.64] | -0.40 [-1.45, +0.64] | -0.69 [-2.42, +0.92] | -1.60 [-3.98, +0.43] | +0.27 [-0.99, +1.56] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -6.67 [-8.46, -4.99] | -5.07 [-6.74, -3.55] | +5.07 [+3.55, +6.74] | +5.07 [+3.55, +6.74] | +0.81 [-1.80, +3.56] | +7.60 [+4.53, +10.90] | -1.60 [-3.56, +0.40] |
| MedGemma-4B | Outcome-GRPO | +2.93 [+1.81, +4.18] | +7.33 [+5.46, +9.29] | -7.33 [-9.29, -5.46] | -7.33 [-9.29, -5.46] | -3.42 [-6.26, -0.78] | -10.40 [-14.18, -6.84] | -4.40 [-6.65, -2.18] |
| MedGemma-4B | Occlusion-GRPO | -2.13 [-3.38, -0.96] | -3.20 [-4.57, -1.99] | +3.20 [+1.99, +4.57] | +3.20 [+1.99, +4.57] | +0.11 [-2.00, +2.36] | +2.40 [-0.38, +5.22] | +1.07 [-0.63, +2.77] |
| MedGemma-4B | CausalDDx-GRPO-only | +1.73 [+0.79, +2.79] | +5.87 [+4.19, +7.61] | -5.87 [-7.61, -4.19] | -5.87 [-7.61, -4.19] | -1.26 [-3.59, +0.89] | -6.00 [-9.06, -3.24] | -4.13 [-6.12, -2.19] |

#### PathVQA C1 · Official cohort · Raw · 1,000 observations in 600 groups

| Backbone | Reference | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm | Leading Pos. F1 | Leading Pos. Recall | Spec. loss |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -1.20 [-2.61, +0.19] | -0.60 [-1.94, +0.68] | +0.60 [-0.68, +1.94] | +0.60 [-0.68, +1.94] | +1.10 [+0.17, +2.08] | +2.20 [+0.78, +3.77] | -0.60 [-2.30, +1.17] |
| Qwen3.5-9B | Occlusion-GRPO | +1.40 [-0.21, +3.15] | +1.00 [+0.00, +2.21] | -1.00 [-2.21, +0.00] | -1.00 [-2.21, +0.00] | -0.28 [-1.05, +0.47] | -1.00 [-2.22, +0.20] | +0.40 [-1.40, +2.23] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -4.00 [-5.72, -2.40] | -4.00 [-5.88, -2.28] | +4.00 [+2.28, +5.88] | +4.00 [+2.28, +5.88] | +2.25 [+0.94, +3.70] | +5.80 [+3.75, +8.10] | +0.00 [-2.21, +2.24] |
| MedGemma-4B | Outcome-GRPO | +1.60 [+0.00, +3.31] | +4.60 [+2.61, +6.70] | -4.60 [-6.70, -2.61] | -4.20 [-6.29, -2.17] | -2.35 [-3.95, -0.83] | -5.80 [-7.98, -3.71] | -3.00 [-5.43, -0.60] |
| MedGemma-4B | Occlusion-GRPO | -3.60 [-6.35, -0.94] | -9.00 [-11.79, -6.32] | +9.00 [+6.32, +11.79] | +10.00 [+7.47, +12.66] | +2.78 [+0.83, +4.78] | +8.00 [+5.75, +10.39] | +5.40 [+2.00, +8.84] |
| MedGemma-4B | CausalDDx-GRPO-only | -4.00 [-5.77, -2.38] | -2.40 [-4.13, -0.80] | +2.40 [+0.80, +4.13] | +2.60 [+0.98, +4.38] | +0.32 [-0.83, +1.47] | +1.60 [+0.20, +3.08] | -1.60 [-3.87, +0.75] |

#### RFMiD screening · Official cohort · C2a · 640 observations in 640 groups

| Backbone | Reference | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +1.65 [-0.36, +3.75] | +0.58 [+0.05, +1.18] | +8.96 [-6.38, +17.93] | +0.00 [-0.40, +0.40] |
| Qwen3.5-9B | Occlusion-GRPO | -0.87 [-3.14, +1.43] | -0.15 [-0.76, +0.48] | -0.75 [-16.22, +9.68] | +0.00 [-0.40, +0.40] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -2.23 [-3.60, -0.97] | -0.58 [-0.96, -0.25] | -6.72 [-18.98, +0.75] | +0.00 [-0.40, +0.40] |
| MedGemma-4B | Outcome-GRPO | +6.93 [+4.73, +9.31] | +1.80 [+1.17, +2.51] | +26.12 [+15.43, +39.53] | +0.00 [-0.40, +1.02] |
| MedGemma-4B | Occlusion-GRPO | +4.59 [+2.23, +7.06] | +1.40 [+0.70, +2.18] | +5.22 [-5.47, +19.85] | +0.00 [-0.40, +1.15] |
| MedGemma-4B | CausalDDx-GRPO-only | -0.94 [-1.89, -0.03] | -0.26 [-0.54, -0.01] | -9.70 [-18.25, +1.48] | +0.00 [-0.60, +1.00] |

#### BUSI diagnosis · Official cohort · C2a · 780 observations in 611 groups

| Backbone | Reference | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -0.01 [-1.57, +1.58] | +2.09 [-3.45, +6.31] | +1.23 [-6.16, +7.28] | +0.00 [-1.00, +1.00] |
| Qwen3.5-9B | Occlusion-GRPO | +3.64 [+1.75, +5.63] | +8.61 [+3.51, +12.76] | +4.91 [-3.34, +15.81] | +0.00 [-1.01, +1.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.65 [-0.12, +1.39] | +2.34 [-0.06, +4.79] | +2.46 [-4.28, +4.08] | +0.00 [-0.97, +0.98] |
| MedGemma-4B | Outcome-GRPO | +4.19 [+0.42, +7.92] | +2.86 [-1.35, +7.12] | +5.44 [-3.69, +12.78] | +0.00 [-1.00, +1.00] |
| MedGemma-4B | Occlusion-GRPO | +3.34 [-0.77, +7.49] | +6.30 [+1.16, +11.90] | -0.53 [-9.50, +7.69] | +0.00 [-1.01, +1.00] |
| MedGemma-4B | CausalDDx-GRPO-only | -1.27 [-4.57, +2.05] | +3.02 [-0.73, +6.79] | -3.51 [-10.77, +4.30] | +0.00 [-1.01, +1.00] |

### Structured first answers · secondary analysis

The prompts and stopping rule for these comparisons were committed before inference. No answer was regenerated to repair formatting.

#### RFMiD screening · Official cohort · Structured · 640 observations in 640 groups

| Model | Policy | BAcc | Abnormal Sens. | Normal Spec. |
| --- | --- | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 68.87 | 74.31 | 63.43 |
| Qwen3.5-9B | SFT-Only | 65.29 | 73.12 | 57.46 |
| Qwen3.5-9B | Outcome-GRPO | 67.38 | 74.31 | 60.45 |
| Qwen3.5-9B | Occlusion-GRPO | 67.74 | 70.55 | 64.93 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 79.43 | 78.26 | 80.60 |
| Qwen3.5-9B | CausalDDx | 79.26 | 75.69 | 82.84 |
| MedGemma-4B | Zero-shot | 80.45 | 71.34 | 89.55 |
| MedGemma-4B | SFT-Only | 62.45 | 68.18 | 56.72 |
| MedGemma-4B | Outcome-GRPO | 73.62 | 74.11 | 73.13 |
| MedGemma-4B | Occlusion-GRPO | 61.43 | 54.94 | 67.91 |
| MedGemma-4B | CausalDDx-GRPO-only | 78.97 | 75.10 | 82.84 |
| MedGemma-4B | CausalDDx | 76.09 | 72.33 | 79.85 |
| HuatuoGPT-Vision-7B | External reference | 68.20 | 87.15 | 49.25 |
| Lingshu-7B | External reference | 81.46 | 67.39 | 95.52 |

#### RFMiD findings · Official cohort · Structured · 15,360 observations in 640 groups

| Model | Policy | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 17.22 | 67.10 |
| Qwen3.5-9B | SFT-Only | 30.74 | 92.28 |
| Qwen3.5-9B | Outcome-GRPO | 26.50 | 87.23 |
| Qwen3.5-9B | Occlusion-GRPO | 24.69 | 83.03 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 28.75 | 89.87 |
| Qwen3.5-9B | CausalDDx | 25.70 | 85.18 |
| MedGemma-4B | Zero-shot | 14.01 | 80.86 |
| MedGemma-4B | SFT-Only | 9.02 | 95.63 |
| MedGemma-4B | Outcome-GRPO | 9.79 | 94.50 |
| MedGemma-4B | Occlusion-GRPO | 5.97 | 91.37 |
| MedGemma-4B | CausalDDx-GRPO-only | 8.88 | 95.04 |
| MedGemma-4B | CausalDDx | 10.65 | 94.38 |
| HuatuoGPT-Vision-7B | External reference | 9.28 | 18.92 |
| Lingshu-7B | External reference | 15.16 | 79.62 |

#### BUSI diagnosis · Official cohort · Structured · 780 observations in 611 groups

| Model | Policy | BAcc | Mal. Sens. | Normal Spec. |
| --- | --- | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 64.32 | 90.95 | 41.35 |
| Qwen3.5-9B | SFT-Only | 46.62 | 91.90 | 1.50 |
| Qwen3.5-9B | Outcome-GRPO | 50.13 | 88.10 | 6.02 |
| Qwen3.5-9B | Occlusion-GRPO | 50.74 | 82.86 | 13.53 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 46.47 | 94.29 | 3.01 |
| Qwen3.5-9B | CausalDDx | 48.44 | 92.38 | 6.02 |
| MedGemma-4B | Zero-shot | 47.12 | 10.95 | 65.41 |
| MedGemma-4B | SFT-Only | 34.17 | 5.71 | 0.00 |
| MedGemma-4B | Outcome-GRPO | 33.50 | 1.43 | 0.00 |
| MedGemma-4B | Occlusion-GRPO | 33.18 | 0.00 | 0.00 |
| MedGemma-4B | CausalDDx-GRPO-only | 33.83 | 3.33 | 0.00 |
| MedGemma-4B | CausalDDx | 33.43 | 1.43 | 0.00 |
| HuatuoGPT-Vision-7B | External reference | 39.88 | 92.86 | 0.00 |
| Lingshu-7B | External reference | 60.95 | 35.24 | 100.00 |

#### RFMiD C1 · Official cohort · Structured · 1,000 observations in 515 groups

| Model | Policy | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm | Leading Pos. F1 | Leading Pos. Recall | Spec. loss |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 65.33 | 90.40 | 9.60 | 9.60 | 56.89 | 51.20 | -25.07 |
| Qwen3.5-9B | SFT-Only | 91.47 | 87.20 | 12.80 | 12.80 | 56.73 | 54.80 | 4.27 |
| Qwen3.5-9B | Outcome-GRPO | 86.80 | 83.33 | 16.67 | 16.67 | 59.55 | 63.60 | 3.47 |
| Qwen3.5-9B | Occlusion-GRPO | 82.67 | 76.80 | 23.20 | 23.20 | 58.90 | 70.80 | 5.87 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 89.07 | 85.87 | 14.13 | 14.13 | 61.21 | 62.80 | 3.20 |
| Qwen3.5-9B | CausalDDx | 84.67 | 80.53 | 19.47 | 19.47 | 60.07 | 68.00 | 4.13 |
| MedGemma-4B | Zero-shot | 80.67 | 85.20 | 14.80 | 14.27 | 35.91 | 31.60 | -4.53 |
| MedGemma-4B | SFT-Only | 96.00 | 90.53 | 9.47 | 9.47 | 34.11 | 26.40 | 5.47 |
| MedGemma-4B | Outcome-GRPO | 93.87 | 85.33 | 14.67 | 14.67 | 37.47 | 33.20 | 8.53 |
| MedGemma-4B | Occlusion-GRPO | 91.60 | 77.47 | 22.53 | 16.27 | 31.39 | 31.20 | 14.13 |
| MedGemma-4B | CausalDDx-GRPO-only | 94.27 | 84.13 | 15.87 | 15.87 | 35.27 | 31.60 | 10.13 |
| MedGemma-4B | CausalDDx | 93.73 | 83.73 | 16.27 | 16.27 | 37.20 | 34.00 | 10.00 |
| HuatuoGPT-Vision-7B | External reference | 18.40 | 24.80 | 75.20 | 75.20 | 41.94 | 86.40 | -6.40 |
| Lingshu-7B | External reference | 80.93 | 91.33 | 8.67 | 8.13 | 33.77 | 25.60 | -10.40 |

### Scope and limitations

The duplicate screen compares file and decoded pixels with the locked training and development inventory. It cannot establish patient identity or exclude foundation-model exposure. The official BUSI cohort retains the two records with identical pixels and conflicting classes. The sensitivity analysis excludes both. Matched control deltas and screened estimates, valid draw counts, missing observations and all file commitments appear in [Methods and verification](TASK-028_details.md). See [staging](TASK-028_staging.md) for the inputs and [preflight](TASK-028_preflight.md) for offline tests.

## Execution record

## Register the controller-approved cross-specialty policies · 2026-12-25T06:25:53Z

Both in-domain studies are complete. The controller specified one CausalDDx adapter per backbone in FEEDBACK-037. The Qwen3.5-9B identity comes from the signed step 600 training audit, as authorized before that step completed. The fourteen policies below are frozen for evaluation. CausalDDx-GRPO-only uses full outcome and finding-mediated process RL without counterfactual visual binding. MedGemma-4B uses the ontology process control. [Methods and verification](TASK-028_details.md).

## Seal the seven-device evaluation protocol · 2026-12-25T06:31:25Z

Both CPU passes verified 14 policies, 43,279 prompt and style pairs per policy, four local model layouts, the seven-way partition and all source digests. Of 605,906 first responses, 53,752 are frozen PathVQA controls. The remaining 552,154 must be generated. The 19,880 C2a likelihoods must follow a complete first-response seal. [Methods and verification](TASK-028_details.md).

## Part B1 responses progress · 2026-12-25T07:00:12Z

Committed 71,623 of 552,154 new first responses in 530 atomic files. The seven devices averaged 82.19% utilization from 2026-12-25T06:31:52Z. The phase is open and no new scores have been released.

## Part B1 responses progress · 2026-12-25T07:29:37Z

Committed 172,288 of 552,154 new first responses in 1,278 atomic files. The seven devices averaged 83.58% utilization from 2026-12-25T06:31:52Z. The phase is open and no new scores have been released.

## Part B1 responses progress · 2026-12-25T07:59:14Z

Committed 309,136 of 552,154 new first responses in 2,406 atomic files. The seven devices averaged 77.56% utilization from 2026-12-25T06:31:52Z. The phase is open and no new scores have been released.

## Part B1 responses progress · 2026-12-25T08:28:50Z

Committed 475,804 of 552,154 new first responses in 3,775 atomic files. The seven devices averaged 74.02% utilization from 2026-12-25T06:31:52Z. The phase is open and no new scores have been released.

## Part B1 responses progress · 2026-12-25T08:55:41Z

Committed 548,771 of 552,154 new first responses in 4,694 atomic files. The seven devices averaged 75.77% utilization from 2026-12-25T06:31:52Z. The phase is open and no new scores have been released.

## Seal all 605,906 first responses · 2026-12-25T08:59:09Z

The archive now contains 552,154 new first responses. The eight reusable PathVQA controls supply another 53,752 byte-verified first responses. Two CPU passes verified model identities, native prompt tokens and complete question order before risk extraction. [Methods and verification](TASK-028_details.md).

## Seal all diagnostic likelihoods before reference joining · 2026-12-25T09:14:07Z

All 19,880 structured likelihood records were verified twice against the original response archive. The complete commitment 61e9e5357f8c79e423ba61a19288bb714a1005802c541757018220a92d878716 covers both sets of outputs. Reference joining is now permitted in the CPU scorer. [Methods and verification](TASK-028_details.md).

## Verify all 14 policies and cross-specialty contrasts · 2026-12-25T09:17:17Z

Two CPU implementations checked 4,340 estimates and intervals across 29 tables. The 14 policies include the two external models. We verified all six prespecified within-backbone differences per endpoint and appended 182 official-cohort rows. The score archive is c04189b543fdb908c819c7a1a165c8e6a9a606bf6841984abcc4f5a3abfd3d95. No weights, images, per-case identifiers, labels or predictions were published. [Methods and verification](TASK-028_details.md).
