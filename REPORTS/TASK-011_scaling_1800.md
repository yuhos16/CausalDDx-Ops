# TASK-011 · Matched training budgets

## Fixed protocol · 2026-12-18T12:20:19Z

Use only Qwen3.5-9B and MedGemma-4B, training seed 2027, 32 prompts and eight responses per prompt. The 1,800-step budget comprises 57,600 training visits, 1.0222 times the number of training prompts. Stratified reuse gives 34,851 distinct prompts out of 56,351. All 21,500 unvisited prompts belong to the Derm1M disease stratum. This experiment measures a larger visit budget. It cannot establish complete corpus exposure or convergence.

The original plan is 4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be. The extended plan is daefd6639cd93afb1200011fa2b54aaabf8a29b30ab92f9923fe03ce9f1a2831. All 19,200 ordered IDs match their prior rank and slot for the first 600 steps in both caches. Reproduction file outputs/scaling/schedule.json has SHA-256 d61cb16d5d3f13900d32cd606852d9c304fbd0b00244aae67e5a90c26215f896. Each update uses 32 distinct cases. Unique cases can occur in multiple strata and must be counted by union.

| Step | Stratum | Pool | Visits | Distinct | Extra visits | Unvisited | Coverage % | Max visits | Cases |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 600 | diagnosis | 341 | 2400 | 341 | 2059 | 0 | 100.000 | 19 | 341 |
| 600 | checklist | 2387 | 2400 | 2349 | 51 | 38 | 98.408 | 2 | 341 |
| 600 | skin | 7872 | 3600 | 3600 | 0 | 4272 | 45.732 | 1 | 1784 |
| 600 | risk | 7093 | 3600 | 3600 | 0 | 3493 | 50.754 | 1 | 3600 |
| 600 | choice | 9117 | 3600 | 3600 | 0 | 5517 | 39.487 | 1 | 3600 |
| 600 | disease | 28700 | 2400 | 2400 | 0 | 26300 | 8.362 | 1 | 2400 |
| 600 | xray | 841 | 1200 | 841 | 359 | 0 | 100.000 | 2 | 469 |
| 600 | total | 56351 | 19200 | 16731 | 2469 | 39620 | 29.691 | 19 | 12194 |
| 1200 | diagnosis | 341 | 4800 | 341 | 4459 | 0 | 100.000 | 38 | 341 |
| 1200 | checklist | 2387 | 4800 | 2387 | 2413 | 0 | 100.000 | 3 | 341 |
| 1200 | skin | 7872 | 7200 | 7200 | 0 | 672 | 91.463 | 1 | 1968 |
| 1200 | risk | 7093 | 7200 | 7091 | 109 | 2 | 99.972 | 2 | 7091 |
| 1200 | choice | 9117 | 7200 | 7200 | 0 | 1917 | 78.973 | 1 | 7200 |
| 1200 | disease | 28700 | 4800 | 4800 | 0 | 23900 | 16.725 | 1 | 4800 |
| 1200 | xray | 841 | 2400 | 841 | 1559 | 0 | 100.000 | 3 | 469 |
| 1200 | total | 56351 | 38400 | 29860 | 8540 | 26491 | 52.989 | 38 | 21869 |
| 1800 | diagnosis | 341 | 7200 | 341 | 6859 | 0 | 100.000 | 56 | 341 |
| 1800 | checklist | 2387 | 7200 | 2387 | 4813 | 0 | 100.000 | 4 | 341 |
| 1800 | skin | 7872 | 10800 | 7872 | 2928 | 0 | 100.000 | 2 | 1968 |
| 1800 | risk | 7093 | 10800 | 7093 | 3707 | 0 | 100.000 | 2 | 7093 |
| 1800 | choice | 9117 | 10800 | 9117 | 1683 | 0 | 100.000 | 2 | 9117 |
| 1800 | disease | 28700 | 7200 | 7200 | 0 | 21500 | 25.087 | 1 | 7200 |
| 1800 | xray | 841 | 3600 | 841 | 2759 | 0 | 100.000 | 5 | 469 |
| 1800 | total | 56351 | 57600 | 34851 | 22749 | 21500 | 61.846 | 56 | 26188 |

| Updates | Ordered prompt digest |
| --- | ---: |
| 600 | 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5 |
| 1200 | 0910fa9bd49386f3ea3f4e72aace8856953adb5d77af46e71a8aefb321217699 |
| 1800 | e4f5d08bc53b0ecd7f79f5187286de839a1145736c393a8815a143e398ce8ad3 |

## Training and resumption

The four source adapters matched the BF16 rounding of all FP32 master partitions in the [independent partition replay](TASK-009_partition_replay.md). Its local record has SHA-256 947f3946e5c8f078675297e51be869d5418173cf2fc168b9f6b1c5f272ec5697. All original policies ended at 600 without a pending generation. Copy their complete 13-file checkpoints into independent source directories. Require matching model, FP32 masters, AdamW moments and clock, four RNG records and the original SFT reference. Keep learning rate 0.000005 and KL coefficient 0.02. Keep the two locked operators, both training-only calibrations, gating, answer flip, risk, duplicate penalty and token assignment unchanged. Validate under the screened development mask with 181 Derm7pt cases, 301 SkinCon cases and 91 IU-Xray cases. Initialize the new best pointer under that screen only. Never select the best pointer for clinical testing.

The first new draw for update 601 is generated from the verified step-600 adapter. The asynchronous sample for update 602 also uses that adapter. Every subsequent update uses its standard two-update lag. An uninterrupted 1,800-step run would have drawn the first of those samples from step 599. The same terminal transition applies to both arms on both backbones. This is a comparison of continued checkpoints. It does not reproduce a hypothetical uninterrupted run bit for bit.

| New run | Parent | Parent adapter SHA-256 | All files SHA-256 |
| --- | --- | ---: | ---: |
| q9_outcome_acl_1800 | q9_outcome_acl_v2 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | e2a972bcd46c07c45d00273b12a51c0f24ea8781dabcd45c0eaecf42e8029a0d |
| q9_cvc_acl_1800 | q9_cvc_acl_v4 | e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77 | a1405d0acf049934fdd5d0e4e70a6d5b67b5c9e0c80120332895e1af5e71028b |
| mg4_outcome_acl_1800 | mg4_outcome_acl_v2 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | f06d78acbb74cf3a7eed6e883b1bb41baeeadc550bfff5e983ac710d361f8a33 |
| mg4_cvc_acl_1800 | mg4_cvc_acl_v4 | 25b624cc2f29b9fc57da8cdf0e6150b2f877fa4164d4f28bebd520c319be43ad | 4db9c519ae35c3156d8f30d2df47a75266229ec632f18333bc69e76954220fc0 |

## Development selection before opening clinical outputs

Collect mandatory clinical trajectories at 1,200 and 1,800 updates for all four policies. No test result can change these budgets. The hypothesis study always includes step 600. For each backbone, add at most one later checkpoint if its CausalDDx development utility strictly improves on 600. Use the existing equal-weight mean of positive F1 and negative specificity on the direct Derm7pt checklist and SkinCon. Break ties in favor of the earlier budget. Compute every candidate on the same screened mask and choose the control at the identical budget. Seal this selection before any new clinical generation. All further fits use only the screened development cases. The original 697-case inventory contains 124 exclusions. Historical test panels have been examined in earlier studies and are not prospectively blind.

Before clinical generation we will describe how stable the locked budget choice is to sampling variation. We will draw 10,000 paired development resamples with seed 2027, independently within each of the two domains. All seven checklist answers for a lesion stay together. We will count exact ties for first place, wins after the registered tie rule and mean differences from 600 both on each draw and on cases omitted from it. The latter is a diagnostic of selection sensitivity within the original development set. No result can change the registered checkpoints.

Source fbe8e808cfca7acc58c8583b4b7e4616fee172b3. Tests passed {'derm7pt_acl_v1': 834, 'derm7pt_v1': 833, 'train_filtered_v1': 833, 'original': 833}. Initial ledger SHA-256 7e32c63a1b3150c7a423df18780c452f01020d2bc0dfd4b862dc2a9d5093c990. All previous 968 rows are preserved.

## Start q9_outcome_acl_1800 from the independent terminal copy · 2026-12-18T12:20:53Z

Registered the four-plus-four guard for q9_outcome_acl_1800. All 13 checkpoint files were copied without shared inodes and compared to q9_outcome_acl_v2. The optimizer partitions and RNG archives were checked separately. The guard limits the job to 70 hours. The first post-boundary checkpoint at 603 must verify live optimizer, RNG and reference replays before the continuation is credited. Seed receipt bef159c3d5555bd73034ed61708ba083d062fc330dac41e3c4daa4a070731208.

## q9_outcome_acl_1800 step=603 additional=768 responses · 2026-12-18T12:24:36Z

The new prefix matches the planned order through update 603. In the last 3 updates, mean training accuracy was 82.943%, valid generations 100.000% and step time 8.295 s. On screened development the direct checklist measured positive F1 65.000% and negative specificity 89.882%. SkinCon measured 87.857% and 88.344%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0008073. The checkpoint contains 17 files and 932,339,396 bytes, with 4 queue shards. Checkpoint digest 7ee4702c93654a8005e735182078b668c2e63ea83df494b2ebc8495fb2ffef99. Adapter 6bd72fac73cc8c662b70b17c8220219a7ffb30787cb2bafb1db861ca13e85313. Prompt order a86620b30a7fc8f05539e05cc2bbe5ae8f8678e82ad5e6eeebd8361196b7efe4. Local audit d76a30c416b6c31b96b36866fad44d68a53877472d4fb3ee2073af8581b0e566.

## Register paired changes in the training-budget gap before clinical generation · 2026-12-18T12:40:55Z

The fixed 600, 1,200 and 1,800 step evaluations allow us to ask whether longer training changes the gap between CausalDDx and Outcome-GRPO. For each backbone, estimate the change in each clinical endpoint from 600 to each later budget for CausalDDx and for Outcome-GRPO. Subtract the latter change from the former on identical cases. This is a contrast of the original endpoints. It cannot select a policy, alter any inference weight or add a leaderboard row.

For each dataset and backbone, use the same 10,000 bootstrap draws with seed 2027 across all six arms. Recompute each rate on every draw. Use the existing grouping rules, preserving the five diagnosis strata for Derm7pt and lesion groups for checklist questions. Keep all unparsed first answers. Both budgets and both models remain in scope regardless of prior results.

Report paired percentile 95% intervals for each within-arm change and difference in changes. As a multiplicity sensitivity analysis include Bonferroni intervals for the 16 primary contrasts. These cross four Derm7pt endpoints, two backbones and two later budgets. Other contrasts are descriptive. This registration predates the first extended clinical generation. The 600-step estimates were already known. The single seed cannot measure training variance.

| Dataset | Endpoints | Role |
| --- | --- | --- |
| Derm7pt | bacc, mal_sens | primary |
| Derm7pt_findings | pos_f1, neg_spec | primary |
| SkinCon | pos_f1, neg_spec | descriptive |
| SkinCon_unseen | pos_f1, neg_spec | descriptive |
| DDI | bacc, mal_sens | descriptive |
| DDI-V-VI | bacc, mal_sens | descriptive |
| Fitzpatrick17k | bacc, mal_sens | descriptive |
| MedThinkVQA | acc | descriptive |
| IU-Xray | pos_f1, neg_spec | descriptive |

Code 796600503686a72512e381d3990cca0bb0ea2bab. The active data configuration passed 894 tests. The other three passed 893 each and skipped one cohort-specific check. Full-size synthetic cases verified all 68 differences before clinical scoring. No new model or prediction is generated by this analysis.

## q9_outcome_acl_1800 step=800 additional=51200 responses · 2026-12-18T12:47:18Z

The new prefix matches the planned order through update 800. In the last 100 updates, mean training accuracy was 85.398%, valid generations 99.996% and step time 6.769 s. On screened development the direct checklist measured positive F1 64.662% and negative specificity 87.944%. SkinCon measured 88.172% and 88.957%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0008073. The checkpoint contains 17 files and 932,341,924 bytes, with 4 queue shards. Checkpoint digest 023c91f03c6e1078551d9702e3e39c15521df79d119e0c5549b4514ccfd0ad6b. Adapter 891ac52aef33d655b9ba65ebeb4359fe7eb7019c3612f12006bc7fc9e29d4c00. Prompt order 12b6f5b51c5fb109ad77820d85c09bb29f1114257d546cb79d8ed675fa881f47. Local audit 1a1cef3962892d536ac57b44bd071ec5d67f2d3a32e26b30f690455dd7b56aae.

## q9_outcome_acl_1800 step=1000 additional=102400 responses · 2026-12-18T13:10:32Z

The new prefix matches the planned order through update 1000. In the last 100 updates, mean training accuracy was 85.406%, valid generations 99.996% and step time 6.844 s. On screened development the direct checklist measured positive F1 66.082% and negative specificity 87.083%. SkinCon measured 88.809% and 90.184%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0008073. The checkpoint contains 17 files and 932,348,829 bytes, with 4 queue shards. Checkpoint digest 858409271418b91843013b23cfaaa4709dfe150f233e78fb27623ac882d17b32. Adapter 6f6934bafd554d6909ece2a186c01c273d47cc00ba60ec469e455a597da6d721. Prompt order 1b1fe1fd34a40fc54f3e3391dc36539f5f4b6f79439c9c0cc144eb5b4978ee94. Local audit 17c47d6db00b7f4b018c206f6752f0f87784264a9fa1904beb7e8be3607c34f8.

## q9_outcome_acl_1800 step=1200 additional=153600 responses · 2026-12-18T13:33:48Z

The new prefix matches the planned order through update 1200. In the last 100 updates, mean training accuracy was 85.590%, valid generations 100.000% and step time 6.787 s. On screened development the direct checklist measured positive F1 65.015% and negative specificity 89.451%. SkinCon measured 88.256% and 88.344%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0008073. The checkpoint contains 17 files and 932,359,108 bytes, with 4 queue shards. Checkpoint digest 2bb182d6365e2872e07bf09f7be12991a4eff75c3fdb2b3acf38343d1d6c70dc. Adapter a78e98280817a57a9ae740a2b7c6d534d9f54f8b313efe3f0d4697b807c99eab. Prompt order 0910fa9bd49386f3ea3f4e72aace8856953adb5d77af46e71a8aefb321217699. Local audit 780a765d1ce7206f85099ad0a28357f520098321c3f6aeff0c93fb5782c6e282.

## q9_outcome_acl_1800 step=1400 additional=204800 responses · 2026-12-18T13:56:57Z

The new prefix matches the planned order through update 1400. In the last 100 updates, mean training accuracy was 86.516%, valid generations 100.000% and step time 6.777 s. On screened development the direct checklist measured positive F1 61.812% and negative specificity 90.420%. SkinCon measured 88.889% and 89.571%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0008073. The checkpoint contains 17 files and 932,352,297 bytes, with 4 queue shards. Checkpoint digest b2ea547832fee756cba4236fcb9017af02a2b30a4ae2752d3ea6b44f13de7754. Adapter 0c7635b526c4cb90c4f9f462a240f84f70857f84900933628647ed47e8d340e5. Prompt order d132777257719faab12ecc1026b98770c80d6eefd2709489724f2da9279a0229. Local audit a0f7227f92d1e354599b2954aa992084e556c7acea033c3e647ce650c9b65796.

## q9_outcome_acl_1800 step=1600 additional=256000 responses · 2026-12-18T14:20:05Z

The new prefix matches the planned order through update 1600. In the last 100 updates, mean training accuracy was 87.609%, valid generations 99.996% and step time 6.833 s. On screened development the direct checklist measured positive F1 63.174% and negative specificity 88.590%. SkinCon measured 88.652% and 88.344%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0008073. The checkpoint contains 17 files and 932,360,059 bytes, with 4 queue shards. Checkpoint digest 4dac65d0ec64593109a97180ecd9ba6d9ae0cebc20daf3fbd3a37f979344db4d. Adapter b56ecd80fbe8f47eacbe17b76121d7b76535daf24c024083a72f0764180543ef. Prompt order 5edee329f872c10372fd2fb88ddc28563744297cddda432b2f0fc3a1de3ffc49. Local audit 31a7faf8710cefcd8986e8d61c43a9ae5791def49751a7cd17ec5a7bb4053b03.

## q9_outcome_acl_1800 step=1800 additional=307200 responses · 2026-12-18T14:43:26Z

The new prefix matches the planned order through update 1800. In the last 100 updates, mean training accuracy was 86.570%, valid generations 99.992% and step time 6.790 s. On screened development the direct checklist measured positive F1 63.507% and negative specificity 89.882%. SkinCon measured 88.809% and 90.184%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0008073. The checkpoint contains 13 files and 931,579,840 bytes, with 0 queue shards. Checkpoint digest e1c4441b2709fa8f79a19f56009c4cac1529bc969d2f96ede7dd725247d1c4bb. Adapter 6b8d770e8735276fb4b870e7ab000c1332a8fc335ac1d1d88b8eb8a4c86db6fb. Prompt order e4f5d08bc53b0ecd7f79f5187286de839a1145736c393a8815a143e398ce8ad3. Local audit 3538221912eaab5a3d82f9d91777bc837ccd08fbf325144bea63b7aeaf8bed97.

## Start q9_cvc_acl_1800 from the independent terminal copy · 2026-12-18T14:43:40Z

Registered the four-plus-four guard for q9_cvc_acl_1800. All 13 checkpoint files were copied without shared inodes and compared to q9_cvc_acl_v4. The optimizer partitions and RNG archives were checked separately. The guard limits the job to 70 hours. The first post-boundary checkpoint at 603 must verify live optimizer, RNG and reference replays before the continuation is credited. Seed receipt dcbc259f43a520df42be8ac077b1b328394173826f7b821a282fe25994b1942f.

## Reopen the entire training sequence for q9_outcome_acl_1800 · 2026-12-18T14:44:45Z

All 7 saved continuation checkpoints of q9_outcome_acl_1800 were reopened. The exact first 600 training records remain byte-identical to q9_outcome_acl_v2. An additional 307,200 responses generated 17,888,247 tokens, with 0 responses reaching the length cap. Verification repeated on the original parent and its separate copy. All 256 BF16 factors were reconstructed from the FP32 partitions at every checkpoint. The exported bits, AdamW moments and step clocks passed independent checks. Partition checker SHA-256 f523becd132240880372fb32b26881faa663eaaaea43594cd75e563d92637605. Training audit SHA-256 49a4c9e8b575a6c62c996fcd73e7ab5aadfb633a9fa04bc1e2b7a677fd9fd122.

| Updates | Files | Bytes | Queues | Adapter SHA-256 | Full checkpoint SHA-256 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 603 | 17 | 932339396 | 4 | 6bd72fac73cc8c662b70b17c8220219a7ffb30787cb2bafb1db861ca13e85313 | 7ee4702c93654a8005e735182078b668c2e63ea83df494b2ebc8495fb2ffef99 |
| 800 | 17 | 932341924 | 4 | 891ac52aef33d655b9ba65ebeb4359fe7eb7019c3612f12006bc7fc9e29d4c00 | 023c91f03c6e1078551d9702e3e39c15521df79d119e0c5549b4514ccfd0ad6b |
| 1000 | 17 | 932348829 | 4 | 6f6934bafd554d6909ece2a186c01c273d47cc00ba60ec469e455a597da6d721 | 858409271418b91843013b23cfaaa4709dfe150f233e78fb27623ac882d17b32 |
| 1200 | 17 | 932359108 | 4 | a78e98280817a57a9ae740a2b7c6d534d9f54f8b313efe3f0d4697b807c99eab | 2bb182d6365e2872e07bf09f7be12991a4eff75c3fdb2b3acf38343d1d6c70dc |
| 1400 | 17 | 932352297 | 4 | 0c7635b526c4cb90c4f9f462a240f84f70857f84900933628647ed47e8d340e5 | b2ea547832fee756cba4236fcb9017af02a2b30a4ae2752d3ea6b44f13de7754 |
| 1600 | 17 | 932360059 | 4 | b56ecd80fbe8f47eacbe17b76121d7b76535daf24c024083a72f0764180543ef | 4dac65d0ec64593109a97180ecd9ba6d9ae0cebc20daf3fbd3a37f979344db4d |
| 1800 | 13 | 931579840 | 0 | 6b8d770e8735276fb4b870e7ab000c1332a8fc335ac1d1d88b8eb8a4c86db6fb | e1c4441b2709fa8f79a19f56009c4cac1529bc969d2f96ede7dd725247d1c4bb |

## q9_cvc_acl_1800 step=603 additional=768 responses · 2026-12-18T14:47:38Z

The new prefix matches the planned order through update 603. In the last 3 updates, mean training accuracy was 82.552%, valid generations 100.000% and step time 12.527 s. On screened development the direct checklist measured positive F1 59.686% and negative specificity 93.111%. SkinCon measured 88.087% and 89.571%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0008273. The checkpoint contains 17 files and 932,388,556 bytes, with 4 queue shards. Checkpoint digest f86578978b54baed8514170c3b826555ae5cbbd3522cc8e69d85a608c70e1094. Adapter ad480667e61917401d1d05ff98f618b46d82308e315d6fde1049565563306c2b. Prompt order a86620b30a7fc8f05539e05cc2bbe5ae8f8678e82ad5e6eeebd8361196b7efe4. Local audit 9f74f1b70a5b2c378f58d8e2c2f844848e7ae80d94e0ac29a75b91b933060720.

The independent split verifier replay matched all ranks. Answer-flip eligibility reached 634 responses in the new segment. The causal training diagnostics are separate from first-answer evaluation.

## q9_cvc_acl_1800 step=800 additional=51200 responses · 2026-12-18T15:15:45Z

The new prefix matches the planned order through update 800. In the last 100 updates, mean training accuracy was 84.281%, valid generations 99.996% and step time 8.348 s. On screened development the direct checklist measured positive F1 59.619% and negative specificity 92.788%. SkinCon measured 87.943% and 87.730%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0008273. The checkpoint contains 17 files and 932,390,852 bytes, with 4 queue shards. Checkpoint digest c193a587d18409a1049b6769621acb81c5eea3019c14bcc6a0f25ca80434916c. Adapter ea48d37b7dcd1c82cd57ca91c77ae53b39d2ff78b2acc8a1edade1ce45d7851f. Prompt order 12b6f5b51c5fb109ad77820d85c09bb29f1114257d546cb79d8ed675fa881f47. Local audit 9cac4655ea0391721a912546d090236207ccdc278ff3682c02af17c0960c0e0c.

The independent split verifier replay matched all ranks. Answer-flip eligibility reached 43273 responses in the new segment. The causal training diagnostics are separate from first-answer evaluation.

## q9_cvc_acl_1800 step=1000 additional=102400 responses · 2026-12-18T15:44:27Z

The new prefix matches the planned order through update 1000. In the last 100 updates, mean training accuracy was 84.531%, valid generations 100.000% and step time 8.442 s. On screened development the direct checklist measured positive F1 58.467% and negative specificity 93.649%. SkinCon measured 87.365% and 88.957%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0008273. The checkpoint contains 17 files and 932,377,851 bytes, with 4 queue shards. Checkpoint digest c1404faa33880355bed20018d2cea7fecd4aad5faf448def0e5fdac53fb13715. Adapter ca4219d59b462d69ff2a70d807c24963444e4fc13c2b0b89d0c58aaa7babaeea. Prompt order 1b1fe1fd34a40fc54f3e3391dc36539f5f4b6f79439c9c0cc144eb5b4978ee94. Local audit 747de6f2392e96ae6d4c2639de073995274d0de709fd883e41c9615480b47c11.

The independent split verifier replay matched all ranks. Answer-flip eligibility reached 86659 responses in the new segment. The causal training diagnostics are separate from first-answer evaluation.

## q9_cvc_acl_1800 step=1200 additional=153600 responses · 2026-12-18T16:13:04Z

The new prefix matches the planned order through update 1200. In the last 100 updates, mean training accuracy was 84.621%, valid generations 100.000% and step time 8.437 s. On screened development the direct checklist measured positive F1 56.722% and negative specificity 94.510%. SkinCon measured 87.681% and 89.571%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0008273. The checkpoint contains 17 files and 932,390,422 bytes, with 4 queue shards. Checkpoint digest 439dab59e96c6b64ad2a646081129f8ae1daefe20be2338657cfed15432b8154. Adapter af09f512a31ea49b8d3691b128f790496679220367ff73d1891b3f8059c5baaa. Prompt order 0910fa9bd49386f3ea3f4e72aace8856953adb5d77af46e71a8aefb321217699. Local audit 0758ccc575c6d87dae28b1648e43516ac0b3efd2e73370df6b20c6910f260293.

The independent split verifier replay matched all ranks. Answer-flip eligibility reached 129891 responses in the new segment. The causal training diagnostics are separate from first-answer evaluation.

## q9_cvc_acl_1800 step=1400 additional=204800 responses · 2026-12-18T16:41:44Z

The new prefix matches the planned order through update 1400. In the last 100 updates, mean training accuracy was 85.336%, valid generations 99.996% and step time 8.441 s. On screened development the direct checklist measured positive F1 54.545% and negative specificity 95.048%. SkinCon measured 88.087% and 89.571%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0008273. The checkpoint contains 17 files and 932,394,500 bytes, with 4 queue shards. Checkpoint digest e577411ad801969f35ce20cb0045e012eafd348a4f86ee0ab711f5e44976aa60. Adapter 0290e9373d32e4e8df7b8309e782de86f950de596d33e904d41476118b536663. Prompt order d132777257719faab12ecc1026b98770c80d6eefd2709489724f2da9279a0229. Local audit 2ac1680803ed654a80f9fed07977903ae968b3abe74c596c869f4e02b622c425.

The independent split verifier replay matched all ranks. Answer-flip eligibility reached 173490 responses in the new segment. The causal training diagnostics are separate from first-answer evaluation.

## q9_cvc_acl_1800 step=1600 additional=256000 responses · 2026-12-18T17:09:57Z

The new prefix matches the planned order through update 1600. In the last 100 updates, mean training accuracy was 86.398%, valid generations 100.000% and step time 8.297 s. On screened development the direct checklist measured positive F1 56.562% and negative specificity 94.618%. SkinCon measured 88.889% and 89.571%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0008273. The checkpoint contains 17 files and 932,375,215 bytes, with 4 queue shards. Checkpoint digest 2582700937f6e6b0687f86c44143a28cfdc5f5faae34e7d65ec2c202df5794c4. Adapter 8ce5dc7f0bfee68d84a9530265d1b8b125547705ba2fe13c6cda4efb55d92b3e. Prompt order 5edee329f872c10372fd2fb88ddc28563744297cddda432b2f0fc3a1de3ffc49. Local audit ac25386d6a3d799312600cbda37ef7afaa8d926e49749b1f886bbab5abb5783c.

The independent split verifier replay matched all ranks. Answer-flip eligibility reached 217555 responses in the new segment. The causal training diagnostics are separate from first-answer evaluation.

## q9_cvc_acl_1800 step=1800 additional=307200 responses · 2026-12-18T17:37:50Z

The new prefix matches the planned order through update 1800. In the last 100 updates, mean training accuracy was 85.902%, valid generations 100.000% and step time 8.119 s. On screened development the direct checklist measured positive F1 55.678% and negative specificity 93.972%. SkinCon measured 88.172% and 88.957%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0008273. The checkpoint contains 13 files and 931,582,880 bytes, with 0 queue shards. Checkpoint digest 9f17ca962d912a35af375f81d4322816f641f7c74c0bf420b27a71d8a8bf81df. Adapter e9feca1dfe561659dde177263711a704bc148ef8f71504ebdb08406b7f9cbd82. Prompt order e4f5d08bc53b0ecd7f79f5187286de839a1145736c393a8815a143e398ce8ad3. Local audit e1269b15e938c29652a2821e57901cbba09290687f8c9d3a6f08fcfc0664ea7a.

The independent split verifier replay matched all ranks. Answer-flip eligibility reached 261639 responses in the new segment. The causal training diagnostics are separate from first-answer evaluation.

## Start mg4_outcome_acl_1800 from the independent terminal copy · 2026-12-18T17:38:04Z

Registered the four-plus-four guard for mg4_outcome_acl_1800. All 13 checkpoint files were copied without shared inodes and compared to mg4_outcome_acl_v2. The optimizer partitions and RNG archives were checked separately. The guard limits the job to 70 hours. The first post-boundary checkpoint at 603 must verify live optimizer, RNG and reference replays before the continuation is credited. Seed receipt b3524b5f2e55b9d518b84e069a04ed3f23dd8821eaa841d407cb3c6e4bae75f5.

## Reopen the entire training sequence for q9_cvc_acl_1800 · 2026-12-18T17:39:30Z

All 7 saved continuation checkpoints of q9_cvc_acl_1800 were reopened. The exact first 600 training records remain byte-identical to q9_cvc_acl_v4. An additional 307,200 responses generated 18,542,692 tokens, with 0 responses reaching the length cap. Verification repeated on the original parent and its separate copy. All 256 BF16 factors were reconstructed from the FP32 partitions at every checkpoint. The exported bits, AdamW moments and step clocks passed independent checks. Partition checker SHA-256 f523becd132240880372fb32b26881faa663eaaaea43594cd75e563d92637605. Training audit SHA-256 e3589bbeb3c78e40e73ff3060ded2bb87142c46df6ede8667720930dc6515432.

| Updates | Files | Bytes | Queues | Adapter SHA-256 | Full checkpoint SHA-256 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 603 | 17 | 932388556 | 4 | ad480667e61917401d1d05ff98f618b46d82308e315d6fde1049565563306c2b | f86578978b54baed8514170c3b826555ae5cbbd3522cc8e69d85a608c70e1094 |
| 800 | 17 | 932390852 | 4 | ea48d37b7dcd1c82cd57ca91c77ae53b39d2ff78b2acc8a1edade1ce45d7851f | c193a587d18409a1049b6769621acb81c5eea3019c14bcc6a0f25ca80434916c |
| 1000 | 17 | 932377851 | 4 | ca4219d59b462d69ff2a70d807c24963444e4fc13c2b0b89d0c58aaa7babaeea | c1404faa33880355bed20018d2cea7fecd4aad5faf448def0e5fdac53fb13715 |
| 1200 | 17 | 932390422 | 4 | af09f512a31ea49b8d3691b128f790496679220367ff73d1891b3f8059c5baaa | 439dab59e96c6b64ad2a646081129f8ae1daefe20be2338657cfed15432b8154 |
| 1400 | 17 | 932394500 | 4 | 0290e9373d32e4e8df7b8309e782de86f950de596d33e904d41476118b536663 | e577411ad801969f35ce20cb0045e012eafd348a4f86ee0ab711f5e44976aa60 |
| 1600 | 17 | 932375215 | 4 | 8ce5dc7f0bfee68d84a9530265d1b8b125547705ba2fe13c6cda4efb55d92b3e | 2582700937f6e6b0687f86c44143a28cfdc5f5faae34e7d65ec2c202df5794c4 |
| 1800 | 13 | 931582880 | 0 | e9feca1dfe561659dde177263711a704bc148ef8f71504ebdb08406b7f9cbd82 | 9f17ca962d912a35af375f81d4322816f641f7c74c0bf420b27a71d8a8bf81df |

All new claims were joined to training-only annotations and replayed for correct group and sign, gate, local credit and anti-repetition enforcement. No unknown evaluation labels were used in that replay.

| Through | Responses | Aligned claims | Repeats | Changed sign | Responses with repeats | Stream SHA-256 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1200 | 153600 | 248976 | 32 | 0 | 32 | 50777fa7b7c905905f594d980cb7bbb64675a076805a8988a6705a702fd933a0 |
| 1800 | 307200 | 493087 | 63 | 0 | 63 | c9d7d9bac1ac1439257f029ca939d34edb67fc2ee873419102830e5a6c509ca6 |

## mg4_outcome_acl_1800 step=603 additional=768 responses · 2026-12-18T17:41:52Z

The new prefix matches the planned order through update 603. In the last 3 updates, mean training accuracy was 81.510%, valid generations 100.000% and step time 7.198 s. On screened development the direct checklist measured positive F1 51.987% and negative specificity 88.267%. SkinCon measured 87.365% and 88.957%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0012102. The checkpoint contains 17 files and 2,297,609,024 bytes, with 4 queue shards. Checkpoint digest 8796a2778af56e96daedf7fc72377ee30f1b06754e9ac263ec24c0aeaea26db3. Adapter 55617eb1f099d3a6ec48d2053d52adbb63bd6623d9768e15b2e2c62ececc4a77. Prompt order a86620b30a7fc8f05539e05cc2bbe5ae8f8678e82ad5e6eeebd8361196b7efe4. Local audit d7f5ce0d6296b3ef0c326d8074fbe14e6a873169035f60019f6c110b701c5cab.

## mg4_outcome_acl_1800 step=800 additional=51200 responses · 2026-12-18T18:02:58Z

The new prefix matches the planned order through update 800. In the last 100 updates, mean training accuracy was 82.031%, valid generations 100.000% and step time 6.189 s. On screened development the direct checklist measured positive F1 43.393% and negative specificity 93.649%. SkinCon measured 86.861% and 89.571%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0012102. The checkpoint contains 17 files and 2,297,607,689 bytes, with 4 queue shards. Checkpoint digest 044fb037cdabbb46017f9d3f9cbe9a4e85ed46dc2d357626a94430e135c471b4. Adapter 918bc1dff10393e80ec144d131701cf9471d6b5df2aa5fcfb438d73c69a879b8. Prompt order 12b6f5b51c5fb109ad77820d85c09bb29f1114257d546cb79d8ed675fa881f47. Local audit e58f146f86e5f627050c23c9fc2ddd1a070422c845475e5bb467e4cb56231e16.

## mg4_outcome_acl_1800 step=1000 additional=102400 responses · 2026-12-18T18:24:26Z

The new prefix matches the planned order through update 1000. In the last 100 updates, mean training accuracy was 82.180%, valid generations 100.000% and step time 6.246 s. On screened development the direct checklist measured positive F1 36.717% and negative specificity 95.694%. SkinCon measured 88.971% and 92.025%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0012102. The checkpoint contains 17 files and 2,297,619,839 bytes, with 4 queue shards. Checkpoint digest 40500793be86edcbddf55790ca9b148fc91b334e9cf5d3a067f0e4b16ae801df. Adapter d3a4465d94bcf58f5ec2a646c729438e6edcbb959faabb50e636b211de4212d4. Prompt order 1b1fe1fd34a40fc54f3e3391dc36539f5f4b6f79439c9c0cc144eb5b4978ee94. Local audit de6f70818cd5fbfa9920a47f18298a8f0ece131c777d93976a23279fb5ddf561.

## mg4_outcome_acl_1800 step=1200 additional=153600 responses · 2026-12-18T18:45:45Z

The new prefix matches the planned order through update 1200. In the last 100 updates, mean training accuracy was 81.430%, valid generations 99.996% and step time 6.212 s. On screened development the direct checklist measured positive F1 50.704% and negative specificity 90.743%. SkinCon measured 88.235% and 91.411%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0012102. The checkpoint contains 17 files and 2,297,614,702 bytes, with 4 queue shards. Checkpoint digest 2b0db391112d0eac713ebd088d748e7b52c742c8079760c7c5ee1c74dc6a8ae6. Adapter 21ad349261c4f293b1ddc210077b9ec383729ef8efc5bbb8d129924fae5ca049. Prompt order 0910fa9bd49386f3ea3f4e72aace8856953adb5d77af46e71a8aefb321217699. Local audit 0e48428aff6f91d77624a8e3b552e01024f91076fb6ee98e187e3b3b1bc1ebee.

## mg4_outcome_acl_1800 step=1400 additional=204800 responses · 2026-12-18T19:07:26Z

The new prefix matches the planned order through update 1400. In the last 100 updates, mean training accuracy was 82.254%, valid generations 100.000% and step time 6.399 s. On screened development the direct checklist measured positive F1 51.254% and negative specificity 91.712%. SkinCon measured 87.500% and 90.798%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0012102. The checkpoint contains 17 files and 2,297,606,194 bytes, with 4 queue shards. Checkpoint digest 94bb5a682836770f16b4a034cc0e04ba9dc02be4c2d09697f510d8481bfc47a2. Adapter 8cbdc203459151c26b6e44b7a72f9a249478804652d647a203260ca0cd85f8b6. Prompt order d132777257719faab12ecc1026b98770c80d6eefd2709489724f2da9279a0229. Local audit ef141c748bda7fb5e25af1a8cc10a5fd995ca22b8a901de8cdb01915514d004e.

## mg4_outcome_acl_1800 step=1600 additional=256000 responses · 2026-12-18T19:28:43Z

The new prefix matches the planned order through update 1600. In the last 100 updates, mean training accuracy was 83.184%, valid generations 100.000% and step time 6.146 s. On screened development the direct checklist measured positive F1 46.067% and negative specificity 92.142%. SkinCon measured 88.727% and 90.798%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0012102. The checkpoint contains 17 files and 2,297,632,269 bytes, with 4 queue shards. Checkpoint digest dc4beb7140c331c45cb713bb12df55b67b9f64ac47f01a9afe15101111eddd9f. Adapter c2da894506d049e76d6a9aa4e504e0cf6ff7b6cc316e290789bac6f76d2e88a3. Prompt order 5edee329f872c10372fd2fb88ddc28563744297cddda432b2f0fc3a1de3ffc49. Local audit 84dc8eb229664f610055f66f32d65c590e802fae3817ec336793388e93212a77.

## mg4_outcome_acl_1800 step=1800 additional=307200 responses · 2026-12-18T19:50:10Z

The new prefix matches the planned order through update 1800. In the last 100 updates, mean training accuracy was 82.902%, valid generations 99.996% and step time 6.243 s. On screened development the direct checklist measured positive F1 51.049% and negative specificity 90.527%. SkinCon measured 89.130% and 90.798%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0012102. The checkpoint contains 13 files and 2,296,899,899 bytes, with 0 queue shards. Checkpoint digest 4b82f4d4a80f28447e5e3cf17e72a49c6eb5844bcfcdc2e8167fd3b9d607efbd. Adapter 401b99bb707ba13eb58408b1eae8e84fc5b9cdfa75b658d644ad6b71c72b1935. Prompt order e4f5d08bc53b0ecd7f79f5187286de839a1145736c393a8815a143e398ce8ad3. Local audit 30297e394eb73f8ac0c86fd6e65492058662eb27f6bd484b0b60463e80e7ed48.

## Start mg4_cvc_acl_1800 from the independent terminal copy · 2026-12-18T19:50:26Z

Registered the four-plus-four guard for mg4_cvc_acl_1800. All 13 checkpoint files were copied without shared inodes and compared to mg4_cvc_acl_v4. The optimizer partitions and RNG archives were checked separately. The guard limits the job to 70 hours. The first post-boundary checkpoint at 603 must verify live optimizer, RNG and reference replays before the continuation is credited. Seed receipt 6bb8256c272f54b922b6a8da2f32a3ae1d49e54acf192e87a81a3913bfb23b3f.

## Reopen the entire training sequence for mg4_outcome_acl_1800 · 2026-12-18T19:52:23Z

All 7 saved continuation checkpoints of mg4_outcome_acl_1800 were reopened. The exact first 600 training records remain byte-identical to mg4_outcome_acl_v2. An additional 307,200 responses generated 18,026,292 tokens, with 1 responses reaching the length cap. Verification repeated on the original parent and its separate copy. All 476 BF16 factors were reconstructed from the FP32 partitions at every checkpoint. The exported bits, AdamW moments and step clocks passed independent checks. Partition checker SHA-256 f523becd132240880372fb32b26881faa663eaaaea43594cd75e563d92637605. Training audit SHA-256 55027e3dd1d96a25a2c6bffbecd964ec48260cbb6de442b5532e0f57962919bf.

| Updates | Files | Bytes | Queues | Adapter SHA-256 | Full checkpoint SHA-256 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 603 | 17 | 2297609024 | 4 | 55617eb1f099d3a6ec48d2053d52adbb63bd6623d9768e15b2e2c62ececc4a77 | 8796a2778af56e96daedf7fc72377ee30f1b06754e9ac263ec24c0aeaea26db3 |
| 800 | 17 | 2297607689 | 4 | 918bc1dff10393e80ec144d131701cf9471d6b5df2aa5fcfb438d73c69a879b8 | 044fb037cdabbb46017f9d3f9cbe9a4e85ed46dc2d357626a94430e135c471b4 |
| 1000 | 17 | 2297619839 | 4 | d3a4465d94bcf58f5ec2a646c729438e6edcbb959faabb50e636b211de4212d4 | 40500793be86edcbddf55790ca9b148fc91b334e9cf5d3a067f0e4b16ae801df |
| 1200 | 17 | 2297614702 | 4 | 21ad349261c4f293b1ddc210077b9ec383729ef8efc5bbb8d129924fae5ca049 | 2b0db391112d0eac713ebd088d748e7b52c742c8079760c7c5ee1c74dc6a8ae6 |
| 1400 | 17 | 2297606194 | 4 | 8cbdc203459151c26b6e44b7a72f9a249478804652d647a203260ca0cd85f8b6 | 94bb5a682836770f16b4a034cc0e04ba9dc02be4c2d09697f510d8481bfc47a2 |
| 1600 | 17 | 2297632269 | 4 | c2da894506d049e76d6a9aa4e504e0cf6ff7b6cc316e290789bac6f76d2e88a3 | dc4beb7140c331c45cb713bb12df55b67b9f64ac47f01a9afe15101111eddd9f |
| 1800 | 13 | 2296899899 | 0 | 401b99bb707ba13eb58408b1eae8e84fc5b9cdfa75b658d644ad6b71c72b1935 | 4b82f4d4a80f28447e5e3cf17e72a49c6eb5844bcfcdc2e8167fd3b9d607efbd |

## mg4_cvc_acl_1800 step=603 additional=768 responses · 2026-12-18T19:54:21Z

The new prefix matches the planned order through update 603. In the last 3 updates, mean training accuracy was 81.250%, valid generations 100.000% and step time 11.020 s. On screened development the direct checklist measured positive F1 48.850% and negative specificity 90.420%. SkinCon measured 87.943% and 87.730%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0008914. The checkpoint contains 17 files and 2,297,666,804 bytes, with 4 queue shards. Checkpoint digest 07001148ac13b828de38cbdebf4184ba971885189526c334601a89151f830f59. Adapter beaae33784a8542ec5a218b35e96f7f3defd4a0966d710ad4596ca0e95d3632f. Prompt order a86620b30a7fc8f05539e05cc2bbe5ae8f8678e82ad5e6eeebd8361196b7efe4. Local audit e3d1588cb97fe97b7191bf3b5742c6d219a6834589231b031bb7b21922804e19.

The independent split verifier replay matched all ranks. Answer-flip eligibility reached 624 responses in the new segment. The causal training diagnostics are separate from first-answer evaluation.

## mg4_cvc_acl_1800 step=800 additional=51200 responses · 2026-12-18T20:23:29Z

The new prefix matches the planned order through update 800. In the last 100 updates, mean training accuracy was 80.938%, valid generations 100.000% and step time 8.713 s. On screened development the direct checklist measured positive F1 43.359% and negative specificity 93.219%. SkinCon measured 87.500% and 90.798%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0008914. The checkpoint contains 17 files and 2,297,693,365 bytes, with 4 queue shards. Checkpoint digest cd3f332f1775fa899ae1de97574449dd76e6cd611dd4645dbac93367f42c95a3. Adapter 1d1bcfb47892222cdda60b0b2171a18b9809f19ad04d3292fa91ab2c9d01f3f2. Prompt order 12b6f5b51c5fb109ad77820d85c09bb29f1114257d546cb79d8ed675fa881f47. Local audit 24f20e7add054efcd45e2e87014c1fb0ad252afcc39d476bd8017c00c7f1c664.

The independent split verifier replay matched all ranks. Answer-flip eligibility reached 41301 responses in the new segment. The causal training diagnostics are separate from first-answer evaluation.

## mg4_cvc_acl_1800 step=997 additional=101632 responses · 2026-12-18T20:52:34Z

The new prefix matches the planned order through update 997. In the last 100 updates, mean training accuracy was 80.785%, valid generations 100.000% and step time 8.503 s. On screened development the direct checklist measured positive F1 44.574% and negative specificity 93.219%. SkinCon measured 88.172% and 88.957%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0008914. The checkpoint contains 17 files and 2,297,662,710 bytes, with 4 queue shards. Checkpoint digest 08aecfbbfa8e3e60a6960a1d28424b369a69f60e909929c1a6054475b6c1cdbe. Adapter 5cc7ec54da3a40a1dfafe0b2fd2cace98dd5ba48dcf99dfa30c6c126779962a1. Prompt order 983196b126da319b1092388f9fcf0f492241b03a375741a811968ea2b89929b4. Local audit 20941aa30e84797e58924b36d341dab55d033b283950da13a14e652eec6a9f90.

The independent split verifier replay matched all ranks. Answer-flip eligibility reached 82096 responses in the new segment. The causal training diagnostics are separate from first-answer evaluation.

## mg4_cvc_acl_1800 step=1000 additional=102400 responses · 2026-12-18T20:53:41Z

The new prefix matches the planned order through update 1000. In the last 100 updates, mean training accuracy was 80.531%, valid generations 100.000% and step time 8.517 s. On screened development the direct checklist measured positive F1 43.529% and negative specificity 93.434%. SkinCon measured 88.172% and 88.957%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0008914. The checkpoint contains 17 files and 2,297,661,178 bytes, with 4 queue shards. Checkpoint digest ee1f86b489d0652bcbcfc502eef410c809770b449785c3200fc0162d2c10730b. Adapter 895729d9dbc8645ffa31593ecea958170c89131ceb964f9fa3890e9c049356c5. Prompt order 1b1fe1fd34a40fc54f3e3391dc36539f5f4b6f79439c9c0cc144eb5b4978ee94. Local audit 4ecaa2ec2fc0cd69c256767f3b9bfd7883afca49900d94f90d571c2073512e9b.

The independent split verifier replay matched all ranks. Answer-flip eligibility reached 82675 responses in the new segment. The causal training diagnostics are separate from first-answer evaluation.

## mg4_cvc_acl_1800 step=1200 additional=153600 responses · 2026-12-18T21:21:24Z

The new prefix matches the planned order through update 1200. In the last 100 updates, mean training accuracy was 80.730%, valid generations 99.996% and step time 8.155 s. On screened development the direct checklist measured positive F1 51.901% and negative specificity 88.159%. SkinCon measured 87.273% and 89.571%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0008914. The checkpoint contains 17 files and 2,297,687,950 bytes, with 4 queue shards. Checkpoint digest 6007b18056f07483cf67930a5b20fb4e544e9cfbac6d2db507855a2aa596c016. Adapter 74121b85dc24c6a77c33a7f315723d0a831c04eebc1fc05417bdb7393542a37e. Prompt order 0910fa9bd49386f3ea3f4e72aace8856953adb5d77af46e71a8aefb321217699. Local audit 4eddf71d94cabc15d1b74928328ea81fd95059101672824f6926adcc5515a6ab.

The independent split verifier replay matched all ranks. Answer-flip eligibility reached 124163 responses in the new segment. The causal training diagnostics are separate from first-answer evaluation.

## mg4_cvc_acl_1800 step=1400 additional=204800 responses · 2026-12-18T21:49:13Z

The new prefix matches the planned order through update 1400. In the last 100 updates, mean training accuracy was 81.180%, valid generations 100.000% and step time 8.082 s. On screened development the direct checklist measured positive F1 36.093% and negative specificity 94.833%. SkinCon measured 87.500% and 90.798%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0008914. The checkpoint contains 17 files and 2,297,684,054 bytes, with 4 queue shards. Checkpoint digest cfdfdb1ddb60d4f1adf13dd5bb7acbd8e096c78327c1d8566e83500b5554daf2. Adapter 88012f0d6a4c7a260748a5c1ca2aa8add53cd72581ab1bce61cd82507fa60037. Prompt order d132777257719faab12ecc1026b98770c80d6eefd2709489724f2da9279a0229. Local audit b2409ddea54cf3bd0431136906ede18b680ebfd074c483959929e215a195ff5e.

The independent split verifier replay matched all ranks. Answer-flip eligibility reached 165925 responses in the new segment. The causal training diagnostics are separate from first-answer evaluation.

## mg4_cvc_acl_1800 step=1600 additional=256000 responses · 2026-12-18T22:16:51Z

The new prefix matches the planned order through update 1600. In the last 100 updates, mean training accuracy was 81.973%, valid generations 99.996% and step time 7.958 s. On screened development the direct checklist measured positive F1 47.857% and negative specificity 90.527%. SkinCon measured 86.643% and 88.344%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0008914. The checkpoint contains 17 files and 2,297,662,191 bytes, with 4 queue shards. Checkpoint digest c4cc1c7573b399feec930885ec475d0e8e60629992120083b1f4362020bf20d5. Adapter 6438f128f895a024e251d49fc5433a1959ae42993020f637a4aeac6d206d2454. Prompt order 5edee329f872c10372fd2fb88ddc28563744297cddda432b2f0fc3a1de3ffc49. Local audit efc54b0adc030438e6b800d52502c358c561a784bbfef554395561d7d712ba25.

The independent split verifier replay matched all ranks. Answer-flip eligibility reached 207829 responses in the new segment. The causal training diagnostics are separate from first-answer evaluation.

## mg4_cvc_acl_1800 step=1800 additional=307200 responses · 2026-12-18T22:44:21Z

The new prefix matches the planned order through update 1800. In the last 100 updates, mean training accuracy was 82.457%, valid generations 100.000% and step time 8.051 s. On screened development the direct checklist measured positive F1 45.833% and negative specificity 92.573%. SkinCon measured 87.050% and 88.344%. Both were recomputed from the saved rank decisions.

Four restored AdamW clocks, FP32 master partitions, first and second moments and four RNG records matched exactly. All four ranks reran the full reference at update 601. The first post-boundary absolute reference discrepancy was 0.0000000. The rollout and policy log-probability gap was 0.0008914. The checkpoint contains 13 files and 2,296,902,892 bytes, with 0 queue shards. Checkpoint digest 2b8b8ec88a55ad367dc44bf5f715a96e793877ef4f5cd09ddec46bd920e35eff. Adapter 1ff39eabe98d0676cd8b30bf1c196853319400ee71e823e17c0e7c7116bb6ebd. Prompt order e4f5d08bc53b0ecd7f79f5187286de839a1145736c393a8815a143e398ce8ad3. Local audit 93d93a555b92901750c7e662b999649f5e2d087708592e5ef0d182e028ca6d71.

The independent split verifier replay matched all ranks. Answer-flip eligibility reached 250002 responses in the new segment. The causal training diagnostics are separate from first-answer evaluation.

## Reopen the entire training sequence for mg4_cvc_acl_1800 · 2026-12-18T22:47:14Z

All 8 saved continuation checkpoints of mg4_cvc_acl_1800 were reopened. The exact first 600 training records remain byte-identical to mg4_cvc_acl_v4. An additional 307,200 responses generated 19,352,736 tokens, with 0 responses reaching the length cap. Verification repeated on the original parent and its separate copy. All 476 BF16 factors were reconstructed from the FP32 partitions at every checkpoint. The exported bits, AdamW moments and step clocks passed independent checks. Partition checker SHA-256 f523becd132240880372fb32b26881faa663eaaaea43594cd75e563d92637605. Training audit SHA-256 0873a2a6e32cb9efe58bcb94ae9b9031ea5cdbc818f2acfa0611ba9ae268fedd.

| Updates | Files | Bytes | Queues | Adapter SHA-256 | Full checkpoint SHA-256 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 603 | 17 | 2297666804 | 4 | beaae33784a8542ec5a218b35e96f7f3defd4a0966d710ad4596ca0e95d3632f | 07001148ac13b828de38cbdebf4184ba971885189526c334601a89151f830f59 |
| 800 | 17 | 2297693365 | 4 | 1d1bcfb47892222cdda60b0b2171a18b9809f19ad04d3292fa91ab2c9d01f3f2 | cd3f332f1775fa899ae1de97574449dd76e6cd611dd4645dbac93367f42c95a3 |
| 997 | 17 | 2297662710 | 4 | 5cc7ec54da3a40a1dfafe0b2fd2cace98dd5ba48dcf99dfa30c6c126779962a1 | 08aecfbbfa8e3e60a6960a1d28424b369a69f60e909929c1a6054475b6c1cdbe |
| 1000 | 17 | 2297661178 | 4 | 895729d9dbc8645ffa31593ecea958170c89131ceb964f9fa3890e9c049356c5 | ee1f86b489d0652bcbcfc502eef410c809770b449785c3200fc0162d2c10730b |
| 1200 | 17 | 2297687950 | 4 | 74121b85dc24c6a77c33a7f315723d0a831c04eebc1fc05417bdb7393542a37e | 6007b18056f07483cf67930a5b20fb4e544e9cfbac6d2db507855a2aa596c016 |
| 1400 | 17 | 2297684054 | 4 | 88012f0d6a4c7a260748a5c1ca2aa8add53cd72581ab1bce61cd82507fa60037 | cfdfdb1ddb60d4f1adf13dd5bb7acbd8e096c78327c1d8566e83500b5554daf2 |
| 1600 | 17 | 2297662191 | 4 | 6438f128f895a024e251d49fc5433a1959ae42993020f637a4aeac6d206d2454 | c4cc1c7573b399feec930885ec475d0e8e60629992120083b1f4362020bf20d5 |
| 1800 | 13 | 2296902892 | 0 | 1ff39eabe98d0676cd8b30bf1c196853319400ee71e823e17c0e7c7116bb6ebd | 2b8b8ec88a55ad367dc44bf5f715a96e793877ef4f5cd09ddec46bd920e35eff |

All new claims were joined to training-only annotations and replayed for correct group and sign, gate, local credit and anti-repetition enforcement. No unknown evaluation labels were used in that replay.

| Through | Responses | Aligned claims | Repeats | Changed sign | Responses with repeats | Stream SHA-256 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1200 | 153600 | 267457 | 193 | 1 | 193 | d70c69c8c2539f616bef239f96ec1411b619b9fc4e5bf093060fc994b4fed888 |
| 1800 | 307200 | 523037 | 420 | 1 | 420 | 5e8c714e89b97dd1ad4afd08665ee13cc5077638bb55aa00958a13f8e739660a |

## Freeze the matched inference budgets before clinical evaluation · 2026-12-18T22:47:35Z

Locked the supplementary inference budgets before new clinical generation. Qwen3.5-9B uses [600]. MedGemma-4B uses [600, 1200]. The outcome-only control follows its paired method at the same budget. Selection record SHA-256 073020f9d1a6f923f71506fb399f10a708add8b3445b73b9cc8270ed90438527.

For every candidate we reopened the same 301 SkinCon questions and 1,267 checklist questions on 181 Derm7pt cases. Original budgets were rescored under the same mask used by the extensions. The criterion is the predeclared mean of four rates. IU-Xray is reserved for subsequent development calibration. Selection used no new clinical predictions. All eight extended seven-panel evaluations are still required.

| Family | Arm | Step | Derm F1+ | Derm spec. | SkinCon F1+ | SkinCon spec. | Selection mean | TTS | Adapter SHA-256 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | outcome | 600 | 65.2174 | 89.6663 | 88.1720 | 88.9571 | 83.0032 | True | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e |
| q9 | outcome | 1200 | 65.0155 | 89.4510 | 88.2562 | 88.3436 | 82.7666 | False | a78e98280817a57a9ae740a2b7c6d534d9f54f8b313efe3f0d4697b807c99eab |
| q9 | outcome | 1800 | 63.5071 | 89.8816 | 88.8087 | 90.1840 | 83.0954 | False | 6b8d770e8735276fb4b870e7ab000c1332a8fc335ac1d1d88b8eb8a4c86db6fb |
| q9 | cvc | 600 | 59.6859 | 93.1109 | 88.0866 | 89.5706 | 82.6135 | True | e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77 |
| q9 | cvc | 1200 | 56.7219 | 94.5102 | 87.6812 | 89.5706 | 82.1210 | False | af09f512a31ea49b8d3691b128f790496679220367ff73d1891b3f8059c5baaa |
| q9 | cvc | 1800 | 55.6777 | 93.9720 | 88.1720 | 88.9571 | 81.6947 | False | e9feca1dfe561659dde177263711a704bc148ef8f71504ebdb08406b7f9cbd82 |
| mg4 | outcome | 600 | 52.2314 | 88.2670 | 87.3646 | 88.9571 | 79.2050 | True | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 |
| mg4 | outcome | 1200 | 50.7042 | 90.7427 | 88.2353 | 91.4110 | 80.2733 | True | 21ad349261c4f293b1ddc210077b9ec383729ef8efc5bbb8d129924fae5ca049 |
| mg4 | outcome | 1800 | 51.0490 | 90.5274 | 89.1304 | 90.7975 | 80.3761 | False | 401b99bb707ba13eb58408b1eae8e84fc5b9cdfa75b658d644ad6b71c72b1935 |
| mg4 | cvc | 600 | 49.5637 | 89.9892 | 87.9433 | 87.7301 | 78.8066 | True | 25b624cc2f29b9fc57da8cdf0e6150b2f877fa4164d4f28bebd520c319be43ad |
| mg4 | cvc | 1200 | 51.9008 | 88.1593 | 87.2727 | 89.5706 | 79.2259 | True | 74121b85dc24c6a77c33a7f315723d0a831c04eebc1fc05417bdb7393542a37e |
| mg4 | cvc | 1800 | 45.8333 | 92.5727 | 87.0504 | 88.3436 | 78.4500 | False | 1ff39eabe98d0676cd8b30bf1c196853319400ee71e823e17c0e7c7116bb6ebd |

## Assess stability of the supplementary development budget · 2026-12-18T22:47:56Z

Across policies, 68.12% to 80.76% of the 10,000 paired development resamples recovered the original choice after applying its tie rule. Every production decision was already frozen. The full diagnostic SHA-256 is b84efb6ffcb12d9bd6a32020373a0967cc01bbfba718a9cb99a0d8a0f92dec87.

The resampling unit is the case. We drew the same number of cases as in each domain, with replacement, separately for Derm7pt and SkinCon. The seed is 2027. We paired the alternatives on identical cases and kept all checklist items together. There are 840 distinct image paths among all 573 admitted cases. Within five Derm7pt cases two view references share one path. No path occurs in more than one case. We retained the original view inputs. Path uniqueness alone cannot rule out near duplicates.

For each draw, we applied the fixed rule for the registered mean of positive F1 and specificity. Gains are relative to 600 updates, in percentage points. The in-draw column averages the gain of each resampled winner on its own draw. The omitted column measures the same decision on the development cases absent from that draw. The last two columns count positive and negative omitted differences. First-place ties include any draws with more than one maximizer, before applying the tie rule. The omitted cases come from the same development set. These diagnostics cannot establish an independent validation or test gain.

| Policy | Original choice | Same choice | Tied first | In-draw pp | Omitted pp | Above | Below |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4 | 1200 | 6812 | 0 | +0.538 | -0.027 | 3869 | 3607 |
| q9 | 600 | 8076 | 0 | +0.053 | -0.278 | 8 | 1916 |

The following paired percentile ranges compare each fixed alternative with the reference. Win counts reflect the registered tie rule. The ranges are descriptive, unadjusted for multiple comparisons and selection. They condition on one trained checkpoint per budget.

| Policy | Choice | Full dev % | Wins | Delta pp | 2.5% | 97.5% |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| mg4 | 600 | 78.81 | 2524 | +0.000 | +0.000 | +0.000 |
| mg4 | 1200 | 79.23 | 6812 | +0.419 | -0.872 | +1.794 |
| mg4 | 1800 | 78.45 | 664 | -0.357 | -1.717 | +0.984 |
| q9 | 600 | 82.61 | 8076 | +0.000 | +0.000 | +0.000 |
| q9 | 1200 | 82.12 | 1540 | -0.493 | -1.528 | +0.527 |
| q9 | 1800 | 81.69 | 384 | -0.919 | -2.152 | +0.249 |

## Start q9_outcome_acl_1800_s1200 clinical evaluation · 2026-12-18T22:48:11Z

All eight evaluation ranks are launching for qwen3_5_9b at the 1,200-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_q9_outcome_acl_1800_s1200. Adapter SHA-256 is a78e98280817a57a9ae740a2b7c6d534d9f54f8b313efe3f0d4697b807c99eab.

## Verify q9_outcome_acl_1800_s1200 clinical endpoints · 2026-12-18T23:01:02Z

The Qwen3.5-9B Outcome-GRPO 1200 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 10.89 | 5.38 | 9.43 | 5.94 | – | – |
| Derm7pt official_test_diagnosis | structured | 75.19 | 59.07 | 58.06 | 60.40 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 75.19 | 59.07 | 57.89 | 60.40 | – | – |
| Derm7pt official_test_checklist | raw | 81.81 | – | 59.84 | – | 88.43 | 63.36 |
| Derm7pt official_test_checklist | structured | 82.31 | – | 60.10 | – | 89.59 | 63.48 |
| Derm7pt official_test_checklist | structured-closed-retry | 82.31 | – | 60.10 | – | 89.59 | 63.48 |
| SkinCon test_content_grouped | raw | 93.33 | – | 33.22 | – | 93.92 | 62.15 |
| SkinCon test_content_grouped | structured | 93.60 | – | 34.02 | – | 94.27 | 62.86 |
| SkinCon test_content_grouped | structured-closed-retry | 93.60 | – | 34.02 | – | 94.27 | 62.86 |
| DDI full_ood_656 | raw | 56.25 | 61.89 | 55.66 | 73.68 | – | – |
| DDI V-VI | raw | 53.14 | 55.68 | 51.55 | 60.42 | – | – |
| DDI full_ood_656 | structured | 57.47 | 62.34 | 55.76 | 72.51 | – | – |
| DDI V-VI | structured | 52.66 | 53.18 | 48.77 | 54.17 | – | – |
| DDI full_ood_656 | structured-closed-retry | 57.47 | 62.34 | 55.76 | 72.51 | – | – |
| DDI V-VI | structured-closed-retry | 52.66 | 53.18 | 48.77 | 54.17 | – | – |
| Fitzpatrick17k ood_3k | raw | 77.10 | 77.10 | 77.96 | 69.33 | – | – |
| Fitzpatrick17k ood_3k | structured | 78.03 | 78.03 | 77.93 | 71.13 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 78.03 | 78.03 | 77.93 | 71.13 | – | – |
| MedThinkVQA test | raw | 3.89 | – | – | – | – | – |
| MedThinkVQA test | structured | 43.06 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 43.06 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 98.35 | – | 62.63 | – | 99.64 | 89.58 |
| IU-Xray test_explicit | structured | 97.86 | – | 57.26 | – | 99.64 | 86.02 |
| IU-Xray test_explicit | structured-closed-retry | 97.86 | – | 57.26 | – | 99.64 | 86.02 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 1 | 395 | 0.25 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed first responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. The adapter digest is a78e98280817a57a9ae740a2b7c6d534d9f54f8b313efe3f0d4697b807c99eab. The scored data remain under /225045038/CausalDDx/outputs/q9_outcome_acl_1800_s1200_eval/qwen3_5_9b on the server.

The clinical matrix scores seven Derm7pt criteria separately from diagnosis. IU-Xray covers explicitly mentioned findings. Patient grouping is unavailable on some panels. The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 1 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 124 | 47 | 0 | 232 | 253 | 0 | 72.51 | 52.16 |
| I–II | 208 | 38 | 11 | 0 | 88 | 71 | 0 | 77.55 | 44.65 |
| III–IV | 241 | 60 | 14 | 0 | 68 | 99 | 0 | 81.08 | 59.28 |
| V–VI | 207 | 26 | 22 | 0 | 76 | 83 | 0 | 54.17 | 52.20 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

## Start q9_outcome_acl_1800_s1800 clinical evaluation · 2026-12-18T23:01:20Z

All eight evaluation ranks are launching for qwen3_5_9b at the 1,800-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_q9_outcome_acl_1800_s1800. Adapter SHA-256 is 6b8d770e8735276fb4b870e7ab000c1332a8fc335ac1d1d88b8eb8a4c86db6fb.

## Verify q9_outcome_acl_1800_s1800 clinical endpoints · 2026-12-18T23:14:18Z

The Qwen3.5-9B Outcome-GRPO 1800 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 6.58 | 3.30 | 6.04 | 0.99 | – | – |
| Derm7pt official_test_diagnosis | structured | 75.70 | 59.86 | 57.11 | 60.40 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 75.70 | 59.86 | 56.94 | 60.40 | – | – |
| Derm7pt official_test_checklist | raw | 82.13 | – | 57.58 | – | 89.01 | 63.62 |
| Derm7pt official_test_checklist | structured | 82.60 | – | 57.19 | – | 90.17 | 63.64 |
| Derm7pt official_test_checklist | structured-closed-retry | 82.60 | – | 57.19 | – | 90.17 | 63.64 |
| SkinCon test_content_grouped | raw | 93.78 | – | 33.99 | – | 94.55 | 63.21 |
| SkinCon test_content_grouped | structured | 94.15 | – | 34.75 | – | 95.02 | 64.35 |
| SkinCon test_content_grouped | structured-closed-retry | 94.15 | – | 34.75 | – | 95.02 | 64.35 |
| DDI full_ood_656 | raw | 58.54 | 64.01 | 57.70 | 75.44 | – | – |
| DDI V-VI | raw | 54.59 | 58.81 | 53.41 | 66.67 | – | – |
| DDI full_ood_656 | structured | 60.06 | 64.66 | 58.16 | 74.27 | – | – |
| DDI V-VI | structured | 56.52 | 57.15 | 52.39 | 58.33 | – | – |
| DDI full_ood_656 | structured-closed-retry | 60.06 | 64.66 | 58.16 | 74.27 | – | – |
| DDI V-VI | structured-closed-retry | 56.52 | 57.15 | 52.39 | 58.33 | – | – |
| Fitzpatrick17k ood_3k | raw | 77.27 | 77.27 | 78.03 | 69.27 | – | – |
| Fitzpatrick17k ood_3k | structured | 78.30 | 78.30 | 78.19 | 71.27 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 78.30 | 78.30 | 78.19 | 71.27 | – | – |
| MedThinkVQA test | raw | 3.89 | – | – | – | – | – |
| MedThinkVQA test | structured | 42.36 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 42.36 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 98.19 | – | 58.79 | – | 99.64 | 88.42 |
| IU-Xray test_explicit | structured | 97.86 | – | 57.26 | – | 99.64 | 86.02 |
| IU-Xray test_explicit | structured-closed-retry | 97.86 | – | 57.26 | – | 99.64 | 86.02 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 1 | 395 | 0.25 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed first responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. The adapter digest is 6b8d770e8735276fb4b870e7ab000c1332a8fc335ac1d1d88b8eb8a4c86db6fb. The scored data remain under /225045038/CausalDDx/outputs/q9_outcome_acl_1800_s1800_eval/qwen3_5_9b on the server.

The clinical matrix scores seven Derm7pt criteria separately from diagnosis. IU-Xray covers explicitly mentioned findings. Patient grouping is unavailable on some panels. The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 1 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 127 | 44 | 0 | 218 | 267 | 0 | 74.27 | 55.05 |
| I–II | 208 | 38 | 11 | 0 | 80 | 79 | 0 | 77.55 | 49.69 |
| III–IV | 241 | 61 | 13 | 0 | 68 | 99 | 0 | 82.43 | 59.28 |
| V–VI | 207 | 28 | 20 | 0 | 70 | 89 | 0 | 58.33 | 55.97 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

## Start q9_cvc_acl_1800_s1200 clinical evaluation · 2026-12-18T23:14:35Z

All eight evaluation ranks are launching for qwen3_5_9b at the 1,200-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_q9_cvc_acl_1800_s1200. Adapter SHA-256 is af09f512a31ea49b8d3691b128f790496679220367ff73d1891b3f8059c5baaa.

## Verify q9_cvc_acl_1800_s1200 clinical endpoints · 2026-12-18T23:27:38Z

The Qwen3.5-9B CausalDDx 1200 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 7.85 | 3.24 | 5.74 | 0.00 | – | – |
| Derm7pt official_test_diagnosis | structured | 73.92 | 58.33 | 56.83 | 56.44 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 73.92 | 58.33 | 56.67 | 56.44 | – | – |
| Derm7pt official_test_checklist | raw | 81.77 | – | 48.51 | – | 93.76 | 56.25 |
| Derm7pt official_test_checklist | structured | 82.10 | – | 47.94 | – | 94.72 | 55.84 |
| Derm7pt official_test_checklist | structured-closed-retry | 82.10 | – | 47.94 | – | 94.72 | 55.84 |
| SkinCon test_content_grouped | raw | 93.51 | – | 34.48 | – | 94.15 | 62.71 |
| SkinCon test_content_grouped | structured | 93.79 | – | 34.16 | – | 94.49 | 63.55 |
| SkinCon test_content_grouped | structured-closed-retry | 93.79 | – | 34.16 | – | 94.49 | 63.55 |
| DDI full_ood_656 | raw | 53.66 | 57.68 | 54.53 | 66.08 | – | – |
| DDI V-VI | raw | 47.83 | 48.58 | 48.58 | 50.00 | – | – |
| DDI full_ood_656 | structured | 58.23 | 62.29 | 56.24 | 70.76 | – | – |
| DDI V-VI | structured | 54.11 | 56.31 | 50.76 | 60.42 | – | – |
| DDI full_ood_656 | structured-closed-retry | 58.23 | 62.29 | 56.24 | 70.76 | – | – |
| DDI V-VI | structured-closed-retry | 54.11 | 56.31 | 50.76 | 60.42 | – | – |
| Fitzpatrick17k ood_3k | raw | 72.67 | 72.67 | 75.83 | 63.93 | – | – |
| Fitzpatrick17k ood_3k | structured | 78.97 | 78.97 | 78.85 | 71.53 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 78.97 | 78.97 | 78.85 | 71.53 | – | – |
| MedThinkVQA test | raw | 1.11 | – | – | – | – | – |
| MedThinkVQA test | structured | 44.03 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 44.03 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 97.86 | – | 57.26 | – | 99.64 | 86.02 |
| IU-Xray test_explicit | structured | 97.86 | – | 57.26 | – | 99.64 | 86.02 |
| IU-Xray test_explicit | structured-closed-retry | 97.86 | – | 57.26 | – | 99.64 | 86.02 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 1 | 395 | 0.25 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed first responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. The adapter digest is af09f512a31ea49b8d3691b128f790496679220367ff73d1891b3f8059c5baaa. The scored data remain under /225045038/CausalDDx/outputs/q9_cvc_acl_1800_s1200_eval/qwen3_5_9b on the server.

The clinical matrix scores seven Derm7pt criteria separately from diagnosis. IU-Xray covers explicitly mentioned findings. Patient grouping is unavailable on some panels. The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 1 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 121 | 50 | 0 | 224 | 261 | 0 | 70.76 | 53.81 |
| I–II | 208 | 36 | 13 | 0 | 88 | 71 | 0 | 73.47 | 44.65 |
| III–IV | 241 | 56 | 18 | 0 | 60 | 107 | 0 | 75.68 | 64.07 |
| V–VI | 207 | 29 | 19 | 0 | 76 | 83 | 0 | 60.42 | 52.20 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

## Start q9_cvc_acl_1800_s1800 clinical evaluation · 2026-12-18T23:27:56Z

All eight evaluation ranks are launching for qwen3_5_9b at the 1,800-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_q9_cvc_acl_1800_s1800. Adapter SHA-256 is e9feca1dfe561659dde177263711a704bc148ef8f71504ebdb08406b7f9cbd82.

## Verify q9_cvc_acl_1800_s1800 clinical endpoints · 2026-12-18T23:40:57Z

The Qwen3.5-9B CausalDDx 1800 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 18.23 | 7.62 | 11.96 | 5.94 | – | – |
| Derm7pt official_test_diagnosis | structured | 75.70 | 59.87 | 58.21 | 62.38 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 75.70 | 59.87 | 58.21 | 62.38 | – | – |
| Derm7pt official_test_checklist | raw | 82.42 | – | 53.33 | – | 94.00 | 58.10 |
| Derm7pt official_test_checklist | structured | 82.64 | – | 52.35 | – | 94.87 | 57.52 |
| Derm7pt official_test_checklist | structured-closed-retry | 82.64 | – | 52.35 | – | 94.87 | 57.52 |
| SkinCon test_content_grouped | raw | 93.25 | – | 33.86 | – | 93.84 | 61.92 |
| SkinCon test_content_grouped | structured | 93.61 | – | 34.00 | – | 94.28 | 62.93 |
| SkinCon test_content_grouped | structured-closed-retry | 93.61 | – | 34.00 | – | 94.28 | 62.93 |
| DDI full_ood_656 | raw | 54.73 | 59.73 | 54.96 | 70.18 | – | – |
| DDI V-VI | raw | 49.76 | 52.75 | 49.67 | 58.33 | – | – |
| DDI full_ood_656 | structured | 56.71 | 61.64 | 55.05 | 71.93 | – | – |
| DDI V-VI | structured | 52.17 | 54.32 | 48.95 | 58.33 | – | – |
| DDI full_ood_656 | structured-closed-retry | 56.71 | 61.64 | 55.05 | 71.93 | – | – |
| DDI V-VI | structured-closed-retry | 52.17 | 54.32 | 48.95 | 58.33 | – | – |
| Fitzpatrick17k ood_3k | raw | 74.10 | 74.10 | 76.58 | 67.53 | – | – |
| Fitzpatrick17k ood_3k | structured | 78.83 | 78.83 | 78.75 | 72.67 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 78.83 | 78.83 | 78.75 | 72.67 | – | – |
| MedThinkVQA test | raw | 1.11 | – | – | – | – | – |
| MedThinkVQA test | structured | 43.75 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 43.75 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 97.86 | – | 57.26 | – | 99.64 | 86.02 |
| IU-Xray test_explicit | structured | 97.86 | – | 57.26 | – | 99.64 | 86.02 |
| IU-Xray test_explicit | structured-closed-retry | 97.86 | – | 57.26 | – | 99.64 | 86.02 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 0 | 395 | 0.00 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed first responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. The adapter digest is e9feca1dfe561659dde177263711a704bc148ef8f71504ebdb08406b7f9cbd82. The scored data remain under /225045038/CausalDDx/outputs/q9_cvc_acl_1800_s1800_eval/qwen3_5_9b on the server.

The clinical matrix scores seven Derm7pt criteria separately from diagnosis. IU-Xray covers explicitly mentioned findings. Patient grouping is unavailable on some panels. The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 0 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 123 | 48 | 0 | 236 | 249 | 0 | 71.93 | 51.34 |
| I–II | 208 | 37 | 12 | 0 | 90 | 69 | 0 | 75.51 | 43.40 |
| III–IV | 241 | 58 | 16 | 0 | 67 | 100 | 0 | 78.38 | 59.88 |
| V–VI | 207 | 28 | 20 | 0 | 79 | 80 | 0 | 58.33 | 50.31 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

## Start mg4_outcome_acl_1800_s1200 clinical evaluation · 2026-12-18T23:41:15Z

All eight evaluation ranks are launching for medgemma_4b at the 1,200-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_mg4_outcome_acl_1800_s1200. Adapter SHA-256 is 21ad349261c4f293b1ddc210077b9ec383729ef8efc5bbb8d129924fae5ca049.

## Verify mg4_outcome_acl_1800_s1200 clinical endpoints · 2026-12-18T23:54:47Z

The MedGemma-4B Outcome-GRPO 1200 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 0.51 | 1.45 | 2.75 | 0.99 | – | – |
| Derm7pt official_test_diagnosis | structured | 70.38 | 53.01 | 53.18 | 50.50 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 70.38 | 53.01 | 53.18 | 50.50 | – | – |
| Derm7pt official_test_checklist | raw | 80.58 | – | 45.75 | – | 91.72 | 55.36 |
| Derm7pt official_test_checklist | structured | 80.98 | – | 44.34 | – | 93.42 | 54.02 |
| Derm7pt official_test_checklist | structured-closed-retry | 80.98 | – | 44.34 | – | 93.42 | 54.02 |
| SkinCon test_content_grouped | raw | 93.34 | – | 29.06 | – | 94.16 | 61.25 |
| SkinCon test_content_grouped | structured | 94.00 | – | 27.29 | – | 95.03 | 63.00 |
| SkinCon test_content_grouped | structured-closed-retry | 94.00 | – | 27.29 | – | 95.03 | 63.00 |
| DDI full_ood_656 | raw | 54.42 | 42.86 | 50.17 | 18.71 | – | – |
| DDI V-VI | raw | 50.24 | 39.98 | 48.92 | 20.83 | – | – |
| DDI full_ood_656 | structured | 65.85 | 63.28 | 60.88 | 57.89 | – | – |
| DDI V-VI | structured | 61.35 | 55.21 | 53.51 | 43.75 | – | – |
| DDI full_ood_656 | structured-closed-retry | 65.85 | 63.28 | 60.88 | 57.89 | – | – |
| DDI V-VI | structured-closed-retry | 61.35 | 55.21 | 53.51 | 43.75 | – | – |
| Fitzpatrick17k ood_3k | raw | 56.00 | 56.00 | 59.07 | 33.27 | – | – |
| Fitzpatrick17k ood_3k | structured | 78.00 | 78.00 | 77.87 | 70.20 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 78.00 | 78.00 | 77.87 | 70.20 | – | – |
| MedThinkVQA test | raw | 17.08 | – | – | – | – | – |
| MedThinkVQA test | structured | 44.31 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 44.31 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 97.53 | – | 55.17 | – | 99.10 | 84.54 |
| IU-Xray test_explicit | structured | 97.53 | – | 54.54 | – | 99.28 | 84.21 |
| IU-Xray test_explicit | structured-closed-retry | 97.53 | – | 54.54 | – | 99.28 | 84.21 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 0 | 395 | 0.00 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed first responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. The adapter digest is 21ad349261c4f293b1ddc210077b9ec383729ef8efc5bbb8d129924fae5ca049. The scored data remain under /225045038/CausalDDx/outputs/mg4_outcome_acl_1800_s1200_eval/medgemma_4b on the server.

The clinical matrix scores seven Derm7pt criteria separately from diagnosis. IU-Xray covers explicitly mentioned findings. Patient grouping is unavailable on some panels. The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 0 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 99 | 72 | 0 | 152 | 333 | 0 | 57.89 | 68.66 |
| I–II | 208 | 27 | 22 | 0 | 53 | 106 | 0 | 55.10 | 66.67 |
| III–IV | 241 | 51 | 23 | 0 | 46 | 121 | 0 | 68.92 | 72.46 |
| V–VI | 207 | 21 | 27 | 0 | 53 | 106 | 0 | 43.75 | 66.67 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

## Start mg4_outcome_acl_1800_s1800 clinical evaluation · 2026-12-18T23:55:07Z

All eight evaluation ranks are launching for medgemma_4b at the 1,800-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_mg4_outcome_acl_1800_s1800. Adapter SHA-256 is 401b99bb707ba13eb58408b1eae8e84fc5b9cdfa75b658d644ad6b71c72b1935.

## Verify mg4_outcome_acl_1800_s1800 clinical endpoints · 2026-12-19T00:08:58Z

The MedGemma-4B Outcome-GRPO 1800 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 0.51 | 2.50 | 3.48 | 0.00 | – | – |
| Derm7pt official_test_diagnosis | structured | 70.63 | 56.36 | 54.12 | 57.43 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 70.63 | 56.36 | 54.12 | 57.43 | – | – |
| Derm7pt official_test_checklist | raw | 80.22 | – | 47.06 | – | 90.37 | 56.20 |
| Derm7pt official_test_checklist | structured | 80.33 | – | 44.30 | – | 92.16 | 53.82 |
| Derm7pt official_test_checklist | structured-closed-retry | 80.33 | – | 44.30 | – | 92.16 | 53.82 |
| SkinCon test_content_grouped | raw | 92.02 | – | 28.94 | – | 92.53 | 57.83 |
| SkinCon test_content_grouped | structured | 92.45 | – | 28.06 | – | 93.16 | 58.45 |
| SkinCon test_content_grouped | structured-closed-retry | 92.45 | – | 28.06 | – | 93.16 | 58.45 |
| DDI full_ood_656 | raw | 53.20 | 42.04 | 49.58 | 18.71 | – | – |
| DDI V-VI | raw | 47.83 | 38.40 | 47.42 | 20.83 | – | – |
| DDI full_ood_656 | structured | 66.46 | 62.74 | 60.87 | 54.97 | – | – |
| DDI V-VI | structured | 63.77 | 56.05 | 54.85 | 41.67 | – | – |
| DDI full_ood_656 | structured-closed-retry | 66.46 | 62.74 | 60.87 | 54.97 | – | – |
| DDI V-VI | structured-closed-retry | 63.77 | 56.05 | 54.85 | 41.67 | – | – |
| Fitzpatrick17k ood_3k | raw | 54.70 | 54.70 | 58.95 | 34.00 | – | – |
| Fitzpatrick17k ood_3k | structured | 76.70 | 76.70 | 76.45 | 66.33 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 76.70 | 76.70 | 76.45 | 66.33 | – | – |
| MedThinkVQA test | raw | 16.39 | – | – | – | – | – |
| MedThinkVQA test | structured | 42.92 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 42.92 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 97.36 | – | 54.99 | – | 98.56 | 84.31 |
| IU-Xray test_explicit | structured | 97.53 | – | 55.17 | – | 99.10 | 84.54 |
| IU-Xray test_explicit | structured-closed-retry | 97.53 | – | 55.17 | – | 99.10 | 84.54 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 0 | 395 | 0.00 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed first responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. The adapter digest is 401b99bb707ba13eb58408b1eae8e84fc5b9cdfa75b658d644ad6b71c72b1935. The scored data remain under /225045038/CausalDDx/outputs/mg4_outcome_acl_1800_s1800_eval/medgemma_4b on the server.

The clinical matrix scores seven Derm7pt criteria separately from diagnosis. IU-Xray covers explicitly mentioned findings. Patient grouping is unavailable on some panels. The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 0 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 94 | 77 | 0 | 143 | 342 | 0 | 54.97 | 70.52 |
| I–II | 208 | 26 | 23 | 0 | 47 | 112 | 0 | 53.06 | 70.44 |
| III–IV | 241 | 48 | 26 | 0 | 49 | 118 | 0 | 64.86 | 70.66 |
| V–VI | 207 | 20 | 28 | 0 | 47 | 112 | 0 | 41.67 | 70.44 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

## Start mg4_cvc_acl_1800_s1200 clinical evaluation · 2026-12-19T00:09:17Z

All eight evaluation ranks are launching for medgemma_4b at the 1,200-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_mg4_cvc_acl_1800_s1200. Adapter SHA-256 is 74121b85dc24c6a77c33a7f315723d0a831c04eebc1fc05417bdb7393542a37e.

## Verify mg4_cvc_acl_1800_s1200 clinical endpoints · 2026-12-19T00:23:01Z

The MedGemma-4B CausalDDx 1200 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 4.81 | 5.87 | 9.05 | 16.83 | – | – |
| Derm7pt official_test_diagnosis | structured | 70.38 | 56.18 | 55.34 | 56.44 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 70.38 | 56.18 | 55.34 | 56.44 | – | – |
| Derm7pt official_test_checklist | raw | 79.93 | – | 50.15 | – | 89.69 | 56.26 |
| Derm7pt official_test_checklist | structured | 80.40 | – | 47.48 | – | 91.77 | 54.68 |
| Derm7pt official_test_checklist | structured-closed-retry | 80.40 | – | 47.48 | – | 91.77 | 54.68 |
| SkinCon test_content_grouped | raw | 92.48 | – | 29.00 | – | 93.07 | 59.05 |
| SkinCon test_content_grouped | structured | 91.77 | – | 24.61 | – | 92.49 | 56.11 |
| SkinCon test_content_grouped | structured-closed-retry | 91.77 | – | 24.61 | – | 92.49 | 56.11 |
| DDI full_ood_656 | raw | 68.75 | 51.61 | 54.20 | 15.79 | – | – |
| DDI V-VI | raw | 67.15 | 50.26 | 54.81 | 18.75 | – | – |
| DDI full_ood_656 | structured | 68.90 | 63.07 | 62.10 | 50.88 | – | – |
| DDI V-VI | structured | 70.05 | 58.69 | 58.56 | 37.50 | – | – |
| DDI full_ood_656 | structured-closed-retry | 68.90 | 63.07 | 62.10 | 50.88 | – | – |
| DDI V-VI | structured-closed-retry | 70.05 | 58.69 | 58.56 | 37.50 | – | – |
| Fitzpatrick17k ood_3k | raw | 54.33 | 54.33 | 52.24 | 22.07 | – | – |
| Fitzpatrick17k ood_3k | structured | 77.53 | 77.53 | 77.23 | 66.00 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 77.53 | 77.53 | 77.23 | 66.00 | – | – |
| MedThinkVQA test | raw | 16.81 | – | – | – | – | – |
| MedThinkVQA test | structured | 43.75 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 43.75 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 97.53 | – | 54.68 | – | 99.10 | 84.54 |
| IU-Xray test_explicit | structured | 97.53 | – | 55.03 | – | 99.46 | 83.87 |
| IU-Xray test_explicit | structured-closed-retry | 97.53 | – | 55.03 | – | 99.46 | 83.87 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 0 | 395 | 0.00 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed first responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. The adapter digest is 74121b85dc24c6a77c33a7f315723d0a831c04eebc1fc05417bdb7393542a37e. The scored data remain under /225045038/CausalDDx/outputs/mg4_cvc_acl_1800_s1200_eval/medgemma_4b on the server.

The clinical matrix scores seven Derm7pt criteria separately from diagnosis. IU-Xray covers explicitly mentioned findings. Patient grouping is unavailable on some panels. The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 0 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 87 | 84 | 0 | 120 | 365 | 0 | 50.88 | 75.26 |
| I–II | 208 | 22 | 27 | 0 | 43 | 116 | 0 | 44.90 | 72.96 |
| III–IV | 241 | 47 | 27 | 0 | 45 | 122 | 0 | 63.51 | 73.05 |
| V–VI | 207 | 18 | 30 | 0 | 32 | 127 | 0 | 37.50 | 79.87 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

## Start mg4_cvc_acl_1800_s1800 clinical evaluation · 2026-12-19T00:23:20Z

All eight evaluation ranks are launching for medgemma_4b at the 1,800-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_mg4_cvc_acl_1800_s1800. Adapter SHA-256 is 1ff39eabe98d0676cd8b30bf1c196853319400ee71e823e17c0e7c7116bb6ebd.

## Verify mg4_cvc_acl_1800_s1800 clinical endpoints · 2026-12-19T00:36:58Z

The MedGemma-4B CausalDDx 1800 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 4.81 | 6.92 | 9.16 | 15.84 | – | – |
| Derm7pt official_test_diagnosis | structured | 70.89 | 59.27 | 57.20 | 50.50 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 70.89 | 59.27 | 57.20 | 50.50 | – | – |
| Derm7pt official_test_checklist | raw | 79.93 | – | 42.13 | – | 93.27 | 50.49 |
| Derm7pt official_test_checklist | structured | 79.96 | – | 40.12 | – | 94.58 | 48.13 |
| Derm7pt official_test_checklist | structured-closed-retry | 79.96 | – | 40.12 | – | 94.58 | 48.13 |
| SkinCon test_content_grouped | raw | 91.45 | – | 27.10 | – | 91.86 | 56.44 |
| SkinCon test_content_grouped | structured | 91.40 | – | 23.59 | – | 91.94 | 55.71 |
| SkinCon test_content_grouped | structured-closed-retry | 91.40 | – | 23.59 | – | 91.94 | 55.71 |
| DDI full_ood_656 | raw | 71.65 | 53.38 | 54.61 | 15.20 | – | – |
| DDI V-VI | raw | 71.98 | 54.13 | 57.15 | 20.83 | – | – |
| DDI full_ood_656 | structured | 70.27 | 64.94 | 63.82 | 53.80 | – | – |
| DDI V-VI | structured | 69.57 | 58.37 | 58.18 | 37.50 | – | – |
| DDI full_ood_656 | structured-closed-retry | 70.27 | 64.94 | 63.82 | 53.80 | – | – |
| DDI V-VI | structured-closed-retry | 69.57 | 58.37 | 58.18 | 37.50 | – | – |
| Fitzpatrick17k ood_3k | raw | 55.80 | 55.80 | 51.97 | 20.87 | – | – |
| Fitzpatrick17k ood_3k | structured | 77.10 | 77.10 | 76.76 | 64.93 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 77.10 | 77.10 | 76.76 | 64.93 | – | – |
| MedThinkVQA test | raw | 15.00 | – | – | – | – | – |
| MedThinkVQA test | structured | 43.89 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 43.89 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 97.36 | – | 55.04 | – | 98.74 | 84.00 |
| IU-Xray test_explicit | structured | 97.36 | – | 54.19 | – | 99.10 | 83.33 |
| IU-Xray test_explicit | structured-closed-retry | 97.36 | – | 54.19 | – | 99.10 | 83.33 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 0 | 395 | 0.00 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed first responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. The adapter digest is 1ff39eabe98d0676cd8b30bf1c196853319400ee71e823e17c0e7c7116bb6ebd. The scored data remain under /225045038/CausalDDx/outputs/mg4_cvc_acl_1800_s1800_eval/medgemma_4b on the server.

The clinical matrix scores seven Derm7pt criteria separately from diagnosis. IU-Xray covers explicitly mentioned findings. Patient grouping is unavailable on some panels. The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 0 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 92 | 79 | 0 | 116 | 369 | 0 | 53.80 | 76.08 |
| I–II | 208 | 23 | 26 | 0 | 41 | 118 | 0 | 46.94 | 74.21 |
| III–IV | 241 | 51 | 23 | 0 | 42 | 125 | 0 | 68.92 | 74.85 |
| V–VI | 207 | 18 | 30 | 0 | 33 | 126 | 0 | 37.50 | 79.25 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

## Verify all eight clinical extensions and paired budget contrasts · 2026-12-19T00:38:31Z

The 8 fixed endpoints cover 313,208 questions and 626,416 unconstrained responses in two styles. 0 of eight endpoints have at least one structured unparsed rate of 1% or higher. Every first response remains in the analysis. All 200 new ledger rows and the preceding 968 rows were reconciled. The selection receipt preceded these clinical runs. We retain both budgets independently of clinical outcomes.

## Fixed training trajectories

Step 0 is the shared SFT checkpoint. Points at 600 use the registered primary policies. The continuations use the same within-backbone initialization and prompt order as their own parent. All tables report percentages except explicit counts. Invalid answers lower class recall. The 207 DDI V–VI cases form a nested group. We count their failures only once in the total. Pair-level details are in [Qwen3.5-9B](TASK-011_clinical_q9.md) and [MedGemma-4B](TASK-011_clinical_mg4.md).

### Qwen3.5-9B

| Method | Updates | Acc | BAcc | Macro F1 | Mel. sens. | Checklist F1+ | Checklist spec. |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT | 0 | 70.89 | 44.28 | 44.54 | 53.47 | 47.87 | 97.53 |
| Outcome-GRPO | 600 | 74.94 | 57.20 | 55.76 | 60.40 | 61.98 | 89.21 |
| CausalDDx | 600 | 76.20 | 60.73 | 58.18 | 62.38 | 57.75 | 93.42 |
| Outcome-GRPO | 1200 | 75.19 | 59.07 | 58.06 | 60.40 | 63.48 | 89.59 |
| CausalDDx | 1200 | 73.92 | 58.33 | 56.83 | 56.44 | 55.84 | 94.72 |
| Outcome-GRPO | 1800 | 75.70 | 59.86 | 57.11 | 60.40 | 63.64 | 90.17 |
| CausalDDx | 1800 | 75.70 | 59.87 | 58.21 | 62.38 | 57.52 | 94.87 |

| Method | Updates | SkinCon F1+ | Unseen F1+ | DDI BAcc | DDI V–VI BAcc | DDI V–VI sens. | Fitz BAcc | MedThinkVQA Acc | IU F1+ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT | 0 | 62.30 | 30.95 | 59.23 | 55.23 | 70.83 | 74.77 | 42.64 | 86.67 |
| Outcome-GRPO | 600 | 62.85 | 28.28 | 64.85 | 59.04 | 58.33 | 77.67 | 43.33 | 86.02 |
| CausalDDx | 600 | 62.85 | 29.01 | 64.95 | 58.02 | 50.00 | 78.27 | 45.14 | 86.02 |
| Outcome-GRPO | 1200 | 62.86 | 31.07 | 62.34 | 53.18 | 54.17 | 78.03 | 43.06 | 86.02 |
| CausalDDx | 1200 | 63.55 | 31.08 | 62.29 | 56.31 | 60.42 | 78.97 | 44.03 | 86.02 |
| Outcome-GRPO | 1800 | 64.35 | 32.12 | 64.66 | 57.15 | 58.33 | 78.30 | 42.36 | 86.02 |
| CausalDDx | 1800 | 62.93 | 31.22 | 61.64 | 54.32 | 58.33 | 78.83 | 43.75 | 86.02 |

| Method | Updates | Joint / 395 | With positive / 395 | Absence only / 395 | True positive / 699 | False positive / 2,066 | Repeated / 395 | Invalid / 39,151 | Invalid at least 1% |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT | 0 | 140 | 25 | 115 | 136 | 37 | 0 | 0 | none |
| Outcome-GRPO | 600 | 162 | 56 | 106 | 222 | 100 | 0 | 1 | none |
| CausalDDx | 600 | 218 | 31 | 187 | 70 | 34 | 0 | 0 | none |
| Outcome-GRPO | 1200 | 156 | 43 | 113 | 209 | 71 | 0 | 1 | none |
| CausalDDx | 1200 | 209 | 25 | 184 | 63 | 26 | 0 | 1 | none |
| Outcome-GRPO | 1800 | 160 | 37 | 123 | 167 | 50 | 0 | 1 | none |
| CausalDDx | 1800 | 208 | 25 | 183 | 62 | 30 | 0 | 0 | none |

| Method | Updates | I–II sens. | Spec. | BAcc | III–IV sens. | Spec. | BAcc | V–VI sens. | Spec. | BAcc |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT | 0 | 79.59 | 38.99 | 59.29 | 78.38 | 46.71 | 62.54 | 70.83 | 39.62 | 55.23 |
| Outcome-GRPO | 600 | 75.51 | 49.06 | 62.28 | 77.03 | 65.87 | 71.45 | 58.33 | 59.75 | 59.04 |
| CausalDDx | 600 | 73.47 | 47.17 | 60.32 | 75.68 | 72.46 | 74.07 | 50.00 | 66.04 | 58.02 |
| Outcome-GRPO | 1200 | 77.55 | 44.65 | 61.10 | 81.08 | 59.28 | 70.18 | 54.17 | 52.20 | 53.18 |
| CausalDDx | 1200 | 73.47 | 44.65 | 59.06 | 75.68 | 64.07 | 69.87 | 60.42 | 52.20 | 56.31 |
| Outcome-GRPO | 1800 | 77.55 | 49.69 | 63.62 | 82.43 | 59.28 | 70.86 | 58.33 | 55.97 | 57.15 |
| CausalDDx | 1800 | 75.51 | 43.40 | 59.45 | 78.38 | 59.88 | 69.13 | 58.33 | 50.31 | 54.32 |


The following contrasts use CausalDDx minus Outcome at a common step or the later checkpoint minus step 600 within a method. Numbers are percentage points with paired 95% intervals. Within each backbone the comparison uses the same cases and groupings for both policies.

| Contrast | BAcc | Mel. sens. | Joint | Joint with positive | True positive coverage | F1+ | Spec. |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CausalDDx − Outcome at 600 | +3.53 [+0.74, +6.41] | +1.98 [-1.98, +5.94] | +14.18 [+9.11, +19.24] | -6.33 [-9.62, -3.29] | -21.75 [-24.58, -19.01] | -4.22 [-6.70, -1.97] | +4.21 [+3.21, +5.24] |
| CausalDDx − Outcome at 1200 | -0.74 [-3.16, +2.15] | -3.96 [-8.91, +0.00] | +13.42 [+8.10, +18.48] | -4.56 [-7.85, -1.52] | -20.89 [-23.71, -18.09] | -7.64 [-10.64, -4.83] | +5.13 [+4.08, +6.24] |
| CausalDDx − Outcome at 1800 | +0.02 [-4.08, +3.94] | +1.98 [-1.98, +5.94] | +12.15 [+6.84, +17.22] | -3.04 [-6.08, +0.00] | -15.02 [-17.86, -12.20] | -6.12 [-8.96, -3.45] | +4.70 [+3.65, +5.76] |
| Outcome 1200 − 600 | +1.87 [-0.30, +4.72] | +0.00 [-3.96, +3.96] | -1.52 [-5.32, +2.28] | -3.29 [-6.08, -0.51] | -1.86 [-4.22, +0.57] | +1.50 [-0.41, +3.41] | +0.39 [-0.48, +1.24] |
| Outcome 1800 − 600 | +2.66 [+0.12, +5.99] | +0.00 [-3.96, +3.96] | -0.51 [-4.30, +3.29] | -4.81 [-7.85, -1.77] | -7.87 [-10.32, -5.37] | +1.67 [-0.10, +3.44] | +0.97 [+0.10, +1.84] |
| CausalDDx 1200 − 600 | -2.40 [-5.90, +1.41] | -5.94 [-10.89, -1.98] | -2.28 [-4.30, -0.25] | -1.52 [-3.04, -0.25] | -1.00 [-1.76, -0.29] | -1.91 [-3.51, -0.36] | +1.31 [+0.76, +1.89] |
| CausalDDx 1800 − 600 | -0.86 [-3.82, +2.38] | +0.00 [+0.00, +0.00] | -2.53 [-4.56, -0.51] | -1.52 [-3.04, -0.25] | -1.14 [-1.98, -0.43] | -0.23 [-2.02, +1.54] | +1.45 [+0.72, +2.21] |

### MedGemma-4B

| Method | Updates | Acc | BAcc | Macro F1 | Mel. sens. | Checklist F1+ | Checklist spec. |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT | 0 | 64.05 | 43.96 | 38.13 | 22.77 | 48.59 | 93.56 |
| Outcome-GRPO | 600 | 69.62 | 55.62 | 54.40 | 52.48 | 54.26 | 91.19 |
| CausalDDx | 600 | 70.13 | 59.88 | 57.24 | 57.43 | 52.39 | 92.64 |
| Outcome-GRPO | 1200 | 70.38 | 53.01 | 53.18 | 50.50 | 54.02 | 93.42 |
| CausalDDx | 1200 | 70.38 | 56.18 | 55.34 | 56.44 | 54.68 | 91.77 |
| Outcome-GRPO | 1800 | 70.63 | 56.36 | 54.12 | 57.43 | 53.82 | 92.16 |
| CausalDDx | 1800 | 70.89 | 59.27 | 57.20 | 50.50 | 48.13 | 94.58 |

| Method | Updates | SkinCon F1+ | Unseen F1+ | DDI BAcc | DDI V–VI BAcc | DDI V–VI sens. | Fitz BAcc | MedThinkVQA Acc | IU F1+ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT | 0 | 56.60 | 21.50 | 59.24 | 57.90 | 54.17 | 72.37 | 44.17 | 85.11 |
| Outcome-GRPO | 600 | 59.97 | 25.85 | 61.97 | 54.91 | 37.50 | 76.77 | 44.31 | 83.33 |
| CausalDDx | 600 | 49.82 | 10.61 | 64.19 | 55.35 | 33.33 | 76.53 | 44.44 | 83.33 |
| Outcome-GRPO | 1200 | 63.00 | 23.50 | 63.28 | 55.21 | 43.75 | 78.00 | 44.31 | 84.21 |
| CausalDDx | 1200 | 56.11 | 14.22 | 63.07 | 58.69 | 37.50 | 77.53 | 43.75 | 83.87 |
| Outcome-GRPO | 1800 | 58.45 | 18.12 | 62.74 | 56.05 | 41.67 | 76.70 | 42.92 | 84.54 |
| CausalDDx | 1800 | 55.71 | 17.40 | 64.94 | 58.37 | 37.50 | 77.10 | 43.89 | 83.33 |

| Method | Updates | Joint / 395 | With positive / 395 | Absence only / 395 | True positive / 699 | False positive / 2,066 | Repeated / 395 | Invalid / 39,151 | Invalid at least 1% |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT | 0 | 144 | 13 | 131 | 95 | 42 | 1 | 0 | none |
| Outcome-GRPO | 600 | 144 | 27 | 117 | 125 | 95 | 0 | 0 | none |
| CausalDDx | 600 | 102 | 57 | 45 | 150 | 61 | 1 | 0 | none |
| Outcome-GRPO | 1200 | 151 | 33 | 118 | 159 | 79 | 0 | 0 | none |
| CausalDDx | 1200 | 7 | 1 | 6 | 43 | 24 | 0 | 0 | none |
| Outcome-GRPO | 1800 | 149 | 31 | 118 | 140 | 68 | 0 | 0 | none |
| CausalDDx | 1800 | 8 | 1 | 7 | 15 | 14 | 1 | 0 | none |

| Method | Updates | I–II sens. | Spec. | BAcc | III–IV sens. | Spec. | BAcc | V–VI sens. | Spec. | BAcc |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT | 0 | 42.86 | 69.81 | 56.33 | 63.51 | 59.28 | 61.40 | 54.17 | 61.64 | 57.90 |
| Outcome-GRPO | 600 | 48.98 | 70.44 | 59.71 | 66.22 | 69.46 | 67.84 | 37.50 | 72.33 | 54.91 |
| CausalDDx | 600 | 55.10 | 69.18 | 62.14 | 68.92 | 73.65 | 71.29 | 33.33 | 77.36 | 55.35 |
| Outcome-GRPO | 1200 | 55.10 | 66.67 | 60.88 | 68.92 | 72.46 | 70.69 | 43.75 | 66.67 | 55.21 |
| CausalDDx | 1200 | 44.90 | 72.96 | 58.93 | 63.51 | 73.05 | 68.28 | 37.50 | 79.87 | 58.69 |
| Outcome-GRPO | 1800 | 53.06 | 70.44 | 61.75 | 64.86 | 70.66 | 67.76 | 41.67 | 70.44 | 56.05 |
| CausalDDx | 1800 | 46.94 | 74.21 | 60.58 | 68.92 | 74.85 | 71.88 | 37.50 | 79.25 | 58.37 |


The following contrasts use CausalDDx minus Outcome at a common step or the later checkpoint minus step 600 within a method. Numbers are percentage points with paired 95% intervals. Within each backbone the comparison uses the same cases and groupings for both policies.

| Contrast | BAcc | Mel. sens. | Joint | Joint with positive | True positive coverage | F1+ | Spec. |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CausalDDx − Outcome at 600 | +4.26 [-1.57, +10.26] | +4.95 [+0.00, +10.89] | -10.63 [-16.20, -5.06] | +7.59 [+4.30, +10.89] | +3.58 [+0.15, +6.96] | -1.87 [-3.99, +0.16] | +1.45 [+0.69, +2.25] |
| CausalDDx − Outcome at 1200 | +3.17 [-3.18, +9.74] | +5.94 [+0.99, +11.88] | -36.46 [-41.27, -31.65] | -8.10 [-10.89, -5.57] | -16.60 [-19.51, -13.70] | +0.66 [-1.86, +3.22] | -1.65 [-2.83, -0.53] |
| CausalDDx − Outcome at 1800 | +2.90 [-3.05, +8.87] | -6.93 [-11.88, -1.98] | -35.70 [-40.51, -30.89] | -7.59 [-10.13, -5.06] | -17.88 [-20.96, -14.92] | -5.69 [-8.59, -2.98] | +2.42 [+1.50, +3.34] |
| Outcome 1200 − 600 | -2.61 [-6.79, +0.85] | -1.98 [-5.94, +1.98] | +1.77 [-1.77, +5.57] | +1.52 [-1.01, +3.80] | +4.86 [+2.90, +6.82] | -0.24 [-2.21, +1.72] | +2.23 [+1.40, +3.11] |
| Outcome 1800 − 600 | +0.74 [-4.22, +5.87] | +4.95 [+0.00, +10.89] | +1.27 [-2.03, +4.56] | +1.01 [-1.01, +3.04] | +2.15 [-0.14, +4.35] | -0.44 [-2.45, +1.61] | +0.97 [+0.10, +1.89] |
| CausalDDx 1200 − 600 | -3.70 [-9.40, +1.48] | -0.99 [-4.95, +1.98] | -24.05 [-28.35, -19.75] | -14.18 [-17.47, -10.89] | -15.31 [-17.34, -13.28] | +2.30 [+0.36, +4.29] | -0.87 [-1.61, -0.14] |
| CausalDDx 1800 − 600 | -0.62 [-6.19, +4.75] | -6.93 [-11.88, -2.97] | -23.80 [-28.11, -19.49] | -14.18 [-17.47, -11.14] | -19.31 [-21.76, -16.87] | -4.26 [-6.57, -2.15] | +1.94 [+1.23, +2.69] |

### Reproducibility

Every point is a first structured response. Joint requires a correct diagnosis, a valid trace and at least three distinct supported criteria with no contradictory or unsupported criterion. The positive subset requires at least one true positive. A repeated criterion contributes once. Intervals use 10,000 paired draws with seed 2027. They measure evaluation uncertainty for one training seed. No adjustment for multiple comparisons was applied. The analysis checks 22 paired comparisons across 14 distinct policies. The 28 recorded fields represent 26 endpoints. DDI V–VI sensitivity and balanced accuracy each have two interval calculations for the same point estimate. The main comparison resamples the submitted cases, and the skin tone analysis preserves the positive and negative counts within tone. The two intervals are dependent and do not represent additional clinical evidence. The plots use a separate vertical scale per trajectory and a common horizontal scale per forest plot.

The six-page local vector PDF is at outputs/scaling/fig_training_scaling_1800.pdf. Its SHA-256 is dd59952332f5537b57054cc06234f9d162c5b3411a5b2caf042662e5214c6ed9. The trajectory source digest is 0a891fa0d9ab5edf6ac747ba36c2b722500cb86dae94f8b14a8a0b5f4b59c560 and the clinical ledger digest is 4380444224dbdb332cfe4fd7aeaba887ec1e52d79d985bfc6b060af89cfc4785. No binary figure was added to either repository.

We independently recomputed 696 standard metrics in 192 rows using scikit-learn and the frozen extractor. The largest absolute difference was 1.11e-16. Every printed eight-place value matched. This includes raw outputs and secondary closed responses alongside the main structured first responses. The separate joint trace audit covers the eight remaining rows. The checker `scripts/verify_first_answers.py` has SHA-256 f68b89ac334a5f031dacb5ac527817cd84e9cb2c0652c58ccd9fa470300a9d34.

## Measure paired differences in clinical changes across training budgets · 2026-12-19T00:40:43Z

Recomputed the change in each method gap on 10,000 paired resamples. The 12 policies share 39,151 questions each. Every first-answer prediction hash agrees with the fixed trajectory receipt. The analysis changes no selection, vote, raw clinical point or ledger row.

### Interpreting a change in the method gap

For each column, first subtract the 600-step score of the same policy. Then subtract the Outcome-GRPO change from the CausalDDx change. A positive difference in percentage points indicates a larger improvement or smaller decline for CausalDDx. Both methods can decline. The estimate measures a difference in trajectories for a single training seed. A causal interpretation about training algorithms or a claim of convergence would require further assumptions.

In each draw the six policies within a backbone receive the same cases at the same multiplicities. We resample Derm7pt diagnoses within class and retain complete lesion groups for the checklist. We sample SkinCon by image content, IU-Xray by study and the remaining panels by their original groups. Each ratio is recomputed after resampling. We use a fresh shared resampling matrix over all six policies. The earlier two-policy intervals use the same resampling law and can differ slightly in Monte Carlo realization.

### Four Derm7pt endpoints across both backbones and budgets

The first two gaps are CausalDDx minus Outcome-GRPO. The final column gives the change in gap with a Bonferroni sensitivity interval. Its nominal two-sided error rate is 0.05 / 16 for each contrast. The tail resolution is about 16 draws per side. These approximate percentile intervals are descriptive, particularly for a small or discrete endpoint.

| Model | Later step | Dataset | Endpoint | Gap at 600 | Gap later | Difference with adjusted interval |
| --- | --- | --- | --- | ---: | ---: | ---: |
| Qwen3.5-9B | 1200 | Derm7pt | BAcc | +3.53 | -0.74 | -4.27 [-9.34, +1.12] |
| Qwen3.5-9B | 1200 | Derm7pt | Mel. sens. | +1.98 | -3.96 | -5.94 [-14.85, +0.99] |
| Qwen3.5-9B | 1200 | Derm7pt_findings | Pos. F1 | -4.22 | -7.64 | -3.41 [-7.18, +0.40] |
| Qwen3.5-9B | 1200 | Derm7pt_findings | Spec. | +4.21 | +5.13 | +0.92 [-0.53, +2.40] |
| Qwen3.5-9B | 1800 | Derm7pt | BAcc | +3.53 | +0.02 | -3.51 [-10.83, +3.09] |
| Qwen3.5-9B | 1800 | Derm7pt | Mel. sens. | +1.98 | +1.98 | 0.00 [-5.94, +5.94] |
| Qwen3.5-9B | 1800 | Derm7pt_findings | Pos. F1 | -4.22 | -6.12 | -1.90 [-5.31, +1.54] |
| Qwen3.5-9B | 1800 | Derm7pt_findings | Spec. | +4.21 | +4.70 | +0.48 [-1.08, +2.11] |
| MedGemma-4B | 1200 | Derm7pt | BAcc | +4.26 | +3.17 | -1.09 [-12.17, +9.29] |
| MedGemma-4B | 1200 | Derm7pt | Mel. sens. | +4.95 | +5.94 | +0.99 [-5.94, +7.92] |
| MedGemma-4B | 1200 | Derm7pt_findings | Pos. F1 | -1.87 | +0.66 | +2.54 [-1.39, +6.75] |
| MedGemma-4B | 1200 | Derm7pt_findings | Spec. | +1.45 | -1.65 | -3.10 [-5.04, -1.40] |
| MedGemma-4B | 1800 | Derm7pt | BAcc | +4.26 | +2.90 | -1.36 [-15.34, +11.86] |
| MedGemma-4B | 1800 | Derm7pt | Mel. sens. | +4.95 | -6.93 | -11.88 [-24.14, -2.97] |
| MedGemma-4B | 1800 | Derm7pt_findings | Pos. F1 | -1.87 | -5.69 | -3.82 [-8.37, +0.18] |
| MedGemma-4B | 1800 | Derm7pt_findings | Spec. | +1.45 | +2.42 | +0.97 [-0.45, +2.35] |

The remaining tables use unadjusted paired 95% intervals. The pooled and subgroup estimates overlap, so the additional panels are exploratory. A compatible interval includes zero when the observed direction is uncertain. An improvement within a single arm does not establish differential scaling.

### Qwen3.5-9B from 600 to 1,200 updates

| Dataset | Endpoint | Groups | Outcome change | CausalDDx change | Difference in changes |
| --- | --- | ---: | ---: | ---: | ---: |
| Derm7pt | BAcc | 395 | +1.87 [-0.29, +4.68] | -2.40 [-6.04, +1.52] | -4.27 [-7.70, -0.66] |
| Derm7pt | Mel. sens. | 395 | 0.00 [-3.96, +3.96] | -5.94 [-10.89, -1.98] | -5.94 [-11.88, -0.99] |
| Derm7pt_findings | Pos. F1 | 395 | +1.50 [-0.42, +3.40] | -1.91 [-3.54, -0.36] | -3.41 [-5.87, -0.96] |
| Derm7pt_findings | Spec. | 395 | +0.39 [-0.48, +1.25] | +1.31 [+0.77, +1.88] | +0.92 [-0.05, +1.90] |
| SkinCon | Pos. F1 | 644 | +0.02 [-0.45, +0.48] | +0.70 [+0.24, +1.13] | +0.68 [+0.15, +1.21] |
| SkinCon | Spec. | 644 | -0.14 [-0.25, -0.04] | +0.13 [+0.03, +0.24] | +0.28 [+0.16, +0.41] |
| SkinCon_unseen | Pos. F1 | 644 | +2.79 [+0.38, +5.55] | +2.07 [-0.40, +4.94] | -0.72 [-3.39, +1.75] |
| SkinCon_unseen | Spec. | 644 | -0.22 [-0.42, -0.03] | -0.02 [-0.21, +0.16] | +0.21 [-0.03, +0.43] |
| DDI | BAcc | 656 | -2.51 [-5.43, +0.51] | -2.66 [-5.46, +0.11] | -0.15 [-3.56, +3.28] |
| DDI | Mal. sens. | 656 | +1.17 [-3.95, +6.37] | +2.92 [-1.71, +7.74] | +1.75 [-3.98, +7.49] |
| DDI-V-VI | BAcc | 207 | -5.86 [-12.80, +1.09] | -1.71 [-7.58, +4.56] | +4.15 [-2.42, +11.00] |
| DDI-V-VI | Mal. sens. | 207 | -4.17 [-16.98, +8.70] | +10.42 [0.00, +21.57] | +14.58 [+3.85, +26.42] |
| Fitzpatrick17k | BAcc | 3000 | +0.37 [-0.62, +1.37] | +0.70 [-0.23, +1.62] | +0.33 [-0.87, +1.55] |
| Fitzpatrick17k | Mal. sens. | 3000 | +0.93 [-0.54, +2.40] | +1.13 [-0.33, +2.53] | +0.20 [-1.66, +2.06] |
| MedThinkVQA | Acc | 720 | -0.28 [-1.39, +0.83] | -1.11 [-2.50, +0.14] | -0.83 [-2.50, +0.83] |
| IU-Xray | Pos. F1 | 338 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] |
| IU-Xray | Spec. | 338 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] |

### Qwen3.5-9B from 600 to 1,800 updates

| Dataset | Endpoint | Groups | Outcome change | CausalDDx change | Difference in changes |
| --- | --- | ---: | ---: | ---: | ---: |
| Derm7pt | BAcc | 395 | +2.66 [+0.09, +5.97] | -0.86 [-3.86, +2.43] | -3.51 [-8.30, +1.08] |
| Derm7pt | Mel. sens. | 395 | 0.00 [-3.96, +3.96] | 0.00 [0.00, 0.00] | 0.00 [-3.96, +3.96] |
| Derm7pt_findings | Pos. F1 | 395 | +1.67 [-0.08, +3.50] | -0.23 [-2.06, +1.53] | -1.90 [-4.22, +0.33] |
| Derm7pt_findings | Spec. | 395 | +0.97 [+0.10, +1.83] | +1.45 [+0.72, +2.20] | +0.48 [-0.58, +1.56] |
| SkinCon | Pos. F1 | 644 | +1.50 [+0.90, +2.12] | +0.07 [-0.46, +0.60] | -1.43 [-2.13, -0.72] |
| SkinCon | Spec. | 644 | +0.60 [+0.47, +0.73] | -0.08 [-0.20, +0.04] | -0.68 [-0.83, -0.52] |
| SkinCon_unseen | Pos. F1 | 644 | +3.85 [+1.15, +6.81] | +2.21 [-0.35, +4.98] | -1.63 [-4.29, +0.92] |
| SkinCon_unseen | Spec. | 644 | +0.16 [-0.06, +0.38] | -0.16 [-0.38, +0.05] | -0.32 [-0.60, -0.05] |
| DDI | BAcc | 656 | -0.19 [-3.16, +2.87] | -3.31 [-6.02, -0.56] | -3.13 [-6.88, +0.55] |
| DDI | Mal. sens. | 656 | +2.92 [-2.31, +8.28] | +4.09 [0.00, +8.67] | +1.17 [-5.39, +7.60] |
| DDI-V-VI | BAcc | 207 | -1.89 [-9.49, +5.76] | -3.69 [-9.30, +2.13] | -1.81 [-10.69, +7.14] |
| DDI-V-VI | Mal. sens. | 207 | 0.00 [-14.29, +14.29] | +8.33 [0.00, +18.75] | +8.33 [-7.84, +25.00] |
| Fitzpatrick17k | BAcc | 3000 | +0.63 [-0.34, +1.61] | +0.57 [-0.44, +1.54] | -0.07 [-1.30, +1.12] |
| Fitzpatrick17k | Mal. sens. | 3000 | +1.07 [-0.40, +2.50] | +2.27 [+0.73, +3.80] | +1.20 [-0.71, +3.05] |
| MedThinkVQA | Acc | 720 | -0.97 [-2.22, +0.14] | -1.39 [-2.92, +0.14] | -0.42 [-2.22, +1.39] |
| IU-Xray | Pos. F1 | 338 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] |
| IU-Xray | Spec. | 338 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] |

### MedGemma-4B from 600 to 1,200 updates

| Dataset | Endpoint | Groups | Outcome change | CausalDDx change | Difference in changes |
| --- | --- | ---: | ---: | ---: | ---: |
| Derm7pt | BAcc | 395 | -2.61 [-6.83, +0.83] | -3.70 [-9.51, +1.52] | -1.09 [-8.29, +5.74] |
| Derm7pt | Mel. sens. | 395 | -1.98 [-5.94, +1.98] | -0.99 [-4.95, +1.98] | +0.99 [-2.97, +4.95] |
| Derm7pt_findings | Pos. F1 | 395 | -0.24 [-2.19, +1.67] | +2.30 [+0.40, +4.28] | +2.54 [-0.16, +5.28] |
| Derm7pt_findings | Spec. | 395 | +2.23 [+1.39, +3.10] | -0.87 [-1.62, -0.15] | -3.10 [-4.29, -1.96] |
| SkinCon | Pos. F1 | 644 | +3.03 [+2.34, +3.71] | +6.29 [+5.61, +6.98] | +3.27 [+2.41, +4.13] |
| SkinCon | Spec. | 644 | +1.48 [+1.32, +1.64] | +3.25 [+3.03, +3.48] | +1.77 [+1.52, +2.02] |
| SkinCon_unseen | Pos. F1 | 644 | -2.35 [-5.70, +0.64] | +3.62 [+2.05, +5.11] | +5.97 [+2.54, +9.64] |
| SkinCon_unseen | Spec. | 644 | +0.73 [+0.33, +1.13] | +8.08 [+7.31, +8.87] | +7.35 [+6.54, +8.18] |
| DDI | BAcc | 656 | +1.31 [-1.49, +4.04] | -1.12 [-3.91, +1.58] | -2.43 [-6.46, +1.61] |
| DDI | Mal. sens. | 656 | +4.68 [0.00, +9.43] | -4.09 [-8.81, +0.57] | -8.77 [-15.68, -1.81] |
| DDI-V-VI | BAcc | 207 | +0.29 [-4.82, +5.70] | +3.34 [-1.25, +8.21] | +3.05 [-4.93, +10.63] |
| DDI-V-VI | Mal. sens. | 207 | +6.25 [-2.27, +16.00] | +4.17 [-3.85, +12.77] | -2.08 [-16.67, +11.32] |
| Fitzpatrick17k | BAcc | 3000 | +1.23 [+0.31, +2.19] | +1.00 [+0.13, +1.87] | -0.23 [-1.46, +1.01] |
| Fitzpatrick17k | Mal. sens. | 3000 | +3.73 [+2.27, +5.25] | +0.80 [-0.52, +2.09] | -2.93 [-4.88, -0.99] |
| MedThinkVQA | Acc | 720 | 0.00 [-1.11, +1.11] | -0.69 [-2.36, +0.97] | -0.69 [-2.64, +1.25] |
| IU-Xray | Pos. F1 | 338 | +0.88 [0.00, +3.09] | +0.54 [-3.08, +4.20] | -0.34 [-4.49, +3.59] |
| IU-Xray | Spec. | 338 | +0.18 [0.00, +0.55] | +0.36 [0.00, +0.91] | +0.18 [-0.37, +0.87] |

### MedGemma-4B from 600 to 1,800 updates

| Dataset | Endpoint | Groups | Outcome change | CausalDDx change | Difference in changes |
| --- | --- | ---: | ---: | ---: | ---: |
| Derm7pt | BAcc | 395 | +0.74 [-4.09, +5.83] | -0.62 [-6.23, +4.69] | -1.36 [-10.38, +7.29] |
| Derm7pt | Mel. sens. | 395 | +4.95 [0.00, +9.90] | -6.93 [-11.88, -1.98] | -11.88 [-19.80, -4.95] |
| Derm7pt_findings | Pos. F1 | 395 | -0.44 [-2.46, +1.54] | -4.26 [-6.59, -2.10] | -3.82 [-6.72, -1.03] |
| Derm7pt_findings | Spec. | 395 | +0.97 [+0.10, +1.88] | +1.94 [+1.22, +2.70] | +0.97 [+0.05, +1.90] |
| SkinCon | Pos. F1 | 644 | -1.53 [-2.12, -0.94] | +5.89 [+5.29, +6.47] | +7.41 [+6.59, +8.23] |
| SkinCon | Spec. | 644 | -0.39 [-0.54, -0.24] | +2.70 [+2.49, +2.92] | +3.09 [+2.82, +3.36] |
| SkinCon_unseen | Pos. F1 | 644 | -7.73 [-10.50, -5.22] | +6.79 [+5.20, +8.30] | +14.53 [+11.05, +18.18] |
| SkinCon_unseen | Spec. | 644 | -1.88 [-2.34, -1.43] | +9.40 [+8.60, +10.20] | +11.28 [+10.30, +12.27] |
| DDI | BAcc | 656 | +0.77 [-1.81, +3.39] | +0.76 [-2.10, +3.53] | -0.02 [-3.43, +3.25] |
| DDI | Mal. sens. | 656 | +1.75 [-2.56, +6.29] | -1.17 [-6.10, +3.57] | -2.92 [-8.62, +2.69] |
| DDI-V-VI | BAcc | 207 | +1.14 [-2.33, +5.18] | +3.03 [-1.56, +8.01] | +1.89 [-3.29, +7.07] |
| DDI-V-VI | Mal. sens. | 207 | +4.17 [0.00, +10.64] | +4.17 [-3.77, +12.50] | 0.00 [-8.20, +8.47] |
| Fitzpatrick17k | BAcc | 3000 | -0.07 [-0.97, +0.86] | +0.57 [-0.32, +1.46] | +0.63 [-0.60, +1.86] |
| Fitzpatrick17k | Mal. sens. | 3000 | -0.13 [-1.59, +1.31] | -0.27 [-1.65, +1.09] | -0.13 [-2.04, +1.79] |
| MedThinkVQA | Acc | 720 | -1.39 [-2.92, +0.14] | -0.56 [-2.08, +0.97] | +0.83 [-1.39, +3.06] |
| IU-Xray | Pos. F1 | 338 | +1.20 [0.00, +4.20] | 0.00 [0.00, 0.00] | -1.20 [-4.20, 0.00] |
| IU-Xray | Spec. | 338 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] |

The source is outputs/scaling/paired_budget_changes.json. SHA-256 0d44aad8738faed17603e0e04c1bd4766c86b84cbab23c0696a433b28c330ede. A second read-only replay matched all estimates and bootstrap digests. Registered trajectory SHA-256 0a891fa0d9ab5edf6ac747ba36c2b722500cb86dae94f8b14a8a0b5f4b59c560. No raw response, model state or image is in Git.
