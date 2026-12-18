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
