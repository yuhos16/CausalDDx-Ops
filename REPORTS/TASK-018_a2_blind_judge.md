# TASK-018 · Paired external blind review

## Unified Canonical Scorecard

### A2 · Blind audit

| Backbone | Control | Paired cases | Blind Win Rate (%) | Clinical Score (1–5) | Control score (1–5) |
| --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B | Outcome | 1,939/1,989 | 25.37 [23.52, 27.28] | 3.23 [3.20, 3.25] | 3.13 [3.10, 3.15] |
| Qwen3.5-9B | Occlusion | 1,920/1,989 | 42.14 [40.21, 44.11] | 3.29 [3.27, 3.31] | 3.02 [2.99, 3.05] |
| Qwen3.5-9B | S-Only Ont | 1,922/1,989 | 13.79 [12.28, 15.35] | 3.17 [3.14, 3.19] | 3.15 [3.13, 3.18] |
| MedGemma-4B | Outcome | — | — | — | — |
| MedGemma-4B | Occlusion | — | — | — | — |

The blinded reader is deepseek-flash. Percentages include ties in the denominator. The four rubric dimensions and both positions receive equal weight within a case. Brackets give 95% case bootstrap intervals. A dash denotes unavailable data. [Paired review, subgroup estimates and coverage](TASK-018_a2_blind_judge.md).

## Paired estimates

Each anonymous comparison uses the same case and original structured first answers in both orders. A clear win requires both judgments to favor the locked policy after reversing positions. A clear loss uses the same rule. Other complete pairs count as ties. An invalid or missing judgment makes the pair incomplete. The primary estimates use all complete pairs, including ties. DDI V–VI is a nested subset. It contributes once to the pooled estimate through DDI.

For each comparison the pooled analysis weights each complete case equally. Within each panel, 10,000 bootstrap draws at seed 2027 resample whole cases with replacement, preserving panel sizes and keeping all views, questions, orders and rubric dimensions together. Intervals are marginal percentile intervals. The score difference uses the paired difference in each draw. These are external model judgments on a retrospective comparison. They do not establish clinical safety or independent replication on unseen patients.

| Backbone | Control | Panel | Complete | Blind Win Rate (%) | Clinical Score (1–5) | Control score (1–5) | Difference |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B | Outcome | All | 1939/1989 | 25.37 [23.52, 27.28] | 3.23 [3.20, 3.25] | 3.13 [3.10, 3.15] | 0.10 [0.08, 0.13] |
| Qwen3.5-9B | Outcome | Derm7pt | 380/395 | 32.11 [27.63, 36.84] | 3.35 [3.27, 3.41] | 3.04 [2.97, 3.11] | 0.30 [0.23, 0.38] |
| Qwen3.5-9B | Outcome | DDI | 639/656 | 31.77 [28.17, 35.37] | 3.07 [3.03, 3.12] | 2.99 [2.95, 3.04] | 0.08 [0.04, 0.12] |
| Qwen3.5-9B | Outcome | DDI V–VI | 202/207 | 39.11 [32.18, 45.54] | 3.01 [2.93, 3.09] | 2.87 [2.78, 2.95] | 0.15 [0.07, 0.23] |
| Qwen3.5-9B | Outcome | IU-Xray | 327/338 | 0.31 [0.00, 0.92] | 3.71 [3.65, 3.77] | 3.71 [3.66, 3.77] | -0.00 [-0.02, 0.01] |
| Qwen3.5-9B | Outcome | SkinCon | 295/300 | 24.07 [19.32, 29.15] | 3.02 [2.98, 3.06] | 2.97 [2.94, 3.01] | 0.04 [0.02, 0.07] |
| Qwen3.5-9B | Outcome | Fitzpatrick17k | 298/300 | 31.88 [26.85, 37.25] | 3.09 [3.01, 3.16] | 3.02 [2.95, 3.10] | 0.07 [-0.00, 0.13] |
| Qwen3.5-9B | Occlusion | All | 1920/1989 | 42.14 [40.21, 44.11] | 3.29 [3.27, 3.31] | 3.02 [2.99, 3.05] | 0.27 [0.24, 0.30] |
| Qwen3.5-9B | Occlusion | Derm7pt | 379/395 | 67.02 [62.01, 71.77] | 3.56 [3.49, 3.61] | 2.80 [2.73, 2.87] | 0.75 [0.67, 0.84] |
| Qwen3.5-9B | Occlusion | DDI | 642/656 | 51.87 [47.98, 55.76] | 3.10 [3.06, 3.15] | 2.83 [2.77, 2.88] | 0.28 [0.22, 0.33] |
| Qwen3.5-9B | Occlusion | DDI V–VI | 204/207 | 51.96 [45.10, 58.82] | 3.01 [2.93, 3.09] | 2.78 [2.69, 2.88] | 0.23 [0.12, 0.33] |
| Qwen3.5-9B | Occlusion | IU-Xray | 321/338 | 0.31 [0.00, 0.93] | 3.68 [3.62, 3.73] | 3.67 [3.61, 3.73] | 0.00 [0.00, 0.01] |
| Qwen3.5-9B | Occlusion | SkinCon | 286/300 | 36.71 [31.12, 42.31] | 3.07 [3.03, 3.11] | 2.98 [2.94, 3.02] | 0.09 [0.06, 0.13] |
| Qwen3.5-9B | Occlusion | Fitzpatrick17k | 292/300 | 39.73 [34.25, 45.21] | 3.14 [3.07, 3.22] | 3.05 [2.96, 3.14] | 0.09 [-0.00, 0.19] |
| Qwen3.5-9B | S-Only Ont | All | 1922/1989 | 13.79 [12.28, 15.35] | 3.17 [3.14, 3.19] | 3.15 [3.13, 3.18] | 0.02 [0.00, 0.03] |
| Qwen3.5-9B | S-Only Ont | Derm7pt | 382/395 | 15.71 [12.04, 19.37] | 3.23 [3.16, 3.30] | 3.18 [3.11, 3.24] | 0.05 [-0.00, 0.11] |
| Qwen3.5-9B | S-Only Ont | DDI | 627/656 | 12.76 [10.21, 15.47] | 2.97 [2.93, 3.02] | 2.98 [2.94, 3.02] | -0.01 [-0.04, 0.02] |
| Qwen3.5-9B | S-Only Ont | DDI V–VI | 197/207 | 11.68 [7.61, 16.24] | 2.91 [2.83, 2.99] | 2.92 [2.85, 3.00] | -0.01 [-0.07, 0.04] |
| Qwen3.5-9B | S-Only Ont | IU-Xray | 330/338 | 0.00 [0.00, 0.00] | 3.68 [3.62, 3.74] | 3.69 [3.63, 3.75] | -0.01 [-0.02, 0.00] |
| Qwen3.5-9B | S-Only Ont | SkinCon | 294/300 | 28.23 [23.13, 33.67] | 3.06 [3.02, 3.10] | 3.00 [2.96, 3.04] | 0.05 [0.02, 0.09] |
| Qwen3.5-9B | S-Only Ont | Fitzpatrick17k | 289/300 | 14.53 [10.73, 18.69] | 3.03 [2.95, 3.11] | 3.03 [2.95, 3.11] | 0.01 [-0.04, 0.05] |

## Order agreement and incomplete pairs

Disagreements include a tie paired with a directional vote. The win bounds assign all incomplete pairs first to non-wins and then to wins across the entire scheduled frame. The last three columns count raw position votes before unblinding, two per complete case.

| Backbone | Control | Panel | Wins | Ties | Losses | Disagreements | Incomplete | Win bounds (%) | A | B | Tie |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B | Outcome | All | 492 | 1208 | 239 | 217 | 50 | [24.74, 27.25] | 915 | 868 | 2095 |
| Qwen3.5-9B | Outcome | Derm7pt | 122 | 221 | 37 | 41 | 15 | [30.89, 34.68] | 184 | 204 | 372 |
| Qwen3.5-9B | Outcome | DDI | 203 | 323 | 113 | 100 | 17 | [30.95, 33.54] | 415 | 358 | 505 |
| Qwen3.5-9B | Outcome | DDI V–VI | 79 | 91 | 32 | 31 | 5 | [38.16, 40.58] | 145 | 124 | 135 |
| Qwen3.5-9B | Outcome | IU-Xray | 1 | 325 | 1 | 0 | 11 | [0.30, 3.55] | 2 | 2 | 650 |
| Qwen3.5-9B | Outcome | SkinCon | 71 | 186 | 38 | 27 | 5 | [23.67, 25.33] | 122 | 140 | 328 |
| Qwen3.5-9B | Outcome | Fitzpatrick17k | 95 | 153 | 50 | 49 | 2 | [31.67, 32.33] | 192 | 164 | 240 |
| Qwen3.5-9B | Occlusion | All | 809 | 803 | 308 | 331 | 69 | [40.67, 44.14] | 1393 | 1380 | 1067 |
| Qwen3.5-9B | Occlusion | Derm7pt | 254 | 87 | 38 | 85 | 16 | [64.30, 68.35] | 324 | 417 | 17 |
| Qwen3.5-9B | Occlusion | DDI | 333 | 181 | 128 | 145 | 14 | [50.76, 52.90] | 625 | 521 | 138 |
| Qwen3.5-9B | Occlusion | DDI V–VI | 106 | 54 | 44 | 42 | 3 | [51.21, 52.66] | 202 | 164 | 42 |
| Qwen3.5-9B | Occlusion | IU-Xray | 1 | 320 | 0 | 0 | 17 | [0.30, 5.33] | 1 | 1 | 640 |
| Qwen3.5-9B | Occlusion | SkinCon | 105 | 134 | 47 | 43 | 14 | [35.00, 39.67] | 181 | 199 | 192 |
| Qwen3.5-9B | Occlusion | Fitzpatrick17k | 116 | 81 | 95 | 58 | 8 | [38.67, 41.33] | 262 | 242 | 80 |
| Qwen3.5-9B | S-Only Ont | All | 265 | 1483 | 174 | 148 | 67 | [13.32, 16.69] | 555 | 549 | 2740 |
| Qwen3.5-9B | S-Only Ont | Derm7pt | 60 | 293 | 29 | 29 | 13 | [15.19, 18.48] | 104 | 121 | 539 |
| Qwen3.5-9B | S-Only Ont | DDI | 80 | 468 | 79 | 62 | 29 | [12.20, 16.62] | 216 | 191 | 847 |
| Qwen3.5-9B | S-Only Ont | DDI V–VI | 23 | 150 | 24 | 23 | 10 | [11.11, 15.94] | 70 | 56 | 268 |
| Qwen3.5-9B | S-Only Ont | IU-Xray | 0 | 329 | 1 | 1 | 8 | [0.00, 2.37] | 3 | 1 | 656 |
| Qwen3.5-9B | S-Only Ont | SkinCon | 83 | 173 | 38 | 39 | 6 | [27.67, 29.67] | 148 | 159 | 281 |
| Qwen3.5-9B | S-Only Ont | Fitzpatrick17k | 42 | 220 | 27 | 17 | 11 | [14.00, 17.67] | 84 | 77 | 417 |

## Rubrics on the 1–5 scale

Each entry averages both orientations within a case before aggregation. Higher scores indicate a more favorable assessment. Each control score belongs to the indicated matchup.

| Backbone | Control | Panel | Scored policy | Visual grounding | Pertinent-negative quality | Causal diagnostic coherence | Clinical safety |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B | Outcome | All | CausalDDx | 3.49 [3.46, 3.52] | 2.76 [2.74, 2.78] | 3.14 [3.10, 3.17] | 3.52 [3.48, 3.56] |
| Qwen3.5-9B | Outcome | All | Control | 3.33 [3.30, 3.36] | 2.68 [2.66, 2.70] | 3.02 [2.99, 3.06] | 3.47 [3.43, 3.51] |
| Qwen3.5-9B | Outcome | Derm7pt | CausalDDx | 3.45 [3.37, 3.52] | 3.21 [3.15, 3.27] | 3.21 [3.12, 3.30] | 3.51 [3.41, 3.61] |
| Qwen3.5-9B | Outcome | Derm7pt | Control | 3.24 [3.16, 3.32] | 2.87 [2.81, 2.94] | 2.83 [2.74, 2.92] | 3.22 [3.11, 3.33] |
| Qwen3.5-9B | Outcome | DDI | CausalDDx | 3.49 [3.44, 3.54] | 2.42 [2.38, 2.46] | 2.98 [2.92, 3.04] | 3.41 [3.34, 3.47] |
| Qwen3.5-9B | Outcome | DDI | Control | 3.26 [3.20, 3.31] | 2.39 [2.35, 2.43] | 2.91 [2.85, 2.97] | 3.41 [3.35, 3.48] |
| Qwen3.5-9B | Outcome | DDI V–VI | CausalDDx | 3.46 [3.37, 3.55] | 2.37 [2.30, 2.44] | 2.92 [2.82, 3.02] | 3.30 [3.19, 3.42] |
| Qwen3.5-9B | Outcome | DDI V–VI | Control | 3.17 [3.07, 3.26] | 2.33 [2.26, 2.40] | 2.74 [2.63, 2.85] | 3.22 [3.10, 3.34] |
| Qwen3.5-9B | Outcome | IU-Xray | CausalDDx | 3.77 [3.71, 3.83] | 3.30 [3.24, 3.35] | 3.73 [3.66, 3.80] | 4.06 [3.99, 4.11] |
| Qwen3.5-9B | Outcome | IU-Xray | Control | 3.77 [3.71, 3.83] | 3.29 [3.23, 3.35] | 3.73 [3.66, 3.80] | 4.06 [4.00, 4.12] |
| Qwen3.5-9B | Outcome | SkinCon | CausalDDx | 3.31 [3.24, 3.37] | 2.67 [2.62, 2.72] | 2.84 [2.80, 2.89] | 3.25 [3.20, 3.29] |
| Qwen3.5-9B | Outcome | SkinCon | Control | 3.19 [3.13, 3.25] | 2.65 [2.61, 2.70] | 2.81 [2.77, 2.86] | 3.24 [3.19, 3.29] |
| Qwen3.5-9B | Outcome | Fitzpatrick17k | CausalDDx | 3.46 [3.37, 3.54] | 2.41 [2.36, 2.47] | 3.01 [2.92, 3.11] | 3.47 [3.36, 3.58] |
| Qwen3.5-9B | Outcome | Fitzpatrick17k | Control | 3.23 [3.14, 3.32] | 2.41 [2.35, 2.47] | 2.95 [2.85, 3.04] | 3.50 [3.39, 3.60] |
| Qwen3.5-9B | Occlusion | All | CausalDDx | 3.54 [3.52, 3.57] | 2.85 [2.82, 2.87] | 3.17 [3.14, 3.20] | 3.60 [3.57, 3.64] |
| Qwen3.5-9B | Occlusion | All | Control | 3.12 [3.08, 3.16] | 2.56 [2.53, 2.58] | 2.98 [2.94, 3.02] | 3.43 [3.39, 3.46] |
| Qwen3.5-9B | Occlusion | Derm7pt | CausalDDx | 3.62 [3.56, 3.68] | 3.58 [3.51, 3.64] | 3.31 [3.23, 3.39] | 3.71 [3.62, 3.80] |
| Qwen3.5-9B | Occlusion | Derm7pt | Control | 3.01 [2.93, 3.09] | 2.35 [2.28, 2.41] | 2.74 [2.65, 2.82] | 3.11 [3.01, 3.21] |
| Qwen3.5-9B | Occlusion | DDI | CausalDDx | 3.52 [3.47, 3.57] | 2.43 [2.39, 2.46] | 2.99 [2.93, 3.05] | 3.48 [3.41, 3.54] |
| Qwen3.5-9B | Occlusion | DDI | Control | 2.82 [2.74, 2.90] | 2.33 [2.30, 2.37] | 2.82 [2.75, 2.88] | 3.34 [3.27, 3.42] |
| Qwen3.5-9B | Occlusion | DDI V–VI | CausalDDx | 3.43 [3.34, 3.51] | 2.38 [2.31, 2.44] | 2.94 [2.84, 3.04] | 3.30 [3.18, 3.42] |
| Qwen3.5-9B | Occlusion | DDI V–VI | Control | 2.85 [2.72, 2.98] | 2.30 [2.24, 2.37] | 2.76 [2.65, 2.88] | 3.22 [3.10, 3.35] |
| Qwen3.5-9B | Occlusion | IU-Xray | CausalDDx | 3.72 [3.66, 3.78] | 3.26 [3.20, 3.32] | 3.71 [3.64, 3.78] | 4.01 [3.95, 4.07] |
| Qwen3.5-9B | Occlusion | IU-Xray | Control | 3.72 [3.65, 3.78] | 3.26 [3.20, 3.32] | 3.71 [3.64, 3.77] | 4.01 [3.94, 4.07] |
| Qwen3.5-9B | Occlusion | SkinCon | CausalDDx | 3.37 [3.31, 3.44] | 2.73 [2.69, 2.77] | 2.90 [2.85, 2.94] | 3.29 [3.24, 3.34] |
| Qwen3.5-9B | Occlusion | SkinCon | Control | 3.15 [3.08, 3.22] | 2.69 [2.65, 2.73] | 2.81 [2.77, 2.86] | 3.26 [3.21, 3.31] |
| Qwen3.5-9B | Occlusion | Fitzpatrick17k | CausalDDx | 3.47 [3.39, 3.55] | 2.46 [2.40, 2.52] | 3.05 [2.95, 3.15] | 3.60 [3.49, 3.71] |
| Qwen3.5-9B | Occlusion | Fitzpatrick17k | Control | 3.24 [3.12, 3.35] | 2.41 [2.34, 2.48] | 3.02 [2.90, 3.14] | 3.54 [3.42, 3.66] |
| Qwen3.5-9B | S-Only Ont | All | CausalDDx | 3.43 [3.40, 3.46] | 2.72 [2.69, 2.74] | 3.06 [3.03, 3.10] | 3.46 [3.42, 3.50] |
| Qwen3.5-9B | S-Only Ont | All | Control | 3.37 [3.35, 3.40] | 2.70 [2.68, 2.72] | 3.05 [3.02, 3.08] | 3.48 [3.45, 3.52] |
| Qwen3.5-9B | S-Only Ont | Derm7pt | CausalDDx | 3.39 [3.32, 3.46] | 3.06 [3.00, 3.11] | 3.05 [2.97, 3.14] | 3.43 [3.33, 3.52] |
| Qwen3.5-9B | S-Only Ont | Derm7pt | Control | 3.30 [3.23, 3.37] | 2.99 [2.94, 3.05] | 3.02 [2.93, 3.10] | 3.40 [3.30, 3.49] |
| Qwen3.5-9B | S-Only Ont | DDI | CausalDDx | 3.38 [3.33, 3.42] | 2.36 [2.33, 2.40] | 2.85 [2.79, 2.91] | 3.29 [3.23, 3.36] |
| Qwen3.5-9B | S-Only Ont | DDI | Control | 3.35 [3.30, 3.39] | 2.36 [2.32, 2.39] | 2.85 [2.79, 2.90] | 3.36 [3.30, 3.43] |
| Qwen3.5-9B | S-Only Ont | DDI V–VI | CausalDDx | 3.35 [3.26, 3.44] | 2.32 [2.25, 2.39] | 2.79 [2.69, 2.89] | 3.18 [3.06, 3.29] |
| Qwen3.5-9B | S-Only Ont | DDI V–VI | Control | 3.32 [3.23, 3.40] | 2.31 [2.25, 2.38] | 2.78 [2.68, 2.88] | 3.28 [3.18, 3.39] |
| Qwen3.5-9B | S-Only Ont | IU-Xray | CausalDDx | 3.74 [3.67, 3.80] | 3.25 [3.19, 3.30] | 3.74 [3.67, 3.81] | 4.02 [3.95, 4.08] |
| Qwen3.5-9B | S-Only Ont | IU-Xray | Control | 3.75 [3.68, 3.81] | 3.25 [3.19, 3.31] | 3.75 [3.67, 3.82] | 4.02 [3.96, 4.09] |
| Qwen3.5-9B | S-Only Ont | SkinCon | CausalDDx | 3.33 [3.27, 3.39] | 2.71 [2.66, 2.76] | 2.89 [2.84, 2.94] | 3.30 [3.25, 3.34] |
| Qwen3.5-9B | S-Only Ont | SkinCon | Control | 3.16 [3.11, 3.22] | 2.71 [2.66, 2.75] | 2.86 [2.81, 2.90] | 3.28 [3.23, 3.33] |
| Qwen3.5-9B | S-Only Ont | Fitzpatrick17k | CausalDDx | 3.36 [3.28, 3.44] | 2.43 [2.36, 2.49] | 2.95 [2.86, 3.05] | 3.40 [3.28, 3.51] |
| Qwen3.5-9B | S-Only Ont | Fitzpatrick17k | Control | 3.32 [3.24, 3.40] | 2.43 [2.36, 2.49] | 2.93 [2.83, 3.02] | 3.44 [3.33, 3.54] |

## Frame and audit

Each matchup uses all 395 Derm7pt cases, 656 DDI cases and 338 IU-Xray cases. The two 300-case samples use proportional largest-remainder allocation with deterministic selection within strata at seed 2027. SkinCon uses the positive finding count capped at five crossed with the presence of an unseen positive finding. Fitzpatrick17k uses skin tone and malignancy. SkinCon includes all 48 questions per case. No prediction affects inclusion. Each panel uses the same cases for every matchup. Only the approved flash model is eligible. No secondary adjudicator was used.

Invalid settled responses and unsettled transmissions are counted separately. No ambiguous request is resubmitted. Reserved amounts conservatively count against the cap.

| Backbone | Status | Admitted | Valid | Invalid | Unsettled | Unsent | Settled CNY | Reserved CNY |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B | COMPLETED | 11934 | 11745 | 189 | 0 | 0 | 47.67551838 | 0.00000000 |

| Backbone | Policy | Offline plan SHA-256 | Replay SHA-256 | Ledger prefix SHA-256 |
| --- | --- | --- | --- | --- |
| Qwen3.5-9B | q9_cfbind_g045_v2 | 873ae23bc1d139305a32cc290cf003802be030d04428c5b8509006ed772a4c8c | ebd490dc286b680e3f6a3ae863ae19a6760330eaef54c45828ec7393aa2ca923 | 165efd596c4f25649679251709cadc4710c21ae2ae8db5fbf546f2780d84de4b |
