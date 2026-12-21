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
