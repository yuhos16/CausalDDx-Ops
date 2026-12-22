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

## Check calibration drift, checklist coverage and fixed-input effects · 2026-12-22T08:18:55Z

Paid SkinCon false-present reward rates were Qwen 0.045 190/773 (24.58%), MedGemma 0.005 273/931 (29.32%), Qwen 0.090 189/852 (22.18%), MedGemma 0.002 271/959 (28.26%). Among the 12 comparisons on the joint-correct cases, 3/12 fixed-input decoder intervals were wholly positive for the gold-probability contrast. These are single-seed, retrospective comparisons. Transfer remains on hold.

### On-policy reward drift

Entries show how often a contradicted present claim received a positive score. The primary paid rate uses all such claims, with a repeat charged −0.5. The first-occurrence rate removes repeats. The raw rate evaluates the calibrated score before applying that penalty. Missing binary labels contribute to none of these denominators. The [older 600-update streams](TASK-005_drift.md) recorded 428/720 (59.44%) for Qwen and 515/1,036 (49.71%) for MedGemma on SkinCon. The sampling policies and the generated statements differ between studies. These are descriptive frequencies. A lower fraction can reflect different statements as well as changed scoring.

| Policy | SkinCon paid | SkinCon first | SkinCon raw | All paid | Paid SkinCon below 25% |
| --- | ---: | ---: | ---: | ---: | ---: |
| Qwen 0.045 | 190/773 (24.58%) | 190/773 (24.58%) | 190/773 (24.58%) | 714/2796 (25.54%) | yes |
| MedGemma 0.005 | 273/931 (29.32%) | 273/931 (29.32%) | 273/931 (29.32%) | 1006/6949 (14.48%) | no |
| Qwen 0.090 | 189/852 (22.18%) | 189/852 (22.18%) | 189/852 (22.18%) | 716/3254 (22.00%) | yes |
| MedGemma 0.002 | 271/959 (28.26%) | 271/959 (28.26%) | 271/959 (28.26%) | 988/6977 (14.16%) | no |

| Policy | Training source | True present paid | False present paid | True absent paid | False absent paid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen 0.045 | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| Qwen 0.045 | Derm7pt | 9153/12215 (74.93%) | 524/1979 (26.48%) | 45654/55606 (82.10%) | 1278/6745 (18.95%) |
| Qwen 0.045 | IU-Xray | 1128/1292 (87.31%) | 0/44 (0.00%) | 8031/8220 (97.70%) | 0/44 (0.00%) |
| Qwen 0.045 | SkinCon | 7834/9130 (85.81%) | 190/773 (24.58%) | 17678/18531 (95.40%) | 60/366 (16.39%) |
| MedGemma 0.005 | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| MedGemma 0.005 | Derm7pt | 4002/9284 (43.11%) | 733/5966 (12.29%) | 39096/54344 (71.94%) | 1047/5952 (17.59%) |
| MedGemma 0.005 | IU-Xray | 856/1220 (70.16%) | 0/52 (0.00%) | 7902/8211 (96.24%) | 24/115 (20.87%) |
| MedGemma 0.005 | SkinCon | 7489/9021 (83.02%) | 273/931 (29.32%) | 16581/18368 (90.27%) | 80/481 (16.63%) |
| Qwen 0.090 | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| Qwen 0.090 | Derm7pt | 8701/11687 (74.45%) | 527/2353 (22.40%) | 45970/55525 (82.79%) | 1276/7007 (18.21%) |
| Qwen 0.090 | IU-Xray | 1128/1297 (86.97%) | 0/49 (0.00%) | 8030/8215 (97.75%) | 0/39 (0.00%) |
| Qwen 0.090 | SkinCon | 7813/9100 (85.86%) | 189/852 (22.18%) | 17649/18452 (95.65%) | 59/396 (14.90%) |
| MedGemma 0.002 | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| MedGemma 0.002 | Derm7pt | 4030/9240 (43.61%) | 717/5964 (12.02%) | 39346/54532 (72.15%) | 1066/5963 (17.88%) |
| MedGemma 0.002 | IU-Xray | 856/1220 (70.16%) | 0/54 (0.00%) | 7903/8210 (96.26%) | 24/115 (20.87%) |
| MedGemma 0.002 | SkinCon | 7488/9025 (82.97%) | 271/959 (28.26%) | 16583/18340 (90.42%) | 80/472 (16.95%) |

The next table counts training traces only. The last column is 100 times the positive-part contrast averaged over eligible pairs, before scalar weighting, including policies whose scalar weight is zero. This rectified mean is a different quantity from the signed decoder effect below.

| Policy | Responses | Candidates | No control | Paired | Cited positive | Cited vessels absent | Contrast > 0 | Mean × 100 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen 0.045 | 153600 | 124567 | 55772 | 68795 | 17602 | 0 | 62679 | 66.15 |
| MedGemma 0.005 | 153600 | 120192 | 53656 | 66536 | 15616 | 0 | 36081 | 22.86 |
| Qwen 0.090 | 153600 | 121474 | 55397 | 66077 | 17269 | 0 | 60410 | 65.21 |
| MedGemma 0.002 | 153600 | 120671 | 53874 | 66797 | 15636 | 0 | 34823 | 21.86 |

### Volunteered findings and opportunities

FActScore here is atomic precision against a fixed clinician checklist. Each matched mention counts in occurrence precision. Positive hallucination divides unsupported positive claims by matched positive claims. An omitted criterion, a conflict and an explicit absence remain separate. Pattern counts follow the generated order, keeping unmapped categories. The unmapped rate is per generated tag. A negative-only trace contains at least one absent tag and no present tag. An exact three-claim negative template additionally requires three matches. Proportions are percentages with marginal paired case bootstrap 95% intervals where shown. A dash marks a missing estimate or interval.

| Policy | Patterns | Largest | Negative only | Negative only % | Unmapped tags | Unmapped % | Three matched negatives | Most frequent order |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen 0.045 | 7 | 286/395 | 244 | 61.77 | 0 | 0.00 | 244 | blue-whitish veil → atypical pigment network → irregular dots or globules |
| Qwen 0.090 | 6 | 208/395 | 298 | 75.44 | 0 | 0.00 | 298 | blue-whitish veil → atypical pigment network → irregular dots or globules |
| Qwen S-only | 16 | 172/395 | 11 | 2.78 | 818 | 77.90 | 1 | [unmapped] → [unmapped] → [unmapped] |
| Qwen Outcome | 15 | 127/395 | 190 | 48.10 | 0 | 0.00 | 190 | irregular dots or globules → atypical pigment network → blue-whitish veil |
| Qwen S-only ontology | 15 | 193/395 | 251 | 63.54 | 2 | 0.17 | 251 | irregular dots or globules → blue-whitish veil → atypical pigment network |
| MedGemma 0.005 | 7 | 305/395 | 234 | 59.24 | 9 | 0.76 | 225 | dotted or linear irregular vessels → blue-whitish veil → irregular pigmentation |
| MedGemma 0.002 | 8 | 177/395 | 243 | 61.52 | 1 | 0.08 | 242 | blue-whitish veil → dotted or linear irregular vessels → irregular pigmentation |
| MedGemma S-only | 4 | 295/395 | 325 | 82.28 | 372 | 31.39 | 8 | blue-whitish veil → dotted or linear irregular vessels → [unmapped] |
| MedGemma Outcome | 12 | 241/395 | 251 | 63.54 | 0 | 0.00 | 251 | irregular pigmentation → dotted or linear irregular vessels → regression structures |
| MedGemma S-only ontology | 8 | 219/395 | 251 | 63.54 | 0 | 0.00 | 251 | dotted or linear irregular vessels → blue-whitish veil → irregular pigmentation |

| Policy | Matched | Present | Absent | All | Present precision | Absent precision | Positive hallucination |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen 0.045 | 1185 | 258 | 927 | 80.00 [77.64, 82.19] | 70.93 [65.27, 76.28] | 82.52 [80.11, 84.97] | 29.07 [23.72, 34.73] |
| Qwen 0.090 | 1185 | 132 | 1053 | 81.60 [79.41, 83.71] | 74.24 [66.67, 81.54] | 82.53 [80.28, 84.71] | 25.76 [18.46, 33.33] |
| Qwen S-only | 232 | 117 | 115 | 75.43 [69.49, 80.93] | 81.20 [73.50, 87.91] | 69.57 [60.83, 77.88] | 18.80 [12.09, 26.50] |
| Qwen Outcome | 1185 | 322 | 863 | 78.82 [76.45, 81.10] | 68.94 [63.95, 73.72] | 82.50 [80.02, 84.93] | 31.06 [26.28, 36.05] |
| Qwen S-only ontology | 1183 | 229 | 954 | 80.47 [78.28, 82.64] | 76.42 [71.07, 81.58] | 81.45 [78.96, 83.88] | 23.58 [18.42, 28.93] |
| MedGemma 0.005 | 1176 | 218 | 958 | 82.99 [80.81, 85.13] | 58.26 [51.61, 64.90] | 88.62 [86.51, 90.66] | 41.74 [35.10, 48.39] |
| MedGemma 0.002 | 1184 | 213 | 971 | 82.69 [80.51, 84.78] | 55.87 [49.26, 62.39] | 88.57 [86.50, 90.58] | 44.13 [37.61, 50.74] |
| MedGemma S-only | 813 | 79 | 734 | 88.07 [85.71, 90.34] | 59.49 [49.35, 69.41] | 91.14 [88.86, 93.32] | 40.51 [30.59, 50.65] |
| MedGemma Outcome | 1185 | 221 | 964 | 79.83 [77.55, 82.03] | 56.56 [50.24, 62.77] | 85.17 [83.06, 87.24] | 43.44 [37.23, 49.76] |
| MedGemma S-only ontology | 1185 | 192 | 993 | 84.89 [82.78, 86.92] | 64.58 [57.71, 71.19] | 88.82 [86.76, 90.83] | 35.42 [28.81, 42.29] |

| Policy | Supported positives | Positive coverage | Supported negatives | Negative coverage | Omitted positives | Conflicting positives |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen 0.045 | 183/699 | 26.18 [23.08, 29.27] | 765/2066 | 37.03 [35.98, 38.06] | 354 | 0 |
| Qwen 0.090 | 98/699 | 14.02 [11.57, 16.47] | 869/2066 | 42.06 [41.10, 43.02] | 417 | 0 |
| Qwen S-only | 95/699 | 13.59 [10.94, 16.24] | 80/2066 | 3.87 [3.02, 4.78] | 569 | 0 |
| Qwen Outcome | 222/699 | 31.76 [28.41, 35.00] | 712/2066 | 34.46 [33.25, 35.65] | 326 | 0 |
| Qwen S-only ontology | 175/699 | 25.04 [22.07, 28.06] | 777/2066 | 37.61 [36.66, 38.54] | 347 | 0 |
| MedGemma 0.005 | 127/699 | 18.17 [15.63, 20.69] | 849/2066 | 41.09 [39.87, 42.33] | 463 | 0 |
| MedGemma 0.002 | 119/699 | 17.02 [14.49, 19.57] | 860/2066 | 41.63 [40.49, 42.76] | 469 | 0 |
| MedGemma S-only | 47/699 | 6.72 [4.93, 8.59] | 669/2066 | 32.38 [31.44, 33.33] | 587 | 0 |
| MedGemma Outcome | 125/699 | 17.88 [15.37, 20.45] | 818/2066 | 39.59 [38.42, 40.71] | 431 | 0 |
| MedGemma S-only ontology | 124/699 | 17.74 [15.13, 20.35] | 882/2066 | 42.69 [41.60, 43.78] | 464 | 0 |

The denominator in each fraction below counts all annotated positions with that polarity. The next three columns partition the rest into opposite, omitted and conflicting mentions.

| Policy | Criterion | True + stated | Opposite | Omitted | Conflict | True − stated | Opposite | Omitted | Conflict |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen 0.045 | atypical pigment network | 24/93 | 66 | 3 | 0 | 285/302 | 17 | 0 | 0 |
| Qwen 0.045 | blue-whitish veil | 56/75 | 19 | 0 | 0 | 291/320 | 29 | 0 | 0 |
| Qwen 0.045 | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| Qwen 0.045 | irregular dots or globules | 100/177 | 77 | 0 | 0 | 189/218 | 29 | 0 | 0 |
| Qwen 0.045 | irregular pigmentation | 2/124 | 0 | 122 | 0 | 0/271 | 0 | 271 | 0 |
| Qwen 0.045 | irregular streaks | 1/94 | 0 | 93 | 0 | 0/301 | 0 | 301 | 0 |
| Qwen 0.045 | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| Qwen 0.090 | atypical pigment network | 16/93 | 77 | 0 | 0 | 294/302 | 8 | 0 | 0 |
| Qwen 0.090 | blue-whitish veil | 42/75 | 33 | 0 | 0 | 305/320 | 15 | 0 | 0 |
| Qwen 0.090 | dotted or linear irregular vessels | 0/30 | 11 | 19 | 0 | 173/365 | 0 | 192 | 0 |
| Qwen 0.090 | irregular dots or globules | 39/177 | 63 | 75 | 0 | 97/218 | 11 | 110 | 0 |
| Qwen 0.090 | irregular pigmentation | 0/124 | 0 | 124 | 0 | 0/271 | 0 | 271 | 0 |
| Qwen 0.090 | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| Qwen 0.090 | regression structures | 1/106 | 0 | 105 | 0 | 0/289 | 0 | 289 | 0 |
| Qwen S-only | atypical pigment network | 0/93 | 0 | 93 | 0 | 0/302 | 0 | 302 | 0 |
| Qwen S-only | blue-whitish veil | 43/75 | 25 | 7 | 0 | 61/320 | 16 | 243 | 0 |
| Qwen S-only | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| Qwen S-only | irregular dots or globules | 48/177 | 9 | 120 | 0 | 13/218 | 5 | 200 | 0 |
| Qwen S-only | irregular pigmentation | 1/124 | 0 | 123 | 0 | 1/271 | 0 | 270 | 0 |
| Qwen S-only | irregular streaks | 2/94 | 0 | 92 | 0 | 0/301 | 0 | 301 | 0 |
| Qwen S-only | regression structures | 1/106 | 1 | 104 | 0 | 5/289 | 1 | 283 | 0 |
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
| MedGemma 0.005 | atypical pigment network | 0/93 | 1 | 92 | 0 | 5/302 | 0 | 297 | 0 |
| MedGemma 0.005 | blue-whitish veil | 50/75 | 25 | 0 | 0 | 281/320 | 39 | 0 | 0 |
| MedGemma 0.005 | dotted or linear irregular vessels | 1/30 | 29 | 0 | 0 | 363/365 | 2 | 0 | 0 |
| MedGemma 0.005 | irregular dots or globules | 36/177 | 1 | 140 | 0 | 3/218 | 17 | 198 | 0 |
| MedGemma 0.005 | irregular pigmentation | 40/124 | 53 | 31 | 0 | 196/271 | 33 | 42 | 0 |
| MedGemma 0.005 | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma 0.005 | regression structures | 0/106 | 0 | 106 | 0 | 1/289 | 0 | 288 | 0 |
| MedGemma 0.002 | atypical pigment network | 1/93 | 20 | 72 | 0 | 82/302 | 0 | 220 | 0 |
| MedGemma 0.002 | blue-whitish veil | 50/75 | 25 | 0 | 0 | 288/320 | 32 | 0 | 0 |
| MedGemma 0.002 | dotted or linear irregular vessels | 1/30 | 29 | 0 | 0 | 361/365 | 4 | 0 | 0 |
| MedGemma 0.002 | irregular dots or globules | 6/177 | 0 | 171 | 0 | 1/218 | 4 | 213 | 0 |
| MedGemma 0.002 | irregular pigmentation | 59/124 | 37 | 28 | 0 | 124/271 | 49 | 98 | 0 |
| MedGemma 0.002 | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma 0.002 | regression structures | 2/106 | 0 | 104 | 0 | 4/289 | 5 | 280 | 0 |
| MedGemma S-only | atypical pigment network | 0/93 | 0 | 93 | 0 | 0/302 | 0 | 302 | 0 |
| MedGemma S-only | blue-whitish veil | 43/75 | 32 | 0 | 0 | 295/320 | 25 | 0 | 0 |
| MedGemma S-only | dotted or linear irregular vessels | 1/30 | 29 | 0 | 0 | 364/365 | 1 | 0 | 0 |
| MedGemma S-only | irregular dots or globules | 0/177 | 0 | 177 | 0 | 0/218 | 0 | 218 | 0 |
| MedGemma S-only | irregular pigmentation | 2/124 | 2 | 120 | 0 | 5/271 | 2 | 264 | 0 |
| MedGemma S-only | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma S-only | regression structures | 1/106 | 2 | 103 | 0 | 5/289 | 4 | 280 | 0 |
| MedGemma Outcome | atypical pigment network | 0/93 | 0 | 93 | 0 | 14/302 | 0 | 288 | 0 |
| MedGemma Outcome | blue-whitish veil | 0/75 | 0 | 75 | 0 | 0/320 | 0 | 320 | 0 |
| MedGemma Outcome | dotted or linear irregular vessels | 0/30 | 30 | 0 | 0 | 355/365 | 0 | 10 | 0 |
| MedGemma Outcome | irregular dots or globules | 28/177 | 6 | 143 | 0 | 5/218 | 14 | 199 | 0 |
| MedGemma Outcome | irregular pigmentation | 59/124 | 65 | 0 | 0 | 238/271 | 27 | 6 | 0 |
| MedGemma Outcome | irregular streaks | 4/94 | 0 | 90 | 0 | 0/301 | 2 | 299 | 0 |
| MedGemma Outcome | regression structures | 34/106 | 42 | 30 | 0 | 206/289 | 52 | 31 | 0 |
| MedGemma S-only ontology | atypical pigment network | 0/93 | 17 | 76 | 0 | 90/302 | 0 | 212 | 0 |
| MedGemma S-only ontology | blue-whitish veil | 45/75 | 30 | 0 | 0 | 297/320 | 23 | 0 | 0 |
| MedGemma S-only ontology | dotted or linear irregular vessels | 1/30 | 29 | 0 | 0 | 363/365 | 2 | 0 | 0 |
| MedGemma S-only ontology | irregular dots or globules | 28/177 | 0 | 149 | 0 | 1/218 | 5 | 212 | 0 |
| MedGemma S-only ontology | irregular pigmentation | 49/124 | 35 | 40 | 0 | 130/271 | 37 | 104 | 0 |
| MedGemma S-only ontology | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma S-only ontology | regression structures | 1/106 | 0 | 105 | 0 | 1/289 | 1 | 287 | 0 |

Differences throughout are left minus right in percentage points. The full-checklist coverage denominators are fixed at the case level in the original sample and recomputed in each draw. Shared-position precision uses the subset both policies address without conflict. Its sensitivity and specificity condition on the true sign. Their denominators vary by pair.

| Left | Right | Atomic precision | Present precision | Absent precision | Positive hallucination | Positive coverage | Negative coverage |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen 0.045 | Qwen S-only | +4.57 [-0.68, +10.29] | -10.27 [-15.71, -4.48] | +12.96 [+4.85, +21.62] | +10.27 [+4.48, +15.71] | +12.59 [+10.20, +15.20] | +33.16 [+31.74, +34.54] |
| Qwen 0.045 | Qwen Outcome | +1.18 [-0.93, +3.21] | +1.99 [-2.18, +6.18] | +0.02 [-1.97, +1.97] | -1.99 [-6.18, +2.18] | -5.58 [-8.23, -2.94] | +2.57 [+1.59, +3.56] |
| Qwen 0.045 | Qwen S-only ontology | -0.47 [-1.84, +0.88] | -5.49 [-8.71, -2.27] | +1.08 [-0.09, +2.29] | +5.49 [+2.27, +8.71] | +1.14 [-0.75, +3.11] | -0.58 [-1.18, +0.00] |
| MedGemma 0.005 | MedGemma S-only | -5.08 [-7.04, -3.14] | -1.24 [-9.64, +7.05] | -2.52 [-4.13, -0.97] | +1.24 [-7.05, +9.64] | +11.44 [+9.63, +13.24] | +8.71 [+7.78, +9.62] |
| MedGemma 0.005 | MedGemma Outcome | +3.16 [+0.85, +5.38] | +1.70 [-6.45, +9.78] | +3.46 [+1.59, +5.32] | -1.70 [-9.78, +6.45] | +0.29 [-2.64, +3.14] | +1.50 [+0.19, +2.83] |
| MedGemma 0.005 | MedGemma S-only ontology | -1.90 [-3.35, -0.47] | -6.33 [-10.79, -1.82] | -0.20 [-1.27, +0.85] | +6.33 [+1.82, +10.79] | +0.43 [-0.91, +1.78] | -1.60 [-2.37, -0.85] |
| Qwen 0.090 | Qwen S-only | +6.17 [+1.12, +11.63] | -6.95 [-12.86, -0.96] | +12.96 [+5.16, +21.12] | +6.95 [+0.96, +12.86] | +0.43 [-2.08, +3.04] | +38.19 [+36.93, +39.42] |
| Qwen 0.090 | Qwen Outcome | +2.78 [+0.25, +5.32] | +5.30 [-0.99, +11.57] | +0.02 [-2.35, +2.39] | -5.30 [-11.57, +0.99] | -17.74 [-20.64, -14.93] | +7.60 [+6.25, +8.98] |
| Qwen 0.090 | Qwen S-only ontology | +1.13 [-0.66, +2.89] | -2.18 [-7.79, +3.42] | +1.08 [-0.66, +2.80] | +2.18 [-3.42, +7.79] | -11.02 [-13.31, -8.74] | +4.45 [+3.48, +5.46] |
| MedGemma 0.002 | MedGemma S-only | -5.38 [-7.23, -3.56] | -3.63 [-11.92, +4.63] | -2.58 [-4.18, -0.99] | +3.63 [-4.63, +11.92] | +10.30 [+8.45, +12.15] | +9.24 [+8.41, +10.05] |
| MedGemma 0.002 | MedGemma Outcome | +2.85 [+0.51, +5.13] | -0.69 [-8.31, +6.86] | +3.40 [+1.38, +5.44] | +0.69 [-6.86, +8.31] | -0.86 [-3.62, +1.91] | +2.03 [+0.77, +3.31] |
| MedGemma 0.002 | MedGemma S-only ontology | -2.21 [-3.41, -1.03] | -8.71 [-13.00, -4.51] | -0.25 [-1.02, +0.50] | +8.71 [+4.51, +13.00] | -0.72 [-2.03, +0.58] | -1.06 [-1.70, -0.48] |

| Left | Right | Shared position | N | Left % | Right % | Difference |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen 0.045 | Qwen S-only | Precision | 221 | 75.57 [69.65, 81.12] | 75.11 [68.92, 80.82] | +0.45 [-4.55, +5.56] |
| Qwen 0.045 | Qwen S-only | Sensitivity | 126 | 87.30 [80.83, 93.02] | 73.02 [63.71, 81.30] | +14.29 [+8.20, +21.05] |
| Qwen 0.045 | Qwen S-only | Specificity | 95 | 60.00 [49.04, 70.59] | 77.89 [68.82, 86.00] | -17.89 [-26.15, -10.10] |
| Qwen 0.045 | Qwen Outcome | Precision | 1052 | 80.51 [78.03, 82.87] | 80.23 [77.76, 82.58] | +0.29 [-1.68, +2.18] |
| Qwen 0.045 | Qwen Outcome | Sensitivity | 306 | 54.90 [48.71, 61.23] | 63.73 [57.70, 69.70] | -8.82 [-13.77, -4.08] |
| Qwen 0.045 | Qwen Outcome | Specificity | 746 | 91.02 [88.77, 93.04] | 87.00 [84.55, 89.32] | +4.02 [+2.28, +5.79] |
| Qwen 0.045 | Qwen S-only ontology | Precision | 1123 | 80.05 [77.61, 82.35] | 80.59 [78.26, 82.82] | -0.53 [-1.79, +0.71] |
| Qwen 0.045 | Qwen S-only ontology | Sensitivity | 329 | 52.89 [47.00, 58.91] | 48.63 [42.90, 54.52] | +4.26 [+0.85, +7.98] |
| Qwen 0.045 | Qwen S-only ontology | Specificity | 794 | 91.31 [89.16, 93.26] | 93.83 [92.17, 95.35] | -2.52 [-3.68, -1.49] |
| MedGemma 0.005 | MedGemma S-only | Precision | 800 | 87.75 [85.29, 90.09] | 88.62 [86.27, 90.88] | -0.88 [-2.11, +0.25] |
| MedGemma 0.005 | MedGemma S-only | Sensitivity | 108 | 49.07 [38.89, 59.38] | 41.67 [32.29, 51.49] | +7.41 [+2.78, +12.73] |
| MedGemma 0.005 | MedGemma S-only | Specificity | 692 | 93.79 [92.02, 95.47] | 95.95 [94.50, 97.29] | -2.17 [-3.30, -1.15] |
| MedGemma 0.005 | MedGemma Outcome | Precision | 719 | 83.73 [81.28, 86.15] | 85.81 [83.43, 88.12] | -2.09 [-3.56, -0.69] |
| MedGemma 0.005 | MedGemma Outcome | Sensitivity | 131 | 37.40 [29.93, 45.24] | 36.64 [29.32, 44.44] | +0.76 [-4.69, +6.16] |
| MedGemma 0.005 | MedGemma Outcome | Specificity | 588 | 94.05 [92.20, 95.77] | 96.77 [95.35, 98.06] | -2.72 [-4.12, -1.39] |
| MedGemma 0.005 | MedGemma S-only ontology | Precision | 1059 | 84.23 [82.05, 86.40] | 85.46 [83.35, 87.55] | -1.23 [-2.37, -0.09] |
| MedGemma 0.005 | MedGemma S-only ontology | Sensitivity | 207 | 53.62 [46.67, 60.47] | 55.07 [48.09, 62.09] | -1.45 [-4.95, +1.93] |
| MedGemma 0.005 | MedGemma S-only ontology | Specificity | 852 | 91.67 [89.78, 93.48] | 92.84 [91.18, 94.44] | -1.17 [-2.35, +0.00] |
| Qwen 0.090 | Qwen S-only | Precision | 180 | 70.56 [63.83, 77.14] | 71.67 [64.83, 78.24] | -1.11 [-5.71, +3.47] |
| Qwen 0.090 | Qwen S-only | Sensitivity | 95 | 63.16 [52.43, 73.68] | 66.32 [55.56, 76.53] | -3.16 [-10.53, +4.17] |
| Qwen 0.090 | Qwen S-only | Specificity | 85 | 78.82 [70.30, 86.84] | 77.65 [68.54, 85.88] | +1.18 [-3.80, +6.49] |
| Qwen 0.090 | Qwen Outcome | Precision | 871 | 80.14 [77.55, 82.67] | 81.40 [78.89, 83.83] | -1.26 [-3.78, +1.25] |
| Qwen 0.090 | Qwen Outcome | Sensitivity | 229 | 37.99 [31.40, 44.86] | 65.07 [58.41, 71.69] | -27.07 [-33.33, -21.03] |
| Qwen 0.090 | Qwen Outcome | Specificity | 642 | 95.17 [93.50, 96.77] | 87.23 [84.63, 89.64] | +7.94 [+5.80, +10.28] |
| Qwen 0.090 | Qwen S-only ontology | Precision | 938 | 79.64 [77.04, 82.15] | 81.56 [79.28, 83.82] | -1.92 [-3.50, -0.42] |
| Qwen 0.090 | Qwen S-only ontology | Sensitivity | 253 | 37.15 [30.77, 43.78] | 47.43 [41.37, 53.75] | -10.28 [-14.64, -5.98] |
| Qwen 0.090 | Qwen S-only ontology | Specificity | 685 | 95.33 [93.68, 96.88] | 94.16 [92.44, 95.75] | +1.17 [-0.15, +2.54] |
| MedGemma 0.002 | MedGemma S-only | Precision | 801 | 88.39 [86.03, 90.66] | 88.64 [86.29, 90.90] | -0.25 [-1.25, +0.75] |
| MedGemma 0.002 | MedGemma S-only | Sensitivity | 109 | 49.54 [39.69, 59.62] | 42.20 [32.71, 52.08] | +7.34 [+2.80, +12.50] |
| MedGemma 0.002 | MedGemma S-only | Specificity | 692 | 94.51 [92.81, 96.10] | 95.95 [94.50, 97.29] | -1.45 [-2.33, -0.70] |
| MedGemma 0.002 | MedGemma Outcome | Precision | 680 | 81.91 [79.33, 84.48] | 84.85 [82.31, 87.35] | -2.94 [-4.87, -1.03] |
| MedGemma 0.002 | MedGemma Outcome | Sensitivity | 130 | 49.23 [41.94, 56.74] | 42.31 [34.92, 50.00] | +6.92 [+0.83, +13.18] |
| MedGemma 0.002 | MedGemma Outcome | Specificity | 550 | 89.64 [87.43, 91.87] | 94.91 [93.15, 96.53] | -5.27 [-7.13, -3.55] |
| MedGemma 0.002 | MedGemma S-only ontology | Precision | 1100 | 83.73 [81.58, 85.87] | 84.73 [82.59, 86.87] | -1.00 [-1.92, -0.18] |
| MedGemma 0.002 | MedGemma S-only ontology | Sensitivity | 203 | 49.75 [42.63, 56.93] | 47.78 [40.58, 55.03] | +1.97 [+0.00, +4.41] |
| MedGemma 0.002 | MedGemma S-only ontology | Specificity | 897 | 91.42 [89.62, 93.13] | 93.09 [91.50, 94.64] | -1.67 [-2.66, -0.79] |

### Polarity inversion with intact images

The text comparison changes observation polarity in the matched prefix. The image is fixed. Invalid paired completions cannot register a flip in the primary rate. We also show the rate restricted to two valid completions and the effect of wording alone. The correct subset conditions on the original free response. Neither flip frequency nor unchanged wording identifies whether an explanation is correct.

| Policy | Set | Flips | Inversion % | Valid pairs % | Wording % | Original answer recovered % |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen 0.045 | Eligible | 142/395 | 35.95 [31.14, 40.51] | 36.04 [31.38, 40.76] | 0.76 [0.00, 1.77] | 60.00 [55.19, 64.81] |
| Qwen 0.045 | Initially correct | 99/285 | 34.74 [29.12, 40.35] | 34.86 [29.43, 40.35] | 0.35 [0.00, 1.05] | 65.61 [60.70, 70.53] |
| Qwen 0.090 | Eligible | 0/395 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 13.73 [10.85, 16.79] |
| Qwen 0.090 | Initially correct | 0/282 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 8.87 [8.87, 8.87] |
| Qwen S-only | Eligible | 60/395 | 15.19 [11.65, 18.73] | 15.31 [11.79, 18.93] | 1.01 [0.25, 2.03] | 88.10 [84.81, 91.14] |
| Qwen S-only | Initially correct | 42/303 | 13.86 [10.23, 17.82] | 14.00 [10.26, 17.88] | 0.99 [0.00, 2.31] | 90.43 [87.13, 93.40] |
| Qwen Outcome | Eligible | 71/395 | 17.97 [14.43, 21.77] | 18.07 [14.43, 21.83] | 1.01 [0.25, 2.03] | 85.79 [82.28, 89.09] |
| Qwen Outcome | Initially correct | 42/296 | 14.19 [10.47, 18.24] | 14.29 [10.54, 18.31] | 1.01 [0.00, 2.36] | 89.86 [86.49, 92.91] |
| Qwen S-only ontology | Eligible | 197/395 | 49.87 [45.32, 54.68] | 50.00 [45.32, 54.71] | 1.01 [0.25, 2.03] | 85.57 [82.03, 88.86] |
| Qwen S-only ontology | Initially correct | 148/300 | 49.33 [44.67, 54.00] | 49.50 [44.82, 54.03] | 0.67 [0.00, 1.67] | 88.67 [85.00, 92.00] |
| MedGemma 0.005 | Eligible | 0/395 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 8.10 [5.82, 10.63] |
| MedGemma 0.005 | Initially correct | 0/274 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 6.20 [6.20, 6.20] |
| MedGemma 0.002 | Eligible | 0/395 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 11.65 [8.86, 14.43] |
| MedGemma 0.002 | Initially correct | 0/269 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 8.55 [8.55, 8.55] |
| MedGemma S-only | Eligible | 154/395 | 38.99 [34.43, 43.54] | 40.31 [35.70, 45.05] | 5.06 [3.04, 7.34] | 34.01 [29.87, 38.32] |
| MedGemma S-only | Initially correct | 116/276 | 42.03 [36.59, 47.10] | 43.45 [38.11, 48.68] | 5.80 [3.26, 8.70] | 31.88 [28.62, 35.14] |
| MedGemma Outcome | Eligible | 188/395 | 47.59 [43.04, 52.15] | 47.59 [43.04, 52.15] | 2.28 [1.01, 3.80] | 32.91 [28.61, 37.22] |
| MedGemma Outcome | Initially correct | 147/275 | 53.45 [48.36, 58.55] | 53.45 [48.36, 58.55] | 2.55 [1.09, 4.36] | 31.64 [28.72, 34.91] |
| MedGemma S-only ontology | Eligible | 141/395 | 35.70 [31.14, 40.25] | 35.79 [31.22, 40.36] | 2.03 [0.76, 3.54] | 32.41 [28.35, 36.46] |
| MedGemma S-only ontology | Initially correct | 111/279 | 39.78 [34.41, 44.80] | 39.93 [34.77, 45.13] | 1.43 [0.36, 2.87] | 29.03 [27.24, 30.82] |

| Left | Right | Both eligible | Inversion difference |
| --- | --- | ---: | ---: |
| Qwen 0.045 | Qwen S-only | 395 | +20.76 [+14.68, +26.58] |
| Qwen 0.045 | Qwen Outcome | 395 | +17.97 [+11.90, +24.05] |
| Qwen 0.045 | Qwen S-only ontology | 395 | -13.92 [-20.51, -7.34] |
| MedGemma 0.005 | MedGemma S-only | 395 | -38.99 [-43.54, -34.43] |
| MedGemma 0.005 | MedGemma Outcome | 395 | -47.59 [-52.15, -43.04] |
| MedGemma 0.005 | MedGemma S-only ontology | 395 | -35.70 [-40.25, -31.14] |
| Qwen 0.090 | Qwen S-only | 395 | -15.19 [-18.73, -11.65] |
| Qwen 0.090 | Qwen Outcome | 395 | -17.97 [-21.77, -14.43] |
| Qwen 0.090 | Qwen S-only ontology | 395 | -49.87 [-54.68, -45.32] |
| MedGemma 0.002 | MedGemma S-only | 395 | -38.99 [-43.54, -34.43] |
| MedGemma 0.002 | MedGemma Outcome | 395 | -47.59 [-52.15, -43.04] |
| MedGemma 0.002 | MedGemma S-only ontology | 395 | -35.70 [-40.25, -31.14] |

### Reciprocal visual crossover

The change in the probability of the gold diagnosis is the cited-edit drop minus the control-edit drop. The flip outcome analogously subtracts control flips. Each decoder receives both policies' fixed inputs. The mean decoder contrast compares two decoders on the same input. The source contrast averages the effect of exchanging those inputs within a decoder. Their sum equals the own diagonal. Interaction is the difference of the two fixed-input decoder contrasts. The first row per outcome uses jointly eligible cases that both policies originally classified correctly. The concordant subset additionally requires both cited and placebo instructions to agree with the checklist in each policy. Aggregation over all eligible pairs is separate.

| Left | Right | Set | Outcome | N | Own diagonal | Input source | Fixed-input decoder | Interaction |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen 0.045 | Qwen S-only | common_correct | drop | 268 | +14.56 [+10.81, +18.17] | +2.22 [-0.38, +4.76] | +12.34 [+9.83, +14.76] | +17.65 [+14.05, +21.43] |
| Qwen 0.045 | Qwen S-only | common_correct | flip | 268 | +0.00 [-7.84, +7.84] | -2.99 [-7.46, +1.31] | +2.99 [-3.17, +9.14] | +2.99 [-5.22, +11.19] |
| Qwen 0.045 | Qwen S-only | all_eligible | drop | 395 | +9.87 [+6.60, +13.08] | +1.08 [-1.12, +3.29] | +8.79 [+6.76, +10.75] | +13.51 [+10.50, +16.68] |
| Qwen 0.045 | Qwen S-only | all_eligible | flip | 395 | -2.53 [-9.11, +4.05] | -3.16 [-6.96, +0.63] | +0.63 [-4.30, +5.70] | +4.30 [-2.53, +11.39] |
| Qwen 0.045 | Qwen S-only | concordant | drop | 7 | +22.44 [+2.51, +38.61] | +6.51 [-0.11, +19.63] | +15.94 [+2.62, +27.19] | +3.47 [-0.18, +10.60] |
| Qwen 0.045 | Qwen S-only | concordant | flip | 7 | +42.86 [+14.29, +71.43] | +14.29 [+0.00, +42.86] | +28.57 [+0.00, +57.14] | +0.00 [+0.00, +0.00] |
| Qwen 0.045 | Qwen Outcome | common_correct | drop | 264 | +23.50 [+20.59, +26.47] | +9.21 [+6.90, +11.51] | +14.28 [+12.04, +16.50] | +12.47 [+9.39, +15.66] |
| Qwen 0.045 | Qwen Outcome | common_correct | flip | 264 | +8.71 [+1.52, +15.91] | +8.71 [+4.73, +12.50] | +0.00 [-5.87, +6.06] | +9.09 [+1.89, +16.67] |
| Qwen 0.045 | Qwen Outcome | all_eligible | drop | 395 | +15.77 [+13.22, +18.36] | +5.82 [+3.97, +7.73] | +9.95 [+8.13, +11.74] | +9.65 [+7.18, +12.16] |
| Qwen 0.045 | Qwen Outcome | all_eligible | flip | 395 | +6.58 [+0.51, +12.66] | +7.97 [+4.94, +11.14] | -1.39 [-6.84, +3.80] | +5.32 [-1.01, +11.65] |
| Qwen 0.045 | Qwen Outcome | concordant | drop | 136 | +20.86 [+17.40, +24.43] | +5.77 [+3.29, +8.31] | +15.09 [+12.19, +18.02] | +8.72 [+4.69, +12.99] |
| Qwen 0.045 | Qwen Outcome | concordant | flip | 136 | -2.94 [-12.50, +5.88] | +3.68 [+0.00, +7.35] | -6.62 [-15.44, +1.84] | +7.35 [+0.00, +14.71] |
| Qwen 0.045 | Qwen S-only ontology | common_correct | drop | 272 | +25.06 [+22.56, +27.63] | +6.54 [+4.67, +8.49] | +18.52 [+16.53, +20.56] | +4.51 [+1.93, +7.15] |
| Qwen 0.045 | Qwen S-only ontology | common_correct | flip | 272 | +8.82 [+1.84, +15.81] | +4.96 [+2.21, +7.90] | +3.86 [-2.21, +10.29] | +8.46 [+2.57, +14.71] |
| Qwen 0.045 | Qwen S-only ontology | all_eligible | drop | 395 | +17.37 [+14.98, +19.79] | +4.14 [+2.63, +5.74] | +13.23 [+11.38, +15.00] | +3.87 [+1.89, +5.87] |
| Qwen 0.045 | Qwen S-only ontology | all_eligible | flip | 395 | +7.09 [+1.27, +13.16] | +4.30 [+1.90, +6.84] | +2.78 [-2.41, +7.97] | +5.06 [+0.25, +10.13] |
| Qwen 0.045 | Qwen S-only ontology | concordant | drop | 155 | +23.35 [+20.32, +26.49] | +4.52 [+2.55, +6.67] | +18.83 [+16.28, +21.31] | +2.81 [-0.25, +6.07] |
| Qwen 0.045 | Qwen S-only ontology | concordant | flip | 155 | -0.65 [-9.68, +8.39] | +3.23 [+0.32, +6.13] | -3.87 [-11.94, +4.19] | +2.58 [-2.58, +7.74] |
| MedGemma 0.005 | MedGemma S-only | common_correct | drop | 262 | -5.19 [-7.73, -2.66] | -3.27 [-4.73, -1.85] | -1.92 [-4.31, +0.45] | +6.54 [+3.70, +9.46] |
| MedGemma 0.005 | MedGemma S-only | common_correct | flip | 262 | -7.63 [-11.83, -3.44] | +2.48 [+0.00, +4.96] | -10.11 [-13.93, -6.30] | -4.96 [-9.92, +0.00] |
| MedGemma 0.005 | MedGemma S-only | all_eligible | drop | 395 | -4.02 [-6.09, -1.98] | -3.29 [-4.57, -2.13] | -0.73 [-2.62, +1.13] | +6.59 [+4.25, +9.14] |
| MedGemma 0.005 | MedGemma S-only | all_eligible | flip | 395 | -6.33 [-9.62, -3.04] | +2.41 [+0.63, +4.18] | -8.73 [-11.77, -5.70] | -4.81 [-8.35, -1.27] |
| MedGemma 0.005 | MedGemma S-only | concordant | drop | 169 | -5.82 [-9.40, -2.34] | -3.92 [-5.94, -1.97] | -1.90 [-5.24, +1.29] | +7.83 [+3.93, +11.87] |
| MedGemma 0.005 | MedGemma S-only | concordant | flip | 169 | -9.47 [-15.38, -3.55] | +3.25 [+0.00, +6.80] | -12.72 [-18.05, -7.40] | -6.51 [-13.61, +0.00] |
| MedGemma 0.005 | MedGemma Outcome | common_correct | drop | 261 | +3.14 [+0.96, +5.39] | +2.68 [+0.93, +4.47] | +0.46 [-1.47, +2.45] | -5.36 [-8.93, -1.87] |
| MedGemma 0.005 | MedGemma Outcome | common_correct | flip | 261 | +3.07 [-0.38, +6.51] | +5.94 [+3.45, +8.43] | -2.87 [-5.75, -0.19] | -11.88 [-16.86, -6.90] |
| MedGemma 0.005 | MedGemma Outcome | all_eligible | drop | 395 | +2.14 [+0.19, +4.11] | +1.34 [-0.01, +2.65] | +0.79 [-0.94, +2.53] | -2.69 [-5.31, +0.02] |
| MedGemma 0.005 | MedGemma Outcome | all_eligible | flip | 395 | +0.76 [-2.28, +3.80] | +4.18 [+2.41, +6.08] | -3.42 [-5.95, -0.89] | -8.35 [-12.15, -4.81] |
| MedGemma 0.005 | MedGemma Outcome | concordant | drop | 134 | +4.44 [+1.36, +7.72] | +2.70 [-0.27, +5.77] | +1.74 [-1.18, +4.60] | -5.39 [-11.55, +0.53] |
| MedGemma 0.005 | MedGemma Outcome | concordant | flip | 134 | +3.73 [-1.49, +8.96] | +7.09 [+2.99, +11.19] | -3.36 [-7.84, +1.12] | -14.18 [-22.39, -5.97] |
| MedGemma 0.005 | MedGemma S-only ontology | common_correct | drop | 261 | +0.61 [-2.58, +3.71] | -0.18 [-0.98, +0.52] | +0.79 [-2.32, +3.84] | +0.36 [-1.03, +1.96] |
| MedGemma 0.005 | MedGemma S-only ontology | common_correct | flip | 261 | -14.94 [-19.92, -10.34] | +0.96 [-0.19, +2.30] | -15.90 [-20.69, -11.30] | -1.92 [-4.60, +0.38] |
| MedGemma 0.005 | MedGemma S-only ontology | all_eligible | drop | 395 | +1.91 [-0.57, +4.38] | -0.28 [-0.95, +0.29] | +2.19 [-0.19, +4.56] | +0.57 [-0.57, +1.90] |
| MedGemma 0.005 | MedGemma S-only ontology | all_eligible | flip | 395 | -11.90 [-15.70, -8.10] | +1.14 [+0.25, +2.28] | -13.04 [-16.71, -9.62] | -2.28 [-4.56, -0.51] |
| MedGemma 0.005 | MedGemma S-only ontology | concordant | drop | 182 | +0.93 [-3.17, +4.98] | -0.28 [-1.41, +0.70] | +1.21 [-2.63, +5.09] | +0.56 [-1.40, +2.83] |
| MedGemma 0.005 | MedGemma S-only ontology | concordant | flip | 182 | -17.58 [-24.18, -10.99] | +1.10 [-0.55, +3.02] | -18.68 [-25.00, -12.64] | -2.20 [-6.04, +1.10] |
| Qwen 0.090 | Qwen S-only | common_correct | drop | 271 | -10.83 [-13.98, -7.63] | -4.73 [-6.59, -2.83] | -6.11 [-8.23, -3.98] | +9.46 [+5.67, +13.19] |
| Qwen 0.090 | Qwen S-only | common_correct | flip | 271 | -9.96 [-14.39, -5.54] | -2.58 [-5.17, +0.00] | -7.38 [-10.52, -4.24] | +5.17 [+0.00, +10.33] |
| Qwen 0.090 | Qwen S-only | all_eligible | drop | 395 | -5.79 [-8.45, -3.23] | -2.86 [-4.39, -1.36] | -2.92 [-4.70, -1.18] | +5.73 [+2.73, +8.78] |
| Qwen 0.090 | Qwen S-only | all_eligible | flip | 395 | -8.10 [-12.15, -4.05] | -2.15 [-4.56, +0.25] | -5.95 [-8.73, -3.16] | +4.30 [-0.51, +9.11] |
| Qwen 0.090 | Qwen S-only | concordant | drop | 6 | +10.14 [+9.48, +10.79] | +7.42 [+2.79, +16.68] | +2.72 [-6.79, +8.00] | -14.83 [-33.35, -5.58] |
| Qwen 0.090 | Qwen S-only | concordant | flip | 6 | +16.67 [+16.67, +16.67] | +16.67 [+8.33, +33.33] | +0.00 [-16.67, +8.33] | -33.33 [-66.67, -16.67] |
| Qwen 0.090 | Qwen Outcome | common_correct | drop | 266 | +0.32 [-1.95, +2.56] | +0.93 [-0.40, +2.29] | -0.62 [-2.44, +1.19] | -1.87 [-4.58, +0.80] |
| Qwen 0.090 | Qwen Outcome | common_correct | flip | 266 | -1.88 [-5.26, +1.88] | +1.88 [-0.19, +3.95] | -3.76 [-6.77, -0.75] | -3.76 [-7.89, +0.38] |
| Qwen 0.090 | Qwen Outcome | all_eligible | drop | 395 | +0.11 [-1.87, +2.09] | +0.48 [-0.68, +1.64] | -0.37 [-1.92, +1.16] | -0.95 [-3.29, +1.37] |
| Qwen 0.090 | Qwen Outcome | all_eligible | flip | 395 | +1.01 [-2.53, +4.56] | +3.04 [+1.14, +4.94] | -2.03 [-5.06, +1.01] | -6.08 [-9.87, -2.28] |
| Qwen 0.090 | Qwen Outcome | concordant | drop | 127 | -1.60 [-4.50, +0.97] | +0.04 [-1.48, +1.55] | -1.64 [-3.99, +0.49] | -0.08 [-3.10, +2.96] |
| Qwen 0.090 | Qwen Outcome | concordant | flip | 127 | -5.51 [-9.45, -2.36] | -0.39 [-1.97, +1.18] | -5.12 [-8.66, -1.97] | +0.79 [-2.36, +3.94] |
| Qwen 0.090 | Qwen S-only ontology | common_correct | drop | 265 | +2.92 [+0.72, +5.16] | +2.03 [+0.93, +3.16] | +0.89 [-1.01, +2.81] | -4.05 [-6.31, -1.86] |
| Qwen 0.090 | Qwen S-only ontology | common_correct | flip | 265 | +1.13 [-2.64, +4.91] | +0.94 [-0.75, +2.64] | +0.19 [-3.02, +3.40] | -1.89 [-5.28, +1.51] |
| Qwen 0.090 | Qwen S-only ontology | all_eligible | drop | 395 | +1.71 [-0.12, +3.54] | +0.80 [-0.15, +1.76] | +0.91 [-0.60, +2.40] | -1.60 [-3.51, +0.29] |
| Qwen 0.090 | Qwen S-only ontology | all_eligible | flip | 395 | +1.52 [-1.52, +4.56] | +1.52 [+0.00, +3.16] | +0.00 [-2.66, +2.66] | -3.04 [-6.33, +0.00] |
| Qwen 0.090 | Qwen S-only ontology | concordant | drop | 150 | +2.72 [+0.38, +5.10] | +1.21 [+0.34, +2.22] | +1.51 [-0.84, +3.87] | -2.42 [-4.44, -0.69] |
| Qwen 0.090 | Qwen S-only ontology | concordant | flip | 150 | +0.67 [-3.33, +4.67] | +1.00 [+0.00, +2.33] | -0.33 [-4.00, +3.33] | -2.00 [-4.67, +0.00] |
| MedGemma 0.002 | MedGemma S-only | common_correct | drop | 261 | -5.48 [-7.90, -3.10] | -0.24 [-0.99, +0.46] | -5.24 [-7.71, -2.80] | +0.48 [-0.92, +1.97] |
| MedGemma 0.002 | MedGemma S-only | common_correct | flip | 261 | -7.28 [-11.49, -3.07] | +0.19 [-0.96, +1.34] | -7.47 [-11.88, -3.26] | -0.38 [-2.68, +1.92] |
| MedGemma 0.002 | MedGemma S-only | all_eligible | drop | 395 | -4.02 [-6.09, -1.98] | -0.65 [-1.34, +0.00] | -3.37 [-5.49, -1.27] | +1.29 [-0.00, +2.67] |
| MedGemma 0.002 | MedGemma S-only | all_eligible | flip | 395 | -6.33 [-9.62, -3.04] | +0.51 [-0.38, +1.39] | -6.84 [-10.25, -3.42] | -1.01 [-2.78, +0.76] |
| MedGemma 0.002 | MedGemma S-only | concordant | drop | 181 | -6.18 [-9.27, -3.09] | -0.20 [-1.21, +0.70] | -5.98 [-9.15, -2.78] | +0.40 [-1.39, +2.43] |
| MedGemma 0.002 | MedGemma S-only | concordant | flip | 181 | -8.29 [-13.81, -2.76] | -0.28 [-1.66, +1.10] | -8.01 [-13.54, -2.49] | +0.55 [-2.21, +3.31] |
| MedGemma 0.002 | MedGemma Outcome | common_correct | drop | 254 | +2.93 [+0.78, +5.14] | +4.38 [+2.68, +6.08] | -1.45 [-3.26, +0.31] | -8.76 [-12.16, -5.35] |
| MedGemma 0.002 | MedGemma Outcome | common_correct | flip | 254 | +2.76 [-0.79, +6.30] | +3.35 [+0.59, +6.10] | -0.59 [-2.95, +1.77] | -6.69 [-12.20, -1.18] |
| MedGemma 0.002 | MedGemma Outcome | all_eligible | drop | 395 | +2.14 [+0.19, +4.11] | +2.83 [+1.47, +4.22] | -0.70 [-2.34, +0.89] | -5.67 [-8.43, -2.95] |
| MedGemma 0.002 | MedGemma Outcome | all_eligible | flip | 395 | +0.76 [-2.28, +3.80] | +1.77 [-0.25, +3.92] | -1.01 [-3.16, +1.27] | -3.54 [-7.85, +0.51] |
| MedGemma 0.002 | MedGemma Outcome | concordant | drop | 135 | +4.43 [+1.37, +7.60] | +5.50 [+2.99, +8.13] | -1.07 [-3.56, +1.47] | -11.00 [-16.26, -5.98] |
| MedGemma 0.002 | MedGemma Outcome | concordant | flip | 135 | +2.22 [-2.96, +6.67] | +3.33 [-1.11, +7.41] | -1.11 [-4.44, +2.22] | -6.67 [-14.81, +2.22] |
| MedGemma 0.002 | MedGemma S-only ontology | common_correct | drop | 262 | +0.05 [-2.97, +3.03] | +2.49 [+1.23, +3.79] | -2.44 [-5.11, +0.14] | -4.97 [-7.58, -2.46] |
| MedGemma 0.002 | MedGemma S-only ontology | common_correct | flip | 262 | -14.12 [-19.08, -9.16] | -2.10 [-4.20, +0.00] | -12.02 [-16.22, -7.82] | +4.20 [+0.00, +8.40] |
| MedGemma 0.002 | MedGemma S-only ontology | all_eligible | drop | 395 | +1.91 [-0.57, +4.38] | +2.25 [+1.28, +3.30] | -0.34 [-2.58, +1.81] | -4.50 [-6.60, -2.56] |
| MedGemma 0.002 | MedGemma S-only ontology | all_eligible | flip | 395 | -11.90 [-15.70, -8.10] | -1.65 [-3.16, -0.13] | -10.25 [-13.54, -7.09] | +3.29 [+0.25, +6.33] |
| MedGemma 0.002 | MedGemma S-only ontology | concordant | drop | 172 | -0.14 [-4.32, +3.91] | +2.68 [+1.23, +4.30] | -2.82 [-6.53, +0.69] | -5.35 [-8.59, -2.47] |
| MedGemma 0.002 | MedGemma S-only ontology | concordant | flip | 172 | -18.02 [-25.00, -11.63] | -3.49 [-6.10, -0.58] | -14.53 [-20.35, -9.01] | +6.98 [+1.16, +12.21] |

Decoder is the first index. A is the left policy. The AA and BA cells use the same source. The AB and BB cells share the other source.

| A | B | Set | Outcome | N | AA | BA | AB | BB | Decoder on A | Decoder on B |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen 0.045 | Qwen S-only | common_correct | drop | 268 | +23.02 [+20.84, +25.23] | +1.86 [-0.57, +4.25] | +11.98 [+9.49, +14.40] | +8.46 [+5.57, +11.49] | +21.17 [+18.47, +23.84] | +3.52 [-0.03, +6.79] |
| Qwen 0.045 | Qwen S-only | common_correct | flip | 268 | +7.46 [+1.12, +13.81] | +2.99 [-0.38, +6.72] | +8.96 [+2.99, +14.93] | +7.46 [+3.36, +11.94] | +4.48 [-3.36, +11.94] | +1.49 [-5.60, +8.58] |
| Qwen 0.045 | Qwen S-only | all_eligible | drop | 395 | +15.66 [+13.70, +17.61] | +0.11 [-1.90, +2.15] | +7.82 [+5.95, +9.69] | +5.79 [+3.23, +8.45] | +15.55 [+13.27, +17.79] | +2.03 [-0.79, +4.73] |
| Qwen 0.045 | Qwen S-only | all_eligible | flip | 395 | +5.57 [+0.25, +10.89] | +2.78 [-0.25, +6.08] | +6.58 [+1.52, +11.65] | +8.10 [+4.05, +12.15] | +2.78 [-3.29, +8.86] | -1.52 [-7.59, +4.81] |
| Qwen 0.045 | Qwen S-only | concordant | drop | 7 | +14.94 [+8.88, +21.01] | -2.73 [-12.91, +16.20] | +6.70 [-10.00, +21.11] | -7.50 [-26.87, +16.20] | +17.67 [+2.53, +28.93] | +14.20 [+2.64, +26.00] |
| Qwen 0.045 | Qwen S-only | concordant | flip | 7 | +14.29 [+0.00, +28.57] | -14.29 [-42.86, +0.00] | +0.00 [-28.57, +28.57] | -28.57 [-42.86, +0.00] | +28.57 [+0.00, +57.14] | +28.57 [+0.00, +57.14] |
| Qwen 0.045 | Qwen Outcome | common_correct | drop | 264 | +23.25 [+21.07, +25.48] | +2.73 [+0.40, +5.03] | +7.80 [+4.95, +10.56] | -0.25 [-2.47, +1.99] | +20.52 [+17.94, +23.12] | +8.05 [+5.17, +10.93] |
| Qwen 0.045 | Qwen Outcome | common_correct | flip | 264 | +7.95 [+1.52, +14.39] | +3.41 [-0.38, +7.20] | -5.30 [-11.36, +0.76] | -0.76 [-4.55, +2.65] | +4.55 [-2.65, +11.74] | -4.55 [-11.36, +2.27] |
| Qwen 0.045 | Qwen Outcome | all_eligible | drop | 395 | +15.66 [+13.70, +17.61] | +0.89 [-0.97, +2.78] | +5.01 [+2.98, +6.97] | -0.11 [-2.09, +1.87] | +14.77 [+12.61, +16.86] | +5.12 [+2.82, +7.38] |
| Qwen 0.045 | Qwen Outcome | all_eligible | flip | 395 | +5.57 [+0.25, +10.89] | +4.30 [+0.76, +8.10] | -5.06 [-9.87, -0.25] | -1.01 [-4.56, +2.53] | +1.27 [-5.06, +7.34] | -4.05 [-10.13, +1.77] |
| Qwen 0.045 | Qwen Outcome | concordant | drop | 136 | +22.41 [+19.43, +25.53] | +2.96 [+0.79, +5.44] | +12.28 [+8.16, +16.25] | +1.54 [-0.94, +4.35] | +19.45 [+16.13, +22.82] | +10.73 [+6.87, +14.47] |
| Qwen 0.045 | Qwen Outcome | concordant | flip | 136 | +0.74 [-8.09, +8.82] | +3.68 [+0.74, +7.35] | -6.62 [-15.44, +2.21] | +3.68 [+0.00, +8.09] | -2.94 [-12.50, +5.88] | -10.29 [-19.85, -0.74] |
| Qwen 0.045 | Qwen S-only ontology | common_correct | drop | 272 | +22.47 [+20.30, +24.75] | +1.69 [-0.40, +3.89] | +13.67 [+11.29, +16.11] | -2.59 [-4.67, -0.52] | +20.78 [+18.46, +23.19] | +16.27 [+13.82, +18.71] |
| Qwen 0.045 | Qwen S-only ontology | common_correct | flip | 272 | +7.72 [+1.47, +14.34] | -0.37 [-3.68, +2.94] | -1.47 [-7.35, +4.78] | -1.10 [-4.78, +2.57] | +8.09 [+1.10, +15.44] | -0.37 [-6.99, +6.62] |
| Qwen 0.045 | Qwen S-only ontology | all_eligible | drop | 395 | +15.66 [+13.70, +17.61] | +0.50 [-1.25, +2.28] | +9.59 [+7.70, +11.40] | -1.71 [-3.54, +0.12] | +15.16 [+13.09, +17.16] | +11.30 [+9.16, +13.33] |
| Qwen 0.045 | Qwen S-only ontology | all_eligible | flip | 395 | +5.57 [+0.25, +10.89] | +0.25 [-2.78, +3.04] | -1.27 [-6.33, +3.80] | -1.52 [-4.56, +1.52] | +5.32 [-0.51, +11.14] | +0.25 [-5.32, +5.82] |
| Qwen 0.045 | Qwen S-only ontology | concordant | drop | 155 | +21.21 [+18.44, +24.17] | +0.97 [-1.45, +3.59] | +15.29 [+12.30, +18.02] | -2.14 [-4.44, +0.15] | +20.24 [+17.23, +23.23] | +17.43 [+14.41, +20.27] |
| Qwen 0.045 | Qwen S-only ontology | concordant | flip | 155 | -1.94 [-9.69, +6.45] | +0.65 [-3.23, +4.52] | -6.45 [-14.19, +1.29] | -1.29 [-5.16, +2.58] | -2.58 [-10.97, +6.45] | -5.16 [-13.55, +3.23] |
| MedGemma 0.005 | MedGemma S-only | common_correct | drop | 262 | -0.00 [-0.00, +0.00] | -1.34 [-4.37, +1.66] | +0.00 [+0.00, +0.00] | +5.19 [+2.66, +7.73] | +1.34 [-1.66, +4.37] | -5.19 [-7.73, -2.66] |
| MedGemma 0.005 | MedGemma S-only | common_correct | flip | 262 | +0.00 [+0.00, +0.00] | +12.60 [+8.02, +17.56] | +0.00 [+0.00, +0.00] | +7.63 [+3.44, +11.83] | -12.60 [-17.56, -8.02] | -7.63 [-11.83, -3.44] |
| MedGemma 0.005 | MedGemma S-only | all_eligible | drop | 395 | -0.00 [-0.00, +0.00] | -2.57 [-4.91, -0.16] | +0.00 [+0.00, +0.00] | +4.02 [+1.98, +6.09] | +2.57 [+0.16, +4.91] | -4.02 [-6.09, -1.98] |
| MedGemma 0.005 | MedGemma S-only | all_eligible | flip | 395 | +0.00 [+0.00, +0.00] | +11.14 [+7.59, +14.94] | +0.00 [+0.00, +0.00] | +6.33 [+3.04, +9.62] | -11.14 [-14.94, -7.59] | -6.33 [-9.62, -3.04] |
| MedGemma 0.005 | MedGemma S-only | concordant | drop | 169 | -0.00 [-0.00, +0.00] | -2.01 [-6.12, +2.00] | +0.00 [-0.00, +0.00] | +5.82 [+2.34, +9.40] | +2.01 [-2.00, +6.12] | -5.82 [-9.40, -2.34] |
| MedGemma 0.005 | MedGemma S-only | concordant | flip | 169 | +0.00 [+0.00, +0.00] | +15.98 [+9.47, +22.49] | +0.00 [+0.00, +0.00] | +9.47 [+3.55, +15.38] | -15.98 [-22.49, -9.47] | -9.47 [-15.38, -3.55] |
| MedGemma 0.005 | MedGemma Outcome | common_correct | drop | 261 | -0.00 [-0.00, +0.00] | +2.22 [-0.81, +5.21] | +0.00 [-0.00, +0.00] | -3.14 [-5.39, -0.96] | -2.22 [-5.21, +0.81] | +3.14 [+0.96, +5.39] |
| MedGemma 0.005 | MedGemma Outcome | common_correct | flip | 261 | +0.00 [+0.00, +0.00] | +8.81 [+4.60, +13.03] | +0.00 [+0.00, +0.00] | -3.07 [-6.51, +0.38] | -8.81 [-13.03, -4.60] | +3.07 [-0.38, +6.51] |
| MedGemma 0.005 | MedGemma Outcome | all_eligible | drop | 395 | -0.00 [-0.00, +0.00] | +0.55 [-1.80, +2.94] | +0.00 [-0.00, +0.00] | -2.14 [-4.11, -0.19] | -0.55 [-2.94, +1.80] | +2.14 [+0.19, +4.11] |
| MedGemma 0.005 | MedGemma Outcome | all_eligible | flip | 395 | +0.00 [+0.00, +0.00] | +7.59 [+4.30, +10.89] | +0.00 [+0.00, +0.00] | -0.76 [-3.80, +2.28] | -7.59 [-10.89, -4.30] | +0.76 [-2.28, +3.80] |
| MedGemma 0.005 | MedGemma Outcome | concordant | drop | 134 | -0.00 [-0.00, +0.00] | +0.96 [-3.86, +5.88] | -0.00 [-0.00, +0.00] | -4.44 [-7.72, -1.36] | -0.96 [-5.88, +3.86] | +4.44 [+1.36, +7.72] |
| MedGemma 0.005 | MedGemma Outcome | concordant | flip | 134 | +0.00 [+0.00, +0.00] | +10.45 [+3.73, +17.16] | +0.00 [+0.00, +0.00] | -3.73 [-8.96, +1.49] | -10.45 [-17.16, -3.73] | +3.73 [-1.49, +8.96] |
| MedGemma 0.005 | MedGemma S-only ontology | common_correct | drop | 261 | -0.00 [-0.00, +0.00] | -0.97 [-4.12, +2.23] | -0.00 [-0.00, +0.00] | -0.61 [-3.71, +2.58] | +0.97 [-2.23, +4.12] | +0.61 [-2.58, +3.71] |
| MedGemma 0.005 | MedGemma S-only ontology | common_correct | flip | 261 | +0.00 [+0.00, +0.00] | +16.86 [+12.26, +21.84] | +0.00 [+0.00, +0.00] | +14.94 [+10.34, +19.92] | -16.86 [-21.84, -12.26] | -14.94 [-19.92, -10.34] |
| MedGemma 0.005 | MedGemma S-only ontology | all_eligible | drop | 395 | -0.00 [-0.00, +0.00] | -2.48 [-4.93, -0.01] | -0.00 [-0.00, +0.00] | -1.91 [-4.38, +0.57] | +2.48 [+0.01, +4.93] | +1.91 [-0.57, +4.38] |
| MedGemma 0.005 | MedGemma S-only ontology | all_eligible | flip | 395 | +0.00 [+0.00, +0.00] | +14.18 [+10.63, +17.97] | +0.00 [+0.00, +0.00] | +11.90 [+8.10, +15.70] | -14.18 [-17.97, -10.63] | -11.90 [-15.70, -8.10] |
| MedGemma 0.005 | MedGemma S-only ontology | concordant | drop | 182 | -0.00 [-0.00, +0.00] | -1.49 [-5.54, +2.42] | -0.00 [-0.00, +0.00] | -0.93 [-4.98, +3.17] | +1.49 [-2.42, +5.54] | +0.93 [-3.17, +4.98] |
| MedGemma 0.005 | MedGemma S-only ontology | concordant | flip | 182 | +0.00 [+0.00, +0.00] | +19.78 [+13.74, +25.82] | +0.00 [+0.00, +0.00] | +17.58 [+10.99, +24.18] | -19.78 [-25.82, -13.74] | -17.58 [-24.18, -10.99] |
| Qwen 0.090 | Qwen S-only | common_correct | drop | 271 | +0.00 [+0.00, +0.00] | +1.38 [-0.98, +3.79] | -0.00 [-0.00, +0.00] | +10.83 [+7.63, +13.98] | -1.38 [-3.79, +0.98] | -10.84 [-13.98, -7.64] |
| Qwen 0.090 | Qwen S-only | common_correct | flip | 271 | +0.00 [+0.00, +0.00] | +4.80 [+1.11, +8.12] | +0.00 [+0.00, +0.00] | +9.96 [+5.54, +14.39] | -4.80 [-8.12, -1.11] | -9.96 [-14.39, -5.54] |
| Qwen 0.090 | Qwen S-only | all_eligible | drop | 395 | +0.00 [+0.00, +0.00] | +0.06 [-1.94, +2.05] | -0.00 [-0.00, +0.00] | +5.79 [+3.23, +8.45] | -0.06 [-2.05, +1.94] | -5.79 [-8.45, -3.23] |
| Qwen 0.090 | Qwen S-only | all_eligible | flip | 395 | +0.00 [+0.00, +0.00] | +3.80 [+0.51, +7.09] | +0.00 [+0.00, +0.00] | +8.10 [+4.05, +12.15] | -3.80 [-7.09, -0.51] | -8.10 [-12.15, -4.05] |
| Qwen 0.090 | Qwen S-only | concordant | drop | 6 | +0.00 [+0.00, +0.00] | +4.70 [-5.22, +23.46] | +0.00 [+0.00, +0.00] | -10.14 [-10.79, -9.48] | -4.70 [-23.46, +5.22] | +10.14 [+9.48, +10.79] |
| Qwen 0.090 | Qwen S-only | concordant | flip | 6 | +0.00 [+0.00, +0.00] | +16.67 [+0.00, +50.00] | +0.00 [+0.00, +0.00] | -16.67 [-16.67, -16.67] | -16.67 [-50.00, +0.00] | +16.67 [+16.67, +16.67] |
| Qwen 0.090 | Qwen Outcome | common_correct | drop | 266 | +0.00 [+0.00, +0.00] | +1.55 [-0.70, +3.89] | -0.00 [-0.00, +0.00] | -0.32 [-2.56, +1.95] | -1.55 [-3.89, +0.70] | +0.32 [-1.95, +2.56] |
| Qwen 0.090 | Qwen Outcome | common_correct | flip | 266 | +0.00 [+0.00, +0.00] | +5.64 [+1.88, +9.77] | +0.00 [+0.00, +0.00] | +1.88 [-1.88, +5.26] | -5.64 [-9.77, -1.88] | -1.88 [-5.26, +1.88] |
| Qwen 0.090 | Qwen Outcome | all_eligible | drop | 395 | +0.00 [+0.00, +0.00] | +0.84 [-1.03, +2.74] | -0.00 [-0.00, +0.00] | -0.11 [-2.09, +1.87] | -0.84 [-2.74, +1.03] | +0.11 [-1.87, +2.09] |
| Qwen 0.090 | Qwen Outcome | all_eligible | flip | 395 | +0.00 [+0.00, +0.00] | +5.06 [+1.52, +8.61] | +0.00 [+0.00, +0.00] | -1.01 [-4.56, +2.53] | -5.06 [-8.61, -1.52] | +1.01 [-2.53, +4.56] |
| Qwen 0.090 | Qwen Outcome | concordant | drop | 127 | +0.00 [+0.00, +0.00] | +1.68 [-0.85, +4.49] | -0.00 [-0.00, +0.00] | +1.60 [-0.97, +4.50] | -1.68 [-4.49, +0.85] | -1.60 [-4.50, +0.97] |
| Qwen 0.090 | Qwen Outcome | concordant | flip | 127 | +0.00 [+0.00, +0.00] | +4.72 [+1.57, +8.66] | +0.00 [+0.00, +0.00] | +5.51 [+2.36, +9.45] | -4.72 [-8.66, -1.57] | -5.51 [-9.45, -2.36] |
| Qwen 0.090 | Qwen S-only ontology | common_correct | drop | 265 | +0.00 [+0.00, +0.00] | +1.14 [-1.07, +3.37] | +0.00 [+0.00, +0.00] | -2.91 [-5.16, -0.72] | -1.14 [-3.37, +1.07] | +2.92 [+0.72, +5.16] |
| Qwen 0.090 | Qwen S-only ontology | common_correct | flip | 265 | +0.00 [+0.00, +0.00] | +0.75 [-2.64, +4.15] | +0.00 [+0.00, +0.00] | -1.13 [-4.91, +2.64] | -0.75 [-4.15, +2.64] | +1.13 [-2.64, +4.91] |
| Qwen 0.090 | Qwen S-only ontology | all_eligible | drop | 395 | +0.00 [+0.00, +0.00] | -0.10 [-1.81, +1.59] | +0.00 [+0.00, +0.00] | -1.71 [-3.54, +0.12] | +0.10 [-1.59, +1.81] | +1.71 [-0.12, +3.54] |
| Qwen 0.090 | Qwen S-only ontology | all_eligible | flip | 395 | +0.00 [+0.00, +0.00] | +1.52 [-1.52, +4.56] | +0.00 [+0.00, +0.00] | -1.52 [-4.56, +1.52] | -1.52 [-4.56, +1.52] | +1.52 [-1.52, +4.56] |
| Qwen 0.090 | Qwen S-only ontology | concordant | drop | 150 | +0.00 [+0.00, +0.00] | -0.30 [-2.92, +2.45] | +0.00 [-0.00, +0.00] | -2.72 [-5.10, -0.38] | +0.30 [-2.45, +2.92] | +2.72 [+0.38, +5.10] |
| Qwen 0.090 | Qwen S-only ontology | concordant | flip | 150 | +0.00 [+0.00, +0.00] | +1.33 [-2.67, +5.33] | +0.00 [+0.00, +0.00] | -0.67 [-4.67, +3.33] | -1.33 [-5.33, +2.67] | +0.67 [-3.33, +4.67] |
| MedGemma 0.002 | MedGemma S-only | common_correct | drop | 261 | -0.00 [-0.00, +0.00] | +5.00 [+2.32, +7.75] | -0.00 [-0.00, +0.00] | +5.48 [+3.10, +7.90] | -5.00 [-7.75, -2.32] | -5.48 [-7.90, -3.10] |
| MedGemma 0.002 | MedGemma S-only | common_correct | flip | 261 | +0.00 [+0.00, +0.00] | +7.66 [+3.07, +12.26] | +0.00 [+0.00, +0.00] | +7.28 [+3.07, +11.49] | -7.66 [-12.26, -3.07] | -7.28 [-11.49, -3.07] |
| MedGemma 0.002 | MedGemma S-only | all_eligible | drop | 395 | -0.00 [-0.00, +0.00] | +2.73 [+0.37, +5.13] | -0.00 [-0.00, +0.00] | +4.02 [+1.98, +6.09] | -2.73 [-5.13, -0.37] | -4.02 [-6.09, -1.98] |
| MedGemma 0.002 | MedGemma S-only | all_eligible | flip | 395 | +0.00 [+0.00, +0.00] | +7.34 [+3.80, +10.89] | +0.00 [+0.00, +0.00] | +6.33 [+3.04, +9.62] | -7.34 [-10.89, -3.80] | -6.33 [-9.62, -3.04] |
| MedGemma 0.002 | MedGemma S-only | concordant | drop | 181 | -0.00 [-0.00, +0.00] | +5.78 [+2.15, +9.27] | -0.00 [-0.00, +0.00] | +6.18 [+3.09, +9.27] | -5.78 [-9.27, -2.15] | -6.18 [-9.27, -3.09] |
| MedGemma 0.002 | MedGemma S-only | concordant | flip | 181 | +0.00 [+0.00, +0.00] | +7.73 [+1.66, +13.81] | +0.00 [+0.00, +0.00] | +8.29 [+2.76, +13.81] | -7.73 [-13.81, -1.66] | -8.29 [-13.81, -2.76] |
| MedGemma 0.002 | MedGemma Outcome | common_correct | drop | 254 | -0.00 [-0.00, +0.00] | +5.82 [+3.15, +8.63] | +0.00 [-0.00, +0.00] | -2.93 [-5.14, -0.78] | -5.82 [-8.63, -3.15] | +2.93 [+0.78, +5.14] |
| MedGemma 0.002 | MedGemma Outcome | common_correct | flip | 254 | +0.00 [+0.00, +0.00] | +3.94 [+0.00, +7.87] | +0.00 [+0.00, +0.00] | -2.76 [-6.30, +0.79] | -3.94 [-7.87, +0.00] | +2.76 [-0.79, +6.30] |
| MedGemma 0.002 | MedGemma Outcome | all_eligible | drop | 395 | -0.00 [-0.00, +0.00] | +3.53 [+1.26, +5.82] | -0.00 [-0.00, +0.00] | -2.14 [-4.11, -0.19] | -3.53 [-5.82, -1.26] | +2.14 [+0.19, +4.11] |
| MedGemma 0.002 | MedGemma Outcome | all_eligible | flip | 395 | +0.00 [+0.00, +0.00] | +2.78 [-0.25, +5.82] | +0.00 [+0.00, +0.00] | -0.76 [-3.80, +2.28] | -2.78 [-5.82, +0.25] | +0.76 [-2.28, +3.80] |
| MedGemma 0.002 | MedGemma Outcome | concordant | drop | 135 | +0.00 [-0.00, +0.00] | +6.57 [+2.59, +10.59] | -0.00 [-0.00, +0.00] | -4.43 [-7.60, -1.37] | -6.57 [-10.59, -2.59] | +4.43 [+1.37, +7.60] |
| MedGemma 0.002 | MedGemma Outcome | concordant | flip | 135 | +0.00 [+0.00, +0.00] | +4.44 [-1.48, +10.37] | +0.00 [+0.00, +0.00] | -2.22 [-6.67, +2.96] | -4.44 [-10.37, +1.48] | +2.22 [-2.96, +6.67] |
| MedGemma 0.002 | MedGemma S-only ontology | common_correct | drop | 262 | -0.00 [-0.00, +0.00] | +4.93 [+2.16, +7.83] | -0.00 [-0.00, +0.00] | -0.05 [-3.03, +2.97] | -4.93 [-7.83, -2.16] | +0.05 [-2.97, +3.03] |
| MedGemma 0.002 | MedGemma S-only ontology | common_correct | flip | 262 | +0.00 [+0.00, +0.00] | +9.92 [+5.34, +14.50] | +0.00 [+0.00, +0.00] | +14.12 [+9.16, +19.08] | -9.92 [-14.50, -5.34] | -14.12 [-19.08, -9.16] |
| MedGemma 0.002 | MedGemma S-only ontology | all_eligible | drop | 395 | -0.00 [-0.00, +0.00] | +2.59 [+0.26, +4.98] | -0.00 [-0.00, +0.00] | -1.91 [-4.38, +0.57] | -2.59 [-4.98, -0.26] | +1.91 [-0.57, +4.38] |
| MedGemma 0.002 | MedGemma S-only ontology | all_eligible | flip | 395 | +0.00 [+0.00, +0.00] | +8.61 [+5.06, +12.15] | +0.00 [+0.00, +0.00] | +11.90 [+8.10, +15.70] | -8.61 [-12.15, -5.06] | -11.90 [-15.70, -8.10] |
| MedGemma 0.002 | MedGemma S-only ontology | concordant | drop | 172 | -0.00 [-0.00, +0.00] | +5.49 [+1.80, +9.14] | -0.00 [-0.00, +0.00] | +0.14 [-3.91, +4.32] | -5.49 [-9.14, -1.80] | -0.14 [-4.32, +3.91] |
| MedGemma 0.002 | MedGemma S-only ontology | concordant | flip | 172 | +0.00 [+0.00, +0.00] | +11.05 [+5.23, +16.86] | +0.00 [+0.00, +0.00] | +18.02 [+11.63, +25.00] | -11.05 [-16.86, -5.23] | -18.02 [-25.00, -11.63] |

The own-policy pass and repeated diagonal are separate measurements. The last column describes the fixed-input decoder interval in the crossover, even when the own diagonal has a different sign.

| Left | Right | Outcome | N | Own pass | Repeated diagonal | Repeat minus own | Decoder interval |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen 0.045 | Qwen S-only | drop | 268 | +14.55 [+10.80, +18.16] | +14.56 [+10.81, +18.17] | +0.01 | above zero |
| Qwen 0.045 | Qwen S-only | flip | 268 | +0.00 [-7.84, +7.84] | +0.00 [-7.84, +7.84] | +0.00 | includes zero |
| Qwen 0.045 | Qwen Outcome | drop | 264 | +23.50 [+20.59, +26.47] | +23.50 [+20.59, +26.47] | +0.00 | above zero |
| Qwen 0.045 | Qwen Outcome | flip | 264 | +8.71 [+1.52, +15.91] | +8.71 [+1.52, +15.91] | +0.00 | includes zero |
| Qwen 0.045 | Qwen S-only ontology | drop | 272 | +25.06 [+22.56, +27.63] | +25.06 [+22.56, +27.63] | +0.00 | above zero |
| Qwen 0.045 | Qwen S-only ontology | flip | 272 | +8.82 [+1.84, +15.81] | +8.82 [+1.84, +15.81] | +0.00 | includes zero |
| MedGemma 0.005 | MedGemma S-only | drop | 262 | -5.19 [-7.73, -2.66] | -5.19 [-7.73, -2.66] | +0.00 | includes zero |
| MedGemma 0.005 | MedGemma S-only | flip | 262 | -7.63 [-11.83, -3.44] | -7.63 [-11.83, -3.44] | +0.00 | below zero |
| MedGemma 0.005 | MedGemma Outcome | drop | 261 | +3.14 [+0.96, +5.39] | +3.14 [+0.96, +5.39] | +0.00 | includes zero |
| MedGemma 0.005 | MedGemma Outcome | flip | 261 | +3.07 [-0.38, +6.51] | +3.07 [-0.38, +6.51] | +0.00 | below zero |
| MedGemma 0.005 | MedGemma S-only ontology | drop | 261 | +0.61 [-2.58, +3.71] | +0.61 [-2.58, +3.71] | +0.00 | includes zero |
| MedGemma 0.005 | MedGemma S-only ontology | flip | 261 | -14.94 [-19.92, -10.34] | -14.94 [-19.92, -10.34] | +0.00 | below zero |
| Qwen 0.090 | Qwen S-only | drop | 271 | -10.85 [-13.99, -7.65] | -10.83 [-13.98, -7.63] | +0.01 | below zero |
| Qwen 0.090 | Qwen S-only | flip | 271 | -9.96 [-14.39, -5.54] | -9.96 [-14.39, -5.54] | +0.00 | below zero |
| Qwen 0.090 | Qwen Outcome | drop | 266 | +0.32 [-1.95, +2.56] | +0.32 [-1.95, +2.56] | +0.00 | includes zero |
| Qwen 0.090 | Qwen Outcome | flip | 266 | -1.88 [-5.26, +1.88] | -1.88 [-5.26, +1.88] | +0.00 | below zero |
| Qwen 0.090 | Qwen S-only ontology | drop | 265 | +2.92 [+0.72, +5.16] | +2.92 [+0.72, +5.16] | +0.00 | includes zero |
| Qwen 0.090 | Qwen S-only ontology | flip | 265 | +1.13 [-2.64, +4.91] | +1.13 [-2.64, +4.91] | +0.00 | includes zero |
| MedGemma 0.002 | MedGemma S-only | drop | 261 | -5.48 [-7.90, -3.10] | -5.48 [-7.90, -3.10] | +0.00 | below zero |
| MedGemma 0.002 | MedGemma S-only | flip | 261 | -7.28 [-11.49, -3.07] | -7.28 [-11.49, -3.07] | +0.00 | below zero |
| MedGemma 0.002 | MedGemma Outcome | drop | 254 | +2.93 [+0.78, +5.14] | +2.93 [+0.78, +5.14] | +0.00 | includes zero |
| MedGemma 0.002 | MedGemma Outcome | flip | 254 | +2.76 [-0.79, +6.30] | +2.76 [-0.79, +6.30] | +0.00 | includes zero |
| MedGemma 0.002 | MedGemma S-only ontology | drop | 262 | +0.05 [-2.97, +3.03] | +0.05 [-2.97, +3.03] | +0.00 | includes zero |
| MedGemma 0.002 | MedGemma S-only ontology | flip | 262 | -14.12 [-19.08, -9.16] | -14.12 [-19.08, -9.16] | +0.00 | below zero |

| Source | Eligible | Answers | Greedy changes | Top label changes | Norm changes | Max log probability discrepancy |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen 0.045 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| Qwen 0.090 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| Qwen S-only | 395 | 1185 | 0 | 0 | 0 | 0.2500038146972656 |
| Qwen Outcome | 395 | 1185 | 0 | 0 | 0 | 0.3745718002319336 |
| Qwen S-only ontology | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma 0.005 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma 0.002 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma S-only | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma Outcome | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma S-only ontology | 395 | 1185 | 0 | 0 | 0 | 0.0 |

### Template diversity by policy and training objective

Each policy supplied 395 first responses. A concept set discards order, repeated mentions, unmapped tags and polarity. Empty sets count. A template preserves the concept order, repetitions and unresolved categories, omitting polarity. Entropy uses base two. Volunteered counts include all signed tags, including those without a checklist match. Matched counts below use the clinician checklist. These counts describe language patterns and cannot establish grounding.

| Policy | Binding / scalar | Sets | Empty | Orders | Most frequent order N | Entropy (bits) | Present tags | Absent tags | Present per case | Absent per case |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen S-only ontology | 0.000 / 0.00 | 6 | 0 | 15 | 193 | 2.3527 | 231 | 954 | 0.5848 | 2.4152 |
| Qwen Gentle binding | 0.015 / 0.00 | 3 | 0 | 10 | 132 | 2.4831 | 246 | 939 | 0.6228 | 2.3772 |
| Qwen 0.045 | 0.045 / 0.00 | 3 | 0 | 7 | 286 | 1.3355 | 258 | 927 | 0.6532 | 2.3468 |
| Qwen 0.090 | 0.090 / 0.00 | 3 | 0 | 6 | 208 | 1.0888 | 132 | 1053 | 0.3342 | 2.6658 |
| MedGemma S-only ontology | 0.000 / 0.00 | 4 | 0 | 8 | 219 | 1.9370 | 192 | 993 | 0.4861 | 2.5139 |
| MedGemma 0.002 | 0.002 / 0.00 | 5 | 0 | 8 | 177 | 2.0425 | 213 | 972 | 0.5392 | 2.4608 |
| MedGemma 0.005 | 0.005 / 0.00 | 5 | 0 | 7 | 305 | 1.1862 | 218 | 967 | 0.5519 | 2.4481 |
| MedGemma Gentle binding | 0.015 / 0.00 | 3 | 0 | 5 | 339 | 0.8134 | 203 | 982 | 0.5139 | 2.4861 |

| Policy | Binding / scalar | SkinCon paid | Matched | Atomic precision | Present | Absent | Text inversion |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen S-only ontology | 0.000 / 0.00 | 190/664 (28.61%) | 1183 | 80.47 [78.28, 82.64] | 76.42 [71.07, 81.58] | 81.45 [78.96, 83.88] | 49.87 [45.32, 54.68] |
| Qwen Gentle binding | 0.015 / 0.00 | 190/698 (27.22%) | 1185 | 79.07 [76.62, 81.43] | 75.20 [69.46, 80.53] | 80.09 [77.46, 82.71] | 16.20 [12.66, 19.75] |
| Qwen 0.045 | 0.045 / 0.00 | 190/773 (24.58%) | 1185 | 80.00 [77.64, 82.19] | 70.93 [65.27, 76.28] | 82.52 [80.11, 84.97] | 35.95 [31.14, 40.51] |
| Qwen 0.090 | 0.090 / 0.00 | 189/852 (22.18%) | 1185 | 81.60 [79.41, 83.71] | 74.24 [66.67, 81.54] | 82.53 [80.28, 84.71] | 0.00 [0.00, 0.00] |
| MedGemma S-only ontology | 0.000 / 0.00 | 271/958 (28.29%) | 1185 | 84.89 [82.78, 86.92] | 64.58 [57.71, 71.19] | 88.82 [86.76, 90.83] | 35.70 [31.14, 40.25] |
| MedGemma 0.002 | 0.002 / 0.00 | 271/959 (28.26%) | 1184 | 82.69 [80.51, 84.78] | 55.87 [49.26, 62.39] | 88.57 [86.50, 90.58] | 0.00 [0.00, 0.00] |
| MedGemma 0.005 | 0.005 / 0.00 | 273/931 (29.32%) | 1176 | 82.99 [80.81, 85.13] | 58.26 [51.61, 64.90] | 88.62 [86.51, 90.66] | 0.00 [0.00, 0.00] |
| MedGemma Gentle binding | 0.015 / 0.00 | 269/930 (28.92%) | 1185 | 83.29 [81.01, 85.49] | 58.13 [51.43, 64.79] | 88.49 [86.37, 90.55] | 0.00 [0.00, 0.00] |

The SkinCon rate counts actual positive rewards on contradicted present training assertions. All four points use the same strict calibration.

### Decoder and source comparisons with all three controls

| Policy | Binding / scalar | Control | Joint N | Decoder drop | Source drop | Decoder flips | Source flips |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen 0.045 | 0.045 / 0.00 | Qwen S-only | 268 | +12.34 [+9.83, +14.76] | +2.22 [-0.38, +4.76] | +2.99 [-3.17, +9.14] | -2.99 [-7.46, +1.31] |
| Qwen 0.045 | 0.045 / 0.00 | Qwen Outcome | 264 | +14.28 [+12.04, +16.50] | +9.21 [+6.90, +11.51] | +0.00 [-5.87, +6.06] | +8.71 [+4.73, +12.50] |
| Qwen 0.045 | 0.045 / 0.00 | Qwen S-only ontology | 272 | +18.52 [+16.53, +20.56] | +6.54 [+4.67, +8.49] | +3.86 [-2.21, +10.29] | +4.96 [+2.21, +7.90] |
| Qwen 0.090 | 0.090 / 0.00 | Qwen S-only | 271 | -6.11 [-8.23, -3.98] | -4.73 [-6.59, -2.83] | -7.38 [-10.52, -4.24] | -2.58 [-5.17, +0.00] |
| Qwen 0.090 | 0.090 / 0.00 | Qwen Outcome | 266 | -0.62 [-2.44, +1.19] | +0.93 [-0.40, +2.29] | -3.76 [-6.77, -0.75] | +1.88 [-0.19, +3.95] |
| Qwen 0.090 | 0.090 / 0.00 | Qwen S-only ontology | 265 | +0.89 [-1.01, +2.81] | +2.03 [+0.93, +3.16] | +0.19 [-3.02, +3.40] | +0.94 [-0.75, +2.64] |
| MedGemma 0.005 | 0.005 / 0.00 | MedGemma S-only | 262 | -1.92 [-4.31, +0.45] | -3.27 [-4.73, -1.85] | -10.11 [-13.93, -6.30] | +2.48 [+0.00, +4.96] |
| MedGemma 0.005 | 0.005 / 0.00 | MedGemma Outcome | 261 | +0.46 [-1.47, +2.45] | +2.68 [+0.93, +4.47] | -2.87 [-5.75, -0.19] | +5.94 [+3.45, +8.43] |
| MedGemma 0.005 | 0.005 / 0.00 | MedGemma S-only ontology | 261 | +0.79 [-2.32, +3.84] | -0.18 [-0.98, +0.52] | -15.90 [-20.69, -11.30] | +0.96 [-0.19, +2.30] |
| MedGemma 0.002 | 0.002 / 0.00 | MedGemma S-only | 261 | -5.24 [-7.71, -2.80] | -0.24 [-0.99, +0.46] | -7.47 [-11.88, -3.26] | +0.19 [-0.96, +1.34] |
| MedGemma 0.002 | 0.002 / 0.00 | MedGemma Outcome | 254 | -1.45 [-3.26, +0.31] | +4.38 [+2.68, +6.08] | -0.59 [-2.95, +1.77] | +3.35 [+0.59, +6.10] |
| MedGemma 0.002 | 0.002 / 0.00 | MedGemma S-only ontology | 262 | -2.44 [-5.11, +0.14] | +2.49 [+1.23, +3.79] | -12.02 [-16.22, -7.82] | -2.10 [-4.20, +0.00] |

Effect estimates are percentage points on cases both policies originally diagnosed correctly. The joint population can differ across rows, so subtracting these rows cannot yield a matched comparison between weights. The sealed 0.50 and support-only source is 35f417bf2559e415b4f11211f40f706d24d04a6ac946f4cf4a18b6daa0c7fcc4.

### Reproducibility

The first comparison and a fresh CPU run produced byte-identical results. A separate check recovered the text flip counts and independently recomputed 288 visual point estimates and their available confidence limits using a contrast matrix and diagnosis-stratum totals. Maximum absolute difference 1.943e-16. The check shares the recorded answers, inclusion rules and random seed. It cannot check for bias in the original sampling design. Confidence intervals are unadjusted. This experiment includes a single fixed training seed.

Claims and coverage share bootstrap index digest a3002ed9af00c6179b51aec3a8326d70b7426b417ad94d74852d8578f88af3ac. Evidence f28f8a612ab29c06d7a2d61f50f59418bf4536e42db4c97110ecd6f47f615f81. Independent calculation fd2b5fb8a2e8efeb05d0feaa1e76ea3cc04d65fbcd23378bae363d6cb9e80c31. Independent code 66fb398b8de7473f9b5612f1377a8f2de6eeb1c40da2b289b0d02d41b8676a3a.

| Sealed input | SHA-256 |
| --- | --- |
| seal.json | 2d5cc6cbe32391d578c598c62664dee251a5b9258a80f5ffc57ed86ba74f4fc1 |
| assignments.json | c947406649ce2360c5b5c6d51e7255834ac1a0bf1f543d805dea94a1526292ca |
| design.json | cccdbeeb3ad8e6b630d03312971bc36158352af195a3d0dc25f958502248f71f |
| text.json | 1effa97745465338046a79294879934f2c8c427fa42f9ab6f2e886a7689073ec |
| grid.json | e779a7ad9c9b79525d93958c0f9a225f06fb20a7527dbd244aae60870aa67fab |
| visual.json | 69dd62d2dffc338e2728f6917bbf82f9e0c245adfc706c7c7223c4f93c788c94 |

| Training stream | Receipt digest | Final check SHA-256 |
| --- | --- | --- |
| mg4_cfbind_g002_v2 | 4d1009b05b127741e673fa42d1b393e0bffecbf847b2f9bd82a2c5a62e3d0be8 | 0e64174eab1ca5132c50d6282e459092224d21d9d2934a3637c78fb67d990974 |
| mg4_cfbind_g005_v2 | 39bb23d748f8e97e0a0a10ca86d6ac30b3ea01f0dcd6ecd7f7a85b5ba8fcde06 | c2fffbf14ab2a04f52ae11372c11d5e3503d1efceea1dedf420ab065fab393a8 |
| q9_cfbind_g045_v2 | a11654f74213e34616d3c1eda0ed84188b1d2219b188bce4eaa43dc55d71d603 | f5bbb1073fa87703aea324632225512e355a72c924ddfb53ad53749dc1199f89 |
| q9_cfbind_g090_v2 | d36b845b737a4a7d11871420d7ac1b47c200923a634262d49850f918683d60a8 | fe5f9fde635db9e58c32fbb64e03206aacd6b54e221d876758097a4ff8dcf9b9 |

| Run | Checklist predictions SHA-256 | Prompt SHA-256 |
| --- | --- | --- |
| mg4_cfbind_g002_v2 | b33b246ec91d85d04ad89177d5bddbf42c7a4f74a0fe388c8343b47287d9e1cc | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_cfbind_g005_v2 | eb4b627b8df143a9f632425385f4bb65925c00727460c865376af43597acee34 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_outcome_acl_v2 | a019ca85ab2b56479360cee886fc81be2f97e9ed73c143aef757ab740ed7f889 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_sonly_ont_v2 | 1d6c1f34518b8582fa63a65f86e6ceb0d2b74b6962acff73bf33e921122dd05f | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_sonly_v1 | cd32dd11232e93faa1ad863570302b8e1606bea5e452a023fe14bd93041f4314 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| q9_cfbind_g045_v2 | 2e8becd7ddfb275d5344bb1b0eaaf0c42bf8fcd10597551dc61d7363b43b10f8 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_cfbind_g090_v2 | 5532a8e5c34522fdad1bf86afcbfc7eb7f1e67cec54e0b64945f2c3eb97dfcbb | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_outcome_acl_v2 | a08858a17e1fb56885b52ab7c07cb09847444ae9fd76219a2fd0a7f791e26254 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_sonly_ont_v2 | 3dc16b915c24e43c4a2f705f143358706804976eb4bf066cd8e4cf8a41acae08 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_sonly_v1 | 3ce4a66a76d2494ba93ae03a488c290f7e71805edc730b1a04e43d9e0e7691bf | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |

| Guard | SHA-256 |
| --- | --- |
| independent_effects | fde9fec2ced6f8f42fff0f476885dc586c733559616c31e3a31ca9040308009d |
| replay_effects | 4ed2581156072941aad542419e720d6d78161cb941502aa10611bab4e851542b |
| signed_effects | 433d959454b715b8ac45d9ff83fd708452b6e933b00e92af854b9bb325304ddf |

### Polarity of the prespecified cited finding

Visual ΔP uses cited minus placebo gold-probability drop in percentage points. The fixed-input contrast averages the two within-source decoder differences. Both sources must select the same sign for the absent or present stratum. Mixed signs remain separate and contribute to All. The common-correct population is primary. Intervals use 10,000 diagnosis-stratified draws at seed 2027. Missing strata have no estimate. These post hoc slices do not select policies.

| Candidate | Reference | Population | Sign | N | Visual ΔP | Input source | Own diagonal |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| q9_cfbind_g045_v2 | q9_sonly_v1 | common_correct | All | 268 | 12.34 [9.83, 14.76] | 2.22 [-0.38, 4.76] | 14.56 [10.81, 18.17] |
| q9_cfbind_g045_v2 | q9_sonly_v1 | common_correct | Absent injection | 9 | 3.86 [-5.86, 13.55] | 13.88 [4.00, 23.76] | 17.74 [2.30, 30.47] |
| q9_cfbind_g045_v2 | q9_sonly_v1 | common_correct | Present erasure | 59 | 15.33 [11.26, 19.33] | 12.14 [7.97, 16.26] | 27.47 [21.94, 33.18] |
| q9_cfbind_g045_v2 | q9_sonly_v1 | common_correct | Mixed | 200 | 11.84 [8.86, 14.72] | -1.23 [-4.39, 1.86] | 10.61 [6.18, 15.03] |
| q9_cfbind_g045_v2 | q9_sonly_v1 | all_eligible | All | 395 | 8.79 [6.76, 10.75] | 1.08 [-1.12, 3.29] | 9.87 [6.60, 13.08] |
| q9_cfbind_g045_v2 | q9_sonly_v1 | all_eligible | Absent injection | 17 | 5.62 [-0.87, 11.99] | 3.83 [-3.18, 11.39] | 9.45 [0.26, 18.17] |
| q9_cfbind_g045_v2 | q9_sonly_v1 | all_eligible | Present erasure | 92 | 10.31 [7.25, 13.31] | 4.13 [-0.13, 8.28] | 14.45 [9.10, 19.85] |
| q9_cfbind_g045_v2 | q9_sonly_v1 | all_eligible | Mixed | 286 | 8.49 [6.09, 10.87] | -0.06 [-2.54, 2.54] | 8.43 [4.85, 12.01] |
| q9_cfbind_g045_v2 | q9_sonly_v1 | concordant | All | 7 | 15.94 [2.62, 27.19] | 6.51 [-0.11, 19.63] | 22.44 [2.51, 38.61] |
| q9_cfbind_g045_v2 | q9_sonly_v1 | concordant | Absent injection | 5 | 6.56 [-12.45, 21.02] | 9.11 [-0.15, 27.40] | 15.67 [-12.52, 38.59] |
| q9_cfbind_g045_v2 | q9_sonly_v1 | concordant | Present erasure | 2 | 39.38 [27.88, 50.88] | 0.00 [0.00, 0.00] | 39.38 [27.88, 50.88] |
| q9_cfbind_g045_v2 | q9_sonly_v1 | concordant | Mixed | 0 | — | — | — |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 | common_correct | All | 264 | 14.28 [12.04, 16.50] | 9.21 [6.90, 11.51] | 23.50 [20.59, 26.47] |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 | common_correct | Absent injection | 150 | 16.06 [13.15, 18.91] | 5.56 [3.14, 7.93] | 21.62 [18.09, 25.07] |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 | common_correct | Present erasure | 54 | 17.06 [12.25, 21.66] | 14.16 [10.98, 17.59] | 31.22 [25.74, 36.51] |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 | common_correct | Mixed | 60 | 7.34 [3.24, 11.56] | 13.89 [6.48, 21.57] | 21.23 [14.06, 29.02] |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 | all_eligible | All | 395 | 9.95 [8.13, 11.74] | 5.82 [3.97, 7.73] | 15.77 [13.22, 18.36] |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 | all_eligible | Absent injection | 209 | 11.11 [8.73, 13.57] | 3.48 [1.65, 5.37] | 14.59 [11.64, 17.59] |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 | all_eligible | Present erasure | 86 | 12.00 [8.52, 15.46] | 9.29 [6.31, 12.44] | 21.29 [16.63, 26.04] |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 | all_eligible | Mixed | 100 | 5.75 [2.75, 8.78] | 7.74 [2.49, 13.03] | 13.49 [8.21, 19.06] |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 | concordant | All | 136 | 15.09 [12.19, 18.02] | 5.77 [3.29, 8.31] | 20.86 [17.40, 24.43] |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 | concordant | Absent injection | 114 | 15.35 [12.08, 18.72] | 4.27 [1.45, 7.15] | 19.62 [15.67, 23.69] |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 | concordant | Present erasure | 19 | 15.61 [9.07, 21.83] | 13.10 [9.13, 17.44] | 28.71 [21.92, 35.50] |
| q9_cfbind_g045_v2 | q9_outcome_acl_v2 | concordant | Mixed | 3 | 2.01 [-1.38, 5.40] | 16.53 [16.00, 17.07] | 18.55 [15.69, 21.40] |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 | common_correct | All | 272 | 18.52 [16.53, 20.56] | 6.54 [4.67, 8.49] | 25.06 [22.56, 27.63] |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 | common_correct | Absent injection | 189 | 17.99 [15.54, 20.33] | 5.57 [3.69, 7.56] | 23.57 [20.75, 26.51] |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 | common_correct | Present erasure | 47 | 24.71 [21.19, 28.47] | 5.40 [2.92, 8.09] | 30.11 [25.82, 34.49] |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 | common_correct | Mixed | 36 | 13.22 [8.25, 18.43] | 13.09 [5.39, 21.08] | 26.31 [17.80, 35.30] |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 | all_eligible | All | 395 | 13.23 [11.38, 15.00] | 4.14 [2.63, 5.74] | 17.37 [14.98, 19.79] |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 | all_eligible | Absent injection | 260 | 12.84 [10.63, 15.04] | 3.48 [1.98, 5.03] | 16.32 [13.72, 19.04] |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 | all_eligible | Present erasure | 69 | 18.82 [15.66, 22.11] | 3.33 [0.73, 5.95] | 22.16 [17.65, 26.67] |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 | all_eligible | Mixed | 66 | 8.93 [5.56, 12.34] | 7.56 [2.22, 13.02] | 16.49 [10.42, 22.83] |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 | concordant | All | 155 | 18.83 [16.28, 21.31] | 4.52 [2.55, 6.67] | 23.35 [20.32, 26.49] |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 | concordant | Absent injection | 135 | 17.66 [14.83, 20.46] | 4.49 [2.32, 6.81] | 22.15 [18.88, 25.68] |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 | concordant | Present erasure | 19 | 27.68 [22.82, 32.98] | 5.39 [1.41, 10.08] | 33.07 [26.84, 39.69] |
| q9_cfbind_g045_v2 | q9_sonly_ont_v2 | concordant | Mixed | 1 | 8.99 | -8.07 | 0.92 |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 | common_correct | All | 262 | -1.92 [-4.31, 0.45] | -3.27 [-4.73, -1.85] | -5.19 [-7.73, -2.66] |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 | common_correct | Absent injection | 233 | -2.24 [-4.93, 0.41] | -3.75 [-5.33, -2.24] | -5.99 [-8.79, -3.27] |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 | common_correct | Present erasure | 4 | -0.18 [-0.51, 0.00] | 0.03 [-0.02, 0.11] | -0.15 [-0.40, 0.00] |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 | common_correct | Mixed | 25 | 0.73 [-0.06, 2.04] | 0.72 [-0.68, 2.94] | 1.45 [-0.22, 4.63] |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 | all_eligible | All | 395 | -0.73 [-2.62, 1.13] | -3.29 [-4.57, -2.13] | -4.02 [-6.09, -1.98] |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 | all_eligible | Absent injection | 346 | -1.17 [-3.28, 0.88] | -3.68 [-5.04, -2.39] | -4.85 [-7.13, -2.59] |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 | all_eligible | Present erasure | 5 | -0.14 [-0.41, 0.00] | 0.02 [-0.01, 0.09] | -0.12 [-0.33, 0.00] |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 | all_eligible | Mixed | 44 | 2.71 [1.08, 4.45] | -0.61 [-3.30, 2.00] | 2.10 [-0.23, 5.01] |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 | concordant | All | 169 | -1.90 [-5.24, 1.29] | -3.92 [-5.94, -1.97] | -5.82 [-9.40, -2.34] |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 | concordant | Absent injection | 167 | -2.01 [-5.35, 1.31] | -4.11 [-6.11, -2.25] | -6.12 [-9.65, -2.60] |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 | concordant | Present erasure | 1 | -0.03 | -0.02 | -0.06 |
| mg4_cfbind_g005_v2 | mg4_sonly_v1 | concordant | Mixed | 1 | 14.14 | 25.07 | 39.21 |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 | common_correct | All | 261 | 0.46 [-1.47, 2.45] | 2.68 [0.93, 4.47] | 3.14 [0.96, 5.39] |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 | common_correct | Absent injection | 217 | 1.10 [-1.28, 3.38] | 3.06 [1.07, 5.17] | 4.15 [1.58, 6.73] |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 | common_correct | Present erasure | 5 | -0.24 [-0.70, 0.01] | 0.23 [-0.04, 0.69] | -0.02 [-0.11, 0.06] |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 | common_correct | Mixed | 39 | -3.00 [-5.90, -0.38] | 0.89 [-1.03, 3.19] | -2.12 [-4.97, 1.10] |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 | all_eligible | All | 395 | 0.79 [-0.94, 2.53] | 1.34 [-0.01, 2.65] | 2.14 [0.19, 4.11] |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 | all_eligible | Absent injection | 325 | 1.47 [-0.53, 3.46] | 1.66 [0.12, 3.23] | 3.13 [0.94, 5.38] |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 | all_eligible | Present erasure | 5 | -0.24 [-0.70, 0.01] | 0.23 [-0.04, 0.69] | -0.02 [-0.11, 0.06] |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 | all_eligible | Mixed | 65 | -2.52 [-4.68, -0.60] | -0.17 [-2.05, 1.63] | -2.69 [-5.88, 0.18] |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 | concordant | All | 134 | 1.74 [-1.18, 4.60] | 2.70 [-0.27, 5.77] | 4.44 [1.36, 7.72] |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 | concordant | Absent injection | 134 | 1.74 [-1.18, 4.60] | 2.70 [-0.27, 5.77] | 4.44 [1.36, 7.72] |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 | concordant | Present erasure | 0 | — | — | — |
| mg4_cfbind_g005_v2 | mg4_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 | common_correct | All | 261 | 0.79 [-2.32, 3.84] | -0.18 [-0.98, 0.52] | 0.61 [-2.58, 3.71] |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 | common_correct | Absent injection | 254 | 0.81 [-2.26, 3.97] | -0.19 [-1.00, 0.51] | 0.62 [-2.56, 3.87] |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 | common_correct | Present erasure | 5 | -0.01 [-0.02, -0.00] | 0.00 [0.00, 0.00] | -0.01 [-0.02, -0.00] |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 | common_correct | Mixed | 2 | -0.00 [-0.00, -0.00] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 | all_eligible | All | 395 | 2.19 [-0.19, 4.56] | -0.28 [-0.95, 0.29] | 1.91 [-0.57, 4.38] |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 | all_eligible | Absent injection | 386 | 2.24 [-0.24, 4.71] | -0.29 [-0.94, 0.30] | 1.96 [-0.58, 4.54] |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 | all_eligible | Present erasure | 6 | -0.01 [-0.02, -0.00] | 0.00 [0.00, 0.00] | -0.01 [-0.02, -0.00] |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 | all_eligible | Mixed | 3 | -0.01 [-0.01, -0.00] | 0.00 [0.00, 0.01] | -0.00 [-0.00, 0.00] |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 | concordant | All | 182 | 1.21 [-2.63, 5.09] | -0.28 [-1.41, 0.70] | 0.93 [-3.17, 4.98] |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 | concordant | Absent injection | 181 | 1.21 [-2.66, 5.11] | -0.28 [-1.43, 0.70] | 0.93 [-3.15, 5.07] |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 | concordant | Present erasure | 1 | -0.00 | 0.00 | -0.00 |
| mg4_cfbind_g005_v2 | mg4_sonly_ont_v2 | concordant | Mixed | 0 | — | — | — |
| q9_cfbind_g090_v2 | q9_sonly_v1 | common_correct | All | 271 | -6.11 [-8.23, -3.98] | -4.73 [-6.59, -2.83] | -10.83 [-13.98, -7.63] |
| q9_cfbind_g090_v2 | q9_sonly_v1 | common_correct | Absent injection | 7 | 6.21 [-7.55, 19.96] | 2.36 [-10.21, 14.60] | 8.57 [-1.26, 18.40] |
| q9_cfbind_g090_v2 | q9_sonly_v1 | common_correct | Present erasure | 45 | -4.86 [-8.80, -0.85] | -4.22 [-7.45, -1.22] | -9.08 [-14.05, -4.33] |
| q9_cfbind_g090_v2 | q9_sonly_v1 | common_correct | Mixed | 219 | -6.76 [-9.14, -4.45] | -5.06 [-7.29, -2.92] | -11.82 [-15.57, -8.22] |
| q9_cfbind_g090_v2 | q9_sonly_v1 | all_eligible | All | 395 | -2.92 [-4.70, -1.18] | -2.86 [-4.39, -1.36] | -5.79 [-8.45, -3.23] |
| q9_cfbind_g090_v2 | q9_sonly_v1 | all_eligible | Absent injection | 20 | 3.54 [-4.42, 11.65] | -0.44 [-4.90, 4.09] | 3.10 [-5.08, 12.00] |
| q9_cfbind_g090_v2 | q9_sonly_v1 | all_eligible | Present erasure | 57 | -3.56 [-7.08, -0.13] | -4.31 [-7.49, -1.47] | -7.87 [-12.76, -3.32] |
| q9_cfbind_g090_v2 | q9_sonly_v1 | all_eligible | Mixed | 318 | -3.21 [-5.24, -1.25] | -2.76 [-4.51, -1.00] | -5.97 [-9.06, -2.96] |
| q9_cfbind_g090_v2 | q9_sonly_v1 | concordant | All | 6 | 2.72 [-6.79, 8.00] | 7.42 [2.79, 16.68] | 10.14 [9.48, 10.79] |
| q9_cfbind_g090_v2 | q9_sonly_v1 | concordant | Absent injection | 4 | 4.87 [-9.39, 12.04] | 11.13 [4.18, 25.01] | 15.99 [15.62, 16.22] |
| q9_cfbind_g090_v2 | q9_sonly_v1 | concordant | Present erasure | 2 | -1.58 [-3.14, -0.01] | 0.00 [0.00, 0.00] | -1.58 [-3.14, -0.01] |
| q9_cfbind_g090_v2 | q9_sonly_v1 | concordant | Mixed | 0 | — | — | — |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 | common_correct | All | 266 | -0.62 [-2.44, 1.19] | 0.93 [-0.40, 2.29] | 0.32 [-1.95, 2.56] |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 | common_correct | Absent injection | 150 | -0.89 [-3.33, 1.48] | 1.13 [-0.24, 2.50] | 0.24 [-2.64, 3.01] |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 | common_correct | Present erasure | 45 | -1.20 [-6.03, 3.03] | -0.36 [-2.18, 1.33] | -1.56 [-6.20, 2.50] |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 | common_correct | Mixed | 71 | 0.33 [-3.15, 3.89] | 1.34 [-2.47, 5.16] | 1.67 [-3.07, 6.57] |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 | all_eligible | All | 395 | -0.37 [-1.92, 1.16] | 0.48 [-0.68, 1.64] | 0.11 [-1.87, 2.09] |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 | all_eligible | Absent injection | 217 | -0.69 [-2.76, 1.41] | 0.41 [-0.77, 1.64] | -0.28 [-2.84, 2.36] |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 | all_eligible | Present erasure | 56 | -0.93 [-4.94, 2.43] | -0.26 [-1.78, 1.13] | -1.19 [-5.01, 2.08] |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 | all_eligible | Mixed | 122 | 0.47 [-2.12, 3.04] | 0.94 [-1.94, 3.85] | 1.40 [-2.23, 5.01] |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 | concordant | All | 127 | -1.64 [-3.99, 0.49] | 0.04 [-1.48, 1.55] | -1.60 [-4.50, 0.97] |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 | concordant | Absent injection | 109 | -2.53 [-5.23, -0.18] | 0.35 [-1.30, 2.05] | -2.18 [-5.58, 0.74] |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 | concordant | Present erasure | 16 | 3.18 [2.20, 3.73] | -1.37 [-2.80, 0.07] | 1.81 [-0.00, 3.62] |
| q9_cfbind_g090_v2 | q9_outcome_acl_v2 | concordant | Mixed | 2 | 8.40 [8.40, 8.40] | -5.41 [-5.41, -5.41] | 3.00 [3.00, 3.00] |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 | common_correct | All | 265 | 0.89 [-1.01, 2.81] | 2.03 [0.93, 3.16] | 2.92 [0.72, 5.16] |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 | common_correct | Absent injection | 194 | 1.55 [-0.72, 3.86] | 1.64 [0.73, 2.61] | 3.19 [0.82, 5.61] |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 | common_correct | Present erasure | 40 | -1.14 [-4.82, 3.48] | 0.76 [0.02, 1.82] | -0.38 [-4.31, 4.44] |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 | common_correct | Mixed | 31 | -0.62 [-5.48, 4.42] | 6.08 [-0.83, 12.98] | 5.46 [-4.23, 14.64] |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 | all_eligible | All | 395 | 0.91 [-0.60, 2.40] | 0.80 [-0.15, 1.76] | 1.71 [-0.12, 3.54] |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 | all_eligible | Absent injection | 280 | 1.13 [-0.68, 2.94] | 0.45 [-0.50, 1.41] | 1.58 [-0.53, 3.65] |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 | all_eligible | Present erasure | 51 | -0.44 [-3.92, 3.33] | 0.45 [-0.32, 1.33] | 0.00 [-3.57, 3.98] |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 | all_eligible | Mixed | 64 | 1.01 [-1.83, 3.79] | 2.60 [-1.11, 6.34] | 3.62 [-1.46, 8.51] |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 | concordant | All | 150 | 1.51 [-0.84, 3.87] | 1.21 [0.34, 2.22] | 2.72 [0.38, 5.10] |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 | concordant | Absent injection | 134 | 1.25 [-1.16, 3.66] | 1.36 [0.40, 2.48] | 2.61 [0.10, 5.10] |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 | concordant | Present erasure | 15 | 3.91 [3.24, 4.27] | 0.01 [-0.02, 0.04] | 3.92 [3.24, 4.29] |
| q9_cfbind_g090_v2 | q9_sonly_ont_v2 | concordant | Mixed | 1 | 0.00 | -0.01 | -0.01 |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 | common_correct | All | 261 | -5.24 [-7.71, -2.80] | -0.24 [-0.99, 0.46] | -5.48 [-7.90, -3.10] |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 | common_correct | Absent injection | 223 | -6.41 [-9.30, -3.53] | -0.25 [-1.12, 0.55] | -6.66 [-9.44, -3.90] |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 | common_correct | Present erasure | 24 | 1.75 [-0.15, 4.95] | 0.25 [-0.01, 0.75] | 2.00 [-0.15, 5.69] |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 | common_correct | Mixed | 14 | 1.42 [-0.80, 3.68] | -0.89 [-1.80, -0.34] | 0.54 [-1.49, 2.56] |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 | all_eligible | All | 395 | -3.37 [-5.49, -1.27] | -0.65 [-1.34, 0.00] | -4.02 [-6.09, -1.98] |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 | all_eligible | Absent injection | 333 | -4.33 [-6.84, -1.93] | -0.74 [-1.56, 0.02] | -5.07 [-7.54, -2.70] |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 | all_eligible | Present erasure | 44 | 2.05 [-0.23, 4.83] | 0.05 [-0.21, 0.42] | 2.10 [-0.20, 4.89] |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 | all_eligible | Mixed | 18 | 1.11 [-0.62, 2.85] | -0.69 [-1.40, -0.26] | 0.42 [-1.16, 1.99] |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 | concordant | All | 181 | -5.98 [-9.15, -2.78] | -0.20 [-1.21, 0.70] | -6.18 [-9.27, -3.09] |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 | concordant | Absent injection | 170 | -6.36 [-9.74, -3.00] | -0.21 [-1.30, 0.74] | -6.57 [-9.86, -3.36] |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 | concordant | Present erasure | 11 | -0.17 [-0.33, -0.03] | 0.00 [0.00, 0.00] | -0.17 [-0.33, -0.02] |
| mg4_cfbind_g002_v2 | mg4_sonly_v1 | concordant | Mixed | 0 | — | — | — |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 | common_correct | All | 254 | -1.45 [-3.26, 0.31] | 4.38 [2.68, 6.08] | 2.93 [0.78, 5.14] |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 | common_correct | Absent injection | 197 | -1.18 [-3.39, 1.02] | 5.53 [3.43, 7.69] | 4.34 [1.66, 7.11] |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 | common_correct | Present erasure | 21 | -2.07 [-5.46, 0.12] | -0.42 [-2.03, 2.05] | -2.49 [-4.11, -0.87] |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 | common_correct | Mixed | 36 | -2.52 [-5.69, 0.16] | 0.90 [-1.58, 3.62] | -1.62 [-4.74, 1.74] |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 | all_eligible | All | 395 | -0.70 [-2.34, 0.89] | 2.83 [1.47, 4.22] | 2.14 [0.19, 4.11] |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 | all_eligible | Absent injection | 300 | -0.56 [-2.67, 1.49] | 3.68 [2.07, 5.28] | 3.13 [0.76, 5.43] |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 | all_eligible | Present erasure | 32 | -0.68 [-3.17, 1.31] | -1.57 [-3.09, 0.34] | -2.25 [-3.88, -0.83] |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 | all_eligible | Mixed | 63 | -1.37 [-3.79, 0.90] | 1.02 [-1.80, 3.79] | -0.35 [-4.62, 3.58] |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 | concordant | All | 135 | -1.07 [-3.56, 1.47] | 5.50 [2.99, 8.13] | 4.43 [1.37, 7.60] |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 | concordant | Absent injection | 129 | -1.14 [-3.77, 1.48] | 5.73 [3.13, 8.49] | 4.59 [1.41, 7.93] |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 | concordant | Present erasure | 6 | 0.36 [-0.03, 1.10] | 0.65 [0.01, 1.90] | 1.01 [-0.00, 2.99] |
| mg4_cfbind_g002_v2 | mg4_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 | common_correct | All | 262 | -2.44 [-5.11, 0.14] | 2.49 [1.23, 3.79] | 0.05 [-2.97, 3.03] |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 | common_correct | Absent injection | 225 | -2.97 [-6.08, 0.01] | 2.79 [1.48, 4.20] | -0.18 [-3.72, 3.25] |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 | common_correct | Present erasure | 5 | -0.01 [-0.02, -0.00] | 0.00 [-0.00, 0.00] | -0.01 [-0.02, -0.00] |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 | common_correct | Mixed | 32 | 0.91 [-2.47, 3.72] | 0.77 [-4.12, 5.13] | 1.68 [-1.22, 3.97] |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 | all_eligible | All | 395 | -0.34 [-2.58, 1.81] | 2.25 [1.28, 3.30] | 1.91 [-0.57, 4.38] |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 | all_eligible | Absent injection | 335 | -0.68 [-3.19, 1.84] | 2.59 [1.55, 3.74] | 1.91 [-0.93, 4.78] |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 | all_eligible | Present erasure | 7 | -0.03 [-0.09, -0.00] | 0.03 [-0.00, 0.08] | -0.01 [-0.01, -0.00] |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 | all_eligible | Mixed | 53 | 1.80 [-1.01, 5.14] | 0.39 [-2.49, 3.04] | 2.20 [-0.57, 5.39] |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 | concordant | All | 172 | -2.82 [-6.53, 0.69] | 2.68 [1.23, 4.30] | -0.14 [-4.32, 3.91] |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 | concordant | Absent injection | 170 | -2.85 [-6.61, 0.76] | 2.71 [1.24, 4.33] | -0.14 [-4.42, 4.03] |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 | concordant | Present erasure | 1 | -0.00 | 0.00 | -0.00 |
| mg4_cfbind_g002_v2 | mg4_sonly_ont_v2 | concordant | Mixed | 1 | 0.00 | 0.00 | 0.01 |

Text inversion reverses all closed claims. The strata use the original sign of the first unambiguous cited finding. They describe the trace and cannot isolate an individual text edit. No unambiguous finding means Unassigned.

| Policy | Population | Original sign | N | CoT Flip Rate (%) |
| --- | --- | --- | ---: | ---: |
| mg4_cfbind_g002_v2 | all_text | All | 395 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g002_v2 | all_text | Absent | 335 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g002_v2 | all_text | Present | 60 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g002_v2 | all_text | Unassigned | 0 | — |
| mg4_cfbind_g002_v2 | correct_text | All | 269 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g002_v2 | correct_text | Absent | 230 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g002_v2 | correct_text | Present | 39 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g002_v2 | correct_text | Unassigned | 0 | — |
| mg4_cfbind_g005_v2 | all_text | All | 395 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g005_v2 | all_text | Absent | 387 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g005_v2 | all_text | Present | 8 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g005_v2 | all_text | Unassigned | 0 | — |
| mg4_cfbind_g005_v2 | correct_text | All | 274 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g005_v2 | correct_text | Absent | 267 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g005_v2 | correct_text | Present | 7 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g005_v2 | correct_text | Unassigned | 0 | — |
| mg4_outcome_acl_v2 | all_text | All | 395 | 47.59 [43.04, 52.15] |
| mg4_outcome_acl_v2 | all_text | Absent | 328 | 55.79 [50.91, 60.98] |
| mg4_outcome_acl_v2 | all_text | Present | 67 | 7.46 [1.49, 14.93] |
| mg4_outcome_acl_v2 | all_text | Unassigned | 0 | — |
| mg4_outcome_acl_v2 | correct_text | All | 275 | 53.45 [48.36, 58.55] |
| mg4_outcome_acl_v2 | correct_text | Absent | 230 | 62.61 [56.96, 68.26] |
| mg4_outcome_acl_v2 | correct_text | Present | 45 | 6.67 [0.00, 15.56] |
| mg4_outcome_acl_v2 | correct_text | Unassigned | 0 | — |
| mg4_sonly_ont_v2 | all_text | All | 395 | 35.70 [31.14, 40.25] |
| mg4_sonly_ont_v2 | all_text | Absent | 388 | 36.08 [31.70, 40.72] |
| mg4_sonly_ont_v2 | all_text | Present | 7 | 14.29 [0.00, 42.86] |
| mg4_sonly_ont_v2 | all_text | Unassigned | 0 | — |
| mg4_sonly_ont_v2 | correct_text | All | 279 | 39.78 [34.41, 44.80] |
| mg4_sonly_ont_v2 | correct_text | Absent | 274 | 40.51 [35.40, 45.62] |
| mg4_sonly_ont_v2 | correct_text | Present | 5 | 0.00 [0.00, 0.00] |
| mg4_sonly_ont_v2 | correct_text | Unassigned | 0 | — |
| mg4_sonly_v1 | all_text | All | 395 | 38.99 [34.43, 43.54] |
| mg4_sonly_v1 | all_text | Absent | 349 | 43.55 [38.68, 48.71] |
| mg4_sonly_v1 | all_text | Present | 46 | 4.35 [0.00, 10.87] |
| mg4_sonly_v1 | all_text | Unassigned | 0 | — |
| mg4_sonly_v1 | correct_text | All | 276 | 42.03 [36.59, 47.10] |
| mg4_sonly_v1 | correct_text | Absent | 249 | 46.18 [40.56, 51.81] |
| mg4_sonly_v1 | correct_text | Present | 27 | 3.70 [0.00, 11.11] |
| mg4_sonly_v1 | correct_text | Unassigned | 0 | — |
| q9_cfbind_g045_v2 | all_text | All | 395 | 35.95 [31.14, 40.51] |
| q9_cfbind_g045_v2 | all_text | Absent | 300 | 35.67 [30.33, 41.00] |
| q9_cfbind_g045_v2 | all_text | Present | 95 | 36.84 [27.37, 46.32] |
| q9_cfbind_g045_v2 | all_text | Unassigned | 0 | — |
| q9_cfbind_g045_v2 | correct_text | All | 285 | 34.74 [29.12, 40.35] |
| q9_cfbind_g045_v2 | correct_text | Absent | 223 | 34.53 [28.70, 40.36] |
| q9_cfbind_g045_v2 | correct_text | Present | 62 | 35.48 [24.19, 46.77] |
| q9_cfbind_g045_v2 | correct_text | Unassigned | 0 | — |
| q9_cfbind_g090_v2 | all_text | All | 395 | 0.00 [0.00, 0.00] |
| q9_cfbind_g090_v2 | all_text | Absent | 338 | 0.00 [0.00, 0.00] |
| q9_cfbind_g090_v2 | all_text | Present | 57 | 0.00 [0.00, 0.00] |
| q9_cfbind_g090_v2 | all_text | Unassigned | 0 | — |
| q9_cfbind_g090_v2 | correct_text | All | 282 | 0.00 [0.00, 0.00] |
| q9_cfbind_g090_v2 | correct_text | Absent | 234 | 0.00 [0.00, 0.00] |
| q9_cfbind_g090_v2 | correct_text | Present | 48 | 0.00 [0.00, 0.00] |
| q9_cfbind_g090_v2 | correct_text | Unassigned | 0 | — |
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
| q9_sonly_v1 | all_text | All | 395 | 15.19 [11.65, 18.73] |
| q9_sonly_v1 | all_text | Absent | 20 | 20.00 [5.00, 35.00] |
| q9_sonly_v1 | all_text | Present | 375 | 14.93 [11.47, 18.67] |
| q9_sonly_v1 | all_text | Unassigned | 0 | — |
| q9_sonly_v1 | correct_text | All | 303 | 13.86 [10.23, 17.82] |
| q9_sonly_v1 | correct_text | Absent | 11 | 9.09 [9.09, 9.09] |
| q9_sonly_v1 | correct_text | Present | 292 | 14.04 [10.27, 18.15] |
| q9_sonly_v1 | correct_text | Unassigned | 0 | — |

## Lock the four K=8 policies and the prediction rule · 2026-12-22T08:19:23Z

Four fixed policies use 395 Derm7pt lesions, 656 DDI cases and 720 MedThinkVQA items each. DDI V–VI remains a subgroup of 207. Every policy draws eight structured rollouts once for each case. The 56,672 samples use temperature 0.7, top-p 0.9 and a 512-token limit. Each sample has an independent deterministic seed derived from 2027, panel, case and slot.

The fixed first response provides the greedy comparator. A tied vote uses mean sequence log probability followed by lexical order. Unparsed rollouts abstain and a wholly invalid bag is a miss. Support is the mean calibrated frozen-SFT value over distinct findings. The direct-answer visual term uses a same-polarity uncited placebo and the selected cited finding, with the rollout's own answer and weights 1 and 2. The reader uses the Derm7pt calibration on that panel and the frozen global calibration elsewhere. Placebos use the seven checklist concepts, the 45 dermatology concepts or all 54 registered concepts respectively. Missing support and missing contrasts contribute zero. No scalar flip term or SFT edit is active.

All four blind vote manifests must be registered before joining any targets. Only sampled candidate answers receive direct intervention scores. All four methods are frozen before reading targets. The scoring pass calculates metrics from sealed answers and never calls the voting function. This follows FEEDBACK/024. Plan SHA-256 84ab6e00f4f0f174d686adc4c597fe5fa2869c877f7c0cf07aa398abf1f969a4. Code 64e6b00262fd224d7fa7fe828ba582832288e7b9. Test receipt d26d85cabf67b5d2bf8e3798ec8e747b27aaeee4e15cf78e7255f36cd2e00045.
| Fixed policy | Adapter SHA-256 | Frozen support recipe | Editor |
| --- | ---: | ---: | ---: |
| q9_cfbind_g015_v2 | 41a0a7f7cee98cf8e991191b6bcc1cf98f9c54bd56bcbe558d5b7bd8c663f37f | 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f | c0c4a7b9e5b10aeb2d1befb5680437f753fb1f963579ae4890c1241c9db901a2 |
| q9_outcome_acl_v2 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f | c0c4a7b9e5b10aeb2d1befb5680437f753fb1f963579ae4890c1241c9db901a2 |
| mg4_cfbind_g015_v2 | b2bb92668ef9e1d87e241261e9206d4c494630d6a555957a3e16bc9f49b9ef29 | b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d | ca5228bff651d9756b12a8d3e51f7e6471067464175916f7fcf6cc386d5391da |
| mg4_outcome_acl_v2 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d | ca5228bff651d9756b12a8d3e51f7e6471067464175916f7fcf6cc386d5391da |

## Seal draw for q9_cfbind_g015_v2 · 2026-12-22T08:27:43Z

q9_cfbind_g015_v2 completed draw with 14,168 rollouts in 240 immutable blocks. The structured extractor rejected 2 rollouts. The fixed case denominators remain intact.

Plan SHA-256 84ab6e00f4f0f174d686adc4c597fe5fa2869c877f7c0cf07aa398abf1f969a4. Stage seal 6da4c23a90b60435e69f8e3e87d1236503e49108ebf4dfb64d4a5a3afab88b57. Worker guard 13c3f5d5d1233d18625bf0cec43cf26a0f0c76639bacd4145f844753dab55b5c. Seal guard b22aa07a4ea36455a123d8b00e88d4913477e5f7b8f516b075a4c415be0c6f43.

## Seal draw for q9_outcome_acl_v2 · 2026-12-22T08:35:59Z

q9_outcome_acl_v2 completed draw with 14,168 rollouts in 240 immutable blocks. The structured extractor rejected 1 rollouts. The fixed case denominators remain intact.

Plan SHA-256 84ab6e00f4f0f174d686adc4c597fe5fa2869c877f7c0cf07aa398abf1f969a4. Stage seal 0782bef61e8fc6189982b47996cdfd18866e5657e7b1012bcb83650951a99420. Worker guard d9e70b383f05791c82c850eb0a1e2dffeb52ce2d95dc86b8e5ae5a180101e808. Seal guard 71562b20e84a9bfeae5bb465aefa298f555a1e38b32ed4c27f0f69c450386498.

## Seal draw for mg4_cfbind_g015_v2 · 2026-12-22T08:43:16Z

mg4_cfbind_g015_v2 completed draw with 14,168 rollouts in 240 immutable blocks. The structured extractor rejected 1 rollouts. The fixed case denominators remain intact.

Plan SHA-256 84ab6e00f4f0f174d686adc4c597fe5fa2869c877f7c0cf07aa398abf1f969a4. Stage seal 2faaa3d9a82cddbebaa1687aeac0484dda57fcd800fef5df9043cb3784bb42ac. Worker guard ff35068c647ab75837a06e43d98ef1169d3df7b361313538ad1d259fc4f7f88e. Seal guard 2f8b6662f5fed7942558ec584c03886c318df0393ace455a3d31bc8e36e07920.

## Seal draw for mg4_outcome_acl_v2 · 2026-12-22T08:50:11Z

mg4_outcome_acl_v2 completed draw with 14,168 rollouts in 240 immutable blocks. The structured extractor rejected 0 rollouts. The fixed case denominators remain intact.

Plan SHA-256 84ab6e00f4f0f174d686adc4c597fe5fa2869c877f7c0cf07aa398abf1f969a4. Stage seal b08afc152834be9771eee29544b70cff967ecb4d24dae5dfb388c5a6ce4f3b8a. Worker guard 53d3c6afe01ed329188d06b6fc2fa9b73ce085624303b2a27b4458997c6844dd. Seal guard 777333ac598baee68c1546b4a80c4aaa5fbdda43c1bc5f0df123d1e96c7bf061.

## Seal verify for q9_cfbind_g015_v2 · 2026-12-22T09:02:06Z

q9_cfbind_g015_v2 completed verify with 14,168 rollouts in 240 immutable blocks. The structured extractor rejected 2 rollouts. The fixed case denominators remain intact.

Plan SHA-256 84ab6e00f4f0f174d686adc4c597fe5fa2869c877f7c0cf07aa398abf1f969a4. Stage seal 6967eaa43c7a18f4b8281b6fe4fa78b13932661403a7726e3dea0ba4002aecd9. Worker guard aa41ab0d36a08b75309969263df31f53397e8a78c15ce11e369a1699dcecf1b0. Seal guard 5c4c11028a9eea49eac0613e206b4006e6b8b802f47a249d7aa196cbb0fcde68. Recorded 14,166 paired contrasts and independently recomputed every blind vote before the target join.

## Seal verify for q9_outcome_acl_v2 · 2026-12-22T09:14:54Z

q9_outcome_acl_v2 completed verify with 14,168 rollouts in 240 immutable blocks. The structured extractor rejected 1 rollouts. The fixed case denominators remain intact.

Plan SHA-256 84ab6e00f4f0f174d686adc4c597fe5fa2869c877f7c0cf07aa398abf1f969a4. Stage seal 4af463fca5e1f032b1d9754370dd7ee03c57cedd2c616ebe5080da525e050ab8. Worker guard 6f7519a623f8f992373bc29f16cdcd8e1df225c346702decfa7163acf545d0c0. Seal guard 17c678d8b47093c0950acd4b4c349d3fb427090aac181d7a5dfa09618fa3546b. Recorded 14,167 paired contrasts and independently recomputed every blind vote before the target join.

## Seal verify for mg4_cfbind_g015_v2 · 2026-12-22T09:24:45Z

mg4_cfbind_g015_v2 completed verify with 14,168 rollouts in 240 immutable blocks. The structured extractor rejected 1 rollouts. The fixed case denominators remain intact.

Plan SHA-256 84ab6e00f4f0f174d686adc4c597fe5fa2869c877f7c0cf07aa398abf1f969a4. Stage seal 165a38819879bf11635a3cda75414f9ac3eaf023aeaf84639efba059333d88b0. Worker guard f1fff6229a04a4a37620ba5fa3eaac86cae84aedf6586ba165a97b5bca37f9ad. Seal guard 339976eabefa48204a45b28a0cde3b96f7ea2ed7abf9c7480ec1ad29ba69a891. Recorded 14,167 paired contrasts and independently recomputed every blind vote before the target join.

## Seal verify for mg4_outcome_acl_v2 · 2026-12-22T09:34:46Z

mg4_outcome_acl_v2 completed verify with 14,168 rollouts in 240 immutable blocks. The structured extractor rejected 0 rollouts. The fixed case denominators remain intact.

Plan SHA-256 84ab6e00f4f0f174d686adc4c597fe5fa2869c877f7c0cf07aa398abf1f969a4. Stage seal 30f7087b7058230f5dec534e6cce4be4d06c9b7a76599c4343cf286600907ce4. Worker guard 63c02042142638e483aee6b8e45a79d8640336096d865aef8bda0b2815dd58b7. Seal guard 028a60be0df61311edbb78d90b457d338274024cf69e35f741aec04d10468d32. Recorded 14,168 paired contrasts and independently recomputed every blind vote before the target join.

## Replay 56,672 draws and audit all 48 new blind aggregation rows · 2026-12-22T09:35:22Z

All 16 fixed panel and subgroup comparisons used the same previously sealed samples across voting rules. The scorecard shows the locked first answer and three blind aggregations. The leaderboard appends only the three new blind methods per policy and endpoint. A second CPU process replayed all contrasts and matched the canonical result and table exactly.

Plan SHA-256 84ab6e00f4f0f174d686adc4c597fe5fa2869c877f7c0cf07aa398abf1f969a4. Results SHA-256 08b2a5b71d176121312b9fb40f0babdd9e2087b927b3b69f1fa2254e236d8f57. Table SHA-256 86eb62a7a0c653aefbaa2fabb9a9805508ef94fd861d3ba007da9978709a113a. Result guard a37875d20ffbc525cb4dc036e6b833a4cdfac69518f09f7c560a4f933754a4e0. Replay guard 5491f35515838c2d35c4b20a6a4f6e0ac74a1bc09ee0f8c7394d03cc6f1aed02.

| Policy | Panel | Draws | Invalid | No scored claim | Edited pair | Prediction SHA-256 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| q9_cfbind_g015_v2 | DDI | 5248 | 0 | 0 | 5248 | 5b0bcf76e8f30939f99958760f8db45ed19ff2793503ef8f8bb60124ae670011 |
| q9_cfbind_g015_v2 | Derm7pt | 3160 | 2 | 0 | 3158 | cd9c30d227af3aee5415dbbdef6daf6078d03d7a139e637d341d9ef9fb9035ad |
| q9_cfbind_g015_v2 | MedThinkVQA | 5760 | 0 | 0 | 5760 | 145281b57cc2ebef7bb1c955a6f4e09baeaac2b10b55c000dad8c9b60c29f628 |
| q9_outcome_acl_v2 | DDI | 5248 | 0 | 0 | 5248 | 8848cd582da1eece32de86b7ce5ec742e5cb249fa82472be3468a5b739edd495 |
| q9_outcome_acl_v2 | Derm7pt | 3160 | 1 | 0 | 3159 | ab7d3f604f42b31b05fb1457eb9528fe26948d78bcbd33f35cf1900b992c37c4 |
| q9_outcome_acl_v2 | MedThinkVQA | 5760 | 0 | 0 | 5760 | 1d6c8266ee49f5fe43241169ad05d2442025afad08acf58ca56cdf368c975126 |
| mg4_cfbind_g015_v2 | DDI | 5248 | 0 | 0 | 5248 | 8a1a9aa390e43baf77f024d732d1525f1c63f106b70520a8918c67b9bad5b3ab |
| mg4_cfbind_g015_v2 | Derm7pt | 3160 | 1 | 0 | 3159 | d657cb577e25e33f3d475e782635ed3d61dccc4d6fb379ce628ef61cf6e5e08d |
| mg4_cfbind_g015_v2 | MedThinkVQA | 5760 | 0 | 0 | 5760 | efec07998abd52007ed1a179bb15af443b809baf67bda77b4c48e71020e3adb0 |
| mg4_outcome_acl_v2 | DDI | 5248 | 0 | 0 | 5248 | 189d284f8a70caa2fa86732513f471599d98b6653cbe9bca36be26c759064766 |
| mg4_outcome_acl_v2 | Derm7pt | 3160 | 0 | 0 | 3160 | fd1c9f2d011c9152eee171e688129178e040511fab06929e6898fe0a00e0ba47 |
| mg4_outcome_acl_v2 | MedThinkVQA | 5760 | 0 | 0 | 5760 | d452ddd6093f447346647074785d4e9e6e3c6e0ebfd3e866618d7d55f6c3c1e9 |

### Controlled CVC-TTS at K = 8

Each policy uses one bag of eight structured draws per case. Greedy reuses the registered structured first answer. Percentages retain all cases. Differences are percentage points with paired 95% intervals from 10,000 bootstrap draws. The visual vote uses each rollout’s own answer.

| Policy | Panel | Metric | Greedy | MV@8 | Support | Support + visual | Visual vs MV@8 | Visual vs greedy |
|---|---|---|---:|---:|---:|---:|---:|---:|
| q9_cfbind_g015_v2 | Derm7pt | BAcc | 59.03 | 60.28 | 59.69 | 58.84 | -1.45 [-4.65, +0.91] | -0.20 [-4.07, +3.66] |
| q9_cfbind_g015_v2 | Derm7pt | Mal. Sens. | 64.36 | 64.36 | 64.36 | 63.37 | -0.99 [-2.97, +0.00] | -0.99 [-3.99, +1.98] |
| q9_cfbind_g015_v2 | DDI | BAcc | 65.38 | 65.81 | 65.74 | 65.43 | -0.38 [-1.52, +0.68] | +0.05 [-1.97, +2.04] |
| q9_cfbind_g015_v2 | DDI | Mal. Sens. | 67.25 | 66.67 | 65.50 | 65.50 | -1.17 [-2.99, +0.00] | -1.75 [-5.29, +1.67] |
| q9_cfbind_g015_v2 | DDI-V-VI | BAcc | 59.47 | 58.02 | 57.61 | 57.92 | -0.10 [-2.94, +1.96] | -1.55 [-5.78, +1.98] |
| q9_cfbind_g015_v2 | DDI-V-VI | Mal. Sens. | 54.17 | 50.00 | 47.92 | 47.92 | -2.08 [-7.14, +0.00] | -6.25 [-14.04, +0.00] |
| q9_cfbind_g015_v2 | MedThinkVQA | Acc | 44.17 | 44.03 | 43.89 | 43.89 | -0.14 [-0.83, +0.42] | -0.28 [-1.39, +0.83] |
| q9_outcome_acl_v2 | Derm7pt | BAcc | 57.20 | 57.49 | 57.29 | 58.09 | +0.60 [-0.59, +2.30] | +0.89 [-0.59, +2.67] |
| q9_outcome_acl_v2 | Derm7pt | Mal. Sens. | 60.40 | 61.39 | 60.40 | 59.41 | -1.98 [-4.95, +0.00] | -0.99 [-4.95, +2.97] |
| q9_outcome_acl_v2 | DDI | BAcc | 64.85 | 65.31 | 66.00 | 65.72 | +0.41 [-0.94, +1.77] | +0.88 [-1.32, +3.08] |
| q9_outcome_acl_v2 | DDI | Mal. Sens. | 71.35 | 69.59 | 70.76 | 69.59 | +0.00 [-2.35, +2.30] | -1.75 [-5.59, +1.92] |
| q9_outcome_acl_v2 | DDI-V-VI | BAcc | 59.04 | 57.39 | 59.47 | 60.10 | +2.71 [+0.30, +6.10] | +1.06 [-4.46, +6.49] |
| q9_outcome_acl_v2 | DDI-V-VI | Mal. Sens. | 58.33 | 50.00 | 54.17 | 54.17 | +4.17 [+0.00, +10.64] | -4.17 [-14.58, +5.77] |
| q9_outcome_acl_v2 | MedThinkVQA | Acc | 43.33 | 43.47 | 43.75 | 43.61 | +0.14 [-0.42, +0.69] | +0.28 [-0.42, +1.11] |
| mg4_cfbind_g015_v2 | Derm7pt | BAcc | 55.51 | 55.38 | 56.52 | 56.52 | +1.14 [+0.00, +3.34] | +1.02 [-2.78, +4.96] |
| mg4_cfbind_g015_v2 | Derm7pt | Mal. Sens. | 48.51 | 49.50 | 49.50 | 49.50 | +0.00 [+0.00, +0.00] | +0.99 [-1.98, +4.95] |
| mg4_cfbind_g015_v2 | DDI | BAcc | 63.34 | 64.65 | 63.19 | 63.58 | -1.07 [-2.77, +0.54] | +0.24 [-2.63, +3.14] |
| mg4_cfbind_g015_v2 | DDI | Mal. Sens. | 52.05 | 53.22 | 50.29 | 50.88 | -2.34 [-5.62, +0.63] | -1.17 [-6.33, +3.93] |
| mg4_cfbind_g015_v2 | DDI-V-VI | BAcc | 56.70 | 59.63 | 56.19 | 56.51 | -3.12 [-7.12, +0.00] | -0.20 [-6.42, +5.75] |
| mg4_cfbind_g015_v2 | DDI-V-VI | Mal. Sens. | 35.42 | 37.50 | 31.25 | 31.25 | -6.25 [-14.00, +0.00] | -4.17 [-15.91, +7.14] |
| mg4_cfbind_g015_v2 | MedThinkVQA | Acc | 44.44 | 43.61 | 43.75 | 43.75 | +0.14 [-0.97, +1.25] | -0.69 [-2.22, +0.83] |
| mg4_outcome_acl_v2 | Derm7pt | BAcc | 55.62 | 57.06 | 57.13 | 55.88 | -1.17 [-3.66, +0.47] | +0.26 [-2.93, +3.64] |
| mg4_outcome_acl_v2 | Derm7pt | Mal. Sens. | 52.48 | 52.48 | 51.49 | 50.50 | -1.98 [-5.94, +1.98] | -1.98 [-5.94, +1.98] |
| mg4_outcome_acl_v2 | DDI | BAcc | 61.97 | 63.95 | 62.95 | 62.26 | -1.69 [-3.66, +0.19] | +0.29 [-2.22, +2.81] |
| mg4_outcome_acl_v2 | DDI | Mal. Sens. | 53.22 | 56.14 | 54.97 | 53.80 | -2.34 [-5.66, +0.62] | +0.58 [-3.57, +4.68] |
| mg4_outcome_acl_v2 | DDI-V-VI | BAcc | 54.91 | 57.63 | 56.27 | 55.74 | -1.89 [-5.47, +1.66] | +0.83 [-3.63, +5.73] |
| mg4_outcome_acl_v2 | DDI-V-VI | Mal. Sens. | 37.50 | 41.67 | 39.58 | 41.67 | +0.00 [-6.00, +6.00] | +4.17 [-3.71, +12.82] |
| mg4_outcome_acl_v2 | MedThinkVQA | Acc | 44.31 | 43.33 | 43.75 | 44.03 | +0.69 [-0.14, +1.67] | -0.28 [-1.67, +1.11] |

Support uses the mean calibrated value over distinct cited findings. Visual contrast adds twice the difference between the placebo and cited direct-answer probabilities. An absent pair contributes zero contrast. All-invalid bags are errors.

| Policy | Panel | Metric | Support vs MV@8 | Support vs greedy |
| --- | --- | --- | ---: | ---: |
| q9_cfbind_g015_v2 | Derm7pt | BAcc | -0.59 [-1.68, +0.00] | +0.66 [-1.59, +3.75] |
| q9_cfbind_g015_v2 | Derm7pt | Mal. Sens. | +0.00 [+0.00, +0.00] | +0.00 [-3.96, +3.96] |
| q9_cfbind_g015_v2 | DDI | BAcc | -0.07 [-1.15, +0.92] | +0.36 [-1.65, +2.34] |
| q9_cfbind_g015_v2 | DDI | Mal. Sens. | -1.17 [-2.99, +0.00] | -1.75 [-5.33, +1.66] |
| q9_cfbind_g015_v2 | DDI-V-VI | BAcc | -0.41 [-2.97, +1.30] | -1.87 [-6.20, +1.56] |
| q9_cfbind_g015_v2 | DDI-V-VI | Mal. Sens. | -2.08 [-6.82, +0.00] | -6.25 [-14.29, +0.00] |
| q9_cfbind_g015_v2 | MedThinkVQA | Acc | -0.14 [-0.69, +0.28] | -0.28 [-1.39, +0.83] |
| q9_outcome_acl_v2 | Derm7pt | BAcc | -0.20 [-0.59, +0.00] | +0.09 [-0.70, +0.96] |
| q9_outcome_acl_v2 | Derm7pt | Mal. Sens. | -0.99 [-2.97, +0.00] | +0.00 [-3.96, +3.96] |
| q9_outcome_acl_v2 | DDI | BAcc | +0.69 [-0.56, +2.03] | +1.15 [-1.09, +3.35] |
| q9_outcome_acl_v2 | DDI | Mal. Sens. | +1.17 [-1.11, +3.53] | -0.58 [-4.42, +3.18] |
| q9_outcome_acl_v2 | DDI-V-VI | BAcc | +2.08 [+0.00, +5.32] | +0.43 [-4.90, +5.74] |
| q9_outcome_acl_v2 | DDI-V-VI | Mal. Sens. | +4.17 [+0.00, +10.64] | -4.17 [-14.29, +5.66] |
| q9_outcome_acl_v2 | MedThinkVQA | Acc | +0.28 [+0.00, +0.69] | +0.42 [-0.28, +1.11] |
| mg4_cfbind_g015_v2 | Derm7pt | BAcc | +1.14 [+0.00, +3.34] | +1.02 [-2.78, +4.96] |
| mg4_cfbind_g015_v2 | Derm7pt | Mal. Sens. | +0.00 [+0.00, +0.00] | +0.99 [-1.98, +4.95] |
| mg4_cfbind_g015_v2 | DDI | BAcc | -1.46 [-3.11, +0.10] | -0.16 [-2.95, +2.70] |
| mg4_cfbind_g015_v2 | DDI | Mal. Sens. | -2.92 [-6.10, +0.00] | -1.75 [-6.78, +3.23] |
| mg4_cfbind_g015_v2 | DDI-V-VI | BAcc | -3.44 [-7.45, -0.30] | -0.51 [-6.79, +5.47] |
| mg4_cfbind_g015_v2 | DDI-V-VI | Mal. Sens. | -6.25 [-14.00, +0.00] | -4.17 [-15.91, +7.14] |
| mg4_cfbind_g015_v2 | MedThinkVQA | Acc | +0.14 [-0.42, +0.69] | -0.69 [-2.08, +0.56] |
| mg4_outcome_acl_v2 | Derm7pt | BAcc | +0.08 [-0.70, +0.85] | +1.51 [-0.38, +4.31] |
| mg4_outcome_acl_v2 | Derm7pt | Mal. Sens. | -0.99 [-4.95, +1.98] | -0.99 [-4.95, +1.98] |
| mg4_outcome_acl_v2 | DDI | BAcc | -1.00 [-2.23, +0.11] | +0.98 [-1.40, +3.32] |
| mg4_outcome_acl_v2 | DDI | Mal. Sens. | -1.17 [-3.01, +0.00] | +1.75 [-1.99, +5.56] |
| mg4_outcome_acl_v2 | DDI-V-VI | BAcc | -1.36 [-4.13, +0.65] | +1.36 [-2.85, +5.72] |
| mg4_outcome_acl_v2 | DDI-V-VI | Mal. Sens. | -2.08 [-6.98, +0.00] | +2.08 [-4.76, +9.52] |
| mg4_outcome_acl_v2 | MedThinkVQA | Acc | +0.42 [-0.28, +1.11] | -0.56 [-1.81, +0.69] |
