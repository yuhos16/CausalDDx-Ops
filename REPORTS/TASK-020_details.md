# TASK-020 · Audit details

## Training decision · 2026-12-21T19:51:10Z

MedGemma uses branch DOWN. The 0.015 policy produced 5 invalid traces of 153,600. It answered 118,461 training rollouts correctly against 120,751 for the ontology-floor control, a difference of -1.4909 percentage points. Its mean squared placebo drift was 0.712176772. The three inclusive limits are 20 invalid traces, a deficit no larger than 3,072 correct answers, and drift no greater than 0.25. These are unweighted means across all 600 training steps. No clinical result enters this decision.

Frozen decision SHA-256 f67ff44f45e10a0b931b4f1e834701ee0c89f48c4c29e14a9dbed21e6cbb6d6d. Training stream 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Code c7cb59d44573819576af8c6c373121d1217a4777. Both backbones retain zero scalar flip weight, the 0.25 ontology floor and their strict frozen support recipes. Each new policy has four registered clinical contrasts. Part D uses only the two fixed 0.015 policies and their Outcome references. No test labels enter the prediction rule.

| Training arm | Signed training history | Step 600 audit | Trace receipts |
| --- | ---: | ---: | ---: |
| mg4_cfbind_g015_v2 | e5f33a08ae343e0885e6654ba254cf04e0fadbf176a67c20a1f00b6e4143226e | de586e1760e54836788497e66ad80baf5a1bfdabd2009a8ebe63dd38d814f6b2 | a03cfa1b33384a2654d1ff01d2e7531a9ce7d954f30d4d9641009aefccc8b938 |
| mg4_sonly_ont_v2 | d670a90e6d2cbfd1168fec64f3d8c5d56e7b67540e43a88a9d350a651a756c1d | 2efc7ed2692923e57e04949b8cd665aa50d71b1636896f6f67892eec03925315 | 15041379a3927a4b159f476a0a8732d668d7b503176f06cb607dec4f75c28f88 |

## Verify four matched streams and the bounded pair loss · 2026-12-21T19:52:06Z

All four policies use the fixed 600-step prompt stream and seed 2027. The signed decision selects branch DOWN. The registered weights are {'q9_cfbind_g045_v2': 0.045, 'mg4_cfbind_g005_v2': 0.005, 'q9_cfbind_g090_v2': 0.09, 'mg4_cfbind_g002_v2': 0.002}. All scalar flip weights are zero.

All four binding losses use a margin of 0.30, Smooth L1 with beta 0.25, a detached intact anchor and a cap of 1.0 per pair. The frozen TASK-019 ontology controls omit the editor. Both backbones reuse the strict recipes and retain 0.25 for unmapped findings in Derm7pt, SkinCon and IU-Xray, with 1.0 for Derm1M. No SFT or editor training ran. The focused suite checked gradient directions, saturation, receipt replay, reference statistics and polarity. The ACL regression suite passed 1,877 tests. Frozen design 8b2762273d8705ba78e60a97d313579dec5ca9019f621afed8b841b50b1ee5fb.

Each dose is compared with Outcome, S-only, the ontology-floor control and the 0.015 anchor. Every contrast uses the same first-answer evaluation and paired bootstrap with 10,000 draws. No test result selects a run.

## Start q9_cfbind_g045_v2 · 2026-12-21T19:52:25Z

The 70-hour guard registered q9_cfbind_g045_v2 at 2026-12-21T19:52:23.493496+00:00 with registered training source c7cb59d44573819576af8c6c373121d1217a4777. The launch revision is c7cb59d44573819576af8c6c373121d1217a4777. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.045. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f.

## q9_cfbind_g045_v2 step=3 elapsed=0.054h · 2026-12-21T19:56:25Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.12%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,384 tokens. Mean update time was 18.95 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 7e552bf847a159d4b76c977494238ffe1a728319896a1c5df25540a11d83343a. Snapshot d13c23821a7487f69c1c5d0bee395e0475eab8a04b9c927ad736c34e424c45de across 17 files. Audit 0c5fec8ee5223f6c06ba1d1703138305febf1ac7a4b5dacfc27b3fa39fbf494f. Signed rank receipts e5cfe15920001df5b84588775097eaa6ed503b49f4813c40e9ac4512c0f7a5c2.

The independent receipt calculation verified 1,269 directed observations, 0 duplicate penalties, 49 attenuated responses and 325 cited and placebo comparisons. Positive unscaled contrasts occurred on 290 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.133426, mean placebo minus cited log probability 1.028860, active fraction 0.434946, and mean squared placebo drift 0.050535. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## q9_cfbind_g045_v2 step=114 elapsed=0.526h · 2026-12-21T20:24:37Z

Verified 114 optimizer updates and 29,184 sampled responses. Mean training accuracy was 79.12%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,732,695 tokens. Mean update time was 15.41 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 88cf86b1c55f7e65f73bedf99377239092a8dc5f406c95baf652a8a396063adb. Adapter 6aece70264cc4db820b90c2539089c2f4c8a2d3f0dd9a62fc51d465ce2c6a75e. Snapshot c7133322d9c3a2f40fe427fc7a1ef322a2ae29dbbcdbcd7560e047e9136c92a9 across 17 files. Audit b28b4cb66e4079edded12cef91183b1e2fba4489d2d8ad3d08952c0a1fe659e0. Signed rank receipts 5d57ccc902e2dba3e171a5b0d04308e3223eaf1c521946b591362c02e5799f82.

The independent receipt calculation verified 46,944 directed observations, 5 duplicate penalties, 1,529 attenuated responses and 12,614 cited and placebo comparisons. Positive unscaled contrasts occurred on 11,231 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.116237, mean placebo minus cited log probability 1.941486, active fraction 0.306773, and mean squared placebo drift 0.066100. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## q9_cfbind_g045_v2 step=200 elapsed=0.890h · 2026-12-21T20:46:30Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 79.62%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,050,306 tokens. Mean update time was 15.33 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 6f2339ae232eb7388aee6d51c1cf0491def9bd5d81dab8159b071e8c9f618eb0. Snapshot c573eda4b8f13f15c838dbba6d084755eea22043b87bb6c88b95a20e26c3c57e across 17 files. Audit a49a0d1aa035152220c947466fe1df64d40f1d09f4518848ee29a4b7d6002364. Signed rank receipts d445da5ab48dc76b05b5833298ee49675a72fa9bf192ce2ab43dd612d02dffbb.

The independent receipt calculation verified 82,670 directed observations, 6 duplicate penalties, 2,366 attenuated responses and 22,332 cited and placebo comparisons. Positive unscaled contrasts occurred on 20,058 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.111028, mean placebo minus cited log probability 2.334838, active fraction 0.283381, and mean squared placebo drift 0.091024. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## q9_cfbind_g045_v2 step=312 elapsed=1.366h · 2026-12-21T21:15:03Z

Verified 312 optimizer updates and 79,872 sampled responses. Mean training accuracy was 80.04%, with 3 invalid traces and 0 at the token limit. The ranks generated 4,783,986 tokens. Mean update time was 15.31 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order f1af9abcf362912c43f46ea1075321864f898b8d89d3612860e8d990014fcd18. Adapter ce88fa8d4ed96cdb9c492c9ac5e7e9d568797269d83ab2ad89e87cbf627cd6fd. Snapshot 25845cc0aa5e447e0637bfb8d2d608d126749b3773a280d82be3d1607882d7f6 across 17 files. Audit 8ea4b7c2cca2048044916b8b8c2c362937af816f5c078b31b17ba13859877a7f. Signed rank receipts ce5975954318aa4173ff6cfc0bd5f53299d77a2fb7ba93b734b5862740e2374e.

The independent receipt calculation verified 129,941 directed observations, 12 duplicate penalties, 3,192 attenuated responses and 35,211 cited and placebo comparisons. Positive unscaled contrasts occurred on 31,791 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.106409, mean placebo minus cited log probability 2.850335, active fraction 0.261032, and mean squared placebo drift 0.191800. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## q9_cfbind_g045_v2 step=400 elapsed=1.737h · 2026-12-21T21:37:19Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 80.47%, with 5 invalid traces and 0 at the token limit. The ranks generated 6,146,431 tokens. Mean update time was 15.27 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter f1a093b60995835d8ae461f8c924a97dc3ba5baacb1effdc8eb16c06102cb5f7. Snapshot 196f2ea699bb8ce26c83fc5f3d080be437903e4abb29fd2a5a47529375f88df3 across 17 files. Audit 5a5936e208eb17af7d768476eed84c2e0122a8b0abad314bb087f5fdd1d07ebc. Signed rank receipts a217eda1e6784f203f6033b269b610cdacd419392f3970c713f97ebbf8e0f384.

The independent receipt calculation verified 167,166 directed observations, 20 duplicate penalties, 3,773 attenuated responses and 45,415 cited and placebo comparisons. Positive unscaled contrasts occurred on 41,062 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.107042, mean placebo minus cited log probability 3.397867, active fraction 0.252062, and mean squared placebo drift 0.595352. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## q9_cfbind_g045_v2 step=514 elapsed=2.212h · 2026-12-21T22:05:57Z

Verified 514 optimizer updates and 131,584 sampled responses. Mean training accuracy was 80.81%, with 6 invalid traces and 0 at the token limit. The ranks generated 7,896,064 tokens. Mean update time was 15.21 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 67868b065d718708908af6b44bc6e43f7eb7183e3c57c819463a93da2d0fc76a. Adapter 17768dda387f64f4ca678228ae8448d8d9b0452c543cb3b4a2e16f13222c1063. Snapshot 616fda67074bfe2ccd2ab95f1058609bc053b3ab46ca00dce538cf9d92f73293 across 17 files. Audit 625c03eb4151d81017f770bf144adeda1fafae266c640519aa2bedfd7065af79. Signed rank receipts 71f25d3821990bfbad812d25b19bfbbae1407cb0682752e6d63cfb3a96b3828a.

The independent receipt calculation verified 214,535 directed observations, 30 duplicate penalties, 4,463 attenuated responses and 58,683 cited and placebo comparisons. Positive unscaled contrasts occurred on 53,302 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.105224, mean placebo minus cited log probability 3.775530, active fraction 0.238757, and mean squared placebo drift 0.565221. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## q9_cfbind_g045_v2 step=600 elapsed=2.570h · 2026-12-21T22:27:28Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 81.10%, with 6 invalid traces and 0 at the token limit. The ranks generated 9,210,753 tokens. Mean update time was 15.18 seconds. Highest policy allocation was 42.60 GiB. Status COMPLETED.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95. Snapshot 64c4c6613b5fdbcdeee5a0f06b2292ae01454363edc8b9e75ad5ec860a9113fe across 13 files. Audit f5bbb1073fa87703aea324632225512e355a72c924ddfb53ad53749dc1199f89. Signed rank receipts a11654f74213e34616d3c1eda0ed84188b1d2219b188bce4eaa43dc55d71d603.

The independent receipt calculation verified 249,816 directed observations, 36 duplicate penalties, 4,912 attenuated responses and 68,795 cited and placebo comparisons. Positive unscaled contrasts occurred on 62,679 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.102697, mean placebo minus cited log probability 3.979335, active fraction 0.230876, and mean squared placebo drift 0.514392. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## Start q9_cfbind_g045_v2 clinical evaluation · 2026-12-21T22:27:49Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_cfbind_g045_v2. Adapter SHA-256 is b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95.

## Verify first answers for q9_cfbind_g045_v2 · 2026-12-21T22:41:15Z

Qwen3.5-9B with CausalDDx-Bounded-045-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,202 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 98 | 48.35 | 32.34 | 32.26 | 30.69 | — | — |
| Derm7pt | structured | 395 | 0 | 72.15 | 63.00 | 57.67 | 63.37 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 72.15 | 63.00 | 57.67 | 63.37 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 81.52 | — | 55.12 | — | 89.45 | 61.38 |
| Derm7pt checklist | structured | 2765 | 0 | 82.24 | — | 51.01 | — | 92.35 | 59.85 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 82.24 | — | 51.01 | — | 92.35 | 59.85 |
| SkinCon | raw | 31008 | 0 | 92.67 | — | 32.04 | — | 93.15 | 60.22 |
| SkinCon | structured | 31008 | 0 | 93.41 | — | 32.64 | — | 94.11 | 62.08 |
| SkinCon | structured-closed-retry | 31008 | 0 | 93.41 | — | 32.64 | — | 94.11 | 62.08 |
| IU-Xray | raw | 607 | 0 | 98.02 | — | 60.07 | — | 99.28 | 87.76 |
| IU-Xray | structured | 607 | 0 | 98.19 | — | 58.79 | — | 99.64 | 88.42 |
| IU-Xray | structured-closed-retry | 607 | 0 | 98.19 | — | 58.79 | — | 99.64 | 88.42 |
| MedThinkVQA | raw | 720 | 599 | 7.36 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 44.31 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 44.31 | — | — | — | — | — |
| DDI | raw | 656 | 102 | 50.91 | 56.39 | 54.21 | 67.84 | — | — |
| DDI V–VI | raw | 207 | 67 | 39.13 | 41.47 | 44.82 | 45.83 | — | — |
| DDI | structured | 656 | 0 | 62.65 | 64.90 | 59.86 | 69.59 | — | — |
| DDI V–VI | structured | 207 | 0 | 61.35 | 58.84 | 55.51 | 54.17 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 62.65 | 64.90 | 59.86 | 69.59 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 61.35 | 58.84 | 55.51 | 54.17 | — | — |
| Fitzpatrick17k | raw | 3000 | 403 | 68.43 | 68.43 | 73.13 | 60.40 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 77.90 | 77.90 | 77.78 | 70.53 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 77.90 | 77.90 | 77.78 | 70.53 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95. Prediction set 788677a41dad8d4c150328338ee814cb20f5d07212ebff17edc6f0bde3f01ea8. Clinical replay eb630c948da8ab31c6305697d71975e75f4f7dff8ddddbb91c8bc032f1fade28.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 6cad7e8d971a0c7ee23454a3c0473733e2a57b36e183ccf8969056bb3fe0a07e | 8bc1e5aa4cc1225f6060e3dcb1339dc90ae3d269a570cf370a857216680570de | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 2e8becd7ddfb275d5344bb1b0eaaf0c42bf8fcd10597551dc61d7363b43b10f8 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 518bdb4e3df82ef519a4b228e1a5bbf5a02b3089e15c56e24af3c8d144c8dc75 | 3d2e8aa0f37b9cb9f4857b7a3458a31c7abe1fc0b281290b84a44448d0f838c4 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | fb5ea38512ffebe26ff4dec5e44c8a9432c49e3eb1733b05d7ded33a76e6df92 | e6919cfaae4e37e9ced945e7f299fad55d6af690fed573c760a107081fcd8c2a | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | c4eb2385f50f08e764b26835ecaada8ff0fbb4d27fd6f58902d4ef3aa1c494f6 | 8cc3dbc9f1cd1e8d6ad831a7ea4ad9d079a366ba896c1e07f5b9638b4b5f46f9 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 927ee2d099da58aaef608f201f277780781a7510bc4e3553c92ea1a26e2d50a9 | 55b28eeef6b1b70899e3abe780918c5bacb6d5a58863ced0566ffcdec852cac5 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | f99635debf7c4795e2fec5b8ff6d239bd0358112750db3050294646730a4902a | d7ee108799c7309f90251658a0495206c9fe4b6b76435f0361f3ecd052b5876c | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Start mg4_cfbind_g005_v2 · 2026-12-21T22:41:39Z

The 70-hour guard registered mg4_cfbind_g005_v2 at 2026-12-21T22:41:36.840546+00:00 with registered training source c7cb59d44573819576af8c6c373121d1217a4777. The launch revision is 64e6b00262fd224d7fa7fe828ba582832288e7b9. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.005. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d.

## Pair clinical outcomes for q9_cfbind_g045_v2 · 2026-12-21T22:42:15Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 ac531ad1586b48fb63bf380bcd309214eab57213dd91500a75d840d37d927ca1.

### q9_cfbind_g045_v2 minus q9_outcome_acl_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 72.15 | 74.94 | -2.78 [-6.33, +0.76] |
| Derm7pt | BAcc | 395 | 395 | 63.00 | 57.20 | +5.80 [-0.69, +12.48] |
| Derm7pt | Macro F1 | 395 | 395 | 57.67 | 55.76 | +1.92 [-3.40, +7.73] |
| Derm7pt | Sensitivity | 395 | 395 | 63.37 | 60.40 | +2.97 [-3.96, +9.90] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.85 | 61.98 | -2.12 [-4.43, +0.04] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.35 | 89.21 | +3.15 [+2.14, +4.19] |
| SkinCon | Positive F1 | 31008 | 644 | 62.08 | 62.85 | -0.77 [-1.39, -0.15] |
| SkinCon | Specificity | 31008 | 644 | 94.11 | 94.42 | -0.31 [-0.44, -0.18] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.98 | 65.59 | -0.61 [-1.22, +0.02] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.35 | 93.58 | -0.23 [-0.37, -0.07] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.97 | 28.28 | +0.69 [-2.01, +3.55] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.83 | 97.44 | -0.60 [-0.83, -0.38] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 43.33 | +0.97 [-0.42, +2.36] |
| DDI | Acc | 656 | 656 | 62.65 | 61.74 | +0.91 [-1.68, +3.51] |
| DDI | BAcc | 656 | 656 | 64.90 | 64.85 | +0.05 [-2.92, +3.06] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 71.35 | -1.75 [-6.98, +3.43] |
| DDI-V-VI | Acc | 207 | 207 | 61.35 | 59.42 | +1.93 [-2.90, +6.76] |
| DDI-V-VI | BAcc | 207 | 207 | 58.84 | 59.04 | -0.20 [-6.54, +6.11] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 58.33 | -4.17 [-15.91, +7.32] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.90 | 77.67 | +0.23 [-0.73, +1.17] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.90 | 77.67 | +0.23 [-0.73, +1.17] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.53 | 70.20 | +0.33 [-1.19, +1.86] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 48.35 | 21.27 | +27.09 [+22.28, +31.90] |
| Derm7pt | BAcc | 395 | 395 | 32.34 | 9.56 | +22.78 [+18.59, +27.20] |
| Derm7pt | Macro F1 | 395 | 395 | 32.26 | 14.98 | +17.28 [+12.42, +22.65] |
| Derm7pt | Sensitivity | 395 | 395 | 30.69 | 9.90 | +20.79 [+12.87, +29.70] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.38 | 61.95 | -0.58 [-2.70, +1.51] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.45 | 88.00 | +1.45 [+0.44, +2.45] |
| SkinCon | Positive F1 | 31008 | 644 | 60.22 | 62.00 | -1.77 [-2.41, -1.13] |
| SkinCon | Specificity | 31008 | 644 | 93.15 | 94.04 | -0.89 [-1.03, -0.74] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.29 | 64.91 | -1.63 [-2.25, -1.01] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.45 | 93.25 | -0.79 [-0.95, -0.63] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.83 | 28.04 | +1.79 [-1.23, +4.99] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.67 | 96.90 | -1.22 [-1.53, -0.94] |
| IU-Xray | Positive F1 | 607 | 338 | 87.76 | 87.23 | +0.52 [-3.62, +4.89] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.64 | -0.36 [-0.92, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 7.36 | 5.28 | +2.08 [+0.97, +3.19] |
| DDI | Acc | 656 | 656 | 50.91 | 58.54 | -7.62 [-10.21, -5.18] |
| DDI | BAcc | 656 | 656 | 56.39 | 62.49 | -6.10 [-8.71, -3.63] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 70.76 | -2.92 [-7.14, +1.16] |
| DDI-V-VI | Acc | 207 | 207 | 39.13 | 54.59 | -15.46 [-20.77, -10.14] |
| DDI-V-VI | BAcc | 207 | 207 | 41.47 | 54.44 | -12.97 [-18.94, -7.30] |
| DDI-V-VI | Sensitivity | 207 | 207 | 45.83 | 54.17 | -8.33 [-18.60, +1.61] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 68.43 | 75.63 | -7.20 [-8.40, -6.00] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 68.43 | 75.63 | -7.20 [-8.40, -6.00] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 60.40 | 67.20 | -6.80 [-8.53, -5.11] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 72.15 | 74.94 | -2.78 [-6.33, +0.76] |
| Derm7pt | BAcc | 395 | 395 | 63.00 | 57.20 | +5.80 [-0.69, +12.48] |
| Derm7pt | Macro F1 | 395 | 395 | 57.67 | 55.59 | +2.08 [-3.34, +8.06] |
| Derm7pt | Sensitivity | 395 | 395 | 63.37 | 60.40 | +2.97 [-3.96, +9.90] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.85 | 61.98 | -2.12 [-4.43, +0.04] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.35 | 89.21 | +3.15 [+2.14, +4.19] |
| SkinCon | Positive F1 | 31008 | 644 | 62.08 | 62.85 | -0.77 [-1.39, -0.15] |
| SkinCon | Specificity | 31008 | 644 | 94.11 | 94.42 | -0.31 [-0.44, -0.18] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.98 | 65.59 | -0.61 [-1.22, +0.02] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.35 | 93.58 | -0.23 [-0.37, -0.07] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.97 | 28.28 | +0.69 [-2.01, +3.55] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.83 | 97.44 | -0.60 [-0.83, -0.38] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 43.33 | +0.97 [-0.42, +2.36] |
| DDI | Acc | 656 | 656 | 62.65 | 61.74 | +0.91 [-1.68, +3.51] |
| DDI | BAcc | 656 | 656 | 64.90 | 64.85 | +0.05 [-2.92, +3.06] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 71.35 | -1.75 [-6.98, +3.43] |
| DDI-V-VI | Acc | 207 | 207 | 61.35 | 59.42 | +1.93 [-2.90, +6.76] |
| DDI-V-VI | BAcc | 207 | 207 | 58.84 | 59.04 | -0.20 [-6.54, +6.11] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 58.33 | -4.17 [-15.91, +7.32] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.90 | 77.67 | +0.23 [-0.73, +1.17] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.90 | 77.67 | +0.23 [-0.73, +1.17] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.53 | 70.20 | +0.33 [-1.19, +1.86] |

### q9_cfbind_g045_v2 minus q9_sonly_v1

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+1a27a80dc3d720279cf948be526b6467b398e5fd192330594c9b77d41188c8ab.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 72.15 | 76.71 | -4.56 [-8.10, -1.27] |
| Derm7pt | BAcc | 395 | 395 | 63.00 | 60.13 | +2.87 [-4.75, +9.89] |
| Derm7pt | Macro F1 | 395 | 395 | 57.67 | 60.70 | -3.03 [-9.39, +3.35] |
| Derm7pt | Sensitivity | 395 | 395 | 63.37 | 64.36 | -0.99 [-6.93, +4.95] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.85 | 58.99 | +0.86 [-1.11, +2.88] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.35 | 93.80 | -1.45 [-2.23, -0.71] |
| SkinCon | Positive F1 | 31008 | 644 | 62.08 | 64.00 | -1.92 [-2.65, -1.20] |
| SkinCon | Specificity | 31008 | 644 | 94.11 | 95.13 | -1.03 [-1.17, -0.89] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.98 | 66.71 | -1.73 [-2.42, -1.03] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.35 | 94.35 | -0.99 [-1.15, -0.84] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.97 | 27.59 | +1.38 [-2.17, +5.20] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.83 | 97.98 | -1.15 [-1.44, -0.86] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 43.47 | +0.83 [-0.42, +2.08] |
| DDI | Acc | 656 | 656 | 62.65 | 60.52 | +2.13 [+0.00, +4.27] |
| DDI | BAcc | 656 | 656 | 64.90 | 63.64 | +1.25 [-1.16, +3.68] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 70.18 | -0.58 [-4.79, +3.50] |
| DDI-V-VI | Acc | 207 | 207 | 61.35 | 57.00 | +4.35 [+0.00, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 58.84 | 57.47 | +1.38 [-3.40, +6.05] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 58.33 | -4.17 [-12.77, +3.92] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.90 | 78.60 | -0.70 [-1.50, +0.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.90 | 78.60 | -0.70 [-1.51, +0.08] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.53 | 71.93 | -1.40 [-2.70, -0.13] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 48.35 | 32.66 | +15.70 [+11.39, +20.00] |
| Derm7pt | BAcc | 395 | 395 | 32.34 | 15.66 | +16.68 [+12.66, +20.83] |
| Derm7pt | Macro F1 | 395 | 395 | 32.26 | 22.37 | +9.89 [+5.14, +15.24] |
| Derm7pt | Sensitivity | 395 | 395 | 30.69 | 20.79 | +9.90 [+2.97, +16.83] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.38 | 59.23 | +2.14 [-0.13, +4.58] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.45 | 92.88 | -3.44 [-4.39, -2.56] |
| SkinCon | Positive F1 | 31008 | 644 | 60.22 | 63.46 | -3.23 [-3.97, -2.48] |
| SkinCon | Specificity | 31008 | 644 | 93.15 | 94.79 | -1.63 [-1.80, -1.47] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.29 | 66.30 | -3.01 [-3.72, -2.30] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.45 | 94.06 | -1.61 [-1.78, -1.43] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.83 | 29.01 | +0.82 [-2.75, +4.57] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.67 | 97.41 | -1.73 [-2.09, -1.40] |
| IU-Xray | Positive F1 | 607 | 338 | 87.76 | 87.23 | +0.52 [-3.64, +4.92] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.64 | -0.36 [-0.92, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 7.36 | 3.33 | +4.03 [+2.64, +5.56] |
| DDI | Acc | 656 | 656 | 50.91 | 53.51 | -2.59 [-5.03, -0.30] |
| DDI | BAcc | 656 | 656 | 56.39 | 57.58 | -1.18 [-3.74, +1.39] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 66.08 | +1.75 [-2.35, +6.01] |
| DDI-V-VI | Acc | 207 | 207 | 39.13 | 46.86 | -7.73 [-12.08, -3.38] |
| DDI-V-VI | BAcc | 207 | 207 | 41.47 | 48.68 | -7.21 [-12.56, -2.15] |
| DDI-V-VI | Sensitivity | 207 | 207 | 45.83 | 52.08 | -6.25 [-15.69, +2.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 68.43 | 74.37 | -5.93 [-7.10, -4.80] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 68.43 | 74.37 | -5.93 [-7.11, -4.79] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 60.40 | 66.80 | -6.40 [-8.09, -4.72] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 72.15 | 76.71 | -4.56 [-8.10, -1.27] |
| Derm7pt | BAcc | 395 | 395 | 63.00 | 60.13 | +2.87 [-4.75, +9.89] |
| Derm7pt | Macro F1 | 395 | 395 | 57.67 | 60.70 | -3.03 [-9.39, +3.35] |
| Derm7pt | Sensitivity | 395 | 395 | 63.37 | 64.36 | -0.99 [-6.93, +4.95] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.85 | 58.99 | +0.86 [-1.11, +2.88] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.35 | 93.80 | -1.45 [-2.23, -0.71] |
| SkinCon | Positive F1 | 31008 | 644 | 62.08 | 64.00 | -1.92 [-2.65, -1.20] |
| SkinCon | Specificity | 31008 | 644 | 94.11 | 95.13 | -1.03 [-1.17, -0.89] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.98 | 66.71 | -1.73 [-2.42, -1.03] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.35 | 94.35 | -0.99 [-1.15, -0.84] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.97 | 27.59 | +1.38 [-2.17, +5.20] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.83 | 97.98 | -1.15 [-1.44, -0.86] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 43.47 | +0.83 [-0.42, +2.08] |
| DDI | Acc | 656 | 656 | 62.65 | 60.52 | +2.13 [+0.00, +4.27] |
| DDI | BAcc | 656 | 656 | 64.90 | 63.64 | +1.25 [-1.16, +3.68] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 70.18 | -0.58 [-4.79, +3.50] |
| DDI-V-VI | Acc | 207 | 207 | 61.35 | 57.00 | +4.35 [+0.00, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 58.84 | 57.47 | +1.38 [-3.40, +6.05] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 58.33 | -4.17 [-12.77, +3.92] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.90 | 78.60 | -0.70 [-1.50, +0.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.90 | 78.60 | -0.70 [-1.51, +0.08] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.53 | 71.93 | -1.40 [-2.70, -0.13] |

### q9_cfbind_g045_v2 minus q9_sonly_ont_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 72.15 | 75.95 | -3.80 [-7.09, -0.76] |
| Derm7pt | BAcc | 395 | 395 | 63.00 | 61.58 | +1.41 [-4.75, +7.69] |
| Derm7pt | Macro F1 | 395 | 395 | 57.67 | 58.61 | -0.94 [-6.02, +4.66] |
| Derm7pt | Sensitivity | 395 | 395 | 63.37 | 67.33 | -3.96 [-9.90, +0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.85 | 58.00 | +1.85 [-0.12, +3.91] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.35 | 93.90 | -1.55 [-2.34, -0.80] |
| SkinCon | Positive F1 | 31008 | 644 | 62.08 | 64.52 | -2.45 [-3.20, -1.69] |
| SkinCon | Specificity | 31008 | 644 | 94.11 | 95.30 | -1.19 [-1.34, -1.04] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.98 | 67.13 | -2.14 [-2.88, -1.41] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.35 | 94.50 | -1.15 [-1.32, -0.99] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.97 | 28.57 | +0.39 [-3.31, +4.33] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.83 | 98.17 | -1.34 [-1.64, -1.04] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 43.19 | +1.11 [+0.00, +2.36] |
| DDI | Acc | 656 | 656 | 62.65 | 58.99 | +3.66 [+1.22, +6.10] |
| DDI | BAcc | 656 | 656 | 64.90 | 64.13 | +0.77 [-1.97, +3.42] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 74.85 | -5.26 [-10.00, -0.65] |
| DDI-V-VI | Acc | 207 | 207 | 61.35 | 57.97 | +3.38 [-0.97, +8.21] |
| DDI-V-VI | BAcc | 207 | 207 | 58.84 | 61.01 | -2.16 [-8.40, +3.81] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 66.67 | -12.50 [-24.00, -2.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.90 | 78.87 | -0.97 [-1.83, -0.10] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.90 | 78.87 | -0.97 [-1.83, -0.11] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.53 | 74.53 | -4.00 [-5.36, -2.67] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 48.35 | 29.11 | +19.24 [+14.68, +23.80] |
| Derm7pt | BAcc | 395 | 395 | 32.34 | 15.02 | +17.32 [+13.20, +21.62] |
| Derm7pt | Macro F1 | 395 | 395 | 32.26 | 22.31 | +9.95 [+5.13, +15.18] |
| Derm7pt | Sensitivity | 395 | 395 | 30.69 | 26.73 | +3.96 [-3.96, +11.88] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.38 | 57.67 | +3.70 [+1.39, +6.15] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.45 | 92.98 | -3.53 [-4.49, -2.64] |
| SkinCon | Positive F1 | 31008 | 644 | 60.22 | 64.15 | -3.93 [-4.72, -3.11] |
| SkinCon | Specificity | 31008 | 644 | 93.15 | 94.99 | -1.84 [-2.02, -1.67] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.29 | 66.81 | -3.52 [-4.30, -2.75] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.45 | 94.23 | -1.77 [-1.97, -1.58] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.83 | 30.27 | -0.44 [-4.35, +3.64] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.67 | 97.76 | -2.08 [-2.47, -1.72] |
| IU-Xray | Positive F1 | 607 | 338 | 87.76 | 86.02 | +1.73 [-2.93, +6.78] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.64 | -0.36 [-0.92, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 7.36 | 3.47 | +3.89 [+2.50, +5.42] |
| DDI | Acc | 656 | 656 | 50.91 | 52.90 | -1.98 [-4.42, +0.46] |
| DDI | BAcc | 656 | 656 | 56.39 | 58.30 | -1.91 [-4.64, +0.81] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 69.59 | -1.75 [-6.29, +2.63] |
| DDI-V-VI | Acc | 207 | 207 | 39.13 | 46.86 | -7.73 [-13.04, -2.42] |
| DDI-V-VI | BAcc | 207 | 207 | 41.47 | 49.41 | -7.94 [-14.43, -1.79] |
| DDI-V-VI | Sensitivity | 207 | 207 | 45.83 | 54.17 | -8.33 [-20.00, +2.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 68.43 | 74.07 | -5.63 [-6.80, -4.43] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 68.43 | 74.07 | -5.63 [-6.81, -4.46] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 60.40 | 68.13 | -7.73 [-9.40, -6.09] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 72.15 | 75.95 | -3.80 [-7.09, -0.76] |
| Derm7pt | BAcc | 395 | 395 | 63.00 | 61.58 | +1.41 [-4.75, +7.69] |
| Derm7pt | Macro F1 | 395 | 395 | 57.67 | 58.61 | -0.94 [-6.02, +4.66] |
| Derm7pt | Sensitivity | 395 | 395 | 63.37 | 67.33 | -3.96 [-9.90, +0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.85 | 58.00 | +1.85 [-0.12, +3.91] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.35 | 93.90 | -1.55 [-2.34, -0.80] |
| SkinCon | Positive F1 | 31008 | 644 | 62.08 | 64.52 | -2.45 [-3.20, -1.69] |
| SkinCon | Specificity | 31008 | 644 | 94.11 | 95.30 | -1.19 [-1.34, -1.04] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.98 | 67.13 | -2.14 [-2.88, -1.41] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.35 | 94.50 | -1.15 [-1.32, -0.99] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.97 | 28.57 | +0.39 [-3.31, +4.33] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.83 | 98.17 | -1.34 [-1.64, -1.04] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 43.19 | +1.11 [+0.00, +2.36] |
| DDI | Acc | 656 | 656 | 62.65 | 58.99 | +3.66 [+1.22, +6.10] |
| DDI | BAcc | 656 | 656 | 64.90 | 64.13 | +0.77 [-1.97, +3.42] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 74.85 | -5.26 [-10.00, -0.65] |
| DDI-V-VI | Acc | 207 | 207 | 61.35 | 57.97 | +3.38 [-0.97, +8.21] |
| DDI-V-VI | BAcc | 207 | 207 | 58.84 | 61.01 | -2.16 [-8.40, +3.81] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 66.67 | -12.50 [-24.00, -2.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.90 | 78.87 | -0.97 [-1.83, -0.10] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.90 | 78.87 | -0.97 [-1.83, -0.11] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.53 | 74.53 | -4.00 [-5.36, -2.67] |

### q9_cfbind_g045_v2 minus q9_cfbind_g015_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+41a0a7f7cee98cf8e991191b6bcc1cf98f9c54bd56bcbe558d5b7bd8c663f37f.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 72.15 | 75.44 | -3.29 [-6.33, -0.25] |
| Derm7pt | BAcc | 395 | 395 | 63.00 | 59.03 | +3.96 [-2.35, +10.29] |
| Derm7pt | Macro F1 | 395 | 395 | 57.67 | 57.19 | +0.48 [-4.57, +6.03] |
| Derm7pt | Sensitivity | 395 | 395 | 63.37 | 64.36 | -0.99 [-5.94, +3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.85 | 58.33 | +1.52 [+0.13, +3.08] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.35 | 92.69 | -0.34 [-0.93, +0.24] |
| SkinCon | Positive F1 | 31008 | 644 | 62.08 | 63.27 | -1.19 [-1.62, -0.78] |
| SkinCon | Specificity | 31008 | 644 | 94.11 | 94.57 | -0.46 [-0.56, -0.37] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.98 | 66.09 | -1.10 [-1.52, -0.70] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.35 | 93.81 | -0.46 [-0.57, -0.36] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.97 | 29.35 | -0.39 [-2.03, +1.55] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.83 | 97.30 | -0.46 [-0.65, -0.29] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 88.42 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 44.17 | +0.14 [-0.83, +1.11] |
| DDI | Acc | 656 | 656 | 62.65 | 64.48 | -1.83 [-3.66, +0.00] |
| DDI | BAcc | 656 | 656 | 64.90 | 65.38 | -0.48 [-2.66, +1.76] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 67.25 | +2.34 [-1.65, +6.29] |
| DDI-V-VI | Acc | 207 | 207 | 61.35 | 62.32 | -0.97 [-4.35, +2.42] |
| DDI-V-VI | BAcc | 207 | 207 | 58.84 | 59.47 | -0.63 [-5.21, +3.94] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 54.17 | +0.00 [-8.33, +8.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.90 | 77.73 | +0.17 [-0.53, +0.87] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.90 | 77.73 | +0.17 [-0.53, +0.86] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.53 | 69.13 | +1.40 [+0.32, +2.49] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 48.35 | 35.70 | +12.66 [+8.86, +16.46] |
| Derm7pt | BAcc | 395 | 395 | 32.34 | 15.04 | +17.29 [+13.27, +21.62] |
| Derm7pt | Macro F1 | 395 | 395 | 32.26 | 19.49 | +12.77 [+8.04, +18.14] |
| Derm7pt | Sensitivity | 395 | 395 | 30.69 | 4.95 | +25.74 [+17.82, +34.65] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.38 | 60.73 | +0.64 [-0.50, +1.81] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.45 | 90.66 | -1.21 [-1.79, -0.68] |
| SkinCon | Positive F1 | 31008 | 644 | 60.22 | 61.49 | -1.27 [-1.68, -0.86] |
| SkinCon | Specificity | 31008 | 644 | 93.15 | 93.72 | -0.57 [-0.67, -0.47] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.29 | 64.50 | -1.21 [-1.61, -0.82] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.45 | 93.01 | -0.56 [-0.67, -0.45] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.83 | 29.71 | +0.12 [-1.64, +2.11] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.67 | 96.28 | -0.60 [-0.81, -0.41] |
| IU-Xray | Positive F1 | 607 | 338 | 87.76 | 87.50 | +0.26 [-2.69, +3.25] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 7.36 | 3.06 | +4.31 [+2.92, +5.83] |
| DDI | Acc | 656 | 656 | 50.91 | 57.32 | -6.40 [-8.69, -4.12] |
| DDI | BAcc | 656 | 656 | 56.39 | 60.72 | -4.33 [-6.61, -2.02] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 67.84 | +0.00 [-3.59, +3.68] |
| DDI-V-VI | Acc | 207 | 207 | 39.13 | 50.72 | -11.59 [-16.43, -6.76] |
| DDI-V-VI | BAcc | 207 | 207 | 41.47 | 51.20 | -9.73 [-14.48, -5.44] |
| DDI-V-VI | Sensitivity | 207 | 207 | 45.83 | 52.08 | -6.25 [-13.95, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 68.43 | 75.37 | -6.93 [-8.07, -5.80] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 68.43 | 75.37 | -6.93 [-8.06, -5.81] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 60.40 | 66.40 | -6.00 [-7.63, -4.40] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 72.15 | 75.44 | -3.29 [-6.33, -0.25] |
| Derm7pt | BAcc | 395 | 395 | 63.00 | 59.03 | +3.96 [-2.35, +10.29] |
| Derm7pt | Macro F1 | 395 | 395 | 57.67 | 57.19 | +0.48 [-4.57, +6.03] |
| Derm7pt | Sensitivity | 395 | 395 | 63.37 | 64.36 | -0.99 [-5.94, +3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.85 | 58.33 | +1.52 [+0.13, +3.08] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.35 | 92.69 | -0.34 [-0.93, +0.24] |
| SkinCon | Positive F1 | 31008 | 644 | 62.08 | 63.27 | -1.19 [-1.62, -0.78] |
| SkinCon | Specificity | 31008 | 644 | 94.11 | 94.57 | -0.46 [-0.56, -0.37] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.98 | 66.09 | -1.10 [-1.52, -0.70] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.35 | 93.81 | -0.46 [-0.57, -0.36] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.97 | 29.35 | -0.39 [-2.03, +1.55] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.83 | 97.30 | -0.46 [-0.65, -0.29] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 88.42 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 44.17 | +0.14 [-0.83, +1.11] |
| DDI | Acc | 656 | 656 | 62.65 | 64.48 | -1.83 [-3.66, +0.00] |
| DDI | BAcc | 656 | 656 | 64.90 | 65.38 | -0.48 [-2.66, +1.76] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 67.25 | +2.34 [-1.65, +6.29] |
| DDI-V-VI | Acc | 207 | 207 | 61.35 | 62.32 | -0.97 [-4.35, +2.42] |
| DDI-V-VI | BAcc | 207 | 207 | 58.84 | 59.47 | -0.63 [-5.21, +3.94] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 54.17 | +0.00 [-8.33, +8.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.90 | 77.73 | +0.17 [-0.53, +0.87] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.90 | 77.73 | +0.17 [-0.53, +0.86] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.53 | 69.13 | +1.40 [+0.32, +2.49] |

## mg4_cfbind_g005_v2 step=3 elapsed=0.067h · 2026-12-21T22:46:32Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.17%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,593 tokens. Mean update time was 19.87 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 2c3dcdadcc4b7ea4b82655e88322de85c5fbaa86c9c4addd17958383ca08b548. Snapshot f2ede06dc08fca66a6a0e6e99e30fc2d5263171de4c7f7bfe732fc8fc2d87845 across 17 files. Audit 74d4139e5d6a5f4310b0c95e5a8f3fa6f521a312bf1704409cfeaeecbeb08a7d. Signed rank receipts fba24ae89d5b1c58c4fb7374a80a27ae3d8da3354d520d022d54fcf18a745922.

The independent receipt calculation verified 1,292 directed observations, 2 duplicate penalties, 66 attenuated responses and 323 cited and placebo comparisons. Positive unscaled contrasts occurred on 244 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.246163, mean placebo minus cited log probability 0.517493, active fraction 0.767169, and mean squared placebo drift 0.053925. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g005_v2 step=100 elapsed=0.545h · 2026-12-21T23:15:15Z

Verified 100 optimizer updates and 25,600 sampled responses. Mean training accuracy was 75.18%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,566,168 tokens. Mean update time was 17.77 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b7d251005389dc242f768f8f550fa576f6fa0d9f3c5b0a85dd77b22a07126551. Adapter b8e429a0842fcac4857bdf98676d4c62a3b430de9aca8ec4012f0fe29ed70d7f. Snapshot a42420040bbb2b9761fd3f190a4f722674e9fb082686c80e1b44cbfa5bffa4b1 across 17 files. Audit ae8be401c6ae7df2eb799a1bdb3376df8affe746d3f92384ddc3d08265de6024. Signed rank receipts 268cd552dc842c20c68f2061cd63631344364dd6a3f541cc8a72d97e6e010b6a.

The independent receipt calculation verified 43,346 directed observations, 19 duplicate penalties, 2,153 attenuated responses and 10,429 cited and placebo comparisons. Positive unscaled contrasts occurred on 7,810 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.246396, mean placebo minus cited log probability 1.029307, active fraction 0.731305, and mean squared placebo drift 0.190974. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g005_v2 step=197 elapsed=1.020h · 2026-12-21T23:43:46Z

Verified 197 optimizer updates and 50,432 sampled responses. Mean training accuracy was 76.23%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,105,777 tokens. Mean update time was 17.68 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 279ffb95594f15ed949bbbf9654a4317477d63713924e25dd295307c7eaac06d. Adapter a89d40939a771e612f9dcca67c6c7a8fdc634183962bd45fd109ebb490a11e1d. Snapshot a0911a81fcbd18023ad2bfe0808933c0d27181c87ab11454d42efbfc63291362 across 17 files. Audit c43eda9dfb623f4b1db9aca11c5d520df179769cd077f56e52c8dca6bfe61b58. Signed rank receipts 44de16b383f2b749f7bef94dffb7691a65f2087bbdc836c557478aa854a79fb9.

The independent receipt calculation verified 85,818 directed observations, 46 duplicate penalties, 3,238 attenuated responses and 21,132 cited and placebo comparisons. Positive unscaled contrasts occurred on 14,036 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.256550, mean placebo minus cited log probability 1.758546, active fraction 0.733612, and mean squared placebo drift 0.538441. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g005_v2 step=200 elapsed=1.036h · 2026-12-21T23:44:39Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.26%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,153,886 tokens. Mean update time was 17.69 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter a23c5ae1b96504543c21cbd04b0f5fe003313a7ede35aedee003c78fbd2a2ce2. Snapshot 17cd869a7b73f6d4e2ec9484a009af86495f285f7c774ff163bd5dc1084ff7fa across 17 files. Audit aab33d62a2009d2e7677f469e9d8d038028ec7d3611d6f02e44d1490edc386d7. Signed rank receipts d9ede300db8524ea9ccb9027df2a56eadb3ab9ceb89a4a020140099384111ef2.

The independent receipt calculation verified 87,140 directed observations, 46 duplicate penalties, 3,262 attenuated responses and 21,450 cited and placebo comparisons. Positive unscaled contrasts occurred on 14,203 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.256351, mean placebo minus cited log probability 1.778595, active fraction 0.732301, and mean squared placebo drift 0.551887. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g005_v2 step=297 elapsed=1.512h · 2026-12-22T00:13:15Z

Verified 297 optimizer updates and 76,032 sampled responses. Mean training accuracy was 76.95%, with 9 invalid traces and 0 at the token limit. The ranks generated 4,726,972 tokens. Mean update time was 17.67 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order bfa94ffda41e3ed5ce1564a117fce87de05b05b32e335243968c587d452e4269. Adapter 39c99b0a6ff89f60e093a1bd08544c61d5d874dc7f5542f035f1d2c3b6f349b5. Snapshot 0e083f07847b50a9f3fafae51221fc6ad035cfd3d58dc7b58988ad6a99acb72e across 17 files. Audit 1ea78bb7fdaff70abc5ac736ab57f1811cabf7135580d9b57606031f9a24da6d. Signed rank receipts 04edff9d5772d5c74bfa50c4d58418cf7ac73b66026976aa1fc58a94b9e7ea32.

The independent receipt calculation verified 131,085 directed observations, 69 duplicate penalties, 4,008 attenuated responses and 32,306 cited and placebo comparisons. Positive unscaled contrasts occurred on 19,752 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.261332, mean placebo minus cited log probability 2.311263, active fraction 0.728866, and mean squared placebo drift 0.845820. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g005_v2 step=396 elapsed=1.989h · 2026-12-22T00:41:56Z

Verified 396 optimizer updates and 101,376 sampled responses. Mean training accuracy was 77.51%, with 9 invalid traces and 0 at the token limit. The ranks generated 6,313,543 tokens. Mean update time was 17.59 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 47fd416002985de0c507c405b57679631588523891c1d7e2a022ea0c7186586e. Adapter eb915b8eab59ef7a2030addbc9d5070317f3e43333b5fcfbd68392bace706c16. Snapshot cfb9ab0334e3b4053a0d1e427c0af9014b0aa65bd17434fe68c3da0de1ca3fcd across 17 files. Audit 6a93cd2d243236a4bc54ca298f7505ae68bff10fcd90bd11b5fe3f2497bbed86. Signed rank receipts d0544c157e2bb824fc954ad4516a4fe6ebc4e855fa9031b0d09e81bfb64b37a9.

The independent receipt calculation verified 174,772 directed observations, 88 duplicate penalties, 4,656 attenuated responses and 43,403 cited and placebo comparisons. Positive unscaled contrasts occurred on 25,149 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.277113, mean placebo minus cited log probability 2.814372, active fraction 0.717555, and mean squared placebo drift 1.326169. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g005_v2 step=400 elapsed=2.010h · 2026-12-22T00:43:05Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.57%, with 9 invalid traces and 0 at the token limit. The ranks generated 6,377,988 tokens. Mean update time was 17.59 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter dc48cd280406b2b0f529ec5290337d75546dcdb8fa73eb509f8ff84c18b18d18. Snapshot 1eb3a49daf7fbc12623c5b8076630a67fe1f565e70a25839bcfbac98e3700bed across 17 files. Audit 6219b5b5c2660aa920fb164402f1316305c2e7b185b0666f3cd85c00b2fccf61. Signed rank receipts af8c317322870ba9e98b10cb8ce7d9fc816294faf33e9da839f181c7628c1852.

The independent receipt calculation verified 176,537 directed observations, 88 duplicate penalties, 4,674 attenuated responses and 43,862 cited and placebo comparisons. Positive unscaled contrasts occurred on 25,425 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.277755, mean placebo minus cited log probability 2.835757, active fraction 0.716833, and mean squared placebo drift 1.416530. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g005_v2 step=498 elapsed=2.483h · 2026-12-22T01:11:34Z

Verified 498 optimizer updates and 127,488 sampled responses. Mean training accuracy was 77.86%, with 9 invalid traces and 0 at the token limit. The ranks generated 7,938,944 tokens. Mean update time was 17.54 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 86d92d8f556581f0eeb8b8e9846597da563752590dd42678896accd9d83013fd. Adapter 30786f8093b34a02a0a320fb04ebd0332e6ca9f454f8381cad4ab044303a3fdf. Snapshot da1905b49ac6e54b9c14efef1be5c0db0cab503287d986f6c1ecc1f75e0ad7f3 across 17 files. Audit cd08c82147bf9e6dbc5ae83c0c2a5db361f12d4c22283866020816146bf86876. Signed rank receipts b114a536005900c94edd094dcf9e1d1d0df30dfd00489f4417030680f27921db.

The independent receipt calculation verified 218,942 directed observations, 114 duplicate penalties, 5,135 attenuated responses and 54,899 cited and placebo comparisons. Positive unscaled contrasts occurred on 30,828 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.291566, mean placebo minus cited log probability 3.063709, active fraction 0.707570, and mean squared placebo drift 2.247200. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g005_v2 step=596 elapsed=2.956h · 2026-12-22T01:39:57Z

Verified 596 optimizer updates and 152,576 sampled responses. Mean training accuracy was 78.24%, with 9 invalid traces and 0 at the token limit. The ranks generated 9,496,680 tokens. Mean update time was 17.51 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order be682535522b1fd98a7b1182167586d0828d5488d1d2b8184693533c8a89591c. Adapter f6b7219005e6a9eaf7ef59e0676a45dcd1df193f2c40330aa1ee09f48b81e750. Snapshot 0503b4bd5ab5b1c6b322b8d97e83c74a7cd89e8f0488cb8b755cfac155f98512 across 17 files. Audit 71e7984fe6a2bcdb6d8d3456fdde746b7b3f6b3b2058af9cccb7cdc74965abe0. Signed rank receipts ffefe6651f841ed6a6d0af9d6ec3bb2b580db33122fb97f46e84477beb9ccda1.

The independent receipt calculation verified 261,019 directed observations, 122 duplicate penalties, 5,558 attenuated responses and 66,081 cited and placebo comparisons. Positive unscaled contrasts occurred on 35,919 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.301449, mean placebo minus cited log probability 3.538331, active fraction 0.696112, and mean squared placebo drift 2.842008. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g005_v2 step=600 elapsed=2.976h · 2026-12-22T01:41:08Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.25%, with 9 invalid traces and 0 at the token limit. The ranks generated 9,560,238 tokens. Mean update time was 17.51 seconds. Highest policy allocation was 32.65 GiB. Status COMPLETED.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter b11db98e309d28d31779d19f0af7c44d8f3f0652aa5d68a8fa4cd59bca1f54cd. Snapshot 55d5de167e921960dab1ef6dc26d4779ee11b228d8c135c79998b5d911409c9d across 13 files. Audit c2fffbf14ab2a04f52ae11372c11d5e3503d1efceea1dedf420ab065fab393a8. Signed rank receipts 39bb23d748f8e97e0a0a10ca86d6ac30b3ea01f0dcd6ecd7f7a85b5ba8fcde06.

The independent receipt calculation verified 262,716 directed observations, 122 duplicate penalties, 5,572 attenuated responses and 66,536 cited and placebo comparisons. Positive unscaled contrasts occurred on 36,081 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.301670, mean placebo minus cited log probability 3.552875, active fraction 0.696048, and mean squared placebo drift 2.841935. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## Start mg4_cfbind_g005_v2 clinical evaluation · 2026-12-22T01:41:27Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_mg4_cfbind_g005_v2. Adapter SHA-256 is b11db98e309d28d31779d19f0af7c44d8f3f0652aa5d68a8fa4cd59bca1f54cd.

## Verify first answers for mg4_cfbind_g005_v2 · 2026-12-22T01:55:03Z

MedGemma-4B with CausalDDx-Bounded-005-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 234 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 0 | 10.13 | 20.00 | 3.68 | 0.00 | — | — |
| Derm7pt | structured | 395 | 0 | 69.37 | 54.54 | 53.01 | 46.53 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 69.37 | 54.54 | 53.01 | 46.53 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 80.04 | — | 44.08 | — | 93.66 | 50.18 |
| Derm7pt checklist | structured | 2765 | 0 | 80.18 | — | 45.04 | — | 92.30 | 53.08 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 80.18 | — | 45.04 | — | 92.30 | 53.08 |
| SkinCon | raw | 31008 | 0 | 92.89 | — | 28.28 | — | 93.66 | 59.81 |
| SkinCon | structured | 31008 | 0 | 92.59 | — | 27.61 | — | 93.31 | 58.93 |
| SkinCon | structured-closed-retry | 31008 | 0 | 92.59 | — | 27.61 | — | 93.31 | 58.93 |
| IU-Xray | raw | 607 | 0 | 97.53 | — | 54.54 | — | 99.28 | 84.21 |
| IU-Xray | structured | 607 | 0 | 97.53 | — | 54.35 | — | 99.46 | 83.87 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.53 | — | 54.35 | — | 99.46 | 83.87 |
| MedThinkVQA | raw | 720 | 171 | 31.39 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 44.03 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 44.03 | — | — | — | — | — |
| DDI | raw | 656 | 25 | 72.87 | 55.90 | 56.94 | 20.47 | — | — |
| DDI V–VI | raw | 207 | 8 | 72.95 | 54.03 | 55.12 | 18.75 | — | — |
| DDI | structured | 656 | 0 | 67.38 | 63.36 | 61.62 | 54.97 | — | — |
| DDI V–VI | structured | 207 | 0 | 67.15 | 56.07 | 55.77 | 35.42 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 67.38 | 63.36 | 61.62 | 54.97 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 67.15 | 56.07 | 55.77 | 35.42 | — | — |
| Fitzpatrick17k | raw | 3000 | 38 | 61.80 | 61.80 | 58.13 | 30.87 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 75.97 | 75.97 | 75.73 | 66.00 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 75.97 | 75.97 | 75.73 | 66.00 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter b11db98e309d28d31779d19f0af7c44d8f3f0652aa5d68a8fa4cd59bca1f54cd. Prediction set c41702dd241384245f8b8b24384c4b4d5dd5cbeff347b58a40a8ca7ff1b73e74. Clinical replay d442cab4d694be598882788cdfc5d59224623080b3725efb9cee6f8e3e8643da.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 6ed3fa29b490ec3e4004c8f2956b5dc833b4b5342795e3f42eb9cbd99ec3e745 | 8b50b9e7cb0c6b58370c4173da22cca361559c06b8f939e8d71a467f3fecc7ef | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | eb4b627b8df143a9f632425385f4bb65925c00727460c865376af43597acee34 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 294e931c0d7ed4249655347dd8f32666a49af131039b10a3495ce44b105abde3 | 5dcff870dd361fc33c8ffab10cbd1bb3585ffdf1fb98814c5e3c71541670b121 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 721ca25bfd0fa848d523d23dc8ff6dad36760dca57139ffe75f2fc1bd68329e1 | 533b378f84de1aaa0042e26837ee04bd341ddfe112ce9b0dc3c87cb309957d02 | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | edd51df44ef78af4ca04b344b6aa37a1aff43ac7092fed480d1922a9d0995fe5 | 23322b1563f623eb648a1f0288b51cfa3add784cdf76b7605dfec7b4798a9f16 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | cd75733e0f128574333d1d611a3bc7bfd2781e4612df19234ba1a876dd022269 | 75152bdc3713deb0e700998648627b56c201eb6354eb41daba30686d6d39871a | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 066fe54cb734815470e8d9b3560eb2f29301230b30b378ef3d6322fb289408ba | fbbff3f7df62dd698b8c72f1a5e888c526b8d914acb82d6696df6acadca319b0 | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Start q9_cfbind_g090_v2 · 2026-12-22T01:55:27Z

The 70-hour guard registered q9_cfbind_g090_v2 at 2026-12-22T01:55:25.246120+00:00 with registered training source c7cb59d44573819576af8c6c373121d1217a4777. The launch revision is 64e6b00262fd224d7fa7fe828ba582832288e7b9. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.09. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f.

## Pair clinical outcomes for mg4_cfbind_g005_v2 · 2026-12-22T01:56:03Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 7e8d4762dbddb83a94fc8b12b6307ba970f391c7709591909ca290df6b613fa6.

### mg4_cfbind_g005_v2 minus mg4_outcome_acl_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+b11db98e309d28d31779d19f0af7c44d8f3f0652aa5d68a8fa4cd59bca1f54cd. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.37 | 69.62 | -0.25 [-2.78, +2.28] |
| Derm7pt | BAcc | 395 | 395 | 54.54 | 55.62 | -1.09 [-5.72, +3.49] |
| Derm7pt | Macro F1 | 395 | 395 | 53.01 | 54.40 | -1.40 [-5.91, +3.13] |
| Derm7pt | Sensitivity | 395 | 395 | 46.53 | 52.48 | -5.94 [-10.89, -1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 53.08 | 54.26 | -1.18 [-3.18, +0.67] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.30 | 91.19 | +1.11 [+0.29, +1.96] |
| SkinCon | Positive F1 | 31008 | 644 | 58.93 | 59.97 | -1.04 [-1.55, -0.53] |
| SkinCon | Specificity | 31008 | 644 | 93.31 | 93.55 | -0.24 [-0.38, -0.11] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.87 | 62.92 | -0.05 [-0.52, +0.41] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.84 | 92.70 | +0.15 [+0.02, +0.27] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 22.87 | 25.85 | -2.98 [-5.34, -0.54] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.99 | 96.64 | -1.65 [-2.04, -1.30] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.33 | +0.54 [-3.13, +4.06] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.10 | +0.36 [+0.00, +0.91] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.31 | -0.28 [-2.22, +1.67] |
| DDI | Acc | 656 | 656 | 67.38 | 66.16 | +1.22 [-1.83, +4.27] |
| DDI | BAcc | 656 | 656 | 63.36 | 61.97 | +1.39 [-2.17, +4.96] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 53.22 | +1.75 [-4.49, +7.95] |
| DDI-V-VI | Acc | 207 | 207 | 67.15 | 64.25 | +2.90 [-2.90, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 56.07 | 54.91 | +1.16 [-6.45, +8.77] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 37.50 | -2.08 [-15.91, +11.76] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.97 | 76.77 | -0.80 [-1.93, +0.37] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.97 | 76.77 | -0.80 [-1.94, +0.36] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.00 | 66.47 | -0.47 [-2.32, +1.39] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 10.13 | 0.76 | +9.37 [+8.35, +10.13] |
| Derm7pt | BAcc | 395 | 395 | 20.00 | 1.65 | +18.35 [+15.66, +20.00] |
| Derm7pt | Macro F1 | 395 | 395 | 3.68 | 2.88 | +0.80 [-3.41, +3.68] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 1.98 | -1.98 [-4.95, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 50.18 | 56.15 | -5.97 [-8.67, -3.38] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.66 | 88.82 | +4.84 [+3.68, +6.04] |
| SkinCon | Positive F1 | 31008 | 644 | 59.81 | 58.12 | +1.69 [+1.15, +2.24] |
| SkinCon | Specificity | 31008 | 644 | 93.66 | 92.71 | +0.96 [+0.81, +1.09] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.71 | 60.76 | +1.95 [+1.38, +2.50] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.84 | 91.67 | +1.18 [+1.01, +1.34] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.97 | 27.13 | -0.17 [-1.88, +1.43] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.63 | 96.47 | +0.16 [-0.05, +0.37] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 85.71 | -1.50 [-5.79, +1.95] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.56] |
| MedThinkVQA | Acc | 720 | 720 | 31.39 | 18.89 | +12.50 [+9.86, +15.28] |
| DDI | Acc | 656 | 656 | 72.87 | 57.77 | +15.09 [+11.89, +18.29] |
| DDI | BAcc | 656 | 656 | 55.90 | 45.32 | +10.58 [+7.42, +13.67] |
| DDI | Sensitivity | 656 | 656 | 20.47 | 19.30 | +1.17 [-3.76, +6.15] |
| DDI-V-VI | Acc | 207 | 207 | 72.95 | 54.11 | +18.84 [+13.04, +25.12] |
| DDI-V-VI | BAcc | 207 | 207 | 54.03 | 43.22 | +10.81 [+5.34, +16.16] |
| DDI-V-VI | Sensitivity | 207 | 207 | 18.75 | 22.92 | -4.17 [-12.82, +3.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 61.80 | 54.73 | +7.07 [+5.53, +8.67] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 61.80 | 54.73 | +7.07 [+5.53, +8.65] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 30.87 | 29.93 | +0.93 [-1.37, +3.32] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.37 | 69.62 | -0.25 [-2.78, +2.28] |
| Derm7pt | BAcc | 395 | 395 | 54.54 | 55.62 | -1.09 [-5.72, +3.49] |
| Derm7pt | Macro F1 | 395 | 395 | 53.01 | 54.40 | -1.40 [-5.91, +3.13] |
| Derm7pt | Sensitivity | 395 | 395 | 46.53 | 52.48 | -5.94 [-10.89, -1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 53.08 | 54.26 | -1.18 [-3.18, +0.67] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.30 | 91.19 | +1.11 [+0.29, +1.96] |
| SkinCon | Positive F1 | 31008 | 644 | 58.93 | 59.97 | -1.04 [-1.55, -0.53] |
| SkinCon | Specificity | 31008 | 644 | 93.31 | 93.55 | -0.24 [-0.38, -0.11] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.87 | 62.92 | -0.05 [-0.52, +0.41] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.84 | 92.70 | +0.15 [+0.02, +0.27] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 22.87 | 25.85 | -2.98 [-5.34, -0.54] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.99 | 96.64 | -1.65 [-2.04, -1.30] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.33 | +0.54 [-3.13, +4.06] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.10 | +0.36 [+0.00, +0.91] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.31 | -0.28 [-2.22, +1.67] |
| DDI | Acc | 656 | 656 | 67.38 | 66.16 | +1.22 [-1.83, +4.27] |
| DDI | BAcc | 656 | 656 | 63.36 | 61.97 | +1.39 [-2.17, +4.96] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 53.22 | +1.75 [-4.49, +7.95] |
| DDI-V-VI | Acc | 207 | 207 | 67.15 | 64.25 | +2.90 [-2.90, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 56.07 | 54.91 | +1.16 [-6.45, +8.77] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 37.50 | -2.08 [-15.91, +11.76] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.97 | 76.77 | -0.80 [-1.93, +0.37] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.97 | 76.77 | -0.80 [-1.94, +0.36] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.00 | 66.47 | -0.47 [-2.32, +1.39] |

### mg4_cfbind_g005_v2 minus mg4_sonly_v1

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+b11db98e309d28d31779d19f0af7c44d8f3f0652aa5d68a8fa4cd59bca1f54cd. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.37 | 69.87 | -0.51 [-3.04, +2.03] |
| Derm7pt | BAcc | 395 | 395 | 54.54 | 57.14 | -2.60 [-7.88, +2.68] |
| Derm7pt | Macro F1 | 395 | 395 | 53.01 | 56.02 | -3.01 [-8.19, +2.25] |
| Derm7pt | Sensitivity | 395 | 395 | 46.53 | 50.50 | -3.96 [-7.92, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 53.08 | 47.74 | +5.34 [+3.17, +7.67] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.30 | 94.63 | -2.32 [-3.14, -1.56] |
| SkinCon | Positive F1 | 31008 | 644 | 58.93 | 57.38 | +1.55 [+0.97, +2.14] |
| SkinCon | Specificity | 31008 | 644 | 93.31 | 92.91 | +0.39 [+0.23, +0.56] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.87 | 64.06 | -1.19 [-1.66, -0.72] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.84 | 93.37 | -0.53 [-0.65, -0.41] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 22.87 | 15.56 | +7.31 [+5.24, +9.36] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.99 | 91.25 | +3.74 [+3.11, +4.36] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.87 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.46 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.17 | -0.14 [-1.39, +1.11] |
| DDI | Acc | 656 | 656 | 67.38 | 64.18 | +3.20 [+0.91, +5.49] |
| DDI | BAcc | 656 | 656 | 63.36 | 63.09 | +0.27 [-2.35, +2.74] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 60.82 | -5.85 [-10.42, -1.65] |
| DDI-V-VI | Acc | 207 | 207 | 67.15 | 65.22 | +1.93 [-2.42, +6.76] |
| DDI-V-VI | BAcc | 207 | 207 | 56.07 | 58.45 | -2.38 [-8.93, +4.11] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 45.83 | -10.42 [-22.73, +1.85] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.97 | 78.07 | -2.10 [-2.87, -1.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.97 | 78.07 | -2.10 [-2.87, -1.32] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.00 | 70.60 | -4.60 [-5.91, -3.34] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 10.13 | 0.51 | +9.62 [+8.86, +10.13] |
| Derm7pt | BAcc | 395 | 395 | 20.00 | 0.40 | +19.60 [+19.01, +20.00] |
| Derm7pt | Macro F1 | 395 | 395 | 3.68 | 0.78 | +2.90 [+1.79, +3.68] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 1.98 | -1.98 [-4.95, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 50.18 | 50.75 | -0.57 [-2.71, +1.52] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.66 | 93.13 | +0.53 [-0.05, +1.15] |
| SkinCon | Positive F1 | 31008 | 644 | 59.81 | 59.23 | +0.58 [+0.10, +1.05] |
| SkinCon | Specificity | 31008 | 644 | 93.66 | 93.36 | +0.31 [+0.19, +0.43] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.71 | 62.16 | +0.55 [+0.06, +1.04] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.84 | 92.49 | +0.35 [+0.22, +0.49] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.97 | 26.05 | +0.92 [-0.63, +2.48] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.63 | 96.48 | +0.14 [-0.08, +0.38] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 85.11 | -0.90 [-3.13, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 31.39 | 17.50 | +13.89 [+11.11, +16.67] |
| DDI | Acc | 656 | 656 | 72.87 | 59.60 | +13.26 [+10.37, +16.16] |
| DDI | BAcc | 656 | 656 | 55.90 | 44.66 | +11.24 [+8.14, +14.39] |
| DDI | Sensitivity | 656 | 656 | 20.47 | 13.45 | +7.02 [+1.84, +12.43] |
| DDI-V-VI | Acc | 207 | 207 | 72.95 | 52.66 | +20.29 [+14.49, +26.09] |
| DDI-V-VI | BAcc | 207 | 207 | 54.03 | 39.37 | +14.66 [+8.66, +20.69] |
| DDI-V-VI | Sensitivity | 207 | 207 | 18.75 | 14.58 | +4.17 [-5.66, +14.29] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 61.80 | 52.23 | +9.57 [+8.07, +11.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 61.80 | 52.23 | +9.57 [+8.07, +11.04] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 30.87 | 25.13 | +5.73 [+3.48, +8.07] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.37 | 69.87 | -0.51 [-3.04, +2.03] |
| Derm7pt | BAcc | 395 | 395 | 54.54 | 57.14 | -2.60 [-7.88, +2.68] |
| Derm7pt | Macro F1 | 395 | 395 | 53.01 | 55.87 | -2.87 [-8.07, +2.39] |
| Derm7pt | Sensitivity | 395 | 395 | 46.53 | 50.50 | -3.96 [-7.92, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 53.08 | 47.74 | +5.34 [+3.17, +7.67] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.30 | 94.63 | -2.32 [-3.14, -1.56] |
| SkinCon | Positive F1 | 31008 | 644 | 58.93 | 57.38 | +1.55 [+0.97, +2.14] |
| SkinCon | Specificity | 31008 | 644 | 93.31 | 92.91 | +0.39 [+0.23, +0.56] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.87 | 64.06 | -1.19 [-1.66, -0.72] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.84 | 93.37 | -0.53 [-0.65, -0.41] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 22.87 | 15.56 | +7.31 [+5.24, +9.36] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.99 | 91.25 | +3.74 [+3.11, +4.36] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.87 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.46 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.17 | -0.14 [-1.39, +1.11] |
| DDI | Acc | 656 | 656 | 67.38 | 64.18 | +3.20 [+0.91, +5.49] |
| DDI | BAcc | 656 | 656 | 63.36 | 63.09 | +0.27 [-2.35, +2.74] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 60.82 | -5.85 [-10.42, -1.65] |
| DDI-V-VI | Acc | 207 | 207 | 67.15 | 65.22 | +1.93 [-2.42, +6.76] |
| DDI-V-VI | BAcc | 207 | 207 | 56.07 | 58.45 | -2.38 [-8.93, +4.11] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 45.83 | -10.42 [-22.73, +1.85] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.97 | 78.07 | -2.10 [-2.87, -1.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.97 | 78.07 | -2.10 [-2.87, -1.32] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.00 | 70.60 | -4.60 [-5.91, -3.34] |

### mg4_cfbind_g005_v2 minus mg4_sonly_ont_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+b11db98e309d28d31779d19f0af7c44d8f3f0652aa5d68a8fa4cd59bca1f54cd. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.37 | 70.63 | -1.27 [-4.05, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 54.54 | 58.05 | -3.51 [-9.89, +2.52] |
| Derm7pt | Macro F1 | 395 | 395 | 53.01 | 57.41 | -4.40 [-9.77, +0.67] |
| Derm7pt | Sensitivity | 395 | 395 | 46.53 | 54.46 | -7.92 [-13.86, -2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 53.08 | 53.53 | -0.45 [-2.36, +1.44] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.30 | 92.64 | -0.34 [-1.09, +0.43] |
| SkinCon | Positive F1 | 31008 | 644 | 58.93 | 49.82 | +9.12 [+8.38, +9.86] |
| SkinCon | Specificity | 31008 | 644 | 93.31 | 89.84 | +3.47 [+3.20, +3.74] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.87 | 63.30 | -0.42 [-0.91, +0.05] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.84 | 93.12 | -0.28 [-0.41, -0.15] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 22.87 | 8.72 | +14.15 [+10.60, +17.55] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.99 | 77.97 | +17.02 [+15.95, +18.10] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.87 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.46 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.31 | -0.28 [-1.39, +0.69] |
| DDI | Acc | 656 | 656 | 67.38 | 64.18 | +3.20 [+1.22, +5.34] |
| DDI | BAcc | 656 | 656 | 63.36 | 61.20 | +2.16 [-0.28, +4.62] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 54.97 | +0.00 [-4.29, +4.22] |
| DDI-V-VI | Acc | 207 | 207 | 67.15 | 64.25 | +2.90 [-0.97, +6.76] |
| DDI-V-VI | BAcc | 207 | 207 | 56.07 | 54.19 | +1.89 [-4.26, +8.13] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 35.42 | +0.00 [-11.63, +11.76] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.97 | 76.67 | -0.70 [-1.50, +0.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.97 | 76.67 | -0.70 [-1.50, +0.07] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.00 | 67.60 | -1.60 [-2.88, -0.34] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 10.13 | 1.77 | +8.35 [+7.09, +9.37] |
| Derm7pt | BAcc | 395 | 395 | 20.00 | 1.39 | +18.61 [+17.62, +19.41] |
| Derm7pt | Macro F1 | 395 | 395 | 3.68 | 2.52 | +1.16 [-0.53, +2.59] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 6.93 | -6.93 [-11.88, -2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 50.18 | 54.41 | -4.23 [-7.08, -1.42] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.66 | 90.71 | +2.95 [+1.95, +4.02] |
| SkinCon | Positive F1 | 31008 | 644 | 59.81 | 59.36 | +0.45 [-0.00, +0.89] |
| SkinCon | Specificity | 31008 | 644 | 93.66 | 93.37 | +0.29 [+0.18, +0.41] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.71 | 62.38 | +0.34 [-0.10, +0.78] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.84 | 92.54 | +0.30 [+0.18, +0.43] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.97 | 25.71 | +1.26 [+0.08, +2.65] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.63 | 96.39 | +0.24 [-0.02, +0.51] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 85.42 | -1.21 [-4.22, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.28 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 31.39 | 19.03 | +12.36 [+9.72, +15.14] |
| DDI | Acc | 656 | 656 | 72.87 | 68.29 | +4.57 [+2.44, +6.71] |
| DDI | BAcc | 656 | 656 | 55.90 | 51.30 | +4.61 [+2.23, +7.11] |
| DDI | Sensitivity | 656 | 656 | 20.47 | 15.79 | +4.68 [+0.58, +8.99] |
| DDI-V-VI | Acc | 207 | 207 | 72.95 | 66.67 | +6.28 [+1.93, +11.11] |
| DDI-V-VI | BAcc | 207 | 207 | 54.03 | 48.49 | +5.54 [+0.81, +10.61] |
| DDI-V-VI | Sensitivity | 207 | 207 | 18.75 | 14.58 | +4.17 [-3.92, +12.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 61.80 | 57.03 | +4.77 [+3.43, +6.10] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 61.80 | 57.03 | +4.77 [+3.44, +6.10] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 30.87 | 27.07 | +3.80 [+1.62, +5.95] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.37 | 70.63 | -1.27 [-4.05, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 54.54 | 58.05 | -3.51 [-9.89, +2.52] |
| Derm7pt | Macro F1 | 395 | 395 | 53.01 | 57.41 | -4.40 [-9.77, +0.67] |
| Derm7pt | Sensitivity | 395 | 395 | 46.53 | 54.46 | -7.92 [-13.86, -2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 53.08 | 53.53 | -0.45 [-2.36, +1.44] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.30 | 92.64 | -0.34 [-1.09, +0.43] |
| SkinCon | Positive F1 | 31008 | 644 | 58.93 | 49.82 | +9.12 [+8.38, +9.86] |
| SkinCon | Specificity | 31008 | 644 | 93.31 | 89.84 | +3.47 [+3.20, +3.74] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.87 | 63.30 | -0.42 [-0.91, +0.05] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.84 | 93.12 | -0.28 [-0.41, -0.15] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 22.87 | 8.72 | +14.15 [+10.60, +17.55] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.99 | 77.97 | +17.02 [+15.95, +18.10] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.87 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.46 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.31 | -0.28 [-1.39, +0.69] |
| DDI | Acc | 656 | 656 | 67.38 | 64.18 | +3.20 [+1.22, +5.34] |
| DDI | BAcc | 656 | 656 | 63.36 | 61.20 | +2.16 [-0.28, +4.62] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 54.97 | +0.00 [-4.29, +4.22] |
| DDI-V-VI | Acc | 207 | 207 | 67.15 | 64.25 | +2.90 [-0.97, +6.76] |
| DDI-V-VI | BAcc | 207 | 207 | 56.07 | 54.19 | +1.89 [-4.26, +8.13] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 35.42 | +0.00 [-11.63, +11.76] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.97 | 76.67 | -0.70 [-1.50, +0.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.97 | 76.67 | -0.70 [-1.50, +0.07] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.00 | 67.60 | -1.60 [-2.88, -0.34] |

### mg4_cfbind_g005_v2 minus mg4_cfbind_g015_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+b11db98e309d28d31779d19f0af7c44d8f3f0652aa5d68a8fa4cd59bca1f54cd. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+b2bb92668ef9e1d87e241261e9206d4c494630d6a555957a3e16bc9f49b9ef29.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.37 | 68.61 | +0.76 [-2.28, +3.80] |
| Derm7pt | BAcc | 395 | 395 | 54.54 | 55.51 | -0.97 [-7.46, +5.55] |
| Derm7pt | Macro F1 | 395 | 395 | 53.01 | 54.15 | -1.14 [-6.95, +4.83] |
| Derm7pt | Sensitivity | 395 | 395 | 46.53 | 48.51 | -1.98 [-5.94, +1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 53.08 | 52.47 | +0.61 [-1.10, +2.38] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.30 | 91.92 | +0.39 [-0.38, +1.16] |
| SkinCon | Positive F1 | 31008 | 644 | 58.93 | 56.34 | +2.60 [+2.03, +3.17] |
| SkinCon | Specificity | 31008 | 644 | 93.31 | 92.30 | +1.00 [+0.84, +1.17] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.87 | 63.04 | -0.16 [-0.59, +0.27] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.84 | 92.79 | +0.05 [-0.07, +0.17] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 22.87 | 15.61 | +7.26 [+4.95, +9.55] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.99 | 90.54 | +4.45 [+3.82, +5.09] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 85.42 | -1.55 [-5.88, +2.04] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.28 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.44 | -0.42 [-1.67, +0.83] |
| DDI | Acc | 656 | 656 | 67.38 | 68.75 | -1.37 [-3.51, +0.76] |
| DDI | BAcc | 656 | 656 | 63.36 | 63.34 | +0.02 [-2.41, +2.47] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 52.05 | +2.92 [-1.16, +7.14] |
| DDI-V-VI | Acc | 207 | 207 | 67.15 | 68.12 | -0.97 [-4.35, +2.42] |
| DDI-V-VI | BAcc | 207 | 207 | 56.07 | 56.70 | -0.63 [-4.18, +2.99] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 35.42 | +0.00 [-6.00, +5.89] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.97 | 75.20 | +0.77 [-0.10, +1.63] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.97 | 75.20 | +0.77 [-0.10, +1.64] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.00 | 63.20 | +2.80 [+1.42, +4.19] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 10.13 | 55.44 | -45.32 [-45.32, -45.32] |
| Derm7pt | BAcc | 395 | 395 | 20.00 | 20.00 | +0.00 [+0.00, +0.00] |
| Derm7pt | Macro F1 | 395 | 395 | 3.68 | 14.29 | -10.61 [-10.66, -10.59] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 0.00 | +0.00 [+0.00, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 50.18 | 41.92 | +8.26 [+5.63, +11.17] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.66 | 95.50 | -1.84 [-2.65, -1.04] |
| SkinCon | Positive F1 | 31008 | 644 | 59.81 | 62.93 | -3.12 [-3.92, -2.32] |
| SkinCon | Specificity | 31008 | 644 | 93.66 | 95.55 | -1.88 [-2.05, -1.71] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.71 | 65.62 | -2.91 [-3.71, -2.10] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.84 | 94.82 | -1.98 [-2.17, -1.79] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.97 | 26.51 | +0.46 [-3.12, +4.19] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.63 | 98.17 | -1.54 [-1.92, -1.21] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 83.87 | +0.34 [-2.64, +3.46] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 31.39 | 25.14 | +6.25 [+3.89, +8.61] |
| DDI | Acc | 656 | 656 | 72.87 | 71.04 | +1.83 [-0.30, +3.96] |
| DDI | BAcc | 656 | 656 | 55.90 | 54.67 | +1.24 [-1.24, +3.72] |
| DDI | Sensitivity | 656 | 656 | 20.47 | 20.47 | +0.00 [-4.37, +4.40] |
| DDI-V-VI | Acc | 207 | 207 | 72.95 | 69.08 | +3.86 [-0.48, +8.21] |
| DDI-V-VI | BAcc | 207 | 207 | 54.03 | 52.24 | +1.79 [-2.67, +6.16] |
| DDI-V-VI | Sensitivity | 207 | 207 | 18.75 | 20.83 | -2.08 [-9.52, +4.88] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 61.80 | 56.07 | +5.73 [+4.60, +6.90] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 61.80 | 56.07 | +5.73 [+4.60, +6.89] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 30.87 | 23.87 | +7.00 [+5.19, +8.77] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.37 | 68.61 | +0.76 [-2.28, +3.80] |
| Derm7pt | BAcc | 395 | 395 | 54.54 | 55.51 | -0.97 [-7.46, +5.55] |
| Derm7pt | Macro F1 | 395 | 395 | 53.01 | 54.15 | -1.14 [-6.95, +4.83] |
| Derm7pt | Sensitivity | 395 | 395 | 46.53 | 48.51 | -1.98 [-5.94, +1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 53.08 | 52.47 | +0.61 [-1.10, +2.38] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.30 | 91.92 | +0.39 [-0.38, +1.16] |
| SkinCon | Positive F1 | 31008 | 644 | 58.93 | 56.34 | +2.60 [+2.03, +3.17] |
| SkinCon | Specificity | 31008 | 644 | 93.31 | 92.30 | +1.00 [+0.84, +1.17] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.87 | 63.04 | -0.16 [-0.59, +0.27] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.84 | 92.79 | +0.05 [-0.07, +0.17] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 22.87 | 15.61 | +7.26 [+4.95, +9.55] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.99 | 90.54 | +4.45 [+3.82, +5.09] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 85.42 | -1.55 [-5.88, +2.04] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.28 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.44 | -0.42 [-1.67, +0.83] |
| DDI | Acc | 656 | 656 | 67.38 | 68.75 | -1.37 [-3.51, +0.76] |
| DDI | BAcc | 656 | 656 | 63.36 | 63.34 | +0.02 [-2.41, +2.47] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 52.05 | +2.92 [-1.16, +7.14] |
| DDI-V-VI | Acc | 207 | 207 | 67.15 | 68.12 | -0.97 [-4.35, +2.42] |
| DDI-V-VI | BAcc | 207 | 207 | 56.07 | 56.70 | -0.63 [-4.18, +2.99] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 35.42 | +0.00 [-6.00, +5.89] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.97 | 75.20 | +0.77 [-0.10, +1.63] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.97 | 75.20 | +0.77 [-0.10, +1.64] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.00 | 63.20 | +2.80 [+1.42, +4.19] |

## q9_cfbind_g090_v2 step=3 elapsed=0.073h · 2026-12-22T02:00:32Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.25%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,467 tokens. Mean update time was 18.37 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter f969e82e41859b8b37ed1ebeb0323d0b35c0c1a24556c6288bb2342c06c9f76f. Snapshot 64f7990b5f907b827af54a286c74c3a9c311d6394804fa0f248ab1d539c4f8c1 across 17 files. Audit 236fe4fed0955a37229bab6c9baa2b39b19fe1a6025fe486ba26577c1c85e3dd. Signed rank receipts ba0623d70a603133e17123e64cd0172b955147f4482a32418f660248d3c33f3a.

The independent receipt calculation verified 1,274 directed observations, 0 duplicate penalties, 40 attenuated responses and 324 cited and placebo comparisons. Positive unscaled contrasts occurred on 291 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.133884, mean placebo minus cited log probability 1.032706, active fraction 0.419305, and mean squared placebo drift 0.054486. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## q9_cfbind_g090_v2 step=115 elapsed=0.548h · 2026-12-22T02:29:01Z

Verified 115 optimizer updates and 29,440 sampled responses. Mean training accuracy was 78.47%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,745,240 tokens. Mean update time was 15.36 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order f52a9bcda8ca8ee926047f780875532f5a789e21bf2adea2d78fc42ad4941a36. Adapter 0103d664a6872b60a3fdedd1c4e3a5700b8f9da12646291753da7ce8181f8de1. Snapshot e40ad67d9d3a32703d0829c50208ba07e37e497c0c7f148a32b2bcf1c4e13a13 across 17 files. Audit f12ee271bf21c94a03fdbcb23ac5365d29f9bd3788867618718309c8a59d5f23. Signed rank receipts f0915b0936a7085ade516b38905247e1a6764efb1f7d3e1bd1437c2e0175389c.

The independent receipt calculation verified 47,373 directed observations, 5 duplicate penalties, 1,625 attenuated responses and 12,553 cited and placebo comparisons. Positive unscaled contrasts occurred on 11,256 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.111374, mean placebo minus cited log probability 1.847363, active fraction 0.295631, and mean squared placebo drift 0.075489. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## q9_cfbind_g090_v2 step=200 elapsed=0.909h · 2026-12-22T02:50:42Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 78.95%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,042,765 tokens. Mean update time was 15.32 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 146bedc16a9032342649c8839ecf1aa6481095b1e7f02773bcdde51e6e30f126. Snapshot b41127f189f4d043743500bc04a1790fda78f4a73767594cea461f8adca047b6 across 17 files. Audit 7efb579d9b4ad4491103a4e2f31e55410361d3b445ca7920201d86ddd47f48c1. Signed rank receipts 00faaeb025e283cb3a0910a49e1bcd58cb8aa26c19ab81e05a1c994de3f806f3.

The independent receipt calculation verified 82,662 directed observations, 15 duplicate penalties, 2,497 attenuated responses and 22,052 cited and placebo comparisons. Positive unscaled contrasts occurred on 19,964 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.104747, mean placebo minus cited log probability 2.220017, active fraction 0.272377, and mean squared placebo drift 0.079947. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## q9_cfbind_g090_v2 step=312 elapsed=1.385h · 2026-12-22T03:19:18Z

Verified 312 optimizer updates and 79,872 sampled responses. Mean training accuracy was 79.53%, with 3 invalid traces and 0 at the token limit. The ranks generated 4,768,981 tokens. Mean update time was 15.31 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order f1af9abcf362912c43f46ea1075321864f898b8d89d3612860e8d990014fcd18. Adapter 4385ef8cd6d111c190e433e887724139db9070237c6bf0ad9411a5f2cd69dd67. Snapshot 9030d3fbd30ff0505ca7b3a50479a1d75eb485f23f90778f037e68cdcd3b3c7d across 17 files. Audit 7703a79fa5c6ffd40a2753c9685cf13975627d20dfb9afb481461c0323918b8f. Signed rank receipts b9ead5771dd54b633a95e6353bc322574a75524f8530d06c83678e4075c6c9f9.

The independent receipt calculation verified 129,655 directed observations, 25 duplicate penalties, 3,440 attenuated responses and 34,903 cited and placebo comparisons. Positive unscaled contrasts occurred on 31,718 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.101866, mean placebo minus cited log probability 2.692472, active fraction 0.255737, and mean squared placebo drift 0.125882. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## q9_cfbind_g090_v2 step=400 elapsed=1.744h · 2026-12-22T03:40:49Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 79.07%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,126,600 tokens. Mean update time was 15.17 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter f88e1f2bfab5dfc9d1ce3356798a9c184a045f7c4a380e07567f8fa4d7625ec1. Snapshot 0952758ad95cf4c702eec320393b1116a71434c772a689312f1883a84aadd295 across 17 files. Audit ab145f5686577f895fc69b0c5b1f601c569d51dd1e0779fb66438bb17bb908ad. Signed rank receipts d8fdad13d2171a4fc8f9a53250edd2f2096f6994dfbd233a098f3f3daacb8f34.

The independent receipt calculation verified 166,804 directed observations, 34 duplicate penalties, 4,148 attenuated responses and 44,155 cited and placebo comparisons. Positive unscaled contrasts occurred on 40,319 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.101585, mean placebo minus cited log probability 3.007135, active fraction 0.235545, and mean squared placebo drift 0.193429. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## q9_cfbind_g090_v2 step=517 elapsed=2.217h · 2026-12-22T04:09:12Z

Verified 517 optimizer updates and 132,352 sampled responses. Mean training accuracy was 78.76%, with 7 invalid traces and 0 at the token limit. The ranks generated 7,918,534 tokens. Mean update time was 15.02 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 1b88f77e97ac053f054e49824be357f7fc2c9ac03926198791c9a69f78bda216. Adapter 8835ee16fd152b1aab9fb09f49d407093295ef2b4efd893eff6f63dffeaebae6. Snapshot b5a7fa0942aab620a22741be9d4dc7117059666bedece7f2d15d9199ea0cc2ae across 17 files. Audit f88ccfddd57be35dce330168ba972e373da357f6c750d20d0ebb9d67c0216a25. Signed rank receipts 0bfb966064d307411beddbbd2505970b6186158ac987102489ede0e1a22e13cf.

The independent receipt calculation verified 215,596 directed observations, 46 duplicate penalties, 5,065 attenuated responses and 56,582 cited and placebo comparisons. Positive unscaled contrasts occurred on 51,785 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.101402, mean placebo minus cited log probability 3.404765, active fraction 0.215116, and mean squared placebo drift 0.293299. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## q9_cfbind_g090_v2 step=600 elapsed=2.567h · 2026-12-22T04:30:12Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 79.09%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,193,690 tokens. Mean update time was 15.04 seconds. Highest policy allocation was 42.60 GiB. Status COMPLETED.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter ced798960c26679642a710b5ce314a184e38f697274de3d36237a403eb6a8564. Snapshot 91c0a3068502cb6f0cddda69bbd477c14babaa0bb4795b348706c4e3cd271e3a across 13 files. Audit fe5f9fde635db9e58c32fbb64e03206aacd6b54e221d876758097a4ff8dcf9b9. Signed rank receipts d36b845b737a4a7d11871420d7ac1b47c200923a634262d49850f918683d60a8.

The independent receipt calculation verified 250,054 directed observations, 49 duplicate penalties, 5,588 attenuated responses and 66,077 cited and placebo comparisons. Positive unscaled contrasts occurred on 60,410 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.105333, mean placebo minus cited log probability 3.787921, active fraction 0.208168, and mean squared placebo drift 0.576734. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## Start q9_cfbind_g090_v2 clinical evaluation · 2026-12-22T04:30:31Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_cfbind_g090_v2. Adapter SHA-256 is ced798960c26679642a710b5ce314a184e38f697274de3d36237a403eb6a8564.

## Verify first answers for q9_cfbind_g090_v2 · 2026-12-22T04:43:46Z

Qwen3.5-9B with CausalDDx-Bounded-090-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,087 invalid responses and the structured prompt yielded 9. The structured first-answer invalid rate reached 1% on Derm7pt. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 395 | 0.00 | 0.00 | 0.00 | 0.00 | — | — |
| Derm7pt | structured | 395 | 9 | 71.39 | 50.89 | 49.74 | 52.48 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 71.65 | 51.39 | 49.19 | 52.48 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 80.94 | — | 51.23 | — | 91.48 | 56.91 |
| Derm7pt checklist | structured | 2765 | 0 | 80.94 | — | 45.83 | — | 93.95 | 52.99 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 80.94 | — | 45.83 | — | 93.95 | 52.99 |
| SkinCon | raw | 31008 | 0 | 92.51 | — | 32.34 | — | 92.96 | 59.75 |
| SkinCon | structured | 31008 | 0 | 93.31 | — | 33.41 | — | 93.98 | 61.83 |
| SkinCon | structured-closed-retry | 31008 | 0 | 93.31 | — | 33.41 | — | 93.98 | 61.83 |
| IU-Xray | raw | 607 | 0 | 97.86 | — | 59.33 | — | 99.10 | 86.87 |
| IU-Xray | structured | 607 | 0 | 97.69 | — | 55.49 | — | 99.10 | 85.71 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.69 | — | 55.49 | — | 99.10 | 85.71 |
| MedThinkVQA | raw | 720 | 672 | 2.78 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 43.06 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 43.06 | — | — | — | — | — |
| DDI | raw | 656 | 5 | 60.67 | 62.80 | 58.15 | 67.25 | — | — |
| DDI V–VI | raw | 207 | 3 | 58.45 | 54.05 | 52.18 | 45.83 | — | — |
| DDI | structured | 656 | 0 | 64.33 | 64.71 | 60.75 | 65.50 | — | — |
| DDI V–VI | structured | 207 | 0 | 63.29 | 58.65 | 56.25 | 50.00 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 64.33 | 64.71 | 60.75 | 65.50 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 63.29 | 58.65 | 56.25 | 50.00 | — | — |
| Fitzpatrick17k | raw | 3000 | 15 | 76.27 | 76.27 | 76.18 | 65.60 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 76.27 | 76.27 | 75.93 | 64.47 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 76.27 | 76.27 | 75.93 | 64.47 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter ced798960c26679642a710b5ce314a184e38f697274de3d36237a403eb6a8564. Prediction set fa2dd4669368c5e2cedb39966538eac3e24ed6649071754503f9a5e4b28db447. Clinical replay eadcee5f1712610baae73ae6f2a0828bfef776f0ccdd2f37b877d818c094cb16.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 32228964f328a205694bf96ad076c8db78a65dad65479ba8f2d6c42d815f98b5 | 8bc1e5aa4cc1225f6060e3dcb1339dc90ae3d269a570cf370a857216680570de | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 5532a8e5c34522fdad1bf86afcbfc7eb7f1e67cec54e0b64945f2c3eb97dfcbb | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | f431af086cce42183b08547bfcfb13c97a9dea65596095c3c7776a050a913ffc | 3d2e8aa0f37b9cb9f4857b7a3458a31c7abe1fc0b281290b84a44448d0f838c4 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 163354f901040c775f9a18ecd8f5e158025b82f0692c475cd5d8e0c96127825d | e6919cfaae4e37e9ced945e7f299fad55d6af690fed573c760a107081fcd8c2a | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | f9a50c93e7f5946bdf985e793448d7aa2d1c9edbada64c825cc6ee8038a1b1a7 | 8cc3dbc9f1cd1e8d6ad831a7ea4ad9d079a366ba896c1e07f5b9638b4b5f46f9 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | a195c1b908ed0d2246c6f023231d96fe499675a3b3efb1ac4e2262c54644aed0 | 55b28eeef6b1b70899e3abe780918c5bacb6d5a58863ced0566ffcdec852cac5 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 84389461e959441dc366be831e9e154ee0d08818517ec25a4b2829b00aaca57c | d7ee108799c7309f90251658a0495206c9fe4b6b76435f0361f3ecd052b5876c | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Start mg4_cfbind_g002_v2 · 2026-12-22T04:44:10Z

The 70-hour guard registered mg4_cfbind_g002_v2 at 2026-12-22T04:44:08.741248+00:00 with registered training source c7cb59d44573819576af8c6c373121d1217a4777. The launch revision is 64e6b00262fd224d7fa7fe828ba582832288e7b9. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.002. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d.

## Pair clinical outcomes for q9_cfbind_g090_v2 · 2026-12-22T04:44:46Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 d4983f7386bbcc0aeb17c3bae5928a5866eb6a1dee8eab3b29ab017c44bcc55e.

### q9_cfbind_g090_v2 minus q9_outcome_acl_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+ced798960c26679642a710b5ce314a184e38f697274de3d36237a403eb6a8564. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 71.39 | 74.94 | -3.54 [-6.84, -0.25] |
| Derm7pt | BAcc | 395 | 395 | 50.89 | 57.20 | -6.30 [-13.32, +0.64] |
| Derm7pt | Macro F1 | 395 | 395 | 49.74 | 55.76 | -6.01 [-12.89, +0.40] |
| Derm7pt | Sensitivity | 395 | 395 | 52.48 | 60.40 | -7.92 [-14.85, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.99 | 61.98 | -8.99 [-12.11, -6.08] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.95 | 89.21 | +4.74 [+3.64, +5.90] |
| SkinCon | Positive F1 | 31008 | 644 | 61.83 | 62.85 | -1.02 [-1.63, -0.38] |
| SkinCon | Specificity | 31008 | 644 | 93.98 | 94.42 | -0.44 [-0.57, -0.30] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.56 | 65.59 | -1.03 [-1.67, -0.38] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.16 | 93.58 | -0.42 [-0.58, -0.26] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.16 | 28.28 | +1.88 [-0.83, +4.97] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.93 | 97.44 | -0.51 [-0.73, -0.30] |
| IU-Xray | Positive F1 | 607 | 338 | 85.71 | 86.02 | -0.31 [-5.00, +4.30] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.64 | -0.54 [-1.24, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 43.33 | -0.28 [-1.67, +1.11] |
| DDI | Acc | 656 | 656 | 64.33 | 61.74 | +2.59 [+0.00, +5.18] |
| DDI | BAcc | 656 | 656 | 64.71 | 64.85 | -0.14 [-3.08, +2.77] |
| DDI | Sensitivity | 656 | 656 | 65.50 | 71.35 | -5.85 [-10.84, -1.08] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 59.42 | +3.86 [-0.97, +8.71] |
| DDI-V-VI | BAcc | 207 | 207 | 58.65 | 59.04 | -0.39 [-6.76, +5.90] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 58.33 | -8.33 [-20.00, +2.44] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.27 | 77.67 | -1.40 [-2.50, -0.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.27 | 77.67 | -1.40 [-2.48, -0.36] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.47 | 70.20 | -5.73 [-7.44, -4.06] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 0.00 | 21.27 | -21.27 [-25.06, -17.72] |
| Derm7pt | BAcc | 395 | 395 | 0.00 | 9.56 | -9.56 [-11.84, -7.52] |
| Derm7pt | Macro F1 | 395 | 395 | 0.00 | 14.98 | -14.98 [-18.43, -11.73] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 9.90 | -9.90 [-15.84, -3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.91 | 61.95 | -5.04 [-7.90, -2.32] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.48 | 88.00 | +3.48 [+2.34, +4.66] |
| SkinCon | Positive F1 | 31008 | 644 | 59.75 | 62.00 | -2.25 [-2.92, -1.57] |
| SkinCon | Specificity | 31008 | 644 | 92.96 | 94.04 | -1.08 [-1.24, -0.92] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.74 | 64.91 | -2.18 [-2.85, -1.50] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.23 | 93.25 | -1.02 [-1.20, -0.84] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.98 | 28.04 | +1.94 [-1.10, +5.16] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.63 | 96.90 | -1.27 [-1.57, -0.99] |
| IU-Xray | Positive F1 | 607 | 338 | 86.87 | 87.23 | -0.37 [-5.13, +4.28] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.64 | -0.54 [-1.24, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 2.78 | 5.28 | -2.50 [-3.75, -1.39] |
| DDI | Acc | 656 | 656 | 60.67 | 58.54 | +2.13 [+0.00, +4.27] |
| DDI | BAcc | 656 | 656 | 62.80 | 62.49 | +0.31 [-2.09, +2.64] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 70.76 | -3.51 [-7.56, +0.00] |
| DDI-V-VI | Acc | 207 | 207 | 58.45 | 54.59 | +3.86 [+0.00, +8.21] |
| DDI-V-VI | BAcc | 207 | 207 | 54.05 | 54.44 | -0.39 [-5.83, +5.03] |
| DDI-V-VI | Sensitivity | 207 | 207 | 45.83 | 54.17 | -8.33 [-18.52, +1.72] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.27 | 75.63 | +0.63 [-0.37, +1.63] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.27 | 75.63 | +0.63 [-0.36, +1.62] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 65.60 | 67.20 | -1.60 [-3.20, +0.00] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 71.65 | 74.94 | -3.29 [-6.58, +0.00] |
| Derm7pt | BAcc | 395 | 395 | 51.39 | 57.20 | -5.80 [-12.94, +1.16] |
| Derm7pt | Macro F1 | 395 | 395 | 49.19 | 55.59 | -6.40 [-13.15, +0.01] |
| Derm7pt | Sensitivity | 395 | 395 | 52.48 | 60.40 | -7.92 [-14.85, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.99 | 61.98 | -8.99 [-12.11, -6.08] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.95 | 89.21 | +4.74 [+3.64, +5.90] |
| SkinCon | Positive F1 | 31008 | 644 | 61.83 | 62.85 | -1.02 [-1.63, -0.38] |
| SkinCon | Specificity | 31008 | 644 | 93.98 | 94.42 | -0.44 [-0.57, -0.30] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.56 | 65.59 | -1.03 [-1.67, -0.38] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.16 | 93.58 | -0.42 [-0.58, -0.26] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.16 | 28.28 | +1.88 [-0.83, +4.97] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.93 | 97.44 | -0.51 [-0.73, -0.30] |
| IU-Xray | Positive F1 | 607 | 338 | 85.71 | 86.02 | -0.31 [-5.00, +4.30] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.64 | -0.54 [-1.24, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 43.33 | -0.28 [-1.67, +1.11] |
| DDI | Acc | 656 | 656 | 64.33 | 61.74 | +2.59 [+0.00, +5.18] |
| DDI | BAcc | 656 | 656 | 64.71 | 64.85 | -0.14 [-3.08, +2.77] |
| DDI | Sensitivity | 656 | 656 | 65.50 | 71.35 | -5.85 [-10.84, -1.08] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 59.42 | +3.86 [-0.97, +8.71] |
| DDI-V-VI | BAcc | 207 | 207 | 58.65 | 59.04 | -0.39 [-6.76, +5.90] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 58.33 | -8.33 [-20.00, +2.44] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.27 | 77.67 | -1.40 [-2.50, -0.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.27 | 77.67 | -1.40 [-2.48, -0.36] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.47 | 70.20 | -5.73 [-7.44, -4.06] |

### q9_cfbind_g090_v2 minus q9_sonly_v1

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+ced798960c26679642a710b5ce314a184e38f697274de3d36237a403eb6a8564. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+1a27a80dc3d720279cf948be526b6467b398e5fd192330594c9b77d41188c8ab.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 71.39 | 76.71 | -5.32 [-8.61, -2.28] |
| Derm7pt | BAcc | 395 | 395 | 50.89 | 60.13 | -9.23 [-15.63, -3.31] |
| Derm7pt | Macro F1 | 395 | 395 | 49.74 | 60.70 | -10.95 [-16.90, -4.68] |
| Derm7pt | Sensitivity | 395 | 395 | 52.48 | 64.36 | -11.88 [-18.81, -5.94] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.99 | 58.99 | -6.01 [-8.61, -3.52] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.95 | 93.80 | +0.15 [-0.69, +1.00] |
| SkinCon | Positive F1 | 31008 | 644 | 61.83 | 64.00 | -2.17 [-2.95, -1.41] |
| SkinCon | Specificity | 31008 | 644 | 93.98 | 95.13 | -1.16 [-1.31, -1.00] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.56 | 66.71 | -2.15 [-2.90, -1.39] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.16 | 94.35 | -1.18 [-1.36, -1.01] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.16 | 27.59 | +2.58 [-1.23, +6.66] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.93 | 97.98 | -1.05 [-1.35, -0.76] |
| IU-Xray | Positive F1 | 607 | 338 | 85.71 | 86.02 | -0.31 [-5.00, +4.30] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.64 | -0.54 [-1.24, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 43.47 | -0.42 [-1.67, +0.83] |
| DDI | Acc | 656 | 656 | 64.33 | 60.52 | +3.81 [+1.37, +6.25] |
| DDI | BAcc | 656 | 656 | 64.71 | 63.64 | +1.06 [-1.50, +3.58] |
| DDI | Sensitivity | 656 | 656 | 65.50 | 70.18 | -4.68 [-8.97, -0.59] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 57.00 | +6.28 [+1.93, +10.63] |
| DDI-V-VI | BAcc | 207 | 207 | 58.65 | 57.47 | +1.18 [-3.82, +5.61] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 58.33 | -8.33 [-17.02, -1.89] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.27 | 78.60 | -2.33 [-3.33, -1.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.27 | 78.60 | -2.33 [-3.33, -1.33] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.47 | 71.93 | -7.47 [-9.10, -5.89] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 0.00 | 32.66 | -32.66 [-36.96, -28.35] |
| Derm7pt | BAcc | 395 | 395 | 0.00 | 15.66 | -15.66 [-18.57, -13.01] |
| Derm7pt | Macro F1 | 395 | 395 | 0.00 | 22.37 | -22.37 [-26.14, -18.42] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 20.79 | -20.79 [-28.71, -12.87] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.91 | 59.23 | -2.33 [-4.99, +0.23] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.48 | 92.88 | -1.40 [-2.35, -0.48] |
| SkinCon | Positive F1 | 31008 | 644 | 59.75 | 63.46 | -3.71 [-4.48, -2.93] |
| SkinCon | Specificity | 31008 | 644 | 92.96 | 94.79 | -1.82 [-2.01, -1.64] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.74 | 66.30 | -3.56 [-4.33, -2.80] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.23 | 94.06 | -1.84 [-2.04, -1.63] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.98 | 29.01 | +0.97 [-2.58, +4.75] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.63 | 97.41 | -1.78 [-2.15, -1.43] |
| IU-Xray | Positive F1 | 607 | 338 | 86.87 | 87.23 | -0.37 [-5.02, +4.21] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.64 | -0.54 [-1.25, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 2.78 | 3.33 | -0.56 [-1.25, +0.00] |
| DDI | Acc | 656 | 656 | 60.67 | 53.51 | +7.16 [+4.57, +9.76] |
| DDI | BAcc | 656 | 656 | 62.80 | 57.58 | +5.22 [+2.47, +8.03] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 66.08 | +1.17 [-3.43, +5.71] |
| DDI-V-VI | Acc | 207 | 207 | 58.45 | 46.86 | +11.59 [+5.80, +17.39] |
| DDI-V-VI | BAcc | 207 | 207 | 54.05 | 48.68 | +5.37 [-1.38, +12.35] |
| DDI-V-VI | Sensitivity | 207 | 207 | 45.83 | 52.08 | -6.25 [-18.52, +5.89] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.27 | 74.37 | +1.90 [+0.80, +3.00] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.27 | 74.37 | +1.90 [+0.80, +3.00] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 65.60 | 66.80 | -1.20 [-3.00, +0.58] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 71.65 | 76.71 | -5.06 [-8.35, -2.03] |
| Derm7pt | BAcc | 395 | 395 | 51.39 | 60.13 | -8.73 [-15.18, -2.72] |
| Derm7pt | Macro F1 | 395 | 395 | 49.19 | 60.70 | -11.51 [-17.57, -5.18] |
| Derm7pt | Sensitivity | 395 | 395 | 52.48 | 64.36 | -11.88 [-18.81, -5.94] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.99 | 58.99 | -6.01 [-8.61, -3.52] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.95 | 93.80 | +0.15 [-0.69, +1.00] |
| SkinCon | Positive F1 | 31008 | 644 | 61.83 | 64.00 | -2.17 [-2.95, -1.41] |
| SkinCon | Specificity | 31008 | 644 | 93.98 | 95.13 | -1.16 [-1.31, -1.00] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.56 | 66.71 | -2.15 [-2.90, -1.39] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.16 | 94.35 | -1.18 [-1.36, -1.01] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.16 | 27.59 | +2.58 [-1.23, +6.66] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.93 | 97.98 | -1.05 [-1.35, -0.76] |
| IU-Xray | Positive F1 | 607 | 338 | 85.71 | 86.02 | -0.31 [-5.00, +4.30] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.64 | -0.54 [-1.24, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 43.47 | -0.42 [-1.67, +0.83] |
| DDI | Acc | 656 | 656 | 64.33 | 60.52 | +3.81 [+1.37, +6.25] |
| DDI | BAcc | 656 | 656 | 64.71 | 63.64 | +1.06 [-1.50, +3.58] |
| DDI | Sensitivity | 656 | 656 | 65.50 | 70.18 | -4.68 [-8.97, -0.59] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 57.00 | +6.28 [+1.93, +10.63] |
| DDI-V-VI | BAcc | 207 | 207 | 58.65 | 57.47 | +1.18 [-3.82, +5.61] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 58.33 | -8.33 [-17.02, -1.89] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.27 | 78.60 | -2.33 [-3.33, -1.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.27 | 78.60 | -2.33 [-3.33, -1.33] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.47 | 71.93 | -7.47 [-9.10, -5.89] |

### q9_cfbind_g090_v2 minus q9_sonly_ont_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+ced798960c26679642a710b5ce314a184e38f697274de3d36237a403eb6a8564. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 71.39 | 75.95 | -4.56 [-8.10, -1.27] |
| Derm7pt | BAcc | 395 | 395 | 50.89 | 61.58 | -10.69 [-17.65, -4.15] |
| Derm7pt | Macro F1 | 395 | 395 | 49.74 | 58.61 | -8.87 [-15.57, -2.52] |
| Derm7pt | Sensitivity | 395 | 395 | 52.48 | 67.33 | -14.85 [-21.78, -7.92] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.99 | 58.00 | -5.02 [-7.55, -2.58] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.95 | 93.90 | +0.05 [-0.82, +0.91] |
| SkinCon | Positive F1 | 31008 | 644 | 61.83 | 64.52 | -2.69 [-3.49, -1.91] |
| SkinCon | Specificity | 31008 | 644 | 93.98 | 95.30 | -1.32 [-1.47, -1.16] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.56 | 67.13 | -2.57 [-3.36, -1.79] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.16 | 94.50 | -1.34 [-1.52, -1.16] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.16 | 28.57 | +1.59 [-2.27, +5.75] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.93 | 98.17 | -1.24 [-1.54, -0.95] |
| IU-Xray | Positive F1 | 607 | 338 | 85.71 | 86.02 | -0.31 [-5.00, +4.30] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.64 | -0.54 [-1.24, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 43.19 | -0.14 [-1.39, +1.11] |
| DDI | Acc | 656 | 656 | 64.33 | 58.99 | +5.34 [+2.59, +8.08] |
| DDI | BAcc | 656 | 656 | 64.71 | 64.13 | +0.58 [-2.38, +3.47] |
| DDI | Sensitivity | 656 | 656 | 65.50 | 74.85 | -9.36 [-14.45, -4.62] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 57.97 | +5.31 [+0.48, +10.63] |
| DDI-V-VI | BAcc | 207 | 207 | 58.65 | 61.01 | -2.36 [-8.52, +3.40] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 66.67 | -16.67 [-27.66, -6.82] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.27 | 78.87 | -2.60 [-3.67, -1.50] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.27 | 78.87 | -2.60 [-3.66, -1.55] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.47 | 74.53 | -10.07 [-11.79, -8.35] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 0.00 | 29.11 | -29.11 [-33.42, -24.81] |
| Derm7pt | BAcc | 395 | 395 | 0.00 | 15.02 | -15.02 [-17.93, -12.33] |
| Derm7pt | Macro F1 | 395 | 395 | 0.00 | 22.31 | -22.31 [-26.16, -18.35] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 26.73 | -26.73 [-35.64, -17.82] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.91 | 57.67 | -0.76 [-3.19, +1.65] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.48 | 92.98 | -1.50 [-2.45, -0.57] |
| SkinCon | Positive F1 | 31008 | 644 | 59.75 | 64.15 | -4.41 [-5.23, -3.58] |
| SkinCon | Specificity | 31008 | 644 | 92.96 | 94.99 | -2.03 [-2.22, -1.85] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.74 | 66.81 | -4.07 [-4.88, -3.25] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.23 | 94.23 | -2.00 [-2.21, -1.80] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.98 | 30.27 | -0.29 [-4.15, +3.72] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.63 | 97.76 | -2.13 [-2.52, -1.76] |
| IU-Xray | Positive F1 | 607 | 338 | 86.87 | 86.02 | +0.85 [-4.30, +6.04] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.64 | -0.54 [-1.24, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 2.78 | 3.47 | -0.69 [-1.53, +0.00] |
| DDI | Acc | 656 | 656 | 60.67 | 52.90 | +7.77 [+5.03, +10.52] |
| DDI | BAcc | 656 | 656 | 62.80 | 58.30 | +4.50 [+1.50, +7.55] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 69.59 | -2.34 [-7.43, +2.86] |
| DDI-V-VI | Acc | 207 | 207 | 58.45 | 46.86 | +11.59 [+5.31, +17.87] |
| DDI-V-VI | BAcc | 207 | 207 | 54.05 | 49.41 | +4.64 [-3.17, +12.24] |
| DDI-V-VI | Sensitivity | 207 | 207 | 45.83 | 54.17 | -8.33 [-22.50, +5.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.27 | 74.07 | +2.20 [+1.03, +3.37] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.27 | 74.07 | +2.20 [+1.03, +3.38] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 65.60 | 68.13 | -2.53 [-4.38, -0.71] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 71.65 | 75.95 | -4.30 [-7.85, -0.76] |
| Derm7pt | BAcc | 395 | 395 | 51.39 | 61.58 | -10.19 [-17.14, -3.54] |
| Derm7pt | Macro F1 | 395 | 395 | 49.19 | 58.61 | -9.42 [-16.24, -3.17] |
| Derm7pt | Sensitivity | 395 | 395 | 52.48 | 67.33 | -14.85 [-21.78, -7.92] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.99 | 58.00 | -5.02 [-7.55, -2.58] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.95 | 93.90 | +0.05 [-0.82, +0.91] |
| SkinCon | Positive F1 | 31008 | 644 | 61.83 | 64.52 | -2.69 [-3.49, -1.91] |
| SkinCon | Specificity | 31008 | 644 | 93.98 | 95.30 | -1.32 [-1.47, -1.16] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.56 | 67.13 | -2.57 [-3.36, -1.79] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.16 | 94.50 | -1.34 [-1.52, -1.16] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.16 | 28.57 | +1.59 [-2.27, +5.75] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.93 | 98.17 | -1.24 [-1.54, -0.95] |
| IU-Xray | Positive F1 | 607 | 338 | 85.71 | 86.02 | -0.31 [-5.00, +4.30] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.64 | -0.54 [-1.24, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 43.19 | -0.14 [-1.39, +1.11] |
| DDI | Acc | 656 | 656 | 64.33 | 58.99 | +5.34 [+2.59, +8.08] |
| DDI | BAcc | 656 | 656 | 64.71 | 64.13 | +0.58 [-2.38, +3.47] |
| DDI | Sensitivity | 656 | 656 | 65.50 | 74.85 | -9.36 [-14.45, -4.62] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 57.97 | +5.31 [+0.48, +10.63] |
| DDI-V-VI | BAcc | 207 | 207 | 58.65 | 61.01 | -2.36 [-8.52, +3.40] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 66.67 | -16.67 [-27.66, -6.82] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.27 | 78.87 | -2.60 [-3.67, -1.50] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.27 | 78.87 | -2.60 [-3.66, -1.55] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.47 | 74.53 | -10.07 [-11.79, -8.35] |

### q9_cfbind_g090_v2 minus q9_cfbind_g015_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+ced798960c26679642a710b5ce314a184e38f697274de3d36237a403eb6a8564. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+41a0a7f7cee98cf8e991191b6bcc1cf98f9c54bd56bcbe558d5b7bd8c663f37f.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 71.39 | 75.44 | -4.05 [-7.34, -0.76] |
| Derm7pt | BAcc | 395 | 395 | 50.89 | 59.03 | -8.14 [-15.11, -1.47] |
| Derm7pt | Macro F1 | 395 | 395 | 49.74 | 57.19 | -7.44 [-14.12, -1.27] |
| Derm7pt | Sensitivity | 395 | 395 | 52.48 | 64.36 | -11.88 [-18.81, -5.94] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.99 | 58.33 | -5.34 [-7.75, -3.13] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.95 | 92.69 | +1.26 [+0.48, +2.07] |
| SkinCon | Positive F1 | 31008 | 644 | 61.83 | 63.27 | -1.44 [-1.95, -0.94] |
| SkinCon | Specificity | 31008 | 644 | 93.98 | 94.57 | -0.59 [-0.70, -0.48] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.56 | 66.09 | -1.53 [-2.06, -1.01] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.16 | 93.81 | -0.65 [-0.78, -0.52] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.16 | 29.35 | +0.81 [-1.30, +3.35] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.93 | 97.30 | -0.37 [-0.56, -0.18] |
| IU-Xray | Positive F1 | 607 | 338 | 85.71 | 88.42 | -2.71 [-6.44, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.64 | -0.54 [-1.24, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 44.17 | -1.11 [-2.36, +0.00] |
| DDI | Acc | 656 | 656 | 64.33 | 64.48 | -0.15 [-1.98, +1.83] |
| DDI | BAcc | 656 | 656 | 64.71 | 65.38 | -0.67 [-2.72, +1.34] |
| DDI | Sensitivity | 656 | 656 | 65.50 | 67.25 | -1.75 [-5.33, +1.67] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 62.32 | +0.97 [-2.42, +4.35] |
| DDI-V-VI | BAcc | 207 | 207 | 58.65 | 59.47 | -0.83 [-5.44, +3.56] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 54.17 | -4.17 [-12.77, +3.85] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.27 | 77.73 | -1.47 [-2.37, -0.57] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.27 | 77.73 | -1.47 [-2.36, -0.57] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.47 | 69.13 | -4.67 [-6.10, -3.25] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 0.00 | 35.70 | -35.70 [-39.49, -31.89] |
| Derm7pt | BAcc | 395 | 395 | 0.00 | 15.04 | -15.04 [-17.61, -12.72] |
| Derm7pt | Macro F1 | 395 | 395 | 0.00 | 19.49 | -19.49 [-22.93, -16.14] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 4.95 | -4.95 [-9.90, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.91 | 60.73 | -3.82 [-6.23, -1.58] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.48 | 90.66 | +0.82 [-0.10, +1.75] |
| SkinCon | Positive F1 | 31008 | 644 | 59.75 | 61.49 | -1.74 [-2.23, -1.26] |
| SkinCon | Specificity | 31008 | 644 | 92.96 | 93.72 | -0.76 [-0.89, -0.64] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.74 | 64.50 | -1.76 [-2.26, -1.26] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.23 | 93.01 | -0.79 [-0.93, -0.65] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.98 | 29.71 | +0.27 [-2.13, +2.81] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.63 | 96.28 | -0.65 [-0.89, -0.43] |
| IU-Xray | Positive F1 | 607 | 338 | 86.87 | 87.50 | -0.63 [-4.18, +2.63] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.46 | -0.36 [-0.90, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 2.78 | 3.06 | -0.28 [-0.83, +0.28] |
| DDI | Acc | 656 | 656 | 60.67 | 57.32 | +3.35 [+0.91, +5.79] |
| DDI | BAcc | 656 | 656 | 62.80 | 60.72 | +2.08 [-0.43, +4.58] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 67.84 | -0.58 [-4.71, +3.55] |
| DDI-V-VI | Acc | 207 | 207 | 58.45 | 50.72 | +7.73 [+2.90, +12.56] |
| DDI-V-VI | BAcc | 207 | 207 | 54.05 | 51.20 | +2.85 [-3.45, +8.79] |
| DDI-V-VI | Sensitivity | 207 | 207 | 45.83 | 52.08 | -6.25 [-17.50, +4.26] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.27 | 75.37 | +0.90 [-0.03, +1.87] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.27 | 75.37 | +0.90 [-0.04, +1.85] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 65.60 | 66.40 | -0.80 [-2.33, +0.73] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 71.65 | 75.44 | -3.80 [-7.09, -0.51] |
| Derm7pt | BAcc | 395 | 395 | 51.39 | 59.03 | -7.64 [-14.67, -0.90] |
| Derm7pt | Macro F1 | 395 | 395 | 49.19 | 57.19 | -8.00 [-14.63, -1.95] |
| Derm7pt | Sensitivity | 395 | 395 | 52.48 | 64.36 | -11.88 [-18.81, -5.94] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.99 | 58.33 | -5.34 [-7.75, -3.13] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.95 | 92.69 | +1.26 [+0.48, +2.07] |
| SkinCon | Positive F1 | 31008 | 644 | 61.83 | 63.27 | -1.44 [-1.95, -0.94] |
| SkinCon | Specificity | 31008 | 644 | 93.98 | 94.57 | -0.59 [-0.70, -0.48] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.56 | 66.09 | -1.53 [-2.06, -1.01] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.16 | 93.81 | -0.65 [-0.78, -0.52] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.16 | 29.35 | +0.81 [-1.30, +3.35] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.93 | 97.30 | -0.37 [-0.56, -0.18] |
| IU-Xray | Positive F1 | 607 | 338 | 85.71 | 88.42 | -2.71 [-6.44, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.64 | -0.54 [-1.24, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 44.17 | -1.11 [-2.36, +0.00] |
| DDI | Acc | 656 | 656 | 64.33 | 64.48 | -0.15 [-1.98, +1.83] |
| DDI | BAcc | 656 | 656 | 64.71 | 65.38 | -0.67 [-2.72, +1.34] |
| DDI | Sensitivity | 656 | 656 | 65.50 | 67.25 | -1.75 [-5.33, +1.67] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 62.32 | +0.97 [-2.42, +4.35] |
| DDI-V-VI | BAcc | 207 | 207 | 58.65 | 59.47 | -0.83 [-5.44, +3.56] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 54.17 | -4.17 [-12.77, +3.85] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.27 | 77.73 | -1.47 [-2.37, -0.57] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.27 | 77.73 | -1.47 [-2.36, -0.57] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.47 | 69.13 | -4.67 [-6.10, -3.25] |

## mg4_cfbind_g002_v2 step=3 elapsed=0.050h · 2026-12-22T04:48:01Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.04%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,594 tokens. Mean update time was 20.16 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 67fa33e8caba38105e1e48bc770e02b5ea519f961a8bfdd3e997be6a256799d7. Snapshot 6fbf0e30545e5ff4261c4b94cf463b565b4b0dc4d985430c9686044b4401fd0d across 17 files. Audit 80a18b491480aa61caef2d98552636a9cd87d080c8b60b47d52423798a0f0ade. Signed rank receipts 83a21fd791c06ad36cb0b91d8d01652ffea9b9f911725a3b80f31978e96c43f0.

The independent receipt calculation verified 1,292 directed observations, 2 duplicate penalties, 66 attenuated responses and 323 cited and placebo comparisons. Positive unscaled contrasts occurred on 256 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.245088, mean placebo minus cited log probability 0.512296, active fraction 0.767802, and mean squared placebo drift 0.046924. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g002_v2 step=100 elapsed=0.527h · 2026-12-22T05:16:40Z

Verified 100 optimizer updates and 25,600 sampled responses. Mean training accuracy was 75.32%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,567,476 tokens. Mean update time was 17.74 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b7d251005389dc242f768f8f550fa576f6fa0d9f3c5b0a85dd77b22a07126551. Adapter 710cdca647a8ea549a7da6054d57e93830388a267cb66d973e0794ff64405b0e. Snapshot bb6d3dd8946196a9f13a219ecccdcc5548ba18cf653faf45b979a3213ddba0c3 across 17 files. Audit 2481fb09b1ea19f1cc0c590c97dfce2e445641314e1d69763dbf3a406a77492e. Signed rank receipts 54d3d8a0f0f179e3faef37d265126519e6150079a3ee314bec651173c06e4b9f.

The independent receipt calculation verified 43,412 directed observations, 25 duplicate penalties, 2,068 attenuated responses and 10,456 cited and placebo comparisons. Positive unscaled contrasts occurred on 7,828 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.245179, mean placebo minus cited log probability 1.012268, active fraction 0.739410, and mean squared placebo drift 0.191856. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g002_v2 step=198 elapsed=1.005h · 2026-12-22T05:45:22Z

Verified 198 optimizer updates and 50,688 sampled responses. Mean training accuracy was 76.33%, with 2 invalid traces and 0 at the token limit. The ranks generated 3,125,999 tokens. Mean update time was 17.63 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 97d917f2cef94d8f43cbb0949d4fe7144bd23923f8857d348748be267787313b. Adapter fdd848f042b093a2d642fb9b6ed36029c4e0aa76cd8aa4407af88bca3bd633e7. Snapshot ae2aa4a89ff028a3850d0be075fa4d8e740bae5e26ff8fbd413c5e48ebe86468 across 17 files. Audit 7cc90fbb687415aa6d5a8d9f24a9607cfb693631e3ad30648aae63ffe92ad28b. Signed rank receipts 7b417a2c861dd55b554aa02f628af10288f82fb4654a7b6fd1f21e7aacae1d3c.

The independent receipt calculation verified 86,488 directed observations, 64 duplicate penalties, 3,074 attenuated responses and 21,234 cited and placebo comparisons. Positive unscaled contrasts occurred on 15,149 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.249482, mean placebo minus cited log probability 1.479149, active fraction 0.744386, and mean squared placebo drift 0.217103. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g002_v2 step=200 elapsed=1.015h · 2026-12-22T05:46:05Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.39%, with 2 invalid traces and 0 at the token limit. The ranks generated 3,157,892 tokens. Mean update time was 17.63 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter d62ef0c7f4079690055ff9ed9ef0c98ca1bc9bd609005e65c57194e4b1ab5504. Snapshot 0b26767f3474c85c302272a465153a7a4fd11e15f20936eb11567f3a0ede3585 across 17 files. Audit b6f220db063d53707b14e62e332e321d7c1c49fb7209fb0c4e9b9d41e46b3d42. Signed rank receipts 5795ca87b9df0c928acb3bb2969b9da220575a02bff4a73e34980f4207e86bae.

The independent receipt calculation verified 87,354 directed observations, 64 duplicate penalties, 3,084 attenuated responses and 21,462 cited and placebo comparisons. Positive unscaled contrasts occurred on 15,284 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.249153, mean placebo minus cited log probability 1.493978, active fraction 0.743706, and mean squared placebo drift 0.227633. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g002_v2 step=298 elapsed=1.493h · 2026-12-22T06:14:37Z

Verified 298 optimizer updates and 76,288 sampled responses. Mean training accuracy was 77.14%, with 3 invalid traces and 0 at the token limit. The ranks generated 4,752,133 tokens. Mean update time was 17.59 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order f73581f1a72b37ce1470f30804a41266a72e9b26ceadade10996aceea4dcc918. Adapter d377affa0327510d4ff34b03369626545cd018b6df201645725354ad0bf3fd60. Snapshot 8e79ad80de9b8dad7b80967f117bfadd44e4f5c98894a09e1c2dbee384a658b4 across 17 files. Audit 0f83c7af330b4b463397e2fcbadca9009568affbdb1f80db4d4146305bffb7b4. Signed rank receipts f5ed71dcc82f9d3b8f71007d84f5fc7681cd92ace2cd8e960ac94b7de0505e75.

The independent receipt calculation verified 131,973 directed observations, 79 duplicate penalties, 3,771 attenuated responses and 32,463 cited and placebo comparisons. Positive unscaled contrasts occurred on 21,547 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.262900, mean placebo minus cited log probability 1.910069, active fraction 0.732900, and mean squared placebo drift 0.565869. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g002_v2 step=397 elapsed=1.970h · 2026-12-22T06:43:18Z

Verified 397 optimizer updates and 101,632 sampled responses. Mean training accuracy was 77.71%, with 3 invalid traces and 0 at the token limit. The ranks generated 6,339,403 tokens. Mean update time was 17.52 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 33cf61c9203a7bb9e0039dc7e7f5f7f243e74b4af680a06477a12ccc5739c912. Adapter d3f27947f8d5769727dc72f13d8bcd41d21c5b386aa114733dfc16394f5eeecb. Snapshot b09e0c19eb1af2b0eb42e6c10417a076d2a0eb8dd2128c6738db978ef6a0d46d across 17 files. Audit 943cc8addbd6ca87900c0a49f7527a502e8f2daf3f742aea9da7ec5d18236da2. Signed rank receipts 6b5864dc1492d8af14804140f21481701531351c098cbb4af715cb8509347a30.

The independent receipt calculation verified 175,659 directed observations, 88 duplicate penalties, 4,357 attenuated responses and 43,626 cited and placebo comparisons. Positive unscaled contrasts occurred on 26,343 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.285287, mean placebo minus cited log probability 3.071935, active fraction 0.712941, and mean squared placebo drift 2.539819. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g002_v2 step=400 elapsed=1.986h · 2026-12-22T06:44:11Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.76%, with 3 invalid traces and 0 at the token limit. The ranks generated 6,387,527 tokens. Mean update time was 17.52 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter d9081434cf4b5c905fece60a2d4fdbdf8652dfa3db3615c9983db33f4a3e7aa8. Snapshot 5f2643b7405c6ad106f118e5bfbcdba45ec73b8b75ee70e02beac0b54c7841ff across 17 files. Audit 47af65ac3afefa573b0b17903d7425bf91fa0a32b8b8849121e73a41e867dc58. Signed rank receipts 786ddcd945a650b7731d399acdae85c721149e69a4e2fa54685c6f85799b7511.

The independent receipt calculation verified 176,966 directed observations, 89 duplicate penalties, 4,379 attenuated responses and 43,983 cited and placebo comparisons. Positive unscaled contrasts occurred on 26,517 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.285922, mean placebo minus cited log probability 3.116920, active fraction 0.711797, and mean squared placebo drift 2.593809. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g002_v2 step=499 elapsed=2.458h · 2026-12-22T07:12:36Z

Verified 499 optimizer updates and 127,744 sampled responses. Mean training accuracy was 78.07%, with 4 invalid traces and 0 at the token limit. The ranks generated 7,972,804 tokens. Mean update time was 17.45 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order d268a4017c139a33a684b6031249d39dedb4d52c2bccfdba4be23ca3b4c42a65. Adapter 030ee37ba7a9cd15f6be2e94b110e1f4a51a50e20b1ccb74817ccc5ce96438dd. Snapshot e39e791435bddf362fc26d2545046788a5388177588fd8701b117cc1ba7098bf across 17 files. Audit a303c83bd9873a9f552bd34a076132aeb4d330392f6c59d7410f9b277f20f51f. Signed rank receipts 2ec3f8817268afa028b2334b3cfd9e673631a99ebddfea63e24c1d43a05c24c9.

The independent receipt calculation verified 220,182 directed observations, 104 duplicate penalties, 4,792 attenuated responses and 55,127 cited and placebo comparisons. Positive unscaled contrasts occurred on 30,694 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.298757, mean placebo minus cited log probability 4.104463, active fraction 0.702178, and mean squared placebo drift 4.073882. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g002_v2 step=598 elapsed=2.935h · 2026-12-22T07:41:14Z

Verified 598 optimizer updates and 153,088 sampled responses. Mean training accuracy was 78.55%, with 4 invalid traces and 0 at the token limit. The ranks generated 9,554,650 tokens. Mean update time was 17.43 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b75798aff49dda6eb396fa1a0e3c8a2408332e00c8a0cd203d2f74a39d045636. Adapter 8bd00a31893c7e0d45ceedc89990cdf5a0d3ba3ea92a3005bb9a0c46a232b05c. Snapshot 8e3e08733c09f9973a969fcd2c0f8775e1e3e6c516c59f5b3291a6d10e60fd10 across 17 files. Audit 9e44f9642e5fd2aa2801564f8c00adbc7d5cb77f6d694549936ca61dc0b46a16. Signed rank receipts 77f7278ccfb5dac28ab9e608ed6a51430cdab884ea777953527f4adfe64e66d4.

The independent receipt calculation verified 263,077 directed observations, 109 duplicate penalties, 5,112 attenuated responses and 66,567 cited and placebo comparisons. Positive unscaled contrasts occurred on 34,765 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.306024, mean placebo minus cited log probability 4.868017, active fraction 0.698705, and mean squared placebo drift 5.113117. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g002_v2 step=600 elapsed=2.945h · 2026-12-22T07:42:00Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.56%, with 4 invalid traces and 0 at the token limit. The ranks generated 9,586,019 tokens. Mean update time was 17.42 seconds. Highest policy allocation was 32.65 GiB. Status COMPLETED.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 2f7c1d368565618513969daf2471229f64e97ad328e2e9558fd9e5043f07e7ec. Snapshot 281e1fa1f9fef6ba3c30c9776d8ba7cb5a9c0868a6fec266ab6d2289d7c68130 across 13 files. Audit 0e64174eab1ca5132c50d6282e459092224d21d9d2934a3637c78fb67d990974. Signed rank receipts 4d1009b05b127741e673fa42d1b393e0bffecbf847b2f9bd82a2c5a62e3d0be8.

The independent receipt calculation verified 263,929 directed observations, 109 duplicate penalties, 5,120 attenuated responses and 66,797 cited and placebo comparisons. Positive unscaled contrasts occurred on 34,823 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.306166, mean placebo minus cited log probability 4.874648, active fraction 0.698800, and mean squared placebo drift 5.134088. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## Start mg4_cfbind_g002_v2 clinical evaluation · 2026-12-22T07:42:20Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_mg4_cfbind_g002_v2. Adapter SHA-256 is 2f7c1d368565618513969daf2471229f64e97ad328e2e9558fd9e5043f07e7ec.

## Verify first answers for mg4_cfbind_g002_v2 · 2026-12-22T07:56:11Z

MedGemma-4B with CausalDDx-Bounded-002-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 431 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 3 | 9.87 | 19.50 | 3.61 | 0.00 | — | — |
| Derm7pt | structured | 395 | 0 | 68.10 | 55.69 | 53.65 | 49.50 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 68.10 | 55.69 | 53.65 | 49.50 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 80.14 | — | 42.21 | — | 93.47 | 50.94 |
| Derm7pt checklist | structured | 2765 | 0 | 80.22 | — | 47.03 | — | 90.22 | 56.41 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 80.22 | — | 47.03 | — | 90.22 | 56.41 |
| SkinCon | raw | 31008 | 5 | 92.66 | — | 28.37 | — | 93.37 | 59.20 |
| SkinCon | structured | 31008 | 0 | 90.07 | — | 24.81 | — | 90.50 | 52.21 |
| SkinCon | structured-closed-retry | 31008 | 0 | 90.07 | — | 24.81 | — | 90.50 | 52.21 |
| IU-Xray | raw | 607 | 0 | 97.69 | — | 55.52 | — | 99.28 | 85.42 |
| IU-Xray | structured | 607 | 0 | 97.69 | — | 55.52 | — | 99.28 | 85.42 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.69 | — | 55.52 | — | 99.28 | 85.42 |
| MedThinkVQA | raw | 720 | 364 | 20.56 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 43.33 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 43.33 | — | — | — | — | — |
| DDI | raw | 656 | 23 | 74.39 | 54.10 | 52.98 | 11.70 | — | — |
| DDI V–VI | raw | 207 | 8 | 76.33 | 54.78 | 55.31 | 14.58 | — | — |
| DDI | structured | 656 | 0 | 65.85 | 64.60 | 61.53 | 61.99 | — | — |
| DDI V–VI | structured | 207 | 0 | 65.22 | 56.27 | 55.43 | 39.58 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 65.85 | 64.60 | 61.53 | 61.99 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 65.22 | 56.27 | 55.43 | 39.58 | — | — |
| Fitzpatrick17k | raw | 3000 | 36 | 55.03 | 55.03 | 46.38 | 14.33 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 76.87 | 76.87 | 76.73 | 69.20 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 76.87 | 76.87 | 76.73 | 69.20 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter 2f7c1d368565618513969daf2471229f64e97ad328e2e9558fd9e5043f07e7ec. Prediction set 42f2247eb21ac650b728798cd6ef0e22346dfd672756706d741f83067c260397. Clinical replay 25e266bb8f89592f7453cbb3ffe296ef770dfb7be9d6d701dcdf7c2ab718edcd.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 722e3f4acb5665c0a155f0edfd11bae5c838c9b4848a4932012fb1d4c4d29136 | 8b50b9e7cb0c6b58370c4173da22cca361559c06b8f939e8d71a467f3fecc7ef | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | b33b246ec91d85d04ad89177d5bddbf42c7a4f74a0fe388c8343b47287d9e1cc | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | dbe419f5a02305eb9869c8df31f5400c23b84d6073015138b6035357e4963cb6 | 5dcff870dd361fc33c8ffab10cbd1bb3585ffdf1fb98814c5e3c71541670b121 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 954a8ea3152d0459f50ff1459732e7238ed3042d6cdc6239acc54fa106f3c7d7 | 533b378f84de1aaa0042e26837ee04bd341ddfe112ce9b0dc3c87cb309957d02 | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | e8b93c523676559635c3ca26fdf3625c2e6a3e49db5fc8138476ff86309f67e1 | 23322b1563f623eb648a1f0288b51cfa3add784cdf76b7605dfec7b4798a9f16 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 4ceee5e2c04240430e67f0c84592a8c61e48e8ce692760bda5ac52ebc9f9407d | 75152bdc3713deb0e700998648627b56c201eb6354eb41daba30686d6d39871a | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | bdff1e17b1d8365f22c770a3242ff746f84d3abac447de098a82c8d01ffff0b5 | fbbff3f7df62dd698b8c72f1a5e888c526b8d914acb82d6696df6acadca319b0 | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Pair clinical outcomes for mg4_cfbind_g002_v2 · 2026-12-22T07:57:08Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 db04b850f55a8c4470388064ea82e922c9897646f42a72a69d99679d2e722e8f.

### mg4_cfbind_g002_v2 minus mg4_outcome_acl_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+2f7c1d368565618513969daf2471229f64e97ad328e2e9558fd9e5043f07e7ec. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.10 | 69.62 | -1.52 [-4.56, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 55.69 | 55.62 | +0.07 [-6.44, +6.31] |
| Derm7pt | Macro F1 | 395 | 395 | 53.65 | 54.40 | -0.75 [-6.39, +4.60] |
| Derm7pt | Sensitivity | 395 | 395 | 49.50 | 52.48 | -2.97 [-8.91, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.41 | 54.26 | +2.15 [+0.60, +3.80] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.22 | 91.19 | -0.97 [-1.62, -0.34] |
| SkinCon | Positive F1 | 31008 | 644 | 52.21 | 59.97 | -7.76 [-8.49, -7.05] |
| SkinCon | Specificity | 31008 | 644 | 90.50 | 93.55 | -3.05 [-3.29, -2.82] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 61.33 | 62.92 | -1.59 [-2.09, -1.09] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.01 | 92.70 | -0.69 [-0.84, -0.55] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 11.53 | 25.85 | -14.32 [-17.91, -10.83] |
| SkinCon_unseen | Specificity | 6460 | 644 | 85.06 | 96.64 | -11.58 [-12.47, -10.70] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.33 | +2.08 [+0.00, +5.76] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 44.31 | -0.97 [-2.78, +0.83] |
| DDI | Acc | 656 | 656 | 65.85 | 66.16 | -0.30 [-3.35, +2.74] |
| DDI | BAcc | 656 | 656 | 64.60 | 61.97 | +2.63 [-0.87, +6.19] |
| DDI | Sensitivity | 656 | 656 | 61.99 | 53.22 | +8.77 [+2.67, +15.19] |
| DDI-V-VI | Acc | 207 | 207 | 65.22 | 64.25 | +0.97 [-4.35, +6.28] |
| DDI-V-VI | BAcc | 207 | 207 | 56.27 | 54.91 | +1.36 [-5.49, +8.29] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 37.50 | +2.08 [-10.53, +14.71] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.87 | 76.77 | +0.10 [-1.03, +1.23] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.87 | 76.77 | +0.10 [-1.03, +1.24] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 69.20 | 66.47 | +2.73 [+0.92, +4.58] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 9.87 | 0.76 | +9.11 [+8.10, +9.87] |
| Derm7pt | BAcc | 395 | 395 | 19.50 | 1.65 | +17.85 [+14.80, +19.80] |
| Derm7pt | Macro F1 | 395 | 395 | 3.61 | 2.88 | +0.73 [-3.47, +3.61] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 1.98 | -1.98 [-4.95, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 50.94 | 56.15 | -5.21 [-7.53, -3.00] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.47 | 88.82 | +4.65 [+3.69, +5.68] |
| SkinCon | Positive F1 | 31008 | 644 | 59.20 | 58.12 | +1.08 [+0.55, +1.62] |
| SkinCon | Specificity | 31008 | 644 | 93.37 | 92.71 | +0.66 [+0.53, +0.80] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.09 | 60.76 | +1.33 [+0.79, +1.86] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.50 | 91.67 | +0.84 [+0.69, +0.99] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.49 | 27.13 | -0.64 [-3.17, +1.73] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.50 | 96.47 | +0.03 [-0.19, +0.25] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 85.71 | -0.30 [-3.54, +2.46] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.56] |
| MedThinkVQA | Acc | 720 | 720 | 20.56 | 18.89 | +1.67 [-0.28, +3.61] |
| DDI | Acc | 656 | 656 | 74.39 | 57.77 | +16.62 [+13.11, +20.27] |
| DDI | BAcc | 656 | 656 | 54.10 | 45.32 | +8.78 [+5.25, +12.35] |
| DDI | Sensitivity | 656 | 656 | 11.70 | 19.30 | -7.60 [-13.61, -1.86] |
| DDI-V-VI | Acc | 207 | 207 | 76.33 | 54.11 | +22.22 [+15.46, +28.99] |
| DDI-V-VI | BAcc | 207 | 207 | 54.78 | 43.22 | +11.56 [+5.41, +17.56] |
| DDI-V-VI | Sensitivity | 207 | 207 | 14.58 | 22.92 | -8.33 [-18.60, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 55.03 | 54.73 | +0.30 [-1.37, +1.93] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 55.03 | 54.73 | +0.30 [-1.21, +1.83] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 14.33 | 29.93 | -15.60 [-17.90, -13.33] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.10 | 69.62 | -1.52 [-4.56, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 55.69 | 55.62 | +0.07 [-6.44, +6.31] |
| Derm7pt | Macro F1 | 395 | 395 | 53.65 | 54.40 | -0.75 [-6.39, +4.60] |
| Derm7pt | Sensitivity | 395 | 395 | 49.50 | 52.48 | -2.97 [-8.91, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.41 | 54.26 | +2.15 [+0.60, +3.80] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.22 | 91.19 | -0.97 [-1.62, -0.34] |
| SkinCon | Positive F1 | 31008 | 644 | 52.21 | 59.97 | -7.76 [-8.49, -7.05] |
| SkinCon | Specificity | 31008 | 644 | 90.50 | 93.55 | -3.05 [-3.29, -2.82] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 61.33 | 62.92 | -1.59 [-2.09, -1.09] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.01 | 92.70 | -0.69 [-0.84, -0.55] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 11.53 | 25.85 | -14.32 [-17.91, -10.83] |
| SkinCon_unseen | Specificity | 6460 | 644 | 85.06 | 96.64 | -11.58 [-12.47, -10.70] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.33 | +2.08 [+0.00, +5.76] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 44.31 | -0.97 [-2.78, +0.83] |
| DDI | Acc | 656 | 656 | 65.85 | 66.16 | -0.30 [-3.35, +2.74] |
| DDI | BAcc | 656 | 656 | 64.60 | 61.97 | +2.63 [-0.87, +6.19] |
| DDI | Sensitivity | 656 | 656 | 61.99 | 53.22 | +8.77 [+2.67, +15.19] |
| DDI-V-VI | Acc | 207 | 207 | 65.22 | 64.25 | +0.97 [-4.35, +6.28] |
| DDI-V-VI | BAcc | 207 | 207 | 56.27 | 54.91 | +1.36 [-5.49, +8.29] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 37.50 | +2.08 [-10.53, +14.71] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.87 | 76.77 | +0.10 [-1.03, +1.23] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.87 | 76.77 | +0.10 [-1.03, +1.24] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 69.20 | 66.47 | +2.73 [+0.92, +4.58] |

### mg4_cfbind_g002_v2 minus mg4_sonly_v1

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+2f7c1d368565618513969daf2471229f64e97ad328e2e9558fd9e5043f07e7ec. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.10 | 69.87 | -1.77 [-4.05, +0.51] |
| Derm7pt | BAcc | 395 | 395 | 55.69 | 57.14 | -1.44 [-6.45, +3.23] |
| Derm7pt | Macro F1 | 395 | 395 | 53.65 | 56.02 | -2.37 [-6.89, +1.75] |
| Derm7pt | Sensitivity | 395 | 395 | 49.50 | 50.50 | -0.99 [-4.95, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.41 | 47.74 | +8.67 [+5.80, +11.76] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.22 | 94.63 | -4.40 [-5.44, -3.45] |
| SkinCon | Positive F1 | 31008 | 644 | 52.21 | 57.38 | -5.17 [-5.79, -4.56] |
| SkinCon | Specificity | 31008 | 644 | 90.50 | 92.91 | -2.41 [-2.60, -2.23] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 61.33 | 64.06 | -2.73 [-3.29, -2.16] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.01 | 93.37 | -1.37 [-1.53, -1.22] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 11.53 | 15.56 | -4.04 [-5.59, -2.45] |
| SkinCon_unseen | Specificity | 6460 | 644 | 85.06 | 91.25 | -6.19 [-6.81, -5.58] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.87 | +1.55 [-1.92, +5.98] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 44.17 | -0.83 [-2.08, +0.28] |
| DDI | Acc | 656 | 656 | 65.85 | 64.18 | +1.68 [-0.30, +3.81] |
| DDI | BAcc | 656 | 656 | 64.60 | 63.09 | +1.51 [-1.15, +4.15] |
| DDI | Sensitivity | 656 | 656 | 61.99 | 60.82 | +1.17 [-3.74, +5.88] |
| DDI-V-VI | Acc | 207 | 207 | 65.22 | 65.22 | +0.00 [-3.38, +3.38] |
| DDI-V-VI | BAcc | 207 | 207 | 56.27 | 58.45 | -2.18 [-7.28, +2.59] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 45.83 | -6.25 [-15.91, +2.22] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.87 | 78.07 | -1.20 [-1.97, -0.47] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.87 | 78.07 | -1.20 [-1.96, -0.47] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 69.20 | 70.60 | -1.40 [-2.54, -0.27] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 9.87 | 0.51 | +9.37 [+8.35, +10.13] |
| Derm7pt | BAcc | 395 | 395 | 19.50 | 0.40 | +19.10 [+17.81, +20.00] |
| Derm7pt | Macro F1 | 395 | 395 | 3.61 | 0.78 | +2.83 [+1.71, +3.70] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 1.98 | -1.98 [-4.95, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 50.94 | 50.75 | +0.18 [-1.92, +2.24] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.47 | 93.13 | +0.34 [-0.43, +1.10] |
| SkinCon | Positive F1 | 31008 | 644 | 59.20 | 59.23 | -0.03 [-0.45, +0.40] |
| SkinCon | Specificity | 31008 | 644 | 93.37 | 93.36 | +0.01 [-0.09, +0.12] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.09 | 62.16 | -0.07 [-0.48, +0.35] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.50 | 92.49 | +0.01 [-0.11, +0.13] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.49 | 26.05 | +0.44 [-1.35, +2.32] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.50 | 96.48 | +0.02 [-0.19, +0.22] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 85.11 | +0.31 [-2.58, +3.71] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 20.56 | 17.50 | +3.06 [+1.11, +5.14] |
| DDI | Acc | 656 | 656 | 74.39 | 59.60 | +14.79 [+11.59, +17.99] |
| DDI | BAcc | 656 | 656 | 54.10 | 44.66 | +9.43 [+6.05, +12.73] |
| DDI | Sensitivity | 656 | 656 | 11.70 | 13.45 | -1.75 [-7.27, +3.73] |
| DDI-V-VI | Acc | 207 | 207 | 76.33 | 52.66 | +23.67 [+17.39, +29.95] |
| DDI-V-VI | BAcc | 207 | 207 | 54.78 | 39.37 | +15.41 [+9.13, +21.61] |
| DDI-V-VI | Sensitivity | 207 | 207 | 14.58 | 14.58 | +0.00 [-10.42, +10.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 55.03 | 52.23 | +2.80 [+1.27, +4.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 55.03 | 52.23 | +2.80 [+1.35, +4.25] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 14.33 | 25.13 | -10.80 [-12.95, -8.65] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.10 | 69.87 | -1.77 [-4.05, +0.51] |
| Derm7pt | BAcc | 395 | 395 | 55.69 | 57.14 | -1.44 [-6.45, +3.23] |
| Derm7pt | Macro F1 | 395 | 395 | 53.65 | 55.87 | -2.23 [-6.78, +1.93] |
| Derm7pt | Sensitivity | 395 | 395 | 49.50 | 50.50 | -0.99 [-4.95, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.41 | 47.74 | +8.67 [+5.80, +11.76] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.22 | 94.63 | -4.40 [-5.44, -3.45] |
| SkinCon | Positive F1 | 31008 | 644 | 52.21 | 57.38 | -5.17 [-5.79, -4.56] |
| SkinCon | Specificity | 31008 | 644 | 90.50 | 92.91 | -2.41 [-2.60, -2.23] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 61.33 | 64.06 | -2.73 [-3.29, -2.16] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.01 | 93.37 | -1.37 [-1.53, -1.22] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 11.53 | 15.56 | -4.04 [-5.59, -2.45] |
| SkinCon_unseen | Specificity | 6460 | 644 | 85.06 | 91.25 | -6.19 [-6.81, -5.58] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.87 | +1.55 [-1.92, +5.98] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 44.17 | -0.83 [-2.08, +0.28] |
| DDI | Acc | 656 | 656 | 65.85 | 64.18 | +1.68 [-0.30, +3.81] |
| DDI | BAcc | 656 | 656 | 64.60 | 63.09 | +1.51 [-1.15, +4.15] |
| DDI | Sensitivity | 656 | 656 | 61.99 | 60.82 | +1.17 [-3.74, +5.88] |
| DDI-V-VI | Acc | 207 | 207 | 65.22 | 65.22 | +0.00 [-3.38, +3.38] |
| DDI-V-VI | BAcc | 207 | 207 | 56.27 | 58.45 | -2.18 [-7.28, +2.59] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 45.83 | -6.25 [-15.91, +2.22] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.87 | 78.07 | -1.20 [-1.97, -0.47] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.87 | 78.07 | -1.20 [-1.96, -0.47] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 69.20 | 70.60 | -1.40 [-2.54, -0.27] |

### mg4_cfbind_g002_v2 minus mg4_sonly_ont_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+2f7c1d368565618513969daf2471229f64e97ad328e2e9558fd9e5043f07e7ec. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.10 | 70.63 | -2.53 [-5.06, -0.25] |
| Derm7pt | BAcc | 395 | 395 | 55.69 | 58.05 | -2.35 [-8.11, +3.07] |
| Derm7pt | Macro F1 | 395 | 395 | 53.65 | 57.41 | -3.76 [-9.04, +1.18] |
| Derm7pt | Sensitivity | 395 | 395 | 49.50 | 54.46 | -4.95 [-9.90, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.41 | 53.53 | +2.89 [+1.27, +4.59] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.22 | 92.64 | -2.42 [-3.16, -1.72] |
| SkinCon | Positive F1 | 31008 | 644 | 52.21 | 49.82 | +2.39 [+1.83, +2.98] |
| SkinCon | Specificity | 31008 | 644 | 90.50 | 89.84 | +0.66 [+0.45, +0.88] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 61.33 | 63.30 | -1.96 [-2.52, -1.40] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.01 | 93.12 | -1.12 [-1.27, -0.97] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 11.53 | 8.72 | +2.81 [+1.53, +4.08] |
| SkinCon_unseen | Specificity | 6460 | 644 | 85.06 | 77.97 | +7.09 [+6.29, +7.89] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.87 | +1.55 [-1.92, +5.98] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 44.31 | -0.97 [-2.36, +0.28] |
| DDI | Acc | 656 | 656 | 65.85 | 64.18 | +1.68 [-0.61, +3.81] |
| DDI | BAcc | 656 | 656 | 64.60 | 61.20 | +3.41 [+0.75, +6.11] |
| DDI | Sensitivity | 656 | 656 | 61.99 | 54.97 | +7.02 [+2.37, +11.80] |
| DDI-V-VI | Acc | 207 | 207 | 65.22 | 64.25 | +0.97 [-2.90, +4.83] |
| DDI-V-VI | BAcc | 207 | 207 | 56.27 | 54.19 | +2.08 [-3.11, +7.52] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 35.42 | +4.17 [-5.77, +14.29] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.87 | 76.67 | +0.20 [-0.50, +0.93] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.87 | 76.67 | +0.20 [-0.50, +0.92] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 69.20 | 67.60 | +1.60 [+0.53, +2.72] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 9.87 | 1.77 | +8.10 [+6.58, +9.37] |
| Derm7pt | BAcc | 395 | 395 | 19.50 | 1.39 | +18.11 [+16.61, +19.41] |
| Derm7pt | Macro F1 | 395 | 395 | 3.61 | 2.52 | +1.09 [-0.68, +2.62] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 6.93 | -6.93 [-11.88, -2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 50.94 | 54.41 | -3.47 [-5.74, -1.38] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.47 | 90.71 | +2.76 [+1.92, +3.66] |
| SkinCon | Positive F1 | 31008 | 644 | 59.20 | 59.36 | -0.16 [-0.58, +0.25] |
| SkinCon | Specificity | 31008 | 644 | 93.37 | 93.37 | -0.00 [-0.11, +0.10] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.09 | 62.38 | -0.29 [-0.69, +0.12] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.50 | 92.54 | -0.04 [-0.15, +0.08] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.49 | 25.71 | +0.78 [-0.68, +2.36] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.50 | 96.39 | +0.11 [-0.10, +0.33] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 85.42 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.28 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 20.56 | 19.03 | +1.53 [-0.42, +3.47] |
| DDI | Acc | 656 | 656 | 74.39 | 68.29 | +6.10 [+3.66, +8.54] |
| DDI | BAcc | 656 | 656 | 54.10 | 51.30 | +2.80 [-0.03, +5.64] |
| DDI | Sensitivity | 656 | 656 | 11.70 | 15.79 | -4.09 [-9.04, +0.61] |
| DDI-V-VI | Acc | 207 | 207 | 76.33 | 66.67 | +9.66 [+4.83, +14.49] |
| DDI-V-VI | BAcc | 207 | 207 | 54.78 | 48.49 | +6.29 [+0.55, +12.05] |
| DDI-V-VI | Sensitivity | 207 | 207 | 14.58 | 14.58 | +0.00 [-10.20, +10.20] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 55.03 | 57.03 | -2.00 [-3.37, -0.67] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 55.03 | 57.03 | -2.00 [-3.30, -0.73] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 14.33 | 27.07 | -12.73 [-14.83, -10.68] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.10 | 70.63 | -2.53 [-5.06, -0.25] |
| Derm7pt | BAcc | 395 | 395 | 55.69 | 58.05 | -2.35 [-8.11, +3.07] |
| Derm7pt | Macro F1 | 395 | 395 | 53.65 | 57.41 | -3.76 [-9.04, +1.18] |
| Derm7pt | Sensitivity | 395 | 395 | 49.50 | 54.46 | -4.95 [-9.90, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.41 | 53.53 | +2.89 [+1.27, +4.59] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.22 | 92.64 | -2.42 [-3.16, -1.72] |
| SkinCon | Positive F1 | 31008 | 644 | 52.21 | 49.82 | +2.39 [+1.83, +2.98] |
| SkinCon | Specificity | 31008 | 644 | 90.50 | 89.84 | +0.66 [+0.45, +0.88] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 61.33 | 63.30 | -1.96 [-2.52, -1.40] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.01 | 93.12 | -1.12 [-1.27, -0.97] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 11.53 | 8.72 | +2.81 [+1.53, +4.08] |
| SkinCon_unseen | Specificity | 6460 | 644 | 85.06 | 77.97 | +7.09 [+6.29, +7.89] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.87 | +1.55 [-1.92, +5.98] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 44.31 | -0.97 [-2.36, +0.28] |
| DDI | Acc | 656 | 656 | 65.85 | 64.18 | +1.68 [-0.61, +3.81] |
| DDI | BAcc | 656 | 656 | 64.60 | 61.20 | +3.41 [+0.75, +6.11] |
| DDI | Sensitivity | 656 | 656 | 61.99 | 54.97 | +7.02 [+2.37, +11.80] |
| DDI-V-VI | Acc | 207 | 207 | 65.22 | 64.25 | +0.97 [-2.90, +4.83] |
| DDI-V-VI | BAcc | 207 | 207 | 56.27 | 54.19 | +2.08 [-3.11, +7.52] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 35.42 | +4.17 [-5.77, +14.29] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.87 | 76.67 | +0.20 [-0.50, +0.93] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.87 | 76.67 | +0.20 [-0.50, +0.92] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 69.20 | 67.60 | +1.60 [+0.53, +2.72] |

### mg4_cfbind_g002_v2 minus mg4_cfbind_g015_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+2f7c1d368565618513969daf2471229f64e97ad328e2e9558fd9e5043f07e7ec. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+b2bb92668ef9e1d87e241261e9206d4c494630d6a555957a3e16bc9f49b9ef29.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.10 | 68.61 | -0.51 [-3.54, +2.53] |
| Derm7pt | BAcc | 395 | 395 | 55.69 | 55.51 | +0.19 [-5.05, +5.18] |
| Derm7pt | Macro F1 | 395 | 395 | 53.65 | 54.15 | -0.50 [-5.22, +3.93] |
| Derm7pt | Sensitivity | 395 | 395 | 49.50 | 48.51 | +0.99 [-3.96, +5.94] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.41 | 52.47 | +3.94 [+1.59, +6.42] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.22 | 91.92 | -1.69 [-2.66, -0.76] |
| SkinCon | Positive F1 | 31008 | 644 | 52.21 | 56.34 | -4.13 [-4.69, -3.55] |
| SkinCon | Specificity | 31008 | 644 | 90.50 | 92.30 | -1.80 [-1.98, -1.62] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 61.33 | 63.04 | -1.70 [-2.20, -1.20] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.01 | 92.79 | -0.79 [-0.93, -0.65] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 11.53 | 15.61 | -4.08 [-5.61, -2.55] |
| SkinCon_unseen | Specificity | 6460 | 644 | 85.06 | 90.54 | -5.47 [-6.10, -4.84] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 85.42 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.28 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 44.44 | -1.11 [-2.50, +0.28] |
| DDI | Acc | 656 | 656 | 65.85 | 68.75 | -2.90 [-5.49, -0.30] |
| DDI | BAcc | 656 | 656 | 64.60 | 63.34 | +1.26 [-1.63, +4.29] |
| DDI | Sensitivity | 656 | 656 | 61.99 | 52.05 | +9.94 [+4.85, +15.34] |
| DDI-V-VI | Acc | 207 | 207 | 65.22 | 68.12 | -2.90 [-7.25, +1.45] |
| DDI-V-VI | BAcc | 207 | 207 | 56.27 | 56.70 | -0.43 [-5.83, +5.19] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 35.42 | +4.17 [-5.88, +14.58] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.87 | 75.20 | +1.67 [+0.77, +2.63] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.87 | 75.20 | +1.67 [+0.75, +2.61] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 69.20 | 63.20 | +6.00 [+4.59, +7.44] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 9.87 | 55.44 | -45.57 [-46.08, -45.32] |
| Derm7pt | BAcc | 395 | 395 | 19.50 | 20.00 | -0.50 [-1.50, +0.00] |
| Derm7pt | Macro F1 | 395 | 395 | 3.61 | 14.29 | -10.68 [-10.91, -10.55] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 0.00 | +0.00 [+0.00, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 50.94 | 41.92 | +9.02 [+5.68, +12.64] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.47 | 95.50 | -2.03 [-2.95, -1.14] |
| SkinCon | Positive F1 | 31008 | 644 | 59.20 | 62.93 | -3.73 [-4.57, -2.88] |
| SkinCon | Specificity | 31008 | 644 | 93.37 | 95.55 | -2.18 [-2.36, -1.99] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.09 | 65.62 | -3.53 [-4.39, -2.68] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.50 | 94.82 | -2.32 [-2.52, -2.11] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.49 | 26.51 | -0.02 [-3.78, +4.02] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.50 | 98.17 | -1.67 [-2.07, -1.31] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.87 | +1.55 [-2.04, +5.65] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 20.56 | 25.14 | -4.58 [-6.94, -2.22] |
| DDI | Acc | 656 | 656 | 74.39 | 71.04 | +3.35 [+0.91, +5.79] |
| DDI | BAcc | 656 | 656 | 54.10 | 54.67 | -0.57 [-3.58, +2.38] |
| DDI | Sensitivity | 656 | 656 | 11.70 | 20.47 | -8.77 [-14.20, -3.55] |
| DDI-V-VI | Acc | 207 | 207 | 76.33 | 69.08 | +7.25 [+2.42, +12.08] |
| DDI-V-VI | BAcc | 207 | 207 | 54.78 | 52.24 | +2.54 [-3.59, +8.54] |
| DDI-V-VI | Sensitivity | 207 | 207 | 14.58 | 20.83 | -6.25 [-17.31, +4.26] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 55.03 | 56.07 | -1.03 [-2.27, +0.17] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 55.03 | 56.07 | -1.03 [-2.22, +0.14] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 14.33 | 23.87 | -9.53 [-11.47, -7.65] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.10 | 68.61 | -0.51 [-3.54, +2.53] |
| Derm7pt | BAcc | 395 | 395 | 55.69 | 55.51 | +0.19 [-5.05, +5.18] |
| Derm7pt | Macro F1 | 395 | 395 | 53.65 | 54.15 | -0.50 [-5.22, +3.93] |
| Derm7pt | Sensitivity | 395 | 395 | 49.50 | 48.51 | +0.99 [-3.96, +5.94] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.41 | 52.47 | +3.94 [+1.59, +6.42] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.22 | 91.92 | -1.69 [-2.66, -0.76] |
| SkinCon | Positive F1 | 31008 | 644 | 52.21 | 56.34 | -4.13 [-4.69, -3.55] |
| SkinCon | Specificity | 31008 | 644 | 90.50 | 92.30 | -1.80 [-1.98, -1.62] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 61.33 | 63.04 | -1.70 [-2.20, -1.20] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.01 | 92.79 | -0.79 [-0.93, -0.65] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 11.53 | 15.61 | -4.08 [-5.61, -2.55] |
| SkinCon_unseen | Specificity | 6460 | 644 | 85.06 | 90.54 | -5.47 [-6.10, -4.84] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 85.42 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.28 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 44.44 | -1.11 [-2.50, +0.28] |
| DDI | Acc | 656 | 656 | 65.85 | 68.75 | -2.90 [-5.49, -0.30] |
| DDI | BAcc | 656 | 656 | 64.60 | 63.34 | +1.26 [-1.63, +4.29] |
| DDI | Sensitivity | 656 | 656 | 61.99 | 52.05 | +9.94 [+4.85, +15.34] |
| DDI-V-VI | Acc | 207 | 207 | 65.22 | 68.12 | -2.90 [-7.25, +1.45] |
| DDI-V-VI | BAcc | 207 | 207 | 56.27 | 56.70 | -0.43 [-5.83, +5.19] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 35.42 | +4.17 [-5.88, +14.58] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.87 | 75.20 | +1.67 [+0.77, +2.63] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.87 | 75.20 | +1.67 [+0.75, +2.61] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 69.20 | 63.20 | +6.00 [+4.59, +7.44] |

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-22T07:57:30Z

For each family, compare each dose with Outcome, S-only and ontology-floor S-only. Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. Existing support-only and outcome-only measurements retain their original file hashes. This retrospective protocol uses only the frozen two-backbone clinical cohort. There is no model selection.

| Left | Right |
| --- | --- |
| q9_cfbind_g045_v2 | q9_sonly_v1 |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 |
| q9_cfbind_g090_v2 | q9_sonly_v1 |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 |

For each pair A and B measure four cells. Each source chooses its own cited and control interventions according to the existing evaluation rules. Both decoders answer on those exact inputs. Compare the two self cells with the independent own-policy pass. Use A minus B, average the two within-source decoder contrasts, and average the two within-decoder source contrasts. These averages must sum to the self-cell difference. The interaction is the decoder contrast on A inputs minus the decoder contrast on B inputs. Reusing the diagonal for each policy gives ten self cells and 24 transfers. The 34 cells have 13,430 total slots in 272 shards. Require matching input digests across the decoders.

The primary visual population contains jointly eligible cases originally diagnosed correctly by both policies. Also report all jointly eligible cases and the concordant subset. The two outcomes are cited minus placebo change in gold-label probability and cited minus placebo answer flip rate. Text inversion uses the existing matched wording baseline with intact vision. Show the answer flip rate including original errors and also conditioning on a correct initial diagnosis. Conditioning can change the population.

Reconstruct seven-criterion opportunities and claim precision from the same traces. Count omitted and contradictory mentions separately. Shared-position denominators require an unambiguous claim by both policies. Estimate uncertainty by resampling lesions within diagnosis strata 10,000 times at seed 2027. Intervals are marginal and do not cover training randomness. Use all contradicted present observations with binary training labels as the paid-error denominator on SkinCon. Check both raw scores and first occurrences separately. No target is used for calibration here. For diversity, count mapped concept sets without order, repetition or signs. Retain the empty set. Ordered templates keep repetitions and mapping failures. Calculate Shannon entropy of those orders in bits. Count all volunteered, signed tags by polarity and separately show matched mentions. Compare against the earlier 0.50 arm using the same 395 first responses per policy.

Release 64e6b00262fd224d7fa7fe828ba582832288e7b9. ACL tests 1,877. Protocol 47202202a616dfe29e11b9fdeb5f8eed19b8784775eab62c93c17461935479c0. Inference 8faec5c1c7ab509ec1d0b95c4f2b0818f4a66df9824e93c3881f3b7e31347ccf. Readout 75df5f65f3f7c4b6c48d966ee0fe5d0faed3560810e786325857faf07f95738d. Independent matrix calculation 66fb398b8de7473f9b5612f1377a8f2de6eeb1c40da2b289b0d02d41b8676a3a.

## Bind ten policies to the first structured diagnosis responses · 2026-12-22T07:58:01Z

The four new, four support-only and two outcome-only policies share identical questions within each family. The frozen extraction covers 3,950 case traces. Each reference mapping agrees with the historical assignment.

| Run | Adapter SHA-256 | Responses SHA-256 | Inputs SHA-256 |
| --- | --- | --- | --- |
| mg4_cfbind_g002_v2 | 2f7c1d368565618513969daf2471229f64e97ad328e2e9558fd9e5043f07e7ec | 722e3f4acb5665c0a155f0edfd11bae5c838c9b4848a4932012fb1d4c4d29136 | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_cfbind_g005_v2 | b11db98e309d28d31779d19f0af7c44d8f3f0652aa5d68a8fa4cd59bca1f54cd | 6ed3fa29b490ec3e4004c8f2956b5dc833b4b5342795e3f42eb9cbd99ec3e745 | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_outcome_acl_v2 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 50cedd319f1f58f3ce9386e9f275b083346d0e12a6334ca4b72feaeb73451d25 | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_sonly_ont_v2 | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 276bdda40c2d3b6649dd8dde433504f5f73213eb4974a4efd2c8130a0587dc3a | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_sonly_v1 | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 431431fafdbee51428cca92f04b06818f394f68f8583e2f6ec1c8f691b99afaf | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| q9_cfbind_g045_v2 | b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 6cad7e8d971a0c7ee23454a3c0473733e2a57b36e183ccf8969056bb3fe0a07e | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_cfbind_g090_v2 | ced798960c26679642a710b5ce314a184e38f697274de3d36237a403eb6a8564 | 32228964f328a205694bf96ad076c8db78a65dad65479ba8f2d6c42d815f98b5 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_outcome_acl_v2 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | bd93e07dc2adc2a5530324f03d6b748707a4152ae7de52713752a8410556a017 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_sonly_ont_v2 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 3b9cb6001c352cc402c3e2532decc00f86d4ea143d82de7738ab4187e182613a | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_sonly_v1 | 1a27a80dc3d720279cf948be526b6467b398e5fd192330594c9b77d41188c8ab | 848f819d1cf76ea898278e84c91e9b1993168164f82be7057124c11605fa902a | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |

| Artifact | SHA-256 |
| --- | --- |
| assignments.json | c947406649ce2360c5b5c6d51e7255834ac1a0bf1f543d805dea94a1526292ca |
| design.json | cccdbeeb3ad8e6b630d03312971bc36158352af195a3d0dc25f958502248f71f |

## Seal the pure text inversion measurements · 2026-12-22T08:01:08Z

The four new policies returned 1,580 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers.

| Policy | Eligible | Ineligible |
| --- | ---: | ---: |
| mg4_cfbind_g002_v2 | 395 | 0 |
| mg4_cfbind_g005_v2 | 395 | 0 |
| q9_cfbind_g045_v2 | 395 | 0 |
| q9_cfbind_g090_v2 | 395 | 0 |

| Artifact | SHA-256 |
| --- | --- |
| text.json | 1effa97745465338046a79294879934f2c8c427fa42f9ab6f2e886a7689073ec |

## Seal the own visual intervention measurements · 2026-12-22T08:03:53Z

The four new policies returned 1,580 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers.

| Policy | Eligible | Ineligible |
| --- | ---: | ---: |
| mg4_cfbind_g002_v2 | 395 | 0 |
| mg4_cfbind_g005_v2 | 395 | 0 |
| q9_cfbind_g045_v2 | 395 | 0 |
| q9_cfbind_g090_v2 | 395 | 0 |

| Artifact | SHA-256 |
| --- | --- |
| grid.json | e779a7ad9c9b79525d93958c0f9a225f06fb20a7527dbd244aae60870aa67fab |
| visual.json | 69dd62d2dffc338e2728f6917bbf82f9e0c245adfc706c7c7223c4f93c788c94 |

## Seal the full visual crossover before scoring · 2026-12-22T08:17:12Z

The eight ranks returned all 272 shards. Of 13,430 assigned slots, 13,430 admit interventions. The same edited tensor hashes were verified before and after each decoder change. The unit of inference is the lesion. Multiple decoder responses to the same case do not count as independent samples.

| Artifact | SHA-256 |
| --- | --- |
| seal.json | 2d5cc6cbe32391d578c598c62664dee251a5b9258a80f5ffc57ed86ba74f4fc1 |
