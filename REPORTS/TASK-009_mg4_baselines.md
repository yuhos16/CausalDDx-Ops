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
