# TASK-011 · Specify image exclusion and historical vote sensitivity checks

## Specify image exclusion and historical vote sensitivity checks · 2026-12-18T22:53:17Z

The first extended clinical job is generating answers. No extended endpoints have entered the ledger. The original 600-update results and development choices are known. These exploratory checks will quantify how the locked contrasts depend on previously flagged images and the historical blind voting weights. The official estimates remain primary. No update, prompt, coefficient, checkpoint or decision rule can be chosen by these comparisons.

### Training budget

Use the pre-existing Derm7pt conservative mask. It drops whole cases flagged against earlier training, official training or validation images and retains 342 of 395 cases. Use the original restricted SkinCon inventory of 602 of 646 images with all 48 findings. These flags include potential matches. They neither verify patient independence nor demonstrate that a flagged case reached training. Reuse identical exclusions across all six fixed policies within each backbone. Recompute Derm7pt balanced accuracy and melanoma sensitivity, and positive F1 and specificity for both sets of finding questions. Report the matched CausalDDx minus Outcome gap at each budget, plus the change in each gap at 1,200 and 1,800 relative to 600. Preserve the original class stratification for diagnosis and complete lesion or image-content groups for questions.

### Verification

At each admitted policy budget replay the locked differential rule, direct prior and 16-draw CausalDDx verification at both temperatures. As a separate sensitivity, use the pre-existing vote coefficients from the 573-case image screen on the same 16 draws. Qwen is unchanged. The MedGemma flip coefficient changes from 0.5 to 0. No further fitting occurs. Compare hypothesis verification to the prior and each of the four votes. Compare each archived vote with its screened counterpart. Include all official cases on both panels and the same 342-case Derm7pt restriction. Stratify by diagnosis or option letter. Use Derm7pt balanced accuracy and melanoma sensitivity and MedThinkVQA accuracy. Retain rescue and harm counts against the common reference labels.

Use 10,000 paired case or group bootstrap samples with seed 2027 per comparison family. The 95% percentile intervals are descriptive and unadjusted. Count unparsed predictions as errors. Report every planned cell even when coefficients or predictions coincide. This CPU replay adds no leaderboard entries and cannot change the three selected inference budgets.

The two inclusion locks have SHA-256 46c9ba6aed5a7687dd6da1b9a492feae9fdfedc15403d4c4fd00567e5a03f189 and b4f0d1ca77e7be97cee798fd23b613f3d4b9dd83873f61e29a99a0c5b49fdcca. The historical development sensitivity has SHA-256 5dfd590e49aff0e1309b3e4082658d8a546463b16c7f85177122e1e6bec2e38f. The policy selection has SHA-256 073020f9d1a6f923f71506fb399f10a708add8b3445b73b9cc8270ed90438527.
