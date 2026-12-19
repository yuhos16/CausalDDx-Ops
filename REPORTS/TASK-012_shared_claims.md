# TASK-012 · Compare signed claims on exactly the same lesion and criterion

## Compare signed claims on exactly the same lesion and criterion · 2026-12-19T05:39:55Z

The original occurrence-level precision comparison shows that the models differ in how often they assert a presence. This post-hoc check uses every policy pair from the original claim audit. It asks whether support for observations also differs when both policies address the same concept on the same lesion. The primary analysis, the intervention protocols and the leaderboard remain fixed.

The unit is one of 395 lesions and one of seven checklist findings. Apply the original sealed mapping. Within each unit and policy, collapse exact repetitions of a sign. Count a positive and a negative for the same concept as a conflict with no resolvable sign. No matched claim counts as missing. Treat neither missing mentions nor conflicts as signed absences.

Retain all 2,765 opportunities, including 699 annotated presences, in a 2 by 4 by 4 frequency table per comparison. The axes are the binary annotation and each model's status among missing, absent, present and conflicting. The shared population requires exactly one resolved sign from each policy. Report atomic precision among these paired statements, sensitivity among their annotated positives and specificity among annotated negatives. Tabulate correct and incorrect disagreements and counts specific to either policy. Populations can change between contrasts.

Reuse the exact diagnosis-stratified 10,000 complete-lesion resamples from the signed occurrence audit. Calculate percentile 95% intervals, omitting intervals if fewer than two lesions contribute or any resampled denominator vanishes. No multiplicity adjustment, optimization, retuning, retries, or changes to clinical claims. The originally published test results are known and the support set is selected by both outputs. The comparisons describe signs within that set and cannot explain all differences in the pooled precision.

Program SHA-256 bfd143634679ef5d9c2b4a528f01f80a25b3a7134153a5ec50d110be756ada18

Original summary SHA-256 639aaafd94a600995786a469e546736526bd06347d8fab12370873a011e49a40

Resample SHA-256 a3002ed9af00c6179b51aec3a8326d70b7426b417ad94d74852d8578f88af3ac

## Reconcile all shared and omitted checklist opportunities · 2026-12-19T05:40:15Z

All 20 comparisons were recomputed on shared lesion and criterion pairs. The tables retain the sign and outcome of every disagreement, separate annotated positives and negatives, and show both sides of the coverage change. A high precision among a policy's chosen claims can coexist with lower sensitivity on findings addressed by both policies. This analysis does not change the primary support rule.

### CausalDDx minus Outcome at matched budgets

All values are differences in percentage points. Sensitivity and specificity use the annotated sign. Presence precision in the original report instead conditions on the model's asserted sign. Each policy pair determines its own shared population.

| Left policy and updates | Right policy and updates | Shared pairs | Atomic precision | Sensitivity | Specificity |
| --- | --- | ---: | ---: | ---: | ---: |
| q9 CausalDDx 600 | q9 Outcome 600 | 669 | +1.20 [-1.07, +3.50] | -17.97 [-25.55, -10.94] | +5.73 [+3.66, +7.86] |
| q9 CausalDDx 1200 | q9 Outcome 1200 | 364 | -3.30 [-6.44, -0.27] | -27.27 [-38.03, -16.90] | +3.14 [+1.05, +5.54] |
| q9 CausalDDx 1800 | q9 Outcome 1800 | 361 | -0.28 [-3.21, +2.66] | -4.48 [-17.39, +8.20] | +0.68 [-1.37, +2.80] |
| mg4 CausalDDx 600 | mg4 Outcome 600 | 425 | +0.47 [-0.47, +1.43] | +1.92 [+0.00, +6.52] | +0.27 [-0.55, +1.28] |
| mg4 CausalDDx 1200 | mg4 Outcome 1200 | 336 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| mg4 CausalDDx 1800 | mg4 Outcome 1800 | 298 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |

### All 2,765 opportunities per comparison

A policy covers a lesion and finding if its matched observations have one unambiguous sign. Shared, left only, right only and neither partition all opportunities. Present and absent partition the shared population by annotation. The last two columns count correct signs among the exclusive mentions.

| Left | Right | Shared | Left only | Right only | Neither | Present | Absent | Correct left only | Correct right only |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 CausalDDx 600 | q9 SFT 0 | 396 | 789 | 789 | 791 | 85 | 311 | 698 | 562 |
| q9 CausalDDx 600 | q9 Outcome 600 | 669 | 516 | 516 | 1064 | 128 | 541 | 451 | 370 |
| q9 CausalDDx 600 | q9 Occlusion 600 | 126 | 1059 | 9 | 1571 | 43 | 83 | 919 | 9 |
| q9 CausalDDx 600 | q9 VALOR 600 | 0 | 1185 | 1185 | 395 | 0 | 0 | 1023 | 656 |
| q9 CausalDDx 1200 | q9 Outcome 1200 | 364 | 821 | 821 | 759 | 77 | 287 | 727 | 614 |
| q9 CausalDDx 1800 | q9 Outcome 1800 | 361 | 824 | 824 | 756 | 67 | 294 | 714 | 607 |
| q9 Outcome 1200 | q9 Outcome 600 | 822 | 363 | 363 | 1217 | 303 | 519 | 292 | 305 |
| q9 Outcome 1800 | q9 Outcome 600 | 842 | 343 | 343 | 1237 | 299 | 543 | 276 | 284 |
| q9 CausalDDx 1200 | q9 CausalDDx 600 | 1185 | 0 | 0 | 1580 | 198 | 987 | 0 | 0 |
| q9 CausalDDx 1800 | q9 CausalDDx 600 | 1185 | 0 | 0 | 1580 | 198 | 987 | 0 | 0 |
| mg4 CausalDDx 600 | mg4 SFT 0 | 432 | 609 | 747 | 977 | 76 | 356 | 499 | 555 |
| mg4 CausalDDx 600 | mg4 Outcome 600 | 425 | 616 | 756 | 968 | 52 | 373 | 505 | 558 |
| mg4 CausalDDx 600 | mg4 Occlusion 600 | 91 | 950 | 107 | 1617 | 42 | 49 | 828 | 62 |
| mg4 CausalDDx 600 | mg4 VALOR 600 | 254 | 787 | 931 | 793 | 133 | 121 | 700 | 456 |
| mg4 CausalDDx 1200 | mg4 Outcome 1200 | 336 | 466 | 809 | 1154 | 29 | 307 | 405 | 627 |
| mg4 CausalDDx 1800 | mg4 Outcome 1800 | 298 | 376 | 877 | 1214 | 23 | 275 | 330 | 678 |
| mg4 Outcome 1200 | mg4 Outcome 600 | 966 | 179 | 215 | 1405 | 213 | 753 | 137 | 157 |
| mg4 Outcome 1800 | mg4 Outcome 600 | 1005 | 170 | 176 | 1414 | 219 | 786 | 128 | 125 |
| mg4 CausalDDx 1200 | mg4 CausalDDx 600 | 788 | 14 | 253 | 1710 | 106 | 682 | 11 | 194 |
| mg4 CausalDDx 1800 | mg4 CausalDDx 600 | 661 | 13 | 380 | 1711 | 66 | 595 | 10 | 297 |

### Correctness on shared pairs

Gains count a correct left sign and a wrong right sign. Losses count the opposite event. Gains minus losses divided by the shared count exactly recovers the precision difference.

| Left | Right | Both correct | Gains | Losses | Both wrong |
| --- | --- | ---: | ---: | ---: | ---: |
| q9 CausalDDx 600 | q9 SFT 0 | 314 | 11 | 7 | 64 |
| q9 CausalDDx 600 | q9 Outcome 600 | 536 | 36 | 28 | 69 |
| q9 CausalDDx 600 | q9 Occlusion 600 | 84 | 20 | 7 | 15 |
| q9 CausalDDx 600 | q9 VALOR 600 | 0 | 0 | 0 | 0 |
| q9 CausalDDx 1200 | q9 Outcome 1200 | 286 | 11 | 23 | 44 |
| q9 CausalDDx 1800 | q9 Outcome 1800 | 291 | 14 | 15 | 41 |
| q9 Outcome 1200 | q9 Outcome 600 | 607 | 24 | 22 | 169 |
| q9 Outcome 1800 | q9 Outcome 600 | 610 | 27 | 40 | 165 |
| q9 CausalDDx 1200 | q9 CausalDDx 600 | 1016 | 8 | 7 | 154 |
| q9 CausalDDx 1800 | q9 CausalDDx 600 | 1012 | 7 | 11 | 155 |
| mg4 CausalDDx 600 | mg4 SFT 0 | 382 | 11 | 5 | 34 |
| mg4 CausalDDx 600 | mg4 Outcome 600 | 384 | 3 | 1 | 37 |
| mg4 CausalDDx 600 | mg4 Occlusion 600 | 46 | 18 | 13 | 14 |
| mg4 CausalDDx 600 | mg4 VALOR 600 | 131 | 61 | 24 | 38 |
| mg4 CausalDDx 1200 | mg4 Outcome 1200 | 307 | 0 | 0 | 29 |
| mg4 CausalDDx 1800 | mg4 Outcome 1800 | 276 | 0 | 0 | 22 |
| mg4 Outcome 1200 | mg4 Outcome 600 | 778 | 19 | 8 | 161 |
| mg4 Outcome 1800 | mg4 Outcome 600 | 797 | 29 | 21 | 158 |
| mg4 CausalDDx 1200 | mg4 CausalDDx 600 | 688 | 13 | 10 | 77 |
| mg4 CausalDDx 1800 | mg4 CausalDDx 600 | 589 | 7 | 6 | 59 |

### Precision, sensitivity and specificity

All means atomic precision for all shared pairs. Present means sensitivity. Absent means specificity. Rates use percent and differences use percentage points. Brackets contain paired 95% intervals over lesions. NA marks unavailable estimates or intervals. These rows condition on the output choices of both methods, exclude jointly unmentioned findings and assess only a single training seed. They do not establish equivalence or clinical safety.

| Left | Right | Annotation | Pairs | Lesions | Left rate | Right rate | Left − right |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| q9 CausalDDx 600 | q9 SFT 0 | All | 396 | 344 | 82.07 [78.34, 85.64] | 81.06 [77.35, 84.54] | +1.01 [-1.02, +3.07] |
| q9 CausalDDx 600 | q9 SFT 0 | Present | 85 | 85 | 34.12 [24.47, 44.58] | 22.35 [13.92, 31.73] | +11.76 [+5.41, +19.23] |
| q9 CausalDDx 600 | q9 SFT 0 | Absent | 311 | 270 | 95.18 [92.73, 97.39] | 97.11 [95.15, 98.76] | -1.93 [-3.80, -0.32] |
| q9 CausalDDx 600 | q9 Outcome 600 | All | 669 | 394 | 85.50 [83.03, 87.90] | 84.30 [81.72, 86.85] | +1.20 [-1.07, +3.50] |
| q9 CausalDDx 600 | q9 Outcome 600 | Present | 128 | 119 | 44.53 [35.90, 53.28] | 62.50 [54.07, 70.94] | -17.97 [-25.55, -10.94] |
| q9 CausalDDx 600 | q9 Outcome 600 | Absent | 541 | 345 | 95.19 [93.33, 96.86] | 89.46 [86.89, 91.89] | +5.73 [+3.66, +7.86] |
| q9 CausalDDx 600 | q9 Occlusion 600 | All | 126 | 121 | 82.54 [75.83, 88.64] | 72.22 [64.52, 79.65] | +10.32 [+2.63, +17.95] |
| q9 CausalDDx 600 | q9 Occlusion 600 | Present | 43 | 42 | 74.42 [60.53, 86.96] | 90.70 [80.65, 97.83] | -16.28 [-28.21, -5.88] |
| q9 CausalDDx 600 | q9 Occlusion 600 | Absent | 83 | 83 | 86.75 [78.82, 93.55] | 62.65 [52.13, 72.94] | +24.10 [+15.29, +33.33] |
| q9 CausalDDx 600 | q9 VALOR 600 | All | 0 | 0 | NA [NA, 0 draws] | NA [NA, 0 draws] | NA [NA, 0 draws] |
| q9 CausalDDx 600 | q9 VALOR 600 | Present | 0 | 0 | NA [NA, 0 draws] | NA [NA, 0 draws] | NA [NA, 0 draws] |
| q9 CausalDDx 600 | q9 VALOR 600 | Absent | 0 | 0 | NA [NA, 0 draws] | NA [NA, 0 draws] | NA [NA, 0 draws] |
| q9 CausalDDx 1200 | q9 Outcome 1200 | All | 364 | 334 | 81.59 [77.66, 85.28] | 84.89 [81.25, 88.39] | -3.30 [-6.44, -0.27] |
| q9 CausalDDx 1200 | q9 Outcome 1200 | Present | 77 | 77 | 25.97 [16.46, 36.25] | 53.25 [42.10, 64.47] | -27.27 [-38.03, -16.90] |
| q9 CausalDDx 1200 | q9 Outcome 1200 | Absent | 287 | 261 | 96.52 [94.24, 98.54] | 93.38 [90.31, 96.11] | +3.14 [+1.05, +5.54] |
| q9 CausalDDx 1800 | q9 Outcome 1800 | All | 361 | 317 | 84.49 [80.84, 87.99] | 84.76 [81.17, 88.27] | -0.28 [-3.21, +2.66] |
| q9 CausalDDx 1800 | q9 Outcome 1800 | Present | 67 | 66 | 34.33 [23.21, 45.90] | 38.81 [27.27, 50.77] | -4.48 [-17.39, +8.20] |
| q9 CausalDDx 1800 | q9 Outcome 1800 | Absent | 294 | 259 | 95.92 [93.65, 97.95] | 95.24 [92.73, 97.51] | +0.68 [-1.37, +2.80] |
| q9 Outcome 1200 | q9 Outcome 600 | All | 822 | 395 | 76.76 [73.88, 79.51] | 76.52 [73.46, 79.47] | +0.24 [-1.34, +1.83] |
| q9 Outcome 1200 | q9 Outcome 600 | Present | 303 | 216 | 57.76 [52.58, 63.02] | 56.77 [51.26, 62.25] | +0.99 [-2.16, +4.22] |
| q9 Outcome 1200 | q9 Outcome 600 | Absent | 519 | 318 | 87.86 [84.95, 90.50] | 88.05 [85.14, 90.77] | -0.19 [-1.89, +1.54] |
| q9 Outcome 1800 | q9 Outcome 600 | All | 842 | 395 | 75.65 [72.80, 78.36] | 77.20 [74.31, 79.93] | -1.54 [-3.46, +0.36] |
| q9 Outcome 1800 | q9 Outcome 600 | Present | 299 | 213 | 45.82 [40.62, 50.88] | 57.86 [52.20, 63.51] | -12.04 [-15.81, -8.42] |
| q9 Outcome 1800 | q9 Outcome 600 | Absent | 543 | 320 | 92.08 [89.78, 94.18] | 87.85 [85.08, 90.42] | +4.24 [+2.51, +6.08] |
| q9 CausalDDx 1200 | q9 CausalDDx 600 | All | 1185 | 395 | 86.41 [84.64, 88.19] | 86.33 [84.47, 88.10] | +0.08 [-0.59, +0.76] |
| q9 CausalDDx 1200 | q9 CausalDDx 600 | Present | 198 | 154 | 31.82 [25.59, 38.14] | 35.35 [28.95, 41.71] | -3.54 [-6.25, -1.07] |
| q9 CausalDDx 1200 | q9 CausalDDx 600 | Absent | 987 | 391 | 97.37 [96.35, 98.27] | 96.56 [95.36, 97.65] | +0.81 [+0.30, +1.41] |
| q9 CausalDDx 1800 | q9 CausalDDx 600 | All | 1185 | 395 | 85.99 [84.22, 87.76] | 86.33 [84.47, 88.10] | -0.34 [-1.10, +0.34] |
| q9 CausalDDx 1800 | q9 CausalDDx 600 | Present | 198 | 154 | 31.31 [25.15, 37.50] | 35.35 [28.95, 41.71] | -4.04 [-7.00, -1.55] |
| q9 CausalDDx 1800 | q9 CausalDDx 600 | Absent | 987 | 391 | 96.96 [95.84, 97.96] | 96.56 [95.36, 97.65] | +0.41 [-0.20, +1.02] |
| mg4 CausalDDx 600 | mg4 SFT 0 | All | 432 | 386 | 90.97 [88.24, 93.50] | 89.58 [86.68, 92.27] | +1.39 [-0.45, +3.21] |
| mg4 CausalDDx 600 | mg4 SFT 0 | Present | 76 | 73 | 61.84 [51.32, 72.22] | 47.37 [36.59, 58.33] | +14.47 [+7.21, +22.50] |
| mg4 CausalDDx 600 | mg4 SFT 0 | Absent | 356 | 337 | 97.19 [95.37, 98.83] | 98.60 [97.22, 99.72] | -1.40 [-2.76, -0.29] |
| mg4 CausalDDx 600 | mg4 Outcome 600 | All | 425 | 392 | 91.06 [88.32, 93.60] | 90.59 [87.76, 93.14] | +0.47 [-0.47, +1.43] |
| mg4 CausalDDx 600 | mg4 Outcome 600 | Present | 52 | 50 | 40.38 [27.66, 53.19] | 38.46 [26.19, 51.11] | +1.92 [+0.00, +6.52] |
| mg4 CausalDDx 600 | mg4 Outcome 600 | Absent | 373 | 358 | 98.12 [96.63, 99.45] | 97.86 [96.28, 99.19] | +0.27 [-0.55, +1.28] |
| mg4 CausalDDx 600 | mg4 Occlusion 600 | All | 91 | 89 | 70.33 [60.92, 79.35] | 64.84 [54.64, 74.67] | +5.49 [-6.52, +17.33] |
| mg4 CausalDDx 600 | mg4 Occlusion 600 | Present | 42 | 41 | 73.81 [60.00, 86.36] | 97.62 [91.89, 100.00] | -23.81 [-38.46, -10.00] |
| mg4 CausalDDx 600 | mg4 Occlusion 600 | Absent | 49 | 48 | 67.35 [53.49, 80.00] | 36.73 [22.58, 51.02] | +30.61 [+15.22, +45.95] |
| mg4 CausalDDx 600 | mg4 VALOR 600 | All | 254 | 251 | 75.59 [70.15, 80.71] | 61.02 [55.33, 66.80] | +14.57 [+7.78, +21.24] |
| mg4 CausalDDx 600 | mg4 VALOR 600 | Present | 133 | 133 | 81.20 [74.64, 87.50] | 99.25 [97.60, 100.00] | -18.05 [-24.59, -11.85] |
| mg4 CausalDDx 600 | mg4 VALOR 600 | Absent | 121 | 118 | 69.42 [60.98, 77.50] | 19.01 [12.17, 26.32] | +50.41 [+41.53, +59.29] |
| mg4 CausalDDx 1200 | mg4 Outcome 1200 | All | 336 | 321 | 91.37 [88.34, 94.19] | 91.37 [88.34, 94.19] | +0.00 [+0.00, +0.00] |
| mg4 CausalDDx 1200 | mg4 Outcome 1200 | Present | 29 | 29 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | +0.00 [+0.00, +0.00] |
| mg4 CausalDDx 1200 | mg4 Outcome 1200 | Absent | 307 | 295 | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | +0.00 [+0.00, +0.00] |
| mg4 CausalDDx 1800 | mg4 Outcome 1800 | All | 298 | 287 | 92.62 [89.49, 95.44] | 92.62 [89.49, 95.44] | +0.00 [+0.00, +0.00] |
| mg4 CausalDDx 1800 | mg4 Outcome 1800 | Present | 23 | 23 | 4.35 [0.00, 14.29] | 4.35 [0.00, 14.29] | +0.00 [+0.00, +0.00] |
| mg4 CausalDDx 1800 | mg4 Outcome 1800 | Absent | 275 | 267 | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | +0.00 [+0.00, +0.00] |
| mg4 Outcome 1200 | mg4 Outcome 600 | All | 966 | 392 | 82.51 [80.19, 84.75] | 81.37 [79.00, 83.70] | +1.14 [+0.10, +2.24] |
| mg4 Outcome 1200 | mg4 Outcome 600 | Present | 213 | 170 | 43.66 [37.19, 50.24] | 44.13 [37.44, 50.98] | -0.47 [-3.72, +2.82] |
| mg4 Outcome 1200 | mg4 Outcome 600 | Absent | 753 | 365 | 93.49 [91.66, 95.23] | 91.90 [89.78, 93.91] | +1.59 [+0.67, +2.60] |
| mg4 Outcome 1800 | mg4 Outcome 600 | All | 1005 | 394 | 82.19 [79.81, 84.51] | 81.39 [79.06, 83.67] | +0.80 [-0.50, +2.14] |
| mg4 Outcome 1800 | mg4 Outcome 600 | Present | 219 | 174 | 39.27 [32.85, 45.67] | 47.49 [40.84, 54.15] | -8.22 [-12.56, -4.08] |
| mg4 Outcome 1800 | mg4 Outcome 600 | Absent | 786 | 372 | 94.15 [92.35, 95.78] | 90.84 [88.67, 92.85] | +3.31 [+2.19, +4.56] |
| mg4 CausalDDx 1200 | mg4 CausalDDx 600 | All | 788 | 395 | 88.96 [86.63, 91.23] | 88.58 [86.13, 90.92] | +0.38 [-0.77, +1.53] |
| mg4 CausalDDx 1200 | mg4 CausalDDx 600 | Present | 106 | 89 | 40.57 [31.48, 50.00] | 39.62 [30.10, 50.00] | +0.94 [-5.21, +7.14] |
| mg4 CausalDDx 1200 | mg4 CausalDDx 600 | Absent | 682 | 375 | 96.48 [95.11, 97.77] | 96.19 [94.73, 97.54] | +0.29 [-0.72, +1.30] |
| mg4 CausalDDx 1800 | mg4 CausalDDx 600 | All | 661 | 362 | 90.17 [87.82, 92.45] | 90.02 [87.58, 92.30] | +0.15 [-0.91, +1.21] |
| mg4 CausalDDx 1800 | mg4 CausalDDx 600 | Present | 66 | 60 | 22.73 [12.90, 33.33] | 30.30 [19.40, 41.94] | -7.58 [-14.75, -1.64] |
| mg4 CausalDDx 1800 | mg4 CausalDDx 600 | Absent | 595 | 336 | 97.65 [96.41, 98.78] | 96.64 [95.13, 97.99] | +1.01 [+0.17, +1.98] |

### Complete support tables

The column headings specify the left policy's state. Inside each cell the right policy follows the order missing, absent, present, conflict. A conflict requires both signs for the same criterion on the same lesion. Counts include all opportunities.

| Left | Right | Annotation | Missing | Absent | Present | Conflict |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| q9 CausalDDx 600 | q9 SFT 0 | Absent | 606, 445, 28, 0 | 657, 295, 1, 0 | 19, 7, 8, 0 | 0, 0, 0, 0 |
| q9 CausalDDx 600 | q9 SFT 0 | Present | 185, 199, 117, 0 | 72, 56, 0, 0 | 41, 10, 19, 0 | 0, 0, 0, 0 |
| q9 CausalDDx 600 | q9 Outcome 600 | Absent | 808, 228, 43, 0 | 438, 481, 34, 0 | 8, 3, 23, 0 | 0, 0, 0, 0 |
| q9 CausalDDx 600 | q9 Outcome 600 | Present | 256, 103, 142, 0 | 57, 46, 25, 0 | 13, 2, 55, 0 | 0, 0, 0, 0 |
| q9 CausalDDx 600 | q9 Occlusion 600 | Absent | 1076, 3, 0, 0 | 880, 52, 20, 1 | 23, 0, 11, 0 | 0, 0, 0, 0 |
| q9 CausalDDx 600 | q9 Occlusion 600 | Present | 495, 0, 6, 0 | 117, 4, 7, 0 | 38, 0, 32, 0 | 0, 0, 0, 0 |
| q9 CausalDDx 600 | q9 VALOR 600 | Absent | 289, 273, 517, 0 | 953, 0, 0, 0 | 34, 0, 0, 0 | 0, 0, 0, 0 |
| q9 CausalDDx 600 | q9 VALOR 600 | Present | 106, 12, 383, 0 | 128, 0, 0, 0 | 70, 0, 0, 0 | 0, 0, 0, 0 |
| q9 CausalDDx 1200 | q9 Outcome 1200 | Absent | 581, 446, 52, 0 | 684, 267, 10, 0 | 16, 1, 9, 0 | 0, 0, 0, 0 |
| q9 CausalDDx 1200 | q9 Outcome 1200 | Present | 178, 155, 168, 0 | 78, 35, 22, 0 | 43, 1, 19, 0 | 0, 0, 0, 0 |
| q9 CausalDDx 1800 | q9 Outcome 1800 | Absent | 577, 466, 36, 0 | 675, 276, 6, 0 | 18, 4, 8, 0 | 0, 0, 0, 0 |
| q9 CausalDDx 1800 | q9 Outcome 1800 | Present | 179, 181, 141, 0 | 92, 33, 11, 0 | 39, 8, 15, 0 | 0, 0, 0, 0 |
| q9 Outcome 1200 | q9 Outcome 600 | Absent | 988, 255, 38, 0 | 258, 446, 10, 0 | 8, 11, 52, 0 | 0, 0, 0, 0 |
| q9 Outcome 1200 | q9 Outcome 600 | Present | 229, 20, 50, 0 | 63, 117, 11, 0 | 34, 14, 161, 0 | 0, 0, 0, 0 |
| q9 Outcome 1800 | q9 Outcome 600 | Absent | 1001, 235, 34, 0 | 246, 475, 25, 0 | 7, 2, 41, 0 | 0, 0, 0, 0 |
| q9 Outcome 1800 | q9 Outcome 600 | Present | 236, 25, 49, 0 | 60, 124, 38, 0 | 30, 2, 135, 0 | 0, 0, 0, 0 |
| q9 CausalDDx 1200 | q9 CausalDDx 600 | Absent | 1079, 0, 0, 0 | 0, 953, 8, 0 | 0, 0, 26, 0 | 0, 0, 0, 0 |
| q9 CausalDDx 1200 | q9 CausalDDx 600 | Present | 501, 0, 0, 0 | 0, 128, 7, 0 | 0, 0, 63, 0 | 0, 0, 0, 0 |
| q9 CausalDDx 1800 | q9 CausalDDx 600 | Absent | 1079, 0, 0, 0 | 0, 950, 7, 0 | 0, 3, 27, 0 | 0, 0, 0, 0 |
| q9 CausalDDx 1800 | q9 CausalDDx 600 | Present | 501, 0, 0, 0 | 0, 128, 8, 0 | 0, 0, 62, 0 | 0, 0, 0, 0 |
| mg4 CausalDDx 600 | mg4 SFT 0 | Absent | 730, 496, 37, 0 | 396, 346, 0, 0 | 51, 5, 5, 0 | 0, 0, 0, 0 |
| mg4 CausalDDx 600 | mg4 SFT 0 | Present | 247, 155, 59, 0 | 59, 29, 0, 0 | 103, 11, 36, 0 | 0, 0, 0, 0 |
| mg4 CausalDDx 600 | mg4 Outcome 600 | Absent | 723, 453, 87, 0 | 376, 364, 2, 0 | 54, 1, 6, 0 | 0, 0, 0, 0 |
| mg4 CausalDDx 600 | mg4 Outcome 600 | Present | 245, 111, 105, 0 | 57, 31, 0, 0 | 129, 1, 20, 0 | 0, 0, 0, 0 |
| mg4 CausalDDx 600 | mg4 Occlusion 600 | Absent | 1177, 39, 41, 6 | 705, 16, 17, 4 | 45, 2, 14, 0 | 0, 0, 0, 0 |
| mg4 CausalDDx 600 | mg4 Occlusion 600 | Present | 428, 4, 23, 6 | 75, 0, 11, 2 | 118, 1, 30, 1 | 0, 0, 0, 0 |
| mg4 CausalDDx 600 | mg4 VALOR 600 | Absent | 594, 218, 451, 0 | 658, 23, 61, 0 | 24, 0, 37, 0 | 0, 0, 0, 0 |
| mg4 CausalDDx 600 | mg4 VALOR 600 | Present | 199, 24, 238, 0 | 63, 1, 24, 0 | 42, 0, 108, 0 | 0, 0, 0, 0 |
| mg4 CausalDDx 1200 | mg4 Outcome 1200 | Absent | 822, 472, 76, 3 | 362, 307, 0, 0 | 24, 0, 0, 0 | 0, 0, 0, 0 |
| mg4 CausalDDx 1200 | mg4 Outcome 1200 | Present | 325, 106, 155, 4 | 37, 29, 0, 0 | 43, 0, 0, 0 | 0, 0, 0, 0 |
| mg4 CausalDDx 1800 | mg4 Outcome 1800 | Absent | 855, 539, 67, 1 | 315, 275, 0, 0 | 14, 0, 0, 0 | 0, 0, 0, 0 |
| mg4 CausalDDx 1800 | mg4 Outcome 1800 | Present | 358, 132, 139, 0 | 32, 22, 0, 0 | 15, 0, 1, 0 | 0, 0, 0, 0 |
| mg4 Outcome 1200 | mg4 Outcome 600 | Absent | 1051, 126, 31, 0 | 75, 691, 13, 0 | 27, 1, 48, 0 | 0, 0, 3, 0 |
| mg4 Outcome 1200 | mg4 Outcome 600 | Present | 354, 24, 27, 0 | 15, 113, 7, 0 | 62, 6, 87, 0 | 0, 0, 4, 0 |
| mg4 Outcome 1800 | mg4 Outcome 600 | Absent | 1058, 104, 22, 0 | 74, 714, 26, 0 | 21, 0, 46, 0 | 0, 0, 1, 0 |
| mg4 Outcome 1800 | mg4 Outcome 600 | Present | 356, 28, 21, 0 | 21, 112, 21, 0 | 54, 3, 83, 0 | 0, 0, 0, 0 |
| mg4 CausalDDx 1200 | mg4 CausalDDx 600 | Absent | 1252, 86, 35, 0 | 11, 651, 7, 0 | 0, 5, 19, 0 | 0, 0, 0, 0 |
| mg4 CausalDDx 1200 | mg4 CausalDDx 600 | Present | 458, 24, 108, 0 | 3, 58, 5, 0 | 0, 6, 37, 0 | 0, 0, 0, 0 |
| mg4 CausalDDx 1800 | mg4 CausalDDx 600 | Absent | 1254, 167, 41, 0 | 9, 574, 7, 0 | 0, 1, 13, 0 | 0, 0, 0, 0 |
| mg4 CausalDDx 1800 | mg4 CausalDDx 600 | Present | 457, 42, 130, 0 | 3, 46, 5, 0 | 1, 0, 15, 0 | 0, 0, 0, 0 |

Output SHA-256 ca1499c41dbf3ef77fc814db34fb53906494e20373b071a0213b3c253efda299

Guard SHA-256 057c25439594e13b010190a1d25976d0af8b74e27a810349621c0736ba761d80
