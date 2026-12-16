# TASK-002 · Supervised and reinforcement learning baselines

**Derm7pt follow-up** · The [authorized release](TASK-001_derm7pt.md) arrived after the original training cohorts were locked. Historic references to unavailable data describe those runs. The additional evaluation is reported separately.

## Cross-split image review · 2026-12-15T08:19:29Z

**The unfiltered cohorts have evidence of image overlap.** The extended local feature search supersedes the first fixed-crop screen. There are 335 distinct pairs with geometric support, involving 274 training and 310 held-out paths. We also retained one unresolved grid candidate. Shared illustrations or templates may account for some matches. No patient identifier was recovered.

A locked sensitivity cohort keeps 654 of 656 DDI images, 2,754 of 3,000 Fitzpatrick17k images, 602 of 646 SkinCon images and 12,571 of 12,574 VGMED queries. It keeps all 720 MedThinkVQA and 607 IU-Xray questions. The exclusion list was frozen without reading affected prediction values. The same mask applies to every matching arm. Original scores remain in the leaderboard to document the full experiments. Use the [paired restricted-cohort analysis](TASK-002_overlap.md) alongside the original figures. Patient-level independence cannot be verified.

The locked 47,651-example training cohort is unchanged. Of 515 validation cases, 498 have no flagged image. For each arm the reported reference uses the final scheduled update, with no held-out checkpoint selection. Training trajectories on the original validation subset remain provisional. See the [integrity inventory](../INVENTORY/DATASETS.md) for coverage and limitations.

## Completed controls on the available cohort

All three planned 9B controls and the additional reward-scope comparison finished. The leaderboard audit reconciled 512,152 predictions, 74 rows and 240 output shards for these controls. The 2,235-step SFT model supplied the same initial adapter for all three 2,000-step GRPO branches. All 64,000 prompt groups and 512,000 samples per branch were checked against the declared schedule. The shared prompt order has SHA-256 `f568f9b2134555201507994e4eecba569633d41289bb715395cb467e44bf721c`. For each checkpoint the 122,278 common evaluation inputs also matched zero-shot records in prompt hash and length.

**Scope.** Derm7pt requires authorized access. This removes one training source, a second positive/negative benchmark and one voting curve. SkinCon uses grouped image content because subject identifiers are unavailable. No MIMIC-CXR data was used. The full planned matrix remains incomplete. See the [frozen cohort inventory](../INVENTORY/DATASETS.md) and [metric rows](../METRICS/leaderboard.csv).

The voting and validation plots are available locally in `/225045038/CausalDDx/outputs/figures/` as `medthink_voting` and `validation_controls` (PNG, PDF, SVG and JSON with checksums). Regenerate both with `python scripts/plot_diagnostics.py voting training` in the code repository.

Occlusion-VPMI-GRPO uses the original observation body. Occlusion-FullStep-GRPO is the additional comparison recorded before the occlusion test results. It includes the concept and status in the likelihood and local advantage. The two rows come from independent runs. No result was selected between them.

### Proposition 1 · SkinCon held-out answers

The proposed direction is a gain in positive F1 together with a loss in negative specificity after adding the occlusion reward. The direct contrast holds the outcome reward, initial adapter, number of updates and prompt schedule fixed. Changes below use the second arm minus the first in percentage points, with paired 95% percentile intervals from 10,000 resamples of 644 image-content groups, seed 2027. The intervals describe the given checkpoints. They omit training variability and cannot adjust for missing patient identifiers.

| Reference | Comparison | Prompt | Change in positive F1 | Change in negative specificity |
|---|---|---|---:|---:|
| Outcome-GRPO | Occlusion-VPMI-GRPO | structured | -5.00 [-5.70, -4.31] | -1.15 [-1.33, -0.98] |
| Outcome-GRPO | Occlusion-FullStep-GRPO | structured | -8.10 [-8.82, -7.40] | -3.99 [-4.25, -3.73] |
| Occlusion-VPMI-GRPO | Occlusion-FullStep-GRPO | structured | -3.10 [-4.00, -2.20] | -2.84 [-3.13, -2.55] |
| SFT-Only | Outcome-GRPO | structured | -4.91 [-5.73, -4.08] | -2.30 [-2.49, -2.11] |
| SFT-Only | Occlusion-VPMI-GRPO | structured | -9.91 [-10.93, -8.89] | -3.45 [-3.69, -3.21] |
| SFT-Only | Occlusion-FullStep-GRPO | structured | -13.01 [-14.09, -11.92] | -6.29 [-6.61, -5.96] |
| Outcome-GRPO | Occlusion-VPMI-GRPO | raw | -0.41 [-0.75, -0.06] | -0.08 [-0.18, +0.02] |
| Outcome-GRPO | Occlusion-FullStep-GRPO | raw | -7.93 [-8.63, -7.21] | -4.00 [-4.25, -3.74] |
| Occlusion-VPMI-GRPO | Occlusion-FullStep-GRPO | raw | -7.52 [-8.22, -6.81] | -3.92 [-4.17, -3.67] |
| SFT-Only | Outcome-GRPO | raw | -4.45 [-5.18, -3.72] | -2.15 [-2.33, -1.97] |
| SFT-Only | Occlusion-VPMI-GRPO | raw | -4.86 [-5.60, -4.14] | -2.23 [-2.41, -2.04] |
| SFT-Only | Occlusion-FullStep-GRPO | raw | -12.38 [-13.39, -11.37] | -6.15 [-6.47, -5.82] |

Outcome GRPO recovered 105 positive annotations missed by SFT and lost one previously correct positive. It also switched 683 correct exclusions to false positives and recovered 16 exclusions. The resulting 104 extra true positives came with 667 extra false positives. This explains why positive F1 fell even though the policy detected more annotated findings. Both methods returned valid binary answers to every structured question.

**Structured Occlusion-VPMI-GRPO versus Outcome-GRPO.** Positive F1 changed by -5.00 points and specificity changed by -1.15 points. The two point estimates do not jointly follow the proposed direction. This comparison does not demonstrate Proposition 1 on the available split.

Among 29,002 negative annotations, the net change in correct exclusions was -333. Direct label switches contributed -86, and switches to or from invalid responses contributed -247. A higher error rate on negatives alone would be insufficient to establish the paired prediction. The Derm7pt endpoint remains unmeasured.

**Structured Occlusion-FullStep-GRPO versus Outcome-GRPO.** Positive F1 changed by -8.10 points and specificity changed by -3.99 points. The two point estimates do not jointly follow the proposed direction. This comparison does not demonstrate Proposition 1 on the available split.

Among 29,002 negative annotations, the net change in correct exclusions was -1,157. Direct label switches contributed -1,153, and switches to or from invalid responses contributed -4. A higher error rate on negatives alone would be insufficient to establish the paired prediction. The Derm7pt endpoint remains unmeasured.

### SkinCon after image review

Retain 602 images with 28,896 questions after the frozen review. Changes are percentage points with 95% intervals from 10,000 paired resamples of 600 groups. The [separate report](TASK-002_overlap.md) includes all endpoints and sample counts.

| Reference | Comparison | Prompt | Change in positive F1 | Change in negative specificity |
|---|---|---|---:|---:|
| Outcome-GRPO | Occlusion-VPMI-GRPO | structured | -4.98 [-5.71, -4.27] | -1.14 [-1.32, -0.97] |
| Outcome-GRPO | Occlusion-VPMI-GRPO | raw | -0.50 [-0.86, -0.15] | -0.10 [-0.20, +0.01] |
| Outcome-GRPO | Occlusion-FullStep-GRPO | structured | -8.26 [-8.99, -7.55] | -3.94 [-4.21, -3.68] |
| Outcome-GRPO | Occlusion-FullStep-GRPO | raw | -8.16 [-8.89, -7.44] | -3.98 [-4.25, -3.71] |
| Occlusion-VPMI-GRPO | Occlusion-FullStep-GRPO | structured | -3.28 [-4.17, -2.38] | -2.80 [-3.10, -2.50] |
| Occlusion-VPMI-GRPO | Occlusion-FullStep-GRPO | raw | -7.66 [-8.39, -6.92] | -3.89 [-4.14, -3.63] |

### Matched evaluation on Qwen3.5-9B

Each value is a percentage. Estimates use the final checkpoint of each arm, greedy decoding and a 512-token maximum. The 207 DDI V–VI cases are a subset of the 656 biopsy-confirmed cases. SkinCon uses 646 images with all 48 finding queries per image. Macro-F1 averages the finding-specific F1 scores. Positive F1 and negative specificity pool decisions. All unparsed answers count as errors.

| Method | Prompt | SkinCon Macro-F1 | Pos F1 | Neg. Spec. | Fitzpatrick Acc | DDI BAcc | DDI Mal. Sens. | V–VI BAcc | V–VI Mal. Sens. |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Zero-shot | structured | 13.99 | 23.19 | 59.69 | 68.30 | 53.76 | 52.05 | 48.82 | 41.67 |
| SFT-Only | structured | 36.52 | 64.41 | 94.98 | 37.93 | 15.33 | 4.68 | 16.21 | 10.42 |
| Outcome-GRPO | structured | 33.37 | 59.50 | 92.68 | 42.97 | 18.85 | 7.60 | 20.40 | 12.50 |
| Occlusion-VPMI-GRPO | structured | 26.52 | 54.50 | 91.54 | 57.10 | 32.62 | 23.39 | 29.82 | 18.75 |
| Occlusion-FullStep-GRPO | structured | 26.88 | 51.40 | 88.69 | 46.67 | 23.60 | 11.11 | 24.08 | 10.42 |
| Zero-shot | raw | 17.11 | 27.58 | 66.74 | 72.83 | 64.56 | 42.11 | 58.18 | 33.33 |
| SFT-Only | raw | 34.94 | 62.46 | 94.33 | 70.27 | 54.05 | 95.32 | 49.29 | 91.67 |
| Outcome-GRPO | raw | 31.59 | 58.01 | 92.18 | 75.00 | 59.07 | 89.47 | 51.95 | 81.25 |
| Occlusion-VPMI-GRPO | raw | 31.50 | 57.60 | 92.10 | 72.57 | 57.38 | 90.64 | 49.84 | 83.33 |
| Occlusion-FullStep-GRPO | raw | 26.35 | 50.08 | 88.18 | 75.50 | 59.36 | 90.06 | 51.63 | 81.25 |

| Method | Prompt | MedThinkVQA Acc | IU Pos F1 | IU Neg. Spec. | VGMED Pointing | VGMED Acc at IoU ≥ 0.5 |
|---|---|---:|---:|---:|---:|---:|
| Zero-shot | structured | 37.36 | 72.92 | 98.20 | 0.01 | 0.00 |
| SFT-Only | structured | 0.00 | 87.23 | 99.64 | 0.00 | 0.00 |
| Outcome-GRPO | structured | 0.00 | 90.00 | 99.28 | 0.00 | 0.00 |
| Occlusion-VPMI-GRPO | structured | 0.83 | 90.00 | 99.28 | 0.00 | 0.00 |
| Occlusion-FullStep-GRPO | structured | 0.00 | 90.20 | 99.10 | 0.00 | 0.00 |
| Zero-shot | raw | 23.61 | 75.73 | 97.66 | 39.40 | 20.57 |
| SFT-Only | raw | 42.22 | 89.80 | 99.46 | 25.99 | 6.64 |
| Outcome-GRPO | raw | 40.42 | 90.20 | 99.10 | 26.39 | 6.82 |
| Occlusion-VPMI-GRPO | raw | 39.31 | 90.20 | 99.10 | 26.67 | 7.09 |
| Occlusion-FullStep-GRPO | raw | 39.58 | 87.62 | 98.56 | 27.06 | 7.25 |

The IU-Xray findings are derived from explicit report statements and are weak labels. VGMED covers 12,574 questions with reference boxes. The last two columns measure localization from text coordinates with the standard prompt. Neither measures yes/no accuracy. The separate explicit-coordinate sensitivity condition is recorded below.

### How often did the answer fail to map to a label?

Counts use one greedy prediction per question and style. All unparsed answers remain errors. A length stop means the answer reached 512 generated tokens. A repeated observation sequence has more than ten observation openings at that limit and no diagnosis or answer opening. The last column counts answers in a valid structured trace that still failed the label or coordinate parser. These columns can overlap.

| Dataset | Arm | Questions | Raw unparsed | Structured unparsed | Raw length stops | Structured length stops | Repeated observations at limit | Valid trace but unparsed |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| SkinCon | SFT-Only | 31,008 | 0 | 0 | 0 | 0 | 0 | 0 |
| SkinCon | Outcome-GRPO | 31,008 | 0 | 0 | 0 | 0 | 0 | 0 |
| SkinCon | Occlusion-VPMI-GRPO | 31,008 | 0 | 463 | 0 | 463 | 3 | 0 |
| SkinCon | Occlusion-FullStep-GRPO | 31,008 | 0 | 5 | 0 | 5 | 0 | 0 |
| DDI | SFT-Only | 656 | 8 | 478 | 0 | 0 | 0 | 478 |
| DDI | Outcome-GRPO | 656 | 1 | 422 | 0 | 0 | 0 | 422 |
| DDI | Occlusion-VPMI-GRPO | 656 | 16 | 262 | 0 | 36 | 0 | 226 |
| DDI | Occlusion-FullStep-GRPO | 656 | 5 | 376 | 0 | 9 | 0 | 367 |
| Fitzpatrick17k | SFT-Only | 3,000 | 9 | 1,313 | 0 | 0 | 0 | 1,313 |
| Fitzpatrick17k | Outcome-GRPO | 3,000 | 13 | 1,135 | 0 | 0 | 0 | 1,135 |
| Fitzpatrick17k | Occlusion-VPMI-GRPO | 3,000 | 71 | 496 | 2 | 99 | 0 | 397 |
| Fitzpatrick17k | Occlusion-FullStep-GRPO | 3,000 | 11 | 982 | 0 | 50 | 0 | 932 |
| MedThinkVQA | SFT-Only | 720 | 0 | 720 | 0 | 0 | 0 | 720 |
| MedThinkVQA | Outcome-GRPO | 720 | 1 | 718 | 0 | 0 | 0 | 717 |
| MedThinkVQA | Occlusion-VPMI-GRPO | 720 | 8 | 703 | 0 | 13 | 0 | 690 |
| MedThinkVQA | Occlusion-FullStep-GRPO | 720 | 0 | 720 | 0 | 1 | 0 | 719 |
| IU-Xray | SFT-Only | 607 | 0 | 0 | 0 | 0 | 0 | 0 |
| IU-Xray | Outcome-GRPO | 607 | 0 | 0 | 0 | 0 | 0 | 0 |
| IU-Xray | Occlusion-VPMI-GRPO | 607 | 0 | 0 | 0 | 0 | 0 | 0 |
| IU-Xray | Occlusion-FullStep-GRPO | 607 | 0 | 0 | 0 | 0 | 0 | 0 |
| VGMED_Box | SFT-Only | 12,574 | 2,120 | 12,574 | 0 | 0 | 0 | 12,574 |
| VGMED_Box | Outcome-GRPO | 12,574 | 2,158 | 12,574 | 0 | 0 | 0 | 12,574 |
| VGMED_Box | Occlusion-VPMI-GRPO | 12,574 | 1,946 | 12,574 | 0 | 222 | 0 | 12,351 |
| VGMED_Box | Occlusion-FullStep-GRPO | 12,574 | 1,654 | 12,574 | 0 | 102 | 0 | 12,472 |
| VGMED_Box_coords | SFT-Only | 12,574 | 110 | 8,185 | 0 | 0 | 0 | 8,185 |
| VGMED_Box_coords | Outcome-GRPO | 12,574 | 65 | 5,528 | 0 | 0 | 0 | 5,528 |
| VGMED_Box_coords | Occlusion-VPMI-GRPO | 12,574 | 78 | 2,339 | 0 | 213 | 0 | 2,126 |
| VGMED_Box_coords | Occlusion-FullStep-GRPO | 12,574 | 56 | 4,329 | 0 | 78 | 0 | 4,251 |

### Training behavior on the matched prompt stream

Each window contains 6,400 prompt groups and 51,200 sampled responses per arm. Order, group IDs and counts match at every step. Accuracy counts exact answers during training. Format follows the parser. Length stops count samples that reached 512 tokens. KL is the logged objective statistic, averaged across updates. Validation and test metrics appear separately.

| Updates | Arm | Accuracy % | Format % | Tokens / response | Length stops | Mean KL | Time / update (s) |
|---|---|---:|---:|---:|---:|---:|---:|
| 1–200 | Outcome-GRPO | 29.516 | 99.998 | 61.18 | 0 | 0.00354 | 7.87 |
| 1–200 | Occlusion-VPMI-GRPO | 29.443 | 99.998 | 60.82 | 0 | 0.00367 | 9.07 |
| 1–200 | Occlusion-FullStep-GRPO | 29.711 | 99.996 | 60.34 | 0 | 0.01299 | 8.95 |
| 201–400 | Outcome-GRPO | 33.457 | 99.994 | 59.20 | 2 | 0.01058 | 7.68 |
| 201–400 | Occlusion-VPMI-GRPO | 33.525 | 99.992 | 58.99 | 3 | 0.01123 | 8.79 |
| 201–400 | Occlusion-FullStep-GRPO | 32.236 | 99.996 | 61.26 | 0 | 0.06440 | 8.56 |
| 401–600 | Outcome-GRPO | 35.018 | 99.998 | 59.84 | 0 | 0.01385 | 7.46 |
| 401–600 | Occlusion-VPMI-GRPO | 34.955 | 99.998 | 59.22 | 0 | 0.01422 | 8.62 |
| 401–600 | Occlusion-FullStep-GRPO | 32.623 | 99.984 | 61.72 | 1 | 0.18054 | 8.75 |
| 601–800 | Outcome-GRPO | 37.016 | 100.000 | 60.11 | 0 | 0.01485 | 7.42 |
| 601–800 | Occlusion-VPMI-GRPO | 37.096 | 100.000 | 59.73 | 0 | 0.01526 | 8.54 |
| 601–800 | Occlusion-FullStep-GRPO | 33.004 | 99.695 | 65.79 | 68 | 0.41237 | 11.23 |
| 801–1,000 | Outcome-GRPO | 36.072 | 99.998 | 60.91 | 0 | 0.01613 | 7.43 |
| 801–1,000 | Occlusion-VPMI-GRPO | 36.176 | 100.000 | 60.84 | 0 | 0.01607 | 8.60 |
| 801–1,000 | Occlusion-FullStep-GRPO | 30.703 | 99.693 | 70.33 | 46 | 0.61368 | 11.55 |
| 1,001–1,200 | Outcome-GRPO | 38.160 | 99.998 | 61.75 | 1 | 0.01590 | 7.54 |
| 1,001–1,200 | Occlusion-VPMI-GRPO | 38.178 | 99.996 | 61.62 | 1 | 0.01712 | 8.71 |
| 1,001–1,200 | Occlusion-FullStep-GRPO | 32.561 | 99.615 | 76.55 | 54 | 0.74999 | 12.39 |
| 1,201–1,400 | Outcome-GRPO | 38.738 | 100.000 | 60.33 | 0 | 0.01849 | 7.40 |
| 1,201–1,400 | Occlusion-VPMI-GRPO | 37.988 | 99.777 | 62.03 | 39 | 0.15489 | 9.92 |
| 1,201–1,400 | Occlusion-FullStep-GRPO | 32.318 | 99.650 | 82.37 | 57 | 0.84567 | 12.70 |
| 1,401–1,600 | Outcome-GRPO | 41.586 | 99.996 | 61.16 | 0 | 0.01878 | 7.39 |
| 1,401–1,600 | Occlusion-VPMI-GRPO | 37.262 | 99.162 | 74.68 | 283 | 0.52080 | 15.53 |
| 1,401–1,600 | Occlusion-FullStep-GRPO | 33.375 | 99.625 | 88.76 | 68 | 0.90946 | 13.20 |
| 1,601–1,800 | Outcome-GRPO | 43.783 | 99.996 | 60.81 | 0 | 0.02186 | 7.32 |
| 1,601–1,800 | Occlusion-VPMI-GRPO | 38.254 | 99.189 | 84.89 | 318 | 0.57943 | 16.64 |
| 1,601–1,800 | Occlusion-FullStep-GRPO | 34.379 | 99.602 | 92.85 | 74 | 0.92230 | 13.43 |
| 1,801–2,000 | Outcome-GRPO | 44.383 | 100.000 | 60.52 | 0 | 0.02145 | 7.30 |
| 1,801–2,000 | Occlusion-VPMI-GRPO | 38.629 | 99.074 | 92.23 | 424 | 0.60559 | 17.21 |
| 1,801–2,000 | Occlusion-FullStep-GRPO | 35.049 | 99.650 | 99.83 | 78 | 0.94688 | 13.85 |

### MedThinkVQA majority voting · Outcome-GRPO

Each budget takes a prefix of a single set of 16 draws per question at temperature 0.8. A wrong or empty vote receives no credit. The structured prompt is the planned primary condition. The raw prompt was added before GRPO training after the supervised model failed to express answers as option letters. Paired gains, losses, abstentions and uncertainty estimates appear in the detailed voting tables below.

| Prompt | N = 1 | N = 2 | N = 4 | N = 8 | N = 16 |
|---|---:|---:|---:|---:|---:|
| structured | 0.14 | 0.14 | 0.28 | 0.56 | 1.11 |
| raw | 39.03 | 39.31 | 39.86 | 39.72 | 40.42 |

Training curves, exact checkpoint paths, paired subgroup comparisons, diagnostic counts and incident tracebacks follow in the execution record.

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

### Training-time validation decisions · q9_fullstep_open_v1

Recomputed each logged aggregate from the original rank files for all 22 checkpoints, including timed saves and the starting adapter. All 7,106 recorded calls passed the checks on rank membership, input order and original measurements. Individual decisions stay local.

For the common 200-step panels, 3 out of 3,553 decisions differed on fresh inference. The table below computes both denominators from the same training-time decisions. The separate replay panel uses freshly generated choices for every arm.

| Step | Original F1 % | Original specificity % | Retained F1 % | Retained specificity % | Retained invalid | Different on replay |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 87.16 | 89.14 | 87.23 | 89.16 | 0 | 0 |
| 200 | 88.75 | 82.86 | 88.52 | 82.53 | 0 | 1 |
| 400 | 88.62 | 81.14 | 88.39 | 80.72 | 0 | 0 |
| 600 | 88.34 | 80.57 | 88.10 | 80.12 | 0 | 0 |
| 800 | 88.34 | 80.57 | 88.10 | 80.12 | 0 | 0 |
| 1,000 | 88.34 | 80.57 | 88.10 | 80.12 | 0 | 1 |
| 1,200 | 88.07 | 80.00 | 87.82 | 79.52 | 0 | 0 |
| 1,400 | 88.62 | 81.14 | 88.39 | 80.72 | 0 | 0 |
| 1,600 | 88.89 | 81.71 | 88.67 | 81.33 | 1 | 0 |
| 1,800 | 88.47 | 82.29 | 88.24 | 81.93 | 0 | 1 |
| 2,000 | 88.12 | 82.29 | 87.87 | 81.93 | 0 | 0 |

### Replayed validation after removing possible image matches

Replayed 33 checkpoints including the starting SFT adapter for each arm. All 10,659 decisions used the full, ordered inference batches and the original stopping rule. Scoring then removed 7 positive and 9 negative questions identified in the image review. The retained validation set has 141 positive and 166 negative questions. Across 18 of 33 checkpoints, every full-cohort aggregate matched the training log exactly. The starting decision digests matched across arms. The logs contain no per-case decisions for comparison.

**Outcome only replay discrepancies.** Steps 200, 400, 600, 800, 1400. Maximum absolute difference in positive F1 0.710 points and specificity 0.571 points. The original logs remain authoritative for the initial validation curve. Compare full and retained metrics within this replay to isolate the effect of removing cases.

**Occlusion · body replay discrepancies.** Steps 400, 600, 800, 1400, 1600, 1800, 2000. Maximum absolute difference in positive F1 0.649 points and specificity 0.571 points. The original logs remain authoritative for the initial validation curve. Compare full and retained metrics within this replay to isolate the effect of removing cases.

**Occlusion · full step replay discrepancies.** Steps 200, 1000, 1800. Maximum absolute difference in positive F1 0.349 points and specificity 0.571 points. The original logs remain authoritative for the initial validation curve. Compare full and retained metrics within this replay to isolate the effect of removing cases.

| Step | Policy | Replayed F1 % | Retained F1 % | Replayed specificity % | Retained specificity % | Invalid on retained cases |
|---:|---|---:|---:|---:|---:|---:|
| 0 | Outcome only | 87.16 | 87.23 | 89.14 | 89.16 | 0 |
| 0 | Occlusion · body | 87.16 | 87.23 | 89.14 | 89.16 | 0 |
| 0 | Occlusion · full step | 87.16 | 87.23 | 89.14 | 89.16 | 0 |
| 200 | Outcome only | 87.87 | 87.59 | 86.86 | 86.75 | 0 |
| 200 | Occlusion · body | 87.87 | 87.59 | 86.86 | 86.75 | 0 |
| 200 | Occlusion · full step | 89.03 | 88.82 | 83.43 | 83.13 | 0 |
| 400 | Outcome only | 88.54 | 88.29 | 84.57 | 84.34 | 0 |
| 400 | Occlusion · body | 88.25 | 88.00 | 84.00 | 83.73 | 0 |
| 400 | Occlusion · full step | 88.62 | 88.39 | 81.14 | 80.72 | 0 |
| 600 | Outcome only | 89.17 | 88.96 | 85.14 | 84.94 | 0 |
| 600 | Occlusion · body | 89.24 | 89.04 | 84.57 | 84.34 | 0 |
| 600 | Occlusion · full step | 88.34 | 88.10 | 80.57 | 80.12 | 0 |
| 800 | Outcome only | 89.03 | 88.81 | 86.29 | 86.14 | 0 |
| 800 | Occlusion · body | 88.82 | 88.59 | 85.14 | 84.94 | 0 |
| 800 | Occlusion · full step | 88.34 | 88.10 | 80.57 | 80.12 | 0 |
| 1,000 | Outcome only | 89.24 | 89.04 | 84.57 | 84.34 | 0 |
| 1,000 | Occlusion · body | 89.59 | 89.40 | 84.57 | 84.34 | 0 |
| 1,000 | Occlusion · full step | 88.07 | 87.82 | 80.00 | 79.52 | 0 |
| 1,200 | Outcome only | 88.67 | 88.44 | 86.29 | 86.14 | 0 |
| 1,200 | Occlusion · body | 88.75 | 88.51 | 85.71 | 85.54 | 0 |
| 1,200 | Occlusion · full step | 88.07 | 87.82 | 80.00 | 79.52 | 0 |
| 1,400 | Outcome only | 88.03 | 87.76 | 85.71 | 85.54 | 0 |
| 1,400 | Occlusion · body | 87.66 | 87.37 | 85.71 | 85.54 | 0 |
| 1,400 | Occlusion · full step | 88.62 | 88.39 | 81.14 | 80.72 | 0 |
| 1,600 | Outcome only | 88.75 | 88.51 | 85.71 | 85.54 | 0 |
| 1,600 | Occlusion · body | 87.38 | 87.07 | 85.14 | 84.94 | 1 |
| 1,600 | Occlusion · full step | 88.89 | 88.67 | 81.71 | 81.33 | 1 |
| 1,800 | Outcome only | 87.66 | 87.37 | 85.71 | 85.54 | 0 |
| 1,800 | Occlusion · body | 86.18 | 85.81 | 85.71 | 85.54 | 5 |
| 1,800 | Occlusion · full step | 88.12 | 87.87 | 82.29 | 81.93 | 0 |
| 2,000 | Outcome only | 87.95 | 87.67 | 86.29 | 86.14 | 0 |
| 2,000 | Occlusion · body | 85.34 | 84.93 | 84.00 | 83.73 | 10 |
| 2,000 | Occlusion · full step | 88.12 | 87.87 | 82.29 | 81.93 | 0 |

The validation curves are descriptive. All held-out results use the fixed final update. The local figure manifest is `/225045038/CausalDDx/outputs/figures/validation_controls_retained.json`. [Reproduction steps](https://github.com/yuhos16/CausalDDx/blob/main/docs/BASELINE_EXECUTION.md#replay-of-skincon-validation-after-image-review).

## Fixed checkpoints and audit files

[Primary execution log](TASK-002_execution.md) and [additional arm log](TASK-002_supplement.md). The [image review](TASK-002_overlap.md) gives original and retained endpoints and paired intervals. The [baseline runbook](https://github.com/yuhos16/CausalDDx/blob/main/docs/BASELINE_EXECUTION.md) describes training, recovery, scoring and plotting. All adapters, optimizer states, caches and raw decisions remain local.

| Run | Steps | Local checkpoint | Adapter SHA-256 |
|---|---:|---|---|
| q9_sft_open_v1 | 2,235 | `/225045038/CausalDDx/checkpoints/q9_sft_open_v1/step_0002235` | `fca01d731da4ebb53ef0a345e76d96404486d28e6c9c9407b5ca106ebe675aa9` |
| q9_outcome_open_v1 | 2,000 | `/225045038/CausalDDx/checkpoints/q9_outcome_open_v1/step_0002000` | `e0514832da438403bad76a4afb43ee092099af3084c624fcbbad6deb255d1aba` |
| q9_occlusion_open_v1 | 2,000 | `/225045038/CausalDDx/checkpoints/q9_occlusion_open_v1/step_0002000` | `916583d648531a0ef94883e92768e89b055ce0759eabf7dd2df2d7d61236bd15` |
| q9_fullstep_open_v1 | 2,000 | `/225045038/CausalDDx/checkpoints/q9_fullstep_open_v1/step_0002000` | `6310382bd10f9c4d6f57ca41343465ad06175e0f45fe6e569c7bd741b0d5f897` |

<!-- live_GPU_start -->
## Updated GPU utilization through the latest training snapshot

Sampling started at 2026-12-14T20:56:22 UTC. This snapshot ends at 2026-12-15T22:01:41 UTC. Every 10 seconds the executor sampled hardware GPU utilization and memory use with nvidia-smi. The audit weights the prior sample by the elapsed interval. It excludes gaps longer than 30 seconds. The rolling minimum uses only complete 60-minute windows. Memory use is reported separately. These hardware counters do not measure model accuracy or effective FLOPS.

| GPU | Session mean % | Lowest 60 min mean % | Last 60 min mean % | Longest continuous below 70% (min) | Mean VRAM % | Gaps |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 80.76 | 65.56 | 82.56 | 7.17 | 86.46 | 0 |
| 1 | 82.00 | 70.31 | 82.58 | 7.33 | 86.75 | 0 |
| 2 | 81.47 | 68.68 | 82.58 | 7.33 | 86.59 | 0 |
| 3 | 81.34 | 68.59 | 83.14 | 7.17 | 86.68 | 0 |
| 4 | 84.01 | 67.60 | 84.00 | 7.33 | 78.39 | 0 |
| 5 | 84.69 | 67.31 | 84.90 | 7.17 | 75.34 | 0 |
| 6 | 84.72 | 68.50 | 84.17 | 7.17 | 77.61 | 0 |
| 7 | 84.90 | 68.89 | 84.19 | 7.33 | 73.70 | 0 |

### Supplemental one-second utilization record

This independent series runs from 2026-12-14T23:46:58 to 2026-12-15T22:01:54 UTC. It starts during Outcome GRPO and excludes the earlier discovery, setup and restart periods. The full ten-second series above retains those periods. Both audits weight utilization by elapsed time and exclude gaps over 30 seconds.

| GPU | Samples | Mean % | Lowest 60 min mean % | Last 60 min mean % | Longest below 70% (s) | Gaps |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 79,887 | 81.66 | 66.56 | 81.39 | 173.06 | 0 |
| 1 | 79,887 | 82.83 | 68.22 | 81.64 | 209.09 | 0 |
| 2 | 79,887 | 82.83 | 67.46 | 82.61 | 208.09 | 0 |
| 3 | 79,887 | 82.12 | 68.80 | 82.29 | 208.09 | 0 |
| 4 | 79,887 | 85.45 | 67.81 | 83.38 | 169.45 | 0 |
| 5 | 79,887 | 85.90 | 67.58 | 84.05 | 149.00 | 0 |
| 6 | 79,887 | 85.91 | 68.71 | 82.80 | 239.12 | 0 |
| 7 | 79,887 | 86.40 | 68.63 | 83.89 | 148.00 | 0 |

Research workloads only through this snapshot. This includes discovery, model initialization, compilation, evaluation, training, validation, checkpoint I/O and process restarts.
<!-- live_GPU_end -->

## Paired test differences

The original and test-exclusion differences are available locally in `outputs/figures/skincon_effects.pdf` and as SVG and PNG. The [plotting script](https://github.com/yuhos16/CausalDDx/blob/722b460/scripts/plot_skin_effects.py) checks the two margins of each answer transition table and reconciles the seen and unseen findings with the pooled counts. Each marker subtracts the matched outcome-only policy. Both reward ranges show lower positive F1 and lower negative specificity on the original and retained cohorts. See the separate [training-side analysis](TASK-002_filtered.md) for the refit.

### Lock the combined Derm7pt controls before fitting · 2026-12-16T05:07:59Z

Verified the 47,688 training examples and the 64,000-group prompt sequence for each planned arm. Additional live validation will cover 182 retained Derm7pt cases. The original fits remain unchanged. [Details and denominators](TASK-002_combined.md).

### Record outcome reference placement and early checkpoint protocol · 2026-12-16T05:24:43Z

The combined run will move one whole reference microbatch per eight to paired policy ranks. The comparison requires an exact independent replay of the first split under a changed adapter. [Details and denominators](TASK-002_combined.md).
