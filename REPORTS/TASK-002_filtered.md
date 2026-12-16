# TASK-002 · Training-side sensitivity analysis

## Removing potential matches from training · 2026-12-15T09:27:19Z

The fixed training-side subset removes 65 Derm1M, 213 SkinCon and one IU-Xray case, including both views of that IU-Xray study. It retains 44,935 Derm1M, 1,968 SkinCon and 469 IU-Xray cases. The training set contains 47,372 cases with 47,841 image paths, 82,931 present and 5,438 absent annotations. The 515 validation cases and full test manifests remain unchanged. The data are at `/225045038/CausalDDx/data/corpus_train_filtered_v1`. Training SHA-256 is `538fb7d6c68235ecf650ccaaaf5df61d64f03d6cfbcfc741f24806043e9eb0ca`.

After removing candidate matches and their connected views, the first replacement search found three more supported pairs. One affected an additional Fitzpatrick17k test image. The second replacement search found no additional supported pair among 18,629 candidate orientations. CPU replay reproduced both candidate sets and geometric checks. Every one of the seven validation and test comparisons has zero shared training paths, file hashes, decoded-pixel hashes or pHash neighbors within eight bits. The minimum Hamming distance is 10. A repeated pair of decoded views belongs to a single training study. These are image checks. Patient independence remains unverified.

See the [earlier comparisons](TASK-002_overlap.md) and the [runbook](https://github.com/yuhos16/CausalDDx/blob/bc47ac2/docs/TRAINING_FILTER.md).

## Matched comparison plan

The original paired analysis and its fixed final checkpoints remain in the [primary report](TASK-002_report.md). This separate experiment is exploratory. The filter used no prior predictions for case selection. Its design followed the discovery of overlap during the initial training runs. Begin the new fit only after dispatched runs and the previously declared observation-span comparison, subject to the controller queue.

Fit the original Qwen3.5-9B from its local weights with rank-32 LoRA, alpha 64, global batch 64 and learning rate 0.0002. The new training set yields 741 updates per epoch, including 52 deterministic padding examples per epoch. Use the final adapter after 2,223 steps. Compare outcome-only and observation-body occlusion GRPO over 2,000 updates on the identical prompt stream within this cohort. Use the same reward definitions, sampling and learning settings as the primary controls. Check the structured and raw answers on the full evaluation manifests and repeat the MedThinkVQA voting sweep. Use the same checkpoint and prompt audits as before. The principal contrast is the change in SkinCon positive F1 and negative specificity from outcome-only to occlusion, with paired intervals on 644 content groups. The training streams of the old and new cohorts differ. Comparing across them does not isolate the effect of deleting a specific example.

The omitted training images cover the known geometric matches. This work cannot rule out additional shared patients, missed views or label noise. Derm7pt requires separate access. IU-Xray supervision is based on explicit report mentions. VGMED evaluation covers positive localization only. No MIMIC-CXR data is included.

## Frozen scoring benchmark · 2026-12-15T17:46:25Z

The original run recorded a mean generation time near five seconds per update before long responses became frequent. Scoring the frozen reference adds a separate cost on each pair of workers. Before the filtered comparison, test microbatches of 2, 4 and 8 for this frozen pass using saved training trajectories from eight original updates. Use the [registered procedure](https://github.com/yuhos16/CausalDDx/blob/9a227a8b3c38e0165d83d5c215613b3a2ffac858/docs/TRAINING_FILTER.md#frozen-scoring-throughput-check). Each size must reproduce all 282,080 stored real-image and gray-image token log probabilities exactly. For a larger size, require a scoring speedup of at least 1.05× and an increase in peak reserved memory no greater than 1 GiB. Use the fastest qualifying size in both filtered arms, otherwise keep 2. No held-out cases enter this check. The original and filtered CPU test runs each passed 208 tests.

### Measurements on saved outputs

| Scoring batch | Changed token scores | Mean absolute difference | Largest difference | Total device seconds | Speedup | Peak reserved GiB | Extra reserved GiB |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 2 | 0 | 0 | 0 | 166.910 | 1.000× | 17.992 | +0.000 |
| 4 | 99,763 | 0.0092949635 | 0.625 | 155.268 | 1.075× | 17.836 | -0.156 |
| 8 | 100,295 | 0.0092335524 | 0.68983459 | 188.236 | 0.887× | 19.395 | +1.402 |

Selected **2** for both filtered GRPO arms. The 32 paired training queues covered 2,048 responses, with 282,080 token scores per tested size. The original reference computation replayed exactly. Each time is the sum of the measured per-worker intervals across all eight GPUs after warm-up. The whole training pipeline also includes generation, policy updates, validation and saving. Measurements are stored locally at `/225045038/CausalDDx/outputs/reference_profile.json`, SHA-256 `353943b611ad30a07a8f56cf27c9d937c8e2c79f7ec3602838a7e3f859b0c3d0`.

## Execution record

The earlier runs have reached their reporting milestone on the available data. For the separate comparison below, the training manifest excludes potential matches. The test denominators, prompts and evaluation code remain fixed. Checkpoint reports are tracked under `split_integrity.training_filter`. This follow-up preserves the task statuses set by the controller and the original evaluation rows.

<!-- q9_sft_filtered_v1 start -->
## SFT-only · q9_sft_filtered_v1

Last verified at 2026-12-15T22:46:17Z. Step 2,223/2,223. Duration 0.662 hours across launches. All 8 optimizer and RNG partitions are present. The 256 LoRA tensors are finite.

Latest `/225045038/CausalDDx/checkpoints/q9_sft_filtered_v1/step_0002223`. Best `/225045038/CausalDDx/checkpoints/q9_sft_filtered_v1/step_0002200`. Latest adapter SHA-256 `814063e235c4387b24d148665b504a8a26849de6c4aa2fe503cb36254ab53246`.

Verified step 2,223 against the shared model state, standalone export and all 8 Adam partitions. The first and second moments are finite with nonnegative second moments, all optimizer counters agree, and every rank RNG archive passes its CRC check.

Compared 16 original and precomputed projected feature sequences across all eight cards. The largest relative L2 difference was 0.0362720. The smallest mean token cosine similarity was 0.9991439.

| Step | Training loss | Validation loss | Examples/s | Tokens/s | Peak GiB |
|---:|---:|---:|---:|---:|---:|
| 5 | 0.34177 | 0.27054 | 63.44 | 21817 | 30.18 |
| 200 | 0.19920 | 0.07766 | 65.27 | 22211 | 30.38 |
| 400 | 0.18492 | 0.07569 | 63.43 | 22088 | 30.88 |
| 600 | 0.18448 | 0.07423 | 62.23 | 21437 | 30.88 |
| 741 | 0.17123 | 0.07355 | 68.74 | 22066 | 30.88 |
| 800 | 0.16141 | 0.07358 | 65.11 | 21803 | 30.88 |
| 1000 | 0.16234 | 0.07288 | 66.17 | 21809 | 30.88 |
| 1200 | 0.17296 | 0.07268 | 65.15 | 21828 | 30.88 |
| 1400 | 0.15461 | 0.07297 | 63.92 | 21539 | 30.88 |
| 1482 | 0.15196 | 0.07233 | 63.34 | 21200 | 30.88 |
| 1600 | 0.13301 | 0.07300 | 63.67 | 21539 | 30.88 |
| 1800 | 0.13842 | 0.07248 | 65.28 | 21552 | 30.88 |
| 2000 | 0.13101 | 0.07224 | 64.98 | 21729 | 30.88 |
| 2200 | 0.13725 | 0.07122 | 63.93 | 21547 | 30.93 |
| 2223 | 0.13317 | 0.07237 | 62.63 | 22108 | 30.93 |

The training loss and throughput are recent logging-window means. Validation loss is the token-weighted mean over all 515 validation examples. Peak memory is the maximum allocated tensor memory across ranks.

<!-- q9_sft_filtered_v1 end -->

<!-- live_GPU_start -->
## Updated GPU utilization through the latest training snapshot

Sampling started at 2026-12-14T20:56:22 UTC. This snapshot ends at 2026-12-16T03:22:59 UTC. Every 10 seconds the executor sampled hardware GPU utilization and memory use with nvidia-smi. The audit weights the prior sample by the elapsed interval. It excludes gaps longer than 30 seconds. The rolling minimum uses only complete 60-minute windows. Memory use is reported separately. These hardware counters do not measure model accuracy or effective FLOPS.

| GPU | Session mean % | Lowest 60 min mean % | Last 60 min mean % | Longest continuous below 70% (min) | Mean VRAM % | Gaps |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 81.39 | 65.56 | 84.97 | 7.17 | 86.91 | 0 |
| 1 | 82.74 | 70.31 | 87.31 | 7.33 | 87.16 | 0 |
| 2 | 82.37 | 68.68 | 87.73 | 7.33 | 87.02 | 0 |
| 3 | 82.31 | 68.59 | 91.35 | 7.17 | 87.10 | 0 |
| 4 | 84.38 | 67.60 | 88.37 | 7.33 | 76.50 | 0 |
| 5 | 85.11 | 67.31 | 90.59 | 7.17 | 73.95 | 0 |
| 6 | 84.93 | 68.50 | 88.31 | 7.17 | 75.73 | 0 |
| 7 | 85.19 | 68.89 | 89.02 | 7.33 | 72.65 | 0 |

### Supplemental one-second utilization record

This independent series runs from 2026-12-14T23:46:58 to 2026-12-16T03:23:14 UTC. It starts during Outcome GRPO and excludes the earlier discovery, setup and restart periods. The full ten-second series above retains those periods. Both audits weight utilization by elapsed time and exclude gaps over 30 seconds.

| GPU | Samples | Mean % | Lowest 60 min mean % | Last 60 min mean % | Longest below 70% (s) | Gaps |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 99,130 | 82.15 | 66.56 | 84.64 | 173.06 | 0 |
| 1 | 99,130 | 83.43 | 68.22 | 86.76 | 209.09 | 0 |
| 2 | 99,130 | 83.48 | 67.46 | 86.78 | 208.09 | 0 |
| 3 | 99,130 | 82.82 | 68.80 | 86.41 | 208.09 | 0 |
| 4 | 99,130 | 85.49 | 67.81 | 86.86 | 182.27 | 0 |
| 5 | 99,130 | 86.16 | 67.58 | 89.06 | 182.27 | 0 |
| 6 | 99,130 | 85.97 | 68.71 | 87.99 | 239.12 | 0 |
| 7 | 99,130 | 86.45 | 68.63 | 88.59 | 175.27 | 0 |

Research workloads only through this snapshot. This includes discovery, model initialization, compilation, evaluation, training, validation, checkpoint I/O and process restarts.
<!-- live_GPU_end -->

## Checkpoint reporting and diagnostics

The first five updates ended in a deliberate stop. On restart all eight ranks verified 256 adapter tensors. Between updates 5 and 200 the process waiting to publish the next snapshot exited with code 143 and no stderr. The trainer remained live. A replacement published the 200-step snapshot. The one-second GPU series continued across the replacement of the ten-second recorder, which exited with code 0. The ten-second interval across its restart was 14.084 s. No save or update was lost.

The paired test panel now covers the original policies with and without the 44 flagged test images. All 15 input hashes and all three rendered file hashes were checked. The first unit test fixture omitted off-diagonal correct exclusions in its expected baseline. The expected count is the entire row of correct baseline exclusions. The implementation and experiment values were unchanged. Both cohort settings passed 219 tests.

## Fixed training order for the filtered GRPO comparison

Before the first reinforcement update, replayed the 2,000-step prompt plan from the filtered training IDs. The 64,000 prompt groups have ordered SHA-256 `b90a671617c1e90a078b68488b30a6acb8febc80a115baa6756fe592dd815950`. Each arm will sample 512,000 responses. Both start from the final supervised adapter at step 2,223, SHA-256 `814063e235c4387b24d148665b504a8a26849de6c4aa2fe503cb36254ab53246`. Both use four training workers with a microbatch of 4 and four generation workers with the original reference scoring microbatch of 2. The occlusion arm uses the verified placement of the frozen reference for longer generations. The original 47,651-case plan differs and remains separate.

## 2026-12-15T22:50:11Z · SFT-Only-Filtered metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | DDI full_ood_656 | raw | 656 | 35.21 | 54.86 | 33.77 | 95.91 | – | – | – | – |
| Qwen3.5-9B | DDI V-VI | raw | 207 | 29.95 | 50.77 | 29.00 | 89.58 | – | – | – | – |
| Qwen3.5-9B | DDI full_ood_656 | structured | 656 | 12.65 | 9.31 | 16.11 | 2.34 | – | – | – | – |
| Qwen3.5-9B | DDI V-VI | structured | 207 | 14.01 | 11.30 | 19.64 | 6.25 | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test | raw | 720 | 35.97 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test | structured | 720 | 0.00 | – | – | – | – | – | – | – |
| Qwen3.5-9B | Fitzpatrick17k ood_3k | raw | 3000 | 73.20 | 73.20 | 72.30 | 91.20 | – | – | – | – |
| Qwen3.5-9B | Fitzpatrick17k ood_3k | structured | 3000 | 6.37 | 6.37 | 10.91 | 0.47 | – | – | – | – |

Qwen3.5-9B DDI raw at 512 tokens · 0/656 unparsed, 0 at cap.

Qwen3.5-9B DDI structured at 512 tokens · 563/656 unparsed, 0 at cap, 656 format-valid.

Qwen3.5-9B MedThinkVQA raw at 512 tokens · 3/720 unparsed, 0 at cap.

Qwen3.5-9B MedThinkVQA structured at 512 tokens · 720/720 unparsed, 0 at cap, 720 format-valid.

Qwen3.5-9B Fitzpatrick17k raw at 512 tokens · 0/3000 unparsed, 0 at cap.

Qwen3.5-9B Fitzpatrick17k structured at 512 tokens · 2729/3000 unparsed, 0 at cap, 3000 format-valid.

## 2026-12-15T22:58:17Z · SFT-Only-Filtered metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | SkinCon test_content_grouped | raw | 31008 | 91.55 | – | 28.25 | – | 91.90 | 57.02 | – | – |
| Qwen3.5-9B | SkinCon test_content_grouped | structured | 31008 | 91.49 | – | 28.36 | – | 91.74 | 57.19 | – | – |
| Qwen3.5-9B | IU-Xray test_explicit | raw | 607 | 96.05 | – | 59.76 | – | 96.58 | 79.31 | – | – |
| Qwen3.5-9B | IU-Xray test_explicit | structured | 607 | 96.54 | – | 60.58 | – | 97.12 | 81.42 | – | – |

Qwen3.5-9B SkinCon raw at 512 tokens · 0/31008 unparsed, 0 at cap.

Qwen3.5-9B SkinCon structured at 512 tokens · 0/31008 unparsed, 0 at cap, 31008 format-valid.

Qwen3.5-9B IU-Xray raw at 512 tokens · 0/607 unparsed, 0 at cap.

Qwen3.5-9B IU-Xray structured at 512 tokens · 0/607 unparsed, 0 at cap, 607 format-valid.

## 2026-12-15T23:08:28Z · SFT-Only-Filtered metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | VGMED localization_IoU50 | raw | 12574 | 6.78 | – | – | – | – | – | 25.90 | 13.25 |
| Qwen3.5-9B | VGMED localization_IoU50 | structured | 12574 | 0.00 | – | – | – | – | – | 0.00 | 0.00 |
| Qwen3.5-9B | VGMED localization_IoU50_coords_sensitivity | raw | 12574 | 5.35 | – | – | – | – | – | 25.00 | 12.75 |
| Qwen3.5-9B | VGMED localization_IoU50_coords_sensitivity | structured | 12574 | 3.10 | – | – | – | – | – | 17.47 | 7.83 |

Qwen3.5-9B VGMED raw at 512 tokens · 1724/12574 unparsed, 0 at cap.

Qwen3.5-9B VGMED structured at 512 tokens · 12574/12574 unparsed, 0 at cap, 12574 format-valid.

Qwen3.5-9B VGMED raw at 512 tokens · 49/12574 unparsed, 0 at cap.

Qwen3.5-9B VGMED structured at 512 tokens · 2852/12574 unparsed, 0 at cap, 12574 format-valid.

### Output audit · Qwen3.5-9B · SFT-Only-Filtered

Recomputed 122,278 predictions from 56 shards and matched all 16 leaderboard rows including input identities, prediction digests, denominators and numerical values. Each table row below uses one structured output per question. Missing includes empty or ambiguous answer fields. Unrecognized means a unique nonempty value failed the original label or coordinate parser. The two columns sum to all unparsed outputs. The last column overlaps those totals.

| Task | Questions | Format valid | Missing | Unrecognized | Unparsed despite valid format |
|---|---:|---:|---:|---:|---:|
| DDI | 656 | 656 | 0 | 563 | 563 |
| MedThinkVQA | 720 | 720 | 0 | 720 | 720 |
| Fitzpatrick17k | 3,000 | 3,000 | 0 | 2,729 | 2,729 |
| SkinCon | 31,008 | 31,008 | 0 | 0 | 0 |
| IU-Xray | 607 | 607 | 0 | 0 | 0 |
| VGMED_Box | 12,574 | 12,574 | 0 | 12,574 | 12,574 |
| VGMED_Box_coords | 12,574 | 12,574 | 0 | 2,852 | 2,852 |

All unparsed responses count as errors. Voting diagnostics, when available, are reported by sample budget separately.

Across seven conditions, all 122,278 case and style pairs matched the same backbone’s zero-shot evaluation in prompt SHA-256 and actual input length. The input and label manifest hashes agree. The joint prompt digest is `6ec4a3cbf77a6441c16b44f1e6ab90e0c920a8b4bc2354afb4339cad4cf0b85d`.

## SFT-Only-Filtered compared with Zero-shot on Qwen3.5-9B

All score changes are in percentage points. Estimates are paired by input. The 95% percentile intervals use 10,000 resamples with seed 2027, with the same sampled units for both methods. The units are complete questions for MedThinkVQA, studies for IU-Xray, images for the dermatology classification datasets and 644 content groups for SkinCon. The estimates cover the empirical evaluation sets and exclude training randomness. Multiple comparisons are unadjusted. Unparsed outputs count as errors.

### Structured prompt

| Model | Dataset | Metric | Units | Zero-shot | SFT-Only-Filtered | Change [95% interval] |
|---|---|---|---:|---:|---:|---:|
| Qwen3.5-9B | DDI | BAcc | 656 | 53.76 | 9.31 | -44.44 [-48.85, -40.03] |
| Qwen3.5-9B | DDI | Mal. Sens. | 656 | 52.05 | 2.34 | -49.71 [-57.30, -42.21] |
| Qwen3.5-9B | DDI-V-VI | BAcc | 207 | 48.82 | 11.30 | -37.52 [-45.62, -29.63] |
| Qwen3.5-9B | DDI-V-VI | Mal. Sens. | 207 | 41.67 | 6.25 | -35.42 [-48.98, -21.74] |
| Qwen3.5-9B | Fitzpatrick17k | Acc | 3000 | 68.30 | 6.37 | -61.93 [-63.70, -60.17] |
| Qwen3.5-9B | Fitzpatrick17k | BAcc | 3000 | 68.30 | 6.37 | -61.93 [-63.70, -60.17] |
| Qwen3.5-9B | MedThinkVQA | Acc | 720 | 37.36 | 0.00 | -37.36 [-40.83, -33.75] |
| Qwen3.5-9B | IU-Xray | Pos F1 | 338 | 72.92 | 81.42 | +8.50 [+0.05, +17.72] |
| Qwen3.5-9B | IU-Xray | Neg. Spec. | 338 | 98.20 | 97.12 | -1.08 [-2.14, -0.18] |
| Qwen3.5-9B | SkinCon all | Pos F1 | 644 | 23.19 | 57.19 | +34.01 [+32.91, +35.09] |
| Qwen3.5-9B | SkinCon all | Neg. Spec. | 644 | 59.69 | 91.74 | +32.05 [+31.01, +33.08] |
| Qwen3.5-9B | SkinCon seen | Pos F1 | 644 | 25.42 | 59.94 | +34.52 [+33.44, +35.61] |
| Qwen3.5-9B | SkinCon seen | Neg. Spec. | 644 | 58.42 | 90.88 | +32.46 [+31.47, +33.47] |
| Qwen3.5-9B | SkinCon unseen | Pos F1 | 644 | 11.98 | 31.24 | +19.26 [+14.86, +23.52] |
| Qwen3.5-9B | SkinCon unseen | Neg. Spec. | 644 | 64.29 | 94.85 | +30.56 [+28.90, +32.20] |

SkinCon counts below pair the same image and concept across both methods. Rows use the reference annotation. A and P stand for absent and present. X means an unparsed answer. Arrows go from the first method to the second.

| Subset | Truth | N | A → P | P → A | A → X | X → A | P → X | X → P | Unchanged |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| all | present | 2006 | 69 | 184 | 0 | 15 | 0 | 82 | 1656 |
| all | absent | 29002 | 232 | 7433 | 0 | 2093 | 0 | 112 | 19132 |
| seen | present | 1833 | 68 | 119 | 0 | 11 | 0 | 80 | 1555 |
| seen | absent | 22715 | 213 | 5929 | 0 | 1657 | 0 | 99 | 14817 |
| unseen | present | 173 | 1 | 65 | 0 | 4 | 0 | 2 | 101 |
| unseen | absent | 6287 | 19 | 1504 | 0 | 436 | 0 | 13 | 4315 |

On 29,002 negative annotations, the change in correct exclusions is +7,201 from switches between labels and +2,093 from transitions involving an unparsed answer.

### Raw prompt

| Model | Dataset | Metric | Units | Zero-shot | SFT-Only-Filtered | Change [95% interval] |
|---|---|---|---:|---:|---:|---:|
| Qwen3.5-9B | DDI | BAcc | 656 | 64.56 | 54.86 | -9.70 [-13.97, -5.40] |
| Qwen3.5-9B | DDI | Mal. Sens. | 656 | 42.11 | 95.91 | +53.80 [+46.25, +61.29] |
| Qwen3.5-9B | DDI-V-VI | BAcc | 207 | 58.18 | 50.77 | -7.41 [-15.30, +0.44] |
| Qwen3.5-9B | DDI-V-VI | Mal. Sens. | 207 | 33.33 | 89.58 | +56.25 [+42.00, +70.21] |
| Qwen3.5-9B | Fitzpatrick17k | Acc | 3000 | 72.83 | 73.20 | +0.37 [-1.80, +2.47] |
| Qwen3.5-9B | Fitzpatrick17k | BAcc | 3000 | 72.83 | 73.20 | +0.37 [-1.38, +2.07] |
| Qwen3.5-9B | MedThinkVQA | Acc | 720 | 23.61 | 35.97 | +12.36 [+8.47, +16.25] |
| Qwen3.5-9B | IU-Xray | Pos F1 | 338 | 75.73 | 79.31 | +3.58 [-3.76, +11.42] |
| Qwen3.5-9B | IU-Xray | Neg. Spec. | 338 | 97.66 | 96.58 | -1.08 [-2.30, +0.00] |
| Qwen3.5-9B | SkinCon all | Pos F1 | 644 | 27.58 | 57.02 | +29.44 [+28.33, +30.56] |
| Qwen3.5-9B | SkinCon all | Neg. Spec. | 644 | 66.74 | 91.90 | +25.16 [+24.14, +26.20] |
| Qwen3.5-9B | SkinCon seen | Pos F1 | 644 | 29.75 | 60.09 | +30.35 [+29.26, +31.45] |
| Qwen3.5-9B | SkinCon seen | Neg. Spec. | 644 | 65.06 | 91.24 | +26.18 [+25.17, +27.17] |
| Qwen3.5-9B | SkinCon unseen | Pos F1 | 644 | 15.39 | 30.25 | +14.86 [+10.96, +18.65] |
| Qwen3.5-9B | SkinCon unseen | Neg. Spec. | 644 | 72.80 | 94.27 | +21.47 [+19.97, +23.03] |

SkinCon counts below pair the same image and concept across both methods. Rows use the reference annotation. A and P stand for absent and present. X means an unparsed answer. Arrows go from the first method to the second.

| Subset | Truth | N | A → P | P → A | A → X | X → A | P → X | X → P | Unchanged |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| all | present | 2006 | 79 | 206 | 0 | 0 | 0 | 0 | 1721 |
| all | absent | 29002 | 286 | 7583 | 0 | 0 | 0 | 0 | 21133 |
| seen | present | 1833 | 79 | 144 | 0 | 0 | 0 | 0 | 1610 |
| seen | absent | 22715 | 237 | 6184 | 0 | 0 | 0 | 0 | 16294 |
| unseen | present | 173 | 0 | 62 | 0 | 0 | 0 | 0 | 111 |
| unseen | absent | 6287 | 49 | 1399 | 0 | 0 | 0 | 0 | 4839 |

On 29,002 negative annotations, the change in correct exclusions is +7,297 from switches between labels and +0 from transitions involving an unparsed answer.

### VGMED · SFT-Only-Filtered compared with Zero-shot · Qwen3.5-9B

All 12,574 localized questions enter the comparison. The paired bootstrap resamples 12,252 image paths and keeps repeated queries from the same image together. Changes are in percentage points with 95% percentile intervals from 10,000 draws, seed 2027. Malformed or missing boxes receive zero. The explicit coordinate condition is exploratory.

| Prompt | Endpoint | Zero-shot % | SFT-Only-Filtered % | Change [95% interval] |
|---|---|---:|---:|---:|
| raw original | Pointing | 39.40 | 25.90 | -13.50 [-14.33, -12.70] |
| raw original | Mean IoU | 22.72 | 13.25 | -9.47 [-9.83, -9.12] |
| raw original | Acc at IoU ≥ 0.5 | 20.57 | 6.78 | -13.78 [-14.49, -13.08] |
| structured original | Pointing | 0.01 | 0.00 | -0.01 [-0.02, 0.00] |
| structured original | Mean IoU | 0.00 | 0.00 | 0.00 [-0.01, 0.00] |
| structured original | Acc at IoU ≥ 0.5 | 0.00 | 0.00 | 0.00 [0.00, 0.00] |
| raw explicit | Pointing | 45.78 | 25.00 | -20.78 [-21.61, -19.94] |
| raw explicit | Mean IoU | 25.93 | 12.75 | -13.18 [-13.54, -12.83] |
| raw explicit | Acc at IoU ≥ 0.5 | 23.22 | 5.35 | -17.87 [-18.63, -17.14] |
| structured explicit | Pointing | 40.42 | 17.47 | -22.95 [-23.79, -22.11] |
| structured explicit | Mean IoU | 21.85 | 7.83 | -14.03 [-14.42, -13.65] |
| structured explicit | Acc at IoU ≥ 0.5 | 18.21 | 3.10 | -15.11 [-15.78, -14.42] |


All 31,008 structured SkinCon decisions were parseable. The refitted supervised policy changed positive F1 by −7.21 points and negative specificity by −3.24 points compared with the earlier supervised fit. On the 600 retained test groups the changes were −7.35 and −3.21. The comparison across fits is descriptive because training order also changed. The paired comparisons below use the frozen zero-shot reference. The complete cross-cohort intervals will be reported separately.

<!-- q9_outcome_filtered_v1 start -->
## Outcome GRPO · q9_outcome_filtered_v1

Last verified at 2026-12-16T03:22:50Z. Step 2,000/2,000. Duration 4.228 hours across launches. All 4 optimizer and RNG partitions are present. The 256 LoRA tensors are finite.

Latest `/225045038/CausalDDx/checkpoints/q9_outcome_filtered_v1/step_0002000`. Best `/225045038/CausalDDx/checkpoints/q9_outcome_filtered_v1/step_0000200`. Latest adapter SHA-256 `2bab8b79a76094c642e9fe62d8db68d723cc718be8c8805eafbbfa9b75bfd3ab`.

Verified step 2,000 against the shared model state, standalone export and all 4 Adam partitions. The first and second moments are finite with nonnegative second moments, all optimizer counters agree, and every rank RNG archive passes its CRC check.

All 64,000 ordered prompt groups match the independent replay through update 2,000. They produced 512,000 responses, 30,657,880 completion tokens and 0 length stops. The digest of the checked prefix is b90a671617c1e90a078b68488b30a6acb8febc80a115baa6756fe592dd815950. The first-update mean absolute log probability difference was 0.002187. Maximum observed gradient norm 1.07793. Mean wall time per optimizer step 7.442 s, excluding setup, validation and checkpointing.

Token alignment covered 875,386 of 875,386 parsed observations. 23,792 of 64,000 prompt groups had at least one nonzero standardized advantage. Deduplication reduced frozen reference work to 368,367 distinct sequences across updates, preserving all 512,000 terms in the loss.

Mean policy-rank-zero train time 6.756 s per update and remaining synchronization or wait time 0.686 s. The mean of the per-step maximum generation times was 4.861 s. The matching mean for reference scoring on the rollout cards was 2.496 s. These phases overlap. Minimum free rollout memory was 1.41 GiB. Peak allocated policy memory was 31.11 GiB.

The following means use each rollout process’s logged batches at offsets 10, 20 and so on, through the most recent consumed batch. The paired training rank receives those completions through a local socket.

| Generator GPU | Trainer GPU | Sampled batches | Generation s | Reference s |
|---:|---:|---:|---:|---:|
| 0 | 4 | 199 | 4.551 | 2.131 |
| 1 | 5 | 199 | 4.619 | 2.192 |
| 2 | 6 | 199 | 4.629 | 2.207 |
| 3 | 7 | 199 | 4.590 | 2.193 |

Independent replay rechecked all 10 published pending batches (152,978 sampled tokens) against updates 4, 201, 401, 601, 801, 1001, 1201, 1401, 1601, 1801. The first was consumed after a process restart. Later comparisons re-evaluated saved queues without restarting the optimizer. Token counts, behavior versions, ordered prompt groups, outcome and format scores, evidence spans and distinct reference counts agreed with the consumed updates.

| Step | Rolling rollout Acc % | Mean KL | Validation Acc % | Positive F1 % | Negative specificity % | Invalid |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | – | – | 89.47 | 88.89 | 87.43 | 0 |
| 3 | 26.69 | 0.000091 | 89.47 | 88.89 | 87.43 | 0 |
| 200 | 29.32 | 0.006338 | 90.40 | 89.84 | 88.57 | 0 |
| 400 | 34.37 | 0.010268 | 90.09 | 89.40 | 89.14 | 0 |
| 600 | 36.38 | 0.012565 | 89.78 | 89.04 | 89.14 | 0 |
| 800 | 36.23 | 0.015372 | 90.09 | 89.33 | 89.71 | 0 |
| 1000 | 37.50 | 0.015836 | 90.40 | 89.70 | 89.71 | 0 |
| 1200 | 38.32 | 0.017080 | 90.40 | 89.70 | 89.71 | 0 |
| 1400 | 39.48 | 0.018465 | 90.09 | 89.40 | 89.14 | 0 |
| 1600 | 43.65 | 0.020063 | 90.40 | 89.70 | 89.71 | 0 |
| 1800 | 42.87 | 0.020816 | 89.47 | 88.74 | 88.57 | 0 |
| 2000 | 43.81 | 0.020170 | 90.09 | 89.40 | 89.14 | 0 |

Training statistics use the last 50 optimizer steps or all available steps if fewer. Validation metrics are over 323 fixed SkinCon prompts. They are separate from the 31,008 held-out test questions.

<!-- q9_outcome_filtered_v1 end -->

## 2026-12-16T03:26:45Z · Outcome-GRPO-Filtered metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | DDI full_ood_656 | raw | 656 | 40.09 | 56.27 | 39.81 | 90.06 | – | – | – | – |
| Qwen3.5-9B | DDI V-VI | raw | 207 | 36.71 | 51.53 | 36.71 | 79.17 | – | – | – | – |
| Qwen3.5-9B | DDI full_ood_656 | structured | 656 | 5.95 | 4.02 | 7.44 | 0.00 | – | – | – | – |
| Qwen3.5-9B | DDI V-VI | structured | 207 | 5.80 | 3.77 | 7.02 | 0.00 | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test | raw | 720 | 34.31 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test | structured | 720 | 0.00 | – | – | – | – | – | – | – |
| Qwen3.5-9B | Fitzpatrick17k ood_3k | raw | 3000 | 74.87 | 74.87 | 74.63 | 84.80 | – | – | – | – |
| Qwen3.5-9B | Fitzpatrick17k ood_3k | structured | 3000 | 6.43 | 6.43 | 11.17 | 0.27 | – | – | – | – |

Qwen3.5-9B DDI raw at 512 tokens · 0/656 unparsed, 0 at cap.

Qwen3.5-9B DDI structured at 512 tokens · 616/656 unparsed, 0 at cap, 656 format-valid.

Qwen3.5-9B MedThinkVQA raw at 512 tokens · 42/720 unparsed, 0 at cap.

Qwen3.5-9B MedThinkVQA structured at 512 tokens · 720/720 unparsed, 0 at cap, 720 format-valid.

Qwen3.5-9B Fitzpatrick17k raw at 512 tokens · 1/3000 unparsed, 0 at cap.

Qwen3.5-9B Fitzpatrick17k structured at 512 tokens · 2760/3000 unparsed, 0 at cap, 3000 format-valid.

## 2026-12-16T03:34:57Z · Outcome-GRPO-Filtered metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | SkinCon test_content_grouped | raw | 31008 | 91.91 | – | 29.80 | – | 92.31 | 57.89 | – | – |
| Qwen3.5-9B | SkinCon test_content_grouped | structured | 31008 | 92.11 | – | 29.94 | – | 92.47 | 58.77 | – | – |
| Qwen3.5-9B | IU-Xray test_explicit | raw | 607 | 97.69 | – | 64.92 | – | 98.38 | 86.79 | – | – |
| Qwen3.5-9B | IU-Xray test_explicit | structured | 607 | 97.53 | – | 62.69 | – | 98.38 | 85.71 | – | – |

Qwen3.5-9B SkinCon raw at 512 tokens · 0/31008 unparsed, 0 at cap.

Qwen3.5-9B SkinCon structured at 512 tokens · 0/31008 unparsed, 0 at cap, 31008 format-valid.

Qwen3.5-9B IU-Xray raw at 512 tokens · 0/607 unparsed, 0 at cap.

Qwen3.5-9B IU-Xray structured at 512 tokens · 0/607 unparsed, 0 at cap, 607 format-valid.

## 2026-12-16T03:45:05Z · Outcome-GRPO-Filtered metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | VGMED localization_IoU50 | raw | 12574 | 7.04 | – | – | – | – | – | 25.76 | 13.16 |
| Qwen3.5-9B | VGMED localization_IoU50 | structured | 12574 | 0.00 | – | – | – | – | – | 0.00 | 0.00 |
| Qwen3.5-9B | VGMED localization_IoU50_coords_sensitivity | raw | 12574 | 5.84 | – | – | – | – | – | 25.03 | 12.93 |
| Qwen3.5-9B | VGMED localization_IoU50_coords_sensitivity | structured | 12574 | 4.68 | – | – | – | – | – | 21.05 | 10.55 |

Qwen3.5-9B VGMED raw at 512 tokens · 1770/12574 unparsed, 0 at cap.

Qwen3.5-9B VGMED structured at 512 tokens · 12574/12574 unparsed, 0 at cap, 12574 format-valid.

Qwen3.5-9B VGMED raw at 512 tokens · 20/12574 unparsed, 0 at cap.

Qwen3.5-9B VGMED structured at 512 tokens · 1573/12574 unparsed, 0 at cap, 12569 format-valid.

## 2026-12-16T03:57:44Z · Outcome-GRPO-Filtered metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | MedThinkVQA test_Maj@1 | structured | 720 | 0.00 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test_Maj@2 | structured | 720 | 0.00 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test_Maj@4 | structured | 720 | 0.00 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test_Maj@8 | structured | 720 | 0.00 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test_Maj@16 | structured | 720 | 0.00 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test_Maj@1 | raw | 720 | 33.06 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test_Maj@2 | raw | 720 | 34.17 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test_Maj@4 | raw | 720 | 35.28 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test_Maj@8 | raw | 720 | 35.69 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test_Maj@16 | raw | 720 | 35.97 | – | – | – | – | – | – | – |

Qwen3.5-9B MedThinkVQA structured at 512 tokens · 11519/11520 unparsed, 0 at cap.

Qwen3.5-9B MedThinkVQA raw at 512 tokens · 795/11520 unparsed, 0 at cap.
