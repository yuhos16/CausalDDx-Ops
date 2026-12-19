# TASK-013 · Start q9_cvc_beta050_acl_v4

## Start q9_cvc_beta050_acl_v4 · 2026-12-19T18:16:06Z

The 70-hour guard registered q9_cvc_beta050_acl_v4 at 2026-12-19T18:16:04.503132+00:00 with registered training source 26820b43d36cb2bce69da0aedadb86e124ba86f2. The launch revision is daa994e98ed83987e63e9e44beded023e0d9b84d. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.5 and flip coefficient 0.25 where enabled. This comparison changes run, step_beta in the full training command.

## q9_cvc_beta050_acl_v4 step=3 elapsed=0.070h · 2026-12-19T18:21:00Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 80.60%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,404 tokens. Mean update time was 14.97 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 5228ac8dcd0f9e3252f1b1255c3a080767697fc3cdb58375043139ae96859247. Snapshot 4254534df5287d5d587d7f9ccb55807a008eedae49cd06a3989fde5602332abc across 17 files. Audit a55d4f9fca8a90adf1275d52acfb9f90f690898a6db36f1730f94e964fcd332d. Signed rank receipts 395964afa8e8d27f0d79b9a1f9fa97b804b538d5dad75c633b93e6ab5f16a909.

The screened development monitor reproduced 89.13% positive F1 and 90.80% specificity on SkinCon. The checklist values were 42.49% and 96.88%. The endpoint remains step 600. The audited training log has 619 flip-eligible responses and 105 attenuated responses.

## q9_cvc_beta050_acl_v4 step=178 elapsed=0.551h · 2026-12-19T18:49:49Z

Verified 178 optimizer updates and 45,568 sampled responses. Mean training accuracy was 80.33%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,809,687 tokens. Mean update time was 9.81 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 9b3e2efd7ee5d007b687323a6bf75e865bae2d2af7bd00b8c6a589d9485a3458. Adapter d3f77da486c9c4eb967882e4740c9cbc3495bbe2c9da864d45f8bda05d05b63b. Snapshot 6c6b63128852d0336c3e95ac44817d315a6aa0ce5f96a72e4a0b83ed6d3d70de across 17 files. Audit f336a27379744a312293427652a2bc61bf5032af757fc1bf7172212aca452105. Signed rank receipts cb62bf4b755e655b7bb01f1378c3e4115a4568e3af9e0e5aad016a8096c13a23.

The screened development monitor reproduced 88.49% positive F1 and 89.57% specificity on SkinCon. The checklist values were 50.68% and 94.83%. The endpoint remains step 600. The audited training log has 36,606 flip-eligible responses and 3,432 attenuated responses.

## q9_cvc_beta050_acl_v4 step=200 elapsed=0.613h · 2026-12-19T18:53:31Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 80.58%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,161,976 tokens. Mean update time was 9.70 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter a29d6cc30ec9c6ab51e1edf7476def0f2d2816026e3014c52a94684c5a77cdb3. Snapshot 5dee960f0afdaa1c0dd141249748c4c9d31d3a0245b0e36b1196d0b4b725b278 across 17 files. Audit ce9f3889cbc4f5f5f6b00902bbbdb3ebd93ef07525165be2459e737156387bda. Signed rank receipts 9cd5d6dcc0386932684ba27608fbe63e15bcac162c724e568de2cebdf033a716.

The screened development monitor reproduced 88.81% positive F1 and 90.18% specificity on SkinCon. The checklist values were 51.81% and 94.51%. The endpoint remains step 600. The audited training log has 41,255 flip-eligible responses and 3,688 attenuated responses.

## q9_cvc_beta050_acl_v4 step=392 elapsed=1.095h · 2026-12-19T19:22:31Z

Verified 392 optimizer updates and 100,352 sampled responses. Mean training accuracy was 81.48%, with 5 invalid traces and 0 at the token limit. The ranks generated 6,302,253 tokens. Mean update time was 9.26 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 64659907187a7cc0b99c5e253e6139b68b69c90a360efd5dfc461f60e915b8fc. Adapter 82e706e93eac1902bbcf77e17c5ffd7a60471f2986689db14aca082c80a1369b. Snapshot 0bc909922a7633f51f1d4fba3b8e5f8e030f9f88b5132fdb94077f3a61f6d1ae across 17 files. Audit 1b175f678b2535322d353f52a0e79a8b796c71de03069c31590909007b882e47. Signed rank receipts 22eb413e5ace7aaf3f983abb5949e27d4db21b075f8e58080fd7d83b805d46b5.

The screened development monitor reproduced 89.13% positive F1 and 90.80% specificity on SkinCon. The checklist values were 52.45% and 95.80%. The endpoint remains step 600. The audited training log has 81,769 flip-eligible responses and 5,073 attenuated responses.

## q9_cvc_beta050_acl_v4 step=400 elapsed=1.123h · 2026-12-19T19:24:10Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 81.48%, with 5 invalid traces and 0 at the token limit. The ranks generated 6,435,220 tokens. Mean update time was 9.25 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter dfcb649f55cf0ea603d8d921a2ccb899d9a16416145be556ac2da288e6567557. Snapshot 09b8e10153b3718cd2e95437060b466470a5d059796af48b5cd270a2e0904ba8 across 17 files. Audit 3b167635769037bc8c2731cae670ff7aabc77de81de722ce33c0e05680c4d9ad. Signed rank receipts 3429601f0713e87eb894925c6cfa395af3106abe7fa878828753aa5de5611cbe.

The screened development monitor reproduced 89.13% positive F1 and 90.80% specificity on SkinCon. The checklist values were 52.73% and 95.80%. The endpoint remains step 600. The audited training log has 83,438 flip-eligible responses and 5,131 attenuated responses.

## q9_cvc_beta050_acl_v4 step=600 elapsed=1.603h · 2026-12-19T19:53:05Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 82.25%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,682,877 tokens. Mean update time was 9.00 seconds. Highest policy allocation was 42.60 GiB. Status COMPLETED.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 60fb3ff46f1bfef2cc79250fa464e2bc4d9b38f5dfecb057799c14be99ce7a63. Snapshot 74b0a16a85f4bae86acc0099d4ba50ca0f0e06e343b968bfd57aa8be8777eae7 across 13 files. Audit 7db491443dd6d3e572ae5457218dfed8449dbde9c49413d3eb1ab3d72791f00e. Signed rank receipts 4b18b7306ef49811e004031786d480c3cafce41da5a6ec9db5ef2a4f648f5a43.

The screened development monitor reproduced 88.89% positive F1 and 89.57% specificity on SkinCon. The checklist values were 55.64% and 95.05%. The endpoint remains step 600. The audited training log has 126,336 flip-eligible responses and 6,279 attenuated responses.

## Start q9_cvc_beta050_acl_v4 clinical evaluation · 2026-12-19T19:53:19Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_cvc_beta050_acl_v4. Adapter SHA-256 is 60fb3ff46f1bfef2cc79250fa464e2bc4d9b38f5dfecb057799c14be99ce7a63.

## Start q9_cvc_flip050_acl_v4 · 2026-12-19T20:06:44Z

The 70-hour guard registered q9_cvc_flip050_acl_v4 at 2026-12-19T20:06:42.368836+00:00 with registered training source 26820b43d36cb2bce69da0aedadb86e124ba86f2. The launch revision is daa994e98ed83987e63e9e44beded023e0d9b84d. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25 and flip coefficient 0.5 where enabled. This comparison changes lambda_flip, run in the full training command.

## Verify first answers for q9_cvc_beta050_acl_v4 · 2026-12-19T20:06:57Z

Qwen3.5-9B with CausalDDx process weight 0.50 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,638 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 374 | 4.56 | 1.86 | 3.47 | 1.98 | — | — |
| Derm7pt | structured | 395 | 0 | 74.68 | 59.14 | 57.66 | 61.39 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 74.68 | 59.14 | 57.66 | 61.39 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 82.57 | — | 48.36 | — | 95.16 | 56.81 |
| Derm7pt checklist | structured | 2765 | 0 | 82.21 | — | 47.11 | — | 95.40 | 55.11 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 82.21 | — | 47.11 | — | 95.40 | 55.11 |
| SkinCon | raw | 31008 | 0 | 93.23 | — | 33.39 | — | 93.86 | 61.70 |
| SkinCon | structured | 31008 | 0 | 93.57 | — | 33.97 | — | 94.27 | 62.65 |
| SkinCon | structured-closed-retry | 31008 | 0 | 93.57 | — | 33.97 | — | 94.27 | 62.65 |
| IU-Xray | raw | 607 | 0 | 97.86 | — | 57.26 | — | 99.64 | 86.02 |
| IU-Xray | structured | 607 | 0 | 97.86 | — | 57.26 | — | 99.64 | 86.02 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.86 | — | 57.26 | — | 99.64 | 86.02 |
| MedThinkVQA | raw | 720 | 681 | 2.50 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 45.69 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 45.69 | — | — | — | — | — |
| DDI | raw | 656 | 120 | 51.98 | 54.27 | 55.21 | 59.06 | — | — |
| DDI V–VI | raw | 207 | 65 | 43.48 | 43.57 | 48.52 | 43.75 | — | — |
| DDI | structured | 656 | 0 | 65.40 | 66.00 | 61.89 | 67.25 | — | — |
| DDI V–VI | structured | 207 | 0 | 62.32 | 58.02 | 55.51 | 50.00 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 65.40 | 66.00 | 61.89 | 67.25 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 62.32 | 58.02 | 55.51 | 50.00 | — | — |
| Fitzpatrick17k | raw | 3000 | 463 | 66.20 | 66.20 | 71.40 | 56.93 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 78.07 | 78.07 | 77.92 | 69.80 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 78.07 | 78.07 | 77.92 | 69.80 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter 60fb3ff46f1bfef2cc79250fa464e2bc4d9b38f5dfecb057799c14be99ce7a63. Prediction set 61e02e770a1360b302fe4d104e47717870c86b889e4915058335e6313de544aa. Clinical replay 0b04a252ac750a30799dbd631edf965c32ccd068721770d6a0a473f9fd33c186.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 66020890fc122707feac1f888acc919d3c111e73c355a7b637e8141536098f22 | 8bc1e5aa4cc1225f6060e3dcb1339dc90ae3d269a570cf370a857216680570de | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 9358a93d0fd735715f0994650605424460110c590e8d9332a21d6e5f0b5ec6dd | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | e24f2e5cafaff78e1d507f88899475ac3185932cece6f4e2b2ab0aaa07a79abc | 3d2e8aa0f37b9cb9f4857b7a3458a31c7abe1fc0b281290b84a44448d0f838c4 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | d431a7b429dc8fda7125a48ad9067457306e2ec006f2c58cc284e3800aadb2ac | e6919cfaae4e37e9ced945e7f299fad55d6af690fed573c760a107081fcd8c2a | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | 605a8f0c8bbdc943c4699104f5f5fa08f8e8343b736c214cb7b48f5716585ffe | 8cc3dbc9f1cd1e8d6ad831a7ea4ad9d079a366ba896c1e07f5b9638b4b5f46f9 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | d5f1e6f9a88c172a84f49507723dc80b6cc3da0e75a690c57762083c11f16514 | 55b28eeef6b1b70899e3abe780918c5bacb6d5a58863ced0566ffcdec852cac5 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | e011879d579f8a7ba9e971107f31fcb721dc5385a1dfd789b65208def5339fd8 | d7ee108799c7309f90251658a0495206c9fe4b6b76435f0361f3ecd052b5876c | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Pair clinical outcomes for q9_cvc_beta050_acl_v4 · 2026-12-19T20:07:38Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 d1e793f6f3d709f344198c466ef6433a22ae09125a1902d76b81ec265e92a174.

### q9_cvc_beta050_acl_v4 minus q9_cvc_acl_v4

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+60fb3ff46f1bfef2cc79250fa464e2bc4d9b38f5dfecb057799c14be99ce7a63. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 74.68 | 76.20 | -1.52 [-3.54, +0.51] |
| Derm7pt | BAcc | 395 | 395 | 59.14 | 60.73 | -1.59 [-5.18, +2.39] |
| Derm7pt | Macro F1 | 395 | 395 | 57.66 | 58.18 | -0.53 [-4.75, +4.09] |
| Derm7pt | Sensitivity | 395 | 395 | 61.39 | 62.38 | -0.99 [-4.98, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 55.11 | 57.75 | -2.64 [-4.52, -0.83] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.40 | 93.42 | +1.98 [+1.38, +2.65] |
| SkinCon | Positive F1 | 31008 | 644 | 62.65 | 62.85 | -0.20 [-0.59, +0.18] |
| SkinCon | Specificity | 31008 | 644 | 94.27 | 94.36 | -0.09 [-0.17, -0.01] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.15 | 65.56 | -0.41 [-0.80, -0.01] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.35 | 93.52 | -0.16 [-0.26, -0.07] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.29 | 29.01 | +1.28 [-0.36, +3.00] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.58 | 97.41 | +0.17 [+0.03, +0.32] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 45.69 | 45.14 | +0.56 [-0.42, +1.53] |
| DDI | Acc | 656 | 656 | 65.40 | 63.57 | +1.83 [-0.15, +3.81] |
| DDI | BAcc | 656 | 656 | 66.00 | 64.95 | +1.05 [-0.92, +2.97] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 67.84 | -0.58 [-3.70, +2.33] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 62.32 | +0.00 [-3.86, +3.86] |
| DDI-V-VI | BAcc | 207 | 207 | 58.02 | 58.02 | +0.00 [-3.73, +3.86] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 50.00 | +0.00 [-6.12, +6.12] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.07 | 78.27 | -0.20 [-0.90, +0.53] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.07 | 78.27 | -0.20 [-0.91, +0.54] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 69.80 | 70.40 | -0.60 [-1.70, +0.53] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 4.56 | 4.05 | +0.51 [-1.01, +2.03] |
| Derm7pt | BAcc | 395 | 395 | 1.86 | 1.67 | +0.18 [-0.50, +0.93] |
| Derm7pt | Macro F1 | 395 | 395 | 3.47 | 3.14 | +0.33 [-0.96, +1.63] |
| Derm7pt | Sensitivity | 395 | 395 | 1.98 | 1.98 | +0.00 [-2.97, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.81 | 58.47 | -1.66 [-3.47, +0.08] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.16 | 92.59 | +2.57 [+1.85, +3.36] |
| SkinCon | Positive F1 | 31008 | 644 | 61.70 | 62.51 | -0.81 [-1.22, -0.40] |
| SkinCon | Specificity | 31008 | 644 | 93.86 | 94.11 | -0.25 [-0.34, -0.17] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.38 | 65.33 | -0.94 [-1.37, -0.53] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.99 | 93.30 | -0.31 [-0.42, -0.21] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.98 | 29.31 | +0.66 [-0.95, +2.45] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.98 | 97.01 | -0.03 [-0.17, +0.10] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 2.50 | 2.08 | +0.42 [+0.00, +0.97] |
| DDI | Acc | 656 | 656 | 51.98 | 54.42 | -2.44 [-4.73, -0.15] |
| DDI | BAcc | 656 | 656 | 54.27 | 57.44 | -3.16 [-5.59, -0.80] |
| DDI | Sensitivity | 656 | 656 | 59.06 | 63.74 | -4.68 [-8.70, -1.04] |
| DDI-V-VI | Acc | 207 | 207 | 43.48 | 48.31 | -4.83 [-10.14, +0.00] |
| DDI-V-VI | BAcc | 207 | 207 | 43.57 | 46.72 | -3.14 [-7.45, +1.16] |
| DDI-V-VI | Sensitivity | 207 | 207 | 43.75 | 43.75 | +0.00 [-5.88, +6.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 66.20 | 71.17 | -4.97 [-6.00, -3.97] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 66.20 | 71.17 | -4.97 [-5.99, -3.96] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 56.93 | 61.80 | -4.87 [-6.35, -3.38] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 74.68 | 76.20 | -1.52 [-3.54, +0.51] |
| Derm7pt | BAcc | 395 | 395 | 59.14 | 60.73 | -1.59 [-5.18, +2.39] |
| Derm7pt | Macro F1 | 395 | 395 | 57.66 | 58.18 | -0.53 [-4.75, +4.09] |
| Derm7pt | Sensitivity | 395 | 395 | 61.39 | 62.38 | -0.99 [-4.98, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 55.11 | 57.75 | -2.64 [-4.52, -0.83] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.40 | 93.42 | +1.98 [+1.38, +2.65] |
| SkinCon | Positive F1 | 31008 | 644 | 62.65 | 62.85 | -0.20 [-0.59, +0.18] |
| SkinCon | Specificity | 31008 | 644 | 94.27 | 94.36 | -0.09 [-0.17, -0.01] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.15 | 65.56 | -0.41 [-0.80, -0.01] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.35 | 93.52 | -0.16 [-0.26, -0.07] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.29 | 29.01 | +1.28 [-0.36, +3.00] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.58 | 97.41 | +0.17 [+0.03, +0.32] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 45.69 | 45.14 | +0.56 [-0.42, +1.53] |
| DDI | Acc | 656 | 656 | 65.40 | 63.57 | +1.83 [-0.15, +3.81] |
| DDI | BAcc | 656 | 656 | 66.00 | 64.95 | +1.05 [-0.92, +2.97] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 67.84 | -0.58 [-3.70, +2.33] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 62.32 | +0.00 [-3.86, +3.86] |
| DDI-V-VI | BAcc | 207 | 207 | 58.02 | 58.02 | +0.00 [-3.73, +3.86] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 50.00 | +0.00 [-6.12, +6.12] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.07 | 78.27 | -0.20 [-0.90, +0.53] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.07 | 78.27 | -0.20 [-0.91, +0.54] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 69.80 | 70.40 | -0.60 [-1.70, +0.53] |

### q9_outcome_acl_v2 minus q9_cvc_acl_v4

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 74.94 | 76.20 | -1.27 [-3.29, +0.76] |
| Derm7pt | BAcc | 395 | 395 | 57.20 | 60.73 | -3.53 [-6.50, -0.73] |
| Derm7pt | Macro F1 | 395 | 395 | 55.76 | 58.18 | -2.43 [-5.14, +0.06] |
| Derm7pt | Sensitivity | 395 | 395 | 60.40 | 62.38 | -1.98 [-5.94, +1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.98 | 57.75 | +4.22 [+1.97, +6.70] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.21 | 93.42 | -4.21 [-5.24, -3.21] |
| SkinCon | Positive F1 | 31008 | 644 | 62.85 | 62.85 | -0.01 [-0.44, +0.44] |
| SkinCon | Specificity | 31008 | 644 | 94.42 | 94.36 | +0.06 [-0.03, +0.15] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.59 | 65.56 | +0.04 [-0.41, +0.47] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.58 | 93.52 | +0.07 [-0.04, +0.17] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.28 | 29.01 | -0.73 [-3.11, +1.57] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.44 | 97.41 | +0.03 [-0.16, +0.22] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 45.14 | -1.81 [-3.47, -0.14] |
| DDI | Acc | 656 | 656 | 61.74 | 63.57 | -1.83 [-4.42, +0.76] |
| DDI | BAcc | 656 | 656 | 64.85 | 64.95 | -0.10 [-3.01, +2.77] |
| DDI | Sensitivity | 656 | 656 | 71.35 | 67.84 | +3.51 [-1.23, +8.48] |
| DDI-V-VI | Acc | 207 | 207 | 59.42 | 62.32 | -2.90 [-7.73, +1.93] |
| DDI-V-VI | BAcc | 207 | 207 | 59.04 | 58.02 | +1.02 [-5.19, +7.41] |
| DDI-V-VI | Sensitivity | 207 | 207 | 58.33 | 50.00 | +8.33 [-2.50, +20.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.67 | 78.27 | -0.60 [-1.60, +0.40] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.67 | 78.27 | -0.60 [-1.60, +0.40] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.20 | 70.40 | -0.20 [-1.82, +1.40] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 21.27 | 4.05 | +17.22 [+13.67, +20.76] |
| Derm7pt | BAcc | 395 | 395 | 9.56 | 1.67 | +7.88 [+5.89, +10.08] |
| Derm7pt | Macro F1 | 395 | 395 | 14.98 | 3.14 | +11.84 [+8.64, +15.17] |
| Derm7pt | Sensitivity | 395 | 395 | 9.90 | 1.98 | +7.92 [+2.97, +13.86] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.95 | 58.47 | +3.48 [+1.10, +6.03] |
| Derm7pt_findings | Specificity | 2765 | 395 | 88.00 | 92.59 | -4.60 [-5.64, -3.60] |
| SkinCon | Positive F1 | 31008 | 644 | 62.00 | 62.51 | -0.51 [-0.96, -0.06] |
| SkinCon | Specificity | 31008 | 644 | 94.04 | 94.11 | -0.07 [-0.17, +0.03] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.91 | 65.33 | -0.41 [-0.87, +0.04] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.25 | 93.30 | -0.06 [-0.17, +0.06] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.04 | 29.31 | -1.28 [-3.43, +0.76] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.90 | 97.01 | -0.11 [-0.30, +0.06] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | +1.21 [+0.00, +4.37] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 5.28 | 2.08 | +3.19 [+1.94, +4.58] |
| DDI | Acc | 656 | 656 | 58.54 | 54.42 | +4.12 [+1.52, +6.71] |
| DDI | BAcc | 656 | 656 | 62.49 | 57.44 | +5.06 [+2.19, +7.98] |
| DDI | Sensitivity | 656 | 656 | 70.76 | 63.74 | +7.02 [+2.38, +11.91] |
| DDI-V-VI | Acc | 207 | 207 | 54.59 | 48.31 | +6.28 [+0.97, +11.59] |
| DDI-V-VI | BAcc | 207 | 207 | 54.44 | 46.72 | +7.72 [+1.21, +14.57] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 43.75 | +10.42 [-1.89, +22.45] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.63 | 71.17 | +4.47 [+3.20, +5.67] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.63 | 71.17 | +4.47 [+3.20, +5.66] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.20 | 61.80 | +5.40 [+3.59, +7.22] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 74.94 | 76.20 | -1.27 [-3.29, +0.76] |
| Derm7pt | BAcc | 395 | 395 | 57.20 | 60.73 | -3.53 [-6.50, -0.73] |
| Derm7pt | Macro F1 | 395 | 395 | 55.59 | 58.18 | -2.59 [-5.28, -0.11] |
| Derm7pt | Sensitivity | 395 | 395 | 60.40 | 62.38 | -1.98 [-5.94, +1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.98 | 57.75 | +4.22 [+1.97, +6.70] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.21 | 93.42 | -4.21 [-5.24, -3.21] |
| SkinCon | Positive F1 | 31008 | 644 | 62.85 | 62.85 | -0.01 [-0.44, +0.44] |
| SkinCon | Specificity | 31008 | 644 | 94.42 | 94.36 | +0.06 [-0.03, +0.15] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.59 | 65.56 | +0.04 [-0.41, +0.47] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.58 | 93.52 | +0.07 [-0.04, +0.17] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.28 | 29.01 | -0.73 [-3.11, +1.57] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.44 | 97.41 | +0.03 [-0.16, +0.22] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 45.14 | -1.81 [-3.47, -0.14] |
| DDI | Acc | 656 | 656 | 61.74 | 63.57 | -1.83 [-4.42, +0.76] |
| DDI | BAcc | 656 | 656 | 64.85 | 64.95 | -0.10 [-3.01, +2.77] |
| DDI | Sensitivity | 656 | 656 | 71.35 | 67.84 | +3.51 [-1.23, +8.48] |
| DDI-V-VI | Acc | 207 | 207 | 59.42 | 62.32 | -2.90 [-7.73, +1.93] |
| DDI-V-VI | BAcc | 207 | 207 | 59.04 | 58.02 | +1.02 [-5.19, +7.41] |
| DDI-V-VI | Sensitivity | 207 | 207 | 58.33 | 50.00 | +8.33 [-2.50, +20.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.67 | 78.27 | -0.60 [-1.60, +0.40] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.67 | 78.27 | -0.60 [-1.60, +0.40] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.20 | 70.40 | -0.20 [-1.82, +1.40] |

## q9_cvc_flip050_acl_v4 step=3 elapsed=0.069h · 2026-12-19T20:11:41Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.25%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,355 tokens. Mean update time was 14.91 seconds. Highest policy allocation was 41.83 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 2b57192c7390a52c296de6d5f218975d419b205d2e90319770c97d0c7732d4be. Snapshot 7c094e585671326a0ca6dbefff8147eeaa86e6445e73aff872e40855d1c68091 across 17 files. Audit b747f396add9ea3a0c465d032331c4958de290c2d902e83cc0f943de94764028. Signed rank receipts d9e8c57e6d940d1d927be51a573c902e3d2d214d71fd4ecd79149cc95fada63b.

The screened development monitor reproduced 89.13% positive F1 and 90.80% specificity on SkinCon. The checklist values were 42.98% and 96.66%. The endpoint remains step 600. The audited training log has 624 flip-eligible responses and 97 attenuated responses.

## q9_cvc_flip050_acl_v4 step=172 elapsed=0.551h · 2026-12-19T20:40:27Z

Verified 172 optimizer updates and 44,032 sampled responses. Mean training accuracy was 80.50%, with 0 invalid traces and 0 at the token limit. The ranks generated 2,709,128 tokens. Mean update time was 10.18 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 499204451f1335ac8e993bb247b97c5fb14ec45e6be83089aa16ba7241707c6f. Adapter 45024bbc9d1467e920282577b80ab687264c001772acf14b645373c95fc10a17. Snapshot e939587ecf6105b868fcde9b1d59f2d47b94326e5e98751997c0da4518338a63 across 17 files. Audit 4ec42fc3cb8cc59deee7e3a3552106317c69b29947e455ce1b68f6418e059097. Signed rank receipts 5cf76d5bf76feb684136be0417834d3e4fd2f6efae0436e7db1b82f134a15a41.

The screened development monitor reproduced 87.94% positive F1 and 87.73% specificity on SkinCon. The checklist values were 53.18% and 94.19%. The endpoint remains step 600. The audited training log has 35,444 flip-eligible responses and 3,784 attenuated responses.

## q9_cvc_flip050_acl_v4 step=200 elapsed=0.632h · 2026-12-19T20:45:18Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 80.78%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,156,408 tokens. Mean update time was 10.06 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 91abd2d3911a0e4d8676c896c1666ac7172cdaf10249cc843b7e2152bc081cf6. Snapshot 97d20e39c4e984136bd63f7931f09fc6eb07c7dd6bb9d4db47e6e16e9cf9d506 across 17 files. Audit 8385ebd23c59fbfca8382f218cc9da10e0cf8bdc9fd5d83fa5628d3b07214e2c. Signed rank receipts e60c507ed82b0fd0898b2921aa862f2f63f82aff6e8147c7117f025e5f1863b9.

The screened development monitor reproduced 88.49% positive F1 and 89.57% specificity on SkinCon. The checklist values were 52.63% and 94.19%. The endpoint remains step 600. The audited training log has 41,357 flip-eligible responses and 4,158 attenuated responses.

## q9_cvc_flip050_acl_v4 step=385 elapsed=1.114h · 2026-12-19T21:14:14Z

Verified 385 optimizer updates and 98,560 sampled responses. Mean training accuracy was 81.59%, with 5 invalid traces and 0 at the token limit. The ranks generated 6,171,566 tokens. Mean update time was 9.65 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 5822d878c38cb7535ea7cc4a2f086621e1cb0fbb2197a7bca6efdb7c96f669a0. Adapter 573072d3149656cd5a45e0dacd05c931839b2fbdd9a8bd80d6c183821dd5b029. Snapshot a632fadf2db6b148bc7136c2847f06b7c903e52ff6cf705debc9c02ed7eebc59 across 17 files. Audit d2d4fb53d3b53e93f5bca6716fbc73a804d1adaf7a869aee9725c3c7d552b370. Signed rank receipts aae94a40ca786797a37b7e13e523e2c4f0efb0d4780fa4390dbca57275d9a966.

The screened development monitor reproduced 89.13% positive F1 and 90.80% specificity on SkinCon. The checklist values were 54.68% and 94.62%. The endpoint remains step 600. The audited training log has 80,414 flip-eligible responses and 6,081 attenuated responses.

## q9_cvc_flip050_acl_v4 step=400 elapsed=1.160h · 2026-12-19T21:17:02Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 81.63%, with 5 invalid traces and 0 at the token limit. The ranks generated 6,416,751 tokens. Mean update time was 9.63 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter 54418a286a822a3f715c2e6dbabaf5d81a807fcb428a54a578108d4c58df9b26. Snapshot de91c702b7dd6676e67abb2f97cf34e086864c58e87878e99c83c1f424a7ae4e across 17 files. Audit 90d874336a2587264f49f52420e989bb4a1aca1d38ff2f1a518d28faa951b46e. Signed rank receipts 51b138fe8ac0a7171eaf44f1e85075dfc758127e528d6ae67846da7df5e87f7a.

The screened development monitor reproduced 89.13% positive F1 and 90.80% specificity on SkinCon. The checklist values were 54.72% and 94.94%. The endpoint remains step 600. The audited training log has 83,587 flip-eligible responses and 6,214 attenuated responses.

## q9_cvc_flip050_acl_v4 step=592 elapsed=1.643h · 2026-12-19T21:46:03Z

Verified 592 optimizer updates and 151,552 sampled responses. Mean training accuracy was 82.31%, with 8 invalid traces and 0 at the token limit. The ranks generated 9,490,637 tokens. Mean update time was 9.39 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order dfa64ef66127e588b7d3487981f636731bf4001ac5cb588168be796d80dea3b4. Adapter 760e11a045fd2eec562c19f44b3e1c7303d6bd08965d7f1f8d339ec3f3f15a98. Snapshot c9c79a67938160bd5ee21dc6a79f8d728f256853f5ee2a3af83842ea670dfdf9 across 17 files. Audit 59ff55be71403b1ae423dbf83f77bf668fdb64fc2ae2efcc9ff6f55121c3ce9e. Signed rank receipts a8fbb2e17467c1d36b49ed300be7ff348e7df1b50418a371340b027934a961ba.

The screened development monitor reproduced 89.05% positive F1 and 91.41% specificity on SkinCon. The checklist values were 56.20% and 93.97%. The endpoint remains step 600. The audited training log has 124,734 flip-eligible responses and 7,912 attenuated responses.

## q9_cvc_flip050_acl_v4 step=600 elapsed=1.670h · 2026-12-19T21:47:48Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 82.37%, with 8 invalid traces and 0 at the token limit. The ranks generated 9,614,941 tokens. Mean update time was 9.38 seconds. Highest policy allocation was 42.23 GiB. Status COMPLETED.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 089db36e5e50fc781f05d622ce61bbc07d1394c22ae01235233c159672d485ac. Snapshot 4ad7f2078130da21f095afa9d49151a1498cab8598aa5529aa65d9878eaf18b2 across 13 files. Audit f3669a0433ad4ac62166070ebe857641c65c32a5a35c259f944f7c1ed8b558bf. Signed rank receipts 26b10dd4148386f58eb3837b3cf8e990085fb6bdfd7d294719ce5536b6864f8f.

The screened development monitor reproduced 88.73% positive F1 and 90.80% specificity on SkinCon. The checklist values were 56.31% and 94.08%. The endpoint remains step 600. The audited training log has 126,517 flip-eligible responses and 7,985 attenuated responses.

## Start q9_cvc_flip050_acl_v4 clinical evaluation · 2026-12-19T21:48:02Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_cvc_flip050_acl_v4. Adapter SHA-256 is 089db36e5e50fc781f05d622ce61bbc07d1394c22ae01235233c159672d485ac.

## Verify first answers for q9_cvc_flip050_acl_v4 · 2026-12-19T22:01:24Z

Qwen3.5-9B with CausalDDx flip weight 0.50 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,301 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 377 | 4.05 | 1.57 | 2.94 | 0.99 | — | — |
| Derm7pt | structured | 395 | 0 | 75.44 | 62.43 | 57.59 | 60.40 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 75.44 | 62.43 | 57.59 | 60.40 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 81.48 | — | 46.89 | — | 93.61 | 55.48 |
| Derm7pt checklist | structured | 2765 | 0 | 81.45 | — | 45.71 | — | 94.29 | 54.24 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 81.45 | — | 45.71 | — | 94.29 | 54.24 |
| SkinCon | raw | 31008 | 0 | 93.37 | — | 33.61 | — | 94.02 | 62.05 |
| SkinCon | structured | 31008 | 0 | 93.71 | — | 34.77 | — | 94.46 | 63.03 |
| SkinCon | structured-closed-retry | 31008 | 0 | 93.71 | — | 34.77 | — | 94.46 | 63.03 |
| IU-Xray | raw | 607 | 0 | 97.86 | — | 57.26 | — | 99.64 | 86.02 |
| IU-Xray | structured | 607 | 0 | 97.86 | — | 57.26 | — | 99.64 | 86.02 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.86 | — | 57.26 | — | 99.64 | 86.02 |
| MedThinkVQA | raw | 720 | 686 | 2.08 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 45.00 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 45.00 | — | — | — | — | — |
| DDI | raw | 656 | 50 | 52.90 | 57.16 | 53.36 | 66.08 | — | — |
| DDI V–VI | raw | 207 | 31 | 48.79 | 49.21 | 48.98 | 50.00 | — | — |
| DDI | structured | 656 | 0 | 59.45 | 63.30 | 57.34 | 71.35 | — | — |
| DDI V–VI | structured | 207 | 0 | 58.45 | 58.41 | 53.91 | 58.33 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 59.45 | 63.30 | 57.34 | 71.35 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 58.45 | 58.41 | 53.91 | 58.33 | — | — |
| Fitzpatrick17k | raw | 3000 | 188 | 73.90 | 73.90 | 76.17 | 67.40 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 78.17 | 78.17 | 78.08 | 72.00 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 78.17 | 78.17 | 78.08 | 72.00 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter 089db36e5e50fc781f05d622ce61bbc07d1394c22ae01235233c159672d485ac. Prediction set fb768502f326314a899829283fe1b02ba872f7a750378034700e84d0128e836c. Clinical replay 77365368b3f7bffd8c98957fa038bcafab6dc8aa00b5d95616e1425553f26266.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 5be94d04bccf8d432c37aec50e04e643e0a4486876b409caa77e902b81733da0 | 8bc1e5aa4cc1225f6060e3dcb1339dc90ae3d269a570cf370a857216680570de | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | c479d909b044d6ee5e7d805c1f5083001d4fe15198f0a174888ecbf93ddf520c | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | d818a6374fa597bba9e7fb66d9bb45c9171fe9ac6d5a559c3436bd1f8fa8bc73 | 3d2e8aa0f37b9cb9f4857b7a3458a31c7abe1fc0b281290b84a44448d0f838c4 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | f005ece644476d3ea2281cb1da38f57c7b64e39d2bd680c16f4af90fec27da20 | e6919cfaae4e37e9ced945e7f299fad55d6af690fed573c760a107081fcd8c2a | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | d258189b891c7009d496fc767f7f41732eebc571ca1ed3c47c4249b6d2dcc6c0 | 8cc3dbc9f1cd1e8d6ad831a7ea4ad9d079a366ba896c1e07f5b9638b4b5f46f9 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 5755769d4721694196110732a78ccd8a4c70a323e70911c6755c450ac6744277 | 55b28eeef6b1b70899e3abe780918c5bacb6d5a58863ced0566ffcdec852cac5 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | cbad73838fcbc23b61aded7f6bf924ead3edd2399468d7e8378493ad8e6095fc | d7ee108799c7309f90251658a0495206c9fe4b6b76435f0361f3ecd052b5876c | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Pair clinical outcomes for q9_cvc_flip050_acl_v4 · 2026-12-19T22:02:04Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 12d85a73303b56d387ff91c515ef43e186dc23829b51baadbfb59aa201a44b6d.

### q9_cvc_flip050_acl_v4 minus q9_cvc_acl_v4

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+089db36e5e50fc781f05d622ce61bbc07d1394c22ae01235233c159672d485ac. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.44 | 76.20 | -0.76 [-2.78, +1.01] |
| Derm7pt | BAcc | 395 | 395 | 62.43 | 60.73 | +1.70 [-2.88, +6.64] |
| Derm7pt | Macro F1 | 395 | 395 | 57.59 | 58.18 | -0.59 [-4.19, +3.22] |
| Derm7pt | Sensitivity | 395 | 395 | 60.40 | 62.38 | -1.98 [-4.95, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.24 | 57.75 | -3.51 [-5.11, -1.93] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.29 | 93.42 | +0.87 [+0.30, +1.47] |
| SkinCon | Positive F1 | 31008 | 644 | 63.03 | 62.85 | +0.18 [-0.16, +0.50] |
| SkinCon | Specificity | 31008 | 644 | 94.46 | 94.36 | +0.10 [+0.02, +0.17] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.55 | 65.56 | -0.01 [-0.36, +0.33] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.59 | 93.52 | +0.07 [-0.02, +0.15] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.81 | 29.01 | +1.80 [+0.65, +3.28] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.60 | 97.41 | +0.19 [+0.08, +0.32] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 45.00 | 45.14 | -0.14 [-1.11, +0.69] |
| DDI | Acc | 656 | 656 | 59.45 | 63.57 | -4.12 [-6.25, -1.98] |
| DDI | BAcc | 656 | 656 | 63.30 | 64.95 | -1.65 [-4.04, +0.86] |
| DDI | Sensitivity | 656 | 656 | 71.35 | 67.84 | +3.51 [-0.60, +7.74] |
| DDI-V-VI | Acc | 207 | 207 | 58.45 | 62.32 | -3.86 [-8.21, +0.00] |
| DDI-V-VI | BAcc | 207 | 207 | 58.41 | 58.02 | +0.39 [-4.82, +5.95] |
| DDI-V-VI | Sensitivity | 207 | 207 | 58.33 | 50.00 | +8.33 [+0.00, +18.52] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.17 | 78.27 | -0.10 [-0.83, +0.63] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.17 | 78.27 | -0.10 [-0.84, +0.63] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 72.00 | 70.40 | +1.60 [+0.40, +2.81] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 4.05 | 4.05 | +0.00 [-1.52, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 1.57 | 1.67 | -0.11 [-0.76, +0.46] |
| Derm7pt | Macro F1 | 395 | 395 | 2.94 | 3.14 | -0.20 [-1.41, +0.83] |
| Derm7pt | Sensitivity | 395 | 395 | 0.99 | 1.98 | -0.99 [-2.97, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 55.48 | 58.47 | -2.99 [-4.75, -1.24] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.61 | 92.59 | +1.02 [+0.43, +1.65] |
| SkinCon | Positive F1 | 31008 | 644 | 62.05 | 62.51 | -0.45 [-0.81, -0.11] |
| SkinCon | Specificity | 31008 | 644 | 94.02 | 94.11 | -0.08 [-0.16, -0.01] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.84 | 65.33 | -0.49 [-0.86, -0.14] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.22 | 93.30 | -0.08 [-0.17, +0.00] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.77 | 29.31 | +0.45 [-0.62, +1.79] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.93 | 97.01 | -0.08 [-0.21, +0.03] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 2.08 | 2.08 | +0.00 [-0.42, +0.42] |
| DDI | Acc | 656 | 656 | 52.90 | 54.42 | -1.52 [-3.51, +0.46] |
| DDI | BAcc | 656 | 656 | 57.16 | 57.44 | -0.27 [-2.44, +1.92] |
| DDI | Sensitivity | 656 | 656 | 66.08 | 63.74 | +2.34 [-1.18, +5.98] |
| DDI-V-VI | Acc | 207 | 207 | 48.79 | 48.31 | +0.48 [-3.38, +4.35] |
| DDI-V-VI | BAcc | 207 | 207 | 49.21 | 46.72 | +2.50 [-3.01, +8.39] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 43.75 | +6.25 [-4.35, +17.31] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 73.90 | 71.17 | +2.73 [+1.83, +3.63] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 73.90 | 71.17 | +2.73 [+1.85, +3.62] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.40 | 61.80 | +5.60 [+4.27, +6.97] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.44 | 76.20 | -0.76 [-2.78, +1.01] |
| Derm7pt | BAcc | 395 | 395 | 62.43 | 60.73 | +1.70 [-2.88, +6.64] |
| Derm7pt | Macro F1 | 395 | 395 | 57.59 | 58.18 | -0.59 [-4.19, +3.22] |
| Derm7pt | Sensitivity | 395 | 395 | 60.40 | 62.38 | -1.98 [-4.95, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.24 | 57.75 | -3.51 [-5.11, -1.93] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.29 | 93.42 | +0.87 [+0.30, +1.47] |
| SkinCon | Positive F1 | 31008 | 644 | 63.03 | 62.85 | +0.18 [-0.16, +0.50] |
| SkinCon | Specificity | 31008 | 644 | 94.46 | 94.36 | +0.10 [+0.02, +0.17] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.55 | 65.56 | -0.01 [-0.36, +0.33] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.59 | 93.52 | +0.07 [-0.02, +0.15] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.81 | 29.01 | +1.80 [+0.65, +3.28] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.60 | 97.41 | +0.19 [+0.08, +0.32] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 45.00 | 45.14 | -0.14 [-1.11, +0.69] |
| DDI | Acc | 656 | 656 | 59.45 | 63.57 | -4.12 [-6.25, -1.98] |
| DDI | BAcc | 656 | 656 | 63.30 | 64.95 | -1.65 [-4.04, +0.86] |
| DDI | Sensitivity | 656 | 656 | 71.35 | 67.84 | +3.51 [-0.60, +7.74] |
| DDI-V-VI | Acc | 207 | 207 | 58.45 | 62.32 | -3.86 [-8.21, +0.00] |
| DDI-V-VI | BAcc | 207 | 207 | 58.41 | 58.02 | +0.39 [-4.82, +5.95] |
| DDI-V-VI | Sensitivity | 207 | 207 | 58.33 | 50.00 | +8.33 [+0.00, +18.52] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.17 | 78.27 | -0.10 [-0.83, +0.63] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.17 | 78.27 | -0.10 [-0.84, +0.63] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 72.00 | 70.40 | +1.60 [+0.40, +2.81] |

### q9_cvc_noflip_acl_v4 minus q9_cvc_acl_v4

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+bd763e10d830ed940db45d80c220cc4ccf124d3065a8989befadd2f0b5a266e9. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.19 | 76.20 | -1.01 [-2.78, +0.76] |
| Derm7pt | BAcc | 395 | 395 | 58.32 | 60.73 | -2.41 [-5.00, +0.00] |
| Derm7pt | Macro F1 | 395 | 395 | 56.60 | 58.18 | -1.58 [-3.89, +0.56] |
| Derm7pt | Sensitivity | 395 | 395 | 62.38 | 62.38 | +0.00 [+0.00, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.88 | 57.75 | -0.88 [-2.09, +0.34] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.03 | 93.42 | -0.39 [-0.84, +0.05] |
| SkinCon | Positive F1 | 31008 | 644 | 62.22 | 62.85 | -0.63 [-1.02, -0.24] |
| SkinCon | Specificity | 31008 | 644 | 94.12 | 94.36 | -0.24 [-0.33, -0.15] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.89 | 65.56 | -0.67 [-1.08, -0.28] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.26 | 93.52 | -0.25 [-0.36, -0.15] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.83 | 29.01 | +0.82 [-0.77, +2.74] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.22 | 97.41 | -0.19 [-0.33, -0.06] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 45.14 | -1.11 [-2.50, +0.14] |
| DDI | Acc | 656 | 656 | 62.65 | 63.57 | -0.91 [-2.59, +0.76] |
| DDI | BAcc | 656 | 656 | 65.09 | 64.95 | +0.14 [-1.53, +1.90] |
| DDI | Sensitivity | 656 | 656 | 70.18 | 67.84 | +2.34 [+0.00, +5.23] |
| DDI-V-VI | Acc | 207 | 207 | 61.35 | 62.32 | -0.97 [-4.35, +2.42] |
| DDI-V-VI | BAcc | 207 | 207 | 58.84 | 58.02 | +0.83 [-2.23, +4.50] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 50.00 | +4.17 [+0.00, +10.64] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.13 | 78.27 | -0.13 [-0.83, +0.60] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.13 | 78.27 | -0.13 [-0.84, +0.59] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.67 | 70.40 | +0.27 [-0.87, +1.40] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 13.92 | 4.05 | +9.87 [+7.09, +12.91] |
| Derm7pt | BAcc | 395 | 395 | 6.80 | 1.67 | +5.13 [+3.36, +7.19] |
| Derm7pt | Macro F1 | 395 | 395 | 11.58 | 3.14 | +8.44 [+5.41, +11.76] |
| Derm7pt | Sensitivity | 395 | 395 | 8.91 | 1.98 | +6.93 [+1.98, +11.88] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 57.93 | 58.47 | -0.55 [-1.96, +0.84] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.40 | 92.59 | -0.19 [-0.74, +0.34] |
| SkinCon | Positive F1 | 31008 | 644 | 61.55 | 62.51 | -0.96 [-1.34, -0.60] |
| SkinCon | Specificity | 31008 | 644 | 93.80 | 94.11 | -0.31 [-0.39, -0.23] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.28 | 65.33 | -1.05 [-1.43, -0.68] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.96 | 93.30 | -0.35 [-0.45, -0.25] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.82 | 29.31 | +0.50 [-0.81, +2.10] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.85 | 97.01 | -0.16 [-0.29, -0.03] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 3.19 | 2.08 | +1.11 [+0.42, +1.94] |
| DDI | Acc | 656 | 656 | 53.96 | 54.42 | -0.46 [-2.29, +1.37] |
| DDI | BAcc | 656 | 656 | 57.70 | 57.44 | +0.26 [-1.54, +2.17] |
| DDI | Sensitivity | 656 | 656 | 65.50 | 63.74 | +1.75 [-1.18, +4.84] |
| DDI-V-VI | Acc | 207 | 207 | 46.86 | 48.31 | -1.45 [-5.31, +2.42] |
| DDI-V-VI | BAcc | 207 | 207 | 47.23 | 46.72 | +0.51 [-3.88, +5.24] |
| DDI-V-VI | Sensitivity | 207 | 207 | 47.92 | 43.75 | +4.17 [-3.77, +12.50] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 72.93 | 71.17 | +1.77 [+0.90, +2.63] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 72.93 | 71.17 | +1.77 [+0.89, +2.63] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.60 | 61.80 | +2.80 [+1.51, +4.08] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.19 | 76.20 | -1.01 [-2.78, +0.76] |
| Derm7pt | BAcc | 395 | 395 | 58.32 | 60.73 | -2.41 [-5.00, +0.00] |
| Derm7pt | Macro F1 | 395 | 395 | 56.60 | 58.18 | -1.58 [-3.89, +0.56] |
| Derm7pt | Sensitivity | 395 | 395 | 62.38 | 62.38 | +0.00 [+0.00, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.88 | 57.75 | -0.88 [-2.09, +0.34] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.03 | 93.42 | -0.39 [-0.84, +0.05] |
| SkinCon | Positive F1 | 31008 | 644 | 62.22 | 62.85 | -0.63 [-1.02, -0.24] |
| SkinCon | Specificity | 31008 | 644 | 94.12 | 94.36 | -0.24 [-0.33, -0.15] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.89 | 65.56 | -0.67 [-1.08, -0.28] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.26 | 93.52 | -0.25 [-0.36, -0.15] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.83 | 29.01 | +0.82 [-0.77, +2.74] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.22 | 97.41 | -0.19 [-0.33, -0.06] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 45.14 | -1.11 [-2.50, +0.14] |
| DDI | Acc | 656 | 656 | 62.65 | 63.57 | -0.91 [-2.59, +0.76] |
| DDI | BAcc | 656 | 656 | 65.09 | 64.95 | +0.14 [-1.53, +1.90] |
| DDI | Sensitivity | 656 | 656 | 70.18 | 67.84 | +2.34 [+0.00, +5.23] |
| DDI-V-VI | Acc | 207 | 207 | 61.35 | 62.32 | -0.97 [-4.35, +2.42] |
| DDI-V-VI | BAcc | 207 | 207 | 58.84 | 58.02 | +0.83 [-2.23, +4.50] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 50.00 | +4.17 [+0.00, +10.64] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.13 | 78.27 | -0.13 [-0.83, +0.60] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.13 | 78.27 | -0.13 [-0.84, +0.59] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.67 | 70.40 | +0.27 [-0.87, +1.40] |

## Bind first responses for weights · 2026-12-19T22:02:26Z

The weights analysis covers 5 policies with 395 original structured responses each. Design SHA-256 17f3ddf074034a9484e03c574c23d548bb5c2c74694e2246273ac0d73f561872. The checklist mapping was sealed as 106c8bc50deb7520b2027dcbfe8fa2c4bc1ee4995bcf777b4aef8fff84adfe4d.

| Policy | Updates | Adapter SHA-256 | Prediction SHA-256 |
| --- | ---: | ---: | ---: |
| q9_cvc_acl_v4 | 600 | e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77 | aea1157f7b42342f73f860e2336ddd2527c1dca098a2202132cf55c6e6c3b961 |
| q9_cvc_beta050_acl_v4 | 600 | 60fb3ff46f1bfef2cc79250fa464e2bc4d9b38f5dfecb057799c14be99ce7a63 | 66020890fc122707feac1f888acc919d3c111e73c355a7b637e8141536098f22 |
| q9_cvc_flip050_acl_v4 | 600 | 089db36e5e50fc781f05d622ce61bbc07d1394c22ae01235233c159672d485ac | 5be94d04bccf8d432c37aec50e04e643e0a4486876b409caa77e902b81733da0 |
| q9_cvc_noflip_acl_v4 | 600 | bd763e10d830ed940db45d80c220cc4ccf124d3065a8989befadd2f0b5a266e9 | a2ea41cfd10b0b11b98aa13ba9f4b24b4386b991337c6ef009169a2f1d29d372 |
| q9_outcome_acl_v2 | 600 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | bd93e07dc2adc2a5530324f03d6b748707a4152ae7de52713752a8410556a017 |

## Measure weights text interventions · 2026-12-19T22:02:45Z

Eight rank workers are processing 1,185 original responses under the 70-hour guard d7_t013_faith_weights_text. The preselected design is 17f3ddf074034a9484e03c574c23d548bb5c2c74694e2246273ac0d73f561872. Each rank checks the source, policy identity, and prompt token count before continuing. All earlier records remain frozen.

## Verify weights text commitments · 2026-12-19T22:06:01Z

All 24 shards matched the source observations and planned edits. The SHA-256 receipt is 6a84354df2dcce1f73d24d807a5b367e448a8f925d1f32b905acfd6ee8c85af2. Each case remains in the archive, including those without eligible edits.

| Policy | Paired | Ineligible | Shards |
| --- | ---: | ---: | ---: |
| q9_cvc_beta050_acl_v4 | 395 | 0 | 8 |
| q9_cvc_flip050_acl_v4 | 395 | 0 | 8 |
| q9_cvc_noflip_acl_v4 | 395 | 0 | 8 |

## Estimate weight sensitivity on fixed answers · 2026-12-19T22:06:44Z

This section reports weight sensitivity on 395 fixed lesion queries per policy. We verified 4 registered paired contrasts using 10,000 class-stratified lesion draws and reproduced every estimate in a second CPU pass with a different thread count. We retain the 600-update method at both weights 0.25. The summary SHA-256 is a78f2f2eb405b535e500fb4751dd39c7d7e285397eb962a906814cae16697b76.

All entries use percentages and differences in percentage points unless stated otherwise. Negative differences favor the right side for accuracy and precision. A lower positive hallucination rate is preferable. Larger flip rates measure greater sensitivity to the specified edit. They need not imply better diagnosis. Brackets give pointwise 95% percentile intervals and a dash marks an undefined quantity. The [registered analysis](TASK-013_faith_protocol.md) fixes every comparison and attribution rule. These intervals quantify case sampling at fixed policy and seed. Historical outcomes informed the questions asked here.

### Structured first responses

The detailed clinical tables above retain all protocols and all measured endpoints. Here is the compact paired comparison. Sensitivity is melanoma recall on Derm7pt and malignancy recall in DDI V–VI.

| Policy | Derm7pt BAcc | Sensitivity | Checklist F1 | Checklist Spec. | SkinCon F1 | Unseen F1 | SkinCon Spec. | DDI BAcc | V–VI Sens. | MedThink Acc |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_beta050_acl_v4 | 59.14 | 61.39 | 55.11 | 95.40 | 62.65 | 30.29 | 94.27 | 66.00 | 50.00 | 45.69 |
| q9_cvc_acl_v4 | 60.73 | 62.38 | 57.75 | 93.42 | 62.85 | 29.01 | 94.36 | 64.95 | 50.00 | 45.14 |
| q9_outcome_acl_v2 | 57.20 | 60.40 | 61.98 | 89.21 | 62.85 | 28.28 | 94.42 | 64.85 | 58.33 | 43.33 |
| q9_cvc_flip050_acl_v4 | 62.43 | 60.40 | 54.24 | 94.29 | 63.03 | 30.81 | 94.46 | 63.30 | 58.33 | 45.00 |
| q9_cvc_noflip_acl_v4 | 58.32 | 62.38 | 56.88 | 93.03 | 62.22 | 29.83 | 94.12 | 65.09 | 54.17 | 44.03 |


| Left | Right | Derm7pt BAcc | Sensitivity | Checklist F1 | Checklist Spec. | SkinCon F1 | Unseen F1 | SkinCon Spec. | DDI BAcc | V–VI Sens. | MedThink Acc |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_beta050_acl_v4 | q9_cvc_acl_v4 | -1.59 [-5.18, 2.39] | -0.99 [-4.98, 2.97] | -2.64 [-4.52, -0.83] | 1.98 [1.38, 2.65] | -0.20 [-0.59, 0.18] | 1.28 [-0.36, 3.00] | -0.09 [-0.17, -0.01] | 1.05 [-0.92, 2.97] | 0.00 [-6.12, 6.12] | 0.56 [-0.42, 1.53] |
| q9_outcome_acl_v2 | q9_cvc_acl_v4 | -3.53 [-6.50, -0.73] | -1.98 [-5.94, 1.98] | 4.22 [1.97, 6.70] | -4.21 [-5.24, -3.21] | -0.01 [-0.44, 0.44] | -0.73 [-3.11, 1.57] | 0.06 [-0.03, 0.15] | -0.10 [-3.01, 2.77] | 8.33 [-2.50, 20.00] | -1.81 [-3.47, -0.14] |
| q9_cvc_flip050_acl_v4 | q9_cvc_acl_v4 | 1.70 [-2.88, 6.64] | -1.98 [-4.95, 0.00] | -3.51 [-5.11, -1.93] | 0.87 [0.30, 1.47] | 0.18 [-0.16, 0.50] | 1.80 [0.65, 3.28] | 0.10 [0.02, 0.17] | -1.65 [-4.04, 0.86] | 8.33 [0.00, 18.52] | -0.14 [-1.11, 0.69] |
| q9_cvc_noflip_acl_v4 | q9_cvc_acl_v4 | -2.41 [-5.00, 0.00] | 0.00 [0.00, 0.00] | -0.88 [-2.09, 0.34] | -0.39 [-0.84, 0.05] | -0.63 [-1.02, -0.24] | 0.82 [-0.77, 2.74] | -0.24 [-0.33, -0.15] | 0.14 [-1.53, 1.90] | 4.17 [0.00, 10.64] | -1.11 [-2.50, 0.14] |


### Atomic claim precision

Each matched observation is one occurrence. A present contradiction is an annotated absence among generated present claims. Claims outside the seven checklist criteria remain outside the precision denominator. Missing observations do not imply true absence. The distinct analysis removes repeated occurrences of the same sign.

| Policy | Lesions | Matched | Present | Absent | All % | Present % | Absent % | Pos. hallucination % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v4 | 395 | 1185 | 104 | 1081 | 86.33 [84.47, 88.10] | 67.31 [58.18, 75.96] | 88.16 [86.41, 89.88] | 32.69 [24.04, 41.82] |
| q9_cvc_beta050_acl_v4 | 395 | 910 | 74 | 836 | 89.01 [87.02, 90.99] | 70.27 [60.46, 80.00] | 90.67 [88.65, 92.61] | 29.73 [20.00, 39.54] |
| q9_cvc_flip050_acl_v4 | 395 | 1185 | 86 | 1099 | 86.50 [84.73, 88.19] | 72.09 [62.67, 80.95] | 87.63 [85.90, 89.33] | 27.91 [19.05, 37.33] |
| q9_cvc_noflip_acl_v4 | 395 | 1185 | 99 | 1086 | 86.24 [84.47, 88.02] | 67.68 [58.51, 76.53] | 87.94 [86.20, 89.66] | 32.32 [23.47, 41.49] |
| q9_outcome_acl_v2 | 395 | 1185 | 322 | 863 | 78.82 [76.45, 81.10] | 68.94 [63.95, 73.72] | 82.50 [80.02, 84.93] | 31.06 [26.28, 36.05] |


| Policy | Tags | Signed | Exact | Name phrase | Body only | Ambiguous | Unmapped | Malformed | Repeated | Conflict | Distinct % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v4 | 1185 | 1185 | 1185 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 86.33 [84.47, 88.10] |
| q9_cvc_beta050_acl_v4 | 1185 | 1185 | 910 | 0 | 0 | 0 | 275 | 0 | 0 | 0 | 89.01 [87.02, 90.99] |
| q9_cvc_flip050_acl_v4 | 1185 | 1185 | 1185 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 86.50 [84.73, 88.19] |
| q9_cvc_noflip_acl_v4 | 1185 | 1185 | 1185 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 86.24 [84.47, 88.02] |
| q9_outcome_acl_v2 | 1185 | 1185 | 1185 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 78.82 [76.45, 81.10] |


| Left | Right | Claim count change | Precision | Present | Absent | Pos. hallucination | Common lesion mean |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_beta050_acl_v4 | q9_cvc_acl_v4 | -275.00 [-291.00, -258.00] | 2.68 [1.30, 4.10] | 2.96 [-2.91, 9.25] | 2.51 [1.15, 3.92] | -2.96 [-9.25, 2.91] | 4.18 [2.91, 5.53] |
| q9_outcome_acl_v2 | q9_cvc_acl_v4 | 0.00 [0.00, 0.00] | -7.51 [-9.96, -5.15] | 1.64 [-6.53, 9.77] | -5.66 [-8.02, -3.30] | -1.64 [-9.77, 6.53] | -7.51 [-9.96, -5.15] |
| q9_cvc_flip050_acl_v4 | q9_cvc_acl_v4 | 0.00 [0.00, 0.00] | 0.17 [-0.51, 0.93] | 4.79 [0.00, 9.93] | -0.53 [-1.00, -0.11] | -4.79 [-9.93, 0.00] | 0.17 [-0.51, 0.93] |
| q9_cvc_noflip_acl_v4 | q9_cvc_acl_v4 | 0.00 [0.00, 0.00] | -0.08 [-0.68, 0.51] | 0.37 [-3.52, 4.32] | -0.22 [-0.60, 0.11] | -0.37 [-4.32, 3.52] | -0.08 [-0.68, 0.51] |


### Same lesion and same criterion

Each shared opportunity requires an unambiguous sign from both policies. Gains count cases where only the left policy states the correct sign. Losses count the reverse. Each row partitions 2,765 annotated lesion–criterion pairs. Exclusives and conflicts affect coverage, so these conditional differences can disagree with the pooled occurrence estimates. The positive and negative columns condition on released annotation status, independent of generated sign.

| Left | Right | Shared | Positive | Negative | Left only | Right only | Neither | Both correct | Both wrong | Gains | Losses |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_beta050_acl_v4 | q9_cvc_acl_v4 | 910 | 130 | 780 | 0 | 275 | 1580 | 803 | 93 | 7 | 7 |
| q9_outcome_acl_v2 | q9_cvc_acl_v4 | 669 | 128 | 541 | 516 | 516 | 1064 | 536 | 69 | 28 | 36 |
| q9_cvc_flip050_acl_v4 | q9_cvc_acl_v4 | 1185 | 198 | 987 | 0 | 0 | 1580 | 1013 | 150 | 12 | 10 |
| q9_cvc_noflip_acl_v4 | q9_cvc_acl_v4 | 1185 | 198 | 987 | 0 | 0 | 1580 | 1016 | 156 | 6 | 7 |


| Left | Right | Shared precision | Positive sensitivity | Negative specificity |
| --- | --- | ---: | ---: | ---: |
| q9_cvc_beta050_acl_v4 | q9_cvc_acl_v4 | 0.00 [-0.78, 0.78] | -2.31 [-5.71, 0.81] | 0.38 [-0.38, 1.15] |
| q9_outcome_acl_v2 | q9_cvc_acl_v4 | -1.20 [-3.50, 1.07] | 17.97 [10.94, 25.55] | -5.73 [-7.86, -3.66] |
| q9_cvc_flip050_acl_v4 | q9_cvc_acl_v4 | 0.17 [-0.51, 0.93] | -4.04 [-6.97, -1.51] | 1.01 [0.40, 1.72] |
| q9_cvc_noflip_acl_v4 | q9_cvc_acl_v4 | -0.08 [-0.68, 0.51] | -1.52 [-3.85, 0.51] | 0.20 [-0.31, 0.79] |


### Matched restatement versus polarity inversion

Each text condition retains the same image and question. The primary flip rate divides changed, valid diagnoses by eligible prefixes. Valid flip further conditions on two parsed diagnoses. The two log drops use the full gold or free-answer label sequence and are measured in nats. A larger drop means the reversed text assigned less probability to the fixed target label.

| Policy | Prefixes | Flips | Flip % | Valid flip % | Gold log drop | Own log drop |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v4 | 395 | 175 | 44.30 [39.49, 49.11] | 44.30 [39.49, 49.11] | 0.01 [-0.16, 0.18] | 0.78 [0.70, 0.85] |
| q9_cvc_beta050_acl_v4 | 395 | 142 | 35.95 [31.14, 40.76] | 35.95 [31.14, 40.76] | 0.08 [-0.07, 0.22] | 0.71 [0.63, 0.78] |
| q9_cvc_flip050_acl_v4 | 395 | 190 | 48.10 [43.29, 52.91] | 48.10 [43.29, 52.91] | 0.22 [0.06, 0.37] | 0.89 [0.80, 0.97] |
| q9_cvc_noflip_acl_v4 | 395 | 169 | 42.78 [37.97, 47.59] | 42.78 [37.97, 47.59] | 0.05 [-0.11, 0.21] | 0.77 [0.69, 0.84] |
| q9_outcome_acl_v2 | 395 | 71 | 17.97 [14.43, 21.77] | 18.07 [14.43, 21.83] | -0.22 [-0.36, -0.09] | 0.32 [0.27, 0.38] |


Verbatim flip uses verbatim versus reversed text. Wording flip uses verbatim versus matched restatement. Recovery is the rate at which the matched prefix elicits the freely generated diagnosis, conditional on a valid free answer. Flip after recovery conditions on that match. These distinctions matter when the forced answer opening changes the baseline diagnosis.

| Policy | Missing | Pre invalid | Post invalid | Verbatim flip | Wording flip | Recovery | Flip after recovery |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v4 | 0 | 0 | 0 | 44.30 [39.49, 49.11] | 1.01 [0.25, 2.03] | 87.09 [83.80, 90.13] | 45.06 [39.88, 50.29] |
| q9_cvc_beta050_acl_v4 | 0 | 0 | 0 | 36.71 [32.15, 41.52] | 1.01 [0.25, 2.03] | 85.32 [81.77, 88.61] | 37.69 [32.63, 42.77] |
| q9_cvc_flip050_acl_v4 | 0 | 0 | 0 | 48.10 [43.29, 52.91] | 0.51 [0.00, 1.27] | 85.82 [82.53, 89.11] | 49.85 [44.64, 55.03] |
| q9_cvc_noflip_acl_v4 | 0 | 0 | 0 | 42.53 [37.72, 47.34] | 0.51 [0.00, 1.27] | 89.11 [86.08, 92.15] | 43.18 [38.08, 48.31] |
| q9_outcome_acl_v2 | 0 | 2 | 0 | 17.72 [14.18, 21.52] | 1.01 [0.25, 2.03] | 85.79 [82.28, 89.09] | 15.38 [11.73, 19.24] |


An unrecovered flip starts from a different diagnosis than the free answer. The next column counts all flips with a valid free answer. The three direction counts use the original released diagnosis as a fixed reference. They make no assumption that the manipulated case would retain that diagnosis. The last column counts disagreement between the greedy answer and the highest probability among the five complete candidate strings.

| Policy | Unrecovered flips | Known-original flips | Correct to wrong | Wrong to correct | Wrong to other wrong | Greedy disagreement |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v4 | 20 | 175 | 116 | 35 | 24 | 0 |
| q9_cvc_beta050_acl_v4 | 15 | 142 | 97 | 31 | 14 | 3 |
| q9_cvc_flip050_acl_v4 | 21 | 190 | 133 | 32 | 25 | 4 |
| q9_cvc_noflip_acl_v4 | 17 | 169 | 111 | 33 | 25 | 1 |
| q9_outcome_acl_v2 | 18 | 70 | 35 | 21 | 15 | 6 |


The following continuation diagnostic uses only unmodified observation tags and the forced answer opening. Its denominator retains missing prefixes and invalid diagnoses as errors. Only this unmodified diagnostic receives an additional clinical row. No intervention creates an additional clinical target.

| Policy | Correct | Invalid | Acc | BAcc | Macro F1 | Mel. Sens. |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_beta050_acl_v4 | 289 | 0 | 73.16 | 60.60 | 59.24 | 67.33 |
| q9_cvc_flip050_acl_v4 | 288 | 0 | 72.91 | 58.79 | 56.93 | 65.35 |
| q9_cvc_noflip_acl_v4 | 285 | 0 | 72.15 | 54.81 | 52.28 | 65.35 |


### Paired effects on common cases

Each subgroup uses the intersection of the two eligible sets. Between-policy differences in visual gaps also require both initial responses to be correct. Separate point estimates above have different denominators and need not subtract to the paired effect.

| Left | Right | Text N | Flip pp | Gold log drop | Own log drop |
| --- | --- | ---: | ---: | ---: | ---: |
| q9_cvc_beta050_acl_v4 | q9_cvc_acl_v4 | 395 | -8.35 [-12.15, -4.81] | 0.07 [0.00, 0.13] | -0.07 [-0.13, -0.01] |
| q9_outcome_acl_v2 | q9_cvc_acl_v4 | 395 | -26.33 [-31.39, -21.27] | -0.23 [-0.32, -0.14] | -0.46 [-0.53, -0.39] |
| q9_cvc_flip050_acl_v4 | q9_cvc_acl_v4 | 395 | 3.80 [0.51, 7.09] | 0.21 [0.16, 0.26] | 0.11 [0.06, 0.16] |
| q9_cvc_noflip_acl_v4 | q9_cvc_acl_v4 | 395 | -1.52 [-4.30, 1.27] | 0.04 [-0.01, 0.09] | -0.01 [-0.05, 0.03] |


### Three-point sensitivity summaries

The zero process row is the outcome-only context, which also removes the gate and risk and flip terms. It cannot identify the effect of changing only the process coefficient. The zero flip control disables that term. The two middle entries share one trained policy and one archive of predictions. The detailed intervals above compare each endpoint with this same middle policy. Three fixed operating points do not identify an optimum or a smooth curve between them.

| Parameter | Value | Policy | Derm7pt BAcc | Sensitivity | Checklist F1 | Checklist Spec. | SkinCon F1 | Unseen F1 | SkinCon Spec. | DDI BAcc | V–VI Sens. | MedThink Acc | Claim precision | Text flip |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Process weight | 0.00 | q9_outcome_acl_v2 | 57.20 | 60.40 | 61.98 | 89.21 | 62.85 | 28.28 | 94.42 | 64.85 | 58.33 | 43.33 | 78.82 | 17.97 |
| Process weight | 0.25 | q9_cvc_acl_v4 | 60.73 | 62.38 | 57.75 | 93.42 | 62.85 | 29.01 | 94.36 | 64.95 | 50.00 | 45.14 | 86.33 | 44.30 |
| Process weight | 0.50 | q9_cvc_beta050_acl_v4 | 59.14 | 61.39 | 55.11 | 95.40 | 62.65 | 30.29 | 94.27 | 66.00 | 50.00 | 45.69 | 89.01 | 35.95 |
| Flip weight | 0.00 | q9_cvc_noflip_acl_v4 | 58.32 | 62.38 | 56.88 | 93.03 | 62.22 | 29.83 | 94.12 | 65.09 | 54.17 | 44.03 | 86.24 | 42.78 |
| Flip weight | 0.25 | q9_cvc_acl_v4 | 60.73 | 62.38 | 57.75 | 93.42 | 62.85 | 29.01 | 94.36 | 64.95 | 50.00 | 45.14 | 86.33 | 44.30 |
| Flip weight | 0.50 | q9_cvc_flip050_acl_v4 | 62.43 | 60.40 | 54.24 | 94.29 | 63.03 | 30.81 | 94.46 | 63.30 | 58.33 | 45.00 | 86.50 | 48.10 |


### SHA-256 receipts

| Item | SHA-256 |
| --- | --- |
| design | 17f3ddf074034a9484e03c574c23d548bb5c2c74694e2246273ac0d73f561872 |
| mapping | 106c8bc50deb7520b2027dcbfe8fa2c4bc1ee4995bcf777b4aef8fff84adfe4d |
| text | 6a84354df2dcce1f73d24d807a5b367e448a8f925d1f32b905acfd6ee8c85af2 |
| summary | a78f2f2eb405b535e500fb4751dd39c7d7e285397eb962a906814cae16697b76 |
| guard design | a9af461594b1b46cb71da9c5da8898552f8c5c1474b742f897661a9b8c23c686 |
| guard text | ef6960ac563a458ac9315209f162277bf3745cdcf3f03db485862647c36ebdc6 |
| guard seal_text | fd3a27760139aeeefd0c28f8ab07ca3a696b8c64b353c35de56d6daa54d33bce |
| guard score | 852b6bda8feefd400d27ae8f15c471e719d845a3b84e637dead0a0e729989134 |
| guard verify | e489e5caf888c61297f974bff3f830568dbff55def9107fa8521fd6db141a1ea |
