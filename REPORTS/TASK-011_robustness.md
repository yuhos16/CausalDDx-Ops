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
