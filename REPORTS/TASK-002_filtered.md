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

Last verified at 2026-12-15T22:20:55Z. Step 741/2,223. Duration 0.240 hours across launches. All 8 optimizer and RNG partitions are present. The 256 LoRA tensors are finite.

Latest `/225045038/CausalDDx/checkpoints/q9_sft_filtered_v1/step_0000741`. Best `/225045038/CausalDDx/checkpoints/q9_sft_filtered_v1/step_0000741`. Latest adapter SHA-256 `030ed655bb6c9e12b4b32095e8cb860e98e6302ea847c87ddbff7439ae087b47`.

Verified step 741 against the shared model state, standalone export and all 8 Adam partitions. The first and second moments are finite with nonnegative second moments, all optimizer counters agree, and every rank RNG archive passes its CRC check.

Compared 16 original and precomputed projected feature sequences across all eight cards. The largest relative L2 difference was 0.0362720. The smallest mean token cosine similarity was 0.9991439.

| Step | Training loss | Validation loss | Examples/s | Tokens/s | Peak GiB |
|---:|---:|---:|---:|---:|---:|
| 5 | 0.34177 | 0.27054 | 63.44 | 21817 | 30.18 |
| 200 | 0.19920 | 0.07766 | 65.27 | 22211 | 30.38 |
| 400 | 0.18492 | 0.07569 | 63.43 | 22088 | 30.88 |
| 600 | 0.18448 | 0.07423 | 62.23 | 21437 | 30.88 |
| 741 | 0.17123 | 0.07355 | 68.74 | 22066 | 30.88 |

The training loss and throughput are recent logging-window means. Validation loss is the token-weighted mean over all 515 validation examples. Peak memory is the maximum allocated tensor memory across ranks.

<!-- q9_sft_filtered_v1 end -->

<!-- live_GPU_start -->
## Updated GPU utilization through the latest training snapshot

Sampling started at 2026-12-14T20:56:22 UTC. This snapshot ends at 2026-12-15T22:20:56 UTC. Every 10 seconds the executor sampled hardware GPU utilization and memory use with nvidia-smi. The audit weights the prior sample by the elapsed interval. It excludes gaps longer than 30 seconds. The rolling minimum uses only complete 60-minute windows. Memory use is reported separately. These hardware counters do not measure model accuracy or effective FLOPS.

| GPU | Session mean % | Lowest 60 min mean % | Last 60 min mean % | Longest continuous below 70% (min) | Mean VRAM % | Gaps |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 80.63 | 65.56 | 76.61 | 7.17 | 86.01 | 0 |
| 1 | 81.85 | 70.31 | 76.92 | 7.33 | 86.30 | 0 |
| 2 | 81.31 | 68.68 | 76.54 | 7.33 | 86.14 | 0 |
| 3 | 81.20 | 68.59 | 77.73 | 7.17 | 86.23 | 0 |
| 4 | 83.83 | 67.60 | 77.72 | 7.33 | 78.04 | 0 |
| 5 | 84.51 | 67.31 | 78.45 | 7.17 | 75.03 | 0 |
| 6 | 84.53 | 68.50 | 78.25 | 7.17 | 77.27 | 0 |
| 7 | 84.71 | 68.89 | 78.18 | 7.33 | 73.41 | 0 |

### Supplemental one-second utilization record

This independent series runs from 2026-12-14T23:46:58 to 2026-12-15T22:21:00 UTC. It starts during Outcome GRPO and excludes the earlier discovery, setup and restart periods. The full ten-second series above retains those periods. Both audits weight utilization by elapsed time and exclude gaps over 30 seconds.

| GPU | Samples | Mean % | Lowest 60 min mean % | Last 60 min mean % | Longest below 70% (s) | Gaps |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 81,028 | 81.52 | 66.56 | 77.13 | 173.06 | 0 |
| 1 | 81,028 | 82.66 | 68.22 | 76.80 | 209.09 | 0 |
| 2 | 81,028 | 82.67 | 67.46 | 77.69 | 208.09 | 0 |
| 3 | 81,028 | 81.97 | 68.80 | 78.05 | 208.09 | 0 |
| 4 | 81,028 | 85.25 | 67.81 | 77.46 | 182.27 | 0 |
| 5 | 81,028 | 85.70 | 67.58 | 78.39 | 182.27 | 0 |
| 6 | 81,028 | 85.70 | 68.71 | 77.20 | 239.12 | 0 |
| 7 | 81,028 | 86.18 | 68.63 | 78.14 | 175.27 | 0 |

Research workloads only through this snapshot. This includes discovery, model initialization, compilation, evaluation, training, validation, checkpoint I/O and process restarts.
<!-- live_GPU_end -->

## Checkpoint reporting and diagnostics

The first five updates ended in a deliberate stop. On restart all eight ranks verified 256 adapter tensors. Between updates 5 and 200 the process waiting to publish the next snapshot exited with code 143 and no stderr. The trainer remained live. A replacement published the 200-step snapshot. The one-second GPU series continued across the replacement of the ten-second recorder, which exited with code 0. The ten-second interval across its restart was 14.084 s. No save or update was lost.

The paired test panel now covers the original policies with and without the 44 flagged test images. All 15 input hashes and all three rendered file hashes were checked. The first unit test fixture omitted off-diagonal correct exclusions in its expected baseline. The expected count is the entire row of correct baseline exclusions. The implementation and experiment values were unchanged. Both cohort settings passed 219 tests.
