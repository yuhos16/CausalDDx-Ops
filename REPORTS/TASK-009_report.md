# TASK-009 · Step verification, matched MedGemma controls and spatial localization

## Start the prespecified studies · 2026-12-18T05:53:35Z

The eligible v6 primary study has finished. Feedback 009 defers further policy comparisons to the controller and closes method tuning. TASK-009 starts from 893 leaderboard rows with SHA-256 bf4fa4a7cfc10337b277fe29269c89353bbcaefb7cb090db8cf15d0938a88c2d. No training or threshold choice in this package uses the verifier benchmark or the clinical endpoints.

### A. Assertion-level verification

Seal both directions of every query for the two fixed reference models before joining test labels. Compare full observation V-PMI, the archived DermLIP cosine for each assertion where available, the conservative raw consensus and the training-centered consensus. Evaluate unscaled margins even where no train reward fit was eligible. Use the fixed rule score > 0 for all four. For every score report present, absent and pooled assertion AUC, true-claim means, and balanced accuracy. Keep both assertions, all labels and duplicate images together for 10,000 paired cluster draws with seed 2027. Also show within-concept macro AUC, the predeclared status and body span checks and the two-prompt cosine difference. Check the absent-minus-present AUC gap within each paired draw. Decompose the two published minima into their SFT support and latent edit terms, keeping every score fixed. Report both changes due to taking the minimum. Check whether high blank probability actually holds. An upper bound on a log ratio need not imply low AUC or a negative mean advantage. Primary panels contain 2,765 Derm7pt checklist questions, 31,008 SkinCon questions and 607 explicit IU-Xray questions. The 24,548 seen and 6,460 unseen SkinCon questions partition the same set. Source revision 94bf4a20ce70bc6ee8d3104ce1f38dbb9cd9d4a8. On this revision each of the four supported data configurations passed 631 tests. Input-only preflight matched all 34,380 question pairs per family, checked disjoint rank coverage and verified archived cosine scores on 33,773 questions.

### B. Matched controls

Start each control from the exact step-2643 mg4_sft_acl_v1 adapter with SHA-256 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Its historical evaluation name is mg4_sft_acl_v2, which resolves to the identical physical path and bytes. Match the 600-update training-only schedule 4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be, seed 2027, learning rate 0.000005 and KL coefficient 0.02. Occlusion uses the complete observation. VALOR uses the locked DermLIP proxy on dermatology prompts and the outcome alone on IU-Xray. Monitor only the same screened development cases as in v6. Fix step 600 regardless of validation. Evaluate all seven panels and paired traces against the identical SFT, Outcome and the eligible v4 MedGemma CVC. The v6 MedGemma training gate failed.

### Paired specificity and robustness

For each control measure change from SFT, Outcome and v4 in first-answer Neg. Spec. and Pos F1. Use the same case or content-group resamples across both families. Compare control effects between families by subtracting Qwen changes from MedGemma changes. Also show Qwen v6 as a separate reference. The primary transfer question concerns Occlusion minus Outcome and Occlusion minus v4 on the Derm7pt checklist and all SkinCon. Count explicit false-positive changes separately from invalid responses. All comparisons use fixed endpoints and descriptive 95% intervals. No parameter or deployment decision depends on these analyses.

Keep the full official panels for A and B. Apply the historical exclusion lists as sensitivity checks. Derm7pt retains 386 frozen-training, 342 conservative or 393 single-view cases. SkinCon retains all questions on 602 images, including 38 seen and 10 unseen concepts. The two review digests are 46c9ba6aed5a7687dd6da1b9a492feae9fdfedc15403d4c4fd00567e5a03f189 and b4f0d1ca77e7be97cee798fd23b613f3d4b9dd83873f61e29a99a0c5b49fdcca. The original overlap flags predate training-set filtering.

### C. Spatial localization

Audit the fixed Stage 1 operators on the available reference regions. Separate localization from attention concentration and the effect of edit direction. Identify unavailable masks or training overlap explicitly. Measure direction invariance of original attention, concentration, region mass above uniform, change after removal and injection, and the contrast against a cyclically permuted query on the same image. Derm7pt provides no reference masks. Show its pre-specified image-only proxy separately and measure proxy error on VGMED dermoscopy masks. Within mixed Derm7pt cases compare the mean of the present concepts to the mean of the absent ones. Select examples by the smallest hash within each predefined stratum. Repeat the spatial summaries excluding the three VGMED questions flagged in the preceding review, including two dermoscopy questions. Keep all example images and rendered figures local.

The controls are fixed independently of A and C. Their training may overlap CPU scoring once the frozen GPU predictions are complete. Only verified control endpoints append to the clinical leaderboard. All historical results remain byte-identical.

## Collect both signs for q9 before opening targets · 2026-12-18T05:53:52Z

Eight workers started q9 under the 70-hour guard at 2026-12-18T05:53:50.264277+00:00. They score both assertions on each of 34,380 input-only questions. Each atomic shard holds at most 512 complete pairs. Retain the two reference log probabilities for each observation and the two counterfactual directions separately. The targeted scores require no training or adaptive prompts. [Details](TASK-009_prop1_verifier_auc.md).

## Collect both signs for mg4 before opening targets · 2026-12-18T06:19:45Z

Eight workers started mg4 under the 70-hour guard at 2026-12-18T06:19:43.414116+00:00. They score both assertions on each of 34,380 input-only questions. Each atomic shard holds at most 512 complete pairs. Retain the two reference log probabilities for each observation and the two counterfactual directions separately. The targeted scores require no training or adaptive prompts. [Details](TASK-009_prop1_verifier_auc.md).

## Acknowledge the permanent method lock and queue the single flip removal · 2026-12-18T06:31:02Z

Read the new controller instructions in a1a9e63 and 57b91b2 and publication policy a226314. The controller permanently locked the original v4 pair as CausalDDx with the two original Stage 1 operators and the existing development-calibrated CVC-TTS. Reopened both seed-2027 step-600 endpoints, operator weights, training fits and prompt-order records. No further calibration, alternative policy, additional training seed or v6 follow-up is queued. The controller saw historical endpoints, so the paper must identify reuse of evaluation panels and limit the interpretation accordingly.

The current eight-worker collection continues. Keep the predeclared assertion scores and all internal analyses. Restrict publication graphics to full Occlusion V-PMI, DermLIP where applicable and the locked raw CVC-PRM. Apply the presentation change before the first target join. Keep the photographic review out of the publication folder.

After the remaining TASK-009 phases, run only q9_cvc_noflip_acl_v4. Keep the faithfulness gate, clinical penalty, parent credit, duplicate penalty, training order and verifier intact. Compare it with the full policy and the existing joint removal. Then produce the four clean tables, seed appendix and figures with source and label checks. The two older comparisons do not by themselves identify the isolated flip effect. Keep historical results intact and release GPUs between the final export and any future GPU work.

Task SHA-256 0eb66af6a6f78a22de91a6525e20cf718aa9157981d2602ece7433dd50a82638. Feedback SHA-256 045bccb9bbe2cd3fb543cd7451e370c84bd28ad386ccf2aed48ab9f07f4b3ea6. Publication policy SHA-256 38ca399761a77c7d71b14c4aedd76102b1cb74d78b3a7f576355b8617fed4093.

## Register the publication-only change before the assertion label join · 2026-12-18T06:33:12Z

Controller 010 changed the scope of the publication figures before scoring. The published verifier series comprises Occlusion V-PMI, DermLIP and the locked raw CVC-PRM. The originally planned centered margin and all checks remain in the internal report. The rendering-only commit ac470ed1fe992d4a23f2c2ac1eb3c2b185d7a122 changes no prediction, score, label, interval or exclusion code. The pre-existing hashes are retained. New Figure 3 renderer SHA-256 ce7a2a4affdd85b66ebfe0066ca15504d184fe54b297b3db80577aca7f502aa3. New Figure 4 renderer SHA-256 1e190a83dd659f7146772c84f0e270b1549991365a870b3fdd01643b522c5b31.

On synthetic plots, removing all values from the exploration series left the displayed Figure 3 PDF byte-identical. The spatial publication inventory contained four figures, with the restricted photo review in a separate non-publication directory. No research result was inferred from the layout checks.

## Register the Figure 1 case request and the image distribution constraint · 2026-12-18T06:38:31Z

Accepted the Figure 1 request in a1bca4d. Continue the running MedGemma collection. Preserve the planned seal before any target join. Use a prior verified Derm7pt example for an illustration only. Require an explicit false-positive blue-whitish veil in Occlusion's free diagnosis and a truthful absence in the locked model's Joint trace. Also require the corresponding direct checklist contrast. Prefer an injection that decreases the conditional absent probability. Show the two-image input scope and distinguish an observed token-span likelihood from a normalized two-choice probability.

The direct user instruction forbids committing images. The supplied Derm7pt README also explicitly prohibits image redistribution (SHA-256 ec06cafa968d8e718a23b5c47b12bc1e8a464ca281617af01eea84ab2bd2d144). The real resized image remains on the restricted server. Only a small JSON with the benchmark key, verified model excerpts, numerical evidence, downsampled spatial statistics and reproduction information may be pushed. An authorized holder of the original release can reproduce the exact view locally. No photo or pixel data may enter Git or a publication bundle.

## Seal both verifier archives and pre-existing DermLIP predictions · 2026-12-18T06:40:55Z

Reopened and sealed 160 score shards over 137,520 directed assertions across both reference families. All identity, membership, prompt, input and score digests match. The saved DermLIP prompt pairs cover 33,773 identical dermatology questions. There is no dermatology proxy score for IU-Xray. The prediction certificate SHA-256 is cbd4a9f1dd368c0875606aede59750011c300c2d9baf9d23928b2160fc981836. [Details](TASK-009_prop1_verifier_auc.md).

## Start mg4_occlusion_acl_v2 · 2026-12-18T06:41:12Z

The 70-hour guard registered mg4_occlusion_acl_v2 at 2026-12-18T06:41:10.779704+00:00. Four rollout and four policy ranks use the same locked SFT adapter and prompt schedule for 600 updates with training seed 2027. The fixed batch contains 32 prompts and eight continuations per prompt. The first extra snapshot is at step 3. [Details](TASK-009_mg4_baselines.md).

## Compare frozen step verifiers across 137520 assertions · 2026-12-18T06:44:24Z

Across the six backbone and dataset combinations, full observation V-PMI had a nonpositive mean for truthful absences in 4/6. The upper 95% limit was nonpositive in 4/6. At least half of the truthful negatives met the blank probability ≥ 0.90 condition on the whole observation in 6/6. Raw CVC had a positive mean for both truthful polarities in 3/6, and centered CVC did so in 5/6. These are descriptive counts over Qwen3.5-9B and MedGemma-4B on Derm7pt, all of SkinCon and explicit IU-Xray. Both models saw the same evaluation cases. [Details](TASK-009_prop1_verifier_auc.md).

## mg4_occlusion_acl_v2 step=3 elapsed=0.065h · 2026-12-18T06:45:39Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 3/600 updates. Elapsed time is 232.2 seconds. Training accuracy averaged 79.17%, validity 100.00000% (0 invalid of 768) and update time 9.14 seconds. Peak policy allocation was 29.41 GiB. Status RUNNING. [Details](TASK-009_mg4_baselines.md).

## Verify a held-out Figure 1 example and preserve image restrictions · 2026-12-18T06:47:16Z

Figure 1 has a real, verified Qwen3.5-9B example in [case_summary.json](../ASSETS/fig1_real_case/case_summary.json) (12,394 bytes, SHA-256 cebecf188cf63cba9cc669ca368f06706517e2462a4207ce37d83b40eb36b4a7, commit 72b4e56215). The user prohibits Git images. The Derm7pt release also disallows redistribution. The actual 256 × 256 RGB JPEG is restricted to the server at \`outputs/story/fig1_restricted/derm_image.jpg\` (mode 0600, 21,146 bytes, SHA-256 942dee353f5903433b624635c2aeb4b07ad1e27acc1c4bd99f6215e1d09fb03d). An authorized holder can reproduce it from the public filename and cropping metadata. Do not redistribute pixels without separate rights. No CXR backup was needed. [Details](TASK-009_figure1_case.md).

## Audit eight-card utilization through 2026-12-18T06:55Z · 2026-12-18T06:55:37Z

On all eight cards the latest time-weighted hour spans 78.51–82.59% utilization. The longest sampled interval continuously below 70% on any card was 239.77 s. The lowest complete rolling hour since TASK-009 monitoring began was 78.10%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-009_gpu.md).

## Queue budget scaling and faithfulness studies after the locked ablation · 2026-12-18T06:56:17Z

Read both documents numbered 011 by full filename and hash. The newer instruction in 1fbee28 accepts the numerical Figure 1 asset and confirms image restrictions. Continue TASK-009 and TASK-010 in order. The 600-step checkpoint, both editors and the locked CausalDDx reward are unchanged. TASK-011 then requests four independent extensions with fixed 1,200 and 1,800 checkpoints, paired clinical audits and hypothesis-guided inference. No endpoint ranking on the evaluation split will determine follow-up. After TASK-011, TASK-012 adds independent text and visual controls, matched global steering and external evaluations. Use only the two existing RL backbones and exclude the prohibited model. Hold the initial camera-ready export unchanged pending the controller's consolidated rebuild.

The development count in TASK-011 refers to the source inventory. The pre-existing whole-case filter, SHA-256 27f8c8ca95f3a8151ab672a879a270001a0e5bf7202448b1a3fa13e564c773be, takes 697 input cases and excludes 101 flagged by perceptual hash and 23 by geometry. For all new parameter or extension decisions, retain only the resulting 573 cases (181 Derm7pt, 301 SkinCon, 91 IU-Xray). No historically flagged case can contribute to fitting. Report the input and retained denominators separately. Keep any original step-600 records intact. Label the extended horizon by training visits and report actual unique coverage. A visit count divided by the number of training prompts need not equal unique coverage with stratified sampling.

The two new task digests are 9ee227ae8751914642d5f885ebd1b38ce1798f298430768251d98c2f07f66f08 and e86e8e50f7c8213268bd62c61cc22a11a6ff800105504bead8e5c7ef12f8b401. The shared feedback digest is 673c7211db99457efe4b76d7221f3bdc0e31af08843b0dc3876a4f132cd1bcf6. No row is appended until a new evaluation has been verified.

## mg4_occlusion_acl_v2 step=200 elapsed=0.528h · 2026-12-18T07:13:26Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 200/600 updates. Elapsed time is 1900.0 seconds. Training accuracy averaged 75.20%, validity 99.97852% (11 invalid of 51,200) and update time 8.23 seconds. Peak policy allocation was 34.40 GiB. Status RUNNING. [Details](TASK-009_mg4_baselines.md).

## Audit eight-card utilization through 2026-12-18T07:41Z · 2026-12-18T07:41:26Z

On all eight cards the latest time-weighted hour spans 61.66–86.69% utilization. The longest sampled interval continuously below 70% on any card was 239.77 s. The lowest complete rolling hour since TASK-009 monitoring began was 59.51%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 1876.86 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-009_gpu.md).

## mg4_occlusion_acl_v2 step=372 elapsed=1.019h · 2026-12-18T07:42:58Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 372/600 updates. Elapsed time is 3670.1 seconds. Training accuracy averaged 76.18%, validity 99.96535% (33 invalid of 95,232) and update time 9.03 seconds. Peak policy allocation was 34.47 GiB. Status RUNNING. [Details](TASK-009_mg4_baselines.md).

## mg4_occlusion_acl_v2 step=400 elapsed=1.128h · 2026-12-18T07:49:27Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 400/600 updates. Elapsed time is 4059.6 seconds. Training accuracy averaged 76.33%, validity 99.95020% (51 invalid of 102,400) and update time 9.21 seconds. Peak policy allocation was 34.47 GiB. Status RUNNING. [Details](TASK-009_mg4_baselines.md).

## Reconcile the extra development checkpoints for mg4_occlusion_acl_v2 · 2026-12-18T07:49:41Z

The direct development checklist reached at least one percent invalid first answers at 372, 400. The last measurement is 25/1,267 across 21/181 development cases. Each first failure stays an error in its reference class. The separately monitored SkinCon panel has 2/301 invalid decisions. The fixed step-600 clinical protocol is unchanged. [Details](TASK-009_mg4_baselines.md).

## Check the sampled KL peak and gradient clipping for mg4_occlusion_acl_v2 · 2026-12-18T07:54:39Z

The highest sampled KL term in updates 1–420 occurred at 413. Its value was 6279423.5, compared with the median of 0.232341 and empirical 99th percentile of 0.758108. 1 updates exceeded one, 1 exceeded ten. All logged statistics checked were finite. No step was removed or repeated. A large estimate can dominate the mean even when median values stay small. [Details](TASK-009_mg4_baselines.md).

## Inspect the source of the observed Occlusion reward increase · 2026-12-18T08:14:20Z

The saved training queues contain 5,376 draws across 7 policies. At update 401, negative claims outside the training observation vocabulary account for 66/101 MedGemma claims and 30/81 Qwen claims under Occlusion. The largest contribution to the mean raw log ratio in both batches is from tokens that overlap the concept name. The isolated polarity token contribution is small. These three matched batches provide a diagnostic of generated text. They do not measure test performance or prove a causal pathway. [Details](TASK-009_training_responses.md).

## mg4_occlusion_acl_v2 step=536 elapsed=1.620h · 2026-12-18T08:19:03Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 536/600 updates. Elapsed time is 5833.4 seconds. Training accuracy averaged 76.69%, validity 99.82436% (241 invalid of 137,216) and update time 10.06 seconds. Peak policy allocation was 34.54 GiB. Status RUNNING. [Details](TASK-009_mg4_baselines.md).

## Reconcile the extra development checkpoints for mg4_occlusion_acl_v2 · 2026-12-18T08:19:35Z

The direct development checklist reached at least one percent invalid first answers at 372, 400. The last measurement is 11/1,267 across 9/181 development cases. Each first failure stays an error in its reference class. The separately monitored SkinCon panel has 1/301 invalid decisions. The fixed step-600 clinical protocol is unchanged. [Details](TASK-009_mg4_baselines.md).

## Audit eight-card utilization through 2026-12-18T08:28Z · 2026-12-18T08:28:50Z

On all eight cards the latest time-weighted hour spans 59.34–90.41% utilization. The longest sampled interval continuously below 70% on any card was 239.77 s. The lowest complete rolling hour since TASK-009 monitoring began was 59.30%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 4720.92 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-009_gpu.md).

## mg4_occlusion_acl_v2 step=600 elapsed=1.867h · 2026-12-18T08:33:52Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 600/600 updates. Elapsed time is 6721.9 seconds. Training accuracy averaged 76.82%, validity 99.79102% (321 invalid of 153,600) and update time 10.36 seconds. Peak policy allocation was 34.59 GiB. Status COMPLETED. [Details](TASK-009_mg4_baselines.md).

## Start mg4_occlusion_acl_v2 clinical evaluation · 2026-12-18T08:34:08Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-009_mg4_baselines.md).

## Audit training and development decisions for mg4_occlusion_acl_v2 · 2026-12-18T08:36:40Z

Reconstructed the training schedule for mg4_occlusion_acl_v2. All 600 batches match MedGemma Outcome by prompt digest. The run produced 153,600 responses to 19,200 prompts, with 10,923,634 generated tokens and 175 capped responses. The initial adapter SHA-256 was 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Peak policy allocation was 34.59 GiB. The maximum absolute error across explicit reference replay checks was 0. Mean update time was 10.36 s. [Details](TASK-009_mg4_baselines.md).

## Verify mg4_occlusion_acl_v2 clinical endpoints · 2026-12-18T08:51:03Z

The MedGemma-4B Occlusion-VPMI-GRPO 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. Structured unparsed rate at least 1% on Derm7pt, Derm7pt_findings, DDI, Fitzpatrick17k. [Details](TASK-009_mg4_baselines.md).

## Start mg4_valor_acl_v2 · 2026-12-18T08:51:21Z

The 70-hour guard registered mg4_valor_acl_v2 at 2026-12-18T08:51:19.614794+00:00. Four rollout and four policy ranks use the same locked SFT adapter and prompt schedule for 600 updates with training seed 2027. The fixed batch contains 32 prompts and eight continuations per prompt. The first extra snapshot is at step 3. [Details](TASK-009_mg4_baselines.md).

## mg4_valor_acl_v2 step=3 elapsed=0.060h · 2026-12-18T08:55:32Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 3/600 updates. Elapsed time is 215.6 seconds. Training accuracy averaged 79.17%, validity 100.00000% (0 invalid of 768) and update time 7.73 seconds. Peak policy allocation was 30.14 GiB. Status RUNNING. [Details](TASK-009_mg4_baselines.md).

## Pair first answers and diagnostic evidence for mg4_occlusion_acl_v2 · 2026-12-18T08:55:58Z

The mg4_occlusion_acl_v2 first answer audit measured Joint 0/395 and true present 0/699. 33/395 responses repeated a concept. No repeated claim increased coverage. [Details](TASK-009_mg4_baselines.md).

## Investigate loss of checklist vocabulary in the fixed evidence score · 2026-12-18T09:01:11Z

Strict terminology is a material limitation of Joint. Occlusion supplied three distinct registered names in zero of 395 diagnoses on either backbone. Qwen VALOR also supplied fewer than three in every case, yet all 395 of its unmatched case and name pairs contained a complete checklist phrase inside a longer name. The initial audit covers nine completed policies. The final VALOR run on MedGemma is still in progress. [Details](TASK-009_evidence_names.md).

## mg4_valor_acl_v2 step=200 elapsed=0.418h · 2026-12-18T09:16:57Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 200/600 updates. Elapsed time is 1504.0 seconds. Training accuracy averaged 76.36%, validity 99.99414% (3 invalid of 51,200) and update time 6.34 seconds. Peak policy allocation was 33.36 GiB. Status RUNNING. [Details](TASK-009_mg4_baselines.md).

## Match the saved adapters to the underlying optimizer partitions · 2026-12-18T09:17:19Z

We reconstructed 354,811,904 FP32 master values across 2,416 LoRA factors from 24 ZeRO-2 partitions. All rounded BF16 bits matched the six exported adapters. All 24 AdamW states reloaded on CPU at their stored steps. We read only completed snapshots, including step 200 from the active control, and left training unchanged. [Details](TASK-009_partition_replay.md).

## Audit eight-card utilization through 2026-12-18T09:19Z · 2026-12-18T09:19:59Z

On all eight cards the latest time-weighted hour spans 62.73–76.23% utilization. The longest sampled interval continuously below 70% on any card was 239.77 s. The lowest complete rolling hour since TASK-009 monitoring began was 56.54%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 7789.29 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-009_gpu.md).

## mg4_valor_acl_v2 step=400 elapsed=0.752h · 2026-12-18T09:37:03Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 400/600 updates. Elapsed time is 2708.7 seconds. Training accuracy averaged 77.54%, validity 99.99316% (7 invalid of 102,400) and update time 6.06 seconds. Peak policy allocation was 33.44 GiB. Status RUNNING. [Details](TASK-009_mg4_baselines.md).

## mg4_valor_acl_v2 step=600 elapsed=1.068h · 2026-12-18T09:56:06Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 600/600 updates. Elapsed time is 3843.8 seconds. Training accuracy averaged 78.22%, validity 99.99284% (11 invalid of 153,600) and update time 5.87 seconds. Peak policy allocation was 33.44 GiB. Status COMPLETED. [Details](TASK-009_mg4_baselines.md).

## Start mg4_valor_acl_v2 clinical evaluation · 2026-12-18T09:56:26Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-009_mg4_baselines.md).

## Audit training and development decisions for mg4_valor_acl_v2 · 2026-12-18T09:56:40Z

Reconstructed the training schedule for mg4_valor_acl_v2. All 600 batches match MedGemma Outcome by prompt digest. The run produced 153,600 responses to 19,200 prompts, with 8,726,278 generated tokens and 2 capped responses. The initial adapter SHA-256 was 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Peak policy allocation was 33.44 GiB. The maximum absolute error across explicit reference replay checks was 0. Mean update time was 5.87 s. [Details](TASK-009_mg4_baselines.md).

## Verify the shared queues and all training lengths for eight policies · 2026-12-18T09:58:43Z

The saved training queues contain 6,144 draws across 8 policies. At update 401, negative claims outside the training observation vocabulary account for 66/101 MedGemma claims and 30/81 Qwen claims under Occlusion. The largest contribution to the mean raw log ratio in both batches is from tokens that overlap the concept name. The isolated polarity token contribution is small. These three matched batches provide a diagnostic of generated text. They do not measure test performance or prove a causal pathway. [Details](TASK-009_training_responses.md).

## Verify mg4_valor_acl_v2 clinical endpoints · 2026-12-18T10:10:01Z

The MedGemma-4B VALOR (DermLIP) 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-009_mg4_baselines.md).

## Collect paired Stage 1 spatial maps without targets · 2026-12-18T10:10:16Z

Both locked FiLM operators enter the 8-way spatial audit on 12,574 VGMED region questions and 2,765 paired Derm7pt queries per model. Collect original attention, rotated-concept attention, attention after removal and injection, and the spatial norms of the two realized token changes. The collection process requires exact identity between the original attention under both directions at fixed image and concept. The eight workers started at 2026-12-18T10:10:14.239789+00:00. [Details](TASK-009_grounding_maps.md).

## Pair first answers and diagnostic evidence for mg4_valor_acl_v2 · 2026-12-18T10:10:48Z

The mg4_valor_acl_v2 first answer audit measured Joint 39/395 and true present 370/699. 0/395 responses repeated a concept. No repeated claim increased coverage. [Details](TASK-009_mg4_baselines.md).

## Reconcile vocabulary coverage in all ten matched policies · 2026-12-18T10:11:29Z

Strict terminology is a material limitation of Joint. Occlusion supplied three distinct registered names in zero of 395 diagnoses on either backbone. Qwen VALOR also supplied fewer than three in every case, yet all 395 of its unmatched case and name pairs contained a complete checklist phrase inside a longer name. The complete ten-policy audit reproduced the first nine records byte for byte and includes the MedGemma VALOR control. [Details](TASK-009_evidence_names.md).

## Bound the possible benefit of correcting only unparsed answers · 2026-12-18T10:11:54Z

Audited 391,510 first structured answers from ten fixed policies across seven tasks. The 207 DDI V–VI questions per policy form an overlapping subgroup. No answer files, thresholds, weights or ledger entries were changed. The upper limits are arithmetic sensitivity checks, not model scores. [Details](TASK-009_parsing.md).

## Compare Occlusion and VALOR with paired resampling across families · 2026-12-18T10:12:24Z

On MedGemma, Occlusion had lower negative specificity in 3/4 primary comparisons with Outcome and v4 across the Derm7pt checklist and SkinCon. The paired 95% interval was entirely negative in 2/4 and entirely positive in 1/4. On Qwen the corresponding counts were 4/4, 4/4 and 0/4. In 2/4 comparisons the intervals were entirely below zero for both families. [Details](TASK-009_mg4_baselines.md).

## Separate shared attention from edit effects on 30678 spatial queries · 2026-12-18T10:19:12Z

Original attention agreed exactly for removal and injection on all 30,678 model-query pairs. On 12,574 VGMED region questions the pointing hit rates versus image center were q9 14.12 versus 19.80% and mg4 10.63 versus 19.80%. Derm7pt has no reference lesion mask. Its labeled strata describe where the editor reads when a finding is present or absent. Only VGMED has independent spatial annotations here. [Details](TASK-009_grounding_maps.md).

## Audit eight-card utilization through 2026-12-18T10:19Z · 2026-12-18T10:19:41Z

On all eight cards the latest time-weighted hour spans 58.10–64.03% utilization. The longest sampled interval continuously below 70% on any card was 585.58 s. The lowest complete rolling hour since TASK-009 monitoring began was 56.54%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 9740.83 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-009_gpu.md).

## Reconcile GPU time for verification, training, evaluations and spatial maps · 2026-12-18T10:19:47Z

The paired verifier study used 5.893 GPU-hours. The matched MedGemma training and clinical evaluations used 27.623 GPU-hours, and collection of the spatial maps used 0.272 GPU-hours. Total allocation was 33.788 GPU-hours on eight cards, with another 301.7 wall seconds between guards. The least-covered job and device had 100.000% of its time sampled. [Details](TASK-009_compute.md).

## Close 137520 verifier assertions, both MedGemma controls and the map study · 2026-12-18T10:20:02Z

The paired benchmark covered 137,520 assertions. A truthful absent finding had a nonpositive mean full V-PMI score in 4/6 model-by-dataset panels. Raw CVC gave a higher absent AUC in 4/6. The corresponding interval excluded zero in its favor in 3/6. Both matched MedGemma control policies completed 600 updates and all clinical evaluations. The localization study covered 30,678 model-query pairs. At fixed input and concept the unedited attention maps agreed exactly across signs.

### Assertion verification

Full V-PMI compares the same observation under the real and gray image. The raw and centered CVC margins use fixed Stage 1 editors and SFT references. Training data alone determine offsets. The centered MedGemma score is an offline diagnostic because its policy calibration gate failed. Means are in nats and absent AUCs in percent. The [verifier report](TASK-009_prop1_verifier_auc.md) includes both polarities, overall rankings, zero threshold balanced accuracy, uncertainty, ceilings and exclusions.

| Panel | Family | N | True present V-PMI | True absent V-PMI | V-PMI absent AUC | DermLIP absent AUC | Raw absent AUC | Centered absent AUC |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | q9 | 2765 | +1.6218 | -0.0733 | 84.71 | 39.36 | 84.70 | 83.27 |
| Derm7pt | mg4 | 2765 | +1.7886 | -0.1545 | 81.93 | 39.36 | 76.14 | 77.42 |
| SkinCon | q9 | 31008 | +3.3726 | -0.0446 | 95.20 | 40.84 | 95.39 | 88.04 |
| SkinCon | mg4 | 31008 | +0.9907 | -0.0612 | 85.71 | 40.84 | 93.48 | 84.59 |
| SkinCon seen | q9 | 24548 | +3.3072 | -0.0779 | 96.16 | 42.33 | 96.67 | 89.70 |
| SkinCon seen | mg4 | 24548 | +0.9705 | +0.0702 | 87.76 | 42.33 | 95.18 | 86.32 |
| SkinCon unseen | q9 | 6460 | +4.0659 | +0.0758 | 83.45 | 24.34 | 77.25 | 73.93 |
| SkinCon unseen | mg4 | 6460 | +1.2048 | -0.5362 | 70.95 | 24.34 | 75.40 | 74.28 |
| IU-Xray | q9 | 607 | +1.2283 | +0.0180 | 90.35 | — | 96.57 | 95.15 |
| IU-Xray | mg4 | 607 | +0.7215 | +0.0143 | 90.82 | — | 97.76 | 96.42 |

A high blank probability imposes an upper bound on individual log ratios. It does not determine the ordering of correct and incorrect assertions or the effect of group normalization during training. The two SkinCon partitions are nested in the full panel. The three datasets and two backbones do not supply six independent replications.

### Matched MedGemma training and clinical answers

Each control used the same exact 600 batches as Outcome and the locked v4 policy. The primary score uses the first structured answer, including every unparsed case in the denominator. The 1% check applies to each dataset and to the nested DDI V–VI subgroup. The subgroup contributes no additional failures to the total. [The parsing audit](TASK-009_parsing.md) quantifies the maximum possible improvement if every invalid response became correct and every parsed answer stayed fixed. [All results](TASK-009_mg4_baselines.md) include development checks, direct prompts, trace details and DDI skin tone breakdowns.

| Control | Joint / 395 | Joint including positive / 395 | True positive / 699 | Repeat / 395 | Unparsed / 39151 | All below 1% |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| occlusion | 0 | 0 | 0 | 33 | 364 | no |
| valor | 39 | 35 | 370 | 0 | 2 | yes |

The [independent terminology audit](TASK-009_evidence_names.md) shows zero cases meeting the three-name prerequisite for both Occlusion arms and Qwen VALOR. Every one of the 395 unmatched Qwen VALOR pairs contained a complete registered phrase in a longer concept name. The MedGemma CausalDDx policy met the three-name prerequisite in 251 of 395 cases. Joint is sensitive to vocabulary adherence. Its direction must be read alongside true positive coverage and direct checklist results. Unregistered wording alone does not establish that a claim is clinically incorrect.

The Occlusion control showed a large finite sampled KL spike at update 413. All 600 steps remain included. The optimizer shards record a gradient norm limit of 1. The logged gradient norms are pre-clipping. A bounded gradient does not establish that an update had no influence. The training aggregates cannot identify the token-level cause.

| Control | Peak KL step | Peak KL | 99th percentile KL | Updates above 1 | Updates above 10 | Norm at KL peak |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| occlusion | 413 | 6279423.5 | 1.08957 | 29 | 1 | 376192960 |
| valor | 525 | 0.13259089 | 0.0766175 | 0 | 0 | 0.679244697 |

Point estimates are percentages. The other three columns give paired changes in percentage points and descriptive 95% intervals for seed 2027. Each SFT comparison uses step 2,643 of mg4_sft_acl_v1, evaluated under its identical v2 alias.

| Control | Panel | Measure | Estimate | vs SFT | vs Outcome | vs v4 |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| occlusion | Derm7pt | bacc | 54.32 | +10.36 [+3.76, +16.97] | -1.30 [-7.47, +4.67] | -5.56 [-11.34, -0.09] |
| occlusion | Derm7pt | macro f1 | 53.11 | +14.98 [+7.86, +21.72] | -1.29 [-7.42, +4.43] | -4.13 [-10.19, +1.91] |
| occlusion | Derm7pt | mal sens | 50.50 | +27.72 [+19.80, +36.63] | -1.98 [-7.92, +2.97] | -6.93 [-12.87, -1.98] |
| occlusion | Derm7pt findings | pos f1 | 47.98 | -0.61 [-3.20, +2.01] | -6.28 [-8.97, -3.71] | -4.41 [-6.80, -2.05] |
| occlusion | Derm7pt findings | neg spec | 91.05 | -2.52 [-3.76, -1.33] | -0.15 [-1.40, +1.06] | -1.60 [-2.73, -0.53] |
| occlusion | SkinCon | pos f1 | 57.12 | +0.52 [-0.60, +1.54] | -2.85 [-3.91, -1.89] | +7.30 [+6.12, +8.40] |
| occlusion | SkinCon | neg spec | 92.90 | +0.56 [+0.24, +0.83] | -0.65 [-0.94, -0.39] | +3.67 [+3.31, +4.00] |
| occlusion | DDI | bacc | 61.83 | +2.59 [-1.80, +7.14] | -0.14 [-3.97, +3.63] | -2.36 [-6.23, +1.45] |
| occlusion | DDI-V-VI | mal sens | 33.33 | -20.83 [-36.17, -5.56] | -4.17 [-16.07, +7.27] | +0.00 [-11.63, +11.76] |
| occlusion | Fitzpatrick17k | bacc | 72.87 | +0.50 [-1.10, +2.13] | -3.90 [-5.22, -2.59] | -3.67 [-4.94, -2.41] |
| occlusion | MedThinkVQA | acc | 43.89 | -0.28 [-2.64, +2.08] | -0.42 [-2.64, +1.81] | -0.56 [-2.78, +1.67] |
| occlusion | IU-Xray | pos f1 | 82.61 | -2.50 [-8.10, +2.19] | -0.72 [-6.54, +4.91] | -0.72 [-6.54, +4.91] |
| occlusion | IU-Xray | neg spec | 99.46 | +0.00 [+0.00, +0.00] | +0.36 [+0.00, +0.91] | +0.36 [+0.00, +0.91] |
| valor | Derm7pt | bacc | 58.73 | +14.78 [+8.55, +21.15] | +3.11 [-2.80, +8.99] | -1.15 [-5.87, +3.22] |
| valor | Derm7pt | macro f1 | 54.99 | +16.85 [+10.42, +23.70] | +0.58 [-5.33, +6.36] | -2.25 [-7.63, +2.95] |
| valor | Derm7pt | mal sens | 61.39 | +38.61 [+29.70, +47.52] | +8.91 [+1.98, +15.84] | +3.96 [-2.97, +10.89] |
| valor | Derm7pt findings | pos f1 | 50.54 | +1.95 [-0.86, +4.86] | -3.72 [-6.20, -1.37] | -1.84 [-4.35, +0.66] |
| valor | Derm7pt findings | neg spec | 93.76 | +0.19 [-0.79, +1.17] | +2.57 [+1.74, +3.46] | +1.11 [+0.24, +2.02] |
| valor | SkinCon | pos f1 | 59.68 | +3.08 [+2.39, +3.75] | -0.29 [-0.83, +0.25] | +9.86 [+9.10, +10.62] |
| valor | SkinCon | neg spec | 93.30 | +0.96 [+0.77, +1.14] | -0.25 [-0.38, -0.11] | +4.07 [+3.82, +4.31] |
| valor | DDI | bacc | 66.40 | +7.17 [+2.49, +11.74] | +4.43 [+0.99, +7.92] | +2.22 [-1.20, +5.63] |
| valor | DDI-V-VI | mal sens | 39.58 | -14.58 [-28.57, +0.00] | +2.08 [-10.26, +14.63] | +6.25 [-4.26, +17.31] |
| valor | Fitzpatrick17k | bacc | 74.73 | +2.37 [+0.82, +3.91] | -2.03 [-3.26, -0.85] | -1.80 [-3.01, -0.60] |
| valor | MedThinkVQA | acc | 44.03 | -0.14 [-2.36, +2.08] | -0.28 [-2.08, +1.53] | -0.42 [-2.64, +1.81] |
| valor | IU-Xray | pos f1 | 85.42 | +0.31 [-2.65, +3.46] | +2.08 [+0.00, +5.76] | +2.08 [+0.00, +5.76] |
| valor | IU-Xray | neg spec | 99.28 | -0.18 [-0.55, +0.00] | +0.18 [+0.00, +0.55] | +0.18 [+0.00, +0.55] |

### Diagnostics on generated training observations

[The saved response audit](TASK-009_training_responses.md) replays 6,144 training draws across eight matched policies. At update 401, the average V-PMI of negative MedGemma Occlusion claims was 16.8861 nats. Tokens overlapping the concept name contributed 15.2426 nats and the polarity field contributed -0.0479. Only five of the 101 negative claims in that batch had matching explicit annotations and 66 names lacked a training vocabulary match. The V-PMI average of the five matching claims was -0.1754. This exploratory comparison concerns three saved batches. It cannot establish the truth of unmatched claims or attribute any clinical effect to the reward composition.

### Does Occlusion reduce negative specificity on both backbones?

MedGemma Occlusion was lower in 3/4 comparisons and the corresponding paired interval was fully negative in 2/4. Both families had fully negative intervals in 2/4. The final column uses the MedGemma change minus the Qwen change with common case draws. Values are percentage points.

| Panel | Reference | Qwen change | MedGemma change | Interaction |
| --- | --- | ---: | ---: | ---: |
| Derm7pt | outcome | -7.12 [-8.45, -5.83] | -0.15 [-1.40, +1.06] | +6.97 [+5.18, +8.75] |
| Derm7pt | v4 | -11.33 [-12.91, -9.79] | -1.60 [-2.73, -0.53] | +9.73 [+7.88, +11.60] |
| SkinCon | outcome | -2.34 [-2.53, -2.15] | -0.65 [-0.94, -0.39] | +1.69 [+1.36, +1.99] |
| SkinCon | v4 | -2.28 [-2.47, -2.09] | +3.67 [+3.31, +4.00] | +5.94 [+5.55, +6.31] |

### Grounding and verification

The [spatial audit](TASK-009_grounding_maps.md) compares localization with center and full-frame controls, alongside the change caused by rotating the query. It includes exact VGMED masks when verified, Derm7pt concentration by finding, and the two post-edit maps. Derm7pt provides no reference lesion mask. Its image-derived proxy remains separate from annotated region scores. The two strata of Derm7pt change the concept or case as well as the annotation.

| Family | Pointing % | Center % | IoU % | Full frame % | Mask excess pp | Present top 10% | Absent top 10% | Mixed cases |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | 14.12 | 19.80 | 6.09 | 4.80 | 2.65 | 97.73 | 96.99 | 271 |
| mg4 | 10.63 | 19.80 | 7.35 | 4.80 | -5.07 | 45.46 | 41.07 | 271 |

### Reproducibility and local figure manifest

The 50 verified rows preserve all 893 previous rows. The new leaderboard SHA-256 is 04565fb04813f59b927fb5133a7c79daaeffb1a9bb2adf8c93277ac4c46ed501. The original prefix digest is bf4fa4a7cfc10337b277fe29269c89353bbcaefb7cb090db8cf15d0938a88c2d. Reopened 10 complete training snapshots with 162 files and 22,977,364,381 bytes. See the [partition replay](TASK-009_partition_replay.md) for the four source policies and both control snapshots. For every snapshot in this study we independently reconstructed all 59,604,992 parameters in 476 factors from the four FP32 master partitions. Two factors crossed rank boundaries. Every bit of the exported BF16 factors matched after rounding. AdamW reloaded all four groups of moments on CPU without changing the clock, values or settings. The partition checker has SHA-256 f523becd132240880372fb32b26881faa663eaaaea43594cd75e563d92637605. Replayed 307,200 training responses, 156,604 original generations, 366 conditional retries and 790 structured diagnosis traces. Seven eight-card stages took 33.788 allocated GPU-hours. See the [resource accounting](TASK-009_compute.md) and [utilization report](TASK-009_gpu.md). Prediction source 94bf4a20ce70bc6ee8d3104ce1f38dbb9cd9d4a8. The second arithmetic check reproduced 304 points and 30 paired intervals from the same sealed predictions. Its program digest is 5cf159b5c186030c727f0ca9a0d3ec6ed8b6432f8baa0d4e78f79fb1abd1c222. Prompt order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5.

Validation used these four data configurations.

| Cohort | Tests passed | Warnings |
| --- | ---: | ---: |
| derm7pt_acl_v1 | 666 | 5 |
| derm7pt_v1 | 666 | 5 |
| train_filtered_v1 | 666 | 5 |
| original | 666 | 5 |

The SHA-256 list includes Figure 3, the five spatial PDFs, their JSON manifest and their source records. The restricted photo review stays on the server. No image, figure or model artifact is included in Git.

| Local path | SHA-256 |
| --- | ---: |
| outputs/story/invalid_ceiling.json | 2f511d0b3cb01acb80854fe23c30b1ff27e3c216a491f5ea6cc243a4447c7df7 |
| outputs/story/names_prefix.json | b0445c968aca092d2924498c738e023336d96991ded09e9f347174408167de07 |
| outputs/story/names_final.json | 3cb8cb58a08a9137e170c4751d3619b9f79509e25bbaf44f5b832a075b6522f3 |
| outputs/story/master_replay.json | 947f3946e5c8f078675297e51be869d5418173cf2fc168b9f6b1c5f272ec5697 |
| outputs/story/response_prefix.json | 151048812467a5c54aa963409a499210744939cf3725f13802134045def8a7a7 |
| outputs/story/response_audit.json | b9919bba0c213bdc9093897076e3f02c905b303089a88dc6ae641d7fb0b49901 |
| outputs/story/resources.json | c6da5da279072a470da5a6c06bd24fc870a60d19573e2b9d74320ad45b3b4a1a |
| outputs/story/gpu_summary.json | 6e3af7cecf562689fc2de9854771a2191d9f072b664559779b12c782d6a633e0 |
| outputs/story/ledger.json | 3e2903c480b98160f58125f17672c725319e4a9e8f0cdbaf166b881f6ed3351b |
| outputs/story/checkpoint_inventory.json | 6f46cea418e4551fb3bbd58a8ae9b060b0b5506c9f5f594e8972049c86c17cc6 |
| outputs/prop1/sealed.json | cbd4a9f1dd368c0875606aede59750011c300c2d9baf9d23928b2160fc981836 |
| outputs/prop1/summary.json | 56729f3aa588c6d906f7c97a78e3c46d3f036a4df5bff78605ec0f17c685786c |
| outputs/story/specificity.json | 03e4c24fd843779abf45a5e46242f387626c4453b161147e50e46b6b8b08e613 |
| outputs/paper/fig3_prop1_verifier_auc.pdf | cb464f64322eb2e301e45a83faa5a1abf5aed43045e8d2258d4fb8b7a6b1eeff |
| outputs/paper/fig4_grounding_maps/manifest.json | 018a8eea558b009e634a449f0d62bb05baf8cd5b5f391e96f14d104db6f89e25 |
| outputs/story/spatial/sealed.json | 45c634bcea4a426402c7eaf838e4f92adda12266d62d444ae958f52e94c1425d |
| outputs/story/spatial/summary.json | d081ca9c23653dc4822e4a34aaa0b53693e34c3a51d812b1f4e83c213fd5ac1d |
| outputs/story/spatial/examples.json | 03e0d35b81e1fca6a0b425e7856ac7dff168103603678c0a2f33d882909acc98 |
| outputs/story/spatial/display.json | cf087ed725ad1674fb625c406131af09284eac06ac0bc655a1a90569edbf69a7 |
| outputs/story/spatial/figure_manifest.json | e04ca704da452ddcb62e8858c428a3cbc940323d805feb0cbb6969d3cd7bd438 |
| outputs/paper/fig4_grounding_maps/fig4_checklist_atlas.pdf | 4a270bd87821c689a8467ec335c084b4ac0ea845aa7c7d4c540e38522e184a2c |
| outputs/paper/fig4_grounding_maps/fig4_direction_contrasts.pdf | c88a3a855efe68baedb9e1fe8f07a91251db550cac5e7b5d4739e02e9672bdb4 |
| outputs/paper/fig4_grounding_maps/fig4_grounding_maps.pdf | dc8fa9a1df281c59f1548250bb704a95be6be97e5d281d76cdb1da4c784bc0a8 |
| outputs/paper/fig4_grounding_maps/fig4_vgmed_reference.pdf | 7b3e10087ceb1447bee9924d0cbd8bf46428f42a8568c60afc715afa95bc4a4e |
| outputs/story/spatial/restricted/local_review_restricted.pdf | 45376cb28b13d8e5844e419eebe0e3f9bc1bb10eeb3f81d1628bf097464f2e92 |
| outputs/story/clinical/mg4_occlusion_acl_v2.json | 3db5e0d4982da6c41539a38fc9afa96904b5f70c895e4a50080abeb76f471f0a |
| outputs/story/clinical/mg4_occlusion_acl_v2_joint_detail.json | daf1cc171c403eba07f96bffdc396169c45b91da80bd5811dc2bcf8e6e34f6aa |
| outputs/story/train/mg4_occlusion_acl_v2.json | f8e0825860c4b2af227b80d0097d1b2819e68f3836630c6066622428800837f5 |
| outputs/story/clinical/mg4_valor_acl_v2.json | ee067766ad83d2e7c437eddc1ad0220950ea610f1b15d871c79380dd3913f96d |
| outputs/story/clinical/mg4_valor_acl_v2_joint_detail.json | a16e1c42af4fb9865ad177a24dd937f1d85512a85ac036346bb5cda2e717db81 |
| outputs/story/train/mg4_valor_acl_v2.json | 89227caa687d6d08e0c4753cb30928eae0483e13571e759b30c51dd16c6122dd |
