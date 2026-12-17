# TASK-005 · Reconcile vote shifts, ties and polarity shares

## Reconcile vote shifts, ties and polarity shares · 2026-12-17T09:14:43Z

The audit of both frozen votes reproduces all twenty same-policy accuracy changes. A tie change requires the selected label to have shared first place in the count. A lower-count change selects a label behind at least one other label. The latter group includes changes from a multiway tie to a less frequent label.

### At 16 samples

| Model | Dataset | Questions | Net correct | Tie changes | Lower-count changes | Corrections | New errors | Both wrong |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | 395 | -1 | 0 | 7 | 2 | 3 | 2 |
| q9 | MedThinkVQA | 720 | 0 | 5 | 14 | 6 | 6 | 7 |
| mg4 | Derm7pt | 395 | 1 | 1 | 1 | 1 | 0 | 1 |
| mg4 | MedThinkVQA | 720 | 1 | 6 | 2 | 3 | 2 | 3 |

### Each nested vote compared with the CVC majority

The first four count columns are unchanged decisions. A single valid label counts as unanimous, even when invalid samples occur. The first sampled valid co-leader wins a tied majority. Each changed decision is one correction, one new error or a change between incorrect labels.

| Model | Dataset | N | Invalid | Unanimous | Unique held | Tie held | Tie changes | Gains | Losses | Both wrong | Lower-count changes | Gains | Losses | Both wrong |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | 1 | 0 | 395 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| q9 | Derm7pt | 2 | 0 | 359 | 0 | 21 | 15 | 8 | 4 | 3 | 0 | 0 | 0 | 0 |
| q9 | Derm7pt | 4 | 0 | 341 | 35 | 7 | 8 | 6 | 2 | 0 | 4 | 0 | 2 | 2 |
| q9 | Derm7pt | 8 | 0 | 318 | 56 | 5 | 6 | 4 | 1 | 1 | 10 | 2 | 3 | 5 |
| q9 | Derm7pt | 16 | 0 | 303 | 83 | 2 | 0 | 0 | 0 | 0 | 7 | 2 | 3 | 2 |
| q9 | MedThinkVQA | 1 | 0 | 720 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| q9 | MedThinkVQA | 2 | 0 | 660 | 0 | 43 | 17 | 3 | 6 | 8 | 0 | 0 | 0 | 0 |
| q9 | MedThinkVQA | 4 | 0 | 613 | 61 | 17 | 19 | 4 | 4 | 11 | 10 | 2 | 1 | 7 |
| q9 | MedThinkVQA | 8 | 0 | 580 | 112 | 8 | 8 | 1 | 4 | 3 | 12 | 4 | 1 | 7 |
| q9 | MedThinkVQA | 16 | 0 | 545 | 154 | 2 | 5 | 1 | 0 | 4 | 14 | 5 | 6 | 3 |
| mg4 | Derm7pt | 1 | 0 | 395 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| mg4 | Derm7pt | 2 | 0 | 370 | 0 | 14 | 11 | 2 | 6 | 3 | 0 | 0 | 0 | 0 |
| mg4 | Derm7pt | 4 | 0 | 353 | 27 | 8 | 7 | 1 | 3 | 3 | 0 | 0 | 0 | 0 |
| mg4 | Derm7pt | 8 | 0 | 335 | 58 | 0 | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 0 |
| mg4 | Derm7pt | 16 | 0 | 321 | 72 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 1 |
| mg4 | MedThinkVQA | 1 | 0 | 720 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| mg4 | MedThinkVQA | 2 | 0 | 653 | 0 | 34 | 33 | 7 | 8 | 18 | 0 | 0 | 0 | 0 |
| mg4 | MedThinkVQA | 4 | 0 | 602 | 84 | 15 | 18 | 7 | 5 | 6 | 1 | 0 | 0 | 1 |
| mg4 | MedThinkVQA | 8 | 0 | 530 | 170 | 8 | 12 | 4 | 1 | 7 | 0 | 0 | 0 | 0 |
| mg4 | MedThinkVQA | 16 | 0 | 487 | 221 | 4 | 6 | 2 | 2 | 2 | 2 | 1 | 0 | 1 |

### Distribution of vote mass at 16 samples

Every question with a valid draw contributes one unit of mass. Uniform assigns equal shares to its valid draws. Weighted normalizes the frozen exponential trajectory scores within that question. Neither, positive-only, negative-only and mixed partition draws by the signs of the first scored observations. Negative score, duplicate penalties, positive direct-answer probability drops and correct labels can overlap any of these groups. The last indicator uses reference labels only in this retrospective check. A change in probability mass on correct labels and a change in final accuracy can have different signs.

| Model | Dataset | Feature | Draws | Questions | Uniform % | Weighted % | Change pp |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | neither | 0 | 395 | 0.000 | 0.000 | +0.000 |
| q9 | Derm7pt | positive | 0 | 395 | 0.000 | 0.000 | +0.000 |
| q9 | Derm7pt | negative | 4827 | 395 | 76.398 | 78.239 | +1.841 |
| q9 | Derm7pt | mixed | 1488 | 395 | 23.602 | 21.761 | -1.841 |
| q9 | Derm7pt | negative score | 3705 | 395 | 58.683 | 57.134 | -1.549 |
| q9 | Derm7pt | duplicates | 3 | 395 | 0.047 | 0.023 | -0.025 |
| q9 | Derm7pt | nonzero drop | 5999 | 395 | 94.985 | 95.857 | +0.872 |
| q9 | Derm7pt | correct label | 4675 | 395 | 73.992 | 73.920 | -0.071 |
| q9 | MedThinkVQA | neither | 0 | 720 | 0.000 | 0.000 | +0.000 |
| q9 | MedThinkVQA | positive | 11520 | 720 | 100.000 | 100.000 | +0.000 |
| q9 | MedThinkVQA | negative | 0 | 720 | 0.000 | 0.000 | +0.000 |
| q9 | MedThinkVQA | mixed | 0 | 720 | 0.000 | 0.000 | +0.000 |
| q9 | MedThinkVQA | negative score | 10304 | 720 | 89.444 | 67.345 | -22.100 |
| q9 | MedThinkVQA | duplicates | 1 | 720 | 0.009 | 0.007 | -0.002 |
| q9 | MedThinkVQA | nonzero drop | 8832 | 720 | 76.667 | 71.372 | -5.295 |
| q9 | MedThinkVQA | correct label | 5177 | 720 | 44.939 | 44.945 | +0.006 |
| mg4 | Derm7pt | neither | 0 | 395 | 0.000 | 0.000 | +0.000 |
| mg4 | Derm7pt | positive | 31 | 395 | 0.491 | 0.510 | +0.020 |
| mg4 | Derm7pt | negative | 4320 | 395 | 68.366 | 69.740 | +1.374 |
| mg4 | Derm7pt | mixed | 1965 | 395 | 31.143 | 29.750 | -1.394 |
| mg4 | Derm7pt | negative score | 4457 | 395 | 70.561 | 67.571 | -2.990 |
| mg4 | Derm7pt | duplicates | 193 | 395 | 3.054 | 2.289 | -0.765 |
| mg4 | Derm7pt | nonzero drop | 5620 | 395 | 88.987 | 88.991 | +0.004 |
| mg4 | Derm7pt | correct label | 4343 | 395 | 68.772 | 68.782 | +0.010 |
| mg4 | MedThinkVQA | neither | 0 | 720 | 0.000 | 0.000 | +0.000 |
| mg4 | MedThinkVQA | positive | 11519 | 720 | 100.000 | 100.000 | -0.000 |
| mg4 | MedThinkVQA | negative | 0 | 720 | 0.000 | 0.000 | +0.000 |
| mg4 | MedThinkVQA | mixed | 0 | 720 | 0.000 | 0.000 | +0.000 |
| mg4 | MedThinkVQA | negative score | 10741 | 720 | 93.240 | 90.351 | -2.888 |
| mg4 | MedThinkVQA | duplicates | 3 | 720 | 0.026 | 0.013 | -0.013 |
| mg4 | MedThinkVQA | nonzero drop | 7259 | 720 | 63.014 | 62.812 | -0.201 |
| mg4 | MedThinkVQA | correct label | 5121 | 720 | 44.454 | 44.443 | -0.011 |

q9_cvc_acl_v4 aggregate SHA-256 8454eaee19328af0751fe1bf797fe567bc4f9e5db0667c6e8170185d29928a2b.

mg4_cvc_acl_v4 aggregate SHA-256 06cdae03ddc56aa4730263f863bd43cd22b4c88a5ac9f244900326764a7d4d9d.

### Comparison with the archived 16-sample vote

| Model | Task | Outcome % | v3 Maj % | v3 weighted % | v3 gains/losses | v4 Maj % | v4 weighted % | v4 gains/losses |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | 74.68 | 76.20 | 75.19 | 0/4 | 75.44 | 75.19 | 2/3 |
| q9 | MedThinkVQA | 43.47 | 45.00 | 44.58 | 2/5 | 44.86 | 44.86 | 6/6 |
| mg4 | Derm7pt | 69.62 | 68.61 | 68.61 | 0/0 | 69.62 | 69.87 | 1/0 |
| mg4 | MedThinkVQA | 44.31 | 45.00 | 44.44 | 2/6 | 44.58 | 44.72 | 3/2 |

Gains and losses compare weighting with unweighted majority on identical draws within that version. Outcome is shared. Both the learned policy and the verification rule changed between versions, so a cross-version difference cannot isolate either component.
