# TASK-002 · Supervised and reinforcement learning baselines

## Cross-split image review · 2026-12-15T08:19:29Z

**The unfiltered cohorts have evidence of image overlap.** The extended local feature search supersedes the first fixed-crop screen. There are 335 distinct pairs with geometric support, involving 274 training and 310 held-out paths. We also retained one unresolved grid candidate. Shared illustrations or templates may account for some matches. No patient identifier was recovered.

A locked sensitivity cohort keeps 654 of 656 DDI images, 2,754 of 3,000 Fitzpatrick17k images, 602 of 646 SkinCon images and 12,571 of 12,574 VGMED queries. It keeps all 720 MedThinkVQA and 607 IU-Xray questions. The exclusion list was frozen without reading affected prediction values. The same mask applies to every matching arm. Original scores remain in the leaderboard to document the full experiments. Use the [paired restricted-cohort analysis](TASK-002_overlap.md) alongside the original figures. Patient-level independence cannot be verified.

The locked 47,651-example training cohort is unchanged. Of 515 validation cases, 498 have no flagged image. For each arm the reported reference uses the final scheduled update, with no held-out checkpoint selection. Training trajectories on the original validation subset remain provisional. See the [integrity inventory](../INVENTORY/DATASETS.md) for coverage and limitations.

## Completed controls on the available cohort

All three planned 9B controls finished. The leaderboard audit reconciled 389,874 predictions, 58 rows and 184 output shards for these controls. The 2,235-step SFT model supplied the same initial adapter for both 2,000-step GRPO branches. All 64,000 prompt groups and 512,000 samples per branch were checked against the declared schedule. The shared prompt order has SHA-256 `f568f9b2134555201507994e4eecba569633d41289bb715395cb467e44bf721c`. For each checkpoint the 122,278 common evaluation inputs also matched zero-shot records in prompt hash and length.

**Scope.** Derm7pt requires authorized access. This removes one training source, a second positive/negative benchmark and one voting curve. SkinCon uses grouped image content because subject identifiers are unavailable. No MIMIC-CXR data was used. The full planned matrix remains incomplete. See the [frozen cohort inventory](../INVENTORY/DATASETS.md) and [metric rows](../METRICS/leaderboard.csv).

The voting and validation plots are available locally in `/225045038/CausalDDx/outputs/figures/` as `medthink_voting` and `validation_primary` (PNG, PDF, SVG and JSON with checksums). Regenerate both with `python scripts/plot_diagnostics.py voting primary` in the code repository.

Occlusion-VPMI-GRPO uses the body of each observation. The full-span diagnostic remains separately specified. It is scheduled after the dispatched Stage 1 runs and is excluded from the primary three-arm totals.

### Proposition 1 · SkinCon held-out answers

The proposed direction is a gain in positive F1 together with a loss in negative specificity after adding the occlusion reward. The direct contrast holds the outcome reward, initial adapter, number of updates and prompt schedule fixed. Changes below use the second arm minus the first in percentage points, with paired 95% percentile intervals from 10,000 resamples of 644 image-content groups, seed 2027. The intervals describe the given checkpoints. They omit training variability and cannot adjust for missing patient identifiers.

| Reference | Comparison | Prompt | Change in positive F1 | Change in negative specificity |
|---|---|---|---:|---:|
| Outcome-GRPO | Occlusion-VPMI-GRPO | structured | -5.00 [-5.70, -4.31] | -1.15 [-1.33, -0.98] |
| SFT-Only | Outcome-GRPO | structured | -4.91 [-5.73, -4.08] | -2.30 [-2.49, -2.11] |
| SFT-Only | Occlusion-VPMI-GRPO | structured | -9.91 [-10.93, -8.89] | -3.45 [-3.69, -3.21] |
| Outcome-GRPO | Occlusion-VPMI-GRPO | raw | -0.41 [-0.75, -0.06] | -0.08 [-0.18, +0.02] |
| SFT-Only | Outcome-GRPO | raw | -4.45 [-5.18, -3.72] | -2.15 [-2.33, -1.97] |
| SFT-Only | Occlusion-VPMI-GRPO | raw | -4.86 [-5.60, -4.14] | -2.23 [-2.41, -2.04] |

Outcome GRPO recovered 105 positive annotations missed by SFT and lost one previously correct positive. It also switched 683 correct exclusions to false positives and recovered 16 exclusions. The resulting 104 extra true positives came with 667 extra false positives. This explains why positive F1 fell even though the policy detected more annotated findings. Both methods returned valid binary answers to every structured question.

**Structured Occlusion-VPMI-GRPO versus Outcome-GRPO.** Positive F1 changed by -5.00 points and specificity changed by -1.15 points. The two point estimates do not jointly follow the proposed direction. This comparison does not demonstrate Proposition 1 on the available split.

Among 29,002 negative annotations, the net change in correct exclusions was -333. Direct label switches contributed -86, and switches to or from invalid responses contributed -247. A higher error rate on negatives alone would be insufficient to establish the paired prediction. The Derm7pt endpoint remains unmeasured.

**After image exclusions · structured.** On the 602 remaining images (600 groups), the corresponding changes are -4.98 [-5.71, -4.27] for positive F1 and -1.14 [-1.32, -0.97] for specificity. The joint directional prediction does not hold for these point estimates. See the [restricted evaluation](TASK-002_overlap.md).

**After image exclusions · raw.** On the 602 remaining images (600 groups), the corresponding changes are -0.50 [-0.86, -0.15] for positive F1 and -0.10 [-0.20, +0.01] for specificity. The joint directional prediction does not hold for these point estimates. See the [restricted evaluation](TASK-002_overlap.md).

The original validation curves retain 16 of 323 cases with geometric evidence of overlap. All main scores below preserve the requested test denominators. The restricted estimates exclude flagged paths and related questions. No test scores were used for training or checkpoint selection.

### Matched evaluation on Qwen3.5-9B

Each value is a percentage. Estimates use the final checkpoint of each arm, greedy decoding and a 512-token maximum. The 207 DDI V–VI cases are a subset of the 656 biopsy-confirmed cases. SkinCon uses 646 images with all 48 finding queries per image. Macro-F1 averages the finding-specific F1 scores. Positive F1 and negative specificity pool decisions. All unparsed answers count as errors.

| Method | Prompt | SkinCon Macro-F1 | Pos F1 | Neg. Spec. | Fitzpatrick Acc | DDI BAcc | DDI Mal. Sens. | V–VI BAcc | V–VI Mal. Sens. |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Zero-shot | structured | 13.99 | 23.19 | 59.69 | 68.30 | 53.76 | 52.05 | 48.82 | 41.67 |
| SFT-Only | structured | 36.52 | 64.41 | 94.98 | 37.93 | 15.33 | 4.68 | 16.21 | 10.42 |
| Outcome-GRPO | structured | 33.37 | 59.50 | 92.68 | 42.97 | 18.85 | 7.60 | 20.40 | 12.50 |
| Occlusion-VPMI-GRPO | structured | 26.52 | 54.50 | 91.54 | 57.10 | 32.62 | 23.39 | 29.82 | 18.75 |
| Zero-shot | raw | 17.11 | 27.58 | 66.74 | 72.83 | 64.56 | 42.11 | 58.18 | 33.33 |
| SFT-Only | raw | 34.94 | 62.46 | 94.33 | 70.27 | 54.05 | 95.32 | 49.29 | 91.67 |
| Outcome-GRPO | raw | 31.59 | 58.01 | 92.18 | 75.00 | 59.07 | 89.47 | 51.95 | 81.25 |
| Occlusion-VPMI-GRPO | raw | 31.50 | 57.60 | 92.10 | 72.57 | 57.38 | 90.64 | 49.84 | 83.33 |

| Method | Prompt | MedThinkVQA Acc | IU Pos F1 | IU Neg. Spec. | VGMED Pointing | VGMED Acc at IoU ≥ 0.5 |
|---|---|---:|---:|---:|---:|---:|
| Zero-shot | structured | 37.36 | 72.92 | 98.20 | 0.01 | 0.00 |
| SFT-Only | structured | 0.00 | 87.23 | 99.64 | 0.00 | 0.00 |
| Outcome-GRPO | structured | 0.00 | 90.00 | 99.28 | 0.00 | 0.00 |
| Occlusion-VPMI-GRPO | structured | 0.83 | 90.00 | 99.28 | 0.00 | 0.00 |
| Zero-shot | raw | 23.61 | 75.73 | 97.66 | 39.40 | 20.57 |
| SFT-Only | raw | 42.22 | 89.80 | 99.46 | 25.99 | 6.64 |
| Outcome-GRPO | raw | 40.42 | 90.20 | 99.10 | 26.39 | 6.82 |
| Occlusion-VPMI-GRPO | raw | 39.31 | 90.20 | 99.10 | 26.67 | 7.09 |

The IU-Xray findings are derived from explicit report statements and are weak labels. VGMED covers 12,574 questions with reference boxes. The last two columns measure localization from text coordinates with the standard prompt. Neither measures yes/no accuracy. The separate explicit-coordinate sensitivity condition is recorded below.

### How often did the answer fail to map to a label?

Counts use one greedy prediction per question and style. All unparsed answers remain errors. A length stop means the answer reached 512 generated tokens. A repeated observation sequence has more than ten observation openings at that limit and no diagnosis or answer opening. The last column counts answers in a valid structured trace that still failed the label or coordinate parser. These columns can overlap.

| Dataset | Arm | Questions | Raw unparsed | Structured unparsed | Raw length stops | Structured length stops | Repeated observations at limit | Valid trace but unparsed |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| SkinCon | SFT-Only | 31,008 | 0 | 0 | 0 | 0 | 0 | 0 |
| SkinCon | Outcome-GRPO | 31,008 | 0 | 0 | 0 | 0 | 0 | 0 |
| SkinCon | Occlusion-VPMI-GRPO | 31,008 | 0 | 463 | 0 | 463 | 3 | 0 |
| DDI | SFT-Only | 656 | 8 | 478 | 0 | 0 | 0 | 478 |
| DDI | Outcome-GRPO | 656 | 1 | 422 | 0 | 0 | 0 | 422 |
| DDI | Occlusion-VPMI-GRPO | 656 | 16 | 262 | 0 | 36 | 0 | 226 |
| Fitzpatrick17k | SFT-Only | 3,000 | 9 | 1,313 | 0 | 0 | 0 | 1,313 |
| Fitzpatrick17k | Outcome-GRPO | 3,000 | 13 | 1,135 | 0 | 0 | 0 | 1,135 |
| Fitzpatrick17k | Occlusion-VPMI-GRPO | 3,000 | 71 | 496 | 2 | 99 | 0 | 397 |
| MedThinkVQA | SFT-Only | 720 | 0 | 720 | 0 | 0 | 0 | 720 |
| MedThinkVQA | Outcome-GRPO | 720 | 1 | 718 | 0 | 0 | 0 | 717 |
| MedThinkVQA | Occlusion-VPMI-GRPO | 720 | 8 | 703 | 0 | 13 | 0 | 690 |
| IU-Xray | SFT-Only | 607 | 0 | 0 | 0 | 0 | 0 | 0 |
| IU-Xray | Outcome-GRPO | 607 | 0 | 0 | 0 | 0 | 0 | 0 |
| IU-Xray | Occlusion-VPMI-GRPO | 607 | 0 | 0 | 0 | 0 | 0 | 0 |
| VGMED_Box | SFT-Only | 12,574 | 2,120 | 12,574 | 0 | 0 | 0 | 12,574 |
| VGMED_Box | Outcome-GRPO | 12,574 | 2,158 | 12,574 | 0 | 0 | 0 | 12,574 |
| VGMED_Box | Occlusion-VPMI-GRPO | 12,574 | 1,946 | 12,574 | 0 | 222 | 0 | 12,351 |
| VGMED_Box_coords | SFT-Only | 12,574 | 110 | 8,185 | 0 | 0 | 0 | 8,185 |
| VGMED_Box_coords | Outcome-GRPO | 12,574 | 65 | 5,528 | 0 | 0 | 0 | 5,528 |
| VGMED_Box_coords | Occlusion-VPMI-GRPO | 12,574 | 78 | 2,339 | 0 | 213 | 0 | 2,126 |

### Training behavior on the matched prompt stream

Each window contains 6,400 prompt groups and 51,200 sampled responses per arm. Order, group IDs and counts match at every step. Accuracy counts exact answers during training. Format follows the parser. Length stops count samples that reached 512 tokens. KL is the logged objective statistic, averaged across updates. Validation and test metrics appear separately.

| Updates | Arm | Accuracy % | Format % | Tokens / response | Length stops | Mean KL | Time / update (s) |
|---|---|---:|---:|---:|---:|---:|---:|
| 1–200 | Outcome-GRPO | 29.516 | 99.998 | 61.18 | 0 | 0.00354 | 7.87 |
| 1–200 | Occlusion-VPMI-GRPO | 29.443 | 99.998 | 60.82 | 0 | 0.00367 | 9.07 |
| 201–400 | Outcome-GRPO | 33.457 | 99.994 | 59.20 | 2 | 0.01058 | 7.68 |
| 201–400 | Occlusion-VPMI-GRPO | 33.525 | 99.992 | 58.99 | 3 | 0.01123 | 8.79 |
| 401–600 | Outcome-GRPO | 35.018 | 99.998 | 59.84 | 0 | 0.01385 | 7.46 |
| 401–600 | Occlusion-VPMI-GRPO | 34.955 | 99.998 | 59.22 | 0 | 0.01422 | 8.62 |
| 601–800 | Outcome-GRPO | 37.016 | 100.000 | 60.11 | 0 | 0.01485 | 7.42 |
| 601–800 | Occlusion-VPMI-GRPO | 37.096 | 100.000 | 59.73 | 0 | 0.01526 | 8.54 |
| 801–1,000 | Outcome-GRPO | 36.072 | 99.998 | 60.91 | 0 | 0.01613 | 7.43 |
| 801–1,000 | Occlusion-VPMI-GRPO | 36.176 | 100.000 | 60.84 | 0 | 0.01607 | 8.60 |
| 1,001–1,200 | Outcome-GRPO | 38.160 | 99.998 | 61.75 | 1 | 0.01590 | 7.54 |
| 1,001–1,200 | Occlusion-VPMI-GRPO | 38.178 | 99.996 | 61.62 | 1 | 0.01712 | 8.71 |
| 1,201–1,400 | Outcome-GRPO | 38.738 | 100.000 | 60.33 | 0 | 0.01849 | 7.40 |
| 1,201–1,400 | Occlusion-VPMI-GRPO | 37.988 | 99.777 | 62.03 | 39 | 0.15489 | 9.92 |
| 1,401–1,600 | Outcome-GRPO | 41.586 | 99.996 | 61.16 | 0 | 0.01878 | 7.39 |
| 1,401–1,600 | Occlusion-VPMI-GRPO | 37.262 | 99.162 | 74.68 | 283 | 0.52080 | 15.53 |
| 1,601–1,800 | Outcome-GRPO | 43.783 | 99.996 | 60.81 | 0 | 0.02186 | 7.32 |
| 1,601–1,800 | Occlusion-VPMI-GRPO | 38.254 | 99.189 | 84.89 | 318 | 0.57943 | 16.64 |
| 1,801–2,000 | Outcome-GRPO | 44.383 | 100.000 | 60.52 | 0 | 0.02145 | 7.30 |
| 1,801–2,000 | Occlusion-VPMI-GRPO | 38.629 | 99.074 | 92.23 | 424 | 0.60559 | 17.21 |

### MedThinkVQA majority voting · Outcome-GRPO

Each budget takes a prefix of a single set of 16 draws per question at temperature 0.8. A wrong or empty vote receives no credit. The structured prompt is the planned primary condition. The raw prompt was added before GRPO training after the supervised model failed to express answers as option letters. Paired gains, losses, abstentions and uncertainty estimates appear in the detailed voting tables below.

| Prompt | N = 1 | N = 2 | N = 4 | N = 8 | N = 16 |
|---|---:|---:|---:|---:|---:|
| structured | 0.14 | 0.14 | 0.28 | 0.56 | 1.11 |
| raw | 39.03 | 39.31 | 39.86 | 39.72 | 40.42 |

Training curves, exact checkpoint paths, paired subgroup comparisons, diagnostic counts and incident tracebacks follow in the execution record.

### Replayed validation after removing possible image matches

Replayed 22 checkpoints including the starting SFT adapter for each arm. All 7,106 decisions used the full, ordered inference batches and the original stopping rule. Scoring then removed 7 positive and 9 negative questions identified in the image review. The retained validation set has 141 positive and 166 negative questions. Across 10 of 22 checkpoints, every full-cohort aggregate matched the training log exactly. The starting decision digests matched across arms. The logs contain no per-case decisions for comparison.

**Outcome only replay discrepancies.** Steps 200, 400, 600, 800, 1400. Maximum absolute difference in positive F1 0.710 points and specificity 0.571 points. The original logs remain authoritative for the initial validation curve. Compare full and retained metrics within this replay to isolate the effect of removing cases.

**Occlusion · body replay discrepancies.** Steps 400, 600, 800, 1400, 1600, 1800, 2000. Maximum absolute difference in positive F1 0.649 points and specificity 0.571 points. The original logs remain authoritative for the initial validation curve. Compare full and retained metrics within this replay to isolate the effect of removing cases.

| Step | Policy | Replayed F1 % | Retained F1 % | Replayed specificity % | Retained specificity % | Invalid on retained cases |
|---:|---|---:|---:|---:|---:|---:|
| 0 | Outcome only | 87.16 | 87.23 | 89.14 | 89.16 | 0 |
| 0 | Occlusion · body | 87.16 | 87.23 | 89.14 | 89.16 | 0 |
| 200 | Outcome only | 87.87 | 87.59 | 86.86 | 86.75 | 0 |
| 200 | Occlusion · body | 87.87 | 87.59 | 86.86 | 86.75 | 0 |
| 400 | Outcome only | 88.54 | 88.29 | 84.57 | 84.34 | 0 |
| 400 | Occlusion · body | 88.25 | 88.00 | 84.00 | 83.73 | 0 |
| 600 | Outcome only | 89.17 | 88.96 | 85.14 | 84.94 | 0 |
| 600 | Occlusion · body | 89.24 | 89.04 | 84.57 | 84.34 | 0 |
| 800 | Outcome only | 89.03 | 88.81 | 86.29 | 86.14 | 0 |
| 800 | Occlusion · body | 88.82 | 88.59 | 85.14 | 84.94 | 0 |
| 1,000 | Outcome only | 89.24 | 89.04 | 84.57 | 84.34 | 0 |
| 1,000 | Occlusion · body | 89.59 | 89.40 | 84.57 | 84.34 | 0 |
| 1,200 | Outcome only | 88.67 | 88.44 | 86.29 | 86.14 | 0 |
| 1,200 | Occlusion · body | 88.75 | 88.51 | 85.71 | 85.54 | 0 |
| 1,400 | Outcome only | 88.03 | 87.76 | 85.71 | 85.54 | 0 |
| 1,400 | Occlusion · body | 87.66 | 87.37 | 85.71 | 85.54 | 0 |
| 1,600 | Outcome only | 88.75 | 88.51 | 85.71 | 85.54 | 0 |
| 1,600 | Occlusion · body | 87.38 | 87.07 | 85.14 | 84.94 | 1 |
| 1,800 | Outcome only | 87.66 | 87.37 | 85.71 | 85.54 | 0 |
| 1,800 | Occlusion · body | 86.18 | 85.81 | 85.71 | 85.54 | 5 |
| 2,000 | Outcome only | 87.95 | 87.67 | 86.29 | 86.14 | 0 |
| 2,000 | Occlusion · body | 85.34 | 84.93 | 84.00 | 83.73 | 10 |

The validation curves are descriptive. All held-out results use the fixed final update. The local figure manifest is `/225045038/CausalDDx/outputs/figures/validation_primary_retained.json`. [Reproduction steps](https://github.com/yuhos16/CausalDDx/blob/main/docs/BASELINE_EXECUTION.md#replay-of-skincon-validation-after-image-review).

## Fixed checkpoints and audit files

[Execution log, checkpoint trajectories, diagnostics and tracebacks](TASK-002_execution.md). The [image review](TASK-002_overlap.md) gives original and retained endpoints and paired intervals. The [baseline runbook](https://github.com/yuhos16/CausalDDx/blob/main/docs/BASELINE_EXECUTION.md) describes training, recovery, scoring and plotting. All adapters, optimizer states, caches and raw decisions remain local.

| Run | Steps | Local checkpoint | Adapter SHA-256 |
|---|---:|---|---|
| q9_sft_open_v1 | 2,235 | `/225045038/CausalDDx/checkpoints/q9_sft_open_v1/step_0002235` | `fca01d731da4ebb53ef0a345e76d96404486d28e6c9c9407b5ca106ebe675aa9` |
| q9_outcome_open_v1 | 2,000 | `/225045038/CausalDDx/checkpoints/q9_outcome_open_v1/step_0002000` | `e0514832da438403bad76a4afb43ee092099af3084c624fcbbad6deb255d1aba` |
| q9_occlusion_open_v1 | 2,000 | `/225045038/CausalDDx/checkpoints/q9_occlusion_open_v1/step_0002000` | `916583d648531a0ef94883e92768e89b055ce0759eabf7dd2df2d7d61236bd15` |

<!-- live_GPU_start -->
## Updated GPU utilization through the latest training snapshot

Sampling started at 2026-12-14T20:56:22 UTC. This snapshot ends at 2026-12-15T21:33:41 UTC. Every 10 seconds the executor sampled hardware GPU utilization and memory use with nvidia-smi. The audit weights the prior sample by the elapsed interval. It excludes gaps longer than 30 seconds. The rolling minimum uses only complete 60-minute windows. Memory use is reported separately. These hardware counters do not measure model accuracy or effective FLOPS.

| GPU | Session mean % | Lowest 60 min mean % | Last 60 min mean % | Longest continuous below 70% (min) | Mean VRAM % | Gaps |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 80.79 | 65.56 | 85.17 | 7.17 | 86.57 | 0 |
| 1 | 82.03 | 70.31 | 85.99 | 7.33 | 86.85 | 0 |
| 2 | 81.51 | 68.68 | 84.75 | 7.33 | 86.70 | 0 |
| 3 | 81.35 | 68.59 | 84.41 | 7.17 | 86.75 | 0 |
| 4 | 84.13 | 67.60 | 88.14 | 7.33 | 78.34 | 0 |
| 5 | 84.81 | 67.31 | 89.43 | 7.17 | 75.24 | 0 |
| 6 | 84.83 | 68.50 | 89.53 | 7.17 | 77.58 | 0 |
| 7 | 85.02 | 68.89 | 87.55 | 7.33 | 73.57 | 0 |

### Supplemental one-second utilization record

This independent series runs from 2026-12-14T23:46:58 to 2026-12-15T21:33:48 UTC. It starts during Outcome GRPO and excludes the earlier discovery, setup and restart periods. The full ten-second series above retains those periods. Both audits weight utilization by elapsed time and exclude gaps over 30 seconds.

| GPU | Samples | Mean % | Lowest 60 min mean % | Last 60 min mean % | Longest below 70% (s) | Gaps |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 78,203 | 81.72 | 66.56 | 84.21 | 173.06 | 0 |
| 1 | 78,203 | 82.91 | 68.22 | 84.67 | 209.09 | 0 |
| 2 | 78,203 | 82.89 | 67.46 | 84.98 | 208.09 | 0 |
| 3 | 78,203 | 82.16 | 68.80 | 84.31 | 208.09 | 0 |
| 4 | 78,203 | 85.61 | 67.81 | 88.26 | 169.45 | 0 |
| 5 | 78,203 | 86.06 | 67.58 | 88.70 | 149.00 | 0 |
| 6 | 78,203 | 86.10 | 68.71 | 88.72 | 239.12 | 0 |
| 7 | 78,203 | 86.56 | 68.63 | 87.83 | 148.00 | 0 |

Research workloads only through this snapshot. This includes discovery, model initialization, compilation, evaluation, training, validation, checkpoint I/O and process restarts.
<!-- live_GPU_end -->

## Additional reward range experiment

All dispatched tasks on the available data have reached their reporting milestone. The supplemental control follows the earlier declaration in the [execution record](TASK-002_execution.md). It scores the span from the first token of the concept value through the observation body, including the status. Keep the SFT adapter, 2,000 updates, prompt groups, sampling, occlusion baseline, optimizer, and inference schedule fixed. Evaluate the terminal adapter regardless of its validation curve. Use the verified placement of the frozen reference microbatches for longer responses. This affects the worker assignment only. The primary tasks retain their reported status. `STATE.json` tracks this comparison separately under `supplemental_run`.

## 2026-12-15 15:06 UTC · BLOCKED · ModuleNotFoundError: No module named 'execution_report'

Supplemental checkpoint relay failed while rendering the step 3 report. The launcher already validated the saved queue and resumed the four policy and four rollout ranks. The failed local draft was saved outside Git.

```text
Traceback (most recent call last):
  File "/225045038/.causalddx-local/session/supplement/sft_status.py", line 107, in <module>
    from execution_report import execution_lines
ModuleNotFoundError: No module named 'execution_report'
```

## 2026-12-15 15:06 UTC · IN_PROGRESS · loaded report helper from its local directory

The isolated report process now explicitly searches the local utility folder. Import verification passed. Rechecking the same checkpoint and committed validation denominators from the beginning. No training inputs or optimizer settings were touched.

<!-- q9_fullstep_open_v1 start -->
## Occlusion sensitivity including the concept and status · q9_fullstep_open_v1

Last verified at 2026-12-15T21:33:25Z. Step 2,000/2,000. Duration 6.520 hours across launches. All 4 optimizer and RNG partitions are present. The 256 LoRA tensors are finite.

Latest `/225045038/CausalDDx/checkpoints/q9_fullstep_open_v1/step_0002000`. Best `/225045038/CausalDDx/checkpoints/q9_fullstep_open_v1/step_0000186`. Latest adapter SHA-256 `6310382bd10f9c4d6f57ca41343465ad06175e0f45fe6e569c7bd741b0d5f897`.

Verified step 2,000 against the shared model state, standalone export and all 4 Adam partitions. The first and second moments are finite with nonnegative second moments, all optimizer counters agree, and every rank RNG archive passes its CRC check.

All 64,000 ordered prompt groups match the independent replay through update 2,000. They produced 512,000 responses, 38,902,338 completion tokens and 446 length stops. The digest of the checked prefix is f568f9b2134555201507994e4eecba569633d41289bb715395cb467e44bf721c. The first-update mean absolute log probability difference was 0.002032. Maximum observed gradient norm 25.98513. Mean wall time per optimizer step 11.462 s, excluding setup, validation and checkpointing.

The declared additional comparison includes the concept, status and body of each observation for both scoring and local advantage assignment.

Token alignment covered 824,147 of 824,165 parsed observations. 62,920 of 64,000 prompt groups had at least one nonzero standardized advantage. Deduplication reduced frozen reference work to 441,506 distinct sequences across updates, preserving all 512,000 terms in the loss.

Mean policy-rank-zero train time 10.204 s per update and remaining synchronization or wait time 1.257 s. The mean of the per-step maximum generation times was 7.937 s. The matching mean for reference scoring on the rollout cards was 3.963 s. These phases overlap. Minimum free rollout memory was 1.40 GiB. Peak allocated policy memory was 39.79 GiB.

Across 8,000 paired worker batches, the policy rank processed both image conditions of two in six reference microbatches in 7,271 cases, four in six in 232 cases (longest response 320–415 tokens), and five in six in 497 cases (at least 416 tokens). Each remainder stayed on the paired rollout rank. There were 8 independent replays at the longer placements, each requiring exact token scores. This accounted for 166,238 distinct sequences (37.65%). The mean of the slowest policy reference calls was 2.857 s per step, included in training time. Each policy temporarily installed the frozen SFT adapter. Every checkpoint holds a fully scored pending batch until the final update.

After update 1 all four ranks rescored the entire next batch on their policy cards. Across both original and gray images, the maximum absolute difference in individual token log probabilities was 0. The largest rank mean absolute error was 0 against the prespecified 0.001 tolerance.

Mean original-minus-gray reference log probabilities, summed within each evidence span before standardization.

| Sign | Matched spans | Mean log probability difference |
|---|---:|---:|
| positive | 773,952 | 14.262862 |
| negative | 50,195 | 1.384173 |

The following means use each rollout process’s logged batches at offsets 10, 20 and so on, through the most recent consumed batch. The paired training rank receives those completions through a local socket.

| Generator GPU | Trainer GPU | Sampled batches | Generation s | Reference s |
|---:|---:|---:|---:|---:|
| 0 | 4 | 199 | 6.433 | 3.293 |
| 1 | 5 | 199 | 6.587 | 3.312 |
| 2 | 6 | 199 | 6.129 | 3.541 |
| 3 | 7 | 199 | 6.540 | 3.365 |

Independent replay rechecked all 20 published pending batches (382,408 sampled tokens) against updates 4, 187, 201, 400, 401, 596, 601, 750, 801, 951, 1001, 1138, 1201, 1337, 1401, 1532, 1601, 1728, 1801, 1925. The first was consumed after a process restart. Later comparisons re-evaluated saved queues without restarting the optimizer. Token counts, behavior versions, ordered prompt groups, outcome and format scores, evidence spans and distinct reference counts agreed with the consumed updates. Both polarity-specific log probability differences also matched on each replay.

| Step | Rolling rollout Acc % | Mean KL | Validation Acc % | Positive F1 % | Negative specificity % | Invalid |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | – | – | 88.24 | 87.16 | 89.14 | 0 |
| 3 | 27.21 | 0.000085 | 88.54 | 87.54 | 89.14 | 0 |
| 186 | 31.14 | 0.021913 | 88.85 | 88.75 | 82.86 | 0 |
| 200 | 31.98 | 0.023815 | 88.85 | 88.75 | 82.86 | 0 |
| 399 | 33.38 | 0.103200 | 88.54 | 88.62 | 81.14 | 0 |
| 400 | 33.70 | 0.103189 | 88.54 | 88.62 | 81.14 | 0 |
| 595 | 32.80 | 0.221392 | 88.24 | 88.34 | 80.57 | 0 |
| 600 | 33.67 | 0.224148 | 88.24 | 88.34 | 80.57 | 0 |
| 749 | 32.84 | 0.453722 | 88.24 | 88.34 | 80.57 | 0 |
| 800 | 31.44 | 0.458876 | 88.24 | 88.34 | 80.57 | 0 |
| 950 | 30.64 | 0.617609 | 88.54 | 88.62 | 81.14 | 0 |
| 1000 | 32.30 | 0.658290 | 88.24 | 88.34 | 80.57 | 0 |
| 1137 | 34.19 | 0.757239 | 87.93 | 88.07 | 80.00 | 0 |
| 1200 | 32.20 | 0.766507 | 87.93 | 88.07 | 80.00 | 0 |
| 1336 | 32.87 | 0.847375 | 88.54 | 88.62 | 81.14 | 0 |
| 1400 | 31.88 | 0.865984 | 88.54 | 88.62 | 81.14 | 0 |
| 1531 | 32.68 | 0.900446 | 88.85 | 88.89 | 81.71 | 0 |
| 1600 | 35.40 | 0.908118 | 88.85 | 88.89 | 81.71 | 1 |
| 1727 | 33.75 | 0.917347 | 88.54 | 88.47 | 82.29 | 0 |
| 1800 | 34.71 | 0.929766 | 88.54 | 88.47 | 82.29 | 0 |
| 1924 | 34.90 | 0.938170 | 88.24 | 88.12 | 82.29 | 0 |
| 2000 | 34.27 | 0.958802 | 88.24 | 88.12 | 82.29 | 0 |

Training statistics use the last 50 optimizer steps or all available steps if fewer. Validation metrics are over 323 fixed SkinCon prompts. They are separate from the 31,008 held-out test questions.

<!-- q9_fullstep_open_v1 end -->

## 2026-12-15T21:37:55Z · Occlusion-FullStep-GRPO metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | DDI full_ood_656 | raw | 656 | 44.66 | 59.36 | 44.81 | 90.06 | – | – | – | – |
| Qwen3.5-9B | DDI V-VI | raw | 207 | 35.75 | 51.63 | 35.99 | 81.25 | – | – | – | – |
| Qwen3.5-9B | DDI full_ood_656 | structured | 656 | 29.57 | 23.60 | 33.05 | 11.11 | – | – | – | – |
| Qwen3.5-9B | DDI V-VI | structured | 207 | 31.40 | 24.08 | 32.46 | 10.42 | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test | raw | 720 | 39.58 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test | structured | 720 | 0.00 | – | – | – | – | – | – | – |
| Qwen3.5-9B | Fitzpatrick17k ood_3k | raw | 3000 | 75.50 | 75.50 | 75.54 | 81.80 | – | – | – | – |
| Qwen3.5-9B | Fitzpatrick17k ood_3k | structured | 3000 | 46.67 | 46.67 | 48.24 | 13.60 | – | – | – | – |

Qwen3.5-9B DDI raw at 512 tokens · 5/656 unparsed, 0 at cap.

Qwen3.5-9B DDI structured at 512 tokens · 376/656 unparsed, 9 at cap, 647 format-valid.

Qwen3.5-9B MedThinkVQA raw at 512 tokens · 0/720 unparsed, 0 at cap.

Qwen3.5-9B MedThinkVQA structured at 512 tokens · 720/720 unparsed, 1 at cap, 719 format-valid.

Qwen3.5-9B Fitzpatrick17k raw at 512 tokens · 11/3000 unparsed, 0 at cap.

Qwen3.5-9B Fitzpatrick17k structured at 512 tokens · 982/3000 unparsed, 50 at cap, 2949 format-valid.

### MedThinkVQA structured answer fields

The prompt asks for a single option letter. The first column of counts uses the original parser. For answers it rejected, compare the full answer field with the text of the options in that question after case folding and collapsing whitespace. Duplicate wording can yield multiple matches. This diagnostic reads no answer keys. A match says nothing about correctness. Every rejected answer remains an error in the benchmark.

| Qwen3.5-9B | Letter parsed | No single nonempty field | One text match | Multiple matches | No text match |
|---|---:|---:|---:|---:|---:|
| zero | 654 | 66 | 0 | 0 | 0 |
| q9_sft_open_v1 | 0 | 0 | 302 | 3 | 415 |
| q9_outcome_open_v1 | 2 | 1 | 381 | 3 | 333 |
| q9_occlusion_open_v1 | 17 | 13 | 302 | 2 | 386 |
| q9_fullstep_open_v1 | 0 | 1 | 396 | 3 | 320 |

[Audit script](https://github.com/yuhos16/CausalDDx/blob/main/scripts/audit_choice_text.py). Local count and prediction digests are in `/225045038/CausalDDx/outputs/choice_text_open.json`.


The original zero-shot and SFT score files predate some answer counters. The first diagnostic pass raised `KeyError: 'missing_answer'`. The audit now replays the same parser on every saved output and checks all previously recorded counters. The tests passed in both environments (217 each).

## 2026-12-15T21:46:56Z · Occlusion-FullStep-GRPO metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | SkinCon test_content_grouped | raw | 31008 | 88.33 | – | 26.35 | – | 88.18 | 50.08 | – | – |
| Qwen3.5-9B | SkinCon test_content_grouped | structured | 31008 | 88.85 | – | 26.88 | – | 88.69 | 51.40 | – | – |
| Qwen3.5-9B | IU-Xray test_explicit | raw | 607 | 97.86 | – | 63.46 | – | 98.56 | 87.62 | – | – |
| Qwen3.5-9B | IU-Xray test_explicit | structured | 607 | 98.35 | – | 64.02 | – | 99.10 | 90.20 | – | – |

Qwen3.5-9B SkinCon raw at 512 tokens · 0/31008 unparsed, 0 at cap.

Qwen3.5-9B SkinCon structured at 512 tokens · 5/31008 unparsed, 5 at cap, 31003 format-valid.

Qwen3.5-9B IU-Xray raw at 512 tokens · 0/607 unparsed, 0 at cap.

Qwen3.5-9B IU-Xray structured at 512 tokens · 0/607 unparsed, 0 at cap, 607 format-valid.

## 2026-12-15T21:58:22Z · Occlusion-FullStep-GRPO metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | VGMED localization_IoU50 | raw | 12574 | 7.25 | – | – | – | – | – | 27.06 | 13.77 |
| Qwen3.5-9B | VGMED localization_IoU50 | structured | 12574 | 0.00 | – | – | – | – | – | 0.00 | 0.00 |
| Qwen3.5-9B | VGMED localization_IoU50_coords_sensitivity | raw | 12574 | 5.67 | – | – | – | – | – | 25.46 | 12.79 |
| Qwen3.5-9B | VGMED localization_IoU50_coords_sensitivity | structured | 12574 | 3.40 | – | – | – | – | – | 17.26 | 8.68 |

Qwen3.5-9B VGMED raw at 512 tokens · 1654/12574 unparsed, 0 at cap.

Qwen3.5-9B VGMED structured at 512 tokens · 12574/12574 unparsed, 102 at cap, 12472 format-valid.

Qwen3.5-9B VGMED raw at 512 tokens · 56/12574 unparsed, 0 at cap.

Qwen3.5-9B VGMED structured at 512 tokens · 4329/12574 unparsed, 78 at cap, 12496 format-valid.
