# TASK-007 · Pair first answers and diagnostic evidence for q9_cvc_acl_v5

## Pair first answers and diagnostic evidence for q9_cvc_acl_v5 · 2026-12-17T22:17:27Z

The q9_cvc_acl_v5 first answer audit measured Joint 209/395 and true present 68/699. 0/395 responses repeated a concept. No repeated claim increased coverage.

| Run | Correct | Valid | Joint | True + | False + | True − | False − | Conflict | Repeated responses | Extra claims | Repeated same sign |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_outcome_acl_v2 | 296 | 395 | 162 | 222 | 100 | 712 | 151 | 0 | 0 | 0 | 0 |
| q9_cvc_acl_v3 | 300 | 395 | 189 | 63 | 35 | 921 | 165 | 0 | 0 | 0 | 0 |
| q9_cvc_acl_v4 | 301 | 395 | 218 | 70 | 34 | 953 | 128 | 0 | 0 | 0 | 0 |
| q9_valor_acl_v2 | 294 | 395 | 0 | 215 | 388 | 184 | 3 | 0 | 0 | 0 | 0 |
| q9_cvc_acl_v5 | 292 | 395 | 209 | 68 | 31 | 956 | 130 | 0 | 0 | 0 | 0 |

Joint requires a correct diagnosis, a valid structured trace and at least three distinct supported criteria with no malformed, unknown, conflicting or contradicted criterion. Coverage counts positive checklist entries across all cases. A trace may repeat a correct concept without contributing a second distinct criterion. The repeated-response column ignores polarity, normalizes Unicode and collapses whitespace. The final column uses the original signed counting rule. These measures concern the consistency of generated answers and evidence. Clinical safety was not assessed.

### Decomposition of Joint and positive evidence

| Run | Joint | With true positive | Absence only | Absence only despite positive findings | True positives in trace | Direct true positives | Shared positives |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_outcome_acl_v2 | 162 | 56 | 106 | 24 | 222 | 414 | 211 |
| q9_cvc_acl_v3 | 189 | 15 | 174 | 76 | 63 | 333 | 57 |
| q9_cvc_acl_v4 | 218 | 31 | 187 | 86 | 70 | 339 | 67 |
| q9_valor_acl_v2 | 0 | 0 | 0 | 0 | 215 | 407 | 117 |
| q9_cvc_acl_v5 | 209 | 27 | 182 | 87 | 68 | 304 | 64 |

Joint counts use 395 diagnosis cases. Direct and traced positives use 699 annotated positive criteria. The first two evidence columns after Joint are disjoint. Their sum must equal Joint. Decomposition SHA-256 b88e264724df2b8c03df3c8e3df332b09b4d39f1dcbbe1c7290b1ef455a3bf57.

### q9_cvc_acl_v5 minus q9_outcome_acl_v2

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 57.20 | 56.14 | -1.06 [-4.10, +2.16] |
| Derm7pt | mal_sens | 395 | 395 | 60.40 | 56.44 | -3.96 [-9.90, +0.99] |
| Derm7pt | acc | 395 | 395 | 74.94 | 73.92 | -1.01 [-3.04, +1.01] |
| Derm7pt | macro_f1 | 395 | 395 | 55.76 | 55.59 | -0.16 [-3.63, +3.89] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 61.98 | 54.82 | -7.15 [-10.08, -4.46] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 89.21 | 94.87 | +5.66 [+4.59, +6.79] |
| SkinCon | pos_f1 | 31008 | 644 | 62.85 | 63.40 | +0.56 [+0.05, +1.04] |
| SkinCon | neg_spec | 31008 | 644 | 94.42 | 94.66 | +0.24 [+0.14, +0.34] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 65.59 | 65.95 | +0.36 [-0.16, +0.85] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.58 | 93.80 | +0.22 [+0.10, +0.34] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 28.28 | 29.89 | +1.61 [-0.83, +4.04] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.44 | 97.77 | +0.33 [+0.14, +0.52] |
| DDI | acc | 656 | 656 | 61.74 | 63.57 | +1.83 [-0.76, +4.42] |
| DDI | bacc | 656 | 656 | 64.85 | 65.33 | +0.48 [-2.48, +3.42] |
| DDI | mal_sens | 656 | 656 | 71.35 | 69.01 | -2.34 [-7.50, +2.69] |
| DDI-V-VI | acc | 207 | 207 | 59.42 | 63.29 | +3.86 [-0.97, +8.70] |
| DDI-V-VI | bacc | 207 | 207 | 59.04 | 60.83 | +1.79 [-4.24, +7.96] |
| DDI-V-VI | mal_sens | 207 | 207 | 58.33 | 56.25 | -2.08 [-13.04, +8.89] |
| Fitzpatrick17k | acc | 3000 | 3000 | 77.67 | 77.93 | +0.27 [-0.73, +1.27] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 77.67 | 77.93 | +0.27 [-0.73, +1.27] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 70.20 | 69.87 | -0.33 [-1.92, +1.24] |
| MedThinkVQA | acc | 720 | 720 | 43.33 | 44.72 | +1.39 [+0.00, +2.78] |
| IU-Xray | pos_f1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 14.18 | 6.84 | -7.34 [-10.63, -4.30] |
| Free diagnosis | joint all absent | 395 | 395 | 26.84 | 46.08 | +19.24 [+15.19, +23.29] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 6.08 | 22.03 | +15.95 [+12.41, +19.49] |
| Free diagnosis | joint | 395 | 395 | 41.01 | 52.91 | +11.90 [+6.84, +16.96] |
| Free diagnosis | true present | 395 | 395 | 31.76 | 9.73 | -22.03 [-24.83, -19.26] |
| Free diagnosis | false present | 395 | 395 | 4.84 | 1.50 | -3.34 [-4.17, -2.54] |
| Free diagnosis | supported | 395 | 395 | 33.78 | 37.03 | +3.25 [+2.21, +4.30] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 122 | 118 | 8 | 12 | 8 | 12 | 0 | 0 | -2.34 [-7.60, +2.92] |
| I-II | 49 | 37 | 36 | 1 | 2 | 1 | 2 | 0 | 0 | -2.04 [-10.20, +4.08] |
| III-IV | 74 | 57 | 55 | 4 | 6 | 4 | 6 | 0 | 0 | -2.70 [-10.81, +5.41] |
| I-IV | 123 | 94 | 91 | 5 | 8 | 5 | 8 | 0 | 0 | -2.44 [-8.13, +3.25] |
| V-VI | 48 | 28 | 27 | 3 | 4 | 3 | 4 | 0 | 0 | -2.08 [-12.50, +8.33] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by +0.36 [-11.69, +12.40] points.

### q9_cvc_acl_v5 minus q9_cvc_acl_v3

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 63.22 | 56.14 | -7.08 [-11.90, -2.88] |
| Derm7pt | mal_sens | 395 | 395 | 56.44 | 56.44 | +0.00 [-4.95, +4.95] |
| Derm7pt | acc | 395 | 395 | 75.95 | 73.92 | -2.03 [-4.05, +0.00] |
| Derm7pt | macro_f1 | 395 | 395 | 61.41 | 55.59 | -5.82 [-10.70, -1.73] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 57.31 | 54.82 | -2.49 [-4.07, -0.99] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 93.71 | 94.87 | +1.16 [+0.65, +1.73] |
| SkinCon | pos_f1 | 31008 | 644 | 62.18 | 63.40 | +1.22 [+0.70, +1.74] |
| SkinCon | neg_spec | 31008 | 644 | 94.08 | 94.66 | +0.58 [+0.47, +0.69] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 64.69 | 65.95 | +1.26 [+0.72, +1.78] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.20 | 93.80 | +0.60 [+0.47, +0.73] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 31.63 | 29.89 | -1.74 [-4.99, +1.14] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.25 | 97.77 | +0.52 [+0.35, +0.70] |
| DDI | acc | 656 | 656 | 59.76 | 63.57 | +3.81 [+1.68, +6.10] |
| DDI | bacc | 656 | 656 | 62.75 | 65.33 | +2.58 [-0.00, +5.27] |
| DDI | mal_sens | 656 | 656 | 69.01 | 69.01 | +0.00 [-4.52, +4.62] |
| DDI-V-VI | acc | 207 | 207 | 58.94 | 63.29 | +4.35 [+0.48, +8.70] |
| DDI-V-VI | bacc | 207 | 207 | 57.27 | 60.83 | +3.56 [-1.52, +8.81] |
| DDI-V-VI | mal_sens | 207 | 207 | 54.17 | 56.25 | +2.08 [-7.14, +11.54] |
| Fitzpatrick17k | acc | 3000 | 3000 | 78.93 | 77.93 | -1.00 [-1.83, -0.17] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 78.93 | 77.93 | -1.00 [-1.82, -0.17] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 72.47 | 69.87 | -2.60 [-3.90, -1.27] |
| MedThinkVQA | acc | 720 | 720 | 45.14 | 44.72 | -0.42 [-1.25, +0.42] |
| IU-Xray | pos_f1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 3.80 | 6.84 | +3.04 [+0.76, +5.32] |
| Free diagnosis | joint all absent | 395 | 395 | 44.05 | 46.08 | +2.03 [-1.77, +5.82] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 19.24 | 22.03 | +2.78 [-0.51, +6.33] |
| Free diagnosis | joint | 395 | 395 | 47.85 | 52.91 | +5.06 [+1.01, +9.11] |
| Free diagnosis | true present | 395 | 395 | 9.01 | 9.73 | +0.72 [-1.24, +2.70] |
| Free diagnosis | false present | 395 | 395 | 1.69 | 1.50 | -0.19 [-0.76, +0.38] |
| Free diagnosis | supported | 395 | 395 | 35.59 | 37.03 | +1.45 [+0.72, +2.17] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 118 | 118 | 8 | 8 | 8 | 8 | 0 | 0 | +0.00 [-4.68, +4.68] |
| I-II | 49 | 37 | 36 | 3 | 4 | 3 | 4 | 0 | 0 | -2.04 [-12.24, +8.16] |
| III-IV | 74 | 55 | 55 | 2 | 2 | 2 | 2 | 0 | 0 | +0.00 [-5.41, +5.41] |
| I-IV | 123 | 92 | 91 | 5 | 6 | 5 | 6 | 0 | 0 | -0.81 [-6.50, +4.07] |
| V-VI | 48 | 26 | 27 | 3 | 2 | 3 | 2 | 0 | 0 | +2.08 [-6.25, +10.42] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by +2.90 [-7.52, +13.67] points.

### q9_cvc_acl_v5 minus q9_cvc_acl_v4

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 60.73 | 56.14 | -4.59 [-7.98, -1.05] |
| Derm7pt | mal_sens | 395 | 395 | 62.38 | 56.44 | -5.94 [-10.89, -1.98] |
| Derm7pt | acc | 395 | 395 | 76.20 | 73.92 | -2.28 [-4.56, +0.00] |
| Derm7pt | macro_f1 | 395 | 395 | 58.18 | 55.59 | -2.59 [-6.43, +1.45] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 57.75 | 54.82 | -2.93 [-4.67, -1.28] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 93.42 | 94.87 | +1.45 [+0.95, +2.01] |
| SkinCon | pos_f1 | 31008 | 644 | 62.85 | 63.40 | +0.55 [+0.08, +1.02] |
| SkinCon | neg_spec | 31008 | 644 | 94.36 | 94.66 | +0.30 [+0.21, +0.39] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 65.56 | 65.95 | +0.39 [-0.09, +0.88] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.52 | 93.80 | +0.28 [+0.18, +0.39] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 29.01 | 29.89 | +0.88 [-0.73, +2.21] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.41 | 97.77 | +0.37 [+0.22, +0.52] |
| DDI | acc | 656 | 656 | 63.57 | 63.57 | +0.00 [-1.83, +1.83] |
| DDI | bacc | 656 | 656 | 64.95 | 65.33 | +0.38 [-1.85, +2.64] |
| DDI | mal_sens | 656 | 656 | 67.84 | 69.01 | +1.17 [-2.82, +5.11] |
| DDI-V-VI | acc | 207 | 207 | 62.32 | 63.29 | +0.97 [-2.42, +4.35] |
| DDI-V-VI | bacc | 207 | 207 | 58.02 | 60.83 | +2.81 [-1.85, +7.90] |
| DDI-V-VI | mal_sens | 207 | 207 | 50.00 | 56.25 | +6.25 [-2.22, +15.69] |
| Fitzpatrick17k | acc | 3000 | 3000 | 78.27 | 77.93 | -0.33 [-0.93, +0.23] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 78.27 | 77.93 | -0.33 [-0.93, +0.24] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 70.40 | 69.87 | -0.53 [-1.43, +0.34] |
| MedThinkVQA | acc | 720 | 720 | 45.14 | 44.72 | -0.42 [-1.39, +0.56] |
| IU-Xray | pos_f1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 7.85 | 6.84 | -1.01 [-2.53, +0.51] |
| Free diagnosis | joint all absent | 395 | 395 | 47.34 | 46.08 | -1.27 [-3.04, +0.51] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 21.77 | 22.03 | +0.25 [-0.76, +1.27] |
| Free diagnosis | joint | 395 | 395 | 55.19 | 52.91 | -2.28 [-4.56, +0.00] |
| Free diagnosis | true present | 395 | 395 | 10.01 | 9.73 | -0.29 [-0.99, +0.42] |
| Free diagnosis | false present | 395 | 395 | 1.65 | 1.50 | -0.15 [-0.44, +0.14] |
| Free diagnosis | supported | 395 | 395 | 37.00 | 37.03 | +0.04 [-0.22, +0.33] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 116 | 118 | 7 | 5 | 7 | 5 | 0 | 0 | +1.17 [-2.92, +5.26] |
| I-II | 49 | 36 | 36 | 2 | 2 | 2 | 2 | 0 | 0 | +0.00 [-8.16, +8.16] |
| III-IV | 74 | 56 | 55 | 1 | 2 | 1 | 2 | 0 | 0 | -1.35 [-6.76, +2.70] |
| I-IV | 123 | 92 | 91 | 3 | 4 | 3 | 4 | 0 | 0 | -0.81 [-4.88, +3.25] |
| V-VI | 48 | 24 | 27 | 4 | 1 | 4 | 1 | 0 | 0 | +6.25 [-2.08, +14.58] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by +7.06 [-2.44, +17.48] points.

### q9_cvc_acl_v5 minus q9_valor_acl_v2

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 63.82 | 56.14 | -7.67 [-13.46, -2.28] |
| Derm7pt | mal_sens | 395 | 395 | 63.37 | 56.44 | -6.93 [-12.87, -1.98] |
| Derm7pt | acc | 395 | 395 | 74.43 | 73.92 | -0.51 [-3.29, +2.28] |
| Derm7pt | macro_f1 | 395 | 395 | 59.76 | 55.59 | -4.16 [-9.52, +0.93] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 62.81 | 54.82 | -7.98 [-11.00, -5.16] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 90.80 | 94.87 | +4.07 [+3.11, +5.08] |
| SkinCon | pos_f1 | 31008 | 644 | 62.89 | 63.40 | +0.51 [-0.02, +1.01] |
| SkinCon | neg_spec | 31008 | 644 | 94.42 | 94.66 | +0.23 [+0.12, +0.35] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 65.46 | 65.95 | +0.49 [-0.05, +1.01] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.55 | 93.80 | +0.25 [+0.12, +0.38] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 29.92 | 29.89 | -0.03 [-2.04, +1.92] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.60 | 97.77 | +0.17 [+0.00, +0.36] |
| DDI | acc | 656 | 656 | 63.87 | 63.57 | -0.30 [-3.51, +2.90] |
| DDI | bacc | 656 | 656 | 64.40 | 65.33 | +0.93 [-2.77, +4.66] |
| DDI | mal_sens | 656 | 656 | 65.50 | 69.01 | +3.51 [-2.99, +10.12] |
| DDI-V-VI | acc | 207 | 207 | 58.45 | 63.29 | +4.83 [-1.45, +11.59] |
| DDI-V-VI | bacc | 207 | 207 | 53.32 | 60.83 | +7.51 [-1.24, +16.28] |
| DDI-V-VI | mal_sens | 207 | 207 | 43.75 | 56.25 | +12.50 [-3.77, +28.57] |
| Fitzpatrick17k | acc | 3000 | 3000 | 76.13 | 77.93 | +1.80 [+0.63, +2.97] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 76.13 | 77.93 | +1.80 [+0.63, +2.96] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 66.53 | 69.87 | +3.33 [+1.47, +5.17] |
| MedThinkVQA | acc | 720 | 720 | 44.31 | 44.72 | +0.42 [-0.97, +1.81] |
| IU-Xray | pos_f1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 0.00 | 6.84 | +6.84 [+4.56, +9.37] |
| Free diagnosis | joint all absent | 395 | 395 | 0.00 | 46.08 | +46.08 [+42.28, +49.87] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 0.00 | 22.03 | +22.03 [+18.23, +25.82] |
| Free diagnosis | joint | 395 | 395 | 0.00 | 52.91 | +52.91 [+48.61, +57.22] |
| Free diagnosis | true present | 395 | 395 | 30.76 | 9.73 | -21.03 [-24.27, -17.72] |
| Free diagnosis | false present | 395 | 395 | 18.78 | 1.50 | -17.28 [-18.76, -15.73] |
| Free diagnosis | supported | 395 | 395 | 14.43 | 37.03 | +22.60 [+21.30, +23.87] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 112 | 118 | 19 | 13 | 19 | 13 | 0 | 0 | +3.51 [-2.92, +9.94] |
| I-II | 49 | 34 | 36 | 3 | 1 | 3 | 1 | 0 | 0 | +4.08 [-4.08, +12.24] |
| III-IV | 74 | 57 | 55 | 5 | 7 | 5 | 7 | 0 | 0 | -2.70 [-12.16, +6.76] |
| I-IV | 123 | 91 | 91 | 8 | 8 | 8 | 8 | 0 | 0 | +0.00 [-6.50, +6.50] |
| V-VI | 48 | 21 | 27 | 11 | 5 | 11 | 5 | 0 | 0 | +12.50 [-4.17, +27.08] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by +12.50 [-4.98, +29.42] points.

All 39,151 question IDs and prompt hashes matched within the backbone. Every invalid primary response remains a failure. The paired 10,000-replicate percentile intervals use seed 2027 and the same units as TASK-004. Derm7pt diagnosis and free traces resample cases within diagnostic classes. The checklist clusters criteria by case. SkinCon groups by image content, Fitzpatrick17k by the recorded group and IU-Xray by study. The detailed DDI analysis holds tone and class counts fixed. The primary DDI intervals resample the original cases. Descriptive intervals do not adjust for multiple comparisons or training seeds. Archive digest 45805cafe7a457961f413a9d0d1e14f9206ee249323a6626a31f90732a310b21.
