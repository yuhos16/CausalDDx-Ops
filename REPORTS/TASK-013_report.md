# TASK-013 · Supervised step labels, matched component ablations and sensitivity

## Registered protocol · 2026-12-19T09:46:43Z

The two 600-update policies and standard CVC-TTS at temperature 0.8 remain locked. All seven controls use seed 2027, 32 prompts, eight responses per prompt, learning rate 5e-6, KL coefficient 0.02 and an identical training order. Each initialization is the terminal SFT adapter at step 2,643. The MedGemma alias resolves to that physical adapter. The adapter hashes are 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd and 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. No endpoint selection, additional seeds or test-dependent tuning. Historical reference measurements were already known.

The full-policy commands were reconstructed from their guards, then compared argument by argument. The weight columns show configured values. A disabled flip term always contributes zero. The only two sensitivity experiments double one coordinate. Outcome-GRPO changes several components at once and is a contextual baseline at zero process weight. It cannot isolate the effect of that scalar.

| Run | Mode | Process weight | Flip weight | Changed resolved arguments |
| --- | --- | ---: | ---: | ---: |
| q9_steplabel_acl_v4 | step_label | 0.25 | 0.25 | cvc_signal, editor, mode, run, split_cvc, v4_fit, v4_sha256 |
| mg4_steplabel_acl_v4 | step_label | 0.25 | 0.25 | balance_cvc, cvc_signal, editor, mode, run, split_cvc, v4_fit, v4_sha256 |
| mg4_cvc_noflip_acl_v4 | cvc_no_flip | 0.25 | 0.25 | mode, run |
| mg4_cvc_nogate_acl_v4 | cvc_no_gate_flip | 0.25 | 0.25 | mode, run |
| mg4_cvc_norisk_acl_v4 | cvc_no_risk | 0.25 | 0.25 | mode, run |
| q9_cvc_beta050_acl_v4 | cvc | 0.5 | 0.25 | run, step_beta |
| q9_cvc_flip050_acl_v4 | cvc | 0.25 | 0.5 | lambda_flip, run |

The order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5 and schedule 4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be match all 19,200 positions. The visits are 9,600 Derm1M, 4,800 Derm7pt, 3,600 SkinCon and 1,200 IU-Xray.

### Explicit finding control

We reconstructed the Stage 1 training bank separately from the policy loader. A key joins dataset and case ID with the normalized concept. Prompt variants sharing a case have identical training image lists. Unknown labels receive zero on the first occurrence. Repeats receive −0.5 regardless of sign. The 44,910 Derm1M prompts have no entries in this table. Only explicit annotations count, including in the 469 chest studies.

| Source | Cases | Concepts | Absent | Present |
| --- | ---: | ---: | ---: | ---: |
| Derm7pt | 341 | 7 | 1809 | 578 |
| SkinCon | 1968 | 38 | 69241 | 5543 |
| IU-Xray | 469 | 13 | 716 | 125 |

First annotated statements receive +1 for agreement and −1 for contradiction. The supervised control keeps the risk term, format reward, partial credit, group normalization, uncentered process damping 0.25 and sigmoid slope 3. It loads no editor or calibration. Its training workers skip the entire development loader, validation and best-checkpoint selection. Training reads contain no evaluation images, reference rows or predictions. The same locked prompt and SFT provenance is checked.

The requested any-contradiction rule supplies −1 to the gate if any explicit signed observation is wrong, even on a repeated mention. Unsupported statements alone cannot trigger it. The locked visual implementation gates on negative mean step support. Both attenuate only positive terminal advantage. We will count observed trigger differences on the same label-control traces. This distinction and the missing flip reward limit a single-component interpretation.

We will use all fixed first answers, keep parse failures in the denominator, seal generated responses before joining labels and calculate paired intervals on 10,000 draws. Part A additionally replays claim precision, polarity inversions and cited versus placebo interventions with the frozen external auditor. The supervised control is not trained with that auditor. Parts B and C will replay atomic precision, and Part C will include polarity flips. After reconciliation only the locked main method and canonical metrics enter the consolidated paper package.

### CPU implementation checks

Both installed tokenizers processed the first three scheduled training batches and controlled text mutations. These 1,536 unit-test responses contained 2,800 aligned observations. A separate computation checked the localized advantages at all 98,800 token positions, including 39,264 inside observation spans, within an absolute tolerance of 1e-8. These are tests of the code, excluded from every model estimate. The preflight access checks and replay ran on CPU.

A separate training-only audit checked the bytes of all 304 projected feature shards and reproduced the 19,200 prompt assignments on each backbone. We exercised the loader and scoring path on previously saved Outcome-GRPO training queues immediately after updates 3, 200 and 400. For each token we compared automatic differentiation of the clipped objective to its analytic derivative with the KL term, at the sampled log probability and at shifts of ±0.35 to exercise both clipping branches. Absolute tolerance was 2e-13 plus a relative tolerance of 1e-12. Input and padding positions had zero gradient. No parameters were changed. These historical queues have no role in estimating the control's performance.

| Model | Responses | Aligned steps | Response tokens | Derivatives | Masked positions | Feature manifest digest |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | 768 | 1206 | 44837 | 134511 | 247771 | 70eb30a5372b20e337e849ed6d29512b03d1b5ee61cf6d72495a640c053fff85 |
| MedGemma-4B | 768 | 1259 | 45857 | 137571 | 352031 | 9e68108122c22a2464d3e3a07bd4d038615ed80141c07c02fab16ba8389d63eb |

Archive guard SHA-256 11dfbe7f59c882a1ee6791168dc4aeba024ca0cd1afb79df9063a76abba1817b. Training replay log SHA-256 b24c64a7f13a31098ae9d193e5409a46ad71137d7da91ea2598f8c3f56c3eda1.

### Integrity record

Design 6bcc951aaa5944705f70099434aaec3bb54288bb45a6f4a5f7d3f921b48eb19c. Signed labels 8b412c48d0d274d8258e9dc4e712af1ffb03e457f5dba0e3ebb4fd8f00025a39. Prompt mapping b9b41a34b009157c0099d1f173d468b2c667d728c20089f8c61c2cf0a9d48e4d. Training fold eaae2a153d1492d0cc0eae2474eecdb58210b2be6cabb584dc1d29365e0148ea. Program revision 26820b43d36cb2bce69da0aedadb86e124ba86f2. The ACL regression suite passed 1,180 checks. The three other configurations each omitted the cache-specific test. All 1,660 previous ledger rows remain byte-identical, SHA-256 9bf98e4075f7e7f6fed3648351ff9f729df8743d5276194d62b44e2d11fe7b94. Current publication charter 39eeb8cad7e1c6c72039ae71310f6231d33bdafe1cc07a7a5ec37a3ce0c554d7.

## Start q9_steplabel_acl_v4 · 2026-12-19T09:47:03Z

The 70-hour guard registered q9_steplabel_acl_v4 at 2026-12-19T09:47:00.761937+00:00 under revision 26820b43d36cb2bce69da0aedadb86e124ba86f2. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25 and flip coefficient 0.25 where enabled. This comparison changes cvc_signal, editor, mode, run, split_cvc, v4_fit, v4_sha256 in the full training command. [Details](TASK-013_steplabel_control.md).

## Prespecify clinical endpoints and paired directions · 2026-12-19T09:47:56Z

The seven new terminal adapters will use the same generation and scoring protocol. The primary structured analysis counts invalid first answers as errors. Raw prompting and the separately labeled constrained retry are diagnostics. Each contrast uses the left policy minus the right policy across the three protocols. We will keep every estimate regardless of sign. Each 95% interval uses 10,000 paired draws at seed 2027. Judgment of tuning is excluded. Revision 5ec8b474cc2cb1ce159e0bbe69544f169924e4c0. [Details](TASK-013_clinical_protocol.md).

## Register checklist, polarity and visual comparisons · 2026-12-19T09:49:03Z

The four sections below use 395 fixed Derm7pt diagnosis queries per policy. All new comparisons use unmodified structured first answers. The checkpoint choices were fixed in advance. Historical test outcomes were available when the controller asked these questions. These comparisons are diagnostic and will leave the primary method and operating points unchanged. Code revision 2549373561da7dbb4e0ddca9d7cf982baac824ff. [Details](TASK-013_faith_protocol.md).

## Preserve the original illustration and register spatial gate maps · 2026-12-19T09:50:04Z

Figure 1 will use the designated held-out case with all its original limitations. The symptomatic observation in the illustration is the blue-whitish veil. The first unambiguous citation in the full method's trace refers to vessels. We retain the observed -60.42 pp visual gap, the text flip and the negative calibrated finding reward. The unedited case has three matched and supported observations. The [earlier note](TASK-012_faithfulness_audit.md) distinguishes the three measurements. Case audit SHA-256 78c24d2d3b62bab6c762d5d142fa1e015e0842ace24fb8f1f5d6f3f611dc2824. [Details](TASK-013_visual_replay.md).

## q9_steplabel_acl_v4 step=3 elapsed=0.046h · 2026-12-19T09:50:23Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.12%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,438 tokens. Mean update time was 8.56 seconds. Highest policy allocation was 41.80 GiB. Status RUNNING. [Details](TASK-013_steplabel_control.md).

## Register the publication inputs and independent rendering checks · 2026-12-19T09:51:41Z

The final release will retain the original 600-update policies, use both backbones and keep every first response. Three main tables, eleven supporting tables and five figures have fixed layouts. We will also supply a six-equation method fragment. Code revision ea8beedbef2980ef429fdbec1f9a6b70f344400c. Writing charter 39eeb8cad7e1c6c72039ae71310f6231d33bdafe1cc07a7a5ec37a3ce0c554d7. [Details](TASK-013_camera_ready_v2_manifest.md).

## Preserve the clinical denominators and register prior image exclusions · 2026-12-19T09:55:42Z

We will check all 12 registered clinical contrasts and the two historical CausalDDx minus Outcome-GRPO contrasts on previously frozen input subsets. The seven new policies have no test responses at registration. The two historical contrasts are retrospective and were already known. This supplement cannot change the primary denominators, selection or leaderboard. [Details](TASK-013_exposure.md).

## Check image exclusions for the two historical CausalDDx comparisons · 2026-12-19T09:56:23Z

We checked 2 comparisons and 38 paired differences on the registered subsets. The original and screened estimates use fixed structured first answers. No model, threshold or test cohort has changed. [Details](TASK-013_exposure.md).

## Distinguish matching prompts from matching sampled responses · 2026-12-19T10:10:10Z

The starting adapters, prompt slots and group seed schedule agree. Realized draws can differ before any learned policy change. This is a retrospective implementation check prompted by the first Qwen training logs. The first supervised and original Qwen streams were already visible. We will also apply it to all seven arms irrespective of their final results. No development or test answers enter this replay. [Details](TASK-013_initial_draws.md).

## q9_steplabel_acl_v4 step=200 elapsed=0.427h · 2026-12-19T10:13:11Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 81.28%, with 2 invalid traces and 0 at the token limit. The ranks generated 3,009,619 tokens. Mean update time was 6.98 seconds. Highest policy allocation was 42.20 GiB. Status RUNNING. [Details](TASK-013_steplabel_control.md).

## Check the supervised gate on fixed training responses · 2026-12-19T10:19:47Z

This retrospective check follows inspection of the first 200 Qwen updates. The two trigger rules fired different numbers of times. For this prefix we now check the direction of credit as well. We will repeat the same calculation for each complete 600-update supervised stream. The 200-update observations overlap the complete Qwen stream. [Details](TASK-013_steplabel_control.md).

## q9_steplabel_acl_v4 step=400 elapsed=0.807h · 2026-12-19T10:36:01Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 82.41%, with 5 invalid traces and 0 at the token limit. The ranks generated 6,010,493 tokens. Mean update time was 6.90 seconds. Highest policy allocation was 42.20 GiB. Status RUNNING. [Details](TASK-013_steplabel_control.md).

## Audit eight-card utilization through 2026-12-19T10:46Z · 2026-12-19T10:46:57Z

On all eight cards the latest time-weighted hour spans 84.75–88.41% utilization. The longest sampled interval continuously below 70% on any card was 145.31 s. The lowest complete rolling hour since TASK-013 monitoring began was 84.66%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-013_gpu.md).

## q9_steplabel_acl_v4 step=600 elapsed=1.180h · 2026-12-19T10:58:30Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 83.22%, with 5 invalid traces and 0 at the token limit. The ranks generated 8,982,936 tokens. Mean update time was 6.84 seconds. Highest policy allocation was 42.57 GiB. Status COMPLETED. [Details](TASK-013_steplabel_control.md).

## Start mg4_steplabel_acl_v4 · 2026-12-19T10:58:46Z

The 70-hour guard registered mg4_steplabel_acl_v4 at 2026-12-19T10:58:44.417532+00:00 with registered training source 26820b43d36cb2bce69da0aedadb86e124ba86f2. The launch revision is 84e7af9512de72d6b2770d502e98c67243766260. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25 and flip coefficient 0.25 where enabled. This comparison changes balance_cvc, cvc_signal, editor, mode, run, split_cvc, v4_fit, v4_sha256 in the full training command. [Details](TASK-013_steplabel_control.md).

## mg4_steplabel_acl_v4 step=3 elapsed=0.037h · 2026-12-19T11:01:42Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.04%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,632 tokens. Mean update time was 7.55 seconds. Highest policy allocation was 29.41 GiB. Status RUNNING. [Details](TASK-013_steplabel_control.md).

## mg4_steplabel_acl_v4 step=200 elapsed=0.388h · 2026-12-19T11:22:44Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.57%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,094,430 tokens. Mean update time was 6.41 seconds. Highest policy allocation was 32.63 GiB. Status RUNNING. [Details](TASK-013_steplabel_control.md).

## mg4_steplabel_acl_v4 step=400 elapsed=0.737h · 2026-12-19T11:43:42Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.91%, with 5 invalid traces and 0 at the token limit. The ranks generated 6,164,550 tokens. Mean update time was 6.34 seconds. Highest policy allocation was 32.63 GiB. Status RUNNING. [Details](TASK-013_steplabel_control.md).

## Audit eight-card utilization through 2026-12-19T11:47Z · 2026-12-19T11:47:05Z

On all eight cards the latest time-weighted hour spans 71.66–86.89% utilization. The longest sampled interval continuously below 70% on any card was 167.56 s. The lowest complete rolling hour since TASK-013 monitoring began was 71.66%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-013_gpu.md).

## mg4_steplabel_acl_v4 step=600 elapsed=1.073h · 2026-12-19T12:03:58Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.82%, with 8 invalid traces and 0 at the token limit. The ranks generated 9,211,152 tokens. Mean update time was 6.24 seconds. Highest policy allocation was 32.63 GiB. Status COMPLETED. [Details](TASK-013_steplabel_control.md).

## Start q9_steplabel_acl_v4 clinical evaluation · 2026-12-19T12:04:11Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-013_steplabel_control.md).

## Measure where the training label lookup can assign signed credit · 2026-12-19T12:04:47Z

Qwen3.5-9B matched 43.30% of full-policy first mentions and 47.39% of supervised first mentions. Derm1M accounted for 150,608 of 150,711 unmatched full-policy first mentions (99.93%) and 4,839 of 7,555 attenuated full-policy training responses (64.05%). MedGemma-4B matched 39.26% of full-policy first mentions and 45.69% of supervised first mentions. Derm1M accounted for 162,562 of 168,697 unmatched full-policy first mentions (96.36%) and 7,926 of 11,701 attenuated full-policy training responses (67.74%). [Details](TASK-013_steplabel_control.md).

## Reconcile the supervised gate replay on both complete training streams · 2026-12-19T12:05:51Z

These final counts contain all 600 updates per supervised model. They include the earlier 200-update Qwen prefix. The alternative trigger rules are offline calculations on these same training responses. The visual policies use different observations, scores and an additional flip reward. Their test differences cannot be attributed to the gate alone. [Details](TASK-013_steplabel_control.md).

## Verify first answers for q9_steplabel_acl_v4 · 2026-12-19T12:17:13Z

Qwen3.5-9B with Step-Label-GRPO produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,002 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-013_steplabel_control.md).

## Start mg4_steplabel_acl_v4 clinical evaluation · 2026-12-19T12:17:29Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-013_steplabel_control.md).

## Pair clinical outcomes for q9_steplabel_acl_v4 · 2026-12-19T12:17:57Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 a318ec72eea570edd0334216821cb51214387877a983e2f0fb8052ddfe2679b9. [Details](TASK-013_steplabel_control.md).

## Verify first answers for mg4_steplabel_acl_v4 · 2026-12-19T12:31:34Z

MedGemma-4B with Step-Label-GRPO produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,581 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-013_steplabel_control.md).

## Bind first responses for label · 2026-12-19T12:31:55Z

The label analysis covers 6 policies with 395 original structured responses each. Design SHA-256 903e8b29e492cf74ef94387cfeded148683e371d833da69df466d97803cd0a93. The checklist mapping was sealed as afd14f65256cce0fa722c067ab42be0a31d7f69798cde1d004958e6a3a0abaa4. [Details](TASK-013_steplabel_control.md).

## Measure label text interventions · 2026-12-19T12:32:13Z

Eight rank workers are processing 790 original responses under the 70-hour guard d7_t013_faith_label_text. The preselected design is 903e8b29e492cf74ef94387cfeded148683e371d833da69df466d97803cd0a93. Each rank checks the source, policy identity, and prompt token count before continuing. All earlier records remain frozen. [Details](TASK-013_steplabel_control.md).

## Pair clinical outcomes for mg4_steplabel_acl_v4 · 2026-12-19T12:32:28Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 c783c3c6c7af7f03b3d93dc2ea9c3e376e9561e25e09a1edc35883b05fedb888. [Details](TASK-013_steplabel_control.md).

## Check all 26 supervised comparisons under paired exchanges · 2026-12-19T12:33:08Z

In the prespecified family of 26 structured first-response comparisons, 3 favored the full policy and 4 favored the supervised control at Holm-adjusted p ≤ 0.05. Effects below are **CausalDDx minus Step-Label-GRPO** in percentage points. The confidence intervals reverse the supervised contrasts above. They remain pointwise 95% intervals. [Details](TASK-013_steplabel_control.md).

## Check image exclusions for both supervised step controls · 2026-12-19T12:34:06Z

We checked 4 comparisons and 76 paired differences on the registered subsets. The original and screened estimates use fixed structured first answers. No model, threshold or test cohort has changed. [Details](TASK-013_exposure.md).

## Verify label text commitments · 2026-12-19T12:34:14Z

All 16 shards matched the source observations and planned edits. The SHA-256 receipt is c179bc3869769fd754b62c5d403a65ff5bdc3bb2c8a9d1df137669f32ebf3096. Each case remains in the archive, including those without eligible edits. [Details](TASK-013_steplabel_control.md).

## Measure label visual interventions · 2026-12-19T12:34:33Z

Eight rank workers are processing 790 original responses under the 70-hour guard d7_t013_faith_label_visual. The preselected design is 903e8b29e492cf74ef94387cfeded148683e371d833da69df466d97803cd0a93. Each rank checks the source, policy identity, and prompt token count before continuing. All earlier records remain frozen. [Details](TASK-013_steplabel_control.md).

## Verify label visual commitments · 2026-12-19T12:36:18Z

All 16 shards matched the source observations and planned edits. The SHA-256 receipt is eda65f0e2c24fe92ab8dbd0e71a3cb5a8766a602e4d1e2484b13cae612f90db8. Each case remains in the archive, including those without eligible edits. [Details](TASK-013_steplabel_control.md).

## Start mg4_cvc_noflip_acl_v4 · 2026-12-19T12:36:36Z

The 70-hour guard registered mg4_cvc_noflip_acl_v4 at 2026-12-19T12:36:34.425280+00:00 with registered training source 26820b43d36cb2bce69da0aedadb86e124ba86f2. The launch revision is 84e7af9512de72d6b2770d502e98c67243766260. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25 and flip coefficient 0.25 where enabled. This comparison changes mode, run in the full training command. [Details](TASK-013_mg4_ablations.md).

## Estimate matched supervised step labels on fixed answers · 2026-12-19T12:37:24Z

This section reports matched supervised step labels on 395 fixed lesion queries per policy. We verified 4 registered paired contrasts using 10,000 class-stratified lesion draws and reproduced every estimate in a second CPU pass with a different thread count. We retain the 600-update method at both weights 0.25. The summary SHA-256 is 55330598b1563a9625f045234e93d9c438dc6a38cfda8e37bc91bae11a64f7a0. [Details](TASK-013_steplabel_control.md).

## mg4_cvc_noflip_acl_v4 step=3 elapsed=0.068h · 2026-12-19T12:41:21Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 78.91%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,622 tokens. Mean update time was 14.18 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING. [Details](TASK-013_mg4_ablations.md).

## Measure overlap in the chosen edits and register a reciprocal visual comparison · 2026-12-19T12:46:58Z

The supervised and visual policies rarely issued the same intervention. A comparison on common correct diagnoses can therefore reflect both the evidence selected and the response to that evidence. We have seen all primary clinical and mechanistic results, including the direction of the gaps. This is a retrospective control. Its results do not participate in method choice. [Details](TASK-013_reciprocal.md).

## Audit eight-card utilization through 2026-12-19T12:47Z · 2026-12-19T12:47:10Z

On all eight cards the latest time-weighted hour spans 63.88–68.70% utilization. The longest sampled interval continuously below 70% on any card was 197.00 s. The lowest complete rolling hour since TASK-013 monitoring began was 63.78%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 928.95 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-013_gpu.md).

## Lock all six sources and fourteen visual cells · 2026-12-19T12:47:24Z

Each source supplies its own decoder and the decoder of each compared policy. For each family the supervised decoder receives three sources, the full and outcome-only decoders two each. All eight workers will verify the assignment and preserve the individual edits. The current training and its clinical evaluation finish first. [Details](TASK-013_reciprocal.md).

## Define a common set of findings for diagnostic claims and direct answers · 2026-12-19T13:03:34Z

The existing supervised and full policies differ in which findings they mention and in how often they declare a finding present. This retrospective diagnostic asks whether the differences in sensitivity and specificity persist when both policies answer the corresponding direct question on the same lesion. The primary per-mention precision, common-position results and clinical checklist scores were already available. This protocol precedes the new linkage of the two tasks. [Details](TASK-013_steplabel_control.md).

## Compare volunteered and directly requested signs on identical positions · 2026-12-19T13:04:24Z

The two tasks use the same lesions and reference findings. A claim comes from a diagnostic explanation. A direct answer responds to a separate question about that finding. Both use the structured first response. One position means one lesion and one of the seven annotated findings. Step-Label minus CausalDDx is the between-policy direction below. Positive values in the last two columns favor a direct answer. [Details](TASK-013_steplabel_control.md).

## mg4_cvc_noflip_acl_v4 step=187 elapsed=0.552h · 2026-12-19T13:10:36Z

Verified 187 optimizer updates and 47,872 sampled responses. Mean training accuracy was 76.04%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,969,135 tokens. Mean update time was 9.34 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-013_mg4_ablations.md).

## mg4_cvc_noflip_acl_v4 step=200 elapsed=0.596h · 2026-12-19T13:13:08Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.25%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,176,789 tokens. Mean update time was 9.30 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-013_mg4_ablations.md).

## Check the finite gradient excursion at update 208 · 2026-12-19T13:19:30Z

A gradient norm of 25.0796 at update 208 of the MedGemma ablation without flip reward returned to 0.0656 on the next step. Three of 256 answers were invalid at 208 and none at 209. No measurement was dropped, retried or used to tune the run. The latest completed checkpoint was step 200. Its four ZeRO-2 optimizer shards recorded a global clipping threshold of 1.0. This check covers only the first 230 logged updates. Later checkpoints will be checked separately. [Details](TASK-013_optimization.md).

## mg4_cvc_noflip_acl_v4 step=396 elapsed=1.080h · 2026-12-19T13:42:14Z

Verified 396 optimizer updates and 101,376 sampled responses. Mean training accuracy was 77.42%, with 16 invalid traces and 0 at the token limit. The ranks generated 6,367,337 tokens. Mean update time was 8.99 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-013_mg4_ablations.md).

## mg4_cvc_noflip_acl_v4 step=400 elapsed=1.101h · 2026-12-19T13:43:30Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.47%, with 16 invalid traces and 0 at the token limit. The ranks generated 6,433,175 tokens. Mean update time was 8.98 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-013_mg4_ablations.md).

## Audit eight-card utilization through 2026-12-19T13:47Z · 2026-12-19T13:47:19Z

On all eight cards the latest time-weighted hour spans 70.48–81.11% utilization. The longest sampled interval continuously below 70% on any card was 197.00 s. The lowest complete rolling hour since TASK-013 monitoring began was 61.93%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 4006.53 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-013_gpu.md).

## Lock the native prompt for cross-department transfer before acquisition · 2026-12-19T13:59:42Z

We received [FEEDBACK-015](../FEEDBACK/015_audit_t012_t013a_and_t014_prompt_prespec.md) during the MedGemma component controls. The review clears the step 208 excursion and retains the order of the remaining controls, sensitivity analysis, paper export and transfer evaluation. The current policies, training schedules and clinical endpoints are unchanged.

All five upcoming external benchmarks will use the raw benchmark prompt for the primary endpoint. Only VQA-RAD will additionally receive a structured diagnostic prompt. No structured generations are scheduled on MMMU-Med, MedXpertQA-MM, PMC-VQA or OmniMedVQA. Retain the native wording, all supplied answer choices and all images. Count unparsed first answers as errors without retries.

For the separate seven-benchmark comparison, raw prompts will also be used on SLAKE and PathVQA. We will reuse their sealed raw answers for the ten available policies and obtain only raw responses for the two additional external references. Both original styles and every historical entry remain intact. Only raw results will enter the new primary ledger block and draft table. This gives the same prompt condition across twelve models per release. The VQA-RAD secondary comparison stays separate.

The observation that structured answers often fail on earlier external benchmarks motivates the specification. A format comparison alone cannot rule out other causes of performance changes. No new external inference or scoring has begun. Feedback SHA-256 72839e211c27aec15d70254af460a6521049ff34c876519540943ed118a0c56a.

## mg4_cvc_noflip_acl_v4 step=600 elapsed=1.578h · 2026-12-19T14:12:16Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.30%, with 18 invalid traces and 0 at the token limit. The ranks generated 9,696,389 tokens. Mean update time was 8.77 seconds. Highest policy allocation was 32.65 GiB. Status COMPLETED. [Details](TASK-013_mg4_ablations.md).

## Start mg4_cvc_noflip_acl_v4 clinical evaluation · 2026-12-19T14:12:28Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-013_mg4_ablations.md).

## Pair component effects on the same clinical cases across both backbones · 2026-12-19T14:14:53Z

We will compare the same component contrasts on both backbones using the same evaluation cases. This secondary analysis asks whether a component has supporting evidence in both models and whether the effects differ between these two fixed models. Earlier Qwen results and full-model results are known. We fixed this plan during generation of the first new MedGemma ablation, before scoring that arm and before training the two remaining MedGemma ablations. We will retain the original clinical estimates as primary. No new sampling from any policy, change of training or model selection follows from this audit. [Details](TASK-013_mg4_ablations.md).

## Verify the eight-policy resampling and exchange code · 2026-12-19T14:23:32Z

The complete-case bootstrap and exchange programs are fixed at 62dfdd2915996dfc30afaed8b07dc27dcac7de7b. We verified the five earlier policy archives against 35 benchmark input and output records. The two joint bootstrap implementations agreed on an isolated artificial cohort. All 104 artificial exchanges matched an independent check counting exact ties. The independent checker SHA-256 is 6dd29fba08ee66d55b1c3c5876745b4bb101630b9b20972b2d78f53ded30a5a4. No synthetic case enters an estimate. All clinical, step-level and primary comparisons remain fixed. [Details](TASK-013_mg4_ablations.md).

## Verify first answers for mg4_cvc_noflip_acl_v4 · 2026-12-19T14:26:38Z

MedGemma-4B with CausalDDx without flip produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,727 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-013_mg4_ablations.md).

## Run the registered intervention transfer · 2026-12-19T14:26:55Z

Eight ranks started at 2026-12-19T14:26:53.289228+00:00. No target join is permitted until the transfer outputs are sealed. [Details](TASK-013_reciprocal.md).

## Pair clinical outcomes for mg4_cvc_noflip_acl_v4 · 2026-12-19T14:27:24Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 2c24af5d61ad1adfcc53ae72deecd930e89443f373435bc32b5684cde0ff1da0. [Details](TASK-013_mg4_ablations.md).

## Scope of the response to the independent audit · 2026-12-19T14:32:16Z

We received the [independent review](../AUDITS/EXTERNAL_AUDIT_REPORT.md) while running the component study. This reply will recheck three questions with the original files. All results below are retrospective diagnostics on previously seen outcomes. The review already gives several expected answers. The following specification fixes the scope of the reanalysis before we calculate its new contrasts. It has no role in choosing a policy, threshold, prompt, reported seed or training horizon. We will not relabel cases, generate new predictions or change any registered table, guard, checkpoint or historical ledger entry. [Details](TASK-013_external_audit_response.md).

## Start mg4_cvc_nogate_acl_v4 · 2026-12-19T14:33:09Z

The 70-hour guard registered mg4_cvc_nogate_acl_v4 at 2026-12-19T14:33:07.711201+00:00 with registered training source 26820b43d36cb2bce69da0aedadb86e124ba86f2. The launch revision is 62dfdd2915996dfc30afaed8b07dc27dcac7de7b. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25 and flip coefficient 0.25 where enabled. This comparison changes mode, run in the full training command. [Details](TASK-013_mg4_ablations.md).

## Seal every receiving decoder before the target join · 2026-12-19T14:33:30Z

All 112 rank files were present and canonical. They contain 5,530 eligible cases among 5,530 assigned slots. The same source inputs had matching SHA-256 digests across recipients and before and after use. The next stage will join the original reference labels for scoring. [Details](TASK-013_reciprocal.md).

## Separate visual instruction choice from decoder response · 2026-12-19T14:34:16Z

All 112 shards passed verification for 5,530 assignments. The 5,530 eligible assignments each generated three answer records. The receiving decoders shared the original, cited and placebo BF16 tensors for each source. We verified their bytes, question tokens, sequence layout and order on every rank. Primary results were already known. We committed this supplementary design and sealed its new responses before joining targets. Neither the policy selection nor any primary estimate changes. [Details](TASK-013_reciprocal.md).

## mg4_cvc_nogate_acl_v4 step=3 elapsed=0.068h · 2026-12-19T14:37:57Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 78.91%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,603 tokens. Mean update time was 14.22 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING. [Details](TASK-013_mg4_ablations.md).

## Audit eight-card utilization through 2026-12-19T14:49Z · 2026-12-19T14:49:45Z

On all eight cards the latest time-weighted hour spans 64.58–70.19% utilization. The longest sampled interval continuously below 70% on any card was 197.00 s. The lowest complete rolling hour since TASK-013 monitoring began was 61.93%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 4006.53 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-013_gpu.md).

## What the verifier, explanations and parser support · 2026-12-19T14:59:27Z

We reproduced all 137,520 signed scores on two backbones and reviewed 391,510 structured first answers. The unedited support component has a higher point estimate of pooled ROC-AUC than the complete uncalibrated score on each of the four main panels on both backbones. Across three Qwen runs, CausalDDx improves precision on the statements it makes while explicitly identifying fewer of the reference positives than Outcome-GRPO. The reversal does not hold on the single MedGemma pair. No test result in this reply changes a policy, threshold, endpoint, seed, table entry or voting rule. [Details](TASK-013_external_audit_response.md).

## mg4_cvc_nogate_acl_v4 step=186 elapsed=0.553h · 2026-12-19T15:07:10Z

Verified 186 optimizer updates and 47,616 sampled responses. Mean training accuracy was 76.39%, with 4 invalid traces and 0 at the token limit. The ranks generated 2,896,875 tokens. Mean update time was 9.38 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-013_mg4_ablations.md).

## mg4_cvc_nogate_acl_v4 step=200 elapsed=0.599h · 2026-12-19T15:09:51Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.55%, with 12 invalid traces and 0 at the token limit. The ranks generated 3,113,126 tokens. Mean update time was 9.33 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-013_mg4_ablations.md).

## Reproduce the CPU test suite in an isolated environment · 2026-12-19T15:18:12Z

The [portable CPU kit](https://github.com/yuhos16/CausalDDx/tree/a74a78c4a9862d02828a3cd3ff40448987d193c6/docs/cpu_replay) reproduces 1,379 tests from a bare source snapshot with no local data and all 1,381 tests with the eleven registered training inputs. This follow-up to the [external audit](TASK-013_external_audit_response.md) leaves the existing study, clinical results and trained checkpoints unchanged. [Details](TASK-013_cpu_reproduction.md).

## mg4_cvc_nogate_acl_v4 step=400 elapsed=1.082h · 2026-12-19T15:38:57Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.83%, with 16 invalid traces and 1 at the token limit. The ranks generated 6,242,058 tokens. Mean update time was 8.91 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-013_mg4_ablations.md).

## Account for fitted policies, sampling and verification · 2026-12-19T15:48:26Z

We recovered 159.719 GPU hours for 35 disjoint jobs and bounded one interrupted job separately. At 16 draws, sampling plus verification occupied 3.048 times the same-policy sampling reservation on Qwen and 3.035 times on MedGemma. Compared with a vote over those exact candidates, the net changes were −1 and 0 correct answers on Qwen, +1 and +1 on MedGemma for Derm7pt and MedThinkVQA respectively. All four paired intervals included zero. [Details](TASK-013_policy_budget.md).

## Audit eight-card utilization through 2026-12-19T15:49Z · 2026-12-19T15:49:50Z

On all eight cards the latest time-weighted hour spans 70.79–82.44% utilization. The longest sampled interval continuously below 70% on any card was 197.00 s. The lowest complete rolling hour since TASK-013 monitoring began was 61.93%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 4989.79 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-013_gpu.md).

## Register the training-fold reader comparison and isolating control before transfer · 2026-12-19T16:01:31Z

[FEEDBACK-016](../FEEDBACK/016_address_external_audit_dispatch_task015_before_task014.md) places [TASK-015](../TASKS/015_surprisal_contrastive_causalddx_and_sonly_control.md) immediately after this task and before TASK-014. The current MedGemma ablations, Qwen coefficient checks and 65-file publication continue unchanged. The historical step count, model selection and published results remain locked.

The new study will compare support alone and SFT-read edits on the sealed training fold first. We will record the within-polarity gate, prevalence weights, domain calibrations and both training recipes before using any held-out evidence. Both enhanced policies and the matched support-only controls use the fixed initialization, seed 2027, sequence and 600 updates. Neither SFT nor FiLM is retrained. We will measure drift, volunteered findings and fixed-input decoder effects without assuming the changes help. The known clinical panels are retrospective.

The four new policies join the 12 original policies in the transfer matrix. Raw first answers remain primary for all seven datasets. A separate structured diagnostic is scheduled only for VQA-RAD. There is no cross-department evaluation output or result-based selection for the five added benchmarks. Prior engineering preparation inspected public source metadata, documentation, file schemas and aggregate counts, including modality and option counts from an existing local OmniMedVQA source. We distinguish a prospective evaluation of fixed policies from a claim that no source was ever present or inspected. The two previously scored benchmarks remain retrospective.

Directive SHA-256 14838cbc050ea1cb5d528ce8e3ec156fd22c5111ca61cb974229d6a822b88495. Task SHA-256 34656236b7b60b6f6bfc4f0de69d7c9a0fd9e11460a7b9a501311bac2420e8d4.

## mg4_cvc_nogate_acl_v4 step=600 elapsed=1.555h · 2026-12-19T16:07:26Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.66%, with 17 invalid traces and 1 at the token limit. The ranks generated 9,382,843 tokens. Mean update time was 8.71 seconds. Highest policy allocation was 33.16 GiB. Status COMPLETED. [Details](TASK-013_mg4_ablations.md).

## Start mg4_cvc_nogate_acl_v4 clinical evaluation · 2026-12-19T16:07:38Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-013_mg4_ablations.md).

## Start mg4_cvc_norisk_acl_v4 · 2026-12-19T16:21:36Z

The 70-hour guard registered mg4_cvc_norisk_acl_v4 at 2026-12-19T16:21:34.751348+00:00 with registered training source 26820b43d36cb2bce69da0aedadb86e124ba86f2. The launch revision is daa994e98ed83987e63e9e44beded023e0d9b84d. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25 and flip coefficient 0.25 where enabled. This comparison changes mode, run in the full training command. [Details](TASK-013_mg4_ablations.md).

## Verify first answers for mg4_cvc_nogate_acl_v4 · 2026-12-19T16:21:49Z

MedGemma-4B with CausalDDx without gate and flip produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,509 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-013_mg4_ablations.md).

## Pair clinical outcomes for mg4_cvc_nogate_acl_v4 · 2026-12-19T16:22:28Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 e4ec5764ff357ba7b8d970a2bdbe76cfbc5e4c0f5cf7a4258a0dd5c57226512b. [Details](TASK-013_mg4_ablations.md).

## mg4_cvc_norisk_acl_v4 step=3 elapsed=0.068h · 2026-12-19T16:26:30Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.17%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,535 tokens. Mean update time was 14.91 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING. [Details](TASK-013_mg4_ablations.md).

## Reattach to the live evaluator and verify the next training handoff · 2026-12-19T16:30:55Z

At reconnection the existing eight-rank clinical job had already written 20,894 responses. It finished without relaunch. We verified all 78,302 records across 56 shards, checked the clinical estimates and recorded the 10,000-draw paired comparisons. The ledger now has 98 new rows and 1,758 rows overall. Pair result e4ec5764ff357ba7b8d970a2bdbe76cfbc5e4c0f5cf7a4258a0dd5c57226512b.

The next scheduled MedGemma risk ablation started at 2026-12-19T16:21:34.751348+00:00. Its first three updates passed the independent recovery check dd29b9a2c48f1b5dbe97a13caa9c70b416a24f09dd00e9fc87b3ccfc3e1134a7. The local guarded relay coordinates the remaining controls through the fixed gate checks, including a feedback check before each stage. It will stop for changed guidance. Relay source SHA-256 274c545e3affce59bf3a23f2b66c02851be43d77e679f8a3c6381d5c76caa5c2. The original 70-hour session boundary remains 2026-12-20T15:59:33Z. This was a conversation interruption with continuous server processes.

## Audit eight-card utilization through 2026-12-19T16:49Z · 2026-12-19T16:49:58Z

On all eight cards the latest time-weighted hour spans 64.76–74.22% utilization. The longest sampled interval continuously below 70% on any card was 197.00 s. The lowest complete rolling hour since TASK-013 monitoring began was 61.93%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 4989.79 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-013_gpu.md).

## mg4_cvc_norisk_acl_v4 step=179 elapsed=0.552h · 2026-12-19T16:55:30Z

Verified 179 optimizer updates and 45,824 sampled responses. Mean training accuracy was 75.65%, with 2 invalid traces and 1 at the token limit. The ranks generated 2,921,983 tokens. Mean update time was 9.74 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-013_mg4_ablations.md).

## mg4_cvc_norisk_acl_v4 step=200 elapsed=0.618h · 2026-12-19T16:59:28Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 75.82%, with 2 invalid traces and 1 at the token limit. The ranks generated 3,273,240 tokens. Mean update time was 9.70 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-013_mg4_ablations.md).

## mg4_cvc_norisk_acl_v4 step=385 elapsed=1.103h · 2026-12-19T17:28:39Z

Verified 385 optimizer updates and 98,560 sampled responses. Mean training accuracy was 77.05%, with 5 invalid traces and 3 at the token limit. The ranks generated 6,361,986 tokens. Mean update time was 9.46 seconds. Highest policy allocation was 32.91 GiB. Status RUNNING. [Details](TASK-013_mg4_ablations.md).

## mg4_cvc_norisk_acl_v4 step=400 elapsed=1.150h · 2026-12-19T17:31:30Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.09%, with 5 invalid traces and 3 at the token limit. The ranks generated 6,607,685 tokens. Mean update time was 9.43 seconds. Highest policy allocation was 32.91 GiB. Status RUNNING. [Details](TASK-013_mg4_ablations.md).

## Audit eight-card utilization through 2026-12-19T17:50Z · 2026-12-19T17:50:06Z

On all eight cards the latest time-weighted hour spans 69.46–83.67% utilization. The longest sampled interval continuously below 70% on any card was 197.00 s. The lowest complete rolling hour since TASK-013 monitoring began was 61.93%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 6157.27 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-013_gpu.md).

## mg4_cvc_norisk_acl_v4 step=597 elapsed=1.637h · 2026-12-19T18:00:42Z

Verified 597 optimizer updates and 152,832 sampled responses. Mean training accuracy was 77.99%, with 7 invalid traces and 3 at the token limit. The ranks generated 9,851,447 tokens. Mean update time was 9.18 seconds. Highest policy allocation was 32.91 GiB. Status RUNNING. [Details](TASK-013_mg4_ablations.md).

## mg4_cvc_norisk_acl_v4 step=600 elapsed=1.655h · 2026-12-19T18:01:51Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 77.99%, with 7 invalid traces and 3 at the token limit. The ranks generated 9,900,595 tokens. Mean update time was 9.17 seconds. Highest policy allocation was 32.91 GiB. Status COMPLETED. [Details](TASK-013_mg4_ablations.md).

## Start mg4_cvc_norisk_acl_v4 clinical evaluation · 2026-12-19T18:02:05Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-013_mg4_ablations.md).

## Start q9_cvc_beta050_acl_v4 · 2026-12-19T18:16:06Z

The 70-hour guard registered q9_cvc_beta050_acl_v4 at 2026-12-19T18:16:04.503132+00:00 with registered training source 26820b43d36cb2bce69da0aedadb86e124ba86f2. The launch revision is daa994e98ed83987e63e9e44beded023e0d9b84d. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.5 and flip coefficient 0.25 where enabled. This comparison changes run, step_beta in the full training command. [Details](TASK-013_hyperparam_sensitivity.md).

## Verify first answers for mg4_cvc_norisk_acl_v4 · 2026-12-19T18:16:20Z

MedGemma-4B with CausalDDx without risk produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,313 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-013_mg4_ablations.md).

## Pair clinical outcomes for mg4_cvc_norisk_acl_v4 · 2026-12-19T18:16:51Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 10c8710dec29b8a9bf15d62bc19dba64d6bbfdc1dba5c5f0c3af37038a0ae563. [Details](TASK-013_mg4_ablations.md).

## Bind first responses for ablation · 2026-12-19T18:17:15Z

The ablation analysis covers 8 policies with 395 original structured responses each. Design SHA-256 033dc579ff65a3a9f63ee9e1ebf4bc246e2b9360407b92c029da1dc36fd0ab6d. The checklist mapping was sealed as 2e1c39c8a32d2890af58d04e5a6a64fda5e1945edff8916be2d6128c765d7771. [Details](TASK-013_mg4_ablations.md).

## Estimate symmetric component effects on fixed answers · 2026-12-19T18:17:58Z

This section reports symmetric component effects on 395 fixed lesion queries per policy. We verified 8 registered paired contrasts using 10,000 class-stratified lesion draws and reproduced every estimate in a second CPU pass with a different thread count. We retain the 600-update method at both weights 0.25. The summary SHA-256 is 46eb437067ecee994155cdfed2d95e2c15c8398d0199a87437ec547a13846bcd. [Details](TASK-013_mg4_ablations.md).

## Check image exclusions for the matched MedGemma ablations · 2026-12-19T18:18:55Z

We checked 4 comparisons and 76 paired differences on the registered subsets. The original and screened estimates use fixed structured first answers. No model, threshold or test cohort has changed. [Details](TASK-013_exposure.md).

## Compare matched component effects across the two fitted models · 2026-12-19T18:20:23Z

Across the 52 clinical comparisons, both backbones showed adjusted evidence in the positive direction for 0 comparisons and in the negative direction for 3. The signs differed among 2 comparisons with adjusted evidence in both. Qwen alone met the threshold in 2, MedGemma alone in 11, and neither met it in 34. A test passing on only one model does not establish that its effect differs from the other model. Both models are fixed at one common training seed. [Details](TASK-013_mg4_ablations.md).

## q9_cvc_beta050_acl_v4 step=3 elapsed=0.070h · 2026-12-19T18:21:00Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 80.60%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,404 tokens. Mean update time was 14.97 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING. [Details](TASK-013_hyperparam_sensitivity.md).

## q9_cvc_beta050_acl_v4 step=178 elapsed=0.551h · 2026-12-19T18:49:49Z

Verified 178 optimizer updates and 45,568 sampled responses. Mean training accuracy was 80.33%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,809,687 tokens. Mean update time was 9.81 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-013_hyperparam_sensitivity.md).

## Audit eight-card utilization through 2026-12-19T18:50Z · 2026-12-19T18:50:13Z

On all eight cards the latest time-weighted hour spans 71.30–77.79% utilization. The longest sampled interval continuously below 70% on any card was 197.00 s. The lowest complete rolling hour since TASK-013 monitoring began was 61.93%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 9472.07 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-013_gpu.md).

## q9_cvc_beta050_acl_v4 step=200 elapsed=0.613h · 2026-12-19T18:53:31Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 80.58%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,161,976 tokens. Mean update time was 9.70 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-013_hyperparam_sensitivity.md).

## q9_cvc_beta050_acl_v4 step=392 elapsed=1.095h · 2026-12-19T19:22:31Z

Verified 392 optimizer updates and 100,352 sampled responses. Mean training accuracy was 81.48%, with 5 invalid traces and 0 at the token limit. The ranks generated 6,302,253 tokens. Mean update time was 9.26 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-013_hyperparam_sensitivity.md).

## q9_cvc_beta050_acl_v4 step=400 elapsed=1.123h · 2026-12-19T19:24:10Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 81.48%, with 5 invalid traces and 0 at the token limit. The ranks generated 6,435,220 tokens. Mean update time was 9.25 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-013_hyperparam_sensitivity.md).

## Audit eight-card utilization through 2026-12-19T19:50Z · 2026-12-19T19:50:18Z

On all eight cards the latest time-weighted hour spans 85.38–89.00% utilization. The longest sampled interval continuously below 70% on any card was 197.00 s. The lowest complete rolling hour since TASK-013 monitoring began was 61.93%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 9472.07 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-013_gpu.md).

## q9_cvc_beta050_acl_v4 step=600 elapsed=1.603h · 2026-12-19T19:53:05Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 82.25%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,682,877 tokens. Mean update time was 9.00 seconds. Highest policy allocation was 42.60 GiB. Status COMPLETED. [Details](TASK-013_hyperparam_sensitivity.md).

## Start q9_cvc_beta050_acl_v4 clinical evaluation · 2026-12-19T19:53:19Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-013_hyperparam_sensitivity.md).

## Start q9_cvc_flip050_acl_v4 · 2026-12-19T20:06:44Z

The 70-hour guard registered q9_cvc_flip050_acl_v4 at 2026-12-19T20:06:42.368836+00:00 with registered training source 26820b43d36cb2bce69da0aedadb86e124ba86f2. The launch revision is daa994e98ed83987e63e9e44beded023e0d9b84d. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25 and flip coefficient 0.5 where enabled. This comparison changes lambda_flip, run in the full training command. [Details](TASK-013_hyperparam_sensitivity.md).

## Verify first answers for q9_cvc_beta050_acl_v4 · 2026-12-19T20:06:57Z

Qwen3.5-9B with CausalDDx process weight 0.50 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,638 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-013_hyperparam_sensitivity.md).

## Pair clinical outcomes for q9_cvc_beta050_acl_v4 · 2026-12-19T20:07:38Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 d1e793f6f3d709f344198c466ef6433a22ae09125a1902d76b81ec265e92a174. [Details](TASK-013_hyperparam_sensitivity.md).

## q9_cvc_flip050_acl_v4 step=3 elapsed=0.069h · 2026-12-19T20:11:41Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.25%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,355 tokens. Mean update time was 14.91 seconds. Highest policy allocation was 41.83 GiB. Status RUNNING. [Details](TASK-013_hyperparam_sensitivity.md).

## q9_cvc_flip050_acl_v4 step=172 elapsed=0.551h · 2026-12-19T20:40:27Z

Verified 172 optimizer updates and 44,032 sampled responses. Mean training accuracy was 80.50%, with 0 invalid traces and 0 at the token limit. The ranks generated 2,709,128 tokens. Mean update time was 10.18 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-013_hyperparam_sensitivity.md).

## q9_cvc_flip050_acl_v4 step=200 elapsed=0.632h · 2026-12-19T20:45:18Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 80.78%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,156,408 tokens. Mean update time was 10.06 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-013_hyperparam_sensitivity.md).

## Audit eight-card utilization through 2026-12-19T20:50Z · 2026-12-19T20:50:23Z

On all eight cards the latest time-weighted hour spans 77.31–82.97% utilization. The longest sampled interval continuously below 70% on any card was 197.00 s. The lowest complete rolling hour since TASK-013 monitoring began was 61.93%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 9472.07 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-013_gpu.md).

## q9_cvc_flip050_acl_v4 step=385 elapsed=1.114h · 2026-12-19T21:14:14Z

Verified 385 optimizer updates and 98,560 sampled responses. Mean training accuracy was 81.59%, with 5 invalid traces and 0 at the token limit. The ranks generated 6,171,566 tokens. Mean update time was 9.65 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-013_hyperparam_sensitivity.md).

## q9_cvc_flip050_acl_v4 step=400 elapsed=1.160h · 2026-12-19T21:17:02Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 81.63%, with 5 invalid traces and 0 at the token limit. The ranks generated 6,416,751 tokens. Mean update time was 9.63 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-013_hyperparam_sensitivity.md).

## q9_cvc_flip050_acl_v4 step=592 elapsed=1.643h · 2026-12-19T21:46:03Z

Verified 592 optimizer updates and 151,552 sampled responses. Mean training accuracy was 82.31%, with 8 invalid traces and 0 at the token limit. The ranks generated 9,490,637 tokens. Mean update time was 9.39 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-013_hyperparam_sensitivity.md).

## q9_cvc_flip050_acl_v4 step=600 elapsed=1.670h · 2026-12-19T21:47:48Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 82.37%, with 8 invalid traces and 0 at the token limit. The ranks generated 9,614,941 tokens. Mean update time was 9.38 seconds. Highest policy allocation was 42.23 GiB. Status COMPLETED. [Details](TASK-013_hyperparam_sensitivity.md).

## Start q9_cvc_flip050_acl_v4 clinical evaluation · 2026-12-19T21:48:02Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-013_hyperparam_sensitivity.md).

## Audit eight-card utilization through 2026-12-19T21:50Z · 2026-12-19T21:50:29Z

On all eight cards the latest time-weighted hour spans 80.59–86.54% utilization. The longest sampled interval continuously below 70% on any card was 197.00 s. The lowest complete rolling hour since TASK-013 monitoring began was 61.93%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 9472.07 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-013_gpu.md).

## Verify first answers for q9_cvc_flip050_acl_v4 · 2026-12-19T22:01:24Z

Qwen3.5-9B with CausalDDx flip weight 0.50 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,301 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-013_hyperparam_sensitivity.md).

## Pair clinical outcomes for q9_cvc_flip050_acl_v4 · 2026-12-19T22:02:04Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 12d85a73303b56d387ff91c515ef43e186dc23829b51baadbfb59aa201a44b6d. [Details](TASK-013_hyperparam_sensitivity.md).

## Bind first responses for weights · 2026-12-19T22:02:26Z

The weights analysis covers 5 policies with 395 original structured responses each. Design SHA-256 17f3ddf074034a9484e03c574c23d548bb5c2c74694e2246273ac0d73f561872. The checklist mapping was sealed as 106c8bc50deb7520b2027dcbfe8fa2c4bc1ee4995bcf777b4aef8fff84adfe4d. [Details](TASK-013_hyperparam_sensitivity.md).

## Measure weights text interventions · 2026-12-19T22:02:45Z

Eight rank workers are processing 1,185 original responses under the 70-hour guard d7_t013_faith_weights_text. The preselected design is 17f3ddf074034a9484e03c574c23d548bb5c2c74694e2246273ac0d73f561872. Each rank checks the source, policy identity, and prompt token count before continuing. All earlier records remain frozen. [Details](TASK-013_hyperparam_sensitivity.md).

## Verify weights text commitments · 2026-12-19T22:06:01Z

All 24 shards matched the source observations and planned edits. The SHA-256 receipt is 6a84354df2dcce1f73d24d807a5b367e448a8f925d1f32b905acfd6ee8c85af2. Each case remains in the archive, including those without eligible edits. [Details](TASK-013_hyperparam_sensitivity.md).

## Estimate weight sensitivity on fixed answers · 2026-12-19T22:06:44Z

This section reports weight sensitivity on 395 fixed lesion queries per policy. We verified 4 registered paired contrasts using 10,000 class-stratified lesion draws and reproduced every estimate in a second CPU pass with a different thread count. We retain the 600-update method at both weights 0.25. The summary SHA-256 is a78f2f2eb405b535e500fb4751dd39c7d7e285397eb962a906814cae16697b76. [Details](TASK-013_hyperparam_sensitivity.md).

## Bind first responses for horizon · 2026-12-19T22:07:08Z

The horizon analysis covers 12 policies with 395 original structured responses each. Design SHA-256 ceedbfac6a78b601bf14a50f0db12cefdcb18a1ea6322f5f39709c4eb6015d39. The horizon supplement adds text interventions only. [Details](TASK-013_horizon.md).

## Measure horizon text interventions · 2026-12-19T22:07:28Z

Eight rank workers are processing 1,580 original responses under the 70-hour guard d7_t013_faith_horizon_text. The preselected design is ceedbfac6a78b601bf14a50f0db12cefdcb18a1ea6322f5f39709c4eb6015d39. Each rank checks the source, policy identity, and prompt token count before continuing. All earlier records remain frozen. [Details](TASK-013_horizon.md).

## Verify horizon text commitments · 2026-12-19T22:10:33Z

All 32 shards matched the source observations and planned edits. The SHA-256 receipt is 159b5c2e3333535f939d3d1d608644561b06aaedcf548bdbb53d0f4ab6de568e. Each case remains in the archive, including those without eligible edits. [Details](TASK-013_horizon.md).

## Estimate observed training horizons on fixed answers · 2026-12-19T22:11:23Z

This section reports observed training horizons on 395 fixed lesion queries per policy. We verified 14 registered paired contrasts using 10,000 class-stratified lesion draws and reproduced every estimate in a second CPU pass with a different thread count. We retain the 600-update method at both weights 0.25. The summary SHA-256 is 9b5fedde71d21f1254ee0e2f1b1fba29bc18635b75048b14bf1e45f81aa86a96. [Details](TASK-013_horizon.md).

## Check image exclusions for both fixed Qwen weight variations · 2026-12-19T22:12:18Z

We checked 4 comparisons and 76 paired differences on the registered subsets. The original and screened estimates use fixed structured first answers. No model, threshold or test cohort has changed. [Details](TASK-013_exposure.md).

## Reconcile initial draws for all seven controls · 2026-12-19T22:12:50Z

All seven comparisons used their registered SFT snapshot in both initial batches. We verified 64 ordered training prompts and 512 response slots for each comparison. The same full-policy stream is reused within each backbone. [Details](TASK-013_initial_draws.md).

## Reconcile clipping thresholds and finite optimizer states across all seven controls · 2026-12-19T22:14:32Z

The complete check includes all 4,200 updates in training order. All seven policies saw the same prompt group at step 208. Each run retained its own sampled responses. We rechecked 84 ZeRO-2 shards at steps 200, 400 and 600. Every shard recorded a global clipping threshold of 1.0 and a matching optimizer step. The step 200 receipt for the MedGemma ablation without flip reward matched the earlier check. [Details](TASK-013_optimization.md).

## Verify both directional gate channels on the frozen grids · 2026-12-19T22:15:26Z

All 5,530 Derm7pt questions reproduced the archived attention and the normalized token displacements in each direction. We also checked every gate in the existing 25,148 VGMED records. Directional maps sum to one over the original set of image tokens per query. The three display questions are fixed by the prior hash rule. No new score was added. Gate receipt SHA-256 322a25d50f4e4f00b5954a164b0702a7d8b07d1c7243b794c6bc7e255dd46325. [Details](TASK-013_visual_replay.md).

## Audit eight-card utilization through 2026-12-19T22:15Z · 2026-12-19T22:17:31Z

On all eight cards the latest time-weighted hour spans 66.50–69.16% utilization. The longest sampled interval continuously below 70% on any card was 322.50 s. The lowest complete rolling hour since TASK-013 monitoring began was 61.93%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 9472.07 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-013_gpu.md).

## Reconcile control training and evaluation costs · 2026-12-19T22:17:46Z

The 20 verified eight-card jobs used 97.506 GPU-hours including 0.0 wall seconds from earlier attempts. At least 100.000% of each job was sampled on each device. The guard intervals include model loading and shutdown. There were 1007.7 wall seconds between the first launch and last exit outside those intervals. [Details](TASK-013_compute.md).

## Seal the complete local paper release · 2026-12-19T22:20:56Z

We regenerated 65 files from 38 SHA-256 commitments and confirmed 3,193 printed values. The maximum absolute difference at the registered precision is **0.00**. There were zero excluded labels, zero missing values in print and zero cropped words. The release manifest SHA-256 is 344dc0aa94dc6421ceffcfc2cb5b70f64fd0ace73dce491e9b69d6421a9357ba. [Details](TASK-013_camera_ready_v2_manifest.md).

## Close the seven controls and the consolidated publication · 2026-12-19T22:22:11Z

The seven preregistered comparisons completed 4,200 updates with 1,075,200 sampled training responses and 548,114 clinical first responses. The two primary policies remain at 600 updates, with process and flip weights of 0.25. The supervised comparison, component studies and weight changes are diagnostics. We made no test-driven changes to the policies or decoding rules.

### Clinical contrasts

Each entry shows left minus right in percentage points with its pointwise 95% interval from 10,000 paired draws. The table uses the structured first response. Invalid answers remain in the denominator. These comparisons reflect case sampling at a single training seed. They do not estimate training-seed uncertainty. The separate [supervised analysis](TASK-013_steplabel_control.md) covers the 26 registered clinical endpoints on both backbones. With two-sided paired exchanges and Holm adjustment at 0.05, 3 comparisons favored the full policy and 4 favored the supervised control. This supplementary check assumes exchangeability of the fixed response vectors within sampling units. All confidence intervals here are pointwise.

| Family | Left | Right | Derm7pt BAcc | Melanoma sensitivity | Checklist positive F1 | Checklist specificity | DDI BAcc |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Step-Label-GRPO | CausalDDx | -1.98 [-5.07, +1.33] | +0.99 [+0.00, +2.97] | +2.46 [-0.34, +5.37] | -4.31 [-5.47, -3.20] | -2.58 [-5.48, +0.36] |
| Qwen3.5-9B | Step-Label-GRPO | Outcome-GRPO | +1.56 [-1.52, +4.96] | +2.97 [-0.99, +7.92] | -1.76 [-3.77, +0.24] | -0.10 [-0.92, +0.74] | -2.48 [-4.43, -0.70] |
| MedGemma-4B | Step-Label-GRPO | CausalDDx | +1.83 [-3.76, +7.36] | -12.87 [-19.80, -6.93] | -6.29 [-8.54, -4.04] | +2.08 [+1.30, +2.90] | -0.53 [-3.80, +2.77] |
| MedGemma-4B | Step-Label-GRPO | Outcome-GRPO | +6.09 [+1.73, +11.02] | -7.92 [-13.86, -2.97] | -8.16 [-10.78, -5.67] | +3.53 [+2.62, +4.53] | +1.69 [-0.46, +3.88] |
| MedGemma-4B | CausalDDx | w/o Causal Flip | -2.95 [-7.36, +0.96] | +6.93 [+1.98, +12.87] | +5.38 [+3.04, +7.91] | -2.27 [-3.18, -1.42] | +0.34 [-2.68, +3.33] |
| MedGemma-4B | CausalDDx | w/o Faithfulness Gating and Causal Flip | +4.70 [+1.32, +8.72] | +2.97 [-0.99, +7.92] | -1.57 [-3.15, -0.09] | +0.34 [-0.25, +0.96] | +1.51 [-1.15, +4.14] |
| MedGemma-4B | w/o Causal Flip | w/o Faithfulness Gating and Causal Flip | +7.66 [+2.99, +12.61] | -3.96 [-9.90, +1.98] | -6.95 [-9.70, -4.46] | +2.61 [+1.84, +3.43] | +1.17 [-1.56, +3.99] |
| MedGemma-4B | CausalDDx | w/o Clinical Risk Penalty | +4.90 [-1.37, +11.65] | +11.88 [+5.94, +18.81] | +4.00 [+1.83, +6.33] | -1.45 [-2.12, -0.83] | -1.74 [-4.07, +0.55] |
| Qwen3.5-9B | Process weight 0.50 | CausalDDx | -1.59 [-5.18, +2.39] | -0.99 [-4.98, +2.97] | -2.64 [-4.52, -0.83] | +1.98 [+1.38, +2.65] | +1.05 [-0.92, +2.97] |
| Qwen3.5-9B | Outcome-GRPO | CausalDDx | -3.53 [-6.50, -0.73] | -1.98 [-5.94, +1.98] | +4.22 [+1.97, +6.70] | -4.21 [-5.24, -3.21] | -0.10 [-3.01, +2.77] |
| Qwen3.5-9B | Flip weight 0.50 | CausalDDx | +1.70 [-2.88, +6.64] | -1.98 [-4.95, +0.00] | -3.51 [-5.11, -1.93] | +0.87 [+0.30, +1.47] | -1.65 [-4.04, +0.86] |
| Qwen3.5-9B | w/o Causal Flip | CausalDDx | -2.41 [-5.00, +0.00] | +0.00 [+0.00, +0.00] | -0.88 [-2.09, +0.34] | -0.39 [-0.84, +0.05] | +0.14 [-1.53, +1.90] |

All seven panels, subgroup counts, raw prompts, conditional retries and paired intervals appear in [Step-Label-GRPO](TASK-013_steplabel_control.md), [MedGemma ablations](TASK-013_mg4_ablations.md) and [Qwen weight sensitivity](TASK-013_hyperparam_sensitivity.md). The difference between the two no-flip variants isolates the gate conditional on disabling the flip term. Comparing the full policy against Outcome-GRPO changes several components together. The zero point for the process weight is therefore contextual. The zero point for the flip weight disables that reward.

The [component analysis](TASK-013_mg4_ablations.md) pairs all eight fitted policies on the same cases for four contrasts across 13 endpoints. After correcting the 104 within-backbone tests together, 0 of 52 comparisons supported the positive direction in both models, 3 supported the negative direction in both, and 2 supported opposite directions. Another 13 met the threshold on one backbone only. The remaining 34 met it on neither. The differences between backbones have separate descriptive intervals. Absence of evidence on one backbone does not show an interaction.

### Statements and interventions

| Family | Left | Right | All claims | Shared n | Shared precision | Inversion n / flip | Visual n / gap |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Step-Label-GRPO | CausalDDx | -4.89 [-7.00, -2.78] | 790 | -0.38 [-2.53, +1.90] | 395 / -28.10 [-32.91, -23.29] | 293 / -5.48 [-8.28, -2.78] |
| Qwen3.5-9B | Step-Label-GRPO | Outcome-GRPO | +2.62 [+0.17, +5.15] | 663 | -0.30 [-2.11, +1.51] | 395 / -1.77 [-5.06, +1.77] | 290 / -1.95 [-4.46, +0.49] |
| MedGemma-4B | Step-Label-GRPO | CausalDDx | -1.90 [-3.83, +0.07] | 789 | -0.13 [-1.01, +0.63] | 395 / +1.01 [-4.05, +6.33] | 259 / -6.01 [-9.43, -2.74] |
| MedGemma-4B | Step-Label-GRPO | Outcome-GRPO | +3.97 [+1.86, +6.08] | 719 | +1.53 [+0.14, +3.03] | 395 / +0.25 [-4.05, +4.56] | 261 / +3.43 [-0.08, +6.89] |
| MedGemma-4B | CausalDDx | w/o Causal Flip | +2.16 [+0.50, +3.82] | 1034 | +0.87 [-0.58, +2.36] | — | — |
| MedGemma-4B | CausalDDx | w/o Faithfulness Gating and Causal Flip | -3.41 [-4.99, -1.84] | 799 | -0.38 [-1.24, +0.38] | — | — |
| MedGemma-4B | w/o Causal Flip | w/o Faithfulness Gating and Causal Flip | -5.57 [-7.32, -3.85] | 799 | +0.00 [-0.99, +1.00] | — | — |
| MedGemma-4B | CausalDDx | w/o Clinical Risk Penalty | +2.10 [+0.62, +3.61] | 1033 | +1.06 [-0.29, +2.40] | — | — |
| Qwen3.5-9B | Process weight 0.50 | CausalDDx | +2.68 [+1.30, +4.10] | 910 | +0.00 [-0.78, +0.78] | 395 / -8.35 [-12.15, -4.81] | — |
| Qwen3.5-9B | Outcome-GRPO | CausalDDx | -7.51 [-9.96, -5.15] | 669 | -1.20 [-3.50, +1.07] | 395 / -26.33 [-31.39, -21.27] | — |
| Qwen3.5-9B | Flip weight 0.50 | CausalDDx | +0.17 [-0.51, +0.93] | 1185 | +0.17 [-0.51, +0.93] | 395 / +3.80 [+0.51, +7.09] | — |
| Qwen3.5-9B | w/o Causal Flip | CausalDDx | -0.08 [-0.68, +0.51] | 1185 | -0.08 [-0.68, +0.51] | 395 / -1.52 [-4.30, +1.27] | — |

All-claim precision weights the statements each policy actually makes. Shared precision restricts both policies to the same lesion and concept pairs. The tested cases and claims depend on model output. Inversion flip measures sensitivity to changing a stated polarity. The visual gap compares cited and placebo interventions using the frozen external editor. Larger sensitivity does not establish that an explanation is true. Each intervention cell gives its paired case count and effect. A dash indicates an unmeasured or undefined comparison. Only the supervised contrasts include visual interventions in this block. The weight contrasts include text interventions. The three component controls contribute atomic and shared claim comparisons. The initial local summary stopped on an unmeasured visual field. This report follows the registered measurement sets and retains the signed estimates and published tables unchanged. The [horizon study](TASK-013_horizon.md) also reports 1,200-step checkpoints to separate early and late changes.

The [input overlap sensitivity](TASK-013_exposure.md) applies the frozen image review to the 12 registered comparisons and two historical comparisons. Its 266 paired intervals reuse the same responses and partly overlapping cases. The earlier review includes images removed from later training pools. It cannot establish patient independence. The official comparisons retain the full panels.

### Supervision and training checks

| Family | Aligned | Agree | Contradict | Unknown | Repeat | Explicit trigger | Mean trigger | Only explicit | Only mean |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | 242950 | 109124 | 5987 | 127816 | 23 | 312 | 43 | 276 | 7 |
| MedGemma-4B | 251597 | 102188 | 12740 | 136589 | 80 | 916 | 237 | 692 | 13 |

The [training support replay](TASK-013_steplabel_control.md) matched 19,200 prompt visits per policy. Derm1M accounts for half of those visits and lies outside the three-source binary label table. Additional nonzero step scores on such cases do not establish factual correctness. The last four columns count positive advantages attenuated under either rule on the same sampled supervised traces. The explicit rule uses any annotated contradiction, including repeated mentions. The mean rule is a replay using label scores. Its counts cannot recover how a separately trained policy would behave. The supervised comparison also omits the learned editor and causal flip reward. Under the registered group size, scaling and attenuation, a contradictory first mention in the supervised stream always receives a negative sum of its local term and the terminal contribution. This algebraic check concerns an isolated claim before clipping. It does not determine training gradients or clinical effects. The [faithfulness protocol](TASK-013_faith_protocol.md) specifies intervention eligibility and paired units. The [clinical protocol](TASK-013_clinical_protocol.md) covers parsing and resampling.

| Family | Control | Invalid training responses | Snapshots | Clinical intervals | Adapter SHA-256 |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Step-Label-GRPO | 5 | 4 | 144 | c04272f65857d128f47927f0d4cf9e185ca853801accdaf672cc8212ef99e4d0 |
| MedGemma-4B | Step-Label-GRPO | 8 | 4 | 144 | f3eef2831968991eafa6fe6312cbb1b3a11c8d14ea8f9d9707970b490d105d4a |
| MedGemma-4B | w/o Causal Flip | 18 | 6 | 72 | 6fc64416e28e7cc6987529d137aa548711204dc6c0f11f174e06926e4ab8b2d3 |
| MedGemma-4B | w/o Faithfulness Gating and Causal Flip | 17 | 5 | 144 | 298caf7e284ec64ffc4efd94f33b6d03222b17a55eec366e5c9213ac23d650b3 |
| MedGemma-4B | w/o Clinical Risk Penalty | 7 | 7 | 72 | 0d8098923315ea033c8e08809110507b6228b610e7819543689a94888dbb552d |
| Qwen3.5-9B | Process weight 0.50 | 7 | 6 | 144 | 60fb3ff46f1bfef2cc79250fa464e2bc4d9b38f5dfecb057799c14be99ce7a63 |
| Qwen3.5-9B | Flip weight 0.50 | 8 | 7 | 144 | 089db36e5e50fc781f05d622ce61bbc07d1394c22ae01235233c159672d485ac |

For the [paired comparison of the two question types](TASK-013_steplabel_control.md), we held the lesion and finding fixed. A position enters only if both diagnostic explanations state its polarity without contradiction. Sensitivity and specificity refer to the annotated findings in that selected set. Each difference is Step-Label minus CausalDDx in percentage points.

| Family | Outcome | Positions | Claims in explanations | Direct questions |
| --- | --- | ---: | ---: | ---: |
| Qwen | Accuracy | 790 | -0.38 [-2.53, +1.90] | -1.27 [-3.54, +0.89] |
| Qwen | Sensitivity | 168 | +19.64 [+13.16, +26.42] | +18.45 [+11.95, +25.16] |
| Qwen | Specificity | 622 | -5.79 [-7.74, -3.83] | -6.59 [-8.62, -4.63] |
| MedGemma | Accuracy | 789 | -0.13 [-1.01, +0.63] | -0.38 [-1.39, +0.63] |
| MedGemma | Sensitivity | 104 | -4.81 [-10.17, +0.00] | -9.62 [-15.84, -4.42] |
| MedGemma | Specificity | 685 | +0.58 [+0.14, +1.19] | +1.02 [+0.30, +1.78] |

The sensitivity contrast on direct questions has opposite signs across the two backbones. Within Qwen, 55 of the 58 additional supported claims under the full method come from the two distinct sets of exclusive mentions. These sets differ in prevalence. Within MedGemma the full method has 143 unmapped signed claims and fewer supported claims in total. Precision alone does not account for coverage.

The [supplementary input crossover](TASK-013_reciprocal.md) compares the supervised policy with the full and outcome-only adapters on identical visual tensors. Its 14 cells separate decoder response from citation and edit choice, conditional on these frozen policies. The retrospective comparisons retain the primary estimates and have no role in model selection.

The [gradient check](TASK-013_optimization.md) includes the update 208 excursion in the MedGemma run without flip reward. All reported global norms are before clipping. We verified the saved threshold and the finite optimizer state on 84 partitions across the seven controls. A five-snapshot check around the excursion included the additional saves at 187 and 396. All steps remain in the analysis.

The [snapshot-zero check](TASK-013_initial_draws.md) compares responses from the same SFT initialization. Identical schedules and configured seeds do not guarantee identical samples. Every terminal policy matched the reconstructed master weights. We checked each recorded snapshot, including optimizer shards, random states and pending rollout queues at intermediate saves. Training used order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5 and plan 4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be. The [compute audit](TASK-013_compute.md) reconciled 97.506 GPU-hours across 20 guarded jobs including one reciprocal inference pass. The [utilization report](TASK-013_gpu.md) retains card-level measurements during work and transitions.

### Independent review and historical selection

The [audit reply](TASK-013_external_audit_response.md) rechecks all 137,520 assertions and 391,510 structured first answers. Across the three Qwen training pairs, full minus Outcome changes occurrence precision by +8.83 [+6.24, +11.39] points, the fraction of all reference positives correctly stated by -19.74 [-22.94, -16.67] and the corresponding negative fraction by +11.75 [+10.28, +13.27]. These intervals include case and matched stream resampling. Omitted criteria are listed separately from explicit negative statements. The sign pattern for coverage reverses on the single MedGemma pair. The unedited support component has the higher pooled AUC point estimate on all four main verification panels on both backbones. This comparison holds the generated scores fixed and cannot estimate the training contribution of editing.

The new contrasts do not change the primary configuration or existing threshold rules. Prior results informed the choice among earlier methods, the emphasis on one training seed and retention of the training horizon. Comparisons on those previously examined panels are retrospective and do not establish prospective clinical benefit.

The [isolated CPU replay](TASK-013_cpu_reproduction.md) validates the source in a fresh Git archive and an independent environment with 57 pinned packages. It passes 1,379 tests without private data and all 1,381 with the eleven authorized training files. These tests cover implementation behavior. Clinical reproduction also requires the model and dataset assets.

The [matched cost reconstruction](TASK-013_policy_budget.md) counts 159.719 GPU hours across 35 historical jobs. An interrupted evaluation has a separate upper envelope. The 16-draw test job with verification took 3.048 times the sampling reservation on Qwen and 3.035 times on MedGemma. The paired accuracy intervals for verification against same-policy majority voting include zero at all five budgets in each of the four comparisons. This accounting overlaps prior summaries and the supervised controls. It must remain separate from the current task total.

### Publication and ledger

The [release manifest](TASK-013_camera_ready_v2_manifest.md) covers 65 local files with 14 tables, six equations and five figures. We verified 3,193 printed measurements with zero differences at the requested precision. The [visual replay](TASK-013_visual_replay.md) checks the spatial examples. The earlier publication remains byte-identical in its separate archive. The combined document has 20 pages and SHA-256 f7f3f87bb3670ade91a53b1eee3f87bd3e1aacb66d09dda55ca6713de366a9f6. No raw photographs, weights or rendered files were sent to either Git repository.

We replayed all 168 clinical rows and nine observation-continuation diagnostics. The previous 1,660 rows are unchanged. The ledger now contains 1,837 rows with SHA-256 caf3f2b07b858f25ad270a543b31cbe4f46977c42d4f801a70ec716de7e731ff. The completion record signs 194 guards, 56 files and 17 supporting reports. Receipt 512d582689656a17a73f4ef67f666dfa1d665cd21cb0ef1ff39622aac8247dd5. Source revision daa994e98ed83987e63e9e44beded023e0d9b84d.

Under [FEEDBACK-016](../FEEDBACK/016_address_external_audit_dispatch_task015_before_task014.md), the next study compares a training-fold SFT reader and contrastive reward against a matched support-only control before cross-department transfer. The four new policies will join the original twelve in a separate evaluation. All sealed tables, policies and operating points remain fixed.
