# TASK-005 · Compare training claim mix for q9 through step 400

## Compare training claim mix for q9 through step 400 · 2026-12-17T05:27:56Z

Across the first 400 matched updates of q9_cvc_acl_v4, the frozen v4 rule rewarded 419/1,993 (21.02%) of contradicted present claims in archived v3 responses and 388/1,540 (25.19%) in the new responses. SkinCon contributed 299 of the 388 rewarded v4 errors, with 299/559 (53.49%) within its own stratum.

| Policy | Training prompt | Claims | Labeled | Extra | True + | True − | Rewarded + errors | Rewarded − errors | Mean true + | Mean true − | Process true + | Process true − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| v3 rescored | diagnosis | 38401 | 38321 | 6 | 4685 | 30259 | 94/955 (9.84%) | 297/2,422 (12.26%) | +0.0685 | +0.3502 | +0.0342 | +0.1694 |
| v3 rescored | checklist | 12799 | 12799 | 0 | 2041 | 9224 | 24/416 (5.77%) | 151/1,118 (13.51%) | +0.0625 | +0.2971 | +0.0903 | +0.3031 |
| v3 rescored | skin | 19200 | 19200 | 0 | 6136 | 12249 | 301/607 (49.59%) | 16/208 (7.69%) | +0.8306 | +0.4758 | +0.8169 | +0.4776 |
| v3 rescored | risk | 36288 | 12224 | 18 | 12224 | 0 | — | — | +0.3495 | — | +0.1525 | — |
| v3 rescored | choice | 35814 | 16401 | 6 | 16401 | 0 | — | — | +0.2876 | — | +0.1262 | — |
| v3 rescored | disease | 22914 | 8287 | 13 | 8287 | 0 | — | — | +0.4663 | — | +0.2011 | — |
| v3 rescored | xray | 6400 | 6400 | 0 | 927 | 5433 | 0/15 (0.00%) | 8/25 (32.00%) | -0.0049 | +0.6971 | -0.0011 | +0.6972 |
| v3 rescored | All | 171816 | 113632 | 43 | 50701 | 57165 | 419/1,993 (21.02%) | 472/3,773 (12.51%) | +0.3628 | +0.4015 | +0.2161 | +0.3072 |
| v4 | diagnosis | 38400 | 38322 | 9 | 4135 | 30888 | 65/633 (10.27%) | 248/2,666 (9.30%) | +0.1447 | +0.3922 | +0.0651 | +0.2008 |
| v4 | checklist | 12799 | 12799 | 0 | 1855 | 9307 | 24/333 (7.21%) | 159/1,304 (12.19%) | +0.1285 | +0.2919 | +0.1469 | +0.2970 |
| v4 | skin | 19200 | 19200 | 0 | 6116 | 12297 | 299/559 (53.49%) | 16/228 (7.02%) | +0.8339 | +0.4728 | +0.8206 | +0.4748 |
| v4 | risk | 38416 | 12126 | 15 | 12126 | 0 | — | — | +0.3853 | — | +0.1674 | — |
| v4 | choice | 37918 | 16518 | 10 | 16518 | 0 | — | — | +0.3088 | — | +0.1369 | — |
| v4 | disease | 24299 | 8293 | 12 | 8293 | 0 | — | — | +0.4919 | — | +0.2090 | — |
| v4 | xray | 6400 | 6400 | 0 | 926 | 5433 | 0/15 (0.00%) | 8/26 (30.77%) | -0.0036 | +0.6969 | -0.0007 | +0.6971 |
| v4 | All | 177432 | 113658 | 46 | 49969 | 57925 | 388/1,540 (25.19%) | 431/4,224 (10.20%) | +0.3960 | +0.4218 | +0.2318 | +0.3209 |

The two columns for rewarded errors display counts over contradicted claims of the respective sign. All claims come from the training stream on identical prompts and in the same order. Both columns use the same frozen v4 coefficients and charge every identifiable repeat −0.5. The older stream was rescored without changing its historical training. The last two columns isolate the additive process advantage per observation token after the group scaling. Cells with no annotated examples are undefined. Unlabeled claims do not become negatives.

| Restricted overlap | Shared keys | v3 rescored | v4 | Mean absolute difference |
| --- | ---: | ---: | ---: | ---: |
| present correct | 9318 | +0.2120 | +0.2121 | +0.0063 |
| present error | 414 | -0.5688 | -0.5690 | +0.0104 |
| absent correct | 5056 | +0.3920 | +0.3920 | +0.0032 |
| absent error | 609 | -0.2964 | -0.2968 | +0.0028 |

Overlap uses one mean per shared training case, prompt format, concept, polarity and correctness stratum with first mentions only. Each key has equal weight. This changes the estimand from the overall occurrence-weighted fit. The comparison distinguishes changes in the set and frequency of generated claims from changes in scores for the same claims. No label from a development or test partition was used, and this analysis does not modify the fit. Matched schedule digest 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Aggregate SHA-256 c21540df8487849fad47b76eb13477dc99cdabaeba443240a9477ab1b8d23a2c.

## Compare training claim mix for q9 through step 600 · 2026-12-17T05:54:47Z

Across the first 600 matched updates of q9_cvc_acl_v4, the frozen v4 rule rewarded 647/2,737 (23.64%) of contradicted present claims in archived v3 responses and 565/2,019 (27.98%) in the new responses. SkinCon contributed 428 of the 565 rewarded v4 errors, with 428/720 (59.44%) within its own stratum.

| Policy | Training prompt | Claims | Labeled | Extra | True + | True − | Rewarded + errors | Rewarded − errors | Mean true + | Mean true − | Process true + | Process true − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| v3 rescored | diagnosis | 57604 | 57490 | 7 | 6963 | 45725 | 143/1,257 (11.38%) | 440/3,545 (12.41%) | +0.0567 | +0.3472 | +0.0303 | +0.1694 |
| v3 rescored | checklist | 19199 | 19199 | 0 | 3091 | 13934 | 48/634 (7.57%) | 207/1,540 (13.44%) | +0.0445 | +0.3004 | +0.0686 | +0.3054 |
| v3 rescored | skin | 28800 | 28800 | 0 | 9247 | 18497 | 456/807 (56.51%) | 16/249 (6.43%) | +0.8260 | +0.4742 | +0.8171 | +0.4758 |
| v3 rescored | risk | 51838 | 16784 | 28 | 16784 | 0 | — | — | +0.3792 | — | +0.1785 | — |
| v3 rescored | choice | 51441 | 23087 | 18 | 23087 | 0 | — | — | +0.3518 | — | +0.1818 | — |
| v3 rescored | disease | 32968 | 11895 | 18 | 11895 | 0 | — | — | +0.5281 | — | +0.2644 | — |
| v3 rescored | xray | 9600 | 9600 | 0 | 1295 | 8225 | 0/39 (0.00%) | 24/41 (58.54%) | -0.0054 | +0.6967 | -0.0026 | +0.6968 |
| v3 rescored | All | 251450 | 166855 | 71 | 72362 | 86381 | 647/2,737 (23.64%) | 687/5,375 (12.78%) | +0.3998 | +0.4002 | +0.2531 | +0.3072 |
| v4 | diagnosis | 57601 | 57498 | 12 | 6060 | 46869 | 90/789 (11.41%) | 358/3,780 (9.47%) | +0.1458 | +0.4003 | +0.0668 | +0.2083 |
| v4 | checklist | 19199 | 19199 | 0 | 2805 | 14094 | 47/474 (9.92%) | 215/1,826 (11.77%) | +0.1127 | +0.2939 | +0.1275 | +0.2979 |
| v4 | skin | 28800 | 28800 | 0 | 9195 | 18584 | 428/720 (59.44%) | 16/301 (5.32%) | +0.8302 | +0.4702 | +0.8214 | +0.4720 |
| v4 | risk | 57217 | 17098 | 20 | 17098 | 0 | — | — | +0.4223 | — | +0.1947 | — |
| v4 | choice | 56950 | 23720 | 16 | 23720 | 0 | — | — | +0.3732 | — | +0.1861 | — |
| v4 | disease | 36494 | 12288 | 17 | 12288 | 0 | — | — | +0.5510 | — | +0.2633 | — |
| v4 | xray | 9600 | 9600 | 0 | 1287 | 8228 | 0/36 (0.00%) | 24/49 (48.98%) | -0.0019 | +0.6965 | +0.0005 | +0.6967 |
| v4 | All | 265861 | 168203 | 65 | 72453 | 87775 | 565/2,019 (27.98%) | 613/5,956 (10.29%) | +0.4372 | +0.4258 | +0.2663 | +0.3243 |

The two columns for rewarded errors display counts over contradicted claims of the respective sign. All claims come from the training stream on identical prompts and in the same order. Both columns use the same frozen v4 coefficients and charge every identifiable repeat −0.5. The older stream was rescored without changing its historical training. The last two columns isolate the additive process advantage per observation token after the group scaling. Cells with no annotated examples are undefined. Unlabeled claims do not become negatives.

| Restricted overlap | Shared keys | v3 rescored | v4 | Mean absolute difference |
| --- | ---: | ---: | ---: | ---: |
| present correct | 12689 | +0.2658 | +0.2662 | +0.0071 |
| present error | 476 | -0.5182 | -0.5173 | +0.0103 |
| absent correct | 6474 | +0.3926 | +0.3927 | +0.0035 |
| absent error | 701 | -0.2866 | -0.2867 | +0.0027 |

Overlap uses one mean per shared training case, prompt format, concept, polarity and correctness stratum with first mentions only. Each key has equal weight. This changes the estimand from the overall occurrence-weighted fit. The comparison distinguishes changes in the set and frequency of generated claims from changes in scores for the same claims. No label from a development or test partition was used, and this analysis does not modify the fit. Matched schedule digest 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Aggregate SHA-256 0d90e07fec91da69085d11ec928f4eba2f8393314a408c2de0f30114f0d76604.

## Compare training claim mix for mg4 through step 200 · 2026-12-17T06:57:32Z

Across the first 200 matched updates of mg4_cvc_acl_v4, the frozen v4 rule rewarded 315/1,740 (18.10%) of contradicted present claims in archived v3 responses and 318/1,542 (20.62%) in the new responses. SkinCon contributed 158 of the 318 rewarded v4 errors, with 158/336 (47.02%) within its own stratum.

| Policy | Training prompt | Claims | Labeled | Extra | True + | True − | Rewarded + errors | Rewarded − errors | Mean true + | Mean true − | Process true + | Process true − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| v3 rescored | diagnosis | 19200 | 18844 | 239 | 1678 | 14254 | 118/959 (12.30%) | 347/1,953 (17.77%) | -0.0677 | +0.2016 | -0.0332 | +0.0584 |
| v3 rescored | checklist | 6399 | 6399 | 0 | 822 | 4311 | 39/401 (9.73%) | 80/865 (9.25%) | +0.0972 | -0.0908 | +0.1184 | -0.0712 |
| v3 rescored | skin | 9602 | 9599 | 0 | 2966 | 6119 | 158/360 (43.89%) | 16/154 (10.39%) | +0.6078 | +0.4016 | +0.5946 | +0.4082 |
| v3 rescored | risk | 19952 | 6339 | 16 | 6339 | 0 | — | — | +0.0837 | — | -0.0096 | — |
| v3 rescored | choice | 20236 | 8437 | 16 | 8437 | 0 | — | — | +0.1598 | — | +0.0226 | — |
| v3 rescored | disease | 12514 | 4311 | 10 | 4311 | 0 | — | — | +0.3061 | — | +0.0723 | — |
| v3 rescored | xray | 3200 | 3200 | 0 | 417 | 2724 | 0/20 (0.00%) | 16/39 (41.03%) | +0.3804 | +0.9318 | +0.3750 | +0.9296 |
| v3 rescored | All | 91103 | 57129 | 281 | 24970 | 27408 | 315/1,740 (18.10%) | 459/3,011 (15.24%) | +0.2053 | +0.2728 | +0.0962 | +0.2027 |
| v4 | diagnosis | 19199 | 18055 | 29 | 1453 | 13782 | 122/856 (14.25%) | 340/1,964 (17.31%) | +0.0324 | +0.2304 | -0.0007 | +0.0680 |
| v4 | checklist | 6400 | 6395 | 0 | 754 | 4379 | 38/331 (11.48%) | 80/931 (8.59%) | +0.1556 | -0.1006 | +0.1578 | -0.0815 |
| v4 | skin | 9603 | 9599 | 0 | 2945 | 6141 | 158/336 (47.02%) | 16/177 (9.04%) | +0.6151 | +0.3972 | +0.5971 | +0.4031 |
| v4 | risk | 20414 | 6341 | 17 | 6341 | 0 | — | — | +0.0855 | — | -0.0083 | — |
| v4 | choice | 20681 | 8419 | 8 | 8419 | 0 | — | — | +0.1692 | — | +0.0231 | — |
| v4 | disease | 12846 | 4328 | 6 | 4328 | 0 | — | — | +0.3133 | — | +0.0716 | — |
| v4 | xray | 3202 | 3199 | 0 | 413 | 2725 | 0/19 (0.00%) | 16/42 (38.10%) | +0.3911 | +0.9315 | +0.3844 | +0.9292 |
| v4 | All | 92345 | 56336 | 60 | 24653 | 27027 | 318/1,542 (20.62%) | 452/3,114 (14.52%) | +0.2215 | +0.2854 | +0.1009 | +0.2067 |

The two columns for rewarded errors display counts over contradicted claims of the respective sign. All claims come from the training stream on identical prompts and in the same order. Both columns use the same frozen v4 coefficients and charge every identifiable repeat −0.5. The older stream was rescored without changing its historical training. The last two columns isolate the additive process advantage per observation token after the group scaling. Cells with no annotated examples are undefined. Unlabeled claims do not become negatives.

| Restricted overlap | Shared keys | v3 rescored | v4 | Mean absolute difference |
| --- | ---: | ---: | ---: | ---: |
| present correct | 5147 | +0.0167 | +0.0169 | +0.0058 |
| present error | 427 | -0.7158 | -0.7128 | +0.0079 |
| absent correct | 3181 | +0.1461 | +0.1460 | +0.0089 |
| absent error | 546 | -0.5981 | -0.5974 | +0.0055 |

Overlap uses one mean per shared training case, prompt format, concept, polarity and correctness stratum with first mentions only. Each key has equal weight. This changes the estimand from the overall occurrence-weighted fit. The comparison distinguishes changes in the set and frequency of generated claims from changes in scores for the same claims. No label from a development or test partition was used, and this analysis does not modify the fit. Matched schedule digest 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Aggregate SHA-256 22d59d123ed8536723a52328f9ad415089f801eb2a2e155a3dafb37b4b057030.

## Compare training claim mix for mg4 through step 400 · 2026-12-17T07:19:33Z

Recovered the step 400 comparison by awaiting the completed receipt audit. All 400 prompt batches match and the current stream agrees with its recorded digest. Across the first 400 matched updates of mg4_cvc_acl_v4, the frozen v4 rule rewarded 594/3,167 (18.76%) of contradicted present claims in archived v3 responses and 618/3,078 (20.08%) in the new responses. SkinCon contributed 298 of the 618 rewarded v4 errors, with 298/651 (45.78%) within its own stratum.

| Policy | Training prompt | Claims | Labeled | Extra | True + | True − | Rewarded + errors | Rewarded − errors | Mean true + | Mean true − | Process true + | Process true − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| v3 rescored | diagnosis | 38400 | 36912 | 3632 | 2968 | 29128 | 237/1,639 (14.46%) | 659/3,177 (20.74%) | -0.0505 | +0.2034 | -0.0314 | +0.0570 |
| v3 rescored | checklist | 12798 | 12798 | 0 | 1584 | 8867 | 63/772 (8.16%) | 176/1,575 (11.17%) | -0.0723 | -0.0734 | -0.0449 | -0.0599 |
| v3 rescored | skin | 19204 | 19200 | 0 | 6077 | 12128 | 294/728 (40.38%) | 64/267 (23.97%) | +0.6118 | +0.4108 | +0.6075 | +0.4154 |
| v3 rescored | risk | 40280 | 12235 | 144 | 12235 | 0 | — | — | +0.1729 | — | +0.0374 | — |
| v3 rescored | choice | 40691 | 16303 | 130 | 16303 | 0 | — | — | +0.2298 | — | +0.0627 | — |
| v3 rescored | disease | 24936 | 8356 | 131 | 8356 | 0 | — | — | +0.3707 | — | +0.1194 | — |
| v3 rescored | xray | 6400 | 6400 | 0 | 871 | 5420 | 0/28 (0.00%) | 40/81 (49.38%) | +0.3782 | +0.9341 | +0.3722 | +0.9330 |
| v3 rescored | All | 182709 | 112204 | 4037 | 48394 | 55543 | 594/3,167 (18.76%) | 939/5,100 (18.41%) | +0.2633 | +0.2758 | +0.1308 | +0.2020 |
| v4 | diagnosis | 38398 | 34833 | 47 | 3283 | 26566 | 258/1,703 (15.15%) | 696/3,281 (21.21%) | -0.0068 | +0.2832 | -0.0132 | +0.0888 |
| v4 | checklist | 12799 | 12794 | 0 | 1509 | 8940 | 62/697 (8.90%) | 168/1,648 (10.19%) | -0.0532 | -0.0792 | -0.0320 | -0.0661 |
| v4 | skin | 19212 | 19205 | 0 | 6038 | 12208 | 298/651 (45.78%) | 64/308 (20.78%) | +0.6197 | +0.4019 | +0.6128 | +0.4061 |
| v4 | risk | 41905 | 12309 | 43 | 12309 | 0 | — | — | +0.1809 | — | +0.0414 | — |
| v4 | choice | 42220 | 16438 | 22 | 16438 | 0 | — | — | +0.2348 | — | +0.0617 | — |
| v4 | disease | 26048 | 8408 | 32 | 8408 | 0 | — | — | +0.3790 | — | +0.1167 | — |
| v4 | xray | 6402 | 6399 | 0 | 867 | 5421 | 0/27 (0.00%) | 40/84 (47.62%) | +0.3821 | +0.9341 | +0.3755 | +0.9329 |
| v4 | All | 186984 | 110386 | 144 | 48852 | 53135 | 618/3,078 (20.08%) | 968/5,321 (18.19%) | +0.2711 | +0.3159 | +0.1318 | +0.2218 |

The two columns for rewarded errors display counts over contradicted claims of the respective sign. All claims come from the training stream on identical prompts and in the same order. Both columns use the same frozen v4 coefficients and charge every identifiable repeat −0.5. The older stream was rescored without changing its historical training. The last two columns isolate the additive process advantage per observation token after the group scaling. Cells with no annotated examples are undefined. Unlabeled claims do not become negatives.

| Restricted overlap | Shared keys | v3 rescored | v4 | Mean absolute difference |
| --- | ---: | ---: | ---: | ---: |
| present correct | 9524 | +0.0664 | +0.0662 | +0.0059 |
| present error | 571 | -0.6677 | -0.6674 | +0.0094 |
| absent correct | 4911 | +0.2075 | +0.2071 | +0.0087 |
| absent error | 690 | -0.5662 | -0.5660 | +0.0066 |

Overlap uses one mean per shared training case, prompt format, concept, polarity and correctness stratum with first mentions only. Each key has equal weight. This changes the estimand from the overall occurrence-weighted fit. The comparison distinguishes changes in the set and frequency of generated claims from changes in scores for the same claims. No label from a development or test partition was used, and this analysis does not modify the fit. Matched schedule digest 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Aggregate SHA-256 ef2797ef3e13829d85a4e444ce6fcd4b16730ba9f503c2b795f0f603a1b8e418.

## Compare training claim mix for mg4 through step 600 · 2026-12-17T07:48:00Z

Across the first 600 matched updates of mg4_cvc_acl_v4, the frozen v4 rule rewarded 992/4,547 (21.82%) of contradicted present claims in archived v3 responses and 1,033/4,697 (21.99%) in the new responses. SkinCon contributed 515 of the 1,033 rewarded v4 errors, with 515/1,036 (49.71%) within its own stratum.

| Policy | Training prompt | Claims | Labeled | Extra | True + | True − | Rewarded + errors | Rewarded − errors | Mean true + | Mean true − | Process true + | Process true − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| v3 rescored | diagnosis | 57600 | 55428 | 8203 | 4042 | 44712 | 362/2,271 (15.94%) | 970/4,403 (22.03%) | -0.0321 | +0.1943 | -0.0279 | +0.0529 |
| v3 rescored | checklist | 19198 | 19198 | 0 | 2350 | 13448 | 119/1,119 (10.63%) | 240/2,281 (10.52%) | -0.0538 | -0.0647 | -0.0323 | -0.0546 |
| v3 rescored | skin | 28804 | 28800 | 0 | 9118 | 18203 | 511/1,101 (46.41%) | 80/378 (21.16%) | +0.6084 | +0.4099 | +0.6065 | +0.4138 |
| v3 rescored | risk | 60103 | 17781 | 1108 | 17781 | 0 | — | — | +0.1964 | — | +0.0474 | — |
| v3 rescored | choice | 60695 | 23952 | 1434 | 23952 | 0 | — | — | +0.2427 | — | +0.0678 | — |
| v3 rescored | disease | 37252 | 12632 | 1056 | 12632 | 0 | — | — | +0.4075 | — | +0.1394 | — |
| v3 rescored | xray | 9600 | 9600 | 0 | 1223 | 8208 | 0/56 (0.00%) | 72/113 (63.72%) | +0.4099 | +0.9330 | +0.4057 | +0.9322 |
| v3 rescored | All | 273252 | 167391 | 11801 | 71098 | 84571 | 992/4,547 (21.82%) | 1,362/7,175 (18.98%) | +0.2847 | +0.2712 | +0.1416 | +0.1989 |
| v4 | diagnosis | 57598 | 51476 | 58 | 5172 | 39327 | 400/2,539 (15.75%) | 1,047/4,438 (23.59%) | -0.0149 | +0.3058 | -0.0143 | +0.0998 |
| v4 | checklist | 19199 | 19194 | 0 | 2275 | 13498 | 118/1,067 (11.06%) | 232/2,354 (9.86%) | -0.0423 | -0.0675 | -0.0216 | -0.0569 |
| v4 | skin | 28812 | 28805 | 0 | 9081 | 18271 | 515/1,036 (49.71%) | 80/417 (19.18%) | +0.6141 | +0.4044 | +0.6105 | +0.4081 |
| v4 | risk | 61956 | 17780 | 65 | 17780 | 0 | — | — | +0.2192 | — | +0.0681 | — |
| v4 | choice | 62303 | 23882 | 33 | 23882 | 0 | — | — | +0.2652 | — | +0.0890 | — |
| v4 | disease | 38449 | 12496 | 48 | 12496 | 0 | — | — | +0.4365 | — | +0.1627 | — |
| v4 | xray | 9602 | 9599 | 0 | 1210 | 8209 | 0/55 (0.00%) | 64/125 (51.20%) | +0.4216 | +0.9328 | +0.4176 | +0.9321 |
| v4 | All | 277919 | 163232 | 204 | 71896 | 79305 | 1,033/4,697 (21.99%) | 1,423/7,334 (19.40%) | +0.3004 | +0.3299 | +0.1571 | +0.2303 |

The two columns for rewarded errors display counts over contradicted claims of the respective sign. All claims come from the training stream on identical prompts and in the same order. Both columns use the same frozen v4 coefficients and charge every identifiable repeat −0.5. The older stream was rescored without changing its historical training. The last two columns isolate the additive process advantage per observation token after the group scaling. Cells with no annotated examples are undefined. Unlabeled claims do not become negatives.

| Restricted overlap | Shared keys | v3 rescored | v4 | Mean absolute difference |
| --- | ---: | ---: | ---: | ---: |
| present correct | 13215 | +0.1066 | +0.1068 | +0.0063 |
| present error | 685 | -0.6119 | -0.6126 | +0.0101 |
| absent correct | 6261 | +0.2104 | +0.2102 | +0.0088 |
| absent error | 800 | -0.5586 | -0.5584 | +0.0073 |

Overlap uses one mean per shared training case, prompt format, concept, polarity and correctness stratum with first mentions only. Each key has equal weight. This changes the estimand from the overall occurrence-weighted fit. The comparison distinguishes changes in the set and frequency of generated claims from changes in scores for the same claims. No label from a development or test partition was used, and this analysis does not modify the fit. Matched schedule digest 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Aggregate SHA-256 840da1f22bebc2648a4de9466c758a70533967d3e177de7000f58fc999341527.
