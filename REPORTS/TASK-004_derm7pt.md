# Derm7pt official test · TASK-004

Recomputed 28,440 predictions across 80 shards for 5 of five models and reconciled 18 leaderboard rows. All prompts use the locked case order. Diagnosis covers 395 cases across five groups, including 101 melanomas. The seven criteria contribute 699 positive and 2,066 negative labels. Invalid responses count as errors. Scores are percentages apart from counts. Checklist mean F1 averages the positive F1 of the seven criteria.

| Model or arm | Prompt | Dx Acc | Dx BAcc | Dx macro F1 | Melanoma recall | Invalid Dx | Checklist Acc | Pos F1 | Neg Spec | Mean F1 | Invalid criteria |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | raw | 0.25 | 0.09 | 0.18 | 0.00 | 390 | 64.09 | 53.53 | 58.08 | 51.15 | 14 |
| Qwen3.5-9B | structured | 50.13 | 52.00 | 43.42 | 72.28 | 35 | 58.41 | 52.71 | 47.14 | 50.49 | 0 |
| Qwen3.5-4B | raw | 4.56 | 4.63 | 4.87 | 0.99 | 335 | 56.56 | 50.35 | 46.22 | 47.69 | 6 |
| Qwen3.5-4B | structured | 50.63 | 53.95 | 37.94 | 55.45 | 0 | 49.01 | 48.54 | 33.40 | 45.86 | 0 |
| MedGemma-4B | raw | 4.30 | 3.87 | 4.10 | 0.00 | 344 | 46.29 | 40.15 | 37.85 | 34.90 | 0 |
| MedGemma-4B | structured | 13.92 | 25.06 | 10.38 | 13.86 | 1 | 40.80 | 39.97 | 28.22 | 35.26 | 7 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | raw | 1.01 | 1.74 | 3.28 | 1.98 | 387 | 53.13 | 48.08 | 42.06 | 44.62 | 0 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | structured | 24.56 | 25.52 | 11.92 | 90.10 | 0 | 36.93 | 43.96 | 16.31 | 42.46 | 1 |
| DermLIP | cosine | 73.42 | 62.65 | 53.49 | 56.44 | 0 | 59.06 | 48.12 | 53.63 | 42.89 | 0 |

## Image exclusions

Each cell gives diagnosis accuracy, checklist positive F1 and negative specificity in percent. The exclusion masks overlap. The 386-case subset omits links to the original training pool, the 342-case subset drops the union of training and validation flags and the 393-case subset omits repeated views. All are sensitivity analyses.

| Model or arm | Prompt | Official 395 | Prior train 386 | Conservative 342 | Distinct views 393 |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | raw | 0.25 / 53.53 / 58.08 | 0.26 / 53.49 / 57.94 | 0.29 / 53.28 / 57.75 | 0.25 / 53.67 / 58.10 |
| Qwen3.5-9B | structured | 50.13 / 52.71 / 47.14 | 50.26 / 52.75 / 47.07 | 49.42 / 52.83 / 46.85 | 50.38 / 52.71 / 47.10 |
| Qwen3.5-4B | raw | 4.56 / 50.35 / 46.22 | 4.66 / 50.34 / 45.98 | 4.39 / 50.52 / 46.07 | 4.58 / 50.37 / 46.28 |
| Qwen3.5-4B | structured | 50.63 / 48.54 / 33.40 | 50.52 / 48.58 / 33.23 | 50.29 / 48.76 / 33.09 | 50.89 / 48.52 / 33.28 |
| MedGemma-4B | raw | 4.30 / 40.15 / 37.85 | 4.40 / 40.36 / 37.90 | 4.09 / 40.31 / 37.02 | 4.33 / 40.28 / 37.96 |
| MedGemma-4B | structured | 13.92 / 39.97 / 28.22 | 14.25 / 40.22 / 28.22 | 13.74 / 40.50 / 27.42 | 13.99 / 40.03 / 28.27 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | raw | 1.01 / 48.08 / 42.06 | 1.04 / 48.02 / 41.72 | 0.88 / 48.24 / 41.01 | 1.02 / 48.11 / 42.14 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | structured | 24.56 / 43.96 / 16.31 | 24.61 / 44.06 / 16.22 | 25.44 / 44.08 / 15.45 | 24.68 / 44.01 / 16.40 |
| DermLIP | cosine | 73.42 / 48.12 / 53.63 | 73.32 / 48.29 / 53.92 | 72.81 / 48.15 / 54.78 | 73.79 / 48.22 / 53.77 |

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
| MedGemma-4B | atypical pigment network | 93 | 38.35 | 0.99 | 1 |
| MedGemma-4B | blue-whitish veil | 75 | 5.94 | 92.81 | 3 |
| MedGemma-4B | dotted or linear irregular vessels | 30 | 18.53 | 30.41 | 0 |
| MedGemma-4B | irregular pigmentation | 124 | 47.78 | 0.00 | 0 |
| MedGemma-4B | irregular streaks | 94 | 41.48 | 24.58 | 2 |
| MedGemma-4B | irregular dots or globules | 177 | 52.43 | 41.74 | 1 |
| MedGemma-4B | regression structures | 106 | 42.28 | 2.42 | 0 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | atypical pigment network | 93 | 38.41 | 2.65 | 0 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | blue-whitish veil | 75 | 50.19 | 60.94 | 0 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | dotted or linear irregular vessels | 30 | 15.67 | 27.67 | 0 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | irregular pigmentation | 124 | 47.97 | 0.74 | 0 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | irregular streaks | 94 | 40.78 | 9.30 | 0 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | irregular dots or globules | 177 | 62.21 | 1.38 | 0 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | regression structures | 106 | 42.00 | 0.00 | 1 |
| DermLIP | atypical pigment network | 93 | 27.49 | 70.53 | 0 |
| DermLIP | blue-whitish veil | 75 | 42.37 | 44.38 | 0 |
| DermLIP | dotted or linear irregular vessels | 30 | 19.23 | 82.47 | 0 |
| DermLIP | irregular pigmentation | 124 | 56.14 | 39.85 | 0 |
| DermLIP | irregular streaks | 94 | 47.27 | 47.51 | 0 |
| DermLIP | irregular dots or globules | 177 | 64.86 | 32.11 | 0 |
| DermLIP | regression structures | 106 | 42.86 | 45.33 | 0 |

Generated prompts use the original frozen answer parser. DermLIP scores candidate texts by mean cosine similarity across views, with ties resolved by first maximum. Image exclusion subsets are diagnostic only. Patient identifiers are unavailable. The independent linear probes and generative tasks use separate procedures.

Last verified 2026-12-16T06:21:26Z at code revision `b5a51ec0f523e93c51b23ca808c5cd3976d0b06b`.
