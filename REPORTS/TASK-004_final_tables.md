# TASK-004 · Freeze 340 ACL rows and two controlled illustrations with mixed clinical outcomes

## Freeze 340 ACL rows and two controlled illustrations with mixed clinical outcomes · 2026-12-17T03:40:38Z

The frozen run covers 340 TASK-004 metric rows. CVC minus Outcome changed Derm7pt balanced accuracy by +6.02 points on Qwen3.5-9B and +4.40 on MedGemma-4B. The independent Stage 1 checks passed in both families. Across 430,661 first structured answers, 3 were invalid. The largest invalid fraction in a single panel was 0.2532%. The structured parsing gate was met.

## Findings and limits

This freeze uses all requested first responses at the fixed budget. Higher balanced accuracy does not imply higher melanoma sensitivity. Each error, including an invalid answer, remains in the denominator. The structured parsing improvement is prompt-dependent. On raw Derm7pt prompts, 351/395 Qwen and 389/395 MedGemma CVC answers failed the parser. The clinical results apply to the stated research cohorts. They provide no validation for autonomous clinical use.

| Measure | Qwen Outcome | Qwen CVC | Change [95% CI] | MedGemma Outcome | MedGemma CVC | Change [95% CI] |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt BAcc | 57.20 | 63.22 | +6.02 [+1.75, +10.98] | 55.62 | 60.03 | +4.40 [-1.12, +10.47] |
| Melanoma recall | 60.40 | 56.44 | -3.96 [-9.90, +0.99] | 52.48 | 51.49 | -0.99 [-4.95, +2.97] |
| Checklist F1 | 61.98 | 57.31 | -4.66 [-7.33, -2.21] | 54.26 | 51.99 | -2.27 [-4.35, -0.32] |
| Checklist specificity | 89.21 | 93.71 | +4.50 [+3.44, +5.59] | 91.19 | 92.35 | +1.16 [+0.38, +1.97] |
| SkinCon F1 | 62.85 | 62.18 | -0.67 [-1.16, -0.17] | 59.97 | 52.90 | -7.07 [-7.86, -6.31] |
| Held-out F1 | 28.28 | 31.63 | +3.35 [+0.27, +6.78] | 25.85 | 14.57 | -11.28 [-14.94, -7.67] |
| DDI BAcc | 64.85 | 62.75 | -2.10 [-5.16, +0.80] | 61.97 | 63.71 | +1.74 [-1.50, +5.00] |
| V–VI malignant recall | 58.33 | 54.17 | -4.17 [-15.79, +7.41] | 37.50 | 37.50 | +0.00 [-11.76, +11.63] |
| Fitzpatrick17k BAcc | 77.67 | 78.93 | +1.27 [+0.28, +2.24] | 76.77 | 76.70 | -0.07 [-1.07, +0.93] |
| MedThink accuracy | 43.33 | 45.14 | +1.81 [+0.42, +3.19] | 44.31 | 44.72 | +0.42 [-1.53, +2.36] |
| IU-Xray F1 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] | 83.33 | 85.11 | +1.77 [+0.00, +4.68] |

The paired differences use percentage points. The intervals come from 10,000 paired bootstrap draws per endpoint. They describe evaluation sample uncertainty conditional on the fitted policies. In the separate [48-comparison analysis](TASK-004_uncertainty.md), 1 of the 48 differences favored CVC and 10 favored Outcome at a Holm threshold of 0.05. Adjusted p values for Derm7pt BAcc were 0.423980 on Qwen and 1.000000 on MedGemma. The exchange tests assume independent groups under the sharp null. They were designed after observing Qwen results. Only the Qwen checklist specificity gain remained significant in favor of CVC. The registered arms use one training seed. No test data entered pilot, adapter or parameter selection.

### Lesion-level changes against Outcome

| Backbone | Diagnosis | Cases | Outcome correct | CVC correct | Gained | Lost | Recall change [95% CI] | BAcc contribution (pp) |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | basal cell carcinoma | 16 | 11 | 12 | 1 | 0 | +6.25 [+0.00, +18.75] | +1.25 |
| Qwen3.5-9B | nevus | 219 | 200 | 199 | 1 | 2 | -0.46 [-2.28, +0.91] | -0.09 |
| Qwen3.5-9B | melanoma | 101 | 61 | 57 | 2 | 6 | -3.96 [-9.90, +0.99] | -0.79 |
| Qwen3.5-9B | other | 40 | 22 | 27 | 5 | 0 | +12.50 [+2.50, +22.50] | +2.50 |
| Qwen3.5-9B | seborrheic keratosis | 19 | 2 | 5 | 3 | 0 | +15.79 [+0.00, +31.58] | +3.16 |
| MedGemma-4B | basal cell carcinoma | 16 | 10 | 12 | 2 | 0 | +12.50 [+0.00, +31.25] | +2.50 |
| MedGemma-4B | nevus | 219 | 189 | 178 | 2 | 13 | -5.02 [-8.68, -1.83] | -1.00 |
| MedGemma-4B | melanoma | 101 | 53 | 52 | 2 | 3 | -0.99 [-4.95, +2.97] | -0.20 |
| MedGemma-4B | other | 40 | 16 | 18 | 4 | 2 | +5.00 [-7.50, +17.50] | +1.00 |
| MedGemma-4B | seborrheic keratosis | 19 | 7 | 9 | 3 | 1 | +10.53 [-10.53, +31.58] | +2.11 |

For Qwen, the 19 seborrheic keratoses and 40 other diagnoses contributed 3.16 and 2.50 points respectively. Each diagnosis contributes one fifth of its recall change to the change in balanced accuracy. This gives small diagnostic categories the same influence as common ones. A positive aggregate difference can coexist with lower recall for melanoma. See [paired intervals](TASK-004_exp2_paired.md) and the [Qwen comparison](TASK-004_exp2_main.md).

### DDI malignant cases

| Backbone | Arm | FN / 171 | Invalid | Recall | V–VI FN / 48 | V–VI invalid | V–VI recall |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | SFT-Only | 40 | 0 | 76.61 | 14 | 0 | 70.83 |
| Qwen3.5-9B | Outcome-GRPO | 49 | 0 | 71.35 | 20 | 0 | 58.33 |
| Qwen3.5-9B | Occlusion-VPMI-GRPO | 59 | 0 | 65.50 | 25 | 0 | 47.92 |
| Qwen3.5-9B | CausalDDx | 53 | 0 | 69.01 | 22 | 0 | 54.17 |
| Qwen3.5-9B | VALOR (DermLIP) | 59 | 0 | 65.50 | 27 | 0 | 43.75 |
| Qwen3.5-9B | VGRefine (SFT) | 39 | 0 | 77.19 | 14 | 0 | 70.83 |
| Qwen3.5-9B | w/o gating and flip | 54 | 0 | 68.42 | 23 | 0 | 52.08 |
| Qwen3.5-9B | w/o risk penalty | 55 | 0 | 67.84 | 23 | 0 | 52.08 |
| MedGemma-4B | SFT-Only | 77 | 0 | 54.97 | 22 | 0 | 54.17 |
| MedGemma-4B | Outcome-GRPO | 80 | 0 | 53.22 | 30 | 0 | 37.50 |
| MedGemma-4B | CausalDDx | 73 | 0 | 57.31 | 30 | 0 | 37.50 |

Qwen3.5-9B recovered 8 correct malignant decisions and lost 12 versus Outcome across DDI. The corresponding counts for V–VI were 3 and 5. MedGemma-4B recovered 16 correct malignant decisions and lost 9 versus Outcome across DDI. The corresponding counts for V–VI were 4 and 4. FN counts explicit benign calls on malignant images. An invalid call also counts against recall. The 207 V–VI examples are nested in DDI. The [paired errors](TASK-004_ddi_pairs.md) retain all discordances. These results do not establish a reduction in missed malignancies.

## Official Derm7pt reference

| Backbone | Prompt | Acc | BAcc | Macro F1 | Melanoma recall | Checklist F1 | Checklist specificity |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | raw | 0.25 | 0.09 | 0.18 | 0.00 | 53.53 | 58.08 |
| Qwen3.5-9B | structured | 50.13 | 52.00 | 43.42 | 72.28 | 52.71 | 47.14 |
| Qwen3.5-4B | raw | 4.56 | 4.63 | 4.87 | 0.99 | 50.35 | 46.22 |
| Qwen3.5-4B | structured | 50.63 | 53.95 | 37.94 | 55.45 | 48.54 | 33.40 |
| MedGemma-4B | raw | 4.30 | 3.87 | 4.10 | 0.00 | 40.15 | 37.85 |
| MedGemma-4B | structured | 13.92 | 25.06 | 10.38 | 13.86 | 39.97 | 28.22 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | raw | 1.01 | 1.74 | 3.28 | 1.98 | 48.08 | 42.06 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | structured | 24.56 | 25.52 | 11.92 | 90.10 | 43.96 | 16.31 |
| DermLIP | cosine | 73.42 | 62.65 | 53.49 | 56.44 | 48.12 | 53.63 |

The 395 paired lesions include 101 melanomas. The seven checklist questions per pair give 2,765 binary targets. The full zero-shot protocol and exclusions are in [Derm7pt](TASK-004_derm7pt.md).

## Frozen operator checks

| Backbone | Concepts | Probe BAcc | Target flip | Non-target | Co-occurring | LM flip | LM control |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | SkinCon seen | 64.64 | 98.69 (22,836/23,139) | 98.81 | 97.16 | 99.56 | 24.20 |
| Qwen3.5-9B | SkinCon unseen | 70.25 | 43.09 (2,677/6,213) | 98.18 | 96.07 | 97.45 | 36.58 |
| Qwen3.5-9B | Derm7pt seen | 68.63 | 98.84 (2,134/2,159) | 98.98 | 98.24 | 99.94 | 3.10 |
| MedGemma-4B | SkinCon seen | 65.90 | 99.61 (23,163/23,253) | 98.90 | 96.99 | 78.89 | 16.37 |
| MedGemma-4B | SkinCon unseen | 71.82 | 34.12 (2,128/6,236) | 97.50 | 94.54 | 85.02 | 26.65 |
| MedGemma-4B | Derm7pt seen | 66.25 | 99.72 (2,130/2,136) | 98.50 | 98.26 | 88.62 | 5.35 |

The independent probe denominator contains originally correct decisions. Preservation uses non-target readouts and the positive co-occurring subset. LM flip and control use the frozen decoder. These representation diagnostics have different denominators from clinical accuracy. The ten held-out concepts use unlabeled retrieval with a validation-selected global scale. See [Stage 1 controls](TASK-004_exp1_stage1_fix.md).

| Backbone | Intervention | Matched units | Target % | Other % | Margin in pp [95% CI] |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | erase | 32 | 59.38 | 45.31 | +14.06 [+1.67, +30.26] |
| Qwen3.5-9B | inject | 6132 | 42.61 | 5.30 | +37.32 [+36.05, +38.61] |
| MedGemma-4B | erase | 34 | 67.65 | 55.88 | +11.76 [+2.63, +23.08] |
| MedGemma-4B | inject | 6151 | 33.52 | 7.45 | +26.08 [+25.05, +27.14] |

The frozen readouts use class-balanced logistic regression. The FiLM editor uses separate training directions fitted to seen training labels. Its network uses a nonzero residual initialization, a separate factual loss, smooth counterfactual supervision, a sparse penalty after step 300, a frozen language margin and an opposite-polarity feature objective. The first Qwen variant exposed a shortcut on other concepts. The locked second version also suppresses shifts under same-direction wrong-concept edits. Held-out retrieval excludes withheld annotations during fitting. Validation determined one global strength. The margin table restricts alternatives to other held-out concepts of the same nominal norm. Eligible counts can be small, especially for erasure. None of these feature changes implies a patient-level intervention.

## Matched language evaluations

The [training data](TASK-004_exp2_format.md) use 56,351 views of 47,688 retained training cases, comprising 29,041 diagnoses, 7,093 binary risks, 9,117 five-way choices and 11,100 explicit finding labels. The parent split and 697 validation cases remain fixed. Within each family both the lowest development-loss adapter and the terminal adapter were evaluated on development cases. The terminal adapter at 2,643 updates had higher development diagnostic BAcc in both families. MedGemma's selected evaluation alias points to that same adapter.

Every full GRPO arm used the same ordered 19,200 prompts in 600 updates and generated 153,600 continuations. The CVC setting used step weight 0.25, temperature 1.5, flip coefficient 0.25, gating coefficient 3 and malignant false-negative cost 0.5. The comparison with the other 32-update pilot preceded recalibration. Selection used training and development data. The 200-step uniform sampling reference and the interrupted 184-step uncalibrated run are excluded. The previous filtered run remains stopped at step 799. No coordinate tuning or 4B Qwen training was added.

### Qwen3.5-9B · Unconstrained structured responses

| Arm | D7 Acc | D7 BAcc | D7 macro F1 | D7 Mel | DDI BAcc | DDI Sens | V–VI BAcc | V–VI Sens | Fitz BAcc | Fitz Sens |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT-Only | 70.89 | 44.28 | 44.54 | 53.47 | 59.23 | 76.61 | 55.23 | 70.83 | 74.77 | 73.07 |
| Outcome-GRPO | 74.94 | 57.20 | 55.76 | 60.40 | 64.85 | 71.35 | 59.04 | 58.33 | 77.67 | 70.20 |
| Occlusion-VPMI-GRPO | 74.43 | 58.30 | 57.49 | 63.37 | 63.26 | 65.50 | 56.03 | 47.92 | 76.70 | 68.07 |
| CausalDDx | 75.95 | 63.22 | 61.41 | 56.44 | 62.75 | 69.01 | 57.27 | 54.17 | 78.93 | 72.47 |
| VALOR (DermLIP) | 74.43 | 63.82 | 59.76 | 63.37 | 64.40 | 65.50 | 53.32 | 43.75 | 76.13 | 66.53 |
| VGRefine (SFT) | 71.39 | 45.62 | 46.02 | 53.47 | 60.14 | 77.19 | 56.17 | 70.83 | 75.60 | 74.27 |
| w/o gating and flip | 74.68 | 58.67 | 57.79 | 58.42 | 64.62 | 68.42 | 58.12 | 52.08 | 78.67 | 71.00 |
| w/o risk penalty | 74.94 | 61.56 | 57.98 | 58.42 | 62.37 | 67.84 | 56.23 | 52.08 | 78.70 | 71.47 |

| Arm | Checklist F1 | Checklist Spec | SkinCon F1 | SkinCon Spec | IU F1 | IU Spec | MedThink Acc |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT-Only | 47.87 | 97.53 | 62.30 | 94.42 | 86.67 | 100.00 | 42.64 |
| Outcome-GRPO | 61.98 | 89.21 | 62.85 | 94.42 | 86.02 | 99.64 | 43.33 |
| Occlusion-VPMI-GRPO | 64.94 | 82.09 | 57.85 | 92.08 | 87.23 | 99.64 | 44.03 |
| CausalDDx | 57.31 | 93.71 | 62.18 | 94.08 | 86.02 | 99.64 | 45.14 |
| VALOR (DermLIP) | 62.81 | 90.80 | 62.89 | 94.42 | 86.02 | 99.64 | 44.31 |
| VGRefine (SFT) | 48.08 | 97.43 | 62.21 | 94.22 | 86.67 | 100.00 | 42.92 |
| w/o gating and flip | 57.95 | 92.55 | 63.11 | 94.43 | 86.02 | 99.64 | 43.61 |
| w/o risk penalty | 58.98 | 92.40 | 62.06 | 93.97 | 86.02 | 99.64 | 44.44 |

Unparsed first answers, including the nested V–VI subgroup

| Arm | D7 / 395 | Checklist / 2,765 | Skin / 31,008 | DDI / 656 | V–VI / 207 | Fitz / 3,000 | VQA / 720 | IU / 607 | Highest % | Below 1% |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT-Only | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0.0000 | Pass |
| Outcome-GRPO | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0.2532 | Pass |
| Occlusion-VPMI-GRPO | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0.2532 | Pass |
| CausalDDx | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0.0000 | Pass |
| VALOR (DermLIP) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0.2532 | Pass |
| VGRefine (SFT) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0.0000 | Pass |
| w/o gating and flip | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0.0000 | Pass |
| w/o risk penalty | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0.0000 | Pass |

### MedGemma-4B · Unconstrained structured responses

| Arm | D7 Acc | D7 BAcc | D7 macro F1 | D7 Mel | DDI BAcc | DDI Sens | V–VI BAcc | V–VI Sens | Fitz BAcc | Fitz Sens |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT-Only | 64.05 | 43.96 | 38.13 | 22.77 | 59.24 | 54.97 | 57.90 | 54.17 | 72.37 | 68.53 |
| Outcome-GRPO | 69.62 | 55.62 | 54.40 | 52.48 | 61.97 | 53.22 | 54.91 | 37.50 | 76.77 | 66.47 |
| CausalDDx | 68.10 | 60.03 | 55.39 | 51.49 | 63.71 | 57.31 | 56.17 | 37.50 | 76.70 | 67.13 |

| Arm | Checklist F1 | Checklist Spec | SkinCon F1 | SkinCon Spec | IU F1 | IU Spec | MedThink Acc |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT-Only | 48.59 | 93.56 | 56.60 | 92.35 | 85.11 | 99.46 | 44.17 |
| Outcome-GRPO | 54.26 | 91.19 | 59.97 | 93.55 | 83.33 | 99.10 | 44.31 |
| CausalDDx | 51.99 | 92.35 | 52.90 | 90.37 | 85.11 | 99.46 | 44.72 |

Unparsed first answers, including the nested V–VI subgroup

| Arm | D7 / 395 | Checklist / 2,765 | Skin / 31,008 | DDI / 656 | V–VI / 207 | Fitz / 3,000 | VQA / 720 | IU / 607 | Highest % | Below 1% |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT-Only | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0.0000 | Pass |
| Outcome-GRPO | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0.0000 | Pass |
| CausalDDx | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0.0000 | Pass |

### External comparisons and removals on Qwen

| Comparator | D7 BAcc | Melanoma recall | Checklist specificity | SkinCon F1 | DDI BAcc | VQA accuracy |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Occlusion-VPMI-GRPO | +4.93 [-1.64, +11.66] | -6.93 [-13.86, -0.99] | +11.62 [+10.05, +13.21] | +4.33 [+3.64, +5.03] | -0.51 [-3.65, +2.78] | +1.11 [-0.14, +2.36] |
| VALOR (DermLIP) | -0.59 [-5.38, +4.14] | -6.93 [-13.86, -0.99] | +2.90 [+1.97, +3.86] | -0.72 [-1.28, -0.15] | -1.65 [-5.22, +1.98] | +0.83 [-0.56, +2.22] |
| VGRefine (SFT) | +17.60 [+10.34, +24.94] | +2.97 [-2.97, +9.90] | -3.73 [-4.67, -2.87] | -0.04 [-0.64, +0.58] | +2.61 [-0.97, +6.12] | +2.22 [+0.56, +3.89] |
| w/o gating and flip | +4.55 [+0.85, +9.10] | -1.98 [-6.93, +2.97] | +1.16 [+0.49, +1.84] | -0.94 [-1.40, -0.48] | -1.87 [-4.21, +0.41] | +1.53 [+0.56, +2.50] |
| w/o risk penalty | +1.67 [-1.12, +5.06] | -1.98 [-6.93, +2.97] | +1.31 [+0.76, +1.89] | +0.11 [-0.25, +0.47] | +0.38 [-1.26, +2.05] | +0.69 [-0.14, +1.53] |

Each cell gives CVC minus the listed comparator in points with its paired 95% interval. The removals respectively disable gating and flip jointly, or the malignant miss cost alone. They do not isolate the two jointly removed terms. [VALOR and VGRefine](TASK-004_exp2_external.md) are adaptations. VALOR uses DermLIP for 144,000 dermatology responses and only the outcome and trace format for 9,600 X-ray responses. VGRefine applies attention changes to SFT. Of the original 128 calibration images, 126 had corresponding box files. All unmatched files were excluded and retained in the inventory.

## Clinical changes with paired uncertainty

The Derm7pt diagnosis bootstrap preserves class counts. A checklist remains with its lesion. SkinCon uses 644 content groups for 646 images. The 607 explicit IU-Xray requests belong to 338 studies. The other samples follow the benchmark manifests. The V–VI results reuse part of DDI. Independent patient linkage is unavailable. These are unadjusted intervals.

### Qwen3.5-9B · CausalDDx minus Outcome-GRPO

| Dataset | Metric | Units | Outcome | CausalDDx | Change in pp [95% CI] |
| --- | --- | ---: | ---: | ---: | ---: |
| Derm7pt | Accuracy | 395 | 74.94 | 75.95 | +1.01 [-1.01, +3.04] |
| Derm7pt | Balanced accuracy | 395 | 57.20 | 63.22 | +6.02 [+1.75, +10.98] |
| Derm7pt | Macro F1 | 395 | 55.76 | 61.41 | +5.66 [+0.98, +10.94] |
| Derm7pt | Melanoma recall | 395 | 60.40 | 56.44 | -3.96 [-9.90, +0.99] |
| Derm7pt_findings | Positive F1 | 395 | 61.98 | 57.31 | -4.66 [-7.33, -2.21] |
| Derm7pt_findings | Negative specificity | 395 | 89.21 | 93.71 | +4.50 [+3.44, +5.59] |
| SkinCon | Positive F1 | 644 | 62.85 | 62.18 | -0.67 [-1.16, -0.17] |
| SkinCon | Negative specificity | 644 | 94.42 | 94.08 | -0.34 [-0.45, -0.24] |
| SkinCon_seen | Positive F1 | 644 | 65.59 | 64.69 | -0.90 [-1.38, -0.42] |
| SkinCon_seen | Negative specificity | 644 | 93.58 | 93.20 | -0.38 [-0.51, -0.26] |
| SkinCon_unseen | Positive F1 | 644 | 28.28 | 31.63 | +3.35 [+0.27, +6.78] |
| SkinCon_unseen | Negative specificity | 644 | 97.44 | 97.25 | -0.19 [-0.38, +0.00] |
| DDI | Accuracy | 656 | 61.74 | 59.76 | -1.98 [-4.57, +0.61] |
| DDI | Balanced accuracy | 656 | 64.85 | 62.75 | -2.10 [-5.16, +0.80] |
| DDI | Malignant recall | 656 | 71.35 | 69.01 | -2.34 [-7.55, +2.63] |
| DDI-V-VI | Accuracy | 207 | 59.42 | 58.94 | -0.48 [-5.31, +4.35] |
| DDI-V-VI | Balanced accuracy | 207 | 59.04 | 57.27 | -1.77 [-8.17, +4.57] |
| DDI-V-VI | Malignant recall | 207 | 58.33 | 54.17 | -4.17 [-15.79, +7.41] |
| Fitzpatrick17k | Accuracy | 3000 | 77.67 | 78.93 | +1.27 [+0.30, +2.23] |
| Fitzpatrick17k | Balanced accuracy | 3000 | 77.67 | 78.93 | +1.27 [+0.28, +2.24] |
| Fitzpatrick17k | Malignant recall | 3000 | 70.20 | 72.47 | +2.27 [+0.73, +3.79] |
| MedThinkVQA | Accuracy | 720 | 43.33 | 45.14 | +1.81 [+0.42, +3.19] |
| IU-Xray | Positive F1 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Negative specificity | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |

### MedGemma-4B · CausalDDx minus Outcome-GRPO

| Dataset | Metric | Units | Outcome | CausalDDx | Change in pp [95% CI] |
| --- | --- | ---: | ---: | ---: | ---: |
| Derm7pt | Accuracy | 395 | 69.62 | 68.10 | -1.52 [-4.30, +1.27] |
| Derm7pt | Balanced accuracy | 395 | 55.62 | 60.03 | +4.40 [-1.12, +10.47] |
| Derm7pt | Macro F1 | 395 | 54.40 | 55.39 | +0.99 [-4.09, +6.33] |
| Derm7pt | Melanoma recall | 395 | 52.48 | 51.49 | -0.99 [-4.95, +2.97] |
| Derm7pt_findings | Positive F1 | 395 | 54.26 | 51.99 | -2.27 [-4.35, -0.32] |
| Derm7pt_findings | Negative specificity | 395 | 91.19 | 92.35 | +1.16 [+0.38, +1.97] |
| SkinCon | Positive F1 | 644 | 59.97 | 52.90 | -7.07 [-7.86, -6.31] |
| SkinCon | Negative specificity | 644 | 93.55 | 90.37 | -3.19 [-3.41, -2.97] |
| SkinCon_seen | Positive F1 | 644 | 62.92 | 60.19 | -2.74 [-3.34, -2.14] |
| SkinCon_seen | Negative specificity | 644 | 92.70 | 91.20 | -1.50 [-1.67, -1.34] |
| SkinCon_unseen | Positive F1 | 644 | 25.85 | 14.57 | -11.28 [-14.94, -7.67] |
| SkinCon_unseen | Negative specificity | 644 | 96.64 | 87.37 | -9.27 [-10.11, -8.45] |
| DDI | Accuracy | 656 | 66.16 | 66.77 | +0.61 [-2.13, +3.51] |
| DDI | Balanced accuracy | 656 | 61.97 | 63.71 | +1.74 [-1.50, +5.00] |
| DDI | Malignant recall | 656 | 53.22 | 57.31 | +4.09 [-1.71, +9.73] |
| DDI-V-VI | Accuracy | 207 | 64.25 | 66.18 | +1.93 [-2.90, +7.25] |
| DDI-V-VI | Balanced accuracy | 207 | 54.91 | 56.17 | +1.26 [-5.25, +7.76] |
| DDI-V-VI | Malignant recall | 207 | 37.50 | 37.50 | +0.00 [-11.76, +11.63] |
| Fitzpatrick17k | Accuracy | 3000 | 76.77 | 76.70 | -0.07 [-1.07, +0.93] |
| Fitzpatrick17k | Balanced accuracy | 3000 | 76.77 | 76.70 | -0.07 [-1.07, +0.93] |
| Fitzpatrick17k | Malignant recall | 3000 | 66.47 | 67.13 | +0.67 [-0.92, +2.25] |
| MedThinkVQA | Accuracy | 720 | 44.31 | 44.72 | +0.42 [-1.53, +2.36] |
| IU-Xray | Positive F1 | 338 | 83.33 | 85.11 | +1.77 [+0.00, +4.68] |
| IU-Xray | Negative specificity | 338 | 99.10 | 99.46 | +0.36 [+0.00, +0.91] |

## Verifier and explanation audits

The sign check uses the minimum of a frozen base-model FiLM margin and two signed frozen SFT margins, one direct and one in the native structured format. Process rewards use the within-prompt standard deviation with 0.25 damping and no mean subtraction. Requiring both SFT checks was a training-replay refinement to variant 1B. Variant 1A and each individual SFT sign check missed the combined replay gate. On pilot A, contradicted present claims with positive local credit fell from 285/378 to 55/378. The [pilot and full-run audit](TASK-004_exp2_claims.md) includes the control replay, missing unannotated claims and occurrence weighting.

| Backbone | Polarity | Credit AUC % | Correct | Contradicted | Unknown | Rewarded errors | Rewarded % | Mean true credit | Mean false credit |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | present | 75.67 | 72362 | 2737 | 84513 | 1027 | 37.52 | +0.2959 | -0.0018 |
| Qwen3.5-9B | absent | 88.89 | 86381 | 5375 | 82 | 2406 | 44.76 | +0.6130 | +0.0176 |
| MedGemma-4B | present | 63.51 | 71098 | 4547 | 103901 | 3241 | 71.28 | +0.3029 | +0.1612 |
| MedGemma-4B | absent | 78.48 | 84571 | 7175 | 1960 | 5084 | 70.86 | +0.5796 | +0.2107 |

The table keeps repeated claims and excludes unknowns from the listed error proportions. The replay gate does not guarantee reliability on later on-policy claims. On Qwen, 1,027 of 2,737 contradicted present claims still obtained positive credit during full training. Mean credit on contradicted absent claims was positive. In MedGemma, 71.28% of contradicted present claims and 70.86% of contradicted absent claims obtained positive credit. Repeated claims can dominate averages. These observations limit claims about verifier faithfulness.

### Exploratory review of diagnostic traces

| Backbone | Arm | Right diagnosis | Joint / 395 | Supported | Contradicted | Unknown | True present / 699 | Coverage % |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | SFT-Only | 280 | 140 | 883 | 302 | 0 | 136 | 19.46 |
| Qwen3.5-9B | Outcome-GRPO | 296 | 162 | 934 | 251 | 0 | 222 | 31.76 |
| Qwen3.5-9B | CausalDDx | 300 | 189 | 984 | 200 | 1 | 63 | 9.01 |
| MedGemma-4B | SFT-Only | 253 | 144 | 942 | 237 | 5 | 95 | 13.59 |
| MedGemma-4B | Outcome-GRPO | 275 | 144 | 943 | 238 | 4 | 125 | 17.88 |
| MedGemma-4B | CausalDDx | 269 | 0 | 706 | 84 | 0 | 47 | 6.72 |

Joint requires a correct diagnosis and a parsed trace with at least three distinct supported checklist findings, with no malformed, conflicting, unknown or incorrect finding. Coverage measures the share of the 699 annotated positive opportunities correctly mentioned. In Qwen, joint successes rose from 162 to 189 while correctly mentioned positive findings fell from 222 to 63. In MedGemma, joint successes fell from 144 to zero. Every one of the 395 MedGemma CVC responses repeated a signed claim and lacked three distinct claims. Training records show positive process credit on 7,945 of 8,182 repetitions in MedGemma diagnosis responses, including 434 contradicted repetitions. The training audit is descriptive and cannot establish why the text repeated. [Trace counts](TASK-004_diagnostic_observations.md) measure tag agreement only. They cannot certify free prose or internal reasoning.

## Nested voting on the two fixed policies

These are sampled accuracies. Each smaller budget uses the first N of 16 draws. The two CVC decisions share all prompts, outputs and order. Their difference isolates reweighting. The Outcome comparison also changes the underlying policy. We use the frozen verifier and exponent coefficient 2. The single-draw sample can differ from a greedy clinical answer. The [vote audit](TASK-004_exp3_votes.md) counts ties, answer switches and concordance.

### Qwen3.5-9B · Nested draws

| Dataset | N | Outcome Maj | CVC Maj | CVC-TTS | vs Outcome Maj [95% CI] | vs CVC Maj [95% CI] |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| MedThinkVQA | 1 | 42.92 | 45.00 | 45.00 | +2.08 [+0.69, +3.61] | +0.00 [+0.00, +0.00] |
| MedThinkVQA | 2 | 42.92 | 45.00 | 44.72 | +1.81 [+0.42, +3.33] | -0.28 [-1.11, +0.56] |
| MedThinkVQA | 4 | 43.61 | 45.00 | 45.42 | +1.81 [+0.42, +3.33] | +0.42 [-0.42, +1.39] |
| MedThinkVQA | 8 | 43.89 | 45.00 | 45.14 | +1.25 [+0.00, +2.50] | +0.14 [-0.42, +0.69] |
| MedThinkVQA | 16 | 43.47 | 45.00 | 44.58 | +1.11 [+0.00, +2.36] | -0.42 [-1.11, +0.28] |
| Derm7pt | 1 | 73.42 | 75.70 | 75.70 | +2.28 [-0.51, +5.06] | +0.00 [+0.00, +0.00] |
| Derm7pt | 2 | 73.42 | 75.70 | 75.95 | +2.53 [-0.25, +5.32] | +0.25 [-1.01, +1.52] |
| Derm7pt | 4 | 74.43 | 75.95 | 75.70 | +1.27 [-1.27, +3.80] | -0.25 [-1.01, +0.51] |
| Derm7pt | 8 | 75.19 | 76.20 | 75.44 | +0.25 [-2.03, +2.53] | -0.76 [-1.77, +0.00] |
| Derm7pt | 16 | 74.68 | 76.20 | 75.19 | +0.51 [-1.77, +2.78] | -1.01 [-2.03, -0.25] |

### MedGemma-4B · Nested draws

| Dataset | N | Outcome Maj | CVC Maj | CVC-TTS | vs Outcome Maj [95% CI] | vs CVC Maj [95% CI] |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| MedThinkVQA | 1 | 43.33 | 44.58 | 44.58 | +1.25 [-0.83, +3.33] | +0.00 [+0.00, +0.00] |
| MedThinkVQA | 2 | 43.33 | 44.58 | 44.58 | +1.25 [-0.97, +3.47] | +0.00 [-1.11, +1.11] |
| MedThinkVQA | 4 | 45.00 | 44.58 | 44.31 | -0.69 [-2.50, +1.25] | -0.28 [-1.39, +0.83] |
| MedThinkVQA | 8 | 45.14 | 44.86 | 45.14 | +0.00 [-1.94, +1.81] | +0.28 [-0.83, +1.39] |
| MedThinkVQA | 16 | 44.31 | 45.00 | 44.44 | +0.14 [-1.39, +1.67] | -0.56 [-1.39, +0.14] |
| Derm7pt | 1 | 69.11 | 68.35 | 68.35 | -0.76 [-4.05, +2.53] | +0.00 [+0.00, +0.00] |
| Derm7pt | 2 | 69.11 | 68.35 | 68.61 | -0.51 [-3.80, +2.78] | +0.25 [-1.01, +1.52] |
| Derm7pt | 4 | 70.38 | 67.85 | 68.10 | -2.28 [-5.32, +0.76] | +0.25 [-0.51, +1.27] |
| Derm7pt | 8 | 70.13 | 69.37 | 69.11 | -1.01 [-4.05, +2.03] | -0.25 [-0.76, +0.00] |
| Derm7pt | 16 | 69.62 | 68.61 | 68.61 | -1.01 [-3.80, +1.77] | +0.00 [+0.00, +0.00] |

| Family | Set | Gains over CVC Maj | Losses | Weighted minus CVC Maj [95% CI] | Weighted at 16 minus 1 [95% CI] |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Derm7pt | 0 | 4 | -1.01 [-2.03, -0.25] | -0.51 [-2.28, +1.27] |
| Qwen3.5-9B | MedThinkVQA | 2 | 5 | -0.42 [-1.11, +0.28] | -0.42 [-1.67, +0.97] |
| MedGemma-4B | Derm7pt | 0 | 0 | +0.00 [+0.00, +0.00] | +0.25 [-1.77, +2.28] |
| MedGemma-4B | MedThinkVQA | 2 | 6 | -0.56 [-1.39, +0.14] | -0.14 [-1.81, +1.53] |

The last two columns are percentage-point changes. Gains and losses count changes in correctness at sixteen draws. Switching from one incorrect answer to another contributes neither. Evaluate the entire curve, including negative changes, before attributing a benefit to test-time verification.

At N = 16, reweighting decreased accuracy in three comparisons and tied in one. On Qwen Derm7pt, weighting changed four correct decisions to errors and corrected none. Under MedGemma the same comparison gave identical accuracy on Derm7pt. The results provide no consistent evidence of improved accuracy from increasing this verifier's budget. A gain over Outcome alone cannot isolate the effect of reweighting.

## Supplementary controls

### Identifying the VGRefine effect

Replaying Qwen SFT with Transformers instead of vLLM changed 229 of 39,151 labels. Adding the attention intervention within Transformers changed 269. The paired changes in Derm7pt BAcc were +0.49 [+0.00, +1.17] and +0.85 [-0.79, +3.55] points respectively. The matched control used identical images, prompts, rank assignment, batch settings, adapter and order. The interval for the attention effect includes zero. These [extra predictions](TASK-004_exp2_external.md) are outside the registered ledger.

### Local illustrations on Qwen

| Dataset | Requests | Eligible | Matched | Free flip | Direct flip | Both and finding | Patches mapped for example |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | 2765 | 2765 | 1323 | 31 | 39 | 9 | 768 |
| IU-Xray | 607 | 583 | 570 | 278 | 270 | 270 | 528 |

There are seven requests per Derm7pt lesion. For IU-Xray, 24 of 607 questions lie outside the trained concept axes. The two fixed examples illustrate a melanoma–nevus reversal and an explicit radiographic finding change. Free generation, constrained initial-token diagnosis and the finding decision all changed under the target edit and retained their original answers under the cyclic control. All three reproduced at a batch size of three. The two direct questions for IU-Xray are identical. The columns overlap. Counts use requests and can include several questions per lesion or study.

[Figure 4](TASK-004_exp4_examples.md) includes original inputs, attention and the change in presence versus absence log-odds from a gray patch reference. Both views enter inference. Only one is displayed. These signed maps are model sensitivities. The earlier sweep selected these two examples after inference. Selection did not affect training.

### Sensitivity to the other concept chosen for control

| Dataset | Alternatives | Matched | Free flips | Other mean % | Target minus other [95% CI] | Stable free flips | Stable on all branches | Fixed case target flip | Other answers retained on fixed case |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | 6 | 1323 | 42 | 2.54 | +0.63 [+0.11, +1.20] | 12 | 2 | yes | 6 / 6 |
| IU-Xray | 8 | 570 | 282 | 1.29 | +48.18 [+44.58, +51.79] | 252 | 242 | yes | 8 / 8 |

This secondary comparison reruns each eligible query under every trained alternative in the same domain and direction. The original matching denominator remains fixed. Free flips require the intended source and destination in the new batch. Stability requires every other axis to preserve the original decision. The contrast subtracts the mean destination-change indicator across alternatives from the target indicator. Intervals resample lesions or studies. An alternative may also be diagnostically relevant. The original cases remain fixed. Both free answers retained their original decisions under all alternatives. For the illustrated Derm7pt lesion the direct answer was stable under only three of six controls. The direct finding retained its original answer under all six. Among 1,323 matched lesion requests, only two passed every branch under every alternative. The corresponding number on IU-Xray was 242 of 570. These selected examples cannot stand in for the population rates. The [full comparison](TASK-004_exp4_examples.md) includes branch-level checks and agreement with the original cyclic batch.

## Compute and reproducibility

| Family | Outcome train | CVC train | Outcome samples | CVC samples | CVC verification | CVC sampling plus verification |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | 9.93 | 13.33 | 1.43 | 1.43 | 1.63 | 3.06 |
| MedGemma-4B | 9.35 | 12.74 | 1.19 | 1.21 | 1.33 | 2.53 |

GPU hours include loading and shutdown in the measured eight-board intervals. Sampling uses all 16 draws for 1,115 inputs. The costs exclude shared editor fitting, SFT, development and the separate clinical and qualitative evaluations. [Compute details](TASK-004_compute.md) report throughput, both interrupted runs, time coverage and board energy estimates.

Across the eight cards the time-weighted mean usage since the pivot was 77.17–80.23% through 2026-12-17T03:33:17Z. The longest observed unbroken interval below 70% was 618.37 seconds. The lowest complete trailing hour averaged 55.04%. The longest stretch with a trailing one-hour mean below 70% was 5076.91 seconds on GPU 1 from 2026-12-17T02:08:40Z to 2026-12-17T03:33:17Z. This missed the rolling-hour objective. The final interval extends to the last recorded audit and may be right-censored. A failed first supplementary generation and its retry contributed to the longest uninterrupted dip. The last multi-GPU run completed at 03:31:35 UTC on 17 December 2026. The [monitoring record](TASK-004_gpu.md) includes all transitions and the independent measurements used inside sampling gaps. No synthetic load was used.

### Frozen provenance

[Source code](https://github.com/yuhos16/CausalDDx/tree/5b4a6d116c244e7c0595cfa7396a9ff9b9a7a7c8) at 5b4a6d116c244e7c0595cfa7396a9ff9b9a7a7c8. [Metrics](https://github.com/yuhos16/CausalDDx-Ops/blob/738e1fd8250b9fe55f9c769d9ca0d953a38ca19d/METRICS/leaderboard.csv) last changed at 738e1fd8250b9fe55f9c769d9ca0d953a38ca19d. The [active matrix](https://github.com/yuhos16/CausalDDx/blob/5b4a6d116c244e7c0595cfa7396a9ff9b9a7a7c8/configs/experiment_matrix.yaml) includes the calibration change in Feedback 003. The development and training choices are in [policy decisions](TASK-004_exp2_policies.md). The matched schedule and registered adapter digests remain in STATE. The original 238 metric rows and header match their pre-sprint digest. All four cohort configurations pass 374 tests apiece.

The final [audit](https://github.com/yuhos16/CausalDDx/blob/5b4a6d116c244e7c0595cfa7396a9ff9b9a7a7c8/scripts/audit_acl_results.py) accounted for 760 shards and 961,122 predictions. Additional counters record 67,546 edits, 35,680 verifier draws, 77,442 observations and three direct retries. These totals include repeated samples, prompts and inference formats. They do not describe independent cases.

| Verified item | SHA-256 |
| --- | --- |
| Overall leaderboard | c20eef76da55e8a042470c73c645b9819897435bfac6b344b12ad8538fd3dacf |
| Pre-sprint prefix | 007e04ec6dcc8a1e694f7d22299336bb3af035642fc3ed0cb40ae786b3bd4d55 |
| Active experiment matrix | b3184b9121c31c6bedce8a8a06fec567a59277ec225d6d8dbc0c7c7fa322f850 |
| Matched plan | 4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be |
| Ledger audit | 00252dd071afb370255c8cc24e1c82e79f197cea44dca13c4e1967bb92069577 |
| Tables, TeX | 04d903b9460eace980b8ea1e6aa3316a93f39466c0a879469ee3d21c9cd18167 |
| Compiled tables | 68814b643025c5baf6a2a2cd179b590e9fa7c27be250196720ad3e4f599e8402 |
| Figure measurement block | 8df24ce58a42685a6efeb44d8328a696ac0d3bb650cea377aec3f31d5494d97b |
| Private Figure 4 | 2cbad277f4d836a5fdd87601c2e050caf8977276f612abb43f50760ab89c4ca7 |
| Chinese summary | 6b586c13516d713ea52c275d7ad2ce1e4889aa489f06a928f926de755d74b21e |

### Reproduce the aggregate tables and plots

Use Python with NumPy and Matplotlib in the code repository with the frozen Ops checkout as its sibling. The [measurement block](TASK-004_plot_data.md) contains every point and interval for Figures 2, 3 and S1.

~~~bash
python scripts/render_acl_tables.py --ops ../CausalDDx-Ops --output outputs/acl_paper/rebuilt/acl_tables.tex
python scripts/rebuild_acl_figures.py --ops ../CausalDDx-Ops --out outputs/acl_paper/rebuilt
~~~

The server reproduced all four aggregate PNGs byte for byte from the two Git repositories. The compiled table check recovered 348 decimals from ten tables. The local directory /225045038/CausalDDx/outputs/acl_paper contains acl_tables.tex, acl_manuscript.pdf, CausalDDx_ACL2027_results_zh.pdf, fig2_scaling, fig3_qwen, fig3_medgemma and figs1_clinical. The private subdirectory contains fig4_counterfactuals.pdf and its PNG. Individual records, pictures, adapters, weights and checkpoints stay on the server. Verify image permissions before any external use.

## Supplementary raw and retry tables

Raw answers use the unconstrained raw prompt. A closed retry replaces an invalid structured answer with a secondary label decision only in the supplementary sensitivity analysis. All primary endpoints include first-pass errors. The VGRefine comparison has raw and structured conditions. It excludes the closed-retry condition.

### Invalid raw first responses

| Backbone | Arm | Diagnosis / 395 | Checklist / 2,765 | SkinCon / 31,008 | DDI / 656 | Fitz / 3,000 | VQA / 720 | IU / 607 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | SFT-Only | 296 | 0 | 0 | 127 | 429 | 578 | 0 |
| Qwen3.5-9B | Outcome-GRPO | 298 | 0 | 0 | 27 | 103 | 637 | 0 |
| Qwen3.5-9B | Occlusion-VPMI-GRPO | 268 | 0 | 0 | 12 | 55 | 661 | 0 |
| Qwen3.5-9B | CausalDDx | 351 | 0 | 0 | 26 | 100 | 692 | 0 |
| Qwen3.5-9B | VALOR (DermLIP) | 302 | 0 | 0 | 11 | 50 | 669 | 0 |
| Qwen3.5-9B | VGRefine (SFT) | 288 | 0 | 0 | 126 | 423 | 586 | 0 |
| Qwen3.5-9B | w/o gating and flip | 344 | 0 | 0 | 48 | 152 | 676 | 0 |
| Qwen3.5-9B | w/o risk penalty | 358 | 0 | 0 | 41 | 170 | 693 | 0 |
| MedGemma-4B | SFT-Only | 370 | 0 | 6 | 254 | 1094 | 277 | 0 |
| MedGemma-4B | Outcome-GRPO | 390 | 0 | 16 | 175 | 571 | 435 | 0 |
| MedGemma-4B | CausalDDx | 389 | 0 | 21 | 131 | 551 | 448 | 0 |

The parsing gate applies to structured prompts. Under raw prompts the CVC answers could not be parsed for 351 Qwen and 389 MedGemma diagnoses. On MedThinkVQA the counts were 692 and 448. Scores using these prompts combine format failures and incorrect labels. The two prompt formats should be reported separately.

### Qwen3.5-9B · Raw responses

| Arm | D7 Acc | D7 BAcc | D7 macro F1 | D7 Mel | DDI BAcc | DDI Sens | V–VI BAcc | V–VI Sens | Fitz BAcc | Fitz Sens |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT-Only | 19.24 | 11.81 | 17.08 | 37.62 | 50.35 | 70.18 | 44.36 | 60.42 | 66.43 | 61.07 |
| Outcome-GRPO | 21.27 | 9.56 | 14.98 | 9.90 | 62.49 | 70.76 | 54.44 | 54.17 | 75.63 | 67.20 |
| Occlusion-VPMI-GRPO | 26.84 | 10.96 | 15.50 | 11.88 | 61.22 | 71.93 | 55.99 | 60.42 | 76.47 | 69.07 |
| CausalDDx | 9.11 | 4.02 | 7.10 | 2.97 | 59.81 | 70.76 | 51.20 | 52.08 | 76.07 | 70.27 |
| VALOR (DermLIP) | 20.51 | 7.82 | 11.56 | 3.96 | 64.04 | 67.25 | 52.38 | 43.75 | 75.70 | 67.13 |
| VGRefine (SFT) | 19.49 | 12.22 | 17.00 | 40.59 | 51.75 | 71.35 | 45.30 | 60.42 | 66.40 | 60.80 |
| w/o gating and flip | 10.63 | 5.19 | 9.12 | 4.95 | 61.01 | 68.42 | 51.83 | 52.08 | 74.67 | 65.87 |
| w/o risk penalty | 7.59 | 3.36 | 6.05 | 1.98 | 59.09 | 70.76 | 52.75 | 58.33 | 74.87 | 68.20 |

| Arm | Checklist F1 | Checklist Spec | SkinCon F1 | SkinCon Spec | IU F1 | IU Spec | MedThink Acc |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT-Only | 49.31 | 96.85 | 61.53 | 94.03 | 85.11 | 99.46 | 8.89 |
| Outcome-GRPO | 61.95 | 88.00 | 62.00 | 94.04 | 87.23 | 99.64 | 5.28 |
| Occlusion-VPMI-GRPO | 64.52 | 81.80 | 57.52 | 91.96 | 88.66 | 99.46 | 3.47 |
| CausalDDx | 58.15 | 92.98 | 61.59 | 93.76 | 86.02 | 99.64 | 1.67 |
| VALOR (DermLIP) | 62.29 | 90.17 | 62.40 | 94.24 | 87.23 | 99.64 | 3.06 |
| VGRefine (SFT) | 50.33 | 95.98 | 60.96 | 93.68 | 85.11 | 99.46 | 8.47 |
| w/o gating and flip | 59.11 | 91.72 | 62.50 | 94.13 | 88.42 | 99.64 | 2.92 |
| w/o risk penalty | 58.41 | 91.24 | 61.39 | 93.65 | 86.02 | 99.64 | 1.81 |

### MedGemma-4B · Raw responses

| Arm | D7 Acc | D7 BAcc | D7 macro F1 | D7 Mel | DDI BAcc | DDI Sens | V–VI BAcc | V–VI Sens | Fitz BAcc | Fitz Sens |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT-Only | 1.77 | 4.12 | 4.35 | 0.00 | 36.45 | 8.77 | 29.11 | 10.42 | 38.60 | 8.87 |
| Outcome-GRPO | 0.76 | 1.65 | 2.88 | 1.98 | 45.32 | 19.30 | 43.22 | 22.92 | 54.73 | 29.93 |
| CausalDDx | 1.27 | 2.04 | 3.75 | 3.96 | 47.07 | 12.28 | 44.93 | 12.50 | 51.90 | 21.00 |

| Arm | Checklist F1 | Checklist Spec | SkinCon F1 | SkinCon Spec | IU F1 | IU Spec | MedThink Acc |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT-Only | 45.61 | 92.55 | 58.74 | 93.16 | 84.21 | 99.28 | 29.03 |
| Outcome-GRPO | 56.15 | 88.82 | 58.12 | 92.71 | 85.71 | 99.10 | 18.89 |
| CausalDDx | 52.65 | 90.76 | 55.13 | 91.16 | 85.42 | 99.28 | 17.36 |

### Qwen3.5-9B · Closed-label retries

| Arm | D7 Acc | D7 BAcc | D7 macro F1 | D7 Mel | DDI BAcc | DDI Sens | V–VI BAcc | V–VI Sens | Fitz BAcc | Fitz Sens |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT-Only | 70.89 | 44.28 | 44.54 | 53.47 | 59.23 | 76.61 | 55.23 | 70.83 | 74.77 | 73.07 |
| Outcome-GRPO | 74.94 | 57.20 | 55.59 | 60.40 | 64.85 | 71.35 | 59.04 | 58.33 | 77.67 | 70.20 |
| Occlusion-VPMI-GRPO | 74.68 | 58.50 | 57.63 | 64.36 | 63.26 | 65.50 | 56.03 | 47.92 | 76.70 | 68.07 |
| CausalDDx | 75.95 | 63.22 | 61.41 | 56.44 | 62.75 | 69.01 | 57.27 | 54.17 | 78.93 | 72.47 |
| VALOR (DermLIP) | 74.43 | 63.82 | 59.58 | 63.37 | 64.40 | 65.50 | 53.32 | 43.75 | 76.13 | 66.53 |
| w/o gating and flip | 74.68 | 58.67 | 57.79 | 58.42 | 64.62 | 68.42 | 58.12 | 52.08 | 78.67 | 71.00 |
| w/o risk penalty | 74.94 | 61.56 | 57.98 | 58.42 | 62.37 | 67.84 | 56.23 | 52.08 | 78.70 | 71.47 |

| Arm | Checklist F1 | Checklist Spec | SkinCon F1 | SkinCon Spec | IU F1 | IU Spec | MedThink Acc |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT-Only | 47.87 | 97.53 | 62.30 | 94.42 | 86.67 | 100.00 | 42.64 |
| Outcome-GRPO | 61.98 | 89.21 | 62.85 | 94.42 | 86.02 | 99.64 | 43.33 |
| Occlusion-VPMI-GRPO | 64.94 | 82.09 | 57.85 | 92.08 | 87.23 | 99.64 | 44.03 |
| CausalDDx | 57.31 | 93.71 | 62.18 | 94.08 | 86.02 | 99.64 | 45.14 |
| VALOR (DermLIP) | 62.81 | 90.80 | 62.89 | 94.42 | 86.02 | 99.64 | 44.31 |
| w/o gating and flip | 57.95 | 92.55 | 63.11 | 94.43 | 86.02 | 99.64 | 43.61 |
| w/o risk penalty | 58.98 | 92.40 | 62.06 | 93.97 | 86.02 | 99.64 | 44.44 |

### MedGemma-4B · Closed-label retries

| Arm | D7 Acc | D7 BAcc | D7 macro F1 | D7 Mel | DDI BAcc | DDI Sens | V–VI BAcc | V–VI Sens | Fitz BAcc | Fitz Sens |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT-Only | 64.05 | 43.96 | 38.13 | 22.77 | 59.24 | 54.97 | 57.90 | 54.17 | 72.37 | 68.53 |
| Outcome-GRPO | 69.62 | 55.62 | 54.40 | 52.48 | 61.97 | 53.22 | 54.91 | 37.50 | 76.77 | 66.47 |
| CausalDDx | 68.10 | 60.03 | 55.39 | 51.49 | 63.71 | 57.31 | 56.17 | 37.50 | 76.70 | 67.13 |

| Arm | Checklist F1 | Checklist Spec | SkinCon F1 | SkinCon Spec | IU F1 | IU Spec | MedThink Acc |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT-Only | 48.59 | 93.56 | 56.60 | 92.35 | 85.11 | 99.46 | 44.17 |
| Outcome-GRPO | 54.26 | 91.19 | 59.97 | 93.55 | 83.33 | 99.10 | 44.31 |
| CausalDDx | 51.99 | 92.35 | 52.90 | 90.37 | 85.11 | 99.46 | 44.72 |
