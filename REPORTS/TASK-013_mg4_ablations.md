# TASK-013 · Start mg4_cvc_noflip_acl_v4

## Start mg4_cvc_noflip_acl_v4 · 2026-12-19T12:36:36Z

The 70-hour guard registered mg4_cvc_noflip_acl_v4 at 2026-12-19T12:36:34.425280+00:00 with registered training source 26820b43d36cb2bce69da0aedadb86e124ba86f2. The launch revision is 84e7af9512de72d6b2770d502e98c67243766260. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25 and flip coefficient 0.25 where enabled. This comparison changes mode, run in the full training command.

## mg4_cvc_noflip_acl_v4 step=3 elapsed=0.068h · 2026-12-19T12:41:21Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 78.91%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,622 tokens. Mean update time was 14.18 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 428cd11a257920588389e24fba359d22e0791c6e190a85094b463a8c0a48d8cb. Snapshot f64f008965e3fc6e59dab2966fe76371124f70259791d8f71dc68e7741158f83 across 17 files. Audit f6f615ce0b5bb796091f4e0fb841b7a5611c77030ebc80511a3435cbdb24b08c. Signed rank receipts fb49d226b5f2987f40a578e7a1c6709100c5a8278725be189c7cae84818f4a5a.

The screened development monitor reproduced 87.46% positive F1 and 88.34% specificity on SkinCon. The checklist values were 45.03% and 91.93%. The endpoint remains step 600. The audited training log has 0 flip-eligible responses and 86 attenuated responses.

## mg4_cvc_noflip_acl_v4 step=187 elapsed=0.552h · 2026-12-19T13:10:36Z

Verified 187 optimizer updates and 47,872 sampled responses. Mean training accuracy was 76.04%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,969,135 tokens. Mean update time was 9.34 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order ab610a67418c8a1d647ba0d98de2a006c3c7e8431a03b665b166201e802ef8ff. Adapter fbcc6cc224f395638f52395e9c34af6528a408aba48fe6d9c61a3fbd97c5a55e. Snapshot e94ae469c11099e44ef9b8b40a04c62ce7556c7196fc9f3b57019be36730df76 across 17 files. Audit 913d791c68b967bc85a257c9ebf8f385e8ba953f04a590590b22aa7fb3660037. Signed rank receipts baa9b9a967b9d2fac05ec79d0ea5c2fc90d5146ad20632c5fc6faa61bbfd181b.

The screened development monitor reproduced 87.14% positive F1 and 87.73% specificity on SkinCon. The checklist values were 35.37% and 95.80%. The endpoint remains step 600. The audited training log has 0 flip-eligible responses and 3,487 attenuated responses.

## mg4_cvc_noflip_acl_v4 step=200 elapsed=0.596h · 2026-12-19T13:13:08Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.25%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,176,789 tokens. Mean update time was 9.30 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 9636d4049d977bc311ba3979172296053fd9899e0bce9ce505a5a9aa226bf42e. Snapshot 18e7725272ad3799eadf0a713812cee3e2a8034df0de3fa1db6e9e99e5d8f81f across 17 files. Audit b5f16a3946e4fe4d45ec71e0029fbec2933353af14738316aee3c4b276838c7d. Signed rank receipts 0d5cdaaa14647db9a88da853a7c8e3900e4aa8e95979138aedfd498cac240773.

The screened development monitor reproduced 87.14% positive F1 and 87.73% specificity on SkinCon. The checklist values were 34.65% and 95.80%. The endpoint remains step 600. The audited training log has 0 flip-eligible responses and 3,627 attenuated responses.

## mg4_cvc_noflip_acl_v4 step=396 elapsed=1.080h · 2026-12-19T13:42:14Z

Verified 396 optimizer updates and 101,376 sampled responses. Mean training accuracy was 77.42%, with 16 invalid traces and 0 at the token limit. The ranks generated 6,367,337 tokens. Mean update time was 8.99 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 47fd416002985de0c507c405b57679631588523891c1d7e2a022ea0c7186586e. Adapter 2474d4698ffb456cd1cfe8fc078a5256d7a3d7bedf8b7d99b2dea5f0770d879e. Snapshot b4babf169194c38874679edf2825cd4dacf3bca68e514e3e331218142b2c7869 across 17 files. Audit 6f5955e3ad19dbf06ff359bb1a56f94af04c5df61090bcb1d89fa1f189105023. Signed rank receipts 5a6af69b9044610f656d7ba23ddad87536af3df89946de37831ac1f8426bdf81.

The screened development monitor reproduced 87.14% positive F1 and 87.73% specificity on SkinCon. The checklist values were 54.24% and 90.10%. The endpoint remains step 600. The audited training log has 0 flip-eligible responses and 5,661 attenuated responses.

## mg4_cvc_noflip_acl_v4 step=400 elapsed=1.101h · 2026-12-19T13:43:30Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.47%, with 16 invalid traces and 0 at the token limit. The ranks generated 6,433,175 tokens. Mean update time was 8.98 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter f9639790cb323d2638b56520af560b874ca3ef2ae5ceb7da4a4b260bfbf7b65f. Snapshot 53ee445af973e336bf2655b97dea899e843370fc84eb7e8745481176cea2f1ec across 17 files. Audit 9067e18b9fb20291ed21d16a98a975bf2286547cd18718d239b40ecd6e8ac9e5. Signed rank receipts 84728a213dba0e28b1ade20ea55a36df991925f5e7be4d46dafc55d9a7cabafd.

The screened development monitor reproduced 87.54% positive F1 and 87.73% specificity on SkinCon. The checklist values were 54.80% and 86.76%. The endpoint remains step 600. The audited training log has 0 flip-eligible responses and 5,675 attenuated responses.

## mg4_cvc_noflip_acl_v4 step=600 elapsed=1.578h · 2026-12-19T14:12:16Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.30%, with 18 invalid traces and 0 at the token limit. The ranks generated 9,696,389 tokens. Mean update time was 8.77 seconds. Highest policy allocation was 32.65 GiB. Status COMPLETED.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 6fc64416e28e7cc6987529d137aa548711204dc6c0f11f174e06926e4ab8b2d3. Snapshot 0b56df8705c567bbb8f8d5a44ac2b2d2d46ff9aebd897bedce969f6ef42a0428 across 13 files. Audit 6b20083266ba2f3df7726bdf3e337151259a7363efd5d9b919f71f9341c5aa44. Signed rank receipts f747ea4bdc24c8a632f8bf5c3a03e8ba73e28a7f156b7c8e8490f2202478d0ec.

The screened development monitor reproduced 87.77% positive F1 and 88.96% specificity on SkinCon. The checklist values were 45.86% and 93.33%. The endpoint remains step 600. The audited training log has 0 flip-eligible responses and 6,906 attenuated responses.

## Start mg4_cvc_noflip_acl_v4 clinical evaluation · 2026-12-19T14:12:28Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_mg4_cvc_noflip_acl_v4. Adapter SHA-256 is 6fc64416e28e7cc6987529d137aa548711204dc6c0f11f174e06926e4ab8b2d3.

## Pair component effects on the same clinical cases across both backbones · 2026-12-19T14:14:53Z

We will compare the same component contrasts on both backbones using the same evaluation cases. This secondary analysis asks whether a component has supporting evidence in both models and whether the effects differ between these two fixed models. Earlier Qwen results and full-model results are known. We fixed this plan during generation of the first new MedGemma ablation, before scoring that arm and before training the two remaining MedGemma ablations. We will retain the original clinical estimates as primary. No new sampling from any policy, change of training or model selection follows from this audit.

Use the structured first responses at seed 2027 and 600 steps, including invalid responses as errors. For each backbone, use four differences in order. (1) Full minus without flip. (2) Full minus without gating and flip. (3) Without flip minus without gating and flip. (4) Full minus without the malignant false-negative cost. The third comparison estimates the effect of gating when the flip term is absent. It does not identify a general main effect of gating. The first and third differences sum to the second by construction. Require that equality in every resample.

For every contrast retain all 13 columns of the clinical table. Use Derm7pt balanced accuracy and melanoma sensitivity, checklist positive F1 and negative specificity, SkinCon positive F1, unseen positive F1 and negative specificity, DDI balanced accuracy and malignant sensitivity in tones V and VI, Fitzpatrick17k balanced accuracy, MedThinkVQA accuracy, and IU-Xray positive F1 and negative specificity. Use the same membership, answer parser and aggregation units as the primary estimates. Every evaluated first response stays in its prespecified denominator.

For each endpoint, bootstrap the same analysis units across all eight fixed policies in each of 10,000 draws with seed 2027. Stratify Derm7pt diagnoses by reference diagnosis. Draw whole lesions, linked image groups or studies in the other panels using the primary units. Recompute nonlinear scores from counts in every draw. Report the two within-backbone changes and their difference, Qwen minus MedGemma, in percentage points with pointwise percentile intervals. The joint draw sequence may differ from that of a dedicated two-policy bootstrap. Require matching unrounded points. These 52 interaction intervals are descriptive. No decision on heterogeneity will be based on unadjusted intervals.

For the 104 within-backbone differences, use the same two-sided whole-unit exchange test as for the supervised control. Enumerate through 17 active units. Otherwise use 99,999 Monte Carlo draws with the observed allocation included in the denominator of 100,000 and in the numerator. Include ties. Initialize the stream with [2027, family index, contrast index, clinical column index], all indices starting at zero and Qwen first. Adjust the 104 tests together using Holm at 0.05. Report support in both models only if both adjusted tests pass in the same direction. Keep opposite effects, support in one backbone and unresolved comparisons visible. Exchangeability is an assumption under a sharp null for the paired outputs. With one training seed, this analysis cannot establish stability over training runs or infer a population of model architectures.

Cross-backbone analysis plan SHA-256 b50274afd5b959efc4372afe693f5ad5c093b5ca4efaa07aabf2e216bf299c62.

| Existing code | SHA-256 |
| --- | ---: |
| scripts/controlled_multiplicity.py | 7514f2d792a9489900b3edeee0c6d1165734d441d6047e44c30b3e64b671d177 |
| scripts/controlled_clinical.py | 48521c96da5ec41cad646cada649931090b95d8f9d48b8b650af7aac1a050631 |
| scripts/controlled_faith.py | a3ae6356d5d9600ef3cf04123f85ff5e6b8596d0efb83f7f022a8009a1960bcc |
| scripts/paired_acl.py | f9d540cec487ddb0acd33761d681ad2e0ffba03e05d1e70ccaad15e05bb7640c |
| scripts/compare_findings.py | bb6b5eb4ebf7df6fb1852c1dc260de0d871e0b22c3900a41bb355389f77f604d |
| scripts/compare_endpoints.py | c8055171c517546e1913668120ae3942f01b51b32474d8ad2b5e7cdf3d6048fc |

## Verify the eight-policy resampling and exchange code · 2026-12-19T14:23:32Z

The complete-case bootstrap and exchange programs are fixed at 62dfdd2915996dfc30afaed8b07dc27dcac7de7b. We verified the five earlier policy archives against 35 benchmark input and output records. The two joint bootstrap implementations agreed on an isolated artificial cohort. All 104 artificial exchanges matched an independent check counting exact ties. The independent checker SHA-256 is 6dd29fba08ee66d55b1c3c5876745b4bb101630b9b20972b2d78f53ded30a5a4. No synthetic case enters an estimate. All clinical, step-level and primary comparisons remain fixed.

| Preflight | SHA-256 |
| --- | ---: |
| scripts/controlled_interactions.py | bb0a13d1b4a6fee8d07e91255287141b0441260eaf46df477d8e1b0eb77bfb57 |
| tests/test_controlled_interactions.py | 1939eca524d5503c9832c0d22def0d0c34b522ae4f9b0b697f753b7cee77db87 |
| candidate_interactions | f819ffd4e6fa5fa30de1b6f553b19295c7c3920f1ad499ccb42a0101ef3b1106 |
| architecture_prior | ec6ff2da94edd6820385f1e8fbb9d6619ed22470e5acd098b7b4370d4909cd30 |
| architecture_fixture | c4d6891eb8441791b037e930d6021a10bfcf4df0d74322ec9f75ce91d56b7c03 |
| architecture_exchanges | e77cd6c515351c0935e660afdb0cc2401c386355bffc4843b7240f2626ef4d11 |
| story_testdir_final | 5946103ad77897713fe8c2dda0d6050d77e32cf2dc44302fc5fc367efffbece7 |

## Verify first answers for mg4_cvc_noflip_acl_v4 · 2026-12-19T14:26:38Z

MedGemma-4B with CausalDDx without flip produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,727 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 393 | 0.51 | 0.40 | 0.78 | 1.98 | — | — |
| Derm7pt | structured | 395 | 0 | 70.13 | 62.84 | 58.94 | 50.50 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 70.13 | 62.84 | 58.94 | 50.50 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 79.75 | — | 39.51 | — | 94.82 | 46.77 |
| Derm7pt checklist | structured | 2765 | 0 | 79.86 | — | 39.06 | — | 94.92 | 47.00 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 79.86 | — | 39.06 | — | 94.92 | 47.00 |
| SkinCon | raw | 31008 | 16 | 90.84 | — | 27.22 | — | 91.16 | 54.93 |
| SkinCon | structured | 31008 | 0 | 90.38 | — | 26.19 | — | 90.73 | 53.45 |
| SkinCon | structured-closed-retry | 31008 | 0 | 90.38 | — | 26.19 | — | 90.73 | 53.45 |
| IU-Xray | raw | 607 | 0 | 97.53 | — | 55.17 | — | 99.10 | 84.54 |
| IU-Xray | structured | 607 | 0 | 97.53 | — | 54.54 | — | 99.28 | 84.21 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.53 | — | 54.54 | — | 99.28 | 84.21 |
| MedThinkVQA | raw | 720 | 415 | 19.31 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 43.75 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 43.75 | — | — | — | — | — |
| DDI | raw | 656 | 194 | 56.10 | 41.72 | 47.88 | 11.70 | — | — |
| DDI V–VI | raw | 207 | 74 | 49.76 | 36.03 | 43.40 | 10.42 | — | — |
| DDI | structured | 656 | 0 | 65.85 | 63.85 | 61.16 | 59.65 | — | — |
| DDI V–VI | structured | 207 | 0 | 68.60 | 57.02 | 56.85 | 35.42 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 65.85 | 63.85 | 61.16 | 59.65 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 68.60 | 57.02 | 56.85 | 35.42 | — | — |
| Fitzpatrick17k | raw | 3000 | 709 | 49.90 | 49.90 | 52.14 | 23.00 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 76.97 | 76.97 | 76.81 | 68.67 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 76.97 | 76.97 | 76.81 | 68.67 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 2.22e-16 before rounding. Adapter 6fc64416e28e7cc6987529d137aa548711204dc6c0f11f174e06926e4ab8b2d3. Prediction set 2f2894b5142cbfcf6b0d3e4a6ba692074d3cd0c09458a5534ddb14cf713d2b56. Clinical replay dec92599be5e1e4484a0515ea90e45b992c9d603afc1be7767b9058d16a2d523.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | a967c87c7d36ac68b40fe6ff8de320eea50391bd0296e7d751478fc4d4fc7704 | 8b50b9e7cb0c6b58370c4173da22cca361559c06b8f939e8d71a467f3fecc7ef | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 15a07546c3b6158450a218a15e5412fe07cc90cd1025cec844c530b2ea4438ff | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 270bf6b010e2bc4d2347d86103f8f66b9341f1765c9faef9354539cfe94a6242 | 5dcff870dd361fc33c8ffab10cbd1bb3585ffdf1fb98814c5e3c71541670b121 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 42b954beeeff4be0dc1b59e12dfc4bd37115483382a95928eb11efcee08fbaee | 533b378f84de1aaa0042e26837ee04bd341ddfe112ce9b0dc3c87cb309957d02 | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | 90d70c92ed1a5c51330a1500b0fc2d3e7d0e9935039fef02c53ad7270545af1b | 23322b1563f623eb648a1f0288b51cfa3add784cdf76b7605dfec7b4798a9f16 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 95bb654545b69ac60e2ed696c0df0c7a2c208e224af2daeece8b0262173edc5d | 75152bdc3713deb0e700998648627b56c201eb6354eb41daba30686d6d39871a | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | d85dfa76ed2482c8194d8a14d02be9e2c8a6ee7249dabfc311797699b3817ef4 | fbbff3f7df62dd698b8c72f1a5e888c526b8d914acb82d6696df6acadca319b0 | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Pair clinical outcomes for mg4_cvc_noflip_acl_v4 · 2026-12-19T14:27:24Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 2c24af5d61ad1adfcc53ae72deecd930e89443f373435bc32b5684cde0ff1da0.

### mg4_cvc_acl_v4 minus mg4_cvc_noflip_acl_v4

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+25b624cc2f29b9fc57da8cdf0e6150b2f877fa4164d4f28bebd520c319be43ad. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+6fc64416e28e7cc6987529d137aa548711204dc6c0f11f174e06926e4ab8b2d3.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.13 | 70.13 | +0.00 [-2.28, +2.28] |
| Derm7pt | BAcc | 395 | 395 | 59.88 | 62.84 | -2.95 [-7.36, +0.96] |
| Derm7pt | Macro F1 | 395 | 395 | 57.24 | 58.94 | -1.70 [-6.55, +2.53] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 50.50 | +6.93 [+1.98, +12.87] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.39 | 47.00 | +5.38 [+3.04, +7.91] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.64 | 94.92 | -2.27 [-3.18, -1.42] |
| SkinCon | Positive F1 | 31008 | 644 | 49.82 | 53.45 | -3.63 [-4.15, -3.13] |
| SkinCon | Specificity | 31008 | 644 | 89.24 | 90.73 | -1.50 [-1.69, -1.30] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 60.23 | 60.11 | +0.12 [-0.30, +0.53] |
| SkinCon_seen | Specificity | 24548 | 644 | 91.47 | 91.27 | +0.20 [+0.07, +0.34] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 10.61 | 15.17 | -4.57 [-5.81, -3.29] |
| SkinCon_unseen | Specificity | 6460 | 644 | 81.17 | 88.80 | -7.63 [-8.37, -6.90] |
| IU-Xray | Positive F1 | 607 | 338 | 83.33 | 84.21 | -0.88 [-3.07, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.28 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.44 | 43.75 | +0.69 [-0.83, +2.22] |
| DDI | Acc | 656 | 656 | 68.60 | 65.85 | +2.74 [+0.30, +5.18] |
| DDI | BAcc | 656 | 656 | 64.19 | 63.85 | +0.34 [-2.68, +3.33] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 59.65 | -4.68 [-10.06, +0.60] |
| DDI-V-VI | Acc | 207 | 207 | 67.15 | 68.60 | -1.45 [-5.80, +2.90] |
| DDI-V-VI | BAcc | 207 | 207 | 55.35 | 57.02 | -1.67 [-7.64, +4.19] |
| DDI-V-VI | Sensitivity | 207 | 207 | 33.33 | 35.42 | -2.08 [-13.04, +8.89] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.53 | 76.97 | -0.43 [-1.27, +0.43] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.53 | 76.97 | -0.43 [-1.27, +0.41] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 65.20 | 68.67 | -3.47 [-4.81, -2.16] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 2.78 | 0.51 | +2.28 [+1.01, +3.80] |
| Derm7pt | BAcc | 395 | 395 | 3.23 | 0.40 | +2.83 [+0.79, +5.93] |
| Derm7pt | Macro F1 | 395 | 395 | 5.18 | 0.78 | +4.40 [+1.44, +8.19] |
| Derm7pt | Sensitivity | 395 | 395 | 9.90 | 1.98 | +7.92 [+2.97, +13.86] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.38 | 46.77 | +7.61 [+4.78, +10.65] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.80 | 94.82 | -4.02 [-5.03, -3.07] |
| SkinCon | Positive F1 | 31008 | 644 | 55.46 | 54.93 | +0.53 [+0.16, +0.90] |
| SkinCon | Specificity | 31008 | 644 | 91.45 | 91.16 | +0.29 [+0.18, +0.40] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 58.73 | 58.15 | +0.58 [+0.19, +0.95] |
| SkinCon_seen | Specificity | 24548 | 644 | 90.63 | 90.30 | +0.33 [+0.21, +0.45] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 24.79 | 24.71 | +0.08 [-1.08, +1.20] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.43 | 94.29 | +0.14 [-0.08, +0.36] |
| IU-Xray | Positive F1 | 607 | 338 | 84.85 | 84.54 | +0.31 [-2.47, +3.57] |
| IU-Xray | Specificity | 607 | 338 | 98.92 | 99.10 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 22.50 | 19.31 | +3.19 [+1.81, +4.72] |
| DDI | Acc | 656 | 656 | 65.24 | 56.10 | +9.15 [+6.55, +11.74] |
| DDI | BAcc | 656 | 656 | 48.48 | 41.72 | +6.75 [+4.59, +9.04] |
| DDI | Sensitivity | 656 | 656 | 13.45 | 11.70 | +1.75 [-1.17, +4.82] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 49.76 | +12.56 [+7.25, +18.36] |
| DDI-V-VI | BAcc | 207 | 207 | 44.93 | 36.03 | +8.90 [+3.94, +14.09] |
| DDI-V-VI | Sensitivity | 207 | 207 | 12.50 | 10.42 | +2.08 [-4.76, +9.62] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 52.93 | 49.90 | +3.03 [+1.97, +4.10] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 52.93 | 49.90 | +3.03 [+1.98, +4.06] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 21.07 | 23.00 | -1.93 [-3.26, -0.60] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.13 | 70.13 | +0.00 [-2.28, +2.28] |
| Derm7pt | BAcc | 395 | 395 | 59.88 | 62.84 | -2.95 [-7.36, +0.96] |
| Derm7pt | Macro F1 | 395 | 395 | 57.24 | 58.94 | -1.70 [-6.55, +2.53] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 50.50 | +6.93 [+1.98, +12.87] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.39 | 47.00 | +5.38 [+3.04, +7.91] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.64 | 94.92 | -2.27 [-3.18, -1.42] |
| SkinCon | Positive F1 | 31008 | 644 | 49.82 | 53.45 | -3.63 [-4.15, -3.13] |
| SkinCon | Specificity | 31008 | 644 | 89.24 | 90.73 | -1.50 [-1.69, -1.30] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 60.23 | 60.11 | +0.12 [-0.30, +0.53] |
| SkinCon_seen | Specificity | 24548 | 644 | 91.47 | 91.27 | +0.20 [+0.07, +0.34] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 10.61 | 15.17 | -4.57 [-5.81, -3.29] |
| SkinCon_unseen | Specificity | 6460 | 644 | 81.17 | 88.80 | -7.63 [-8.37, -6.90] |
| IU-Xray | Positive F1 | 607 | 338 | 83.33 | 84.21 | -0.88 [-3.07, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.28 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.44 | 43.75 | +0.69 [-0.83, +2.22] |
| DDI | Acc | 656 | 656 | 68.60 | 65.85 | +2.74 [+0.30, +5.18] |
| DDI | BAcc | 656 | 656 | 64.19 | 63.85 | +0.34 [-2.68, +3.33] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 59.65 | -4.68 [-10.06, +0.60] |
| DDI-V-VI | Acc | 207 | 207 | 67.15 | 68.60 | -1.45 [-5.80, +2.90] |
| DDI-V-VI | BAcc | 207 | 207 | 55.35 | 57.02 | -1.67 [-7.64, +4.19] |
| DDI-V-VI | Sensitivity | 207 | 207 | 33.33 | 35.42 | -2.08 [-13.04, +8.89] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.53 | 76.97 | -0.43 [-1.27, +0.43] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.53 | 76.97 | -0.43 [-1.27, +0.41] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 65.20 | 68.67 | -3.47 [-4.81, -2.16] |

## Start mg4_cvc_nogate_acl_v4 · 2026-12-19T14:33:09Z

The 70-hour guard registered mg4_cvc_nogate_acl_v4 at 2026-12-19T14:33:07.711201+00:00 with registered training source 26820b43d36cb2bce69da0aedadb86e124ba86f2. The launch revision is 62dfdd2915996dfc30afaed8b07dc27dcac7de7b. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25 and flip coefficient 0.25 where enabled. This comparison changes mode, run in the full training command.

## mg4_cvc_nogate_acl_v4 step=3 elapsed=0.068h · 2026-12-19T14:37:57Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 78.91%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,603 tokens. Mean update time was 14.22 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter f9d80636dd044e4959a53748e499280be9fb4fff724964527a42a79c5a94632a. Snapshot c218fe334c54b31e922cbc683708432a3fd2b4b48afa24f70e627fffacf8dee7 across 17 files. Audit 18ca090811a1344d540defb8a9d7292d635c7e3910123cf8aed4c2cccd15e115. Signed rank receipts fe52b93b64dc0096d02b083fe5aedd161430e796449a4af5e3d7d69daf446eb4.

The screened development monitor reproduced 87.14% positive F1 and 87.73% specificity on SkinCon. The checklist values were 45.93% and 91.60%. The endpoint remains step 600. The audited training log has 0 flip-eligible responses and 0 attenuated responses.

## mg4_cvc_nogate_acl_v4 step=186 elapsed=0.553h · 2026-12-19T15:07:10Z

Verified 186 optimizer updates and 47,616 sampled responses. Mean training accuracy was 76.39%, with 4 invalid traces and 0 at the token limit. The ranks generated 2,896,875 tokens. Mean update time was 9.38 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order d20ee85fe97e910f3a3f4367fbfd2e54406d53ce39999c3049c0476f38e5ad1d. Adapter 9a18a4368781e42d8fdca226585d3ccf0b6b924434e4f9e3ebf217492ce16e19. Snapshot 9a24b173d7d8a6aa71e83d1d7d5e8f42d07dd247fefda0c807f84188a8aa2cde across 17 files. Audit 872a4dff6fbb56e5b095620ae1be2b04e5fd116d4645e437d5816ccb9ca1fdd0. Signed rank receipts dd16faacb4f2c3252b8e462fcffe9b0a71de6598926acca34935b1c607c54a40.

The screened development monitor reproduced 87.54% positive F1 and 87.73% specificity on SkinCon. The checklist values were 38.89% and 92.68%. The endpoint remains step 600. The audited training log has 0 flip-eligible responses and 0 attenuated responses.

## mg4_cvc_nogate_acl_v4 step=200 elapsed=0.599h · 2026-12-19T15:09:51Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.55%, with 12 invalid traces and 0 at the token limit. The ranks generated 3,113,126 tokens. Mean update time was 9.33 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 2d1f9eae88aaa3b555357b5f622dddeefd3085955c8a70f12a9704e0b3fe44b8. Snapshot b8418c176577191e037571e685371b2a5f414881a940aa73e73ffe46f7072063 across 17 files. Audit 58c200f0de3ae501bc8c260b8326e6b6fd27d2dbcd9a81d5b2109961493eae4b. Signed rank receipts 52b10bbdfb49aaf5982a8071c40266ca68f47f094265ea788f285ed9234052a7.

The screened development monitor reproduced 87.54% positive F1 and 87.73% specificity on SkinCon. The checklist values were 42.50% and 92.90%. The endpoint remains step 600. The audited training log has 0 flip-eligible responses and 0 attenuated responses.

## mg4_cvc_nogate_acl_v4 step=400 elapsed=1.082h · 2026-12-19T15:38:57Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.83%, with 16 invalid traces and 1 at the token limit. The ranks generated 6,242,058 tokens. Mean update time was 8.91 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter f76c8f4b4a4da7599b761db7f0c8d0e070450abd678369ca432c6417c4d23622. Snapshot 2fd2c0dd284d6500a745c4aa11e851b908707ec7913a704db81ffee9585ad7e3 across 17 files. Audit b919995c04319f11c97cb2f75a95d1a2f447105b39d95a12fa7bf5309ea7f21c. Signed rank receipts b4d3e8cf578317952bc3e90a3c5bef2296d999bfd906891bc5dd6fd6f3fb4e56.

The screened development monitor reproduced 86.74% positive F1 and 87.73% specificity on SkinCon. The checklist values were 53.29% and 89.56%. The endpoint remains step 600. The audited training log has 0 flip-eligible responses and 0 attenuated responses.

## mg4_cvc_nogate_acl_v4 step=600 elapsed=1.555h · 2026-12-19T16:07:26Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.66%, with 17 invalid traces and 1 at the token limit. The ranks generated 9,382,843 tokens. Mean update time was 8.71 seconds. Highest policy allocation was 33.16 GiB. Status COMPLETED.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 298caf7e284ec64ffc4efd94f33b6d03222b17a55eec366e5c9213ac23d650b3. Snapshot d7a2c41d8080c998dd7e527fa826238e793e7d46eafce9bf09e8024fce00ccfc across 13 files. Audit 72b1ef52a225d9e767d7690e6d61dd117eb2e4c6660555c27ddfa9d321f3f983. Signed rank receipts 9bfd0e97cdde2b3d9b549e7c4f109b67ed52c3632756eda397d79eb3624342ad.

The screened development monitor reproduced 88.09% positive F1 and 89.57% specificity on SkinCon. The checklist values were 52.22% and 89.77%. The endpoint remains step 600. The audited training log has 0 flip-eligible responses and 0 attenuated responses.

## Start mg4_cvc_nogate_acl_v4 clinical evaluation · 2026-12-19T16:07:38Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_mg4_cvc_nogate_acl_v4. Adapter SHA-256 is 298caf7e284ec64ffc4efd94f33b6d03222b17a55eec366e5c9213ac23d650b3.

## Start mg4_cvc_norisk_acl_v4 · 2026-12-19T16:21:36Z

The 70-hour guard registered mg4_cvc_norisk_acl_v4 at 2026-12-19T16:21:34.751348+00:00 with registered training source 26820b43d36cb2bce69da0aedadb86e124ba86f2. The launch revision is daa994e98ed83987e63e9e44beded023e0d9b84d. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25 and flip coefficient 0.25 where enabled. This comparison changes mode, run in the full training command.

## Verify first answers for mg4_cvc_nogate_acl_v4 · 2026-12-19T16:21:49Z

MedGemma-4B with CausalDDx without gate and flip produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,509 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 388 | 1.27 | 3.09 | 5.15 | 2.97 | — | — |
| Derm7pt | structured | 395 | 0 | 69.37 | 55.18 | 52.68 | 54.46 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 69.37 | 55.18 | 52.68 | 54.46 | — | — |
| Derm7pt checklist | raw | 2765 | 5 | 80.43 | — | 46.08 | — | 91.72 | 54.88 |
| Derm7pt checklist | structured | 2765 | 0 | 80.43 | — | 44.33 | — | 92.30 | 53.96 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 80.43 | — | 44.33 | — | 92.30 | 53.96 |
| SkinCon | raw | 31008 | 41 | 92.18 | — | 28.78 | — | 92.72 | 58.28 |
| SkinCon | structured | 31008 | 0 | 90.48 | — | 24.53 | — | 91.00 | 52.98 |
| SkinCon | structured-closed-retry | 31008 | 0 | 90.48 | — | 24.53 | — | 91.00 | 52.98 |
| IU-Xray | raw | 607 | 0 | 97.69 | — | 55.52 | — | 99.28 | 85.42 |
| IU-Xray | structured | 607 | 0 | 97.69 | — | 55.05 | — | 99.46 | 85.11 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.69 | — | 55.05 | — | 99.46 | 85.11 |
| MedThinkVQA | raw | 720 | 543 | 12.22 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 43.75 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 43.75 | — | — | — | — | — |
| DDI | raw | 656 | 126 | 63.87 | 46.04 | 48.47 | 8.77 | — | — |
| DDI V–VI | raw | 207 | 39 | 66.18 | 48.17 | 53.08 | 14.58 | — | — |
| DDI | structured | 656 | 0 | 65.24 | 62.68 | 60.28 | 57.31 | — | — |
| DDI V–VI | structured | 207 | 0 | 63.29 | 53.56 | 52.95 | 35.42 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 65.24 | 62.68 | 60.28 | 57.31 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 63.29 | 53.56 | 52.95 | 35.42 | — | — |
| Fitzpatrick17k | raw | 3000 | 406 | 53.53 | 53.53 | 51.86 | 21.87 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 76.43 | 76.43 | 76.19 | 66.40 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 76.43 | 76.43 | 76.19 | 66.40 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter 298caf7e284ec64ffc4efd94f33b6d03222b17a55eec366e5c9213ac23d650b3. Prediction set 3dcabe3158d9ac5e612e79a293f79c40af4a41190de7bd8cf527d4e6f5cfb803. Clinical replay 06615af17ecc1b34025506d84c7d5421e37483c9a8f1d9a94dd51d03899ac1a3.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | cb729c3af0d7d11af8d8135929e64a46d6d5aa381729f8b734c430d051754279 | 8b50b9e7cb0c6b58370c4173da22cca361559c06b8f939e8d71a467f3fecc7ef | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | dbb2d4aaa56699109bf76997d91c071abd79b9348fac13e773a9d24a2d9d198c | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | ffd4ba2a23125f683a8db59bdcf45d6f1721e0cae6b74f1a9835fd12d9772a89 | 5dcff870dd361fc33c8ffab10cbd1bb3585ffdf1fb98814c5e3c71541670b121 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 06ffac98eac5a0394209d26be571b3d2f391f5ba94b4563b11bf013b98779dcb | 533b378f84de1aaa0042e26837ee04bd341ddfe112ce9b0dc3c87cb309957d02 | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | 2306a532ced5fddc1e1dfc6b5d671b579eb3fc04572f76bca1de1389d06a5e2b | 23322b1563f623eb648a1f0288b51cfa3add784cdf76b7605dfec7b4798a9f16 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | f10f004ea07357209d7d9ac794771571e8903147fb765f805cac962d802de0ce | 75152bdc3713deb0e700998648627b56c201eb6354eb41daba30686d6d39871a | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 81a7ff7fb2d696dc34b356daca13b39fa80e1490f4cde3391034f34aad721f36 | fbbff3f7df62dd698b8c72f1a5e888c526b8d914acb82d6696df6acadca319b0 | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Pair clinical outcomes for mg4_cvc_nogate_acl_v4 · 2026-12-19T16:22:28Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 e4ec5764ff357ba7b8d970a2bdbe76cfbc5e4c0f5cf7a4258a0dd5c57226512b.

### mg4_cvc_acl_v4 minus mg4_cvc_nogate_acl_v4

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+25b624cc2f29b9fc57da8cdf0e6150b2f877fa4164d4f28bebd520c319be43ad. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+298caf7e284ec64ffc4efd94f33b6d03222b17a55eec366e5c9213ac23d650b3.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.13 | 69.37 | +0.76 [-1.27, +2.78] |
| Derm7pt | BAcc | 395 | 395 | 59.88 | 55.18 | +4.70 [+1.32, +8.72] |
| Derm7pt | Macro F1 | 395 | 395 | 57.24 | 52.68 | +4.56 [+0.55, +9.17] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 54.46 | +2.97 [-0.99, +7.92] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.39 | 53.96 | -1.57 [-3.15, -0.09] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.64 | 92.30 | +0.34 [-0.25, +0.96] |
| SkinCon | Positive F1 | 31008 | 644 | 49.82 | 52.98 | -3.16 [-3.62, -2.70] |
| SkinCon | Specificity | 31008 | 644 | 89.24 | 91.00 | -1.77 [-1.93, -1.61] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 60.23 | 62.89 | -2.66 [-3.18, -2.15] |
| SkinCon_seen | Specificity | 24548 | 644 | 91.47 | 92.78 | -1.31 [-1.47, -1.16] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 10.61 | 11.55 | -0.94 [-1.70, -0.13] |
| SkinCon_unseen | Specificity | 6460 | 644 | 81.17 | 84.59 | -3.42 [-3.94, -2.91] |
| IU-Xray | Positive F1 | 607 | 338 | 83.33 | 85.11 | -1.77 [-4.67, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.46 | -0.36 [-0.91, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.44 | 43.75 | +0.69 [-0.83, +2.22] |
| DDI | Acc | 656 | 656 | 68.60 | 65.24 | +3.35 [+1.07, +5.64] |
| DDI | BAcc | 656 | 656 | 64.19 | 62.68 | +1.51 [-1.15, +4.14] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 57.31 | -2.34 [-6.96, +2.26] |
| DDI-V-VI | Acc | 207 | 207 | 67.15 | 63.29 | +3.86 [-0.48, +8.21] |
| DDI-V-VI | BAcc | 207 | 207 | 55.35 | 53.56 | +1.79 [-3.41, +7.10] |
| DDI-V-VI | Sensitivity | 207 | 207 | 33.33 | 35.42 | -2.08 [-11.36, +7.14] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.53 | 76.43 | +0.10 [-0.73, +0.93] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.53 | 76.43 | +0.10 [-0.73, +0.95] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 65.20 | 66.40 | -1.20 [-2.55, +0.07] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 2.78 | 1.27 | +1.52 [+0.25, +3.04] |
| Derm7pt | BAcc | 395 | 395 | 3.23 | 3.09 | +0.14 [-2.76, +2.18] |
| Derm7pt | Macro F1 | 395 | 395 | 5.18 | 5.15 | +0.02 [-4.18, +3.40] |
| Derm7pt | Sensitivity | 395 | 395 | 9.90 | 2.97 | +6.93 [+1.98, +11.88] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.38 | 54.88 | -0.50 [-1.97, +0.99] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.80 | 91.72 | -0.92 [-1.65, -0.24] |
| SkinCon | Positive F1 | 31008 | 644 | 55.46 | 58.28 | -2.82 [-3.34, -2.31] |
| SkinCon | Specificity | 31008 | 644 | 91.45 | 92.72 | -1.27 [-1.42, -1.12] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 58.73 | 61.35 | -2.62 [-3.13, -2.12] |
| SkinCon_seen | Specificity | 24548 | 644 | 90.63 | 91.88 | -1.25 [-1.42, -1.10] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 24.79 | 26.09 | -1.30 [-3.13, +0.65] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.43 | 95.75 | -1.32 [-1.66, -1.00] |
| IU-Xray | Positive F1 | 607 | 338 | 84.85 | 85.42 | -0.57 [-3.98, +2.92] |
| IU-Xray | Specificity | 607 | 338 | 98.92 | 99.28 | -0.36 [-0.91, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 22.50 | 12.22 | +10.28 [+8.06, +12.50] |
| DDI | Acc | 656 | 656 | 65.24 | 63.87 | +1.37 [-1.37, +4.12] |
| DDI | BAcc | 656 | 656 | 48.48 | 46.04 | +2.44 [-0.39, +5.34] |
| DDI | Sensitivity | 656 | 656 | 13.45 | 8.77 | +4.68 [+0.53, +9.34] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 66.18 | -3.86 [-9.66, +1.45] |
| DDI-V-VI | BAcc | 207 | 207 | 44.93 | 48.17 | -3.24 [-9.09, +2.49] |
| DDI-V-VI | Sensitivity | 207 | 207 | 12.50 | 14.58 | -2.08 [-11.37, +7.02] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 52.93 | 53.53 | -0.60 [-1.97, +0.73] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 52.93 | 53.53 | -0.60 [-1.97, +0.73] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 21.07 | 21.87 | -0.80 [-2.96, +1.33] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.13 | 69.37 | +0.76 [-1.27, +2.78] |
| Derm7pt | BAcc | 395 | 395 | 59.88 | 55.18 | +4.70 [+1.32, +8.72] |
| Derm7pt | Macro F1 | 395 | 395 | 57.24 | 52.68 | +4.56 [+0.55, +9.17] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 54.46 | +2.97 [-0.99, +7.92] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.39 | 53.96 | -1.57 [-3.15, -0.09] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.64 | 92.30 | +0.34 [-0.25, +0.96] |
| SkinCon | Positive F1 | 31008 | 644 | 49.82 | 52.98 | -3.16 [-3.62, -2.70] |
| SkinCon | Specificity | 31008 | 644 | 89.24 | 91.00 | -1.77 [-1.93, -1.61] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 60.23 | 62.89 | -2.66 [-3.18, -2.15] |
| SkinCon_seen | Specificity | 24548 | 644 | 91.47 | 92.78 | -1.31 [-1.47, -1.16] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 10.61 | 11.55 | -0.94 [-1.70, -0.13] |
| SkinCon_unseen | Specificity | 6460 | 644 | 81.17 | 84.59 | -3.42 [-3.94, -2.91] |
| IU-Xray | Positive F1 | 607 | 338 | 83.33 | 85.11 | -1.77 [-4.67, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.46 | -0.36 [-0.91, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.44 | 43.75 | +0.69 [-0.83, +2.22] |
| DDI | Acc | 656 | 656 | 68.60 | 65.24 | +3.35 [+1.07, +5.64] |
| DDI | BAcc | 656 | 656 | 64.19 | 62.68 | +1.51 [-1.15, +4.14] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 57.31 | -2.34 [-6.96, +2.26] |
| DDI-V-VI | Acc | 207 | 207 | 67.15 | 63.29 | +3.86 [-0.48, +8.21] |
| DDI-V-VI | BAcc | 207 | 207 | 55.35 | 53.56 | +1.79 [-3.41, +7.10] |
| DDI-V-VI | Sensitivity | 207 | 207 | 33.33 | 35.42 | -2.08 [-11.36, +7.14] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.53 | 76.43 | +0.10 [-0.73, +0.93] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.53 | 76.43 | +0.10 [-0.73, +0.95] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 65.20 | 66.40 | -1.20 [-2.55, +0.07] |

### mg4_cvc_noflip_acl_v4 minus mg4_cvc_nogate_acl_v4

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+6fc64416e28e7cc6987529d137aa548711204dc6c0f11f174e06926e4ab8b2d3. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+298caf7e284ec64ffc4efd94f33b6d03222b17a55eec366e5c9213ac23d650b3.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.13 | 69.37 | +0.76 [-1.77, +3.29] |
| Derm7pt | BAcc | 395 | 395 | 62.84 | 55.18 | +7.66 [+2.99, +12.61] |
| Derm7pt | Macro F1 | 395 | 395 | 58.94 | 52.68 | +6.26 [+1.02, +11.81] |
| Derm7pt | Sensitivity | 395 | 395 | 50.50 | 54.46 | -3.96 [-9.90, +1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 47.00 | 53.96 | -6.95 [-9.70, -4.46] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.92 | 92.30 | +2.61 [+1.84, +3.43] |
| SkinCon | Positive F1 | 31008 | 644 | 53.45 | 52.98 | +0.47 [-0.10, +1.06] |
| SkinCon | Specificity | 31008 | 644 | 90.73 | 91.00 | -0.27 [-0.48, -0.07] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 60.11 | 62.89 | -2.78 [-3.35, -2.21] |
| SkinCon_seen | Specificity | 24548 | 644 | 91.27 | 92.78 | -1.51 [-1.68, -1.36] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 15.17 | 11.55 | +3.62 [+2.38, +4.91] |
| SkinCon_unseen | Specificity | 6460 | 644 | 88.80 | 84.59 | +4.22 [+3.47, +4.95] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 85.11 | -0.90 [-3.13, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.75 | 43.75 | +0.00 [-1.39, +1.39] |
| DDI | Acc | 656 | 656 | 65.85 | 65.24 | +0.61 [-1.68, +2.90] |
| DDI | BAcc | 656 | 656 | 63.85 | 62.68 | +1.17 [-1.56, +3.99] |
| DDI | Sensitivity | 656 | 656 | 59.65 | 57.31 | +2.34 [-2.41, +7.14] |
| DDI-V-VI | Acc | 207 | 207 | 68.60 | 63.29 | +5.31 [+1.45, +9.66] |
| DDI-V-VI | BAcc | 207 | 207 | 57.02 | 53.56 | +3.46 [-2.77, +9.95] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 35.42 | +0.00 [-11.76, +12.07] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.97 | 76.43 | +0.53 [-0.33, +1.37] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.97 | 76.43 | +0.53 [-0.33, +1.36] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.67 | 66.40 | +2.27 [+0.92, +3.64] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 0.51 | 1.27 | -0.76 [-1.77, +0.25] |
| Derm7pt | BAcc | 395 | 395 | 0.40 | 3.09 | -2.70 [-6.45, +0.00] |
| Derm7pt | Macro F1 | 395 | 395 | 0.78 | 5.15 | -4.38 [-9.13, +0.00] |
| Derm7pt | Sensitivity | 395 | 395 | 1.98 | 2.97 | -0.99 [-4.95, +1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 46.77 | 54.88 | -8.11 [-11.24, -5.24] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.82 | 91.72 | +3.10 [+2.34, +3.89] |
| SkinCon | Positive F1 | 31008 | 644 | 54.93 | 58.28 | -3.35 [-3.88, -2.81] |
| SkinCon | Specificity | 31008 | 644 | 91.16 | 92.72 | -1.56 [-1.71, -1.41] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 58.15 | 61.35 | -3.20 [-3.74, -2.66] |
| SkinCon_seen | Specificity | 24548 | 644 | 90.30 | 91.88 | -1.58 [-1.75, -1.42] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 24.71 | 26.09 | -1.38 [-3.31, +0.75] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.29 | 95.75 | -1.46 [-1.82, -1.13] |
| IU-Xray | Positive F1 | 607 | 338 | 84.54 | 85.42 | -0.88 [-3.09, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.28 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 19.31 | 12.22 | +7.08 [+5.14, +9.17] |
| DDI | Acc | 656 | 656 | 56.10 | 63.87 | -7.77 [-10.98, -4.73] |
| DDI | BAcc | 656 | 656 | 41.72 | 46.04 | -4.31 [-7.32, -1.36] |
| DDI | Sensitivity | 656 | 656 | 11.70 | 8.77 | +2.92 [-1.74, +7.55] |
| DDI-V-VI | Acc | 207 | 207 | 49.76 | 66.18 | -16.43 [-22.22, -10.63] |
| DDI-V-VI | BAcc | 207 | 207 | 36.03 | 48.17 | -12.15 [-17.67, -6.96] |
| DDI-V-VI | Sensitivity | 207 | 207 | 10.42 | 14.58 | -4.17 [-12.50, +3.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 49.90 | 53.53 | -3.63 [-5.07, -2.20] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 49.90 | 53.53 | -3.63 [-5.04, -2.20] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 23.00 | 21.87 | +1.13 [-0.97, +3.28] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.13 | 69.37 | +0.76 [-1.77, +3.29] |
| Derm7pt | BAcc | 395 | 395 | 62.84 | 55.18 | +7.66 [+2.99, +12.61] |
| Derm7pt | Macro F1 | 395 | 395 | 58.94 | 52.68 | +6.26 [+1.02, +11.81] |
| Derm7pt | Sensitivity | 395 | 395 | 50.50 | 54.46 | -3.96 [-9.90, +1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 47.00 | 53.96 | -6.95 [-9.70, -4.46] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.92 | 92.30 | +2.61 [+1.84, +3.43] |
| SkinCon | Positive F1 | 31008 | 644 | 53.45 | 52.98 | +0.47 [-0.10, +1.06] |
| SkinCon | Specificity | 31008 | 644 | 90.73 | 91.00 | -0.27 [-0.48, -0.07] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 60.11 | 62.89 | -2.78 [-3.35, -2.21] |
| SkinCon_seen | Specificity | 24548 | 644 | 91.27 | 92.78 | -1.51 [-1.68, -1.36] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 15.17 | 11.55 | +3.62 [+2.38, +4.91] |
| SkinCon_unseen | Specificity | 6460 | 644 | 88.80 | 84.59 | +4.22 [+3.47, +4.95] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 85.11 | -0.90 [-3.13, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.75 | 43.75 | +0.00 [-1.39, +1.39] |
| DDI | Acc | 656 | 656 | 65.85 | 65.24 | +0.61 [-1.68, +2.90] |
| DDI | BAcc | 656 | 656 | 63.85 | 62.68 | +1.17 [-1.56, +3.99] |
| DDI | Sensitivity | 656 | 656 | 59.65 | 57.31 | +2.34 [-2.41, +7.14] |
| DDI-V-VI | Acc | 207 | 207 | 68.60 | 63.29 | +5.31 [+1.45, +9.66] |
| DDI-V-VI | BAcc | 207 | 207 | 57.02 | 53.56 | +3.46 [-2.77, +9.95] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 35.42 | +0.00 [-11.76, +12.07] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.97 | 76.43 | +0.53 [-0.33, +1.37] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.97 | 76.43 | +0.53 [-0.33, +1.36] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.67 | 66.40 | +2.27 [+0.92, +3.64] |

## mg4_cvc_norisk_acl_v4 step=3 elapsed=0.068h · 2026-12-19T16:26:30Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.17%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,535 tokens. Mean update time was 14.91 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter baf5219d7d1ed1eedceeed519b332bbaf8f248fbe62534579301737b8ae860a7. Snapshot ac3badf27ff105b1515958c90e6a3d96ddf5ea9ac7540ccabf81c1853259e255 across 17 files. Audit dd29b9a2c48f1b5dbe97a13caa9c70b416a24f09dd00e9fc87b3ccfc3e1134a7. Signed rank receipts 007a348bcf99dd0c829500043751a0fec6a3c1317b75a62c3f8216893f0c778a.

The screened development monitor reproduced 87.86% positive F1 and 88.34% specificity on SkinCon. The checklist values were 46.01% and 91.71%. The endpoint remains step 600. The audited training log has 608 flip-eligible responses and 123 attenuated responses.

## mg4_cvc_norisk_acl_v4 step=179 elapsed=0.552h · 2026-12-19T16:55:30Z

Verified 179 optimizer updates and 45,824 sampled responses. Mean training accuracy was 75.65%, with 2 invalid traces and 1 at the token limit. The ranks generated 2,921,983 tokens. Mean update time was 9.74 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 26d78cc64c8c1012f293001de7d04ef49a9ad5ab7ed6e746a890798805e9d8f6. Adapter d833aff71ef4a765c3cb5ccd9ced80d481c74096c61ba7b90c917cb357efc6ab. Snapshot 45006261c7483bf781611a0beb1ccba0046525e870a15c366e517f5f8fd7c83b across 17 files. Audit 3339483cd24a2a2dd766a9123fd9b36ca61cbfbabe1b3fed1b43fbf98e3f1594. Signed rank receipts 19460053f2c220845b2740bdec99b6d0dc9410f5fe44de7cdfec0ecb9fa378dd.

The screened development monitor reproduced 87.14% positive F1 and 87.73% specificity on SkinCon. The checklist values were 41.45% and 93.97%. The endpoint remains step 600. The audited training log has 34,666 flip-eligible responses and 5,302 attenuated responses.

## mg4_cvc_norisk_acl_v4 step=200 elapsed=0.618h · 2026-12-19T16:59:28Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 75.82%, with 2 invalid traces and 1 at the token limit. The ranks generated 3,273,240 tokens. Mean update time was 9.70 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter dcb15d9cdd1532df65f417317bffc54478f48bb3e7ba200ff80ced0cd53da451. Snapshot aac5252b0d43cc1017063e5b8021f518bfff7b5092f9c1b9607bcbc7285de642 across 17 files. Audit 528835e7bae7bcc2537f5945ed8e1cde2fcefa6ac4c5472e9847fe1eed612ade. Signed rank receipts 9487264dde5300278838003e576bfc5b04dfe695cf75b593cdd1c6429d2ac820.

The screened development monitor reproduced 87.14% positive F1 and 87.73% specificity on SkinCon. The checklist values were 40.08% and 94.73%. The endpoint remains step 600. The audited training log has 38,821 flip-eligible responses and 5,749 attenuated responses.

## mg4_cvc_norisk_acl_v4 step=385 elapsed=1.103h · 2026-12-19T17:28:39Z

Verified 385 optimizer updates and 98,560 sampled responses. Mean training accuracy was 77.05%, with 5 invalid traces and 3 at the token limit. The ranks generated 6,361,986 tokens. Mean update time was 9.46 seconds. Highest policy allocation was 32.91 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 5822d878c38cb7535ea7cc4a2f086621e1cb0fbb2197a7bca6efdb7c96f669a0. Adapter aa59a929498e996c94f042ded4dac0abeab04156df2a7b96b199d6ff06073304. Snapshot e17bc9b6db23ed659b11ea3a87b57b5d26a045d3f2fb9d8655922fb7693f4f12 across 17 files. Audit 6d4d52c444e9d65daf78e1b2b5b62f6bde211cc474a8cb30661c2683d3e08624. Signed rank receipts bb662c3cd56a264c42d75269c105eddeb37be2af85c9ede5db4d5b6927168cbb.

The screened development monitor reproduced 86.74% positive F1 and 87.73% specificity on SkinCon. The checklist values were 40.90% and 94.51%. The endpoint remains step 600. The audited training log has 75,935 flip-eligible responses and 8,870 attenuated responses.

## mg4_cvc_norisk_acl_v4 step=400 elapsed=1.150h · 2026-12-19T17:31:30Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.09%, with 5 invalid traces and 3 at the token limit. The ranks generated 6,607,685 tokens. Mean update time was 9.43 seconds. Highest policy allocation was 32.91 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter 5f1be8a95c70232ece3c0acfed86a7a9996aed2a6aed57f72560ef4b8987bfa6. Snapshot 89dbcaad6a95edc013916539a698ef783d1f943603c28c6ae7347f0182193303 across 17 files. Audit 1fedfbbceb2baccd884849f4b7b4800a0bf34da3be4fb6de66a4531d9df9448b. Signed rank receipts c8b6392d42f5d7a921486b91502bbe4bcf9a859500c4a24b30acdb7998f8448c.

The screened development monitor reproduced 87.14% positive F1 and 87.73% specificity on SkinCon. The checklist values were 48.83% and 91.07%. The endpoint remains step 600. The audited training log has 78,942 flip-eligible responses and 9,099 attenuated responses.

## mg4_cvc_norisk_acl_v4 step=597 elapsed=1.637h · 2026-12-19T18:00:42Z

Verified 597 optimizer updates and 152,832 sampled responses. Mean training accuracy was 77.99%, with 7 invalid traces and 3 at the token limit. The ranks generated 9,851,447 tokens. Mean update time was 9.18 seconds. Highest policy allocation was 32.91 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 94859b17978811359f806522f96154c67078919f370fbc8def3b4f4908f9fdf9. Adapter a5c989ae07377b1ddd82ffada30f6dba2ed8abe1ab86427ce312cf893cc4be53. Snapshot 406c70b283bb1db312507e42ff49558f02a547bbe487ad485b61c8f0dfd408c3 across 17 files. Audit bb3e15abf6b93176c40acf153db5b8863ea8f5c7f3ecc3e89c6e21e6f2efb6a6. Signed rank receipts 7375bdd6b8a817d8f34159bec9fe0a8f775ed8b4bb84dbefe224d9870096ecd6.

The screened development monitor reproduced 87.54% positive F1 and 87.73% specificity on SkinCon. The checklist values were 47.25% and 91.50%. The endpoint remains step 600. The audited training log has 119,186 flip-eligible responses and 11,682 attenuated responses.

## mg4_cvc_norisk_acl_v4 step=600 elapsed=1.655h · 2026-12-19T18:01:51Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 77.99%, with 7 invalid traces and 3 at the token limit. The ranks generated 9,900,595 tokens. Mean update time was 9.17 seconds. Highest policy allocation was 32.91 GiB. Status COMPLETED.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 0d8098923315ea033c8e08809110507b6228b610e7819543689a94888dbb552d. Snapshot 38a836469fd7cbcbbcf367eb5f034b2bdbaac5b636c5f75c074230d9643fb312 across 13 files. Audit 469d396d497cc0b57c3d3db114ff8afaf15bb10368f3b21e88ec43d728f1440c. Signed rank receipts 6ea583da7ec187fd6453149cf0db7cf4114641e95038aaf4f05228fceef82698.

The screened development monitor reproduced 87.54% positive F1 and 87.73% specificity on SkinCon. The checklist values were 46.27% and 92.03%. The endpoint remains step 600. The audited training log has 119,794 flip-eligible responses and 11,725 attenuated responses.

## Start mg4_cvc_norisk_acl_v4 clinical evaluation · 2026-12-19T18:02:05Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_mg4_cvc_norisk_acl_v4. Adapter SHA-256 is 0d8098923315ea033c8e08809110507b6228b610e7819543689a94888dbb552d.

## Verify first answers for mg4_cvc_norisk_acl_v4 · 2026-12-19T18:16:20Z

MedGemma-4B with CausalDDx without risk produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,313 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 380 | 2.53 | 3.03 | 5.21 | 8.91 | — | — |
| Derm7pt | structured | 395 | 0 | 70.13 | 54.98 | 54.79 | 45.54 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 70.13 | 54.98 | 54.79 | 45.54 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 79.13 | — | 44.42 | — | 91.92 | 50.04 |
| Derm7pt checklist | structured | 2765 | 0 | 79.78 | — | 40.62 | — | 94.09 | 48.38 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 79.78 | — | 40.62 | — | 94.09 | 48.38 |
| SkinCon | raw | 31008 | 18 | 90.94 | — | 27.87 | — | 91.27 | 55.15 |
| SkinCon | structured | 31008 | 0 | 90.31 | — | 26.62 | — | 90.70 | 53.06 |
| SkinCon | structured-closed-retry | 31008 | 0 | 90.31 | — | 26.62 | — | 90.70 | 53.06 |
| IU-Xray | raw | 607 | 0 | 97.53 | — | 55.17 | — | 99.10 | 84.54 |
| IU-Xray | structured | 607 | 0 | 97.53 | — | 54.54 | — | 99.28 | 84.21 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.53 | — | 54.54 | — | 99.28 | 84.21 |
| MedThinkVQA | raw | 720 | 369 | 22.50 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 44.58 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 44.58 | — | — | — | — | — |
| DDI | raw | 656 | 93 | 68.29 | 50.35 | 52.77 | 12.87 | — | — |
| DDI V–VI | raw | 207 | 33 | 66.18 | 47.44 | 50.90 | 12.50 | — | — |
| DDI | structured | 656 | 0 | 69.21 | 65.92 | 63.88 | 59.06 | — | — |
| DDI V–VI | structured | 207 | 0 | 69.08 | 58.06 | 57.81 | 37.50 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 69.21 | 65.92 | 63.88 | 59.06 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 69.08 | 58.06 | 57.81 | 37.50 | — | — |
| Fitzpatrick17k | raw | 3000 | 453 | 53.67 | 53.67 | 51.77 | 20.27 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 75.73 | 75.73 | 75.46 | 65.27 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 75.73 | 75.73 | 75.46 | 65.27 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter 0d8098923315ea033c8e08809110507b6228b610e7819543689a94888dbb552d. Prediction set 71d71082ead6bf8a742d0731736b5d93f199bae5c5b21884ad41f7defae2fda6. Clinical replay 20b3af32c44519d694d673f76d1621189aa78bda6dd0ee6cd4427ee881c8425d.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 3de2970a3e86c21a772c1bdea6017fec5db7d724e583be43cb1dd68fd4226936 | 8b50b9e7cb0c6b58370c4173da22cca361559c06b8f939e8d71a467f3fecc7ef | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | c411be5054ecb45496058c49de6eb91169e3abb76c8e1112bbf6527a74eca91d | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | c85b5227734a3956a57ba1ad882df534d06723cb3ce85c191a0c069910368550 | 5dcff870dd361fc33c8ffab10cbd1bb3585ffdf1fb98814c5e3c71541670b121 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 5cd6790a3c5688b79578d2b0ecf88a380f27a2cb8c0a5d84477622c33aa815fb | 533b378f84de1aaa0042e26837ee04bd341ddfe112ce9b0dc3c87cb309957d02 | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | 7056d6ff7a0c0a8dc10c0c631fba3d24edd610e8054e406cb4978f7f18a54fe0 | 23322b1563f623eb648a1f0288b51cfa3add784cdf76b7605dfec7b4798a9f16 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | c39fd6777180dc9568404268b72f3b3b4c709416f92c0ea44bf7a9aaa22533ce | 75152bdc3713deb0e700998648627b56c201eb6354eb41daba30686d6d39871a | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | f525312a7b288cf4aa4525f5e841e2d62a1f475c47fd9ba11c4b17d780ce1183 | fbbff3f7df62dd698b8c72f1a5e888c526b8d914acb82d6696df6acadca319b0 | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Pair clinical outcomes for mg4_cvc_norisk_acl_v4 · 2026-12-19T18:16:51Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 10c8710dec29b8a9bf15d62bc19dba64d6bbfdc1dba5c5f0c3af37038a0ae563.

### mg4_cvc_acl_v4 minus mg4_cvc_norisk_acl_v4

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+25b624cc2f29b9fc57da8cdf0e6150b2f877fa4164d4f28bebd520c319be43ad. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+0d8098923315ea033c8e08809110507b6228b610e7819543689a94888dbb552d.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.13 | 70.13 | +0.00 [-3.04, +3.04] |
| Derm7pt | BAcc | 395 | 395 | 59.88 | 54.98 | +4.90 [-1.37, +11.65] |
| Derm7pt | Macro F1 | 395 | 395 | 57.24 | 54.79 | +2.45 [-3.98, +8.95] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 45.54 | +11.88 [+5.94, +18.81] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.39 | 48.38 | +4.00 [+1.83, +6.33] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.64 | 94.09 | -1.45 [-2.12, -0.83] |
| SkinCon | Positive F1 | 31008 | 644 | 49.82 | 53.06 | -3.25 [-3.70, -2.77] |
| SkinCon | Specificity | 31008 | 644 | 89.24 | 90.70 | -1.47 [-1.65, -1.29] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 60.23 | 60.28 | -0.05 [-0.43, +0.35] |
| SkinCon_seen | Specificity | 24548 | 644 | 91.47 | 91.45 | +0.02 [-0.10, +0.15] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 10.61 | 13.87 | -3.26 [-4.58, -1.90] |
| SkinCon_unseen | Specificity | 6460 | 644 | 81.17 | 88.02 | -6.86 [-7.52, -6.18] |
| IU-Xray | Positive F1 | 607 | 338 | 83.33 | 84.21 | -0.88 [-3.07, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.28 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.44 | 44.58 | -0.14 [-0.97, +0.69] |
| DDI | Acc | 656 | 656 | 68.60 | 69.21 | -0.61 [-2.44, +1.22] |
| DDI | BAcc | 656 | 656 | 64.19 | 65.92 | -1.74 [-4.07, +0.55] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 59.06 | -4.09 [-8.29, +0.00] |
| DDI-V-VI | Acc | 207 | 207 | 67.15 | 69.08 | -1.93 [-5.80, +1.93] |
| DDI-V-VI | BAcc | 207 | 207 | 55.35 | 58.06 | -2.71 [-7.40, +1.85] |
| DDI-V-VI | Sensitivity | 207 | 207 | 33.33 | 37.50 | -4.17 [-12.77, +3.92] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.53 | 75.73 | +0.80 [+0.10, +1.47] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.53 | 75.73 | +0.80 [+0.11, +1.48] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 65.20 | 65.27 | -0.07 [-1.07, +0.94] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 2.78 | 2.53 | +0.25 [+0.00, +0.76] |
| Derm7pt | BAcc | 395 | 395 | 3.23 | 3.03 | +0.20 [+0.00, +0.59] |
| Derm7pt | Macro F1 | 395 | 395 | 5.18 | 5.21 | -0.04 [-0.96, +0.93] |
| Derm7pt | Sensitivity | 395 | 395 | 9.90 | 8.91 | +0.99 [+0.00, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.38 | 50.04 | +4.34 [+2.25, +6.68] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.80 | 91.92 | -1.11 [-1.83, -0.39] |
| SkinCon | Positive F1 | 31008 | 644 | 55.46 | 55.15 | +0.31 [-0.07, +0.66] |
| SkinCon | Specificity | 31008 | 644 | 91.45 | 91.27 | +0.18 [+0.06, +0.30] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 58.73 | 58.05 | +0.68 [+0.32, +1.02] |
| SkinCon_seen | Specificity | 24548 | 644 | 90.63 | 90.23 | +0.40 [+0.27, +0.52] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 24.79 | 25.49 | -0.70 [-2.15, +0.81] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.43 | 95.02 | -0.59 [-0.87, -0.33] |
| IU-Xray | Positive F1 | 607 | 338 | 84.85 | 84.54 | +0.31 [-2.47, +3.57] |
| IU-Xray | Specificity | 607 | 338 | 98.92 | 99.10 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 22.50 | 22.50 | +0.00 [-1.11, +1.11] |
| DDI | Acc | 656 | 656 | 65.24 | 68.29 | -3.05 [-4.73, -1.52] |
| DDI | BAcc | 656 | 656 | 48.48 | 50.35 | -1.87 [-3.28, -0.46] |
| DDI | Sensitivity | 656 | 656 | 13.45 | 12.87 | +0.58 [-1.26, +2.65] |
| DDI-V-VI | Acc | 207 | 207 | 62.32 | 66.18 | -3.86 [-7.73, +0.00] |
| DDI-V-VI | BAcc | 207 | 207 | 44.93 | 47.44 | -2.52 [-6.35, +1.24] |
| DDI-V-VI | Sensitivity | 207 | 207 | 12.50 | 12.50 | +0.00 [-6.12, +5.88] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 52.93 | 53.67 | -0.73 [-1.50, +0.00] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 52.93 | 53.67 | -0.73 [-1.50, -0.00] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 21.07 | 20.27 | +0.80 [-0.26, +1.83] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.13 | 70.13 | +0.00 [-3.04, +3.04] |
| Derm7pt | BAcc | 395 | 395 | 59.88 | 54.98 | +4.90 [-1.37, +11.65] |
| Derm7pt | Macro F1 | 395 | 395 | 57.24 | 54.79 | +2.45 [-3.98, +8.95] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 45.54 | +11.88 [+5.94, +18.81] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.39 | 48.38 | +4.00 [+1.83, +6.33] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.64 | 94.09 | -1.45 [-2.12, -0.83] |
| SkinCon | Positive F1 | 31008 | 644 | 49.82 | 53.06 | -3.25 [-3.70, -2.77] |
| SkinCon | Specificity | 31008 | 644 | 89.24 | 90.70 | -1.47 [-1.65, -1.29] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 60.23 | 60.28 | -0.05 [-0.43, +0.35] |
| SkinCon_seen | Specificity | 24548 | 644 | 91.47 | 91.45 | +0.02 [-0.10, +0.15] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 10.61 | 13.87 | -3.26 [-4.58, -1.90] |
| SkinCon_unseen | Specificity | 6460 | 644 | 81.17 | 88.02 | -6.86 [-7.52, -6.18] |
| IU-Xray | Positive F1 | 607 | 338 | 83.33 | 84.21 | -0.88 [-3.07, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.28 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.44 | 44.58 | -0.14 [-0.97, +0.69] |
| DDI | Acc | 656 | 656 | 68.60 | 69.21 | -0.61 [-2.44, +1.22] |
| DDI | BAcc | 656 | 656 | 64.19 | 65.92 | -1.74 [-4.07, +0.55] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 59.06 | -4.09 [-8.29, +0.00] |
| DDI-V-VI | Acc | 207 | 207 | 67.15 | 69.08 | -1.93 [-5.80, +1.93] |
| DDI-V-VI | BAcc | 207 | 207 | 55.35 | 58.06 | -2.71 [-7.40, +1.85] |
| DDI-V-VI | Sensitivity | 207 | 207 | 33.33 | 37.50 | -4.17 [-12.77, +3.92] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.53 | 75.73 | +0.80 [+0.10, +1.47] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.53 | 75.73 | +0.80 [+0.11, +1.48] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 65.20 | 65.27 | -0.07 [-1.07, +0.94] |

## Bind first responses for ablation · 2026-12-19T18:17:15Z

The ablation analysis covers 8 policies with 395 original structured responses each. Design SHA-256 033dc579ff65a3a9f63ee9e1ebf4bc246e2b9360407b92c029da1dc36fd0ab6d. The checklist mapping was sealed as 2e1c39c8a32d2890af58d04e5a6a64fda5e1945edff8916be2d6128c765d7771.

| Policy | Updates | Adapter SHA-256 | Prediction SHA-256 |
| --- | ---: | ---: | ---: |
| mg4_cvc_acl_v4 | 600 | 25b624cc2f29b9fc57da8cdf0e6150b2f877fa4164d4f28bebd520c319be43ad | 8da03bad2c8db1a165d4ef502c1a9cad45026be75a19345d7aa12fcf56740d94 |
| mg4_cvc_noflip_acl_v4 | 600 | 6fc64416e28e7cc6987529d137aa548711204dc6c0f11f174e06926e4ab8b2d3 | a967c87c7d36ac68b40fe6ff8de320eea50391bd0296e7d751478fc4d4fc7704 |
| mg4_cvc_nogate_acl_v4 | 600 | 298caf7e284ec64ffc4efd94f33b6d03222b17a55eec366e5c9213ac23d650b3 | cb729c3af0d7d11af8d8135929e64a46d6d5aa381729f8b734c430d051754279 |
| mg4_cvc_norisk_acl_v4 | 600 | 0d8098923315ea033c8e08809110507b6228b610e7819543689a94888dbb552d | 3de2970a3e86c21a772c1bdea6017fec5db7d724e583be43cb1dd68fd4226936 |
| q9_cvc_acl_v4 | 600 | e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77 | aea1157f7b42342f73f860e2336ddd2527c1dca098a2202132cf55c6e6c3b961 |
| q9_cvc_noflip_acl_v4 | 600 | bd763e10d830ed940db45d80c220cc4ccf124d3065a8989befadd2f0b5a266e9 | a2ea41cfd10b0b11b98aa13ba9f4b24b4386b991337c6ef009169a2f1d29d372 |
| q9_cvc_nogate_acl_v4 | 600 | e75b3478dddc78934ac7b040e3e68573ebc63b3db18e191125f6fead14aff388 | d4782082e00b72f5b1c64092b41b83d3ad2a316099c4f66580d99b33e1c86968 |
| q9_cvc_norisk_acl_v4 | 600 | bd46188ea6a72c8ec67749b81b59868badc9ffe6a807435c5effbc8f675fdeac | 272f30ae8b2eef524071ad1f3c7b8f91a535efd30784d98e24127b08d607b4b2 |

## Estimate symmetric component effects on fixed answers · 2026-12-19T18:17:58Z

This section reports symmetric component effects on 395 fixed lesion queries per policy. We verified 8 registered paired contrasts using 10,000 class-stratified lesion draws and reproduced every estimate in a second CPU pass with a different thread count. We retain the 600-update method at both weights 0.25. The summary SHA-256 is 46eb437067ecee994155cdfed2d95e2c15c8398d0199a87437ec547a13846bcd.

All entries use percentages and differences in percentage points unless stated otherwise. Negative differences favor the right side for accuracy and precision. A lower positive hallucination rate is preferable. Larger flip rates measure greater sensitivity to the specified edit. They need not imply better diagnosis. Brackets give pointwise 95% percentile intervals and a dash marks an undefined quantity. The [registered analysis](TASK-013_faith_protocol.md) fixes every comparison and attribution rule. These intervals quantify case sampling at fixed policy and seed. Historical outcomes informed the questions asked here.

### Structured first responses

The detailed clinical tables above retain all protocols and all measured endpoints. Here is the compact paired comparison. Sensitivity is melanoma recall on Derm7pt and malignancy recall in DDI V–VI.

| Policy | Derm7pt BAcc | Sensitivity | Checklist F1 | Checklist Spec. | SkinCon F1 | Unseen F1 | SkinCon Spec. | DDI BAcc | V–VI Sens. | MedThink Acc |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cvc_acl_v4 | 59.88 | 57.43 | 52.39 | 92.64 | 49.82 | 10.61 | 89.24 | 64.19 | 33.33 | 44.44 |
| mg4_cvc_noflip_acl_v4 | 62.84 | 50.50 | 47.00 | 94.92 | 53.45 | 15.17 | 90.73 | 63.85 | 35.42 | 43.75 |
| mg4_cvc_nogate_acl_v4 | 55.18 | 54.46 | 53.96 | 92.30 | 52.98 | 11.55 | 91.00 | 62.68 | 35.42 | 43.75 |
| mg4_cvc_norisk_acl_v4 | 54.98 | 45.54 | 48.38 | 94.09 | 53.06 | 13.87 | 90.70 | 65.92 | 37.50 | 44.58 |


| Left | Right | Derm7pt BAcc | Sensitivity | Checklist F1 | Checklist Spec. | SkinCon F1 | Unseen F1 | SkinCon Spec. | DDI BAcc | V–VI Sens. | MedThink Acc |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cvc_acl_v4 | mg4_cvc_noflip_acl_v4 | -2.95 [-7.36, 0.96] | 6.93 [1.98, 12.87] | 5.38 [3.04, 7.91] | -2.27 [-3.18, -1.42] | -3.63 [-4.15, -3.13] | -4.57 [-5.81, -3.29] | -1.50 [-1.69, -1.30] | 0.34 [-2.68, 3.33] | -2.08 [-13.04, 8.89] | 0.69 [-0.83, 2.22] |
| mg4_cvc_acl_v4 | mg4_cvc_nogate_acl_v4 | 4.70 [1.32, 8.72] | 2.97 [-0.99, 7.92] | -1.57 [-3.15, -0.09] | 0.34 [-0.25, 0.96] | -3.16 [-3.62, -2.70] | -0.94 [-1.70, -0.13] | -1.77 [-1.93, -1.61] | 1.51 [-1.15, 4.14] | -2.08 [-11.36, 7.14] | 0.69 [-0.83, 2.22] |
| mg4_cvc_noflip_acl_v4 | mg4_cvc_nogate_acl_v4 | 7.66 [2.99, 12.61] | -3.96 [-9.90, 1.98] | -6.95 [-9.70, -4.46] | 2.61 [1.84, 3.43] | 0.47 [-0.10, 1.06] | 3.62 [2.38, 4.91] | -0.27 [-0.48, -0.07] | 1.17 [-1.56, 3.99] | 0.00 [-11.76, 12.07] | 0.00 [-1.39, 1.39] |
| mg4_cvc_acl_v4 | mg4_cvc_norisk_acl_v4 | 4.90 [-1.37, 11.65] | 11.88 [5.94, 18.81] | 4.00 [1.83, 6.33] | -1.45 [-2.12, -0.83] | -3.25 [-3.70, -2.77] | -3.26 [-4.58, -1.90] | -1.47 [-1.65, -1.29] | -1.74 [-4.07, 0.55] | -4.17 [-12.77, 3.92] | -0.14 [-0.97, 0.69] |


The full policy minus the no-flip policy estimates the flip contrast. Subtracting the policy without gate and flip from the policy without flip isolates the gate at zero flip. Full minus the policy without risk tests the malignant false-negative penalty. The full versus joint removal comparison combines two changes. These are fixed-seed estimates. Signs and intervals can differ between architectures.

### Atomic claim precision

Each matched observation is one occurrence. A present contradiction is an annotated absence among generated present claims. Claims outside the seven checklist criteria remain outside the precision denominator. Missing observations do not imply true absence. The distinct analysis removes repeated occurrences of the same sign.

| Policy | Lesions | Matched | Present | Absent | All % | Present % | Absent % | Pos. hallucination % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cvc_acl_v4 | 395 | 1042 | 211 | 831 | 85.70 [83.48, 87.82] | 71.09 [64.43, 77.40] | 89.41 [87.10, 91.62] | 28.91 [22.60, 35.57] |
| mg4_cvc_noflip_acl_v4 | 395 | 1185 | 173 | 1012 | 83.54 [81.35, 85.74] | 75.14 [68.36, 81.61] | 84.98 [82.67, 87.25] | 24.86 [18.39, 31.64] |
| mg4_cvc_nogate_acl_v4 | 395 | 799 | 68 | 731 | 89.11 [86.73, 91.38] | 64.71 [52.27, 76.56] | 91.38 [89.10, 93.53] | 35.29 [23.44, 47.73] |
| mg4_cvc_norisk_acl_v4 | 395 | 1177 | 187 | 990 | 83.60 [81.36, 85.71] | 73.26 [66.46, 79.79] | 85.56 [83.25, 87.81] | 26.74 [20.21, 33.54] |
| q9_cvc_acl_v4 | 395 | 1185 | 104 | 1081 | 86.33 [84.47, 88.10] | 67.31 [58.18, 75.96] | 88.16 [86.41, 89.88] | 32.69 [24.04, 41.82] |
| q9_cvc_noflip_acl_v4 | 395 | 1185 | 99 | 1086 | 86.24 [84.47, 88.02] | 67.68 [58.51, 76.53] | 87.94 [86.20, 89.66] | 32.32 [23.47, 41.49] |
| q9_cvc_nogate_acl_v4 | 395 | 1185 | 101 | 1084 | 86.58 [84.81, 88.27] | 69.31 [60.19, 78.12] | 88.19 [86.49, 89.87] | 30.69 [21.88, 39.81] |
| q9_cvc_norisk_acl_v4 | 395 | 1185 | 91 | 1094 | 86.58 [84.81, 88.27] | 71.43 [61.90, 80.41] | 87.84 [86.13, 89.55] | 28.57 [19.59, 38.10] |


| Policy | Tags | Signed | Exact | Name phrase | Body only | Ambiguous | Unmapped | Malformed | Repeated | Conflict | Distinct % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cvc_acl_v4 | 1185 | 1185 | 1042 | 0 | 0 | 0 | 143 | 0 | 1 | 0 | 85.69 [83.46, 87.81] |
| mg4_cvc_noflip_acl_v4 | 1185 | 1185 | 1185 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 83.54 [81.35, 85.74] |
| mg4_cvc_nogate_acl_v4 | 1185 | 1185 | 799 | 0 | 0 | 0 | 386 | 0 | 0 | 0 | 89.11 [86.73, 91.38] |
| mg4_cvc_norisk_acl_v4 | 1185 | 1185 | 1177 | 0 | 0 | 0 | 8 | 0 | 0 | 0 | 83.60 [81.36, 85.71] |
| q9_cvc_acl_v4 | 1185 | 1185 | 1185 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 86.33 [84.47, 88.10] |
| q9_cvc_noflip_acl_v4 | 1185 | 1185 | 1185 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 86.24 [84.47, 88.02] |
| q9_cvc_nogate_acl_v4 | 1185 | 1185 | 1185 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 86.58 [84.81, 88.27] |
| q9_cvc_norisk_acl_v4 | 1185 | 1185 | 1185 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 86.58 [84.81, 88.27] |


| Left | Right | Claim count change | Precision | Present | Absent | Pos. hallucination | Common lesion mean |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cvc_acl_v4 | mg4_cvc_noflip_acl_v4 | -143.00 [-161.00, -125.00] | 2.16 [0.50, 3.82] | -4.05 [-8.74, 0.51] | 4.43 [3.09, 5.84] | 4.05 [-0.51, 8.74] | 3.33 [1.73, 4.98] |
| mg4_cvc_acl_v4 | mg4_cvc_nogate_acl_v4 | 243.00 [225.00, 261.00] | -3.41 [-4.99, -1.84] | 6.38 [-3.34, 16.03] | -1.97 [-3.18, -0.80] | -6.38 [-16.03, 3.34] | -2.49 [-4.01, -1.01] |
| mg4_cvc_noflip_acl_v4 | mg4_cvc_nogate_acl_v4 | 386.00 [380.00, 391.00] | -5.57 [-7.32, -3.85] | 10.44 [0.93, 19.87] | -6.40 [-8.04, -4.81] | -10.44 [-19.87, -0.93] | -5.82 [-7.51, -4.14] |
| mg4_cvc_acl_v4 | mg4_cvc_norisk_acl_v4 | -135.00 [-152.00, -118.00] | 2.10 [0.62, 3.61] | -2.17 [-6.21, 1.96] | 3.85 [2.59, 5.20] | 2.17 [-1.96, 6.21] | 3.21 [1.77, 4.73] |
| q9_cvc_acl_v4 | q9_cvc_noflip_acl_v4 | 0.00 [0.00, 0.00] | 0.08 [-0.51, 0.68] | -0.37 [-4.32, 3.52] | 0.22 [-0.11, 0.60] | 0.37 [-3.52, 4.32] | 0.08 [-0.51, 0.68] |
| q9_cvc_acl_v4 | q9_cvc_nogate_acl_v4 | 0.00 [0.00, 0.00] | -0.25 [-1.01, 0.42] | -2.00 [-6.72, 2.52] | -0.03 [-0.49, 0.42] | 2.00 [-2.52, 6.72] | -0.25 [-1.01, 0.42] |
| q9_cvc_noflip_acl_v4 | q9_cvc_nogate_acl_v4 | 0.00 [0.00, 0.00] | -0.34 [-1.01, 0.34] | -1.63 [-6.15, 2.68] | -0.25 [-0.69, 0.15] | 1.63 [-2.68, 6.15] | -0.34 [-1.01, 0.34] |
| q9_cvc_acl_v4 | q9_cvc_norisk_acl_v4 | 0.00 [0.00, 0.00] | -0.25 [-0.93, 0.34] | -4.12 [-8.56, -0.24] | 0.32 [-0.08, 0.75] | 4.12 [0.24, 8.56] | -0.25 [-0.93, 0.34] |


### Same lesion and same criterion

Each shared opportunity requires an unambiguous sign from both policies. Gains count cases where only the left policy states the correct sign. Losses count the reverse. Each row partitions 2,765 annotated lesion–criterion pairs. Exclusives and conflicts affect coverage, so these conditional differences can disagree with the pooled occurrence estimates. The positive and negative columns condition on released annotation status, independent of generated sign.

| Left | Right | Shared | Positive | Negative | Left only | Right only | Neither | Both correct | Both wrong | Gains | Losses |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cvc_acl_v4 | mg4_cvc_noflip_acl_v4 | 1034 | 237 | 797 | 7 | 151 | 1573 | 850 | 123 | 35 | 26 |
| mg4_cvc_acl_v4 | mg4_cvc_nogate_acl_v4 | 799 | 107 | 692 | 242 | 0 | 1724 | 705 | 83 | 4 | 7 |
| mg4_cvc_noflip_acl_v4 | mg4_cvc_nogate_acl_v4 | 799 | 107 | 692 | 386 | 0 | 1580 | 704 | 79 | 8 | 8 |
| mg4_cvc_acl_v4 | mg4_cvc_norisk_acl_v4 | 1033 | 237 | 796 | 8 | 144 | 1580 | 853 | 129 | 31 | 20 |
| q9_cvc_acl_v4 | q9_cvc_noflip_acl_v4 | 1185 | 198 | 987 | 0 | 0 | 1580 | 1016 | 156 | 7 | 6 |
| q9_cvc_acl_v4 | q9_cvc_nogate_acl_v4 | 1185 | 198 | 987 | 0 | 0 | 1580 | 1014 | 150 | 9 | 12 |
| q9_cvc_noflip_acl_v4 | q9_cvc_nogate_acl_v4 | 1185 | 198 | 987 | 0 | 0 | 1580 | 1015 | 152 | 7 | 11 |
| q9_cvc_acl_v4 | q9_cvc_norisk_acl_v4 | 1185 | 198 | 987 | 0 | 0 | 1580 | 1016 | 152 | 7 | 10 |


| Left | Right | Shared precision | Positive sensitivity | Negative specificity |
| --- | --- | ---: | ---: | ---: |
| mg4_cvc_acl_v4 | mg4_cvc_noflip_acl_v4 | 0.87 [-0.58, 2.36] | 14.35 [10.00, 19.12] | -3.14 [-4.41, -2.01] |
| mg4_cvc_acl_v4 | mg4_cvc_nogate_acl_v4 | -0.38 [-1.24, 0.38] | 0.00 [-3.67, 3.74] | -0.43 [-1.17, 0.29] |
| mg4_cvc_noflip_acl_v4 | mg4_cvc_nogate_acl_v4 | 0.00 [-0.99, 1.00] | -6.54 [-12.15, -1.71] | 1.01 [0.30, 1.83] |
| mg4_cvc_acl_v4 | mg4_cvc_norisk_acl_v4 | 1.06 [-0.29, 2.40] | 12.24 [8.23, 16.60] | -2.26 [-3.34, -1.25] |
| q9_cvc_acl_v4 | q9_cvc_noflip_acl_v4 | 0.08 [-0.51, 0.68] | 1.52 [-0.51, 3.85] | -0.20 [-0.79, 0.31] |
| q9_cvc_acl_v4 | q9_cvc_nogate_acl_v4 | -0.25 [-1.01, 0.42] | 0.00 [-2.75, 2.76] | -0.30 [-0.99, 0.31] |
| q9_cvc_noflip_acl_v4 | q9_cvc_nogate_acl_v4 | -0.34 [-1.01, 0.34] | -1.52 [-4.21, 1.02] | -0.10 [-0.71, 0.51] |
| q9_cvc_acl_v4 | q9_cvc_norisk_acl_v4 | -0.25 [-0.93, 0.34] | 2.53 [0.00, 5.29] | -0.81 [-1.41, -0.30] |


### SHA-256 receipts

| Item | SHA-256 |
| --- | --- |
| design | 033dc579ff65a3a9f63ee9e1ebf4bc246e2b9360407b92c029da1dc36fd0ab6d |
| mapping | 2e1c39c8a32d2890af58d04e5a6a64fda5e1945edff8916be2d6128c765d7771 |
| summary | 46eb437067ecee994155cdfed2d95e2c15c8398d0199a87437ec547a13846bcd |
| guard design | 79584b6372ce9cb01b9da44ae5e05e135c29f3f7065d727b4db8d03af3871dd9 |
| guard score | 0307ac2cc1e63161ec40db18a621ed901d63a4466a597abcb913b1e3f666620a |
| guard verify | 741ac437a9561b097beebe9d56ab7d4201ee731bee4206d0adc576ace9972a4e |

## Compare matched component effects across the two fitted models · 2026-12-19T18:20:23Z

Across the 52 clinical comparisons, both backbones showed adjusted evidence in the positive direction for 0 comparisons and in the negative direction for 3. The signs differed among 2 comparisons with adjusted evidence in both. Qwen alone met the threshold in 2, MedGemma alone in 11, and neither met it in 34. A test passing on only one model does not establish that its effect differs from the other model. Both models are fixed at one common training seed.

### Evidence after correction in both backbones

| Component | Panel | Metric | Qwen | MedGemma | Adjusted evidence |
| --- | --- | --- | ---: | ---: | ---: |
| Flip | SkinCon | Neg. Spec. | +0.24 [+0.15, +0.32] | -1.50 [-1.69, -1.30] | Opposite |
| Gating and flip | SkinCon | Pos F1 | -0.94 [-1.33, -0.54] | -3.16 [-3.61, -2.70] | Both negative |
| Gating and flip | SkinCon | Neg. Spec. | -0.42 [-0.51, -0.33] | -1.77 [-1.93, -1.60] | Both negative |
| Clinical risk | Derm7pt_findings | Neg. Spec. | -1.21 [-1.77, -0.67] | -1.45 [-2.10, -0.82] | Both negative |
| Clinical risk | SkinCon | Neg. Spec. | +0.27 [+0.19, +0.35] | -1.47 [-1.65, -1.30] | Opposite |

### Matched effects on the 13 clinical columns

Flip compares the full method with the flip reward removed. Gating and flip compares the full method with both terms disabled. Gating without flip compares the two policies without a flip reward, with gating first. Clinical risk compares the full method with its malignant false-negative cost removed. The first two effect columns are these within-backbone differences in percentage points. The third subtracts the MedGemma difference from the Qwen difference on the same cases. We use structured first responses and retain invalid answers as errors.

Each estimate has a pointwise 95% interval. The same 10,000 draws are shared across all eight policies within each endpoint. The original and joint comparisons agree before rounding on all point estimates. Sampling frequencies and direct selection of the original observations yielded identical results. The 52 differences between backbones are descriptive. The final column refers to the two within-backbone exchange tests after correcting all 104 p-values. An unresolved test provides no evidence for equivalence.

| Component | Panel | Metric | N | Groups | Qwen [95% CI] | MedGemma [95% CI] | Qwen minus MedGemma [95% CI] | Adjusted evidence |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Flip | Derm7pt | BAcc | 395 | 395 | +2.41 [+0.00, +5.00] | -2.95 [-7.44, +1.03] | +5.36 [+0.79, +10.27] | Neither |
| Flip | Derm7pt | Mel. Sens. | 395 | 395 | +0.00 [+0.00, +0.00] | +6.93 [+1.98, +12.87] | -6.93 [-12.87, -1.98] | Neither |
| Flip | Derm7pt_findings | Pos F1 | 2765 | 395 | +0.88 [-0.35, +2.09] | +5.38 [+3.08, +7.89] | -4.51 [-7.22, -1.97] | MedGemma only |
| Flip | Derm7pt_findings | Neg. Spec. | 2765 | 395 | +0.39 [-0.05, +0.83] | -2.27 [-3.16, -1.42] | +2.66 [+1.76, +3.59] | MedGemma only |
| Flip | SkinCon | Pos F1 | 31008 | 644 | +0.63 [+0.25, +1.02] | -3.63 [-4.15, -3.12] | +4.26 [+3.61, +4.92] | MedGemma only |
| Flip | SkinCon_unseen | Pos F1 | 6460 | 644 | -0.82 [-2.74, +0.79] | -4.57 [-5.82, -3.33] | +3.75 [+1.45, +5.85] | MedGemma only |
| Flip | SkinCon | Neg. Spec. | 31008 | 644 | +0.24 [+0.15, +0.32] | -1.50 [-1.69, -1.30] | +1.73 [+1.53, +1.95] | Opposite |
| Flip | DDI | BAcc | 656 | 656 | -0.14 [-1.93, +1.51] | +0.34 [-2.65, +3.35] | -0.48 [-3.82, +2.72] | Neither |
| Flip | DDI-V-VI | Mal. Sens. | 207 | 207 | -4.17 [-10.64, +0.00] | -2.08 [-12.77, +8.93] | -2.08 [-13.04, +8.70] | Neither |
| Flip | Fitzpatrick17k | BAcc | 3000 | 3000 | +0.13 [-0.57, +0.86] | -0.43 [-1.28, +0.42] | +0.57 [-0.54, +1.69] | Neither |
| Flip | MedThinkVQA | Acc | 720 | 720 | +1.11 [-0.14, +2.36] | +0.69 [-0.69, +2.09] | +0.42 [-1.53, +2.36] | Neither |
| Flip | IU-Xray | Pos F1 | 607 | 338 | +0.00 [+0.00, +0.00] | -0.88 [-3.05, +0.00] | +0.88 [+0.00, +3.05] | Neither |
| Flip | IU-Xray | Neg. Spec. | 607 | 338 | +0.00 [+0.00, +0.00] | -0.18 [-0.55, +0.00] | +0.18 [+0.00, +0.55] | Neither |
| Gating and flip | Derm7pt | BAcc | 395 | 395 | +3.97 [+0.49, +7.39] | +4.70 [+1.23, +8.76] | -0.74 [-5.76, +4.08] | Neither |
| Gating and flip | Derm7pt | Mel. Sens. | 395 | 395 | +3.96 [+0.99, +7.92] | +2.97 [-0.99, +7.92] | +0.99 [-4.95, +6.93] | Neither |
| Gating and flip | Derm7pt_findings | Pos F1 | 2765 | 395 | +1.54 [-0.32, +3.37] | -1.57 [-3.12, -0.09] | +3.11 [+0.77, +5.48] | Neither |
| Gating and flip | Derm7pt_findings | Neg. Spec. | 2765 | 395 | +0.19 [-0.49, +0.85] | +0.34 [-0.25, +0.95] | -0.15 [-1.08, +0.76] | Neither |
| Gating and flip | SkinCon | Pos F1 | 31008 | 644 | -0.94 [-1.33, -0.54] | -3.16 [-3.61, -2.70] | +2.22 [+1.63, +2.81] | Both negative |
| Gating and flip | SkinCon_unseen | Pos F1 | 6460 | 644 | +0.51 [-1.47, +2.82] | -0.94 [-1.70, -0.12] | +1.46 [-0.61, +3.80] | Neither |
| Gating and flip | SkinCon | Neg. Spec. | 31008 | 644 | -0.42 [-0.51, -0.33] | -1.77 [-1.93, -1.60] | +1.35 [+1.17, +1.54] | Both negative |
| Gating and flip | DDI | BAcc | 656 | 656 | +0.79 [-1.52, +3.04] | +1.51 [-1.16, +4.16] | -0.72 [-4.25, +2.80] | Neither |
| Gating and flip | DDI-V-VI | Mal. Sens. | 207 | 207 | -4.17 [-12.77, +3.85] | -2.08 [-11.37, +7.14] | -2.08 [-13.16, +8.57] | Neither |
| Gating and flip | Fitzpatrick17k | BAcc | 3000 | 3000 | +0.13 [-0.59, +0.88] | +0.10 [-0.73, +0.95] | +0.03 [-1.06, +1.15] | Neither |
| Gating and flip | MedThinkVQA | Acc | 720 | 720 | +0.97 [-0.28, +2.22] | +0.69 [-0.83, +2.09] | +0.28 [-1.67, +2.22] | Neither |
| Gating and flip | IU-Xray | Pos F1 | 607 | 338 | +0.00 [+0.00, +0.00] | -1.77 [-4.76, +0.00] | +1.77 [+0.00, +4.76] | Neither |
| Gating and flip | IU-Xray | Neg. Spec. | 607 | 338 | +0.00 [+0.00, +0.00] | -0.36 [-0.91, +0.00] | +0.36 [+0.00, +0.91] | Neither |
| Gating without flip | Derm7pt | BAcc | 395 | 395 | +1.56 [-1.41, +4.31] | +7.66 [+3.03, +12.66] | -6.10 [-11.59, -0.71] | Neither |
| Gating without flip | Derm7pt | Mel. Sens. | 395 | 395 | +3.96 [+0.99, +7.92] | -3.96 [-9.90, +1.98] | +7.92 [+0.99, +14.85] | Neither |
| Gating without flip | Derm7pt_findings | Pos F1 | 2765 | 395 | +0.66 [-1.21, +2.47] | -6.95 [-9.70, -4.46] | +7.62 [+4.45, +11.10] | MedGemma only |
| Gating without flip | Derm7pt_findings | Neg. Spec. | 2765 | 395 | -0.19 [-0.88, +0.47] | +2.61 [+1.84, +3.42] | -2.81 [-3.85, -1.80] | MedGemma only |
| Gating without flip | SkinCon | Pos F1 | 31008 | 644 | -1.57 [-2.06, -1.08] | +0.47 [-0.10, +1.05] | -2.04 [-2.76, -1.31] | Qwen only |
| Gating without flip | SkinCon_unseen | Pos F1 | 6460 | 644 | +1.34 [-1.24, +4.25] | +3.62 [+2.38, +4.93] | -2.29 [-5.05, +0.75] | MedGemma only |
| Gating without flip | SkinCon | Neg. Spec. | 31008 | 644 | -0.66 [-0.76, -0.55] | -0.27 [-0.48, -0.07] | -0.38 [-0.61, -0.16] | Qwen only |
| Gating without flip | DDI | BAcc | 656 | 656 | +0.93 [-1.26, +3.11] | +1.17 [-1.54, +3.94] | -0.24 [-3.34, +2.94] | Neither |
| Gating without flip | DDI-V-VI | Mal. Sens. | 207 | 207 | +0.00 [-8.33, +8.33] | +0.00 [-11.63, +11.76] | +0.00 [-11.63, +11.63] | Neither |
| Gating without flip | Fitzpatrick17k | BAcc | 3000 | 3000 | +0.00 [-0.71, +0.74] | +0.53 [-0.32, +1.36] | -0.53 [-1.61, +0.60] | Neither |
| Gating without flip | MedThinkVQA | Acc | 720 | 720 | -0.14 [-0.69, +0.28] | +0.00 [-1.39, +1.25] | -0.14 [-1.53, +1.25] | Neither |
| Gating without flip | IU-Xray | Pos F1 | 607 | 338 | +0.00 [+0.00, +0.00] | -0.90 [-3.16, +0.00] | +0.90 [+0.00, +3.16] | Neither |
| Gating without flip | IU-Xray | Neg. Spec. | 607 | 338 | +0.00 [+0.00, +0.00] | -0.18 [-0.55, +0.00] | +0.18 [+0.00, +0.55] | Neither |
| Clinical risk | Derm7pt | BAcc | 395 | 395 | -1.04 [-5.02, +2.26] | +4.90 [-1.52, +11.62] | -5.94 [-12.67, +0.41] | Neither |
| Clinical risk | Derm7pt | Mel. Sens. | 395 | 395 | +1.98 [-1.98, +5.94] | +11.88 [+5.94, +18.81] | -9.90 [-17.82, -1.98] | MedGemma only |
| Clinical risk | Derm7pt_findings | Pos F1 | 2765 | 395 | +1.24 [-0.28, +2.80] | +4.00 [+1.87, +6.37] | -2.76 [-5.69, -0.03] | MedGemma only |
| Clinical risk | Derm7pt_findings | Neg. Spec. | 2765 | 395 | -1.21 [-1.77, -0.67] | -1.45 [-2.10, -0.82] | +0.24 [-0.54, +1.04] | Both negative |
| Clinical risk | SkinCon | Pos F1 | 31008 | 644 | +0.61 [+0.24, +1.00] | -3.25 [-3.71, -2.79] | +3.86 [+3.28, +4.45] | MedGemma only |
| Clinical risk | SkinCon_unseen | Pos F1 | 6460 | 644 | -1.61 [-3.77, +0.17] | -3.26 [-4.61, -1.91] | +1.65 [-0.87, +3.91] | MedGemma only |
| Clinical risk | SkinCon | Neg. Spec. | 31008 | 644 | +0.27 [+0.19, +0.35] | -1.47 [-1.65, -1.30] | +1.74 [+1.56, +1.93] | Opposite |
| Clinical risk | DDI | BAcc | 656 | 656 | +1.70 [-0.00, +3.31] | -1.74 [-4.05, +0.52] | +3.44 [+0.57, +6.23] | Neither |
| Clinical risk | DDI-V-VI | Mal. Sens. | 207 | 207 | -2.08 [-6.98, +0.00] | -4.17 [-12.77, +3.77] | +2.08 [-6.67, +11.54] | Neither |
| Clinical risk | Fitzpatrick17k | BAcc | 3000 | 3000 | -0.43 [-1.07, +0.20] | +0.80 [+0.12, +1.51] | -1.23 [-2.19, -0.31] | Neither |
| Clinical risk | MedThinkVQA | Acc | 720 | 720 | +0.14 [-0.97, +1.25] | -0.14 [-0.97, +0.69] | +0.28 [-1.11, +1.81] | Neither |
| Clinical risk | IU-Xray | Pos F1 | 607 | 338 | +0.00 [+0.00, +0.00] | -0.88 [-3.05, +0.00] | +0.88 [+0.00, +3.05] | Neither |
| Clinical risk | IU-Xray | Neg. Spec. | 607 | 338 | +0.00 [+0.00, +0.00] | -0.18 [-0.55, +0.00] | +0.18 [+0.00, +0.55] | Neither |

### Whole-unit exchanges

The rates in the first and second columns are percentages. Active counts units that can change a score contribution under a swap. MC denotes Monte Carlo. Tail counts include ties. For Monte Carlo we add one to the displayed tail and draw counts when calculating p. Holm adjustment uses a single family of 104 tests. The multiplicity adjustment affects the test decisions only. Its validity assumes exchangeability within the original analysis units under each sharp null. One fitted model per condition limits the inference to these policies.

| Component | Panel | Metric | Family | First | Second | Active | Method | Tail | Draws | p | Holm p |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Flip | Derm7pt | BAcc | Qwen | 60.730 | 58.321 | 12 | Exact | 428 | 4096 | 0.104492188 | 1 |
| Flip | Derm7pt | BAcc | MedGemma | 59.883 | 62.838 | 22 | MC | 20808 | 99999 | 0.20809 | 1 |
| Flip | Derm7pt | Mel. Sens. | Qwen | 62.376 | 62.376 | 0 | Exact | 1 | 1 | 1 | 1 |
| Flip | Derm7pt | Mel. Sens. | MedGemma | 57.426 | 50.495 | 9 | Exact | 20 | 512 | 0.0390625 | 1 |
| Flip | Derm7pt_findings | Pos F1 | Qwen | 57.751 | 56.876 | 45 | MC | 16282 | 99999 | 0.16283 | 1 |
| Flip | Derm7pt_findings | Pos F1 | MedGemma | 52.385 | 47.003 | 95 | MC | 1 | 99999 | 2e-05 | 0.0017 |
| Flip | Derm7pt_findings | Neg. Spec. | Qwen | 93.417 | 93.030 | 22 | MC | 13323 | 99999 | 0.13324 | 1 |
| Flip | Derm7pt_findings | Neg. Spec. | MedGemma | 92.643 | 94.918 | 56 | MC | 0 | 99999 | 1e-05 | 0.00104 |
| Flip | SkinCon | Pos F1 | Qwen | 62.851 | 62.224 | 150 | MC | 129 | 99999 | 0.0013 | 0.1053 |
| Flip | SkinCon | Pos F1 | MedGemma | 49.817 | 53.450 | 429 | MC | 0 | 99999 | 1e-05 | 0.00104 |
| Flip | SkinCon_unseen | Pos F1 | Qwen | 29.008 | 29.829 | 19 | MC | 42266 | 99999 | 0.42267 | 1 |
| Flip | SkinCon_unseen | Pos F1 | MedGemma | 10.607 | 15.174 | 391 | MC | 0 | 99999 | 1e-05 | 0.00104 |
| Flip | SkinCon | Neg. Spec. | Qwen | 94.359 | 94.121 | 132 | MC | 0 | 99999 | 1e-05 | 0.00104 |
| Flip | SkinCon | Neg. Spec. | MedGemma | 89.235 | 90.732 | 416 | MC | 0 | 99999 | 1e-05 | 0.00104 |
| Flip | DDI | BAcc | Qwen | 64.949 | 65.088 | 30 | MC | 91239 | 99999 | 0.9124 | 1 |
| Flip | DDI | BAcc | MedGemma | 64.186 | 63.845 | 70 | MC | 84513 | 99999 | 0.84514 | 1 |
| Flip | DDI-V-VI | Mal. Sens. | Qwen | 50.000 | 54.167 | 2 | Exact | 2 | 4 | 0.5 | 1 |
| Flip | DDI-V-VI | Mal. Sens. | MedGemma | 33.333 | 35.417 | 7 | Exact | 128 | 128 | 1 | 1 |
| Flip | Fitzpatrick17k | BAcc | Qwen | 78.267 | 78.133 | 118 | MC | 78438 | 99999 | 0.78439 | 1 |
| Flip | Fitzpatrick17k | BAcc | MedGemma | 76.533 | 76.967 | 171 | MC | 36012 | 99999 | 0.36013 | 1 |
| Flip | MedThinkVQA | Acc | Qwen | 45.139 | 44.028 | 22 | MC | 13262 | 99999 | 0.13263 | 1 |
| Flip | MedThinkVQA | Acc | MedGemma | 44.444 | 43.750 | 29 | MC | 45901 | 99999 | 0.45902 | 1 |
| Flip | IU-Xray | Pos F1 | Qwen | 86.022 | 86.022 | 0 | Exact | 1 | 1 | 1 | 1 |
| Flip | IU-Xray | Pos F1 | MedGemma | 83.333 | 84.211 | 1 | Exact | 2 | 2 | 1 | 1 |
| Flip | IU-Xray | Neg. Spec. | Qwen | 99.640 | 99.640 | 0 | Exact | 1 | 1 | 1 | 1 |
| Flip | IU-Xray | Neg. Spec. | MedGemma | 99.101 | 99.281 | 1 | Exact | 2 | 2 | 1 | 1 |
| Gating and flip | Derm7pt | BAcc | Qwen | 60.730 | 56.765 | 19 | MC | 3256 | 99999 | 0.03257 | 1 |
| Gating and flip | Derm7pt | BAcc | MedGemma | 59.883 | 55.179 | 17 | Exact | 1910 | 131072 | 0.0145721436 | 1 |
| Gating and flip | Derm7pt | Mel. Sens. | Qwen | 62.376 | 58.416 | 4 | Exact | 2 | 16 | 0.125 | 1 |
| Gating and flip | Derm7pt | Mel. Sens. | MedGemma | 57.426 | 54.455 | 5 | Exact | 12 | 32 | 0.375 | 1 |
| Gating and flip | Derm7pt_findings | Pos F1 | Qwen | 57.751 | 56.213 | 83 | MC | 11626 | 99999 | 0.11627 | 1 |
| Gating and flip | Derm7pt_findings | Pos F1 | MedGemma | 52.385 | 53.957 | 68 | MC | 4169 | 99999 | 0.0417 | 1 |
| Gating and flip | Derm7pt_findings | Neg. Spec. | Qwen | 93.417 | 93.224 | 42 | MC | 66509 | 99999 | 0.6651 | 1 |
| Gating and flip | Derm7pt_findings | Neg. Spec. | MedGemma | 92.643 | 92.304 | 41 | MC | 34934 | 99999 | 0.34935 | 1 |
| Gating and flip | SkinCon | Pos F1 | Qwen | 62.851 | 63.791 | 183 | MC | 0 | 99999 | 1e-05 | 0.00104 |
| Gating and flip | SkinCon | Pos F1 | MedGemma | 49.817 | 52.979 | 399 | MC | 0 | 99999 | 1e-05 | 0.00104 |
| Gating and flip | SkinCon_unseen | Pos F1 | Qwen | 29.008 | 28.493 | 35 | MC | 69332 | 99999 | 0.69333 | 1 |
| Gating and flip | SkinCon_unseen | Pos F1 | MedGemma | 10.607 | 11.551 | 216 | MC | 785 | 99999 | 0.00786 | 0.61308 |
| Gating and flip | SkinCon | Neg. Spec. | Qwen | 94.359 | 94.776 | 165 | MC | 0 | 99999 | 1e-05 | 0.00104 |
| Gating and flip | SkinCon | Neg. Spec. | MedGemma | 89.235 | 91.004 | 381 | MC | 0 | 99999 | 1e-05 | 0.00104 |
| Gating and flip | DDI | BAcc | Qwen | 64.949 | 64.160 | 45 | MC | 50565 | 99999 | 0.50566 | 1 |
| Gating and flip | DDI | BAcc | MedGemma | 64.186 | 62.676 | 62 | MC | 27839 | 99999 | 0.2784 | 1 |
| Gating and flip | DDI-V-VI | Mal. Sens. | Qwen | 50.000 | 54.167 | 4 | Exact | 10 | 16 | 0.625 | 1 |
| Gating and flip | DDI-V-VI | Mal. Sens. | MedGemma | 33.333 | 35.417 | 5 | Exact | 32 | 32 | 1 | 1 |
| Gating and flip | Fitzpatrick17k | BAcc | Qwen | 78.267 | 78.133 | 130 | MC | 79151 | 99999 | 0.79152 | 1 |
| Gating and flip | Fitzpatrick17k | BAcc | MedGemma | 76.533 | 76.433 | 165 | MC | 87495 | 99999 | 0.87496 | 1 |
| Gating and flip | MedThinkVQA | Acc | Qwen | 45.139 | 44.167 | 19 | MC | 16733 | 99999 | 0.16734 | 1 |
| Gating and flip | MedThinkVQA | Acc | MedGemma | 44.444 | 43.750 | 29 | MC | 46052 | 99999 | 0.46053 | 1 |
| Gating and flip | IU-Xray | Pos F1 | Qwen | 86.022 | 86.022 | 0 | Exact | 1 | 1 | 1 | 1 |
| Gating and flip | IU-Xray | Pos F1 | MedGemma | 83.333 | 85.106 | 2 | Exact | 2 | 4 | 0.5 | 1 |
| Gating and flip | IU-Xray | Neg. Spec. | Qwen | 99.640 | 99.640 | 0 | Exact | 1 | 1 | 1 | 1 |
| Gating and flip | IU-Xray | Neg. Spec. | MedGemma | 99.101 | 99.460 | 2 | Exact | 2 | 4 | 0.5 | 1 |
| Gating without flip | Derm7pt | BAcc | Qwen | 58.321 | 56.765 | 11 | Exact | 680 | 2048 | 0.33203125 | 1 |
| Gating without flip | Derm7pt | BAcc | MedGemma | 62.838 | 55.179 | 27 | MC | 495 | 99999 | 0.00496 | 0.39184 |
| Gating without flip | Derm7pt | Mel. Sens. | Qwen | 62.376 | 58.416 | 4 | Exact | 2 | 16 | 0.125 | 1 |
| Gating without flip | Derm7pt | Mel. Sens. | MedGemma | 50.495 | 54.455 | 10 | Exact | 352 | 1024 | 0.34375 | 1 |
| Gating without flip | Derm7pt_findings | Pos F1 | Qwen | 56.876 | 56.213 | 86 | MC | 48159 | 99999 | 0.4816 | 1 |
| Gating without flip | Derm7pt_findings | Pos F1 | MedGemma | 47.003 | 53.957 | 112 | MC | 0 | 99999 | 1e-05 | 0.00104 |
| Gating without flip | Derm7pt_findings | Neg. Spec. | Qwen | 93.030 | 93.224 | 44 | MC | 67244 | 99999 | 0.67245 | 1 |
| Gating without flip | Derm7pt_findings | Neg. Spec. | MedGemma | 94.918 | 92.304 | 58 | MC | 0 | 99999 | 1e-05 | 0.00104 |
| Gating without flip | SkinCon | Pos F1 | Qwen | 62.224 | 63.791 | 219 | MC | 0 | 99999 | 1e-05 | 0.00104 |
| Gating without flip | SkinCon | Pos F1 | MedGemma | 53.450 | 52.979 | 449 | MC | 10880 | 99999 | 0.10881 | 1 |
| Gating without flip | SkinCon_unseen | Pos F1 | Qwen | 29.829 | 28.493 | 46 | MC | 34969 | 99999 | 0.3497 | 1 |
| Gating without flip | SkinCon_unseen | Pos F1 | MedGemma | 15.174 | 11.551 | 359 | MC | 0 | 99999 | 1e-05 | 0.00104 |
| Gating without flip | SkinCon | Neg. Spec. | Qwen | 94.121 | 94.776 | 193 | MC | 0 | 99999 | 1e-05 | 0.00104 |
| Gating without flip | SkinCon | Neg. Spec. | MedGemma | 90.732 | 91.004 | 425 | MC | 1145 | 99999 | 0.01146 | 0.88242 |
| Gating without flip | DDI | BAcc | Qwen | 65.088 | 64.160 | 33 | MC | 39253 | 99999 | 0.39254 | 1 |
| Gating without flip | DDI | BAcc | MedGemma | 63.845 | 62.676 | 60 | MC | 43068 | 99999 | 0.43069 | 1 |
| Gating without flip | DDI-V-VI | Mal. Sens. | Qwen | 54.167 | 54.167 | 4 | Exact | 16 | 16 | 1 | 1 |
| Gating without flip | DDI-V-VI | Mal. Sens. | MedGemma | 35.417 | 35.417 | 8 | Exact | 256 | 256 | 1 | 1 |
| Gating without flip | Fitzpatrick17k | BAcc | Qwen | 78.133 | 78.133 | 124 | MC | 99999 | 99999 | 1 | 1 |
| Gating without flip | Fitzpatrick17k | BAcc | MedGemma | 76.967 | 76.433 | 168 | MC | 24572 | 99999 | 0.24573 | 1 |
| Gating without flip | MedThinkVQA | Acc | Qwen | 44.028 | 44.167 | 3 | Exact | 8 | 8 | 1 | 1 |
| Gating without flip | MedThinkVQA | Acc | MedGemma | 43.750 | 43.750 | 24 | MC | 99999 | 99999 | 1 | 1 |
| Gating without flip | IU-Xray | Pos F1 | Qwen | 86.022 | 86.022 | 0 | Exact | 1 | 1 | 1 | 1 |
| Gating without flip | IU-Xray | Pos F1 | MedGemma | 84.211 | 85.106 | 1 | Exact | 2 | 2 | 1 | 1 |
| Gating without flip | IU-Xray | Neg. Spec. | Qwen | 99.640 | 99.640 | 0 | Exact | 1 | 1 | 1 | 1 |
| Gating without flip | IU-Xray | Neg. Spec. | MedGemma | 99.281 | 99.460 | 1 | Exact | 2 | 2 | 1 | 1 |
| Clinical risk | Derm7pt | BAcc | Qwen | 60.730 | 61.771 | 17 | Exact | 80514 | 131072 | 0.614273071 | 1 |
| Clinical risk | Derm7pt | BAcc | MedGemma | 59.883 | 54.983 | 40 | MC | 16481 | 99999 | 0.16482 | 1 |
| Clinical risk | Derm7pt | Mel. Sens. | Qwen | 62.376 | 60.396 | 4 | Exact | 10 | 16 | 0.625 | 1 |
| Clinical risk | Derm7pt | Mel. Sens. | MedGemma | 57.426 | 45.545 | 12 | Exact | 2 | 4096 | 0.00048828125 | 0.0400390625 |
| Clinical risk | Derm7pt_findings | Pos F1 | Qwen | 57.751 | 56.510 | 61 | MC | 10821 | 99999 | 0.10822 | 1 |
| Clinical risk | Derm7pt_findings | Pos F1 | MedGemma | 52.385 | 48.384 | 83 | MC | 39 | 99999 | 0.0004 | 0.0332 |
| Clinical risk | Derm7pt_findings | Neg. Spec. | Qwen | 93.417 | 94.627 | 35 | MC | 2 | 99999 | 3e-05 | 0.00252 |
| Clinical risk | Derm7pt_findings | Neg. Spec. | MedGemma | 92.643 | 94.095 | 42 | MC | 0 | 99999 | 1e-05 | 0.00104 |
| Clinical risk | SkinCon | Pos F1 | Qwen | 62.851 | 62.236 | 154 | MC | 157 | 99999 | 0.00158 | 0.1264 |
| Clinical risk | SkinCon | Pos F1 | MedGemma | 49.817 | 53.062 | 410 | MC | 0 | 99999 | 1e-05 | 0.00104 |
| Clinical risk | SkinCon_unseen | Pos F1 | Qwen | 29.008 | 30.617 | 26 | MC | 12043 | 99999 | 0.12044 | 1 |
| Clinical risk | SkinCon_unseen | Pos F1 | MedGemma | 10.607 | 13.869 | 377 | MC | 0 | 99999 | 1e-05 | 0.00104 |
| Clinical risk | SkinCon | Neg. Spec. | Qwen | 94.359 | 94.087 | 131 | MC | 0 | 99999 | 1e-05 | 0.00104 |
| Clinical risk | SkinCon | Neg. Spec. | MedGemma | 89.235 | 90.704 | 400 | MC | 0 | 99999 | 1e-05 | 0.00104 |
| Clinical risk | DDI | BAcc | Qwen | 64.949 | 63.249 | 34 | MC | 4591 | 99999 | 0.04592 | 1 |
| Clinical risk | DDI | BAcc | MedGemma | 64.186 | 65.924 | 38 | MC | 15489 | 99999 | 0.1549 | 1 |
| Clinical risk | DDI-V-VI | Mal. Sens. | Qwen | 50.000 | 52.083 | 1 | Exact | 2 | 2 | 1 | 1 |
| Clinical risk | DDI-V-VI | Mal. Sens. | MedGemma | 33.333 | 37.500 | 4 | Exact | 10 | 16 | 0.625 | 1 |
| Clinical risk | Fitzpatrick17k | BAcc | Qwen | 78.267 | 78.700 | 97 | MC | 22171 | 99999 | 0.22172 | 1 |
| Clinical risk | Fitzpatrick17k | BAcc | MedGemma | 76.533 | 75.733 | 112 | MC | 2908 | 99999 | 0.02909 | 1 |
| Clinical risk | MedThinkVQA | Acc | Qwen | 45.139 | 45.000 | 17 | Exact | 131072 | 131072 | 1 | 1 |
| Clinical risk | MedThinkVQA | Acc | MedGemma | 44.444 | 44.583 | 9 | Exact | 512 | 512 | 1 | 1 |
| Clinical risk | IU-Xray | Pos F1 | Qwen | 86.022 | 86.022 | 0 | Exact | 1 | 1 | 1 | 1 |
| Clinical risk | IU-Xray | Pos F1 | MedGemma | 83.333 | 84.211 | 1 | Exact | 2 | 2 | 1 | 1 |
| Clinical risk | IU-Xray | Neg. Spec. | Qwen | 99.640 | 99.640 | 0 | Exact | 1 | 1 | 1 | 1 |
| Clinical risk | IU-Xray | Neg. Spec. | MedGemma | 99.101 | 99.281 | 1 | Exact | 2 | 2 | 1 | 1 |

The independent check reread 313,208 structured answers, rebuilt every analysis unit and verified all 104 probability calculations against integer counts. Plan SHA-256 b50274afd5b959efc4372afe693f5ad5c093b5ca4efaa07aabf2e216bf299c62. Joint receipt SHA-256 ac20efd180f397af786f30e8d5f9a655ccc69915b538b99b4a96677359f1b0ed. Audit guards follow.

| Check | SHA-256 |
| --- | ---: |
| components | a149e7db67c9a473022adf62fb0777677d5af9b99437be184424350f139a5267 |
| components_replay | 71d678e3cd2444441a10af030f9c68485624f04940295675f3c1ff4b45e41ed7 |
| components_counts | 18331ddfba1743aaaadc96b031f93f1ca6c0fb2a5a759c916eff9420c8b75b09 |
