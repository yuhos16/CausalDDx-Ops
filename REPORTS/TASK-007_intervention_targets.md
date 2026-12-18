# TASK-007 · Qwen3.5-9B intervention targets in matched training groups

## Qwen3.5-9B intervention targets in matched training groups · 2026-12-17T22:12:09Z

On Qwen3.5-9B, 388 of 496 v5 diagnosis groups with exactly one positive criterion yielded no supported mention of that criterion across eight responses. The answer-flip check targeted the positive in 47/220 correct responses that mentioned it, compared with 9/204 for v4. Across repeated exposures, 13 of 76 training cases had at least one such v5 intervention.

### From available findings to selected interventions

“Any positive” covers free Derm7pt diagnoses with at least one positive annotation. “One positive” is the nested subset with exactly one. The three direct panels count prompts asking about an annotated positive. A hit is an aligned positive mention consistent with the annotation, with no opposite mention of that criterion in the same response. Other findings may be incorrect. An exact final answer and at least one aligned claim are required for the answer-flip check. Individual claims also have separate process rewards. The training code chooses the first highest-scoring original claim, ignoring repeats. A selected positive must itself be a hit.

| Training prompt | Policy | Responses | Exact answer | Hit | Exact and hit | Selected positive |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Any positive | v4 | 13,072 | 10,917 | 4,730 | 4,151 | 2,212 |
| Any positive | v5 | 13,072 | 11,079 | 4,773 | 4,231 | 3,287 |
| One positive | v4 | 3,968 | 3,490 | 227 | 204 | 9 |
| One positive | v5 | 3,968 | 3,508 | 249 | 220 | 47 |
| Checklist | v4 | 4,632 | 2,805 | 2,805 | 2,805 | 2,805 |
| Checklist | v5 | 4,632 | 2,784 | 2,784 | 2,784 | 2,784 |
| SkinCon | v4 | 9,496 | 9,195 | 9,195 | 9,195 | 9,195 |
| SkinCon | v5 | 9,496 | 9,205 | 9,205 | 9,205 | 9,205 |
| IU-Xray | v4 | 1,336 | 1,287 | 1,287 | 1,287 | 1,287 |
| IU-Xray | v5 | 1,336 | 1,289 | 1,289 | 1,289 | 1,289 |

Each group consists of eight responses to the same prompt at one update. The following columns count groups with at least one event, except for the explicit zero column. The last column pools repeated exposures by source case. The groups and cases have different denominators.

| Prompt | Policy | Groups | Zero hits | Any hit | Any exact and hit | Any selected positive | Cases with selected positive |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Any positive | v4 | 1,634 | 742 | 892 | 782 | 401 | 77/234 |
| Any positive | v5 | 1,634 | 722 | 912 | 812 | 575 | 106/234 |
| One positive | v4 | 496 | 397 | 99 | 90 | 6 | 3/76 |
| One positive | v5 | 496 | 388 | 108 | 95 | 30 | 13/76 |
| Checklist | v4 | 579 | 141 | 438 | 438 | 438 | 171/234 |
| Checklist | v5 | 579 | 146 | 433 | 433 | 433 | 171/234 |
| SkinCon | v4 | 1,187 | 14 | 1,173 | 1,173 | 1,173 | 1,038/1,049 |
| SkinCon | v5 | 1,187 | 11 | 1,176 | 1,176 | 1,176 | 1,039/1,049 |
| IU-Xray | v4 | 167 | 3 | 164 | 164 | 164 | 103/105 |
| IU-Xray | v5 | 167 | 3 | 164 | 164 | 164 | 103/105 |

### Targets among eligible diagnosis responses

The six categories after Eligible partition the selected claims by agreement with the annotations. Conflicts group both signs for a labelled finding. Unlabelled claims lack the requested annotation. Mixed ties count responses where the maximum included a supported positive and a different category. The production order resolves these ties.

| Panel | Policy | Eligible | Supported + | Supported − | False + | False − | Unlabelled | Conflict | Mixed ties |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Any positive | v4 | 10,917 | 2,212 | 8,589 | 73 | 28 | 14 | 1 | 14 |
| Any positive | v5 | 11,079 | 3,287 | 7,633 | 125 | 22 | 11 | 1 | 7 |
| One positive | v4 | 3,490 | 9 | 3,475 | 1 | 3 | 2 | 0 | 2 |
| One positive | v5 | 3,508 | 47 | 3,454 | 5 | 1 | 1 | 0 | 0 |

Among responses with both a correct diagnosis and a hit, the next three columns partition targets. The last two columns give overlapping counts among selected positives. The gate flag records attenuation of positive outcome credit. A nonpositive score refers to the selected aligned claim itself. The training receipts contain no per-response magnitude of the flip reward or parameter gradient.

| Panel | Policy | Exact and hit | Supported + | Supported − | Other | Selected + and gated | Selected + with score ≤0 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Any positive | v4 | 4,151 | 2,212 | 1,923 | 16 | 213 | 39 |
| Any positive | v5 | 4,231 | 3,287 | 923 | 21 | 122 | 6 |
| One positive | v4 | 204 | 9 | 195 | 0 | 0 | 0 |
| One positive | v5 | 220 | 47 | 173 | 0 | 1 | 0 |

### Changing only the calibration on the same v4 responses

For v4 responses with an exact answer and a hit, we held claim order, polarity and correctness fixed. We recovered the pre-calibration margin for first mentions, rounded it to ten decimal places as in the training replay, and applied the locked v5 Derm7pt route. Saturated first scores make inversion ambiguous. We excluded those responses and show their count separately. Retained, gained, lost and neither refer to selection of a supported positive on that same response. The target counts from v5 training above involve new rollouts.

| Panel | Replayed | Excluded | Retained | Gained | Lost | Neither | Selected + after replay | Mixed ties after replay |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Any positive | 4,151 | 0 | 2,211 | 1,058 | 1 | 881 | 3,269 | 5 |
| One positive | 204 | 0 | 9 | 45 | 0 | 150 | 54 | 0 |

Only the intervention target is reconstructed. No counterfactual reward amount, new answer or clinical effect follows from the fixed-response replay. The same 600 updates, seed 2027 and prompt ordering underlie both streams. These are training observations with repeated exposure. No development or test predictions entered this calculation.

All 600 logged counts of eligible answer-flip checks agreed for each run across the full schedule. The [audit script](https://github.com/yuhos16/CausalDDx/blob/007b270074ca4642742587628cb2f256ca53404e/scripts/audit_v5_flip_targets.py) and its tests are the only changes relative to the previous code revision. All four cohort configurations passed 487 tests each with five warnings per suite.

| Policy | Eligible across all formats | Aggregate SHA-256 |
| --- | ---: | ---: |
| q9_cvc_acl_v4 | 126,483 | b13d3b0a9b74fff038dd3ebbd62ca05c87ba8aebefa0b09e684b29a6aaa1c7bd |
| q9_cvc_acl_v5 | 126,646 | ffefe4436e06be9c540b6fe4d27210335fc0f6f41f246fab8d161c42b62fbe8b |

## MedGemma-4B intervention targets in matched training groups · 2026-12-18T00:01:31Z

On MedGemma-4B, 381 of 496 v5 diagnosis groups with exactly one positive criterion yielded no supported mention of that criterion across eight responses. The answer-flip check targeted the positive in 73/321 correct responses that mentioned it, compared with 54/303 for v4. Across repeated exposures, 2 of 76 training cases had at least one such v5 intervention.

### From available findings to selected interventions

“Any positive” covers free Derm7pt diagnoses with at least one positive annotation. “One positive” is the nested subset with exactly one. The three direct panels count prompts asking about an annotated positive. A hit is an aligned positive mention consistent with the annotation, with no opposite mention of that criterion in the same response. Other findings may be incorrect. An exact final answer and at least one aligned claim are required for the answer-flip check. Individual claims also have separate process rewards. The training code chooses the first highest-scoring original claim, ignoring repeats. A selected positive must itself be a hit.

| Training prompt | Policy | Responses | Exact answer | Hit | Exact and hit | Selected positive |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Any positive | v4 | 13,072 | 8,695 | 4,266 | 3,178 | 1,583 |
| Any positive | v5 | 13,072 | 8,860 | 4,602 | 3,436 | 1,848 |
| One positive | v4 | 3,968 | 2,799 | 370 | 303 | 54 |
| One positive | v5 | 3,968 | 2,790 | 388 | 321 | 73 |
| Checklist | v4 | 4,632 | 2,278 | 2,275 | 2,275 | 2,275 |
| Checklist | v5 | 4,632 | 2,170 | 2,168 | 2,168 | 2,168 |
| SkinCon | v4 | 9,496 | 9,079 | 9,074 | 9,074 | 9,073 |
| SkinCon | v5 | 9,496 | 8,986 | 8,984 | 8,984 | 8,982 |
| IU-Xray | v4 | 1,336 | 1,211 | 1,210 | 1,210 | 1,210 |
| IU-Xray | v5 | 1,336 | 1,220 | 1,218 | 1,218 | 1,218 |

Each group consists of eight responses to the same prompt at one update. The following columns count groups with at least one event, except for the explicit zero column. The last column pools repeated exposures by source case. The groups and cases have different denominators.

| Prompt | Policy | Groups | Zero hits | Any hit | Any exact and hit | Any selected positive | Cases with selected positive |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Any positive | v4 | 1,634 | 665 | 969 | 730 | 343 | 59/234 |
| Any positive | v5 | 1,634 | 685 | 949 | 740 | 363 | 57/234 |
| One positive | v4 | 496 | 361 | 135 | 104 | 21 | 3/76 |
| One positive | v5 | 496 | 381 | 115 | 91 | 20 | 2/76 |
| Checklist | v4 | 579 | 222 | 357 | 357 | 357 | 143/234 |
| Checklist | v5 | 579 | 233 | 346 | 346 | 346 | 142/234 |
| SkinCon | v4 | 1,187 | 27 | 1,160 | 1,160 | 1,160 | 1,030/1,049 |
| SkinCon | v5 | 1,187 | 35 | 1,152 | 1,152 | 1,152 | 1,025/1,049 |
| IU-Xray | v4 | 167 | 12 | 155 | 155 | 155 | 98/105 |
| IU-Xray | v5 | 167 | 12 | 155 | 155 | 155 | 98/105 |

### Targets among eligible diagnosis responses

The six categories after Eligible partition the selected claims by agreement with the annotations. Conflicts group both signs for a labelled finding. Unlabelled claims lack the requested annotation. Mixed ties count responses where the maximum included a supported positive and a different category. The production order resolves these ties.

| Panel | Policy | Eligible | Supported + | Supported − | False + | False − | Unlabelled | Conflict | Mixed ties |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Any positive | v4 | 8,695 | 1,583 | 6,115 | 224 | 371 | 402 | 0 | 57 |
| Any positive | v5 | 8,860 | 1,848 | 6,325 | 200 | 377 | 109 | 1 | 35 |
| One positive | v4 | 2,799 | 54 | 2,543 | 73 | 32 | 97 | 0 | 0 |
| One positive | v5 | 2,790 | 73 | 2,582 | 78 | 38 | 18 | 1 | 0 |

Among responses with both a correct diagnosis and a hit, the next three columns partition targets. The last two columns give overlapping counts among selected positives. The gate flag records attenuation of positive outcome credit. A nonpositive score refers to the selected aligned claim itself. The training receipts contain no per-response magnitude of the flip reward or parameter gradient.

| Panel | Policy | Exact and hit | Supported + | Supported − | Other | Selected + and gated | Selected + with score ≤0 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Any positive | v4 | 3,178 | 1,583 | 1,323 | 272 | 371 | 174 |
| Any positive | v5 | 3,436 | 1,848 | 1,436 | 152 | 312 | 118 |
| One positive | v4 | 303 | 54 | 243 | 6 | 10 | 1 |
| One positive | v5 | 321 | 73 | 246 | 2 | 20 | 0 |

### Changing only the calibration on the same v4 responses

For v4 responses with an exact answer and a hit, we held claim order, polarity and correctness fixed. We recovered the pre-calibration margin for first mentions, rounded it to ten decimal places as in the training replay, and applied the locked v5 Derm7pt route. Saturated first scores make inversion ambiguous. We excluded those responses and show their count separately. Retained, gained, lost and neither refer to selection of a supported positive on that same response. The target counts from v5 training above involve new rollouts.

| Panel | Replayed | Excluded | Retained | Gained | Lost | Neither | Selected + after replay | Mixed ties after replay |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Any positive | 3,176 | 2 | 1,551 | 33 | 32 | 1,560 | 1,584 | 55 |
| One positive | 303 | 0 | 54 | 0 | 0 | 249 | 54 | 0 |

Only the intervention target is reconstructed. No counterfactual reward amount, new answer or clinical effect follows from the fixed-response replay. The same 600 updates, seed 2027 and prompt ordering underlie both streams. These are training observations with repeated exposure. No development or test predictions entered this calculation.

All 600 logged counts of eligible answer-flip checks agreed for each run across the full schedule. The [audit script](https://github.com/yuhos16/CausalDDx/blob/007b270074ca4642742587628cb2f256ca53404e/scripts/audit_v5_flip_targets.py) and its tests were the only changes in that revision. All four cohort configurations passed 487 tests each with five warnings for that revision. The subsequent [reporting revision](TASK-007_reconciliation.md) changes the table exporter, documentation and tests.

| Policy | Eligible across all formats | Aggregate SHA-256 |
| --- | ---: | ---: |
| mg4_cvc_acl_v4 | 119,896 | 56993ff3233a0a088849a0089ddd220e3107ca37b86adcb84605f5b9a6340b23 |
| mg4_cvc_acl_v5 | 120,130 | dcda6264ca29a015dfeda4304c028a58e91d6b54965adcfb408c87bdc0d65956 |
