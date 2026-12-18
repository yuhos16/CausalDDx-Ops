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
