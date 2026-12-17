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
