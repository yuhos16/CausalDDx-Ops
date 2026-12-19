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
