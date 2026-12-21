# Reference labels and absence of findings

These descriptive counts use the frozen case cohorts separately. No model outputs enter the calculation. The combined negative requires all three major criteria to be absent. LR− divides the absence rate in melanoma by that in non-melanoma. Diagnostic odds use the uncorrected cross-product ratio for presence. Intervals use 10,000 lesion bootstrap draws within each split, seed 2027. An infinite ratio is retained. Any undefined replicate suppresses its interval.

## Train · Derm7pt

80 of 341 lesions have melanoma. The major criteria are atypical pigment network, blue-whitish veil, dotted or linear irregular vessels.

| Criterion | Absent | Melanoma if absent (n) | Base % | Melanoma if absent % | NPV % | LR− | Diagnostic odds ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| atypical pigment network | 269 | 37 | 23.460 [19.062, 27.859] | 13.755 [9.738, 18.008] | 86.245 [81.992, 90.253] | 0.520 [0.396, 0.647] | 9.297 [5.307, 17.422] |
| blue-whitish veil | 273 | 40 | 23.460 [19.062, 27.859] | 14.652 [10.623, 18.996] | 85.348 [81.004, 89.377] | 0.560 [0.436, 0.690] | 8.321 [4.673, 15.645] |
| dotted or linear irregular vessels | 320 | 65 | 23.460 [19.062, 27.859] | 20.312 [16.038, 24.765] | 79.688 [75.235, 83.962] | 0.832 [0.741, 0.918] | 9.808 [3.858, 36.857] |
| irregular dots or globules | 187 | 7 | 23.460 [19.062, 27.859] | 3.743 [1.136, 6.736] | 96.257 [93.258, 98.864] | 0.127 [0.041, 0.226] | 23.175 [11.523, 74.731] |
| irregular pigmentation | 241 | 35 | 23.460 [19.062, 27.859] | 14.523 [10.222, 19.124] | 85.477 [80.870, 89.764] | 0.554 [0.417, 0.702] | 4.816 [2.821, 8.359] |
| irregular streaks | 262 | 32 | 23.460 [19.062, 27.859] | 12.214 [8.364, 16.245] | 87.786 [83.721, 91.635] | 0.454 [0.333, 0.581] | 11.129 [6.341, 21.032] |
| regression structures | 257 | 45 | 23.460 [19.062, 27.859] | 17.510 [13.008, 22.348] | 82.490 [77.652, 86.975] | 0.693 [0.554, 0.835] | 3.365 [1.939, 5.854] |
| Any major criterion | 219 | 15 | 23.460 [19.062, 27.859] | 6.849 [3.721, 10.435] | 93.151 [89.552, 96.279] | 0.240 [0.135, 0.356] | 15.509 [8.682, 31.915] |

## Train · IU-Xray

469 cases have 841 explicitly labeled findings. 716 are absent (85.14%) and 125 are present. The absent-to-present ratio is 5.73. No unmentioned finding was imputed.

## Test · Derm7pt

101 of 395 lesions have melanoma. The major criteria are atypical pigment network, blue-whitish veil, dotted or linear irregular vessels.

| Criterion | Absent | Melanoma if absent (n) | Base % | Melanoma if absent % | NPV % | LR− | Diagnostic odds ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| atypical pigment network | 302 | 43 | 25.570 [21.266, 30.127] | 14.238 [10.443, 18.272] | 85.762 [81.728, 89.542] | 0.483 [0.373, 0.595] | 9.981 [5.994, 17.622] |
| blue-whitish veil | 320 | 53 | 25.570 [21.266, 30.127] | 16.562 [12.540, 20.767] | 83.438 [79.233, 87.423] | 0.578 [0.469, 0.689] | 8.956 [5.245, 16.211] |
| dotted or linear irregular vessels | 365 | 85 | 25.570 [21.266, 30.127] | 23.288 [19.137, 27.809] | 76.712 [72.191, 80.863] | 0.884 [0.806, 0.959] | 3.765 [1.705, 8.343] |
| irregular dots or globules | 218 | 17 | 25.570 [21.266, 30.127] | 7.798 [4.444, 11.468] | 92.202 [88.532, 95.556] | 0.246 [0.144, 0.362] | 10.679 [6.276, 20.737] |
| irregular pigmentation | 271 | 39 | 25.570 [21.266, 30.127] | 14.391 [10.305, 18.819] | 85.609 [81.181, 89.695] | 0.489 [0.366, 0.618] | 5.949 [3.651, 10.023] |
| irregular streaks | 301 | 42 | 25.570 [21.266, 30.127] | 13.953 [10.131, 18.060] | 86.047 [81.935, 89.869] | 0.472 [0.362, 0.585] | 10.395 [6.198, 18.497] |
| regression structures | 289 | 53 | 25.570 [21.266, 30.127] | 18.339 [13.978, 22.997] | 81.661 [77.003, 86.014] | 0.654 [0.525, 0.785] | 3.685 [2.260, 6.117] |
| Any major criterion | 241 | 12 | 25.570 [21.266, 30.127] | 4.979 [2.439, 7.884] | 95.021 [92.116, 97.551] | 0.153 [0.076, 0.240] | 26.129 [14.349, 57.917] |

## Test · IU-Xray

338 cases have 607 explicitly labeled findings. 556 are absent (91.60%) and 51 are present. The absent-to-present ratio is 10.90. No unmentioned finding was imputed.
