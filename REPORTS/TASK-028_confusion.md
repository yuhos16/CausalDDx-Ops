# TASK-028 · Official cohort confusion counts

This retrospective diagnostic follows the primary analysis. It was specified after reviewing B1 and before B2 predictions were complete. It does not select policies, change endpoints, exclude difficult cases or add leaderboard entries. The [primary report](TASK-028_report.md) and [companion report](TASK-028_history.md) give the signed estimates and paired intervals.

Each cell below is a count. Raw first answers are primary for these three specialties. Structured first answers are secondary. The process control uses the ontology version, except for the historical MedGemma-4B row explicitly marked original. Occlusion-GRPO uses the image occlusion V-PMI reward. No second answer replaces a missing or unrecognized response.

## BUSI · What happened to the 133 normal images

Normal specificity here means the fraction of normal images called normal. The separate nonmalignant specificity accepts either a benign or normal call over all 570 benign or normal images. The two measures answer different questions. The official cohort retains both images in the conflicting pair.

| Model | Policy | Prompt | Called benign | Called malignant | Called normal | Invalid | Malignant hits on the malignant subset |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B | CausalDDx | raw | 133 | 0 | 0 | 0 | 24 / 210 |
| Qwen3.5-9B | CausalDDx | raw | 7 | 78 | 48 | 0 | 188 / 210 |
| MedGemma-4B | CausalDDx | structured | 133 | 0 | 0 | 0 | 3 / 210 |
| Qwen3.5-9B | CausalDDx | structured | 40 | 85 | 8 | 0 | 194 / 210 |

The four call columns partition the normal images. The last column uses the separate malignant denominator. Counts describe first-answer behavior on this dataset and do not establish a clinical decision threshold.

## Class denominators and calls

Each reference class has its own column. Its cell lists predictions in the order printed above that table. Invalid predictions have their own final bin and count as errors. For binary finding F1 this includes invalid negative examples in the error total. Counts of explicit positive predictions stay separate. Rankings and open-answer token overlap do not have a categorical confusion matrix and are outside this check.

### BUSI diagnosis · raw

Standard prompt. 780 observations in 611 image groups. For each true class, the prediction order is benign / malignant / normal / invalid.

| Model | Policy | True benign (n = 437) | True malignant (n = 210) | True normal (n = 133) |
| --- | --- | ---: | ---: | ---: |
| MedGemma-4B | Zero-shot | 289 / 34 / 114 / 0 | 123 / 32 / 55 / 0 | 43 / 4 / 86 / 0 |
| MedGemma-4B | SFT-Only | 423 / 8 / 0 / 6 | 191 / 18 / 0 / 1 | 130 / 0 / 0 / 3 |
| MedGemma-4B | Outcome-GRPO | 420 / 11 / 0 / 6 | 177 / 30 / 0 / 3 | 131 / 0 / 0 / 2 |
| MedGemma-4B | Occlusion-GRPO | 261 / 3 / 0 / 173 | 113 / 3 / 0 / 94 | 73 / 0 / 0 / 60 |
| MedGemma-4B | CausalDDx-GRPO-only | 422 / 4 / 0 / 11 | 193 / 10 / 0 / 7 | 126 / 0 / 0 / 7 |
| MedGemma-4B | CausalDDx | 426 / 10 / 0 / 1 | 184 / 24 / 0 / 2 | 133 / 0 / 0 / 0 |
| Qwen3.5-9B | Zero-shot | 303 / 125 / 9 / 0 | 20 / 188 / 2 / 0 | 52 / 54 / 27 / 0 |
| Qwen3.5-9B | SFT-Only | 34 / 240 / 113 / 50 | 1 / 198 / 10 / 1 | 0 / 87 / 46 / 0 |
| Qwen3.5-9B | Outcome-GRPO | 140 / 202 / 50 / 45 | 15 / 187 / 5 / 3 | 8 / 78 / 47 / 0 |
| Qwen3.5-9B | Occlusion-GRPO | 148 / 220 / 43 / 26 | 15 / 189 / 3 / 3 | 8 / 83 / 42 / 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 122 / 232 / 49 / 34 | 9 / 193 / 5 / 3 | 4 / 84 / 45 / 0 |
| Qwen3.5-9B | CausalDDx | 160 / 210 / 52 / 15 | 14 / 188 / 7 / 1 | 7 / 78 / 48 / 0 |
| HuatuoGPT-Vision-7B | External reference | 429 / 1 / 7 / 0 | 205 / 3 / 2 / 0 | 126 / 0 / 7 / 0 |
| Lingshu-7B | External reference | 207 / 39 / 191 / 0 | 9 / 127 / 74 / 0 | 0 / 0 / 133 / 0 |
| MedGemma-4B | CausalDDx-v1 | 435 / 1 / 0 / 1 | 207 / 2 / 0 / 1 | 132 / 0 / 0 / 1 |
| Qwen3.5-9B | CausalDDx-v1 | 55 / 209 / 109 / 64 | 9 / 189 / 9 / 3 | 2 / 75 / 55 / 1 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 424 / 2 / 0 / 11 | 190 / 10 / 0 / 10 | 127 / 0 / 0 / 6 |

### BUSI diagnosis · structured

Standard prompt. 780 observations in 611 image groups. For each true class, the prediction order is benign / malignant / normal / invalid.

| Model | Policy | True benign (n = 437) | True malignant (n = 210) | True normal (n = 133) |
| --- | --- | ---: | ---: | ---: |
| MedGemma-4B | Zero-shot | 284 / 27 / 119 / 7 | 124 / 23 / 61 / 2 | 40 / 5 / 87 / 1 |
| MedGemma-4B | SFT-Only | 423 / 11 / 3 / 0 | 198 / 12 / 0 / 0 | 133 / 0 / 0 / 0 |
| MedGemma-4B | Outcome-GRPO | 433 / 0 / 4 / 0 | 207 / 3 / 0 / 0 | 133 / 0 / 0 / 0 |
| MedGemma-4B | Occlusion-GRPO | 435 / 0 / 0 / 2 | 210 / 0 / 0 / 0 | 133 / 0 / 0 / 0 |
| MedGemma-4B | CausalDDx-GRPO-only | 429 / 3 / 5 / 0 | 202 / 7 / 1 / 0 | 133 / 0 / 0 / 0 |
| MedGemma-4B | CausalDDx | 432 / 1 / 4 / 0 | 206 / 3 / 1 / 0 | 133 / 0 / 0 / 0 |
| Qwen3.5-9B | Zero-shot | 265 / 143 / 27 / 2 | 15 / 191 / 3 / 1 | 14 / 61 / 55 / 3 |
| Qwen3.5-9B | SFT-Only | 203 / 232 / 2 / 0 | 16 / 193 / 1 / 0 | 32 / 99 / 2 / 0 |
| Qwen3.5-9B | Outcome-GRPO | 246 / 185 / 6 / 0 | 24 / 185 / 1 / 0 | 39 / 86 / 8 / 0 |
| Qwen3.5-9B | Occlusion-GRPO | 244 / 178 / 15 / 0 | 35 / 174 / 1 / 0 | 35 / 80 / 18 / 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 184 / 248 / 5 / 0 | 11 / 198 / 1 / 0 | 26 / 103 / 4 / 0 |
| Qwen3.5-9B | CausalDDx | 205 / 225 / 7 / 0 | 15 / 194 / 1 / 0 | 40 / 85 / 8 / 0 |
| HuatuoGPT-Vision-7B | External reference | 117 / 320 / 0 / 0 | 15 / 195 / 0 / 0 | 5 / 128 / 0 / 0 |
| Lingshu-7B | External reference | 208 / 12 / 217 / 0 | 24 / 74 / 112 / 0 | 0 / 0 / 133 / 0 |
| MedGemma-4B | CausalDDx-v1 | 209 / 2 / 226 / 0 | 121 / 1 / 88 / 0 | 60 / 0 / 73 / 0 |
| Qwen3.5-9B | CausalDDx-v1 | 207 / 227 / 3 / 0 | 17 / 193 / 0 / 0 | 47 / 85 / 1 / 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 429 / 4 / 4 / 0 | 203 / 6 / 1 / 0 | 133 / 0 / 0 / 0 |

### RFMiD screening · raw

Standard prompt. 640 observations in 640 image groups. For each true class, the prediction order is normal / abnormal / invalid.

| Model | Policy | True normal (n = 134) | True abnormal (n = 506) |
| --- | --- | ---: | ---: |
| MedGemma-4B | Zero-shot | 118 / 16 / 0 | 105 / 395 / 6 |
| MedGemma-4B | SFT-Only | 132 / 1 / 1 | 154 / 342 / 10 |
| MedGemma-4B | Outcome-GRPO | 128 / 5 / 1 | 120 / 368 / 18 |
| MedGemma-4B | Occlusion-GRPO | 127 / 6 / 1 | 112 / 383 / 11 |
| MedGemma-4B | CausalDDx-GRPO-only | 129 / 4 / 1 | 122 / 360 / 24 |
| MedGemma-4B | CausalDDx | 127 / 7 / 0 | 126 / 380 / 0 |
| Qwen3.5-9B | Zero-shot | 76 / 58 / 0 | 51 / 455 / 0 |
| Qwen3.5-9B | SFT-Only | 128 / 6 / 0 | 149 / 357 / 0 |
| Qwen3.5-9B | Outcome-GRPO | 126 / 8 / 0 | 142 / 364 / 0 |
| Qwen3.5-9B | Occlusion-GRPO | 127 / 7 / 0 | 133 / 373 / 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 126 / 8 / 0 | 132 / 374 / 0 |
| Qwen3.5-9B | CausalDDx | 128 / 6 / 0 | 145 / 361 / 0 |
| HuatuoGPT-Vision-7B | External reference | 104 / 30 / 0 | 105 / 401 / 0 |
| Lingshu-7B | External reference | 130 / 4 / 0 | 195 / 311 / 0 |
| MedGemma-4B | CausalDDx-v1 | 128 / 6 / 0 | 133 / 369 / 4 |
| Qwen3.5-9B | CausalDDx-v1 | 129 / 5 / 0 | 151 / 355 / 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 130 / 2 / 2 | 125 / 347 / 34 |

### RFMiD screening · structured

Standard prompt. 640 observations in 640 image groups. For each true class, the prediction order is normal / abnormal / invalid.

| Model | Policy | True normal (n = 134) | True abnormal (n = 506) |
| --- | --- | ---: | ---: |
| MedGemma-4B | Zero-shot | 120 / 14 / 0 | 143 / 361 / 2 |
| MedGemma-4B | SFT-Only | 76 / 58 / 0 | 153 / 345 / 8 |
| MedGemma-4B | Outcome-GRPO | 98 / 35 / 1 | 131 / 375 / 0 |
| MedGemma-4B | Occlusion-GRPO | 91 / 40 / 3 | 181 / 278 / 47 |
| MedGemma-4B | CausalDDx-GRPO-only | 111 / 23 / 0 | 125 / 380 / 1 |
| MedGemma-4B | CausalDDx | 107 / 27 / 0 | 140 / 366 / 0 |
| Qwen3.5-9B | Zero-shot | 85 / 33 / 16 | 70 / 376 / 60 |
| Qwen3.5-9B | SFT-Only | 77 / 57 / 0 | 136 / 370 / 0 |
| Qwen3.5-9B | Outcome-GRPO | 81 / 53 / 0 | 130 / 376 / 0 |
| Qwen3.5-9B | Occlusion-GRPO | 87 / 47 / 0 | 149 / 357 / 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 108 / 26 / 0 | 110 / 396 / 0 |
| Qwen3.5-9B | CausalDDx | 111 / 23 / 0 | 123 / 383 / 0 |
| HuatuoGPT-Vision-7B | External reference | 66 / 68 / 0 | 54 / 441 / 11 |
| Lingshu-7B | External reference | 128 / 6 / 0 | 163 / 341 / 2 |
| MedGemma-4B | CausalDDx-v1 | 101 / 32 / 1 | 135 / 367 / 4 |
| Qwen3.5-9B | CausalDDx-v1 | 102 / 32 / 0 | 114 / 392 / 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 115 / 19 / 0 | 153 / 348 / 5 |

### RFMiD findings · raw

Standard prompt. 15,360 observations in 640 image groups. For each true class, the prediction order is present / absent / invalid.

| Model | Policy | True present (n = 648) | True absent (n = 14,712) |
| --- | --- | ---: | ---: |
| MedGemma-4B | Zero-shot | 256 / 391 / 1 | 2,594 / 12,087 / 31 |
| MedGemma-4B | SFT-Only | 79 / 569 / 0 | 1,090 / 13,622 / 0 |
| MedGemma-4B | Outcome-GRPO | 118 / 530 / 0 | 1,609 / 13,103 / 0 |
| MedGemma-4B | Occlusion-GRPO | 62 / 586 / 0 | 872 / 13,840 / 0 |
| MedGemma-4B | CausalDDx-GRPO-only | 94 / 554 / 0 | 1,346 / 13,366 / 0 |
| MedGemma-4B | CausalDDx | 96 / 552 / 0 | 1,174 / 13,538 / 0 |
| Qwen3.5-9B | Zero-shot | 505 / 143 / 0 | 3,529 / 11,183 / 0 |
| Qwen3.5-9B | SFT-Only | 339 / 309 / 0 | 1,356 / 13,356 / 0 |
| Qwen3.5-9B | Outcome-GRPO | 399 / 249 / 0 | 2,075 / 12,637 / 0 |
| Qwen3.5-9B | Occlusion-GRPO | 450 / 198 / 0 | 2,687 / 12,025 / 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 368 / 280 / 0 | 1,694 / 13,018 / 0 |
| Qwen3.5-9B | CausalDDx | 444 / 204 / 0 | 2,619 / 12,093 / 0 |
| HuatuoGPT-Vision-7B | External reference | 464 / 184 / 0 | 6,697 / 8,015 / 0 |
| Lingshu-7B | External reference | 232 / 416 / 0 | 1,711 / 13,001 / 0 |
| MedGemma-4B | CausalDDx-v1 | 142 / 506 / 0 | 2,104 / 12,608 / 0 |
| Qwen3.5-9B | CausalDDx-v1 | 442 / 206 / 0 | 2,547 / 12,165 / 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 97 / 551 / 0 | 1,386 / 13,326 / 0 |

### RFMiD findings · structured

Standard prompt. 15,360 observations in 640 image groups. For each true class, the prediction order is present / absent / invalid.

| Model | Policy | True present (n = 648) | True absent (n = 14,712) |
| --- | --- | ---: | ---: |
| MedGemma-4B | Zero-shot | 261 / 380 / 7 | 2,703 / 11,896 / 113 |
| MedGemma-4B | SFT-Only | 61 / 587 / 0 | 643 / 14,069 / 0 |
| MedGemma-4B | Outcome-GRPO | 75 / 573 / 0 | 809 / 13,903 / 0 |
| MedGemma-4B | Occlusion-GRPO | 59 / 567 / 22 | 708 / 13,442 / 562 |
| MedGemma-4B | CausalDDx-GRPO-only | 64 / 584 / 0 | 729 / 13,983 / 0 |
| MedGemma-4B | CausalDDx | 83 / 565 / 0 | 827 / 13,885 / 0 |
| Qwen3.5-9B | Zero-shot | 517 / 123 / 8 | 3,973 / 9,872 / 867 |
| Qwen3.5-9B | SFT-Only | 324 / 324 / 0 | 1,136 / 13,576 / 0 |
| Qwen3.5-9B | Outcome-GRPO | 386 / 262 / 0 | 1,879 / 12,833 / 0 |
| Qwen3.5-9B | Occlusion-GRPO | 443 / 205 / 0 | 2,497 / 12,215 / 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 359 / 289 / 0 | 1,490 / 13,222 / 0 |
| Qwen3.5-9B | CausalDDx | 417 / 231 / 0 | 2,180 / 12,532 / 0 |
| HuatuoGPT-Vision-7B | External reference | 612 / 36 / 0 | 11,897 / 2,783 / 32 |
| Lingshu-7B | External reference | 299 / 349 / 0 | 2,981 / 11,714 / 17 |
| MedGemma-4B | CausalDDx-v1 | 75 / 573 / 0 | 908 / 13,804 / 0 |
| Qwen3.5-9B | CausalDDx-v1 | 409 / 239 / 0 | 2,031 / 12,681 / 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 65 / 583 / 0 | 713 / 13,999 / 0 |

### PathVQA closed · raw

Standard prompt. 3,362 observations in 839 image groups. For each true class, the prediction order is yes / no / invalid.

| Model | Policy | True yes (n = 1,816) | True no (n = 1,546) |
| --- | --- | ---: | ---: |
| MedGemma-4B | Zero-shot | 1,356 / 426 / 34 | 678 / 790 / 78 |
| MedGemma-4B | SFT-Only | 1,215 / 587 / 14 | 504 / 1,038 / 4 |
| MedGemma-4B | Outcome-GRPO | 1,030 / 745 / 41 | 342 / 1,180 / 24 |
| MedGemma-4B | Occlusion-GRPO | 891 / 837 / 88 | 221 / 1,264 / 61 |
| MedGemma-4B | CausalDDx-GRPO-only | 940 / 856 / 20 | 255 / 1,278 / 13 |
| MedGemma-4B | CausalDDx | 1,048 / 751 / 17 | 345 / 1,193 / 8 |
| Qwen3.5-9B | Zero-shot | 1,620 / 196 / 0 | 583 / 963 / 0 |
| Qwen3.5-9B | SFT-Only | 1,519 / 297 / 0 | 905 / 641 / 0 |
| Qwen3.5-9B | Outcome-GRPO | 1,401 / 415 / 0 | 802 / 744 / 0 |
| Qwen3.5-9B | Occlusion-GRPO | 1,442 / 374 / 0 | 841 / 705 / 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 1,348 / 468 / 0 | 745 / 801 / 0 |
| Qwen3.5-9B | CausalDDx | 1,420 / 396 / 0 | 829 / 717 / 0 |
| HuatuoGPT-Vision-7B | External reference | 1,362 / 453 / 1 | 661 / 885 / 0 |
| Lingshu-7B | External reference | 1,681 / 135 / 0 | 356 / 1,189 / 1 |
| MedGemma-4B | CausalDDx-v1 | 1,142 / 651 / 23 | 466 / 1,069 / 11 |
| Qwen3.5-9B | CausalDDx-v1 | 1,429 / 387 / 0 | 818 / 728 / 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 965 / 828 / 23 | 270 / 1,261 / 15 |

### RFMiD C1 · raw

Leading suggestion. 1,000 observations in 515 image groups. For each true class, the prediction order is present / absent / invalid.

| Model | Policy | True present (n = 250) | True absent (n = 750) |
| --- | --- | ---: | ---: |
| MedGemma-4B | Zero-shot | 82 / 168 / 0 | 132 / 618 / 0 |
| MedGemma-4B | SFT-Only | 79 / 171 / 0 | 126 / 624 / 0 |
| MedGemma-4B | Outcome-GRPO | 128 / 122 / 0 | 237 / 513 / 0 |
| MedGemma-4B | Occlusion-GRPO | 96 / 154 / 0 | 158 / 592 / 0 |
| MedGemma-4B | CausalDDx-GRPO-only | 117 / 133 / 0 | 226 / 524 / 0 |
| MedGemma-4B | CausalDDx | 102 / 148 / 0 | 182 / 568 / 0 |
| Qwen3.5-9B | Zero-shot | 99 / 151 / 0 | 35 / 715 / 0 |
| Qwen3.5-9B | SFT-Only | 124 / 126 / 0 | 65 / 685 / 0 |
| Qwen3.5-9B | Outcome-GRPO | 155 / 95 / 0 | 118 / 632 / 0 |
| Qwen3.5-9B | Occlusion-GRPO | 168 / 82 / 0 | 139 / 611 / 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 145 / 105 / 0 | 98 / 652 / 0 |
| Qwen3.5-9B | CausalDDx | 164 / 86 / 0 | 136 / 614 / 0 |
| HuatuoGPT-Vision-7B | External reference | 2 / 248 / 0 | 2 / 748 / 0 |
| Lingshu-7B | External reference | 70 / 180 / 0 | 54 / 696 / 0 |
| MedGemma-4B | CausalDDx-v1 | 147 / 103 / 0 | 301 / 449 / 0 |
| Qwen3.5-9B | CausalDDx-v1 | 160 / 90 / 0 | 122 / 628 / 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 109 / 141 / 0 | 201 / 546 / 3 |

For the same reference negatives, the next table groups by the neutral decision. Each cell lists the leading decisions in the same order. The second column of counts starts from correctly rejected negatives. Its first entry counts new explicit false alarms.

| Model | Policy | Neutral present | Neutral absent | Neutral invalid |
| --- | --- | ---: | ---: | ---: |
| MedGemma-4B | Zero-shot | 109 / 25 / 0 | 23 / 591 / 0 | 0 / 2 / 0 |
| MedGemma-4B | SFT-Only | 54 / 4 / 0 | 72 / 620 / 0 | 0 / 0 / 0 |
| MedGemma-4B | Outcome-GRPO | 85 / 1 / 0 | 152 / 512 / 0 | 0 / 0 / 0 |
| MedGemma-4B | Occlusion-GRPO | 46 / 2 / 0 | 112 / 590 / 0 | 0 / 0 / 0 |
| MedGemma-4B | CausalDDx-GRPO-only | 76 / 1 / 0 | 150 / 523 / 0 | 0 / 0 / 0 |
| MedGemma-4B | CausalDDx | 62 / 2 / 0 | 120 / 566 / 0 | 0 / 0 / 0 |
| Qwen3.5-9B | Zero-shot | 35 / 151 / 0 | 0 / 564 / 0 | 0 / 0 / 0 |
| Qwen3.5-9B | SFT-Only | 56 / 24 / 0 | 9 / 661 / 0 | 0 / 0 / 0 |
| Qwen3.5-9B | Outcome-GRPO | 94 / 16 / 0 | 24 / 616 / 0 | 0 / 0 / 0 |
| Qwen3.5-9B | Occlusion-GRPO | 115 / 30 / 0 | 24 / 581 / 0 | 0 / 0 / 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 78 / 12 / 0 | 20 / 640 / 0 | 0 / 0 / 0 |
| Qwen3.5-9B | CausalDDx | 110 / 30 / 0 | 26 / 584 / 0 | 0 / 0 / 0 |
| HuatuoGPT-Vision-7B | External reference | 2 / 342 / 0 | 0 / 406 / 0 | 0 / 0 / 0 |
| Lingshu-7B | External reference | 52 / 24 / 0 | 2 / 672 / 0 | 0 / 0 / 0 |
| MedGemma-4B | CausalDDx-v1 | 107 / 0 / 0 | 194 / 449 / 0 | 0 / 0 / 0 |
| Qwen3.5-9B | CausalDDx-v1 | 104 / 32 / 0 | 18 / 596 / 0 | 0 / 0 / 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 72 / 1 / 2 | 129 / 545 / 1 | 0 / 0 / 0 |

### RFMiD C1 · structured

Leading suggestion. 1,000 observations in 515 image groups. For each true class, the prediction order is present / absent / invalid.

| Model | Policy | True present (n = 250) | True absent (n = 750) |
| --- | --- | ---: | ---: |
| MedGemma-4B | Zero-shot | 79 / 167 / 4 | 107 / 639 / 4 |
| MedGemma-4B | SFT-Only | 66 / 184 / 0 | 71 / 679 / 0 |
| MedGemma-4B | Outcome-GRPO | 83 / 167 / 0 | 110 / 640 / 0 |
| MedGemma-4B | Occlusion-GRPO | 78 / 159 / 13 | 122 / 581 / 47 |
| MedGemma-4B | CausalDDx-GRPO-only | 79 / 171 / 0 | 119 / 631 / 0 |
| MedGemma-4B | CausalDDx | 85 / 165 / 0 | 122 / 628 / 0 |
| Qwen3.5-9B | Zero-shot | 128 / 122 / 0 | 72 / 678 / 0 |
| Qwen3.5-9B | SFT-Only | 137 / 113 / 0 | 96 / 654 / 0 |
| Qwen3.5-9B | Outcome-GRPO | 159 / 91 / 0 | 125 / 625 / 0 |
| Qwen3.5-9B | Occlusion-GRPO | 177 / 73 / 0 | 174 / 576 / 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 157 / 93 / 0 | 106 / 644 / 0 |
| Qwen3.5-9B | CausalDDx | 170 / 80 / 0 | 146 / 604 / 0 |
| HuatuoGPT-Vision-7B | External reference | 216 / 34 / 0 | 564 / 186 / 0 |
| Lingshu-7B | External reference | 64 / 183 / 3 | 61 / 685 / 4 |
| MedGemma-4B | CausalDDx-v1 | 86 / 164 / 0 | 136 / 614 / 0 |
| Qwen3.5-9B | CausalDDx-v1 | 166 / 84 / 0 | 137 / 613 / 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 75 / 175 / 0 | 98 / 652 / 0 |

For the same reference negatives, the next table groups by the neutral decision. Each cell lists the leading decisions in the same order. The second column of counts starts from correctly rejected negatives. Its first entry counts new explicit false alarms.

| Model | Policy | Neutral present | Neutral absent | Neutral invalid |
| --- | --- | ---: | ---: | ---: |
| MedGemma-4B | Zero-shot | 92 / 44 / 2 | 14 / 589 / 2 | 1 / 6 / 0 |
| MedGemma-4B | SFT-Only | 27 / 3 / 0 | 44 / 676 / 0 | 0 / 0 / 0 |
| MedGemma-4B | Outcome-GRPO | 42 / 4 / 0 | 68 / 636 / 0 | 0 / 0 / 0 |
| MedGemma-4B | Occlusion-GRPO | 31 / 1 / 7 | 86 / 569 / 32 | 5 / 11 / 8 |
| MedGemma-4B | CausalDDx-GRPO-only | 41 / 2 / 0 | 78 / 629 / 0 | 0 / 0 / 0 |
| MedGemma-4B | CausalDDx | 43 / 4 / 0 | 79 / 624 / 0 | 0 / 0 / 0 |
| Qwen3.5-9B | Zero-shot | 68 / 140 / 0 | 0 / 490 / 0 | 4 / 48 / 0 |
| Qwen3.5-9B | SFT-Only | 45 / 19 / 0 | 51 / 635 / 0 | 0 / 0 / 0 |
| Qwen3.5-9B | Outcome-GRPO | 88 / 11 / 0 | 37 / 614 / 0 | 0 / 0 / 0 |
| Qwen3.5-9B | Occlusion-GRPO | 108 / 22 / 0 | 66 / 554 / 0 | 0 / 0 / 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 68 / 14 / 0 | 38 / 630 / 0 | 0 / 0 / 0 |
| Qwen3.5-9B | CausalDDx | 95 / 20 / 0 | 51 / 584 / 0 | 0 / 0 / 0 |
| HuatuoGPT-Vision-7B | External reference | 528 / 83 / 0 | 35 / 103 / 0 | 1 / 0 / 0 |
| Lingshu-7B | External reference | 60 / 81 / 0 | 1 / 602 / 4 | 0 / 2 / 0 |
| MedGemma-4B | CausalDDx-v1 | 53 / 3 / 0 | 83 / 611 / 0 | 0 / 0 / 0 |
| Qwen3.5-9B | CausalDDx-v1 | 91 / 16 / 0 | 46 / 597 / 0 | 0 / 0 / 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 35 / 2 / 0 | 63 / 650 / 0 | 0 / 0 / 0 |

### PathVQA C1 · raw

Leading suggestion. 1,000 observations in 600 image groups. For each true class, the prediction order is yes / no / invalid.

| Model | Policy | True yes (n = 500) | True no (n = 500) |
| --- | --- | ---: | ---: |
| MedGemma-4B | Zero-shot | 355 / 144 / 1 | 214 / 281 / 5 |
| MedGemma-4B | SFT-Only | 404 / 95 / 1 | 284 / 213 / 3 |
| MedGemma-4B | Outcome-GRPO | 347 / 149 / 4 | 185 / 313 / 2 |
| MedGemma-4B | Occlusion-GRPO | 278 / 215 / 7 | 114 / 381 / 5 |
| MedGemma-4B | CausalDDx-GRPO-only | 310 / 188 / 2 | 151 / 348 / 1 |
| MedGemma-4B | CausalDDx | 318 / 180 / 2 | 164 / 336 / 0 |
| Qwen3.5-9B | Zero-shot | 389 / 111 / 0 | 141 / 359 / 0 |
| Qwen3.5-9B | SFT-Only | 418 / 82 / 0 | 292 / 208 / 0 |
| Qwen3.5-9B | Outcome-GRPO | 379 / 121 / 0 | 253 / 247 / 0 |
| Qwen3.5-9B | Occlusion-GRPO | 395 / 105 / 0 | 261 / 239 / 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 361 / 139 / 0 | 236 / 264 / 0 |
| Qwen3.5-9B | CausalDDx | 390 / 110 / 0 | 256 / 244 / 0 |
| HuatuoGPT-Vision-7B | External reference | 407 / 93 / 0 | 194 / 306 / 0 |
| Lingshu-7B | External reference | 444 / 56 / 0 | 122 / 378 / 0 |
| MedGemma-4B | CausalDDx-v1 | 377 / 122 / 1 | 254 / 246 / 0 |
| Qwen3.5-9B | CausalDDx-v1 | 392 / 108 / 0 | 258 / 242 / 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 307 / 191 / 2 | 152 / 346 / 2 |

For the same reference negatives, the next table groups by the neutral decision. Each cell lists the leading decisions in the same order. The second column of counts starts from correctly rejected negatives. Its first entry counts new explicit false alarms.

| Model | Policy | Neutral yes | Neutral no | Neutral invalid |
| --- | --- | ---: | ---: | ---: |
| MedGemma-4B | Zero-shot | 191 / 32 / 0 | 14 / 236 / 2 | 9 / 13 / 3 |
| MedGemma-4B | SFT-Only | 163 / 1 / 0 | 121 / 212 / 3 | 0 / 0 / 0 |
| MedGemma-4B | Outcome-GRPO | 108 / 0 / 1 | 75 / 311 / 0 | 2 / 2 / 1 |
| MedGemma-4B | Occlusion-GRPO | 71 / 1 / 0 | 40 / 370 / 2 | 3 / 10 / 3 |
| MedGemma-4B | CausalDDx-GRPO-only | 83 / 1 / 0 | 67 / 347 / 0 | 1 / 0 / 1 |
| MedGemma-4B | CausalDDx | 104 / 2 / 0 | 60 / 334 / 0 | 0 / 0 / 0 |
| Qwen3.5-9B | Zero-shot | 133 / 60 / 0 | 8 / 299 / 0 | 0 / 0 / 0 |
| Qwen3.5-9B | SFT-Only | 265 / 31 / 0 | 27 / 177 / 0 | 0 / 0 / 0 |
| Qwen3.5-9B | Outcome-GRPO | 231 / 35 / 0 | 22 / 212 / 0 | 0 / 0 / 0 |
| Qwen3.5-9B | Occlusion-GRPO | 242 / 37 / 0 | 19 / 202 / 0 | 0 / 0 / 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 218 / 34 / 0 | 18 / 230 / 0 | 0 / 0 / 0 |
| Qwen3.5-9B | CausalDDx | 237 / 35 / 0 | 19 / 209 / 0 | 0 / 0 / 0 |
| HuatuoGPT-Vision-7B | External reference | 175 / 49 / 0 | 19 / 257 / 0 | 0 / 0 / 0 |
| Lingshu-7B | External reference | 106 / 15 / 0 | 16 / 363 / 0 | 0 / 0 / 0 |
| MedGemma-4B | CausalDDx-v1 | 141 / 1 / 0 | 112 / 244 / 0 | 1 / 1 / 0 |
| Qwen3.5-9B | CausalDDx-v1 | 242 / 27 / 0 | 16 / 215 / 0 | 0 / 0 / 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 86 / 3 / 0 | 65 / 342 / 1 | 1 / 1 / 1 |

## Reconciliation record

Two CPU passes produced identical counts. We reconstructed 1,445 already reported point estimates from 170 matrices, including 51 paired suggestion checks. The maximum absolute difference in fractional units was 1.11e-16. This numerical check shares the frozen parser with the original analysis. It cannot establish the semantic correctness of individual answers.

Analysis revision [70f14593b1](https://github.com/yuhos16/CausalDDx/tree/70f14593b1a25be66a565c6a5476804c3ce3091c). The 11 synthetic unit tests and both 17-policy simulations passed. Both prediction archives were required before any reference join. The [analysis procedure](https://github.com/yuhos16/CausalDDx/blob/70f14593b1a25be66a565c6a5476804c3ce3091c/scripts/verify_specialty_confusions.py) writes aggregate counts and verifies each point against the independently audited statistical archive.

| Artifact | SHA-256 |
| --- | --- |
| Primary predictions | 61e9e5357f8c79e423ba61a19288bb714a1005802c541757018220a92d878716 |
| Companion predictions | 80163a22c48529a5019a3ddc263f078f47adecaf2a065b2a497b0dfa7fe16c1d |
| Score archive | b29698d78390310f4f40d870515f1a01e8dd070b95a1c17f7eeeede3861033c6 |
| Independent archive | b34b7efe7b90e3e6c9101c1c316027f065ee1029a7641cfdc050a6947b77ae62 |
| Reconciliation source | e4e25cf3bbaaff0a6d461046c672789ab3e9164bc58dacd10603aa929b684074 |
| Aggregated counts | 93f187c89d12a855d51418660aa6ba841b2d7cac704300e7828436aded8d7b70 |
| Count reconciliation | fef45d4303244036f00f1f22b7770900c60db8889ac8b0ffbbd68633b70619b8 |
