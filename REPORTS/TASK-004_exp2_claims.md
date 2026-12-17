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

## FEEDBACK 003 calibration gates remain closed · 2026-12-16T11:13:13Z

The FEEDBACK/003 replay blocks the 600-step CVC launch. The two original formulations did not pass. The SFT-native observation query passed both AUC thresholds and gave 55/378 contradicted present claims positive credit, but its mean process credit on contradicted absent claims is still positive. All three outcomes persist when the 20 unmatched unlabelled occurrences retain their original scores. The matched 600-step Occlusion-VPMI run is using all eight GPUs while the CVC gate is closed. It uses the original shared SFT adapter and schedule on the ACL cohort. No filtered task was resumed.

All 13,153 original occurrences were kept in the 1,024 groups of eight trajectories. All 9,371 labelled observations map to the training queries. 20 occurrences of 19 unlabelled, out-of-vocabulary names have only one-way hashes. Their neutral contributions were checked against retaining their previous score. Regrouped bfloat16 frozen replay on 13,133 resolved occurrences reproduced the earlier raw scores to mean absolute error 0.01331, maximum 0.24828. Recomputed pairs were common to every calibration. The eight-worker original logit pass took 378 s, longer than the five-minute estimate, including all 78,012 annotated training slots.

The 1A decision midpoint and balanced RMS scale used 54 concepts with both signs, with the componentwise medians as fallback. The direct 1B query uses the Stage 1 binary prefix. Native 1B uses the actual frozen SFT template up to the observation status and includes the second absent token. The frozen base FiLM causal difference is common to all. Local credit is 0.25 times the bounded score divided by the population standard deviation plus 0.25, without mean subtraction.

| Candidate | Present AUC | Absent AUC | False present with bonus | False absent with bonus | True present mean | False present mean | True absent mean | False absent mean | Gate |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 1A | 0.53253 | 0.76091 | 258/378 | 119/431 | +0.09522 | +0.06628 | +0.17253 | -0.07138 | Fail |
| 1B | 0.70889 | 0.94483 | 234/378 | 100/431 | +0.23174 | +0.07165 | +0.54000 | -0.08660 | Fail |
| 1B_native | 0.80034 | 0.95002 | 55/378 | 273/431 | +0.15290 | -0.11310 | +0.60878 | +0.08496 | Fail |

The two frozen SFT probes exhibit opposite directional failures. I will test a conservative variant of 1B requiring both probe formats to support a claim. The same frozen base pair supplies the causal shift. I will also check an unweighted probability mixture of the same two probes. The same four sign requirements and AUC and error thresholds remain binding. I will use pilot B as an independent trajectory check and explicitly account for overlap in the training cases.

Local summary at /225045038/CausalDDx/outputs/acl_audits/calibration/summary.json. SHA-256 2a4d9425ea5b13382c91e0584fd3707307540ee95ff35009fab5c15abc9a1fab.

## Conservative frozen SFT calibration passes the pilot A replay · 2026-12-16T11:15:08Z

The conservative 1B extension passes all FEEDBACK/003 thresholds on the saved training pilot. Present AUC is 0.79979, absent AUC is 0.94505 and 55 of 378 contradicted present claims receive positive process credit (14.55%, previously 75.40%). The same gate passes when the 20 unlabelled claims without recoverable names keep their old scores.

Both forms of the unedited claim are answered by the identical frozen SFT adapter. One probe uses the direct binary prefix. The other uses the trained XML observation status. Both must agree with the claimed sign, and the target intervention must move the frozen base decoder in the opposite direction, for credit to be positive. We take the minimum of the three signed margins before tanh at temperature 1.5. The localized term is beta 0.25 times that score divided by the within-group population standard deviation plus 0.25, with no subtraction of the mean. A score of zero produces exactly zero process credit. The causal difference uses the original Stage 1 editor and base weights.

The first two individual 1B queries failed on complementary polarities. The conservative rule and a probability mixture were specified in the previous report after that failure. These are further training-fold variants. The replay covers all 1,024 training groups and every labelled claim. The decision is exploratory because pilot A motivated this extension. It is not evidence of held-out clinical accuracy or immunity to reward hacking.

| Frozen SFT sign rule | Present AUC | Absent AUC | False present with bonus | False absent with bonus | True present mean | False present mean | True absent mean | False absent mean | Gate |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 1A | 0.53253 | 0.76091 | 258/378 | 119/431 | +0.09522 | +0.06628 | +0.17253 | -0.07138 | Fail |
| 1B | 0.70889 | 0.94483 | 234/378 | 100/431 | +0.23174 | +0.07165 | +0.54000 | -0.08660 | Fail |
| 1B_native | 0.80034 | 0.95002 | 55/378 | 273/431 | +0.15290 | -0.11310 | +0.60878 | +0.08496 | Fail |
| 1B_conservative | 0.79979 | 0.94505 | 55/378 | 100/431 | +0.14886 | -0.13510 | +0.52549 | -0.11617 | Pass |
| 1B_mixture | 0.76134 | 0.94707 | 135/378 | 179/431 | +0.19947 | -0.02288 | +0.58104 | -0.01033 | Fail |

The original formulations and restored-score sensitivity were also recomputed. The uncalibrated run remains stopped. Before v3 I will verify the deployed code with original prompt groups on GPUs and report both pilot trajectories. Pilot B uses the same training question schedule as A. The 600-step run and ablations will start from the shared SFT adapter. SHA-256 of /225045038/CausalDDx/outputs/acl_audits/calibration/consensus.json is 0ceb359fd61561b4830600a0c5631969ed1cbfa50c8edaa0ecd07257645c4e2d.

## Deployable CVC verifier replay passes · 2026-12-16T11:23:39Z

The deployed CVC verifier and loss pass on original pilot A groups. V3 is ready for 600 matched updates. The run replays the two training pilots on eight GPUs and calls the same frozen scoring and advantage functions as the optimizer. The additional pilot B replay shares A's training questions. It is a check on other trajectories and has no role in selection.

| Pilot | Recorded | Unresolved | Present AUC | Absent AUC | False present with credit | True present | False present | True absent | False absent | Gate |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| q9_cvc_pilot_a_acl_v2 | 13153 | 20 | 0.79987 | 0.94459 | 55/378 | +0.14821 | -0.13449 | +0.52523 | -0.11437 | Pass |
| q9_cvc_pilot_b_acl_v2 | 13172 | 18 | 0.81413 | 0.94943 | 58/465 | +0.14872 | -0.14763 | +0.52610 | -0.11113 | Pass |

The four means are local process contributions. Unmatched hashes were verified to be unlabelled. Pilot A governs promotion with both neutral and restored original contributions for those names. The largest discrepancy between split and joint frozen verification at update two was 0 across both pilot replays. All 335 tests passed on each of four cohort configurations. No clinical test prediction or label entered this gate.

Local result at /225045038/CausalDDx/outputs/acl_audits/calibration/deploy.json. SHA-256 208f199e7130e8d42c87719d1f9076ed96c3b36ff01c44596d4e8962459d6a1b. [Implementation](https://github.com/yuhos16/CausalDDx/blob/067e289/docs/ACL_SPRINT2.md#feedback003-calibration-and-signed-local-credit).

## Set the case-level CVC check before the 184-update comparison · 2026-12-16T11:30:32Z

The new policy passed its live four-rank verification at step two with maximum discrepancy 0. The first three-step checkpoint was published. After the v3 step-200 snapshot, I will compare the two jobs through step 184 using their existing audit packets. All cases from the calibration pilot are excluded, including later occurrences. The comparison will count both making a contradicted assertion and crediting it. The jobs share prompt order, while sampled text can differ. The results will have no effect on the locked recipe. The incomplete v2 run will stay checkpointed.

The [protocol](https://github.com/yuhos16/CausalDDx/blob/main/docs/ACL_SPRINT2.md#training-diagnostic-beyond-the-pilot) uses equal case weights after averaging prompts per case and a paired case bootstrap. All 337 tests passed in each of four cohort settings. The new matrix also replayed all 69 existing ACL rows from 185,044 generated outputs and 33,773 independent probe edits with no point discrepancies.

## Compare on-policy evidence beyond pilot A cases · 2026-12-16T12:02:05Z

The chance that a prompt's eight training trajectories included a contradicted present claim with positive local credit changed from 2.16% in v2 to 0.50% in v3. The paired difference was -1.66 [-2.07, -1.26] percentage points. The change in expressing such a claim regardless of credit was -1.47 [-1.79, -1.16] points. The intervals describe across-case variation. The mechanism and the generated observations both changed.

Both jobs have identical initial adapters, all 184 prompt digests and 17 configuration fields in common. I excluded all 950 cases seen in steps 1–32, including later repeats. This leaves 4,097 prompt groups on 3,514 distinct training cases. They remain part of training. The readings are a diagnostic of policy behavior and reward assignment. They are not clinical results or a new test split.

| At least one instance among eight generations | V2 % | V3 % | V3 minus V2, pp [95% interval] |
| --- | ---: | ---: | ---: |
| Explicitly false present | 3.39 | 1.92 | -1.47 [-1.79, -1.16] |
| Explicitly false absent | 1.46 | 1.95 | +0.48 [+0.29, +0.68] |
| Positive credit for false present | 2.16 | 0.50 | -1.66 [-2.07, -1.26] |
| Positive credit for false absent | 0.35 | 0.56 | +0.21 [-0.02, +0.43] |
| Positive credit for true present | 42.95 | 50.57 | +7.62 [+6.11, +9.13] |
| Positive credit for true absent | 2.66 | 21.74 | +19.08 [+17.82, +20.31] |
| Positive credit for an unlabelled claim | 53.37 | 60.12 | +6.74 [+5.63, +7.87] |

I counted the event once per prompt, averaged over prompts from each case and gave the same weight to every case. I resampled paired case means 10,000 times with seed 2027. These percentile intervals have no adjustment for multiple comparisons. The following table counts observations with multiplicity. Its denominators differ from the prompt-level rates above.

| Run | Polarity | Raw AUC | True with positive credit | False with positive credit | Unlabelled | True mean | False mean |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v2 | present | 0.4467 | 9,580/18,903 | 801/1,209 | 19,498 | +0.0228 | +0.0717 |
| q9_cvc_acl_v2 | absent | 0.7482 | 2,793/12,397 | 104/333 | 15 | -0.0082 | -0.1473 |
| q9_cvc_acl_v3 | present | 0.7583 | 13,030/17,764 | 146/459 | 21,331 | +0.2247 | -0.0139 |
| q9_cvc_acl_v3 | absent | 0.9249 | 12,330/13,135 | 343/746 | 13 | +0.7203 | +0.0424 |

Local aggregate at /225045038/CausalDDx/outputs/acl_audits/claim_credit/paired_prefix.json. SHA-256 5e748ef4b4a7b650e783cb64a85837a9d0737ec74383df1a4701aba85a684c67. The v2 checkpoint stays closed at 184 steps.

## Training claim replay for q9_cvc3 · 2026-12-16T13:04:11Z

This post-update check uses explicit training annotations. No clinical test labels or development scores participate. The policy, pilot ranking and final adapter selection are unaffected. Positive credit for contradicted claims is a failure mode. A missing label cannot establish falsity. Derm1M supplies only positive annotations. The AUC excludes unknowns and gives half credit for ties. A dash means that only one class or no labels were available. Counts include repeated observations from the same image.

### q9_cvc_acl_v3

Verified all 600 updates on four policy ranks. The replay matched the question sequence, answer accuracy, gate frequency and both polarity means at every update. The verifier was calibrated_consensus_aligned.

| Claims | Count | AUC × 100 | True with bonus | False with bonus | Unknown with bonus |
| --- | ---: | ---: | ---: | ---: | ---: |
| Occurrences | 251,450 | 85.41 | 135,951/158,743 (85.64%) | 3,433/8,112 (42.32%) | 65,190/84,595 (77.06%) |
| One per case, concept and polarity | 47,491 | 83.64 | 13,333/17,774 (75.01%) | 198/979 (20.22%) | 17,677/28,738 (61.51%) |
| present | 159,612 | 79.10 | 56,229/72,362 (77.71%) | 1,027/2,737 (37.52%) | 65,154/84,513 (77.09%) |
| absent | 91,838 | 91.58 | 79,722/86,381 (92.29%) | 2,406/5,375 (44.76%) | 36/82 (43.90%) |
| Derm1M | 136,247 | — | 39,451/51,766 (76.21%) | 0/0 | 65,136/84,481 (77.10%) |
| Derm7pt | 76,803 | 87.83 | 60,904/69,713 (87.36%) | 2,778/6,976 (39.82%) | 54/114 (47.37%) |
| IU-Xray | 9,600 | 94.43 | 8,827/9,520 (92.72%) | 24/80 (30.00%) | 0/0 |
| SkinCon | 28,800 | 92.04 | 26,769/27,744 (96.49%) | 631/1,056 (59.75%) | 0/0 |
| Steps 1 to 200 | 85,006 | 85.10 | 44,975/54,320 (82.80%) | 1,058/3,262 (32.43%) | 18,073/27,424 (65.90%) |
| Steps 201 to 400 | 86,810 | 84.82 | 46,272/53,546 (86.42%) | 1,229/2,504 (49.08%) | 24,808/30,760 (80.65%) |
| Steps 401 to 600 | 79,634 | 86.17 | 44,704/50,877 (87.87%) | 1,146/2,346 (48.85%) | 22,309/26,411 (84.47%) |

Local summary at /225045038/CausalDDx/outputs/acl_audits/claims/q9_cvc_acl_v3.json. SHA-256 93ef0b25eb47715f7697d39b76d5c7705c18b538cce2bc914e4f41d67c611d87.

## Isolate the process contribution for q9_cvc3 · 2026-12-16T13:04:37Z

After scaling within each prompt, 1,027/2,737 (37.52%) of contradicted present claims and 2,406/5,375 (44.76%) of contradicted absent claims in q9_cvc_acl_v3 receive positive process credit. These are local terms on observation spans. The sign of the entire policy update also depends on terminal rewards, gating and the policy objective.

This descriptive replay follows the first pilot. The v3 runs divide by the group standard deviation plus 0.25 and never subtract the group mean. The earlier pilots used subtraction. It applies the training function with a zero terminal reward to isolate the process contribution, retaining all unlabeled observations in their original groups. Absolute values at most 1e-6 count as ties. No results from this analysis enter the selector.

### q9_cvc_acl_v3

The step coefficient is 0.25. In 1,732 prompts with both true and false observations, the average process contribution favored the true claims in 1,516, favored contradicted claims in 202 and tied in 14. The mean within-prompt difference was +0.2230.

| Claims | Positive raw on false | Positive process on false | Mean on false | Positive process on true | Mean on true | Positive process on unknown |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Occurrences | 3,433/8,112 (42.32%) | 3,433/8,112 (42.32%) | +0.0110 | 135,951/158,743 (85.64%) | +0.4684 | 65,190/84,595 (77.06%) |
| One per case, concept and polarity | 198/979 (20.22%) | 198/979 (20.22%) | -0.1272 | 13,333/17,774 (75.01%) | +0.3577 | 17,677/28,738 (61.51%) |
| present | 1,027/2,737 (37.52%) | 1,027/2,737 (37.52%) | -0.0018 | 56,229/72,362 (77.71%) | +0.2959 | 65,154/84,513 (77.09%) |
| absent | 2,406/5,375 (44.76%) | 2,406/5,375 (44.76%) | +0.0176 | 79,722/86,381 (92.29%) | +0.6130 | 36/82 (43.90%) |
| Derm1M | — | — | — | 39,451/51,766 (76.21%) | +0.2402 | 65,136/84,481 (77.10%) |
| Derm7pt | 2,778/6,976 (39.82%) | 2,778/6,976 (39.82%) | -0.0110 | 60,904/69,713 (87.36%) | +0.4334 | 54/114 (47.37%) |
| IU-Xray | 24/80 (30.00%) | 24/80 (30.00%) | -0.1897 | 8,827/9,520 (92.72%) | +0.8634 | — |
| SkinCon | 631/1,056 (59.75%) | 631/1,056 (59.75%) | +0.1718 | 26,769/27,744 (96.49%) | +0.8468 | — |

Local summary at /225045038/CausalDDx/outputs/acl_audits/claim_credit/q9_cvc_acl_v3.json. SHA-256 26e28412c6edb510d38541d20f05bc5a8460760f7b3b2b8aa7af2e1b9cacc145.

## Measure recurrence and scaling of errors in q9_cvc_acl_v3 · 2026-12-16T13:07:27Z

Post hoc training audit for q9_cvc_acl_v3. Positive local credit reached 1,027/2,737 (37.52%) of false present occurrences and 2,406/5,375 (44.76%) of false absent occurrences. After averaging within each distinct case, concept and polarity the counts were 99/472 (20.97%) and 99/507 (19.53%). The promotion test was limited to pilot A. The completed policy sampled a different distribution. No intervention, checkpoint or held-out prediction was changed.

Among contradicted absent claims, multiplying the raw mean by the mean weight gives -0.0191. Adding the covariance of score and weight, +0.0367, yields the observed +0.0176. The corresponding mean with one vote per distinct claim is -0.1399. A single false absent claim appeared up to 126 times. The local term preserves individual signs but the aggregate sign can change.

Two distinct issues remain. SkinCon supplies 576 of the 1,027 positively credited false present occurrences. Its false present raw mean is already positive. Derm7pt supplies 2,327 of 2,406 positively credited false absent occurrences. Its false absent raw mean is negative, while the weighted mean is positive. Equalizing per-prompt weights alone would leave all incorrect individual signs unchanged.

We counted every explicit contradiction with a binary annotation. A prompt appears once in its row if any of eight draws expresses this kind of error. The two polarities can occur in the same prompt. The maximum prompt count per 200 steps is 6,400. Unknown labels are included in the standard deviation and excluded from truth claims.

| Contradicted claims | Prompts | Positive per occurrence | Positive per distinct claim | Positive in zero-SD groups | Raw mean | Mean product | Covariance | Process mean | Distinct mean | Repeat shift |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All present | 898 | 1,027/2,737 (37.52%) | 99/472 (20.97%) | 512 | -0.0857 | -0.0514 | +0.0496 | -0.0018 | -0.1135 | +0.1117 |
| All absent | 1317 | 2,406/5,375 (44.76%) | 99/507 (19.53%) | 640 | -0.0358 | -0.0191 | +0.0367 | +0.0176 | -0.1399 | +0.1575 |
| Derm7pt present | 726 | 451/1,891 (23.85%) | 19/302 (6.29%) | 96 | -0.2165 | -0.1101 | +0.0165 | -0.0936 | -0.2122 | +0.1185 |
| Derm7pt absent | 1220 | 2,327/5,085 (45.76%) | 90/411 (21.90%) | 568 | -0.0268 | -0.0140 | +0.0338 | +0.0197 | -0.1300 | +0.1497 |
| SkinCon present | 164 | 576/807 (71.38%) | 80/164 (48.78%) | 416 | +0.2600 | +0.2069 | +0.0479 | +0.2547 | +0.0824 | +0.1724 |
| SkinCon absent | 89 | 55/249 (22.09%) | 7/89 (7.87%) | 48 | -0.2933 | -0.1973 | +0.1002 | -0.0971 | -0.2041 | +0.1070 |
| IU-Xray present | 8 | 0/39 (0.00%) | 0/6 (0.00%) | 0 | -0.8976 | -0.8354 | -0.0239 | -0.8594 | -0.5022 | -0.3572 |
| IU-Xray absent | 8 | 24/41 (58.54%) | 2/7 (28.57%) | 24 | +0.4045 | +0.3495 | +0.0979 | +0.4474 | +0.0953 | +0.3520 |
| Steps 1–200 present | 402 | 303/1,088 (27.85%) | 42/333 (12.61%) | 104 | -0.1826 | -0.0948 | +0.0385 | -0.0562 | -0.1626 | +0.1063 |
| Steps 1–200 absent | 575 | 755/2,174 (34.73%) | 87/432 (20.14%) | 152 | -0.1472 | -0.0709 | +0.0417 | -0.0293 | -0.1340 | +0.1047 |
| Steps 201–400 present | 278 | 397/905 (43.87%) | 45/180 (25.00%) | 240 | -0.0191 | -0.0123 | +0.0606 | +0.0483 | -0.0646 | +0.1129 |
| Steps 201–400 absent | 361 | 832/1,599 (52.03%) | 83/235 (35.32%) | 240 | +0.0371 | +0.0216 | +0.0196 | +0.0412 | -0.0342 | +0.0754 |
| Steps 401–600 present | 218 | 327/744 (43.95%) | 43/146 (29.45%) | 168 | -0.0252 | -0.0167 | +0.0335 | +0.0168 | -0.0553 | +0.0721 |
| Steps 401–600 absent | 381 | 819/1,602 (51.12%) | 80/233 (34.33%) | 248 | +0.0425 | +0.0238 | +0.0338 | +0.0575 | -0.0321 | +0.0896 |

Two separate identities hold in each row. The process mean equals mean product plus covariance. It also equals distinct mean plus repeat shift. Never add the two corrections together. Each score is multiplied by 0.25 divided by the population standard deviation in that prompt plus 0.25. The mean product multiplies the two separate averages. Zero-SD groups have standard deviation at most 1e-12 and receive weight one. The distinct mean averages weighted scores within each case, concept and polarity, then gives those keys equal weight. A positive count requires credit above 1e-6. Unknowns and terminal returns cannot establish whether a policy update was correct.

Local replay /225045038/CausalDDx/outputs/acl_audits/credit_concentration/q9_cvc_acl_v3.json. SHA-256 c811eaa9ebc41134c8bfda163055af0424ce3d2b03bc2ae752a89a122a665b07.

## Training claim replay for q9_nogate3 · 2026-12-16T16:26:59Z

This post-update check uses explicit training annotations. No clinical test labels or development scores participate. The policy, pilot ranking and final adapter selection are unaffected. Positive credit for contradicted claims is a failure mode. A missing label cannot establish falsity. Derm1M supplies only positive annotations. The AUC excludes unknowns and gives half credit for ties. A dash means that only one class or no labels were available. Counts include repeated observations from the same image.

### q9_cvc_no_gate_flip_acl_v3

Verified all 600 updates on four policy ranks. The replay matched the question sequence, answer accuracy, gate frequency and both polarity means at every update. The verifier was calibrated_consensus_aligned.

| Claims | Count | AUC × 100 | True with bonus | False with bonus | Unknown with bonus |
| --- | ---: | ---: | ---: | ---: | ---: |
| Occurrences | 248,780 | 85.75 | 138,593/161,722 (85.70%) | 2,898/7,270 (39.86%) | 61,873/79,788 (77.55%) |
| One per case, concept and polarity | 47,595 | 82.79 | 13,512/18,281 (73.91%) | 196/961 (20.40%) | 17,483/28,353 (61.66%) |
| present | 157,273 | 79.29 | 57,341/74,858 (76.60%) | 841/2,694 (31.22%) | 61,841/79,721 (77.57%) |
| absent | 91,507 | 92.71 | 81,252/86,864 (93.54%) | 2,057/4,576 (44.95%) | 32/67 (47.76%) |
| Derm1M | 133,598 | — | 40,555/53,902 (75.24%) | 0/0 | 61,829/79,696 (77.58%) |
| Derm7pt | 76,782 | 89.39 | 62,491/70,500 (88.64%) | 2,285/6,190 (36.91%) | 44/92 (47.83%) |
| IU-Xray | 9,600 | 93.94 | 8,795/9,528 (92.31%) | 24/72 (33.33%) | 0/0 |
| SkinCon | 28,800 | 91.89 | 26,752/27,792 (96.26%) | 589/1,008 (58.43%) | 0/0 |
| Steps 1 to 200 | 81,894 | 85.19 | 45,124/54,504 (82.79%) | 957/3,064 (31.23%) | 15,690/24,326 (64.50%) |
| Steps 201 to 400 | 84,198 | 84.94 | 46,834/54,302 (86.25%) | 1,030/2,222 (46.35%) | 22,342/27,674 (80.73%) |
| Steps 401 to 600 | 82,688 | 86.84 | 46,635/52,916 (88.13%) | 911/1,984 (45.92%) | 23,841/27,788 (85.80%) |

Local summary at /225045038/CausalDDx/outputs/acl_audits/claims/q9_cvc_no_gate_flip_acl_v3.json. SHA-256 d48c95ed6e2495016b2341f32e2b157f1dee3788bf27711891c482b62f344dee.

## Isolate the process contribution for q9_nogate3 · 2026-12-16T16:27:25Z

After scaling within each prompt, 841/2,694 (31.22%) of contradicted present claims and 2,057/4,576 (44.95%) of contradicted absent claims in q9_cvc_no_gate_flip_acl_v3 receive positive process credit. These are local terms on observation spans. The sign of the entire policy update also depends on terminal rewards, gating and the policy objective.

This descriptive replay follows the first pilot. The v3 runs divide by the group standard deviation plus 0.25 and never subtract the group mean. The earlier pilots used subtraction. It applies the training function with a zero terminal reward to isolate the process contribution, retaining all unlabeled observations in their original groups. Absolute values at most 1e-6 count as ties. No results from this analysis enter the selector.

### q9_cvc_no_gate_flip_acl_v3

The step coefficient is 0.25. In 1,504 prompts with both true and false observations, the average process contribution favored the true claims in 1,292, favored contradicted claims in 198 and tied in 14. The mean within-prompt difference was +0.2236.

| Claims | Positive raw on false | Positive process on false | Mean on false | Positive process on true | Mean on true | Positive process on unknown |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Occurrences | 2,898/7,270 (39.86%) | 2,898/7,270 (39.86%) | +0.0047 | 138,593/161,722 (85.70%) | +0.4847 | 61,873/79,788 (77.55%) |
| One per case, concept and polarity | 196/961 (20.40%) | 196/961 (20.40%) | -0.1320 | 13,512/18,281 (73.91%) | +0.3497 | 17,483/28,353 (61.66%) |
| present | 841/2,694 (31.22%) | 841/2,694 (31.22%) | -0.0232 | 57,341/74,858 (76.60%) | +0.2877 | 61,841/79,721 (77.57%) |
| absent | 2,057/4,576 (44.95%) | 2,057/4,576 (44.95%) | +0.0211 | 81,252/86,864 (93.54%) | +0.6546 | 32/67 (47.76%) |
| Derm1M | — | — | — | 40,555/53,902 (75.24%) | +0.2321 | 61,829/79,696 (77.58%) |
| Derm7pt | 2,285/6,190 (36.91%) | 2,285/6,190 (36.91%) | -0.0181 | 62,491/70,500 (88.64%) | +0.4849 | 44/92 (47.83%) |
| IU-Xray | 24/72 (33.33%) | 24/72 (33.33%) | -0.1069 | 8,795/9,528 (92.31%) | +0.8618 | — |
| SkinCon | 589/1,008 (58.43%) | 589/1,008 (58.43%) | +0.1528 | 26,752/27,792 (96.26%) | +0.8449 | — |

Local summary at /225045038/CausalDDx/outputs/acl_audits/claim_credit/q9_cvc_no_gate_flip_acl_v3.json. SHA-256 34720930a03b693de8bc1b847116ce91dca8c081807a563dba8405e18122b93a.

## Measure recurrence and scaling of errors in q9_cvc_no_gate_flip_acl_v3 · 2026-12-16T16:28:01Z

Post hoc training audit for q9_cvc_no_gate_flip_acl_v3. Positive local credit reached 841/2,694 (31.22%) of false present occurrences and 2,057/4,576 (44.95%) of false absent occurrences. After averaging within each distinct case, concept and polarity the counts were 95/471 (20.17%) and 101/490 (20.61%). The promotion test was limited to pilot A. The completed policy sampled a different distribution. No intervention, checkpoint or held-out prediction was changed.

Among contradicted absent claims, multiplying the raw mean by the mean weight gives -0.0194. Adding the covariance of score and weight, +0.0405, yields the observed +0.0211. The corresponding mean with one vote per distinct claim is -0.1369. A single false absent claim appeared up to 115 times. The local term preserves individual signs but the aggregate sign can change.

We counted every explicit contradiction with a binary annotation. A prompt appears once in its row if any of eight draws expresses this kind of error. The two polarities can occur in the same prompt. The maximum prompt count per 200 steps is 6,400. Unknown labels are included in the standard deviation and excluded from truth claims.

| Contradicted claims | Prompts | Positive per occurrence | Positive per distinct claim | Positive in zero-SD groups | Raw mean | Mean product | Covariance | Process mean | Distinct mean | Repeat shift |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All present | 748 | 841/2,694 (31.22%) | 95/471 (20.17%) | 464 | -0.1348 | -0.0772 | +0.0541 | -0.0232 | -0.1269 | +0.1038 |
| All absent | 1115 | 2,057/4,576 (44.95%) | 101/490 (20.61%) | 552 | -0.0359 | -0.0194 | +0.0405 | +0.0211 | -0.1369 | +0.1580 |
| Derm7pt present | 588 | 308/1,930 (15.96%) | 18/313 (5.75%) | 88 | -0.2780 | -0.1360 | +0.0174 | -0.1187 | -0.2233 | +0.1047 |
| Derm7pt absent | 1014 | 1,977/4,260 (46.41%) | 91/390 (23.33%) | 480 | -0.0216 | -0.0114 | +0.0388 | +0.0274 | -0.1216 | +0.1490 |
| SkinCon present | 152 | 533/730 (73.01%) | 77/152 (50.66%) | 376 | +0.2788 | +0.2175 | +0.0476 | +0.2651 | +0.0854 | +0.1797 |
| SkinCon absent | 93 | 56/278 (20.14%) | 8/93 (8.60%) | 48 | -0.3237 | -0.2255 | +0.0833 | -0.1422 | -0.2197 | +0.0775 |
| IU-Xray present | 8 | 0/34 (0.00%) | 0/6 (0.00%) | 0 | -0.8830 | -0.7713 | -0.0209 | -0.7922 | -0.4796 | -0.3126 |
| IU-Xray absent | 8 | 24/38 (63.16%) | 2/7 (28.57%) | 24 | +0.4612 | +0.3948 | +0.1115 | +0.5063 | +0.1045 | +0.4018 |
| Steps 1–200 present | 396 | 251/1,109 (22.63%) | 40/345 (11.59%) | 88 | -0.2315 | -0.1158 | +0.0372 | -0.0786 | -0.1754 | +0.0968 |
| Steps 1–200 absent | 540 | 706/1,955 (36.11%) | 84/407 (20.64%) | 136 | -0.1342 | -0.0639 | +0.0408 | -0.0230 | -0.1287 | +0.1057 |
| Steps 201–400 present | 194 | 338/846 (39.95%) | 45/154 (29.22%) | 240 | -0.0296 | -0.0189 | +0.0687 | +0.0497 | -0.0582 | +0.1080 |
| Steps 201–400 absent | 310 | 692/1,376 (50.29%) | 72/198 (36.36%) | 192 | +0.0273 | +0.0157 | +0.0281 | +0.0438 | -0.0394 | +0.0831 |
| Steps 401–600 present | 158 | 252/739 (34.10%) | 36/108 (33.33%) | 136 | -0.1099 | -0.0668 | +0.0434 | -0.0234 | -0.0515 | +0.0281 |
| Steps 401–600 absent | 265 | 659/1,245 (52.93%) | 65/178 (36.52%) | 224 | +0.0484 | +0.0291 | +0.0362 | +0.0653 | -0.0184 | +0.0837 |

Two separate identities hold in each row. The process mean equals mean product plus covariance. It also equals distinct mean plus repeat shift. Never add the two corrections together. Each score is multiplied by 0.25 divided by the population standard deviation in that prompt plus 0.25. The mean product multiplies the two separate averages. Zero-SD groups have standard deviation at most 1e-12 and receive weight one. The distinct mean averages weighted scores within each case, concept and polarity, then gives those keys equal weight. A positive count requires credit above 1e-6. Unknowns and terminal returns cannot establish whether a policy update was correct.

Local replay /225045038/CausalDDx/outputs/acl_audits/credit_concentration/q9_cvc_no_gate_flip_acl_v3.json. SHA-256 67d6422105cb96fe89114a3b222781b38a42893d097586cbe38543d193138665.

## Training claim replay for q9_norisk3 · 2026-12-16T18:20:47Z

This post-update check uses explicit training annotations. No clinical test labels or development scores participate. The policy, pilot ranking and final adapter selection are unaffected. Positive credit for contradicted claims is a failure mode. A missing label cannot establish falsity. Derm1M supplies only positive annotations. The AUC excludes unknowns and gives half credit for ties. A dash means that only one class or no labels were available. Counts include repeated observations from the same image.

### q9_cvc_no_risk_acl_v3

Verified all 600 updates on four policy ranks. The replay matched the question sequence, answer accuracy, gate frequency and both polarity means at every update. The verifier was calibrated_consensus_aligned.

| Claims | Count | AUC × 100 | True with bonus | False with bonus | Unknown with bonus |
| --- | ---: | ---: | ---: | ---: | ---: |
| Occurrences | 253,113 | 85.25 | 135,880/158,790 (85.57%) | 3,526/8,326 (42.35%) | 66,321/85,997 (77.12%) |
| One per case, concept and polarity | 47,959 | 83.76 | 13,349/17,785 (75.06%) | 199/1,001 (19.88%) | 17,967/29,173 (61.59%) |
| present | 161,384 | 79.52 | 56,502/72,685 (77.74%) | 989/2,778 (35.60%) | 66,287/85,921 (77.15%) |
| absent | 91,729 | 91.32 | 79,378/86,105 (92.19%) | 2,537/5,548 (45.73%) | 34/76 (44.74%) |
| Derm1M | 137,913 | — | 39,770/52,028 (76.44%) | 0/0 | 66,269/85,885 (77.16%) |
| Derm7pt | 76,800 | 87.44 | 60,531/69,480 (87.12%) | 2,884/7,208 (40.01%) | 52/112 (46.43%) |
| IU-Xray | 9,600 | 94.36 | 8,803/9,521 (92.46%) | 24/79 (30.38%) | 0/0 |
| SkinCon | 28,800 | 92.00 | 26,776/27,761 (96.45%) | 618/1,039 (59.48%) | 0/0 |
| Steps 1 to 200 | 85,767 | 85.15 | 44,998/54,344 (82.80%) | 1,049/3,321 (31.59%) | 18,510/28,102 (65.87%) |
| Steps 201 to 400 | 86,576 | 84.54 | 46,087/53,385 (86.33%) | 1,270/2,539 (50.02%) | 24,761/30,652 (80.78%) |
| Steps 401 to 600 | 80,770 | 85.89 | 44,795/51,061 (87.73%) | 1,207/2,466 (48.95%) | 23,050/27,243 (84.61%) |

Local summary at /225045038/CausalDDx/outputs/acl_audits/claims/q9_cvc_no_risk_acl_v3.json. SHA-256 582b80ffc7e53caedef9a816955e8865673bc2e4216d09fd515feaf1d441e0a6.

## Isolate the process contribution for q9_norisk3 · 2026-12-16T18:21:12Z

After scaling within each prompt, 989/2,778 (35.60%) of contradicted present claims and 2,537/5,548 (45.73%) of contradicted absent claims in q9_cvc_no_risk_acl_v3 receive positive process credit. These are local terms on observation spans. The sign of the entire policy update also depends on terminal rewards, gating and the policy objective.

This descriptive replay follows the first pilot. The v3 runs divide by the group standard deviation plus 0.25 and never subtract the group mean. The earlier pilots used subtraction. It applies the training function with a zero terminal reward to isolate the process contribution, retaining all unlabeled observations in their original groups. Absolute values at most 1e-6 count as ties. No results from this analysis enter the selector.

### q9_cvc_no_risk_acl_v3

The step coefficient is 0.25. In 1,778 prompts with both true and false observations, the average process contribution favored the true claims in 1,540, favored contradicted claims in 220 and tied in 18. The mean within-prompt difference was +0.2191.

| Claims | Positive raw on false | Positive process on false | Mean on false | Positive process on true | Mean on true | Positive process on unknown |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Occurrences | 3,526/8,326 (42.35%) | 3,526/8,326 (42.35%) | +0.0101 | 135,873/158,790 (85.57%) | +0.4675 | 66,321/85,997 (77.12%) |
| One per case, concept and polarity | 199/1,001 (19.88%) | 199/1,001 (19.88%) | -0.1309 | 13,348/17,785 (75.05%) | +0.3571 | 17,967/29,173 (61.59%) |
| present | 989/2,778 (35.60%) | 989/2,778 (35.60%) | -0.0130 | 56,495/72,685 (77.73%) | +0.2937 | 66,287/85,921 (77.15%) |
| absent | 2,537/5,548 (45.73%) | 2,537/5,548 (45.73%) | +0.0217 | 79,378/86,105 (92.19%) | +0.6142 | 34/76 (44.74%) |
| Derm1M | — | — | — | 39,763/52,028 (76.43%) | +0.2389 | 66,269/85,885 (77.16%) |
| Derm7pt | 2,884/7,208 (40.01%) | 2,884/7,208 (40.01%) | -0.0095 | 60,531/69,480 (87.12%) | +0.4332 | 52/112 (46.43%) |
| IU-Xray | 24/79 (30.38%) | 24/79 (30.38%) | -0.1885 | 8,803/9,521 (92.46%) | +0.8630 | — |
| SkinCon | 618/1,039 (59.48%) | 618/1,039 (59.48%) | +0.1616 | 26,776/27,761 (96.45%) | +0.8460 | — |

Local summary at /225045038/CausalDDx/outputs/acl_audits/claim_credit/q9_cvc_no_risk_acl_v3.json. SHA-256 1cebd85d73e4347c469f5c83f532215694566c2ff92badbee3995765ab9eecd8.

## Measure recurrence and scaling of errors in q9_cvc_no_risk_acl_v3 · 2026-12-16T18:21:52Z

Post hoc training audit for q9_cvc_no_risk_acl_v3. Positive local credit reached 989/2,778 (35.60%) of false present occurrences and 2,537/5,548 (45.73%) of false absent occurrences. After averaging within each distinct case, concept and polarity the counts were 98/494 (19.84%) and 101/507 (19.92%). The promotion test was limited to pilot A. The completed policy sampled a different distribution. No intervention, checkpoint or held-out prediction was changed.

Among contradicted absent claims, multiplying the raw mean by the mean weight gives -0.0146. Adding the covariance of score and weight, +0.0363, yields the observed +0.0217. The corresponding mean with one vote per distinct claim is -0.1405. A single false absent claim appeared up to 129 times. The local term preserves individual signs but the aggregate sign can change.

We counted every explicit contradiction with a binary annotation. A prompt appears once in its row if any of eight draws expresses this kind of error. The two polarities can occur in the same prompt. The maximum prompt count per 200 steps is 6,400. Unknown labels are included in the standard deviation and excluded from truth claims.

| Contradicted claims | Prompts | Positive per occurrence | Positive per distinct claim | Positive in zero-SD groups | Raw mean | Mean product | Covariance | Process mean | Distinct mean | Repeat shift |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All present | 941 | 989/2,778 (35.60%) | 98/494 (19.84%) | 480 | -0.1063 | -0.0625 | +0.0494 | -0.0130 | -0.1210 | +0.1080 |
| All absent | 1336 | 2,537/5,548 (45.73%) | 101/507 (19.92%) | 600 | -0.0278 | -0.0146 | +0.0363 | +0.0217 | -0.1405 | +0.1622 |
| Derm7pt present | 764 | 424/1,937 (21.89%) | 18/319 (5.64%) | 88 | -0.2386 | -0.1198 | +0.0178 | -0.1020 | -0.2116 | +0.1096 |
| Derm7pt absent | 1240 | 2,460/5,271 (46.67%) | 91/412 (22.09%) | 536 | -0.0185 | -0.0096 | +0.0340 | +0.0245 | -0.1300 | +0.1545 |
| SkinCon present | 169 | 565/802 (70.45%) | 80/169 (47.34%) | 392 | +0.2515 | +0.1954 | +0.0473 | +0.2427 | +0.0633 | +0.1795 |
| SkinCon absent | 88 | 53/237 (22.36%) | 8/88 (9.09%) | 40 | -0.3097 | -0.2023 | +0.0893 | -0.1131 | -0.2093 | +0.0962 |
| IU-Xray present | 8 | 0/39 (0.00%) | 0/6 (0.00%) | 0 | -0.8906 | -0.8364 | -0.0197 | -0.8561 | -0.4954 | -0.3607 |
| IU-Xray absent | 8 | 24/40 (60.00%) | 2/7 (28.57%) | 24 | +0.4205 | +0.3627 | +0.0997 | +0.4624 | +0.1110 | +0.3514 |
| Steps 1–200 present | 430 | 283/1,104 (25.63%) | 41/354 (11.58%) | 88 | -0.2047 | -0.1032 | +0.0356 | -0.0676 | -0.1673 | +0.0997 |
| Steps 1–200 absent | 586 | 766/2,217 (34.55%) | 89/438 (20.32%) | 144 | -0.1462 | -0.0701 | +0.0417 | -0.0284 | -0.1295 | +0.1011 |
| Steps 201–400 present | 286 | 403/931 (43.29%) | 45/201 (22.39%) | 232 | -0.0296 | -0.0186 | +0.0621 | +0.0435 | -0.0777 | +0.1212 |
| Steps 201–400 absent | 372 | 867/1,608 (53.92%) | 90/233 (38.63%) | 224 | +0.0484 | +0.0278 | +0.0175 | +0.0452 | -0.0351 | +0.0803 |
| Steps 401–600 present | 225 | 303/743 (40.78%) | 43/157 (27.39%) | 160 | -0.0561 | -0.0371 | +0.0342 | -0.0029 | -0.0684 | +0.0655 |
| Steps 401–600 absent | 378 | 904/1,723 (52.47%) | 85/228 (37.28%) | 232 | +0.0535 | +0.0288 | +0.0355 | +0.0644 | -0.0227 | +0.0870 |

Two separate identities hold in each row. The process mean equals mean product plus covariance. It also equals distinct mean plus repeat shift. Never add the two corrections together. Each score is multiplied by 0.25 divided by the population standard deviation in that prompt plus 0.25. The mean product multiplies the two separate averages. Zero-SD groups have standard deviation at most 1e-12 and receive weight one. The distinct mean averages weighted scores within each case, concept and polarity, then gives those keys equal weight. A positive count requires credit above 1e-6. Unknowns and terminal returns cannot establish whether a policy update was correct.

Local replay /225045038/CausalDDx/outputs/acl_audits/credit_concentration/q9_cvc_no_risk_acl_v3.json. SHA-256 51ab7da99caf8c43f1b9c7a9fac4f0ade076bf94984e6b4bcf9a72be40bc6418.

## Training claim replay for mg4_cvc3c · 2026-12-17T01:54:14Z

This post-update check uses explicit training annotations. No clinical test labels or development scores participate. The policy, pilot ranking and final adapter selection are unaffected. Positive credit for contradicted claims is a failure mode. A missing label cannot establish falsity. Derm1M supplies only positive annotations. The AUC excludes unknowns and gives half credit for ties. A dash means that only one class or no labels were available. Counts include repeated observations from the same image.

### mg4_cvc_acl_v3

Verified all 600 updates on four policy ranks. The replay matched the question sequence, answer accuracy, gate frequency and both polarity means at every update. The verifier was calibrated_consensus_aligned.

| Claims | Count | AUC × 100 | True with bonus | False with bonus | Unknown with bonus |
| --- | ---: | ---: | ---: | ---: | ---: |
| Occurrences | 273,252 | 77.04 | 136,020/155,669 (87.38%) | 8,325/11,722 (71.02%) | 75,081/105,861 (70.92%) |
| One per case, concept and polarity | 57,020 | 74.66 | 13,504/18,192 (74.23%) | 460/1,168 (39.38%) | 21,281/37,660 (56.51%) |
| present | 179,546 | 72.10 | 56,862/71,098 (79.98%) | 3,241/4,547 (71.28%) | 73,381/103,901 (70.63%) |
| absent | 93,706 | 81.97 | 79,158/84,571 (93.60%) | 5,084/7,175 (70.86%) | 1,700/1,960 (86.73%) |
| Derm1M | 158,050 | — | 41,726/54,365 (76.75%) | 0/0 | 73,287/103,685 (70.68%) |
| Derm7pt | 76,798 | 80.06 | 59,476/64,552 (92.14%) | 7,183/10,074 (71.30%) | 1,792/2,172 (82.50%) |
| IU-Xray | 9,600 | 91.85 | 9,290/9,431 (98.50%) | 108/169 (63.91%) | 0/0 |
| SkinCon | 28,804 | 80.95 | 25,528/27,321 (93.44%) | 1,034/1,479 (69.91%) | 2/4 (50.00%) |
| Steps 1 to 200 | 91,103 | 75.56 | 44,169/52,378 (84.33%) | 3,024/4,751 (63.65%) | 20,839/33,974 (61.34%) |
| Steps 201 to 400 | 91,606 | 76.96 | 45,547/51,559 (88.34%) | 2,684/3,516 (76.34%) | 26,647/36,531 (72.94%) |
| Steps 401 to 600 | 90,543 | 78.29 | 46,304/51,732 (89.51%) | 2,617/3,455 (75.75%) | 27,595/35,356 (78.05%) |

Local summary at /225045038/CausalDDx/outputs/acl_audits/claims/mg4_cvc_acl_v3.json. SHA-256 8b41134deab55dccddd4930d845ba394d72c368ed500e1f8f88f046cbd8e9d9d.

## Isolate the process contribution for mg4_cvc3c · 2026-12-17T01:54:40Z

After scaling within each prompt, 3,241/4,547 (71.28%) of contradicted present claims and 5,084/7,175 (70.86%) of contradicted absent claims in mg4_cvc_acl_v3 receive positive process credit. These are local terms on observation spans. The sign of the entire policy update also depends on terminal rewards, gating and the policy objective.

This descriptive replay follows the first pilot. The v3 runs divide by the group standard deviation plus 0.25 and never subtract the group mean. The earlier pilots used subtraction. It applies the training function with a zero terminal reward to isolate the process contribution, retaining all unlabeled observations in their original groups. Absolute values at most 1e-6 count as ties. No results from this analysis enter the selector.

### mg4_cvc_acl_v3

The step coefficient is 0.25. In 1,700 prompts with both true and false observations, the average process contribution favored the true claims in 1,369, favored contradicted claims in 310 and tied in 21. The mean within-prompt difference was +0.1765.

| Claims | Positive raw on false | Positive process on false | Mean on false | Positive process on true | Mean on true | Positive process on unknown |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Occurrences | 8,325/11,722 (71.02%) | 8,325/11,722 (71.02%) | +0.1915 | 136,020/155,669 (87.38%) | +0.4532 | 75,081/105,861 (70.92%) |
| One per case, concept and polarity | 460/1,168 (39.38%) | 460/1,168 (39.38%) | +0.0166 | 13,504/18,192 (74.23%) | +0.3159 | 21,281/37,660 (56.51%) |
| present | 3,241/4,547 (71.28%) | 3,241/4,547 (71.28%) | +0.1612 | 56,862/71,098 (79.98%) | +0.3029 | 73,381/103,901 (70.63%) |
| absent | 5,084/7,175 (70.86%) | 5,084/7,175 (70.86%) | +0.2107 | 79,158/84,571 (93.60%) | +0.5796 | 1,700/1,960 (86.73%) |
| Derm1M | — | — | — | 41,726/54,365 (76.75%) | +0.2286 | 73,287/103,685 (70.68%) |
| Derm7pt | 7,183/10,074 (71.30%) | 7,183/10,074 (71.30%) | +0.1715 | 59,476/64,552 (92.14%) | +0.4422 | 1,792/2,172 (82.50%) |
| IU-Xray | 108/169 (63.91%) | 108/169 (63.91%) | +0.2910 | 9,290/9,431 (98.50%) | +0.9392 | — |
| SkinCon | 1,034/1,479 (69.91%) | 1,034/1,479 (69.91%) | +0.3163 | 25,528/27,321 (93.44%) | +0.7585 | 2/4 (50.00%) |

Local summary at /225045038/CausalDDx/outputs/acl_audits/claim_credit/mg4_cvc_acl_v3.json. SHA-256 fc9735e62d9acfb8a853ac77534d2ba0033af2e83f703af65fdbfe87c6591dc3.

## Measure recurrence and scaling of errors in mg4_cvc_acl_v3 · 2026-12-17T01:58:09Z

Post hoc training audit for mg4_cvc_acl_v3. Positive local credit reached 3,241/4,547 (71.28%) of false present occurrences and 5,084/7,175 (70.86%) of false absent occurrences. After averaging within each distinct case, concept and polarity the counts were 230/628 (36.62%) and 230/540 (42.59%). The promotion test was limited to pilot A. The completed policy sampled a different distribution. No intervention, checkpoint or held-out prediction was changed.

Among contradicted absent claims, multiplying the raw mean by the mean weight gives +0.1845. Adding the covariance of score and weight, +0.0262, yields the observed +0.2107. The corresponding mean with one vote per distinct claim is +0.0364. A single false absent claim appeared up to 186 times. The local term preserves individual signs but the aggregate sign can change.

We counted every explicit contradiction with a binary annotation. A prompt appears once in its row if any of eight draws expresses this kind of error. The two polarities can occur in the same prompt. The maximum prompt count per 200 steps is 6,400. Unknown labels are included in the standard deviation and excluded from truth claims.

| Contradicted claims | Prompts | Positive per occurrence | Positive per distinct claim | Positive in zero-SD groups | Raw mean | Mean product | Covariance | Process mean | Distinct mean | Repeat shift |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All present | 1078 | 3,241/4,547 (71.28%) | 230/628 (36.62%) | 1281 | +0.1970 | +0.1244 | +0.0369 | +0.1612 | -0.0004 | +0.1616 |
| All absent | 1354 | 5,084/7,175 (70.86%) | 230/540 (42.59%) | 1607 | +0.2927 | +0.1845 | +0.0262 | +0.2107 | +0.0364 | +0.1743 |
| Derm7pt present | 879 | 2,376/3,390 (70.09%) | 112/432 (25.93%) | 577 | +0.1501 | +0.0834 | +0.0211 | +0.1045 | -0.0929 | +0.1974 |
| Derm7pt absent | 1246 | 4,807/6,684 (71.92%) | 197/436 (45.18%) | 1367 | +0.2997 | +0.1850 | +0.0206 | +0.2056 | +0.0403 | +0.1653 |
| SkinCon present | 188 | 841/1,101 (76.39%) | 116/188 (61.70%) | 688 | +0.3658 | +0.3128 | +0.0443 | +0.3571 | +0.2206 | +0.1365 |
| SkinCon absent | 90 | 193/378 (51.06%) | 26/90 (28.89%) | 160 | +0.1023 | +0.0802 | +0.1171 | +0.1973 | -0.0122 | +0.2095 |
| IU-Xray present | 11 | 24/56 (42.86%) | 2/8 (25.00%) | 16 | -0.2869 | -0.2387 | -0.0144 | -0.2530 | -0.1994 | -0.0536 |
| IU-Xray absent | 18 | 84/113 (74.34%) | 7/14 (50.00%) | 80 | +0.5150 | +0.4582 | +0.1025 | +0.5607 | +0.2290 | +0.3317 |
| Steps 1–200 present | 510 | 1,084/1,740 (62.30%) | 134/445 (30.11%) | 312 | +0.1002 | +0.0540 | +0.0477 | +0.1017 | -0.0686 | +0.1703 |
| Steps 1–200 absent | 637 | 1,940/3,011 (64.43%) | 193/459 (42.05%) | 480 | +0.1990 | +0.1089 | +0.0216 | +0.1305 | -0.0022 | +0.1327 |
| Steps 201–400 present | 313 | 1,048/1,427 (73.44%) | 120/241 (49.79%) | 432 | +0.2329 | +0.1550 | +0.0248 | +0.1799 | +0.0623 | +0.1176 |
| Steps 201–400 absent | 382 | 1,636/2,089 (78.31%) | 164/263 (62.36%) | 584 | +0.3769 | +0.2509 | +0.0197 | +0.2707 | +0.1624 | +0.1083 |
| Steps 401–600 present | 255 | 1,109/1,380 (80.36%) | 119/185 (64.32%) | 537 | +0.2818 | +0.2008 | +0.0161 | +0.2170 | +0.1561 | +0.0609 |
| Steps 401–600 absent | 335 | 1,508/2,075 (72.67%) | 144/229 (62.88%) | 543 | +0.3440 | +0.2460 | +0.0208 | +0.2667 | +0.1761 | +0.0906 |

Two separate identities hold in each row. The process mean equals mean product plus covariance. It also equals distinct mean plus repeat shift. Never add the two corrections together. Each score is multiplied by 0.25 divided by the population standard deviation in that prompt plus 0.25. The mean product multiplies the two separate averages. Zero-SD groups have standard deviation at most 1e-12 and receive weight one. The distinct mean averages weighted scores within each case, concept and polarity, then gives those keys equal weight. A positive count requires credit above 1e-6. Unknowns and terminal returns cannot establish whether a policy update was correct.

Local replay /225045038/CausalDDx/outputs/acl_audits/credit_concentration/mg4_cvc_acl_v3.json. SHA-256 01bd07ae0361a96bee9481a6617f476907e3f07b64c478f90016a78c8e453473.
