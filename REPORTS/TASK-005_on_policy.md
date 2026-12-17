# TASK-005 · Audit q9_cvc_acl_v4 training through step 32

## Audit q9_cvc_acl_v4 training through step 32 · 2026-12-17T04:25:50Z

Across 8,192 training responses all 2 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.2153 and +0.3428, a gap of 0.1275. These on-policy responses did not meet all three original training checks at step 32. The training-fold v3 fit remains frozen.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 4489 | +0.21528 | 259 | -0.54895 | 41 | 15.830 | 3842 |
| paid | absent | 4113 | +0.34279 | 549 | -0.31562 | 41 | 7.468 | 7 |
| first | present | 4488 | +0.21544 | 259 | -0.54895 | 41 | 15.830 | 3842 |
| first | absent | 4113 | +0.34279 | 548 | -0.31529 | 41 | 7.482 | 7 |
| process | present | 4489 | +0.10707 | 259 | -0.21563 | 41 | 15.830 | 3842 |
| process | absent | 4113 | +0.27063 | 549 | -0.14063 | 41 | 7.468 | 7 |

The stream contained 13,259 observations and 13,259 aligned scores. 2 responses repeated at least one receipt concept. 2 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check False. Receipt digest e227ec5f46b5027c6932eaa7fb47abf153eb9e4c76d67338ec09a7e1bcee36c6. Training prefix digest 06539af21ec2e7704dfb346f19bf5f1c4cc37dc3b9ea8a50cc4eaad9c8859bab. Local aggregate digest a4fbd74945957af0909a42b79ac89074bf8a203674161cbb06e45232b7f54256.

This is an early training diagnostic. The predefined final checkpoint and clinical evaluation schedule are unchanged.
