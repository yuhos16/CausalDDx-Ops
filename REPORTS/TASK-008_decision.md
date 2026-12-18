# TASK-008 · Report primary endpoints and defer additional v6 runs to the controller

## Report primary endpoints and defer additional v6 runs to the controller · 2026-12-18T05:52:24Z

Qwen met 0/4 prespecified groups and 2/8 individual checks. Controller feedback 009 defers TTS and ablations regardless of these results. Proceed to TASK-009. Leave the final v4 versus v6 choice to the controller.

### Qwen conditions at the fixed endpoint

| Group | Endpoint | Threshold | Observed | Met | Group met |
| --- | --- | ---: | ---: | ---: | ---: |
| 1 | Derm7pt BAcc | At least 61.50% | 57.99% | No | No |
| 2 | Checklist positive F1 | At least 60.00% | 58.88% | No | No |
| 2 | Checklist specificity | At least 91.50% | 91.14% | No | No |
| 3 | SkinCon positive F1 | At least 62.80% | 62.76% | No | No |
| 3 | DDI BAcc | At least 64.80% | 66.36% | Yes | No |
| 3 | DDI V–VI malignant sensitivity | At least 54.00% | 50.00% | No | No |
| 4 | MedThinkVQA accuracy | At least 44.50% | 44.44% | No | No |
| 4 | Unparsed on every panel | Below 1.00% | 0.00% worst | Yes | No |

All comparisons use unrounded measurements from the first structured answer. The DDI V–VI subgroup has 48 malignant cases. The policy detected 24 of the 48 and needed at least 26 for the stated floor. The parsing check is separate for each of the seven panels.

| Panel | Questions | Unparsed | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 395 | 0 | 0.00 |
| Derm7pt_findings | 2765 | 0 | 0.00 |
| SkinCon | 31008 | 0 | 0.00 |
| DDI | 656 | 0 | 0.00 |
| Fitzpatrick17k | 3000 | 0 | 0.00 |
| MedThinkVQA | 720 | 0 | 0.00 |
| IU-Xray | 607 | 0 | 0.00 |

### qwen3_5_9b

Unparsed 0 of 39,151. Values are percentages and changes in percentage points.

| Endpoint | Outcome | v4 | v5 | v6 | vs Outcome and 95% interval | vs v4 and 95% interval | vs v5 and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt BAcc | 57.20 | 60.73 | 56.14 | 57.99 | +0.79 [-2.63, +3.83] | -2.74 [-6.19, +0.04] | +1.85 [-2.70, +5.97] |
| Checklist positive F1 | 61.98 | 57.75 | 54.82 | 58.88 | -3.10 [-5.60, -0.71] | +1.13 [-0.50, +2.81] | +4.06 [+2.01, +6.13] |
| Checklist specificity | 89.21 | 93.42 | 94.87 | 91.14 | +1.94 [+0.88, +3.00] | -2.27 [-3.06, -1.53] | -3.73 [-4.68, -2.86] |
| SkinCon positive F1 | 62.85 | 62.85 | 63.40 | 62.76 | -0.09 [-0.65, +0.48] | -0.09 [-0.63, +0.46] | -0.64 [-1.24, -0.04] |
| DDI BAcc | 64.85 | 64.95 | 65.33 | 66.36 | +1.51 [-1.48, +4.39] | +1.41 [-0.38, +3.27] | +1.03 [-1.27, +3.34] |
| DDI V–VI malignant sensitivity | 58.33 | 50.00 | 56.25 | 50.00 | -8.33 [-20.00, +2.50] | +0.00 [-6.12, +6.12] | -6.25 [-15.91, +2.27] |
| MedThinkVQA accuracy | 43.33 | 45.14 | 44.72 | 44.44 | +1.11 [-0.28, +2.50] | -0.69 [-1.94, +0.56] | -0.28 [-1.39, +0.83] |
| Melanoma sensitivity | 60.40 | 62.38 | 56.44 | 60.40 | +0.00 [-4.95, +4.95] | -1.98 [-4.95, +0.00] | +3.96 [-0.99, +9.90] |
| SkinCon unseen positive F1 | 28.28 | 29.01 | 29.89 | 28.01 | -0.27 [-2.92, +2.38] | -1.00 [-2.41, +0.38] | -1.88 [-3.86, +0.19] |
| SkinCon unseen specificity | 97.44 | 97.41 | 97.77 | 97.18 | -0.25 [-0.48, -0.05] | -0.22 [-0.38, -0.06] | -0.59 [-0.80, -0.40] |
| Joint with a true positive | 14.18 | 7.85 | 6.84 | 10.13 | -4.05 [-7.59, -0.51] | +2.28 [+0.25, +4.56] | +3.29 [+1.01, +5.57] |
| Joint with only negative claims | 26.84 | 47.34 | 46.08 | 31.90 | +5.06 [+1.27, +8.86] | -15.44 [-18.99, -11.90] | -14.18 [-17.97, -10.38] |
| Trace positive sensitivity | 31.76 | 10.01 | 9.73 | 15.74 | -16.02 [-19.20, -12.74] | +5.72 [+3.97, +7.57] | +6.01 [+4.28, +7.82] |

### medgemma_4b

The training-only hard gate failed. There is no v6 policy or clinical result for this backbone. The [calibration report](TASK-008_calibration.md) gives the measured failure and the exact domain and fallback checks. Its frozen margins are still defined for the independent verifier comparison.

The policy, reward, training duration and clinical decision rule were fixed before this evaluation. The comparisons are descriptive under repeated benchmark inspection. Each paired interval uses 10,000 case draws with the original grouping or stratification and a single training seed. It excludes optimization variability and has no multiplicity adjustment. The [paired tables](TASK-008_matched.md) include the other controls. The [on-policy audit](TASK-008_on_policy.md) reports changes in generated claims and conditional step rewards. The [calibration audit](TASK-008_calibration.md) uses the training split only. Decision SHA-256 c78deed9fd8aaa042fa9dd78d804a5feb90cc8f250fc705784cce5cb9c541435.
