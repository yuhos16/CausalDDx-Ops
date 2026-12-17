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

## Audit q9_cvc_acl_v4 training through step 200 · 2026-12-17T04:55:16Z

Across 51,200 training responses all 17 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.3280 and +0.4096, a gap of 0.0815. These on-policy responses did not meet all three original training checks at step 200. The training-fold v3 fit remains frozen.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 25683 | +0.32802 | 883 | -0.41216 | 165 | 18.686 | 28873 |
| paid | absent | 28566 | +0.40955 | 2335 | -0.24284 | 249 | 10.664 | 33 |
| first | present | 25676 | +0.32825 | 883 | -0.41216 | 165 | 18.686 | 28868 |
| first | absent | 28563 | +0.40965 | 2333 | -0.24262 | 249 | 10.673 | 33 |
| process | present | 25683 | +0.18049 | 883 | -0.17737 | 165 | 18.686 | 28873 |
| process | absent | 28566 | +0.31306 | 2335 | -0.12092 | 249 | 10.664 | 33 |

The stream contained 86,373 observations and 86,373 aligned scores. 17 responses repeated at least one receipt concept. 2 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check False. Receipt digest b0c1a14bb3c61c922dcc690800937b032908de9c80d4fb07ad8b24a71920b420. Training prefix digest cb5330d164c42a3de0bfa478b4e94fae133b3695c78206f03547a4399d0756e7. Local aggregate digest a41fbb417f8934a42178d02b833bb9df61f075c0cd29d3ab6094335fa18e2516.

This is an early training diagnostic. The predefined final checkpoint and clinical evaluation schedule are unchanged.
