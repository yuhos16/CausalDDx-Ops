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

## Pair clinical outcomes for q9_cfbind_noproc_g045_v2 · 2026-12-22T23:21:05Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 c0f0911b2dc9306cba6c124ac67052d9f065ae4230e057857a3188dc28f4059f.

### q9_cfbind_noproc_g045_v2 minus q9_outcome_acl_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+b7b028411429505935550c35c1b51a9be23b33c6130c8d6a5765075f96929691. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.42 | 74.94 | -1.52 [-4.05, +1.01] |
| Derm7pt | BAcc | 395 | 395 | 55.91 | 57.20 | -1.29 [-7.50, +5.08] |
| Derm7pt | Macro F1 | 395 | 395 | 55.16 | 55.76 | -0.59 [-5.89, +4.89] |
| Derm7pt | Sensitivity | 395 | 395 | 58.42 | 60.40 | -1.98 [-7.92, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.26 | 61.98 | -0.72 [-2.64, +1.08] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.98 | 89.21 | +0.77 [-0.14, +1.67] |
| SkinCon | Positive F1 | 31008 | 644 | 61.92 | 62.85 | -0.92 [-1.51, -0.32] |
| SkinCon | Specificity | 31008 | 644 | 93.94 | 94.42 | -0.48 [-0.60, -0.36] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.74 | 65.59 | -0.85 [-1.42, -0.26] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.16 | 93.58 | -0.42 [-0.56, -0.28] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.18 | 28.28 | +1.90 [-1.04, +5.11] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.76 | 97.44 | -0.68 [-0.92, -0.46] |
| IU-Xray | Positive F1 | 607 | 338 | 87.50 | 86.02 | +1.48 [-2.08, +5.86] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 43.33 | +0.69 [+0.00, +1.39] |
| DDI | Acc | 656 | 656 | 61.43 | 61.74 | -0.30 [-2.44, +1.83] |
| DDI | BAcc | 656 | 656 | 64.83 | 64.85 | -0.02 [-2.47, +2.39] |
| DDI | Sensitivity | 656 | 656 | 71.93 | 71.35 | +0.58 [-3.64, +4.62] |
| DDI-V-VI | Acc | 207 | 207 | 58.45 | 59.42 | -0.97 [-5.31, +3.38] |
| DDI-V-VI | BAcc | 207 | 207 | 57.68 | 59.04 | -1.36 [-7.24, +4.63] |
| DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 58.33 | -2.08 [-13.04, +8.89] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.97 | 77.67 | -0.70 [-1.50, +0.10] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.97 | 77.67 | -0.70 [-1.50, +0.09] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.53 | 70.20 | -1.67 [-2.98, -0.34] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 33.16 | 21.27 | +11.90 [+8.35, +15.70] |
| Derm7pt | BAcc | 395 | 395 | 13.14 | 9.56 | +3.58 [+0.90, +6.63] |
| Derm7pt | Macro F1 | 395 | 395 | 16.57 | 14.98 | +1.59 [-2.93, +6.49] |
| Derm7pt | Sensitivity | 395 | 395 | 1.98 | 9.90 | -7.92 [-13.86, -2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.66 | 61.95 | -0.29 [-2.17, +1.66] |
| Derm7pt_findings | Specificity | 2765 | 395 | 87.03 | 88.00 | -0.97 [-1.98, +0.00] |
| SkinCon | Positive F1 | 31008 | 644 | 59.98 | 62.00 | -2.02 [-2.67, -1.38] |
| SkinCon | Specificity | 31008 | 644 | 92.93 | 94.04 | -1.10 [-1.25, -0.95] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.14 | 64.91 | -1.77 [-2.40, -1.15] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.24 | 93.25 | -1.01 [-1.17, -0.84] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.05 | 28.04 | +1.01 [-2.04, +4.16] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.45 | 96.90 | -1.45 [-1.77, -1.14] |
| IU-Xray | Positive F1 | 607 | 338 | 87.76 | 87.23 | +0.52 [-3.62, +4.89] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.64 | -0.36 [-0.92, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 4.03 | 5.28 | -1.25 [-2.08, -0.56] |
| DDI | Acc | 656 | 656 | 57.47 | 58.54 | -1.07 [-3.05, +0.91] |
| DDI | BAcc | 656 | 656 | 62.53 | 62.49 | +0.04 [-2.13, +2.22] |
| DDI | Sensitivity | 656 | 656 | 73.10 | 70.76 | +2.34 [-1.20, +5.95] |
| DDI-V-VI | Acc | 207 | 207 | 51.69 | 54.59 | -2.90 [-7.25, +0.97] |
| DDI-V-VI | BAcc | 207 | 207 | 51.10 | 54.44 | -3.34 [-8.21, +1.09] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 54.17 | -4.17 [-12.82, +3.70] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.30 | 75.63 | +0.67 [-0.17, +1.50] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.30 | 75.63 | +0.67 [-0.16, +1.51] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.73 | 67.20 | +0.53 [-0.74, +1.85] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.42 | 74.94 | -1.52 [-4.05, +1.01] |
| Derm7pt | BAcc | 395 | 395 | 55.91 | 57.20 | -1.29 [-7.50, +5.08] |
| Derm7pt | Macro F1 | 395 | 395 | 55.16 | 55.59 | -0.43 [-5.83, +5.20] |
| Derm7pt | Sensitivity | 395 | 395 | 58.42 | 60.40 | -1.98 [-7.92, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.26 | 61.98 | -0.72 [-2.64, +1.08] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.98 | 89.21 | +0.77 [-0.14, +1.67] |
| SkinCon | Positive F1 | 31008 | 644 | 61.92 | 62.85 | -0.92 [-1.51, -0.32] |
| SkinCon | Specificity | 31008 | 644 | 93.94 | 94.42 | -0.48 [-0.60, -0.36] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.74 | 65.59 | -0.85 [-1.42, -0.26] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.16 | 93.58 | -0.42 [-0.56, -0.28] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.18 | 28.28 | +1.90 [-1.04, +5.11] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.76 | 97.44 | -0.68 [-0.92, -0.46] |
| IU-Xray | Positive F1 | 607 | 338 | 87.50 | 86.02 | +1.48 [-2.08, +5.86] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 43.33 | +0.69 [+0.00, +1.39] |
| DDI | Acc | 656 | 656 | 61.43 | 61.74 | -0.30 [-2.44, +1.83] |
| DDI | BAcc | 656 | 656 | 64.83 | 64.85 | -0.02 [-2.47, +2.39] |
| DDI | Sensitivity | 656 | 656 | 71.93 | 71.35 | +0.58 [-3.64, +4.62] |
| DDI-V-VI | Acc | 207 | 207 | 58.45 | 59.42 | -0.97 [-5.31, +3.38] |
| DDI-V-VI | BAcc | 207 | 207 | 57.68 | 59.04 | -1.36 [-7.24, +4.63] |
| DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 58.33 | -2.08 [-13.04, +8.89] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.97 | 77.67 | -0.70 [-1.50, +0.10] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.97 | 77.67 | -0.70 [-1.50, +0.09] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.53 | 70.20 | -1.67 [-2.98, -0.34] |

### q9_cfbind_noproc_g045_v2 minus q9_sonly_ont_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+b7b028411429505935550c35c1b51a9be23b33c6130c8d6a5765075f96929691. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.42 | 75.95 | -2.53 [-5.57, +0.51] |
| Derm7pt | BAcc | 395 | 395 | 55.91 | 61.58 | -5.67 [-12.17, +0.84] |
| Derm7pt | Macro F1 | 395 | 395 | 55.16 | 58.61 | -3.45 [-9.47, +2.72] |
| Derm7pt | Sensitivity | 395 | 395 | 58.42 | 67.33 | -8.91 [-14.85, -3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.26 | 58.00 | +3.25 [+1.24, +5.39] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.98 | 93.90 | -3.92 [-4.92, -2.99] |
| SkinCon | Positive F1 | 31008 | 644 | 61.92 | 64.52 | -2.60 [-3.34, -1.85] |
| SkinCon | Specificity | 31008 | 644 | 93.94 | 95.30 | -1.36 [-1.51, -1.21] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.74 | 67.13 | -2.39 [-3.12, -1.66] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.16 | 94.50 | -1.34 [-1.51, -1.18] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.18 | 28.57 | +1.61 [-2.46, +5.89] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.76 | 98.17 | -1.42 [-1.72, -1.11] |
| IU-Xray | Positive F1 | 607 | 338 | 87.50 | 86.02 | +1.48 [-2.08, +5.86] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 43.19 | +0.83 [-0.28, +1.94] |
| DDI | Acc | 656 | 656 | 61.43 | 58.99 | +2.44 [-0.15, +5.18] |
| DDI | BAcc | 656 | 656 | 64.83 | 64.13 | +0.70 [-2.36, +3.78] |
| DDI | Sensitivity | 656 | 656 | 71.93 | 74.85 | -2.92 [-8.19, +2.33] |
| DDI-V-VI | Acc | 207 | 207 | 58.45 | 57.97 | +0.48 [-4.83, +5.80] |
| DDI-V-VI | BAcc | 207 | 207 | 57.68 | 61.01 | -3.32 [-10.75, +3.88] |
| DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 66.67 | -10.42 [-24.00, +2.38] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.97 | 78.87 | -1.90 [-2.93, -0.90] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.97 | 78.87 | -1.90 [-2.92, -0.90] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.53 | 74.53 | -6.00 [-7.62, -4.41] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 33.16 | 29.11 | +4.05 [+0.25, +7.85] |
| Derm7pt | BAcc | 395 | 395 | 13.14 | 15.02 | -1.88 [-5.26, +1.53] |
| Derm7pt | Macro F1 | 395 | 395 | 16.57 | 22.31 | -5.74 [-10.67, -0.22] |
| Derm7pt | Sensitivity | 395 | 395 | 1.98 | 26.73 | -24.75 [-33.66, -16.83] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.66 | 57.67 | +3.99 [+1.64, +6.48] |
| Derm7pt_findings | Specificity | 2765 | 395 | 87.03 | 92.98 | -5.95 [-7.05, -4.90] |
| SkinCon | Positive F1 | 31008 | 644 | 59.98 | 64.15 | -4.17 [-4.98, -3.36] |
| SkinCon | Specificity | 31008 | 644 | 92.93 | 94.99 | -2.06 [-2.24, -1.88] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.14 | 66.81 | -3.67 [-4.43, -2.90] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.24 | 94.23 | -1.99 [-2.19, -1.79] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.05 | 30.27 | -1.22 [-5.05, +2.75] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.45 | 97.76 | -2.31 [-2.71, -1.92] |
| IU-Xray | Positive F1 | 607 | 338 | 87.76 | 86.02 | +1.73 [-2.93, +6.78] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.64 | -0.36 [-0.92, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 4.03 | 3.47 | +0.56 [+0.00, +1.25] |
| DDI | Acc | 656 | 656 | 57.47 | 52.90 | +4.57 [+1.98, +7.16] |
| DDI | BAcc | 656 | 656 | 62.53 | 58.30 | +4.23 [+1.42, +7.11] |
| DDI | Sensitivity | 656 | 656 | 73.10 | 69.59 | +3.51 [-1.21, +8.39] |
| DDI-V-VI | Acc | 207 | 207 | 51.69 | 46.86 | +4.83 [-0.48, +10.14] |
| DDI-V-VI | BAcc | 207 | 207 | 51.10 | 49.41 | +1.69 [-4.69, +8.19] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 54.17 | -4.17 [-15.79, +7.27] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.30 | 74.07 | +2.23 [+1.20, +3.27] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.30 | 74.07 | +2.23 [+1.19, +3.27] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.73 | 68.13 | -0.40 [-2.02, +1.21] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.42 | 75.95 | -2.53 [-5.57, +0.51] |
| Derm7pt | BAcc | 395 | 395 | 55.91 | 61.58 | -5.67 [-12.17, +0.84] |
| Derm7pt | Macro F1 | 395 | 395 | 55.16 | 58.61 | -3.45 [-9.47, +2.72] |
| Derm7pt | Sensitivity | 395 | 395 | 58.42 | 67.33 | -8.91 [-14.85, -3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.26 | 58.00 | +3.25 [+1.24, +5.39] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.98 | 93.90 | -3.92 [-4.92, -2.99] |
| SkinCon | Positive F1 | 31008 | 644 | 61.92 | 64.52 | -2.60 [-3.34, -1.85] |
| SkinCon | Specificity | 31008 | 644 | 93.94 | 95.30 | -1.36 [-1.51, -1.21] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.74 | 67.13 | -2.39 [-3.12, -1.66] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.16 | 94.50 | -1.34 [-1.51, -1.18] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.18 | 28.57 | +1.61 [-2.46, +5.89] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.76 | 98.17 | -1.42 [-1.72, -1.11] |
| IU-Xray | Positive F1 | 607 | 338 | 87.50 | 86.02 | +1.48 [-2.08, +5.86] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 43.19 | +0.83 [-0.28, +1.94] |
| DDI | Acc | 656 | 656 | 61.43 | 58.99 | +2.44 [-0.15, +5.18] |
| DDI | BAcc | 656 | 656 | 64.83 | 64.13 | +0.70 [-2.36, +3.78] |
| DDI | Sensitivity | 656 | 656 | 71.93 | 74.85 | -2.92 [-8.19, +2.33] |
| DDI-V-VI | Acc | 207 | 207 | 58.45 | 57.97 | +0.48 [-4.83, +5.80] |
| DDI-V-VI | BAcc | 207 | 207 | 57.68 | 61.01 | -3.32 [-10.75, +3.88] |
| DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 66.67 | -10.42 [-24.00, +2.38] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.97 | 78.87 | -1.90 [-2.93, -0.90] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.97 | 78.87 | -1.90 [-2.92, -0.90] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.53 | 74.53 | -6.00 [-7.62, -4.41] |

### q9_cfbind_noproc_g045_v2 minus q9_cfbind_g045_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+b7b028411429505935550c35c1b51a9be23b33c6130c8d6a5765075f96929691. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.42 | 72.15 | +1.27 [-1.77, +4.56] |
| Derm7pt | BAcc | 395 | 395 | 55.91 | 63.00 | -7.09 [-13.46, -0.65] |
| Derm7pt | Macro F1 | 395 | 395 | 55.16 | 57.67 | -2.51 [-7.78, +2.72] |
| Derm7pt | Sensitivity | 395 | 395 | 58.42 | 63.37 | -4.95 [-9.90, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.26 | 59.85 | +1.40 [+0.03, +2.85] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.98 | 92.35 | -2.37 [-3.17, -1.65] |
| SkinCon | Positive F1 | 31008 | 644 | 61.92 | 62.08 | -0.15 [-0.48, +0.17] |
| SkinCon | Specificity | 31008 | 644 | 93.94 | 94.11 | -0.17 [-0.24, -0.10] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.74 | 64.98 | -0.25 [-0.59, +0.08] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.16 | 93.35 | -0.19 [-0.28, -0.11] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.18 | 28.97 | +1.21 [-0.21, +2.92] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.76 | 96.83 | -0.08 [-0.19, +0.03] |
| IU-Xray | Positive F1 | 607 | 338 | 87.50 | 88.42 | -0.92 [-3.16, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.31 | -0.28 [-1.53, +0.97] |
| DDI | Acc | 656 | 656 | 61.43 | 62.65 | -1.22 [-3.51, +1.07] |
| DDI | BAcc | 656 | 656 | 64.83 | 64.90 | -0.07 [-2.56, +2.55] |
| DDI | Sensitivity | 656 | 656 | 71.93 | 69.59 | +2.34 [-1.82, +6.70] |
| DDI-V-VI | Acc | 207 | 207 | 58.45 | 61.35 | -2.90 [-7.25, +1.45] |
| DDI-V-VI | BAcc | 207 | 207 | 57.68 | 58.84 | -1.16 [-7.07, +4.74] |
| DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 54.17 | +2.08 [-8.83, +12.90] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.97 | 77.90 | -0.93 [-1.83, +0.00] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.97 | 77.90 | -0.93 [-1.84, +0.01] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.53 | 70.53 | -2.00 [-3.49, -0.47] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 33.16 | 48.35 | -15.19 [-19.75, -10.63] |
| Derm7pt | BAcc | 395 | 395 | 13.14 | 32.34 | -19.20 [-23.73, -14.42] |
| Derm7pt | Macro F1 | 395 | 395 | 16.57 | 32.26 | -15.69 [-21.34, -9.92] |
| Derm7pt | Sensitivity | 395 | 395 | 1.98 | 30.69 | -28.71 [-37.62, -19.80] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.66 | 61.38 | +0.28 [-1.01, +1.69] |
| Derm7pt_findings | Specificity | 2765 | 395 | 87.03 | 89.45 | -2.42 [-3.22, -1.68] |
| SkinCon | Positive F1 | 31008 | 644 | 59.98 | 60.22 | -0.24 [-0.60, +0.12] |
| SkinCon | Specificity | 31008 | 644 | 92.93 | 93.15 | -0.22 [-0.30, -0.13] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.14 | 63.29 | -0.15 [-0.52, +0.23] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.24 | 92.45 | -0.22 [-0.32, -0.12] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.05 | 29.83 | -0.78 [-2.22, +0.65] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.45 | 95.67 | -0.22 [-0.40, -0.06] |
| IU-Xray | Positive F1 | 607 | 338 | 87.76 | 87.76 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.28 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 4.03 | 7.36 | -3.33 [-4.72, -2.08] |
| DDI | Acc | 656 | 656 | 57.47 | 50.91 | +6.55 [+4.12, +9.15] |
| DDI | BAcc | 656 | 656 | 62.53 | 56.39 | +6.14 [+3.63, +8.71] |
| DDI | Sensitivity | 656 | 656 | 73.10 | 67.84 | +5.26 [+1.30, +9.41] |
| DDI-V-VI | Acc | 207 | 207 | 51.69 | 39.13 | +12.56 [+7.25, +17.87] |
| DDI-V-VI | BAcc | 207 | 207 | 51.10 | 41.47 | +9.63 [+4.51, +15.03] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 45.83 | +4.17 [-3.85, +12.96] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.30 | 68.43 | +7.87 [+6.67, +9.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.30 | 68.43 | +7.87 [+6.67, +9.07] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.73 | 60.40 | +7.33 [+5.62, +9.05] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.42 | 72.15 | +1.27 [-1.77, +4.56] |
| Derm7pt | BAcc | 395 | 395 | 55.91 | 63.00 | -7.09 [-13.46, -0.65] |
| Derm7pt | Macro F1 | 395 | 395 | 55.16 | 57.67 | -2.51 [-7.78, +2.72] |
| Derm7pt | Sensitivity | 395 | 395 | 58.42 | 63.37 | -4.95 [-9.90, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.26 | 59.85 | +1.40 [+0.03, +2.85] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.98 | 92.35 | -2.37 [-3.17, -1.65] |
| SkinCon | Positive F1 | 31008 | 644 | 61.92 | 62.08 | -0.15 [-0.48, +0.17] |
| SkinCon | Specificity | 31008 | 644 | 93.94 | 94.11 | -0.17 [-0.24, -0.10] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.74 | 64.98 | -0.25 [-0.59, +0.08] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.16 | 93.35 | -0.19 [-0.28, -0.11] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.18 | 28.97 | +1.21 [-0.21, +2.92] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.76 | 96.83 | -0.08 [-0.19, +0.03] |
| IU-Xray | Positive F1 | 607 | 338 | 87.50 | 88.42 | -0.92 [-3.16, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.31 | -0.28 [-1.53, +0.97] |
| DDI | Acc | 656 | 656 | 61.43 | 62.65 | -1.22 [-3.51, +1.07] |
| DDI | BAcc | 656 | 656 | 64.83 | 64.90 | -0.07 [-2.56, +2.55] |
| DDI | Sensitivity | 656 | 656 | 71.93 | 69.59 | +2.34 [-1.82, +6.70] |
| DDI-V-VI | Acc | 207 | 207 | 58.45 | 61.35 | -2.90 [-7.25, +1.45] |
| DDI-V-VI | BAcc | 207 | 207 | 57.68 | 58.84 | -1.16 [-7.07, +4.74] |
| DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 54.17 | +2.08 [-8.83, +12.90] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.97 | 77.90 | -0.93 [-1.83, +0.00] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.97 | 77.90 | -0.93 [-1.84, +0.01] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.53 | 70.53 | -2.00 [-3.49, -0.47] |

## Validate the registered comparisons against fixed seed-2027 controls · 2026-12-22T23:24:29Z

The protocol pairs identical evaluation cases. Both additional training seeds have two scheduled references, Outcome and S-Only Ont trained at seed 2027. The inherited equality check on training seeds would have rejected those four contrasts. Revision 567521e7d2637407487e898f5e1c891074ee1e11 allows exactly those cross-seed pairings while preserving the existing comparison list, panel identities, endpoint checks, first-answer scoring and 10,000 paired bootstrap draws. No seed-2028 or seed-2029 clinical output existed when this check changed. These estimates include differences in training draws. They cannot separate the effect of the method from training-seed variation.

All three signed ablation contrasts replayed with identical evidence, point estimates and intervals. The original digest and code pins are retained. The change touches one clinical script and one test file. All training source files, adapters, comparison estimands and existing ledger rows are unchanged. The TASK-022 suite passed 1,906 tests. TASK-023 candidate 06207379d448db674a2a3d3cd6af6e1a89a29c6d passed 1,909 tests and an isolated handoff rehearsal. The training queue continues without restarting the active run.

## q9_cfbind_g045_s2028 step=3 elapsed=0.076h · 2026-12-22T23:25:52Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.69%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,833 tokens. Mean update time was 19.34 seconds. Highest policy allocation was 42.22 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 1bc2ca49daf72999c650fe405393fb9899fa3576be033021939cb072f42ba90e. Adapter 7373965e0d404cf92a420a0c45736f6111147d2bb54a2d173b984f8048c82b06. Snapshot 109dcc60499c8899a3a4daf2034abae180cd8e24f0a7e2b1b24b87bd7e7a2441 across 17 files. Audit 5065a9fbe39bbb6b320807d38d1d3a7577d0d7a10cecd52d9df437c5737d8750. Signed rank receipts f4a3b53e15087379680807359df471d5b788185a964cbfaa7e66ba7f6b1d09f7.

The independent receipt calculation verified 1,291 directed observations, 0 repeated observations, 69 attenuated responses and 337 cited and placebo comparisons. Positive unscaled contrasts occurred on 293 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.138576, mean placebo minus cited log probability 0.619471, active fraction 0.528779, and mean squared placebo drift 0.028217. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 337 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## q9_cfbind_g045_s2028 step=115 elapsed=0.553h · 2026-12-22T23:54:32Z

Verified 115 optimizer updates and 29,440 sampled responses. Mean training accuracy was 78.84%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,760,049 tokens. Mean update time was 15.42 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order e97ce424fb869cff652816db371bd9b49902d775122403e4b548cad645d9eedc. Adapter 562ab49e95327c61d47123226079cb1c41c78d2ecbbd93b642d5647f8482860f. Snapshot d91cc9367edfe472f0b43252f963a4a683780151c169175b63584efa26d1d40b across 17 files. Audit c167f9053818efbfcf1391a85131fca34a944231e86f65485a5577ec1af6d0ef. Signed rank receipts 493f484973351805044335d111dcedfe9e1d6e9af0705852a4852fd8d481accc.

The independent receipt calculation verified 48,241 directed observations, 8 repeated observations, 1,426 attenuated responses and 12,706 cited and placebo comparisons. Positive unscaled contrasts occurred on 11,359 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.109922, mean placebo minus cited log probability 1.965546, active fraction 0.312731, and mean squared placebo drift 0.052532. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 12,706 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## q9_cfbind_g045_s2028 step=200 elapsed=0.913h · 2026-12-23T00:16:06Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 79.41%, with 3 invalid traces and 0 at the token limit. The ranks generated 3,065,348 tokens. Mean update time was 15.33 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 191a515fe687afa2650ecbf86fcfded442c5ba36e433b242a0a3494f0a62d5d6. Adapter 175ee90c20f79ff2966d2b0a8a46e3947eeaaf0a807a794b2d29945ae3af545a. Snapshot 2b25b7c2e93203265a22c4df4d01f8cb9aac9e8764578dc06270e21b728a0af6 across 17 files. Audit 51d10747b81c362c619f40b5f71122f28c41b87d889ce540afa4242f612bb332. Signed rank receipts 94f2011bc9e5e3667e0d6a35a431c28f47b130b49311579af6b50897b7354bb8.

The independent receipt calculation verified 83,784 directed observations, 13 repeated observations, 2,141 attenuated responses and 22,471 cited and placebo comparisons. Positive unscaled contrasts occurred on 20,196 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.107944, mean placebo minus cited log probability 2.610078, active fraction 0.276021, and mean squared placebo drift 0.101035. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 22,471 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## q9_cfbind_g045_s2028 step=313 elapsed=1.387h · 2026-12-23T00:44:35Z

Verified 313 optimizer updates and 80,128 sampled responses. Mean training accuracy was 80.31%, with 4 invalid traces and 0 at the token limit. The ranks generated 4,784,357 tokens. Mean update time was 15.24 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 17678fbbcd02fe5f5ec2287a33bfd2cd605b2d14b2c5e3f2aa78ed397db423e9. Adapter 7bfd0157149545b44c45b2cdf3a7c50508584a815f06c62e302d1b5cea0f025b. Snapshot 025d94cfe1f2d5fcdaf3a8678c6c609e6b68f9f0070613833fbe818a0fa9d385 across 17 files. Audit 481f65b86e0cc1f0c64edcd3ae589eac474b828aca2130c2011b5b00356aee33. Signed rank receipts 6224250ff40f4693829e2880f56142674751098c64e885a7d7983f8fb9755a62.

The independent receipt calculation verified 129,961 directed observations, 17 repeated observations, 2,937 attenuated responses and 35,606 cited and placebo comparisons. Positive unscaled contrasts occurred on 32,237 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.103687, mean placebo minus cited log probability 3.225015, active fraction 0.251915, and mean squared placebo drift 0.151784. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 35,606 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## q9_cfbind_g045_s2028 step=400 elapsed=1.750h · 2026-12-23T01:06:24Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 80.71%, with 4 invalid traces and 0 at the token limit. The ranks generated 6,103,373 tokens. Mean update time was 15.20 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 62e64ef954db330064746cc37366a20cf37bd1ce09fd4ec1ec39d5b50654cde9. Adapter f094af8d336f77125876096b9bf97327d6c1c7f84df9e4ed612dd01e633e8ee0. Snapshot 38c741e37914aed01d246750210e59d762580d312b2dbda79904f83caf740644 across 17 files. Audit 129d9dbe449aa9df2632a739fc566b9c1d06775f7012f81b79a1165667f54dab. Signed rank receipts 114b6e99f29cd2635ca6a5e9f499126e5e6c9724d8d9e3facb280873bd09c546.

The independent receipt calculation verified 165,258 directed observations, 25 repeated observations, 3,500 attenuated responses and 45,761 cited and placebo comparisons. Positive unscaled contrasts occurred on 41,594 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.100866, mean placebo minus cited log probability 3.563004, active fraction 0.239751, and mean squared placebo drift 0.170481. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 45,761 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## q9_cfbind_g045_s2028 step=513 elapsed=2.223h · 2026-12-23T01:34:49Z

Verified 513 optimizer updates and 131,328 sampled responses. Mean training accuracy was 81.24%, with 5 invalid traces and 0 at the token limit. The ranks generated 7,819,673 tokens. Mean update time was 15.17 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 1a727334cf7507f6eb301ffa3a19be1c374ce0833c731ec4766d5699ba18cf5a. Adapter 12b20cdfff89ed49edeb07e6b41e6b4976cea64a196da762518a2769a33650c3. Snapshot 3347668a290ad60d2791463766e79d63f18e212e5bd6b4fcb4f7b9ee93cddd37 across 17 files. Audit 5ede47e606ab26cf1d4a9d59ef7856460842d8ee1fd9f44ef459f07869aa8ca6. Signed rank receipts 5918f55dff201e23b87c699e096072a3784ec236fb74f016bdf49039a2fd5f00.

The independent receipt calculation verified 211,205 directed observations, 34 repeated observations, 4,043 attenuated responses and 59,279 cited and placebo comparisons. Positive unscaled contrasts occurred on 54,006 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.099049, mean placebo minus cited log probability 3.729596, active fraction 0.233551, and mean squared placebo drift 0.178789. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 59,279 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## q9_cfbind_g045_s2028 step=600 elapsed=2.586h · 2026-12-23T01:56:34Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 81.57%, with 5 invalid traces and 0 at the token limit. The ranks generated 9,152,960 tokens. Mean update time was 15.14 seconds. Highest policy allocation was 42.60 GiB. Status COMPLETED.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 363ac3d805626b24ba377e69a66f3c59d7cc36420dd60126dc766d81ed2f52ba. Adapter 2fa0048f0bf6271babd81df2257087f854f6401eba29d019621b3abea276c49a. Snapshot b0d82c61014e517fb533c615b6810a6ba13bd2d54c12b562c2b45f46fd7867fb across 13 files. Audit df2697db22c7cb149df83f19b08b9070bb931c1792c65812e42539f71b73b10a. Signed rank receipts 2defeb2bbb6079443d5718a6bcd968c07217cc5b3678c9d9584ce0070718f949.

The independent receipt calculation verified 247,069 directed observations, 50 repeated observations, 4,407 attenuated responses and 69,607 cited and placebo comparisons. Positive unscaled contrasts occurred on 63,555 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.096705, mean placebo minus cited log probability 3.833999, active fraction 0.228988, and mean squared placebo drift 0.175871. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 69,607 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## Start q9_cfbind_g045_s2028 clinical evaluation · 2026-12-23T01:56:52Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_cfbind_g045_s2028. Adapter SHA-256 is 2fa0048f0bf6271babd81df2257087f854f6401eba29d019621b3abea276c49a.

## Verify first answers for q9_cfbind_g045_s2028 · 2026-12-23T02:10:15Z

Qwen3.5-9B with CausalDDx-Bounded-045-s2028 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,045 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 137 | 52.91 | 22.18 | 24.97 | 19.80 | — | — |
| Derm7pt | structured | 395 | 0 | 73.16 | 56.10 | 55.52 | 55.45 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 73.16 | 56.10 | 55.52 | 55.45 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 81.19 | — | 48.56 | — | 93.03 | 55.40 |
| Derm7pt checklist | structured | 2765 | 0 | 81.34 | — | 46.01 | — | 94.53 | 53.43 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 81.34 | — | 46.01 | — | 94.53 | 53.43 |
| SkinCon | raw | 31008 | 0 | 93.20 | — | 32.80 | — | 93.82 | 61.58 |
| SkinCon | structured | 31008 | 0 | 93.81 | — | 32.46 | — | 94.64 | 63.12 |
| SkinCon | structured-closed-retry | 31008 | 0 | 93.81 | — | 32.46 | — | 94.64 | 63.12 |
| IU-Xray | raw | 607 | 0 | 98.19 | — | 61.09 | — | 99.46 | 88.66 |
| IU-Xray | structured | 607 | 0 | 98.19 | — | 58.79 | — | 99.64 | 88.42 |
| IU-Xray | structured-closed-retry | 607 | 0 | 98.19 | — | 58.79 | — | 99.64 | 88.42 |
| MedThinkVQA | raw | 720 | 651 | 4.58 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 44.03 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 44.03 | — | — | — | — | — |
| DDI | raw | 656 | 61 | 55.18 | 58.52 | 55.88 | 65.50 | — | — |
| DDI V–VI | raw | 207 | 36 | 49.28 | 48.80 | 49.79 | 47.92 | — | — |
| DDI | structured | 656 | 0 | 62.20 | 63.45 | 59.04 | 66.08 | — | — |
| DDI V–VI | structured | 207 | 0 | 60.87 | 56.35 | 54.00 | 47.92 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 62.20 | 63.45 | 59.04 | 66.08 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 60.87 | 56.35 | 54.00 | 47.92 | — | — |
| Fitzpatrick17k | raw | 3000 | 196 | 72.90 | 72.90 | 75.00 | 61.93 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 77.43 | 77.43 | 77.14 | 66.07 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 77.43 | 77.43 | 77.14 | 66.07 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter 2fa0048f0bf6271babd81df2257087f854f6401eba29d019621b3abea276c49a. Prediction set 82747f4a5abb0ac17345fe81035f813c4a5e0376721917fff1e6b6a8e5464502. Clinical replay 9d6b7fa68582246e989465d999a2f8ac0c58058bdf8f3c9ddd14c73a67b39d9f.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 1e95454a3f395fdc6e2bf938d2f935457936b0afd7f4b426a0fee0d1ef3cb216 | 8bc1e5aa4cc1225f6060e3dcb1339dc90ae3d269a570cf370a857216680570de | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 793a78df32c5dc08519e5dfff416b3d4cf8565de16577a3f3ba672d618441805 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | ffdddeaea57be4fe5d224f96f404bddc8d34d28620caddc8c492e65584acd9bf | 3d2e8aa0f37b9cb9f4857b7a3458a31c7abe1fc0b281290b84a44448d0f838c4 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | ea0c5be2761be79e9435db16fef818309c05e362c7c8fab8fea4e9912a55cf6f | e6919cfaae4e37e9ced945e7f299fad55d6af690fed573c760a107081fcd8c2a | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | 232ef88aedd4a2138655cc8e9c22eb999f8dfe78b3d3b38071fbc3dc9acebd6f | 8cc3dbc9f1cd1e8d6ad831a7ea4ad9d079a366ba896c1e07f5b9638b4b5f46f9 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 5ab24fd608b5326d53af8f420e80e52a6cafd78b76291a5894caeeefc0eb9958 | 55b28eeef6b1b70899e3abe780918c5bacb6d5a58863ced0566ffcdec852cac5 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | a045b430c63a8f989fb8164c961e57fe48e60bce0bccf2c77c92705f379e6f85 | d7ee108799c7309f90251658a0495206c9fe4b6b76435f0361f3ecd052b5876c | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Start q9_cfbind_g045_s2029 · 2026-12-23T02:10:38Z

The 70-hour guard registered q9_cfbind_g045_s2029 at 2026-12-23T02:10:36.406349+00:00 with registered training source 548909830416d5af00c156b134fefd32ed2555de. The launch revision is 567521e7d2637407487e898f5e1c891074ee1e11. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2029. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.045. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f.

## Pair clinical outcomes for q9_cfbind_g045_s2028 · 2026-12-23T02:10:55Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 f7ab117d5b82deeb71ea33077c2daecdecbef41939ed2ada471dadf09ec8e88e.

### q9_cfbind_g045_s2028 minus q9_outcome_acl_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2fa0048f0bf6271babd81df2257087f854f6401eba29d019621b3abea276c49a. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.16 | 74.94 | -1.77 [-4.30, +0.76] |
| Derm7pt | BAcc | 395 | 395 | 56.10 | 57.20 | -1.10 [-6.53, +4.49] |
| Derm7pt | Macro F1 | 395 | 395 | 55.52 | 55.76 | -0.23 [-5.13, +4.91] |
| Derm7pt | Sensitivity | 395 | 395 | 55.45 | 60.40 | -4.95 [-11.88, +0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 53.43 | 61.98 | -8.55 [-11.63, -5.65] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.53 | 89.21 | +5.32 [+4.21, +6.47] |
| SkinCon | Positive F1 | 31008 | 644 | 63.12 | 62.85 | +0.27 [-0.31, +0.86] |
| SkinCon | Specificity | 31008 | 644 | 94.64 | 94.42 | +0.22 [+0.10, +0.34] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.90 | 65.59 | +0.31 [-0.30, +0.91] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.90 | 93.58 | +0.32 [+0.18, +0.46] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.85 | 28.28 | +1.57 [-0.66, +4.05] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.31 | 97.44 | -0.13 [-0.30, +0.03] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 43.33 | +0.69 [-0.56, +1.94] |
| DDI | Acc | 656 | 656 | 62.20 | 61.74 | +0.46 [-2.13, +3.20] |
| DDI | BAcc | 656 | 656 | 63.45 | 64.85 | -1.39 [-4.60, +1.73] |
| DDI | Sensitivity | 656 | 656 | 66.08 | 71.35 | -5.26 [-10.78, +0.00] |
| DDI-V-VI | Acc | 207 | 207 | 60.87 | 59.42 | +1.45 [-3.86, +6.76] |
| DDI-V-VI | BAcc | 207 | 207 | 56.35 | 59.04 | -2.69 [-9.38, +3.86] |
| DDI-V-VI | Sensitivity | 207 | 207 | 47.92 | 58.33 | -10.42 [-22.73, +1.96] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.43 | 77.67 | -0.23 [-1.37, +0.90] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.43 | 77.67 | -0.23 [-1.36, +0.88] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.07 | 70.20 | -4.13 [-5.91, -2.38] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 52.91 | 21.27 | +31.65 [+27.59, +35.70] |
| Derm7pt | BAcc | 395 | 395 | 22.18 | 9.56 | +12.63 [+9.69, +15.80] |
| Derm7pt | Macro F1 | 395 | 395 | 24.97 | 14.98 | +9.98 [+5.32, +15.00] |
| Derm7pt | Sensitivity | 395 | 395 | 19.80 | 9.90 | +9.90 [+2.97, +16.83] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 55.40 | 61.95 | -6.55 [-9.35, -4.00] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.03 | 88.00 | +5.03 [+3.93, +6.16] |
| SkinCon | Positive F1 | 31008 | 644 | 61.58 | 62.00 | -0.42 [-1.00, +0.16] |
| SkinCon | Specificity | 31008 | 644 | 93.82 | 94.04 | -0.22 [-0.35, -0.10] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.50 | 64.91 | -0.41 [-0.99, +0.18] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.10 | 93.25 | -0.15 [-0.30, -0.00] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.28 | 28.04 | +2.24 [-0.20, +4.89] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.42 | 96.90 | -0.48 [-0.70, -0.27] |
| IU-Xray | Positive F1 | 607 | 338 | 88.66 | 87.23 | +1.43 [-2.07, +5.34] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 4.58 | 5.28 | -0.69 [-1.67, +0.28] |
| DDI | Acc | 656 | 656 | 55.18 | 58.54 | -3.35 [-5.79, -0.91] |
| DDI | BAcc | 656 | 656 | 58.52 | 62.49 | -3.97 [-6.67, -1.36] |
| DDI | Sensitivity | 656 | 656 | 65.50 | 70.76 | -5.26 [-9.80, -1.12] |
| DDI-V-VI | Acc | 207 | 207 | 49.28 | 54.59 | -5.31 [-10.14, -0.48] |
| DDI-V-VI | BAcc | 207 | 207 | 48.80 | 54.44 | -5.64 [-11.81, +0.31] |
| DDI-V-VI | Sensitivity | 207 | 207 | 47.92 | 54.17 | -6.25 [-17.54, +4.35] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 72.90 | 75.63 | -2.73 [-3.83, -1.60] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 72.90 | 75.63 | -2.73 [-3.85, -1.62] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 61.93 | 67.20 | -5.27 [-7.00, -3.56] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.16 | 74.94 | -1.77 [-4.30, +0.76] |
| Derm7pt | BAcc | 395 | 395 | 56.10 | 57.20 | -1.10 [-6.53, +4.49] |
| Derm7pt | Macro F1 | 395 | 395 | 55.52 | 55.59 | -0.07 [-4.98, +5.04] |
| Derm7pt | Sensitivity | 395 | 395 | 55.45 | 60.40 | -4.95 [-11.88, +0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 53.43 | 61.98 | -8.55 [-11.63, -5.65] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.53 | 89.21 | +5.32 [+4.21, +6.47] |
| SkinCon | Positive F1 | 31008 | 644 | 63.12 | 62.85 | +0.27 [-0.31, +0.86] |
| SkinCon | Specificity | 31008 | 644 | 94.64 | 94.42 | +0.22 [+0.10, +0.34] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.90 | 65.59 | +0.31 [-0.30, +0.91] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.90 | 93.58 | +0.32 [+0.18, +0.46] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.85 | 28.28 | +1.57 [-0.66, +4.05] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.31 | 97.44 | -0.13 [-0.30, +0.03] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 43.33 | +0.69 [-0.56, +1.94] |
| DDI | Acc | 656 | 656 | 62.20 | 61.74 | +0.46 [-2.13, +3.20] |
| DDI | BAcc | 656 | 656 | 63.45 | 64.85 | -1.39 [-4.60, +1.73] |
| DDI | Sensitivity | 656 | 656 | 66.08 | 71.35 | -5.26 [-10.78, +0.00] |
| DDI-V-VI | Acc | 207 | 207 | 60.87 | 59.42 | +1.45 [-3.86, +6.76] |
| DDI-V-VI | BAcc | 207 | 207 | 56.35 | 59.04 | -2.69 [-9.38, +3.86] |
| DDI-V-VI | Sensitivity | 207 | 207 | 47.92 | 58.33 | -10.42 [-22.73, +1.96] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.43 | 77.67 | -0.23 [-1.37, +0.90] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.43 | 77.67 | -0.23 [-1.36, +0.88] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.07 | 70.20 | -4.13 [-5.91, -2.38] |

### q9_cfbind_g045_s2028 minus q9_sonly_ont_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2fa0048f0bf6271babd81df2257087f854f6401eba29d019621b3abea276c49a. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.16 | 75.95 | -2.78 [-5.82, +0.25] |
| Derm7pt | BAcc | 395 | 395 | 56.10 | 61.58 | -5.48 [-11.08, +0.30] |
| Derm7pt | Macro F1 | 395 | 395 | 55.52 | 58.61 | -3.09 [-8.12, +2.37] |
| Derm7pt | Sensitivity | 395 | 395 | 55.45 | 67.33 | -11.88 [-18.81, -5.94] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 53.43 | 58.00 | -4.57 [-6.83, -2.42] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.53 | 93.90 | +0.63 [-0.10, +1.37] |
| SkinCon | Positive F1 | 31008 | 644 | 63.12 | 64.52 | -1.41 [-2.11, -0.69] |
| SkinCon | Specificity | 31008 | 644 | 94.64 | 95.30 | -0.66 [-0.79, -0.53] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.90 | 67.13 | -1.22 [-1.91, -0.55] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.90 | 94.50 | -0.60 [-0.75, -0.46] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.85 | 28.57 | +1.28 [-1.93, +4.76] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.31 | 98.17 | -0.86 [-1.12, -0.62] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 43.19 | +0.83 [-0.14, +1.94] |
| DDI | Acc | 656 | 656 | 62.20 | 58.99 | +3.20 [+0.76, +5.64] |
| DDI | BAcc | 656 | 656 | 63.45 | 64.13 | -0.67 [-3.49, +2.07] |
| DDI | Sensitivity | 656 | 656 | 66.08 | 74.85 | -8.77 [-13.74, -4.12] |
| DDI-V-VI | Acc | 207 | 207 | 60.87 | 57.97 | +2.90 [-1.93, +7.73] |
| DDI-V-VI | BAcc | 207 | 207 | 56.35 | 61.01 | -4.66 [-10.89, +1.11] |
| DDI-V-VI | Sensitivity | 207 | 207 | 47.92 | 66.67 | -18.75 [-30.30, -8.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.43 | 78.87 | -1.43 [-2.43, -0.40] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.43 | 78.87 | -1.43 [-2.42, -0.43] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.07 | 74.53 | -8.47 [-10.07, -6.90] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 52.91 | 29.11 | +23.80 [+19.75, +28.10] |
| Derm7pt | BAcc | 395 | 395 | 22.18 | 15.02 | +7.16 [+3.94, +10.59] |
| Derm7pt | Macro F1 | 395 | 395 | 24.97 | 22.31 | +2.65 [-2.18, +7.88] |
| Derm7pt | Sensitivity | 395 | 395 | 19.80 | 26.73 | -6.93 [-13.86, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 55.40 | 57.67 | -2.27 [-4.34, -0.27] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.03 | 92.98 | +0.05 [-0.69, +0.79] |
| SkinCon | Positive F1 | 31008 | 644 | 61.58 | 64.15 | -2.57 [-3.30, -1.86] |
| SkinCon | Specificity | 31008 | 644 | 93.82 | 94.99 | -1.18 [-1.32, -1.03] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.50 | 66.81 | -2.31 [-3.01, -1.60] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.10 | 94.23 | -1.13 [-1.30, -0.96] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.28 | 30.27 | +0.01 [-3.27, +3.51] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.42 | 97.76 | -1.34 [-1.65, -1.04] |
| IU-Xray | Positive F1 | 607 | 338 | 88.66 | 86.02 | +2.64 [-1.48, +7.39] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 4.58 | 3.47 | +1.11 [+0.28, +1.94] |
| DDI | Acc | 656 | 656 | 55.18 | 52.90 | +2.29 [+0.00, +4.57] |
| DDI | BAcc | 656 | 656 | 58.52 | 58.30 | +0.22 [-2.37, +2.78] |
| DDI | Sensitivity | 656 | 656 | 65.50 | 69.59 | -4.09 [-8.62, +0.00] |
| DDI-V-VI | Acc | 207 | 207 | 49.28 | 46.86 | +2.42 [-1.93, +6.76] |
| DDI-V-VI | BAcc | 207 | 207 | 48.80 | 49.41 | -0.61 [-6.54, +5.16] |
| DDI-V-VI | Sensitivity | 207 | 207 | 47.92 | 54.17 | -6.25 [-17.31, +4.35] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 72.90 | 74.07 | -1.17 [-2.23, -0.10] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 72.90 | 74.07 | -1.17 [-2.23, -0.11] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 61.93 | 68.13 | -6.20 [-7.80, -4.65] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.16 | 75.95 | -2.78 [-5.82, +0.25] |
| Derm7pt | BAcc | 395 | 395 | 56.10 | 61.58 | -5.48 [-11.08, +0.30] |
| Derm7pt | Macro F1 | 395 | 395 | 55.52 | 58.61 | -3.09 [-8.12, +2.37] |
| Derm7pt | Sensitivity | 395 | 395 | 55.45 | 67.33 | -11.88 [-18.81, -5.94] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 53.43 | 58.00 | -4.57 [-6.83, -2.42] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.53 | 93.90 | +0.63 [-0.10, +1.37] |
| SkinCon | Positive F1 | 31008 | 644 | 63.12 | 64.52 | -1.41 [-2.11, -0.69] |
| SkinCon | Specificity | 31008 | 644 | 94.64 | 95.30 | -0.66 [-0.79, -0.53] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.90 | 67.13 | -1.22 [-1.91, -0.55] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.90 | 94.50 | -0.60 [-0.75, -0.46] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.85 | 28.57 | +1.28 [-1.93, +4.76] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.31 | 98.17 | -0.86 [-1.12, -0.62] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 43.19 | +0.83 [-0.14, +1.94] |
| DDI | Acc | 656 | 656 | 62.20 | 58.99 | +3.20 [+0.76, +5.64] |
| DDI | BAcc | 656 | 656 | 63.45 | 64.13 | -0.67 [-3.49, +2.07] |
| DDI | Sensitivity | 656 | 656 | 66.08 | 74.85 | -8.77 [-13.74, -4.12] |
| DDI-V-VI | Acc | 207 | 207 | 60.87 | 57.97 | +2.90 [-1.93, +7.73] |
| DDI-V-VI | BAcc | 207 | 207 | 56.35 | 61.01 | -4.66 [-10.89, +1.11] |
| DDI-V-VI | Sensitivity | 207 | 207 | 47.92 | 66.67 | -18.75 [-30.30, -8.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.43 | 78.87 | -1.43 [-2.43, -0.40] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.43 | 78.87 | -1.43 [-2.42, -0.43] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.07 | 74.53 | -8.47 [-10.07, -6.90] |

## q9_cfbind_g045_s2029 step=3 elapsed=0.054h · 2026-12-23T02:14:35Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 77.86%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,039 tokens. Mean update time was 19.53 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 59f64108519e261ce907a57074613d31f4dc4804d0223f1139b9a470a333ec53. Adapter 6b015d051a8fdbf9117185c1e3b6781e526f1a8fe76385a24290dffd7e06ee85. Snapshot 121f7f8d401b9594dd5b342d93013cc2e761eb29f8f52181c063393e2ef1b463 across 17 files. Audit 35d6778de722df2bfb8377824296077dd90f38d159fdec488e369f4e172d67a6. Signed rank receipts 0fcf6ab910240cd1f2b7a869d37db222cbaf271522c687f2a64d9fa5a85c72d8.

The independent receipt calculation verified 1,274 directed observations, 0 repeated observations, 47 attenuated responses and 336 cited and placebo comparisons. Positive unscaled contrasts occurred on 302 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.132689, mean placebo minus cited log probability 0.647391, active fraction 0.496296, and mean squared placebo drift 0.068457. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 336 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## q9_cfbind_g045_s2029 step=114 elapsed=0.529h · 2026-12-23T02:43:03Z

Verified 114 optimizer updates and 29,184 sampled responses. Mean training accuracy was 78.96%, with 4 invalid traces and 0 at the token limit. The ranks generated 1,740,057 tokens. Mean update time was 15.50 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order f3f597121cf788a6711dfad6f6aa3473254ea46c7cf9ccacdf95b407e0af5126. Adapter 1614db39523f12556bf23f6b08dc9d152dc606e40c0c39a10d37082cb1bee5c3. Snapshot 283cf28df9b32d46b6b925e9b282205c674b3a00c55873f4cc6cf98047f7dc6a across 17 files. Audit d545b50130f132e8c62dca543ec370def9a584e36b6867f9d81f50dadbc584b6. Signed rank receipts 15c3cc38d68becd953f946525304f048425f90183fd9377098206c785cfe7b58.

The independent receipt calculation verified 47,536 directed observations, 15 repeated observations, 1,523 attenuated responses and 12,604 cited and placebo comparisons. Positive unscaled contrasts occurred on 11,153 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.113016, mean placebo minus cited log probability 1.917340, active fraction 0.308674, and mean squared placebo drift 0.039229. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 12,604 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## q9_cfbind_g045_s2029 step=200 elapsed=0.896h · 2026-12-23T03:05:05Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 79.78%, with 5 invalid traces and 0 at the token limit. The ranks generated 3,056,605 tokens. Mean update time was 15.44 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order a955497a24dc3b17e21d632764610046b06fd397b7f0e7a3bbfb2df29114b13f. Adapter a6eba05b2b3081387b22e83ca2611474b20c686ef2ec88b349acbfbb6cde42ca. Snapshot a0cb732f1608e449f5cc63155a7f95569fde72a4d5436b6b14bd621c0832cae3 across 17 files. Audit a18d80563245a2443b8a771e5371a08fc1df03e4374bf89ee4f96534cd56c65a. Signed rank receipts 9bbc9aaed54d2749d4afe52b4c0f8f469e6a0fad90c48862d21b74e7a4b1ec41.

The independent receipt calculation verified 83,355 directed observations, 22 repeated observations, 2,282 attenuated responses and 22,476 cited and placebo comparisons. Positive unscaled contrasts occurred on 20,131 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.108864, mean placebo minus cited log probability 2.375290, active fraction 0.285766, and mean squared placebo drift 0.070392. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 22,476 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## q9_cfbind_g045_s2029 step=313 elapsed=1.372h · 2026-12-23T03:33:38Z

Verified 313 optimizer updates and 80,128 sampled responses. Mean training accuracy was 80.41%, with 7 invalid traces and 0 at the token limit. The ranks generated 4,777,711 tokens. Mean update time was 15.32 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4b6e5aeed52d420ac49401ddd1e2e8933d52ef7867ac001f8f2a0fd77377a5ab. Adapter 04b5758c5b98830bd891bf678efd5dc26a5ff18969f017a4b11ed6a689d28421. Snapshot 886990cb0e1bf2e44e9de16d607caa6dd069bfbe307e51dd78b8ce0b9592b363 across 17 files. Audit f3f2615a4d46edb1830f0ac225ea5e359093e9a828b47ecd2885bef21dd94ad7. Signed rank receipts c3cf34a881e49b4f3011593e9b4bd85b3e6bdbf48a8bd13e45f98d5c0d893ae4.

The independent receipt calculation verified 129,768 directed observations, 29 repeated observations, 3,055 attenuated responses and 35,631 cited and placebo comparisons. Positive unscaled contrasts occurred on 32,175 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.104809, mean placebo minus cited log probability 2.814456, active fraction 0.261948, and mean squared placebo drift 0.127435. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 35,631 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## q9_cfbind_g045_s2029 step=400 elapsed=1.730h · 2026-12-23T03:55:15Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 80.33%, with 7 invalid traces and 0 at the token limit. The ranks generated 6,101,373 tokens. Mean update time was 15.22 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7df0a08e5c370439464865cd6a9dee3317455011da3cf0012487f91927e350c9. Adapter fe92c32d8f4cbac1582bdcc96d27d296aeeee315d603a00c58ec6c0a7332e5f7. Snapshot bac74ca2e2cab134e1c6121ebc6f981f84901066e9c0e85296479f6fc019dc9c across 17 files. Audit 565ab2bdfbde3c16599ee6a21e556be3e29fa73013d13982ea4e7ad1b75e4751. Signed rank receipts b6a2e2303b8612e92195f364ab33db770d0a2c8b2e1dfbc4f6e93a53a94e8fe1.

The independent receipt calculation verified 165,469 directed observations, 33 repeated observations, 3,561 attenuated responses and 45,353 cited and placebo comparisons. Positive unscaled contrasts occurred on 41,095 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.106684, mean placebo minus cited log probability 2.988302, active fraction 0.245863, and mean squared placebo drift 0.187519. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 45,353 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## q9_cfbind_g045_s2029 step=514 elapsed=2.205h · 2026-12-23T04:23:38Z

Verified 514 optimizer updates and 131,584 sampled responses. Mean training accuracy was 80.38%, with 7 invalid traces and 0 at the token limit. The ranks generated 7,837,892 tokens. Mean update time was 15.16 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order ff79a0e000e8d9feb5c7c0353b6ecd3f1ad1d5fbc7a5c9c723ca3a4bf4f4c16e. Adapter a3eb8185733e8abce4bcc940e6e86454886e2b1f86b9015c2abfb5ed3ef255fd. Snapshot cf2827050c385d69df5f2a23f67e02506dba9c0357a16b9ab039f4233ee0c4b3 across 17 files. Audit 64359c05bbbed9cf053f675e5d43bc9e0280794ba7b25674ccb8266980b9ef72. Signed rank receipts 521791f1bb7ae6d5baff87ead350f279e45434f904d3b439b6a3586b8384bb26.

The independent receipt calculation verified 211,942 directed observations, 42 repeated observations, 4,239 attenuated responses and 58,338 cited and placebo comparisons. Positive unscaled contrasts occurred on 52,797 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.109713, mean placebo minus cited log probability 3.818178, active fraction 0.231209, and mean squared placebo drift 1.936805. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 58,338 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## q9_cfbind_g045_s2029 step=600 elapsed=2.561h · 2026-12-23T04:45:05Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 80.71%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,149,312 tokens. Mean update time was 15.12 seconds. Highest policy allocation was 42.60 GiB. Status COMPLETED.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 827a82a8db96d8d43d78c035855cdb6a0246375908e0dd99c597e627bb5ee554. Adapter eaa6f1d04231eba0d845e8a5676add8f61988a07ec24007f268eacea88c02cd2. Snapshot 2b001a7647be0e9163984f285fc1f5af4eb474ecc2b9057dba5689387dedd74a across 13 files. Audit 36a53688c2f207d1ccf324ab85b886ac283372a2e20c24b9cf128ab65fcf185f. Signed rank receipts 7c574564dd186501f1d55ebaa3f11eeaf1ae62ab81b4374b00beca1d243b65f9.

The independent receipt calculation verified 247,088 directed observations, 49 repeated observations, 4,715 attenuated responses and 68,385 cited and placebo comparisons. Positive unscaled contrasts occurred on 61,942 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.110957, mean placebo minus cited log probability 4.578496, active fraction 0.225423, and mean squared placebo drift 5.164249. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 68,385 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## Start q9_cfbind_g045_s2029 clinical evaluation · 2026-12-23T04:45:25Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_cfbind_g045_s2029. Adapter SHA-256 is eaa6f1d04231eba0d845e8a5676add8f61988a07ec24007f268eacea88c02cd2.

## Verify first answers for q9_cfbind_g045_s2029 · 2026-12-23T04:58:38Z

Qwen3.5-9B with CausalDDx-Bounded-045-s2029 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 779 invalid responses and the structured prompt yielded 4. The structured first-answer invalid rate reached 1% on Derm7pt. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 62 | 9.62 | 19.00 | 4.08 | 0.00 | — | — |
| Derm7pt | structured | 395 | 4 | 73.42 | 58.27 | 55.11 | 49.50 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 73.42 | 58.27 | 54.55 | 49.50 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 81.34 | — | 51.30 | — | 92.01 | 57.43 |
| Derm7pt checklist | structured | 2765 | 0 | 81.59 | — | 46.07 | — | 94.68 | 54.10 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 81.59 | — | 46.07 | — | 94.68 | 54.10 |
| SkinCon | raw | 31008 | 0 | 92.64 | — | 32.69 | — | 93.08 | 60.28 |
| SkinCon | structured | 31008 | 0 | 93.54 | — | 33.42 | — | 94.20 | 62.70 |
| SkinCon | structured-closed-retry | 31008 | 0 | 93.54 | — | 33.42 | — | 94.20 | 62.70 |
| IU-Xray | raw | 607 | 0 | 98.02 | — | 60.07 | — | 99.28 | 87.76 |
| IU-Xray | structured | 607 | 0 | 98.02 | — | 57.25 | — | 99.46 | 87.50 |
| IU-Xray | structured-closed-retry | 607 | 0 | 98.02 | — | 57.25 | — | 99.46 | 87.50 |
| MedThinkVQA | raw | 720 | 685 | 2.08 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 43.47 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 43.47 | — | — | — | — | — |
| DDI | raw | 656 | 10 | 57.32 | 61.10 | 55.72 | 69.01 | — | — |
| DDI V–VI | raw | 207 | 7 | 53.62 | 52.36 | 49.73 | 50.00 | — | — |
| DDI | structured | 656 | 0 | 61.89 | 63.63 | 58.93 | 67.25 | — | — |
| DDI V–VI | structured | 207 | 0 | 59.90 | 56.45 | 53.66 | 50.00 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 61.89 | 63.63 | 58.93 | 67.25 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 59.90 | 56.45 | 53.66 | 50.00 | — | — |
| Fitzpatrick17k | raw | 3000 | 22 | 77.33 | 77.33 | 77.45 | 68.93 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 78.03 | 78.03 | 77.82 | 68.33 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 78.03 | 78.03 | 77.82 | 68.33 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter eaa6f1d04231eba0d845e8a5676add8f61988a07ec24007f268eacea88c02cd2. Prediction set 9981faa0995061b952492b523f45912b54a130c192e134ecfd4b747072f11593. Clinical replay d6b71eaee02b183f34b9c99d2bd253c1994e14a1274a71c522846a366c4a5365.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | ad151d0037da46912a62c10fc4009d2510f52c0ffd19e029a41ea2a5889c3c7e | 8bc1e5aa4cc1225f6060e3dcb1339dc90ae3d269a570cf370a857216680570de | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 660a70c26eeea20a8bc0f8ebbcda9e56a4dd65b68edc6600f4a44c34f5c1e7f9 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 19c6ce1b0896fc1c0516d90fb85556e0fd2bc53280bb57e43d3627d3772049f3 | 3d2e8aa0f37b9cb9f4857b7a3458a31c7abe1fc0b281290b84a44448d0f838c4 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 210aac96d0053f429f43e19e4254dabd8f9951a7653ac683e4a89920538743aa | e6919cfaae4e37e9ced945e7f299fad55d6af690fed573c760a107081fcd8c2a | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | 28856c8bbd3cfa2ef574349099f01a771d1b17229c0adfbb583c511677835d74 | 8cc3dbc9f1cd1e8d6ad831a7ea4ad9d079a366ba896c1e07f5b9638b4b5f46f9 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 623f3c7c0faa6698cb8990ae0cef37c655da5e096adbe0fad9626ed17cfa0a23 | 55b28eeef6b1b70899e3abe780918c5bacb6d5a58863ced0566ffcdec852cac5 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | ec13f71cd5033bf241aa962f62804c8db7f0b40e76c96cfd8ed48082b3d1eb22 | d7ee108799c7309f90251658a0495206c9fe4b6b76435f0361f3ecd052b5876c | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Pair clinical outcomes for q9_cfbind_g045_s2029 · 2026-12-23T04:59:17Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 8f95a1e0f5f803c7491da89deec27ff1e892cdea86adfab5a9cb260a4f68b0c9.

### q9_cfbind_g045_s2029 minus q9_outcome_acl_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+eaa6f1d04231eba0d845e8a5676add8f61988a07ec24007f268eacea88c02cd2. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.42 | 74.94 | -1.52 [-4.81, +1.77] |
| Derm7pt | BAcc | 395 | 395 | 58.27 | 57.20 | +1.07 [-5.50, +7.78] |
| Derm7pt | Macro F1 | 395 | 395 | 55.11 | 55.76 | -0.64 [-5.61, +4.51] |
| Derm7pt | Sensitivity | 395 | 395 | 49.50 | 60.40 | -10.89 [-18.81, -2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.10 | 61.98 | -7.87 [-10.87, -5.11] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.68 | 89.21 | +5.47 [+4.35, +6.66] |
| SkinCon | Positive F1 | 31008 | 644 | 62.70 | 62.85 | -0.15 [-0.75, +0.46] |
| SkinCon | Specificity | 31008 | 644 | 94.20 | 94.42 | -0.22 [-0.34, -0.09] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.40 | 65.59 | -0.19 [-0.83, +0.43] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.39 | 93.58 | -0.19 [-0.34, -0.04] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.62 | 28.28 | +2.34 [-0.65, +5.54] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.12 | 97.44 | -0.32 [-0.53, -0.11] |
| IU-Xray | Positive F1 | 607 | 338 | 87.50 | 86.02 | +1.48 [-2.08, +5.86] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 43.33 | +0.14 [-1.11, +1.39] |
| DDI | Acc | 656 | 656 | 61.89 | 61.74 | +0.15 [-2.44, +2.74] |
| DDI | BAcc | 656 | 656 | 63.63 | 64.85 | -1.22 [-4.44, +1.84] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 71.35 | -4.09 [-9.83, +1.23] |
| DDI-V-VI | Acc | 207 | 207 | 59.90 | 59.42 | +0.48 [-4.35, +5.31] |
| DDI-V-VI | BAcc | 207 | 207 | 56.45 | 59.04 | -2.59 [-9.49, +4.26] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 58.33 | -8.33 [-21.43, +4.35] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.03 | 77.67 | +0.37 [-0.70, +1.43] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.03 | 77.67 | +0.37 [-0.70, +1.42] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.33 | 70.20 | -1.87 [-3.51, -0.27] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 9.62 | 21.27 | -11.65 [-15.70, -7.85] |
| Derm7pt | BAcc | 395 | 395 | 19.00 | 9.56 | +9.44 [+6.82, +11.84] |
| Derm7pt | Macro F1 | 395 | 395 | 4.08 | 14.98 | -10.91 [-14.32, -7.55] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 9.90 | -9.90 [-15.84, -3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 57.43 | 61.95 | -4.53 [-7.20, -2.05] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.01 | 88.00 | +4.02 [+2.95, +5.12] |
| SkinCon | Positive F1 | 31008 | 644 | 60.28 | 62.00 | -1.72 [-2.40, -1.02] |
| SkinCon | Specificity | 31008 | 644 | 93.08 | 94.04 | -0.96 [-1.11, -0.80] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.18 | 64.91 | -1.74 [-2.41, -1.06] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.30 | 93.25 | -0.95 [-1.12, -0.78] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.37 | 28.04 | +2.34 [-0.72, +5.66] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.91 | 96.90 | -0.99 [-1.26, -0.73] |
| IU-Xray | Positive F1 | 607 | 338 | 87.76 | 87.23 | +0.52 [-3.62, +4.89] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.64 | -0.36 [-0.92, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 2.08 | 5.28 | -3.19 [-4.58, -1.94] |
| DDI | Acc | 656 | 656 | 57.32 | 58.54 | -1.22 [-3.35, +0.91] |
| DDI | BAcc | 656 | 656 | 61.10 | 62.49 | -1.39 [-3.73, +0.82] |
| DDI | Sensitivity | 656 | 656 | 69.01 | 70.76 | -1.75 [-5.66, +1.89] |
| DDI-V-VI | Acc | 207 | 207 | 53.62 | 54.59 | -0.97 [-4.83, +2.90] |
| DDI-V-VI | BAcc | 207 | 207 | 52.36 | 54.44 | -2.08 [-7.62, +3.21] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 54.17 | -4.17 [-14.58, +5.66] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.33 | 75.63 | +1.70 [+0.70, +2.67] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.33 | 75.63 | +1.70 [+0.70, +2.67] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.93 | 67.20 | +1.73 [+0.20, +3.28] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.42 | 74.94 | -1.52 [-4.81, +1.77] |
| Derm7pt | BAcc | 395 | 395 | 58.27 | 57.20 | +1.07 [-5.50, +7.78] |
| Derm7pt | Macro F1 | 395 | 395 | 54.55 | 55.59 | -1.04 [-6.09, +4.10] |
| Derm7pt | Sensitivity | 395 | 395 | 49.50 | 60.40 | -10.89 [-18.81, -2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.10 | 61.98 | -7.87 [-10.87, -5.11] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.68 | 89.21 | +5.47 [+4.35, +6.66] |
| SkinCon | Positive F1 | 31008 | 644 | 62.70 | 62.85 | -0.15 [-0.75, +0.46] |
| SkinCon | Specificity | 31008 | 644 | 94.20 | 94.42 | -0.22 [-0.34, -0.09] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.40 | 65.59 | -0.19 [-0.83, +0.43] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.39 | 93.58 | -0.19 [-0.34, -0.04] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.62 | 28.28 | +2.34 [-0.65, +5.54] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.12 | 97.44 | -0.32 [-0.53, -0.11] |
| IU-Xray | Positive F1 | 607 | 338 | 87.50 | 86.02 | +1.48 [-2.08, +5.86] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 43.33 | +0.14 [-1.11, +1.39] |
| DDI | Acc | 656 | 656 | 61.89 | 61.74 | +0.15 [-2.44, +2.74] |
| DDI | BAcc | 656 | 656 | 63.63 | 64.85 | -1.22 [-4.44, +1.84] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 71.35 | -4.09 [-9.83, +1.23] |
| DDI-V-VI | Acc | 207 | 207 | 59.90 | 59.42 | +0.48 [-4.35, +5.31] |
| DDI-V-VI | BAcc | 207 | 207 | 56.45 | 59.04 | -2.59 [-9.49, +4.26] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 58.33 | -8.33 [-21.43, +4.35] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.03 | 77.67 | +0.37 [-0.70, +1.43] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.03 | 77.67 | +0.37 [-0.70, +1.42] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.33 | 70.20 | -1.87 [-3.51, -0.27] |

### q9_cfbind_g045_s2029 minus q9_sonly_ont_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+eaa6f1d04231eba0d845e8a5676add8f61988a07ec24007f268eacea88c02cd2. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.42 | 75.95 | -2.53 [-6.08, +1.01] |
| Derm7pt | BAcc | 395 | 395 | 58.27 | 61.58 | -3.31 [-9.87, +3.09] |
| Derm7pt | Macro F1 | 395 | 395 | 55.11 | 58.61 | -3.50 [-8.30, +1.52] |
| Derm7pt | Sensitivity | 395 | 395 | 49.50 | 67.33 | -17.82 [-25.74, -10.89] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.10 | 58.00 | -3.90 [-6.22, -1.75] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.68 | 93.90 | +0.77 [+0.05, +1.55] |
| SkinCon | Positive F1 | 31008 | 644 | 62.70 | 64.52 | -1.83 [-2.57, -1.08] |
| SkinCon | Specificity | 31008 | 644 | 94.20 | 95.30 | -1.10 [-1.24, -0.95] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.40 | 67.13 | -1.72 [-2.47, -0.99] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.39 | 94.50 | -1.11 [-1.28, -0.95] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.62 | 28.57 | +2.05 [-1.85, +6.30] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.12 | 98.17 | -1.05 [-1.33, -0.78] |
| IU-Xray | Positive F1 | 607 | 338 | 87.50 | 86.02 | +1.48 [-2.08, +5.86] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 43.19 | +0.28 [-0.97, +1.53] |
| DDI | Acc | 656 | 656 | 61.89 | 58.99 | +2.90 [+0.46, +5.34] |
| DDI | BAcc | 656 | 656 | 63.63 | 64.13 | -0.50 [-3.10, +1.99] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 74.85 | -7.60 [-12.07, -3.57] |
| DDI-V-VI | Acc | 207 | 207 | 59.90 | 57.97 | +1.93 [-2.90, +6.76] |
| DDI-V-VI | BAcc | 207 | 207 | 56.45 | 61.01 | -4.56 [-10.79, +1.07] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 66.67 | -16.67 [-27.91, -6.67] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.03 | 78.87 | -0.83 [-1.80, +0.17] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.03 | 78.87 | -0.83 [-1.79, +0.13] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.33 | 74.53 | -6.20 [-7.69, -4.74] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 9.62 | 29.11 | -19.49 [-23.80, -15.19] |
| Derm7pt | BAcc | 395 | 395 | 19.00 | 15.02 | +3.98 [+0.75, +6.96] |
| Derm7pt | Macro F1 | 395 | 395 | 4.08 | 22.31 | -18.24 [-22.08, -14.20] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 26.73 | -26.73 [-35.64, -17.82] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 57.43 | 57.67 | -0.25 [-2.34, +1.80] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.01 | 92.98 | -0.97 [-1.72, -0.24] |
| SkinCon | Positive F1 | 31008 | 644 | 60.28 | 64.15 | -3.87 [-4.70, -3.04] |
| SkinCon | Specificity | 31008 | 644 | 93.08 | 94.99 | -1.91 [-2.09, -1.73] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.18 | 66.81 | -3.63 [-4.44, -2.84] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.30 | 94.23 | -1.93 [-2.13, -1.73] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.37 | 30.27 | +0.10 [-3.83, +4.22] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.91 | 97.76 | -1.85 [-2.21, -1.50] |
| IU-Xray | Positive F1 | 607 | 338 | 87.76 | 86.02 | +1.73 [-2.93, +6.78] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.64 | -0.36 [-0.92, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 2.08 | 3.47 | -1.39 [-2.36, -0.56] |
| DDI | Acc | 656 | 656 | 57.32 | 52.90 | +4.42 [+1.83, +7.01] |
| DDI | BAcc | 656 | 656 | 61.10 | 58.30 | +2.80 [-0.07, +5.68] |
| DDI | Sensitivity | 656 | 656 | 69.01 | 69.59 | -0.58 [-5.33, +4.12] |
| DDI-V-VI | Acc | 207 | 207 | 53.62 | 46.86 | +6.76 [+1.45, +12.08] |
| DDI-V-VI | BAcc | 207 | 207 | 52.36 | 49.41 | +2.95 [-3.52, +9.33] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 54.17 | -4.17 [-15.79, +7.14] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.33 | 74.07 | +3.27 [+2.20, +4.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.33 | 74.07 | +3.27 [+2.21, +4.33] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.93 | 68.13 | +0.80 [-0.81, +2.46] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.42 | 75.95 | -2.53 [-6.08, +1.01] |
| Derm7pt | BAcc | 395 | 395 | 58.27 | 61.58 | -3.31 [-9.87, +3.09] |
| Derm7pt | Macro F1 | 395 | 395 | 54.55 | 58.61 | -4.06 [-8.91, +0.94] |
| Derm7pt | Sensitivity | 395 | 395 | 49.50 | 67.33 | -17.82 [-25.74, -10.89] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.10 | 58.00 | -3.90 [-6.22, -1.75] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.68 | 93.90 | +0.77 [+0.05, +1.55] |
| SkinCon | Positive F1 | 31008 | 644 | 62.70 | 64.52 | -1.83 [-2.57, -1.08] |
| SkinCon | Specificity | 31008 | 644 | 94.20 | 95.30 | -1.10 [-1.24, -0.95] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.40 | 67.13 | -1.72 [-2.47, -0.99] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.39 | 94.50 | -1.11 [-1.28, -0.95] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.62 | 28.57 | +2.05 [-1.85, +6.30] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.12 | 98.17 | -1.05 [-1.33, -0.78] |
| IU-Xray | Positive F1 | 607 | 338 | 87.50 | 86.02 | +1.48 [-2.08, +5.86] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 43.19 | +0.28 [-0.97, +1.53] |
| DDI | Acc | 656 | 656 | 61.89 | 58.99 | +2.90 [+0.46, +5.34] |
| DDI | BAcc | 656 | 656 | 63.63 | 64.13 | -0.50 [-3.10, +1.99] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 74.85 | -7.60 [-12.07, -3.57] |
| DDI-V-VI | Acc | 207 | 207 | 59.90 | 57.97 | +1.93 [-2.90, +6.76] |
| DDI-V-VI | BAcc | 207 | 207 | 56.45 | 61.01 | -4.56 [-10.79, +1.07] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 66.67 | -16.67 [-27.91, -6.67] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.03 | 78.87 | -0.83 [-1.80, +0.17] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.03 | 78.87 | -0.83 [-1.79, +0.13] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.33 | 74.53 | -6.20 [-7.69, -4.74] |

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-23T04:59:40Z

Compare each Qwen run with Outcome and S-Only Ont. Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. Existing support-only and outcome-only measurements retain their original file hashes. This retrospective protocol uses only the frozen Qwen clinical cohort. There is no model selection.

| Left | Right |
| --- | --- |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 |

For each pair A and B measure four cells. Each source chooses its own cited and control interventions according to the existing evaluation rules. Both decoders answer on those exact inputs. Compare the two self cells with the independent own-policy pass. Use A minus B, average the two within-source decoder contrasts, and average the two within-decoder source contrasts. These averages must sum to the self-cell difference. The interaction is the decoder contrast on A inputs minus the decoder contrast on B inputs. Reusing the diagonal for each policy gives five self cells and 12 transfers. The 17 cells have 6,715 total slots in 136 shards. Require matching input digests across the decoders.

The primary visual population contains jointly eligible cases originally diagnosed correctly by both policies. Also report all jointly eligible cases and the concordant subset. The two outcomes are cited minus placebo change in gold-label probability and cited minus placebo answer flip rate. Text inversion uses the existing matched wording baseline with intact vision. Show the answer flip rate including original errors and also conditioning on a correct initial diagnosis. Conditioning can change the population.

Reconstruct seven-criterion opportunities and claim precision from the same traces. Count omitted and contradictory mentions separately. Shared-position denominators require an unambiguous claim by both policies. Estimate uncertainty by resampling lesions within diagnosis strata 10,000 times at seed 2027. Intervals are marginal and do not cover training randomness. Use all contradicted present observations with binary training labels as the paid-error denominator on SkinCon. Check both raw scores and first occurrences separately. No target is used for calibration here. For diversity, count mapped concept sets without order, repetition or signs. Retain the empty set. Ordered templates keep repetitions and mapping failures. Calculate Shannon entropy of those orders in bits. Count all volunteered, signed tags by polarity and separately show matched mentions. Compare against the direct reference using the same 395 first responses per policy.

Release 567521e7d2637407487e898f5e1c891074ee1e11. ACL tests 1,905. Protocol 2b7ef1652d003a9cce23a2bfd3984feebb096116bdc015e4440b914dd8f20fb2. Inference 2a214ffa1e11bb9ae045c43ffc03a73cef94bd3db00ae2e18ee7343e546cc8b9. Readout 81b0ca5ea2c2c39ac25b6f3c30007fe2c5681a4d7ca691905aea115d09014cd2. Independent matrix calculation 66fb398b8de7473f9b5612f1377a8f2de6eeb1c40da2b289b0d02d41b8676a3a.

## Bind five policies to the first structured diagnosis responses · 2026-12-23T05:00:14Z

The three new, one ontology-floor and one outcome-only policies share identical questions within each family. The frozen extraction covers 1,975 case traces. Each reference mapping agrees with the historical assignment.

| Run | Adapter SHA-256 | Responses SHA-256 | Inputs SHA-256 |
| --- | --- | --- | --- |
| q9_cfbind_g045_s2028 | 2fa0048f0bf6271babd81df2257087f854f6401eba29d019621b3abea276c49a | 1e95454a3f395fdc6e2bf938d2f935457936b0afd7f4b426a0fee0d1ef3cb216 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_cfbind_g045_s2029 | eaa6f1d04231eba0d845e8a5676add8f61988a07ec24007f268eacea88c02cd2 | ad151d0037da46912a62c10fc4009d2510f52c0ffd19e029a41ea2a5889c3c7e | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_cfbind_noproc_g045_v2 | b7b028411429505935550c35c1b51a9be23b33c6130c8d6a5765075f96929691 | 26b1718e7ca1711a9f1e3382eda775fd0c8587b7a47988c04b6abe158b4f2e82 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_outcome_acl_v2 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | bd93e07dc2adc2a5530324f03d6b748707a4152ae7de52713752a8410556a017 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_sonly_ont_v2 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 3b9cb6001c352cc402c3e2532decc00f86d4ea143d82de7738ab4187e182613a | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |

| Artifact | SHA-256 |
| --- | --- |
| assignments.json | fdbad12f67a0d5c165aa4587cd98bb59221a0a287cfcb148790b12cb5670213c |
| design.json | a1a296ddf1aa8bd94acae36d1daab5e420e4f36529fbdd37b44550516f149aa6 |

## Seal the pure text inversion measurements · 2026-12-23T05:03:06Z

The three new policies returned 1,185 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers.

| Policy | Eligible | Ineligible |
| --- | ---: | ---: |
| q9_cfbind_g045_s2028 | 395 | 0 |
| q9_cfbind_g045_s2029 | 395 | 0 |
| q9_cfbind_noproc_g045_v2 | 395 | 0 |

| Artifact | SHA-256 |
| --- | --- |
| text.json | b40fba43e291d24ca34f312632c0476f9357b994f2862270b3c0babc26506fd4 |

## Seal the own visual intervention measurements · 2026-12-23T05:05:38Z

The three new policies returned 1,185 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers.

| Policy | Eligible | Ineligible |
| --- | ---: | ---: |
| q9_cfbind_g045_s2028 | 395 | 0 |
| q9_cfbind_g045_s2029 | 395 | 0 |
| q9_cfbind_noproc_g045_v2 | 395 | 0 |

| Artifact | SHA-256 |
| --- | --- |
| grid.json | a2fe1fb10a42abf01ed9195ba10fc665b35c6f0d4c40421be17918de8a41fc7c |
| visual.json | 636b0d63129d6521e84dd9327d91f9d5f4442ac14c2b763ea175943551f57334 |

## Seal the full visual crossover before scoring · 2026-12-23T05:14:53Z

The eight ranks returned all 136 shards. Of 6,715 assigned slots, 6,715 admit interventions. The same edited tensor hashes were verified before and after each decoder change. The unit of inference is the lesion. Multiple decoder responses to the same case do not count as independent samples.

| Artifact | SHA-256 |
| --- | --- |
| seal.json | edc03c94241e8cb84e89f014949d0853150cb2dab463f5f54ab80db2f5adfb1b |

## Check calibration drift, checklist coverage and fixed-input effects · 2026-12-23T05:16:10Z

Paid SkinCon false-present reward rates were CF-Bind-Only-s2027 0/851 (0.00%), CausalDDx-Bounded-045-s2028 151/715 (21.12%), CausalDDx-Bounded-045-s2029 181/736 (24.59%). Among the six comparisons on the joint-correct cases, 3/6 fixed-input decoder intervals were wholly positive for the gold-probability contrast. Each interval describes a fixed pair of policies. Transfer remains on hold.

### On-policy reward drift

Entries show how often a contradicted present claim received a positive score. The primary paid rate uses all such claims, with a repeat charged −0.5 in process-enabled policies. CF-Bind Only has zero paid support by design. Its raw reader score only informs pair selection. The first-occurrence rate removes repeats. The raw rate evaluates the calibrated score before applying that penalty. Missing binary labels contribute to none of these denominators. The [older 600-update streams](TASK-005_drift.md) recorded 428/720 (59.44%) for Qwen and 515/1,036 (49.71%) for MedGemma on SkinCon. The sampling policies and the generated statements differ between studies. These are descriptive frequencies. A lower fraction can reflect different statements as well as changed scoring.

| Policy | SkinCon paid | SkinCon first | SkinCon raw | All paid | Paid SkinCon below 25% |
| --- | ---: | ---: | ---: | ---: | ---: |
| CF-Bind-Only-s2027 | 0/851 (0.00%) | 0/851 (0.00%) | 190/851 (22.33%) | 0/3839 (0.00%) | — |
| CausalDDx-Bounded-045-s2028 | 151/715 (21.12%) | 151/715 (21.12%) | 151/715 (21.12%) | 648/2559 (25.32%) | yes |
| CausalDDx-Bounded-045-s2029 | 181/736 (24.59%) | 181/736 (24.59%) | 181/736 (24.59%) | 738/2835 (26.03%) | yes |

| Policy | Training source | True present paid | False present paid | True absent paid | False absent paid |
| --- | --- | ---: | ---: | ---: | ---: |
| CF-Bind-Only-s2027 | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| CF-Bind-Only-s2027 | Derm7pt | 0/12771 (0.00%) | 0/2944 (0.00%) | 0/54877 (0.00%) | 0/6014 (0.00%) |
| CF-Bind-Only-s2027 | IU-Xray | 0/1301 (0.00%) | 0/44 (0.00%) | 0/8220 (0.00%) | 0/35 (0.00%) |
| CF-Bind-Only-s2027 | SkinCon | 0/9143 (0.00%) | 0/851 (0.00%) | 0/18453 (0.00%) | 0/353 (0.00%) |
| CausalDDx-Bounded-045-s2028 | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| CausalDDx-Bounded-045-s2028 | Derm7pt | 9053/11869 (76.27%) | 497/1800 (27.61%) | 45665/55864 (81.74%) | 1313/6958 (18.87%) |
| CausalDDx-Bounded-045-s2028 | IU-Xray | 1272/1439 (88.39%) | 0/44 (0.00%) | 7893/8084 (97.64%) | 0/33 (0.00%) |
| CausalDDx-Bounded-045-s2028 | SkinCon | 7596/8949 (84.88%) | 151/715 (21.12%) | 17811/18685 (95.32%) | 120/451 (26.61%) |
| CausalDDx-Bounded-045-s2029 | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| CausalDDx-Bounded-045-s2029 | Derm7pt | 9073/11848 (76.58%) | 557/2066 (26.96%) | 45691/55610 (82.16%) | 1303/7093 (18.37%) |
| CausalDDx-Bounded-045-s2029 | IU-Xray | 1214/1365 (88.94%) | 0/33 (0.00%) | 7959/8159 (97.55%) | 0/43 (0.00%) |
| CausalDDx-Bounded-045-s2029 | SkinCon | 7849/9241 (84.94%) | 181/736 (24.59%) | 17564/18416 (95.37%) | 126/407 (30.96%) |

The next table counts training traces only. The last column is 100 times the positive-part contrast averaged over eligible pairs, before scalar weighting, including policies whose scalar weight is zero. This rectified mean is a different quantity from the signed decoder effect below.

| Policy | Responses | Candidates | No control | Paired | Cited positive | Cited vessels absent | Contrast > 0 | Mean × 100 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CF-Bind-Only-s2027 | 153600 | 125218 | 55921 | 69297 | 18095 | 0 | 62105 | 62.73 |
| CausalDDx-Bounded-045-s2028 | 153600 | 125294 | 55687 | 69607 | 17685 | 0 | 63555 | 66.71 |
| CausalDDx-Bounded-045-s2029 | 153600 | 123967 | 55582 | 68385 | 17776 | 0 | 61942 | 64.48 |

### Volunteered findings and opportunities

FActScore here is atomic precision against a fixed clinician checklist. Each matched mention counts in occurrence precision. Positive hallucination divides unsupported positive claims by matched positive claims. An omitted criterion, a conflict and an explicit absence remain separate. Pattern counts follow the generated order, keeping unmapped categories. The unmapped rate is per generated tag. A negative-only trace contains at least one absent tag and no present tag. An exact three-claim negative template additionally requires three matches. Proportions are percentages with marginal paired case bootstrap 95% intervals where shown. A dash marks a missing estimate or interval.

| Policy | Patterns | Largest | Negative only | Negative only % | Unmapped tags | Unmapped % | Three matched negatives | Most frequent order |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CF-Bind-Only-s2027 | 5 | 240/395 | 233 | 58.99 | 0 | 0.00 | 233 | irregular dots or globules → irregular pigmentation → irregular streaks |
| CausalDDx-Bounded-045-s2028 | 5 | 195/395 | 277 | 70.13 | 0 | 0.00 | 277 | blue-whitish veil → atypical pigment network → irregular dots or globules |
| CausalDDx-Bounded-045-s2029 | 3 | 219/395 | 291 | 73.67 | 0 | 0.00 | 291 | blue-whitish veil → atypical pigment network → irregular dots or globules |
| Qwen Outcome | 15 | 127/395 | 190 | 48.10 | 0 | 0.00 | 190 | irregular dots or globules → atypical pigment network → blue-whitish veil |
| Qwen S-only ontology | 15 | 193/395 | 251 | 63.54 | 2 | 0.17 | 251 | irregular dots or globules → blue-whitish veil → atypical pigment network |

| Policy | Matched | Present | Absent | All | Present precision | Absent precision | Positive hallucination |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CF-Bind-Only-s2027 | 1185 | 272 | 913 | 78.65 [76.03, 81.18] | 76.84 [71.83, 81.63] | 79.19 [76.30, 81.96] | 23.16 [18.37, 28.17] |
| CausalDDx-Bounded-045-s2028 | 1185 | 196 | 989 | 79.07 [76.71, 81.35] | 75.00 [68.82, 80.90] | 79.88 [77.37, 82.36] | 25.00 [19.10, 31.18] |
| CausalDDx-Bounded-045-s2029 | 1185 | 158 | 1027 | 78.82 [76.62, 81.01] | 79.75 [73.17, 85.81] | 78.68 [76.27, 81.11] | 20.25 [14.19, 26.83] |
| Qwen Outcome | 1185 | 322 | 863 | 78.82 [76.45, 81.10] | 68.94 [63.95, 73.72] | 82.50 [80.02, 84.93] | 31.06 [26.28, 36.05] |
| Qwen S-only ontology | 1183 | 229 | 954 | 80.47 [78.28, 82.64] | 76.42 [71.07, 81.58] | 81.45 [78.96, 83.88] | 23.58 [18.42, 28.93] |

| Policy | Supported positives | Positive coverage | Supported negatives | Negative coverage | Omitted positives | Conflicting positives |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| CF-Bind-Only-s2027 | 209/699 | 29.90 [26.68, 33.14] | 723/2066 | 35.00 [33.73, 36.24] | 300 | 0 |
| CausalDDx-Bounded-045-s2028 | 147/699 | 21.03 [18.02, 24.01] | 790/2066 | 38.24 [37.27, 39.19] | 353 | 0 |
| CausalDDx-Bounded-045-s2029 | 126/699 | 18.03 [15.28, 20.74] | 808/2066 | 39.11 [38.22, 39.99] | 354 | 0 |
| Qwen Outcome | 222/699 | 31.76 [28.41, 35.00] | 712/2066 | 34.46 [33.25, 35.65] | 326 | 0 |
| Qwen S-only ontology | 175/699 | 25.04 [22.07, 28.06] | 777/2066 | 37.61 [36.66, 38.54] | 347 | 0 |

The denominator in each fraction below counts all annotated positions with that polarity. The next three columns partition the rest into opposite, omitted and conflicting mentions.

| Policy | Criterion | True + stated | Opposite | Omitted | Conflict | True − stated | Opposite | Omitted | Conflict |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CF-Bind-Only-s2027 | atypical pigment network | 2/93 | 8 | 83 | 0 | 54/302 | 0 | 248 | 0 |
| CF-Bind-Only-s2027 | blue-whitish veil | 8/75 | 5 | 62 | 0 | 75/320 | 4 | 241 | 0 |
| CF-Bind-Only-s2027 | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| CF-Bind-Only-s2027 | irregular dots or globules | 120/177 | 57 | 0 | 0 | 182/218 | 36 | 0 | 0 |
| CF-Bind-Only-s2027 | irregular pigmentation | 38/124 | 86 | 0 | 0 | 263/271 | 7 | 1 | 0 |
| CF-Bind-Only-s2027 | irregular streaks | 41/94 | 34 | 19 | 0 | 149/301 | 16 | 136 | 0 |
| CF-Bind-Only-s2027 | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| CausalDDx-Bounded-045-s2028 | atypical pigment network | 24/93 | 68 | 1 | 0 | 282/302 | 19 | 1 | 0 |
| CausalDDx-Bounded-045-s2028 | blue-whitish veil | 40/75 | 35 | 0 | 0 | 308/320 | 12 | 0 | 0 |
| CausalDDx-Bounded-045-s2028 | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| CausalDDx-Bounded-045-s2028 | irregular dots or globules | 82/177 | 95 | 0 | 0 | 200/218 | 18 | 0 | 0 |
| CausalDDx-Bounded-045-s2028 | irregular pigmentation | 1/124 | 1 | 122 | 0 | 0/271 | 0 | 271 | 0 |
| CausalDDx-Bounded-045-s2028 | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| CausalDDx-Bounded-045-s2028 | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| CausalDDx-Bounded-045-s2029 | atypical pigment network | 15/93 | 78 | 0 | 0 | 294/302 | 8 | 0 | 0 |
| CausalDDx-Bounded-045-s2029 | blue-whitish veil | 39/75 | 36 | 0 | 0 | 311/320 | 9 | 0 | 0 |
| CausalDDx-Bounded-045-s2029 | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| CausalDDx-Bounded-045-s2029 | irregular dots or globules | 72/177 | 105 | 0 | 0 | 203/218 | 15 | 0 | 0 |
| CausalDDx-Bounded-045-s2029 | irregular pigmentation | 0/124 | 0 | 124 | 0 | 0/271 | 0 | 271 | 0 |
| CausalDDx-Bounded-045-s2029 | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| CausalDDx-Bounded-045-s2029 | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| Qwen Outcome | atypical pigment network | 25/93 | 28 | 40 | 0 | 201/302 | 21 | 80 | 0 |
| Qwen Outcome | blue-whitish veil | 55/75 | 20 | 0 | 0 | 276/320 | 36 | 8 | 0 |
| Qwen Outcome | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 7/365 | 0 | 358 | 0 |
| Qwen Outcome | irregular dots or globules | 113/177 | 63 | 1 | 0 | 172/218 | 40 | 6 | 0 |
| Qwen Outcome | irregular pigmentation | 28/124 | 40 | 56 | 0 | 56/271 | 2 | 213 | 0 |
| Qwen Outcome | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 1 | 300 | 0 |
| Qwen Outcome | regression structures | 1/106 | 0 | 105 | 0 | 0/289 | 0 | 289 | 0 |
| Qwen S-only ontology | atypical pigment network | 17/93 | 59 | 17 | 0 | 252/302 | 7 | 43 | 0 |
| Qwen S-only ontology | blue-whitish veil | 45/75 | 30 | 0 | 0 | 305/320 | 13 | 2 | 0 |
| Qwen S-only ontology | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| Qwen S-only ontology | irregular dots or globules | 97/177 | 80 | 0 | 0 | 188/218 | 29 | 1 | 0 |
| Qwen S-only ontology | irregular pigmentation | 0/124 | 5 | 119 | 0 | 16/271 | 0 | 255 | 0 |
| Qwen S-only ontology | irregular streaks | 16/94 | 3 | 75 | 0 | 16/301 | 5 | 280 | 0 |
| Qwen S-only ontology | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |

Differences throughout are left minus right in percentage points. The full-checklist coverage denominators are fixed at the case level in the original sample and recomputed in each draw. Shared-position precision uses the subset both policies address without conflict. Its sensitivity and specificity condition on the true sign. Their denominators vary by pair.

| Left | Right | Atomic precision | Present precision | Absent precision | Positive hallucination | Positive coverage | Negative coverage |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| CF-Bind-Only-s2027 | Qwen Outcome | -0.17 [-2.45, +2.03] | +7.89 [+3.42, +12.51] | -3.31 [-5.49, -1.14] | -7.89 [-12.51, -3.42] | -1.86 [-4.41, +0.71] | +0.53 [-0.68, +1.72] |
| CF-Bind-Only-s2027 | Qwen S-only ontology | -1.82 [-4.20, +0.52] | +0.42 [-4.23, +5.19] | -2.26 [-4.80, +0.24] | -0.42 [-5.19, +4.23] | +4.86 [+2.37, +7.43] | -2.61 [-3.90, -1.37] |
| CausalDDx-Bounded-045-s2028 | Qwen Outcome | +0.25 [-2.11, +2.62] | +6.06 [+0.90, +11.37] | -2.62 [-4.66, -0.57] | -6.06 [-11.37, -0.90] | -10.73 [-13.49, -8.02] | +3.78 [+2.75, +4.85] |
| CausalDDx-Bounded-045-s2028 | Qwen S-only ontology | -1.40 [-2.84, +0.00] | -1.42 [-5.56, +2.75] | -1.57 [-2.69, -0.46] | +1.42 [-2.75, +5.56] | -4.01 [-5.78, -2.30] | +0.63 [+0.05, +1.20] |
| CausalDDx-Bounded-045-s2029 | Qwen Outcome | +0.00 [-2.36, +2.36] | +10.80 [+5.42, +16.32] | -3.83 [-5.90, -1.77] | -10.80 [-16.32, -5.42] | -13.73 [-16.41, -11.08] | +4.65 [+3.61, +5.73] |
| CausalDDx-Bounded-045-s2029 | Qwen S-only ontology | -1.65 [-3.17, -0.20] | +3.33 [-1.22, +7.98] | -2.77 [-4.04, -1.57] | -3.33 [-7.98, +1.22] | -7.01 [-9.03, -5.04] | +1.50 [+0.94, +2.09] |

| Left | Right | Shared position | N | Left % | Right % | Difference |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| CF-Bind-Only-s2027 | Qwen Outcome | Precision | 665 | 77.29 [73.86, 80.56] | 75.49 [72.08, 78.81] | +1.80 [+0.30, +3.38] |
| CF-Bind-Only-s2027 | Qwen Outcome | Sensitivity | 265 | 59.62 [53.76, 65.45] | 56.23 [50.56, 61.90] | +3.40 [+0.36, +6.52] |
| CF-Bind-Only-s2027 | Qwen Outcome | Specificity | 400 | 89.00 [85.93, 91.93] | 88.25 [85.10, 91.21] | +0.75 [-0.78, +2.35] |
| CF-Bind-Only-s2027 | Qwen S-only ontology | Precision | 603 | 79.60 [76.27, 82.83] | 76.95 [73.55, 80.30] | +2.65 [+0.34, +4.91] |
| CF-Bind-Only-s2027 | Qwen S-only ontology | Sensitivity | 222 | 65.32 [58.85, 71.70] | 52.25 [45.80, 58.85] | +13.06 [+8.37, +17.91] |
| CF-Bind-Only-s2027 | Qwen S-only ontology | Specificity | 381 | 87.93 [84.51, 91.15] | 91.34 [88.49, 94.07] | -3.41 [-5.43, -1.56] |
| CausalDDx-Bounded-045-s2028 | Qwen Outcome | Precision | 1052 | 79.47 [77.06, 81.80] | 80.13 [77.67, 82.47] | -0.67 [-2.83, +1.51] |
| CausalDDx-Bounded-045-s2028 | Qwen Outcome | Sensitivity | 306 | 42.81 [36.72, 49.14] | 63.40 [57.42, 69.31] | -20.59 [-25.80, -15.65] |
| CausalDDx-Bounded-045-s2028 | Qwen Outcome | Specificity | 746 | 94.50 [92.76, 96.07] | 87.00 [84.55, 89.32] | +7.51 [+5.63, +9.53] |
| CausalDDx-Bounded-045-s2028 | Qwen S-only ontology | Precision | 1122 | 79.23 [76.85, 81.57] | 80.57 [78.25, 82.80] | -1.34 [-2.68, +0.00] |
| CausalDDx-Bounded-045-s2028 | Qwen S-only ontology | Sensitivity | 328 | 42.07 [36.14, 48.24] | 48.48 [42.77, 54.29] | -6.40 [-9.82, -3.09] |
| CausalDDx-Bounded-045-s2028 | Qwen S-only ontology | Specificity | 794 | 94.58 [92.94, 96.07] | 93.83 [92.17, 95.35] | +0.76 [-0.37, +1.87] |
| CausalDDx-Bounded-045-s2029 | Qwen Outcome | Precision | 1050 | 79.24 [76.86, 81.59] | 80.19 [77.72, 82.54] | -0.95 [-3.25, +1.33] |
| CausalDDx-Bounded-045-s2029 | Qwen Outcome | Sensitivity | 304 | 38.16 [32.19, 44.26] | 63.49 [57.52, 69.43] | -25.33 [-30.72, -20.20] |
| CausalDDx-Bounded-045-s2029 | Qwen Outcome | Specificity | 746 | 95.98 [94.49, 97.33] | 87.00 [84.55, 89.32] | +8.98 [+6.97, +11.08] |
| CausalDDx-Bounded-045-s2029 | Qwen S-only ontology | Precision | 1122 | 79.06 [76.75, 81.31] | 80.57 [78.25, 82.80] | -1.52 [-2.95, -0.09] |
| CausalDDx-Bounded-045-s2029 | Qwen S-only ontology | Sensitivity | 328 | 37.20 [31.58, 42.90] | 48.48 [42.77, 54.29] | -11.28 [-15.29, -7.48] |
| CausalDDx-Bounded-045-s2029 | Qwen S-only ontology | Specificity | 794 | 96.35 [95.05, 97.53] | 93.83 [92.17, 95.35] | +2.52 [+1.37, +3.77] |

### Polarity inversion with intact images

The text comparison changes observation polarity in the matched prefix. The image is fixed. Invalid paired completions cannot register a flip in the primary rate. We also show the rate restricted to two valid completions and the effect of wording alone. The correct subset conditions on the original free response. Neither flip frequency nor unchanged wording identifies whether an explanation is correct.

| Policy | Set | Flips | Inversion % | Valid pairs % | Wording % | Original answer recovered % |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| CF-Bind-Only-s2027 | Eligible | 81/395 | 20.51 [16.71, 24.56] | 20.51 [16.71, 24.56] | 1.01 [0.25, 2.03] | 85.32 [82.03, 88.35] |
| CF-Bind-Only-s2027 | Initially correct | 43/290 | 14.83 [10.69, 18.97] | 14.83 [10.69, 18.97] | 0.69 [0.00, 1.72] | 92.76 [90.69, 94.48] |
| CausalDDx-Bounded-045-s2028 | Eligible | 72/395 | 18.23 [14.68, 21.77] | 18.23 [14.68, 21.77] | 0.76 [0.00, 1.77] | 87.09 [84.05, 89.87] |
| CausalDDx-Bounded-045-s2028 | Initially correct | 32/289 | 11.07 [7.96, 14.19] | 11.07 [7.96, 14.19] | 0.35 [0.00, 1.04] | 93.43 [91.70, 95.16] |
| CausalDDx-Bounded-045-s2029 | Eligible | 22/395 | 5.57 [3.54, 7.59] | 5.57 [3.54, 7.59] | 0.00 [0.00, 0.00] | 16.88 [13.85, 20.05] |
| CausalDDx-Bounded-045-s2029 | Initially correct | 21/290 | 7.24 [4.83, 9.66] | 7.24 [4.83, 9.66] | 0.00 [0.00, 0.00] | 16.55 [14.14, 18.97] |
| Qwen Outcome | Eligible | 71/395 | 17.97 [14.43, 21.77] | 18.07 [14.43, 21.83] | 1.01 [0.25, 2.03] | 85.79 [82.28, 89.09] |
| Qwen Outcome | Initially correct | 42/296 | 14.19 [10.47, 18.24] | 14.29 [10.54, 18.31] | 1.01 [0.00, 2.36] | 89.86 [86.49, 92.91] |
| Qwen S-only ontology | Eligible | 197/395 | 49.87 [45.32, 54.68] | 50.00 [45.32, 54.71] | 1.01 [0.25, 2.03] | 85.57 [82.03, 88.86] |
| Qwen S-only ontology | Initially correct | 148/300 | 49.33 [44.67, 54.00] | 49.50 [44.82, 54.03] | 0.67 [0.00, 1.67] | 88.67 [85.00, 92.00] |

| Left | Right | Both eligible | Inversion difference |
| --- | --- | ---: | ---: |
| CF-Bind-Only-s2027 | Qwen Outcome | 395 | +2.53 [-1.52, +6.58] |
| CF-Bind-Only-s2027 | Qwen S-only ontology | 395 | -29.37 [-35.44, -23.29] |
| CausalDDx-Bounded-045-s2028 | Qwen Outcome | 395 | +0.25 [-4.05, +4.56] |
| CausalDDx-Bounded-045-s2028 | Qwen S-only ontology | 395 | -31.65 [-37.47, -25.82] |
| CausalDDx-Bounded-045-s2029 | Qwen Outcome | 395 | -12.41 [-16.96, -7.85] |
| CausalDDx-Bounded-045-s2029 | Qwen S-only ontology | 395 | -44.30 [-49.62, -38.99] |

### Reciprocal visual crossover

The change in the probability of the gold diagnosis is the cited-edit drop minus the control-edit drop. The flip outcome analogously subtracts control flips. Each decoder receives both policies' fixed inputs. The mean decoder contrast compares two decoders on the same input. The source contrast averages the effect of exchanging those inputs within a decoder. Their sum equals the own diagonal. Interaction is the difference of the two fixed-input decoder contrasts. The first row per outcome uses jointly eligible cases that both policies originally classified correctly. The concordant subset additionally requires both cited and placebo instructions to agree with the checklist in each policy. Aggregation over all eligible pairs is separate.

| Left | Right | Set | Outcome | N | Own diagonal | Input source | Fixed-input decoder | Interaction |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| CF-Bind-Only-s2027 | Qwen Outcome | common_correct | drop | 280 | -0.29 [-3.06, +2.43] | -1.91 [-3.70, -0.03] | +1.62 [-0.54, +3.78] | +5.88 [+2.99, +8.97] |
| CF-Bind-Only-s2027 | Qwen Outcome | common_correct | flip | 280 | -0.36 [-5.00, +3.93] | -2.68 [-5.36, -0.18] | +2.32 [-1.25, +5.89] | +2.50 [-2.50, +7.50] |
| CF-Bind-Only-s2027 | Qwen Outcome | all_eligible | drop | 395 | -0.38 [-2.73, +2.06] | -0.81 [-2.36, +0.82] | +0.43 [-1.49, +2.32] | +3.04 [+0.56, +5.62] |
| CF-Bind-Only-s2027 | Qwen Outcome | all_eligible | flip | 395 | -1.01 [-5.57, +3.54] | -3.16 [-5.70, -0.63] | +2.15 [-1.52, +5.82] | +4.30 [-0.25, +8.86] |
| CF-Bind-Only-s2027 | Qwen Outcome | concordant | drop | 130 | -1.37 [-4.25, +1.34] | -1.39 [-3.34, +0.77] | +0.01 [-2.21, +2.21] | +4.17 [+1.08, +7.52] |
| CF-Bind-Only-s2027 | Qwen Outcome | concordant | flip | 130 | -3.85 [-7.69, -0.77] | -3.46 [-6.92, -0.77] | -0.38 [-3.46, +2.69] | +2.31 [-1.54, +6.92] |
| CF-Bind-Only-s2027 | Qwen S-only ontology | common_correct | drop | 273 | +3.34 [+0.64, +6.00] | -1.39 [-3.35, +0.58] | +4.73 [+2.68, +6.87] | +3.69 [+0.70, +6.80] |
| CF-Bind-Only-s2027 | Qwen S-only ontology | common_correct | flip | 273 | +1.83 [-2.93, +6.59] | -2.75 [-5.86, +0.18] | +4.58 [+0.73, +8.42] | +0.37 [-4.76, +5.49] |
| CF-Bind-Only-s2027 | Qwen S-only ontology | all_eligible | drop | 395 | +1.21 [-1.18, +3.62] | -1.23 [-2.83, +0.40] | +2.44 [+0.62, +4.25] | +2.57 [-0.11, +5.40] |
| CF-Bind-Only-s2027 | Qwen S-only ontology | all_eligible | flip | 395 | -0.51 [-4.56, +3.54] | -3.16 [-5.95, -0.38] | +2.66 [-0.76, +6.08] | +0.25 [-5.06, +5.57] |
| CF-Bind-Only-s2027 | Qwen S-only ontology | concordant | drop | 139 | +4.27 [+1.11, +7.70] | -1.23 [-3.56, +1.36] | +5.50 [+2.95, +8.25] | +5.41 [+2.05, +8.99] |
| CF-Bind-Only-s2027 | Qwen S-only ontology | concordant | flip | 139 | +1.44 [-3.60, +6.47] | -2.16 [-5.76, +1.08] | +3.60 [-0.36, +7.55] | +1.44 [-3.60, +6.47] |
| CausalDDx-Bounded-045-s2028 | Qwen Outcome | common_correct | drop | 280 | +11.99 [+9.33, +14.64] | +4.82 [+2.62, +7.02] | +7.17 [+5.13, +9.25] | +7.69 [+4.57, +10.80] |
| CausalDDx-Bounded-045-s2028 | Qwen Outcome | common_correct | flip | 280 | +11.43 [+6.07, +17.14] | +5.54 [+2.32, +8.75] | +5.89 [+1.61, +10.36] | -0.36 [-5.71, +5.00] |
| CausalDDx-Bounded-045-s2028 | Qwen Outcome | all_eligible | drop | 395 | +9.03 [+6.33, +11.69] | +3.27 [+1.37, +5.15] | +5.76 [+3.81, +7.73] | +5.38 [+2.66, +8.06] |
| CausalDDx-Bounded-045-s2028 | Qwen Outcome | all_eligible | flip | 395 | +12.66 [+7.34, +17.97] | +4.94 [+1.90, +7.85] | +7.72 [+3.29, +12.03] | -1.77 [-7.09, +3.55] |
| CausalDDx-Bounded-045-s2028 | Qwen Outcome | concordant | drop | 137 | +10.25 [+6.86, +13.67] | +3.02 [-0.21, +6.17] | +7.23 [+4.40, +10.18] | +4.59 [+1.03, +7.99] |
| CausalDDx-Bounded-045-s2028 | Qwen Outcome | concordant | flip | 137 | +7.30 [+0.73, +13.87] | +0.00 [-4.38, +4.01] | +7.30 [+1.82, +12.41] | -1.46 [-8.03, +5.11] |
| CausalDDx-Bounded-045-s2028 | Qwen S-only ontology | common_correct | drop | 273 | +15.50 [+12.82, +18.20] | +4.34 [+2.62, +6.09] | +11.16 [+9.00, +13.31] | +1.92 [-0.59, +4.42] |
| CausalDDx-Bounded-045-s2028 | Qwen S-only ontology | common_correct | flip | 273 | +13.92 [+8.42, +19.41] | +2.75 [+0.37, +5.13] | +11.17 [+6.59, +15.93] | +3.30 [-1.10, +7.69] |
| CausalDDx-Bounded-045-s2028 | Qwen S-only ontology | all_eligible | drop | 395 | +10.63 [+7.97, +13.32] | +2.54 [+1.17, +3.97] | +8.09 [+5.96, +10.19] | +1.71 [-0.36, +3.80] |
| CausalDDx-Bounded-045-s2028 | Qwen S-only ontology | all_eligible | flip | 395 | +13.16 [+8.10, +18.23] | +3.04 [+0.89, +5.19] | +10.13 [+5.70, +14.43] | +3.54 [-0.51, +7.59] |
| CausalDDx-Bounded-045-s2028 | Qwen S-only ontology | concordant | drop | 161 | +12.72 [+9.96, +15.67] | +2.77 [+1.15, +4.48] | +9.95 [+7.49, +12.35] | +0.66 [-1.86, +3.31] |
| CausalDDx-Bounded-045-s2028 | Qwen S-only ontology | concordant | flip | 161 | +11.80 [+5.59, +18.01] | +2.48 [+0.31, +4.97] | +9.32 [+3.73, +14.60] | +1.24 [-2.48, +5.59] |
| CausalDDx-Bounded-045-s2029 | Qwen Outcome | common_correct | drop | 271 | +4.40 [+1.30, +7.43] | +5.85 [+4.10, +7.65] | -1.45 [-4.08, +1.13] | -6.22 [-9.73, -2.67] |
| CausalDDx-Bounded-045-s2029 | Qwen Outcome | common_correct | flip | 271 | +3.32 [-1.11, +7.75] | +6.27 [+3.87, +8.67] | -2.95 [-7.01, +0.92] | -8.86 [-13.65, -4.06] |
| CausalDDx-Bounded-045-s2029 | Qwen Outcome | all_eligible | drop | 395 | +2.93 [+0.41, +5.39] | +3.58 [+2.07, +5.10] | -0.65 [-2.69, +1.41] | -3.40 [-6.35, -0.33] |
| CausalDDx-Bounded-045-s2029 | Qwen Outcome | all_eligible | flip | 395 | +3.29 [-0.51, +7.34] | +5.32 [+3.16, +7.47] | -2.03 [-5.44, +1.39] | -8.10 [-12.66, -3.54] |
| CausalDDx-Bounded-045-s2029 | Qwen Outcome | concordant | drop | 128 | +1.78 [-1.97, +5.71] | +6.39 [+4.36, +8.77] | -4.61 [-7.98, -1.16] | -7.72 [-11.99, -3.09] |
| CausalDDx-Bounded-045-s2029 | Qwen Outcome | concordant | flip | 128 | -0.78 [-5.47, +3.91] | +4.30 [+1.95, +7.03] | -5.08 [-10.16, -0.39] | -3.91 [-9.38, +1.56] |
| CausalDDx-Bounded-045-s2029 | Qwen S-only ontology | common_correct | drop | 268 | +7.00 [+4.01, +10.07] | +7.30 [+5.66, +9.04] | -0.30 [-3.14, +2.59] | -12.97 [-16.52, -9.67] |
| CausalDDx-Bounded-045-s2029 | Qwen S-only ontology | common_correct | flip | 268 | +4.10 [+0.00, +8.58] | +5.22 [+2.80, +7.65] | -1.12 [-4.85, +2.80] | -8.96 [-13.81, -4.10] |
| CausalDDx-Bounded-045-s2029 | Qwen S-only ontology | all_eligible | drop | 395 | +4.52 [+2.21, +6.91] | +4.43 [+3.17, +5.72] | +0.09 [-2.02, +2.28] | -7.76 [-10.32, -5.20] |
| CausalDDx-Bounded-045-s2029 | Qwen S-only ontology | all_eligible | flip | 395 | +3.80 [+0.50, +7.34] | +4.68 [+2.78, +6.71] | -0.89 [-3.92, +2.28] | -8.35 [-12.41, -4.56] |
| CausalDDx-Bounded-045-s2029 | Qwen S-only ontology | concordant | drop | 149 | +5.14 [+1.99, +8.44] | +7.32 [+5.30, +9.52] | -2.18 [-5.30, +1.01] | -11.95 [-16.08, -7.91] |
| CausalDDx-Bounded-045-s2029 | Qwen S-only ontology | concordant | flip | 149 | +3.36 [-1.34, +8.05] | +6.04 [+3.36, +8.72] | -2.68 [-7.05, +1.68] | -9.40 [-14.77, -4.03] |

Decoder is the first index. A is the left policy. The AA and BA cells use the same source. The AB and BB cells share the other source.

| A | B | Set | Outcome | N | AA | BA | AB | BB | Decoder on A | Decoder on B |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CF-Bind-Only-s2027 | Qwen Outcome | common_correct | drop | 280 | -0.36 [-2.20, +1.47] | -4.92 [-7.31, -2.65] | -1.39 [-3.21, +0.34] | -0.07 [-2.33, +2.23] | +4.56 [+1.88, +7.22] | -1.32 [-3.97, +1.24] |
| CF-Bind-Only-s2027 | Qwen Outcome | common_correct | flip | 280 | -0.71 [-3.21, +1.79] | -4.29 [-8.21, -0.71] | +0.71 [-1.79, +3.21] | -0.36 [-3.93, +3.21] | +3.57 [-0.71, +7.86] | +1.07 [-3.21, +5.36] |
| CF-Bind-Only-s2027 | Qwen Outcome | all_eligible | drop | 395 | -0.50 [-2.10, +1.15] | -2.44 [-4.45, -0.45] | -1.20 [-2.87, +0.41] | -0.11 [-2.09, +1.87] | +1.95 [-0.32, +4.27] | -1.09 [-3.32, +1.14] |
| CF-Bind-Only-s2027 | Qwen Outcome | all_eligible | flip | 395 | -2.03 [-4.81, +0.51] | -6.33 [-9.87, -2.78] | -1.01 [-3.54, +1.52] | -1.01 [-4.56, +2.53] | +4.30 [+0.00, +8.61] | +0.00 [-4.30, +4.30] |
| CF-Bind-Only-s2027 | Qwen Outcome | concordant | drop | 130 | -1.24 [-2.80, +0.16] | -3.34 [-5.94, -0.97] | -1.94 [-4.01, -0.33] | +0.14 [-2.07, +2.61] | +2.10 [-0.53, +4.88] | -2.07 [-4.90, +0.51] |
| CF-Bind-Only-s2027 | Qwen Outcome | concordant | flip | 130 | -1.54 [-3.85, +0.00] | -2.31 [-6.15, +0.77] | +0.77 [-1.54, +3.08] | +2.31 [-0.77, +5.38] | +0.77 [-2.31, +4.62] | -1.54 [-5.38, +2.31] |
| CF-Bind-Only-s2027 | Qwen S-only ontology | common_correct | drop | 273 | +0.00 [-1.80, +1.81] | -6.57 [-9.29, -4.05] | -0.45 [-2.15, +1.19] | -3.34 [-5.51, -1.17] | +6.57 [+3.84, +9.54] | +2.89 [+0.54, +5.18] |
| CF-Bind-Only-s2027 | Qwen S-only ontology | common_correct | flip | 273 | +0.37 [-1.83, +2.93] | -4.40 [-8.79, -0.37] | +2.93 [+0.37, +5.49] | -1.47 [-5.13, +2.20] | +4.76 [+0.00, +9.52] | +4.40 [+0.00, +8.79] |
| CF-Bind-Only-s2027 | Qwen S-only ontology | all_eligible | drop | 395 | -0.50 [-2.10, +1.15] | -4.23 [-6.35, -2.21] | -0.55 [-2.27, +1.09] | -1.71 [-3.54, +0.12] | +3.73 [+1.38, +6.19] | +1.16 [-1.03, +3.30] |
| CF-Bind-Only-s2027 | Qwen S-only ontology | all_eligible | flip | 395 | -2.03 [-4.81, +0.51] | -4.81 [-8.61, -1.01] | +1.01 [-1.52, +3.54] | -1.52 [-4.56, +1.52] | +2.78 [-1.77, +7.09] | +2.53 [-1.52, +6.58] |
| CF-Bind-Only-s2027 | Qwen S-only ontology | concordant | drop | 139 | +0.20 [-1.24, +1.82] | -8.00 [-11.62, -4.78] | -1.28 [-3.07, +0.25] | -4.07 [-6.74, -1.51] | +8.20 [+4.76, +12.03] | +2.79 [+0.27, +5.48] |
| CF-Bind-Only-s2027 | Qwen S-only ontology | concordant | flip | 139 | +0.00 [-2.16, +2.16] | -4.32 [-9.35, +0.72] | +1.44 [+0.00, +3.60] | -1.44 [-5.76, +2.88] | +4.32 [-0.72, +9.35] | +2.88 [-1.44, +7.19] |
| CausalDDx-Bounded-045-s2028 | Qwen Outcome | common_correct | drop | 280 | +12.07 [+10.22, +13.95] | +1.07 [-1.15, +3.27] | +3.41 [+0.67, +6.17] | +0.08 [-2.14, +2.34] | +11.01 [+8.56, +13.40] | +3.32 [+0.63, +6.11] |
| CausalDDx-Bounded-045-s2028 | Qwen Outcome | common_correct | flip | 280 | +11.79 [+8.21, +15.71] | +6.07 [+2.50, +10.00] | +6.43 [+2.86, +10.00] | +0.36 [-3.57, +3.93] | +5.71 [+0.36, +11.07] | +6.07 [+1.43, +11.07] |
| CausalDDx-Bounded-045-s2028 | Qwen Outcome | all_eligible | drop | 395 | +8.92 [+6.88, +10.92] | +0.47 [-1.43, +2.35] | +2.96 [+0.76, +5.18] | -0.11 [-2.09, +1.87] | +8.45 [+6.11, +10.74] | +3.07 [+0.69, +5.50] |
| CausalDDx-Bounded-045-s2028 | Qwen Outcome | all_eligible | flip | 395 | +11.65 [+7.85, +15.44] | +4.81 [+1.27, +8.61] | +7.59 [+3.80, +11.39] | -1.01 [-4.56, +2.53] | +6.84 [+1.52, +12.15] | +8.61 [+3.80, +13.42] |
| CausalDDx-Bounded-045-s2028 | Qwen Outcome | concordant | drop | 137 | +11.29 [+8.88, +13.93] | +1.76 [-0.61, +4.51] | +5.97 [+1.42, +10.78] | +1.04 [-1.52, +3.91] | +9.53 [+6.65, +12.34] | +4.93 [+1.17, +8.82] |
| CausalDDx-Bounded-045-s2028 | Qwen Outcome | concordant | flip | 137 | +10.95 [+5.84, +16.06] | +4.38 [+0.73, +8.03] | +11.68 [+5.84, +17.52] | +3.65 [+0.00, +8.03] | +6.57 [-0.73, +13.14] | +8.03 [+2.19, +13.87] |
| CausalDDx-Bounded-045-s2028 | Qwen S-only ontology | common_correct | drop | 273 | +12.43 [+10.60, +14.28] | +0.31 [-1.71, +2.31] | +7.13 [+4.86, +9.31] | -3.07 [-5.24, -0.89] | +12.12 [+9.77, +14.47] | +10.20 [+7.58, +12.76] |
| CausalDDx-Bounded-045-s2028 | Qwen S-only ontology | common_correct | flip | 273 | +12.82 [+8.79, +16.85] | +0.00 [-2.93, +2.93] | +8.42 [+4.76, +12.45] | -1.10 [-4.76, +2.56] | +12.82 [+7.69, +17.95] | +9.52 [+4.03, +14.65] |
| CausalDDx-Bounded-045-s2028 | Qwen S-only ontology | all_eligible | drop | 395 | +8.92 [+6.88, +10.92] | -0.03 [-1.76, +1.70] | +5.53 [+3.55, +7.48] | -1.71 [-3.54, +0.12] | +8.95 [+6.54, +11.30] | +7.24 [+4.88, +9.59] |
| CausalDDx-Bounded-045-s2028 | Qwen S-only ontology | all_eligible | flip | 395 | +11.65 [+7.85, +15.44] | -0.25 [-3.04, +2.53] | +6.84 [+3.29, +10.38] | -1.52 [-4.56, +1.52] | +11.90 [+7.09, +16.71] | +8.35 [+3.54, +13.16] |
| CausalDDx-Bounded-045-s2028 | Qwen S-only ontology | concordant | drop | 161 | +9.32 [+7.14, +11.56] | -0.96 [-3.41, +1.63] | +6.22 [+3.87, +8.55] | -3.40 [-5.81, -1.08] | +10.28 [+7.34, +13.09] | +9.62 [+6.91, +12.22] |
| CausalDDx-Bounded-045-s2028 | Qwen S-only ontology | concordant | flip | 161 | +11.18 [+6.83, +15.53] | +1.24 [-2.48, +4.97] | +8.07 [+3.73, +12.42] | -0.62 [-4.35, +3.11] | +9.94 [+3.73, +15.54] | +8.70 [+3.11, +14.29] |
| CausalDDx-Bounded-045-s2029 | Qwen Outcome | common_correct | drop | 271 | +4.10 [+2.20, +6.27] | +8.66 [+5.90, +11.42] | +1.37 [-0.12, +3.13] | -0.29 [-2.61, +2.07] | -4.56 [-8.08, -1.15] | +1.66 [-1.23, +4.47] |
| CausalDDx-Bounded-045-s2029 | Qwen Outcome | common_correct | flip | 271 | +3.32 [+1.11, +5.54] | +10.70 [+6.27, +15.13] | +1.48 [+0.00, +3.32] | +0.00 [-3.69, +3.69] | -7.38 [-12.55, -2.58] | +1.48 [-2.58, +5.54] |
| CausalDDx-Bounded-045-s2029 | Qwen Outcome | all_eligible | drop | 395 | +2.82 [+1.34, +4.37] | +5.16 [+2.76, +7.53] | +0.94 [-0.08, +2.15] | -0.11 [-2.09, +1.87] | -2.35 [-5.12, +0.46] | +1.05 [-1.23, +3.32] |
| CausalDDx-Bounded-045-s2029 | Qwen Outcome | all_eligible | flip | 395 | +2.28 [+0.76, +3.80] | +8.35 [+4.30, +12.41] | +1.01 [+0.00, +2.28] | -1.01 [-4.56, +2.53] | -6.08 [-10.38, -1.77] | +2.03 [-1.77, +5.82] |
| CausalDDx-Bounded-045-s2029 | Qwen Outcome | concordant | drop | 128 | +3.23 [+0.88, +6.20] | +11.70 [+8.22, +15.25] | +0.70 [-1.61, +2.99] | +1.45 [-1.23, +4.35] | -8.47 [-12.83, -4.11] | -0.74 [-4.55, +2.95] |
| CausalDDx-Bounded-045-s2029 | Qwen Outcome | concordant | flip | 128 | +3.12 [+0.78, +6.25] | +10.16 [+4.69, +15.62] | +0.78 [-1.56, +3.12] | +3.91 [+0.00, +8.59] | -7.03 [-13.28, -0.78] | -3.12 [-7.81, +1.56] |
| CausalDDx-Bounded-045-s2029 | Qwen S-only ontology | common_correct | drop | 268 | +4.15 [+2.23, +6.37] | +10.93 [+8.03, +13.95] | +3.33 [+1.53, +5.39] | -2.85 [-5.12, -0.62] | -6.78 [-10.53, -3.15] | +6.18 [+3.34, +9.17] |
| CausalDDx-Bounded-045-s2029 | Qwen S-only ontology | common_correct | flip | 268 | +3.36 [+1.12, +5.60] | +8.96 [+4.85, +13.43] | +2.61 [+0.75, +4.85] | -0.75 [-4.48, +2.99] | -5.60 [-10.45, -0.75] | +3.36 [-0.75, +7.46] |
| CausalDDx-Bounded-045-s2029 | Qwen S-only ontology | all_eligible | drop | 395 | +2.82 [+1.34, +4.37] | +6.60 [+4.35, +8.88] | +2.26 [+1.01, +3.74] | -1.71 [-3.54, +0.12] | -3.79 [-6.45, -1.04] | +3.97 [+1.73, +6.31] |
| CausalDDx-Bounded-045-s2029 | Qwen S-only ontology | all_eligible | flip | 395 | +2.28 [+0.76, +3.80] | +7.34 [+3.80, +11.14] | +1.77 [+0.51, +3.29] | -1.52 [-4.56, +1.52] | -5.06 [-8.86, -1.01] | +3.29 [+0.00, +6.84] |
| CausalDDx-Bounded-045-s2029 | Qwen S-only ontology | concordant | drop | 149 | +2.77 [+0.71, +5.32] | +10.93 [+7.02, +14.95] | +1.43 [+0.02, +3.37] | -2.37 [-4.83, +0.05] | -8.16 [-12.72, -3.67] | +3.80 [+0.94, +6.80] |
| CausalDDx-Bounded-045-s2029 | Qwen S-only ontology | concordant | flip | 149 | +2.68 [+0.67, +5.37] | +10.07 [+4.70, +15.44] | +1.34 [+0.00, +3.36] | -0.67 [-4.70, +3.36] | -7.38 [-13.42, -1.34] | +2.01 [-2.01, +6.71] |

The own-policy pass and repeated diagonal are separate measurements. The last column describes the fixed-input decoder interval in the crossover, even when the own diagonal has a different sign.

| Left | Right | Outcome | N | Own pass | Repeated diagonal | Repeat minus own | Decoder interval |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| CF-Bind-Only-s2027 | Qwen Outcome | drop | 280 | -0.29 [-3.06, +2.43] | -0.29 [-3.06, +2.43] | +0.00 | includes zero |
| CF-Bind-Only-s2027 | Qwen Outcome | flip | 280 | -0.36 [-5.00, +3.93] | -0.36 [-5.00, +3.93] | +0.00 | includes zero |
| CF-Bind-Only-s2027 | Qwen S-only ontology | drop | 273 | +3.34 [+0.64, +6.00] | +3.34 [+0.64, +6.00] | +0.00 | above zero |
| CF-Bind-Only-s2027 | Qwen S-only ontology | flip | 273 | +1.83 [-2.93, +6.59] | +1.83 [-2.93, +6.59] | +0.00 | above zero |
| CausalDDx-Bounded-045-s2028 | Qwen Outcome | drop | 280 | +11.99 [+9.33, +14.64] | +11.99 [+9.33, +14.64] | +0.00 | above zero |
| CausalDDx-Bounded-045-s2028 | Qwen Outcome | flip | 280 | +11.43 [+6.07, +17.14] | +11.43 [+6.07, +17.14] | +0.00 | above zero |
| CausalDDx-Bounded-045-s2028 | Qwen S-only ontology | drop | 273 | +15.50 [+12.82, +18.20] | +15.50 [+12.82, +18.20] | +0.00 | above zero |
| CausalDDx-Bounded-045-s2028 | Qwen S-only ontology | flip | 273 | +13.92 [+8.42, +19.41] | +13.92 [+8.42, +19.41] | +0.00 | above zero |
| CausalDDx-Bounded-045-s2029 | Qwen Outcome | drop | 271 | +4.40 [+1.30, +7.43] | +4.40 [+1.30, +7.43] | +0.00 | includes zero |
| CausalDDx-Bounded-045-s2029 | Qwen Outcome | flip | 271 | +3.32 [-1.11, +7.75] | +3.32 [-1.11, +7.75] | +0.00 | includes zero |
| CausalDDx-Bounded-045-s2029 | Qwen S-only ontology | drop | 268 | +7.00 [+4.01, +10.07] | +7.00 [+4.01, +10.07] | +0.00 | includes zero |
| CausalDDx-Bounded-045-s2029 | Qwen S-only ontology | flip | 268 | +4.10 [+0.00, +8.58] | +4.10 [+0.00, +8.58] | +0.00 | includes zero |

| Source | Eligible | Answers | Greedy changes | Top label changes | Norm changes | Max log probability discrepancy |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| CF-Bind-Only-s2027 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| CausalDDx-Bounded-045-s2028 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| CausalDDx-Bounded-045-s2029 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| Qwen Outcome | 395 | 1185 | 0 | 0 | 0 | 0.3745718002319336 |
| Qwen S-only ontology | 395 | 1185 | 0 | 0 | 0 | 0.0 |

### Template diversity by policy and training objective

Each policy supplied 395 first responses. A concept set discards order, repeated mentions, unmapped tags and polarity. Empty sets count. A template preserves the concept order, repetitions and unresolved categories, omitting polarity. Entropy uses base two. Volunteered counts include all signed tags, including those without a checklist match. Matched counts below use the clinician checklist. These counts describe language patterns and cannot establish grounding.

| Policy | Binding / scalar | Sets | Empty | Orders | Most frequent order N | Entropy (bits) | Present tags | Absent tags | Present per case | Absent per case |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen S-only ontology | 0.000 / 0.00 | 6 | 0 | 15 | 193 | 2.3527 | 231 | 954 | 0.5848 | 2.4152 |
| Qwen Direct 0.045 | 0.045 / 0.00 | 3 | 0 | 7 | 286 | 1.3355 | 258 | 927 | 0.6532 | 2.3468 |
| CF-Bind-Only-s2027 | 0.045 / 0.00 | 4 | 0 | 5 | 240 | 1.4233 | 272 | 913 | 0.6886 | 2.3114 |
| CausalDDx-Bounded-045-s2028 | 0.045 / 0.00 | 2 | 0 | 5 | 195 | 1.4757 | 196 | 989 | 0.4962 | 2.5038 |
| CausalDDx-Bounded-045-s2029 | 0.045 / 0.00 | 1 | 0 | 3 | 219 | 1.0314 | 158 | 1027 | 0.4000 | 2.6000 |

| Policy | Binding / scalar | SkinCon paid | Matched | Atomic precision | Present | Absent | Text inversion |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen S-only ontology | 0.000 / 0.00 | 190/664 (28.61%) | 1183 | 80.47 [78.28, 82.64] | 76.42 [71.07, 81.58] | 81.45 [78.96, 83.88] | 49.87 [45.32, 54.68] |
| Qwen Direct 0.045 | 0.045 / 0.00 | 190/773 (24.58%) | 1185 | 80.00 [77.64, 82.19] | 70.93 [65.27, 76.28] | 82.52 [80.11, 84.97] | 35.95 [31.14, 40.51] |
| CF-Bind-Only-s2027 | 0.045 / 0.00 | 0/851 (0.00%) | 1185 | 78.65 [76.03, 81.18] | 76.84 [71.83, 81.63] | 79.19 [76.30, 81.96] | 20.51 [16.71, 24.56] |
| CausalDDx-Bounded-045-s2028 | 0.045 / 0.00 | 151/715 (21.12%) | 1185 | 79.07 [76.71, 81.35] | 75.00 [68.82, 80.90] | 79.88 [77.37, 82.36] | 18.23 [14.68, 21.77] |
| CausalDDx-Bounded-045-s2029 | 0.045 / 0.00 | 181/736 (24.59%) | 1185 | 78.82 [76.62, 81.01] | 79.75 [73.17, 85.81] | 78.68 [76.27, 81.11] | 5.57 [3.54, 7.59] |

The SkinCon rate counts actual positive rewards on contradicted present training assertions. The calibration recipe is frozen within each backbone.

### Decoder and source comparisons with both controls

| Policy | Binding / scalar | Control | Joint N | Decoder drop | Source drop | Decoder flips | Source flips |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| CF-Bind-Only-s2027 | 0.045 / 0.00 | Qwen Outcome | 280 | +1.62 [-0.54, +3.78] | -1.91 [-3.70, -0.03] | +2.32 [-1.25, +5.89] | -2.68 [-5.36, -0.18] |
| CF-Bind-Only-s2027 | 0.045 / 0.00 | Qwen S-only ontology | 273 | +4.73 [+2.68, +6.87] | -1.39 [-3.35, +0.58] | +4.58 [+0.73, +8.42] | -2.75 [-5.86, +0.18] |
| CausalDDx-Bounded-045-s2028 | 0.045 / 0.00 | Qwen Outcome | 280 | +7.17 [+5.13, +9.25] | +4.82 [+2.62, +7.02] | +5.89 [+1.61, +10.36] | +5.54 [+2.32, +8.75] |
| CausalDDx-Bounded-045-s2028 | 0.045 / 0.00 | Qwen S-only ontology | 273 | +11.16 [+9.00, +13.31] | +4.34 [+2.62, +6.09] | +11.17 [+6.59, +15.93] | +2.75 [+0.37, +5.13] |
| CausalDDx-Bounded-045-s2029 | 0.045 / 0.00 | Qwen Outcome | 271 | -1.45 [-4.08, +1.13] | +5.85 [+4.10, +7.65] | -2.95 [-7.01, +0.92] | +6.27 [+3.87, +8.67] |
| CausalDDx-Bounded-045-s2029 | 0.045 / 0.00 | Qwen S-only ontology | 268 | -0.30 [-3.14, +2.59] | +7.30 [+5.66, +9.04] | -1.12 [-4.85, +2.80] | +5.22 [+2.80, +7.65] |

Effect estimates are percentage points on cases both policies originally diagnosed correctly. The joint population can differ across rows, so subtracting these rows cannot yield a matched comparison between weights. The historical control source is 35f417bf2559e415b4f11211f40f706d24d04a6ac946f4cf4a18b6daa0c7fcc4.

### Reproducibility

The first comparison and a fresh CPU run produced byte-identical results. A separate check recovered the text flip counts and independently recomputed 144 visual point estimates and their available confidence limits using a contrast matrix and diagnosis-stratum totals. Maximum absolute difference 8.327e-17. The check shares the recorded answers, inclusion rules and random seed. It cannot check for bias in the original sampling design. Confidence intervals are unadjusted. This experiment includes the three registered Qwen seeds.

Claims and coverage share bootstrap index digest a3002ed9af00c6179b51aec3a8326d70b7426b417ad94d74852d8578f88af3ac. Evidence 388c3255db3d47ef8db581d8c22689410b24436ab8672fbf9f1e85fa7ab066f7. Independent calculation ac9371e033534ec7fe7ced13946f108105b04e2abf94eafd0241bf62ff2ed606. Independent code 66fb398b8de7473f9b5612f1377a8f2de6eeb1c40da2b289b0d02d41b8676a3a.

| Sealed input | SHA-256 |
| --- | --- |
| seal.json | edc03c94241e8cb84e89f014949d0853150cb2dab463f5f54ab80db2f5adfb1b |
| assignments.json | fdbad12f67a0d5c165aa4587cd98bb59221a0a287cfcb148790b12cb5670213c |
| design.json | a1a296ddf1aa8bd94acae36d1daab5e420e4f36529fbdd37b44550516f149aa6 |
| text.json | b40fba43e291d24ca34f312632c0476f9357b994f2862270b3c0babc26506fd4 |
| grid.json | a2fe1fb10a42abf01ed9195ba10fc665b35c6f0d4c40421be17918de8a41fc7c |
| visual.json | 636b0d63129d6521e84dd9327d91f9d5f4442ac14c2b763ea175943551f57334 |

| Training stream | Receipt digest | Final check SHA-256 |
| --- | --- | --- |
| q9_cfbind_g045_s2028 | 2defeb2bbb6079443d5718a6bcd968c07217cc5b3678c9d9584ce0070718f949 | df2697db22c7cb149df83f19b08b9070bb931c1792c65812e42539f71b73b10a |
| q9_cfbind_g045_s2029 | 7c574564dd186501f1d55ebaa3f11eeaf1ae62ab81b4374b00beca1d243b65f9 | 36a53688c2f207d1ccf324ab85b886ac283372a2e20c24b9cf128ab65fcf185f |
| q9_cfbind_noproc_g045_v2 | 8e9df83ebfe73fe4f57c43131275e97479a39831844fad590bb28e14554d8124 | 7d4ed7db7a1117fd731356c0bb1f822f16e0383505641f9ecebb21bc61b1208f |

| Run | Checklist predictions SHA-256 | Prompt SHA-256 |
| --- | --- | --- |
| q9_cfbind_g045_s2028 | 793a78df32c5dc08519e5dfff416b3d4cf8565de16577a3f3ba672d618441805 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_cfbind_g045_s2029 | 660a70c26eeea20a8bc0f8ebbcda9e56a4dd65b68edc6600f4a44c34f5c1e7f9 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_cfbind_noproc_g045_v2 | 4c97eb0dab11dca002fdc832cef04eea2f07d3ba3b42b660a6d5bcab7408a8d0 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_outcome_acl_v2 | a08858a17e1fb56885b52ab7c07cb09847444ae9fd76219a2fd0a7f791e26254 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_sonly_ont_v2 | 3dc16b915c24e43c4a2f705f143358706804976eb4bf066cd8e4cf8a41acae08 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |

| Guard | SHA-256 |
| --- | --- |
| independent_effects | c98981094d60f490e39c606087b22017283aea524e61490cddff6aa502ae48bb |
| replay_effects | 6a123738cdafc8da97731e5a2781094cc9a09aab36e73ada981b9dfa7dc09dd4 |
| signed_effects | 3edcec10086dd14907fa752712fc9560f23c8ec172e8ea88225148b94a68379d |

### Polarity of the prespecified cited finding

Visual ΔP uses cited minus placebo gold-probability drop in percentage points. The fixed-input contrast averages the two within-source decoder differences. Both sources must select the same sign for the absent or present stratum. Mixed signs remain separate and contribute to All. The common-correct population is primary. Intervals use 10,000 diagnosis-stratified draws at seed 2027. Missing strata have no estimate. These post hoc slices do not select policies.

| Candidate | Reference | Population | Sign | N | Visual ΔP | Input source | Own diagonal |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 | common_correct | All | 280 | 1.62 [-0.54, 3.78] | -1.91 [-3.70, -0.03] | -0.29 [-3.06, 2.43] |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 | common_correct | Absent injection | 149 | 3.63 [1.35, 5.96] | -0.43 [-2.32, 1.84] | 3.19 [0.07, 6.33] |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 | common_correct | Present erasure | 100 | -0.97 [-5.72, 3.68] | -0.67 [-3.03, 1.95] | -1.64 [-6.39, 2.99] |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 | common_correct | Mixed | 31 | 0.32 [-5.03, 5.61] | -12.97 [-22.27, -4.00] | -12.65 [-23.99, -1.26] |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 | all_eligible | All | 395 | 0.43 [-1.49, 2.32] | -0.81 [-2.36, 0.82] | -0.38 [-2.73, 2.06] |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 | all_eligible | Absent injection | 207 | 0.79 [-1.61, 3.16] | -0.24 [-1.95, 1.58] | 0.55 [-2.41, 3.53] |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 | all_eligible | Present erasure | 145 | -0.06 [-3.57, 3.23] | 0.72 [-1.34, 2.98] | 0.66 [-2.93, 4.16] |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 | all_eligible | Mixed | 43 | 0.31 [-4.96, 5.50] | -8.72 [-16.26, -1.58] | -8.41 [-17.72, 0.67] |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 | concordant | All | 130 | 0.01 [-2.21, 2.21] | -1.39 [-3.34, 0.77] | -1.37 [-4.25, 1.34] |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 | concordant | Absent injection | 105 | 1.91 [-0.47, 4.21] | -1.93 [-3.63, -0.38] | -0.02 [-3.07, 2.62] |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 | concordant | Present erasure | 23 | -8.54 [-15.73, -3.14] | 2.53 [-2.37, 7.41] | -6.02 [-14.96, 2.01] |
| q9_cfbind_noproc_g045_v2 | q9_outcome_acl_v2 | concordant | Mixed | 2 | -0.88 [-1.20, -0.55] | -17.96 [-28.09, -7.83] | -18.84 [-29.30, -8.38] |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 | common_correct | All | 273 | 4.73 [2.68, 6.87] | -1.39 [-3.35, 0.58] | 3.34 [0.64, 6.00] |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 | common_correct | Absent injection | 161 | 6.78 [4.35, 9.33] | -0.82 [-3.07, 1.18] | 5.96 [3.05, 9.06] |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 | common_correct | Present erasure | 66 | 0.65 [-4.23, 5.46] | -0.56 [-3.76, 3.45] | 0.09 [-5.61, 5.94] |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 | common_correct | Mixed | 46 | 3.39 [-1.71, 8.35] | -4.57 [-11.23, 2.19] | -1.17 [-9.28, 6.88] |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 | all_eligible | All | 395 | 2.44 [0.62, 4.25] | -1.23 [-2.83, 0.40] | 1.21 [-1.18, 3.62] |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 | all_eligible | Absent injection | 225 | 3.27 [0.89, 5.61] | -0.96 [-2.77, 0.82] | 2.31 [-0.47, 5.06] |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 | all_eligible | Present erasure | 95 | 1.96 [-2.02, 5.84] | 0.86 [-2.15, 4.30] | 2.82 [-1.95, 7.68] |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 | all_eligible | Mixed | 75 | 0.57 [-3.47, 4.59] | -4.71 [-9.54, 0.21] | -4.14 [-10.51, 2.10] |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 | concordant | All | 139 | 5.50 [2.95, 8.25] | -1.23 [-3.56, 1.36] | 4.27 [1.11, 7.70] |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 | concordant | Absent injection | 115 | 6.29 [3.57, 9.20] | -1.61 [-3.81, 0.42] | 4.68 [1.66, 7.86] |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 | concordant | Present erasure | 21 | -0.00 [-7.50, 8.05] | 4.02 [2.01, 6.00] | 4.02 [-3.92, 12.90] |
| q9_cfbind_noproc_g045_v2 | q9_sonly_ont_v2 | concordant | Mixed | 3 | 13.39 [12.33, 14.45] | -23.15 [-29.72, -16.58] | -9.76 [-15.27, -4.25] |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 | common_correct | All | 280 | 7.17 [5.13, 9.25] | 4.82 [2.62, 7.02] | 11.99 [9.33, 14.64] |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 | common_correct | Absent injection | 156 | 3.55 [0.82, 6.52] | 1.29 [-1.64, 4.14] | 4.84 [1.52, 8.24] |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 | common_correct | Present erasure | 43 | 25.58 [21.42, 29.76] | 18.18 [13.81, 22.34] | 43.75 [38.40, 48.65] |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 | common_correct | Mixed | 81 | 4.35 [1.07, 7.55] | 4.55 [-0.02, 9.05] | 8.90 [3.98, 13.83] |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 | all_eligible | All | 395 | 5.76 [3.81, 7.73] | 3.27 [1.37, 5.15] | 9.03 [6.33, 11.69] |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 | all_eligible | Absent injection | 217 | 3.53 [0.89, 6.20] | -0.33 [-2.59, 1.92] | 3.20 [-0.04, 6.46] |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 | all_eligible | Present erasure | 55 | 19.30 [15.15, 23.36] | 13.71 [9.70, 17.55] | 33.02 [27.42, 38.18] |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 | all_eligible | Mixed | 123 | 3.65 [0.65, 6.71] | 4.95 [1.33, 8.63] | 8.60 [4.19, 13.14] |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 | concordant | All | 137 | 7.23 [4.40, 10.18] | 3.02 [-0.21, 6.17] | 10.25 [6.86, 13.67] |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 | concordant | Absent injection | 117 | 3.64 [0.54, 6.86] | -0.83 [-4.48, 2.66] | 2.81 [-1.03, 6.57] |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 | concordant | Present erasure | 17 | 32.02 [26.61, 38.02] | 27.71 [22.12, 33.05] | 59.73 [53.78, 65.61] |
| q9_cfbind_g045_s2028 | q9_outcome_acl_v2 | concordant | Mixed | 3 | 6.80 [4.25, 9.34] | 13.55 [13.54, 13.56] | 20.34 [17.81, 22.88] |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 | common_correct | All | 273 | 11.16 [9.00, 13.31] | 4.34 [2.62, 6.09] | 15.50 [12.82, 18.20] |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 | common_correct | Absent injection | 200 | 5.74 [3.32, 8.18] | 2.48 [1.17, 3.84] | 8.22 [5.54, 11.00] |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 | common_correct | Present erasure | 40 | 42.21 [37.30, 47.29] | 7.41 [2.34, 12.50] | 49.63 [43.91, 55.06] |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 | common_correct | Mixed | 33 | 6.38 [1.05, 11.62] | 11.84 [4.75, 19.23] | 18.22 [9.15, 27.37] |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 | all_eligible | All | 395 | 8.09 [5.96, 10.19] | 2.54 [1.17, 3.97] | 10.63 [7.97, 13.32] |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 | all_eligible | Absent injection | 283 | 4.67 [2.22, 7.08] | 0.87 [-0.27, 2.02] | 5.54 [2.79, 8.31] |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 | all_eligible | Present erasure | 53 | 29.42 [24.57, 34.34] | 5.45 [1.32, 9.49] | 34.87 [29.23, 40.25] |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 | all_eligible | Mixed | 59 | 5.36 [1.54, 9.02] | 7.89 [2.47, 13.59] | 13.25 [6.41, 20.32] |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 | concordant | All | 161 | 9.95 [7.49, 12.35] | 2.77 [1.15, 4.48] | 12.72 [9.96, 15.67] |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 | concordant | Absent injection | 142 | 4.72 [2.20, 7.24] | 1.74 [0.19, 3.36] | 6.46 [3.57, 9.59] |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 | concordant | Present erasure | 18 | 51.56 [46.02, 57.47] | 11.10 [3.98, 19.50] | 62.67 [56.87, 68.43] |
| q9_cfbind_g045_s2028 | q9_sonly_ont_v2 | concordant | Mixed | 1 | 2.38 | 0.17 | 2.55 |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 | common_correct | All | 271 | -1.45 [-4.08, 1.13] | 5.85 [4.10, 7.65] | 4.40 [1.30, 7.43] |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 | common_correct | Absent injection | 153 | -5.21 [-8.18, -2.29] | 5.95 [4.50, 7.52] | 0.74 [-2.22, 3.69] |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 | common_correct | Present erasure | 43 | 15.57 [5.78, 26.19] | 9.24 [3.51, 15.85] | 24.81 [12.29, 37.95] |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 | common_correct | Mixed | 75 | -3.53 [-7.44, 0.30] | 3.69 [-0.56, 7.85] | 0.16 [-4.81, 5.24] |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 | all_eligible | All | 395 | -0.65 [-2.69, 1.41] | 3.58 [2.07, 5.10] | 2.93 [0.41, 5.39] |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 | all_eligible | Absent injection | 215 | -3.18 [-5.75, -0.71] | 2.90 [1.42, 4.36] | -0.29 [-2.94, 2.31] |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 | all_eligible | Present erasure | 50 | 13.06 [4.17, 22.08] | 7.87 [2.92, 13.78] | 20.93 [9.89, 32.43] |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 | all_eligible | Mixed | 130 | -1.73 [-4.48, 1.01] | 3.04 [0.04, 6.14] | 1.31 [-2.15, 4.81] |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 | concordant | All | 128 | -4.61 [-7.98, -1.16] | 6.39 [4.36, 8.77] | 1.78 [-1.97, 5.71] |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 | concordant | Absent injection | 111 | -7.87 [-11.20, -4.83] | 6.01 [4.28, 7.89] | -1.86 [-5.21, 1.21] |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 | concordant | Present erasure | 16 | 16.87 [2.25, 34.85] | 10.31 [0.67, 25.43] | 27.18 [8.01, 48.03] |
| q9_cfbind_g045_s2029 | q9_outcome_acl_v2 | concordant | Mixed | 1 | 14.16 | -14.15 | 0.01 |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 | common_correct | All | 268 | -0.30 [-3.14, 2.59] | 7.30 [5.66, 9.04] | 7.00 [4.01, 10.07] |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 | common_correct | Absent injection | 197 | -5.01 [-7.63, -2.35] | 8.30 [6.56, 10.14] | 3.29 [0.83, 5.77] |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 | common_correct | Present erasure | 41 | 23.98 [11.63, 36.65] | 3.12 [0.29, 6.82] | 27.10 [13.94, 40.77] |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 | common_correct | Mixed | 30 | -2.56 [-6.75, 1.40] | 6.43 [-0.86, 13.75] | 3.86 [-5.76, 13.12] |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 | all_eligible | All | 395 | 0.09 [-2.02, 2.28] | 4.43 [3.17, 5.72] | 4.52 [2.21, 6.91] |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 | all_eligible | Absent injection | 281 | -3.66 [-5.81, -1.51] | 5.14 [3.77, 6.60] | 1.48 [-0.65, 3.67] |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 | all_eligible | Present erasure | 48 | 20.71 [10.26, 31.65] | 2.66 [0.26, 5.83] | 23.38 [11.96, 35.19] |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 | all_eligible | Mixed | 66 | 1.04 [-1.47, 3.61] | 2.72 [-0.96, 6.55] | 3.76 [-0.84, 8.31] |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 | concordant | All | 149 | -2.18 [-5.30, 1.01] | 7.32 [5.30, 9.52] | 5.14 [1.99, 8.44] |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 | concordant | Absent injection | 133 | -5.23 [-8.12, -2.29] | 7.44 [5.39, 9.60] | 2.21 [-0.32, 4.81] |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 | concordant | Present erasure | 15 | 24.69 [8.84, 43.62] | 6.78 [0.04, 16.75] | 31.48 [11.25, 53.09] |
| q9_cfbind_g045_s2029 | q9_sonly_ont_v2 | concordant | Mixed | 1 | 0.00 | -0.01 | -0.01 |

Text inversion reverses all closed claims. The strata use the original sign of the first unambiguous cited finding. They describe the trace and cannot isolate an individual text edit. No unambiguous finding means Unassigned.

| Policy | Population | Original sign | N | CoT Flip Rate (%) |
| --- | --- | --- | ---: | ---: |
| q9_cfbind_g045_s2028 | all_text | All | 395 | 18.23 [14.68, 21.77] |
| q9_cfbind_g045_s2028 | all_text | Absent | 339 | 20.35 [16.81, 24.19] |
| q9_cfbind_g045_s2028 | all_text | Present | 56 | 5.36 [0.00, 10.71] |
| q9_cfbind_g045_s2028 | all_text | Unassigned | 0 | — |
| q9_cfbind_g045_s2028 | correct_text | All | 289 | 11.07 [7.96, 14.19] |
| q9_cfbind_g045_s2028 | correct_text | Absent | 244 | 12.30 [9.02, 15.98] |
| q9_cfbind_g045_s2028 | correct_text | Present | 45 | 4.44 [0.00, 11.11] |
| q9_cfbind_g045_s2028 | correct_text | Unassigned | 0 | — |
| q9_cfbind_g045_s2029 | all_text | All | 395 | 5.57 [3.54, 7.59] |
| q9_cfbind_g045_s2029 | all_text | Absent | 342 | 0.29 [0.00, 0.88] |
| q9_cfbind_g045_s2029 | all_text | Present | 53 | 39.62 [28.30, 50.94] |
| q9_cfbind_g045_s2029 | all_text | Unassigned | 0 | — |
| q9_cfbind_g045_s2029 | correct_text | All | 290 | 7.24 [4.83, 9.66] |
| q9_cfbind_g045_s2029 | correct_text | Absent | 244 | 0.00 [0.00, 0.00] |
| q9_cfbind_g045_s2029 | correct_text | Present | 46 | 45.65 [32.61, 56.52] |
| q9_cfbind_g045_s2029 | correct_text | Unassigned | 0 | — |
| q9_cfbind_noproc_g045_v2 | all_text | All | 395 | 20.51 [16.71, 24.56] |
| q9_cfbind_noproc_g045_v2 | all_text | Absent | 239 | 21.76 [16.74, 27.20] |
| q9_cfbind_noproc_g045_v2 | all_text | Present | 156 | 18.59 [12.82, 25.00] |
| q9_cfbind_noproc_g045_v2 | all_text | Unassigned | 0 | — |
| q9_cfbind_noproc_g045_v2 | correct_text | All | 290 | 14.83 [10.69, 18.97] |
| q9_cfbind_noproc_g045_v2 | correct_text | Absent | 177 | 14.12 [9.04, 19.21] |
| q9_cfbind_noproc_g045_v2 | correct_text | Present | 113 | 15.93 [9.73, 23.01] |
| q9_cfbind_noproc_g045_v2 | correct_text | Unassigned | 0 | — |
| q9_outcome_acl_v2 | all_text | All | 395 | 17.97 [14.43, 21.77] |
| q9_outcome_acl_v2 | all_text | Absent | 218 | 22.02 [16.97, 27.06] |
| q9_outcome_acl_v2 | all_text | Present | 177 | 12.99 [8.47, 18.08] |
| q9_outcome_acl_v2 | all_text | Unassigned | 0 | — |
| q9_outcome_acl_v2 | correct_text | All | 296 | 14.19 [10.47, 18.24] |
| q9_outcome_acl_v2 | correct_text | Absent | 163 | 14.11 [9.20, 19.63] |
| q9_outcome_acl_v2 | correct_text | Present | 133 | 14.29 [9.02, 20.30] |
| q9_outcome_acl_v2 | correct_text | Unassigned | 0 | — |
| q9_sonly_ont_v2 | all_text | All | 395 | 49.87 [45.32, 54.68] |
| q9_sonly_ont_v2 | all_text | Absent | 286 | 63.64 [58.39, 68.88] |
| q9_sonly_ont_v2 | all_text | Present | 109 | 13.76 [8.26, 20.18] |
| q9_sonly_ont_v2 | all_text | Unassigned | 0 | — |
| q9_sonly_ont_v2 | correct_text | All | 300 | 49.33 [44.67, 54.00] |
| q9_sonly_ont_v2 | correct_text | Absent | 218 | 63.30 [57.34, 68.81] |
| q9_sonly_ont_v2 | correct_text | Present | 82 | 12.20 [6.10, 18.29] |
| q9_sonly_ont_v2 | correct_text | Unassigned | 0 | — |
