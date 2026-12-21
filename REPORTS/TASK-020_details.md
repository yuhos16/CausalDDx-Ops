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
