# TASK-005 · Pair first answers and diagnostic evidence for q9_cvc_acl_v4

## Pair first answers and diagnostic evidence for q9_cvc_acl_v4 · 2026-12-17T06:07:40Z

The q9_cvc_acl_v4 first answer audit measured Joint 218/395 and true present 70/699. 0/395 responses repeated a concept. No repeated claim increased coverage.

| Run | Correct | Valid | Joint | True + | False + | True − | False − | Conflict | Repeated responses | Extra claims | Repeated same sign |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_outcome_acl_v2 | 296 | 395 | 162 | 222 | 100 | 712 | 151 | 0 | 0 | 0 | 0 |
| q9_cvc_acl_v3 | 300 | 395 | 189 | 63 | 35 | 921 | 165 | 0 | 0 | 0 | 0 |
| q9_cvc_acl_v4 | 301 | 395 | 218 | 70 | 34 | 953 | 128 | 0 | 0 | 0 | 0 |

Joint requires a correct diagnosis, a valid structured trace and at least three distinct supported criteria with no malformed, unknown, conflicting or contradicted criterion. Coverage counts positive checklist entries across all cases. A trace may repeat a correct concept without contributing a second distinct criterion. The repeated-response column ignores polarity, normalizes Unicode and collapses whitespace. The final column uses the original signed counting rule. These are joint answer and evidence checks, not measurements of clinical safety.

### q9_cvc_acl_v4 minus q9_outcome_acl_v2

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 57.20 | 60.73 | +3.53 [+0.74, +6.41] |
| Derm7pt | mal_sens | 395 | 395 | 60.40 | 62.38 | +1.98 [-1.98, +5.94] |
| Derm7pt | acc | 395 | 395 | 74.94 | 76.20 | +1.27 [-0.76, +3.29] |
| Derm7pt | macro_f1 | 395 | 395 | 55.76 | 58.18 | +2.43 [-0.06, +5.12] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 61.98 | 57.75 | -4.22 [-6.70, -1.97] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 89.21 | 93.42 | +4.21 [+3.21, +5.24] |
| SkinCon | pos_f1 | 31008 | 644 | 62.85 | 62.85 | +0.01 [-0.44, +0.44] |
| SkinCon | neg_spec | 31008 | 644 | 94.42 | 94.36 | -0.06 [-0.15, +0.03] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 65.59 | 65.56 | -0.04 [-0.47, +0.41] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.58 | 93.52 | -0.07 [-0.17, +0.04] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 28.28 | 29.01 | +0.73 [-1.57, +3.11] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.44 | 97.41 | -0.03 [-0.22, +0.16] |
| DDI | acc | 656 | 656 | 61.74 | 63.57 | +1.83 [-0.91, +4.57] |
| DDI | bacc | 656 | 656 | 64.85 | 64.95 | +0.10 [-2.86, +2.98] |
| DDI | mal_sens | 656 | 656 | 71.35 | 67.84 | -3.51 [-8.33, +1.20] |
| DDI-V-VI | acc | 207 | 207 | 59.42 | 62.32 | +2.90 [-1.93, +7.73] |
| DDI-V-VI | bacc | 207 | 207 | 59.04 | 58.02 | -1.02 [-7.41, +5.19] |
| DDI-V-VI | mal_sens | 207 | 207 | 58.33 | 50.00 | -8.33 [-20.00, +2.50] |
| Fitzpatrick17k | acc | 3000 | 3000 | 77.67 | 78.27 | +0.60 [-0.40, +1.60] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 77.67 | 78.27 | +0.60 [-0.40, +1.60] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 70.20 | 70.40 | +0.20 [-1.43, +1.81] |
| MedThinkVQA | acc | 720 | 720 | 43.33 | 45.14 | +1.81 [+0.14, +3.47] |
| IU-Xray | pos_f1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint | 395 | 395 | 41.01 | 55.19 | +14.18 [+9.11, +19.24] |
| Free diagnosis | true present | 395 | 395 | 31.76 | 10.01 | -21.75 [-24.58, -19.01] |
| Free diagnosis | false present | 395 | 395 | 4.84 | 1.65 | -3.19 [-3.99, -2.41] |
| Free diagnosis | supported | 395 | 395 | 33.78 | 37.00 | +3.22 [+2.21, +4.27] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 122 | 116 | 6 | 12 | 6 | 12 | 0 | 0 | -3.51 [-8.19, +1.17] |
| I-II | 49 | 37 | 36 | 1 | 2 | 1 | 2 | 0 | 0 | -2.04 [-10.20, +4.08] |
| III-IV | 74 | 57 | 56 | 3 | 4 | 3 | 4 | 0 | 0 | -1.35 [-8.11, +5.41] |
| I-IV | 123 | 94 | 92 | 4 | 6 | 4 | 6 | 0 | 0 | -1.63 [-6.50, +3.25] |
| V-VI | 48 | 28 | 24 | 2 | 6 | 2 | 6 | 0 | 0 | -8.33 [-20.83, +2.08] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -6.71 [-19.56, +5.34] points.

### q9_cvc_acl_v4 minus q9_cvc_acl_v3

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 63.22 | 60.73 | -2.49 [-7.35, +1.81] |
| Derm7pt | mal_sens | 395 | 395 | 56.44 | 62.38 | +5.94 [+1.98, +10.89] |
| Derm7pt | acc | 395 | 395 | 75.95 | 76.20 | +0.25 [-1.77, +2.28] |
| Derm7pt | macro_f1 | 395 | 395 | 61.41 | 58.18 | -3.23 [-8.21, +1.38] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 57.31 | 57.75 | +0.44 [-1.07, +1.92] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 93.71 | 93.42 | -0.29 [-0.82, +0.24] |
| SkinCon | pos_f1 | 31008 | 644 | 62.18 | 62.85 | +0.67 [+0.23, +1.13] |
| SkinCon | neg_spec | 31008 | 644 | 94.08 | 94.36 | +0.28 [+0.20, +0.37] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 64.69 | 65.56 | +0.86 [+0.42, +1.32] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.20 | 93.52 | +0.32 [+0.22, +0.43] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 31.63 | 29.01 | -2.62 [-5.49, -0.23] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.25 | 97.41 | +0.16 [+0.02, +0.30] |
| DDI | acc | 656 | 656 | 59.76 | 63.57 | +3.81 [+1.68, +5.95] |
| DDI | bacc | 656 | 656 | 62.75 | 64.95 | +2.20 [-0.04, +4.38] |
| DDI | mal_sens | 656 | 656 | 69.01 | 67.84 | -1.17 [-4.82, +2.40] |
| DDI-V-VI | acc | 207 | 207 | 58.94 | 62.32 | +3.38 [-0.48, +7.25] |
| DDI-V-VI | bacc | 207 | 207 | 57.27 | 58.02 | +0.75 [-3.26, +4.11] |
| DDI-V-VI | mal_sens | 207 | 207 | 54.17 | 50.00 | -4.17 [-10.87, +0.00] |
| Fitzpatrick17k | acc | 3000 | 3000 | 78.93 | 78.27 | -0.67 [-1.47, +0.13] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 78.93 | 78.27 | -0.67 [-1.48, +0.13] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 72.47 | 70.40 | -2.07 [-3.38, -0.81] |
| MedThinkVQA | acc | 720 | 720 | 45.14 | 45.14 | +0.00 [-0.97, +0.97] |
| IU-Xray | pos_f1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint | 395 | 395 | 47.85 | 55.19 | +7.34 [+3.29, +11.14] |
| Free diagnosis | true present | 395 | 395 | 9.01 | 10.01 | +1.00 [-0.90, +2.95] |
| Free diagnosis | false present | 395 | 395 | 1.69 | 1.65 | -0.05 [-0.59, +0.50] |
| Free diagnosis | supported | 395 | 395 | 35.59 | 37.00 | +1.41 [+0.65, +2.17] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 118 | 116 | 4 | 6 | 4 | 6 | 0 | 0 | -1.17 [-4.68, +2.34] |
| I-II | 49 | 37 | 36 | 1 | 2 | 1 | 2 | 0 | 0 | -2.04 [-10.20, +4.08] |
| III-IV | 74 | 55 | 56 | 3 | 2 | 3 | 2 | 0 | 0 | +1.35 [-4.05, +6.76] |
| I-IV | 123 | 92 | 92 | 4 | 4 | 4 | 4 | 0 | 0 | +0.00 [-4.07, +4.07] |
| V-VI | 48 | 26 | 24 | 0 | 2 | 0 | 2 | 0 | 0 | -4.17 [-10.42, +0.00] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -4.17 [-11.94, +2.44] points.

All 39,151 question IDs and prompt hashes matched within the backbone. Every invalid primary response remains a failure. The paired 10,000-replicate percentile intervals use seed 2027 and the same units as TASK-004. Derm7pt diagnosis and free traces resample cases within diagnostic classes. The checklist clusters criteria by case. SkinCon groups by image content, Fitzpatrick17k by the recorded group and IU-Xray by study. The detailed DDI analysis holds tone and class counts fixed. The primary DDI intervals resample the original cases. Descriptive intervals do not adjust for multiple comparisons or training seeds. Archive digest a1d1d7bc8e812ed3de33afc61f612d6cf18e38f30f4ae8f50871771fa0d9b911.

## Pair first answers and diagnostic evidence for mg4_cvc_acl_v4 · 2026-12-17T08:01:37Z

The mg4_cvc_acl_v4 first answer audit measured Joint 102/395 and true present 150/699. 1/395 responses repeated a concept. No repeated claim increased coverage.

| Run | Correct | Valid | Joint | True + | False + | True − | False − | Conflict | Repeated responses | Extra claims | Repeated same sign |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_outcome_acl_v2 | 275 | 395 | 144 | 125 | 95 | 818 | 143 | 0 | 0 | 0 | 0 |
| mg4_cvc_acl_v3 | 269 | 395 | 0 | 47 | 26 | 659 | 58 | 0 | 395 | 395 | 395 |
| mg4_cvc_acl_v4 | 277 | 395 | 102 | 150 | 61 | 742 | 88 | 0 | 1 | 1 | 1 |

Joint requires a correct diagnosis, a valid structured trace and at least three distinct supported criteria with no malformed, unknown, conflicting or contradicted criterion. Coverage counts positive checklist entries across all cases. A trace may repeat a correct concept without contributing a second distinct criterion. The repeated-response column ignores polarity, normalizes Unicode and collapses whitespace. The final column uses the original signed counting rule. These are joint answer and evidence checks, not measurements of clinical safety.

### mg4_cvc_acl_v4 minus mg4_outcome_acl_v2

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 55.62 | 59.88 | +4.26 [-1.57, +10.26] |
| Derm7pt | mal_sens | 395 | 395 | 52.48 | 57.43 | +4.95 [+0.00, +10.89] |
| Derm7pt | acc | 395 | 395 | 69.62 | 70.13 | +0.51 [-2.28, +3.29] |
| Derm7pt | macro_f1 | 395 | 395 | 54.40 | 57.24 | +2.84 [-2.81, +8.42] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 54.26 | 52.39 | -1.87 [-3.99, +0.16] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 91.19 | 92.64 | +1.45 [+0.69, +2.25] |
| SkinCon | pos_f1 | 31008 | 644 | 59.97 | 49.82 | -10.15 [-10.95, -9.36] |
| SkinCon | neg_spec | 31008 | 644 | 93.55 | 89.24 | -4.32 [-4.58, -4.06] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 62.92 | 60.23 | -2.69 [-3.26, -2.14] |
| SkinCon_seen | neg_spec | 24548 | 644 | 92.70 | 91.47 | -1.23 [-1.39, -1.07] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 25.85 | 10.61 | -15.24 [-19.20, -11.33] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 96.64 | 81.17 | -15.48 [-16.46, -14.49] |
| DDI | acc | 656 | 656 | 66.16 | 68.60 | +2.44 [-0.46, +5.34] |
| DDI | bacc | 656 | 656 | 61.97 | 64.19 | +2.22 [-1.00, +5.42] |
| DDI | mal_sens | 656 | 656 | 53.22 | 54.97 | +1.75 [-3.61, +7.23] |
| DDI-V-VI | acc | 207 | 207 | 64.25 | 67.15 | +2.90 [-1.93, +7.73] |
| DDI-V-VI | bacc | 207 | 207 | 54.91 | 55.35 | +0.43 [-5.40, +6.09] |
| DDI-V-VI | mal_sens | 207 | 207 | 37.50 | 33.33 | -4.17 [-14.63, +5.77] |
| Fitzpatrick17k | acc | 3000 | 3000 | 76.77 | 76.53 | -0.23 [-1.30, +0.80] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 76.77 | 76.53 | -0.23 [-1.28, +0.78] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 66.47 | 65.20 | -1.27 [-3.02, +0.46] |
| MedThinkVQA | acc | 720 | 720 | 44.31 | 44.44 | +0.14 [-1.94, +2.36] |
| IU-Xray | pos_f1 | 607 | 338 | 83.33 | 83.33 | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.10 | 99.10 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint | 395 | 395 | 36.46 | 25.82 | -10.63 [-16.20, -5.06] |
| Free diagnosis | true present | 395 | 395 | 17.88 | 21.46 | +3.58 [+0.15, +6.96] |
| Free diagnosis | false present | 395 | 395 | 4.60 | 2.95 | -1.65 [-2.74, -0.57] |
| Free diagnosis | supported | 395 | 395 | 34.10 | 32.26 | -1.84 [-3.00, -0.72] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 91 | 94 | 13 | 10 | 13 | 10 | 0 | 0 | +1.75 [-3.52, +7.02] |
| I-II | 49 | 24 | 27 | 6 | 3 | 6 | 3 | 0 | 0 | +6.12 [-6.12, +18.37] |
| III-IV | 74 | 49 | 51 | 5 | 3 | 5 | 3 | 0 | 0 | +2.70 [-4.05, +10.81] |
| I-IV | 123 | 73 | 78 | 11 | 6 | 11 | 6 | 0 | 0 | +4.07 [-2.44, +10.57] |
| V-VI | 48 | 18 | 16 | 2 | 4 | 2 | 4 | 0 | 0 | -4.17 [-14.58, +6.25] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -8.23 [-20.27, +3.71] points.

### mg4_cvc_acl_v4 minus mg4_cvc_acl_v3

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 60.03 | 59.88 | -0.14 [-3.96, +3.30] |
| Derm7pt | mal_sens | 395 | 395 | 51.49 | 57.43 | +5.94 [+1.98, +10.89] |
| Derm7pt | acc | 395 | 395 | 68.10 | 70.13 | +2.03 [-0.25, +4.30] |
| Derm7pt | macro_f1 | 395 | 395 | 55.39 | 57.24 | +1.85 [-2.20, +5.39] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 51.99 | 52.39 | +0.40 [-1.08, +1.89] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 92.35 | 92.64 | +0.29 [-0.34, +0.97] |
| SkinCon | pos_f1 | 31008 | 644 | 52.90 | 49.82 | -3.08 [-3.52, -2.64] |
| SkinCon | neg_spec | 31008 | 644 | 90.37 | 89.24 | -1.13 [-1.30, -0.96] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 60.19 | 60.23 | +0.04 [-0.35, +0.43] |
| SkinCon_seen | neg_spec | 24548 | 644 | 91.20 | 91.47 | +0.27 [+0.15, +0.39] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 14.57 | 10.61 | -3.97 [-5.01, -2.91] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 87.37 | 81.17 | -6.20 [-6.84, -5.57] |
| DDI | acc | 656 | 656 | 66.77 | 68.60 | +1.83 [-0.30, +3.96] |
| DDI | bacc | 656 | 656 | 63.71 | 64.19 | +0.48 [-2.21, +3.14] |
| DDI | mal_sens | 656 | 656 | 57.31 | 54.97 | -2.34 [-7.23, +2.45] |
| DDI-V-VI | acc | 207 | 207 | 66.18 | 67.15 | +0.97 [-2.42, +4.35] |
| DDI-V-VI | bacc | 207 | 207 | 56.17 | 55.35 | -0.83 [-6.25, +4.42] |
| DDI-V-VI | mal_sens | 207 | 207 | 37.50 | 33.33 | -4.17 [-14.63, +5.77] |
| Fitzpatrick17k | acc | 3000 | 3000 | 76.70 | 76.53 | -0.17 [-0.93, +0.60] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 76.70 | 76.53 | -0.17 [-0.93, +0.59] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 67.13 | 65.20 | -1.93 [-3.13, -0.75] |
| MedThinkVQA | acc | 720 | 720 | 44.72 | 44.44 | -0.28 [-1.81, +1.11] |
| IU-Xray | pos_f1 | 607 | 338 | 85.11 | 83.33 | -1.77 [-4.67, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.46 | 99.10 | -0.36 [-0.91, +0.00] |
| Free diagnosis | joint | 395 | 395 | 0.00 | 25.82 | +25.82 [+21.77, +30.13] |
| Free diagnosis | true present | 395 | 395 | 6.72 | 21.46 | +14.74 [+12.83, +16.64] |
| Free diagnosis | false present | 395 | 395 | 1.26 | 2.95 | +1.69 [+1.15, +2.28] |
| Free diagnosis | supported | 395 | 395 | 25.53 | 32.26 | +6.73 [+6.04, +7.41] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 98 | 94 | 7 | 11 | 7 | 11 | 0 | 0 | -2.34 [-7.02, +2.34] |
| I-II | 49 | 25 | 27 | 4 | 2 | 4 | 2 | 0 | 0 | +4.08 [-6.12, +14.29] |
| III-IV | 74 | 55 | 51 | 1 | 5 | 1 | 5 | 0 | 0 | -5.41 [-12.16, +0.00] |
| I-IV | 123 | 80 | 78 | 5 | 7 | 5 | 7 | 0 | 0 | -1.63 [-7.32, +3.27] |
| V-VI | 48 | 18 | 16 | 2 | 4 | 2 | 4 | 0 | 0 | -4.17 [-14.58, +6.25] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -2.54 [-14.13, +8.59] points.

All 39,151 question IDs and prompt hashes matched within the backbone. Every invalid primary response remains a failure. The paired 10,000-replicate percentile intervals use seed 2027 and the same units as TASK-004. Derm7pt diagnosis and free traces resample cases within diagnostic classes. The checklist clusters criteria by case. SkinCon groups by image content, Fitzpatrick17k by the recorded group and IU-Xray by study. The detailed DDI analysis holds tone and class counts fixed. The primary DDI intervals resample the original cases. Descriptive intervals do not adjust for multiple comparisons or training seeds. Archive digest b4527a5d868b970970795232cb7665b78209ad2bdfa2af6af312814bb4c48cf6.

## Pair first answers and diagnostic evidence for q9_outcome_acl_v4_s2028 · 2026-12-17T10:53:55Z

The q9_outcome_acl_v4_s2028 first answer audit measured Joint 156/395 and true present 207/699. 0/395 responses repeated a concept. No repeated claim increased coverage.

| Run | Correct | Valid | Joint | True + | False + | True − | False − | Conflict | Repeated responses | Extra claims | Repeated same sign |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_outcome_acl_v2 | 296 | 395 | 162 | 222 | 100 | 712 | 151 | 0 | 0 | 0 | 0 |
| q9_outcome_acl_v4_s2028 | 296 | 395 | 156 | 207 | 82 | 711 | 185 | 0 | 0 | 0 | 0 |

Joint requires a correct diagnosis, a valid structured trace and at least three distinct supported criteria with no malformed, unknown, conflicting or contradicted criterion. Coverage counts positive checklist entries across all cases. A trace may repeat a correct concept without contributing a second distinct criterion. The repeated-response column ignores polarity, normalizes Unicode and collapses whitespace. The final column uses the original signed counting rule. These are joint answer and evidence checks, not measurements of clinical safety.

### q9_outcome_acl_v4_s2028 minus q9_outcome_acl_v2

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 57.20 | 58.63 | +1.43 [-1.86, +5.32] |
| Derm7pt | mal_sens | 395 | 395 | 60.40 | 65.35 | +4.95 [+0.99, +9.90] |
| Derm7pt | acc | 395 | 395 | 74.94 | 74.94 | +0.00 [-1.77, +1.77] |
| Derm7pt | macro_f1 | 395 | 395 | 55.76 | 57.64 | +1.88 [-1.49, +5.93] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 61.98 | 61.84 | -0.13 [-1.83, +1.52] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 89.21 | 89.93 | +0.73 [-0.10, +1.54] |
| SkinCon | pos_f1 | 31008 | 644 | 62.85 | 63.08 | +0.23 [-0.24, +0.69] |
| SkinCon | neg_spec | 31008 | 644 | 94.42 | 94.42 | +0.00 [-0.10, +0.10] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 65.59 | 65.86 | +0.27 [-0.20, +0.73] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.58 | 93.65 | +0.07 [-0.04, +0.18] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 28.28 | 30.10 | +1.82 [-0.30, +4.29] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.44 | 97.18 | -0.25 [-0.44, -0.08] |
| DDI | acc | 656 | 656 | 61.74 | 58.08 | -3.66 [-5.95, -1.37] |
| DDI | bacc | 656 | 656 | 64.85 | 64.08 | -0.77 [-3.41, +1.92] |
| DDI | mal_sens | 656 | 656 | 71.35 | 76.61 | +5.26 [+0.61, +10.00] |
| DDI-V-VI | acc | 207 | 207 | 59.42 | 55.07 | -4.35 [-8.70, +0.00] |
| DDI-V-VI | bacc | 207 | 207 | 59.04 | 57.67 | -1.38 [-6.04, +3.56] |
| DDI-V-VI | mal_sens | 207 | 207 | 58.33 | 62.50 | +4.17 [-3.77, +12.82] |
| Fitzpatrick17k | acc | 3000 | 3000 | 77.67 | 77.97 | +0.30 [-0.60, +1.20] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 77.67 | 77.97 | +0.30 [-0.61, +1.18] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 70.20 | 71.73 | +1.53 [+0.13, +2.93] |
| MedThinkVQA | acc | 720 | 720 | 43.33 | 44.44 | +1.11 [+0.00, +2.22] |
| IU-Xray | pos_f1 | 607 | 338 | 86.02 | 88.42 | +2.40 [+0.00, +6.43] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint | 395 | 395 | 41.01 | 39.49 | -1.52 [-5.32, +2.28] |
| Free diagnosis | true present | 395 | 395 | 31.76 | 29.61 | -2.15 [-4.61, +0.30] |
| Free diagnosis | false present | 395 | 395 | 4.84 | 3.97 | -0.87 [-1.62, -0.14] |
| Free diagnosis | supported | 395 | 395 | 33.78 | 33.20 | -0.58 [-1.41, +0.25] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 122 | 131 | 13 | 4 | 13 | 4 | 0 | 0 | +5.26 [+0.58, +9.94] |
| I-II | 49 | 37 | 39 | 4 | 2 | 4 | 2 | 0 | 0 | +4.08 [-6.12, +14.29] |
| III-IV | 74 | 57 | 62 | 6 | 1 | 6 | 1 | 0 | 0 | +6.76 [+0.00, +13.51] |
| I-IV | 123 | 94 | 101 | 10 | 3 | 10 | 3 | 0 | 0 | +5.69 [+0.00, +11.38] |
| V-VI | 48 | 28 | 30 | 3 | 1 | 3 | 1 | 0 | 0 | +4.17 [-4.17, +12.50] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -1.52 [-11.03, +8.79] points.

All 39,151 question IDs and prompt hashes matched within the backbone. Every invalid primary response remains a failure. The paired 10,000-replicate percentile intervals use seed 2027 and the same units as TASK-004. Derm7pt diagnosis and free traces resample cases within diagnostic classes. The checklist clusters criteria by case. SkinCon groups by image content, Fitzpatrick17k by the recorded group and IU-Xray by study. The detailed DDI analysis holds tone and class counts fixed. The primary DDI intervals resample the original cases. Descriptive intervals do not adjust for multiple comparisons or training seeds. Archive digest 84e47fb2042e3b6101175102fa12309fea1616bdf80fbcd15f6677769034814c.

## Pair first answers and diagnostic evidence for q9_cvc_acl_v4_s2028 · 2026-12-17T12:47:24Z

The q9_cvc_acl_v4_s2028 first answer audit measured Joint 213/395 and true present 71/699. 0/395 responses repeated a concept. No repeated claim increased coverage.

| Run | Correct | Valid | Joint | True + | False + | True − | False − | Conflict | Repeated responses | Extra claims | Repeated same sign |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_outcome_acl_v4_s2028 | 296 | 395 | 156 | 207 | 82 | 711 | 185 | 0 | 0 | 0 | 0 |
| q9_cvc_acl_v4_s2028 | 294 | 395 | 213 | 71 | 32 | 955 | 127 | 0 | 0 | 0 | 0 |

Joint requires a correct diagnosis, a valid structured trace and at least three distinct supported criteria with no malformed, unknown, conflicting or contradicted criterion. Coverage counts positive checklist entries across all cases. A trace may repeat a correct concept without contributing a second distinct criterion. The repeated-response column ignores polarity, normalizes Unicode and collapses whitespace. The final column uses the original signed counting rule. These are joint answer and evidence checks, not measurements of clinical safety.

### q9_cvc_acl_v4_s2028 minus q9_outcome_acl_v4_s2028

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 58.63 | 55.96 | -2.66 [-7.11, +1.14] |
| Derm7pt | mal_sens | 395 | 395 | 65.35 | 61.39 | -3.96 [-7.92, -0.99] |
| Derm7pt | acc | 395 | 395 | 74.94 | 74.43 | -0.51 [-2.28, +1.27] |
| Derm7pt | macro_f1 | 395 | 395 | 57.64 | 55.03 | -2.61 [-6.98, +1.01] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 61.84 | 57.24 | -4.60 [-7.12, -2.22] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 89.93 | 94.00 | +4.07 [+3.12, +5.10] |
| SkinCon | pos_f1 | 31008 | 644 | 63.08 | 62.56 | -0.52 [-0.95, -0.06] |
| SkinCon | neg_spec | 31008 | 644 | 94.42 | 94.25 | -0.17 [-0.26, -0.07] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 65.86 | 65.29 | -0.57 [-1.02, -0.11] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.65 | 93.45 | -0.20 [-0.30, -0.09] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 30.10 | 30.29 | +0.19 [-1.87, +2.64] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.18 | 97.14 | -0.05 [-0.19, +0.10] |
| DDI | acc | 656 | 656 | 58.08 | 61.43 | +3.35 [+0.61, +6.25] |
| DDI | bacc | 656 | 656 | 64.08 | 64.26 | +0.19 [-2.72, +3.03] |
| DDI | mal_sens | 656 | 656 | 76.61 | 70.18 | -6.43 [-11.25, -1.90] |
| DDI-V-VI | acc | 207 | 207 | 55.07 | 60.39 | +5.31 [+0.00, +11.11] |
| DDI-V-VI | bacc | 207 | 207 | 57.67 | 56.03 | -1.63 [-8.22, +4.80] |
| DDI-V-VI | mal_sens | 207 | 207 | 62.50 | 47.92 | -14.58 [-26.53, -3.85] |
| Fitzpatrick17k | acc | 3000 | 3000 | 77.97 | 78.57 | +0.60 [-0.37, +1.57] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 77.97 | 78.57 | +0.60 [-0.38, +1.56] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 71.73 | 71.00 | -0.73 [-2.26, +0.74] |
| MedThinkVQA | acc | 720 | 720 | 44.44 | 45.00 | +0.56 [-0.83, +1.94] |
| IU-Xray | pos_f1 | 607 | 338 | 88.42 | 86.02 | -2.40 [-6.54, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint | 395 | 395 | 39.49 | 53.92 | +14.43 [+9.11, +19.49] |
| Free diagnosis | true present | 395 | 395 | 29.61 | 10.16 | -19.46 [-22.41, -16.64] |
| Free diagnosis | false present | 395 | 395 | 3.97 | 1.55 | -2.42 [-3.37, -1.50] |
| Free diagnosis | supported | 395 | 395 | 33.20 | 37.11 | +3.91 [+2.78, +5.03] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 131 | 120 | 3 | 14 | 3 | 14 | 0 | 0 | -6.43 [-11.11, -2.34] |
| I-II | 49 | 39 | 38 | 1 | 2 | 1 | 2 | 0 | 0 | -2.04 [-10.20, +4.08] |
| III-IV | 74 | 62 | 59 | 1 | 4 | 1 | 4 | 0 | 0 | -4.05 [-10.81, +1.35] |
| I-IV | 123 | 101 | 97 | 2 | 6 | 2 | 6 | 0 | 0 | -3.25 [-8.13, +0.81] |
| V-VI | 48 | 30 | 23 | 1 | 8 | 1 | 8 | 0 | 0 | -14.58 [-27.08, -4.17] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -11.33 [-24.09, +0.71] points.

All 39,151 question IDs and prompt hashes matched within the backbone. Every invalid primary response remains a failure. The paired 10,000-replicate percentile intervals use seed 2027 and the same units as TASK-004. Derm7pt diagnosis and free traces resample cases within diagnostic classes. The checklist clusters criteria by case. SkinCon groups by image content, Fitzpatrick17k by the recorded group and IU-Xray by study. The detailed DDI analysis holds tone and class counts fixed. The primary DDI intervals resample the original cases. Descriptive intervals do not adjust for multiple comparisons or training seeds. Archive digest 5943079271f2fa1ff2b2d4460fcbf13028efb49d17f332fc7759cf677e1bc0a6.

## Pair first answers and diagnostic evidence for q9_outcome_acl_v4_s2029 · 2026-12-17T14:15:17Z

The q9_outcome_acl_v4_s2029 first answer audit measured Joint 155/395 and true present 200/699. 0/395 responses repeated a concept. No repeated claim increased coverage.

| Run | Correct | Valid | Joint | True + | False + | True − | False − | Conflict | Repeated responses | Extra claims | Repeated same sign |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_outcome_acl_v2 | 296 | 395 | 162 | 222 | 100 | 712 | 151 | 0 | 0 | 0 | 0 |
| q9_outcome_acl_v4_s2029 | 301 | 395 | 155 | 200 | 79 | 710 | 196 | 0 | 0 | 0 | 0 |

Joint requires a correct diagnosis, a valid structured trace and at least three distinct supported criteria with no malformed, unknown, conflicting or contradicted criterion. Coverage counts positive checklist entries across all cases. A trace may repeat a correct concept without contributing a second distinct criterion. The repeated-response column ignores polarity, normalizes Unicode and collapses whitespace. The final column uses the original signed counting rule. These are joint answer and evidence checks, not measurements of clinical safety.

### q9_outcome_acl_v4_s2029 minus q9_outcome_acl_v2

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 57.20 | 58.60 | +1.40 [-2.46, +5.23] |
| Derm7pt | mal_sens | 395 | 395 | 60.40 | 63.37 | +2.97 [-0.99, +7.92] |
| Derm7pt | acc | 395 | 395 | 74.94 | 76.20 | +1.27 [-0.51, +3.29] |
| Derm7pt | macro_f1 | 395 | 395 | 55.76 | 58.22 | +2.46 [-1.35, +6.78] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 61.98 | 60.74 | -1.24 [-2.80, +0.26] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 89.21 | 89.88 | +0.68 [+0.00, +1.33] |
| SkinCon | pos_f1 | 31008 | 644 | 62.85 | 62.16 | -0.68 [-1.13, -0.24] |
| SkinCon | neg_spec | 31008 | 644 | 94.42 | 94.05 | -0.37 [-0.46, -0.27] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 65.59 | 64.97 | -0.62 [-1.07, -0.18] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.58 | 93.23 | -0.35 [-0.46, -0.24] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 28.28 | 28.91 | +0.63 [-1.38, +2.97] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.44 | 97.01 | -0.43 [-0.62, -0.24] |
| DDI | acc | 656 | 656 | 61.74 | 59.30 | -2.44 [-4.27, -0.46] |
| DDI | bacc | 656 | 656 | 64.85 | 63.58 | -1.27 [-3.56, +1.03] |
| DDI | mal_sens | 656 | 656 | 71.35 | 72.51 | +1.17 [-2.84, +5.13] |
| DDI-V-VI | acc | 207 | 207 | 59.42 | 56.04 | -3.38 [-7.25, +0.00] |
| DDI-V-VI | bacc | 207 | 207 | 59.04 | 56.11 | -2.93 [-8.06, +2.02] |
| DDI-V-VI | mal_sens | 207 | 207 | 58.33 | 56.25 | -2.08 [-11.36, +6.98] |
| Fitzpatrick17k | acc | 3000 | 3000 | 77.67 | 78.80 | +1.13 [+0.23, +2.00] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 77.67 | 78.80 | +1.13 [+0.25, +2.00] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 70.20 | 73.93 | +3.73 [+2.34, +5.13] |
| MedThinkVQA | acc | 720 | 720 | 43.33 | 42.92 | -0.42 [-1.11, +0.14] |
| IU-Xray | pos_f1 | 607 | 338 | 86.02 | 87.23 | +1.21 [+0.00, +4.37] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint | 395 | 395 | 41.01 | 39.24 | -1.77 [-5.57, +2.03] |
| Free diagnosis | true present | 395 | 395 | 31.76 | 28.61 | -3.15 [-5.64, -0.72] |
| Free diagnosis | false present | 395 | 395 | 4.84 | 3.82 | -1.02 [-1.71, -0.34] |
| Free diagnosis | supported | 395 | 395 | 33.78 | 32.91 | -0.87 [-1.66, -0.11] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 122 | 124 | 7 | 5 | 7 | 5 | 0 | 0 | +1.17 [-2.92, +5.26] |
| I-II | 49 | 37 | 38 | 2 | 1 | 2 | 1 | 0 | 0 | +2.04 [-4.08, +10.20] |
| III-IV | 74 | 57 | 59 | 3 | 1 | 3 | 1 | 0 | 0 | +2.70 [-2.70, +8.11] |
| I-IV | 123 | 94 | 97 | 5 | 2 | 5 | 2 | 0 | 0 | +2.44 [-1.63, +6.50] |
| V-VI | 48 | 28 | 27 | 2 | 3 | 2 | 3 | 0 | 0 | -2.08 [-10.42, +6.25] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -4.52 [-14.48, +5.44] points.

All 39,151 question IDs and prompt hashes matched within the backbone. Every invalid primary response remains a failure. The paired 10,000-replicate percentile intervals use seed 2027 and the same units as TASK-004. Derm7pt diagnosis and free traces resample cases within diagnostic classes. The checklist clusters criteria by case. SkinCon groups by image content, Fitzpatrick17k by the recorded group and IU-Xray by study. The detailed DDI analysis holds tone and class counts fixed. The primary DDI intervals resample the original cases. Descriptive intervals do not adjust for multiple comparisons or training seeds. Archive digest 3a59459ad93d90fc58b804eac6dac56d2c848b9759547e2cfd87cf2196db61a8.

## Pair first answers and diagnostic evidence for q9_cvc_acl_v4_s2029 · 2026-12-17T16:08:33Z

The q9_cvc_acl_v4_s2029 first answer audit measured Joint 210/395 and true present 74/699. 0/395 responses repeated a concept. No repeated claim increased coverage.

| Run | Correct | Valid | Joint | True + | False + | True − | False − | Conflict | Repeated responses | Extra claims | Repeated same sign |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_outcome_acl_v4_s2029 | 301 | 395 | 155 | 200 | 79 | 710 | 196 | 0 | 0 | 0 | 0 |
| q9_cvc_acl_v4_s2029 | 290 | 395 | 210 | 74 | 34 | 953 | 124 | 0 | 0 | 0 | 0 |

Joint requires a correct diagnosis, a valid structured trace and at least three distinct supported criteria with no malformed, unknown, conflicting or contradicted criterion. Coverage counts positive checklist entries across all cases. A trace may repeat a correct concept without contributing a second distinct criterion. The repeated-response column ignores polarity, normalizes Unicode and collapses whitespace. The final column uses the original signed counting rule. These are joint answer and evidence checks, not measurements of clinical safety.

### q9_cvc_acl_v4_s2029 minus q9_outcome_acl_v4_s2029

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 58.60 | 55.00 | -3.60 [-8.37, +1.03] |
| Derm7pt | mal_sens | 395 | 395 | 63.37 | 63.37 | +0.00 [-3.96, +3.96] |
| Derm7pt | acc | 395 | 395 | 76.20 | 73.42 | -2.78 [-5.06, -0.51] |
| Derm7pt | macro_f1 | 395 | 395 | 58.22 | 54.33 | -3.89 [-8.73, +0.47] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 60.74 | 57.48 | -3.26 [-5.62, -1.09] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 89.88 | 93.03 | +3.15 [+2.21, +4.11] |
| SkinCon | pos_f1 | 31008 | 644 | 62.16 | 62.47 | +0.31 [-0.13, +0.74] |
| SkinCon | neg_spec | 31008 | 644 | 94.05 | 94.27 | +0.22 [+0.12, +0.32] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 64.97 | 65.19 | +0.22 [-0.24, +0.67] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.23 | 93.45 | +0.22 [+0.11, +0.33] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 28.91 | 29.48 | +0.57 [-1.34, +2.42] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.01 | 97.23 | +0.22 [+0.06, +0.38] |
| DDI | acc | 656 | 656 | 59.30 | 62.20 | +2.90 [+0.46, +5.34] |
| DDI | bacc | 656 | 656 | 63.58 | 63.26 | -0.31 [-3.11, +2.42] |
| DDI | mal_sens | 656 | 656 | 72.51 | 65.50 | -7.02 [-11.98, -2.40] |
| DDI-V-VI | acc | 207 | 207 | 56.04 | 60.39 | +4.35 [-0.48, +9.18] |
| DDI-V-VI | bacc | 207 | 207 | 56.11 | 56.76 | +0.65 [-5.31, +6.73] |
| DDI-V-VI | mal_sens | 207 | 207 | 56.25 | 50.00 | -6.25 [-17.07, +4.35] |
| Fitzpatrick17k | acc | 3000 | 3000 | 78.80 | 77.67 | -1.13 [-2.17, -0.07] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 78.80 | 77.67 | -1.13 [-2.17, -0.07] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 73.93 | 68.67 | -5.27 [-6.86, -3.65] |
| MedThinkVQA | acc | 720 | 720 | 42.92 | 45.42 | +2.50 [+0.83, +4.17] |
| IU-Xray | pos_f1 | 607 | 338 | 87.23 | 88.42 | +1.19 [+0.00, +4.25] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint | 395 | 395 | 39.24 | 53.16 | +13.92 [+8.86, +18.99] |
| Free diagnosis | true present | 395 | 395 | 28.61 | 10.59 | -18.03 [-20.84, -15.31] |
| Free diagnosis | false present | 395 | 395 | 3.82 | 1.65 | -2.18 [-3.04, -1.34] |
| Free diagnosis | supported | 395 | 395 | 32.91 | 37.14 | +4.23 [+3.15, +5.28] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 124 | 112 | 3 | 15 | 3 | 15 | 0 | 0 | -7.02 [-11.70, -2.34] |
| I-II | 49 | 38 | 33 | 0 | 5 | 0 | 5 | 0 | 0 | -10.20 [-20.41, -2.04] |
| III-IV | 74 | 59 | 55 | 1 | 5 | 1 | 5 | 0 | 0 | -5.41 [-12.16, +0.00] |
| I-IV | 123 | 97 | 88 | 1 | 10 | 1 | 10 | 0 | 0 | -7.32 [-13.01, -2.44] |
| V-VI | 48 | 27 | 24 | 2 | 5 | 2 | 5 | 0 | 0 | -6.25 [-16.67, +4.17] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by +1.07 [-10.62, +12.65] points.

All 39,151 question IDs and prompt hashes matched within the backbone. Every invalid primary response remains a failure. The paired 10,000-replicate percentile intervals use seed 2027 and the same units as TASK-004. Derm7pt diagnosis and free traces resample cases within diagnostic classes. The checklist clusters criteria by case. SkinCon groups by image content, Fitzpatrick17k by the recorded group and IU-Xray by study. The detailed DDI analysis holds tone and class counts fixed. The primary DDI intervals resample the original cases. Descriptive intervals do not adjust for multiple comparisons or training seeds. Archive digest 3bb8efa7a43f24f72b7552465b883a8860077d58442fe0d23900f304906fd605.

## Pair first answers and diagnostic evidence for q9_cvc_nogate_acl_v4 · 2026-12-17T18:13:29Z

The q9_cvc_nogate_acl_v4 first answer audit measured Joint 209/395 and true present 70/699. 0/395 responses repeated a concept. No repeated claim increased coverage.

| Run | Correct | Valid | Joint | True + | False + | True − | False − | Conflict | Repeated responses | Extra claims | Repeated same sign |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v4 | 301 | 395 | 218 | 70 | 34 | 953 | 128 | 0 | 0 | 0 | 0 |
| q9_outcome_acl_v2 | 296 | 395 | 162 | 222 | 100 | 712 | 151 | 0 | 0 | 0 | 0 |
| q9_cvc_nogate_acl_v4 | 292 | 395 | 209 | 70 | 31 | 956 | 128 | 0 | 0 | 0 | 0 |

Joint requires a correct diagnosis, a valid structured trace and at least three distinct supported criteria with no malformed, unknown, conflicting or contradicted criterion. Coverage counts positive checklist entries across all cases. A trace may repeat a correct concept without contributing a second distinct criterion. The repeated-response column ignores polarity, normalizes Unicode and collapses whitespace. The final column uses the original signed counting rule. These are joint answer and evidence checks, not measurements of clinical safety.

### q9_cvc_nogate_acl_v4 minus q9_cvc_acl_v4

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 60.73 | 56.76 | -3.97 [-7.21, -0.45] |
| Derm7pt | mal_sens | 395 | 395 | 62.38 | 58.42 | -3.96 [-7.92, -0.99] |
| Derm7pt | acc | 395 | 395 | 76.20 | 73.92 | -2.28 [-4.30, -0.25] |
| Derm7pt | macro_f1 | 395 | 395 | 58.18 | 55.66 | -2.52 [-6.18, +1.56] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 57.75 | 56.21 | -1.54 [-3.36, +0.35] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 93.42 | 93.22 | -0.19 [-0.87, +0.44] |
| SkinCon | pos_f1 | 31008 | 644 | 62.85 | 63.79 | +0.94 [+0.54, +1.33] |
| SkinCon | neg_spec | 31008 | 644 | 94.36 | 94.78 | +0.42 [+0.33, +0.50] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 65.56 | 66.47 | +0.92 [+0.53, +1.31] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.52 | 93.95 | +0.43 [+0.33, +0.53] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 29.01 | 28.49 | -0.51 [-2.72, +1.45] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.41 | 97.77 | +0.37 [+0.19, +0.54] |
| DDI | acc | 656 | 656 | 63.57 | 61.28 | -2.29 [-4.27, -0.30] |
| DDI | bacc | 656 | 656 | 64.95 | 64.16 | -0.79 [-3.07, +1.55] |
| DDI | mal_sens | 656 | 656 | 67.84 | 70.18 | +2.34 [-1.64, +6.32] |
| DDI-V-VI | acc | 207 | 207 | 62.32 | 59.42 | -2.90 [-6.28, +0.48] |
| DDI-V-VI | bacc | 207 | 207 | 58.02 | 57.59 | -0.43 [-4.81, +4.23] |
| DDI-V-VI | mal_sens | 207 | 207 | 50.00 | 54.17 | +4.17 [-3.77, +12.77] |
| Fitzpatrick17k | acc | 3000 | 3000 | 78.27 | 78.13 | -0.13 [-0.90, +0.60] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 78.27 | 78.13 | -0.13 [-0.88, +0.61] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 70.40 | 70.87 | +0.47 [-0.79, +1.71] |
| MedThinkVQA | acc | 720 | 720 | 45.14 | 44.17 | -0.97 [-2.22, +0.14] |
| IU-Xray | pos_f1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint | 395 | 395 | 55.19 | 52.91 | -2.28 [-4.56, +0.00] |
| Free diagnosis | true present | 395 | 395 | 10.01 | 10.01 | +0.00 [-0.75, +0.78] |
| Free diagnosis | false present | 395 | 395 | 1.65 | 1.50 | -0.15 [-0.48, +0.15] |
| Free diagnosis | supported | 395 | 395 | 37.00 | 37.11 | +0.11 [-0.18, +0.43] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 116 | 120 | 8 | 4 | 8 | 4 | 0 | 0 | +2.34 [-1.18, +6.43] |
| I-II | 49 | 36 | 36 | 1 | 1 | 1 | 1 | 0 | 0 | +0.00 [-6.12, +6.12] |
| III-IV | 74 | 56 | 58 | 4 | 2 | 4 | 2 | 0 | 0 | +2.70 [-4.05, +9.46] |
| I-IV | 123 | 92 | 94 | 5 | 3 | 5 | 3 | 0 | 0 | +1.63 [-2.44, +6.50] |
| V-VI | 48 | 24 | 26 | 3 | 1 | 3 | 1 | 0 | 0 | +4.17 [-4.17, +12.50] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by +2.54 [-6.61, +12.04] points.

### q9_cvc_nogate_acl_v4 minus q9_outcome_acl_v2

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 57.20 | 56.76 | -0.43 [-3.20, +2.67] |
| Derm7pt | mal_sens | 395 | 395 | 60.40 | 58.42 | -1.98 [-6.93, +2.97] |
| Derm7pt | acc | 395 | 395 | 74.94 | 73.92 | -1.01 [-3.04, +1.01] |
| Derm7pt | macro_f1 | 395 | 395 | 55.76 | 55.66 | -0.10 [-3.53, +3.83] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 61.98 | 56.21 | -5.76 [-8.23, -3.49] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 89.21 | 93.22 | +4.02 [+3.08, +4.98] |
| SkinCon | pos_f1 | 31008 | 644 | 62.85 | 63.79 | +0.95 [+0.56, +1.34] |
| SkinCon | neg_spec | 31008 | 644 | 94.42 | 94.78 | +0.36 [+0.27, +0.45] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 65.59 | 66.47 | +0.88 [+0.49, +1.28] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.58 | 93.95 | +0.37 [+0.27, +0.47] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 28.28 | 28.49 | +0.22 [-1.63, +1.82] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.44 | 97.77 | +0.33 [+0.16, +0.51] |
| DDI | acc | 656 | 656 | 61.74 | 61.28 | -0.46 [-2.90, +1.98] |
| DDI | bacc | 656 | 656 | 64.85 | 64.16 | -0.69 [-3.44, +1.98] |
| DDI | mal_sens | 656 | 656 | 71.35 | 70.18 | -1.17 [-5.88, +3.39] |
| DDI-V-VI | acc | 207 | 207 | 59.42 | 59.42 | +0.00 [-4.35, +4.83] |
| DDI-V-VI | bacc | 207 | 207 | 59.04 | 57.59 | -1.45 [-7.69, +4.82] |
| DDI-V-VI | mal_sens | 207 | 207 | 58.33 | 54.17 | -4.17 [-15.79, +7.32] |
| Fitzpatrick17k | acc | 3000 | 3000 | 77.67 | 78.13 | +0.47 [-0.53, +1.43] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 77.67 | 78.13 | +0.47 [-0.53, +1.43] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 70.20 | 70.87 | +0.67 [-0.87, +2.20] |
| MedThinkVQA | acc | 720 | 720 | 43.33 | 44.17 | +0.83 [-0.42, +2.08] |
| IU-Xray | pos_f1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint | 395 | 395 | 41.01 | 52.91 | +11.90 [+6.84, +16.71] |
| Free diagnosis | true present | 395 | 395 | 31.76 | 10.01 | -21.75 [-24.58, -18.97] |
| Free diagnosis | false present | 395 | 395 | 4.84 | 1.50 | -3.34 [-4.16, -2.55] |
| Free diagnosis | supported | 395 | 395 | 33.78 | 37.11 | +3.33 [+2.31, +4.38] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 122 | 120 | 7 | 9 | 7 | 9 | 0 | 0 | -1.17 [-5.85, +3.51] |
| I-II | 49 | 37 | 36 | 1 | 2 | 1 | 2 | 0 | 0 | -2.04 [-10.20, +4.08] |
| III-IV | 74 | 57 | 58 | 3 | 2 | 3 | 2 | 0 | 0 | +1.35 [-4.05, +6.76] |
| I-IV | 123 | 94 | 94 | 4 | 4 | 4 | 4 | 0 | 0 | +0.00 [-4.88, +4.88] |
| V-VI | 48 | 28 | 26 | 3 | 5 | 3 | 5 | 0 | 0 | -4.17 [-16.67, +6.25] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -4.17 [-16.57, +7.88] points.

All 39,151 question IDs and prompt hashes matched within the backbone. Every invalid primary response remains a failure. The paired 10,000-replicate percentile intervals use seed 2027 and the same units as TASK-004. Derm7pt diagnosis and free traces resample cases within diagnostic classes. The checklist clusters criteria by case. SkinCon groups by image content, Fitzpatrick17k by the recorded group and IU-Xray by study. The detailed DDI analysis holds tone and class counts fixed. The primary DDI intervals resample the original cases. Descriptive intervals do not adjust for multiple comparisons or training seeds. Archive digest 7b0b54071ed408db67ed3c855ffab588c97d05877f2c8376c007f1e3d198c816.

## Pair first answers and diagnostic evidence for q9_cvc_norisk_acl_v4 · 2026-12-17T20:19:35Z

The q9_cvc_norisk_acl_v4 first answer audit measured Joint 211/395 and true present 65/699. 0/395 responses repeated a concept. No repeated claim increased coverage.

| Run | Correct | Valid | Joint | True + | False + | True − | False − | Conflict | Repeated responses | Extra claims | Repeated same sign |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v4 | 301 | 395 | 218 | 70 | 34 | 953 | 128 | 0 | 0 | 0 | 0 |
| q9_outcome_acl_v2 | 296 | 395 | 162 | 222 | 100 | 712 | 151 | 0 | 0 | 0 | 0 |
| q9_cvc_norisk_acl_v4 | 296 | 395 | 211 | 65 | 26 | 961 | 133 | 0 | 0 | 0 | 0 |

Joint requires a correct diagnosis, a valid structured trace and at least three distinct supported criteria with no malformed, unknown, conflicting or contradicted criterion. Coverage counts positive checklist entries across all cases. A trace may repeat a correct concept without contributing a second distinct criterion. The repeated-response column ignores polarity, normalizes Unicode and collapses whitespace. The final column uses the original signed counting rule. These are joint answer and evidence checks, not measurements of clinical safety.

### q9_cvc_norisk_acl_v4 minus q9_cvc_acl_v4

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 60.73 | 61.77 | +1.04 [-2.26, +5.07] |
| Derm7pt | mal_sens | 395 | 395 | 62.38 | 60.40 | -1.98 [-5.94, +1.98] |
| Derm7pt | acc | 395 | 395 | 76.20 | 74.94 | -1.27 [-3.29, +0.76] |
| Derm7pt | macro_f1 | 395 | 395 | 58.18 | 58.27 | +0.09 [-3.34, +4.13] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 57.75 | 56.51 | -1.24 [-2.78, +0.28] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 93.42 | 94.63 | +1.21 [+0.68, +1.78] |
| SkinCon | pos_f1 | 31008 | 644 | 62.85 | 62.24 | -0.61 [-0.99, -0.23] |
| SkinCon | neg_spec | 31008 | 644 | 94.36 | 94.09 | -0.27 [-0.36, -0.19] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 65.56 | 64.80 | -0.76 [-1.13, -0.38] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.52 | 93.20 | -0.32 [-0.41, -0.22] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 29.01 | 30.62 | +1.61 [-0.16, +3.67] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.41 | 97.30 | -0.11 [-0.25, +0.03] |
| DDI | acc | 656 | 656 | 63.57 | 60.21 | -3.35 [-5.18, -1.68] |
| DDI | bacc | 656 | 656 | 64.95 | 63.25 | -1.70 [-3.37, +0.00] |
| DDI | mal_sens | 656 | 656 | 67.84 | 69.59 | +1.75 [-0.60, +4.40] |
| DDI-V-VI | acc | 207 | 207 | 62.32 | 57.49 | -4.83 [-8.21, -1.93] |
| DDI-V-VI | bacc | 207 | 207 | 58.02 | 55.60 | -2.42 [-5.03, +0.59] |
| DDI-V-VI | mal_sens | 207 | 207 | 50.00 | 52.08 | +2.08 [+0.00, +6.98] |
| Fitzpatrick17k | acc | 3000 | 3000 | 78.27 | 78.70 | +0.43 [-0.20, +1.07] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 78.27 | 78.70 | +0.43 [-0.19, +1.07] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 70.40 | 72.67 | +2.27 [+1.29, +3.28] |
| MedThinkVQA | acc | 720 | 720 | 45.14 | 45.00 | -0.14 [-1.25, +0.97] |
| IU-Xray | pos_f1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint | 395 | 395 | 55.19 | 53.42 | -1.77 [-3.80, +0.25] |
| Free diagnosis | true present | 395 | 395 | 10.01 | 9.30 | -0.72 [-1.47, +0.00] |
| Free diagnosis | false present | 395 | 395 | 1.65 | 1.26 | -0.39 [-0.68, -0.15] |
| Free diagnosis | supported | 395 | 395 | 37.00 | 37.11 | +0.11 [-0.14, +0.40] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 116 | 119 | 4 | 1 | 4 | 1 | 0 | 0 | +1.75 [-0.58, +4.09] |
| I-II | 49 | 36 | 37 | 1 | 0 | 1 | 0 | 0 | 0 | +2.04 [+0.00, +6.12] |
| III-IV | 74 | 56 | 57 | 2 | 1 | 2 | 1 | 0 | 0 | +1.35 [-2.70, +6.76] |
| I-IV | 123 | 92 | 94 | 3 | 1 | 3 | 1 | 0 | 0 | +1.63 [-1.63, +4.88] |
| V-VI | 48 | 24 | 25 | 1 | 0 | 1 | 0 | 0 | 0 | +2.08 [+0.00, +6.25] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by +0.46 [-4.07, +6.25] points.

### q9_cvc_norisk_acl_v4 minus q9_outcome_acl_v2

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 57.20 | 61.77 | +4.57 [+0.97, +8.92] |
| Derm7pt | mal_sens | 395 | 395 | 60.40 | 60.40 | +0.00 [-4.95, +4.95] |
| Derm7pt | acc | 395 | 395 | 74.94 | 74.94 | +0.00 [-2.28, +2.28] |
| Derm7pt | macro_f1 | 395 | 395 | 55.76 | 58.27 | +2.51 [-1.08, +6.94] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 61.98 | 56.51 | -5.47 [-8.06, -3.09] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 89.21 | 94.63 | +5.42 [+4.40, +6.49] |
| SkinCon | pos_f1 | 31008 | 644 | 62.85 | 62.24 | -0.61 [-1.04, -0.18] |
| SkinCon | neg_spec | 31008 | 644 | 94.42 | 94.09 | -0.33 [-0.42, -0.24] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 65.59 | 64.80 | -0.79 [-1.22, -0.37] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.58 | 93.20 | -0.38 [-0.49, -0.27] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 28.28 | 30.62 | +2.34 [-0.25, +5.13] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.44 | 97.30 | -0.14 [-0.32, +0.03] |
| DDI | acc | 656 | 656 | 61.74 | 60.21 | -1.52 [-3.96, +0.92] |
| DDI | bacc | 656 | 656 | 64.85 | 63.25 | -1.60 [-4.51, +1.26] |
| DDI | mal_sens | 656 | 656 | 71.35 | 69.59 | -1.75 [-6.90, +3.14] |
| DDI-V-VI | acc | 207 | 207 | 59.42 | 57.49 | -1.93 [-6.28, +2.42] |
| DDI-V-VI | bacc | 207 | 207 | 59.04 | 55.60 | -3.44 [-9.30, +2.35] |
| DDI-V-VI | mal_sens | 207 | 207 | 58.33 | 52.08 | -6.25 [-17.14, +4.35] |
| Fitzpatrick17k | acc | 3000 | 3000 | 77.67 | 78.70 | +1.03 [+0.00, +2.03] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 77.67 | 78.70 | +1.03 [+0.02, +2.04] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 70.20 | 72.67 | +2.47 [+0.86, +4.11] |
| MedThinkVQA | acc | 720 | 720 | 43.33 | 45.00 | +1.67 [+0.00, +3.33] |
| IU-Xray | pos_f1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint | 395 | 395 | 41.01 | 53.42 | +12.41 [+7.34, +17.47] |
| Free diagnosis | true present | 395 | 395 | 31.76 | 9.30 | -22.46 [-25.36, -19.68] |
| Free diagnosis | false present | 395 | 395 | 4.84 | 1.26 | -3.58 [-4.42, -2.79] |
| Free diagnosis | supported | 395 | 395 | 33.78 | 37.11 | +3.33 [+2.28, +4.38] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 122 | 119 | 8 | 11 | 8 | 11 | 0 | 0 | -1.75 [-6.43, +2.92] |
| I-II | 49 | 37 | 37 | 2 | 2 | 2 | 2 | 0 | 0 | +0.00 [-8.16, +8.16] |
| III-IV | 74 | 57 | 57 | 4 | 4 | 4 | 4 | 0 | 0 | +0.00 [-6.76, +8.11] |
| I-IV | 123 | 94 | 94 | 6 | 6 | 6 | 6 | 0 | 0 | +0.00 [-5.69, +5.69] |
| V-VI | 48 | 28 | 25 | 2 | 5 | 2 | 5 | 0 | 0 | -6.25 [-16.67, +4.17] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -6.25 [-18.29, +5.44] points.

All 39,151 question IDs and prompt hashes matched within the backbone. Every invalid primary response remains a failure. The paired 10,000-replicate percentile intervals use seed 2027 and the same units as TASK-004. Derm7pt diagnosis and free traces resample cases within diagnostic classes. The checklist clusters criteria by case. SkinCon groups by image content, Fitzpatrick17k by the recorded group and IU-Xray by study. The detailed DDI analysis holds tone and class counts fixed. The primary DDI intervals resample the original cases. Descriptive intervals do not adjust for multiple comparisons or training seeds. Archive digest 00c358c684347532bfed8e347830ccbd5dccec6ff5339e4b160d2e68b7955fb3.
