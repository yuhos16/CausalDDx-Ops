# TASK-022 · Audit details

## Registered Qwen comparison · 2026-12-22T20:14:48Z

The first run uses the same 2027 prompt stream as the locked method. Direct CF binding remains active while accuracy and format are the only GRPO rewards. The other two policies use the full approved recipe at training seeds 2028 and 2029. The three schedules and per-run settings are pinned before training. No held-out result enters a training decision.

Code revision 548909830416d5af00c156b134fefd32ed2555de. Calibration and sample selection remain frozen. Additional clinical and mechanistic measurements will appear only after their paired checks.

| Frozen comparator | Training history | Step 600 audit |
| --- | ---: | ---: |
| q9_cfbind_g045_v2 | b968009dfe83f09b0d5cc12006b182ccdc188c187f28897557a168fa8a29a0fa | f5bbb1073fa87703aea324632225512e355a72c924ddfb53ad53749dc1199f89 |
| q9_sonly_ont_v2 | d49184976103004ff376b11f7c9bb8cbca4578a29cde3fed30d20ae219c93d73 | 51d028dfa3011ed3f4d072d59ed149704f7e89e8c81391233789d8d356a24760 |

## Verify the outcome-only path and three training streams · 2026-12-22T20:15:46Z

Three 600-update Qwen runs use direct binding at 0.045, a margin of 0.30, the detached intact anchor, Smooth L1 beta 0.25 and a unit loss cap. Gamma and the scalar flip coefficient are zero. Calibration, SFT and FiLM are unchanged. Design digest 64fdd4528bd1346ff134db819002115196adce98569b81bb998710ce376c49d8.

The 38 focused tests verify zero additional process gradient in the first cell, unchanged cited and placebo assignments on fixed trajectories, bitwise binding replay, the comparison graph and sample SD. The ACL regression suite passed 1,905 tests. The 2027 ablation reproduces the locked prompt stream. The other two runs have distinct prompt and rollout draws. Outcome and S-Only Ont comparisons use the 2027 controls in every run. The ablation also has a paired comparison against the full 2027 model. All intervals use 10,000 case resamples.

## Start q9_cfbind_noproc_g045_v2 · 2026-12-22T20:16:06Z

The 70-hour guard registered q9_cfbind_noproc_g045_v2 at 2026-12-22T20:16:04.269693+00:00 with registered training source 548909830416d5af00c156b134fefd32ed2555de. The launch revision is 548909830416d5af00c156b134fefd32ed2555de. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.0, flip coefficient 0.0 and binding coefficient 0.045. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f.

## q9_cfbind_noproc_g045_v2 step=3 elapsed=0.054h · 2026-12-22T20:20:05Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 80.47%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,402 tokens. Mean update time was 18.59 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 5eb79855fd4f4989a1bf9bd2c458c8344bd57851785cc1f47d4b4ef65a3b9664. Snapshot d609ada00f44e1bca0cc20dd320f080edcca0fc8ca4e268a4868c97a08509be2 across 17 files. Audit 18ca91791a41772bc0c44dc30b59f2d588cc9570e531c013d6ffe7e836dfdd4f. Signed rank receipts 8e52f7814f6adcbe0094b559401660821c52347d13eae32d68a43a540b5aad42.

The independent receipt calculation verified 1,269 directed observations, 0 repeated observations, 0 attenuated responses and 321 cited and placebo comparisons. Positive unscaled contrasts occurred on 290 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.133522, mean placebo minus cited log probability 1.035148, active fraction 0.444583, and mean squared placebo drift 0.052063. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 321 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## q9_cfbind_noproc_g045_v2 step=114 elapsed=0.527h · 2026-12-22T20:48:22Z

Verified 114 optimizer updates and 29,184 sampled responses. Mean training accuracy was 79.17%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,726,082 tokens. Mean update time was 15.41 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 88cf86b1c55f7e65f73bedf99377239092a8dc5f406c95baf652a8a396063adb. Adapter 5bfe72dc324b941bed4a799fc021012ef8db58dc909b74b088ed41156164572b. Snapshot 838a2e62001bc191bcf6ca1535620beae28462181c0f1475f7562e0bf9c8e434 across 17 files. Audit 761ed473aa435dbbdcd09091697fb40135c7b102c2a6db6b3f069f5805122873. Signed rank receipts 2b995fc49f2e67bc1ebdd214f6451e02e1e00bdce2e405ec24ef8e0566a68ecd.

The independent receipt calculation verified 46,919 directed observations, 5 repeated observations, 0 attenuated responses and 12,584 cited and placebo comparisons. Positive unscaled contrasts occurred on 11,276 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.113408, mean placebo minus cited log probability 1.786977, active fraction 0.300865, and mean squared placebo drift 0.055956. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 12,584 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## Acknowledge both adapter locks, release A2 and queue TASK-023 · 2026-12-22T20:57:29Z

FEEDBACK/027 locked q9_cfbind_g045_v2 and mg4_cfbind_obs_g015_v3 and released all five paired evaluations. All seven adapter digests and their first-answer records matched. The full 53-test offline suite passed. TASK-022 continues undisturbed. TASK-023 will replicate the three streams on MedGemma with the observation prefix enabled. Cross-specialty inference remains paused.

The starting ledger has CNY 96.67729694 settled, CNY 31.9488 reserved and zero A2 or peak admissions. The CPU lane will use deepseek-flash only in the permitted windows with 11,934 Qwen slots followed by 7,956 MedGemma slots. The Qwen allocation is CNY 75, the combined A2 allocation is CNY 130 under FEEDBACK/027 and the global limit remains CNY 280 including all outstanding charges. The digest list and the authorization are verified again before each part.

The controller had reviewed results on the existing panels before designating the endpoints. The seed analyses are retrospective. The MedGemma fixed-input interval against Outcome includes zero for the overall estimate and both polarity slices. A positive own-diagonal contrast does not establish a positive fixed-input decoder effect.

## Commit the MedGemma A2 frame before opening its request queue · 2026-12-22T21:00:28Z

Both blind evaluation plans cover the same 1,989 cases in five panels. The 7,956 MedGemma request digests and 11,934 Qwen digests are disjoint. The MedGemma lane waits until Qwen has a signed aggregate. No request is repeated for a missing or invalid answer.

## Validate the MedGemma factorial design in isolation · 2026-12-22T21:06:17Z

TASK-023 is queued after the last signed TASK-022 comparison. The tested candidate c6b4af866ed0bece6427f2617c70b5f37e5c917b stays local during TASK-022. The active programs remain at 548909830416d5af00c156b134fefd32ed2555de. The isolated rehearsal rejected early activation and accepted all three commands in sequence after simulated completion.

The four CPU suites passed 1,908, 1,907, 1,907 and 1,907 tests. The non-ACL configurations each skipped one test. All 41 focused tests passed under each of the three study profiles. Synthetic sampled traces verified the precise end of the observation prefix, the masked digest, the zero process increment and the differentiated binding loss. These are software checks. The live queue will independently reconstruct the stored prefixes from training receipts.

The three schedules reproduce the same 1,800 batches as in the Qwen study and have 460,800 distinct rollout draws across seeds within the backbone. The 2027 ablation and the 2028 and 2029 replications preserve their prescribed settings. The archived controls account for 790 first answers, 1,580 intervention records and 32 shards. Seven clinical and six reciprocal visual contrasts are scheduled.

## q9_cfbind_noproc_g045_v2 step=200 elapsed=0.896h · 2026-12-22T21:10:30Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 79.82%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,022,058 tokens. Mean update time was 15.42 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 6136cff23ce7918efc8e3223df69ed21847da5c51f68ccc1803722f6dafe8fa0. Snapshot a88b76609fc019da8b8e3393c753b4db89a3f9ecfff7fcb06125b03aad98ffe3 across 17 files. Audit 9cac79ea65f6fd3ed285ea3cbbac3639c61613e0193c35384f499f7a9e672e64. Signed rank receipts b6907636be658e5b11c0ed18cc4e731abe79d75b71c87dfe7c548b344bdcaa95.

The independent receipt calculation verified 82,131 directed observations, 12 repeated observations, 0 attenuated responses and 22,350 cited and placebo comparisons. Positive unscaled contrasts occurred on 20,092 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.111858, mean placebo minus cited log probability 2.124839, active fraction 0.279402, and mean squared placebo drift 0.107918. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 22,350 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## q9_cfbind_noproc_g045_v2 step=310 elapsed=1.369h · 2026-12-22T21:38:56Z

Verified 310 optimizer updates and 79,360 sampled responses. Mean training accuracy was 80.23%, with 3 invalid traces and 0 at the token limit. The ranks generated 4,687,400 tokens. Mean update time was 15.44 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order dcea6af37701748357791fdb66c43fca66739168d0757dc5954c169ecd77ff1a. Adapter 4b498890f226aaae791cbe1c6fd8f6ad2d673befe9f7e0a25250b6e96770be8d. Snapshot f5f1f4044d0ae7828b8215eb3c0aaf2f19eeed8de91edc0904612cfe72ae15e6 across 17 files. Audit c83b73e3362bd2120dbdf14243a510411f63928b90e1e7a656b46394f31ab05c. Signed rank receipts 0f22d09778570c51471defe40e2d987e35bf55a3762c3538db784819397bbc3d.

The independent receipt calculation verified 127,500 directed observations, 24 repeated observations, 0 attenuated responses and 35,043 cited and placebo comparisons. Positive unscaled contrasts occurred on 31,464 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.113008, mean placebo minus cited log probability 2.637414, active fraction 0.267271, and mean squared placebo drift 0.226066. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 35,043 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## q9_cfbind_noproc_g045_v2 step=400 elapsed=1.759h · 2026-12-22T22:02:28Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 80.76%, with 5 invalid traces and 0 at the token limit. The ranks generated 6,057,688 tokens. Mean update time was 15.47 seconds. Highest policy allocation was 42.61 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter 1482d99ecf324bed159e1f2523ccec286c5a681672c7ef00d6f3d059768254f4. Snapshot 1f4a5b09a4dbe1b2d1fdaa78bbc89e255ea4c545b53375fc7eba19882c136c16 across 17 files. Audit 88c0b8fd89ba05caea2f127dd80ae23d5c75184e1bb15c839eac2e890907a577. Signed rank receipts 1bace5117c3840024e666d8724a1cb857f573855bfa567047a98a398606c9f0a.

The independent receipt calculation verified 165,017 directed observations, 28 repeated observations, 0 attenuated responses and 45,613 cited and placebo comparisons. Positive unscaled contrasts occurred on 40,920 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.115388, mean placebo minus cited log probability 2.973844, active fraction 0.265508, and mean squared placebo drift 0.368234. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 45,613 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## Begin the two MedGemma comparisons under FEEDBACK/027 · 2026-12-22T22:10:23Z

Qwen has a verified aggregate and the ledger contains no MedGemma requests. The next two comparisons cover 7,956 requests. The runner rechecks the time window, both locks and available credit before admission. Previously unsettled transmissions retain their reservations.

## q9_cfbind_noproc_g045_v2 step=511 elapsed=2.235h · 2026-12-22T22:30:59Z

Verified 511 optimizer updates and 130,816 sampled responses. Mean training accuracy was 81.20%, with 5 invalid traces and 0 at the token limit. The ranks generated 7,736,380 tokens. Mean update time was 15.46 seconds. Highest policy allocation was 42.61 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 992ca7c4cdd834144e818356826f66b32c8d0bbff5ccaf5a0d7b44a8b65e2ae9. Adapter 8f7a03476f6c98bb18f6294f9de4ed20da6f3ef4ed9825346e9a53d30bd73f88. Snapshot f7f7263726b386b5b8b66cdc90546cfd5ad4125e4c1f8733d609c2a8186375fc across 17 files. Audit ddb8c6db1eb650945dc838a02d11fec4d880d13f259ccea2503367a59f212804. Signed rank receipts 593dea53e164fd6ed6ca4190704a0ee1a1df236c033534ad78d337b1ead48dbb.

The independent receipt calculation verified 210,700 directed observations, 38 repeated observations, 0 attenuated responses and 58,732 cited and placebo comparisons. Positive unscaled contrasts occurred on 52,710 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.117168, mean placebo minus cited log probability 3.250491, active fraction 0.255945, and mean squared placebo drift 0.508755. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 58,732 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## q9_cfbind_noproc_g045_v2 step=600 elapsed=2.621h · 2026-12-22T22:54:12Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 81.52%, with 5 invalid traces and 0 at the token limit. The ranks generated 9,080,290 tokens. Mean update time was 15.48 seconds. Highest policy allocation was 42.61 GiB. Status COMPLETED.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter b7b028411429505935550c35c1b51a9be23b33c6130c8d6a5765075f96929691. Snapshot 9fb93d08da6c89345cea20f6cc69962cf89aa62ec3a86fdf0fde6891092b092e across 13 files. Audit 7d4ed7db7a1117fd731356c0bb1f822f16e0383505641f9ecebb21bc61b1208f. Signed rank receipts 8e9df83ebfe73fe4f57c43131275e97479a39831844fad590bb28e14554d8124.

The independent receipt calculation verified 247,017 directed observations, 48 repeated observations, 0 attenuated responses and 69,297 cited and placebo comparisons. Positive unscaled contrasts occurred on 62,105 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.117432, mean placebo minus cited log probability 3.486973, active fraction 0.255030, and mean squared placebo drift 0.614383. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 69,297 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## Start q9_cfbind_noproc_g045_v2 clinical evaluation · 2026-12-22T22:54:30Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_cfbind_noproc_g045_v2. Adapter SHA-256 is b7b028411429505935550c35c1b51a9be23b33c6130c8d6a5765075f96929691.

## Start q9_cfbind_noproc_g045_v2 clinical evaluation · 2026-12-22T23:07:29Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_cfbind_noproc_g045_v2. Adapter SHA-256 is b7b028411429505935550c35c1b51a9be23b33c6130c8d6a5765075f96929691.

## Verify first answers for q9_cfbind_noproc_g045_v2 · 2026-12-22T23:20:13Z

Qwen3.5-9B with CF-Bind-Only-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 977 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 239 | 33.16 | 13.14 | 16.57 | 1.98 | — | — |
| Derm7pt | structured | 395 | 0 | 73.42 | 55.91 | 55.16 | 58.42 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 73.42 | 55.91 | 55.16 | 58.42 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 80.61 | — | 55.50 | — | 87.03 | 61.66 |
| Derm7pt checklist | structured | 2765 | 0 | 81.70 | — | 53.12 | — | 89.98 | 61.26 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 81.70 | — | 53.12 | — | 89.98 | 61.26 |
| SkinCon | raw | 31008 | 0 | 92.52 | — | 31.98 | — | 92.93 | 59.98 |
| SkinCon | structured | 31008 | 0 | 93.30 | — | 32.76 | — | 93.94 | 61.92 |
| SkinCon | structured-closed-retry | 31008 | 0 | 93.30 | — | 32.76 | — | 93.94 | 61.92 |
| IU-Xray | raw | 607 | 0 | 98.02 | — | 60.07 | — | 99.28 | 87.76 |
| IU-Xray | structured | 607 | 0 | 98.02 | — | 57.25 | — | 99.46 | 87.50 |
| IU-Xray | structured-closed-retry | 607 | 0 | 98.02 | — | 57.25 | — | 99.46 | 87.50 |
| MedThinkVQA | raw | 720 | 661 | 4.03 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 44.03 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 44.03 | — | — | — | — | — |
| DDI | raw | 656 | 20 | 57.47 | 62.53 | 56.73 | 73.10 | — | — |
| DDI V–VI | raw | 207 | 15 | 51.69 | 51.10 | 49.23 | 50.00 | — | — |
| DDI | structured | 656 | 0 | 61.43 | 64.83 | 59.09 | 71.93 | — | — |
| DDI V–VI | structured | 207 | 0 | 58.45 | 57.68 | 53.59 | 56.25 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 61.43 | 64.83 | 59.09 | 71.93 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 58.45 | 57.68 | 53.59 | 56.25 | — | — |
| Fitzpatrick17k | raw | 3000 | 57 | 76.30 | 76.30 | 76.84 | 67.73 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 76.97 | 76.97 | 76.80 | 68.53 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 76.97 | 76.97 | 76.80 | 68.53 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter b7b028411429505935550c35c1b51a9be23b33c6130c8d6a5765075f96929691. Prediction set 1c7fc64fef42321563b85074a01eb00c32b90135af2a1a71d9246c01f512cd64. Clinical replay d9f4e9b420767c3d7f466cba50eb24fe6d2434ffefe7c66e25c8bee73d06b86c.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 26b1718e7ca1711a9f1e3382eda775fd0c8587b7a47988c04b6abe158b4f2e82 | 8bc1e5aa4cc1225f6060e3dcb1339dc90ae3d269a570cf370a857216680570de | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 4c97eb0dab11dca002fdc832cef04eea2f07d3ba3b42b660a6d5bcab7408a8d0 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 3e1a78a28ce28574ddc3b1ff8b5cf8da636c0e9c647740f71dfc08b307cdb4cb | 3d2e8aa0f37b9cb9f4857b7a3458a31c7abe1fc0b281290b84a44448d0f838c4 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | f28aa5fea1ad3d6309f8b6e566532c0f225400e98e28c98140f99ba17bf6b146 | e6919cfaae4e37e9ced945e7f299fad55d6af690fed573c760a107081fcd8c2a | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | e72c80610779b2e7c04117044b9c3ba845f08df5dc80a22d0ab5278d6205ba28 | 8cc3dbc9f1cd1e8d6ad831a7ea4ad9d079a366ba896c1e07f5b9638b4b5f46f9 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | d26e0b2c8cd1dc863e5e7920fefa2aa42ec6bd3cdad7c28d13345a4aa14cd975 | 55b28eeef6b1b70899e3abe780918c5bacb6d5a58863ced0566ffcdec852cac5 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 0ab6247e417f2bded96b48f6ee33dc26b583cf3ec7fbb2d12ae38c6297bb8417 | d7ee108799c7309f90251658a0495206c9fe4b6b76435f0361f3ecd052b5876c | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Reconcile the two clinical launch records for the 2027 ablation · 2026-12-22T23:20:32Z

Rank 7 failed to open a local rendezvous port before loading the model. The original seven ranks finished 49 shards with 68,518 first responses. The second launch verified and skipped all seven completed ranks. Each of those 49 files still matches its original digest. Rank 7 supplied 9,784 first responses across the seven remaining shards. The final audit covers all 78,302 first responses once.

The repeated start records describe one evaluation with a partial retry. GPU activity dropped during recovery because the completed ranks exited after validation. The preemptible guard remained dormant while the real job held its lock. Training, adapters, sampling settings and metric definitions did not change.

## Start q9_cfbind_g045_s2028 · 2026-12-22T23:20:41Z

The 70-hour guard registered q9_cfbind_g045_s2028 at 2026-12-22T23:20:39.112310+00:00 with registered training source 548909830416d5af00c156b134fefd32ed2555de. The launch revision is 548909830416d5af00c156b134fefd32ed2555de. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2028. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.045. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f.
