# TASK-005 · Verify three paired 600-step Qwen comparisons

## Verify three paired 600-step Qwen comparisons · 2026-12-17T16:11:43Z

Across the three Qwen streams the mean Derm7pt balanced accuracy was 58.14 ± 0.82% under Outcome and 57.23 ± 3.07% under v4, a paired change of -0.91 ± 3.87 percentage points. The mean paired changes were -4.03 ± 0.69 points on checklist F1 and -0.07 ± 0.42 on SkinCon F1. All six policy runs shared the same SFT initialization and prompt order.

### Table 1 · Qwen3.5-9B, first answers

| Dataset | Metric | Outcome % | CVC v4 % | Paired change in pp | Up | Down | Case interval in pp | Case and stream interval in pp |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt_findings | pos_f1 | 61.52 ± 0.68 | 57.49 ± 0.25 | -4.03 ± 0.69 | 0 | 3 | [-6.09, -2.12] | [-6.32, -1.92] |
| Derm7pt_findings | neg_spec | 89.67 ± 0.41 | 93.48 ± 0.49 | +3.81 ± 0.58 | 3 | 0 | [+3.01, +4.64] | [+2.80, +4.85] |
| Derm7pt | acc | 75.36 ± 0.73 | 74.68 ± 1.41 | -0.68 ± 2.03 | 1 | 2 | [-1.86, +0.59] | [-3.12, +1.77] |
| Derm7pt | bacc | 58.14 ± 0.82 | 57.23 ± 3.07 | -0.91 ± 3.87 | 1 | 2 | [-3.50, +1.61] | [-5.91, +3.64] |
| Derm7pt | macro_f1 | 57.20 ± 1.29 | 55.85 ± 2.05 | -1.36 ± 3.34 | 1 | 2 | [-4.13, +1.10] | [-6.05, +2.72] |
| Derm7pt | mal_sens | 63.04 ± 2.49 | 62.38 ± 0.99 | -0.66 ± 3.02 | 1 | 1 | [-3.30, +1.65] | [-4.95, +3.30] |
| Diagnostic | correct_with_three | 39.92 ± 0.96 | 54.09 ± 1.02 | +14.18 ± 0.25 | 3 | 0 | [+9.54, +18.65] | [+9.37, +18.82] |
| Diagnostic | true_present_coverage | 30.00 ± 1.61 | 10.25 ± 0.30 | -19.74 ± 1.88 | 0 | 3 | [-22.16, -17.32] | [-22.87, -16.64] |
| Diagnostic | false_present_per_negative | 4.21 ± 0.55 | 1.61 ± 0.06 | -2.60 ± 0.53 | 0 | 3 | [-3.33, -1.89] | [-3.51, -1.68] |
| SkinCon | pos_f1 | 62.69 ± 0.48 | 62.63 ± 0.20 | -0.07 ± 0.42 | 2 | 1 | [-0.36, +0.22] | [-0.60, +0.43] |
| SkinCon | neg_spec | 94.29 ± 0.21 | 94.29 ± 0.06 | -0.00 ± 0.20 | 1 | 2 | [-0.06, +0.06] | [-0.18, +0.20] |
| SkinCon_seen | pos_f1 | 65.47 ± 0.46 | 65.34 ± 0.19 | -0.13 ± 0.41 | 1 | 2 | [-0.44, +0.17] | [-0.66, +0.37] |
| SkinCon_seen | neg_spec | 93.49 ± 0.23 | 93.47 ± 0.04 | -0.01 ± 0.21 | 1 | 2 | [-0.09, +0.06] | [-0.22, +0.21] |
| SkinCon_unseen | pos_f1 | 29.09 ± 0.92 | 29.59 ± 0.65 | +0.50 ± 0.28 | 3 | 0 | [-1.01, +2.05] | [-1.25, +2.32] |
| SkinCon_unseen | neg_spec | 97.21 ± 0.22 | 97.26 ± 0.14 | +0.05 ± 0.15 | 1 | 2 | [-0.06, +0.16] | [-0.14, +0.25] |
| DDI | acc | 59.71 ± 1.86 | 62.40 ± 1.08 | +2.69 ± 0.78 | 3 | 0 | [+0.66, +4.73] | [+0.30, +5.08] |
| DDI | bacc | 64.17 ± 0.64 | 64.16 ± 0.85 | -0.01 ± 0.27 | 2 | 1 | [-2.21, +2.17] | [-2.43, +2.42] |
| DDI | mal_sens | 73.49 ± 2.76 | 67.84 ± 2.34 | -5.65 ± 1.88 | 0 | 3 | [-9.39, -2.06] | [-10.11, -1.19] |
| DDI-V-VI | acc | 56.84 ± 2.28 | 61.03 ± 1.12 | +4.19 ± 1.22 | 3 | 0 | [+0.16, +8.21] | [-0.32, +8.86] |
| DDI-V-VI | bacc | 57.61 ± 1.47 | 56.94 ± 1.00 | -0.67 ± 1.18 | 1 | 2 | [-5.85, +4.37] | [-6.46, +4.87] |
| DDI-V-VI | mal_sens | 59.03 ± 3.18 | 49.31 ± 1.20 | -9.72 ± 4.34 | 0 | 3 | [-19.15, -0.67] | [-20.74, +0.76] |
| Fitzpatrick17k | acc | 78.14 ± 0.59 | 78.17 ± 0.46 | +0.02 ± 1.00 | 2 | 1 | [-0.73, +0.79] | [-1.28, +1.23] |
| Fitzpatrick17k | bacc | 78.14 ± 0.59 | 78.17 ± 0.46 | +0.02 ± 1.00 | 2 | 1 | [-0.74, +0.78] | [-1.27, +1.24] |
| Fitzpatrick17k | mal_sens | 71.96 ± 1.88 | 70.02 ± 1.21 | -1.93 ± 2.92 | 1 | 2 | [-3.11, -0.77] | [-5.04, +0.80] |
| MedThinkVQA | acc | 43.56 ± 0.79 | 45.19 ± 0.21 | +1.62 ± 0.99 | 3 | 0 | [+0.32, +2.87] | [+0.05, +3.38] |
| IU-Xray | pos_f1 | 87.23 ± 1.20 | 86.82 ± 1.39 | -0.40 ± 1.83 | 1 | 1 | [-1.39, +0.00] | [-3.22, +1.72] |
| IU-Xray | neg_spec | 99.64 ± 0.00 | 99.64 ± 0.00 | +0.00 ± 0.00 | 0 | 0 | [+0.00, +0.00] | [+0.00, +0.00] |

Every cell with ± shows one sample standard deviation across three training streams, with denominator two. The change column uses per-stream differences. Up and down count positive and negative paired differences. Smaller is preferable for false present per negative. Exact ties contribute to neither direction. Counts do not represent independent clinical studies.

Both interval columns summarize 10,000 paired percentile draws. For each draw all six arms share evaluation units and predictions remain paired. The first column retains the three streams. The second additionally resamples three matched training streams with replacement. These exploratory intervals describe precision on the available samples. Three seeds give a limited estimate of training variance. We applied no multiple-testing correction to these exploratory comparisons.

Derm7pt diagnosis and free-trace endpoints are stratified by diagnostic class. Checklist criteria cluster within each case. SkinCon uses recorded content groups. IU-Xray groups explicit findings by study, with no assumed shared patient ID. DDI V–VI includes 207 cases and 48 malignant cases. The automated checklist evidence audit is a secondary measure. No invalid first answer is replaced.

### Individual scores in seed order

| Dataset | Metric | O 2027 | O 2028 | O 2029 | CVC 2027 | CVC 2028 | CVC 2029 | Paired changes in pp |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt_findings | pos_f1 | 61.98 | 61.84 | 60.74 | 57.75 | 57.24 | 57.48 | -4.22 / -4.60 / -3.26 |
| Derm7pt_findings | neg_spec | 89.21 | 89.93 | 89.88 | 93.42 | 94.00 | 93.03 | +4.21 / +4.07 / +3.15 |
| Derm7pt | acc | 74.94 | 74.94 | 76.20 | 76.20 | 74.43 | 73.42 | +1.27 / -0.51 / -2.78 |
| Derm7pt | bacc | 57.20 | 58.63 | 58.60 | 60.73 | 55.96 | 55.00 | +3.53 / -2.66 / -3.60 |
| Derm7pt | macro_f1 | 55.76 | 57.64 | 58.22 | 58.18 | 55.03 | 54.33 | +2.43 / -2.61 / -3.89 |
| Derm7pt | mal_sens | 60.40 | 65.35 | 63.37 | 62.38 | 61.39 | 63.37 | +1.98 / -3.96 / +0.00 |
| Diagnostic | correct_with_three | 41.01 | 39.49 | 39.24 | 55.19 | 53.92 | 53.16 | +14.18 / +14.43 / +13.92 |
| Diagnostic | true_present_coverage | 31.76 | 29.61 | 28.61 | 10.01 | 10.16 | 10.59 | -21.75 / -19.46 / -18.03 |
| Diagnostic | false_present_per_negative | 4.84 | 3.97 | 3.82 | 1.65 | 1.55 | 1.65 | -3.19 / -2.42 / -2.18 |
| SkinCon | pos_f1 | 62.85 | 63.08 | 62.16 | 62.85 | 62.56 | 62.47 | +0.01 / -0.52 / +0.31 |
| SkinCon | neg_spec | 94.42 | 94.42 | 94.05 | 94.36 | 94.25 | 94.27 | -0.06 / -0.17 / +0.22 |
| SkinCon_seen | pos_f1 | 65.59 | 65.86 | 64.97 | 65.56 | 65.29 | 65.19 | -0.04 / -0.57 / +0.22 |
| SkinCon_seen | neg_spec | 93.58 | 93.65 | 93.23 | 93.52 | 93.45 | 93.45 | -0.07 / -0.20 / +0.22 |
| SkinCon_unseen | pos_f1 | 28.28 | 30.10 | 28.91 | 29.01 | 30.29 | 29.48 | +0.73 / +0.19 / +0.57 |
| SkinCon_unseen | neg_spec | 97.44 | 97.18 | 97.01 | 97.41 | 97.14 | 97.23 | -0.03 / -0.05 / +0.22 |
| DDI | acc | 61.74 | 58.08 | 59.30 | 63.57 | 61.43 | 62.20 | +1.83 / +3.35 / +2.90 |
| DDI | bacc | 64.85 | 64.08 | 63.58 | 64.95 | 64.26 | 63.26 | +0.10 / +0.19 / -0.31 |
| DDI | mal_sens | 71.35 | 76.61 | 72.51 | 67.84 | 70.18 | 65.50 | -3.51 / -6.43 / -7.02 |
| DDI-V-VI | acc | 59.42 | 55.07 | 56.04 | 62.32 | 60.39 | 60.39 | +2.90 / +5.31 / +4.35 |
| DDI-V-VI | bacc | 59.04 | 57.67 | 56.11 | 58.02 | 56.03 | 56.76 | -1.02 / -1.63 / +0.65 |
| DDI-V-VI | mal_sens | 58.33 | 62.50 | 56.25 | 50.00 | 47.92 | 50.00 | -8.33 / -14.58 / -6.25 |
| Fitzpatrick17k | acc | 77.67 | 77.97 | 78.80 | 78.27 | 78.57 | 77.67 | +0.60 / +0.60 / -1.13 |
| Fitzpatrick17k | bacc | 77.67 | 77.97 | 78.80 | 78.27 | 78.57 | 77.67 | +0.60 / +0.60 / -1.13 |
| Fitzpatrick17k | mal_sens | 70.20 | 71.73 | 73.93 | 70.40 | 71.00 | 68.67 | +0.20 / -0.73 / -5.27 |
| MedThinkVQA | acc | 43.33 | 44.44 | 42.92 | 45.14 | 45.00 | 45.42 | +1.81 / +0.56 / +2.50 |
| IU-Xray | pos_f1 | 86.02 | 88.42 | 87.23 | 86.02 | 86.02 | 88.42 | +0.00 / -2.40 / +1.19 |
| IU-Xray | neg_spec | 99.64 | 99.64 | 99.64 | 99.64 | 99.64 | 99.64 | +0.00 / +0.00 / +0.00 |

### Invalid first answers

| Run | Derm7pt | Checklist | SkinCon | DDI | Fitzpatrick17k | MedThinkVQA | IU-Xray |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_outcome_acl_v2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| q9_cvc_acl_v4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| q9_outcome_acl_v4_s2028 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| q9_cvc_acl_v4_s2028 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| q9_outcome_acl_v4_s2029 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| q9_cvc_acl_v4_s2029 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

The 2027 Outcome arm is the untouched TASK-004 endpoint. The 2027 CVC arm and four new 2028–2029 policies are from TASK-005. All per-seed metrics match the original per-pair replays before rounding. The aggregate digest is 828c1e82c000c5cc088f237d4448fc343e323bd36f438ee39f181314460fb924.

### Stability of individual first answers

The six distinct final adapters share a single SFT initialization. A question changes if its extracted first label differs between any two training seeds for that same method, even if the net accuracy difference is zero. Pair differences list the numbers of changed decisions for 2027 vs 2028, 2027 vs 2029 and 2028 vs 2029. All different requires three distinct labels. Any invalid counts questions with an invalid first response in at least one stream. Invalid is its own response category.

| Dataset | Questions | Outcome changes | % | All different | By pair | Any invalid | CVC changes | % | All different | By pair | Any invalid |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt_findings | 2765 | 173 | 6.26 | 0 | 125/102/119 | 0 | 108 | 3.91 | 0 | 61/79/76 | 0 |
| Derm7pt | 395 | 31 | 7.85 | 0 | 19/23/20 | 1 | 34 | 8.61 | 1 | 18/30/21 | 0 |
| SkinCon | 31008 | 364 | 1.17 | 0 | 267/247/214 | 0 | 358 | 1.15 | 0 | 222/277/217 | 0 |
| DDI | 656 | 79 | 12.04 | 0 | 64/42/52 | 0 | 76 | 11.59 | 0 | 48/43/61 | 0 |
| DDI-V-VI | 207 | 28 | 13.53 | 0 | 21/15/20 | 0 | 25 | 12.08 | 0 | 18/14/18 | 0 |
| DDI-V-VI malignant | 48 | 8 | 16.67 | 0 | 4/5/7 | 0 | 4 | 8.33 | 0 | 3/2/3 | 0 |
| Fitzpatrick17k | 3000 | 277 | 9.23 | 0 | 185/178/191 | 0 | 221 | 7.37 | 0 | 135/134/173 | 0 |
| MedThinkVQA | 720 | 38 | 5.28 | 0 | 23/17/36 | 0 | 38 | 5.28 | 0 | 23/23/30 | 0 |
| IU-Xray | 607 | 2 | 0.33 | 0 | 2/1/1 | 0 | 2 | 0.33 | 0 | 0/2/2 | 0 |

These descriptive switch counts are question-level summaries. Checklist questions within a case can be correlated. Stability alone cannot establish correctness, especially when a policy repeatedly overlooks a positive finding.

### What supports Joint across seeds

| Seed | Method | Joint / 395 | Joint with a true positive | Joint on absences alone | Absences alone despite a positive | True present / 699 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| 2027 | Outcome | 162 | 56 | 106 | 24 | 222 |
| 2027 | CVC v4 | 218 | 31 | 187 | 86 | 70 |
| 2028 | Outcome | 156 | 47 | 109 | 23 | 207 |
| 2028 | CVC v4 | 213 | 31 | 182 | 86 | 71 |
| 2029 | Outcome | 155 | 42 | 113 | 24 | 200 |
| 2029 | CVC v4 | 210 | 32 | 178 | 82 | 74 |

Each row uses the same diagnostic answers as the main comparison. The two support columns partition Joint. The next column is a subset of the absence-only cases. The last column counts distinct positive criteria in all diagnostic traces, including traces with a wrong diagnosis. The partition was introduced after inspecting seed 2027 and was fixed before the 2028 and 2029 test runs.

### DDI V–VI sensitivity across matched training streams

Sensitivity was lower with CVC in all three matched streams. On the 48 malignant cases the mean paired change was -9.72 ± 4.34 points. The primary case and stream interval was [-20.74, +0.76] points. 7 distinct cases became new false negatives in at least two streams and 1 did so in all three. The two methods both missed 15 of the same cases in every stream. This is a descriptive check of repeated decisions on the same 48 cases.

| Stratum | Seed | Malignant | Outcome TP | CVC TP | Outcome FN | CVC FN | Recovered FN | New FN | Invalid Outcome | Invalid CVC | Change in pp |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| V-VI | 2027 | 48 | 28 | 24 | 20 | 24 | 2 | 6 | 0 | 0 | -8.33 |
| V-VI | 2028 | 48 | 30 | 23 | 18 | 25 | 1 | 8 | 0 | 0 | -14.58 |
| V-VI | 2029 | 48 | 27 | 24 | 21 | 24 | 2 | 5 | 0 | 0 | -6.25 |
| I-IV | 2027 | 123 | 94 | 92 | 29 | 31 | 4 | 6 | 0 | 0 | -1.63 |
| I-IV | 2028 | 123 | 101 | 97 | 22 | 26 | 2 | 6 | 0 | 0 | -3.25 |
| I-IV | 2029 | 123 | 97 | 88 | 26 | 35 | 1 | 10 | 0 | 0 | -7.32 |

The paired contrast uses the same seed for both methods. A recovered false negative changes from benign to malignant. A new false negative changes from malignant to benign. Invalid predictions reduce recall and are separate from explicit benign predictions. Each of the six transition matrices was reconciled with its original paired audit.

| Stratum | Event | No stream | One | Two | Three | At least two |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| V-VI | Outcome FN | 24 | 5 | 3 | 16 | 19 |
| V-VI | CVC FN | 22 | 1 | 3 | 22 | 25 |
| V-VI | Recovered FN | 46 | 0 | 1 | 1 | 2 |
| V-VI | New FN | 37 | 4 | 6 | 1 | 7 |
| I-IV | Outcome FN | 91 | 6 | 7 | 19 | 26 |
| I-IV | CVC FN | 86 | 7 | 5 | 25 | 30 |
| I-IV | Recovered FN | 118 | 3 | 2 | 0 | 2 |
| I-IV | New FN | 109 | 7 | 6 | 1 | 7 |

Each row partitions distinct malignant cases by the number of streams exhibiting the event. In V–VI, 0 cases changed in both directions across different seeds and 0 had at least one invalid prediction. These counts cannot be added across rows.

We additionally compared the change in V–VI sensitivity against the change in the disjoint I–IV group of 123 malignant cases. The mean change in this gap was -5.66 ± 6.27 points, with a paired case and stream interval of [-18.14, +6.57]. Negative values indicate a less favorable change in V–VI than in I–IV. This secondary comparison uses 10,000 resamples within tone strata, preserving all six labels for each case and resampling three seed pairs. It was requested after the 2027 comparison and before either extra CVC endpoint was evaluated. It cannot separate clinical case mix from other group differences.

### Did the credit balance persist across the three v4 policies?

| Seed | Observed | Aligned | Repeats | True present | True absent | False present | False absent | Paid errors present | Paid errors absent | All criteria held |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 2027 | 265861 | 265861 | 65 | +0.4372 | +0.4258 | -0.2595 | -0.2100 | 565/2019 (27.98%) | 613/5956 (10.29%) | False |
| 2028 | 266266 | 266266 | 70 | +0.4365 | +0.4252 | -0.2679 | -0.2072 | 599/2117 (28.29%) | 622/5904 (10.54%) | False |
| 2029 | 263189 | 263188 | 95 | +0.4349 | +0.4279 | -0.2742 | -0.2095 | 612/2156 (28.39%) | 629/5821 (10.81%) | False |

Each row uses 153,600 on-policy training responses from the fixed 600-update endpoint. One observation in the 2029 stream did not align. All credit statistics use only aligned receipt entries. Every repeated receipt concept receives −0.5. The four signed columns are mean credits. Paid errors count contradicted claims with positive rewards. Unlabelled observations do not enter any correctness statistic. The original thresholds were fitted only on archived v3 training receipts. Applying the same thresholds to new trajectories measures drift and does not trigger reselection. The [training diagnostics](TASK-005_on_policy.md) also separate initial claims and token-level process contributions.

## Distinguish absence-only success from positive support across all three pairs · 2026-12-17T16:29:09Z

The mean 14.18-point increase in Joint consists of a gain of 18.48 points on absence-only evidence and a loss of 4.30 points on traces containing a true positive. This direction held in all three paired comparisons. Joint alone would overstate the recovery of positive visual evidence.

| Diagnostic event | Outcome | CVC v4 | Change in count | Mean change in pp |
| --- | ---: | ---: | ---: | ---: |
| joint | 473 | 641 | 168 | +14.18 |
| joint_with_positive | 145 | 94 | -51 | -4.30 |
| joint_all_absent | 328 | 547 | 219 | +18.48 |
| joint_absent_despite_positive | 71 | 254 | 183 | +15.44 |

Counts sum three streams of 395 questions. Each stream reuses the same cases, so the totals do not represent 1,185 independent observations. The last row is a subset of absence-only traces. The prespecified success criterion still applies unchanged. These are secondary counts.

The 190-row replay matched all first answers, nested voting and training evidence available for those rows. It validated 368 generation shards, 469,812 first responses across both prompt styles and 35,680 test draws. None of the six policies newly added to TASK-005 required a constrained retry. In the separate three-pair analysis the archived 2027 Outcome comparator contributed one invalid first Derm7pt answer. That error stays in the denominator.

We traced the sole discrepancy between observed and aligned training counts to update 533 of the 2029 CVC run. It recorded 420 parsed tags and 419 aligned entries. All receipt counts agree with the training history. The stored counts alone cannot identify the exact reason for the unaligned tag. The report does not impute a reward.

The 27-row LaTeX table matched all 216 printed numbers in order. The figure shows 13 paired changes with matching case and stream intervals. Rendered files remain on the server.

| Local artifact | SHA-256 |
| --- | ---: |
| /225045038/CausalDDx/outputs/v4/tables/seeds.tex | bf7c9bf95d60ba15b9b6ebac3baeec7e862c61d75eed9d3f4e89b5dd5e850243 |
| /225045038/CausalDDx/outputs/v4/tables/tab_seeds.pdf | 0e798845f7d468ce197488ac8dd13ed2e9ebaeb0692bc0d8f7a04d2645c51cc8 |
| /225045038/CausalDDx/outputs/v4/figures/stability.pdf | a4da934c85f41a04a649d259ac38fa37d82796fa01fad244b26efa076e5ce25f |
| /225045038/CausalDDx/outputs/v4/ledger_seeds.json | 7ae4549d29fc26dfe7f72656b4559015766fdbad44166226661517a41084642f |
