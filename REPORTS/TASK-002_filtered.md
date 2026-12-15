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
