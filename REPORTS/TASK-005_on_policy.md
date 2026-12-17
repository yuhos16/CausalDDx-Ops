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

## Audit q9_cvc_acl_v4 training through step 400 · 2026-12-17T05:25:20Z

Across 102,400 training responses all 46 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.3960 and +0.4218, a gap of 0.0258. These on-policy responses did not meet all three original training checks at step 400. The training-fold v3 fit remains frozen.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 49969 | +0.39596 | 1540 | -0.30412 | 388 | 25.195 | 63720 |
| paid | absent | 57925 | +0.42176 | 4224 | -0.21970 | 431 | 10.204 | 54 |
| first | present | 49949 | +0.39632 | 1540 | -0.30412 | 388 | 25.195 | 63702 |
| first | absent | 57920 | +0.42184 | 4221 | -0.21950 | 431 | 10.211 | 54 |
| process | present | 49969 | +0.23184 | 1540 | -0.11415 | 388 | 25.195 | 63720 |
| process | absent | 57925 | +0.32095 | 4224 | -0.11769 | 431 | 10.204 | 54 |

The stream contained 177,432 observations and 177,432 aligned scores. 46 responses repeated at least one receipt concept. 2 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check False. Receipt digest 789dfe482c4e1d05818f8e9af3090218f08a3cb3609bd90c79821e5c33402db3. Training prefix digest 6683fb76172fdc0520f33f15910a3b9c61c672245e9e07d8dc993288be809ab8. Local aggregate digest 20e8c4d552033d235635a504e0b7e88bd24bc77417f651100a027b6f8106376b.

This is an early training diagnostic. The predefined final checkpoint and clinical evaluation schedule are unchanged.

## Audit q9_cvc_acl_v4 training through step 600 · 2026-12-17T05:54:25Z

Across 153,600 training responses all 65 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.4372 and +0.4258, a gap of 0.0114. These on-policy responses did not meet all three original training checks at step 600. The training-fold v3 fit remains frozen.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 72453 | +0.43717 | 2019 | -0.25946 | 565 | 27.984 | 97587 |
| paid | absent | 87775 | +0.42576 | 5956 | -0.21002 | 613 | 10.292 | 71 |
| first | present | 72424 | +0.43755 | 2019 | -0.25946 | 565 | 27.984 | 97562 |
| first | absent | 87767 | +0.42585 | 5953 | -0.20988 | 613 | 10.297 | 71 |
| process | present | 72453 | +0.26629 | 2019 | -0.09530 | 565 | 27.984 | 97587 |
| process | absent | 87775 | +0.32428 | 5956 | -0.11604 | 613 | 10.292 | 71 |

The stream contained 265,861 observations and 265,861 aligned scores. 65 responses repeated at least one receipt concept. 2 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check False. Receipt digest 89111ec58ed44cac5d50cb1bbbabbdbf615800cedffb7fb3c3ebb5c70bf01067. Training prefix digest 936ab7daf4b2d75e701814ccef835725ec3e93ee690dafe47d22daa850c4c836. Local aggregate digest 26c99634d7825ba989d48c6805def07f910a9e8f650a35f7c224ee4bc81c0fdc.

## Audit mg4_cvc_acl_v4 training through step 32 · 2026-12-17T06:17:09Z

Across 8,192 training responses all 12 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.1106 and +0.1885, a gap of 0.0780. These on-policy responses did not meet all three original training checks at step 32. The training-fold v3 fit remains frozen.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 4015 | +0.11055 | 429 | -0.57013 | 69 | 16.084 | 4948 |
| paid | absent | 4004 | +0.18851 | 633 | -0.54635 | 66 | 10.427 | 20 |
| first | present | 4012 | +0.11101 | 428 | -0.57030 | 69 | 16.121 | 4946 |
| first | absent | 4000 | +0.18919 | 631 | -0.54649 | 66 | 10.460 | 20 |
| process | present | 4015 | +0.05211 | 429 | -0.20207 | 69 | 16.084 | 4948 |
| process | absent | 4004 | +0.18501 | 633 | -0.23780 | 66 | 10.427 | 20 |

The stream contained 14,049 observations and 14,049 aligned scores. 12 responses repeated at least one receipt concept. 3 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check False. Receipt digest dfb9a9b6bd5e0f7b1febdfa5e0acea0cadd8b0b97f4372b9d26e496f7c953105. Training prefix digest fa6a06a8ea646d564ae560a492e532018986b1a1c3dc128a9777129069430bc5. Local aggregate digest 1dfa79599875d726980d697613c9f7d8648efd161a67befe531da75103184097.

This is an early training diagnostic. The predefined final checkpoint and clinical evaluation schedule are unchanged.

## Audit mg4_cvc_acl_v4 training through step 200 · 2026-12-17T06:46:01Z

Across 51,200 training responses all 60 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.2215 and +0.2854, a gap of 0.0639. These on-policy responses did not meet all three original training checks at step 200. The training-fold v3 fit remains frozen.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 24653 | +0.22149 | 1542 | -0.42581 | 318 | 20.623 | 34984 |
| paid | absent | 27027 | +0.28537 | 3114 | -0.47142 | 452 | 14.515 | 1025 |
| first | present | 24633 | +0.22208 | 1539 | -0.42567 | 318 | 20.663 | 34968 |
| first | absent | 27011 | +0.28584 | 3111 | -0.47139 | 452 | 14.529 | 1023 |
| process | present | 24653 | +0.10090 | 1542 | -0.18042 | 318 | 20.623 | 34984 |
| process | absent | 27027 | +0.20671 | 3114 | -0.25211 | 452 | 14.515 | 1025 |

The stream contained 92,345 observations and 92,345 aligned scores. 60 responses repeated at least one receipt concept. 3 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check False. Receipt digest f343897ce86bb3f7413473b05526ced3a860e74ad5235ea342fe09eecbff5912. Training prefix digest 96cb295f43c1c1f22f232709488aca3bd53c5efca25e403ebb6006069d09b660. Local aggregate digest 4c4010ae67d8c08dbe419d02f027191cd0f40b1e89b7562719fd3b2f06e00db1.

This is an early training diagnostic. The predefined final checkpoint and clinical evaluation schedule are unchanged.

## Audit mg4_cvc_acl_v4 training through step 400 · 2026-12-17T07:18:36Z

Across 102,400 training responses all 144 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.2711 and +0.3159, a gap of 0.0448. These on-policy responses met all three original training checks at step 400. The training-fold v3 fit remains frozen.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 48852 | +0.27109 | 3078 | -0.40378 | 618 | 20.078 | 73550 |
| paid | absent | 53135 | +0.31592 | 5321 | -0.41864 | 968 | 18.192 | 3048 |
| first | present | 48814 | +0.27169 | 3074 | -0.40366 | 618 | 20.104 | 73485 |
| first | absent | 53106 | +0.31637 | 5315 | -0.41855 | 968 | 18.213 | 3046 |
| process | present | 48852 | +0.13181 | 3078 | -0.19031 | 618 | 20.078 | 73550 |
| process | absent | 53135 | +0.22176 | 5321 | -0.22878 | 968 | 18.192 | 3048 |

The stream contained 186,984 observations and 186,984 aligned scores. 144 responses repeated at least one receipt concept. 3 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check True. Receipt digest 4e9606e20420bc9b3d47b154f385b26501dee341b709c9b25e542882b4b69cd9. Training prefix digest 5491a4b2dc497aaca515d063e5022d5cb2f68619e985d2b7a6e51cacd9cdaa4a. Local aggregate digest 0398948e19820b7afea8ad494ee3ebcbb9e8e0ac492ecb98e167c60e9421006e.

This is an early training diagnostic. The predefined final checkpoint and clinical evaluation schedule are unchanged.

## Audit mg4_cvc_acl_v4 training through step 600 · 2026-12-17T07:47:38Z

Across 153,600 training responses all 204 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.3004 and +0.3299, a gap of 0.0295. These on-policy responses met all three original training checks at step 600. The training-fold v3 fit remains frozen.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 71896 | +0.30042 | 4697 | -0.38777 | 1033 | 21.993 | 109542 |
| paid | absent | 79305 | +0.32992 | 7334 | -0.39945 | 1423 | 19.403 | 5145 |
| first | present | 71838 | +0.30106 | 4692 | -0.38765 | 1033 | 22.016 | 109448 |
| first | absent | 79266 | +0.33032 | 7328 | -0.39937 | 1423 | 19.419 | 5143 |
| process | present | 71896 | +0.15708 | 4697 | -0.18555 | 1033 | 21.993 | 109542 |
| process | absent | 79305 | +0.23030 | 7334 | -0.22745 | 1423 | 19.403 | 5145 |

The stream contained 277,919 observations and 277,919 aligned scores. 204 responses repeated at least one receipt concept. 3 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check True. Receipt digest bea678da18d8459c76e74637e0993464b2b690867ac6d21c4b20e9c13cee1fc9. Training prefix digest 5697d0200b603eb6e25fbc2ca735f8b128aefaf94df07ff6a82aec8b838ba09b. Local aggregate digest ae76ea6ba2645e4ac7b9123086f5157ccece1b29688699c60792d5c2fee6782a.

## Audit q9_cvc_acl_v4_s2028 training through step 200 · 2026-12-17T11:36:28Z

Across 51,200 training responses all 12 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.3316 and +0.4073, a gap of 0.0757. These on-policy responses did not meet all three original training checks at step 200. The training-fold v3 fit remains frozen.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 25794 | +0.33157 | 930 | -0.42159 | 173 | 18.602 | 29363 |
| paid | absent | 28344 | +0.40726 | 2403 | -0.23582 | 263 | 10.945 | 42 |
| first | present | 25791 | +0.33167 | 929 | -0.42150 | 173 | 18.622 | 29359 |
| first | absent | 28340 | +0.40738 | 2403 | -0.23582 | 263 | 10.945 | 42 |
| process | present | 25794 | +0.17902 | 930 | -0.17041 | 173 | 18.602 | 29363 |
| process | absent | 28344 | +0.31203 | 2403 | -0.11717 | 263 | 10.945 | 42 |

The stream contained 86,876 observations and 86,876 aligned scores. 12 responses repeated at least one receipt concept. 2 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check False. Receipt digest a32430da4137a8bc6d5a6509a01e0d788296c472db96e9b487e87f22b81b81d1. Training prefix digest 79b0f00be636abe1c5a6fd1d4e3e6877a91bb606f17c6f83a80e4060d23d97ba. Local aggregate digest 0843030543245e8bbbbaaa3db3a8f6953d6a106a781048f7e10d6aeb68ae6f37.

This is an early training diagnostic. The predefined final checkpoint and clinical evaluation schedule are unchanged.

## Audit q9_cvc_acl_v4_s2028 training through step 400 · 2026-12-17T12:05:25Z

Across 102,400 training responses all 47 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.3950 and +0.4200, a gap of 0.0250. These on-policy responses did not meet all three original training checks at step 400. The training-fold v3 fit remains frozen.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 50158 | +0.39503 | 1536 | -0.30343 | 401 | 26.107 | 65568 |
| paid | absent | 57701 | +0.42004 | 4354 | -0.21961 | 447 | 10.266 | 68 |
| first | present | 50142 | +0.39532 | 1535 | -0.30330 | 401 | 26.124 | 65542 |
| first | absent | 57697 | +0.42010 | 4354 | -0.21961 | 447 | 10.266 | 68 |
| process | present | 50158 | +0.22613 | 1536 | -0.10210 | 401 | 26.107 | 65568 |
| process | absent | 57701 | +0.31994 | 4354 | -0.11722 | 447 | 10.266 | 68 |

The stream contained 179,385 observations and 179,385 aligned scores. 46 responses repeated at least one receipt concept. 2 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check False. Receipt digest ad90f799843aa46d64fc10d8e837c160c800b002e7fab99cb9a5385c85d2432f. Training prefix digest 610070070c098c75781ee8dc305b2487b518a750b7bf2ecf4ed997f7cdfca723. Local aggregate digest 12e352bd37e6ed64691999092e685f3e3d40fb63e4af8b21ca4d59bf77414dee.

This is an early training diagnostic. The predefined final checkpoint and clinical evaluation schedule are unchanged.

## Audit q9_cvc_acl_v4_s2028 training through step 600 · 2026-12-17T12:34:10Z

Across 153,600 training responses all 70 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.4365 and +0.4252, a gap of 0.0113. These on-policy responses did not meet all three original training checks at step 600. The training-fold v3 fit remains frozen.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 72355 | +0.43651 | 2117 | -0.26786 | 599 | 28.295 | 98366 |
| paid | absent | 87411 | +0.42518 | 5904 | -0.20719 | 622 | 10.535 | 113 |
| first | present | 72325 | +0.43689 | 2116 | -0.26775 | 599 | 28.308 | 98332 |
| first | absent | 87406 | +0.42523 | 5904 | -0.20719 | 622 | 10.535 | 113 |
| process | present | 72355 | +0.26328 | 2117 | -0.09321 | 599 | 28.295 | 98366 |
| process | absent | 87411 | +0.32357 | 5904 | -0.11201 | 622 | 10.535 | 113 |

The stream contained 266,266 observations and 266,266 aligned scores. 69 responses repeated at least one receipt concept. 2 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check False. Receipt digest e8eb0f58f52fa90b36e66903f2d15adf1b6b37e4dc25d87753bc1ba3bad749e2. Training prefix digest 74aac9ebced01f17c5fda38c4116c50d06746873b76ef3e4bee7cec698ba9a16. Local aggregate digest 9b1baaf751a400cd6187e839e1a193d7052272889e6ad5ea46b5e538fed0b723.

## Audit q9_cvc_acl_v4_s2029 training through step 200 · 2026-12-17T14:59:16Z

Across 51,200 training responses all 22 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.3310 and +0.4108, a gap of 0.0798. These on-policy responses did not meet all three original training checks at step 200. The training-fold v3 fit remains frozen.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 25964 | +0.33097 | 879 | -0.39905 | 172 | 19.568 | 30854 |
| paid | absent | 28497 | +0.41078 | 2399 | -0.24073 | 261 | 10.880 | 35 |
| first | present | 25959 | +0.33113 | 879 | -0.39905 | 172 | 19.568 | 30845 |
| first | absent | 28489 | +0.41103 | 2399 | -0.24073 | 261 | 10.880 | 35 |
| process | present | 25964 | +0.17923 | 879 | -0.15142 | 172 | 19.568 | 30854 |
| process | absent | 28497 | +0.31269 | 2399 | -0.11645 | 261 | 10.880 | 35 |

The stream contained 88,628 observations and 88,628 aligned scores. 22 responses repeated at least one receipt concept. 1 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check False. Receipt digest dcf6e30467ce2507dc320c891192777b6dbe92148a614fab4a560027a620c452. Training prefix digest e4013a161b7982ea0433d43b7aa59c137ca99c416a474a779edf7244734b4373. Local aggregate digest 733e871bbe882a6e3bbceceb9db352a3c291688426e1fe89bae336e2f7e77150.

This is an early training diagnostic. The predefined final checkpoint and clinical evaluation schedule are unchanged.

## Audit q9_cvc_acl_v4_s2029 training through step 400 · 2026-12-17T15:26:07Z

Across 102,400 training responses all 57 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.3934 and +0.4225, a gap of 0.0291. These on-policy responses did not meet all three original training checks at step 400. The training-fold v3 fit remains frozen.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 50147 | +0.39343 | 1524 | -0.28800 | 410 | 26.903 | 65523 |
| paid | absent | 57791 | +0.42255 | 4282 | -0.22192 | 449 | 10.486 | 88 |
| first | present | 50125 | +0.39383 | 1524 | -0.28800 | 410 | 26.903 | 65497 |
| first | absent | 57782 | +0.42269 | 4282 | -0.22192 | 449 | 10.486 | 88 |
| process | present | 50147 | +0.22583 | 1524 | -0.09499 | 410 | 26.903 | 65523 |
| process | absent | 57791 | +0.32020 | 4282 | -0.11622 | 449 | 10.486 | 88 |

The stream contained 179,355 observations and 179,355 aligned scores. 57 responses repeated at least one receipt concept. 1 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check False. Receipt digest 47a2ff1c2fdb592d7e617eb48e366d56421993c0cd3340834883900273e85bf9. Training prefix digest af8251ab622562d9018683ebaff7b76be75319a9dcd667aa277fbcfd279ca04d. Local aggregate digest 1adb0c8ae81b489596d20288aa3ba29355181db79b731d840b413eacc1830c09.

This is an early training diagnostic. The predefined final checkpoint and clinical evaluation schedule are unchanged.

## Audit q9_cvc_acl_v4_s2029 training through step 600 · 2026-12-17T15:55:25Z

Across 153,600 training responses all 95 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.4349 and +0.4279, a gap of 0.0070. These on-policy responses did not meet all three original training checks at step 600. The training-fold v3 fit remains frozen.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 71695 | +0.43488 | 2156 | -0.27419 | 612 | 28.386 | 95945 |
| paid | absent | 87449 | +0.42790 | 5821 | -0.20950 | 629 | 10.806 | 122 |
| first | present | 71649 | +0.43548 | 2156 | -0.27419 | 612 | 28.386 | 95905 |
| first | absent | 87440 | +0.42799 | 5821 | -0.20950 | 629 | 10.806 | 122 |
| process | present | 71695 | +0.26443 | 2156 | -0.09381 | 612 | 28.386 | 95945 |
| process | absent | 87449 | +0.32456 | 5821 | -0.11097 | 629 | 10.806 | 122 |

The stream contained 263,189 observations and 263,188 aligned scores. 95 responses repeated at least one receipt concept. 1 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check False. Receipt digest 4b5e3e5823248fc68c9f4ae22b828f33b79dccc95ef0269080694ac9fbe43fd0. Training prefix digest dcbe39a344eda2cbae49abe74ec191d09469918714ae9b5ecf59aee2f005ed4d. Local aggregate digest 7d441dd825f317e6556e492cb5d57687d26ef103c7bd90fcd74bf424240e2f68.

## Audit q9_cvc_nogate_acl_v4 training through step 600 · 2026-12-17T17:49:40Z

Across 153,600 training responses all 52 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.4004 and +0.4293, a gap of 0.0289. These on-policy responses met all three original training checks at step 600. The training-fold v3 fit remains frozen.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 73013 | +0.40036 | 2315 | -0.33181 | 565 | 24.406 | 79708 |
| paid | absent | 87027 | +0.42928 | 5170 | -0.20832 | 598 | 11.567 | 111 |
| first | present | 73002 | +0.40050 | 2315 | -0.33181 | 565 | 24.406 | 79688 |
| first | absent | 87010 | +0.42946 | 5166 | -0.20810 | 598 | 11.576 | 111 |
| process | present | 73013 | +0.25802 | 2315 | -0.13163 | 565 | 24.406 | 79708 |
| process | absent | 87027 | +0.32463 | 5170 | -0.10597 | 598 | 11.567 | 111 |

The stream contained 247,345 observations and 247,344 aligned scores. 52 responses repeated at least one receipt concept. 3 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check True. Receipt digest 9971a341f6ec1be94d98d6b53f5bf7974d279c4182d89d8872fca5ba6fff3aa8. Training prefix digest e900d347581d7051d0c90cb098d8fcfb0f97e56bcfd97bd8a5556ca7f65a9b0f. Local aggregate digest 1673e9bdc89e5325169897596597b28e350d35b04c46b62f5ebf5f28ae27c55b.

## Audit q9_cvc_norisk_acl_v4 training through step 200 · 2026-12-17T19:02:34Z

Across 51,200 training responses all 19 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.3247 and +0.4105, a gap of 0.0858. These on-policy responses did not meet all three original training checks at step 200. The training-fold v3 fit remains frozen.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 26111 | +0.32474 | 913 | -0.42045 | 166 | 18.182 | 29877 |
| paid | absent | 28516 | +0.41050 | 2337 | -0.24196 | 269 | 11.510 | 37 |
| first | present | 26102 | +0.32503 | 913 | -0.42045 | 166 | 18.182 | 29873 |
| first | absent | 28511 | +0.41066 | 2336 | -0.24185 | 269 | 11.515 | 37 |
| process | present | 26111 | +0.17533 | 913 | -0.18360 | 166 | 18.182 | 29877 |
| process | absent | 28516 | +0.31354 | 2337 | -0.12083 | 269 | 11.510 | 37 |

The stream contained 87,791 observations and 87,791 aligned scores. 19 responses repeated at least one receipt concept. 2 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check False. Receipt digest 271ebfd9f58704859360fbcf31a935872320f2ca04b992e58221285f35b5a248. Training prefix digest f566d7e17821a1d38df089aec7ee90d99952cd8f6e78c6a45273d90e9134ff06. Local aggregate digest 587cef24483f494419434f7bee791e01ee07a7f8fa5757b326c93674de74874f.

This is an early training diagnostic. The predefined final checkpoint and clinical evaluation schedule are unchanged.

## Audit q9_cvc_norisk_acl_v4 training through step 400 · 2026-12-17T19:34:47Z

Across 102,400 training responses all 47 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.3916 and +0.4209, a gap of 0.0293. These on-policy responses met all three original training checks at step 400. The training-fold v3 fit remains frozen.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 50716 | +0.39161 | 1557 | -0.31011 | 383 | 24.599 | 66969 |
| paid | absent | 57883 | +0.42087 | 4226 | -0.21855 | 458 | 10.838 | 58 |
| first | present | 50696 | +0.39196 | 1557 | -0.31011 | 383 | 24.599 | 66951 |
| first | absent | 57876 | +0.42098 | 4224 | -0.21842 | 458 | 10.843 | 58 |
| process | present | 50716 | +0.22404 | 1557 | -0.11869 | 383 | 24.599 | 66969 |
| process | absent | 57883 | +0.31999 | 4226 | -0.11845 | 458 | 10.838 | 58 |

The stream contained 181,409 observations and 181,409 aligned scores. 47 responses repeated at least one receipt concept. 2 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check True. Receipt digest ceb92eaf08ff384c0ef587be418c0925656f260825c81af731fc48b8992651af. Training prefix digest 7ded036a2b5bbee756f352241fe19172f76bbf3a8dfad32381cd992a77f5e23b. Local aggregate digest bfd94652679251df7277ad45b1807bc32c5ef4238aabc9f6fee42c5b101d35cb.

This is an early training diagnostic. The predefined final checkpoint and clinical evaluation schedule are unchanged.

## Audit q9_cvc_norisk_acl_v4 training through step 600 · 2026-12-17T20:06:14Z

Across 153,600 training responses all 75 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.4315 and +0.4248, a gap of 0.0067. These on-policy responses did not meet all three original training checks at step 600. The training-fold v3 fit remains frozen.

| View | Polarity | Correct | Mean | Contradicted | Mean | Rewarded errors | Errors rewarded % | Unlabeled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| paid | present | 73867 | +0.43150 | 2088 | -0.26894 | 583 | 27.921 | 103720 |
| paid | absent | 87670 | +0.42482 | 5935 | -0.20972 | 643 | 10.834 | 85 |
| first | present | 73829 | +0.43198 | 2088 | -0.26894 | 583 | 27.921 | 103692 |
| first | absent | 87663 | +0.42489 | 5933 | -0.20962 | 643 | 10.838 | 85 |
| process | present | 73867 | +0.25510 | 2088 | -0.09923 | 583 | 27.921 | 103720 |
| process | absent | 87670 | +0.32306 | 5935 | -0.11498 | 643 | 10.834 | 85 |

The stream contained 273,365 observations and 273,365 aligned scores. 75 responses repeated at least one receipt concept. 2 extra mentions differed in sign from the first. The receipt identifier uses the historical entity-decoded, trimmed and case-folded concept. The trainer additionally collapses internal whitespace and normalizes Unicode before deciding whether to penalize a repeat.

Paid includes penalties and first keeps the initial occurrence. Process isolates the additive token advantage using the actual group standard deviation, smoothing of 0.25 and scale of 0.25. Outcome credit is separate. Unlabeled entries never count as correct or contradicted. First-only check False. Receipt digest bdb14d9cc518a350d9514dc5fcc7482ca63dc1e553f9c6c9c063f4327e472b5d. Training prefix digest b9bbc9ec987f7c8a36da406e4a62522361f50ea1b3e8aa9238d76fd39d08c6db. Local aggregate digest f42648954b136b8c70184ef616de581d663aba2b199f1d125b83b6e21b249ae0.
