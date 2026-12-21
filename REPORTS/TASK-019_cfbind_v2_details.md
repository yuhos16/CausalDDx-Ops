# TASK-019 · Verify four matched streams and the bounded pair loss

## Verify four matched streams and the bounded pair loss · 2026-12-21T09:13:40Z

All four policies use the fixed 600-step prompt stream and seed 2027. The dose is 0.015 in the two binding arms and zero for the corresponding support-only controls. All scalar flip weights are zero.

The two binding losses use a margin of 0.30, Smooth L1 with beta 0.25, a detached intact anchor and a cap of 1.0 per pair. The support-only controls omit the editor. Both reuse the strict recipes and retain 0.25 for unmapped findings in Derm7pt, SkinCon and IU-Xray, with 1.0 for Derm1M. No SFT or editor training ran. The focused suite checked gradient directions, saturation, receipt replay, reference statistics and polarity. The ACL regression suite passed 1,865 tests. Frozen design df49d5207cc01587df8d4f8826481c23dc947bf36b7733e33195ea42cfe5f048.

The binding versus ontology comparison is computed after the matching support policy completes. Every contrast uses the same first-answer evaluation and paired bootstrap with 10,000 draws. No test result selects a run.

## Start q9_cfbind_g015_v2 · 2026-12-21T09:13:59Z

The 70-hour guard registered q9_cfbind_g015_v2 at 2026-12-21T09:13:57.783455+00:00 with registered training source 60d1201a00c0637f400e714d6fe42c734674bdb6. The launch revision is 60d1201a00c0637f400e714d6fe42c734674bdb6. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.015. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f.

## q9_cfbind_g015_v2 step=3 elapsed=0.053h · 2026-12-21T09:17:52Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.12%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,461 tokens. Mean update time was 18.59 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter a67b91ccfed261323cfb9887202b96a488306fb0199c90146154b7776199dbdc. Snapshot fdea5f269e05c1da6a8f49d673c9cc9d2ddc06ba484583a86577c3067149b85b across 17 files. Audit d5ac65490b5b7a98f5088d2dea1444fef6d371345d7da7157855d9bb542eec70. Signed rank receipts ff1489407fbc8afd6bf56cd27deb749fdfd7b3c88308b4a3670c5495c26dfece.

The independent receipt calculation verified 1,273 directed observations, 0 duplicate penalties, 41 attenuated responses and 322 cited and placebo comparisons. Positive unscaled contrasts occurred on 290 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.134628, mean placebo minus cited log probability 1.035189, active fraction 0.436272, and mean squared placebo drift 0.054545. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## q9_cfbind_g015_v2 step=114 elapsed=0.527h · 2026-12-21T09:46:14Z

Verified 114 optimizer updates and 29,184 sampled responses. Mean training accuracy was 79.77%, with 0 invalid traces and 0 at the token limit. The ranks generated 1,731,683 tokens. Mean update time was 15.44 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 88cf86b1c55f7e65f73bedf99377239092a8dc5f406c95baf652a8a396063adb. Adapter daaad5a8496ff8a878d54582bc8d1ff74d578a8aff70e665102ce6af454db894. Snapshot 2263820a59201b157bfc6700551839d0da44aacd4cb09c3045f78b7ec7972156 across 17 files. Audit 7fa82b56b9d352a116d85532e85b340217fd858b3a3dc0f85e279fd034c9f203. Signed rank receipts f77455cae61a24ef314bf13cc7bd954ca0866d2f48abe5409c2b5f75857bcb4a.

The independent receipt calculation verified 46,829 directed observations, 3 duplicate penalties, 1,405 attenuated responses and 12,776 cited and placebo comparisons. Positive unscaled contrasts occurred on 11,452 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.121328, mean placebo minus cited log probability 1.899408, active fraction 0.318541, and mean squared placebo drift 0.087008. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## q9_cfbind_g015_v2 step=200 elapsed=0.890h · 2026-12-21T12:50:45Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 80.79%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,046,476 tokens. Mean update time was 15.32 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter e7a3f6a57061d619c7465893757beda3ebcffc7cf43e82d76c3c26fd93b844a9. Snapshot 16fa418eaf20ed001f083bccc428637424a8f19a888182a4017ace5d054ac6d6 across 17 files. Audit ef13fe68508ce363ada73379cd7e01a2829ffc75b4b4744ceaf060b1d9aba618. Signed rank receipts dc1ff012f676492a031af80f2ac1170d5738e669048ea0e7d9853e3a9f6c9e99.

The independent receipt calculation verified 82,357 directed observations, 8 duplicate penalties, 2,076 attenuated responses and 22,866 cited and placebo comparisons. Positive unscaled contrasts occurred on 20,574 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.118602, mean placebo minus cited log probability 2.349597, active fraction 0.295754, and mean squared placebo drift 0.116192. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## q9_cfbind_g015_v2 step=312 elapsed=1.363h · 2026-12-21T12:50:55Z

Verified 312 optimizer updates and 79,872 sampled responses. Mean training accuracy was 81.36%, with 4 invalid traces and 0 at the token limit. The ranks generated 4,777,335 tokens. Mean update time was 15.28 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order f1af9abcf362912c43f46ea1075321864f898b8d89d3612860e8d990014fcd18. Adapter f8ef06f7d0032c6d19d02b35abb2d80c143d7d8950128b37e461215ca88c82fa. Snapshot 0fec416aeeaef81f8deb84d291deff7c4910a7bc29ed22f0327fb1cae9bae2d6 across 17 files. Audit c3a3e742835fc74335d7e824e5c3801997d7eeaf246960fd4fa9b596065bb1ab. Signed rank receipts d27d42b437430d27d7e84a1666eb10d955ada071545fa8416308ee2c7b2c6a1d.

The independent receipt calculation verified 129,419 directed observations, 12 duplicate penalties, 2,694 attenuated responses and 36,140 cited and placebo comparisons. Positive unscaled contrasts occurred on 32,550 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.114071, mean placebo minus cited log probability 2.880040, active fraction 0.272842, and mean squared placebo drift 0.203799. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## q9_cfbind_g015_v2 step=400 elapsed=1.732h · 2026-12-21T12:51:03Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 81.75%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,133,755 tokens. Mean update time was 15.24 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter ec1805b23bfc747b589f7d469f6bbade17b3f5996aa669c320aad53ee424a032. Snapshot e7824d3047e888e79b37600a6b75f03b879aa44ebd096d176aa1df71b589a01c across 17 files. Audit ad59b3a1edd3e45d5d75c391c0174124f1116432a148a24be1960a5a8e6a8531. Signed rank receipts ea622f6a5304e9fa7f2a7b976a93a91ad91f6359dba9ba2cc4ffbd445ce126d8.

The independent receipt calculation verified 166,254 directed observations, 22 duplicate penalties, 3,228 attenuated responses and 46,572 cited and placebo comparisons. Positive unscaled contrasts occurred on 41,935 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.113909, mean placebo minus cited log probability 3.200007, active fraction 0.266753, and mean squared placebo drift 0.279259. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## q9_cfbind_g015_v2 step=514 elapsed=2.206h · 2026-12-21T12:51:11Z

Verified 514 optimizer updates and 131,584 sampled responses. Mean training accuracy was 82.16%, with 7 invalid traces and 0 at the token limit. The ranks generated 7,875,601 tokens. Mean update time was 15.17 seconds. Highest policy allocation was 42.61 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 67868b065d718708908af6b44bc6e43f7eb7183e3c57c819463a93da2d0fc76a. Adapter 89e68ed08bfb3b3c3898bdb9925c70f5248f0235c8cdf817e800e6eee59f944f. Snapshot 1075509e54c5fd7344ae9d709f0e31eac9359c5a46eaf080ad83ab54ee097c4a across 17 files. Audit f1d4222701abafe1d4cf71a613b43314bd5048810b7e215eae9f159db14f70d8. Signed rank receipts 9abae3e671266a1b74621694b88ef27f94db66b7777bc578e6345f95d68a865f.

The independent receipt calculation verified 213,162 directed observations, 30 duplicate penalties, 3,785 attenuated responses and 60,251 cited and placebo comparisons. Positive unscaled contrasts occurred on 54,203 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.112860, mean placebo minus cited log probability 3.578624, active fraction 0.258678, and mean squared placebo drift 0.350830. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## q9_cfbind_g015_v2 step=600 elapsed=2.562h · 2026-12-21T12:51:25Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 82.48%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,190,493 tokens. Mean update time was 15.13 seconds. Highest policy allocation was 42.61 GiB. Status COMPLETED.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 41a0a7f7cee98cf8e991191b6bcc1cf98f9c54bd56bcbe558d5b7bd8c663f37f. Snapshot b933a3828a8ff38e1ed391eacb687760232285efb5a27b1e9b625473ee6bc79f across 13 files. Audit 9b77c713e47277a9fa992f2446d348e990620845fa1adb8889eabdbf9820bc8c. Signed rank receipts 82e3d84ab5b7157250be87bde06437ed17609f8eb49d89d988d36479a7870e55.

The independent receipt calculation verified 248,355 directed observations, 37 duplicate penalties, 4,092 attenuated responses and 70,634 cited and placebo comparisons. Positive unscaled contrasts occurred on 63,568 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.111774, mean placebo minus cited log probability 3.778795, active fraction 0.253419, and mean squared placebo drift 0.370543. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## Start q9_cfbind_g015_v2 clinical evaluation · 2026-12-21T12:51:44Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_cfbind_g015_v2. Adapter SHA-256 is 41a0a7f7cee98cf8e991191b6bcc1cf98f9c54bd56bcbe558d5b7bd8c663f37f.

## Verify first answers for q9_cfbind_g015_v2 · 2026-12-21T13:05:06Z

Qwen3.5-9B with CausalDDx-Gentle-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,069 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 229 | 35.70 | 15.04 | 19.49 | 4.95 | — | — |
| Derm7pt | structured | 395 | 0 | 75.44 | 59.03 | 57.19 | 64.36 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 75.44 | 59.03 | 57.19 | 64.36 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 81.81 | — | 54.21 | — | 90.66 | 60.73 |
| Derm7pt checklist | structured | 2765 | 0 | 81.92 | — | 49.70 | — | 92.69 | 58.33 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 81.92 | — | 49.70 | — | 92.69 | 58.33 |
| SkinCon | raw | 31008 | 0 | 93.14 | — | 32.82 | — | 93.72 | 61.49 |
| SkinCon | structured | 31008 | 0 | 93.80 | — | 33.09 | — | 94.57 | 63.27 |
| SkinCon | structured-closed-retry | 31008 | 0 | 93.80 | — | 33.09 | — | 94.57 | 63.27 |
| IU-Xray | raw | 607 | 0 | 98.02 | — | 57.25 | — | 99.46 | 87.50 |
| IU-Xray | structured | 607 | 0 | 98.19 | — | 58.79 | — | 99.64 | 88.42 |
| IU-Xray | structured-closed-retry | 607 | 0 | 98.19 | — | 58.79 | — | 99.64 | 88.42 |
| MedThinkVQA | raw | 720 | 672 | 3.06 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 44.17 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 44.17 | — | — | — | — | — |
| DDI | raw | 656 | 45 | 57.32 | 60.72 | 57.27 | 67.84 | — | — |
| DDI V–VI | raw | 207 | 28 | 50.72 | 51.20 | 50.57 | 52.08 | — | — |
| DDI | structured | 656 | 0 | 64.48 | 65.38 | 61.12 | 67.25 | — | — |
| DDI V–VI | structured | 207 | 0 | 62.32 | 59.47 | 56.27 | 54.17 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 64.48 | 65.38 | 61.12 | 67.25 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 62.32 | 59.47 | 56.27 | 54.17 | — | — |
| Fitzpatrick17k | raw | 3000 | 123 | 75.37 | 75.37 | 76.71 | 66.40 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 77.73 | 77.73 | 77.57 | 69.13 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 77.73 | 77.73 | 77.57 | 69.13 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter 41a0a7f7cee98cf8e991191b6bcc1cf98f9c54bd56bcbe558d5b7bd8c663f37f. Prediction set 349ea42cf907d3ba5d5d4f7b42f47759c66d437e70aaae0ef45735e86caf50ab. Clinical replay 1c89c24d4ab6e97708228e6a421bf82d7735f78f50fddb1aa5eb2d2b743d240a.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | bbc8f2486373675fc9cd911cdfaaa367cf548082b1afb54a18ae972297b7e7f2 | 8bc1e5aa4cc1225f6060e3dcb1339dc90ae3d269a570cf370a857216680570de | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 1d98a91d4a33e9d42b3ce242c9b19183a69cc04bb2c16b27620a77263e19cec5 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 4885c3674254f43c3387c9bf1267cbfadb567afd83f6445886815bc8b692d9ea | 3d2e8aa0f37b9cb9f4857b7a3458a31c7abe1fc0b281290b84a44448d0f838c4 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 82c8e342e548b14e079960dbd961d2536181ff494a102fadd451c3924124d129 | e6919cfaae4e37e9ced945e7f299fad55d6af690fed573c760a107081fcd8c2a | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | affffa6b51ebd4410a117d5b78c8623fe2848715ad896264cf25e17933c6887b | 8cc3dbc9f1cd1e8d6ad831a7ea4ad9d079a366ba896c1e07f5b9638b4b5f46f9 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 728995752513682b7815726ab72b44f388eb41d62907ad16092b1d0b89052b3c | 55b28eeef6b1b70899e3abe780918c5bacb6d5a58863ced0566ffcdec852cac5 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 667e827fae2bf1db1d924a82cbf2cd0492e038b25b4635aea45bb8afd006e3ad | d7ee108799c7309f90251658a0495206c9fe4b6b76435f0361f3ecd052b5876c | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Start mg4_cfbind_g015_v2 · 2026-12-21T13:05:28Z

The 70-hour guard registered mg4_cfbind_g015_v2 at 2026-12-21T13:05:25.926220+00:00 with registered training source 60d1201a00c0637f400e714d6fe42c734674bdb6. The launch revision is 60d1201a00c0637f400e714d6fe42c734674bdb6. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.015. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d.

## Pair clinical outcomes for q9_cfbind_g015_v2 · 2026-12-21T13:06:04Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 1d08ab541b3da4ededd8b7f352dfe822b967b0fceaaddab37c6a6175acffc171.

### q9_cfbind_g015_v2 minus q9_outcome_acl_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+41a0a7f7cee98cf8e991191b6bcc1cf98f9c54bd56bcbe558d5b7bd8c663f37f. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.44 | 74.94 | +0.51 [-1.77, +2.78] |
| Derm7pt | BAcc | 395 | 395 | 59.03 | 57.20 | +1.84 [-2.38, +6.09] |
| Derm7pt | Macro F1 | 395 | 395 | 57.19 | 55.76 | +1.43 [-1.73, +4.75] |
| Derm7pt | Sensitivity | 395 | 395 | 64.36 | 60.40 | +3.96 [+0.00, +8.91] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.33 | 61.98 | -3.64 [-6.02, -1.49] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.69 | 89.21 | +3.48 [+2.52, +4.50] |
| SkinCon | Positive F1 | 31008 | 644 | 63.27 | 62.85 | +0.42 [-0.11, +0.97] |
| SkinCon | Specificity | 31008 | 644 | 94.57 | 94.42 | +0.15 [+0.04, +0.26] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.09 | 65.59 | +0.50 [-0.06, +1.05] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.81 | 93.58 | +0.23 [+0.11, +0.36] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.35 | 28.28 | +1.08 [-1.04, +3.40] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.30 | 97.44 | -0.14 [-0.32, +0.03] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.17 | 43.33 | +0.83 [-0.28, +1.94] |
| DDI | Acc | 656 | 656 | 64.48 | 61.74 | +2.74 [+0.30, +5.19] |
| DDI | BAcc | 656 | 656 | 65.38 | 64.85 | +0.53 [-2.38, +3.34] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 71.35 | -4.09 [-9.09, +0.60] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 59.42 | +2.90 [-1.45, +7.25] |
| DDI-V-VI | BAcc | 207 | 207 | 59.47 | 59.04 | +0.43 [-5.70, +6.57] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 58.33 | -4.17 [-15.79, +7.14] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.73 | 77.67 | +0.07 [-0.90, +1.00] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.73 | 77.67 | +0.07 [-0.91, +1.02] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 69.13 | 70.20 | -1.07 [-2.61, +0.41] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 35.70 | 21.27 | +14.43 [+10.38, +18.73] |
| Derm7pt | BAcc | 395 | 395 | 15.04 | 9.56 | +5.49 [+3.38, +7.75] |
| Derm7pt | Macro F1 | 395 | 395 | 19.49 | 14.98 | +4.51 [+1.64, +7.62] |
| Derm7pt | Sensitivity | 395 | 395 | 4.95 | 9.90 | -4.95 [-9.90, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 60.73 | 61.95 | -1.22 [-3.34, +0.85] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.66 | 88.00 | +2.66 [+1.73, +3.62] |
| SkinCon | Positive F1 | 31008 | 644 | 61.49 | 62.00 | -0.51 [-1.04, +0.03] |
| SkinCon | Specificity | 31008 | 644 | 93.72 | 94.04 | -0.32 [-0.43, -0.20] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.50 | 64.91 | -0.41 [-0.93, +0.11] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.01 | 93.25 | -0.23 [-0.36, -0.11] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.71 | 28.04 | +1.67 [-0.77, +4.39] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.28 | 96.90 | -0.62 [-0.85, -0.41] |
| IU-Xray | Positive F1 | 607 | 338 | 87.50 | 87.23 | +0.27 [-2.68, +3.49] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 3.06 | 5.28 | -2.22 [-3.33, -1.25] |
| DDI | Acc | 656 | 656 | 57.32 | 58.54 | -1.22 [-3.51, +1.07] |
| DDI | BAcc | 656 | 656 | 60.72 | 62.49 | -1.77 [-4.25, +0.61] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 70.76 | -2.92 [-7.18, +1.14] |
| DDI-V-VI | Acc | 207 | 207 | 50.72 | 54.59 | -3.86 [-8.70, +0.97] |
| DDI-V-VI | BAcc | 207 | 207 | 51.20 | 54.44 | -3.24 [-9.32, +2.74] |
| DDI-V-VI | Sensitivity | 207 | 207 | 52.08 | 54.17 | -2.08 [-13.04, +8.89] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.37 | 75.63 | -0.27 [-1.20, +0.67] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.37 | 75.63 | -0.27 [-1.20, +0.67] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.40 | 67.20 | -0.80 [-2.31, +0.69] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.44 | 74.94 | +0.51 [-1.77, +2.78] |
| Derm7pt | BAcc | 395 | 395 | 59.03 | 57.20 | +1.84 [-2.38, +6.09] |
| Derm7pt | Macro F1 | 395 | 395 | 57.19 | 55.59 | +1.60 [-1.57, +4.89] |
| Derm7pt | Sensitivity | 395 | 395 | 64.36 | 60.40 | +3.96 [+0.00, +8.91] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.33 | 61.98 | -3.64 [-6.02, -1.49] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.69 | 89.21 | +3.48 [+2.52, +4.50] |
| SkinCon | Positive F1 | 31008 | 644 | 63.27 | 62.85 | +0.42 [-0.11, +0.97] |
| SkinCon | Specificity | 31008 | 644 | 94.57 | 94.42 | +0.15 [+0.04, +0.26] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.09 | 65.59 | +0.50 [-0.06, +1.05] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.81 | 93.58 | +0.23 [+0.11, +0.36] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.35 | 28.28 | +1.08 [-1.04, +3.40] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.30 | 97.44 | -0.14 [-0.32, +0.03] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.17 | 43.33 | +0.83 [-0.28, +1.94] |
| DDI | Acc | 656 | 656 | 64.48 | 61.74 | +2.74 [+0.30, +5.19] |
| DDI | BAcc | 656 | 656 | 65.38 | 64.85 | +0.53 [-2.38, +3.34] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 71.35 | -4.09 [-9.09, +0.60] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 59.42 | +2.90 [-1.45, +7.25] |
| DDI-V-VI | BAcc | 207 | 207 | 59.47 | 59.04 | +0.43 [-5.70, +6.57] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 58.33 | -4.17 [-15.79, +7.14] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.73 | 77.67 | +0.07 [-0.90, +1.00] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.73 | 77.67 | +0.07 [-0.91, +1.02] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 69.13 | 70.20 | -1.07 [-2.61, +0.41] |

### q9_cfbind_g015_v2 minus q9_sonly_v1

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+41a0a7f7cee98cf8e991191b6bcc1cf98f9c54bd56bcbe558d5b7bd8c663f37f. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+1a27a80dc3d720279cf948be526b6467b398e5fd192330594c9b77d41188c8ab.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.44 | 76.71 | -1.27 [-3.29, +0.76] |
| Derm7pt | BAcc | 395 | 395 | 59.03 | 60.13 | -1.09 [-6.50, +4.32] |
| Derm7pt | Macro F1 | 395 | 395 | 57.19 | 60.70 | -3.51 [-8.84, +1.90] |
| Derm7pt | Sensitivity | 395 | 395 | 64.36 | 64.36 | +0.00 [-2.97, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.33 | 58.99 | -0.66 [-2.44, +1.06] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.69 | 93.80 | -1.11 [-1.74, -0.53] |
| SkinCon | Positive F1 | 31008 | 644 | 63.27 | 64.00 | -0.73 [-1.32, -0.13] |
| SkinCon | Specificity | 31008 | 644 | 94.57 | 95.13 | -0.57 [-0.67, -0.46] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.09 | 66.71 | -0.62 [-1.18, -0.06] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.81 | 94.35 | -0.53 [-0.65, -0.41] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.35 | 27.59 | +1.77 [-1.35, +5.26] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.30 | 97.98 | -0.68 [-0.92, -0.46] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.17 | 43.47 | +0.69 [-0.42, +1.81] |
| DDI | Acc | 656 | 656 | 64.48 | 60.52 | +3.96 [+1.98, +6.10] |
| DDI | BAcc | 656 | 656 | 65.38 | 63.64 | +1.73 [-0.39, +3.81] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 70.18 | -2.92 [-6.42, +0.53] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 57.00 | +5.31 [+1.45, +9.18] |
| DDI-V-VI | BAcc | 207 | 207 | 59.47 | 57.47 | +2.00 [-1.91, +5.42] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 58.33 | -4.17 [-10.64, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.73 | 78.60 | -0.87 [-1.60, -0.13] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.73 | 78.60 | -0.87 [-1.60, -0.15] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 69.13 | 71.93 | -2.80 [-3.99, -1.65] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 35.70 | 32.66 | +3.04 [-0.76, +6.84] |
| Derm7pt | BAcc | 395 | 395 | 15.04 | 15.66 | -0.61 [-2.92, +1.71] |
| Derm7pt | Macro F1 | 395 | 395 | 19.49 | 22.37 | -2.88 [-6.09, +0.13] |
| Derm7pt | Sensitivity | 395 | 395 | 4.95 | 20.79 | -15.84 [-22.77, -8.91] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 60.73 | 59.23 | +1.50 [-0.63, +3.73] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.66 | 92.88 | -2.23 [-3.01, -1.50] |
| SkinCon | Positive F1 | 31008 | 644 | 61.49 | 63.46 | -1.97 [-2.58, -1.34] |
| SkinCon | Specificity | 31008 | 644 | 93.72 | 94.79 | -1.07 [-1.20, -0.94] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.50 | 66.30 | -1.80 [-2.39, -1.21] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.01 | 94.06 | -1.05 [-1.19, -0.91] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.71 | 29.01 | +0.70 [-2.38, +4.13] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.28 | 97.41 | -1.13 [-1.43, -0.85] |
| IU-Xray | Positive F1 | 607 | 338 | 87.50 | 87.23 | +0.27 [-2.72, +3.51] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 3.06 | 3.33 | -0.28 [-0.83, +0.28] |
| DDI | Acc | 656 | 656 | 57.32 | 53.51 | +3.81 [+1.83, +5.79] |
| DDI | BAcc | 656 | 656 | 60.72 | 57.58 | +3.15 [+1.39, +4.97] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 66.08 | +1.75 [-0.62, +4.44] |
| DDI-V-VI | Acc | 207 | 207 | 50.72 | 46.86 | +3.86 [+0.48, +7.73] |
| DDI-V-VI | BAcc | 207 | 207 | 51.20 | 48.68 | +2.52 [-1.09, +6.27] |
| DDI-V-VI | Sensitivity | 207 | 207 | 52.08 | 52.08 | +0.00 [-6.06, +6.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.37 | 74.37 | +1.00 [+0.23, +1.80] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.37 | 74.37 | +1.00 [+0.23, +1.79] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.40 | 66.80 | -0.40 [-1.59, +0.80] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.44 | 76.71 | -1.27 [-3.29, +0.76] |
| Derm7pt | BAcc | 395 | 395 | 59.03 | 60.13 | -1.09 [-6.50, +4.32] |
| Derm7pt | Macro F1 | 395 | 395 | 57.19 | 60.70 | -3.51 [-8.84, +1.90] |
| Derm7pt | Sensitivity | 395 | 395 | 64.36 | 64.36 | +0.00 [-2.97, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.33 | 58.99 | -0.66 [-2.44, +1.06] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.69 | 93.80 | -1.11 [-1.74, -0.53] |
| SkinCon | Positive F1 | 31008 | 644 | 63.27 | 64.00 | -0.73 [-1.32, -0.13] |
| SkinCon | Specificity | 31008 | 644 | 94.57 | 95.13 | -0.57 [-0.67, -0.46] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.09 | 66.71 | -0.62 [-1.18, -0.06] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.81 | 94.35 | -0.53 [-0.65, -0.41] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.35 | 27.59 | +1.77 [-1.35, +5.26] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.30 | 97.98 | -0.68 [-0.92, -0.46] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.17 | 43.47 | +0.69 [-0.42, +1.81] |
| DDI | Acc | 656 | 656 | 64.48 | 60.52 | +3.96 [+1.98, +6.10] |
| DDI | BAcc | 656 | 656 | 65.38 | 63.64 | +1.73 [-0.39, +3.81] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 70.18 | -2.92 [-6.42, +0.53] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 57.00 | +5.31 [+1.45, +9.18] |
| DDI-V-VI | BAcc | 207 | 207 | 59.47 | 57.47 | +2.00 [-1.91, +5.42] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 58.33 | -4.17 [-10.64, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.73 | 78.60 | -0.87 [-1.60, -0.13] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.73 | 78.60 | -0.87 [-1.60, -0.15] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 69.13 | 71.93 | -2.80 [-3.99, -1.65] |

### q9_cfbind_g015_v2 minus q9_cvc_enh_f015_v1

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+41a0a7f7cee98cf8e991191b6bcc1cf98f9c54bd56bcbe558d5b7bd8c663f37f. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+3eb8206e3a02c25b335264fbb02e141083bf2851a4363e7797e4b6e5b324e8a9.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.44 | 73.92 | +1.52 [-0.76, +3.80] |
| Derm7pt | BAcc | 395 | 395 | 59.03 | 56.80 | +2.23 [-3.34, +7.43] |
| Derm7pt | Macro F1 | 395 | 395 | 57.19 | 55.23 | +1.96 [-2.99, +6.59] |
| Derm7pt | Sensitivity | 395 | 395 | 64.36 | 59.41 | +4.95 [+0.99, +9.90] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.33 | 54.04 | +4.29 [+2.40, +6.29] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.69 | 94.48 | -1.79 [-2.42, -1.21] |
| SkinCon | Positive F1 | 31008 | 644 | 63.27 | 64.22 | -0.95 [-1.45, -0.44] |
| SkinCon | Specificity | 31008 | 644 | 94.57 | 95.06 | -0.49 [-0.59, -0.39] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.09 | 66.77 | -0.68 [-1.18, -0.17] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.81 | 94.26 | -0.44 [-0.56, -0.33] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.35 | 30.42 | -1.07 [-3.11, +1.28] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.30 | 97.96 | -0.67 [-0.88, -0.47] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.17 | 43.47 | +0.69 [-0.28, +1.67] |
| DDI | Acc | 656 | 656 | 64.48 | 63.87 | +0.61 [-1.07, +2.29] |
| DDI | BAcc | 656 | 656 | 65.38 | 66.10 | -0.72 [-2.81, +1.26] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 70.76 | -3.51 [-7.19, +0.00] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 61.84 | +0.48 [-2.42, +3.38] |
| DDI-V-VI | BAcc | 207 | 207 | 59.47 | 59.89 | -0.41 [-4.39, +3.44] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 56.25 | -2.08 [-9.52, +4.76] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.73 | 78.03 | -0.30 [-1.00, +0.40] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.73 | 78.03 | -0.30 [-1.01, +0.39] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 69.13 | 71.00 | -1.87 [-2.99, -0.76] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 35.70 | 20.76 | +14.94 [+10.63, +19.24] |
| Derm7pt | BAcc | 395 | 395 | 15.04 | 9.91 | +5.14 [+2.93, +7.50] |
| Derm7pt | Macro F1 | 395 | 395 | 19.49 | 15.61 | +3.88 [+0.91, +7.08] |
| Derm7pt | Sensitivity | 395 | 395 | 4.95 | 14.85 | -9.90 [-15.84, -4.95] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 60.73 | 56.29 | +4.44 [+2.18, +6.83] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.66 | 94.05 | -3.39 [-4.31, -2.55] |
| SkinCon | Positive F1 | 31008 | 644 | 61.49 | 63.47 | -1.98 [-2.58, -1.38] |
| SkinCon | Specificity | 31008 | 644 | 93.72 | 94.69 | -0.97 [-1.10, -0.84] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.50 | 66.24 | -1.73 [-2.30, -1.19] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.01 | 93.95 | -0.94 [-1.08, -0.80] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.71 | 30.15 | -0.44 [-3.08, +2.41] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.28 | 97.38 | -1.10 [-1.39, -0.83] |
| IU-Xray | Positive F1 | 607 | 338 | 87.50 | 86.02 | +1.48 [-2.08, +5.86] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 3.06 | 3.33 | -0.28 [-0.69, +0.00] |
| DDI | Acc | 656 | 656 | 57.32 | 56.40 | +0.91 [-0.76, +2.59] |
| DDI | BAcc | 656 | 656 | 60.72 | 59.73 | +1.00 [-0.31, +2.39] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 66.67 | +1.17 [+0.00, +2.98] |
| DDI-V-VI | Acc | 207 | 207 | 50.72 | 49.28 | +1.45 [-1.45, +4.83] |
| DDI-V-VI | BAcc | 207 | 207 | 51.20 | 49.53 | +1.67 [-0.90, +4.83] |
| DDI-V-VI | Sensitivity | 207 | 207 | 52.08 | 50.00 | +2.08 [+0.00, +7.14] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.37 | 74.67 | +0.70 [+0.00, +1.43] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.37 | 74.67 | +0.70 [+0.00, +1.42] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.40 | 66.73 | -0.33 [-1.39, +0.73] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.44 | 73.92 | +1.52 [-0.76, +3.80] |
| Derm7pt | BAcc | 395 | 395 | 59.03 | 56.80 | +2.23 [-3.34, +7.43] |
| Derm7pt | Macro F1 | 395 | 395 | 57.19 | 55.23 | +1.96 [-2.99, +6.59] |
| Derm7pt | Sensitivity | 395 | 395 | 64.36 | 59.41 | +4.95 [+0.99, +9.90] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.33 | 54.04 | +4.29 [+2.40, +6.29] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.69 | 94.48 | -1.79 [-2.42, -1.21] |
| SkinCon | Positive F1 | 31008 | 644 | 63.27 | 64.22 | -0.95 [-1.45, -0.44] |
| SkinCon | Specificity | 31008 | 644 | 94.57 | 95.06 | -0.49 [-0.59, -0.39] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.09 | 66.77 | -0.68 [-1.18, -0.17] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.81 | 94.26 | -0.44 [-0.56, -0.33] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.35 | 30.42 | -1.07 [-3.11, +1.28] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.30 | 97.96 | -0.67 [-0.88, -0.47] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.17 | 43.47 | +0.69 [-0.28, +1.67] |
| DDI | Acc | 656 | 656 | 64.48 | 63.87 | +0.61 [-1.07, +2.29] |
| DDI | BAcc | 656 | 656 | 65.38 | 66.10 | -0.72 [-2.81, +1.26] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 70.76 | -3.51 [-7.19, +0.00] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 61.84 | +0.48 [-2.42, +3.38] |
| DDI-V-VI | BAcc | 207 | 207 | 59.47 | 59.89 | -0.41 [-4.39, +3.44] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 56.25 | -2.08 [-9.52, +4.76] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.73 | 78.03 | -0.30 [-1.00, +0.40] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.73 | 78.03 | -0.30 [-1.01, +0.39] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 69.13 | 71.00 | -1.87 [-2.99, -0.76] |

### q9_cfbind_g015_v2 minus q9_cvc_acl_v4

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+41a0a7f7cee98cf8e991191b6bcc1cf98f9c54bd56bcbe558d5b7bd8c663f37f. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.44 | 76.20 | -0.76 [-2.78, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 59.03 | 60.73 | -1.70 [-5.79, +2.29] |
| Derm7pt | Macro F1 | 395 | 395 | 57.19 | 58.18 | -0.99 [-4.03, +1.95] |
| Derm7pt | Sensitivity | 395 | 395 | 64.36 | 62.38 | +1.98 [+0.00, +4.95] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.33 | 57.75 | +0.58 [-0.91, +2.15] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.69 | 93.42 | -0.73 [-1.26, -0.20] |
| SkinCon | Positive F1 | 31008 | 644 | 63.27 | 62.85 | +0.42 [-0.11, +0.95] |
| SkinCon | Specificity | 31008 | 644 | 94.57 | 94.36 | +0.21 [+0.11, +0.31] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.09 | 65.56 | +0.53 [-0.03, +1.08] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.81 | 93.52 | +0.30 [+0.18, +0.42] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.35 | 29.01 | +0.35 [-1.42, +2.27] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.30 | 97.41 | -0.11 [-0.27, +0.06] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.17 | 45.14 | -0.97 [-2.36, +0.42] |
| DDI | Acc | 656 | 656 | 64.48 | 63.57 | +0.91 [-0.91, +2.74] |
| DDI | BAcc | 656 | 656 | 65.38 | 64.95 | +0.43 [-1.65, +2.45] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 67.84 | -0.58 [-4.10, +2.78] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 62.32 | +0.00 [-3.38, +3.38] |
| DDI-V-VI | BAcc | 207 | 207 | 59.47 | 58.02 | +1.45 [-2.81, +6.15] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 50.00 | +4.17 [-3.85, +12.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.73 | 78.27 | -0.53 [-1.33, +0.27] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.73 | 78.27 | -0.53 [-1.33, +0.27] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 69.13 | 70.40 | -1.27 [-2.55, +0.00] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 35.70 | 4.05 | +31.65 [+27.59, +35.44] |
| Derm7pt | BAcc | 395 | 395 | 15.04 | 1.67 | +13.37 [+11.11, +15.86] |
| Derm7pt | Macro F1 | 395 | 395 | 19.49 | 3.14 | +16.35 [+12.99, +19.84] |
| Derm7pt | Sensitivity | 395 | 395 | 4.95 | 1.98 | +2.97 [+0.00, +6.93] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 60.73 | 58.47 | +2.26 [+0.39, +4.26] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.66 | 92.59 | -1.94 [-2.74, -1.16] |
| SkinCon | Positive F1 | 31008 | 644 | 61.49 | 62.51 | -1.02 [-1.53, -0.50] |
| SkinCon | Specificity | 31008 | 644 | 93.72 | 94.11 | -0.39 [-0.50, -0.28] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.50 | 65.33 | -0.83 [-1.33, -0.33] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.01 | 93.30 | -0.29 [-0.42, -0.17] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.71 | 29.31 | +0.39 [-1.97, +3.18] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.28 | 97.01 | -0.73 [-0.97, -0.51] |
| IU-Xray | Positive F1 | 607 | 338 | 87.50 | 86.02 | +1.48 [-2.08, +5.86] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 3.06 | 2.08 | +0.97 [+0.28, +1.67] |
| DDI | Acc | 656 | 656 | 57.32 | 54.42 | +2.90 [+0.61, +5.03] |
| DDI | BAcc | 656 | 656 | 60.72 | 57.44 | +3.28 [+1.14, +5.45] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 63.74 | +4.09 [+1.00, +7.60] |
| DDI-V-VI | Acc | 207 | 207 | 50.72 | 48.31 | +2.42 [-1.45, +6.76] |
| DDI-V-VI | BAcc | 207 | 207 | 51.20 | 46.72 | +4.48 [+0.19, +9.36] |
| DDI-V-VI | Sensitivity | 207 | 207 | 52.08 | 43.75 | +8.33 [+1.89, +17.07] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.37 | 71.17 | +4.20 [+3.20, +5.20] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.37 | 71.17 | +4.20 [+3.21, +5.21] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.40 | 61.80 | +4.60 [+3.15, +6.09] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.44 | 76.20 | -0.76 [-2.78, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 59.03 | 60.73 | -1.70 [-5.79, +2.29] |
| Derm7pt | Macro F1 | 395 | 395 | 57.19 | 58.18 | -0.99 [-4.03, +1.95] |
| Derm7pt | Sensitivity | 395 | 395 | 64.36 | 62.38 | +1.98 [+0.00, +4.95] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.33 | 57.75 | +0.58 [-0.91, +2.15] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.69 | 93.42 | -0.73 [-1.26, -0.20] |
| SkinCon | Positive F1 | 31008 | 644 | 63.27 | 62.85 | +0.42 [-0.11, +0.95] |
| SkinCon | Specificity | 31008 | 644 | 94.57 | 94.36 | +0.21 [+0.11, +0.31] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.09 | 65.56 | +0.53 [-0.03, +1.08] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.81 | 93.52 | +0.30 [+0.18, +0.42] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.35 | 29.01 | +0.35 [-1.42, +2.27] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.30 | 97.41 | -0.11 [-0.27, +0.06] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.17 | 45.14 | -0.97 [-2.36, +0.42] |
| DDI | Acc | 656 | 656 | 64.48 | 63.57 | +0.91 [-0.91, +2.74] |
| DDI | BAcc | 656 | 656 | 65.38 | 64.95 | +0.43 [-1.65, +2.45] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 67.84 | -0.58 [-4.10, +2.78] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 62.32 | +0.00 [-3.38, +3.38] |
| DDI-V-VI | BAcc | 207 | 207 | 59.47 | 58.02 | +1.45 [-2.81, +6.15] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 50.00 | +4.17 [-3.85, +12.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.73 | 78.27 | -0.53 [-1.33, +0.27] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.73 | 78.27 | -0.53 [-1.33, +0.27] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 69.13 | 70.40 | -1.27 [-2.55, +0.00] |

## mg4_cfbind_g015_v2 step=3 elapsed=0.056h · 2026-12-21T13:09:37Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 78.91%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,554 tokens. Mean update time was 20.19 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter a202d8ac30a40714083217a7e98451a404b59e633bec11c4f620c358d2cf6108. Snapshot d2afc5735b1e24c8af1f342525d524bf2875fc83d0262f8a46b1e8f6f7c975af across 17 files. Audit 6a7cac98cab007b8d3bc54e338e677b018f4c350a164d121fd30388b82033fca. Signed rank receipts 35f04ad20381e36e8f5369dc7d7669c93d1be265c6c397ec446063219e9d7796.

The independent receipt calculation verified 1,289 directed observations, 2 duplicate penalties, 65 attenuated responses and 322 cited and placebo comparisons. Positive unscaled contrasts occurred on 246 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.246958, mean placebo minus cited log probability 0.513810, active fraction 0.762830, and mean squared placebo drift 0.050720. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g015_v2 step=100 elapsed=0.532h · 2026-12-21T13:38:16Z

Verified 100 optimizer updates and 25,600 sampled responses. Mean training accuracy was 74.77%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,565,352 tokens. Mean update time was 17.71 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b7d251005389dc242f768f8f550fa576f6fa0d9f3c5b0a85dd77b22a07126551. Adapter a753c528138162771f3fa63c393abb5246d03760b1361ed39a665251d41bcaf9. Snapshot c06da91705af366267e2ef2da96fc81a54e6ec20054ea1f1b591dabda9849a1a across 17 files. Audit 2bbfc9ac857bc14cc083d0a967ab8b7a905b4e2dfb3f9f458ee38ec391ad70f9. Signed rank receipts de0434eb44f1f3a4245a7ff9e36dfc9d7b8e6971b618b455f4e88e75a2c46a93.

The independent receipt calculation verified 43,407 directed observations, 22 duplicate penalties, 2,212 attenuated responses and 10,349 cited and placebo comparisons. Positive unscaled contrasts occurred on 7,730 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.238834, mean placebo minus cited log probability 0.853060, active fraction 0.714486, and mean squared placebo drift 0.167326. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g015_v2 step=198 elapsed=1.009h · 2026-12-21T14:06:53Z

Verified 198 optimizer updates and 50,688 sampled responses. Mean training accuracy was 75.57%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,113,769 tokens. Mean update time was 17.59 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 97d917f2cef94d8f43cbb0949d4fe7144bd23923f8857d348748be267787313b. Adapter 65fa4cc2001b186145937c73dd8c0f417e0a9b37b345ea97c52e6b7251dee047. Snapshot a6f07d049940442a5b6c911e90e289a1670f894711f5e3a1a72066365a60e8fe across 17 files. Audit 4a11e5263b6545f8983fd710aefe228682eebbab99574d561c6af2cb78ecc730. Signed rank receipts c8e91fd20a51e83161197749d1495a38b4ad443ecb3a370e5adb8e58b23b6da1.

The independent receipt calculation verified 86,097 directed observations, 46 duplicate penalties, 3,553 attenuated responses and 20,969 cited and placebo comparisons. Positive unscaled contrasts occurred on 15,040 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.247734, mean placebo minus cited log probability 0.951937, active fraction 0.699783, and mean squared placebo drift 0.439949. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g015_v2 step=200 elapsed=1.019h · 2026-12-21T14:07:35Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 75.62%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,145,241 tokens. Mean update time was 17.59 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 7ed3ee9d3641428395c4feae50d7ae2e12bc84ff8aafe4d96f3ed16ca104bf6a. Snapshot 839101f23e8d6b2afcc18af145cba58da9231d168085a27215fea0129e21dc0c across 17 files. Audit 476cdf3a539c5f741f78f55ff72c2ee378f6ab84c762a05c58d8860a20aa558a. Signed rank receipts c28020f5deb6703f26e8e5fce1f4cfb76e43e30ddaddae8543d55cbe0a94ba48.

The independent receipt calculation verified 86,941 directed observations, 46 duplicate penalties, 3,580 attenuated responses and 21,199 cited and placebo comparisons. Positive unscaled contrasts occurred on 15,204 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.247941, mean placebo minus cited log probability 0.951621, active fraction 0.698983, and mean squared placebo drift 0.437491. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g015_v2 step=298 elapsed=1.494h · 2026-12-21T14:36:00Z

Verified 298 optimizer updates and 76,288 sampled responses. Mean training accuracy was 76.14%, with 3 invalid traces and 0 at the token limit. The ranks generated 4,712,665 tokens. Mean update time was 17.53 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order f73581f1a72b37ce1470f30804a41266a72e9b26ceadade10996aceea4dcc918. Adapter ee1acb7c796fc0df7af2c42e1b06b666281ef144852cae9a3e82708d05b3cfb5. Snapshot 56634edb816e26550c18211b9db85e0c9a7e6021f3917e50cac1fef7aff85276 across 17 files. Audit c37a23ba7847c0258d22a847d47f54559900afacece91351e8c2d2f95125a34b. Signed rank receipts 27760dfcc5f41fbcf27966b008df91aa64307796fb70c0e5aa38f1b92761d5fc.

The independent receipt calculation verified 130,300 directed observations, 65 duplicate penalties, 4,728 attenuated responses and 31,954 cited and placebo comparisons. Positive unscaled contrasts occurred on 23,137 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.250752, mean placebo minus cited log probability 0.872890, active fraction 0.685489, and mean squared placebo drift 0.406144. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g015_v2 step=396 elapsed=1.968h · 2026-12-21T15:04:26Z

Verified 396 optimizer updates and 101,376 sampled responses. Mean training accuracy was 76.50%, with 4 invalid traces and 0 at the token limit. The ranks generated 6,276,976 tokens. Mean update time was 17.49 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 47fd416002985de0c507c405b57679631588523891c1d7e2a022ea0c7186586e. Adapter 05aa899fb245be5aa3026f8cbb2ca2ad0e79cc6aef0f3a33627823dd38e03bb6. Snapshot 109769a82afbd5b69d17923e52ad21134cae2017a4a90ad702d226d5786b761a across 17 files. Audit 90dbced56a8daa681410f3ac2c2150a8e0a80845d556f52fc08774f7880de321. Signed rank receipts 0b1aef636d42588d2aee8ed997574aecfad46e63c92101d8e14f67f95881cf89.

The independent receipt calculation verified 173,351 directed observations, 90 duplicate penalties, 5,901 attenuated responses and 42,693 cited and placebo comparisons. Positive unscaled contrasts occurred on 30,704 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.251341, mean placebo minus cited log probability 0.915540, active fraction 0.668931, and mean squared placebo drift 0.426948. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g015_v2 step=400 elapsed=1.988h · 2026-12-21T15:05:38Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 76.53%, with 4 invalid traces and 0 at the token limit. The ranks generated 6,341,053 tokens. Mean update time was 17.50 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter 2bcaf8731d5317bb0ee4228bfb57de6f4770e99b1d8f5d2b301c9c4e24be9546. Snapshot 4b073487d557f692e4187e93019d78a767351095dae39c936530088c557a7c59 across 17 files. Audit 29483d0265ff5241639390a0fd0e706f37033180f91b23aebc4b8008f7ba0697. Signed rank receipts 2fa03718cc0c5ab96686ebb11e9e6a311a821f173b81f075e5828e92699031ee.

The independent receipt calculation verified 175,109 directed observations, 90 duplicate penalties, 5,930 attenuated responses and 43,143 cited and placebo comparisons. Positive unscaled contrasts occurred on 31,037 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.251444, mean placebo minus cited log probability 0.914348, active fraction 0.667824, and mean squared placebo drift 0.433669. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g015_v2 step=498 elapsed=2.462h · 2026-12-21T15:34:08Z

Verified 498 optimizer updates and 127,488 sampled responses. Mean training accuracy was 76.76%, with 4 invalid traces and 0 at the token limit. The ranks generated 7,894,023 tokens. Mean update time was 17.48 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 86d92d8f556581f0eeb8b8e9846597da563752590dd42678896accd9d83013fd. Adapter 07967638daddcf2e79d18ac18e8c4a1807036fe467797f85820e20ef33121c85. Snapshot 1ea3a7d81278698781a06c88bb5f417b23e0dbbf57fe9fa7a7d4fd63db8fd70b across 17 files. Audit e5caab6458f30b5a307158970a6cc606be5f89bb0b72b9210a563046d4da8bf9. Signed rank receipts 1e45059ed7af3804d815a3ae6485d1fc127b98a3d00db3c56842986b50b8d73f.

The independent receipt calculation verified 217,417 directed observations, 104 duplicate penalties, 6,822 attenuated responses and 53,943 cited and placebo comparisons. Positive unscaled contrasts occurred on 39,014 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.250017, mean placebo minus cited log probability 0.893592, active fraction 0.652591, and mean squared placebo drift 0.460178. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g015_v2 step=597 elapsed=2.940h · 2026-12-21T16:02:50Z

Verified 597 optimizer updates and 152,832 sampled responses. Mean training accuracy was 77.12%, with 5 invalid traces and 0 at the token limit. The ranks generated 9,468,352 tokens. Mean update time was 17.45 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 94859b17978811359f806522f96154c67078919f370fbc8def3b4f4908f9fdf9. Adapter 170710264353b889e7a5d01d6062fb71b40023b3da49509ab5954bcd6299eb76. Snapshot bdab8041763cb6d996931797fa91ded2864052b97212c75005c6af825c5f0541 across 17 files. Audit 18889f4bb194f82b6b256663bc2f8cf4c4aadbd6da6711d8c41ed8f96da54519. Signed rank receipts a8e8f461e46fdaa3397f187ec2998d898f49c516c65d1b08d6dd138fd99e4634.

The independent receipt calculation verified 260,335 directed observations, 115 duplicate penalties, 7,535 attenuated responses and 65,097 cited and placebo comparisons. Positive unscaled contrasts occurred on 47,064 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.250011, mean placebo minus cited log probability 0.856178, active fraction 0.640205, and mean squared placebo drift 0.710290. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_cfbind_g015_v2 step=600 elapsed=2.955h · 2026-12-21T16:03:43Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 77.12%, with 5 invalid traces and 0 at the token limit. The ranks generated 9,515,455 tokens. Mean update time was 17.45 seconds. Highest policy allocation was 32.65 GiB. Status COMPLETED.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter b2bb92668ef9e1d87e241261e9206d4c494630d6a555957a3e16bc9f49b9ef29. Snapshot bdcc4b7c74cd0cc9f02adb533a9e93a2b5b86ba563166ef00978e41a79b5eebe across 13 files. Audit de586e1760e54836788497e66ad80baf5a1bfdabd2009a8ebe63dd38d814f6b2. Signed rank receipts a03cfa1b33384a2654d1ff01d2e7531a9ce7d954f30d4d9641009aefccc8b938.

The independent receipt calculation verified 261,605 directed observations, 115 duplicate penalties, 7,557 attenuated responses and 65,441 cited and placebo comparisons. Positive unscaled contrasts occurred on 47,310 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.250327, mean placebo minus cited log probability 0.854232, active fraction 0.640117, and mean squared placebo drift 0.712177. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## Start mg4_cfbind_g015_v2 clinical evaluation · 2026-12-21T16:04:04Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_mg4_cfbind_g015_v2. Adapter SHA-256 is b2bb92668ef9e1d87e241261e9206d4c494630d6a555957a3e16bc9f49b9ef29.

## Verify first answers for mg4_cfbind_g015_v2 · 2026-12-21T16:18:19Z

MedGemma-4B with CausalDDx-Gentle-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 598 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 1 | 55.44 | 20.00 | 14.29 | 0.00 | — | — |
| Derm7pt | structured | 395 | 0 | 68.61 | 55.51 | 54.15 | 48.51 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 68.61 | 55.51 | 54.15 | 48.51 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 78.95 | — | 38.11 | — | 95.50 | 41.92 |
| Derm7pt checklist | structured | 2765 | 0 | 79.82 | — | 46.58 | — | 91.92 | 52.47 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 79.82 | — | 46.58 | — | 91.92 | 52.47 |
| SkinCon | raw | 31008 | 0 | 94.25 | — | 28.17 | — | 95.55 | 62.93 |
| SkinCon | structured | 31008 | 0 | 91.69 | — | 27.50 | — | 92.30 | 56.34 |
| SkinCon | structured-closed-retry | 31008 | 0 | 91.69 | — | 27.50 | — | 92.30 | 56.34 |
| IU-Xray | raw | 607 | 0 | 97.53 | — | 54.49 | — | 99.46 | 83.87 |
| IU-Xray | structured | 607 | 0 | 97.69 | — | 55.52 | — | 99.28 | 85.42 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.69 | — | 55.52 | — | 99.28 | 85.42 |
| MedThinkVQA | raw | 720 | 306 | 25.14 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 44.44 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 44.44 | — | — | — | — | — |
| DDI | raw | 656 | 52 | 71.04 | 54.67 | 57.14 | 20.47 | — | — |
| DDI V–VI | raw | 207 | 27 | 69.08 | 52.24 | 56.69 | 20.83 | — | — |
| DDI | structured | 656 | 0 | 68.75 | 63.34 | 62.20 | 52.05 | — | — |
| DDI V–VI | structured | 207 | 0 | 68.12 | 56.70 | 56.49 | 35.42 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 68.75 | 63.34 | 62.20 | 52.05 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 68.12 | 56.70 | 56.49 | 35.42 | — | — |
| Fitzpatrick17k | raw | 3000 | 239 | 56.07 | 56.07 | 53.11 | 23.87 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 75.20 | 75.20 | 74.84 | 63.20 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 75.20 | 75.20 | 74.84 | 63.20 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter b2bb92668ef9e1d87e241261e9206d4c494630d6a555957a3e16bc9f49b9ef29. Prediction set ea0d9d12b235a996abf6381c3112826516b848e634d0093764b037cb6c6cf667. Clinical replay c76db2655d8d0187c4e2ef0b29d4e0d749db64ea05f2973a828a5a4073f83a24.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 8c78ba6fab99748ca276dfe20611bf9eec6e65525e14264bf63099c0de648cda | 8b50b9e7cb0c6b58370c4173da22cca361559c06b8f939e8d71a467f3fecc7ef | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 6e3ce2e700edfe01a2702febc3c689b805c59ed3d9a02532a17d18ca77950af6 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 89aa4d0f8c8e1216ee0cf5db0685187b64eef5a1ab6777b945727ebae8de02f9 | 5dcff870dd361fc33c8ffab10cbd1bb3585ffdf1fb98814c5e3c71541670b121 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | ae94363319e277cc6b3cafc12743937fd7080ad583fd9934b4d1567290ec00f9 | 533b378f84de1aaa0042e26837ee04bd341ddfe112ce9b0dc3c87cb309957d02 | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | 7bcb594e443225981f98d5d790823fa2c47efa2dbc1e8b2f99180eaa54a40492 | 23322b1563f623eb648a1f0288b51cfa3add784cdf76b7605dfec7b4798a9f16 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | eac8d43af1ace535064294ae2b756d46374d97d91aca8caa10d682ae2ac10091 | 75152bdc3713deb0e700998648627b56c201eb6354eb41daba30686d6d39871a | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 54fea4f2fbcf6c3ad3de7d85142df6f7f82b331dfcda01920ea068dbb10bdd91 | fbbff3f7df62dd698b8c72f1a5e888c526b8d914acb82d6696df6acadca319b0 | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Start q9_sonly_ont_v2 · 2026-12-21T16:18:42Z

The 70-hour guard registered q9_sonly_ont_v2 at 2026-12-21T16:18:40.362542+00:00 with registered training source 60d1201a00c0637f400e714d6fe42c734674bdb6. The launch revision is 60d1201a00c0637f400e714d6fe42c734674bdb6. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.0. Reader support. The paired intervention flag is False. The training recipe is a2b43d6436d739628117046cc316dea12ab26a9a80acc3391fbba71c11fa316c.

## Pair clinical outcomes for mg4_cfbind_g015_v2 · 2026-12-21T16:19:18Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 cf4547d2bb2635e5b82befde5d584fec59f5338b8b04c8e2e3d6172fbc4982dc.

### mg4_cfbind_g015_v2 minus mg4_outcome_acl_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+b2bb92668ef9e1d87e241261e9206d4c494630d6a555957a3e16bc9f49b9ef29. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.61 | 69.62 | -1.01 [-3.80, +1.77] |
| Derm7pt | BAcc | 395 | 395 | 55.51 | 55.62 | -0.12 [-6.82, +6.64] |
| Derm7pt | Macro F1 | 395 | 395 | 54.15 | 54.40 | -0.26 [-6.24, +5.57] |
| Derm7pt | Sensitivity | 395 | 395 | 48.51 | 52.48 | -3.96 [-8.91, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.47 | 54.26 | -1.79 [-4.19, +0.51] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.92 | 91.19 | +0.73 [-0.20, +1.65] |
| SkinCon | Positive F1 | 31008 | 644 | 56.34 | 59.97 | -3.63 [-4.28, -3.00] |
| SkinCon | Specificity | 31008 | 644 | 92.30 | 93.55 | -1.25 [-1.44, -1.06] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.04 | 62.92 | +0.11 [-0.40, +0.61] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.79 | 92.70 | +0.10 [-0.04, +0.23] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 15.61 | 25.85 | -10.24 [-13.27, -7.24] |
| SkinCon_unseen | Specificity | 6460 | 644 | 90.54 | 96.64 | -6.11 [-6.79, -5.43] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.33 | +2.08 [+0.00, +5.76] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 44.44 | 44.31 | +0.14 [-1.81, +2.09] |
| DDI | Acc | 656 | 656 | 68.75 | 66.16 | +2.59 [-0.46, +5.64] |
| DDI | BAcc | 656 | 656 | 63.34 | 61.97 | +1.37 [-2.35, +4.98] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 53.22 | -1.17 [-7.73, +5.20] |
| DDI-V-VI | Acc | 207 | 207 | 68.12 | 64.25 | +3.86 [-1.93, +9.66] |
| DDI-V-VI | BAcc | 207 | 207 | 56.70 | 54.91 | +1.79 [-6.30, +9.94] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 37.50 | -2.08 [-17.02, +12.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.20 | 76.77 | -1.57 [-2.80, -0.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.20 | 76.77 | -1.57 [-2.81, -0.32] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.20 | 66.47 | -3.27 [-5.26, -1.30] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 55.44 | 0.76 | +54.68 [+53.67, +55.44] |
| Derm7pt | BAcc | 395 | 395 | 20.00 | 1.65 | +18.35 [+15.66, +20.00] |
| Derm7pt | Macro F1 | 395 | 395 | 14.29 | 2.88 | +11.41 [+7.18, +14.29] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 1.98 | -1.98 [-4.95, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 41.92 | 56.15 | -14.23 [-18.41, -10.24] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.50 | 88.82 | +6.68 [+5.38, +8.05] |
| SkinCon | Positive F1 | 31008 | 644 | 62.93 | 58.12 | +4.81 [+3.86, +5.77] |
| SkinCon | Specificity | 31008 | 644 | 95.55 | 92.71 | +2.84 [+2.64, +3.04] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.62 | 60.76 | +4.86 [+3.91, +5.85] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.82 | 91.67 | +3.15 [+2.93, +3.38] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.51 | 27.13 | -0.63 [-4.67, +3.17] |
| SkinCon_unseen | Specificity | 6460 | 644 | 98.17 | 96.47 | +1.70 [+1.34, +2.11] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 85.71 | -1.84 [-6.97, +2.71] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.10 | +0.36 [+0.00, +0.91] |
| MedThinkVQA | Acc | 720 | 720 | 25.14 | 18.89 | +6.25 [+4.03, +8.47] |
| DDI | Acc | 656 | 656 | 71.04 | 57.77 | +13.26 [+10.06, +16.46] |
| DDI | BAcc | 656 | 656 | 54.67 | 45.32 | +9.35 [+6.03, +12.64] |
| DDI | Sensitivity | 656 | 656 | 20.47 | 19.30 | +1.17 [-4.27, +6.57] |
| DDI-V-VI | Acc | 207 | 207 | 69.08 | 54.11 | +14.98 [+8.70, +21.27] |
| DDI-V-VI | BAcc | 207 | 207 | 52.24 | 43.22 | +9.02 [+2.36, +15.49] |
| DDI-V-VI | Sensitivity | 207 | 207 | 20.83 | 22.92 | -2.08 [-13.21, +8.62] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 56.07 | 54.73 | +1.33 [-0.07, +2.73] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 56.07 | 54.73 | +1.33 [-0.07, +2.71] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 23.87 | 29.93 | -6.07 [-8.01, -4.16] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.61 | 69.62 | -1.01 [-3.80, +1.77] |
| Derm7pt | BAcc | 395 | 395 | 55.51 | 55.62 | -0.12 [-6.82, +6.64] |
| Derm7pt | Macro F1 | 395 | 395 | 54.15 | 54.40 | -0.26 [-6.24, +5.57] |
| Derm7pt | Sensitivity | 395 | 395 | 48.51 | 52.48 | -3.96 [-8.91, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.47 | 54.26 | -1.79 [-4.19, +0.51] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.92 | 91.19 | +0.73 [-0.20, +1.65] |
| SkinCon | Positive F1 | 31008 | 644 | 56.34 | 59.97 | -3.63 [-4.28, -3.00] |
| SkinCon | Specificity | 31008 | 644 | 92.30 | 93.55 | -1.25 [-1.44, -1.06] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.04 | 62.92 | +0.11 [-0.40, +0.61] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.79 | 92.70 | +0.10 [-0.04, +0.23] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 15.61 | 25.85 | -10.24 [-13.27, -7.24] |
| SkinCon_unseen | Specificity | 6460 | 644 | 90.54 | 96.64 | -6.11 [-6.79, -5.43] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.33 | +2.08 [+0.00, +5.76] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 44.44 | 44.31 | +0.14 [-1.81, +2.09] |
| DDI | Acc | 656 | 656 | 68.75 | 66.16 | +2.59 [-0.46, +5.64] |
| DDI | BAcc | 656 | 656 | 63.34 | 61.97 | +1.37 [-2.35, +4.98] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 53.22 | -1.17 [-7.73, +5.20] |
| DDI-V-VI | Acc | 207 | 207 | 68.12 | 64.25 | +3.86 [-1.93, +9.66] |
| DDI-V-VI | BAcc | 207 | 207 | 56.70 | 54.91 | +1.79 [-6.30, +9.94] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 37.50 | -2.08 [-17.02, +12.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.20 | 76.77 | -1.57 [-2.80, -0.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.20 | 76.77 | -1.57 [-2.81, -0.32] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.20 | 66.47 | -3.27 [-5.26, -1.30] |

### mg4_cfbind_g015_v2 minus mg4_sonly_v1

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+b2bb92668ef9e1d87e241261e9206d4c494630d6a555957a3e16bc9f49b9ef29. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.61 | 69.87 | -1.27 [-3.80, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 55.51 | 57.14 | -1.63 [-6.79, +3.22] |
| Derm7pt | Macro F1 | 395 | 395 | 54.15 | 56.02 | -1.87 [-6.46, +2.36] |
| Derm7pt | Sensitivity | 395 | 395 | 48.51 | 50.50 | -1.98 [-6.93, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.47 | 47.74 | +4.73 [+2.47, +7.16] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.92 | 94.63 | -2.71 [-3.66, -1.83] |
| SkinCon | Positive F1 | 31008 | 644 | 56.34 | 57.38 | -1.04 [-1.60, -0.49] |
| SkinCon | Specificity | 31008 | 644 | 92.30 | 92.91 | -0.61 [-0.76, -0.47] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.04 | 64.06 | -1.02 [-1.59, -0.47] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.79 | 93.37 | -0.58 [-0.72, -0.44] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 15.61 | 15.56 | +0.05 [-1.16, +1.32] |
| SkinCon_unseen | Specificity | 6460 | 644 | 90.54 | 91.25 | -0.72 [-1.17, -0.25] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.87 | +1.55 [-1.92, +5.98] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.44 | 44.17 | +0.28 [-0.97, +1.53] |
| DDI | Acc | 656 | 656 | 68.75 | 64.18 | +4.57 [+1.83, +7.32] |
| DDI | BAcc | 656 | 656 | 63.34 | 63.09 | +0.25 [-3.04, +3.43] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 60.82 | -8.77 [-14.47, -3.14] |
| DDI-V-VI | Acc | 207 | 207 | 68.12 | 65.22 | +2.90 [-1.93, +8.21] |
| DDI-V-VI | BAcc | 207 | 207 | 56.70 | 58.45 | -1.75 [-8.89, +5.43] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 45.83 | -10.42 [-24.14, +2.44] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.20 | 78.07 | -2.87 [-3.87, -1.90] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.20 | 78.07 | -2.87 [-3.84, -1.91] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.20 | 70.60 | -7.40 [-8.97, -5.92] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 55.44 | 0.51 | +54.94 [+54.18, +55.44] |
| Derm7pt | BAcc | 395 | 395 | 20.00 | 0.40 | +19.60 [+19.01, +20.00] |
| Derm7pt | Macro F1 | 395 | 395 | 14.29 | 0.78 | +13.51 [+12.38, +14.31] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 1.98 | -1.98 [-4.95, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 41.92 | 50.75 | -8.84 [-12.31, -5.67] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.50 | 93.13 | +2.37 [+1.46, +3.32] |
| SkinCon | Positive F1 | 31008 | 644 | 62.93 | 59.23 | +3.69 [+2.84, +4.55] |
| SkinCon | Specificity | 31008 | 644 | 95.55 | 93.36 | +2.19 [+2.00, +2.38] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.62 | 62.16 | +3.46 [+2.60, +4.35] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.82 | 92.49 | +2.33 [+2.13, +2.53] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.51 | 26.05 | +0.46 [-3.32, +3.98] |
| SkinCon_unseen | Specificity | 6460 | 644 | 98.17 | 96.48 | +1.69 [+1.33, +2.08] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 85.11 | -1.24 [-4.05, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.46 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 25.14 | 17.50 | +7.64 [+5.28, +10.00] |
| DDI | Acc | 656 | 656 | 71.04 | 59.60 | +11.43 [+8.84, +14.18] |
| DDI | BAcc | 656 | 656 | 54.67 | 44.66 | +10.00 [+7.13, +12.99] |
| DDI | Sensitivity | 656 | 656 | 20.47 | 13.45 | +7.02 [+2.14, +12.20] |
| DDI-V-VI | Acc | 207 | 207 | 69.08 | 52.66 | +16.43 [+10.63, +21.74] |
| DDI-V-VI | BAcc | 207 | 207 | 52.24 | 39.37 | +12.87 [+7.41, +18.38] |
| DDI-V-VI | Sensitivity | 207 | 207 | 20.83 | 14.58 | +6.25 [-2.22, +15.56] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 56.07 | 52.23 | +3.83 [+2.53, +5.13] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 56.07 | 52.23 | +3.83 [+2.56, +5.13] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 23.87 | 25.13 | -1.27 [-3.10, +0.60] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.61 | 69.87 | -1.27 [-3.80, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 55.51 | 57.14 | -1.63 [-6.79, +3.22] |
| Derm7pt | Macro F1 | 395 | 395 | 54.15 | 55.87 | -1.73 [-6.28, +2.49] |
| Derm7pt | Sensitivity | 395 | 395 | 48.51 | 50.50 | -1.98 [-6.93, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.47 | 47.74 | +4.73 [+2.47, +7.16] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.92 | 94.63 | -2.71 [-3.66, -1.83] |
| SkinCon | Positive F1 | 31008 | 644 | 56.34 | 57.38 | -1.04 [-1.60, -0.49] |
| SkinCon | Specificity | 31008 | 644 | 92.30 | 92.91 | -0.61 [-0.76, -0.47] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.04 | 64.06 | -1.02 [-1.59, -0.47] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.79 | 93.37 | -0.58 [-0.72, -0.44] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 15.61 | 15.56 | +0.05 [-1.16, +1.32] |
| SkinCon_unseen | Specificity | 6460 | 644 | 90.54 | 91.25 | -0.72 [-1.17, -0.25] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.87 | +1.55 [-1.92, +5.98] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.44 | 44.17 | +0.28 [-0.97, +1.53] |
| DDI | Acc | 656 | 656 | 68.75 | 64.18 | +4.57 [+1.83, +7.32] |
| DDI | BAcc | 656 | 656 | 63.34 | 63.09 | +0.25 [-3.04, +3.43] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 60.82 | -8.77 [-14.47, -3.14] |
| DDI-V-VI | Acc | 207 | 207 | 68.12 | 65.22 | +2.90 [-1.93, +8.21] |
| DDI-V-VI | BAcc | 207 | 207 | 56.70 | 58.45 | -1.75 [-8.89, +5.43] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 45.83 | -10.42 [-24.14, +2.44] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.20 | 78.07 | -2.87 [-3.87, -1.90] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.20 | 78.07 | -2.87 [-3.84, -1.91] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.20 | 70.60 | -7.40 [-8.97, -5.92] |

### mg4_cfbind_g015_v2 minus mg4_cvc_enh_f015_v1

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+b2bb92668ef9e1d87e241261e9206d4c494630d6a555957a3e16bc9f49b9ef29. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+29a12f576dc7fe22d0b596b6ad1c90d848e6242af5f965fe6f0ab207e93b9e3f.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.61 | 69.62 | -1.01 [-3.54, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 55.51 | 56.69 | -1.18 [-6.67, +4.12] |
| Derm7pt | Macro F1 | 395 | 395 | 54.15 | 55.46 | -1.31 [-6.33, +3.77] |
| Derm7pt | Sensitivity | 395 | 395 | 48.51 | 48.51 | +0.00 [-3.96, +3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.47 | 58.02 | -5.55 [-9.31, -2.09] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.92 | 74.73 | +17.18 [+15.38, +18.97] |
| SkinCon | Positive F1 | 31008 | 644 | 56.34 | 49.11 | +7.23 [+6.46, +7.99] |
| SkinCon | Specificity | 31008 | 644 | 92.30 | 89.08 | +3.23 [+2.93, +3.52] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.04 | 62.25 | +0.79 [+0.21, +1.35] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.79 | 92.52 | +0.27 [+0.10, +0.45] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 15.61 | 10.17 | +5.43 [+2.99, +7.83] |
| SkinCon_unseen | Specificity | 6460 | 644 | 90.54 | 76.63 | +13.90 [+12.73, +15.07] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.33 | +2.08 [-2.91, +7.71] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [-0.37, +0.77] |
| MedThinkVQA | Acc | 720 | 720 | 44.44 | 44.03 | +0.42 [-0.97, +1.81] |
| DDI | Acc | 656 | 656 | 68.75 | 65.09 | +3.66 [+0.91, +6.55] |
| DDI | BAcc | 656 | 656 | 63.34 | 64.09 | -0.74 [-4.08, +2.61] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 61.99 | -9.94 [-15.91, -4.02] |
| DDI-V-VI | Acc | 207 | 207 | 68.12 | 64.25 | +3.86 [-0.97, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 56.70 | 55.64 | +1.06 [-5.93, +8.07] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 39.58 | -4.17 [-17.39, +8.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.20 | 77.50 | -2.30 [-3.33, -1.27] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.20 | 77.50 | -2.30 [-3.31, -1.27] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.20 | 70.07 | -6.87 [-8.46, -5.28] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 55.44 | 14.43 | +41.01 [+37.97, +44.05] |
| Derm7pt | BAcc | 395 | 395 | 20.00 | 22.89 | -2.89 [-8.81, +2.84] |
| Derm7pt | Macro F1 | 395 | 395 | 14.29 | 20.82 | -6.53 [-11.57, -1.60] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 23.76 | -23.76 [-32.67, -15.84] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 41.92 | 45.85 | -3.93 [-6.74, -1.32] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.50 | 94.77 | +0.73 [-0.09, +1.54] |
| SkinCon | Positive F1 | 31008 | 644 | 62.93 | 59.86 | +3.07 [+2.25, +3.89] |
| SkinCon | Specificity | 31008 | 644 | 95.55 | 93.58 | +1.97 [+1.79, +2.14] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.62 | 62.54 | +3.09 [+2.23, +3.94] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.82 | 92.63 | +2.18 [+1.99, +2.38] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.51 | 27.21 | -0.70 [-4.34, +2.53] |
| SkinCon_unseen | Specificity | 6460 | 644 | 98.17 | 96.99 | +1.18 [+0.87, +1.50] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.33 | +0.54 [-2.92, +4.11] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.10 | +0.36 [+0.00, +0.90] |
| MedThinkVQA | Acc | 720 | 720 | 25.14 | 36.67 | -11.53 [-14.17, -8.89] |
| DDI | Acc | 656 | 656 | 71.04 | 63.57 | +7.47 [+5.03, +10.06] |
| DDI | BAcc | 656 | 656 | 54.67 | 48.10 | +6.57 [+3.95, +9.38] |
| DDI | Sensitivity | 656 | 656 | 20.47 | 15.79 | +4.68 [+0.00, +9.33] |
| DDI-V-VI | Acc | 207 | 207 | 69.08 | 56.04 | +13.04 [+6.76, +19.32] |
| DDI-V-VI | BAcc | 207 | 207 | 52.24 | 42.30 | +9.94 [+3.83, +16.08] |
| DDI-V-VI | Sensitivity | 207 | 207 | 20.83 | 16.67 | +4.17 [-5.66, +14.29] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 56.07 | 54.33 | +1.73 [+0.63, +2.80] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 56.07 | 54.33 | +1.73 [+0.65, +2.80] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 23.87 | 23.73 | +0.13 [-1.42, +1.67] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.61 | 69.62 | -1.01 [-3.54, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 55.51 | 56.69 | -1.18 [-6.67, +4.12] |
| Derm7pt | Macro F1 | 395 | 395 | 54.15 | 55.31 | -1.17 [-6.13, +4.03] |
| Derm7pt | Sensitivity | 395 | 395 | 48.51 | 48.51 | +0.00 [-3.96, +3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.47 | 58.02 | -5.55 [-9.31, -2.09] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.92 | 74.73 | +17.18 [+15.38, +18.97] |
| SkinCon | Positive F1 | 31008 | 644 | 56.34 | 49.11 | +7.23 [+6.46, +7.99] |
| SkinCon | Specificity | 31008 | 644 | 92.30 | 89.08 | +3.23 [+2.93, +3.52] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.04 | 62.25 | +0.79 [+0.21, +1.35] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.79 | 92.52 | +0.27 [+0.10, +0.45] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 15.61 | 10.17 | +5.43 [+2.99, +7.83] |
| SkinCon_unseen | Specificity | 6460 | 644 | 90.54 | 76.63 | +13.90 [+12.73, +15.07] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.33 | +2.08 [-2.91, +7.71] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [-0.37, +0.77] |
| MedThinkVQA | Acc | 720 | 720 | 44.44 | 44.03 | +0.42 [-0.97, +1.81] |
| DDI | Acc | 656 | 656 | 68.75 | 65.09 | +3.66 [+0.91, +6.55] |
| DDI | BAcc | 656 | 656 | 63.34 | 64.09 | -0.74 [-4.08, +2.61] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 61.99 | -9.94 [-15.91, -4.02] |
| DDI-V-VI | Acc | 207 | 207 | 68.12 | 64.25 | +3.86 [-0.97, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 56.70 | 55.64 | +1.06 [-5.93, +8.07] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 39.58 | -4.17 [-17.39, +8.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.20 | 77.50 | -2.30 [-3.33, -1.27] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.20 | 77.50 | -2.30 [-3.31, -1.27] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.20 | 70.07 | -6.87 [-8.46, -5.28] |

### mg4_cfbind_g015_v2 minus mg4_cvc_acl_v4

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+b2bb92668ef9e1d87e241261e9206d4c494630d6a555957a3e16bc9f49b9ef29. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+25b624cc2f29b9fc57da8cdf0e6150b2f877fa4164d4f28bebd520c319be43ad.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.61 | 70.13 | -1.52 [-4.56, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 55.51 | 59.88 | -4.38 [-9.57, +0.26] |
| Derm7pt | Macro F1 | 395 | 395 | 54.15 | 57.24 | -3.09 [-7.61, +1.10] |
| Derm7pt | Sensitivity | 395 | 395 | 48.51 | 57.43 | -8.91 [-14.85, -3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.47 | 52.39 | +0.09 [-1.89, +2.04] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.92 | 92.64 | -0.73 [-1.52, +0.05] |
| SkinCon | Positive F1 | 31008 | 644 | 56.34 | 49.82 | +6.52 [+5.84, +7.19] |
| SkinCon | Specificity | 31008 | 644 | 92.30 | 89.24 | +3.07 [+2.85, +3.29] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.04 | 60.23 | +2.81 [+2.23, +3.37] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.79 | 91.47 | +1.33 [+1.16, +1.49] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 15.61 | 10.61 | +5.00 [+3.05, +6.86] |
| SkinCon_unseen | Specificity | 6460 | 644 | 90.54 | 81.17 | +9.37 [+8.57, +10.17] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.33 | +2.08 [+0.00, +5.76] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 44.44 | 44.44 | +0.00 [-1.67, +1.53] |
| DDI | Acc | 656 | 656 | 68.75 | 68.60 | +0.15 [-2.44, +2.74] |
| DDI | BAcc | 656 | 656 | 63.34 | 64.19 | -0.84 [-4.21, +2.47] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 54.97 | -2.92 [-8.94, +3.09] |
| DDI-V-VI | Acc | 207 | 207 | 68.12 | 67.15 | +0.97 [-3.86, +5.80] |
| DDI-V-VI | BAcc | 207 | 207 | 56.70 | 55.35 | +1.36 [-5.84, +8.73] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 33.33 | +2.08 [-11.67, +15.91] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.20 | 76.53 | -1.33 [-2.33, -0.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.20 | 76.53 | -1.33 [-2.33, -0.33] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.20 | 65.20 | -2.00 [-3.59, -0.40] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 55.44 | 2.78 | +52.66 [+51.14, +54.18] |
| Derm7pt | BAcc | 395 | 395 | 20.00 | 3.23 | +16.77 [+13.81, +18.81] |
| Derm7pt | Macro F1 | 395 | 395 | 14.29 | 5.18 | +9.11 [+5.24, +12.13] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 9.90 | -9.90 [-15.84, -4.95] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 41.92 | 54.38 | -12.47 [-16.38, -8.86] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.50 | 90.80 | +4.70 [+3.61, +5.85] |
| SkinCon | Positive F1 | 31008 | 644 | 62.93 | 55.46 | +7.46 [+6.40, +8.55] |
| SkinCon | Specificity | 31008 | 644 | 95.55 | 91.45 | +4.09 [+3.83, +4.36] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.62 | 58.73 | +6.90 [+5.86, +7.94] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.82 | 90.63 | +4.19 [+3.93, +4.45] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.51 | 24.79 | +1.72 [-3.02, +6.22] |
| SkinCon_unseen | Specificity | 6460 | 644 | 98.17 | 94.43 | +3.74 [+3.15, +4.37] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 84.85 | -0.98 [-6.39, +3.94] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 98.92 | +0.54 [+0.00, +1.25] |
| MedThinkVQA | Acc | 720 | 720 | 25.14 | 22.50 | +2.64 [+0.42, +4.86] |
| DDI | Acc | 656 | 656 | 71.04 | 65.24 | +5.79 [+3.51, +8.23] |
| DDI | BAcc | 656 | 656 | 54.67 | 48.48 | +6.19 [+3.53, +9.00] |
| DDI | Sensitivity | 656 | 656 | 20.47 | 13.45 | +7.02 [+2.38, +11.84] |
| DDI-V-VI | Acc | 207 | 207 | 69.08 | 62.32 | +6.76 [+1.45, +12.08] |
| DDI-V-VI | BAcc | 207 | 207 | 52.24 | 44.93 | +7.31 [+1.69, +13.57] |
| DDI-V-VI | Sensitivity | 207 | 207 | 20.83 | 12.50 | +8.33 [+0.00, +18.75] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 56.07 | 52.93 | +3.13 [+2.03, +4.20] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 56.07 | 52.93 | +3.13 [+2.03, +4.21] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 23.87 | 21.07 | +2.80 [+1.27, +4.32] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.61 | 70.13 | -1.52 [-4.56, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 55.51 | 59.88 | -4.38 [-9.57, +0.26] |
| Derm7pt | Macro F1 | 395 | 395 | 54.15 | 57.24 | -3.09 [-7.61, +1.10] |
| Derm7pt | Sensitivity | 395 | 395 | 48.51 | 57.43 | -8.91 [-14.85, -3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.47 | 52.39 | +0.09 [-1.89, +2.04] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.92 | 92.64 | -0.73 [-1.52, +0.05] |
| SkinCon | Positive F1 | 31008 | 644 | 56.34 | 49.82 | +6.52 [+5.84, +7.19] |
| SkinCon | Specificity | 31008 | 644 | 92.30 | 89.24 | +3.07 [+2.85, +3.29] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.04 | 60.23 | +2.81 [+2.23, +3.37] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.79 | 91.47 | +1.33 [+1.16, +1.49] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 15.61 | 10.61 | +5.00 [+3.05, +6.86] |
| SkinCon_unseen | Specificity | 6460 | 644 | 90.54 | 81.17 | +9.37 [+8.57, +10.17] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.33 | +2.08 [+0.00, +5.76] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 44.44 | 44.44 | +0.00 [-1.67, +1.53] |
| DDI | Acc | 656 | 656 | 68.75 | 68.60 | +0.15 [-2.44, +2.74] |
| DDI | BAcc | 656 | 656 | 63.34 | 64.19 | -0.84 [-4.21, +2.47] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 54.97 | -2.92 [-8.94, +3.09] |
| DDI-V-VI | Acc | 207 | 207 | 68.12 | 67.15 | +0.97 [-3.86, +5.80] |
| DDI-V-VI | BAcc | 207 | 207 | 56.70 | 55.35 | +1.36 [-5.84, +8.73] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 33.33 | +2.08 [-11.67, +15.91] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.20 | 76.53 | -1.33 [-2.33, -0.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.20 | 76.53 | -1.33 [-2.33, -0.33] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.20 | 65.20 | -2.00 [-3.59, -0.40] |

## q9_sonly_ont_v2 step=3 elapsed=0.048h · 2026-12-21T16:22:12Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 80.99%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,372 tokens. Mean update time was 11.23 seconds. Highest policy allocation was 41.80 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 9692f4d1431a608aabe1ae31d7d9a6b461245e8ec5ab5422d132fa1dbdf86b7f. Snapshot 45467cd83fddb261c98e4a73a466fa962478b3b62ce45a9f05ca322ba7c28cdd across 17 files. Audit 418ec8f7931f7a52c39471209c33fd778f83a724fd940aa2412433dd91c19526. Signed rank receipts f19cff6267b3f3821ef222f9a3c117818b494e635cffe2eeccf336e60d196914.

The independent receipt calculation verified 1,269 directed observations, 0 duplicate penalties, 47 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## q9_sonly_ont_v2 step=200 elapsed=0.515h · 2026-12-21T16:50:15Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 81.21%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,053,686 tokens. Mean update time was 8.57 seconds. Highest policy allocation was 42.20 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 9efe2ca94c3d57da40c5e0663b05349adf6aa88fb5f8be4a093eb24b1e3d2bfb. Snapshot 7d0b182b2f25f6a2bc082b11645da8292a8cbb46298b50d51b76f023945d902e across 17 files. Audit b3503ade90cef0a57eb1e20e92edd9d46e54f906d25a9eb733838cd050ae4e16. Signed rank receipts c867fededa795eefc7575d9db3a5059283edafb9fde8999df35dfc0e2ce34aec.

The independent receipt calculation verified 82,392 directed observations, 12 duplicate penalties, 1,872 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## q9_sonly_ont_v2 step=400 elapsed=0.973h · 2026-12-21T17:17:47Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 82.13%, with 7 invalid traces and 0 at the token limit. The ranks generated 6,145,368 tokens. Mean update time was 8.40 seconds. Highest policy allocation was 42.20 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter cf23c6dc12f881d8716faf20b6358c04347787a67d35c738699e3b90447b5491. Snapshot a82e5fc01c526af4da2828f0341007dcae766e2bf01674639f0de08bf9669fff across 17 files. Audit c795a087b6b2a2300271bf6e292fbb539be18bf7e35a25f1c5b719ef0b83d6ab. Signed rank receipts 30f93c1cd3e32c55946318ccf4b04be3d3f92c14f2f4acafe0c1d93add9219b1.

The independent receipt calculation verified 166,267 directed observations, 21 duplicate penalties, 2,815 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## q9_sonly_ont_v2 step=600 elapsed=1.417h · 2026-12-21T17:44:26Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 82.79%, with 8 invalid traces and 0 at the token limit. The ranks generated 9,182,892 tokens. Mean update time was 8.26 seconds. Highest policy allocation was 42.20 GiB. Status COMPLETED.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4. Snapshot 298a075b4fc442d7d24c8d95b18f333cd7a583f6ec1ad4e5a0c770b7605a5e46 across 13 files. Audit 51d028dfa3011ed3f4d072d59ed149704f7e89e8c81391233789d8d356a24760. Signed rank receipts 88cae03701be8d950b893a3a91895715080837a24ffe49319c08a039e625e990.

The independent receipt calculation verified 247,445 directed observations, 32 duplicate penalties, 3,596 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## Start q9_sonly_ont_v2 clinical evaluation · 2026-12-21T17:44:45Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_sonly_ont_v2. Adapter SHA-256 is 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4.

## Verify first answers for q9_sonly_ont_v2 · 2026-12-21T17:58:04Z

Qwen3.5-9B with S-Only-Ontology-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,159 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 262 | 29.11 | 15.02 | 22.31 | 26.73 | — | — |
| Derm7pt | structured | 395 | 0 | 75.95 | 61.58 | 58.61 | 67.33 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 75.95 | 61.58 | 58.61 | 67.33 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 81.84 | — | 48.95 | — | 92.98 | 57.67 |
| Derm7pt checklist | structured | 2765 | 0 | 82.35 | — | 49.40 | — | 93.90 | 58.00 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 82.35 | — | 49.40 | — | 93.90 | 58.00 |
| SkinCon | raw | 31008 | 0 | 94.11 | — | 34.90 | — | 94.99 | 64.15 |
| SkinCon | structured | 31008 | 0 | 94.31 | — | 34.70 | — | 95.30 | 64.52 |
| SkinCon | structured-closed-retry | 31008 | 0 | 94.31 | — | 34.70 | — | 95.30 | 64.52 |
| IU-Xray | raw | 607 | 0 | 97.86 | — | 57.26 | — | 99.64 | 86.02 |
| IU-Xray | structured | 607 | 0 | 97.86 | — | 57.26 | — | 99.64 | 86.02 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.86 | — | 57.26 | — | 99.64 | 86.02 |
| MedThinkVQA | raw | 720 | 659 | 3.47 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 43.19 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 43.19 | — | — | — | — | — |
| DDI | raw | 656 | 59 | 52.90 | 58.30 | 54.11 | 69.59 | — | — |
| DDI V–VI | raw | 207 | 39 | 46.86 | 49.41 | 49.06 | 54.17 | — | — |
| DDI | structured | 656 | 0 | 58.99 | 64.13 | 57.29 | 74.85 | — | — |
| DDI V–VI | structured | 207 | 0 | 57.97 | 61.01 | 54.65 | 66.67 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 58.99 | 64.13 | 57.29 | 74.85 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 57.97 | 61.01 | 54.65 | 66.67 | — | — |
| Fitzpatrick17k | raw | 3000 | 179 | 74.07 | 74.07 | 76.23 | 68.13 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 78.87 | 78.87 | 78.83 | 74.53 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 78.87 | 78.87 | 78.83 | 74.53 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4. Prediction set bc42966faa2ede90cba912ec9ad8f5de90603c476b1e21903b708d97b883e305. Clinical replay cc5b7e51443f84f5d2dcf3596912485b1755d3c4b0a5b07917bef2610c2d8f5b.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 3b9cb6001c352cc402c3e2532decc00f86d4ea143d82de7738ab4187e182613a | 8bc1e5aa4cc1225f6060e3dcb1339dc90ae3d269a570cf370a857216680570de | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 3dc16b915c24e43c4a2f705f143358706804976eb4bf066cd8e4cf8a41acae08 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 34c97e5950cf7a576b740246820e00d283cd95cc026518d7f3e8171eb1d5067f | 3d2e8aa0f37b9cb9f4857b7a3458a31c7abe1fc0b281290b84a44448d0f838c4 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | ae4070ab483d2b1e3e37970799d72832e719826afb2a36090b7f49db65eb74d6 | e6919cfaae4e37e9ced945e7f299fad55d6af690fed573c760a107081fcd8c2a | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | 7ab58b92aeffa0f9a5675aa28518378a4369a786b51adeaaf8fae34b2cfe6e4d | 8cc3dbc9f1cd1e8d6ad831a7ea4ad9d079a366ba896c1e07f5b9638b4b5f46f9 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | bc82d4b90b1ee893bc639d1914e0efc7794c647dda9a3f83318fd50d33a24a62 | 55b28eeef6b1b70899e3abe780918c5bacb6d5a58863ced0566ffcdec852cac5 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | d3f6fd0aa46bf4e0a9f56510835ca1b4a5b8bd4e1448c3c5290ff6e0966bcf65 | d7ee108799c7309f90251658a0495206c9fe4b6b76435f0361f3ecd052b5876c | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Start mg4_sonly_ont_v2 · 2026-12-21T17:58:27Z

The 70-hour guard registered mg4_sonly_ont_v2 at 2026-12-21T17:58:25.567504+00:00 with registered training source 60d1201a00c0637f400e714d6fe42c734674bdb6. The launch revision is 60d1201a00c0637f400e714d6fe42c734674bdb6. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.0. Reader support. The paired intervention flag is False. The training recipe is f4b3761f7314a1a77ed6c720bd26c4c389b47552f113e3163adc0e87fa411747.

## Pair clinical outcomes for q9_sonly_ont_v2 · 2026-12-21T17:59:12Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 4535a493b5fbebf92c2bad0a918ccc225130bbf7c250b188fae070d7099db26d.

### q9_sonly_ont_v2 minus q9_outcome_acl_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.95 | 74.94 | +1.01 [-1.52, +3.54] |
| Derm7pt | BAcc | 395 | 395 | 61.58 | 57.20 | +4.38 [+1.79, +7.16] |
| Derm7pt | Macro F1 | 395 | 395 | 58.61 | 55.76 | +2.85 [+0.21, +5.82] |
| Derm7pt | Sensitivity | 395 | 395 | 67.33 | 60.40 | +6.93 [+1.98, +11.88] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.00 | 61.98 | -3.97 [-6.38, -1.77] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.90 | 89.21 | +4.70 [+3.71, +5.72] |
| SkinCon | Positive F1 | 31008 | 644 | 64.52 | 62.85 | +1.68 [+1.08, +2.28] |
| SkinCon | Specificity | 31008 | 644 | 95.30 | 94.42 | +0.88 [+0.76, +1.00] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 67.13 | 65.59 | +1.54 [+0.95, +2.13] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.50 | 93.58 | +0.92 [+0.79, +1.05] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.57 | 28.28 | +0.29 [-2.53, +2.85] |
| SkinCon_unseen | Specificity | 6460 | 644 | 98.17 | 97.44 | +0.73 [+0.51, +0.97] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.19 | 43.33 | -0.14 [-1.11, +0.83] |
| DDI | Acc | 656 | 656 | 58.99 | 61.74 | -2.74 [-5.49, -0.15] |
| DDI | BAcc | 656 | 656 | 64.13 | 64.85 | -0.72 [-3.73, +2.28] |
| DDI | Sensitivity | 656 | 656 | 74.85 | 71.35 | +3.51 [-1.60, +8.74] |
| DDI-V-VI | Acc | 207 | 207 | 57.97 | 59.42 | -1.45 [-6.28, +3.38] |
| DDI-V-VI | BAcc | 207 | 207 | 61.01 | 59.04 | +1.97 [-4.21, +8.46] |
| DDI-V-VI | Sensitivity | 207 | 207 | 66.67 | 58.33 | +8.33 [-2.50, +20.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.87 | 77.67 | +1.20 [+0.20, +2.23] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.87 | 77.67 | +1.20 [+0.21, +2.21] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 74.53 | 70.20 | +4.33 [+2.79, +5.92] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 29.11 | 21.27 | +7.85 [+4.81, +11.14] |
| Derm7pt | BAcc | 395 | 395 | 15.02 | 9.56 | +5.46 [+3.40, +7.79] |
| Derm7pt | Macro F1 | 395 | 395 | 22.31 | 14.98 | +7.33 [+4.38, +10.55] |
| Derm7pt | Sensitivity | 395 | 395 | 26.73 | 9.90 | +16.83 [+9.90, +24.75] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 57.67 | 61.95 | -4.28 [-6.71, -2.05] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.98 | 88.00 | +4.99 [+3.98, +6.04] |
| SkinCon | Positive F1 | 31008 | 644 | 64.15 | 62.00 | +2.15 [+1.59, +2.72] |
| SkinCon | Specificity | 31008 | 644 | 94.99 | 94.04 | +0.96 [+0.83, +1.08] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.81 | 64.91 | +1.89 [+1.32, +2.46] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.23 | 93.25 | +0.98 [+0.84, +1.13] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.27 | 28.04 | +2.23 [+0.07, +4.22] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.76 | 96.90 | +0.86 [+0.62, +1.11] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 87.23 | -1.21 [-4.25, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 3.47 | 5.28 | -1.81 [-2.92, -0.97] |
| DDI | Acc | 656 | 656 | 52.90 | 58.54 | -5.64 [-8.23, -3.20] |
| DDI | BAcc | 656 | 656 | 58.30 | 62.49 | -4.19 [-7.10, -1.30] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 70.76 | -1.17 [-6.32, +3.91] |
| DDI-V-VI | Acc | 207 | 207 | 46.86 | 54.59 | -7.73 [-13.53, -2.42] |
| DDI-V-VI | BAcc | 207 | 207 | 49.41 | 54.44 | -5.03 [-12.91, +2.57] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 54.17 | +0.00 [-14.29, +14.29] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 74.07 | 75.63 | -1.57 [-2.57, -0.60] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 74.07 | 75.63 | -1.57 [-2.55, -0.58] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.13 | 67.20 | +0.93 [-0.60, +2.44] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.95 | 74.94 | +1.01 [-1.52, +3.54] |
| Derm7pt | BAcc | 395 | 395 | 61.58 | 57.20 | +4.38 [+1.79, +7.16] |
| Derm7pt | Macro F1 | 395 | 395 | 58.61 | 55.59 | +3.02 [+0.37, +5.95] |
| Derm7pt | Sensitivity | 395 | 395 | 67.33 | 60.40 | +6.93 [+1.98, +11.88] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.00 | 61.98 | -3.97 [-6.38, -1.77] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.90 | 89.21 | +4.70 [+3.71, +5.72] |
| SkinCon | Positive F1 | 31008 | 644 | 64.52 | 62.85 | +1.68 [+1.08, +2.28] |
| SkinCon | Specificity | 31008 | 644 | 95.30 | 94.42 | +0.88 [+0.76, +1.00] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 67.13 | 65.59 | +1.54 [+0.95, +2.13] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.50 | 93.58 | +0.92 [+0.79, +1.05] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.57 | 28.28 | +0.29 [-2.53, +2.85] |
| SkinCon_unseen | Specificity | 6460 | 644 | 98.17 | 97.44 | +0.73 [+0.51, +0.97] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.19 | 43.33 | -0.14 [-1.11, +0.83] |
| DDI | Acc | 656 | 656 | 58.99 | 61.74 | -2.74 [-5.49, -0.15] |
| DDI | BAcc | 656 | 656 | 64.13 | 64.85 | -0.72 [-3.73, +2.28] |
| DDI | Sensitivity | 656 | 656 | 74.85 | 71.35 | +3.51 [-1.60, +8.74] |
| DDI-V-VI | Acc | 207 | 207 | 57.97 | 59.42 | -1.45 [-6.28, +3.38] |
| DDI-V-VI | BAcc | 207 | 207 | 61.01 | 59.04 | +1.97 [-4.21, +8.46] |
| DDI-V-VI | Sensitivity | 207 | 207 | 66.67 | 58.33 | +8.33 [-2.50, +20.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.87 | 77.67 | +1.20 [+0.20, +2.23] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.87 | 77.67 | +1.20 [+0.21, +2.21] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 74.53 | 70.20 | +4.33 [+2.79, +5.92] |

### q9_sonly_ont_v2 minus q9_sonly_v1

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+1a27a80dc3d720279cf948be526b6467b398e5fd192330594c9b77d41188c8ab.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.95 | 76.71 | -0.76 [-3.04, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 61.58 | 60.13 | +1.46 [-3.77, +6.73] |
| Derm7pt | Macro F1 | 395 | 395 | 58.61 | 60.70 | -2.09 [-7.56, +3.23] |
| Derm7pt | Sensitivity | 395 | 395 | 67.33 | 64.36 | +2.97 [+0.00, +6.93] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.00 | 58.99 | -0.99 [-2.16, +0.10] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.90 | 93.80 | +0.10 [-0.30, +0.49] |
| SkinCon | Positive F1 | 31008 | 644 | 64.52 | 64.00 | +0.52 [+0.13, +0.91] |
| SkinCon | Specificity | 31008 | 644 | 95.30 | 95.13 | +0.16 [+0.09, +0.23] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 67.13 | 66.71 | +0.42 [+0.01, +0.82] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.50 | 94.35 | +0.15 [+0.07, +0.24] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.57 | 27.59 | +0.99 [+0.42, +1.63] |
| SkinCon_unseen | Specificity | 6460 | 644 | 98.17 | 97.98 | +0.19 [+0.08, +0.32] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.19 | 43.47 | -0.28 [-1.11, +0.42] |
| DDI | Acc | 656 | 656 | 58.99 | 60.52 | -1.52 [-3.35, +0.30] |
| DDI | BAcc | 656 | 656 | 64.13 | 63.64 | +0.48 [-1.29, +2.41] |
| DDI | Sensitivity | 656 | 656 | 74.85 | 70.18 | +4.68 [+1.80, +7.98] |
| DDI-V-VI | Acc | 207 | 207 | 57.97 | 57.00 | +0.97 [-2.42, +4.35] |
| DDI-V-VI | BAcc | 207 | 207 | 61.01 | 57.47 | +3.54 [-0.37, +8.14] |
| DDI-V-VI | Sensitivity | 207 | 207 | 66.67 | 58.33 | +8.33 [+1.89, +17.02] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.87 | 78.60 | +0.27 [-0.43, +0.97] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.87 | 78.60 | +0.27 [-0.43, +0.95] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 74.53 | 71.93 | +2.60 [+1.57, +3.66] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 29.11 | 32.66 | -3.54 [-6.08, -1.27] |
| Derm7pt | BAcc | 395 | 395 | 15.02 | 15.66 | -0.64 [-1.80, +0.61] |
| Derm7pt | Macro F1 | 395 | 395 | 22.31 | 22.37 | -0.06 [-1.39, +1.34] |
| Derm7pt | Sensitivity | 395 | 395 | 26.73 | 20.79 | +5.94 [+1.98, +10.89] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 57.67 | 59.23 | -1.56 [-2.70, -0.53] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.98 | 92.88 | +0.10 [-0.34, +0.53] |
| SkinCon | Positive F1 | 31008 | 644 | 64.15 | 63.46 | +0.69 [+0.29, +1.09] |
| SkinCon | Specificity | 31008 | 644 | 94.99 | 94.79 | +0.21 [+0.13, +0.29] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.81 | 66.30 | +0.51 [+0.09, +0.91] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.23 | 94.06 | +0.17 [+0.08, +0.26] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.27 | 29.01 | +1.26 [+0.02, +2.38] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.76 | 97.41 | +0.35 [+0.21, +0.51] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 87.23 | -1.21 [-4.14, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 3.47 | 3.33 | +0.14 [-0.28, +0.69] |
| DDI | Acc | 656 | 656 | 52.90 | 53.51 | -0.61 [-2.44, +1.22] |
| DDI | BAcc | 656 | 656 | 58.30 | 57.58 | +0.72 [-1.21, +2.68] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 66.08 | +3.51 [+0.56, +6.79] |
| DDI-V-VI | Acc | 207 | 207 | 46.86 | 46.86 | +0.00 [-3.38, +3.38] |
| DDI-V-VI | BAcc | 207 | 207 | 49.41 | 48.68 | +0.73 [-3.13, +4.88] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 52.08 | +2.08 [-4.76, +9.52] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 74.07 | 74.37 | -0.30 [-1.03, +0.43] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 74.07 | 74.37 | -0.30 [-1.03, +0.41] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.13 | 66.80 | +1.33 [+0.27, +2.41] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.95 | 76.71 | -0.76 [-3.04, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 61.58 | 60.13 | +1.46 [-3.77, +6.73] |
| Derm7pt | Macro F1 | 395 | 395 | 58.61 | 60.70 | -2.09 [-7.56, +3.23] |
| Derm7pt | Sensitivity | 395 | 395 | 67.33 | 64.36 | +2.97 [+0.00, +6.93] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.00 | 58.99 | -0.99 [-2.16, +0.10] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.90 | 93.80 | +0.10 [-0.30, +0.49] |
| SkinCon | Positive F1 | 31008 | 644 | 64.52 | 64.00 | +0.52 [+0.13, +0.91] |
| SkinCon | Specificity | 31008 | 644 | 95.30 | 95.13 | +0.16 [+0.09, +0.23] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 67.13 | 66.71 | +0.42 [+0.01, +0.82] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.50 | 94.35 | +0.15 [+0.07, +0.24] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.57 | 27.59 | +0.99 [+0.42, +1.63] |
| SkinCon_unseen | Specificity | 6460 | 644 | 98.17 | 97.98 | +0.19 [+0.08, +0.32] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.19 | 43.47 | -0.28 [-1.11, +0.42] |
| DDI | Acc | 656 | 656 | 58.99 | 60.52 | -1.52 [-3.35, +0.30] |
| DDI | BAcc | 656 | 656 | 64.13 | 63.64 | +0.48 [-1.29, +2.41] |
| DDI | Sensitivity | 656 | 656 | 74.85 | 70.18 | +4.68 [+1.80, +7.98] |
| DDI-V-VI | Acc | 207 | 207 | 57.97 | 57.00 | +0.97 [-2.42, +4.35] |
| DDI-V-VI | BAcc | 207 | 207 | 61.01 | 57.47 | +3.54 [-0.37, +8.14] |
| DDI-V-VI | Sensitivity | 207 | 207 | 66.67 | 58.33 | +8.33 [+1.89, +17.02] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.87 | 78.60 | +0.27 [-0.43, +0.97] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.87 | 78.60 | +0.27 [-0.43, +0.95] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 74.53 | 71.93 | +2.60 [+1.57, +3.66] |

### q9_sonly_ont_v2 minus q9_cvc_enh_f015_v1

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+3eb8206e3a02c25b335264fbb02e141083bf2851a4363e7797e4b6e5b324e8a9.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.95 | 73.92 | +2.03 [-0.76, +4.81] |
| Derm7pt | BAcc | 395 | 395 | 61.58 | 56.80 | +4.78 [+0.13, +8.95] |
| Derm7pt | Macro F1 | 395 | 395 | 58.61 | 55.23 | +3.38 [-1.28, +7.82] |
| Derm7pt | Sensitivity | 395 | 395 | 67.33 | 59.41 | +7.92 [+2.97, +13.86] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.00 | 54.04 | +3.96 [+2.00, +6.02] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.90 | 94.48 | -0.58 [-1.10, -0.10] |
| SkinCon | Positive F1 | 31008 | 644 | 64.52 | 64.22 | +0.30 [-0.20, +0.79] |
| SkinCon | Specificity | 31008 | 644 | 95.30 | 95.06 | +0.23 [+0.14, +0.32] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 67.13 | 66.77 | +0.36 [-0.16, +0.87] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.50 | 94.26 | +0.24 [+0.13, +0.35] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.57 | 30.42 | -1.85 [-4.45, +0.34] |
| SkinCon_unseen | Specificity | 6460 | 644 | 98.17 | 97.96 | +0.21 [+0.06, +0.35] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.19 | 43.47 | -0.28 [-1.25, +0.69] |
| DDI | Acc | 656 | 656 | 58.99 | 63.87 | -4.88 [-7.01, -2.90] |
| DDI | BAcc | 656 | 656 | 64.13 | 66.10 | -1.97 [-3.87, -0.04] |
| DDI | Sensitivity | 656 | 656 | 74.85 | 70.76 | +4.09 [+1.28, +7.25] |
| DDI-V-VI | Acc | 207 | 207 | 57.97 | 61.84 | -3.86 [-7.73, +0.00] |
| DDI-V-VI | BAcc | 207 | 207 | 61.01 | 59.89 | +1.12 [-3.41, +6.38] |
| DDI-V-VI | Sensitivity | 207 | 207 | 66.67 | 56.25 | +10.42 [+2.38, +20.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.87 | 78.03 | +0.83 [+0.13, +1.53] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.87 | 78.03 | +0.83 [+0.15, +1.51] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 74.53 | 71.00 | +3.53 [+2.46, +4.63] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 29.11 | 20.76 | +8.35 [+5.06, +11.90] |
| Derm7pt | BAcc | 395 | 395 | 15.02 | 9.91 | +5.11 [+3.12, +7.35] |
| Derm7pt | Macro F1 | 395 | 395 | 22.31 | 15.61 | +6.71 [+3.90, +9.74] |
| Derm7pt | Sensitivity | 395 | 395 | 26.73 | 14.85 | +11.88 [+5.94, +18.81] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 57.67 | 56.29 | +1.38 [-0.46, +3.31] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.98 | 94.05 | -1.06 [-1.69, -0.49] |
| SkinCon | Positive F1 | 31008 | 644 | 64.15 | 63.47 | +0.68 [+0.21, +1.15] |
| SkinCon | Specificity | 31008 | 644 | 94.99 | 94.69 | +0.30 [+0.21, +0.39] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.81 | 66.24 | +0.57 [+0.08, +1.06] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.23 | 93.95 | +0.28 [+0.17, +0.39] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.27 | 30.15 | +0.12 [-2.00, +1.92] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.76 | 97.38 | +0.38 [+0.22, +0.54] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 3.47 | 3.33 | +0.14 [-0.28, +0.69] |
| DDI | Acc | 656 | 656 | 52.90 | 56.40 | -3.51 [-5.49, -1.52] |
| DDI | BAcc | 656 | 656 | 58.30 | 59.73 | -1.42 [-3.45, +0.67] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 66.67 | +2.92 [-0.57, +6.52] |
| DDI-V-VI | Acc | 207 | 207 | 46.86 | 49.28 | -2.42 [-6.28, +1.45] |
| DDI-V-VI | BAcc | 207 | 207 | 49.41 | 49.53 | -0.12 [-5.41, +5.26] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 50.00 | +4.17 [-5.66, +14.29] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 74.07 | 74.67 | -0.60 [-1.33, +0.13] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 74.07 | 74.67 | -0.60 [-1.32, +0.13] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.13 | 66.73 | +1.40 [+0.27, +2.51] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.95 | 73.92 | +2.03 [-0.76, +4.81] |
| Derm7pt | BAcc | 395 | 395 | 61.58 | 56.80 | +4.78 [+0.13, +8.95] |
| Derm7pt | Macro F1 | 395 | 395 | 58.61 | 55.23 | +3.38 [-1.28, +7.82] |
| Derm7pt | Sensitivity | 395 | 395 | 67.33 | 59.41 | +7.92 [+2.97, +13.86] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.00 | 54.04 | +3.96 [+2.00, +6.02] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.90 | 94.48 | -0.58 [-1.10, -0.10] |
| SkinCon | Positive F1 | 31008 | 644 | 64.52 | 64.22 | +0.30 [-0.20, +0.79] |
| SkinCon | Specificity | 31008 | 644 | 95.30 | 95.06 | +0.23 [+0.14, +0.32] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 67.13 | 66.77 | +0.36 [-0.16, +0.87] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.50 | 94.26 | +0.24 [+0.13, +0.35] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.57 | 30.42 | -1.85 [-4.45, +0.34] |
| SkinCon_unseen | Specificity | 6460 | 644 | 98.17 | 97.96 | +0.21 [+0.06, +0.35] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.19 | 43.47 | -0.28 [-1.25, +0.69] |
| DDI | Acc | 656 | 656 | 58.99 | 63.87 | -4.88 [-7.01, -2.90] |
| DDI | BAcc | 656 | 656 | 64.13 | 66.10 | -1.97 [-3.87, -0.04] |
| DDI | Sensitivity | 656 | 656 | 74.85 | 70.76 | +4.09 [+1.28, +7.25] |
| DDI-V-VI | Acc | 207 | 207 | 57.97 | 61.84 | -3.86 [-7.73, +0.00] |
| DDI-V-VI | BAcc | 207 | 207 | 61.01 | 59.89 | +1.12 [-3.41, +6.38] |
| DDI-V-VI | Sensitivity | 207 | 207 | 66.67 | 56.25 | +10.42 [+2.38, +20.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.87 | 78.03 | +0.83 [+0.13, +1.53] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.87 | 78.03 | +0.83 [+0.15, +1.51] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 74.53 | 71.00 | +3.53 [+2.46, +4.63] |

### q9_sonly_ont_v2 minus q9_cvc_acl_v4

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.95 | 76.20 | -0.25 [-2.28, +1.77] |
| Derm7pt | BAcc | 395 | 395 | 61.58 | 60.73 | +0.85 [-1.00, +2.87] |
| Derm7pt | Macro F1 | 395 | 395 | 58.61 | 58.18 | +0.43 [-1.60, +2.53] |
| Derm7pt | Sensitivity | 395 | 395 | 67.33 | 62.38 | +4.95 [+0.99, +9.90] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.00 | 57.75 | +0.25 [-1.31, +1.84] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.90 | 93.42 | +0.48 [-0.10, +1.08] |
| SkinCon | Positive F1 | 31008 | 644 | 64.52 | 62.85 | +1.67 [+1.09, +2.27] |
| SkinCon | Specificity | 31008 | 644 | 95.30 | 94.36 | +0.94 [+0.83, +1.05] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 67.13 | 65.56 | +1.57 [+0.98, +2.16] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.50 | 93.52 | +0.99 [+0.86, +1.11] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.57 | 29.01 | -0.44 [-3.51, +2.39] |
| SkinCon_unseen | Specificity | 6460 | 644 | 98.17 | 97.41 | +0.76 [+0.54, +1.00] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.19 | 45.14 | -1.94 [-3.47, -0.42] |
| DDI | Acc | 656 | 656 | 58.99 | 63.57 | -4.57 [-6.86, -2.29] |
| DDI | BAcc | 656 | 656 | 64.13 | 64.95 | -0.82 [-3.37, +1.82] |
| DDI | Sensitivity | 656 | 656 | 74.85 | 67.84 | +7.02 [+2.82, +11.64] |
| DDI-V-VI | Acc | 207 | 207 | 57.97 | 62.32 | -4.35 [-9.18, +0.48] |
| DDI-V-VI | BAcc | 207 | 207 | 61.01 | 58.02 | +2.99 [-2.48, +9.01] |
| DDI-V-VI | Sensitivity | 207 | 207 | 66.67 | 50.00 | +16.67 [+6.97, +28.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.87 | 78.27 | +0.60 [-0.30, +1.50] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.87 | 78.27 | +0.60 [-0.28, +1.49] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 74.53 | 70.40 | +4.13 [+2.68, +5.59] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 29.11 | 4.05 | +25.06 [+21.01, +29.37] |
| Derm7pt | BAcc | 395 | 395 | 15.02 | 1.67 | +13.34 [+10.66, +16.22] |
| Derm7pt | Macro F1 | 395 | 395 | 22.31 | 3.14 | +19.17 [+15.15, +23.16] |
| Derm7pt | Sensitivity | 395 | 395 | 26.73 | 1.98 | +24.75 [+16.83, +33.66] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 57.67 | 58.47 | -0.80 [-2.50, +0.92] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.98 | 92.59 | +0.39 [-0.10, +0.92] |
| SkinCon | Positive F1 | 31008 | 644 | 64.15 | 62.51 | +1.64 [+1.07, +2.21] |
| SkinCon | Specificity | 31008 | 644 | 94.99 | 94.11 | +0.89 [+0.78, +1.00] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.81 | 65.33 | +1.48 [+0.92, +2.03] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.23 | 93.30 | +0.92 [+0.80, +1.05] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.27 | 29.31 | +0.96 [-1.58, +3.20] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.76 | 97.01 | +0.75 [+0.54, +0.97] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 3.47 | 2.08 | +1.39 [+0.56, +2.36] |
| DDI | Acc | 656 | 656 | 52.90 | 54.42 | -1.52 [-3.96, +0.76] |
| DDI | BAcc | 656 | 656 | 58.30 | 57.44 | +0.86 [-1.63, +3.40] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 63.74 | +5.85 [+1.72, +10.26] |
| DDI-V-VI | Acc | 207 | 207 | 46.86 | 48.31 | -1.45 [-5.80, +2.90] |
| DDI-V-VI | BAcc | 207 | 207 | 49.41 | 46.72 | +2.69 [-2.85, +8.59] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 43.75 | +10.42 [+0.00, +21.28] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 74.07 | 71.17 | +2.90 [+1.77, +4.00] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 74.07 | 71.17 | +2.90 [+1.78, +3.98] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.13 | 61.80 | +6.33 [+4.71, +7.93] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.95 | 76.20 | -0.25 [-2.28, +1.77] |
| Derm7pt | BAcc | 395 | 395 | 61.58 | 60.73 | +0.85 [-1.00, +2.87] |
| Derm7pt | Macro F1 | 395 | 395 | 58.61 | 58.18 | +0.43 [-1.60, +2.53] |
| Derm7pt | Sensitivity | 395 | 395 | 67.33 | 62.38 | +4.95 [+0.99, +9.90] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.00 | 57.75 | +0.25 [-1.31, +1.84] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.90 | 93.42 | +0.48 [-0.10, +1.08] |
| SkinCon | Positive F1 | 31008 | 644 | 64.52 | 62.85 | +1.67 [+1.09, +2.27] |
| SkinCon | Specificity | 31008 | 644 | 95.30 | 94.36 | +0.94 [+0.83, +1.05] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 67.13 | 65.56 | +1.57 [+0.98, +2.16] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.50 | 93.52 | +0.99 [+0.86, +1.11] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.57 | 29.01 | -0.44 [-3.51, +2.39] |
| SkinCon_unseen | Specificity | 6460 | 644 | 98.17 | 97.41 | +0.76 [+0.54, +1.00] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.19 | 45.14 | -1.94 [-3.47, -0.42] |
| DDI | Acc | 656 | 656 | 58.99 | 63.57 | -4.57 [-6.86, -2.29] |
| DDI | BAcc | 656 | 656 | 64.13 | 64.95 | -0.82 [-3.37, +1.82] |
| DDI | Sensitivity | 656 | 656 | 74.85 | 67.84 | +7.02 [+2.82, +11.64] |
| DDI-V-VI | Acc | 207 | 207 | 57.97 | 62.32 | -4.35 [-9.18, +0.48] |
| DDI-V-VI | BAcc | 207 | 207 | 61.01 | 58.02 | +2.99 [-2.48, +9.01] |
| DDI-V-VI | Sensitivity | 207 | 207 | 66.67 | 50.00 | +16.67 [+6.97, +28.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.87 | 78.27 | +0.60 [-0.30, +1.50] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.87 | 78.27 | +0.60 [-0.28, +1.49] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 74.53 | 70.40 | +4.13 [+2.68, +5.59] |

### q9_cfbind_g015_v2 minus q9_sonly_ont_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+41a0a7f7cee98cf8e991191b6bcc1cf98f9c54bd56bcbe558d5b7bd8c663f37f. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.44 | 75.95 | -0.51 [-3.04, +1.77] |
| Derm7pt | BAcc | 395 | 395 | 59.03 | 61.58 | -2.55 [-6.87, +1.57] |
| Derm7pt | Macro F1 | 395 | 395 | 57.19 | 58.61 | -1.42 [-4.71, +1.70] |
| Derm7pt | Sensitivity | 395 | 395 | 64.36 | 67.33 | -2.97 [-6.93, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.33 | 58.00 | +0.33 [-1.36, +2.04] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.69 | 93.90 | -1.21 [-1.86, -0.61] |
| SkinCon | Positive F1 | 31008 | 644 | 63.27 | 64.52 | -1.25 [-1.88, -0.61] |
| SkinCon | Specificity | 31008 | 644 | 94.57 | 95.30 | -0.73 [-0.84, -0.61] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.09 | 67.13 | -1.04 [-1.65, -0.42] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.81 | 94.50 | -0.69 [-0.82, -0.56] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.35 | 28.57 | +0.78 [-2.42, +4.38] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.30 | 98.17 | -0.87 [-1.11, -0.65] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.17 | 43.19 | +0.97 [+0.14, +1.94] |
| DDI | Acc | 656 | 656 | 64.48 | 58.99 | +5.49 [+3.20, +7.93] |
| DDI | BAcc | 656 | 656 | 65.38 | 64.13 | +1.25 [-1.35, +3.71] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 74.85 | -7.60 [-12.00, -3.55] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 57.97 | +4.35 [+0.00, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 59.47 | 61.01 | -1.53 [-7.07, +3.46] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 66.67 | -12.50 [-22.50, -4.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.73 | 78.87 | -1.13 [-1.93, -0.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.73 | 78.87 | -1.13 [-1.93, -0.36] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 69.13 | 74.53 | -5.40 [-6.71, -4.16] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 35.70 | 29.11 | +6.58 [+2.53, +10.63] |
| Derm7pt | BAcc | 395 | 395 | 15.04 | 15.02 | +0.03 [-2.43, +2.45] |
| Derm7pt | Macro F1 | 395 | 395 | 19.49 | 22.31 | -2.82 [-6.00, +0.46] |
| Derm7pt | Sensitivity | 395 | 395 | 4.95 | 26.73 | -21.78 [-29.70, -13.86] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 60.73 | 57.67 | +3.06 [+0.97, +5.24] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.66 | 92.98 | -2.32 [-3.14, -1.56] |
| SkinCon | Positive F1 | 31008 | 644 | 61.49 | 64.15 | -2.66 [-3.35, -1.97] |
| SkinCon | Specificity | 31008 | 644 | 93.72 | 94.99 | -1.27 [-1.42, -1.13] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.50 | 66.81 | -2.31 [-2.96, -1.65] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.01 | 94.23 | -1.22 [-1.38, -1.06] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.71 | 30.27 | -0.56 [-3.98, +3.06] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.28 | 97.76 | -1.48 [-1.81, -1.16] |
| IU-Xray | Positive F1 | 607 | 338 | 87.50 | 86.02 | +1.48 [-2.08, +5.86] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 3.06 | 3.47 | -0.42 [-1.11, +0.14] |
| DDI | Acc | 656 | 656 | 57.32 | 52.90 | +4.42 [+2.29, +6.55] |
| DDI | BAcc | 656 | 656 | 60.72 | 58.30 | +2.42 [+0.25, +4.58] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 69.59 | -1.75 [-5.23, +1.70] |
| DDI-V-VI | Acc | 207 | 207 | 50.72 | 46.86 | +3.86 [+0.00, +7.73] |
| DDI-V-VI | BAcc | 207 | 207 | 51.20 | 49.41 | +1.79 [-3.30, +6.78] |
| DDI-V-VI | Sensitivity | 207 | 207 | 52.08 | 54.17 | -2.08 [-11.36, +6.82] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.37 | 74.07 | +1.30 [+0.43, +2.17] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.37 | 74.07 | +1.30 [+0.45, +2.16] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.40 | 68.13 | -1.73 [-3.00, -0.47] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.44 | 75.95 | -0.51 [-3.04, +1.77] |
| Derm7pt | BAcc | 395 | 395 | 59.03 | 61.58 | -2.55 [-6.87, +1.57] |
| Derm7pt | Macro F1 | 395 | 395 | 57.19 | 58.61 | -1.42 [-4.71, +1.70] |
| Derm7pt | Sensitivity | 395 | 395 | 64.36 | 67.33 | -2.97 [-6.93, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.33 | 58.00 | +0.33 [-1.36, +2.04] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.69 | 93.90 | -1.21 [-1.86, -0.61] |
| SkinCon | Positive F1 | 31008 | 644 | 63.27 | 64.52 | -1.25 [-1.88, -0.61] |
| SkinCon | Specificity | 31008 | 644 | 94.57 | 95.30 | -0.73 [-0.84, -0.61] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.09 | 67.13 | -1.04 [-1.65, -0.42] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.81 | 94.50 | -0.69 [-0.82, -0.56] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.35 | 28.57 | +0.78 [-2.42, +4.38] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.30 | 98.17 | -0.87 [-1.11, -0.65] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.17 | 43.19 | +0.97 [+0.14, +1.94] |
| DDI | Acc | 656 | 656 | 64.48 | 58.99 | +5.49 [+3.20, +7.93] |
| DDI | BAcc | 656 | 656 | 65.38 | 64.13 | +1.25 [-1.35, +3.71] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 74.85 | -7.60 [-12.00, -3.55] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 57.97 | +4.35 [+0.00, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 59.47 | 61.01 | -1.53 [-7.07, +3.46] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 66.67 | -12.50 [-22.50, -4.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.73 | 78.87 | -1.13 [-1.93, -0.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.73 | 78.87 | -1.13 [-1.93, -0.36] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 69.13 | 74.53 | -5.40 [-6.71, -4.16] |

## mg4_sonly_ont_v2 step=3 elapsed=0.042h · 2026-12-21T18:01:48Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.43%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,558 tokens. Mean update time was 9.76 seconds. Highest policy allocation was 29.41 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter d7abe69d9804361e45b835d0968ff4f6b504d0964ba9d9468418ac220caf2bc2. Snapshot 76f031e7f5768063ff294bd9091c0247bcab3d2c8a621967f4ccc39ebf8b24b3 across 17 files. Audit 6872d40018daef971e33fa19408615b9064e5622ba73e8f4410d96389b7d4d78. Signed rank receipts 7eb88b4dbe8f26b7736b13e36630ec77cd374585faf23e3d684ef87ed382ed57.

The independent receipt calculation verified 1,289 directed observations, 2 duplicate penalties, 67 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_sonly_ont_v2 step=200 elapsed=0.467h · 2026-12-21T18:27:19Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.40%, with 2 invalid traces and 0 at the token limit. The ranks generated 3,151,372 tokens. Mean update time was 7.79 seconds. Highest policy allocation was 32.63 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 067ea383a448bf209ec0a63ab36d571a002641d1a699304552dec4e994012939. Snapshot 84aa8a5e5ab451955ff47e32cdc9b84225188b5d74086e819833b70f069d3b1f across 17 files. Audit 49b75dc15c2edb2b44eb335d7327321861bace3463e9d4d2d4bd3b4528c2c67a. Signed rank receipts e451b1b7c627c6d82f796acd5ef421a544005acd6717d17ed5691b2fdbdd7ac3.

The independent receipt calculation verified 87,050 directed observations, 38 duplicate penalties, 3,066 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_sonly_ont_v2 step=400 elapsed=0.877h · 2026-12-21T18:51:55Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.75%, with 3 invalid traces and 0 at the token limit. The ranks generated 6,358,596 tokens. Mean update time was 7.57 seconds. Highest policy allocation was 32.63 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter 5df20823939f9c753e01b92a4c3e582593ee5a8edd2046badaf0dff1b5961ed4. Snapshot 74de940caf625c3cb5dcc6d760c713e2506b2e0f8bd53e12ab8e9dfedcb78237 across 17 files. Audit 5806534b3f59d32fe2bf5e5fb19f6710bdd50cabd98552fa510e0630511f182a. Signed rank receipts bf8b6c4fff1e24c255a9151741068ae7c12545253b5119d27290628426c1a6e4.

The independent receipt calculation verified 175,367 directed observations, 63 duplicate penalties, 4,399 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## mg4_sonly_ont_v2 step=600 elapsed=1.280h · 2026-12-21T19:16:07Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.61%, with 3 invalid traces and 0 at the token limit. The ranks generated 9,552,860 tokens. Mean update time was 7.42 seconds. Highest policy allocation was 32.63 GiB. Status COMPLETED.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50. Snapshot 50e623878376306949cbc6741c8098a5be6712af83b7dc003df16d80056d73e3 across 13 files. Audit 2efc7ed2692923e57e04949b8cd665aa50d71b1636896f6f67892eec03925315. Signed rank receipts 15041379a3927a4b159f476a0a8732d668d7b503176f06cb607dec4f75c28f88.

The independent receipt calculation verified 262,018 directed observations, 81 duplicate penalties, 5,119 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The support-only control never runs the editor. The binding arm uses a clipped Smooth L1 anchor.

## Start mg4_sonly_ont_v2 clinical evaluation · 2026-12-21T19:16:28Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_mg4_sonly_ont_v2. Adapter SHA-256 is 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50.

## Verify first answers for mg4_sonly_ont_v2 · 2026-12-21T19:30:44Z

MedGemma-4B with S-Only-Ontology-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,266 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 385 | 1.77 | 1.39 | 2.52 | 6.93 | — | — |
| Derm7pt | structured | 395 | 0 | 70.63 | 58.05 | 57.41 | 54.46 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 70.63 | 58.05 | 57.41 | 54.46 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 79.82 | — | 45.52 | — | 90.71 | 54.41 |
| Derm7pt checklist | structured | 2765 | 0 | 80.47 | — | 43.49 | — | 92.64 | 53.53 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 80.47 | — | 43.49 | — | 92.64 | 53.53 |
| SkinCon | raw | 31008 | 24 | 92.68 | — | 28.17 | — | 93.37 | 59.36 |
| SkinCon | structured | 31008 | 0 | 89.33 | — | 23.88 | — | 89.84 | 49.82 |
| SkinCon | structured-closed-retry | 31008 | 0 | 89.33 | — | 23.88 | — | 89.84 | 49.82 |
| IU-Xray | raw | 607 | 0 | 97.69 | — | 55.52 | — | 99.28 | 85.42 |
| IU-Xray | structured | 607 | 0 | 97.53 | — | 54.35 | — | 99.46 | 83.87 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.53 | — | 54.35 | — | 99.46 | 83.87 |
| MedThinkVQA | raw | 720 | 416 | 19.03 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 44.31 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 44.31 | — | — | — | — | — |
| DDI | raw | 656 | 86 | 68.29 | 51.30 | 54.17 | 15.79 | — | — |
| DDI V–VI | raw | 207 | 32 | 66.67 | 48.49 | 52.29 | 14.58 | — | — |
| DDI | structured | 656 | 0 | 64.18 | 61.20 | 59.01 | 54.97 | — | — |
| DDI V–VI | structured | 207 | 0 | 64.25 | 54.19 | 53.65 | 35.42 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 64.18 | 61.20 | 59.01 | 54.97 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 64.25 | 54.19 | 53.65 | 35.42 | — | — |
| Fitzpatrick17k | raw | 3000 | 355 | 57.03 | 57.03 | 56.11 | 27.07 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 76.67 | 76.67 | 76.47 | 67.60 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 76.67 | 76.67 | 76.47 | 67.60 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50. Prediction set 11802249d8d0524372cee5080f735421d67c5175d616574cfce3876d6b66fefc. Clinical replay 31eb38b61829e769e4d2625502db6b4e20ba49d80c5491497e07cea901e16750.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 276bdda40c2d3b6649dd8dde433504f5f73213eb4974a4efd2c8130a0587dc3a | 8b50b9e7cb0c6b58370c4173da22cca361559c06b8f939e8d71a467f3fecc7ef | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 1d6c1f34518b8582fa63a65f86e6ceb0d2b74b6962acff73bf33e921122dd05f | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | cf4d63a8208c76ccd5cbe216c88602dd872171d1841ab9a386b89e0ad9c8dc70 | 5dcff870dd361fc33c8ffab10cbd1bb3585ffdf1fb98814c5e3c71541670b121 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 635bf5e97d88ba087684da35e588f855f638252250a6c3f28fd17dbaafc3989a | 533b378f84de1aaa0042e26837ee04bd341ddfe112ce9b0dc3c87cb309957d02 | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | d729c418531add960e9cd48b28aa7d8050acd05635b3a57e9ac35ad4e1057735 | 23322b1563f623eb648a1f0288b51cfa3add784cdf76b7605dfec7b4798a9f16 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 01c4f0d3a168d244de44d3d21703289c2b10f3a767229a629c3188c3b7d3b99c | 75152bdc3713deb0e700998648627b56c201eb6354eb41daba30686d6d39871a | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 4f219c6598c50018808033cab60df935629386c17fea51b0e2c87935a9d96435 | fbbff3f7df62dd698b8c72f1a5e888c526b8d914acb82d6696df6acadca319b0 | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Pair clinical outcomes for mg4_sonly_ont_v2 · 2026-12-21T19:31:48Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 25889164f0517fd87026c879132439ea388f92ed244c174263e51992973043f7.

### mg4_sonly_ont_v2 minus mg4_outcome_acl_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.63 | 69.62 | +1.01 [-1.27, +3.29] |
| Derm7pt | BAcc | 395 | 395 | 58.05 | 55.62 | +2.42 [-2.83, +7.68] |
| Derm7pt | Macro F1 | 395 | 395 | 57.41 | 54.40 | +3.01 [-1.16, +7.47] |
| Derm7pt | Sensitivity | 395 | 395 | 54.46 | 52.48 | +1.98 [-2.97, +6.93] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 53.53 | 54.26 | -0.73 [-2.58, +0.98] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.64 | 91.19 | +1.45 [+0.72, +2.22] |
| SkinCon | Positive F1 | 31008 | 644 | 49.82 | 59.97 | -10.15 [-10.96, -9.36] |
| SkinCon | Specificity | 31008 | 644 | 89.84 | 93.55 | -3.71 [-4.01, -3.42] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.30 | 62.92 | +0.37 [-0.18, +0.92] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.12 | 92.70 | +0.43 [+0.27, +0.58] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 8.72 | 25.85 | -17.13 [-21.25, -13.07] |
| SkinCon_unseen | Specificity | 6460 | 644 | 77.97 | 96.64 | -18.67 [-19.81, -17.58] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.33 | +0.54 [-3.13, +4.06] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.10 | +0.36 [+0.00, +0.91] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 44.31 | +0.00 [-2.08, +2.08] |
| DDI | Acc | 656 | 656 | 64.18 | 66.16 | -1.98 [-4.73, +0.61] |
| DDI | BAcc | 656 | 656 | 61.20 | 61.97 | -0.77 [-3.79, +2.35] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 53.22 | +1.75 [-3.45, +7.14] |
| DDI-V-VI | Acc | 207 | 207 | 64.25 | 64.25 | +0.00 [-4.35, +4.35] |
| DDI-V-VI | BAcc | 207 | 207 | 54.19 | 54.91 | -0.73 [-6.15, +4.44] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 37.50 | -2.08 [-11.54, +7.14] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.67 | 76.77 | -0.10 [-1.20, +1.00] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.67 | 76.77 | -0.10 [-1.19, +0.99] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.60 | 66.47 | +1.13 [-0.65, +2.91] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 1.77 | 0.76 | +1.01 [+0.00, +2.28] |
| Derm7pt | BAcc | 395 | 395 | 1.39 | 1.65 | -0.26 [-3.16, +1.58] |
| Derm7pt | Macro F1 | 395 | 395 | 2.52 | 2.88 | -0.36 [-4.67, +2.85] |
| Derm7pt | Sensitivity | 395 | 395 | 6.93 | 1.98 | +4.95 [+0.99, +9.90] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.41 | 56.15 | -1.74 [-3.43, -0.12] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.71 | 88.82 | +1.89 [+1.16, +2.64] |
| SkinCon | Positive F1 | 31008 | 644 | 59.36 | 58.12 | +1.25 [+0.76, +1.72] |
| SkinCon | Specificity | 31008 | 644 | 93.37 | 92.71 | +0.67 [+0.55, +0.78] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.38 | 60.76 | +1.61 [+1.13, +2.08] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.54 | 91.67 | +0.87 [+0.73, +1.01] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 25.71 | 27.13 | -1.43 [-3.67, +0.49] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.39 | 96.47 | -0.08 [-0.29, +0.13] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 85.71 | -0.30 [-3.54, +2.46] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.56] |
| MedThinkVQA | Acc | 720 | 720 | 19.03 | 18.89 | +0.14 [-1.25, +1.39] |
| DDI | Acc | 656 | 656 | 68.29 | 57.77 | +10.52 [+7.62, +13.41] |
| DDI | BAcc | 656 | 656 | 51.30 | 45.32 | +5.98 [+3.12, +8.81] |
| DDI | Sensitivity | 656 | 656 | 15.79 | 19.30 | -3.51 [-8.00, +1.05] |
| DDI-V-VI | Acc | 207 | 207 | 66.67 | 54.11 | +12.56 [+6.76, +18.36] |
| DDI-V-VI | BAcc | 207 | 207 | 48.49 | 43.22 | +5.27 [-0.86, +11.06] |
| DDI-V-VI | Sensitivity | 207 | 207 | 14.58 | 22.92 | -8.33 [-18.42, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 57.03 | 54.73 | +2.30 [+1.03, +3.57] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 57.03 | 54.73 | +2.30 [+1.06, +3.54] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 27.07 | 29.93 | -2.87 [-4.60, -1.13] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.63 | 69.62 | +1.01 [-1.27, +3.29] |
| Derm7pt | BAcc | 395 | 395 | 58.05 | 55.62 | +2.42 [-2.83, +7.68] |
| Derm7pt | Macro F1 | 395 | 395 | 57.41 | 54.40 | +3.01 [-1.16, +7.47] |
| Derm7pt | Sensitivity | 395 | 395 | 54.46 | 52.48 | +1.98 [-2.97, +6.93] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 53.53 | 54.26 | -0.73 [-2.58, +0.98] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.64 | 91.19 | +1.45 [+0.72, +2.22] |
| SkinCon | Positive F1 | 31008 | 644 | 49.82 | 59.97 | -10.15 [-10.96, -9.36] |
| SkinCon | Specificity | 31008 | 644 | 89.84 | 93.55 | -3.71 [-4.01, -3.42] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.30 | 62.92 | +0.37 [-0.18, +0.92] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.12 | 92.70 | +0.43 [+0.27, +0.58] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 8.72 | 25.85 | -17.13 [-21.25, -13.07] |
| SkinCon_unseen | Specificity | 6460 | 644 | 77.97 | 96.64 | -18.67 [-19.81, -17.58] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.33 | +0.54 [-3.13, +4.06] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.10 | +0.36 [+0.00, +0.91] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 44.31 | +0.00 [-2.08, +2.08] |
| DDI | Acc | 656 | 656 | 64.18 | 66.16 | -1.98 [-4.73, +0.61] |
| DDI | BAcc | 656 | 656 | 61.20 | 61.97 | -0.77 [-3.79, +2.35] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 53.22 | +1.75 [-3.45, +7.14] |
| DDI-V-VI | Acc | 207 | 207 | 64.25 | 64.25 | +0.00 [-4.35, +4.35] |
| DDI-V-VI | BAcc | 207 | 207 | 54.19 | 54.91 | -0.73 [-6.15, +4.44] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 37.50 | -2.08 [-11.54, +7.14] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.67 | 76.77 | -0.10 [-1.20, +1.00] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.67 | 76.77 | -0.10 [-1.19, +0.99] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.60 | 66.47 | +1.13 [-0.65, +2.91] |

### mg4_sonly_ont_v2 minus mg4_sonly_v1

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.63 | 69.87 | +0.76 [-0.76, +2.53] |
| Derm7pt | BAcc | 395 | 395 | 58.05 | 57.14 | +0.91 [-4.01, +5.75] |
| Derm7pt | Macro F1 | 395 | 395 | 57.41 | 56.02 | +1.39 [-2.55, +5.55] |
| Derm7pt | Sensitivity | 395 | 395 | 54.46 | 50.50 | +3.96 [+0.99, +7.92] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 53.53 | 47.74 | +5.78 [+3.21, +8.47] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.64 | 94.63 | -1.98 [-2.81, -1.22] |
| SkinCon | Positive F1 | 31008 | 644 | 49.82 | 57.38 | -7.57 [-8.21, -6.94] |
| SkinCon | Specificity | 31008 | 644 | 89.84 | 92.91 | -3.08 [-3.30, -2.86] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.30 | 64.06 | -0.76 [-1.22, -0.31] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.12 | 93.37 | -0.25 [-0.38, -0.12] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 8.72 | 15.56 | -6.84 [-9.05, -4.67] |
| SkinCon_unseen | Specificity | 6460 | 644 | 77.97 | 91.25 | -13.28 [-14.12, -12.44] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.87 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.46 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 44.17 | +0.14 [-1.11, +1.39] |
| DDI | Acc | 656 | 656 | 64.18 | 64.18 | +0.00 [-1.68, +1.68] |
| DDI | BAcc | 656 | 656 | 61.20 | 63.09 | -1.89 [-4.09, +0.16] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 60.82 | -5.85 [-9.88, -2.22] |
| DDI-V-VI | Acc | 207 | 207 | 64.25 | 65.22 | -0.97 [-4.35, +2.42] |
| DDI-V-VI | BAcc | 207 | 207 | 54.19 | 58.45 | -4.26 [-9.21, -0.03] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 45.83 | -10.42 [-20.00, -2.27] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.67 | 78.07 | -1.40 [-2.10, -0.70] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.67 | 78.07 | -1.40 [-2.11, -0.69] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.60 | 70.60 | -3.00 [-4.17, -1.87] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 1.77 | 0.51 | +1.27 [+0.25, +2.53] |
| Derm7pt | BAcc | 395 | 395 | 1.39 | 0.40 | +0.99 [+0.20, +1.98] |
| Derm7pt | Macro F1 | 395 | 395 | 2.52 | 0.78 | +1.75 [+0.36, +3.29] |
| Derm7pt | Sensitivity | 395 | 395 | 6.93 | 1.98 | +4.95 [+0.99, +9.90] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.41 | 50.75 | +3.66 [+1.22, +6.20] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.71 | 93.13 | -2.42 [-3.33, -1.57] |
| SkinCon | Positive F1 | 31008 | 644 | 59.36 | 59.23 | +0.13 [-0.25, +0.51] |
| SkinCon | Specificity | 31008 | 644 | 93.37 | 93.36 | +0.02 [-0.07, +0.11] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.38 | 62.16 | +0.21 [-0.18, +0.61] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.54 | 92.49 | +0.05 [-0.06, +0.16] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 25.71 | 26.05 | -0.34 [-2.00, +1.27] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.39 | 96.48 | -0.10 [-0.25, +0.05] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 85.11 | +0.31 [-2.58, +3.71] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 19.03 | 17.50 | +1.53 [+0.69, +2.50] |
| DDI | Acc | 656 | 656 | 68.29 | 59.60 | +8.69 [+6.40, +11.13] |
| DDI | BAcc | 656 | 656 | 51.30 | 44.66 | +6.63 [+4.48, +8.86] |
| DDI | Sensitivity | 656 | 656 | 15.79 | 13.45 | +2.34 [-0.62, +5.70] |
| DDI-V-VI | Acc | 207 | 207 | 66.67 | 52.66 | +14.01 [+9.18, +19.32] |
| DDI-V-VI | BAcc | 207 | 207 | 48.49 | 39.37 | +9.12 [+4.93, +13.57] |
| DDI-V-VI | Sensitivity | 207 | 207 | 14.58 | 14.58 | +0.00 [-6.00, +6.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 57.03 | 52.23 | +4.80 [+3.80, +5.80] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 57.03 | 52.23 | +4.80 [+3.81, +5.81] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 27.07 | 25.13 | +1.93 [+0.61, +3.28] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.63 | 69.87 | +0.76 [-0.76, +2.53] |
| Derm7pt | BAcc | 395 | 395 | 58.05 | 57.14 | +0.91 [-4.01, +5.75] |
| Derm7pt | Macro F1 | 395 | 395 | 57.41 | 55.87 | +1.53 [-2.38, +5.68] |
| Derm7pt | Sensitivity | 395 | 395 | 54.46 | 50.50 | +3.96 [+0.99, +7.92] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 53.53 | 47.74 | +5.78 [+3.21, +8.47] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.64 | 94.63 | -1.98 [-2.81, -1.22] |
| SkinCon | Positive F1 | 31008 | 644 | 49.82 | 57.38 | -7.57 [-8.21, -6.94] |
| SkinCon | Specificity | 31008 | 644 | 89.84 | 92.91 | -3.08 [-3.30, -2.86] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.30 | 64.06 | -0.76 [-1.22, -0.31] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.12 | 93.37 | -0.25 [-0.38, -0.12] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 8.72 | 15.56 | -6.84 [-9.05, -4.67] |
| SkinCon_unseen | Specificity | 6460 | 644 | 77.97 | 91.25 | -13.28 [-14.12, -12.44] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.87 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.46 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 44.17 | +0.14 [-1.11, +1.39] |
| DDI | Acc | 656 | 656 | 64.18 | 64.18 | +0.00 [-1.68, +1.68] |
| DDI | BAcc | 656 | 656 | 61.20 | 63.09 | -1.89 [-4.09, +0.16] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 60.82 | -5.85 [-9.88, -2.22] |
| DDI-V-VI | Acc | 207 | 207 | 64.25 | 65.22 | -0.97 [-4.35, +2.42] |
| DDI-V-VI | BAcc | 207 | 207 | 54.19 | 58.45 | -4.26 [-9.21, -0.03] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 45.83 | -10.42 [-20.00, -2.27] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.67 | 78.07 | -1.40 [-2.10, -0.70] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.67 | 78.07 | -1.40 [-2.11, -0.69] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.60 | 70.60 | -3.00 [-4.17, -1.87] |

### mg4_sonly_ont_v2 minus mg4_cvc_enh_f015_v1

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+29a12f576dc7fe22d0b596b6ad1c90d848e6242af5f965fe6f0ab207e93b9e3f.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.63 | 69.62 | +1.01 [-1.01, +3.04] |
| Derm7pt | BAcc | 395 | 395 | 58.05 | 56.69 | +1.36 [-3.94, +6.57] |
| Derm7pt | Macro F1 | 395 | 395 | 57.41 | 55.46 | +1.95 [-2.43, +6.76] |
| Derm7pt | Sensitivity | 395 | 395 | 54.46 | 48.51 | +5.94 [+1.98, +10.89] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 53.53 | 58.02 | -4.49 [-7.91, -1.28] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.64 | 74.73 | +17.91 [+16.22, +19.62] |
| SkinCon | Positive F1 | 31008 | 644 | 49.82 | 49.11 | +0.71 [+0.11, +1.32] |
| SkinCon | Specificity | 31008 | 644 | 89.84 | 89.08 | +0.76 [+0.52, +1.02] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.30 | 62.25 | +1.05 [+0.53, +1.55] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.12 | 92.52 | +0.60 [+0.45, +0.75] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 8.72 | 10.17 | -1.46 [-2.50, -0.50] |
| SkinCon_unseen | Specificity | 6460 | 644 | 77.97 | 76.63 | +1.34 [+0.35, +2.34] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.33 | +0.54 [-3.20, +4.16] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.10 | +0.36 [+0.00, +0.91] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 44.03 | +0.28 [-0.97, +1.53] |
| DDI | Acc | 656 | 656 | 64.18 | 65.09 | -0.91 [-2.90, +1.07] |
| DDI | BAcc | 656 | 656 | 61.20 | 64.09 | -2.89 [-5.42, -0.52] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 61.99 | -7.02 [-11.66, -2.84] |
| DDI-V-VI | Acc | 207 | 207 | 64.25 | 64.25 | +0.00 [-3.86, +3.86] |
| DDI-V-VI | BAcc | 207 | 207 | 54.19 | 55.64 | -1.45 [-6.88, +3.95] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 39.58 | -4.17 [-14.29, +5.88] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.67 | 77.50 | -0.83 [-1.57, -0.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.67 | 77.50 | -0.83 [-1.58, -0.09] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.60 | 70.07 | -2.47 [-3.73, -1.21] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 1.77 | 14.43 | -12.66 [-15.70, -9.87] |
| Derm7pt | BAcc | 395 | 395 | 1.39 | 22.89 | -21.51 [-27.38, -15.68] |
| Derm7pt | Macro F1 | 395 | 395 | 2.52 | 20.82 | -18.30 [-23.00, -13.41] |
| Derm7pt | Sensitivity | 395 | 395 | 6.93 | 23.76 | -16.83 [-24.75, -9.90] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.41 | 45.85 | +8.57 [+5.17, +12.17] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.71 | 94.77 | -4.07 [-5.16, -3.02] |
| SkinCon | Positive F1 | 31008 | 644 | 59.36 | 59.86 | -0.49 [-0.93, -0.06] |
| SkinCon | Specificity | 31008 | 644 | 93.37 | 93.58 | -0.21 [-0.32, -0.10] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.38 | 62.54 | -0.16 [-0.59, +0.26] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.54 | 92.63 | -0.10 [-0.22, +0.02] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 25.71 | 27.21 | -1.50 [-3.24, +0.33] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.39 | 96.99 | -0.60 [-0.88, -0.35] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.33 | +2.08 [+0.00, +5.76] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 19.03 | 36.67 | -17.64 [-20.56, -14.72] |
| DDI | Acc | 656 | 656 | 68.29 | 63.57 | +4.73 [+2.44, +7.01] |
| DDI | BAcc | 656 | 656 | 51.30 | 48.10 | +3.20 [+0.81, +5.59] |
| DDI | Sensitivity | 656 | 656 | 15.79 | 15.79 | +0.00 [-3.98, +4.05] |
| DDI-V-VI | Acc | 207 | 207 | 66.67 | 56.04 | +10.63 [+5.31, +16.43] |
| DDI-V-VI | BAcc | 207 | 207 | 48.49 | 42.30 | +6.19 [+0.54, +11.89] |
| DDI-V-VI | Sensitivity | 207 | 207 | 14.58 | 16.67 | -2.08 [-11.63, +7.14] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 57.03 | 54.33 | +2.70 [+1.70, +3.70] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 57.03 | 54.33 | +2.70 [+1.70, +3.70] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 27.07 | 23.73 | +3.33 [+1.89, +4.77] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.63 | 69.62 | +1.01 [-1.01, +3.04] |
| Derm7pt | BAcc | 395 | 395 | 58.05 | 56.69 | +1.36 [-3.94, +6.57] |
| Derm7pt | Macro F1 | 395 | 395 | 57.41 | 55.31 | +2.10 [-2.39, +6.96] |
| Derm7pt | Sensitivity | 395 | 395 | 54.46 | 48.51 | +5.94 [+1.98, +10.89] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 53.53 | 58.02 | -4.49 [-7.91, -1.28] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.64 | 74.73 | +17.91 [+16.22, +19.62] |
| SkinCon | Positive F1 | 31008 | 644 | 49.82 | 49.11 | +0.71 [+0.11, +1.32] |
| SkinCon | Specificity | 31008 | 644 | 89.84 | 89.08 | +0.76 [+0.52, +1.02] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.30 | 62.25 | +1.05 [+0.53, +1.55] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.12 | 92.52 | +0.60 [+0.45, +0.75] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 8.72 | 10.17 | -1.46 [-2.50, -0.50] |
| SkinCon_unseen | Specificity | 6460 | 644 | 77.97 | 76.63 | +1.34 [+0.35, +2.34] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.33 | +0.54 [-3.20, +4.16] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.10 | +0.36 [+0.00, +0.91] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 44.03 | +0.28 [-0.97, +1.53] |
| DDI | Acc | 656 | 656 | 64.18 | 65.09 | -0.91 [-2.90, +1.07] |
| DDI | BAcc | 656 | 656 | 61.20 | 64.09 | -2.89 [-5.42, -0.52] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 61.99 | -7.02 [-11.66, -2.84] |
| DDI-V-VI | Acc | 207 | 207 | 64.25 | 64.25 | +0.00 [-3.86, +3.86] |
| DDI-V-VI | BAcc | 207 | 207 | 54.19 | 55.64 | -1.45 [-6.88, +3.95] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 39.58 | -4.17 [-14.29, +5.88] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.67 | 77.50 | -0.83 [-1.57, -0.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.67 | 77.50 | -0.83 [-1.58, -0.09] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.60 | 70.07 | -2.47 [-3.73, -1.21] |

### mg4_sonly_ont_v2 minus mg4_cvc_acl_v4

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+25b624cc2f29b9fc57da8cdf0e6150b2f877fa4164d4f28bebd520c319be43ad.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.63 | 70.13 | +0.51 [-1.77, +2.78] |
| Derm7pt | BAcc | 395 | 395 | 58.05 | 59.88 | -1.83 [-7.82, +3.90] |
| Derm7pt | Macro F1 | 395 | 395 | 57.41 | 57.24 | +0.17 [-5.06, +5.52] |
| Derm7pt | Sensitivity | 395 | 395 | 54.46 | 57.43 | -2.97 [-7.92, +0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 53.53 | 52.39 | +1.14 [-0.74, +3.11] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.64 | 92.64 | +0.00 [-0.71, +0.68] |
| SkinCon | Positive F1 | 31008 | 644 | 49.82 | 49.82 | +0.00 [-0.56, +0.57] |
| SkinCon | Specificity | 31008 | 644 | 89.84 | 89.24 | +0.60 [+0.39, +0.82] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.30 | 60.23 | +3.07 [+2.46, +3.68] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.12 | 91.47 | +1.66 [+1.48, +1.83] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 8.72 | 10.61 | -1.89 [-2.83, -1.02] |
| SkinCon_unseen | Specificity | 6460 | 644 | 77.97 | 81.17 | -3.20 [-3.94, -2.47] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.33 | +0.54 [-3.13, +4.06] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.10 | +0.36 [+0.00, +0.91] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 44.44 | -0.14 [-1.67, +1.25] |
| DDI | Acc | 656 | 656 | 64.18 | 68.60 | -4.42 [-6.86, -1.98] |
| DDI | BAcc | 656 | 656 | 61.20 | 64.19 | -2.99 [-5.89, -0.13] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 54.97 | +0.00 [-5.16, +5.17] |
| DDI-V-VI | Acc | 207 | 207 | 64.25 | 67.15 | -2.90 [-7.25, +1.45] |
| DDI-V-VI | BAcc | 207 | 207 | 54.19 | 55.35 | -1.16 [-7.07, +4.78] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 33.33 | +2.08 [-8.89, +13.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.67 | 76.53 | +0.13 [-0.73, +1.00] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.67 | 76.53 | +0.13 [-0.71, +0.99] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.60 | 65.20 | +2.40 [+1.06, +3.78] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 1.77 | 2.78 | -1.01 [-2.03, -0.25] |
| Derm7pt | BAcc | 395 | 395 | 1.39 | 3.23 | -1.84 [-4.74, -0.20] |
| Derm7pt | Macro F1 | 395 | 395 | 2.52 | 5.18 | -2.65 [-6.23, -0.30] |
| Derm7pt | Sensitivity | 395 | 395 | 6.93 | 9.90 | -2.97 [-6.93, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.41 | 54.38 | +0.03 [-1.78, +1.81] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.71 | 90.80 | -0.10 [-0.86, +0.65] |
| SkinCon | Positive F1 | 31008 | 644 | 59.36 | 55.46 | +3.90 [+3.31, +4.49] |
| SkinCon | Specificity | 31008 | 644 | 93.37 | 91.45 | +1.92 [+1.76, +2.09] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.38 | 58.73 | +3.65 [+3.09, +4.20] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.54 | 90.63 | +1.91 [+1.74, +2.08] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 25.71 | 24.79 | +0.92 [-2.07, +3.64] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.39 | 94.43 | +1.96 [+1.56, +2.38] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 84.85 | +0.57 [-2.87, +4.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 98.92 | +0.36 [+0.00, +0.91] |
| MedThinkVQA | Acc | 720 | 720 | 19.03 | 22.50 | -3.47 [-5.00, -2.08] |
| DDI | Acc | 656 | 656 | 68.29 | 65.24 | +3.05 [+1.22, +4.88] |
| DDI | BAcc | 656 | 656 | 51.30 | 48.48 | +2.82 [+0.93, +4.80] |
| DDI | Sensitivity | 656 | 656 | 15.79 | 13.45 | +2.34 [-0.63, +5.70] |
| DDI-V-VI | Acc | 207 | 207 | 66.67 | 62.32 | +4.35 [+0.48, +8.21] |
| DDI-V-VI | BAcc | 207 | 207 | 48.49 | 44.93 | +3.56 [-0.58, +7.97] |
| DDI-V-VI | Sensitivity | 207 | 207 | 14.58 | 12.50 | +2.08 [-4.65, +9.52] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 57.03 | 52.93 | +4.10 [+3.13, +5.10] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 57.03 | 52.93 | +4.10 [+3.14, +5.08] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 27.07 | 21.07 | +6.00 [+4.63, +7.44] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.63 | 70.13 | +0.51 [-1.77, +2.78] |
| Derm7pt | BAcc | 395 | 395 | 58.05 | 59.88 | -1.83 [-7.82, +3.90] |
| Derm7pt | Macro F1 | 395 | 395 | 57.41 | 57.24 | +0.17 [-5.06, +5.52] |
| Derm7pt | Sensitivity | 395 | 395 | 54.46 | 57.43 | -2.97 [-7.92, +0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 53.53 | 52.39 | +1.14 [-0.74, +3.11] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.64 | 92.64 | +0.00 [-0.71, +0.68] |
| SkinCon | Positive F1 | 31008 | 644 | 49.82 | 49.82 | +0.00 [-0.56, +0.57] |
| SkinCon | Specificity | 31008 | 644 | 89.84 | 89.24 | +0.60 [+0.39, +0.82] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.30 | 60.23 | +3.07 [+2.46, +3.68] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.12 | 91.47 | +1.66 [+1.48, +1.83] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 8.72 | 10.61 | -1.89 [-2.83, -1.02] |
| SkinCon_unseen | Specificity | 6460 | 644 | 77.97 | 81.17 | -3.20 [-3.94, -2.47] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.33 | +0.54 [-3.13, +4.06] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.10 | +0.36 [+0.00, +0.91] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 44.44 | -0.14 [-1.67, +1.25] |
| DDI | Acc | 656 | 656 | 64.18 | 68.60 | -4.42 [-6.86, -1.98] |
| DDI | BAcc | 656 | 656 | 61.20 | 64.19 | -2.99 [-5.89, -0.13] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 54.97 | +0.00 [-5.16, +5.17] |
| DDI-V-VI | Acc | 207 | 207 | 64.25 | 67.15 | -2.90 [-7.25, +1.45] |
| DDI-V-VI | BAcc | 207 | 207 | 54.19 | 55.35 | -1.16 [-7.07, +4.78] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 33.33 | +2.08 [-8.89, +13.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.67 | 76.53 | +0.13 [-0.73, +1.00] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.67 | 76.53 | +0.13 [-0.71, +0.99] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.60 | 65.20 | +2.40 [+1.06, +3.78] |

### mg4_cfbind_g015_v2 minus mg4_sonly_ont_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+b2bb92668ef9e1d87e241261e9206d4c494630d6a555957a3e16bc9f49b9ef29. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.61 | 70.63 | -2.03 [-4.56, +0.51] |
| Derm7pt | BAcc | 395 | 395 | 55.51 | 58.05 | -2.54 [-7.25, +2.06] |
| Derm7pt | Macro F1 | 395 | 395 | 54.15 | 57.41 | -3.26 [-8.19, +1.25] |
| Derm7pt | Sensitivity | 395 | 395 | 48.51 | 54.46 | -5.94 [-11.88, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.47 | 53.53 | -1.06 [-3.58, +1.47] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.92 | 92.64 | -0.73 [-1.68, +0.20] |
| SkinCon | Positive F1 | 31008 | 644 | 56.34 | 49.82 | +6.52 [+5.84, +7.21] |
| SkinCon | Specificity | 31008 | 644 | 92.30 | 89.84 | +2.47 [+2.23, +2.71] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.04 | 63.30 | -0.26 [-0.82, +0.30] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.79 | 93.12 | -0.33 [-0.48, -0.18] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 15.61 | 8.72 | +6.89 [+4.67, +9.04] |
| SkinCon_unseen | Specificity | 6460 | 644 | 90.54 | 77.97 | +12.57 [+11.63, +13.49] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.87 | +1.55 [-1.92, +5.98] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.44 | 44.31 | +0.14 [-1.25, +1.53] |
| DDI | Acc | 656 | 656 | 68.75 | 64.18 | +4.57 [+2.13, +7.16] |
| DDI | BAcc | 656 | 656 | 63.34 | 61.20 | +2.15 [-0.75, +4.99] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 54.97 | -2.92 [-7.88, +1.92] |
| DDI-V-VI | Acc | 207 | 207 | 68.12 | 64.25 | +3.86 [-0.50, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 56.70 | 54.19 | +2.52 [-4.47, +9.54] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 35.42 | +0.00 [-13.33, +13.16] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.20 | 76.67 | -1.47 [-2.40, -0.53] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.20 | 76.67 | -1.47 [-2.40, -0.52] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.20 | 67.60 | -4.40 [-5.93, -2.93] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 55.44 | 1.77 | +53.67 [+52.41, +54.68] |
| Derm7pt | BAcc | 395 | 395 | 20.00 | 1.39 | +18.61 [+17.62, +19.41] |
| Derm7pt | Macro F1 | 395 | 395 | 14.29 | 2.52 | +11.77 [+10.09, +13.23] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 6.93 | -6.93 [-11.88, -2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 41.92 | 54.41 | -12.50 [-16.69, -8.48] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.50 | 90.71 | +4.79 [+3.62, +6.02] |
| SkinCon | Positive F1 | 31008 | 644 | 62.93 | 59.36 | +3.56 [+2.71, +4.42] |
| SkinCon | Specificity | 31008 | 644 | 95.55 | 93.37 | +2.17 [+1.98, +2.36] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.62 | 62.38 | +3.25 [+2.38, +4.12] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.82 | 92.54 | +2.28 [+2.07, +2.48] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.51 | 25.71 | +0.80 [-2.97, +4.31] |
| SkinCon_unseen | Specificity | 6460 | 644 | 98.17 | 96.39 | +1.78 [+1.40, +2.21] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 85.42 | -1.55 [-5.71, +1.98] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.28 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 25.14 | 19.03 | +6.11 [+3.75, +8.48] |
| DDI | Acc | 656 | 656 | 71.04 | 68.29 | +2.74 [+0.76, +4.73] |
| DDI | BAcc | 656 | 656 | 54.67 | 51.30 | +3.37 [+1.02, +5.81] |
| DDI | Sensitivity | 656 | 656 | 20.47 | 15.79 | +4.68 [+0.59, +8.94] |
| DDI-V-VI | Acc | 207 | 207 | 69.08 | 66.67 | +2.42 [-1.45, +6.28] |
| DDI-V-VI | BAcc | 207 | 207 | 52.24 | 48.49 | +3.75 [-0.25, +8.24] |
| DDI-V-VI | Sensitivity | 207 | 207 | 20.83 | 14.58 | +6.25 [+0.00, +13.95] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 56.07 | 57.03 | -0.97 [-2.07, +0.13] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 56.07 | 57.03 | -0.97 [-2.06, +0.12] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 23.87 | 27.07 | -3.20 [-4.91, -1.54] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.61 | 70.63 | -2.03 [-4.56, +0.51] |
| Derm7pt | BAcc | 395 | 395 | 55.51 | 58.05 | -2.54 [-7.25, +2.06] |
| Derm7pt | Macro F1 | 395 | 395 | 54.15 | 57.41 | -3.26 [-8.19, +1.25] |
| Derm7pt | Sensitivity | 395 | 395 | 48.51 | 54.46 | -5.94 [-11.88, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.47 | 53.53 | -1.06 [-3.58, +1.47] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.92 | 92.64 | -0.73 [-1.68, +0.20] |
| SkinCon | Positive F1 | 31008 | 644 | 56.34 | 49.82 | +6.52 [+5.84, +7.21] |
| SkinCon | Specificity | 31008 | 644 | 92.30 | 89.84 | +2.47 [+2.23, +2.71] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.04 | 63.30 | -0.26 [-0.82, +0.30] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.79 | 93.12 | -0.33 [-0.48, -0.18] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 15.61 | 8.72 | +6.89 [+4.67, +9.04] |
| SkinCon_unseen | Specificity | 6460 | 644 | 90.54 | 77.97 | +12.57 [+11.63, +13.49] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.87 | +1.55 [-1.92, +5.98] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.44 | 44.31 | +0.14 [-1.25, +1.53] |
| DDI | Acc | 656 | 656 | 68.75 | 64.18 | +4.57 [+2.13, +7.16] |
| DDI | BAcc | 656 | 656 | 63.34 | 61.20 | +2.15 [-0.75, +4.99] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 54.97 | -2.92 [-7.88, +1.92] |
| DDI-V-VI | Acc | 207 | 207 | 68.12 | 64.25 | +3.86 [-0.50, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 56.70 | 54.19 | +2.52 [-4.47, +9.54] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 35.42 | +0.00 [-13.33, +13.16] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.20 | 76.67 | -1.47 [-2.40, -0.53] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.20 | 76.67 | -1.47 [-2.40, -0.52] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.20 | 67.60 | -4.40 [-5.93, -2.93] |

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-21T19:32:26Z

For each family, compare each gentle binding or matched ontology decoder with the support-only decoder and separately with the outcome-only decoder. Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. Existing support-only and outcome-only measurements retain their original file hashes. This retrospective protocol uses only the frozen two-backbone clinical cohort. There is no model selection.

| Left | Right |
| --- | --- |
| q9_cfbind_g015_v2 | q9_sonly_v1 |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 |
| q9_sonly_ont_v2 | q9_sonly_v1 |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 |
| mg4_sonly_ont_v2 | mg4_sonly_v1 |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 |

For each pair A and B measure four cells. Each source chooses its own cited and control interventions according to the existing evaluation rules. Both decoders answer on those exact inputs. Compare the two self cells with the independent own-policy pass. Use A minus B, average the two within-source decoder contrasts, and average the two within-decoder source contrasts. These averages must sum to the self-cell difference. The interaction is the decoder contrast on A inputs minus the decoder contrast on B inputs. Reusing the diagonal for each policy gives eight self cells and 16 transfers. The 24 cells have 9,480 total slots in 192 shards. Require matching input digests across the decoders.

The primary visual population contains jointly eligible cases originally diagnosed correctly by both policies. Also report all jointly eligible cases and the concordant subset. The two outcomes are cited minus placebo change in gold-label probability and cited minus placebo answer flip rate. Text inversion uses the existing matched wording baseline with intact vision. Show the answer flip rate including original errors and also conditioning on a correct initial diagnosis. Conditioning can change the population.

Reconstruct seven-criterion opportunities and claim precision from the same traces. Count omitted and contradictory mentions separately. Shared-position denominators require an unambiguous claim by both policies. Estimate uncertainty by resampling lesions within diagnosis strata 10,000 times at seed 2027. Intervals are marginal and do not cover training randomness. Use all contradicted present observations with binary training labels as the paid-error denominator on SkinCon. Check both raw scores and first occurrences separately. No target is used for calibration here. For diversity, count mapped concept sets without order, repetition or signs. Retain the empty set. Ordered templates keep repetitions and mapping failures. Calculate Shannon entropy of those orders in bits. Count all volunteered, signed tags by polarity and separately show matched mentions. Compare against the earlier 0.50 arm using the same 395 first responses per policy.

Release 60d1201a00c0637f400e714d6fe42c734674bdb6. ACL tests 1,865. Protocol 7a59e0702bbf69adaa6c04d82c5c5cabbecef7f37198ee5697709fd1223dfa24. Inference 7ebe06f54a259251215ca5a7d015a4260c21118d8b95e314f7cbe332085b597a. Readout cc423e5cdfdc40e3d5bf7ea0bdd94a8dc30e6235a18364bb83e19b1731a4cd5a. Independent matrix calculation 66fb398b8de7473f9b5612f1377a8f2de6eeb1c40da2b289b0d02d41b8676a3a.

## Bind eight policies to the first structured diagnosis responses · 2026-12-21T19:32:55Z

The four new, two support-only and two outcome-only policies share identical questions within each family. The frozen extraction covers 3,160 case traces. Each reference mapping agrees with the historical assignment.

| Run | Adapter SHA-256 | Responses SHA-256 | Inputs SHA-256 |
| --- | --- | --- | --- |
| mg4_cfbind_g015_v2 | b2bb92668ef9e1d87e241261e9206d4c494630d6a555957a3e16bc9f49b9ef29 | 8c78ba6fab99748ca276dfe20611bf9eec6e65525e14264bf63099c0de648cda | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_outcome_acl_v2 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 50cedd319f1f58f3ce9386e9f275b083346d0e12a6334ca4b72feaeb73451d25 | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_sonly_ont_v2 | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 276bdda40c2d3b6649dd8dde433504f5f73213eb4974a4efd2c8130a0587dc3a | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_sonly_v1 | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 431431fafdbee51428cca92f04b06818f394f68f8583e2f6ec1c8f691b99afaf | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| q9_cfbind_g015_v2 | 41a0a7f7cee98cf8e991191b6bcc1cf98f9c54bd56bcbe558d5b7bd8c663f37f | bbc8f2486373675fc9cd911cdfaaa367cf548082b1afb54a18ae972297b7e7f2 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_outcome_acl_v2 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | bd93e07dc2adc2a5530324f03d6b748707a4152ae7de52713752a8410556a017 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_sonly_ont_v2 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 3b9cb6001c352cc402c3e2532decc00f86d4ea143d82de7738ab4187e182613a | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_sonly_v1 | 1a27a80dc3d720279cf948be526b6467b398e5fd192330594c9b77d41188c8ab | 848f819d1cf76ea898278e84c91e9b1993168164f82be7057124c11605fa902a | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |

| Artifact | SHA-256 |
| --- | --- |
| assignments.json | a859210cc67d7f4b0e572c0979cb50130e04bc5067461cbe220334448bad7bb7 |
| design.json | 76b4f1c91a77c7ff13d4cb22876eaa583fd672f194e7cdf2dca0639cc04532da |

## Seal the pure text inversion measurements · 2026-12-21T19:35:58Z

The four new policies returned 1,580 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers.

| Policy | Eligible | Ineligible |
| --- | ---: | ---: |
| mg4_cfbind_g015_v2 | 395 | 0 |
| mg4_sonly_ont_v2 | 395 | 0 |
| q9_cfbind_g015_v2 | 395 | 0 |
| q9_sonly_ont_v2 | 395 | 0 |

| Artifact | SHA-256 |
| --- | --- |
| text.json | 2f5b4ac5e725f5b74d22314e12eebaecbc39c0fdc3171524e38d691712090862 |

## Seal the own visual intervention measurements · 2026-12-21T19:38:42Z

The four new policies returned 1,580 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers.

| Policy | Eligible | Ineligible |
| --- | ---: | ---: |
| mg4_cfbind_g015_v2 | 395 | 0 |
| mg4_sonly_ont_v2 | 395 | 0 |
| q9_cfbind_g015_v2 | 395 | 0 |
| q9_sonly_ont_v2 | 395 | 0 |

| Artifact | SHA-256 |
| --- | --- |
| grid.json | 51c1bf634a5a8476350332008435712b2b3d8ef7810bb72011072d7e1addb415 |
| visual.json | e6214707284527100d3bc3e0ea8fa67ea86903b4a0df64e9ff0a5a0f554e6111 |

## Seal the full visual crossover before scoring · 2026-12-21T19:48:41Z

The eight ranks returned all 192 shards. Of 9,480 assigned slots, 9,480 admit interventions. The same edited tensor hashes were verified before and after each decoder change. The unit of inference is the lesion. Multiple decoder responses to the same case do not count as independent samples.

| Artifact | SHA-256 |
| --- | --- |
| seal.json | 8f13b8e23cbad0557dca4ef78b7c2ba279bfa297627849dfd841a2c526c7b44a |

## Check calibration drift, checklist coverage and fixed-input effects · 2026-12-21T19:50:09Z

Paid SkinCon false-present reward rates were Qwen Gentle binding 190/698 (27.22%), MedGemma Gentle binding 269/930 (28.92%). Among the 8 comparisons on the joint-correct cases, 0/8 fixed-input decoder intervals were wholly positive for the gold-probability contrast. These are single-seed, retrospective comparisons. Transfer remains on hold.

### On-policy reward drift

Entries show how often a contradicted present claim received a positive score. The primary paid rate uses all such claims, with a repeat charged −0.5. The first-occurrence rate removes repeats. The raw rate evaluates the calibrated score before applying that penalty. Missing binary labels contribute to none of these denominators. The [older 600-update streams](TASK-005_drift.md) recorded 428/720 (59.44%) for Qwen and 515/1,036 (49.71%) for MedGemma on SkinCon. The sampling policies and the generated statements differ between studies. These are descriptive frequencies. A lower fraction can reflect different statements as well as changed scoring.

| Policy | SkinCon paid | SkinCon first | SkinCon raw | All paid | Paid SkinCon below 25% |
| --- | ---: | ---: | ---: | ---: | ---: |
| Qwen Gentle binding | 190/698 (27.22%) | 190/698 (27.22%) | 190/698 (27.22%) | 724/2434 (29.75%) | no |
| MedGemma Gentle binding | 269/930 (28.92%) | 269/930 (28.92%) | 269/930 (28.92%) | 979/6529 (14.99%) | no |
| Qwen S-only ontology | 190/664 (28.61%) | 190/664 (28.61%) | 190/664 (28.61%) | 682/2069 (32.96%) | no |
| MedGemma S-only ontology | 271/958 (28.29%) | 271/958 (28.29%) | 271/958 (28.29%) | 975/7011 (13.91%) | no |

| Policy | Training source | True present paid | False present paid | True absent paid | False absent paid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen Gentle binding | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| Qwen Gentle binding | Derm7pt | 9590/12524 (76.57%) | 534/1701 (31.39%) | 44877/55319 (81.12%) | 1358/7016 (19.36%) |
| Qwen Gentle binding | IU-Xray | 1128/1300 (86.77%) | 0/35 (0.00%) | 8032/8229 (97.61%) | 0/36 (0.00%) |
| Qwen Gentle binding | SkinCon | 7845/9145 (85.78%) | 190/698 (27.22%) | 17699/18606 (95.13%) | 61/351 (17.38%) |
| MedGemma Gentle binding | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| MedGemma Gentle binding | Derm7pt | 3672/8105 (45.31%) | 710/5543 (12.81%) | 39118/55413 (70.59%) | 1036/6803 (15.23%) |
| MedGemma Gentle binding | IU-Xray | 856/1215 (70.45%) | 0/56 (0.00%) | 7903/8208 (96.28%) | 24/120 (20.00%) |
| MedGemma Gentle binding | SkinCon | 7477/8953 (83.51%) | 269/930 (28.92%) | 16578/18370 (90.24%) | 79/544 (14.52%) |
| Qwen S-only ontology | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| Qwen S-only ontology | Derm7pt | 9480/11935 (79.43%) | 492/1372 (35.86%) | 45580/55883 (81.56%) | 1334/7334 (18.19%) |
| Qwen S-only ontology | IU-Xray | 1128/1285 (87.78%) | 0/33 (0.00%) | 8032/8231 (97.58%) | 0/51 (0.00%) |
| Qwen S-only ontology | SkinCon | 7842/9121 (85.98%) | 190/664 (28.61%) | 17704/18640 (94.98%) | 60/375 (16.00%) |
| MedGemma S-only ontology | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| MedGemma S-only ontology | Derm7pt | 4024/9380 (42.90%) | 704/6001 (11.73%) | 39375/54500 (72.25%) | 1070/5938 (18.02%) |
| MedGemma S-only ontology | IU-Xray | 856/1218 (70.28%) | 0/52 (0.00%) | 7903/8212 (96.24%) | 24/118 (20.34%) |
| MedGemma S-only ontology | SkinCon | 7489/9041 (82.83%) | 271/958 (28.29%) | 16584/18342 (90.42%) | 80/456 (17.54%) |

The next table counts training traces only. The last column is 100 times the positive-part contrast averaged over eligible pairs, before scalar weighting, including policies whose scalar weight is zero. This rectified mean is a different quantity from the signed decoder effect below.

| Policy | Responses | Candidates | No control | Paired | Cited positive | Cited vessels absent | Contrast > 0 | Mean × 100 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Gentle binding | 153600 | 126685 | 56051 | 70634 | 18209 | 0 | 63568 | 64.48 |
| MedGemma Gentle binding | 153600 | 118460 | 53019 | 65441 | 14970 | 0 | 47310 | 23.76 |
| Qwen S-only ontology | 153600 | 0 | 0 | 0 | 0 | 0 | 0 | — |
| MedGemma S-only ontology | 153600 | 0 | 0 | 0 | 0 | 0 | 0 | — |

### Volunteered findings and opportunities

FActScore here is atomic precision against a fixed clinician checklist. Each matched mention counts in occurrence precision. Positive hallucination divides unsupported positive claims by matched positive claims. An omitted criterion, a conflict and an explicit absence remain separate. Pattern counts follow the generated order, keeping unmapped categories. The unmapped rate is per generated tag. A negative-only trace contains at least one absent tag and no present tag. An exact three-claim negative template additionally requires three matches. Proportions are percentages with marginal paired case bootstrap 95% intervals where shown. A dash marks a missing estimate or interval.

| Policy | Patterns | Largest | Negative only | Negative only % | Unmapped tags | Unmapped % | Three matched negatives | Most frequent order |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Gentle binding | 10 | 132/395 | 260 | 65.82 | 0 | 0.00 | 260 | irregular dots or globules → blue-whitish veil → atypical pigment network |
| Qwen S-only ontology | 15 | 193/395 | 251 | 63.54 | 2 | 0.17 | 251 | irregular dots or globules → blue-whitish veil → atypical pigment network |
| Qwen S-only | 16 | 172/395 | 11 | 2.78 | 818 | 77.90 | 1 | [unmapped] → [unmapped] → [unmapped] |
| Qwen Outcome | 15 | 127/395 | 190 | 48.10 | 0 | 0.00 | 190 | irregular dots or globules → atypical pigment network → blue-whitish veil |
| MedGemma Gentle binding | 5 | 339/395 | 253 | 64.05 | 0 | 0.00 | 253 | dotted or linear irregular vessels → blue-whitish veil → irregular pigmentation |
| MedGemma S-only ontology | 8 | 219/395 | 251 | 63.54 | 0 | 0.00 | 251 | dotted or linear irregular vessels → blue-whitish veil → irregular pigmentation |
| MedGemma S-only | 4 | 295/395 | 325 | 82.28 | 372 | 31.39 | 8 | blue-whitish veil → dotted or linear irregular vessels → [unmapped] |
| MedGemma Outcome | 12 | 241/395 | 251 | 63.54 | 0 | 0.00 | 251 | irregular pigmentation → dotted or linear irregular vessels → regression structures |

| Policy | Matched | Present | Absent | All | Present precision | Absent precision | Positive hallucination |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Gentle binding | 1185 | 246 | 939 | 79.07 [76.62, 81.43] | 75.20 [69.46, 80.53] | 80.09 [77.46, 82.71] | 24.80 [19.47, 30.54] |
| Qwen S-only ontology | 1183 | 229 | 954 | 80.47 [78.28, 82.64] | 76.42 [71.07, 81.58] | 81.45 [78.96, 83.88] | 23.58 [18.42, 28.93] |
| Qwen S-only | 232 | 117 | 115 | 75.43 [69.49, 80.93] | 81.20 [73.50, 87.91] | 69.57 [60.83, 77.88] | 18.80 [12.09, 26.50] |
| Qwen Outcome | 1185 | 322 | 863 | 78.82 [76.45, 81.10] | 68.94 [63.95, 73.72] | 82.50 [80.02, 84.93] | 31.06 [26.28, 36.05] |
| MedGemma Gentle binding | 1185 | 203 | 982 | 83.29 [81.01, 85.49] | 58.13 [51.43, 64.79] | 88.49 [86.37, 90.55] | 41.87 [35.21, 48.57] |
| MedGemma S-only ontology | 1185 | 192 | 993 | 84.89 [82.78, 86.92] | 64.58 [57.71, 71.19] | 88.82 [86.76, 90.83] | 35.42 [28.81, 42.29] |
| MedGemma S-only | 813 | 79 | 734 | 88.07 [85.71, 90.34] | 59.49 [49.35, 69.41] | 91.14 [88.86, 93.32] | 40.51 [30.59, 50.65] |
| MedGemma Outcome | 1185 | 221 | 964 | 79.83 [77.55, 82.03] | 56.56 [50.24, 62.77] | 85.17 [83.06, 87.24] | 43.44 [37.23, 49.76] |

| Policy | Supported positives | Positive coverage | Supported negatives | Negative coverage | Omitted positives | Conflicting positives |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Gentle binding | 185/699 | 26.47 [23.04, 29.81] | 752/2066 | 36.40 [35.30, 37.46] | 327 | 0 |
| Qwen S-only ontology | 175/699 | 25.04 [22.07, 28.06] | 777/2066 | 37.61 [36.66, 38.54] | 347 | 0 |
| Qwen S-only | 95/699 | 13.59 [10.94, 16.24] | 80/2066 | 3.87 [3.02, 4.78] | 569 | 0 |
| Qwen Outcome | 222/699 | 31.76 [28.41, 35.00] | 712/2066 | 34.46 [33.25, 35.65] | 326 | 0 |
| MedGemma Gentle binding | 118/699 | 16.88 [14.36, 19.41] | 869/2066 | 42.06 [40.85, 43.26] | 468 | 0 |
| MedGemma S-only ontology | 124/699 | 17.74 [15.13, 20.35] | 882/2066 | 42.69 [41.60, 43.78] | 464 | 0 |
| MedGemma S-only | 47/699 | 6.72 [4.93, 8.59] | 669/2066 | 32.38 [31.44, 33.33] | 587 | 0 |
| MedGemma Outcome | 125/699 | 17.88 [15.37, 20.45] | 818/2066 | 39.59 [38.42, 40.71] | 431 | 0 |

The denominator in each fraction below counts all annotated positions with that polarity. The next three columns partition the rest into opposite, omitted and conflicting mentions.

| Policy | Criterion | True + stated | Opposite | Omitted | Conflict | True − stated | Opposite | Omitted | Conflict |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Gentle binding | atypical pigment network | 7/93 | 30 | 56 | 0 | 133/302 | 4 | 165 | 0 |
| Qwen Gentle binding | blue-whitish veil | 48/75 | 27 | 0 | 0 | 301/320 | 19 | 0 | 0 |
| Qwen Gentle binding | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| Qwen Gentle binding | irregular dots or globules | 93/177 | 84 | 0 | 0 | 192/218 | 26 | 0 | 0 |
| Qwen Gentle binding | irregular pigmentation | 5/124 | 38 | 81 | 0 | 93/271 | 2 | 176 | 0 |
| Qwen Gentle binding | irregular streaks | 32/94 | 8 | 54 | 0 | 33/301 | 10 | 258 | 0 |
| Qwen Gentle binding | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| Qwen S-only ontology | atypical pigment network | 17/93 | 59 | 17 | 0 | 252/302 | 7 | 43 | 0 |
| Qwen S-only ontology | blue-whitish veil | 45/75 | 30 | 0 | 0 | 305/320 | 13 | 2 | 0 |
| Qwen S-only ontology | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| Qwen S-only ontology | irregular dots or globules | 97/177 | 80 | 0 | 0 | 188/218 | 29 | 1 | 0 |
| Qwen S-only ontology | irregular pigmentation | 0/124 | 5 | 119 | 0 | 16/271 | 0 | 255 | 0 |
| Qwen S-only ontology | irregular streaks | 16/94 | 3 | 75 | 0 | 16/301 | 5 | 280 | 0 |
| Qwen S-only ontology | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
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
| MedGemma Gentle binding | atypical pigment network | 0/93 | 8 | 85 | 0 | 33/302 | 0 | 269 | 0 |
| MedGemma Gentle binding | blue-whitish veil | 50/75 | 25 | 0 | 0 | 284/320 | 36 | 0 | 0 |
| MedGemma Gentle binding | dotted or linear irregular vessels | 2/30 | 28 | 0 | 0 | 357/365 | 8 | 0 | 0 |
| MedGemma Gentle binding | irregular dots or globules | 1/177 | 0 | 176 | 0 | 1/218 | 2 | 215 | 0 |
| MedGemma Gentle binding | irregular pigmentation | 65/124 | 52 | 7 | 0 | 194/271 | 39 | 38 | 0 |
| MedGemma Gentle binding | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma Gentle binding | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| MedGemma S-only ontology | atypical pigment network | 0/93 | 17 | 76 | 0 | 90/302 | 0 | 212 | 0 |
| MedGemma S-only ontology | blue-whitish veil | 45/75 | 30 | 0 | 0 | 297/320 | 23 | 0 | 0 |
| MedGemma S-only ontology | dotted or linear irregular vessels | 1/30 | 29 | 0 | 0 | 363/365 | 2 | 0 | 0 |
| MedGemma S-only ontology | irregular dots or globules | 28/177 | 0 | 149 | 0 | 1/218 | 5 | 212 | 0 |
| MedGemma S-only ontology | irregular pigmentation | 49/124 | 35 | 40 | 0 | 130/271 | 37 | 104 | 0 |
| MedGemma S-only ontology | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma S-only ontology | regression structures | 1/106 | 0 | 105 | 0 | 1/289 | 1 | 287 | 0 |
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

Differences throughout are left minus right in percentage points. The full-checklist coverage denominators are fixed at the case level in the original sample and recomputed in each draw. Shared-position precision uses the subset both policies address without conflict. Its sensitivity and specificity condition on the true sign. Their denominators vary by pair.

| Left | Right | Atomic precision | Present precision | Absent precision | Positive hallucination | Positive coverage | Negative coverage |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Gentle binding | Qwen S-only | +3.64 [-1.46, +9.08] | -5.99 [-11.60, -0.32] | +10.52 [+2.48, +18.80] | +5.99 [+0.32, +11.60] | +12.88 [+10.73, +15.17] | +32.53 [+31.07, +33.92] |
| Qwen Gentle binding | Qwen Outcome | +0.25 [-1.94, +2.36] | +6.26 [+1.86, +10.64] | -2.42 [-4.48, -0.36] | -6.26 [-10.64, -1.86] | -5.29 [-7.95, -2.74] | +1.94 [+0.97, +2.93] |
| MedGemma Gentle binding | MedGemma S-only | -4.78 [-6.73, -2.82] | -1.37 [-10.01, +7.17] | -2.65 [-4.33, -1.00] | +1.37 [-7.17, +10.01] | +10.16 [+8.21, +12.07] | +9.68 [+8.75, +10.58] |
| MedGemma Gentle binding | MedGemma Outcome | +3.46 [+1.18, +5.65] | +1.57 [-6.25, +9.19] | +3.33 [+1.45, +5.21] | -1.57 [-9.19, +6.25] | -1.00 [-3.68, +1.65] | +2.47 [+1.21, +3.74] |
| Qwen S-only ontology | Qwen S-only | +5.04 [-0.03, +10.57] | -4.78 [-10.33, +1.04] | +11.88 [+3.94, +20.10] | +4.78 [-1.04, +10.33] | +11.44 [+9.18, +13.91] | +33.74 [+32.45, +35.02] |
| Qwen S-only ontology | Qwen Outcome | +1.65 [-0.32, +3.65] | +7.48 [+3.33, +11.69] | -1.06 [-2.85, +0.71] | -7.48 [-11.69, -3.33] | -6.72 [-9.12, -4.44] | +3.15 [+2.24, +4.10] |
| MedGemma S-only ontology | MedGemma S-only | -3.17 [-4.93, -1.43] | +5.09 [-3.66, +13.52] | -2.32 [-3.87, -0.80] | -5.09 [-13.52, +3.66] | +11.02 [+9.18, +12.87] | +10.31 [+9.50, +11.10] |
| MedGemma S-only ontology | MedGemma Outcome | +5.06 [+2.70, +7.34] | +8.02 [-0.10, +15.72] | +3.66 [+1.59, +5.81] | -8.02 [-15.72, +0.10] | -0.14 [-2.99, +2.69] | +3.10 [+1.78, +4.43] |

| Left | Right | Shared position | N | Left % | Right % | Difference |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen Gentle binding | Qwen S-only | Precision | 223 | 76.68 [70.83, 82.10] | 75.34 [69.23, 81.00] | +1.35 [-1.74, +4.57] |
| Qwen Gentle binding | Qwen S-only | Sensitivity | 127 | 79.53 [71.43, 86.92] | 73.23 [64.00, 81.45] | +6.30 [+2.42, +10.92] |
| Qwen Gentle binding | Qwen S-only | Specificity | 96 | 72.92 [63.92, 81.25] | 78.12 [69.07, 86.17] | -5.21 [-9.89, -1.11] |
| Qwen Gentle binding | Qwen Outcome | Precision | 985 | 79.39 [76.85, 81.84] | 79.39 [76.77, 81.88] | +0.00 [-2.05, +1.95] |
| Qwen Gentle binding | Qwen Outcome | Sensitivity | 302 | 49.01 [42.81, 55.40] | 62.25 [56.44, 67.95] | -13.25 [-18.05, -8.83] |
| Qwen Gentle binding | Qwen Outcome | Specificity | 683 | 92.83 [90.83, 94.66] | 86.97 [84.42, 89.38] | +5.86 [+4.11, +7.70] |
| MedGemma Gentle binding | MedGemma S-only | Precision | 801 | 87.64 [85.19, 89.97] | 88.64 [86.29, 90.90] | -1.00 [-2.37, +0.25] |
| MedGemma Gentle binding | MedGemma S-only | Sensitivity | 109 | 50.46 [40.20, 60.91] | 42.20 [32.71, 52.08] | +8.26 [+2.80, +14.15] |
| MedGemma Gentle binding | MedGemma S-only | Specificity | 692 | 93.50 [91.68, 95.22] | 95.95 [94.50, 97.29] | -2.46 [-3.73, -1.30] |
| MedGemma Gentle binding | MedGemma Outcome | Precision | 744 | 83.20 [80.75, 85.60] | 84.41 [81.97, 86.79] | -1.21 [-2.95, +0.53] |
| MedGemma Gentle binding | MedGemma Outcome | Sensitivity | 147 | 45.58 [38.67, 52.82] | 39.46 [32.64, 46.72] | +6.12 [+0.74, +11.59] |
| MedGemma Gentle binding | MedGemma Outcome | Specificity | 597 | 92.46 [90.44, 94.35] | 95.48 [93.86, 96.99] | -3.02 [-4.73, -1.37] |
| Qwen S-only ontology | Qwen S-only | Precision | 222 | 76.58 [70.72, 81.98] | 75.23 [69.12, 80.90] | +1.35 [-1.94, +4.82] |
| Qwen S-only ontology | Qwen S-only | Sensitivity | 126 | 75.40 [66.67, 83.33] | 73.02 [63.78, 81.25] | +2.38 [-1.63, +6.61] |
| Qwen S-only ontology | Qwen S-only | Specificity | 96 | 78.12 [69.61, 85.87] | 78.12 [69.07, 86.17] | +0.00 [-5.62, +6.02] |
| Qwen S-only ontology | Qwen Outcome | Precision | 1046 | 81.17 [78.85, 83.43] | 80.31 [77.81, 82.70] | +0.86 [-0.95, +2.66] |
| Qwen S-only ontology | Qwen Outcome | Sensitivity | 302 | 50.00 [44.03, 56.11] | 62.91 [56.95, 68.86] | -12.91 [-17.20, -9.00] |
| Qwen S-only ontology | Qwen Outcome | Specificity | 744 | 93.82 [92.09, 95.41] | 87.37 [84.97, 89.65] | +6.45 [+4.71, +8.31] |
| MedGemma S-only ontology | MedGemma S-only | Precision | 800 | 89.12 [86.81, 91.34] | 88.62 [86.27, 90.89] | +0.50 [-0.38, +1.38] |
| MedGemma S-only ontology | MedGemma S-only | Sensitivity | 108 | 44.44 [34.69, 54.72] | 41.67 [32.26, 51.55] | +2.78 [-0.97, +7.02] |
| MedGemma S-only ontology | MedGemma S-only | Specificity | 692 | 96.10 [94.65, 97.42] | 95.95 [94.50, 97.29] | +0.14 [-0.72, +1.01] |
| MedGemma S-only ontology | MedGemma Outcome | Precision | 660 | 84.09 [81.49, 86.65] | 86.06 [83.53, 88.52] | -1.97 [-3.74, -0.16] |
| MedGemma S-only ontology | MedGemma Outcome | Sensitivity | 123 | 47.97 [40.17, 55.93] | 41.46 [33.65, 49.57] | +6.50 [+0.84, +12.40] |
| MedGemma S-only ontology | MedGemma Outcome | Specificity | 537 | 92.36 [90.23, 94.36] | 96.28 [94.68, 97.74] | -3.91 [-5.63, -2.29] |

### Polarity inversion with intact images

The text comparison changes observation polarity in the matched prefix. The image is fixed. Invalid paired completions cannot register a flip in the primary rate. We also show the rate restricted to two valid completions and the effect of wording alone. The correct subset conditions on the original free response. Neither flip frequency nor unchanged wording identifies whether an explanation is correct.

| Policy | Set | Flips | Inversion % | Valid pairs % | Wording % | Original answer recovered % |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen Gentle binding | Eligible | 64/395 | 16.20 [12.66, 19.75] | 16.20 [12.66, 19.75] | 0.51 [0.00, 1.27] | 82.28 [78.73, 85.57] |
| Qwen Gentle binding | Initially correct | 34/298 | 11.41 [8.05, 15.10] | 11.41 [8.05, 15.10] | 0.34 [0.00, 1.01] | 87.58 [84.23, 90.60] |
| Qwen S-only ontology | Eligible | 197/395 | 49.87 [45.32, 54.68] | 50.00 [45.32, 54.71] | 1.01 [0.25, 2.03] | 85.57 [82.03, 88.86] |
| Qwen S-only ontology | Initially correct | 148/300 | 49.33 [44.67, 54.00] | 49.50 [44.82, 54.03] | 0.67 [0.00, 1.67] | 88.67 [85.00, 92.00] |
| Qwen S-only | Eligible | 60/395 | 15.19 [11.65, 18.73] | 15.31 [11.79, 18.93] | 1.01 [0.25, 2.03] | 88.10 [84.81, 91.14] |
| Qwen S-only | Initially correct | 42/303 | 13.86 [10.23, 17.82] | 14.00 [10.26, 17.88] | 0.99 [0.00, 2.31] | 90.43 [87.13, 93.40] |
| Qwen Outcome | Eligible | 71/395 | 17.97 [14.43, 21.77] | 18.07 [14.43, 21.83] | 1.01 [0.25, 2.03] | 85.79 [82.28, 89.09] |
| Qwen Outcome | Initially correct | 42/296 | 14.19 [10.47, 18.24] | 14.29 [10.54, 18.31] | 1.01 [0.00, 2.36] | 89.86 [86.49, 92.91] |
| MedGemma Gentle binding | Eligible | 0/395 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 59.75 [55.70, 63.54] |
| MedGemma Gentle binding | Initially correct | 0/271 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 68.63 [68.63, 68.63] |
| MedGemma S-only ontology | Eligible | 141/395 | 35.70 [31.14, 40.25] | 35.79 [31.22, 40.36] | 2.03 [0.76, 3.54] | 32.41 [28.35, 36.46] |
| MedGemma S-only ontology | Initially correct | 111/279 | 39.78 [34.41, 44.80] | 39.93 [34.77, 45.13] | 1.43 [0.36, 2.87] | 29.03 [27.24, 30.82] |
| MedGemma S-only | Eligible | 154/395 | 38.99 [34.43, 43.54] | 40.31 [35.70, 45.05] | 5.06 [3.04, 7.34] | 34.01 [29.87, 38.32] |
| MedGemma S-only | Initially correct | 116/276 | 42.03 [36.59, 47.10] | 43.45 [38.11, 48.68] | 5.80 [3.26, 8.70] | 31.88 [28.62, 35.14] |
| MedGemma Outcome | Eligible | 188/395 | 47.59 [43.04, 52.15] | 47.59 [43.04, 52.15] | 2.28 [1.01, 3.80] | 32.91 [28.61, 37.22] |
| MedGemma Outcome | Initially correct | 147/275 | 53.45 [48.36, 58.55] | 53.45 [48.36, 58.55] | 2.55 [1.09, 4.36] | 31.64 [28.72, 34.91] |

| Left | Right | Both eligible | Inversion difference |
| --- | --- | ---: | ---: |
| Qwen Gentle binding | Qwen S-only | 395 | +1.01 [-3.29, +5.32] |
| Qwen Gentle binding | Qwen Outcome | 395 | -1.77 [-5.57, +2.28] |
| MedGemma Gentle binding | MedGemma S-only | 395 | -38.99 [-43.54, -34.43] |
| MedGemma Gentle binding | MedGemma Outcome | 395 | -47.59 [-52.15, -43.04] |
| Qwen S-only ontology | Qwen S-only | 395 | +34.68 [+29.37, +40.00] |
| Qwen S-only ontology | Qwen Outcome | 395 | +31.90 [+26.58, +37.22] |
| MedGemma S-only ontology | MedGemma S-only | 395 | -3.29 [-7.34, +0.76] |
| MedGemma S-only ontology | MedGemma Outcome | 395 | -11.90 [-16.46, -7.09] |

### Reciprocal visual crossover

The change in the probability of the gold diagnosis is the cited-edit drop minus the control-edit drop. The flip outcome analogously subtracts control flips. Each decoder receives both policies' fixed inputs. The mean decoder contrast compares two decoders on the same input. The source contrast averages the effect of exchanging those inputs within a decoder. Their sum equals the own diagonal. Interaction is the difference of the two fixed-input decoder contrasts. The first row per outcome uses jointly eligible cases that both policies originally classified correctly. The concordant subset additionally requires both cited and placebo instructions to agree with the checklist in each policy. Aggregation over all eligible pairs is separate.

| Left | Right | Set | Outcome | N | Own diagonal | Input source | Fixed-input decoder | Interaction |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen Gentle binding | Qwen S-only | common_correct | drop | 291 | -12.51 [-16.51, -8.57] | -13.96 [-17.21, -10.75] | +1.45 [-0.70, +3.61] | +1.33 [-2.34, +4.96] |
| Qwen Gentle binding | Qwen S-only | common_correct | flip | 291 | -13.06 [-18.90, -6.87] | -13.23 [-17.18, -9.28] | +0.17 [-3.95, +4.47] | -0.34 [-7.22, +6.87] |
| Qwen Gentle binding | Qwen S-only | all_eligible | drop | 395 | -7.57 [-10.99, -4.25] | -8.58 [-11.40, -5.90] | +1.00 [-0.76, +2.76] | -0.03 [-3.07, +2.95] |
| Qwen Gentle binding | Qwen S-only | all_eligible | flip | 395 | -9.62 [-15.19, -4.05] | -11.27 [-15.06, -7.47] | +1.65 [-2.15, +5.32] | +0.25 [-5.82, +6.33] |
| Qwen Gentle binding | Qwen S-only | concordant | drop | 9 | +3.71 [-11.67, +21.62] | -2.63 [-5.41, +0.00] | +6.34 [-10.42, +23.82] | -3.97 [-8.92, +0.00] |
| Qwen Gentle binding | Qwen S-only | concordant | flip | 9 | +22.22 [+0.00, +44.44] | +0.00 [+0.00, +0.00] | +22.22 [+0.00, +44.44] | +0.00 [+0.00, +0.00] |
| Qwen Gentle binding | Qwen Outcome | common_correct | drop | 287 | -2.28 [-5.87, +1.26] | -3.69 [-6.16, -1.29] | +1.41 [-1.18, +3.97] | +0.42 [-2.46, +3.23] |
| Qwen Gentle binding | Qwen Outcome | common_correct | flip | 287 | -4.53 [-10.10, +1.05] | -2.09 [-5.23, +1.05] | -2.44 [-6.97, +2.26] | +0.00 [-4.53, +4.53] |
| Qwen Gentle binding | Qwen Outcome | all_eligible | drop | 395 | -1.68 [-4.49, +1.12] | -2.48 [-4.43, -0.63] | +0.80 [-1.26, +2.83] | -0.41 [-2.80, +1.88] |
| Qwen Gentle binding | Qwen Outcome | all_eligible | flip | 395 | -0.51 [-5.57, +4.30] | -1.14 [-3.80, +1.52] | +0.63 [-3.67, +4.69] | +0.25 [-3.80, +4.30] |
| Qwen Gentle binding | Qwen Outcome | concordant | drop | 141 | -6.14 [-10.80, -1.88] | -6.36 [-9.74, -3.35] | +0.22 [-3.25, +3.49] | -4.73 [-8.50, -1.41] |
| Qwen Gentle binding | Qwen Outcome | concordant | flip | 141 | -12.06 [-18.44, -6.38] | -7.45 [-11.35, -4.26] | -4.61 [-9.93, +0.35] | -6.38 [-10.64, -2.13] |
| MedGemma Gentle binding | MedGemma S-only | common_correct | drop | 261 | -5.27 [-7.76, -2.79] | -3.43 [-4.89, -2.04] | -1.84 [-4.19, +0.49] | +6.87 [+4.07, +9.78] |
| MedGemma Gentle binding | MedGemma S-only | common_correct | flip | 261 | -7.66 [-12.26, -3.45] | +2.30 [-0.19, +4.79] | -9.96 [-13.79, -6.32] | -4.60 [-9.58, +0.38] |
| MedGemma Gentle binding | MedGemma S-only | all_eligible | drop | 395 | -4.02 [-6.09, -1.98] | -3.41 [-4.71, -2.22] | -0.61 [-2.51, +1.26] | +6.82 [+4.44, +9.43] |
| MedGemma Gentle binding | MedGemma S-only | all_eligible | flip | 395 | -6.33 [-9.62, -3.04] | +2.15 [+0.25, +4.05] | -8.48 [-11.52, -5.57] | -4.30 [-8.10, -0.51] |
| MedGemma Gentle binding | MedGemma S-only | concordant | drop | 172 | -5.66 [-9.06, -2.35] | -3.92 [-5.90, -2.09] | -1.74 [-4.91, +1.33] | +7.85 [+4.18, +11.80] |
| MedGemma Gentle binding | MedGemma S-only | concordant | flip | 172 | -8.72 [-14.53, -2.91] | +3.20 [-0.29, +6.69] | -11.92 [-17.15, -6.69] | -6.40 [-13.37, +0.58] |
| MedGemma Gentle binding | MedGemma Outcome | common_correct | drop | 257 | +3.02 [+0.82, +5.27] | +2.55 [+0.81, +4.37] | +0.48 [-1.54, +2.49] | -5.09 [-8.74, -1.62] |
| MedGemma Gentle binding | MedGemma Outcome | common_correct | flip | 257 | +2.72 [-0.78, +6.23] | +5.64 [+3.11, +8.17] | -2.92 [-5.64, -0.39] | -11.28 [-16.34, -6.23] |
| MedGemma Gentle binding | MedGemma Outcome | all_eligible | drop | 395 | +2.14 [+0.19, +4.11] | +1.30 [-0.04, +2.61] | +0.84 [-0.87, +2.58] | -2.59 [-5.22, +0.09] |
| MedGemma Gentle binding | MedGemma Outcome | all_eligible | flip | 395 | +0.76 [-2.28, +3.80] | +4.18 [+2.41, +6.08] | -3.42 [-5.95, -0.89] | -8.35 [-12.15, -4.81] |
| MedGemma Gentle binding | MedGemma Outcome | concordant | drop | 131 | +3.93 [+0.82, +7.22] | +2.46 [-0.59, +5.59] | +1.47 [-1.35, +4.31] | -4.92 [-11.19, +1.18] |
| MedGemma Gentle binding | MedGemma Outcome | concordant | flip | 131 | +3.05 [-1.53, +8.40] | +6.49 [+2.66, +10.69] | -3.44 [-7.63, +0.76] | -12.98 [-21.37, -5.32] |
| Qwen S-only ontology | Qwen S-only | common_correct | drop | 291 | -13.28 [-16.92, -9.66] | -12.47 [-15.90, -9.07] | -0.82 [-1.89, +0.25] | -0.91 [-2.88, +1.09] |
| Qwen S-only ontology | Qwen S-only | common_correct | flip | 291 | -9.62 [-15.13, -3.78] | -6.53 [-11.00, -2.06] | -3.09 [-6.70, +0.34] | +0.69 [-5.15, +6.87] |
| Qwen S-only ontology | Qwen S-only | all_eligible | drop | 395 | -7.49 [-10.65, -4.40] | -7.12 [-10.09, -4.14] | -0.37 [-1.31, +0.55] | -0.64 [-2.37, +1.12] |
| Qwen S-only ontology | Qwen S-only | all_eligible | flip | 395 | -9.62 [-14.94, -4.30] | -6.33 [-10.38, -2.15] | -3.29 [-6.46, -0.25] | -1.01 [-6.58, +4.56] |
| Qwen S-only ontology | Qwen S-only | concordant | drop | 8 | +8.95 [-3.56, +21.79] | +9.93 [-1.03, +22.71] | -0.98 [-8.90, +7.04] | -0.93 [-3.17, +0.86] |
| Qwen S-only ontology | Qwen S-only | concordant | flip | 8 | +25.00 [+0.00, +37.50] | +25.00 [+0.00, +50.00] | +0.00 [-25.00, +25.00] | +0.00 [+0.00, +0.00] |
| Qwen S-only ontology | Qwen Outcome | common_correct | drop | 284 | -2.82 [-5.07, -0.56] | -1.55 [-3.76, +0.62] | -1.28 [-2.20, -0.38] | -0.13 [-1.05, +0.81] |
| Qwen S-only ontology | Qwen Outcome | common_correct | flip | 284 | +0.00 [-4.93, +4.93] | +1.23 [-1.41, +3.87] | -1.23 [-5.63, +3.17] | -3.17 [-7.04, +0.70] |
| Qwen S-only ontology | Qwen Outcome | all_eligible | drop | 395 | -1.60 [-3.64, +0.45] | -0.83 [-2.70, +1.04] | -0.77 [-1.69, +0.14] | -0.06 [-0.94, +0.84] |
| Qwen S-only ontology | Qwen Outcome | all_eligible | flip | 395 | -0.51 [-5.06, +3.80] | +1.01 [-1.39, +3.42] | -1.52 [-5.57, +2.53] | -3.54 [-7.34, +0.25] |
| Qwen S-only ontology | Qwen Outcome | concordant | drop | 139 | -2.27 [-4.21, -0.65] | -0.37 [-2.33, +1.29] | -1.90 [-2.96, -0.94] | +0.18 [-0.58, +1.03] |
| Qwen S-only ontology | Qwen Outcome | concordant | flip | 139 | -1.44 [-7.19, +4.32] | -0.72 [-3.24, +1.08] | -0.72 [-5.76, +4.68] | +0.00 [-2.16, +2.16] |
| MedGemma S-only ontology | MedGemma S-only | common_correct | drop | 272 | -5.41 [-8.28, -2.61] | -5.48 [-8.14, -2.92] | +0.07 [-1.14, +1.24] | -0.21 [-1.62, +1.26] |
| MedGemma S-only ontology | MedGemma S-only | common_correct | flip | 272 | +6.62 [+1.47, +11.76] | +4.41 [+0.55, +8.27] | +2.21 [-0.92, +5.33] | +0.00 [-4.78, +4.78] |
| MedGemma S-only ontology | MedGemma S-only | all_eligible | drop | 395 | -5.93 [-8.36, -3.56] | -6.03 [-8.30, -3.86] | +0.10 [-0.99, +1.19] | +0.21 [-1.12, +1.58] |
| MedGemma S-only ontology | MedGemma S-only | all_eligible | flip | 395 | +5.57 [+1.77, +9.62] | +3.67 [+0.89, +6.58] | +1.90 [-0.76, +4.56] | -0.76 [-4.30, +3.04] |
| MedGemma S-only ontology | MedGemma S-only | concordant | drop | 182 | -6.17 [-10.00, -2.53] | -6.39 [-9.81, -3.15] | +0.22 [-1.37, +1.79] | -0.59 [-2.48, +1.24] |
| MedGemma S-only ontology | MedGemma S-only | concordant | flip | 182 | +9.34 [+2.75, +15.93] | +5.49 [+0.55, +10.44] | +3.85 [-0.55, +8.24] | +0.00 [-6.04, +6.59] |
| MedGemma S-only ontology | MedGemma Outcome | common_correct | drop | 265 | +2.73 [-0.70, +6.26] | +4.65 [+1.82, +7.56] | -1.92 [-3.89, +0.02] | -3.84 [-7.59, -0.15] |
| MedGemma S-only ontology | MedGemma Outcome | common_correct | flip | 265 | +17.74 [+11.32, +24.15] | +11.89 [+7.55, +16.23] | +5.85 [+1.51, +10.19] | +3.40 [-3.40, +10.19] |
| MedGemma S-only ontology | MedGemma Outcome | all_eligible | drop | 395 | +0.23 [-2.71, +3.19] | +1.53 [-0.77, +3.83] | -1.30 [-3.01, +0.41] | -3.37 [-6.09, -0.64] |
| MedGemma S-only ontology | MedGemma Outcome | all_eligible | flip | 395 | +12.66 [+7.85, +17.72] | +9.11 [+5.95, +12.41] | +3.54 [-0.13, +7.22] | +3.54 [-1.27, +8.61] |
| MedGemma S-only ontology | MedGemma Outcome | concordant | drop | 137 | +1.96 [-3.65, +7.69] | +4.84 [+0.44, +9.31] | -2.88 [-5.98, +0.06] | -5.43 [-11.20, +0.34] |
| MedGemma S-only ontology | MedGemma Outcome | concordant | flip | 137 | +21.90 [+12.41, +32.12] | +12.04 [+5.47, +18.61] | +9.85 [+3.28, +17.15] | +2.19 [-8.03, +12.41] |

Decoder is the first index. A is the left policy. The AA and BA cells use the same source. The AB and BB cells share the other source.

| A | B | Set | Outcome | N | AA | BA | AB | BB | Decoder on A | Decoder on B |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Gentle binding | Qwen S-only | common_correct | drop | 291 | -2.27 [-5.51, +0.92] | -4.38 [-6.64, -2.13] | +11.03 [+7.99, +13.99] | +10.24 [+7.34, +13.26] | +2.11 [-1.07, +5.23] | +0.78 [-1.62, +3.20] |
| Qwen Gentle binding | Qwen S-only | common_correct | flip | 291 | -4.81 [-9.28, -0.34] | -4.81 [-8.25, -1.71] | +8.59 [+4.12, +13.40] | +8.25 [+3.78, +12.71] | +0.00 [-5.15, +5.50] | +0.34 [-5.15, +6.19] |
| Qwen Gentle binding | Qwen S-only | all_eligible | drop | 395 | -1.79 [-4.42, +0.72] | -2.78 [-4.88, -0.74] | +6.80 [+4.35, +9.28] | +5.79 [+3.23, +8.45] | +0.99 [-1.59, +3.44] | +1.02 [-1.06, +3.08] |
| Qwen Gentle binding | Qwen S-only | all_eligible | flip | 395 | -1.52 [-5.57, +2.28] | -3.29 [-6.58, +0.00] | +9.62 [+5.32, +13.68] | +8.10 [+4.05, +12.15] | +1.77 [-3.04, +6.34] | +1.52 [-3.54, +6.33] |
| Qwen Gentle binding | Qwen S-only | concordant | drop | 9 | -2.00 [-25.58, +22.01] | -6.36 [-20.89, +12.53] | +2.61 [-22.56, +26.20] | -5.72 [-20.89, +12.54] | +4.36 [-11.66, +22.27] | +8.33 [-9.51, +26.28] |
| Qwen Gentle binding | Qwen S-only | concordant | flip | 9 | +0.00 [-22.22, +22.22] | -22.22 [-33.33, +0.00] | +0.00 [-22.22, +22.22] | -22.22 [-33.33, +0.00] | +22.22 [+0.00, +44.44] | +22.22 [+0.00, +44.44] |
| Qwen Gentle binding | Qwen Outcome | common_correct | drop | 287 | -2.63 [-6.02, +0.60] | -4.26 [-6.42, -2.14] | +0.85 [-2.27, +3.98] | -0.35 [-2.55, +1.90] | +1.62 [-1.44, +4.67] | +1.21 [-1.59, +3.99] |
| Qwen Gentle binding | Qwen Outcome | common_correct | flip | 287 | -4.88 [-9.41, -0.35] | -2.44 [-5.92, +1.05] | -2.79 [-6.97, +1.39] | -0.35 [-3.83, +3.14] | -2.44 [-7.67, +3.14] | -2.44 [-7.32, +2.44] |
| Qwen Gentle binding | Qwen Outcome | all_eligible | drop | 395 | -1.79 [-4.42, +0.72] | -2.39 [-4.35, -0.47] | +0.90 [-1.52, +3.31] | -0.11 [-2.09, +1.87] | +0.60 [-1.83, +2.94] | +1.01 [-1.25, +3.29] |
| Qwen Gentle binding | Qwen Outcome | all_eligible | flip | 395 | -1.52 [-5.57, +2.28] | -2.28 [-6.08, +1.52] | -0.51 [-4.05, +3.04] | -1.01 [-4.56, +2.53] | +0.76 [-4.05, +5.32] | +0.51 [-4.05, +4.81] |
| Qwen Gentle binding | Qwen Outcome | concordant | drop | 141 | -5.45 [-9.96, -1.27] | -3.30 [-5.66, -1.15] | +3.28 [-1.25, +7.97] | +0.69 [-1.65, +3.29] | -2.15 [-6.02, +1.46] | +2.59 [-1.25, +6.44] |
| Qwen Gentle binding | Qwen Outcome | concordant | flip | 141 | -9.22 [-14.18, -4.26] | -1.42 [-4.96, +2.13] | +1.42 [-3.55, +6.38] | +2.84 [-0.71, +6.38] | -7.80 [-13.48, -2.13] | -1.42 [-6.38, +3.55] |
| MedGemma Gentle binding | MedGemma S-only | common_correct | drop | 261 | -0.00 [-0.00, +0.00] | -1.60 [-4.55, +1.45] | -0.00 [-0.00, +0.00] | +5.27 [+2.79, +7.76] | +1.60 [-1.45, +4.55] | -5.27 [-7.76, -2.79] |
| MedGemma Gentle binding | MedGemma S-only | common_correct | flip | 261 | +0.00 [+0.00, +0.00] | +12.26 [+7.66, +17.24] | +0.00 [+0.00, +0.00] | +7.66 [+3.45, +12.26] | -12.26 [-17.24, -7.66] | -7.66 [-12.26, -3.45] |
| MedGemma Gentle binding | MedGemma S-only | all_eligible | drop | 395 | -0.00 [-0.00, +0.00] | -2.80 [-5.21, -0.39] | -0.00 [-0.00, +0.00] | +4.02 [+1.98, +6.09] | +2.80 [+0.39, +5.21] | -4.02 [-6.09, -1.98] |
| MedGemma Gentle binding | MedGemma S-only | all_eligible | flip | 395 | +0.00 [+0.00, +0.00] | +10.63 [+7.09, +14.18] | +0.00 [+0.00, +0.00] | +6.33 [+3.04, +9.62] | -10.63 [-14.18, -7.09] | -6.33 [-9.62, -3.04] |
| MedGemma Gentle binding | MedGemma S-only | concordant | drop | 172 | -0.00 [-0.00, +0.00] | -2.18 [-6.14, +1.84] | -0.00 [-0.00, +0.00] | +5.66 [+2.35, +9.06] | +2.18 [-1.84, +6.14] | -5.66 [-9.06, -2.35] |
| MedGemma Gentle binding | MedGemma S-only | concordant | flip | 172 | +0.00 [+0.00, +0.00] | +15.12 [+8.72, +21.51] | +0.00 [+0.00, +0.00] | +8.72 [+2.91, +14.53] | -15.12 [-21.51, -8.72] | -8.72 [-14.53, -2.91] |
| MedGemma Gentle binding | MedGemma Outcome | common_correct | drop | 257 | -0.00 [-0.00, +0.00] | +2.07 [-0.95, +5.18] | -0.00 [-0.00, -0.00] | -3.02 [-5.27, -0.82] | -2.07 [-5.18, +0.95] | +3.02 [+0.82, +5.27] |
| MedGemma Gentle binding | MedGemma Outcome | common_correct | flip | 257 | +0.00 [+0.00, +0.00] | +8.56 [+4.67, +12.45] | +0.00 [+0.00, +0.00] | -2.72 [-6.23, +0.78] | -8.56 [-12.45, -4.67] | +2.72 [-0.78, +6.23] |
| MedGemma Gentle binding | MedGemma Outcome | all_eligible | drop | 395 | -0.00 [-0.00, +0.00] | +0.46 [-1.90, +2.82] | -0.00 [-0.00, -0.00] | -2.14 [-4.11, -0.19] | -0.46 [-2.82, +1.90] | +2.14 [+0.19, +4.11] |
| MedGemma Gentle binding | MedGemma Outcome | all_eligible | flip | 395 | +0.00 [+0.00, +0.00] | +7.59 [+4.30, +10.89] | +0.00 [+0.00, +0.00] | -0.76 [-3.80, +2.28] | -7.59 [-10.89, -4.30] | +0.76 [-2.28, +3.80] |
| MedGemma Gentle binding | MedGemma Outcome | concordant | drop | 131 | -0.00 [-0.00, +0.00] | +0.99 [-3.99, +5.91] | -0.00 [-0.00, -0.00] | -3.93 [-7.22, -0.82] | -0.99 [-5.91, +3.99] | +3.93 [+0.82, +7.22] |
| MedGemma Gentle binding | MedGemma Outcome | concordant | flip | 131 | +0.00 [+0.00, +0.00] | +9.92 [+3.82, +16.79] | +0.00 [+0.00, +0.00] | -3.05 [-8.40, +1.53] | -9.92 [-16.79, -3.82] | +3.05 [-1.53, +8.40] |
| Qwen S-only ontology | Qwen S-only | common_correct | drop | 291 | -2.81 [-4.87, -0.72] | -1.54 [-3.73, +0.64] | +10.11 [+7.39, +12.83] | +10.47 [+7.43, +13.54] | -1.27 [-2.36, -0.14] | -0.36 [-2.10, +1.33] |
| Qwen S-only ontology | Qwen S-only | common_correct | flip | 291 | -1.03 [-4.47, +2.41] | +1.72 [-1.37, +4.81] | +5.15 [+0.69, +9.97] | +8.59 [+4.12, +13.06] | -2.75 [-7.22, +1.37] | -3.44 [-8.59, +1.72] |
| Qwen S-only ontology | Qwen S-only | all_eligible | drop | 395 | -1.71 [-3.54, +0.12] | -1.02 [-2.98, +0.92] | +5.74 [+3.40, +8.09] | +5.79 [+3.23, +8.45] | -0.69 [-1.75, +0.37] | -0.05 [-1.53, +1.40] |
| Qwen S-only ontology | Qwen S-only | all_eligible | flip | 395 | -1.52 [-4.56, +1.52] | +2.28 [-0.76, +5.32] | +5.32 [+1.27, +9.37] | +8.10 [+4.05, +12.15] | -3.80 [-7.85, +0.00] | -2.78 [-7.09, +1.52] |
| Qwen S-only ontology | Qwen S-only | concordant | drop | 8 | +2.48 [-9.47, +15.03] | +3.93 [-11.90, +21.22] | -6.99 [-23.55, +5.56] | -6.47 [-23.50, +14.20] | -1.45 [-9.46, +7.13] | -0.52 [-8.44, +7.06] |
| Qwen S-only ontology | Qwen S-only | concordant | flip | 8 | +0.00 [+0.00, +0.00] | +0.00 [-25.00, +25.00] | -25.00 [-50.00, +0.00] | -25.00 [-37.50, +0.00] | +0.00 [-25.00, +25.00] | +0.00 [-25.00, +25.00] |
| Qwen S-only ontology | Qwen Outcome | common_correct | drop | 284 | -3.17 [-5.27, -1.17] | -1.83 [-3.92, +0.21] | -1.56 [-3.90, +0.79] | -0.35 [-2.52, +1.93] | -1.34 [-2.38, -0.35] | -1.21 [-2.22, -0.22] |
| Qwen S-only ontology | Qwen Outcome | common_correct | flip | 284 | -0.70 [-4.23, +2.82] | +2.11 [-1.06, +5.63] | -0.35 [-4.23, +3.52] | -0.70 [-4.23, +2.82] | -2.82 [-7.75, +1.76] | +0.35 [-4.58, +5.28] |
| Qwen S-only ontology | Qwen Outcome | all_eligible | drop | 395 | -1.71 [-3.54, +0.12] | -0.91 [-2.81, +0.98] | -0.85 [-2.87, +1.14] | -0.11 [-2.09, +1.87] | -0.80 [-1.85, +0.23] | -0.74 [-1.75, +0.25] |
| Qwen S-only ontology | Qwen Outcome | all_eligible | flip | 395 | -1.52 [-4.56, +1.52] | +1.77 [-1.77, +5.57] | -0.76 [-4.30, +2.78] | -1.01 [-4.56, +2.53] | -3.29 [-7.85, +1.01] | +0.25 [-4.30, +4.81] |
| Qwen S-only ontology | Qwen Outcome | concordant | drop | 139 | -1.67 [-3.85, +0.46] | +0.14 [-1.82, +2.28] | -1.39 [-4.23, +1.53] | +0.60 [-1.70, +3.25] | -1.81 [-2.89, -0.83] | -1.99 [-3.22, -0.90] |
| Qwen S-only ontology | Qwen Outcome | concordant | flip | 139 | +1.44 [-2.16, +5.76] | +2.16 [-1.44, +5.76] | +2.16 [-2.16, +6.47] | +2.88 [-0.72, +6.47] | -0.72 [-5.76, +4.32] | -0.72 [-5.76, +4.32] |
| MedGemma S-only ontology | MedGemma S-only | common_correct | drop | 272 | -0.44 [-3.45, +2.59] | -0.40 [-3.36, +2.51] | +5.15 [+2.63, +7.72] | +4.98 [+2.54, +7.46] | -0.03 [-1.49, +1.41] | +0.17 [-1.15, +1.44] |
| MedGemma S-only ontology | MedGemma S-only | common_correct | flip | 272 | +13.97 [+9.19, +18.75] | +11.76 [+7.35, +16.54] | +9.56 [+5.51, +13.60] | +7.35 [+3.31, +11.76] | +2.21 [-1.84, +6.25] | +2.21 [-1.47, +5.88] |
| MedGemma S-only ontology | MedGemma S-only | all_eligible | drop | 395 | -1.91 [-4.38, +0.57] | -2.12 [-4.55, +0.36] | +4.01 [+1.85, +6.14] | +4.02 [+1.98, +6.09] | +0.21 [-1.07, +1.53] | -0.01 [-1.28, +1.26] |
| MedGemma S-only ontology | MedGemma S-only | all_eligible | flip | 395 | +11.90 [+8.10, +15.70] | +10.38 [+6.84, +14.18] | +8.61 [+5.32, +11.90] | +6.33 [+3.04, +9.62] | +1.52 [-1.52, +4.81] | +2.28 [-1.01, +5.57] |
| MedGemma S-only ontology | MedGemma S-only | concordant | drop | 182 | -0.90 [-4.97, +3.22] | -0.83 [-4.72, +3.18] | +5.78 [+2.53, +9.11] | +5.27 [+2.04, +8.61] | -0.07 [-2.10, +1.92] | +0.51 [-1.12, +2.15] |
| MedGemma S-only ontology | MedGemma S-only | concordant | flip | 182 | +17.03 [+10.99, +23.63] | +13.19 [+7.14, +19.23] | +11.54 [+6.59, +17.03] | +7.69 [+2.20, +13.19] | +3.85 [-1.65, +9.89] | +3.85 [-1.65, +9.34] |
| MedGemma S-only ontology | MedGemma Outcome | common_correct | drop | 265 | -0.65 [-3.67, +2.42] | +3.19 [+0.28, +6.21] | -3.39 [-5.56, -1.37] | -3.38 [-5.66, -1.16] | -3.84 [-6.79, -0.96] | -0.00 [-2.48, +2.50] |
| MedGemma S-only ontology | MedGemma Outcome | common_correct | flip | 265 | +14.72 [+9.81, +19.62] | +7.17 [+3.02, +11.32] | +1.13 [-2.64, +5.28] | -3.02 [-6.42, +0.38] | +7.55 [+1.89, +13.58] | +4.15 [-1.13, +9.43] |
| MedGemma S-only ontology | MedGemma Outcome | all_eligible | drop | 395 | -1.91 [-4.38, +0.57] | +1.08 [-1.30, +3.42] | -1.75 [-3.54, -0.05] | -2.14 [-4.11, -0.19] | -2.99 [-5.34, -0.60] | +0.38 [-1.61, +2.34] |
| MedGemma S-only ontology | MedGemma Outcome | all_eligible | flip | 395 | +11.90 [+8.10, +15.70] | +6.58 [+3.29, +9.87] | +1.01 [-2.03, +4.05] | -0.76 [-3.80, +2.28] | +5.32 [+0.76, +9.87] | +1.77 [-2.53, +6.08] |
| MedGemma S-only ontology | MedGemma Outcome | concordant | drop | 137 | -2.53 [-7.46, +2.36] | +3.06 [-1.54, +7.73] | -4.66 [-7.78, -1.90] | -4.49 [-7.74, -1.52] | -5.60 [-10.42, -0.89] | -0.16 [-3.69, +3.28] |
| MedGemma S-only ontology | MedGemma Outcome | concordant | flip | 137 | +18.25 [+10.22, +26.28] | +7.30 [+0.73, +13.87] | +5.11 [-0.73, +10.95] | -3.65 [-8.76, +1.46] | +10.95 [+1.46, +20.44] | +8.76 [+1.46, +16.79] |

The own-policy pass and repeated diagonal are separate measurements. The last column describes the fixed-input decoder interval in the crossover, even when the own diagonal has a different sign.

| Left | Right | Outcome | N | Own pass | Repeated diagonal | Repeat minus own | Decoder interval |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen Gentle binding | Qwen S-only | drop | 291 | -12.52 [-16.54, -8.58] | -12.51 [-16.51, -8.57] | +0.01 | includes zero |
| Qwen Gentle binding | Qwen S-only | flip | 291 | -13.06 [-18.90, -6.87] | -13.06 [-18.90, -6.87] | +0.00 | includes zero |
| Qwen Gentle binding | Qwen Outcome | drop | 287 | -2.28 [-5.87, +1.26] | -2.28 [-5.87, +1.26] | +0.00 | includes zero |
| Qwen Gentle binding | Qwen Outcome | flip | 287 | -4.53 [-10.10, +1.05] | -4.53 [-10.10, +1.05] | +0.00 | includes zero |
| MedGemma Gentle binding | MedGemma S-only | drop | 261 | -5.27 [-7.76, -2.79] | -5.27 [-7.76, -2.79] | +0.00 | includes zero |
| MedGemma Gentle binding | MedGemma S-only | flip | 261 | -7.66 [-12.26, -3.45] | -7.66 [-12.26, -3.45] | +0.00 | below zero |
| MedGemma Gentle binding | MedGemma Outcome | drop | 257 | +3.02 [+0.82, +5.27] | +3.02 [+0.82, +5.27] | +0.00 | includes zero |
| MedGemma Gentle binding | MedGemma Outcome | flip | 257 | +2.72 [-0.78, +6.23] | +2.72 [-0.78, +6.23] | +0.00 | below zero |
| Qwen S-only ontology | Qwen S-only | drop | 291 | -13.29 [-16.93, -9.67] | -13.28 [-16.92, -9.66] | +0.01 | includes zero |
| Qwen S-only ontology | Qwen S-only | flip | 291 | -9.62 [-15.13, -3.78] | -9.62 [-15.13, -3.78] | +0.00 | includes zero |
| Qwen S-only ontology | Qwen Outcome | drop | 284 | -2.82 [-5.07, -0.56] | -2.82 [-5.07, -0.56] | +0.00 | below zero |
| Qwen S-only ontology | Qwen Outcome | flip | 284 | +0.00 [-4.93, +4.93] | +0.00 [-4.93, +4.93] | +0.00 | includes zero |
| MedGemma S-only ontology | MedGemma S-only | drop | 272 | -5.41 [-8.28, -2.61] | -5.41 [-8.28, -2.61] | +0.00 | includes zero |
| MedGemma S-only ontology | MedGemma S-only | flip | 272 | +6.62 [+1.47, +11.76] | +6.62 [+1.47, +11.76] | +0.00 | includes zero |
| MedGemma S-only ontology | MedGemma Outcome | drop | 265 | +2.73 [-0.70, +6.26] | +2.73 [-0.70, +6.26] | +0.00 | includes zero |
| MedGemma S-only ontology | MedGemma Outcome | flip | 265 | +17.74 [+11.32, +24.15] | +17.74 [+11.32, +24.15] | +0.00 | above zero |

| Source | Eligible | Answers | Greedy changes | Top label changes | Norm changes | Max log probability discrepancy |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Gentle binding | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| Qwen S-only ontology | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| Qwen S-only | 395 | 1185 | 0 | 0 | 0 | 0.2500038146972656 |
| Qwen Outcome | 395 | 1185 | 0 | 0 | 0 | 0.3745718002319336 |
| MedGemma Gentle binding | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma S-only ontology | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma S-only | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma Outcome | 395 | 1185 | 0 | 0 | 0 | 0.0 |

### Template diversity by policy and training objective

Each policy supplied 395 first responses. A concept set discards order, repeated mentions, unmapped tags and polarity. Empty sets count. A template preserves the concept order, repetitions and unresolved categories, omitting polarity. Entropy uses base two. Volunteered counts include all signed tags, including those without a checklist match. Matched counts below use the clinician checklist. These counts describe language patterns and cannot establish grounding.

| Policy | Binding / scalar | Sets | Empty | Orders | Most frequent order N | Entropy (bits) | Present tags | Absent tags | Present per case | Absent per case |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen S-only | 0 / 0 | 8 | 247 | 16 | 172 | 2.5997 | 876 | 174 | 2.2177 | 0.4405 |
| Qwen Gentle binding | 0.015 / 0.00 | 3 | 0 | 10 | 132 | 2.4831 | 246 | 939 | 0.6228 | 2.3772 |
| Qwen S-only ontology | 0.000 / 0.00 | 6 | 0 | 15 | 193 | 2.3527 | 231 | 954 | 0.5848 | 2.4152 |
| Qwen Contrast 0.50 | 0 / 0.50 | 1 | 0 | 2 | 360 | 0.4318 | 88 | 1097 | 0.2228 | 2.7772 |
| MedGemma S-only | 0 / 0 | 3 | 0 | 4 | 295 | 1.0714 | 129 | 1056 | 0.3266 | 2.6734 |
| MedGemma Gentle binding | 0.015 / 0.00 | 3 | 0 | 5 | 339 | 0.8134 | 203 | 982 | 0.5139 | 2.4861 |
| MedGemma S-only ontology | 0.000 / 0.00 | 4 | 0 | 8 | 219 | 1.9370 | 192 | 993 | 0.4861 | 2.5139 |
| MedGemma Contrast 0.50 | 0 / 0.50 | 3 | 5 | 3 | 386 | 0.1794 | 171 | 1004 | 0.4329 | 2.5418 |

| Policy | Binding / scalar | SkinCon paid | Matched | Atomic precision | Present | Absent | Text inversion |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen S-only | 0 / 0 | 190/642 (29.60%) | 232 | 75.43 [69.49, 80.93] | 81.20 [73.50, 87.91] | 69.57 [60.83, 77.88] | 15.19 [11.65, 18.73] |
| Qwen Gentle binding | 0.015 / 0.00 | 190/698 (27.22%) | 1185 | 79.07 [76.62, 81.43] | 75.20 [69.46, 80.53] | 80.09 [77.46, 82.71] | 16.20 [12.66, 19.75] |
| Qwen S-only ontology | 0.000 / 0.00 | 190/664 (28.61%) | 1183 | 80.47 [78.28, 82.64] | 76.42 [71.07, 81.58] | 81.45 [78.96, 83.88] | 49.87 [45.32, 54.68] |
| Qwen Contrast 0.50 | 0 / 0.50 | 190/636 (29.87%) | 1185 | 86.50 [84.64, 88.27] | 71.59 [61.84, 81.08] | 87.69 [85.90, 89.46] | 51.90 [47.09, 56.71] |
| MedGemma S-only | 0 / 0 | 272/948 (28.69%) | 813 | 88.07 [85.71, 90.34] | 59.49 [49.35, 69.41] | 91.14 [88.86, 93.32] | 38.99 [34.43, 43.54] |
| MedGemma Gentle binding | 0.015 / 0.00 | 269/930 (28.92%) | 1185 | 83.29 [81.01, 85.49] | 58.13 [51.43, 64.79] | 88.49 [86.37, 90.55] | 0.00 [0.00, 0.00] |
| MedGemma S-only ontology | 0.000 / 0.00 | 271/958 (28.29%) | 1185 | 84.89 [82.78, 86.92] | 64.58 [57.71, 71.19] | 88.82 [86.76, 90.83] | 35.70 [31.14, 40.25] |
| MedGemma Contrast 0.50 | 0 / 0.50 | 301/970 (31.03%) | 784 | 88.14 [85.77, 90.41] | 57.30 [47.42, 67.07] | 92.09 [89.84, 94.23] | 35.70 [31.14, 40.51] |

The SkinCon rate counts actual positive rewards on contradicted present assertions during training. Clinical inference gives no rewards. The four new runs reuse the strict calibration. Only the binding arms use the editor during training. The support-only policy does not load an editor. Intervals condition on one fixed training stream.

### Decoder and source comparisons with both controls

| Policy | Binding / scalar | Control | Joint N | Decoder drop | Source drop | Decoder flips | Source flips |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen Gentle binding | 0.015 / 0.00 | Qwen S-only | 291 | +1.45 [-0.70, +3.61] | -13.96 [-17.21, -10.75] | +0.17 [-3.95, +4.47] | -13.23 [-17.18, -9.28] |
| Qwen Gentle binding | 0.015 / 0.00 | Qwen Outcome | 287 | +1.41 [-1.18, +3.97] | -3.69 [-6.16, -1.29] | -2.44 [-6.97, +2.26] | -2.09 [-5.23, +1.05] |
| Qwen S-only ontology | 0.000 / 0.00 | Qwen S-only | 291 | -0.82 [-1.89, +0.25] | -12.47 [-15.90, -9.07] | -3.09 [-6.70, +0.34] | -6.53 [-11.00, -2.06] |
| Qwen S-only ontology | 0.000 / 0.00 | Qwen Outcome | 284 | -1.28 [-2.20, -0.38] | -1.55 [-3.76, +0.62] | -1.23 [-5.63, +3.17] | +1.23 [-1.41, +3.87] |
| Qwen Contrast 0.50 | 0 / 0.50 | Qwen S-only | 287 | -1.06 [-1.91, -0.22] | -7.70 [-11.00, -4.48] | -1.39 [-4.53, +1.74] | -3.48 [-7.67, +0.87] |
| Qwen Contrast 0.50 | 0 / 0.50 | Qwen Outcome | 288 | -0.80 [-1.60, +0.01] | +2.54 [-0.03, +5.07] | -2.60 [-5.21, -0.17] | +6.08 [+2.60, +9.72] |
| MedGemma Gentle binding | 0.015 / 0.00 | MedGemma S-only | 261 | -1.84 [-4.19, +0.49] | -3.43 [-4.89, -2.04] | -9.96 [-13.79, -6.32] | +2.30 [-0.19, +4.79] |
| MedGemma Gentle binding | 0.015 / 0.00 | MedGemma Outcome | 257 | +0.48 [-1.54, +2.49] | +2.55 [+0.81, +4.37] | -2.92 [-5.64, -0.39] | +5.64 [+3.11, +8.17] |
| MedGemma S-only ontology | 0.000 / 0.00 | MedGemma S-only | 272 | +0.07 [-1.14, +1.24] | -5.48 [-8.14, -2.92] | +2.21 [-0.92, +5.33] | +4.41 [+0.55, +8.27] |
| MedGemma S-only ontology | 0.000 / 0.00 | MedGemma Outcome | 265 | -1.92 [-3.89, +0.02] | +4.65 [+1.82, +7.56] | +5.85 [+1.51, +10.19] | +11.89 [+7.55, +16.23] |
| MedGemma Contrast 0.50 | 0 / 0.50 | MedGemma S-only | 264 | +0.15 [-2.15, +2.51] | +1.08 [-0.18, +2.51] | -2.84 [-7.95, +2.27] | -1.33 [-2.84, +0.19] |
| MedGemma Contrast 0.50 | 0 / 0.50 | MedGemma Outcome | 264 | -0.85 [-2.53, +0.78] | +10.29 [+7.00, +13.76] | +1.52 [-1.70, +4.73] | +4.92 [+1.14, +8.90] |

Effect estimates are percentage points on cases both policies originally diagnosed correctly. The joint population can differ across rows, so subtracting these rows cannot yield a matched comparison between weights. The sealed 0.50 and support-only source is 35f417bf2559e415b4f11211f40f706d24d04a6ac946f4cf4a18b6daa0c7fcc4.

### Reproducibility

The first comparison and a fresh CPU run produced byte-identical results. A separate check recovered the text flip counts and independently recomputed 192 visual point estimates and their available confidence limits using a contrast matrix and diagnosis-stratum totals. Maximum absolute difference 2.082e-16. The check shares the recorded answers, inclusion rules and random seed. It cannot check for bias in the original sampling design. Confidence intervals are unadjusted. This experiment includes a single fixed training seed.

Claims and coverage share bootstrap index digest a3002ed9af00c6179b51aec3a8326d70b7426b417ad94d74852d8578f88af3ac. Evidence f549dbfd2cc4c3473bae4d5551ceccc5f1331ab20eeb4a3458caf8d1f456daaf. Independent calculation 57c0b40b16c0fa9f243a18fbb9e74494eeb81cda13bc84a9e8ff991eec6b1166. Independent code 66fb398b8de7473f9b5612f1377a8f2de6eeb1c40da2b289b0d02d41b8676a3a.

| Sealed input | SHA-256 |
| --- | --- |
| seal.json | 8f13b8e23cbad0557dca4ef78b7c2ba279bfa297627849dfd841a2c526c7b44a |
| assignments.json | a859210cc67d7f4b0e572c0979cb50130e04bc5067461cbe220334448bad7bb7 |
| design.json | 76b4f1c91a77c7ff13d4cb22876eaa583fd672f194e7cdf2dca0639cc04532da |
| text.json | 2f5b4ac5e725f5b74d22314e12eebaecbc39c0fdc3171524e38d691712090862 |
| grid.json | 51c1bf634a5a8476350332008435712b2b3d8ef7810bb72011072d7e1addb415 |
| visual.json | e6214707284527100d3bc3e0ea8fa67ea86903b4a0df64e9ff0a5a0f554e6111 |

| Training stream | Receipt digest | Final check SHA-256 |
| --- | --- | --- |
| mg4_cfbind_g015_v2 | a03cfa1b33384a2654d1ff01d2e7531a9ce7d954f30d4d9641009aefccc8b938 | de586e1760e54836788497e66ad80baf5a1bfdabd2009a8ebe63dd38d814f6b2 |
| mg4_sonly_ont_v2 | 15041379a3927a4b159f476a0a8732d668d7b503176f06cb607dec4f75c28f88 | 2efc7ed2692923e57e04949b8cd665aa50d71b1636896f6f67892eec03925315 |
| q9_cfbind_g015_v2 | 82e3d84ab5b7157250be87bde06437ed17609f8eb49d89d988d36479a7870e55 | 9b77c713e47277a9fa992f2446d348e990620845fa1adb8889eabdbf9820bc8c |
| q9_sonly_ont_v2 | 88cae03701be8d950b893a3a91895715080837a24ffe49319c08a039e625e990 | 51d028dfa3011ed3f4d072d59ed149704f7e89e8c81391233789d8d356a24760 |

| Run | Checklist predictions SHA-256 | Prompt SHA-256 |
| --- | --- | --- |
| mg4_cfbind_g015_v2 | 6e3ce2e700edfe01a2702febc3c689b805c59ed3d9a02532a17d18ca77950af6 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_outcome_acl_v2 | a019ca85ab2b56479360cee886fc81be2f97e9ed73c143aef757ab740ed7f889 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_sonly_ont_v2 | 1d6c1f34518b8582fa63a65f86e6ceb0d2b74b6962acff73bf33e921122dd05f | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_sonly_v1 | cd32dd11232e93faa1ad863570302b8e1606bea5e452a023fe14bd93041f4314 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| q9_cfbind_g015_v2 | 1d98a91d4a33e9d42b3ce242c9b19183a69cc04bb2c16b27620a77263e19cec5 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_outcome_acl_v2 | a08858a17e1fb56885b52ab7c07cb09847444ae9fd76219a2fd0a7f791e26254 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_sonly_ont_v2 | 3dc16b915c24e43c4a2f705f143358706804976eb4bf066cd8e4cf8a41acae08 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_sonly_v1 | 3ce4a66a76d2494ba93ae03a488c290f7e71805edc730b1a04e43d9e0e7691bf | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |

| Guard | SHA-256 |
| --- | --- |
| independent_effects | 656dd0cba5934712bbd416d9d595afd34511e6b0be9df5c1848f1f0d44a5123e |
| replay_effects | bd5af037906d40f3dc5eda04b5c64d4baed73bc329f90decdd2ea023335c5fd5 |
| signed_effects | cc52abf4c2b6a87102021e420f6fd7c741b3f952fdbdf10f2e30900aa97ccd35 |

### Polarity of the prespecified cited finding

Visual ΔP uses cited minus placebo gold-probability drop in percentage points. The fixed-input contrast averages the two within-source decoder differences. Both sources must select the same sign for the absent or present stratum. Mixed signs remain separate and contribute to All. The common-correct population is primary. Intervals use 10,000 diagnosis-stratified draws at seed 2027. Missing strata have no estimate. These post hoc slices do not select policies.

| Candidate | Reference | Population | Sign | N | Visual ΔP | Input source | Own diagonal |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| q9_cfbind_g015_v2 | q9_sonly_v1 | common_correct | All | 291 | 1.45 [-0.70, 3.61] | -13.96 [-17.21, -10.75] | -12.51 [-16.51, -8.57] |
| q9_cfbind_g015_v2 | q9_sonly_v1 | common_correct | Absent injection | 10 | -10.58 [-28.88, 5.74] | -2.01 [-4.51, -0.75] | -12.59 [-29.63, 1.23] |
| q9_cfbind_g015_v2 | q9_sonly_v1 | common_correct | Present erasure | 86 | 5.78 [1.21, 10.10] | -7.64 [-12.58, -2.71] | -1.86 [-9.04, 5.11] |
| q9_cfbind_g015_v2 | q9_sonly_v1 | common_correct | Mixed | 195 | 0.15 [-2.18, 2.40] | -17.36 [-21.65, -13.39] | -17.20 [-22.31, -12.50] |
| q9_cfbind_g015_v2 | q9_sonly_v1 | all_eligible | All | 395 | 1.00 [-0.76, 2.76] | -8.58 [-11.40, -5.90] | -7.57 [-10.99, -4.25] |
| q9_cfbind_g015_v2 | q9_sonly_v1 | all_eligible | Absent injection | 19 | -2.08 [-14.47, 8.73] | -4.24 [-9.61, -0.26] | -6.32 [-19.72, 5.50] |
| q9_cfbind_g015_v2 | q9_sonly_v1 | all_eligible | Present erasure | 115 | 4.18 [0.81, 7.58] | -4.68 [-9.50, 0.03] | -0.50 [-6.77, 5.79] |
| q9_cfbind_g015_v2 | q9_sonly_v1 | all_eligible | Mixed | 261 | -0.17 [-2.12, 1.76] | -10.61 [-14.10, -7.22] | -10.79 [-14.78, -6.90] |
| q9_cfbind_g015_v2 | q9_sonly_v1 | concordant | All | 9 | 6.34 [-10.42, 23.82] | -2.63 [-5.41, 0.00] | 3.71 [-11.67, 21.62] |
| q9_cfbind_g015_v2 | q9_sonly_v1 | concordant | Absent injection | 7 | -3.30 [-14.46, 11.57] | -1.80 [-5.37, 0.00] | -5.09 [-14.47, 6.20] |
| q9_cfbind_g015_v2 | q9_sonly_v1 | concordant | Present erasure | 2 | 40.10 [11.21, 68.98] | -5.57 [-11.14, 0.00] | 34.53 [0.08, 68.98] |
| q9_cfbind_g015_v2 | q9_sonly_v1 | concordant | Mixed | 0 | — | — | — |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 | common_correct | All | 287 | 1.41 [-1.18, 3.97] | -3.69 [-6.16, -1.29] | -2.28 [-5.87, 1.26] |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 | common_correct | Absent injection | 160 | 0.23 [-3.53, 3.84] | -6.84 [-9.89, -4.00] | -6.61 [-11.37, -2.06] |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 | common_correct | Present erasure | 83 | 4.31 [0.06, 8.52] | 3.79 [1.69, 6.07] | 8.10 [2.97, 13.26] |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 | common_correct | Mixed | 44 | 0.25 [-5.12, 5.59] | -6.38 [-16.14, 3.58] | -6.13 [-17.61, 4.97] |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 | all_eligible | All | 395 | 0.80 [-1.26, 2.83] | -2.48 [-4.43, -0.63] | -1.68 [-4.49, 1.12] |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 | all_eligible | Absent injection | 217 | -0.81 [-3.77, 2.04] | -4.48 [-6.94, -2.17] | -5.29 [-9.22, -1.65] |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 | all_eligible | Present erasure | 115 | 2.98 [-0.38, 6.22] | 2.00 [-0.10, 3.99] | 4.98 [0.75, 9.14] |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 | all_eligible | Mixed | 63 | 2.40 [-2.14, 6.95] | -3.79 [-11.25, 3.66] | -1.39 [-9.90, 7.03] |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 | concordant | All | 141 | 0.22 [-3.25, 3.49] | -6.36 [-9.74, -3.35] | -6.14 [-10.80, -1.88] |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 | concordant | Absent injection | 117 | -1.01 [-4.92, 2.79] | -8.35 [-12.33, -4.75] | -9.37 [-14.77, -4.28] |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 | concordant | Present erasure | 24 | 6.23 [1.59, 12.63] | 3.38 [1.08, 6.08] | 9.61 [3.47, 16.99] |
| q9_cfbind_g015_v2 | q9_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 | common_correct | All | 261 | -1.84 [-4.19, 0.49] | -3.43 [-4.89, -2.04] | -5.27 [-7.76, -2.79] |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 | common_correct | Absent injection | 235 | -2.12 [-4.75, 0.45] | -3.89 [-5.51, -2.35] | -6.01 [-8.81, -3.29] |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 | common_correct | Present erasure | 8 | -0.05 [-0.20, 0.06] | -0.12 [-0.36, 0.00] | -0.17 [-0.39, -0.00] |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 | common_correct | Mixed | 18 | 1.05 [-0.02, 2.88] | 1.08 [-0.71, 4.18] | 2.13 [-0.15, 6.52] |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 | all_eligible | All | 395 | -0.61 [-2.51, 1.26] | -3.41 [-4.71, -2.22] | -4.02 [-6.09, -1.98] |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 | all_eligible | Absent injection | 347 | -1.01 [-3.09, 1.13] | -3.83 [-5.17, -2.52] | -4.84 [-7.17, -2.53] |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 | all_eligible | Present erasure | 10 | 2.24 [2.11, 2.32] | 2.90 [2.71, 3.00] | 5.14 [4.96, 5.27] |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 | all_eligible | Mixed | 38 | 2.30 [0.55, 4.24] | -1.23 [-3.75, 1.38] | 1.07 [-0.52, 3.54] |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 | concordant | All | 172 | -1.74 [-4.91, 1.33] | -3.92 [-5.90, -2.09] | -5.66 [-9.06, -2.35] |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 | concordant | Absent injection | 169 | -1.85 [-5.00, 1.40] | -4.14 [-6.17, -2.30] | -5.99 [-9.36, -2.60] |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 | concordant | Present erasure | 2 | -0.28 [-0.53, -0.03] | -0.01 [-0.02, 0.00] | -0.30 [-0.53, -0.06] |
| mg4_cfbind_g015_v2 | mg4_sonly_v1 | concordant | Mixed | 1 | 14.14 | 25.07 | 39.21 |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 | common_correct | All | 257 | 0.48 [-1.54, 2.49] | 2.55 [0.81, 4.37] | 3.02 [0.82, 5.27] |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 | common_correct | Absent injection | 213 | 0.96 [-1.38, 3.23] | 2.99 [0.98, 5.08] | 3.95 [1.41, 6.60] |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 | common_correct | Present erasure | 7 | -0.11 [-0.46, 0.13] | 0.13 [-0.09, 0.47] | 0.02 [0.00, 0.05] |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 | common_correct | Mixed | 37 | -2.18 [-4.21, -0.09] | 0.42 [-1.12, 2.20] | -1.76 [-4.46, 1.46] |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 | all_eligible | All | 395 | 0.84 [-0.87, 2.58] | 1.30 [-0.04, 2.61] | 2.14 [0.19, 4.11] |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 | all_eligible | Absent injection | 325 | 1.46 [-0.56, 3.45] | 1.68 [0.12, 3.27] | 3.14 [0.93, 5.35] |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 | all_eligible | Present erasure | 9 | -0.81 [-1.08, -0.63] | -0.50 [-0.67, -0.24] | -1.30 [-1.32, -1.28] |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 | all_eligible | Mixed | 61 | -2.19 [-4.29, -0.32] | -0.50 [-2.26, 1.14] | -2.70 [-6.08, 0.43] |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 | concordant | All | 131 | 1.47 [-1.35, 4.31] | 2.46 [-0.59, 5.59] | 3.93 [0.82, 7.22] |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 | concordant | Absent injection | 131 | 1.47 [-1.35, 4.31] | 2.46 [-0.59, 5.59] | 3.93 [0.82, 7.22] |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 | concordant | Present erasure | 0 | — | — | — |
| mg4_cfbind_g015_v2 | mg4_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| q9_sonly_ont_v2 | q9_sonly_v1 | common_correct | All | 291 | -0.82 [-1.89, 0.25] | -12.47 [-15.90, -9.07] | -13.28 [-16.92, -9.66] |
| q9_sonly_ont_v2 | q9_sonly_v1 | common_correct | Absent injection | 11 | 0.19 [-6.93, 8.35] | 4.29 [-6.81, 17.07] | 4.48 [-5.44, 15.89] |
| q9_sonly_ont_v2 | q9_sonly_v1 | common_correct | Present erasure | 78 | -2.41 [-4.54, -0.33] | -11.09 [-15.68, -6.61] | -13.49 [-18.86, -8.11] |
| q9_sonly_ont_v2 | q9_sonly_v1 | common_correct | Mixed | 202 | -0.26 [-1.44, 0.91] | -13.91 [-18.45, -9.63] | -14.17 [-18.84, -9.68] |
| q9_sonly_ont_v2 | q9_sonly_v1 | all_eligible | All | 395 | -0.37 [-1.31, 0.55] | -7.12 [-10.09, -4.14] | -7.49 [-10.65, -4.40] |
| q9_sonly_ont_v2 | q9_sonly_v1 | all_eligible | Absent injection | 19 | -0.61 [-4.86, 4.16] | -1.19 [-8.36, 6.78] | -1.80 [-8.18, 5.36] |
| q9_sonly_ont_v2 | q9_sonly_v1 | all_eligible | Present erasure | 108 | -1.24 [-3.13, 0.63] | -6.90 [-11.45, -2.42] | -8.14 [-13.19, -3.14] |
| q9_sonly_ont_v2 | q9_sonly_v1 | all_eligible | Mixed | 268 | -0.00 [-1.06, 1.02] | -7.63 [-11.54, -3.87] | -7.64 [-11.68, -3.70] |
| q9_sonly_ont_v2 | q9_sonly_v1 | concordant | All | 8 | -0.98 [-8.90, 7.04] | 9.93 [-1.03, 22.71] | 8.95 [-3.56, 21.79] |
| q9_sonly_ont_v2 | q9_sonly_v1 | concordant | Absent injection | 6 | -1.61 [-12.03, 9.13] | 13.24 [-1.38, 30.28] | 11.63 [-5.22, 29.52] |
| q9_sonly_ont_v2 | q9_sonly_v1 | concordant | Present erasure | 2 | 0.92 [0.09, 1.75] | 0.00 [0.00, 0.00] | 0.92 [0.09, 1.75] |
| q9_sonly_ont_v2 | q9_sonly_v1 | concordant | Mixed | 0 | — | — | — |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 | common_correct | All | 284 | -1.28 [-2.20, -0.38] | -1.55 [-3.76, 0.62] | -2.82 [-5.07, -0.56] |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 | common_correct | Absent injection | 159 | -1.56 [-2.50, -0.64] | -0.87 [-2.74, 0.73] | -2.43 [-4.37, -0.73] |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 | common_correct | Present erasure | 73 | -0.73 [-2.77, 1.29] | -0.22 [-1.86, 1.13] | -0.95 [-3.29, 1.35] |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 | common_correct | Mixed | 52 | -1.20 [-3.97, 1.59] | -5.48 [-15.20, 4.79] | -6.68 [-16.04, 3.89] |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 | all_eligible | All | 395 | -0.77 [-1.69, 0.14] | -0.83 [-2.70, 1.04] | -1.60 [-3.64, 0.45] |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 | all_eligible | Absent injection | 214 | -0.74 [-1.85, 0.40] | -1.03 [-2.57, 0.34] | -1.76 [-3.58, -0.01] |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 | all_eligible | Present erasure | 105 | -0.90 [-2.88, 1.06] | -1.11 [-2.77, 0.38] | -2.02 [-4.39, 0.20] |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 | all_eligible | Mixed | 76 | -0.68 [-3.01, 1.61] | 0.13 [-7.64, 8.23] | -0.55 [-8.38, 7.68] |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 | concordant | All | 139 | -1.90 [-2.96, -0.94] | -0.37 [-2.33, 1.29] | -2.27 [-4.21, -0.65] |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 | concordant | Absent injection | 117 | -1.81 [-2.90, -0.81] | -0.65 [-2.96, 1.26] | -2.46 [-4.66, -0.67] |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 | concordant | Present erasure | 21 | -1.71 [-2.02, -1.48] | -0.04 [-0.23, 0.09] | -1.76 [-2.06, -1.54] |
| q9_sonly_ont_v2 | q9_outcome_acl_v2 | concordant | Mixed | 1 | -15.78 | 24.69 | 8.90 |
| mg4_sonly_ont_v2 | mg4_sonly_v1 | common_correct | All | 272 | 0.07 [-1.14, 1.24] | -5.48 [-8.14, -2.92] | -5.41 [-8.28, -2.61] |
| mg4_sonly_ont_v2 | mg4_sonly_v1 | common_correct | Absent injection | 245 | 0.09 [-1.22, 1.37] | -6.38 [-9.25, -3.62] | -6.29 [-9.46, -3.27] |
| mg4_sonly_ont_v2 | mg4_sonly_v1 | common_correct | Present erasure | 4 | -0.17 [-0.49, 0.00] | 0.03 [-0.02, 0.11] | -0.14 [-0.38, 0.00] |
| mg4_sonly_ont_v2 | mg4_sonly_v1 | common_correct | Mixed | 23 | -0.07 [-2.94, 2.28] | 3.10 [-1.93, 10.23] | 3.04 [-0.91, 8.61] |
| mg4_sonly_ont_v2 | mg4_sonly_v1 | all_eligible | All | 395 | 0.10 [-0.99, 1.19] | -6.03 [-8.30, -3.86] | -5.93 [-8.36, -3.56] |
| mg4_sonly_ont_v2 | mg4_sonly_v1 | all_eligible | Absent injection | 348 | -0.06 [-1.19, 1.06] | -6.72 [-9.23, -4.38] | -6.78 [-9.47, -4.24] |
| mg4_sonly_ont_v2 | mg4_sonly_v1 | all_eligible | Present erasure | 6 | -0.12 [-0.33, -0.00] | 0.02 [-0.01, 0.07] | -0.10 [-0.26, -0.00] |
| mg4_sonly_ont_v2 | mg4_sonly_v1 | all_eligible | Mixed | 41 | 1.50 [-2.61, 6.14] | -1.04 [-6.93, 4.59] | 0.47 [-4.53, 5.37] |
| mg4_sonly_ont_v2 | mg4_sonly_v1 | concordant | All | 182 | 0.22 [-1.37, 1.79] | -6.39 [-9.81, -3.15] | -6.17 [-10.00, -2.53] |
| mg4_sonly_ont_v2 | mg4_sonly_v1 | concordant | Absent injection | 179 | 0.15 [-1.48, 1.74] | -6.63 [-10.11, -3.42] | -6.49 [-10.43, -2.84] |
| mg4_sonly_ont_v2 | mg4_sonly_v1 | concordant | Present erasure | 1 | -0.03 | -0.03 | -0.06 |
| mg4_sonly_ont_v2 | mg4_sonly_v1 | concordant | Mixed | 2 | 6.96 [6.96, 6.96] | 12.29 [12.29, 12.29] | 19.25 [19.25, 19.25] |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 | common_correct | All | 265 | -1.92 [-3.89, 0.02] | 4.65 [1.82, 7.56] | 2.73 [-0.70, 6.26] |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 | common_correct | Absent injection | 222 | -1.83 [-4.11, 0.48] | 5.62 [2.27, 9.08] | 3.79 [-0.31, 7.96] |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 | common_correct | Present erasure | 4 | -0.27 [-0.84, 0.02] | 0.31 [0.00, 0.88] | 0.04 [0.00, 0.07] |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 | common_correct | Mixed | 39 | -2.60 [-5.37, -0.21] | -0.40 [-2.41, 2.03] | -3.00 [-5.60, 0.03] |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 | all_eligible | All | 395 | -1.30 [-3.01, 0.41] | 1.53 [-0.77, 3.83] | 0.23 [-2.71, 3.19] |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 | all_eligible | Absent injection | 325 | -1.14 [-3.18, 0.90] | 2.02 [-0.67, 4.67] | 0.88 [-2.62, 4.35] |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 | all_eligible | Present erasure | 4 | -0.27 [-0.84, 0.02] | 0.31 [0.00, 0.88] | 0.04 [0.00, 0.07] |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 | all_eligible | Mixed | 66 | -2.16 [-4.19, -0.33] | -0.81 [-3.47, 1.86] | -2.97 [-6.66, 0.49] |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 | concordant | All | 137 | -2.88 [-5.98, 0.06] | 4.84 [0.44, 9.31] | 1.96 [-3.65, 7.69] |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 | concordant | Absent injection | 137 | -2.88 [-5.98, 0.06] | 4.84 [0.44, 9.31] | 1.96 [-3.65, 7.69] |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 | concordant | Present erasure | 0 | — | — | — |
| mg4_sonly_ont_v2 | mg4_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |

Text inversion reverses all closed claims. The strata use the original sign of the first unambiguous cited finding. They describe the trace and cannot isolate an individual text edit. No unambiguous finding means Unassigned.

| Policy | Population | Original sign | N | CoT Flip Rate (%) |
| --- | --- | --- | ---: | ---: |
| mg4_cfbind_g015_v2 | all_text | All | 395 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g015_v2 | all_text | Absent | 383 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g015_v2 | all_text | Present | 12 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g015_v2 | all_text | Unassigned | 0 | — |
| mg4_cfbind_g015_v2 | correct_text | All | 271 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g015_v2 | correct_text | Absent | 261 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g015_v2 | correct_text | Present | 10 | 0.00 [0.00, 0.00] |
| mg4_cfbind_g015_v2 | correct_text | Unassigned | 0 | — |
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
| q9_cfbind_g015_v2 | all_text | All | 395 | 16.20 [12.66, 19.75] |
| q9_cfbind_g015_v2 | all_text | Absent | 279 | 17.56 [13.62, 21.86] |
| q9_cfbind_g015_v2 | all_text | Present | 116 | 12.93 [7.76, 18.97] |
| q9_cfbind_g015_v2 | all_text | Unassigned | 0 | — |
| q9_cfbind_g015_v2 | correct_text | All | 298 | 11.41 [8.05, 15.10] |
| q9_cfbind_g015_v2 | correct_text | Absent | 209 | 11.48 [7.66, 15.79] |
| q9_cfbind_g015_v2 | correct_text | Present | 89 | 11.24 [5.62, 17.98] |
| q9_cfbind_g015_v2 | correct_text | Unassigned | 0 | — |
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
