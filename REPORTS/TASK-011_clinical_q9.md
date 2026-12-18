# TASK-011 · Pair first answers and diagnostic evidence for q9_outcome_acl_1800_s1200

## Pair first answers and diagnostic evidence for q9_outcome_acl_1800_s1200 · 2026-12-18T23:01:34Z

The fixed comparisons use SFT, the parent at step 600 and the outcome-only policy at the same budget where applicable. The q9_outcome_acl_1800_s1200 first answer audit measured Joint 156/395 and true present 209/699. 0/395 responses repeated a concept. No repeated claim increased coverage.

| Run | Correct | Valid | Joint | True + | False + | True − | False − | Conflict | Repeated responses | Extra claims | Repeated same sign |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_sft_acl_v1 | 280 | 395 | 140 | 136 | 37 | 747 | 265 | 0 | 0 | 0 | 0 |
| q9_outcome_acl_v2 | 296 | 395 | 162 | 222 | 100 | 712 | 151 | 0 | 0 | 0 | 0 |
| q9_outcome_acl_1800_s1200 | 297 | 395 | 156 | 209 | 71 | 714 | 191 | 0 | 0 | 0 | 0 |

Joint requires a correct diagnosis, a valid structured trace and at least three distinct supported criteria with no malformed, unknown, conflicting or contradicted criterion. Coverage counts positive checklist entries across all cases. A trace may repeat a correct concept without contributing a second distinct criterion. The repeated-response column ignores polarity, normalizes Unicode and collapses whitespace. The final column uses the original signed counting rule. These measures concern the consistency of generated answers and evidence. Clinical safety was not assessed.

### Decomposition of Joint and positive evidence

| Run | Joint | With true positive | Absence only | Absence only despite positive findings | True positives in trace | Direct true positives | Shared positives |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_sft_acl_v1 | 140 | 25 | 115 | 25 | 136 | 236 | 116 |
| q9_outcome_acl_v2 | 162 | 56 | 106 | 24 | 222 | 414 | 211 |
| q9_outcome_acl_1800_s1200 | 156 | 43 | 113 | 22 | 209 | 425 | 206 |

Joint counts use 395 diagnosis cases. Direct and traced positives use 699 annotated positive criteria. The first two evidence columns after Joint are disjoint. Their sum must equal Joint. Decomposition SHA-256 ab152c56ecf6601939d79e9875683494f236295084cff99835cc6c5bb4fc0d73.

### q9_outcome_acl_1800_s1200 minus q9_sft_acl_v1

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 44.28 | 59.07 | +14.79 [+7.89, +21.87] |
| Derm7pt | mal_sens | 395 | 395 | 53.47 | 60.40 | +6.93 [+0.00, +13.86] |
| Derm7pt | acc | 395 | 395 | 70.89 | 75.19 | +4.30 [+1.27, +7.34] |
| Derm7pt | macro_f1 | 395 | 395 | 44.54 | 58.06 | +13.52 [+6.38, +20.61] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 47.87 | 63.48 | +15.61 [+11.51, +19.94] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 97.53 | 89.59 | -7.94 [-9.27, -6.67] |
| SkinCon | pos_f1 | 31008 | 644 | 62.30 | 62.86 | +0.57 [-0.16, +1.29] |
| SkinCon | neg_spec | 31008 | 644 | 94.42 | 94.27 | -0.15 [-0.31, +0.00] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 64.52 | 65.52 | +1.00 [+0.26, +1.72] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.42 | 93.46 | +0.04 [-0.15, +0.22] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 30.95 | 31.07 | +0.12 [-2.89, +3.36] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 98.06 | 97.22 | -0.84 [-1.11, -0.59] |
| DDI | acc | 656 | 656 | 50.91 | 57.47 | +6.55 [+3.35, +9.76] |
| DDI | bacc | 656 | 656 | 59.23 | 62.34 | +3.11 [-0.34, +6.52] |
| DDI | mal_sens | 656 | 656 | 76.61 | 72.51 | -4.09 [-9.82, +1.65] |
| DDI-V-VI | acc | 207 | 207 | 46.86 | 52.66 | +5.80 [+0.00, +11.59] |
| DDI-V-VI | bacc | 207 | 207 | 55.23 | 53.18 | -2.04 [-9.01, +4.85] |
| DDI-V-VI | mal_sens | 207 | 207 | 70.83 | 54.17 | -16.67 [-29.17, -5.00] |
| Fitzpatrick17k | acc | 3000 | 3000 | 74.77 | 78.03 | +3.27 [+1.93, +4.57] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 74.77 | 78.03 | +3.27 [+1.93, +4.58] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 73.07 | 71.13 | -1.93 [-3.81, +0.00] |
| MedThinkVQA | acc | 720 | 720 | 42.64 | 43.06 | +0.42 [-1.25, +2.08] |
| IU-Xray | pos_f1 | 607 | 338 | 86.67 | 86.02 | -0.65 [-4.48, +2.98] |
| IU-Xray | neg_spec | 607 | 338 | 100.00 | 99.64 | -0.36 [-0.91, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 6.33 | 10.89 | +4.56 [+1.77, +7.34] |
| Free diagnosis | joint all absent | 395 | 395 | 29.11 | 28.61 | -0.51 [-3.29, +2.03] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 6.33 | 5.57 | -0.76 [-2.28, +0.76] |
| Free diagnosis | joint | 395 | 395 | 35.44 | 39.49 | +4.05 [+0.51, +7.85] |
| Free diagnosis | true present | 395 | 395 | 19.46 | 29.90 | +10.44 [+8.04, +12.99] |
| Free diagnosis | false present | 395 | 395 | 1.79 | 3.44 | +1.65 [+1.02, +2.29] |
| Free diagnosis | supported | 395 | 395 | 31.93 | 33.38 | +1.45 [+0.65, +2.24] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 131 | 124 | 9 | 16 | 9 | 16 | 0 | 0 | -4.09 [-9.94, +1.17] |
| I-II | 49 | 39 | 38 | 2 | 3 | 2 | 3 | 0 | 0 | -2.04 [-12.24, +6.12] |
| III-IV | 74 | 58 | 60 | 6 | 4 | 6 | 4 | 0 | 0 | +2.70 [-5.41, +10.81] |
| I-IV | 123 | 97 | 98 | 8 | 7 | 8 | 7 | 0 | 0 | +0.81 [-5.69, +7.32] |
| V-VI | 48 | 34 | 26 | 1 | 9 | 1 | 9 | 0 | 0 | -16.67 [-29.17, -6.20] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -17.48 [-31.15, -4.27] points.

### q9_outcome_acl_1800_s1200 minus q9_outcome_acl_v2

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 57.20 | 59.07 | +1.87 [-0.30, +4.72] |
| Derm7pt | mal_sens | 395 | 395 | 60.40 | 60.40 | +0.00 [-3.96, +3.96] |
| Derm7pt | acc | 395 | 395 | 74.94 | 75.19 | +0.25 [-1.27, +1.77] |
| Derm7pt | macro_f1 | 395 | 395 | 55.76 | 58.06 | +2.30 [-0.48, +5.84] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 61.98 | 63.48 | +1.50 [-0.41, +3.41] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 89.21 | 89.59 | +0.39 [-0.48, +1.24] |
| SkinCon | pos_f1 | 31008 | 644 | 62.85 | 62.86 | +0.02 [-0.45, +0.48] |
| SkinCon | neg_spec | 31008 | 644 | 94.42 | 94.27 | -0.14 [-0.25, -0.04] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 65.59 | 65.52 | -0.07 [-0.51, +0.35] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.58 | 93.46 | -0.12 [-0.24, -0.01] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 28.28 | 31.07 | +2.79 [+0.37, +5.46] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.44 | 97.22 | -0.22 [-0.41, -0.03] |
| DDI | acc | 656 | 656 | 61.74 | 57.47 | -4.27 [-6.86, -1.83] |
| DDI | bacc | 656 | 656 | 64.85 | 62.34 | -2.51 [-5.39, +0.41] |
| DDI | mal_sens | 656 | 656 | 71.35 | 72.51 | +1.17 [-3.93, +6.21] |
| DDI-V-VI | acc | 207 | 207 | 59.42 | 52.66 | -6.76 [-12.08, -1.93] |
| DDI-V-VI | bacc | 207 | 207 | 59.04 | 53.18 | -5.86 [-13.03, +1.06] |
| DDI-V-VI | mal_sens | 207 | 207 | 58.33 | 54.17 | -4.17 [-17.07, +8.77] |
| Fitzpatrick17k | acc | 3000 | 3000 | 77.67 | 78.03 | +0.37 [-0.63, +1.37] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 77.67 | 78.03 | +0.37 [-0.63, +1.37] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 70.20 | 71.13 | +0.93 [-0.48, +2.41] |
| MedThinkVQA | acc | 720 | 720 | 43.33 | 43.06 | -0.28 [-1.39, +0.83] |
| IU-Xray | pos_f1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 14.18 | 10.89 | -3.29 [-6.08, -0.51] |
| Free diagnosis | joint all absent | 395 | 395 | 26.84 | 28.61 | +1.77 [-1.01, +4.56] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 6.08 | 5.57 | -0.51 [-2.53, +1.52] |
| Free diagnosis | joint | 395 | 395 | 41.01 | 39.49 | -1.52 [-5.32, +2.28] |
| Free diagnosis | true present | 395 | 395 | 31.76 | 29.90 | -1.86 [-4.22, +0.57] |
| Free diagnosis | false present | 395 | 395 | 4.84 | 3.44 | -1.40 [-2.13, -0.72] |
| Free diagnosis | supported | 395 | 395 | 33.78 | 33.38 | -0.40 [-1.19, +0.40] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 122 | 124 | 11 | 9 | 11 | 9 | 0 | 0 | +1.17 [-4.09, +6.43] |
| I-II | 49 | 37 | 38 | 2 | 1 | 2 | 1 | 0 | 0 | +2.04 [-4.08, +10.20] |
| III-IV | 74 | 57 | 60 | 5 | 2 | 5 | 2 | 0 | 0 | +4.05 [-2.70, +10.81] |
| I-IV | 123 | 94 | 98 | 7 | 3 | 7 | 3 | 0 | 0 | +3.25 [-1.63, +8.13] |
| V-VI | 48 | 28 | 26 | 4 | 6 | 4 | 6 | 0 | 0 | -4.17 [-16.67, +8.33] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -7.42 [-20.73, +6.71] points.

All 39,151 question IDs and prompt hashes matched within the backbone. Every invalid primary response remains a failure. The paired 10,000-replicate percentile intervals use seed 2027 and the same units as TASK-004. Derm7pt diagnosis and free traces resample cases within diagnostic classes. The checklist clusters criteria by case. SkinCon groups by image content, Fitzpatrick17k by the recorded group and IU-Xray by study. The detailed DDI analysis holds tone and class counts fixed. The primary DDI intervals resample the original cases. Descriptive intervals do not adjust for multiple comparisons or training seeds. Archive digest 846367aac9d71284ad6a0e26093ca998afa3ed8d312e3dc04812d80d091ae40d.

## Pair first answers and diagnostic evidence for q9_outcome_acl_1800_s1800 · 2026-12-18T23:14:48Z

The fixed comparisons use SFT, the parent at step 600 and the outcome-only policy at the same budget where applicable. The q9_outcome_acl_1800_s1800 first answer audit measured Joint 160/395 and true present 167/699. 0/395 responses repeated a concept. No repeated claim increased coverage.

| Run | Correct | Valid | Joint | True + | False + | True − | False − | Conflict | Repeated responses | Extra claims | Repeated same sign |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_sft_acl_v1 | 280 | 395 | 140 | 136 | 37 | 747 | 265 | 0 | 0 | 0 | 0 |
| q9_outcome_acl_v2 | 296 | 395 | 162 | 222 | 100 | 712 | 151 | 0 | 0 | 0 | 0 |
| q9_outcome_acl_1800_s1800 | 299 | 395 | 160 | 167 | 50 | 746 | 222 | 0 | 0 | 0 | 0 |

Joint requires a correct diagnosis, a valid structured trace and at least three distinct supported criteria with no malformed, unknown, conflicting or contradicted criterion. Coverage counts positive checklist entries across all cases. A trace may repeat a correct concept without contributing a second distinct criterion. The repeated-response column ignores polarity, normalizes Unicode and collapses whitespace. The final column uses the original signed counting rule. These measures concern the consistency of generated answers and evidence. Clinical safety was not assessed.

### Decomposition of Joint and positive evidence

| Run | Joint | With true positive | Absence only | Absence only despite positive findings | True positives in trace | Direct true positives | Shared positives |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_sft_acl_v1 | 140 | 25 | 115 | 25 | 136 | 236 | 116 |
| q9_outcome_acl_v2 | 162 | 56 | 106 | 24 | 222 | 414 | 211 |
| q9_outcome_acl_1800_s1800 | 160 | 37 | 123 | 29 | 167 | 421 | 165 |

Joint counts use 395 diagnosis cases. Direct and traced positives use 699 annotated positive criteria. The first two evidence columns after Joint are disjoint. Their sum must equal Joint. Decomposition SHA-256 336e722be465b5fc0cb69ce6dafaf8b046d2b2c3cab5fdc6c3b1bca9deebcdbc.

### q9_outcome_acl_1800_s1800 minus q9_sft_acl_v1

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 44.28 | 59.86 | +15.58 [+8.62, +22.61] |
| Derm7pt | mal_sens | 395 | 395 | 53.47 | 60.40 | +6.93 [-0.99, +14.85] |
| Derm7pt | acc | 395 | 395 | 70.89 | 75.70 | +4.81 [+1.52, +8.10] |
| Derm7pt | macro_f1 | 395 | 395 | 44.54 | 57.11 | +12.57 [+5.60, +19.93] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 47.87 | 63.64 | +15.77 [+11.58, +20.16] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 97.53 | 90.17 | -7.36 [-8.66, -6.09] |
| SkinCon | pos_f1 | 31008 | 644 | 62.30 | 64.35 | +2.05 [+1.27, +2.83] |
| SkinCon | neg_spec | 31008 | 644 | 94.42 | 95.02 | +0.59 [+0.43, +0.75] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 64.52 | 66.99 | +2.47 [+1.67, +3.27] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.42 | 94.30 | +0.88 [+0.69, +1.07] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 30.95 | 32.12 | +1.18 [-1.98, +4.51] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 98.06 | 97.60 | -0.46 [-0.70, -0.22] |
| DDI | acc | 656 | 656 | 50.91 | 60.06 | +9.15 [+5.64, +12.66] |
| DDI | bacc | 656 | 656 | 59.23 | 64.66 | +5.43 [+1.72, +9.27] |
| DDI | mal_sens | 656 | 656 | 76.61 | 74.27 | -2.34 [-8.72, +4.12] |
| DDI-V-VI | acc | 207 | 207 | 46.86 | 56.52 | +9.66 [+3.38, +15.94] |
| DDI-V-VI | bacc | 207 | 207 | 55.23 | 57.15 | +1.93 [-5.80, +9.56] |
| DDI-V-VI | mal_sens | 207 | 207 | 70.83 | 58.33 | -12.50 [-26.67, +1.89] |
| Fitzpatrick17k | acc | 3000 | 3000 | 74.77 | 78.30 | +3.53 [+2.17, +4.87] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 74.77 | 78.30 | +3.53 [+2.16, +4.86] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 73.07 | 71.27 | -1.80 [-3.76, +0.20] |
| MedThinkVQA | acc | 720 | 720 | 42.64 | 42.36 | -0.28 [-1.94, +1.39] |
| IU-Xray | pos_f1 | 607 | 338 | 86.67 | 86.02 | -0.65 [-4.48, +2.98] |
| IU-Xray | neg_spec | 607 | 338 | 100.00 | 99.64 | -0.36 [-0.91, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 6.33 | 9.37 | +3.04 [+0.51, +5.82] |
| Free diagnosis | joint all absent | 395 | 395 | 29.11 | 31.14 | +2.03 [-0.51, +4.56] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 6.33 | 7.34 | +1.01 [-0.76, +2.78] |
| Free diagnosis | joint | 395 | 395 | 35.44 | 40.51 | +5.06 [+1.52, +8.61] |
| Free diagnosis | true present | 395 | 395 | 19.46 | 23.89 | +4.43 [+2.04, +6.89] |
| Free diagnosis | false present | 395 | 395 | 1.79 | 2.42 | +0.63 [+0.10, +1.17] |
| Free diagnosis | supported | 395 | 395 | 31.93 | 33.02 | +1.08 [+0.33, +1.88] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 131 | 127 | 13 | 17 | 13 | 17 | 0 | 0 | -2.34 [-8.19, +4.09] |
| I-II | 49 | 39 | 38 | 3 | 4 | 3 | 4 | 0 | 0 | -2.04 [-12.24, +8.16] |
| III-IV | 74 | 58 | 61 | 7 | 4 | 7 | 4 | 0 | 0 | +4.05 [-4.05, +12.16] |
| I-IV | 123 | 97 | 99 | 10 | 8 | 10 | 8 | 0 | 0 | +1.63 [-4.88, +8.13] |
| V-VI | 48 | 34 | 28 | 3 | 9 | 3 | 9 | 0 | 0 | -12.50 [-27.08, +0.00] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -14.13 [-29.52, +0.91] points.

### q9_outcome_acl_1800_s1800 minus q9_outcome_acl_v2

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 57.20 | 59.86 | +2.66 [+0.12, +5.99] |
| Derm7pt | mal_sens | 395 | 395 | 60.40 | 60.40 | +0.00 [-3.96, +3.96] |
| Derm7pt | acc | 395 | 395 | 74.94 | 75.70 | +0.76 [-0.76, +2.28] |
| Derm7pt | macro_f1 | 395 | 395 | 55.76 | 57.11 | +1.35 [-0.81, +3.90] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 61.98 | 63.64 | +1.67 [-0.10, +3.44] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 89.21 | 90.17 | +0.97 [+0.10, +1.84] |
| SkinCon | pos_f1 | 31008 | 644 | 62.85 | 64.35 | +1.50 [+0.89, +2.11] |
| SkinCon | neg_spec | 31008 | 644 | 94.42 | 95.02 | +0.60 [+0.47, +0.73] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 65.59 | 66.99 | +1.40 [+0.80, +2.01] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.58 | 94.30 | +0.72 [+0.57, +0.87] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 28.28 | 32.12 | +3.85 [+1.15, +6.71] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.44 | 97.60 | +0.16 [-0.06, +0.38] |
| DDI | acc | 656 | 656 | 61.74 | 60.06 | -1.68 [-4.27, +0.91] |
| DDI | bacc | 656 | 656 | 64.85 | 64.66 | -0.19 [-3.23, +2.77] |
| DDI | mal_sens | 656 | 656 | 71.35 | 74.27 | +2.92 [-2.33, +8.19] |
| DDI-V-VI | acc | 207 | 207 | 59.42 | 56.52 | -2.90 [-7.73, +1.93] |
| DDI-V-VI | bacc | 207 | 207 | 59.04 | 57.15 | -1.89 [-9.45, +5.76] |
| DDI-V-VI | mal_sens | 207 | 207 | 58.33 | 58.33 | +0.00 [-14.29, +14.58] |
| Fitzpatrick17k | acc | 3000 | 3000 | 77.67 | 78.30 | +0.63 [-0.33, +1.60] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 77.67 | 78.30 | +0.63 [-0.33, +1.59] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 70.20 | 71.27 | +1.07 [-0.34, +2.45] |
| MedThinkVQA | acc | 720 | 720 | 43.33 | 42.36 | -0.97 [-2.22, +0.14] |
| IU-Xray | pos_f1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 14.18 | 9.37 | -4.81 [-7.85, -1.77] |
| Free diagnosis | joint all absent | 395 | 395 | 26.84 | 31.14 | +4.30 [+1.52, +7.09] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 6.08 | 7.34 | +1.27 [-0.76, +3.29] |
| Free diagnosis | joint | 395 | 395 | 41.01 | 40.51 | -0.51 [-4.30, +3.29] |
| Free diagnosis | true present | 395 | 395 | 31.76 | 23.89 | -7.87 [-10.32, -5.37] |
| Free diagnosis | false present | 395 | 395 | 4.84 | 2.42 | -2.42 [-3.19, -1.69] |
| Free diagnosis | supported | 395 | 395 | 33.78 | 33.02 | -0.76 [-1.66, +0.11] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 122 | 127 | 13 | 8 | 13 | 8 | 0 | 0 | +2.92 [-2.34, +8.19] |
| I-II | 49 | 37 | 38 | 1 | 0 | 1 | 0 | 0 | 0 | +2.04 [+0.00, +6.12] |
| III-IV | 74 | 57 | 61 | 6 | 2 | 6 | 2 | 0 | 0 | +5.41 [-1.35, +13.51] |
| I-IV | 123 | 94 | 99 | 7 | 2 | 7 | 2 | 0 | 0 | +4.07 [-0.81, +8.94] |
| V-VI | 48 | 28 | 28 | 6 | 6 | 6 | 6 | 0 | 0 | +0.00 [-14.58, +14.58] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -4.07 [-19.00, +10.98] points.

All 39,151 question IDs and prompt hashes matched within the backbone. Every invalid primary response remains a failure. The paired 10,000-replicate percentile intervals use seed 2027 and the same units as TASK-004. Derm7pt diagnosis and free traces resample cases within diagnostic classes. The checklist clusters criteria by case. SkinCon groups by image content, Fitzpatrick17k by the recorded group and IU-Xray by study. The detailed DDI analysis holds tone and class counts fixed. The primary DDI intervals resample the original cases. Descriptive intervals do not adjust for multiple comparisons or training seeds. Archive digest 56b8799969377449215052351ce0cae6d4fd2751d74cd914de5cde0df1db6a03.
