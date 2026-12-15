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

Sampling started at 2026-12-14T20:56:22 UTC. This snapshot ends at 2026-12-15T22:46:16 UTC. Every 10 seconds the executor sampled hardware GPU utilization and memory use with nvidia-smi. The audit weights the prior sample by the elapsed interval. It excludes gaps longer than 30 seconds. The rolling minimum uses only complete 60-minute windows. Memory use is reported separately. These hardware counters do not measure model accuracy or effective FLOPS.

| GPU | Session mean % | Lowest 60 min mean % | Last 60 min mean % | Longest continuous below 70% (min) | Mean VRAM % | Gaps |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 80.88 | 65.56 | 82.25 | 7.17 | 85.68 | 0 |
| 1 | 82.08 | 70.31 | 82.44 | 7.33 | 85.97 | 0 |
| 2 | 81.56 | 68.68 | 82.28 | 7.33 | 85.81 | 0 |
| 3 | 81.44 | 68.59 | 83.02 | 7.17 | 85.89 | 0 |
| 4 | 84.02 | 67.60 | 81.51 | 7.33 | 77.84 | 0 |
| 5 | 84.70 | 67.31 | 82.10 | 7.17 | 74.87 | 0 |
| 6 | 84.71 | 68.50 | 81.69 | 7.17 | 77.08 | 0 |
| 7 | 84.89 | 68.89 | 82.20 | 7.33 | 73.28 | 0 |

### Supplemental one-second utilization record

This independent series runs from 2026-12-14T23:46:58 to 2026-12-15T22:46:23 UTC. It starts during Outcome GRPO and excludes the earlier discovery, setup and restart periods. The full ten-second series above retains those periods. Both audits weight utilization by elapsed time and exclude gaps over 30 seconds.

| GPU | Samples | Mean % | Lowest 60 min mean % | Last 60 min mean % | Longest below 70% (s) | Gaps |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 82,546 | 81.77 | 66.56 | 81.77 | 173.06 | 0 |
| 1 | 82,546 | 82.89 | 68.22 | 81.85 | 209.09 | 0 |
| 2 | 82,546 | 82.90 | 67.46 | 82.25 | 208.09 | 0 |
| 3 | 82,546 | 82.22 | 68.80 | 82.74 | 208.09 | 0 |
| 4 | 82,546 | 85.42 | 67.81 | 81.15 | 182.27 | 0 |
| 5 | 82,546 | 85.88 | 67.58 | 81.88 | 182.27 | 0 |
| 6 | 82,546 | 85.87 | 68.71 | 80.94 | 239.12 | 0 |
| 7 | 82,546 | 86.34 | 68.63 | 81.75 | 175.27 | 0 |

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
