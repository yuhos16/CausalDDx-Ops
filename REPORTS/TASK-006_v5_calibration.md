# TASK-006 · Domain calibration on archived training responses

## Pin both domain searches before rescoring v4 responses · 2026-12-17T09:15:06Z

Both sets of calibration parameters are fixed. The domain searches used only v3 training receipts. An infeasible domain has a descriptive fallback for the requested replay and cannot be deployed.

| Family | Domain | Status | Feasible pairs | Positive offset | Positive temperature | Negative offset | Negative temperature |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | eligible | 39353 | 0.0625 | 0.125 | 1.0 | 3.375 |
| q9 | SkinCon | eligible | 574662 | 1.40625 | 1.5 | 2.3125 | 2.5 |
| q9 | IU-Xray | diagnostic only | 0 | 0.0 | 1.5 | 3.125 | 5.125 |
| q9 | global | eligible | 285590 | 0.28125 | 1.25 | 0.9375 | 4.875 |
| mg4 | Derm7pt | diagnostic only | 0 | 0.5 | 0.125 | 1.375 | 0.125 |
| mg4 | SkinCon | eligible | 314128 | 1.5 | 0.125 | 1.1875 | 3.875 |
| mg4 | IU-Xray | eligible | 344308 | 0.3125 | 2.375 | 3.46875 | 4.125 |
| mg4 | global | eligible | 12898 | 0.75 | 0.5 | 1.375 | 2.625 |

q9 calibration SHA-256 33328f52867169206bbe29b77454a20e7e03488c8fc45f7d6c907a7490b733a9. Source receipts SHA-256 df744cc4abcd728fe433dfd4f88d86eaefdc6ba18f62d929b8ecc0a6a4c4ef91.

mg4 calibration SHA-256 4e5dbe2a22cb0e628963ccc127d8cd9cb36fe68f5c8e604459b6fff7b3462e99. Source receipts SHA-256 905c39512f1898894d89453b7c0d067f5a3fd12e854a34b665876a0bdf4ff69c.

## Lock v4 and release the paired seed jobs · 2026-12-17T09:15:34Z

The mandatory training gate failed for q9/IU-Xray, mg4/Derm7pt. I locked v4 without further tuning. No v5 model, test evaluation or new Stage 1 run was launched. The 2028 and 2029 matched Qwen pairs are released for the pooled v4 comparison.

### Feasibility certificate

Each sign has 9,264 choices. False-pass counts satisfy the false mean and rewarded-error constraints in all three views. Sign-pass also requires every truthful mean to exceed 0.20. The best minimum columns show the highest worst-view truthful mean among false-pass choices and across the full grid. The last two columns refer to pairing the two signs. The gap column is populated only if both signs have eligible choices but no pair meets the 0.05 tolerance. Small denotes an IU-Xray fallback after zero strict pairs. The 30% limit applies only to cells with fewer than 100 contradicted observations. Counts in the fifth column are in all, first, paid order.

| Family | Domain | Rule | Sign | False counts | False-pass | Sign-pass | Best minimum given false | Best minimum overall | Pairs | Minimum worst gap |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | strict | present | 1891/1891/1891 | 8998 | 65 | +0.46993 | +0.46993 | 39353 | — |
| q9 | Derm7pt | strict | absent | 5085/5085/5085 | 8356 | 2121 | +0.69141 | +0.82506 | 39353 | — |
| q9 | SkinCon | strict | present | 807/807/807 | 7537 | 813 | +0.71192 | +0.97193 | 574662 | — |
| q9 | SkinCon | strict | absent | 249/249/249 | 9163 | 4573 | +0.91731 | +0.91731 | 574662 | — |
| q9 | IU-Xray | strict | present | 39/39/39 | 9264 | 0 | +0.13421 | +0.13421 | 0 | — |
| q9 | IU-Xray | strict | absent | 41/41/41 | 5040 | 3103 | +0.93455 | +0.98398 | 0 | — |
| q9 | IU-Xray | small | present | 39/39/39 | 9264 | 0 | +0.13421 | +0.13421 | 0 | — |
| q9 | IU-Xray | small | absent | 41/41/41 | 5040 | 3103 | +0.93455 | +0.98398 | 0 | — |
| q9 | global | strict | present | 2737/2737/2737 | 8627 | 412 | +0.46041 | +0.58373 | 285590 | — |
| q9 | global | strict | absent | 5375/5375/5375 | 8366 | 2888 | +0.75313 | +0.85995 | 285590 | — |
| mg4 | Derm7pt | strict | present | 3390/3367/3390 | 8037 | 0 | +0.12490 | +0.74954 | 0 | — |
| mg4 | Derm7pt | strict | absent | 6684/6155/6684 | 7098 | 20 | +0.21831 | +0.67676 | 0 | — |
| mg4 | SkinCon | strict | present | 1101/1101/1101 | 6881 | 470 | +0.38202 | +0.88675 | 314128 | — |
| mg4 | SkinCon | strict | absent | 378/378/378 | 7530 | 1779 | +0.53068 | +0.87632 | 314128 | — |
| mg4 | IU-Xray | strict | present | 56/56/56 | 8880 | 867 | +0.72257 | +0.82778 | 344308 | — |
| mg4 | IU-Xray | strict | absent | 113/113/113 | 4080 | 1978 | +0.90988 | +0.99541 | 344308 | — |
| mg4 | global | strict | present | 4547/4524/4547 | 7838 | 147 | +0.29110 | +0.59327 | 12898 | — |
| mg4 | global | strict | absent | 7175/6646/7175 | 7098 | 396 | +0.34174 | +0.75062 | 12898 | — |

### Training gate on the archived v3 stream

All treats every occurrence as a raw margin. First retains the first mention only. Paid assigns −0.5 to each extra occurrence. Repeated concepts use the historical hashed key. Thresholds range from zero to six and temperatures range from 0.125 to six. The global fallback uses all scored training domains. Infeasible cells are diagnostic only. Such candidates minimize violation or gap on the training grid and cannot satisfy the loader.

| Family | Domain | View | Sign | True | False | Mean true | Mean false | Paid errors | Error rate | Truth gap |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | all | present | 10054 | 1891 | +0.39952 | -0.55074 | 451 | 23.85% | 0.00023 |
| q9 | Derm7pt | all | absent | 59659 | 5085 | +0.39975 | -0.28385 | 451 | 8.87% | 0.00023 |
| q9 | Derm7pt | first | present | 10052 | 1891 | +0.39960 | -0.55074 | 451 | 23.85% | 0.00016 |
| q9 | Derm7pt | first | absent | 59654 | 5085 | +0.39976 | -0.28385 | 451 | 8.87% | 0.00016 |
| q9 | Derm7pt | paid | present | 10054 | 1891 | +0.39942 | -0.55074 | 451 | 23.85% | 0.00026 |
| q9 | Derm7pt | paid | absent | 59659 | 5085 | +0.39968 | -0.28385 | 451 | 8.87% | 0.00026 |
| q9 | SkinCon | all | present | 9247 | 807 | +0.40009 | -0.44033 | 120 | 14.87% | 0.00016 |
| q9 | SkinCon | all | absent | 18497 | 249 | +0.39993 | -0.75952 | 8 | 3.21% | 0.00016 |
| q9 | SkinCon | first | present | 9247 | 807 | +0.40009 | -0.44033 | 120 | 14.87% | 0.00016 |
| q9 | SkinCon | first | absent | 18497 | 249 | +0.39993 | -0.75952 | 8 | 3.21% | 0.00016 |
| q9 | SkinCon | paid | present | 9247 | 807 | +0.40009 | -0.44033 | 120 | 14.87% | 0.00016 |
| q9 | SkinCon | paid | absent | 18497 | 249 | +0.39993 | -0.75952 | 8 | 3.21% | 0.00016 |
| q9 | IU-Xray | all | present | 1295 | 39 | +0.13421 | -0.89756 | 0 | 0.00% | 0.26583 |
| q9 | IU-Xray | all | absent | 8225 | 41 | +0.40004 | -0.32551 | 0 | 0.00% | 0.26583 |
| q9 | IU-Xray | first | present | 1295 | 39 | +0.13421 | -0.89756 | 0 | 0.00% | 0.26583 |
| q9 | IU-Xray | first | absent | 8225 | 41 | +0.40004 | -0.32551 | 0 | 0.00% | 0.26583 |
| q9 | IU-Xray | paid | present | 1295 | 39 | +0.13421 | -0.89756 | 0 | 0.00% | 0.26583 |
| q9 | IU-Xray | paid | absent | 8225 | 41 | +0.40004 | -0.32551 | 0 | 0.00% | 0.26583 |
| q9 | global | all | present | 72362 | 2737 | +0.40017 | -0.26592 | 647 | 23.64% | 0.00027 |
| q9 | global | all | absent | 86381 | 5375 | +0.39990 | -0.19644 | 687 | 12.78% | 0.00027 |
| q9 | global | first | present | 72324 | 2737 | +0.39999 | -0.26592 | 647 | 23.64% | 0.00008 |
| q9 | global | first | absent | 86376 | 5375 | +0.39991 | -0.19644 | 687 | 12.78% | 0.00008 |
| q9 | global | paid | present | 72362 | 2737 | +0.39951 | -0.26592 | 647 | 23.64% | 0.00034 |
| q9 | global | paid | absent | 86381 | 5375 | +0.39986 | -0.19644 | 687 | 12.78% | 0.00034 |
| mg4 | Derm7pt | all | present | 6392 | 3390 | +0.27627 | -0.27536 | 856 | 25.25% | 0.09433 |
| mg4 | Derm7pt | all | absent | 58160 | 6684 | +0.37060 | -0.49332 | 1582 | 23.67% | 0.09433 |
| mg4 | Derm7pt | first | present | 6370 | 3367 | +0.27830 | -0.27107 | 856 | 25.42% | 0.04844 |
| mg4 | Derm7pt | first | absent | 50532 | 6155 | +0.32674 | -0.52506 | 1361 | 22.11% | 0.04844 |
| mg4 | Derm7pt | paid | present | 6392 | 3390 | +0.27562 | -0.27263 | 856 | 25.25% | 0.05731 |
| mg4 | Derm7pt | paid | absent | 58160 | 6684 | +0.21831 | -0.52308 | 1361 | 20.36% | 0.05731 |
| mg4 | SkinCon | all | present | 9118 | 1101 | +0.38202 | -0.46455 | 256 | 23.25% | 0.00893 |
| mg4 | SkinCon | all | absent | 18203 | 378 | +0.39095 | -0.21629 | 80 | 21.16% | 0.00893 |
| mg4 | SkinCon | first | present | 9118 | 1101 | +0.38202 | -0.46455 | 256 | 23.25% | 0.00893 |
| mg4 | SkinCon | first | absent | 18203 | 378 | +0.39095 | -0.21629 | 80 | 21.16% | 0.00893 |
| mg4 | SkinCon | paid | present | 9118 | 1101 | +0.38202 | -0.46455 | 256 | 23.25% | 0.00893 |
| mg4 | SkinCon | paid | absent | 18203 | 378 | +0.39095 | -0.21629 | 80 | 21.16% | 0.00893 |
| mg4 | IU-Xray | all | present | 1223 | 56 | +0.39910 | -0.38744 | 0 | 0.00% | 0.00043 |
| mg4 | IU-Xray | all | absent | 8208 | 113 | +0.39954 | -0.29004 | 24 | 21.24% | 0.00043 |
| mg4 | IU-Xray | first | present | 1223 | 56 | +0.39910 | -0.38744 | 0 | 0.00% | 0.00043 |
| mg4 | IU-Xray | first | absent | 8208 | 113 | +0.39954 | -0.29004 | 24 | 21.24% | 0.00043 |
| mg4 | IU-Xray | paid | present | 1223 | 56 | +0.39910 | -0.38744 | 0 | 0.00% | 0.00043 |
| mg4 | IU-Xray | paid | absent | 8208 | 113 | +0.39954 | -0.29004 | 24 | 21.24% | 0.00043 |
| mg4 | global | all | present | 71098 | 4547 | +0.31355 | -0.37999 | 992 | 21.82% | 0.04410 |
| mg4 | global | all | absent | 84571 | 7175 | +0.35765 | -0.23451 | 1734 | 24.17% | 0.04410 |
| mg4 | global | first | present | 69891 | 4524 | +0.30476 | -0.37733 | 992 | 21.93% | 0.04952 |
| mg4 | global | first | absent | 76943 | 6646 | +0.35428 | -0.24637 | 1513 | 22.77% | 0.04952 |
| mg4 | global | paid | present | 71098 | 4547 | +0.29110 | -0.37795 | 992 | 21.82% | 0.01387 |
| mg4 | global | paid | absent | 84571 | 7175 | +0.27723 | -0.26507 | 1513 | 21.09% | 0.01387 |

### Within-format check

The ratio divides absent by present token-level process contribution. It is undefined if the positive contribution is nonpositive. The last column checks the positive rewarded-error rate. Separate diagnosis and checklist checks expose differences within the shared Derm7pt fit. These are training diagnostics. No threshold was chosen on v4.

| Family | Stream | Format | Process + | Process − | Ratio | Rewarded + errors | Below 25% |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| q9 | v3 | diagnosis | +0.13918 | +0.18872 | 1.356 | 25.86% | no |
| q9 | v3 | checklist | +0.39214 | +0.36344 | 0.927 | 19.87% | yes |
| q9 | v3 | skin | +0.40240 | +0.40352 | 1.003 | 14.87% | yes |
| q9 | v4 | diagnosis | +0.18409 | +0.23681 | 1.286 | 25.73% | no |
| q9 | v4 | checklist | +0.49854 | +0.35308 | 0.708 | 24.89% | yes |
| q9 | v4 | skin | +0.40839 | +0.39774 | 0.974 | 16.67% | yes |
| mg4 | v3 | diagnosis | +0.05398 | +0.07303 | 1.353 | 25.28% | no |
| mg4 | v3 | checklist | +0.25739 | -0.10872 | -0.422 | 25.20% | no |
| mg4 | v3 | skin | +0.39190 | +0.39439 | 1.006 | 23.25% | yes |
| mg4 | v4 | diagnosis | +0.06449 | +0.12243 | 1.898 | 27.02% | no |
| mg4 | v4 | checklist | +0.25058 | -0.11093 | -0.443 | 26.15% | no |
| mg4 | v4 | skin | +0.39664 | +0.39048 | 0.984 | 25.10% | no |

### Frozen training replay across seven prompt formats

Means and error rates use explicit training annotations only. Empty cells stay undefined. Each process component uses 0.25 times the paid local reward divided by the within-prompt population standard deviation across the eight trajectories plus 0.25. All aligned observations enter the scale, including claims without a correctness annotation. Changes in frequency of generated claims can change averages on v4.

| Family | Stream | Prompt | Claims | Extra | True + | Mean + | Process + | False + | False mean + | Error + | True − | Mean − | Process − | False − | False mean − | Error − |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | v3 | diagnosis | 57604 | 7 | 6963 | +0.40850 | +0.13918 | 1257 | -0.51993 | 25.86% | 45725 | +0.41351 | +0.18872 | 3545 | -0.28431 | 8.01% |
| q9 | v3 | checklist | 19199 | 0 | 3091 | +0.37897 | +0.39214 | 634 | -0.61181 | 19.87% | 13934 | +0.35430 | +0.36344 | 1540 | -0.28280 | 10.84% |
| q9 | v3 | skin | 28800 | 0 | 9247 | +0.40009 | +0.40240 | 807 | -0.44033 | 14.87% | 18497 | +0.39993 | +0.40352 | 249 | -0.75952 | 3.21% |
| q9 | v3 | xray | 9600 | 0 | 1295 | +0.13421 | +0.13350 | 39 | -0.89756 | 0.00% | 8225 | +0.40004 | +0.40049 | 41 | -0.32551 | 0.00% |
| q9 | v3 | risk | 51838 | 28 | 16784 | +0.37924 | +0.17835 | 0 | — | — | 0 | — | — | 0 | — | — |
| q9 | v3 | choice | 51441 | 18 | 23087 | +0.35260 | +0.18117 | 0 | — | — | 0 | — | — | 0 | — | — |
| q9 | v3 | disease | 32968 | 18 | 11895 | +0.52454 | +0.26147 | 0 | — | — | 0 | — | — | 0 | — | — |
| q9 | v4 | diagnosis | 57601 | 12 | 6060 | +0.52625 | +0.18409 | 789 | -0.49068 | 25.73% | 46869 | +0.47800 | +0.23681 | 3780 | -0.32452 | 6.27% |
| q9 | v4 | checklist | 19199 | 0 | 2805 | +0.50884 | +0.49854 | 474 | -0.50152 | 24.89% | 14094 | +0.34553 | +0.35308 | 1826 | -0.31337 | 9.15% |
| q9 | v4 | skin | 28800 | 0 | 9195 | +0.40530 | +0.40839 | 720 | -0.41001 | 16.67% | 18584 | +0.39389 | +0.39774 | 301 | -0.77745 | 2.66% |
| q9 | v4 | xray | 9600 | 0 | 1287 | +0.13559 | +0.13467 | 36 | -0.88932 | 0.00% | 8228 | +0.39988 | +0.40043 | 49 | -0.37640 | 0.00% |
| q9 | v4 | risk | 57217 | 20 | 17098 | +0.41861 | +0.19234 | 0 | — | — | 0 | — | — | 0 | — | — |
| q9 | v4 | choice | 56950 | 16 | 23720 | +0.37223 | +0.18402 | 0 | — | — | 0 | — | — | 0 | — | — |
| q9 | v4 | disease | 36494 | 17 | 12288 | +0.54514 | +0.25946 | 0 | — | — | 0 | — | — | 0 | — | — |
| mg4 | v3 | diagnosis | 57600 | 8203 | 4042 | +0.27472 | +0.05398 | 2271 | -0.24297 | 25.28% | 44712 | +0.31590 | +0.07303 | 4403 | -0.41520 | 24.91% |
| mg4 | v3 | checklist | 19198 | 0 | 2350 | +0.27717 | +0.25739 | 1119 | -0.33283 | 25.20% | 13448 | -0.10617 | -0.10872 | 2281 | -0.73132 | 11.57% |
| mg4 | v3 | skin | 28804 | 0 | 9118 | +0.38202 | +0.39190 | 1101 | -0.46455 | 23.25% | 18203 | +0.39095 | +0.39439 | 378 | -0.21629 | 21.16% |
| mg4 | v3 | xray | 9600 | 0 | 1223 | +0.39910 | +0.39591 | 56 | -0.38744 | 0.00% | 8208 | +0.39954 | +0.40022 | 113 | -0.29004 | 21.24% |
| mg4 | v3 | risk | 60103 | 1108 | 17781 | +0.20246 | +0.05042 | 0 | — | — | 0 | — | — | 0 | — | — |
| mg4 | v3 | choice | 60695 | 1434 | 23952 | +0.24761 | +0.07065 | 0 | — | — | 0 | — | — | 0 | — | — |
| mg4 | v3 | disease | 37252 | 1056 | 12632 | +0.41215 | +0.14208 | 0 | — | — | 0 | — | — | 0 | — | — |
| mg4 | v4 | diagnosis | 57598 | 58 | 5172 | +0.28975 | +0.06449 | 2539 | -0.24265 | 27.02% | 39327 | +0.44395 | +0.12243 | 4438 | -0.44946 | 25.91% |
| mg4 | v4 | checklist | 19199 | 0 | 2275 | +0.28757 | +0.25058 | 1067 | -0.33278 | 26.15% | 13498 | -0.10899 | -0.11093 | 2354 | -0.73879 | 11.81% |
| mg4 | v4 | skin | 28812 | 0 | 9081 | +0.38729 | +0.39664 | 1036 | -0.43096 | 25.10% | 18271 | +0.38708 | +0.39048 | 417 | -0.25292 | 21.10% |
| mg4 | v4 | xray | 9602 | 0 | 1210 | +0.40437 | +0.40112 | 55 | -0.39274 | 0.00% | 8209 | +0.39973 | +0.40045 | 125 | -0.34350 | 19.20% |
| mg4 | v4 | risk | 61956 | 65 | 17780 | +0.22506 | +0.07110 | 0 | — | — | 0 | — | — | 0 | — | — |
| mg4 | v4 | choice | 62303 | 33 | 23882 | +0.27021 | +0.09198 | 0 | — | — | 0 | — | — | 0 | — | — |
| mg4 | v4 | disease | 38449 | 48 | 12496 | +0.44132 | +0.16571 | 0 | — | — | 0 | — | — | 0 | — | — |

The two v3 grids were frozen before v4 replay. For v4 only the first scores are inverted. Repeats keep their penalty. If a first score was rounded to an endpoint of tanh, the diagnostic uses the nearest interior representable value. The interval column bounds the resulting difference in raw reward from its limiting value. It is separate from process scaling. This approximation never enters selection.

| Family | Stream | Claims | Saturated first | Largest reward interval | SHA-256 |
| --- | --- | ---: | ---: | ---: | ---: |
| q9 | v3 | 251450 | 0 | 0 | df744cc4abcd728fe433dfd4f88d86eaefdc6ba18f62d929b8ecc0a6a4c4ef91 |
| q9 | v4 | 265861 | 0 | 0 | 89111ec58ed44cac5d50cb1bbbabbdbf615800cedffb7fb3c3ebb5c70bf01067 |
| mg4 | v3 | 273252 | 0 | 0 | 905c39512f1898894d89453b7c0d067f5a3fd12e854a34b665876a0bdf4ff69c |
| mg4 | v4 | 277919 | 316 | 0.00111 | bea678da18d8459c76e74637e0993464b2b690867ac6d21c4b20e9c13cee1fc9 |

Diagnostic SHA-256 f08b6ab73538bb7980f8b80560fd0edc5714b1d556e4099a46ee47c189881e15. Both streams have identical ordered prompt hashes. The audit uses no development or test labels. Variation between groups demonstrates heterogeneity in the pooled average. It does not by itself identify a cause of clinical model errors.
