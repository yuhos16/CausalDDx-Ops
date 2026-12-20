# TASK-015 · Interventions and matched support-only credit

## Registered comparison · 2026-12-19T22:22:49Z

[Directive](../FEEDBACK/016_address_external_audit_dispatch_task015_before_task014.md) and [protocol](../TASKS/015_surprisal_contrastive_causalddx_and_sonly_control.md) take precedence over the previous transfer queue. All seven earlier control policies and their publication bundle remain unchanged. The reference horizon is 600 updates with seed 2027 and the same training order. The two existing SFT adapters and editors are frozen. There is no selection on the clinical results of these four policies. Earlier clinical and proposition panels are retrospective.

### Train-only decisions

* Measure intact and two opposing edited SFT binary log odds on the original training queries. Require exact intact replay before merging the old native-prompt support and base-model edits. Use the minimum of the two signed intact readouts as S. The edit term measures the signed change in the binary readout. Compare S alone, both edit terms alone, the prior minimum with the base edit, and S plus 0.25 or 0.50 times the SFT edit. Report a constant-polarity control with zero present and unit absent score. Each original query contributes one true and one false assertion. Its pooled control AUC is the negative prevalence q, with both within-polarity AUCs equal to 0.5.
* Average the four training AUCs for present and absent assertions in Derm7pt and SkinCon with equal weights. Use half credit for ties and exact integer pair counts. Pick 0.25 on a tie between the two additive margins. Choose the best additive score only for a strict gain over S. Otherwise both policies use S and the enhanced policy retains its paired intervention bonus. Report macro averages across eligible concepts and the number eligible. Evaluate the sealed proposition panels only after committing both decisions and all four training recipes.
* Use 341 Derm7pt cases with 2,387 labels, 1,968 SkinCon cases with 74,784 labels and 469 IU-Xray studies with 841 explicit labels. Compute add-one prevalence per concept and polarity. Positive credit alone receives clipped self-information in bits between 0.25 and 2.0. All unlabelled concepts and Derm1M receive unit weight. Duplicates always receive −0.5. Gate on the mean before information weighting.
* For each domain and for a pooled fallback, fit each polarity on the training margin. Choose the smallest nonnegative cutoff with a strictly lower than 25% false reward rate in each nonempty view. Use uniform explicit labels and two frequency weights from verified historical training claims, counting all and first mentions. Ties at cutoff earn zero. Replacing duplicates with the negative penalty cannot increase the proportion rewarded. For each sign all three domains have at least 100 contradicted uniform claims. Never infer negatives from missing annotations or unpaired Derm1M tags. For temperatures 0.125 to 6 in steps of 0.125, minimize the sum of squared deviations from 0.4 mean true reward and squared between-polarity gaps in the uniform and first-mention views. Resolve exact ties in ascending grid order. On-policy drift remains a separate empirical check.

### Paired training

Use 32 prompts with eight responses each, learning rate 5e-6, KL 0.02, step weight and process damping 0.25, no step centering, clinical false-negative cost 0.5, and gate slope 3. The enhanced intervention receives weight 0.50. The support-only policy uses unedited S and has no editor or intervention bonus. Measure both modes for each family regardless of the gate outcome.

On correct responses choose a first occurrence with positive calibrated credit if available. Rank eligible claims by information weight, then calibrated score. Break ties in response order using SHA-256 over the one-based step, original training prompt ID, zero-based within-group response and choice type. For the placebo use a separate draw from sorted same-domain registered directions excluding trace mentions. The training inventories contain seven Derm7pt and 38 SkinCon directions. Nine of thirteen IU-Xray labels have registered directions. All thirteen remain eligible for prevalence estimates. Derm1M has no dedicated registered directions. When no unused direction exists, assign zero bonus. Teacher-force the gold training answer on identical tokens with intact, cited and placebo images. Rectify only the final difference between the two probability drops.

The clinical suite will use 10,000 paired draws against support-only, outcome-only, step-label and locked historical policies. Report all contrasts with two-sided 95% intervals. Coverage, atomic precision, order diversity and text inversion use the same locked questions. Exchange both input sources across decoders for the enhanced comparisons against support-only and outcome-only policies. The five additional transfer benchmarks are outside this study.

### Provenance

Reader code 7a38e863d1d829a92ffc9ef4a766766ffa904464. Training split eaae2a153d1492d0cc0eae2474eecdb58210b2be6cabb584dc1d29365e0148ea. Labels 8b412c48d0d274d8258e9dc4e712af1ffb03e457f5dba0e3ebb4fd8f00025a39. Prevalence counts 3382464759cd02d356cb234d97b5016f46444666aec6a83738dca303abee62cb. Prompt map b9b41a34b009157c0099d1f173d468b2c667d728c20089f8c61c2cf0a9d48e4d. Plan 4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be. Ordered training batches 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Held-out source seal cbd4a9f1dd368c0875606aede59750011c300c2d9baf9d23928b2160fc981836. All 1,837 earlier rows remain unchanged at SHA-256 caf3f2b07b858f25ad270a543b31cbe4f46977c42d4f801a70ec716de7e731ff.

| Family | SFT SHA-256 | Editor SHA-256 | Frozen train shards | Index SHA-256 |
| --- | ---: | ---: | ---: | ---: |
| q9 | 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | c0c4a7b9e5b10aeb2d1befb5680437f753fb1f963579ae4890c1241c9db901a2 | 96 | 8cad2557b4a1dddb6100bb3b9f3216af8fb5ae1697ea171a18aa350b16fe6662 |
| mg4 | 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | ca5228bff651d9756b12a8d3e51f7e6471067464175916f7fcf6cc386d5391da | 96 | 7972f45f6f834ee970f3074f133de215d83042fb3da2cd8a418e399f98c0ead4 |

## Start Qwen training reader measurements · 2026-12-19T22:23:14Z

All eight ranks will replay intact SFT logits and measure both edit directions at 78,012 positions. The reader inputs are frozen. This stage has no access to held-out answer keys. Job d7_t015_reader_train_q9 began at 2026-12-19T22:23:12.300723+00:00.

## Register exact within-execution binary replay before scoring · 2026-12-19T22:29:04Z

The first Qwen training replay stopped before it wrote any score file. Earlier binary log odds from a different process were not always equal to the live values. A guarded training-only check found the differences below on the same 2,387 training questions, with the same rank assignment, frozen adapter, feature records, binary prompts, batch budget and weights. Positive changes count changes in the predicate log odds > 0, including exact zeros. This diagnosis does not identify a specific kernel as the cause. [Details](TASK-015_esft_verifier_audit.md).

## Start Qwen training reader measurements · 2026-12-19T22:29:38Z

All eight ranks will replay intact SFT logits and measure both edit directions at 78,012 positions. The reader inputs are frozen. This stage has no access to held-out answer keys. Job d7_t015_reader_train_q9_paired began at 2026-12-19T22:29:36.214080+00:00.

## Start MedGemma training reader measurements · 2026-12-19T22:49:45Z

All eight ranks will replay intact SFT logits and measure both edit directions at 78,012 positions. The reader inputs are frozen. This stage has no access to held-out answer keys. Job d7_t015_reader_train_mg4 began at 2026-12-19T22:49:44.073097+00:00.

## Freeze the training-only reader selection and both calibration rules · 2026-12-19T23:08:43Z

Both families completed 78,012 training questions each. The two fresh intact SFT binary reads matched exactly on every query. The archived values from prior processes can differ as detailed below. Each decision used the unrounded arithmetic mean of present and absent AUC on Derm7pt and SkinCon. The gain compares the higher of the two additive candidates to support alone. The last column gives the deployed weight in the enhanced policy. The matched control always uses zero. Both calibration artifacts and warm-start recipes are fixed. [Details](TASK-015_esft_verifier_audit.md).

## Start Qwen held-out reader measurements · 2026-12-19T23:08:58Z

All eight ranks will replay intact SFT logits and measure both edit directions at 34,380 positions. The reader inputs are frozen. This stage has no access to held-out answer keys. Job d7_t015_reader_test_q9 began at 2026-12-19T23:08:56.846964+00:00.

## Start MedGemma held-out reader measurements · 2026-12-19T23:18:14Z

All eight ranks will replay intact SFT logits and measure both edit directions at 34,380 positions. The reader inputs are frozen. This stage has no access to held-out answer keys. Job d7_t015_reader_test_mg4 began at 2026-12-19T23:18:11.357832+00:00.

## Audit eight-card utilization through 2026-12-19T23:23Z · 2026-12-19T23:23:24Z

On all eight cards the latest time-weighted hour spans 78.67–81.69% utilization. The longest sampled interval continuously below 70% on any card was 218.88 s. The lowest complete rolling hour since TASK-015 monitoring began was 78.17%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-015_gpu.md).

## Seal both families before held-out label joins · 2026-12-19T23:27:01Z

Reopened both directions and the intact readout at 34,380 held-out questions per family. All sixteen completion markers and their prediction shards agree with the locked training decisions. No answer join has been executed for this comparison. [Details](TASK-015_esft_verifier_audit.md).

## Audit held-out SFT edits with frozen training decisions · 2026-12-19T23:27:45Z

All 68,760 model–question pairs were matched to the sealed original inputs and explicit labels. SkinCon seen and unseen are subsets. The deployed score in the following rows comes from the training decision, including support alone whenever the additive comparison failed its gate. The effect is the difference in mean within-polarity AUC. No row changes the method, thresholds or training horizon. [Details](TASK-015_esft_verifier_audit.md).

## Lock all four 600-step launches and verify training isolation · 2026-12-19T23:28:57Z

The paired configurations reproduce the same 19,200 ordered training prompts and initial adapters. Each uses 32 prompts per update with eight sampled responses per prompt, 600 updates and seed 2027. The held-out reader results have no role in these settings. The earlier calibration commitment is unchanged. The support-only control never loads an editor. Both new modes share one implementation, with no validation-based checkpoint selection. [Details](TASK-015_enhanced_and_sonly.md).

## Start q9_cvc_enh_v1 · 2026-12-19T23:29:19Z

The 70-hour guard registered q9_cvc_enh_v1 at 2026-12-19T23:29:17.197572+00:00 with registered training source 1e2911a7d1812f3b196843067f83b79cdd6b3178. The launch revision is 1e2911a7d1812f3b196843067f83b79cdd6b3178. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25 and flip coefficient 0.5 where enabled. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f. [Details](TASK-015_enhanced_and_sonly.md).

## Register clinical estimates and the eight paired comparisons · 2026-12-19T23:30:30Z

Each new policy will be measured on the seven locked clinical panels. Each response is scored at its first answer. We report the raw and structured prompts and the separate structured closed-label retry. Structured first answers are primary on these retrospective panels. The prior [clinical protocol](TASK-013_clinical_protocol.md) defines cluster resampling, handling of invalid responses and stratification. Every signed difference below is left minus right, with a marginal 95% percentile interval from 10,000 paired draws at seed 2027. No contrast changes the deployed model or the final paper tables. The future transfer study has its own raw-first protocol. [Details](TASK-015_enhanced_and_sonly.md).

## q9_cvc_enh_v1 step=3 elapsed=0.068h · 2026-12-19T23:34:00Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 80.99%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,460 tokens. Mean update time was 13.04 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING. [Details](TASK-015_enhanced_and_sonly.md).

## q9_cvc_enh_v1 step=184 elapsed=0.542h · 2026-12-20T00:02:25Z

Verified 184 optimizer updates and 47,104 sampled responses. Mean training accuracy was 81.06%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,798,998 tokens. Mean update time was 9.49 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-015_enhanced_and_sonly.md).

## q9_cvc_enh_v1 step=200 elapsed=0.582h · 2026-12-20T00:04:53Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 81.32%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,043,953 tokens. Mean update time was 9.45 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-015_enhanced_and_sonly.md).

## Audit eight-card utilization through 2026-12-20T00:24Z · 2026-12-20T00:24:49Z

On all eight cards the latest time-weighted hour spans 69.92–85.47% utilization. The longest sampled interval continuously below 70% on any card was 392.39 s. The lowest complete rolling hour since TASK-015 monitoring began was 69.56%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 97.83 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-015_gpu.md).

## q9_cvc_enh_v1 step=391 elapsed=1.056h · 2026-12-20T00:33:16Z

Verified 391 optimizer updates and 100,096 sampled responses. Mean training accuracy was 82.21%, with 6 invalid traces and 0 at the token limit. The ranks generated 5,994,047 tokens. Mean update time was 9.18 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-015_enhanced_and_sonly.md).

## q9_cvc_enh_v1 step=400 elapsed=1.078h · 2026-12-20T00:34:36Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 82.23%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,131,923 tokens. Mean update time was 9.17 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-015_enhanced_and_sonly.md).

## q9_cvc_enh_v1 step=592 elapsed=1.552h · 2026-12-20T01:03:06Z

Verified 592 optimizer updates and 151,552 sampled responses. Mean training accuracy was 82.80%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,069,187 tokens. Mean update time was 9.08 seconds. Highest policy allocation was 42.61 GiB. Status RUNNING. [Details](TASK-015_enhanced_and_sonly.md).

## q9_cvc_enh_v1 step=600 elapsed=1.570h · 2026-12-20T01:04:13Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 82.86%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,190,385 tokens. Mean update time was 9.07 seconds. Highest policy allocation was 42.61 GiB. Status COMPLETED. [Details](TASK-015_enhanced_and_sonly.md).

## Start q9_cvc_enh_v1 clinical evaluation · 2026-12-20T01:04:32Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-015_enhanced_and_sonly.md).

## Start mg4_cvc_enh_v1 · 2026-12-20T01:17:42Z

The 70-hour guard registered mg4_cvc_enh_v1 at 2026-12-20T01:17:38.750043+00:00 with registered training source 1e2911a7d1812f3b196843067f83b79cdd6b3178. The launch revision is c2812b64b2fefa7af0d0d5c76b574e8c8de6a656. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25 and flip coefficient 0.5 where enabled. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d. [Details](TASK-015_enhanced_and_sonly.md).

## Verify first answers for q9_cvc_enh_v1 · 2026-12-20T01:17:56Z

Qwen3.5-9B with CausalDDx-Enhanced produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,146 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-015_enhanced_and_sonly.md).

## Pair clinical outcomes for q9_cvc_enh_v1 · 2026-12-20T01:18:49Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 cd035b002f9054bf83be27b16f3a15508725699e36647c336c52dd28bc22665b. [Details](TASK-015_enhanced_and_sonly.md).

## mg4_cvc_enh_v1 step=3 elapsed=0.063h · 2026-12-20T01:22:16Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.04%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,628 tokens. Mean update time was 12.17 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING. [Details](TASK-015_enhanced_and_sonly.md).

## Audit eight-card utilization through 2026-12-20T01:24Z · 2026-12-20T01:24:32Z

On all eight cards the latest time-weighted hour spans 71.41–85.42% utilization. The longest sampled interval continuously below 70% on any card was 392.39 s. The lowest complete rolling hour since TASK-015 monitoring began was 69.51%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 125.04 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-015_gpu.md).

## mg4_cvc_enh_v1 step=180 elapsed=0.537h · 2026-12-20T01:50:43Z

Verified 180 optimizer updates and 46,080 sampled responses. Mean training accuracy was 76.13%, with 4 invalid traces and 0 at the token limit. The ranks generated 2,834,339 tokens. Mean update time was 9.66 seconds. Highest policy allocation was 32.90 GiB. Status RUNNING. [Details](TASK-015_enhanced_and_sonly.md).

## mg4_cvc_enh_v1 step=200 elapsed=0.592h · 2026-12-20T01:54:00Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.32%, with 4 invalid traces and 0 at the token limit. The ranks generated 3,153,952 tokens. Mean update time was 9.66 seconds. Highest policy allocation was 32.90 GiB. Status RUNNING. [Details](TASK-015_enhanced_and_sonly.md).

## mg4_cvc_enh_v1 step=376 elapsed=1.067h · 2026-12-20T02:22:32Z

Verified 376 optimizer updates and 96,256 sampled responses. Mean training accuracy was 77.32%, with 4 invalid traces and 0 at the token limit. The ranks generated 5,980,621 tokens. Mean update time was 9.68 seconds. Highest policy allocation was 32.90 GiB. Status RUNNING. [Details](TASK-015_enhanced_and_sonly.md).

## Audit eight-card utilization through 2026-12-20T02:24Z · 2026-12-20T02:24:57Z

On all eight cards the latest time-weighted hour spans 58.34–89.83% utilization. The longest sampled interval continuously below 70% on any card was 392.39 s. The lowest complete rolling hour since TASK-015 monitoring began was 55.13%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3308.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-015_gpu.md).

## mg4_cvc_enh_v1 step=400 elapsed=1.132h · 2026-12-20T02:26:28Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.47%, with 4 invalid traces and 0 at the token limit. The ranks generated 6,361,707 tokens. Mean update time was 9.68 seconds. Highest policy allocation was 32.90 GiB. Status RUNNING. [Details](TASK-015_enhanced_and_sonly.md).

## mg4_cvc_enh_v1 step=582 elapsed=1.607h · 2026-12-20T02:55:00Z

Verified 582 optimizer updates and 148,992 sampled responses. Mean training accuracy was 78.24%, with 4 invalid traces and 0 at the token limit. The ranks generated 9,249,572 tokens. Mean update time was 9.58 seconds. Highest policy allocation was 32.91 GiB. Status RUNNING. [Details](TASK-015_enhanced_and_sonly.md).

## mg4_cvc_enh_v1 step=600 elapsed=1.656h · 2026-12-20T02:57:53Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.34%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,534,127 tokens. Mean update time was 9.58 seconds. Highest policy allocation was 32.91 GiB. Status COMPLETED. [Details](TASK-015_enhanced_and_sonly.md).

## Start mg4_cvc_enh_v1 clinical evaluation · 2026-12-20T02:58:13Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-015_enhanced_and_sonly.md).

## Start q9_sonly_v1 · 2026-12-20T03:12:16Z

The 70-hour guard registered q9_sonly_v1 at 2026-12-20T03:12:14.619521+00:00 with registered training source 1e2911a7d1812f3b196843067f83b79cdd6b3178. The launch revision is c2812b64b2fefa7af0d0d5c76b574e8c8de6a656. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25 and flip coefficient 0.5 where enabled. Reader support. The paired intervention flag is False. The training recipe is a2b43d6436d739628117046cc316dea12ab26a9a80acc3391fbba71c11fa316c. [Details](TASK-015_enhanced_and_sonly.md).

## Verify first answers for mg4_cvc_enh_v1 · 2026-12-20T03:12:31Z

MedGemma-4B with CausalDDx-Enhanced produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,240 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-015_enhanced_and_sonly.md).

## Pair clinical outcomes for mg4_cvc_enh_v1 · 2026-12-20T03:13:24Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 8b84738605b9c4a47bcf9493ffbcb88aefe23df2ac8c10f18dff56971ceccabc. [Details](TASK-015_enhanced_and_sonly.md).

## q9_sonly_v1 step=3 elapsed=0.048h · 2026-12-20T03:16:00Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.12%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,321 tokens. Mean update time was 10.77 seconds. Highest policy allocation was 41.81 GiB. Status RUNNING. [Details](TASK-015_enhanced_and_sonly.md).

## Audit eight-card utilization through 2026-12-20T03:25Z · 2026-12-20T03:25:10Z

On all eight cards the latest time-weighted hour spans 61.51–77.08% utilization. The longest sampled interval continuously below 70% on any card was 392.39 s. The lowest complete rolling hour since TASK-015 monitoring began was 55.13%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 6921.45 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-015_gpu.md).

## q9_sonly_v1 step=200 elapsed=0.517h · 2026-12-20T03:43:56Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 81.22%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,061,236 tokens. Mean update time was 8.58 seconds. Highest policy allocation was 42.20 GiB. Status RUNNING. [Details](TASK-015_enhanced_and_sonly.md).

## q9_sonly_v1 step=400 elapsed=0.977h · 2026-12-20T04:11:36Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 82.19%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,159,179 tokens. Mean update time was 8.43 seconds. Highest policy allocation was 42.20 GiB. Status RUNNING. [Details](TASK-015_enhanced_and_sonly.md).

## Audit eight-card utilization through 2026-12-20T04:25Z · 2026-12-20T04:25:05Z

On all eight cards the latest time-weighted hour spans 77.80–89.01% utilization. The longest sampled interval continuously below 70% on any card was 392.39 s. The lowest complete rolling hour since TASK-015 monitoring began was 55.13%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 8032.60 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-015_gpu.md).

## q9_sonly_v1 step=600 elapsed=1.432h · 2026-12-20T04:38:56Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 82.82%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,179,166 tokens. Mean update time was 8.35 seconds. Highest policy allocation was 42.20 GiB. Status COMPLETED. [Details](TASK-015_enhanced_and_sonly.md).

## Start q9_sonly_v1 clinical evaluation · 2026-12-20T04:39:16Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-015_enhanced_and_sonly.md).

## Start mg4_sonly_v1 · 2026-12-20T04:52:32Z

The 70-hour guard registered mg4_sonly_v1 at 2026-12-20T04:52:30.207992+00:00 with registered training source 1e2911a7d1812f3b196843067f83b79cdd6b3178. The launch revision is c2812b64b2fefa7af0d0d5c76b574e8c8de6a656. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25 and flip coefficient 0.5 where enabled. Reader support. The paired intervention flag is False. The training recipe is f4b3761f7314a1a77ed6c720bd26c4c389b47552f113e3163adc0e87fa411747. [Details](TASK-015_enhanced_and_sonly.md).

## Verify first answers for q9_sonly_v1 · 2026-12-20T04:52:47Z

Qwen3.5-9B with S-Only-GRPO produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,161 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-015_enhanced_and_sonly.md).

## Pair clinical outcomes for q9_sonly_v1 · 2026-12-20T04:53:22Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 bab1ed3773e5c24035b3097e4880961e1a993c937d820699f44734d0b697bcf4. [Details](TASK-015_enhanced_and_sonly.md).

## mg4_sonly_v1 step=3 elapsed=0.042h · 2026-12-20T04:55:50Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.17%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,561 tokens. Mean update time was 10.00 seconds. Highest policy allocation was 29.41 GiB. Status RUNNING. [Details](TASK-015_enhanced_and_sonly.md).

## mg4_sonly_v1 step=200 elapsed=0.470h · 2026-12-20T05:21:31Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.34%, with 2 invalid traces and 0 at the token limit. The ranks generated 3,151,250 tokens. Mean update time was 7.85 seconds. Highest policy allocation was 32.63 GiB. Status RUNNING. [Details](TASK-015_enhanced_and_sonly.md).

## Audit eight-card utilization through 2026-12-20T05:25Z · 2026-12-20T05:25:06Z

On all eight cards the latest time-weighted hour spans 74.18–76.36% utilization. The longest sampled interval continuously below 70% on any card was 392.39 s. The lowest complete rolling hour since TASK-015 monitoring began was 55.13%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 8032.60 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-015_gpu.md).

## mg4_sonly_v1 step=400 elapsed=0.896h · 2026-12-20T05:47:07Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.67%, with 3 invalid traces and 0 at the token limit. The ranks generated 6,372,798 tokens. Mean update time was 7.75 seconds. Highest policy allocation was 32.88 GiB. Status RUNNING. [Details](TASK-015_enhanced_and_sonly.md).

## Queue the fixed weight and seed study after transfer · 2026-12-20T06:01:02Z

[Feedback 017](../FEEDBACK/017_audit_t013_t015_and_dispatch_t016.md) and [TASK-016](../TASKS/016_contrastive_flip_pareto_and_3seed_confirmation.md) were received while the last support-only policy was training. Finish the current 600 updates, clinical evaluation and full mechanism analysis, then complete and sign the unchanged 16-model cross-specialty evaluation. Only then begin the fixed 0.15 weight and the matched Qwen replications. No new arm enters the original transfer matrix. The new clinical comparisons are retrospective because earlier results informed this hypothesis. Neither the clinical nor transfer evaluations will select a weight, policy or horizon. The two new transfer arms are specified before the original transfer evaluation and will be reported separately.

The three training recipe hashes match the new instruction. Both 78,012-entry cache files match the signed recipes. Verify exact historical prompt order and rollout seeding for each new stream before launch. The nominal follow-up duration exceeds the remaining session time. Preserve full restart state and recheck instructions at handoff. Task SHA-256 33e87950bfdd94d7010ada9299b15cf9e73639bf49116fc692492996f44b9d07. Feedback SHA-256 2c01b6894b5b94af2a88f6818615577eefc20a4c8ff9eca83e514676ff8b521d.

As an additional check on the frozen reader audit, a separate CPU implementation grouped ties by score and counted rank wins from pairs of frequency tables. It reproduced 2,450 nondegenerate training and 4,886 held-out statistics across both families, including individual concepts, macro eligibility, the constant-polarity check and the exact training decision. The two runs followed their respective signed results. Program 8a10f23eebca7e787942f65f383b81fd21b6a44d6842eee76770e06ae1f30c8f. Training guard 0087699a841eb3e33a59ca86c817d50c30d9d9ae8b5c85447edf9ddbc49da2f8. Held-out guard f569093094d9a5772895b3fb3eb025e0a016921b731daf24b34926b60e29d7e0.

## mg4_sonly_v1 step=600 elapsed=1.318h · 2026-12-20T06:12:30Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.51%, with 3 invalid traces and 0 at the token limit. The ranks generated 9,583,545 tokens. Mean update time was 7.69 seconds. Highest policy allocation was 32.88 GiB. Status COMPLETED. [Details](TASK-015_enhanced_and_sonly.md).

## Start mg4_sonly_v1 clinical evaluation · 2026-12-20T06:12:49Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-015_enhanced_and_sonly.md).

## Audit eight-card utilization through 2026-12-20T06:25Z · 2026-12-20T06:25:15Z

On all eight cards the latest time-weighted hour spans 70.53–74.28% utilization. The longest sampled interval continuously below 70% on any card was 392.39 s. The lowest complete rolling hour since TASK-015 monitoring began was 55.13%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 8032.60 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-015_gpu.md).

## Verify first answers for mg4_sonly_v1 · 2026-12-20T06:27:09Z

MedGemma-4B with S-Only-GRPO produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,650 invalid responses and the structured prompt yielded 1. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-015_enhanced_and_sonly.md).

## Pair clinical outcomes for mg4_sonly_v1 · 2026-12-20T06:27:43Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 5237733d1cd39116b636d8ec9c888a42eef7fefb647f69767b030cf0ba180c34. [Details](TASK-015_enhanced_and_sonly.md).

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-20T06:29:08Z

For each family, compare the enhanced decoder with the support-only decoder and separately with the outcome-only decoder. Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. Existing outcome-only measurements retain their original file hashes. This retrospective protocol uses only the frozen two-backbone clinical cohort. There is no model selection. [Details](TASK-015_enhanced_and_sonly.md).

## Bind six policies to the first structured diagnosis responses · 2026-12-20T06:29:38Z

The two enhanced, two support-only and two outcome-only policies share identical questions within each family. The frozen extraction covers 2,370 case traces. Each reference mapping agrees with the historical assignment. [Details](TASK-015_enhanced_and_sonly.md).

## Seal the pure text inversion measurements · 2026-12-20T06:32:41Z

The four policies returned 1,580 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers. [Details](TASK-015_enhanced_and_sonly.md).

## Seal the own visual intervention measurements · 2026-12-20T06:35:38Z

The four policies returned 1,580 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers. [Details](TASK-015_enhanced_and_sonly.md).

## Seal the full visual crossover before scoring · 2026-12-20T06:42:29Z

The eight ranks returned all 112 shards. Of 5,530 assigned slots, 5,530 admit interventions. The same edited tensor hashes were verified before and after each decoder change. The unit of inference is the lesion. Multiple decoder responses to the same case do not count as independent samples. [Details](TASK-015_enhanced_and_sonly.md).

## Check calibration drift, checklist coverage and fixed-input effects · 2026-12-20T06:43:39Z

Paid SkinCon false-present reward rates were Qwen Enhanced 190/636 (29.87%), MedGemma Enhanced 301/970 (31.03%). Among the four comparisons on the joint-correct cases, 0/4 fixed-input decoder intervals were wholly positive for the gold-probability contrast. These are single-seed, retrospective comparisons. The prespecified transfer study remains separate. [Details](TASK-015_enhanced_and_sonly.md).

## Audit eight-card utilization through 2026-12-20T06:43Z · 2026-12-20T06:43:52Z

On all eight cards the latest time-weighted hour spans 61.12–63.63% utilization. The longest sampled interval continuously below 70% on any card was 392.39 s. The lowest complete rolling hour since TASK-015 monitoring began was 55.13%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 8032.60 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-015_gpu.md).
