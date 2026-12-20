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

## Pair clinical outcomes for q9_cvc_enh_v1 · 2026-12-20T01:18:49Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 cd035b002f9054bf83be27b16f3a15508725699e36647c336c52dd28bc22665b.

### q9_cvc_enh_v1 minus q9_outcome_acl_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+1cbb4b4130c3e10566296ce32f4680f57c5362fc77237a61cce91582dc22e396. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 74.43 | 74.94 | -0.51 [-2.28, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 55.56 | 57.20 | -1.64 [-5.22, +1.49] |
| Derm7pt | Macro F1 | 395 | 395 | 54.97 | 55.76 | -0.79 [-3.64, +1.85] |
| Derm7pt | Sensitivity | 395 | 395 | 61.39 | 60.40 | +0.99 [-2.97, +4.95] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 57.32 | 61.98 | -4.66 [-7.20, -2.35] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.19 | 89.21 | +4.99 [+3.98, +6.03] |
| SkinCon | Positive F1 | 31008 | 644 | 64.45 | 62.85 | +1.61 [+1.08, +2.14] |
| SkinCon | Specificity | 31008 | 644 | 95.16 | 94.42 | +0.74 [+0.63, +0.86] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 67.07 | 65.59 | +1.47 [+0.93, +2.03] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.39 | 93.58 | +0.81 [+0.68, +0.94] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.94 | 28.28 | +1.67 [-0.53, +3.70] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.96 | 97.44 | +0.52 [+0.33, +0.73] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.61 | 43.33 | +0.28 [-0.83, +1.39] |
| DDI | Acc | 656 | 656 | 62.20 | 61.74 | +0.46 [-2.13, +3.05] |
| DDI | BAcc | 656 | 656 | 64.59 | 64.85 | -0.26 [-3.21, +2.64] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 71.35 | -1.75 [-7.01, +3.33] |
| DDI-V-VI | Acc | 207 | 207 | 59.42 | 59.42 | +0.00 [-4.35, +4.83] |
| DDI-V-VI | BAcc | 207 | 207 | 57.59 | 59.04 | -1.45 [-7.69, +4.82] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 58.33 | -4.17 [-15.79, +7.32] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.57 | 77.67 | +0.90 [-0.10, +1.87] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.57 | 77.67 | +0.90 [-0.10, +1.87] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.20 | 70.20 | +1.00 [-0.58, +2.58] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 22.03 | 21.27 | +0.76 [-1.77, +3.29] |
| Derm7pt | BAcc | 395 | 395 | 10.26 | 9.56 | +0.70 [-0.41, +1.86] |
| Derm7pt | Macro F1 | 395 | 395 | 16.01 | 14.98 | +1.03 [-0.38, +2.57] |
| Derm7pt | Sensitivity | 395 | 395 | 13.86 | 9.90 | +3.96 [+0.99, +7.92] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.57 | 61.95 | -3.38 [-5.78, -1.14] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.51 | 88.00 | +5.52 [+4.45, +6.62] |
| SkinCon | Positive F1 | 31008 | 644 | 63.84 | 62.00 | +1.84 [+1.32, +2.36] |
| SkinCon | Specificity | 31008 | 644 | 94.86 | 94.04 | +0.82 [+0.69, +0.94] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.65 | 64.91 | +1.74 [+1.19, +2.28] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.14 | 93.25 | +0.89 [+0.75, +1.03] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.67 | 28.04 | +1.63 [-0.01, +3.08] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.46 | 96.90 | +0.56 [+0.35, +0.78] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 87.23 | +0.00 [-3.68, +3.47] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 2.64 | 5.28 | -2.64 [-3.89, -1.53] |
| DDI | Acc | 656 | 656 | 55.95 | 58.54 | -2.59 [-4.88, -0.30] |
| DDI | BAcc | 656 | 656 | 59.42 | 62.49 | -3.08 [-5.72, -0.58] |
| DDI | Sensitivity | 656 | 656 | 66.67 | 70.76 | -4.09 [-8.70, +0.00] |
| DDI-V-VI | Acc | 207 | 207 | 49.76 | 54.59 | -4.83 [-9.66, +0.00] |
| DDI-V-VI | BAcc | 207 | 207 | 49.84 | 54.44 | -4.60 [-11.11, +1.71] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 54.17 | -4.17 [-15.91, +7.32] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.20 | 75.63 | -0.43 [-1.33, +0.47] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.20 | 75.63 | -0.43 [-1.33, +0.47] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.13 | 67.20 | -0.07 [-1.53, +1.40] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 74.43 | 74.94 | -0.51 [-2.28, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 55.56 | 57.20 | -1.64 [-5.22, +1.49] |
| Derm7pt | Macro F1 | 395 | 395 | 54.97 | 55.59 | -0.62 [-3.52, +1.99] |
| Derm7pt | Sensitivity | 395 | 395 | 61.39 | 60.40 | +0.99 [-2.97, +4.95] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 57.32 | 61.98 | -4.66 [-7.20, -2.35] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.19 | 89.21 | +4.99 [+3.98, +6.03] |
| SkinCon | Positive F1 | 31008 | 644 | 64.45 | 62.85 | +1.61 [+1.08, +2.14] |
| SkinCon | Specificity | 31008 | 644 | 95.16 | 94.42 | +0.74 [+0.63, +0.86] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 67.07 | 65.59 | +1.47 [+0.93, +2.03] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.39 | 93.58 | +0.81 [+0.68, +0.94] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.94 | 28.28 | +1.67 [-0.53, +3.70] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.96 | 97.44 | +0.52 [+0.33, +0.73] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.61 | 43.33 | +0.28 [-0.83, +1.39] |
| DDI | Acc | 656 | 656 | 62.20 | 61.74 | +0.46 [-2.13, +3.05] |
| DDI | BAcc | 656 | 656 | 64.59 | 64.85 | -0.26 [-3.21, +2.64] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 71.35 | -1.75 [-7.01, +3.33] |
| DDI-V-VI | Acc | 207 | 207 | 59.42 | 59.42 | +0.00 [-4.35, +4.83] |
| DDI-V-VI | BAcc | 207 | 207 | 57.59 | 59.04 | -1.45 [-7.69, +4.82] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 58.33 | -4.17 [-15.79, +7.32] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.57 | 77.67 | +0.90 [-0.10, +1.87] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.57 | 77.67 | +0.90 [-0.10, +1.87] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.20 | 70.20 | +1.00 [-0.58, +2.58] |

### q9_cvc_enh_v1 minus q9_steplabel_acl_v4

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+1cbb4b4130c3e10566296ce32f4680f57c5362fc77237a61cce91582dc22e396. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+c04272f65857d128f47927f0d4cf9e185ca853801accdaf672cc8212ef99e4d0.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 74.43 | 75.70 | -1.27 [-3.04, +0.51] |
| Derm7pt | BAcc | 395 | 395 | 55.56 | 58.75 | -3.20 [-7.34, +0.30] |
| Derm7pt | Macro F1 | 395 | 395 | 54.97 | 58.09 | -3.12 [-7.35, +0.32] |
| Derm7pt | Sensitivity | 395 | 395 | 61.39 | 63.37 | -1.98 [-4.95, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 57.32 | 60.21 | -2.89 [-5.85, -0.09] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.19 | 89.11 | +5.08 [+4.00, +6.23] |
| SkinCon | Positive F1 | 31008 | 644 | 64.45 | 63.17 | +1.28 [+0.73, +1.84] |
| SkinCon | Specificity | 31008 | 644 | 95.16 | 94.50 | +0.67 [+0.55, +0.78] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 67.07 | 65.83 | +1.23 [+0.68, +1.80] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.39 | 93.64 | +0.74 [+0.61, +0.88] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.94 | 28.95 | +1.00 [-1.46, +3.35] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.96 | 97.58 | +0.38 [+0.21, +0.57] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 87.23 | -1.21 [-4.25, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.61 | 43.33 | +0.28 [-0.83, +1.39] |
| DDI | Acc | 656 | 656 | 62.20 | 59.76 | +2.44 [-0.15, +5.03] |
| DDI | BAcc | 656 | 656 | 64.59 | 62.37 | +2.22 [-0.59, +5.05] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 67.84 | +1.75 [-2.93, +6.47] |
| DDI-V-VI | Acc | 207 | 207 | 59.42 | 55.07 | +4.35 [-0.48, +9.66] |
| DDI-V-VI | BAcc | 207 | 207 | 57.59 | 52.57 | +5.01 [-1.60, +11.80] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 47.92 | +6.25 [-6.00, +18.75] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.57 | 77.47 | +1.10 [+0.13, +2.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.57 | 77.47 | +1.10 [+0.13, +2.06] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.20 | 70.60 | +0.60 [-0.90, +2.10] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 22.03 | 31.39 | -9.37 [-12.91, -6.08] |
| Derm7pt | BAcc | 395 | 395 | 10.26 | 13.96 | -3.70 [-5.21, -2.27] |
| Derm7pt | Macro F1 | 395 | 395 | 16.01 | 19.67 | -3.66 [-5.45, -2.00] |
| Derm7pt | Sensitivity | 395 | 395 | 13.86 | 16.83 | -2.97 [-7.92, +0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.57 | 60.36 | -1.78 [-4.55, +0.83] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.51 | 88.48 | +5.03 [+3.86, +6.22] |
| SkinCon | Positive F1 | 31008 | 644 | 63.84 | 62.46 | +1.38 [+0.82, +1.93] |
| SkinCon | Specificity | 31008 | 644 | 94.86 | 94.17 | +0.69 [+0.57, +0.81] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.65 | 65.35 | +1.30 [+0.74, +1.87] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.14 | 93.37 | +0.76 [+0.62, +0.90] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.67 | 28.23 | +1.44 [-0.29, +3.09] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.46 | 97.04 | +0.41 [+0.22, +0.62] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 88.42 | -1.19 [-4.23, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 2.64 | 5.97 | -3.33 [-4.72, -2.08] |
| DDI | Acc | 656 | 656 | 55.95 | 56.40 | -0.46 [-2.59, +1.68] |
| DDI | BAcc | 656 | 656 | 59.42 | 60.67 | -1.26 [-3.71, +1.11] |
| DDI | Sensitivity | 656 | 656 | 66.67 | 69.59 | -2.92 [-7.18, +1.13] |
| DDI-V-VI | Acc | 207 | 207 | 49.76 | 51.69 | -1.93 [-6.76, +2.90] |
| DDI-V-VI | BAcc | 207 | 207 | 49.84 | 51.10 | -1.26 [-7.64, +5.12] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 50.00 | +0.00 [-11.63, +11.63] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.20 | 75.17 | +0.03 [-0.87, +0.87] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.20 | 75.17 | +0.03 [-0.86, +0.88] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.13 | 66.47 | +0.67 [-0.67, +2.03] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 74.43 | 75.70 | -1.27 [-3.04, +0.51] |
| Derm7pt | BAcc | 395 | 395 | 55.56 | 58.75 | -3.20 [-7.34, +0.30] |
| Derm7pt | Macro F1 | 395 | 395 | 54.97 | 58.09 | -3.12 [-7.35, +0.32] |
| Derm7pt | Sensitivity | 395 | 395 | 61.39 | 63.37 | -1.98 [-4.95, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 57.32 | 60.21 | -2.89 [-5.85, -0.09] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.19 | 89.11 | +5.08 [+4.00, +6.23] |
| SkinCon | Positive F1 | 31008 | 644 | 64.45 | 63.17 | +1.28 [+0.73, +1.84] |
| SkinCon | Specificity | 31008 | 644 | 95.16 | 94.50 | +0.67 [+0.55, +0.78] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 67.07 | 65.83 | +1.23 [+0.68, +1.80] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.39 | 93.64 | +0.74 [+0.61, +0.88] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.94 | 28.95 | +1.00 [-1.46, +3.35] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.96 | 97.58 | +0.38 [+0.21, +0.57] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 87.23 | -1.21 [-4.25, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.61 | 43.33 | +0.28 [-0.83, +1.39] |
| DDI | Acc | 656 | 656 | 62.20 | 59.76 | +2.44 [-0.15, +5.03] |
| DDI | BAcc | 656 | 656 | 64.59 | 62.37 | +2.22 [-0.59, +5.05] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 67.84 | +1.75 [-2.93, +6.47] |
| DDI-V-VI | Acc | 207 | 207 | 59.42 | 55.07 | +4.35 [-0.48, +9.66] |
| DDI-V-VI | BAcc | 207 | 207 | 57.59 | 52.57 | +5.01 [-1.60, +11.80] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 47.92 | +6.25 [-6.00, +18.75] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.57 | 77.47 | +1.10 [+0.13, +2.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.57 | 77.47 | +1.10 [+0.13, +2.06] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.20 | 70.60 | +0.60 [-0.90, +2.10] |

### q9_cvc_enh_v1 minus q9_cvc_acl_v4

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+1cbb4b4130c3e10566296ce32f4680f57c5362fc77237a61cce91582dc22e396. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 74.43 | 76.20 | -1.77 [-3.54, +0.00] |
| Derm7pt | BAcc | 395 | 395 | 55.56 | 60.73 | -5.17 [-8.95, -1.97] |
| Derm7pt | Macro F1 | 395 | 395 | 54.97 | 58.18 | -3.21 [-6.21, -0.69] |
| Derm7pt | Sensitivity | 395 | 395 | 61.39 | 62.38 | -0.99 [-2.97, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 57.32 | 57.75 | -0.43 [-1.66, +0.75] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.19 | 93.42 | +0.77 [+0.25, +1.32] |
| SkinCon | Positive F1 | 31008 | 644 | 64.45 | 62.85 | +1.60 [+1.08, +2.14] |
| SkinCon | Specificity | 31008 | 644 | 95.16 | 94.36 | +0.80 [+0.70, +0.91] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 67.07 | 65.56 | +1.51 [+0.98, +2.06] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.39 | 93.52 | +0.87 [+0.75, +1.00] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.94 | 29.01 | +0.94 [-1.57, +3.26] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.96 | 97.41 | +0.56 [+0.38, +0.76] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.61 | 45.14 | -1.53 [-2.92, -0.14] |
| DDI | Acc | 656 | 656 | 62.20 | 63.57 | -1.37 [-3.20, +0.46] |
| DDI | BAcc | 656 | 656 | 64.59 | 64.95 | -0.36 [-2.22, +1.60] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 67.84 | +1.75 [-1.19, +4.85] |
| DDI-V-VI | Acc | 207 | 207 | 59.42 | 62.32 | -2.90 [-6.76, +0.97] |
| DDI-V-VI | BAcc | 207 | 207 | 57.59 | 58.02 | -0.43 [-4.87, +4.29] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 50.00 | +4.17 [-3.77, +12.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.57 | 78.27 | +0.30 [-0.53, +1.13] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.57 | 78.27 | +0.30 [-0.53, +1.12] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.20 | 70.40 | +0.80 [-0.59, +2.14] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 22.03 | 4.05 | +17.97 [+14.43, +21.77] |
| Derm7pt | BAcc | 395 | 395 | 10.26 | 1.67 | +8.58 [+6.52, +10.90] |
| Derm7pt | Macro F1 | 395 | 395 | 16.01 | 3.14 | +12.86 [+9.60, +16.28] |
| Derm7pt | Sensitivity | 395 | 395 | 13.86 | 1.98 | +11.88 [+5.94, +18.81] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.57 | 58.47 | +0.10 [-1.07, +1.29] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.51 | 92.59 | +0.92 [+0.34, +1.55] |
| SkinCon | Positive F1 | 31008 | 644 | 63.84 | 62.51 | +1.33 [+0.80, +1.87] |
| SkinCon | Specificity | 31008 | 644 | 94.86 | 94.11 | +0.75 [+0.64, +0.86] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.65 | 65.33 | +1.32 [+0.79, +1.86] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.14 | 93.30 | +0.83 [+0.71, +0.96] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.67 | 29.31 | +0.35 [-1.63, +2.04] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.46 | 97.01 | +0.45 [+0.29, +0.62] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | +1.21 [+0.00, +4.29] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 2.64 | 2.08 | +0.56 [+0.14, +1.11] |
| DDI | Acc | 656 | 656 | 55.95 | 54.42 | +1.52 [-0.61, +3.66] |
| DDI | BAcc | 656 | 656 | 59.42 | 57.44 | +1.98 [-0.03, +4.09] |
| DDI | Sensitivity | 656 | 656 | 66.67 | 63.74 | +2.92 [+0.00, +6.00] |
| DDI-V-VI | Acc | 207 | 207 | 49.76 | 48.31 | +1.45 [-2.42, +5.80] |
| DDI-V-VI | BAcc | 207 | 207 | 49.84 | 46.72 | +3.12 [-0.74, +7.53] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 43.75 | +6.25 [+0.00, +14.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.20 | 71.17 | +4.03 [+3.03, +5.03] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.20 | 71.17 | +4.03 [+3.02, +5.04] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.13 | 61.80 | +5.33 [+3.89, +6.84] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 74.43 | 76.20 | -1.77 [-3.54, +0.00] |
| Derm7pt | BAcc | 395 | 395 | 55.56 | 60.73 | -5.17 [-8.95, -1.97] |
| Derm7pt | Macro F1 | 395 | 395 | 54.97 | 58.18 | -3.21 [-6.21, -0.69] |
| Derm7pt | Sensitivity | 395 | 395 | 61.39 | 62.38 | -0.99 [-2.97, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 57.32 | 57.75 | -0.43 [-1.66, +0.75] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.19 | 93.42 | +0.77 [+0.25, +1.32] |
| SkinCon | Positive F1 | 31008 | 644 | 64.45 | 62.85 | +1.60 [+1.08, +2.14] |
| SkinCon | Specificity | 31008 | 644 | 95.16 | 94.36 | +0.80 [+0.70, +0.91] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 67.07 | 65.56 | +1.51 [+0.98, +2.06] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.39 | 93.52 | +0.87 [+0.75, +1.00] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.94 | 29.01 | +0.94 [-1.57, +3.26] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.96 | 97.41 | +0.56 [+0.38, +0.76] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.61 | 45.14 | -1.53 [-2.92, -0.14] |
| DDI | Acc | 656 | 656 | 62.20 | 63.57 | -1.37 [-3.20, +0.46] |
| DDI | BAcc | 656 | 656 | 64.59 | 64.95 | -0.36 [-2.22, +1.60] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 67.84 | +1.75 [-1.19, +4.85] |
| DDI-V-VI | Acc | 207 | 207 | 59.42 | 62.32 | -2.90 [-6.76, +0.97] |
| DDI-V-VI | BAcc | 207 | 207 | 57.59 | 58.02 | -0.43 [-4.87, +4.29] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 50.00 | +4.17 [-3.77, +12.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.57 | 78.27 | +0.30 [-0.53, +1.13] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.57 | 78.27 | +0.30 [-0.53, +1.12] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.20 | 70.40 | +0.80 [-0.59, +2.14] |

## mg4_cvc_enh_v1 step=3 elapsed=0.063h · 2026-12-20T01:22:16Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.04%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,628 tokens. Mean update time was 12.17 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter f63108367ff56218a33ea0e726608ac41bd80fc79db249b2648cc5f5ddb0fc25. Snapshot d4d0cf530126a5a82e0d73da34e2b00faee0163e8ad4b545099ccb6bf816dde8 across 17 files. Audit 001de7c6f27412546d7e80bf86564f050a45402a8af8292efc9d74182828173b. Signed rank receipts 47c7ac2b27a6890cc0b79a9766010f1d72e4246282e9b6e11de4bdd24f53ab16.

The independent receipt calculation verified 1,294 directed observations, 2 duplicate penalties, 80 attenuated responses and 324 cited and placebo comparisons. Positive contrast bonuses occurred on 251 responses. Training accessed no validation loader.

## mg4_cvc_enh_v1 step=180 elapsed=0.537h · 2026-12-20T01:50:43Z

Verified 180 optimizer updates and 46,080 sampled responses. Mean training accuracy was 76.13%, with 4 invalid traces and 0 at the token limit. The ranks generated 2,834,339 tokens. Mean update time was 9.66 seconds. Highest policy allocation was 32.90 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 9e2dd387c2aa4092c69708172fc428dcd33f7adc85db74aef04322c2dbe00397. Adapter 76afd532a093c689e85d788ce34d22259b84af453e507d9078359a8bd7197d56. Snapshot a396439d45b22eaaea20af90c03cfe9eaa0a24ca41ff3f03c63b078a9c882237 across 17 files. Audit 53de402ee4e0875417b0b973fd970a825daa84a6bef064395e3f233e9b90f739. Signed rank receipts 43eb3f08e4433c900713de9fc662732a86dffcd456a56958c08cd1e41a5d51de.

The independent receipt calculation verified 78,340 directed observations, 44 duplicate penalties, 3,961 attenuated responses and 19,255 cited and placebo comparisons. Positive contrast bonuses occurred on 13,803 responses. Training accessed no validation loader.

## mg4_cvc_enh_v1 step=200 elapsed=0.592h · 2026-12-20T01:54:00Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.32%, with 4 invalid traces and 0 at the token limit. The ranks generated 3,153,952 tokens. Mean update time was 9.66 seconds. Highest policy allocation was 32.90 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter fdd1657ddc3239d6ceb9802124b850719ed4a01267803a4df0416c58a2dfda91. Snapshot c9f17c566d56c6945895356a38380d2630e109b68822941553e28170254cad5f across 17 files. Audit 3019222e02695f59030a5b628eedde7757561c01e9514fc15696fdf6de58cf8a. Signed rank receipts 0e29396244352e7ad97f122e0010fb2929f831a0233c69388af783baa5c3f6f7.

The independent receipt calculation verified 87,146 directed observations, 51 duplicate penalties, 4,297 attenuated responses and 21,495 cited and placebo comparisons. Positive contrast bonuses occurred on 15,252 responses. Training accessed no validation loader.

## mg4_cvc_enh_v1 step=376 elapsed=1.067h · 2026-12-20T02:22:32Z

Verified 376 optimizer updates and 96,256 sampled responses. Mean training accuracy was 77.32%, with 4 invalid traces and 0 at the token limit. The ranks generated 5,980,621 tokens. Mean update time was 9.68 seconds. Highest policy allocation was 32.90 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 5f3165655820c35a0fa256a0410125f3fd33d06a0b0d13359dce469f104028c3. Adapter 42edd1713fc483ca6b0f6cf4ac63e5c4283186cb876a1e754831914280ee9e7a. Snapshot 637d764a777d83625dc192f5f703e7a7676a9c98f90f02883d5bcb6e8380fcf2 across 17 files. Audit 32fd670b3932ab4f8ed493f213f390c370597286607a4d0ece2b2f891d460ab2. Signed rank receipts 400d9524f31316e8d75c49655287563245c64762b94aa5826a8696349b7caffd.

The independent receipt calculation verified 165,195 directed observations, 83 duplicate penalties, 6,724 attenuated responses and 41,099 cited and placebo comparisons. Positive contrast bonuses occurred on 26,578 responses. Training accessed no validation loader.

## mg4_cvc_enh_v1 step=400 elapsed=1.132h · 2026-12-20T02:26:28Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.47%, with 4 invalid traces and 0 at the token limit. The ranks generated 6,361,707 tokens. Mean update time was 9.68 seconds. Highest policy allocation was 32.90 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter ca9971dae8457f9ba3ed54ff1ea9e6ce2249201ed9bb77b17003d5a0c54dd181. Snapshot db9d52b5b34813da3d24a934b319b4fced8ff5dd20f0665566b71197a91afef4 across 17 files. Audit d923cc1bd4abe57ce7e47871318d276e835900891a1e9089196059bf91c03088. Signed rank receipts 2b918d647ae8271ac353d9bbe5f7f0e2e3499369b8edda80e14180192b4efe7c.

The independent receipt calculation verified 175,512 directed observations, 89 duplicate penalties, 7,024 attenuated responses and 43,791 cited and placebo comparisons. Positive contrast bonuses occurred on 27,985 responses. Training accessed no validation loader.

## mg4_cvc_enh_v1 step=582 elapsed=1.607h · 2026-12-20T02:55:00Z

Verified 582 optimizer updates and 148,992 sampled responses. Mean training accuracy was 78.24%, with 4 invalid traces and 0 at the token limit. The ranks generated 9,249,572 tokens. Mean update time was 9.58 seconds. Highest policy allocation was 32.91 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 648a2be7250644b0dc9cbbc1a5d177f0742d86e5b002a2176b2dfb25d77da892. Adapter 8579e75055410f4de73af9e3dfc91d3a497c8ec7fe2ba17f59b0b83047c24f57. Snapshot 0a554db6e4880ff137e11c9781a10cf3ce34fa923575a8aba7a06fceb4570523 across 17 files. Audit 1b6f600a814afa1d1e04e6b4960250408ac2a574d7f02d42fe03e0af3706c0ad. Signed rank receipts 5d52cb61e39a88af54ab881bd6915ac80210d9d3bfdbb1a172be00ba5f80f2df.

The independent receipt calculation verified 252,842 directed observations, 128 duplicate penalties, 8,953 attenuated responses and 64,538 cited and placebo comparisons. Positive contrast bonuses occurred on 38,171 responses. Training accessed no validation loader.

## mg4_cvc_enh_v1 step=600 elapsed=1.656h · 2026-12-20T02:57:53Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.34%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,534,127 tokens. Mean update time was 9.58 seconds. Highest policy allocation was 32.91 GiB. Status COMPLETED.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter dfd8dd3589c02b27d877e1f4b65f67083d13b9e2b2429734398095bcb16b4cf2. Snapshot ca678c90f83167a311dfa5568c14ce8d40aeb794a22a29d7cf6e6cdcfb23157b across 13 files. Audit 2f9318ecfd5a3b5073ff6e83effdbc01a0943f503b9a66a5ba80e79773d7b1b3. Signed rank receipts dc37799fd59037cea82fa6cdda1228f764625779489777cef9f98a42f6b94368.

The independent receipt calculation verified 260,404 directed observations, 130 duplicate penalties, 9,120 attenuated responses and 66,613 cited and placebo comparisons. Positive contrast bonuses occurred on 39,160 responses. Training accessed no validation loader.

## Start mg4_cvc_enh_v1 clinical evaluation · 2026-12-20T02:58:13Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_mg4_cvc_enh_v1. Adapter SHA-256 is dfd8dd3589c02b27d877e1f4b65f67083d13b9e2b2429734398095bcb16b4cf2.

## Start q9_sonly_v1 · 2026-12-20T03:12:16Z

The 70-hour guard registered q9_sonly_v1 at 2026-12-20T03:12:14.619521+00:00 with registered training source 1e2911a7d1812f3b196843067f83b79cdd6b3178. The launch revision is c2812b64b2fefa7af0d0d5c76b574e8c8de6a656. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25 and flip coefficient 0.5 where enabled. Reader support. The paired intervention flag is False. The training recipe is a2b43d6436d739628117046cc316dea12ab26a9a80acc3391fbba71c11fa316c.

## Verify first answers for mg4_cvc_enh_v1 · 2026-12-20T03:12:31Z

MedGemma-4B with CausalDDx-Enhanced produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,240 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 343 | 8.35 | 9.53 | 13.92 | 16.83 | — | — |
| Derm7pt | structured | 395 | 0 | 70.13 | 54.56 | 53.89 | 50.50 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 70.13 | 54.56 | 53.89 | 50.50 | — | — |
| Derm7pt checklist | raw | 2765 | 1 | 79.31 | — | 42.90 | — | 93.61 | 47.52 |
| Derm7pt checklist | structured | 2765 | 0 | 79.67 | — | 46.41 | — | 90.42 | 54.38 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 79.67 | — | 46.41 | — | 90.42 | 54.38 |
| SkinCon | raw | 31008 | 6 | 92.77 | — | 28.76 | — | 93.45 | 59.73 |
| SkinCon | structured | 31008 | 0 | 88.47 | — | 24.83 | — | 88.80 | 48.41 |
| SkinCon | structured-closed-retry | 31008 | 0 | 88.47 | — | 24.83 | — | 88.80 | 48.41 |
| IU-Xray | raw | 607 | 0 | 97.53 | — | 54.35 | — | 99.46 | 83.87 |
| IU-Xray | structured | 607 | 0 | 97.53 | — | 58.02 | — | 99.10 | 84.54 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.53 | — | 58.02 | — | 99.10 | 84.54 |
| MedThinkVQA | raw | 720 | 227 | 30.00 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 44.17 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 44.17 | — | — | — | — | — |
| DDI | raw | 656 | 143 | 62.35 | 46.14 | 50.47 | 12.28 | — | — |
| DDI V–VI | raw | 207 | 57 | 57.49 | 42.51 | 49.31 | 14.58 | — | — |
| DDI | structured | 656 | 0 | 66.46 | 63.69 | 61.38 | 57.89 | — | — |
| DDI V–VI | structured | 207 | 0 | 65.22 | 54.82 | 54.35 | 35.42 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 66.46 | 63.69 | 61.38 | 57.89 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 65.22 | 54.82 | 54.35 | 35.42 | — | — |
| Fitzpatrick17k | raw | 3000 | 520 | 51.90 | 51.90 | 50.60 | 19.40 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 77.20 | 77.20 | 76.98 | 67.33 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 77.20 | 77.20 | 76.98 | 67.33 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter dfd8dd3589c02b27d877e1f4b65f67083d13b9e2b2429734398095bcb16b4cf2. Prediction set b239f1510917135e318037c9e388968a5ef9265a57a764ab301121b9a6c54933. Clinical replay c09b70986e7149b613fc3df9e8a357c3f96246584b4905eaccb55496da6a5c87.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 97aa165e1bab5d59bb34cf8371b82f7656f43276e6c670fcfe8acd49555a738c | 8b50b9e7cb0c6b58370c4173da22cca361559c06b8f939e8d71a467f3fecc7ef | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | df27c619926bc433764081029e83f38da12afdb2774fa161795211099e0db151 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 21c54225fcae12d653b661f0c3e9318211ace651f5f4f63ca3e5b77f01c09c51 | 5dcff870dd361fc33c8ffab10cbd1bb3585ffdf1fb98814c5e3c71541670b121 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | e1d10dde5e3bab28f46a42bfb0b83be2ff0bee4fe33d529facbf111bbcb19c77 | 533b378f84de1aaa0042e26837ee04bd341ddfe112ce9b0dc3c87cb309957d02 | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | b2b2f1c71751dabcd256028bcde02c6c3be4bad3e21d349dba95a717982f5683 | 23322b1563f623eb648a1f0288b51cfa3add784cdf76b7605dfec7b4798a9f16 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 8f6bcf282e566b57d9cd7875b1a5d8d68d6007938b757b26074258cadd10202a | 75152bdc3713deb0e700998648627b56c201eb6354eb41daba30686d6d39871a | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 563a622d305eecd273f292767c1c5edb11a342ae79c6a50687b187ff6bdb59d6 | fbbff3f7df62dd698b8c72f1a5e888c526b8d914acb82d6696df6acadca319b0 | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Pair clinical outcomes for mg4_cvc_enh_v1 · 2026-12-20T03:13:24Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 8b84738605b9c4a47bcf9493ffbcb88aefe23df2ac8c10f18dff56971ceccabc.

### mg4_cvc_enh_v1 minus mg4_outcome_acl_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+dfd8dd3589c02b27d877e1f4b65f67083d13b9e2b2429734398095bcb16b4cf2. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.13 | 69.62 | +0.51 [-1.77, +2.79] |
| Derm7pt | BAcc | 395 | 395 | 54.56 | 55.62 | -1.06 [-6.22, +4.01] |
| Derm7pt | Macro F1 | 395 | 395 | 53.89 | 54.40 | -0.51 [-5.58, +4.11] |
| Derm7pt | Sensitivity | 395 | 395 | 50.50 | 52.48 | -1.98 [-5.94, +1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.38 | 54.26 | +0.12 [-1.96, +2.21] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.42 | 91.19 | -0.77 [-1.63, +0.09] |
| SkinCon | Positive F1 | 31008 | 644 | 48.41 | 59.97 | -11.56 [-12.39, -10.72] |
| SkinCon | Specificity | 31008 | 644 | 88.80 | 93.55 | -4.75 [-5.06, -4.44] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.52 | 62.92 | -0.40 [-0.98, +0.19] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.68 | 92.70 | -0.02 [-0.20, +0.17] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.53 | 25.85 | -16.32 [-20.76, -11.89] |
| SkinCon_unseen | Specificity | 6460 | 644 | 74.79 | 96.64 | -21.85 [-22.96, -20.72] |
| IU-Xray | Positive F1 | 607 | 338 | 84.54 | 83.33 | +1.20 [-3.58, +6.28] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.10 | +0.00 [-0.53, +0.54] |
| MedThinkVQA | Acc | 720 | 720 | 44.17 | 44.31 | -0.14 [-2.08, +1.81] |
| DDI | Acc | 656 | 656 | 66.46 | 66.16 | +0.30 [-2.44, +3.05] |
| DDI | BAcc | 656 | 656 | 63.69 | 61.97 | +1.72 [-1.56, +5.13] |
| DDI | Sensitivity | 656 | 656 | 57.89 | 53.22 | +4.68 [-1.20, +10.65] |
| DDI-V-VI | Acc | 207 | 207 | 65.22 | 64.25 | +0.97 [-3.86, +6.28] |
| DDI-V-VI | BAcc | 207 | 207 | 54.82 | 54.91 | -0.10 [-6.84, +6.74] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 37.50 | -2.08 [-14.63, +10.42] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.20 | 76.77 | +0.43 [-0.67, +1.53] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.20 | 76.77 | +0.43 [-0.65, +1.53] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.33 | 66.47 | +0.87 [-0.89, +2.58] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 8.35 | 0.76 | +7.59 [+5.06, +10.38] |
| Derm7pt | BAcc | 395 | 395 | 9.53 | 1.65 | +7.88 [+4.38, +12.13] |
| Derm7pt | Macro F1 | 395 | 395 | 13.92 | 2.88 | +11.04 [+6.16, +16.22] |
| Derm7pt | Sensitivity | 395 | 395 | 16.83 | 1.98 | +14.85 [+7.92, +21.78] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 47.52 | 56.15 | -8.63 [-12.01, -5.56] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.61 | 88.82 | +4.79 [+3.62, +6.01] |
| SkinCon | Positive F1 | 31008 | 644 | 59.73 | 58.12 | +1.62 [+1.16, +2.08] |
| SkinCon | Specificity | 31008 | 644 | 93.45 | 92.71 | +0.74 [+0.63, +0.87] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.51 | 60.76 | +1.74 [+1.27, +2.23] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.55 | 91.67 | +0.88 [+0.74, +1.03] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 27.33 | 27.13 | +0.20 [-1.53, +1.81] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.72 | 96.47 | +0.25 [+0.06, +0.46] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 85.71 | -1.84 [-7.04, +2.75] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.10 | +0.36 [+0.00, +0.91] |
| MedThinkVQA | Acc | 720 | 720 | 30.00 | 18.89 | +11.11 [+8.89, +13.47] |
| DDI | Acc | 656 | 656 | 62.35 | 57.77 | +4.57 [+1.98, +7.32] |
| DDI | BAcc | 656 | 656 | 46.14 | 45.32 | +0.82 [-1.76, +3.32] |
| DDI | Sensitivity | 656 | 656 | 12.28 | 19.30 | -7.02 [-11.11, -3.49] |
| DDI-V-VI | Acc | 207 | 207 | 57.49 | 54.11 | +3.38 [-2.42, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 42.51 | 43.22 | -0.71 [-6.20, +4.20] |
| DDI-V-VI | Sensitivity | 207 | 207 | 14.58 | 22.92 | -8.33 [-17.07, -1.89] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 51.90 | 54.73 | -2.83 [-4.13, -1.57] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 51.90 | 54.73 | -2.83 [-4.10, -1.58] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 19.40 | 29.93 | -10.53 [-12.28, -8.89] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.13 | 69.62 | +0.51 [-1.77, +2.79] |
| Derm7pt | BAcc | 395 | 395 | 54.56 | 55.62 | -1.06 [-6.22, +4.01] |
| Derm7pt | Macro F1 | 395 | 395 | 53.89 | 54.40 | -0.51 [-5.58, +4.11] |
| Derm7pt | Sensitivity | 395 | 395 | 50.50 | 52.48 | -1.98 [-5.94, +1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.38 | 54.26 | +0.12 [-1.96, +2.21] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.42 | 91.19 | -0.77 [-1.63, +0.09] |
| SkinCon | Positive F1 | 31008 | 644 | 48.41 | 59.97 | -11.56 [-12.39, -10.72] |
| SkinCon | Specificity | 31008 | 644 | 88.80 | 93.55 | -4.75 [-5.06, -4.44] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.52 | 62.92 | -0.40 [-0.98, +0.19] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.68 | 92.70 | -0.02 [-0.20, +0.17] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.53 | 25.85 | -16.32 [-20.76, -11.89] |
| SkinCon_unseen | Specificity | 6460 | 644 | 74.79 | 96.64 | -21.85 [-22.96, -20.72] |
| IU-Xray | Positive F1 | 607 | 338 | 84.54 | 83.33 | +1.20 [-3.58, +6.28] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.10 | +0.00 [-0.53, +0.54] |
| MedThinkVQA | Acc | 720 | 720 | 44.17 | 44.31 | -0.14 [-2.08, +1.81] |
| DDI | Acc | 656 | 656 | 66.46 | 66.16 | +0.30 [-2.44, +3.05] |
| DDI | BAcc | 656 | 656 | 63.69 | 61.97 | +1.72 [-1.56, +5.13] |
| DDI | Sensitivity | 656 | 656 | 57.89 | 53.22 | +4.68 [-1.20, +10.65] |
| DDI-V-VI | Acc | 207 | 207 | 65.22 | 64.25 | +0.97 [-3.86, +6.28] |
| DDI-V-VI | BAcc | 207 | 207 | 54.82 | 54.91 | -0.10 [-6.84, +6.74] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 37.50 | -2.08 [-14.63, +10.42] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.20 | 76.77 | +0.43 [-0.67, +1.53] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.20 | 76.77 | +0.43 [-0.65, +1.53] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.33 | 66.47 | +0.87 [-0.89, +2.58] |

### mg4_cvc_enh_v1 minus mg4_steplabel_acl_v4

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+dfd8dd3589c02b27d877e1f4b65f67083d13b9e2b2429734398095bcb16b4cf2. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+f3eef2831968991eafa6fe6312cbb1b3a11c8d14ea8f9d9707970b490d105d4a.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.13 | 70.13 | +0.00 [-2.78, +2.78] |
| Derm7pt | BAcc | 395 | 395 | 54.56 | 61.71 | -7.15 [-13.13, -1.50] |
| Derm7pt | Macro F1 | 395 | 395 | 53.89 | 58.63 | -4.74 [-10.33, +0.34] |
| Derm7pt | Sensitivity | 395 | 395 | 50.50 | 44.55 | +5.94 [+1.98, +10.89] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.38 | 46.10 | +8.29 [+5.65, +11.14] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.42 | 94.72 | -4.31 [-5.44, -3.28] |
| SkinCon | Positive F1 | 31008 | 644 | 48.41 | 61.12 | -12.71 [-13.57, -11.84] |
| SkinCon | Specificity | 31008 | 644 | 88.80 | 94.03 | -5.23 [-5.53, -4.92] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.52 | 64.62 | -2.09 [-2.67, -1.49] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.68 | 93.43 | -0.75 [-0.93, -0.57] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.53 | 24.63 | -15.09 [-19.07, -11.16] |
| SkinCon_unseen | Specificity | 6460 | 644 | 74.79 | 96.18 | -21.39 [-22.49, -20.26] |
| IU-Xray | Positive F1 | 607 | 338 | 84.54 | 84.21 | +0.33 [-4.24, +4.97] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.28 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.17 | 43.75 | +0.42 [-1.67, +2.50] |
| DDI | Acc | 656 | 656 | 66.46 | 67.53 | -1.07 [-3.96, +1.83] |
| DDI | BAcc | 656 | 656 | 63.69 | 63.65 | +0.04 [-3.27, +3.39] |
| DDI | Sensitivity | 656 | 656 | 57.89 | 55.56 | +2.34 [-3.41, +8.28] |
| DDI-V-VI | Acc | 207 | 207 | 65.22 | 64.73 | +0.48 [-4.83, +5.80] |
| DDI-V-VI | BAcc | 207 | 207 | 54.82 | 56.68 | -1.87 [-8.62, +4.88] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 41.67 | -6.25 [-18.75, +5.88] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.20 | 75.83 | +1.37 [+0.27, +2.47] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.20 | 75.83 | +1.37 [+0.27, +2.46] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.33 | 65.53 | +1.80 [+0.07, +3.55] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 8.35 | 1.01 | +7.34 [+4.81, +9.87] |
| Derm7pt | BAcc | 395 | 395 | 9.53 | 0.79 | +8.74 [+4.69, +13.38] |
| Derm7pt | Macro F1 | 395 | 395 | 13.92 | 1.52 | +12.40 [+7.32, +17.54] |
| Derm7pt | Sensitivity | 395 | 395 | 16.83 | 3.96 | +12.87 [+6.93, +19.80] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 47.52 | 50.40 | -2.87 [-5.61, -0.25] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.61 | 92.88 | +0.73 [-0.05, +1.52] |
| SkinCon | Positive F1 | 31008 | 644 | 59.73 | 59.64 | +0.09 [-0.29, +0.47] |
| SkinCon | Specificity | 31008 | 644 | 93.45 | 93.37 | +0.09 [-0.02, +0.19] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.51 | 62.57 | -0.06 [-0.45, +0.33] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.55 | 92.48 | +0.07 [-0.05, +0.19] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 27.33 | 25.95 | +1.38 [+0.19, +2.82] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.72 | 96.56 | +0.16 [-0.03, +0.36] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 84.54 | -0.67 [-5.24, +3.41] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.10 | +0.36 [+0.00, +0.91] |
| MedThinkVQA | Acc | 720 | 720 | 30.00 | 24.72 | +5.28 [+3.47, +7.09] |
| DDI | Acc | 656 | 656 | 62.35 | 54.12 | +8.23 [+5.34, +11.28] |
| DDI | BAcc | 656 | 656 | 46.14 | 41.52 | +4.62 [+2.29, +6.93] |
| DDI | Sensitivity | 656 | 656 | 12.28 | 15.20 | -2.92 [-5.62, -0.61] |
| DDI-V-VI | Acc | 207 | 207 | 57.49 | 48.31 | +9.18 [+2.90, +15.46] |
| DDI-V-VI | BAcc | 207 | 207 | 42.51 | 37.26 | +5.25 [+0.65, +9.47] |
| DDI-V-VI | Sensitivity | 207 | 207 | 14.58 | 16.67 | -2.08 [-6.82, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 51.90 | 53.23 | -1.33 [-2.70, +0.00] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 51.90 | 53.23 | -1.33 [-2.67, -0.02] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 19.40 | 29.20 | -9.80 [-11.61, -8.06] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.13 | 70.13 | +0.00 [-2.78, +2.78] |
| Derm7pt | BAcc | 395 | 395 | 54.56 | 61.71 | -7.15 [-13.13, -1.50] |
| Derm7pt | Macro F1 | 395 | 395 | 53.89 | 58.63 | -4.74 [-10.33, +0.34] |
| Derm7pt | Sensitivity | 395 | 395 | 50.50 | 44.55 | +5.94 [+1.98, +10.89] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.38 | 46.10 | +8.29 [+5.65, +11.14] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.42 | 94.72 | -4.31 [-5.44, -3.28] |
| SkinCon | Positive F1 | 31008 | 644 | 48.41 | 61.12 | -12.71 [-13.57, -11.84] |
| SkinCon | Specificity | 31008 | 644 | 88.80 | 94.03 | -5.23 [-5.53, -4.92] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.52 | 64.62 | -2.09 [-2.67, -1.49] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.68 | 93.43 | -0.75 [-0.93, -0.57] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.53 | 24.63 | -15.09 [-19.07, -11.16] |
| SkinCon_unseen | Specificity | 6460 | 644 | 74.79 | 96.18 | -21.39 [-22.49, -20.26] |
| IU-Xray | Positive F1 | 607 | 338 | 84.54 | 84.21 | +0.33 [-4.24, +4.97] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.28 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.17 | 43.75 | +0.42 [-1.67, +2.50] |
| DDI | Acc | 656 | 656 | 66.46 | 67.53 | -1.07 [-3.96, +1.83] |
| DDI | BAcc | 656 | 656 | 63.69 | 63.65 | +0.04 [-3.27, +3.39] |
| DDI | Sensitivity | 656 | 656 | 57.89 | 55.56 | +2.34 [-3.41, +8.28] |
| DDI-V-VI | Acc | 207 | 207 | 65.22 | 64.73 | +0.48 [-4.83, +5.80] |
| DDI-V-VI | BAcc | 207 | 207 | 54.82 | 56.68 | -1.87 [-8.62, +4.88] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 41.67 | -6.25 [-18.75, +5.88] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.20 | 75.83 | +1.37 [+0.27, +2.47] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.20 | 75.83 | +1.37 [+0.27, +2.46] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.33 | 65.53 | +1.80 [+0.07, +3.55] |

### mg4_cvc_enh_v1 minus mg4_cvc_acl_v4

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+dfd8dd3589c02b27d877e1f4b65f67083d13b9e2b2429734398095bcb16b4cf2. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+25b624cc2f29b9fc57da8cdf0e6150b2f877fa4164d4f28bebd520c319be43ad.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.13 | 70.13 | +0.00 [-3.04, +3.04] |
| Derm7pt | BAcc | 395 | 395 | 54.56 | 59.88 | -5.32 [-11.13, +0.03] |
| Derm7pt | Macro F1 | 395 | 395 | 53.89 | 57.24 | -3.35 [-9.14, +2.36] |
| Derm7pt | Sensitivity | 395 | 395 | 50.50 | 57.43 | -6.93 [-11.88, -1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.38 | 52.39 | +2.00 [-0.04, +4.09] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.42 | 92.64 | -2.23 [-3.08, -1.44] |
| SkinCon | Positive F1 | 31008 | 644 | 48.41 | 49.82 | -1.40 [-1.97, -0.82] |
| SkinCon | Specificity | 31008 | 644 | 88.80 | 89.24 | -0.43 [-0.66, -0.21] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.52 | 60.23 | +2.29 [+1.70, +2.90] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.68 | 91.47 | +1.21 [+1.03, +1.39] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.53 | 10.61 | -1.07 [-2.16, +0.08] |
| SkinCon_unseen | Specificity | 6460 | 644 | 74.79 | 81.17 | -6.38 [-7.16, -5.59] |
| IU-Xray | Positive F1 | 607 | 338 | 84.54 | 83.33 | +1.20 [-3.58, +6.28] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.10 | +0.00 [-0.53, +0.54] |
| MedThinkVQA | Acc | 720 | 720 | 44.17 | 44.44 | -0.28 [-1.67, +1.11] |
| DDI | Acc | 656 | 656 | 66.46 | 68.60 | -2.13 [-4.27, +0.15] |
| DDI | BAcc | 656 | 656 | 63.69 | 64.19 | -0.50 [-3.15, +2.24] |
| DDI | Sensitivity | 656 | 656 | 57.89 | 54.97 | +2.92 [-1.81, +7.65] |
| DDI-V-VI | Acc | 207 | 207 | 65.22 | 67.15 | -1.93 [-6.28, +2.42] |
| DDI-V-VI | BAcc | 207 | 207 | 54.82 | 55.35 | -0.53 [-6.55, +5.44] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 33.33 | +2.08 [-8.89, +13.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.20 | 76.53 | +0.67 [-0.17, +1.47] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.20 | 76.53 | +0.67 [-0.15, +1.48] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.33 | 65.20 | +2.13 [+0.90, +3.37] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 8.35 | 2.78 | +5.57 [+3.54, +7.85] |
| Derm7pt | BAcc | 395 | 395 | 9.53 | 3.23 | +6.30 [+2.92, +10.49] |
| Derm7pt | Macro F1 | 395 | 395 | 13.92 | 5.18 | +8.75 [+4.33, +13.56] |
| Derm7pt | Sensitivity | 395 | 395 | 16.83 | 9.90 | +6.93 [+1.98, +11.88] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 47.52 | 54.38 | -6.86 [-9.81, -4.11] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.61 | 90.80 | +2.81 [+1.99, +3.68] |
| SkinCon | Positive F1 | 31008 | 644 | 59.73 | 55.46 | +4.27 [+3.71, +4.86] |
| SkinCon | Specificity | 31008 | 644 | 93.45 | 91.45 | +2.00 [+1.83, +2.18] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.51 | 58.73 | +3.78 [+3.23, +4.34] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.55 | 90.63 | +1.92 [+1.75, +2.10] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 27.33 | 24.79 | +2.54 [-0.34, +5.16] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.72 | 94.43 | +2.29 [+1.88, +2.74] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 84.85 | -0.98 [-6.52, +3.92] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 98.92 | +0.54 [+0.00, +1.25] |
| MedThinkVQA | Acc | 720 | 720 | 30.00 | 22.50 | +7.50 [+5.56, +9.58] |
| DDI | Acc | 656 | 656 | 62.35 | 65.24 | -2.90 [-4.88, -0.91] |
| DDI | BAcc | 656 | 656 | 46.14 | 48.48 | -2.34 [-4.25, -0.49] |
| DDI | Sensitivity | 656 | 656 | 12.28 | 13.45 | -1.17 [-4.07, +1.67] |
| DDI-V-VI | Acc | 207 | 207 | 57.49 | 62.32 | -4.83 [-9.66, +0.00] |
| DDI-V-VI | BAcc | 207 | 207 | 42.51 | 44.93 | -2.42 [-6.98, +2.43] |
| DDI-V-VI | Sensitivity | 207 | 207 | 14.58 | 12.50 | +2.08 [-4.76, +9.62] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 51.90 | 52.93 | -1.03 [-1.97, -0.10] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 51.90 | 52.93 | -1.03 [-1.95, -0.12] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 19.40 | 21.07 | -1.67 [-2.83, -0.52] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.13 | 70.13 | +0.00 [-3.04, +3.04] |
| Derm7pt | BAcc | 395 | 395 | 54.56 | 59.88 | -5.32 [-11.13, +0.03] |
| Derm7pt | Macro F1 | 395 | 395 | 53.89 | 57.24 | -3.35 [-9.14, +2.36] |
| Derm7pt | Sensitivity | 395 | 395 | 50.50 | 57.43 | -6.93 [-11.88, -1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.38 | 52.39 | +2.00 [-0.04, +4.09] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.42 | 92.64 | -2.23 [-3.08, -1.44] |
| SkinCon | Positive F1 | 31008 | 644 | 48.41 | 49.82 | -1.40 [-1.97, -0.82] |
| SkinCon | Specificity | 31008 | 644 | 88.80 | 89.24 | -0.43 [-0.66, -0.21] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.52 | 60.23 | +2.29 [+1.70, +2.90] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.68 | 91.47 | +1.21 [+1.03, +1.39] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.53 | 10.61 | -1.07 [-2.16, +0.08] |
| SkinCon_unseen | Specificity | 6460 | 644 | 74.79 | 81.17 | -6.38 [-7.16, -5.59] |
| IU-Xray | Positive F1 | 607 | 338 | 84.54 | 83.33 | +1.20 [-3.58, +6.28] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.10 | +0.00 [-0.53, +0.54] |
| MedThinkVQA | Acc | 720 | 720 | 44.17 | 44.44 | -0.28 [-1.67, +1.11] |
| DDI | Acc | 656 | 656 | 66.46 | 68.60 | -2.13 [-4.27, +0.15] |
| DDI | BAcc | 656 | 656 | 63.69 | 64.19 | -0.50 [-3.15, +2.24] |
| DDI | Sensitivity | 656 | 656 | 57.89 | 54.97 | +2.92 [-1.81, +7.65] |
| DDI-V-VI | Acc | 207 | 207 | 65.22 | 67.15 | -1.93 [-6.28, +2.42] |
| DDI-V-VI | BAcc | 207 | 207 | 54.82 | 55.35 | -0.53 [-6.55, +5.44] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 33.33 | +2.08 [-8.89, +13.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.20 | 76.53 | +0.67 [-0.17, +1.47] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.20 | 76.53 | +0.67 [-0.15, +1.48] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.33 | 65.20 | +2.13 [+0.90, +3.37] |

## q9_sonly_v1 step=3 elapsed=0.048h · 2026-12-20T03:16:00Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.12%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,321 tokens. Mean update time was 10.77 seconds. Highest policy allocation was 41.81 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 4e941ed0972711858efcb854640c63f42e7d4f46ace50b59fcef4c612d0dcbb1. Snapshot d28cfc94396489551fb275ab4c26eea6ebe8111d930f79727fb3e337401c2767 across 17 files. Audit 30e128ca46c5707b5ca37d5f1b66bbfd9e31c63f120522892313823ec44b1dc9. Signed rank receipts b86f8e7da3729920e85e7ce16732f8839d1c15406393f0ea0fbf3b8d1734dd44.

The independent receipt calculation verified 1,267 directed observations, 0 duplicate penalties, 47 attenuated responses and 0 cited and placebo comparisons. Positive contrast bonuses occurred on 0 responses. Training accessed no validation loader.

## q9_sonly_v1 step=200 elapsed=0.517h · 2026-12-20T03:43:56Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 81.22%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,061,236 tokens. Mean update time was 8.58 seconds. Highest policy allocation was 42.20 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter c29fd95b15d9112d1f005346f221cc10db5c922dd2587a96c45ad34d02549f4c. Snapshot 13d16a2562301fd0feebf609fedf420d2625c588c2a08822835d2bac0985cc49 across 17 files. Audit f9f163a68c9ea7838de6074ba1937fcbc21fd3b89f6d4e0fedbf30f3f478caf5. Signed rank receipts 08dce41c513929e4cd0b2e70e7707143ad761ef964c21c8e0e9bd70013606569.

The independent receipt calculation verified 83,044 directed observations, 12 duplicate penalties, 1,896 attenuated responses and 0 cited and placebo comparisons. Positive contrast bonuses occurred on 0 responses. Training accessed no validation loader.

## q9_sonly_v1 step=400 elapsed=0.977h · 2026-12-20T04:11:36Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 82.19%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,159,179 tokens. Mean update time was 8.43 seconds. Highest policy allocation was 42.20 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter f625e7f0135f53812c78dd1b1e9ea787be7bcf7859e599553e7ab9cd1100e569. Snapshot 1817a73ced96038115c0c9fe2c89a2a681a1d583df5b3183f74ac4750c1d3306 across 17 files. Audit dad35ab3cee036e55005720123e7d4f5cae245b9b2ba384bf7be6de23983d63f. Signed rank receipts 3df8cd91e6b4eea4ba6a2cd922ca05863394efbc2484a3bd9855afb9f5f702a0.

The independent receipt calculation verified 167,515 directed observations, 36 duplicate penalties, 2,819 attenuated responses and 0 cited and placebo comparisons. Positive contrast bonuses occurred on 0 responses. Training accessed no validation loader.

## q9_sonly_v1 step=600 elapsed=1.432h · 2026-12-20T04:38:56Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 82.82%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,179,166 tokens. Mean update time was 8.35 seconds. Highest policy allocation was 42.20 GiB. Status COMPLETED.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 1a27a80dc3d720279cf948be526b6467b398e5fd192330594c9b77d41188c8ab. Snapshot b3966183d84194cd79d5626fea115fadd15a1b78ea29a4af78d1471346e9fcfa across 13 files. Audit 420aa632f0409403ad18d7354b29e886f4a2ecf703d9af0ee61f8b8a36ee78a8. Signed rank receipts f3eafeecd0910cee5a2e3e9834622d5e7665f7d8521937b71a16c1e60e946375.

The independent receipt calculation verified 249,478 directed observations, 85 duplicate penalties, 3,618 attenuated responses and 0 cited and placebo comparisons. Positive contrast bonuses occurred on 0 responses. Training accessed no validation loader.

## Start q9_sonly_v1 clinical evaluation · 2026-12-20T04:39:16Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_sonly_v1. Adapter SHA-256 is 1a27a80dc3d720279cf948be526b6467b398e5fd192330594c9b77d41188c8ab.

## Start mg4_sonly_v1 · 2026-12-20T04:52:32Z

The 70-hour guard registered mg4_sonly_v1 at 2026-12-20T04:52:30.207992+00:00 with registered training source 1e2911a7d1812f3b196843067f83b79cdd6b3178. The launch revision is c2812b64b2fefa7af0d0d5c76b574e8c8de6a656. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25 and flip coefficient 0.5 where enabled. Reader support. The paired intervention flag is False. The training recipe is f4b3761f7314a1a77ed6c720bd26c4c389b47552f113e3163adc0e87fa411747.

## Verify first answers for q9_sonly_v1 · 2026-12-20T04:52:47Z

Qwen3.5-9B with S-Only-GRPO produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,161 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 242 | 32.66 | 15.66 | 22.37 | 20.79 | — | — |
| Derm7pt | structured | 395 | 0 | 76.71 | 60.13 | 60.70 | 64.36 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 76.71 | 60.13 | 60.70 | 64.36 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 82.28 | — | 50.45 | — | 92.88 | 59.23 |
| Derm7pt checklist | structured | 2765 | 0 | 82.60 | — | 50.30 | — | 93.80 | 58.99 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 82.60 | — | 50.30 | — | 93.80 | 58.99 |
| SkinCon | raw | 31008 | 0 | 93.93 | — | 33.20 | — | 94.79 | 63.46 |
| SkinCon | structured | 31008 | 0 | 94.17 | — | 33.81 | — | 95.13 | 64.00 |
| SkinCon | structured-closed-retry | 31008 | 0 | 94.17 | — | 33.81 | — | 95.13 | 64.00 |
| IU-Xray | raw | 607 | 0 | 98.02 | — | 57.76 | — | 99.64 | 87.23 |
| IU-Xray | structured | 607 | 0 | 97.86 | — | 57.26 | — | 99.64 | 86.02 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.86 | — | 57.26 | — | 99.64 | 86.02 |
| MedThinkVQA | raw | 720 | 660 | 3.33 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 43.47 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 43.47 | — | — | — | — | — |
| DDI | raw | 656 | 72 | 53.51 | 57.58 | 54.96 | 66.08 | — | — |
| DDI V–VI | raw | 207 | 42 | 46.86 | 48.68 | 49.24 | 52.08 | — | — |
| DDI | structured | 656 | 0 | 60.52 | 63.64 | 58.12 | 70.18 | — | — |
| DDI V–VI | structured | 207 | 0 | 57.00 | 57.47 | 52.77 | 58.33 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 60.52 | 63.64 | 58.12 | 70.18 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 57.00 | 57.47 | 52.77 | 58.33 | — | — |
| Fitzpatrick17k | raw | 3000 | 187 | 74.37 | 74.37 | 76.58 | 66.80 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 78.60 | 78.60 | 78.50 | 71.93 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 78.60 | 78.60 | 78.50 | 71.93 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter 1a27a80dc3d720279cf948be526b6467b398e5fd192330594c9b77d41188c8ab. Prediction set 107745626e3c8816822c2bc37888988d824dedaef2431316516a180a27f41763. Clinical replay ca1dd76462dcd4fa512bf54cb80d5bc7e064db6b292544cc008bd56579629f23.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 848f819d1cf76ea898278e84c91e9b1993168164f82be7057124c11605fa902a | 8bc1e5aa4cc1225f6060e3dcb1339dc90ae3d269a570cf370a857216680570de | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 3ce4a66a76d2494ba93ae03a488c290f7e71805edc730b1a04e43d9e0e7691bf | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | aa2896342986b267c2a8825b259f903ebcbd2412de56476b6aa4fa84630b9d8a | 3d2e8aa0f37b9cb9f4857b7a3458a31c7abe1fc0b281290b84a44448d0f838c4 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 20e6c2effb3cccac3c394c777c4f637928186bae36b639d40bbd9faa4d18dc37 | e6919cfaae4e37e9ced945e7f299fad55d6af690fed573c760a107081fcd8c2a | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | f897b1c598be57150170335dfc2df89d677af190168191ec1c24a73c579e18a4 | 8cc3dbc9f1cd1e8d6ad831a7ea4ad9d079a366ba896c1e07f5b9638b4b5f46f9 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 1ee73c5924daa3cd86bcc02ac9194598d2b8ed23dabbfd6acbf2e9c7cf0ae465 | 55b28eeef6b1b70899e3abe780918c5bacb6d5a58863ced0566ffcdec852cac5 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 567cb90bfa72cdb208f767ff7029a473b7f973c6355879d65dc78b8e1e38d35f | d7ee108799c7309f90251658a0495206c9fe4b6b76435f0361f3ecd052b5876c | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Pair clinical outcomes for q9_sonly_v1 · 2026-12-20T04:53:22Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 bab1ed3773e5c24035b3097e4880961e1a993c937d820699f44734d0b697bcf4.

### q9_cvc_enh_v1 minus q9_sonly_v1

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+1cbb4b4130c3e10566296ce32f4680f57c5362fc77237a61cce91582dc22e396. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+1a27a80dc3d720279cf948be526b6467b398e5fd192330594c9b77d41188c8ab.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 74.43 | 76.71 | -2.28 [-4.56, +0.00] |
| Derm7pt | BAcc | 395 | 395 | 55.56 | 60.13 | -4.57 [-11.13, +1.70] |
| Derm7pt | Macro F1 | 395 | 395 | 54.97 | 60.70 | -5.73 [-11.68, +0.18] |
| Derm7pt | Sensitivity | 395 | 395 | 61.39 | 64.36 | -2.97 [-6.93, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 57.32 | 58.99 | -1.68 [-3.30, -0.18] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.19 | 93.80 | +0.39 [-0.10, +0.91] |
| SkinCon | Positive F1 | 31008 | 644 | 64.45 | 64.00 | +0.45 [+0.06, +0.85] |
| SkinCon | Specificity | 31008 | 644 | 95.16 | 95.13 | +0.03 [-0.04, +0.10] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 67.07 | 66.71 | +0.36 [-0.03, +0.76] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.39 | 94.35 | +0.04 [-0.04, +0.13] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.94 | 27.59 | +2.36 [+0.31, +4.80] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.96 | 97.98 | -0.02 [-0.14, +0.11] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.61 | 43.47 | +0.14 [-0.83, +1.11] |
| DDI | Acc | 656 | 656 | 62.20 | 60.52 | +1.68 [+0.00, +3.35] |
| DDI | BAcc | 656 | 656 | 64.59 | 63.64 | +0.94 [-0.88, +2.75] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 70.18 | -0.58 [-3.66, +2.33] |
| DDI-V-VI | Acc | 207 | 207 | 59.42 | 57.00 | +2.42 [-0.48, +5.80] |
| DDI-V-VI | BAcc | 207 | 207 | 57.59 | 57.47 | +0.12 [-4.45, +4.42] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 58.33 | -4.17 [-12.77, +3.92] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.57 | 78.60 | -0.03 [-0.63, +0.60] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.57 | 78.60 | -0.03 [-0.64, +0.59] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.20 | 71.93 | -0.73 [-1.74, +0.26] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 22.03 | 32.66 | -10.63 [-13.92, -7.59] |
| Derm7pt | BAcc | 395 | 395 | 10.26 | 15.66 | -5.40 [-7.53, -3.53] |
| Derm7pt | Macro F1 | 395 | 395 | 16.01 | 22.37 | -6.36 [-9.31, -3.71] |
| Derm7pt | Sensitivity | 395 | 395 | 13.86 | 20.79 | -6.93 [-11.88, -1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.57 | 59.23 | -0.66 [-2.29, +0.84] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.51 | 92.88 | +0.63 [+0.10, +1.17] |
| SkinCon | Positive F1 | 31008 | 644 | 63.84 | 63.46 | +0.38 [-0.00, +0.78] |
| SkinCon | Specificity | 31008 | 644 | 94.86 | 94.79 | +0.07 [-0.01, +0.15] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.65 | 66.30 | +0.35 [-0.06, +0.77] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.14 | 94.06 | +0.07 [-0.02, +0.17] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.67 | 29.01 | +0.66 [-0.17, +1.79] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.46 | 97.41 | +0.05 [-0.06, +0.16] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 87.23 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 2.64 | 3.33 | -0.69 [-1.53, +0.00] |
| DDI | Acc | 656 | 656 | 55.95 | 53.51 | +2.44 [+0.76, +4.27] |
| DDI | BAcc | 656 | 656 | 59.42 | 57.58 | +1.84 [+0.38, +3.36] |
| DDI | Sensitivity | 656 | 656 | 66.67 | 66.08 | +0.58 [-1.25, +2.58] |
| DDI-V-VI | Acc | 207 | 207 | 49.76 | 46.86 | +2.90 [+0.00, +6.28] |
| DDI-V-VI | BAcc | 207 | 207 | 49.84 | 48.68 | +1.16 [-1.94, +3.80] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 52.08 | -2.08 [-7.14, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.20 | 74.37 | +0.83 [+0.13, +1.53] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.20 | 74.37 | +0.83 [+0.13, +1.53] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.13 | 66.80 | +0.33 [-0.73, +1.38] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 74.43 | 76.71 | -2.28 [-4.56, +0.00] |
| Derm7pt | BAcc | 395 | 395 | 55.56 | 60.13 | -4.57 [-11.13, +1.70] |
| Derm7pt | Macro F1 | 395 | 395 | 54.97 | 60.70 | -5.73 [-11.68, +0.18] |
| Derm7pt | Sensitivity | 395 | 395 | 61.39 | 64.36 | -2.97 [-6.93, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 57.32 | 58.99 | -1.68 [-3.30, -0.18] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.19 | 93.80 | +0.39 [-0.10, +0.91] |
| SkinCon | Positive F1 | 31008 | 644 | 64.45 | 64.00 | +0.45 [+0.06, +0.85] |
| SkinCon | Specificity | 31008 | 644 | 95.16 | 95.13 | +0.03 [-0.04, +0.10] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 67.07 | 66.71 | +0.36 [-0.03, +0.76] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.39 | 94.35 | +0.04 [-0.04, +0.13] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.94 | 27.59 | +2.36 [+0.31, +4.80] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.96 | 97.98 | -0.02 [-0.14, +0.11] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.61 | 43.47 | +0.14 [-0.83, +1.11] |
| DDI | Acc | 656 | 656 | 62.20 | 60.52 | +1.68 [+0.00, +3.35] |
| DDI | BAcc | 656 | 656 | 64.59 | 63.64 | +0.94 [-0.88, +2.75] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 70.18 | -0.58 [-3.66, +2.33] |
| DDI-V-VI | Acc | 207 | 207 | 59.42 | 57.00 | +2.42 [-0.48, +5.80] |
| DDI-V-VI | BAcc | 207 | 207 | 57.59 | 57.47 | +0.12 [-4.45, +4.42] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 58.33 | -4.17 [-12.77, +3.92] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.57 | 78.60 | -0.03 [-0.63, +0.60] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.57 | 78.60 | -0.03 [-0.64, +0.59] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.20 | 71.93 | -0.73 [-1.74, +0.26] |

## mg4_sonly_v1 step=3 elapsed=0.042h · 2026-12-20T04:55:50Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.17%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,561 tokens. Mean update time was 10.00 seconds. Highest policy allocation was 29.41 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter b77c628b82c1eb723bc20b7e709ce010cd1c9416d7ec24f9ba40c1a7e3a1215a. Snapshot 9f3ae162ee90e6a7c33b11c8e07bdf5c7ae837b25a818d8ee0ca27aa2ad803a6 across 17 files. Audit de7f35e9f545a56399730e61da260044ad3ff9c2571731533ced6b302feea612. Signed rank receipts b9def059376e69285f0be1754d4047310465376476df5812aabfc8316d81dab7.

The independent receipt calculation verified 1,289 directed observations, 2 duplicate penalties, 65 attenuated responses and 0 cited and placebo comparisons. Positive contrast bonuses occurred on 0 responses. Training accessed no validation loader.

## mg4_sonly_v1 step=200 elapsed=0.470h · 2026-12-20T05:21:31Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.34%, with 2 invalid traces and 0 at the token limit. The ranks generated 3,151,250 tokens. Mean update time was 7.85 seconds. Highest policy allocation was 32.63 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter d36b9b4debe81a7d09d1e27fa83ac59d2feede49a19863ded7eca52fefd36a5a. Snapshot cb3d17be0b9d0b9090132006acee3ff2ca3fc6b7c6768dc79f3883b05e4dd7cc across 17 files. Audit 5a2b09581e282b5a2ac3697e175b7c2918f5a26d308693214762d85829dc8a85. Signed rank receipts fcf3513945f829882c7eb681eb5fb45dfc67c15c3d5faa2dea10d13af9bd90f6.

The independent receipt calculation verified 87,117 directed observations, 41 duplicate penalties, 3,054 attenuated responses and 0 cited and placebo comparisons. Positive contrast bonuses occurred on 0 responses. Training accessed no validation loader.

## mg4_sonly_v1 step=400 elapsed=0.896h · 2026-12-20T05:47:07Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.67%, with 3 invalid traces and 0 at the token limit. The ranks generated 6,372,798 tokens. Mean update time was 7.75 seconds. Highest policy allocation was 32.88 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter 5ea6d3f09079c465cc98a4aaff9669fc1abcd99261629cf647b48bf4c40d006a. Snapshot 1e324554edaa25df1714b83f37f26ead5c2151901b06eeab2c6d6679786ccfcb across 17 files. Audit e16ac5a3ab527f23de32b1540bf47f23ad246c6f423630088e6adce31c976615. Signed rank receipts f2e56212fc7465724dcb9bdff6a276b9a94c57f03413eb973f97601d15a4df26.

The independent receipt calculation verified 175,982 directed observations, 108 duplicate penalties, 4,456 attenuated responses and 0 cited and placebo comparisons. Positive contrast bonuses occurred on 0 responses. Training accessed no validation loader.

## mg4_sonly_v1 step=600 elapsed=1.318h · 2026-12-20T06:12:30Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.51%, with 3 invalid traces and 0 at the token limit. The ranks generated 9,583,545 tokens. Mean update time was 7.69 seconds. Highest policy allocation was 32.88 GiB. Status COMPLETED.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b. Snapshot b32eba8c9984b88ce453ce7fdf5ac54a396c5b3f0a36276e6688449b0ec3131a across 13 files. Audit 33677a3eb3c762e1344c0a55160594527ced73daa532e68c82089e1ad33f8785. Signed rank receipts 195b8a2153c536b261d859fe6eb0c4c61d1f6c1490e3348301e3237bb1d76631.

The independent receipt calculation verified 263,112 directed observations, 167 duplicate penalties, 5,267 attenuated responses and 0 cited and placebo comparisons. Positive contrast bonuses occurred on 0 responses. Training accessed no validation loader.

## Start mg4_sonly_v1 clinical evaluation · 2026-12-20T06:12:49Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_mg4_sonly_v1. Adapter SHA-256 is 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b.

## Verify first answers for mg4_sonly_v1 · 2026-12-20T06:27:09Z

MedGemma-4B with S-Only-GRPO produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,650 invalid responses and the structured prompt yielded 1. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 393 | 0.51 | 0.40 | 0.78 | 1.98 | — | — |
| Derm7pt | structured | 395 | 1 | 69.87 | 57.14 | 56.02 | 50.50 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 69.87 | 57.14 | 55.87 | 50.50 | — | — |
| Derm7pt checklist | raw | 2765 | 5 | 79.93 | — | 43.82 | — | 93.13 | 50.75 |
| Derm7pt checklist | structured | 2765 | 0 | 79.89 | — | 39.87 | — | 94.63 | 47.74 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 79.89 | — | 39.87 | — | 94.63 | 47.74 |
| SkinCon | raw | 31008 | 21 | 92.65 | — | 28.31 | — | 93.36 | 59.23 |
| SkinCon | structured | 31008 | 0 | 92.17 | — | 27.17 | — | 92.91 | 57.38 |
| SkinCon | structured-closed-retry | 31008 | 0 | 92.17 | — | 27.17 | — | 92.91 | 57.38 |
| IU-Xray | raw | 607 | 0 | 97.69 | — | 55.05 | — | 99.46 | 85.11 |
| IU-Xray | structured | 607 | 0 | 97.53 | — | 54.35 | — | 99.46 | 83.87 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.53 | — | 54.35 | — | 99.46 | 83.87 |
| MedThinkVQA | raw | 720 | 439 | 17.50 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 44.17 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 44.17 | — | — | — | — | — |
| DDI | raw | 656 | 160 | 59.60 | 44.66 | 50.00 | 13.45 | — | — |
| DDI V–VI | raw | 207 | 66 | 52.66 | 39.37 | 47.16 | 14.58 | — | — |
| DDI | structured | 656 | 0 | 64.18 | 63.09 | 59.96 | 60.82 | — | — |
| DDI V–VI | structured | 207 | 0 | 65.22 | 58.45 | 56.88 | 45.83 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 64.18 | 63.09 | 59.96 | 60.82 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 65.22 | 58.45 | 56.88 | 45.83 | — | — |
| Fitzpatrick17k | raw | 3000 | 632 | 52.23 | 52.23 | 54.15 | 25.13 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 78.07 | 78.07 | 77.94 | 70.60 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 78.07 | 78.07 | 77.94 | 70.60 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b. Prediction set fc4e4cc5a7eacc76f255ac8e46fa90c43e60d8ec5cc89e089b9dcb4697ca75f7. Clinical replay a8593de8f67ef2b2ddb3226815d9c37d3cd0376b3f924a0c5d70e8b150e71f52.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 431431fafdbee51428cca92f04b06818f394f68f8583e2f6ec1c8f691b99afaf | 8b50b9e7cb0c6b58370c4173da22cca361559c06b8f939e8d71a467f3fecc7ef | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | cd32dd11232e93faa1ad863570302b8e1606bea5e452a023fe14bd93041f4314 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 25cf6582126df01382e2f0e0b5bac914c84578ea400c0f3bab1d8f4cd5d60871 | 5dcff870dd361fc33c8ffab10cbd1bb3585ffdf1fb98814c5e3c71541670b121 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | ed25dc8ec05bbb71d35e5e267c9ae531323f2831bc7da1630abb91062acd8a77 | 533b378f84de1aaa0042e26837ee04bd341ddfe112ce9b0dc3c87cb309957d02 | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | ef4b554b5239155b2b20a0ed9bf4273ec5da7b95020e44b12fede2f32ea7d6b1 | 23322b1563f623eb648a1f0288b51cfa3add784cdf76b7605dfec7b4798a9f16 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 759ca37dd097a520ac3a36da552d514b3ea61cb47212beb46e45cf8a0e60de82 | 75152bdc3713deb0e700998648627b56c201eb6354eb41daba30686d6d39871a | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | a2d3ced804a0d3d8040e92301b4a4b64d8b7b99605cb57d0ba8017d6323dc1d9 | fbbff3f7df62dd698b8c72f1a5e888c526b8d914acb82d6696df6acadca319b0 | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Pair clinical outcomes for mg4_sonly_v1 · 2026-12-20T06:27:43Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 5237733d1cd39116b636d8ec9c888a42eef7fefb647f69767b030cf0ba180c34.

### mg4_cvc_enh_v1 minus mg4_sonly_v1

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+dfd8dd3589c02b27d877e1f4b65f67083d13b9e2b2429734398095bcb16b4cf2. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.13 | 69.87 | +0.25 [-2.03, +2.78] |
| Derm7pt | BAcc | 395 | 395 | 54.56 | 57.14 | -2.57 [-6.88, +1.64] |
| Derm7pt | Macro F1 | 395 | 395 | 53.89 | 56.02 | -2.12 [-6.63, +1.99] |
| Derm7pt | Sensitivity | 395 | 395 | 50.50 | 50.50 | +0.00 [-3.96, +3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.38 | 47.74 | +6.64 [+4.03, +9.37] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.42 | 94.63 | -4.21 [-5.29, -3.23] |
| SkinCon | Positive F1 | 31008 | 644 | 48.41 | 57.38 | -8.97 [-9.71, -8.25] |
| SkinCon | Specificity | 31008 | 644 | 88.80 | 92.91 | -4.11 [-4.37, -3.86] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.52 | 64.06 | -1.54 [-2.06, -1.01] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.68 | 93.37 | -0.70 [-0.85, -0.54] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.53 | 15.56 | -6.03 [-8.59, -3.50] |
| SkinCon_unseen | Specificity | 6460 | 644 | 74.79 | 91.25 | -16.46 [-17.43, -15.49] |
| IU-Xray | Positive F1 | 607 | 338 | 84.54 | 83.87 | +0.67 [-3.44, +5.11] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.46 | -0.36 [-0.91, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.17 | 44.17 | +0.00 [-1.25, +1.25] |
| DDI | Acc | 656 | 656 | 66.46 | 64.18 | +2.29 [+0.46, +4.27] |
| DDI | BAcc | 656 | 656 | 63.69 | 63.09 | +0.60 [-2.00, +3.13] |
| DDI | Sensitivity | 656 | 656 | 57.89 | 60.82 | -2.92 [-7.78, +1.71] |
| DDI-V-VI | Acc | 207 | 207 | 65.22 | 65.22 | +0.00 [-3.38, +3.38] |
| DDI-V-VI | BAcc | 207 | 207 | 54.82 | 58.45 | -3.64 [-9.38, +1.68] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 45.83 | -10.42 [-21.57, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.20 | 78.07 | -0.87 [-1.63, -0.10] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.20 | 78.07 | -0.87 [-1.63, -0.12] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.33 | 70.60 | -3.27 [-4.46, -2.07] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 8.35 | 0.51 | +7.85 [+5.32, +10.63] |
| Derm7pt | BAcc | 395 | 395 | 9.53 | 0.40 | +9.13 [+5.07, +13.84] |
| Derm7pt | Macro F1 | 395 | 395 | 13.92 | 0.78 | +13.14 [+8.13, +18.46] |
| Derm7pt | Sensitivity | 395 | 395 | 16.83 | 1.98 | +14.85 [+7.92, +21.78] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 47.52 | 50.75 | -3.23 [-5.62, -1.07] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.61 | 93.13 | +0.48 [-0.15, +1.10] |
| SkinCon | Positive F1 | 31008 | 644 | 59.73 | 59.23 | +0.50 [+0.09, +0.91] |
| SkinCon | Specificity | 31008 | 644 | 93.45 | 93.36 | +0.10 [-0.00, +0.20] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.51 | 62.16 | +0.35 [-0.08, +0.78] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.55 | 92.49 | +0.06 [-0.06, +0.17] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 27.33 | 26.05 | +1.29 [+0.36, +2.47] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.72 | 96.48 | +0.24 [+0.06, +0.44] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 85.11 | -1.24 [-4.39, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.46 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 30.00 | 17.50 | +12.50 [+10.14, +15.00] |
| DDI | Acc | 656 | 656 | 62.35 | 59.60 | +2.74 [+0.61, +5.03] |
| DDI | BAcc | 656 | 656 | 46.14 | 44.66 | +1.48 [-0.62, +3.66] |
| DDI | Sensitivity | 656 | 656 | 12.28 | 13.45 | -1.17 [-4.43, +2.06] |
| DDI-V-VI | Acc | 207 | 207 | 57.49 | 52.66 | +4.83 [+0.00, +9.66] |
| DDI-V-VI | BAcc | 207 | 207 | 42.51 | 39.37 | +3.14 [-1.88, +8.10] |
| DDI-V-VI | Sensitivity | 207 | 207 | 14.58 | 14.58 | +0.00 [-8.20, +8.16] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 51.90 | 52.23 | -0.33 [-1.40, +0.73] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 51.90 | 52.23 | -0.33 [-1.36, +0.74] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 19.40 | 25.13 | -5.73 [-7.19, -4.33] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.13 | 69.87 | +0.25 [-2.03, +2.78] |
| Derm7pt | BAcc | 395 | 395 | 54.56 | 57.14 | -2.57 [-6.88, +1.64] |
| Derm7pt | Macro F1 | 395 | 395 | 53.89 | 55.87 | -1.98 [-6.57, +2.20] |
| Derm7pt | Sensitivity | 395 | 395 | 50.50 | 50.50 | +0.00 [-3.96, +3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.38 | 47.74 | +6.64 [+4.03, +9.37] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.42 | 94.63 | -4.21 [-5.29, -3.23] |
| SkinCon | Positive F1 | 31008 | 644 | 48.41 | 57.38 | -8.97 [-9.71, -8.25] |
| SkinCon | Specificity | 31008 | 644 | 88.80 | 92.91 | -4.11 [-4.37, -3.86] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.52 | 64.06 | -1.54 [-2.06, -1.01] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.68 | 93.37 | -0.70 [-0.85, -0.54] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.53 | 15.56 | -6.03 [-8.59, -3.50] |
| SkinCon_unseen | Specificity | 6460 | 644 | 74.79 | 91.25 | -16.46 [-17.43, -15.49] |
| IU-Xray | Positive F1 | 607 | 338 | 84.54 | 83.87 | +0.67 [-3.44, +5.11] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.46 | -0.36 [-0.91, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.17 | 44.17 | +0.00 [-1.25, +1.25] |
| DDI | Acc | 656 | 656 | 66.46 | 64.18 | +2.29 [+0.46, +4.27] |
| DDI | BAcc | 656 | 656 | 63.69 | 63.09 | +0.60 [-2.00, +3.13] |
| DDI | Sensitivity | 656 | 656 | 57.89 | 60.82 | -2.92 [-7.78, +1.71] |
| DDI-V-VI | Acc | 207 | 207 | 65.22 | 65.22 | +0.00 [-3.38, +3.38] |
| DDI-V-VI | BAcc | 207 | 207 | 54.82 | 58.45 | -3.64 [-9.38, +1.68] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 45.83 | -10.42 [-21.57, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.20 | 78.07 | -0.87 [-1.63, -0.10] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.20 | 78.07 | -0.87 [-1.63, -0.12] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.33 | 70.60 | -3.27 [-4.46, -2.07] |

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-20T06:29:08Z

For each family, compare the enhanced decoder with the support-only decoder and separately with the outcome-only decoder. Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. Existing outcome-only measurements retain their original file hashes. This retrospective protocol uses only the frozen two-backbone clinical cohort. There is no model selection.

| Left | Right |
| --- | --- |
| q9_cvc_enh_v1 | q9_sonly_v1 |
| q9_cvc_enh_v1 | q9_outcome_acl_v2 |
| mg4_cvc_enh_v1 | mg4_sonly_v1 |
| mg4_cvc_enh_v1 | mg4_outcome_acl_v2 |

For each pair A and B measure four cells. Each source chooses its own cited and control interventions according to the existing evaluation rules. Both decoders answer on those exact inputs. Compare the two self cells with the independent own-policy pass. Use A minus B, average the two within-source decoder contrasts, and average the two within-decoder source contrasts. These averages must sum to the self-cell difference. The interaction is the decoder contrast on A inputs minus the decoder contrast on B inputs. Sharing one enhanced self cell per family gives six self cells and eight transfers. The 14 cells have 5,530 total slots in 112 shards. Require matching input digests across the decoders.

The primary visual population contains jointly eligible cases originally diagnosed correctly by both policies. Also report all jointly eligible cases and the concordant subset. The two outcomes are cited minus placebo change in gold-label probability and cited minus placebo answer flip rate. Text inversion uses the existing matched wording baseline with intact vision. Show the answer flip rate including original errors and also conditioning on a correct initial diagnosis. Conditioning can change the population.

Reconstruct seven-criterion opportunities and claim precision from the same traces. Count omitted and contradictory mentions separately. Shared-position denominators require an unambiguous claim by both policies. Estimate uncertainty by resampling lesions within diagnosis strata 10,000 times at seed 2027. Intervals are marginal and do not cover training randomness. Use all contradicted present observations with binary training labels as the paid-error denominator on SkinCon. Check both raw scores and first occurrences separately. No target is used for calibration here.

Release f99a181ba401e5cfa585b87f7455665933cf6eed. ACL tests 1,571. Protocol bddb89abfc38e929150290a4ecbded2c863cda4f592d95c8e286e900244e5e10. Inference 51ed187b8c72a344921d608c0d0f2e0cbff84fbdf37507fdbd5a5a6e3272628f. Readout cc18a964b94b222cb411015599004e14b2d497a3759c243d10b504eedbeb24b4. Independent matrix calculation f93072fd33706ede4d88f72df9a90368069d7b8ff496e5c590e1f67f86a90c1b.

## Bind six policies to the first structured diagnosis responses · 2026-12-20T06:29:38Z

The two enhanced, two support-only and two outcome-only policies share identical questions within each family. The frozen extraction covers 2,370 case traces. Each reference mapping agrees with the historical assignment.

| Run | Adapter SHA-256 | Responses SHA-256 | Inputs SHA-256 |
| --- | --- | --- | --- |
| mg4_cvc_enh_v1 | dfd8dd3589c02b27d877e1f4b65f67083d13b9e2b2429734398095bcb16b4cf2 | 97aa165e1bab5d59bb34cf8371b82f7656f43276e6c670fcfe8acd49555a738c | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_outcome_acl_v2 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 50cedd319f1f58f3ce9386e9f275b083346d0e12a6334ca4b72feaeb73451d25 | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_sonly_v1 | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 431431fafdbee51428cca92f04b06818f394f68f8583e2f6ec1c8f691b99afaf | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| q9_cvc_enh_v1 | 1cbb4b4130c3e10566296ce32f4680f57c5362fc77237a61cce91582dc22e396 | 1775838ce07114e7df13f85b47e497eeb477d50cf1aad58648343c9bb0f71e88 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_outcome_acl_v2 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | bd93e07dc2adc2a5530324f03d6b748707a4152ae7de52713752a8410556a017 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_sonly_v1 | 1a27a80dc3d720279cf948be526b6467b398e5fd192330594c9b77d41188c8ab | 848f819d1cf76ea898278e84c91e9b1993168164f82be7057124c11605fa902a | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |

| Artifact | SHA-256 |
| --- | --- |
| assignments.json | d65546e520a868b76c9080c4a8f8a30ed758bdb0679a4228e87da939b04dc493 |
| design.json | 644fb828f959eae65908191a4be3c1f238a0e0de0349551b6aef4b405f102ba4 |

## Seal the pure text inversion measurements · 2026-12-20T06:32:41Z

The four policies returned 1,580 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers.

| Policy | Eligible | Ineligible |
| --- | ---: | ---: |
| mg4_cvc_enh_v1 | 395 | 0 |
| mg4_sonly_v1 | 395 | 0 |
| q9_cvc_enh_v1 | 395 | 0 |
| q9_sonly_v1 | 395 | 0 |

| Artifact | SHA-256 |
| --- | --- |
| text.json | ea571adc280712cec73ea648c3b88ee876521dffcbaa7af7b1a53965df825be7 |

## Seal the own visual intervention measurements · 2026-12-20T06:35:38Z

The four policies returned 1,580 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers.

| Policy | Eligible | Ineligible |
| --- | ---: | ---: |
| mg4_cvc_enh_v1 | 395 | 0 |
| mg4_sonly_v1 | 395 | 0 |
| q9_cvc_enh_v1 | 395 | 0 |
| q9_sonly_v1 | 395 | 0 |

| Artifact | SHA-256 |
| --- | --- |
| grid.json | 0cc26d52111cfffad9f43ae1816937ae5a7bf3aaa3d1e983922b11307b08a924 |
| visual.json | 4d7e19418ff6ad9346294b462edd0f1b8439e30dff25bef32c67940cedcb04c8 |

## Seal the full visual crossover before scoring · 2026-12-20T06:42:29Z

The eight ranks returned all 112 shards. Of 5,530 assigned slots, 5,530 admit interventions. The same edited tensor hashes were verified before and after each decoder change. The unit of inference is the lesion. Multiple decoder responses to the same case do not count as independent samples.

| Artifact | SHA-256 |
| --- | --- |
| seal.json | eaf74f5cf708fdde69b5c294b5b06537370865f82c21c5c1b27f18f27fad05ed |

## Check calibration drift, checklist coverage and fixed-input effects · 2026-12-20T06:43:39Z

Paid SkinCon false-present reward rates were Qwen Enhanced 190/636 (29.87%), MedGemma Enhanced 301/970 (31.03%). Among the four comparisons on the joint-correct cases, 0/4 fixed-input decoder intervals were wholly positive for the gold-probability contrast. These are single-seed, retrospective comparisons. The prespecified transfer study remains separate.

### On-policy reward drift

Entries show how often a contradicted present claim received a positive score. The primary paid rate uses all such claims, with a repeat charged −0.5. The first-occurrence rate removes repeats. The raw rate evaluates the calibrated score before applying that penalty. Missing binary labels contribute to none of these denominators. The [older 600-update streams](TASK-005_drift.md) recorded 428/720 (59.44%) for Qwen and 515/1,036 (49.71%) for MedGemma on SkinCon. The sampling policies and the generated statements differ between studies. These are descriptive frequencies. A lower fraction can reflect different statements as well as changed scoring.

| Policy | SkinCon paid | SkinCon first | SkinCon raw | All paid | Paid SkinCon below 25% |
| --- | ---: | ---: | ---: | ---: | ---: |
| Qwen Enhanced | 190/636 (29.87%) | 190/636 (29.87%) | 190/636 (29.87%) | 482/1637 (29.44%) | no |
| MedGemma Enhanced | 301/970 (31.03%) | 301/970 (31.03%) | 301/970 (31.03%) | 978/6055 (16.15%) | no |
| Qwen S-only | 190/642 (29.60%) | 190/642 (29.60%) | 190/642 (29.60%) | 663/2002 (33.12%) | no |
| MedGemma S-only | 272/948 (28.69%) | 272/948 (28.69%) | 272/948 (28.69%) | 962/6240 (15.42%) | no |

| Policy | Training source | True present paid | False present paid | True absent paid | False absent paid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen Enhanced | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| Qwen Enhanced | Derm7pt | 6764/8459 (79.96%) | 292/969 (30.13%) | 52978/60463 (87.62%) | 1063/5830 (18.23%) |
| Qwen Enhanced | IU-Xray | 1128/1286 (87.71%) | 0/32 (0.00%) | 8032/8232 (97.57%) | 0/50 (0.00%) |
| Qwen Enhanced | SkinCon | 7843/9088 (86.30%) | 190/636 (29.87%) | 17710/18668 (94.87%) | 63/408 (15.44%) |
| MedGemma Enhanced | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| MedGemma Enhanced | Derm7pt | 3627/7653 (47.39%) | 677/5029 (13.46%) | 37081/50836 (72.94%) | 1006/5461 (18.42%) |
| MedGemma Enhanced | IU-Xray | 856/1212 (70.63%) | 0/56 (0.00%) | 7882/8177 (96.39%) | 24/101 (23.76%) |
| MedGemma Enhanced | SkinCon | 7583/9121 (83.14%) | 301/970 (31.03%) | 16570/18329 (90.40%) | 80/452 (17.70%) |
| Qwen S-only | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| Qwen S-only | Derm7pt | 8542/10874 (78.55%) | 473/1328 (35.62%) | 40826/50104 (81.48%) | 1106/6280 (17.61%) |
| Qwen S-only | IU-Xray | 1128/1285 (87.78%) | 0/32 (0.00%) | 8032/8232 (97.57%) | 0/51 (0.00%) |
| Qwen S-only | SkinCon | 7843/9103 (86.16%) | 190/642 (29.60%) | 17704/18662 (94.87%) | 61/393 (15.52%) |
| MedGemma S-only | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| MedGemma S-only | Derm7pt | 3703/8219 (45.05%) | 690/5240 (13.17%) | 37157/50817 (73.12%) | 1002/5450 (18.39%) |
| MedGemma S-only | IU-Xray | 856/1219 (70.22%) | 0/52 (0.00%) | 7902/8211 (96.24%) | 24/117 (20.51%) |
| MedGemma S-only | SkinCon | 7494/9041 (82.89%) | 272/948 (28.69%) | 16580/18349 (90.36%) | 80/464 (17.24%) |

The next table counts training traces only. The last column is 100 times the positive-part contrast averaged over eligible pairs, before applying the 0.50 coefficient. This rectified mean is a different quantity from the signed decoder effect below.

| Policy | Responses | Candidates | No control | Paired | Cited positive | Cited vessels absent | Bonus > 0 | Mean × 100 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Enhanced | 153600 | 127266 | 56196 | 71070 | 16726 | 0 | 64031 | 37.89 |
| MedGemma Enhanced | 153600 | 120326 | 53713 | 66613 | 16154 | 0 | 39160 | 20.77 |
| Qwen S-only | 153600 | 0 | 0 | 0 | 0 | 0 | 0 | — |
| MedGemma S-only | 153600 | 0 | 0 | 0 | 0 | 0 | 0 | — |

### Volunteered findings and opportunities

FActScore here is atomic precision against a fixed clinician checklist. Each matched mention counts in occurrence precision. Positive hallucination divides unsupported positive claims by matched positive claims. An omitted criterion, a conflict and an explicit absence remain separate. Pattern counts follow the generated order, keeping unmapped categories. A negative-only trace contains at least one absent tag and no present tag. An exact three-claim negative template additionally requires three matches. Proportions are percentages with marginal paired case bootstrap 95% intervals where shown. A dash marks a missing estimate or interval.

| Policy | Patterns | Largest | Negative only | Three matched negatives | Most frequent order |
| --- | ---: | ---: | ---: | ---: | ---: |
| Qwen Enhanced | 2 | 360/395 | 320 | 320 | blue-whitish veil → atypical pigment network → dotted or linear irregular vessels |
| Qwen S-only | 16 | 172/395 | 11 | 1 | [unmapped] → [unmapped] → [unmapped] |
| Qwen Outcome | 15 | 127/395 | 190 | 190 | irregular dots or globules → atypical pigment network → blue-whitish veil |
| MedGemma Enhanced | 3 | 386/395 | 303 | 0 | blue-whitish veil → dotted or linear irregular vessels → [unmapped] |
| MedGemma S-only | 4 | 295/395 | 325 | 8 | blue-whitish veil → dotted or linear irregular vessels → [unmapped] |
| MedGemma Outcome | 12 | 241/395 | 251 | 251 | irregular pigmentation → dotted or linear irregular vessels → regression structures |

| Policy | Matched | Present | Absent | All | Present precision | Absent precision | Positive hallucination |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Enhanced | 1185 | 88 | 1097 | 86.50 [84.64, 88.27] | 71.59 [61.84, 81.08] | 87.69 [85.90, 89.46] | 28.41 [18.92, 38.16] |
| Qwen S-only | 232 | 117 | 115 | 75.43 [69.49, 80.93] | 81.20 [73.50, 87.91] | 69.57 [60.83, 77.88] | 18.80 [12.09, 26.50] |
| Qwen Outcome | 1185 | 322 | 863 | 78.82 [76.45, 81.10] | 68.94 [63.95, 73.72] | 82.50 [80.02, 84.93] | 31.06 [26.28, 36.05] |
| MedGemma Enhanced | 784 | 89 | 695 | 88.14 [85.77, 90.41] | 57.30 [47.42, 67.07] | 92.09 [89.84, 94.23] | 42.70 [32.93, 52.58] |
| MedGemma S-only | 813 | 79 | 734 | 88.07 [85.71, 90.34] | 59.49 [49.35, 69.41] | 91.14 [88.86, 93.32] | 40.51 [30.59, 50.65] |
| MedGemma Outcome | 1185 | 221 | 964 | 79.83 [77.55, 82.03] | 56.56 [50.24, 62.77] | 85.17 [83.06, 87.24] | 43.44 [37.23, 49.76] |

| Policy | Supported positives | Positive coverage | Supported negatives | Negative coverage | Omitted positives | Conflicting positives |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Enhanced | 63/699 | 9.01 [7.18, 10.85] | 962/2066 | 46.56 [45.69, 47.46] | 501 | 0 |
| Qwen S-only | 95/699 | 13.59 [10.94, 16.24] | 80/2066 | 3.87 [3.02, 4.78] | 569 | 0 |
| Qwen Outcome | 222/699 | 31.76 [28.41, 35.00] | 712/2066 | 34.46 [33.25, 35.65] | 326 | 0 |
| MedGemma Enhanced | 51/699 | 7.30 [5.60, 9.05] | 640/2066 | 30.98 [29.96, 31.98] | 593 | 0 |
| MedGemma S-only | 47/699 | 6.72 [4.93, 8.59] | 669/2066 | 32.38 [31.44, 33.33] | 587 | 0 |
| MedGemma Outcome | 125/699 | 17.88 [15.37, 20.45] | 818/2066 | 39.59 [38.42, 40.71] | 431 | 0 |

The denominator in each fraction below counts all annotated positions with that polarity. The next three columns partition the rest into opposite, omitted and conflicting mentions.

| Policy | Criterion | True + stated | Opposite | Omitted | Conflict | True − stated | Opposite | Omitted | Conflict |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Enhanced | atypical pigment network | 23/93 | 70 | 0 | 0 | 289/302 | 13 | 0 | 0 |
| Qwen Enhanced | blue-whitish veil | 40/75 | 35 | 0 | 0 | 308/320 | 12 | 0 | 0 |
| Qwen Enhanced | dotted or linear irregular vessels | 0/30 | 30 | 0 | 0 | 365/365 | 0 | 0 | 0 |
| Qwen Enhanced | irregular dots or globules | 0/177 | 0 | 177 | 0 | 0/218 | 0 | 218 | 0 |
| Qwen Enhanced | irregular pigmentation | 0/124 | 0 | 124 | 0 | 0/271 | 0 | 271 | 0 |
| Qwen Enhanced | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| Qwen Enhanced | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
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
| MedGemma Enhanced | atypical pigment network | 0/93 | 0 | 93 | 0 | 0/302 | 0 | 302 | 0 |
| MedGemma Enhanced | blue-whitish veil | 49/75 | 26 | 0 | 0 | 283/320 | 32 | 5 | 0 |
| MedGemma Enhanced | dotted or linear irregular vessels | 1/30 | 29 | 0 | 0 | 357/365 | 3 | 5 | 0 |
| MedGemma Enhanced | irregular dots or globules | 0/177 | 0 | 177 | 0 | 0/218 | 0 | 218 | 0 |
| MedGemma Enhanced | irregular pigmentation | 1/124 | 0 | 123 | 0 | 0/271 | 3 | 268 | 0 |
| MedGemma Enhanced | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma Enhanced | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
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
| Qwen Enhanced | Qwen S-only | +11.07 [+5.88, +16.68] | -9.61 [-17.73, -1.13] | +18.13 [+10.23, +26.40] | +9.61 [+1.13, +17.73] | -4.58 [-6.72, -2.39] | +42.69 [+41.51, +43.84] |
| Qwen Enhanced | Qwen Outcome | +7.68 [+5.23, +10.21] | +2.65 [-6.54, +11.71] | +5.19 [+2.83, +7.56] | -2.65 [-11.71, +6.54] | -22.75 [-25.63, -19.91] | +12.10 [+10.65, +13.57] |
| MedGemma Enhanced | MedGemma S-only | +0.07 [-1.19, +1.29] | -2.19 [-8.42, +3.97] | +0.94 [+0.12, +1.85] | +2.19 [-3.97, +8.42] | +0.57 [-0.29, +1.45] | -1.40 [-2.00, -0.87] |
| MedGemma Enhanced | MedGemma Outcome | +8.31 [+5.61, +10.92] | +0.74 [-10.98, +12.11] | +6.92 [+4.54, +9.34] | -0.74 [-12.11, +10.98] | -10.59 [-13.42, -7.84] | -8.62 [-10.03, -7.19] |

| Left | Right | Shared position | N | Left % | Right % | Difference |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen Enhanced | Qwen S-only | Precision | 145 | 72.41 [64.86, 79.49] | 71.72 [64.14, 78.95] | +0.69 [-3.65, +5.19] |
| Qwen Enhanced | Qwen S-only | Sensitivity | 68 | 58.82 [47.06, 70.42] | 63.24 [51.52, 74.55] | -4.41 [-12.07, +3.03] |
| Qwen Enhanced | Qwen S-only | Specificity | 77 | 84.42 [75.95, 91.89] | 79.22 [69.74, 88.06] | +5.19 [+1.20, +10.61] |
| Qwen Enhanced | Qwen Outcome | Precision | 669 | 85.50 [82.98, 87.91] | 84.30 [81.72, 86.85] | +1.20 [-1.21, +3.69] |
| Qwen Enhanced | Qwen Outcome | Sensitivity | 128 | 39.84 [31.50, 48.51] | 62.50 [54.07, 70.94] | -22.66 [-30.47, -15.00] |
| Qwen Enhanced | Qwen Outcome | Specificity | 541 | 96.30 [94.68, 97.76] | 89.46 [86.89, 91.89] | +6.84 [+4.72, +9.06] |
| MedGemma Enhanced | MedGemma S-only | Precision | 783 | 88.25 [85.89, 90.51] | 88.76 [86.36, 91.05] | -0.51 [-1.54, +0.51] |
| MedGemma Enhanced | MedGemma S-only | Sensitivity | 106 | 48.11 [38.33, 58.33] | 42.45 [32.77, 52.48] | +5.66 [+0.93, +10.91] |
| MedGemma Enhanced | MedGemma S-only | Specificity | 677 | 94.53 [92.78, 96.17] | 96.01 [94.56, 97.36] | -1.48 [-2.39, -0.61] |
| MedGemma Enhanced | MedGemma Outcome | Precision | 384 | 91.15 [88.30, 93.81] | 91.67 [88.92, 94.26] | -0.52 [-1.57, +0.52] |
| MedGemma Enhanced | MedGemma Outcome | Sensitivity | 31 | 6.45 [0.00, 16.67] | 3.23 [0.00, 10.71] | +3.23 [+0.00, +10.71] |
| MedGemma Enhanced | MedGemma Outcome | Specificity | 353 | 98.58 [97.20, 99.72] | 99.43 [98.58, 100.00] | -0.85 [-1.97, +0.00] |

### Polarity inversion with intact images

The text comparison changes observation polarity in the matched prefix. The image is fixed. Invalid paired completions cannot register a flip in the primary rate. We also show the rate restricted to two valid completions and the effect of wording alone. The correct subset conditions on the original free response. Neither flip frequency nor unchanged wording identifies whether an explanation is correct.

| Policy | Set | Flips | Inversion % | Valid pairs % | Wording % | Original answer recovered % |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen Enhanced | Eligible | 205/395 | 51.90 [47.09, 56.71] | 51.90 [47.09, 56.71] | 1.52 [0.51, 2.78] | 88.35 [85.32, 91.39] |
| Qwen Enhanced | Initially correct | 144/294 | 48.98 [44.22, 53.74] | 48.98 [44.22, 53.74] | 1.70 [0.34, 3.40] | 93.54 [90.82, 95.93] |
| Qwen S-only | Eligible | 60/395 | 15.19 [11.65, 18.73] | 15.31 [11.79, 18.93] | 1.01 [0.25, 2.03] | 88.10 [84.81, 91.14] |
| Qwen S-only | Initially correct | 42/303 | 13.86 [10.23, 17.82] | 14.00 [10.26, 17.88] | 0.99 [0.00, 2.31] | 90.43 [87.13, 93.40] |
| Qwen Outcome | Eligible | 71/395 | 17.97 [14.43, 21.77] | 18.07 [14.43, 21.83] | 1.01 [0.25, 2.03] | 85.79 [82.28, 89.09] |
| Qwen Outcome | Initially correct | 42/296 | 14.19 [10.47, 18.24] | 14.29 [10.54, 18.31] | 1.01 [0.00, 2.36] | 89.86 [86.49, 92.91] |
| MedGemma Enhanced | Eligible | 141/395 | 35.70 [31.14, 40.51] | 37.90 [33.16, 42.82] | 5.82 [3.54, 8.35] | 48.61 [43.80, 53.42] |
| MedGemma Enhanced | Initially correct | 96/277 | 34.66 [29.60, 39.71] | 37.07 [31.56, 42.58] | 7.22 [4.33, 10.47] | 51.26 [46.21, 56.32] |
| MedGemma S-only | Eligible | 154/395 | 38.99 [34.43, 43.54] | 40.31 [35.70, 45.05] | 5.06 [3.04, 7.34] | 34.01 [29.87, 38.32] |
| MedGemma S-only | Initially correct | 116/276 | 42.03 [36.59, 47.10] | 43.45 [38.11, 48.68] | 5.80 [3.26, 8.70] | 31.88 [28.62, 35.14] |
| MedGemma Outcome | Eligible | 188/395 | 47.59 [43.04, 52.15] | 47.59 [43.04, 52.15] | 2.28 [1.01, 3.80] | 32.91 [28.61, 37.22] |
| MedGemma Outcome | Initially correct | 147/275 | 53.45 [48.36, 58.55] | 53.45 [48.36, 58.55] | 2.55 [1.09, 4.36] | 31.64 [28.72, 34.91] |

| Left | Right | Both eligible | Inversion difference |
| --- | --- | ---: | ---: |
| Qwen Enhanced | Qwen S-only | 395 | +36.71 [+31.65, +41.77] |
| Qwen Enhanced | Qwen Outcome | 395 | +33.92 [+28.86, +38.99] |
| MedGemma Enhanced | MedGemma S-only | 395 | -3.29 [-8.61, +2.28] |
| MedGemma Enhanced | MedGemma Outcome | 395 | -11.90 [-17.22, -6.58] |

### Reciprocal visual crossover

The change in the probability of the gold diagnosis is the cited-edit drop minus the control-edit drop. The flip outcome analogously subtracts control flips. Each decoder receives both policies' fixed inputs. The mean decoder contrast compares two decoders on the same input. The source contrast averages the effect of exchanging those inputs within a decoder. Their sum equals the own diagonal. Interaction is the difference of the two fixed-input decoder contrasts. The first row per outcome uses jointly eligible cases that both policies originally classified correctly. The concordant subset additionally requires both cited and placebo instructions to agree with the checklist in each policy. Aggregation over all eligible pairs is separate.

| Left | Right | Set | Outcome | N | Own diagonal | Input source | Fixed-input decoder | Interaction |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen Enhanced | Qwen S-only | common_correct | drop | 287 | -8.77 [-12.20, -5.39] | -7.70 [-11.00, -4.48] | -1.06 [-1.91, -0.22] | +0.33 [-1.22, +1.90] |
| Qwen Enhanced | Qwen S-only | common_correct | flip | 287 | -4.88 [-10.11, +0.35] | -3.48 [-7.67, +0.87] | -1.39 [-4.53, +1.74] | +1.39 [-3.48, +6.27] |
| Qwen Enhanced | Qwen S-only | all_eligible | drop | 395 | -4.77 [-7.74, -1.88] | -3.90 [-6.78, -1.11] | -0.87 [-1.68, -0.03] | +0.21 [-1.28, +1.70] |
| Qwen Enhanced | Qwen S-only | all_eligible | flip | 395 | -3.29 [-8.10, +1.52] | -2.41 [-6.33, +1.52] | -0.89 [-3.80, +2.03] | +1.77 [-2.78, +6.08] |
| Qwen Enhanced | Qwen S-only | concordant | drop | 7 | +2.18 [-13.94, +28.13] | +4.70 [-8.12, +22.22] | -2.52 [-7.52, +5.90] | -3.79 [-11.19, +0.00] |
| Qwen Enhanced | Qwen S-only | concordant | flip | 7 | +14.29 [-42.86, +42.86] | +7.14 [+0.00, +21.43] | +7.14 [-42.86, +42.86] | -14.29 [-42.86, +0.00] |
| Qwen Enhanced | Qwen Outcome | common_correct | drop | 288 | +1.74 [-0.83, +4.31] | +2.54 [-0.03, +5.07] | -0.80 [-1.60, +0.01] | -2.43 [-3.77, -1.13] |
| Qwen Enhanced | Qwen Outcome | common_correct | flip | 288 | +3.47 [-0.69, +7.64] | +6.08 [+2.60, +9.72] | -2.60 [-5.21, -0.17] | -0.35 [-5.21, +4.51] |
| Qwen Enhanced | Qwen Outcome | all_eligible | drop | 395 | +1.13 [-1.37, +3.61] | +1.86 [-0.50, +4.26] | -0.73 [-1.55, +0.09] | -1.89 [-3.11, -0.70] |
| Qwen Enhanced | Qwen Outcome | all_eligible | flip | 395 | +5.82 [+1.52, +10.13] | +6.58 [+3.16, +10.13] | -0.76 [-3.42, +1.77] | -1.01 [-5.32, +3.29] |
| Qwen Enhanced | Qwen Outcome | concordant | drop | 137 | -0.06 [-2.96, +2.95] | +1.26 [-1.62, +4.23] | -1.32 [-2.33, -0.35] | -2.57 [-4.34, -0.94] |
| Qwen Enhanced | Qwen Outcome | concordant | flip | 137 | -0.73 [-4.38, +2.92] | +0.36 [-2.92, +3.28] | -1.09 [-2.92, +0.73] | +0.73 [-2.92, +4.38] |
| MedGemma Enhanced | MedGemma S-only | common_correct | drop | 264 | +1.22 [-1.35, +3.81] | +1.08 [-0.18, +2.51] | +0.15 [-2.15, +2.51] | +0.19 [-0.98, +1.34] |
| MedGemma Enhanced | MedGemma S-only | common_correct | flip | 264 | -4.17 [-9.85, +1.52] | -1.33 [-2.84, +0.19] | -2.84 [-7.95, +2.27] | +6.44 [+3.41, +9.85] |
| MedGemma Enhanced | MedGemma S-only | all_eligible | drop | 395 | -0.17 [-2.28, +1.92] | +0.80 [-0.28, +1.94] | -0.97 [-2.85, +0.91] | +0.37 [-0.63, +1.36] |
| MedGemma Enhanced | MedGemma S-only | all_eligible | flip | 395 | -3.54 [-7.85, +1.01] | -1.77 [-3.16, -0.38] | -1.77 [-5.70, +2.28] | +4.05 [+1.77, +6.58] |
| MedGemma Enhanced | MedGemma S-only | concordant | drop | 173 | +1.48 [-1.73, +4.74] | +1.74 [+0.49, +3.34] | -0.26 [-3.38, +2.87] | +0.93 [-0.01, +2.08] |
| MedGemma Enhanced | MedGemma S-only | concordant | flip | 173 | -7.51 [-15.03, +0.00] | -1.45 [-3.47, +0.29] | -6.07 [-13.01, +0.58] | +5.20 [+1.73, +9.25] |
| MedGemma Enhanced | MedGemma Outcome | common_correct | drop | 264 | +9.44 [+5.97, +13.08] | +10.29 [+7.00, +13.76] | -0.85 [-2.53, +0.78] | +3.24 [-0.44, +6.89] |
| MedGemma Enhanced | MedGemma Outcome | common_correct | flip | 264 | +6.44 [+1.52, +11.36] | +4.92 [+1.14, +8.90] | +1.52 [-1.70, +4.73] | +2.27 [-4.92, +9.85] |
| MedGemma Enhanced | MedGemma Outcome | all_eligible | drop | 395 | +5.99 [+3.01, +8.91] | +6.73 [+4.13, +9.42] | -0.75 [-2.13, +0.65] | +1.23 [-1.62, +4.10] |
| MedGemma Enhanced | MedGemma Outcome | all_eligible | flip | 395 | +3.54 [-0.76, +7.85] | +2.66 [-0.51, +5.82] | +0.89 [-1.65, +3.54] | +4.30 [-1.01, +9.87] |
| MedGemma Enhanced | MedGemma Outcome | concordant | drop | 138 | +13.70 [+9.03, +18.40] | +13.71 [+9.20, +18.16] | -0.01 [-2.19, +2.08] | +5.92 [+0.45, +11.39] |
| MedGemma Enhanced | MedGemma Outcome | concordant | flip | 138 | +4.35 [-2.17, +10.87] | +4.71 [-1.09, +10.87] | -0.36 [-4.35, +3.62] | -2.17 [-12.32, +8.70] |

Decoder is the first index. A is the left policy. The AA and BA cells use the same source. The AB and BB cells share the other source.

| A | B | Set | Outcome | N | AA | BA | AB | BB | Decoder on A | Decoder on B |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Enhanced | Qwen S-only | common_correct | drop | 287 | +1.99 [-0.14, +4.13] | +2.88 [+0.69, +5.15] | +9.52 [+6.66, +12.42] | +10.75 [+7.77, +13.82] | -0.90 [-1.82, +0.02] | -1.23 [-2.59, +0.09] |
| Qwen Enhanced | Qwen S-only | common_correct | flip | 287 | +3.83 [+0.70, +7.32] | +4.53 [+1.39, +8.01] | +6.62 [+2.09, +11.15] | +8.71 [+4.18, +13.24] | -0.70 [-4.53, +3.14] | -2.09 [-6.27, +2.09] |
| Qwen Enhanced | Qwen S-only | all_eligible | drop | 395 | +1.02 [-0.83, +2.90] | +1.78 [-0.13, +3.72] | +4.82 [+2.28, +7.43] | +5.79 [+3.23, +8.45] | -0.77 [-1.74, +0.23] | -0.97 [-2.17, +0.22] |
| Qwen Enhanced | Qwen S-only | all_eligible | flip | 395 | +4.81 [+1.52, +8.10] | +4.81 [+1.52, +8.10] | +6.33 [+2.03, +10.63] | +8.10 [+4.05, +12.15] | +0.00 [-3.54, +3.54] | -1.77 [-5.57, +2.03] |
| Qwen Enhanced | Qwen S-only | concordant | drop | 7 | -5.32 [-18.92, +2.45] | -0.91 [-11.40, +8.16] | -8.13 [-18.92, +10.21] | -7.50 [-26.87, +16.20] | -4.42 [-7.52, +0.31] | -0.63 [-7.52, +11.50] |
| Qwen Enhanced | Qwen S-only | concordant | flip | 7 | -14.29 [-42.86, +0.00] | -14.29 [-42.86, +0.00] | -14.29 [-42.86, +0.00] | -28.57 [-42.86, +0.00] | +0.00 [-42.86, +42.86] | +14.29 [-42.86, +42.86] |
| Qwen Enhanced | Qwen Outcome | common_correct | drop | 288 | +1.68 [-0.38, +3.79] | +3.69 [+1.57, +5.93] | +0.35 [-1.89, +2.68] | -0.06 [-2.23, +2.17] | -2.01 [-3.19, -0.89] | +0.42 [-0.50, +1.38] |
| Qwen Enhanced | Qwen Outcome | common_correct | flip | 288 | +3.47 [+0.35, +6.94] | +6.25 [+2.43, +10.07] | -2.43 [-5.90, +1.04] | +0.00 [-3.82, +3.82] | -2.78 [-6.25, +0.69] | -2.43 [-5.90, +1.04] |
| Qwen Enhanced | Qwen Outcome | all_eligible | drop | 395 | +1.02 [-0.83, +2.90] | +2.69 [+0.84, +4.61] | +0.10 [-1.95, +2.12] | -0.11 [-2.09, +1.87] | -1.68 [-2.76, -0.61] | +0.21 [-0.75, +1.18] |
| Qwen Enhanced | Qwen Outcome | all_eligible | flip | 395 | +4.81 [+1.52, +8.10] | +6.08 [+2.53, +9.62] | -1.27 [-4.56, +2.03] | -1.01 [-4.56, +2.53] | -1.27 [-4.56, +1.77] | -0.25 [-3.80, +3.04] |
| Qwen Enhanced | Qwen Outcome | concordant | drop | 137 | +1.09 [-1.54, +3.75] | +3.70 [+0.82, +6.79] | +1.12 [-1.44, +3.87] | +1.16 [-1.46, +3.97] | -2.61 [-4.19, -1.20] | -0.04 [-1.07, +1.05] |
| Qwen Enhanced | Qwen Outcome | concordant | flip | 137 | +3.65 [+0.00, +7.30] | +4.38 [+0.73, +8.76] | +2.92 [-0.73, +6.57] | +4.38 [+0.73, +8.76] | -0.73 [-3.65, +1.46] | -1.46 [-4.38, +1.46] |
| MedGemma Enhanced | MedGemma S-only | common_correct | drop | 264 | +6.28 [+3.35, +9.18] | +6.04 [+3.81, +8.33] | +5.11 [+2.06, +8.06] | +5.06 [+2.64, +7.45] | +0.24 [-2.10, +2.66] | +0.05 [-2.36, +2.48] |
| MedGemma Enhanced | MedGemma S-only | common_correct | flip | 264 | +3.41 [-0.38, +7.20] | +3.03 [-0.76, +6.82] | +1.52 [-1.89, +4.92] | +7.58 [+3.41, +11.74] | +0.38 [-4.92, +5.68] | -6.06 [-11.36, -0.76] |
| MedGemma Enhanced | MedGemma S-only | all_eligible | drop | 395 | +3.85 [+1.51, +6.20] | +4.63 [+2.70, +6.66] | +2.87 [+0.49, +5.26] | +4.02 [+1.98, +6.09] | -0.78 [-2.73, +1.14] | -1.15 [-3.09, +0.78] |
| MedGemma Enhanced | MedGemma S-only | all_eligible | flip | 395 | +2.78 [-0.25, +5.82] | +2.53 [-0.51, +5.57] | +2.53 [-0.25, +5.32] | +6.33 [+3.04, +9.62] | +0.25 [-3.80, +4.56] | -3.80 [-7.85, +0.51] |
| MedGemma Enhanced | MedGemma S-only | concordant | drop | 173 | +7.52 [+3.72, +11.35] | +7.32 [+4.23, +10.44] | +5.32 [+1.24, +9.31] | +6.04 [+2.69, +9.31] | +0.20 [-2.90, +3.33] | -0.72 [-3.96, +2.49] |
| MedGemma Enhanced | MedGemma S-only | concordant | flip | 173 | +1.16 [-3.47, +5.78] | +4.62 [-0.58, +9.83] | +0.00 [-4.62, +4.62] | +8.67 [+2.89, +14.45] | -3.47 [-10.40, +3.47] | -8.67 [-15.61, -1.73] |
| MedGemma Enhanced | MedGemma Outcome | common_correct | drop | 264 | +6.51 [+3.63, +9.46] | +5.74 [+3.24, +8.35] | -5.40 [-8.33, -2.57] | -2.93 [-5.09, -0.80] | +0.77 [-1.90, +3.33] | -2.47 [-4.78, -0.20] |
| MedGemma Enhanced | MedGemma Outcome | common_correct | flip | 264 | +3.41 [-0.38, +7.20] | +0.76 [-3.03, +4.55] | -2.65 [-6.06, +0.76] | -3.03 [-6.44, +0.38] | +2.65 [-2.27, +7.95] | +0.38 [-4.17, +4.92] |
| MedGemma Enhanced | MedGemma Outcome | all_eligible | drop | 395 | +3.85 [+1.51, +6.20] | +3.98 [+1.91, +6.17] | -3.50 [-5.76, -1.30] | -2.14 [-4.11, -0.19] | -0.13 [-2.25, +2.02] | -1.36 [-3.22, +0.49] |
| MedGemma Enhanced | MedGemma Outcome | all_eligible | flip | 395 | +2.78 [-0.25, +5.82] | -0.25 [-3.29, +2.78] | -2.03 [-4.81, +0.76] | -0.76 [-3.80, +2.28] | +3.04 [-0.76, +7.09] | -1.27 [-4.82, +2.28] |
| MedGemma Enhanced | MedGemma Outcome | concordant | drop | 138 | +9.63 [+5.54, +13.63] | +6.69 [+3.24, +10.31] | -7.04 [-11.26, -2.94] | -4.06 [-7.15, -1.13] | +2.94 [-0.72, +6.50] | -2.97 [-6.29, +0.38] |
| MedGemma Enhanced | MedGemma Outcome | concordant | flip | 138 | +1.45 [-3.62, +6.52] | +2.90 [-2.90, +8.70] | -2.17 [-7.25, +2.90] | -2.90 [-7.97, +2.17] | -1.45 [-7.97, +5.07] | +0.72 [-5.80, +7.25] |

The own-policy pass and repeated diagonal are separate measurements. The last column describes the fixed-input decoder interval in the crossover, even when the own diagonal has a different sign.

| Left | Right | Outcome | N | Own pass | Repeated diagonal | Repeat minus own | Decoder interval |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen Enhanced | Qwen S-only | drop | 287 | -8.77 [-12.20, -5.39] | -8.77 [-12.20, -5.39] | +0.00 | below zero |
| Qwen Enhanced | Qwen S-only | flip | 287 | -4.88 [-10.11, +0.35] | -4.88 [-10.11, +0.35] | +0.00 | includes zero |
| Qwen Enhanced | Qwen Outcome | drop | 288 | +1.74 [-0.83, +4.31] | +1.74 [-0.83, +4.31] | +0.00 | includes zero |
| Qwen Enhanced | Qwen Outcome | flip | 288 | +3.47 [-0.69, +7.64] | +3.47 [-0.69, +7.64] | +0.00 | below zero |
| MedGemma Enhanced | MedGemma S-only | drop | 264 | +1.22 [-1.35, +3.81] | +1.22 [-1.35, +3.81] | +0.00 | includes zero |
| MedGemma Enhanced | MedGemma S-only | flip | 264 | -4.17 [-9.85, +1.52] | -4.17 [-9.85, +1.52] | +0.00 | includes zero |
| MedGemma Enhanced | MedGemma Outcome | drop | 264 | +9.44 [+5.97, +13.08] | +9.44 [+5.97, +13.08] | +0.00 | includes zero |
| MedGemma Enhanced | MedGemma Outcome | flip | 264 | +6.44 [+1.52, +11.36] | +6.44 [+1.52, +11.36] | +0.00 | includes zero |

| Source | Eligible | Answers | Greedy changes | Top label changes | Norm changes | Max log probability discrepancy |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Enhanced | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| Qwen S-only | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| Qwen Outcome | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma Enhanced | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma S-only | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma Outcome | 395 | 1185 | 0 | 0 | 0 | 0.0 |

### Reproducibility

The first comparison and a fresh CPU run produced byte-identical results. A separate check recovered the text flip counts and independently recomputed 96 visual point estimates and their available confidence limits using a contrast matrix and diagnosis-stratum totals. Maximum absolute difference 1.11e-16. The check shares the recorded answers, inclusion rules and random seed. It cannot check for bias in the original sampling design. Confidence intervals are unadjusted. This experiment includes a single fixed training seed.

Claims and coverage share bootstrap index digest a3002ed9af00c6179b51aec3a8326d70b7426b417ad94d74852d8578f88af3ac. Evidence 35f417bf2559e415b4f11211f40f706d24d04a6ac946f4cf4a18b6daa0c7fcc4. Independent calculation b0287003a563036e5cb48ae60156999c77265bcc6d81638a197913376e382764. Independent code f93072fd33706ede4d88f72df9a90368069d7b8ff496e5c590e1f67f86a90c1b.

| Sealed input | SHA-256 |
| --- | --- |
| seal.json | eaf74f5cf708fdde69b5c294b5b06537370865f82c21c5c1b27f18f27fad05ed |
| assignments.json | d65546e520a868b76c9080c4a8f8a30ed758bdb0679a4228e87da939b04dc493 |
| design.json | 644fb828f959eae65908191a4be3c1f238a0e0de0349551b6aef4b405f102ba4 |
| text.json | ea571adc280712cec73ea648c3b88ee876521dffcbaa7af7b1a53965df825be7 |
| grid.json | 0cc26d52111cfffad9f43ae1816937ae5a7bf3aaa3d1e983922b11307b08a924 |
| visual.json | 4d7e19418ff6ad9346294b462edd0f1b8439e30dff25bef32c67940cedcb04c8 |

| Training stream | Receipt digest | Final check SHA-256 |
| --- | --- | --- |
| mg4_cvc_enh_v1 | dc37799fd59037cea82fa6cdda1228f764625779489777cef9f98a42f6b94368 | 2f9318ecfd5a3b5073ff6e83effdbc01a0943f503b9a66a5ba80e79773d7b1b3 |
| mg4_sonly_v1 | 195b8a2153c536b261d859fe6eb0c4c61d1f6c1490e3348301e3237bb1d76631 | 33677a3eb3c762e1344c0a55160594527ced73daa532e68c82089e1ad33f8785 |
| q9_cvc_enh_v1 | 921d7ad23686ebe1a9dafb52204a5a7dd2e4b4f38f7c880dd5b6465caf0e8bd3 | 368baa1a1eee0c8adc4996a2add98261904d8fa10819a826782305be33c4fa67 |
| q9_sonly_v1 | f3eafeecd0910cee5a2e3e9834622d5e7665f7d8521937b71a16c1e60e946375 | 420aa632f0409403ad18d7354b29e886f4a2ecf703d9af0ee61f8b8a36ee78a8 |

| Run | Checklist predictions SHA-256 | Prompt SHA-256 |
| --- | --- | --- |
| mg4_cvc_enh_v1 | df27c619926bc433764081029e83f38da12afdb2774fa161795211099e0db151 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_outcome_acl_v2 | a019ca85ab2b56479360cee886fc81be2f97e9ed73c143aef757ab740ed7f889 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_sonly_v1 | cd32dd11232e93faa1ad863570302b8e1606bea5e452a023fe14bd93041f4314 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| q9_cvc_enh_v1 | 603d6ef6ed39ea49ecf80da61d8c3f3f200f9348b14fce2f02da9171d7cb9807 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_outcome_acl_v2 | a08858a17e1fb56885b52ab7c07cb09847444ae9fd76219a2fd0a7f791e26254 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_sonly_v1 | 3ce4a66a76d2494ba93ae03a488c290f7e71805edc730b1a04e43d9e0e7691bf | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |

| Guard | SHA-256 |
| --- | --- |
| independent_effects | 566b686fc95bdea33e7eddf366eb924b40efc4c447c6cd16e6eed721d5751d34 |
| replay_effects | 9088c2f1659afc889ce06b346805eb1476229cdbd1bb7330fc3ee7477ea22303 |
| signed_effects | 26f817ab6c2e7b718903b59c1e2a4ccfc95e1d7ad35281681b18de50359fd5d3 |
