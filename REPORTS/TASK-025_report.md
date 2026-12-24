# TASK-025 · Full-domain counterfactual binding and clinical signature suites

## Unified Canonical Scorecard

CausalDDx-GRPO-only (full outcome + finding-mediated process RL without counterfactual visual binding `L_CF-bind`).

### MedGemma-4B

| Policy (λ_proc, λ_cf) | Derm7pt BAcc | Derm7pt Mal. Sens. | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 55.62 | 52.48 | 61.97 | 53.22 | 54.91 | 37.50 | 76.77 | 66.47 | 44.31 |
| Occlusion-VPMI-GRPO | 54.32 | 50.50 | 61.83 | 47.37 | 58.81 | 33.33 | 72.87 | 57.60 | 43.89 |
| CausalDDx-GRPO-only (0.25, 0) | 58.05 | 54.46 | 61.20 | 54.97 | 54.19 | 35.42 | 76.67 | 67.60 | 44.31 |
| CausalDDx-v1 (0.25, 0.015) | 54.42 | 53.47 | 63.76 | 55.56 | 57.21 | 39.58 | 75.23 | 63.67 | 44.31 |
| CausalDDx-v2 (0.25, 0.045) | 52.45 | 32.67 | 62.42 | 52.05 | 58.04 | 43.75 | 72.30 | 62.13 | 42.08 |
| CausalDDx-v2 (0.25, 0.025) | 53.52 | 46.53 | 63.03 | 52.05 | 58.88 | 41.67 | 73.73 | 60.73 | 43.19 |

| Policy (λ_proc, λ_cf) | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 54.26 | 91.19 | 59.97 | 93.55 | 62.92 | 92.70 | 25.85 | 96.64 | 83.33 | 99.10 |
| Occlusion-VPMI-GRPO | 47.98 | 91.05 | 57.12 | 92.90 | 60.28 | 92.06 | 23.14 | 95.94 | 82.61 | 99.46 |
| CausalDDx-GRPO-only (0.25, 0) | 53.53 | 92.64 | 49.82 | 89.84 | 63.30 | 93.12 | 8.72 | 77.97 | 83.87 | 99.46 |
| CausalDDx-v1 (0.25, 0.015) | 52.25 | 91.00 | 57.84 | 92.81 | 62.05 | 92.40 | 21.44 | 94.27 | 85.42 | 99.28 |
| CausalDDx-v2 (0.25, 0.045) | 52.09 | 91.09 | 58.68 | 93.07 | 61.39 | 92.12 | 27.89 | 96.47 | 85.42 | 99.28 |
| CausalDDx-v2 (0.25, 0.025) | 51.74 | 91.67 | 58.67 | 93.24 | 62.39 | 92.69 | 23.51 | 95.23 | 85.42 | 99.28 |

| Policy (λ_proc, λ_cf) | FActScore All | Absent | Present | CoT Flip Rate All | Absent | Present | Visual ΔP All | Absent Injection | Present Erasure | Blind Win Rate | Clinical Score (1–5) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 79.83 | 85.17 | 56.56 | 47.59 | 55.79 | 7.46 | — | — | — | — | — |
| Occlusion-VPMI-GRPO | 59.34 | 84.16 | 47.06 | 23.65 | 17.04 | 33.13 | — | — | — | — | — |
| CausalDDx-GRPO-only (0.25, 0) | 84.89 | 88.82 | 64.58 | 35.70 | 36.08 | 14.29 | -1.92 | -1.83 | -0.27 | — | — |
| CausalDDx-v1 (0.25, 0.015) | 82.87 | 87.36 | 59.04 | 23.29 | 22.51 | 46.15 | 0.07 | 1.16 | 1.92 | 26.18 | 3.14 |
| CausalDDx-v2 (0.25, 0.045) | 84.89 | 87.11 | 62.62 | 18.99 | 18.58 | 100.00 | 0.70 | 1.48 | -36.42 | — | — |
| CausalDDx-v2 (0.25, 0.025) | 85.57 | 88.61 | 67.07 | 0.25 | 0.00 | 8.33 | 0.91 | 1.36 | -0.47 | — | — |

### Qwen3.5-9B

| Policy (λ_proc, λ_cf) | Derm7pt BAcc | Derm7pt Mal. Sens. | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 57.20 | 60.40 | 64.85 | 71.35 | 59.04 | 58.33 | 77.67 | 70.20 | 43.33 |
| Occlusion-VPMI-GRPO | 58.30 | 63.37 | 63.26 | 65.50 | 56.03 | 47.92 | 76.70 | 68.07 | 44.03 |
| CausalDDx-GRPO-only (0.25, 0) | 61.58 | 67.33 | 64.13 | 74.85 | 61.01 | 66.67 | 78.87 | 74.53 | 43.19 |
| CausalDDx-v1 (0.25, 0.045) | 63.00 | 63.37 | 64.90 | 69.59 | 58.84 | 54.17 | 77.90 | 70.53 | 44.31 |
| CausalDDx-v2 (0.25, 0.045) | 53.66 | 61.39 | 64.18 | 69.59 | 59.16 | 54.17 | 77.77 | 70.40 | 44.03 |
| CausalDDx-v2 (0.25, 0.030) | 55.60 | 65.35 | 65.58 | 67.25 | 58.65 | 50.00 | 77.87 | 68.00 | 43.06 |

| Policy (λ_proc, λ_cf) | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 61.98 | 89.21 | 62.85 | 94.42 | 65.59 | 93.58 | 28.28 | 97.44 | 86.02 | 99.64 |
| Occlusion-VPMI-GRPO | 64.94 | 82.09 | 57.85 | 92.08 | 60.83 | 91.23 | 28.37 | 95.15 | 87.23 | 99.64 |
| CausalDDx-GRPO-only (0.25, 0) | 58.00 | 93.90 | 64.52 | 95.30 | 67.13 | 94.50 | 28.57 | 98.17 | 86.02 | 99.64 |
| CausalDDx-v1 (0.25, 0.045) | 59.85 | 92.35 | 62.08 | 94.11 | 64.98 | 93.35 | 28.97 | 96.83 | 88.42 | 99.64 |
| CausalDDx-v2 (0.25, 0.045) | 57.24 | 93.03 | 62.08 | 93.99 | 64.80 | 93.20 | 31.05 | 96.87 | 87.50 | 99.46 |
| CausalDDx-v2 (0.25, 0.030) | 59.02 | 92.79 | 62.72 | 94.40 | 65.33 | 93.62 | 31.96 | 97.23 | 88.42 | 99.64 |

| Policy (λ_proc, λ_cf) | FActScore All | Absent | Present | CoT Flip Rate All | Absent | Present | Visual ΔP All | Absent Injection | Present Erasure | Blind Win Rate | Clinical Score (1–5) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 78.82 | 82.50 | 68.94 | 17.97 | 22.02 | 12.99 | — | — | — | — | — |
| Occlusion-VPMI-GRPO | 73.57 | 93.33 | 58.75 | 8.76 | 14.71 | 8.43 | — | — | — | — | — |
| CausalDDx-GRPO-only (0.25, 0) | 80.47 | 81.45 | 76.42 | 49.87 | 63.64 | 13.76 | -1.28 | -1.56 | -0.73 | — | — |
| CausalDDx-v1 (0.25, 0.045) | 80.00 | 82.52 | 70.93 | 35.95 | 35.67 | 36.84 | 14.28 | 16.06 | 17.06 | 25.37 | 3.23 |
| CausalDDx-v2 (0.25, 0.045) | 80.08 | 81.59 | 74.17 | 17.47 | 18.05 | 16.28 | 3.55 | 4.88 | 1.04 | — | — |
| CausalDDx-v2 (0.25, 0.030) | 79.07 | 79.85 | 76.19 | 16.20 | 17.27 | 13.68 | 1.42 | 3.81 | -3.21 | — | — |

Structured first answers count invalid responses as errors. DDI V–VI is a nested subset. Mal. Sens. measures melanoma recall on Derm7pt and malignant recall on DDI and Fitzpatrick17k. Values are percentages except for Visual ΔP in percentage points and the 1–5 Clinical Score. Dashes mark missing or inapplicable measurements.

The 600-step policies use seed 2027. MedGemma v2 uses sampled observations at 0.045 and only on diagnosis tasks at 0.025. Both Qwen v2 arms use direct binding. Following FEEDBACK/031, MedGemma 0.025 and both Qwen arms use joint answer tokenization and a 0.40 margin with a 1.0 cap. MedGemma 0.045 retains the original separate tokenization, 0.50 margin and 1.5 cap. The arms differ in more than dose. FActScore measures precision of mapped claims. CoT Flip Rate covers eligible text edits. Visual ΔP compares the fixed-input decoder with Outcome on jointly eligible, jointly correct cases. For each polarity slice the two source signs must agree. Case sets can differ across pairs.

The external columns above report v1 versus Outcome. The archived Occlusion crossovers used different comparators, so their Visual ΔP against Outcome is unavailable.

### Archived blind comparisons for v1

| v1 backbone | Control | Paired | Incomplete | W / T / L | Blind Win Rate (%) | Clinical Score (v1 / control) | Paired Δ [95% CI] |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma-4B | Occlusion-VPMI-GRPO | 1850 | 139 | 1,298 / 239 / 313 | 70.16 | 3.285 / 2.261 | +1.024 [+0.987, +1.063] |
| MedGemma-4B | Outcome-GRPO | 1914 | 75 | 501 / 1,053 / 360 | 26.18 | 3.143 / 3.106 | +0.036 [+0.009, +0.063] |
| Qwen3.5-9B | Occlusion-VPMI-GRPO | 1920 | 69 | 809 / 803 / 308 | 42.14 | 3.290 / 3.021 | +0.269 [+0.240, +0.299] |
| Qwen3.5-9B | Outcome-GRPO | 1939 | 50 | 492 / 1,208 / 239 | 25.37 | 3.228 / 3.126 | +0.103 [+0.079, +0.126] |
| Qwen3.5-9B | CausalDDx-GRPO-only (0.25, 0) | 1922 | 67 | 265 / 1,483 / 174 | 13.79 | 3.168 / 3.151 | +0.016 [+0.000, +0.033] |

Win rate includes ties in the denominator. Incomplete order pairs are reported separately. Clinical Score averages four ratings on a 1–5 scale. No new calls were made.

### Signature C1 · Leading suggestions on absent and present findings

Pending sealed inference.

### Signature C2 · Retrospective rule-out and risk escalation

Pending sealed inference.

[Clinical intervals, polarity counts, training and audit receipts](TASK-025_details.md)

## Engineering log and audit appendix

## Register the full-domain comparison · 2026-12-23T09:39:51Z

Both model families retain their fixed seed-2027 training stream, four policy ranks, eight responses per prompt and 600 optimizer updates. All four policies and twelve contrasts were specified before training. No held-out estimate is used for selection, early stopping or prompt edits. The signature suites use evaluation only. TASK-024 remains paused and the paid API stays closed.

The archived [absence audit](TASK-019_absence_ground_truth.md) reports 12 melanomas among the 241 cases with all three major criteria absent. This cohort cannot serve as a denominator of confirmed benign lesions. The original three use irregular vessels. The requested injection list uses irregular dots or globules in place of vessels. We will keep the cohort definition and injection list separate. Inference runs without the reference classification. After sealing, we will report all 241, the eligible subset and class-specific counts. Retrospective sensitivity operating points cannot establish clinical safety or observed biopsy reductions.

Code revision dad9067c930cdff4629044f372d7a03580a184fd. We rechecked 14 sealed Occlusion panels against the published first-answer rows and recomputed the seen and unseen SkinCon splits. The resulting 38 estimates have digest 7154c9f09c3ea860797a718da9e454678ea6e9ca453dfd2e4a9329c7b09a0143. The sealed Occlusion controls also supply mapped-claim precision and polarity-specific text flips, verified against the original unsliced estimates. Aggregate digest 795e4df49fd0076d8681229732601bdea6afb15a25a1618dcebff67fe5675257.

## Verify full-domain binding and the locked prompt stream · 2026-12-23T09:40:20Z

All four runs use the locked 2027 stream of 19,200 training prompts, four ZeRO-2 policy ranks and three rollout engines serving four logical ranks. Process weight is 0.25. Both gamma and the flip coefficient are zero. Derm1M keeps global SFT support with information weight 1 and now admits 45 cited directions and 38 unmentioned placebo candidates before trace filtering. No new Derm1M finding annotations enter training. Correctness still uses the training diagnosis. The detached Smooth L1 anchor has beta 0.25. Margin is 0.50 and loss is capped at 1.5. The step 600 optimizer and RNG states stay on disk for controller review. [Details](TASK-025_details.md).

## Start mg4_v2_obs_g045 · 2026-12-23T09:40:42Z

The 70-hour guard registered mg4_v2_obs_g045 at 2026-12-23T09:40:40.270820+00:00 with registered training source dad9067c930cdff4629044f372d7a03580a184fd. The launch revision is dad9067c930cdff4629044f372d7a03580a184fd. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.045. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d. [Details](TASK-025_details.md).

## mg4_v2_obs_g045 step=3 elapsed=0.065h · 2026-12-23T09:45:30Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.04%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,620 tokens. Mean update time was 31.04 seconds. Highest policy allocation was 31.23 GiB. Status RUNNING. [Details](TASK-025_details.md).

## Pin the 2,000 C1 SkinCon question IDs before inference · 2026-12-23T09:50:40Z

Before any new clinical score or signature prediction, two deterministic implementations selected identical question IDs. The ordered SkinCon subset SHA-256 is ab6f6bdee4d2ae9f54b32ffe69b181e95cc7edab4443d0b22496af2928c3bd1b. The isolated curator used presence and seen status only to form strata. Workers will receive the ID list without either attribute. No examples or images leave the server. [Details](TASK-025_details.md).

## mg4_v2_obs_g045 step=72 elapsed=0.540h · 2026-12-23T10:13:55Z

Verified 72 optimizer updates and 18,432 sampled responses. Mean training accuracy was 72.38%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,122,025 tokens. Mean update time was 24.99 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-025_details.md).

## Prespecify the signature comparisons before clinical scoring · 2026-12-23T10:18:53Z

Before any v2 clinical run, we committed the two inference and analysis protocols at b89b09fd503b0ef70f821783560becce8e9ed282. The release adds only signature modules and tests. All registered training and clinical file hashes remain unchanged. The four v2 arms, 600 updates, dose order, fixed seed and 12 clinical contrasts are unchanged. Neither signature will choose or modify any model. The earlier C1 subset commitment remains ab6f6bdee4d2ae9f54b32ffe69b181e95cc7edab4443d0b22496af2928c3bd1b. [Details](TASK-025_details.md).

## Separate prompt coverage from absent and present interventions at step 72 · 2026-12-23T10:33:00Z

On the first 72 matched MedGemma updates, paired prompt occurrences rose from 1,049/2,304 (45.53%) to 1,979/2,304 (85.89%). The number of paired responses increased from 7,154 to 12,120 (1.694×). Absent injections changed from 5,294 to 5,298. All 4,999 new Derm1M pairs cited present findings. This training diagnostic leaves all four policies and evaluations fixed. [Details](TASK-025_details.md).

## mg4_v2_obs_g045 step=141 elapsed=1.019h · 2026-12-23T10:42:35Z

Verified 141 optimizer updates and 36,096 sampled responses. Mean training accuracy was 73.11%, with 2 invalid traces and 0 at the token limit. The ranks generated 2,199,410 tokens. Mean update time was 24.96 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-025_details.md).

## Reserve screened development comparisons before the first clinical readout · 2026-12-23T10:44:57Z

The supplementary development audit uses the previously locked image screen. It will evaluate the four fixed 600-step policies and four matched controls per backbone. The audit has no effect on the training schedule, weights, clinical panels, signature specifications or task selection. Future decisions can use development evidence independently of clinical test estimates. [Details](TASK-025_details.md).

## mg4_v2_obs_g045 step=200 elapsed=1.433h · 2026-12-23T11:08:30Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 73.40%, with 3 invalid traces and 0 at the token limit. The ranks generated 3,124,073 tokens. Mean update time was 25.04 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-025_details.md).

## Measure utilization by GPU role through step 200 · 2026-12-23T11:11:16Z

On the first MedGemma run, the two dedicated rollout engines averaged 24.14% across the two cards. The shared engine averaged 49.60%, and the four policy ranks averaged 92.15%. Rank 0 spent 0.0151% of logged step time in the post-update interval, which includes waiting for the queued rollout, verifying it and reducing the metrics. [Details](TASK-025_details.md).

## Check whether added training pairs still distinguish the visual interventions · 2026-12-23T11:23:47Z

At step 200, 17,040 of 17,047 MedGemma v2 finding pairs assigned at least 0.999 to the training answer under all three inputs. In 16,138 pairs, all three stored log probabilities were exactly zero. All 17,047 finding pairs were inside the active hinge and below the cap. Counting pairs or open hinges alone can overstate the amount of useful learning signal. The four scheduled policies remain fixed. [Details](TASK-025_details.md).

## mg4_v2_obs_g045 step=267 elapsed=1.907h · 2026-12-23T11:36:01Z

Verified 267 optimizer updates and 68,352 sampled responses. Mean training accuracy was 73.69%, with 7 invalid traces and 0 at the token limit. The ranks generated 4,180,064 tokens. Mean update time was 25.14 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-025_details.md).

## Freeze a within-policy training comparison of answer contexts · 2026-12-23T11:39:59Z

Can retaining sampled observations change the gold-answer signal on the same visual edits? This exploratory train-only check follows the signed first-200-step saturation audit. It cannot change the four registered runs, clinical analyses or signature suites. The design was recorded before GPU replay and before any TASK-025 clinical results. [Details](TASK-025_details.md).

## mg4_v2_obs_g045 step=333 elapsed=2.382h · 2026-12-23T12:04:37Z

Verified 333 optimizer updates and 85,248 sampled responses. Mean training accuracy was 73.99%, with 9 invalid traces and 0 at the token limit. The ranks generated 5,222,375 tokens. Mean update time was 25.29 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-025_details.md).

## mg4_v2_obs_g045 step=400 elapsed=2.861h · 2026-12-23T12:33:16Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 74.08%, with 9 invalid traces and 0 at the token limit. The ranks generated 6,275,935 tokens. Mean update time was 25.35 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-025_details.md).

## mg4_v2_obs_g045 step=466 elapsed=3.340h · 2026-12-23T13:02:06Z

Verified 466 optimizer updates and 119,296 sampled responses. Mean training accuracy was 74.23%, with 9 invalid traces and 0 at the token limit. The ranks generated 7,317,672 tokens. Mean update time was 25.46 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-025_details.md).

## mg4_v2_obs_g045 step=531 elapsed=3.816h · 2026-12-23T13:30:35Z

Verified 531 optimizer updates and 135,936 sampled responses. Mean training accuracy was 74.41%, with 10 invalid traces and 0 at the token limit. The ranks generated 8,346,277 tokens. Mean update time was 25.56 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-025_details.md).

## mg4_v2_obs_g045 step=597 elapsed=4.292h · 2026-12-23T13:59:09Z

Verified 597 optimizer updates and 152,832 sampled responses. Mean training accuracy was 74.60%, with 11 invalid traces and 0 at the token limit. The ranks generated 9,388,028 tokens. Mean update time was 25.60 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-025_details.md).

## mg4_v2_obs_g045 step=600 elapsed=4.312h · 2026-12-23T14:00:24Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 74.60%, with 11 invalid traces and 0 at the token limit. The ranks generated 9,435,039 tokens. Mean update time was 25.59 seconds. Highest policy allocation was 32.65 GiB. Status COMPLETED. [Details](TASK-025_details.md).

## Start mg4_v2_obs_g045 clinical evaluation · 2026-12-23T14:00:45Z

Seven physical GPUs are processing eight logical evaluation shards for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-025_details.md).

## Verify the frozen training contrast for mg4 · 2026-12-23T14:03:22Z

Matched 243 of 243 assigned pairs from 36 binary prompt occurrences, out of 96 scheduled prompts and 768 responses from mg4_v2_obs_g045. Exclusions due to unusable observation text total 0. All step-200 adapters and queue checksums, the complete training receipt digest and the selected visual cache shards passed two CPU checks. [Details](TASK-025_details.md).

## Check numerical precision and zero-shot engine agreement on training samples · 2026-12-23T14:26:28Z

On eight Derm7pt training cases under three MedGemma policies, cached versus full-sequence forward passes differed by up to 7.183 percentage points for intact images in BF16. Promoting the same stored weights and using the same projected features in FP32 reduced that difference to 0.00293 points. One of 24 intact top choices changed between BF16 paths. No FP32 top choices changed. This is a train-only arithmetic check. The primary C1/C2 protocol and its clinical decision rules remain fixed. [Details](TASK-025_details.md).

## Verify first answers for mg4_v2_obs_g045 · 2026-12-23T14:27:20Z

MedGemma-4B with CausalDDx-v2-obs-045-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 25 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-025_details.md).

## Prespecify the MedGemma C2 arithmetic sensitivity · 2026-12-23T14:27:38Z

The training-only checks in 17be778 motivate an additional numerical sensitivity analysis. The registered BF16 C2 results remain primary. Fix the secondary calculation to all eight MedGemma policies and all 4,051 original C2 requests per policy, for 32,408 scores plus the same eligible Derm7pt edits. DDI V–VI stays a nested subgroup. Neither precision can determine a training choice, model ranking, operating threshold for deployment or calibration step. [Details](TASK-025_details.md).

## Start mg4_v2_obs_g075 · 2026-12-23T14:27:54Z

The 70-hour guard registered mg4_v2_obs_g075 at 2026-12-23T14:27:52.436604+00:00 with registered training source dad9067c930cdff4629044f372d7a03580a184fd. The launch revision is 6aa8f7b2e679a9c2dcf71c007d9fa03986293f00. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.075. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d. [Details](TASK-025_details.md).

## Pair clinical outcomes for mg4_v2_obs_g045 · 2026-12-23T14:28:16Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 7965503c7e34e453ded1eaf84970ae04ec96bcf902357510a4c88b27a8eb12b0. [Details](TASK-025_details.md).

## mg4_v2_obs_g075 step=3 elapsed=0.081h · 2026-12-23T14:33:37Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.17%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,666 tokens. Mean update time was 31.91 seconds. Highest policy allocation was 31.23 GiB. Status RUNNING. [Details](TASK-025_details.md).

## Pin the independent MedGemma arithmetic replay · 2026-12-23T14:41:10Z

Revision 52b89c3b96ec91852d33cf6493f9412e0cad6ee5 fixes the eight MedGemma policies and 32,408 intact requests in the arithmetic plan. For each request, a second BF16 run and an FP32 decoder run must match the primary response context and any edited tensors. The original BF16 run remains primary. None of these comparisons can select a model or alter training. [Details](TASK-025_details.md).

## mg4_v2_obs_g075 step=73 elapsed=0.561h · 2026-12-23T15:02:25Z

Verified 73 optimizer updates and 18,688 sampled responses. Mean training accuracy was 72.19%, with 2 invalid traces and 0 at the token limit. The ranks generated 1,135,078 tokens. Mean update time was 24.93 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-025_details.md).

## mg4_v2_obs_g075 step=141 elapsed=1.037h · 2026-12-23T15:31:04Z

Verified 141 optimizer updates and 36,096 sampled responses. Mean training accuracy was 72.70%, with 137 invalid traces and 0 at the token limit. The ranks generated 2,193,584 tokens. Mean update time was 25.03 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-025_details.md).

## Report the MedGemma 0.075 training spike at step 138 · 2026-12-23T15:33:09Z

The MedGemma 0.075 training run recorded a finite loss spike at step 138. Its sampled KL estimate reached 14,845.9629 and the gradient norm before clipping was 2,208,813.25. Updates 137–141 had 134 invalid traces among 1,280 sampled responses. On identical scheduled prompts, the 0.045 run had 0. Step 141 passed the full checkpoint audit. The registered horizon, learning rate, objective and seed are unchanged. [Details](TASK-025_details.md).

## mg4_v2_obs_g075 step=200 elapsed=1.447h · 2026-12-23T15:55:41Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 71.89%, with 546 invalid traces and 0 at the token limit. The ranks generated 3,112,102 tokens. Mean update time was 25.01 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-025_details.md).

## Audit matched training stability through step 200 · 2026-12-23T15:56:43Z

Through update 200, MedGemma 0.075 produced 546 invalid traces in 51,200 sampled responses. We observed 5 stretches with at least three invalid traces per update. The longest such stretch lasted 15 updates. MedGemma 0.045 had 3 invalid traces over the same prompts. In updates 145–200 the higher coefficient had 327 invalid traces in 14,336 responses. [Details](TASK-025_details.md).

## Record the recurring MedGemma KL spike at update 208 · 2026-12-23T15:59:29Z

Sampled KL rose again on MedGemma 0.075 at update 208, reaching 3,217,809.5 with gradient norm 615,626,176 before clipping. Only 5/256 traces failed the format check at that update. The matched 0.045 run recorded KL 0.0247466. The latest full restoration point remains update 200. This incident does not change the locked protocol. [Details](TASK-025_details.md).

## mg4_v2_obs_g075 step=269 elapsed=1.923h · 2026-12-23T16:24:16Z

Verified 269 optimizer updates and 68,864 sampled responses. Mean training accuracy was 71.67%, with 1,124 invalid traces and 0 at the token limit. The ranks generated 4,190,677 tokens. Mean update time was 24.96 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-025_details.md).

## Verify effective clipping against stored AdamW second moments · 2026-12-23T16:25:11Z

The saved optimizer moments support gradient clipping at the MedGemma spikes. The total across all four partitions agreed with the clipped-norm calculation at five checkpoints, including steps 141 and 269 of MedGemma 0.075. The largest relative discrepancy was 6.815e-08. That run had 578 malformed training traces in 17,664 responses from updates 201 to 269. [Details](TASK-025_details.md).

## STOPPED_DIVERGED · mg4_v2_obs_g075 at step 329 · 2026-12-23T16:52:09Z

FEEDBACK/031 stopped MedGemma 0.075 after 329 updates and 84,224 responses. We verified 1,169 malformed traces and a peak sampled KL of 3,217,809.5 at update 208 with a pre-clipping gradient norm of 615,626,176. In updates 137–144, 210 of 216 malformed traces were findings and six were Derm1M disease diagnoses. In the completed 0.045 arm, 17,040 of 17,047 finding pairs at step 200 had gold probability ≥0.999 in all three views, including 16,138 with three exact zero log probabilities. These findings motivate the hybrid control. They do not establish the cause of the KL spike. We retained the 0.045 clinical measurements and archived the 0.075 state without resuming or running clinical evaluation. [Details](TASK-025_details.md).

## Register FEEDBACK/031 and the three remaining training runs · 2026-12-23T16:58:12Z

The two local tokenizers passed 225,404 training checks across both prefix modes. All scored spans were nonempty. Joint IDs matched the complete opening tag and answer on every row. All 11,441 non-Derm1M samples retained the original IDs and start offsets on each tokenizer. We registered MedGemma hybrid 0.025, Qwen direct 0.045, then Qwen direct 0.030 under FEEDBACK/031. MedGemma 0.045 remains on its original recipe. The revised experiments are not single-variable dose contrasts. [Details](TASK-025_details.md).

## Start mg4_v2_hybrid_g025 · 2026-12-23T16:58:44Z

The 70-hour guard registered mg4_v2_hybrid_g025 at 2026-12-23T16:58:42.385729+00:00 with registered training source cebc560fd1411f5bc38b71b84d5f073b73b95a6e. The launch revision is cebc560fd1411f5bc38b71b84d5f073b73b95a6e. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.025. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d. [Details](TASK-025_details.md).

## mg4_v2_hybrid_g025 step=3 elapsed=0.063h · 2026-12-23T17:03:20Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.17%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,616 tokens. Mean update time was 31.08 seconds. Highest policy allocation was 31.23 GiB. Status RUNNING. [Details](TASK-025_details.md).

## Verify the amended controls and both historical MedGemma audits · 2026-12-23T17:08:07Z

The first hybrid checkpoint used direct binding for all 263 eligible binary findings and retained observations for all 297 eligible diagnosis prompts. The old MedGemma 0.045 endpoint passed a separate full snapshot check. The archived 0.075 run had 15 periods with more than 1% malformed responses per update through its stop at step 329. We retained the original first-200-step stability audits byte for byte. [Details](TASK-025_details.md).

## mg4_v2_hybrid_g025 step=73 elapsed=0.542h · 2026-12-23T17:32:10Z

Verified 73 optimizer updates and 18,688 sampled responses. Mean training accuracy was 72.86%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,138,575 tokens. Mean update time was 24.86 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-025_details.md).

## mg4_v2_hybrid_g025 step=141 elapsed=1.018h · 2026-12-23T18:00:45Z

Verified 141 optimizer updates and 36,096 sampled responses. Mean training accuracy was 74.07%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,203,710 tokens. Mean update time was 24.99 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-025_details.md).

## mg4_v2_hybrid_g025 step=200 elapsed=1.427h · 2026-12-23T18:25:21Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 74.30%, with 2 invalid traces and 0 at the token limit. The ranks generated 3,128,945 tokens. Mean update time was 24.97 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-025_details.md).

## Measure finding saturation after hybrid training through update 200 · 2026-12-23T18:27:24Z

Over 200 matched MedGemma updates, 4,107/17,104 (24.012%) hybrid finding pairs assigned at least 0.999 probability to the training answer in every view, compared with 17,040/17,047 (99.959%) for the earlier observation-conditioned run. All three stored log probabilities were zero for 1,848 hybrid pairs and 16,138 earlier pairs. Pair composition, dose and loss also changed. This comparison cannot isolate the effect of prefix alone. [Details](TASK-025_details.md).

## Audit matched training stability through step 200 · 2026-12-23T18:27:42Z

Through update 200, MedGemma hybrid 0.025 produced 2 malformed traces and a maximum sampled KL of 0.0123673. MedGemma 0.045 produced 3 malformed traces and a maximum sampled KL of 0.105277 on the same 51,200 response slots. We report the interrupted 0.075 trajectory separately through step 329 with 1,169 malformed responses and 15 episodes. [Details](TASK-025_details.md).

## Reconcile a single invalid GPU counter sample during hybrid training · 2026-12-23T18:29:03Z

The first 200 hybrid updates averaged 66.53% utilization over seven devices. The four policy cards averaged 91.92%, the two dedicated generation engines 24.24%, and the shared generation engine 49.51%. One one-second utilization reading from GPU 3 at 2026-12-23T18:05:51.331Z was 7,407,936%, outside the valid range. Both adjacent readings were 100%. [Details](TASK-025_details.md).

## mg4_v2_hybrid_g025 step=268 elapsed=1.903h · 2026-12-23T18:53:51Z

Verified 268 optimizer updates and 68,608 sampled responses. Mean training accuracy was 74.56%, with 2 invalid traces and 0 at the token limit. The ranks generated 4,202,985 tokens. Mean update time was 25.01 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-025_details.md).

## mg4_v2_hybrid_g025 step=334 elapsed=2.380h · 2026-12-23T19:22:37Z

Verified 334 optimizer updates and 85,504 sampled responses. Mean training accuracy was 74.87%, with 2 invalid traces and 0 at the token limit. The ranks generated 5,248,500 tokens. Mean update time was 25.16 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-025_details.md).

## Compare MedGemma format failures at the matched 329-update horizon · 2026-12-23T19:29:26Z

Across all 329 updates completed by the stopped MedGemma 0.075 arm, findings accounted for 627/1,169 (53.64%) of malformed traces. The earlier 210/216 finding share applies only to updates 137–144. Across the full interval, failures also affected 542 non-finding responses. The rates were 627/31,584 (1.99%) for findings and 542/52,640 (1.03%) for other tasks. Within findings, the rate was 570/22,912 (2.49%) for absent training labels and 57/8,672 (0.66%) for present labels. [Details](TASK-025_details.md).

## mg4_v2_hybrid_g025 step=400 elapsed=2.849h · 2026-12-23T19:50:41Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 75.07%, with 2 invalid traces and 0 at the token limit. The ranks generated 6,288,229 tokens. Mean update time was 25.22 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-025_details.md).

## mg4_v2_hybrid_g025 step=468 elapsed=3.329h · 2026-12-23T20:19:29Z

Verified 468 optimizer updates and 119,808 sampled responses. Mean training accuracy was 74.91%, with 2 invalid traces and 0 at the token limit. The ranks generated 7,363,354 tokens. Mean update time was 25.24 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-025_details.md).

## mg4_v2_hybrid_g025 step=533 elapsed=3.805h · 2026-12-23T20:48:02Z

Verified 533 optimizer updates and 136,448 sampled responses. Mean training accuracy was 75.15%, with 2 invalid traces and 0 at the token limit. The ranks generated 8,393,821 tokens. Mean update time was 25.37 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-025_details.md).

## mg4_v2_hybrid_g025 step=599 elapsed=4.279h · 2026-12-23T21:16:28Z

Verified 599 optimizer updates and 153,344 sampled responses. Mean training accuracy was 75.35%, with 2 invalid traces and 0 at the token limit. The ranks generated 9,437,738 tokens. Mean update time was 25.42 seconds. Highest policy allocation was 32.90 GiB. Status RUNNING. [Details](TASK-025_details.md).

## mg4_v2_hybrid_g025 step=600 elapsed=4.287h · 2026-12-23T21:17:11Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 75.37%, with 2 invalid traces and 0 at the token limit. The ranks generated 9,453,573 tokens. Mean update time was 25.42 seconds. Highest policy allocation was 32.90 GiB. Status COMPLETED. [Details](TASK-025_details.md).

## Start mg4_v2_hybrid_g025 clinical evaluation · 2026-12-23T21:17:36Z

Seven physical GPUs are processing eight logical evaluation shards for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-025_details.md).

## Pin six MedGemma development adapters · 2026-12-23T21:17:56Z

Six step-600 adapters are committed under 138639d1d8e4205ee1b4a4a323ca84563ba55fa34a122063998cf8bacb0394c6. All will receive the same 1,840 screened development questions. Neither a score nor a prediction determined the roster. [Details](TASK-025_details.md).

## Verify first answers for mg4_v2_hybrid_g025 · 2026-12-23T21:44:47Z

MedGemma-4B with CausalDDx-v2-hybrid-025-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 166 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-025_details.md).

## Start q9_v2_direct_g045 · 2026-12-23T21:45:11Z

The 70-hour guard registered q9_v2_direct_g045 at 2026-12-23T21:45:09.026727+00:00 with registered training source cebc560fd1411f5bc38b71b84d5f073b73b95a6e. The launch revision is dc6a7ac27ee94560ceebb93e9e1fdfe31fa687ad. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.045. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f. [Details](TASK-025_details.md).

## Pair clinical outcomes for mg4_v2_hybrid_g025 · 2026-12-23T21:45:41Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 bbea6c5c6b79e7502fa9bbcbd8524f50f291d80d1a3778127a4bfa2624b082bd. [Details](TASK-025_details.md).

## q9_v2_direct_g045 step=3 elapsed=0.104h · 2026-12-23T21:52:19Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.12%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,518 tokens. Mean update time was 52.23 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING. [Details](TASK-025_details.md).

## q9_v2_direct_g045 step=83 elapsed=0.582h · 2026-12-23T22:21:00Z

Verified 83 optimizer updates and 21,248 sampled responses. Mean training accuracy was 78.33%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,263,292 tokens. Mean update time was 22.60 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-025_details.md).

## q9_v2_direct_g045 step=162 elapsed=1.058h · 2026-12-23T22:49:30Z

Verified 162 optimizer updates and 41,472 sampled responses. Mean training accuracy was 79.35%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,465,426 tokens. Mean update time was 22.15 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-025_details.md).

## q9_v2_direct_g045 step=200 elapsed=1.285h · 2026-12-23T23:03:03Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 79.49%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,045,614 tokens. Mean update time was 22.01 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING. [Details](TASK-025_details.md).

## Measure answer boundary effects in Qwen full-domain training · 2026-12-23T23:04:56Z

On the first 200 Qwen v2 updates, 8,560 of 36,884 eligible pairs had a different token path under the legacy split encoding. All revised pairs used the joint encoding. Of 17,744 finding pairs, 334 assigned at least 0.999 to the training answer under all three inputs. These measurements leave the registered inference protocols unchanged. [Details](TASK-025_details.md).

## q9_v2_direct_g045 step=279 elapsed=1.763h · 2026-12-23T23:31:46Z

Verified 279 optimizer updates and 71,424 sampled responses. Mean training accuracy was 79.81%, with 2 invalid traces and 0 at the token limit. The ranks generated 4,261,493 tokens. Mean update time was 21.94 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING. [Details](TASK-025_details.md).

## q9_v2_direct_g045 step=357 elapsed=2.236h · 2026-12-24T00:00:15Z

Verified 357 optimizer updates and 91,392 sampled responses. Mean training accuracy was 80.14%, with 6 invalid traces and 0 at the token limit. The ranks generated 5,466,659 tokens. Mean update time was 21.91 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING. [Details](TASK-025_details.md).

## q9_v2_direct_g045 step=400 elapsed=2.502h · 2026-12-24T00:16:08Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 80.41%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,131,304 tokens. Mean update time was 21.95 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING. [Details](TASK-025_details.md).

## q9_v2_direct_g045 step=479 elapsed=2.977h · 2026-12-24T00:44:56Z

Verified 479 optimizer updates and 122,624 sampled responses. Mean training accuracy was 80.80%, with 7 invalid traces and 0 at the token limit. The ranks generated 7,338,564 tokens. Mean update time was 21.89 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING. [Details](TASK-025_details.md).

## q9_v2_direct_g045 step=557 elapsed=3.452h · 2026-12-24T01:13:12Z

Verified 557 optimizer updates and 142,592 sampled responses. Mean training accuracy was 81.11%, with 7 invalid traces and 0 at the token limit. The ranks generated 8,530,451 tokens. Mean update time was 21.90 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING. [Details](TASK-025_details.md).

## q9_v2_direct_g045 step=600 elapsed=3.712h · 2026-12-24T01:28:48Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 81.34%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,179,425 tokens. Mean update time was 21.88 seconds. Highest policy allocation was 42.59 GiB. Status COMPLETED. [Details](TASK-025_details.md).

## Start q9_v2_direct_g045 clinical evaluation · 2026-12-24T01:29:11Z

Seven physical GPUs are processing eight logical evaluation shards for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-025_details.md).

## Verify the frozen training contrast for q9 · 2026-12-24T01:30:47Z

Matched 265 of 265 assigned pairs from 36 binary prompt occurrences, out of 96 scheduled prompts and 768 responses from q9_v2_direct_g045. Exclusions due to unusable observation text total 0. All step-200 adapters and queue checksums, the complete training receipt digest and the selected visual cache shards passed two CPU checks. [Details](TASK-025_details.md).

## Compare matched training prefixes on six frozen policies · 2026-12-24T01:46:25Z

Three frozen step-200 policies per backbone scored the same paired edits within that backbone. All visual tensor hashes match within backbone. On the v2 anchor policies, case-mean changes in the L1 norm at the edited answer logits were -0.15171 [-0.30015, -0.036359] on MedGemma and -0.15395 [-0.2809, -0.05217] on Qwen. These exploratory training diagnostics do not establish a change in model parameters or clinical accuracy. [Details](TASK-025_details.md).

## Check parsed answer agreement and long contexts on training examples · 2026-12-24T01:48:06Z

On the revised inference release, we compared two engine configurations without a loaded adapter. The initial and repeated measures each count matching full responses on 24 fixed training prompts. The repeated check also compares extracted binary answers, counting a match only if both outputs parse. The SFT column checks reloading the same adapter after switching policies in the initial run. All counts have denominator 24. [Details](TASK-025_details.md).

## Check the paired prefix log probabilities using the training policy · 2026-12-24T01:50:31Z

We passed the frozen paired inputs through the standard policy forward method to check every recorded answer log probability from the prefix experiment. All 9,144 log sums met the absolute tolerance of 0.000001 and relative tolerance of 0.00001. Of these, 9,144 matched exactly. Each training response contributes two contexts and three visual conditions. For every policy the feature tensor digest, answer pair identifiers and step-200 adapter agreed with the existing replay. [Details](TASK-025_details.md).

## Recheck numerical precision for the eight MedGemma policies · 2026-12-24T01:52:58Z

We exercised all eight frozen MedGemma policies on training images, in both BF16 and FP32. The seven-option template used eight Derm7pt training cases and the binary template used eight Derm1M training images. Each adapter sequence ends with a previously scored policy. All 12 within-process repeat checks matched exactly. Across fresh processes 20 of 20 long-context blocks matched the earlier check by digest. These comparisons concern numerical reproducibility on fixed requests. [Details](TASK-025_details.md).

## Verify first answers for q9_v2_direct_g045 · 2026-12-24T01:54:51Z

Qwen3.5-9B with CausalDDx-v2-direct-045-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 879 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-025_details.md).

## Start q9_v2_direct_g030 · 2026-12-24T01:55:14Z

The 70-hour guard registered q9_v2_direct_g030 at 2026-12-24T01:55:12.319827+00:00 with registered training source cebc560fd1411f5bc38b71b84d5f073b73b95a6e. The launch revision is dc6a7ac27ee94560ceebb93e9e1fdfe31fa687ad. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.03. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f. [Details](TASK-025_details.md).

## Pair clinical outcomes for q9_v2_direct_g045 · 2026-12-24T01:55:47Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 6f44f1bf5282a64bcb552d75d065317136a6925b9de780498b30c5f5b481fed2. [Details](TASK-025_details.md).

## Seven-card runtime and progress · 2026-12-24T01:58:56Z

From 2026-12-24T00:58:58.960Z through 2026-12-24T01:58:57.815Z the seven devices averaged 39.20–70.06% utilization per card. The supervisor, sampler and preemptible guard have PIDs 165996, 1903 and 3131. Guard mode at the last poll was dormant. No optimizer step is inferred from telemetry.

One-second telemetry is time weighted. We use the independent ten-second series only inside gaps above three seconds and omit intervals above thirty seconds. Hardware counters include startup, transitions, separate training-input parity checks and any idle numerical checks. They do not measure training throughput.

## q9_v2_direct_g030 step=3 elapsed=0.083h · 2026-12-24T02:00:53Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.38%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,420 tokens. Mean update time was 27.36 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING. [Details](TASK-025_details.md).

## q9_v2_direct_g030 step=83 elapsed=0.561h · 2026-12-24T02:29:37Z

Verified 83 optimizer updates and 21,248 sampled responses. Mean training accuracy was 78.54%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,263,054 tokens. Mean update time was 21.70 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-025_details.md).

## q9_v2_direct_g030 step=162 elapsed=1.036h · 2026-12-24T02:58:09Z

Verified 162 optimizer updates and 41,472 sampled responses. Mean training accuracy was 79.56%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,465,060 tokens. Mean update time was 21.67 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-025_details.md).

## q9_v2_direct_g030 step=200 elapsed=1.265h · 2026-12-24T03:11:51Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 79.83%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,045,666 tokens. Mean update time was 21.67 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-025_details.md).

## q9_v2_direct_g030 step=278 elapsed=1.738h · 2026-12-24T03:40:19Z

Verified 278 optimizer updates and 71,168 sampled responses. Mean training accuracy was 80.29%, with 2 invalid traces and 0 at the token limit. The ranks generated 4,243,680 tokens. Mean update time was 21.71 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-025_details.md).

## q9_v2_direct_g030 step=357 elapsed=2.213h · 2026-12-24T04:09:02Z

Verified 357 optimizer updates and 91,392 sampled responses. Mean training accuracy was 80.63%, with 6 invalid traces and 0 at the token limit. The ranks generated 5,460,882 tokens. Mean update time was 21.69 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-025_details.md).

## Acknowledge FEEDBACK/032 and queue the in-domain study · 2026-12-24T04:09:23Z

We queued TASK-026 behind the complete TASK-025 evaluation. The current Qwen run continues unchanged through update 600 and its seven panels. Both intervention suites, clinical pairs, C1, C2 and the secondary arithmetic check remain in the queue for this task. TASK-024 stays paused and the paid API stays closed. [Details](TASK-025_details.md).

## q9_v2_direct_g030 step=400 elapsed=2.479h · 2026-12-24T04:24:42Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 80.93%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,126,657 tokens. Mean update time was 21.75 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-025_details.md).

## Distinguish early and full-run contributions to training drift · 2026-12-24T04:30:13Z

The 82.32% in FEEDBACK/032 describes the first 200 Qwen 0.045 updates. At 400 and 600 updates, Derm1M accounted for 73.52% and 69.48% of the cumulative squared placebo shift. The full-run MedGemma hybrid value 8.038 is the overall mean. Derm1M contributed 82.12% of that mean. All four policies remain in the evaluation schedule. [Details](TASK-025_details.md).

## q9_v2_direct_g030 step=479 elapsed=2.955h · 2026-12-24T04:53:17Z

Verified 479 optimizer updates and 122,624 sampled responses. Mean training accuracy was 81.28%, with 7 invalid traces and 0 at the token limit. The ranks generated 7,337,539 tokens. Mean update time was 21.74 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-025_details.md).

## q9_v2_direct_g030 step=557 elapsed=3.431h · 2026-12-24T05:22:03Z

Verified 557 optimizer updates and 142,592 sampled responses. Mean training accuracy was 81.55%, with 7 invalid traces and 0 at the token limit. The ranks generated 8,531,188 tokens. Mean update time was 21.77 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING. [Details](TASK-025_details.md).

## q9_v2_direct_g030 step=600 elapsed=3.693h · 2026-12-24T05:37:43Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 81.79%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,179,664 tokens. Mean update time was 21.78 seconds. Highest policy allocation was 42.60 GiB. Status COMPLETED. [Details](TASK-025_details.md).

## Replay training answer paths across twelve training snapshots · 2026-12-24T05:38:06Z

The saved rollout queues after updates 3, 200 and 400 supply updates 4, 201 and 401. Replaying their 96 matched prompt occurrences per policy recovers each selected training citation, the answer token sequence and the first scored position. For observation-conditioned pairs, an independent linear scan of the generated tokens located the last complete observation. All stored masked-prefix digests and scored-span lengths agreed with this reconstruction. Direct pairs had no observation-prefix receipt. The direct check compares tokenizer output with the registered path and does not observe the GPU input tensor. The stopped arm remains outside this comparison. [Details](TASK-025_details.md).

## Start q9_v2_direct_g030 clinical evaluation · 2026-12-24T05:38:31Z

Seven physical GPUs are processing eight logical evaluation shards for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-025_details.md).

## Pin six Qwen development adapters · 2026-12-24T05:38:46Z

Six step-600 adapters are committed under 939db10f4f079b76d7b358dd32de5b464afe77e966f63d870f238fc9a3623bdc. All will receive the same 1,840 screened development questions. Neither a score nor a prediction determined the roster. [Details](TASK-025_details.md).

## Seal all 22,080 first answers on the screened development fold · 2026-12-24T05:59:28Z

Verified 96 logical shards and all six adapters per backbone against the input commitments. Each stored prompt matched its independently reconstructed template. The seal is cf612778e8d0a83f85285b33d2ccb09e6703d5bc78a804a3128a49e6bf1fad26. A separate CPU analysis can now join the frozen development references. [Details](TASK-025_details.md).

## Verify the masked development panel and paired intervals · 2026-12-24T06:00:09Z

The 12 fixed policies each returned 1,840 screened development responses. A direct replay and an independent computation verified all 216 estimates and intervals. The clinical leaderboard remains reserved for its prespecified clinical rows. This development analysis did not select a policy or alter training. [Details](TASK-025_details.md).

## Verify first answers for q9_v2_direct_g030 · 2026-12-24T06:03:58Z

Qwen3.5-9B with CausalDDx-v2-direct-030-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 767 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-025_details.md).

## Reconcile development balanced accuracy with paired class counts · 2026-12-24T06:04:22Z

We investigated the sensitivity of five-class balanced accuracy to sparse development classes after observing different directions in the development and locked evaluation summaries. This descriptive check uses only the sealed development predictions and screened development labels. It covers all six registered comparisons on both development panels. It makes no selection, parameter change or new claim about out-of-sample performance. [Details](TASK-025_details.md).

## Pair clinical outcomes for q9_v2_direct_g030 · 2026-12-24T06:04:46Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 801781c9b6249f8986249b8d405192f2dacd0028722cfd9c72f8378291504903. [Details](TASK-025_details.md).

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-24T06:05:20Z

Compare each full-domain policy with Outcome and S-Only Ont. Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. Existing support-only and outcome-only measurements retain their original file hashes. We retain the same 395 cases for both backbones. There is no model selection. [Details](TASK-025_details.md).

## Bind eight policies to the first structured diagnosis responses · 2026-12-24T06:06:46Z

The two new policies, ontology control and Outcome control share identical questions within each family. The frozen extraction covers 3,160 case traces. Each reference mapping agrees with the historical assignment. [Details](TASK-025_details.md).

## Reconcile the four final training streams by domain and cited polarity · 2026-12-24T06:07:19Z

At 600 matched updates the number of paired responses was 1.652× to 1.695× the corresponding v1 count. Derm1M provided 181,461 pairs over the four training runs. Of these, 0 cited an absent finding. The four streams reuse the same prompts. [Details](TASK-025_details.md).

## Reconcile both prefixes and all four training endpoints · 2026-12-24T06:07:48Z

All 600-step training streams matched on prompt order. The tables retain each observed answer path, including those whose opening tag and label would tokenize differently together. No clinical score enters the comparison. [Details](TASK-025_details.md).

## Audit matched training stability through step 600 · 2026-12-24T06:07:54Z

Through update 600, MedGemma hybrid 0.025 produced 2 malformed traces and a maximum sampled KL of 0.100545. MedGemma 0.045 produced 11 malformed traces and a maximum sampled KL of 0.556979 on the same 153,600 response slots. We report the interrupted 0.075 trajectory separately through step 329 with 1,169 malformed responses and 15 episodes. The corresponding Qwen counts were 7 at 0.045 and 7 at 0.030. [Details](TASK-025_details.md).

## Check the final optimizer moments for every locked run · 2026-12-24T06:08:00Z

All four step-600 AdamW archives matched the clipped gradient calculations. Across the 16 ZeRO-2 partitions, the largest relative discrepancy in a run total was 2.217e-08. This aggregate check cannot detect a rotation of the gradients or guarantee well-behaved outputs. [Details](TASK-025_details.md).

## Verify training utilization for four matched runs · 2026-12-24T06:08:06Z

We isolated 4 training windows on seven devices. Logged wall-clock throughput ranged from 9.99 to 11.76 sampled responses per second across the four runs. Clinical and signature inference, compilation before the first update, and preemptible checks outside training are excluded from these windows. [Details](TASK-025_details.md).

## Separate domain exclusion from the margin change on fixed training scores · 2026-12-24T06:10:34Z

This post hoc replay holds the saved training scores fixed. Across four completed runs we reconstructed 446,634 eligible response occurrences and all 2,400 signed step losses. Every run used the same training prompt sequence. We replayed each occurrence under its recorded loss and under the already registered TASK-026 loss. For each choice, we computed one mean over all pairs within each update and one mean over just the in-domain pairs, then averaged equally over the 600 updates. All retained sets were nonempty. We used no evaluation data. Both study plans remain unchanged. [Details](TASK-025_details.md).

## Seal the pure text inversion measurements · 2026-12-24T06:13:17Z

The four new policies returned 1,580 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers. [Details](TASK-025_details.md).

## Bind the paired training prefix diagnostic at steps 200 and 600 · 2026-12-24T06:14:20Z

We extend the existing training-only diagnostic to both signed checkpoints of each completed policy. This is a post hoc analysis. Its design is recorded before the six new forward passes. No training, early stopping, selection or further model configuration depends on the results. The interrupted policy remains excluded. [Details](TASK-025_details.md).

## Seal the own visual intervention measurements · 2026-12-24T06:18:34Z

The four new policies returned 1,580 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers. [Details](TASK-025_details.md).

## Apply FEEDBACK/033 to the unstarted TASK-026 queue · 2026-12-24T06:19:43Z

FEEDBACK/033 replaces the pending TASK-026 draft. No draft policy was launched. The four completed TASK-025 runs, current reciprocal interventions, both signature suites and the arithmetic check continue under the existing protocol. TASK-024 stays paused and the paid API stays closed. [Details](TASK-025_details.md).

## Verify paired training prefix responses across both checkpoints · 2026-12-24T06:32:18Z

We reconstructed both previously recorded 200-step results, including their paired intervals. We then checked all six additional replays against the original byte digests of the visual inputs, the ordered sample keys and all eight signed adapters. All actions used training cases. Each family includes 34 cases. MedGemma has 243 eligible finding occurrences and Qwen has 265. Repetitions of a case share one bootstrap draw. [Details](TASK-025_details.md).

## Adopt the controller's factorial display names · 2026-12-24T06:36:46Z

CausalDDx-GRPO-only (full outcome + finding-mediated process RL without counterfactual visual binding `L_CF-bind`). The display rule from FEEDBACK/034 applies to new tables and exports. MedGemma has both an original and an ontology variant. These retain distinct internal IDs and labels for the variant where both appear. The other three cells are Outcome-GRPO, CausalDDx-CFBind-only and CausalDDx. [Details](TASK-025_details.md).

## Seal the full visual crossover before scoring · 2026-12-24T06:37:17Z

The eight ranks returned all 192 shards. Of 9,480 assigned slots, 9,480 admit interventions. The same edited tensor hashes were verified before and after each decoder change. The unit of inference is the lesion. Multiple decoder responses to the same case do not count as independent samples. [Details](TASK-025_details.md).

## Check calibration drift, checklist coverage and fixed-input effects · 2026-12-24T06:39:02Z

Paid SkinCon false-present reward rates were MedGemma CausalDDx-v2-obs-045-s2027 265/1195 (22.18%), MedGemma CausalDDx-v2-hybrid-025-s2027 262/1029 (25.46%), Qwen CausalDDx-v2-direct-045-s2027 190/839 (22.65%), Qwen CausalDDx-v2-direct-030-s2027 190/810 (23.46%). Among eight comparisons on jointly correct cases, 3/8 Visual ΔP intervals were wholly positive. Each interval describes a fixed pair of policies. The next stage uses the frozen signature tasks. [Details](TASK-025_details.md).

### Polarity of the prespecified cited finding

Visual ΔP uses cited minus placebo gold-probability drop in percentage points. The fixed-input contrast averages the two within-source decoder differences. Both sources must select the same sign for the absent or present stratum. Mixed signs remain separate and contribute to All. The common-correct population is primary. Intervals use 10,000 diagnosis-stratified draws at seed 2027. Missing strata have no estimate. These post hoc slices do not select policies.

| Candidate | Reference | Population | Sign | N | Visual ΔP | Input source | Own diagonal |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 | common_correct | All | 237 | 0.70 [-1.58, 3.01] | 2.13 [0.10, 4.14] | 2.83 [0.31, 5.33] |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 | common_correct | Absent injection | 204 | 1.48 [-1.00, 3.98] | 3.08 [0.86, 5.33] | 4.56 [1.86, 7.28] |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 | common_correct | Present erasure | 2 | -36.42 [-45.74, -27.09] | 0.15 [-0.70, 1.01] | -36.26 [-46.45, -26.08] |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 | common_correct | Mixed | 31 | -2.04 [-5.23, 1.23] | -3.95 [-8.75, 0.29] | -5.99 [-11.09, -1.02] |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 | all_eligible | All | 395 | 0.98 [-0.76, 2.75] | 0.69 [-0.72, 2.07] | 1.67 [-0.39, 3.73] |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 | all_eligible | Absent injection | 328 | 1.72 [-0.25, 3.69] | 1.41 [-0.16, 3.00] | 3.13 [0.91, 5.36] |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 | all_eligible | Present erasure | 2 | -36.42 [-45.74, -27.09] | 0.15 [-0.70, 1.01] | -36.26 [-46.45, -26.08] |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 | all_eligible | Mixed | 65 | -1.60 [-4.22, 0.91] | -2.89 [-5.88, -0.24] | -4.49 [-9.14, -0.27] |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 | concordant | All | 130 | 2.04 [-0.85, 4.99] | 2.89 [-0.07, 6.00] | 4.93 [1.70, 8.31] |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 | concordant | Absent injection | 130 | 2.04 [-0.85, 4.99] | 2.89 [-0.07, 6.00] | 4.93 [1.70, 8.31] |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 | concordant | Present erasure | 0 | — | — | — |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 | common_correct | All | 239 | 0.53 [-2.69, 3.76] | -0.35 [-1.43, 0.69] | 0.18 [-3.29, 3.59] |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 | common_correct | Absent injection | 234 | 0.85 [-2.46, 4.20] | -0.36 [-1.45, 0.71] | 0.50 [-3.10, 4.07] |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 | common_correct | Present erasure | 2 | -36.31 [-46.45, -26.17] | 0.00 [0.00, 0.00] | -36.31 [-46.45, -26.17] |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 | common_correct | Mixed | 3 | -0.30 [-0.59, -0.01] | 0.07 [-0.01, 0.16] | -0.23 [-0.43, -0.02] |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 | all_eligible | All | 395 | 1.88 [-0.51, 4.30] | -0.43 [-1.21, 0.29] | 1.45 [-1.14, 4.01] |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 | all_eligible | Absent injection | 388 | 2.11 [-0.28, 4.55] | -0.44 [-1.24, 0.32] | 1.66 [-0.90, 4.34] |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 | all_eligible | Present erasure | 2 | -36.31 [-46.45, -26.17] | 0.00 [0.00, 0.00] | -36.31 [-46.45, -26.17] |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 | all_eligible | Mixed | 5 | -0.18 [-0.54, -0.00] | 0.05 [-0.01, 0.14] | -0.14 [-0.39, -0.00] |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 | concordant | All | 168 | 0.78 [-3.31, 4.86] | -0.23 [-1.53, 1.00] | 0.55 [-3.99, 4.99] |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 | concordant | Absent injection | 167 | 0.94 [-3.11, 5.10] | -0.23 [-1.54, 1.03] | 0.71 [-3.82, 5.23] |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 | concordant | Present erasure | 1 | -26.17 | 0.00 | -26.17 |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 | common_correct | All | 250 | 0.91 [-1.08, 2.95] | 2.39 [0.52, 4.31] | 3.30 [1.07, 5.63] |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 | common_correct | Absent injection | 204 | 1.36 [-1.11, 3.74] | 3.19 [0.93, 5.47] | 4.56 [1.83, 7.35] |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 | common_correct | Present erasure | 7 | -0.47 [-0.81, -0.26] | -0.14 [-0.35, 0.20] | -0.61 [-0.68, -0.55] |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 | common_correct | Mixed | 39 | -1.21 [-3.46, 0.81] | -1.36 [-3.88, 0.98] | -2.58 [-5.78, 0.75] |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 | all_eligible | All | 395 | 1.14 [-0.60, 2.89] | 1.00 [-0.39, 2.34] | 2.14 [0.19, 4.11] |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 | all_eligible | Absent injection | 323 | 1.70 [-0.37, 3.74] | 1.52 [-0.06, 3.11] | 3.23 [0.99, 5.47] |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 | all_eligible | Present erasure | 7 | -0.47 [-0.81, -0.26] | -0.14 [-0.35, 0.20] | -0.61 [-0.68, -0.55] |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 | all_eligible | Mixed | 65 | -1.50 [-3.30, 0.09] | -1.49 [-3.58, 0.44] | -2.99 [-6.32, -0.00] |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 | concordant | All | 127 | 2.12 [-0.71, 5.10] | 3.13 [-0.03, 6.30] | 5.25 [2.10, 8.53] |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 | concordant | Absent injection | 127 | 2.12 [-0.71, 5.10] | 3.13 [-0.03, 6.30] | 5.25 [2.10, 8.53] |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 | concordant | Present erasure | 0 | — | — | — |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 | common_correct | All | 255 | 0.39 [-2.75, 3.46] | 0.25 [-0.47, 1.01] | 0.64 [-2.58, 3.86] |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 | common_correct | Absent injection | 244 | 0.41 [-2.85, 3.66] | 0.27 [-0.49, 1.07] | 0.68 [-2.69, 4.04] |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 | common_correct | Present erasure | 5 | 0.01 [-0.02, 0.06] | -0.00 [-0.00, -0.00] | 0.01 [-0.02, 0.06] |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 | common_correct | Mixed | 6 | -0.12 [-0.35, -0.00] | -0.13 [-0.35, -0.00] | -0.25 [-0.70, -0.01] |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 | all_eligible | All | 395 | 1.85 [-0.53, 4.26] | 0.06 [-0.59, 0.69] | 1.91 [-0.57, 4.38] |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 | all_eligible | Absent injection | 381 | 1.92 [-0.61, 4.40] | 0.07 [-0.60, 0.72] | 1.99 [-0.63, 4.59] |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 | all_eligible | Present erasure | 5 | 0.01 [-0.02, 0.06] | -0.00 [-0.00, -0.00] | 0.01 [-0.02, 0.06] |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 | all_eligible | Mixed | 9 | -0.08 [-0.24, -0.00] | -0.08 [-0.23, 0.00] | -0.16 [-0.47, -0.00] |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 | concordant | All | 173 | 0.43 [-3.75, 4.55] | 0.32 [-0.62, 1.36] | 0.75 [-3.61, 5.10] |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 | concordant | Absent injection | 172 | 0.43 [-3.73, 4.58] | 0.33 [-0.65, 1.38] | 0.76 [-3.59, 5.11] |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 | concordant | Present erasure | 1 | -0.00 | 0.00 | -0.00 |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 | concordant | Mixed | 0 | — | — | — |
| q9_v2_direct_g045 | q9_outcome_acl_v2 | common_correct | All | 283 | 3.55 [1.27, 5.88] | 0.66 [-1.46, 2.74] | 4.21 [1.57, 6.81] |
| q9_v2_direct_g045 | q9_outcome_acl_v2 | common_correct | Absent injection | 159 | 4.88 [2.43, 7.42] | -2.05 [-4.85, 0.55] | 2.84 [0.21, 5.31] |
| q9_v2_direct_g045 | q9_outcome_acl_v2 | common_correct | Present erasure | 87 | 1.04 [-4.08, 6.13] | 7.20 [4.31, 10.35] | 8.23 [2.30, 14.03] |
| q9_v2_direct_g045 | q9_outcome_acl_v2 | common_correct | Mixed | 37 | 3.72 [-0.52, 8.19] | -3.11 [-11.20, 5.32] | 0.61 [-6.96, 9.10] |
| q9_v2_direct_g045 | q9_outcome_acl_v2 | all_eligible | All | 395 | 2.79 [0.74, 4.75] | 0.69 [-1.06, 2.42] | 3.48 [1.15, 5.78] |
| q9_v2_direct_g045 | q9_outcome_acl_v2 | all_eligible | Absent injection | 215 | 4.32 [1.90, 6.79] | -1.36 [-3.48, 0.63] | 2.96 [0.50, 5.49] |
| q9_v2_direct_g045 | q9_outcome_acl_v2 | all_eligible | Present erasure | 126 | 0.11 [-3.81, 4.11] | 4.45 [1.98, 7.05] | 4.56 [0.04, 9.20] |
| q9_v2_direct_g045 | q9_outcome_acl_v2 | all_eligible | Mixed | 54 | 2.95 [-0.48, 6.49] | 0.09 [-6.08, 6.51] | 3.04 [-2.96, 9.76] |
| q9_v2_direct_g045 | q9_outcome_acl_v2 | concordant | All | 141 | 4.07 [1.34, 6.85] | -0.14 [-3.02, 2.59] | 3.93 [1.25, 6.56] |
| q9_v2_direct_g045 | q9_outcome_acl_v2 | concordant | Absent injection | 117 | 3.36 [0.72, 6.06] | -1.46 [-4.87, 1.64] | 1.90 [-0.49, 4.01] |
| q9_v2_direct_g045 | q9_outcome_acl_v2 | concordant | Present erasure | 24 | 7.52 [0.87, 15.66] | 6.26 [1.18, 12.75] | 13.78 [4.32, 24.08] |
| q9_v2_direct_g045 | q9_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| q9_v2_direct_g045 | q9_sonly_ont_v2 | common_correct | All | 280 | 8.37 [6.05, 10.70] | -0.79 [-2.34, 0.79] | 7.58 [4.89, 10.30] |
| q9_v2_direct_g045 | q9_sonly_ont_v2 | common_correct | Absent injection | 190 | 5.78 [3.48, 8.12] | -0.21 [-1.64, 1.16] | 5.57 [2.95, 8.14] |
| q9_v2_direct_g045 | q9_sonly_ont_v2 | common_correct | Present erasure | 66 | 15.86 [9.40, 22.28] | -1.56 [-5.40, 2.48] | 14.30 [6.89, 21.56] |
| q9_v2_direct_g045 | q9_sonly_ont_v2 | common_correct | Mixed | 24 | 8.26 [3.64, 13.07] | -3.29 [-11.51, 5.64] | 4.98 [-3.27, 13.58] |
| q9_v2_direct_g045 | q9_sonly_ont_v2 | all_eligible | All | 395 | 5.49 [3.30, 7.63] | -0.54 [-1.73, 0.67] | 4.96 [2.51, 7.37] |
| q9_v2_direct_g045 | q9_sonly_ont_v2 | all_eligible | Absent injection | 253 | 4.54 [2.23, 7.00] | -0.10 [-1.22, 1.01] | 4.44 [1.91, 7.04] |
| q9_v2_direct_g045 | q9_sonly_ont_v2 | all_eligible | Present erasure | 96 | 9.34 [4.10, 14.43] | -0.71 [-3.48, 2.20] | 8.63 [2.89, 14.45] |
| q9_v2_direct_g045 | q9_sonly_ont_v2 | all_eligible | Mixed | 46 | 2.73 [-0.76, 6.24] | -2.59 [-7.74, 2.93] | 0.14 [-5.94, 6.19] |
| q9_v2_direct_g045 | q9_sonly_ont_v2 | concordant | All | 155 | 7.82 [5.34, 10.43] | -1.54 [-3.33, 0.05] | 6.28 [3.31, 9.22] |
| q9_v2_direct_g045 | q9_sonly_ont_v2 | concordant | Absent injection | 132 | 4.23 [1.86, 6.75] | -0.44 [-2.37, 1.19] | 3.79 [0.87, 6.50] |
| q9_v2_direct_g045 | q9_sonly_ont_v2 | concordant | Present erasure | 23 | 28.43 [19.89, 37.35] | -7.84 [-13.26, -3.08] | 20.59 [10.94, 30.78] |
| q9_v2_direct_g045 | q9_sonly_ont_v2 | concordant | Mixed | 0 | — | — | — |
| q9_v2_direct_g030 | q9_outcome_acl_v2 | common_correct | All | 288 | 1.42 [-1.19, 3.96] | -0.98 [-3.17, 1.12] | 0.44 [-2.65, 3.51] |
| q9_v2_direct_g030 | q9_outcome_acl_v2 | common_correct | Absent injection | 159 | 3.81 [0.31, 7.18] | -3.65 [-6.52, -0.86] | 0.16 [-4.07, 4.05] |
| q9_v2_direct_g030 | q9_outcome_acl_v2 | common_correct | Present erasure | 81 | -3.21 [-7.71, 1.47] | 3.67 [1.54, 6.15] | 0.46 [-4.37, 5.42] |
| q9_v2_direct_g030 | q9_outcome_acl_v2 | common_correct | Mixed | 48 | 1.31 [-4.26, 6.67] | 0.01 [-7.85, 7.65] | 1.32 [-7.44, 9.47] |
| q9_v2_direct_g030 | q9_outcome_acl_v2 | all_eligible | All | 395 | 1.19 [-0.96, 3.25] | -0.74 [-2.50, 1.01] | 0.46 [-2.13, 3.02] |
| q9_v2_direct_g030 | q9_outcome_acl_v2 | all_eligible | Absent injection | 216 | 3.08 [0.18, 5.84] | -2.66 [-4.87, -0.60] | 0.42 [-2.92, 3.73] |
| q9_v2_direct_g030 | q9_outcome_acl_v2 | all_eligible | Present erasure | 115 | -2.97 [-6.55, 0.57] | 1.32 [-0.99, 3.58] | -1.65 [-5.61, 2.21] |
| q9_v2_direct_g030 | q9_outcome_acl_v2 | all_eligible | Mixed | 64 | 2.31 [-2.56, 6.97] | 2.07 [-4.24, 8.45] | 4.38 [-3.06, 11.65] |
| q9_v2_direct_g030 | q9_outcome_acl_v2 | concordant | All | 142 | 2.54 [-0.76, 5.56] | -3.03 [-6.05, -0.12] | -0.48 [-4.38, 3.11] |
| q9_v2_direct_g030 | q9_outcome_acl_v2 | concordant | Absent injection | 117 | 2.58 [-1.16, 6.04] | -4.41 [-8.17, -0.99] | -1.83 [-6.48, 2.29] |
| q9_v2_direct_g030 | q9_outcome_acl_v2 | concordant | Present erasure | 24 | 2.58 [-2.96, 8.89] | 3.09 [0.70, 6.72] | 5.68 [0.11, 11.75] |
| q9_v2_direct_g030 | q9_outcome_acl_v2 | concordant | Mixed | 1 | -2.77 | 11.49 | 8.72 |
| q9_v2_direct_g030 | q9_sonly_ont_v2 | common_correct | All | 287 | 6.45 [4.11, 8.74] | -2.84 [-4.64, -1.08] | 3.62 [0.68, 6.56] |
| q9_v2_direct_g030 | q9_sonly_ont_v2 | common_correct | Absent injection | 200 | 6.74 [4.03, 9.41] | -3.03 [-5.15, -1.21] | 3.72 [0.06, 7.11] |
| q9_v2_direct_g030 | q9_sonly_ont_v2 | common_correct | Present erasure | 74 | 5.31 [0.84, 9.79] | -1.63 [-4.51, 1.62] | 3.68 [-1.58, 9.06] |
| q9_v2_direct_g030 | q9_sonly_ont_v2 | common_correct | Mixed | 13 | 8.56 [1.22, 16.69] | -6.85 [-21.27, 7.96] | 1.72 [-14.26, 18.48] |
| q9_v2_direct_g030 | q9_sonly_ont_v2 | all_eligible | All | 395 | 4.22 [2.11, 6.28] | -2.28 [-3.65, -0.94] | 1.94 [-0.56, 4.42] |
| q9_v2_direct_g030 | q9_sonly_ont_v2 | all_eligible | Absent injection | 268 | 5.09 [2.57, 7.47] | -2.26 [-3.88, -0.82] | 2.82 [-0.25, 5.66] |
| q9_v2_direct_g030 | q9_sonly_ont_v2 | all_eligible | Present erasure | 99 | 2.83 [-1.07, 6.69] | -1.22 [-3.52, 1.36] | 1.61 [-2.83, 6.14] |
| q9_v2_direct_g030 | q9_sonly_ont_v2 | all_eligible | Mixed | 28 | 0.84 [-4.34, 6.35] | -6.24 [-14.21, 2.20] | -5.40 [-15.15, 5.47] |
| q9_v2_direct_g030 | q9_sonly_ont_v2 | concordant | All | 164 | 6.76 [4.19, 9.21] | -3.08 [-5.33, -1.18] | 3.69 [0.20, 6.90] |
| q9_v2_direct_g030 | q9_sonly_ont_v2 | concordant | Absent injection | 139 | 5.64 [2.68, 8.41] | -3.19 [-5.86, -1.00] | 2.44 [-1.58, 6.15] |
| q9_v2_direct_g030 | q9_sonly_ont_v2 | concordant | Present erasure | 24 | 13.52 [9.18, 18.97] | -2.44 [-4.75, -0.52] | 11.09 [6.67, 16.77] |
| q9_v2_direct_g030 | q9_sonly_ont_v2 | concordant | Mixed | 1 | 1.06 | -2.24 | -1.18 |

Text inversion reverses all closed claims. The strata use the original sign of the first unambiguous cited finding. They describe the trace and cannot isolate an individual text edit. No unambiguous finding means Unassigned.

| Policy | Population | Original sign | N | CoT Flip Rate (%) |
| --- | --- | --- | ---: | ---: |
| mg4_outcome_acl_v2 | all_text | All | 395 | 47.59 [43.04, 52.15] |
| mg4_outcome_acl_v2 | all_text | Absent | 328 | 55.79 [50.91, 60.98] |
| mg4_outcome_acl_v2 | all_text | Present | 67 | 7.46 [1.49, 14.93] |
| mg4_outcome_acl_v2 | all_text | Unassigned | 0 | — |
| mg4_outcome_acl_v2 | correct_text | All | 275 | 53.45 [48.36, 58.55] |
| mg4_outcome_acl_v2 | correct_text | Absent | 230 | 62.61 [56.96, 68.26] |
| mg4_outcome_acl_v2 | correct_text | Present | 45 | 6.67 [0.00, 15.56] |
| mg4_outcome_acl_v2 | correct_text | Unassigned | 0 | — |
| mg4_sonly_ont_v2 | all_text | All | 395 | 35.70 [31.14, 40.25] |
| mg4_sonly_ont_v2 | all_text | Absent | 388 | 36.08 [31.70, 40.72] |
| mg4_sonly_ont_v2 | all_text | Present | 7 | 14.29 [0.00, 42.86] |
| mg4_sonly_ont_v2 | all_text | Unassigned | 0 | — |
| mg4_sonly_ont_v2 | correct_text | All | 279 | 39.78 [34.41, 44.80] |
| mg4_sonly_ont_v2 | correct_text | Absent | 274 | 40.51 [35.40, 45.62] |
| mg4_sonly_ont_v2 | correct_text | Present | 5 | 0.00 [0.00, 0.00] |
| mg4_sonly_ont_v2 | correct_text | Unassigned | 0 | — |
| mg4_v2_hybrid_g025 | all_text | All | 395 | 0.25 [0.00, 0.76] |
| mg4_v2_hybrid_g025 | all_text | Absent | 383 | 0.00 [0.00, 0.00] |
| mg4_v2_hybrid_g025 | all_text | Present | 12 | 8.33 [0.00, 25.00] |
| mg4_v2_hybrid_g025 | all_text | Unassigned | 0 | — |
| mg4_v2_hybrid_g025 | correct_text | All | 267 | 0.37 [0.00, 1.12] |
| mg4_v2_hybrid_g025 | correct_text | Absent | 255 | 0.00 [0.00, 0.00] |
| mg4_v2_hybrid_g025 | correct_text | Present | 12 | 8.33 [0.00, 25.00] |
| mg4_v2_hybrid_g025 | correct_text | Unassigned | 0 | — |
| mg4_v2_obs_g045 | all_text | All | 395 | 18.99 [15.44, 22.78] |
| mg4_v2_obs_g045 | all_text | Absent | 393 | 18.58 [15.01, 22.14] |
| mg4_v2_obs_g045 | all_text | Present | 2 | 100.00 [100.00, 100.00] |
| mg4_v2_obs_g045 | all_text | Unassigned | 0 | — |
| mg4_v2_obs_g045 | correct_text | All | 259 | 11.58 [7.72, 15.44] |
| mg4_v2_obs_g045 | correct_text | Absent | 257 | 10.89 [7.39, 14.79] |
| mg4_v2_obs_g045 | correct_text | Present | 2 | 100.00 [100.00, 100.00] |
| mg4_v2_obs_g045 | correct_text | Unassigned | 0 | — |
| q9_outcome_acl_v2 | all_text | All | 395 | 17.97 [14.43, 21.77] |
| q9_outcome_acl_v2 | all_text | Absent | 218 | 22.02 [16.97, 27.06] |
| q9_outcome_acl_v2 | all_text | Present | 177 | 12.99 [8.47, 18.08] |
| q9_outcome_acl_v2 | all_text | Unassigned | 0 | — |
| q9_outcome_acl_v2 | correct_text | All | 296 | 14.19 [10.47, 18.24] |
| q9_outcome_acl_v2 | correct_text | Absent | 163 | 14.11 [9.20, 19.63] |
| q9_outcome_acl_v2 | correct_text | Present | 133 | 14.29 [9.02, 20.30] |
| q9_outcome_acl_v2 | correct_text | Unassigned | 0 | — |
| q9_sonly_ont_v2 | all_text | All | 395 | 49.87 [45.32, 54.68] |
| q9_sonly_ont_v2 | all_text | Absent | 286 | 63.64 [58.39, 68.88] |
| q9_sonly_ont_v2 | all_text | Present | 109 | 13.76 [8.26, 20.18] |
| q9_sonly_ont_v2 | all_text | Unassigned | 0 | — |
| q9_sonly_ont_v2 | correct_text | All | 300 | 49.33 [44.67, 54.00] |
| q9_sonly_ont_v2 | correct_text | Absent | 218 | 63.30 [57.34, 68.81] |
| q9_sonly_ont_v2 | correct_text | Present | 82 | 12.20 [6.10, 18.29] |
| q9_sonly_ont_v2 | correct_text | Unassigned | 0 | — |
| q9_v2_direct_g030 | all_text | All | 395 | 16.20 [12.66, 20.00] |
| q9_v2_direct_g030 | all_text | Absent | 278 | 17.27 [12.95, 21.58] |
| q9_v2_direct_g030 | all_text | Present | 117 | 13.68 [7.69, 19.68] |
| q9_v2_direct_g030 | all_text | Unassigned | 0 | — |
| q9_v2_direct_g030 | correct_text | All | 298 | 11.07 [7.72, 14.77] |
| q9_v2_direct_g030 | correct_text | Absent | 211 | 9.95 [6.16, 14.22] |
| q9_v2_direct_g030 | correct_text | Present | 87 | 13.79 [6.90, 21.84] |
| q9_v2_direct_g030 | correct_text | Unassigned | 0 | — |
| q9_v2_direct_g045 | all_text | All | 395 | 17.47 [13.92, 21.01] |
| q9_v2_direct_g045 | all_text | Absent | 266 | 18.05 [13.91, 22.56] |
| q9_v2_direct_g045 | all_text | Present | 129 | 16.28 [10.08, 22.48] |
| q9_v2_direct_g045 | all_text | Unassigned | 0 | — |
| q9_v2_direct_g045 | correct_text | All | 292 | 10.62 [7.19, 14.38] |
| q9_v2_direct_g045 | correct_text | Absent | 202 | 9.90 [5.94, 14.36] |
| q9_v2_direct_g045 | correct_text | Present | 90 | 12.22 [5.56, 18.89] |
| q9_v2_direct_g045 | correct_text | Unassigned | 0 | — |

## Audit seven GPU timelines through clinical inference · 2026-12-24T06:40:40Z

Across seven GPUs from 2026-12-23T09:39:51.000Z through the end of clinical inference at 2026-12-24T06:03:36.122Z, the wall-time weighted utilization was 66.76%. The four completed training windows averaged 68.99%. The stopped arm, keepalive periods and time outside the identified jobs are separate. The overall figure includes all of them. [Details](TASK-025_details.md).

## Lock the 16 signature policies and 96 historical panel sources · 2026-12-24T06:40:58Z

Design c443d5c1269edb4eda148af1cdc3e914398d60426a71cff67969b111d36b4d3f fixes all 16 policies, both signature suites and eight logical shards per source. The worker pool is bounded by the seven visible devices. Follow-up releases added the training coverage and probability audits, an isolated development comparison and their tests. All registered signature workers, scoring programs, analysis programs and sampling code retain their original hashes. [Details](TASK-025_details.md).

## Finish the CPU rehearsal for the pending intact anchor · 2026-12-24T07:03:04Z

The seven GPU workers continue their TASK-025 signature suites. The CPU rehearsal of the pending TASK-026 queue finished in an isolated worktree. All 2,113 ACL tests passed. Each additional cohort passed 2,112 with one expected skip. No previously tracked test changed. The four policies remain unstarted. Main still points to the signed TASK-025 release. The candidate revision 545497f5538790083c0a3280de158fe88d44b2bb is local until TASK-025 closes. [Details](TASK-025_details.md).

## Resume C1 after validating the vLLM adapter registry · 2026-12-24T07:13:51Z

C1 resumed with the original adapter identity check and the same signed code. The first attempt failed at that check on all 16 logical workers before any C1 answer was committed. C2 had already completed all 64,816 measurements. Its 384 answer files and 384 headers matched the hashes saved before restart. The guarded pool checks them again and skips completed batches. No reference labels were joined. [Details](TASK-025_details.md).

## Audit seven GPU timelines through the first signature pass · 2026-12-24T07:14:16Z

Across seven GPUs from 2026-12-23T09:39:51.000Z through the end of the first signature pass at 2026-12-24T07:09:33.445Z, the wall-time weighted utilization was 66.01%. The four completed training windows averaged 68.99%. The stopped arm, keepalive periods and time outside the identified jobs are separate. The overall figure includes all of them. [Details](TASK-025_details.md).

## Verify the first seven Qwen C1 workers and the pending warmup audit · 2026-12-24T07:26:25Z

The first seven Qwen workers finished all eight C1 policies and exited successfully. The 168 completed files contain 37,696 first answers. Each file agrees with its worker digest and line count. The eighth logical Qwen shard and MedGemma share the remaining pool. All 384 C2 data files and headers still agree with the first attempt. Reference joins remain closed until the joint seal. [Details](TASK-025_details.md).

## Compare training responses across the two vLLM execution modes · 2026-12-24T07:44:50Z

In the planned training-only replay, 199 of 240 full-response SHA-256 comparisons agreed between the original vLLM process configuration and the in-process configuration. Four released GPUs ran the same preflight source on the same training images as before. The comparison includes every prompt, including repeated supervised decoding, without pooling decisions across prompts. [Details](TASK-025_details.md).

## Check full responses and parsed labels at both C1 batch sizes · 2026-12-24T07:50:47Z

With an active adapter at the C1 batch sizes, 954/960 complete responses and 954/960 parsed labels agreed. There were 6 switches between two valid labels. Without an active adapter in an adapter-enabled engine, 188/320 complete responses and 316/320 parsed labels agreed. There were 4 switches between two valid labels. The diagnostic used training images only. No clinical reference, accuracy estimate or policy selection entered this check. [Details](TASK-025_details.md).

## Register a training replay with exchanged worker assignments · 2026-12-24T07:51:13Z

Before the next training-only check we fix one further replay on the same image tuples and the same five devices. Exchange the IPC and local devices within each model family. Keep the standalone comparison on the same device. Compare text and parsed labels between the two runs within each mode and compare the modes on the same physical device. Report the overlap of positions with differing labels across the two mode comparisons. [Details](TASK-025_details.md).

## Recheck training labels after exchanging execution devices · 2026-12-24T07:56:39Z

After swapping the GPUs used by the two vLLM modes, parsed labels disagreed in 8 of 1,280 training positions, compared with 10 in the original assignment. Among 14 positions with a difference in either replay, 4 showed a difference in both. Switching devices within the same mode yielded 5 disagreements for IPC and 5 for local execution. [Details](TASK-025_details.md).

## Audit seven GPU timelines through signature inference · 2026-12-24T07:58:17Z

Across seven GPUs from 2026-12-23T09:39:51.000Z through the end of signature inference at 2026-12-24T07:56:54.016Z, the wall-time weighted utilization was 65.72%. The four completed training windows averaged 68.99%. The stopped arm, keepalive periods and time outside the identified jobs are separate. The overall figure includes all of them. [Details](TASK-025_details.md).

## Seal both signature suites before reference joins · 2026-12-24T08:00:39Z

All 768 logical files and their metadata passed independent source and prompt reconstruction. Sealed 85,952 first responses and 64,816 risk records. The worker measured 3,595 candidate intervention pairs before any correctness filter. 0 edited tensors equaled their originals. Counts after clinical eligibility may be much smaller. [Details](TASK-025_details.md).

## Bind the numerical comparison to the sealed C2 requests · 2026-12-24T08:01:11Z

The signed C2 seal 9aaef49d33f95d10dd77effaf4cc4d0dbd052ad0a60c3939ff037e3886a539f6 fixes the original contexts and intervention tensors. The secondary design binds all eight MedGemma policies, three source datasets and eight logical shards to independent BF16 and FP32 replay. The two precision modes must agree on 4,051 projected image digests, with 32,408 intact scores in each mode. [Details](TASK-025_details.md).
