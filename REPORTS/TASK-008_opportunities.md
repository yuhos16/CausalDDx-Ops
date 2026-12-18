# TASK-008 · Locate rewarded false claims across Derm7pt cases through step 400

## Locate rewarded false claims across Derm7pt cases through step 400 · 2026-12-18T05:10:23Z

In 12,800 free diagnosis replies through update 400, v6 rewarded 694 false positive mentions across 35 of 341 Derm7pt training cases. The 11 cases with the most such payments accounted for at least half. The blue-whitish veil criterion accounted for 536/694 (77.23%). A correct diagnostic answer accompanied 607 of these 694 rewards for inaccurate evidence. On the 76 cases with one positive criterion, 170 rewarded false mentions occurred in 8 cases. At least half came from 2 cases.

### Are the rewarded errors concentrated on particular opportunities?

We investigated this after the step-400 training audit. Each diagnosis response offers seven opportunities to assert a positive finding. We included all seven even when the model omitted most of them. For each case and concept, we used the existing frozen measurement bank to check whether v4 and v6 would reward the first positive claim. The four mutually exclusive groups use a strict reward above zero. We then counted how often each policy actually asserted the finding. The recorded payments come from the live batches. Small numerical differences between bank and live calculations, or a repeat penalty, can lead to disagreements.

Among the 694 v6 rewards on incorrect presence claims, 635 involved criteria supported only by the frozen v6 rule. Within 35 cases containing both newly supported errors and errors supported by neither rule, the v6 minus v4 change in emission rate was +24.81 [+18.12, +31.67] percentage points greater for newly supported errors. This is a post-hoc pattern in the recorded trajectories. The two strata contain different concepts. The comparison does not establish that a scorer caused the behavior. Repeated exposure to training cases precludes claims about generalization.

| Cases | Truth | Frozen support | Case × criterion | Opportunities | v4 asserted | v6 asserted | v4 % | v6 % | v4 paid | v6 paid | v6 paid with correct diagnosis |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All cases | True present | Neither | 281 | 10600 | 524 | 1024 | 4.94 | 9.66 | 16 | 10 | 10 |
| All cases | True present | v4 only | 10 | 384 | 55 | 76 | 14.32 | 19.79 | 48 | 5 | 5 |
| All cases | True present | v6 only | 84 | 3144 | 1025 | 1573 | 32.60 | 50.03 | 40 | 1522 | 1353 |
| All cases | True present | Both | 203 | 7960 | 2531 | 2726 | 31.80 | 34.25 | 2434 | 2712 | 2513 |
| All cases | False present | Neither | 1764 | 65608 | 354 | 688 | 0.54 | 1.05 | 0 | 3 | 3 |
| All cases | False present | v4 only | 2 | 112 | 19 | 30 | 16.96 | 26.79 | 19 | 0 | 0 |
| All cases | False present | v6 only | 39 | 1632 | 213 | 638 | 13.05 | 39.09 | 0 | 635 | 548 |
| All cases | False present | Both | 4 | 160 | 47 | 56 | 29.38 | 35.00 | 46 | 56 | 56 |
| Single-positive | True present | Neither | 57 | 2088 | 51 | 114 | 2.44 | 5.46 | 5 | 4 | 4 |
| Single-positive | True present | v4 only | 2 | 48 | 8 | 11 | 16.67 | 22.92 | 8 | 0 | 0 |
| Single-positive | True present | v6 only | 12 | 368 | 88 | 177 | 23.91 | 48.10 | 0 | 177 | 168 |
| Single-positive | True present | Both | 5 | 128 | 19 | 31 | 14.84 | 24.22 | 19 | 18 | 16 |
| Single-positive | False present | Neither | 446 | 15328 | 78 | 153 | 0.51 | 1.00 | 0 | 0 | 0 |
| Single-positive | False present | v4 only | 0 | 0 | 0 | 0 | — | — | 0 | 0 | 0 |
| Single-positive | False present | v6 only | 9 | 424 | 62 | 169 | 14.62 | 39.86 | 0 | 166 | 162 |
| Single-positive | False present | Both | 1 | 40 | 4 | 4 | 10.00 | 10.00 | 3 | 4 | 4 |

### Within-case contrast in probability of asserting presence

Only cases with both a v6-only and a neither-rule opportunity of the given truth class contribute. Average the binary emission over all matching opportunities within a case, then give each eligible case equal weight. The first four rates are percentages. Both changes and their difference are in points, v6 minus v4. The final column subtracts the change for neither-rule opportunities from that for v6-only opportunities. The intervals are 95% percentiles of 10,000 paired draws of case IDs, seed 2027. They condition on the recorded trajectories. A missing row indicates fewer than two eligible cases. Subsets with small case counts are especially uncertain. There is no adjustment for multiple comparisons.

| Cases | Steps | Truth | N | New v4 % | New v6 % | Neither v4 % | Neither v6 % | Change new | Change neither | Difference |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All cases | 1-200 | True present | 36 | 28.12 | 40.37 | 7.94 | 10.87 | +12.25 [+7.14, +17.79] | +2.93 [+1.25, +4.73] | +9.31 [+3.83, +15.22] |
| All cases | 1-200 | False present | 35 | 12.81 | 30.14 | 2.67 | 4.23 | +17.33 [+12.34, +22.63] | +1.55 [+0.36, +2.80] | +15.78 [+10.49, +21.39] |
| All cases | 201-400 | True present | 36 | 28.65 | 53.93 | 6.23 | 13.09 | +25.28 [+13.69, +37.59] | +6.86 [+3.48, +10.73] | +18.43 [+4.48, +32.29] |
| All cases | 201-400 | False present | 35 | 15.70 | 49.01 | 2.90 | 2.98 | +33.32 [+23.49, +43.10] | +0.08 [-1.06, +1.19] | +33.24 [+23.30, +43.08] |
| All cases | Cumulative | True present | 36 | 28.04 | 47.04 | 6.93 | 11.80 | +19.00 [+11.52, +27.02] | +4.88 [+2.93, +7.07] | +14.12 [+5.70, +23.05] |
| All cases | Cumulative | False present | 35 | 14.45 | 40.07 | 2.80 | 3.62 | +25.63 [+19.01, +32.36] | +0.82 [+0.23, +1.53] | +24.81 [+18.12, +31.67] |
| Single-positive | 1-200 | False present | 8 | 12.27 | 28.52 | 1.18 | 2.15 | +16.25 [+8.75, +24.22] | +0.97 [+0.12, +1.97] | +15.28 [+7.88, +23.38] |
| Single-positive | 201-400 | False present | 8 | 22.45 | 56.28 | 0.27 | 0.61 | +33.83 [+13.02, +53.52] | +0.34 [-0.05, +0.71] | +33.48 [+12.82, +53.03] |
| Single-positive | Cumulative | False present | 8 | 17.57 | 42.37 | 0.70 | 1.43 | +24.80 [+14.69, +35.00] | +0.73 [+0.34, +1.15] | +24.07 [+14.20, +34.16] |

### Distribution of payments on false positive claims

Columns count distinct case and criterion pairs, distinct cases, and the number of payments from the highest-count one and five cases. The last column gives the minimum number of cases accounting for at least half of those payments. No individual identities are published.

| Cases | Steps | Policy | Paid | Pairs | Distinct cases | Top 1 | Top 5 | Cases for half |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| All cases | 1-200 | v4 | 38 | 6 | 6 | 15 | 36 | 2 |
| All cases | 1-200 | v6 | 267 | 37 | 34 | 20 | 84 | 9 |
| All cases | 201-400 | v4 | 27 | 4 | 4 | 21 | 27 | 1 |
| All cases | 201-400 | v6 | 427 | 36 | 32 | 27 | 119 | 11 |
| All cases | Cumulative | v4 | 65 | 6 | 6 | 36 | 63 | 1 |
| All cases | Cumulative | v6 | 694 | 40 | 35 | 43 | 190 | 11 |
| Single-positive | 1-200 | v4 | 3 | 1 | 1 | 3 | 3 | 1 |
| Single-positive | 1-200 | v6 | 60 | 8 | 8 | 16 | 51 | 2 |
| Single-positive | 201-400 | v4 | 0 | 0 | 0 | 0 | 0 | — |
| Single-positive | 201-400 | v6 | 110 | 7 | 7 | 27 | 97 | 3 |
| Single-positive | Cumulative | v4 | 3 | 1 | 1 | 3 | 3 | 1 |
| Single-positive | Cumulative | v6 | 170 | 9 | 8 | 43 | 144 | 2 |

### All seven criteria

Opportunities include every reply about a case with that ground truth, even if the criterion is omitted. Asserted counts a positive claim at most once per response and criterion. Live paid counts positive rewards on that claim. The final column counts these payments in replies that also gave the correct diagnosis.

| Cases | Truth | Criterion | Pairs | Opportunities | v4 asserted | v6 asserted | v4 % | v6 % | v4 paid | v6 paid | v6 paid with correct diagnosis |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All cases | True present | atypical pigment network | 72 | 2688 | 1355 | 1601 | 50.41 | 59.56 | 820 | 1293 | 1236 |
| All cases | True present | blue-whitish veil | 68 | 2632 | 1721 | 1707 | 65.39 | 64.86 | 1196 | 1669 | 1502 |
| All cases | True present | dotted or linear irregular vessels | 21 | 800 | 135 | 443 | 16.88 | 55.38 | 10 | 440 | 398 |
| All cases | True present | irregular dots or globules | 154 | 6112 | 288 | 599 | 4.71 | 9.80 | 160 | 369 | 310 |
| All cases | True present | irregular pigmentation | 100 | 4032 | 160 | 245 | 3.97 | 6.08 | 50 | 108 | 105 |
| All cases | True present | irregular streaks | 79 | 2984 | 74 | 136 | 2.48 | 4.56 | 51 | 95 | 89 |
| All cases | True present | regression structures | 84 | 2840 | 402 | 668 | 14.15 | 23.52 | 251 | 275 | 241 |
| All cases | False present | atypical pigment network | 269 | 10112 | 144 | 197 | 1.42 | 1.95 | 36 | 41 | 41 |
| All cases | False present | blue-whitish veil | 273 | 10168 | 207 | 649 | 2.04 | 6.38 | 0 | 536 | 465 |
| All cases | False present | dotted or linear irregular vessels | 320 | 12000 | 10 | 128 | 0.08 | 1.07 | 0 | 102 | 86 |
| All cases | False present | irregular dots or globules | 187 | 6688 | 44 | 87 | 0.66 | 1.30 | 10 | 15 | 15 |
| All cases | False present | irregular pigmentation | 241 | 8768 | 57 | 89 | 0.65 | 1.02 | 0 | 0 | 0 |
| All cases | False present | irregular streaks | 262 | 9816 | 29 | 49 | 0.30 | 0.50 | 0 | 0 | 0 |
| All cases | False present | regression structures | 257 | 9960 | 142 | 213 | 1.43 | 2.14 | 19 | 0 | 0 |
| Single-positive | True present | atypical pigment network | 7 | 248 | 4 | 9 | 1.61 | 3.63 | 0 | 0 | 0 |
| Single-positive | True present | blue-whitish veil | 10 | 256 | 75 | 159 | 29.30 | 62.11 | 0 | 159 | 155 |
| Single-positive | True present | dotted or linear irregular vessels | 0 | 0 | 0 | 0 | — | — | 0 | 0 | 0 |
| Single-positive | True present | irregular dots or globules | 20 | 752 | 29 | 57 | 3.86 | 7.58 | 0 | 18 | 13 |
| Single-positive | True present | irregular pigmentation | 20 | 880 | 10 | 19 | 1.14 | 2.16 | 0 | 4 | 4 |
| Single-positive | True present | irregular streaks | 2 | 48 | 0 | 0 | 0.00 | 0.00 | 0 | 0 | 0 |
| Single-positive | True present | regression structures | 17 | 448 | 48 | 89 | 10.71 | 19.87 | 32 | 18 | 16 |
| Single-positive | False present | atypical pigment network | 69 | 2384 | 3 | 3 | 0.13 | 0.13 | 0 | 0 | 0 |
| Single-positive | False present | blue-whitish veil | 66 | 2376 | 57 | 140 | 2.40 | 5.89 | 0 | 123 | 121 |
| Single-positive | False present | dotted or linear irregular vessels | 76 | 2632 | 5 | 46 | 0.19 | 1.75 | 0 | 43 | 41 |
| Single-positive | False present | irregular dots or globules | 56 | 1880 | 22 | 49 | 1.17 | 2.61 | 3 | 4 | 4 |
| Single-positive | False present | irregular pigmentation | 56 | 1752 | 6 | 8 | 0.34 | 0.46 | 0 | 0 | 0 |
| Single-positive | False present | irregular streaks | 74 | 2584 | 6 | 7 | 0.23 | 0.27 | 0 | 0 | 0 |
| Single-positive | False present | regression structures | 59 | 2184 | 45 | 73 | 2.06 | 3.34 | 0 | 0 | 0 |

### Reconciliation with the live audit

An assertion is any positive occurrence, including conflicts. The conflict count identifies those that also assert absence. Mentions count all aligned positive statements. Each second or later mention receives −0.5 and cannot earn a positive payment. The cumulative live counts match the independent [cross-scoring audit](TASK-008_reward_drift.md). The single-positive panel is nested within all cases. The diagnosis and finding labels come exclusively from training data.

| Cases | Steps | Truth | Policy | Opportunities | Asserted | Conflict | Mentions | Paid | Paid with correct diagnosis |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| All cases | 1-200 | True present | v4 | 11096 | 2133 | 2 | 2133 | 1294 | 1127 |
| All cases | 1-200 | True present | v6 | 11096 | 2685 | 5 | 2685 | 2087 | 1834 |
| All cases | 1-200 | False present | v4 | 33704 | 398 | 0 | 398 | 38 | 33 |
| All cases | 1-200 | False present | v6 | 33704 | 714 | 1 | 714 | 267 | 222 |
| All cases | 201-400 | True present | v4 | 10992 | 2002 | 0 | 2002 | 1244 | 1180 |
| All cases | 201-400 | True present | v6 | 10992 | 2714 | 0 | 2714 | 2162 | 2047 |
| All cases | 201-400 | False present | v4 | 33808 | 235 | 0 | 235 | 27 | 27 |
| All cases | 201-400 | False present | v6 | 33808 | 698 | 0 | 698 | 427 | 385 |
| All cases | Cumulative | True present | v4 | 22088 | 4135 | 2 | 4135 | 2538 | 2307 |
| All cases | Cumulative | True present | v6 | 22088 | 5399 | 5 | 5399 | 4249 | 3881 |
| All cases | Cumulative | False present | v4 | 67512 | 633 | 0 | 633 | 65 | 60 |
| All cases | Cumulative | False present | v6 | 67512 | 1412 | 1 | 1412 | 694 | 607 |
| Single-positive | 1-200 | True present | v4 | 1304 | 111 | 0 | 111 | 27 | 20 |
| Single-positive | 1-200 | True present | v6 | 1304 | 159 | 0 | 159 | 83 | 74 |
| Single-positive | 1-200 | False present | v4 | 7824 | 91 | 0 | 91 | 3 | 3 |
| Single-positive | 1-200 | False present | v6 | 7824 | 166 | 1 | 166 | 60 | 57 |
| Single-positive | 201-400 | True present | v4 | 1328 | 55 | 0 | 55 | 5 | 5 |
| Single-positive | 201-400 | True present | v6 | 1328 | 174 | 0 | 174 | 116 | 114 |
| Single-positive | 201-400 | False present | v4 | 7968 | 53 | 0 | 53 | 0 | 0 |
| Single-positive | 201-400 | False present | v6 | 7968 | 160 | 0 | 160 | 110 | 109 |
| Single-positive | Cumulative | True present | v4 | 2632 | 166 | 0 | 166 | 32 | 25 |
| Single-positive | Cumulative | True present | v6 | 2632 | 333 | 0 | 333 | 199 | 188 |
| Single-positive | Cumulative | False present | v4 | 15792 | 144 | 0 | 144 | 3 | 3 |
| Single-positive | Cumulative | False present | v6 | 15792 | 326 | 1 | 326 | 170 | 166 |

Local aggregate outputs/v6/train/opportunities_400.json with SHA-256 45b5af46a7ae69aeb7b5bef5f01a5db08247fa1d4b7bbf35c9f1c143b5d9a6dc. Receipt audit SHA-256 e7613ef592e5b0ad93e6e5fd48fb87d3e9f549253ec20d616a2c968d01ad1cec. Analysis code SHA-256 f5668e94b57215b8f9e33aeebcdaeddd4ff9a2c3bf4667e08f62fb6220e2d33f.
