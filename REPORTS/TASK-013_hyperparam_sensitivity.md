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
