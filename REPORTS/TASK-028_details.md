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
