# TASK-008 · Pair first answers and diagnostic evidence for q9_cvc_acl_v6

## Pair first answers and diagnostic evidence for q9_cvc_acl_v6 · 2026-12-18T05:52:06Z

The q9_cvc_acl_v6 first answer audit measured Joint 166/395 and true present 110/699. 0/395 responses repeated a concept. No repeated claim increased coverage.

| Run | Correct | Valid | Joint | True + | False + | True − | False − | Conflict | Repeated responses | Extra claims | Repeated same sign |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_outcome_acl_v2 | 296 | 395 | 162 | 222 | 100 | 712 | 151 | 0 | 0 | 0 | 0 |
| q9_occlusion_acl_v2 | 294 | 394 | 0 | 16 | 14 | 5 | 1 | 0 | 7 | 7 | 1 |
| q9_valor_acl_v2 | 294 | 395 | 0 | 215 | 388 | 184 | 3 | 0 | 0 | 0 | 0 |
| q9_cvc_acl_v3 | 300 | 395 | 189 | 63 | 35 | 921 | 165 | 0 | 0 | 0 | 0 |
| q9_cvc_acl_v4 | 301 | 395 | 218 | 70 | 34 | 953 | 128 | 0 | 0 | 0 | 0 |
| q9_cvc_acl_v5 | 292 | 395 | 209 | 68 | 31 | 956 | 130 | 0 | 0 | 0 | 0 |
| q9_cvc_acl_v6 | 295 | 395 | 166 | 110 | 89 | 829 | 129 | 0 | 0 | 0 | 0 |

Joint requires a correct diagnosis, a valid structured trace and at least three distinct supported criteria with no malformed, unknown, conflicting or contradicted criterion. Coverage counts positive checklist entries across all cases. A trace may repeat a correct concept without contributing a second distinct criterion. The repeated-response column ignores polarity, normalizes Unicode and collapses whitespace. The final column uses the original signed counting rule. These measures concern the consistency of generated answers and evidence. Clinical safety was not assessed.

### Decomposition of Joint and positive evidence

| Run | Joint | With true positive | Absence only | Absence only despite positive findings | True positives in trace | Direct true positives | Shared positives |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_outcome_acl_v2 | 162 | 56 | 106 | 24 | 222 | 414 | 211 |
| q9_occlusion_acl_v2 | 0 | 0 | 0 | 0 | 16 | 514 | 15 |
| q9_valor_acl_v2 | 0 | 0 | 0 | 0 | 215 | 407 | 117 |
| q9_cvc_acl_v3 | 189 | 15 | 174 | 76 | 63 | 333 | 57 |
| q9_cvc_acl_v4 | 218 | 31 | 187 | 86 | 70 | 339 | 67 |
| q9_cvc_acl_v5 | 209 | 27 | 182 | 87 | 68 | 304 | 64 |
| q9_cvc_acl_v6 | 166 | 40 | 126 | 42 | 110 | 368 | 102 |

Joint counts use 395 diagnosis cases. Direct and traced positives use 699 annotated positive criteria. The first two evidence columns after Joint are disjoint. Their sum must equal Joint. Decomposition SHA-256 acf58a835446636e039a1efbad32ba62431698777fd20f11a3a960247ce12054.

### q9_cvc_acl_v6 minus q9_outcome_acl_v2

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 57.20 | 57.99 | +0.79 [-2.63, +3.83] |
| Derm7pt | mal_sens | 395 | 395 | 60.40 | 60.40 | +0.00 [-4.95, +4.95] |
| Derm7pt | acc | 395 | 395 | 74.94 | 74.68 | -0.25 [-2.28, +1.77] |
| Derm7pt | macro_f1 | 395 | 395 | 55.76 | 56.05 | +0.30 [-2.57, +3.03] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 61.98 | 58.88 | -3.10 [-5.60, -0.71] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 89.21 | 91.14 | +1.94 [+0.88, +3.00] |
| SkinCon | pos_f1 | 31008 | 644 | 62.85 | 62.76 | -0.09 [-0.65, +0.48] |
| SkinCon | neg_spec | 31008 | 644 | 94.42 | 94.49 | +0.07 [-0.04, +0.19] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 65.59 | 65.68 | +0.08 [-0.48, +0.66] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.58 | 93.74 | +0.16 [+0.03, +0.30] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 28.28 | 28.01 | -0.27 [-2.92, +2.38] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.44 | 97.18 | -0.25 [-0.48, -0.05] |
| DDI | acc | 656 | 656 | 61.74 | 65.09 | +3.35 [+0.76, +5.95] |
| DDI | bacc | 656 | 656 | 64.85 | 66.36 | +1.51 [-1.48, +4.39] |
| DDI | mal_sens | 656 | 656 | 71.35 | 69.01 | -2.34 [-7.55, +2.79] |
| DDI-V-VI | acc | 207 | 207 | 59.42 | 62.80 | +3.38 [-1.45, +8.21] |
| DDI-V-VI | bacc | 207 | 207 | 59.04 | 58.33 | -0.71 [-6.97, +5.46] |
| DDI-V-VI | mal_sens | 207 | 207 | 58.33 | 50.00 | -8.33 [-20.00, +2.50] |
| Fitzpatrick17k | acc | 3000 | 3000 | 77.67 | 78.47 | +0.80 [-0.23, +1.80] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 77.67 | 78.47 | +0.80 [-0.22, +1.80] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 70.20 | 70.33 | +0.13 [-1.46, +1.72] |
| MedThinkVQA | acc | 720 | 720 | 43.33 | 44.44 | +1.11 [-0.28, +2.50] |
| IU-Xray | pos_f1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 14.18 | 10.13 | -4.05 [-7.59, -0.51] |
| Free diagnosis | joint all absent | 395 | 395 | 26.84 | 31.90 | +5.06 [+1.27, +8.86] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 6.08 | 10.63 | +4.56 [+1.27, +7.85] |
| Free diagnosis | joint | 395 | 395 | 41.01 | 42.03 | +1.01 [-4.05, +6.08] |
| Free diagnosis | true present | 395 | 395 | 31.76 | 15.74 | -16.02 [-19.27, -12.80] |
| Free diagnosis | false present | 395 | 395 | 4.84 | 4.31 | -0.53 [-1.41, +0.34] |
| Free diagnosis | supported | 395 | 395 | 33.78 | 33.96 | +0.18 [-0.87, +1.27] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 122 | 118 | 8 | 12 | 8 | 12 | 0 | 0 | -2.34 [-7.60, +2.92] |
| I-II | 49 | 37 | 38 | 2 | 1 | 2 | 1 | 0 | 0 | +2.04 [-4.08, +10.20] |
| III-IV | 74 | 57 | 56 | 4 | 5 | 4 | 5 | 0 | 0 | -1.35 [-9.46, +6.76] |
| I-IV | 123 | 94 | 94 | 6 | 6 | 6 | 6 | 0 | 0 | +0.00 [-5.69, +5.69] |
| V-VI | 48 | 28 | 24 | 2 | 6 | 2 | 6 | 0 | 0 | -8.33 [-20.83, +2.08] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -8.33 [-21.19, +3.81] points.

### q9_cvc_acl_v6 minus q9_occlusion_acl_v2

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 58.30 | 57.99 | -0.31 [-6.71, +6.00] |
| Derm7pt | mal_sens | 395 | 395 | 63.37 | 60.40 | -2.97 [-7.92, +1.98] |
| Derm7pt | acc | 395 | 395 | 74.43 | 74.68 | +0.25 [-2.03, +2.78] |
| Derm7pt | macro_f1 | 395 | 395 | 57.49 | 56.05 | -1.44 [-6.99, +3.67] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 64.94 | 58.88 | -6.06 [-9.23, -3.06] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 82.09 | 91.14 | +9.05 [+7.58, +10.53] |
| SkinCon | pos_f1 | 31008 | 644 | 57.85 | 62.76 | +4.91 [+4.10, +5.74] |
| SkinCon | neg_spec | 31008 | 644 | 92.08 | 94.49 | +2.41 [+2.23, +2.60] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 60.83 | 65.68 | +4.84 [+4.05, +5.66] |
| SkinCon_seen | neg_spec | 24548 | 644 | 91.23 | 93.74 | +2.51 [+2.31, +2.73] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 28.37 | 28.01 | -0.36 [-4.01, +3.12] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 95.15 | 97.18 | +2.04 [+1.67, +2.42] |
| DDI | acc | 656 | 656 | 62.20 | 65.09 | +2.90 [+0.30, +5.64] |
| DDI | bacc | 656 | 656 | 63.26 | 66.36 | +3.09 [+0.03, +6.20] |
| DDI | mal_sens | 656 | 656 | 65.50 | 69.01 | +3.51 [-1.75, +8.84] |
| DDI-V-VI | acc | 207 | 207 | 60.39 | 62.80 | +2.42 [-2.90, +7.73] |
| DDI-V-VI | bacc | 207 | 207 | 56.03 | 58.33 | +2.30 [-4.45, +9.14] |
| DDI-V-VI | mal_sens | 207 | 207 | 47.92 | 50.00 | +2.08 [-10.20, +14.58] |
| Fitzpatrick17k | acc | 3000 | 3000 | 76.70 | 78.47 | +1.77 [+0.63, +2.87] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 76.70 | 78.47 | +1.77 [+0.63, +2.88] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 68.07 | 70.33 | +2.27 [+0.47, +4.02] |
| MedThinkVQA | acc | 720 | 720 | 44.03 | 44.44 | +0.42 [-0.83, +1.67] |
| IU-Xray | pos_f1 | 607 | 338 | 87.23 | 86.02 | -1.21 [-4.25, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 0.00 | 10.13 | +10.13 [+7.34, +12.91] |
| Free diagnosis | joint all absent | 395 | 395 | 0.00 | 31.90 | +31.90 [+27.85, +35.95] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 0.00 | 10.63 | +10.63 [+7.85, +13.67] |
| Free diagnosis | joint | 395 | 395 | 0.00 | 42.03 | +42.03 [+37.47, +46.58] |
| Free diagnosis | true present | 395 | 395 | 2.29 | 15.74 | +13.45 [+11.13, +15.88] |
| Free diagnosis | false present | 395 | 395 | 0.68 | 4.31 | +3.63 [+2.84, +4.46] |
| Free diagnosis | supported | 395 | 395 | 0.76 | 33.96 | +33.20 [+32.26, +34.14] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 112 | 118 | 14 | 8 | 14 | 8 | 0 | 0 | +3.51 [-1.75, +8.77] |
| I-II | 49 | 34 | 38 | 4 | 0 | 4 | 0 | 0 | 0 | +8.16 [+2.04, +16.33] |
| III-IV | 74 | 55 | 56 | 5 | 4 | 5 | 4 | 0 | 0 | +1.35 [-6.76, +9.46] |
| I-IV | 123 | 89 | 94 | 9 | 4 | 9 | 4 | 0 | 0 | +4.07 [-1.63, +9.76] |
| V-VI | 48 | 23 | 24 | 5 | 4 | 5 | 4 | 0 | 0 | +2.08 [-10.42, +14.58] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -1.98 [-15.29, +10.98] points.

### q9_cvc_acl_v6 minus q9_valor_acl_v2

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 63.82 | 57.99 | -5.82 [-11.06, -1.13] |
| Derm7pt | mal_sens | 395 | 395 | 63.37 | 60.40 | -2.97 [-7.92, +1.98] |
| Derm7pt | acc | 395 | 395 | 74.43 | 74.68 | +0.25 [-2.03, +2.53] |
| Derm7pt | macro_f1 | 395 | 395 | 59.76 | 56.05 | -3.70 [-8.43, +0.24] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 62.81 | 58.88 | -3.93 [-6.45, -1.42] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 90.80 | 91.14 | +0.34 [-0.69, +1.36] |
| SkinCon | pos_f1 | 31008 | 644 | 62.89 | 62.76 | -0.14 [-0.66, +0.40] |
| SkinCon | neg_spec | 31008 | 644 | 94.42 | 94.49 | +0.07 [-0.04, +0.18] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 65.46 | 65.68 | +0.22 [-0.30, +0.75] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.55 | 93.74 | +0.20 [+0.07, +0.32] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 29.92 | 28.01 | -1.91 [-4.26, +0.49] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.60 | 97.18 | -0.41 [-0.64, -0.21] |
| DDI | acc | 656 | 656 | 63.87 | 65.09 | +1.22 [-1.98, +4.42] |
| DDI | bacc | 656 | 656 | 64.40 | 66.36 | +1.96 [-1.57, +5.58] |
| DDI | mal_sens | 656 | 656 | 65.50 | 69.01 | +3.51 [-2.48, +9.73] |
| DDI-V-VI | acc | 207 | 207 | 58.45 | 62.80 | +4.35 [-1.93, +11.11] |
| DDI-V-VI | bacc | 207 | 207 | 53.32 | 58.33 | +5.01 [-2.47, +12.84] |
| DDI-V-VI | mal_sens | 207 | 207 | 43.75 | 50.00 | +6.25 [-7.14, +20.00] |
| Fitzpatrick17k | acc | 3000 | 3000 | 76.13 | 78.47 | +2.33 [+1.17, +3.50] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 76.13 | 78.47 | +2.33 [+1.16, +3.48] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 66.53 | 70.33 | +3.80 [+1.93, +5.63] |
| MedThinkVQA | acc | 720 | 720 | 44.31 | 44.44 | +0.14 [-1.39, +1.67] |
| IU-Xray | pos_f1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 0.00 | 10.13 | +10.13 [+7.34, +13.16] |
| Free diagnosis | joint all absent | 395 | 395 | 0.00 | 31.90 | +31.90 [+27.85, +35.95] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 0.00 | 10.63 | +10.63 [+7.85, +13.67] |
| Free diagnosis | joint | 395 | 395 | 0.00 | 42.03 | +42.03 [+37.47, +46.58] |
| Free diagnosis | true present | 395 | 395 | 30.76 | 15.74 | -15.02 [-18.62, -11.37] |
| Free diagnosis | false present | 395 | 395 | 18.78 | 4.31 | -14.47 [-16.05, -12.87] |
| Free diagnosis | supported | 395 | 395 | 14.43 | 33.96 | +19.53 [+18.12, +20.94] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 112 | 118 | 17 | 11 | 17 | 11 | 0 | 0 | +3.51 [-2.34, +9.36] |
| I-II | 49 | 34 | 38 | 5 | 1 | 5 | 1 | 0 | 0 | +8.16 [+0.00, +18.37] |
| III-IV | 74 | 57 | 56 | 5 | 6 | 5 | 6 | 0 | 0 | -1.35 [-10.81, +6.76] |
| I-IV | 123 | 91 | 94 | 10 | 7 | 10 | 7 | 0 | 0 | +2.44 [-4.07, +8.94] |
| V-VI | 48 | 21 | 24 | 7 | 4 | 7 | 4 | 0 | 0 | +6.25 [-6.25, +18.75] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by +3.81 [-11.03, +18.75] points.

### q9_cvc_acl_v6 minus q9_cvc_acl_v3

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 63.22 | 57.99 | -5.23 [-10.36, -0.68] |
| Derm7pt | mal_sens | 395 | 395 | 56.44 | 60.40 | +3.96 [+0.99, +7.92] |
| Derm7pt | acc | 395 | 395 | 75.95 | 74.68 | -1.27 [-3.29, +0.76] |
| Derm7pt | macro_f1 | 395 | 395 | 61.41 | 56.05 | -5.36 [-10.54, -0.80] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 57.31 | 58.88 | +1.57 [-0.16, +3.33] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 93.71 | 91.14 | -2.57 [-3.35, -1.81] |
| SkinCon | pos_f1 | 31008 | 644 | 62.18 | 62.76 | +0.58 [+0.01, +1.16] |
| SkinCon | neg_spec | 31008 | 644 | 94.08 | 94.49 | +0.41 [+0.30, +0.53] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 64.69 | 65.68 | +0.99 [+0.40, +1.58] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.20 | 93.74 | +0.55 [+0.42, +0.68] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 31.63 | 28.01 | -3.62 [-6.47, -1.24] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.25 | 97.18 | -0.06 [-0.24, +0.10] |
| DDI | acc | 656 | 656 | 59.76 | 65.09 | +5.34 [+3.05, +7.62] |
| DDI | bacc | 656 | 656 | 62.75 | 66.36 | +3.61 [+1.33, +5.91] |
| DDI | mal_sens | 656 | 656 | 69.01 | 69.01 | +0.00 [-3.64, +3.57] |
| DDI-V-VI | acc | 207 | 207 | 58.94 | 62.80 | +3.86 [-0.48, +8.21] |
| DDI-V-VI | bacc | 207 | 207 | 57.27 | 58.33 | +1.06 [-3.10, +4.76] |
| DDI-V-VI | mal_sens | 207 | 207 | 54.17 | 50.00 | -4.17 [-10.64, +0.00] |
| Fitzpatrick17k | acc | 3000 | 3000 | 78.93 | 78.47 | -0.47 [-1.37, +0.40] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 78.93 | 78.47 | -0.47 [-1.35, +0.41] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 72.47 | 70.33 | -2.13 [-3.53, -0.79] |
| MedThinkVQA | acc | 720 | 720 | 45.14 | 44.44 | -0.69 [-1.67, +0.28] |
| IU-Xray | pos_f1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 3.80 | 10.13 | +6.33 [+3.80, +9.11] |
| Free diagnosis | joint all absent | 395 | 395 | 44.05 | 31.90 | -12.15 [-15.95, -8.61] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 19.24 | 10.63 | -8.61 [-11.90, -5.57] |
| Free diagnosis | joint | 395 | 395 | 47.85 | 42.03 | -5.82 [-9.87, -2.03] |
| Free diagnosis | true present | 395 | 395 | 9.01 | 15.74 | +6.72 [+4.49, +9.03] |
| Free diagnosis | false present | 395 | 395 | 1.69 | 4.31 | +2.61 [+1.77, +3.46] |
| Free diagnosis | supported | 395 | 395 | 35.59 | 33.96 | -1.63 [-2.42, -0.83] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 118 | 118 | 5 | 5 | 5 | 5 | 0 | 0 | +0.00 [-3.51, +3.51] |
| I-II | 49 | 37 | 38 | 2 | 1 | 2 | 1 | 0 | 0 | +2.04 [-4.08, +10.20] |
| III-IV | 74 | 55 | 56 | 3 | 2 | 3 | 2 | 0 | 0 | +1.35 [-4.05, +6.76] |
| I-IV | 123 | 92 | 94 | 5 | 3 | 5 | 3 | 0 | 0 | +1.63 [-2.44, +6.50] |
| V-VI | 48 | 26 | 24 | 0 | 2 | 0 | 2 | 0 | 0 | -4.17 [-10.42, +0.00] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -5.79 [-13.57, +0.81] points.

### q9_cvc_acl_v6 minus q9_cvc_acl_v4

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 60.73 | 57.99 | -2.74 [-6.19, +0.04] |
| Derm7pt | mal_sens | 395 | 395 | 62.38 | 60.40 | -1.98 [-4.95, +0.00] |
| Derm7pt | acc | 395 | 395 | 76.20 | 74.68 | -1.52 [-3.29, +0.25] |
| Derm7pt | macro_f1 | 395 | 395 | 58.18 | 56.05 | -2.13 [-4.94, +0.21] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 57.75 | 58.88 | +1.13 [-0.50, +2.81] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 93.42 | 91.14 | -2.27 [-3.06, -1.53] |
| SkinCon | pos_f1 | 31008 | 644 | 62.85 | 62.76 | -0.09 [-0.63, +0.46] |
| SkinCon | neg_spec | 31008 | 644 | 94.36 | 94.49 | +0.13 [+0.02, +0.24] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 65.56 | 65.68 | +0.12 [-0.45, +0.71] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.52 | 93.74 | +0.23 [+0.10, +0.36] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 29.01 | 28.01 | -1.00 [-2.41, +0.38] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.41 | 97.18 | -0.22 [-0.38, -0.06] |
| DDI | acc | 656 | 656 | 63.57 | 65.09 | +1.52 [-0.30, +3.35] |
| DDI | bacc | 656 | 656 | 64.95 | 66.36 | +1.41 [-0.38, +3.27] |
| DDI | mal_sens | 656 | 656 | 67.84 | 69.01 | +1.17 [-1.72, +4.02] |
| DDI-V-VI | acc | 207 | 207 | 62.32 | 62.80 | +0.48 [-2.90, +4.35] |
| DDI-V-VI | bacc | 207 | 207 | 58.02 | 58.33 | +0.31 [-3.34, +4.07] |
| DDI-V-VI | mal_sens | 207 | 207 | 50.00 | 50.00 | +0.00 [-6.12, +6.12] |
| Fitzpatrick17k | acc | 3000 | 3000 | 78.27 | 78.47 | +0.20 [-0.53, +0.93] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 78.27 | 78.47 | +0.20 [-0.53, +0.93] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 70.40 | 70.33 | -0.07 [-1.13, +1.02] |
| MedThinkVQA | acc | 720 | 720 | 45.14 | 44.44 | -0.69 [-1.94, +0.56] |
| IU-Xray | pos_f1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 7.85 | 10.13 | +2.28 [+0.25, +4.56] |
| Free diagnosis | joint all absent | 395 | 395 | 47.34 | 31.90 | -15.44 [-18.99, -11.90] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 21.77 | 10.63 | -11.14 [-14.43, -8.10] |
| Free diagnosis | joint | 395 | 395 | 55.19 | 42.03 | -13.16 [-17.22, -8.86] |
| Free diagnosis | true present | 395 | 395 | 10.01 | 15.74 | +5.72 [+3.98, +7.57] |
| Free diagnosis | false present | 395 | 395 | 1.65 | 4.31 | +2.66 [+1.95, +3.40] |
| Free diagnosis | supported | 395 | 395 | 37.00 | 33.96 | -3.04 [-3.87, -2.21] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 116 | 118 | 4 | 2 | 4 | 2 | 0 | 0 | +1.17 [-1.75, +4.09] |
| I-II | 49 | 36 | 38 | 2 | 0 | 2 | 0 | 0 | 0 | +4.08 [+0.00, +10.20] |
| III-IV | 74 | 56 | 56 | 1 | 1 | 1 | 1 | 0 | 0 | +0.00 [-4.05, +4.05] |
| I-IV | 123 | 92 | 94 | 3 | 1 | 3 | 1 | 0 | 0 | +1.63 [-1.63, +4.88] |
| V-VI | 48 | 24 | 24 | 1 | 1 | 1 | 1 | 0 | 0 | +0.00 [-6.25, +6.25] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -1.63 [-8.23, +4.98] points.

### q9_cvc_acl_v6 minus q9_cvc_acl_v5

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 56.14 | 57.99 | +1.85 [-2.70, +5.97] |
| Derm7pt | mal_sens | 395 | 395 | 56.44 | 60.40 | +3.96 [-0.99, +9.90] |
| Derm7pt | acc | 395 | 395 | 73.92 | 74.68 | +0.76 [-1.77, +3.29] |
| Derm7pt | macro_f1 | 395 | 395 | 55.59 | 56.05 | +0.46 [-4.06, +4.52] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 54.82 | 58.88 | +4.06 [+2.01, +6.13] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 94.87 | 91.14 | -3.73 [-4.68, -2.86] |
| SkinCon | pos_f1 | 31008 | 644 | 63.40 | 62.76 | -0.64 [-1.24, -0.04] |
| SkinCon | neg_spec | 31008 | 644 | 94.66 | 94.49 | -0.17 [-0.29, -0.05] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 65.95 | 65.68 | -0.27 [-0.89, +0.35] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.80 | 93.74 | -0.05 [-0.19, +0.09] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 29.89 | 28.01 | -1.88 [-3.86, +0.19] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.77 | 97.18 | -0.59 [-0.80, -0.40] |
| DDI | acc | 656 | 656 | 63.57 | 65.09 | +1.52 [-0.46, +3.66] |
| DDI | bacc | 656 | 656 | 65.33 | 66.36 | +1.03 [-1.27, +3.34] |
| DDI | mal_sens | 656 | 656 | 69.01 | 69.01 | +0.00 [-4.09, +3.91] |
| DDI-V-VI | acc | 207 | 207 | 63.29 | 62.80 | -0.48 [-4.83, +3.86] |
| DDI-V-VI | bacc | 207 | 207 | 60.83 | 58.33 | -2.50 [-7.92, +2.57] |
| DDI-V-VI | mal_sens | 207 | 207 | 56.25 | 50.00 | -6.25 [-15.91, +2.27] |
| Fitzpatrick17k | acc | 3000 | 3000 | 77.93 | 78.47 | +0.53 [-0.20, +1.27] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 77.93 | 78.47 | +0.53 [-0.21, +1.27] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 69.87 | 70.33 | +0.47 [-0.66, +1.61] |
| MedThinkVQA | acc | 720 | 720 | 44.72 | 44.44 | -0.28 [-1.39, +0.83] |
| IU-Xray | pos_f1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 6.84 | 10.13 | +3.29 [+1.01, +5.57] |
| Free diagnosis | joint all absent | 395 | 395 | 46.08 | 31.90 | -14.18 [-17.97, -10.38] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 22.03 | 10.63 | -11.39 [-14.68, -8.35] |
| Free diagnosis | joint | 395 | 395 | 52.91 | 42.03 | -10.89 [-15.20, -6.33] |
| Free diagnosis | true present | 395 | 395 | 9.73 | 15.74 | +6.01 [+4.28, +7.83] |
| Free diagnosis | false present | 395 | 395 | 1.50 | 4.31 | +2.81 [+2.08, +3.55] |
| Free diagnosis | supported | 395 | 395 | 37.03 | 33.96 | -3.07 [-3.91, -2.24] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 118 | 118 | 6 | 6 | 6 | 6 | 0 | 0 | +0.00 [-4.09, +4.09] |
| I-II | 49 | 36 | 38 | 3 | 1 | 3 | 1 | 0 | 0 | +4.08 [-4.08, +12.24] |
| III-IV | 74 | 55 | 56 | 2 | 1 | 2 | 1 | 0 | 0 | +1.35 [-2.70, +6.76] |
| I-IV | 123 | 91 | 94 | 5 | 2 | 5 | 2 | 0 | 0 | +2.44 [-1.63, +6.50] |
| V-VI | 48 | 27 | 24 | 1 | 4 | 1 | 4 | 0 | 0 | -6.25 [-16.67, +2.08] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -8.69 [-19.11, +0.81] points.

All 39,151 question IDs and prompt hashes matched within the backbone. Every invalid primary response remains a failure. The paired 10,000-replicate percentile intervals use seed 2027 and the same units as TASK-004. Derm7pt diagnosis and free traces resample cases within diagnostic classes. The checklist clusters criteria by case. SkinCon groups by image content, Fitzpatrick17k by the recorded group and IU-Xray by study. The detailed DDI analysis holds tone and class counts fixed. The primary DDI intervals resample the original cases. Descriptive intervals do not adjust for multiple comparisons or training seeds. Archive digest 29c9626a668c9cec5598bb6b89e4c55e55da0490839ae230a8ba94a97a830a3d.
