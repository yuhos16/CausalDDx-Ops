# TASK-011 · Pair first answers and diagnostic evidence for mg4_outcome_acl_1800_s1200

## Pair first answers and diagnostic evidence for mg4_outcome_acl_1800_s1200 · 2026-12-18T23:55:25Z

The fixed comparisons use SFT, the parent at step 600 and the outcome-only policy at the same budget where applicable. The mg4_outcome_acl_1800_s1200 first answer audit measured Joint 151/395 and true present 159/699. 0/395 responses repeated a concept. No repeated claim increased coverage.

| Run | Correct | Valid | Joint | True + | False + | True − | False − | Conflict | Repeated responses | Extra claims | Repeated same sign |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_sft_acl_v2 | 253 | 395 | 144 | 95 | 42 | 847 | 195 | 0 | 1 | 1 | 1 |
| mg4_outcome_acl_v2 | 275 | 395 | 144 | 125 | 95 | 818 | 143 | 0 | 0 | 0 | 0 |
| mg4_outcome_acl_1800_s1200 | 278 | 395 | 151 | 159 | 79 | 779 | 135 | 0 | 0 | 0 | 0 |

Joint requires a correct diagnosis, a valid structured trace and at least three distinct supported criteria with no malformed, unknown, conflicting or contradicted criterion. Coverage counts positive checklist entries across all cases. A trace may repeat a correct concept without contributing a second distinct criterion. The repeated-response column ignores polarity, normalizes Unicode and collapses whitespace. The final column uses the original signed counting rule. These measures concern the consistency of generated answers and evidence. Clinical safety was not assessed.

### Decomposition of Joint and positive evidence

| Run | Joint | With true positive | Absence only | Absence only despite positive findings | True positives in trace | Direct true positives | Shared positives |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_sft_acl_v2 | 144 | 13 | 131 | 41 | 95 | 267 | 93 |
| mg4_outcome_acl_v2 | 144 | 27 | 117 | 30 | 125 | 328 | 106 |
| mg4_outcome_acl_1800_s1200 | 151 | 33 | 118 | 33 | 159 | 309 | 137 |

Joint counts use 395 diagnosis cases. Direct and traced positives use 699 annotated positive criteria. The first two evidence columns after Joint are disjoint. Their sum must equal Joint. Decomposition SHA-256 5d1e50c90a0e8e472a0053100a6dd0704e0e6dd54f735e9b62412fc982280dd7.

### mg4_outcome_acl_1800_s1200 minus mg4_sft_acl_v2

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 43.96 | 53.01 | +9.05 [+1.76, +16.22] |
| Derm7pt | mal_sens | 395 | 395 | 22.77 | 50.50 | +27.72 [+19.80, +36.63] |
| Derm7pt | acc | 395 | 395 | 64.05 | 70.38 | +6.33 [+3.04, +9.62] |
| Derm7pt | macro_f1 | 395 | 395 | 38.13 | 53.18 | +15.05 [+8.10, +21.81] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 48.59 | 54.02 | +5.43 [+2.33, +8.70] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 93.56 | 93.42 | -0.15 [-1.22, +0.93] |
| SkinCon | pos_f1 | 31008 | 644 | 56.60 | 63.00 | +6.40 [+5.54, +7.29] |
| SkinCon | neg_spec | 31008 | 644 | 92.35 | 95.03 | +2.69 [+2.48, +2.90] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 60.47 | 66.25 | +5.78 [+4.96, +6.60] |
| SkinCon_seen | neg_spec | 24548 | 644 | 91.77 | 94.38 | +2.62 [+2.40, +2.83] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 21.50 | 23.50 | +2.00 [-2.03, +5.73] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 94.43 | 97.38 | +2.94 [+2.41, +3.50] |
| DDI | acc | 656 | 656 | 61.28 | 65.85 | +4.57 [+0.91, +8.08] |
| DDI | bacc | 656 | 656 | 59.24 | 63.28 | +4.04 [-0.28, +8.32] |
| DDI | mal_sens | 656 | 656 | 54.97 | 57.89 | +2.92 [-4.55, +10.53] |
| DDI-V-VI | acc | 207 | 207 | 59.90 | 61.35 | +1.45 [-4.83, +7.73] |
| DDI-V-VI | bacc | 207 | 207 | 57.90 | 55.21 | -2.69 [-11.29, +5.78] |
| DDI-V-VI | mal_sens | 207 | 207 | 54.17 | 43.75 | -10.42 [-26.53, +5.13] |
| Fitzpatrick17k | acc | 3000 | 3000 | 72.37 | 78.00 | +5.63 [+4.17, +7.13] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 72.37 | 78.00 | +5.63 [+4.18, +7.10] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 68.53 | 70.20 | +1.67 [-0.47, +3.78] |
| MedThinkVQA | acc | 720 | 720 | 44.17 | 44.31 | +0.14 [-1.94, +2.22] |
| IU-Xray | pos_f1 | 607 | 338 | 85.11 | 84.21 | -0.90 [-5.06, +2.67] |
| IU-Xray | neg_spec | 607 | 338 | 99.46 | 99.28 | -0.18 [-0.55, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 3.29 | 8.35 | +5.06 [+2.78, +7.34] |
| Free diagnosis | joint all absent | 395 | 395 | 33.16 | 29.87 | -3.29 [-6.33, -0.25] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 10.38 | 8.35 | -2.03 [-4.30, +0.25] |
| Free diagnosis | joint | 395 | 395 | 36.46 | 38.23 | +1.77 [-2.03, +5.57] |
| Free diagnosis | true present | 395 | 395 | 13.59 | 22.75 | +9.16 [+6.66, +11.76] |
| Free diagnosis | false present | 395 | 395 | 2.03 | 3.82 | +1.79 [+1.11, +2.53] |
| Free diagnosis | supported | 395 | 395 | 34.07 | 33.92 | -0.14 [-1.05, +0.72] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 94 | 99 | 24 | 19 | 24 | 19 | 0 | 0 | +2.92 [-4.11, +10.53] |
| I-II | 49 | 21 | 27 | 9 | 3 | 9 | 3 | 0 | 0 | +12.24 [+0.00, +24.49] |
| III-IV | 74 | 47 | 51 | 10 | 6 | 10 | 6 | 0 | 0 | +5.41 [-5.41, +16.22] |
| I-IV | 123 | 68 | 78 | 19 | 9 | 19 | 9 | 0 | 0 | +8.13 [+0.00, +16.26] |
| V-VI | 48 | 26 | 21 | 5 | 10 | 5 | 10 | 0 | 0 | -10.42 [-25.00, +6.25] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -18.55 [-36.48, -0.61] points.

### mg4_outcome_acl_1800_s1200 minus mg4_outcome_acl_v2

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 55.62 | 53.01 | -2.61 [-6.79, +0.85] |
| Derm7pt | mal_sens | 395 | 395 | 52.48 | 50.50 | -1.98 [-5.94, +1.98] |
| Derm7pt | acc | 395 | 395 | 69.62 | 70.38 | +0.76 [-1.01, +2.78] |
| Derm7pt | macro_f1 | 395 | 395 | 54.40 | 53.18 | -1.22 [-5.19, +2.03] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 54.26 | 54.02 | -0.24 [-2.21, +1.72] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 91.19 | 93.42 | +2.23 [+1.40, +3.11] |
| SkinCon | pos_f1 | 31008 | 644 | 59.97 | 63.00 | +3.03 [+2.35, +3.70] |
| SkinCon | neg_spec | 31008 | 644 | 93.55 | 95.03 | +1.48 [+1.33, +1.63] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 62.92 | 66.25 | +3.33 [+2.68, +3.98] |
| SkinCon_seen | neg_spec | 24548 | 644 | 92.70 | 94.38 | +1.69 [+1.52, +1.85] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 25.85 | 23.50 | -2.35 [-5.68, +0.63] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 96.64 | 97.38 | +0.73 [+0.33, +1.13] |
| DDI | acc | 656 | 656 | 66.16 | 65.85 | -0.30 [-2.74, +2.13] |
| DDI | bacc | 656 | 656 | 61.97 | 63.28 | +1.31 [-1.43, +4.11] |
| DDI | mal_sens | 656 | 656 | 53.22 | 57.89 | +4.68 [+0.00, +9.57] |
| DDI-V-VI | acc | 207 | 207 | 64.25 | 61.35 | -2.90 [-7.25, +1.45] |
| DDI-V-VI | bacc | 207 | 207 | 54.91 | 55.21 | +0.29 [-4.79, +5.59] |
| DDI-V-VI | mal_sens | 207 | 207 | 37.50 | 43.75 | +6.25 [-2.27, +15.69] |
| Fitzpatrick17k | acc | 3000 | 3000 | 76.77 | 78.00 | +1.23 [+0.30, +2.13] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 76.77 | 78.00 | +1.23 [+0.31, +2.15] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 66.47 | 70.20 | +3.73 [+2.27, +5.21] |
| MedThinkVQA | acc | 720 | 720 | 44.31 | 44.31 | +0.00 [-1.11, +1.11] |
| IU-Xray | pos_f1 | 607 | 338 | 83.33 | 84.21 | +0.88 [+0.00, +3.03] |
| IU-Xray | neg_spec | 607 | 338 | 99.10 | 99.28 | +0.18 [+0.00, +0.56] |
| Free diagnosis | joint with positive | 395 | 395 | 6.84 | 8.35 | +1.52 [-1.01, +3.80] |
| Free diagnosis | joint all absent | 395 | 395 | 29.62 | 29.87 | +0.25 [-2.78, +3.29] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 7.59 | 8.35 | +0.76 [-1.52, +3.29] |
| Free diagnosis | joint | 395 | 395 | 36.46 | 38.23 | +1.77 [-1.77, +5.57] |
| Free diagnosis | true present | 395 | 395 | 17.88 | 22.75 | +4.86 [+2.90, +6.82] |
| Free diagnosis | false present | 395 | 395 | 4.60 | 3.82 | -0.77 [-1.48, -0.09] |
| Free diagnosis | supported | 395 | 395 | 34.10 | 33.92 | -0.18 [-0.94, +0.54] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 91 | 99 | 13 | 5 | 13 | 5 | 0 | 0 | +4.68 [+0.00, +9.36] |
| I-II | 49 | 24 | 27 | 5 | 2 | 5 | 2 | 0 | 0 | +6.12 [-4.08, +16.33] |
| III-IV | 74 | 49 | 51 | 4 | 2 | 4 | 2 | 0 | 0 | +2.70 [-4.05, +9.46] |
| I-IV | 123 | 73 | 78 | 9 | 4 | 9 | 4 | 0 | 0 | +4.07 [-1.63, +9.76] |
| V-VI | 48 | 18 | 21 | 4 | 1 | 4 | 1 | 0 | 0 | +6.25 [-2.08, +14.58] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by +2.18 [-7.78, +12.96] points.

All 39,151 question IDs and prompt hashes matched within the backbone. Every invalid primary response remains a failure. The paired 10,000-replicate percentile intervals use seed 2027 and the same units as TASK-004. Derm7pt diagnosis and free traces resample cases within diagnostic classes. The checklist clusters criteria by case. SkinCon groups by image content, Fitzpatrick17k by the recorded group and IU-Xray by study. The detailed DDI analysis holds tone and class counts fixed. The primary DDI intervals resample the original cases. Descriptive intervals do not adjust for multiple comparisons or training seeds. Archive digest cd28429c1cad0d7a923d6b32b40b70ea9b79722f17100babe87ba5e2262985d0.

## Pair first answers and diagnostic evidence for mg4_outcome_acl_1800_s1800 · 2026-12-19T00:09:35Z

The fixed comparisons use SFT, the parent at step 600 and the outcome-only policy at the same budget where applicable. The mg4_outcome_acl_1800_s1800 first answer audit measured Joint 149/395 and true present 140/699. 0/395 responses repeated a concept. No repeated claim increased coverage.

| Run | Correct | Valid | Joint | True + | False + | True − | False − | Conflict | Repeated responses | Extra claims | Repeated same sign |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_sft_acl_v2 | 253 | 395 | 144 | 95 | 42 | 847 | 195 | 0 | 1 | 1 | 1 |
| mg4_outcome_acl_v2 | 275 | 395 | 144 | 125 | 95 | 818 | 143 | 0 | 0 | 0 | 0 |
| mg4_outcome_acl_1800_s1800 | 279 | 395 | 149 | 140 | 68 | 814 | 154 | 0 | 0 | 0 | 0 |

Joint requires a correct diagnosis, a valid structured trace and at least three distinct supported criteria with no malformed, unknown, conflicting or contradicted criterion. Coverage counts positive checklist entries across all cases. A trace may repeat a correct concept without contributing a second distinct criterion. The repeated-response column ignores polarity, normalizes Unicode and collapses whitespace. The final column uses the original signed counting rule. These measures concern the consistency of generated answers and evidence. Clinical safety was not assessed.

### Decomposition of Joint and positive evidence

| Run | Joint | With true positive | Absence only | Absence only despite positive findings | True positives in trace | Direct true positives | Shared positives |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_sft_acl_v2 | 144 | 13 | 131 | 41 | 95 | 267 | 93 |
| mg4_outcome_acl_v2 | 144 | 27 | 117 | 30 | 125 | 328 | 106 |
| mg4_outcome_acl_1800_s1800 | 149 | 31 | 118 | 31 | 140 | 317 | 122 |

Joint counts use 395 diagnosis cases. Direct and traced positives use 699 annotated positive criteria. The first two evidence columns after Joint are disjoint. Their sum must equal Joint. Decomposition SHA-256 d1e5d0c7abc7ee33d7041e1034b3ca446f68943e25995aa0e0aae24962208905.

### mg4_outcome_acl_1800_s1800 minus mg4_sft_acl_v2

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 43.96 | 56.36 | +12.41 [+6.25, +18.62] |
| Derm7pt | mal_sens | 395 | 395 | 22.77 | 57.43 | +34.65 [+25.74, +43.56] |
| Derm7pt | acc | 395 | 395 | 64.05 | 70.63 | +6.58 [+3.03, +10.13] |
| Derm7pt | macro_f1 | 395 | 395 | 38.13 | 54.12 | +15.99 [+9.56, +22.55] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 48.59 | 53.82 | +5.23 [+2.17, +8.41] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 93.56 | 92.16 | -1.40 [-2.48, -0.29] |
| SkinCon | pos_f1 | 31008 | 644 | 56.60 | 58.45 | +1.85 [+1.12, +2.56] |
| SkinCon | neg_spec | 31008 | 644 | 92.35 | 93.16 | +0.82 [+0.63, +1.01] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 60.47 | 62.82 | +2.35 [+1.64, +3.06] |
| SkinCon_seen | neg_spec | 24548 | 644 | 91.77 | 92.72 | +0.95 [+0.75, +1.15] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 21.50 | 18.12 | -3.39 [-6.46, -0.44] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 94.43 | 94.77 | +0.33 [-0.18, +0.85] |
| DDI | acc | 656 | 656 | 61.28 | 66.46 | +5.18 [+1.68, +8.69] |
| DDI | bacc | 656 | 656 | 59.24 | 62.74 | +3.51 [-0.65, +7.62] |
| DDI | mal_sens | 656 | 656 | 54.97 | 54.97 | +0.00 [-7.26, +7.27] |
| DDI-V-VI | acc | 207 | 207 | 59.90 | 63.77 | +3.86 [-2.42, +10.14] |
| DDI-V-VI | bacc | 207 | 207 | 57.90 | 56.05 | -1.85 [-10.49, +6.96] |
| DDI-V-VI | mal_sens | 207 | 207 | 54.17 | 41.67 | -12.50 [-28.57, +3.92] |
| Fitzpatrick17k | acc | 3000 | 3000 | 72.37 | 76.70 | +4.33 [+2.83, +5.83] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 72.37 | 76.70 | +4.33 [+2.85, +5.79] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 68.53 | 66.33 | -2.20 [-4.35, -0.07] |
| MedThinkVQA | acc | 720 | 720 | 44.17 | 42.92 | -1.25 [-3.33, +0.83] |
| IU-Xray | pos_f1 | 607 | 338 | 85.11 | 84.54 | -0.57 [-4.13, +2.91] |
| IU-Xray | neg_spec | 607 | 338 | 99.46 | 99.10 | -0.36 [-0.91, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 3.29 | 7.85 | +4.56 [+2.03, +7.09] |
| Free diagnosis | joint all absent | 395 | 395 | 33.16 | 29.87 | -3.29 [-6.08, -0.51] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 10.38 | 7.85 | -2.53 [-4.81, -0.25] |
| Free diagnosis | joint | 395 | 395 | 36.46 | 37.72 | +1.27 [-2.28, +5.06] |
| Free diagnosis | true present | 395 | 395 | 13.59 | 20.03 | +6.44 [+4.14, +8.77] |
| Free diagnosis | false present | 395 | 395 | 2.03 | 3.29 | +1.26 [+0.62, +1.93] |
| Free diagnosis | supported | 395 | 395 | 34.07 | 34.50 | +0.43 [-0.36, +1.19] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 94 | 94 | 20 | 20 | 20 | 20 | 0 | 0 | +0.00 [-7.02, +7.02] |
| I-II | 49 | 21 | 26 | 8 | 3 | 8 | 3 | 0 | 0 | +10.20 [-2.04, +22.45] |
| III-IV | 74 | 47 | 48 | 7 | 6 | 7 | 6 | 0 | 0 | +1.35 [-8.11, +10.81] |
| I-IV | 123 | 68 | 74 | 15 | 9 | 15 | 9 | 0 | 0 | +4.88 [-2.46, +13.01] |
| V-VI | 48 | 26 | 20 | 5 | 11 | 5 | 11 | 0 | 0 | -12.50 [-29.17, +4.17] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -17.38 [-35.57, +0.56] points.

### mg4_outcome_acl_1800_s1800 minus mg4_outcome_acl_v2

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 55.62 | 56.36 | +0.74 [-4.22, +5.87] |
| Derm7pt | mal_sens | 395 | 395 | 52.48 | 57.43 | +4.95 [+0.00, +10.89] |
| Derm7pt | acc | 395 | 395 | 69.62 | 70.63 | +1.01 [-1.27, +3.54] |
| Derm7pt | macro_f1 | 395 | 395 | 54.40 | 54.12 | -0.29 [-5.35, +4.48] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 54.26 | 53.82 | -0.44 [-2.45, +1.61] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 91.19 | 92.16 | +0.97 [+0.10, +1.89] |
| SkinCon | pos_f1 | 31008 | 644 | 59.97 | 58.45 | -1.53 [-2.11, -0.93] |
| SkinCon | neg_spec | 31008 | 644 | 93.55 | 93.16 | -0.39 [-0.54, -0.24] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 62.92 | 62.82 | -0.10 [-0.65, +0.46] |
| SkinCon_seen | neg_spec | 24548 | 644 | 92.70 | 92.72 | +0.02 [-0.12, +0.17] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 25.85 | 18.12 | -7.73 [-10.52, -5.22] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 96.64 | 94.77 | -1.88 [-2.34, -1.43] |
| DDI | acc | 656 | 656 | 66.16 | 66.46 | +0.30 [-1.98, +2.59] |
| DDI | bacc | 656 | 656 | 61.97 | 62.74 | +0.77 [-1.82, +3.39] |
| DDI | mal_sens | 656 | 656 | 53.22 | 54.97 | +1.75 [-2.63, +6.19] |
| DDI-V-VI | acc | 207 | 207 | 64.25 | 63.77 | -0.48 [-4.35, +3.38] |
| DDI-V-VI | bacc | 207 | 207 | 54.91 | 56.05 | +1.14 [-2.26, +5.07] |
| DDI-V-VI | mal_sens | 207 | 207 | 37.50 | 41.67 | +4.17 [+0.00, +10.81] |
| Fitzpatrick17k | acc | 3000 | 3000 | 76.77 | 76.70 | -0.07 [-0.97, +0.87] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 76.77 | 76.70 | -0.07 [-0.97, +0.85] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 66.47 | 66.33 | -0.13 [-1.59, +1.32] |
| MedThinkVQA | acc | 720 | 720 | 44.31 | 42.92 | -1.39 [-2.92, +0.14] |
| IU-Xray | pos_f1 | 607 | 338 | 83.33 | 84.54 | +1.20 [+0.00, +4.27] |
| IU-Xray | neg_spec | 607 | 338 | 99.10 | 99.10 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 6.84 | 7.85 | +1.01 [-1.01, +3.04] |
| Free diagnosis | joint all absent | 395 | 395 | 29.62 | 29.87 | +0.25 [-2.53, +3.04] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 7.59 | 7.85 | +0.25 [-2.03, +2.53] |
| Free diagnosis | joint | 395 | 395 | 36.46 | 37.72 | +1.27 [-2.03, +4.56] |
| Free diagnosis | true present | 395 | 395 | 17.88 | 20.03 | +2.15 [-0.14, +4.35] |
| Free diagnosis | false present | 395 | 395 | 4.60 | 3.29 | -1.31 [-2.02, -0.62] |
| Free diagnosis | supported | 395 | 395 | 34.10 | 34.50 | +0.40 [-0.33, +1.12] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 91 | 94 | 9 | 6 | 9 | 6 | 0 | 0 | +1.75 [-2.34, +6.43] |
| I-II | 49 | 24 | 26 | 5 | 3 | 5 | 3 | 0 | 0 | +4.08 [-6.12, +14.29] |
| III-IV | 74 | 49 | 48 | 2 | 3 | 2 | 3 | 0 | 0 | -1.35 [-6.76, +4.05] |
| I-IV | 123 | 73 | 74 | 7 | 6 | 7 | 6 | 0 | 0 | +0.81 [-4.88, +6.50] |
| V-VI | 48 | 18 | 20 | 2 | 0 | 2 | 0 | 0 | 0 | +4.17 [+0.00, +10.42] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by +3.35 [-4.07, +12.04] points.

All 39,151 question IDs and prompt hashes matched within the backbone. Every invalid primary response remains a failure. The paired 10,000-replicate percentile intervals use seed 2027 and the same units as TASK-004. Derm7pt diagnosis and free traces resample cases within diagnostic classes. The checklist clusters criteria by case. SkinCon groups by image content, Fitzpatrick17k by the recorded group and IU-Xray by study. The detailed DDI analysis holds tone and class counts fixed. The primary DDI intervals resample the original cases. Descriptive intervals do not adjust for multiple comparisons or training seeds. Archive digest 24cea5c30ca158b65fcf4f6b6fcb820f1116420e43b63dfe2b3e30cd6f0d45f0.

## Pair first answers and diagnostic evidence for mg4_cvc_acl_1800_s1200 · 2026-12-19T00:23:46Z

The fixed comparisons use SFT, the parent at step 600 and the outcome-only policy at the same budget where applicable. The mg4_cvc_acl_1800_s1200 first answer audit measured Joint 7/395 and true present 43/699. 0/395 responses repeated a concept. No repeated claim increased coverage.

| Run | Correct | Valid | Joint | True + | False + | True − | False − | Conflict | Repeated responses | Extra claims | Repeated same sign |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_sft_acl_v2 | 253 | 395 | 144 | 95 | 42 | 847 | 195 | 0 | 1 | 1 | 1 |
| mg4_cvc_acl_v4 | 277 | 395 | 102 | 150 | 61 | 742 | 88 | 0 | 1 | 1 | 1 |
| mg4_outcome_acl_1800_s1200 | 278 | 395 | 151 | 159 | 79 | 779 | 135 | 0 | 0 | 0 | 0 |
| mg4_cvc_acl_1800_s1200 | 278 | 395 | 7 | 43 | 24 | 669 | 66 | 0 | 0 | 0 | 0 |

Joint requires a correct diagnosis, a valid structured trace and at least three distinct supported criteria with no malformed, unknown, conflicting or contradicted criterion. Coverage counts positive checklist entries across all cases. A trace may repeat a correct concept without contributing a second distinct criterion. The repeated-response column ignores polarity, normalizes Unicode and collapses whitespace. The final column uses the original signed counting rule. These measures concern the consistency of generated answers and evidence. Clinical safety was not assessed.

### Decomposition of Joint and positive evidence

| Run | Joint | With true positive | Absence only | Absence only despite positive findings | True positives in trace | Direct true positives | Shared positives |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_sft_acl_v2 | 144 | 13 | 131 | 41 | 95 | 267 | 93 |
| mg4_cvc_acl_v4 | 102 | 57 | 45 | 13 | 150 | 302 | 131 |
| mg4_outcome_acl_1800_s1200 | 151 | 33 | 118 | 33 | 159 | 309 | 137 |
| mg4_cvc_acl_1800_s1200 | 7 | 1 | 6 | 1 | 43 | 327 | 41 |

Joint counts use 395 diagnosis cases. Direct and traced positives use 699 annotated positive criteria. The first two evidence columns after Joint are disjoint. Their sum must equal Joint. Decomposition SHA-256 fea74b60392238f622ed4af1b7195818478b8f8a153cc8761488c67c1aea0d50.

### mg4_cvc_acl_1800_s1200 minus mg4_sft_acl_v2

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 43.96 | 56.18 | +12.22 [+5.83, +18.68] |
| Derm7pt | mal_sens | 395 | 395 | 22.77 | 56.44 | +33.66 [+24.75, +42.57] |
| Derm7pt | acc | 395 | 395 | 64.05 | 70.38 | +6.33 [+2.53, +10.13] |
| Derm7pt | macro_f1 | 395 | 395 | 38.13 | 55.34 | +17.21 [+10.35, +23.94] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 48.59 | 54.68 | +6.09 [+3.47, +8.92] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 93.56 | 91.77 | -1.79 [-2.63, -1.00] |
| SkinCon | pos_f1 | 31008 | 644 | 56.60 | 56.11 | -0.49 [-1.19, +0.21] |
| SkinCon | neg_spec | 31008 | 644 | 92.35 | 92.49 | +0.14 [-0.07, +0.35] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 60.47 | 63.92 | +3.45 [+2.76, +4.11] |
| SkinCon_seen | neg_spec | 24548 | 644 | 91.77 | 93.38 | +1.62 [+1.43, +1.80] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 21.50 | 14.22 | -7.28 [-9.89, -4.69] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 94.43 | 89.25 | -5.19 [-5.90, -4.48] |
| DDI | acc | 656 | 656 | 61.28 | 68.90 | +7.62 [+3.96, +11.28] |
| DDI | bacc | 656 | 656 | 59.24 | 63.07 | +3.83 [-0.58, +8.13] |
| DDI | mal_sens | 656 | 656 | 54.97 | 50.88 | -4.09 [-11.67, +3.47] |
| DDI-V-VI | acc | 207 | 207 | 59.90 | 70.05 | +10.14 [+3.86, +16.91] |
| DDI-V-VI | bacc | 207 | 207 | 57.90 | 58.69 | +0.79 [-7.33, +8.80] |
| DDI-V-VI | mal_sens | 207 | 207 | 54.17 | 37.50 | -16.67 [-31.25, -2.17] |
| Fitzpatrick17k | acc | 3000 | 3000 | 72.37 | 77.53 | +5.17 [+3.57, +6.77] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 72.37 | 77.53 | +5.17 [+3.59, +6.75] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 68.53 | 66.00 | -2.53 [-4.85, -0.26] |
| MedThinkVQA | acc | 720 | 720 | 44.17 | 43.75 | -0.42 [-2.64, +1.81] |
| IU-Xray | pos_f1 | 607 | 338 | 85.11 | 83.87 | -1.24 [-6.52, +3.52] |
| IU-Xray | neg_spec | 607 | 338 | 99.46 | 99.46 | +0.00 [-0.54, +0.54] |
| Free diagnosis | joint with positive | 395 | 395 | 3.29 | 0.25 | -3.04 [-4.81, -1.27] |
| Free diagnosis | joint all absent | 395 | 395 | 33.16 | 1.52 | -31.65 [-35.70, -27.59] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 10.38 | 0.25 | -10.13 [-13.16, -7.34] |
| Free diagnosis | joint | 395 | 395 | 36.46 | 1.77 | -34.68 [-38.99, -30.38] |
| Free diagnosis | true present | 395 | 395 | 13.59 | 6.15 | -7.44 [-10.00, -4.87] |
| Free diagnosis | false present | 395 | 395 | 2.03 | 1.16 | -0.87 [-1.63, -0.14] |
| Free diagnosis | supported | 395 | 395 | 34.07 | 25.75 | -8.32 [-9.29, -7.34] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 94 | 87 | 19 | 26 | 19 | 26 | 0 | 0 | -4.09 [-11.70, +3.51] |
| I-II | 49 | 21 | 22 | 8 | 7 | 8 | 7 | 0 | 0 | +2.04 [-14.29, +16.33] |
| III-IV | 74 | 47 | 47 | 8 | 8 | 8 | 8 | 0 | 0 | +0.00 [-10.81, +10.81] |
| I-IV | 123 | 68 | 69 | 16 | 15 | 16 | 15 | 0 | 0 | +0.81 [-8.13, +9.76] |
| V-VI | 48 | 26 | 18 | 3 | 11 | 3 | 11 | 0 | 0 | -16.67 [-31.25, -2.08] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -17.48 [-34.50, -0.56] points.

### mg4_cvc_acl_1800_s1200 minus mg4_cvc_acl_v4

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 59.88 | 56.18 | -3.70 [-9.40, +1.48] |
| Derm7pt | mal_sens | 395 | 395 | 57.43 | 56.44 | -0.99 [-4.95, +1.98] |
| Derm7pt | acc | 395 | 395 | 70.13 | 70.38 | +0.25 [-2.03, +2.53] |
| Derm7pt | macro_f1 | 395 | 395 | 57.24 | 55.34 | -1.90 [-7.41, +3.63] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 52.39 | 54.68 | +2.30 [+0.36, +4.29] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 92.64 | 91.77 | -0.87 [-1.61, -0.14] |
| SkinCon | pos_f1 | 31008 | 644 | 49.82 | 56.11 | +6.29 [+5.61, +6.99] |
| SkinCon | neg_spec | 31008 | 644 | 89.24 | 92.49 | +3.25 [+3.03, +3.48] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 60.23 | 63.92 | +3.69 [+3.00, +4.37] |
| SkinCon_seen | neg_spec | 24548 | 644 | 91.47 | 93.38 | +1.92 [+1.73, +2.10] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 10.61 | 14.22 | +3.62 [+2.07, +5.14] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 81.17 | 89.25 | +8.08 [+7.31, +8.85] |
| DDI | acc | 656 | 656 | 68.60 | 68.90 | +0.30 [-2.13, +2.74] |
| DDI | bacc | 656 | 656 | 64.19 | 63.07 | -1.12 [-3.87, +1.62] |
| DDI | mal_sens | 656 | 656 | 54.97 | 50.88 | -4.09 [-8.75, +0.57] |
| DDI-V-VI | acc | 207 | 207 | 67.15 | 70.05 | +2.90 [-0.97, +7.25] |
| DDI-V-VI | bacc | 207 | 207 | 55.35 | 58.69 | +3.34 [-1.20, +8.43] |
| DDI-V-VI | mal_sens | 207 | 207 | 33.33 | 37.50 | +4.17 [-3.85, +12.77] |
| Fitzpatrick17k | acc | 3000 | 3000 | 76.53 | 77.53 | +1.00 [+0.13, +1.87] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 76.53 | 77.53 | +1.00 [+0.13, +1.87] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 65.20 | 66.00 | +0.80 [-0.53, +2.07] |
| MedThinkVQA | acc | 720 | 720 | 44.44 | 43.75 | -0.69 [-2.36, +0.97] |
| IU-Xray | pos_f1 | 607 | 338 | 83.33 | 83.87 | +0.54 [-2.98, +4.05] |
| IU-Xray | neg_spec | 607 | 338 | 99.10 | 99.46 | +0.36 [+0.00, +0.91] |
| Free diagnosis | joint with positive | 395 | 395 | 14.43 | 0.25 | -14.18 [-17.47, -10.89] |
| Free diagnosis | joint all absent | 395 | 395 | 11.39 | 1.52 | -9.87 [-13.16, -6.84] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 3.29 | 0.25 | -3.04 [-4.81, -1.27] |
| Free diagnosis | joint | 395 | 395 | 25.82 | 1.77 | -24.05 [-28.35, -19.75] |
| Free diagnosis | true present | 395 | 395 | 21.46 | 6.15 | -15.31 [-17.34, -13.28] |
| Free diagnosis | false present | 395 | 395 | 2.95 | 1.16 | -1.79 [-2.45, -1.18] |
| Free diagnosis | supported | 395 | 395 | 32.26 | 25.75 | -6.51 [-7.27, -5.71] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 94 | 87 | 5 | 12 | 5 | 12 | 0 | 0 | -4.09 [-8.77, +0.58] |
| I-II | 49 | 27 | 22 | 0 | 5 | 0 | 5 | 0 | 0 | -10.20 [-18.37, -2.04] |
| III-IV | 74 | 51 | 47 | 2 | 6 | 2 | 6 | 0 | 0 | -5.41 [-13.51, +1.35] |
| I-IV | 123 | 78 | 69 | 2 | 11 | 2 | 11 | 0 | 0 | -7.32 [-13.01, -1.63] |
| V-VI | 48 | 16 | 18 | 3 | 1 | 3 | 1 | 0 | 0 | +4.17 [-4.17, +12.50] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by +11.48 [+1.98, +21.80] points.

### mg4_cvc_acl_1800_s1200 minus mg4_outcome_acl_1800_s1200

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 53.01 | 56.18 | +3.17 [-3.18, +9.74] |
| Derm7pt | mal_sens | 395 | 395 | 50.50 | 56.44 | +5.94 [+0.99, +11.88] |
| Derm7pt | acc | 395 | 395 | 70.38 | 70.38 | +0.00 [-2.78, +2.78] |
| Derm7pt | macro_f1 | 395 | 395 | 53.18 | 55.34 | +2.16 [-3.34, +7.82] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 54.02 | 54.68 | +0.66 [-1.86, +3.22] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 93.42 | 91.77 | -1.65 [-2.83, -0.53] |
| SkinCon | pos_f1 | 31008 | 644 | 63.00 | 56.11 | -6.89 [-7.71, -6.06] |
| SkinCon | neg_spec | 31008 | 644 | 95.03 | 92.49 | -2.54 [-2.76, -2.33] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 66.25 | 63.92 | -2.33 [-2.98, -1.69] |
| SkinCon_seen | neg_spec | 24548 | 644 | 94.38 | 93.38 | -1.00 [-1.17, -0.83] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 23.50 | 14.22 | -9.28 [-13.17, -5.09] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 97.38 | 89.25 | -8.13 [-8.90, -7.36] |
| DDI | acc | 656 | 656 | 65.85 | 68.90 | +3.05 [+0.15, +5.95] |
| DDI | bacc | 656 | 656 | 63.28 | 63.07 | -0.21 [-3.47, +2.94] |
| DDI | mal_sens | 656 | 656 | 57.89 | 50.88 | -7.02 [-12.66, -1.73] |
| DDI-V-VI | acc | 207 | 207 | 61.35 | 70.05 | +8.70 [+3.38, +14.01] |
| DDI-V-VI | bacc | 207 | 207 | 55.21 | 58.69 | +3.48 [-2.30, +9.00] |
| DDI-V-VI | mal_sens | 207 | 207 | 43.75 | 37.50 | -6.25 [-15.69, +2.33] |
| Fitzpatrick17k | acc | 3000 | 3000 | 78.00 | 77.53 | -0.47 [-1.57, +0.60] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 78.00 | 77.53 | -0.47 [-1.54, +0.58] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 70.20 | 66.00 | -4.20 [-5.92, -2.53] |
| MedThinkVQA | acc | 720 | 720 | 44.31 | 43.75 | -0.56 [-2.36, +1.25] |
| IU-Xray | pos_f1 | 607 | 338 | 84.21 | 83.87 | -0.34 [-4.62, +3.50] |
| IU-Xray | neg_spec | 607 | 338 | 99.28 | 99.46 | +0.18 [-0.37, +0.86] |
| Free diagnosis | joint with positive | 395 | 395 | 8.35 | 0.25 | -8.10 [-10.89, -5.57] |
| Free diagnosis | joint all absent | 395 | 395 | 29.87 | 1.52 | -28.35 [-32.66, -24.30] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 8.35 | 0.25 | -8.10 [-10.89, -5.57] |
| Free diagnosis | joint | 395 | 395 | 38.23 | 1.77 | -36.46 [-41.27, -31.65] |
| Free diagnosis | true present | 395 | 395 | 22.75 | 6.15 | -16.60 [-19.51, -13.70] |
| Free diagnosis | false present | 395 | 395 | 3.82 | 1.16 | -2.66 [-3.60, -1.76] |
| Free diagnosis | supported | 395 | 395 | 33.92 | 25.75 | -8.17 [-9.26, -7.09] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 99 | 87 | 6 | 18 | 6 | 18 | 0 | 0 | -7.02 [-12.87, -1.75] |
| I-II | 49 | 27 | 22 | 3 | 8 | 3 | 8 | 0 | 0 | -10.20 [-22.45, +2.04] |
| III-IV | 74 | 51 | 47 | 2 | 6 | 2 | 6 | 0 | 0 | -5.41 [-13.51, +1.35] |
| I-IV | 123 | 78 | 69 | 5 | 14 | 5 | 14 | 0 | 0 | -7.32 [-14.63, -0.81] |
| V-VI | 48 | 21 | 18 | 1 | 4 | 1 | 4 | 0 | 0 | -6.25 [-14.58, +2.08] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by +1.07 [-10.16, +12.09] points.

All 39,151 question IDs and prompt hashes matched within the backbone. Every invalid primary response remains a failure. The paired 10,000-replicate percentile intervals use seed 2027 and the same units as TASK-004. Derm7pt diagnosis and free traces resample cases within diagnostic classes. The checklist clusters criteria by case. SkinCon groups by image content, Fitzpatrick17k by the recorded group and IU-Xray by study. The detailed DDI analysis holds tone and class counts fixed. The primary DDI intervals resample the original cases. Descriptive intervals do not adjust for multiple comparisons or training seeds. Archive digest b15784a84fd385866a9dff033e9278c75f1bac89ccf85ecdd6034c81761c1d37.

## Pair first answers and diagnostic evidence for mg4_cvc_acl_1800_s1800 · 2026-12-19T00:37:40Z

The fixed comparisons use SFT, the parent at step 600 and the outcome-only policy at the same budget where applicable. The mg4_cvc_acl_1800_s1800 first answer audit measured Joint 8/395 and true present 15/699. 1/395 responses repeated a concept. No repeated claim increased coverage.

| Run | Correct | Valid | Joint | True + | False + | True − | False − | Conflict | Repeated responses | Extra claims | Repeated same sign |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_sft_acl_v2 | 253 | 395 | 144 | 95 | 42 | 847 | 195 | 0 | 1 | 1 | 1 |
| mg4_cvc_acl_v4 | 277 | 395 | 102 | 150 | 61 | 742 | 88 | 0 | 1 | 1 | 1 |
| mg4_outcome_acl_1800_s1800 | 279 | 395 | 149 | 140 | 68 | 814 | 154 | 0 | 0 | 0 | 0 |
| mg4_cvc_acl_1800_s1800 | 280 | 395 | 8 | 15 | 14 | 590 | 54 | 0 | 1 | 1 | 1 |

Joint requires a correct diagnosis, a valid structured trace and at least three distinct supported criteria with no malformed, unknown, conflicting or contradicted criterion. Coverage counts positive checklist entries across all cases. A trace may repeat a correct concept without contributing a second distinct criterion. The repeated-response column ignores polarity, normalizes Unicode and collapses whitespace. The final column uses the original signed counting rule. These measures concern the consistency of generated answers and evidence. Clinical safety was not assessed.

### Decomposition of Joint and positive evidence

| Run | Joint | With true positive | Absence only | Absence only despite positive findings | True positives in trace | Direct true positives | Shared positives |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_sft_acl_v2 | 144 | 13 | 131 | 41 | 95 | 267 | 93 |
| mg4_cvc_acl_v4 | 102 | 57 | 45 | 13 | 150 | 302 | 131 |
| mg4_outcome_acl_1800_s1800 | 149 | 31 | 118 | 31 | 140 | 317 | 122 |
| mg4_cvc_acl_1800_s1800 | 8 | 1 | 7 | 1 | 15 | 257 | 14 |

Joint counts use 395 diagnosis cases. Direct and traced positives use 699 annotated positive criteria. The first two evidence columns after Joint are disjoint. Their sum must equal Joint. Decomposition SHA-256 be1a618360d0b7ed6bc3305390b8aeba547f46887e3fe1b0c39be8b66e7a1df6.

### mg4_cvc_acl_1800_s1800 minus mg4_sft_acl_v2

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 43.96 | 59.27 | +15.31 [+7.91, +22.70] |
| Derm7pt | mal_sens | 395 | 395 | 22.77 | 50.50 | +27.72 [+19.80, +36.63] |
| Derm7pt | acc | 395 | 395 | 64.05 | 70.89 | +6.84 [+3.29, +10.38] |
| Derm7pt | macro_f1 | 395 | 395 | 38.13 | 57.20 | +19.07 [+12.12, +26.05] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 48.59 | 48.13 | -0.46 [-2.73, +1.78] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 93.56 | 94.58 | +1.02 [+0.29, +1.80] |
| SkinCon | pos_f1 | 31008 | 644 | 56.60 | 55.71 | -0.89 [-1.56, -0.24] |
| SkinCon | neg_spec | 31008 | 644 | 92.35 | 91.94 | -0.41 [-0.61, -0.21] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 60.47 | 61.91 | +1.43 [+0.81, +2.05] |
| SkinCon_seen | neg_spec | 24548 | 644 | 91.77 | 92.32 | +0.55 [+0.37, +0.73] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 21.50 | 17.40 | -4.10 [-6.48, -1.65] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 94.43 | 90.57 | -3.87 [-4.49, -3.24] |
| DDI | acc | 656 | 656 | 61.28 | 70.27 | +8.99 [+5.18, +12.80] |
| DDI | bacc | 656 | 656 | 59.24 | 64.94 | +5.70 [+1.13, +10.17] |
| DDI | mal_sens | 656 | 656 | 54.97 | 53.80 | -1.17 [-9.25, +6.76] |
| DDI-V-VI | acc | 207 | 207 | 59.90 | 69.57 | +9.66 [+2.90, +16.43] |
| DDI-V-VI | bacc | 207 | 207 | 57.90 | 58.37 | +0.47 [-8.07, +9.19] |
| DDI-V-VI | mal_sens | 207 | 207 | 54.17 | 37.50 | -16.67 [-32.61, +0.00] |
| Fitzpatrick17k | acc | 3000 | 3000 | 72.37 | 77.10 | +4.73 [+3.13, +6.33] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 72.37 | 77.10 | +4.73 [+3.16, +6.32] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 68.53 | 64.93 | -3.60 [-5.97, -1.31] |
| MedThinkVQA | acc | 720 | 720 | 44.17 | 43.89 | -0.28 [-2.50, +1.94] |
| IU-Xray | pos_f1 | 607 | 338 | 85.11 | 83.33 | -1.77 [-6.52, +2.24] |
| IU-Xray | neg_spec | 607 | 338 | 99.46 | 99.10 | -0.36 [-0.91, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 3.29 | 0.25 | -3.04 [-4.81, -1.27] |
| Free diagnosis | joint all absent | 395 | 395 | 33.16 | 1.77 | -31.39 [-35.70, -27.34] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 10.38 | 0.25 | -10.13 [-13.16, -7.34] |
| Free diagnosis | joint | 395 | 395 | 36.46 | 2.03 | -34.43 [-38.73, -30.13] |
| Free diagnosis | true present | 395 | 395 | 13.59 | 2.15 | -11.44 [-14.31, -8.64] |
| Free diagnosis | false present | 395 | 395 | 2.03 | 0.68 | -1.36 [-2.10, -0.63] |
| Free diagnosis | supported | 395 | 395 | 34.07 | 21.88 | -12.19 [-13.38, -10.99] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 94 | 92 | 23 | 25 | 23 | 25 | 0 | 0 | -1.17 [-9.36, +6.43] |
| I-II | 49 | 21 | 23 | 9 | 7 | 9 | 7 | 0 | 0 | +4.08 [-12.24, +20.41] |
| III-IV | 74 | 47 | 51 | 10 | 6 | 10 | 6 | 0 | 0 | +5.41 [-5.41, +16.22] |
| I-IV | 123 | 68 | 74 | 19 | 13 | 19 | 13 | 0 | 0 | +4.88 [-4.07, +13.82] |
| V-VI | 48 | 26 | 18 | 4 | 12 | 4 | 12 | 0 | 0 | -16.67 [-31.25, -2.08] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -21.54 [-39.38, -3.35] points.

### mg4_cvc_acl_1800_s1800 minus mg4_cvc_acl_v4

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 59.88 | 59.27 | -0.62 [-6.19, +4.75] |
| Derm7pt | mal_sens | 395 | 395 | 57.43 | 50.50 | -6.93 [-11.88, -2.97] |
| Derm7pt | acc | 395 | 395 | 70.13 | 70.89 | +0.76 [-1.77, +3.29] |
| Derm7pt | macro_f1 | 395 | 395 | 57.24 | 57.20 | -0.03 [-5.24, +5.13] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 52.39 | 48.13 | -4.26 [-6.57, -2.15] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 92.64 | 94.58 | +1.94 [+1.23, +2.69] |
| SkinCon | pos_f1 | 31008 | 644 | 49.82 | 55.71 | +5.89 [+5.29, +6.50] |
| SkinCon | neg_spec | 31008 | 644 | 89.24 | 91.94 | +2.70 [+2.49, +2.93] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 60.23 | 61.91 | +1.68 [+1.17, +2.19] |
| SkinCon_seen | neg_spec | 24548 | 644 | 91.47 | 92.32 | +0.85 [+0.69, +1.01] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 10.61 | 17.40 | +6.79 [+5.28, +8.36] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 81.17 | 90.57 | +9.40 [+8.61, +10.22] |
| DDI | acc | 656 | 656 | 68.60 | 70.27 | +1.68 [-0.76, +4.12] |
| DDI | bacc | 656 | 656 | 64.19 | 64.94 | +0.76 [-2.07, +3.56] |
| DDI | mal_sens | 656 | 656 | 54.97 | 53.80 | -1.17 [-6.10, +3.61] |
| DDI-V-VI | acc | 207 | 207 | 67.15 | 69.57 | +2.42 [-1.93, +6.76] |
| DDI-V-VI | bacc | 207 | 207 | 55.35 | 58.37 | +3.03 [-1.56, +8.13] |
| DDI-V-VI | mal_sens | 207 | 207 | 33.33 | 37.50 | +4.17 [-3.85, +12.77] |
| Fitzpatrick17k | acc | 3000 | 3000 | 76.53 | 77.10 | +0.57 [-0.33, +1.47] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 76.53 | 77.10 | +0.57 [-0.35, +1.49] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 65.20 | 64.93 | -0.27 [-1.65, +1.11] |
| MedThinkVQA | acc | 720 | 720 | 44.44 | 43.89 | -0.56 [-2.08, +0.97] |
| IU-Xray | pos_f1 | 607 | 338 | 83.33 | 83.33 | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.10 | 99.10 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 14.43 | 0.25 | -14.18 [-17.47, -11.14] |
| Free diagnosis | joint all absent | 395 | 395 | 11.39 | 1.77 | -9.62 [-12.91, -6.58] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 3.29 | 0.25 | -3.04 [-5.06, -1.27] |
| Free diagnosis | joint | 395 | 395 | 25.82 | 2.03 | -23.80 [-28.11, -19.49] |
| Free diagnosis | true present | 395 | 395 | 21.46 | 2.15 | -19.31 [-21.76, -16.87] |
| Free diagnosis | false present | 395 | 395 | 2.95 | 0.68 | -2.27 [-2.96, -1.65] |
| Free diagnosis | supported | 395 | 395 | 32.26 | 21.88 | -10.38 [-11.50, -9.26] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 94 | 92 | 8 | 10 | 8 | 10 | 0 | 0 | -1.17 [-5.85, +3.51] |
| I-II | 49 | 27 | 23 | 1 | 5 | 1 | 5 | 0 | 0 | -8.16 [-18.37, +0.00] |
| III-IV | 74 | 51 | 51 | 4 | 4 | 4 | 4 | 0 | 0 | +0.00 [-6.76, +8.11] |
| I-IV | 123 | 78 | 74 | 5 | 9 | 5 | 9 | 0 | 0 | -3.25 [-8.94, +2.44] |
| V-VI | 48 | 16 | 18 | 3 | 1 | 3 | 1 | 0 | 0 | +4.17 [-4.17, +12.50] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by +7.42 [-2.44, +17.73] points.

### mg4_cvc_acl_1800_s1800 minus mg4_outcome_acl_1800_s1800

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 56.36 | 59.27 | +2.90 [-3.05, +8.87] |
| Derm7pt | mal_sens | 395 | 395 | 57.43 | 50.50 | -6.93 [-11.88, -1.98] |
| Derm7pt | acc | 395 | 395 | 70.63 | 70.89 | +0.25 [-2.28, +2.53] |
| Derm7pt | macro_f1 | 395 | 395 | 54.12 | 57.20 | +3.09 [-2.77, +9.12] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 53.82 | 48.13 | -5.69 [-8.59, -2.98] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 92.16 | 94.58 | +2.42 [+1.50, +3.34] |
| SkinCon | pos_f1 | 31008 | 644 | 58.45 | 55.71 | -2.74 [-3.43, -2.02] |
| SkinCon | neg_spec | 31008 | 644 | 93.16 | 91.94 | -1.22 [-1.42, -1.02] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 62.82 | 61.91 | -0.92 [-1.56, -0.26] |
| SkinCon_seen | neg_spec | 24548 | 644 | 92.72 | 92.32 | -0.40 [-0.58, -0.22] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 18.12 | 17.40 | -0.71 [-3.57, +2.27] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 94.77 | 90.57 | -4.20 [-4.88, -3.53] |
| DDI | acc | 656 | 656 | 66.46 | 70.27 | +3.81 [+1.22, +6.40] |
| DDI | bacc | 656 | 656 | 62.74 | 64.94 | +2.20 [-0.77, +5.11] |
| DDI | mal_sens | 656 | 656 | 54.97 | 53.80 | -1.17 [-6.36, +3.87] |
| DDI-V-VI | acc | 207 | 207 | 63.77 | 69.57 | +5.80 [+0.97, +10.63] |
| DDI-V-VI | bacc | 207 | 207 | 56.05 | 58.37 | +2.32 [-3.62, +8.11] |
| DDI-V-VI | mal_sens | 207 | 207 | 41.67 | 37.50 | -4.17 [-14.58, +5.77] |
| Fitzpatrick17k | acc | 3000 | 3000 | 76.70 | 77.10 | +0.40 [-0.63, +1.43] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 76.70 | 77.10 | +0.40 [-0.65, +1.44] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 66.33 | 64.93 | -1.40 [-3.14, +0.33] |
| MedThinkVQA | acc | 720 | 720 | 42.92 | 43.89 | +0.97 [-0.97, +2.92] |
| IU-Xray | pos_f1 | 607 | 338 | 84.54 | 83.33 | -1.20 [-4.19, +0.00] |
| IU-Xray | neg_spec | 607 | 338 | 99.10 | 99.10 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 7.85 | 0.25 | -7.59 [-10.13, -5.06] |
| Free diagnosis | joint all absent | 395 | 395 | 29.87 | 1.77 | -28.10 [-32.41, -23.80] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 7.85 | 0.25 | -7.59 [-10.13, -5.06] |
| Free diagnosis | joint | 395 | 395 | 37.72 | 2.03 | -35.70 [-40.51, -30.89] |
| Free diagnosis | true present | 395 | 395 | 20.03 | 2.15 | -17.88 [-20.96, -14.92] |
| Free diagnosis | false present | 395 | 395 | 3.29 | 0.68 | -2.61 [-3.44, -1.81] |
| Free diagnosis | supported | 395 | 395 | 34.50 | 21.88 | -12.62 [-13.82, -11.39] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 94 | 92 | 9 | 11 | 9 | 11 | 0 | 0 | -1.17 [-6.43, +4.09] |
| I-II | 49 | 26 | 23 | 2 | 5 | 2 | 5 | 0 | 0 | -6.12 [-16.33, +4.08] |
| III-IV | 74 | 48 | 51 | 5 | 2 | 5 | 2 | 0 | 0 | +4.05 [-2.70, +10.81] |
| I-IV | 123 | 74 | 74 | 7 | 7 | 7 | 7 | 0 | 0 | +0.00 [-5.69, +5.69] |
| V-VI | 48 | 20 | 18 | 2 | 4 | 2 | 4 | 0 | 0 | -4.17 [-14.58, +6.25] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -4.17 [-16.21, +6.96] points.

All 39,151 question IDs and prompt hashes matched within the backbone. Every invalid primary response remains a failure. The paired 10,000-replicate percentile intervals use seed 2027 and the same units as TASK-004. Derm7pt diagnosis and free traces resample cases within diagnostic classes. The checklist clusters criteria by case. SkinCon groups by image content, Fitzpatrick17k by the recorded group and IU-Xray by study. The detailed DDI analysis holds tone and class counts fixed. The primary DDI intervals resample the original cases. Descriptive intervals do not adjust for multiple comparisons or training seeds. Archive digest e21cde0878e8dac4705f406687107ac0c3d37905ae3b7a0eb523a9e8203f3c87.
