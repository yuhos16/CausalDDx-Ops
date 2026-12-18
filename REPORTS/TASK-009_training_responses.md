# TASK-009 · Inspect the source of the observed Occlusion reward increase

## Inspect the source of the observed Occlusion reward increase · 2026-12-18T08:14:20Z

The saved training queues contain 5,376 draws across 7 policies. At update 401, negative claims outside the training observation vocabulary account for 66/101 MedGemma claims and 30/81 Qwen claims under Occlusion. The largest contribution to the mean raw log ratio in both batches is from tokens that overlap the concept name. The isolated polarity token contribution is small. These three matched batches provide a diagnostic of generated text. They do not measure test performance or prove a causal pathway.

| Family | Negative claims at 401 | Outside vocabulary | Mean V-PMI | Name | Status | Mean z on agreements | Mean z on unmatched |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | 81 | 30 | 1.3033 | 1.2766 | 0.0215 | -0.0367 | -0.1731 |
| mg4 | 101 | 66 | 16.8861 | 15.2426 | -0.0479 | -0.9054 | 0.1111 |

Each checkpoint at 3, 200 and 400 contains the batch for the following update. Its sampling policy predates the checkpoint by one update. The 32 ordered prompt identifiers per batch are identical across methods and families. There are eight draws per prompt. We selected the common scheduled snapshots to avoid mixing in model-specific wall-clock saves. This inspection was prompted by changing output lengths and parsing errors. It is exploratory and is not a random sample of all training updates.

### Trace structure and lexical matches

| Family | Method | Update | Tokens per draw | Invalid | Repeated concept | Over 3 observations | Claims | Outside vocabulary | No matched annotation | Contradicted |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | outcome | 4 | 59.21 | 0 | 0 | 0 | 402 | 1 | 153 | 19 |
| q9 | outcome | 201 | 57.88 | 0 | 1 | 0 | 398 | 0 | 200 | 9 |
| q9 | outcome | 401 | 58.05 | 0 | 0 | 0 | 406 | 4 | 164 | 8 |
| q9 | occlusion | 4 | 59.01 | 0 | 0 | 0 | 400 | 1 | 153 | 19 |
| q9 | occlusion | 201 | 58.25 | 0 | 0 | 0 | 404 | 3 | 214 | 12 |
| q9 | occlusion | 401 | 58.39 | 0 | 0 | 0 | 407 | 132 | 264 | 8 |
| q9 | valor | 4 | 59.12 | 0 | 0 | 0 | 401 | 1 | 156 | 19 |
| q9 | valor | 201 | 57.39 | 0 | 0 | 0 | 390 | 2 | 185 | 19 |
| q9 | valor | 401 | 57.39 | 0 | 0 | 0 | 394 | 36 | 175 | 14 |
| q9 | cvc | 4 | 59.09 | 0 | 0 | 0 | 401 | 1 | 154 | 18 |
| q9 | cvc | 201 | 61.34 | 0 | 0 | 0 | 428 | 1 | 189 | 9 |
| q9 | cvc | 401 | 63.45 | 0 | 0 | 0 | 458 | 0 | 219 | 8 |
| mg4 | outcome | 4 | 59.96 | 0 | 0 | 0 | 415 | 3 | 170 | 32 |
| mg4 | outcome | 201 | 59.83 | 0 | 0 | 0 | 422 | 2 | 213 | 16 |
| mg4 | outcome | 401 | 59.33 | 0 | 0 | 0 | 422 | 2 | 177 | 15 |
| mg4 | occlusion | 4 | 59.98 | 0 | 0 | 0 | 417 | 4 | 172 | 32 |
| mg4 | occlusion | 201 | 63.40 | 0 | 16 | 0 | 490 | 92 | 365 | 2 |
| mg4 | occlusion | 401 | 77.39 | 1 | 1 | 0 | 525 | 289 | 461 | 6 |
| mg4 | cvc | 4 | 60.14 | 0 | 0 | 0 | 418 | 3 | 172 | 31 |
| mg4 | cvc | 201 | 66.10 | 0 | 0 | 0 | 487 | 6 | 251 | 16 |
| mg4 | cvc | 401 | 63.57 | 0 | 0 | 0 | 453 | 13 | 210 | 13 |

The first three counts after length use 256 draws. The last three counts use individual claims. The vocabulary comprises all 136 training observation keys. Matching unescapes HTML in generated names, strips whitespace and ignores case. An outside term has no exact match in any training observation field. It may be a synonym. An unmatched claim has no explicit annotation for the current prompt. An explicit contradiction requires the opposite sign for the same annotated name. Outside terms form a subset of unmatched claims. Repeated names use the same Unicode normalization and whitespace folding as the duplicate check in the main method.

### Signed arithmetic on generated spans

| Family | Update | Claim | N | Span tokens | Raw V-PMI | Name | Status | Body | Markup or mixed | Nats per token | Mean z |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | 4 | positive | 265 | 12.6075 | 2.0620 | 1.4039 | 0.6580 | 0.0000 | 0.0000 | 0.1635 | 0.1450 |
| q9 | 4 | negative | 135 | 18.7111 | -0.1448 | -0.0023 | -0.1425 | 0.0000 | 0.0000 | -0.0077 | -0.2847 |
| q9 | 201 | positive | 277 | 13.0108 | 3.0698 | 2.5894 | 0.4806 | -0.0042 | 0.0040 | 0.2359 | 0.0831 |
| q9 | 201 | negative | 127 | 17.8819 | 0.0706 | 0.0320 | 0.0386 | 0.0000 | 0.0000 | 0.0039 | -0.1812 |
| q9 | 401 | positive | 326 | 13.9172 | 6.5379 | 5.8596 | 0.6739 | 0.0000 | 0.0044 | 0.4698 | 0.0225 |
| q9 | 401 | negative | 81 | 16.5309 | 1.3033 | 1.2766 | 0.0215 | 0.0040 | 0.0012 | 0.0788 | -0.0906 |
| mg4 | 4 | positive | 277 | 11.8736 | 1.4744 | 1.2379 | 0.2408 | -0.0001 | -0.0042 | 0.1242 | 0.0900 |
| mg4 | 4 | negative | 140 | 17.0714 | -0.0742 | 0.0038 | -0.0781 | -0.0000 | 0.0001 | -0.0043 | -0.1780 |
| mg4 | 201 | positive | 386 | 12.0415 | 5.2664 | 4.9049 | 0.3099 | 0.0453 | 0.0063 | 0.4374 | -0.0114 |
| mg4 | 201 | negative | 104 | 14.5481 | 8.5637 | 7.7359 | -0.1731 | 1.0198 | -0.0189 | 0.5886 | 0.0423 |
| mg4 | 401 | positive | 424 | 16.1887 | 8.4339 | 8.0748 | 0.2478 | 0.0917 | 0.0196 | 0.5210 | -0.0145 |
| mg4 | 401 | negative | 101 | 20.9406 | 16.8861 | 15.2426 | -0.0479 | 1.6054 | 0.0859 | 0.8064 | 0.0608 |

Each full span is scored from the concept name through the end of the observation text with the frozen reference. Each token contributes once. A token that touches exactly one content field is assigned to it, including any adjacent punctuation in the same token. Tokens touching no field or multiple fields form the residual. The four contributions sum to the raw mean before rounding. Nats per token is a pooled ratio. The z statistic is the actual within-prompt standardized score before multiplication by the fixed 0.5 coefficient. Raw V-PMI has no sign reversal on negative claims.

| Family | Update | Claim | Distinct terms | Agree | Mean V-PMI | Disagree | Mean V-PMI | Unmatched | Mean V-PMI | Outside | Mean V-PMI |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | 4 | positive | 40 | 156 | 2.5167 | 4 | 0.5611 | 105 | 1.4435 | 1 | -0.9719 |
| q9 | 4 | negative | 11 | 72 | -0.0128 | 15 | -0.8257 | 48 | -0.1300 | 0 | – |
| q9 | 201 | positive | 46 | 94 | 2.7553 | 4 | 1.4999 | 179 | 3.2700 | 3 | 12.5262 |
| q9 | 201 | negative | 13 | 84 | 0.0762 | 8 | 0.0178 | 35 | 0.0692 | 0 | – |
| q9 | 401 | positive | 64 | 86 | 2.9283 | 8 | 1.9607 | 232 | 8.0337 | 102 | 13.3924 |
| q9 | 401 | negative | 18 | 49 | -0.0142 | 0 | – | 32 | 3.3207 | 30 | 3.5464 |
| mg4 | 4 | positive | 43 | 133 | 1.7901 | 11 | 0.6159 | 133 | 1.2298 | 1 | 0.9413 |
| mg4 | 4 | negative | 14 | 80 | -0.0548 | 21 | -0.2785 | 39 | -0.0038 | 3 | 0.0285 |
| mg4 | 201 | positive | 95 | 94 | 3.4413 | 2 | 0.9674 | 290 | 5.8876 | 77 | 12.4384 |
| mg4 | 201 | negative | 34 | 29 | 0.1971 | 0 | – | 75 | 11.7988 | 15 | 13.8737 |
| mg4 | 401 | positive | 190 | 53 | 2.9722 | 6 | 3.0402 | 365 | 9.3157 | 223 | 13.8504 |
| mg4 | 401 | negative | 70 | 5 | -0.1754 | 0 | – | 96 | 17.7747 | 66 | 18.0199 |

The small number of matched negative claims at update 401 limits interpretation. For example, only five such MedGemma claims have a matching annotation. A shift in freely generated wording or in the sample mix can change these rewards. Repeated concepts alone cannot account for the vocabulary drift in this batch. The separate paired assertion study holds wording fixed and includes only adjudicated claims.

### Complete 100-update training blocks

| Family | Method | Through update | Tokens per draw | Claims per draw | Invalid structure | At generation cap |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| q9 | outcome | 100 | 58.99 | 1.60 | 1 | 0 |
| q9 | outcome | 200 | 58.67 | 1.58 | 1 | 0 |
| q9 | outcome | 300 | 58.78 | 1.59 | 1 | 0 |
| q9 | outcome | 400 | 59.08 | 1.61 | 1 | 0 |
| q9 | occlusion | 100 | 58.62 | 1.59 | 3 | 0 |
| q9 | occlusion | 200 | 58.19 | 1.58 | 2 | 0 |
| q9 | occlusion | 300 | 59.09 | 1.63 | 3 | 0 |
| q9 | occlusion | 400 | 59.48 | 1.63 | 3 | 0 |
| q9 | valor | 100 | 58.94 | 1.59 | 1 | 0 |
| q9 | valor | 200 | 57.79 | 1.54 | 0 | 0 |
| q9 | valor | 300 | 58.40 | 1.56 | 2 | 0 |
| q9 | valor | 400 | 58.64 | 1.56 | 2 | 0 |
| q9 | cvc | 100 | 60.51 | 1.66 | 0 | 0 |
| q9 | cvc | 200 | 62.23 | 1.72 | 1 | 0 |
| q9 | cvc | 300 | 63.40 | 1.76 | 3 | 0 |
| q9 | cvc | 400 | 63.92 | 1.79 | 1 | 0 |
| mg4 | outcome | 100 | 60.44 | 1.68 | 1 | 0 |
| mg4 | outcome | 200 | 59.83 | 1.65 | 0 | 0 |
| mg4 | outcome | 300 | 59.52 | 1.63 | 5 | 0 |
| mg4 | outcome | 400 | 58.80 | 1.60 | 1 | 0 |
| mg4 | occlusion | 100 | 59.94 | 1.70 | 2 | 0 |
| mg4 | occlusion | 200 | 61.91 | 1.83 | 9 | 0 |
| mg4 | occlusion | 300 | 68.73 | 2.05 | 4 | 2 |
| mg4 | occlusion | 400 | 71.08 | 1.97 | 36 | 21 |
| mg4 | cvc | 100 | 62.63 | 1.75 | 1 | 0 |
| mg4 | cvc | 200 | 65.01 | 1.85 | 0 | 0 |
| mg4 | cvc | 300 | 65.54 | 1.87 | 1 | 0 |
| mg4 | cvc | 400 | 64.64 | 1.82 | 1 | 1 |

Each row covers 25,600 draws. The last two counts can overlap. The saved queue calculations are separate from the full history. A second span replay using audit_reward_spans.py confirmed all six Occlusion batches, both signs and the three annotation categories. Source revision 4bab5c2a0a6ddb994191f393213ba2cc7da04b68. Aggregate outputs/story/response_prefix.json has SHA-256 151048812467a5c54aa963409a499210744939cf3725f13802134045def8a7a7. No example text or checkpoint bytes were exported.

## Verify the shared queues and all training lengths for eight policies · 2026-12-18T09:58:43Z

The saved training queues contain 6,144 draws across 8 policies. At update 401, negative claims outside the training observation vocabulary account for 66/101 MedGemma claims and 30/81 Qwen claims under Occlusion. The largest contribution to the mean raw log ratio in both batches is from tokens that overlap the concept name. The isolated polarity token contribution is small. These three matched batches provide a diagnostic of generated text. They do not measure test performance or prove a causal pathway.

| Family | Negative claims at 401 | Outside vocabulary | Mean V-PMI | Name | Status | Mean z on agreements | Mean z on unmatched |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | 81 | 30 | 1.3033 | 1.2766 | 0.0215 | -0.0367 | -0.1731 |
| mg4 | 101 | 66 | 16.8861 | 15.2426 | -0.0479 | -0.9054 | 0.1111 |

Each checkpoint at 3, 200 and 400 contains the batch for the following update. Its sampling policy predates the checkpoint by one update. The 32 ordered prompt identifiers per batch are identical across methods and families. There are eight draws per prompt. We selected the common scheduled snapshots to avoid mixing in model-specific wall-clock saves. This inspection was prompted by changing output lengths and parsing errors. It is exploratory and is not a random sample of all training updates.

### Trace structure and lexical matches

| Family | Method | Update | Tokens per draw | Invalid | Repeated concept | Over 3 observations | Claims | Outside vocabulary | No matched annotation | Contradicted |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | outcome | 4 | 59.21 | 0 | 0 | 0 | 402 | 1 | 153 | 19 |
| q9 | outcome | 201 | 57.88 | 0 | 1 | 0 | 398 | 0 | 200 | 9 |
| q9 | outcome | 401 | 58.05 | 0 | 0 | 0 | 406 | 4 | 164 | 8 |
| q9 | occlusion | 4 | 59.01 | 0 | 0 | 0 | 400 | 1 | 153 | 19 |
| q9 | occlusion | 201 | 58.25 | 0 | 0 | 0 | 404 | 3 | 214 | 12 |
| q9 | occlusion | 401 | 58.39 | 0 | 0 | 0 | 407 | 132 | 264 | 8 |
| q9 | valor | 4 | 59.12 | 0 | 0 | 0 | 401 | 1 | 156 | 19 |
| q9 | valor | 201 | 57.39 | 0 | 0 | 0 | 390 | 2 | 185 | 19 |
| q9 | valor | 401 | 57.39 | 0 | 0 | 0 | 394 | 36 | 175 | 14 |
| q9 | cvc | 4 | 59.09 | 0 | 0 | 0 | 401 | 1 | 154 | 18 |
| q9 | cvc | 201 | 61.34 | 0 | 0 | 0 | 428 | 1 | 189 | 9 |
| q9 | cvc | 401 | 63.45 | 0 | 0 | 0 | 458 | 0 | 219 | 8 |
| mg4 | outcome | 4 | 59.96 | 0 | 0 | 0 | 415 | 3 | 170 | 32 |
| mg4 | outcome | 201 | 59.83 | 0 | 0 | 0 | 422 | 2 | 213 | 16 |
| mg4 | outcome | 401 | 59.33 | 0 | 0 | 0 | 422 | 2 | 177 | 15 |
| mg4 | occlusion | 4 | 59.98 | 0 | 0 | 0 | 417 | 4 | 172 | 32 |
| mg4 | occlusion | 201 | 63.40 | 0 | 16 | 0 | 490 | 92 | 365 | 2 |
| mg4 | occlusion | 401 | 77.39 | 1 | 1 | 0 | 525 | 289 | 461 | 6 |
| mg4 | valor | 4 | 60.11 | 0 | 0 | 0 | 416 | 3 | 172 | 32 |
| mg4 | valor | 201 | 56.96 | 0 | 2 | 0 | 392 | 2 | 182 | 22 |
| mg4 | valor | 401 | 55.14 | 0 | 0 | 0 | 379 | 0 | 168 | 31 |
| mg4 | cvc | 4 | 60.14 | 0 | 0 | 0 | 418 | 3 | 172 | 31 |
| mg4 | cvc | 201 | 66.10 | 0 | 0 | 0 | 487 | 6 | 251 | 16 |
| mg4 | cvc | 401 | 63.57 | 0 | 0 | 0 | 453 | 13 | 210 | 13 |

The first three counts after length use 256 draws. The last three counts use individual claims. The vocabulary comprises all 136 training observation keys. Matching unescapes HTML in generated names, strips whitespace and ignores case. An outside term has no exact match in any training observation field. It may be a synonym. An unmatched claim has no explicit annotation for the current prompt. An explicit contradiction requires the opposite sign for the same annotated name. Outside terms form a subset of unmatched claims. Repeated names use the same Unicode normalization and whitespace folding as the duplicate check in the main method.

The first seven policies match the prior prefix audit byte for byte on all 21 saved batches. The earlier report gives the full decomposition by sign and annotation coverage. Adding VALOR on MedGemma completes the comparison.

### Complete 100-update training blocks

| Family | Method | Through update | Tokens per draw | Claims per draw | Invalid structure | At generation cap |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| q9 | outcome | 100 | 58.99 | 1.60 | 1 | 0 |
| q9 | outcome | 200 | 58.67 | 1.58 | 1 | 0 |
| q9 | outcome | 300 | 58.78 | 1.59 | 1 | 0 |
| q9 | outcome | 400 | 59.08 | 1.61 | 1 | 0 |
| q9 | outcome | 500 | 58.65 | 1.58 | 0 | 0 |
| q9 | outcome | 600 | 58.40 | 1.56 | 0 | 0 |
| q9 | occlusion | 100 | 58.62 | 1.59 | 3 | 0 |
| q9 | occlusion | 200 | 58.19 | 1.58 | 2 | 0 |
| q9 | occlusion | 300 | 59.09 | 1.63 | 3 | 0 |
| q9 | occlusion | 400 | 59.48 | 1.63 | 3 | 0 |
| q9 | occlusion | 500 | 59.88 | 1.62 | 15 | 1 |
| q9 | occlusion | 600 | 63.22 | 1.63 | 48 | 1 |
| q9 | valor | 100 | 58.94 | 1.59 | 1 | 0 |
| q9 | valor | 200 | 57.79 | 1.54 | 0 | 0 |
| q9 | valor | 300 | 58.40 | 1.56 | 2 | 0 |
| q9 | valor | 400 | 58.64 | 1.56 | 2 | 0 |
| q9 | valor | 500 | 58.55 | 1.55 | 0 | 0 |
| q9 | valor | 600 | 59.42 | 1.59 | 1 | 0 |
| q9 | cvc | 100 | 60.51 | 1.66 | 0 | 0 |
| q9 | cvc | 200 | 62.23 | 1.72 | 1 | 0 |
| q9 | cvc | 300 | 63.40 | 1.76 | 3 | 0 |
| q9 | cvc | 400 | 63.92 | 1.79 | 1 | 0 |
| q9 | cvc | 500 | 63.08 | 1.75 | 2 | 0 |
| q9 | cvc | 600 | 62.42 | 1.71 | 1 | 0 |
| mg4 | outcome | 100 | 60.44 | 1.68 | 1 | 0 |
| mg4 | outcome | 200 | 59.83 | 1.65 | 0 | 0 |
| mg4 | outcome | 300 | 59.52 | 1.63 | 5 | 0 |
| mg4 | outcome | 400 | 58.80 | 1.60 | 1 | 0 |
| mg4 | outcome | 500 | 59.06 | 1.60 | 0 | 0 |
| mg4 | outcome | 600 | 58.95 | 1.60 | 2 | 0 |
| mg4 | occlusion | 100 | 59.94 | 1.70 | 2 | 0 |
| mg4 | occlusion | 200 | 61.91 | 1.83 | 9 | 0 |
| mg4 | occlusion | 300 | 68.73 | 2.05 | 4 | 2 |
| mg4 | occlusion | 400 | 71.08 | 1.97 | 36 | 21 |
| mg4 | occlusion | 500 | 79.75 | 1.91 | 136 | 78 |
| mg4 | occlusion | 600 | 85.29 | 1.89 | 134 | 74 |
| mg4 | valor | 100 | 58.79 | 1.62 | 1 | 0 |
| mg4 | valor | 200 | 56.92 | 1.53 | 2 | 1 |
| mg4 | valor | 300 | 56.42 | 1.51 | 3 | 1 |
| mg4 | valor | 400 | 56.08 | 1.50 | 1 | 0 |
| mg4 | valor | 500 | 56.14 | 1.50 | 0 | 0 |
| mg4 | valor | 600 | 56.52 | 1.51 | 4 | 0 |
| mg4 | cvc | 100 | 62.63 | 1.75 | 1 | 0 |
| mg4 | cvc | 200 | 65.01 | 1.85 | 0 | 0 |
| mg4 | cvc | 300 | 65.54 | 1.87 | 1 | 0 |
| mg4 | cvc | 400 | 64.64 | 1.82 | 1 | 1 |
| mg4 | cvc | 500 | 64.13 | 1.78 | 1 | 0 |
| mg4 | cvc | 600 | 63.99 | 1.77 | 7 | 0 |

Each row covers 25,600 draws. The last two counts can overlap. The saved queue calculations are separate from the full history. A second span replay using audit_reward_spans.py confirmed all six Occlusion batches, both signs and the three annotation categories. Source revision 5c6ff823a86fd7b708e03d900b9c83161df8a6e7. Aggregate outputs/story/response_audit.json has SHA-256 b9919bba0c213bdc9093897076e3f02c905b303089a88dc6ae641d7fb0b49901. No example text or checkpoint bytes were exported.

### Prompt-order verification

The first complete replay stopped before writing its summary. Its audit code decoded each per-step digest to 32 bytes. The original training commitment hashes the concatenated 64-character hexadecimal strings. Across all eight training logs, the 600 corresponding step digests match exactly. The 38,400-byte ASCII sequence yields the original SHA-256 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. The 19,200-byte decoded sequence yields 2770476c22f75845e269ab9740d6c8b9705aed3043b0a6b3eef2f376538e761d. Only the former is the project definition. The regression test now rejects the other encoding, a reordered reference, a missing step and noncanonical text.

The initial failed guard is preserved under SHA-256 cac16cc3484c817e52add555a28aca4a2adb7ec902840fd03ab76801525158ba. The corrected audit at e9056b071de876cbbfde09e0f3d0c12c530084977e9e710f49471db05fd3050f also recomputed the seven-policy prefix from the original archives and verified the unchanged summary SHA-256 151048812467a5c54aa963409a499210744939cf3725f13802134045def8a7a7. The original prefix code digest 2105f940812d2c0592121aa9fc0a3bb9d20b41b1b45eab5de716f477d6f1876f remains in its own record. The new replay guard digest is 2f9c71f09922657d73ada58e475c56c68fb629c5d9f449b1711bd67f3e8ac72c. The correction touched no training output, policy or clinical prediction.
