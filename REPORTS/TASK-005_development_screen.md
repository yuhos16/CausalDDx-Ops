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
