# Matched evaluations after cross-split image review

## Cross-split image review · 2026-12-15T08:19:29Z

**The unfiltered cohorts have evidence of image overlap.** The extended local feature search supersedes the first fixed-crop screen. There are 335 distinct pairs with geometric support, involving 274 training and 310 held-out paths. We also retained one unresolved grid candidate. Shared illustrations or templates may account for some matches. No patient identifier was recovered.

A locked sensitivity cohort keeps 654 of 656 DDI images, 2,754 of 3,000 Fitzpatrick17k images, 602 of 646 SkinCon images and 12,571 of 12,574 VGMED queries. It keeps all 720 MedThinkVQA and 607 IU-Xray questions. The exclusion list was frozen without reading affected prediction values. The same mask applies to every matching arm. Original scores remain in the leaderboard to document the full experiments. Read the restricted and original estimates together. Patient-level independence cannot be verified.

The locked 47,651-example training cohort is unchanged. Of 515 validation cases, 498 have no flagged image. For each arm the reported reference uses the final scheduled update, with no held-out checkpoint selection. Training trajectories on the original validation subset remain provisional. See the [integrity inventory](../INVENTORY/DATASETS.md) for coverage and limitations.

The selection digest is `b4f0d1ca77e7be97cee798fd23b613f3d4b9dd83873f61e29a99a0c5b49fdcca`. This file collects the independently recomputed results.

**Further image review.** The training-side search identified one additional Fitzpatrick17k test image. The first evaluation-side selection remains locked at 2,754 images. A [follow-up](TASK-002_overlap.md#additional-fitzpatrick17k-exclusion) separately checks 2,753. The [training-side sensitivity analysis](TASK-002_filtered.md) preserves all original held-out inputs while removing 279 training cases.

## Texture agreement on flagged images

We checked how much of each flagged image agrees with the training view. Of the 335 pairs with geometric support, 309 had matching texture in at least one tenth of the tiles and 204 in at least half. The additional unresolved pair lacks a reliable transform and remains excluded. Shifting the normalized textures by half a tile along both axes left 48 pairs with at least one matching tile and none above the 10% threshold. This is a descriptive check on retrieved pairs. It does not estimate the false positive rate of the search. The selection was frozen before this check and has not changed.

Each held image uses its best-supported training match for the path counts. All 256 tiles per held image count in the denominator, including flat and uncovered areas. An agreeing tile has at least 75% mapped support, local contrast of two gray levels or more in both band-pass images and correlation at least 0.60. Matching structures can include shared graphics. The screen does not establish whether the people pictured are the same.

| Source | Reviewed | Geometric support | ≥10% tiles | ≥25% tiles | ≥50% tiles |
|---|---:|---:|---:|---:|---:|
| All pairs | 336 | 335 | 309 | 258 | 204 |
| Shifted pairs | 336 | 335 | 0 | 0 | 0 |
| All held paths | 311 | 310 | 287 | 245 | 195 |
| val | 17 | 17 | 16 | 13 | 10 |
| DDI | 2 | 2 | 1 | 0 | 0 |
| Fitzpatrick17k | 246 | 246 | 227 | 198 | 157 |
| SkinCon | 44 | 44 | 42 | 34 | 28 |
| VGMED_Box | 2 | 1 | 1 | 0 | 0 |

Reproduced the feature counts and fits on the original hashed files. Two runs of [the pixel audit](https://github.com/yuhos16/CausalDDx/blob/c48886f/scripts/audit_match_support.py) with 8 and 3 CPU workers reproduced all pair scores and gave the same aggregate SHA-256 `f4e337b386611da1e8968572df963dd233a4965e9f2946ff67843ce2347549b1`. Individual paths and images remain local.

## Rescored endpoints

As of 2026-12-15T21:59:03Z, 9 model and method combinations cover 112 affected rows. The input lock was created at 2026-12-15T08:19:29Z. Every original value and prediction digest was rechecked against the leaderboard. The same records were then rescored without the flagged examples. The retained set has 600 SkinCon content groups and 28,896 binary answers. The supplementary 2,048-token and explicit box-format conditions use the same exclusions. IU-Xray and MedThinkVQA are unchanged.

The following paired changes use the second method minus the first, in percentage points. Each 95% interval uses 10,000 paired bootstrap draws of the 600 retained image-content groups. The intervals describe image resampling. Unknown patient dependence and variation across training seeds remain unmeasured.

| Comparison | Prompt | Change in positive F1 | Change in negative specificity |
|---|---|---:|---:|
| SFT-Only → Outcome-GRPO | structured | -4.991 [-5.829, -4.124] | -2.288 [-2.488, -2.092] |
| SFT-Only → Outcome-GRPO | raw | -4.568 [-5.342, -3.779] | -2.137 [-2.323, -1.948] |
| SFT-Only → Occlusion-VPMI-GRPO | structured | -9.970 [-11.034, -8.876] | -3.431 [-3.683, -3.181] |
| SFT-Only → Occlusion-VPMI-GRPO | raw | -5.071 [-5.830, -4.284] | -2.233 [-2.432, -2.033] |
| Outcome-GRPO → Occlusion-VPMI-GRPO | structured | -4.979 [-5.715, -4.268] | -1.142 [-1.320, -0.969] |
| Outcome-GRPO → Occlusion-VPMI-GRPO | raw | -0.503 [-0.862, -0.149] | -0.096 [-0.199, +0.007] |
| SFT-Only → Occlusion-FullStep-GRPO | structured | -13.254 [-14.341, -12.143] | -6.233 [-6.578, -5.890] |
| SFT-Only → Occlusion-FullStep-GRPO | raw | -12.728 [-13.780, -11.688] | -6.118 [-6.460, -5.780] |
| Outcome-GRPO → Occlusion-FullStep-GRPO | structured | -8.263 [-8.988, -7.552] | -3.944 [-4.215, -3.680] |
| Outcome-GRPO → Occlusion-FullStep-GRPO | raw | -8.160 [-8.890, -7.438] | -3.981 [-4.254, -3.715] |
| Occlusion-VPMI-GRPO → Occlusion-FullStep-GRPO | structured | -3.284 [-4.172, -2.377] | -2.802 [-3.103, -2.500] |
| Occlusion-VPMI-GRPO → Occlusion-FullStep-GRPO | raw | -7.657 [-8.385, -6.919] | -3.885 [-4.145, -3.627] |

### Scores before and after exclusions

Each cell gives **original → retained** in percent. The numbers in the heading are the two denominators, including subgroup-specific exclusions. The DDI V–VI split may have the same denominator on both sides. All controls retain the original final checkpoint. The task-specific eligibility rules and unparsed-response penalties are unchanged.

#### DDI V–VI · 207 → 207

| Model | Method | Prompt | Accuracy | Balanced accuracy | Macro-F1 | Mal. sensitivity |
|---|---|---|---:|---:|---:|---:|
| Qwen3.5-4B | Zero-shot | raw | 61.353 → 61.353 | 53.027 → 53.027 | 52.094 → 52.094 | 37.500 → 37.500 |
| Qwen3.5-4B | Zero-shot | structured | 46.860 → 46.860 | 52.319 → 52.319 | 45.106 → 45.106 | 62.500 → 62.500 |
| Qwen3.5-9B | Zero-shot | raw | 71.498 → 71.498 | 58.176 → 58.176 | 58.449 → 58.449 | 33.333 → 33.333 |
| Qwen3.5-9B | Zero-shot | structured | 52.657 → 52.657 | 48.821 → 48.821 | 52.133 → 52.133 | 41.667 → 41.667 |
| MedGemma-4B | Zero-shot | raw | 69.565 → 69.565 | 58.373 → 58.373 | 58.367 → 58.367 | 37.500 → 37.500 |
| MedGemma-4B | Zero-shot | structured | 65.217 → 65.217 | 56.270 → 56.270 | 55.915 → 55.915 | 39.583 → 39.583 |
| DermLIP | Zero-shot | cosine | 38.647 → 38.647 | 57.881 → 57.881 | 38.504 → 38.504 | 93.750 → 93.750 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | Zero-shot | raw | 59.903 → 59.903 | 52.083 → 52.083 | 51.058 → 51.058 | 37.500 → 37.500 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | Zero-shot | structured | 29.469 → 29.469 | 50.452 → 50.452 | 28.425 → 28.425 | 89.583 → 89.583 |
| Qwen3.5-9B | SFT-Only | raw | 26.570 → 26.570 | 49.292 → 49.292 | 25.125 → 25.125 | 91.667 → 91.667 |
| Qwen3.5-9B | SFT-Only | structured | 19.324 → 19.324 | 16.215 → 16.215 | 24.891 → 24.891 | 10.417 → 10.417 |
| Qwen3.5-9B | Outcome-GRPO | raw | 36.232 → 36.232 | 51.946 → 51.946 | 36.218 → 36.218 | 81.250 → 81.250 |
| Qwen3.5-9B | Outcome-GRPO | structured | 24.638 → 24.638 | 20.401 → 20.401 | 28.824 → 28.824 | 12.500 → 12.500 |
| Qwen3.5-9B | Occlusion-VPMI-GRPO | raw | 31.884 → 31.884 | 49.843 → 49.843 | 32.680 → 32.680 | 83.333 → 83.333 |
| Qwen3.5-9B | Occlusion-VPMI-GRPO | structured | 35.749 → 35.749 | 29.815 → 29.815 | 36.449 → 36.449 | 18.750 → 18.750 |
| Qwen3.5-9B | Occlusion-FullStep-GRPO | raw | 35.749 → 35.749 | 51.631 → 51.631 | 35.991 → 35.991 | 81.250 → 81.250 |
| Qwen3.5-9B | Occlusion-FullStep-GRPO | structured | 31.401 → 31.401 | 24.076 → 24.076 | 32.458 → 32.458 | 10.417 → 10.417 |

#### DDI · 656 → 654

| Model | Method | Prompt | Accuracy | Balanced accuracy | Macro-F1 | Mal. sensitivity |
|---|---|---|---:|---:|---:|---:|
| Qwen3.5-4B | Zero-shot | raw | 67.835 → 68.043 | 64.807 → 64.954 | 62.622 → 62.826 | 58.480 → 58.480 |
| Qwen3.5-4B | Zero-shot | structured | 52.287 → 52.446 | 57.699 → 57.795 | 50.982 → 51.139 | 69.006 → 69.006 |
| Qwen3.5-9B | Zero-shot | raw | 75.305 → 75.535 | 64.558 → 64.738 | 65.478 → 65.716 | 42.105 → 42.105 |
| Qwen3.5-9B | Zero-shot | structured | 54.573 → 54.740 | 53.755 → 53.870 | 55.734 → 55.931 | 52.047 → 52.047 |
| MedGemma-4B | Zero-shot | raw | 70.884 → 70.948 | 60.432 → 60.499 | 60.882 → 60.967 | 38.596 → 38.596 |
| MedGemma-4B | Zero-shot | structured | 67.683 → 67.890 | 63.189 → 63.340 | 62.266 → 62.473 | 53.801 → 53.801 |
| DermLIP | Zero-shot | cosine | 37.500 → 37.615 | 55.460 → 55.497 | 36.738 → 36.849 | 92.982 → 92.982 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | Zero-shot | raw | 64.177 → 64.373 | 61.007 → 61.147 | 58.903 → 59.091 | 54.386 → 54.386 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | Zero-shot | structured | 35.823 → 35.933 | 54.326 → 54.359 | 34.779 → 34.884 | 92.982 → 92.982 |
| Qwen3.5-9B | SFT-Only | raw | 34.299 → 34.404 | 54.053 → 54.079 | 32.934 → 33.032 | 95.322 → 95.322 |
| Qwen3.5-9B | SFT-Only | structured | 20.427 → 20.489 | 15.329 → 15.383 | 23.776 → 23.837 | 4.678 → 4.678 |
| Qwen3.5-9B | Outcome-GRPO | raw | 44.512 → 44.648 | 59.067 → 59.126 | 44.521 → 44.657 | 89.474 → 89.474 |
| Qwen3.5-9B | Outcome-GRPO | structured | 24.238 → 24.312 | 18.853 → 18.915 | 27.663 → 27.756 | 7.602 → 7.602 |
| Qwen3.5-9B | Occlusion-VPMI-GRPO | raw | 41.463 → 41.590 | 57.383 → 57.433 | 41.790 → 41.920 | 90.643 → 90.643 |
| Qwen3.5-9B | Occlusion-VPMI-GRPO | structured | 37.043 → 37.156 | 32.624 → 32.710 | 40.400 → 40.562 | 23.392 → 23.392 |
| Qwen3.5-9B | Occlusion-FullStep-GRPO | raw | 44.665 → 44.801 | 59.359 → 59.418 | 44.808 → 44.946 | 90.058 → 90.058 |
| Qwen3.5-9B | Occlusion-FullStep-GRPO | structured | 29.573 → 29.664 | 23.597 → 23.671 | 33.051 → 33.158 | 11.111 → 11.111 |

#### DDI V–VI 2,048 tokens · 207 → 207

| Model | Method | Prompt | Accuracy | Balanced accuracy | Macro-F1 | Mal. sensitivity |
|---|---|---|---:|---:|---:|---:|
| Qwen3.5-4B | Zero-shot | raw | 60.870 → 60.870 | 51.985 → 51.985 | 51.237 → 51.237 | 35.417 → 35.417 |
| Qwen3.5-4B | Zero-shot | structured | 44.444 → 44.444 | 51.474 → 51.474 | 43.253 → 43.253 | 64.583 → 64.583 |
| Qwen3.5-9B | Zero-shot | raw | 72.947 → 72.947 | 59.847 → 59.847 | 60.247 → 60.247 | 35.417 → 35.417 |
| Qwen3.5-9B | Zero-shot | structured | 55.556 → 55.556 | 51.435 → 51.435 | 53.751 → 53.751 | 43.750 → 43.750 |
| MedGemma-4B | Zero-shot | raw | 69.565 → 69.565 | 58.373 → 58.373 | 58.367 → 58.367 | 37.500 → 37.500 |
| MedGemma-4B | Zero-shot | structured | 64.734 → 64.734 | 55.955 → 55.955 | 55.711 → 55.711 | 39.583 → 39.583 |

#### DDI  2,048 tokens · 656 → 654

| Model | Method | Prompt | Accuracy | Balanced accuracy | Macro-F1 | Mal. sensitivity |
|---|---|---|---:|---:|---:|---:|
| Qwen3.5-4B | Zero-shot | raw | 67.683 → 67.890 | 65.082 → 65.228 | 62.689 → 62.893 | 59.649 → 59.649 |
| Qwen3.5-4B | Zero-shot | structured | 52.134 → 52.294 | 57.974 → 58.069 | 50.948 → 51.104 | 70.175 → 70.175 |
| Qwen3.5-9B | Zero-shot | raw | 75.762 → 75.994 | 65.246 → 65.426 | 66.194 → 66.436 | 43.275 → 43.275 |
| Qwen3.5-9B | Zero-shot | structured | 57.317 → 57.492 | 56.936 → 57.056 | 57.767 → 57.968 | 56.140 → 56.140 |
| MedGemma-4B | Zero-shot | raw | 70.732 → 70.948 | 60.518 → 60.688 | 60.920 → 61.130 | 39.181 → 39.181 |
| MedGemma-4B | Zero-shot | structured | 68.293 → 68.502 | 63.223 → 63.376 | 62.555 → 62.765 | 52.632 → 52.632 |

#### Fitzpatrick17k · 3,000 → 2,754

| Model | Method | Prompt | Accuracy | Balanced accuracy | Macro-F1 | Mal. sensitivity |
|---|---|---|---:|---:|---:|---:|
| Qwen3.5-4B | Zero-shot | raw | 73.500 → 73.820 | 73.500 → 73.834 | 73.290 → 73.588 | 64.400 → 64.104 |
| Qwen3.5-4B | Zero-shot | structured | 71.467 → 71.859 | 71.467 → 71.872 | 71.361 → 71.743 | 62.867 → 62.944 |
| Qwen3.5-9B | Zero-shot | raw | 72.833 → 73.384 | 72.833 → 73.409 | 72.015 → 72.568 | 55.733 → 56.055 |
| Qwen3.5-9B | Zero-shot | structured | 68.300 → 68.809 | 68.300 → 68.829 | 70.401 → 71.018 | 54.867 → 55.402 |
| MedGemma-4B | Zero-shot | raw | 70.033 → 70.625 | 70.033 → 70.635 | 70.024 → 70.611 | 63.267 → 63.307 |
| MedGemma-4B | Zero-shot | structured | 71.367 → 71.714 | 71.367 → 71.714 | 71.761 → 72.120 | 71.400 → 71.356 |
| DermLIP | Zero-shot | cosine | 69.400 → 69.572 | 69.400 → 69.538 | 67.701 → 67.869 | 92.333 → 92.458 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | Zero-shot | raw | 73.867 → 74.401 | 73.867 → 74.401 | 73.866 → 74.401 | 74.400 → 74.402 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | Zero-shot | structured | 65.167 → 65.105 | 65.167 → 65.064 | 62.034 → 61.995 | 93.933 → 93.619 |
| Qwen3.5-9B | SFT-Only | raw | 70.267 → 70.443 | 70.267 → 70.408 | 68.458 → 68.676 | 94.800 → 94.634 |
| Qwen3.5-9B | SFT-Only | structured | 37.933 → 37.582 | 37.933 → 37.629 | 39.335 → 38.995 | 5.200 → 4.931 |
| Qwen3.5-9B | Outcome-GRPO | raw | 75.000 → 74.982 | 75.000 → 74.971 | 75.012 → 75.004 | 82.667 → 82.306 |
| Qwen3.5-9B | Outcome-GRPO | structured | 42.967 → 42.956 | 42.967 → 43.007 | 43.333 → 43.465 | 7.467 → 7.469 |
| Qwen3.5-9B | Occlusion-VPMI-GRPO | raw | 72.567 → 72.912 | 72.567 → 72.894 | 72.948 → 73.266 | 85.400 → 85.207 |
| Qwen3.5-9B | Occlusion-VPMI-GRPO | structured | 57.100 → 57.335 | 57.100 → 57.376 | 58.157 → 58.432 | 28.800 → 29.079 |
| Qwen3.5-9B | Occlusion-FullStep-GRPO | raw | 75.500 → 75.527 | 75.500 → 75.518 | 75.538 → 75.556 | 81.800 → 81.508 |
| Qwen3.5-9B | Occlusion-FullStep-GRPO | structured | 46.667 → 46.550 | 46.667 → 46.599 | 48.241 → 47.971 | 13.600 → 13.270 |

#### SkinCon · 31,008 → 28,896

| Model | Method | Prompt | Accuracy | Macro-F1 | Positive F1 | Negative specificity |
|---|---|---|---:|---:|---:|---:|
| Qwen3.5-4B | Zero-shot | raw | 38.055 → 38.351 | 12.522 → 12.425 | 17.057 → 16.936 | 33.877 → 34.254 |
| Qwen3.5-4B | Zero-shot | structured | 54.086 → 54.326 | 14.467 → 14.415 | 21.364 → 21.262 | 51.159 → 51.444 |
| Qwen3.5-9B | Zero-shot | raw | 68.431 → 68.930 | 17.114 → 17.126 | 27.580 → 27.597 | 66.737 → 67.306 |
| Qwen3.5-9B | Zero-shot | structured | 61.623 → 62.074 | 13.991 → 13.930 | 23.186 → 23.100 | 59.692 → 60.223 |
| MedGemma-4B | Zero-shot | raw | 64.180 → 64.504 | 14.195 → 14.074 | 20.896 → 20.716 | 63.561 → 63.950 |
| MedGemma-4B | Zero-shot | structured | 58.924 → 59.223 | 13.303 → 13.199 | 18.950 → 18.788 | 57.865 → 58.223 |
| DermLIP | Zero-shot | cosine | 62.603 → 62.690 | 10.927 → 10.792 | 14.985 → 14.822 | 63.409 → 63.499 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | Zero-shot | raw | 54.592 → 54.994 | 15.670 → 15.693 | 20.425 → 20.327 | 52.138 → 52.612 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | Zero-shot | structured | 29.499 → 29.696 | 12.052 → 11.955 | 14.987 → 14.833 | 24.895 → 25.182 |
| Qwen3.5-9B | SFT-Only | raw | 93.573 → 93.712 | 34.942 → 35.270 | 62.460 → 62.713 | 94.328 → 94.455 |
| Qwen3.5-9B | SFT-Only | structured | 94.140 → 94.252 | 36.520 → 36.725 | 64.407 → 64.577 | 94.983 → 95.083 |
| Qwen3.5-9B | Outcome-GRPO | raw | 91.847 → 91.989 | 31.594 → 31.717 | 58.007 → 58.145 | 92.180 → 92.318 |
| Qwen3.5-9B | Outcome-GRPO | structured | 92.325 → 92.442 | 33.366 → 33.471 | 59.496 → 59.585 | 92.683 → 92.795 |
| Qwen3.5-9B | Occlusion-VPMI-GRPO | raw | 91.747 → 91.867 | 31.496 → 31.556 | 57.597 → 57.642 | 92.101 → 92.222 |
| Qwen3.5-9B | Occlusion-VPMI-GRPO | structured | 91.002 → 91.134 | 26.524 → 26.663 | 54.501 → 54.607 | 91.535 → 91.653 |
| Qwen3.5-9B | Occlusion-FullStep-GRPO | raw | 88.329 → 88.462 | 26.353 → 26.228 | 50.076 → 49.985 | 88.180 → 88.337 |
| Qwen3.5-9B | Occlusion-FullStep-GRPO | structured | 88.851 → 88.985 | 26.879 → 26.796 | 51.399 → 51.323 | 88.694 → 88.851 |

#### VGMED default · 12,574 → 12,571

| Model | Method | Prompt | Accuracy | Mean IoU | Pointing |
|---|---|---|---:|---:|---:|
| Qwen3.5-4B | Zero-shot | raw | 12.017 → 11.996 | 17.450 → 17.441 | 31.788 → 31.772 |
| Qwen3.5-4B | Zero-shot | structured | 0.135 → 0.135 | 0.185 → 0.185 | 0.350 → 0.350 |
| Qwen3.5-9B | Zero-shot | raw | 20.566 → 20.555 | 22.717 → 22.708 | 39.399 → 39.392 |
| Qwen3.5-9B | Zero-shot | structured | 0.000 → 0.000 | 0.002 → 0.002 | 0.008 → 0.008 |
| MedGemma-4B | Zero-shot | raw | 2.847 → 2.832 | 9.104 → 9.095 | 14.888 → 14.876 |
| MedGemma-4B | Zero-shot | structured | 0.000 → 0.000 | 0.000 → 0.000 | 0.000 → 0.000 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | Zero-shot | raw | 3.491 → 3.476 | 9.131 → 9.123 | 21.544 → 21.534 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | Zero-shot | structured | 1.662 → 1.663 | 9.010 → 9.005 | 18.260 → 18.248 |
| Qwen3.5-9B | SFT-Only | raw | 6.641 → 6.626 | 13.244 → 13.237 | 25.990 → 25.980 |
| Qwen3.5-9B | SFT-Only | structured | 0.000 → 0.000 | 0.000 → 0.000 | 0.000 → 0.000 |
| Qwen3.5-9B | Outcome-GRPO | raw | 6.816 → 6.801 | 13.543 → 13.537 | 26.388 → 26.378 |
| Qwen3.5-9B | Outcome-GRPO | structured | 0.000 → 0.000 | 0.000 → 0.000 | 0.000 → 0.000 |
| Qwen3.5-9B | Occlusion-VPMI-GRPO | raw | 7.086 → 7.072 | 13.900 → 13.892 | 26.666 → 26.657 |
| Qwen3.5-9B | Occlusion-VPMI-GRPO | structured | 0.000 → 0.000 | 0.000 → 0.000 | 0.000 → 0.000 |
| Qwen3.5-9B | Occlusion-FullStep-GRPO | raw | 7.245 → 7.231 | 13.769 → 13.761 | 27.064 → 27.054 |
| Qwen3.5-9B | Occlusion-FullStep-GRPO | structured | 0.000 → 0.000 | 0.000 → 0.000 | 0.000 → 0.000 |

#### VGMED coordinates · 12,574 → 12,571

| Model | Method | Prompt | Accuracy | Mean IoU | Pointing |
|---|---|---|---:|---:|---:|
| Qwen3.5-4B | Zero-shot | raw | 12.080 → 12.067 | 18.387 → 18.379 | 34.253 → 34.238 |
| Qwen3.5-4B | Zero-shot | structured | 8.366 → 8.368 | 14.755 → 14.749 | 29.776 → 29.759 |
| Qwen3.5-9B | Zero-shot | raw | 23.223 → 23.212 | 25.931 → 25.923 | 45.785 → 45.780 |
| Qwen3.5-9B | Zero-shot | structured | 18.212 → 18.193 | 21.850 → 21.839 | 40.425 → 40.410 |
| MedGemma-4B | Zero-shot | raw | 1.988 → 1.989 | 9.115 → 9.110 | 17.226 → 17.206 |
| MedGemma-4B | Zero-shot | structured | 1.304 → 1.305 | 7.183 → 7.183 | 17.123 → 17.111 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | Zero-shot | raw | 2.282 → 2.267 | 5.433 → 5.426 | 13.639 → 13.627 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | Zero-shot | structured | 0.581 → 0.573 | 4.194 → 4.187 | 10.959 → 10.946 |
| Qwen3.5-9B | SFT-Only | raw | 5.360 → 5.346 | 12.317 → 12.309 | 24.225 → 24.214 |
| Qwen3.5-9B | SFT-Only | structured | 1.718 → 1.718 | 4.754 → 4.756 | 9.313 → 9.315 |
| Qwen3.5-9B | Outcome-GRPO | raw | 6.092 → 6.077 | 13.355 → 13.346 | 25.966 → 25.957 |
| Qwen3.5-9B | Outcome-GRPO | structured | 3.507 → 3.500 | 8.816 → 8.812 | 17.178 → 17.174 |
| Qwen3.5-9B | Occlusion-VPMI-GRPO | raw | 6.259 → 6.245 | 13.626 → 13.617 | 26.308 → 26.299 |
| Qwen3.5-9B | Occlusion-VPMI-GRPO | structured | 4.637 → 4.622 | 11.166 → 11.158 | 22.252 → 22.242 |
| Qwen3.5-9B | Occlusion-FullStep-GRPO | raw | 5.670 → 5.656 | 12.789 → 12.781 | 25.457 → 25.447 |
| Qwen3.5-9B | Occlusion-FullStep-GRPO | structured | 3.396 → 3.381 | 8.684 → 8.675 | 17.258 → 17.246 |

The [inventory](../INVENTORY/DATASETS.md) records search coverage and the review thresholds. The complete input and output digests are in the local analysis files listed in [STATE.json](../STATE.json). Both analyses describe the same underlying experiments. An image screen cannot certify that separate people were evaluated.

## Additional Fitzpatrick17k exclusion

The [training-side search](TASK-002_filtered.md) uncovered one further test image. After the first geometric review, the original 3,000 cases fell to 2,754. The follow-up removes this additional case, leaving 2,753. The other endpoints retain exactly their earlier membership. Both selections are frozen. Predictions are identical across the two analyses. The second selection has SHA-256 `ff84a2dd59f01537ba935f0179ccbf399c31ee47da4c5857bb4551d631e5accd`. Across these 17 rows the largest absolute metric change is 0.05147 percentage points.

Each entry shows the first restricted score followed by the second, in percent.

| Model and method | Prompt | Accuracy | Balanced accuracy | Macro-F1 | Malignant sensitivity |
|---|---|---:|---:|---:|---:|
| Zero-shot Qwen3.5-4B | raw | 73.8199 → 73.8104 | 73.8340 → 73.8210 | 73.5878 → 73.5762 | 64.1044 → 64.0784 |
| Zero-shot Qwen3.5-4B | structured | 71.8591 → 71.8489 | 71.8721 → 71.8586 | 71.7430 → 71.7307 | 62.9442 → 62.9173 |
| Zero-shot Qwen3.5-9B | raw | 73.3842 → 73.4108 | 73.4094 → 73.4297 | 72.5681 → 72.5950 | 56.0551 → 56.0958 |
| Zero-shot Qwen3.5-9B | structured | 68.8090 → 68.7977 | 68.8285 → 68.8123 | 71.0181 → 71.0034 | 55.4025 → 55.3701 |
| Zero-shot MedGemma-4B | raw | 70.6245 → 70.6139 | 70.6352 → 70.6219 | 70.6113 → 70.5989 | 63.3067 → 63.2801 |
| Zero-shot MedGemma-4B | structured | 71.7139 → 71.7036 | 71.7144 → 71.7040 | 72.1198 → 72.1095 | 71.3561 → 71.3353 |
| Zero-shot DermLIP | cosine | 69.5715 → 69.5605 | 69.5382 → 69.5355 | 67.8687 → 67.8614 | 92.4583 → 92.4528 |
| Zero-shot HuatuoGPT-Vision-7B-Qwen2.5VL | raw | 74.4009 → 74.3916 | 74.4009 → 74.3916 | 74.4008 → 74.3916 | 74.4017 → 74.3832 |
| Zero-shot HuatuoGPT-Vision-7B-Qwen2.5VL | structured | 65.1053 → 65.0926 | 65.0638 → 65.0615 | 61.9954 → 61.9878 | 93.6186 → 93.6139 |
| SFT-Only Qwen3.5-9B | raw | 70.4430 → 70.4323 | 70.4078 → 70.4059 | 68.6763 → 68.6694 | 94.6338 → 94.6299 |
| SFT-Only Qwen3.5-9B | structured | 37.5817 → 37.5954 | 37.6292 → 37.6310 | 38.9952 → 38.9983 | 4.9311 → 4.9347 |
| Outcome-GRPO Qwen3.5-9B | raw | 74.9818 → 74.9728 | 74.9712 → 74.9648 | 75.0038 → 74.9960 | 82.3060 → 82.2932 |
| Outcome-GRPO Qwen3.5-9B | structured | 42.9557 → 42.9713 | 43.0073 → 43.0100 | 43.4652 → 43.4698 | 7.4692 → 7.4746 |
| Occlusion-VPMI-GRPO Qwen3.5-9B | raw | 72.9121 → 72.9023 | 72.8942 → 72.8889 | 73.2656 → 73.2581 | 85.2067 → 85.1959 |
| Occlusion-VPMI-GRPO Qwen3.5-9B | structured | 57.3348 → 57.3193 | 57.3759 → 57.3502 | 58.4316 → 58.4009 | 29.0790 → 29.0276 |
| Occlusion-FullStep-GRPO Qwen3.5-9B | raw | 75.5265 → 75.5176 | 75.5178 → 75.5111 | 75.5561 → 75.5482 | 81.5083 → 81.4949 |
| Occlusion-FullStep-GRPO Qwen3.5-9B | structured | 46.5505 → 46.5674 | 46.5989 → 46.6037 | 47.9713 → 47.9784 | 13.2705 → 13.2801 |
