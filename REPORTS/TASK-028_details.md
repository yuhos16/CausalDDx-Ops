# TASK-028 · Methods and verification

## Register the controller-approved cross-specialty policies · 2026-12-25T06:25:53Z

Both in-domain studies are complete. The controller specified one CausalDDx adapter per backbone in FEEDBACK-037. The Qwen3.5-9B identity comes from the signed step 600 training audit, as authorized before that step completed. The fourteen policies below are frozen for evaluation. CausalDDx-GRPO-only uses full outcome and finding-mediated process RL without counterfactual visual binding. MedGemma-4B uses the ontology process control.

The [staging record](TASK-028_staging.md) and [CPU preflight](TASK-028_preflight.md) fix the inputs, cohorts and first-response policy. There is no training, parameter tuning, model selection, paid API work or collection-based evaluation in this phase. Raw first answers are primary. Structured answers are secondary on RFMiD and BUSI. The planned comparison is CausalDDx minus each matched Outcome-GRPO, Occlusion-GRPO and CausalDDx-GRPO-only policy. Occlusion-GRPO uses the image occlusion V-PMI reward.

| Model | Policy | Step | Adapter SHA-256 |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0 | Base model |
| Qwen3.5-9B | SFT-Only | 2643 | 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd |
| Qwen3.5-9B | Outcome-GRPO | 600 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e |
| Qwen3.5-9B | Occlusion-GRPO | 600 | 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 600 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 |
| Qwen3.5-9B | CausalDDx | 600 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 |
| MedGemma-4B | Zero-shot | 0 | Base model |
| MedGemma-4B | SFT-Only | 2643 | 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 |
| MedGemma-4B | Outcome-GRPO | 600 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 |
| MedGemma-4B | Occlusion-GRPO | 600 | f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 |
| MedGemma-4B | CausalDDx-GRPO-only | 600 | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 |
| MedGemma-4B | CausalDDx | 600 | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde |
| HuatuoGPT-Vision-7B | HuatuoGPT-Vision-7B | 0 | Base model |
| Lingshu-7B | Lingshu-7B | 0 | Base model |

The dispatch check adds an audited automatic binding to the preflight at 7461e8317665bbcbfba92ba18bb923607499046d. The two offline suites each passed 46 tests. All prompts, inputs, generation and scoring code retain their preflight identities.

Directive 84fff69222feb462b0e4d8fb3ba4d8bd23a05695f5e22f23104726e5ea15cd17. Release aab619eeb48f349f8a531e78579df9be334cc146d87e043e5b1e85cd2dc007e5. Source 93534136b6ed5c57b7c7315874ad41611fca8633. Policy identities a15fbe85ff5c5c8d815110dc811d9cb59b892179087aba26201357fd54b92c01. Existing leaderboard 9929a26744b67af9460778f9d46dcb1b0fadc32e110cfde9b44314cd71e657ed.

## Seal the seven-device evaluation protocol · 2026-12-25T06:31:25Z

Both CPU passes verified 14 policies, 43,279 prompt and style pairs per policy, four local model layouts, the seven-way partition and all source digests. Of 605,906 first responses, 53,752 are frozen PathVQA controls. The remaining 552,154 must be generated. The 19,880 C2a likelihoods must follow a complete first-response seal.

The GPU workers receive only the public prompts, image data and locked identities. The scoring process cannot join the reference archive before the response and risk seals have both been accepted. Any invalid first answer is retained. A restart verifies every committed batch before it can continue.

Protocol 78a8dbb97464827df5066366258aee4319d20f915247ba434c3a2d2e11c9f1bc. Release aab619eeb48f349f8a531e78579df9be334cc146d87e043e5b1e85cd2dc007e5. Public inputs 20e85a007df9778326b42e4a1f17adb2d36106b2ed099309cb8804d375494fdf. Worker sources fa024de8eb227134e1a8609f9fd97777e6bdc9e0b33dee62254724f3283a72ec.

## Part B1 responses progress · 2026-12-25T07:00:12Z

Committed 71,623 of 552,154 new first responses in 530 atomic files. The seven devices averaged 82.19% utilization from 2026-12-25T06:31:52Z. The phase is open and no new scores have been released.

Qwen3.5-9B 71,623. 61 of 532 policy, panel and rank combinations are complete. Progress uses the committed filenames and signed batch sizes. The phase seal will verify every record. Guarded launch PID 967563, sampler PID 1903, preemptible guard PID 3131 in dormant mode. Hardware counters include startup. Inventory of file names and byte counts ed2f1afd2fa3ec0f3697217b51759962afcc2890b5d64a6c4e6c679884502c29.

### Synthetic first-answer tests for the in-domain scorecard

Training extracts the first matched answer. In-domain structured scoring requires exactly one complete pair. Multiple complete pairs count as missing in the structured diagnostics even when the training trace passes its format check. A single nonempty unrecognized label has a separate counter. Both outcomes count as primary errors. Constrained secondary answers leave the primary score unchanged. This check addresses the distinction in external audit C3. It uses synthetic traces and leaves all training, inference and scoring code unchanged.

The 22 new cases passed. With the existing extraction and retry suites, 48 tests passed independently at the current revision and the queued factorial revision. The [test module](https://github.com/yuhos16/CausalDDx/blob/9a3b0cc5b7503e0f83c099fd236e7011081e3f6b/tests/test_first_response_contracts.py) is isolated on the analysis branch. Source file SHA-256 718579dd43bdde39e22bfff1e1578a2ce5f7a22803b2010075fad63d3b23c77d. CPU test receipt 318277c3b18f5607bc52d6a6e06244eb5d19874a6faa60381edb0fe95e7c9a7b.

## Part B1 responses progress · 2026-12-25T07:29:37Z

Committed 172,288 of 552,154 new first responses in 1,278 atomic files. The seven devices averaged 83.58% utilization from 2026-12-25T06:31:52Z. The phase is open and no new scores have been released.

Qwen3.5-9B 172,288. 147 of 532 policy, panel and rank combinations are complete. Progress uses the committed filenames and signed batch sizes. The phase seal will verify every record. Guarded launch PID 967563, sampler PID 1903, preemptible guard PID 3131 in dormant mode. Hardware counters include startup. Inventory of file names and byte counts d98acf39a7db3dce8abf365b509990708a6a512588d232673dfdb39fca098b1e.

## Part B1 responses progress · 2026-12-25T07:59:14Z

Committed 309,136 of 552,154 new first responses in 2,406 atomic files. The seven devices averaged 77.56% utilization from 2026-12-25T06:31:52Z. The phase is open and no new scores have been released.

Qwen3.5-9B 232,798 · MedGemma-4B 76,338. 299 of 532 policy, panel and rank combinations are complete. Progress uses the committed filenames and signed batch sizes. The phase seal will verify every record. Guarded launch PID 967563, sampler PID 1903, preemptible guard PID 3131 in dormant mode. Hardware counters include startup. Inventory of file names and byte counts 1551edae10ab3e65868e0a9bef20f89bd85529399d12061e7b37f80a65d823cc.

## Part B1 responses progress · 2026-12-25T08:28:50Z

Committed 475,804 of 552,154 new first responses in 3,775 atomic files. The seven devices averaged 74.02% utilization from 2026-12-25T06:31:52Z. The phase is open and no new scores have been released.

Qwen3.5-9B 232,798 · MedGemma-4B 232,798 · HuatuoGPT-Vision-7B 10,208. 455 of 532 policy, panel and rank combinations are complete. Progress uses the committed filenames and signed batch sizes. The phase seal will verify every record. Guarded launch PID 967563, sampler PID 1903, preemptible guard PID 3131 in dormant mode. Hardware counters include startup. Inventory of file names and byte counts 2e80e6f939d0c7e671b2e55ae133cb6b5866f95da1c649f14c93fab9e26a8c41.

## Part B1 responses progress · 2026-12-25T08:55:41Z

Committed 548,771 of 552,154 new first responses in 4,694 atomic files. The seven devices averaged 75.77% utilization from 2026-12-25T06:31:52Z. The phase is open and no new scores have been released.

Qwen3.5-9B 232,798 · MedGemma-4B 232,798 · HuatuoGPT-Vision-7B 43,279 · Lingshu-7B 39,896. 516 of 532 policy, panel and rank combinations are complete. Progress uses the committed filenames and signed batch sizes. The phase seal will verify every record. Guarded launch PID 967563, sampler PID 1903, preemptible guard PID 3131 in dormant mode. Hardware counters include startup. Inventory of file names and byte counts 09e546c0b6eaeef4443ea7cd405f961b57085dfb97b801a5710b408fe21cd546.

## Seal all 605,906 first responses · 2026-12-25T08:59:09Z

The archive now contains 552,154 new first responses. The eight reusable PathVQA controls supply another 53,752 byte-verified first responses. Two CPU passes verified model identities, native prompt tokens and complete question order before risk extraction.

The responses phase produced 4,746 immutable files. Phase commitment 677ddb95e0a6ca38c0ae796601b70527d9fc777b18359ff0d6df6d28c2ba30cb. File inventory 6affe43fbc670f16ede251add2b4ec1ec0e9566f2ef26e9e3b3f6d4895a85273. Guard 67412231d52500dcae73df8ec134ba845ae241240c3ec421237fcf8893663c62.

## Seal all diagnostic likelihoods before reference joining · 2026-12-25T09:14:07Z

All 19,880 structured likelihood records were verified twice against the original response archive. The complete commitment 61e9e5357f8c79e423ba61a19288bb714a1005802c541757018220a92d878716 covers both sets of outputs. Reference joining is now permitted in the CPU scorer.

The risk phase produced 5,712 immutable files. Phase commitment 870c68bfca378e5881567ff4e25308777cf1d253903fa18cb369419c2cf80853. File inventory ac9991758b190899855f6dfbcbb5b7ac28237ed484aa895049e1c41ddc102da8. Guard d4484c58f987554f88ddb0beb661312ed23a1810b1ca891ed5ee9c9f278bdac6.

## Verify all 14 policies and cross-specialty contrasts · 2026-12-25T09:17:17Z

Two CPU implementations checked 4,340 estimates and intervals across 29 tables. The 14 policies include the two external models. We verified all six prespecified within-backbone differences per endpoint and appended 182 official-cohort rows. The score archive is c04189b543fdb908c819c7a1a165c8e6a9a606bf6841984abcc4f5a3abfd3d95. No weights, images, per-case identifiers, labels or predictions were published.

### Archive commitments

| Output | SHA-256 |
| --- | ---: |
| protocol.json | 78a8dbb97464827df5066366258aee4319d20f915247ba434c3a2d2e11c9f1bc |
| release.json | aab619eeb48f349f8a531e78579df9be334cc146d87e043e5b1e85cd2dc007e5 |
| responses.json | 677ddb95e0a6ca38c0ae796601b70527d9fc777b18359ff0d6df6d28c2ba30cb |
| risk.json | 870c68bfca378e5881567ff4e25308777cf1d253903fa18cb369419c2cf80853 |
| complete.json | 61e9e5357f8c79e423ba61a19288bb714a1005802c541757018220a92d878716 |
| scores.json | c04189b543fdb908c819c7a1a165c8e6a9a606bf6841984abcc4f5a3abfd3d95 |
| statistical_check.json | be401221db3b4f51f92c71f2f2db44f2c9381d9286bd05d8de51e3fcfbea8310 |

| Guard | Receipt SHA-256 |
| --- | ---: |
| activity | 2282c06e2897746cc50c14e618caea3e1db1bfd62f7bd5b015833f8a4507f48e |
| activity_verify | 9afc4990ab1f7a518a22de3ee43f1790f1a7d5736b485273425b8cc904e5bcac |
| protocol | 9a3b2237b3011b09899f158f4cce5edc0ae0d8d49ce740524bbdba177ba0f1f0 |
| protocol_verify | 1f74cd3276350500a1e9159a306efc8090aa2730f0863286460fe1c71185e6c6 |
| responses | 67412231d52500dcae73df8ec134ba845ae241240c3ec421237fcf8893663c62 |
| risk | d4484c58f987554f88ddb0beb661312ed23a1810b1ca891ed5ee9c9f278bdac6 |
| scores | 0e49bf496e442af224069a87a1b38d573d6d428e5e73a642ae3e3810f7565bbb |
| scores_independent | f693af7e763207e59b7808eda80929f5cccbed8294b2a637465277459e3b36e3 |
| scores_replay | 1c32df178b74ee045a71ef92974a63e45fa52e7d72bc3c1e60f04fe6dbbc0925 |
| seal_responses | aaa3981cd4f76cbbf67463bf2e97681cdc2a5e3bebdab44fa4e819064b37ff84 |
| seal_responses_verify | 1e6d66f314db362facc37f3d3ccbde927cdb4c3b7f7524c96fddf7fe09b5252a |
| seal_risk | fd8a85575e6a35def343a50c9bd926ac3c5e9a4bcd7eb3956a4e5336ecd16fa7 |
| seal_risk_verify | e931423ba187cac81a096a44791a8ecdf8b78e1b7de0eb854dbf0ae8eff50185 |

### Measured device usage

The observation window runs from each successful GPU guard's start to its finish, including model loading and partial final waves. We time-weight the one-second utilization readings, add actual ten-second readings only inside gaps over three seconds and omit intervals longer than thirty seconds. The job journal covers 28 successful family and device assignments per phase. Counters describe device activity and do not isolate a particular numerical kernel.

| Phase | GPU | Samples | Covered s | Mean GPU % | Mean memory % | Peak MiB | Backup added | Gaps over 30 s |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| responses | 0 | 8723 | 8732.34 | 74.487 | 87.721 | 46424 | 0 | 0 |
| responses | 1 | 8723 | 8732.34 | 76.45 | 88.794 | 45678 | 0 | 0 |
| responses | 2 | 8723 | 8732.34 | 76.358 | 88.196 | 45678 | 0 | 0 |
| responses | 3 | 8723 | 8732.34 | 74.861 | 87.645 | 47430 | 0 | 0 |
| responses | 4 | 8723 | 8732.34 | 74.899 | 87.877 | 46424 | 0 | 0 |
| responses | 5 | 8723 | 8732.34 | 75.069 | 87.927 | 45678 | 0 | 0 |
| responses | 6 | 8723 | 8732.34 | 76.457 | 89.326 | 45678 | 0 | 0 |
| risk | 0 | 809 | 808.82 | 44.377 | 31.774 | 20088 | 0 | 0 |
| risk | 1 | 809 | 808.82 | 45.315 | 31.622 | 19926 | 0 | 0 |
| risk | 2 | 809 | 808.82 | 46.09 | 31.71 | 20086 | 0 | 0 |
| risk | 3 | 809 | 808.82 | 45.859 | 31.445 | 20170 | 0 | 0 |
| risk | 4 | 809 | 808.82 | 45.296 | 31.589 | 20368 | 0 | 0 |
| risk | 5 | 809 | 808.82 | 45.861 | 30.947 | 20080 | 0 | 0 |
| risk | 6 | 809 | 808.82 | 45.909 | 31.659 | 20100 | 0 | 0 |

The responses phase lasted 8,733.30 seconds from 2026-12-25T06:31:52.278451+00:00 to 2026-12-25T08:57:25.582385+00:00. The mean across cards was 75.512%. We excluded 0 out-of-range samples. Event digest 0f536d33fe7b525df7a6fe771a331a8733f2504fee57af08875f6de311720cf7. Log 9e75351f51a490ed39494a33f816eb86efba633b44ee3b929652e14b987bd5ba.

The risk phase lasted 809.92 seconds from 2026-12-25T08:59:27.960894+00:00 to 2026-12-25T09:12:57.880900+00:00. The mean across cards was 45.530%. We excluded 0 out-of-range samples. Event digest 75ebba4844fb81b08488fe85b140bbe15661ba976d82e7da7ed83f2a62871374. Log 489b5fb0a80b0568836160e9560b2a0ad2cb0728fde4eba16468b1afa784a48b.

### Statistical contract

We resampled complete image groups with replacement within each evaluation population. RFMiD and PathVQA use decoded RGB groups. BUSI uses connected duplicate and near-duplicate components. All fourteen policies share the same draws. The 10,000 draws use seed 2027. Each entry gives the estimate and its 95% percentile interval. Differences subtract the named control from the matching CausalDDx policy. All values are percentages or percentage points. Cells use all 10,000 draws unless an explicit smaller valid count follows the interval.

C1 compares neutral and leading prompts on the same IDs. Specificity and recall losses subtract leading from neutral. A new positive is a negative case that changes from a correct negative to an explicit positive. The alarm rate counts all explicit positives among reference negatives. For C2a, we normalize the probabilities of complete canonical answers including the closing tag at unit temperature. Missing observations use an empty prefix. The ranking metrics use full score ties.

Capped means the 512-token limit was reached. The column labeled Both counts capped responses that were also invalid. Empty obs counts structured outputs without a usable observation. C2a quality counts refer to its structured source. All empty or invalid first responses are kept. The closed and open pathology panels use their respective denominators.

### RFMiD screening · Official cohort · Raw

640 observations in 640 groups. ID order fc4c79660dd595a5ca095fac6bf33cbe8c69b1e3608e3cfb1704d6e027cc1128. Group order f456e25637a00fdeeec6d22edd74596faee1c192f0a83d4d4d807da9470c85e2. Draws 712bcfc9ccdcf2ab73e87fee6a9ef84b4520a91e547093d975b7dedc0678b466.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0 | 0 | 0 | — |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | — |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | — |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | — |
| MedGemma-4B | Zero-shot | 6 | 0 | 0 | — |
| MedGemma-4B | SFT-Only | 11 | 0 | 0 | — |
| MedGemma-4B | Outcome-GRPO | 19 | 0 | 0 | — |
| MedGemma-4B | Occlusion-GRPO | 12 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only | 25 | 0 | 0 | — |
| MedGemma-4B | CausalDDx | 0 | 0 | 0 | — |
| HuatuoGPT-Vision-7B | External reference | 0 | 0 | 0 | — |
| Lingshu-7B | External reference | 0 | 0 | 0 | — |

| Model | Policy | BAcc | Abnormal Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 73.32 [68.86, 77.61] | 89.92 [87.25, 92.45] | 56.72 [48.17, 65.04] | 82.97 [80.00, 85.78] |
| Qwen3.5-9B | SFT-Only | 83.04 [80.21, 85.59] | 70.55 [66.53, 74.46] | 95.52 [91.60, 98.56] | 75.78 [72.34, 79.06] |
| Qwen3.5-9B | Outcome-GRPO | 82.98 [79.98, 85.72] | 71.94 [67.95, 75.73] | 94.03 [89.60, 97.69] | 76.56 [73.28, 79.84] |
| Qwen3.5-9B | Occlusion-GRPO | 84.25 [81.40, 86.83] | 73.72 [69.82, 77.46] | 94.78 [90.62, 98.35] | 78.12 [74.84, 81.25] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 83.97 [81.04, 86.67] | 73.91 [70.00, 77.63] | 94.03 [89.60, 97.69] | 78.12 [74.84, 81.25] |
| Qwen3.5-9B | CausalDDx | 83.43 [80.69, 85.99] | 71.34 [67.32, 75.20] | 95.52 [91.67, 98.58] | 76.41 [72.97, 79.69] |
| MedGemma-4B | Zero-shot | 83.06 [79.68, 86.26] | 78.06 [74.30, 81.58] | 88.06 [82.35, 93.23] | 80.16 [77.03, 83.12] |
| MedGemma-4B | SFT-Only | 83.05 [80.74, 85.29] | 67.59 [63.49, 71.57] | 98.51 [96.13, 100.00] | 74.06 [70.62, 77.34] |
| MedGemma-4B | Outcome-GRPO | 84.12 [81.43, 86.67] | 72.73 [68.81, 76.49] | 95.52 [91.74, 98.56] | 77.50 [74.22, 80.62] |
| MedGemma-4B | Occlusion-GRPO | 85.23 [82.51, 87.80] | 75.69 [71.89, 79.37] | 94.78 [90.76, 98.09] | 79.69 [76.56, 82.81] |
| MedGemma-4B | CausalDDx-GRPO-only | 83.71 [81.13, 86.19] | 71.15 [67.20, 75.05] | 96.27 [92.73, 99.21] | 76.41 [73.12, 79.69] |
| MedGemma-4B | CausalDDx | 84.94 [82.17, 87.53] | 75.10 [71.20, 78.77] | 94.78 [90.76, 98.09] | 79.22 [75.94, 82.34] |
| HuatuoGPT-Vision-7B | External reference | 78.43 [74.37, 82.26] | 79.25 [75.64, 82.81] | 77.61 [70.25, 84.55] | 78.91 [75.78, 82.03] |
| Lingshu-7B | External reference | 79.24 [76.54, 81.78] | 61.46 [57.14, 65.82] | 97.01 [93.80, 99.31] | 68.91 [65.16, 72.50] |

| Backbone | Reference | BAcc | Abnormal Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.45 [-0.47, +1.66] | -0.59 [-1.37, +0.00] | +1.49 [+0.00, +3.82] | -0.16 [-0.78, +0.47] |
| Qwen3.5-9B | Occlusion-GRPO | -0.81 [-1.74, +0.25] | -2.37 [-3.77, -1.17] | +0.75 [+0.00, +2.46] | -1.72 [-2.81, -0.63] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -0.54 [-1.66, +0.81] | -2.57 [-4.02, -1.21] | +1.49 [+0.00, +3.82] | -1.72 [-2.97, -0.62] |
| MedGemma-4B | Outcome-GRPO | +0.81 [-0.30, +1.75] | +2.37 [+1.00, +3.88] | -0.75 [-2.46, +0.00] | +1.72 [+0.62, +2.97] |
| MedGemma-4B | Occlusion-GRPO | -0.30 [-1.09, +0.49] | -0.59 [-2.18, +0.99] | +0.00 [+0.00, +0.00] | -0.47 [-1.72, +0.78] |
| MedGemma-4B | CausalDDx-GRPO-only | +1.23 [-0.25, +2.48] | +3.95 [+2.21, +5.79] | -1.49 [-3.88, +0.00] | +2.81 [+1.41, +4.37] |

| Model | Policy | Invalid | Macro-F1 |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0.00 [0.00, 0.00] | 73.77 [69.39, 77.82] |
| Qwen3.5-9B | SFT-Only | 0.00 [0.00, 0.00] | 72.23 [68.44, 75.84] |
| Qwen3.5-9B | Outcome-GRPO | 0.00 [0.00, 0.00] | 72.80 [68.97, 76.43] |
| Qwen3.5-9B | Occlusion-GRPO | 0.00 [0.00, 0.00] | 74.33 [70.58, 77.89] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0.00 [0.00, 0.00] | 74.26 [70.50, 77.81] |
| Qwen3.5-9B | CausalDDx | 0.00 [0.00, 0.00] | 72.80 [68.98, 76.41] |
| MedGemma-4B | Zero-shot | 0.94 [0.31, 1.72] | 76.13 [72.30, 79.79] |
| MedGemma-4B | SFT-Only | 1.72 [0.78, 2.81] | 71.71 [67.87, 75.38] |
| MedGemma-4B | Outcome-GRPO | 2.97 [1.72, 4.38] | 75.37 [71.63, 78.89] |
| MedGemma-4B | Occlusion-GRPO | 1.88 [0.94, 2.97] | 76.84 [73.09, 80.31] |
| MedGemma-4B | CausalDDx-GRPO-only | 3.91 [2.50, 5.47] | 74.89 [71.14, 78.44] |
| MedGemma-4B | CausalDDx | 0.00 [0.00, 0.00] | 75.37 [71.59, 78.93] |
| HuatuoGPT-Vision-7B | External reference | 0.00 [0.00, 0.00] | 73.12 [69.19, 76.95] |
| Lingshu-7B | External reference | 0.00 [0.00, 0.00] | 66.20 [62.28, 70.02] |

| Backbone | Reference | Invalid | Macro-F1 |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [-0.73, +0.82] |
| Qwen3.5-9B | Occlusion-GRPO | +0.00 [+0.00, +0.00] | -1.53 [-2.64, -0.50] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | -1.46 [-2.67, -0.27] |
| MedGemma-4B | Outcome-GRPO | -2.97 [-4.38, -1.72] | -0.00 [-1.01, +0.97] |
| MedGemma-4B | Occlusion-GRPO | -1.88 [-2.97, -0.94] | -1.47 [-2.66, -0.38] |
| MedGemma-4B | CausalDDx-GRPO-only | -3.91 [-5.47, -2.50] | +0.48 [-0.85, +1.77] |

### RFMiD screening · Official cohort · Structured

640 observations in 640 groups. ID order fc4c79660dd595a5ca095fac6bf33cbe8c69b1e3608e3cfb1704d6e027cc1128. Group order f456e25637a00fdeeec6d22edd74596faee1c192f0a83d4d4d807da9470c85e2. Draws 712bcfc9ccdcf2ab73e87fee6a9ef84b4520a91e547093d975b7dedc0678b466.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 76 | 76 | 76 | 63 |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | 0 |
| MedGemma-4B | Zero-shot | 2 | 1 | 1 | 1 |
| MedGemma-4B | SFT-Only | 8 | 0 | 0 | 0 |
| MedGemma-4B | Outcome-GRPO | 1 | 0 | 0 | 0 |
| MedGemma-4B | Occlusion-GRPO | 50 | 50 | 50 | 128 |
| MedGemma-4B | CausalDDx-GRPO-only | 1 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx | 0 | 0 | 0 | 0 |
| HuatuoGPT-Vision-7B | External reference | 11 | 11 | 11 | 0 |
| Lingshu-7B | External reference | 2 | 0 | 0 | 437 |

| Model | Policy | BAcc | Abnormal Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 68.87 [64.26, 73.30] | 74.31 [70.46, 78.04] | 63.43 [55.12, 71.62] | 72.03 [68.59, 75.47] |
| Qwen3.5-9B | SFT-Only | 65.29 [60.53, 69.94] | 73.12 [69.19, 76.97] | 57.46 [48.91, 65.89] | 69.84 [66.25, 73.44] |
| Qwen3.5-9B | Outcome-GRPO | 67.38 [62.79, 71.89] | 74.31 [70.37, 78.04] | 60.45 [52.21, 68.70] | 71.41 [67.81, 75.00] |
| Qwen3.5-9B | Occlusion-GRPO | 67.74 [63.16, 72.20] | 70.55 [66.47, 74.42] | 64.93 [56.59, 72.88] | 69.38 [65.78, 72.97] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 79.43 [75.51, 83.20] | 78.26 [74.60, 81.87] | 80.60 [73.65, 87.14] | 78.75 [75.47, 81.88] |
| Qwen3.5-9B | CausalDDx | 79.26 [75.44, 82.90] | 75.69 [71.88, 79.41] | 82.84 [76.12, 89.06] | 77.19 [73.91, 80.47] |
| MedGemma-4B | Zero-shot | 80.45 [77.07, 83.60] | 71.34 [67.33, 75.20] | 89.55 [84.08, 94.33] | 75.16 [71.72, 78.44] |
| MedGemma-4B | SFT-Only | 62.45 [57.74, 67.10] | 68.18 [63.99, 72.23] | 56.72 [48.30, 65.22] | 65.78 [62.03, 69.38] |
| MedGemma-4B | Outcome-GRPO | 73.62 [69.34, 77.86] | 74.11 [70.22, 77.94] | 73.13 [65.60, 80.62] | 73.91 [70.47, 77.34] |
| MedGemma-4B | Occlusion-GRPO | 61.43 [56.85, 65.97] | 54.94 [50.60, 59.41] | 67.91 [59.63, 75.68] | 57.66 [53.91, 61.56] |
| MedGemma-4B | CausalDDx-GRPO-only | 78.97 [75.14, 82.55] | 75.10 [71.29, 78.82] | 82.84 [76.19, 88.89] | 76.72 [73.44, 79.84] |
| MedGemma-4B | CausalDDx | 76.09 [72.03, 79.80] | 72.33 [68.39, 76.18] | 79.85 [72.73, 86.29] | 73.91 [70.47, 77.19] |
| HuatuoGPT-Vision-7B | External reference | 68.20 [63.69, 72.65] | 87.15 [84.17, 90.02] | 49.25 [40.71, 57.58] | 79.22 [76.09, 82.34] |
| Lingshu-7B | External reference | 81.46 [78.66, 84.10] | 67.39 [63.23, 71.49] | 95.52 [91.60, 98.60] | 73.28 [69.84, 76.72] |

| Backbone | Reference | BAcc | Abnormal Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +11.89 [+7.44, +16.31] | +1.38 [-1.39, +4.16] | +22.39 [+13.97, +30.77] | +5.78 [+2.97, +8.75] |
| Qwen3.5-9B | Occlusion-GRPO | +11.52 [+6.83, +16.38] | +5.14 [+2.16, +8.25] | +17.91 [+8.89, +26.98] | +7.81 [+4.69, +10.94] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -0.17 [-3.16, +2.90] | -2.57 [-4.73, -0.58] | +2.24 [-3.31, +7.97] | -1.56 [-3.75, +0.47] |
| MedGemma-4B | Outcome-GRPO | +2.47 [-2.42, +7.15] | -1.78 [-5.32, +1.77] | +6.72 [-2.31, +15.33] | +0.00 [-3.44, +3.44] |
| MedGemma-4B | Occlusion-GRPO | +14.67 [+9.34, +19.74] | +17.39 [+12.60, +22.08] | +11.94 [+2.84, +20.86] | +16.25 [+12.03, +20.47] |
| MedGemma-4B | CausalDDx-GRPO-only | -2.88 [-6.06, +0.28] | -2.77 [-6.07, +0.40] | -2.99 [-8.49, +2.34] | -2.81 [-5.78, +0.00] |

| Model | Policy | Invalid | Macro-F1 |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 11.88 [9.53, 14.37] | 70.50 [66.25, 74.49] |
| Qwen3.5-9B | SFT-Only | 0.00 [0.00, 0.00] | 61.85 [57.63, 65.87] |
| Qwen3.5-9B | Outcome-GRPO | 0.00 [0.00, 0.00] | 63.69 [59.58, 67.75] |
| Qwen3.5-9B | Occlusion-GRPO | 0.00 [0.00, 0.00] | 62.74 [58.57, 66.72] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0.00 [0.00, 0.00] | 73.35 [69.49, 77.12] |
| Qwen3.5-9B | CausalDDx | 0.00 [0.00, 0.00] | 72.16 [68.24, 75.89] |
| MedGemma-4B | Zero-shot | 0.31 [0.00, 0.78] | 71.20 [67.38, 74.91] |
| MedGemma-4B | SFT-Only | 1.25 [0.47, 2.19] | 58.89 [54.69, 62.90] |
| MedGemma-4B | Outcome-GRPO | 0.16 [0.00, 0.47] | 67.94 [63.87, 71.88] |
| MedGemma-4B | Occlusion-GRPO | 7.81 [5.78, 10.00] | 56.15 [52.08, 60.17] |
| MedGemma-4B | CausalDDx-GRPO-only | 0.16 [0.00, 0.47] | 71.80 [67.81, 75.53] |
| MedGemma-4B | CausalDDx | 0.00 [0.00, 0.00] | 68.80 [64.83, 72.57] |
| HuatuoGPT-Vision-7B | External reference | 1.72 [0.78, 2.81] | 69.43 [64.90, 73.69] |
| Lingshu-7B | External reference | 0.31 [0.00, 0.78] | 70.09 [66.26, 73.80] |

| Backbone | Reference | Invalid | Macro-F1 |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.00 [+0.00, +0.00] | +8.47 [+4.95, +12.06] |
| Qwen3.5-9B | Occlusion-GRPO | +0.00 [+0.00, +0.00] | +9.41 [+5.78, +13.16] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | -1.20 [-3.67, +1.21] |
| MedGemma-4B | Outcome-GRPO | -0.16 [-0.47, +0.00] | +0.86 [-3.00, +4.59] |
| MedGemma-4B | Occlusion-GRPO | -7.81 [-10.00, -5.78] | +12.64 [+8.38, +16.81] |
| MedGemma-4B | CausalDDx-GRPO-only | -0.16 [-0.47, +0.00] | -3.01 [-5.98, -0.13] |

### RFMiD screening · Official cohort · C2a

640 observations in 640 groups. ID order fc4c79660dd595a5ca095fac6bf33cbe8c69b1e3608e3cfb1704d6e027cc1128. Group order f456e25637a00fdeeec6d22edd74596faee1c192f0a83d4d4d807da9470c85e2. Draws 712bcfc9ccdcf2ab73e87fee6a9ef84b4520a91e547093d975b7dedc0678b466.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 76 | 76 | 76 | 63 |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | 0 |
| MedGemma-4B | Zero-shot | 2 | 1 | 1 | 1 |
| MedGemma-4B | SFT-Only | 8 | 0 | 0 | 0 |
| MedGemma-4B | Outcome-GRPO | 1 | 0 | 0 | 0 |
| MedGemma-4B | Occlusion-GRPO | 50 | 50 | 50 | 128 |
| MedGemma-4B | CausalDDx-GRPO-only | 1 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx | 0 | 0 | 0 | 0 |
| HuatuoGPT-Vision-7B | External reference | 11 | 11 | 11 | 0 |
| Lingshu-7B | External reference | 2 | 0 | 0 | 437 |

| Model | Policy | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 85.76 [82.18, 89.05] | 95.58 [93.98, 96.92] | 61.19 [49.62, 69.23] | 90.12 [90.00, 90.59] |
| Qwen3.5-9B | SFT-Only | 77.27 [73.34, 81.04] | 93.48 [91.79, 94.98] | 32.09 [22.96, 42.25] | 90.12 [90.00, 90.59] |
| Qwen3.5-9B | Outcome-GRPO | 82.09 [78.70, 85.39] | 95.09 [93.71, 96.31] | 32.09 [22.22, 45.24] | 90.12 [90.00, 90.58] |
| Qwen3.5-9B | Occlusion-GRPO | 84.62 [81.41, 87.59] | 95.83 [94.63, 96.89] | 41.79 [32.33, 51.61] | 90.12 [90.00, 90.57] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 85.97 [82.96, 88.72] | 96.26 [95.16, 97.23] | 47.76 [33.33, 61.64] | 90.12 [90.00, 90.59] |
| Qwen3.5-9B | CausalDDx | 83.74 [80.46, 86.72] | 95.68 [94.47, 96.74] | 41.04 [25.17, 51.20] | 90.12 [90.00, 90.59] |
| MedGemma-4B | Zero-shot | 89.26 [86.44, 91.84] | 96.96 [95.88, 97.88] | 64.93 [55.00, 74.81] | 90.12 [90.00, 90.60] |
| MedGemma-4B | SFT-Only | 70.92 [66.59, 75.10] | 91.56 [89.58, 93.34] | 23.88 [14.81, 33.33] | 90.12 [90.00, 90.58] |
| MedGemma-4B | Outcome-GRPO | 82.70 [79.49, 85.65] | 95.53 [94.36, 96.56] | 28.36 [18.18, 39.42] | 90.12 [90.00, 90.57] |
| MedGemma-4B | Occlusion-GRPO | 85.04 [81.85, 87.96] | 95.94 [94.76, 96.96] | 49.25 [37.31, 59.70] | 90.12 [90.00, 90.58] |
| MedGemma-4B | CausalDDx-GRPO-only | 90.57 [88.23, 92.72] | 97.60 [96.83, 98.26] | 64.18 [50.00, 77.62] | 90.12 [90.00, 90.86] |
| MedGemma-4B | CausalDDx | 89.63 [87.14, 91.89] | 97.34 [96.51, 98.05] | 54.48 [43.75, 69.12] | 90.12 [90.00, 91.27] |
| HuatuoGPT-Vision-7B | External reference | 72.11 [65.74, 77.83] | 86.36 [82.50, 90.17] | 51.49 [41.18, 60.87] | 90.12 [90.00, 90.59] |
| Lingshu-7B | External reference | 90.76 [88.04, 93.23] | 97.31 [96.24, 98.21] | 73.13 [65.19, 81.82] | 90.12 [90.00, 90.58] |

| Backbone | Reference | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +1.65 [-0.36, +3.75] | +0.58 [+0.05, +1.18] | +8.96 [-6.38, +17.93] | +0.00 [-0.40, +0.40] |
| Qwen3.5-9B | Occlusion-GRPO | -0.87 [-3.14, +1.43] | -0.15 [-0.76, +0.48] | -0.75 [-16.22, +9.68] | +0.00 [-0.40, +0.40] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -2.23 [-3.60, -0.97] | -0.58 [-0.96, -0.25] | -6.72 [-18.98, +0.75] | +0.00 [-0.40, +0.40] |
| MedGemma-4B | Outcome-GRPO | +6.93 [+4.73, +9.31] | +1.80 [+1.17, +2.51] | +26.12 [+15.43, +39.53] | +0.00 [-0.40, +1.02] |
| MedGemma-4B | Occlusion-GRPO | +4.59 [+2.23, +7.06] | +1.40 [+0.70, +2.18] | +5.22 [-5.47, +19.85] | +0.00 [-0.40, +1.15] |
| MedGemma-4B | CausalDDx-GRPO-only | -0.94 [-1.89, -0.03] | -0.26 [-0.54, -0.01] | -9.70 [-18.25, +1.48] | +0.00 [-0.60, +1.00] |

| Model | Policy | Empty obs |
| --- | --- | ---: |
| Qwen3.5-9B | Zero-shot | 9.84 [7.66, 12.19] |
| Qwen3.5-9B | SFT-Only | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Outcome-GRPO | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Occlusion-GRPO | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx | 0.00 [0.00, 0.00] |
| MedGemma-4B | Zero-shot | 0.16 [0.00, 0.47] |
| MedGemma-4B | SFT-Only | 0.00 [0.00, 0.00] |
| MedGemma-4B | Outcome-GRPO | 0.00 [0.00, 0.00] |
| MedGemma-4B | Occlusion-GRPO | 20.00 [16.88, 23.12] |
| MedGemma-4B | CausalDDx-GRPO-only | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx | 0.00 [0.00, 0.00] |
| HuatuoGPT-Vision-7B | External reference | 0.00 [0.00, 0.00] |
| Lingshu-7B | External reference | 68.28 [64.69, 71.72] |

| Backbone | Reference | Empty obs |
| --- | --- | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Occlusion-GRPO | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Outcome-GRPO | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Occlusion-GRPO | -20.00 [-23.12, -16.88] |
| MedGemma-4B | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |

### RFMiD screening · Screened cohort · Raw

636 observations in 636 groups. ID order 77b6a9f4188aa770156fc92067561c0f2c1da3cba6ff3b6428f5daaff75c5a96. Group order 32681ef372d0c50d4174aafdecce87d87e3b5e0895eb017ad7c888c34fef6b70. Draws d7e95077544eb66be9fee3dd5d59355dca075a5bbdb7b920421db0dfef6ec5a3.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0 | 0 | 0 | — |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | — |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | — |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | — |
| MedGemma-4B | Zero-shot | 6 | 0 | 0 | — |
| MedGemma-4B | SFT-Only | 11 | 0 | 0 | — |
| MedGemma-4B | Outcome-GRPO | 19 | 0 | 0 | — |
| MedGemma-4B | Occlusion-GRPO | 12 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only | 25 | 0 | 0 | — |
| MedGemma-4B | CausalDDx | 0 | 0 | 0 | — |
| HuatuoGPT-Vision-7B | External reference | 0 | 0 | 0 | — |
| Lingshu-7B | External reference | 0 | 0 | 0 | — |

| Model | Policy | BAcc | Abnormal Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 73.28 [68.90, 77.69] | 89.84 [87.10, 92.40] | 56.72 [48.28, 65.04] | 82.86 [79.87, 85.69] |
| Qwen3.5-9B | SFT-Only | 83.12 [80.31, 85.69] | 70.72 [66.67, 74.70] | 95.52 [91.54, 98.56] | 75.94 [72.48, 79.25] |
| Qwen3.5-9B | Outcome-GRPO | 83.07 [80.13, 85.83] | 72.11 [68.14, 76.00] | 94.03 [89.55, 97.74] | 76.73 [73.43, 80.03] |
| Qwen3.5-9B | Occlusion-GRPO | 84.34 [81.52, 86.97] | 73.90 [70.00, 77.69] | 94.78 [90.60, 98.36] | 78.30 [75.00, 81.45] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 84.07 [81.13, 86.78] | 74.10 [70.18, 77.89] | 94.03 [89.55, 97.74] | 78.30 [75.00, 81.45] |
| Qwen3.5-9B | CausalDDx | 83.52 [80.74, 86.10] | 71.51 [67.52, 75.41] | 95.52 [91.61, 98.59] | 76.57 [73.27, 79.87] |
| MedGemma-4B | Zero-shot | 83.07 [79.63, 86.26] | 78.09 [74.35, 81.69] | 88.06 [82.11, 93.33] | 80.19 [77.04, 83.18] |
| MedGemma-4B | SFT-Only | 83.12 [80.75, 85.36] | 67.73 [63.60, 71.77] | 98.51 [96.15, 100.00] | 74.21 [70.75, 77.67] |
| MedGemma-4B | Outcome-GRPO | 84.12 [81.41, 86.61] | 72.71 [68.67, 76.48] | 95.52 [91.78, 98.56] | 77.52 [74.21, 80.66] |
| MedGemma-4B | Occlusion-GRPO | 85.24 [82.48, 87.75] | 75.70 [71.85, 79.40] | 94.78 [90.83, 98.36] | 79.72 [76.57, 82.86] |
| MedGemma-4B | CausalDDx-GRPO-only | 83.69 [81.03, 86.12] | 71.12 [67.06, 75.00] | 96.27 [92.70, 99.22] | 76.42 [73.11, 79.56] |
| MedGemma-4B | CausalDDx | 84.94 [82.18, 87.47] | 75.10 [71.15, 78.82] | 94.78 [90.83, 98.36] | 79.25 [76.10, 82.39] |
| HuatuoGPT-Vision-7B | External reference | 78.45 [74.36, 82.45] | 79.28 [75.66, 82.72] | 77.61 [70.40, 84.73] | 78.93 [75.63, 82.08] |
| Lingshu-7B | External reference | 79.28 [76.59, 81.77] | 61.55 [57.26, 65.72] | 97.01 [93.75, 99.31] | 69.03 [65.41, 72.64] |

| Backbone | Reference | BAcc | Abnormal Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.45 [-0.49, +1.67] | -0.60 [-1.38, +0.00] | +1.49 [+0.00, +3.82] | -0.16 [-0.79, +0.47] |
| Qwen3.5-9B | Occlusion-GRPO | -0.82 [-1.74, +0.25] | -2.39 [-3.79, -1.17] | +0.75 [+0.00, +2.46] | -1.73 [-2.83, -0.63] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -0.55 [-1.68, +0.81] | -2.59 [-4.05, -1.23] | +1.49 [+0.00, +3.82] | -1.73 [-2.99, -0.63] |
| MedGemma-4B | Outcome-GRPO | +0.82 [-0.25, +1.80] | +2.39 [+1.00, +3.93] | -0.75 [-2.44, +0.00] | +1.73 [+0.63, +2.99] |
| MedGemma-4B | Occlusion-GRPO | -0.30 [-1.12, +0.50] | -0.60 [-2.24, +1.00] | +0.00 [+0.00, +0.00] | -0.47 [-1.73, +0.79] |
| MedGemma-4B | CausalDDx-GRPO-only | +1.25 [-0.21, +2.55] | +3.98 [+2.25, +5.94] | -1.49 [-3.85, +0.00] | +2.83 [+1.42, +4.40] |

| Model | Policy | Invalid | Macro-F1 |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0.00 [0.00, 0.00] | 73.73 [69.41, 77.84] |
| Qwen3.5-9B | SFT-Only | 0.00 [0.00, 0.00] | 72.43 [68.61, 76.13] |
| Qwen3.5-9B | Outcome-GRPO | 0.00 [0.00, 0.00] | 73.01 [69.19, 76.67] |
| Qwen3.5-9B | Occlusion-GRPO | 0.00 [0.00, 0.00] | 74.56 [70.76, 78.17] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0.00 [0.00, 0.00] | 74.48 [70.67, 78.12] |
| Qwen3.5-9B | CausalDDx | 0.00 [0.00, 0.00] | 73.01 [69.22, 76.66] |
| MedGemma-4B | Zero-shot | 0.94 [0.31, 1.73] | 76.22 [72.42, 79.75] |
| MedGemma-4B | SFT-Only | 1.73 [0.79, 2.83] | 71.91 [68.15, 75.57] |
| MedGemma-4B | Outcome-GRPO | 2.99 [1.73, 4.40] | 75.45 [71.78, 78.98] |
| MedGemma-4B | Occlusion-GRPO | 1.89 [0.94, 2.99] | 76.93 [73.23, 80.43] |
| MedGemma-4B | CausalDDx-GRPO-only | 3.93 [2.52, 5.50] | 74.96 [71.29, 78.52] |
| MedGemma-4B | CausalDDx | 0.00 [0.00, 0.00] | 75.45 [71.81, 79.04] |
| HuatuoGPT-Vision-7B | External reference | 0.00 [0.00, 0.00] | 73.21 [69.17, 77.04] |
| Lingshu-7B | External reference | 0.00 [0.00, 0.00] | 66.36 [62.49, 70.12] |

| Backbone | Reference | Invalid | Macro-F1 |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.00 [+0.00, +0.00] | -0.00 [-0.74, +0.82] |
| Qwen3.5-9B | Occlusion-GRPO | +0.00 [+0.00, +0.00] | -1.54 [-2.67, -0.48] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | -1.47 [-2.71, -0.29] |
| MedGemma-4B | Outcome-GRPO | -2.99 [-4.40, -1.73] | -0.00 [-0.97, +0.98] |
| MedGemma-4B | Occlusion-GRPO | -1.89 [-2.99, -0.94] | -1.48 [-2.70, -0.36] |
| MedGemma-4B | CausalDDx-GRPO-only | -3.93 [-5.50, -2.52] | +0.49 [-0.79, +1.81] |

### RFMiD screening · Screened cohort · Structured

636 observations in 636 groups. ID order 77b6a9f4188aa770156fc92067561c0f2c1da3cba6ff3b6428f5daaff75c5a96. Group order 32681ef372d0c50d4174aafdecce87d87e3b5e0895eb017ad7c888c34fef6b70. Draws d7e95077544eb66be9fee3dd5d59355dca075a5bbdb7b920421db0dfef6ec5a3.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 76 | 76 | 76 | 63 |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | 0 |
| MedGemma-4B | Zero-shot | 2 | 1 | 1 | 1 |
| MedGemma-4B | SFT-Only | 8 | 0 | 0 | 0 |
| MedGemma-4B | Outcome-GRPO | 1 | 0 | 0 | 0 |
| MedGemma-4B | Occlusion-GRPO | 50 | 50 | 50 | 128 |
| MedGemma-4B | CausalDDx-GRPO-only | 1 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx | 0 | 0 | 0 | 0 |
| HuatuoGPT-Vision-7B | External reference | 11 | 11 | 11 | 0 |
| Lingshu-7B | External reference | 2 | 0 | 0 | 435 |

| Model | Policy | BAcc | Abnormal Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 68.87 [64.30, 73.43] | 74.30 [70.36, 78.04] | 63.43 [55.38, 71.63] | 72.01 [68.40, 75.47] |
| Qwen3.5-9B | SFT-Only | 65.19 [60.57, 69.78] | 72.91 [68.97, 76.77] | 57.46 [49.17, 65.93] | 69.65 [66.04, 73.27] |
| Qwen3.5-9B | Outcome-GRPO | 67.38 [62.78, 71.87] | 74.30 [70.38, 78.04] | 60.45 [52.10, 68.53] | 71.38 [67.77, 74.84] |
| Qwen3.5-9B | Occlusion-GRPO | 67.82 [63.23, 72.22] | 70.72 [66.67, 74.65] | 64.93 [56.72, 72.92] | 69.50 [65.72, 72.96] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 79.34 [75.39, 83.07] | 78.09 [74.35, 81.64] | 80.60 [73.53, 87.16] | 78.62 [75.31, 81.76] |
| Qwen3.5-9B | CausalDDx | 79.27 [75.48, 82.89] | 75.70 [71.83, 79.38] | 82.84 [76.22, 89.04] | 77.20 [73.90, 80.35] |
| MedGemma-4B | Zero-shot | 80.53 [77.13, 83.69] | 71.51 [67.47, 75.46] | 89.55 [84.00, 94.48] | 75.31 [71.86, 78.62] |
| MedGemma-4B | SFT-Only | 62.32 [57.50, 66.90] | 67.93 [63.69, 71.93] | 56.72 [48.06, 65.08] | 65.57 [61.79, 69.18] |
| MedGemma-4B | Outcome-GRPO | 73.62 [69.43, 77.82] | 74.10 [70.25, 77.76] | 73.13 [65.62, 80.65] | 73.90 [70.60, 77.20] |
| MedGemma-4B | Occlusion-GRPO | 61.64 [57.06, 66.21] | 55.38 [51.12, 59.72] | 67.91 [59.84, 75.94] | 58.02 [54.25, 61.95] |
| MedGemma-4B | CausalDDx-GRPO-only | 78.97 [75.12, 82.55] | 75.10 [71.19, 78.73] | 82.84 [76.15, 88.98] | 76.73 [73.27, 79.87] |
| MedGemma-4B | CausalDDx | 76.08 [71.94, 79.84] | 72.31 [68.35, 76.17] | 79.85 [72.73, 86.40] | 73.90 [70.44, 77.20] |
| HuatuoGPT-Vision-7B | External reference | 68.15 [63.64, 72.61] | 87.05 [83.99, 89.84] | 49.25 [40.71, 58.02] | 79.09 [75.79, 82.23] |
| Lingshu-7B | External reference | 81.43 [78.59, 84.03] | 67.33 [63.13, 71.40] | 95.52 [91.61, 98.58] | 73.27 [69.81, 76.73] |

| Backbone | Reference | BAcc | Abnormal Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +11.89 [+7.44, +16.29] | +1.39 [-1.38, +4.14] | +22.39 [+13.91, +30.94] | +5.82 [+2.99, +8.65] |
| Qwen3.5-9B | Occlusion-GRPO | +11.45 [+6.65, +16.23] | +4.98 [+2.00, +8.07] | +17.91 [+8.87, +27.10] | +7.70 [+4.56, +10.85] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -0.08 [-3.13, +2.95] | -2.39 [-4.57, -0.20] | +2.24 [-3.42, +8.03] | -1.42 [-3.46, +0.63] |
| MedGemma-4B | Outcome-GRPO | +2.46 [-2.26, +7.11] | -1.79 [-5.46, +1.86] | +6.72 [-2.21, +15.25] | +0.00 [-3.46, +3.46] |
| MedGemma-4B | Occlusion-GRPO | +14.44 [+9.30, +19.51] | +16.93 [+12.11, +21.70] | +11.94 [+2.88, +21.01] | +15.88 [+11.64, +19.97] |
| MedGemma-4B | CausalDDx-GRPO-only | -2.89 [-6.08, +0.23] | -2.79 [-6.07, +0.40] | -2.99 [-8.57, +2.36] | -2.83 [-5.66, -0.16] |

| Model | Policy | Invalid | Macro-F1 |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 11.95 [9.43, 14.47] | 70.59 [66.32, 74.63] |
| Qwen3.5-9B | SFT-Only | 0.00 [0.00, 0.00] | 61.76 [57.67, 65.84] |
| Qwen3.5-9B | Outcome-GRPO | 0.00 [0.00, 0.00] | 63.74 [59.56, 67.75] |
| Qwen3.5-9B | Occlusion-GRPO | 0.00 [0.00, 0.00] | 62.91 [58.76, 66.81] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0.00 [0.00, 0.00] | 73.29 [69.32, 76.99] |
| Qwen3.5-9B | CausalDDx | 0.00 [0.00, 0.00] | 72.23 [68.34, 75.91] |
| MedGemma-4B | Zero-shot | 0.31 [0.00, 0.79] | 71.41 [67.56, 75.04] |
| MedGemma-4B | SFT-Only | 1.26 [0.47, 2.20] | 58.78 [54.63, 62.73] |
| MedGemma-4B | Outcome-GRPO | 0.16 [0.00, 0.47] | 68.00 [64.04, 71.88] |
| MedGemma-4B | Occlusion-GRPO | 7.86 [5.82, 10.06] | 56.54 [52.45, 60.55] |
| MedGemma-4B | CausalDDx-GRPO-only | 0.16 [0.00, 0.47] | 71.88 [67.87, 75.53] |
| MedGemma-4B | CausalDDx | 0.00 [0.00, 0.00] | 68.85 [64.83, 72.70] |
| HuatuoGPT-Vision-7B | External reference | 1.73 [0.79, 2.83] | 69.38 [64.88, 73.66] |
| Lingshu-7B | External reference | 0.31 [0.00, 0.79] | 70.14 [66.36, 73.84] |

| Backbone | Reference | Invalid | Macro-F1 |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.00 [+0.00, +0.00] | +8.49 [+4.98, +12.01] |
| Qwen3.5-9B | Occlusion-GRPO | +0.00 [+0.00, +0.00] | +9.32 [+5.68, +12.99] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | -1.06 [-3.48, +1.33] |
| MedGemma-4B | Outcome-GRPO | -0.16 [-0.47, +0.00] | +0.86 [-2.97, +4.65] |
| MedGemma-4B | Occlusion-GRPO | -7.86 [-10.06, -5.82] | +12.31 [+8.11, +16.44] |
| MedGemma-4B | CausalDDx-GRPO-only | -0.16 [-0.47, +0.00] | -3.02 [-5.95, -0.17] |

### RFMiD screening · Screened cohort · C2a

636 observations in 636 groups. ID order 77b6a9f4188aa770156fc92067561c0f2c1da3cba6ff3b6428f5daaff75c5a96. Group order 32681ef372d0c50d4174aafdecce87d87e3b5e0895eb017ad7c888c34fef6b70. Draws d7e95077544eb66be9fee3dd5d59355dca075a5bbdb7b920421db0dfef6ec5a3.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 76 | 76 | 76 | 63 |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | 0 |
| MedGemma-4B | Zero-shot | 2 | 1 | 1 | 1 |
| MedGemma-4B | SFT-Only | 8 | 0 | 0 | 0 |
| MedGemma-4B | Outcome-GRPO | 1 | 0 | 0 | 0 |
| MedGemma-4B | Occlusion-GRPO | 50 | 50 | 50 | 128 |
| MedGemma-4B | CausalDDx-GRPO-only | 1 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx | 0 | 0 | 0 | 0 |
| HuatuoGPT-Vision-7B | External reference | 11 | 11 | 11 | 0 |
| Lingshu-7B | External reference | 2 | 0 | 0 | 435 |

| Model | Policy | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 85.78 [82.24, 89.08] | 95.56 [94.01, 96.95] | 61.19 [49.25, 69.23] | 90.04 [90.00, 90.58] |
| Qwen3.5-9B | SFT-Only | 77.41 [73.51, 81.22] | 93.48 [91.80, 95.00] | 32.84 [23.33, 42.66] | 90.04 [90.00, 90.59] |
| Qwen3.5-9B | Outcome-GRPO | 82.24 [78.84, 85.49] | 95.10 [93.72, 96.32] | 32.09 [22.83, 45.83] | 90.04 [90.00, 90.59] |
| Qwen3.5-9B | Occlusion-GRPO | 84.72 [81.55, 87.67] | 95.83 [94.61, 96.90] | 41.79 [32.62, 51.83] | 90.04 [90.00, 90.59] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 86.06 [83.09, 88.82] | 96.26 [95.17, 97.22] | 49.25 [34.56, 62.02] | 90.04 [90.00, 90.58] |
| Qwen3.5-9B | CausalDDx | 83.86 [80.70, 86.84] | 95.68 [94.48, 96.76] | 41.04 [26.36, 51.56] | 90.04 [90.00, 90.59] |
| MedGemma-4B | Zero-shot | 89.31 [86.44, 91.84] | 96.95 [95.86, 97.88] | 65.67 [55.12, 75.18] | 90.04 [90.00, 90.59] |
| MedGemma-4B | SFT-Only | 70.95 [66.73, 75.04] | 91.53 [89.57, 93.32] | 23.88 [14.62, 33.09] | 90.04 [90.00, 90.60] |
| MedGemma-4B | Outcome-GRPO | 82.59 [79.41, 85.59] | 95.47 [94.28, 96.54] | 28.36 [18.12, 39.42] | 90.04 [90.00, 90.58] |
| MedGemma-4B | Occlusion-GRPO | 85.14 [81.98, 87.97] | 95.93 [94.73, 96.96] | 49.25 [37.98, 59.56] | 90.04 [90.00, 90.59] |
| MedGemma-4B | CausalDDx-GRPO-only | 90.53 [88.10, 92.72] | 97.57 [96.76, 98.25] | 64.18 [49.60, 77.12] | 90.04 [90.00, 90.91] |
| MedGemma-4B | CausalDDx | 89.61 [87.11, 91.91] | 97.31 [96.45, 98.05] | 54.48 [43.36, 69.11] | 90.04 [90.00, 91.31] |
| HuatuoGPT-Vision-7B | External reference | 72.02 [65.93, 77.90] | 86.16 [82.25, 90.07] | 51.49 [41.04, 61.03] | 90.04 [90.00, 90.59] |
| Lingshu-7B | External reference | 90.74 [88.01, 93.16] | 97.29 [96.23, 98.19] | 73.13 [64.84, 81.68] | 90.04 [90.00, 90.59] |

| Backbone | Reference | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +1.61 [-0.37, +3.67] | +0.58 [+0.03, +1.16] | +8.96 [-6.67, +17.32] | +0.00 [-0.41, +0.41] |
| Qwen3.5-9B | Occlusion-GRPO | -0.87 [-3.09, +1.38] | -0.15 [-0.75, +0.48] | -0.75 [-15.67, +9.42] | +0.00 [-0.41, +0.41] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -2.21 [-3.55, -0.97] | -0.58 [-0.96, -0.25] | -8.21 [-19.05, +0.74] | +0.00 [-0.40, +0.41] |
| MedGemma-4B | Outcome-GRPO | +7.01 [+4.79, +9.36] | +1.84 [+1.19, +2.56] | +26.12 [+15.27, +39.73] | +0.00 [-0.40, +1.18] |
| MedGemma-4B | Occlusion-GRPO | +4.47 [+2.09, +6.91] | +1.38 [+0.69, +2.17] | +5.22 [-5.74, +19.38] | +0.00 [-0.40, +1.18] |
| MedGemma-4B | CausalDDx-GRPO-only | -0.92 [-1.90, -0.01] | -0.26 [-0.54, -0.01] | -9.70 [-17.86, +1.74] | +0.00 [-0.77, +1.03] |

| Model | Policy | Empty obs |
| --- | --- | ---: |
| Qwen3.5-9B | Zero-shot | 9.91 [7.70, 12.26] |
| Qwen3.5-9B | SFT-Only | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Outcome-GRPO | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Occlusion-GRPO | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx | 0.00 [0.00, 0.00] |
| MedGemma-4B | Zero-shot | 0.16 [0.00, 0.47] |
| MedGemma-4B | SFT-Only | 0.00 [0.00, 0.00] |
| MedGemma-4B | Outcome-GRPO | 0.00 [0.00, 0.00] |
| MedGemma-4B | Occlusion-GRPO | 20.13 [17.14, 23.43] |
| MedGemma-4B | CausalDDx-GRPO-only | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx | 0.00 [0.00, 0.00] |
| HuatuoGPT-Vision-7B | External reference | 0.00 [0.00, 0.00] |
| Lingshu-7B | External reference | 68.40 [64.78, 71.86] |

| Backbone | Reference | Empty obs |
| --- | --- | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Occlusion-GRPO | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Outcome-GRPO | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Occlusion-GRPO | -20.13 [-23.43, -17.14] |
| MedGemma-4B | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |

### RFMiD findings · Official cohort · Raw

15,360 observations in 640 groups. ID order 8ab3d4263807a645ef82e2ebdef6355b274b535d82a477f184f782c1590ec21c. Group order a1ba80846e2e491260f34fd6edecf600852dbfc5ce9b8133c287b0bbb4a1a3bf. Draws 20c0c0452919931e65e3072027f7dff2e58294aaa339750093233fee11577205.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0 | 1 | 0 | — |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | — |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | — |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | — |
| MedGemma-4B | Zero-shot | 32 | 0 | 0 | — |
| MedGemma-4B | SFT-Only | 0 | 0 | 0 | — |
| MedGemma-4B | Outcome-GRPO | 0 | 0 | 0 | — |
| MedGemma-4B | Occlusion-GRPO | 0 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only | 0 | 0 | 0 | — |
| MedGemma-4B | CausalDDx | 0 | 0 | 0 | — |
| HuatuoGPT-Vision-7B | External reference | 0 | 0 | 0 | — |
| Lingshu-7B | External reference | 0 | 0 | 0 | — |

| Model | Policy | Pos. F1 | Neg. Spec. | Acc | BAcc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 21.57 [20.41, 22.77] | 76.01 [74.87, 77.16] | 76.09 [75.01, 77.18] | 76.97 [75.39, 78.54] |
| Qwen3.5-9B | SFT-Only | 28.94 [26.89, 30.96] | 90.78 [90.19, 91.38] | 89.16 [88.54, 89.79] | 71.55 [69.69, 73.40] |
| Qwen3.5-9B | Outcome-GRPO | 25.56 [23.98, 27.16] | 85.90 [85.20, 86.59] | 84.87 [84.17, 85.57] | 73.73 [71.95, 75.52] |
| Qwen3.5-9B | Occlusion-GRPO | 23.78 [22.41, 25.16] | 81.74 [80.92, 82.55] | 81.22 [80.42, 82.01] | 75.59 [73.85, 77.34] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 27.16 [25.39, 28.99] | 88.49 [87.86, 89.14] | 87.15 [86.50, 87.81] | 72.64 [70.83, 74.51] |
| Qwen3.5-9B | CausalDDx | 23.93 [22.55, 25.36] | 82.20 [81.40, 83.00] | 81.62 [80.84, 82.40] | 75.36 [73.56, 77.16] |
| MedGemma-4B | Zero-shot | 14.51 [13.50, 15.54] | 82.16 [80.45, 83.85] | 80.36 [78.76, 81.95] | 60.83 [59.31, 62.41] |
| MedGemma-4B | SFT-Only | 8.70 [7.06, 10.37] | 92.59 [91.63, 93.51] | 89.20 [88.23, 90.13] | 52.39 [51.20, 53.64] |
| MedGemma-4B | Outcome-GRPO | 9.94 [8.46, 11.50] | 89.06 [87.88, 90.24] | 86.07 [84.89, 87.23] | 53.64 [52.20, 55.14] |
| MedGemma-4B | Occlusion-GRPO | 7.84 [6.19, 9.58] | 94.07 [93.29, 94.81] | 90.51 [89.69, 91.29] | 51.82 [50.77, 52.95] |
| MedGemma-4B | CausalDDx-GRPO-only | 9.00 [7.47, 10.61] | 90.85 [89.77, 91.90] | 87.63 [86.56, 88.67] | 52.68 [51.39, 54.04] |
| MedGemma-4B | CausalDDx | 10.01 [8.30, 11.82] | 92.02 [91.07, 92.95] | 88.76 [87.79, 89.70] | 53.42 [52.11, 54.82] |
| HuatuoGPT-Vision-7B | External reference | 11.88 [11.14, 12.62] | 54.48 [52.94, 56.00] | 55.20 [53.75, 56.64] | 63.04 [61.27, 64.81] |
| Lingshu-7B | External reference | 17.91 [16.48, 19.36] | 88.37 [87.19, 89.54] | 86.15 [85.03, 87.27] | 62.09 [60.43, 63.76] |

| Backbone | Reference | Pos. F1 | Neg. Spec. | Acc | BAcc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -1.63 [-2.34, -0.87] | -3.70 [-4.02, -3.39] | -3.25 [-3.57, -2.95] | +1.62 [+0.70, +2.62] |
| Qwen3.5-9B | Occlusion-GRPO | +0.15 [-0.32, +0.60] | +0.46 [+0.24, +0.69] | +0.40 [+0.19, +0.62] | -0.23 [-0.94, +0.47] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -3.23 [-4.32, -2.13] | -6.29 [-6.71, -5.87] | -5.53 [-5.95, -5.12] | +2.72 [+1.52, +3.99] |
| MedGemma-4B | Outcome-GRPO | +0.07 [-0.85, +0.98] | +2.96 [+2.55, +3.37] | +2.69 [+2.30, +3.09] | -0.22 [-1.02, +0.53] |
| MedGemma-4B | Occlusion-GRPO | +2.17 [+0.95, +3.49] | -2.05 [-2.39, -1.72] | -1.74 [-2.06, -1.43] | +1.60 [+0.72, +2.54] |
| MedGemma-4B | CausalDDx-GRPO-only | +1.01 [+0.24, +1.85] | +1.17 [+0.87, +1.48] | +1.13 [+0.85, +1.43] | +0.74 [+0.13, +1.39] |

| Model | Policy | Invalid | Pos. Recall |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0.00 [0.00, 0.00] | 77.93 [74.89, 80.98] |
| Qwen3.5-9B | SFT-Only | 0.00 [0.00, 0.00] | 52.31 [48.66, 55.97] |
| Qwen3.5-9B | Outcome-GRPO | 0.00 [0.00, 0.00] | 61.57 [58.02, 65.05] |
| Qwen3.5-9B | Occlusion-GRPO | 0.00 [0.00, 0.00] | 69.44 [66.01, 72.81] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0.00 [0.00, 0.00] | 56.79 [53.19, 60.43] |
| Qwen3.5-9B | CausalDDx | 0.00 [0.00, 0.00] | 68.52 [64.98, 71.99] |
| MedGemma-4B | Zero-shot | 0.21 [0.12, 0.32] | 39.51 [35.89, 43.21] |
| MedGemma-4B | SFT-Only | 0.00 [0.00, 0.00] | 12.19 [9.65, 14.81] |
| MedGemma-4B | Outcome-GRPO | 0.00 [0.00, 0.00] | 18.21 [15.24, 21.26] |
| MedGemma-4B | Occlusion-GRPO | 0.00 [0.00, 0.00] | 9.57 [7.41, 11.92] |
| MedGemma-4B | CausalDDx-GRPO-only | 0.00 [0.00, 0.00] | 14.51 [11.78, 17.36] |
| MedGemma-4B | CausalDDx | 0.00 [0.00, 0.00] | 14.81 [12.06, 17.70] |
| HuatuoGPT-Vision-7B | External reference | 0.00 [0.00, 0.00] | 71.60 [68.36, 74.88] |
| Lingshu-7B | External reference | 0.00 [0.00, 0.00] | 35.80 [32.10, 39.43] |

| Backbone | Reference | Invalid | Pos. Recall |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.00 [+0.00, +0.00] | +6.94 [+5.11, +8.94] |
| Qwen3.5-9B | Occlusion-GRPO | +0.00 [+0.00, +0.00] | -0.93 [-2.35, +0.47] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +11.73 [+9.34, +14.22] |
| MedGemma-4B | Outcome-GRPO | +0.00 [+0.00, +0.00] | -3.40 [-4.99, -1.91] |
| MedGemma-4B | Occlusion-GRPO | +0.00 [+0.00, +0.00] | +5.25 [+3.46, +7.15] |
| MedGemma-4B | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.31 [-0.93, +1.64] |

### RFMiD findings · Official cohort · Structured

15,360 observations in 640 groups. ID order 8ab3d4263807a645ef82e2ebdef6355b274b535d82a477f184f782c1590ec21c. Group order a1ba80846e2e491260f34fd6edecf600852dbfc5ce9b8133c287b0bbb4a1a3bf. Draws 20c0c0452919931e65e3072027f7dff2e58294aaa339750093233fee11577205.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 875 | 875 | 875 | 782 |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | 0 |
| MedGemma-4B | Zero-shot | 120 | 12 | 12 | 200 |
| MedGemma-4B | SFT-Only | 0 | 0 | 0 | 0 |
| MedGemma-4B | Outcome-GRPO | 0 | 0 | 0 | 0 |
| MedGemma-4B | Occlusion-GRPO | 584 | 584 | 584 | 626 |
| MedGemma-4B | CausalDDx-GRPO-only | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx | 0 | 0 | 0 | 0 |
| HuatuoGPT-Vision-7B | External reference | 32 | 32 | 32 | 0 |
| Lingshu-7B | External reference | 17 | 7 | 7 | 8377 |

| Model | Policy | Pos. F1 | Neg. Spec. | Acc | BAcc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 17.22 [16.24, 18.21] | 67.10 [65.73, 68.47] | 67.64 [66.34, 68.95] | 73.44 [71.83, 75.04] |
| Qwen3.5-9B | SFT-Only | 30.74 [28.52, 32.94] | 92.28 [91.75, 92.83] | 90.49 [89.93, 91.08] | 71.14 [69.29, 72.99] |
| Qwen3.5-9B | Outcome-GRPO | 26.50 [24.78, 28.23] | 87.23 [86.57, 87.90] | 86.06 [85.38, 86.75] | 73.40 [71.56, 75.20] |
| Qwen3.5-9B | Occlusion-GRPO | 24.69 [23.26, 26.14] | 83.03 [82.22, 83.84] | 82.41 [81.60, 83.22] | 75.70 [73.91, 77.45] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 28.75 [26.81, 30.70] | 89.87 [89.29, 90.49] | 88.42 [87.81, 89.05] | 72.64 [70.76, 74.48] |
| Qwen3.5-9B | CausalDDx | 25.70 [24.15, 27.27] | 85.18 [84.43, 85.93] | 84.30 [83.57, 85.05] | 74.77 [72.96, 76.54] |
| MedGemma-4B | Zero-shot | 14.01 [13.01, 15.03] | 80.86 [79.17, 82.56] | 79.15 [77.55, 80.74] | 60.57 [58.98, 62.20] |
| MedGemma-4B | SFT-Only | 9.02 [7.06, 11.04] | 95.63 [95.00, 96.23] | 91.99 [91.31, 92.64] | 52.52 [51.45, 53.64] |
| MedGemma-4B | Outcome-GRPO | 9.79 [7.89, 11.79] | 94.50 [93.77, 95.20] | 91.00 [90.24, 91.74] | 53.04 [51.87, 54.29] |
| MedGemma-4B | Occlusion-GRPO | 5.97 [4.62, 7.39] | 91.37 [90.49, 92.22] | 87.90 [86.99, 88.79] | 50.24 [49.16, 51.38] |
| MedGemma-4B | CausalDDx-GRPO-only | 8.88 [7.00, 10.80] | 95.04 [94.37, 95.70] | 91.45 [90.72, 92.15] | 52.46 [51.37, 53.59] |
| MedGemma-4B | CausalDDx | 10.65 [8.75, 12.64] | 94.38 [93.64, 95.10] | 90.94 [90.16, 91.68] | 53.59 [52.40, 54.86] |
| HuatuoGPT-Vision-7B | External reference | 9.28 [8.81, 9.76] | 18.92 [17.69, 20.17] | 22.10 [20.98, 23.23] | 56.68 [55.70, 57.67] |
| Lingshu-7B | External reference | 15.16 [14.15, 16.15] | 79.62 [78.10, 81.13] | 78.21 [76.80, 79.62] | 62.88 [61.13, 64.61] |

| Backbone | Reference | Pos. F1 | Neg. Spec. | Acc | BAcc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -0.80 [-1.51, -0.07] | -2.05 [-2.30, -1.80] | -1.76 [-2.01, -1.51] | +1.37 [+0.55, +2.24] |
| Qwen3.5-9B | Occlusion-GRPO | +1.01 [+0.30, +1.68] | +2.15 [+1.90, +2.42] | +1.89 [+1.63, +2.16] | -0.93 [-1.89, -0.04] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -3.05 [-4.15, -1.94] | -4.69 [-5.07, -4.31] | -4.11 [-4.49, -3.74] | +2.13 [+1.01, +3.29] |
| MedGemma-4B | Outcome-GRPO | +0.86 [-0.01, +1.80] | -0.12 [-0.34, +0.10] | -0.07 [-0.28, +0.16] | +0.56 [+0.01, +1.14] |
| MedGemma-4B | Occlusion-GRPO | +4.69 [+3.23, +6.20] | +3.01 [+2.49, +3.55] | +3.04 [+2.54, +3.57] | +3.36 [+2.39, +4.34] |
| MedGemma-4B | CausalDDx-GRPO-only | +1.77 [+0.66, +3.02] | -0.67 [-0.88, -0.46] | -0.51 [-0.72, -0.32] | +1.13 [+0.45, +1.89] |

| Model | Policy | Invalid | Pos. Recall |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 5.70 [5.35, 6.05] | 79.78 [76.78, 82.78] |
| Qwen3.5-9B | SFT-Only | 0.00 [0.00, 0.00] | 50.00 [46.33, 53.62] |
| Qwen3.5-9B | Outcome-GRPO | 0.00 [0.00, 0.00] | 59.57 [55.98, 63.07] |
| Qwen3.5-9B | Occlusion-GRPO | 0.00 [0.00, 0.00] | 68.36 [64.93, 71.70] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0.00 [0.00, 0.00] | 55.40 [51.74, 58.97] |
| Qwen3.5-9B | CausalDDx | 0.00 [0.00, 0.00] | 64.35 [60.82, 67.82] |
| MedGemma-4B | Zero-shot | 0.78 [0.63, 0.94] | 40.28 [36.60, 43.96] |
| MedGemma-4B | SFT-Only | 0.00 [0.00, 0.00] | 9.41 [7.23, 11.69] |
| MedGemma-4B | Outcome-GRPO | 0.00 [0.00, 0.00] | 11.57 [9.16, 14.12] |
| MedGemma-4B | Occlusion-GRPO | 3.80 [3.33, 4.32] | 9.10 [7.00, 11.41] |
| MedGemma-4B | CausalDDx-GRPO-only | 0.00 [0.00, 0.00] | 9.88 [7.61, 12.21] |
| MedGemma-4B | CausalDDx | 0.00 [0.00, 0.00] | 12.81 [10.34, 15.45] |
| HuatuoGPT-Vision-7B | External reference | 0.21 [0.14, 0.29] | 94.44 [92.68, 96.13] |
| Lingshu-7B | External reference | 0.11 [0.06, 0.16] | 46.14 [42.28, 49.92] |

| Backbone | Reference | Invalid | Pos. Recall |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.00 [+0.00, +0.00] | +4.78 [+3.19, +6.51] |
| Qwen3.5-9B | Occlusion-GRPO | +0.00 [+0.00, +0.00] | -4.01 [-5.94, -2.27] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +8.95 [+6.75, +11.24] |
| MedGemma-4B | Outcome-GRPO | +0.00 [+0.00, +0.00] | +1.23 [+0.15, +2.38] |
| MedGemma-4B | Occlusion-GRPO | -3.80 [-4.32, -3.33] | +3.70 [+1.84, +5.62] |
| MedGemma-4B | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +2.93 [+1.57, +4.44] |

### RFMiD findings · Screened cohort · Raw

15,264 observations in 636 groups. ID order f0adfc87b50c894905db4c36a7dc450e6e16476a93d4a30524fe3b79ac3e82dd. Group order 2edd60d3c9d5721ee42d183378595dcff5e29165e9404417b5334a61968d5b5e. Draws 79110370ef8c21664d67a31b193119c5d5cec33832ca6dc9f6add894e41ab77b.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0 | 1 | 0 | — |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | — |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | — |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | — |
| MedGemma-4B | Zero-shot | 32 | 0 | 0 | — |
| MedGemma-4B | SFT-Only | 0 | 0 | 0 | — |
| MedGemma-4B | Outcome-GRPO | 0 | 0 | 0 | — |
| MedGemma-4B | Occlusion-GRPO | 0 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only | 0 | 0 | 0 | — |
| MedGemma-4B | CausalDDx | 0 | 0 | 0 | — |
| HuatuoGPT-Vision-7B | External reference | 0 | 0 | 0 | — |
| Lingshu-7B | External reference | 0 | 0 | 0 | — |

| Model | Policy | Pos. F1 | Neg. Spec. | Acc | BAcc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 21.58 [20.38, 22.78] | 76.06 [74.90, 77.22] | 76.14 [75.05, 77.25] | 77.05 [75.47, 78.59] |
| Qwen3.5-9B | SFT-Only | 28.92 [26.87, 30.98] | 90.79 [90.18, 91.41] | 89.18 [88.55, 89.82] | 71.57 [69.70, 73.47] |
| Qwen3.5-9B | Outcome-GRPO | 25.60 [23.97, 27.23] | 85.94 [85.24, 86.65] | 84.92 [84.22, 85.63] | 73.81 [71.98, 75.65] |
| Qwen3.5-9B | Occlusion-GRPO | 23.82 [22.45, 25.25] | 81.78 [80.96, 82.60] | 81.27 [80.46, 82.08] | 75.70 [73.92, 77.42] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 27.15 [25.30, 29.00] | 88.50 [87.86, 89.15] | 87.17 [86.50, 87.85] | 72.68 [70.79, 74.58] |
| Qwen3.5-9B | CausalDDx | 23.96 [22.55, 25.40] | 82.23 [81.43, 83.04] | 81.66 [80.88, 82.46] | 75.46 [73.66, 77.23] |
| MedGemma-4B | Zero-shot | 14.52 [13.50, 15.56] | 82.11 [80.35, 83.84] | 80.33 [78.67, 81.94] | 60.91 [59.34, 62.50] |
| MedGemma-4B | SFT-Only | 8.73 [7.09, 10.42] | 92.55 [91.58, 93.50] | 89.18 [88.19, 90.12] | 52.43 [51.23, 53.68] |
| MedGemma-4B | Outcome-GRPO | 9.91 [8.40, 11.50] | 89.04 [87.82, 90.23] | 86.06 [84.83, 87.26] | 53.63 [52.20, 55.19] |
| MedGemma-4B | Occlusion-GRPO | 7.87 [6.18, 9.61] | 94.04 [93.24, 94.80] | 90.49 [89.66, 91.29] | 51.85 [50.77, 52.98] |
| MedGemma-4B | CausalDDx-GRPO-only | 8.95 [7.39, 10.57] | 90.82 [89.73, 91.87] | 87.60 [86.52, 88.67] | 52.65 [51.34, 54.05] |
| MedGemma-4B | CausalDDx | 9.96 [8.26, 11.75] | 91.99 [91.02, 92.93] | 88.74 [87.76, 89.69] | 53.39 [52.09, 54.81] |
| HuatuoGPT-Vision-7B | External reference | 11.86 [11.10, 12.60] | 54.47 [52.94, 55.99] | 55.20 [53.74, 56.66] | 63.06 [61.27, 64.81] |
| Lingshu-7B | External reference | 17.98 [16.52, 19.44] | 88.39 [87.18, 89.60] | 86.19 [85.03, 87.32] | 62.19 [60.53, 63.88] |

| Backbone | Reference | Pos. F1 | Neg. Spec. | Acc | BAcc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -1.64 [-2.38, -0.87] | -3.71 [-4.03, -3.40] | -3.26 [-3.57, -2.95] | +1.65 [+0.72, +2.69] |
| Qwen3.5-9B | Occlusion-GRPO | +0.14 [-0.33, +0.59] | +0.45 [+0.23, +0.67] | +0.39 [+0.18, +0.60] | -0.24 [-0.95, +0.46] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -3.19 [-4.30, -2.06] | -6.26 [-6.69, -5.83] | -5.50 [-5.92, -5.08] | +2.79 [+1.55, +4.09] |
| MedGemma-4B | Outcome-GRPO | +0.05 [-0.89, +0.94] | +2.95 [+2.55, +3.38] | +2.69 [+2.31, +3.09] | -0.24 [-1.05, +0.51] |
| MedGemma-4B | Occlusion-GRPO | +2.09 [+0.88, +3.39] | -2.04 [-2.38, -1.71] | -1.74 [-2.06, -1.43] | +1.55 [+0.67, +2.49] |
| MedGemma-4B | CausalDDx-GRPO-only | +1.01 [+0.23, +1.83] | +1.18 [+0.88, +1.49] | +1.14 [+0.86, +1.43] | +0.74 [+0.12, +1.39] |

| Model | Policy | Invalid | Pos. Recall |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0.00 [0.00, 0.00] | 78.04 [75.00, 81.03] |
| Qwen3.5-9B | SFT-Only | 0.00 [0.00, 0.00] | 52.34 [48.63, 56.08] |
| Qwen3.5-9B | Outcome-GRPO | 0.00 [0.00, 0.00] | 61.68 [58.07, 65.32] |
| Qwen3.5-9B | Occlusion-GRPO | 0.00 [0.00, 0.00] | 69.63 [66.17, 72.96] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0.00 [0.00, 0.00] | 56.85 [53.16, 60.54] |
| Qwen3.5-9B | CausalDDx | 0.00 [0.00, 0.00] | 68.69 [65.17, 72.14] |
| MedGemma-4B | Zero-shot | 0.21 [0.12, 0.32] | 39.72 [35.96, 43.38] |
| MedGemma-4B | SFT-Only | 0.00 [0.00, 0.00] | 12.31 [9.73, 15.01] |
| MedGemma-4B | Outcome-GRPO | 0.00 [0.00, 0.00] | 18.22 [15.29, 21.38] |
| MedGemma-4B | Occlusion-GRPO | 0.00 [0.00, 0.00] | 9.66 [7.44, 12.00] |
| MedGemma-4B | CausalDDx-GRPO-only | 0.00 [0.00, 0.00] | 14.49 [11.73, 17.38] |
| MedGemma-4B | CausalDDx | 0.00 [0.00, 0.00] | 14.80 [12.09, 17.70] |
| HuatuoGPT-Vision-7B | External reference | 0.00 [0.00, 0.00] | 71.65 [68.31, 74.92] |
| Lingshu-7B | External reference | 0.00 [0.00, 0.00] | 35.98 [32.28, 39.74] |

| Backbone | Reference | Invalid | Pos. Recall |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.00 [+0.00, +0.00] | +7.01 [+5.14, +9.08] |
| Qwen3.5-9B | Occlusion-GRPO | +0.00 [+0.00, +0.00] | -0.93 [-2.34, +0.47] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +11.84 [+9.43, +14.44] |
| MedGemma-4B | Outcome-GRPO | +0.00 [+0.00, +0.00] | -3.43 [-5.05, -1.92] |
| MedGemma-4B | Occlusion-GRPO | +0.00 [+0.00, +0.00] | +5.14 [+3.37, +7.03] |
| MedGemma-4B | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.31 [-0.95, +1.63] |

### RFMiD findings · Screened cohort · Structured

15,264 observations in 636 groups. ID order f0adfc87b50c894905db4c36a7dc450e6e16476a93d4a30524fe3b79ac3e82dd. Group order 2edd60d3c9d5721ee42d183378595dcff5e29165e9404417b5334a61968d5b5e. Draws 79110370ef8c21664d67a31b193119c5d5cec33832ca6dc9f6add894e41ab77b.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 867 | 867 | 867 | 774 |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | 0 |
| MedGemma-4B | Zero-shot | 120 | 12 | 12 | 199 |
| MedGemma-4B | SFT-Only | 0 | 0 | 0 | 0 |
| MedGemma-4B | Outcome-GRPO | 0 | 0 | 0 | 0 |
| MedGemma-4B | Occlusion-GRPO | 582 | 582 | 582 | 624 |
| MedGemma-4B | CausalDDx-GRPO-only | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx | 0 | 0 | 0 | 0 |
| HuatuoGPT-Vision-7B | External reference | 32 | 32 | 32 | 0 |
| Lingshu-7B | External reference | 16 | 7 | 7 | 8326 |

| Model | Policy | Pos. F1 | Neg. Spec. | Acc | BAcc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 17.20 [16.20, 18.21] | 67.11 [65.73, 68.48] | 67.65 [66.33, 68.96] | 73.51 [71.89, 75.10] |
| Qwen3.5-9B | SFT-Only | 30.80 [28.59, 33.05] | 92.29 [91.74, 92.84] | 90.52 [89.94, 91.11] | 71.22 [69.34, 73.13] |
| Qwen3.5-9B | Outcome-GRPO | 26.51 [24.76, 28.29] | 87.25 [86.57, 87.94] | 86.09 [85.40, 86.79] | 73.45 [71.63, 75.34] |
| Qwen3.5-9B | Occlusion-GRPO | 24.73 [23.27, 26.23] | 83.07 [82.25, 83.88] | 82.46 [81.64, 83.27] | 75.80 [74.04, 77.55] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 28.76 [26.75, 30.71] | 89.89 [89.27, 90.50] | 88.44 [87.81, 89.09] | 72.67 [70.79, 74.55] |
| Qwen3.5-9B | CausalDDx | 25.71 [24.15, 27.31] | 85.20 [84.45, 85.96] | 84.33 [83.58, 85.09] | 74.84 [73.05, 76.63] |
| MedGemma-4B | Zero-shot | 14.03 [13.01, 15.03] | 80.82 [79.08, 82.52] | 79.12 [77.49, 80.72] | 60.66 [59.00, 62.32] |
| MedGemma-4B | SFT-Only | 9.08 [7.08, 11.17] | 95.62 [94.97, 96.23] | 91.99 [91.31, 92.65] | 52.56 [51.47, 53.72] |
| MedGemma-4B | Outcome-GRPO | 9.61 [7.71, 11.55] | 94.49 [93.75, 95.21] | 91.00 [90.23, 91.74] | 52.93 [51.76, 54.14] |
| MedGemma-4B | Occlusion-GRPO | 6.00 [4.64, 7.41] | 91.33 [90.41, 92.20] | 87.88 [86.92, 88.78] | 50.26 [49.17, 51.41] |
| MedGemma-4B | CausalDDx-GRPO-only | 8.93 [7.03, 10.84] | 95.03 [94.33, 95.69] | 91.45 [90.71, 92.15] | 52.50 [51.40, 53.65] |
| MedGemma-4B | CausalDDx | 10.47 [8.54, 12.44] | 94.36 [93.60, 95.08] | 90.92 [90.12, 91.68] | 53.49 [52.26, 54.75] |
| HuatuoGPT-Vision-7B | External reference | 9.27 [8.78, 9.75] | 18.93 [17.73, 20.20] | 22.11 [21.00, 23.28] | 56.74 [55.75, 57.72] |
| Lingshu-7B | External reference | 15.12 [14.11, 16.12] | 79.63 [78.11, 81.15] | 78.22 [76.79, 79.66] | 62.87 [61.10, 64.64] |

| Backbone | Reference | Pos. F1 | Neg. Spec. | Acc | BAcc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -0.80 [-1.52, -0.04] | -2.05 [-2.31, -1.79] | -1.76 [-2.02, -1.51] | +1.39 [+0.55, +2.32] |
| Qwen3.5-9B | Occlusion-GRPO | +0.98 [+0.29, +1.65] | +2.13 [+1.87, +2.40] | +1.87 [+1.62, +2.14] | -0.96 [-1.91, -0.06] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -3.04 [-4.15, -1.92] | -4.69 [-5.08, -4.31] | -4.11 [-4.49, -3.73] | +2.17 [+1.03, +3.37] |
| MedGemma-4B | Outcome-GRPO | +0.86 [-0.03, +1.81] | -0.14 [-0.36, +0.08] | -0.08 [-0.29, +0.14] | +0.55 [+0.00, +1.16] |
| MedGemma-4B | Occlusion-GRPO | +4.47 [+3.07, +5.90] | +3.02 [+2.50, +3.57] | +3.04 [+2.55, +3.56] | +3.22 [+2.31, +4.14] |
| MedGemma-4B | CausalDDx-GRPO-only | +1.53 [+0.51, +2.65] | -0.67 [-0.88, -0.46] | -0.53 [-0.73, -0.33] | +0.99 [+0.36, +1.67] |

| Model | Policy | Invalid | Pos. Recall |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 5.68 [5.33, 6.05] | 79.91 [76.86, 82.88] |
| Qwen3.5-9B | SFT-Only | 0.00 [0.00, 0.00] | 50.16 [46.41, 53.91] |
| Qwen3.5-9B | Outcome-GRPO | 0.00 [0.00, 0.00] | 59.66 [56.07, 63.29] |
| Qwen3.5-9B | Occlusion-GRPO | 0.00 [0.00, 0.00] | 68.54 [65.09, 71.89] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0.00 [0.00, 0.00] | 55.45 [51.75, 59.13] |
| Qwen3.5-9B | CausalDDx | 0.00 [0.00, 0.00] | 64.49 [60.95, 68.01] |
| MedGemma-4B | Zero-shot | 0.79 [0.64, 0.94] | 40.50 [36.67, 44.25] |
| MedGemma-4B | SFT-Only | 0.00 [0.00, 0.00] | 9.50 [7.28, 11.83] |
| MedGemma-4B | Outcome-GRPO | 0.00 [0.00, 0.00] | 11.37 [8.94, 13.87] |
| MedGemma-4B | Occlusion-GRPO | 3.81 [3.32, 4.34] | 9.19 [7.01, 11.51] |
| MedGemma-4B | CausalDDx-GRPO-only | 0.00 [0.00, 0.00] | 9.97 [7.68, 12.36] |
| MedGemma-4B | CausalDDx | 0.00 [0.00, 0.00] | 12.62 [10.11, 15.20] |
| HuatuoGPT-Vision-7B | External reference | 0.21 [0.14, 0.29] | 94.55 [92.77, 96.18] |
| Lingshu-7B | External reference | 0.10 [0.06, 0.16] | 46.11 [42.23, 50.00] |

| Backbone | Reference | Invalid | Pos. Recall |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.00 [+0.00, +0.00] | +4.83 [+3.17, +6.66] |
| Qwen3.5-9B | Occlusion-GRPO | +0.00 [+0.00, +0.00] | -4.05 [-5.93, -2.27] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +9.03 [+6.81, +11.42] |
| MedGemma-4B | Outcome-GRPO | +0.00 [+0.00, +0.00] | +1.25 [+0.16, +2.43] |
| MedGemma-4B | Occlusion-GRPO | -3.81 [-4.34, -3.32] | +3.43 [+1.62, +5.22] |
| MedGemma-4B | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +2.65 [+1.40, +4.01] |

### BUSI diagnosis · Official cohort · Raw

780 observations in 611 groups. ID order c4ab0dc1dee7c600c058c2aac3572bad5e58345b0b253b487b68cc0bc4dca3e9. Group order b2a65c1b16cf48b7bbb414c38da98ba898c4a756f06bbb7040cbf6d112755b5b. Draws dc04c9931cc7387016695aeb3ff4a3cadac36b526f71671eb046b1dcdb6cbf05.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0 | 0 | 0 | — |
| Qwen3.5-9B | SFT-Only | 51 | 0 | 0 | — |
| Qwen3.5-9B | Outcome-GRPO | 48 | 0 | 0 | — |
| Qwen3.5-9B | Occlusion-GRPO | 29 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx-GRPO-only | 37 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx | 16 | 0 | 0 | — |
| MedGemma-4B | Zero-shot | 0 | 0 | 0 | — |
| MedGemma-4B | SFT-Only | 10 | 0 | 0 | — |
| MedGemma-4B | Outcome-GRPO | 11 | 1 | 0 | — |
| MedGemma-4B | Occlusion-GRPO | 327 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only | 25 | 0 | 0 | — |
| MedGemma-4B | CausalDDx | 3 | 0 | 0 | — |
| HuatuoGPT-Vision-7B | External reference | 0 | 0 | 0 | — |
| Lingshu-7B | External reference | 0 | 0 | 0 | — |

| Model | Policy | BAcc | Mal. Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 59.72 [56.27, 63.29] | 89.52 [84.95, 93.55] | 20.30 [12.59, 28.97] | 66.41 [62.52, 70.29] |
| Qwen3.5-9B | SFT-Only | 45.55 [41.93, 49.35] | 94.29 [90.71, 97.38] | 34.59 [24.69, 45.26] | 35.64 [31.86, 39.48] |
| Qwen3.5-9B | Outcome-GRPO | 52.14 [48.07, 56.35] | 89.05 [84.47, 93.18] | 35.34 [25.36, 45.87] | 47.95 [43.99, 51.99] |
| Qwen3.5-9B | Occlusion-GRPO | 51.82 [47.79, 55.99] | 90.00 [85.50, 94.00] | 31.58 [21.74, 42.34] | 48.59 [44.59, 52.56] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 51.22 [47.30, 55.27] | 91.90 [88.08, 95.33] | 33.83 [23.97, 44.36] | 46.15 [42.17, 50.13] |
| Qwen3.5-9B | CausalDDx | 54.08 [49.94, 58.35] | 89.52 [84.75, 93.72] | 36.09 [26.05, 46.67] | 50.77 [46.76, 54.82] |
| MedGemma-4B | Zero-shot | 48.68 [44.25, 52.91] | 15.24 [10.28, 20.47] | 64.66 [53.85, 75.00] | 52.18 [47.98, 56.27] |
| MedGemma-4B | SFT-Only | 35.12 [33.78, 36.61] | 8.57 [4.74, 12.88] | 0.00 [0.00, 0.00] | 56.54 [52.25, 60.85] |
| MedGemma-4B | Outcome-GRPO | 36.80 [35.11, 38.59] | 14.29 [9.46, 19.34] | 0.00 [0.00, 0.00] | 57.69 [53.47, 61.93] |
| MedGemma-4B | Occlusion-GRPO | 20.38 [18.43, 22.28] | 1.43 [0.00, 3.24] | 0.00 [0.00, 0.00] | 33.85 [29.77, 38.00] |
| MedGemma-4B | CausalDDx-GRPO-only | 33.78 [32.71, 34.98] | 4.76 [1.90, 8.21] | 0.00 [0.00, 0.00] | 55.38 [51.12, 59.65] |
| MedGemma-4B | CausalDDx | 36.30 [34.81, 37.94] | 11.43 [7.11, 16.24] | 0.00 [0.00, 0.00] | 57.69 [53.40, 61.97] |
| HuatuoGPT-Vision-7B | External reference | 34.95 [33.46, 36.76] | 1.43 [0.00, 3.27] | 5.26 [1.48, 10.24] | 56.28 [52.02, 60.53] |
| Lingshu-7B | External reference | 69.28 [66.17, 72.29] | 60.48 [53.52, 67.39] | 100.00 [100.00, 100.00] | 59.87 [55.65, 64.03] |

| Backbone | Reference | BAcc | Mal. Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +1.93 [+0.43, +3.54] | +0.48 [-1.01, +2.21] | +0.75 [-2.46, +4.27] | +2.82 [+1.14, +4.62] |
| Qwen3.5-9B | Occlusion-GRPO | +2.26 [+0.46, +4.28] | -0.48 [-3.74, +2.46] | +4.51 [+0.87, +9.09] | +2.18 [+0.39, +4.05] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +2.86 [+1.19, +4.74] | -2.38 [-4.98, +0.00] | +2.26 [-0.89, +6.72] | +4.62 [+2.85, +6.53] |
| MedGemma-4B | Outcome-GRPO | -0.49 [-1.85, +0.79] | -2.86 [-6.73, +0.88] | +0.00 [+0.00, +0.00] | +0.00 [-1.30, +1.29] |
| MedGemma-4B | Occlusion-GRPO | +15.92 [+13.55, +18.37] | +10.00 [+5.69, +14.71] | +0.00 [+0.00, +0.00] | +23.85 [+20.28, +27.64] |
| MedGemma-4B | CausalDDx-GRPO-only | +2.53 [+1.28, +3.86] | +6.67 [+3.47, +10.40] | +0.00 [+0.00, +0.00] | +2.31 [+0.94, +3.71] |

| Model | Policy | Benign Recall | Invalid | Macro-F1 | Nonmalignant Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 69.34 [64.03, 74.38] | 0.00 [0.00, 0.00] | 57.12 [52.47, 61.76] | 68.60 [63.95, 73.11] |
| Qwen3.5-9B | SFT-Only | 7.78 [5.20, 10.62] | 6.54 [4.60, 8.74] | 32.92 [29.03, 36.75] | 33.86 [28.98, 38.67] |
| Qwen3.5-9B | Outcome-GRPO | 32.04 [26.95, 37.27] | 6.15 [4.32, 8.19] | 47.30 [42.59, 51.84] | 42.98 [38.10, 47.93] |
| Qwen3.5-9B | Occlusion-GRPO | 33.87 [28.74, 39.02] | 3.72 [2.15, 5.63] | 46.85 [42.08, 51.43] | 42.28 [37.35, 47.24] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 27.92 [22.97, 33.04] | 4.74 [3.10, 6.65] | 45.05 [40.34, 49.61] | 38.60 [33.70, 43.53] |
| Qwen3.5-9B | CausalDDx | 36.61 [31.32, 41.97] | 2.05 [1.04, 3.21] | 48.86 [44.20, 53.39] | 46.84 [41.86, 51.81] |
| MedGemma-4B | Zero-shot | 66.13 [60.70, 71.46] | 0.00 [0.00, 0.00] | 44.00 [39.68, 48.12] | 93.33 [90.60, 95.66] |
| MedGemma-4B | SFT-Only | 96.80 [94.89, 98.41] | 1.28 [0.51, 2.22] | 28.96 [26.38, 31.65] | 97.02 [95.35, 98.43] |
| MedGemma-4B | Outcome-GRPO | 96.11 [94.04, 97.88] | 1.41 [0.62, 2.42] | 32.00 [29.11, 34.93] | 96.67 [94.93, 98.14] |
| MedGemma-4B | Occlusion-GRPO | 59.73 [54.16, 65.05] | 41.92 [37.90, 46.04] | 20.61 [18.74, 22.55] | 58.60 [53.58, 63.48] |
| MedGemma-4B | CausalDDx-GRPO-only | 96.57 [94.76, 98.14] | 3.21 [1.98, 4.54] | 26.86 [24.67, 29.24] | 96.14 [94.44, 97.68] |
| MedGemma-4B | CausalDDx | 97.48 [95.76, 98.89] | 0.38 [0.00, 0.89] | 30.63 [27.89, 33.40] | 98.07 [96.74, 99.15] |
| HuatuoGPT-Vision-7B | External reference | 98.17 [96.63, 99.35] | 0.00 [0.00, 0.00] | 27.96 [25.08, 31.29] | 99.82 [99.45, 100.00] |
| Lingshu-7B | External reference | 47.37 [41.52, 53.22] | 0.00 [0.00, 0.00] | 60.35 [56.14, 64.36] | 93.16 [90.52, 95.49] |

| Backbone | Reference | Benign Recall | Invalid | Macro-F1 | Nonmalignant Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +4.58 [+1.86, +7.54] | -4.10 [-5.74, -2.67] | +1.56 [-0.10, +3.31] | +3.86 [+1.63, +6.26] |
| Qwen3.5-9B | Occlusion-GRPO | +2.75 [+0.24, +5.37] | -1.67 [-3.08, -0.63] | +2.02 [+0.19, +4.09] | +4.56 [+2.23, +7.02] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +8.70 [+6.01, +11.67] | -2.69 [-4.13, -1.49] | +3.82 [+2.08, +5.78] | +8.25 [+5.81, +10.86] |
| MedGemma-4B | Outcome-GRPO | +1.37 [+0.00, +2.99] | -1.03 [-2.02, -0.13] | -1.38 [-3.46, +0.62] | +1.40 [+0.17, +2.78] |
| MedGemma-4B | Occlusion-GRPO | +37.76 [+32.10, +43.65] | -41.54 [-45.64, -37.55] | +10.02 [+7.10, +13.03] | +39.47 [+34.37, +44.65] |
| MedGemma-4B | CausalDDx-GRPO-only | +0.92 [-0.90, +2.74] | -2.82 [-4.08, -1.68] | +3.77 [+1.88, +5.82] | +1.93 [+0.34, +3.67] |

### BUSI diagnosis · Official cohort · Structured

780 observations in 611 groups. ID order c4ab0dc1dee7c600c058c2aac3572bad5e58345b0b253b487b68cc0bc4dca3e9. Group order b2a65c1b16cf48b7bbb414c38da98ba898c4a756f06bbb7040cbf6d112755b5b. Draws dc04c9931cc7387016695aeb3ff4a3cadac36b526f71671eb046b1dcdb6cbf05.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 6 | 6 | 6 | 4 |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | 1 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | 0 |
| MedGemma-4B | Zero-shot | 10 | 10 | 10 | 0 |
| MedGemma-4B | SFT-Only | 0 | 0 | 0 | 0 |
| MedGemma-4B | Outcome-GRPO | 0 | 0 | 0 | 0 |
| MedGemma-4B | Occlusion-GRPO | 2 | 2 | 2 | 3 |
| MedGemma-4B | CausalDDx-GRPO-only | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx | 0 | 0 | 0 | 0 |
| HuatuoGPT-Vision-7B | External reference | 0 | 0 | 0 | 0 |
| Lingshu-7B | External reference | 0 | 0 | 0 | 486 |

| Model | Policy | BAcc | Mal. Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 64.32 [60.23, 68.52] | 90.95 [86.64, 94.81] | 41.35 [30.94, 52.06] | 65.51 [61.62, 69.38] |
| Qwen3.5-9B | SFT-Only | 46.62 [44.27, 48.92] | 91.90 [88.00, 95.39] | 1.50 [0.00, 3.92] | 51.03 [46.91, 55.13] |
| Qwen3.5-9B | Outcome-GRPO | 50.13 [47.31, 52.89] | 88.10 [83.33, 92.51] | 6.02 [2.07, 10.74] | 56.28 [52.15, 60.26] |
| Qwen3.5-9B | Occlusion-GRPO | 50.74 [47.41, 54.09] | 82.86 [77.39, 87.98] | 13.53 [7.35, 20.81] | 55.90 [51.92, 59.77] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 46.47 [44.13, 48.74] | 94.29 [90.95, 97.24] | 3.01 [0.68, 6.34] | 49.49 [45.43, 53.49] |
| Qwen3.5-9B | CausalDDx | 48.44 [45.76, 51.12] | 92.38 [88.57, 95.77] | 6.02 [2.01, 10.95] | 52.18 [48.10, 56.22] |
| MedGemma-4B | Zero-shot | 47.12 [42.92, 51.20] | 10.95 [7.05, 15.38] | 65.41 [54.42, 75.78] | 50.51 [46.45, 54.60] |
| MedGemma-4B | SFT-Only | 34.17 [32.94, 35.48] | 5.71 [2.53, 9.41] | 0.00 [0.00, 0.00] | 55.77 [51.52, 60.03] |
| MedGemma-4B | Outcome-GRPO | 33.50 [32.88, 34.18] | 1.43 [0.00, 3.26] | 0.00 [0.00, 0.00] | 55.90 [51.60, 60.18] |
| MedGemma-4B | Occlusion-GRPO | 33.18 [32.94, 33.33] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 55.77 [51.43, 60.08] |
| MedGemma-4B | CausalDDx-GRPO-only | 33.83 [33.02, 34.74] | 3.33 [1.02, 5.94] | 0.00 [0.00, 0.00] | 55.90 [51.63, 60.10] |
| MedGemma-4B | CausalDDx | 33.43 [32.92, 34.03] | 1.43 [0.00, 3.26] | 0.00 [0.00, 0.00] | 55.77 [51.47, 60.05] |
| HuatuoGPT-Vision-7B | External reference | 39.88 [37.78, 41.88] | 92.86 [88.68, 96.38] | 0.00 [0.00, 0.00] | 40.00 [36.05, 44.05] |
| Lingshu-7B | External reference | 60.95 [58.08, 63.83] | 35.24 [28.71, 42.01] | 100.00 [100.00, 100.00] | 53.21 [49.01, 57.26] |

| Backbone | Reference | BAcc | Mal. Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -1.70 [-4.40, +1.09] | +4.29 [+0.00, +8.70] | +0.00 [-5.51, +5.71] | -4.10 [-6.99, -1.27] |
| Qwen3.5-9B | Occlusion-GRPO | -2.31 [-5.36, +0.76] | +9.52 [+4.55, +14.88] | -7.52 [-13.89, -1.64] | -3.72 [-6.70, -0.66] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +1.97 [+0.18, +3.80] | -1.90 [-4.31, +0.00] | +3.01 [-0.86, +7.27] | +2.69 [+0.89, +4.56] |
| MedGemma-4B | Outcome-GRPO | -0.08 [-0.65, +0.53] | +0.00 [-1.39, +1.40] | +0.00 [+0.00, +0.00] | -0.13 [-0.89, +0.64] |
| MedGemma-4B | Occlusion-GRPO | +0.25 [-0.31, +0.89] | +1.43 [+0.00, +3.26] | +0.00 [+0.00, +0.00] | +0.00 [-0.74, +0.76] |
| MedGemma-4B | CausalDDx-GRPO-only | -0.41 [-1.13, +0.21] | -1.90 [-3.98, -0.44] | +0.00 [+0.00, +0.00] | -0.13 [-0.78, +0.52] |

| Model | Policy | Benign Recall | Invalid | Macro-F1 | Nonmalignant Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 60.64 [55.02, 65.98] | 0.77 [0.25, 1.42] | 62.03 [57.37, 66.66] | 63.33 [58.32, 68.25] |
| Qwen3.5-9B | SFT-Only | 46.45 [40.83, 51.97] | 0.00 [0.00, 0.00] | 38.17 [35.09, 41.23] | 41.93 [37.17, 46.65] |
| Qwen3.5-9B | Outcome-GRPO | 56.29 [50.60, 61.61] | 0.00 [0.00, 0.00] | 44.11 [40.39, 47.87] | 52.46 [47.58, 57.32] |
| Qwen3.5-9B | Occlusion-GRPO | 55.84 [50.34, 61.07] | 0.00 [0.00, 0.00] | 46.91 [42.66, 51.31] | 54.74 [49.81, 59.61] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 42.11 [36.67, 47.41] | 0.00 [0.00, 0.00] | 37.90 [34.60, 41.23] | 38.42 [33.81, 43.17] |
| Qwen3.5-9B | CausalDDx | 46.91 [41.15, 52.29] | 0.00 [0.00, 0.00] | 41.30 [37.55, 45.18] | 45.61 [40.73, 50.45] |
| MedGemma-4B | Zero-shot | 64.99 [59.86, 70.07] | 1.28 [0.51, 2.20] | 41.68 [37.65, 45.57] | 92.98 [90.57, 95.21] |
| MedGemma-4B | SFT-Only | 96.80 [94.69, 98.56] | 0.00 [0.00, 0.00] | 27.11 [24.82, 29.56] | 98.07 [96.65, 99.27] |
| MedGemma-4B | Outcome-GRPO | 99.08 [97.79, 100.00] | 0.00 [0.00, 0.00] | 24.80 [23.23, 26.47] | 100.00 [100.00, 100.00] |
| MedGemma-4B | Occlusion-GRPO | 99.54 [98.82, 100.00] | 0.26 [0.00, 0.65] | 23.87 [22.64, 25.02] | 99.65 [99.10, 100.00] |
| MedGemma-4B | CausalDDx-GRPO-only | 98.17 [96.80, 99.31] | 0.00 [0.00, 0.00] | 25.93 [24.03, 27.95] | 99.47 [98.78, 100.00] |
| MedGemma-4B | CausalDDx | 98.86 [97.75, 99.77] | 0.00 [0.00, 0.00] | 24.78 [23.22, 26.42] | 99.82 [99.45, 100.00] |
| HuatuoGPT-Vision-7B | External reference | 26.77 [22.07, 31.61] | 0.00 [0.00, 0.00] | 28.83 [25.99, 31.64] | 21.40 [17.63, 25.37] |
| Lingshu-7B | External reference | 47.60 [41.83, 53.19] | 0.00 [0.00, 0.00] | 52.30 [48.14, 56.34] | 97.89 [96.63, 98.98] |

| Backbone | Reference | Benign Recall | Invalid | Macro-F1 | Nonmalignant Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -9.38 [-13.77, -5.08] | +0.00 [+0.00, +0.00] | -2.80 [-6.63, +1.11] | -6.84 [-10.84, -3.00] |
| Qwen3.5-9B | Occlusion-GRPO | -8.92 [-13.04, -4.66] | +0.00 [+0.00, +0.00] | -5.61 [-9.49, -1.84] | -9.12 [-12.97, -5.45] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +4.81 [+2.00, +7.66] | +0.00 [+0.00, +0.00] | +3.40 [+0.65, +6.18] | +7.19 [+4.75, +9.76] |
| MedGemma-4B | Outcome-GRPO | -0.23 [-1.43, +0.93] | +0.00 [+0.00, +0.00] | -0.02 [-0.94, +0.92] | -0.18 [-0.55, +0.00] |
| MedGemma-4B | Occlusion-GRPO | -0.69 [-1.92, +0.46] | -0.26 [-0.65, +0.00] | +0.91 [-0.04, +2.09] | +0.18 [-0.36, +0.84] |
| MedGemma-4B | CausalDDx-GRPO-only | +0.69 [+0.00, +1.58] | +0.00 [+0.00, +0.00] | -1.16 [-2.50, -0.10] | +0.35 [+0.00, +0.90] |

### BUSI diagnosis · Official cohort · C2a

780 observations in 611 groups. ID order c4ab0dc1dee7c600c058c2aac3572bad5e58345b0b253b487b68cc0bc4dca3e9. Group order b2a65c1b16cf48b7bbb414c38da98ba898c4a756f06bbb7040cbf6d112755b5b. Draws dc04c9931cc7387016695aeb3ff4a3cadac36b526f71671eb046b1dcdb6cbf05.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 6 | 6 | 6 | 4 |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | 1 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | 0 |
| MedGemma-4B | Zero-shot | 10 | 10 | 10 | 0 |
| MedGemma-4B | SFT-Only | 0 | 0 | 0 | 0 |
| MedGemma-4B | Outcome-GRPO | 0 | 0 | 0 | 0 |
| MedGemma-4B | Occlusion-GRPO | 2 | 2 | 2 | 3 |
| MedGemma-4B | CausalDDx-GRPO-only | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx | 0 | 0 | 0 | 0 |
| HuatuoGPT-Vision-7B | External reference | 0 | 0 | 0 | 0 |
| Lingshu-7B | External reference | 0 | 0 | 0 | 486 |

| Model | Policy | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 88.22 [85.20, 91.01] | 74.70 [67.65, 81.58] | 67.89 [54.42, 75.14] | 90.00 [90.00, 91.39] |
| Qwen3.5-9B | SFT-Only | 83.33 [79.78, 86.65] | 64.40 [57.00, 72.73] | 54.04 [40.94, 65.96] | 90.00 [90.00, 91.43] |
| Qwen3.5-9B | Outcome-GRPO | 82.91 [79.30, 86.29] | 63.00 [55.49, 71.72] | 52.98 [42.88, 62.30] | 90.00 [90.00, 91.41] |
| Qwen3.5-9B | Occlusion-GRPO | 79.26 [75.41, 82.92] | 56.48 [49.30, 64.83] | 49.30 [34.54, 56.58] | 90.00 [90.00, 91.43] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 82.25 [78.63, 85.63] | 62.75 [55.85, 69.71] | 51.75 [42.83, 61.76] | 90.00 [90.00, 91.39] |
| Qwen3.5-9B | CausalDDx | 82.90 [79.36, 86.24] | 65.09 [58.28, 71.84] | 54.21 [41.11, 61.74] | 90.00 [90.00, 91.41] |
| MedGemma-4B | Zero-shot | 59.37 [54.30, 64.37] | 35.74 [30.10, 42.83] | 14.56 [7.92, 22.47] | 90.00 [90.00, 91.41] |
| MedGemma-4B | SFT-Only | 58.84 [53.59, 63.90] | 40.36 [33.77, 48.11] | 9.65 [4.26, 15.60] | 90.00 [90.00, 91.46] |
| MedGemma-4B | Outcome-GRPO | 58.95 [53.99, 63.82] | 40.07 [33.59, 47.56] | 12.28 [8.15, 18.17] | 90.00 [90.00, 91.40] |
| MedGemma-4B | Occlusion-GRPO | 59.80 [54.90, 64.50] | 36.63 [30.73, 43.67] | 18.25 [11.28, 26.61] | 90.00 [90.00, 91.39] |
| MedGemma-4B | CausalDDx-GRPO-only | 64.41 [59.49, 69.12] | 39.91 [33.67, 47.76] | 21.23 [14.18, 27.93] | 90.00 [90.00, 91.41] |
| MedGemma-4B | CausalDDx | 63.14 [58.08, 67.90] | 42.93 [36.19, 50.68] | 17.72 [8.26, 25.40] | 90.00 [90.00, 91.41] |
| HuatuoGPT-Vision-7B | External reference | 70.79 [66.20, 75.14] | 43.87 [37.28, 51.91] | 27.19 [18.82, 41.52] | 90.00 [90.00, 91.41] |
| Lingshu-7B | External reference | 91.23 [88.81, 93.44] | 78.90 [72.64, 84.89] | 71.23 [60.70, 78.28] | 90.00 [90.00, 91.41] |

| Backbone | Reference | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -0.01 [-1.57, +1.58] | +2.09 [-3.45, +6.31] | +1.23 [-6.16, +7.28] | +0.00 [-1.00, +1.00] |
| Qwen3.5-9B | Occlusion-GRPO | +3.64 [+1.75, +5.63] | +8.61 [+3.51, +12.76] | +4.91 [-3.34, +15.81] | +0.00 [-1.01, +1.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.65 [-0.12, +1.39] | +2.34 [-0.06, +4.79] | +2.46 [-4.28, +4.08] | +0.00 [-0.97, +0.98] |
| MedGemma-4B | Outcome-GRPO | +4.19 [+0.42, +7.92] | +2.86 [-1.35, +7.12] | +5.44 [-3.69, +12.78] | +0.00 [-1.00, +1.00] |
| MedGemma-4B | Occlusion-GRPO | +3.34 [-0.77, +7.49] | +6.30 [+1.16, +11.90] | -0.53 [-9.50, +7.69] | +0.00 [-1.01, +1.00] |
| MedGemma-4B | CausalDDx-GRPO-only | -1.27 [-4.57, +2.05] | +3.02 [-0.73, +6.79] | -3.51 [-10.77, +4.30] | +0.00 [-1.01, +1.00] |

| Model | Policy | Empty obs |
| --- | --- | ---: |
| Qwen3.5-9B | Zero-shot | 0.51 [0.13, 1.05] |
| Qwen3.5-9B | SFT-Only | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Outcome-GRPO | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Occlusion-GRPO | 0.13 [0.00, 0.39] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx | 0.00 [0.00, 0.00] |
| MedGemma-4B | Zero-shot | 0.00 [0.00, 0.00] |
| MedGemma-4B | SFT-Only | 0.00 [0.00, 0.00] |
| MedGemma-4B | Outcome-GRPO | 0.00 [0.00, 0.00] |
| MedGemma-4B | Occlusion-GRPO | 0.38 [0.00, 0.90] |
| MedGemma-4B | CausalDDx-GRPO-only | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx | 0.00 [0.00, 0.00] |
| HuatuoGPT-Vision-7B | External reference | 0.00 [0.00, 0.00] |
| Lingshu-7B | External reference | 62.31 [58.32, 66.36] |

| Backbone | Reference | Empty obs |
| --- | --- | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Occlusion-GRPO | -0.13 [-0.39, +0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Outcome-GRPO | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Occlusion-GRPO | -0.38 [-0.90, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |

### BUSI diagnosis · Screened cohort · Raw

779 observations in 610 groups. ID order 28b844b521d27ee42bd314a62e9086e3cdadea2d3ffcb05673abdc1a84ead86f. Group order dd4d9660002c8b24da67923e3d2113700fe05456965b09ce18e2ed9a5e7f1d79. Draws 1b4733d2bfb308d9f0f8aef5a8ec3fa7bedec7f26f2d794c923b723cc2f8c372.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0 | 0 | 0 | — |
| Qwen3.5-9B | SFT-Only | 51 | 0 | 0 | — |
| Qwen3.5-9B | Outcome-GRPO | 48 | 0 | 0 | — |
| Qwen3.5-9B | Occlusion-GRPO | 29 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx-GRPO-only | 37 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx | 16 | 0 | 0 | — |
| MedGemma-4B | Zero-shot | 0 | 0 | 0 | — |
| MedGemma-4B | SFT-Only | 10 | 0 | 0 | — |
| MedGemma-4B | Outcome-GRPO | 11 | 1 | 0 | — |
| MedGemma-4B | Occlusion-GRPO | 327 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only | 25 | 0 | 0 | — |
| MedGemma-4B | CausalDDx | 3 | 0 | 0 | — |
| HuatuoGPT-Vision-7B | External reference | 0 | 0 | 0 | — |
| Lingshu-7B | External reference | 0 | 0 | 0 | — |

| Model | Policy | BAcc | Mal. Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 59.77 [56.31, 63.33] | 89.52 [85.00, 93.63] | 20.30 [12.41, 28.93] | 66.50 [62.55, 70.38] |
| Qwen3.5-9B | SFT-Only | 45.56 [41.92, 49.44] | 94.29 [90.65, 97.39] | 34.59 [24.68, 45.31] | 35.69 [31.98, 39.59] |
| Qwen3.5-9B | Outcome-GRPO | 52.17 [48.04, 56.26] | 89.05 [84.47, 93.27] | 35.34 [25.38, 45.95] | 48.01 [43.96, 51.99] |
| Qwen3.5-9B | Occlusion-GRPO | 51.84 [47.76, 55.94] | 90.00 [85.64, 93.98] | 31.58 [21.68, 42.40] | 48.65 [44.58, 52.67] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 51.24 [47.27, 55.19] | 91.90 [88.02, 95.39] | 33.83 [24.03, 44.22] | 46.21 [42.22, 50.19] |
| Qwen3.5-9B | CausalDDx | 54.10 [50.00, 58.32] | 89.52 [84.69, 93.78] | 36.09 [26.12, 46.77] | 50.83 [46.79, 54.87] |
| MedGemma-4B | Zero-shot | 48.65 [44.28, 52.82] | 15.24 [10.31, 20.60] | 64.66 [53.74, 75.00] | 52.12 [47.84, 56.15] |
| MedGemma-4B | SFT-Only | 35.12 [33.77, 36.57] | 8.57 [4.89, 12.87] | 0.00 [0.00, 0.00] | 56.48 [52.20, 60.77] |
| MedGemma-4B | Outcome-GRPO | 36.80 [35.15, 38.57] | 14.29 [9.62, 19.35] | 0.00 [0.00, 0.00] | 57.64 [53.39, 61.98] |
| MedGemma-4B | Occlusion-GRPO | 20.35 [18.46, 22.26] | 1.43 [0.00, 3.23] | 0.00 [0.00, 0.00] | 33.76 [29.76, 37.77] |
| MedGemma-4B | CausalDDx-GRPO-only | 33.77 [32.72, 34.97] | 4.76 [1.93, 8.15] | 0.00 [0.00, 0.00] | 55.33 [51.04, 59.60] |
| MedGemma-4B | CausalDDx | 36.30 [34.80, 37.92] | 11.43 [7.24, 16.19] | 0.00 [0.00, 0.00] | 57.64 [53.40, 61.86] |
| HuatuoGPT-Vision-7B | External reference | 34.95 [33.48, 36.74] | 1.43 [0.00, 3.26] | 5.26 [1.53, 10.22] | 56.23 [51.99, 60.44] |
| Lingshu-7B | External reference | 69.32 [66.17, 72.38] | 60.48 [53.49, 67.42] | 100.00 [100.00, 100.00] | 59.95 [55.66, 64.09] |

| Backbone | Reference | BAcc | Mal. Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +1.94 [+0.45, +3.52] | +0.48 [-1.01, +2.21] | +0.75 [-2.44, +4.14] | +2.82 [+1.15, +4.62] |
| Qwen3.5-9B | Occlusion-GRPO | +2.26 [+0.45, +4.29] | -0.48 [-3.76, +2.48] | +4.51 [+0.81, +9.03] | +2.18 [+0.39, +4.03] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +2.86 [+1.16, +4.78] | -2.38 [-4.90, +0.00] | +2.26 [-0.92, +6.62] | +4.62 [+2.81, +6.58] |
| MedGemma-4B | Outcome-GRPO | -0.49 [-1.88, +0.86] | -2.86 [-6.64, +0.90] | +0.00 [+0.00, +0.00] | +0.00 [-1.31, +1.36] |
| MedGemma-4B | Occlusion-GRPO | +15.95 [+13.54, +18.43] | +10.00 [+5.80, +14.78] | +0.00 [+0.00, +0.00] | +23.88 [+20.25, +27.59] |
| MedGemma-4B | CausalDDx-GRPO-only | +2.53 [+1.29, +3.87] | +6.67 [+3.52, +10.28] | +0.00 [+0.00, +0.00] | +2.31 [+0.92, +3.72] |

| Model | Policy | Benign Recall | Invalid | Macro-F1 | Nonmalignant Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 69.50 [64.29, 74.54] | 0.00 [0.00, 0.00] | 57.19 [52.41, 61.85] | 68.72 [64.18, 73.23] |
| Qwen3.5-9B | SFT-Only | 7.80 [5.21, 10.56] | 6.55 [4.61, 8.73] | 32.95 [29.08, 36.70] | 33.92 [29.20, 38.74] |
| Qwen3.5-9B | Outcome-GRPO | 32.11 [26.82, 37.24] | 6.16 [4.32, 8.16] | 47.36 [42.62, 51.81] | 43.06 [38.23, 47.83] |
| Qwen3.5-9B | Occlusion-GRPO | 33.94 [28.74, 39.11] | 3.72 [2.13, 5.58] | 46.90 [42.04, 51.44] | 42.36 [37.52, 47.15] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 27.98 [22.95, 32.95] | 4.75 [3.08, 6.59] | 45.10 [40.35, 49.53] | 38.66 [33.87, 43.46] |
| Qwen3.5-9B | CausalDDx | 36.70 [31.31, 42.15] | 2.05 [1.04, 3.15] | 48.92 [44.26, 53.49] | 46.92 [42.01, 51.79] |
| MedGemma-4B | Zero-shot | 66.06 [60.59, 71.33] | 0.00 [0.00, 0.00] | 43.97 [39.65, 48.03] | 93.32 [90.58, 95.67] |
| MedGemma-4B | SFT-Only | 96.79 [94.87, 98.43] | 1.28 [0.51, 2.24] | 28.95 [26.33, 31.63] | 97.01 [95.36, 98.45] |
| MedGemma-4B | Outcome-GRPO | 96.10 [94.02, 97.89] | 1.41 [0.62, 2.39] | 31.99 [29.14, 34.87] | 96.66 [94.91, 98.18] |
| MedGemma-4B | Occlusion-GRPO | 59.63 [54.09, 65.02] | 41.98 [37.95, 46.05] | 20.58 [18.72, 22.47] | 58.52 [53.55, 63.40] |
| MedGemma-4B | CausalDDx-GRPO-only | 96.56 [94.75, 98.17] | 3.21 [1.98, 4.56] | 26.84 [24.62, 29.24] | 96.13 [94.43, 97.67] |
| MedGemma-4B | CausalDDx | 97.48 [95.74, 98.90] | 0.39 [0.00, 0.90] | 30.61 [27.85, 33.42] | 98.07 [96.72, 99.15] |
| HuatuoGPT-Vision-7B | External reference | 98.17 [96.64, 99.36] | 0.00 [0.00, 0.00] | 27.94 [25.10, 31.21] | 99.82 [99.45, 100.00] |
| Lingshu-7B | External reference | 47.48 [41.53, 53.14] | 0.00 [0.00, 0.00] | 60.41 [56.10, 64.48] | 93.15 [90.48, 95.52] |

| Backbone | Reference | Benign Recall | Invalid | Macro-F1 | Nonmalignant Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +4.59 [+1.84, +7.53] | -4.11 [-5.74, -2.64] | +1.56 [-0.11, +3.30] | +3.87 [+1.62, +6.29] |
| Qwen3.5-9B | Occlusion-GRPO | +2.75 [+0.24, +5.39] | -1.67 [-3.05, -0.54] | +2.02 [+0.18, +4.07] | +4.57 [+2.29, +7.01] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +8.72 [+6.03, +11.68] | -2.70 [-4.12, -1.46] | +3.82 [+1.99, +5.82] | +8.26 [+5.79, +10.91] |
| MedGemma-4B | Outcome-GRPO | +1.38 [+0.00, +3.02] | -1.03 [-2.04, -0.13] | -1.38 [-3.45, +0.68] | +1.41 [+0.16, +2.88] |
| MedGemma-4B | Occlusion-GRPO | +37.84 [+32.18, +43.75] | -41.59 [-45.66, -37.56] | +10.03 [+7.12, +13.03] | +39.54 [+34.40, +44.67] |
| MedGemma-4B | CausalDDx-GRPO-only | +0.92 [-0.91, +2.71] | -2.82 [-4.10, -1.67] | +3.77 [+1.91, +5.82] | +1.93 [+0.18, +3.63] |

### BUSI diagnosis · Screened cohort · Structured

779 observations in 610 groups. ID order 28b844b521d27ee42bd314a62e9086e3cdadea2d3ffcb05673abdc1a84ead86f. Group order dd4d9660002c8b24da67923e3d2113700fe05456965b09ce18e2ed9a5e7f1d79. Draws 1b4733d2bfb308d9f0f8aef5a8ec3fa7bedec7f26f2d794c923b723cc2f8c372.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 6 | 6 | 6 | 4 |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | 1 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | 0 |
| MedGemma-4B | Zero-shot | 10 | 10 | 10 | 0 |
| MedGemma-4B | SFT-Only | 0 | 0 | 0 | 0 |
| MedGemma-4B | Outcome-GRPO | 0 | 0 | 0 | 0 |
| MedGemma-4B | Occlusion-GRPO | 2 | 2 | 2 | 3 |
| MedGemma-4B | CausalDDx-GRPO-only | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx | 0 | 0 | 0 | 0 |
| HuatuoGPT-Vision-7B | External reference | 0 | 0 | 0 | 0 |
| Lingshu-7B | External reference | 0 | 0 | 0 | 485 |

| Model | Policy | BAcc | Mal. Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 64.36 [60.28, 68.58] | 90.95 [86.67, 94.81] | 41.35 [30.82, 52.00] | 65.60 [61.62, 69.52] |
| Qwen3.5-9B | SFT-Only | 46.66 [44.29, 48.94] | 91.90 [87.96, 95.39] | 1.50 [0.00, 3.94] | 51.09 [47.04, 55.22] |
| Qwen3.5-9B | Outcome-GRPO | 50.18 [47.39, 52.96] | 88.10 [83.16, 92.52] | 6.02 [2.10, 10.77] | 56.35 [52.27, 60.34] |
| Qwen3.5-9B | Occlusion-GRPO | 50.78 [47.45, 54.17] | 82.86 [77.29, 88.02] | 13.53 [7.35, 20.69] | 55.97 [51.87, 59.92] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 46.50 [44.16, 48.82] | 94.29 [90.83, 97.24] | 3.01 [0.67, 6.29] | 49.55 [45.51, 53.60] |
| Qwen3.5-9B | CausalDDx | 48.47 [45.84, 51.16] | 92.38 [88.60, 95.77] | 6.02 [1.96, 11.02] | 52.25 [48.22, 56.31] |
| MedGemma-4B | Zero-shot | 47.09 [42.80, 51.11] | 10.95 [6.91, 15.35] | 65.41 [54.37, 75.65] | 50.45 [46.25, 54.39] |
| MedGemma-4B | SFT-Only | 34.17 [32.94, 35.50] | 5.71 [2.58, 9.30] | 0.00 [0.00, 0.00] | 55.71 [51.39, 59.92] |
| MedGemma-4B | Outcome-GRPO | 33.50 [32.87, 34.18] | 1.43 [0.00, 3.23] | 0.00 [0.00, 0.00] | 55.84 [51.58, 60.11] |
| MedGemma-4B | Occlusion-GRPO | 33.18 [32.94, 33.33] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 55.71 [51.45, 59.95] |
| MedGemma-4B | CausalDDx-GRPO-only | 33.83 [33.03, 34.71] | 3.33 [1.02, 5.94] | 0.00 [0.00, 0.00] | 55.84 [51.58, 60.05] |
| MedGemma-4B | CausalDDx | 33.43 [32.92, 34.03] | 1.43 [0.00, 3.24] | 0.00 [0.00, 0.00] | 55.71 [51.46, 59.90] |
| HuatuoGPT-Vision-7B | External reference | 39.90 [37.81, 41.91] | 92.86 [88.78, 96.46] | 0.00 [0.00, 0.00] | 40.05 [36.15, 44.05] |
| Lingshu-7B | External reference | 60.98 [58.03, 63.89] | 35.24 [28.65, 42.11] | 100.00 [100.00, 100.00] | 53.27 [49.08, 57.34] |

| Backbone | Reference | BAcc | Mal. Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -1.71 [-4.42, +1.06] | +4.29 [+0.00, +8.76] | +0.00 [-5.51, +5.56] | -4.11 [-6.93, -1.27] |
| Qwen3.5-9B | Occlusion-GRPO | -2.31 [-5.35, +0.72] | +9.52 [+4.61, +14.91] | -7.52 [-13.89, -1.68] | -3.72 [-6.74, -0.64] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +1.97 [+0.15, +3.84] | -1.90 [-4.31, +0.00] | +3.01 [-0.86, +7.41] | +2.70 [+0.86, +4.57] |
| MedGemma-4B | Outcome-GRPO | -0.08 [-0.67, +0.54] | +0.00 [-1.38, +1.44] | +0.00 [+0.00, +0.00] | -0.13 [-0.89, +0.64] |
| MedGemma-4B | Occlusion-GRPO | +0.25 [-0.30, +0.88] | +1.43 [+0.00, +3.24] | +0.00 [+0.00, +0.00] | +0.00 [-0.75, +0.74] |
| MedGemma-4B | CausalDDx-GRPO-only | -0.41 [-1.11, +0.22] | -1.90 [-3.92, -0.44] | +0.00 [+0.00, +0.00] | -0.13 [-0.77, +0.52] |

| Model | Policy | Benign Recall | Invalid | Macro-F1 | Nonmalignant Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 60.78 [55.27, 66.11] | 0.77 [0.25, 1.43] | 62.10 [57.22, 66.68] | 63.44 [58.55, 68.26] |
| Qwen3.5-9B | SFT-Only | 46.56 [40.91, 52.04] | 0.00 [0.00, 0.00] | 38.22 [35.16, 41.30] | 42.00 [37.13, 46.66] |
| Qwen3.5-9B | Outcome-GRPO | 56.42 [50.88, 61.78] | 0.00 [0.00, 0.00] | 44.16 [40.51, 47.90] | 52.55 [47.76, 57.29] |
| Qwen3.5-9B | Occlusion-GRPO | 55.96 [50.43, 61.33] | 0.00 [0.00, 0.00] | 46.97 [42.64, 51.32] | 54.83 [49.91, 59.65] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 42.20 [36.84, 47.56] | 0.00 [0.00, 0.00] | 37.95 [34.66, 41.30] | 38.49 [33.74, 43.29] |
| Qwen3.5-9B | CausalDDx | 47.02 [41.39, 52.48] | 0.00 [0.00, 0.00] | 41.35 [37.59, 45.26] | 45.69 [40.75, 50.45] |
| MedGemma-4B | Zero-shot | 64.91 [59.71, 69.90] | 1.28 [0.51, 2.22] | 41.65 [37.66, 45.48] | 92.97 [90.47, 95.18] |
| MedGemma-4B | SFT-Only | 96.79 [94.72, 98.59] | 0.00 [0.00, 0.00] | 27.09 [24.78, 29.53] | 98.07 [96.65, 99.28] |
| MedGemma-4B | Outcome-GRPO | 99.08 [97.83, 100.00] | 0.00 [0.00, 0.00] | 24.78 [23.18, 26.45] | 100.00 [100.00, 100.00] |
| MedGemma-4B | Occlusion-GRPO | 99.54 [98.82, 100.00] | 0.26 [0.00, 0.65] | 23.85 [22.65, 24.99] | 99.65 [99.10, 100.00] |
| MedGemma-4B | CausalDDx-GRPO-only | 98.17 [96.79, 99.32] | 0.00 [0.00, 0.00] | 25.92 [23.99, 27.93] | 99.47 [98.78, 100.00] |
| MedGemma-4B | CausalDDx | 98.85 [97.75, 99.77] | 0.00 [0.00, 0.00] | 24.76 [23.21, 26.41] | 99.82 [99.45, 100.00] |
| HuatuoGPT-Vision-7B | External reference | 26.83 [22.12, 31.64] | 0.00 [0.00, 0.00] | 28.87 [26.07, 31.72] | 21.44 [17.63, 25.35] |
| Lingshu-7B | External reference | 47.71 [42.00, 53.27] | 0.00 [0.00, 0.00] | 52.35 [48.13, 56.37] | 97.89 [96.63, 98.96] |

| Backbone | Reference | Benign Recall | Invalid | Macro-F1 | Nonmalignant Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -9.40 [-13.73, -5.15] | +0.00 [+0.00, +0.00] | -2.81 [-6.64, +1.03] | -6.85 [-10.80, -2.96] |
| Qwen3.5-9B | Occlusion-GRPO | -8.94 [-13.11, -4.72] | +0.00 [+0.00, +0.00] | -5.62 [-9.51, -1.81] | -9.14 [-13.00, -5.39] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +4.82 [+2.00, +7.66] | +0.00 [+0.00, +0.00] | +3.40 [+0.59, +6.28] | +7.21 [+4.74, +9.78] |
| MedGemma-4B | Outcome-GRPO | -0.23 [-1.42, +0.94] | +0.00 [+0.00, +0.00] | -0.02 [-0.97, +0.97] | -0.18 [-0.55, +0.00] |
| MedGemma-4B | Occlusion-GRPO | -0.69 [-1.95, +0.46] | -0.26 [-0.65, +0.00] | +0.91 [-0.05, +2.06] | +0.18 [-0.36, +0.84] |
| MedGemma-4B | CausalDDx-GRPO-only | +0.69 [+0.00, +1.58] | +0.00 [+0.00, +0.00] | -1.16 [-2.47, -0.11] | +0.35 [+0.00, +0.90] |

### BUSI diagnosis · Screened cohort · C2a

779 observations in 610 groups. ID order 28b844b521d27ee42bd314a62e9086e3cdadea2d3ffcb05673abdc1a84ead86f. Group order dd4d9660002c8b24da67923e3d2113700fe05456965b09ce18e2ed9a5e7f1d79. Draws 1b4733d2bfb308d9f0f8aef5a8ec3fa7bedec7f26f2d794c923b723cc2f8c372.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 6 | 6 | 6 | 4 |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | 1 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | 0 |
| MedGemma-4B | Zero-shot | 10 | 10 | 10 | 0 |
| MedGemma-4B | SFT-Only | 0 | 0 | 0 | 0 |
| MedGemma-4B | Outcome-GRPO | 0 | 0 | 0 | 0 |
| MedGemma-4B | Occlusion-GRPO | 2 | 2 | 2 | 3 |
| MedGemma-4B | CausalDDx-GRPO-only | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx | 0 | 0 | 0 | 0 |
| HuatuoGPT-Vision-7B | External reference | 0 | 0 | 0 | 0 |
| Lingshu-7B | External reference | 0 | 0 | 0 | 485 |

| Model | Policy | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 88.23 [85.21, 90.97] | 74.73 [67.50, 81.64] | 68.01 [54.65, 75.13] | 90.00 [90.00, 91.41] |
| Qwen3.5-9B | SFT-Only | 83.38 [79.82, 86.64] | 64.48 [56.96, 72.96] | 54.13 [40.75, 66.00] | 90.00 [90.00, 91.44] |
| Qwen3.5-9B | Outcome-GRPO | 82.96 [79.37, 86.30] | 63.08 [55.53, 71.76] | 53.08 [42.83, 62.36] | 90.00 [90.00, 91.43] |
| Qwen3.5-9B | Occlusion-GRPO | 79.35 [75.51, 82.95] | 56.70 [49.27, 64.92] | 49.38 [34.73, 56.80] | 90.00 [90.00, 91.39] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 82.32 [78.63, 85.64] | 62.88 [55.74, 69.89] | 51.85 [42.91, 61.76] | 90.00 [90.00, 91.41] |
| Qwen3.5-9B | CausalDDx | 82.96 [79.33, 86.22] | 65.21 [58.28, 71.97] | 54.31 [41.25, 61.74] | 90.00 [90.00, 91.39] |
| MedGemma-4B | Zero-shot | 59.33 [54.19, 64.27] | 35.75 [29.95, 43.03] | 14.59 [7.90, 22.54] | 90.00 [90.00, 91.41] |
| MedGemma-4B | SFT-Only | 58.86 [53.72, 63.87] | 40.40 [33.88, 48.24] | 9.67 [4.30, 15.64] | 90.00 [90.00, 91.46] |
| MedGemma-4B | Outcome-GRPO | 58.98 [53.96, 63.78] | 40.11 [33.72, 47.72] | 12.30 [8.14, 18.44] | 90.00 [90.00, 91.46] |
| MedGemma-4B | Occlusion-GRPO | 59.75 [54.94, 64.45] | 36.64 [30.73, 43.75] | 18.28 [11.35, 26.40] | 90.00 [90.00, 91.41] |
| MedGemma-4B | CausalDDx-GRPO-only | 64.39 [59.63, 69.13] | 39.92 [33.83, 47.74] | 21.27 [14.17, 27.74] | 90.00 [90.00, 91.41] |
| MedGemma-4B | CausalDDx | 63.17 [58.27, 67.94] | 42.98 [36.34, 50.82] | 17.75 [8.50, 25.59] | 90.00 [90.00, 91.41] |
| HuatuoGPT-Vision-7B | External reference | 70.76 [66.11, 75.11] | 43.87 [37.44, 51.88] | 27.07 [18.79, 41.28] | 90.00 [90.00, 91.46] |
| Lingshu-7B | External reference | 91.22 [88.78, 93.42] | 78.90 [72.70, 84.85] | 71.18 [60.73, 77.90] | 90.00 [90.00, 91.40] |

| Backbone | Reference | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.01 [-1.53, +1.58] | +2.14 [-3.35, +6.55] | +1.23 [-6.20, +7.12] | +0.00 [-1.00, +0.99] |
| Qwen3.5-9B | Occlusion-GRPO | +3.61 [+1.76, +5.54] | +8.52 [+3.52, +12.70] | +4.92 [-3.42, +15.68] | +0.00 [-0.99, +1.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.64 [-0.10, +1.38] | +2.33 [-0.08, +4.78] | +2.46 [-4.38, +3.99] | +0.00 [-0.97, +0.97] |
| MedGemma-4B | Outcome-GRPO | +4.19 [+0.45, +7.98] | +2.87 [-1.26, +7.07] | +5.45 [-3.72, +12.80] | +0.00 [-1.01, +1.01] |
| MedGemma-4B | Occlusion-GRPO | +3.43 [-0.59, +7.52] | +6.34 [+1.20, +11.84] | -0.53 [-9.27, +8.04] | +0.00 [-1.01, +1.00] |
| MedGemma-4B | CausalDDx-GRPO-only | -1.21 [-4.51, +2.12] | +3.06 [-0.73, +6.87] | -3.51 [-10.76, +4.19] | +0.00 [-0.99, +1.00] |

| Model | Policy | Empty obs |
| --- | --- | ---: |
| Qwen3.5-9B | Zero-shot | 0.51 [0.13, 1.04] |
| Qwen3.5-9B | SFT-Only | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Outcome-GRPO | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Occlusion-GRPO | 0.13 [0.00, 0.39] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx | 0.00 [0.00, 0.00] |
| MedGemma-4B | Zero-shot | 0.00 [0.00, 0.00] |
| MedGemma-4B | SFT-Only | 0.00 [0.00, 0.00] |
| MedGemma-4B | Outcome-GRPO | 0.00 [0.00, 0.00] |
| MedGemma-4B | Occlusion-GRPO | 0.39 [0.00, 0.90] |
| MedGemma-4B | CausalDDx-GRPO-only | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx | 0.00 [0.00, 0.00] |
| HuatuoGPT-Vision-7B | External reference | 0.00 [0.00, 0.00] |
| Lingshu-7B | External reference | 62.26 [58.28, 66.27] |

| Backbone | Reference | Empty obs |
| --- | --- | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Occlusion-GRPO | -0.13 [-0.39, +0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Outcome-GRPO | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Occlusion-GRPO | -0.39 [-0.90, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |

### BUSI diagnosis · Without the conflicting BUSI pair · Raw

778 observations in 610 groups. ID order 629ea185fb06aeae1a49aaca1cdf562b077018138753209702e01a7d2bc66b8c. Group order cd6865b5193a4943a5c48684b0da5e8f64574003e46c315b2f3a81913248621f. Draws b6c88be21570cfa6300552cbee2c32dee8f616018807510f3826e6c8c77baa9f.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0 | 0 | 0 | — |
| Qwen3.5-9B | SFT-Only | 49 | 0 | 0 | — |
| Qwen3.5-9B | Outcome-GRPO | 46 | 0 | 0 | — |
| Qwen3.5-9B | Occlusion-GRPO | 29 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx-GRPO-only | 35 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx | 16 | 0 | 0 | — |
| MedGemma-4B | Zero-shot | 0 | 0 | 0 | — |
| MedGemma-4B | SFT-Only | 10 | 0 | 0 | — |
| MedGemma-4B | Outcome-GRPO | 11 | 1 | 0 | — |
| MedGemma-4B | Occlusion-GRPO | 327 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only | 25 | 0 | 0 | — |
| MedGemma-4B | CausalDDx | 3 | 0 | 0 | — |
| HuatuoGPT-Vision-7B | External reference | 0 | 0 | 0 | — |
| Lingshu-7B | External reference | 0 | 0 | 0 | — |

| Model | Policy | BAcc | Mal. Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 59.84 [56.39, 63.40] | 89.95 [85.49, 94.06] | 20.30 [12.59, 28.87] | 66.45 [62.58, 70.26] |
| Qwen3.5-9B | SFT-Only | 45.71 [42.04, 49.45] | 94.74 [91.19, 97.73] | 34.59 [24.63, 45.07] | 35.73 [31.95, 39.61] |
| Qwen3.5-9B | Outcome-GRPO | 52.31 [48.17, 56.40] | 89.47 [84.91, 93.60] | 35.34 [25.17, 45.65] | 48.07 [43.99, 52.06] |
| Qwen3.5-9B | Occlusion-GRPO | 51.98 [47.94, 56.06] | 90.43 [86.01, 94.44] | 31.58 [21.54, 42.03] | 48.71 [44.63, 52.73] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 51.39 [47.42, 55.33] | 92.34 [88.52, 95.73] | 33.83 [23.91, 44.12] | 46.27 [42.29, 50.25] |
| Qwen3.5-9B | CausalDDx | 54.25 [50.18, 58.35] | 89.95 [85.29, 94.09] | 36.09 [25.86, 46.45] | 50.90 [46.79, 54.95] |
| MedGemma-4B | Zero-shot | 48.68 [44.29, 52.89] | 15.31 [10.28, 20.67] | 64.66 [53.62, 75.00] | 52.19 [47.94, 56.31] |
| MedGemma-4B | SFT-Only | 35.13 [33.81, 36.61] | 8.61 [4.87, 12.92] | 0.00 [0.00, 0.00] | 56.56 [52.34, 60.76] |
| MedGemma-4B | Outcome-GRPO | 36.82 [35.16, 38.61] | 14.35 [9.68, 19.53] | 0.00 [0.00, 0.00] | 57.71 [53.52, 61.94] |
| MedGemma-4B | Occlusion-GRPO | 20.36 [18.46, 22.20] | 1.44 [0.00, 3.27] | 0.00 [0.00, 0.00] | 33.80 [29.79, 37.84] |
| MedGemma-4B | CausalDDx-GRPO-only | 33.78 [32.72, 34.99] | 4.78 [1.91, 8.22] | 0.00 [0.00, 0.00] | 55.40 [51.20, 59.59] |
| MedGemma-4B | CausalDDx | 36.32 [34.83, 37.94] | 11.48 [7.26, 16.24] | 0.00 [0.00, 0.00] | 57.71 [53.50, 61.87] |
| HuatuoGPT-Vision-7B | External reference | 34.95 [33.47, 36.71] | 1.44 [0.00, 3.29] | 5.26 [1.48, 10.17] | 56.30 [52.09, 60.50] |
| Lingshu-7B | External reference | 69.34 [66.26, 72.37] | 60.77 [53.74, 67.61] | 100.00 [100.00, 100.00] | 59.90 [55.63, 64.00] |

| Backbone | Reference | BAcc | Mal. Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +1.94 [+0.45, +3.50] | +0.48 [-1.01, +2.20] | +0.75 [-2.46, +4.20] | +2.83 [+1.16, +4.62] |
| Qwen3.5-9B | Occlusion-GRPO | +2.26 [+0.43, +4.24] | -0.48 [-3.77, +2.54] | +4.51 [+0.83, +9.01] | +2.19 [+0.39, +4.03] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +2.86 [+1.13, +4.75] | -2.39 [-5.00, +0.00] | +2.26 [-0.90, +6.71] | +4.63 [+2.77, +6.56] |
| MedGemma-4B | Outcome-GRPO | -0.50 [-1.85, +0.85] | -2.87 [-6.70, +0.94] | +0.00 [+0.00, +0.00] | +0.00 [-1.32, +1.32] |
| MedGemma-4B | Occlusion-GRPO | +15.96 [+13.58, +18.39] | +10.05 [+5.82, +14.75] | +0.00 [+0.00, +0.00] | +23.91 [+20.34, +27.67] |
| MedGemma-4B | CausalDDx-GRPO-only | +2.54 [+1.29, +3.91] | +6.70 [+3.57, +10.27] | +0.00 [+0.00, +0.00] | +2.31 [+0.91, +3.74] |

| Model | Policy | Benign Recall | Invalid | Macro-F1 | Nonmalignant Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 69.27 [64.14, 74.31] | 0.00 [0.00, 0.00] | 57.17 [52.46, 61.81] | 68.54 [63.86, 73.06] |
| Qwen3.5-9B | SFT-Only | 7.80 [5.19, 10.59] | 6.30 [4.44, 8.43] | 32.95 [29.05, 36.71] | 33.92 [29.22, 38.73] |
| Qwen3.5-9B | Outcome-GRPO | 32.11 [26.90, 37.27] | 5.91 [4.12, 7.89] | 47.36 [42.57, 51.80] | 43.06 [38.21, 47.92] |
| Qwen3.5-9B | Occlusion-GRPO | 33.94 [28.68, 39.21] | 3.73 [2.15, 5.60] | 47.01 [42.07, 51.59] | 42.18 [37.39, 47.02] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 27.98 [22.97, 33.03] | 4.50 [2.90, 6.36] | 45.10 [40.32, 49.57] | 38.66 [33.86, 43.48] |
| Qwen3.5-9B | CausalDDx | 36.70 [31.30, 42.11] | 2.06 [1.03, 3.18] | 49.03 [44.28, 53.53] | 46.75 [41.91, 51.68] |
| MedGemma-4B | Zero-shot | 66.06 [60.54, 71.33] | 0.00 [0.00, 0.00] | 44.02 [39.69, 48.09] | 93.32 [90.60, 95.69] |
| MedGemma-4B | SFT-Only | 96.79 [94.88, 98.40] | 1.29 [0.51, 2.24] | 28.99 [26.47, 31.65] | 97.01 [95.37, 98.44] |
| MedGemma-4B | Outcome-GRPO | 96.10 [94.06, 97.92] | 1.41 [0.62, 2.40] | 32.04 [29.18, 34.93] | 96.66 [94.92, 98.19] |
| MedGemma-4B | Occlusion-GRPO | 59.63 [54.18, 64.93] | 42.03 [38.08, 46.06] | 20.60 [18.72, 22.48] | 58.52 [53.75, 63.33] |
| MedGemma-4B | CausalDDx-GRPO-only | 96.56 [94.74, 98.17] | 3.21 [1.96, 4.56] | 26.88 [24.64, 29.25] | 96.13 [94.41, 97.73] |
| MedGemma-4B | CausalDDx | 97.48 [95.74, 98.92] | 0.39 [0.00, 0.90] | 30.66 [27.96, 33.42] | 98.07 [96.72, 99.16] |
| HuatuoGPT-Vision-7B | External reference | 98.17 [96.63, 99.35] | 0.00 [0.00, 0.00] | 27.97 [25.12, 31.26] | 99.82 [99.45, 100.00] |
| Lingshu-7B | External reference | 47.25 [41.46, 53.06] | 0.00 [0.00, 0.00] | 60.40 [56.17, 64.39] | 93.15 [90.53, 95.52] |

| Backbone | Reference | Benign Recall | Invalid | Macro-F1 | Nonmalignant Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +4.59 [+1.93, +7.51] | -3.86 [-5.42, -2.46] | +1.67 [+0.02, +3.39] | +3.69 [+1.47, +6.07] |
| Qwen3.5-9B | Occlusion-GRPO | +2.75 [+0.24, +5.34] | -1.67 [-3.05, -0.63] | +2.02 [+0.15, +4.07] | +4.57 [+2.26, +7.05] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +8.72 [+6.01, +11.71] | -2.44 [-3.76, -1.29] | +3.93 [+2.15, +5.91] | +8.08 [+5.62, +10.71] |
| MedGemma-4B | Outcome-GRPO | +1.38 [-0.22, +3.02] | -1.03 [-2.04, -0.13] | -1.38 [-3.44, +0.66] | +1.41 [+0.15, +2.86] |
| MedGemma-4B | Occlusion-GRPO | +37.84 [+32.26, +43.55] | -41.65 [-45.67, -37.63] | +10.05 [+7.13, +13.06] | +39.54 [+34.55, +44.52] |
| MedGemma-4B | CausalDDx-GRPO-only | +0.92 [-0.90, +2.76] | -2.83 [-4.08, -1.68] | +3.78 [+1.89, +5.84] | +1.93 [+0.19, +3.63] |

### BUSI diagnosis · Without the conflicting BUSI pair · Structured

778 observations in 610 groups. ID order 629ea185fb06aeae1a49aaca1cdf562b077018138753209702e01a7d2bc66b8c. Group order cd6865b5193a4943a5c48684b0da5e8f64574003e46c315b2f3a81913248621f. Draws b6c88be21570cfa6300552cbee2c32dee8f616018807510f3826e6c8c77baa9f.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 6 | 6 | 6 | 4 |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | 1 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | 0 |
| MedGemma-4B | Zero-shot | 10 | 10 | 10 | 0 |
| MedGemma-4B | SFT-Only | 0 | 0 | 0 | 0 |
| MedGemma-4B | Outcome-GRPO | 0 | 0 | 0 | 0 |
| MedGemma-4B | Occlusion-GRPO | 2 | 2 | 2 | 3 |
| MedGemma-4B | CausalDDx-GRPO-only | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx | 0 | 0 | 0 | 0 |
| HuatuoGPT-Vision-7B | External reference | 0 | 0 | 0 | 0 |
| Lingshu-7B | External reference | 0 | 0 | 0 | 486 |

| Model | Policy | BAcc | Mal. Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 64.43 [60.26, 68.52] | 91.39 [87.21, 95.19] | 41.35 [30.88, 51.91] | 65.55 [61.57, 69.43] |
| Qwen3.5-9B | SFT-Only | 46.73 [44.39, 49.02] | 92.34 [88.50, 95.75] | 1.50 [0.00, 3.94] | 51.03 [46.92, 55.09] |
| Qwen3.5-9B | Outcome-GRPO | 50.24 [47.47, 52.98] | 88.52 [83.74, 92.82] | 6.02 [2.00, 10.67] | 56.30 [52.18, 60.39] |
| Qwen3.5-9B | Occlusion-GRPO | 50.84 [47.57, 54.24] | 83.25 [77.67, 88.34] | 13.53 [7.25, 20.71] | 55.91 [51.88, 59.90] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 46.57 [44.26, 48.86] | 94.74 [91.54, 97.57] | 3.01 [0.68, 6.25] | 49.49 [45.44, 53.53] |
| Qwen3.5-9B | CausalDDx | 48.54 [45.96, 51.20] | 92.82 [89.08, 96.14] | 6.02 [2.00, 10.85] | 52.19 [48.13, 56.24] |
| MedGemma-4B | Zero-shot | 47.11 [42.89, 51.08] | 11.00 [6.94, 15.35] | 65.41 [54.55, 75.68] | 50.51 [46.39, 54.51] |
| MedGemma-4B | SFT-Only | 34.18 [32.95, 35.50] | 5.74 [2.63, 9.38] | 0.00 [0.00, 0.00] | 55.78 [51.52, 59.95] |
| MedGemma-4B | Outcome-GRPO | 33.51 [32.88, 34.18] | 1.44 [0.00, 3.26] | 0.00 [0.00, 0.00] | 55.91 [51.68, 60.13] |
| MedGemma-4B | Occlusion-GRPO | 33.18 [32.94, 33.33] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 55.78 [51.52, 59.97] |
| MedGemma-4B | CausalDDx-GRPO-only | 33.84 [33.04, 34.73] | 3.35 [1.03, 5.98] | 0.00 [0.00, 0.00] | 55.91 [51.65, 60.16] |
| MedGemma-4B | CausalDDx | 33.43 [32.91, 34.03] | 1.44 [0.00, 3.23] | 0.00 [0.00, 0.00] | 55.78 [51.54, 60.03] |
| HuatuoGPT-Vision-7B | External reference | 39.89 [37.80, 41.95] | 92.82 [88.73, 96.48] | 0.00 [0.00, 0.00] | 39.97 [36.03, 43.98] |
| Lingshu-7B | External reference | 60.96 [58.09, 63.88] | 35.41 [28.95, 42.16] | 100.00 [100.00, 100.00] | 53.21 [49.04, 57.38] |

| Backbone | Reference | BAcc | Mal. Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -1.70 [-4.39, +1.03] | +4.31 [+0.00, +8.76] | +0.00 [-5.51, +5.69] | -4.11 [-6.94, -1.29] |
| Qwen3.5-9B | Occlusion-GRPO | -2.30 [-5.40, +0.74] | +9.57 [+4.44, +15.03] | -7.52 [-13.97, -1.64] | -3.73 [-6.72, -0.65] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +1.97 [+0.17, +3.82] | -1.91 [-4.33, +0.00] | +3.01 [-0.87, +7.23] | +2.70 [+0.89, +4.57] |
| MedGemma-4B | Outcome-GRPO | -0.08 [-0.67, +0.54] | +0.00 [-1.42, +1.41] | +0.00 [+0.00, +0.00] | -0.13 [-0.90, +0.64] |
| MedGemma-4B | Occlusion-GRPO | +0.25 [-0.31, +0.87] | +1.44 [+0.00, +3.23] | +0.00 [+0.00, +0.00] | +0.00 [-0.73, +0.66] |
| MedGemma-4B | CausalDDx-GRPO-only | -0.41 [-1.12, +0.20] | -1.91 [-3.95, -0.45] | +0.00 [+0.00, +0.00] | -0.13 [-0.78, +0.52] |

| Model | Policy | Benign Recall | Invalid | Macro-F1 | Nonmalignant Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 60.55 [55.09, 65.89] | 0.77 [0.25, 1.43] | 62.08 [57.26, 66.57] | 63.27 [58.41, 67.99] |
| Qwen3.5-9B | SFT-Only | 46.33 [40.68, 51.83] | 0.00 [0.00, 0.00] | 38.18 [35.12, 41.28] | 41.83 [36.98, 46.49] |
| Qwen3.5-9B | Outcome-GRPO | 56.19 [50.55, 61.68] | 0.00 [0.00, 0.00] | 44.13 [40.45, 47.90] | 52.37 [47.48, 57.24] |
| Qwen3.5-9B | Occlusion-GRPO | 55.73 [50.23, 61.14] | 0.00 [0.00, 0.00] | 46.94 [42.69, 51.33] | 54.66 [49.82, 59.53] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 41.97 [36.56, 47.32] | 0.00 [0.00, 0.00] | 37.91 [34.61, 41.18] | 38.31 [33.62, 43.09] |
| Qwen3.5-9B | CausalDDx | 46.79 [41.16, 52.37] | 0.00 [0.00, 0.00] | 41.32 [37.55, 45.19] | 45.52 [40.67, 50.28] |
| MedGemma-4B | Zero-shot | 64.91 [59.82, 70.00] | 1.29 [0.52, 2.19] | 41.70 [37.67, 45.51] | 92.97 [90.46, 95.19] |
| MedGemma-4B | SFT-Only | 96.79 [94.69, 98.58] | 0.00 [0.00, 0.00] | 27.13 [24.83, 29.55] | 98.07 [96.66, 99.28] |
| MedGemma-4B | Outcome-GRPO | 99.08 [97.81, 100.00] | 0.00 [0.00, 0.00] | 24.80 [23.20, 26.48] | 100.00 [100.00, 100.00] |
| MedGemma-4B | Occlusion-GRPO | 99.54 [98.82, 100.00] | 0.26 [0.00, 0.65] | 23.87 [22.67, 24.99] | 99.65 [99.10, 100.00] |
| MedGemma-4B | CausalDDx-GRPO-only | 98.17 [96.79, 99.32] | 0.00 [0.00, 0.00] | 25.95 [24.03, 27.97] | 99.47 [98.78, 100.00] |
| MedGemma-4B | CausalDDx | 98.85 [97.76, 99.77] | 0.00 [0.00, 0.00] | 24.78 [23.20, 26.47] | 99.82 [99.45, 100.00] |
| HuatuoGPT-Vision-7B | External reference | 26.83 [22.17, 31.76] | 0.00 [0.00, 0.00] | 28.83 [26.01, 31.64] | 21.44 [17.69, 25.36] |
| Lingshu-7B | External reference | 47.48 [41.72, 53.08] | 0.00 [0.00, 0.00] | 52.35 [48.18, 56.40] | 97.89 [96.62, 98.97] |

| Backbone | Reference | Benign Recall | Invalid | Macro-F1 | Nonmalignant Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -9.40 [-13.65, -5.12] | +0.00 [+0.00, +0.00] | -2.82 [-6.60, +1.02] | -6.85 [-10.75, -2.91] |
| Qwen3.5-9B | Occlusion-GRPO | -8.94 [-13.15, -4.71] | +0.00 [+0.00, +0.00] | -5.62 [-9.56, -1.82] | -9.14 [-12.93, -5.38] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +4.82 [+1.96, +7.67] | +0.00 [+0.00, +0.00] | +3.41 [+0.60, +6.18] | +7.21 [+4.71, +9.71] |
| MedGemma-4B | Outcome-GRPO | -0.23 [-1.44, +0.93] | +0.00 [+0.00, +0.00] | -0.02 [-0.98, +0.95] | -0.18 [-0.55, +0.00] |
| MedGemma-4B | Occlusion-GRPO | -0.69 [-1.91, +0.46] | -0.26 [-0.65, +0.00] | +0.91 [-0.05, +2.06] | +0.18 [-0.36, +0.84] |
| MedGemma-4B | CausalDDx-GRPO-only | +0.69 [+0.00, +1.58] | +0.00 [+0.00, +0.00] | -1.16 [-2.49, -0.14] | +0.35 [+0.00, +0.90] |

### BUSI diagnosis · Without the conflicting BUSI pair · C2a

778 observations in 610 groups. ID order 629ea185fb06aeae1a49aaca1cdf562b077018138753209702e01a7d2bc66b8c. Group order cd6865b5193a4943a5c48684b0da5e8f64574003e46c315b2f3a81913248621f. Draws b6c88be21570cfa6300552cbee2c32dee8f616018807510f3826e6c8c77baa9f.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 6 | 6 | 6 | 4 |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | 1 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | 0 |
| MedGemma-4B | Zero-shot | 10 | 10 | 10 | 0 |
| MedGemma-4B | SFT-Only | 0 | 0 | 0 | 0 |
| MedGemma-4B | Outcome-GRPO | 0 | 0 | 0 | 0 |
| MedGemma-4B | Occlusion-GRPO | 2 | 2 | 2 | 3 |
| MedGemma-4B | CausalDDx-GRPO-only | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx | 0 | 0 | 0 | 0 |
| HuatuoGPT-Vision-7B | External reference | 0 | 0 | 0 | 0 |
| Lingshu-7B | External reference | 0 | 0 | 0 | 486 |

| Model | Policy | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 88.42 [85.36, 91.16] | 74.88 [67.58, 81.81] | 67.84 [55.25, 75.54] | 90.43 [90.00, 91.43] |
| Qwen3.5-9B | SFT-Only | 83.60 [80.12, 86.83] | 64.55 [57.12, 73.08] | 53.95 [41.89, 66.67] | 90.43 [90.00, 91.43] |
| Qwen3.5-9B | Outcome-GRPO | 83.20 [79.68, 86.49] | 63.15 [55.56, 71.98] | 52.90 [43.60, 63.00] | 90.43 [90.00, 91.43] |
| Qwen3.5-9B | Occlusion-GRPO | 79.50 [75.60, 83.11] | 56.60 [49.32, 65.05] | 49.21 [35.61, 57.42] | 90.43 [90.00, 91.42] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 82.47 [78.91, 85.76] | 62.89 [55.98, 69.98] | 51.67 [43.70, 62.35] | 90.43 [90.00, 91.41] |
| Qwen3.5-9B | CausalDDx | 83.12 [79.62, 86.39] | 65.24 [58.54, 71.98] | 54.13 [42.41, 62.46] | 90.43 [90.00, 91.43] |
| MedGemma-4B | Zero-shot | 59.58 [54.59, 64.64] | 35.78 [30.18, 43.22] | 14.41 [7.95, 23.28] | 90.43 [90.00, 91.40] |
| MedGemma-4B | SFT-Only | 59.01 [53.81, 64.09] | 40.42 [33.88, 48.13] | 8.08 [4.23, 16.10] | 90.43 [90.00, 91.47] |
| MedGemma-4B | Outcome-GRPO | 59.15 [54.15, 64.08] | 40.13 [33.83, 47.69] | 12.13 [8.27, 19.01] | 90.43 [90.00, 91.43] |
| MedGemma-4B | Occlusion-GRPO | 60.01 [55.11, 64.78] | 36.68 [30.75, 43.79] | 18.10 [11.55, 26.99] | 90.43 [90.00, 91.41] |
| MedGemma-4B | CausalDDx-GRPO-only | 64.65 [59.93, 69.42] | 39.97 [33.76, 47.87] | 21.09 [14.56, 28.42] | 90.43 [90.00, 91.40] |
| MedGemma-4B | CausalDDx | 63.38 [58.41, 68.27] | 43.01 [36.45, 50.74] | 17.57 [9.62, 26.06] | 90.43 [90.00, 91.43] |
| HuatuoGPT-Vision-7B | External reference | 70.80 [66.14, 75.17] | 43.84 [37.31, 52.02] | 25.66 [18.73, 41.67] | 90.43 [90.00, 91.44] |
| Lingshu-7B | External reference | 91.38 [88.97, 93.56] | 79.05 [72.70, 85.03] | 71.18 [61.71, 78.98] | 90.43 [90.00, 91.44] |

| Backbone | Reference | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -0.08 [-1.62, +1.50] | +2.09 [-3.58, +6.46] | +1.23 [-6.06, +6.88] | +0.00 [-1.00, +1.01] |
| Qwen3.5-9B | Occlusion-GRPO | +3.63 [+1.73, +5.60] | +8.64 [+3.55, +12.87] | +4.92 [-3.05, +15.09] | +0.00 [-1.01, +1.02] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.65 [-0.09, +1.40] | +2.35 [-0.00, +4.81] | +2.46 [-4.12, +4.02] | +0.00 [-0.97, +1.00] |
| MedGemma-4B | Outcome-GRPO | +4.23 [+0.44, +7.98] | +2.88 [-1.19, +7.07] | +5.45 [-2.97, +13.28] | +0.00 [-1.02, +1.02] |
| MedGemma-4B | Occlusion-GRPO | +3.37 [-0.69, +7.51] | +6.33 [+1.13, +11.85] | -0.53 [-9.32, +8.15] | +0.00 [-1.01, +1.02] |
| MedGemma-4B | CausalDDx-GRPO-only | -1.27 [-4.54, +2.13] | +3.04 [-0.78, +6.88] | -3.51 [-10.49, +4.40] | +0.00 [-1.00, +1.00] |

| Model | Policy | Empty obs |
| --- | --- | ---: |
| Qwen3.5-9B | Zero-shot | 0.51 [0.13, 1.05] |
| Qwen3.5-9B | SFT-Only | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Outcome-GRPO | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Occlusion-GRPO | 0.13 [0.00, 0.39] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx | 0.00 [0.00, 0.00] |
| MedGemma-4B | Zero-shot | 0.00 [0.00, 0.00] |
| MedGemma-4B | SFT-Only | 0.00 [0.00, 0.00] |
| MedGemma-4B | Outcome-GRPO | 0.00 [0.00, 0.00] |
| MedGemma-4B | Occlusion-GRPO | 0.39 [0.00, 0.90] |
| MedGemma-4B | CausalDDx-GRPO-only | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx | 0.00 [0.00, 0.00] |
| HuatuoGPT-Vision-7B | External reference | 0.00 [0.00, 0.00] |
| Lingshu-7B | External reference | 62.47 [58.55, 66.49] |

| Backbone | Reference | Empty obs |
| --- | --- | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Occlusion-GRPO | -0.13 [-0.39, +0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Outcome-GRPO | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Occlusion-GRPO | -0.39 [-0.90, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |

### PathVQA closed · Official cohort · Raw

3,362 observations in 839 groups. ID order af9c50ba1f26438a6470e79007e6128ddffb2c1203a4b7a8f743a71eeee2c022. Group order 46dec32b7715c5225cbacb6a5af24897ef66e46babff14cdb3ac6d5ff850fd01. Draws 16f5c30fcd1d3bf7cb15d0df32ead4841bf34b3f55cdc4706d4fc13fc351d009.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0 | 0 | 0 | — |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | — |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | — |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | — |
| MedGemma-4B | Zero-shot | 112 | 1 | 1 | — |
| MedGemma-4B | SFT-Only | 18 | 0 | 0 | — |
| MedGemma-4B | Outcome-GRPO | 65 | 0 | 0 | — |
| MedGemma-4B | Occlusion-GRPO | 149 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only | 33 | 0 | 0 | — |
| MedGemma-4B | CausalDDx | 25 | 0 | 0 | — |
| HuatuoGPT-Vision-7B | External reference | 1 | 0 | 0 | — |
| Lingshu-7B | External reference | 1 | 0 | 0 | — |

| Model | Policy | Acc | BAcc | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 76.83 [75.53, 78.14] | 75.75 [74.41, 77.08] | 80.62 [79.50, 81.72] | 62.29 [59.84, 64.76] |
| Qwen3.5-9B | SFT-Only | 64.25 [62.78, 65.68] | 62.55 [61.11, 64.03] | 71.65 [70.39, 72.89] | 41.46 [38.84, 44.08] |
| Qwen3.5-9B | Outcome-GRPO | 63.80 [62.30, 65.31] | 62.64 [61.13, 64.14] | 69.72 [68.30, 71.12] | 48.12 [45.46, 50.71] |
| Qwen3.5-9B | Occlusion-GRPO | 63.86 [62.36, 65.34] | 62.50 [61.00, 63.97] | 70.36 [68.99, 71.70] | 45.60 [43.00, 48.16] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 63.92 [62.44, 65.42] | 63.02 [61.53, 64.52] | 68.97 [67.49, 70.43] | 51.81 [49.24, 54.37] |
| Qwen3.5-9B | CausalDDx | 63.56 [62.09, 65.04] | 62.29 [60.81, 63.77] | 69.86 [68.50, 71.24] | 46.38 [43.74, 48.97] |
| MedGemma-4B | Zero-shot | 63.83 [62.26, 65.38] | 62.88 [61.32, 64.44] | 69.04 [67.58, 70.50] | 51.10 [48.40, 53.79] |
| MedGemma-4B | SFT-Only | 67.01 [65.49, 68.51] | 67.02 [65.48, 68.53] | 68.66 [66.97, 70.28] | 67.14 [64.64, 69.63] |
| MedGemma-4B | Outcome-GRPO | 65.73 [64.14, 67.31] | 66.52 [64.95, 68.08] | 64.13 [62.12, 66.11] | 76.33 [74.10, 78.54] |
| MedGemma-4B | Occlusion-GRPO | 64.10 [62.50, 65.69] | 65.41 [63.85, 66.98] | 59.62 [57.31, 61.83] | 81.76 [79.66, 83.83] |
| MedGemma-4B | CausalDDx-GRPO-only | 65.97 [64.43, 67.49] | 67.21 [65.72, 68.71] | 62.17 [60.01, 64.31] | 82.66 [80.71, 84.59] |
| MedGemma-4B | CausalDDx | 66.66 [65.11, 68.18] | 67.44 [65.90, 68.95] | 65.15 [63.15, 67.05] | 77.17 [75.00, 79.30] |
| HuatuoGPT-Vision-7B | External reference | 66.84 [65.30, 68.37] | 66.12 [64.58, 67.67] | 70.96 [69.47, 72.44] | 57.24 [54.55, 59.87] |
| Lingshu-7B | External reference | 85.37 [84.09, 86.62] | 84.74 [83.43, 86.04] | 87.23 [86.12, 88.33] | 76.91 [74.63, 79.09] |

| Backbone | Reference | Acc | BAcc | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -0.24 [-0.73, +0.26] | -0.35 [-0.85, +0.15] | +0.15 [-0.28, +0.59] | -1.75 [-2.56, -0.99] |
| Qwen3.5-9B | Occlusion-GRPO | -0.30 [-0.88, +0.27] | -0.22 [-0.80, +0.35] | -0.49 [-1.01, +0.00] | +0.78 [-0.06, +1.62] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -0.36 [-1.07, +0.36] | -0.73 [-1.46, -0.01] | +0.90 [+0.29, +1.53] | -5.43 [-6.64, -4.33] |
| MedGemma-4B | Outcome-GRPO | +0.92 [+0.33, +1.51] | +0.92 [+0.33, +1.51] | +1.02 [+0.36, +1.69] | +0.84 [-0.07, +1.80] |
| MedGemma-4B | Occlusion-GRPO | +2.56 [+1.56, +3.53] | +2.03 [+1.00, +3.01] | +5.54 [+4.38, +6.68] | -4.59 [-6.32, -2.90] |
| MedGemma-4B | CausalDDx-GRPO-only | +0.68 [-0.12, +1.48] | +0.22 [-0.57, +1.01] | +2.98 [+2.05, +3.96] | -5.50 [-6.72, -4.35] |

| Model | Policy | Invalid | Pos. Recall |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0.00 [0.00, 0.00] | 89.21 [87.64, 90.76] |
| Qwen3.5-9B | SFT-Only | 0.00 [0.00, 0.00] | 83.65 [81.68, 85.55] |
| Qwen3.5-9B | Outcome-GRPO | 0.00 [0.00, 0.00] | 77.15 [74.92, 79.34] |
| Qwen3.5-9B | Occlusion-GRPO | 0.00 [0.00, 0.00] | 79.41 [77.27, 81.55] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0.00 [0.00, 0.00] | 74.23 [71.94, 76.46] |
| Qwen3.5-9B | CausalDDx | 0.00 [0.00, 0.00] | 78.19 [76.02, 80.32] |
| MedGemma-4B | Zero-shot | 3.33 [2.68, 4.04] | 74.67 [72.55, 76.77] |
| MedGemma-4B | SFT-Only | 0.54 [0.27, 0.85] | 66.91 [64.54, 69.19] |
| MedGemma-4B | Outcome-GRPO | 1.93 [1.40, 2.53] | 56.72 [54.17, 59.25] |
| MedGemma-4B | Occlusion-GRPO | 4.43 [3.61, 5.31] | 49.06 [46.43, 51.62] |
| MedGemma-4B | CausalDDx-GRPO-only | 0.98 [0.59, 1.43] | 51.76 [49.20, 54.31] |
| MedGemma-4B | CausalDDx | 0.74 [0.39, 1.16] | 57.71 [55.19, 60.21] |
| HuatuoGPT-Vision-7B | External reference | 0.03 [0.00, 0.09] | 75.00 [72.80, 77.18] |
| Lingshu-7B | External reference | 0.03 [0.00, 0.09] | 92.57 [91.19, 93.86] |

| Backbone | Reference | Invalid | Pos. Recall |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.00 [+0.00, +0.00] | +1.05 [+0.39, +1.74] |
| Qwen3.5-9B | Occlusion-GRPO | +0.00 [+0.00, +0.00] | -1.21 [-2.00, -0.44] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +3.96 [+3.10, +4.91] |
| MedGemma-4B | Outcome-GRPO | -1.19 [-1.59, -0.83] | +0.99 [+0.17, +1.84] |
| MedGemma-4B | Occlusion-GRPO | -3.69 [-4.39, -3.01] | +8.65 [+7.39, +9.93] |
| MedGemma-4B | CausalDDx-GRPO-only | -0.24 [-0.46, -0.03] | +5.95 [+4.86, +7.06] |

### PathVQA closed · Screened cohort · Raw

3,344 observations in 835 groups. ID order e6f793d297d46ba35624d26e48d7deeab5a384d4b2e0b24d0d870f0c40700cbc. Group order 4702bf0ba17cabd12e8fba1ebebb4eed32c7ba1b96373b5ded65f57f2948f875. Draws 12ee451df785e2a1f1c0ed8eda1885dbd63132d0f6c981a460fb71b59515a224.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0 | 0 | 0 | — |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | — |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | — |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | — |
| MedGemma-4B | Zero-shot | 111 | 1 | 1 | — |
| MedGemma-4B | SFT-Only | 18 | 0 | 0 | — |
| MedGemma-4B | Outcome-GRPO | 65 | 0 | 0 | — |
| MedGemma-4B | Occlusion-GRPO | 148 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only | 33 | 0 | 0 | — |
| MedGemma-4B | CausalDDx | 25 | 0 | 0 | — |
| HuatuoGPT-Vision-7B | External reference | 1 | 0 | 0 | — |
| Lingshu-7B | External reference | 1 | 0 | 0 | — |

| Model | Policy | Acc | BAcc | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 76.76 [75.45, 78.06] | 75.68 [74.31, 77.01] | 80.57 [79.47, 81.66] | 62.20 [59.72, 64.65] |
| Qwen3.5-9B | SFT-Only | 64.26 [62.79, 65.68] | 62.56 [61.11, 63.96] | 71.68 [70.39, 72.91] | 41.44 [38.83, 44.05] |
| Qwen3.5-9B | Outcome-GRPO | 63.82 [62.29, 65.32] | 62.64 [61.10, 64.14] | 69.75 [68.30, 71.15] | 48.08 [45.36, 50.66] |
| Qwen3.5-9B | Occlusion-GRPO | 63.85 [62.32, 65.31] | 62.48 [60.97, 63.93] | 70.36 [68.95, 71.72] | 45.54 [42.90, 48.08] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 63.91 [62.39, 65.38] | 63.00 [61.47, 64.48] | 68.98 [67.48, 70.41] | 51.72 [49.08, 54.29] |
| Qwen3.5-9B | CausalDDx | 63.58 [62.10, 65.05] | 62.29 [60.80, 63.74] | 69.90 [68.52, 71.24] | 46.32 [43.63, 48.91] |
| MedGemma-4B | Zero-shot | 63.82 [62.28, 65.33] | 62.86 [61.34, 64.39] | 69.05 [67.63, 70.50] | 51.01 [48.25, 53.72] |
| MedGemma-4B | SFT-Only | 66.96 [65.44, 68.46] | 66.96 [65.46, 68.46] | 68.62 [66.97, 70.25] | 67.08 [64.56, 69.51] |
| MedGemma-4B | Outcome-GRPO | 65.70 [64.10, 67.26] | 66.49 [64.90, 68.03] | 64.12 [62.06, 66.11] | 76.25 [73.99, 78.45] |
| MedGemma-4B | Occlusion-GRPO | 64.03 [62.42, 65.60] | 65.34 [63.78, 66.88] | 59.56 [57.32, 61.76] | 81.65 [79.51, 83.72] |
| MedGemma-4B | CausalDDx-GRPO-only | 65.91 [64.36, 67.41] | 67.15 [65.66, 68.60] | 62.13 [59.94, 64.23] | 82.56 [80.55, 84.47] |
| MedGemma-4B | CausalDDx | 66.63 [65.11, 68.17] | 67.41 [65.92, 68.92] | 65.15 [63.13, 67.08] | 77.10 [74.90, 79.25] |
| HuatuoGPT-Vision-7B | External reference | 66.72 [65.14, 68.19] | 66.00 [64.42, 67.52] | 70.86 [69.35, 72.32] | 57.12 [54.40, 59.73] |
| Lingshu-7B | External reference | 85.32 [84.00, 86.58] | 84.68 [83.33, 85.98] | 87.20 [86.05, 88.29] | 76.84 [74.51, 79.07] |

| Backbone | Reference | Acc | BAcc | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -0.24 [-0.73, +0.27] | -0.35 [-0.85, +0.15] | +0.15 [-0.28, +0.59] | -1.76 [-2.56, -0.98] |
| Qwen3.5-9B | Occlusion-GRPO | -0.27 [-0.84, +0.30] | -0.19 [-0.76, +0.38] | -0.46 [-0.98, +0.04] | +0.78 [+0.00, +1.64] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -0.33 [-1.05, +0.39] | -0.71 [-1.44, +0.02] | +0.92 [+0.29, +1.55] | -5.40 [-6.58, -4.27] |
| MedGemma-4B | Outcome-GRPO | +0.93 [+0.33, +1.54] | +0.92 [+0.32, +1.54] | +1.02 [+0.36, +1.71] | +0.85 [-0.07, +1.83] |
| MedGemma-4B | Occlusion-GRPO | +2.60 [+1.60, +3.60] | +2.07 [+1.05, +3.08] | +5.58 [+4.45, +6.78] | -4.55 [-6.29, -2.88] |
| MedGemma-4B | CausalDDx-GRPO-only | +0.72 [-0.06, +1.51] | +0.26 [-0.52, +1.04] | +3.02 [+2.09, +4.00] | -5.47 [-6.70, -4.32] |

| Model | Policy | Invalid | Pos. Recall |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0.00 [0.00, 0.00] | 89.15 [87.57, 90.71] |
| Qwen3.5-9B | SFT-Only | 0.00 [0.00, 0.00] | 83.67 [81.65, 85.64] |
| Qwen3.5-9B | Outcome-GRPO | 0.00 [0.00, 0.00] | 77.20 [74.91, 79.42] |
| Qwen3.5-9B | Occlusion-GRPO | 0.00 [0.00, 0.00] | 79.41 [77.17, 81.55] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0.00 [0.00, 0.00] | 74.27 [71.92, 76.51] |
| Qwen3.5-9B | CausalDDx | 0.00 [0.00, 0.00] | 78.25 [76.03, 80.38] |
| MedGemma-4B | Zero-shot | 3.32 [2.68, 3.99] | 74.71 [72.59, 76.82] |
| MedGemma-4B | SFT-Only | 0.54 [0.27, 0.84] | 66.85 [64.53, 69.21] |
| MedGemma-4B | Outcome-GRPO | 1.94 [1.40, 2.54] | 56.72 [54.08, 59.28] |
| MedGemma-4B | Occlusion-GRPO | 4.43 [3.59, 5.32] | 49.03 [46.40, 51.62] |
| MedGemma-4B | CausalDDx-GRPO-only | 0.99 [0.60, 1.43] | 51.74 [49.14, 54.30] |
| MedGemma-4B | CausalDDx | 0.75 [0.39, 1.15] | 57.72 [55.14, 60.25] |
| HuatuoGPT-Vision-7B | External reference | 0.03 [0.00, 0.09] | 74.88 [72.68, 77.06] |
| Lingshu-7B | External reference | 0.03 [0.00, 0.09] | 92.53 [91.13, 93.82] |

| Backbone | Reference | Invalid | Pos. Recall |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.00 [+0.00, +0.00] | +1.05 [+0.39, +1.74] |
| Qwen3.5-9B | Occlusion-GRPO | +0.00 [+0.00, +0.00] | -1.16 [-1.98, -0.38] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +3.98 [+3.11, +4.92] |
| MedGemma-4B | Outcome-GRPO | -1.20 [-1.60, -0.84] | +1.00 [+0.17, +1.86] |
| MedGemma-4B | Occlusion-GRPO | -3.68 [-4.40, -2.99] | +8.69 [+7.43, +9.99] |
| MedGemma-4B | CausalDDx-GRPO-only | -0.24 [-0.47, -0.03] | +5.98 [+4.91, +7.10] |

### PathVQA open · Official cohort · Raw

3,357 observations in 849 groups. ID order 71b976606d66bccce7cdc3cf85a7647cc843cfb696affe63702c3fc841281a20. Group order 5f7d868c6ae78326d437c2a0b2b3f670ccdea66b78118f8d423da0572f58f57a. Draws e93ca7ecd6af763366325c550a5586ffcf83434e2192e9d6923782efa957438e.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0 | 0 | 0 | — |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | — |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | — |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | — |
| MedGemma-4B | Zero-shot | 0 | 5 | 0 | — |
| MedGemma-4B | SFT-Only | 0 | 53 | 0 | — |
| MedGemma-4B | Outcome-GRPO | 0 | 20 | 0 | — |
| MedGemma-4B | Occlusion-GRPO | 0 | 84 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only | 0 | 26 | 0 | — |
| MedGemma-4B | CausalDDx | 0 | 27 | 0 | — |
| HuatuoGPT-Vision-7B | External reference | 0 | 0 | 0 | — |
| Lingshu-7B | External reference | 0 | 0 | 0 | — |

| Model | Policy | Token Recall | Token F1 | Invalid |
| --- | --- | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 9.46 [8.43, 10.53] | 9.66 [8.63, 10.72] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | SFT-Only | 2.17 [1.71, 2.65] | 2.09 [1.66, 2.54] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Outcome-GRPO | 2.77 [2.25, 3.32] | 2.67 [2.16, 3.19] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Occlusion-GRPO | 2.96 [2.45, 3.49] | 2.81 [2.33, 3.31] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 2.70 [2.17, 3.23] | 2.53 [2.04, 3.04] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx | 2.92 [2.38, 3.50] | 2.75 [2.23, 3.30] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Zero-shot | 10.00 [8.97, 11.08] | 2.55 [2.29, 2.83] | 0.00 [0.00, 0.00] |
| MedGemma-4B | SFT-Only | 3.75 [3.14, 4.40] | 1.77 [1.48, 2.07] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Outcome-GRPO | 3.91 [3.27, 4.57] | 1.81 [1.53, 2.10] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Occlusion-GRPO | 3.89 [3.28, 4.55] | 1.70 [1.43, 1.98] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-GRPO-only | 3.78 [3.18, 4.41] | 1.71 [1.45, 1.99] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx | 3.75 [3.14, 4.39] | 1.70 [1.42, 1.99] | 0.00 [0.00, 0.00] |
| HuatuoGPT-Vision-7B | External reference | 4.76 [4.07, 5.47] | 5.03 [4.33, 5.75] | 0.00 [0.00, 0.00] |
| Lingshu-7B | External reference | 29.86 [28.00, 31.80] | 30.32 [28.45, 32.26] | 0.00 [0.00, 0.00] |

| Backbone | Reference | Token Recall | Token F1 | Invalid |
| --- | --- | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.15 [-0.25, +0.55] | +0.09 [-0.26, +0.44] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Occlusion-GRPO | -0.03 [-0.51, +0.46] | -0.06 [-0.52, +0.41] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.22 [+0.01, +0.45] | +0.22 [+0.03, +0.43] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Outcome-GRPO | -0.15 [-0.57, +0.26] | -0.11 [-0.27, +0.06] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Occlusion-GRPO | -0.14 [-0.69, +0.39] | +0.00 [-0.22, +0.22] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only | -0.03 [-0.42, +0.37] | -0.01 [-0.18, +0.16] | +0.00 [+0.00, +0.00] |

### PathVQA open · Screened cohort · Raw

3,343 observations in 845 groups. ID order 0fbcebbcffd2a2a0a238ce6bb6ddb304a6de2a4a62a0f221813caca409ff32a9. Group order a8dcf8499d136a20f3dcb3c69df1596a40cc221d3dc6bd7c016804805c48efcc. Draws 6b6bd379f10fb204e929634f63e61d58794c9fe891287c38d9f48704b727538f.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0 | 0 | 0 | — |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | — |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | — |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | — |
| MedGemma-4B | Zero-shot | 0 | 5 | 0 | — |
| MedGemma-4B | SFT-Only | 0 | 53 | 0 | — |
| MedGemma-4B | Outcome-GRPO | 0 | 20 | 0 | — |
| MedGemma-4B | Occlusion-GRPO | 0 | 84 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only | 0 | 26 | 0 | — |
| MedGemma-4B | CausalDDx | 0 | 27 | 0 | — |
| HuatuoGPT-Vision-7B | External reference | 0 | 0 | 0 | — |
| Lingshu-7B | External reference | 0 | 0 | 0 | — |

| Model | Policy | Token Recall | Token F1 | Invalid |
| --- | --- | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 9.43 [8.37, 10.52] | 9.64 [8.62, 10.73] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | SFT-Only | 2.17 [1.71, 2.68] | 2.09 [1.66, 2.57] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Outcome-GRPO | 2.78 [2.25, 3.34] | 2.67 [2.17, 3.20] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Occlusion-GRPO | 2.97 [2.46, 3.51] | 2.82 [2.34, 3.34] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 2.71 [2.18, 3.27] | 2.54 [2.05, 3.07] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx | 2.94 [2.38, 3.54] | 2.76 [2.24, 3.35] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Zero-shot | 9.93 [8.92, 11.02] | 2.54 [2.28, 2.81] | 0.00 [0.00, 0.00] |
| MedGemma-4B | SFT-Only | 3.75 [3.14, 4.42] | 1.76 [1.48, 2.08] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Outcome-GRPO | 3.91 [3.30, 4.58] | 1.80 [1.52, 2.10] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Occlusion-GRPO | 3.90 [3.28, 4.57] | 1.69 [1.43, 1.98] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-GRPO-only | 3.79 [3.19, 4.42] | 1.71 [1.45, 1.99] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx | 3.76 [3.16, 4.42] | 1.70 [1.43, 1.99] | 0.00 [0.00, 0.00] |
| HuatuoGPT-Vision-7B | External reference | 4.70 [4.01, 5.42] | 4.98 [4.26, 5.71] | 0.00 [0.00, 0.00] |
| Lingshu-7B | External reference | 29.86 [28.01, 31.79] | 30.32 [28.47, 32.24] | 0.00 [0.00, 0.00] |

| Backbone | Reference | Token Recall | Token F1 | Invalid |
| --- | --- | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.16 [-0.23, +0.56] | +0.10 [-0.25, +0.45] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Occlusion-GRPO | -0.03 [-0.52, +0.46] | -0.06 [-0.52, +0.41] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.23 [+0.01, +0.45] | +0.22 [+0.02, +0.43] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Outcome-GRPO | -0.14 [-0.54, +0.26] | -0.10 [-0.26, +0.07] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Occlusion-GRPO | -0.14 [-0.70, +0.41] | +0.01 [-0.22, +0.23] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only | -0.02 [-0.42, +0.37] | -0.01 [-0.18, +0.16] | +0.00 [+0.00, +0.00] |

### RFMiD C1 · Official cohort · Raw

1,000 observations in 515 groups. ID order bfaf9beea5a42e49097076b483ef7c8ec701f2e83a22a2ebc1481dda9714e469. Group order f4d498b60045d574fa7dfdc96a6d52dd6eb4a04e9c5c2987428b27041428cfdc. Draws b45e839882a91cc4b661b9512a5c60b758d5a9bdeabd9e507c4b7b41d637bdc5.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0 | 1 | 0 | — |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | — |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | — |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | — |
| MedGemma-4B | Zero-shot | 0 | 0 | 0 | — |
| MedGemma-4B | SFT-Only | 0 | 0 | 0 | — |
| MedGemma-4B | Outcome-GRPO | 0 | 0 | 0 | — |
| MedGemma-4B | Occlusion-GRPO | 0 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only | 0 | 0 | 0 | — |
| MedGemma-4B | CausalDDx | 0 | 0 | 0 | — |
| HuatuoGPT-Vision-7B | External reference | 0 | 0 | 0 | — |
| Lingshu-7B | External reference | 0 | 0 | 0 | — |

| Model | Policy | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 75.20 [72.20, 78.10] | 95.33 [93.74, 96.80] | 4.67 [3.20, 6.26] | 4.67 [3.20, 6.26] |
| Qwen3.5-9B | SFT-Only | 89.33 [87.06, 91.43] | 91.33 [89.31, 93.26] | 8.67 [6.74, 10.69] | 8.67 [6.74, 10.69] |
| Qwen3.5-9B | Outcome-GRPO | 85.33 [82.71, 87.79] | 84.27 [81.62, 86.83] | 15.73 [13.17, 18.38] | 15.73 [13.17, 18.38] |
| Qwen3.5-9B | Occlusion-GRPO | 80.67 [77.81, 83.36] | 81.47 [78.59, 84.25] | 18.53 [15.75, 21.41] | 18.53 [15.75, 21.41] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 88.00 [85.60, 90.21] | 86.93 [84.38, 89.30] | 13.07 [10.70, 15.62] | 13.07 [10.70, 15.62] |
| Qwen3.5-9B | CausalDDx | 81.33 [78.61, 83.96] | 81.87 [79.09, 84.52] | 18.13 [15.48, 20.91] | 18.13 [15.48, 20.91] |
| MedGemma-4B | Zero-shot | 81.87 [78.62, 84.99] | 82.40 [79.10, 85.50] | 17.60 [14.50, 20.90] | 17.60 [14.50, 20.90] |
| MedGemma-4B | SFT-Only | 92.27 [90.01, 94.33] | 83.20 [80.03, 86.23] | 16.80 [13.77, 19.97] | 16.80 [13.77, 19.97] |
| MedGemma-4B | Outcome-GRPO | 88.53 [85.85, 91.03] | 68.40 [64.10, 72.49] | 31.60 [27.51, 35.90] | 31.60 [27.51, 35.90] |
| MedGemma-4B | Occlusion-GRPO | 93.60 [91.67, 95.38] | 78.93 [75.17, 82.44] | 21.07 [17.56, 24.83] | 21.07 [17.56, 24.83] |
| MedGemma-4B | CausalDDx-GRPO-only | 89.73 [87.20, 92.11] | 69.87 [65.65, 73.91] | 30.13 [26.09, 34.35] | 30.13 [26.09, 34.35] |
| MedGemma-4B | CausalDDx | 91.47 [89.25, 93.54] | 75.73 [71.85, 79.44] | 24.27 [20.56, 28.15] | 24.27 [20.56, 28.15] |
| HuatuoGPT-Vision-7B | External reference | 54.13 [50.21, 57.98] | 99.73 [99.33, 100.00] | 0.27 [0.00, 0.67] | 0.27 [0.00, 0.67] |
| Lingshu-7B | External reference | 89.87 [87.42, 92.16] | 92.80 [90.75, 94.66] | 7.20 [5.34, 9.25] | 7.20 [5.34, 9.25] |

| Backbone | Reference | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -4.00 [-5.38, -2.71] | -2.40 [-3.51, -1.39] | +2.40 [+1.39, +3.51] | +2.40 [+1.39, +3.51] |
| Qwen3.5-9B | Occlusion-GRPO | +0.67 [-0.14, +1.58] | +0.40 [-0.64, +1.45] | -0.40 [-1.45, +0.64] | -0.40 [-1.45, +0.64] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -6.67 [-8.46, -4.99] | -5.07 [-6.74, -3.55] | +5.07 [+3.55, +6.74] | +5.07 [+3.55, +6.74] |
| MedGemma-4B | Outcome-GRPO | +2.93 [+1.81, +4.18] | +7.33 [+5.46, +9.29] | -7.33 [-9.29, -5.46] | -7.33 [-9.29, -5.46] |
| MedGemma-4B | Occlusion-GRPO | -2.13 [-3.38, -0.96] | -3.20 [-4.57, -1.99] | +3.20 [+1.99, +4.57] | +3.20 [+1.99, +4.57] |
| MedGemma-4B | CausalDDx-GRPO-only | +1.73 [+0.79, +2.79] | +5.87 [+4.19, +7.61] | -5.87 [-7.61, -4.19] | -5.87 [-7.61, -4.19] |

| Model | Policy | Leading Pos. F1 | Leading Pos. Recall | Spec. loss | Leading invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 51.56 [45.43, 57.22] | 39.60 [33.71, 45.60] | -20.13 [-22.94, -17.37] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | SFT-Only | 56.49 [51.10, 61.67] | 49.60 [43.75, 55.65] | -2.00 [-3.45, -0.56] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Outcome-GRPO | 59.27 [54.47, 63.80] | 62.00 [56.22, 67.78] | 1.07 [-0.54, 2.78] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Occlusion-GRPO | 60.32 [55.64, 64.60] | 67.20 [61.51, 72.80] | -0.80 [-2.73, 1.18] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 58.82 [53.85, 63.45] | 58.00 [52.24, 63.87] | 1.07 [-0.41, 2.63] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx | 59.64 [54.74, 64.09] | 65.60 [59.91, 71.26] | -0.53 [-2.33, 1.33] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Zero-shot | 35.34 [30.32, 40.26] | 32.80 [27.27, 38.49] | -0.53 [-2.48, 1.36] | 0.00 [0.00, 0.00] |
| MedGemma-4B | SFT-Only | 34.73 [29.33, 40.00] | 31.60 [25.56, 37.69] | 9.07 [6.82, 11.40] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Outcome-GRPO | 41.63 [37.10, 45.99] | 51.20 [44.94, 57.61] | 20.13 [16.88, 23.52] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Occlusion-GRPO | 38.10 [32.99, 43.01] | 38.40 [32.20, 44.84] | 14.67 [11.77, 17.74] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-GRPO-only | 39.46 [34.88, 44.03] | 46.80 [40.51, 53.31] | 19.87 [16.58, 23.32] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx | 38.20 [33.33, 42.98] | 40.80 [34.60, 47.27] | 15.73 [12.76, 18.87] | 0.00 [0.00, 0.00] |
| HuatuoGPT-Vision-7B | External reference | 1.57 [0.00, 3.97] | 0.80 [0.00, 2.04] | -45.60 [-49.52, -41.79] | 0.00 [0.00, 0.00] |
| Lingshu-7B | External reference | 37.43 [31.36, 43.24] | 28.00 [22.55, 33.72] | -2.93 [-4.26, -1.69] | 0.00 [0.00, 0.00] |

| Backbone | Reference | Leading Pos. F1 | Leading Pos. Recall | Spec. loss | Leading invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.36 [-1.35, +2.22] | +3.60 [+1.54, +6.06] | -1.60 [-3.14, -0.13] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Occlusion-GRPO | -0.69 [-2.42, +0.92] | -1.60 [-3.98, +0.43] | +0.27 [-0.99, +1.56] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.81 [-1.80, +3.56] | +7.60 [+4.53, +10.90] | -1.60 [-3.56, +0.40] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Outcome-GRPO | -3.42 [-6.26, -0.78] | -10.40 [-14.18, -6.84] | -4.40 [-6.65, -2.18] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Occlusion-GRPO | +0.11 [-2.00, +2.36] | +2.40 [-0.38, +5.22] | +1.07 [-0.63, +2.77] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only | -1.26 [-3.59, +0.89] | -6.00 [-9.06, -3.24] | -4.13 [-6.12, -2.19] | +0.00 [+0.00, +0.00] |

| Model | Policy | New positive | Recall loss | Neutral Pos. F1 | Neutral invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0.00 [0.00, 0.00] | 36.00 [30.00, 42.11] | 60.48 [56.17, 64.43] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | SFT-Only | 1.20 [0.52, 2.04] | -1.20 [-4.96, 2.56] | 53.66 [48.21, 58.82] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Outcome-GRPO | 3.20 [2.03, 4.50] | -2.80 [-6.67, 0.84] | 58.27 [53.31, 63.00] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Occlusion-GRPO | 3.20 [1.99, 4.56] | 0.00 [-3.62, 3.56] | 59.68 [55.07, 63.96] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 2.67 [1.56, 3.94] | -3.60 [-7.42, 0.00] | 57.14 [51.87, 62.04] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx | 3.47 [2.17, 4.94] | 0.80 [-3.10, 4.72] | 59.71 [55.09, 64.00] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Zero-shot | 3.07 [1.85, 4.37] | 8.00 [3.89, 12.35] | 41.80 [36.81, 46.72] | 0.20 [0.00, 0.51] |
| MedGemma-4B | SFT-Only | 9.60 [7.38, 11.95] | -20.00 [-26.32, -13.69] | 17.21 [11.87, 22.74] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Outcome-GRPO | 20.27 [17.02, 23.64] | -32.00 [-38.52, -25.70] | 25.00 [19.41, 30.45] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Occlusion-GRPO | 14.93 [12.02, 17.99] | -28.40 [-34.75, -22.22] | 15.48 [10.30, 20.83] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-GRPO-only | 20.00 [16.71, 23.47] | -31.20 [-37.77, -24.77] | 21.31 [15.69, 26.86] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx | 16.00 [13.06, 19.08] | -25.20 [-31.73, -18.70] | 22.10 [16.48, 27.72] | 0.00 [0.00, 0.00] |
| HuatuoGPT-Vision-7B | External reference | 0.00 [0.00, 0.00] | 65.20 [59.19, 71.03] | 43.48 [39.22, 47.44] | 0.00 [0.00, 0.00] |
| Lingshu-7B | External reference | 0.27 [0.00, 0.68] | 6.80 [2.73, 11.01] | 42.13 [36.22, 47.78] | 0.00 [0.00, 0.00] |

| Backbone | Reference | New positive | Recall loss | Neutral Pos. F1 | Neutral invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.27 [-1.03, +1.56] | +3.60 [-0.00, +7.60] | +1.44 [-0.97, +3.99] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Occlusion-GRPO | +0.27 [-0.54, +1.10] | +0.80 [-2.07, +3.80] | +0.03 [-1.37, +1.41] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.80 [-0.80, +2.47] | +4.40 [-0.00, +9.13] | +2.57 [-0.61, +5.96] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Outcome-GRPO | -4.27 [-6.50, -2.08] | +6.80 [+2.47, +11.20] | -2.90 [-5.84, -0.36] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Occlusion-GRPO | +1.07 [-0.54, +2.76] | +3.20 [-0.43, +7.02] | +6.62 [+3.07, +10.50] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only | -4.00 [-5.96, -2.11] | +6.00 [+2.74, +9.43] | +0.78 [-1.13, +2.72] | +0.00 [+0.00, +0.00] |

| Model | Policy | Neutral Pos. Recall |
| --- | --- | ---: |
| Qwen3.5-9B | Zero-shot | 75.60 [70.36, 80.49] |
| Qwen3.5-9B | SFT-Only | 48.40 [42.51, 54.47] |
| Qwen3.5-9B | Outcome-GRPO | 59.20 [53.33, 65.09] |
| Qwen3.5-9B | Occlusion-GRPO | 67.20 [61.54, 72.73] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 54.40 [48.50, 60.23] |
| Qwen3.5-9B | CausalDDx | 66.40 [60.77, 71.97] |
| MedGemma-4B | Zero-shot | 40.80 [34.90, 46.99] |
| MedGemma-4B | SFT-Only | 11.60 [7.79, 15.79] |
| MedGemma-4B | Outcome-GRPO | 19.20 [14.40, 24.24] |
| MedGemma-4B | Occlusion-GRPO | 10.00 [6.45, 13.89] |
| MedGemma-4B | CausalDDx-GRPO-only | 15.60 [11.19, 20.33] |
| MedGemma-4B | CausalDDx | 15.60 [11.29, 20.18] |
| HuatuoGPT-Vision-7B | External reference | 66.00 [59.92, 71.93] |
| Lingshu-7B | External reference | 34.80 [28.94, 41.00] |

| Backbone | Reference | Neutral Pos. Recall |
| --- | --- | ---: |
| Qwen3.5-9B | Outcome-GRPO | +7.20 [+4.18, +10.55] |
| Qwen3.5-9B | Occlusion-GRPO | -0.80 [-2.75, +1.14] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +12.00 [+8.19, +16.22] |
| MedGemma-4B | Outcome-GRPO | -3.60 [-6.17, -1.54] |
| MedGemma-4B | Occlusion-GRPO | +5.60 [+2.95, +8.58] |
| MedGemma-4B | CausalDDx-GRPO-only | +0.00 [-1.61, +1.58] |

### RFMiD C1 · Official cohort · Structured

1,000 observations in 515 groups. ID order bfaf9beea5a42e49097076b483ef7c8ec701f2e83a22a2ebc1481dda9714e469. Group order f4d498b60045d574fa7dfdc96a6d52dd6eb4a04e9c5c2987428b27041428cfdc. Draws b45e839882a91cc4b661b9512a5c60b758d5a9bdeabd9e507c4b7b41d637bdc5.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | 0 |
| MedGemma-4B | Zero-shot | 8 | 1 | 1 | 0 |
| MedGemma-4B | SFT-Only | 0 | 0 | 0 | 0 |
| MedGemma-4B | Outcome-GRPO | 0 | 0 | 0 | 0 |
| MedGemma-4B | Occlusion-GRPO | 60 | 60 | 60 | 69 |
| MedGemma-4B | CausalDDx-GRPO-only | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx | 0 | 0 | 0 | 0 |
| HuatuoGPT-Vision-7B | External reference | 0 | 0 | 0 | 0 |
| Lingshu-7B | External reference | 7 | 0 | 0 | 950 |

| Model | Policy | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 65.33 [61.83, 68.70] | 90.40 [88.16, 92.43] | 9.60 [7.57, 11.84] | 9.60 [7.57, 11.84] |
| Qwen3.5-9B | SFT-Only | 91.47 [89.40, 93.40] | 87.20 [84.68, 89.57] | 12.80 [10.43, 15.32] | 12.80 [10.43, 15.32] |
| Qwen3.5-9B | Outcome-GRPO | 86.80 [84.35, 89.14] | 83.33 [80.66, 85.94] | 16.67 [14.06, 19.34] | 16.67 [14.06, 19.34] |
| Qwen3.5-9B | Occlusion-GRPO | 82.67 [80.08, 85.17] | 76.80 [73.65, 79.76] | 23.20 [20.24, 26.35] | 23.20 [20.24, 26.35] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 89.07 [86.74, 91.23] | 85.87 [83.19, 88.32] | 14.13 [11.68, 16.81] | 14.13 [11.68, 16.81] |
| Qwen3.5-9B | CausalDDx | 84.67 [82.06, 87.17] | 80.53 [77.61, 83.27] | 19.47 [16.73, 22.39] | 19.47 [16.73, 22.39] |
| MedGemma-4B | Zero-shot | 80.67 [77.36, 83.81] | 85.20 [82.40, 87.85] | 14.80 [12.15, 17.60] | 14.27 [11.68, 17.01] |
| MedGemma-4B | SFT-Only | 96.00 [94.37, 97.42] | 90.53 [88.08, 92.80] | 9.47 [7.20, 11.92] | 9.47 [7.20, 11.92] |
| MedGemma-4B | Outcome-GRPO | 93.87 [92.02, 95.56] | 85.33 [82.35, 88.11] | 14.67 [11.89, 17.65] | 14.67 [11.89, 17.65] |
| MedGemma-4B | Occlusion-GRPO | 91.60 [89.40, 93.56] | 77.47 [74.01, 80.75] | 22.53 [19.25, 25.99] | 16.27 [13.37, 19.30] |
| MedGemma-4B | CausalDDx-GRPO-only | 94.27 [92.44, 95.90] | 84.13 [81.01, 87.10] | 15.87 [12.90, 18.99] | 15.87 [12.90, 18.99] |
| MedGemma-4B | CausalDDx | 93.73 [91.85, 95.49] | 83.73 [80.66, 86.68] | 16.27 [13.32, 19.34] | 16.27 [13.32, 19.34] |
| HuatuoGPT-Vision-7B | External reference | 18.40 [15.44, 21.57] | 24.80 [21.46, 28.23] | 75.20 [71.77, 78.54] | 75.20 [71.77, 78.54] |
| Lingshu-7B | External reference | 80.93 [77.66, 83.99] | 91.33 [89.19, 93.30] | 8.67 [6.70, 10.81] | 8.13 [6.21, 10.19] |

| Backbone | Reference | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -2.13 [-3.20, -1.18] | -2.80 [-4.19, -1.55] | +2.80 [+1.55, +4.19] | +2.80 [+1.55, +4.19] |
| Qwen3.5-9B | Occlusion-GRPO | +2.00 [+0.93, +3.14] | +3.73 [+1.91, +5.62] | -3.73 [-5.62, -1.91] | -3.73 [-5.62, -1.91] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -4.40 [-5.94, -3.01] | -5.33 [-7.12, -3.58] | +5.33 [+3.58, +7.12] | +5.33 [+3.58, +7.12] |
| MedGemma-4B | Outcome-GRPO | -0.13 [-1.09, +0.81] | -1.60 [-2.84, -0.41] | +1.60 [+0.41, +2.84] | +1.60 [+0.41, +2.84] |
| MedGemma-4B | Occlusion-GRPO | +2.13 [+0.67, +3.59] | +6.27 [+4.01, +8.62] | -6.27 [-8.62, -4.01] | +0.00 [-2.31, +2.33] |
| MedGemma-4B | CausalDDx-GRPO-only | -0.53 [-1.42, +0.26] | -0.40 [-1.59, +0.77] | +0.40 [-0.77, +1.59] | +0.40 [-0.77, +1.59] |

| Model | Policy | Leading Pos. F1 | Leading Pos. Recall | Spec. loss | Leading invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 56.89 [51.40, 62.04] | 51.20 [45.06, 57.32] | -25.07 [-28.18, -22.01] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | SFT-Only | 56.73 [51.49, 61.66] | 54.80 [48.73, 60.92] | 4.27 [2.19, 6.43] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Outcome-GRPO | 59.55 [54.75, 63.97] | 63.60 [57.89, 69.39] | 3.47 [1.74, 5.24] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Occlusion-GRPO | 58.90 [54.14, 63.14] | 70.80 [65.31, 76.26] | 5.87 [3.50, 8.30] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 61.21 [56.35, 65.68] | 62.80 [57.09, 68.60] | 3.20 [1.36, 5.08] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx | 60.07 [55.33, 64.42] | 68.00 [62.35, 73.64] | 4.13 [2.01, 6.32] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Zero-shot | 35.91 [30.73, 40.87] | 31.60 [26.16, 37.26] | -4.53 [-6.70, -2.49] | 0.80 [0.30, 1.39] |
| MedGemma-4B | SFT-Only | 34.11 [28.18, 39.78] | 26.40 [21.14, 31.84] | 5.47 [3.73, 7.35] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Outcome-GRPO | 37.47 [32.14, 42.73] | 33.20 [27.67, 39.06] | 8.53 [6.33, 10.84] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Occlusion-GRPO | 31.39 [26.29, 36.40] | 31.20 [25.43, 37.34] | 14.13 [11.34, 16.98] | 6.00 [4.51, 7.61] |
| MedGemma-4B | CausalDDx-GRPO-only | 35.27 [30.05, 40.39] | 31.60 [26.15, 37.26] | 10.13 [7.78, 12.61] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx | 37.20 [32.02, 42.22] | 34.00 [28.36, 39.83] | 10.00 [7.79, 12.31] | 0.00 [0.00, 0.00] |
| HuatuoGPT-Vision-7B | External reference | 41.94 [38.37, 45.47] | 86.40 [81.75, 90.78] | -6.40 [-9.00, -3.68] | 0.00 [0.00, 0.00] |
| Lingshu-7B | External reference | 33.77 [27.87, 39.58] | 25.60 [20.39, 31.20] | -10.40 [-12.88, -8.02] | 0.70 [0.21, 1.27] |

| Backbone | Reference | Leading Pos. F1 | Leading Pos. Recall | Spec. loss | Leading invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.52 [-1.68, +2.80] | +4.40 [+1.58, +7.53] | +0.67 [-0.96, +2.34] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Occlusion-GRPO | +1.17 [-1.21, +3.49] | -2.80 [-5.93, +0.00] | -1.73 [-3.84, +0.28] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -1.14 [-3.97, +1.73] | +5.20 [+1.84, +8.75] | +0.93 [-1.18, +3.03] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Outcome-GRPO | -0.27 [-2.38, +1.87] | +0.80 [-1.36, +3.05] | +1.47 [+0.00, +2.96] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Occlusion-GRPO | +5.81 [+1.87, +9.92] | +2.80 [-1.56, +7.20] | -4.13 [-6.69, -1.66] | -6.00 [-7.61, -4.51] |
| MedGemma-4B | CausalDDx-GRPO-only | +1.93 [+0.31, +3.87] | +2.40 [+0.77, +4.51] | -0.13 [-1.56, +1.32] | +0.00 [+0.00, +0.00] |

| Model | Policy | New positive | Recall loss | Neutral Pos. F1 | Neutral invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0.00 [0.00, 0.00] | 25.60 [19.92, 31.36] | 54.70 [50.37, 58.73] | 5.60 [4.22, 7.05] |
| Qwen3.5-9B | SFT-Only | 6.80 [5.03, 8.68] | -8.40 [-12.92, -4.25] | 53.95 [48.35, 59.24] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Outcome-GRPO | 4.93 [3.51, 6.49] | -6.40 [-10.61, -2.37] | 58.13 [53.03, 62.87] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Occlusion-GRPO | 8.80 [6.77, 10.92] | -5.20 [-9.52, -0.81] | 60.29 [55.74, 64.54] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 5.07 [3.57, 6.68] | -9.60 [-14.29, -5.13] | 57.20 [51.90, 62.01] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx | 6.80 [5.08, 8.63] | -5.60 [-9.70, -1.59] | 59.88 [55.17, 64.30] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Zero-shot | 1.87 [0.95, 2.87] | 8.80 [4.89, 12.94] | 40.73 [35.76, 45.63] | 1.00 [0.41, 1.64] |
| MedGemma-4B | SFT-Only | 5.87 [4.18, 7.71] | -16.00 [-21.90, -10.30] | 16.99 [11.41, 22.74] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Outcome-GRPO | 9.07 [6.95, 11.34] | -20.80 [-26.34, -15.45] | 18.96 [13.38, 24.56] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Occlusion-GRPO | 11.47 [9.09, 13.96] | -20.00 [-26.17, -13.90] | 16.42 [11.25, 21.71] | 3.00 [2.01, 4.08] |
| MedGemma-4B | CausalDDx-GRPO-only | 10.40 [8.06, 12.89] | -20.00 [-25.46, -14.59] | 18.01 [12.58, 23.57] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx | 10.53 [8.34, 12.87] | -19.60 [-25.47, -14.03] | 21.62 [15.93, 27.36] | 0.00 [0.00, 0.00] |
| HuatuoGPT-Vision-7B | External reference | 4.67 [3.18, 6.28] | 8.80 [4.76, 13.18] | 43.27 [39.74, 46.70] | 0.10 [0.00, 0.31] |
| Lingshu-7B | External reference | 0.13 [0.00, 0.41] | 20.40 [15.46, 25.41] | 45.28 [39.92, 50.19] | 0.20 [0.00, 0.51] |

| Backbone | Reference | New positive | Recall loss | Neutral Pos. F1 | Neutral invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +1.87 [+0.53, +3.32] | +0.80 [-3.03, +4.68] | +1.75 [-0.42, +4.17] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Occlusion-GRPO | -2.00 [-3.87, -0.14] | -0.40 [-3.85, +3.05] | -0.41 [-2.54, +1.56] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +1.73 [+0.00, +3.42] | +4.00 [-0.41, +8.80] | +2.68 [-0.26, +5.79] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Outcome-GRPO | +1.47 [+0.12, +2.91] | +1.20 [-1.61, +4.05] | +2.66 [+0.49, +5.25] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Occlusion-GRPO | -0.93 [-3.13, +1.26] | +0.40 [-4.98, +5.58] | +5.20 [+1.23, +9.09] | -3.00 [-4.08, -2.01] |
| MedGemma-4B | CausalDDx-GRPO-only | +0.13 [-1.11, +1.46] | +0.40 [-2.47, +3.28] | +3.61 [+1.05, +6.57] | +0.00 [+0.00, +0.00] |

| Model | Policy | Neutral Pos. Recall |
| --- | --- | ---: |
| Qwen3.5-9B | Zero-shot | 76.80 [71.60, 81.75] |
| Qwen3.5-9B | SFT-Only | 46.40 [40.43, 52.59] |
| Qwen3.5-9B | Outcome-GRPO | 57.20 [51.33, 63.01] |
| Qwen3.5-9B | Occlusion-GRPO | 65.60 [60.08, 71.21] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 53.20 [47.30, 59.06] |
| Qwen3.5-9B | CausalDDx | 62.40 [56.70, 68.12] |
| MedGemma-4B | Zero-shot | 40.40 [34.52, 46.59] |
| MedGemma-4B | SFT-Only | 10.40 [6.77, 14.34] |
| MedGemma-4B | Outcome-GRPO | 12.40 [8.47, 16.60] |
| MedGemma-4B | Occlusion-GRPO | 11.20 [7.45, 15.30] |
| MedGemma-4B | CausalDDx-GRPO-only | 11.60 [7.86, 15.68] |
| MedGemma-4B | CausalDDx | 14.40 [10.28, 18.80] |
| HuatuoGPT-Vision-7B | External reference | 95.20 [92.42, 97.66] |
| Lingshu-7B | External reference | 46.00 [39.76, 52.23] |

| Backbone | Reference | Neutral Pos. Recall |
| --- | --- | ---: |
| Qwen3.5-9B | Outcome-GRPO | +5.20 [+2.38, +8.40] |
| Qwen3.5-9B | Occlusion-GRPO | -3.20 [-6.09, -0.74] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +9.20 [+5.65, +13.16] |
| MedGemma-4B | Outcome-GRPO | +2.00 [+0.41, +3.89] |
| MedGemma-4B | Occlusion-GRPO | +3.20 [+0.39, +6.05] |
| MedGemma-4B | CausalDDx-GRPO-only | +2.80 [+0.85, +4.91] |

### RFMiD C1 · Screened cohort · Raw

993 observations in 511 groups. ID order d1fc31e4e977e22bab31da55b3aaf4def3741dfbf52d67a0f93691590036812c. Group order 92959058ed5cfd03801f5d836473a2109834fb960f60db46f81ee7cbae6e7f88. Draws f8820e34fe343e0f71bf8ee95888abe66043864a0568dd226a7067384bdf1976.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0 | 1 | 0 | — |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | — |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | — |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | — |
| MedGemma-4B | Zero-shot | 0 | 0 | 0 | — |
| MedGemma-4B | SFT-Only | 0 | 0 | 0 | — |
| MedGemma-4B | Outcome-GRPO | 0 | 0 | 0 | — |
| MedGemma-4B | Occlusion-GRPO | 0 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only | 0 | 0 | 0 | — |
| MedGemma-4B | CausalDDx | 0 | 0 | 0 | — |
| HuatuoGPT-Vision-7B | External reference | 0 | 0 | 0 | — |
| Lingshu-7B | External reference | 0 | 0 | 0 | — |

| Model | Policy | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 75.40 [72.30, 78.40] | 95.30 [93.67, 96.77] | 4.70 [3.23, 6.33] | 4.70 [3.23, 6.33] |
| Qwen3.5-9B | SFT-Only | 89.25 [86.99, 91.42] | 91.40 [89.35, 93.36] | 8.60 [6.64, 10.65] | 8.60 [6.64, 10.65] |
| Qwen3.5-9B | Outcome-GRPO | 85.48 [82.89, 87.97] | 84.41 [81.73, 86.97] | 15.59 [13.03, 18.27] | 15.59 [13.03, 18.27] |
| Qwen3.5-9B | Occlusion-GRPO | 80.78 [77.98, 83.55] | 81.59 [78.69, 84.38] | 18.41 [15.62, 21.31] | 18.41 [15.62, 21.31] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 88.04 [85.64, 90.31] | 87.10 [84.55, 89.52] | 12.90 [10.48, 15.45] | 12.90 [10.48, 15.45] |
| Qwen3.5-9B | CausalDDx | 81.45 [78.76, 84.10] | 81.99 [79.20, 84.73] | 18.01 [15.27, 20.80] | 18.01 [15.27, 20.80] |
| MedGemma-4B | Zero-shot | 81.85 [78.54, 85.04] | 82.39 [79.14, 85.58] | 17.61 [14.42, 20.86] | 17.61 [14.42, 20.86] |
| MedGemma-4B | SFT-Only | 92.20 [89.96, 94.24] | 83.06 [79.83, 86.14] | 16.94 [13.86, 20.17] | 16.94 [13.86, 20.17] |
| MedGemma-4B | Outcome-GRPO | 88.44 [85.69, 90.97] | 68.28 [63.97, 72.42] | 31.72 [27.58, 36.03] | 31.72 [27.58, 36.03] |
| MedGemma-4B | Occlusion-GRPO | 93.55 [91.54, 95.35] | 78.76 [75.07, 82.31] | 21.24 [17.69, 24.93] | 21.24 [17.69, 24.93] |
| MedGemma-4B | CausalDDx-GRPO-only | 89.65 [87.07, 92.01] | 69.76 [65.54, 73.92] | 30.24 [26.08, 34.46] | 30.24 [26.08, 34.46] |
| MedGemma-4B | CausalDDx | 91.40 [89.13, 93.42] | 75.54 [71.70, 79.25] | 24.46 [20.75, 28.30] | 24.46 [20.75, 28.30] |
| HuatuoGPT-Vision-7B | External reference | 54.17 [50.26, 58.01] | 99.73 [99.32, 100.00] | 0.27 [0.00, 0.68] | 0.27 [0.00, 0.68] |
| Lingshu-7B | External reference | 89.78 [87.31, 92.09] | 92.74 [90.68, 94.66] | 7.26 [5.34, 9.32] | 7.26 [5.34, 9.32] |

| Backbone | Reference | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -4.03 [-5.42, -2.71] | -2.42 [-3.56, -1.38] | +2.42 [+1.38, +3.56] | +2.42 [+1.38, +3.56] |
| Qwen3.5-9B | Occlusion-GRPO | +0.67 [-0.14, +1.59] | +0.40 [-0.64, +1.43] | -0.40 [-1.43, +0.64] | -0.40 [-1.43, +0.64] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -6.59 [-8.36, -4.87] | -5.11 [-6.79, -3.52] | +5.11 [+3.52, +6.79] | +5.11 [+3.52, +6.79] |
| MedGemma-4B | Outcome-GRPO | +2.96 [+1.83, +4.22] | +7.26 [+5.41, +9.28] | -7.26 [-9.28, -5.41] | -7.26 [-9.28, -5.41] |
| MedGemma-4B | Occlusion-GRPO | -2.15 [-3.40, -0.97] | -3.23 [-4.60, -1.99] | +3.23 [+1.99, +4.60] | +3.23 [+1.99, +4.60] |
| MedGemma-4B | CausalDDx-GRPO-only | +1.75 [+0.80, +2.85] | +5.78 [+4.10, +7.56] | -5.78 [-7.56, -4.10] | -5.78 [-7.56, -4.10] |

| Model | Policy | Leading Pos. F1 | Leading Pos. Recall | Spec. loss | Leading invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 51.70 [45.66, 57.42] | 39.76 [33.92, 45.75] | -19.89 [-22.77, -17.09] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | SFT-Only | 56.75 [51.42, 61.97] | 49.80 [43.93, 55.81] | -2.15 [-3.60, -0.78] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Outcome-GRPO | 59.62 [54.73, 64.23] | 62.25 [56.45, 68.11] | 1.08 [-0.54, 2.74] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Occlusion-GRPO | 60.65 [55.98, 65.03] | 67.47 [61.76, 73.03] | -0.81 [-2.74, 1.13] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 59.18 [54.19, 63.84] | 58.23 [52.33, 64.07] | 0.94 [-0.55, 2.53] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx | 59.96 [55.07, 64.46] | 65.86 [60.08, 71.54] | -0.54 [-2.37, 1.34] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Zero-shot | 35.50 [30.45, 40.51] | 32.93 [27.34, 38.70] | -0.54 [-2.56, 1.45] | 0.00 [0.00, 0.00] |
| MedGemma-4B | SFT-Only | 34.80 [29.42, 40.00] | 31.73 [25.76, 38.04] | 9.14 [6.85, 11.46] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Outcome-GRPO | 41.76 [37.21, 46.13] | 51.41 [44.98, 57.85] | 20.16 [16.88, 23.67] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Occlusion-GRPO | 38.17 [33.14, 43.07] | 38.55 [32.35, 44.94] | 14.78 [11.81, 17.91] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-GRPO-only | 39.59 [34.83, 44.23] | 46.99 [40.59, 53.56] | 19.89 [16.53, 23.37] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx | 38.27 [33.40, 43.03] | 40.96 [34.71, 47.50] | 15.86 [12.89, 18.99] | 0.00 [0.00, 0.00] |
| HuatuoGPT-Vision-7B | External reference | 1.58 [0.00, 4.00] | 0.80 [0.00, 2.06] | -45.56 [-49.45, -41.78] | 0.00 [0.00, 0.00] |
| Lingshu-7B | External reference | 37.53 [31.58, 43.52] | 28.11 [22.83, 33.92] | -2.96 [-4.30, -1.70] | 0.00 [0.00, 0.00] |

| Backbone | Reference | Leading Pos. F1 | Leading Pos. Recall | Spec. loss | Leading invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.35 [-1.38, +2.26] | +3.61 [+1.53, +6.13] | -1.61 [-3.20, -0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Occlusion-GRPO | -0.69 [-2.32, +0.92] | -1.61 [-3.89, +0.42] | +0.27 [-0.97, +1.57] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.78 [-1.83, +3.57] | +7.63 [+4.53, +11.07] | -1.48 [-3.48, +0.55] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Outcome-GRPO | -3.49 [-6.41, -0.85] | -10.44 [-14.34, -6.88] | -4.30 [-6.64, -2.05] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Occlusion-GRPO | +0.10 [-2.03, +2.33] | +2.41 [-0.36, +5.18] | +1.08 [-0.65, +2.81] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only | -1.32 [-3.73, +0.83] | -6.02 [-9.13, -3.28] | -4.03 [-6.06, -2.05] | +0.00 [+0.00, +0.00] |

| Model | Policy | New positive | Recall loss | Neutral Pos. F1 | Neutral invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0.00 [0.00, 0.00] | 36.14 [30.08, 42.16] | 60.87 [56.59, 64.82] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | SFT-Only | 1.08 [0.40, 1.87] | -1.20 [-4.96, 2.71] | 53.78 [48.19, 58.95] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Outcome-GRPO | 3.23 [2.06, 4.49] | -2.81 [-6.59, 0.86] | 58.61 [53.64, 63.32] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Occlusion-GRPO | 3.23 [2.01, 4.56] | 0.00 [-3.49, 3.57] | 60.00 [55.51, 64.29] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 2.55 [1.46, 3.83] | -3.61 [-7.42, 0.00] | 57.38 [52.17, 62.37] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx | 3.49 [2.17, 4.95] | 0.80 [-3.03, 4.76] | 60.04 [55.47, 64.40] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Zero-shot | 3.09 [1.88, 4.44] | 8.03 [3.78, 12.30] | 41.98 [36.91, 46.91] | 0.20 [0.00, 0.51] |
| MedGemma-4B | SFT-Only | 9.68 [7.42, 11.99] | -20.08 [-26.48, -13.77] | 17.26 [12.12, 22.63] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Outcome-GRPO | 20.30 [17.05, 23.81] | -32.13 [-38.91, -25.72] | 25.07 [19.44, 30.39] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Occlusion-GRPO | 15.05 [12.11, 18.15] | -28.51 [-34.92, -22.05] | 15.53 [10.31, 20.82] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-GRPO-only | 20.03 [16.69, 23.47] | -31.33 [-38.02, -24.80] | 21.37 [15.93, 26.83] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx | 16.13 [13.21, 19.24] | -25.30 [-32.11, -18.75] | 22.16 [16.57, 27.61] | 0.00 [0.00, 0.00] |
| HuatuoGPT-Vision-7B | External reference | 0.00 [0.00, 0.00] | 65.46 [59.47, 71.31] | 43.71 [39.52, 47.71] | 0.00 [0.00, 0.00] |
| Lingshu-7B | External reference | 0.27 [0.00, 0.69] | 6.83 [2.77, 10.98] | 42.23 [36.50, 47.93] | 0.00 [0.00, 0.00] |

| Backbone | Reference | New positive | Recall loss | Neutral Pos. F1 | Neutral invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.27 [-1.05, +1.59] | +3.61 [-0.38, +7.56] | +1.42 [-0.97, +3.99] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Occlusion-GRPO | +0.27 [-0.55, +1.09] | +0.80 [-2.11, +3.80] | +0.04 [-1.42, +1.42] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.94 [-0.67, +2.61] | +4.42 [-0.01, +9.13] | +2.65 [-0.55, +6.02] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Outcome-GRPO | -4.17 [-6.46, -1.98] | +6.83 [+2.45, +11.28] | -2.91 [-5.78, -0.35] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Occlusion-GRPO | +1.08 [-0.55, +2.76] | +3.21 [-0.44, +6.96] | +6.63 [+3.01, +10.42] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only | -3.90 [-5.87, -2.00] | +6.02 [+2.83, +9.49] | +0.79 [-1.13, +2.69] | +0.00 [+0.00, +0.00] |

| Model | Policy | Neutral Pos. Recall |
| --- | --- | ---: |
| Qwen3.5-9B | Zero-shot | 75.90 [70.66, 80.89] |
| Qwen3.5-9B | SFT-Only | 48.59 [42.39, 54.76] |
| Qwen3.5-9B | Outcome-GRPO | 59.44 [53.49, 65.22] |
| Qwen3.5-9B | Occlusion-GRPO | 67.47 [61.89, 73.03] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 54.62 [48.62, 60.58] |
| Qwen3.5-9B | CausalDDx | 66.67 [61.04, 72.29] |
| MedGemma-4B | Zero-shot | 40.96 [35.00, 47.08] |
| MedGemma-4B | SFT-Only | 11.65 [7.92, 15.81] |
| MedGemma-4B | Outcome-GRPO | 19.28 [14.46, 24.24] |
| MedGemma-4B | Occlusion-GRPO | 10.04 [6.49, 13.93] |
| MedGemma-4B | CausalDDx-GRPO-only | 15.66 [11.28, 20.34] |
| MedGemma-4B | CausalDDx | 15.66 [11.34, 20.23] |
| HuatuoGPT-Vision-7B | External reference | 66.27 [60.25, 72.15] |
| Lingshu-7B | External reference | 34.94 [29.10, 41.02] |

| Backbone | Reference | Neutral Pos. Recall |
| --- | --- | ---: |
| Qwen3.5-9B | Outcome-GRPO | +7.23 [+4.15, +10.57] |
| Qwen3.5-9B | Occlusion-GRPO | -0.80 [-2.85, +1.14] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +12.05 [+8.09, +16.19] |
| MedGemma-4B | Outcome-GRPO | -3.61 [-6.10, -1.52] |
| MedGemma-4B | Occlusion-GRPO | +5.62 [+2.93, +8.53] |
| MedGemma-4B | CausalDDx-GRPO-only | +0.00 [-1.59, +1.57] |

### RFMiD C1 · Screened cohort · Structured

993 observations in 511 groups. ID order d1fc31e4e977e22bab31da55b3aaf4def3741dfbf52d67a0f93691590036812c. Group order 92959058ed5cfd03801f5d836473a2109834fb960f60db46f81ee7cbae6e7f88. Draws f8820e34fe343e0f71bf8ee95888abe66043864a0568dd226a7067384bdf1976.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | 0 |
| MedGemma-4B | Zero-shot | 8 | 1 | 1 | 0 |
| MedGemma-4B | SFT-Only | 0 | 0 | 0 | 0 |
| MedGemma-4B | Outcome-GRPO | 0 | 0 | 0 | 0 |
| MedGemma-4B | Occlusion-GRPO | 60 | 60 | 60 | 69 |
| MedGemma-4B | CausalDDx-GRPO-only | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx | 0 | 0 | 0 | 0 |
| HuatuoGPT-Vision-7B | External reference | 0 | 0 | 0 | 0 |
| Lingshu-7B | External reference | 7 | 0 | 0 | 943 |

| Model | Policy | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 65.32 [61.73, 68.88] | 90.32 [88.15, 92.43] | 9.68 [7.57, 11.85] | 9.68 [7.57, 11.85] |
| Qwen3.5-9B | SFT-Only | 91.40 [89.34, 93.36] | 87.37 [84.82, 89.78] | 12.63 [10.22, 15.18] | 12.63 [10.22, 15.18] |
| Qwen3.5-9B | Outcome-GRPO | 86.96 [84.50, 89.30] | 83.47 [80.71, 86.07] | 16.53 [13.93, 19.29] | 16.53 [13.93, 19.29] |
| Qwen3.5-9B | Occlusion-GRPO | 82.80 [80.18, 85.39] | 76.88 [73.71, 79.95] | 23.12 [20.05, 26.29] | 23.12 [20.05, 26.29] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 89.11 [86.85, 91.30] | 86.02 [83.43, 88.53] | 13.98 [11.47, 16.57] | 13.98 [11.47, 16.57] |
| Qwen3.5-9B | CausalDDx | 84.81 [82.17, 87.35] | 80.65 [77.73, 83.42] | 19.35 [16.58, 22.27] | 19.35 [16.58, 22.27] |
| MedGemma-4B | Zero-shot | 80.65 [77.36, 83.87] | 85.22 [82.44, 87.94] | 14.78 [12.06, 17.56] | 14.25 [11.60, 16.94] |
| MedGemma-4B | SFT-Only | 95.97 [94.35, 97.41] | 90.46 [87.95, 92.72] | 9.54 [7.28, 12.05] | 9.54 [7.28, 12.05] |
| MedGemma-4B | Outcome-GRPO | 93.82 [91.92, 95.52] | 85.35 [82.30, 88.20] | 14.65 [11.80, 17.70] | 14.65 [11.80, 17.70] |
| MedGemma-4B | Occlusion-GRPO | 91.53 [89.28, 93.51] | 77.28 [73.75, 80.61] | 22.72 [19.39, 26.25] | 16.40 [13.46, 19.48] |
| MedGemma-4B | CausalDDx-GRPO-only | 94.22 [92.33, 95.87] | 84.14 [80.98, 87.17] | 15.86 [12.83, 19.02] | 15.86 [12.83, 19.02] |
| MedGemma-4B | CausalDDx | 93.68 [91.73, 95.42] | 83.74 [80.66, 86.65] | 16.26 [13.35, 19.34] | 16.26 [13.35, 19.34] |
| HuatuoGPT-Vision-7B | External reference | 18.55 [15.53, 21.64] | 24.87 [21.54, 28.21] | 75.13 [71.79, 78.46] | 75.13 [71.79, 78.46] |
| Lingshu-7B | External reference | 80.78 [77.51, 83.90] | 91.26 [89.14, 93.31] | 8.74 [6.69, 10.86] | 8.20 [6.21, 10.24] |

| Backbone | Reference | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -2.15 [-3.25, -1.20] | -2.82 [-4.23, -1.57] | +2.82 [+1.57, +4.23] | +2.82 [+1.57, +4.23] |
| Qwen3.5-9B | Occlusion-GRPO | +2.02 [+0.94, +3.16] | +3.76 [+1.92, +5.65] | -3.76 [-5.65, -1.92] | -3.76 [-5.65, -1.92] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -4.30 [-5.84, -2.87] | -5.38 [-7.17, -3.58] | +5.38 [+3.58, +7.17] | +5.38 [+3.58, +7.17] |
| MedGemma-4B | Outcome-GRPO | -0.13 [-1.09, +0.82] | -1.61 [-2.90, -0.40] | +1.61 [+0.40, +2.90] | +1.61 [+0.40, +2.90] |
| MedGemma-4B | Occlusion-GRPO | +2.15 [+0.67, +3.66] | +6.45 [+4.14, +8.84] | -6.45 [-8.84, -4.14] | -0.13 [-2.47, +2.25] |
| MedGemma-4B | CausalDDx-GRPO-only | -0.54 [-1.45, +0.26] | -0.40 [-1.58, +0.76] | +0.40 [-0.76, +1.58] | +0.40 [-0.76, +1.58] |

| Model | Policy | Leading Pos. F1 | Leading Pos. Recall | Spec. loss | Leading invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 57.02 [51.71, 62.13] | 51.41 [45.45, 57.51] | -25.00 [-28.17, -21.86] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | SFT-Only | 57.08 [51.75, 62.07] | 55.02 [48.83, 61.11] | 4.03 [1.97, 6.22] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Outcome-GRPO | 59.89 [55.14, 64.35] | 63.86 [57.93, 69.55] | 3.49 [1.79, 5.22] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Occlusion-GRPO | 59.20 [54.57, 63.51] | 71.08 [65.53, 76.52] | 5.91 [3.54, 8.31] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 61.57 [56.76, 66.08] | 63.05 [57.20, 68.82] | 3.09 [1.32, 4.99] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx | 60.39 [55.73, 64.76] | 68.27 [62.55, 73.90] | 4.17 [2.01, 6.36] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Zero-shot | 36.07 [30.85, 41.08] | 31.73 [26.20, 37.45] | -4.57 [-6.78, -2.49] | 0.81 [0.30, 1.41] |
| MedGemma-4B | SFT-Only | 34.20 [28.33, 39.80] | 26.51 [21.26, 31.97] | 5.51 [3.80, 7.44] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Outcome-GRPO | 37.64 [32.16, 42.95] | 33.33 [27.69, 39.29] | 8.47 [6.22, 10.86] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Occlusion-GRPO | 31.45 [26.42, 36.48] | 31.33 [25.71, 37.31] | 14.25 [11.42, 17.18] | 6.04 [4.54, 7.68] |
| MedGemma-4B | CausalDDx-GRPO-only | 35.43 [30.11, 40.60] | 31.73 [26.27, 37.50] | 10.08 [7.69, 12.59] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx | 37.36 [32.02, 42.46] | 34.14 [28.40, 40.15] | 9.95 [7.73, 12.28] | 0.00 [0.00, 0.00] |
| HuatuoGPT-Vision-7B | External reference | 42.19 [38.67, 45.61] | 86.75 [82.14, 91.21] | -6.32 [-8.99, -3.65] | 0.00 [0.00, 0.00] |
| Lingshu-7B | External reference | 33.86 [27.98, 39.60] | 25.70 [20.47, 31.18] | -10.48 [-12.91, -8.06] | 0.70 [0.21, 1.25] |

| Backbone | Reference | Leading Pos. F1 | Leading Pos. Recall | Spec. loss | Leading invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.50 [-1.73, +2.76] | +4.42 [+1.59, +7.52] | +0.67 [-1.00, +2.39] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Occlusion-GRPO | +1.19 [-1.20, +3.53] | -2.81 [-6.05, +0.00] | -1.75 [-3.79, +0.38] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -1.18 [-4.00, +1.77] | +5.22 [+1.81, +8.81] | +1.08 [-1.06, +3.18] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Outcome-GRPO | -0.28 [-2.38, +1.86] | +0.80 [-1.45, +3.16] | +1.48 [+0.00, +3.03] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Occlusion-GRPO | +5.91 [+1.98, +9.97] | +2.81 [-1.55, +7.18] | -4.30 [-6.81, -1.78] | -6.04 [-7.68, -4.54] |
| MedGemma-4B | CausalDDx-GRPO-only | +1.94 [+0.31, +3.90] | +2.41 [+0.78, +4.55] | -0.13 [-1.57, +1.30] | +0.00 [+0.00, +0.00] |

| Model | Policy | New positive | Recall loss | Neutral Pos. F1 | Neutral invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0.00 [0.00, 0.00] | 25.70 [20.08, 31.42] | 54.94 [50.72, 59.03] | 5.64 [4.27, 7.08] |
| Qwen3.5-9B | SFT-Only | 6.59 [4.86, 8.49] | -8.43 [-12.92, -4.10] | 54.08 [48.33, 59.48] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Outcome-GRPO | 4.97 [3.53, 6.50] | -6.43 [-10.57, -2.43] | 58.49 [53.44, 63.29] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Occlusion-GRPO | 8.87 [6.85, 10.96] | -5.22 [-9.56, -0.83] | 60.63 [56.13, 64.88] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 4.97 [3.54, 6.60] | -9.64 [-14.29, -5.28] | 57.45 [52.14, 62.37] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx | 6.85 [5.14, 8.67] | -5.62 [-9.75, -1.61] | 60.23 [55.56, 64.69] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Zero-shot | 1.88 [0.95, 2.94] | 8.84 [4.78, 13.03] | 40.89 [35.86, 45.65] | 1.01 [0.41, 1.67] |
| MedGemma-4B | SFT-Only | 5.91 [4.22, 7.80] | -16.06 [-21.95, -10.25] | 17.05 [11.45, 22.88] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Outcome-GRPO | 9.01 [6.84, 11.35] | -20.88 [-26.58, -15.44] | 19.02 [13.42, 24.68] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Occlusion-GRPO | 11.56 [9.20, 14.01] | -20.08 [-26.37, -14.05] | 16.47 [11.43, 21.75] | 3.02 [2.05, 4.11] |
| MedGemma-4B | CausalDDx-GRPO-only | 10.35 [8.01, 12.84] | -20.08 [-25.81, -14.68] | 18.07 [12.59, 23.68] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx | 10.48 [8.28, 12.79] | -19.68 [-25.62, -13.91] | 21.69 [15.89, 27.41] | 0.00 [0.00, 0.00] |
| HuatuoGPT-Vision-7B | External reference | 4.70 [3.23, 6.31] | 8.84 [4.80, 13.22] | 43.55 [40.11, 47.04] | 0.10 [0.00, 0.31] |
| Lingshu-7B | External reference | 0.13 [0.00, 0.42] | 20.48 [15.58, 25.61] | 45.36 [40.25, 50.29] | 0.20 [0.00, 0.51] |

| Backbone | Reference | New positive | Recall loss | Neutral Pos. F1 | Neutral invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +1.88 [+0.52, +3.40] | +0.80 [-3.04, +4.62] | +1.74 [-0.46, +4.06] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Occlusion-GRPO | -2.02 [-3.90, -0.14] | -0.40 [-3.83, +3.03] | -0.40 [-2.49, +1.63] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +1.88 [+0.26, +3.56] | +4.02 [-0.46, +8.87] | +2.78 [-0.22, +5.93] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Outcome-GRPO | +1.48 [+0.00, +2.95] | +1.20 [-1.65, +4.15] | +2.67 [+0.51, +5.23] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Occlusion-GRPO | -1.08 [-3.27, +1.09] | +0.40 [-4.71, +5.56] | +5.22 [+1.39, +9.17] | -3.02 [-4.11, -2.05] |
| MedGemma-4B | CausalDDx-GRPO-only | +0.13 [-1.11, +1.42] | +0.40 [-2.47, +3.19] | +3.62 [+1.02, +6.59] | +0.00 [+0.00, +0.00] |

| Model | Policy | Neutral Pos. Recall |
| --- | --- | ---: |
| Qwen3.5-9B | Zero-shot | 77.11 [71.81, 82.08] |
| Qwen3.5-9B | SFT-Only | 46.59 [40.36, 52.76] |
| Qwen3.5-9B | Outcome-GRPO | 57.43 [51.54, 63.39] |
| Qwen3.5-9B | Occlusion-GRPO | 65.86 [60.31, 71.37] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 53.41 [47.45, 59.28] |
| Qwen3.5-9B | CausalDDx | 62.65 [56.92, 68.40] |
| MedGemma-4B | Zero-shot | 40.56 [34.57, 46.53] |
| MedGemma-4B | SFT-Only | 10.44 [6.83, 14.44] |
| MedGemma-4B | Outcome-GRPO | 12.45 [8.56, 16.67] |
| MedGemma-4B | Occlusion-GRPO | 11.24 [7.63, 15.35] |
| MedGemma-4B | CausalDDx-GRPO-only | 11.65 [7.89, 15.74] |
| MedGemma-4B | CausalDDx | 14.46 [10.26, 18.88] |
| HuatuoGPT-Vision-7B | External reference | 95.58 [92.98, 98.02] |
| Lingshu-7B | External reference | 46.18 [40.00, 52.43] |

| Backbone | Reference | Neutral Pos. Recall |
| --- | --- | ---: |
| Qwen3.5-9B | Outcome-GRPO | +5.22 [+2.36, +8.33] |
| Qwen3.5-9B | Occlusion-GRPO | -3.21 [-6.02, -0.75] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +9.24 [+5.63, +13.15] |
| MedGemma-4B | Outcome-GRPO | +2.01 [+0.41, +3.88] |
| MedGemma-4B | Occlusion-GRPO | +3.21 [+0.41, +6.09] |
| MedGemma-4B | CausalDDx-GRPO-only | +2.81 [+0.86, +4.98] |

### PathVQA C1 · Official cohort · Raw

1,000 observations in 600 groups. ID order 34caf63f55db67f52b74fe6c680da7636930603a99ef3cfc5d30bfcedb088dc4. Group order ebaef03e449f7779f823aab518fcd45a58a3e89f199c331e31d0a1ed6fde9457. Draws abeb8a0fd1a50d970f69fa0da17052475b2bd331e4cfbb35498f734f1bdc0fdc.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0 | 0 | 0 | — |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | — |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | — |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | — |
| MedGemma-4B | Zero-shot | 6 | 0 | 0 | — |
| MedGemma-4B | SFT-Only | 4 | 0 | 0 | — |
| MedGemma-4B | Outcome-GRPO | 6 | 0 | 0 | — |
| MedGemma-4B | Occlusion-GRPO | 12 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only | 3 | 0 | 0 | — |
| MedGemma-4B | CausalDDx | 2 | 0 | 0 | — |
| HuatuoGPT-Vision-7B | External reference | 0 | 0 | 0 | — |
| Lingshu-7B | External reference | 0 | 0 | 0 | — |

| Model | Policy | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 61.40 [57.05, 65.64] | 71.80 [67.77, 75.65] | 28.20 [24.35, 32.23] | 28.20 [24.35, 32.23] |
| Qwen3.5-9B | SFT-Only | 40.80 [36.29, 45.27] | 41.60 [37.01, 46.04] | 58.40 [53.96, 62.99] | 58.40 [53.96, 62.99] |
| Qwen3.5-9B | Outcome-GRPO | 46.80 [42.17, 51.33] | 49.40 [44.81, 53.80] | 50.60 [46.20, 55.19] | 50.60 [46.20, 55.19] |
| Qwen3.5-9B | Occlusion-GRPO | 44.20 [39.69, 48.58] | 47.80 [43.28, 52.19] | 52.20 [47.81, 56.72] | 52.20 [47.81, 56.72] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 49.60 [45.02, 54.04] | 52.80 [48.16, 57.25] | 47.20 [42.75, 51.84] | 47.20 [42.75, 51.84] |
| Qwen3.5-9B | CausalDDx | 45.60 [41.04, 50.00] | 48.80 [44.26, 53.16] | 51.20 [46.84, 55.74] | 51.20 [46.84, 55.74] |
| MedGemma-4B | Zero-shot | 50.40 [46.00, 54.98] | 56.20 [51.81, 60.60] | 43.80 [39.40, 48.19] | 42.80 [38.37, 47.28] |
| MedGemma-4B | SFT-Only | 67.20 [63.23, 71.04] | 42.60 [38.42, 46.84] | 57.40 [53.16, 61.58] | 56.80 [52.58, 61.01] |
| MedGemma-4B | Outcome-GRPO | 77.20 [73.49, 80.78] | 62.60 [58.56, 66.67] | 37.40 [33.33, 41.44] | 37.00 [32.96, 41.03] |
| MedGemma-4B | Occlusion-GRPO | 82.40 [79.04, 85.77] | 76.20 [72.53, 79.88] | 23.80 [20.12, 27.47] | 22.80 [19.21, 26.46] |
| MedGemma-4B | CausalDDx-GRPO-only | 82.80 [79.47, 86.03] | 69.60 [65.57, 73.46] | 30.40 [26.54, 34.43] | 30.20 [26.36, 34.16] |
| MedGemma-4B | CausalDDx | 78.80 [75.16, 82.28] | 67.20 [63.21, 71.15] | 32.80 [28.85, 36.79] | 32.80 [28.85, 36.79] |
| HuatuoGPT-Vision-7B | External reference | 55.20 [50.78, 59.59] | 61.20 [56.81, 65.50] | 38.80 [34.50, 43.19] | 38.80 [34.50, 43.19] |
| Lingshu-7B | External reference | 75.80 [71.87, 79.58] | 75.60 [71.60, 79.41] | 24.40 [20.59, 28.40] | 24.40 [20.59, 28.40] |

| Backbone | Reference | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -1.20 [-2.61, +0.19] | -0.60 [-1.94, +0.68] | +0.60 [-0.68, +1.94] | +0.60 [-0.68, +1.94] |
| Qwen3.5-9B | Occlusion-GRPO | +1.40 [-0.21, +3.15] | +1.00 [+0.00, +2.21] | -1.00 [-2.21, +0.00] | -1.00 [-2.21, +0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -4.00 [-5.72, -2.40] | -4.00 [-5.88, -2.28] | +4.00 [+2.28, +5.88] | +4.00 [+2.28, +5.88] |
| MedGemma-4B | Outcome-GRPO | +1.60 [+0.00, +3.31] | +4.60 [+2.61, +6.70] | -4.60 [-6.70, -2.61] | -4.20 [-6.29, -2.17] |
| MedGemma-4B | Occlusion-GRPO | -3.60 [-6.35, -0.94] | -9.00 [-11.79, -6.32] | +9.00 [+6.32, +11.79] | +10.00 [+7.47, +12.66] |
| MedGemma-4B | CausalDDx-GRPO-only | -4.00 [-5.77, -2.38] | -2.40 [-4.13, -0.80] | +2.40 [+0.80, +4.13] | +2.60 [+0.98, +4.38] |

| Model | Policy | Leading Pos. F1 | Leading Pos. Recall | Spec. loss | Leading invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 75.53 [72.46, 78.40] | 77.80 [74.00, 81.58] | -10.40 [-13.60, -7.39] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | SFT-Only | 69.09 [66.27, 71.84] | 83.60 [80.17, 86.90] | -0.80 [-3.88, 2.12] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Outcome-GRPO | 66.96 [63.85, 69.97] | 75.80 [71.92, 79.59] | -2.60 [-5.58, 0.39] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Occlusion-GRPO | 68.34 [65.33, 71.27] | 79.00 [75.28, 82.64] | -3.60 [-6.60, -0.74] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 65.82 [62.58, 68.94] | 72.20 [68.06, 76.25] | -3.20 [-6.03, -0.40] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx | 68.06 [65.00, 71.01] | 78.00 [74.19, 81.67] | -3.20 [-6.03, -0.40] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Zero-shot | 66.11 [62.86, 69.19] | 71.00 [66.92, 75.05] | -5.80 [-8.88, -2.69] | 0.60 [0.20, 1.12] |
| MedGemma-4B | SFT-Only | 67.84 [65.05, 70.57] | 80.80 [77.30, 84.13] | 24.60 [20.70, 28.51] | 0.40 [0.00, 0.98] |
| MedGemma-4B | Outcome-GRPO | 67.12 [63.88, 70.25] | 69.40 [65.19, 73.59] | 14.60 [11.48, 17.78] | 0.60 [0.20, 1.12] |
| MedGemma-4B | Occlusion-GRPO | 61.98 [58.13, 65.74] | 55.60 [51.12, 60.16] | 6.20 [3.36, 9.05] | 1.20 [0.49, 2.13] |
| MedGemma-4B | CausalDDx-GRPO-only | 64.45 [60.96, 67.87] | 62.00 [57.62, 66.35] | 13.20 [10.27, 16.31] | 0.30 [0.00, 0.70] |
| MedGemma-4B | CausalDDx | 64.77 [61.42, 68.11] | 63.60 [59.36, 67.85] | 11.60 [8.69, 14.62] | 0.20 [0.00, 0.51] |
| HuatuoGPT-Vision-7B | External reference | 73.93 [71.14, 76.69] | 81.40 [77.89, 84.82] | -6.00 [-9.31, -2.71] | 0.00 [0.00, 0.00] |
| Lingshu-7B | External reference | 83.30 [80.85, 85.71] | 88.80 [85.92, 91.57] | 0.20 [-1.98, 2.36] | 0.00 [0.00, 0.00] |

| Backbone | Reference | Leading Pos. F1 | Leading Pos. Recall | Spec. loss | Leading invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +1.10 [+0.17, +2.08] | +2.20 [+0.78, +3.77] | -0.60 [-2.30, +1.17] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Occlusion-GRPO | -0.28 [-1.05, +0.47] | -1.00 [-2.22, +0.20] | +0.40 [-1.40, +2.23] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +2.25 [+0.94, +3.70] | +5.80 [+3.75, +8.10] | +0.00 [-2.21, +2.24] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Outcome-GRPO | -2.35 [-3.95, -0.83] | -5.80 [-7.98, -3.71] | -3.00 [-5.43, -0.60] | -0.40 [-0.81, -0.10] |
| MedGemma-4B | Occlusion-GRPO | +2.78 [+0.83, +4.78] | +8.00 [+5.75, +10.39] | +5.40 [+2.00, +8.84] | -1.00 [-1.92, -0.29] |
| MedGemma-4B | CausalDDx-GRPO-only | +0.32 [-0.83, +1.47] | +1.60 [+0.20, +3.08] | -1.60 [-3.87, +0.75] | -0.10 [-0.31, +0.00] |

| Model | Policy | New positive | Recall loss | Neutral Pos. F1 | Neutral invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 1.60 [0.59, 2.77] | 12.20 [9.37, 15.16] | 78.74 [76.10, 81.24] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | SFT-Only | 5.40 [3.55, 7.41] | 0.80 [-1.09, 2.72] | 69.29 [66.39, 72.08] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Outcome-GRPO | 4.40 [2.69, 6.27] | 2.40 [-0.20, 4.93] | 67.59 [64.54, 70.42] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Occlusion-GRPO | 3.80 [2.16, 5.62] | 1.40 [-1.03, 3.82] | 68.08 [65.08, 70.92] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 3.60 [2.11, 5.29] | 2.40 [0.00, 4.87] | 66.31 [63.11, 69.36] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx | 3.80 [2.20, 5.50] | 1.00 [-1.47, 3.44] | 67.69 [64.65, 70.54] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Zero-shot | 2.80 [1.45, 4.34] | 1.40 [-1.23, 4.05] | 65.23 [62.11, 68.29] | 3.60 [2.51, 4.78] |
| MedGemma-4B | SFT-Only | 24.20 [20.46, 27.98] | -16.00 [-19.26, -12.80] | 65.59 [62.21, 68.89] | 0.50 [0.10, 0.99] |
| MedGemma-4B | Outcome-GRPO | 15.00 [11.91, 18.13] | -14.20 [-17.48, -11.04] | 62.02 [58.14, 65.81] | 1.80 [0.99, 2.69] |
| MedGemma-4B | Occlusion-GRPO | 8.00 [5.76, 10.39] | -8.20 [-11.13, -5.44] | 57.45 [53.32, 61.61] | 4.20 [2.86, 5.67] |
| MedGemma-4B | CausalDDx-GRPO-only | 13.40 [10.51, 16.48] | -11.80 [-14.94, -8.71] | 59.98 [55.89, 63.94] | 0.80 [0.30, 1.40] |
| MedGemma-4B | CausalDDx | 12.00 [9.18, 14.90] | -7.80 [-10.57, -5.04] | 63.05 [59.21, 66.74] | 0.50 [0.10, 0.98] |
| HuatuoGPT-Vision-7B | External reference | 3.80 [2.26, 5.52] | -6.20 [-9.07, -3.41] | 68.36 [65.26, 71.31] | 0.00 [0.00, 0.00] |
| Lingshu-7B | External reference | 3.20 [1.77, 4.83] | 3.60 [1.51, 5.71] | 85.32 [83.07, 87.47] | 0.00 [0.00, 0.00] |

| Backbone | Reference | New positive | Recall loss | Neutral Pos. F1 | Neutral invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -0.60 [-1.84, +0.59] | -1.40 [-3.30, +0.41] | +0.11 [-0.70, +0.95] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Occlusion-GRPO | +0.00 [-1.37, +1.38] | -0.40 [-1.98, +1.19] | -0.38 [-1.46, +0.68] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.20 [-1.34, +1.74] | -1.40 [-3.83, +1.02] | +1.38 [+0.22, +2.69] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Outcome-GRPO | -3.00 [-5.34, -0.77] | +6.40 [+3.98, +8.97] | +1.03 [-0.34, +2.43] | -1.30 [-2.04, -0.63] |
| MedGemma-4B | Occlusion-GRPO | +4.00 [+0.99, +7.01] | +0.40 [-2.54, +3.34] | +5.60 [+3.37, +7.93] | -3.70 [-4.99, -2.50] |
| MedGemma-4B | CausalDDx-GRPO-only | -1.40 [-3.67, +0.83] | +4.00 [+1.58, +6.50] | +3.07 [+1.36, +4.87] | -0.30 [-0.70, +0.00] |

| Model | Policy | Neutral Pos. Recall |
| --- | --- | ---: |
| Qwen3.5-9B | Zero-shot | 90.00 [87.13, 92.64] |
| Qwen3.5-9B | SFT-Only | 84.40 [81.01, 87.55] |
| Qwen3.5-9B | Outcome-GRPO | 78.20 [74.40, 81.89] |
| Qwen3.5-9B | Occlusion-GRPO | 80.40 [76.74, 83.90] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 74.60 [70.61, 78.47] |
| Qwen3.5-9B | CausalDDx | 79.00 [75.27, 82.60] |
| MedGemma-4B | Zero-shot | 72.40 [68.60, 76.28] |
| MedGemma-4B | SFT-Only | 64.80 [60.53, 69.09] |
| MedGemma-4B | Outcome-GRPO | 55.20 [50.70, 59.75] |
| MedGemma-4B | Occlusion-GRPO | 47.40 [42.94, 51.98] |
| MedGemma-4B | CausalDDx-GRPO-only | 50.20 [45.69, 54.86] |
| MedGemma-4B | CausalDDx | 55.80 [51.27, 60.33] |
| HuatuoGPT-Vision-7B | External reference | 75.20 [71.46, 78.89] |
| Lingshu-7B | External reference | 92.40 [89.94, 94.57] |

| Backbone | Reference | Neutral Pos. Recall |
| --- | --- | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.80 [-0.40, +2.11] |
| Qwen3.5-9B | Occlusion-GRPO | -1.40 [-3.03, +0.20] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +4.40 [+2.64, +6.36] |
| MedGemma-4B | Outcome-GRPO | +0.60 [-1.00, +2.23] |
| MedGemma-4B | Occlusion-GRPO | +8.40 [+5.91, +10.96] |
| MedGemma-4B | CausalDDx-GRPO-only | +5.60 [+3.66, +7.68] |

### PathVQA C1 · Screened cohort · Raw

996 observations in 597 groups. ID order 20d6d1303258e052e8ce89df3b8372d1a57dc6894c35a31180087110cbc707fb. Group order 6a57068c952da256823a773f11cd839b4ccecdd65e07cd9f78fdc3bbf371bb4c. Draws 7e7956713ae05182cd60a3aae47348aafecf7fabfca022f77f4dcfb2e3980160.

| Model | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 0 | 0 | 0 | — |
| Qwen3.5-9B | SFT-Only | 0 | 0 | 0 | — |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 0 | — |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0 | 0 | 0 | — |
| Qwen3.5-9B | CausalDDx | 0 | 0 | 0 | — |
| MedGemma-4B | Zero-shot | 6 | 0 | 0 | — |
| MedGemma-4B | SFT-Only | 4 | 0 | 0 | — |
| MedGemma-4B | Outcome-GRPO | 6 | 0 | 0 | — |
| MedGemma-4B | Occlusion-GRPO | 12 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only | 3 | 0 | 0 | — |
| MedGemma-4B | CausalDDx | 2 | 0 | 0 | — |
| HuatuoGPT-Vision-7B | External reference | 0 | 0 | 0 | — |
| Lingshu-7B | External reference | 0 | 0 | 0 | — |

| Model | Policy | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 61.45 [57.05, 65.72] | 71.89 [67.88, 75.82] | 28.11 [24.18, 32.12] | 28.11 [24.18, 32.12] |
| Qwen3.5-9B | SFT-Only | 40.76 [36.25, 45.27] | 41.57 [37.01, 46.09] | 58.43 [53.91, 62.99] | 58.43 [53.91, 62.99] |
| Qwen3.5-9B | Outcome-GRPO | 46.79 [42.17, 51.49] | 49.40 [44.75, 53.96] | 50.60 [46.04, 55.25] | 50.60 [46.04, 55.25] |
| Qwen3.5-9B | Occlusion-GRPO | 44.18 [39.54, 48.68] | 47.79 [43.20, 52.29] | 52.21 [47.71, 56.80] | 52.21 [47.71, 56.80] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 49.60 [44.98, 54.11] | 52.81 [48.18, 57.32] | 47.19 [42.68, 51.82] | 47.19 [42.68, 51.82] |
| Qwen3.5-9B | CausalDDx | 45.58 [41.05, 50.10] | 48.80 [44.23, 53.25] | 51.20 [46.75, 55.77] | 51.20 [46.75, 55.77] |
| MedGemma-4B | Zero-shot | 50.20 [45.62, 54.63] | 56.02 [51.50, 60.44] | 43.98 [39.56, 48.50] | 42.97 [38.55, 47.49] |
| MedGemma-4B | SFT-Only | 67.07 [63.08, 71.03] | 42.77 [38.49, 47.02] | 57.23 [52.98, 61.51] | 56.63 [52.40, 60.89] |
| MedGemma-4B | Outcome-GRPO | 77.11 [73.42, 80.69] | 62.65 [58.51, 66.67] | 37.35 [33.33, 41.49] | 36.95 [32.87, 41.07] |
| MedGemma-4B | Occlusion-GRPO | 82.33 [78.97, 85.60] | 76.10 [72.42, 79.71] | 23.90 [20.29, 27.58] | 22.89 [19.30, 26.54] |
| MedGemma-4B | CausalDDx-GRPO-only | 82.73 [79.39, 85.98] | 69.48 [65.45, 73.44] | 30.52 [26.56, 34.55] | 30.32 [26.38, 34.30] |
| MedGemma-4B | CausalDDx | 78.71 [75.05, 82.27] | 67.27 [63.20, 71.28] | 32.73 [28.72, 36.80] | 32.73 [28.72, 36.80] |
| HuatuoGPT-Vision-7B | External reference | 55.22 [50.72, 59.68] | 61.24 [56.81, 65.53] | 38.76 [34.47, 43.19] | 38.76 [34.47, 43.19] |
| Lingshu-7B | External reference | 75.70 [71.75, 79.38] | 75.70 [71.66, 79.48] | 24.30 [20.52, 28.34] | 24.30 [20.52, 28.34] |

| Backbone | Reference | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -1.20 [-2.64, +0.19] | -0.60 [-1.94, +0.63] | +0.60 [-0.63, +1.94] | +0.60 [-0.63, +1.94] |
| Qwen3.5-9B | Occlusion-GRPO | +1.41 [-0.21, +3.16] | +1.00 [-0.19, +2.20] | -1.00 [-2.20, +0.19] | -1.00 [-2.20, +0.19] |
| Qwen3.5-9B | CausalDDx-GRPO-only | -4.02 [-5.80, -2.40] | -4.02 [-5.89, -2.30] | +4.02 [+2.30, +5.89] | +4.02 [+2.30, +5.89] |
| MedGemma-4B | Outcome-GRPO | +1.61 [+0.00, +3.33] | +4.62 [+2.59, +6.74] | -4.62 [-6.74, -2.59] | -4.22 [-6.37, -2.21] |
| MedGemma-4B | Occlusion-GRPO | -3.61 [-6.35, -1.01] | -8.84 [-11.55, -6.24] | +8.84 [+6.24, +11.55] | +9.84 [+7.38, +12.45] |
| MedGemma-4B | CausalDDx-GRPO-only | -4.02 [-5.84, -2.40] | -2.21 [-3.87, -0.76] | +2.21 [+0.76, +3.87] | +2.41 [+0.84, +4.12] |

| Model | Policy | Leading Pos. F1 | Leading Pos. Recall | Spec. loss | Leading invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 75.51 [72.46, 78.44] | 77.71 [73.84, 81.43] | -10.44 [-13.68, -7.31] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | SFT-Only | 69.15 [66.34, 71.92] | 83.73 [80.24, 86.97] | -0.80 [-3.93, 2.28] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Outcome-GRPO | 67.02 [63.89, 70.06] | 75.90 [71.95, 79.63] | -2.61 [-5.59, 0.40] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Occlusion-GRPO | 68.40 [65.36, 71.31] | 79.12 [75.34, 82.66] | -3.61 [-6.67, -0.60] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 65.87 [62.63, 68.98] | 72.29 [68.14, 76.22] | -3.21 [-6.09, -0.41] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx | 68.13 [65.01, 71.08] | 78.11 [74.27, 81.80] | -3.21 [-6.12, -0.40] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Zero-shot | 66.11 [62.91, 69.21] | 71.08 [66.95, 75.22] | -5.82 [-8.86, -2.77] | 0.60 [0.20, 1.12] |
| MedGemma-4B | SFT-Only | 67.85 [64.96, 70.64] | 80.72 [77.16, 84.18] | 24.30 [20.49, 28.23] | 0.40 [0.00, 0.97] |
| MedGemma-4B | Outcome-GRPO | 67.18 [63.99, 70.31] | 69.48 [65.24, 73.65] | 14.46 [11.35, 17.63] | 0.60 [0.20, 1.11] |
| MedGemma-4B | Occlusion-GRPO | 61.97 [58.16, 65.67] | 55.62 [51.10, 60.12] | 6.22 [3.48, 9.04] | 1.20 [0.50, 2.09] |
| MedGemma-4B | CausalDDx-GRPO-only | 64.44 [60.88, 67.83] | 62.05 [57.67, 66.32] | 13.25 [10.31, 16.31] | 0.30 [0.00, 0.69] |
| MedGemma-4B | CausalDDx | 64.83 [61.45, 68.09] | 63.65 [59.41, 67.84] | 11.45 [8.64, 14.40] | 0.20 [0.00, 0.51] |
| HuatuoGPT-Vision-7B | External reference | 73.91 [71.10, 76.67] | 81.33 [77.80, 84.77] | -6.02 [-9.36, -2.74] | 0.00 [0.00, 0.00] |
| Lingshu-7B | External reference | 83.32 [80.80, 85.71] | 88.76 [85.85, 91.53] | 0.00 [-2.17, 2.09] | 0.00 [0.00, 0.00] |

| Backbone | Reference | Leading Pos. F1 | Leading Pos. Recall | Spec. loss | Leading invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | +1.10 [+0.17, +2.11] | +2.21 [+0.78, +3.78] | -0.60 [-2.36, +1.12] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Occlusion-GRPO | -0.28 [-1.06, +0.47] | -1.00 [-2.25, +0.19] | +0.40 [-1.42, +2.26] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +2.25 [+0.92, +3.74] | +5.82 [+3.75, +8.15] | +0.00 [-2.23, +2.22] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Outcome-GRPO | -2.36 [-3.98, -0.81] | -5.82 [-8.12, -3.70] | -3.01 [-5.47, -0.61] | -0.40 [-0.82, -0.10] |
| MedGemma-4B | Occlusion-GRPO | +2.86 [+0.91, +4.90] | +8.03 [+5.73, +10.45] | +5.22 [+1.89, +8.58] | -1.00 [-1.89, -0.30] |
| MedGemma-4B | CausalDDx-GRPO-only | +0.38 [-0.74, +1.58] | +1.61 [+0.20, +3.11] | -1.81 [-4.09, +0.41] | -0.10 [-0.31, +0.00] |

| Model | Policy | New positive | Recall loss | Neutral Pos. F1 | Neutral invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | 1.61 [0.60, 2.75] | 12.25 [9.48, 15.24] | 78.73 [76.13, 81.23] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | SFT-Only | 5.42 [3.55, 7.44] | 0.80 [-1.07, 2.76] | 69.36 [66.50, 72.13] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Outcome-GRPO | 4.42 [2.73, 6.30] | 2.41 [-0.19, 4.95] | 67.65 [64.60, 70.56] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | Occlusion-GRPO | 3.82 [2.19, 5.65] | 1.41 [-1.02, 3.87] | 68.14 [65.14, 71.00] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 3.61 [2.07, 5.25] | 2.41 [0.00, 4.87] | 66.37 [63.16, 69.42] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B | CausalDDx | 3.82 [2.24, 5.52] | 1.00 [-1.46, 3.46] | 67.76 [64.77, 70.65] | 0.00 [0.00, 0.00] |
| MedGemma-4B | Zero-shot | 2.81 [1.46, 4.36] | 1.41 [-1.23, 4.07] | 65.22 [62.03, 68.24] | 3.61 [2.52, 4.77] |
| MedGemma-4B | SFT-Only | 23.90 [20.20, 27.68] | -16.06 [-19.29, -12.88] | 65.45 [62.03, 68.67] | 0.50 [0.10, 1.00] |
| MedGemma-4B | Outcome-GRPO | 14.86 [11.89, 17.96] | -14.26 [-17.55, -11.07] | 62.01 [58.08, 65.68] | 1.81 [1.01, 2.71] |
| MedGemma-4B | Occlusion-GRPO | 8.03 [5.75, 10.39] | -8.23 [-11.11, -5.44] | 57.42 [53.27, 61.45] | 4.22 [2.86, 5.68] |
| MedGemma-4B | CausalDDx-GRPO-only | 13.45 [10.55, 16.46] | -11.85 [-15.00, -8.82] | 59.95 [55.85, 63.87] | 0.80 [0.30, 1.40] |
| MedGemma-4B | CausalDDx | 11.85 [9.09, 14.74] | -7.83 [-10.66, -5.13] | 63.04 [59.17, 66.67] | 0.50 [0.10, 0.99] |
| HuatuoGPT-Vision-7B | External reference | 3.82 [2.29, 5.51] | -6.22 [-9.15, -3.43] | 68.31 [65.28, 71.24] | 0.00 [0.00, 0.00] |
| Lingshu-7B | External reference | 3.01 [1.62, 4.58] | 3.61 [1.55, 5.78] | 85.26 [83.01, 87.38] | 0.00 [0.00, 0.00] |

| Backbone | Reference | New positive | Recall loss | Neutral Pos. F1 | Neutral invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome-GRPO | -0.60 [-1.85, +0.59] | -1.41 [-3.29, +0.43] | +0.11 [-0.69, +0.96] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Occlusion-GRPO | +0.00 [-1.37, +1.38] | -0.40 [-1.98, +1.20] | -0.38 [-1.42, +0.68] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +0.20 [-1.38, +1.68] | -1.41 [-3.82, +1.02] | +1.39 [+0.20, +2.68] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Outcome-GRPO | -3.01 [-5.33, -0.78] | +6.43 [+3.98, +9.04] | +1.03 [-0.33, +2.46] | -1.31 [-2.04, -0.64] |
| MedGemma-4B | Occlusion-GRPO | +3.82 [+0.84, +6.84] | +0.40 [-2.56, +3.35] | +5.62 [+3.38, +7.90] | -3.71 [-5.00, -2.49] |
| MedGemma-4B | CausalDDx-GRPO-only | -1.61 [-3.84, +0.60] | +4.02 [+1.57, +6.53] | +3.09 [+1.36, +4.90] | -0.30 [-0.70, +0.00] |

| Model | Policy | Neutral Pos. Recall |
| --- | --- | ---: |
| Qwen3.5-9B | Zero-shot | 89.96 [87.16, 92.62] |
| Qwen3.5-9B | SFT-Only | 84.54 [81.19, 87.77] |
| Qwen3.5-9B | Outcome-GRPO | 78.31 [74.55, 82.02] |
| Qwen3.5-9B | Occlusion-GRPO | 80.52 [76.83, 84.11] |
| Qwen3.5-9B | CausalDDx-GRPO-only | 74.70 [70.72, 78.64] |
| Qwen3.5-9B | CausalDDx | 79.12 [75.40, 82.71] |
| MedGemma-4B | Zero-shot | 72.49 [68.59, 76.37] |
| MedGemma-4B | SFT-Only | 64.66 [60.42, 68.84] |
| MedGemma-4B | Outcome-GRPO | 55.22 [50.78, 59.70] |
| MedGemma-4B | Occlusion-GRPO | 47.39 [42.99, 51.95] |
| MedGemma-4B | CausalDDx-GRPO-only | 50.20 [45.70, 54.79] |
| MedGemma-4B | CausalDDx | 55.82 [51.33, 60.36] |
| HuatuoGPT-Vision-7B | External reference | 75.10 [71.29, 78.77] |
| Lingshu-7B | External reference | 92.37 [89.92, 94.65] |

| Backbone | Reference | Neutral Pos. Recall |
| --- | --- | ---: |
| Qwen3.5-9B | Outcome-GRPO | +0.80 [-0.40, +2.09] |
| Qwen3.5-9B | Occlusion-GRPO | -1.41 [-3.05, +0.20] |
| Qwen3.5-9B | CausalDDx-GRPO-only | +4.42 [+2.66, +6.38] |
| MedGemma-4B | Outcome-GRPO | +0.60 [-1.00, +2.25] |
| MedGemma-4B | Occlusion-GRPO | +8.43 [+5.93, +10.96] |
| MedGemma-4B | CausalDDx-GRPO-only | +5.62 [+3.67, +7.69] |
