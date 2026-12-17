# TASK-007 · Audit q9_cvc_acl_v5 training through step 200

## Audit q9_cvc_acl_v5 training through step 200 · 2026-12-17T21:01:20Z

Across 51,200 training responses all 23 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.3261 and +0.4426, a gap of 0.1166. At step 200 the pooled paid view did not meet the historical balance and error checks. The original training-only eligibility decision remains fixed.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 25892 | +0.32605 | 928 | -0.63172 | 133 | 14.332 | 28969 |
| paid | absent | 28548 | +0.44262 | 2230 | -0.37220 | 155 | 6.951 | 28 |
| first | present | 25883 | +0.32634 | 928 | -0.63172 | 133 | 14.332 | 28962 |
| first | absent | 28543 | +0.44278 | 2228 | -0.37209 | 155 | 6.957 | 28 |
| process | present | 25892 | +0.15679 | 928 | -0.32162 | 133 | 14.332 | 28969 |
| process | absent | 28548 | +0.32164 | 2230 | -0.15958 | 155 | 6.951 | 28 |

The stream contained 86,595 observations and 86,595 aligned scores. 23 responses repeated at least one receipt concept. 2 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check False. Receipt digest 45a1eb6ad543d4c09602e10a2e24ccd5cd54f68abab620d4180c6549ab0f5dbf. Training prefix digest 2c1448fcae8d8a2d1f2f9a78e632262522ab2861889b41207df204c0993e13d7. Local aggregate digest 7b062bd1df0424b2b407e6089f6a96e9cfcd9c94ed4863ff200ac1ca03140a98.

This is an early training diagnostic. The predefined final checkpoint and clinical evaluation schedule are unchanged.

### Signed reward and process credit by training format

| Stream | Format | Claims | Labelled | Repeats | True + | True − | Rewarded false + | Rewarded false − | Reward true + | Reward true − | Process true + | Process true − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| v5 Derm7pt | diagnosis | 19200 | 19160 | 8 | 2203 | 15118 | 82/422 (19.43%) | 76/1417 (5.36%) | +0.50180 | +0.44960 | +0.16391 | +0.21467 |
| v5 Derm7pt | checklist | 6400 | 6400 | 0 | 1021 | 4528 | 19/184 (10.33%) | 71/667 (10.64%) | +0.55885 | +0.33379 | +0.48528 | +0.34599 |
| v5 SkinCon | skin | 9600 | 9600 | 0 | 2989 | 6173 | 32/307 (10.42%) | 8/131 (6.11%) | +0.39959 | +0.39137 | +0.40119 | +0.39814 |
| v5 global | risk | 18264 | 6240 | 6 | 6240 | 0 | — | — | +0.30808 | — | +0.11307 | — |
| v5 global | choice | 18164 | 8651 | 5 | 8651 | 0 | — | — | +0.21674 | — | +0.07646 | — |
| v5 global | disease | 11767 | 4347 | 4 | 4347 | 0 | — | — | +0.40056 | — | +0.13866 | — |
| v5 global | xray | 3200 | 3200 | 0 | 441 | 2729 | 0/15 (0.00%) | 0/15 (0.00%) | +0.07496 | +0.70041 | +0.07741 | +0.70076 |

### Training drift under the strict bounds

| Source | View | Responses | Labelled | Gap | Rewarded false + | Rewarded false − | Failed | Missing |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | first | 12800 | 25552 | +0.09704 | 101/606 (16.67%) | 147/2082 (7.06%) | balanced | — |
| Derm7pt | paid | 12800 | 25560 | +0.09696 | 101/606 (16.67%) | 147/2084 (7.05%) | balanced | — |
| SkinCon | first | 9600 | 9600 | +0.00822 | 32/307 (10.42%) | 8/131 (6.11%) | — | — |
| SkinCon | paid | 9600 | 9600 | +0.00822 | 32/307 (10.42%) | 8/131 (6.11%) | — | — |
| IU-Xray | first | 3200 | 3200 | +0.62545 | 0/15 (0.00%) | 0/15 (0.00%) | balanced, present_true | — |
| IU-Xray | paid | 3200 | 3200 | +0.62545 | 0/15 (0.00%) | 0/15 (0.00%) | balanced, present_true | — |
| Derm1M | first | 25600 | 19230 | — | — | — | — | balanced, present_false, present_error, absent_true, absent_false, absent_error |
| Derm1M | paid | 25600 | 19238 | — | — | — | — | balanced, present_false, present_error, absent_true, absent_false, absent_error |
| all | first | 51200 | 57582 | +0.11644 | 133/928 (14.33%) | 155/2228 (6.96%) | balanced | — |
| all | paid | 51200 | 57598 | +0.11656 | 133/928 (14.33%) | 155/2230 (6.95%) | balanced | — |

In this table the correct mean must exceed 0.20, unlike the earlier pooled check that required it to exceed zero. The balance gap must be at most 0.05, both contradicted means below −0.15 and both rewarded-error shares below 25%. Missing conditions are left unassessed. The pooled row describes the actual combination of routes. Live receipts retain the paid penalty on repeats, so only paid and first occurrences can be checked here. The pre-penalty condition was checked on the original v3 training archive. These diagnostics never select parameters.

The run replayed 4 verifier partitions. The sum of maximum absolute score differences was 0. The maximum absolute reference gap was 0. Peak policy allocation was 42.23 GiB.

## Audit q9_cvc_acl_v5 training through step 400 · 2026-12-17T21:32:49Z

Across 102,400 training responses all 46 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.3846 and +0.4572, a gap of 0.0726. At step 400 the pooled paid view did not meet the historical balance and error checks. The original training-only eligibility decision remains fixed.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 50036 | +0.38455 | 1566 | -0.52608 | 291 | 18.582 | 62497 |
| paid | absent | 57925 | +0.45718 | 4147 | -0.34974 | 275 | 6.631 | 60 |
| first | present | 50019 | +0.38485 | 1566 | -0.52608 | 291 | 18.582 | 62477 |
| first | absent | 57918 | +0.45730 | 4145 | -0.34967 | 275 | 6.634 | 60 |
| process | present | 50036 | +0.20210 | 1566 | -0.28413 | 291 | 18.582 | 62497 |
| process | absent | 57925 | +0.33067 | 4147 | -0.16648 | 275 | 6.631 | 60 |

The stream contained 176,234 observations and 176,231 aligned scores. 46 responses repeated at least one receipt concept. 2 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check False. Receipt digest d3ab3898a0841beb7792e9e467b1b97833b0f378b2edc677af6447d3e6e8b97e. Training prefix digest 58082b308f1822758d1a35a41c77870f96230017b75dfee7b9bca6fad4a28293. Local aggregate digest 5c2b9e5caa704558a6256ac41aa7c7dfae8621a30d8aea1b3a92cae4db6f6ced.

This is an early training diagnostic. The predefined final checkpoint and clinical evaluation schedule are unchanged.

### Signed reward and process credit by training format

| Stream | Format | Claims | Labelled | Repeats | True + | True − | Rewarded false + | Rewarded false − | Reward true + | Reward true − | Process true + | Process true − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| v5 Derm7pt | diagnosis | 38400 | 38320 | 10 | 4193 | 30917 | 145/630 (23.02%) | 140/2580 (5.43%) | +0.51375 | +0.47119 | +0.17794 | +0.22933 |
| v5 Derm7pt | checklist | 12799 | 12799 | 0 | 1835 | 9315 | 74/325 (22.77%) | 119/1324 (8.99%) | +0.54064 | +0.34167 | +0.50988 | +0.35145 |
| v5 SkinCon | skin | 19200 | 19200 | 0 | 6126 | 12260 | 72/596 (12.08%) | 8/218 (3.67%) | +0.41044 | +0.40092 | +0.41338 | +0.40560 |
| v5 global | risk | 37967 | 12172 | 19 | 12172 | 0 | — | — | +0.37406 | — | +0.16279 | — |
| v5 global | choice | 37505 | 16480 | 9 | 16480 | 0 | — | — | +0.30401 | — | +0.13296 | — |
| v5 global | disease | 23960 | 8303 | 8 | 8303 | 0 | — | — | +0.48099 | — | +0.20463 | — |
| v5 global | xray | 6400 | 6400 | 0 | 927 | 5433 | 0/15 (0.00%) | 8/25 (32.00%) | +0.02599 | +0.70251 | +0.02848 | +0.70269 |

### Training drift under the strict bounds

| Source | View | Responses | Labelled | Gap | Rewarded false + | Rewarded false − | Failed | Missing |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | first | 25600 | 51109 | +0.08074 | 219/955 (22.93%) | 259/3902 (6.64%) | balanced | — |
| Derm7pt | paid | 25600 | 51119 | +0.08074 | 219/955 (22.93%) | 259/3904 (6.63%) | balanced | — |
| SkinCon | first | 19200 | 19200 | +0.00952 | 72/596 (12.08%) | 8/218 (3.67%) | — | — |
| SkinCon | paid | 19200 | 19200 | +0.00952 | 72/596 (12.08%) | 8/218 (3.67%) | — | — |
| IU-Xray | first | 6400 | 6400 | +0.67653 | 0/15 (0.00%) | 8/25 (32.00%) | balanced, present_true, absent_false, absent_error | — |
| IU-Xray | paid | 6400 | 6400 | +0.67653 | 0/15 (0.00%) | 8/25 (32.00%) | balanced, present_true, absent_false, absent_error | — |
| Derm1M | first | 51200 | 36939 | — | — | — | — | balanced, present_false, present_error, absent_true, absent_false, absent_error |
| Derm1M | paid | 51200 | 36955 | — | — | — | — | balanced, present_false, present_error, absent_true, absent_false, absent_error |
| all | first | 102400 | 113648 | +0.07245 | 291/1566 (18.58%) | 275/4145 (6.63%) | balanced | — |
| all | paid | 102400 | 113674 | +0.07263 | 291/1566 (18.58%) | 275/4147 (6.63%) | balanced | — |

In this table the correct mean must exceed 0.20, unlike the earlier pooled check that required it to exceed zero. The balance gap must be at most 0.05, both contradicted means below −0.15 and both rewarded-error shares below 25%. Missing conditions are left unassessed. The pooled row describes the actual combination of routes. Live receipts retain the paid penalty on repeats, so only paid and first occurrences can be checked here. The pre-penalty condition was checked on the original v3 training archive. These diagnostics never select parameters.

The run replayed 4 verifier partitions. The sum of maximum absolute score differences was 0. The maximum absolute reference gap was 0. Peak policy allocation was 42.23 GiB.

## Audit q9_cvc_acl_v5 training through step 600 · 2026-12-17T22:03:57Z

Across 153,600 training responses all 73 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.4202 and +0.4616, a gap of 0.0414. At step 600 the pooled paid view met the historical balance and error checks. The original training-only eligibility decision remains fixed.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 72661 | +0.42018 | 2071 | -0.48244 | 437 | 21.101 | 96262 |
| paid | absent | 87750 | +0.46162 | 5786 | -0.33610 | 411 | 7.103 | 77 |
| first | present | 72626 | +0.42062 | 2071 | -0.48244 | 437 | 21.101 | 96233 |
| first | absent | 87743 | +0.46170 | 5784 | -0.33604 | 411 | 7.106 | 77 |
| process | present | 72661 | +0.22958 | 2071 | -0.25885 | 437 | 21.101 | 96262 |
| process | absent | 87750 | +0.33422 | 5786 | -0.16539 | 411 | 7.103 | 77 |

The stream contained 264,610 observations and 264,607 aligned scores. 73 responses repeated at least one receipt concept. 2 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check True. Receipt digest 6d9171167027d55cb4b8bae9fc08ce046bc7c4fab843528f0f76c2d925d6e791. Training prefix digest b890876b177b7e6ec6c5c0951d118780524564dbde6af81c970ff394146614d2. Local aggregate digest e4dcc95ec55a2a5d38dd708fa4cae2bf2554187cd2b90748573a8f217fe4d82c.

### Signed reward and process credit by training format

| Stream | Format | Claims | Labelled | Repeats | True + | True − | Rewarded false + | Rewarded false − | Reward true + | Reward true − | Process true + | Process true − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| v3 routed | diagnosis | 57604 | 57490 | 7 | 6963 | 45725 | 325/1257 (25.86%) | 284/3545 (8.01%) | +0.40850 | +0.41351 | +0.13918 | +0.18872 |
| v4 pooled | diagnosis | 57601 | 57498 | 12 | 6060 | 46869 | 90/789 (11.41%) | 358/3780 (9.47%) | +0.14584 | +0.40025 | +0.06683 | +0.20828 |
| v4 routed | diagnosis | 57601 | 57498 | 12 | 6060 | 46869 | 203/789 (25.73%) | 237/3780 (6.27%) | +0.52625 | +0.47800 | +0.18409 | +0.23681 |
| v5 Derm7pt | diagnosis | 57604 | 57497 | 10 | 6211 | 46877 | 198/808 (24.50%) | 204/3601 (5.67%) | +0.51590 | +0.48023 | +0.18322 | +0.23776 |
| v3 routed | checklist | 19199 | 19199 | 0 | 3091 | 13934 | 126/634 (19.87%) | 167/1540 (10.84%) | +0.37897 | +0.35430 | +0.39214 | +0.36344 |
| v4 pooled | checklist | 19199 | 19199 | 0 | 2805 | 14094 | 47/474 (9.92%) | 215/1826 (11.77%) | +0.11275 | +0.29392 | +0.12754 | +0.29789 |
| v4 routed | checklist | 19199 | 19199 | 0 | 2805 | 14094 | 118/474 (24.89%) | 167/1826 (9.15%) | +0.50884 | +0.34553 | +0.49854 | +0.35308 |
| v5 Derm7pt | checklist | 19199 | 19199 | 0 | 2784 | 14119 | 119/449 (26.50%) | 175/1847 (9.47%) | +0.50747 | +0.34354 | +0.49388 | +0.35170 |
| v3 routed | skin | 28800 | 28800 | 0 | 9247 | 18497 | 120/807 (14.87%) | 8/249 (3.21%) | +0.40009 | +0.39993 | +0.40240 | +0.40352 |
| v4 pooled | skin | 28800 | 28800 | 0 | 9195 | 18584 | 428/720 (59.44%) | 16/301 (5.32%) | +0.83016 | +0.47024 | +0.82141 | +0.47199 |
| v4 routed | skin | 28800 | 28800 | 0 | 9195 | 18584 | 120/720 (16.67%) | 8/301 (2.66%) | +0.40530 | +0.39389 | +0.40839 | +0.39774 |
| v5 SkinCon | skin | 28800 | 28800 | 0 | 9205 | 18524 | 120/780 (15.38%) | 8/291 (2.75%) | +0.40368 | +0.39789 | +0.40730 | +0.40165 |
| v3 routed | risk | 51838 | 16784 | 28 | 16784 | 0 | — | — | +0.37924 | — | +0.17835 | — |
| v4 pooled | risk | 57217 | 17098 | 20 | 17098 | 0 | — | — | +0.42230 | — | +0.19470 | — |
| v4 routed | risk | 57217 | 17098 | 20 | 17098 | 0 | — | — | +0.41861 | — | +0.19234 | — |
| v5 global | risk | 56750 | 17192 | 27 | 17192 | 0 | — | — | +0.40340 | — | +0.18202 | — |
| v3 routed | choice | 51441 | 23087 | 18 | 23087 | 0 | — | — | +0.35260 | — | +0.18117 | — |
| v4 pooled | choice | 56950 | 23720 | 16 | 23720 | 0 | — | — | +0.37317 | — | +0.18605 | — |
| v4 routed | choice | 56950 | 23720 | 16 | 23720 | 0 | — | — | +0.37223 | — | +0.18402 | — |
| v5 global | choice | 56554 | 23712 | 19 | 23712 | 0 | — | — | +0.36384 | — | +0.17616 | — |
| v3 routed | disease | 32968 | 11895 | 18 | 11895 | 0 | — | — | +0.52454 | — | +0.26147 | — |
| v4 pooled | disease | 36494 | 12288 | 17 | 12288 | 0 | — | — | +0.55103 | — | +0.26329 | — |
| v4 routed | disease | 36494 | 12288 | 17 | 12288 | 0 | — | — | +0.54514 | — | +0.25946 | — |
| v5 global | disease | 36100 | 12268 | 17 | 12268 | 0 | — | — | +0.53855 | — | +0.25121 | — |
| v3 routed | xray | 9600 | 9600 | 0 | 1295 | 8225 | 0/39 (0.00%) | 24/41 (58.54%) | +0.02358 | +0.70249 | +0.02551 | +0.70259 |
| v4 pooled | xray | 9600 | 9600 | 0 | 1287 | 8228 | 0/36 (0.00%) | 24/49 (48.98%) | -0.00186 | +0.69648 | +0.00052 | +0.69667 |
| v4 routed | xray | 9600 | 9600 | 0 | 1287 | 8228 | 0/36 (0.00%) | 24/49 (48.98%) | +0.02617 | +0.70224 | +0.02772 | +0.70242 |
| v5 global | xray | 9600 | 9600 | 0 | 1289 | 8230 | 0/34 (0.00%) | 24/47 (51.06%) | +0.02177 | +0.70170 | +0.02398 | +0.70193 |

Holding v4 claims fixed separates calibration changes from a change of the generated claim distribution. The comparison to v5 also allows the policy and its outputs to change. Exact saturation bounds for v4 are in the calibration audit. Empty gold cells remain undefined. The process columns isolate additive credit on the original group of eight continuations.

### Nonoverlapping windows in this run

| Stream | Format | Claims | Labelled | Repeats | True + | True − | Rewarded false + | Rewarded false − | Reward true + | Reward true − | Process true + | Process true − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1-200 | diagnosis | 19200 | 19160 | 8 | 2203 | 15118 | 82/422 (19.43%) | 76/1417 (5.36%) | +0.50180 | +0.44960 | +0.16391 | +0.21467 |
| 201-400 | diagnosis | 19200 | 19160 | 2 | 1990 | 15799 | 63/208 (30.29%) | 64/1163 (5.50%) | +0.52697 | +0.49184 | +0.19346 | +0.24335 |
| 401-600 | diagnosis | 19204 | 19177 | 0 | 2018 | 15960 | 53/178 (29.78%) | 64/1021 (6.27%) | +0.52036 | +0.49774 | +0.19420 | +0.25408 |
| 1-200 | checklist | 6400 | 6400 | 0 | 1021 | 4528 | 19/184 (10.33%) | 71/667 (10.64%) | +0.55885 | +0.33379 | +0.48528 | +0.34599 |
| 201-400 | checklist | 6399 | 6399 | 0 | 814 | 4787 | 55/141 (39.01%) | 48/657 (7.31%) | +0.51780 | +0.34911 | +0.54072 | +0.35662 |
| 401-600 | checklist | 6400 | 6400 | 0 | 949 | 4804 | 45/124 (36.29%) | 56/523 (10.71%) | +0.44334 | +0.34718 | +0.46294 | +0.35216 |
| 1-200 | skin | 9600 | 9600 | 0 | 2989 | 6173 | 32/307 (10.42%) | 8/131 (6.11%) | +0.39959 | +0.39137 | +0.40119 | +0.39814 |
| 201-400 | skin | 9600 | 9600 | 0 | 3137 | 6087 | 40/289 (13.84%) | 0/87 (0.00%) | +0.42077 | +0.41061 | +0.42500 | +0.41316 |
| 401-600 | skin | 9600 | 9600 | 0 | 3079 | 6264 | 48/184 (26.09%) | 0/73 (0.00%) | +0.39025 | +0.39195 | +0.39519 | +0.39394 |
| 1-200 | risk | 18264 | 6240 | 6 | 6240 | 0 | — | — | +0.30808 | — | +0.11307 | — |
| 201-400 | risk | 19703 | 5932 | 13 | 5932 | 0 | — | — | +0.44346 | — | +0.21508 | — |
| 401-600 | risk | 18783 | 5020 | 8 | 5020 | 0 | — | — | +0.47456 | — | +0.22865 | — |
| 1-200 | choice | 18164 | 8651 | 5 | 8651 | 0 | — | — | +0.21674 | — | +0.07646 | — |
| 201-400 | choice | 19341 | 7829 | 4 | 7829 | 0 | — | — | +0.40045 | — | +0.19538 | — |
| 401-600 | choice | 19049 | 7232 | 10 | 7232 | 0 | — | — | +0.50017 | — | +0.27461 | — |
| 1-200 | disease | 11767 | 4347 | 4 | 4347 | 0 | — | — | +0.40056 | — | +0.13866 | — |
| 201-400 | disease | 12193 | 3956 | 4 | 3956 | 0 | — | — | +0.56936 | — | +0.27712 | — |
| 401-600 | disease | 12140 | 3965 | 9 | 3965 | 0 | — | — | +0.65908 | — | +0.34874 | — |
| 1-200 | xray | 3200 | 3200 | 0 | 441 | 2729 | 0/15 (0.00%) | 0/15 (0.00%) | +0.07496 | +0.70041 | +0.07741 | +0.70076 |
| 201-400 | xray | 3200 | 3200 | 0 | 486 | 2704 | — | 8/10 (80.00%) | -0.01845 | +0.70464 | -0.01591 | +0.70464 |
| 401-600 | xray | 3200 | 3200 | 0 | 362 | 2797 | 0/19 (0.00%) | 16/22 (72.73%) | +0.01099 | +0.70013 | +0.01244 | +0.70046 |

### Training drift under the strict bounds

| Source | View | Responses | Labelled | Gap | Rewarded false + | Rewarded false − | Failed | Missing |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | first | 38400 | 76686 | +0.06471 | 317/1257 (25.22%) | 379/5446 (6.96%) | balanced, present_error | — |
| Derm7pt | paid | 38400 | 76696 | +0.06470 | 317/1257 (25.22%) | 379/5448 (6.96%) | balanced, present_error | — |
| SkinCon | first | 28800 | 28800 | +0.00580 | 120/780 (15.38%) | 8/291 (2.75%) | — | — |
| SkinCon | paid | 28800 | 28800 | +0.00580 | 120/780 (15.38%) | 8/291 (2.75%) | — | — |
| IU-Xray | first | 9600 | 9600 | +0.67993 | 0/34 (0.00%) | 24/47 (51.06%) | balanced, present_true, absent_false, absent_error | — |
| IU-Xray | paid | 9600 | 9600 | +0.67993 | 0/34 (0.00%) | 24/47 (51.06%) | balanced, present_true, absent_false, absent_error | — |
| Derm1M | first | 76800 | 53138 | — | — | — | — | balanced, present_false, present_error, absent_true, absent_false, absent_error |
| Derm1M | paid | 76800 | 53172 | — | — | — | — | balanced, present_false, present_error, absent_true, absent_false, absent_error |
| all | first | 153600 | 168224 | +0.04108 | 437/2071 (21.10%) | 411/5784 (7.11%) | — | — |
| all | paid | 153600 | 168268 | +0.04145 | 437/2071 (21.10%) | 411/5786 (7.10%) | — | — |

In this table the correct mean must exceed 0.20, unlike the earlier pooled check that required it to exceed zero. The balance gap must be at most 0.05, both contradicted means below −0.15 and both rewarded-error shares below 25%. Missing conditions are left unassessed. The pooled row describes the actual combination of routes. Live receipts retain the paid penalty on repeats, so only paid and first occurrences can be checked here. The pre-penalty condition was checked on the original v3 training archive. These diagnostics never select parameters.

### Rewarded errors per 1,000 generated responses

| Format | Claim | Responses | v4 errors | v5 errors | v4 original | v4 rescored | v5 observed |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| diagnosis | + | 19200 | 789 | 808 | 4.688 | 10.573 | 10.312 |
| diagnosis | − | 19200 | 3780 | 3601 | 18.646 | 12.344 | 10.625 |
| checklist | + | 19200 | 474 | 449 | 2.448 | 6.146 | 6.198 |
| checklist | − | 19200 | 1826 | 1847 | 11.198 | 8.698 | 9.115 |
| skin | + | 28800 | 720 | 780 | 14.861 | 4.167 | 4.167 |
| skin | − | 28800 | 301 | 291 | 0.556 | 0.278 | 0.278 |
| xray | + | 9600 | 36 | 34 | 0.000 | 0.000 | 0.000 |
| xray | − | 9600 | 49 | 47 | 2.500 | 2.500 | 2.500 |

A smaller conditional error share can arise when more wrong claims are generated. The last three columns use the same denominator of all responses in that format. Only aligned, labelled claims contribute to the numerator. Errors count individual mentions, so a response can contribute several errors. Empty strata without known errors in either stream are omitted here.

The run replayed 4 verifier partitions. The sum of maximum absolute score differences was 0. The maximum absolute reference gap was 0. Peak policy allocation was 42.60 GiB.

### Matched development replay

These figures use the admitted development cases only. They play no role in choosing the checkpoint. Step 0 is the original SFT initialization in the same rollout engine. All rows use the same development mask. TP and TN use the corresponding numbers of positive and negative labels. Invalid answers count as errors.

| Panel | Policy | Update | Questions | Invalid | TP | TN | Pos F1 % | Neg Spec % | Acc % |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SkinCon | q9_cvc_acl_v5 | 0 | 301 | 0 | 123/138 | 148/163 | 89.13 | 90.80 | 90.03 |
| SkinCon | q9_cvc_acl_v5 | 3 | 301 | 0 | 123/138 | 148/163 | 89.13 | 90.80 | 90.03 |
| SkinCon | q9_cvc_acl_v5 | 200 | 301 | 0 | 124/138 | 143/163 | 87.94 | 87.73 | 88.70 |
| SkinCon | q9_cvc_acl_v5 | 400 | 301 | 0 | 123/138 | 145/163 | 88.17 | 88.96 | 89.04 |
| SkinCon | q9_cvc_acl_v5 | 600 | 301 | 0 | 121/138 | 148/163 | 88.32 | 90.80 | 89.37 |
| SkinCon | q9_outcome_acl_v2 | 0 | 301 | 0 | 122/138 | 148/163 | 88.73 | 90.80 | 89.70 |
| SkinCon | q9_outcome_acl_v2 | 600 | 301 | 0 | 123/138 | 145/163 | 88.17 | 88.96 | 89.04 |
| SkinCon | q9_cvc_acl_v3 | 0 | 301 | 0 | 122/138 | 148/163 | 88.73 | 90.80 | 89.70 |
| SkinCon | q9_cvc_acl_v3 | 600 | 301 | 0 | 123/138 | 147/163 | 88.81 | 90.18 | 89.70 |
| SkinCon | q9_cvc_acl_v4 | 0 | 301 | 0 | 122/138 | 148/163 | 88.73 | 90.80 | 89.70 |
| SkinCon | q9_cvc_acl_v4 | 600 | 301 | 0 | 122/138 | 146/163 | 88.09 | 89.57 | 89.04 |
| SkinCon | q9_valor_acl_v2 | 0 | 301 | 0 | 123/138 | 148/163 | 89.13 | 90.80 | 90.03 |
| SkinCon | q9_valor_acl_v2 | 600 | 301 | 0 | 123/138 | 145/163 | 88.17 | 88.96 | 89.04 |
| SkinCon | q9_occlusion_acl_v2 | 0 | 301 | 0 | 122/138 | 148/163 | 88.73 | 90.80 | 89.70 |
| SkinCon | q9_occlusion_acl_v2 | 600 | 301 | 0 | 125/138 | 139/163 | 87.11 | 85.28 | 87.71 |
| Derm7pt | q9_cvc_acl_v5 | 0 | 1267 | 0 | 96/338 | 904/929 | 41.83 | 97.31 | 78.93 |
| Derm7pt | q9_cvc_acl_v5 | 3 | 1267 | 0 | 101/338 | 899/929 | 43.07 | 96.77 | 78.93 |
| Derm7pt | q9_cvc_acl_v5 | 200 | 1267 | 0 | 144/338 | 878/929 | 54.03 | 94.51 | 80.66 |
| Derm7pt | q9_cvc_acl_v5 | 400 | 1267 | 0 | 144/338 | 880/929 | 54.24 | 94.73 | 80.82 |
| Derm7pt | q9_cvc_acl_v5 | 600 | 1267 | 0 | 148/338 | 877/929 | 55.02 | 94.40 | 80.90 |
| Derm7pt | q9_outcome_acl_v2 | 0 | 1267 | 0 | 93/338 | 901/929 | 40.52 | 96.99 | 78.45 |
| Derm7pt | q9_outcome_acl_v2 | 600 | 1267 | 0 | 210/338 | 833/929 | 65.22 | 89.67 | 82.32 |
| Derm7pt | q9_cvc_acl_v3 | 0 | 1267 | 0 | 97/338 | 901/929 | 41.90 | 96.99 | 78.77 |
| Derm7pt | q9_cvc_acl_v3 | 600 | 1267 | 0 | 167/338 | 862/929 | 58.39 | 92.79 | 81.22 |
| Derm7pt | q9_cvc_acl_v4 | 0 | 1267 | 0 | 95/338 | 903/929 | 41.39 | 97.20 | 78.77 |
| Derm7pt | q9_cvc_acl_v4 | 600 | 1267 | 0 | 171/338 | 865/929 | 59.69 | 93.11 | 81.77 |
| Derm7pt | q9_valor_acl_v2 | 0 | 1267 | 0 | 94/338 | 902/929 | 40.96 | 97.09 | 78.61 |
| Derm7pt | q9_valor_acl_v2 | 600 | 1267 | 0 | 205/338 | 834/929 | 64.26 | 89.77 | 82.00 |
| Derm7pt | q9_occlusion_acl_v2 | 0 | 1267 | 0 | 92/338 | 903/929 | 40.35 | 97.20 | 78.53 |
| Derm7pt | q9_occlusion_acl_v2 | 600 | 1267 | 0 | 245/338 | 759/929 | 65.07 | 81.70 | 79.24 |

Terminal q9_cvc_acl_v5 minus each reference, in percentage points. Initial means this run's pre-training decisions. All other comparisons use update 600 on both sides. We paired 10,000 bootstrap samples with seed 2027 at the level of 301 SkinCon cases and 181 Derm7pt checklists. Each checklist contains seven decisions that stay together. The 95% percentile intervals quantify resampling of these development cases only. Training and decoding variability, repeated use of development data and multiple comparisons are outside these intervals.

| Panel | Reference | Pos F1 change | Neg Spec change | Acc change |
| --- | --- | ---: | ---: | ---: |
| SkinCon | initial | -0.81 [-2.89, +1.17] | +0.00 [-2.47, +2.45] | -0.66 [-2.66, +1.00] |
| SkinCon | q9_outcome_acl_v2 | +0.15 [-1.41, +1.70] | +1.84 [+0.00, +4.17] | +0.33 [-1.00, +1.66] |
| SkinCon | q9_cvc_acl_v3 | -0.49 [-2.36, +1.27] | +0.61 [-1.94, +3.38] | -0.33 [-1.99, +1.33] |
| SkinCon | q9_cvc_acl_v4 | +0.23 [-0.92, +1.47] | +1.23 [+0.00, +3.16] | +0.33 [-0.66, +1.66] |
| SkinCon | q9_valor_acl_v2 | +0.15 [-1.65, +1.92] | +1.84 [-0.63, +4.68] | +0.33 [-1.33, +1.99] |
| SkinCon | q9_occlusion_acl_v2 | +1.21 [-1.23, +3.65] | +5.52 [+2.37, +9.27] | +1.66 [-0.66, +3.99] |
| Derm7pt | initial | +13.19 [+8.64, +18.08] | -2.91 [-4.27, -1.67] | +1.97 [+0.47, +3.55] |
| Derm7pt | q9_outcome_acl_v2 | -10.20 [-14.88, -5.99] | +4.74 [+3.28, +6.33] | -1.42 [-3.24, +0.39] |
| Derm7pt | q9_cvc_acl_v3 | -3.37 [-5.81, -1.03] | +1.61 [+0.82, +2.49] | -0.32 [-1.26, +0.63] |
| Derm7pt | q9_cvc_acl_v4 | -4.67 [-7.39, -2.18] | +1.29 [+0.45, +2.22] | -0.87 [-1.89, +0.16] |
| Derm7pt | q9_valor_acl_v2 | -9.24 [-13.74, -5.23] | +4.63 [+3.19, +6.23] | -1.10 [-2.76, +0.55] |
| Derm7pt | q9_occlusion_acl_v2 | -10.05 [-15.49, -5.17] | +12.70 [+10.40, +15.12] | +1.66 [-0.71, +3.95] |

### Agreement before and after the updates

Step 0 differences count disagreements on the same questions despite matched SFT, encoded prompts and greedy decoding. They describe different runs and do not identify a cause. The last four columns concern the two terminal policies. A gain is an incorrect answer from the reference that the new policy answers correctly. Two distinct incorrect answers count as a switch only.

| Panel | Reference | Step 0 differences | Step 600 differences | Gains | Losses | Both wrong |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| SkinCon | q9_outcome_acl_v2 | 1 | 5 | 3 | 2 | 0 |
| SkinCon | q9_cvc_acl_v3 | 1 | 7 | 3 | 4 | 0 |
| SkinCon | q9_cvc_acl_v4 | 1 | 3 | 2 | 1 | 0 |
| SkinCon | q9_valor_acl_v2 | 0 | 7 | 4 | 3 | 0 |
| SkinCon | q9_occlusion_acl_v2 | 1 | 13 | 9 | 4 | 0 |
| Derm7pt | q9_outcome_acl_v2 | 8 | 110 | 46 | 64 | 0 |
| Derm7pt | q9_cvc_acl_v3 | 8 | 40 | 18 | 22 | 0 |
| Derm7pt | q9_cvc_acl_v4 | 4 | 37 | 13 | 24 | 0 |
| Derm7pt | q9_valor_acl_v2 | 6 | 104 | 45 | 59 | 0 |
| Derm7pt | q9_occlusion_acl_v2 | 5 | 215 | 118 | 97 | 0 |

Development replay SHA-256 887be74a12669e498d8a02583f4c6e0efedfe58453b279ebc29ac32e0c1ec742. The local aggregate retains the score and decision digest for every scheduled update in every arm.

### Matched training evidence against q9_cvc_acl_v4

In 3,968 diagnosis responses on training cases with a single positive criterion, supported mentions changed from 227 to 249. Across all 32,936 occurrences of positive criteria, the number with no aligned claim changed from 23,100 to 23,127, and explicit contradictions from 3,776 to 3,598. Supported first mentions receiving positive credit changed from 3,745 to 4,678. The [original training analysis](TASK-007_training_mentions.md) fixes the denominators and describes the supervised examples.

### The same annotated findings across policies

Each free diagnosis permits a check against seven known binary findings. A row counts criterion occurrences in the generated training responses. Supported and contradicted require a single consistent sign for that concept. Missing means the training receipt contains no aligned claim for this criterion. Conflicting means both signs occur. The four categories partition the denominator. The final two columns count first mentions receiving positive credit within the supported and contradicted groups. Repeats receive no extra count.

| Policy | Gold | Criteria | Total | Supported | Contradicted | Missing | Conflicting | Supported and rewarded | Contradicted and rewarded |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v4 | positive | All seven | 32936 | 6058 | 3776 | 23100 | 2 | 3745 | 358 |
| q9_cvc_acl_v4 | positive | Listed in example | 13960 | 2833 | 1495 | 9630 | 2 | 1787 | 78 |
| q9_cvc_acl_v4 | positive | Other four | 18976 | 3225 | 2281 | 13470 | 0 | 1958 | 280 |
| q9_cvc_acl_v4 | negative | All seven | 101464 | 46861 | 789 | 53814 | 0 | 38951 | 90 |
| q9_cvc_acl_v4 | negative | Listed in example | 43640 | 20977 | 358 | 22305 | 0 | 17923 | 57 |
| q9_cvc_acl_v4 | negative | Other four | 57824 | 25884 | 431 | 31509 | 0 | 21028 | 33 |
| q9_cvc_acl_v5 | positive | All seven | 32936 | 6209 | 3598 | 23127 | 2 | 4678 | 204 |
| q9_cvc_acl_v5 | positive | Listed in example | 13960 | 2866 | 1455 | 9637 | 2 | 2062 | 74 |
| q9_cvc_acl_v5 | positive | Other four | 18976 | 3343 | 2143 | 13490 | 0 | 2616 | 130 |
| q9_cvc_acl_v5 | negative | All seven | 101464 | 46870 | 808 | 53786 | 0 | 37967 | 198 |
| q9_cvc_acl_v5 | negative | Listed in example | 43640 | 21030 | 360 | 22250 | 0 | 17651 | 120 |
| q9_cvc_acl_v5 | negative | Other four | 57824 | 25840 | 448 | 31536 | 0 | 20316 | 78 |

The supervised diagnosis target cites three findings. The other four also have direct checklist supervision. Missing a finding in a free diagnosis need not be an error. The count describes evidence selection, conditional on successful alignment, and cannot be equated to what was present in the original prose. The aggregate receipt contains no generated prose.

### Diagnosis responses with a positive finding

| Policy | Three aligned / 19,200 | Positive available | Hit | Correct when available | Correct and hit | Only negative claims when available |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v4 | 19196 | 13072 | 4730 | 10917 | 4151 | 7815 |
| q9_cvc_acl_v5 | 19194 | 13072 | 4773 | 11079 | 4231 | 7765 |

A hit means at least one uncontradicted positive claim agrees with an available positive criterion. Other claims may be wrong. Correct refers to the final answer. Only negative requires at least one aligned claim. This training breakdown and the stricter clinical Joint endpoint use different conditions.

| Policy | Positive labels per case | Hits when example listed a positive | Hits when example listed none |
| --- | ---: | ---: | ---: |
| q9_cvc_acl_v4 | 1 | 108/1,688 (6.40%) | 119/2,280 (5.22%) |
| q9_cvc_acl_v4 | 2 | 504/2,528 (19.94%) | 128/896 (14.29%) |
| q9_cvc_acl_v4 | 3 | 1,069/2,104 (50.81%) | 147/240 (61.25%) |
| q9_cvc_acl_v4 | 4 | 1,384/2,032 (68.11%) | 54/56 (96.43%) |
| q9_cvc_acl_v4 | 5 | 729/752 (96.94%) | — |
| q9_cvc_acl_v4 | 6 | 488/496 (98.39%) | — |
| q9_cvc_acl_v5 | 1 | 117/1,688 (6.93%) | 132/2,280 (5.79%) |
| q9_cvc_acl_v5 | 2 | 523/2,528 (20.69%) | 131/896 (14.62%) |
| q9_cvc_acl_v5 | 3 | 1,051/2,104 (49.95%) | 146/240 (60.83%) |
| q9_cvc_acl_v5 | 4 | 1,402/2,032 (69.00%) | 51/56 (91.07%) |
| q9_cvc_acl_v5 | 5 | 729/752 (96.94%) | — |
| q9_cvc_acl_v5 | 6 | 491/496 (98.99%) | — |

We stratified by the number of positive labels because examples with more available positives can cite them more often. These are repeated training samples and are unsuitable for independent case inference. No claim about the causal effect of a supervised example follows from these counts.

### Nonoverlapping training windows

| Policy | Updates | Positive labels | Supported | Contradicted | Missing | Conflicting | Supported and rewarded | Responses with hit when available |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v4 | 1-200 | 11096 | 2131 | 1505 | 7458 | 2 | 1293 | 1,644/4,384 (37.50%) |
| q9_cvc_acl_v4 | 201-400 | 10992 | 2002 | 1157 | 7833 | 0 | 1244 | 1,568/4,368 (35.90%) |
| q9_cvc_acl_v4 | 401-600 | 10848 | 1925 | 1114 | 7809 | 0 | 1208 | 1,518/4,320 (35.14%) |
| q9_cvc_acl_v5 | 1-200 | 11096 | 2201 | 1414 | 7479 | 2 | 1650 | 1,679/4,384 (38.30%) |
| q9_cvc_acl_v5 | 201-400 | 10992 | 1990 | 1163 | 7839 | 0 | 1502 | 1,543/4,368 (35.33%) |
| q9_cvc_acl_v5 | 401-600 | 10848 | 2018 | 1021 | 7809 | 0 | 1526 | 1,551/4,320 (35.90%) |

### Positive findings by question type

| Policy | Format | Positive labels | Supported | Contradicted | Missing | Conflicting | Rewarded among supported |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v4 | diagnosis | 32936 | 6058 | 3776 | 23100 | 2 | 3,745/6,058 (61.82%) |
| q9_cvc_acl_v4 | checklist | 4632 | 2805 | 1826 | 1 | 0 | 1,684/2,805 (60.04%) |
| q9_cvc_acl_v4 | skin | 9496 | 9195 | 301 | 0 | 0 | 8,906/9,195 (96.86%) |
| q9_cvc_acl_v4 | xray | 1336 | 1287 | 49 | 0 | 0 | 597/1,287 (46.39%) |
| q9_cvc_acl_v5 | diagnosis | 32936 | 6209 | 3598 | 23127 | 2 | 4,678/6,209 (75.34%) |
| q9_cvc_acl_v5 | checklist | 4632 | 2784 | 1847 | 1 | 0 | 2,100/2,784 (75.43%) |
| q9_cvc_acl_v5 | skin | 9496 | 9205 | 291 | 0 | 0 | 7,044/9,205 (76.52%) |
| q9_cvc_acl_v5 | xray | 1336 | 1289 | 47 | 0 | 0 | 591/1,289 (45.85%) |

The three direct formats consider the queried finding only. The diagnosis format considers all seven. The last column conditions on an aligned, uncontradicted, truthful mention.

### Direct training answers

| Policy | Format | Responses | TP | TN | Pos F1 % | Neg Spec % | Acc % |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v4 | checklist | 19200 | 2805/4632 | 14094/14568 | 70.91 | 96.75 | 88.02 |
| q9_cvc_acl_v4 | skin | 28800 | 9195/9496 | 18584/19304 | 94.74 | 96.27 | 96.45 |
| q9_cvc_acl_v4 | xray | 9600 | 1287/1336 | 8228/8264 | 96.80 | 99.56 | 99.11 |
| q9_cvc_acl_v5 | checklist | 19200 | 2784/4632 | 14119/14568 | 70.79 | 96.92 | 88.04 |
| q9_cvc_acl_v5 | skin | 28800 | 9205/9496 | 18524/19304 | 94.50 | 95.96 | 96.28 |
| q9_cvc_acl_v5 | xray | 9600 | 1289/1336 | 8230/8264 | 96.95 | 99.59 | 99.16 |

The saved exact-answer bit and the binary gold determine TP and TN. Every non-match counts as an error. The receipts cannot separate an invalid answer from a wrong label. A final answer and its observation can disagree. The policies change during training and have been exposed to the cases. These percentages cannot estimate held-out performance.

| Local training aggregate | SHA-256 |
| --- | ---: |
| q9_cvc_acl_v4 | ccd77d231c7b889ed4ca7d8615058de0f01ae0841236d92a1d84399026192b73 |
| q9_cvc_acl_v5 | 9f38ded8a410f0aca20f0ae9ae9b88f526936f066e99ea15c021c98e4a54b7fd |

## Audit mg4_cvc_acl_v5 training through step 200 · 2026-12-17T22:58:14Z

Across 51,200 training responses all 189 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.2064 and +0.2340, a gap of 0.0276. At step 200 the pooled paid view met the historical balance and error checks. The original training-only eligibility decision remains fixed.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 24395 | +0.20639 | 1343 | -0.43052 | 277 | 20.625 | 35169 |
| paid | absent | 27824 | +0.23402 | 3309 | -0.34201 | 498 | 15.050 | 427 |
| first | present | 24368 | +0.20717 | 1341 | -0.43042 | 277 | 20.656 | 35138 |
| first | absent | 27707 | +0.23712 | 3297 | -0.34143 | 498 | 15.105 | 427 |
| process | present | 24395 | +0.08395 | 1343 | -0.17987 | 277 | 20.625 | 35169 |
| process | absent | 27824 | +0.16291 | 3309 | -0.18199 | 498 | 15.050 | 427 |

The stream contained 92,467 observations and 92,467 aligned scores. 189 responses repeated at least one receipt concept. 4 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check True. Receipt digest 7a31aba6932819ab30cbb29ab6cc08edcdb46b51e8fb96d5d6ee8bd09f5ca95a. Training prefix digest 61403a55eaa61e2ce2b365314f4f3a26029369772e07f057ce2c26ccc0cfd1ac. Local aggregate digest f21015860b1d8a261035219fd8993b06ad6d6e3fc3e31d0f58cb6338d132b10d.

This is an early training diagnostic. The predefined final checkpoint and clinical evaluation schedule are unchanged.

### Signed reward and process credit by training format

| Stream | Format | Claims | Labelled | Repeats | True + | True − | Rewarded false + | Rewarded false − | Reward true + | Reward true − | Process true + | Process true − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| v5 global | diagnosis | 19200 | 18705 | 134 | 1374 | 14502 | 132/732 (18.03%) | 394/2097 (18.79%) | +0.11367 | +0.22059 | +0.02793 | +0.07644 |
| v5 global | checklist | 6400 | 6396 | 0 | 729 | 4422 | 36/289 (12.46%) | 80/956 (8.37%) | +0.19450 | -0.02332 | +0.19109 | -0.00589 |
| v5 SkinCon | skin | 9603 | 9600 | 0 | 2907 | 6175 | 109/303 (35.97%) | 24/215 (11.16%) | +0.41612 | +0.37455 | +0.42571 | +0.37951 |
| v5 global | risk | 20440 | 6290 | 17 | 6290 | 0 | — | — | +0.09344 | — | -0.00611 | — |
| v5 global | choice | 20746 | 8382 | 24 | 8382 | 0 | — | — | +0.17202 | — | +0.02754 | — |
| v5 global | disease | 12871 | 4302 | 14 | 4302 | 0 | — | — | +0.31270 | — | +0.06746 | — |
| v5 IU-Xray | xray | 3207 | 3196 | 0 | 411 | 2725 | 0/19 (0.00%) | 0/41 (0.00%) | +0.37074 | +0.40462 | +0.36494 | +0.40615 |

### Training drift under the strict bounds

| Source | View | Responses | Labelled | Gap | Rewarded false + | Rewarded false − | Failed | Missing |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | first | 12800 | 24967 | +0.02511 | 168/1019 (16.49%) | 474/3041 (15.59%) | present_true, absent_true | — |
| Derm7pt | paid | 12800 | 25101 | +0.02190 | 168/1021 (16.45%) | 474/3053 (15.53%) | present_true, absent_true | — |
| SkinCon | first | 9600 | 9600 | +0.04157 | 109/303 (35.97%) | 24/215 (11.16%) | present_error | — |
| SkinCon | paid | 9600 | 9600 | +0.04157 | 109/303 (35.97%) | 24/215 (11.16%) | present_error | — |
| IU-Xray | first | 3200 | 3196 | +0.03388 | 0/19 (0.00%) | 0/41 (0.00%) | — | — |
| IU-Xray | paid | 3200 | 3196 | +0.03388 | 0/19 (0.00%) | 0/41 (0.00%) | — | — |
| Derm1M | first | 25600 | 18950 | — | — | — | present_true | balanced, present_false, present_error, absent_true, absent_false, absent_error |
| Derm1M | paid | 25600 | 18974 | — | — | — | present_true | balanced, present_false, present_error, absent_true, absent_false, absent_error |
| all | first | 51200 | 56713 | +0.02995 | 277/1341 (20.66%) | 498/3297 (15.10%) | — | — |
| all | paid | 51200 | 56871 | +0.02763 | 277/1343 (20.63%) | 498/3309 (15.05%) | — | — |

In this table the correct mean must exceed 0.20, unlike the earlier pooled check that required it to exceed zero. The balance gap must be at most 0.05, both contradicted means below −0.15 and both rewarded-error shares below 25%. Missing conditions are left unassessed. The pooled row describes the actual combination of routes. Live receipts retain the paid penalty on repeats, so only paid and first occurrences can be checked here. The pre-penalty condition was checked on the original v3 training archive. These diagnostics never select parameters.

The run replayed 8 verifier partitions. The sum of maximum absolute score differences was 0. The maximum absolute reference gap was 0. Peak policy allocation was 33.62 GiB.

## Audit mg4_cvc_acl_v5 training through step 400 · 2026-12-17T23:29:27Z

Across 102,400 training responses all 255 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.2573 and +0.2574, a gap of 0.0001. At step 400 the pooled paid view met the historical balance and error checks. The original training-only eligibility decision remains fixed.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 48586 | +0.25728 | 2797 | -0.44286 | 521 | 18.627 | 72606 |
| paid | absent | 55081 | +0.25736 | 5946 | -0.30037 | 1106 | 18.601 | 866 |
| first | present | 48545 | +0.25792 | 2793 | -0.44277 | 521 | 18.654 | 72565 |
| first | absent | 54928 | +0.25947 | 5930 | -0.29983 | 1106 | 18.651 | 866 |
| process | present | 48586 | +0.11777 | 2797 | -0.21611 | 521 | 18.627 | 72606 |
| process | absent | 55081 | +0.17403 | 5946 | -0.16002 | 1106 | 18.601 | 866 |

The stream contained 185,882 observations and 185,882 aligned scores. 255 responses repeated at least one receipt concept. 5 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check True. Receipt digest 3b0a2f41535afc2cd45e5a4d0ddfb7d39b72e0bcb1f9210865797353d1c86814. Training prefix digest c9d518aa713ff9ffde9200cff2a27181a2608532ccebe91d7d734c82ecc70e6f. Local aggregate digest 7ed2e17a588b10d359a91d872f4cf084a64788a6100c915c997ae375b91fc66f.

This is an early training diagnostic. The predefined final checkpoint and clinical evaluation schedule are unchanged.

### Signed reward and process credit by training format

| Stream | Format | Claims | Labelled | Repeats | True + | True − | Rewarded false + | Rewarded false − | Reward true + | Reward true − | Process true + | Process true − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| v5 global | diagnosis | 38400 | 37373 | 176 | 3663 | 28361 | 286/1574 (18.17%) | 835/3775 (22.12%) | +0.04863 | +0.26037 | +0.00949 | +0.09325 |
| v5 global | checklist | 12800 | 12796 | 0 | 1433 | 9040 | 60/599 (10.02%) | 183/1724 (10.61%) | +0.00010 | -0.00558 | +0.02507 | +0.00549 |
| v5 SkinCon | skin | 19208 | 19204 | 0 | 5983 | 12259 | 175/597 (29.31%) | 72/365 (19.73%) | +0.42327 | +0.38049 | +0.43664 | +0.38421 |
| v5 global | risk | 41508 | 12063 | 29 | 12063 | 0 | — | — | +0.19286 | — | +0.04793 | — |
| v5 global | choice | 41816 | 16283 | 30 | 16283 | 0 | — | — | +0.24092 | — | +0.06772 | — |
| v5 global | disease | 25743 | 8295 | 20 | 8295 | 0 | — | — | +0.38627 | — | +0.12353 | — |
| v5 IU-Xray | xray | 6407 | 6396 | 0 | 866 | 5421 | 0/27 (0.00%) | 16/82 (19.51%) | +0.38808 | +0.40163 | +0.38521 | +0.40240 |

### Training drift under the strict bounds

| Source | View | Responses | Labelled | Gap | Rewarded false + | Rewarded false − | Failed | Missing |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | first | 25600 | 49993 | +0.16365 | 346/2169 (15.95%) | 1018/5483 (18.57%) | balanced, present_true, absent_true | — |
| Derm7pt | paid | 25600 | 50169 | +0.16111 | 346/2173 (15.92%) | 1018/5499 (18.51%) | balanced, present_true, absent_true | — |
| SkinCon | first | 19200 | 19204 | +0.04278 | 175/597 (29.31%) | 72/365 (19.73%) | present_error | — |
| SkinCon | paid | 19200 | 19204 | +0.04278 | 175/597 (29.31%) | 72/365 (19.73%) | present_error | — |
| IU-Xray | first | 6400 | 6396 | +0.01355 | 0/27 (0.00%) | 16/82 (19.51%) | — | — |
| IU-Xray | paid | 6400 | 6396 | +0.01355 | 0/27 (0.00%) | 16/82 (19.51%) | — | — |
| Derm1M | first | 51200 | 36603 | — | — | — | — | balanced, present_false, present_error, absent_true, absent_false, absent_error |
| Derm1M | paid | 51200 | 36641 | — | — | — | — | balanced, present_false, present_error, absent_true, absent_false, absent_error |
| all | first | 102400 | 112196 | +0.00155 | 521/2793 (18.65%) | 1106/5930 (18.65%) | — | — |
| all | paid | 102400 | 112410 | +0.00008 | 521/2797 (18.63%) | 1106/5946 (18.60%) | — | — |

In this table the correct mean must exceed 0.20, unlike the earlier pooled check that required it to exceed zero. The balance gap must be at most 0.05, both contradicted means below −0.15 and both rewarded-error shares below 25%. Missing conditions are left unassessed. The pooled row describes the actual combination of routes. Live receipts retain the paid penalty on repeats, so only paid and first occurrences can be checked here. The pre-penalty condition was checked on the original v3 training archive. These diagnostics never select parameters.

The run replayed 8 verifier partitions. The sum of maximum absolute score differences was 0. The maximum absolute reference gap was 0. Peak policy allocation was 33.62 GiB.
