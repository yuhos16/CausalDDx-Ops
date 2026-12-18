# TASK-009 · Start mg4_occlusion_acl_v2

## Start mg4_occlusion_acl_v2 · 2026-12-18T06:41:12Z

The 70-hour guard registered mg4_occlusion_acl_v2 at 2026-12-18T06:41:10.779704+00:00. Four rollout and four policy ranks use the same locked SFT adapter and prompt schedule for 600 updates with training seed 2027. The fixed batch contains 32 prompts and eight continuations per prompt. The first extra snapshot is at step 3.

## mg4_occlusion_acl_v2 step=3 elapsed=0.065h · 2026-12-18T06:45:39Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 3/600 updates. Elapsed time is 232.2 seconds. Training accuracy averaged 79.17%, validity 100.00000% (0 invalid of 768) and update time 9.14 seconds. Peak policy allocation was 29.41 GiB. Status RUNNING.

The order digest is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. The adapter digest is e1e700c222905fe5df1af802d750e910cc8e416c60af0c5697e3b4b5dfd1ee80. Full checkpoint SHA-256 60d274ba7de239a2cc0a979c590931ce27ba769cb50064e53c1ae92923910756 across 17 files and 2,297,886,972 bytes. Local checkpoint /225045038/CausalDDx/checkpoints/mg4_occlusion_acl_v2/step_0000003.

After whole-case exclusions, development positive F1 and specificity are 87.54% and 87.73% on 301 SkinCon decisions and 48.42% and 89.88% on 1,267 checklist decisions. The terminal step is fixed.

## mg4_occlusion_acl_v2 step=200 elapsed=0.528h · 2026-12-18T07:13:26Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 200/600 updates. Elapsed time is 1900.0 seconds. Training accuracy averaged 75.20%, validity 99.97852% (11 invalid of 51,200) and update time 8.23 seconds. Peak policy allocation was 34.40 GiB. Status RUNNING.

The order digest is 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. The adapter digest is 3a0fe72fc223af73527271d85939c5b27c7fbdf2bcf87027397b823f060d9b5f. Full checkpoint SHA-256 7da7a80e0b45a5e4e167b21098faec048c0493a11049737c3dc5b3630c76ae70 across 17 files and 2,297,961,529 bytes. Local checkpoint /225045038/CausalDDx/checkpoints/mg4_occlusion_acl_v2/step_0000200.

After whole-case exclusions, development positive F1 and specificity are 86.74% and 87.73% on 301 SkinCon decisions and 50.94% and 85.36% on 1,267 checklist decisions. The terminal step is fixed.

## mg4_occlusion_acl_v2 step=372 elapsed=1.019h · 2026-12-18T07:42:58Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 372/600 updates. Elapsed time is 3670.1 seconds. Training accuracy averaged 76.18%, validity 99.96535% (33 invalid of 95,232) and update time 9.03 seconds. Peak policy allocation was 34.47 GiB. Status RUNNING.

The order digest is 988b51132d870636698e2439b029fc3dc46d091985c3ffc47105bdbb85089f6b. The adapter digest is ebf8578da1390d63af0b254e7ee77019f169c8a432cddbaf99fdfc72c98ce396. Full checkpoint SHA-256 d617753f77c1ad933d95aab6a76abea3f19b1039d6f075402ac6e8092feb2249 across 17 files and 2,298,162,187 bytes. Local checkpoint /225045038/CausalDDx/checkpoints/mg4_occlusion_acl_v2/step_0000372.

After whole-case exclusions, development positive F1 and specificity are 87.05% and 88.34% on 301 SkinCon decisions and 49.92% and 85.90% on 1,267 checklist decisions. The terminal step is fixed.

## mg4_occlusion_acl_v2 step=400 elapsed=1.128h · 2026-12-18T07:49:27Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 400/600 updates. Elapsed time is 4059.6 seconds. Training accuracy averaged 76.33%, validity 99.95020% (51 invalid of 102,400) and update time 9.21 seconds. Peak policy allocation was 34.47 GiB. Status RUNNING.

The order digest is 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. The adapter digest is 8a0c3ffd65c64a971337657f57dbfcd76d98b625560d16ea7ece68cf3d28cb40. Full checkpoint SHA-256 b22a1fd5aa90300deba0f40ef9f665c9cfd7cd569b5ac0b1cb069f564f74ac16 across 17 files and 2,298,273,818 bytes. Local checkpoint /225045038/CausalDDx/checkpoints/mg4_occlusion_acl_v2/step_0000400.

After whole-case exclusions, development positive F1 and specificity are 86.02% and 87.12% on 301 SkinCon decisions and 51.27% and 86.11% on 1,267 checklist decisions. The terminal step is fixed.

## Reconcile the extra development checkpoints for mg4_occlusion_acl_v2 · 2026-12-18T07:49:41Z

The direct development checklist reached at least one percent invalid first answers at 372, 400. The last measurement is 25/1,267 across 21/181 development cases. Each first failure stays an error in its reference class. The separately monitored SkinCon panel has 2/301 invalid decisions. The fixed step-600 clinical protocol is unchanged.

| Step | Invalid | Cases | On positive | On negative | Distinct criteria | Same question again | Same case again | Ranks 0–3 | SkinCon invalid | New training draws | Invalid draws | At cap |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0/0/0 | 0 | 0 | 0 | 0 |
| 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0/0/0 | 0 | 768 | 0 | 0 |
| 200 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0/0/0 | 0 | 50432 | 11 | 0 |
| 372 | 15 | 13 | 1 | 14 | 6 | 0 | 0 | 6/4/2/3 | 0 | 44032 | 22 | 13 |
| 400 | 25 | 21 | 7 | 18 | 7 | 4 | 5 | 7/4/4/10 | 2 | 7168 | 18 | 10 |

The recurrence columns refer to the immediately preceding saved development assessment. Each of the last three counts covers only the training segment since that assessment. Hitting the training length cap and failing to parse on development are separate events. Only decisions were retained for validation. The output text responsible for each validation failure cannot be recovered from that record.

## Check the sampled KL peak and gradient clipping for mg4_occlusion_acl_v2 · 2026-12-18T07:54:39Z

The highest sampled KL term in updates 1–420 occurred at 413. Its value was 6279423.5, compared with the median of 0.232341 and empirical 99th percentile of 0.758108. 1 updates exceeded one, 1 exceeded ten. All logged statistics checked were finite. No step was removed or repeated. A large estimate can dominate the mean even when median values stay small.

The ZeRO-2 shards at 400 record a clipping threshold of 1.0. The log reports the global gradient norm before clipping. The optimizer checked at each listed checkpoint contains four consistent steps, finite master weights and finite AdamW moments. Across these updates 7 norms exceeded 1. The PPO clip fraction is a separate token-ratio statistic. The KL statistic averages exp(reference log probability − policy log probability) minus one minus that difference over tokens, then over responses. The objective multiplies this term by 0.02. The aggregates cannot identify which tokens caused the peak or establish that clipping eliminated its effect.

The first five rows are ranked by KL. The next 7 rows follow its peak in time. They can overlap the first five rows.

| Step | KL estimate | Loss | Global norm | PPO clip fraction | Mean abs log probability gap | Valid fraction | Length cap |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 413 | 6279423.5 | 125588.453 | 376192960 | 0.00762894284 | 0.0067516109 | 0.9921875 | 2 |
| 240 | 0.866197288 | 0.00275094155 | 1.7491014 | 0.00261505344 | 0.00336314039 | 1 | 0 |
| 411 | 0.833482742 | -0.00652697356 | 3.80488086 | 0.00789737981 | 0.0063128043 | 1 | 0 |
| 406 | 0.777476668 | -0.00893225521 | 2.17238736 | 0.00814340264 | 0.00682396675 | 0.9921875 | 1 |
| 419 | 0.761774063 | -0.0159814153 | 1.31137347 | 0.00714353286 | 0.00643461896 | 0.99609375 | 1 |
| 414 | 0.644760549 | -0.0135530261 | 0.321089536 | 0.00792251527 | 0.00634572282 | 1 | 0 |
| 415 | 0.673609197 | -0.0216019992 | 0.502089024 | 0.0080313636 | 0.00724484492 | 0.99609375 | 1 |
| 416 | 0.683550477 | -0.0261352658 | 0.372956544 | 0.00959692243 | 0.00762721011 | 0.99609375 | 0 |
| 417 | 0.640468776 | -0.0190895423 | 0.394026965 | 0.00771590183 | 0.00668641226 | 0.984375 | 2 |
| 418 | 0.658919871 | -0.0122581543 | 0.386574596 | 0.00873223413 | 0.00719605479 | 0.9921875 | 2 |
| 419 | 0.761774063 | -0.0159814153 | 1.31137347 | 0.00714353286 | 0.00643461896 | 0.99609375 | 1 |
| 420 | 0.742477417 | -0.0133950654 | 0.331013322 | 0.00808188319 | 0.00643139239 | 1 | 0 |

The split reference check replays selected placements against the full scorer. Replay steps were 1, 248, 329, 354, 374, 399. A carried reference error in another step's log does not mean the step was independently replayed.

The immutable training prefix SHA-256 is 42406b2b0548bd46d06c0d9263fe740296432843485f8bce32785079785609b0. Clipping implementation SHA-256 is e6c4be8e272c4cb6aa23c5ad9d10b3253749664bd7d3e2ca9a804417363d6793. Audit SHA-256 is 9ea0e0c49cf5f4f4455c3b97072842dee4ab93ce845e9bf8c940cb65c1bdcb18.

## mg4_occlusion_acl_v2 step=536 elapsed=1.620h · 2026-12-18T08:19:03Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 536/600 updates. Elapsed time is 5833.4 seconds. Training accuracy averaged 76.69%, validity 99.82436% (241 invalid of 137,216) and update time 10.06 seconds. Peak policy allocation was 34.54 GiB. Status RUNNING.

The order digest is 58b4a4753b84bba1b378d6666eb85de4700d650a3cbaf06caf9a415a979f8c74. The adapter digest is 9fe7be35f976b5b585df16844cc327df3961774b6f6a111984949d9f63ea5b3d. Full checkpoint SHA-256 5884c97aaba8c40a941e750ac457fd00a161a1d8f57820b314eb3bfaf1f777c5 across 17 files and 2,298,449,267 bytes. Local checkpoint /225045038/CausalDDx/checkpoints/mg4_occlusion_acl_v2/step_0000536.

After whole-case exclusions, development positive F1 and specificity are 86.96% and 88.96% on 301 SkinCon decisions and 47.57% and 89.13% on 1,267 checklist decisions. The terminal step is fixed.

## Reconcile the extra development checkpoints for mg4_occlusion_acl_v2 · 2026-12-18T08:19:35Z

The direct development checklist reached at least one percent invalid first answers at 372, 400. The last measurement is 11/1,267 across 9/181 development cases. Each first failure stays an error in its reference class. The separately monitored SkinCon panel has 1/301 invalid decisions. The fixed step-600 clinical protocol is unchanged.

| Step | Invalid | Cases | On positive | On negative | Distinct criteria | Same question again | Same case again | Ranks 0–3 | SkinCon invalid | New training draws | Invalid draws | At cap |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0/0/0 | 0 | 0 | 0 | 0 |
| 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0/0/0 | 0 | 768 | 0 | 0 |
| 200 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0/0/0 | 0 | 50432 | 11 | 0 |
| 372 | 15 | 13 | 1 | 14 | 6 | 0 | 0 | 6/4/2/3 | 0 | 44032 | 22 | 13 |
| 400 | 25 | 21 | 7 | 18 | 7 | 4 | 5 | 7/4/4/10 | 2 | 7168 | 18 | 10 |
| 536 | 11 | 9 | 2 | 9 | 5 | 0 | 2 | 6/1/2/2 | 1 | 34816 | 190 | 105 |

The recurrence columns refer to the immediately preceding saved development assessment. Each of the last three counts covers only the training segment since that assessment. Hitting the training length cap and failing to parse on development are separate events. Only decisions were retained for validation. The output text responsible for each validation failure cannot be recovered from that record.

## mg4_occlusion_acl_v2 step=600 elapsed=1.867h · 2026-12-18T08:33:52Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 600/600 updates. Elapsed time is 6721.9 seconds. Training accuracy averaged 76.82%, validity 99.79102% (321 invalid of 153,600) and update time 10.36 seconds. Peak policy allocation was 34.59 GiB. Status COMPLETED.

The order digest is 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. The adapter digest is f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98. Full checkpoint SHA-256 142075973e17ecbc792b803ffb7c9bfc697d5483972f504eb42a581bcc487cef across 13 files and 2,296,899,452 bytes. Local checkpoint /225045038/CausalDDx/checkpoints/mg4_occlusion_acl_v2/step_0000600.

After whole-case exclusions, development positive F1 and specificity are 85.92% and 87.73% on 301 SkinCon decisions and 44.25% and 89.02% on 1,267 checklist decisions. The terminal step is fixed.

## Start mg4_occlusion_acl_v2 clinical evaluation · 2026-12-18T08:34:08Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_mg4_occlusion_acl_v2. Adapter SHA-256 is f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98.

## Audit training and development decisions for mg4_occlusion_acl_v2 · 2026-12-18T08:36:40Z

Reconstructed the training schedule for mg4_occlusion_acl_v2. All 600 batches match MedGemma Outcome by prompt digest. The run produced 153,600 responses to 19,200 prompts, with 10,923,634 generated tokens and 175 capped responses. The initial adapter SHA-256 was 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Peak policy allocation was 34.59 GiB. The maximum absolute error across explicit reference replay checks was 0. Mean update time was 10.36 s.

Full observation V-PMI credit covered 290,308 of 290,308 observations. The mean was +7.30676 over 222,882 positive claims and +14.41573 over 67,426 negative claims. These training means include correct, contradicted and unlabelled observations under the policy. They answer a different question from the controlled truthful means in part A. The training gray-image projection digest was b89fe23930f0091dfd03b8a52e6cf7bef9cb5c69baebdd0f38255c81280efc3b.

### Screened development monitoring

| Panel | Step | Cases | Questions | Invalid | Acc % | Pos F1 % | Neg Spec % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SkinCon | 0 | 301 | 301 | 0 | 88.37 | 87.46 | 88.34 |
| SkinCon | 3 | 301 | 301 | 0 | 88.37 | 87.54 | 87.73 |
| SkinCon | 200 | 301 | 301 | 0 | 87.71 | 86.74 | 87.73 |
| SkinCon | 400 | 301 | 301 | 2 | 87.04 | 86.02 | 87.12 |
| SkinCon | 600 | 301 | 301 | 3 | 87.04 | 85.92 | 87.73 |
| Derm7pt | 0 | 181 | 1267 | 0 | 76.87 | 46.04 | 91.39 |
| Derm7pt | 3 | 181 | 1267 | 0 | 76.80 | 48.42 | 89.88 |
| Derm7pt | 200 | 181 | 1267 | 0 | 75.37 | 50.94 | 85.36 |
| Derm7pt | 400 | 181 | 1267 | 25 | 75.85 | 51.27 | 86.11 |
| Derm7pt | 600 | 181 | 1267 | 27 | 75.14 | 44.25 | 89.02 |

The 600-update endpoint was fixed. The following changes are percentage points with 95% intervals from the same 10,000 paired case draws per panel. Initial denotes development decisions before the first update of this control.

| Panel | Reference | Acc | Pos F1 | Neg Spec |
| --- | --- | ---: | ---: | ---: |
| SkinCon | initial | -1.33 [-3.65, +1.00] | -1.53 [-4.20, +0.93] | -0.61 [-3.35, +1.96] |
| SkinCon | mg4_outcome_acl_v2 | -1.33 [-3.65, +1.00] | -1.44 [-4.02, +0.98] | -1.23 [-4.29, +1.76] |
| SkinCon | mg4_cvc_acl_v4 | -1.66 [-3.99, +0.33] | -2.02 [-4.60, +0.24] | +0.00 [-2.44, +2.45] |
| Derm7pt | initial | -1.74 [-3.40, -0.08] | -1.79 [-5.73, +2.38] | -2.37 [-4.16, -0.65] |
| Derm7pt | mg4_outcome_acl_v2 | -2.05 [-3.95, -0.24] | -7.98 [-12.52, -3.68] | +0.75 [-1.07, +2.54] |
| Derm7pt | mg4_cvc_acl_v4 | -2.05 [-3.63, -0.55] | -5.32 [-9.19, -1.60] | -0.97 [-2.58, +0.54] |

The complete SkinCon archive covers 323 decisions with SHA-256 2c517b64d79d902f98a50a169e28aa3a93116b371bd771d73c6d17f72433ce40. Only the 301 eligible decisions enter the rates and paired analysis. Their separate digest is 7325cd1ffc5c8c0887538fcfe3caea1826f6aba606e6a2b6050fc15ffd033dcc. Both independent paths agree on the screened membership, decisions, positive and invalid counts and all three rates. The first host audit compared the full digest to the screened digest and stopped. Its failure record has digest 5bba80df2dda535d7a33795743c71a53db62599ccd60c01584a2d8d410a5b0c0. The corrected audit keeps both commitments and requires equal digests on the same cohort. The train log, mask, decisions, checkpoint and evaluation were unchanged.

### First-answer validity including intermediate wall-clock saves

The direct development checklist reached at least one percent invalid first answers at 372, 400, 600. The last measurement is 27/1,267 across 20/181 development cases. Each first failure stays an error in its reference class. The separately monitored SkinCon panel has 3/301 invalid decisions. The fixed step-600 clinical protocol is unchanged.

| Step | Invalid | Cases | On positive | On negative | Distinct criteria | Same question again | Same case again | Ranks 0–3 | SkinCon invalid | New training draws | Invalid draws | At cap |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0/0/0 | 0 | 0 | 0 | 0 |
| 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0/0/0 | 0 | 768 | 0 | 0 |
| 200 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0/0/0 | 0 | 50432 | 11 | 0 |
| 372 | 15 | 13 | 1 | 14 | 6 | 0 | 0 | 6/4/2/3 | 0 | 44032 | 22 | 13 |
| 400 | 25 | 21 | 7 | 18 | 7 | 4 | 5 | 7/4/4/10 | 2 | 7168 | 18 | 10 |
| 536 | 11 | 9 | 2 | 9 | 5 | 0 | 2 | 6/1/2/2 | 1 | 34816 | 190 | 105 |
| 600 | 27 | 20 | 11 | 16 | 7 | 1 | 1 | 12/5/6/4 | 3 | 16384 | 80 | 47 |

The recurrence columns refer to the immediately preceding saved development assessment. Each of the last three counts covers only the training segment since that assessment. Hitting the training length cap and failing to parse on development are separate events. Only decisions were retained for validation. The output text responsible for each validation failure cannot be recovered from that record.

Audit digest f8e0825860c4b2af227b80d0097d1b2819e68f3836630c6066622428800837f5. Full validity record digest bbfe184de7c3af4fe8c7e90dda8355403e42d8aa3e12052a6fe5bff6f34dfa8d.

### Optimizer and objective stability

The highest sampled KL term in updates 1–600 occurred at 413. Its value was 6279423.5, compared with the median of 0.423239 and empirical 99th percentile of 1.08957. 29 updates exceeded one, 1 exceeded ten. All logged statistics checked were finite. No step was removed or repeated. A large estimate can dominate the mean even when median values stay small.

The ZeRO-2 shards at 400 and 600 record a clipping threshold of 1.0. The log reports the global gradient norm before clipping. The optimizer checked at each listed checkpoint contains four consistent steps, finite master weights and finite AdamW moments. Across these updates 15 norms exceeded 1. The PPO clip fraction is a separate token-ratio statistic. The KL statistic averages exp(reference log probability − policy log probability) minus one minus that difference over tokens, then over responses. The objective multiplies this term by 0.02. The aggregates cannot identify which tokens caused the peak or establish that clipping eliminated its effect.

The first five rows are ranked by KL. The next 10 rows follow its peak in time. They can overlap the first five rows.

| Step | KL estimate | Loss | Global norm | PPO clip fraction | Mean abs log probability gap | Valid fraction | Length cap |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 413 | 6279423.5 | 125588.453 | 376192960 | 0.00762894284 | 0.0067516109 | 0.9921875 | 2 |
| 524 | 1.2219938 | 0.00260390528 | 2.57328105 | 0.00868054479 | 0.00745187188 | 0.98828125 | 2 |
| 570 | 1.19703043 | -0.00321908388 | 1.15169954 | 0.0108139003 | 0.00893094949 | 1 | 0 |
| 571 | 1.12492514 | -0.0066884039 | 0.616159379 | 0.0089241229 | 0.00861895271 | 0.99609375 | 1 |
| 593 | 1.11006904 | -0.00955607183 | 0.462359101 | 0.0121083986 | 0.00991757773 | 0.9921875 | 0 |
| 414 | 0.644760549 | -0.0135530261 | 0.321089536 | 0.00792251527 | 0.00634572282 | 1 | 0 |
| 415 | 0.673609197 | -0.0216019992 | 0.502089024 | 0.0080313636 | 0.00724484492 | 0.99609375 | 1 |
| 416 | 0.683550477 | -0.0261352658 | 0.372956544 | 0.00959692243 | 0.00762721011 | 0.99609375 | 0 |
| 417 | 0.640468776 | -0.0190895423 | 0.394026965 | 0.00771590183 | 0.00668641226 | 0.984375 | 2 |
| 418 | 0.658919871 | -0.0122581543 | 0.386574596 | 0.00873223413 | 0.00719605479 | 0.9921875 | 2 |
| 419 | 0.761774063 | -0.0159814153 | 1.31137347 | 0.00714353286 | 0.00643461896 | 0.99609375 | 1 |
| 420 | 0.742477417 | -0.0133950654 | 0.331013322 | 0.00808188319 | 0.00643139239 | 1 | 0 |
| 421 | 0.644035637 | -0.016998589 | 0.378249407 | 0.00882297475 | 0.00743166264 | 0.9921875 | 2 |
| 422 | 0.65924716 | -0.0157649592 | 0.438189298 | 0.00842523761 | 0.0069146771 | 1 | 0 |
| 423 | 0.655118465 | -0.0139261615 | 0.306409687 | 0.00765625667 | 0.00655665342 | 0.99609375 | 1 |

The split reference check replays selected placements against the full scorer. Replay steps were 1, 248, 329, 354, 374, 399, 473, 580. A carried reference error in another step's log does not mean the step was independently replayed.

The immutable training prefix SHA-256 is e1094aab556cc8a99f21416b60d4caaceecabd1d52520af3d12200bd926382af. Clipping implementation SHA-256 is e6c4be8e272c4cb6aa23c5ad9d10b3253749664bd7d3e2ca9a804417363d6793. Audit SHA-256 is a118794ec72a56a3dfe67b7ea03934a437b3acddc263a077495aa009ddd800eb.

## Verify mg4_occlusion_acl_v2 clinical endpoints · 2026-12-18T08:51:03Z

The MedGemma-4B Occlusion-VPMI-GRPO 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. Structured unparsed rate at least 1% on Derm7pt, Derm7pt_findings, DDI, Fitzpatrick17k.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 1.52 | 5.59 | 6.09 | 0.00 | – | – |
| Derm7pt official_test_diagnosis | structured | 69.11 | 54.32 | 53.11 | 50.50 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 69.11 | 54.32 | 52.62 | 50.50 | – | – |
| Derm7pt official_test_checklist | raw | 79.42 | – | 41.54 | – | 92.79 | 49.51 |
| Derm7pt official_test_checklist | structured | 78.12 | – | 40.86 | – | 91.05 | 47.98 |
| Derm7pt official_test_checklist | structured-closed-retry | 79.89 | – | 43.77 | – | 92.79 | 51.23 |
| SkinCon test_content_grouped | raw | 93.01 | – | 28.47 | – | 93.80 | 60.19 |
| SkinCon test_content_grouped | structured | 92.13 | – | 23.79 | – | 92.90 | 57.12 |
| SkinCon test_content_grouped | structured-closed-retry | 92.77 | – | 28.01 | – | 93.51 | 59.45 |
| DDI full_ood_656 | raw | 37.04 | 29.03 | 39.33 | 12.28 | – | – |
| DDI V-VI | raw | 30.43 | 24.90 | 36.63 | 14.58 | – | – |
| DDI full_ood_656 | structured | 68.75 | 61.83 | 61.90 | 47.37 | – | – |
| DDI V-VI | structured | 72.46 | 58.81 | 59.46 | 33.33 | – | – |
| DDI full_ood_656 | structured-closed-retry | 70.43 | 63.91 | 63.24 | 50.29 | – | – |
| DDI V-VI | structured-closed-retry | 72.95 | 59.85 | 60.25 | 35.42 | – | – |
| Fitzpatrick17k ood_3k | raw | 42.77 | 42.77 | 48.79 | 22.67 | – | – |
| Fitzpatrick17k ood_3k | structured | 72.87 | 72.87 | 72.88 | 57.60 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 74.23 | 74.23 | 73.64 | 59.27 | – | – |
| MedThinkVQA test | raw | 32.08 | – | – | – | – | – |
| MedThinkVQA test | structured | 43.89 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 44.17 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 97.53 | – | 54.82 | – | 99.28 | 84.21 |
| IU-Xray test_explicit | structured | 97.36 | – | 53.51 | – | 99.46 | 82.61 |
| IU-Xray test_explicit | structured-closed-retry | 97.36 | – | 53.51 | – | 99.46 | 82.61 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 4 | 395 | 1.01 |
| Derm7pt_findings | 69 | 2765 | 2.50 |
| SkinCon | 217 | 31008 | 0.70 |
| DDI | 13 | 656 | 1.98 |
| Fitzpatrick17k | 55 | 3000 | 1.83 |
| MedThinkVQA | 6 | 720 | 0.83 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 2 | 207 | 0.97 |

Unparsed first responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. The adapter digest is f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98. The scored data remain under /225045038/CausalDDx/outputs/mg4_occlusion_acl_v2_eval/medgemma_4b on the server.

The clinical matrix scores seven Derm7pt criteria separately from diagnosis. IU-Xray covers explicitly mentioned findings. Patient grouping is unavailable on some panels. The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 364 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 81 | 84 | 6 | 108 | 370 | 7 | 47.37 | 76.29 |
| I–II | 208 | 23 | 26 | 0 | 41 | 116 | 2 | 46.94 | 72.96 |
| III–IV | 241 | 42 | 28 | 4 | 42 | 120 | 5 | 56.76 | 71.86 |
| V–VI | 207 | 16 | 30 | 2 | 25 | 134 | 0 | 33.33 | 84.28 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

## Start mg4_valor_acl_v2 · 2026-12-18T08:51:21Z

The 70-hour guard registered mg4_valor_acl_v2 at 2026-12-18T08:51:19.614794+00:00. Four rollout and four policy ranks use the same locked SFT adapter and prompt schedule for 600 updates with training seed 2027. The fixed batch contains 32 prompts and eight continuations per prompt. The first extra snapshot is at step 3.

## mg4_valor_acl_v2 step=3 elapsed=0.060h · 2026-12-18T08:55:32Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 3/600 updates. Elapsed time is 215.6 seconds. Training accuracy averaged 79.17%, validity 100.00000% (0 invalid of 768) and update time 7.73 seconds. Peak policy allocation was 30.14 GiB. Status RUNNING.

The order digest is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. The adapter digest is 4d3daeeafd52a7bd87b7f84e3a1fc8243c62c5a820dd490561e1c0cc37b8a6d9. Full checkpoint SHA-256 78db6548c9cc66b067f94bb57fc42986dcff074ba6f67646fcfdfb38b242fbd3 across 17 files and 2,297,646,279 bytes. Local checkpoint /225045038/CausalDDx/checkpoints/mg4_valor_acl_v2/step_0000003.

After whole-case exclusions, development positive F1 and specificity are 87.54% and 87.73% on 301 SkinCon decisions and 45.70% and 90.96% on 1,267 checklist decisions. The terminal step is fixed.

## Pair first answers and diagnostic evidence for mg4_occlusion_acl_v2 · 2026-12-18T08:55:58Z

The mg4_occlusion_acl_v2 first answer audit measured Joint 0/395 and true present 0/699. 33/395 responses repeated a concept. No repeated claim increased coverage.

| Run | Correct | Valid | Joint | True + | False + | True − | False − | Conflict | Repeated responses | Extra claims | Repeated same sign |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_sft_acl_v2 | 253 | 395 | 144 | 95 | 42 | 847 | 195 | 0 | 1 | 1 | 1 |
| mg4_outcome_acl_v2 | 275 | 395 | 144 | 125 | 95 | 818 | 143 | 0 | 0 | 0 | 0 |
| mg4_cvc_acl_v4 | 277 | 395 | 102 | 150 | 61 | 742 | 88 | 0 | 1 | 1 | 1 |
| mg4_occlusion_acl_v2 | 273 | 390 | 0 | 0 | 2 | 0 | 0 | 0 | 33 | 40 | 31 |

Joint requires a correct diagnosis, a valid structured trace and at least three distinct supported criteria with no malformed, unknown, conflicting or contradicted criterion. Coverage counts positive checklist entries across all cases. A trace may repeat a correct concept without contributing a second distinct criterion. The repeated-response column ignores polarity, normalizes Unicode and collapses whitespace. The final column uses the original signed counting rule. These measures concern the consistency of generated answers and evidence. Clinical safety was not assessed.

### Decomposition of Joint and positive evidence

| Run | Joint | With true positive | Absence only | Absence only despite positive findings | True positives in trace | Direct true positives | Shared positives |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_sft_acl_v2 | 144 | 13 | 131 | 41 | 95 | 267 | 93 |
| mg4_outcome_acl_v2 | 144 | 27 | 117 | 30 | 125 | 328 | 106 |
| mg4_cvc_acl_v4 | 102 | 57 | 45 | 13 | 150 | 302 | 131 |
| mg4_occlusion_acl_v2 | 0 | 0 | 0 | 0 | 0 | 279 | 0 |

Joint counts use 395 diagnosis cases. Direct and traced positives use 699 annotated positive criteria. The first two evidence columns after Joint are disjoint. Their sum must equal Joint. Decomposition SHA-256 daf1cc171c403eba07f96bffdc396169c45b91da80bd5811dc2bcf8e6e34f6aa.

The first display attempt stopped because an event counter with no occurrences lacked the true-positive key. Replaying the full decomposition recovered exactly the same stored bytes. Its zero is independently confirmed by zero shared positives plus zero trace-only positives. All 699 positive annotation opportunities were unmentioned by exact name. The archived guard digest for the display failure is af26a41919cc947596aa816518eac3988f767c68ea5d549adbd460ccf5356045.

There were 273 correct diagnoses. The frozen checklist recognized only 2 of 1130 distinct case and concept pairs. Both recognized claims were false positives. The other 1128 distinct names did not match the checklist. The zero in Joint describes failure to supply verifiable evidence under this rubric. It provides no estimate of how many unrecognized names might be clinically meaningful or synonymous. Separate direct questions yielded 279 true positives out of 699.

### mg4_occlusion_acl_v2 minus mg4_sft_acl_v2

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 43.96 | 54.32 | +10.36 [+3.76, +16.97] |
| Derm7pt | mal_sens | 395 | 395 | 22.77 | 50.50 | +27.72 [+19.80, +36.63] |
| Derm7pt | acc | 395 | 395 | 64.05 | 69.11 | +5.06 [+1.52, +8.61] |
| Derm7pt | macro_f1 | 395 | 395 | 38.13 | 53.11 | +14.98 [+7.86, +21.72] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 48.59 | 47.98 | -0.61 [-3.20, +2.01] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 93.56 | 91.05 | -2.52 [-3.76, -1.33] |
| SkinCon | pos_f1 | 31008 | 644 | 56.60 | 57.12 | +0.52 [-0.60, +1.54] |
| SkinCon | neg_spec | 31008 | 644 | 92.35 | 92.90 | +0.56 [+0.24, +0.83] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 60.47 | 60.28 | -0.20 [-1.24, +0.75] |
| SkinCon_seen | neg_spec | 24548 | 644 | 91.77 | 92.06 | +0.29 [-0.03, +0.57] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 21.50 | 23.14 | +1.64 [-1.79, +5.08] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 94.43 | 95.94 | +1.51 [+0.93, +2.09] |
| DDI | acc | 656 | 656 | 61.28 | 68.75 | +7.47 [+3.66, +11.43] |
| DDI | bacc | 656 | 656 | 59.24 | 61.83 | +2.59 [-1.80, +7.14] |
| DDI | mal_sens | 656 | 656 | 54.97 | 47.37 | -7.60 [-15.30, +0.55] |
| DDI-V-VI | acc | 207 | 207 | 59.90 | 72.46 | +12.56 [+5.31, +19.81] |
| DDI-V-VI | bacc | 207 | 207 | 57.90 | 58.81 | +0.90 [-7.55, +9.44] |
| DDI-V-VI | mal_sens | 207 | 207 | 54.17 | 33.33 | -20.83 [-36.17, -5.56] |
| Fitzpatrick17k | acc | 3000 | 3000 | 72.37 | 72.87 | +0.50 [-1.17, +2.17] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 72.37 | 72.87 | +0.50 [-1.10, +2.13] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 68.53 | 57.60 | -10.93 [-13.41, -8.45] |
| MedThinkVQA | acc | 720 | 720 | 44.17 | 43.89 | -0.28 [-2.64, +2.08] |
| IU-Xray | pos_f1 | 607 | 338 | 85.11 | 82.61 | -2.50 [-8.10, +2.19] |
| IU-Xray | neg_spec | 607 | 338 | 99.46 | 99.46 | +0.00 [+0.00, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 3.29 | 0.00 | -3.29 [-5.06, -1.77] |
| Free diagnosis | joint all absent | 395 | 395 | 33.16 | 0.00 | -33.16 [-37.22, -29.11] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 10.38 | 0.00 | -10.38 [-13.42, -7.59] |
| Free diagnosis | joint | 395 | 395 | 36.46 | 0.00 | -36.46 [-40.76, -32.15] |
| Free diagnosis | true present | 395 | 395 | 13.59 | 0.00 | -13.59 [-16.32, -10.89] |
| Free diagnosis | false present | 395 | 395 | 2.03 | 0.10 | -1.94 [-2.64, -1.29] |
| Free diagnosis | supported | 395 | 395 | 34.07 | 0.00 | -34.07 [-35.01, -33.09] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 94 | 81 | 18 | 31 | 18 | 27 | 0 | 6 | -7.60 [-15.20, +0.00] |
| I-II | 49 | 21 | 23 | 5 | 3 | 5 | 3 | 0 | 0 | +4.08 [-6.12, +14.29] |
| III-IV | 74 | 47 | 42 | 10 | 15 | 10 | 11 | 0 | 4 | -6.76 [-20.27, +6.76] |
| I-IV | 123 | 68 | 65 | 15 | 18 | 15 | 14 | 0 | 4 | -2.44 [-11.38, +6.50] |
| V-VI | 48 | 26 | 16 | 3 | 13 | 3 | 13 | 0 | 2 | -20.83 [-35.42, -6.25] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -18.39 [-35.77, -0.66] points.

### mg4_occlusion_acl_v2 minus mg4_outcome_acl_v2

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 55.62 | 54.32 | -1.30 [-7.47, +4.67] |
| Derm7pt | mal_sens | 395 | 395 | 52.48 | 50.50 | -1.98 [-7.92, +2.97] |
| Derm7pt | acc | 395 | 395 | 69.62 | 69.11 | -0.51 [-3.29, +2.28] |
| Derm7pt | macro_f1 | 395 | 395 | 54.40 | 53.11 | -1.29 [-7.42, +4.43] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 54.26 | 47.98 | -6.28 [-8.97, -3.71] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 91.19 | 91.05 | -0.15 [-1.40, +1.06] |
| SkinCon | pos_f1 | 31008 | 644 | 59.97 | 57.12 | -2.85 [-3.91, -1.89] |
| SkinCon | neg_spec | 31008 | 644 | 93.55 | 92.90 | -0.65 [-0.94, -0.39] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 62.92 | 60.28 | -2.65 [-3.67, -1.75] |
| SkinCon_seen | neg_spec | 24548 | 644 | 92.70 | 92.06 | -0.64 [-0.94, -0.37] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 25.85 | 23.14 | -2.71 [-5.83, +0.19] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 96.64 | 95.94 | -0.70 [-1.16, -0.27] |
| DDI | acc | 656 | 656 | 66.16 | 68.75 | +2.59 [-0.61, +5.79] |
| DDI | bacc | 656 | 656 | 61.97 | 61.83 | -0.14 [-3.97, +3.63] |
| DDI | mal_sens | 656 | 656 | 53.22 | 47.37 | -5.85 [-12.74, +0.62] |
| DDI-V-VI | acc | 207 | 207 | 64.25 | 72.46 | +8.21 [+2.42, +14.01] |
| DDI-V-VI | bacc | 207 | 207 | 54.91 | 58.81 | +3.89 [-2.79, +10.56] |
| DDI-V-VI | mal_sens | 207 | 207 | 37.50 | 33.33 | -4.17 [-16.07, +7.27] |
| Fitzpatrick17k | acc | 3000 | 3000 | 76.77 | 72.87 | -3.90 [-5.23, -2.57] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 76.77 | 72.87 | -3.90 [-5.22, -2.59] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 66.47 | 57.60 | -8.87 [-11.04, -6.71] |
| MedThinkVQA | acc | 720 | 720 | 44.31 | 43.89 | -0.42 [-2.64, +1.81] |
| IU-Xray | pos_f1 | 607 | 338 | 83.33 | 82.61 | -0.72 [-6.54, +4.91] |
| IU-Xray | neg_spec | 607 | 338 | 99.10 | 99.46 | +0.36 [+0.00, +0.91] |
| Free diagnosis | joint with positive | 395 | 395 | 6.84 | 0.00 | -6.84 [-9.37, -4.56] |
| Free diagnosis | joint all absent | 395 | 395 | 29.62 | 0.00 | -29.62 [-33.67, -25.57] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 7.59 | 0.00 | -7.59 [-10.13, -5.06] |
| Free diagnosis | joint | 395 | 395 | 36.46 | 0.00 | -36.46 [-41.01, -31.90] |
| Free diagnosis | true present | 395 | 395 | 17.88 | 0.00 | -17.88 [-20.45, -15.37] |
| Free diagnosis | false present | 395 | 395 | 4.60 | 0.10 | -4.50 [-5.46, -3.60] |
| Free diagnosis | supported | 395 | 395 | 34.10 | 0.00 | -34.10 [-35.05, -33.09] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 91 | 81 | 12 | 22 | 12 | 18 | 0 | 6 | -5.85 [-12.28, +0.58] |
| I-II | 49 | 24 | 23 | 2 | 3 | 2 | 3 | 0 | 0 | -2.04 [-10.20, +6.12] |
| III-IV | 74 | 49 | 42 | 7 | 14 | 7 | 10 | 0 | 4 | -9.46 [-21.62, +2.70] |
| I-IV | 123 | 73 | 65 | 9 | 17 | 9 | 13 | 0 | 4 | -6.50 [-14.63, +1.63] |
| V-VI | 48 | 18 | 16 | 3 | 5 | 3 | 5 | 0 | 2 | -4.17 [-14.58, +6.25] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by +2.34 [-11.69, +16.36] points.

### mg4_occlusion_acl_v2 minus mg4_cvc_acl_v4

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 59.88 | 54.32 | -5.56 [-11.34, -0.09] |
| Derm7pt | mal_sens | 395 | 395 | 57.43 | 50.50 | -6.93 [-12.87, -1.98] |
| Derm7pt | acc | 395 | 395 | 70.13 | 69.11 | -1.01 [-3.80, +1.77] |
| Derm7pt | macro_f1 | 395 | 395 | 57.24 | 53.11 | -4.13 [-10.19, +1.91] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 52.39 | 47.98 | -4.41 [-6.80, -2.05] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 92.64 | 91.05 | -1.60 [-2.73, -0.53] |
| SkinCon | pos_f1 | 31008 | 644 | 49.82 | 57.12 | +7.30 [+6.12, +8.40] |
| SkinCon | neg_spec | 31008 | 644 | 89.24 | 92.90 | +3.67 [+3.31, +4.00] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 60.23 | 60.28 | +0.05 [-0.92, +0.95] |
| SkinCon_seen | neg_spec | 24548 | 644 | 91.47 | 92.06 | +0.59 [+0.28, +0.86] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 10.61 | 23.14 | +12.53 [+8.74, +16.41] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 81.17 | 95.94 | +14.78 [+13.72, +15.83] |
| DDI | acc | 656 | 656 | 68.60 | 68.75 | +0.15 [-2.90, +3.20] |
| DDI | bacc | 656 | 656 | 64.19 | 61.83 | -2.36 [-6.23, +1.45] |
| DDI | mal_sens | 656 | 656 | 54.97 | 47.37 | -7.60 [-14.61, -0.62] |
| DDI-V-VI | acc | 207 | 207 | 67.15 | 72.46 | +5.31 [+0.48, +10.63] |
| DDI-V-VI | bacc | 207 | 207 | 55.35 | 58.81 | +3.46 [-3.05, +9.85] |
| DDI-V-VI | mal_sens | 207 | 207 | 33.33 | 33.33 | +0.00 [-11.63, +11.76] |
| Fitzpatrick17k | acc | 3000 | 3000 | 76.53 | 72.87 | -3.67 [-4.97, -2.40] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 76.53 | 72.87 | -3.67 [-4.94, -2.41] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 65.20 | 57.60 | -7.60 [-9.64, -5.54] |
| MedThinkVQA | acc | 720 | 720 | 44.44 | 43.89 | -0.56 [-2.78, +1.67] |
| IU-Xray | pos_f1 | 607 | 338 | 83.33 | 82.61 | -0.72 [-6.54, +4.91] |
| IU-Xray | neg_spec | 607 | 338 | 99.10 | 99.46 | +0.36 [+0.00, +0.91] |
| Free diagnosis | joint with positive | 395 | 395 | 14.43 | 0.00 | -14.43 [-17.72, -11.39] |
| Free diagnosis | joint all absent | 395 | 395 | 11.39 | 0.00 | -11.39 [-14.43, -8.35] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 3.29 | 0.00 | -3.29 [-5.06, -1.77] |
| Free diagnosis | joint | 395 | 395 | 25.82 | 0.00 | -25.82 [-30.13, -21.77] |
| Free diagnosis | true present | 395 | 395 | 21.46 | 0.00 | -21.46 [-24.10, -18.87] |
| Free diagnosis | false present | 395 | 395 | 2.95 | 0.10 | -2.86 [-3.66, -2.12] |
| Free diagnosis | supported | 395 | 395 | 32.26 | 0.00 | -32.26 [-33.13, -31.39] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 94 | 81 | 12 | 25 | 12 | 20 | 0 | 6 | -7.60 [-14.62, -1.17] |
| I-II | 49 | 27 | 23 | 3 | 7 | 3 | 7 | 0 | 0 | -8.16 [-20.41, +4.08] |
| III-IV | 74 | 51 | 42 | 5 | 14 | 5 | 10 | 0 | 4 | -12.16 [-22.97, -1.35] |
| I-IV | 123 | 78 | 65 | 8 | 21 | 8 | 17 | 0 | 4 | -10.57 [-18.70, -2.44] |
| V-VI | 48 | 16 | 16 | 4 | 4 | 4 | 3 | 0 | 2 | +0.00 [-12.50, +12.50] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by +10.57 [-3.91, +24.95] points.

All 39,151 question IDs and prompt hashes matched within the backbone. Every invalid primary response remains a failure. The paired 10,000-replicate percentile intervals use seed 2027 and the same units as TASK-004. Derm7pt diagnosis and free traces resample cases within diagnostic classes. The checklist clusters criteria by case. SkinCon groups by image content, Fitzpatrick17k by the recorded group and IU-Xray by study. The detailed DDI analysis holds tone and class counts fixed. The primary DDI intervals resample the original cases. Descriptive intervals do not adjust for multiple comparisons or training seeds. Archive digest 3db5e0d4982da6c41539a38fc9afa96904b5f70c895e4a50080abeb76f471f0a.

## mg4_valor_acl_v2 step=200 elapsed=0.418h · 2026-12-18T09:16:57Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 200/600 updates. Elapsed time is 1504.0 seconds. Training accuracy averaged 76.36%, validity 99.99414% (3 invalid of 51,200) and update time 6.34 seconds. Peak policy allocation was 33.36 GiB. Status RUNNING.

The order digest is 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. The adapter digest is 79cd869f072c5b1140967b4ece13de9e1afc73fb5956f27a0839b4277757046e. Full checkpoint SHA-256 541aed48ff7394dafd7bf96083fb6faa546eb9637a8847fc82250ddab035a4d1 across 17 files and 2,297,606,672 bytes. Local checkpoint /225045038/CausalDDx/checkpoints/mg4_valor_acl_v2/step_0000200.

After whole-case exclusions, development positive F1 and specificity are 87.14% and 87.73% on 301 SkinCon decisions and 49.57% and 89.34% on 1,267 checklist decisions. The terminal step is fixed.

## mg4_valor_acl_v2 step=400 elapsed=0.752h · 2026-12-18T09:37:03Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 400/600 updates. Elapsed time is 2708.7 seconds. Training accuracy averaged 77.54%, validity 99.99316% (7 invalid of 102,400) and update time 6.06 seconds. Peak policy allocation was 33.44 GiB. Status RUNNING.

The order digest is 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. The adapter digest is 53505baf7de0ced5c87747889db7bb4621a5ab703290d17781e28369201cd5f6. Full checkpoint SHA-256 2d01839db1508c584f5400c70e2e1e4eb81975b7e9724edad9bd8bcb6f7a57b0 across 17 files and 2,297,578,523 bytes. Local checkpoint /225045038/CausalDDx/checkpoints/mg4_valor_acl_v2/step_0000400.

After whole-case exclusions, development positive F1 and specificity are 87.86% and 88.34% on 301 SkinCon decisions and 51.43% and 88.81% on 1,267 checklist decisions. The terminal step is fixed.

## mg4_valor_acl_v2 step=600 elapsed=1.068h · 2026-12-18T09:56:06Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 600/600 updates. Elapsed time is 3843.8 seconds. Training accuracy averaged 78.22%, validity 99.99284% (11 invalid of 153,600) and update time 5.87 seconds. Peak policy allocation was 33.44 GiB. Status COMPLETED.

The order digest is 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. The adapter digest is f938a8375b5bb373c12d0bac5311957e1f4289a15eda8156f76cb5e1715f4809. Full checkpoint SHA-256 b242207d3e9fc76d03502d223ed298d0c0ec28c8e29229ad345b36cb9f01aed0 across 13 files and 2,296,899,682 bytes. Local checkpoint /225045038/CausalDDx/checkpoints/mg4_valor_acl_v2/step_0000600.

After whole-case exclusions, development positive F1 and specificity are 87.36% and 88.96% on 301 SkinCon decisions and 50.36% and 91.60% on 1,267 checklist decisions. The terminal step is fixed.

## Start mg4_valor_acl_v2 clinical evaluation · 2026-12-18T09:56:26Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_mg4_valor_acl_v2. Adapter SHA-256 is f938a8375b5bb373c12d0bac5311957e1f4289a15eda8156f76cb5e1715f4809.

## Audit training and development decisions for mg4_valor_acl_v2 · 2026-12-18T09:56:40Z

Reconstructed the training schedule for mg4_valor_acl_v2. All 600 batches match MedGemma Outcome by prompt digest. The run produced 153,600 responses to 19,200 prompts, with 8,726,278 generated tokens and 2 capped responses. The initial adapter SHA-256 was 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Peak policy allocation was 33.44 GiB. The maximum absolute error across explicit reference replay checks was 0. Mean update time was 5.87 s.

The frozen DermLIP expert scored 144,000 dermatology responses. A count check on each of 600 batches confirmed that the remaining 9,600 IU-Xray responses used only the outcome and format terms. The proxy weight was 0.5. Expert weights SHA-256 c01315cc8bda77decb7bfaaafaf4668979d065d0ded33c1cb42108cd8d56fedf.

### Screened development monitoring

| Panel | Step | Cases | Questions | Invalid | Acc % | Pos F1 % | Neg Spec % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SkinCon | 0 | 301 | 301 | 0 | 88.04 | 87.14 | 87.73 |
| SkinCon | 3 | 301 | 301 | 0 | 88.37 | 87.54 | 87.73 |
| SkinCon | 200 | 301 | 301 | 0 | 88.04 | 87.14 | 87.73 |
| SkinCon | 400 | 301 | 301 | 0 | 88.70 | 87.86 | 88.34 |
| SkinCon | 600 | 301 | 301 | 0 | 88.37 | 87.36 | 88.96 |
| Derm7pt | 0 | 181 | 1267 | 0 | 76.95 | 45.93 | 91.60 |
| Derm7pt | 3 | 181 | 1267 | 0 | 76.56 | 45.70 | 90.96 |
| Derm7pt | 200 | 181 | 1267 | 0 | 76.87 | 49.57 | 89.34 |
| Derm7pt | 400 | 181 | 1267 | 0 | 77.19 | 51.43 | 88.81 |
| Derm7pt | 600 | 181 | 1267 | 0 | 78.22 | 50.36 | 91.60 |

The 600-update endpoint was fixed. The following changes are percentage points with 95% intervals from the same 10,000 paired case draws per panel. Initial denotes development decisions before the first update of this control.

| Panel | Reference | Acc | Pos F1 | Neg Spec |
| --- | --- | ---: | ---: | ---: |
| SkinCon | initial | +0.33 [-1.00, +1.66] | +0.22 [-1.40, +1.85] | +1.23 [+0.00, +3.14] |
| SkinCon | mg4_outcome_acl_v2 | +0.00 [-1.00, +1.00] | +0.00 [-1.21, +1.21] | +0.00 [+0.00, +0.00] |
| SkinCon | mg4_cvc_acl_v4 | -0.33 [-1.99, +1.00] | -0.58 [-2.33, +0.97] | +1.23 [+0.00, +3.14] |
| Derm7pt | initial | +1.26 [-0.39, +2.92] | +4.43 [-0.07, +9.49] | +0.00 [-1.64, +1.59] |
| Derm7pt | mg4_outcome_acl_v2 | +1.03 [-0.47, +2.45] | -1.87 [-5.42, +1.61] | +3.34 [+2.03, +4.73] |
| Derm7pt | mg4_cvc_acl_v4 | +1.03 [-0.32, +2.37] | +0.80 [-2.92, +4.66] | +1.61 [+0.43, +2.83] |

The complete SkinCon archive covers 323 decisions with SHA-256 93bde6d9a8cbdb1befcc21418e70245ee9c70a4d8f5ec2b97898219d56919233. Only the 301 eligible decisions enter the rates and paired analysis. Their separate digest is 8345b13eb6bf070d0065fc6c622e26e42144d6af48f6e01d27e991f42ad5ae4f. Both independent paths agree on the screened membership, decisions, positive and invalid counts and all three rates.

### First-answer validity including intermediate wall-clock saves

All recorded direct checklist invalid rates were below one percent. The last measurement is 0/1,267 across 0/181 development cases. Each first failure stays an error in its reference class. The separately monitored SkinCon panel has 0/301 invalid decisions. The fixed step-600 clinical protocol is unchanged.

| Step | Invalid | Cases | On positive | On negative | Distinct criteria | Same question again | Same case again | Ranks 0–3 | SkinCon invalid | New training draws | Invalid draws | At cap |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0/0/0 | 0 | 0 | 0 | 0 |
| 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0/0/0 | 0 | 768 | 0 | 0 |
| 200 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0/0/0 | 0 | 50432 | 3 | 1 |
| 400 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0/0/0 | 0 | 51200 | 4 | 1 |
| 600 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0/0/0 | 0 | 51200 | 4 | 0 |

The recurrence columns refer to the immediately preceding saved development assessment. Each of the last three counts covers only the training segment since that assessment. Hitting the training length cap and failing to parse on development are separate events. Only decisions were retained for validation. The output text responsible for each validation failure cannot be recovered from that record.

Audit digest 89227caa687d6d08e0c4753cb30928eae0483e13571e759b30c51dd16c6122dd. Full validity record digest 1be486ea9c4ceea9ccec94dee5ad9573fa0743408012b9f81586db857a3dc3dd.

### Optimizer and objective stability

The highest sampled KL term in updates 1–600 occurred at 525. Its value was 0.13259089, compared with the median of 0.0253501 and empirical 99th percentile of 0.0766175. 0 updates exceeded one, 0 exceeded ten. All logged statistics checked were finite. No step was removed or repeated. A large estimate can dominate the mean even when median values stay small.

The ZeRO-2 shards at 400 and 600 record a clipping threshold of 1.0. The log reports the global gradient norm before clipping. The optimizer checked at each listed checkpoint contains four consistent steps, finite master weights and finite AdamW moments. Across these updates 1 norms exceeded 1. The PPO clip fraction is a separate token-ratio statistic. The KL statistic averages exp(reference log probability − policy log probability) minus one minus that difference over tokens, then over responses. The objective multiplies this term by 0.02. The aggregates cannot identify which tokens caused the peak or establish that clipping eliminated its effect.

The first five rows are ranked by KL. The next 10 rows follow its peak in time. They can overlap the first five rows.

| Step | KL estimate | Loss | Global norm | PPO clip fraction | Mean abs log probability gap | Valid fraction | Length cap |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 525 | 0.13259089 | 0.00289401342 | 0.679244697 | 0.00136966724 | 0.0015101328 | 1 | 0 |
| 471 | 0.091026634 | 0.00186926685 | 0.259088457 | 0.00106999849 | 0.00124679902 | 1 | 0 |
| 533 | 0.0845201537 | 0.00180017133 | 0.202426478 | 0.000955059077 | 0.00113183726 | 1 | 0 |
| 319 | 0.0803104416 | 0.00161426445 | 0.195089802 | 0.000342825078 | 0.00118184928 | 1 | 0 |
| 347 | 0.0782993436 | 0.00160101289 | 0.296590805 | 0.000336336147 | 0.00121512113 | 1 | 0 |
| 526 | 0.0239912458 | 0.000449773681 | 0.134468421 | 0.00140346936 | 0.00142738642 | 1 | 0 |
| 527 | 0.0323555917 | 0.000734578178 | 0.186349511 | 0.00157351722 | 0.00165903871 | 1 | 0 |
| 528 | 0.0367382616 | 0.000865655136 | 0.163761482 | 0.00151088822 | 0.00156268326 | 1 | 0 |
| 529 | 0.0181638766 | 0.00040938516 | 0.151540235 | 0.000919203507 | 0.00100153685 | 1 | 0 |
| 530 | 0.0256319717 | 0.000594744401 | 0.145021304 | 0.00145501154 | 0.00126452139 | 1 | 0 |
| 531 | 0.0293796267 | 0.000539800618 | 0.155508906 | 0.000741345866 | 0.00123892305 | 1 | 0 |
| 532 | 0.0329318941 | 0.000648827408 | 0.171537742 | 0.00103679334 | 0.00135160564 | 1 | 0 |
| 533 | 0.0845201537 | 0.00180017133 | 0.202426478 | 0.000955059077 | 0.00113183726 | 1 | 0 |
| 534 | 0.0279409736 | 0.000478780101 | 0.15627858 | 0.00112074753 | 0.00119092222 | 1 | 0 |
| 535 | 0.0371735282 | 0.000861488283 | 0.156769931 | 0.000787106925 | 0.00111502316 | 1 | 0 |

The immutable training prefix SHA-256 is aa220ad7e8766d50e5f4a844f55fd2311c6986742d71eb6f8f4c2137fb16c0dd. Clipping implementation SHA-256 is e6c4be8e272c4cb6aa23c5ad9d10b3253749664bd7d3e2ca9a804417363d6793. Audit SHA-256 is 67e1580cdcfa382c37651c3f0f7bef8f92dc8f7fd90df1c8a70e98dc6f149edd.

## Verify mg4_valor_acl_v2 clinical endpoints · 2026-12-18T10:10:01Z

The MedGemma-4B VALOR (DermLIP) 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 1.52 | 2.24 | 3.89 | 4.95 | – | – |
| Derm7pt official_test_diagnosis | structured | 69.62 | 58.73 | 54.99 | 61.39 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 69.62 | 58.73 | 54.70 | 61.39 | – | – |
| Derm7pt official_test_checklist | raw | 79.89 | – | 39.62 | – | 93.85 | 49.27 |
| Derm7pt official_test_checklist | structured | 80.18 | – | 39.93 | – | 93.76 | 50.54 |
| Derm7pt official_test_checklist | structured-closed-retry | 80.18 | – | 39.93 | – | 93.76 | 50.54 |
| SkinCon test_content_grouped | raw | 92.57 | – | 29.13 | – | 93.18 | 59.31 |
| SkinCon test_content_grouped | structured | 92.68 | – | 29.12 | – | 93.30 | 59.68 |
| SkinCon test_content_grouped | structured-closed-retry | 92.68 | – | 29.12 | – | 93.30 | 59.68 |
| DDI full_ood_656 | raw | 60.52 | 45.85 | 50.98 | 15.20 | – | – |
| DDI V-VI | raw | 56.52 | 41.88 | 48.06 | 14.58 | – | – |
| DDI full_ood_656 | structured | 71.04 | 66.40 | 65.02 | 56.73 | – | – |
| DDI V-VI | structured | 69.08 | 58.79 | 58.37 | 39.58 | – | – |
| DDI full_ood_656 | structured-closed-retry | 71.04 | 66.40 | 65.02 | 56.73 | – | – |
| DDI V-VI | structured-closed-retry | 69.08 | 58.79 | 58.37 | 39.58 | – | – |
| Fitzpatrick17k ood_3k | raw | 54.33 | 54.33 | 54.42 | 24.80 | – | – |
| Fitzpatrick17k ood_3k | structured | 74.73 | 74.73 | 74.27 | 61.27 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 74.73 | 74.73 | 74.27 | 61.27 | – | – |
| MedThinkVQA test | raw | 27.36 | – | – | – | – | – |
| MedThinkVQA test | structured | 44.03 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 44.03 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 97.69 | – | 55.52 | – | 99.28 | 85.42 |
| IU-Xray test_explicit | structured | 97.69 | – | 55.52 | – | 99.28 | 85.42 |
| IU-Xray test_explicit | structured-closed-retry | 97.69 | – | 55.52 | – | 99.28 | 85.42 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 2 | 395 | 0.51 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed first responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. The adapter digest is f938a8375b5bb373c12d0bac5311957e1f4289a15eda8156f76cb5e1715f4809. The scored data remain under /225045038/CausalDDx/outputs/mg4_valor_acl_v2_eval/medgemma_4b on the server.

The clinical matrix scores seven Derm7pt criteria separately from diagnosis. IU-Xray covers explicitly mentioned findings. Patient grouping is unavailable on some panels. The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 2 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 97 | 74 | 0 | 116 | 369 | 0 | 56.73 | 76.08 |
| I–II | 208 | 26 | 23 | 0 | 42 | 117 | 0 | 53.06 | 73.58 |
| III–IV | 241 | 52 | 22 | 0 | 39 | 128 | 0 | 70.27 | 76.65 |
| V–VI | 207 | 19 | 29 | 0 | 35 | 124 | 0 | 39.58 | 77.99 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

## Pair first answers and diagnostic evidence for mg4_valor_acl_v2 · 2026-12-18T10:10:48Z

The mg4_valor_acl_v2 first answer audit measured Joint 39/395 and true present 370/699. 0/395 responses repeated a concept. No repeated claim increased coverage.

| Run | Correct | Valid | Joint | True + | False + | True − | False − | Conflict | Repeated responses | Extra claims | Repeated same sign |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_sft_acl_v2 | 253 | 395 | 144 | 95 | 42 | 847 | 195 | 0 | 1 | 1 | 1 |
| mg4_outcome_acl_v2 | 275 | 395 | 144 | 125 | 95 | 818 | 143 | 0 | 0 | 0 | 0 |
| mg4_cvc_acl_v4 | 277 | 395 | 102 | 150 | 61 | 742 | 88 | 0 | 1 | 1 | 1 |
| mg4_valor_acl_v2 | 275 | 395 | 39 | 370 | 549 | 241 | 25 | 0 | 0 | 0 | 0 |

Joint requires a correct diagnosis, a valid structured trace and at least three distinct supported criteria with no malformed, unknown, conflicting or contradicted criterion. Coverage counts positive checklist entries across all cases. A trace may repeat a correct concept without contributing a second distinct criterion. The repeated-response column ignores polarity, normalizes Unicode and collapses whitespace. The final column uses the original signed counting rule. These measures concern the consistency of generated answers and evidence. Clinical safety was not assessed.

### Decomposition of Joint and positive evidence

| Run | Joint | With true positive | Absence only | Absence only despite positive findings | True positives in trace | Direct true positives | Shared positives |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_sft_acl_v2 | 144 | 13 | 131 | 41 | 95 | 267 | 93 |
| mg4_outcome_acl_v2 | 144 | 27 | 117 | 30 | 125 | 328 | 106 |
| mg4_cvc_acl_v4 | 102 | 57 | 45 | 13 | 150 | 302 | 131 |
| mg4_valor_acl_v2 | 39 | 35 | 4 | 0 | 370 | 280 | 208 |

Joint counts use 395 diagnosis cases. Direct and traced positives use 699 annotated positive criteria. The first two evidence columns after Joint are disjoint. Their sum must equal Joint. Decomposition SHA-256 a16e1c42af4fb9865ad177a24dd937f1d85512a85ac036346bb5cda2e717db81.

### mg4_valor_acl_v2 minus mg4_sft_acl_v2

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 43.96 | 58.73 | +14.78 [+8.55, +21.15] |
| Derm7pt | mal_sens | 395 | 395 | 22.77 | 61.39 | +38.61 [+29.70, +47.52] |
| Derm7pt | acc | 395 | 395 | 64.05 | 69.62 | +5.57 [+1.52, +9.62] |
| Derm7pt | macro_f1 | 395 | 395 | 38.13 | 54.99 | +16.85 [+10.42, +23.70] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 48.59 | 50.54 | +1.95 [-0.86, +4.86] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 93.56 | 93.76 | +0.19 [-0.79, +1.17] |
| SkinCon | pos_f1 | 31008 | 644 | 56.60 | 59.68 | +3.08 [+2.39, +3.75] |
| SkinCon | neg_spec | 31008 | 644 | 92.35 | 93.30 | +0.96 [+0.77, +1.14] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 60.47 | 62.68 | +2.21 [+1.55, +2.85] |
| SkinCon_seen | neg_spec | 24548 | 644 | 91.77 | 92.49 | +0.73 [+0.53, +0.92] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 21.50 | 27.00 | +5.50 [+2.55, +8.44] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 94.43 | 96.23 | +1.80 [+1.34, +2.26] |
| DDI | acc | 656 | 656 | 61.28 | 71.04 | +9.76 [+5.95, +13.57] |
| DDI | bacc | 656 | 656 | 59.24 | 66.40 | +7.17 [+2.49, +11.74] |
| DDI | mal_sens | 656 | 656 | 54.97 | 56.73 | +1.75 [-6.49, +9.76] |
| DDI-V-VI | acc | 207 | 207 | 59.90 | 69.08 | +9.18 [+2.42, +15.94] |
| DDI-V-VI | bacc | 207 | 207 | 57.90 | 58.79 | +0.88 [-7.04, +9.01] |
| DDI-V-VI | mal_sens | 207 | 207 | 54.17 | 39.58 | -14.58 [-28.57, +0.00] |
| Fitzpatrick17k | acc | 3000 | 3000 | 72.37 | 74.73 | +2.37 [+0.77, +3.93] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 72.37 | 74.73 | +2.37 [+0.82, +3.91] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 68.53 | 61.27 | -7.27 [-9.59, -4.91] |
| MedThinkVQA | acc | 720 | 720 | 44.17 | 44.03 | -0.14 [-2.36, +2.08] |
| IU-Xray | pos_f1 | 607 | 338 | 85.11 | 85.42 | +0.31 [-2.65, +3.46] |
| IU-Xray | neg_spec | 607 | 338 | 99.46 | 99.28 | -0.18 [-0.55, +0.00] |
| Free diagnosis | joint with positive | 395 | 395 | 3.29 | 8.86 | +5.57 [+3.04, +8.10] |
| Free diagnosis | joint all absent | 395 | 395 | 33.16 | 1.01 | -32.15 [-36.20, -28.10] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 10.38 | 0.00 | -10.38 [-13.42, -7.59] |
| Free diagnosis | joint | 395 | 395 | 36.46 | 9.87 | -26.58 [-31.39, -22.03] |
| Free diagnosis | true present | 395 | 395 | 13.59 | 52.93 | +39.34 [+35.69, +43.06] |
| Free diagnosis | false present | 395 | 395 | 2.03 | 26.57 | +24.54 [+23.09, +25.95] |
| Free diagnosis | supported | 395 | 395 | 34.07 | 22.10 | -11.97 [-13.49, -10.42] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 94 | 97 | 26 | 23 | 26 | 23 | 0 | 0 | +1.75 [-5.85, +9.94] |
| I-II | 49 | 21 | 26 | 10 | 5 | 10 | 5 | 0 | 0 | +10.20 [-4.08, +24.49] |
| III-IV | 74 | 47 | 52 | 13 | 8 | 13 | 8 | 0 | 0 | +6.76 [-5.41, +18.92] |
| I-IV | 123 | 68 | 78 | 23 | 13 | 23 | 13 | 0 | 0 | +8.13 [-1.63, +17.89] |
| V-VI | 48 | 26 | 19 | 3 | 10 | 3 | 10 | 0 | 0 | -14.58 [-29.17, +0.00] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -22.71 [-40.09, -6.15] points.

### mg4_valor_acl_v2 minus mg4_outcome_acl_v2

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 55.62 | 58.73 | +3.11 [-2.80, +8.99] |
| Derm7pt | mal_sens | 395 | 395 | 52.48 | 61.39 | +8.91 [+1.98, +15.84] |
| Derm7pt | acc | 395 | 395 | 69.62 | 69.62 | +0.00 [-3.54, +3.54] |
| Derm7pt | macro_f1 | 395 | 395 | 54.40 | 54.99 | +0.58 [-5.33, +6.36] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 54.26 | 50.54 | -3.72 [-6.20, -1.37] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 91.19 | 93.76 | +2.57 [+1.74, +3.46] |
| SkinCon | pos_f1 | 31008 | 644 | 59.97 | 59.68 | -0.29 [-0.83, +0.25] |
| SkinCon | neg_spec | 31008 | 644 | 93.55 | 93.30 | -0.25 [-0.38, -0.11] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 62.92 | 62.68 | -0.24 [-0.75, +0.28] |
| SkinCon_seen | neg_spec | 24548 | 644 | 92.70 | 92.49 | -0.20 [-0.35, -0.06] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 25.85 | 27.00 | +1.15 [-1.27, +3.75] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 96.64 | 96.23 | -0.41 [-0.73, -0.10] |
| DDI | acc | 656 | 656 | 66.16 | 71.04 | +4.88 [+1.83, +7.93] |
| DDI | bacc | 656 | 656 | 61.97 | 66.40 | +4.43 [+0.99, +7.92] |
| DDI | mal_sens | 656 | 656 | 53.22 | 56.73 | +3.51 [-2.41, +9.47] |
| DDI-V-VI | acc | 207 | 207 | 64.25 | 69.08 | +4.83 [-0.97, +10.63] |
| DDI-V-VI | bacc | 207 | 207 | 54.91 | 58.79 | +3.87 [-3.20, +10.97] |
| DDI-V-VI | mal_sens | 207 | 207 | 37.50 | 39.58 | +2.08 [-10.26, +14.63] |
| Fitzpatrick17k | acc | 3000 | 3000 | 76.77 | 74.73 | -2.03 [-3.27, -0.83] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 76.77 | 74.73 | -2.03 [-3.26, -0.85] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 66.47 | 61.27 | -5.20 [-7.16, -3.29] |
| MedThinkVQA | acc | 720 | 720 | 44.31 | 44.03 | -0.28 [-2.08, +1.53] |
| IU-Xray | pos_f1 | 607 | 338 | 83.33 | 85.42 | +2.08 [+0.00, +5.76] |
| IU-Xray | neg_spec | 607 | 338 | 99.10 | 99.28 | +0.18 [+0.00, +0.55] |
| Free diagnosis | joint with positive | 395 | 395 | 6.84 | 8.86 | +2.03 [-1.01, +5.06] |
| Free diagnosis | joint all absent | 395 | 395 | 29.62 | 1.01 | -28.61 [-32.66, -24.56] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 7.59 | 0.00 | -7.59 [-10.38, -5.06] |
| Free diagnosis | joint | 395 | 395 | 36.46 | 9.87 | -26.58 [-31.39, -21.77] |
| Free diagnosis | true present | 395 | 395 | 17.88 | 52.93 | +35.05 [+31.74, +38.44] |
| Free diagnosis | false present | 395 | 395 | 4.60 | 26.57 | +21.97 [+20.51, +23.42] |
| Free diagnosis | supported | 395 | 395 | 34.10 | 22.10 | -12.01 [-13.45, -10.52] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 91 | 97 | 17 | 11 | 17 | 11 | 0 | 0 | +3.51 [-2.34, +9.36] |
| I-II | 49 | 24 | 26 | 4 | 2 | 4 | 2 | 0 | 0 | +4.08 [-6.12, +14.29] |
| III-IV | 74 | 49 | 52 | 8 | 5 | 8 | 5 | 0 | 0 | +4.05 [-5.41, +13.51] |
| I-IV | 123 | 73 | 78 | 12 | 7 | 12 | 7 | 0 | 0 | +4.07 [-2.44, +10.57] |
| V-VI | 48 | 18 | 19 | 5 | 4 | 5 | 4 | 0 | 0 | +2.08 [-10.42, +14.58] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by -1.98 [-15.65, +11.84] points.

### mg4_valor_acl_v2 minus mg4_cvc_acl_v4

| Endpoint | Metric | N | Groups | Reference % | Current % | Change in points and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 395 | 395 | 59.88 | 58.73 | -1.15 [-5.87, +3.22] |
| Derm7pt | mal_sens | 395 | 395 | 57.43 | 61.39 | +3.96 [-2.97, +10.89] |
| Derm7pt | acc | 395 | 395 | 70.13 | 69.62 | -0.51 [-3.29, +2.28] |
| Derm7pt | macro_f1 | 395 | 395 | 57.24 | 54.99 | -2.25 [-7.63, +2.95] |
| Derm7pt_findings | pos_f1 | 2765 | 395 | 52.39 | 50.54 | -1.84 [-4.35, +0.66] |
| Derm7pt_findings | neg_spec | 2765 | 395 | 92.64 | 93.76 | +1.11 [+0.24, +2.02] |
| SkinCon | pos_f1 | 31008 | 644 | 49.82 | 59.68 | +9.86 [+9.10, +10.62] |
| SkinCon | neg_spec | 31008 | 644 | 89.24 | 93.30 | +4.07 [+3.82, +4.31] |
| SkinCon_seen | pos_f1 | 24548 | 644 | 60.23 | 62.68 | +2.45 [+1.87, +3.03] |
| SkinCon_seen | neg_spec | 24548 | 644 | 91.47 | 92.49 | +1.03 [+0.86, +1.19] |
| SkinCon_unseen | pos_f1 | 6460 | 644 | 10.61 | 27.00 | +16.40 [+12.73, +20.00] |
| SkinCon_unseen | neg_spec | 6460 | 644 | 81.17 | 96.23 | +15.06 [+14.10, +16.02] |
| DDI | acc | 656 | 656 | 68.60 | 71.04 | +2.44 [-0.61, +5.34] |
| DDI | bacc | 656 | 656 | 64.19 | 66.40 | +2.22 [-1.20, +5.63] |
| DDI | mal_sens | 656 | 656 | 54.97 | 56.73 | +1.75 [-4.19, +7.74] |
| DDI-V-VI | acc | 207 | 207 | 67.15 | 69.08 | +1.93 [-3.86, +7.73] |
| DDI-V-VI | bacc | 207 | 207 | 55.35 | 58.79 | +3.44 [-2.93, +9.87] |
| DDI-V-VI | mal_sens | 207 | 207 | 33.33 | 39.58 | +6.25 [-4.26, +17.31] |
| Fitzpatrick17k | acc | 3000 | 3000 | 76.53 | 74.73 | -1.80 [-3.00, -0.60] |
| Fitzpatrick17k | bacc | 3000 | 3000 | 76.53 | 74.73 | -1.80 [-3.01, -0.60] |
| Fitzpatrick17k | mal_sens | 3000 | 3000 | 65.20 | 61.27 | -3.93 [-5.80, -2.07] |
| MedThinkVQA | acc | 720 | 720 | 44.44 | 44.03 | -0.42 [-2.64, +1.81] |
| IU-Xray | pos_f1 | 607 | 338 | 83.33 | 85.42 | +2.08 [+0.00, +5.76] |
| IU-Xray | neg_spec | 607 | 338 | 99.10 | 99.28 | +0.18 [+0.00, +0.55] |
| Free diagnosis | joint with positive | 395 | 395 | 14.43 | 8.86 | -5.57 [-8.86, -2.28] |
| Free diagnosis | joint all absent | 395 | 395 | 11.39 | 1.01 | -10.38 [-13.67, -7.34] |
| Free diagnosis | joint absent despite positive | 395 | 395 | 3.29 | 0.00 | -3.29 [-5.06, -1.77] |
| Free diagnosis | joint | 395 | 395 | 25.82 | 9.87 | -15.95 [-20.51, -11.65] |
| Free diagnosis | true present | 395 | 395 | 21.46 | 52.93 | +31.47 [+27.97, +34.95] |
| Free diagnosis | false present | 395 | 395 | 2.95 | 26.57 | +23.62 [+22.16, +25.00] |
| Free diagnosis | supported | 395 | 395 | 32.26 | 22.10 | -10.16 [-11.54, -8.75] |

| DDI stratum | Malignant | TP before | TP now | Gained | Lost | Recovered FN | New FN | Invalid before | Invalid now | Sensitivity change and 95% interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| all | 171 | 94 | 97 | 15 | 12 | 15 | 12 | 0 | 0 | +1.75 [-4.09, +8.19] |
| I-II | 49 | 27 | 26 | 2 | 3 | 2 | 3 | 0 | 0 | -2.04 [-10.26, +6.12] |
| III-IV | 74 | 51 | 52 | 8 | 7 | 8 | 7 | 0 | 0 | +1.35 [-9.46, +12.16] |
| I-IV | 123 | 78 | 78 | 10 | 10 | 10 | 10 | 0 | 0 | +0.00 [-7.32, +7.32] |
| V-VI | 48 | 16 | 19 | 5 | 2 | 5 | 2 | 0 | 0 | +6.25 [-4.17, +16.67] |

The sensitivity difference between V–VI and the disjoint I–IV group changed by +6.25 [-6.15, +19.21] points.

All 39,151 question IDs and prompt hashes matched within the backbone. Every invalid primary response remains a failure. The paired 10,000-replicate percentile intervals use seed 2027 and the same units as TASK-004. Derm7pt diagnosis and free traces resample cases within diagnostic classes. The checklist clusters criteria by case. SkinCon groups by image content, Fitzpatrick17k by the recorded group and IU-Xray by study. The detailed DDI analysis holds tone and class counts fixed. The primary DDI intervals resample the original cases. Descriptive intervals do not adjust for multiple comparisons or training seeds. Archive digest ee067766ad83d2e7c437eddc1ad0220950ea610f1b15d871c79380dd3913f96d.
