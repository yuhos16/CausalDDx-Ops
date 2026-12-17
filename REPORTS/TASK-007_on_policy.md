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
