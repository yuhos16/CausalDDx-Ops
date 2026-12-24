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
| CausalDDx-v2 (0.25, 0.045) | — | — | — | — | — | — | — | — | — | — | — |
| CausalDDx-v2 (0.25, 0.025) | — | — | — | — | — | — | — | — | — | — | — |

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
| CausalDDx-v2 (0.25, 0.045) | — | — | — | — | — | — | — | — | — | — | — |
| CausalDDx-v2 (0.25, 0.030) | — | — | — | — | — | — | — | — | — | — | — |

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
