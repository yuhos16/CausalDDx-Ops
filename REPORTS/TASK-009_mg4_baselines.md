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

## Compare Occlusion and VALOR with paired resampling across families · 2026-12-18T10:12:24Z

On MedGemma, Occlusion had lower negative specificity in 3/4 primary comparisons with Outcome and v4 across the Derm7pt checklist and SkinCon. The paired 95% interval was entirely negative in 2/4 and entirely positive in 1/4. On Qwen the corresponding counts were 4/4, 4/4 and 0/4. In 2/4 comparisons the intervals were entirely below zero for both families.

### Does the specificity effect transfer?

Each entry gives the change in negative specificity in percentage points with a paired percentile interval. Columns for each family subtract the named reference from Occlusion. Interaction is the MedGemma change minus the Qwen change, computed on the same bootstrap draws. A positive interaction means the specificity difference was more positive on MedGemma. The four rows share model runs and evaluation cases. Treat their counts as descriptive. These policy comparisons alone cannot establish the proposed step-level V-PMI mechanism. See the [direct step benchmark](TASK-009_prop1_verifier_auc.md) for that independent check.

| Panel | Reference | Qwen | MedGemma | Interaction |
| --- | --- | ---: | ---: | ---: |
| Derm7pt | outcome | -7.12 [-8.45, -5.83] | -0.15 [-1.40, +1.06] | +6.97 [+5.18, +8.75] |
| Derm7pt | v4 | -11.33 [-12.91, -9.79] | -1.60 [-2.73, -0.53] | +9.73 [+7.88, +11.60] |
| SkinCon | outcome | -2.34 [-2.53, -2.15] | -0.65 [-0.94, -0.39] | +1.69 [+1.36, +1.99] |
| SkinCon | v4 | -2.28 [-2.47, -2.09] | +3.67 [+3.31, +4.00] | +5.94 [+5.55, +6.31] |

### First answers and parsing failures

Every recorded diagnosis-independent finding question has one structured decision. TP and TN require a correct, parsed answer. FP and FN here count explicit wrong polarities. Invalid positives and negatives are recorded separately. Invalid responses reduce the corresponding metric, including invalid negatives in the Pos F1 denominator under the common protocol. No answer was replaced by a retry. Scores are in percent. The v4 policies are the common CVC references. Qwen v6 appears separately. MedGemma v6 was ineligible for training.

| Panel | Family | Method | Clusters | Negatives | TN | FP | Invalid negative | Positives | TP | FN | Invalid positive | Neg. Spec. | Pos F1 |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | q9 | sft | 395 | 2066 | 2015 | 51 | 0 | 699 | 236 | 463 | 0 | 97.53 | 47.87 |
| Derm7pt | q9 | outcome | 395 | 2066 | 1843 | 223 | 0 | 699 | 414 | 285 | 0 | 89.21 | 61.98 |
| Derm7pt | q9 | occlusion | 395 | 2066 | 1696 | 370 | 0 | 699 | 514 | 185 | 0 | 82.09 | 64.94 |
| Derm7pt | q9 | valor | 395 | 2066 | 1876 | 190 | 0 | 699 | 407 | 292 | 0 | 90.80 | 62.81 |
| Derm7pt | q9 | v4 | 395 | 2066 | 1930 | 136 | 0 | 699 | 339 | 360 | 0 | 93.42 | 57.75 |
| Derm7pt | q9 | v6 | 395 | 2066 | 1883 | 183 | 0 | 699 | 368 | 331 | 0 | 91.14 | 58.88 |
| Derm7pt | mg4 | sft | 395 | 2066 | 1933 | 133 | 0 | 699 | 267 | 432 | 0 | 93.56 | 48.59 |
| Derm7pt | mg4 | outcome | 395 | 2066 | 1884 | 182 | 0 | 699 | 328 | 371 | 0 | 91.19 | 54.26 |
| Derm7pt | mg4 | occlusion | 395 | 2066 | 1881 | 136 | 49 | 699 | 279 | 400 | 20 | 91.05 | 47.98 |
| Derm7pt | mg4 | valor | 395 | 2066 | 1937 | 129 | 0 | 699 | 280 | 419 | 0 | 93.76 | 50.54 |
| Derm7pt | mg4 | v4 | 395 | 2066 | 1914 | 152 | 0 | 699 | 302 | 397 | 0 | 92.64 | 52.39 |
| SkinCon | q9 | sft | 644 | 29002 | 27385 | 1617 | 0 | 2006 | 1639 | 367 | 0 | 94.42 | 62.30 |
| SkinCon | q9 | outcome | 644 | 29002 | 27383 | 1619 | 0 | 2006 | 1661 | 345 | 0 | 94.42 | 62.85 |
| SkinCon | q9 | occlusion | 644 | 29002 | 26705 | 2297 | 0 | 2006 | 1751 | 255 | 0 | 92.08 | 57.85 |
| SkinCon | q9 | valor | 644 | 29002 | 27385 | 1617 | 0 | 2006 | 1662 | 344 | 0 | 94.42 | 62.89 |
| SkinCon | q9 | v4 | 644 | 29002 | 27366 | 1636 | 0 | 2006 | 1669 | 337 | 0 | 94.36 | 62.85 |
| SkinCon | q9 | v6 | 644 | 29002 | 27404 | 1598 | 0 | 2006 | 1648 | 358 | 0 | 94.49 | 62.76 |
| SkinCon | mg4 | sft | 644 | 29002 | 26782 | 2220 | 0 | 2006 | 1668 | 338 | 0 | 92.35 | 56.60 |
| SkinCon | mg4 | outcome | 644 | 29002 | 27132 | 1870 | 0 | 2006 | 1660 | 346 | 0 | 93.55 | 59.97 |
| SkinCon | mg4 | occlusion | 644 | 29002 | 26943 | 1863 | 196 | 2006 | 1625 | 360 | 21 | 92.90 | 57.12 |
| SkinCon | mg4 | valor | 644 | 29002 | 27060 | 1942 | 0 | 2006 | 1679 | 327 | 0 | 93.30 | 59.68 |
| SkinCon | mg4 | v4 | 644 | 29002 | 25880 | 3122 | 0 | 2006 | 1701 | 305 | 0 | 89.24 | 49.82 |
| SkinCon seen | q9 | sft | 644 | 22715 | 21220 | 1495 | 0 | 1833 | 1585 | 248 | 0 | 93.42 | 64.52 |
| SkinCon seen | q9 | outcome | 644 | 22715 | 21257 | 1458 | 0 | 1833 | 1606 | 227 | 0 | 93.58 | 65.59 |
| SkinCon seen | q9 | occlusion | 644 | 22715 | 20723 | 1992 | 0 | 1833 | 1672 | 161 | 0 | 91.23 | 60.83 |
| SkinCon seen | q9 | valor | 644 | 22715 | 21249 | 1466 | 0 | 1833 | 1605 | 228 | 0 | 93.55 | 65.46 |
| SkinCon seen | q9 | v4 | 644 | 22715 | 21242 | 1473 | 0 | 1833 | 1612 | 221 | 0 | 93.52 | 65.56 |
| SkinCon seen | q9 | v6 | 644 | 22715 | 21294 | 1421 | 0 | 1833 | 1591 | 242 | 0 | 93.74 | 65.68 |
| SkinCon seen | mg4 | sft | 644 | 22715 | 20845 | 1870 | 0 | 1833 | 1605 | 228 | 0 | 91.77 | 60.47 |
| SkinCon seen | mg4 | outcome | 644 | 22715 | 21056 | 1659 | 0 | 1833 | 1603 | 230 | 0 | 92.70 | 62.92 |
| SkinCon seen | mg4 | occlusion | 644 | 22715 | 20911 | 1643 | 161 | 1833 | 1569 | 247 | 17 | 92.06 | 60.28 |
| SkinCon seen | mg4 | valor | 644 | 22715 | 21010 | 1705 | 0 | 1833 | 1615 | 218 | 0 | 92.49 | 62.68 |
| SkinCon seen | mg4 | v4 | 644 | 22715 | 20777 | 1938 | 0 | 1833 | 1625 | 208 | 0 | 91.47 | 60.23 |
| SkinCon unseen | q9 | sft | 644 | 6287 | 6165 | 122 | 0 | 173 | 54 | 119 | 0 | 98.06 | 30.95 |
| SkinCon unseen | q9 | outcome | 644 | 6287 | 6126 | 161 | 0 | 173 | 55 | 118 | 0 | 97.44 | 28.28 |
| SkinCon unseen | q9 | occlusion | 644 | 6287 | 5982 | 305 | 0 | 173 | 79 | 94 | 0 | 95.15 | 28.37 |
| SkinCon unseen | q9 | valor | 644 | 6287 | 6136 | 151 | 0 | 173 | 57 | 116 | 0 | 97.60 | 29.92 |
| SkinCon unseen | q9 | v4 | 644 | 6287 | 6124 | 163 | 0 | 173 | 57 | 116 | 0 | 97.41 | 29.01 |
| SkinCon unseen | q9 | v6 | 644 | 6287 | 6110 | 177 | 0 | 173 | 57 | 116 | 0 | 97.18 | 28.01 |
| SkinCon unseen | mg4 | sft | 644 | 6287 | 5937 | 350 | 0 | 173 | 63 | 110 | 0 | 94.43 | 21.50 |
| SkinCon unseen | mg4 | outcome | 644 | 6287 | 6076 | 211 | 0 | 173 | 57 | 116 | 0 | 96.64 | 25.85 |
| SkinCon unseen | mg4 | occlusion | 644 | 6287 | 6032 | 220 | 35 | 173 | 56 | 113 | 4 | 95.94 | 23.14 |
| SkinCon unseen | mg4 | valor | 644 | 6287 | 6050 | 237 | 0 | 173 | 64 | 109 | 0 | 96.23 | 27.00 |
| SkinCon unseen | mg4 | v4 | 644 | 6287 | 5103 | 1184 | 0 | 173 | 76 | 97 | 0 | 81.17 | 10.61 |

### Matched gains, losses and effects

Effects are control minus reference, in percentage points. Gains and losses count negative questions moving to and from a correct first answer. The last two columns show changes in the number of explicit false positives and invalid negative responses. Their sum equals losses minus gains.

| Panel | Family | Control | Reference | Neg. Spec. | Pos F1 | Gains | Losses | FP change | Invalid change |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | q9 | occlusion | sft | -15.44 [-17.40, -13.58] | +17.07 [+12.44, +21.90] | 0 | 319 | 319 | 0 |
| Derm7pt | q9 | occlusion | outcome | -7.12 [-8.45, -5.83] | +2.96 [+0.68, +5.35] | 7 | 154 | 147 | 0 |
| Derm7pt | q9 | occlusion | v4 | -11.33 [-12.91, -9.79] | +7.19 [+4.00, +10.60] | 0 | 234 | 234 | 0 |
| Derm7pt | q9 | occlusion | v6 | -9.05 [-10.53, -7.58] | +6.06 [+3.06, +9.23] | 10 | 197 | 187 | 0 |
| Derm7pt | mg4 | occlusion | sft | -2.52 [-3.76, -1.33] | -0.61 [-3.20, +2.01] | 26 | 78 | 3 | 49 |
| Derm7pt | mg4 | occlusion | outcome | -0.15 [-1.40, +1.06] | -6.28 [-8.97, -3.71] | 64 | 67 | -46 | 49 |
| Derm7pt | mg4 | occlusion | v4 | -1.60 [-2.73, -0.53] | -4.41 [-6.80, -2.05] | 36 | 69 | -16 | 49 |
| Derm7pt | q9 | valor | sft | -6.73 [-8.02, -5.53] | +14.94 [+10.96, +19.09] | 1 | 140 | 139 | 0 |
| Derm7pt | q9 | valor | outcome | +1.60 [+0.82, +2.37] | +0.83 [-0.92, +2.50] | 53 | 20 | -33 | 0 |
| Derm7pt | q9 | valor | v4 | -2.61 [-3.55, -1.70] | +5.06 [+2.80, +7.50] | 15 | 69 | 54 | 0 |
| Derm7pt | q9 | valor | v6 | -0.34 [-1.36, +0.69] | +3.93 [+1.42, +6.45] | 46 | 53 | 7 | 0 |
| Derm7pt | mg4 | valor | sft | +0.19 [-0.79, +1.17] | +1.95 [-0.86, +4.86] | 44 | 40 | -4 | 0 |
| Derm7pt | mg4 | valor | outcome | +2.57 [+1.74, +3.46] | -3.72 [-6.20, -1.37] | 65 | 12 | -53 | 0 |
| Derm7pt | mg4 | valor | v4 | +1.11 [+0.24, +2.02] | -1.84 [-4.35, +0.66] | 50 | 27 | -23 | 0 |
| SkinCon | q9 | occlusion | sft | -2.34 [-2.56, -2.13] | -4.45 [-5.27, -3.62] | 24 | 704 | 680 | 0 |
| SkinCon | q9 | occlusion | outcome | -2.34 [-2.53, -2.15] | -5.00 [-5.76, -4.25] | 12 | 690 | 678 | 0 |
| SkinCon | q9 | occlusion | v4 | -2.28 [-2.47, -2.09] | -5.00 [-5.77, -4.27] | 17 | 678 | 661 | 0 |
| SkinCon | q9 | occlusion | v6 | -2.41 [-2.60, -2.23] | -4.91 [-5.74, -4.10] | 23 | 722 | 699 | 0 |
| SkinCon | mg4 | occlusion | sft | +0.56 [+0.24, +0.83] | +0.52 [-0.60, +1.54] | 545 | 384 | -357 | 196 |
| SkinCon | mg4 | occlusion | outcome | -0.65 [-0.94, -0.39] | -2.85 [-3.91, -1.89] | 214 | 403 | -7 | 196 |
| SkinCon | mg4 | occlusion | v4 | +3.67 [+3.31, +4.00] | +7.30 [+6.12, +8.40] | 1321 | 258 | -1259 | 196 |
| SkinCon | q9 | valor | sft | +0.00 [-0.15, +0.14] | +0.60 [-0.04, +1.23] | 211 | 211 | 0 | 0 |
| SkinCon | q9 | valor | outcome | +0.01 [-0.10, +0.12] | +0.05 [-0.43, +0.53] | 121 | 119 | -2 | 0 |
| SkinCon | q9 | valor | v4 | +0.07 [-0.04, +0.18] | +0.04 [-0.46, +0.56] | 147 | 128 | -19 | 0 |
| SkinCon | q9 | valor | v6 | -0.07 [-0.18, +0.04] | +0.14 [-0.40, +0.66] | 123 | 142 | 19 | 0 |
| SkinCon | mg4 | valor | sft | +0.96 [+0.77, +1.14] | +3.08 [+2.39, +3.75] | 516 | 238 | -278 | 0 |
| SkinCon | mg4 | valor | outcome | -0.25 [-0.38, -0.11] | -0.29 [-0.83, +0.25] | 145 | 217 | 72 | 0 |
| SkinCon | mg4 | valor | v4 | +4.07 [+3.82, +4.31] | +9.86 [+9.10, +10.62] | 1264 | 84 | -1180 | 0 |
| SkinCon seen | q9 | occlusion | sft | -2.19 [-2.41, -1.97] | -3.69 [-4.46, -2.91] | 24 | 521 | 497 | 0 |
| SkinCon seen | q9 | occlusion | outcome | -2.35 [-2.56, -2.15] | -4.76 [-5.47, -4.04] | 12 | 546 | 534 | 0 |
| SkinCon seen | q9 | occlusion | v4 | -2.28 [-2.49, -2.08] | -4.72 [-5.46, -4.01] | 17 | 536 | 519 | 0 |
| SkinCon seen | q9 | occlusion | v6 | -2.51 [-2.73, -2.31] | -4.84 [-5.66, -4.05] | 22 | 593 | 571 | 0 |
| SkinCon seen | mg4 | occlusion | sft | +0.29 [-0.03, +0.57] | -0.20 [-1.24, +0.75] | 367 | 301 | -227 | 161 |
| SkinCon seen | mg4 | occlusion | outcome | -0.64 [-0.94, -0.37] | -2.65 [-3.67, -1.75] | 171 | 316 | -16 | 161 |
| SkinCon seen | mg4 | occlusion | v4 | +0.59 [+0.28, +0.86] | +0.05 [-0.92, +0.95] | 352 | 218 | -295 | 161 |
| SkinCon seen | q9 | valor | sft | +0.13 [-0.04, +0.30] | +0.93 [+0.29, +1.58] | 202 | 173 | -29 | 0 |
| SkinCon seen | q9 | valor | outcome | -0.04 [-0.16, +0.09] | -0.13 [-0.62, +0.34] | 99 | 107 | 8 | 0 |
| SkinCon seen | q9 | valor | v4 | +0.03 [-0.10, +0.16] | -0.10 [-0.62, +0.42] | 122 | 115 | -7 | 0 |
| SkinCon seen | q9 | valor | v6 | -0.20 [-0.32, -0.07] | -0.22 [-0.75, +0.30] | 87 | 132 | 45 | 0 |
| SkinCon seen | mg4 | valor | sft | +0.73 [+0.53, +0.92] | +2.21 [+1.55, +2.85] | 351 | 186 | -165 | 0 |
| SkinCon seen | mg4 | valor | outcome | -0.20 [-0.35, -0.06] | -0.24 [-0.75, +0.28] | 114 | 160 | 46 | 0 |
| SkinCon seen | mg4 | valor | v4 | +1.03 [+0.86, +1.19] | +2.45 [+1.87, +3.03] | 308 | 75 | -233 | 0 |
| SkinCon unseen | q9 | occlusion | sft | -2.91 [-3.38, -2.47] | -2.58 [-6.56, +1.50] | 0 | 183 | 183 | 0 |
| SkinCon unseen | q9 | occlusion | outcome | -2.29 [-2.70, -1.91] | +0.09 [-3.75, +4.13] | 0 | 144 | 144 | 0 |
| SkinCon unseen | q9 | occlusion | v4 | -2.26 [-2.66, -1.88] | -0.64 [-4.23, +3.15] | 0 | 142 | 142 | 0 |
| SkinCon unseen | q9 | occlusion | v6 | -2.04 [-2.42, -1.67] | +0.36 [-3.12, +4.01] | 1 | 129 | 128 | 0 |
| SkinCon unseen | mg4 | occlusion | sft | +1.51 [+0.93, +2.09] | +1.64 [-1.79, +5.08] | 178 | 83 | -130 | 35 |
| SkinCon unseen | mg4 | occlusion | outcome | -0.70 [-1.16, -0.27] | -2.71 [-5.83, +0.19] | 43 | 87 | 9 | 35 |
| SkinCon unseen | mg4 | occlusion | v4 | +14.78 [+13.72, +15.83] | +12.53 [+8.74, +16.41] | 969 | 40 | -964 | 35 |
| SkinCon unseen | q9 | valor | sft | -0.46 [-0.69, -0.24] | -1.02 [-3.92, +1.98] | 9 | 38 | 29 | 0 |
| SkinCon unseen | q9 | valor | outcome | +0.16 [-0.03, +0.35] | +1.64 [-0.29, +3.62] | 22 | 12 | -10 | 0 |
| SkinCon unseen | q9 | valor | v4 | +0.19 [+0.00, +0.38] | +0.91 [-1.07, +2.86] | 25 | 13 | -12 | 0 |
| SkinCon unseen | q9 | valor | v6 | +0.41 [+0.21, +0.64] | +1.91 [-0.49, +4.26] | 36 | 10 | -26 | 0 |
| SkinCon unseen | mg4 | valor | sft | +1.80 [+1.34, +2.26] | +5.50 [+2.55, +8.44] | 165 | 52 | -113 | 0 |
| SkinCon unseen | mg4 | valor | outcome | -0.41 [-0.73, -0.10] | +1.15 [-1.27, +3.75] | 31 | 57 | 26 | 0 |
| SkinCon unseen | mg4 | valor | v4 | +15.06 [+14.10, +16.02] | +16.40 [+12.73, +20.00] | 956 | 9 | -947 | 0 |

### Family interactions

Within a panel the same 10,000 draws resample all 11 policies together. Seed 2027 is fixed. The random unit is the Derm7pt case or the SkinCon image content group. Effects use the control minus its reference. Interactions measure the difference between those effects. Intervals describe case sampling with one training seed and no adjustment for multiple comparisons.

| Panel | Control | Reference | Qwen Spec. | MedGemma Spec. | Spec. interaction | Qwen F1 | MedGemma F1 | F1 interaction |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | occlusion | sft | -15.44 [-17.40, -13.58] | -2.52 [-3.76, -1.33] | +12.92 [+10.88, +15.05] | +17.07 [+12.44, +21.90] | -0.61 [-3.20, +2.01] | -17.68 [-22.53, -12.98] |
| Derm7pt | occlusion | outcome | -7.12 [-8.45, -5.83] | -0.15 [-1.40, +1.06] | +6.97 [+5.18, +8.75] | +2.96 [+0.68, +5.35] | -6.28 [-8.97, -3.71] | -9.24 [-12.86, -5.75] |
| Derm7pt | occlusion | v4 | -11.33 [-12.91, -9.79] | -1.60 [-2.73, -0.53] | +9.73 [+7.88, +11.60] | +7.19 [+4.00, +10.60] | -4.41 [-6.80, -2.05] | -11.59 [-15.61, -7.78] |
| Derm7pt | valor | sft | -6.73 [-8.02, -5.53] | +0.19 [-0.79, +1.17] | +6.92 [+5.44, +8.51] | +14.94 [+10.96, +19.09] | +1.95 [-0.86, +4.86] | -12.99 [-17.20, -8.93] |
| Derm7pt | valor | outcome | +1.60 [+0.82, +2.37] | +2.57 [+1.74, +3.46] | +0.97 [-0.15, +2.12] | +0.83 [-0.92, +2.50] | -3.72 [-6.20, -1.37] | -4.55 [-7.44, -1.63] |
| Derm7pt | valor | v4 | -2.61 [-3.55, -1.70] | +1.11 [+0.24, +2.02] | +3.73 [+2.53, +4.96] | +5.06 [+2.80, +7.50] | -1.84 [-4.35, +0.66] | -6.90 [-10.00, -3.82] |
| SkinCon | occlusion | sft | -2.34 [-2.56, -2.13] | +0.56 [+0.24, +0.83] | +2.90 [+2.55, +3.22] | -4.45 [-5.27, -3.62] | +0.52 [-0.60, +1.54] | +4.97 [+3.59, +6.32] |
| SkinCon | occlusion | outcome | -2.34 [-2.53, -2.15] | -0.65 [-0.94, -0.39] | +1.69 [+1.36, +1.99] | -5.00 [-5.76, -4.25] | -2.85 [-3.91, -1.89] | +2.15 [+0.89, +3.36] |
| SkinCon | occlusion | v4 | -2.28 [-2.47, -2.09] | +3.67 [+3.31, +4.00] | +5.94 [+5.55, +6.31] | -5.00 [-5.77, -4.27] | +7.30 [+6.12, +8.40] | +12.31 [+10.89, +13.71] |
| SkinCon | valor | sft | +0.00 [-0.15, +0.14] | +0.96 [+0.77, +1.14] | +0.96 [+0.74, +1.17] | +0.60 [-0.04, +1.23] | +3.08 [+2.39, +3.75] | +2.48 [+1.58, +3.37] |
| SkinCon | valor | outcome | +0.01 [-0.10, +0.12] | -0.25 [-0.38, -0.11] | -0.26 [-0.42, -0.09] | +0.05 [-0.43, +0.53] | -0.29 [-0.83, +0.25] | -0.34 [-1.05, +0.38] |
| SkinCon | valor | v4 | +0.07 [-0.04, +0.18] | +4.07 [+3.82, +4.31] | +4.00 [+3.73, +4.27] | +0.04 [-0.46, +0.56] | +9.86 [+9.10, +10.62] | +9.82 [+8.90, +10.73] |
| SkinCon seen | occlusion | sft | -2.19 [-2.41, -1.97] | +0.29 [-0.03, +0.57] | +2.48 [+2.11, +2.82] | -3.69 [-4.46, -2.91] | -0.20 [-1.24, +0.75] | +3.49 [+2.22, +4.72] |
| SkinCon seen | occlusion | outcome | -2.35 [-2.56, -2.15] | -0.64 [-0.94, -0.37] | +1.71 [+1.35, +2.05] | -4.76 [-5.47, -4.04] | -2.65 [-3.67, -1.75] | +2.11 [+0.92, +3.26] |
| SkinCon seen | occlusion | v4 | -2.28 [-2.49, -2.08] | +0.59 [+0.28, +0.86] | +2.87 [+2.50, +3.23] | -4.72 [-5.46, -4.01] | +0.05 [-0.92, +0.95] | +4.77 [+3.55, +5.97] |
| SkinCon seen | valor | sft | +0.13 [-0.04, +0.30] | +0.73 [+0.53, +0.92] | +0.60 [+0.35, +0.84] | +0.93 [+0.29, +1.58] | +2.21 [+1.55, +2.85] | +1.27 [+0.39, +2.14] |
| SkinCon seen | valor | outcome | -0.04 [-0.16, +0.09] | -0.20 [-0.35, -0.06] | -0.17 [-0.35, +0.02] | -0.13 [-0.62, +0.34] | -0.24 [-0.75, +0.28] | -0.11 [-0.80, +0.61] |
| SkinCon seen | valor | v4 | +0.03 [-0.10, +0.16] | +1.03 [+0.86, +1.19] | +0.99 [+0.79, +1.21] | -0.10 [-0.62, +0.42] | +2.45 [+1.87, +3.03] | +2.55 [+1.78, +3.33] |
| SkinCon unseen | occlusion | sft | -2.91 [-3.38, -2.47] | +1.51 [+0.93, +2.09] | +4.42 [+3.72, +5.09] | -2.58 [-6.56, +1.50] | +1.64 [-1.79, +5.08] | +4.22 [-1.33, +9.68] |
| SkinCon unseen | occlusion | outcome | -2.29 [-2.70, -1.91] | -0.70 [-1.16, -0.27] | +1.59 [+1.01, +2.15] | +0.09 [-3.75, +4.13] | -2.71 [-5.83, +0.19] | -2.80 [-7.76, +1.94] |
| SkinCon unseen | occlusion | v4 | -2.26 [-2.66, -1.88] | +14.78 [+13.72, +15.83] | +17.04 [+15.93, +18.11] | -0.64 [-4.23, +3.15] | +12.53 [+8.74, +16.41] | +13.17 [+7.61, +18.69] |
| SkinCon unseen | valor | sft | -0.46 [-0.69, -0.24] | +1.80 [+1.34, +2.26] | +2.26 [+1.75, +2.76] | -1.02 [-3.92, +1.98] | +5.50 [+2.55, +8.44] | +6.53 [+2.57, +10.46] |
| SkinCon unseen | valor | outcome | +0.16 [-0.03, +0.35] | -0.41 [-0.73, -0.10] | -0.57 [-0.92, -0.22] | +1.64 [-0.29, +3.62] | +1.15 [-1.27, +3.75] | -0.49 [-3.54, +2.58] |
| SkinCon unseen | valor | v4 | +0.19 [+0.00, +0.38] | +15.06 [+14.10, +16.02] | +14.87 [+13.88, +15.84] | +0.91 [-1.07, +2.86] | +16.40 [+12.73, +20.00] | +15.48 [+11.53, +19.39] |

### Exclusion sensitivity

The full SkinCon panel has 48 questions per image, partitioned into 38 seen and 10 withheld names. The first report validation applied 48 to both subsets and stopped. A separate input-manifest count now checks the exact per-image widths on every full and restricted subset. The sealed scores and original denominators were unchanged. Keeping the official endpoints fixed, the pre-existing review exclusions retain 386, 342 or 393 Derm7pt cases and 602 SkinCon images. All criteria on a retained image remain together. Listed values cover negative specificity in percentage points. The local result file also contains Pos F1 and all paired transition counts.

| Panel | Control | Reference | Questions | Clusters | Qwen | MedGemma | Interaction |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt frozen train | occlusion | sft | 2702 | 386 | -15.18 [-17.11, -13.29] | -2.58 [-3.84, -1.36] | +12.60 [+10.55, +14.73] |
| Derm7pt frozen train | occlusion | outcome | 2702 | 386 | -7.04 [-8.37, -5.76] | -0.35 [-1.61, +0.88] | +6.70 [+5.00, +8.50] |
| Derm7pt frozen train | occlusion | v4 | 2702 | 386 | -11.16 [-12.75, -9.64] | -1.69 [-2.87, -0.56] | +9.47 [+7.66, +11.34] |
| Derm7pt frozen train | valor | sft | 2702 | 386 | -6.60 [-7.86, -5.39] | +0.40 [-0.59, +1.38] | +6.99 [+5.45, +8.60] |
| Derm7pt frozen train | valor | outcome | 2702 | 386 | +1.54 [+0.77, +2.36] | +2.63 [+1.79, +3.50] | +1.09 [-0.05, +2.22] |
| Derm7pt frozen train | valor | v4 | 2702 | 386 | -2.58 [-3.51, -1.68] | +1.29 [+0.44, +2.19] | +3.87 [+2.65, +5.11] |
| Derm7pt conservative | occlusion | sft | 2394 | 342 | -15.22 [-17.27, -13.20] | -2.75 [-4.19, -1.42] | +12.47 [+10.26, +14.73] |
| Derm7pt conservative | occlusion | outcome | 2394 | 342 | -7.30 [-8.81, -5.84] | -0.45 [-1.84, +0.90] | +6.85 [+4.94, +8.82] |
| Derm7pt conservative | occlusion | v4 | 2394 | 342 | -11.29 [-13.03, -9.65] | -1.80 [-3.08, -0.58] | +9.49 [+7.57, +11.45] |
| Derm7pt conservative | valor | sft | 2394 | 342 | -6.46 [-7.72, -5.26] | +0.51 [-0.52, +1.56] | +6.97 [+5.37, +8.65] |
| Derm7pt conservative | valor | outcome | 2394 | 342 | +1.46 [+0.63, +2.31] | +2.81 [+1.88, +3.80] | +1.35 [+0.16, +2.60] |
| Derm7pt conservative | valor | v4 | 2394 | 342 | -2.53 [-3.48, -1.62] | +1.46 [+0.55, +2.41] | +3.99 [+2.73, +5.30] |
| Derm7pt single view | occlusion | sft | 2751 | 393 | -15.52 [-17.49, -13.64] | -2.53 [-3.78, -1.34] | +12.99 [+10.93, +15.14] |
| Derm7pt single view | occlusion | outcome | 2751 | 393 | -7.15 [-8.49, -5.89] | -0.15 [-1.38, +1.07] | +7.01 [+5.27, +8.79] |
| Derm7pt single view | occlusion | v4 | 2751 | 393 | -11.39 [-12.99, -9.87] | -1.61 [-2.77, -0.52] | +9.78 [+7.92, +11.63] |
| Derm7pt single view | valor | sft | 2751 | 393 | -6.76 [-8.08, -5.52] | +0.19 [-0.82, +1.20] | +6.96 [+5.44, +8.57] |
| Derm7pt single view | valor | outcome | 2751 | 393 | +1.61 [+0.83, +2.40] | +2.58 [+1.76, +3.48] | +0.97 [-0.19, +2.12] |
| Derm7pt single view | valor | v4 | 2751 | 393 | -2.63 [-3.57, -1.72] | +1.12 [+0.25, +2.01] | +3.75 [+2.55, +4.99] |
| SkinCon restricted | occlusion | sft | 28896 | 600 | -2.35 [-2.57, -2.13] | +0.61 [+0.29, +0.89] | +2.96 [+2.60, +3.30] |
| SkinCon restricted | occlusion | outcome | 28896 | 600 | -2.32 [-2.51, -2.13] | -0.55 [-0.85, -0.29] | +1.77 [+1.42, +2.08] |
| SkinCon restricted | occlusion | v4 | 28896 | 600 | -2.23 [-2.42, -2.04] | +3.73 [+3.35, +4.07] | +5.96 [+5.54, +6.34] |
| SkinCon restricted | valor | sft | 28896 | 600 | -0.03 [-0.17, +0.12] | +0.95 [+0.76, +1.14] | +0.98 [+0.75, +1.20] |
| SkinCon restricted | valor | outcome | 28896 | 600 | +0.00 [-0.11, +0.11] | -0.21 [-0.35, -0.08] | -0.22 [-0.39, -0.05] |
| SkinCon restricted | valor | v4 | 28896 | 600 | +0.10 [-0.02, +0.21] | +4.07 [+3.81, +4.32] | +3.97 [+3.68, +4.25] |
| SkinCon restricted seen | occlusion | sft | 22876 | 600 | -2.19 [-2.42, -1.97] | +0.36 [+0.03, +0.64] | +2.55 [+2.17, +2.90] |
| SkinCon restricted seen | occlusion | outcome | 22876 | 600 | -2.33 [-2.54, -2.13] | -0.53 [-0.85, -0.26] | +1.80 [+1.42, +2.13] |
| SkinCon restricted seen | occlusion | v4 | 22876 | 600 | -2.23 [-2.44, -2.02] | +0.69 [+0.37, +0.97] | +2.92 [+2.54, +3.27] |
| SkinCon restricted seen | valor | sft | 22876 | 600 | +0.08 [-0.09, +0.26] | +0.72 [+0.51, +0.92] | +0.63 [+0.38, +0.88] |
| SkinCon restricted seen | valor | outcome | 22876 | 600 | -0.05 [-0.18, +0.08] | -0.17 [-0.32, -0.03] | -0.12 [-0.32, +0.07] |
| SkinCon restricted seen | valor | v4 | 22876 | 600 | +0.05 [-0.08, +0.19] | +1.05 [+0.88, +1.22] | +1.00 [+0.78, +1.21] |
| SkinCon restricted unseen | occlusion | sft | 6020 | 600 | -2.90 [-3.38, -2.44] | +1.53 [+0.94, +2.11] | +4.43 [+3.74, +5.13] |
| SkinCon restricted unseen | occlusion | outcome | 6020 | 600 | -2.27 [-2.69, -1.87] | -0.61 [-1.08, -0.15] | +1.65 [+1.06, +2.25] |
| SkinCon restricted unseen | occlusion | v4 | 6020 | 600 | -2.22 [-2.63, -1.83] | +14.70 [+13.61, +15.79] | +16.92 [+15.79, +18.04] |
| SkinCon restricted unseen | valor | sft | 6020 | 600 | -0.43 [-0.66, -0.20] | +1.79 [+1.31, +2.27] | +2.22 [+1.70, +2.74] |
| SkinCon restricted unseen | valor | outcome | 6020 | 600 | +0.20 [+0.02, +0.39] | -0.36 [-0.68, -0.03] | -0.56 [-0.92, -0.20] |
| SkinCon restricted unseen | valor | v4 | 6020 | 600 | +0.26 [+0.05, +0.46] | +14.96 [+13.95, +15.97] | +14.70 [+13.67, +15.73] |

Aggregate result SHA-256 03e4c24fd843779abf45a5e46242f387626c4453b161147e50e46b6b8b08e613. The MedGemma point differences, interval endpoints and transition counts match the separate paired replays exactly on all four full panels.
