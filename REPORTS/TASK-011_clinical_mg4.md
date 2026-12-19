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
