# TASK-017 · Sign train-only calibration and record the false-reward tradeoff

## Sign train-only calibration and record the false-reward tradeoff · 2026-12-20T07:26:48Z

The two 78,012-query training caches reproduced the strict fits. Only the MedGemma Derm7pt present cell needed a lower cutoff. Its mean supported first credit rose from 0.013937 to 0.265912. The positive-reward rate for contradicted first claims rose from 18.176% to 59.727%, exceeding the earlier 25% limit. This tradeoff follows the prespecified viability rule. It is a training calibration statistic, distinct from a clinical false-positive rate. No other cell changed.

The original objective penalizes distance from 0.4 in the uniform and first views and disagreement between polarities. Each 0.125 decrement reoptimizes the failing temperature over 48 values with the already viable opposite cell held fixed. All other settings and cached training scores are frozen. Global denotes the pooled fallback. Paid includes duplicate penalties. No evaluation labels contributed to this decision. All 38 focused calibration checks passed under guard 36bf844e273b03fca947b2fbf12d165ffb7cb3e924910cf199cb31764c0df45c. Revision 5c2a8bb7851f43a08b0d2dbaba975312b01ddba4.

| Backbone | Training source | Claim | Delta | Tau | Supported first mean | Supported uniform mean | False positive reward uniform % | All % | First % | Paid % |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | present | 0.0 | 0.125 | 0.474798 | 0.018039 | 0.940 | 23.850 | 23.850 | 23.850 |
| q9 | Derm7pt | absent | 0.375 | 6.0 | 0.367646 | 0.311778 | 8.651 | 24.071 | 24.071 | 24.071 |
| q9 | SkinCon | present | 1.0 | 1.5 | 0.553703 | 0.415821 | 2.312 | 23.544 | 23.544 | 23.544 |
| q9 | SkinCon | absent | 0.0 | 6.0 | 0.616255 | 0.552822 | 4.438 | 22.892 | 22.892 | 22.892 |
| q9 | IU-Xray | present | 1.25 | 3.125 | 0.417329 | 0.391551 | 0.000 | 0.000 | 0.000 | 0.000 |
| q9 | IU-Xray | absent | 2.75 | 6.0 | 0.410160 | 0.405568 | 0.000 | 0.000 | 0.000 | 0.000 |
| q9 | global | present | 0.25 | 2.125 | 0.378883 | 0.492912 | 4.733 | 24.808 | 24.808 | 24.808 |
| q9 | global | absent | 0.375 | 6.0 | 0.442729 | 0.512414 | 3.746 | 23.963 | 23.963 | 23.963 |
| mg4 | Derm7pt | present | 0.125 | 2.0 | 0.265912 | -0.095444 | 4.975 | 59.410 | 59.727 | 59.322 |
| mg4 | Derm7pt | absent | 1.625 | 4.25 | 0.223977 | 0.050022 | 5.709 | 17.220 | 16.231 | 14.946 |
| mg4 | SkinCon | present | 1.625 | 2.625 | 0.454685 | 0.318750 | 2.585 | 24.705 | 24.705 | 24.705 |
| mg4 | SkinCon | absent | 1.375 | 6.0 | 0.441662 | 0.348308 | 3.211 | 21.164 | 21.164 | 21.164 |
| mg4 | IU-Xray | present | 2.25 | 0.375 | 0.437788 | 0.320083 | 0.000 | 0.000 | 0.000 | 0.000 |
| mg4 | IU-Xray | absent | 3.25 | 4.75 | 0.396902 | 0.388920 | 1.600 | 21.239 | 21.239 | 21.239 |
| mg4 | global | present | 0.875 | 2.375 | 0.373447 | 0.424576 | 4.304 | 18.848 | 18.943 | 18.848 |
| mg4 | global | absent | 1.625 | 3.75 | 0.372368 | 0.424079 | 3.138 | 17.937 | 17.078 | 15.819 |

### Conditional refits

| Backbone | Training source | Claim | Delta | Tau | Supported first mean | Supported uniform mean | False positive reward uniform % | All % | First % | Paid % |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4 | Derm7pt | present | 0.625 | 6.0 | 0.013937 | -0.127426 | 1.216 | 18.053 | 18.176 | 18.053 |
| mg4 | Derm7pt | present | 0.5 | 6.0 | 0.034558 | -0.107606 | 2.156 | 32.979 | 33.175 | 32.950 |
| mg4 | Derm7pt | present | 0.375 | 6.0 | 0.055150 | -0.087708 | 3.261 | 48.171 | 48.441 | 48.112 |
| mg4 | Derm7pt | present | 0.25 | 5.625 | 0.080634 | -0.071644 | 4.367 | 56.254 | 56.549 | 56.165 |
| mg4 | Derm7pt | present | 0.125 | 2.0 | 0.265912 | -0.095444 | 4.975 | 59.410 | 59.727 | 59.322 |

| Backbone | Recipe SHA-256 | Previous recipe | Support cache | Fit certificate | Guard |
| --- | ---: | ---: | ---: | ---: | ---: |
| q9 | 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f | 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f | f76a9d65ed16e63b353f1d8cbac839c42d7e40b87f0d0c9b3a1cf3b014e91f4f | ccbd4ba409a5776f07210af7b5e30cbad4ad07988c2b46d84ce4bdc302fe79e0 | 7404e95dd632f57344a38c2e8f7bba51cca646adaf4e87f189ac1a1f094d88bf |
| mg4 | cd782a93824ed3ab2d91f7723201f23e8688dc0014c983b6a868c77e868b08c6 | b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d | a4f4c6e92d4cd85249c4e7d20df69829cc3ccb4220b3db102dfc6ee90f52b604 | 68077ae19f38806372751b8f854b723b236e02eb5990689172f598ca98d8c272 | f1f8d194fb26594143e481644f36bcc9d982f90d8a09fb9d8c10eeb3dd25069f |

## Verify six launch configurations and decoder gradients · 2026-12-20T07:28:49Z

The CPU suite passed 120 focused checks, including an independent reconstruction of the binding loss, signed gradient directions, the detached intact score, frozen edits, duplicate weights and zero-pair rank participation. All 600 prompt batches on each backbone match both historical controls. Each run uses 19,200 prompt groups and 153,600 responses.

| Run | Seed | Scalar | Binding | SFT SHA-256 | Recipe SHA-256 |
| --- | ---: | ---: | ---: | ---: | ---: |
| q9_cfbind_v1 | 2027 | 0.0 | 0.15 | 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f |
| mg4_cfbind_v1 | 2027 | 0.0 | 0.15 | 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | cd782a93824ed3ab2d91f7723201f23e8688dc0014c983b6a868c77e868b08c6 |
| q9_cfbind_hybrid_v1 | 2027 | 0.1 | 0.15 | 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f |
| mg4_cfbind_hybrid_v1 | 2027 | 0.1 | 0.15 | 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | cd782a93824ed3ab2d91f7723201f23e8688dc0014c983b6a868c77e868b08c6 |
| q9_cvc_enh_f015_v1 | 2027 | 0.15 | 0.0 | 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f |
| mg4_cvc_enh_f015_v1 | 2027 | 0.15 | 0.0 | 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | cd782a93824ed3ab2d91f7723201f23e8688dc0014c983b6a868c77e868b08c6 |

### Optimizer and checks

The training path batches up to four pairs under a fixed gold prefix, sums the labelled token log probabilities at temperature one and differentiates both edited views. The anchor is the detached intact score. A repeated pair contributes once per sampled rollout. Local auxiliary sums are scaled by the four ranks and eight accumulation slots divided by the global pair count, compensating for both reductions. All ranks run the same number of auxiliary passes. Padding uses a zero-weight policy graph. Only the last ordinary microbatch advances the optimizer. Scalar controls compute diagnostics from frozen comparisons.

The CPU audit replays the mean loss, signed margin, active hinge fraction, mean squared placebo drift, pair count and combined objective from the rank receipts, requiring bitwise agreement. A one-bit perturbation of each logged statistic fails the audit. The synthetic two-pair gradient check gives cited gradients [1, 0], placebo gradients [−0.75, −0.5] and no intact gradient. At each save the audit also reconstructs the BF16 adapter from FP32 master weights and checks the optimizer, RNG states and pending queues.

Code 003fb1209d5004cc7631ce9937c6dbd8a827cd8c. Design d1014b9746e35b7cfa6fa0a0d5ed1da7b1f139d055c155d233b6645c16d6787e. Ordered draws 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Schedule 4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be. Design guard c3fe417a16d7b4d013d565f3ef2927770bcee290f91591d76ae5919f52fb392f. Focused test guard 966475d8bc3fcd026e5cd69ba3ac26a8b53829acd209d60fdd2f62ddd16b3462. Focused log 8f81ace1b74cf4c59abbfe18440c2def546168cfdcbe73c77b48128e0b78b2e2.

| Cohort | Passed | Test log SHA-256 |
| --- | ---: | ---: |
| derm7pt_acl_v1 | 1707 | 4ebe0e2fd4cb976587b457226524b91100b6453ab39ab46f701659b7ab82d83d |
| derm7pt_v1 | 1706 | ca908123b440444a27d52eff17701409f40bafb8b745aa11fa1a233cf0cb7759 |
| train_filtered_v1 | 1706 | d0a3543518e79e862a5ab10d9691ddd01ab4f23a7d4445227b571e2d24867d03 |
| original | 1706 | d0a3543518e79e862a5ab10d9691ddd01ab4f23a7d4445227b571e2d24867d03 |

## Start q9_cfbind_v1 · 2026-12-20T07:29:21Z

The 70-hour guard registered q9_cfbind_v1 at 2026-12-20T07:29:19.204199+00:00 with registered training source 003fb1209d5004cc7631ce9937c6dbd8a827cd8c. The launch revision is 003fb1209d5004cc7631ce9937c6dbd8a827cd8c. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.15. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f.

## q9_cfbind_v1 step=3 elapsed=0.054h · 2026-12-20T07:33:14Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 80.99%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,339 tokens. Mean update time was 18.73 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter f6179f4c4a175fea45c8c043a378f27057ddaf7dca703202f50516c4d9bfc911. Snapshot c424882c5ae277c306debfc0e6acf1bcadbd1f59bc5c46df83140b400a9f08fd across 17 files. Audit 1b1cd26c6c1203a2d5bae3308e5f78c88f26eb3bf2644b0e3ac57b83a67370f8. Signed rank receipts 268694ed389d6f53ae2afa4ef6371e423f75821cd505d418d213fa3cd318d172.

The independent receipt calculation verified 1,269 directed observations, 0 duplicate penalties, 48 attenuated responses and 322 cited and placebo comparisons. Positive unscaled contrasts occurred on 289 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.237653, mean placebo minus cited log probability 1.027905, active fraction 0.503823, and mean squared placebo drift 0.054600. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## Register clinical estimates and 32 paired policy contrasts · 2026-12-20T07:34:34Z

Each new policy will be measured on the seven locked clinical panels. Each response is scored at its first answer. We report the raw and structured prompts and the separate structured closed-label retry. Structured first answers are primary on these retrospective panels. The prior [clinical protocol](TASK-013_clinical_protocol.md) defines cluster resampling, handling of invalid responses and stratification. Every signed difference below is left minus right, with a marginal 95% percentile interval from 10,000 paired draws at seed 2027. No contrast changes the deployed model or the final paper tables. The historical policies are internal references. For the two direct contrasts we subtract the new scalar arm from the binding arm, holding the calibration, training seed and ontology rule fixed.

| Left | Right |
| --- | --- |
| q9_cfbind_v1 | q9_outcome_acl_v2 |
| q9_cfbind_v1 | q9_sonly_v1 |
| q9_cfbind_v1 | q9_cvc_enh_v1 |
| q9_cfbind_v1 | q9_cvc_acl_v4 |
| q9_cfbind_v1 | q9_steplabel_acl_v4 |
| mg4_cfbind_v1 | mg4_outcome_acl_v2 |
| mg4_cfbind_v1 | mg4_sonly_v1 |
| mg4_cfbind_v1 | mg4_cvc_enh_v1 |
| mg4_cfbind_v1 | mg4_cvc_acl_v4 |
| mg4_cfbind_v1 | mg4_steplabel_acl_v4 |
| q9_cfbind_hybrid_v1 | q9_outcome_acl_v2 |
| q9_cfbind_hybrid_v1 | q9_sonly_v1 |
| q9_cfbind_hybrid_v1 | q9_cvc_enh_v1 |
| q9_cfbind_hybrid_v1 | q9_cvc_acl_v4 |
| q9_cfbind_hybrid_v1 | q9_steplabel_acl_v4 |
| mg4_cfbind_hybrid_v1 | mg4_outcome_acl_v2 |
| mg4_cfbind_hybrid_v1 | mg4_sonly_v1 |
| mg4_cfbind_hybrid_v1 | mg4_cvc_enh_v1 |
| mg4_cfbind_hybrid_v1 | mg4_cvc_acl_v4 |
| mg4_cfbind_hybrid_v1 | mg4_steplabel_acl_v4 |
| q9_cvc_enh_f015_v1 | q9_outcome_acl_v2 |
| q9_cvc_enh_f015_v1 | q9_sonly_v1 |
| q9_cvc_enh_f015_v1 | q9_cvc_enh_v1 |
| q9_cvc_enh_f015_v1 | q9_cvc_acl_v4 |
| q9_cvc_enh_f015_v1 | q9_steplabel_acl_v4 |
| q9_cfbind_v1 | q9_cvc_enh_f015_v1 |
| mg4_cvc_enh_f015_v1 | mg4_outcome_acl_v2 |
| mg4_cvc_enh_f015_v1 | mg4_sonly_v1 |
| mg4_cvc_enh_f015_v1 | mg4_cvc_enh_v1 |
| mg4_cvc_enh_f015_v1 | mg4_cvc_acl_v4 |
| mg4_cvc_enh_f015_v1 | mg4_steplabel_acl_v4 |
| mg4_cfbind_v1 | mg4_cvc_enh_f015_v1 |

### Locked historical endpoints

| Run | Base revision and adapter SHA-256 |
| --- | --- |
| mg4_cvc_acl_v4 | 290cda5eeccbee130f987c4ad74a59ae6f196408+25b624cc2f29b9fc57da8cdf0e6150b2f877fa4164d4f28bebd520c319be43ad |
| mg4_cvc_enh_v1 | 290cda5eeccbee130f987c4ad74a59ae6f196408+dfd8dd3589c02b27d877e1f4b65f67083d13b9e2b2429734398095bcb16b4cf2 |
| mg4_outcome_acl_v2 | 290cda5eeccbee130f987c4ad74a59ae6f196408+567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 |
| mg4_sonly_v1 | 290cda5eeccbee130f987c4ad74a59ae6f196408+19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b |
| mg4_steplabel_acl_v4 | 290cda5eeccbee130f987c4ad74a59ae6f196408+f3eef2831968991eafa6fe6312cbb1b3a11c8d14ea8f9d9707970b490d105d4a |
| q9_cvc_acl_v4 | c202236235762e1c871ad0ccb60c8ee5ba337b9a+e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77 |
| q9_cvc_enh_v1 | c202236235762e1c871ad0ccb60c8ee5ba337b9a+1cbb4b4130c3e10566296ce32f4680f57c5362fc77237a61cce91582dc22e396 |
| q9_outcome_acl_v2 | c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e |
| q9_sonly_v1 | c202236235762e1c871ad0ccb60c8ee5ba337b9a+1a27a80dc3d720279cf948be526b6467b398e5fd192330594c9b77d41188c8ab |
| q9_steplabel_acl_v4 | c202236235762e1c871ad0ccb60c8ee5ba337b9a+c04272f65857d128f47927f0d4cf9e185ca853801accdaf672cc8212ef99e4d0 |

Clinical release 5b91472d923e1a68a22f846244d8e03244d6f4be. Regression checks passed 1,717 times for the ACL cohort. Evaluator a1fc0befc6264ca6b8d7f42dff12f8afaf9dc88c44dd04c9c6614482c74dcb5a. Primary scoring 778a95a5202dc034db419985c0a60dfd340940306633765b0241a2556df1955f. Paired inference f9d540cec487ddb0acd33761d681ad2e0ffba03e05d1e70ccaad15e05bb7640c.

## q9_cfbind_v1 step=114 elapsed=0.529h · 2026-12-20T08:01:43Z

Verified 114 optimizer updates and 29,184 sampled responses. Mean training accuracy was 77.70%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,732,473 tokens. Mean update time was 15.46 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 88cf86b1c55f7e65f73bedf99377239092a8dc5f406c95baf652a8a396063adb. Adapter 81994918af7bfa1a619a868bddba95e3f47f13b48d2963ed2f56ea1bc9952726. Snapshot 9b51dc32085c4c78a351f0ab6d6bd5529df5548c1f47765a457e6cda39fb6bef across 17 files. Audit 9ca1fa94114a6250450f2ad28403c27fab56898446b566bcc717cbdb41a32c08. Signed rank receipts feca0101d3d40b6413889b1e2b290bbbd4dc3c0c2a92f39b126dac8a62cbc7d7.

The independent receipt calculation verified 47,102 directed observations, 5 duplicate penalties, 1,756 attenuated responses and 12,251 cited and placebo comparisons. Positive unscaled contrasts occurred on 11,073 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.151287, mean placebo minus cited log probability 1.350257, active fraction 0.313312, and mean squared placebo drift 0.028641. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## q9_cfbind_v1 step=200 elapsed=0.892h · 2026-12-20T08:23:37Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 78.18%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,043,782 tokens. Mean update time was 15.35 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter d84ff25e945558f6446a027724b0511e62feda3ff53a09091135d1cbd761fb33. Snapshot 0e65a862e458fac05289c40c8adb8b86915739bc3e9b6f65fbd632e2f409bdba across 17 files. Audit 7f0b4e6abe4f6f155422257f4907795f8bca3d018dd0b69f95d52c18d52ea013. Signed rank receipts b236275ba5836de489cf7d2d79a8e9aa2cd981d1147ce2ca5e0d4459a0dfc870.

The independent receipt calculation verified 82,786 directed observations, 13 duplicate penalties, 2,849 attenuated responses and 21,726 cited and placebo comparisons. Positive unscaled contrasts occurred on 19,866 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.136106, mean placebo minus cited log probability 1.394632, active fraction 0.276391, and mean squared placebo drift 0.030303. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## q9_cfbind_v1 step=200 elapsed=0.892h · 2026-12-20T08:53:49Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 78.18%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,043,782 tokens. Mean update time was 15.35 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter d84ff25e945558f6446a027724b0511e62feda3ff53a09091135d1cbd761fb33. Snapshot 0e65a862e458fac05289c40c8adb8b86915739bc3e9b6f65fbd632e2f409bdba across 17 files. Audit 7f0b4e6abe4f6f155422257f4907795f8bca3d018dd0b69f95d52c18d52ea013. Signed rank receipts b236275ba5836de489cf7d2d79a8e9aa2cd981d1147ce2ca5e0d4459a0dfc870.

The independent receipt calculation verified 82,786 directed observations, 13 duplicate penalties, 2,849 attenuated responses and 21,726 cited and placebo comparisons. Positive unscaled contrasts occurred on 19,866 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.136106, mean placebo minus cited log probability 1.394632, active fraction 0.276391, and mean squared placebo drift 0.030303. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## q9_cfbind_v1 step=294 elapsed=1.377h · 2026-12-20T09:23:40Z

Verified 294 optimizer updates and 75,264 sampled responses. Mean training accuracy was 78.49%, with 3 invalid traces and 0 at the token limit. The ranks generated 4,491,628 tokens. Mean update time was 15.74 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 8a7b82b265b92bdfcdd4c54ccfa9f46fa08d7f5358ef9521eb203917090785f5. Adapter 37073a8bb6bac1a1ea9a168f1cb61f9ad151afaf4a72f9562c347cb412a186c1. Snapshot 4a74d5887b3dd6d38a9bedc3e7aebcaa26730d65ec7b24b15a13ba4a3a0a3d5f across 17 files. Audit 21142cbaef5786e2d3da3e2b52140096061f632f945c7cd38bafd8060035a5a9. Signed rank receipts 8132a227dfd2cc6b404bd363b48f300b5b0a932997c82b2f4268afe11ba2399a.

The independent receipt calculation verified 122,321 directed observations, 21 duplicate penalties, 3,961 attenuated responses and 32,311 cited and placebo comparisons. Positive unscaled contrasts occurred on 29,726 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.126976, mean placebo minus cited log probability 1.471339, active fraction 0.258332, and mean squared placebo drift 0.029710. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## q9_cfbind_v1 step=400 elapsed=1.829h · 2026-12-20T09:50:43Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 79.12%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,131,998 tokens. Mean update time was 15.64 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter e6be8ad60341126e51f059e6626d47078d450d3415f622bca50ef88f4f4103ae. Snapshot 5286d48a20b5f36d4ce5b93153f1b3e2c1e96444713b9bb3fac8046145d1ec5f across 17 files. Audit 86b49ae98426c2a4eb19606939fa93987c00b9a283f818291e27b35dbe4761d6. Signed rank receipts 51ba3a6b6dd5265235302d2e9a57a8aedb8300d1a4896a91567aa237b3c0cd8c.

The independent receipt calculation verified 167,070 directed observations, 29 duplicate penalties, 4,987 attenuated responses and 44,428 cited and placebo comparisons. Positive unscaled contrasts occurred on 41,189 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.119824, mean placebo minus cited log probability 1.588124, active fraction 0.243946, and mean squared placebo drift 0.030556. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## q9_cfbind_v1 step=512 elapsed=2.303h · 2026-12-20T10:19:12Z

Verified 512 optimizer updates and 131,072 sampled responses. Mean training accuracy was 79.72%, with 7 invalid traces and 0 at the token limit. The ranks generated 7,856,949 tokens. Mean update time was 15.54 seconds. Highest policy allocation was 42.62 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order f2ae729d3119d749c99b40f47509d7cd1b03028dbb6d466f2ab1ee433147a996. Adapter e0f5ca785609e38cc800ef29bfa96823dd3476edc7be9f4f3761f1d9e8016975. Snapshot 0f3a120b1b8c135a61630c21d3fc19e6d7ec920616e57b95a845e8e68336ce35 across 17 files. Audit f2b27d188009695b2e743a4d5d4fee49e950248716d3d3e5cdce1637f31776a7. Signed rank receipts 59a6b0a18faa1c068af4c4f66e4a13aee5a3a89d54beb30efb39e050574fb550.

The independent receipt calculation verified 213,937 directed observations, 35 duplicate penalties, 5,946 attenuated responses and 57,519 cited and placebo comparisons. Positive unscaled contrasts occurred on 53,725 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.111768, mean placebo minus cited log probability 1.662636, active fraction 0.227890, and mean squared placebo drift 0.031043. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## q9_cfbind_v1 step=600 elapsed=2.673h · 2026-12-20T10:41:25Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 80.16%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,211,889 tokens. Mean update time was 15.48 seconds. Highest policy allocation was 42.62 GiB. Status COMPLETED.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 21e743bf84bab19f78149a6f95b03dcf042a1fe40ebfaecc0ed8a12109c6064a. Snapshot cbe99e61963361b07737a607ab919b5be1d1239059e2d7e64a534d3a1c31355d across 13 files. Audit 84c2b49ff766249e51de28d1b569acf0f6d4fd98491af98e321335e618496b3c. Signed rank receipts 88fcab8b2a5a9f7c9dcf779fb46babfe60779a16b4be1688410c883b5be22bb9.

The independent receipt calculation verified 250,487 directed observations, 42 duplicate penalties, 6,563 attenuated responses and 67,914 cited and placebo comparisons. Positive unscaled contrasts occurred on 63,702 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.106249, mean placebo minus cited log probability 1.733306, active fraction 0.217598, and mean squared placebo drift 0.030561. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## Start q9_cfbind_v1 clinical evaluation · 2026-12-20T10:41:44Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_cfbind_v1. Adapter SHA-256 is 21e743bf84bab19f78149a6f95b03dcf042a1fe40ebfaecc0ed8a12109c6064a.

## Start mg4_cfbind_v1 · 2026-12-20T10:55:13Z

The 70-hour guard registered mg4_cfbind_v1 at 2026-12-20T10:55:11.047914+00:00 with registered training source 003fb1209d5004cc7631ce9937c6dbd8a827cd8c. The launch revision is 85bf97fc35f466802b8989e6f84d470d715b262d. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.15. Reader support. The paired intervention flag is True. The training recipe is cd782a93824ed3ab2d91f7723201f23e8688dc0014c983b6a868c77e868b08c6.

## Verify first answers for q9_cfbind_v1 · 2026-12-20T10:55:27Z

Qwen3.5-9B with CausalDDx-Binding-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,060 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 259 | 28.35 | 11.30 | 14.86 | 0.99 | — | — |
| Derm7pt | structured | 395 | 0 | 73.92 | 58.90 | 56.20 | 57.43 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 73.92 | 58.90 | 56.20 | 57.43 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 81.37 | — | 53.16 | — | 90.90 | 59.09 |
| Derm7pt checklist | structured | 2765 | 0 | 81.34 | — | 46.85 | — | 93.76 | 54.74 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 81.34 | — | 46.85 | — | 93.76 | 54.74 |
| SkinCon | raw | 31008 | 0 | 90.88 | — | 29.52 | — | 91.00 | 55.80 |
| SkinCon | structured | 31008 | 0 | 92.90 | — | 33.71 | — | 93.41 | 60.91 |
| SkinCon | structured-closed-retry | 31008 | 0 | 92.90 | — | 33.71 | — | 93.41 | 60.91 |
| IU-Xray | raw | 607 | 0 | 97.86 | — | 59.33 | — | 99.10 | 86.87 |
| IU-Xray | structured | 607 | 0 | 98.02 | — | 57.76 | — | 99.64 | 87.23 |
| IU-Xray | structured-closed-retry | 607 | 0 | 98.02 | — | 57.76 | — | 99.64 | 87.23 |
| MedThinkVQA | raw | 720 | 680 | 2.78 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 43.33 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 43.33 | — | — | — | — | — |
| DDI | raw | 656 | 31 | 56.10 | 60.65 | 55.75 | 70.18 | — | — |
| DDI V–VI | raw | 207 | 20 | 50.72 | 51.93 | 49.76 | 54.17 | — | — |
| DDI | structured | 656 | 0 | 61.74 | 64.09 | 59.02 | 69.01 | — | — |
| DDI V–VI | structured | 207 | 0 | 60.39 | 56.76 | 54.02 | 50.00 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 61.74 | 64.09 | 59.02 | 69.01 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 60.39 | 56.76 | 54.02 | 50.00 | — | — |
| Fitzpatrick17k | raw | 3000 | 90 | 75.03 | 75.03 | 75.90 | 65.20 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 76.93 | 76.93 | 76.69 | 66.67 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 76.93 | 76.93 | 76.69 | 66.67 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter 21e743bf84bab19f78149a6f95b03dcf042a1fe40ebfaecc0ed8a12109c6064a. Prediction set b74ed037dd5fe594e23db12a32b911d000caff2b439ee28f11ea8dafaddf46f3. Clinical replay 18d88961b67c602dc814013e979e5466ee738d80cfe2d4277d320cde3f79589d.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 08b9ead322b238e1dcab53736a95e12e6852e11606a32a8923712285aaae59ba | 8bc1e5aa4cc1225f6060e3dcb1339dc90ae3d269a570cf370a857216680570de | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | c4759ed2e1a4f7ce15b13c91aa61b28f196ab1f02673033d834e3dc69a4f8e36 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 3dd691083688d595fedc48516aa0a012303dbec19eb053e27edc5292a290131a | 3d2e8aa0f37b9cb9f4857b7a3458a31c7abe1fc0b281290b84a44448d0f838c4 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 724614a07bd69863742f2111cf2a7ff874f611ffb43905f45cdb681d87573034 | e6919cfaae4e37e9ced945e7f299fad55d6af690fed573c760a107081fcd8c2a | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | 40880660184f499e095b0f6e11e77ca2d1688cd77acffb05b65d7ea1d2541f04 | 8cc3dbc9f1cd1e8d6ad831a7ea4ad9d079a366ba896c1e07f5b9638b4b5f46f9 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 2bfd805637df613e7386dea223e0c07c678a4bc99b4f468851c62faa24452a67 | 55b28eeef6b1b70899e3abe780918c5bacb6d5a58863ced0566ffcdec852cac5 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | ef81adf1a4fe1f62d6a23db2ccb6354385d81c78ef9cf21c93c90b6139f06925 | d7ee108799c7309f90251658a0495206c9fe4b6b76435f0361f3ecd052b5876c | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Pair clinical outcomes for q9_cfbind_v1 · 2026-12-20T10:56:36Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 9455714d00ea335e6278665b884bae4570db757758a6559dffbf0d00c8121951.

### q9_cfbind_v1 minus q9_outcome_acl_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+21e743bf84bab19f78149a6f95b03dcf042a1fe40ebfaecc0ed8a12109c6064a. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 74.94 | -1.01 [-3.80, +1.77] |
| Derm7pt | BAcc | 395 | 395 | 58.90 | 57.20 | +1.70 [-4.59, +8.01] |
| Derm7pt | Macro F1 | 395 | 395 | 56.20 | 55.76 | +0.44 [-4.10, +4.95] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 60.40 | -2.97 [-8.91, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.74 | 61.98 | -7.24 [-10.21, -4.52] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.76 | 89.21 | +4.55 [+3.46, +5.70] |
| SkinCon | Positive F1 | 31008 | 644 | 60.91 | 62.85 | -1.93 [-2.61, -1.27] |
| SkinCon | Specificity | 31008 | 644 | 93.41 | 94.42 | -1.00 [-1.16, -0.85] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.48 | 65.59 | -2.11 [-2.75, -1.48] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.53 | 93.58 | -1.05 [-1.23, -0.87] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 32.10 | 28.28 | +3.83 [+0.29, +7.63] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.60 | 97.44 | -0.84 [-1.13, -0.57] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | +1.21 [+0.00, +4.29] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 43.33 | +0.00 [-1.39, +1.39] |
| DDI | Acc | 656 | 656 | 61.74 | 61.74 | +0.00 [-2.59, +2.59] |
| DDI | BAcc | 656 | 656 | 64.09 | 64.85 | -0.76 [-3.78, +2.17] |
| DDI | Sensitivity | 656 | 656 | 69.01 | 71.35 | -2.34 [-7.65, +2.70] |
| DDI-V-VI | Acc | 207 | 207 | 60.39 | 59.42 | +0.97 [-3.86, +5.80] |
| DDI-V-VI | BAcc | 207 | 207 | 56.76 | 59.04 | -2.28 [-8.64, +3.87] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 58.33 | -8.33 [-20.00, +2.44] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.93 | 77.67 | -0.73 [-1.83, +0.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.93 | 77.67 | -0.73 [-1.83, +0.33] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.67 | 70.20 | -3.53 [-5.29, -1.83] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 28.35 | 21.27 | +7.09 [+3.29, +10.89] |
| Derm7pt | BAcc | 395 | 395 | 11.30 | 9.56 | +1.74 [-1.03, +4.71] |
| Derm7pt | Macro F1 | 395 | 395 | 14.86 | 14.98 | -0.12 [-4.54, +4.60] |
| Derm7pt | Sensitivity | 395 | 395 | 0.99 | 9.90 | -8.91 [-14.85, -3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.09 | 61.95 | -2.86 [-5.37, -0.41] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.90 | 88.00 | +2.90 [+1.82, +4.01] |
| SkinCon | Positive F1 | 31008 | 644 | 55.80 | 62.00 | -6.20 [-7.02, -5.37] |
| SkinCon | Specificity | 31008 | 644 | 91.00 | 94.04 | -3.03 [-3.25, -2.82] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 59.14 | 64.91 | -5.77 [-6.55, -5.00] |
| SkinCon_seen | Specificity | 24548 | 644 | 90.33 | 93.25 | -2.92 [-3.14, -2.69] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 27.69 | 28.04 | -0.35 [-4.37, +3.71] |
| SkinCon_unseen | Specificity | 6460 | 644 | 93.45 | 96.90 | -3.45 [-3.95, -2.97] |
| IU-Xray | Positive F1 | 607 | 338 | 86.87 | 87.23 | -0.37 [-5.13, +4.28] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.64 | -0.54 [-1.24, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 2.78 | 5.28 | -2.50 [-3.75, -1.39] |
| DDI | Acc | 656 | 656 | 56.10 | 58.54 | -2.44 [-4.57, -0.30] |
| DDI | BAcc | 656 | 656 | 60.65 | 62.49 | -1.84 [-4.05, +0.33] |
| DDI | Sensitivity | 656 | 656 | 70.18 | 70.76 | -0.58 [-4.09, +2.86] |
| DDI-V-VI | Acc | 207 | 207 | 50.72 | 54.59 | -3.86 [-8.70, +0.48] |
| DDI-V-VI | BAcc | 207 | 207 | 51.93 | 54.44 | -2.52 [-8.17, +3.11] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 54.17 | +0.00 [-10.21, +10.20] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.03 | 75.63 | -0.60 [-1.57, +0.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.03 | 75.63 | -0.60 [-1.55, +0.35] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 65.20 | 67.20 | -2.00 [-3.55, -0.53] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 74.94 | -1.01 [-3.80, +1.77] |
| Derm7pt | BAcc | 395 | 395 | 58.90 | 57.20 | +1.70 [-4.59, +8.01] |
| Derm7pt | Macro F1 | 395 | 395 | 56.20 | 55.59 | +0.60 [-3.92, +5.08] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 60.40 | -2.97 [-8.91, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.74 | 61.98 | -7.24 [-10.21, -4.52] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.76 | 89.21 | +4.55 [+3.46, +5.70] |
| SkinCon | Positive F1 | 31008 | 644 | 60.91 | 62.85 | -1.93 [-2.61, -1.27] |
| SkinCon | Specificity | 31008 | 644 | 93.41 | 94.42 | -1.00 [-1.16, -0.85] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.48 | 65.59 | -2.11 [-2.75, -1.48] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.53 | 93.58 | -1.05 [-1.23, -0.87] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 32.10 | 28.28 | +3.83 [+0.29, +7.63] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.60 | 97.44 | -0.84 [-1.13, -0.57] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | +1.21 [+0.00, +4.29] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 43.33 | +0.00 [-1.39, +1.39] |
| DDI | Acc | 656 | 656 | 61.74 | 61.74 | +0.00 [-2.59, +2.59] |
| DDI | BAcc | 656 | 656 | 64.09 | 64.85 | -0.76 [-3.78, +2.17] |
| DDI | Sensitivity | 656 | 656 | 69.01 | 71.35 | -2.34 [-7.65, +2.70] |
| DDI-V-VI | Acc | 207 | 207 | 60.39 | 59.42 | +0.97 [-3.86, +5.80] |
| DDI-V-VI | BAcc | 207 | 207 | 56.76 | 59.04 | -2.28 [-8.64, +3.87] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 58.33 | -8.33 [-20.00, +2.44] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.93 | 77.67 | -0.73 [-1.83, +0.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.93 | 77.67 | -0.73 [-1.83, +0.33] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.67 | 70.20 | -3.53 [-5.29, -1.83] |

### q9_cfbind_v1 minus q9_sonly_v1

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+21e743bf84bab19f78149a6f95b03dcf042a1fe40ebfaecc0ed8a12109c6064a. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+1a27a80dc3d720279cf948be526b6467b398e5fd192330594c9b77d41188c8ab.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 76.71 | -2.78 [-5.57, +0.00] |
| Derm7pt | BAcc | 395 | 395 | 58.90 | 60.13 | -1.23 [-7.33, +4.85] |
| Derm7pt | Macro F1 | 395 | 395 | 56.20 | 60.70 | -4.50 [-10.34, +1.25] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 64.36 | -6.93 [-13.86, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.74 | 58.99 | -4.26 [-6.60, -2.00] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.76 | 93.80 | -0.05 [-0.81, +0.72] |
| SkinCon | Positive F1 | 31008 | 644 | 60.91 | 64.00 | -3.09 [-3.90, -2.26] |
| SkinCon | Specificity | 31008 | 644 | 93.41 | 95.13 | -1.72 [-1.90, -1.55] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.48 | 66.71 | -3.23 [-4.02, -2.43] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.53 | 94.35 | -1.81 [-2.01, -1.62] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 32.10 | 27.59 | +4.52 [+0.03, +9.07] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.60 | 97.98 | -1.38 [-1.72, -1.07] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | +1.21 [+0.00, +4.29] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 43.47 | -0.14 [-1.53, +1.25] |
| DDI | Acc | 656 | 656 | 61.74 | 60.52 | +1.22 [-1.07, +3.66] |
| DDI | BAcc | 656 | 656 | 64.09 | 63.64 | +0.45 [-2.10, +3.04] |
| DDI | Sensitivity | 656 | 656 | 69.01 | 70.18 | -1.17 [-5.52, +3.05] |
| DDI-V-VI | Acc | 207 | 207 | 60.39 | 57.00 | +3.38 [-0.97, +7.73] |
| DDI-V-VI | BAcc | 207 | 207 | 56.76 | 57.47 | -0.71 [-6.09, +4.66] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 58.33 | -8.33 [-18.52, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.93 | 78.60 | -1.67 [-2.63, -0.70] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.93 | 78.60 | -1.67 [-2.62, -0.70] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.67 | 71.93 | -5.27 [-6.83, -3.76] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 28.35 | 32.66 | -4.30 [-8.10, -0.51] |
| Derm7pt | BAcc | 395 | 395 | 11.30 | 15.66 | -4.36 [-7.66, -0.93] |
| Derm7pt | Macro F1 | 395 | 395 | 14.86 | 22.37 | -7.51 [-12.37, -2.17] |
| Derm7pt | Sensitivity | 395 | 395 | 0.99 | 20.79 | -19.80 [-27.72, -12.87] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.09 | 59.23 | -0.14 [-2.47, +2.22] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.90 | 92.88 | -1.98 [-2.89, -1.12] |
| SkinCon | Positive F1 | 31008 | 644 | 55.80 | 63.46 | -7.65 [-8.62, -6.70] |
| SkinCon | Specificity | 31008 | 644 | 91.00 | 94.79 | -3.78 [-4.03, -3.53] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 59.14 | 66.30 | -7.16 [-8.09, -6.25] |
| SkinCon_seen | Specificity | 24548 | 644 | 90.33 | 94.06 | -3.73 [-3.99, -3.47] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 27.69 | 29.01 | -1.32 [-5.68, +3.19] |
| SkinCon_unseen | Specificity | 6460 | 644 | 93.45 | 97.41 | -3.96 [-4.50, -3.45] |
| IU-Xray | Positive F1 | 607 | 338 | 86.87 | 87.23 | -0.37 [-5.02, +4.21] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.64 | -0.54 [-1.25, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 2.78 | 3.33 | -0.56 [-1.39, +0.14] |
| DDI | Acc | 656 | 656 | 56.10 | 53.51 | +2.59 [+0.15, +5.03] |
| DDI | BAcc | 656 | 656 | 60.65 | 57.58 | +3.08 [+0.59, +5.66] |
| DDI | Sensitivity | 656 | 656 | 70.18 | 66.08 | +4.09 [+0.00, +8.33] |
| DDI-V-VI | Acc | 207 | 207 | 50.72 | 46.86 | +3.86 [-0.97, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 51.93 | 48.68 | +3.24 [-2.70, +9.49] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 52.08 | +2.08 [-8.70, +13.21] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.03 | 74.37 | +0.67 [-0.37, +1.70] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.03 | 74.37 | +0.67 [-0.38, +1.70] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 65.20 | 66.80 | -1.60 [-3.33, +0.07] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 76.71 | -2.78 [-5.57, +0.00] |
| Derm7pt | BAcc | 395 | 395 | 58.90 | 60.13 | -1.23 [-7.33, +4.85] |
| Derm7pt | Macro F1 | 395 | 395 | 56.20 | 60.70 | -4.50 [-10.34, +1.25] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 64.36 | -6.93 [-13.86, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.74 | 58.99 | -4.26 [-6.60, -2.00] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.76 | 93.80 | -0.05 [-0.81, +0.72] |
| SkinCon | Positive F1 | 31008 | 644 | 60.91 | 64.00 | -3.09 [-3.90, -2.26] |
| SkinCon | Specificity | 31008 | 644 | 93.41 | 95.13 | -1.72 [-1.90, -1.55] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.48 | 66.71 | -3.23 [-4.02, -2.43] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.53 | 94.35 | -1.81 [-2.01, -1.62] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 32.10 | 27.59 | +4.52 [+0.03, +9.07] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.60 | 97.98 | -1.38 [-1.72, -1.07] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | +1.21 [+0.00, +4.29] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 43.47 | -0.14 [-1.53, +1.25] |
| DDI | Acc | 656 | 656 | 61.74 | 60.52 | +1.22 [-1.07, +3.66] |
| DDI | BAcc | 656 | 656 | 64.09 | 63.64 | +0.45 [-2.10, +3.04] |
| DDI | Sensitivity | 656 | 656 | 69.01 | 70.18 | -1.17 [-5.52, +3.05] |
| DDI-V-VI | Acc | 207 | 207 | 60.39 | 57.00 | +3.38 [-0.97, +7.73] |
| DDI-V-VI | BAcc | 207 | 207 | 56.76 | 57.47 | -0.71 [-6.09, +4.66] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 58.33 | -8.33 [-18.52, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.93 | 78.60 | -1.67 [-2.63, -0.70] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.93 | 78.60 | -1.67 [-2.62, -0.70] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.67 | 71.93 | -5.27 [-6.83, -3.76] |

### q9_cfbind_v1 minus q9_cvc_enh_v1

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+21e743bf84bab19f78149a6f95b03dcf042a1fe40ebfaecc0ed8a12109c6064a. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+1cbb4b4130c3e10566296ce32f4680f57c5362fc77237a61cce91582dc22e396.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 74.43 | -0.51 [-3.04, +2.03] |
| Derm7pt | BAcc | 395 | 395 | 58.90 | 55.56 | +3.34 [-3.14, +9.87] |
| Derm7pt | Macro F1 | 395 | 395 | 56.20 | 54.97 | +1.23 [-3.24, +5.77] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 61.39 | -3.96 [-9.90, +0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.74 | 57.32 | -2.58 [-4.35, -0.85] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.76 | 94.19 | -0.44 [-1.11, +0.24] |
| SkinCon | Positive F1 | 31008 | 644 | 60.91 | 64.45 | -3.54 [-4.30, -2.78] |
| SkinCon | Specificity | 31008 | 644 | 93.41 | 95.16 | -1.75 [-1.92, -1.58] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.48 | 67.07 | -3.58 [-4.33, -2.85] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.53 | 94.39 | -1.85 [-2.05, -1.67] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 32.10 | 29.94 | +2.16 [-1.68, +6.28] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.60 | 97.96 | -1.37 [-1.69, -1.05] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | +1.21 [+0.00, +4.29] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 43.61 | -0.28 [-1.53, +0.97] |
| DDI | Acc | 656 | 656 | 61.74 | 62.20 | -0.46 [-2.44, +1.52] |
| DDI | BAcc | 656 | 656 | 64.09 | 64.59 | -0.50 [-2.85, +1.87] |
| DDI | Sensitivity | 656 | 656 | 69.01 | 69.59 | -0.58 [-4.79, +3.51] |
| DDI-V-VI | Acc | 207 | 207 | 60.39 | 59.42 | +0.97 [-2.42, +4.35] |
| DDI-V-VI | BAcc | 207 | 207 | 56.76 | 57.59 | -0.83 [-6.19, +4.38] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 54.17 | -4.17 [-14.29, +5.56] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.93 | 78.57 | -1.63 [-2.57, -0.70] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.93 | 78.57 | -1.63 [-2.56, -0.70] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.67 | 71.20 | -4.53 [-6.02, -3.06] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 28.35 | 22.03 | +6.33 [+2.53, +10.13] |
| Derm7pt | BAcc | 395 | 395 | 11.30 | 10.26 | +1.04 [-1.81, +4.13] |
| Derm7pt | Macro F1 | 395 | 395 | 14.86 | 16.01 | -1.15 [-5.60, +3.70] |
| Derm7pt | Sensitivity | 395 | 395 | 0.99 | 13.86 | -12.87 [-19.80, -6.93] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.09 | 58.57 | +0.52 [-1.28, +2.39] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.90 | 93.51 | -2.61 [-3.52, -1.76] |
| SkinCon | Positive F1 | 31008 | 644 | 55.80 | 63.84 | -8.03 [-8.99, -7.10] |
| SkinCon | Specificity | 31008 | 644 | 91.00 | 94.86 | -3.85 [-4.11, -3.60] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 59.14 | 66.65 | -7.51 [-8.42, -6.63] |
| SkinCon_seen | Specificity | 24548 | 644 | 90.33 | 94.14 | -3.81 [-4.08, -3.54] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 27.69 | 29.67 | -1.98 [-6.39, +2.52] |
| SkinCon_unseen | Specificity | 6460 | 644 | 93.45 | 97.46 | -4.01 [-4.55, -3.50] |
| IU-Xray | Positive F1 | 607 | 338 | 86.87 | 87.23 | -0.37 [-5.02, +4.21] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.64 | -0.54 [-1.25, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 2.78 | 2.64 | +0.14 [-0.28, +0.69] |
| DDI | Acc | 656 | 656 | 56.10 | 55.95 | +0.15 [-1.98, +2.29] |
| DDI | BAcc | 656 | 656 | 60.65 | 59.42 | +1.24 [-1.08, +3.60] |
| DDI | Sensitivity | 656 | 656 | 70.18 | 66.67 | +3.51 [+0.00, +7.47] |
| DDI-V-VI | Acc | 207 | 207 | 50.72 | 49.76 | +0.97 [-2.90, +5.31] |
| DDI-V-VI | BAcc | 207 | 207 | 51.93 | 49.84 | +2.08 [-3.34, +7.61] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 50.00 | +4.17 [-6.00, +14.29] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.03 | 75.20 | -0.17 [-1.10, +0.80] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.03 | 75.20 | -0.17 [-1.12, +0.79] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 65.20 | 67.13 | -1.93 [-3.48, -0.40] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 74.43 | -0.51 [-3.04, +2.03] |
| Derm7pt | BAcc | 395 | 395 | 58.90 | 55.56 | +3.34 [-3.14, +9.87] |
| Derm7pt | Macro F1 | 395 | 395 | 56.20 | 54.97 | +1.23 [-3.24, +5.77] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 61.39 | -3.96 [-9.90, +0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.74 | 57.32 | -2.58 [-4.35, -0.85] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.76 | 94.19 | -0.44 [-1.11, +0.24] |
| SkinCon | Positive F1 | 31008 | 644 | 60.91 | 64.45 | -3.54 [-4.30, -2.78] |
| SkinCon | Specificity | 31008 | 644 | 93.41 | 95.16 | -1.75 [-1.92, -1.58] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.48 | 67.07 | -3.58 [-4.33, -2.85] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.53 | 94.39 | -1.85 [-2.05, -1.67] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 32.10 | 29.94 | +2.16 [-1.68, +6.28] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.60 | 97.96 | -1.37 [-1.69, -1.05] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | +1.21 [+0.00, +4.29] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 43.61 | -0.28 [-1.53, +0.97] |
| DDI | Acc | 656 | 656 | 61.74 | 62.20 | -0.46 [-2.44, +1.52] |
| DDI | BAcc | 656 | 656 | 64.09 | 64.59 | -0.50 [-2.85, +1.87] |
| DDI | Sensitivity | 656 | 656 | 69.01 | 69.59 | -0.58 [-4.79, +3.51] |
| DDI-V-VI | Acc | 207 | 207 | 60.39 | 59.42 | +0.97 [-2.42, +4.35] |
| DDI-V-VI | BAcc | 207 | 207 | 56.76 | 57.59 | -0.83 [-6.19, +4.38] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 54.17 | -4.17 [-14.29, +5.56] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.93 | 78.57 | -1.63 [-2.57, -0.70] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.93 | 78.57 | -1.63 [-2.56, -0.70] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.67 | 71.20 | -4.53 [-6.02, -3.06] |

### q9_cfbind_v1 minus q9_cvc_acl_v4

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+21e743bf84bab19f78149a6f95b03dcf042a1fe40ebfaecc0ed8a12109c6064a. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 76.20 | -2.28 [-5.06, +0.25] |
| Derm7pt | BAcc | 395 | 395 | 58.90 | 60.73 | -1.83 [-7.96, +4.14] |
| Derm7pt | Macro F1 | 395 | 395 | 56.20 | 58.18 | -1.99 [-6.24, +2.31] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 62.38 | -4.95 [-10.89, +0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.74 | 57.75 | -3.01 [-4.91, -1.19] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.76 | 93.42 | +0.34 [-0.37, +1.05] |
| SkinCon | Positive F1 | 31008 | 644 | 60.91 | 62.85 | -1.94 [-2.59, -1.30] |
| SkinCon | Specificity | 31008 | 644 | 93.41 | 94.36 | -0.94 [-1.10, -0.80] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.48 | 65.56 | -2.07 [-2.71, -1.44] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.53 | 93.52 | -0.98 [-1.16, -0.81] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 32.10 | 29.01 | +3.10 [-0.19, +6.67] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.60 | 97.41 | -0.81 [-1.08, -0.56] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | +1.21 [+0.00, +4.29] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 45.14 | -1.81 [-3.47, -0.14] |
| DDI | Acc | 656 | 656 | 61.74 | 63.57 | -1.83 [-3.96, +0.30] |
| DDI | BAcc | 656 | 656 | 64.09 | 64.95 | -0.86 [-3.36, +1.66] |
| DDI | Sensitivity | 656 | 656 | 69.01 | 67.84 | +1.17 [-3.11, +5.49] |
| DDI-V-VI | Acc | 207 | 207 | 60.39 | 62.32 | -1.93 [-5.31, +1.45] |
| DDI-V-VI | BAcc | 207 | 207 | 56.76 | 58.02 | -1.26 [-6.61, +4.15] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 50.00 | +0.00 [-10.00, +10.20] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.93 | 78.27 | -1.33 [-2.30, -0.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.93 | 78.27 | -1.33 [-2.30, -0.35] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.67 | 70.40 | -3.73 [-5.31, -2.17] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 28.35 | 4.05 | +24.30 [+20.76, +28.10] |
| Derm7pt | BAcc | 395 | 395 | 11.30 | 1.67 | +9.62 [+7.56, +12.32] |
| Derm7pt | Macro F1 | 395 | 395 | 14.86 | 3.14 | +11.72 [+8.57, +15.85] |
| Derm7pt | Sensitivity | 395 | 395 | 0.99 | 1.98 | -0.99 [-2.97, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.09 | 58.47 | +0.62 [-1.09, +2.45] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.90 | 92.59 | -1.69 [-2.48, -0.95] |
| SkinCon | Positive F1 | 31008 | 644 | 55.80 | 62.51 | -6.71 [-7.52, -5.88] |
| SkinCon | Specificity | 31008 | 644 | 91.00 | 94.11 | -3.10 [-3.33, -2.88] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 59.14 | 65.33 | -6.19 [-6.94, -5.43] |
| SkinCon_seen | Specificity | 24548 | 644 | 90.33 | 93.30 | -2.98 [-3.21, -2.74] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 27.69 | 29.31 | -1.63 [-5.59, +2.52] |
| SkinCon_unseen | Specificity | 6460 | 644 | 93.45 | 97.01 | -3.56 [-4.08, -3.07] |
| IU-Xray | Positive F1 | 607 | 338 | 86.87 | 86.02 | +0.85 [-4.30, +6.04] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.64 | -0.54 [-1.24, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 2.78 | 2.08 | +0.69 [+0.14, +1.39] |
| DDI | Acc | 656 | 656 | 56.10 | 54.42 | +1.68 [-0.76, +4.12] |
| DDI | BAcc | 656 | 656 | 60.65 | 57.44 | +3.22 [+0.71, +5.80] |
| DDI | Sensitivity | 656 | 656 | 70.18 | 63.74 | +6.43 [+2.50, +10.61] |
| DDI-V-VI | Acc | 207 | 207 | 50.72 | 48.31 | +2.42 [-2.42, +7.25] |
| DDI-V-VI | BAcc | 207 | 207 | 51.93 | 46.72 | +5.21 [-0.49, +11.34] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 43.75 | +10.42 [+0.00, +21.28] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.03 | 71.17 | +3.87 [+2.63, +5.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.03 | 71.17 | +3.87 [+2.65, +5.05] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 65.20 | 61.80 | +3.40 [+1.56, +5.21] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 76.20 | -2.28 [-5.06, +0.25] |
| Derm7pt | BAcc | 395 | 395 | 58.90 | 60.73 | -1.83 [-7.96, +4.14] |
| Derm7pt | Macro F1 | 395 | 395 | 56.20 | 58.18 | -1.99 [-6.24, +2.31] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 62.38 | -4.95 [-10.89, +0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.74 | 57.75 | -3.01 [-4.91, -1.19] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.76 | 93.42 | +0.34 [-0.37, +1.05] |
| SkinCon | Positive F1 | 31008 | 644 | 60.91 | 62.85 | -1.94 [-2.59, -1.30] |
| SkinCon | Specificity | 31008 | 644 | 93.41 | 94.36 | -0.94 [-1.10, -0.80] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.48 | 65.56 | -2.07 [-2.71, -1.44] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.53 | 93.52 | -0.98 [-1.16, -0.81] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 32.10 | 29.01 | +3.10 [-0.19, +6.67] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.60 | 97.41 | -0.81 [-1.08, -0.56] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | +1.21 [+0.00, +4.29] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 45.14 | -1.81 [-3.47, -0.14] |
| DDI | Acc | 656 | 656 | 61.74 | 63.57 | -1.83 [-3.96, +0.30] |
| DDI | BAcc | 656 | 656 | 64.09 | 64.95 | -0.86 [-3.36, +1.66] |
| DDI | Sensitivity | 656 | 656 | 69.01 | 67.84 | +1.17 [-3.11, +5.49] |
| DDI-V-VI | Acc | 207 | 207 | 60.39 | 62.32 | -1.93 [-5.31, +1.45] |
| DDI-V-VI | BAcc | 207 | 207 | 56.76 | 58.02 | -1.26 [-6.61, +4.15] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 50.00 | +0.00 [-10.00, +10.20] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.93 | 78.27 | -1.33 [-2.30, -0.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.93 | 78.27 | -1.33 [-2.30, -0.35] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.67 | 70.40 | -3.73 [-5.31, -2.17] |

### q9_cfbind_v1 minus q9_steplabel_acl_v4

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+21e743bf84bab19f78149a6f95b03dcf042a1fe40ebfaecc0ed8a12109c6064a. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+c04272f65857d128f47927f0d4cf9e185ca853801accdaf672cc8212ef99e4d0.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 75.70 | -1.77 [-4.56, +1.01] |
| Derm7pt | BAcc | 395 | 395 | 58.90 | 58.75 | +0.14 [-6.46, +6.67] |
| Derm7pt | Macro F1 | 395 | 395 | 56.20 | 58.09 | -1.89 [-7.28, +3.23] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 63.37 | -5.94 [-11.88, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.74 | 60.21 | -5.47 [-8.99, -2.10] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.76 | 89.11 | +4.65 [+3.43, +5.93] |
| SkinCon | Positive F1 | 31008 | 644 | 60.91 | 63.17 | -2.26 [-2.94, -1.59] |
| SkinCon | Specificity | 31008 | 644 | 93.41 | 94.50 | -1.08 [-1.24, -0.93] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.48 | 65.83 | -2.35 [-2.98, -1.72] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.53 | 93.64 | -1.11 [-1.29, -0.94] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 32.10 | 28.95 | +3.16 [-0.70, +7.29] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.60 | 97.58 | -0.99 [-1.28, -0.71] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 87.23 | +0.00 [-3.68, +3.47] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 43.33 | +0.00 [-1.39, +1.39] |
| DDI | Acc | 656 | 656 | 61.74 | 59.76 | +1.98 [-0.61, +4.73] |
| DDI | BAcc | 656 | 656 | 64.09 | 62.37 | +1.72 [-1.27, +4.73] |
| DDI | Sensitivity | 656 | 656 | 69.01 | 67.84 | +1.17 [-3.92, +6.29] |
| DDI-V-VI | Acc | 207 | 207 | 60.39 | 55.07 | +5.31 [+0.48, +10.63] |
| DDI-V-VI | BAcc | 207 | 207 | 56.76 | 52.57 | +4.19 [-2.55, +11.03] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 47.92 | +2.08 [-10.20, +14.58] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.93 | 77.47 | -0.53 [-1.60, +0.53] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.93 | 77.47 | -0.53 [-1.58, +0.53] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.67 | 70.60 | -3.93 [-5.59, -2.33] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 28.35 | 31.39 | -3.04 [-6.84, +1.01] |
| Derm7pt | BAcc | 395 | 395 | 11.30 | 13.96 | -2.66 [-5.57, +0.61] |
| Derm7pt | Macro F1 | 395 | 395 | 14.86 | 19.67 | -4.81 [-9.35, +0.09] |
| Derm7pt | Sensitivity | 395 | 395 | 0.99 | 16.83 | -15.84 [-22.77, -8.91] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.09 | 60.36 | -1.26 [-4.14, +1.47] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.90 | 88.48 | +2.42 [+1.20, +3.68] |
| SkinCon | Positive F1 | 31008 | 644 | 55.80 | 62.46 | -6.66 [-7.48, -5.84] |
| SkinCon | Specificity | 31008 | 644 | 91.00 | 94.17 | -3.17 [-3.39, -2.94] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 59.14 | 65.35 | -6.21 [-6.98, -5.45] |
| SkinCon_seen | Specificity | 24548 | 644 | 90.33 | 93.37 | -3.05 [-3.28, -2.81] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 27.69 | 28.23 | -0.54 [-4.65, +3.72] |
| SkinCon_unseen | Specificity | 6460 | 644 | 93.45 | 97.04 | -3.59 [-4.10, -3.12] |
| IU-Xray | Positive F1 | 607 | 338 | 86.87 | 88.42 | -1.55 [-5.68, +2.14] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.64 | -0.54 [-1.24, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 2.78 | 5.97 | -3.19 [-4.58, -1.94] |
| DDI | Acc | 656 | 656 | 56.10 | 56.40 | -0.30 [-2.44, +1.83] |
| DDI | BAcc | 656 | 656 | 60.65 | 60.67 | -0.02 [-2.03, +1.99] |
| DDI | Sensitivity | 656 | 656 | 70.18 | 69.59 | +0.58 [-2.47, +3.64] |
| DDI-V-VI | Acc | 207 | 207 | 50.72 | 51.69 | -0.97 [-5.31, +3.38] |
| DDI-V-VI | BAcc | 207 | 207 | 51.93 | 51.10 | +0.83 [-4.55, +6.40] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 50.00 | +4.17 [-5.56, +14.29] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.03 | 75.17 | -0.13 [-1.03, +0.80] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.03 | 75.17 | -0.13 [-1.03, +0.80] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 65.20 | 66.47 | -1.27 [-2.74, +0.14] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 75.70 | -1.77 [-4.56, +1.01] |
| Derm7pt | BAcc | 395 | 395 | 58.90 | 58.75 | +0.14 [-6.46, +6.67] |
| Derm7pt | Macro F1 | 395 | 395 | 56.20 | 58.09 | -1.89 [-7.28, +3.23] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 63.37 | -5.94 [-11.88, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.74 | 60.21 | -5.47 [-8.99, -2.10] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.76 | 89.11 | +4.65 [+3.43, +5.93] |
| SkinCon | Positive F1 | 31008 | 644 | 60.91 | 63.17 | -2.26 [-2.94, -1.59] |
| SkinCon | Specificity | 31008 | 644 | 93.41 | 94.50 | -1.08 [-1.24, -0.93] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.48 | 65.83 | -2.35 [-2.98, -1.72] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.53 | 93.64 | -1.11 [-1.29, -0.94] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 32.10 | 28.95 | +3.16 [-0.70, +7.29] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.60 | 97.58 | -0.99 [-1.28, -0.71] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 87.23 | +0.00 [-3.68, +3.47] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 43.33 | +0.00 [-1.39, +1.39] |
| DDI | Acc | 656 | 656 | 61.74 | 59.76 | +1.98 [-0.61, +4.73] |
| DDI | BAcc | 656 | 656 | 64.09 | 62.37 | +1.72 [-1.27, +4.73] |
| DDI | Sensitivity | 656 | 656 | 69.01 | 67.84 | +1.17 [-3.92, +6.29] |
| DDI-V-VI | Acc | 207 | 207 | 60.39 | 55.07 | +5.31 [+0.48, +10.63] |
| DDI-V-VI | BAcc | 207 | 207 | 56.76 | 52.57 | +4.19 [-2.55, +11.03] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 47.92 | +2.08 [-10.20, +14.58] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.93 | 77.47 | -0.53 [-1.60, +0.53] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.93 | 77.47 | -0.53 [-1.58, +0.53] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.67 | 70.60 | -3.93 [-5.59, -2.33] |

## mg4_cfbind_v1 step=3 elapsed=0.066h · 2026-12-20T10:59:59Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.43%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,616 tokens. Mean update time was 20.24 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 23c875177496e4dff3586383814df733ff7e2be16cf7420b5ec87c9db1b64f75. Snapshot 522655e9e39b4d24bcf654594b6bac7f4c8f0138b2f239b0a825b19ebbb6518a across 17 files. Audit e01c3eeebe0864de28cfc0bbbb1ff6f01c04a43651d01bc857974e2c5b536d42. Signed rank receipts 113e7e0cef9ebb7b7327adbcc89f79f2a6d53229f81206adc54c44227922fb6e.

The independent receipt calculation verified 1,294 directed observations, 2 duplicate penalties, 59 attenuated responses and 325 cited and placebo comparisons. Positive unscaled contrasts occurred on 251 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.422239, mean placebo minus cited log probability 0.512037, active fraction 0.824415, and mean squared placebo drift 0.049104. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## mg4_cfbind_v1 step=101 elapsed=0.544h · 2026-12-20T11:28:41Z

Verified 101 optimizer updates and 25,856 sampled responses. Mean training accuracy was 73.14%, with 2 invalid traces and 0 at the token limit. The ranks generated 1,571,372 tokens. Mean update time was 17.59 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order d2e58ab22ab81be2fa415dd0b20f8f2dcdd740061c549722340257d10925d06f. Adapter 3e37efa7ae20d8a7ebb0f79c98c844510a879bba41ea872091effdd1a433e107. Snapshot 0afac79fb472bbba0e077dbc0bf2b9b0cccaba6db012039ce99f95a8722b806b across 17 files. Audit 654726c62d4ea2f7c9c7894d8604018715e8e83ea1a4356285f6da01ef5576e0. Signed rank receipts 6c24af76f02d13f4379220f9e3235e66f9a5e402ff59e23d540c38811b474e26.

The independent receipt calculation verified 43,576 directed observations, 26 duplicate penalties, 2,541 attenuated responses and 10,115 cited and placebo comparisons. Positive unscaled contrasts occurred on 7,900 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.338738, mean placebo minus cited log probability 0.479446, active fraction 0.727458, and mean squared placebo drift 0.029084. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## mg4_cfbind_v1 step=199 elapsed=1.020h · 2026-12-20T11:57:17Z

Verified 199 optimizer updates and 50,944 sampled responses. Mean training accuracy was 73.50%, with 3 invalid traces and 0 at the token limit. The ranks generated 3,105,801 tokens. Mean update time was 17.53 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 0ea6bfc2638b7fc4ef297e8dde8020f5e8d5fdae373b827b5264f4f4fdc0a33d. Adapter f1474604b9e8e2da72a25c5af5f45b7a110cf10a4b7e07ee76f782e472f5e5e9. Snapshot 741012aed7b43aea32b2b836d2ff27d11794031901865143ae96386028c36a31 across 17 files. Audit 5eac3b212df14b18c9c94e9701e65b25b28c8656e90422feb02b18253ca5d4ab. Signed rank receipts 60052c001d4faface82761ab8a4a01b28edde09fa4e8421775910fe2cad1bc1d.

The independent receipt calculation verified 86,144 directed observations, 49 duplicate penalties, 4,941 attenuated responses and 20,185 cited and placebo comparisons. Positive unscaled contrasts occurred on 16,037 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.349229, mean placebo minus cited log probability 0.591305, active fraction 0.663944, and mean squared placebo drift 0.101711. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## mg4_cfbind_v1 step=200 elapsed=1.026h · 2026-12-20T11:58:00Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 73.49%, with 3 invalid traces and 0 at the token limit. The ranks generated 3,121,037 tokens. Mean update time was 17.53 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 77b2ffeac2ddc6cdf0918b0266ae17f25ef5162075cf21b141d7ace71c3afce4. Snapshot 9135887cfdc842cce84fa5dc0ee117f2992f77066f80bfef6f1cab5995a0cb57 across 17 files. Audit 2c79436ad71c1c873aa3e15f583cbbd5faf8c3996d295165c3e6234f7dc0c6ae. Signed rank receipts bd5ff41e35947fb9ac2926bfa248d97a5fc00c0ddebd5d77fbcb1a49ce3e74bb.

The independent receipt calculation verified 86,558 directed observations, 49 duplicate penalties, 4,962 attenuated responses and 20,275 cited and placebo comparisons. Positive unscaled contrasts occurred on 16,106 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.348923, mean placebo minus cited log probability 0.596862, active fraction 0.663236, and mean squared placebo drift 0.101543. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## mg4_cfbind_v1 step=299 elapsed=1.500h · 2026-12-20T12:26:03Z

Verified 299 optimizer updates and 76,544 sampled responses. Mean training accuracy was 73.25%, with 3 invalid traces and 0 at the token limit. The ranks generated 4,680,002 tokens. Mean update time was 17.42 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 3545961598a4103324495ff3013372901ed932bad63e627a17490e69e936c845. Adapter 015189e3808c6e5bbe793c05f047c78c2aac118ef0db934410e3f116cb001526. Snapshot 91851323e5f651e52ca7aa879068b342863b1bdd5ce60e74c1887b958a1eec87 across 17 files. Audit 1c45b34cf523e3cfefcb2947c3e39c0b546460ee02b29ad020aa30dcb288ff52. Signed rank receipts d472ed6d40d5520e01e01242857fd55adc07f34546a32837dc6d3dbde65179fa.

The independent receipt calculation verified 129,758 directed observations, 78 duplicate penalties, 6,847 attenuated responses and 30,159 cited and placebo comparisons. Positive unscaled contrasts occurred on 23,772 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.330922, mean placebo minus cited log probability 0.704265, active fraction 0.607825, and mean squared placebo drift 0.114180. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## mg4_cfbind_v1 step=398 elapsed=1.975h · 2026-12-20T12:54:35Z

Verified 398 optimizer updates and 101,888 sampled responses. Mean training accuracy was 73.20%, with 9 invalid traces and 0 at the token limit. The ranks generated 6,233,838 tokens. Mean update time was 17.38 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 13d92ddc4c9525ac4e6bbc6b967d339791a3befbe5bc886f48fcd8219d024baf. Adapter 8dad55246c7b3bd716270d04f62ed013abf471108428237a0599c5f03833eb2a. Snapshot 833a9c610f1c4a771354f7e917d94cd6b372f1345ffd449da51befb486e0a974 across 17 files. Audit 52812f07a1d99c8b5d1f1c5a4c5c91fca38f4f6411d87a9a45d1c7a3b9cbeeb8. Signed rank receipts 1339e3ef1f71ae893c49c26178a52646509b6f14eb9e93edae02ae68d6d9af01.

The independent receipt calculation verified 172,635 directed observations, 107 duplicate penalties, 8,676 attenuated responses and 40,024 cited and placebo comparisons. Positive unscaled contrasts occurred on 31,943 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.316619, mean placebo minus cited log probability 0.756336, active fraction 0.574450, and mean squared placebo drift 0.118841. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## mg4_cfbind_v1 step=400 elapsed=1.984h · 2026-12-20T12:55:19Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 73.18%, with 9 invalid traces and 0 at the token limit. The ranks generated 6,265,515 tokens. Mean update time was 17.37 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter d3ff08e5d2cf70e513cc6049317877e3c63221a0de58ab90b4da233b6bbfb33d. Snapshot 455d95b57ec41235227e3fe9ed46f1f59a0b58beed84d05e8105faa93eb4488b across 17 files. Audit dd90511672533648ca85646bf762632357e6a764c5844b23038a41eee9b4586d. Signed rank receipts 62b46f965acb8e4f232e012f8cf2bbac7012d32b900725816fda1dc39aca1172.

The independent receipt calculation verified 173,504 directed observations, 107 duplicate penalties, 8,705 attenuated responses and 40,209 cited and placebo comparisons. Positive unscaled contrasts occurred on 32,116 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.316015, mean placebo minus cited log probability 0.758551, active fraction 0.572854, and mean squared placebo drift 0.119155. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## mg4_cfbind_v1 step=499 elapsed=2.458h · 2026-12-20T13:23:38Z

Verified 499 optimizer updates and 127,744 sampled responses. Mean training accuracy was 72.87%, with 13 invalid traces and 1 at the token limit. The ranks generated 7,820,244 tokens. Mean update time was 17.34 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order d268a4017c139a33a684b6031249d39dedb4d52c2bccfdba4be23ca3b4c42a65. Adapter 61c1fbf2d5cfd03ee4ab04c552cd4ab72440e9ff6c6a3f3440cb6952a86d21d3. Snapshot 794a411e8af7dce210b97acb7faab55ea62195133911e97c1e28ab57149ec124 across 17 files. Audit 08e71caec554d7f9b59934b4493741aacf122e81f3ea45c9ed80a63daea78187. Signed rank receipts c1ecb725061842f012a98fc14e5fe56093467c0814b916ecc5f863a08ac5ca50.

The independent receipt calculation verified 216,252 directed observations, 133 duplicate penalties, 10,511 attenuated responses and 49,814 cited and placebo comparisons. Positive unscaled contrasts occurred on 39,767 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.591754, mean placebo minus cited log probability 1.418832, active fraction 0.535439, and mean squared placebo drift 0.641065. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## mg4_cfbind_v1 step=600 elapsed=2.934h · 2026-12-20T13:52:11Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 72.45%, with 20 invalid traces and 1 at the token limit. The ranks generated 9,410,087 tokens. Mean update time was 17.27 seconds. Highest policy allocation was 32.40 GiB. Status COMPLETED.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter c7294a80dba3d43b26b568e8623d28394c62b2455f9b084501b9698db0f7214c. Snapshot b832972aeab369ffd120183b35d5dd7bb8752facf7976246ae63d9e79581d7a2 across 13 files. Audit 875e9405a545230281696189c2b7f364b1036bf1bf1ba6afb092b4f06f9b6f0e. Signed rank receipts 2988ebba94eb5e6f8ad44b97a897a45302b42df4b949067da4ca4b2200715ab7.

The independent receipt calculation verified 259,993 directed observations, 166 duplicate penalties, 12,224 attenuated responses and 59,246 cited and placebo comparisons. Positive unscaled contrasts occurred on 46,605 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.738222, mean placebo minus cited log probability 1.664671, active fraction 0.529861, and mean squared placebo drift 0.887194. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## Start mg4_cfbind_v1 clinical evaluation · 2026-12-20T13:52:30Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_mg4_cfbind_v1. Adapter SHA-256 is c7294a80dba3d43b26b568e8623d28394c62b2455f9b084501b9698db0f7214c.

## Start q9_cfbind_hybrid_v1 · 2026-12-20T14:07:39Z

The 70-hour guard registered q9_cfbind_hybrid_v1 at 2026-12-20T14:07:37.250693+00:00 with registered training source 003fb1209d5004cc7631ce9937c6dbd8a827cd8c. The launch revision is 85bf97fc35f466802b8989e6f84d470d715b262d. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.1 and binding coefficient 0.15. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f.

## Verify first answers for mg4_cfbind_v1 · 2026-12-20T14:07:54Z

MedGemma-4B with CausalDDx-Binding-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 6,763 invalid responses and the structured prompt yielded 1,776. The structured first-answer invalid rate reached 1% on Derm7pt checklist, SkinCon, IU-Xray. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 379 | 1.77 | 0.64 | 1.19 | 0.00 | — | — |
| Derm7pt | structured | 395 | 0 | 57.22 | 28.62 | 23.59 | 1.98 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 57.22 | 28.62 | 23.59 | 1.98 | — | — |
| Derm7pt checklist | raw | 2765 | 1209 | 37.29 | — | 26.39 | — | 35.24 | 25.90 |
| Derm7pt checklist | structured | 2765 | 1183 | 47.12 | — | 12.95 | — | 58.86 | 10.64 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 60.58 | — | 37.03 | — | 58.86 | 45.72 |
| SkinCon | raw | 31008 | 3032 | 88.16 | — | 0.78 | — | 94.21 | 0.81 |
| SkinCon | structured | 31008 | 585 | 90.61 | — | 18.79 | — | 92.91 | 44.11 |
| SkinCon | structured-closed-retry | 31008 | 0 | 91.23 | — | 19.20 | — | 93.58 | 45.80 |
| IU-Xray | raw | 607 | 20 | 92.92 | — | 5.35 | — | 100.00 | 27.12 |
| IU-Xray | structured | 607 | 8 | 96.54 | — | 45.13 | — | 100.00 | 74.07 |
| IU-Xray | structured-closed-retry | 607 | 0 | 96.54 | — | 45.13 | — | 100.00 | 74.07 |
| MedThinkVQA | raw | 720 | 579 | 9.44 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 43.06 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 43.06 | — | — | — | — | — |
| DDI | raw | 656 | 155 | 60.06 | 42.13 | 43.97 | 4.68 | — | — |
| DDI V–VI | raw | 207 | 59 | 58.94 | 40.55 | 45.03 | 6.25 | — | — |
| DDI | structured | 656 | 0 | 70.43 | 61.45 | 61.49 | 42.69 | — | — |
| DDI V–VI | structured | 207 | 0 | 71.98 | 59.94 | 60.09 | 37.50 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 70.43 | 61.45 | 61.49 | 42.69 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 71.98 | 59.94 | 60.09 | 37.50 | — | — |
| Fitzpatrick17k | raw | 3000 | 1389 | 32.07 | 32.07 | 33.02 | 3.20 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 70.33 | 70.33 | 69.53 | 54.13 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 70.33 | 70.33 | 69.53 | 54.13 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter c7294a80dba3d43b26b568e8623d28394c62b2455f9b084501b9698db0f7214c. Prediction set eb48192a44b5f45386abb9574bb56956cf1c24bfca02a14aaabe104b9670bf5a. Clinical replay 01a6b8a083e33421199b3c51175c0c7a5390d5a1ad9e43c947b4ae392b07b7b6.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 547344150feeaec02fad0f1f521f3b623e80dc1a73ce4bbd6a824f5d18d15d1b | 8b50b9e7cb0c6b58370c4173da22cca361559c06b8f939e8d71a467f3fecc7ef | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 6d50151ef29feb9ecfcab46498de6d7ce9874702856e5b7b465d9fcb9a1ae672 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 88baccfa6c1fefddcac5336a0e33bbae685ea88b26c79671f08fbc18c6a6fe5a | 5dcff870dd361fc33c8ffab10cbd1bb3585ffdf1fb98814c5e3c71541670b121 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | ddbc32ffb40785a09a49bec64abc1f7e8369014d6043a4ece0a0a9936e6c59b5 | 533b378f84de1aaa0042e26837ee04bd341ddfe112ce9b0dc3c87cb309957d02 | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | c64ce1e005e8e02a35ec86c2f62b4429dc1136dffc76ea463aad0def8679564e | 23322b1563f623eb648a1f0288b51cfa3add784cdf76b7605dfec7b4798a9f16 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 4986a53ae6110565d8e6f624c188cbc2f92991edbff53e681e49bf9328088ff5 | 75152bdc3713deb0e700998648627b56c201eb6354eb41daba30686d6d39871a | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | cc29c37f7d40af5f68ee2b48d07ad6dac891b51b37f34e7e10e1276c4c10eef2 | fbbff3f7df62dd698b8c72f1a5e888c526b8d914acb82d6696df6acadca319b0 | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Pair clinical outcomes for mg4_cfbind_v1 · 2026-12-20T14:09:05Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 c4dceac9e34052187bdafc8e78f3e1959dbc00821a75edcad78184370fcba49c.

### mg4_cfbind_v1 minus mg4_outcome_acl_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+c7294a80dba3d43b26b568e8623d28394c62b2455f9b084501b9698db0f7214c. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 57.22 | 69.62 | -12.41 [-16.46, -8.35] |
| Derm7pt | BAcc | 395 | 395 | 28.62 | 55.62 | -27.00 [-34.09, -20.14] |
| Derm7pt | Macro F1 | 395 | 395 | 23.59 | 54.40 | -30.81 [-37.62, -24.10] |
| Derm7pt | Sensitivity | 395 | 395 | 1.98 | 52.48 | -50.50 [-60.40, -40.59] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 10.64 | 54.26 | -43.62 [-47.03, -40.00] |
| Derm7pt_findings | Specificity | 2765 | 395 | 58.86 | 91.19 | -32.33 [-34.54, -30.05] |
| SkinCon | Positive F1 | 31008 | 644 | 44.11 | 59.97 | -15.86 [-17.09, -14.64] |
| SkinCon | Specificity | 31008 | 644 | 92.91 | 93.55 | -0.64 [-0.92, -0.36] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 53.30 | 62.92 | -9.62 [-10.83, -8.43] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.77 | 92.70 | +2.07 [+1.87, +2.28] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.36 | 25.85 | -16.49 [-20.81, -12.23] |
| SkinCon_unseen | Specificity | 6460 | 644 | 86.23 | 96.64 | -10.42 [-11.38, -9.46] |
| IU-Xray | Positive F1 | 607 | 338 | 74.07 | 83.33 | -9.26 [-18.99, -0.75] |
| IU-Xray | Specificity | 607 | 338 | 100.00 | 99.10 | +0.90 [+0.18, +1.74] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 44.31 | -1.25 [-3.61, +1.11] |
| DDI | Acc | 656 | 656 | 70.43 | 66.16 | +4.27 [+0.61, +7.77] |
| DDI | BAcc | 656 | 656 | 61.45 | 61.97 | -0.52 [-4.70, +3.53] |
| DDI | Sensitivity | 656 | 656 | 42.69 | 53.22 | -10.53 [-17.96, -3.11] |
| DDI-V-VI | Acc | 207 | 207 | 71.98 | 64.25 | +7.73 [+1.93, +14.01] |
| DDI-V-VI | BAcc | 207 | 207 | 59.94 | 54.91 | +5.03 [-2.84, +13.01] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 37.50 | +0.00 [-14.52, +14.58] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 70.33 | 76.77 | -6.43 [-7.97, -4.90] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 70.33 | 76.77 | -6.43 [-7.96, -4.89] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 54.13 | 66.47 | -12.33 [-14.77, -9.85] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 1.77 | 0.76 | +1.01 [-0.51, +2.53] |
| Derm7pt | BAcc | 395 | 395 | 0.64 | 1.65 | -1.01 [-3.89, +0.73] |
| Derm7pt | Macro F1 | 395 | 395 | 1.19 | 2.88 | -1.69 [-5.96, +1.37] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 1.98 | -1.98 [-4.95, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 25.90 | 56.15 | -30.25 [-33.93, -26.53] |
| Derm7pt_findings | Specificity | 2765 | 395 | 35.24 | 88.82 | -53.58 [-55.61, -51.56] |
| SkinCon | Positive F1 | 31008 | 644 | 0.81 | 58.12 | -57.31 [-58.63, -56.00] |
| SkinCon | Specificity | 31008 | 644 | 94.21 | 92.71 | +1.50 [+1.13, +1.86] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 0.89 | 60.76 | -59.87 [-61.24, -58.54] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.37 | 91.67 | +1.70 [+1.31, +2.10] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 0.00 | 27.13 | -27.13 [-32.53, -21.48] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.23 | 96.47 | +0.76 [+0.16, +1.38] |
| IU-Xray | Positive F1 | 607 | 338 | 27.12 | 85.71 | -58.60 [-75.04, -41.68] |
| IU-Xray | Specificity | 607 | 338 | 100.00 | 99.10 | +0.90 [+0.18, +1.76] |
| MedThinkVQA | Acc | 720 | 720 | 9.44 | 18.89 | -9.44 [-11.94, -7.08] |
| DDI | Acc | 656 | 656 | 60.06 | 57.77 | +2.29 [-1.37, +5.79] |
| DDI | BAcc | 656 | 656 | 42.13 | 45.32 | -3.19 [-7.04, +0.48] |
| DDI | Sensitivity | 656 | 656 | 4.68 | 19.30 | -14.62 [-20.99, -8.54] |
| DDI-V-VI | Acc | 207 | 207 | 58.94 | 54.11 | +4.83 [-1.45, +11.59] |
| DDI-V-VI | BAcc | 207 | 207 | 40.55 | 43.22 | -2.67 [-9.36, +3.59] |
| DDI-V-VI | Sensitivity | 207 | 207 | 6.25 | 22.92 | -16.67 [-27.91, -6.67] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 32.07 | 54.73 | -22.67 [-24.43, -20.90] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 32.07 | 54.73 | -22.67 [-24.43, -20.90] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 3.20 | 29.93 | -26.73 [-29.12, -24.38] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 57.22 | 69.62 | -12.41 [-16.46, -8.35] |
| Derm7pt | BAcc | 395 | 395 | 28.62 | 55.62 | -27.00 [-34.09, -20.14] |
| Derm7pt | Macro F1 | 395 | 395 | 23.59 | 54.40 | -30.81 [-37.62, -24.10] |
| Derm7pt | Sensitivity | 395 | 395 | 1.98 | 52.48 | -50.50 [-60.40, -40.59] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 45.72 | 54.26 | -8.54 [-12.44, -4.56] |
| Derm7pt_findings | Specificity | 2765 | 395 | 58.86 | 91.19 | -32.33 [-34.54, -30.05] |
| SkinCon | Positive F1 | 31008 | 644 | 45.80 | 59.97 | -14.17 [-15.46, -12.88] |
| SkinCon | Specificity | 31008 | 644 | 93.58 | 93.55 | +0.03 [-0.26, +0.31] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 55.64 | 62.92 | -7.29 [-8.59, -6.01] |
| SkinCon_seen | Specificity | 24548 | 644 | 95.53 | 92.70 | +2.83 [+2.61, +3.05] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.53 | 25.85 | -16.32 [-20.63, -12.03] |
| SkinCon_unseen | Specificity | 6460 | 644 | 86.54 | 96.64 | -10.10 [-11.06, -9.12] |
| IU-Xray | Positive F1 | 607 | 338 | 74.07 | 83.33 | -9.26 [-18.99, -0.75] |
| IU-Xray | Specificity | 607 | 338 | 100.00 | 99.10 | +0.90 [+0.18, +1.74] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 44.31 | -1.25 [-3.61, +1.11] |
| DDI | Acc | 656 | 656 | 70.43 | 66.16 | +4.27 [+0.61, +7.77] |
| DDI | BAcc | 656 | 656 | 61.45 | 61.97 | -0.52 [-4.70, +3.53] |
| DDI | Sensitivity | 656 | 656 | 42.69 | 53.22 | -10.53 [-17.96, -3.11] |
| DDI-V-VI | Acc | 207 | 207 | 71.98 | 64.25 | +7.73 [+1.93, +14.01] |
| DDI-V-VI | BAcc | 207 | 207 | 59.94 | 54.91 | +5.03 [-2.84, +13.01] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 37.50 | +0.00 [-14.52, +14.58] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 70.33 | 76.77 | -6.43 [-7.97, -4.90] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 70.33 | 76.77 | -6.43 [-7.96, -4.89] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 54.13 | 66.47 | -12.33 [-14.77, -9.85] |

### mg4_cfbind_v1 minus mg4_sonly_v1

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+c7294a80dba3d43b26b568e8623d28394c62b2455f9b084501b9698db0f7214c. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 57.22 | 69.87 | -12.66 [-16.71, -8.61] |
| Derm7pt | BAcc | 395 | 395 | 28.62 | 57.14 | -28.51 [-35.63, -21.66] |
| Derm7pt | Macro F1 | 395 | 395 | 23.59 | 56.02 | -32.43 [-39.47, -25.44] |
| Derm7pt | Sensitivity | 395 | 395 | 1.98 | 50.50 | -48.51 [-58.42, -38.61] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 10.64 | 47.74 | -37.11 [-40.96, -33.09] |
| Derm7pt_findings | Specificity | 2765 | 395 | 58.86 | 94.63 | -35.77 [-37.76, -33.70] |
| SkinCon | Positive F1 | 31008 | 644 | 44.11 | 57.38 | -13.28 [-14.40, -12.19] |
| SkinCon | Specificity | 31008 | 644 | 92.91 | 92.91 | +0.00 [-0.24, +0.23] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 53.30 | 64.06 | -10.76 [-11.90, -9.62] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.77 | 93.37 | +1.39 [+1.20, +1.58] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.36 | 15.56 | -6.20 [-8.78, -3.79] |
| SkinCon_unseen | Specificity | 6460 | 644 | 86.23 | 91.25 | -5.03 [-5.85, -4.19] |
| IU-Xray | Positive F1 | 607 | 338 | 74.07 | 83.87 | -9.80 [-19.71, -0.65] |
| IU-Xray | Specificity | 607 | 338 | 100.00 | 99.46 | +0.54 [+0.00, +1.24] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 44.17 | -1.11 [-3.47, +1.25] |
| DDI | Acc | 656 | 656 | 70.43 | 64.18 | +6.25 [+2.59, +10.06] |
| DDI | BAcc | 656 | 656 | 61.45 | 63.09 | -1.64 [-6.04, +2.72] |
| DDI | Sensitivity | 656 | 656 | 42.69 | 60.82 | -18.13 [-25.88, -10.49] |
| DDI-V-VI | Acc | 207 | 207 | 71.98 | 65.22 | +6.76 [+0.97, +12.56] |
| DDI-V-VI | BAcc | 207 | 207 | 59.94 | 58.45 | +1.49 [-6.41, +9.30] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 45.83 | -8.33 [-22.64, +5.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 70.33 | 78.07 | -7.73 [-9.23, -6.27] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 70.33 | 78.07 | -7.73 [-9.19, -6.30] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 54.13 | 70.60 | -16.47 [-18.83, -14.11] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 1.77 | 0.51 | +1.27 [+0.00, +2.78] |
| Derm7pt | BAcc | 395 | 395 | 0.64 | 0.40 | +0.24 [-0.52, +0.91] |
| Derm7pt | Macro F1 | 395 | 395 | 1.19 | 0.78 | +0.41 [-1.00, +1.68] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 1.98 | -1.98 [-4.95, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 25.90 | 50.75 | -24.86 [-28.96, -20.50] |
| Derm7pt_findings | Specificity | 2765 | 395 | 35.24 | 93.13 | -57.89 [-59.92, -55.82] |
| SkinCon | Positive F1 | 31008 | 644 | 0.81 | 59.23 | -58.42 [-59.81, -57.08] |
| SkinCon | Specificity | 31008 | 644 | 94.21 | 93.36 | +0.85 [+0.49, +1.20] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 0.89 | 62.16 | -61.27 [-62.66, -59.88] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.37 | 92.49 | +0.88 [+0.49, +1.26] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 0.00 | 26.05 | -26.05 [-31.50, -20.46] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.23 | 96.48 | +0.75 [+0.16, +1.35] |
| IU-Xray | Positive F1 | 607 | 338 | 27.12 | 85.11 | -57.99 [-74.59, -41.10] |
| IU-Xray | Specificity | 607 | 338 | 100.00 | 99.46 | +0.54 [+0.00, +1.25] |
| MedThinkVQA | Acc | 720 | 720 | 9.44 | 17.50 | -8.06 [-10.42, -5.83] |
| DDI | Acc | 656 | 656 | 60.06 | 59.60 | +0.46 [-3.05, +3.96] |
| DDI | BAcc | 656 | 656 | 42.13 | 44.66 | -2.53 [-6.10, +0.99] |
| DDI | Sensitivity | 656 | 656 | 4.68 | 13.45 | -8.77 [-14.56, -3.01] |
| DDI-V-VI | Acc | 207 | 207 | 58.94 | 52.66 | +6.28 [+0.00, +12.56] |
| DDI-V-VI | BAcc | 207 | 207 | 40.55 | 39.37 | +1.18 [-5.00, +7.07] |
| DDI-V-VI | Sensitivity | 207 | 207 | 6.25 | 14.58 | -8.33 [-18.60, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 32.07 | 52.23 | -20.17 [-21.90, -18.43] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 32.07 | 52.23 | -20.17 [-21.91, -18.42] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 3.20 | 25.13 | -21.93 [-24.15, -19.72] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 57.22 | 69.87 | -12.66 [-16.71, -8.61] |
| Derm7pt | BAcc | 395 | 395 | 28.62 | 57.14 | -28.51 [-35.63, -21.66] |
| Derm7pt | Macro F1 | 395 | 395 | 23.59 | 55.87 | -32.29 [-39.12, -25.28] |
| Derm7pt | Sensitivity | 395 | 395 | 1.98 | 50.50 | -48.51 [-58.42, -38.61] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 45.72 | 47.74 | -2.03 [-6.61, +2.88] |
| Derm7pt_findings | Specificity | 2765 | 395 | 58.86 | 94.63 | -35.77 [-37.76, -33.70] |
| SkinCon | Positive F1 | 31008 | 644 | 45.80 | 57.38 | -11.58 [-12.78, -10.41] |
| SkinCon | Specificity | 31008 | 644 | 93.58 | 92.91 | +0.67 [+0.41, +0.92] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 55.64 | 64.06 | -8.42 [-9.68, -7.17] |
| SkinCon_seen | Specificity | 24548 | 644 | 95.53 | 93.37 | +2.15 [+1.94, +2.36] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.53 | 15.56 | -6.03 [-8.59, -3.62] |
| SkinCon_unseen | Specificity | 6460 | 644 | 86.54 | 91.25 | -4.71 [-5.55, -3.86] |
| IU-Xray | Positive F1 | 607 | 338 | 74.07 | 83.87 | -9.80 [-19.71, -0.65] |
| IU-Xray | Specificity | 607 | 338 | 100.00 | 99.46 | +0.54 [+0.00, +1.24] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 44.17 | -1.11 [-3.47, +1.25] |
| DDI | Acc | 656 | 656 | 70.43 | 64.18 | +6.25 [+2.59, +10.06] |
| DDI | BAcc | 656 | 656 | 61.45 | 63.09 | -1.64 [-6.04, +2.72] |
| DDI | Sensitivity | 656 | 656 | 42.69 | 60.82 | -18.13 [-25.88, -10.49] |
| DDI-V-VI | Acc | 207 | 207 | 71.98 | 65.22 | +6.76 [+0.97, +12.56] |
| DDI-V-VI | BAcc | 207 | 207 | 59.94 | 58.45 | +1.49 [-6.41, +9.30] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 45.83 | -8.33 [-22.64, +5.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 70.33 | 78.07 | -7.73 [-9.23, -6.27] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 70.33 | 78.07 | -7.73 [-9.19, -6.30] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 54.13 | 70.60 | -16.47 [-18.83, -14.11] |

### mg4_cfbind_v1 minus mg4_cvc_enh_v1

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+c7294a80dba3d43b26b568e8623d28394c62b2455f9b084501b9698db0f7214c. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+dfd8dd3589c02b27d877e1f4b65f67083d13b9e2b2429734398095bcb16b4cf2.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 57.22 | 70.13 | -12.91 [-16.71, -9.11] |
| Derm7pt | BAcc | 395 | 395 | 28.62 | 54.56 | -25.94 [-33.15, -19.10] |
| Derm7pt | Macro F1 | 395 | 395 | 23.59 | 53.89 | -30.30 [-37.51, -23.08] |
| Derm7pt | Sensitivity | 395 | 395 | 1.98 | 50.50 | -48.51 [-58.42, -38.61] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 10.64 | 54.38 | -43.75 [-47.19, -40.10] |
| Derm7pt_findings | Specificity | 2765 | 395 | 58.86 | 90.42 | -31.56 [-33.84, -29.17] |
| SkinCon | Positive F1 | 31008 | 644 | 44.11 | 48.41 | -4.31 [-5.34, -3.27] |
| SkinCon | Specificity | 31008 | 644 | 92.91 | 88.80 | +4.11 [+3.82, +4.40] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 53.30 | 62.52 | -9.22 [-10.38, -8.07] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.77 | 92.68 | +2.09 [+1.85, +2.31] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.36 | 9.53 | -0.18 [-1.77, +1.38] |
| SkinCon_unseen | Specificity | 6460 | 644 | 86.23 | 74.79 | +11.44 [+10.52, +12.35] |
| IU-Xray | Positive F1 | 607 | 338 | 74.07 | 84.54 | -10.46 [-21.05, -0.35] |
| IU-Xray | Specificity | 607 | 338 | 100.00 | 99.10 | +0.90 [+0.18, +1.78] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 44.17 | -1.11 [-3.33, +1.11] |
| DDI | Acc | 656 | 656 | 70.43 | 66.46 | +3.96 [+0.30, +7.62] |
| DDI | BAcc | 656 | 656 | 61.45 | 63.69 | -2.24 [-6.64, +2.10] |
| DDI | Sensitivity | 656 | 656 | 42.69 | 57.89 | -15.20 [-23.08, -7.49] |
| DDI-V-VI | Acc | 207 | 207 | 71.98 | 65.22 | +6.76 [+0.97, +13.04] |
| DDI-V-VI | BAcc | 207 | 207 | 59.94 | 54.82 | +5.13 [-2.50, +12.80] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 35.42 | +2.08 [-11.76, +15.91] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 70.33 | 77.20 | -6.87 [-8.30, -5.43] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 70.33 | 77.20 | -6.87 [-8.28, -5.44] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 54.13 | 67.33 | -13.20 [-15.58, -10.88] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 1.77 | 8.35 | -6.58 [-9.37, -3.80] |
| Derm7pt | BAcc | 395 | 395 | 0.64 | 9.53 | -8.89 [-13.67, -4.80] |
| Derm7pt | Macro F1 | 395 | 395 | 1.19 | 13.92 | -12.73 [-18.07, -7.52] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 16.83 | -16.83 [-24.75, -9.90] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 25.90 | 47.52 | -21.63 [-26.15, -16.69] |
| Derm7pt_findings | Specificity | 2765 | 395 | 35.24 | 93.61 | -58.37 [-60.45, -56.30] |
| SkinCon | Positive F1 | 31008 | 644 | 0.81 | 59.73 | -58.92 [-60.29, -57.60] |
| SkinCon | Specificity | 31008 | 644 | 94.21 | 93.45 | +0.76 [+0.39, +1.11] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 0.89 | 62.51 | -61.61 [-63.01, -60.24] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.37 | 92.55 | +0.82 [+0.43, +1.20] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 0.00 | 27.33 | -27.33 [-32.79, -21.66] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.23 | 96.72 | +0.51 [-0.10, +1.11] |
| IU-Xray | Positive F1 | 607 | 338 | 27.12 | 83.87 | -56.75 [-73.31, -39.84] |
| IU-Xray | Specificity | 607 | 338 | 100.00 | 99.46 | +0.54 [+0.00, +1.24] |
| MedThinkVQA | Acc | 720 | 720 | 9.44 | 30.00 | -20.56 [-23.75, -17.64] |
| DDI | Acc | 656 | 656 | 60.06 | 62.35 | -2.29 [-5.49, +1.07] |
| DDI | BAcc | 656 | 656 | 42.13 | 46.14 | -4.01 [-7.30, -0.81] |
| DDI | Sensitivity | 656 | 656 | 4.68 | 12.28 | -7.60 [-12.87, -2.58] |
| DDI-V-VI | Acc | 207 | 207 | 58.94 | 57.49 | +1.45 [-4.83, +7.73] |
| DDI-V-VI | BAcc | 207 | 207 | 40.55 | 42.51 | -1.97 [-7.53, +3.48] |
| DDI-V-VI | Sensitivity | 207 | 207 | 6.25 | 14.58 | -8.33 [-16.67, -1.89] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 32.07 | 51.90 | -19.83 [-21.53, -18.13] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 32.07 | 51.90 | -19.83 [-21.52, -18.12] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 3.20 | 19.40 | -16.20 [-18.28, -14.11] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 57.22 | 70.13 | -12.91 [-16.71, -9.11] |
| Derm7pt | BAcc | 395 | 395 | 28.62 | 54.56 | -25.94 [-33.15, -19.10] |
| Derm7pt | Macro F1 | 395 | 395 | 23.59 | 53.89 | -30.30 [-37.51, -23.08] |
| Derm7pt | Sensitivity | 395 | 395 | 1.98 | 50.50 | -48.51 [-58.42, -38.61] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 45.72 | 54.38 | -8.67 [-12.56, -4.52] |
| Derm7pt_findings | Specificity | 2765 | 395 | 58.86 | 90.42 | -31.56 [-33.84, -29.17] |
| SkinCon | Positive F1 | 31008 | 644 | 45.80 | 48.41 | -2.61 [-3.71, -1.52] |
| SkinCon | Specificity | 31008 | 644 | 93.58 | 88.80 | +4.78 [+4.48, +5.08] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 55.64 | 62.52 | -6.89 [-8.16, -5.60] |
| SkinCon_seen | Specificity | 24548 | 644 | 95.53 | 92.68 | +2.85 [+2.59, +3.10] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.53 | 9.53 | -0.00 [-1.63, +1.58] |
| SkinCon_unseen | Specificity | 6460 | 644 | 86.54 | 74.79 | +11.75 [+10.82, +12.68] |
| IU-Xray | Positive F1 | 607 | 338 | 74.07 | 84.54 | -10.46 [-21.05, -0.35] |
| IU-Xray | Specificity | 607 | 338 | 100.00 | 99.10 | +0.90 [+0.18, +1.78] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 44.17 | -1.11 [-3.33, +1.11] |
| DDI | Acc | 656 | 656 | 70.43 | 66.46 | +3.96 [+0.30, +7.62] |
| DDI | BAcc | 656 | 656 | 61.45 | 63.69 | -2.24 [-6.64, +2.10] |
| DDI | Sensitivity | 656 | 656 | 42.69 | 57.89 | -15.20 [-23.08, -7.49] |
| DDI-V-VI | Acc | 207 | 207 | 71.98 | 65.22 | +6.76 [+0.97, +13.04] |
| DDI-V-VI | BAcc | 207 | 207 | 59.94 | 54.82 | +5.13 [-2.50, +12.80] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 35.42 | +2.08 [-11.76, +15.91] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 70.33 | 77.20 | -6.87 [-8.30, -5.43] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 70.33 | 77.20 | -6.87 [-8.28, -5.44] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 54.13 | 67.33 | -13.20 [-15.58, -10.88] |

### mg4_cfbind_v1 minus mg4_cvc_acl_v4

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+c7294a80dba3d43b26b568e8623d28394c62b2455f9b084501b9698db0f7214c. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+25b624cc2f29b9fc57da8cdf0e6150b2f877fa4164d4f28bebd520c319be43ad.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 57.22 | 70.13 | -12.91 [-17.22, -8.61] |
| Derm7pt | BAcc | 395 | 395 | 28.62 | 59.88 | -31.26 [-38.72, -23.92] |
| Derm7pt | Macro F1 | 395 | 395 | 23.59 | 57.24 | -33.65 [-40.84, -26.35] |
| Derm7pt | Sensitivity | 395 | 395 | 1.98 | 57.43 | -55.45 [-65.35, -45.54] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 10.64 | 52.39 | -41.75 [-45.26, -37.96] |
| Derm7pt_findings | Specificity | 2765 | 395 | 58.86 | 92.64 | -33.79 [-35.98, -31.52] |
| SkinCon | Positive F1 | 31008 | 644 | 44.11 | 49.82 | -5.71 [-6.79, -4.61] |
| SkinCon | Specificity | 31008 | 644 | 92.91 | 89.24 | +3.68 [+3.42, +3.95] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 53.30 | 60.23 | -6.93 [-8.15, -5.72] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.77 | 91.47 | +3.30 [+3.06, +3.54] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.36 | 10.61 | -1.25 [-2.91, +0.29] |
| SkinCon_unseen | Specificity | 6460 | 644 | 86.23 | 81.17 | +5.06 [+4.25, +5.88] |
| IU-Xray | Positive F1 | 607 | 338 | 74.07 | 83.33 | -9.26 [-18.99, -0.75] |
| IU-Xray | Specificity | 607 | 338 | 100.00 | 99.10 | +0.90 [+0.18, +1.74] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 44.44 | -1.39 [-3.61, +0.83] |
| DDI | Acc | 656 | 656 | 70.43 | 68.60 | +1.83 [-1.68, +5.34] |
| DDI | BAcc | 656 | 656 | 61.45 | 64.19 | -2.74 [-7.11, +1.54] |
| DDI | Sensitivity | 656 | 656 | 42.69 | 54.97 | -12.28 [-20.35, -4.65] |
| DDI-V-VI | Acc | 207 | 207 | 71.98 | 67.15 | +4.83 [-0.48, +10.63] |
| DDI-V-VI | BAcc | 207 | 207 | 59.94 | 55.35 | +4.60 [-2.58, +11.89] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 33.33 | +4.17 [-8.77, +17.39] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 70.33 | 76.53 | -6.20 [-7.63, -4.80] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 70.33 | 76.53 | -6.20 [-7.63, -4.80] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 54.13 | 65.20 | -11.07 [-13.31, -8.79] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 1.77 | 2.78 | -1.01 [-3.04, +1.01] |
| Derm7pt | BAcc | 395 | 395 | 0.64 | 3.23 | -2.59 [-5.67, -0.44] |
| Derm7pt | Macro F1 | 395 | 395 | 1.19 | 5.18 | -3.98 [-7.98, -0.73] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 9.90 | -9.90 [-15.84, -4.95] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 25.90 | 54.38 | -28.48 [-32.22, -24.63] |
| Derm7pt_findings | Specificity | 2765 | 395 | 35.24 | 90.80 | -55.57 [-57.63, -53.49] |
| SkinCon | Positive F1 | 31008 | 644 | 0.81 | 55.46 | -54.65 [-55.99, -53.33] |
| SkinCon | Specificity | 31008 | 644 | 94.21 | 91.45 | +2.75 [+2.36, +3.15] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 0.89 | 58.73 | -57.83 [-59.20, -56.50] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.37 | 90.63 | +2.74 [+2.33, +3.15] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 0.00 | 24.79 | -24.79 [-29.32, -20.13] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.23 | 94.43 | +2.80 [+2.05, +3.58] |
| IU-Xray | Positive F1 | 607 | 338 | 27.12 | 84.85 | -57.73 [-74.20, -40.66] |
| IU-Xray | Specificity | 607 | 338 | 100.00 | 98.92 | +1.08 [+0.35, +1.99] |
| MedThinkVQA | Acc | 720 | 720 | 9.44 | 22.50 | -13.06 [-15.83, -10.42] |
| DDI | Acc | 656 | 656 | 60.06 | 65.24 | -5.18 [-8.54, -1.83] |
| DDI | BAcc | 656 | 656 | 42.13 | 48.48 | -6.34 [-9.76, -2.89] |
| DDI | Sensitivity | 656 | 656 | 4.68 | 13.45 | -8.77 [-14.44, -3.29] |
| DDI-V-VI | Acc | 207 | 207 | 58.94 | 62.32 | -3.38 [-9.66, +2.90] |
| DDI-V-VI | BAcc | 207 | 207 | 40.55 | 44.93 | -4.38 [-10.68, +1.42] |
| DDI-V-VI | Sensitivity | 207 | 207 | 6.25 | 12.50 | -6.25 [-15.79, +2.22] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 32.07 | 52.93 | -20.87 [-22.53, -19.17] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 32.07 | 52.93 | -20.87 [-22.52, -19.18] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 3.20 | 21.07 | -17.87 [-19.97, -15.78] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 57.22 | 70.13 | -12.91 [-17.22, -8.61] |
| Derm7pt | BAcc | 395 | 395 | 28.62 | 59.88 | -31.26 [-38.72, -23.92] |
| Derm7pt | Macro F1 | 395 | 395 | 23.59 | 57.24 | -33.65 [-40.84, -26.35] |
| Derm7pt | Sensitivity | 395 | 395 | 1.98 | 57.43 | -55.45 [-65.35, -45.54] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 45.72 | 52.39 | -6.67 [-10.88, -2.25] |
| Derm7pt_findings | Specificity | 2765 | 395 | 58.86 | 92.64 | -33.79 [-35.98, -31.52] |
| SkinCon | Positive F1 | 31008 | 644 | 45.80 | 49.82 | -4.01 [-5.16, -2.84] |
| SkinCon | Specificity | 31008 | 644 | 93.58 | 89.24 | +4.34 [+4.08, +4.62] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 55.64 | 60.23 | -4.59 [-5.91, -3.26] |
| SkinCon_seen | Specificity | 24548 | 644 | 95.53 | 91.47 | +4.06 [+3.81, +4.31] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.53 | 10.61 | -1.07 [-2.75, +0.49] |
| SkinCon_unseen | Specificity | 6460 | 644 | 86.54 | 81.17 | +5.38 [+4.55, +6.22] |
| IU-Xray | Positive F1 | 607 | 338 | 74.07 | 83.33 | -9.26 [-18.99, -0.75] |
| IU-Xray | Specificity | 607 | 338 | 100.00 | 99.10 | +0.90 [+0.18, +1.74] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 44.44 | -1.39 [-3.61, +0.83] |
| DDI | Acc | 656 | 656 | 70.43 | 68.60 | +1.83 [-1.68, +5.34] |
| DDI | BAcc | 656 | 656 | 61.45 | 64.19 | -2.74 [-7.11, +1.54] |
| DDI | Sensitivity | 656 | 656 | 42.69 | 54.97 | -12.28 [-20.35, -4.65] |
| DDI-V-VI | Acc | 207 | 207 | 71.98 | 67.15 | +4.83 [-0.48, +10.63] |
| DDI-V-VI | BAcc | 207 | 207 | 59.94 | 55.35 | +4.60 [-2.58, +11.89] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 33.33 | +4.17 [-8.77, +17.39] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 70.33 | 76.53 | -6.20 [-7.63, -4.80] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 70.33 | 76.53 | -6.20 [-7.63, -4.80] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 54.13 | 65.20 | -11.07 [-13.31, -8.79] |

### mg4_cfbind_v1 minus mg4_steplabel_acl_v4

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+c7294a80dba3d43b26b568e8623d28394c62b2455f9b084501b9698db0f7214c. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+f3eef2831968991eafa6fe6312cbb1b3a11c8d14ea8f9d9707970b490d105d4a.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 57.22 | 70.13 | -12.91 [-16.96, -8.86] |
| Derm7pt | BAcc | 395 | 395 | 28.62 | 61.71 | -33.09 [-40.45, -25.88] |
| Derm7pt | Macro F1 | 395 | 395 | 23.59 | 58.63 | -35.04 [-41.94, -28.09] |
| Derm7pt | Sensitivity | 395 | 395 | 1.98 | 44.55 | -42.57 [-52.48, -32.67] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 10.64 | 46.10 | -35.46 [-38.98, -31.68] |
| Derm7pt_findings | Specificity | 2765 | 395 | 58.86 | 94.72 | -35.87 [-37.85, -33.85] |
| SkinCon | Positive F1 | 31008 | 644 | 44.11 | 61.12 | -17.01 [-18.27, -15.77] |
| SkinCon | Specificity | 31008 | 644 | 92.91 | 94.03 | -1.11 [-1.39, -0.83] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 53.30 | 64.62 | -11.32 [-12.54, -10.11] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.77 | 93.43 | +1.33 [+1.12, +1.55] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.36 | 24.63 | -15.27 [-19.14, -11.49] |
| SkinCon_unseen | Specificity | 6460 | 644 | 86.23 | 96.18 | -9.96 [-10.89, -9.03] |
| IU-Xray | Positive F1 | 607 | 338 | 74.07 | 84.21 | -10.14 [-19.82, -1.59] |
| IU-Xray | Specificity | 607 | 338 | 100.00 | 99.28 | +0.72 [+0.17, +1.47] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 43.75 | -0.69 [-3.19, +1.81] |
| DDI | Acc | 656 | 656 | 70.43 | 67.53 | +2.90 [-0.61, +6.40] |
| DDI | BAcc | 656 | 656 | 61.45 | 63.65 | -2.21 [-6.32, +1.77] |
| DDI | Sensitivity | 656 | 656 | 42.69 | 55.56 | -12.87 [-20.12, -5.75] |
| DDI-V-VI | Acc | 207 | 207 | 71.98 | 64.73 | +7.25 [+1.45, +13.04] |
| DDI-V-VI | BAcc | 207 | 207 | 59.94 | 56.68 | +3.26 [-4.18, +10.54] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 41.67 | -4.17 [-17.39, +8.70] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 70.33 | 75.83 | -5.50 [-6.97, -4.03] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 70.33 | 75.83 | -5.50 [-6.96, -4.02] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 54.13 | 65.53 | -11.40 [-13.74, -8.99] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 1.77 | 1.01 | +0.76 [-0.76, +2.28] |
| Derm7pt | BAcc | 395 | 395 | 0.64 | 0.79 | -0.15 [-1.10, +0.70] |
| Derm7pt | Macro F1 | 395 | 395 | 1.19 | 1.52 | -0.33 [-2.07, +1.24] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 3.96 | -3.96 [-7.92, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 25.90 | 50.40 | -24.50 [-28.75, -20.18] |
| Derm7pt_findings | Specificity | 2765 | 395 | 35.24 | 92.88 | -57.65 [-59.60, -55.70] |
| SkinCon | Positive F1 | 31008 | 644 | 0.81 | 59.64 | -58.83 [-60.20, -57.48] |
| SkinCon | Specificity | 31008 | 644 | 94.21 | 93.37 | +0.84 [+0.46, +1.21] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 0.89 | 62.57 | -61.67 [-63.09, -60.29] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.37 | 92.48 | +0.89 [+0.47, +1.29] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 0.00 | 25.95 | -25.95 [-31.26, -20.44] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.23 | 96.56 | +0.67 [+0.05, +1.29] |
| IU-Xray | Positive F1 | 607 | 338 | 27.12 | 84.54 | -57.42 [-73.61, -40.80] |
| IU-Xray | Specificity | 607 | 338 | 100.00 | 99.10 | +0.90 [+0.18, +1.76] |
| MedThinkVQA | Acc | 720 | 720 | 9.44 | 24.72 | -15.28 [-18.33, -12.50] |
| DDI | Acc | 656 | 656 | 60.06 | 54.12 | +5.95 [+2.29, +9.60] |
| DDI | BAcc | 656 | 656 | 42.13 | 41.52 | +0.61 [-2.99, +4.16] |
| DDI | Sensitivity | 656 | 656 | 4.68 | 15.20 | -10.53 [-16.28, -5.06] |
| DDI-V-VI | Acc | 207 | 207 | 58.94 | 48.31 | +10.63 [+3.86, +17.39] |
| DDI-V-VI | BAcc | 207 | 207 | 40.55 | 37.26 | +3.28 [-2.77, +9.01] |
| DDI-V-VI | Sensitivity | 207 | 207 | 6.25 | 16.67 | -10.42 [-19.64, -2.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 32.07 | 53.23 | -21.17 [-22.97, -19.47] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 32.07 | 53.23 | -21.17 [-22.96, -19.45] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 3.20 | 29.20 | -26.00 [-28.38, -23.68] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 57.22 | 70.13 | -12.91 [-16.96, -8.86] |
| Derm7pt | BAcc | 395 | 395 | 28.62 | 61.71 | -33.09 [-40.45, -25.88] |
| Derm7pt | Macro F1 | 395 | 395 | 23.59 | 58.63 | -35.04 [-41.94, -28.09] |
| Derm7pt | Sensitivity | 395 | 395 | 1.98 | 44.55 | -42.57 [-52.48, -32.67] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 45.72 | 46.10 | -0.38 [-4.76, +4.22] |
| Derm7pt_findings | Specificity | 2765 | 395 | 58.86 | 94.72 | -35.87 [-37.85, -33.85] |
| SkinCon | Positive F1 | 31008 | 644 | 45.80 | 61.12 | -15.31 [-16.63, -14.01] |
| SkinCon | Specificity | 31008 | 644 | 93.58 | 94.03 | -0.45 [-0.74, -0.16] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 55.64 | 64.62 | -8.98 [-10.31, -7.67] |
| SkinCon_seen | Specificity | 24548 | 644 | 95.53 | 93.43 | +2.10 [+1.86, +2.32] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.53 | 24.63 | -15.10 [-18.97, -11.31] |
| SkinCon_unseen | Specificity | 6460 | 644 | 86.54 | 96.18 | -9.64 [-10.59, -8.69] |
| IU-Xray | Positive F1 | 607 | 338 | 74.07 | 84.21 | -10.14 [-19.82, -1.59] |
| IU-Xray | Specificity | 607 | 338 | 100.00 | 99.28 | +0.72 [+0.17, +1.47] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 43.75 | -0.69 [-3.19, +1.81] |
| DDI | Acc | 656 | 656 | 70.43 | 67.53 | +2.90 [-0.61, +6.40] |
| DDI | BAcc | 656 | 656 | 61.45 | 63.65 | -2.21 [-6.32, +1.77] |
| DDI | Sensitivity | 656 | 656 | 42.69 | 55.56 | -12.87 [-20.12, -5.75] |
| DDI-V-VI | Acc | 207 | 207 | 71.98 | 64.73 | +7.25 [+1.45, +13.04] |
| DDI-V-VI | BAcc | 207 | 207 | 59.94 | 56.68 | +3.26 [-4.18, +10.54] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 41.67 | -4.17 [-17.39, +8.70] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 70.33 | 75.83 | -5.50 [-6.97, -4.03] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 70.33 | 75.83 | -5.50 [-6.96, -4.02] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 54.13 | 65.53 | -11.40 [-13.74, -8.99] |

## q9_cfbind_hybrid_v1 step=3 elapsed=0.075h · 2026-12-20T14:12:48Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.12%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,443 tokens. Mean update time was 18.67 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter bd77fa7ed64fcb4cf632e2d1674f5eff93fdf9e8259c5e5ae5158a7e089fa334. Snapshot 60dd7a979f0b1957082f0ed379821e4ea0b2f1d5f13f3b85b86a3cfb31909d7e across 17 files. Audit 3e36d36be8cc35401071477902b341e43d948b5fcb6fddabc244acef381f5b6a. Signed rank receipts d22c56858fec28b705f07dc75a598f57384f24a341fc9c648bd40bf1c3361681.

The independent receipt calculation verified 1,272 directed observations, 0 duplicate penalties, 41 attenuated responses and 324 cited and placebo comparisons. Positive unscaled contrasts occurred on 290 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.236886, mean placebo minus cited log probability 1.020686, active fraction 0.501967, and mean squared placebo drift 0.050972. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## q9_cfbind_hybrid_v1 step=115 elapsed=0.548h · 2026-12-20T14:41:12Z

Verified 115 optimizer updates and 29,440 sampled responses. Mean training accuracy was 77.79%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,747,557 tokens. Mean update time was 15.30 seconds. Highest policy allocation was 42.22 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order f52a9bcda8ca8ee926047f780875532f5a789e21bf2adea2d78fc42ad4941a36. Adapter ee12afc5b9a304a89efeb75b0a0dda5838f16308ed6b017887c4d13c4ec6a4db. Snapshot af9335fa80f35fa0a4ba403a63dcb091700f7502d89005c3b1fc8a4dc3b7f730 across 17 files. Audit 9494c08d15d533148142da55b6ee3f2d01347cdfa0fb796170a09e8bacda9cb1. Signed rank receipts bddcbd0f2005b67a03eba8f81c44dad4a1f853b94999f177b3c2082fec067072.

The independent receipt calculation verified 47,484 directed observations, 6 duplicate penalties, 1,947 attenuated responses and 12,391 cited and placebo comparisons. Positive unscaled contrasts occurred on 11,349 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.141341, mean placebo minus cited log probability 1.321022, active fraction 0.293462, and mean squared placebo drift 0.032004. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## q9_cfbind_hybrid_v1 step=200 elapsed=0.897h · 2026-12-20T15:02:07Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 78.30%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,050,144 tokens. Mean update time was 15.06 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter ed54a44def38455ac18077608dd64422fb5e4760696f40b55bc2fc44d2e91522. Snapshot 42aa9d0fadd363e7cb9cfdb5911df06dee68c882051d0daf9649dbf3e3c05216 across 17 files. Audit 94c5b4209dadc9ff2ebe1f0027a0da061d14349d3f807c0932e789a5e00b05d4. Signed rank receipts df0d22a7d3ef5728a6d17d553ce2109ccabea3d429eeecec319fb9f30474c157.

The independent receipt calculation verified 82,849 directed observations, 14 duplicate penalties, 3,110 attenuated responses and 21,782 cited and placebo comparisons. Positive unscaled contrasts occurred on 20,366 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.114098, mean placebo minus cited log probability 1.429026, active fraction 0.233660, and mean squared placebo drift 0.031532. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## q9_cfbind_hybrid_v1 step=319 elapsed=1.370h · 2026-12-20T15:30:30Z

Verified 319 optimizer updates and 81,664 sampled responses. Mean training accuracy was 78.93%, with 3 invalid traces and 0 at the token limit. The ranks generated 4,899,648 tokens. Mean update time was 14.78 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order f92176352ed2a6e9d8155b720d5cf401d12a863e8d50bf60d862b2d63f42d90e. Adapter 704bed34deb20582c64fa3e08502deb614ab03658cba81ebdc89f7a9bf4cbaaf. Snapshot dd4e7855646f9d02b4a97acf559467bca0482a5666f6919d7a3c892cc5e624c3 across 17 files. Audit 0a04b97de7d6317904a2fa3c9d32fefd7662a666829ebcfce434daadb460a47b. Signed rank receipts 00d42eba842096bf126b396afa3d62aea39e921316168860e8c41ecc924c3aa9.

The independent receipt calculation verified 133,157 directed observations, 23 duplicate penalties, 4,532 attenuated responses and 35,367 cited and placebo comparisons. Positive unscaled contrasts occurred on 33,585 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.090159, mean placebo minus cited log probability 1.567347, active fraction 0.184009, and mean squared placebo drift 0.026185. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## q9_cfbind_hybrid_v1 step=400 elapsed=1.688h · 2026-12-20T15:49:37Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 79.03%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,161,275 tokens. Mean update time was 14.64 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter 3e7b97c4c5fa1cea1bc0d8b8e5266591ff555c2d5c1c574e60cb3f9dc60b7a26. Snapshot 53f574d59d381ed775c45fc3cb2b1945d2013c5ab2f9940da423aac646b07427 across 17 files. Audit 7b1c146d07fa13df27636b7fb14dcd40eebaca6faa55755328d18ef12744a54d. Signed rank receipts c0c1a5a7bf2fffcd04ca58e6439d011fdc100a6c6e41a75db90cec95baecb15a.

The independent receipt calculation verified 167,442 directed observations, 31 duplicate penalties, 5,433 attenuated responses and 44,294 cited and placebo comparisons. Positive unscaled contrasts occurred on 42,377 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.081867, mean placebo minus cited log probability 1.653769, active fraction 0.165447, and mean squared placebo drift 0.026227. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## q9_cfbind_hybrid_v1 step=523 elapsed=2.162h · 2026-12-21T04:38:43Z

Verified 523 optimizer updates and 133,888 sampled responses. Mean training accuracy was 78.91%, with 8 invalid traces and 0 at the token limit. The ranks generated 8,072,516 tokens. Mean update time was 14.46 seconds. Highest policy allocation was 42.62 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order a26879fc1082bb2cd501b93af822df12e962aad1151e5fa6ca33ba2e4fbe0df1. Adapter 3b12d88fb46f840e4e01d495bc008233fb82f0396c84ed69771bef4189740990. Snapshot f38958d9149509a445e4e87da3cc315392aa5aa844a908443b72239fc0b542f0 across 17 files. Audit 9aaddb0f99346b1686843c14c4f04c1e1f8e8b2a19ad800131f5e144231b6661. Signed rank receipts 3abfd0251792f2866c259624ee91e6ac1df66e22d95571fb26431a0b536244fe.

The independent receipt calculation verified 219,165 directed observations, 38 duplicate penalties, 6,745 attenuated responses and 57,589 cited and placebo comparisons. Positive unscaled contrasts occurred on 55,508 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.071216, mean placebo minus cited log probability 1.764557, active fraction 0.141497, and mean squared placebo drift 0.025728. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## q9_cfbind_hybrid_v1 step=600 elapsed=2.463h · 2026-12-21T04:38:51Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 79.11%, with 8 invalid traces and 0 at the token limit. The ranks generated 9,264,172 tokens. Mean update time was 14.41 seconds. Highest policy allocation was 42.62 GiB. Status COMPLETED.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 4fdc28cc90d4d1dffc38358cff425185c2919c8262e3729e16404945bdb893c6. Snapshot dc7da3bd815cfcdace7ead7e4c8adc0033c933164dcad0f6a1b83232a0942250 across 13 files. Audit 52ec80ed3deae70d6d18542dee97654ea5bb5f799ccb6881371d1b2d5bf91664. Signed rank receipts 148b3e162ec3c4b31f3b7a7f20f4cfcd3773a44f3f6eca7a764a72c82ddca689.

The independent receipt calculation verified 251,138 directed observations, 42 duplicate penalties, 7,490 attenuated responses and 66,301 cited and placebo comparisons. Positive unscaled contrasts occurred on 64,089 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.067869, mean placebo minus cited log probability 1.815494, active fraction 0.132284, and mean squared placebo drift 0.027015. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## Start q9_cfbind_hybrid_v1 clinical evaluation · 2026-12-21T04:39:15Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_cfbind_hybrid_v1. Adapter SHA-256 is 4fdc28cc90d4d1dffc38358cff425185c2919c8262e3729e16404945bdb893c6.

## Verify first answers for q9_cfbind_hybrid_v1 · 2026-12-21T04:54:41Z

Qwen3.5-9B with CausalDDx-Binding-Hybrid-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,225 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 273 | 3.54 | 13.33 | 11.59 | 0.99 | — | — |
| Derm7pt | structured | 395 | 0 | 69.87 | 58.85 | 52.73 | 67.33 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 69.87 | 58.85 | 52.73 | 67.33 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 80.54 | — | 50.61 | — | 90.66 | 56.82 |
| Derm7pt checklist | structured | 2765 | 0 | 81.45 | — | 47.15 | — | 93.80 | 55.04 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 81.45 | — | 47.15 | — | 93.80 | 55.04 |
| SkinCon | raw | 31008 | 0 | 91.15 | — | 30.22 | — | 91.31 | 56.51 |
| SkinCon | structured | 31008 | 0 | 92.89 | — | 32.96 | — | 93.41 | 60.81 |
| SkinCon | structured-closed-retry | 31008 | 0 | 92.89 | — | 32.96 | — | 93.41 | 60.81 |
| IU-Xray | raw | 607 | 0 | 97.69 | — | 55.49 | — | 99.10 | 85.71 |
| IU-Xray | structured | 607 | 0 | 97.86 | — | 57.26 | — | 99.64 | 86.02 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.86 | — | 57.26 | — | 99.64 | 86.02 |
| MedThinkVQA | raw | 720 | 673 | 3.06 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 43.33 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 43.33 | — | — | — | — | — |
| DDI | raw | 656 | 57 | 55.18 | 58.14 | 55.59 | 64.33 | — | — |
| DDI V–VI | raw | 207 | 36 | 49.76 | 47.66 | 49.58 | 43.75 | — | — |
| DDI | structured | 656 | 0 | 64.48 | 65.19 | 61.04 | 66.67 | — | — |
| DDI V–VI | structured | 207 | 0 | 62.32 | 58.02 | 55.51 | 50.00 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 64.48 | 65.19 | 61.04 | 66.67 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 62.32 | 58.02 | 55.51 | 50.00 | — | — |
| Fitzpatrick17k | raw | 3000 | 222 | 71.13 | 71.13 | 73.41 | 59.47 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 75.97 | 75.97 | 75.63 | 64.27 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 75.97 | 75.97 | 75.63 | 64.27 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter 4fdc28cc90d4d1dffc38358cff425185c2919c8262e3729e16404945bdb893c6. Prediction set ceb6ab985ca0920f0ccc837add03a807eddba6be00d8b3817d16fb46237e5c02. Clinical replay 5dc2225b43e49f3699959b07702c1b4586cdcb0e614ea7de5d72708d70b1eeca.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | abf78d88b69681a150a5cece5ba0d6e93ea75ac0e10702caba867f927ec3fb75 | 8bc1e5aa4cc1225f6060e3dcb1339dc90ae3d269a570cf370a857216680570de | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 991116399c6e7b246ef107446ff11bd16cf66e27fe1c3ec97c62b0ef1ecec21e | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | dedbe16fecbd8b3b70e56f808d5998dd636c1b2f7c8112a0de4ce141e52ed940 | 3d2e8aa0f37b9cb9f4857b7a3458a31c7abe1fc0b281290b84a44448d0f838c4 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | cb13ccf5cb76257433c0e5e9c4fc8325158069f345bff23b9d14929d44078151 | e6919cfaae4e37e9ced945e7f299fad55d6af690fed573c760a107081fcd8c2a | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | ce608cea158b8ab3a66085d7857c846e0d7cf11fea627cc25d97596e556e71a1 | 8cc3dbc9f1cd1e8d6ad831a7ea4ad9d079a366ba896c1e07f5b9638b4b5f46f9 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 33b2885a77bad8aa9658fb938024e95c981c5bdb8c881511e45a7cf4381143d8 | 55b28eeef6b1b70899e3abe780918c5bacb6d5a58863ced0566ffcdec852cac5 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 607962e273e16b70e3ea2f82d3b339eb328e6055d66ba6fc06f08f9e4b5b2bb5 | d7ee108799c7309f90251658a0495206c9fe4b6b76435f0361f3ecd052b5876c | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Start q9_cvc_enh_f015_v1 · 2026-12-21T04:55:03Z

The 70-hour guard registered q9_cvc_enh_f015_v1 at 2026-12-21T04:55:01.178570+00:00 with registered training source 003fb1209d5004cc7631ce9937c6dbd8a827cd8c. The launch revision is 0bc3b13ef0e6eb8b4723bf72738f997b692e1a9f. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.15 and binding coefficient 0.0. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f.

## Pair clinical outcomes for q9_cfbind_hybrid_v1 · 2026-12-21T04:55:51Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 9da53d8f3f26e5f0af871998b1afadd6544148b3cf50c879e4772677df28521e.

### q9_cfbind_hybrid_v1 minus q9_outcome_acl_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+4fdc28cc90d4d1dffc38358cff425185c2919c8262e3729e16404945bdb893c6. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.87 | 74.94 | -5.06 [-8.61, -1.52] |
| Derm7pt | BAcc | 395 | 395 | 58.85 | 57.20 | +1.66 [-4.08, +7.76] |
| Derm7pt | Macro F1 | 395 | 395 | 52.73 | 55.76 | -3.02 [-8.22, +2.59] |
| Derm7pt | Sensitivity | 395 | 395 | 67.33 | 60.40 | +6.93 [+0.00, +13.86] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 55.04 | 61.98 | -6.94 [-9.83, -4.28] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.80 | 89.21 | +4.60 [+3.47, +5.79] |
| SkinCon | Positive F1 | 31008 | 644 | 60.81 | 62.85 | -2.03 [-2.70, -1.36] |
| SkinCon | Specificity | 31008 | 644 | 93.41 | 94.42 | -1.00 [-1.17, -0.84] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.38 | 65.59 | -2.21 [-2.86, -1.56] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.51 | 93.58 | -1.07 [-1.26, -0.89] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.42 | 28.28 | +3.14 [-0.13, +6.69] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.69 | 97.44 | -0.75 [-1.02, -0.49] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 43.33 | +0.00 [-1.39, +1.39] |
| DDI | Acc | 656 | 656 | 64.48 | 61.74 | +2.74 [+0.15, +5.49] |
| DDI | BAcc | 656 | 656 | 65.19 | 64.85 | +0.34 [-2.61, +3.32] |
| DDI | Sensitivity | 656 | 656 | 66.67 | 71.35 | -4.68 [-9.64, +0.00] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 59.42 | +2.90 [-2.42, +8.21] |
| DDI-V-VI | BAcc | 207 | 207 | 58.02 | 59.04 | -1.02 [-7.50, +5.44] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 58.33 | -8.33 [-20.00, +2.56] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.97 | 77.67 | -1.70 [-2.83, -0.57] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.97 | 77.67 | -1.70 [-2.83, -0.58] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.27 | 70.20 | -5.93 [-7.75, -4.14] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 3.54 | 21.27 | -17.72 [-21.77, -13.92] |
| Derm7pt | BAcc | 395 | 395 | 13.33 | 9.56 | +3.77 [-1.34, +8.61] |
| Derm7pt | Macro F1 | 395 | 395 | 11.59 | 14.98 | -3.39 [-8.05, +1.22] |
| Derm7pt | Sensitivity | 395 | 395 | 0.99 | 9.90 | -8.91 [-14.85, -3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.82 | 61.95 | -5.13 [-7.87, -2.58] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.66 | 88.00 | +2.66 [+1.52, +3.81] |
| SkinCon | Positive F1 | 31008 | 644 | 56.51 | 62.00 | -5.49 [-6.29, -4.69] |
| SkinCon | Specificity | 31008 | 644 | 91.31 | 94.04 | -2.72 [-2.94, -2.51] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 59.55 | 64.91 | -5.36 [-6.11, -4.62] |
| SkinCon_seen | Specificity | 24548 | 644 | 90.54 | 93.25 | -2.70 [-2.92, -2.48] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.47 | 28.04 | +1.43 [-2.57, +5.48] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.10 | 96.90 | -2.80 [-3.25, -2.37] |
| IU-Xray | Positive F1 | 607 | 338 | 85.71 | 87.23 | -1.52 [-5.66, +2.47] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.64 | -0.54 [-1.24, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 3.06 | 5.28 | -2.22 [-3.47, -1.11] |
| DDI | Acc | 656 | 656 | 55.18 | 58.54 | -3.35 [-5.79, -0.91] |
| DDI | BAcc | 656 | 656 | 58.14 | 62.49 | -4.35 [-7.01, -1.80] |
| DDI | Sensitivity | 656 | 656 | 64.33 | 70.76 | -6.43 [-10.92, -2.33] |
| DDI-V-VI | Acc | 207 | 207 | 49.76 | 54.59 | -4.83 [-9.66, +0.00] |
| DDI-V-VI | BAcc | 207 | 207 | 47.66 | 54.44 | -6.78 [-12.91, -0.99] |
| DDI-V-VI | Sensitivity | 207 | 207 | 43.75 | 54.17 | -10.42 [-21.43, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 71.13 | 75.63 | -4.50 [-5.57, -3.43] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 71.13 | 75.63 | -4.50 [-5.56, -3.44] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 59.47 | 67.20 | -7.73 [-9.34, -6.16] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.87 | 74.94 | -5.06 [-8.61, -1.52] |
| Derm7pt | BAcc | 395 | 395 | 58.85 | 57.20 | +1.66 [-4.08, +7.76] |
| Derm7pt | Macro F1 | 395 | 395 | 52.73 | 55.59 | -2.86 [-8.02, +2.73] |
| Derm7pt | Sensitivity | 395 | 395 | 67.33 | 60.40 | +6.93 [+0.00, +13.86] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 55.04 | 61.98 | -6.94 [-9.83, -4.28] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.80 | 89.21 | +4.60 [+3.47, +5.79] |
| SkinCon | Positive F1 | 31008 | 644 | 60.81 | 62.85 | -2.03 [-2.70, -1.36] |
| SkinCon | Specificity | 31008 | 644 | 93.41 | 94.42 | -1.00 [-1.17, -0.84] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.38 | 65.59 | -2.21 [-2.86, -1.56] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.51 | 93.58 | -1.07 [-1.26, -0.89] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.42 | 28.28 | +3.14 [-0.13, +6.69] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.69 | 97.44 | -0.75 [-1.02, -0.49] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 43.33 | +0.00 [-1.39, +1.39] |
| DDI | Acc | 656 | 656 | 64.48 | 61.74 | +2.74 [+0.15, +5.49] |
| DDI | BAcc | 656 | 656 | 65.19 | 64.85 | +0.34 [-2.61, +3.32] |
| DDI | Sensitivity | 656 | 656 | 66.67 | 71.35 | -4.68 [-9.64, +0.00] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 59.42 | +2.90 [-2.42, +8.21] |
| DDI-V-VI | BAcc | 207 | 207 | 58.02 | 59.04 | -1.02 [-7.50, +5.44] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 58.33 | -8.33 [-20.00, +2.56] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.97 | 77.67 | -1.70 [-2.83, -0.57] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.97 | 77.67 | -1.70 [-2.83, -0.58] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.27 | 70.20 | -5.93 [-7.75, -4.14] |

### q9_cfbind_hybrid_v1 minus q9_sonly_v1

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+4fdc28cc90d4d1dffc38358cff425185c2919c8262e3729e16404945bdb893c6. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+1a27a80dc3d720279cf948be526b6467b398e5fd192330594c9b77d41188c8ab.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.87 | 76.71 | -6.84 [-10.38, -3.54] |
| Derm7pt | BAcc | 395 | 395 | 58.85 | 60.13 | -1.27 [-7.79, +5.08] |
| Derm7pt | Macro F1 | 395 | 395 | 52.73 | 60.70 | -7.97 [-14.14, -1.76] |
| Derm7pt | Sensitivity | 395 | 395 | 67.33 | 64.36 | +2.97 [-3.96, +9.90] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 55.04 | 58.99 | -3.95 [-6.34, -1.67] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.80 | 93.80 | +0.00 [-0.79, +0.81] |
| SkinCon | Positive F1 | 31008 | 644 | 60.81 | 64.00 | -3.19 [-4.02, -2.34] |
| SkinCon | Specificity | 31008 | 644 | 93.41 | 95.13 | -1.72 [-1.90, -1.54] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.38 | 66.71 | -3.33 [-4.14, -2.51] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.51 | 94.35 | -1.84 [-2.04, -1.64] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.42 | 27.59 | +3.83 [-0.40, +8.27] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.69 | 97.98 | -1.29 [-1.61, -0.98] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 43.47 | -0.14 [-1.67, +1.25] |
| DDI | Acc | 656 | 656 | 64.48 | 60.52 | +3.96 [+1.52, +6.55] |
| DDI | BAcc | 656 | 656 | 65.19 | 63.64 | +1.54 [-1.05, +4.24] |
| DDI | Sensitivity | 656 | 656 | 66.67 | 70.18 | -3.51 [-7.82, +0.60] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 57.00 | +5.31 [+0.48, +10.14] |
| DDI-V-VI | BAcc | 207 | 207 | 58.02 | 57.47 | +0.55 [-4.98, +6.10] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 58.33 | -8.33 [-18.52, +1.72] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.97 | 78.60 | -2.63 [-3.70, -1.60] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.97 | 78.60 | -2.63 [-3.68, -1.60] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.27 | 71.93 | -7.67 [-9.32, -6.01] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 3.54 | 32.66 | -29.11 [-33.42, -24.56] |
| Derm7pt | BAcc | 395 | 395 | 13.33 | 15.66 | -2.33 [-7.82, +2.86] |
| Derm7pt | Macro F1 | 395 | 395 | 11.59 | 22.37 | -10.78 [-15.89, -5.70] |
| Derm7pt | Sensitivity | 395 | 395 | 0.99 | 20.79 | -19.80 [-27.72, -11.88] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.82 | 59.23 | -2.41 [-4.83, -0.06] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.66 | 92.88 | -2.23 [-3.13, -1.36] |
| SkinCon | Positive F1 | 31008 | 644 | 56.51 | 63.46 | -6.95 [-7.87, -6.03] |
| SkinCon | Specificity | 31008 | 644 | 91.31 | 94.79 | -3.47 [-3.71, -3.23] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 59.55 | 66.30 | -6.75 [-7.65, -5.87] |
| SkinCon_seen | Specificity | 24548 | 644 | 90.54 | 94.06 | -3.52 [-3.77, -3.26] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.47 | 29.01 | +0.46 [-3.90, +4.97] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.10 | 97.41 | -3.31 [-3.81, -2.84] |
| IU-Xray | Positive F1 | 607 | 338 | 85.71 | 87.23 | -1.52 [-5.68, +2.39] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.64 | -0.54 [-1.25, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 3.06 | 3.33 | -0.28 [-1.11, +0.42] |
| DDI | Acc | 656 | 656 | 55.18 | 53.51 | +1.68 [-0.91, +4.42] |
| DDI | BAcc | 656 | 656 | 58.14 | 57.58 | +0.57 [-2.17, +3.25] |
| DDI | Sensitivity | 656 | 656 | 64.33 | 66.08 | -1.75 [-6.14, +2.76] |
| DDI-V-VI | Acc | 207 | 207 | 49.76 | 46.86 | +2.90 [-2.90, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 47.66 | 48.68 | -1.02 [-7.69, +5.38] |
| DDI-V-VI | Sensitivity | 207 | 207 | 43.75 | 52.08 | -8.33 [-20.00, +2.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 71.13 | 74.37 | -3.23 [-4.33, -2.13] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 71.13 | 74.37 | -3.23 [-4.34, -2.14] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 59.47 | 66.80 | -7.33 [-9.08, -5.63] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.87 | 76.71 | -6.84 [-10.38, -3.54] |
| Derm7pt | BAcc | 395 | 395 | 58.85 | 60.13 | -1.27 [-7.79, +5.08] |
| Derm7pt | Macro F1 | 395 | 395 | 52.73 | 60.70 | -7.97 [-14.14, -1.76] |
| Derm7pt | Sensitivity | 395 | 395 | 67.33 | 64.36 | +2.97 [-3.96, +9.90] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 55.04 | 58.99 | -3.95 [-6.34, -1.67] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.80 | 93.80 | +0.00 [-0.79, +0.81] |
| SkinCon | Positive F1 | 31008 | 644 | 60.81 | 64.00 | -3.19 [-4.02, -2.34] |
| SkinCon | Specificity | 31008 | 644 | 93.41 | 95.13 | -1.72 [-1.90, -1.54] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.38 | 66.71 | -3.33 [-4.14, -2.51] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.51 | 94.35 | -1.84 [-2.04, -1.64] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.42 | 27.59 | +3.83 [-0.40, +8.27] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.69 | 97.98 | -1.29 [-1.61, -0.98] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 43.47 | -0.14 [-1.67, +1.25] |
| DDI | Acc | 656 | 656 | 64.48 | 60.52 | +3.96 [+1.52, +6.55] |
| DDI | BAcc | 656 | 656 | 65.19 | 63.64 | +1.54 [-1.05, +4.24] |
| DDI | Sensitivity | 656 | 656 | 66.67 | 70.18 | -3.51 [-7.82, +0.60] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 57.00 | +5.31 [+0.48, +10.14] |
| DDI-V-VI | BAcc | 207 | 207 | 58.02 | 57.47 | +0.55 [-4.98, +6.10] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 58.33 | -8.33 [-18.52, +1.72] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.97 | 78.60 | -2.63 [-3.70, -1.60] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.97 | 78.60 | -2.63 [-3.68, -1.60] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.27 | 71.93 | -7.67 [-9.32, -6.01] |

### q9_cfbind_hybrid_v1 minus q9_cvc_enh_v1

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+4fdc28cc90d4d1dffc38358cff425185c2919c8262e3729e16404945bdb893c6. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+1cbb4b4130c3e10566296ce32f4680f57c5362fc77237a61cce91582dc22e396.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.87 | 74.43 | -4.56 [-8.10, -1.27] |
| Derm7pt | BAcc | 395 | 395 | 58.85 | 55.56 | +3.30 [-2.73, +9.47] |
| Derm7pt | Macro F1 | 395 | 395 | 52.73 | 54.97 | -2.24 [-7.63, +3.71] |
| Derm7pt | Sensitivity | 395 | 395 | 67.33 | 61.39 | +5.94 [+0.00, +12.87] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 55.04 | 57.32 | -2.28 [-4.08, -0.54] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.80 | 94.19 | -0.39 [-1.06, +0.29] |
| SkinCon | Positive F1 | 31008 | 644 | 60.81 | 64.45 | -3.64 [-4.40, -2.88] |
| SkinCon | Specificity | 31008 | 644 | 93.41 | 95.16 | -1.75 [-1.92, -1.58] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.38 | 67.07 | -3.68 [-4.44, -2.95] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.51 | 94.39 | -1.88 [-2.08, -1.69] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.42 | 29.94 | +1.47 [-2.21, +5.38] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.69 | 97.96 | -1.27 [-1.58, -0.97] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 43.61 | -0.28 [-1.67, +1.11] |
| DDI | Acc | 656 | 656 | 64.48 | 62.20 | +2.29 [+0.00, +4.58] |
| DDI | BAcc | 656 | 656 | 65.19 | 64.59 | +0.60 [-1.90, +3.06] |
| DDI | Sensitivity | 656 | 656 | 66.67 | 69.59 | -2.92 [-7.07, +1.14] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 59.42 | +2.90 [-1.45, +7.25] |
| DDI-V-VI | BAcc | 207 | 207 | 58.02 | 57.59 | +0.43 [-5.20, +6.05] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 54.17 | -4.17 [-14.58, +5.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.97 | 78.57 | -2.60 [-3.60, -1.60] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.97 | 78.57 | -2.60 [-3.59, -1.61] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.27 | 71.20 | -6.93 [-8.54, -5.36] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 3.54 | 22.03 | -18.48 [-22.53, -14.43] |
| Derm7pt | BAcc | 395 | 395 | 13.33 | 10.26 | +3.07 [-2.00, +7.88] |
| Derm7pt | Macro F1 | 395 | 395 | 11.59 | 16.01 | -4.41 [-9.16, +0.28] |
| Derm7pt | Sensitivity | 395 | 395 | 0.99 | 13.86 | -12.87 [-19.80, -6.93] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.82 | 58.57 | -1.75 [-3.68, +0.16] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.66 | 93.51 | -2.86 [-3.80, -1.95] |
| SkinCon | Positive F1 | 31008 | 644 | 56.51 | 63.84 | -7.33 [-8.26, -6.41] |
| SkinCon | Specificity | 31008 | 644 | 91.31 | 94.86 | -3.54 [-3.79, -3.30] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 59.55 | 66.65 | -7.10 [-7.98, -6.24] |
| SkinCon_seen | Specificity | 24548 | 644 | 90.54 | 94.14 | -3.59 [-3.85, -3.33] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.47 | 29.67 | -0.20 [-4.65, +4.29] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.10 | 97.46 | -3.36 [-3.85, -2.88] |
| IU-Xray | Positive F1 | 607 | 338 | 85.71 | 87.23 | -1.52 [-5.68, +2.39] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.64 | -0.54 [-1.25, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 3.06 | 2.64 | +0.42 [+0.00, +0.97] |
| DDI | Acc | 656 | 656 | 55.18 | 55.95 | -0.76 [-3.20, +1.68] |
| DDI | BAcc | 656 | 656 | 58.14 | 59.42 | -1.27 [-3.92, +1.40] |
| DDI | Sensitivity | 656 | 656 | 64.33 | 66.67 | -2.34 [-6.76, +1.85] |
| DDI-V-VI | Acc | 207 | 207 | 49.76 | 49.76 | +0.00 [-5.31, +5.31] |
| DDI-V-VI | BAcc | 207 | 207 | 47.66 | 49.84 | -2.18 [-8.41, +4.00] |
| DDI-V-VI | Sensitivity | 207 | 207 | 43.75 | 50.00 | -6.25 [-17.39, +4.26] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 71.13 | 75.20 | -4.07 [-5.13, -3.00] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 71.13 | 75.20 | -4.07 [-5.14, -3.01] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 59.47 | 67.13 | -7.67 [-9.33, -6.04] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.87 | 74.43 | -4.56 [-8.10, -1.27] |
| Derm7pt | BAcc | 395 | 395 | 58.85 | 55.56 | +3.30 [-2.73, +9.47] |
| Derm7pt | Macro F1 | 395 | 395 | 52.73 | 54.97 | -2.24 [-7.63, +3.71] |
| Derm7pt | Sensitivity | 395 | 395 | 67.33 | 61.39 | +5.94 [+0.00, +12.87] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 55.04 | 57.32 | -2.28 [-4.08, -0.54] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.80 | 94.19 | -0.39 [-1.06, +0.29] |
| SkinCon | Positive F1 | 31008 | 644 | 60.81 | 64.45 | -3.64 [-4.40, -2.88] |
| SkinCon | Specificity | 31008 | 644 | 93.41 | 95.16 | -1.75 [-1.92, -1.58] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.38 | 67.07 | -3.68 [-4.44, -2.95] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.51 | 94.39 | -1.88 [-2.08, -1.69] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.42 | 29.94 | +1.47 [-2.21, +5.38] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.69 | 97.96 | -1.27 [-1.58, -0.97] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 43.61 | -0.28 [-1.67, +1.11] |
| DDI | Acc | 656 | 656 | 64.48 | 62.20 | +2.29 [+0.00, +4.58] |
| DDI | BAcc | 656 | 656 | 65.19 | 64.59 | +0.60 [-1.90, +3.06] |
| DDI | Sensitivity | 656 | 656 | 66.67 | 69.59 | -2.92 [-7.07, +1.14] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 59.42 | +2.90 [-1.45, +7.25] |
| DDI-V-VI | BAcc | 207 | 207 | 58.02 | 57.59 | +0.43 [-5.20, +6.05] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 54.17 | -4.17 [-14.58, +5.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.97 | 78.57 | -2.60 [-3.60, -1.60] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.97 | 78.57 | -2.60 [-3.59, -1.61] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.27 | 71.20 | -6.93 [-8.54, -5.36] |

### q9_cfbind_hybrid_v1 minus q9_cvc_acl_v4

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+4fdc28cc90d4d1dffc38358cff425185c2919c8262e3729e16404945bdb893c6. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.87 | 76.20 | -6.33 [-9.62, -3.04] |
| Derm7pt | BAcc | 395 | 395 | 58.85 | 60.73 | -1.88 [-7.39, +4.03] |
| Derm7pt | Macro F1 | 395 | 395 | 52.73 | 58.18 | -5.45 [-10.60, -0.06] |
| Derm7pt | Sensitivity | 395 | 395 | 67.33 | 62.38 | +4.95 [-0.99, +11.88] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 55.04 | 57.75 | -2.71 [-4.58, -0.89] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.80 | 93.42 | +0.39 [-0.29, +1.07] |
| SkinCon | Positive F1 | 31008 | 644 | 60.81 | 62.85 | -2.04 [-2.69, -1.39] |
| SkinCon | Specificity | 31008 | 644 | 93.41 | 94.36 | -0.94 [-1.10, -0.79] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.38 | 65.56 | -2.17 [-2.83, -1.52] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.51 | 93.52 | -1.01 [-1.19, -0.83] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.42 | 29.01 | +2.41 [-0.64, +5.69] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.69 | 97.41 | -0.72 [-0.96, -0.48] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 45.14 | -1.81 [-3.47, -0.14] |
| DDI | Acc | 656 | 656 | 64.48 | 63.57 | +0.91 [-1.22, +3.05] |
| DDI | BAcc | 656 | 656 | 65.19 | 64.95 | +0.24 [-2.00, +2.45] |
| DDI | Sensitivity | 656 | 656 | 66.67 | 67.84 | -1.17 [-4.89, +2.34] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 62.32 | +0.00 [-3.38, +3.38] |
| DDI-V-VI | BAcc | 207 | 207 | 58.02 | 58.02 | +0.00 [-4.54, +4.58] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 50.00 | +0.00 [-8.34, +8.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.97 | 78.27 | -2.30 [-3.33, -1.30] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.97 | 78.27 | -2.30 [-3.33, -1.30] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.27 | 70.40 | -6.13 [-7.78, -4.55] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 3.54 | 4.05 | -0.51 [-3.04, +1.77] |
| Derm7pt | BAcc | 395 | 395 | 13.33 | 1.67 | +11.66 [+7.04, +16.05] |
| Derm7pt | Macro F1 | 395 | 395 | 11.59 | 3.14 | +8.45 [+4.76, +12.22] |
| Derm7pt | Sensitivity | 395 | 395 | 0.99 | 1.98 | -0.99 [-4.95, +1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.82 | 58.47 | -1.65 [-3.50, +0.22] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.66 | 92.59 | -1.94 [-2.77, -1.14] |
| SkinCon | Positive F1 | 31008 | 644 | 56.51 | 62.51 | -6.00 [-6.78, -5.22] |
| SkinCon | Specificity | 31008 | 644 | 91.31 | 94.11 | -2.79 [-3.01, -2.58] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 59.55 | 65.33 | -5.78 [-6.50, -5.06] |
| SkinCon_seen | Specificity | 24548 | 644 | 90.54 | 93.30 | -2.76 [-2.99, -2.53] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.47 | 29.31 | +0.15 [-3.79, +4.25] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.10 | 97.01 | -2.91 [-3.38, -2.46] |
| IU-Xray | Positive F1 | 607 | 338 | 85.71 | 86.02 | -0.31 [-5.00, +4.30] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.64 | -0.54 [-1.24, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 3.06 | 2.08 | +0.97 [+0.28, +1.67] |
| DDI | Acc | 656 | 656 | 55.18 | 54.42 | +0.76 [-1.68, +3.20] |
| DDI | BAcc | 656 | 656 | 58.14 | 57.44 | +0.70 [-1.78, +3.31] |
| DDI | Sensitivity | 656 | 656 | 64.33 | 63.74 | +0.58 [-3.47, +4.79] |
| DDI-V-VI | Acc | 207 | 207 | 49.76 | 48.31 | +1.45 [-4.35, +7.25] |
| DDI-V-VI | BAcc | 207 | 207 | 47.66 | 46.72 | +0.94 [-5.59, +7.70] |
| DDI-V-VI | Sensitivity | 207 | 207 | 43.75 | 43.75 | +0.00 [-11.76, +11.63] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 71.13 | 71.17 | -0.03 [-1.20, +1.13] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 71.13 | 71.17 | -0.03 [-1.19, +1.15] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 59.47 | 61.80 | -2.33 [-4.16, -0.47] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.87 | 76.20 | -6.33 [-9.62, -3.04] |
| Derm7pt | BAcc | 395 | 395 | 58.85 | 60.73 | -1.88 [-7.39, +4.03] |
| Derm7pt | Macro F1 | 395 | 395 | 52.73 | 58.18 | -5.45 [-10.60, -0.06] |
| Derm7pt | Sensitivity | 395 | 395 | 67.33 | 62.38 | +4.95 [-0.99, +11.88] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 55.04 | 57.75 | -2.71 [-4.58, -0.89] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.80 | 93.42 | +0.39 [-0.29, +1.07] |
| SkinCon | Positive F1 | 31008 | 644 | 60.81 | 62.85 | -2.04 [-2.69, -1.39] |
| SkinCon | Specificity | 31008 | 644 | 93.41 | 94.36 | -0.94 [-1.10, -0.79] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.38 | 65.56 | -2.17 [-2.83, -1.52] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.51 | 93.52 | -1.01 [-1.19, -0.83] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.42 | 29.01 | +2.41 [-0.64, +5.69] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.69 | 97.41 | -0.72 [-0.96, -0.48] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 45.14 | -1.81 [-3.47, -0.14] |
| DDI | Acc | 656 | 656 | 64.48 | 63.57 | +0.91 [-1.22, +3.05] |
| DDI | BAcc | 656 | 656 | 65.19 | 64.95 | +0.24 [-2.00, +2.45] |
| DDI | Sensitivity | 656 | 656 | 66.67 | 67.84 | -1.17 [-4.89, +2.34] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 62.32 | +0.00 [-3.38, +3.38] |
| DDI-V-VI | BAcc | 207 | 207 | 58.02 | 58.02 | +0.00 [-4.54, +4.58] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 50.00 | +0.00 [-8.34, +8.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.97 | 78.27 | -2.30 [-3.33, -1.30] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.97 | 78.27 | -2.30 [-3.33, -1.30] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.27 | 70.40 | -6.13 [-7.78, -4.55] |

### q9_cfbind_hybrid_v1 minus q9_steplabel_acl_v4

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+4fdc28cc90d4d1dffc38358cff425185c2919c8262e3729e16404945bdb893c6. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+c04272f65857d128f47927f0d4cf9e185ca853801accdaf672cc8212ef99e4d0.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.87 | 75.70 | -5.82 [-9.37, -2.28] |
| Derm7pt | BAcc | 395 | 395 | 58.85 | 58.75 | +0.10 [-5.94, +6.39] |
| Derm7pt | Macro F1 | 395 | 395 | 52.73 | 58.09 | -5.36 [-11.55, +0.89] |
| Derm7pt | Sensitivity | 395 | 395 | 67.33 | 63.37 | +3.96 [-2.97, +10.89] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 55.04 | 60.21 | -5.17 [-8.63, -1.83] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.80 | 89.11 | +4.70 [+3.44, +5.97] |
| SkinCon | Positive F1 | 31008 | 644 | 60.81 | 63.17 | -2.36 [-3.03, -1.68] |
| SkinCon | Specificity | 31008 | 644 | 93.41 | 94.50 | -1.08 [-1.24, -0.92] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.38 | 65.83 | -2.45 [-3.09, -1.81] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.51 | 93.64 | -1.14 [-1.31, -0.96] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.42 | 28.95 | +2.47 [-1.18, +6.35] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.69 | 97.58 | -0.89 [-1.17, -0.62] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 87.23 | -1.21 [-4.25, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 43.33 | +0.00 [-1.39, +1.39] |
| DDI | Acc | 656 | 656 | 64.48 | 59.76 | +4.73 [+1.98, +7.47] |
| DDI | BAcc | 656 | 656 | 65.19 | 62.37 | +2.82 [-0.13, +5.79] |
| DDI | Sensitivity | 656 | 656 | 66.67 | 67.84 | -1.17 [-5.97, +3.64] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 55.07 | +7.25 [+1.93, +12.56] |
| DDI-V-VI | BAcc | 207 | 207 | 58.02 | 52.57 | +5.44 [-1.26, +12.42] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 47.92 | +2.08 [-10.26, +14.63] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.97 | 77.47 | -1.50 [-2.63, -0.37] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.97 | 77.47 | -1.50 [-2.61, -0.39] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.27 | 70.60 | -6.33 [-8.05, -4.63] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 3.54 | 31.39 | -27.85 [-32.15, -23.54] |
| Derm7pt | BAcc | 395 | 395 | 13.33 | 13.96 | -0.63 [-5.69, +4.40] |
| Derm7pt | Macro F1 | 395 | 395 | 11.59 | 19.67 | -8.08 [-12.85, -3.33] |
| Derm7pt | Sensitivity | 395 | 395 | 0.99 | 16.83 | -15.84 [-23.76, -8.91] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.82 | 60.36 | -3.54 [-6.59, -0.63] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.66 | 88.48 | +2.18 [+0.93, +3.44] |
| SkinCon | Positive F1 | 31008 | 644 | 56.51 | 62.46 | -5.95 [-6.74, -5.16] |
| SkinCon | Specificity | 31008 | 644 | 91.31 | 94.17 | -2.85 [-3.07, -2.64] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 59.55 | 65.35 | -5.80 [-6.55, -5.06] |
| SkinCon_seen | Specificity | 24548 | 644 | 90.54 | 93.37 | -2.83 [-3.05, -2.61] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.47 | 28.23 | +1.24 [-2.87, +5.53] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.10 | 97.04 | -2.94 [-3.41, -2.50] |
| IU-Xray | Positive F1 | 607 | 338 | 85.71 | 88.42 | -2.71 [-6.44, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.64 | -0.54 [-1.24, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 3.06 | 5.97 | -2.92 [-4.31, -1.67] |
| DDI | Acc | 656 | 656 | 55.18 | 56.40 | -1.22 [-3.51, +1.07] |
| DDI | BAcc | 656 | 656 | 58.14 | 60.67 | -2.53 [-4.96, -0.28] |
| DDI | Sensitivity | 656 | 656 | 64.33 | 69.59 | -5.26 [-9.20, -1.76] |
| DDI-V-VI | Acc | 207 | 207 | 49.76 | 51.69 | -1.93 [-6.76, +2.90] |
| DDI-V-VI | BAcc | 207 | 207 | 47.66 | 51.10 | -3.44 [-9.06, +1.94] |
| DDI-V-VI | Sensitivity | 207 | 207 | 43.75 | 50.00 | -6.25 [-15.91, +2.22] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 71.13 | 75.17 | -4.03 [-5.07, -3.00] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 71.13 | 75.17 | -4.03 [-5.07, -3.00] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 59.47 | 66.47 | -7.00 [-8.59, -5.44] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.87 | 75.70 | -5.82 [-9.37, -2.28] |
| Derm7pt | BAcc | 395 | 395 | 58.85 | 58.75 | +0.10 [-5.94, +6.39] |
| Derm7pt | Macro F1 | 395 | 395 | 52.73 | 58.09 | -5.36 [-11.55, +0.89] |
| Derm7pt | Sensitivity | 395 | 395 | 67.33 | 63.37 | +3.96 [-2.97, +10.89] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 55.04 | 60.21 | -5.17 [-8.63, -1.83] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.80 | 89.11 | +4.70 [+3.44, +5.97] |
| SkinCon | Positive F1 | 31008 | 644 | 60.81 | 63.17 | -2.36 [-3.03, -1.68] |
| SkinCon | Specificity | 31008 | 644 | 93.41 | 94.50 | -1.08 [-1.24, -0.92] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.38 | 65.83 | -2.45 [-3.09, -1.81] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.51 | 93.64 | -1.14 [-1.31, -0.96] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.42 | 28.95 | +2.47 [-1.18, +6.35] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.69 | 97.58 | -0.89 [-1.17, -0.62] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 87.23 | -1.21 [-4.25, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 43.33 | +0.00 [-1.39, +1.39] |
| DDI | Acc | 656 | 656 | 64.48 | 59.76 | +4.73 [+1.98, +7.47] |
| DDI | BAcc | 656 | 656 | 65.19 | 62.37 | +2.82 [-0.13, +5.79] |
| DDI | Sensitivity | 656 | 656 | 66.67 | 67.84 | -1.17 [-5.97, +3.64] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 55.07 | +7.25 [+1.93, +12.56] |
| DDI-V-VI | BAcc | 207 | 207 | 58.02 | 52.57 | +5.44 [-1.26, +12.42] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 47.92 | +2.08 [-10.26, +14.63] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.97 | 77.47 | -1.50 [-2.63, -0.37] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.97 | 77.47 | -1.50 [-2.61, -0.39] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.27 | 70.60 | -6.33 [-8.05, -4.63] |

## Start q9_cvc_enh_f015_v1 · 2026-12-21T05:02:04Z

The 70-hour guard registered q9_cvc_enh_f015_v1 at 2026-12-21T05:02:02.575585+00:00 with registered training source 003fb1209d5004cc7631ce9937c6dbd8a827cd8c. The launch revision is 000fc360e9cd2eb0b715d0ffadc8cbe3946b940a. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.15 and binding coefficient 0.0. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f.

## q9_cvc_enh_f015_v1 step=3 elapsed=0.070h · 2026-12-21T05:06:59Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.12%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,362 tokens. Mean update time was 12.92 seconds. Highest policy allocation was 41.83 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter aec9aab95503bd001374b9d937a40f0175b283925b9ae0376f7efd21214e0b96. Snapshot 933f9a8025764cb9f0d41a2396919892735d1908626f946e082a580f7ca93ac8 across 17 files. Audit f3685da9d5a07bc716e6620df05ed0acc1b175c885a9a30f57de05f08d9e437e. Signed rank receipts 430f74360f44d60c94c086fe2dc1ce64923099af487b1a83939fd25bd59c187d.

The independent receipt calculation verified 1,269 directed observations, 0 duplicate penalties, 49 attenuated responses and 323 cited and placebo comparisons. Positive unscaled contrasts occurred on 291 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.238742, mean placebo minus cited log probability 1.036804, active fraction 0.502085, and mean squared placebo drift 0.053662. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## q9_cvc_enh_f015_v1 step=181 elapsed=0.543h · 2026-12-21T05:35:21Z

Verified 181 optimizer updates and 46,336 sampled responses. Mean training accuracy was 81.10%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,765,943 tokens. Mean update time was 9.61 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 9331b3f1bcf8d211784d2d675561021d4216586f3a6d1412c6e69947ec972936. Adapter 66a056ab1187d2991803ba1c57b0aea54a73e8e9caf59a433922846858fba689. Snapshot baba1ccd7a04cbf33c1ec90759b9e3af99468349bee94f23ef539aacdaff2f67 across 17 files. Audit 400e1a3a9ad47c55b0e5c60fc3de761758ecaa853a8ccd164d9a765de4392934. Signed rank receipts 644d4f466c88f3cf2150b8da9d39d32addc4be5044328f78274c8a82e774de71.

The independent receipt calculation verified 74,383 directed observations, 13 duplicate penalties, 2,228 attenuated responses and 20,820 cited and placebo comparisons. Positive unscaled contrasts occurred on 18,716 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.282183, mean placebo minus cited log probability 1.233978, active fraction 0.543284, and mean squared placebo drift 0.083385. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## q9_cvc_enh_f015_v1 step=200 elapsed=0.591h · 2026-12-21T05:38:17Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 81.33%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,058,860 tokens. Mean update time was 9.56 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 45b83335f86b9f80a22796f7ea0ca04b46384a760b8c04a46b2c0588860bb620. Snapshot 44a7ff216a1d877333d92424eefe3f6fe36ca8b1d52ac7b39c88fa8a29ce6f4c across 17 files. Audit f25bc169b1469a2e66a1fb42e8793caae0279ef38b9c1d3e364138c9c47ee00e. Signed rank receipts 587dacd86d6b5c510e91d49ef98ea254b4bcf8092446b7d1576ff9c896b0acf9.

The independent receipt calculation verified 82,245 directed observations, 19 duplicate penalties, 2,406 attenuated responses and 23,100 cited and placebo comparisons. Positive unscaled contrasts occurred on 20,769 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.284691, mean placebo minus cited log probability 1.254935, active fraction 0.550539, and mean squared placebo drift 0.081839. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## q9_cvc_enh_f015_v1 step=390 elapsed=1.065h · 2026-12-21T06:06:48Z

Verified 390 optimizer updates and 99,840 sampled responses. Mean training accuracy was 82.20%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,009,326 tokens. Mean update time was 9.28 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 53161398171a3f11ab50eb3773aa4cf6dac0d686eb94836f31df4059548028d6. Adapter 1ce9f9986dccae3b5007df6f8f8fbed16b45bd58e8c9e1d2ed21536476cd0602. Snapshot bfeb2e2e44878f09003edfe9bbe46d87ca2d734d211a9281370dcf1332204e51 across 17 files. Audit 2388701fdf57f3aeedd634c1d8c357f485d745c0850490dfc692c8ba1f1a1553. Signed rank receipts 052dbf89fcb5c5c88c67b2e45a28981e4e86b7d471b94b2864d6fb543a9830b6.

The independent receipt calculation verified 162,030 directed observations, 30 duplicate penalties, 3,963 attenuated responses and 45,796 cited and placebo comparisons. Positive unscaled contrasts occurred on 41,158 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.325891, mean placebo minus cited log probability 1.523463, active fraction 0.571666, and mean squared placebo drift 0.126130. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## q9_cvc_enh_f015_v1 step=400 elapsed=1.090h · 2026-12-21T06:08:12Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 82.21%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,161,914 tokens. Mean update time was 9.26 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter 01ce6a04cf74b0b5863f4a32d69779f2550f68f1fdf83848c6f36fdc3fea2bdc. Snapshot f27553e9b15e4984d500bf5c492be368c3b564059e8312e224fc98146e6d9e88 across 17 files. Audit ff914a82f8fc52e78ce970053caffdf4852a5a16882fffda5e467d7096ab3022. Signed rank receipts 6aa6f4f3ccb8b9910dd4e41896520a3c436558daa6a8ab1ee701df14913ac431.

The independent receipt calculation verified 166,106 directed observations, 30 duplicate penalties, 4,054 attenuated responses and 46,972 cited and placebo comparisons. Positive unscaled contrasts occurred on 42,223 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.326501, mean placebo minus cited log probability 1.534348, active fraction 0.572960, and mean squared placebo drift 0.125998. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## q9_cvc_enh_f015_v1 step=594 elapsed=1.564h · 2026-12-21T06:36:42Z

Verified 594 optimizer updates and 152,064 sampled responses. Mean training accuracy was 82.83%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,128,395 tokens. Mean update time was 9.11 seconds. Highest policy allocation was 42.61 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7d58fa179bfffc89caf1c6caaab7c6804a011618a2ce4fae07f034a9f94e8a91. Adapter 2b7029b1a90b3da68e42308d7df3f7788398a0a63983a811d2d9c4c130bc7e5c. Snapshot 710947e4c8bfdab8f628a2eb7254b3f76f1b7621b7d01d53567d859f04dc3f63 across 17 files. Audit 9c27e25ea2c1d6057fd7758a9d055b9d62d6673a992830007c73a5bd1fd0be84. Signed rank receipts 8b0aba7b8f884ae32c7e24d85a976cbac86d06f7ba704cf9376a434fa735ae07.

The independent receipt calculation verified 245,225 directed observations, 42 duplicate penalties, 5,593 attenuated responses and 70,344 cited and placebo comparisons. Positive unscaled contrasts occurred on 63,416 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.352555, mean placebo minus cited log probability 1.696253, active fraction 0.576028, and mean squared placebo drift 0.166076. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## q9_cvc_enh_f015_v1 step=600 elapsed=1.578h · 2026-12-21T06:37:33Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 82.86%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,219,094 tokens. Mean update time was 9.10 seconds. Highest policy allocation was 42.61 GiB. Status COMPLETED.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 3eb8206e3a02c25b335264fbb02e141083bf2851a4363e7797e4b6e5b324e8a9. Snapshot 5bf5f4a3d74c37bdd702aabe82c0cb0092afa56a1299caaea444d2aebf2563ea across 13 files. Audit 24fa8d4e696438b1177e05179ea4a93b61369f8347f8254b0a1ef1fadb6abdde. Signed rank receipts 0e740188cdb7a4a6b7d718fe81d7a4044540e0e2bda7cc87a52a4f9ece071369.

The independent receipt calculation verified 247,614 directed observations, 42 duplicate penalties, 5,630 attenuated responses and 71,084 cited and placebo comparisons. Positive unscaled contrasts occurred on 64,085 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.352725, mean placebo minus cited log probability 1.698633, active fraction 0.576816, and mean squared placebo drift 0.165387. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## Start q9_cvc_enh_f015_v1 clinical evaluation · 2026-12-21T06:37:51Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_cvc_enh_f015_v1. Adapter SHA-256 is 3eb8206e3a02c25b335264fbb02e141083bf2851a4363e7797e4b6e5b324e8a9.

## Verify first answers for q9_cvc_enh_f015_v1 · 2026-12-21T06:51:11Z

Qwen3.5-9B with CausalDDx-Scalar-015-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,161 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 295 | 20.76 | 9.91 | 15.61 | 14.85 | — | — |
| Derm7pt | structured | 395 | 0 | 73.92 | 56.80 | 55.23 | 59.41 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 73.92 | 56.80 | 55.23 | 59.41 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 81.92 | — | 48.11 | — | 94.05 | 56.29 |
| Derm7pt checklist | structured | 2765 | 0 | 81.48 | — | 45.77 | — | 94.48 | 54.04 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 81.48 | — | 45.77 | — | 94.48 | 54.04 |
| SkinCon | raw | 31008 | 0 | 93.88 | — | 34.02 | — | 94.69 | 63.47 |
| SkinCon | structured | 31008 | 0 | 94.16 | — | 33.23 | — | 95.06 | 64.22 |
| SkinCon | structured-closed-retry | 31008 | 0 | 94.16 | — | 33.23 | — | 95.06 | 64.22 |
| IU-Xray | raw | 607 | 0 | 97.86 | — | 57.26 | — | 99.64 | 86.02 |
| IU-Xray | structured | 607 | 0 | 97.86 | — | 57.26 | — | 99.64 | 86.02 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.86 | — | 57.26 | — | 99.64 | 86.02 |
| MedThinkVQA | raw | 720 | 661 | 3.33 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 43.47 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 43.47 | — | — | — | — | — |
| DDI | raw | 656 | 54 | 56.40 | 59.73 | 56.76 | 66.67 | — | — |
| DDI V–VI | raw | 207 | 34 | 49.28 | 49.53 | 49.82 | 50.00 | — | — |
| DDI | structured | 656 | 0 | 63.87 | 66.10 | 61.04 | 70.76 | — | — |
| DDI V–VI | structured | 207 | 0 | 61.84 | 59.89 | 56.24 | 56.25 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 63.87 | 66.10 | 61.04 | 70.76 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 61.84 | 59.89 | 56.24 | 56.25 | — | — |
| Fitzpatrick17k | raw | 3000 | 151 | 74.67 | 74.67 | 76.41 | 66.73 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 78.03 | 78.03 | 77.92 | 71.00 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 78.03 | 78.03 | 77.92 | 71.00 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 2.22e-16 before rounding. Adapter 3eb8206e3a02c25b335264fbb02e141083bf2851a4363e7797e4b6e5b324e8a9. Prediction set d7a63d231625daa7af7879298e6dedae0bf3c5252dc4c0cd994c8505f57279b5. Clinical replay a063601570558153fdb5b42027698fbe7a25c4d7fe9ad582d51476d696d1ca16.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 35837bd10a6a3b31a8c1368db06fc5f0dd2a4f9ca7a863c049226054c6988a18 | 8bc1e5aa4cc1225f6060e3dcb1339dc90ae3d269a570cf370a857216680570de | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 465e5096e9fd5dc9bbdda6f0e31a0acc49bc2fe847f5447491ce900ea72936af | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 342a97d68670dea53cd0ee7bd6c5896cfa19fa1728f629c6ec279d69e2136a22 | 3d2e8aa0f37b9cb9f4857b7a3458a31c7abe1fc0b281290b84a44448d0f838c4 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | f5e5aac31907f67e3c24f4e896d7b08deef685affa32059326ddbac57fd31d8c | e6919cfaae4e37e9ced945e7f299fad55d6af690fed573c760a107081fcd8c2a | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | 989e5371df237d037062167caaa85cfd8ade13ee209933622369f84d931ea111 | 8cc3dbc9f1cd1e8d6ad831a7ea4ad9d079a366ba896c1e07f5b9638b4b5f46f9 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 132620e853ce2d17a349f9c965679bab6cdf959a1c8411723a0165b368c9dc2c | 55b28eeef6b1b70899e3abe780918c5bacb6d5a58863ced0566ffcdec852cac5 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 9e8dbd1e609cea03a7e21047e7a5e6afb55659e621a8ef30d5cfd2c8f889ecbf | d7ee108799c7309f90251658a0495206c9fe4b6b76435f0361f3ecd052b5876c | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Start mg4_cvc_enh_f015_v1 · 2026-12-21T06:51:33Z

The 70-hour guard registered mg4_cvc_enh_f015_v1 at 2026-12-21T06:51:31.223508+00:00 with registered training source 003fb1209d5004cc7631ce9937c6dbd8a827cd8c. The launch revision is 000fc360e9cd2eb0b715d0ffadc8cbe3946b940a. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.15 and binding coefficient 0.0. Reader support. The paired intervention flag is True. The training recipe is cd782a93824ed3ab2d91f7723201f23e8688dc0014c983b6a868c77e868b08c6.

## Pair clinical outcomes for q9_cvc_enh_f015_v1 · 2026-12-21T06:52:28Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 2e9e8dc68d287e944d602ad966ebe1c5eae668a0fee1b9502423dee209a8ba2a.

### q9_cvc_enh_f015_v1 minus q9_outcome_acl_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+3eb8206e3a02c25b335264fbb02e141083bf2851a4363e7797e4b6e5b324e8a9. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 74.94 | -1.01 [-2.78, +0.76] |
| Derm7pt | BAcc | 395 | 395 | 56.80 | 57.20 | -0.40 [-3.91, +3.75] |
| Derm7pt | Macro F1 | 395 | 395 | 55.23 | 55.76 | -0.52 [-4.15, +3.50] |
| Derm7pt | Sensitivity | 395 | 395 | 59.41 | 60.40 | -0.99 [-4.95, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.04 | 61.98 | -7.94 [-10.77, -5.29] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.48 | 89.21 | +5.28 [+4.25, +6.35] |
| SkinCon | Positive F1 | 31008 | 644 | 64.22 | 62.85 | +1.37 [+0.82, +1.91] |
| SkinCon | Specificity | 31008 | 644 | 95.06 | 94.42 | +0.64 [+0.53, +0.75] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.77 | 65.59 | +1.17 [+0.62, +1.73] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.26 | 93.58 | +0.68 [+0.55, +0.81] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.42 | 28.28 | +2.14 [-0.07, +4.27] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.96 | 97.44 | +0.52 [+0.32, +0.73] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 43.33 | +0.14 [-0.97, +1.25] |
| DDI | Acc | 656 | 656 | 63.87 | 61.74 | +2.13 [-0.30, +4.57] |
| DDI | BAcc | 656 | 656 | 66.10 | 64.85 | +1.25 [-1.49, +3.98] |
| DDI | Sensitivity | 656 | 656 | 70.76 | 71.35 | -0.58 [-5.23, +4.09] |
| DDI-V-VI | Acc | 207 | 207 | 61.84 | 59.42 | +2.42 [-1.93, +6.76] |
| DDI-V-VI | BAcc | 207 | 207 | 59.89 | 59.04 | +0.85 [-5.01, +6.68] |
| DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 58.33 | -2.08 [-13.04, +8.89] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.03 | 77.67 | +0.37 [-0.60, +1.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.03 | 77.67 | +0.37 [-0.60, +1.33] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.00 | 70.20 | +0.80 [-0.73, +2.33] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 20.76 | 21.27 | -0.51 [-3.29, +2.28] |
| Derm7pt | BAcc | 395 | 395 | 9.91 | 9.56 | +0.35 [-0.96, +1.71] |
| Derm7pt | Macro F1 | 395 | 395 | 15.61 | 14.98 | +0.62 [-1.15, +2.44] |
| Derm7pt | Sensitivity | 395 | 395 | 14.85 | 9.90 | +4.95 [+0.00, +9.90] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.29 | 61.95 | -5.66 [-8.50, -3.00] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.05 | 88.00 | +6.05 [+4.94, +7.25] |
| SkinCon | Positive F1 | 31008 | 644 | 63.47 | 62.00 | +1.47 [+0.97, +1.98] |
| SkinCon | Specificity | 31008 | 644 | 94.69 | 94.04 | +0.66 [+0.54, +0.77] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.24 | 64.91 | +1.32 [+0.81, +1.85] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.95 | 93.25 | +0.70 [+0.58, +0.84] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.15 | 28.04 | +2.11 [+0.62, +3.65] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.38 | 96.90 | +0.48 [+0.25, +0.70] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 87.23 | -1.21 [-4.25, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 3.33 | 5.28 | -1.94 [-3.06, -0.97] |
| DDI | Acc | 656 | 656 | 56.40 | 58.54 | -2.13 [-4.42, +0.30] |
| DDI | BAcc | 656 | 656 | 59.73 | 62.49 | -2.77 [-5.34, -0.30] |
| DDI | Sensitivity | 656 | 656 | 66.67 | 70.76 | -4.09 [-8.28, +0.00] |
| DDI-V-VI | Acc | 207 | 207 | 49.28 | 54.59 | -5.31 [-10.14, -0.48] |
| DDI-V-VI | BAcc | 207 | 207 | 49.53 | 54.44 | -4.91 [-10.79, +0.73] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 54.17 | -4.17 [-14.58, +5.72] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 74.67 | 75.63 | -0.97 [-1.90, -0.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 74.67 | 75.63 | -0.97 [-1.90, -0.06] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.73 | 67.20 | -0.47 [-1.88, +0.92] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 74.94 | -1.01 [-2.78, +0.76] |
| Derm7pt | BAcc | 395 | 395 | 56.80 | 57.20 | -0.40 [-3.91, +3.75] |
| Derm7pt | Macro F1 | 395 | 395 | 55.23 | 55.59 | -0.36 [-3.99, +3.64] |
| Derm7pt | Sensitivity | 395 | 395 | 59.41 | 60.40 | -0.99 [-4.95, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.04 | 61.98 | -7.94 [-10.77, -5.29] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.48 | 89.21 | +5.28 [+4.25, +6.35] |
| SkinCon | Positive F1 | 31008 | 644 | 64.22 | 62.85 | +1.37 [+0.82, +1.91] |
| SkinCon | Specificity | 31008 | 644 | 95.06 | 94.42 | +0.64 [+0.53, +0.75] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.77 | 65.59 | +1.17 [+0.62, +1.73] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.26 | 93.58 | +0.68 [+0.55, +0.81] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.42 | 28.28 | +2.14 [-0.07, +4.27] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.96 | 97.44 | +0.52 [+0.32, +0.73] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 43.33 | +0.14 [-0.97, +1.25] |
| DDI | Acc | 656 | 656 | 63.87 | 61.74 | +2.13 [-0.30, +4.57] |
| DDI | BAcc | 656 | 656 | 66.10 | 64.85 | +1.25 [-1.49, +3.98] |
| DDI | Sensitivity | 656 | 656 | 70.76 | 71.35 | -0.58 [-5.23, +4.09] |
| DDI-V-VI | Acc | 207 | 207 | 61.84 | 59.42 | +2.42 [-1.93, +6.76] |
| DDI-V-VI | BAcc | 207 | 207 | 59.89 | 59.04 | +0.85 [-5.01, +6.68] |
| DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 58.33 | -2.08 [-13.04, +8.89] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.03 | 77.67 | +0.37 [-0.60, +1.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.03 | 77.67 | +0.37 [-0.60, +1.33] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.00 | 70.20 | +0.80 [-0.73, +2.33] |

### q9_cvc_enh_f015_v1 minus q9_sonly_v1

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+3eb8206e3a02c25b335264fbb02e141083bf2851a4363e7797e4b6e5b324e8a9. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+1a27a80dc3d720279cf948be526b6467b398e5fd192330594c9b77d41188c8ab.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 76.71 | -2.78 [-5.06, -0.51] |
| Derm7pt | BAcc | 395 | 395 | 56.80 | 60.13 | -3.32 [-9.73, +3.19] |
| Derm7pt | Macro F1 | 395 | 395 | 55.23 | 60.70 | -5.47 [-12.07, +1.24] |
| Derm7pt | Sensitivity | 395 | 395 | 59.41 | 64.36 | -4.95 [-9.90, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.04 | 58.99 | -4.95 [-7.11, -2.99] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.48 | 93.80 | +0.68 [+0.15, +1.22] |
| SkinCon | Positive F1 | 31008 | 644 | 64.22 | 64.00 | +0.22 [-0.21, +0.65] |
| SkinCon | Specificity | 31008 | 644 | 95.06 | 95.13 | -0.07 [-0.16, +0.01] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.77 | 66.71 | +0.06 [-0.37, +0.49] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.26 | 94.35 | -0.09 [-0.18, +0.01] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.42 | 27.59 | +2.84 [+0.67, +5.44] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.96 | 97.98 | -0.02 [-0.18, +0.14] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 43.47 | +0.00 [-0.83, +0.83] |
| DDI | Acc | 656 | 656 | 63.87 | 60.52 | +3.35 [+1.68, +5.18] |
| DDI | BAcc | 656 | 656 | 66.10 | 63.64 | +2.46 [+0.78, +4.21] |
| DDI | Sensitivity | 656 | 656 | 70.76 | 70.18 | +0.58 [-1.89, +3.18] |
| DDI-V-VI | Acc | 207 | 207 | 61.84 | 57.00 | +4.83 [+1.45, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 59.89 | 57.47 | +2.42 [-1.70, +6.61] |
| DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 58.33 | -2.08 [-9.52, +4.76] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.03 | 78.60 | -0.57 [-1.17, +0.00] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.03 | 78.60 | -0.57 [-1.16, +0.01] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.00 | 71.93 | -0.93 [-1.91, +0.00] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 20.76 | 32.66 | -11.90 [-15.44, -8.35] |
| Derm7pt | BAcc | 395 | 395 | 9.91 | 15.66 | -5.75 [-7.92, -3.83] |
| Derm7pt | Macro F1 | 395 | 395 | 15.61 | 22.37 | -6.76 [-9.89, -4.05] |
| Derm7pt | Sensitivity | 395 | 395 | 14.85 | 20.79 | -5.94 [-11.88, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.29 | 59.23 | -2.94 [-5.17, -0.89] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.05 | 92.88 | +1.16 [+0.53, +1.83] |
| SkinCon | Positive F1 | 31008 | 644 | 63.47 | 63.46 | +0.01 [-0.38, +0.42] |
| SkinCon | Specificity | 31008 | 644 | 94.69 | 94.79 | -0.09 [-0.18, -0.01] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.24 | 66.30 | -0.07 [-0.49, +0.36] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.95 | 94.06 | -0.11 [-0.21, -0.01] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.15 | 29.01 | +1.14 [-0.28, +2.91] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.38 | 97.41 | -0.03 [-0.16, +0.10] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 87.23 | -1.21 [-4.14, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 3.33 | 3.33 | +0.00 [-0.56, +0.56] |
| DDI | Acc | 656 | 656 | 56.40 | 53.51 | +2.90 [+1.37, +4.57] |
| DDI | BAcc | 656 | 656 | 59.73 | 57.58 | +2.15 [+0.51, +3.78] |
| DDI | Sensitivity | 656 | 656 | 66.67 | 66.08 | +0.58 [-1.90, +3.12] |
| DDI-V-VI | Acc | 207 | 207 | 49.28 | 46.86 | +2.42 [-0.97, +5.80] |
| DDI-V-VI | BAcc | 207 | 207 | 49.53 | 48.68 | +0.85 [-3.32, +4.82] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 52.08 | -2.08 [-9.52, +4.76] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 74.67 | 74.37 | +0.30 [-0.40, +1.00] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 74.67 | 74.37 | +0.30 [-0.40, +1.00] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.73 | 66.80 | -0.07 [-1.14, +1.00] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 76.71 | -2.78 [-5.06, -0.51] |
| Derm7pt | BAcc | 395 | 395 | 56.80 | 60.13 | -3.32 [-9.73, +3.19] |
| Derm7pt | Macro F1 | 395 | 395 | 55.23 | 60.70 | -5.47 [-12.07, +1.24] |
| Derm7pt | Sensitivity | 395 | 395 | 59.41 | 64.36 | -4.95 [-9.90, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.04 | 58.99 | -4.95 [-7.11, -2.99] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.48 | 93.80 | +0.68 [+0.15, +1.22] |
| SkinCon | Positive F1 | 31008 | 644 | 64.22 | 64.00 | +0.22 [-0.21, +0.65] |
| SkinCon | Specificity | 31008 | 644 | 95.06 | 95.13 | -0.07 [-0.16, +0.01] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.77 | 66.71 | +0.06 [-0.37, +0.49] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.26 | 94.35 | -0.09 [-0.18, +0.01] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.42 | 27.59 | +2.84 [+0.67, +5.44] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.96 | 97.98 | -0.02 [-0.18, +0.14] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 43.47 | +0.00 [-0.83, +0.83] |
| DDI | Acc | 656 | 656 | 63.87 | 60.52 | +3.35 [+1.68, +5.18] |
| DDI | BAcc | 656 | 656 | 66.10 | 63.64 | +2.46 [+0.78, +4.21] |
| DDI | Sensitivity | 656 | 656 | 70.76 | 70.18 | +0.58 [-1.89, +3.18] |
| DDI-V-VI | Acc | 207 | 207 | 61.84 | 57.00 | +4.83 [+1.45, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 59.89 | 57.47 | +2.42 [-1.70, +6.61] |
| DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 58.33 | -2.08 [-9.52, +4.76] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.03 | 78.60 | -0.57 [-1.17, +0.00] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.03 | 78.60 | -0.57 [-1.16, +0.01] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.00 | 71.93 | -0.93 [-1.91, +0.00] |

### q9_cvc_enh_f015_v1 minus q9_cvc_enh_v1

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+3eb8206e3a02c25b335264fbb02e141083bf2851a4363e7797e4b6e5b324e8a9. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+1cbb4b4130c3e10566296ce32f4680f57c5362fc77237a61cce91582dc22e396.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 74.43 | -0.51 [-2.03, +1.01] |
| Derm7pt | BAcc | 395 | 395 | 56.80 | 55.56 | +1.25 [-2.70, +5.80] |
| Derm7pt | Macro F1 | 395 | 395 | 55.23 | 54.97 | +0.26 [-3.46, +4.59] |
| Derm7pt | Sensitivity | 395 | 395 | 59.41 | 61.39 | -1.98 [-5.94, +1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.04 | 57.32 | -3.28 [-4.91, -1.70] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.48 | 94.19 | +0.29 [-0.24, +0.83] |
| SkinCon | Positive F1 | 31008 | 644 | 64.22 | 64.45 | -0.24 [-0.62, +0.14] |
| SkinCon | Specificity | 31008 | 644 | 95.06 | 95.16 | -0.10 [-0.18, -0.03] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.77 | 67.07 | -0.30 [-0.68, +0.08] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.26 | 94.39 | -0.13 [-0.21, -0.04] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.42 | 29.94 | +0.48 [-1.62, +2.66] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.96 | 97.96 | +0.00 [-0.13, +0.13] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 43.61 | -0.14 [-0.83, +0.56] |
| DDI | Acc | 656 | 656 | 63.87 | 62.20 | +1.68 [+0.15, +3.35] |
| DDI | BAcc | 656 | 656 | 66.10 | 64.59 | +1.51 [-0.18, +3.27] |
| DDI | Sensitivity | 656 | 656 | 70.76 | 69.59 | +1.17 [-1.69, +4.02] |
| DDI-V-VI | Acc | 207 | 207 | 61.84 | 59.42 | +2.42 [+0.00, +5.31] |
| DDI-V-VI | BAcc | 207 | 207 | 59.89 | 57.59 | +2.30 [-1.40, +6.20] |
| DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 54.17 | +2.08 [-4.55, +9.52] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.03 | 78.57 | -0.53 [-1.13, +0.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.03 | 78.57 | -0.53 [-1.14, +0.07] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.00 | 71.20 | -0.20 [-1.17, +0.75] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 20.76 | 22.03 | -1.27 [-3.29, +0.51] |
| Derm7pt | BAcc | 395 | 395 | 9.91 | 10.26 | -0.35 [-1.26, +0.56] |
| Derm7pt | Macro F1 | 395 | 395 | 15.61 | 16.01 | -0.40 [-1.59, +0.84] |
| Derm7pt | Sensitivity | 395 | 395 | 14.85 | 13.86 | +0.99 [-1.98, +3.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.29 | 58.57 | -2.28 [-3.76, -0.84] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.05 | 93.51 | +0.53 [-0.10, +1.18] |
| SkinCon | Positive F1 | 31008 | 644 | 63.47 | 63.84 | -0.37 [-0.75, +0.01] |
| SkinCon | Specificity | 31008 | 644 | 94.69 | 94.86 | -0.16 [-0.24, -0.09] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.24 | 66.65 | -0.42 [-0.81, -0.01] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.95 | 94.14 | -0.18 [-0.27, -0.10] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.15 | 29.67 | +0.48 [-0.69, +1.98] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.38 | 97.46 | -0.08 [-0.21, +0.03] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 87.23 | -1.21 [-4.14, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 3.33 | 2.64 | +0.69 [+0.14, +1.39] |
| DDI | Acc | 656 | 656 | 56.40 | 55.95 | +0.46 [-1.22, +2.13] |
| DDI | BAcc | 656 | 656 | 59.73 | 59.42 | +0.31 [-1.22, +1.82] |
| DDI | Sensitivity | 656 | 656 | 66.67 | 66.67 | +0.00 [-2.33, +2.29] |
| DDI-V-VI | Acc | 207 | 207 | 49.28 | 49.76 | -0.48 [-3.38, +2.42] |
| DDI-V-VI | BAcc | 207 | 207 | 49.53 | 49.84 | -0.31 [-3.65, +3.01] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 50.00 | +0.00 [-6.00, +6.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 74.67 | 75.20 | -0.53 [-1.17, +0.10] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 74.67 | 75.20 | -0.53 [-1.17, +0.10] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.73 | 67.13 | -0.40 [-1.37, +0.58] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 74.43 | -0.51 [-2.03, +1.01] |
| Derm7pt | BAcc | 395 | 395 | 56.80 | 55.56 | +1.25 [-2.70, +5.80] |
| Derm7pt | Macro F1 | 395 | 395 | 55.23 | 54.97 | +0.26 [-3.46, +4.59] |
| Derm7pt | Sensitivity | 395 | 395 | 59.41 | 61.39 | -1.98 [-5.94, +1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.04 | 57.32 | -3.28 [-4.91, -1.70] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.48 | 94.19 | +0.29 [-0.24, +0.83] |
| SkinCon | Positive F1 | 31008 | 644 | 64.22 | 64.45 | -0.24 [-0.62, +0.14] |
| SkinCon | Specificity | 31008 | 644 | 95.06 | 95.16 | -0.10 [-0.18, -0.03] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.77 | 67.07 | -0.30 [-0.68, +0.08] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.26 | 94.39 | -0.13 [-0.21, -0.04] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.42 | 29.94 | +0.48 [-1.62, +2.66] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.96 | 97.96 | +0.00 [-0.13, +0.13] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 43.61 | -0.14 [-0.83, +0.56] |
| DDI | Acc | 656 | 656 | 63.87 | 62.20 | +1.68 [+0.15, +3.35] |
| DDI | BAcc | 656 | 656 | 66.10 | 64.59 | +1.51 [-0.18, +3.27] |
| DDI | Sensitivity | 656 | 656 | 70.76 | 69.59 | +1.17 [-1.69, +4.02] |
| DDI-V-VI | Acc | 207 | 207 | 61.84 | 59.42 | +2.42 [+0.00, +5.31] |
| DDI-V-VI | BAcc | 207 | 207 | 59.89 | 57.59 | +2.30 [-1.40, +6.20] |
| DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 54.17 | +2.08 [-4.55, +9.52] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.03 | 78.57 | -0.53 [-1.13, +0.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.03 | 78.57 | -0.53 [-1.14, +0.07] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.00 | 71.20 | -0.20 [-1.17, +0.75] |

### q9_cvc_enh_f015_v1 minus q9_cvc_acl_v4

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+3eb8206e3a02c25b335264fbb02e141083bf2851a4363e7797e4b6e5b324e8a9. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 76.20 | -2.28 [-4.30, -0.25] |
| Derm7pt | BAcc | 395 | 395 | 56.80 | 60.73 | -3.93 [-8.01, +0.59] |
| Derm7pt | Macro F1 | 395 | 395 | 55.23 | 58.18 | -2.95 [-7.10, +1.49] |
| Derm7pt | Sensitivity | 395 | 395 | 59.41 | 62.38 | -2.97 [-6.93, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.04 | 57.75 | -3.71 [-5.40, -2.09] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.48 | 93.42 | +1.06 [+0.57, +1.59] |
| SkinCon | Positive F1 | 31008 | 644 | 64.22 | 62.85 | +1.37 [+0.85, +1.89] |
| SkinCon | Specificity | 31008 | 644 | 95.06 | 94.36 | +0.70 [+0.60, +0.81] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.77 | 65.56 | +1.21 [+0.68, +1.75] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.26 | 93.52 | +0.74 [+0.62, +0.87] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.42 | 29.01 | +1.41 [-0.54, +3.11] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.96 | 97.41 | +0.56 [+0.37, +0.75] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 45.14 | -1.67 [-3.06, -0.28] |
| DDI | Acc | 656 | 656 | 63.87 | 63.57 | +0.30 [-1.52, +2.29] |
| DDI | BAcc | 656 | 656 | 66.10 | 64.95 | +1.15 [-0.87, +3.25] |
| DDI | Sensitivity | 656 | 656 | 70.76 | 67.84 | +2.92 [-0.55, +6.41] |
| DDI-V-VI | Acc | 207 | 207 | 61.84 | 62.32 | -0.48 [-3.86, +2.90] |
| DDI-V-VI | BAcc | 207 | 207 | 59.89 | 58.02 | +1.87 [-1.72, +6.06] |
| DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 50.00 | +6.25 [+0.00, +14.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.03 | 78.27 | -0.23 [-1.03, +0.57] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.03 | 78.27 | -0.23 [-1.03, +0.57] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.00 | 70.40 | +0.60 [-0.66, +1.90] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 20.76 | 4.05 | +16.71 [+13.16, +20.25] |
| Derm7pt | BAcc | 395 | 395 | 9.91 | 1.67 | +8.23 [+6.15, +10.51] |
| Derm7pt | Macro F1 | 395 | 395 | 15.61 | 3.14 | +12.46 [+9.22, +15.89] |
| Derm7pt | Sensitivity | 395 | 395 | 14.85 | 1.98 | +12.87 [+6.93, +19.80] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.29 | 58.47 | -2.18 [-3.74, -0.67] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.05 | 92.59 | +1.45 [+0.83, +2.14] |
| SkinCon | Positive F1 | 31008 | 644 | 63.47 | 62.51 | +0.96 [+0.46, +1.47] |
| SkinCon | Specificity | 31008 | 644 | 94.69 | 94.11 | +0.59 [+0.49, +0.69] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.24 | 65.33 | +0.91 [+0.39, +1.42] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.95 | 93.30 | +0.65 [+0.53, +0.76] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.15 | 29.31 | +0.84 [-1.39, +2.91] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.38 | 97.01 | +0.37 [+0.21, +0.53] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 3.33 | 2.08 | +1.25 [+0.56, +2.08] |
| DDI | Acc | 656 | 656 | 56.40 | 54.42 | +1.98 [+0.00, +4.12] |
| DDI | BAcc | 656 | 656 | 59.73 | 57.44 | +2.29 [+0.38, +4.33] |
| DDI | Sensitivity | 656 | 656 | 66.67 | 63.74 | +2.92 [+0.00, +6.02] |
| DDI-V-VI | Acc | 207 | 207 | 49.28 | 48.31 | +0.97 [-2.42, +4.35] |
| DDI-V-VI | BAcc | 207 | 207 | 49.53 | 46.72 | +2.81 [-0.88, +7.20] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 43.75 | +6.25 [+0.00, +14.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 74.67 | 71.17 | +3.50 [+2.47, +4.50] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 74.67 | 71.17 | +3.50 [+2.47, +4.51] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.73 | 61.80 | +4.93 [+3.46, +6.41] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 76.20 | -2.28 [-4.30, -0.25] |
| Derm7pt | BAcc | 395 | 395 | 56.80 | 60.73 | -3.93 [-8.01, +0.59] |
| Derm7pt | Macro F1 | 395 | 395 | 55.23 | 58.18 | -2.95 [-7.10, +1.49] |
| Derm7pt | Sensitivity | 395 | 395 | 59.41 | 62.38 | -2.97 [-6.93, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.04 | 57.75 | -3.71 [-5.40, -2.09] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.48 | 93.42 | +1.06 [+0.57, +1.59] |
| SkinCon | Positive F1 | 31008 | 644 | 64.22 | 62.85 | +1.37 [+0.85, +1.89] |
| SkinCon | Specificity | 31008 | 644 | 95.06 | 94.36 | +0.70 [+0.60, +0.81] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.77 | 65.56 | +1.21 [+0.68, +1.75] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.26 | 93.52 | +0.74 [+0.62, +0.87] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.42 | 29.01 | +1.41 [-0.54, +3.11] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.96 | 97.41 | +0.56 [+0.37, +0.75] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 45.14 | -1.67 [-3.06, -0.28] |
| DDI | Acc | 656 | 656 | 63.87 | 63.57 | +0.30 [-1.52, +2.29] |
| DDI | BAcc | 656 | 656 | 66.10 | 64.95 | +1.15 [-0.87, +3.25] |
| DDI | Sensitivity | 656 | 656 | 70.76 | 67.84 | +2.92 [-0.55, +6.41] |
| DDI-V-VI | Acc | 207 | 207 | 61.84 | 62.32 | -0.48 [-3.86, +2.90] |
| DDI-V-VI | BAcc | 207 | 207 | 59.89 | 58.02 | +1.87 [-1.72, +6.06] |
| DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 50.00 | +6.25 [+0.00, +14.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.03 | 78.27 | -0.23 [-1.03, +0.57] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.03 | 78.27 | -0.23 [-1.03, +0.57] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.00 | 70.40 | +0.60 [-0.66, +1.90] |

### q9_cvc_enh_f015_v1 minus q9_steplabel_acl_v4

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+3eb8206e3a02c25b335264fbb02e141083bf2851a4363e7797e4b6e5b324e8a9. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+c04272f65857d128f47927f0d4cf9e185ca853801accdaf672cc8212ef99e4d0.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 75.70 | -1.77 [-3.54, +0.00] |
| Derm7pt | BAcc | 395 | 395 | 56.80 | 58.75 | -1.95 [-4.98, +1.47] |
| Derm7pt | Macro F1 | 395 | 395 | 55.23 | 58.09 | -2.86 [-5.74, -0.12] |
| Derm7pt | Sensitivity | 395 | 395 | 59.41 | 63.37 | -3.96 [-7.92, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.04 | 60.21 | -6.17 [-9.46, -3.03] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.48 | 89.11 | +5.37 [+4.26, +6.54] |
| SkinCon | Positive F1 | 31008 | 644 | 64.22 | 63.17 | +1.05 [+0.49, +1.60] |
| SkinCon | Specificity | 31008 | 644 | 95.06 | 94.50 | +0.57 [+0.46, +0.68] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.77 | 65.83 | +0.93 [+0.38, +1.49] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.26 | 93.64 | +0.62 [+0.49, +0.75] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.42 | 28.95 | +1.48 [-1.05, +4.00] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.96 | 97.58 | +0.38 [+0.19, +0.58] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 87.23 | -1.21 [-4.25, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 43.33 | +0.14 [-1.11, +1.39] |
| DDI | Acc | 656 | 656 | 63.87 | 59.76 | +4.12 [+1.52, +6.86] |
| DDI | BAcc | 656 | 656 | 66.10 | 62.37 | +3.73 [+0.80, +6.76] |
| DDI | Sensitivity | 656 | 656 | 70.76 | 67.84 | +2.92 [-1.97, +7.90] |
| DDI-V-VI | Acc | 207 | 207 | 61.84 | 55.07 | +6.76 [+1.93, +12.08] |
| DDI-V-VI | BAcc | 207 | 207 | 59.89 | 52.57 | +7.31 [+0.47, +14.39] |
| DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 47.92 | +8.33 [-4.35, +21.28] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.03 | 77.47 | +0.57 [-0.37, +1.50] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.03 | 77.47 | +0.57 [-0.38, +1.50] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.00 | 70.60 | +0.40 [-1.06, +1.84] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 20.76 | 31.39 | -10.63 [-14.18, -7.09] |
| Derm7pt | BAcc | 395 | 395 | 9.91 | 13.96 | -4.05 [-5.53, -2.60] |
| Derm7pt | Macro F1 | 395 | 395 | 15.61 | 19.67 | -4.06 [-5.79, -2.41] |
| Derm7pt | Sensitivity | 395 | 395 | 14.85 | 16.83 | -1.98 [-5.94, +1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.29 | 60.36 | -4.06 [-7.28, -1.00] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.05 | 88.48 | +5.57 [+4.36, +6.83] |
| SkinCon | Positive F1 | 31008 | 644 | 63.47 | 62.46 | +1.01 [+0.48, +1.54] |
| SkinCon | Specificity | 31008 | 644 | 94.69 | 94.17 | +0.52 [+0.41, +0.64] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.24 | 65.35 | +0.89 [+0.35, +1.44] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.95 | 93.37 | +0.58 [+0.45, +0.71] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.15 | 28.23 | +1.92 [-0.09, +3.94] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.38 | 97.04 | +0.33 [+0.14, +0.54] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 88.42 | -2.40 [-6.54, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 3.33 | 5.97 | -2.64 [-3.89, -1.53] |
| DDI | Acc | 656 | 656 | 56.40 | 56.40 | +0.00 [-2.29, +2.29] |
| DDI | BAcc | 656 | 656 | 59.73 | 60.67 | -0.95 [-3.33, +1.38] |
| DDI | Sensitivity | 656 | 656 | 66.67 | 69.59 | -2.92 [-6.83, +0.61] |
| DDI-V-VI | Acc | 207 | 207 | 49.28 | 51.69 | -2.42 [-7.25, +2.42] |
| DDI-V-VI | BAcc | 207 | 207 | 49.53 | 51.10 | -1.57 [-7.32, +4.17] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 50.00 | +0.00 [-10.20, +9.84] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 74.67 | 75.17 | -0.50 [-1.37, +0.37] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 74.67 | 75.17 | -0.50 [-1.38, +0.38] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.73 | 66.47 | +0.27 [-1.01, +1.55] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 75.70 | -1.77 [-3.54, +0.00] |
| Derm7pt | BAcc | 395 | 395 | 56.80 | 58.75 | -1.95 [-4.98, +1.47] |
| Derm7pt | Macro F1 | 395 | 395 | 55.23 | 58.09 | -2.86 [-5.74, -0.12] |
| Derm7pt | Sensitivity | 395 | 395 | 59.41 | 63.37 | -3.96 [-7.92, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.04 | 60.21 | -6.17 [-9.46, -3.03] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.48 | 89.11 | +5.37 [+4.26, +6.54] |
| SkinCon | Positive F1 | 31008 | 644 | 64.22 | 63.17 | +1.05 [+0.49, +1.60] |
| SkinCon | Specificity | 31008 | 644 | 95.06 | 94.50 | +0.57 [+0.46, +0.68] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 66.77 | 65.83 | +0.93 [+0.38, +1.49] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.26 | 93.64 | +0.62 [+0.49, +0.75] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.42 | 28.95 | +1.48 [-1.05, +4.00] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.96 | 97.58 | +0.38 [+0.19, +0.58] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 87.23 | -1.21 [-4.25, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 43.33 | +0.14 [-1.11, +1.39] |
| DDI | Acc | 656 | 656 | 63.87 | 59.76 | +4.12 [+1.52, +6.86] |
| DDI | BAcc | 656 | 656 | 66.10 | 62.37 | +3.73 [+0.80, +6.76] |
| DDI | Sensitivity | 656 | 656 | 70.76 | 67.84 | +2.92 [-1.97, +7.90] |
| DDI-V-VI | Acc | 207 | 207 | 61.84 | 55.07 | +6.76 [+1.93, +12.08] |
| DDI-V-VI | BAcc | 207 | 207 | 59.89 | 52.57 | +7.31 [+0.47, +14.39] |
| DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 47.92 | +8.33 [-4.35, +21.28] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 78.03 | 77.47 | +0.57 [-0.37, +1.50] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 78.03 | 77.47 | +0.57 [-0.38, +1.50] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.00 | 70.60 | +0.40 [-1.06, +1.84] |

### q9_cfbind_v1 minus q9_cvc_enh_f015_v1

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+21e743bf84bab19f78149a6f95b03dcf042a1fe40ebfaecc0ed8a12109c6064a. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+3eb8206e3a02c25b335264fbb02e141083bf2851a4363e7797e4b6e5b324e8a9.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 73.92 | +0.00 [-2.53, +2.53] |
| Derm7pt | BAcc | 395 | 395 | 58.90 | 56.80 | +2.09 [-3.94, +7.91] |
| Derm7pt | Macro F1 | 395 | 395 | 56.20 | 55.23 | +0.96 [-4.06, +5.68] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 59.41 | -1.98 [-7.92, +3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.74 | 54.04 | +0.70 [-1.38, +2.75] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.76 | 94.48 | -0.73 [-1.49, +0.05] |
| SkinCon | Positive F1 | 31008 | 644 | 60.91 | 64.22 | -3.31 [-4.07, -2.54] |
| SkinCon | Specificity | 31008 | 644 | 93.41 | 95.06 | -1.65 [-1.82, -1.48] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.48 | 66.77 | -3.28 [-4.01, -2.57] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.53 | 94.26 | -1.73 [-1.92, -1.54] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 32.10 | 30.42 | +1.68 [-2.16, +5.76] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.60 | 97.96 | -1.37 [-1.68, -1.07] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | +1.21 [+0.00, +4.29] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 43.47 | -0.14 [-1.53, +1.25] |
| DDI | Acc | 656 | 656 | 61.74 | 63.87 | -2.13 [-4.12, -0.15] |
| DDI | BAcc | 656 | 656 | 64.09 | 66.10 | -2.01 [-4.28, +0.23] |
| DDI | Sensitivity | 656 | 656 | 69.01 | 70.76 | -1.75 [-5.61, +1.89] |
| DDI-V-VI | Acc | 207 | 207 | 60.39 | 61.84 | -1.45 [-4.83, +1.93] |
| DDI-V-VI | BAcc | 207 | 207 | 56.76 | 59.89 | -3.12 [-8.26, +1.54] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 56.25 | -6.25 [-15.91, +2.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.93 | 78.03 | -1.10 [-2.07, -0.13] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.93 | 78.03 | -1.10 [-2.04, -0.14] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.67 | 71.00 | -4.33 [-5.89, -2.84] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 28.35 | 20.76 | +7.59 [+3.80, +11.14] |
| Derm7pt | BAcc | 395 | 395 | 11.30 | 9.91 | +1.39 [-1.47, +4.51] |
| Derm7pt | Macro F1 | 395 | 395 | 14.86 | 15.61 | -0.75 [-5.21, +4.22] |
| Derm7pt | Sensitivity | 395 | 395 | 0.99 | 14.85 | -13.86 [-20.79, -7.92] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.09 | 56.29 | +2.80 [+0.66, +5.06] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.90 | 94.05 | -3.15 [-4.10, -2.27] |
| SkinCon | Positive F1 | 31008 | 644 | 55.80 | 63.47 | -7.67 [-8.61, -6.71] |
| SkinCon | Specificity | 31008 | 644 | 91.00 | 94.69 | -3.69 [-3.94, -3.44] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 59.14 | 66.24 | -7.10 [-8.01, -6.20] |
| SkinCon_seen | Specificity | 24548 | 644 | 90.33 | 93.95 | -3.62 [-3.88, -3.36] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 27.69 | 30.15 | -2.46 [-6.61, +1.73] |
| SkinCon_unseen | Specificity | 6460 | 644 | 93.45 | 97.38 | -3.93 [-4.47, -3.42] |
| IU-Xray | Positive F1 | 607 | 338 | 86.87 | 86.02 | +0.85 [-4.30, +6.04] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.64 | -0.54 [-1.24, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 2.78 | 3.33 | -0.56 [-1.25, +0.00] |
| DDI | Acc | 656 | 656 | 56.10 | 56.40 | -0.30 [-2.74, +1.98] |
| DDI | BAcc | 656 | 656 | 60.65 | 59.73 | +0.93 [-1.26, +3.15] |
| DDI | Sensitivity | 656 | 656 | 70.18 | 66.67 | +3.51 [+0.57, +6.98] |
| DDI-V-VI | Acc | 207 | 207 | 50.72 | 49.28 | +1.45 [-2.90, +5.80] |
| DDI-V-VI | BAcc | 207 | 207 | 51.93 | 49.53 | +2.40 [-2.25, +7.28] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 50.00 | +4.17 [-3.85, +12.50] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.03 | 74.67 | +0.37 [-0.60, +1.37] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.03 | 74.67 | +0.37 [-0.61, +1.36] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 65.20 | 66.73 | -1.53 [-3.12, +0.07] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 73.92 | +0.00 [-2.53, +2.53] |
| Derm7pt | BAcc | 395 | 395 | 58.90 | 56.80 | +2.09 [-3.94, +7.91] |
| Derm7pt | Macro F1 | 395 | 395 | 56.20 | 55.23 | +0.96 [-4.06, +5.68] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 59.41 | -1.98 [-7.92, +3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.74 | 54.04 | +0.70 [-1.38, +2.75] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.76 | 94.48 | -0.73 [-1.49, +0.05] |
| SkinCon | Positive F1 | 31008 | 644 | 60.91 | 64.22 | -3.31 [-4.07, -2.54] |
| SkinCon | Specificity | 31008 | 644 | 93.41 | 95.06 | -1.65 [-1.82, -1.48] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.48 | 66.77 | -3.28 [-4.01, -2.57] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.53 | 94.26 | -1.73 [-1.92, -1.54] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 32.10 | 30.42 | +1.68 [-2.16, +5.76] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.60 | 97.96 | -1.37 [-1.68, -1.07] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | +1.21 [+0.00, +4.29] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 43.47 | -0.14 [-1.53, +1.25] |
| DDI | Acc | 656 | 656 | 61.74 | 63.87 | -2.13 [-4.12, -0.15] |
| DDI | BAcc | 656 | 656 | 64.09 | 66.10 | -2.01 [-4.28, +0.23] |
| DDI | Sensitivity | 656 | 656 | 69.01 | 70.76 | -1.75 [-5.61, +1.89] |
| DDI-V-VI | Acc | 207 | 207 | 60.39 | 61.84 | -1.45 [-4.83, +1.93] |
| DDI-V-VI | BAcc | 207 | 207 | 56.76 | 59.89 | -3.12 [-8.26, +1.54] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 56.25 | -6.25 [-15.91, +2.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.93 | 78.03 | -1.10 [-2.07, -0.13] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.93 | 78.03 | -1.10 [-2.04, -0.14] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.67 | 71.00 | -4.33 [-5.89, -2.84] |

## mg4_cvc_enh_f015_v1 step=3 elapsed=0.081h · 2026-12-21T06:57:15Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.04%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,558 tokens. Mean update time was 12.21 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter af8b7c456de38e0f25fbff8cb6d6fa9b7104c325b5cb399e6bf336a667cde45b. Snapshot 4352b18428666900f83b1cdb7403beb742944286dd947bebb2abdec5a17311c7 across 17 files. Audit 99798853ab0477a344cf5d351357ce16e4954c47b4382848278caf52e8a5036c. Signed rank receipts f37ed55ef4ee6da30230be71a4eba9952749134f342a15e1d9982b12e8a13f75.

The independent receipt calculation verified 1,288 directed observations, 2 duplicate penalties, 72 attenuated responses and 323 cited and placebo comparisons. Positive unscaled contrasts occurred on 248 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.415827, mean placebo minus cited log probability 0.526114, active fraction 0.816571, and mean squared placebo drift 0.047694. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## mg4_cvc_enh_f015_v1 step=180 elapsed=0.556h · 2026-12-21T07:25:46Z

Verified 180 optimizer updates and 46,080 sampled responses. Mean training accuracy was 76.10%, with 2 invalid traces and 0 at the token limit. The ranks generated 2,838,249 tokens. Mean update time was 9.69 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 9e2dd387c2aa4092c69708172fc428dcd33f7adc85db74aef04322c2dbe00397. Adapter c65fc79a4b986427a4c8182de27749087df041a7c3908f9966ee545b7f11d13c. Snapshot 33a22b9380b8403584101deff7af5c7722aeeec0c69bb8f0ba42703b42192587 across 17 files. Audit 25b950e7838d0160bb6bd75ad2a73c20d29549cb8b4e728f4385d7590f22dc8e. Signed rank receipts 05c16fa95415cc113ec9d664f51a83ffa86d6083ca722597dff09ad553674175.

The independent receipt calculation verified 78,614 directed observations, 39 duplicate penalties, 3,560 attenuated responses and 19,210 cited and placebo comparisons. Positive unscaled contrasts occurred on 13,801 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.534286, mean placebo minus cited log probability 1.271310, active fraction 0.750889, and mean squared placebo drift 0.275022. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## mg4_cvc_enh_f015_v1 step=200 elapsed=0.610h · 2026-12-21T07:28:58Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.27%, with 2 invalid traces and 0 at the token limit. The ranks generated 3,156,486 tokens. Mean update time was 9.68 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 4266f6ebb9bf83b7bbf1dfb5f70b4bfd368d397b62a7d15890cef26af2d07afc. Snapshot b54a3b757dcae150e288c5d5f37b423427b797eb524c790140cf163961d2b786 across 17 files. Audit 950bf49d984a0d48199e81787858b733b76d7820e6cba83dfe25d7811c919579. Signed rank receipts 9d82e7adb0c025c9f96158c8cd6caf753becd23e892a93df400d48da204636f3.

The independent receipt calculation verified 87,414 directed observations, 45 duplicate penalties, 3,863 attenuated responses and 21,441 cited and placebo comparisons. Positive unscaled contrasts occurred on 15,228 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.546421, mean placebo minus cited log probability 1.341641, active fraction 0.751377, and mean squared placebo drift 0.295500. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## mg4_cvc_enh_f015_v1 step=376 elapsed=1.085h · 2026-12-21T07:57:33Z

Verified 376 optimizer updates and 96,256 sampled responses. Mean training accuracy was 77.31%, with 2 invalid traces and 0 at the token limit. The ranks generated 5,985,544 tokens. Mean update time was 9.69 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 5f3165655820c35a0fa256a0410125f3fd33d06a0b0d13359dce469f104028c3. Adapter 1ec5f9f7868f9bc913d4c6deef9f7755d045d047a886ddd2b35b59e147383c58. Snapshot 3b6f245cf0e959ab488050240ea628a74eb070b72a3f939838f49f45c57b1242 across 17 files. Audit 94c47595dce63adf5e87ff7a17a46b276ca8b2d46b0cbcf31f03e9776ac04296. Signed rank receipts 82521f5de7d0aa53f4eaddeb896055f2a7665c1ef54576f21c8c89969954c314.

The independent receipt calculation verified 165,704 directed observations, 72 duplicate penalties, 6,082 attenuated responses and 41,044 cited and placebo comparisons. Positive unscaled contrasts occurred on 26,401 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.663824, mean placebo minus cited log probability 1.774206, active fraction 0.742095, and mean squared placebo drift 0.510455. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## mg4_cvc_enh_f015_v1 step=400 elapsed=1.149h · 2026-12-21T08:01:23Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.46%, with 2 invalid traces and 0 at the token limit. The ranks generated 6,367,015 tokens. Mean update time was 9.68 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter a9da35832c67c09f29d8ea984afef8f78ae013d7529841604e2c2b169c408fa8. Snapshot 34091fd558129a021c811680c5b84d3c5d69c863e8c36c193b0cb338909dc7a7 across 17 files. Audit fcf4894f422211e1c468197e35d74fcf64cf62358572cc0dcf138934ac7900a5. Signed rank receipts 1f039eedbe4d23f6d847173181209016a79d92aa69a907aefb3b5e5fe6468cc8.

The independent receipt calculation verified 176,096 directed observations, 78 duplicate penalties, 6,330 attenuated responses and 43,731 cited and placebo comparisons. Positive unscaled contrasts occurred on 27,776 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.696305, mean placebo minus cited log probability 1.862784, active fraction 0.741148, and mean squared placebo drift 0.570370. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## mg4_cvc_enh_f015_v1 step=581 elapsed=1.623h · 2026-12-21T08:29:53Z

Verified 581 optimizer updates and 148,736 sampled responses. Mean training accuracy was 78.14%, with 2 invalid traces and 0 at the token limit. The ranks generated 9,254,035 tokens. Mean update time was 9.59 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order e80c01d4bdcacd600d776380e002d224438d025ff860efb571b9f588e2551f18. Adapter 0bf84e035d6a6a12655fa842305773977a95d6c811b5db44690933792f0fbb48. Snapshot d9d273adea5b46a3ef00f113ec77465962cfcb574de219fb202e190a2bdd17fb across 17 files. Audit 9b275536bacbcc43f53c55ec346d4361d054122a6ec5ada385dc005a11654707. Signed rank receipts 57129044cbfaa509e573d36d384e5349ecd8c9849e6ac9691757b6ceebe5c63d.

The independent receipt calculation verified 254,180 directed observations, 102 duplicate penalties, 7,926 attenuated responses and 64,172 cited and placebo comparisons. Positive unscaled contrasts occurred on 37,462 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.985624, mean placebo minus cited log probability 2.418126, active fraction 0.733902, and mean squared placebo drift 1.126983. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## mg4_cvc_enh_f015_v1 step=600 elapsed=1.674h · 2026-12-21T08:32:54Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.29%, with 2 invalid traces and 0 at the token limit. The ranks generated 9,557,506 tokens. Mean update time was 9.59 seconds. Highest policy allocation was 32.65 GiB. Status COMPLETED.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 29a12f576dc7fe22d0b596b6ad1c90d848e6242af5f965fe6f0ab207e93b9e3f. Snapshot d8d50349f46652274973c37d3d956ce3fdd981a78d78422b48c4ccfa7a583cb5 across 13 files. Audit 82c5c2ef7809c0c5ee361a823d46a72c8f8dec5ac2a65a6f1b576b3c44653220. Signed rank receipts f15f2ed044200c29813ab59d4c2ed60b6bb9a91c5c48c936ba67e204ce470c47.

The independent receipt calculation verified 262,312 directed observations, 105 duplicate penalties, 8,086 attenuated responses and 66,405 cited and placebo comparisons. Positive unscaled contrasts occurred on 38,466 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 1.014284, mean placebo minus cited log probability 2.456171, active fraction 0.733289, and mean squared placebo drift 1.180864. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. The scalar control records diagnostics without a binding gradient.

## Start mg4_cvc_enh_f015_v1 clinical evaluation · 2026-12-21T08:33:13Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_mg4_cvc_enh_f015_v1. Adapter SHA-256 is 29a12f576dc7fe22d0b596b6ad1c90d848e6242af5f965fe6f0ab207e93b9e3f.

## Verify first answers for mg4_cvc_enh_f015_v1 · 2026-12-21T08:48:04Z

MedGemma-4B with CausalDDx-Scalar-015-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 871 invalid responses and the structured prompt yielded 1. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 230 | 14.43 | 22.89 | 20.82 | 23.76 | — | — |
| Derm7pt | structured | 395 | 1 | 69.62 | 56.69 | 55.46 | 48.51 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 69.62 | 56.69 | 55.31 | 48.51 | — | — |
| Derm7pt checklist | raw | 2765 | 1 | 79.49 | — | 40.06 | — | 94.77 | 45.85 |
| Derm7pt checklist | structured | 2765 | 0 | 73.89 | — | 51.29 | — | 74.73 | 58.02 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 73.89 | — | 51.29 | — | 74.73 | 58.02 |
| SkinCon | raw | 31008 | 3 | 92.85 | — | 28.79 | — | 93.58 | 59.86 |
| SkinCon | structured | 31008 | 0 | 88.74 | — | 24.65 | — | 89.08 | 49.11 |
| SkinCon | structured-closed-retry | 31008 | 0 | 88.74 | — | 24.65 | — | 89.08 | 49.11 |
| IU-Xray | raw | 607 | 0 | 97.36 | — | 54.19 | — | 99.10 | 83.33 |
| IU-Xray | structured | 607 | 0 | 97.36 | — | 54.17 | — | 99.10 | 83.33 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.36 | — | 54.17 | — | 99.10 | 83.33 |
| MedThinkVQA | raw | 720 | 94 | 36.67 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 44.03 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 44.03 | — | — | — | — | — |
| DDI | raw | 656 | 117 | 63.57 | 48.10 | 52.26 | 15.79 | — | — |
| DDI V–VI | raw | 207 | 56 | 56.04 | 42.30 | 49.23 | 16.67 | — | — |
| DDI | structured | 656 | 0 | 65.09 | 64.09 | 60.89 | 61.99 | — | — |
| DDI V–VI | structured | 207 | 0 | 64.25 | 55.64 | 54.71 | 39.58 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 65.09 | 64.09 | 60.89 | 61.99 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 64.25 | 55.64 | 54.71 | 39.58 | — | — |
| Fitzpatrick17k | raw | 3000 | 426 | 54.33 | 54.33 | 53.41 | 23.73 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 77.50 | 77.50 | 77.37 | 70.07 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 77.50 | 77.50 | 77.37 | 70.07 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter 29a12f576dc7fe22d0b596b6ad1c90d848e6242af5f965fe6f0ab207e93b9e3f. Prediction set 443b4ffa034ab4f53ab22328b8eca6ad403b11a285a2ac1f5387fbe8f2219be0. Clinical replay a52d59e03677700511a00672bf084fe886f86dd4a21f10b9fc94d7014924bbd0.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 3afab177c5c17db48e2d461c00f1c5cb4ae5acc7adddc729c61413b7f4ccad96 | 8b50b9e7cb0c6b58370c4173da22cca361559c06b8f939e8d71a467f3fecc7ef | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | c335d11db82c432c638cbe036affb16e1bb9a539488ae86bc3fbb8a167ddbb9d | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 4d3ef4b08bee5eb01777f2ccf844071b61cd1549d94ccf063926a0e8e626a3f1 | 5dcff870dd361fc33c8ffab10cbd1bb3585ffdf1fb98814c5e3c71541670b121 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 96989ca2086831f14027f897386d48fab8c0a637c6de3241dc94e735fe9108bd | 533b378f84de1aaa0042e26837ee04bd341ddfe112ce9b0dc3c87cb309957d02 | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | e84adc6a08939035ef65c8746f00ecbc2e26b458a04997cb8403e28027784830 | 23322b1563f623eb648a1f0288b51cfa3add784cdf76b7605dfec7b4798a9f16 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 7a92744ba197fa3b64f0715ecc741b23c65c07af616646f433fe496201ce6f15 | 75152bdc3713deb0e700998648627b56c201eb6354eb41daba30686d6d39871a | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 2b95d4c9ce9523b6874a31e9f02cbb1ca2923160d7c5a8b6d67ce47d0568cdfc | fbbff3f7df62dd698b8c72f1a5e888c526b8d914acb82d6696df6acadca319b0 | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Pair clinical outcomes for mg4_cvc_enh_f015_v1 · 2026-12-21T08:49:18Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 476489b863b1f0f5d4d104cfcd3411fde752ebc2747fe949355786d7c8016c68.

### mg4_cvc_enh_f015_v1 minus mg4_outcome_acl_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+29a12f576dc7fe22d0b596b6ad1c90d848e6242af5f965fe6f0ab207e93b9e3f. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.62 | 69.62 | +0.00 [-2.03, +2.28] |
| Derm7pt | BAcc | 395 | 395 | 56.69 | 55.62 | +1.06 [-3.72, +5.59] |
| Derm7pt | Macro F1 | 395 | 395 | 55.46 | 54.40 | +1.06 [-3.29, +5.18] |
| Derm7pt | Sensitivity | 395 | 395 | 48.51 | 52.48 | -3.96 [-7.92, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.02 | 54.26 | +3.76 [+0.76, +6.98] |
| Derm7pt_findings | Specificity | 2765 | 395 | 74.73 | 91.19 | -16.46 [-18.16, -14.74] |
| SkinCon | Positive F1 | 31008 | 644 | 49.11 | 59.97 | -10.86 [-11.70, -10.03] |
| SkinCon | Specificity | 31008 | 644 | 89.08 | 93.55 | -4.48 [-4.80, -4.15] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.25 | 62.92 | -0.68 [-1.23, -0.13] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.52 | 92.70 | -0.18 [-0.36, +0.00] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 10.17 | 25.85 | -15.68 [-20.04, -11.31] |
| SkinCon_unseen | Specificity | 6460 | 644 | 76.63 | 96.64 | -20.01 [-21.22, -18.77] |
| IU-Xray | Positive F1 | 607 | 338 | 83.33 | 83.33 | +0.00 [-4.31, +4.38] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.10 | +0.00 [-0.53, +0.54] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.31 | -0.28 [-2.22, +1.67] |
| DDI | Acc | 656 | 656 | 65.09 | 66.16 | -1.07 [-3.96, +1.83] |
| DDI | BAcc | 656 | 656 | 64.09 | 61.97 | +2.12 [-1.02, +5.29] |
| DDI | Sensitivity | 656 | 656 | 61.99 | 53.22 | +8.77 [+3.43, +14.20] |
| DDI-V-VI | Acc | 207 | 207 | 64.25 | 64.25 | +0.00 [-4.83, +4.84] |
| DDI-V-VI | BAcc | 207 | 207 | 55.64 | 54.91 | +0.73 [-4.55, +6.37] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 37.50 | +2.08 [-7.14, +11.54] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.50 | 76.77 | +0.73 [-0.37, +1.83] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.50 | 76.77 | +0.73 [-0.36, +1.84] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.07 | 66.47 | +3.60 [+1.84, +5.34] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 14.43 | 0.76 | +13.67 [+10.63, +16.71] |
| Derm7pt | BAcc | 395 | 395 | 22.89 | 1.65 | +21.25 [+15.70, +26.93] |
| Derm7pt | Macro F1 | 395 | 395 | 20.82 | 2.88 | +17.94 [+12.71, +23.20] |
| Derm7pt | Sensitivity | 395 | 395 | 23.76 | 1.98 | +21.78 [+13.86, +29.70] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 45.85 | 56.15 | -10.30 [-13.91, -6.90] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.77 | 88.82 | +5.95 [+4.70, +7.29] |
| SkinCon | Positive F1 | 31008 | 644 | 59.86 | 58.12 | +1.74 [+1.22, +2.26] |
| SkinCon | Specificity | 31008 | 644 | 93.58 | 92.71 | +0.87 [+0.75, +1.00] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.54 | 60.76 | +1.77 [+1.27, +2.28] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.63 | 91.67 | +0.97 [+0.83, +1.12] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 27.21 | 27.13 | +0.07 [-2.46, +2.31] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.99 | 96.47 | +0.52 [+0.27, +0.79] |
| IU-Xray | Positive F1 | 607 | 338 | 83.33 | 85.71 | -2.38 [-6.45, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.10 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 36.67 | 18.89 | +17.78 [+14.86, +20.69] |
| DDI | Acc | 656 | 656 | 63.57 | 57.77 | +5.79 [+3.05, +8.54] |
| DDI | BAcc | 656 | 656 | 48.10 | 45.32 | +2.78 [+0.17, +5.30] |
| DDI | Sensitivity | 656 | 656 | 15.79 | 19.30 | -3.51 [-7.56, +0.00] |
| DDI-V-VI | Acc | 207 | 207 | 56.04 | 54.11 | +1.93 [-3.38, +7.25] |
| DDI-V-VI | BAcc | 207 | 207 | 42.30 | 43.22 | -0.92 [-6.54, +4.52] |
| DDI-V-VI | Sensitivity | 207 | 207 | 16.67 | 22.92 | -6.25 [-15.56, +2.17] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 54.33 | 54.73 | -0.40 [-1.73, +0.93] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 54.33 | 54.73 | -0.40 [-1.73, +0.91] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 23.73 | 29.93 | -6.20 [-8.04, -4.42] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.62 | 69.62 | +0.00 [-2.03, +2.28] |
| Derm7pt | BAcc | 395 | 395 | 56.69 | 55.62 | +1.06 [-3.72, +5.59] |
| Derm7pt | Macro F1 | 395 | 395 | 55.31 | 54.40 | +0.91 [-3.32, +5.02] |
| Derm7pt | Sensitivity | 395 | 395 | 48.51 | 52.48 | -3.96 [-7.92, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.02 | 54.26 | +3.76 [+0.76, +6.98] |
| Derm7pt_findings | Specificity | 2765 | 395 | 74.73 | 91.19 | -16.46 [-18.16, -14.74] |
| SkinCon | Positive F1 | 31008 | 644 | 49.11 | 59.97 | -10.86 [-11.70, -10.03] |
| SkinCon | Specificity | 31008 | 644 | 89.08 | 93.55 | -4.48 [-4.80, -4.15] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.25 | 62.92 | -0.68 [-1.23, -0.13] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.52 | 92.70 | -0.18 [-0.36, +0.00] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 10.17 | 25.85 | -15.68 [-20.04, -11.31] |
| SkinCon_unseen | Specificity | 6460 | 644 | 76.63 | 96.64 | -20.01 [-21.22, -18.77] |
| IU-Xray | Positive F1 | 607 | 338 | 83.33 | 83.33 | +0.00 [-4.31, +4.38] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.10 | +0.00 [-0.53, +0.54] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.31 | -0.28 [-2.22, +1.67] |
| DDI | Acc | 656 | 656 | 65.09 | 66.16 | -1.07 [-3.96, +1.83] |
| DDI | BAcc | 656 | 656 | 64.09 | 61.97 | +2.12 [-1.02, +5.29] |
| DDI | Sensitivity | 656 | 656 | 61.99 | 53.22 | +8.77 [+3.43, +14.20] |
| DDI-V-VI | Acc | 207 | 207 | 64.25 | 64.25 | +0.00 [-4.83, +4.84] |
| DDI-V-VI | BAcc | 207 | 207 | 55.64 | 54.91 | +0.73 [-4.55, +6.37] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 37.50 | +2.08 [-7.14, +11.54] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.50 | 76.77 | +0.73 [-0.37, +1.83] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.50 | 76.77 | +0.73 [-0.36, +1.84] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.07 | 66.47 | +3.60 [+1.84, +5.34] |

### mg4_cvc_enh_f015_v1 minus mg4_sonly_v1

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+29a12f576dc7fe22d0b596b6ad1c90d848e6242af5f965fe6f0ab207e93b9e3f. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.62 | 69.87 | -0.25 [-1.52, +1.01] |
| Derm7pt | BAcc | 395 | 395 | 56.69 | 57.14 | -0.45 [-3.07, +1.80] |
| Derm7pt | Macro F1 | 395 | 395 | 55.46 | 56.02 | -0.56 [-3.69, +1.84] |
| Derm7pt | Sensitivity | 395 | 395 | 48.51 | 50.50 | -1.98 [-4.95, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.02 | 47.74 | +10.28 [+6.21, +14.56] |
| Derm7pt_findings | Specificity | 2765 | 395 | 74.73 | 94.63 | -19.89 [-21.72, -18.08] |
| SkinCon | Positive F1 | 31008 | 644 | 49.11 | 57.38 | -8.27 [-9.02, -7.53] |
| SkinCon | Specificity | 31008 | 644 | 89.08 | 92.91 | -3.84 [-4.12, -3.55] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.25 | 64.06 | -1.81 [-2.33, -1.29] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.52 | 93.37 | -0.85 [-1.02, -0.69] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 10.17 | 15.56 | -5.39 [-7.90, -2.90] |
| SkinCon_unseen | Specificity | 6460 | 644 | 76.63 | 91.25 | -14.62 [-15.72, -13.51] |
| IU-Xray | Positive F1 | 607 | 338 | 83.33 | 83.87 | -0.54 [-4.05, +3.16] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.46 | -0.36 [-0.91, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.17 | -0.14 [-1.39, +1.11] |
| DDI | Acc | 656 | 656 | 65.09 | 64.18 | +0.91 [-0.91, +2.74] |
| DDI | BAcc | 656 | 656 | 64.09 | 63.09 | +1.00 [-1.38, +3.31] |
| DDI | Sensitivity | 656 | 656 | 61.99 | 60.82 | +1.17 [-3.11, +5.36] |
| DDI-V-VI | Acc | 207 | 207 | 64.25 | 65.22 | -0.97 [-4.83, +2.90] |
| DDI-V-VI | BAcc | 207 | 207 | 55.64 | 58.45 | -2.81 [-8.03, +2.01] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 45.83 | -6.25 [-15.91, +2.27] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.50 | 78.07 | -0.57 [-1.27, +0.13] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.50 | 78.07 | -0.57 [-1.27, +0.14] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.07 | 70.60 | -0.53 [-1.64, +0.55] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 14.43 | 0.51 | +13.92 [+10.89, +16.96] |
| Derm7pt | BAcc | 395 | 395 | 22.89 | 0.40 | +22.50 [+16.60, +28.43] |
| Derm7pt | Macro F1 | 395 | 395 | 20.82 | 0.78 | +20.04 [+15.09, +25.02] |
| Derm7pt | Sensitivity | 395 | 395 | 23.76 | 1.98 | +21.78 [+13.86, +29.70] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 45.85 | 50.75 | -4.91 [-7.57, -2.50] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.77 | 93.13 | +1.65 [+1.02, +2.32] |
| SkinCon | Positive F1 | 31008 | 644 | 59.86 | 59.23 | +0.62 [+0.22, +1.05] |
| SkinCon | Specificity | 31008 | 644 | 93.58 | 93.36 | +0.22 [+0.12, +0.33] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.54 | 62.16 | +0.38 [-0.02, +0.79] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.63 | 92.49 | +0.15 [+0.04, +0.26] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 27.21 | 26.05 | +1.16 [-0.63, +2.87] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.99 | 96.48 | +0.51 [+0.29, +0.75] |
| IU-Xray | Positive F1 | 607 | 338 | 83.33 | 85.11 | -1.77 [-4.67, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.46 | -0.36 [-0.91, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 36.67 | 17.50 | +19.17 [+16.25, +22.22] |
| DDI | Acc | 656 | 656 | 63.57 | 59.60 | +3.96 [+1.52, +6.55] |
| DDI | BAcc | 656 | 656 | 48.10 | 44.66 | +3.44 [+0.99, +6.00] |
| DDI | Sensitivity | 656 | 656 | 15.79 | 13.45 | +2.34 [-1.66, +6.35] |
| DDI-V-VI | Acc | 207 | 207 | 56.04 | 52.66 | +3.38 [-1.93, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 42.30 | 39.37 | +2.93 [-2.49, +8.52] |
| DDI-V-VI | Sensitivity | 207 | 207 | 16.67 | 14.58 | +2.08 [-6.82, +11.36] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 54.33 | 52.23 | +2.10 [+0.93, +3.30] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 54.33 | 52.23 | +2.10 [+0.94, +3.27] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 23.73 | 25.13 | -1.40 [-3.01, +0.14] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.62 | 69.87 | -0.25 [-1.52, +1.01] |
| Derm7pt | BAcc | 395 | 395 | 56.69 | 57.14 | -0.45 [-3.07, +1.80] |
| Derm7pt | Macro F1 | 395 | 395 | 55.31 | 55.87 | -0.56 [-3.71, +1.83] |
| Derm7pt | Sensitivity | 395 | 395 | 48.51 | 50.50 | -1.98 [-4.95, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.02 | 47.74 | +10.28 [+6.21, +14.56] |
| Derm7pt_findings | Specificity | 2765 | 395 | 74.73 | 94.63 | -19.89 [-21.72, -18.08] |
| SkinCon | Positive F1 | 31008 | 644 | 49.11 | 57.38 | -8.27 [-9.02, -7.53] |
| SkinCon | Specificity | 31008 | 644 | 89.08 | 92.91 | -3.84 [-4.12, -3.55] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.25 | 64.06 | -1.81 [-2.33, -1.29] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.52 | 93.37 | -0.85 [-1.02, -0.69] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 10.17 | 15.56 | -5.39 [-7.90, -2.90] |
| SkinCon_unseen | Specificity | 6460 | 644 | 76.63 | 91.25 | -14.62 [-15.72, -13.51] |
| IU-Xray | Positive F1 | 607 | 338 | 83.33 | 83.87 | -0.54 [-4.05, +3.16] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.46 | -0.36 [-0.91, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.17 | -0.14 [-1.39, +1.11] |
| DDI | Acc | 656 | 656 | 65.09 | 64.18 | +0.91 [-0.91, +2.74] |
| DDI | BAcc | 656 | 656 | 64.09 | 63.09 | +1.00 [-1.38, +3.31] |
| DDI | Sensitivity | 656 | 656 | 61.99 | 60.82 | +1.17 [-3.11, +5.36] |
| DDI-V-VI | Acc | 207 | 207 | 64.25 | 65.22 | -0.97 [-4.83, +2.90] |
| DDI-V-VI | BAcc | 207 | 207 | 55.64 | 58.45 | -2.81 [-8.03, +2.01] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 45.83 | -6.25 [-15.91, +2.27] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.50 | 78.07 | -0.57 [-1.27, +0.13] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.50 | 78.07 | -0.57 [-1.27, +0.14] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.07 | 70.60 | -0.53 [-1.64, +0.55] |

### mg4_cvc_enh_f015_v1 minus mg4_cvc_enh_v1

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+29a12f576dc7fe22d0b596b6ad1c90d848e6242af5f965fe6f0ab207e93b9e3f. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+dfd8dd3589c02b27d877e1f4b65f67083d13b9e2b2429734398095bcb16b4cf2.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.62 | 70.13 | -0.51 [-2.78, +1.77] |
| Derm7pt | BAcc | 395 | 395 | 56.69 | 54.56 | +2.12 [-1.65, +5.65] |
| Derm7pt | Macro F1 | 395 | 395 | 55.46 | 53.89 | +1.57 [-2.08, +5.32] |
| Derm7pt | Sensitivity | 395 | 395 | 48.51 | 50.50 | -1.98 [-5.94, +1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.02 | 54.38 | +3.64 [+0.54, +6.97] |
| Derm7pt_findings | Specificity | 2765 | 395 | 74.73 | 90.42 | -15.68 [-17.30, -14.00] |
| SkinCon | Positive F1 | 31008 | 644 | 49.11 | 48.41 | +0.70 [+0.23, +1.16] |
| SkinCon | Specificity | 31008 | 644 | 89.08 | 88.80 | +0.28 [+0.09, +0.47] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.25 | 62.52 | -0.28 [-0.75, +0.19] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.52 | 92.68 | -0.16 [-0.30, -0.02] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 10.17 | 9.53 | +0.64 [+0.15, +1.14] |
| SkinCon_unseen | Specificity | 6460 | 644 | 76.63 | 74.79 | +1.85 [+1.16, +2.56] |
| IU-Xray | Positive F1 | 607 | 338 | 83.33 | 84.54 | -1.20 [-3.94, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.10 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.17 | -0.14 [-1.25, +0.97] |
| DDI | Acc | 656 | 656 | 65.09 | 66.46 | -1.37 [-3.20, +0.46] |
| DDI | BAcc | 656 | 656 | 64.09 | 63.69 | +0.40 [-1.85, +2.74] |
| DDI | Sensitivity | 656 | 656 | 61.99 | 57.89 | +4.09 [+0.00, +8.24] |
| DDI-V-VI | Acc | 207 | 207 | 64.25 | 65.22 | -0.97 [-4.35, +2.42] |
| DDI-V-VI | BAcc | 207 | 207 | 55.64 | 54.82 | +0.83 [-4.27, +6.32] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 35.42 | +4.17 [-5.77, +14.29] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.50 | 77.20 | +0.30 [-0.40, +1.00] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.50 | 77.20 | +0.30 [-0.39, +0.98] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.07 | 67.33 | +2.73 [+1.74, +3.77] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 14.43 | 8.35 | +6.08 [+3.29, +8.86] |
| Derm7pt | BAcc | 395 | 395 | 22.89 | 9.53 | +13.36 [+7.22, +19.52] |
| Derm7pt | Macro F1 | 395 | 395 | 20.82 | 13.92 | +6.90 [+1.19, +12.67] |
| Derm7pt | Sensitivity | 395 | 395 | 23.76 | 16.83 | +6.93 [+1.98, +12.87] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 45.85 | 47.52 | -1.68 [-3.85, +0.48] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.77 | 93.61 | +1.16 [+0.54, +1.81] |
| SkinCon | Positive F1 | 31008 | 644 | 59.86 | 59.73 | +0.12 [-0.29, +0.53] |
| SkinCon | Specificity | 31008 | 644 | 93.58 | 93.45 | +0.13 [+0.03, +0.23] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.54 | 62.51 | +0.03 [-0.40, +0.45] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.63 | 92.55 | +0.09 [-0.03, +0.20] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 27.21 | 27.33 | -0.13 [-1.73, +1.23] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.99 | 96.72 | +0.27 [+0.10, +0.46] |
| IU-Xray | Positive F1 | 607 | 338 | 83.33 | 83.87 | -0.54 [-4.10, +3.13] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.46 | -0.36 [-0.91, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 36.67 | 30.00 | +6.67 [+4.58, +8.75] |
| DDI | Acc | 656 | 656 | 63.57 | 62.35 | +1.22 [-0.46, +2.90] |
| DDI | BAcc | 656 | 656 | 48.10 | 46.14 | +1.96 [+0.30, +3.75] |
| DDI | Sensitivity | 656 | 656 | 15.79 | 12.28 | +3.51 [+1.12, +6.52] |
| DDI-V-VI | Acc | 207 | 207 | 56.04 | 57.49 | -1.45 [-4.83, +1.45] |
| DDI-V-VI | BAcc | 207 | 207 | 42.30 | 42.51 | -0.22 [-2.80, +2.78] |
| DDI-V-VI | Sensitivity | 207 | 207 | 16.67 | 14.58 | +2.08 [+0.00, +6.98] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 54.33 | 51.90 | +2.43 [+1.60, +3.27] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 54.33 | 51.90 | +2.43 [+1.59, +3.28] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 23.73 | 19.40 | +4.33 [+3.14, +5.57] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.62 | 70.13 | -0.51 [-2.78, +1.77] |
| Derm7pt | BAcc | 395 | 395 | 56.69 | 54.56 | +2.12 [-1.65, +5.65] |
| Derm7pt | Macro F1 | 395 | 395 | 55.31 | 53.89 | +1.42 [-2.21, +5.16] |
| Derm7pt | Sensitivity | 395 | 395 | 48.51 | 50.50 | -1.98 [-5.94, +1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.02 | 54.38 | +3.64 [+0.54, +6.97] |
| Derm7pt_findings | Specificity | 2765 | 395 | 74.73 | 90.42 | -15.68 [-17.30, -14.00] |
| SkinCon | Positive F1 | 31008 | 644 | 49.11 | 48.41 | +0.70 [+0.23, +1.16] |
| SkinCon | Specificity | 31008 | 644 | 89.08 | 88.80 | +0.28 [+0.09, +0.47] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.25 | 62.52 | -0.28 [-0.75, +0.19] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.52 | 92.68 | -0.16 [-0.30, -0.02] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 10.17 | 9.53 | +0.64 [+0.15, +1.14] |
| SkinCon_unseen | Specificity | 6460 | 644 | 76.63 | 74.79 | +1.85 [+1.16, +2.56] |
| IU-Xray | Positive F1 | 607 | 338 | 83.33 | 84.54 | -1.20 [-3.94, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.10 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.17 | -0.14 [-1.25, +0.97] |
| DDI | Acc | 656 | 656 | 65.09 | 66.46 | -1.37 [-3.20, +0.46] |
| DDI | BAcc | 656 | 656 | 64.09 | 63.69 | +0.40 [-1.85, +2.74] |
| DDI | Sensitivity | 656 | 656 | 61.99 | 57.89 | +4.09 [+0.00, +8.24] |
| DDI-V-VI | Acc | 207 | 207 | 64.25 | 65.22 | -0.97 [-4.35, +2.42] |
| DDI-V-VI | BAcc | 207 | 207 | 55.64 | 54.82 | +0.83 [-4.27, +6.32] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 35.42 | +4.17 [-5.77, +14.29] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.50 | 77.20 | +0.30 [-0.40, +1.00] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.50 | 77.20 | +0.30 [-0.39, +0.98] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.07 | 67.33 | +2.73 [+1.74, +3.77] |

### mg4_cvc_enh_f015_v1 minus mg4_cvc_acl_v4

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+29a12f576dc7fe22d0b596b6ad1c90d848e6242af5f965fe6f0ab207e93b9e3f. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+25b624cc2f29b9fc57da8cdf0e6150b2f877fa4164d4f28bebd520c319be43ad.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.62 | 70.13 | -0.51 [-3.04, +2.03] |
| Derm7pt | BAcc | 395 | 395 | 56.69 | 59.88 | -3.20 [-8.89, +2.15] |
| Derm7pt | Macro F1 | 395 | 395 | 55.46 | 57.24 | -1.78 [-7.16, +3.56] |
| Derm7pt | Sensitivity | 395 | 395 | 48.51 | 57.43 | -8.91 [-14.85, -3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.02 | 52.39 | +5.64 [+2.16, +9.35] |
| Derm7pt_findings | Specificity | 2765 | 395 | 74.73 | 92.64 | -17.91 [-19.69, -16.14] |
| SkinCon | Positive F1 | 31008 | 644 | 49.11 | 49.82 | -0.71 [-1.34, -0.07] |
| SkinCon | Specificity | 31008 | 644 | 89.08 | 89.24 | -0.16 [-0.43, +0.10] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.25 | 60.23 | +2.02 [+1.47, +2.57] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.52 | 91.47 | +1.05 [+0.88, +1.23] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 10.17 | 10.61 | -0.43 [-1.65, +0.85] |
| SkinCon_unseen | Specificity | 6460 | 644 | 76.63 | 81.17 | -4.53 [-5.58, -3.50] |
| IU-Xray | Positive F1 | 607 | 338 | 83.33 | 83.33 | +0.00 [-4.31, +4.38] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.10 | +0.00 [-0.53, +0.54] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.44 | -0.42 [-1.81, +0.97] |
| DDI | Acc | 656 | 656 | 65.09 | 68.60 | -3.51 [-5.95, -1.07] |
| DDI | BAcc | 656 | 656 | 64.09 | 64.19 | -0.10 [-2.76, +2.74] |
| DDI | Sensitivity | 656 | 656 | 61.99 | 54.97 | +7.02 [+2.39, +12.02] |
| DDI-V-VI | Acc | 207 | 207 | 64.25 | 67.15 | -2.90 [-7.25, +1.45] |
| DDI-V-VI | BAcc | 207 | 207 | 55.64 | 55.35 | +0.29 [-3.73, +4.81] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 33.33 | +6.25 [+0.00, +14.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.50 | 76.53 | +0.97 [+0.07, +1.87] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.50 | 76.53 | +0.97 [+0.08, +1.85] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.07 | 65.20 | +4.87 [+3.47, +6.27] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 14.43 | 2.78 | +11.65 [+8.86, +14.68] |
| Derm7pt | BAcc | 395 | 395 | 22.89 | 3.23 | +19.66 [+14.08, +25.54] |
| Derm7pt | Macro F1 | 395 | 395 | 20.82 | 5.18 | +15.65 [+10.91, +20.65] |
| Derm7pt | Sensitivity | 395 | 395 | 23.76 | 9.90 | +13.86 [+6.93, +21.78] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 45.85 | 54.38 | -8.54 [-11.70, -5.60] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.77 | 90.80 | +3.97 [+3.03, +4.95] |
| SkinCon | Positive F1 | 31008 | 644 | 59.86 | 55.46 | +4.39 [+3.73, +5.05] |
| SkinCon | Specificity | 31008 | 644 | 93.58 | 91.45 | +2.13 [+1.95, +2.32] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.54 | 58.73 | +3.81 [+3.21, +4.41] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.63 | 90.63 | +2.01 [+1.83, +2.19] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 27.21 | 24.79 | +2.42 [-0.99, +5.55] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.99 | 94.43 | +2.56 [+2.11, +3.05] |
| IU-Xray | Positive F1 | 607 | 338 | 83.33 | 84.85 | -1.52 [-5.84, +1.91] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 98.92 | +0.18 [+0.00, +0.56] |
| MedThinkVQA | Acc | 720 | 720 | 36.67 | 22.50 | +14.17 [+11.53, +16.94] |
| DDI | Acc | 656 | 656 | 63.57 | 65.24 | -1.68 [-3.81, +0.46] |
| DDI | BAcc | 656 | 656 | 48.10 | 48.48 | -0.38 [-2.54, +1.83] |
| DDI | Sensitivity | 656 | 656 | 15.79 | 13.45 | +2.34 [-1.22, +5.95] |
| DDI-V-VI | Acc | 207 | 207 | 56.04 | 62.32 | -6.28 [-11.59, -0.97] |
| DDI-V-VI | BAcc | 207 | 207 | 42.30 | 44.93 | -2.63 [-7.69, +2.69] |
| DDI-V-VI | Sensitivity | 207 | 207 | 16.67 | 12.50 | +4.17 [-4.00, +12.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 54.33 | 52.93 | +1.40 [+0.33, +2.43] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 54.33 | 52.93 | +1.40 [+0.35, +2.44] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 23.73 | 21.07 | +2.67 [+1.19, +4.15] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.62 | 70.13 | -0.51 [-3.04, +2.03] |
| Derm7pt | BAcc | 395 | 395 | 56.69 | 59.88 | -3.20 [-8.89, +2.15] |
| Derm7pt | Macro F1 | 395 | 395 | 55.31 | 57.24 | -1.93 [-7.30, +3.40] |
| Derm7pt | Sensitivity | 395 | 395 | 48.51 | 57.43 | -8.91 [-14.85, -3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.02 | 52.39 | +5.64 [+2.16, +9.35] |
| Derm7pt_findings | Specificity | 2765 | 395 | 74.73 | 92.64 | -17.91 [-19.69, -16.14] |
| SkinCon | Positive F1 | 31008 | 644 | 49.11 | 49.82 | -0.71 [-1.34, -0.07] |
| SkinCon | Specificity | 31008 | 644 | 89.08 | 89.24 | -0.16 [-0.43, +0.10] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.25 | 60.23 | +2.02 [+1.47, +2.57] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.52 | 91.47 | +1.05 [+0.88, +1.23] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 10.17 | 10.61 | -0.43 [-1.65, +0.85] |
| SkinCon_unseen | Specificity | 6460 | 644 | 76.63 | 81.17 | -4.53 [-5.58, -3.50] |
| IU-Xray | Positive F1 | 607 | 338 | 83.33 | 83.33 | +0.00 [-4.31, +4.38] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.10 | +0.00 [-0.53, +0.54] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.44 | -0.42 [-1.81, +0.97] |
| DDI | Acc | 656 | 656 | 65.09 | 68.60 | -3.51 [-5.95, -1.07] |
| DDI | BAcc | 656 | 656 | 64.09 | 64.19 | -0.10 [-2.76, +2.74] |
| DDI | Sensitivity | 656 | 656 | 61.99 | 54.97 | +7.02 [+2.39, +12.02] |
| DDI-V-VI | Acc | 207 | 207 | 64.25 | 67.15 | -2.90 [-7.25, +1.45] |
| DDI-V-VI | BAcc | 207 | 207 | 55.64 | 55.35 | +0.29 [-3.73, +4.81] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 33.33 | +6.25 [+0.00, +14.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.50 | 76.53 | +0.97 [+0.07, +1.87] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.50 | 76.53 | +0.97 [+0.08, +1.85] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.07 | 65.20 | +4.87 [+3.47, +6.27] |

### mg4_cvc_enh_f015_v1 minus mg4_steplabel_acl_v4

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+29a12f576dc7fe22d0b596b6ad1c90d848e6242af5f965fe6f0ab207e93b9e3f. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+f3eef2831968991eafa6fe6312cbb1b3a11c8d14ea8f9d9707970b490d105d4a.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.62 | 70.13 | -0.51 [-2.53, +1.52] |
| Derm7pt | BAcc | 395 | 395 | 56.69 | 61.71 | -5.02 [-9.84, -0.94] |
| Derm7pt | Macro F1 | 395 | 395 | 55.46 | 58.63 | -3.17 [-7.72, +0.70] |
| Derm7pt | Sensitivity | 395 | 395 | 48.51 | 44.55 | +3.96 [+0.99, +7.92] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.02 | 46.10 | +11.93 [+8.19, +15.89] |
| Derm7pt_findings | Specificity | 2765 | 395 | 74.73 | 94.72 | -19.99 [-21.81, -18.23] |
| SkinCon | Positive F1 | 31008 | 644 | 49.11 | 61.12 | -12.01 [-12.89, -11.13] |
| SkinCon | Specificity | 31008 | 644 | 89.08 | 94.03 | -4.95 [-5.27, -4.62] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.25 | 64.62 | -2.37 [-3.03, -1.73] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.52 | 93.43 | -0.91 [-1.11, -0.72] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 10.17 | 24.63 | -14.46 [-18.39, -10.56] |
| SkinCon_unseen | Specificity | 6460 | 644 | 76.63 | 96.18 | -19.55 [-20.75, -18.33] |
| IU-Xray | Positive F1 | 607 | 338 | 83.33 | 84.21 | -0.88 [-4.93, +2.99] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.28 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 43.75 | +0.28 [-1.81, +2.50] |
| DDI | Acc | 656 | 656 | 65.09 | 67.53 | -2.44 [-5.34, +0.46] |
| DDI | BAcc | 656 | 656 | 64.09 | 63.65 | +0.43 [-2.82, +3.69] |
| DDI | Sensitivity | 656 | 656 | 61.99 | 55.56 | +6.43 [+0.65, +12.12] |
| DDI-V-VI | Acc | 207 | 207 | 64.25 | 64.73 | -0.48 [-5.31, +4.83] |
| DDI-V-VI | BAcc | 207 | 207 | 55.64 | 56.68 | -1.04 [-6.54, +4.53] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 41.67 | -2.08 [-11.54, +7.14] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.50 | 75.83 | +1.67 [+0.53, +2.77] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.50 | 75.83 | +1.67 [+0.54, +2.77] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.07 | 65.53 | +4.53 [+2.75, +6.30] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 14.43 | 1.01 | +13.42 [+10.38, +16.46] |
| Derm7pt | BAcc | 395 | 395 | 22.89 | 0.79 | +22.10 [+16.22, +27.97] |
| Derm7pt | Macro F1 | 395 | 395 | 20.82 | 1.52 | +19.30 [+14.38, +24.17] |
| Derm7pt | Sensitivity | 395 | 395 | 23.76 | 3.96 | +19.80 [+11.88, +27.72] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 45.85 | 50.40 | -4.55 [-7.58, -1.68] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.77 | 92.88 | +1.89 [+1.06, +2.73] |
| SkinCon | Positive F1 | 31008 | 644 | 59.86 | 59.64 | +0.21 [-0.29, +0.73] |
| SkinCon | Specificity | 31008 | 644 | 93.58 | 93.37 | +0.21 [+0.09, +0.34] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.54 | 62.57 | -0.03 [-0.55, +0.51] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.63 | 92.48 | +0.15 [+0.00, +0.30] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 27.21 | 25.95 | +1.26 [-0.65, +3.12] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.99 | 96.56 | +0.43 [+0.21, +0.67] |
| IU-Xray | Positive F1 | 607 | 338 | 83.33 | 84.54 | -1.20 [-4.19, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.10 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 36.67 | 24.72 | +11.94 [+9.58, +14.44] |
| DDI | Acc | 656 | 656 | 63.57 | 54.12 | +9.45 [+6.55, +12.35] |
| DDI | BAcc | 656 | 656 | 48.10 | 41.52 | +6.58 [+4.24, +8.97] |
| DDI | Sensitivity | 656 | 656 | 15.79 | 15.20 | +0.58 [-2.44, +3.68] |
| DDI-V-VI | Acc | 207 | 207 | 56.04 | 48.31 | +7.73 [+1.45, +14.01] |
| DDI-V-VI | BAcc | 207 | 207 | 42.30 | 37.26 | +5.03 [+0.26, +9.78] |
| DDI-V-VI | Sensitivity | 207 | 207 | 16.67 | 16.67 | +0.00 [-5.88, +6.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 54.33 | 53.23 | +1.10 [-0.30, +2.47] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 54.33 | 53.23 | +1.10 [-0.27, +2.47] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 23.73 | 29.20 | -5.47 [-7.35, -3.61] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.62 | 70.13 | -0.51 [-2.53, +1.52] |
| Derm7pt | BAcc | 395 | 395 | 56.69 | 61.71 | -5.02 [-9.84, -0.94] |
| Derm7pt | Macro F1 | 395 | 395 | 55.31 | 58.63 | -3.32 [-7.83, +0.52] |
| Derm7pt | Sensitivity | 395 | 395 | 48.51 | 44.55 | +3.96 [+0.99, +7.92] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.02 | 46.10 | +11.93 [+8.19, +15.89] |
| Derm7pt_findings | Specificity | 2765 | 395 | 74.73 | 94.72 | -19.99 [-21.81, -18.23] |
| SkinCon | Positive F1 | 31008 | 644 | 49.11 | 61.12 | -12.01 [-12.89, -11.13] |
| SkinCon | Specificity | 31008 | 644 | 89.08 | 94.03 | -4.95 [-5.27, -4.62] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.25 | 64.62 | -2.37 [-3.03, -1.73] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.52 | 93.43 | -0.91 [-1.11, -0.72] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 10.17 | 24.63 | -14.46 [-18.39, -10.56] |
| SkinCon_unseen | Specificity | 6460 | 644 | 76.63 | 96.18 | -19.55 [-20.75, -18.33] |
| IU-Xray | Positive F1 | 607 | 338 | 83.33 | 84.21 | -0.88 [-4.93, +2.99] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.28 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 43.75 | +0.28 [-1.81, +2.50] |
| DDI | Acc | 656 | 656 | 65.09 | 67.53 | -2.44 [-5.34, +0.46] |
| DDI | BAcc | 656 | 656 | 64.09 | 63.65 | +0.43 [-2.82, +3.69] |
| DDI | Sensitivity | 656 | 656 | 61.99 | 55.56 | +6.43 [+0.65, +12.12] |
| DDI-V-VI | Acc | 207 | 207 | 64.25 | 64.73 | -0.48 [-5.31, +4.83] |
| DDI-V-VI | BAcc | 207 | 207 | 55.64 | 56.68 | -1.04 [-6.54, +4.53] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 41.67 | -2.08 [-11.54, +7.14] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.50 | 75.83 | +1.67 [+0.53, +2.77] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.50 | 75.83 | +1.67 [+0.54, +2.77] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.07 | 65.53 | +4.53 [+2.75, +6.30] |

### mg4_cfbind_v1 minus mg4_cvc_enh_f015_v1

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+c7294a80dba3d43b26b568e8623d28394c62b2455f9b084501b9698db0f7214c. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+29a12f576dc7fe22d0b596b6ad1c90d848e6242af5f965fe6f0ab207e93b9e3f.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 57.22 | 69.62 | -12.41 [-16.46, -8.35] |
| Derm7pt | BAcc | 395 | 395 | 28.62 | 56.69 | -28.07 [-35.12, -21.22] |
| Derm7pt | Macro F1 | 395 | 395 | 23.59 | 55.46 | -31.87 [-38.81, -24.77] |
| Derm7pt | Sensitivity | 395 | 395 | 1.98 | 48.51 | -46.53 [-56.44, -36.63] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 10.64 | 58.02 | -47.39 [-50.53, -44.29] |
| Derm7pt_findings | Specificity | 2765 | 395 | 58.86 | 74.73 | -15.88 [-18.54, -13.22] |
| SkinCon | Positive F1 | 31008 | 644 | 44.11 | 49.11 | -5.00 [-6.06, -3.94] |
| SkinCon | Specificity | 31008 | 644 | 92.91 | 89.08 | +3.84 [+3.53, +4.14] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 53.30 | 62.25 | -8.95 [-10.09, -7.80] |
| SkinCon_seen | Specificity | 24548 | 644 | 94.77 | 92.52 | +2.25 [+2.02, +2.47] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.36 | 10.17 | -0.82 [-2.44, +0.73] |
| SkinCon_unseen | Specificity | 6460 | 644 | 86.23 | 76.63 | +9.59 [+8.55, +10.63] |
| IU-Xray | Positive F1 | 607 | 338 | 74.07 | 83.33 | -9.26 [-19.56, +0.58] |
| IU-Xray | Specificity | 607 | 338 | 100.00 | 99.10 | +0.90 [+0.18, +1.77] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 44.03 | -0.97 [-3.19, +1.25] |
| DDI | Acc | 656 | 656 | 70.43 | 65.09 | +5.34 [+1.52, +9.15] |
| DDI | BAcc | 656 | 656 | 61.45 | 64.09 | -2.64 [-7.15, +1.88] |
| DDI | Sensitivity | 656 | 656 | 42.69 | 61.99 | -19.30 [-27.39, -11.46] |
| DDI-V-VI | Acc | 207 | 207 | 71.98 | 64.25 | +7.73 [+1.45, +14.01] |
| DDI-V-VI | BAcc | 207 | 207 | 59.94 | 55.64 | +4.30 [-3.49, +12.09] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 39.58 | -2.08 [-16.00, +11.63] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 70.33 | 77.50 | -7.17 [-8.67, -5.70] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 70.33 | 77.50 | -7.17 [-8.61, -5.71] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 54.13 | 70.07 | -15.93 [-18.25, -13.53] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 1.77 | 14.43 | -12.66 [-15.95, -9.62] |
| Derm7pt | BAcc | 395 | 395 | 0.64 | 22.89 | -22.25 [-28.23, -16.58] |
| Derm7pt | Macro F1 | 395 | 395 | 1.19 | 20.82 | -19.63 [-24.61, -14.72] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 23.76 | -23.76 [-32.67, -15.84] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 25.90 | 45.85 | -19.95 [-24.51, -15.07] |
| Derm7pt_findings | Specificity | 2765 | 395 | 35.24 | 94.77 | -59.54 [-61.51, -57.54] |
| SkinCon | Positive F1 | 31008 | 644 | 0.81 | 59.86 | -59.04 [-60.42, -57.70] |
| SkinCon | Specificity | 31008 | 644 | 94.21 | 93.58 | +0.63 [+0.26, +0.98] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 0.89 | 62.54 | -61.64 [-63.04, -60.27] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.37 | 92.63 | +0.74 [+0.35, +1.12] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 0.00 | 27.21 | -27.21 [-32.87, -21.39] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.23 | 96.99 | +0.24 [-0.35, +0.83] |
| IU-Xray | Positive F1 | 607 | 338 | 27.12 | 83.33 | -56.21 [-72.57, -39.61] |
| IU-Xray | Specificity | 607 | 338 | 100.00 | 99.10 | +0.90 [+0.18, +1.76] |
| MedThinkVQA | Acc | 720 | 720 | 9.44 | 36.67 | -27.22 [-30.56, -23.89] |
| DDI | Acc | 656 | 656 | 60.06 | 63.57 | -3.51 [-6.86, -0.15] |
| DDI | BAcc | 656 | 656 | 42.13 | 48.10 | -5.97 [-9.53, -2.59] |
| DDI | Sensitivity | 656 | 656 | 4.68 | 15.79 | -11.11 [-16.97, -5.59] |
| DDI-V-VI | Acc | 207 | 207 | 58.94 | 56.04 | +2.90 [-2.90, +9.18] |
| DDI-V-VI | BAcc | 207 | 207 | 40.55 | 42.30 | -1.75 [-7.66, +3.73] |
| DDI-V-VI | Sensitivity | 207 | 207 | 6.25 | 16.67 | -10.42 [-19.61, -2.27] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 32.07 | 54.33 | -22.27 [-24.03, -20.50] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 32.07 | 54.33 | -22.27 [-24.02, -20.48] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 3.20 | 23.73 | -20.53 [-22.72, -18.31] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 57.22 | 69.62 | -12.41 [-16.46, -8.35] |
| Derm7pt | BAcc | 395 | 395 | 28.62 | 56.69 | -28.07 [-35.12, -21.22] |
| Derm7pt | Macro F1 | 395 | 395 | 23.59 | 55.31 | -31.72 [-38.79, -24.67] |
| Derm7pt | Sensitivity | 395 | 395 | 1.98 | 48.51 | -46.53 [-56.44, -36.63] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 45.72 | 58.02 | -12.31 [-14.86, -9.78] |
| Derm7pt_findings | Specificity | 2765 | 395 | 58.86 | 74.73 | -15.88 [-18.54, -13.22] |
| SkinCon | Positive F1 | 31008 | 644 | 45.80 | 49.11 | -3.31 [-4.43, -2.18] |
| SkinCon | Specificity | 31008 | 644 | 93.58 | 89.08 | +4.50 [+4.18, +4.82] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 55.64 | 62.25 | -6.61 [-7.89, -5.35] |
| SkinCon_seen | Specificity | 24548 | 644 | 95.53 | 92.52 | +3.01 [+2.76, +3.25] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.53 | 10.17 | -0.64 [-2.30, +0.94] |
| SkinCon_unseen | Specificity | 6460 | 644 | 86.54 | 76.63 | +9.91 [+8.85, +10.96] |
| IU-Xray | Positive F1 | 607 | 338 | 74.07 | 83.33 | -9.26 [-19.56, +0.58] |
| IU-Xray | Specificity | 607 | 338 | 100.00 | 99.10 | +0.90 [+0.18, +1.77] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 44.03 | -0.97 [-3.19, +1.25] |
| DDI | Acc | 656 | 656 | 70.43 | 65.09 | +5.34 [+1.52, +9.15] |
| DDI | BAcc | 656 | 656 | 61.45 | 64.09 | -2.64 [-7.15, +1.88] |
| DDI | Sensitivity | 656 | 656 | 42.69 | 61.99 | -19.30 [-27.39, -11.46] |
| DDI-V-VI | Acc | 207 | 207 | 71.98 | 64.25 | +7.73 [+1.45, +14.01] |
| DDI-V-VI | BAcc | 207 | 207 | 59.94 | 55.64 | +4.30 [-3.49, +12.09] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 39.58 | -2.08 [-16.00, +11.63] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 70.33 | 77.50 | -7.17 [-8.67, -5.70] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 70.33 | 77.50 | -7.17 [-8.61, -5.71] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 54.13 | 70.07 | -15.93 [-18.25, -13.53] |

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-21T08:49:39Z

For each family, compare each completed binding, hybrid or scalar decoder with the support-only decoder and separately with the outcome-only decoder. Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. Existing support-only and outcome-only measurements retain their original file hashes. This retrospective protocol uses only the frozen two-backbone clinical cohort. There is no model selection.

| Left | Right |
| --- | --- |
| q9_cfbind_v1 | q9_sonly_v1 |
| q9_cfbind_v1 | q9_outcome_acl_v2 |
| mg4_cfbind_v1 | mg4_sonly_v1 |
| mg4_cfbind_v1 | mg4_outcome_acl_v2 |
| q9_cfbind_hybrid_v1 | q9_sonly_v1 |
| q9_cfbind_hybrid_v1 | q9_outcome_acl_v2 |
| q9_cvc_enh_f015_v1 | q9_sonly_v1 |
| q9_cvc_enh_f015_v1 | q9_outcome_acl_v2 |
| mg4_cvc_enh_f015_v1 | mg4_sonly_v1 |
| mg4_cvc_enh_f015_v1 | mg4_outcome_acl_v2 |

For each pair A and B measure four cells. Each source chooses its own cited and control interventions according to the existing evaluation rules. Both decoders answer on those exact inputs. Compare the two self cells with the independent own-policy pass. Use A minus B, average the two within-source decoder contrasts, and average the two within-decoder source contrasts. These averages must sum to the self-cell difference. The interaction is the decoder contrast on A inputs minus the decoder contrast on B inputs. Reusing the diagonal for each policy gives nine self cells and 20 transfers. The 29 cells have 11,455 total slots in 232 shards. Require matching input digests across the decoders.

The primary visual population contains jointly eligible cases originally diagnosed correctly by both policies. Also report all jointly eligible cases and the concordant subset. The two outcomes are cited minus placebo change in gold-label probability and cited minus placebo answer flip rate. Text inversion uses the existing matched wording baseline with intact vision. Show the answer flip rate including original errors and also conditioning on a correct initial diagnosis. Conditioning can change the population.

Reconstruct seven-criterion opportunities and claim precision from the same traces. Count omitted and contradictory mentions separately. Shared-position denominators require an unambiguous claim by both policies. Estimate uncertainty by resampling lesions within diagnosis strata 10,000 times at seed 2027. Intervals are marginal and do not cover training randomness. Use all contradicted present observations with binary training labels as the paid-error denominator on SkinCon. Check both raw scores and first occurrences separately. No target is used for calibration here. For diversity, count mapped concept sets without order, repetition or signs. Retain the empty set. Ordered templates keep repetitions and mapping failures. Calculate Shannon entropy of those orders in bits. Count all volunteered, signed tags by polarity and separately show matched mentions. Compare against the earlier 0.50 arm using the same 395 first responses per policy.

Release 000fc360e9cd2eb0b715d0ffadc8cbe3946b940a. ACL tests 1,859. Protocol 2278e8d5b5f21989eac5d33a44fd828a2ac45bd3ed9e52c6900c172cd3c023ae. Inference d18ad335993f4952d01d4743e2879b8f1a05eab7df7c0336c8c97f2c1ceb8bd1. Readout 11502c5b4cded5d77bc41cb10b17201e9b6ad4f823b323ce7cb60665eb0bbb95. Independent matrix calculation 66fb398b8de7473f9b5612f1377a8f2de6eeb1c40da2b289b0d02d41b8676a3a.

## Bind nine policies to the first structured diagnosis responses · 2026-12-21T08:50:09Z

The five new, two support-only and two outcome-only policies share identical questions within each family. The frozen extraction covers 3,555 case traces. Each reference mapping agrees with the historical assignment.

| Run | Adapter SHA-256 | Responses SHA-256 | Inputs SHA-256 |
| --- | --- | --- | --- |
| mg4_cfbind_v1 | c7294a80dba3d43b26b568e8623d28394c62b2455f9b084501b9698db0f7214c | 547344150feeaec02fad0f1f521f3b623e80dc1a73ce4bbd6a824f5d18d15d1b | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_cvc_enh_f015_v1 | 29a12f576dc7fe22d0b596b6ad1c90d848e6242af5f965fe6f0ab207e93b9e3f | 3afab177c5c17db48e2d461c00f1c5cb4ae5acc7adddc729c61413b7f4ccad96 | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_outcome_acl_v2 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 50cedd319f1f58f3ce9386e9f275b083346d0e12a6334ca4b72feaeb73451d25 | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_sonly_v1 | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 431431fafdbee51428cca92f04b06818f394f68f8583e2f6ec1c8f691b99afaf | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| q9_cfbind_hybrid_v1 | 4fdc28cc90d4d1dffc38358cff425185c2919c8262e3729e16404945bdb893c6 | abf78d88b69681a150a5cece5ba0d6e93ea75ac0e10702caba867f927ec3fb75 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_cfbind_v1 | 21e743bf84bab19f78149a6f95b03dcf042a1fe40ebfaecc0ed8a12109c6064a | 08b9ead322b238e1dcab53736a95e12e6852e11606a32a8923712285aaae59ba | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_cvc_enh_f015_v1 | 3eb8206e3a02c25b335264fbb02e141083bf2851a4363e7797e4b6e5b324e8a9 | 35837bd10a6a3b31a8c1368db06fc5f0dd2a4f9ca7a863c049226054c6988a18 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_outcome_acl_v2 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | bd93e07dc2adc2a5530324f03d6b748707a4152ae7de52713752a8410556a017 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_sonly_v1 | 1a27a80dc3d720279cf948be526b6467b398e5fd192330594c9b77d41188c8ab | 848f819d1cf76ea898278e84c91e9b1993168164f82be7057124c11605fa902a | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |

| Artifact | SHA-256 |
| --- | --- |
| assignments.json | 520c6a047399d4d676b583e4fe1d11a4e5a9d0d48814540fe8e2e5eae2719636 |
| design.json | 97ffd2de6a5de421940810b938170152483efd13489c2d6b41bf8ac8cc19fa9b |

## Seal the pure text inversion measurements · 2026-12-21T08:54:08Z

The five new policies returned 1,975 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers.

| Policy | Eligible | Ineligible |
| --- | ---: | ---: |
| mg4_cfbind_v1 | 395 | 0 |
| mg4_cvc_enh_f015_v1 | 395 | 0 |
| q9_cfbind_hybrid_v1 | 395 | 0 |
| q9_cfbind_v1 | 395 | 0 |
| q9_cvc_enh_f015_v1 | 395 | 0 |

| Artifact | SHA-256 |
| --- | --- |
| text.json | 70b0e98af3641ac5d6ee0d878734f8627b89b7be4504a84f82d76a32f4506f1c |

## Seal the own visual intervention measurements · 2026-12-21T08:57:27Z

The five new policies returned 1,975 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers.

| Policy | Eligible | Ineligible |
| --- | ---: | ---: |
| mg4_cfbind_v1 | 395 | 0 |
| mg4_cvc_enh_f015_v1 | 395 | 0 |
| q9_cfbind_hybrid_v1 | 395 | 0 |
| q9_cfbind_v1 | 395 | 0 |
| q9_cvc_enh_f015_v1 | 395 | 0 |

| Artifact | SHA-256 |
| --- | --- |
| grid.json | 3ae931ba0035edc1b1ea2af519f927a24b0a0aafb62752caa2f771becc6d756c |
| visual.json | a9c1cc120e9be3dcadf60153372864d706f851080ba3ae7e36c99fe208a15fa4 |

## Seal the full visual crossover before scoring · 2026-12-21T09:10:13Z

The eight ranks returned all 232 shards. Of 11,455 assigned slots, 11,455 admit interventions. The same edited tensor hashes were verified before and after each decoder change. The unit of inference is the lesion. Multiple decoder responses to the same case do not count as independent samples.

| Artifact | SHA-256 |
| --- | --- |
| seal.json | 32574bf9584a87e68099b2dc5986f63688dfaa2898a1bdb74074d032c36b14e0 |

## Check calibration drift, checklist coverage and fixed-input effects · 2026-12-21T09:11:47Z

Paid SkinCon false-present reward rates were Qwen Binding 188/1112 (16.91%), MedGemma Binding 244/1068 (22.85%), Qwen Hybrid 188/1119 (16.80%), Qwen Scalar 0.15 190/648 (29.32%), MedGemma Scalar 0.15 273/968 (28.20%). Among the 10 comparisons on the joint-correct cases, 3/10 fixed-input decoder intervals were wholly positive for the gold-probability contrast. These are single-seed, retrospective comparisons. Transfer remains on hold.

### On-policy reward drift

Entries show how often a contradicted present claim received a positive score. The primary paid rate uses all such claims, with a repeat charged −0.5. The first-occurrence rate removes repeats. The raw rate evaluates the calibrated score before applying that penalty. Missing binary labels contribute to none of these denominators. The [older 600-update streams](TASK-005_drift.md) recorded 428/720 (59.44%) for Qwen and 515/1,036 (49.71%) for MedGemma on SkinCon. The sampling policies and the generated statements differ between studies. These are descriptive frequencies. A lower fraction can reflect different statements as well as changed scoring.

| Policy | SkinCon paid | SkinCon first | SkinCon raw | All paid | Paid SkinCon below 25% |
| --- | ---: | ---: | ---: | ---: | ---: |
| Qwen Binding | 188/1112 (16.91%) | 188/1112 (16.91%) | 188/1112 (16.91%) | 688/3852 (17.86%) | yes |
| MedGemma Binding | 244/1068 (22.85%) | 244/1068 (22.85%) | 244/1068 (22.85%) | 1844/5813 (31.72%) | yes |
| Qwen Hybrid | 188/1119 (16.80%) | 188/1119 (16.80%) | 188/1119 (16.80%) | 499/3171 (15.74%) | yes |
| Qwen Scalar 0.15 | 190/648 (29.32%) | 190/648 (29.32%) | 190/648 (29.32%) | 474/1620 (29.26%) | no |
| MedGemma Scalar 0.15 | 273/968 (28.20%) | 273/968 (28.20%) | 273/968 (28.20%) | 2771/5867 (47.23%) | no |

| Policy | Training source | True present paid | False present paid | True absent paid | False absent paid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen Binding | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| Qwen Binding | Derm7pt | 8407/11543 (72.83%) | 500/2698 (18.53%) | 45984/55489 (82.87%) | 1227/6867 (17.87%) |
| Qwen Binding | IU-Xray | 1126/1285 (87.63%) | 0/42 (0.00%) | 8028/8222 (97.64%) | 0/51 (0.00%) |
| Qwen Binding | SkinCon | 7782/9091 (85.60%) | 188/1112 (16.91%) | 17492/18192 (96.15%) | 49/405 (12.10%) |
| MedGemma Binding | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| MedGemma Binding | Derm7pt | 4273/5729 (74.59%) | 1600/4692 (34.10%) | 35770/55357 (64.62%) | 944/10446 (9.04%) |
| MedGemma Binding | IU-Xray | 838/1131 (74.09%) | 0/53 (0.00%) | 7897/8207 (96.22%) | 24/196 (12.24%) |
| MedGemma Binding | SkinCon | 7160/8316 (86.10%) | 244/1068 (22.85%) | 16490/18234 (90.44%) | 76/1188 (6.40%) |
| Qwen Hybrid | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| Qwen Hybrid | Derm7pt | 6584/8955 (73.52%) | 311/2014 (15.44%) | 52628/59771 (88.05%) | 1040/5892 (17.65%) |
| Qwen Hybrid | IU-Xray | 1125/1283 (87.69%) | 0/38 (0.00%) | 8028/8226 (97.59%) | 0/53 (0.00%) |
| Qwen Hybrid | SkinCon | 7776/9072 (85.71%) | 188/1119 (16.80%) | 17489/18185 (96.17%) | 48/424 (11.32%) |
| Qwen Scalar 0.15 | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| Qwen Scalar 0.15 | Derm7pt | 6814/8455 (80.59%) | 284/936 (30.34%) | 53892/61401 (87.77%) | 1058/5874 (18.01%) |
| Qwen Scalar 0.15 | IU-Xray | 1128/1284 (87.85%) | 0/36 (0.00%) | 8032/8228 (97.62%) | 0/52 (0.00%) |
| Qwen Scalar 0.15 | SkinCon | 7843/9108 (86.11%) | 190/648 (29.32%) | 17706/18656 (94.91%) | 62/388 (15.98%) |
| MedGemma Scalar 0.15 | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| MedGemma Scalar 0.15 | Derm7pt | 6573/8606 (76.38%) | 2498/4840 (51.61%) | 36535/51739 (70.61%) | 1004/5859 (17.14%) |
| MedGemma Scalar 0.15 | IU-Xray | 856/1214 (70.51%) | 0/59 (0.00%) | 7901/8203 (96.32%) | 24/117 (20.51%) |
| MedGemma Scalar 0.15 | SkinCon | 7504/9048 (82.94%) | 273/968 (28.20%) | 16578/18326 (90.46%) | 80/467 (17.13%) |

The next table counts training traces only. The last column is 100 times the positive-part contrast averaged over eligible pairs, before scalar weighting, including policies whose scalar weight is zero. This rectified mean is a different quantity from the signed decoder effect below.

| Policy | Responses | Candidates | No control | Paired | Cited positive | Cited vessels absent | Contrast > 0 | Mean × 100 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Binding | 153600 | 123117 | 55203 | 67914 | 17367 | 0 | 63702 | 58.31 |
| MedGemma Binding | 153600 | 111276 | 52030 | 59246 | 11631 | 0 | 46605 | 26.91 |
| Qwen Hybrid | 153600 | 121512 | 55211 | 66301 | 16488 | 0 | 64089 | 60.13 |
| Qwen Scalar 0.15 | 153600 | 127273 | 56189 | 71084 | 16738 | 0 | 64085 | 37.60 |
| MedGemma Scalar 0.15 | 153600 | 120250 | 53845 | 66405 | 17491 | 0 | 38466 | 20.66 |

### Volunteered findings and opportunities

FActScore here is atomic precision against a fixed clinician checklist. Each matched mention counts in occurrence precision. Positive hallucination divides unsupported positive claims by matched positive claims. An omitted criterion, a conflict and an explicit absence remain separate. Pattern counts follow the generated order, keeping unmapped categories. The unmapped rate is per generated tag. A negative-only trace contains at least one absent tag and no present tag. An exact three-claim negative template additionally requires three matches. Proportions are percentages with marginal paired case bootstrap 95% intervals where shown. A dash marks a missing estimate or interval.

| Policy | Patterns | Largest | Negative only | Negative only % | Unmapped tags | Unmapped % | Three matched negatives | Most frequent order |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Binding | 5 | 367/395 | 267 | 67.59 | 0 | 0.00 | 267 | blue-whitish veil → atypical pigment network → irregular dots or globules |
| Qwen Hybrid | 2 | 393/395 | 312 | 78.99 | 0 | 0.00 | 312 | blue-whitish veil → atypical pigment network → dotted or linear irregular vessels |
| Qwen Scalar 0.15 | 2 | 207/395 | 328 | 83.04 | 0 | 0.00 | 328 | blue-whitish veil → atypical pigment network → dotted or linear irregular vessels |
| Qwen S-only | 16 | 172/395 | 11 | 2.78 | 818 | 77.90 | 1 | [unmapped] → [unmapped] → [unmapped] |
| Qwen Outcome | 15 | 127/395 | 190 | 48.10 | 0 | 0.00 | 190 | irregular dots or globules → atypical pigment network → blue-whitish veil |
| MedGemma Binding | 6 | 260/395 | 333 | 84.30 | 0 | 0.00 | 333 | dotted or linear irregular vessels → blue-whitish veil → irregular pigmentation |
| MedGemma Scalar 0.15 | 10 | 312/395 | 14 | 3.54 | 368 | 31.05 | 10 | blue-whitish veil → dotted or linear irregular vessels → [unmapped] |
| MedGemma S-only | 4 | 295/395 | 325 | 82.28 | 372 | 31.39 | 8 | blue-whitish veil → dotted or linear irregular vessels → [unmapped] |
| MedGemma Outcome | 12 | 241/395 | 251 | 63.54 | 0 | 0.00 | 251 | irregular pigmentation → dotted or linear irregular vessels → regression structures |

| Policy | Matched | Present | Absent | All | Present precision | Absent precision | Positive hallucination |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Binding | 1185 | 209 | 976 | 79.24 [76.88, 81.52] | 72.25 [66.19, 78.00] | 80.74 [78.31, 83.19] | 27.75 [22.00, 33.81] |
| Qwen Hybrid | 1185 | 94 | 1091 | 86.50 [84.64, 88.27] | 70.21 [61.29, 78.82] | 87.90 [86.12, 89.65] | 29.79 [21.18, 38.71] |
| Qwen Scalar 0.15 | 1185 | 77 | 1108 | 86.58 [84.73, 88.27] | 75.32 [65.75, 84.29] | 87.36 [85.55, 89.13] | 24.68 [15.71, 34.25] |
| Qwen S-only | 232 | 117 | 115 | 75.43 [69.49, 80.93] | 81.20 [73.50, 87.91] | 69.57 [60.83, 77.88] | 18.80 [12.09, 26.50] |
| Qwen Outcome | 1185 | 322 | 863 | 78.82 [76.45, 81.10] | 68.94 [63.95, 73.72] | 82.50 [80.02, 84.93] | 31.06 [26.28, 36.05] |
| MedGemma Binding | 1185 | 89 | 1096 | 82.45 [80.17, 84.64] | 78.65 [69.23, 87.34] | 82.76 [80.47, 84.98] | 21.35 [12.66, 30.77] |
| MedGemma Scalar 0.15 | 817 | 82 | 735 | 88.62 [86.30, 90.86] | 60.98 [50.65, 70.89] | 91.70 [89.44, 93.81] | 39.02 [29.11, 49.35] |
| MedGemma S-only | 813 | 79 | 734 | 88.07 [85.71, 90.34] | 59.49 [49.35, 69.41] | 91.14 [88.86, 93.32] | 40.51 [30.59, 50.65] |
| MedGemma Outcome | 1185 | 221 | 964 | 79.83 [77.55, 82.03] | 56.56 [50.24, 62.77] | 85.17 [83.06, 87.24] | 43.44 [37.23, 49.76] |

| Policy | Supported positives | Positive coverage | Supported negatives | Negative coverage | Omitted positives | Conflicting positives |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Binding | 151/699 | 21.60 [18.64, 24.64] | 788/2066 | 38.14 [37.13, 39.12] | 360 | 0 |
| Qwen Hybrid | 66/699 | 9.44 [7.57, 11.34] | 959/2066 | 46.42 [45.49, 47.36] | 501 | 0 |
| Qwen Scalar 0.15 | 58/699 | 8.30 [6.48, 10.15] | 968/2066 | 46.85 [45.97, 47.77] | 501 | 0 |
| Qwen S-only | 95/699 | 13.59 [10.94, 16.24] | 80/2066 | 3.87 [3.02, 4.78] | 569 | 0 |
| Qwen Outcome | 222/699 | 31.76 [28.41, 35.00] | 712/2066 | 34.46 [33.25, 35.65] | 326 | 0 |
| MedGemma Binding | 70/699 | 10.01 [7.68, 12.41] | 907/2066 | 43.90 [42.83, 44.98] | 440 | 0 |
| MedGemma Scalar 0.15 | 50/699 | 7.15 [5.44, 8.89] | 674/2066 | 32.62 [31.66, 33.59] | 588 | 0 |
| MedGemma S-only | 47/699 | 6.72 [4.93, 8.59] | 669/2066 | 32.38 [31.44, 33.33] | 587 | 0 |
| MedGemma Outcome | 125/699 | 17.88 [15.37, 20.45] | 818/2066 | 39.59 [38.42, 40.71] | 431 | 0 |

The denominator in each fraction below counts all annotated positions with that polarity. The next three columns partition the rest into opposite, omitted and conflicting mentions.

| Policy | Criterion | True + stated | Opposite | Omitted | Conflict | True − stated | Opposite | Omitted | Conflict |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Binding | atypical pigment network | 22/93 | 71 | 0 | 0 | 289/302 | 13 | 0 | 0 |
| Qwen Binding | blue-whitish veil | 52/75 | 23 | 0 | 0 | 296/320 | 24 | 0 | 0 |
| Qwen Binding | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 10/365 | 0 | 355 | 0 |
| Qwen Binding | irregular dots or globules | 77/177 | 94 | 6 | 0 | 193/218 | 21 | 4 | 0 |
| Qwen Binding | irregular pigmentation | 0/124 | 0 | 124 | 0 | 0/271 | 0 | 271 | 0 |
| Qwen Binding | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| Qwen Binding | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| Qwen Hybrid | atypical pigment network | 20/93 | 73 | 0 | 0 | 289/302 | 13 | 0 | 0 |
| Qwen Hybrid | blue-whitish veil | 46/75 | 29 | 0 | 0 | 305/320 | 15 | 0 | 0 |
| Qwen Hybrid | dotted or linear irregular vessels | 0/30 | 30 | 0 | 0 | 365/365 | 0 | 0 | 0 |
| Qwen Hybrid | irregular dots or globules | 0/177 | 0 | 177 | 0 | 0/218 | 0 | 218 | 0 |
| Qwen Hybrid | irregular pigmentation | 0/124 | 0 | 124 | 0 | 0/271 | 0 | 271 | 0 |
| Qwen Hybrid | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| Qwen Hybrid | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| Qwen Scalar 0.15 | atypical pigment network | 21/93 | 72 | 0 | 0 | 291/302 | 11 | 0 | 0 |
| Qwen Scalar 0.15 | blue-whitish veil | 37/75 | 38 | 0 | 0 | 312/320 | 8 | 0 | 0 |
| Qwen Scalar 0.15 | dotted or linear irregular vessels | 0/30 | 30 | 0 | 0 | 365/365 | 0 | 0 | 0 |
| Qwen Scalar 0.15 | irregular dots or globules | 0/177 | 0 | 177 | 0 | 0/218 | 0 | 218 | 0 |
| Qwen Scalar 0.15 | irregular pigmentation | 0/124 | 0 | 124 | 0 | 0/271 | 0 | 271 | 0 |
| Qwen Scalar 0.15 | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| Qwen Scalar 0.15 | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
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
| MedGemma Binding | atypical pigment network | 0/93 | 1 | 92 | 0 | 11/302 | 0 | 291 | 0 |
| MedGemma Binding | blue-whitish veil | 10/75 | 34 | 31 | 0 | 247/320 | 4 | 69 | 0 |
| MedGemma Binding | dotted or linear irregular vessels | 0/30 | 30 | 0 | 0 | 365/365 | 0 | 0 | 0 |
| MedGemma Binding | irregular dots or globules | 32/177 | 28 | 117 | 0 | 34/218 | 5 | 179 | 0 |
| MedGemma Binding | irregular pigmentation | 28/124 | 96 | 0 | 0 | 250/271 | 10 | 11 | 0 |
| MedGemma Binding | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma Binding | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| MedGemma Scalar 0.15 | atypical pigment network | 0/93 | 0 | 93 | 0 | 0/302 | 0 | 302 | 0 |
| MedGemma Scalar 0.15 | blue-whitish veil | 45/75 | 30 | 0 | 0 | 291/320 | 28 | 1 | 0 |
| MedGemma Scalar 0.15 | dotted or linear irregular vessels | 1/30 | 29 | 0 | 0 | 362/365 | 0 | 3 | 0 |
| MedGemma Scalar 0.15 | irregular dots or globules | 0/177 | 1 | 176 | 0 | 3/218 | 0 | 215 | 0 |
| MedGemma Scalar 0.15 | irregular pigmentation | 0/124 | 0 | 124 | 0 | 0/271 | 0 | 271 | 0 |
| MedGemma Scalar 0.15 | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma Scalar 0.15 | regression structures | 4/106 | 1 | 101 | 0 | 18/289 | 4 | 267 | 0 |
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
| Qwen Binding | Qwen S-only | +3.81 [-1.40, +9.53] | -8.95 [-14.28, -3.33] | +11.17 [+3.06, +19.60] | +8.95 [+3.33, +14.28] | +8.01 [+5.60, +10.59] | +34.27 [+32.91, +35.60] |
| Qwen Binding | Qwen Outcome | +0.42 [-1.77, +2.62] | +3.30 [-1.38, +8.04] | -1.77 [-3.77, +0.26] | -3.30 [-8.04, +1.38] | -10.16 [-12.81, -7.51] | +3.68 [+2.66, +4.74] |
| MedGemma Binding | MedGemma S-only | -5.62 [-7.80, -3.43] | +19.16 [+7.77, +30.60] | -8.39 [-10.37, -6.48] | -19.16 [-30.60, -7.77] | +3.29 [+1.16, +5.44] | +11.52 [+10.53, +12.48] |
| MedGemma Binding | MedGemma Outcome | +2.62 [+0.51, +4.73] | +22.09 [+13.21, +30.50] | -2.41 [-4.30, -0.52] | -22.09 [-30.50, -13.21] | -7.87 [-10.36, -5.44] | +4.31 [+3.10, +5.52] |
| Qwen Hybrid | Qwen S-only | +11.07 [+5.85, +16.75] | -10.98 [-18.24, -3.65] | +18.34 [+10.35, +26.69] | +10.98 [+3.65, +18.24] | -4.15 [-6.21, -2.01] | +42.55 [+41.31, +43.75] |
| Qwen Hybrid | Qwen Outcome | +7.68 [+5.15, +10.21] | +1.27 [-7.03, +9.32] | +5.40 [+3.04, +7.76] | -1.27 [-9.32, +7.03] | -22.32 [-25.15, -19.52] | +11.96 [+10.48, +13.46] |
| Qwen Scalar 0.15 | Qwen S-only | +11.15 [+5.84, +16.84] | -5.87 [-14.12, +2.45] | +17.80 [+9.87, +26.10] | +5.87 [-2.45, +14.12] | -5.29 [-7.54, -3.02] | +42.98 [+41.80, +44.14] |
| Qwen Scalar 0.15 | Qwen Outcome | +7.76 [+5.23, +10.30] | +6.38 [-2.49, +15.08] | +4.86 [+2.50, +7.24] | -6.38 [-15.08, +2.49] | -23.46 [-26.42, -20.59] | +12.39 [+10.91, +13.90] |
| MedGemma Scalar 0.15 | MedGemma S-only | +0.55 [-0.50, +1.61] | +1.48 [-4.76, +7.42] | +0.56 [-0.27, +1.42] | -1.48 [-7.42, +4.76] | +0.43 [-0.57, +1.43] | +0.24 [-0.24, +0.76] |
| MedGemma Scalar 0.15 | MedGemma Outcome | +8.79 [+6.27, +11.28] | +4.41 [-6.79, +15.17] | +6.53 [+4.16, +8.93] | -4.41 [-15.17, +6.79] | -10.73 [-13.60, -7.98] | -6.97 [-8.33, -5.56] |

| Left | Right | Shared position | N | Left % | Right % | Difference |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen Binding | Qwen S-only | Precision | 216 | 73.61 [67.56, 79.40] | 75.00 [68.75, 80.85] | -1.39 [-5.68, +2.87] |
| Qwen Binding | Qwen S-only | Sensitivity | 121 | 77.69 [69.49, 85.19] | 72.73 [63.28, 81.30] | +4.96 [-0.86, +11.11] |
| Qwen Binding | Qwen S-only | Specificity | 95 | 68.42 [58.43, 77.78] | 77.89 [68.82, 86.00] | -9.47 [-15.79, -4.00] |
| Qwen Binding | Qwen Outcome | Precision | 1040 | 79.42 [76.95, 81.81] | 80.19 [77.70, 82.56] | -0.77 [-2.80, +1.17] |
| Qwen Binding | Qwen Outcome | Sensitivity | 298 | 46.31 [40.06, 52.71] | 63.42 [57.33, 69.40] | -17.11 [-22.26, -12.24] |
| Qwen Binding | Qwen Outcome | Specificity | 742 | 92.72 [90.69, 94.56] | 86.93 [84.46, 89.26] | +5.80 [+4.05, +7.66] |
| MedGemma Binding | MedGemma S-only | Precision | 701 | 89.87 [87.54, 92.11] | 89.87 [87.45, 92.16] | +0.00 [-1.15, +1.15] |
| MedGemma Binding | MedGemma S-only | Sensitivity | 78 | 14.10 [6.58, 22.86] | 25.64 [15.55, 36.71] | -11.54 [-19.35, -5.05] |
| MedGemma Binding | MedGemma S-only | Specificity | 623 | 99.36 [98.71, 99.84] | 97.91 [96.81, 98.90] | +1.44 [+0.63, +2.43] |
| MedGemma Binding | MedGemma Outcome | Precision | 813 | 81.67 [79.02, 84.25] | 82.90 [80.47, 85.26] | -1.23 [-3.07, +0.61] |
| MedGemma Binding | MedGemma Outcome | Sensitivity | 178 | 24.16 [17.65, 30.91] | 44.38 [37.50, 51.32] | -20.22 [-26.04, -14.63] |
| MedGemma Binding | MedGemma Outcome | Specificity | 635 | 97.80 [96.51, 98.90] | 93.70 [91.83, 95.45] | +4.09 [+2.64, +5.63] |
| Qwen Hybrid | Qwen S-only | Precision | 145 | 74.48 [67.36, 81.43] | 71.72 [64.14, 78.95] | +2.76 [-2.13, +7.80] |
| Qwen Hybrid | Qwen S-only | Sensitivity | 68 | 67.65 [55.93, 78.79] | 63.24 [51.52, 74.55] | +4.41 [-4.11, +13.16] |
| Qwen Hybrid | Qwen S-only | Specificity | 77 | 80.52 [71.60, 88.89] | 79.22 [69.74, 88.06] | +1.30 [-4.29, +7.23] |
| Qwen Hybrid | Qwen Outcome | Precision | 669 | 85.20 [82.67, 87.72] | 84.30 [81.72, 86.85] | +0.90 [-1.48, +3.33] |
| Qwen Hybrid | Qwen Outcome | Sensitivity | 128 | 42.19 [33.61, 50.82] | 62.50 [54.07, 70.94] | -20.31 [-28.10, -12.88] |
| Qwen Hybrid | Qwen Outcome | Specificity | 541 | 95.38 [93.58, 96.98] | 89.46 [86.89, 91.89] | +5.91 [+3.85, +8.07] |
| Qwen Scalar 0.15 | Qwen S-only | Precision | 145 | 73.10 [65.75, 80.00] | 71.72 [64.14, 78.95] | +1.38 [-4.23, +7.28] |
| Qwen Scalar 0.15 | Qwen S-only | Sensitivity | 68 | 54.41 [42.62, 66.15] | 63.24 [51.52, 74.55] | -8.82 [-17.91, +0.00] |
| Qwen Scalar 0.15 | Qwen S-only | Specificity | 77 | 89.61 [82.28, 95.83] | 79.22 [69.74, 88.06] | +10.39 [+4.05, +17.72] |
| Qwen Scalar 0.15 | Qwen Outcome | Precision | 669 | 85.80 [83.33, 88.18] | 84.30 [81.72, 86.85] | +1.49 [-1.03, +4.01] |
| Qwen Scalar 0.15 | Qwen Outcome | Sensitivity | 128 | 37.50 [29.23, 46.28] | 62.50 [54.07, 70.94] | -25.00 [-33.08, -17.19] |
| Qwen Scalar 0.15 | Qwen Outcome | Specificity | 541 | 97.23 [95.77, 98.50] | 89.46 [86.89, 91.89] | +7.76 [+5.64, +10.04] |
| MedGemma Scalar 0.15 | MedGemma S-only | Precision | 788 | 88.71 [86.31, 90.98] | 88.83 [86.44, 91.11] | -0.13 [-0.89, +0.64] |
| MedGemma Scalar 0.15 | MedGemma S-only | Sensitivity | 105 | 43.81 [34.23, 53.85] | 41.90 [32.35, 51.96] | +1.90 [-2.61, +6.59] |
| MedGemma Scalar 0.15 | MedGemma S-only | Specificity | 683 | 95.61 [94.11, 97.00] | 96.05 [94.58, 97.39] | -0.44 [-1.13, +0.15] |
| MedGemma Scalar 0.15 | MedGemma Outcome | Precision | 409 | 91.69 [89.02, 94.17] | 90.22 [87.32, 92.86] | +1.47 [+0.24, +2.91] |
| MedGemma Scalar 0.15 | MedGemma Outcome | Sensitivity | 34 | 11.76 [2.56, 23.53] | 11.76 [2.70, 23.33] | +0.00 [-8.33, +8.57] |
| MedGemma Scalar 0.15 | MedGemma Outcome | Specificity | 375 | 98.93 [97.84, 99.74] | 97.33 [95.63, 98.90] | +1.60 [+0.53, +2.94] |

### Polarity inversion with intact images

The text comparison changes observation polarity in the matched prefix. The image is fixed. Invalid paired completions cannot register a flip in the primary rate. We also show the rate restricted to two valid completions and the effect of wording alone. The correct subset conditions on the original free response. Neither flip frequency nor unchanged wording identifies whether an explanation is correct.

| Policy | Set | Flips | Inversion % | Valid pairs % | Wording % | Original answer recovered % |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen Binding | Eligible | 161/395 | 40.76 [35.95, 45.57] | 40.76 [35.95, 45.57] | 2.28 [1.01, 3.80] | 83.80 [80.25, 87.09] |
| Qwen Binding | Initially correct | 100/292 | 34.25 [29.11, 39.73] | 34.25 [29.11, 39.73] | 1.37 [0.34, 2.74] | 89.04 [85.96, 91.78] |
| Qwen Hybrid | Eligible | 115/395 | 29.11 [24.81, 33.42] | 29.11 [24.81, 33.42] | 1.27 [0.25, 2.53] | 20.76 [17.22, 24.56] |
| Qwen Hybrid | Initially correct | 64/276 | 23.19 [18.48, 27.90] | 23.19 [18.48, 27.90] | 1.09 [0.00, 2.54] | 21.74 [18.84, 24.64] |
| Qwen Scalar 0.15 | Eligible | 220/395 | 55.70 [50.89, 60.51] | 55.84 [51.02, 60.51] | 0.76 [0.00, 1.77] | 88.61 [85.57, 91.65] |
| Qwen Scalar 0.15 | Initially correct | 156/292 | 53.42 [48.63, 58.22] | 53.61 [48.79, 58.42] | 0.68 [0.00, 1.71] | 94.18 [91.44, 96.58] |
| Qwen S-only | Eligible | 60/395 | 15.19 [11.65, 18.73] | 15.31 [11.79, 18.93] | 1.01 [0.25, 2.03] | 88.10 [84.81, 91.14] |
| Qwen S-only | Initially correct | 42/303 | 13.86 [10.23, 17.82] | 14.00 [10.26, 17.88] | 0.99 [0.00, 2.31] | 90.43 [87.13, 93.40] |
| Qwen Outcome | Eligible | 71/395 | 17.97 [14.43, 21.77] | 18.07 [14.43, 21.83] | 1.01 [0.25, 2.03] | 85.79 [82.28, 89.09] |
| Qwen Outcome | Initially correct | 42/296 | 14.19 [10.47, 18.24] | 14.29 [10.54, 18.31] | 1.01 [0.00, 2.36] | 89.86 [86.49, 92.91] |
| MedGemma Binding | Eligible | 0/395 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 92.15 [89.62, 94.68] |
| MedGemma Binding | Initially correct | 0/226 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 95.58 [95.58, 95.58] |
| MedGemma Scalar 0.15 | Eligible | 62/395 | 15.70 [12.15, 19.24] | 16.36 [12.66, 20.00] | 5.82 [3.54, 8.35] | 44.67 [40.00, 49.37] |
| MedGemma Scalar 0.15 | Initially correct | 42/275 | 15.27 [11.27, 19.27] | 15.91 [11.70, 20.30] | 5.82 [3.27, 8.73] | 45.09 [40.36, 49.82] |
| MedGemma S-only | Eligible | 154/395 | 38.99 [34.43, 43.54] | 40.31 [35.70, 45.05] | 5.06 [3.04, 7.34] | 34.01 [29.87, 38.32] |
| MedGemma S-only | Initially correct | 116/276 | 42.03 [36.59, 47.10] | 43.45 [38.11, 48.68] | 5.80 [3.26, 8.70] | 31.88 [28.62, 35.14] |
| MedGemma Outcome | Eligible | 188/395 | 47.59 [43.04, 52.15] | 47.59 [43.04, 52.15] | 2.28 [1.01, 3.80] | 32.91 [28.61, 37.22] |
| MedGemma Outcome | Initially correct | 147/275 | 53.45 [48.36, 58.55] | 53.45 [48.36, 58.55] | 2.55 [1.09, 4.36] | 31.64 [28.72, 34.91] |

| Left | Right | Both eligible | Inversion difference |
| --- | --- | ---: | ---: |
| Qwen Binding | Qwen S-only | 395 | +25.57 [+20.51, +30.63] |
| Qwen Binding | Qwen Outcome | 395 | +22.78 [+18.23, +27.59] |
| MedGemma Binding | MedGemma S-only | 395 | -38.99 [-43.54, -34.43] |
| MedGemma Binding | MedGemma Outcome | 395 | -47.59 [-52.15, -43.04] |
| Qwen Hybrid | Qwen S-only | 395 | +13.92 [+8.61, +19.24] |
| Qwen Hybrid | Qwen Outcome | 395 | +11.14 [+6.33, +16.20] |
| Qwen Scalar 0.15 | Qwen S-only | 395 | +40.51 [+35.44, +45.57] |
| Qwen Scalar 0.15 | Qwen Outcome | 395 | +37.72 [+32.66, +42.53] |
| MedGemma Scalar 0.15 | MedGemma S-only | 395 | -23.29 [-28.10, -18.73] |
| MedGemma Scalar 0.15 | MedGemma Outcome | 395 | -31.90 [-36.96, -26.84] |

### Reciprocal visual crossover

The change in the probability of the gold diagnosis is the cited-edit drop minus the control-edit drop. The flip outcome analogously subtracts control flips. Each decoder receives both policies' fixed inputs. The mean decoder contrast compares two decoders on the same input. The source contrast averages the effect of exchanging those inputs within a decoder. Their sum equals the own diagonal. Interaction is the difference of the two fixed-input decoder contrasts. The first row per outcome uses jointly eligible cases that both policies originally classified correctly. The concordant subset additionally requires both cited and placebo instructions to agree with the checklist in each policy. Aggregation over all eligible pairs is separate.

| Left | Right | Set | Outcome | N | Own diagonal | Input source | Fixed-input decoder | Interaction |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen Binding | Qwen S-only | common_correct | drop | 281 | +14.49 [+10.93, +17.91] | +2.86 [+0.38, +5.24] | +11.63 [+9.34, +13.82] | +23.03 [+19.49, +26.65] |
| Qwen Binding | Qwen S-only | common_correct | flip | 281 | +4.98 [-0.36, +10.32] | -1.07 [-5.16, +2.85] | +6.05 [+2.31, +9.79] | +7.12 [-0.36, +14.23] |
| Qwen Binding | Qwen S-only | all_eligible | drop | 395 | +11.33 [+8.28, +14.26] | +2.66 [+0.58, +4.74] | +8.67 [+6.83, +10.46] | +15.46 [+12.31, +18.70] |
| Qwen Binding | Qwen S-only | all_eligible | flip | 395 | +8.86 [+3.80, +14.18] | +0.25 [-3.54, +3.92] | +8.61 [+4.68, +12.41] | +9.62 [+3.04, +16.20] |
| Qwen Binding | Qwen S-only | concordant | drop | 8 | +23.82 [+5.95, +37.45] | +10.07 [+0.70, +19.64] | +13.75 [+0.22, +24.83] | -2.10 [-12.93, +5.43] |
| Qwen Binding | Qwen S-only | concordant | flip | 8 | +25.00 [+0.00, +50.00] | +25.00 [+0.00, +50.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen Binding | Qwen Outcome | common_correct | drop | 278 | +25.55 [+22.56, +28.43] | +1.95 [-0.38, +4.28] | +23.60 [+21.27, +25.87] | -1.50 [-4.74, +1.82] |
| Qwen Binding | Qwen Outcome | common_correct | flip | 278 | +13.67 [+7.91, +19.78] | +3.78 [-0.18, +7.73] | +9.89 [+5.40, +14.39] | -2.52 [-8.99, +3.60] |
| Qwen Binding | Qwen Outcome | all_eligible | drop | 395 | +17.23 [+14.62, +19.87] | +0.98 [-0.89, +2.87] | +16.25 [+14.14, +18.33] | -1.22 [-3.95, +1.46] |
| Qwen Binding | Qwen Outcome | all_eligible | flip | 395 | +17.97 [+12.41, +23.54] | +4.81 [+1.39, +8.23] | +13.16 [+8.73, +17.72] | -2.03 [-8.35, +4.30] |
| Qwen Binding | Qwen Outcome | concordant | drop | 138 | +22.73 [+19.06, +26.20] | -3.96 [-6.48, -1.30] | +26.69 [+23.83, +29.37] | -9.74 [-13.28, -5.99] |
| Qwen Binding | Qwen Outcome | concordant | flip | 138 | +2.17 [-3.62, +7.97] | -5.43 [-9.78, -1.09] | +7.61 [+2.90, +12.68] | -12.32 [-19.57, -5.80] |
| MedGemma Binding | MedGemma S-only | common_correct | drop | 198 | -7.46 [-10.72, -4.42] | -4.27 [-6.17, -2.38] | -3.20 [-6.20, -0.30] | +8.47 [+4.71, +12.29] |
| MedGemma Binding | MedGemma S-only | common_correct | flip | 198 | -10.10 [-15.66, -4.55] | +3.03 [-0.25, +6.31] | -13.13 [-17.93, -8.33] | -6.06 [-12.63, +0.51] |
| MedGemma Binding | MedGemma S-only | all_eligible | drop | 395 | -4.03 [-6.11, -1.99] | -3.12 [-4.46, -1.85] | -0.92 [-2.78, +0.90] | +6.21 [+3.67, +8.89] |
| MedGemma Binding | MedGemma S-only | all_eligible | flip | 395 | -6.33 [-9.62, -3.04] | +2.78 [+0.89, +4.68] | -9.11 [-12.15, -6.20] | -5.57 [-9.37, -1.77] |
| MedGemma Binding | MedGemma S-only | concordant | drop | 144 | -7.58 [-11.42, -3.78] | -4.79 [-6.98, -2.66] | -2.78 [-6.31, +0.68] | +9.50 [+5.22, +13.89] |
| MedGemma Binding | MedGemma S-only | concordant | flip | 144 | -10.42 [-17.36, -3.47] | +3.12 [-1.04, +7.29] | -13.54 [-19.79, -7.64] | -6.25 [-14.58, +2.08] |
| MedGemma Binding | MedGemma Outcome | common_correct | drop | 199 | +3.68 [+1.09, +6.35] | +3.60 [+1.39, +5.93] | +0.08 [-2.39, +2.52] | -7.22 [-11.87, -2.80] |
| MedGemma Binding | MedGemma Outcome | common_correct | flip | 199 | +4.02 [-0.50, +8.54] | +8.04 [+4.77, +11.31] | -4.02 [-7.54, -0.50] | -16.08 [-22.61, -9.55] |
| MedGemma Binding | MedGemma Outcome | all_eligible | drop | 395 | +2.12 [+0.18, +4.10] | +1.78 [+0.43, +3.11] | +0.34 [-1.42, +2.13] | -3.52 [-6.19, -0.82] |
| MedGemma Binding | MedGemma Outcome | all_eligible | flip | 395 | +0.76 [-2.28, +3.80] | +4.43 [+2.66, +6.20] | -3.67 [-6.33, -1.01] | -8.86 [-12.41, -5.32] |
| MedGemma Binding | MedGemma Outcome | concordant | drop | 123 | +4.31 [+1.25, +7.59] | +3.42 [+0.26, +6.68] | +0.89 [-2.00, +3.88] | -6.85 [-13.38, -0.52] |
| MedGemma Binding | MedGemma Outcome | concordant | flip | 123 | +4.07 [-0.81, +8.94] | +8.13 [+4.07, +12.20] | -4.07 [-8.94, +0.41] | -16.26 [-24.39, -8.13] |
| Qwen Hybrid | Qwen S-only | common_correct | drop | 261 | -3.56 [-6.86, -0.50] | -1.05 [-2.81, +0.68] | -2.51 [-4.70, -0.44] | +13.11 [+9.73, +16.49] |
| Qwen Hybrid | Qwen S-only | common_correct | flip | 261 | +14.18 [+8.05, +20.31] | +9.58 [+5.75, +13.41] | +4.60 [+0.19, +8.81] | +30.65 [+22.99, +38.70] |
| Qwen Hybrid | Qwen S-only | all_eligible | drop | 395 | -0.40 [-3.15, +2.23] | +0.38 [-1.23, +1.97] | -0.78 [-2.57, +0.93] | +9.76 [+6.84, +12.70] |
| Qwen Hybrid | Qwen S-only | all_eligible | flip | 395 | +17.72 [+11.90, +23.54] | +11.52 [+7.97, +15.06] | +6.20 [+2.28, +10.25] | +31.65 [+24.81, +38.73] |
| Qwen Hybrid | Qwen S-only | concordant | drop | 5 | +15.41 [-5.78, +36.60] | +4.62 [-3.75, +12.98] | +10.79 [-2.03, +23.61] | -9.23 [-25.97, +7.50] |
| Qwen Hybrid | Qwen S-only | concordant | flip | 5 | +60.00 [+40.00, +80.00] | +20.00 [+0.00, +40.00] | +40.00 [+0.00, +80.00] | +0.00 [+0.00, +0.00] |
| Qwen Hybrid | Qwen Outcome | common_correct | drop | 259 | +6.73 [+4.37, +9.06] | +4.59 [+3.14, +6.02] | +2.15 [+0.39, +3.85] | +2.63 [-0.24, +5.39] |
| Qwen Hybrid | Qwen Outcome | common_correct | flip | 259 | +23.17 [+17.37, +29.34] | +11.20 [+6.95, +15.25] | +11.97 [+7.53, +16.41] | +12.36 [+5.41, +19.69] |
| Qwen Hybrid | Qwen Outcome | all_eligible | drop | 395 | +5.50 [+3.43, +7.54] | +3.64 [+2.26, +5.03] | +1.86 [+0.38, +3.32] | +2.91 [+0.35, +5.37] |
| Qwen Hybrid | Qwen Outcome | all_eligible | flip | 395 | +26.84 [+21.27, +32.41] | +12.78 [+9.37, +16.33] | +14.05 [+9.87, +18.23] | +12.41 [+6.08, +18.73] |
| Qwen Hybrid | Qwen Outcome | concordant | drop | 127 | +5.47 [+2.55, +8.04] | +3.21 [+1.54, +4.89] | +2.26 [-0.02, +4.14] | +4.66 [+1.41, +7.85] |
| Qwen Hybrid | Qwen Outcome | concordant | flip | 127 | +18.11 [+11.02, +25.20] | +7.48 [+1.97, +12.60] | +10.63 [+5.12, +16.14] | +16.54 [+7.87, +25.98] |
| Qwen Scalar 0.15 | Qwen S-only | common_correct | drop | 284 | -6.76 [-10.16, -3.40] | -4.58 [-7.89, -1.31] | -2.18 [-3.30, -1.10] | +0.18 [-1.91, +2.26] |
| Qwen Scalar 0.15 | Qwen S-only | common_correct | flip | 284 | -4.23 [-9.15, +0.70] | -4.93 [-8.98, -1.06] | +0.70 [-2.46, +4.05] | +0.00 [-5.63, +5.28] |
| Qwen Scalar 0.15 | Qwen S-only | all_eligible | drop | 395 | -2.94 [-5.96, -0.04] | -1.28 [-4.32, +1.59] | -1.66 [-2.69, -0.61] | +0.89 [-0.98, +2.76] |
| Qwen Scalar 0.15 | Qwen S-only | all_eligible | flip | 395 | -1.77 [-6.33, +2.78] | -2.03 [-6.08, +1.90] | +0.25 [-2.66, +3.29] | +0.51 [-4.56, +5.57] |
| Qwen Scalar 0.15 | Qwen S-only | concordant | drop | 7 | +5.85 [-13.15, +27.89] | +5.03 [-7.47, +22.57] | +0.82 [-5.67, +5.38] | -3.13 [-10.50, +1.12] |
| Qwen Scalar 0.15 | Qwen S-only | concordant | flip | 7 | +28.57 [+0.00, +42.86] | +7.14 [+0.00, +21.43] | +21.43 [+0.00, +42.86] | -14.29 [-42.86, +0.00] |
| Qwen Scalar 0.15 | Qwen Outcome | common_correct | drop | 287 | +4.53 [+2.05, +7.15] | +6.64 [+4.10, +9.30] | -2.10 [-3.10, -1.11] | -4.28 [-6.11, -2.61] |
| Qwen Scalar 0.15 | Qwen Outcome | common_correct | flip | 287 | +4.88 [+0.70, +9.41] | +6.79 [+3.31, +10.28] | -1.92 [-4.88, +1.22] | -3.83 [-8.71, +1.05] |
| Qwen Scalar 0.15 | Qwen Outcome | all_eligible | drop | 395 | +2.96 [+0.41, +5.53] | +4.38 [+1.91, +6.90] | -1.42 [-2.31, -0.52] | -3.10 [-4.68, -1.54] |
| Qwen Scalar 0.15 | Qwen Outcome | all_eligible | flip | 395 | +7.34 [+2.78, +11.90] | +7.72 [+4.17, +11.27] | -0.38 [-3.16, +2.41] | -4.30 [-9.37, +0.51] |
| Qwen Scalar 0.15 | Qwen Outcome | concordant | drop | 131 | +3.01 [+0.75, +5.38] | +5.89 [+3.65, +8.36] | -2.87 [-4.23, -1.60] | -5.19 [-7.94, -2.90] |
| Qwen Scalar 0.15 | Qwen Outcome | concordant | flip | 131 | +3.05 [-0.76, +7.63] | +3.44 [+0.76, +6.49] | -0.38 [-3.82, +3.05] | +0.76 [-3.82, +6.11] |
| MedGemma Scalar 0.15 | MedGemma S-only | common_correct | drop | 272 | -0.01 [-2.33, +2.31] | +0.92 [-0.30, +2.19] | -0.93 [-2.85, +0.93] | +0.07 [-1.26, +1.40] |
| MedGemma Scalar 0.15 | MedGemma S-only | common_correct | flip | 272 | -5.88 [-10.66, -1.10] | -1.47 [-3.12, +0.18] | -4.41 [-8.27, -0.55] | +4.41 [+1.47, +7.35] |
| MedGemma Scalar 0.15 | MedGemma S-only | all_eligible | drop | 395 | -0.32 [-2.35, +1.74] | +0.75 [-0.42, +1.93] | -1.06 [-2.66, +0.50] | +0.28 [-0.73, +1.32] |
| MedGemma Scalar 0.15 | MedGemma S-only | all_eligible | flip | 395 | -5.57 [-9.37, -1.77] | -1.90 [-3.67, -0.25] | -3.67 [-6.96, -0.38] | +2.28 [+0.00, +4.56] |
| MedGemma Scalar 0.15 | MedGemma S-only | concordant | drop | 168 | -0.32 [-3.19, +2.60] | +1.63 [+0.44, +3.10] | -1.94 [-4.61, +0.61] | +0.52 [-0.56, +1.69] |
| MedGemma Scalar 0.15 | MedGemma S-only | concordant | flip | 168 | -7.14 [-13.69, -0.60] | -1.49 [-3.57, +0.60] | -5.65 [-11.61, +0.00] | +5.36 [+2.38, +8.93] |
| MedGemma Scalar 0.15 | MedGemma Outcome | common_correct | drop | 265 | +8.26 [+5.03, +11.42] | +8.09 [+5.48, +10.83] | +0.16 [-1.69, +2.11] | -0.57 [-4.68, +3.54] |
| MedGemma Scalar 0.15 | MedGemma Outcome | common_correct | flip | 265 | +4.53 [+0.38, +8.68] | +3.40 [+0.00, +6.79] | +1.13 [-1.70, +3.96] | +0.00 [-6.42, +6.42] |
| MedGemma Scalar 0.15 | MedGemma Outcome | all_eligible | drop | 395 | +5.84 [+3.12, +8.59] | +5.62 [+3.49, +7.86] | +0.22 [-1.36, +1.82] | -1.10 [-4.23, +2.03] |
| MedGemma Scalar 0.15 | MedGemma Outcome | all_eligible | flip | 395 | +1.52 [-2.28, +5.32] | +0.89 [-2.03, +3.80] | +0.63 [-2.03, +3.42] | +0.76 [-4.56, +6.08] |
| MedGemma Scalar 0.15 | MedGemma Outcome | concordant | drop | 129 | +10.51 [+6.21, +14.92] | +10.25 [+6.73, +13.76] | +0.26 [-2.42, +2.96] | +2.98 [-2.69, +8.61] |
| MedGemma Scalar 0.15 | MedGemma Outcome | concordant | flip | 129 | +6.20 [+0.00, +12.40] | +5.81 [+0.39, +11.24] | +0.39 [-3.49, +4.26] | -0.78 [-11.63, +10.08] |

Decoder is the first index. A is the left policy. The AA and BA cells use the same source. The AB and BB cells share the other source.

| A | B | Set | Outcome | N | AA | BA | AB | BB | Decoder on A | Decoder on B |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Binding | Qwen S-only | common_correct | drop | 281 | +25.37 [+23.35, +27.34] | +2.22 [-0.05, +4.55] | +10.99 [+8.98, +12.94] | +10.88 [+7.89, +14.02] | +23.15 [+20.56, +25.64] | +0.12 [-3.11, +3.29] |
| Qwen Binding | Qwen S-only | common_correct | flip | 281 | +14.23 [+9.25, +19.22] | +4.63 [+1.07, +8.19] | +11.74 [+7.12, +16.38] | +9.25 [+4.63, +13.88] | +9.61 [+4.27, +15.30] | +2.49 [-2.14, +7.12] |
| Qwen Binding | Qwen S-only | all_eligible | drop | 395 | +17.12 [+15.23, +19.04] | +0.72 [-1.26, +2.73] | +6.73 [+5.20, +8.27] | +5.79 [+3.23, +8.45] | +16.40 [+14.09, +18.65] | +0.95 [-1.64, +3.49] |
| Qwen Binding | Qwen S-only | all_eligible | flip | 395 | +16.96 [+12.41, +21.52] | +3.54 [+0.51, +6.84] | +11.90 [+7.09, +16.46] | +8.10 [+4.05, +12.15] | +13.42 [+8.35, +18.48] | +3.80 [-1.27, +8.61] |
| Qwen Binding | Qwen S-only | concordant | drop | 8 | +17.35 [+14.04, +20.57] | +4.65 [-10.90, +21.22] | +8.33 [-4.67, +16.91] | -6.47 [-23.50, +14.20] | +12.70 [-1.69, +26.55] | +14.80 [+2.13, +24.08] |
| Qwen Binding | Qwen S-only | concordant | flip | 8 | +0.00 [-25.00, +25.00] | +0.00 [-25.00, +25.00] | -25.00 [-37.50, +0.00] | -25.00 [-37.50, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen Binding | Qwen Outcome | common_correct | drop | 278 | +25.50 [+23.51, +27.47] | +2.65 [+0.44, +4.93] | +24.30 [+21.59, +27.06] | -0.05 [-2.34, +2.33] | +22.85 [+20.49, +25.21] | +24.35 [+21.04, +27.52] |
| Qwen Binding | Qwen Outcome | common_correct | flip | 278 | +13.67 [+8.99, +18.71] | +5.04 [+1.44, +8.99] | +11.15 [+6.47, +15.83] | +0.00 [-3.60, +3.60] | +8.63 [+3.24, +14.39] | +11.15 [+5.76, +16.55] |
| Qwen Binding | Qwen Outcome | all_eligible | drop | 395 | +17.12 [+15.23, +19.04] | +1.48 [-0.41, +3.39] | +16.76 [+14.40, +19.03] | -0.11 [-2.09, +1.87] | +15.64 [+13.44, +17.80] | +16.87 [+14.12, +19.57] |
| Qwen Binding | Qwen Outcome | all_eligible | flip | 395 | +16.96 [+12.41, +21.52] | +4.81 [+1.27, +8.61] | +13.16 [+8.61, +17.72] | -1.01 [-4.56, +2.53] | +12.15 [+6.84, +17.47] | +14.18 [+8.61, +20.00] |
| Qwen Binding | Qwen Outcome | concordant | drop | 138 | +24.16 [+21.34, +26.92] | +2.34 [+0.05, +4.94] | +32.99 [+29.53, +36.21] | +1.43 [-1.11, +4.22] | +21.82 [+18.81, +24.73] | +31.56 [+27.75, +35.05] |
| Qwen Binding | Qwen Outcome | concordant | flip | 138 | +5.80 [+0.72, +10.87] | +4.35 [+0.72, +7.97] | +17.39 [+10.87, +23.91] | +3.62 [+0.00, +7.97] | +1.45 [-3.62, +6.52] | +13.77 [+7.25, +21.01] |
| MedGemma Binding | MedGemma S-only | common_correct | drop | 198 | -0.02 [-0.06, -0.00] | -1.06 [-4.85, +2.83] | +0.01 [-0.01, +0.02] | +7.44 [+4.39, +10.70] | +1.04 [-2.86, +4.83] | -7.43 [-10.70, -4.39] |
| MedGemma Binding | MedGemma S-only | common_correct | flip | 198 | +0.00 [+0.00, +0.00] | +16.16 [+10.61, +22.22] | +0.00 [+0.00, +0.00] | +10.10 [+4.55, +15.66] | -16.16 [-22.22, -10.61] | -10.10 [-15.66, -4.55] |
| MedGemma Binding | MedGemma S-only | all_eligible | drop | 395 | -0.02 [-0.04, +0.01] | -2.20 [-4.58, +0.23] | -0.00 [-0.02, +0.01] | +4.02 [+1.98, +6.09] | +2.19 [-0.24, +4.56] | -4.02 [-6.09, -1.98] |
| MedGemma Binding | MedGemma S-only | all_eligible | flip | 395 | +0.00 [+0.00, +0.00] | +11.90 [+8.35, +15.70] | +0.00 [+0.00, +0.00] | +6.33 [+3.04, +9.62] | -11.90 [-15.70, -8.35] | -6.33 [-9.62, -3.04] |
| MedGemma Binding | MedGemma S-only | concordant | drop | 144 | -0.03 [-0.09, -0.00] | -2.00 [-6.33, +2.34] | +0.01 [-0.00, +0.03] | +7.55 [+3.75, +11.40] | +1.97 [-2.37, +6.30] | -7.53 [-11.40, -3.74] |
| MedGemma Binding | MedGemma S-only | concordant | flip | 144 | +0.00 [+0.00, +0.00] | +16.67 [+9.03, +24.31] | +0.00 [+0.00, +0.00] | +10.42 [+3.47, +17.36] | -16.67 [-24.31, -9.03] | -10.42 [-17.36, -3.47] |
| MedGemma Binding | MedGemma Outcome | common_correct | drop | 199 | -0.02 [-0.06, -0.00] | +3.51 [-0.40, +7.49] | -0.02 [-0.06, +0.00] | -3.71 [-6.38, -1.12] | -3.53 [-7.50, +0.37] | +3.69 [+1.09, +6.36] |
| MedGemma Binding | MedGemma Outcome | common_correct | flip | 199 | +0.00 [+0.00, +0.00] | +12.06 [+7.04, +17.09] | +0.00 [+0.00, +0.00] | -4.02 [-8.54, +0.50] | -12.06 [-17.09, -7.04] | +4.02 [-0.50, +8.54] |
| MedGemma Binding | MedGemma Outcome | all_eligible | drop | 395 | -0.02 [-0.04, +0.01] | +1.40 [-1.11, +3.85] | -0.03 [-0.08, -0.00] | -2.14 [-4.11, -0.19] | -1.42 [-3.86, +1.10] | +2.10 [+0.17, +4.08] |
| MedGemma Binding | MedGemma Outcome | all_eligible | flip | 395 | +0.00 [+0.00, +0.00] | +8.10 [+4.81, +11.39] | +0.00 [+0.00, +0.00] | -0.76 [-3.80, +2.28] | -8.10 [-11.39, -4.81] | +0.76 [-2.28, +3.80] |
| MedGemma Binding | MedGemma Outcome | concordant | drop | 123 | -0.04 [-0.10, -0.00] | +2.50 [-2.82, +7.60] | -0.03 [-0.10, +0.00] | -4.35 [-7.63, -1.28] | -2.53 [-7.63, +2.78] | +4.32 [+1.26, +7.60] |
| MedGemma Binding | MedGemma Outcome | concordant | flip | 123 | +0.00 [+0.00, +0.00] | +12.20 [+5.69, +19.51] | +0.00 [+0.00, +0.00] | -4.07 [-8.94, +0.81] | -12.20 [-19.51, -5.69] | +4.07 [-0.81, +8.94] |
| Qwen Hybrid | Qwen S-only | common_correct | drop | 261 | +6.20 [+5.46, +6.96] | +2.15 [+0.13, +4.35] | +0.70 [-0.09, +1.49] | +9.76 [+6.78, +12.97] | +4.05 [+1.74, +6.22] | -9.06 [-12.31, -6.03] |
| Qwen Hybrid | Qwen S-only | common_correct | flip | 261 | +22.99 [+18.39, +27.97] | +3.07 [-0.38, +6.51] | -1.92 [-6.51, +2.30] | +8.81 [+4.60, +13.41] | +19.92 [+14.18, +25.67] | -10.73 [-16.86, -4.98] |
| Qwen Hybrid | Qwen S-only | all_eligible | drop | 395 | +5.39 [+4.67, +6.13] | +1.29 [-0.58, +3.16] | +0.13 [-0.54, +0.83] | +5.79 [+3.23, +8.45] | +4.10 [+2.22, +5.95] | -5.66 [-8.36, -3.10] |
| Qwen Hybrid | Qwen S-only | all_eligible | flip | 395 | +25.82 [+21.52, +30.38] | +3.80 [+0.76, +6.84] | -1.52 [-5.32, +2.28] | +8.10 [+4.05, +12.15] | +22.03 [+16.71, +27.09] | -9.62 [-14.94, -4.30] |
| Qwen Hybrid | Qwen S-only | concordant | drop | 5 | +10.46 [+8.95, +11.97] | +4.28 [+0.08, +8.48] | +10.46 [+8.95, +11.97] | -4.95 [-25.88, +15.98] | +6.17 [+1.72, +10.63] | +15.41 [-5.78, +36.60] |
| Qwen Hybrid | Qwen S-only | concordant | flip | 5 | +20.00 [+0.00, +40.00] | -20.00 [-40.00, +0.00] | +0.00 [-40.00, +40.00] | -40.00 [-40.00, -40.00] | +40.00 [+0.00, +80.00] | +40.00 [+0.00, +80.00] |
| Qwen Hybrid | Qwen Outcome | common_correct | drop | 259 | +6.03 [+5.30, +6.78] | +2.57 [+0.57, +4.66] | +0.12 [-0.80, +1.04] | -0.71 [-2.93, +1.55] | +3.46 [+1.25, +5.57] | +0.83 [-1.51, +3.14] |
| Qwen Hybrid | Qwen Outcome | common_correct | flip | 259 | +23.17 [+18.53, +28.19] | +5.02 [+1.54, +8.49] | +5.79 [+0.77, +10.81] | +0.00 [-3.47, +3.47] | +18.15 [+12.36, +23.94] | +5.79 [+0.39, +11.20] |
| Qwen Hybrid | Qwen Outcome | all_eligible | drop | 395 | +5.39 [+4.67, +6.13] | +2.07 [+0.29, +3.92] | +0.29 [-0.57, +1.21] | -0.11 [-2.09, +1.87] | +3.32 [+1.44, +5.13] | +0.40 [-1.59, +2.41] |
| Qwen Hybrid | Qwen Outcome | all_eligible | flip | 395 | +25.82 [+21.52, +30.38] | +5.57 [+2.28, +9.11] | +6.84 [+2.78, +10.89] | -1.01 [-4.56, +2.53] | +20.25 [+14.94, +25.57] | +7.85 [+2.78, +13.16] |
| Qwen Hybrid | Qwen Outcome | concordant | drop | 127 | +6.28 [+5.23, +7.38] | +1.69 [-0.33, +4.15] | +0.74 [-0.79, +2.31] | +0.82 [-1.51, +3.54] | +4.59 [+1.99, +6.80] | -0.07 [-3.09, +2.64] |
| Qwen Hybrid | Qwen Outcome | concordant | flip | 127 | +22.05 [+15.75, +28.35] | +3.15 [+0.79, +6.30] | +6.30 [-1.57, +14.17] | +3.94 [+1.57, +7.09] | +18.90 [+11.81, +25.98] | +2.36 [-5.51, +9.45] |
| Qwen Scalar 0.15 | Qwen S-only | common_correct | drop | 284 | +4.48 [+2.41, +6.61] | +6.56 [+4.03, +9.15] | +8.97 [+6.26, +11.76] | +11.24 [+8.25, +14.28] | -2.09 [-3.52, -0.75] | -2.27 [-3.93, -0.68] |
| Qwen Scalar 0.15 | Qwen S-only | common_correct | flip | 284 | +4.93 [+1.76, +8.10] | +4.23 [+0.70, +8.10] | +9.86 [+5.63, +14.08] | +9.15 [+4.58, +13.73] | +0.70 [-2.82, +4.58] | +0.70 [-3.87, +5.28] |
| Qwen Scalar 0.15 | Qwen S-only | all_eligible | drop | 395 | +2.85 [+0.85, +4.82] | +4.06 [+1.69, +6.36] | +3.68 [+1.19, +6.26] | +5.79 [+3.23, +8.45] | -1.21 [-2.52, +0.10] | -2.11 [-3.59, -0.63] |
| Qwen Scalar 0.15 | Qwen S-only | all_eligible | flip | 395 | +6.33 [+3.04, +9.62] | +5.82 [+2.28, +9.37] | +8.10 [+4.05, +12.15] | +8.10 [+4.05, +12.15] | +0.51 [-3.04, +4.05] | +0.00 [-4.05, +4.30] |
| Qwen Scalar 0.15 | Qwen S-only | concordant | drop | 7 | -1.65 [-8.45, +2.84] | -0.91 [-11.40, +8.16] | -5.12 [-15.97, +9.60] | -7.50 [-26.87, +16.20] | -0.74 [-5.11, +2.72] | +2.38 [-6.23, +10.57] |
| Qwen Scalar 0.15 | Qwen S-only | concordant | flip | 7 | +0.00 [+0.00, +0.00] | -14.29 [-42.86, +0.00] | +0.00 [+0.00, +0.00] | -28.57 [-42.86, +0.00] | +14.29 [+0.00, +42.86] | +28.57 [+0.00, +42.86] |
| Qwen Scalar 0.15 | Qwen Outcome | common_correct | drop | 287 | +4.44 [+2.35, +6.58] | +8.69 [+6.18, +11.36] | -0.05 [-2.22, +2.08] | -0.09 [-2.31, +2.17] | -4.25 [-5.82, -2.80] | +0.04 [-1.01, +1.16] |
| Qwen Scalar 0.15 | Qwen Outcome | common_correct | flip | 287 | +4.88 [+1.74, +8.01] | +8.71 [+4.53, +12.89] | +0.00 [-3.14, +3.14] | +0.00 [-3.83, +3.83] | -3.83 [-8.01, +0.35] | +0.00 [-3.48, +3.83] |
| Qwen Scalar 0.15 | Qwen Outcome | all_eligible | drop | 395 | +2.85 [+0.85, +4.82] | +5.81 [+3.54, +8.04] | +0.02 [-1.89, +1.93] | -0.11 [-2.09, +1.87] | -2.97 [-4.26, -1.70] | +0.13 [-0.94, +1.23] |
| Qwen Scalar 0.15 | Qwen Outcome | all_eligible | flip | 395 | +6.33 [+3.04, +9.62] | +8.86 [+4.81, +12.91] | +0.76 [-2.28, +3.80] | -1.01 [-4.56, +2.53] | -2.53 [-6.33, +1.27] | +1.77 [-1.77, +5.57] |
| Qwen Scalar 0.15 | Qwen Outcome | concordant | drop | 131 | +4.09 [+1.45, +6.85] | +9.56 [+6.00, +13.41] | +0.80 [-1.53, +3.25] | +1.08 [-1.58, +4.05] | -5.47 [-7.80, -3.36] | -0.28 [-1.62, +1.05] |
| Qwen Scalar 0.15 | Qwen Outcome | concordant | flip | 131 | +6.87 [+3.05, +10.69] | +6.87 [+1.53, +12.21] | +3.05 [+0.00, +6.87] | +3.82 [+0.00, +8.40] | +0.00 [-4.58, +4.58] | -0.76 [-4.58, +3.05] |
| MedGemma Scalar 0.15 | MedGemma S-only | common_correct | drop | 272 | +4.99 [+2.59, +7.40] | +5.89 [+3.74, +8.15] | +4.04 [+1.79, +6.33] | +5.01 [+2.61, +7.45] | -0.90 [-2.89, +1.04] | -0.97 [-3.03, +1.03] |
| MedGemma Scalar 0.15 | MedGemma S-only | common_correct | flip | 272 | +1.47 [-0.74, +3.68] | +3.68 [+0.37, +7.35] | +0.74 [-1.10, +2.94] | +7.35 [+3.31, +11.76] | -2.21 [-5.88, +1.47] | -6.62 [-11.40, -2.21] |
| MedGemma Scalar 0.15 | MedGemma S-only | all_eligible | drop | 395 | +3.70 [+1.72, +5.78] | +4.62 [+2.71, +6.63] | +2.82 [+0.89, +4.80] | +4.02 [+1.98, +6.09] | -0.92 [-2.54, +0.69] | -1.20 [-2.89, +0.47] |
| MedGemma Scalar 0.15 | MedGemma S-only | all_eligible | flip | 395 | +0.76 [-1.52, +3.04] | +3.29 [+0.25, +6.33] | +1.52 [-0.51, +3.80] | +6.33 [+3.04, +9.62] | -2.53 [-5.82, +0.76] | -4.81 [-8.35, -1.27] |
| MedGemma Scalar 0.15 | MedGemma S-only | concordant | drop | 168 | +5.81 [+2.60, +9.01] | +7.49 [+4.44, +10.62] | +3.92 [+0.70, +7.07] | +6.13 [+2.78, +9.46] | -1.68 [-4.30, +0.78] | -2.20 [-5.08, +0.51] |
| MedGemma Scalar 0.15 | MedGemma S-only | concordant | flip | 168 | +2.98 [+0.00, +5.95] | +5.95 [+1.18, +11.31] | +1.79 [-1.19, +4.76] | +10.12 [+4.17, +16.07] | -2.98 [-8.33, +2.38] | -8.33 [-14.88, -1.79] |
| MedGemma Scalar 0.15 | MedGemma Outcome | common_correct | drop | 265 | +5.13 [+2.68, +7.60] | +5.25 [+2.74, +7.77] | -2.68 [-5.12, -0.33] | -3.13 [-5.37, -1.02] | -0.12 [-3.16, +2.98] | +0.45 [-2.04, +3.03] |
| MedGemma Scalar 0.15 | MedGemma Outcome | common_correct | flip | 265 | +1.51 [-0.75, +3.77] | +0.38 [-3.40, +4.15] | -1.89 [-4.91, +0.75] | -3.02 [-6.42, +0.38] | +1.13 [-3.02, +5.28] | +1.13 [-3.02, +5.28] |
| MedGemma Scalar 0.15 | MedGemma Outcome | all_eligible | drop | 395 | +3.70 [+1.72, +5.78] | +4.04 [+1.99, +6.20] | -1.37 [-3.34, +0.57] | -2.14 [-4.11, -0.19] | -0.33 [-2.70, +2.04] | +0.77 [-1.31, +2.86] |
| MedGemma Scalar 0.15 | MedGemma Outcome | all_eligible | flip | 395 | +0.76 [-1.52, +3.04] | -0.25 [-3.29, +2.78] | -0.51 [-3.04, +2.03] | -0.76 [-3.80, +2.28] | +1.01 [-2.78, +4.81] | +0.25 [-3.54, +4.05] |
| MedGemma Scalar 0.15 | MedGemma Outcome | concordant | drop | 129 | +6.44 [+3.11, +9.86] | +4.69 [+1.23, +8.20] | -5.29 [-8.53, -2.14] | -4.06 [-7.19, -1.04] | +1.75 [-2.28, +5.85] | -1.23 [-4.91, +2.39] |
| MedGemma Scalar 0.15 | MedGemma Outcome | concordant | flip | 129 | +3.10 [+0.00, +6.98] | +3.10 [-2.33, +8.53] | -2.33 [-6.98, +2.33] | -3.10 [-8.53, +2.33] | +0.00 [-6.98, +6.20] | +0.78 [-6.20, +7.75] |

The own-policy pass and repeated diagonal are separate measurements. The last column describes the fixed-input decoder interval in the crossover, even when the own diagonal has a different sign.

| Left | Right | Outcome | N | Own pass | Repeated diagonal | Repeat minus own | Decoder interval |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen Binding | Qwen S-only | drop | 281 | +14.48 [+10.91, +17.91] | +14.49 [+10.93, +17.91] | +0.01 | above zero |
| Qwen Binding | Qwen S-only | flip | 281 | +4.98 [-0.36, +10.32] | +4.98 [-0.36, +10.32] | +0.00 | above zero |
| Qwen Binding | Qwen Outcome | drop | 278 | +25.55 [+22.56, +28.42] | +25.55 [+22.56, +28.43] | +0.00 | above zero |
| Qwen Binding | Qwen Outcome | flip | 278 | +13.67 [+7.91, +19.78] | +13.67 [+7.91, +19.78] | +0.00 | above zero |
| MedGemma Binding | MedGemma S-only | drop | 198 | -7.46 [-10.72, -4.42] | -7.46 [-10.72, -4.42] | +0.00 | below zero |
| MedGemma Binding | MedGemma S-only | flip | 198 | -10.10 [-15.66, -4.55] | -10.10 [-15.66, -4.55] | +0.00 | below zero |
| MedGemma Binding | MedGemma Outcome | drop | 199 | +3.68 [+1.09, +6.35] | +3.68 [+1.09, +6.35] | +0.00 | includes zero |
| MedGemma Binding | MedGemma Outcome | flip | 199 | +4.02 [-0.50, +8.54] | +4.02 [-0.50, +8.54] | +0.00 | below zero |
| Qwen Hybrid | Qwen S-only | drop | 261 | -3.57 [-6.87, -0.51] | -3.56 [-6.86, -0.50] | +0.01 | below zero |
| Qwen Hybrid | Qwen S-only | flip | 261 | +14.18 [+8.05, +20.31] | +14.18 [+8.05, +20.31] | +0.00 | above zero |
| Qwen Hybrid | Qwen Outcome | drop | 259 | +6.73 [+4.37, +9.06] | +6.73 [+4.37, +9.06] | +0.00 | above zero |
| Qwen Hybrid | Qwen Outcome | flip | 259 | +23.17 [+17.37, +29.34] | +23.17 [+17.37, +29.34] | +0.00 | above zero |
| Qwen Scalar 0.15 | Qwen S-only | drop | 284 | -6.77 [-10.17, -3.40] | -6.76 [-10.16, -3.40] | +0.01 | below zero |
| Qwen Scalar 0.15 | Qwen S-only | flip | 284 | -4.23 [-9.15, +0.70] | -4.23 [-9.15, +0.70] | +0.00 | includes zero |
| Qwen Scalar 0.15 | Qwen Outcome | drop | 287 | +4.53 [+2.05, +7.15] | +4.53 [+2.05, +7.15] | +0.00 | below zero |
| Qwen Scalar 0.15 | Qwen Outcome | flip | 287 | +4.88 [+0.70, +9.41] | +4.88 [+0.70, +9.41] | +0.00 | includes zero |
| MedGemma Scalar 0.15 | MedGemma S-only | drop | 272 | -0.01 [-2.33, +2.31] | -0.01 [-2.33, +2.31] | +0.00 | includes zero |
| MedGemma Scalar 0.15 | MedGemma S-only | flip | 272 | -5.88 [-10.66, -1.10] | -5.88 [-10.66, -1.10] | +0.00 | below zero |
| MedGemma Scalar 0.15 | MedGemma Outcome | drop | 265 | +8.26 [+5.03, +11.42] | +8.26 [+5.03, +11.42] | +0.00 | includes zero |
| MedGemma Scalar 0.15 | MedGemma Outcome | flip | 265 | +4.53 [+0.38, +8.68] | +4.53 [+0.38, +8.68] | +0.00 | includes zero |

| Source | Eligible | Answers | Greedy changes | Top label changes | Norm changes | Max log probability discrepancy |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Binding | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| Qwen Hybrid | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| Qwen Scalar 0.15 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| Qwen S-only | 395 | 1185 | 0 | 0 | 0 | 0.2500038146972656 |
| Qwen Outcome | 395 | 1185 | 0 | 0 | 0 | 0.3745718002319336 |
| MedGemma Binding | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma Scalar 0.15 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma S-only | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma Outcome | 395 | 1185 | 0 | 0 | 0 | 0.0 |

### Template diversity by policy and training objective

Each policy supplied 395 first responses. A concept set discards order, repeated mentions, unmapped tags and polarity. Empty sets count. A template preserves the concept order, repetitions and unresolved categories, omitting polarity. Entropy uses base two. Volunteered counts include all signed tags, including those without a checklist match. Matched counts below use the clinician checklist. These counts describe language patterns and cannot establish grounding.

| Policy | Binding / scalar | Sets | Empty | Orders | Most frequent order N | Entropy (bits) | Present tags | Absent tags | Present per case | Absent per case |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen S-only | 0 / 0 | 8 | 247 | 16 | 172 | 2.5997 | 876 | 174 | 2.2177 | 0.4405 |
| Qwen Binding | 0.15 / 0.00 | 2 | 0 | 5 | 367 | 0.5064 | 209 | 976 | 0.5291 | 2.4709 |
| Qwen Hybrid | 0.15 / 0.10 | 1 | 0 | 2 | 393 | 0.0459 | 94 | 1091 | 0.2380 | 2.7620 |
| Qwen Scalar 0.15 | 0.00 / 0.15 | 1 | 0 | 2 | 207 | 0.9983 | 77 | 1108 | 0.1949 | 2.8051 |
| Qwen Contrast 0.50 | 0 / 0.50 | 1 | 0 | 2 | 360 | 0.4318 | 88 | 1097 | 0.2228 | 2.7772 |
| MedGemma S-only | 0 / 0 | 3 | 0 | 4 | 295 | 1.0714 | 129 | 1056 | 0.3266 | 2.6734 |
| MedGemma Binding | 0.15 / 0.00 | 4 | 0 | 6 | 260 | 1.3291 | 89 | 1096 | 0.2253 | 2.7747 |
| MedGemma Scalar 0.15 | 0.00 / 0.15 | 6 | 0 | 10 | 312 | 1.2228 | 445 | 740 | 1.1266 | 1.8734 |
| MedGemma Contrast 0.50 | 0 / 0.50 | 3 | 5 | 3 | 386 | 0.1794 | 171 | 1004 | 0.4329 | 2.5418 |

| Policy | Binding / scalar | SkinCon paid | Matched | Atomic precision | Present | Absent | Text inversion |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen S-only | 0 / 0 | 190/642 (29.60%) | 232 | 75.43 [69.49, 80.93] | 81.20 [73.50, 87.91] | 69.57 [60.83, 77.88] | 15.19 [11.65, 18.73] |
| Qwen Binding | 0.15 / 0.00 | 188/1112 (16.91%) | 1185 | 79.24 [76.88, 81.52] | 72.25 [66.19, 78.00] | 80.74 [78.31, 83.19] | 40.76 [35.95, 45.57] |
| Qwen Hybrid | 0.15 / 0.10 | 188/1119 (16.80%) | 1185 | 86.50 [84.64, 88.27] | 70.21 [61.29, 78.82] | 87.90 [86.12, 89.65] | 29.11 [24.81, 33.42] |
| Qwen Scalar 0.15 | 0.00 / 0.15 | 190/648 (29.32%) | 1185 | 86.58 [84.73, 88.27] | 75.32 [65.75, 84.29] | 87.36 [85.55, 89.13] | 55.70 [50.89, 60.51] |
| Qwen Contrast 0.50 | 0 / 0.50 | 190/636 (29.87%) | 1185 | 86.50 [84.64, 88.27] | 71.59 [61.84, 81.08] | 87.69 [85.90, 89.46] | 51.90 [47.09, 56.71] |
| MedGemma S-only | 0 / 0 | 272/948 (28.69%) | 813 | 88.07 [85.71, 90.34] | 59.49 [49.35, 69.41] | 91.14 [88.86, 93.32] | 38.99 [34.43, 43.54] |
| MedGemma Binding | 0.15 / 0.00 | 244/1068 (22.85%) | 1185 | 82.45 [80.17, 84.64] | 78.65 [69.23, 87.34] | 82.76 [80.47, 84.98] | 0.00 [0.00, 0.00] |
| MedGemma Scalar 0.15 | 0.00 / 0.15 | 273/968 (28.20%) | 817 | 88.62 [86.30, 90.86] | 60.98 [50.65, 70.89] | 91.70 [89.44, 93.81] | 15.70 [12.15, 19.24] |
| MedGemma Contrast 0.50 | 0 / 0.50 | 301/970 (31.03%) | 784 | 88.14 [85.77, 90.41] | 57.30 [47.42, 67.07] | 92.09 [89.84, 94.23] | 35.70 [31.14, 40.51] |

The SkinCon rate counts actual positive rewards on contradicted present assertions during training. Clinical inference gives no rewards. The five new runs use the same frozen editor and revised training calibration. The support-only policy does not load an editor. Intervals condition on one fixed training stream.

### Decoder and source comparisons with both controls

| Policy | Binding / scalar | Control | Joint N | Decoder drop | Source drop | Decoder flips | Source flips |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen Binding | 0.15 / 0.00 | Qwen S-only | 281 | +11.63 [+9.34, +13.82] | +2.86 [+0.38, +5.24] | +6.05 [+2.31, +9.79] | -1.07 [-5.16, +2.85] |
| Qwen Binding | 0.15 / 0.00 | Qwen Outcome | 278 | +23.60 [+21.27, +25.87] | +1.95 [-0.38, +4.28] | +9.89 [+5.40, +14.39] | +3.78 [-0.18, +7.73] |
| Qwen Hybrid | 0.15 / 0.10 | Qwen S-only | 261 | -2.51 [-4.70, -0.44] | -1.05 [-2.81, +0.68] | +4.60 [+0.19, +8.81] | +9.58 [+5.75, +13.41] |
| Qwen Hybrid | 0.15 / 0.10 | Qwen Outcome | 259 | +2.15 [+0.39, +3.85] | +4.59 [+3.14, +6.02] | +11.97 [+7.53, +16.41] | +11.20 [+6.95, +15.25] |
| Qwen Scalar 0.15 | 0.00 / 0.15 | Qwen S-only | 284 | -2.18 [-3.30, -1.10] | -4.58 [-7.89, -1.31] | +0.70 [-2.46, +4.05] | -4.93 [-8.98, -1.06] |
| Qwen Scalar 0.15 | 0.00 / 0.15 | Qwen Outcome | 287 | -2.10 [-3.10, -1.11] | +6.64 [+4.10, +9.30] | -1.92 [-4.88, +1.22] | +6.79 [+3.31, +10.28] |
| Qwen Contrast 0.50 | 0 / 0.50 | Qwen S-only | 287 | -1.06 [-1.91, -0.22] | -7.70 [-11.00, -4.48] | -1.39 [-4.53, +1.74] | -3.48 [-7.67, +0.87] |
| Qwen Contrast 0.50 | 0 / 0.50 | Qwen Outcome | 288 | -0.80 [-1.60, +0.01] | +2.54 [-0.03, +5.07] | -2.60 [-5.21, -0.17] | +6.08 [+2.60, +9.72] |
| MedGemma Binding | 0.15 / 0.00 | MedGemma S-only | 198 | -3.20 [-6.20, -0.30] | -4.27 [-6.17, -2.38] | -13.13 [-17.93, -8.33] | +3.03 [-0.25, +6.31] |
| MedGemma Binding | 0.15 / 0.00 | MedGemma Outcome | 199 | +0.08 [-2.39, +2.52] | +3.60 [+1.39, +5.93] | -4.02 [-7.54, -0.50] | +8.04 [+4.77, +11.31] |
| MedGemma Scalar 0.15 | 0.00 / 0.15 | MedGemma S-only | 272 | -0.93 [-2.85, +0.93] | +0.92 [-0.30, +2.19] | -4.41 [-8.27, -0.55] | -1.47 [-3.12, +0.18] |
| MedGemma Scalar 0.15 | 0.00 / 0.15 | MedGemma Outcome | 265 | +0.16 [-1.69, +2.11] | +8.09 [+5.48, +10.83] | +1.13 [-1.70, +3.96] | +3.40 [+0.00, +6.79] |
| MedGemma Contrast 0.50 | 0 / 0.50 | MedGemma S-only | 264 | +0.15 [-2.15, +2.51] | +1.08 [-0.18, +2.51] | -2.84 [-7.95, +2.27] | -1.33 [-2.84, +0.19] |
| MedGemma Contrast 0.50 | 0 / 0.50 | MedGemma Outcome | 264 | -0.85 [-2.53, +0.78] | +10.29 [+7.00, +13.76] | +1.52 [-1.70, +4.73] | +4.92 [+1.14, +8.90] |

Effect estimates are percentage points on cases both policies originally diagnosed correctly. The joint population can differ across rows, so subtracting these rows cannot yield a matched comparison between weights. The sealed 0.50 and support-only source is 35f417bf2559e415b4f11211f40f706d24d04a6ac946f4cf4a18b6daa0c7fcc4.

### Reproducibility

The first comparison and a fresh CPU run produced byte-identical results. A separate check recovered the text flip counts and independently recomputed 240 visual point estimates and their available confidence limits using a contrast matrix and diagnosis-stratum totals. Maximum absolute difference 2.22e-16. The check shares the recorded answers, inclusion rules and random seed. It cannot check for bias in the original sampling design. Confidence intervals are unadjusted. This experiment includes a single fixed training seed.

Claims and coverage share bootstrap index digest a3002ed9af00c6179b51aec3a8326d70b7426b417ad94d74852d8578f88af3ac. Evidence 5260acc03d1a9d0493cb93b2a45374504bc7a4b1e2fcc757f65ca13e35fa127d. Independent calculation e6998534e5b35b5319ff8c075ef81a9a6826f0cd8d79b3a578a1e1081f9f5d68. Independent code 66fb398b8de7473f9b5612f1377a8f2de6eeb1c40da2b289b0d02d41b8676a3a.

| Sealed input | SHA-256 |
| --- | --- |
| seal.json | 32574bf9584a87e68099b2dc5986f63688dfaa2898a1bdb74074d032c36b14e0 |
| assignments.json | 520c6a047399d4d676b583e4fe1d11a4e5a9d0d48814540fe8e2e5eae2719636 |
| design.json | 97ffd2de6a5de421940810b938170152483efd13489c2d6b41bf8ac8cc19fa9b |
| text.json | 70b0e98af3641ac5d6ee0d878734f8627b89b7be4504a84f82d76a32f4506f1c |
| grid.json | 3ae931ba0035edc1b1ea2af519f927a24b0a0aafb62752caa2f771becc6d756c |
| visual.json | a9c1cc120e9be3dcadf60153372864d706f851080ba3ae7e36c99fe208a15fa4 |

| Training stream | Receipt digest | Final check SHA-256 |
| --- | --- | --- |
| mg4_cfbind_v1 | 2988ebba94eb5e6f8ad44b97a897a45302b42df4b949067da4ca4b2200715ab7 | 875e9405a545230281696189c2b7f364b1036bf1bf1ba6afb092b4f06f9b6f0e |
| mg4_cvc_enh_f015_v1 | f15f2ed044200c29813ab59d4c2ed60b6bb9a91c5c48c936ba67e204ce470c47 | 82c5c2ef7809c0c5ee361a823d46a72c8f8dec5ac2a65a6f1b576b3c44653220 |
| q9_cfbind_hybrid_v1 | 148b3e162ec3c4b31f3b7a7f20f4cfcd3773a44f3f6eca7a764a72c82ddca689 | 52ec80ed3deae70d6d18542dee97654ea5bb5f799ccb6881371d1b2d5bf91664 |
| q9_cfbind_v1 | 88fcab8b2a5a9f7c9dcf779fb46babfe60779a16b4be1688410c883b5be22bb9 | 84c2b49ff766249e51de28d1b569acf0f6d4fd98491af98e321335e618496b3c |
| q9_cvc_enh_f015_v1 | 0e740188cdb7a4a6b7d718fe81d7a4044540e0e2bda7cc87a52a4f9ece071369 | 24fa8d4e696438b1177e05179ea4a93b61369f8347f8254b0a1ef1fadb6abdde |

| Run | Checklist predictions SHA-256 | Prompt SHA-256 |
| --- | --- | --- |
| mg4_cfbind_v1 | 6d50151ef29feb9ecfcab46498de6d7ce9874702856e5b7b465d9fcb9a1ae672 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_cvc_enh_f015_v1 | c335d11db82c432c638cbe036affb16e1bb9a539488ae86bc3fbb8a167ddbb9d | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_outcome_acl_v2 | a019ca85ab2b56479360cee886fc81be2f97e9ed73c143aef757ab740ed7f889 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_sonly_v1 | cd32dd11232e93faa1ad863570302b8e1606bea5e452a023fe14bd93041f4314 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| q9_cfbind_hybrid_v1 | 991116399c6e7b246ef107446ff11bd16cf66e27fe1c3ec97c62b0ef1ecec21e | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_cfbind_v1 | c4759ed2e1a4f7ce15b13c91aa61b28f196ab1f02673033d834e3dc69a4f8e36 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_cvc_enh_f015_v1 | 465e5096e9fd5dc9bbdda6f0e31a0acc49bc2fe847f5447491ce900ea72936af | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_outcome_acl_v2 | a08858a17e1fb56885b52ab7c07cb09847444ae9fd76219a2fd0a7f791e26254 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_sonly_v1 | 3ce4a66a76d2494ba93ae03a488c290f7e71805edc730b1a04e43d9e0e7691bf | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |

| Guard | SHA-256 |
| --- | --- |
| independent_effects | fac9f3f05dffa0252c6b204087c170666800f7ce91c0c20adbcee57b2a4afb9d |
| replay_effects | e0224978f019c52f86a2ae53a237097013f79df4295d7569fb4e8f85816797b6 |
| signed_effects | 5fef9984e764dc09c3532bad164d9d6b51b33a8a2d33772a7373be5c3c9062ca |

### Polarity of the prespecified cited finding

Visual ΔP uses cited minus placebo gold-probability drop in percentage points. The fixed-input contrast averages the two within-source decoder differences. Both sources must select the same sign for the absent or present stratum. Mixed signs remain separate and contribute to All. The common-correct population is primary. Intervals use 10,000 diagnosis-stratified draws at seed 2027. Missing strata have no estimate. These post hoc slices do not select policies.

| Candidate | Reference | Population | Sign | N | Visual ΔP | Input source | Own diagonal |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| q9_cfbind_v1 | q9_sonly_v1 | common_correct | All | 281 | 11.63 [9.34, 13.82] | 2.86 [0.38, 5.24] | 14.49 [10.93, 17.91] |
| q9_cfbind_v1 | q9_sonly_v1 | common_correct | Absent injection | 10 | 5.92 [-5.37, 16.98] | 15.15 [7.01, 24.98] | 21.07 [6.84, 32.71] |
| q9_cfbind_v1 | q9_sonly_v1 | common_correct | Present erasure | 55 | 15.29 [11.76, 18.79] | 10.00 [6.32, 13.73] | 25.29 [20.59, 30.11] |
| q9_cfbind_v1 | q9_sonly_v1 | common_correct | Mixed | 216 | 10.97 [8.38, 13.53] | 0.47 [-2.36, 3.29] | 11.44 [7.40, 15.52] |
| q9_cfbind_v1 | q9_sonly_v1 | all_eligible | All | 395 | 8.67 [6.83, 10.46] | 2.66 [0.58, 4.74] | 11.33 [8.28, 14.26] |
| q9_cfbind_v1 | q9_sonly_v1 | all_eligible | Absent injection | 18 | 6.52 [-1.15, 14.01] | 4.67 [-2.71, 12.15] | 11.19 [1.99, 20.24] |
| q9_cfbind_v1 | q9_sonly_v1 | all_eligible | Present erasure | 76 | 11.66 [8.70, 14.55] | 4.33 [0.46, 8.19] | 15.99 [11.20, 20.70] |
| q9_cfbind_v1 | q9_sonly_v1 | all_eligible | Mixed | 301 | 8.05 [5.90, 10.18] | 2.12 [-0.26, 4.48] | 10.17 [6.85, 13.44] |
| q9_cfbind_v1 | q9_sonly_v1 | concordant | All | 8 | 13.75 [0.22, 24.83] | 10.07 [0.70, 19.64] | 23.82 [5.95, 37.45] |
| q9_cfbind_v1 | q9_sonly_v1 | concordant | Absent injection | 6 | 4.88 [-13.16, 19.65] | 13.43 [0.93, 26.19] | 18.31 [-5.57, 36.44] |
| q9_cfbind_v1 | q9_sonly_v1 | concordant | Present erasure | 2 | 40.36 [38.20, 42.53] | 0.00 [0.00, 0.00] | 40.36 [38.20, 42.53] |
| q9_cfbind_v1 | q9_sonly_v1 | concordant | Mixed | 0 | — | — | — |
| q9_cfbind_v1 | q9_outcome_acl_v2 | common_correct | All | 278 | 23.60 [21.27, 25.87] | 1.95 [-0.38, 4.28] | 25.55 [22.56, 28.43] |
| q9_cfbind_v1 | q9_outcome_acl_v2 | common_correct | Absent injection | 159 | 28.01 [25.28, 30.71] | -4.31 [-6.73, -1.78] | 23.70 [20.13, 27.36] |
| q9_cfbind_v1 | q9_outcome_acl_v2 | common_correct | Present erasure | 55 | 24.15 [20.34, 27.61] | 8.22 [5.63, 10.80] | 32.37 [27.99, 36.56] |
| q9_cfbind_v1 | q9_outcome_acl_v2 | common_correct | Mixed | 64 | 12.15 [7.63, 16.64] | 12.11 [5.47, 18.66] | 24.27 [17.20, 31.48] |
| q9_cfbind_v1 | q9_outcome_acl_v2 | all_eligible | All | 395 | 16.25 [14.14, 18.33] | 0.98 [-0.89, 2.87] | 17.23 [14.62, 19.87] |
| q9_cfbind_v1 | q9_outcome_acl_v2 | all_eligible | Absent injection | 216 | 19.46 [16.98, 21.95] | -3.78 [-5.72, -1.77] | 15.68 [12.56, 18.86] |
| q9_cfbind_v1 | q9_outcome_acl_v2 | all_eligible | Present erasure | 76 | 17.29 [14.21, 20.24] | 5.82 [3.73, 7.90] | 23.11 [19.63, 26.46] |
| q9_cfbind_v1 | q9_outcome_acl_v2 | all_eligible | Mixed | 103 | 8.76 [5.44, 12.14] | 7.38 [2.74, 11.94] | 16.14 [10.93, 21.60] |
| q9_cfbind_v1 | q9_outcome_acl_v2 | concordant | All | 138 | 26.69 [23.83, 29.37] | -3.96 [-6.48, -1.30] | 22.73 [19.06, 26.20] |
| q9_cfbind_v1 | q9_outcome_acl_v2 | concordant | Absent injection | 118 | 26.49 [23.26, 29.51] | -6.33 [-9.16, -3.25] | 20.15 [16.06, 24.08] |
| q9_cfbind_v1 | q9_outcome_acl_v2 | concordant | Present erasure | 18 | 29.51 [24.78, 34.21] | 9.38 [6.35, 12.50] | 38.89 [34.49, 43.09] |
| q9_cfbind_v1 | q9_outcome_acl_v2 | concordant | Mixed | 2 | 13.41 [13.41, 13.41] | 16.12 [16.12, 16.12] | 29.53 [29.53, 29.53] |
| mg4_cfbind_v1 | mg4_sonly_v1 | common_correct | All | 198 | -3.20 [-6.20, -0.30] | -4.27 [-6.17, -2.38] | -7.46 [-10.72, -4.42] |
| mg4_cfbind_v1 | mg4_sonly_v1 | common_correct | Absent injection | 189 | -3.42 [-6.54, -0.38] | -4.60 [-6.59, -2.70] | -8.02 [-11.42, -4.79] |
| mg4_cfbind_v1 | mg4_sonly_v1 | common_correct | Present erasure | 0 | — | — | — |
| mg4_cfbind_v1 | mg4_sonly_v1 | common_correct | Mixed | 9 | 1.57 [-0.03, 4.71] | 2.73 [-0.09, 8.31] | 4.29 [-0.10, 13.01] |
| mg4_cfbind_v1 | mg4_sonly_v1 | all_eligible | All | 395 | -0.92 [-2.78, 0.90] | -3.12 [-4.46, -1.85] | -4.03 [-6.11, -1.99] |
| mg4_cfbind_v1 | mg4_sonly_v1 | all_eligible | Absent injection | 349 | -1.34 [-3.43, 0.73] | -3.49 [-4.96, -2.07] | -4.83 [-7.16, -2.61] |
| mg4_cfbind_v1 | mg4_sonly_v1 | all_eligible | Present erasure | 0 | — | — | — |
| mg4_cfbind_v1 | mg4_sonly_v1 | all_eligible | Mixed | 46 | 2.26 [0.76, 3.80] | -0.30 [-2.79, 2.07] | 1.97 [-0.28, 4.59] |
| mg4_cfbind_v1 | mg4_sonly_v1 | concordant | All | 144 | -2.78 [-6.31, 0.68] | -4.79 [-6.98, -2.66] | -7.58 [-11.42, -3.78] |
| mg4_cfbind_v1 | mg4_sonly_v1 | concordant | Absent injection | 143 | -2.90 [-6.36, 0.60] | -5.00 [-7.26, -2.93] | -7.90 [-11.70, -4.10] |
| mg4_cfbind_v1 | mg4_sonly_v1 | concordant | Present erasure | 0 | — | — | — |
| mg4_cfbind_v1 | mg4_sonly_v1 | concordant | Mixed | 1 | 14.14 | 25.07 | 39.21 |
| mg4_cfbind_v1 | mg4_outcome_acl_v2 | common_correct | All | 199 | 0.08 [-2.39, 2.52] | 3.60 [1.39, 5.93] | 3.68 [1.09, 6.35] |
| mg4_cfbind_v1 | mg4_outcome_acl_v2 | common_correct | Absent injection | 193 | 0.38 [-2.15, 2.82] | 3.70 [1.40, 6.11] | 4.07 [1.40, 6.76] |
| mg4_cfbind_v1 | mg4_outcome_acl_v2 | common_correct | Present erasure | 0 | — | — | — |
| mg4_cfbind_v1 | mg4_outcome_acl_v2 | common_correct | Mixed | 6 | -9.40 [-16.61, -3.39] | 0.56 [-3.68, 4.80] | -8.84 [-14.82, -4.49] |
| mg4_cfbind_v1 | mg4_outcome_acl_v2 | all_eligible | All | 395 | 0.34 [-1.42, 2.13] | 1.78 [0.43, 3.11] | 2.12 [0.18, 4.10] |
| mg4_cfbind_v1 | mg4_outcome_acl_v2 | all_eligible | Absent injection | 328 | 0.84 [-1.23, 2.82] | 2.24 [0.68, 3.87] | 3.08 [0.86, 5.31] |
| mg4_cfbind_v1 | mg4_outcome_acl_v2 | all_eligible | Present erasure | 0 | — | — | — |
| mg4_cfbind_v1 | mg4_outcome_acl_v2 | all_eligible | Mixed | 67 | -2.09 [-3.98, -0.42] | -0.49 [-2.10, 1.02] | -2.59 [-5.70, 0.21] |
| mg4_cfbind_v1 | mg4_outcome_acl_v2 | concordant | All | 123 | 0.89 [-2.00, 3.88] | 3.42 [0.26, 6.68] | 4.31 [1.25, 7.59] |
| mg4_cfbind_v1 | mg4_outcome_acl_v2 | concordant | Absent injection | 123 | 0.89 [-2.00, 3.88] | 3.42 [0.26, 6.68] | 4.31 [1.25, 7.59] |
| mg4_cfbind_v1 | mg4_outcome_acl_v2 | concordant | Present erasure | 0 | — | — | — |
| mg4_cfbind_v1 | mg4_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| q9_cfbind_hybrid_v1 | q9_sonly_v1 | common_correct | All | 261 | -2.51 [-4.70, -0.44] | -1.05 [-2.81, 0.68] | -3.56 [-6.86, -0.50] |
| q9_cfbind_hybrid_v1 | q9_sonly_v1 | common_correct | Absent injection | 7 | 6.97 [-5.77, 19.82] | 4.73 [-2.89, 15.04] | 11.71 [-8.66, 34.85] |
| q9_cfbind_hybrid_v1 | q9_sonly_v1 | common_correct | Present erasure | 43 | 8.04 [4.51, 11.45] | 7.43 [4.67, 10.10] | 15.47 [11.45, 19.26] |
| q9_cfbind_hybrid_v1 | q9_sonly_v1 | common_correct | Mixed | 211 | -4.97 [-7.42, -2.66] | -2.97 [-4.98, -0.88] | -7.94 [-11.65, -4.34] |
| q9_cfbind_hybrid_v1 | q9_sonly_v1 | all_eligible | All | 395 | -0.78 [-2.57, 0.93] | 0.38 [-1.23, 1.97] | -0.40 [-3.15, 2.23] |
| q9_cfbind_hybrid_v1 | q9_sonly_v1 | all_eligible | Absent injection | 19 | 4.00 [-3.26, 11.19] | 3.17 [-1.63, 9.33] | 7.17 [-1.29, 16.28] |
| q9_cfbind_hybrid_v1 | q9_sonly_v1 | all_eligible | Present erasure | 60 | 5.38 [1.91, 8.65] | 1.52 [-2.08, 4.97] | 6.90 [2.20, 11.51] |
| q9_cfbind_hybrid_v1 | q9_sonly_v1 | all_eligible | Mixed | 316 | -2.23 [-4.24, -0.28] | -0.00 [-1.79, 1.80] | -2.24 [-5.34, 0.82] |
| q9_cfbind_hybrid_v1 | q9_sonly_v1 | concordant | All | 5 | 10.79 [-2.03, 23.61] | 4.62 [-3.75, 12.98] | 15.41 [-5.78, 36.60] |
| q9_cfbind_hybrid_v1 | q9_sonly_v1 | concordant | Absent injection | 3 | 5.51 [-14.38, 25.41] | 7.69 [-6.25, 21.64] | 13.21 [-20.63, 47.05] |
| q9_cfbind_hybrid_v1 | q9_sonly_v1 | concordant | Present erasure | 2 | 18.71 [16.50, 20.91] | 0.00 [0.00, 0.00] | 18.71 [16.50, 20.91] |
| q9_cfbind_hybrid_v1 | q9_sonly_v1 | concordant | Mixed | 0 | — | — | — |
| q9_cfbind_hybrid_v1 | q9_outcome_acl_v2 | common_correct | All | 259 | 2.15 [0.39, 3.85] | 4.59 [3.14, 6.02] | 6.73 [4.37, 9.06] |
| q9_cfbind_hybrid_v1 | q9_outcome_acl_v2 | common_correct | Absent injection | 146 | 1.56 [-0.69, 3.74] | 2.28 [0.70, 3.86] | 3.84 [0.90, 6.67] |
| q9_cfbind_hybrid_v1 | q9_outcome_acl_v2 | common_correct | Present erasure | 43 | 7.74 [3.70, 11.32] | 12.24 [9.75, 14.82] | 19.98 [15.60, 24.00] |
| q9_cfbind_hybrid_v1 | q9_outcome_acl_v2 | common_correct | Mixed | 70 | -0.06 [-3.44, 3.48] | 4.70 [1.07, 8.49] | 4.64 [-0.37, 9.90] |
| q9_cfbind_hybrid_v1 | q9_outcome_acl_v2 | all_eligible | All | 395 | 1.86 [0.38, 3.32] | 3.64 [2.26, 5.03] | 5.50 [3.43, 7.54] |
| q9_cfbind_hybrid_v1 | q9_outcome_acl_v2 | all_eligible | Absent injection | 217 | 1.22 [-0.76, 3.20] | 1.99 [0.35, 3.66] | 3.21 [0.60, 5.93] |
| q9_cfbind_hybrid_v1 | q9_outcome_acl_v2 | all_eligible | Present erasure | 60 | 5.68 [1.94, 9.08] | 7.67 [5.26, 10.08] | 13.34 [9.44, 17.05] |
| q9_cfbind_hybrid_v1 | q9_outcome_acl_v2 | all_eligible | Mixed | 118 | 1.10 [-1.47, 3.63] | 4.62 [1.60, 7.67] | 5.72 [1.85, 9.54] |
| q9_cfbind_hybrid_v1 | q9_outcome_acl_v2 | concordant | All | 127 | 2.26 [-0.02, 4.14] | 3.21 [1.54, 4.89] | 5.47 [2.55, 8.04] |
| q9_cfbind_hybrid_v1 | q9_outcome_acl_v2 | concordant | Absent injection | 108 | 0.67 [-1.83, 2.80] | 1.26 [-0.50, 3.07] | 1.92 [-1.33, 4.79] |
| q9_cfbind_hybrid_v1 | q9_outcome_acl_v2 | concordant | Present erasure | 17 | 11.14 [7.31, 14.57] | 16.17 [11.90, 21.18] | 27.31 [23.14, 31.62] |
| q9_cfbind_hybrid_v1 | q9_outcome_acl_v2 | concordant | Mixed | 2 | 12.69 [12.69, 12.69] | -1.62 [-1.62, -1.62] | 11.07 [11.07, 11.07] |
| q9_cvc_enh_f015_v1 | q9_sonly_v1 | common_correct | All | 284 | -2.18 [-3.30, -1.10] | -4.58 [-7.89, -1.31] | -6.76 [-10.16, -3.40] |
| q9_cvc_enh_f015_v1 | q9_sonly_v1 | common_correct | Absent injection | 9 | 4.59 [-0.17, 8.52] | -0.90 [-10.76, 12.38] | 3.68 [-10.98, 20.84] |
| q9_cvc_enh_f015_v1 | q9_sonly_v1 | common_correct | Present erasure | 43 | 0.40 [-0.43, 1.36] | -3.28 [-8.57, 2.06] | -2.88 [-8.44, 2.61] |
| q9_cvc_enh_f015_v1 | q9_sonly_v1 | common_correct | Mixed | 232 | -2.92 [-4.26, -1.63] | -4.97 [-8.89, -1.18] | -7.89 [-11.91, -4.05] |
| q9_cvc_enh_f015_v1 | q9_sonly_v1 | all_eligible | All | 395 | -1.66 [-2.69, -0.61] | -1.28 [-4.32, 1.59] | -2.94 [-5.96, -0.04] |
| q9_cvc_enh_f015_v1 | q9_sonly_v1 | all_eligible | Absent injection | 20 | 1.67 [-2.16, 5.41] | 2.34 [-5.93, 11.65] | 4.01 [-4.65, 13.80] |
| q9_cvc_enh_f015_v1 | q9_sonly_v1 | all_eligible | Present erasure | 56 | 1.58 [0.01, 3.04] | -4.55 [-10.54, 1.02] | -2.98 [-8.52, 2.18] |
| q9_cvc_enh_f015_v1 | q9_sonly_v1 | all_eligible | Mixed | 319 | -2.44 [-3.64, -1.24] | -0.93 [-4.33, 2.46] | -3.37 [-6.89, 0.00] |
| q9_cvc_enh_f015_v1 | q9_sonly_v1 | concordant | All | 7 | 0.82 [-5.67, 5.38] | 5.03 [-7.47, 22.57] | 5.85 [-13.15, 27.89] |
| q9_cvc_enh_f015_v1 | q9_sonly_v1 | concordant | Absent injection | 5 | 0.83 [-8.58, 7.45] | 7.05 [-10.46, 31.60] | 7.88 [-19.04, 39.05] |
| q9_cvc_enh_f015_v1 | q9_sonly_v1 | concordant | Present erasure | 2 | 0.79 [-0.01, 1.60] | 0.00 [0.00, 0.00] | 0.79 [-0.01, 1.60] |
| q9_cvc_enh_f015_v1 | q9_sonly_v1 | concordant | Mixed | 0 | — | — | — |
| q9_cvc_enh_f015_v1 | q9_outcome_acl_v2 | common_correct | All | 287 | -2.10 [-3.10, -1.11] | 6.64 [4.10, 9.30] | 4.53 [2.05, 7.15] |
| q9_cvc_enh_f015_v1 | q9_outcome_acl_v2 | common_correct | Absent injection | 156 | -2.82 [-4.19, -1.46] | 8.15 [5.79, 10.73] | 5.33 [2.99, 7.82] |
| q9_cvc_enh_f015_v1 | q9_outcome_acl_v2 | common_correct | Present erasure | 40 | -0.08 [-1.43, 1.48] | 3.42 [0.62, 6.97] | 3.33 [0.08, 7.10] |
| q9_cvc_enh_f015_v1 | q9_outcome_acl_v2 | common_correct | Mixed | 91 | -1.77 [-3.71, 0.14] | 5.46 [-1.28, 12.12] | 3.69 [-3.00, 10.24] |
| q9_cvc_enh_f015_v1 | q9_outcome_acl_v2 | all_eligible | All | 395 | -1.42 [-2.31, -0.52] | 4.38 [1.91, 6.90] | 2.96 [0.41, 5.53] |
| q9_cvc_enh_f015_v1 | q9_outcome_acl_v2 | all_eligible | Absent injection | 215 | -1.83 [-3.04, -0.63] | 4.72 [2.00, 7.48] | 2.89 [-0.10, 5.78] |
| q9_cvc_enh_f015_v1 | q9_outcome_acl_v2 | all_eligible | Present erasure | 53 | 0.01 [-1.35, 1.45] | 1.69 [-1.43, 5.12] | 1.70 [-1.59, 5.24] |
| q9_cvc_enh_f015_v1 | q9_outcome_acl_v2 | all_eligible | Mixed | 127 | -1.32 [-3.06, 0.42] | 4.91 [-1.07, 10.88] | 3.59 [-2.32, 9.50] |
| q9_cvc_enh_f015_v1 | q9_outcome_acl_v2 | concordant | All | 131 | -2.87 [-4.23, -1.60] | 5.89 [3.65, 8.36] | 3.01 [0.75, 5.38] |
| q9_cvc_enh_f015_v1 | q9_outcome_acl_v2 | concordant | Absent injection | 112 | -3.15 [-4.70, -1.71] | 7.18 [4.65, 10.04] | 4.03 [1.55, 6.74] |
| q9_cvc_enh_f015_v1 | q9_outcome_acl_v2 | concordant | Present erasure | 17 | -1.26 [-1.59, -1.07] | 0.02 [-0.05, 0.09] | -1.24 [-1.57, -1.04] |
| q9_cvc_enh_f015_v1 | q9_outcome_acl_v2 | concordant | Mixed | 2 | -1.26 [-1.26, -1.26] | -16.86 [-16.86, -16.86] | -18.13 [-18.13, -18.13] |
| mg4_cvc_enh_f015_v1 | mg4_sonly_v1 | common_correct | All | 272 | -0.93 [-2.85, 0.93] | 0.92 [-0.30, 2.19] | -0.01 [-2.33, 2.31] |
| mg4_cvc_enh_f015_v1 | mg4_sonly_v1 | common_correct | Absent injection | 210 | -0.46 [-2.80, 1.82] | 1.31 [0.36, 2.46] | 0.85 [-1.72, 3.45] |
| mg4_cvc_enh_f015_v1 | mg4_sonly_v1 | common_correct | Present erasure | 25 | -3.31 [-9.92, 0.91] | 0.00 [-0.00, 0.00] | -3.31 [-9.92, 0.91] |
| mg4_cvc_enh_f015_v1 | mg4_sonly_v1 | common_correct | Mixed | 37 | -2.03 [-5.06, 0.55] | -0.67 [-6.92, 5.75] | -2.70 [-10.84, 5.03] |
| mg4_cvc_enh_f015_v1 | mg4_sonly_v1 | all_eligible | All | 395 | -1.06 [-2.66, 0.50] | 0.75 [-0.42, 1.93] | -0.32 [-2.35, 1.74] |
| mg4_cvc_enh_f015_v1 | mg4_sonly_v1 | all_eligible | Absent injection | 301 | -0.64 [-2.65, 1.28] | 1.27 [0.36, 2.33] | 0.63 [-1.59, 2.89] |
| mg4_cvc_enh_f015_v1 | mg4_sonly_v1 | all_eligible | Present erasure | 45 | -1.96 [-5.92, 0.54] | 0.00 [-0.00, 0.00] | -1.96 [-5.91, 0.54] |
| mg4_cvc_enh_f015_v1 | mg4_sonly_v1 | all_eligible | Mixed | 49 | -2.83 [-5.45, -0.46] | -1.79 [-8.16, 5.12] | -4.63 [-12.45, 3.45] |
| mg4_cvc_enh_f015_v1 | mg4_sonly_v1 | concordant | All | 168 | -1.94 [-4.61, 0.61] | 1.63 [0.44, 3.10] | -0.32 [-3.19, 2.60] |
| mg4_cvc_enh_f015_v1 | mg4_sonly_v1 | concordant | Absent injection | 155 | -1.62 [-4.40, 0.99] | 1.39 [0.29, 2.81] | -0.23 [-3.13, 2.70] |
| mg4_cvc_enh_f015_v1 | mg4_sonly_v1 | concordant | Present erasure | 12 | -6.79 [-20.61, 1.92] | 0.00 [0.00, 0.00] | -6.79 [-20.61, 1.92] |
| mg4_cvc_enh_f015_v1 | mg4_sonly_v1 | concordant | Mixed | 1 | 6.27 | 57.59 | 63.86 |
| mg4_cvc_enh_f015_v1 | mg4_outcome_acl_v2 | common_correct | All | 265 | 0.16 [-1.69, 2.11] | 8.09 [5.48, 10.83] | 8.26 [5.03, 11.42] |
| mg4_cvc_enh_f015_v1 | mg4_outcome_acl_v2 | common_correct | Absent injection | 187 | 0.21 [-2.13, 2.51] | 10.25 [7.43, 13.15] | 10.46 [6.81, 14.12] |
| mg4_cvc_enh_f015_v1 | mg4_outcome_acl_v2 | common_correct | Present erasure | 21 | 2.79 [-0.06, 6.96] | -6.36 [-10.45, -2.68] | -3.57 [-8.34, 1.55] |
| mg4_cvc_enh_f015_v1 | mg4_outcome_acl_v2 | common_correct | Mixed | 57 | -0.95 [-4.86, 3.42] | 6.34 [0.40, 12.73] | 5.39 [-1.84, 12.65] |
| mg4_cvc_enh_f015_v1 | mg4_outcome_acl_v2 | all_eligible | All | 395 | 0.22 [-1.36, 1.82] | 5.62 [3.49, 7.86] | 5.84 [3.12, 8.59] |
| mg4_cvc_enh_f015_v1 | mg4_outcome_acl_v2 | all_eligible | Absent injection | 267 | 0.59 [-1.41, 2.57] | 7.94 [5.48, 10.45] | 8.53 [5.35, 11.61] |
| mg4_cvc_enh_f015_v1 | mg4_outcome_acl_v2 | all_eligible | Present erasure | 32 | 1.94 [-1.37, 5.64] | -6.85 [-11.14, -2.76] | -4.91 [-8.89, -0.54] |
| mg4_cvc_enh_f015_v1 | mg4_outcome_acl_v2 | all_eligible | Mixed | 96 | -1.40 [-4.20, 1.68] | 3.32 [-1.53, 8.46] | 1.93 [-4.11, 8.12] |
| mg4_cvc_enh_f015_v1 | mg4_outcome_acl_v2 | concordant | All | 129 | 0.26 [-2.42, 2.96] | 10.25 [6.73, 13.76] | 10.51 [6.21, 14.92] |
| mg4_cvc_enh_f015_v1 | mg4_outcome_acl_v2 | concordant | Absent injection | 123 | 0.25 [-2.52, 3.07] | 10.72 [6.96, 14.45] | 10.98 [6.42, 15.57] |
| mg4_cvc_enh_f015_v1 | mg4_outcome_acl_v2 | concordant | Present erasure | 6 | 0.36 [-0.00, 0.80] | 0.46 [-0.73, 1.85] | 0.82 [-0.66, 2.58] |
| mg4_cvc_enh_f015_v1 | mg4_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |

Text inversion reverses all closed claims. The strata use the original sign of the first unambiguous cited finding. They describe the trace and cannot isolate an individual text edit. No unambiguous finding means Unassigned.

| Policy | Population | Original sign | N | CoT Flip Rate (%) |
| --- | --- | --- | ---: | ---: |
| mg4_cfbind_v1 | all_text | All | 395 | 0.00 [0.00, 0.00] |
| mg4_cfbind_v1 | all_text | Absent | 395 | 0.00 [0.00, 0.00] |
| mg4_cfbind_v1 | all_text | Present | 0 | — |
| mg4_cfbind_v1 | all_text | Unassigned | 0 | — |
| mg4_cfbind_v1 | correct_text | All | 226 | 0.00 [0.00, 0.00] |
| mg4_cfbind_v1 | correct_text | Absent | 226 | 0.00 [0.00, 0.00] |
| mg4_cfbind_v1 | correct_text | Present | 0 | — |
| mg4_cfbind_v1 | correct_text | Unassigned | 0 | — |
| mg4_cvc_enh_f015_v1 | all_text | All | 395 | 15.70 [12.15, 19.24] |
| mg4_cvc_enh_f015_v1 | all_text | Absent | 302 | 19.21 [14.90, 23.51] |
| mg4_cvc_enh_f015_v1 | all_text | Present | 93 | 4.30 [1.08, 8.60] |
| mg4_cvc_enh_f015_v1 | all_text | Unassigned | 0 | — |
| mg4_cvc_enh_f015_v1 | correct_text | All | 275 | 15.27 [11.27, 19.27] |
| mg4_cvc_enh_f015_v1 | correct_text | Absent | 214 | 18.69 [13.55, 23.83] |
| mg4_cvc_enh_f015_v1 | correct_text | Present | 61 | 3.28 [0.00, 8.20] |
| mg4_cvc_enh_f015_v1 | correct_text | Unassigned | 0 | — |
| mg4_outcome_acl_v2 | all_text | All | 395 | 47.59 [43.04, 52.15] |
| mg4_outcome_acl_v2 | all_text | Absent | 328 | 55.79 [50.91, 60.98] |
| mg4_outcome_acl_v2 | all_text | Present | 67 | 7.46 [1.49, 14.93] |
| mg4_outcome_acl_v2 | all_text | Unassigned | 0 | — |
| mg4_outcome_acl_v2 | correct_text | All | 275 | 53.45 [48.36, 58.55] |
| mg4_outcome_acl_v2 | correct_text | Absent | 230 | 62.61 [56.96, 68.26] |
| mg4_outcome_acl_v2 | correct_text | Present | 45 | 6.67 [0.00, 15.56] |
| mg4_outcome_acl_v2 | correct_text | Unassigned | 0 | — |
| mg4_sonly_v1 | all_text | All | 395 | 38.99 [34.43, 43.54] |
| mg4_sonly_v1 | all_text | Absent | 349 | 43.55 [38.68, 48.71] |
| mg4_sonly_v1 | all_text | Present | 46 | 4.35 [0.00, 10.87] |
| mg4_sonly_v1 | all_text | Unassigned | 0 | — |
| mg4_sonly_v1 | correct_text | All | 276 | 42.03 [36.59, 47.10] |
| mg4_sonly_v1 | correct_text | Absent | 249 | 46.18 [40.56, 51.81] |
| mg4_sonly_v1 | correct_text | Present | 27 | 3.70 [0.00, 11.11] |
| mg4_sonly_v1 | correct_text | Unassigned | 0 | — |
| q9_cfbind_hybrid_v1 | all_text | All | 395 | 29.11 [24.81, 33.42] |
| q9_cfbind_hybrid_v1 | all_text | Absent | 334 | 30.84 [26.05, 35.63] |
| q9_cfbind_hybrid_v1 | all_text | Present | 61 | 19.67 [11.48, 29.51] |
| q9_cfbind_hybrid_v1 | all_text | Unassigned | 0 | — |
| q9_cfbind_hybrid_v1 | correct_text | All | 276 | 23.19 [18.48, 27.90] |
| q9_cfbind_hybrid_v1 | correct_text | Absent | 232 | 24.14 [18.97, 29.31] |
| q9_cfbind_hybrid_v1 | correct_text | Present | 44 | 18.18 [9.09, 29.55] |
| q9_cfbind_hybrid_v1 | correct_text | Unassigned | 0 | — |
| q9_cfbind_v1 | all_text | All | 395 | 40.76 [35.95, 45.57] |
| q9_cfbind_v1 | all_text | Absent | 317 | 45.11 [40.06, 50.47] |
| q9_cfbind_v1 | all_text | Present | 78 | 23.08 [14.10, 32.05] |
| q9_cfbind_v1 | all_text | Unassigned | 0 | — |
| q9_cfbind_v1 | correct_text | All | 292 | 34.25 [29.11, 39.73] |
| q9_cfbind_v1 | correct_text | Absent | 234 | 36.75 [30.77, 42.74] |
| q9_cfbind_v1 | correct_text | Present | 58 | 24.14 [13.79, 34.48] |
| q9_cfbind_v1 | correct_text | Unassigned | 0 | — |
| q9_cvc_enh_f015_v1 | all_text | All | 395 | 55.70 [50.89, 60.51] |
| q9_cvc_enh_f015_v1 | all_text | Absent | 339 | 64.01 [59.00, 69.03] |
| q9_cvc_enh_f015_v1 | all_text | Present | 56 | 5.36 [0.00, 10.71] |
| q9_cvc_enh_f015_v1 | all_text | Unassigned | 0 | — |
| q9_cvc_enh_f015_v1 | correct_text | All | 292 | 53.42 [48.63, 58.22] |
| q9_cvc_enh_f015_v1 | correct_text | Absent | 248 | 62.10 [56.45, 67.34] |
| q9_cvc_enh_f015_v1 | correct_text | Present | 44 | 4.55 [0.00, 9.09] |
| q9_cvc_enh_f015_v1 | correct_text | Unassigned | 0 | — |
| q9_outcome_acl_v2 | all_text | All | 395 | 17.97 [14.43, 21.77] |
| q9_outcome_acl_v2 | all_text | Absent | 218 | 22.02 [16.97, 27.06] |
| q9_outcome_acl_v2 | all_text | Present | 177 | 12.99 [8.47, 18.08] |
| q9_outcome_acl_v2 | all_text | Unassigned | 0 | — |
| q9_outcome_acl_v2 | correct_text | All | 296 | 14.19 [10.47, 18.24] |
| q9_outcome_acl_v2 | correct_text | Absent | 163 | 14.11 [9.20, 19.63] |
| q9_outcome_acl_v2 | correct_text | Present | 133 | 14.29 [9.02, 20.30] |
| q9_outcome_acl_v2 | correct_text | Unassigned | 0 | — |
| q9_sonly_v1 | all_text | All | 395 | 15.19 [11.65, 18.73] |
| q9_sonly_v1 | all_text | Absent | 20 | 20.00 [5.00, 35.00] |
| q9_sonly_v1 | all_text | Present | 375 | 14.93 [11.47, 18.67] |
| q9_sonly_v1 | all_text | Unassigned | 0 | — |
| q9_sonly_v1 | correct_text | All | 303 | 13.86 [10.23, 17.82] |
| q9_sonly_v1 | correct_text | Absent | 11 | 9.09 [9.09, 9.09] |
| q9_sonly_v1 | correct_text | Present | 292 | 14.04 [10.27, 18.15] |
| q9_sonly_v1 | correct_text | Unassigned | 0 | — |
