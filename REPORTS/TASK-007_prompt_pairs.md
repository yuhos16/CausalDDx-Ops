# TASK-007 · Direct questions and free diagnosis on the training split

## Pair direct checklist answers with free diagnoses on the same training findings · 2026-12-18T00:33:14Z

Of 571 annotated positives with both prompt types, Qwen v5 never cited the correct sign for 140 during diagnosis training. It explicitly cited the wrong sign for 109 of these, and 31 had no aligned mention. The corresponding MedGemma v5 counts were 198, 172 and 26. In the 76 cases with one annotated positive, mean local credit on truthful positive mentions remained negative in free diagnoses on both models.

### What counts as a miss

We matched 571 of 578 positive and 1,778 of 1,809 negative case–criterion pairs in the Derm7pt training split. All 341 cases received diagnosis prompts. The schedule omitted seven positive and 31 negative direct questions, which we excluded from both policies. Each pair counts once. Direct refers to the first scheduled checklist group. Nearest uses the diagnosis group closest to that update, favoring the earlier one on ties. Both contain eight responses. For positives the absolute gap had a median of 24 updates and a maximum of 157. The two question types can occur in either order.

A hit requires an aligned claim with the annotated sign and no opposite mention of that criterion in the same response. Ever hit uses all diagnosis exposures. The remaining pairs split into missing, contradicted, or conflicting. Missing means no aligned claim, so the receipt leaves the wording unknown. Contradicted requires at least one explicit wrong sign. There were zero conflict-only pairs. Any reward counts the subset of contradicted pairs with at least one wrong first mention that earned positive process credit. The last two columns show how many pairs without a hit had zero or eight correct direct answers.

#### All matched positive criteria

| Policy | Pairs | Nearest hit | Ever hit | Missing | Contradicted | Any reward on contradiction | No hit and 0/8 direct | No hit and 8/8 direct |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B v4 | 571 | 232 | 422 | 33 | 116 | 27 | 91 | 19 |
| Qwen3.5-9B v5 | 571 | 235 | 431 | 31 | 109 | 19 | 91 | 16 |
| MedGemma-4B v4 | 571 | 240 | 379 | 38 | 154 | 28 | 147 | 21 |
| MedGemma-4B v5 | 571 | 232 | 373 | 26 | 172 | 30 | 157 | 6 |

#### Exactly one positive criterion per case

| Policy | Pairs | Nearest hit | Ever hit | Missing | Contradicted | Any reward on contradiction | No hit and 0/8 direct | No hit and 8/8 direct |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B v4 | 76 | 21 | 42 | 2 | 32 | 11 | 26 | 0 |
| Qwen3.5-9B v5 | 76 | 22 | 46 | 2 | 28 | 7 | 23 | 0 |
| MedGemma-4B v4 | 76 | 24 | 38 | 2 | 36 | 8 | 37 | 0 |
| MedGemma-4B v5 | 76 | 19 | 36 | 2 | 38 | 6 | 36 | 0 |

In the latter group, 23 of 30 Qwen v5 misses and 36 of 40 MedGemma v5 misses also had zero correct answers to eight direct questions. This limits the fraction of failures that can be attributed to omission in a free response alone. The [earlier audit](TASK-007_intervention_targets.md) separates mention from subsequent selection for the answer-flip check.

### Retention and loss across policies

| Backbone | Subset | Cases | Pairs | Both hit | v5 only | v4 only | Neither |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | All positive | 234 | 571 | 406 | 25 | 16 | 124 |
| Qwen3.5-9B | Both direct groups correct | 113 | 246 | 224 | 6 | 6 | 10 |
| Qwen3.5-9B | Both groups correct and rewarded | 86 | 183 | 164 | 5 | 6 | 8 |
| Qwen3.5-9B | One positive | 76 | 76 | 42 | 4 | 0 | 30 |
| Qwen3.5-9B | All negative | 341 | 1778 | 1599 | 42 | 32 | 105 |
| MedGemma-4B | All positive | 234 | 571 | 351 | 22 | 28 | 170 |
| MedGemma-4B | Both direct groups correct | 91 | 184 | 167 | 11 | 1 | 5 |
| MedGemma-4B | Both groups correct and rewarded | 51 | 101 | 91 | 8 | 0 | 2 |
| MedGemma-4B | One positive | 76 | 76 | 32 | 4 | 6 | 34 |
| MedGemma-4B | All negative | 341 | 1778 | 1600 | 58 | 12 | 108 |

The table compares any hit over the full training stream. The second subset requires eight correct direct answers from each policy on that pair. The third also requires eight supported first mentions with positive process credit in each direct group. Subsets overlap, and conditioning on observed model outputs changes their composition. Positive and negative pairs can come from the same case.

### Signed process credit on truthful first mentions

Each cell with a fraction gives the number with strictly positive process credit among supported first mentions. Means use one token per such mention. They weight repeated exposures and exclude missing and conflicted observations. All means use the actual group population standard deviation over every paid score, including duplicate penalties. The additive term is `0.25 × score / (group standard deviation + 0.25)`. We cannot recover terminal advantages, token counts or gradients from these receipts.

#### All matched positive criteria

| Policy | Direct rewarded | Mean | Nearest rewarded | Mean | All rewarded | Mean |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B v4 | 1,644/2,749 | +0.1238 | 505/813 | +0.0692 | 3,680/5,933 | +0.0669 |
| Qwen3.5-9B v5 | 2,052/2,730 | +0.4876 | 600/856 | +0.1531 | 4,561/6,085 | +0.1810 |
| MedGemma-4B v4 | 962/2,227 | -0.0320 | 294/686 | -0.0295 | 2,315/5,086 | -0.0146 |
| MedGemma-4B v5 | 941/2,120 | +0.0224 | 340/747 | -0.0076 | 2,734/5,552 | +0.0157 |

#### Exactly one positive criterion per case

| Policy | Direct rewarded | Mean | Nearest rewarded | Mean | All rewarded | Mean |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B v4 | 55/160 | -0.0984 | 8/44 | -0.1112 | 41/227 | -0.1099 |
| Qwen3.5-9B v5 | 97/163 | +0.1647 | 17/50 | -0.0709 | 97/249 | -0.0388 |
| MedGemma-4B v4 | 15/120 | -0.5551 | 8/74 | -0.1814 | 70/370 | -0.1592 |
| MedGemma-4B v5 | 15/112 | -0.4739 | 9/71 | -0.1764 | 87/388 | -0.1434 |

#### All matched negative criteria

| Policy | Direct rewarded | Mean | Nearest rewarded | Mean | All rewarded | Mean |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B v4 | 10,102/13,756 | +0.2974 | 5,530/6,547 | +0.2260 | 38,474/46,199 | +0.2083 |
| Qwen3.5-9B v5 | 9,792/13,775 | +0.3512 | 5,392/6,537 | +0.2598 | 37,482/46,198 | +0.2378 |
| MedGemma-4B v4 | 5,262/13,173 | -0.0567 | 3,930/5,543 | +0.1122 | 26,592/38,692 | +0.0999 |
| MedGemma-4B v5 | 5,678/13,299 | +0.0135 | 4,151/5,950 | +0.1102 | 28,197/41,291 | +0.1008 |

On Qwen v5, local credit on supported positive diagnosis mentions averaged +0.1810 over all paired positives but −0.0388 on the one-positive subset. MedGemma v5 had +0.0157 and −0.1434. The latter subset contributed 249 and 388 supported claims across 3,968 diagnosis responses per policy. This is a descriptive difference in who received credit. It does not show that changing any particular reward would improve performance.

### Provenance

All four histories used the same prompt order, seed 2027 and 600 updates. The [replay script](https://github.com/yuhos16/CausalDDx/blob/7351e1f514984c452744afe47af2ba2ae3255d37/scripts/audit_v5_prompt_pairs.py) uses only training receipts, training annotations and their recorded provenance. The [instructions](https://github.com/yuhos16/CausalDDx/blob/7351e1f514984c452744afe47af2ba2ae3255d37/docs/ACL_V5.md#compare-direct-answers-with-free-diagnoses-during-training) specify the pairing rule. An independent CPU implementation isolated process credit using the original trainer with zero terminal rewards and one token per claim. Across 19,200 groups and 396 aggregate checks, integer counts agreed exactly. The largest absolute difference in summed local credit was 1.82e-11. No development or test predictions, model changes or new GPU jobs were involved.

The first export failed because the output directory was missing. We added automatic directory creation and a clean export test. For each backbone the written aggregate then matched the original dry run. All four cohort configurations passed 499 tests each, with five warnings each.

| Local result under outputs/v5/prompt_pairs | SHA-256 |
| --- | ---: |
| q9.json | fa898e6ef934702bfa5af390b9744a1422eb21d974b26023da13bbb71a7066f7 |
| mg4.json | 69a0b8151bf4269e4cf4cb5060e0ba4b95e454487e5a06edb07f95573849ae8c |
