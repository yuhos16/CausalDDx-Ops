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
