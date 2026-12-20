# TASK-015 · Lock all four 600-step launches and verify training isolation

## Lock all four 600-step launches and verify training isolation · 2026-12-19T23:28:57Z

The paired configurations reproduce the same 19,200 ordered training prompts and initial adapters. Each uses 32 prompts per update with eight sampled responses per prompt, 600 updates and seed 2027. The held-out reader results have no role in these settings. The earlier calibration commitment is unchanged. The support-only control never loads an editor. Both new modes share one implementation, with no validation-based checkpoint selection.

| Run | Score | γ | Cited versus placebo | SFT SHA-256 | Recipe SHA-256 |
| --- | --- | ---: | ---: | ---: | ---: |
| q9_cvc_enh_v1 | support | 0.0 | True | 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f |
| mg4_cvc_enh_v1 | support | 0.0 | True | 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d |
| q9_sonly_v1 | support | 0.0 | False | 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | a2b43d6436d739628117046cc316dea12ab26a9a80acc3391fbba71c11fa316c |
| mg4_sonly_v1 | support | 0.0 | False | 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | f4b3761f7314a1a77ed6c720bd26c4c389b47552f113e3163adc0e87fa411747 |

### Verification

Use the projected training cache only for exact case and concept matches. Other claims use the same frozen SFT online. The policy replays the worker results after one update. Each checkpoint includes the pending asynchronous queue when more updates remain. A separate CPU audit reconstructs calibrated, duplicate and weighted scores, selection and placebo draws, contrasts and terminal gating from the recorded values. It also compares all four master partitions to the saved adapter.

| Training configuration | Reader tests | Full tests | Full log SHA-256 |
| --- | ---: | ---: | ---: |
| derm7pt_acl_v1 | 1514 | 1540 | 9517d0435862101457db54e451442d2a95238697ea8e6178a3255aa6998084e5 |
| derm7pt_v1 | 1513 | 1539 | 7826091fa16e515cce8998fa87732d81222db3648a91380bab7c0fe0132b8d40 |
| train_filtered_v1 | 1513 | 1539 | c927db1488d2153330bafd38bd846130074e777a3cafa623904debba9e3ef5da |
| original | 1513 | 1539 | 3ff1f869ae82d253ba0ce86620d149c356c1f016cc4a1ca18d62f166f5b2cb89 |

Reader release 87e6cfbf00bab2f2e92bb1bf64c6a8ab46a5c6e4. Policy release 1e2911a7d1812f3b196843067f83b79cdd6b3178. Launch plan fcda0c872ac822443babf9e0bf8dfcacca02f1b822dc8c45b38190cd1938d32c. Ordered draws 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Plan 4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be. Policy launch guard 188ff1ab0f890f4fc0de00cc07f402562c94243dc553b1ce34e5802a87e22d2c. Procedure differences were restricted to the editor-dependent components and their identifiers.

## Start q9_cvc_enh_v1 · 2026-12-19T23:29:19Z

The 70-hour guard registered q9_cvc_enh_v1 at 2026-12-19T23:29:17.197572+00:00 with registered training source 1e2911a7d1812f3b196843067f83b79cdd6b3178. The launch revision is 1e2911a7d1812f3b196843067f83b79cdd6b3178. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25 and flip coefficient 0.5 where enabled. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f.

## Register clinical estimates and the eight paired comparisons · 2026-12-19T23:30:30Z

Each new policy will be measured on the seven locked clinical panels. Each response is scored at its first answer. We report the raw and structured prompts and the separate structured closed-label retry. Structured first answers are primary on these retrospective panels. The prior [clinical protocol](TASK-013_clinical_protocol.md) defines cluster resampling, handling of invalid responses and stratification. Every signed difference below is left minus right, with a marginal 95% percentile interval from 10,000 paired draws at seed 2027. No contrast changes the deployed model or the final paper tables. The future transfer study has its own raw-first protocol.

| Left | Right |
| --- | --- |
| q9_cvc_enh_v1 | q9_outcome_acl_v2 |
| q9_cvc_enh_v1 | q9_steplabel_acl_v4 |
| q9_cvc_enh_v1 | q9_cvc_acl_v4 |
| mg4_cvc_enh_v1 | mg4_outcome_acl_v2 |
| mg4_cvc_enh_v1 | mg4_steplabel_acl_v4 |
| mg4_cvc_enh_v1 | mg4_cvc_acl_v4 |
| q9_cvc_enh_v1 | q9_sonly_v1 |
| mg4_cvc_enh_v1 | mg4_sonly_v1 |

### Locked historical endpoints

| Run | Base revision and adapter SHA-256 |
| --- | --- |
| mg4_cvc_acl_v4 | 290cda5eeccbee130f987c4ad74a59ae6f196408+25b624cc2f29b9fc57da8cdf0e6150b2f877fa4164d4f28bebd520c319be43ad |
| mg4_outcome_acl_v2 | 290cda5eeccbee130f987c4ad74a59ae6f196408+567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 |
| mg4_steplabel_acl_v4 | 290cda5eeccbee130f987c4ad74a59ae6f196408+f3eef2831968991eafa6fe6312cbb1b3a11c8d14ea8f9d9707970b490d105d4a |
| q9_cvc_acl_v4 | c202236235762e1c871ad0ccb60c8ee5ba337b9a+e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77 |
| q9_outcome_acl_v2 | c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e |
| q9_steplabel_acl_v4 | c202236235762e1c871ad0ccb60c8ee5ba337b9a+c04272f65857d128f47927f0d4cf9e185ca853801accdaf672cc8212ef99e4d0 |

Clinical release c2812b64b2fefa7af0d0d5c76b574e8c8de6a656. Regression checks passed 1,546 times for the ACL cohort. Evaluator a1fc0befc6264ca6b8d7f42dff12f8afaf9dc88c44dd04c9c6614482c74dcb5a. Primary scoring 778a95a5202dc034db419985c0a60dfd340940306633765b0241a2556df1955f. Paired inference f9d540cec487ddb0acd33761d681ad2e0ffba03e05d1e70ccaad15e05bb7640c.

## q9_cvc_enh_v1 step=3 elapsed=0.068h · 2026-12-19T23:34:00Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 80.99%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,460 tokens. Mean update time was 13.04 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 042daa82ee3e97e459d9692d382d821d7a48ec9c5f2b78dd0385474f9b2277c5. Snapshot 456c0c8e266a077339e1723365d66d9b625021d5c61021032f316c53f79bc61c across 17 files. Audit 28af422123306182ba84674cf523c2a44841859f651755a987a2adc4927936cc. Signed rank receipts 68522492348349046618728cde69ceb57d071536e921d101b32f640df462b68f.

The independent receipt calculation verified 1,272 directed observations, 0 duplicate penalties, 41 attenuated responses and 322 cited and placebo comparisons. Positive contrast bonuses occurred on 291 responses. Training accessed no validation loader.

## q9_cvc_enh_v1 step=184 elapsed=0.542h · 2026-12-20T00:02:25Z

Verified 184 optimizer updates and 47,104 sampled responses. Mean training accuracy was 81.06%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,798,998 tokens. Mean update time was 9.49 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 924f7d6deb95f04fb4403d4d3385e2087246585ce98994b4352972d27d649c87. Adapter 03fd0c4b084282545aa237e4959b30e23e03b1cf3f818671eb727ebedff12d63. Snapshot e607c23a371b2b5d06cb1be9e5f7d323dadc249d1854e7becdf01c64c2bda9df across 17 files. Audit deca9b78d0461effbef1bfc76fde91f2e5e040c49c1891cb46875ebeaaeb430d. Signed rank receipts 29ba49d3b632c0e37132fcace9087ed9fe627437ed3c4cecb57026f80427b81c.

The independent receipt calculation verified 75,056 directed observations, 12 duplicate penalties, 2,201 attenuated responses and 21,145 cited and placebo comparisons. Positive contrast bonuses occurred on 19,002 responses. Training accessed no validation loader.

## q9_cvc_enh_v1 step=200 elapsed=0.582h · 2026-12-20T00:04:53Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 81.32%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,043,953 tokens. Mean update time was 9.45 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 687b28e8eaea678dcf290b57844baaa82d3c546894150e013b4c2d7f1bdd4345. Snapshot a7676b588d02adc228f953dc99330866a8850ab6b2445695a7f785ab418d05ab across 17 files. Audit 91a0e3afeb1cf49abc29689081d85528d6d40ed16c994c37d9135ee007d05f92. Signed rank receipts 41753264fba372a20fb2fb26d3cbbe2f5c409af49823f20fd438fae39a83d07a.

The independent receipt calculation verified 81,604 directed observations, 14 duplicate penalties, 2,365 attenuated responses and 23,102 cited and placebo comparisons. Positive contrast bonuses occurred on 20,746 responses. Training accessed no validation loader.

## q9_cvc_enh_v1 step=391 elapsed=1.056h · 2026-12-20T00:33:16Z

Verified 391 optimizer updates and 100,096 sampled responses. Mean training accuracy was 82.21%, with 6 invalid traces and 0 at the token limit. The ranks generated 5,994,047 tokens. Mean update time was 9.18 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order cd43051f453df4b966548d2b01a37d3ada62ec366ddf1dc65ff603ad820e1100. Adapter 17e6d358df02abbb5f4c4432d9203422c4d04275353ddcc48be6333a5de81a78. Snapshot 694036138cf118e10e8d01f98a0467cce6b3792a5d1fd591e15f4e094de48234 across 17 files. Audit 9eac67c48d1566fd6553a87a8faedb27347487b34faf4703558efeab1d57f30a. Signed rank receipts 43aacab9412ef058661ed1aff253f0e941d7ba98981033f546119bf2a85fc11e.

The independent receipt calculation verified 161,263 directed observations, 27 duplicate penalties, 3,907 attenuated responses and 45,911 cited and placebo comparisons. Positive contrast bonuses occurred on 41,233 responses. Training accessed no validation loader.

## q9_cvc_enh_v1 step=400 elapsed=1.078h · 2026-12-20T00:34:36Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 82.23%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,131,923 tokens. Mean update time was 9.17 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter bdf52ca6a111809eff517abe7d21eeca5786364fa39cbe1a769d26b6994ec698. Snapshot dcb8faf164335bf323dc3e6d880da342d2bff1c5fa0f05afc52a7e74ca9eed7a across 17 files. Audit 2160b6313f8de99a0e3740bb79b1b9034980ed03906628326bb6a6f4e3bedcad. Signed rank receipts dba583358f8dbf53413e1f82f6c7716c5fceff7a85e7a510b536851a3a673aea.

The independent receipt calculation verified 164,977 directed observations, 29 duplicate penalties, 3,994 attenuated responses and 46,981 cited and placebo comparisons. Positive contrast bonuses occurred on 42,222 responses. Training accessed no validation loader.

## q9_cvc_enh_v1 step=592 elapsed=1.552h · 2026-12-20T01:03:06Z

Verified 592 optimizer updates and 151,552 sampled responses. Mean training accuracy was 82.80%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,069,187 tokens. Mean update time was 9.08 seconds. Highest policy allocation was 42.61 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order dfa64ef66127e588b7d3487981f636731bf4001ac5cb588168be796d80dea3b4. Adapter 1de79cee0d0baebf4b6b43a87d97e4851c649ff512b91b7f0c42518cf532f12a. Snapshot fdb6fda6b3412edaf675e0dcc1d88f5f2967628700865067b85f3e0bbb8e2abf across 17 files. Audit 6340ca5499b2c4f1f436671696d4294976803d032a6c3be663ed5b013149066e. Signed rank receipts 7526d805f313b6f5266233e6677beaf719bf36680482bb89734c6fe18e809031.

The independent receipt calculation verified 243,802 directed observations, 45 duplicate penalties, 5,601 attenuated responses and 70,076 cited and placebo comparisons. Positive contrast bonuses occurred on 63,145 responses. Training accessed no validation loader.

## q9_cvc_enh_v1 step=600 elapsed=1.570h · 2026-12-20T01:04:13Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 82.86%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,190,385 tokens. Mean update time was 9.07 seconds. Highest policy allocation was 42.61 GiB. Status COMPLETED.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 1cbb4b4130c3e10566296ce32f4680f57c5362fc77237a61cce91582dc22e396. Snapshot 3537e1223506a8d36213fa0bc275632a2a8b71d065d95dc479615523415a974c across 13 files. Audit 368baa1a1eee0c8adc4996a2add98261904d8fa10819a826782305be33c4fa67. Signed rank receipts 921d7ad23686ebe1a9dafb52204a5a7dd2e4b4f38f7c880dd5b6465caf0e8bd3.

The independent receipt calculation verified 247,023 directed observations, 45 duplicate penalties, 5,657 attenuated responses and 71,070 cited and placebo comparisons. Positive contrast bonuses occurred on 64,031 responses. Training accessed no validation loader.

## Start q9_cvc_enh_v1 clinical evaluation · 2026-12-20T01:04:32Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_cvc_enh_v1. Adapter SHA-256 is 1cbb4b4130c3e10566296ce32f4680f57c5362fc77237a61cce91582dc22e396.

## Start mg4_cvc_enh_v1 · 2026-12-20T01:17:42Z

The 70-hour guard registered mg4_cvc_enh_v1 at 2026-12-20T01:17:38.750043+00:00 with registered training source 1e2911a7d1812f3b196843067f83b79cdd6b3178. The launch revision is c2812b64b2fefa7af0d0d5c76b574e8c8de6a656. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25 and flip coefficient 0.5 where enabled. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d.

## Verify first answers for q9_cvc_enh_v1 · 2026-12-20T01:17:56Z

Qwen3.5-9B with CausalDDx-Enhanced produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,146 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 292 | 22.03 | 10.26 | 16.01 | 13.86 | — | — |
| Derm7pt | structured | 395 | 0 | 74.43 | 55.56 | 54.97 | 61.39 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 74.43 | 55.56 | 54.97 | 61.39 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 82.35 | — | 50.89 | — | 93.51 | 58.57 |
| Derm7pt checklist | structured | 2765 | 0 | 82.28 | — | 49.02 | — | 94.19 | 57.32 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 82.28 | — | 49.02 | — | 94.19 | 57.32 |
| SkinCon | raw | 31008 | 0 | 94.01 | — | 34.64 | — | 94.86 | 63.84 |
| SkinCon | structured | 31008 | 0 | 94.23 | — | 34.61 | — | 95.16 | 64.45 |
| SkinCon | structured-closed-retry | 31008 | 0 | 94.23 | — | 34.61 | — | 95.16 | 64.45 |
| IU-Xray | raw | 607 | 0 | 98.02 | — | 57.76 | — | 99.64 | 87.23 |
| IU-Xray | structured | 607 | 0 | 97.86 | — | 57.26 | — | 99.64 | 86.02 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.86 | — | 57.26 | — | 99.64 | 86.02 |
| MedThinkVQA | raw | 720 | 675 | 2.64 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 43.61 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 43.61 | — | — | — | — | — |
| DDI | raw | 656 | 44 | 55.95 | 59.42 | 55.86 | 66.67 | — | — |
| DDI V–VI | raw | 207 | 28 | 49.76 | 49.84 | 49.37 | 50.00 | — | — |
| DDI | structured | 656 | 0 | 62.20 | 64.59 | 59.47 | 69.59 | — | — |
| DDI V–VI | structured | 207 | 0 | 59.42 | 57.59 | 54.01 | 54.17 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 62.20 | 64.59 | 59.47 | 69.59 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 59.42 | 57.59 | 54.01 | 54.17 | — | — |
| Fitzpatrick17k | raw | 3000 | 135 | 75.20 | 75.20 | 76.73 | 67.13 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 78.57 | 78.57 | 78.45 | 71.20 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 78.57 | 78.57 | 78.45 | 71.20 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter 1cbb4b4130c3e10566296ce32f4680f57c5362fc77237a61cce91582dc22e396. Prediction set eccaa81524f01e98bae4e657698c5f46d92ddf1371e30a155a874f05b015daa2. Clinical replay 8f4327f07ff10add796ee1086fd5162b769abced3200437a12c44e25eca60ada.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 1775838ce07114e7df13f85b47e497eeb477d50cf1aad58648343c9bb0f71e88 | 8bc1e5aa4cc1225f6060e3dcb1339dc90ae3d269a570cf370a857216680570de | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 603d6ef6ed39ea49ecf80da61d8c3f3f200f9348b14fce2f02da9171d7cb9807 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 4ad1628b405440dbfda1e767e000dfe4091e3c519d528f015fc4f6b85b39a621 | 3d2e8aa0f37b9cb9f4857b7a3458a31c7abe1fc0b281290b84a44448d0f838c4 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | e7c66ed29a62a9ce01c60d1e20ebef63175e9fa56b787fba3c6df75b8f41631b | e6919cfaae4e37e9ced945e7f299fad55d6af690fed573c760a107081fcd8c2a | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | 7e46185dc8e85e9737c43b2d4054ed59021696d5a1c1845466afa61b617e4adb | 8cc3dbc9f1cd1e8d6ad831a7ea4ad9d079a366ba896c1e07f5b9638b4b5f46f9 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 84cd2cae6a5b35b64eabd9275564331c4b2be85d7e3f095009245f7afbb80ce7 | 55b28eeef6b1b70899e3abe780918c5bacb6d5a58863ced0566ffcdec852cac5 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 96fccb1ad100f0062653256a5a2ac2c8e2d6568e4cf296a121e49098ae9b1268 | d7ee108799c7309f90251658a0495206c9fe4b6b76435f0361f3ecd052b5876c | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |
