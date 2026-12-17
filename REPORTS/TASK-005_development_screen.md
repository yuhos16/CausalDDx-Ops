# TASK-005 · Lock development exclusions and check prior model and voting choices

## Lock development exclusions and check prior model and voting choices · 2026-12-17T19:53:57Z

After the additional input screen, both supervised starting points remain at update 2,643. Pilot A and the false-negative cost of 0.5 also survive. The Qwen vote stays fixed. On MedGemma, at least two settings tie on the retained development data and the original tie rule now prefers zero flip weight. Only this voting choice changes. No held-out labels or clinical outcomes entered these calculations.

### Development eligibility locked before rescoring

From 697 development cases we excluded 101 flagged by perceptual hash alone and 23 flagged by geometric support alone. In total 132 images met the union rule and all views of affected cases were withheld from selection. The 573 retained questions cover 181 Derm7pt cases, 301 SkinCon cases and 91 IU-Xray studies. In particular, the 101 IU-Xray exclusions are conservative similarity flags without geometric confirmation. This sample shift limits interpretation. A separate complete reconstruction reproduced the mask before any new selection score was computed. All official test examples stay in place.

| Model | Candidate step | Derm7pt BAcc % | Retained |
| --- | ---: | ---: | ---: |
| Qwen3.5-9B | 800 | 37.4351 | no |
| Qwen3.5-9B | 2643 | 47.7922 | yes |
| MedGemma-4B | 600 | 27.9870 | no |
| MedGemma-4B | 2643 | 46.2338 | yes |

This compares only the two original candidates per model. The earlier checkpoint in each pair was originally proposed using the full validation loss. We did not recreate that candidate pool, retrain SFT or replace an archived choice. Both screened candidates per family pass the original format check. The seven checklist questions of the excluded Derm7pt case were also withheld.

The pilot rule averages SkinCon and checklist positive F1 and negative specificity. On the retained examples, pilot A scored 80.3496% and B scored 78.8161%. For direct risk the retained supervised starting point classified 67/96 benign cases correctly. Pilot A classified 74/96 correctly. The original specificity comparison therefore leaves the cost at 0.5.

### Screened voting rule fixed for sensitivity analysis

| Model | Archived weights | Screened weights | Majority % | Archived on retained % | Screened on retained % |
| --- | --- | --- | ---: | ---: | ---: |
| Qwen3.5-9B | 4.0/0.25/4.0 | 4.0/0.25/4.0 | 84.7380 | 85.6591 | 85.6591 |
| MedGemma-4B | 0.5/0.25/0.5 | 0.5/0.25/0.0 | 84.6200 | 84.8228 | 84.8228 |

The triples are eta, minimum penalty and flip weight. The same 80 settings use the unweighted mean across development domains and budgets 2, 4, 8 and 16. The last three columns are development results on the same retained questions. Ties favor the smaller flip weight, then minimum penalty, then eta. All original validation batches and intervention shards were preserved.

For a supplementary sensitivity check, apply exactly these two screened triples to the original saved v4 draws on both Derm7pt and MedThinkVQA for each of 1, 2, 4, 8 and 16 draws. Report every change against the archived vote without modifying its selection file or the leaderboard. No score can trigger reselection. The source and evaluation cohorts have been examined previously. This is retrospective evidence.

All new v5 monitoring and any conditional voting fit use only retained cases. Keep the official 600-update terminal policy and training schedule fixed. The ordered retained identity SHA-256 is bcdb48e28d0d8c7e865fdeaf8bff83de2701e260abf1fd1d784a758d1826678c. The exclusion record SHA-256 is 27f8c8ca95f3a8151ab672a879a270001a0e5bf7202448b1a3fa13e564c773be. The development replay SHA-256 is 5dfd590e49aff0e1309b3e4082658d8a546463b16c7f85177122e1e6bec2e38f.

## Check both fixed development voting rules on identical saved draws · 2026-12-17T19:55:31Z

The two development selections were registered in [d20767b](https://github.com/yuhos16/CausalDDx-Ops/commit/d20767b) before this replay. The Qwen decisions agree at all five budgets. With 16 MedGemma draws, one Derm7pt decision switched between two incorrect diagnoses and one MedThinkVQA answer changed from incorrect to correct. The latter gives a gain of 1/720, or 0.14 percentage points. With eight draws MedThinkVQA instead lost one correct answer.

| Model | Dataset | Draws | Archived Acc % | Screened Acc % | Change pp | 95% interval pp | Switched | Gains | Losses |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Derm7pt | 1 | 73.16 | 73.16 | +0.00 | [0.00, 0.00] | 0 | 0 | 0 |
| Qwen3.5-9B | Derm7pt | 2 | 74.18 | 74.18 | +0.00 | [0.00, 0.00] | 0 | 0 | 0 |
| Qwen3.5-9B | Derm7pt | 4 | 75.44 | 75.44 | +0.00 | [0.00, 0.00] | 0 | 0 | 0 |
| Qwen3.5-9B | Derm7pt | 8 | 74.94 | 74.94 | +0.00 | [0.00, 0.00] | 0 | 0 | 0 |
| Qwen3.5-9B | Derm7pt | 16 | 75.19 | 75.19 | +0.00 | [0.00, 0.00] | 0 | 0 | 0 |
| Qwen3.5-9B | MedThinkVQA | 1 | 44.58 | 44.58 | +0.00 | [0.00, 0.00] | 0 | 0 | 0 |
| Qwen3.5-9B | MedThinkVQA | 2 | 44.17 | 44.17 | +0.00 | [0.00, 0.00] | 0 | 0 | 0 |
| Qwen3.5-9B | MedThinkVQA | 4 | 45.42 | 45.42 | +0.00 | [0.00, 0.00] | 0 | 0 | 0 |
| Qwen3.5-9B | MedThinkVQA | 8 | 45.00 | 45.00 | +0.00 | [0.00, 0.00] | 0 | 0 | 0 |
| Qwen3.5-9B | MedThinkVQA | 16 | 44.86 | 44.86 | +0.00 | [0.00, 0.00] | 0 | 0 | 0 |
| MedGemma-4B | Derm7pt | 1 | 69.37 | 69.37 | +0.00 | [0.00, 0.00] | 0 | 0 | 0 |
| MedGemma-4B | Derm7pt | 2 | 68.35 | 68.61 | +0.25 | [0.00, 0.76] | 2 | 1 | 0 |
| MedGemma-4B | Derm7pt | 4 | 68.86 | 69.37 | +0.51 | [0.00, 1.27] | 3 | 2 | 0 |
| MedGemma-4B | Derm7pt | 8 | 69.62 | 69.62 | +0.00 | [0.00, 0.00] | 0 | 0 | 0 |
| MedGemma-4B | Derm7pt | 16 | 69.87 | 69.87 | +0.00 | [0.00, 0.00] | 1 | 0 | 0 |
| MedGemma-4B | MedThinkVQA | 1 | 44.72 | 44.72 | +0.00 | [0.00, 0.00] | 0 | 0 | 0 |
| MedGemma-4B | MedThinkVQA | 2 | 44.58 | 44.72 | +0.14 | [-0.42, 0.69] | 10 | 3 | 2 |
| MedGemma-4B | MedThinkVQA | 4 | 44.86 | 44.86 | +0.00 | [-0.56, 0.56] | 5 | 2 | 2 |
| MedGemma-4B | MedThinkVQA | 8 | 44.86 | 44.72 | -0.14 | [-0.42, 0.00] | 4 | 0 | 1 |
| MedGemma-4B | MedThinkVQA | 16 | 44.72 | 44.86 | +0.14 | [0.00, 0.42] | 1 | 1 | 0 |

The two voting rules share the original 35,680 draws. Each panel uses 10,000 paired bootstrap resamples over the 395 Derm7pt cases or 720 MedThinkVQA questions, with the same indices across budgets. Switched includes exchanges between two wrong answers. Percentile intervals with few or no changes can be degenerate and do not establish equivalence. The two rules were evaluated as fixed policies. The archived vote files and primary leaderboard remain unchanged.

Local replay SHA-256 d64ee2e159a7cfc46275a9417eff083abe61f939ecc2f2a7d7fc790d521a9d97. Development decision SHA-256 5dfd590e49aff0e1309b3e4082658d8a546463b16c7f85177122e1e6bec2e38f. Eligibility SHA-256 27f8c8ca95f3a8151ab672a879a270001a0e5bf7202448b1a3fa13e564c773be.
