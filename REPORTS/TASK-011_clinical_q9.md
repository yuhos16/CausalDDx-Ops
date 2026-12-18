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

## Pair first answers and diagnostic evidence for q9_cvc_acl_1800_s1200 · 2026-12-18T23:28:18Z

The fixed comparisons use SFT, the parent at step 600 and the outcome-only policy at the same budget where applicable. The q9_cvc_acl_1800_s1200 first answer audit measured Joint 209/395 and true present 63/699. 0/395 responses repeated a concept. No repeated claim increased coverage.

| Run | Correct | Valid | Joint | True + | False + | True − | False − | Conflict | Repeated responses | Extra claims | Repeated same sign |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_sft_acl_v1 | 280 | 395 | 140 | 136 | 37 | 747 | 265 | 0 | 0 | 0 | 0 |
| q9_cvc_acl_v4 | 301 | 395 | 218 | 70 | 34 | 953 | 128 | 0 | 0 | 0 | 0 |
| q9_outcome_acl_1800_s1200 | 297 | 395 | 156 | 209 | 71 | 714 | 191 | 0 | 0 | 0 | 0 |
| q9_cvc_acl_1800_s1200 | 292 | 395 | 209 | 63 | 26 | 961 | 135 | 0 | 0 | 0 | 0 |

Joint requires a correct diagnosis, a valid structured trace and at least three distinct supported criteria with no malformed, unknown, conflicting or contradicted criterion. Coverage counts positive checklist entries across all cases. A trace may repeat a correct concept without contributing a second distinct criterion. The repeated-response column ignores polarity, normalizes Unicode and collapses whitespace. The final column uses the original signed counting rule. These measures concern the consistency of generated answers and evidence. Clinical safety was not assessed.

### Decomposition of Joint and positive evidence

| Run | Joint | With true positive | Absence only | Absence only despite positive findings | True positives in trace | Direct true positives | Shared positives |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_sft_acl_v1 | 140 | 25 | 115 | 25 | 136 | 236 | 116 |
| q9_cvc_acl_v4 | 218 | 31 | 187 | 86 | 70 | 339 | 67 |
| q9_outcome_acl_1800_s1200 | 156 | 43 | 113 | 22 | 209 | 425 | 206 |
| q9_cvc_acl_1800_s1200 | 209 | 25 | 184 | 88 | 63 | 313 | 60 |

Joint counts use 395 diagnosis cases. Direct and traced positives use 699 annotated positive criteria. The first two evidence columns after Joint are disjoint. Their sum must equal Joint. Decomposition SHA-256 eae86531af18443957e9e42eb06354af8cbe934bf2d2be7d90d4e3d9ea49e522.

### q9_cvc_acl_1800_s1200 minus q9_sft_acl_v1

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 44.28 | 58.33 | +14.05 [+7.01, +21.15] |
| Derm7pt | mal_sens | 395 | 395 | 53.47 | 56.44 | +2.97 [-3.96, +9.90] |
| Derm7pt | acc | 395 | 395 | 70.89 | 73.92 | +3.04 [-0.25, +6.33] |
| Derm7pt | macro_f1 | 395 | 395 | 44.54 | 56.83 | +12.29 [+5.17, +19.53] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 47.87 | 55.84 | +7.97 [+5.28, +10.88] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 97.53 | 94.72 | -2.81 [-3.64, -2.05] |
| SkinCon | pos_f1 | 31008 | 644 | 62.30 | 63.55 | +1.25 [+0.53, +1.98] |
| SkinCon | neg_spec | 31008 | 644 | 94.42 | 94.49 | +0.07 [-0.09, +0.22] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 64.52 | 66.20 | +1.68 [+0.97, +2.41] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.42 | 93.69 | +0.27 [+0.09, +0.45] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 30.95 | 31.08 | +0.13 [-2.86, +3.29] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 98.06 | 97.39 | -0.67 [-0.93, -0.41] |
| DDI | acc | 656 | 656 | 50.91 | 58.23 | +7.32 [+3.96, +10.67] |
| DDI | bacc | 656 | 656 | 59.23 | 62.29 | +3.06 [-0.52, +6.51] |
| DDI | mal_sens | 656 | 656 | 76.61 | 70.76 | -5.85 [-11.83, +0.00] |
| DDI-V-VI | acc | 207 | 207 | 46.86 | 54.11 | +7.25 [+1.45, +13.04] |
| DDI-V-VI | bacc | 207 | 207 | 55.23 | 56.31 | +1.08 [-5.75, +7.94] |
| DDI-V-VI | mal_sens | 207 | 207 | 70.83 | 60.42 | -10.42 [-22.73, +1.92] |
| Fitzpatrick17k | acc | 3000 | 3000 | 74.77 | 78.97 | +4.20 [+2.77, +5.57] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 74.77 | 78.97 | +4.20 [+2.77, +5.54] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 73.07 | 71.53 | -1.53 [-3.56, +0.41] |
| MedThinkVQA | acc | 720 | 720 | 42.64 | 44.03 | +1.39 [-0.28, +3.06] |
| IU-Xray | pos_f1 | 607 | 338 | 86.67 | 86.02 | -0.65 [-4.48, +2.98] |
| IU-Xray | neg_spec | 607 | 338 | 100.00 | 99.64 | -0.36 [-0.91, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 6.33 | 6.33 | +0.00 [-2.53, +2.53] |
| Free diagnosis | joint all absent | 395 | 395 | 29.11 | 46.58 | +17.47 [+13.16, +22.03] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 6.33 | 22.28 | +15.95 [+12.15, +20.00] |
| Free diagnosis | joint | 395 | 395 | 35.44 | 52.91 | +17.47 [+12.41, +22.53] |
| Free diagnosis | true present | 395 | 395 | 19.46 | 9.01 | -10.44 [-12.82, -8.13] |
| Free diagnosis | false present | 395 | 395 | 1.79 | 1.26 | -0.53 [-1.16, +0.10] |
| Free diagnosis | supported | 395 | 395 | 31.93 | 37.03 | +5.10 [+4.01, +6.18] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 131 | 121 | 8 | 18 | 8 | 18 | 0 | 0 | -5.85 [-11.70, +0.00] |
| I-II | 49 | 39 | 36 | 1 | 4 | 1 | 4 | 0 | 0 | -6.12 [-16.33, +2.04] |
| III-IV | 74 | 58 | 56 | 5 | 7 | 5 | 7 | 0 | 0 | -2.70 [-12.16, +6.76] |
| I-IV | 123 | 97 | 92 | 6 | 11 | 6 | 11 | 0 | 0 | -4.07 [-10.57, +2.44] |
| V-VI | 48 | 34 | 29 | 2 | 7 | 2 | 7 | 0 | 0 | -10.42 [-22.92, +0.00] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -6.35 [-20.02, +6.96] points.

### q9_cvc_acl_1800_s1200 minus q9_cvc_acl_v4

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 60.73 | 58.33 | -2.40 [-5.90, +1.41] |
| Derm7pt | mal_sens | 395 | 395 | 62.38 | 56.44 | -5.94 [-10.89, -1.98] |
| Derm7pt | acc | 395 | 395 | 76.20 | 73.92 | -2.28 [-4.30, -0.51] |
| Derm7pt | macro_f1 | 395 | 395 | 58.18 | 56.83 | -1.36 [-5.33, +3.23] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 57.75 | 55.84 | -1.91 [-3.51, -0.36] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 93.42 | 94.72 | +1.31 [+0.76, +1.89] |
| SkinCon | pos_f1 | 31008 | 644 | 62.85 | 63.55 | +0.70 [+0.26, +1.14] |
| SkinCon | neg_spec | 31008 | 644 | 94.36 | 94.49 | +0.13 [+0.03, +0.23] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 65.56 | 66.20 | +0.65 [+0.22, +1.07] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.52 | 93.69 | +0.18 [+0.06, +0.29] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 29.01 | 31.08 | +2.07 [-0.41, +4.93] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.41 | 97.39 | -0.02 [-0.21, +0.17] |
| DDI | acc | 656 | 656 | 63.57 | 58.23 | -5.34 [-7.93, -2.74] |
| DDI | bacc | 656 | 656 | 64.95 | 62.29 | -2.66 [-5.46, +0.18] |
| DDI | mal_sens | 656 | 656 | 67.84 | 70.76 | +2.92 [-1.72, +7.64] |
| DDI-V-VI | acc | 207 | 207 | 62.32 | 54.11 | -8.21 [-13.53, -2.90] |
| DDI-V-VI | bacc | 207 | 207 | 58.02 | 56.31 | -1.71 [-7.60, +4.40] |
| DDI-V-VI | mal_sens | 207 | 207 | 50.00 | 60.42 | +10.42 [+0.00, +21.43] |
| Fitzpatrick17k | acc | 3000 | 3000 | 78.27 | 78.97 | +0.70 [-0.20, +1.60] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 78.27 | 78.97 | +0.70 [-0.21, +1.61] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 70.40 | 71.53 | +1.13 [-0.32, +2.56] |
| MedThinkVQA | acc | 720 | 720 | 45.14 | 44.03 | -1.11 [-2.50, +0.28] |
| IU-Xray | pos_f1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 7.85 | 6.33 | -1.52 [-3.04, -0.25] |
| Free diagnosis | joint all absent | 395 | 395 | 47.34 | 46.58 | -0.76 [-2.28, +0.76] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 21.77 | 22.28 | +0.51 [-0.51, +1.52] |
| Free diagnosis | joint | 395 | 395 | 55.19 | 52.91 | -2.28 [-4.30, -0.25] |
| Free diagnosis | true present | 395 | 395 | 10.01 | 9.01 | -1.00 [-1.76, -0.29] |
| Free diagnosis | false present | 395 | 395 | 1.65 | 1.26 | -0.39 [-0.68, -0.15] |
| Free diagnosis | supported | 395 | 395 | 37.00 | 37.03 | +0.04 [-0.25, +0.33] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 116 | 121 | 11 | 6 | 11 | 6 | 0 | 0 | +2.92 [-1.75, +7.60] |
| I-II | 49 | 36 | 36 | 2 | 2 | 2 | 2 | 0 | 0 | +0.00 [-8.16, +8.16] |
| III-IV | 74 | 56 | 56 | 3 | 3 | 3 | 3 | 0 | 0 | +0.00 [-6.76, +6.76] |
| I-IV | 123 | 92 | 92 | 5 | 5 | 5 | 5 | 0 | 0 | +0.00 [-4.88, +4.88] |
| V-VI | 48 | 24 | 29 | 6 | 1 | 6 | 1 | 0 | 0 | +10.42 [+0.00, +20.83] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by +10.42 [-0.71, +22.46] points.

### q9_cvc_acl_1800_s1200 minus q9_outcome_acl_1800_s1200

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 59.07 | 58.33 | -0.74 [-3.16, +2.15] |
| Derm7pt | mal_sens | 395 | 395 | 60.40 | 56.44 | -3.96 [-8.91, +0.00] |
| Derm7pt | acc | 395 | 395 | 75.19 | 73.92 | -1.27 [-3.04, +0.51] |
| Derm7pt | macro_f1 | 395 | 395 | 58.06 | 56.83 | -1.23 [-4.24, +2.34] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 63.48 | 55.84 | -7.64 [-10.64, -4.83] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 89.59 | 94.72 | +5.13 [+4.08, +6.24] |
| SkinCon | pos_f1 | 31008 | 644 | 62.86 | 63.55 | +0.68 [+0.21, +1.15] |
| SkinCon | neg_spec | 31008 | 644 | 94.27 | 94.49 | +0.22 [+0.12, +0.32] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 65.52 | 66.20 | +0.68 [+0.23, +1.13] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.46 | 93.69 | +0.23 [+0.12, +0.34] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 31.07 | 31.08 | +0.01 [-2.48, +2.44] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.22 | 97.39 | +0.17 [-0.02, +0.36] |
| DDI | acc | 656 | 656 | 57.47 | 58.23 | +0.76 [-1.83, +3.35] |
| DDI | bacc | 656 | 656 | 62.34 | 62.29 | -0.05 [-2.80, +2.65] |
| DDI | mal_sens | 656 | 656 | 72.51 | 70.76 | -1.75 [-6.29, +2.70] |
| DDI-V-VI | acc | 207 | 207 | 52.66 | 54.11 | +1.45 [-2.90, +5.80] |
| DDI-V-VI | bacc | 207 | 207 | 53.18 | 56.31 | +3.12 [-0.94, +7.74] |
| DDI-V-VI | mal_sens | 207 | 207 | 54.17 | 60.42 | +6.25 [+0.00, +13.95] |
| Fitzpatrick17k | acc | 3000 | 3000 | 78.03 | 78.97 | +0.93 [-0.07, +1.93] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 78.03 | 78.97 | +0.93 [-0.07, +1.94] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 71.13 | 71.53 | +0.40 [-1.11, +1.92] |
| MedThinkVQA | acc | 720 | 720 | 43.06 | 44.03 | +0.97 [-0.56, +2.50] |
| IU-Xray | pos_f1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 10.89 | 6.33 | -4.56 [-7.85, -1.52] |
| Free diagnosis | joint all absent | 395 | 395 | 28.61 | 46.58 | +17.97 [+13.67, +22.28] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 5.57 | 22.28 | +16.71 [+12.91, +20.76] |
| Free diagnosis | joint | 395 | 395 | 39.49 | 52.91 | +13.42 [+8.10, +18.48] |
| Free diagnosis | true present | 395 | 395 | 29.90 | 9.01 | -20.89 [-23.71, -18.09] |
| Free diagnosis | false present | 395 | 395 | 3.44 | 1.26 | -2.18 [-2.96, -1.42] |
| Free diagnosis | supported | 395 | 395 | 33.38 | 37.03 | +3.65 [+2.57, +4.74] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 124 | 121 | 6 | 9 | 6 | 9 | 0 | 0 | -1.75 [-6.43, +2.34] |
| I-II | 49 | 38 | 36 | 2 | 4 | 2 | 4 | 0 | 0 | -4.08 [-14.29, +6.12] |
| III-IV | 74 | 60 | 56 | 1 | 5 | 1 | 5 | 0 | 0 | -5.41 [-12.16, +0.00] |
| I-IV | 123 | 98 | 92 | 3 | 9 | 3 | 9 | 0 | 0 | -4.88 [-10.57, +0.00] |
| V-VI | 48 | 26 | 29 | 3 | 0 | 3 | 0 | 0 | 0 | +6.25 [+0.00, +14.58] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by +11.13 [+3.00, +20.53] points.

All 39,151 question IDs and prompt hashes matched within the backbone. Every invalid primary response remains a failure. The paired 10,000-replicate percentile intervals use seed 2027 and the same units as TASK-004. Derm7pt diagnosis and free traces resample cases within diagnostic classes. The checklist clusters criteria by case. SkinCon groups by image content, Fitzpatrick17k by the recorded group and IU-Xray by study. The detailed DDI analysis holds tone and class counts fixed. The primary DDI intervals resample the original cases. Descriptive intervals do not adjust for multiple comparisons or training seeds. Archive digest 5b4e80e2c2b6e8ffd16d1940691f8f3018ad9cc022733bc0bd27421eae5d61ff.

## Pair first answers and diagnostic evidence for q9_cvc_acl_1800_s1800 · 2026-12-18T23:41:36Z

The fixed comparisons use SFT, the parent at step 600 and the outcome-only policy at the same budget where applicable. The q9_cvc_acl_1800_s1800 first answer audit measured Joint 208/395 and true present 62/699. 0/395 responses repeated a concept. No repeated claim increased coverage.

| Run | Correct | Valid | Joint | True + | False + | True − | False − | Conflict | Repeated responses | Extra claims | Repeated same sign |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_sft_acl_v1 | 280 | 395 | 140 | 136 | 37 | 747 | 265 | 0 | 0 | 0 | 0 |
| q9_cvc_acl_v4 | 301 | 395 | 218 | 70 | 34 | 953 | 128 | 0 | 0 | 0 | 0 |
| q9_outcome_acl_1800_s1800 | 299 | 395 | 160 | 167 | 50 | 746 | 222 | 0 | 0 | 0 | 0 |
| q9_cvc_acl_1800_s1800 | 299 | 395 | 208 | 62 | 30 | 957 | 136 | 0 | 0 | 0 | 0 |

Joint requires a correct diagnosis, a valid structured trace and at least three distinct supported criteria with no malformed, unknown, conflicting or contradicted criterion. Coverage counts positive checklist entries across all cases. A trace may repeat a correct concept without contributing a second distinct criterion. The repeated-response column ignores polarity, normalizes Unicode and collapses whitespace. The final column uses the original signed counting rule. These measures concern the consistency of generated answers and evidence. Clinical safety was not assessed.

### Decomposition of Joint and positive evidence

| Run | Joint | With true positive | Absence only | Absence only despite positive findings | True positives in trace | Direct true positives | Shared positives |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_sft_acl_v1 | 140 | 25 | 115 | 25 | 136 | 236 | 116 |
| q9_cvc_acl_v4 | 218 | 31 | 187 | 86 | 70 | 339 | 67 |
| q9_outcome_acl_1800_s1800 | 160 | 37 | 123 | 29 | 167 | 421 | 165 |
| q9_cvc_acl_1800_s1800 | 208 | 25 | 183 | 86 | 62 | 325 | 60 |

Joint counts use 395 diagnosis cases. Direct and traced positives use 699 annotated positive criteria. The first two evidence columns after Joint are disjoint. Their sum must equal Joint. Decomposition SHA-256 262b52c4c29195854d9fd35a61065bb94f0ed253a3fd02d221588b172ef85b8d.

### q9_cvc_acl_1800_s1800 minus q9_sft_acl_v1

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 44.28 | 59.87 | +15.59 [+8.69, +22.65] |
| Derm7pt | mal_sens | 395 | 395 | 53.47 | 62.38 | +8.91 [+1.98, +15.84] |
| Derm7pt | acc | 395 | 395 | 70.89 | 75.70 | +4.81 [+1.77, +7.85] |
| Derm7pt | macro_f1 | 395 | 395 | 44.54 | 58.21 | +13.67 [+6.60, +20.92] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 47.87 | 57.52 | +9.65 [+6.46, +13.02] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 97.53 | 94.87 | -2.66 [-3.46, -1.92] |
| SkinCon | pos_f1 | 31008 | 644 | 62.30 | 62.93 | +0.63 [-0.13, +1.38] |
| SkinCon | neg_spec | 31008 | 644 | 94.42 | 94.28 | -0.14 [-0.32, +0.03] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 64.52 | 65.56 | +1.04 [+0.28, +1.80] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.42 | 93.46 | +0.04 [-0.15, +0.24] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 30.95 | 31.22 | +0.27 [-2.67, +3.43] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 98.06 | 97.25 | -0.81 [-1.08, -0.55] |
| DDI | acc | 656 | 656 | 50.91 | 56.71 | +5.79 [+2.44, +8.99] |
| DDI | bacc | 656 | 656 | 59.23 | 61.64 | +2.40 [-1.15, +5.88] |
| DDI | mal_sens | 656 | 656 | 76.61 | 71.93 | -4.68 [-10.62, +1.13] |
| DDI-V-VI | acc | 207 | 207 | 46.86 | 52.17 | +5.31 [-0.48, +11.11] |
| DDI-V-VI | bacc | 207 | 207 | 55.23 | 54.32 | -0.90 [-7.93, +6.13] |
| DDI-V-VI | mal_sens | 207 | 207 | 70.83 | 58.33 | -12.50 [-25.00, +0.00] |
| Fitzpatrick17k | acc | 3000 | 3000 | 74.77 | 78.83 | +4.07 [+2.70, +5.43] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 74.77 | 78.83 | +4.07 [+2.71, +5.43] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 73.07 | 72.67 | -0.40 [-2.32, +1.51] |
| MedThinkVQA | acc | 720 | 720 | 42.64 | 43.75 | +1.11 [-0.69, +2.92] |
| IU-Xray | pos_f1 | 607 | 338 | 86.67 | 86.02 | -0.65 [-4.48, +2.98] |
| IU-Xray | neg_spec | 607 | 338 | 100.00 | 99.64 | -0.36 [-0.91, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 6.33 | 6.33 | +0.00 [-2.78, +2.78] |
| Free diagnosis | joint all absent | 395 | 395 | 29.11 | 46.33 | +17.22 [+12.91, +21.52] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 6.33 | 21.77 | +15.44 [+11.65, +19.24] |
| Free diagnosis | joint | 395 | 395 | 35.44 | 52.66 | +17.22 [+12.15, +22.28] |
| Free diagnosis | true present | 395 | 395 | 19.46 | 8.87 | -10.59 [-13.03, -8.19] |
| Free diagnosis | false present | 395 | 395 | 1.79 | 1.45 | -0.34 [-1.01, +0.34] |
| Free diagnosis | supported | 395 | 395 | 31.93 | 36.85 | +4.92 [+3.83, +6.00] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 131 | 123 | 9 | 17 | 9 | 17 | 0 | 0 | -4.68 [-10.53, +1.17] |
| I-II | 49 | 39 | 37 | 1 | 3 | 1 | 3 | 0 | 0 | -4.08 [-12.24, +4.08] |
| III-IV | 74 | 58 | 58 | 6 | 6 | 6 | 6 | 0 | 0 | +0.00 [-9.46, +9.46] |
| I-IV | 123 | 97 | 95 | 7 | 9 | 7 | 9 | 0 | 0 | -1.63 [-8.13, +4.88] |
| V-VI | 48 | 34 | 28 | 2 | 8 | 2 | 8 | 0 | 0 | -12.50 [-25.00, +0.00] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -10.87 [-24.90, +2.79] points.

### q9_cvc_acl_1800_s1800 minus q9_cvc_acl_v4

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 60.73 | 59.87 | -0.86 [-3.82, +2.38] |
| Derm7pt | mal_sens | 395 | 395 | 62.38 | 62.38 | +0.00 [+0.00, +0.00] |
| Derm7pt | acc | 395 | 395 | 76.20 | 75.70 | -0.51 [-2.03, +1.01] |
| Derm7pt | macro_f1 | 395 | 395 | 58.18 | 58.21 | +0.03 [-3.05, +3.84] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 57.75 | 57.52 | -0.23 [-2.02, +1.54] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 93.42 | 94.87 | +1.45 [+0.72, +2.21] |
| SkinCon | pos_f1 | 31008 | 644 | 62.85 | 62.93 | +0.07 [-0.44, +0.59] |
| SkinCon | neg_spec | 31008 | 644 | 94.36 | 94.28 | -0.08 [-0.20, +0.04] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 65.56 | 65.56 | +0.00 [-0.52, +0.53] |
| SkinCon_seen | neg_spec | 24548 | 644 | 93.52 | 93.46 | -0.05 [-0.19, +0.09] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 29.01 | 31.22 | +2.21 [-0.32, +4.99] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.41 | 97.25 | -0.16 [-0.38, +0.06] |
| DDI | acc | 656 | 656 | 63.57 | 56.71 | -6.86 [-9.60, -4.27] |
| DDI | bacc | 656 | 656 | 64.95 | 61.64 | -3.31 [-5.96, -0.56] |
| DDI | mal_sens | 656 | 656 | 67.84 | 71.93 | +4.09 [+0.00, +8.62] |
| DDI-V-VI | acc | 207 | 207 | 62.32 | 52.17 | -10.14 [-15.46, -4.83] |
| DDI-V-VI | bacc | 207 | 207 | 58.02 | 54.32 | -3.69 [-9.21, +2.16] |
| DDI-V-VI | mal_sens | 207 | 207 | 50.00 | 58.33 | +8.33 [+0.00, +18.37] |
| Fitzpatrick17k | acc | 3000 | 3000 | 78.27 | 78.83 | +0.57 [-0.47, +1.57] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 78.27 | 78.83 | +0.57 [-0.45, +1.58] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 70.40 | 72.67 | +2.27 [+0.73, +3.83] |
| MedThinkVQA | acc | 720 | 720 | 45.14 | 43.75 | -1.39 [-2.92, +0.14] |
| IU-Xray | pos_f1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 7.85 | 6.33 | -1.52 [-3.04, -0.25] |
| Free diagnosis | joint all absent | 395 | 395 | 47.34 | 46.33 | -1.01 [-2.53, +0.51] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 21.77 | 21.77 | +0.00 [-1.01, +1.01] |
| Free diagnosis | joint | 395 | 395 | 55.19 | 52.66 | -2.53 [-4.56, -0.51] |
| Free diagnosis | true present | 395 | 395 | 10.01 | 8.87 | -1.14 [-1.98, -0.43] |
| Free diagnosis | false present | 395 | 395 | 1.65 | 1.45 | -0.19 [-0.49, +0.10] |
| Free diagnosis | supported | 395 | 395 | 37.00 | 36.85 | -0.14 [-0.47, +0.14] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 116 | 123 | 11 | 4 | 11 | 4 | 0 | 0 | +4.09 [+0.00, +8.77] |
| I-II | 49 | 36 | 37 | 2 | 1 | 2 | 1 | 0 | 0 | +2.04 [-4.08, +8.16] |
| III-IV | 74 | 56 | 58 | 4 | 2 | 4 | 2 | 0 | 0 | +2.70 [-4.05, +9.46] |
| I-IV | 123 | 92 | 95 | 6 | 3 | 6 | 3 | 0 | 0 | +2.44 [-2.44, +7.32] |
| V-VI | 48 | 24 | 28 | 5 | 1 | 5 | 1 | 0 | 0 | +8.33 [+0.00, +18.75] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by +5.89 [-4.53, +16.77] points.

### q9_cvc_acl_1800_s1800 minus q9_outcome_acl_1800_s1800

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 59.86 | 59.87 | +0.02 [-4.08, +3.94] |
| Derm7pt | mal_sens | 395 | 395 | 60.40 | 62.38 | +1.98 [-1.98, +5.94] |
| Derm7pt | acc | 395 | 395 | 75.70 | 75.70 | +0.00 [-1.77, +1.77] |
| Derm7pt | macro_f1 | 395 | 395 | 57.11 | 58.21 | +1.11 [-2.66, +5.25] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 63.64 | 57.52 | -6.12 [-8.96, -3.45] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 90.17 | 94.87 | +4.70 [+3.65, +5.76] |
| SkinCon | pos_f1 | 31008 | 644 | 64.35 | 62.93 | -1.42 [-2.06, -0.80] |
| SkinCon | neg_spec | 31008 | 644 | 95.02 | 94.28 | -0.73 [-0.87, -0.59] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 66.99 | 65.56 | -1.43 [-2.09, -0.79] |
| SkinCon_seen | neg_spec | 24548 | 644 | 94.30 | 93.46 | -0.84 [-1.00, -0.68] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 32.12 | 31.22 | -0.90 [-2.83, +1.16] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.60 | 97.25 | -0.35 [-0.57, -0.14] |
| DDI | acc | 656 | 656 | 60.06 | 56.71 | -3.35 [-6.10, -0.76] |
| DDI | bacc | 656 | 656 | 64.66 | 61.64 | -3.03 [-6.15, -0.11] |
| DDI | mal_sens | 656 | 656 | 74.27 | 71.93 | -2.34 [-7.60, +2.63] |
| DDI-V-VI | acc | 207 | 207 | 56.52 | 52.17 | -4.35 [-9.66, +0.48] |
| DDI-V-VI | bacc | 207 | 207 | 57.15 | 54.32 | -2.83 [-9.17, +3.53] |
| DDI-V-VI | mal_sens | 207 | 207 | 58.33 | 58.33 | +0.00 [-11.36, +11.63] |
| Fitzpatrick17k | acc | 3000 | 3000 | 78.30 | 78.83 | +0.53 [-0.47, +1.57] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 78.30 | 78.83 | +0.53 [-0.47, +1.56] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 71.27 | 72.67 | +1.40 [-0.07, +2.87] |
| MedThinkVQA | acc | 720 | 720 | 42.36 | 43.75 | +1.39 [-0.28, +3.06] |
| IU-Xray | pos_f1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 9.37 | 6.33 | -3.04 [-6.08, +0.00] |
| Free diagnosis | joint all absent | 395 | 395 | 31.14 | 46.33 | +15.19 [+10.63, +19.49] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 7.34 | 21.77 | +14.43 [+10.38, +18.48] |
| Free diagnosis | joint | 395 | 395 | 40.51 | 52.66 | +12.15 [+6.84, +17.22] |
| Free diagnosis | true present | 395 | 395 | 23.89 | 8.87 | -15.02 [-17.86, -12.20] |
| Free diagnosis | false present | 395 | 395 | 2.42 | 1.45 | -0.97 [-1.67, -0.25] |
| Free diagnosis | supported | 395 | 395 | 33.02 | 36.85 | +3.83 [+2.75, +4.92] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 127 | 123 | 8 | 12 | 8 | 12 | 0 | 0 | -2.34 [-7.60, +2.92] |
| I-II | 49 | 38 | 37 | 2 | 3 | 2 | 3 | 0 | 0 | -2.04 [-12.24, +6.12] |
| III-IV | 74 | 61 | 58 | 2 | 5 | 2 | 5 | 0 | 0 | -4.05 [-10.81, +2.70] |
| I-IV | 123 | 99 | 95 | 4 | 8 | 4 | 8 | 0 | 0 | -3.25 [-8.94, +2.44] |
| V-VI | 48 | 28 | 28 | 4 | 4 | 4 | 4 | 0 | 0 | +0.00 [-10.42, +12.50] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by +3.25 [-9.25, +16.57] points.

All 39,151 question IDs and prompt hashes matched within the backbone. Every invalid primary response remains a failure. The paired 10,000-replicate percentile intervals use seed 2027 and the same units as TASK-004. Derm7pt diagnosis and free traces resample cases within diagnostic classes. The checklist clusters criteria by case. SkinCon groups by image content, Fitzpatrick17k by the recorded group and IU-Xray by study. The detailed DDI analysis holds tone and class counts fixed. The primary DDI intervals resample the original cases. Descriptive intervals do not adjust for multiple comparisons or training seeds. Archive digest cebb59eb5ffe91e4a3f7a308ad59934cffa18d5e2c8b88825b773333f9443e94.
