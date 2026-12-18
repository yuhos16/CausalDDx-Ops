# TASK-008 · Audit q9_cvc_acl_v6 training through step 200

## Audit q9_cvc_acl_v6 training through step 200 · 2026-12-18T04:31:59Z

Across 51,200 training responses all 26 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.1285 and +0.3707, a gap of 0.2423. At step 200 the pooled paid view did not meet the historical balance and error checks. The original training-only eligibility decision remains fixed.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 26789 | +0.12849 | 1310 | -0.25917 | 419 | 31.985 | 30814 |
| paid | absent | 27843 | +0.37075 | 1995 | -0.36283 | 349 | 17.494 | 27 |
| first | present | 26776 | +0.12879 | 1309 | -0.25899 | 419 | 32.009 | 30809 |
| first | absent | 27838 | +0.37090 | 1993 | -0.36270 | 349 | 17.511 | 27 |
| process | present | 26789 | +0.05306 | 1310 | -0.13563 | 419 | 31.985 | 30814 |
| process | absent | 27843 | +0.27971 | 1995 | -0.14640 | 349 | 17.494 | 27 |

The stream contained 88,778 observations and 88,778 aligned scores. 26 responses repeated at least one receipt concept. 6 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check False. Receipt digest 5022e316210d5d2887a7b1c46d732c466df2ee6b11ca6118c15b6a7c7c911a19. Training prefix digest 19d589832c63d027fb441544eb5857b83bad3a6e7f8f83904e0cae315e6782f8. Local aggregate digest 2d20177db19f6f2d634ef01001627ee67f63ff9a03b3bee4c07a94dfe7c09a7c.

This is an early training diagnostic. The predefined final checkpoint and clinical evaluation schedule are unchanged.

### Signed reward and process credit by training format

| Stream | Format | Claims | Labelled | Repeats | True + | True − | Rewarded false + | Rewarded false − | Reward true + | Reward true − | Process true + | Process true − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| v6 Derm7pt | diagnosis | 19201 | 19165 | 11 | 2685 | 14503 | 267/714 (37.39%) | 202/1263 (15.99%) | +0.44288 | +0.38344 | +0.14761 | +0.20194 |
| v6 Derm7pt | checklist | 6400 | 6400 | 0 | 1090 | 4479 | 47/233 (20.17%) | 123/598 (20.57%) | +0.31796 | +0.39480 | +0.29729 | +0.40380 |
| v6 SkinCon | skin | 9600 | 9600 | 0 | 2998 | 6135 | 104/345 (30.14%) | 24/122 (19.67%) | +0.37755 | +0.36859 | +0.36266 | +0.37652 |
| v6 global | risk | 19197 | 6387 | 5 | 6387 | 0 | — | — | +0.03991 | — | -0.01972 | — |
| v6 global | choice | 18962 | 8750 | 8 | 8750 | 0 | — | — | -0.03589 | — | -0.05415 | — |
| v6 global | disease | 12218 | 4435 | 2 | 4435 | 0 | — | — | +0.16168 | — | +0.02222 | — |
| v6 IU-Xray | xray | 3200 | 3200 | 0 | 444 | 2726 | 1/18 (5.56%) | 0/12 (0.00%) | +0.26236 | +0.26854 | +0.25891 | +0.27171 |

### Training drift under the strict bounds

| Source | View | Responses | Labelled | Gap | Rewarded false + | Rewarded false − | Failed | Missing |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | first | 12800 | 25554 | +0.02118 | 314/946 (33.19%) | 325/1859 (17.48%) | present_error | — |
| Derm7pt | paid | 12800 | 25565 | +0.02069 | 314/947 (33.16%) | 325/1861 (17.46%) | present_error | — |
| SkinCon | first | 9600 | 9600 | +0.00896 | 104/345 (30.14%) | 24/122 (19.67%) | present_error | — |
| SkinCon | paid | 9600 | 9600 | +0.00896 | 104/345 (30.14%) | 24/122 (19.67%) | present_error | — |
| IU-Xray | first | 3200 | 3200 | +0.00618 | 1/18 (5.56%) | 0/12 (0.00%) | — | — |
| IU-Xray | paid | 3200 | 3200 | +0.00618 | 1/18 (5.56%) | 0/12 (0.00%) | — | — |
| Derm1M | first | 25600 | 19562 | — | — | — | present_true | balanced, present_false, present_error, absent_true, absent_false, absent_error |
| Derm1M | paid | 25600 | 19572 | — | — | — | present_true | balanced, present_false, present_error, absent_true, absent_false, absent_error |
| all | first | 51200 | 57916 | +0.24211 | 419/1309 (32.01%) | 349/1993 (17.51%) | balanced, present_true, present_error | — |
| all | paid | 51200 | 57937 | +0.24226 | 419/1310 (31.98%) | 349/1995 (17.49%) | balanced, present_true, present_error | — |

In this table the correct mean must exceed 0.20, while the historical pooled check required a positive mean. The balance gap must be at most 0.05, both contradicted means below −0.15 and both rewarded-error shares below 25%. Missing conditions are left unassessed. The pooled row describes the actual combination of routes. Live receipts retain the paid penalty on repeats, so only paid and first occurrences can be checked here. The pre-penalty condition was checked on the original v3 training archive. These diagnostics never select parameters.

### Truthful positive process contributions on single-positive cases

| Prompt type | Cases seen | Cases with a truthful positive | Responses | Truthful mentions | Paid above zero | Mean reward | Mean process |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| diagnosis | 76 | 41 | 1304 | 159 | 83 | +0.01256 | +0.04194 |
| checklist | 28 | 19 | 224 | 81 | 35 | +0.00320 | +0.07091 |
| combined | 76 | 47 | 1528 | 240 | 118 | +0.00940 | +0.05171 |

Only first unambiguous, truthful positive mentions enter the last four columns. Direct checklist groups target the one positive criterion. All assigned free diagnosis groups are counted. Missing, opposed and conflicted mentions never earn a hit. The process term uses every original payment in the group standard deviation. Both the exposure count and the reward conditional on an aligned mention can change.

The run replayed 4 verifier partitions. The sum of maximum absolute score differences was 0. The maximum absolute reference gap was 0. Peak policy allocation was 42.23 GiB.

## Audit q9_cvc_acl_v6 training through step 400 · 2026-12-18T05:05:06Z

Across 102,400 training responses all 99 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.2069 and +0.3850, a gap of 0.1781. At step 400 the pooled paid view did not meet the historical balance and error checks. The original training-only eligibility decision remains fixed.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 52498 | +0.20691 | 2539 | -0.15608 | 1021 | 40.213 | 70159 |
| paid | absent | 56299 | +0.38498 | 3357 | -0.31059 | 642 | 19.124 | 42 |
| first | present | 52452 | +0.20753 | 2538 | -0.15594 | 1021 | 40.229 | 70119 |
| first | absent | 56290 | +0.38512 | 3354 | -0.31042 | 642 | 19.141 | 42 |
| process | present | 52498 | +0.09722 | 2539 | -0.09954 | 1021 | 40.213 | 70159 |
| process | absent | 56299 | +0.29277 | 3357 | -0.13254 | 642 | 19.124 | 42 |

The stream contained 184,894 observations and 184,894 aligned scores. 99 responses repeated at least one receipt concept. 6 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check False. Receipt digest 020770771d46367bfb0980621bf95f5c64a4a41c7387ea6ab89ba036736b0c4d. Training prefix digest 75f28e26ea10d161d88b9c2ccb7f02cc3cdb1a114636666c0032e418f400c9be. Local aggregate digest ba71794590e82f758c39a58a007ae8b0ba080c36985fa9d423966b80726a6a81.

This is an early training diagnostic. The predefined final checkpoint and clinical evaluation schedule are unchanged.

### Signed reward and process credit by training format

| Stream | Format | Claims | Labelled | Repeats | True + | True − | Rewarded false + | Rewarded false − | Reward true + | Reward true − | Process true + | Process true − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| v6 Derm7pt | diagnosis | 38400 | 38325 | 16 | 5399 | 29482 | 694/1412 (49.15%) | 378/2032 (18.60%) | +0.46512 | +0.38795 | +0.16228 | +0.20647 |
| v6 Derm7pt | checklist | 12799 | 12799 | 0 | 2069 | 9157 | 147/483 (30.43%) | 219/1090 (20.09%) | +0.31238 | +0.40459 | +0.30109 | +0.41183 |
| v6 SkinCon | skin | 19200 | 19200 | 0 | 6133 | 12230 | 179/626 (28.59%) | 45/211 (21.33%) | +0.40682 | +0.41658 | +0.39708 | +0.42346 |
| v6 global | risk | 41476 | 12432 | 34 | 12432 | 0 | — | — | +0.13283 | — | +0.02509 | — |
| v6 global | choice | 40530 | 16952 | 28 | 16952 | 0 | — | — | +0.06829 | — | +0.00156 | — |
| v6 global | disease | 26089 | 8585 | 21 | 8585 | 0 | — | — | +0.25621 | — | +0.07377 | — |
| v6 IU-Xray | xray | 6400 | 6400 | 0 | 928 | 5430 | 1/18 (5.56%) | 0/24 (0.00%) | +0.21700 | +0.26459 | +0.21319 | +0.26618 |

### Training drift under the strict bounds

| Source | View | Responses | Labelled | Gap | Rewarded false + | Rewarded false − | Failed | Missing |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | first | 25600 | 51108 | +0.03107 | 841/1894 (44.40%) | 597/3119 (19.14%) | present_false, present_error | — |
| Derm7pt | paid | 25600 | 51124 | +0.03091 | 841/1895 (44.38%) | 597/3122 (19.12%) | present_false, present_error | — |
| SkinCon | first | 19200 | 19200 | +0.00976 | 179/626 (28.59%) | 45/211 (21.33%) | present_error | — |
| SkinCon | paid | 19200 | 19200 | +0.00976 | 179/626 (28.59%) | 45/211 (21.33%) | present_error | — |
| IU-Xray | first | 6400 | 6400 | +0.04759 | 1/18 (5.56%) | 0/24 (0.00%) | — | — |
| IU-Xray | paid | 6400 | 6400 | +0.04759 | 1/18 (5.56%) | 0/24 (0.00%) | — | — |
| Derm1M | first | 51200 | 37926 | — | — | — | present_true | balanced, present_false, present_error, absent_true, absent_false, absent_error |
| Derm1M | paid | 51200 | 37969 | — | — | — | present_true | balanced, present_false, present_error, absent_true, absent_false, absent_error |
| all | first | 102400 | 114634 | +0.17759 | 1021/2538 (40.23%) | 642/3354 (19.14%) | balanced, present_error | — |
| all | paid | 102400 | 114693 | +0.17807 | 1021/2539 (40.21%) | 642/3357 (19.12%) | balanced, present_error | — |

In this table the correct mean must exceed 0.20, while the historical pooled check required a positive mean. The balance gap must be at most 0.05, both contradicted means below −0.15 and both rewarded-error shares below 25%. Missing conditions are left unassessed. The pooled row describes the actual combination of routes. Live receipts retain the paid penalty on repeats, so only paid and first occurrences can be checked here. The pre-penalty condition was checked on the original v3 training archive. These diagnostics never select parameters.

### Truthful positive process contributions on single-positive cases

| Prompt type | Cases seen | Cases with a truthful positive | Responses | Truthful mentions | Paid above zero | Mean reward | Mean process |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| diagnosis | 76 | 46 | 2632 | 333 | 199 | +0.10904 | +0.09864 |
| checklist | 56 | 34 | 448 | 171 | 90 | +0.06513 | +0.11881 |
| combined | 76 | 53 | 3080 | 504 | 289 | +0.09415 | +0.10548 |

Only first unambiguous, truthful positive mentions enter the last four columns. Direct checklist groups target the one positive criterion. All assigned free diagnosis groups are counted. Missing, opposed and conflicted mentions never earn a hit. The process term uses every original payment in the group standard deviation. Both the exposure count and the reward conditional on an aligned mention can change.

The run replayed 4 verifier partitions. The sum of maximum absolute score differences was 0. The maximum absolute reference gap was 0. Peak policy allocation was 42.23 GiB.

## Audit q9_cvc_acl_v6 training through step 600 · 2026-12-18T05:38:42Z

Across 153,600 training responses all 153 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.2548 and +0.3789, a gap of 0.1241. At step 600 the pooled paid view did not meet the historical balance and error checks. The original training-only eligibility decision remains fixed.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 76592 | +0.25483 | 3663 | -0.11093 | 1595 | 43.544 | 111526 |
| paid | absent | 84128 | +0.37892 | 4686 | -0.27964 | 987 | 21.063 | 141 |
| first | present | 76513 | +0.25561 | 3662 | -0.11082 | 1595 | 43.555 | 111465 |
| first | absent | 84119 | +0.37901 | 4683 | -0.27950 | 987 | 21.076 | 141 |
| process | present | 76592 | +0.12313 | 3663 | -0.08576 | 1595 | 43.544 | 111526 |
| process | absent | 84128 | +0.28954 | 4686 | -0.12230 | 987 | 21.063 | 141 |

The stream contained 280,737 observations and 280,736 aligned scores. 148 responses repeated at least one receipt concept. 6 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check False. Receipt digest 78b27d7f7f8a161e90d371788c57f821847c083e15131f11eb8ecef27bb0af11. Training prefix digest 0ae2b9c656dc15a8b156d96acb16f15f080609ff3f29ab9843204ecfd75af031. Local aggregate digest 48d8e57302bd824e88fc955601b2d5a3f30b5db0cc416ce4d256344a1b8bfb4c.

### Signed reward and process credit by training format

| Stream | Format | Claims | Labelled | Repeats | True + | True − | Rewarded false + | Rewarded false − | Reward true + | Reward true − | Process true + | Process true − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| v4 observed | diagnosis | 57601 | 57498 | 12 | 6060 | 46869 | 90/789 (11.41%) | 358/3780 (9.47%) | +0.14584 | +0.40025 | +0.06683 | +0.20828 |
| v5 observed | diagnosis | 57604 | 57497 | 10 | 6211 | 46877 | 198/808 (24.50%) | 204/3601 (5.67%) | +0.51590 | +0.48023 | +0.18322 | +0.23776 |
| v6 Derm7pt | diagnosis | 57605 | 56695 | 16 | 8199 | 43493 | 1170/2162 (54.12%) | 572/2841 (20.13%) | +0.46811 | +0.38156 | +0.16553 | +0.20393 |
| v4 observed | checklist | 19199 | 19199 | 0 | 2805 | 14094 | 47/474 (9.92%) | 215/1826 (11.77%) | +0.11275 | +0.29392 | +0.12754 | +0.29789 |
| v5 observed | checklist | 19199 | 19199 | 0 | 2784 | 14119 | 119/449 (26.50%) | 175/1847 (9.47%) | +0.50747 | +0.34354 | +0.49388 | +0.35170 |
| v6 Derm7pt | checklist | 19199 | 19199 | 0 | 3131 | 13899 | 204/669 (30.49%) | 339/1500 (22.60%) | +0.29900 | +0.40990 | +0.29190 | +0.41659 |
| v4 observed | skin | 28800 | 28800 | 0 | 9195 | 18584 | 428/720 (59.44%) | 16/301 (5.32%) | +0.83016 | +0.47024 | +0.82141 | +0.47199 |
| v5 observed | skin | 28800 | 28800 | 0 | 9205 | 18524 | 120/780 (15.38%) | 8/291 (2.75%) | +0.40368 | +0.39789 | +0.40730 | +0.40165 |
| v6 SkinCon | skin | 28800 | 28800 | 0 | 9191 | 18514 | 220/790 (27.85%) | 76/305 (24.92%) | +0.40485 | +0.40053 | +0.39814 | +0.40620 |
| v4 observed | risk | 57217 | 17098 | 20 | 17098 | 0 | — | — | +0.42230 | — | +0.19470 | — |
| v5 observed | risk | 56750 | 17192 | 27 | 17192 | 0 | — | — | +0.40340 | — | +0.18202 | — |
| v6 global | risk | 63192 | 17651 | 61 | 17651 | 0 | — | — | +0.17167 | — | +0.04564 | — |
| v4 observed | choice | 56950 | 23720 | 16 | 23720 | 0 | — | — | +0.37317 | — | +0.18605 | — |
| v5 observed | choice | 56554 | 23712 | 19 | 23712 | 0 | — | — | +0.36384 | — | +0.17616 | — |
| v6 global | choice | 62289 | 24321 | 43 | 24321 | 0 | — | — | +0.14337 | — | +0.04107 | — |
| v4 observed | disease | 36494 | 12288 | 17 | 12288 | 0 | — | — | +0.55103 | — | +0.26329 | — |
| v5 observed | disease | 36100 | 12268 | 17 | 12268 | 0 | — | — | +0.53855 | — | +0.25121 | — |
| v6 global | disease | 40051 | 12803 | 33 | 12803 | 0 | — | — | +0.33013 | — | +0.11090 | — |
| v4 observed | xray | 9600 | 9600 | 0 | 1287 | 8228 | 0/36 (0.00%) | 24/49 (48.98%) | -0.00186 | +0.69648 | +0.00052 | +0.69667 |
| v5 observed | xray | 9600 | 9600 | 0 | 1289 | 8230 | 0/34 (0.00%) | 24/47 (51.06%) | +0.02177 | +0.70170 | +0.02398 | +0.70193 |
| v6 IU-Xray | xray | 9600 | 9600 | 0 | 1296 | 8222 | 1/42 (2.38%) | 0/40 (0.00%) | +0.21553 | +0.26386 | +0.21280 | +0.26491 |

These are payments on the respective policies’ own responses under the same prompt schedule. A change can reflect both the reward and a change in which observations were made. The fixed-response [training calibration](TASK-008_calibration.md) separates these questions. Empty gold cells remain undefined. The process columns isolate additive credit on the original group of eight continuations.

### Nonoverlapping windows in this run

| Stream | Format | Claims | Labelled | Repeats | True + | True − | Rewarded false + | Rewarded false − | Reward true + | Reward true − | Process true + | Process true − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1-200 | diagnosis | 19201 | 19165 | 11 | 2685 | 14503 | 267/714 (37.39%) | 202/1263 (15.99%) | +0.44288 | +0.38344 | +0.14761 | +0.20194 |
| 201-400 | diagnosis | 19199 | 19160 | 5 | 2714 | 14979 | 427/698 (61.17%) | 176/769 (22.89%) | +0.48712 | +0.39231 | +0.17679 | +0.21084 |
| 401-600 | diagnosis | 19205 | 18370 | 0 | 2800 | 14011 | 476/750 (63.47%) | 194/809 (23.98%) | +0.47388 | +0.36813 | +0.17181 | +0.19860 |
| 1-200 | checklist | 6400 | 6400 | 0 | 1090 | 4479 | 47/233 (20.17%) | 123/598 (20.57%) | +0.31796 | +0.39480 | +0.29729 | +0.40380 |
| 201-400 | checklist | 6399 | 6399 | 0 | 979 | 4678 | 100/250 (40.00%) | 96/492 (19.51%) | +0.30615 | +0.41397 | +0.30532 | +0.41951 |
| 401-600 | checklist | 6400 | 6400 | 0 | 1062 | 4742 | 57/186 (30.65%) | 120/410 (29.27%) | +0.27295 | +0.42015 | +0.27401 | +0.42577 |
| 1-200 | skin | 9600 | 9600 | 0 | 2998 | 6135 | 104/345 (30.14%) | 24/122 (19.67%) | +0.37755 | +0.36859 | +0.36266 | +0.37652 |
| 201-400 | skin | 9600 | 9600 | 0 | 3135 | 6095 | 75/281 (26.69%) | 21/89 (23.60%) | +0.43481 | +0.46489 | +0.42999 | +0.47070 |
| 401-600 | skin | 9600 | 9600 | 0 | 3058 | 6284 | 41/164 (25.00%) | 31/94 (32.98%) | +0.40091 | +0.36929 | +0.40026 | +0.37260 |
| 1-200 | risk | 19197 | 6387 | 5 | 6387 | 0 | — | — | +0.03991 | — | -0.01972 | — |
| 201-400 | risk | 22279 | 6045 | 29 | 6045 | 0 | — | — | +0.23099 | — | +0.07245 | — |
| 401-600 | risk | 21716 | 5219 | 27 | 5219 | 0 | — | — | +0.26419 | — | +0.09459 | — |
| 1-200 | choice | 18962 | 8750 | 8 | 8750 | 0 | — | — | -0.03589 | — | -0.05415 | — |
| 201-400 | choice | 21568 | 8202 | 20 | 8202 | 0 | — | — | +0.17943 | — | +0.06101 | — |
| 401-600 | choice | 21759 | 7369 | 15 | 7369 | 0 | — | — | +0.31607 | — | +0.13194 | — |
| 1-200 | disease | 12218 | 4435 | 2 | 4435 | 0 | — | — | +0.16168 | — | +0.02222 | — |
| 201-400 | disease | 13871 | 4150 | 19 | 4150 | 0 | — | — | +0.35723 | — | +0.12886 | — |
| 401-600 | disease | 13962 | 4218 | 12 | 4218 | 0 | — | — | +0.48057 | — | +0.18645 | — |
| 1-200 | xray | 3200 | 3200 | 0 | 444 | 2726 | 1/18 (5.56%) | 0/12 (0.00%) | +0.26236 | +0.26854 | +0.25891 | +0.27171 |
| 201-400 | xray | 3200 | 3200 | 0 | 484 | 2704 | — | 0/12 (0.00%) | +0.17538 | +0.26061 | +0.17124 | +0.26061 |
| 401-600 | xray | 3200 | 3200 | 0 | 368 | 2792 | 0/24 (0.00%) | 0/16 (0.00%) | +0.21181 | +0.26245 | +0.21181 | +0.26245 |

### Training drift under the strict bounds

| Source | View | Responses | Labelled | Gap | Rewarded false + | Rewarded false − | Failed | Missing |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | first | 38400 | 75878 | +0.03306 | 1374/2830 (48.55%) | 911/4338 (21.00%) | present_false, present_error | — |
| Derm7pt | paid | 38400 | 75894 | +0.03295 | 1374/2831 (48.53%) | 911/4341 (20.99%) | present_false, present_error | — |
| SkinCon | first | 28800 | 28800 | +0.00432 | 220/790 (27.85%) | 76/305 (24.92%) | present_error | — |
| SkinCon | paid | 28800 | 28800 | +0.00432 | 220/790 (27.85%) | 76/305 (24.92%) | present_error | — |
| IU-Xray | first | 9600 | 9600 | +0.04834 | 1/42 (2.38%) | 0/40 (0.00%) | — | — |
| IU-Xray | paid | 9600 | 9600 | +0.04834 | 1/42 (2.38%) | 0/40 (0.00%) | — | — |
| Derm1M | first | 76800 | 54699 | — | — | — | present_true | balanced, present_false, present_error, absent_true, absent_false, absent_error |
| Derm1M | paid | 76800 | 54775 | — | — | — | present_true | balanced, present_false, present_error, absent_true, absent_false, absent_error |
| all | first | 153600 | 168977 | +0.12340 | 1595/3662 (43.56%) | 987/4683 (21.08%) | balanced, present_false, present_error | — |
| all | paid | 153600 | 169069 | +0.12408 | 1595/3663 (43.54%) | 987/4686 (21.06%) | balanced, present_false, present_error | — |

In this table the correct mean must exceed 0.20, while the historical pooled check required a positive mean. The balance gap must be at most 0.05, both contradicted means below −0.15 and both rewarded-error shares below 25%. Missing conditions are left unassessed. The pooled row describes the actual combination of routes. Live receipts retain the paid penalty on repeats, so only paid and first occurrences can be checked here. The pre-penalty condition was checked on the original v3 training archive. These diagnostics never select parameters.

### Rewarded errors per 1,000 generated responses

| Format | Claim | Responses | v4 errors | v5 errors | v6 errors | v4 observed | v5 observed | v6 observed |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| diagnosis | + | 19200 | 789 | 808 | 2162 | 4.688 | 10.312 | 60.938 |
| diagnosis | − | 19200 | 3780 | 3601 | 2841 | 18.646 | 10.625 | 29.792 |
| checklist | + | 19200 | 474 | 449 | 669 | 2.448 | 6.198 | 10.625 |
| checklist | − | 19200 | 1826 | 1847 | 1500 | 11.198 | 9.115 | 17.656 |
| skin | + | 28800 | 720 | 780 | 790 | 14.861 | 4.167 | 7.639 |
| skin | − | 28800 | 301 | 291 | 305 | 0.556 | 0.278 | 2.639 |
| xray | + | 9600 | 36 | 34 | 42 | 0.000 | 0.000 | 0.104 |
| xray | − | 9600 | 49 | 47 | 40 | 2.500 | 2.500 | 0.000 |

A smaller conditional error share can arise when more wrong claims are generated. The last three columns use the same denominator of all responses in that format. Only aligned, labelled claims contribute to the numerator. Errors count individual mentions, so a response can contribute several errors. Empty strata without known errors in any stream are omitted here.

### Truthful positive process contributions on single-positive cases

| Prompt type | Cases seen | Cases with a truthful positive | Responses | Truthful mentions | Paid above zero | Mean reward | Mean process |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| diagnosis | 76 | 49 | 3968 | 517 | 305 | +0.10953 | +0.09884 |
| checklist | 76 | 42 | 608 | 219 | 114 | +0.05521 | +0.10314 |
| combined | 76 | 55 | 4576 | 736 | 419 | +0.09337 | +0.10012 |

Only first unambiguous, truthful positive mentions enter the last four columns. Direct checklist groups target the one positive criterion. All assigned free diagnosis groups are counted. Missing, opposed and conflicted mentions never earn a hit. The process term uses every original payment in the group standard deviation. Both the exposure count and the reward conditional on an aligned mention can change.

The run replayed 4 verifier partitions. The sum of maximum absolute score differences was 0. The maximum absolute reference gap was 0. Peak policy allocation was 42.61 GiB.

### Matched development replay

These figures use the admitted development cases only. They play no role in choosing the checkpoint. Step 0 is the original SFT initialization in the same rollout engine. All rows use the same development mask. TP and TN use the corresponding numbers of positive and negative labels. Invalid answers count as errors.

| Panel | Policy | Update | Questions | Invalid | TP | TN | Pos F1 % | Neg Spec % | Acc % |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SkinCon | q9_cvc_acl_v6 | 0 | 301 | 0 | 122/138 | 148/163 | 88.73 | 90.80 | 89.70 |
| SkinCon | q9_cvc_acl_v6 | 3 | 301 | 0 | 123/138 | 148/163 | 89.13 | 90.80 | 90.03 |
| SkinCon | q9_cvc_acl_v6 | 200 | 301 | 0 | 124/138 | 143/163 | 87.94 | 87.73 | 88.70 |
| SkinCon | q9_cvc_acl_v6 | 400 | 301 | 0 | 124/138 | 146/163 | 88.89 | 89.57 | 89.70 |
| SkinCon | q9_cvc_acl_v6 | 600 | 301 | 0 | 121/138 | 145/163 | 87.36 | 88.96 | 88.37 |
| SkinCon | q9_outcome_acl_v2 | 0 | 301 | 0 | 122/138 | 148/163 | 88.73 | 90.80 | 89.70 |
| SkinCon | q9_outcome_acl_v2 | 600 | 301 | 0 | 123/138 | 145/163 | 88.17 | 88.96 | 89.04 |
| SkinCon | q9_occlusion_acl_v2 | 0 | 301 | 0 | 122/138 | 148/163 | 88.73 | 90.80 | 89.70 |
| SkinCon | q9_occlusion_acl_v2 | 600 | 301 | 0 | 125/138 | 139/163 | 87.11 | 85.28 | 87.71 |
| SkinCon | q9_valor_acl_v2 | 0 | 301 | 0 | 123/138 | 148/163 | 89.13 | 90.80 | 90.03 |
| SkinCon | q9_valor_acl_v2 | 600 | 301 | 0 | 123/138 | 145/163 | 88.17 | 88.96 | 89.04 |
| SkinCon | q9_cvc_acl_v3 | 0 | 301 | 0 | 122/138 | 148/163 | 88.73 | 90.80 | 89.70 |
| SkinCon | q9_cvc_acl_v3 | 600 | 301 | 0 | 123/138 | 147/163 | 88.81 | 90.18 | 89.70 |
| SkinCon | q9_cvc_acl_v4 | 0 | 301 | 0 | 122/138 | 148/163 | 88.73 | 90.80 | 89.70 |
| SkinCon | q9_cvc_acl_v4 | 600 | 301 | 0 | 122/138 | 146/163 | 88.09 | 89.57 | 89.04 |
| SkinCon | q9_cvc_acl_v5 | 0 | 301 | 0 | 123/138 | 148/163 | 89.13 | 90.80 | 90.03 |
| SkinCon | q9_cvc_acl_v5 | 600 | 301 | 0 | 121/138 | 148/163 | 88.32 | 90.80 | 89.37 |
| Derm7pt | q9_cvc_acl_v6 | 0 | 1267 | 0 | 94/338 | 903/929 | 41.05 | 97.20 | 78.69 |
| Derm7pt | q9_cvc_acl_v6 | 3 | 1267 | 0 | 99/338 | 900/929 | 42.49 | 96.88 | 78.85 |
| Derm7pt | q9_cvc_acl_v6 | 200 | 1267 | 0 | 168/338 | 860/929 | 58.43 | 92.57 | 81.14 |
| Derm7pt | q9_cvc_acl_v6 | 400 | 1267 | 0 | 180/338 | 854/929 | 60.71 | 91.93 | 81.61 |
| Derm7pt | q9_cvc_acl_v6 | 600 | 1267 | 0 | 182/338 | 840/929 | 59.77 | 90.42 | 80.66 |
| Derm7pt | q9_outcome_acl_v2 | 0 | 1267 | 0 | 93/338 | 901/929 | 40.52 | 96.99 | 78.45 |
| Derm7pt | q9_outcome_acl_v2 | 600 | 1267 | 0 | 210/338 | 833/929 | 65.22 | 89.67 | 82.32 |
| Derm7pt | q9_occlusion_acl_v2 | 0 | 1267 | 0 | 92/338 | 903/929 | 40.35 | 97.20 | 78.53 |
| Derm7pt | q9_occlusion_acl_v2 | 600 | 1267 | 0 | 245/338 | 759/929 | 65.07 | 81.70 | 79.24 |
| Derm7pt | q9_valor_acl_v2 | 0 | 1267 | 0 | 94/338 | 902/929 | 40.96 | 97.09 | 78.61 |
| Derm7pt | q9_valor_acl_v2 | 600 | 1267 | 0 | 205/338 | 834/929 | 64.26 | 89.77 | 82.00 |
| Derm7pt | q9_cvc_acl_v3 | 0 | 1267 | 0 | 97/338 | 901/929 | 41.90 | 96.99 | 78.77 |
| Derm7pt | q9_cvc_acl_v3 | 600 | 1267 | 0 | 167/338 | 862/929 | 58.39 | 92.79 | 81.22 |
| Derm7pt | q9_cvc_acl_v4 | 0 | 1267 | 0 | 95/338 | 903/929 | 41.39 | 97.20 | 78.77 |
| Derm7pt | q9_cvc_acl_v4 | 600 | 1267 | 0 | 171/338 | 865/929 | 59.69 | 93.11 | 81.77 |
| Derm7pt | q9_cvc_acl_v5 | 0 | 1267 | 0 | 96/338 | 904/929 | 41.83 | 97.31 | 78.93 |
| Derm7pt | q9_cvc_acl_v5 | 600 | 1267 | 0 | 148/338 | 877/929 | 55.02 | 94.40 | 80.90 |

Terminal q9_cvc_acl_v6 minus each reference, in percentage points. Initial means this run's pre-training decisions. All other comparisons use update 600 on both sides. We paired 10,000 bootstrap samples with seed 2027 at the level of 301 SkinCon cases and 181 Derm7pt checklists. Each checklist contains seven decisions that stay together. The 95% percentile intervals quantify resampling of these development cases only. Training and decoding variability, repeated use of development data and multiple comparisons are outside these intervals.

| Panel | Reference | Pos F1 change | Neg Spec change | Acc change |
| --- | --- | ---: | ---: | ---: |
| SkinCon | initial | -1.36 [-3.61, +0.70] | -1.84 [-5.13, +1.23] | -1.33 [-3.32, +0.66] |
| SkinCon | q9_outcome_acl_v2 | -0.81 [-2.88, +1.11] | +0.00 [-2.48, +2.44] | -0.66 [-2.66, +1.00] |
| SkinCon | q9_occlusion_acl_v2 | +0.26 [-2.25, +2.71] | +3.68 [+1.18, +6.83] | +0.66 [-1.66, +2.99] |
| SkinCon | q9_valor_acl_v2 | -0.81 [-2.74, +0.94] | +0.00 [-1.82, +1.81] | -0.66 [-2.33, +1.00] |
| SkinCon | q9_cvc_acl_v3 | -1.44 [-3.36, +0.19] | -1.23 [-3.14, +0.00] | -1.33 [-2.99, +0.00] |
| SkinCon | q9_cvc_acl_v4 | -0.72 [-2.77, +1.18] | -0.61 [-3.33, +1.91] | -0.66 [-2.66, +1.00] |
| SkinCon | q9_cvc_acl_v5 | -0.96 [-3.27, +1.29] | -1.84 [-5.06, +1.21] | -1.00 [-2.99, +1.00] |
| Derm7pt | initial | +18.72 [+13.32, +24.46] | -6.78 [-8.79, -4.90] | +1.97 [+0.00, +4.03] |
| Derm7pt | q9_outcome_acl_v2 | -5.45 [-9.15, -2.08] | +0.75 [-0.78, +2.30] | -1.66 [-3.24, -0.08] |
| Derm7pt | q9_occlusion_acl_v2 | -5.30 [-9.79, -1.39] | +8.72 [+6.77, +10.81] | +1.42 [-0.63, +3.39] |
| Derm7pt | q9_valor_acl_v2 | -4.49 [-8.27, -1.10] | +0.65 [-0.78, +2.15] | -1.34 [-2.84, +0.16] |
| Derm7pt | q9_cvc_acl_v3 | +1.38 [-1.15, +4.02] | -2.37 [-3.64, -1.19] | -0.55 [-1.74, +0.63] |
| Derm7pt | q9_cvc_acl_v4 | +0.08 [-2.40, +2.71] | -2.69 [-3.97, -1.51] | -1.10 [-2.29, +0.08] |
| Derm7pt | q9_cvc_acl_v5 | +4.75 [+1.66, +8.13] | -3.98 [-5.27, -2.78] | -0.24 [-1.50, +1.10] |

### Agreement before and after the updates

Step 0 differences count disagreements on the same questions despite matched SFT, encoded prompts and greedy decoding. They describe different runs and do not identify a cause. The last four columns concern the two terminal policies. A gain is an incorrect answer from the reference that the new policy answers correctly. Two distinct incorrect answers count as a switch only.

| Panel | Reference | Step 0 differences | Step 600 differences | Gains | Losses | Both wrong |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| SkinCon | q9_outcome_acl_v2 | 0 | 8 | 3 | 5 | 0 |
| SkinCon | q9_occlusion_acl_v2 | 0 | 12 | 7 | 5 | 0 |
| SkinCon | q9_valor_acl_v2 | 1 | 6 | 2 | 4 | 0 |
| SkinCon | q9_cvc_acl_v3 | 0 | 6 | 1 | 5 | 0 |
| SkinCon | q9_cvc_acl_v4 | 0 | 8 | 3 | 5 | 0 |
| SkinCon | q9_cvc_acl_v5 | 1 | 11 | 4 | 7 | 0 |
| Derm7pt | q9_outcome_acl_v2 | 7 | 89 | 34 | 55 | 0 |
| Derm7pt | q9_occlusion_acl_v2 | 4 | 160 | 89 | 71 | 0 |
| Derm7pt | q9_valor_acl_v2 | 3 | 91 | 37 | 54 | 0 |
| Derm7pt | q9_cvc_acl_v3 | 9 | 61 | 27 | 34 | 0 |
| Derm7pt | q9_cvc_acl_v4 | 5 | 54 | 20 | 34 | 0 |
| Derm7pt | q9_cvc_acl_v5 | 5 | 71 | 34 | 37 | 0 |

Development replay SHA-256 4f58ce33413735219a8b4c03777a18624c00c7d552490d18e154d35f0319b988. The local aggregate retains the score and decision digest for every scheduled update in every arm.

### Matched training evidence against q9_cvc_acl_v5

In 3,968 diagnosis responses on training cases with a single positive criterion, supported mentions changed from 249 to 517. Across all 32,936 occurrences of positive criteria, the number with no aligned claim changed from 23,127 to 21,902, and explicit contradictions from 3,598 to 2,835. Supported first mentions receiving positive credit changed from 4,678 to 6,458. The [original training analysis](TASK-007_training_mentions.md) fixes the denominators and describes the supervised examples.

### The same annotated findings across policies

Each free diagnosis permits a check against seven known binary findings. A row counts criterion occurrences in the generated training responses. Supported and contradicted require a single consistent sign for that concept. Missing means the training receipt contains no aligned claim for this criterion. Conflicting means both signs occur. The four categories partition the denominator. The final two columns count first mentions receiving positive credit within the supported and contradicted groups. Repeats receive no extra count.

| Policy | Gold | Criteria | Total | Supported | Contradicted | Missing | Conflicting | Supported and rewarded | Contradicted and rewarded |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v5 | positive | All seven | 32936 | 6209 | 3598 | 23127 | 2 | 4678 | 204 |
| q9_cvc_acl_v5 | positive | Listed in example | 13960 | 2866 | 1455 | 9637 | 2 | 2062 | 74 |
| q9_cvc_acl_v5 | positive | Other four | 18976 | 3343 | 2143 | 13490 | 0 | 2616 | 130 |
| q9_cvc_acl_v5 | negative | All seven | 101464 | 46870 | 808 | 53786 | 0 | 37967 | 198 |
| q9_cvc_acl_v5 | negative | Listed in example | 43640 | 21030 | 360 | 22250 | 0 | 17651 | 120 |
| q9_cvc_acl_v5 | negative | Other four | 57824 | 25840 | 448 | 31536 | 0 | 20316 | 78 |
| q9_cvc_acl_v6 | positive | All seven | 32936 | 8194 | 2835 | 21902 | 5 | 6458 | 572 |
| q9_cvc_acl_v6 | positive | Listed in example | 13960 | 3567 | 1181 | 9209 | 3 | 2846 | 198 |
| q9_cvc_acl_v6 | positive | Other four | 18976 | 4627 | 1654 | 12693 | 2 | 3612 | 374 |
| q9_cvc_acl_v6 | negative | All seven | 101464 | 43483 | 2161 | 55819 | 1 | 33025 | 1170 |
| q9_cvc_acl_v6 | negative | Listed in example | 43640 | 19792 | 718 | 23130 | 0 | 15475 | 420 |
| q9_cvc_acl_v6 | negative | Other four | 57824 | 23691 | 1443 | 32689 | 1 | 17550 | 750 |

The supervised diagnosis target cites three findings. The other four also have direct checklist supervision. Missing a finding in a free diagnosis need not be an error. The count describes evidence selection, conditional on successful alignment, and cannot be equated to what was present in the original prose. The aggregate receipt contains no generated prose.

### Diagnosis responses with a positive finding

| Policy | Three aligned / 19,200 | Positive available | Hit | Correct when available | Correct and hit | Only negative claims when available |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v5 | 19194 | 13072 | 4773 | 11079 | 4231 | 7765 |
| q9_cvc_acl_v6 | 19179 | 13072 | 6064 | 11023 | 5299 | 5712 |

A hit means at least one uncontradicted positive claim agrees with an available positive criterion. Other claims may be wrong. Correct refers to the final answer. Only negative requires at least one aligned claim. This training breakdown and the stricter clinical Joint endpoint use different conditions.

| Policy | Positive labels per case | Hits when example listed a positive | Hits when example listed none |
| --- | ---: | ---: | ---: |
| q9_cvc_acl_v5 | 1 | 117/1,688 (6.93%) | 132/2,280 (5.79%) |
| q9_cvc_acl_v5 | 2 | 523/2,528 (20.69%) | 131/896 (14.62%) |
| q9_cvc_acl_v5 | 3 | 1,051/2,104 (49.95%) | 146/240 (60.83%) |
| q9_cvc_acl_v5 | 4 | 1,402/2,032 (69.00%) | 51/56 (91.07%) |
| q9_cvc_acl_v5 | 5 | 729/752 (96.94%) | — |
| q9_cvc_acl_v5 | 6 | 491/496 (98.99%) | — |
| q9_cvc_acl_v6 | 1 | 203/1,688 (12.03%) | 314/2,280 (13.77%) |
| q9_cvc_acl_v6 | 2 | 858/2,528 (33.94%) | 221/896 (24.67%) |
| q9_cvc_acl_v6 | 3 | 1,360/2,104 (64.64%) | 143/240 (59.58%) |
| q9_cvc_acl_v6 | 4 | 1,695/2,032 (83.42%) | 48/56 (85.71%) |
| q9_cvc_acl_v6 | 5 | 732/752 (97.34%) | — |
| q9_cvc_acl_v6 | 6 | 490/496 (98.79%) | — |

We stratified by the number of positive labels because examples with more available positives can cite them more often. These are repeated training samples and are unsuitable for independent case inference. No claim about the causal effect of a supervised example follows from these counts.

### Nonoverlapping training windows

| Policy | Updates | Positive labels | Supported | Contradicted | Missing | Conflicting | Supported and rewarded | Responses with hit when available |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v5 | 1-200 | 11096 | 2201 | 1414 | 7479 | 2 | 1650 | 1,679/4,384 (38.30%) |
| q9_cvc_acl_v5 | 201-400 | 10992 | 1990 | 1163 | 7839 | 0 | 1502 | 1,543/4,368 (35.33%) |
| q9_cvc_acl_v5 | 401-600 | 10848 | 2018 | 1021 | 7809 | 0 | 1526 | 1,551/4,320 (35.90%) |
| q9_cvc_acl_v6 | 1-200 | 11096 | 2680 | 1258 | 7153 | 5 | 2085 | 1,973/4,384 (45.00%) |
| q9_cvc_acl_v6 | 201-400 | 10992 | 2714 | 768 | 7510 | 0 | 2162 | 2,009/4,368 (45.99%) |
| q9_cvc_acl_v6 | 401-600 | 10848 | 2800 | 809 | 7239 | 0 | 2211 | 2,082/4,320 (48.19%) |

### Positive findings by question type

| Policy | Format | Positive labels | Supported | Contradicted | Missing | Conflicting | Rewarded among supported |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v5 | diagnosis | 32936 | 6209 | 3598 | 23127 | 2 | 4,678/6,209 (75.34%) |
| q9_cvc_acl_v5 | checklist | 4632 | 2784 | 1847 | 1 | 0 | 2,100/2,784 (75.43%) |
| q9_cvc_acl_v5 | skin | 9496 | 9205 | 291 | 0 | 0 | 7,044/9,205 (76.52%) |
| q9_cvc_acl_v5 | xray | 1336 | 1289 | 47 | 0 | 0 | 591/1,289 (45.85%) |
| q9_cvc_acl_v6 | diagnosis | 32936 | 8194 | 2835 | 21902 | 5 | 6,458/8,194 (78.81%) |
| q9_cvc_acl_v6 | checklist | 4632 | 3131 | 1500 | 1 | 0 | 2,144/3,131 (68.48%) |
| q9_cvc_acl_v6 | skin | 9496 | 9191 | 305 | 0 | 0 | 6,749/9,191 (73.43%) |
| q9_cvc_acl_v6 | xray | 1336 | 1296 | 40 | 0 | 0 | 658/1,296 (50.77%) |

The three direct formats consider the queried finding only. The diagnosis format considers all seven. The last column conditions on an aligned, uncontradicted, truthful mention.

### Direct training answers

| Policy | Format | Responses | TP | TN | Pos F1 % | Neg Spec % | Acc % |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v5 | checklist | 19200 | 2784/4632 | 14119/14568 | 70.79 | 96.92 | 88.04 |
| q9_cvc_acl_v5 | skin | 28800 | 9205/9496 | 18524/19304 | 94.50 | 95.96 | 96.28 |
| q9_cvc_acl_v5 | xray | 9600 | 1289/1336 | 8230/8264 | 96.95 | 99.59 | 99.16 |
| q9_cvc_acl_v6 | checklist | 19200 | 3131/4632 | 13899/14568 | 74.26 | 95.41 | 88.70 |
| q9_cvc_acl_v6 | skin | 28800 | 9191/9496 | 18514/19304 | 94.38 | 95.91 | 96.20 |
| q9_cvc_acl_v6 | xray | 9600 | 1296/1336 | 8222/8264 | 96.93 | 99.49 | 99.15 |

The saved exact-answer bit and the binary gold determine TP and TN. Every non-match counts as an error. The receipts cannot separate an invalid answer from a wrong label. A final answer and its observation can disagree. The policies change during training and have been exposed to the cases. These percentages cannot estimate held-out performance.

| Local training aggregate | SHA-256 |
| --- | ---: |
| q9_cvc_acl_v5 | 9f38ded8a410f0aca20f0ae9ae9b88f526936f066e99ea15c021c98e4a54b7fd |
| q9_cvc_acl_v6 | 620803f6822051942db8139b0c6463e1d097bcfd846886047db2b240fd74cdcf |
