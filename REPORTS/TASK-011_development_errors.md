# TASK-011 · Account for true and false positives on screened development cases

## Account for true and false positives on screened development cases · 2026-12-18T22:48:30Z

We decomposed the existing direct validation answers after observing a difference between specificity and positive F1. This is a post hoc development diagnostic. It cannot change the fixed comparisons, policy selection or coefficients. The calculation uses 181 Derm7pt lesions with seven questions apiece and 301 SkinCon questions. The aggregate SHA-256 is 8bfb8ba45cbea7bbd318da81cbac80513ef72e7555a116dc550fe79ceb80e5dd. The policy selection file stayed unchanged at 073020f9d1a6f923f71506fb399f10a708add8b3445b73b9cc8270ed90438527.

The per-criterion counts use 181 answers. Derm7pt total sums the seven criteria. The aggregate F1 gives each binary item one contribution. Invalid decisions stay incorrect and have their own column, separate from explicit false positives or negatives. Measures are percentages. The tables show all prespecified budgets, including those that do not advance to supplementary inference. The items are correlated within a lesion. Counts describe the observed validation cases only.

### Qwen3.5-9B at 600 updates

| Item | Rule | Positive | TP | FN | Negative | TN | FP | Invalid | Sensitivity | Specificity | Positive F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt total | Outcome | 338 | 210 | 128 | 929 | 833 | 96 | 0 | 62.130 | 89.666 | 65.217 |
| Derm7pt total | CausalDDx | 338 | 171 | 167 | 929 | 865 | 64 | 0 | 50.592 | 93.111 | 59.686 |
| atypical pigment network | Outcome | 38 | 17 | 21 | 143 | 127 | 16 | 0 | 44.737 | 88.811 | 47.887 |
| atypical pigment network | CausalDDx | 38 | 10 | 28 | 143 | 135 | 8 | 0 | 26.316 | 94.406 | 35.714 |
| blue-whitish veil | Outcome | 43 | 32 | 11 | 138 | 128 | 10 | 0 | 74.419 | 92.754 | 75.294 |
| blue-whitish veil | CausalDDx | 43 | 26 | 17 | 138 | 135 | 3 | 0 | 60.465 | 97.826 | 72.222 |
| dotted or linear irregular vessels | Outcome | 16 | 0 | 16 | 165 | 164 | 1 | 0 | 0.000 | 99.394 | 0.000 |
| dotted or linear irregular vessels | CausalDDx | 16 | 0 | 16 | 165 | 164 | 1 | 0 | 0.000 | 99.394 | 0.000 |
| irregular pigmentation | Outcome | 57 | 30 | 27 | 124 | 111 | 13 | 0 | 52.632 | 89.516 | 60.000 |
| irregular pigmentation | CausalDDx | 57 | 28 | 29 | 124 | 111 | 13 | 0 | 49.123 | 89.516 | 57.143 |
| irregular streaks | Outcome | 46 | 31 | 15 | 135 | 119 | 16 | 0 | 67.391 | 88.148 | 66.667 |
| irregular streaks | CausalDDx | 46 | 27 | 19 | 135 | 124 | 11 | 0 | 58.696 | 91.852 | 64.286 |
| irregular dots or globules | Outcome | 91 | 67 | 24 | 90 | 75 | 15 | 0 | 73.626 | 83.333 | 77.457 |
| irregular dots or globules | CausalDDx | 91 | 53 | 38 | 90 | 79 | 11 | 0 | 58.242 | 87.778 | 68.387 |
| regression structures | Outcome | 47 | 33 | 14 | 134 | 109 | 25 | 0 | 70.213 | 81.343 | 62.857 |
| regression structures | CausalDDx | 47 | 27 | 20 | 134 | 117 | 17 | 0 | 57.447 | 87.313 | 59.341 |
| SkinCon | Outcome | 138 | 123 | 15 | 163 | 145 | 18 | 0 | 89.130 | 88.957 | 88.172 |
| SkinCon | CausalDDx | 138 | 122 | 16 | 163 | 146 | 17 | 0 | 88.406 | 89.571 | 88.087 |

Within each reference polarity, four columns count how often both policies, only Outcome, only CausalDDx or neither gave a correct answer.

| Item | Positive both | Outcome only | CausalDDx only | Neither | Negative both | Outcome only | CausalDDx only | Neither |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt total | 167 | 43 | 4 | 124 | 829 | 4 | 36 | 60 |
| atypical pigment network | 10 | 7 | 0 | 21 | 127 | 0 | 8 | 8 |
| blue-whitish veil | 26 | 6 | 0 | 11 | 128 | 0 | 7 | 3 |
| dotted or linear irregular vessels | 0 | 0 | 0 | 16 | 164 | 0 | 0 | 1 |
| irregular pigmentation | 27 | 3 | 1 | 26 | 109 | 2 | 2 | 11 |
| irregular streaks | 24 | 7 | 3 | 12 | 119 | 0 | 5 | 11 |
| irregular dots or globules | 53 | 14 | 0 | 24 | 74 | 1 | 5 | 10 |
| regression structures | 27 | 6 | 0 | 14 | 108 | 1 | 9 | 16 |
| SkinCon | 121 | 2 | 1 | 14 | 145 | 0 | 1 | 17 |

### Qwen3.5-9B at 1200 updates

| Item | Rule | Positive | TP | FN | Negative | TN | FP | Invalid | Sensitivity | Specificity | Positive F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt total | Outcome | 338 | 210 | 128 | 929 | 831 | 98 | 0 | 62.130 | 89.451 | 65.015 |
| Derm7pt total | CausalDDx | 338 | 154 | 184 | 929 | 878 | 51 | 0 | 45.562 | 94.510 | 56.722 |
| atypical pigment network | Outcome | 38 | 20 | 18 | 143 | 123 | 20 | 0 | 52.632 | 86.014 | 51.282 |
| atypical pigment network | CausalDDx | 38 | 9 | 29 | 143 | 139 | 4 | 0 | 23.684 | 97.203 | 35.294 |
| blue-whitish veil | Outcome | 43 | 29 | 14 | 138 | 132 | 6 | 0 | 67.442 | 95.652 | 74.359 |
| blue-whitish veil | CausalDDx | 43 | 25 | 18 | 138 | 135 | 3 | 0 | 58.140 | 97.826 | 70.423 |
| dotted or linear irregular vessels | Outcome | 16 | 2 | 14 | 165 | 160 | 5 | 0 | 12.500 | 96.970 | 17.391 |
| dotted or linear irregular vessels | CausalDDx | 16 | 0 | 16 | 165 | 164 | 1 | 0 | 0.000 | 99.394 | 0.000 |
| irregular pigmentation | Outcome | 57 | 32 | 25 | 124 | 109 | 15 | 0 | 56.140 | 87.903 | 61.538 |
| irregular pigmentation | CausalDDx | 57 | 22 | 35 | 124 | 114 | 10 | 0 | 38.596 | 91.935 | 49.438 |
| irregular streaks | Outcome | 46 | 29 | 17 | 135 | 119 | 16 | 0 | 63.043 | 88.148 | 63.736 |
| irregular streaks | CausalDDx | 46 | 23 | 23 | 135 | 127 | 8 | 0 | 50.000 | 94.074 | 59.740 |
| irregular dots or globules | Outcome | 91 | 76 | 15 | 90 | 68 | 22 | 0 | 83.516 | 75.556 | 80.423 |
| irregular dots or globules | CausalDDx | 91 | 55 | 36 | 90 | 79 | 11 | 0 | 60.440 | 87.778 | 70.064 |
| regression structures | Outcome | 47 | 22 | 25 | 134 | 120 | 14 | 0 | 46.809 | 89.552 | 53.012 |
| regression structures | CausalDDx | 47 | 20 | 27 | 134 | 120 | 14 | 0 | 42.553 | 89.552 | 49.383 |
| SkinCon | Outcome | 138 | 124 | 14 | 163 | 144 | 19 | 0 | 89.855 | 88.344 | 88.256 |
| SkinCon | CausalDDx | 138 | 121 | 17 | 163 | 146 | 17 | 0 | 87.681 | 89.571 | 87.681 |

Within each reference polarity, four columns count how often both policies, only Outcome, only CausalDDx or neither gave a correct answer.

| Item | Positive both | Outcome only | CausalDDx only | Neither | Negative both | Outcome only | CausalDDx only | Neither |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt total | 150 | 60 | 4 | 124 | 828 | 3 | 50 | 48 |
| atypical pigment network | 9 | 11 | 0 | 18 | 123 | 0 | 16 | 4 |
| blue-whitish veil | 24 | 5 | 1 | 13 | 132 | 0 | 3 | 3 |
| dotted or linear irregular vessels | 0 | 2 | 0 | 14 | 160 | 0 | 4 | 1 |
| irregular pigmentation | 22 | 10 | 0 | 25 | 109 | 0 | 5 | 10 |
| irregular streaks | 22 | 7 | 1 | 16 | 119 | 0 | 8 | 8 |
| irregular dots or globules | 55 | 21 | 0 | 15 | 68 | 0 | 11 | 11 |
| regression structures | 18 | 4 | 2 | 23 | 117 | 3 | 3 | 11 |
| SkinCon | 121 | 3 | 0 | 14 | 144 | 0 | 2 | 17 |

### Qwen3.5-9B at 1800 updates

| Item | Rule | Positive | TP | FN | Negative | TN | FP | Invalid | Sensitivity | Specificity | Positive F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt total | Outcome | 338 | 201 | 137 | 929 | 835 | 94 | 0 | 59.467 | 89.882 | 63.507 |
| Derm7pt total | CausalDDx | 338 | 152 | 186 | 929 | 873 | 56 | 0 | 44.970 | 93.972 | 55.678 |
| atypical pigment network | Outcome | 38 | 20 | 18 | 143 | 124 | 19 | 0 | 52.632 | 86.713 | 51.948 |
| atypical pigment network | CausalDDx | 38 | 9 | 29 | 143 | 135 | 8 | 0 | 23.684 | 94.406 | 32.727 |
| blue-whitish veil | Outcome | 43 | 28 | 15 | 138 | 131 | 7 | 0 | 65.116 | 94.928 | 71.795 |
| blue-whitish veil | CausalDDx | 43 | 26 | 17 | 138 | 134 | 4 | 0 | 60.465 | 97.101 | 71.233 |
| dotted or linear irregular vessels | Outcome | 16 | 0 | 16 | 165 | 164 | 1 | 0 | 0.000 | 99.394 | 0.000 |
| dotted or linear irregular vessels | CausalDDx | 16 | 1 | 15 | 165 | 163 | 2 | 0 | 6.250 | 98.788 | 10.526 |
| irregular pigmentation | Outcome | 57 | 35 | 22 | 124 | 107 | 17 | 0 | 61.404 | 86.290 | 64.220 |
| irregular pigmentation | CausalDDx | 57 | 24 | 33 | 124 | 114 | 10 | 0 | 42.105 | 91.935 | 52.747 |
| irregular streaks | Outcome | 46 | 29 | 17 | 135 | 118 | 17 | 0 | 63.043 | 87.407 | 63.043 |
| irregular streaks | CausalDDx | 46 | 21 | 25 | 135 | 127 | 8 | 0 | 45.652 | 94.074 | 56.000 |
| irregular dots or globules | Outcome | 91 | 66 | 25 | 90 | 74 | 16 | 0 | 72.527 | 82.222 | 76.301 |
| irregular dots or globules | CausalDDx | 91 | 53 | 38 | 90 | 78 | 12 | 0 | 58.242 | 86.667 | 67.949 |
| regression structures | Outcome | 47 | 23 | 24 | 134 | 117 | 17 | 0 | 48.936 | 87.313 | 52.874 |
| regression structures | CausalDDx | 47 | 18 | 29 | 134 | 122 | 12 | 0 | 38.298 | 91.045 | 46.753 |
| SkinCon | Outcome | 138 | 123 | 15 | 163 | 147 | 16 | 0 | 89.130 | 90.184 | 88.809 |
| SkinCon | CausalDDx | 138 | 123 | 15 | 163 | 145 | 18 | 0 | 89.130 | 88.957 | 88.172 |

Within each reference polarity, four columns count how often both policies, only Outcome, only CausalDDx or neither gave a correct answer.

| Item | Positive both | Outcome only | CausalDDx only | Neither | Negative both | Outcome only | CausalDDx only | Neither |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt total | 146 | 55 | 6 | 131 | 829 | 6 | 44 | 50 |
| atypical pigment network | 9 | 11 | 0 | 18 | 123 | 1 | 12 | 7 |
| blue-whitish veil | 25 | 3 | 1 | 14 | 131 | 0 | 3 | 4 |
| dotted or linear irregular vessels | 0 | 0 | 1 | 15 | 163 | 1 | 0 | 1 |
| irregular pigmentation | 24 | 11 | 0 | 22 | 106 | 1 | 8 | 9 |
| irregular streaks | 20 | 9 | 1 | 16 | 118 | 0 | 9 | 8 |
| irregular dots or globules | 53 | 13 | 0 | 25 | 73 | 1 | 5 | 11 |
| regression structures | 15 | 8 | 3 | 21 | 115 | 2 | 7 | 10 |
| SkinCon | 122 | 1 | 1 | 14 | 144 | 3 | 1 | 15 |

### MedGemma-4B at 600 updates

| Item | Rule | Positive | TP | FN | Negative | TN | FP | Invalid | Sensitivity | Specificity | Positive F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt total | Outcome | 338 | 158 | 180 | 929 | 820 | 109 | 0 | 46.746 | 88.267 | 52.231 |
| Derm7pt total | CausalDDx | 338 | 142 | 196 | 929 | 836 | 93 | 0 | 42.012 | 89.989 | 49.564 |
| atypical pigment network | Outcome | 38 | 3 | 35 | 143 | 141 | 2 | 0 | 7.895 | 98.601 | 13.953 |
| atypical pigment network | CausalDDx | 38 | 2 | 36 | 143 | 141 | 2 | 0 | 5.263 | 98.601 | 9.524 |
| blue-whitish veil | Outcome | 43 | 25 | 18 | 138 | 128 | 10 | 0 | 58.140 | 92.754 | 64.103 |
| blue-whitish veil | CausalDDx | 43 | 21 | 22 | 138 | 127 | 11 | 0 | 48.837 | 92.029 | 56.000 |
| dotted or linear irregular vessels | Outcome | 16 | 0 | 16 | 165 | 165 | 0 | 0 | 0.000 | 100.000 | 0.000 |
| dotted or linear irregular vessels | CausalDDx | 16 | 0 | 16 | 165 | 165 | 0 | 0 | 0.000 | 100.000 | 0.000 |
| irregular pigmentation | Outcome | 57 | 23 | 34 | 124 | 100 | 24 | 0 | 40.351 | 80.645 | 44.231 |
| irregular pigmentation | CausalDDx | 57 | 18 | 39 | 124 | 102 | 22 | 0 | 31.579 | 82.258 | 37.113 |
| irregular streaks | Outcome | 46 | 29 | 17 | 135 | 109 | 26 | 0 | 63.043 | 80.741 | 57.426 |
| irregular streaks | CausalDDx | 46 | 23 | 23 | 135 | 117 | 18 | 0 | 50.000 | 86.667 | 52.874 |
| irregular dots or globules | Outcome | 91 | 61 | 30 | 90 | 63 | 27 | 0 | 67.033 | 70.000 | 68.156 |
| irregular dots or globules | CausalDDx | 91 | 58 | 33 | 90 | 68 | 22 | 0 | 63.736 | 75.556 | 67.836 |
| regression structures | Outcome | 47 | 17 | 30 | 134 | 114 | 20 | 0 | 36.170 | 85.075 | 40.476 |
| regression structures | CausalDDx | 47 | 20 | 27 | 134 | 116 | 18 | 0 | 42.553 | 86.567 | 47.059 |
| SkinCon | Outcome | 138 | 121 | 17 | 163 | 145 | 18 | 0 | 87.681 | 88.957 | 87.365 |
| SkinCon | CausalDDx | 138 | 124 | 14 | 163 | 143 | 20 | 0 | 89.855 | 87.730 | 87.943 |

Within each reference polarity, four columns count how often both policies, only Outcome, only CausalDDx or neither gave a correct answer.

| Item | Positive both | Outcome only | CausalDDx only | Neither | Negative both | Outcome only | CausalDDx only | Neither |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt total | 136 | 22 | 6 | 174 | 814 | 6 | 22 | 87 |
| atypical pigment network | 2 | 1 | 0 | 35 | 141 | 0 | 0 | 2 |
| blue-whitish veil | 20 | 5 | 1 | 17 | 126 | 2 | 1 | 9 |
| dotted or linear irregular vessels | 0 | 0 | 0 | 16 | 165 | 0 | 0 | 0 |
| irregular pigmentation | 18 | 5 | 0 | 34 | 98 | 2 | 4 | 20 |
| irregular streaks | 23 | 6 | 0 | 17 | 109 | 0 | 8 | 18 |
| irregular dots or globules | 56 | 5 | 2 | 28 | 63 | 0 | 5 | 22 |
| regression structures | 17 | 0 | 3 | 27 | 112 | 2 | 4 | 16 |
| SkinCon | 121 | 0 | 3 | 14 | 143 | 2 | 0 | 18 |

### MedGemma-4B at 1200 updates

| Item | Rule | Positive | TP | FN | Negative | TN | FP | Invalid | Sensitivity | Specificity | Positive F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt total | Outcome | 338 | 144 | 194 | 929 | 843 | 86 | 0 | 42.604 | 90.743 | 50.704 |
| Derm7pt total | CausalDDx | 338 | 157 | 181 | 929 | 819 | 110 | 0 | 46.450 | 88.159 | 51.901 |
| atypical pigment network | Outcome | 38 | 3 | 35 | 143 | 141 | 2 | 0 | 7.895 | 98.601 | 13.953 |
| atypical pigment network | CausalDDx | 38 | 7 | 31 | 143 | 133 | 10 | 0 | 18.421 | 93.007 | 25.455 |
| blue-whitish veil | Outcome | 43 | 26 | 17 | 138 | 127 | 11 | 0 | 60.465 | 92.029 | 65.000 |
| blue-whitish veil | CausalDDx | 43 | 27 | 16 | 138 | 129 | 9 | 0 | 62.791 | 93.478 | 68.354 |
| dotted or linear irregular vessels | Outcome | 16 | 0 | 16 | 165 | 165 | 0 | 0 | 0.000 | 100.000 | 0.000 |
| dotted or linear irregular vessels | CausalDDx | 16 | 0 | 16 | 165 | 165 | 0 | 0 | 0.000 | 100.000 | 0.000 |
| irregular pigmentation | Outcome | 57 | 24 | 33 | 124 | 103 | 21 | 0 | 42.105 | 83.065 | 47.059 |
| irregular pigmentation | CausalDDx | 57 | 26 | 31 | 124 | 97 | 27 | 0 | 45.614 | 78.226 | 47.273 |
| irregular streaks | Outcome | 46 | 22 | 24 | 135 | 119 | 16 | 0 | 47.826 | 88.148 | 52.381 |
| irregular streaks | CausalDDx | 46 | 25 | 21 | 135 | 115 | 20 | 0 | 54.348 | 85.185 | 54.945 |
| irregular dots or globules | Outcome | 91 | 62 | 29 | 90 | 64 | 26 | 0 | 68.132 | 71.111 | 69.274 |
| irregular dots or globules | CausalDDx | 91 | 50 | 41 | 90 | 71 | 19 | 0 | 54.945 | 78.889 | 62.500 |
| regression structures | Outcome | 47 | 7 | 40 | 134 | 124 | 10 | 0 | 14.894 | 92.537 | 21.875 |
| regression structures | CausalDDx | 47 | 22 | 25 | 134 | 109 | 25 | 0 | 46.809 | 81.343 | 46.809 |
| SkinCon | Outcome | 138 | 120 | 18 | 163 | 149 | 14 | 0 | 86.957 | 91.411 | 88.235 |
| SkinCon | CausalDDx | 138 | 120 | 18 | 163 | 146 | 17 | 0 | 86.957 | 89.571 | 87.273 |

Within each reference polarity, four columns count how often both policies, only Outcome, only CausalDDx or neither gave a correct answer.

| Item | Positive both | Outcome only | CausalDDx only | Neither | Negative both | Outcome only | CausalDDx only | Neither |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt total | 126 | 18 | 31 | 163 | 806 | 37 | 13 | 73 |
| atypical pigment network | 3 | 0 | 4 | 31 | 133 | 8 | 0 | 2 |
| blue-whitish veil | 23 | 3 | 4 | 13 | 125 | 2 | 4 | 7 |
| dotted or linear irregular vessels | 0 | 0 | 0 | 16 | 165 | 0 | 0 | 0 |
| irregular pigmentation | 22 | 2 | 4 | 29 | 96 | 7 | 1 | 20 |
| irregular streaks | 21 | 1 | 4 | 20 | 114 | 5 | 1 | 15 |
| irregular dots or globules | 50 | 12 | 0 | 29 | 64 | 0 | 7 | 19 |
| regression structures | 7 | 0 | 15 | 25 | 109 | 15 | 0 | 10 |
| SkinCon | 119 | 1 | 1 | 17 | 145 | 4 | 1 | 13 |

### MedGemma-4B at 1800 updates

| Item | Rule | Positive | TP | FN | Negative | TN | FP | Invalid | Sensitivity | Specificity | Positive F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt total | Outcome | 338 | 146 | 192 | 929 | 841 | 88 | 0 | 43.195 | 90.527 | 51.049 |
| Derm7pt total | CausalDDx | 338 | 121 | 217 | 929 | 860 | 69 | 0 | 35.799 | 92.573 | 45.833 |
| atypical pigment network | Outcome | 38 | 4 | 34 | 143 | 135 | 8 | 0 | 10.526 | 94.406 | 16.000 |
| atypical pigment network | CausalDDx | 38 | 3 | 35 | 143 | 141 | 2 | 0 | 7.895 | 98.601 | 13.953 |
| blue-whitish veil | Outcome | 43 | 25 | 18 | 138 | 125 | 13 | 0 | 58.140 | 90.580 | 61.728 |
| blue-whitish veil | CausalDDx | 43 | 22 | 21 | 138 | 130 | 8 | 0 | 51.163 | 94.203 | 60.274 |
| dotted or linear irregular vessels | Outcome | 16 | 0 | 16 | 165 | 165 | 0 | 0 | 0.000 | 100.000 | 0.000 |
| dotted or linear irregular vessels | CausalDDx | 16 | 0 | 16 | 165 | 165 | 0 | 0 | 0.000 | 100.000 | 0.000 |
| irregular pigmentation | Outcome | 57 | 16 | 41 | 124 | 107 | 17 | 0 | 28.070 | 86.290 | 35.556 |
| irregular pigmentation | CausalDDx | 57 | 16 | 41 | 124 | 113 | 11 | 0 | 28.070 | 91.129 | 38.095 |
| irregular streaks | Outcome | 46 | 20 | 26 | 135 | 127 | 8 | 0 | 43.478 | 94.074 | 54.054 |
| irregular streaks | CausalDDx | 46 | 16 | 30 | 135 | 126 | 9 | 0 | 34.783 | 93.333 | 45.070 |
| irregular dots or globules | Outcome | 91 | 65 | 26 | 90 | 64 | 26 | 0 | 71.429 | 71.111 | 71.429 |
| irregular dots or globules | CausalDDx | 91 | 48 | 43 | 90 | 72 | 18 | 0 | 52.747 | 80.000 | 61.146 |
| regression structures | Outcome | 47 | 16 | 31 | 134 | 118 | 16 | 0 | 34.043 | 88.060 | 40.506 |
| regression structures | CausalDDx | 47 | 16 | 31 | 134 | 113 | 21 | 0 | 34.043 | 84.328 | 38.095 |
| SkinCon | Outcome | 138 | 123 | 15 | 163 | 148 | 15 | 0 | 89.130 | 90.798 | 89.130 |
| SkinCon | CausalDDx | 138 | 121 | 17 | 163 | 144 | 19 | 0 | 87.681 | 88.344 | 87.050 |

Within each reference polarity, four columns count how often both policies, only Outcome, only CausalDDx or neither gave a correct answer.

| Item | Positive both | Outcome only | CausalDDx only | Neither | Negative both | Outcome only | CausalDDx only | Neither |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt total | 109 | 37 | 12 | 180 | 828 | 13 | 32 | 56 |
| atypical pigment network | 1 | 3 | 2 | 32 | 135 | 0 | 6 | 2 |
| blue-whitish veil | 21 | 4 | 1 | 17 | 124 | 1 | 6 | 7 |
| dotted or linear irregular vessels | 0 | 0 | 0 | 16 | 165 | 0 | 0 | 0 |
| irregular pigmentation | 13 | 3 | 3 | 38 | 104 | 3 | 9 | 8 |
| irregular streaks | 16 | 4 | 0 | 26 | 124 | 3 | 2 | 6 |
| irregular dots or globules | 48 | 17 | 0 | 26 | 64 | 0 | 8 | 18 |
| regression structures | 10 | 6 | 6 | 25 | 112 | 6 | 1 | 15 |
| SkinCon | 120 | 3 | 1 | 14 | 144 | 4 | 0 | 15 |
