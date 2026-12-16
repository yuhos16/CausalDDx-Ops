# TASK-004 · Training claim replay for q9_pilot_a

## Training claim replay for q9_pilot_a · 2026-12-16T10:21:28Z

This post-update check uses explicit training annotations. No clinical test labels or development scores participate. The policy, pilot ranking and final adapter selection are unaffected. Positive credit for contradicted claims is a failure mode. A missing label cannot establish falsity. Derm1M supplies only positive annotations. The AUC excludes unknowns and gives half credit for ties. A dash means that only one class or no labels were available. Counts include repeated observations from the same image.

### q9_cvc_pilot_a_acl_v2

Verified all 32 updates on four policy ranks. The replay matched the question sequence, answer accuracy, gate frequency and both polarity means at every update. The verifier was domain_aligned.

| Claims | Count | AUC × 100 | True with bonus | False with bonus | Unknown with bonus |
| --- | ---: | ---: | ---: | ---: | ---: |
| Occurrences | 13,153 | 64.93 | 5,654/8,562 (66.04%) | 355/809 (43.88%) | 2,389/3,782 (63.17%) |
| One per case, concept and polarity | 4,362 | 61.12 | 1,178/1,868 (63.06%) | 173/367 (47.14%) | 1,249/2,127 (58.72%) |
| present | 8,698 | 43.06 | 3,482/4,544 (76.63%) | 320/378 (84.66%) | 2,387/3,776 (63.22%) |
| absent | 4,455 | 82.47 | 2,172/4,018 (54.06%) | 35/431 (8.12%) | 2/6 (33.33%) |
| Derm1M | 7,009 | — | 2,343/3,234 (72.45%) | 0/0 | 2,386/3,775 (63.21%) |
| Derm7pt | 4,096 | 60.34 | 1,893/3,383 (55.96%) | 302/706 (42.78%) | 3/7 (42.86%) |
| IU-Xray | 512 | 88.41 | 437/502 (87.05%) | 6/10 (60.00%) | 0/0 |
| SkinCon | 1,536 | 62.68 | 981/1,443 (67.98%) | 47/93 (50.54%) | 0/0 |

Local summary at /225045038/CausalDDx/outputs/acl_audits/claims/q9_cvc_pilot_a_acl_v2.json. SHA-256 0834d882cac7809c69ed22e09e727985531f830ea845327a45d310c63f4a288e.

## Isolate the process contribution for q9_pilot_a · 2026-12-16T10:24:00Z

After within-prompt normalization, 285/378 (75.40%) of contradicted present claims and 28/431 (6.50%) of contradicted absent claims in q9_cvc_pilot_a_acl_v2 receive positive process credit. These are local terms on observation spans. The sign of the entire policy update also depends on terminal rewards, gating and the policy objective.

This descriptive replay follows the first pilot. It applies the training function with a zero terminal reward to isolate the process contribution, retaining all unlabeled observations in their original groups. Absolute values at most 1e-6 count as ties. No results from this analysis enter the selector.

### q9_cvc_pilot_a_acl_v2

The step coefficient is 0.25. In 223 prompts with both true and false observations, the average process contribution favored the true claims in 131, favored contradicted claims in 87 and tied in 5. The mean within-prompt difference was +0.0745.

| Claims | Positive raw on false | Positive process on false | Mean on false | Positive process on true | Mean on true | Positive process on unknown |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Occurrences | 355/809 (43.88%) | 313/809 (38.69%) | -0.0504 | 3,567/8,562 (41.66%) | +0.0181 | 1,764/3,782 (46.64%) |
| One per case, concept and polarity | 173/367 (47.14%) | 161/367 (43.87%) | -0.0463 | 860/1,868 (46.04%) | +0.0080 | 888/2,127 (41.75%) |
| present | 320/378 (84.66%) | 285/378 (75.40%) | +0.1723 | 2,546/4,544 (56.03%) | +0.0525 | 1,762/3,776 (46.66%) |
| absent | 35/431 (8.12%) | 28/431 (6.50%) | -0.2458 | 1,021/4,018 (25.41%) | -0.0207 | 2/6 (33.33%) |
| Derm1M | — | — | — | 1,877/3,234 (58.04%) | +0.0352 | 1,762/3,775 (46.68%) |
| Derm7pt | 302/706 (42.78%) | 268/706 (37.96%) | -0.0534 | 1,537/3,383 (45.43%) | +0.0113 | 2/7 (28.57%) |
| IU-Xray | 6/10 (60.00%) | 6/10 (60.00%) | -0.0559 | 20/502 (3.98%) | +0.0011 | — |
| SkinCon | 47/93 (50.54%) | 39/93 (41.94%) | -0.0270 | 133/1,443 (9.22%) | +0.0017 | — |

Local summary at /225045038/CausalDDx/outputs/acl_audits/claim_credit/q9_cvc_pilot_a_acl_v2.json. SHA-256 2b9e1c65b096f1dd0826a090efdfce536857b7b56ee389548f16bf517053a05c.

## Training claim replay for q9_pilot_b · 2026-12-16T10:30:38Z

This post-update check uses explicit training annotations. No clinical test labels or development scores participate. The policy, pilot ranking and final adapter selection are unaffected. Positive credit for contradicted claims is a failure mode. A missing label cannot establish falsity. Derm1M supplies only positive annotations. The AUC excludes unknowns and gives half credit for ties. A dash means that only one class or no labels were available. Counts include repeated observations from the same image.

### q9_cvc_pilot_b_acl_v2

Verified all 32 updates on four policy ranks. The replay matched the question sequence, answer accuracy, gate frequency and both polarity means at every update. The verifier was domain_aligned.

| Claims | Count | AUC × 100 | True with bonus | False with bonus | Unknown with bonus |
| --- | ---: | ---: | ---: | ---: | ---: |
| Occurrences | 13,172 | 61.78 | 5,720/8,545 (66.94%) | 421/844 (49.88%) | 2,411/3,783 (63.73%) |
| One per case, concept and polarity | 4,369 | 59.09 | 1,189/1,874 (63.45%) | 192/381 (50.39%) | 1,237/2,114 (58.51%) |
| present | 8,853 | 44.30 | 3,546/4,610 (76.92%) | 389/465 (83.66%) | 2,410/3,778 (63.79%) |
| absent | 4,319 | 83.38 | 2,174/3,935 (55.25%) | 32/379 (8.44%) | 1/5 (20.00%) |
| Derm1M | 7,029 | — | 2,364/3,252 (72.69%) | 0/0 | 2,409/3,777 (63.78%) |
| Derm7pt | 4,095 | 57.68 | 1,938/3,355 (57.76%) | 360/734 (49.05%) | 2/6 (33.33%) |
| IU-Xray | 512 | 86.38 | 437/500 (87.40%) | 8/12 (66.67%) | 0/0 |
| SkinCon | 1,536 | 61.19 | 981/1,438 (68.22%) | 53/98 (54.08%) | 0/0 |

Local summary at /225045038/CausalDDx/outputs/acl_audits/claims/q9_cvc_pilot_b_acl_v2.json. SHA-256 9dd623fdcf23d86554f1370569414250b2a85375c5d508fcb540cc455ba2aefd.

## Isolate the process contribution for q9_pilot_b · 2026-12-16T10:30:55Z

After within-prompt normalization, 358/465 (76.99%) of contradicted present claims and 26/379 (6.86%) of contradicted absent claims in q9_cvc_pilot_b_acl_v2 receive positive process credit. These are local terms on observation spans. The sign of the entire policy update also depends on terminal rewards, gating and the policy objective.

This descriptive replay follows the first pilot. It applies the training function with a zero terminal reward to isolate the process contribution, retaining all unlabeled observations in their original groups. Absolute values at most 1e-6 count as ties. No results from this analysis enter the selector.

### q9_cvc_pilot_b_acl_v2

The step coefficient is 0.5. In 227 prompts with both true and false observations, the average process contribution favored the true claims in 124, favored contradicted claims in 97 and tied in 6. The mean within-prompt difference was +0.1100.

| Claims | Positive raw on false | Positive process on false | Mean on false | Positive process on true | Mean on true | Positive process on unknown |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Occurrences | 421/844 (49.88%) | 384/844 (45.50%) | -0.0711 | 3,867/8,545 (45.25%) | +0.0331 | 2,061/3,783 (54.48%) |
| One per case, concept and polarity | 192/381 (50.39%) | 187/381 (49.08%) | -0.0777 | 931/1,874 (49.68%) | +0.0040 | 1,027/2,114 (48.58%) |
| present | 389/465 (83.66%) | 358/465 (76.99%) | +0.2998 | 2,824/4,610 (61.26%) | +0.0998 | 2,060/3,778 (54.53%) |
| absent | 32/379 (8.44%) | 26/379 (6.86%) | -0.5261 | 1,043/3,935 (26.51%) | -0.0451 | 1/5 (20.00%) |
| Derm1M | — | — | — | 2,109/3,252 (64.85%) | +0.0681 | 2,059/3,777 (54.51%) |
| Derm7pt | 360/734 (49.05%) | 331/734 (45.10%) | -0.0745 | 1,605/3,355 (47.84%) | +0.0168 | 2/6 (33.33%) |
| IU-Xray | 8/12 (66.67%) | 8/12 (66.67%) | -0.0421 | 20/500 (4.00%) | +0.0010 | — |
| SkinCon | 53/98 (54.08%) | 45/98 (45.92%) | -0.0492 | 133/1,438 (9.25%) | +0.0034 | — |

Local summary at /225045038/CausalDDx/outputs/acl_audits/claim_credit/q9_cvc_pilot_b_acl_v2.json. SHA-256 fc4b5a5652c34f2dab9de57f23d56ad417a1ef7b02941115df8ffd7759597d25.

## Direct 1B does not pass the present-claim gate · 2026-12-16T11:09:15Z

The first 1B replay, using the frozen SFT adapter on Stage 1's bare binary question and Answer prefix, yields 0.709 present AUC and 0.945 absent AUC. It gives 234/378 contradicted present claims positive process credit. Their mean contribution is +0.072. This version cannot enter training. The 1A prior pass is running on eight GPUs over the entire explicit training annotation set. It extends the estimated five-minute check because the saved pilot receipts contain scores and concept hashes, without the underlying decoder logits.

All 13,153 observations remain in their exact prompt groups. 13,133 map to original queries, including all 9,371 labelled claims. The other 20 have no explicit labels and no matching concept name in the training vocabulary. They receive neutral credit in this replay and are excluded from label-based AUC. I will check sensitivity to retaining their original scores. The saved policy logs have not been altered.

I will also evaluate 1B with the unedited SFT log-odds queried in its actual trained XML format at the observation status position. The native answer uses one present token and two absent tokens in both families. I will score both absent tokens. All candidates keep the identical frozen base FiLM shift. The no-mean process term uses beta 0.25 times raw score divided by the within-group population standard deviation plus 0.25. This denominator bounds the additive process term by one when all claims are identical.
