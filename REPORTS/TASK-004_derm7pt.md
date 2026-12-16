# Derm7pt official test · TASK-004

Recomputed 12,640 predictions across 32 shards for 2 of five models and reconciled 8 leaderboard rows. All prompts use the locked case order. Diagnosis covers 395 cases across five groups, including 101 melanomas. The seven criteria contribute 699 positive and 2,066 negative labels. Invalid responses count as errors. Scores are percentages apart from counts. Checklist mean F1 averages the positive F1 of the seven criteria.

| Model or arm | Prompt | Dx Acc | Dx BAcc | Dx macro F1 | Melanoma recall | Invalid Dx | Checklist Acc | Pos F1 | Neg Spec | Mean F1 | Invalid criteria |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | raw | 0.25 | 0.09 | 0.18 | 0.00 | 390 | 64.09 | 53.53 | 58.08 | 51.15 | 14 |
| Qwen3.5-9B | structured | 50.13 | 52.00 | 43.42 | 72.28 | 35 | 58.41 | 52.71 | 47.14 | 50.49 | 0 |
| Qwen3.5-4B | raw | 4.56 | 4.63 | 4.87 | 0.99 | 335 | 56.56 | 50.35 | 46.22 | 47.69 | 6 |
| Qwen3.5-4B | structured | 50.63 | 53.95 | 37.94 | 55.45 | 0 | 49.01 | 48.54 | 33.40 | 45.86 | 0 |

## Image exclusions

Each cell gives diagnosis accuracy, checklist positive F1 and negative specificity in percent. The exclusion masks overlap. The 386-case subset omits links to the original training pool, the 342-case subset drops the union of training and validation flags and the 393-case subset omits repeated views. All are sensitivity analyses.

| Model or arm | Prompt | Official 395 | Prior train 386 | Conservative 342 | Distinct views 393 |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | raw | 0.25 / 53.53 / 58.08 | 0.26 / 53.49 / 57.94 | 0.29 / 53.28 / 57.75 | 0.25 / 53.67 / 58.10 |
| Qwen3.5-9B | structured | 50.13 / 52.71 / 47.14 | 50.26 / 52.75 / 47.07 | 49.42 / 52.83 / 46.85 | 50.38 / 52.71 / 47.10 |
| Qwen3.5-4B | raw | 4.56 / 50.35 / 46.22 | 4.66 / 50.34 / 45.98 | 4.39 / 50.52 / 46.07 | 4.58 / 50.37 / 46.28 |
| Qwen3.5-4B | structured | 50.63 / 48.54 / 33.40 | 50.52 / 48.58 / 33.23 | 50.29 / 48.76 / 33.09 | 50.89 / 48.52 / 33.28 |

## Structured prompts and cosine by finding

| Model or arm | Criterion | Positive out of 395 | Pos F1 % | Neg Spec % | Invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | atypical pigment network | 93 | 46.35 | 33.11 | 0 |
| Qwen3.5-9B | blue-whitish veil | 75 | 50.91 | 59.38 | 0 |
| Qwen3.5-9B | dotted or linear irregular vessels | 30 | 37.36 | 87.95 | 0 |
| Qwen3.5-9B | irregular pigmentation | 124 | 49.40 | 6.27 | 0 |
| Qwen3.5-9B | irregular streaks | 94 | 51.70 | 58.80 | 0 |
| Qwen3.5-9B | irregular dots or globules | 177 | 66.94 | 29.82 | 0 |
| Qwen3.5-9B | regression structures | 106 | 50.77 | 35.99 | 0 |
| Qwen3.5-4B | atypical pigment network | 93 | 45.52 | 30.79 | 0 |
| Qwen3.5-4B | blue-whitish veil | 75 | 42.17 | 36.88 | 0 |
| Qwen3.5-4B | dotted or linear irregular vessels | 30 | 27.22 | 68.22 | 0 |
| Qwen3.5-4B | irregular pigmentation | 124 | 48.63 | 3.32 | 0 |
| Qwen3.5-4B | irregular streaks | 94 | 44.39 | 22.92 | 0 |
| Qwen3.5-4B | irregular dots or globules | 177 | 64.35 | 11.01 | 0 |
| Qwen3.5-4B | regression structures | 106 | 48.73 | 44.29 | 0 |

Generated prompts use the original frozen answer parser. DermLIP scores candidate texts by mean cosine similarity across views, with ties resolved by first maximum. Image exclusion subsets are diagnostic only. Patient identifiers are unavailable. The independent linear probes and generative tasks use separate procedures.

Last verified 2026-12-16T06:13:28Z at code revision `a132cd7dfec7deb2838b8f3a1e47c429382484bf`.
