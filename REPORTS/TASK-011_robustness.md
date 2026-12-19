# TASK-011 · Specify image exclusion and historical vote sensitivity checks

## Specify image exclusion and historical vote sensitivity checks · 2026-12-18T22:53:17Z

The first extended clinical job is generating answers. No extended endpoints have entered the ledger. The original 600-update results and development choices are known. These exploratory checks will quantify how the locked contrasts depend on previously flagged images and the historical blind voting weights. The official estimates remain primary. No update, prompt, coefficient, checkpoint or decision rule can be chosen by these comparisons.

### Training budget

Use the pre-existing Derm7pt conservative mask. It drops whole cases flagged against earlier training, official training or validation images and retains 342 of 395 cases. Use the original restricted SkinCon inventory of 602 of 646 images with all 48 findings. These flags include potential matches. They neither verify patient independence nor demonstrate that a flagged case reached training. Reuse identical exclusions across all six fixed policies within each backbone. Recompute Derm7pt balanced accuracy and melanoma sensitivity, and positive F1 and specificity for both sets of finding questions. Report the matched CausalDDx minus Outcome gap at each budget, plus the change in each gap at 1,200 and 1,800 relative to 600. Preserve the original class stratification for diagnosis and complete lesion or image-content groups for questions.

### Verification

At each admitted policy budget replay the locked differential rule, direct prior and 16-draw CausalDDx verification at both temperatures. As a separate sensitivity, use the pre-existing vote coefficients from the 573-case image screen on the same 16 draws. Qwen is unchanged. The MedGemma flip coefficient changes from 0.5 to 0. No further fitting occurs. Compare hypothesis verification to the prior and each of the four votes. Compare each archived vote with its screened counterpart. Include all official cases on both panels and the same 342-case Derm7pt restriction. Stratify by diagnosis or option letter. Use Derm7pt balanced accuracy and melanoma sensitivity and MedThinkVQA accuracy. Retain rescue and harm counts against the common reference labels.

Use 10,000 paired case or group bootstrap samples with seed 2027 per comparison family. The 95% percentile intervals are descriptive and unadjusted. Count unparsed predictions as errors. Report every planned cell even when coefficients or predictions coincide. This CPU replay adds no leaderboard entries and cannot change the three selected inference budgets.

The two inclusion locks have SHA-256 46c9ba6aed5a7687dd6da1b9a492feae9fdfedc15403d4c4fd00567e5a03f189 and b4f0d1ca77e7be97cee798fd23b613f3d4b9dd83873f61e29a99a0c5b49fdcca. The historical development sensitivity has SHA-256 5dfd590e49aff0e1309b3e4082658d8a546463b16c7f85177122e1e6bec2e38f. The policy selection has SHA-256 073020f9d1a6f923f71506fb399f10a708add8b3445b73b9cc8270ed90438527.

## Repeat fixed training contrasts after whole-image exclusions · 2026-12-19T00:42:09Z

Applying the frozen image exclusions changed the 36 matched gaps by at most 1.14 percentage points. In the restricted sets, 23 of 36 gap intervals and 13 of 24 intervals on changes in the gap excluded zero. This is a sensitivity check on overlapping samples. Neither count represents independent replication.

### Matched policy gaps

Each gap subtracts Outcome-GRPO from CausalDDx. Official gaps refer to all 395 Derm7pt cases or all 646 SkinCon images. Restricted columns cover 342 Derm7pt diagnoses and their 2,394 checklist questions, or all 28,896 queries on the retained 602 SkinCon images in 600 content groups. Rates are percentages. Paired gaps with 95% intervals are in percentage points.

| Family | Panel | Measure | Updates | Official gap | Restricted Outcome | Restricted CausalDDx | Restricted gap |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | BAcc | 600 | +3.53 | 58.62 | 61.44 | +2.82 [+0.10, +5.66] |
| q9 | Derm7pt | BAcc | 1200 | -0.74 | 60.19 | 59.69 | -0.50 [-3.17, +2.72] |
| q9 | Derm7pt | BAcc | 1800 | +0.02 | 60.84 | 61.18 | +0.34 [-3.80, +4.40] |
| q9 | Derm7pt | Melanoma sensitivity | 600 | +1.98 | 62.22 | 64.44 | +2.22 [-2.22, +6.67] |
| q9 | Derm7pt | Melanoma sensitivity | 1200 | -3.96 | 62.22 | 58.89 | -3.33 [-8.89, +1.11] |
| q9 | Derm7pt | Melanoma sensitivity | 1800 | +1.98 | 62.22 | 64.44 | +2.22 [-2.22, +6.67] |
| q9 | Checklist | Positive F1 | 600 | -4.22 | 62.20 | 58.61 | -3.59 [-6.12, -1.26] |
| q9 | Checklist | Positive F1 | 1200 | -7.64 | 63.35 | 56.62 | -6.72 [-9.85, -3.82] |
| q9 | Checklist | Positive F1 | 1800 | -6.12 | 63.12 | 57.78 | -5.34 [-8.25, -2.60] |
| q9 | Checklist | Specificity | 600 | +4.21 | 89.44 | 93.43 | +3.99 [+2.99, +5.08] |
| q9 | Checklist | Specificity | 1200 | +5.13 | 89.78 | 94.66 | +4.89 [+3.81, +6.03] |
| q9 | Checklist | Specificity | 1800 | +4.70 | 90.39 | 94.94 | +4.55 [+3.47, +5.72] |
| q9 | SkinCon | Positive F1 | 600 | +0.01 | 62.78 | 62.57 | -0.21 [-0.65, +0.24] |
| q9 | SkinCon | Positive F1 | 1200 | +0.68 | 62.77 | 63.48 | +0.72 [+0.22, +1.23] |
| q9 | SkinCon | Positive F1 | 1800 | -1.42 | 64.36 | 62.82 | -1.54 [-2.21, -0.85] |
| q9 | SkinCon | Specificity | 600 | -0.06 | 94.46 | 94.37 | -0.09 [-0.19, +0.00] |
| q9 | SkinCon | Specificity | 1200 | +0.22 | 94.33 | 94.55 | +0.22 [+0.12, +0.33] |
| q9 | SkinCon | Specificity | 1800 | -0.73 | 95.09 | 94.33 | -0.76 [-0.91, -0.62] |
| mg4 | Derm7pt | BAcc | 600 | +4.26 | 55.60 | 59.96 | +4.35 [-2.21, +11.05] |
| mg4 | Derm7pt | BAcc | 1200 | +3.17 | 53.85 | 55.88 | +2.03 [-4.33, +8.35] |
| mg4 | Derm7pt | BAcc | 1800 | +2.90 | 56.81 | 59.11 | +2.30 [-3.78, +8.44] |
| mg4 | Derm7pt | Melanoma sensitivity | 600 | +4.95 | 52.22 | 56.67 | +4.44 [+0.00, +10.00] |
| mg4 | Derm7pt | Melanoma sensitivity | 1200 | +5.94 | 50.00 | 55.56 | +5.56 [+0.00, +11.11] |
| mg4 | Derm7pt | Melanoma sensitivity | 1800 | -6.93 | 56.67 | 50.00 | -6.67 [-12.22, -2.22] |
| mg4 | Checklist | Positive F1 | 600 | -1.87 | 53.88 | 51.54 | -2.34 [-4.59, -0.21] |
| mg4 | Checklist | Positive F1 | 1200 | +0.66 | 53.45 | 54.20 | +0.75 [-2.15, +3.47] |
| mg4 | Checklist | Positive F1 | 1800 | -5.69 | 53.06 | 47.76 | -5.30 [-8.38, -2.48] |
| mg4 | Checklist | Specificity | 600 | +1.45 | 91.07 | 92.42 | +1.35 [+0.55, +2.20] |
| mg4 | Checklist | Specificity | 1200 | -1.65 | 93.37 | 91.57 | -1.80 [-3.04, -0.61] |
| mg4 | Checklist | Specificity | 1800 | +2.42 | 92.02 | 94.38 | +2.36 [+1.41, +3.32] |
| mg4 | SkinCon | Positive F1 | 600 | -10.15 | 59.70 | 49.59 | -10.11 [-10.93, -9.30] |
| mg4 | SkinCon | Positive F1 | 1200 | -6.89 | 62.85 | 55.89 | -6.96 [-7.82, -6.12] |
| mg4 | SkinCon | Positive F1 | 1800 | -2.74 | 58.16 | 55.41 | -2.75 [-3.49, -2.01] |
| mg4 | SkinCon | Specificity | 600 | -4.32 | 93.52 | 89.24 | -4.28 [-4.55, -4.01] |
| mg4 | SkinCon | Specificity | 1200 | -2.54 | 95.00 | 92.48 | -2.52 [-2.74, -2.30] |
| mg4 | SkinCon | Specificity | 1800 | -1.22 | 93.14 | 91.94 | -1.20 [-1.40, -0.99] |

### Change in the gap since 600 updates

For each measure the same draw supplies all six policies. A positive difference indicates the gap moved in favor of CausalDDx. These exploratory intervals retain the original unit of analysis without the multiple-comparison adjustment in the primary budget study.

| Family | Panel | Measure | Updates | Official change | Restricted change |
| --- | --- | --- | ---: | ---: | ---: |
| q9 | Derm7pt | BAcc | 1200 | -4.27 | -3.32 [-6.77, +0.60] |
| q9 | Derm7pt | BAcc | 1800 | -3.51 | -2.48 [-7.25, +2.02] |
| q9 | Derm7pt | Melanoma sensitivity | 1200 | -5.94 | -5.56 [-12.22, +0.00] |
| q9 | Derm7pt | Melanoma sensitivity | 1800 | +0.00 | +0.00 [-4.44, +4.44] |
| q9 | Checklist | Positive F1 | 1200 | -3.41 | -3.13 [-5.79, -0.57] |
| q9 | Checklist | Positive F1 | 1800 | -1.90 | -1.75 [-4.14, +0.60] |
| q9 | Checklist | Specificity | 1200 | +0.92 | +0.90 [-0.17, +1.96] |
| q9 | Checklist | Specificity | 1800 | +0.48 | +0.56 [-0.57, +1.71] |
| q9 | SkinCon | Positive F1 | 1200 | +0.68 | +0.93 [+0.39, +1.47] |
| q9 | SkinCon | Positive F1 | 1800 | -1.43 | -1.33 [-2.06, -0.57] |
| q9 | SkinCon | Specificity | 1200 | +0.28 | +0.31 [+0.18, +0.44] |
| q9 | SkinCon | Specificity | 1800 | -0.68 | -0.67 [-0.84, -0.51] |
| mg4 | Derm7pt | BAcc | 1200 | -1.09 | -2.33 [-9.67, +4.88] |
| mg4 | Derm7pt | BAcc | 1800 | -1.36 | -2.06 [-11.66, +7.46] |
| mg4 | Derm7pt | Melanoma sensitivity | 1200 | +0.99 | +1.11 [-3.33, +5.56] |
| mg4 | Derm7pt | Melanoma sensitivity | 1800 | -11.88 | -11.11 [-18.89, -4.44] |
| mg4 | Checklist | Positive F1 | 1200 | +2.54 | +3.08 [+0.24, +5.92] |
| mg4 | Checklist | Positive F1 | 1800 | -3.82 | -2.96 [-6.00, -0.15] |
| mg4 | Checklist | Specificity | 1200 | -3.10 | -3.15 [-4.47, -1.88] |
| mg4 | Checklist | Specificity | 1800 | +0.97 | +1.01 [+0.00, +2.01] |
| mg4 | SkinCon | Positive F1 | 1200 | +3.27 | +3.15 [+2.28, +4.02] |
| mg4 | SkinCon | Positive F1 | 1800 | +7.41 | +7.36 [+6.49, +8.22] |
| mg4 | SkinCon | Specificity | 1200 | +1.77 | +1.76 [+1.51, +2.02] |
| mg4 | SkinCon | Specificity | 1800 | +3.09 | +3.08 [+2.80, +3.36] |

All intervals use 10,000 paired draws with seed 2027. No adjustment applies to these exploratory checks. Inclusion is fixed from image IDs and the archived input reviews. Patient independence cannot be verified. The primary result receipt is 0d44aad8738faed17603e0e04c1bd4766c86b84cbab23c0696a433b28c330ede. The restricted replay is 2c9d88542492d347f150ef6780feb4b22037b5cb9927557276cd6ef8bb1d93b8. Two passes reproduced the same values. No leaderboard rows or evaluation settings changed.

## Compare fixed verification decisions under the archived development screen · 2026-12-19T04:52:56Z

The historical development screen left Qwen decisions identical. On MedGemma, replacing the archived flip weight of 0.5 by its previously recorded screened value of zero changed 9 of 4,460 official verification decisions. That rescued 3 wrong answers and lost 4 correct ones. These are decisions pooled across two temperatures and the admitted budgets. The same cases recur. No labels enter the weight choice and no weights were fitted during this replay.

### Fixed decisions

Temperatures refer to 16 draws and the CausalDDx voter. The screened variant uses the earlier development screen. Candidate verification and the prior are held fixed across both versions of the blind vote. A row of 342 diagnoses applies the historical conservative Derm7pt image exclusions to all six rules. Rates are percentages.

| Family | Updates | Panel | Cases | Rule | BAcc | Mel. sens. | Accuracy |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | 600 | Derm7pt | 395 | Prior | 58.28 | 66.34 | — |
| q9 | 600 | Derm7pt | 395 | Hypothesis | 59.21 | 64.36 | — |
| q9 | 600 | Derm7pt | 395 | T0.8 | 58.26 | 62.38 | — |
| q9 | 600 | Derm7pt | 395 | T1.1 | 59.22 | 61.39 | — |
| q9 | 600 | Derm7pt | 395 | Screened T0.8 | 58.26 | 62.38 | — |
| q9 | 600 | Derm7pt | 395 | Screened T1.1 | 59.22 | 61.39 | — |
| q9 | 600 | Derm7pt | 342 | Prior | 59.85 | 67.78 | — |
| q9 | 600 | Derm7pt | 342 | Hypothesis | 60.87 | 65.56 | — |
| q9 | 600 | Derm7pt | 342 | T0.8 | 59.48 | 64.44 | — |
| q9 | 600 | Derm7pt | 342 | T1.1 | 60.51 | 63.33 | — |
| q9 | 600 | Derm7pt | 342 | Screened T0.8 | 59.48 | 64.44 | — |
| q9 | 600 | Derm7pt | 342 | Screened T1.1 | 60.51 | 63.33 | — |
| q9 | 600 | MedThinkVQA | 720 | Prior | — | — | 40.00 |
| q9 | 600 | MedThinkVQA | 720 | Hypothesis | — | — | 39.86 |
| q9 | 600 | MedThinkVQA | 720 | T0.8 | — | — | 44.86 |
| q9 | 600 | MedThinkVQA | 720 | T1.1 | — | — | 45.28 |
| q9 | 600 | MedThinkVQA | 720 | Screened T0.8 | — | — | 44.86 |
| q9 | 600 | MedThinkVQA | 720 | Screened T1.1 | — | — | 45.28 |
| mg4 | 600 | Derm7pt | 395 | Prior | 45.82 | 74.26 | — |
| mg4 | 600 | Derm7pt | 395 | Hypothesis | 45.82 | 74.26 | — |
| mg4 | 600 | Derm7pt | 395 | T0.8 | 59.38 | 57.43 | — |
| mg4 | 600 | Derm7pt | 395 | T1.1 | 57.42 | 57.43 | — |
| mg4 | 600 | Derm7pt | 395 | Screened T0.8 | 59.38 | 57.43 | — |
| mg4 | 600 | Derm7pt | 395 | Screened T1.1 | 57.42 | 57.43 | — |
| mg4 | 600 | Derm7pt | 342 | Prior | 44.80 | 73.33 | — |
| mg4 | 600 | Derm7pt | 342 | Hypothesis | 44.80 | 73.33 | — |
| mg4 | 600 | Derm7pt | 342 | T0.8 | 59.53 | 56.67 | — |
| mg4 | 600 | Derm7pt | 342 | T1.1 | 57.30 | 56.67 | — |
| mg4 | 600 | Derm7pt | 342 | Screened T0.8 | 59.53 | 56.67 | — |
| mg4 | 600 | Derm7pt | 342 | Screened T1.1 | 57.30 | 56.67 | — |
| mg4 | 600 | MedThinkVQA | 720 | Prior | — | — | 41.67 |
| mg4 | 600 | MedThinkVQA | 720 | Hypothesis | — | — | 41.67 |
| mg4 | 600 | MedThinkVQA | 720 | T0.8 | — | — | 44.72 |
| mg4 | 600 | MedThinkVQA | 720 | T1.1 | — | — | 44.44 |
| mg4 | 600 | MedThinkVQA | 720 | Screened T0.8 | — | — | 44.86 |
| mg4 | 600 | MedThinkVQA | 720 | Screened T1.1 | — | — | 44.44 |
| mg4 | 1200 | Derm7pt | 395 | Prior | 43.72 | 71.29 | — |
| mg4 | 1200 | Derm7pt | 395 | Hypothesis | 44.22 | 71.29 | — |
| mg4 | 1200 | Derm7pt | 395 | T0.8 | 55.63 | 56.44 | — |
| mg4 | 1200 | Derm7pt | 395 | T1.1 | 55.73 | 57.43 | — |
| mg4 | 1200 | Derm7pt | 395 | Screened T0.8 | 55.63 | 56.44 | — |
| mg4 | 1200 | Derm7pt | 395 | Screened T1.1 | 55.73 | 57.43 | — |
| mg4 | 1200 | Derm7pt | 342 | Prior | 42.72 | 70.00 | — |
| mg4 | 1200 | Derm7pt | 342 | Hypothesis | 43.26 | 70.00 | — |
| mg4 | 1200 | Derm7pt | 342 | T0.8 | 55.17 | 55.56 | — |
| mg4 | 1200 | Derm7pt | 342 | T1.1 | 55.28 | 56.67 | — |
| mg4 | 1200 | Derm7pt | 342 | Screened T0.8 | 55.17 | 55.56 | — |
| mg4 | 1200 | Derm7pt | 342 | Screened T1.1 | 55.28 | 56.67 | — |
| mg4 | 1200 | MedThinkVQA | 720 | Prior | — | — | 41.25 |
| mg4 | 1200 | MedThinkVQA | 720 | Hypothesis | — | — | 41.25 |
| mg4 | 1200 | MedThinkVQA | 720 | T0.8 | — | — | 44.17 |
| mg4 | 1200 | MedThinkVQA | 720 | T1.1 | — | — | 43.19 |
| mg4 | 1200 | MedThinkVQA | 720 | Screened T0.8 | — | — | 44.17 |
| mg4 | 1200 | MedThinkVQA | 720 | Screened T1.1 | — | — | 42.92 |

### Paired contrasts

Gains subtract the named comparator. Rescue and harm count transitions into and out of a correct answer. Changed also counts wrong-to-wrong switches. Paired 95% intervals are in percentage points. The two Derm7pt samples overlap.

| Family | Updates | Panel | Cases | Difference | Rescue | Harm | Changed | BAcc | Mel. sens. | Accuracy |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | 600 | Derm7pt | 395 | Hypothesis minus Prior | 4 | 2 | 9 | +0.93 [-0.61, +3.33] | -1.98 [-4.95, +0.00] | — |
| q9 | 600 | Derm7pt | 395 | Hypothesis minus T0.8 | 10 | 20 | 35 | +0.95 [-3.98, +5.74] | +1.98 [-1.98, +5.94] | — |
| q9 | 600 | Derm7pt | 395 | Hypothesis minus T1.1 | 11 | 20 | 36 | -0.01 [-5.47, +5.25] | +2.97 [-0.99, +6.93] | — |
| q9 | 600 | Derm7pt | 395 | Hypothesis minus Screened T0.8 | 10 | 20 | 35 | +0.95 [-3.98, +5.74] | +1.98 [-1.98, +5.94] | — |
| q9 | 600 | Derm7pt | 395 | Hypothesis minus Screened T1.1 | 11 | 20 | 36 | -0.01 [-5.47, +5.25] | +2.97 [-0.99, +6.93] | — |
| q9 | 600 | Derm7pt | 395 | Screened T0.8 minus T0.8 | 0 | 0 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | — |
| q9 | 600 | Derm7pt | 395 | Screened T1.1 minus T1.1 | 0 | 0 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | — |
| q9 | 600 | Derm7pt | 342 | Hypothesis minus Prior | 3 | 2 | 8 | +1.02 [-0.78, +3.75] | -2.22 [-5.56, +0.00] | — |
| q9 | 600 | Derm7pt | 342 | Hypothesis minus T0.8 | 9 | 17 | 31 | +1.39 [-3.98, +6.54] | +1.11 [-2.22, +5.56] | — |
| q9 | 600 | Derm7pt | 342 | Hypothesis minus T1.1 | 10 | 18 | 33 | +0.37 [-5.44, +5.92] | +2.22 [-2.22, +6.67] | — |
| q9 | 600 | Derm7pt | 342 | Hypothesis minus Screened T0.8 | 9 | 17 | 31 | +1.39 [-3.98, +6.54] | +1.11 [-2.22, +5.56] | — |
| q9 | 600 | Derm7pt | 342 | Hypothesis minus Screened T1.1 | 10 | 18 | 33 | +0.37 [-5.44, +5.92] | +2.22 [-2.22, +6.67] | — |
| q9 | 600 | Derm7pt | 342 | Screened T0.8 minus T0.8 | 0 | 0 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | — |
| q9 | 600 | Derm7pt | 342 | Screened T1.1 minus T1.1 | 0 | 0 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | — |
| q9 | 600 | MedThinkVQA | 720 | Hypothesis minus Prior | 5 | 6 | 17 | — | — | -0.14 [-1.11, +0.69] |
| q9 | 600 | MedThinkVQA | 720 | Hypothesis minus T0.8 | 30 | 66 | 178 | — | — | -5.00 [-7.50, -2.50] |
| q9 | 600 | MedThinkVQA | 720 | Hypothesis minus T1.1 | 27 | 66 | 171 | — | — | -5.42 [-7.92, -2.92] |
| q9 | 600 | MedThinkVQA | 720 | Hypothesis minus Screened T0.8 | 30 | 66 | 178 | — | — | -5.00 [-7.50, -2.50] |
| q9 | 600 | MedThinkVQA | 720 | Hypothesis minus Screened T1.1 | 27 | 66 | 171 | — | — | -5.42 [-7.92, -2.92] |
| q9 | 600 | MedThinkVQA | 720 | Screened T0.8 minus T0.8 | 0 | 0 | 0 | — | — | +0.00 [+0.00, +0.00] |
| q9 | 600 | MedThinkVQA | 720 | Screened T1.1 minus T1.1 | 0 | 0 | 0 | — | — | +0.00 [+0.00, +0.00] |
| mg4 | 600 | Derm7pt | 395 | Hypothesis minus Prior | 0 | 0 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | — |
| mg4 | 600 | Derm7pt | 395 | Hypothesis minus T0.8 | 28 | 116 | 160 | -13.57 [-21.25, -6.02] | +16.83 [+8.91, +25.74] | — |
| mg4 | 600 | Derm7pt | 395 | Hypothesis minus T1.1 | 30 | 116 | 163 | -11.61 [-19.26, -4.15] | +16.83 [+8.91, +25.74] | — |
| mg4 | 600 | Derm7pt | 395 | Hypothesis minus Screened T0.8 | 28 | 116 | 161 | -13.57 [-21.25, -6.02] | +16.83 [+8.91, +25.74] | — |
| mg4 | 600 | Derm7pt | 395 | Hypothesis minus Screened T1.1 | 30 | 116 | 163 | -11.61 [-19.26, -4.15] | +16.83 [+8.91, +25.74] | — |
| mg4 | 600 | Derm7pt | 395 | Screened T0.8 minus T0.8 | 0 | 0 | 1 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | — |
| mg4 | 600 | Derm7pt | 395 | Screened T1.1 minus T1.1 | 0 | 0 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | — |
| mg4 | 600 | Derm7pt | 342 | Hypothesis minus Prior | 0 | 0 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | — |
| mg4 | 600 | Derm7pt | 342 | Hypothesis minus T0.8 | 24 | 100 | 137 | -14.72 [-22.77, -7.07] | +16.67 [+7.78, +25.56] | — |
| mg4 | 600 | Derm7pt | 342 | Hypothesis minus T1.1 | 26 | 100 | 140 | -12.50 [-20.48, -4.85] | +16.67 [+7.78, +25.56] | — |
| mg4 | 600 | Derm7pt | 342 | Hypothesis minus Screened T0.8 | 24 | 100 | 138 | -14.72 [-22.77, -7.07] | +16.67 [+7.78, +25.56] | — |
| mg4 | 600 | Derm7pt | 342 | Hypothesis minus Screened T1.1 | 26 | 100 | 140 | -12.50 [-20.48, -4.85] | +16.67 [+7.78, +25.56] | — |
| mg4 | 600 | Derm7pt | 342 | Screened T0.8 minus T0.8 | 0 | 0 | 1 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | — |
| mg4 | 600 | Derm7pt | 342 | Screened T1.1 minus T1.1 | 0 | 0 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | — |
| mg4 | 600 | MedThinkVQA | 720 | Hypothesis minus Prior | 0 | 0 | 0 | — | — | +0.00 [+0.00, +0.00] |
| mg4 | 600 | MedThinkVQA | 720 | Hypothesis minus T0.8 | 54 | 76 | 208 | — | — | -3.06 [-6.11, +0.00] |
| mg4 | 600 | MedThinkVQA | 720 | Hypothesis minus T1.1 | 55 | 75 | 206 | — | — | -2.78 [-5.83, +0.28] |
| mg4 | 600 | MedThinkVQA | 720 | Hypothesis minus Screened T0.8 | 53 | 76 | 207 | — | — | -3.19 [-6.11, -0.27] |
| mg4 | 600 | MedThinkVQA | 720 | Hypothesis minus Screened T1.1 | 56 | 76 | 207 | — | — | -2.78 [-5.83, +0.28] |
| mg4 | 600 | MedThinkVQA | 720 | Screened T0.8 minus T0.8 | 1 | 0 | 1 | — | — | +0.14 [+0.00, +0.42] |
| mg4 | 600 | MedThinkVQA | 720 | Screened T1.1 minus T1.1 | 1 | 1 | 3 | — | — | +0.00 [-0.42, +0.42] |
| mg4 | 1200 | Derm7pt | 395 | Hypothesis minus Prior | 1 | 0 | 2 | +0.50 [+0.00, +1.50] | +0.00 [+0.00, +0.00] | — |
| mg4 | 1200 | Derm7pt | 395 | Hypothesis minus T0.8 | 30 | 122 | 170 | -11.41 [-19.19, -3.97] | +14.85 [+6.93, +22.77] | — |
| mg4 | 1200 | Derm7pt | 395 | Hypothesis minus T1.1 | 30 | 122 | 169 | -11.51 [-19.26, -3.99] | +13.86 [+4.95, +22.77] | — |
| mg4 | 1200 | Derm7pt | 395 | Hypothesis minus Screened T0.8 | 30 | 122 | 170 | -11.41 [-19.19, -3.97] | +14.85 [+6.93, +22.77] | — |
| mg4 | 1200 | Derm7pt | 395 | Hypothesis minus Screened T1.1 | 30 | 122 | 169 | -11.51 [-19.26, -3.99] | +13.86 [+4.95, +22.77] | — |
| mg4 | 1200 | Derm7pt | 395 | Screened T0.8 minus T0.8 | 0 | 0 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | — |
| mg4 | 1200 | Derm7pt | 395 | Screened T1.1 minus T1.1 | 0 | 0 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | — |
| mg4 | 1200 | Derm7pt | 342 | Hypothesis minus Prior | 1 | 0 | 2 | +0.54 [+0.00, +1.62] | +0.00 [+0.00, +0.00] | — |
| mg4 | 1200 | Derm7pt | 342 | Hypothesis minus T0.8 | 26 | 103 | 144 | -11.91 [-19.88, -4.36] | +14.44 [+5.56, +23.33] | — |
| mg4 | 1200 | Derm7pt | 342 | Hypothesis minus T1.1 | 26 | 103 | 143 | -12.03 [-19.96, -4.50] | +13.33 [+4.44, +23.33] | — |
| mg4 | 1200 | Derm7pt | 342 | Hypothesis minus Screened T0.8 | 26 | 103 | 144 | -11.91 [-19.88, -4.36] | +14.44 [+5.56, +23.33] | — |
| mg4 | 1200 | Derm7pt | 342 | Hypothesis minus Screened T1.1 | 26 | 103 | 143 | -12.03 [-19.96, -4.50] | +13.33 [+4.44, +23.33] | — |
| mg4 | 1200 | Derm7pt | 342 | Screened T0.8 minus T0.8 | 0 | 0 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | — |
| mg4 | 1200 | Derm7pt | 342 | Screened T1.1 minus T1.1 | 0 | 0 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | — |
| mg4 | 1200 | MedThinkVQA | 720 | Hypothesis minus Prior | 3 | 3 | 7 | — | — | +0.00 [-0.69, +0.69] |
| mg4 | 1200 | MedThinkVQA | 720 | Hypothesis minus T0.8 | 59 | 80 | 207 | — | — | -2.92 [-6.11, +0.28] |
| mg4 | 1200 | MedThinkVQA | 720 | Hypothesis minus T1.1 | 61 | 75 | 208 | — | — | -1.94 [-5.14, +1.25] |
| mg4 | 1200 | MedThinkVQA | 720 | Hypothesis minus Screened T0.8 | 60 | 81 | 209 | — | — | -2.92 [-6.11, +0.28] |
| mg4 | 1200 | MedThinkVQA | 720 | Hypothesis minus Screened T1.1 | 63 | 75 | 210 | — | — | -1.67 [-4.86, +1.53] |
| mg4 | 1200 | MedThinkVQA | 720 | Screened T0.8 minus T0.8 | 1 | 1 | 2 | — | — | +0.00 [-0.42, +0.42] |
| mg4 | 1200 | MedThinkVQA | 720 | Screened T1.1 minus T1.1 | 0 | 2 | 2 | — | — | -0.28 [-0.69, +0.00] |

All intervals use 10,000 paired draws with seed 2027. No adjustment applies to these exploratory checks. Inclusion is fixed from image IDs and the archived input reviews. Patient independence cannot be verified. The primary result receipt is 6b091856ac3f91bf82a490188f8a1d96eedecebfe9f9478c509194e093eabe12. The restricted replay is 20fd6bb335346950b9f8bb3c6d69bd947dd7e208d4c3ff0b3052f76bf592f2d6. Two passes reproduced the same values. No leaderboard rows or evaluation settings changed.
