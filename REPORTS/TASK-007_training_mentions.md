# TASK-007 · Count omissions and contradictions among the same labelled training findings

## Count omissions and contradictions among the same labelled training findings · 2026-12-17T20:37:16Z

The v4 training receipts show how often a correct positive finding entered the process reward. For cases with exactly one positive annotation, we found a supported aligned mention in 227 of 3,968 Qwen diagnosis responses and 370 of 3,968 MedGemma responses. The local process reward cannot directly reward a finding with no aligned mention. The numbers of generated responses do not represent numbers of patients.

This exploratory training analysis was added during the first v5 run, before the v5 clinical evaluations. All 341 Derm7pt training cases have seven direct checklist questions, with 578 positive labels among the 2,387 case-criterion pairs. The 341 supervised diagnosis targets include 246 positives among 1,023 cited criteria. Of 234 cases with a positive annotation, 64 have no positive in their three-criterion diagnosis target. Every criterion is still supervised in a direct question. We confirmed each target against the actual parsed supervised response and the original training annotation.

The tables use 600 updates at seed 2027 and eight sampled continuations per prompt. We verified the four rank receipts at each update, their training digests, the locked training prompt order and the original step-2643 adapters. Both primary v5 runs will use the same accounting. No fit, endpoint, workload rule or training setting changes. The v4 historical reports and leaderboard are unchanged. The isolated and production replays produced identical files for each v4 run. The supplemental change from b4d88efe9fe45619cc4fe629c499d1f4f21adb0e to 925b760f97c84e56718f34c4b673ca1478bedb4b added only the offline script and its tests. The four cohort configurations each passed 480 tests with five warnings.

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
| mg4_cvc_acl_v4 | positive | All seven | 32936 | 5165 | 4432 | 23338 | 1 | 2353 | 1047 |
| mg4_cvc_acl_v4 | positive | Listed in example | 13960 | 2528 | 1919 | 9513 | 0 | 1180 | 444 |
| mg4_cvc_acl_v4 | positive | Other four | 18976 | 2637 | 2513 | 13825 | 1 | 1173 | 603 |
| mg4_cvc_acl_v4 | negative | All seven | 101464 | 39287 | 2533 | 59642 | 2 | 26970 | 400 |
| mg4_cvc_acl_v4 | negative | Listed in example | 43640 | 16832 | 834 | 25974 | 0 | 11419 | 107 |
| mg4_cvc_acl_v4 | negative | Other four | 57824 | 22455 | 1699 | 33668 | 2 | 15551 | 293 |

The supervised diagnosis target cites three findings. The other four also have direct checklist supervision. Missing a finding in a free diagnosis need not be an error. The count describes evidence selection, conditional on successful alignment, and cannot be equated to what was present in the original prose. The aggregate receipt contains no generated prose.

### Diagnosis responses with a positive finding

| Policy | Three aligned / 19,200 | Positive available | Hit | Correct when available | Correct and hit | Only negative claims when available |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v4 | 19196 | 13072 | 4730 | 10917 | 4151 | 7815 |
| mg4_cvc_acl_v4 | 19198 | 13072 | 4266 | 8695 | 3178 | 7331 |

A hit means at least one uncontradicted positive claim agrees with an available positive criterion. Other claims may be wrong. Correct refers to the final answer. Only negative requires at least one aligned claim. This training breakdown and the stricter clinical Joint endpoint use different conditions.

| Policy | Positive labels per case | Hits when example listed a positive | Hits when example listed none |
| --- | ---: | ---: | ---: |
| q9_cvc_acl_v4 | 1 | 108/1,688 (6.40%) | 119/2,280 (5.22%) |
| q9_cvc_acl_v4 | 2 | 504/2,528 (19.94%) | 128/896 (14.29%) |
| q9_cvc_acl_v4 | 3 | 1,069/2,104 (50.81%) | 147/240 (61.25%) |
| q9_cvc_acl_v4 | 4 | 1,384/2,032 (68.11%) | 54/56 (96.43%) |
| q9_cvc_acl_v4 | 5 | 729/752 (96.94%) | — |
| q9_cvc_acl_v4 | 6 | 488/496 (98.39%) | — |
| mg4_cvc_acl_v4 | 1 | 159/1,688 (9.42%) | 211/2,280 (9.25%) |
| mg4_cvc_acl_v4 | 2 | 794/2,528 (31.41%) | 67/896 (7.48%) |
| mg4_cvc_acl_v4 | 3 | 881/2,104 (41.87%) | 76/240 (31.67%) |
| mg4_cvc_acl_v4 | 4 | 1,014/2,032 (49.90%) | 54/56 (96.43%) |
| mg4_cvc_acl_v4 | 5 | 601/752 (79.92%) | — |
| mg4_cvc_acl_v4 | 6 | 409/496 (82.46%) | — |

We stratified by the number of positive labels because examples with more available positives can cite them more often. These are repeated training samples and are unsuitable for independent case inference. No claim about the causal effect of a supervised example follows from these counts.

### Nonoverlapping training windows

| Policy | Updates | Positive labels | Supported | Contradicted | Missing | Conflicting | Supported and rewarded | Responses with hit when available |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v4 | 1-200 | 11096 | 2131 | 1505 | 7458 | 2 | 1293 | 1,644/4,384 (37.50%) |
| q9_cvc_acl_v4 | 201-400 | 10992 | 2002 | 1157 | 7833 | 0 | 1244 | 1,568/4,368 (35.90%) |
| q9_cvc_acl_v4 | 401-600 | 10848 | 1925 | 1114 | 7809 | 0 | 1208 | 1,518/4,320 (35.14%) |
| mg4_cvc_acl_v4 | 1-200 | 11096 | 1447 | 1961 | 7687 | 1 | 710 | 1,219/4,384 (27.81%) |
| mg4_cvc_acl_v4 | 201-400 | 10992 | 1829 | 1314 | 7849 | 0 | 791 | 1,507/4,368 (34.50%) |
| mg4_cvc_acl_v4 | 401-600 | 10848 | 1889 | 1157 | 7802 | 0 | 852 | 1,540/4,320 (35.65%) |

### Positive findings by question type

| Policy | Format | Positive labels | Supported | Contradicted | Missing | Conflicting | Rewarded among supported |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v4 | diagnosis | 32936 | 6058 | 3776 | 23100 | 2 | 3,745/6,058 (61.82%) |
| q9_cvc_acl_v4 | checklist | 4632 | 2805 | 1826 | 1 | 0 | 1,684/2,805 (60.04%) |
| q9_cvc_acl_v4 | skin | 9496 | 9195 | 301 | 0 | 0 | 8,906/9,195 (96.86%) |
| q9_cvc_acl_v4 | xray | 1336 | 1287 | 49 | 0 | 0 | 597/1,287 (46.39%) |
| mg4_cvc_acl_v4 | diagnosis | 32936 | 5165 | 4432 | 23338 | 1 | 2,353/5,165 (45.56%) |
| mg4_cvc_acl_v4 | checklist | 4632 | 2275 | 2354 | 3 | 0 | 1,002/2,275 (44.04%) |
| mg4_cvc_acl_v4 | skin | 9496 | 9074 | 417 | 5 | 0 | 7,161/9,074 (78.92%) |
| mg4_cvc_acl_v4 | xray | 1336 | 1210 | 125 | 1 | 0 | 838/1,210 (69.26%) |

The three direct formats consider the queried finding only. The diagnosis format considers all seven. The last column conditions on an aligned, uncontradicted, truthful mention.

### Direct training answers

| Policy | Format | Responses | TP | TN | Pos F1 % | Neg Spec % | Acc % |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v4 | checklist | 19200 | 2805/4632 | 14094/14568 | 70.91 | 96.75 | 88.02 |
| q9_cvc_acl_v4 | skin | 28800 | 9195/9496 | 18584/19304 | 94.74 | 96.27 | 96.45 |
| q9_cvc_acl_v4 | xray | 9600 | 1287/1336 | 8228/8264 | 96.80 | 99.56 | 99.11 |
| mg4_cvc_acl_v4 | checklist | 19200 | 2278/4632 | 13500/14568 | 57.11 | 92.67 | 82.18 |
| mg4_cvc_acl_v4 | skin | 28800 | 9079/9496 | 18272/19304 | 92.61 | 94.65 | 94.97 |
| mg4_cvc_acl_v4 | xray | 9600 | 1211/1336 | 8209/8264 | 93.08 | 99.33 | 98.12 |

The saved exact-answer bit and the binary gold determine TP and TN. Every non-match counts as an error. The receipts cannot separate an invalid answer from a wrong label. A final answer and its observation can disagree. The policies change during training and have been exposed to the cases. These percentages cannot estimate held-out performance.

| Local training aggregate | SHA-256 |
| --- | ---: |
| q9_cvc_acl_v4 | ccd77d231c7b889ed4ca7d8615058de0f01ae0841236d92a1d84399026192b73 |
| mg4_cvc_acl_v4 | 233b39a4d4ff95cf3ce8ec1ab4e7d05402153759b3083690a3f534334bd16499 |
