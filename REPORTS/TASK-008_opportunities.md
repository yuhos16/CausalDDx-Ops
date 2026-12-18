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

## Locate rewarded false claims across Derm7pt cases through step 600 · 2026-12-18T05:39:54Z

In 19,200 free diagnosis replies through update 600, v6 rewarded 1170 false positive mentions across 35 of 341 Derm7pt training cases. The 11 cases with the most such payments accounted for at least half. The blue-whitish veil criterion accounted for 869/1170 (74.27%). A correct diagnostic answer accompanied 1046 of these 1170 rewards for inaccurate evidence. On the 76 cases with one positive criterion, 340 rewarded false mentions occurred in 8 cases. At least half came from 3 cases.

### Are the rewarded errors concentrated on particular opportunities?

We investigated this after the step-400 training audit. Each diagnosis response offers seven opportunities to assert a positive finding. We included all seven even when the model omitted most of them. For each case and concept, we used the existing frozen measurement bank to check whether v4 and v6 would reward the first positive claim. The four mutually exclusive groups use a strict reward above zero. We then counted how often each policy actually asserted the finding. The recorded payments come from the live batches. Small numerical differences between bank and live calculations, or a repeat penalty, can lead to disagreements.

Among the 1170 v6 rewards on incorrect presence claims, 1076 involved criteria supported only by the frozen v6 rule. Within 35 cases containing both newly supported errors and errors supported by neither rule, the v6 minus v4 change in emission rate was +29.83 [+21.77, +37.80] percentage points greater for newly supported errors. This is a post-hoc pattern in the recorded trajectories. The two strata contain different concepts. The comparison does not establish that a scorer caused the behavior. Repeated exposure to training cases precludes claims about generalization.

| Cases | Truth | Frozen support | Case × criterion | Opportunities | v4 asserted | v6 asserted | v4 % | v6 % | v4 paid | v6 paid | v6 paid with correct diagnosis |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All cases | True present | Neither | 281 | 15800 | 684 | 1545 | 4.33 | 9.78 | 19 | 15 | 15 |
| All cases | True present | v4 only | 10 | 600 | 67 | 122 | 11.17 | 20.33 | 59 | 5 | 5 |
| All cases | True present | v6 only | 84 | 4640 | 1551 | 2420 | 33.43 | 52.16 | 58 | 2352 | 2134 |
| All cases | True present | Both | 203 | 11896 | 3758 | 4112 | 31.59 | 34.57 | 3610 | 4088 | 3843 |
| All cases | False present | Neither | 1764 | 98608 | 393 | 951 | 0.40 | 0.96 | 0 | 3 | 3 |
| All cases | False present | v4 only | 2 | 168 | 22 | 41 | 13.10 | 24.40 | 22 | 0 | 0 |
| All cases | False present | v6 only | 39 | 2448 | 305 | 1079 | 12.46 | 44.08 | 0 | 1076 | 952 |
| All cases | False present | Both | 4 | 240 | 69 | 91 | 28.75 | 37.92 | 68 | 91 | 91 |
| Single-positive | True present | Neither | 57 | 3152 | 58 | 171 | 1.84 | 5.43 | 6 | 6 | 6 |
| Single-positive | True present | v4 only | 2 | 72 | 12 | 24 | 16.67 | 33.33 | 12 | 0 | 0 |
| Single-positive | True present | v6 only | 12 | 536 | 134 | 266 | 25.00 | 49.63 | 0 | 266 | 257 |
| Single-positive | True present | Both | 5 | 208 | 23 | 56 | 11.06 | 26.92 | 23 | 33 | 31 |
| Single-positive | False present | Neither | 446 | 23096 | 84 | 226 | 0.36 | 0.98 | 0 | 0 | 0 |
| Single-positive | False present | v4 only | 0 | 0 | 0 | 0 | — | — | 0 | 0 | 0 |
| Single-positive | False present | v6 only | 9 | 656 | 99 | 335 | 15.09 | 51.07 | 0 | 332 | 327 |
| Single-positive | False present | Both | 1 | 56 | 4 | 8 | 7.14 | 14.29 | 3 | 8 | 8 |

### Within-case contrast in probability of asserting presence

Only cases with both a v6-only and a neither-rule opportunity of the given truth class contribute. Average the binary emission over all matching opportunities within a case, then give each eligible case equal weight. The first four rates are percentages. Both changes and their difference are in points, v6 minus v4. The final column subtracts the change for neither-rule opportunities from that for v6-only opportunities. The intervals are 95% percentiles of 10,000 paired draws of case IDs, seed 2027. They condition on the recorded trajectories. A missing row indicates fewer than two eligible cases. Subsets with small case counts are especially uncertain. There is no adjustment for multiple comparisons.

| Cases | Steps | Truth | N | New v4 % | New v6 % | Neither v4 % | Neither v6 % | Change new | Change neither | Difference |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All cases | 1-200 | True present | 36 | 28.12 | 40.37 | 7.94 | 10.87 | +12.25 [+7.14, +17.79] | +2.93 [+1.25, +4.73] | +9.31 [+3.83, +15.22] |
| All cases | 1-200 | False present | 35 | 12.81 | 30.14 | 2.67 | 4.23 | +17.33 [+12.34, +22.63] | +1.55 [+0.36, +2.80] | +15.78 [+10.49, +21.39] |
| All cases | 201-400 | True present | 36 | 28.65 | 53.93 | 6.23 | 13.09 | +25.28 [+13.69, +37.59] | +6.86 [+3.48, +10.73] | +18.43 [+4.48, +32.29] |
| All cases | 201-400 | False present | 35 | 15.70 | 49.01 | 2.90 | 2.98 | +33.32 [+23.49, +43.10] | +0.08 [-1.06, +1.19] | +33.24 [+23.30, +43.08] |
| All cases | 401-600 | True present | 36 | 32.30 | 60.10 | 5.53 | 11.75 | +27.80 [+13.88, +42.02] | +6.22 [+3.44, +9.14] | +21.58 [+7.05, +35.98] |
| All cases | 401-600 | False present | 35 | 13.48 | 53.36 | 1.14 | 1.48 | +39.88 [+27.86, +51.40] | +0.35 [-0.24, +0.94] | +39.53 [+27.69, +50.83] |
| All cases | Cumulative | True present | 36 | 29.41 | 52.24 | 6.44 | 11.91 | +22.83 [+13.82, +32.20] | +5.47 [+3.55, +7.67] | +17.35 [+7.38, +27.28] |
| All cases | Cumulative | False present | 35 | 13.96 | 44.51 | 2.20 | 2.91 | +30.54 [+22.52, +38.47] | +0.71 [+0.24, +1.26] | +29.83 [+21.77, +37.80] |
| Single-positive | 1-200 | False present | 8 | 12.27 | 28.52 | 1.18 | 2.15 | +16.25 [+8.75, +24.22] | +0.97 [+0.12, +1.97] | +15.28 [+7.88, +23.38] |
| Single-positive | 201-400 | False present | 8 | 22.45 | 56.28 | 0.27 | 0.61 | +33.83 [+13.02, +53.52] | +0.34 [-0.05, +0.71] | +33.48 [+12.82, +53.03] |
| Single-positive | 401-600 | False present | 8 | 21.09 | 70.96 | 0.21 | 0.81 | +49.87 [+23.57, +76.30] | +0.60 [+0.16, +1.12] | +49.27 [+23.28, +75.31] |
| Single-positive | Cumulative | False present | 8 | 18.46 | 52.76 | 0.53 | 1.22 | +34.30 [+18.30, +50.10] | +0.69 [+0.37, +0.98] | +33.61 [+17.90, +49.17] |

### Distribution of payments on false positive claims

Columns count distinct case and criterion pairs, distinct cases, and the number of payments from the highest-count one and five cases. The last column gives the minimum number of cases accounting for at least half of those payments. No individual identities are published.

| Cases | Steps | Policy | Paid | Pairs | Distinct cases | Top 1 | Top 5 | Cases for half |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| All cases | 1-200 | v4 | 38 | 6 | 6 | 15 | 36 | 2 |
| All cases | 1-200 | v6 | 267 | 37 | 34 | 20 | 84 | 9 |
| All cases | 201-400 | v4 | 27 | 4 | 4 | 21 | 27 | 1 |
| All cases | 201-400 | v6 | 427 | 36 | 32 | 27 | 119 | 11 |
| All cases | 401-600 | v4 | 25 | 3 | 3 | 21 | 25 | 1 |
| All cases | 401-600 | v6 | 476 | 38 | 33 | 43 | 155 | 9 |
| All cases | Cumulative | v4 | 90 | 6 | 6 | 57 | 88 | 1 |
| All cases | Cumulative | v6 | 1170 | 40 | 35 | 86 | 333 | 11 |
| Single-positive | 1-200 | v4 | 3 | 1 | 1 | 3 | 3 | 1 |
| Single-positive | 1-200 | v6 | 60 | 8 | 8 | 16 | 51 | 2 |
| Single-positive | 201-400 | v4 | 0 | 0 | 0 | 0 | 0 | — |
| Single-positive | 201-400 | v6 | 110 | 7 | 7 | 27 | 97 | 3 |
| Single-positive | 401-600 | v4 | 0 | 0 | 0 | 0 | 0 | — |
| Single-positive | 401-600 | v6 | 170 | 9 | 8 | 43 | 145 | 3 |
| Single-positive | Cumulative | v4 | 3 | 1 | 1 | 3 | 3 | 1 |
| Single-positive | Cumulative | v6 | 340 | 9 | 8 | 86 | 289 | 3 |

### All seven criteria

Opportunities include every reply about a case with that ground truth, even if the criterion is omitted. Asserted counts a positive claim at most once per response and criterion. Live paid counts positive rewards on that claim. The final column counts these payments in replies that also gave the correct diagnosis.

| Cases | Truth | Criterion | Pairs | Opportunities | v4 asserted | v6 asserted | v4 % | v6 % | v4 paid | v6 paid | v6 paid with correct diagnosis |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All cases | True present | atypical pigment network | 72 | 3984 | 2070 | 2421 | 51.96 | 60.77 | 1251 | 1972 | 1907 |
| All cases | True present | blue-whitish veil | 68 | 3864 | 2666 | 2584 | 69.00 | 66.87 | 1856 | 2526 | 2310 |
| All cases | True present | dotted or linear irregular vessels | 21 | 1216 | 200 | 796 | 16.45 | 65.46 | 21 | 784 | 723 |
| All cases | True present | irregular dots or globules | 154 | 9080 | 341 | 865 | 3.76 | 9.53 | 186 | 520 | 445 |
| All cases | True present | irregular pigmentation | 100 | 6040 | 223 | 381 | 3.69 | 6.31 | 75 | 159 | 155 |
| All cases | True present | irregular streaks | 79 | 4440 | 91 | 159 | 2.05 | 3.58 | 62 | 107 | 101 |
| All cases | True present | regression structures | 84 | 4312 | 469 | 993 | 10.88 | 23.03 | 295 | 392 | 356 |
| All cases | False present | atypical pigment network | 269 | 15216 | 177 | 241 | 1.16 | 1.58 | 57 | 65 | 65 |
| All cases | False present | blue-whitish veil | 273 | 15336 | 299 | 1094 | 1.95 | 7.13 | 0 | 869 | 770 |
| All cases | False present | dotted or linear irregular vessels | 320 | 17984 | 10 | 264 | 0.06 | 1.47 | 0 | 210 | 185 |
| All cases | False present | irregular dots or globules | 187 | 10120 | 50 | 132 | 0.49 | 1.30 | 11 | 26 | 26 |
| All cases | False present | irregular pigmentation | 241 | 13160 | 71 | 119 | 0.54 | 0.90 | 0 | 0 | 0 |
| All cases | False present | irregular streaks | 262 | 14760 | 33 | 54 | 0.22 | 0.37 | 0 | 0 | 0 |
| All cases | False present | regression structures | 257 | 14888 | 149 | 258 | 1.00 | 1.73 | 22 | 0 | 0 |
| Single-positive | True present | atypical pigment network | 7 | 360 | 4 | 11 | 1.11 | 3.06 | 0 | 0 | 0 |
| Single-positive | True present | blue-whitish veil | 10 | 368 | 119 | 243 | 32.34 | 66.03 | 0 | 243 | 239 |
| Single-positive | True present | dotted or linear irregular vessels | 0 | 0 | 0 | 0 | — | — | 0 | 0 | 0 |
| Single-positive | True present | irregular dots or globules | 20 | 1128 | 34 | 82 | 3.01 | 7.27 | 0 | 23 | 18 |
| Single-positive | True present | irregular pigmentation | 20 | 1336 | 11 | 28 | 0.82 | 2.10 | 0 | 6 | 6 |
| Single-positive | True present | irregular streaks | 2 | 64 | 0 | 0 | 0.00 | 0.00 | 0 | 0 | 0 |
| Single-positive | True present | regression structures | 17 | 712 | 59 | 153 | 8.29 | 21.49 | 41 | 33 | 31 |
| Single-positive | False present | atypical pigment network | 69 | 3608 | 3 | 3 | 0.08 | 0.08 | 0 | 0 | 0 |
| Single-positive | False present | blue-whitish veil | 66 | 3600 | 94 | 257 | 2.61 | 7.14 | 0 | 228 | 226 |
| Single-positive | False present | dotted or linear irregular vessels | 76 | 3968 | 5 | 114 | 0.13 | 2.87 | 0 | 104 | 101 |
| Single-positive | False present | irregular dots or globules | 56 | 2840 | 25 | 77 | 0.88 | 2.71 | 3 | 8 | 8 |
| Single-positive | False present | irregular pigmentation | 56 | 2632 | 6 | 14 | 0.23 | 0.53 | 0 | 0 | 0 |
| Single-positive | False present | irregular streaks | 74 | 3904 | 6 | 7 | 0.15 | 0.18 | 0 | 0 | 0 |
| Single-positive | False present | regression structures | 59 | 3256 | 48 | 97 | 1.47 | 2.98 | 0 | 0 | 0 |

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
| All cases | 401-600 | True present | v4 | 10848 | 1925 | 0 | 1925 | 1208 | 1179 |
| All cases | 401-600 | True present | v6 | 10848 | 2800 | 0 | 2800 | 2211 | 2116 |
| All cases | 401-600 | False present | v4 | 33952 | 156 | 0 | 156 | 25 | 25 |
| All cases | 401-600 | False present | v6 | 33952 | 750 | 0 | 750 | 476 | 439 |
| All cases | Cumulative | True present | v4 | 32936 | 6060 | 2 | 6060 | 3746 | 3486 |
| All cases | Cumulative | True present | v6 | 32936 | 8199 | 5 | 8199 | 6460 | 5997 |
| All cases | Cumulative | False present | v4 | 101464 | 789 | 0 | 789 | 90 | 85 |
| All cases | Cumulative | False present | v6 | 101464 | 2162 | 1 | 2162 | 1170 | 1046 |
| Single-positive | 1-200 | True present | v4 | 1304 | 111 | 0 | 111 | 27 | 20 |
| Single-positive | 1-200 | True present | v6 | 1304 | 159 | 0 | 159 | 83 | 74 |
| Single-positive | 1-200 | False present | v4 | 7824 | 91 | 0 | 91 | 3 | 3 |
| Single-positive | 1-200 | False present | v6 | 7824 | 166 | 1 | 166 | 60 | 57 |
| Single-positive | 201-400 | True present | v4 | 1328 | 55 | 0 | 55 | 5 | 5 |
| Single-positive | 201-400 | True present | v6 | 1328 | 174 | 0 | 174 | 116 | 114 |
| Single-positive | 201-400 | False present | v4 | 7968 | 53 | 0 | 53 | 0 | 0 |
| Single-positive | 201-400 | False present | v6 | 7968 | 160 | 0 | 160 | 110 | 109 |
| Single-positive | 401-600 | True present | v4 | 1336 | 61 | 0 | 61 | 9 | 9 |
| Single-positive | 401-600 | True present | v6 | 1336 | 184 | 0 | 184 | 106 | 106 |
| Single-positive | 401-600 | False present | v4 | 8016 | 43 | 0 | 43 | 0 | 0 |
| Single-positive | 401-600 | False present | v6 | 8016 | 243 | 0 | 243 | 170 | 169 |
| Single-positive | Cumulative | True present | v4 | 3968 | 227 | 0 | 227 | 41 | 34 |
| Single-positive | Cumulative | True present | v6 | 3968 | 517 | 0 | 517 | 305 | 294 |
| Single-positive | Cumulative | False present | v4 | 23808 | 187 | 0 | 187 | 3 | 3 |
| Single-positive | Cumulative | False present | v6 | 23808 | 569 | 1 | 569 | 340 | 335 |

Local aggregate outputs/v6/train/opportunities_600.json with SHA-256 2b345ab1ec394e73c9efcd71af6499f55cec1e367256c76a7c0ec321ba30f824. Receipt audit SHA-256 a4d9ecd5292b93b4f086acea59665e8e3c0556f2d639dfebc2938842815f856d. Analysis code SHA-256 f5668e94b57215b8f9e33aeebcdaeddd4ff9a2c3bf4667e08f62fb6220e2d33f.
