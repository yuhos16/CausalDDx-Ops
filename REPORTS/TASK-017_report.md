# TASK-017 · Counterfactual binding at fixed prompts

## Unified Canonical Scorecard

### Clinical diagnosis, medical VQA and finding verification

Both backbones use structured first answers. All clinical values are percentages. Invalid responses count as errors. DDI V–VI is a subset of DDI. Mal. Sens. measures melanoma recall on Derm7pt and malignant recall on DDI and Fitzpatrick17k. The five historical references per backbone come from the locked TASK-015 paired receipts. Binding, Hybrid and Scalar 0.15 enter only after their paired audits. A dash denotes an unavailable or inapplicable measurement.

| Model | Policy | Derm7pt BAcc | Derm7pt Mal. Sens. | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B | Outcome | 57.20 | 60.40 | 64.85 | 71.35 | 59.04 | 58.33 | 77.67 | 70.20 | 43.33 |
| Qwen3.5-9B | Step label | 58.75 | 63.37 | 62.37 | 67.84 | 52.57 | 47.92 | 77.47 | 70.60 | 43.33 |
| Qwen3.5-9B | Legacy v4 | 60.73 | 62.38 | 64.95 | 67.84 | 58.02 | 50.00 | 78.27 | 70.40 | 45.14 |
| Qwen3.5-9B | S-only | 60.13 | 64.36 | 63.64 | 70.18 | 57.47 | 58.33 | 78.60 | 71.93 | 43.47 |
| Qwen3.5-9B | Contrast 0.50 | 55.56 | 61.39 | 64.59 | 69.59 | 57.59 | 54.17 | 78.57 | 71.20 | 43.61 |
| Qwen3.5-9B | Binding | 58.90 | 57.43 | 64.09 | 69.01 | 56.76 | 50.00 | 76.93 | 66.67 | 43.33 |
| Qwen3.5-9B | Hybrid | 58.85 | 67.33 | 65.19 | 66.67 | 58.02 | 50.00 | 75.97 | 64.27 | 43.33 |
| Qwen3.5-9B | Scalar 0.15 | 56.80 | 59.41 | 66.10 | 70.76 | 59.89 | 56.25 | 78.03 | 71.00 | 43.47 |
| MedGemma-4B | Outcome | 55.62 | 52.48 | 61.97 | 53.22 | 54.91 | 37.50 | 76.77 | 66.47 | 44.31 |
| MedGemma-4B | Step label | 61.71 | 44.55 | 63.65 | 55.56 | 56.68 | 41.67 | 75.83 | 65.53 | 43.75 |
| MedGemma-4B | Legacy v4 | 59.88 | 57.43 | 64.19 | 54.97 | 55.35 | 33.33 | 76.53 | 65.20 | 44.44 |
| MedGemma-4B | S-only | 57.14 | 50.50 | 63.09 | 60.82 | 58.45 | 45.83 | 78.07 | 70.60 | 44.17 |
| MedGemma-4B | Contrast 0.50 | 54.56 | 50.50 | 63.69 | 57.89 | 54.82 | 35.42 | 77.20 | 67.33 | 44.17 |
| MedGemma-4B | Binding | 28.62 | 1.98 | 61.45 | 42.69 | 59.94 | 37.50 | 70.33 | 54.13 | 43.06 |
| MedGemma-4B | Hybrid | — | — | — | — | — | — | — | — | — |
| MedGemma-4B | Scalar 0.15 | 56.69 | 48.51 | 64.09 | 61.99 | 55.64 | 39.58 | 77.50 | 70.07 | 44.03 |

| Model | Policy | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B | Outcome | 61.98 | 89.21 | 62.85 | 94.42 | 65.59 | 93.58 | 28.28 | 97.44 | 86.02 | 99.64 |
| Qwen3.5-9B | Step label | 60.21 | 89.11 | 63.17 | 94.50 | 65.83 | 93.64 | 28.95 | 97.58 | 87.23 | 99.64 |
| Qwen3.5-9B | Legacy v4 | 57.75 | 93.42 | 62.85 | 94.36 | 65.56 | 93.52 | 29.01 | 97.41 | 86.02 | 99.64 |
| Qwen3.5-9B | S-only | 58.99 | 93.80 | 64.00 | 95.13 | 66.71 | 94.35 | 27.59 | 97.98 | 86.02 | 99.64 |
| Qwen3.5-9B | Contrast 0.50 | 57.32 | 94.19 | 64.45 | 95.16 | 67.07 | 94.39 | 29.94 | 97.96 | 86.02 | 99.64 |
| Qwen3.5-9B | Binding | 54.74 | 93.76 | 60.91 | 93.41 | 63.48 | 92.53 | 32.10 | 96.60 | 87.23 | 99.64 |
| Qwen3.5-9B | Hybrid | 55.04 | 93.80 | 60.81 | 93.41 | 63.38 | 92.51 | 31.42 | 96.69 | 86.02 | 99.64 |
| Qwen3.5-9B | Scalar 0.15 | 54.04 | 94.48 | 64.22 | 95.06 | 66.77 | 94.26 | 30.42 | 97.96 | 86.02 | 99.64 |
| MedGemma-4B | Outcome | 54.26 | 91.19 | 59.97 | 93.55 | 62.92 | 92.70 | 25.85 | 96.64 | 83.33 | 99.10 |
| MedGemma-4B | Step label | 46.10 | 94.72 | 61.12 | 94.03 | 64.62 | 93.43 | 24.63 | 96.18 | 84.21 | 99.28 |
| MedGemma-4B | Legacy v4 | 52.39 | 92.64 | 49.82 | 89.24 | 60.23 | 91.47 | 10.61 | 81.17 | 83.33 | 99.10 |
| MedGemma-4B | S-only | 47.74 | 94.63 | 57.38 | 92.91 | 64.06 | 93.37 | 15.56 | 91.25 | 83.87 | 99.46 |
| MedGemma-4B | Contrast 0.50 | 54.38 | 90.42 | 48.41 | 88.80 | 62.52 | 92.68 | 9.53 | 74.79 | 84.54 | 99.10 |
| MedGemma-4B | Binding | 10.64 | 58.86 | 44.11 | 92.91 | 53.30 | 94.77 | 9.36 | 86.23 | 74.07 | 100.00 |
| MedGemma-4B | Hybrid | — | — | — | — | — | — | — | — | — | — |
| MedGemma-4B | Scalar 0.15 | 58.02 | 74.73 | 49.11 | 89.08 | 62.25 | 92.52 | 10.17 | 76.63 | 83.33 | 99.10 |

### Faithfulness and independent audit

FActScore is atomic precision on mapped claims. CoT Flip Rate measures polarity inversion on all eligible text inputs. Both are percentages. Visual ΔP is the difference between decoders in cited minus placebo gold-probability drop on the same fixed inputs, averaged over the two input sources. Each cell compares the row policy with the named reference on jointly eligible, jointly correct cases. Values are percentage points with 95% paired intervals. The blind audit requires a separate final policy lock and authorization.

| Model | Policy | FActScore | CoT Flip Rate | Visual ΔP vs Outcome (pp) | Visual ΔP vs S-only (pp) | Blind Win Rate | Clinical Score (1–5) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B | Outcome | 78.82 | 17.97 | — | — | — | — |
| Qwen3.5-9B | Step label | — | — | — | — | — | — |
| Qwen3.5-9B | Legacy v4 | — | — | — | — | — | — |
| Qwen3.5-9B | S-only | 75.43 | 15.19 | — | — | — | — |
| Qwen3.5-9B | Contrast 0.50 | 86.50 | 51.90 | -0.80 [-1.60, +0.01] | -1.06 [-1.91, -0.22] | — | — |
| Qwen3.5-9B | Binding | — | — | — | — | — | — |
| Qwen3.5-9B | Hybrid | — | — | — | — | — | — |
| Qwen3.5-9B | Scalar 0.15 | — | — | — | — | — | — |
| MedGemma-4B | Outcome | 79.83 | 47.59 | — | — | — | — |
| MedGemma-4B | Step label | — | — | — | — | — | — |
| MedGemma-4B | Legacy v4 | — | — | — | — | — | — |
| MedGemma-4B | S-only | 88.07 | 38.99 | — | — | — | — |
| MedGemma-4B | Contrast 0.50 | 88.14 | 35.70 | -0.85 [-2.53, +0.78] | +0.15 [-2.15, +2.51] | — | — |
| MedGemma-4B | Binding | — | — | — | — | — | — |
| MedGemma-4B | Hybrid | — | — | — | — | — | — |
| MedGemma-4B | Scalar 0.15 | — | — | — | — | — | — |

## Engineering log and audit appendix

## Fixed comparisons · 2026-12-20T07:25:24Z

[Feedback 018](../FEEDBACK/018_phase1_core_priority_pause_t014_dispatch_t017.md) and the [study plan](../TASKS/017_phase1_cfbind_core_method_lock.md) specify six new runs with seed 2027. Earlier clinical results informed the study design. All new comparisons are exploratory. No held-out labels enter training, calibration, hyperparameter selection or stopping. All runs retain the previous training order, frozen SFT reference and frozen editor. No transfer inference or external service is part of this study.

Our working hypothesis is that a direct gradient through both edited inputs changes the decoder response at fixed text. A scalar reward also updates shared model weights through the policy gradient. The earlier crossover intervals alone cannot identify a training mechanism.

Use the existing support cache and the 0.25 information floor on unmatched concepts in the three annotated training sources. Keep Derm1M at 1.0. Reduce a failing training cutoff by 0.125 per attempt to a minimum of zero, refitting only that cell against its frozen counterpart on the original temperature grid. Report any resulting tradeoff with the false-reward threshold. The binding term uses margin 0.50 and squared placebo drift weight 0.50. The intact score is detached.

| Run | Binding weight | Scalar weight | Updates |
| --- | ---: | ---: | ---: |
| q9_cfbind_v1 | 0.15 | 0.0 | 600 |
| mg4_cfbind_v1 | 0.15 | 0.0 | 600 |
| q9_cfbind_hybrid_v1 | 0.15 | 0.1 | 600 |
| mg4_cfbind_hybrid_v1 | 0.15 | 0.1 | 600 |
| q9_cvc_enh_f015_v1 | 0.0 | 0.15 | 600 |
| mg4_cvc_enh_f015_v1 | 0.0 | 0.15 | 600 |

Each run receives seven clinical panels under two fixed prompts, with a separate retry diagnostic. Use 10,000 paired cluster draws, including direct binding versus scalar comparisons. Audit fixed-input visual effects, input sources, inversion, claim precision, calibration drift and template diversity. There is no automatic selection or transfer restart.

The earlier reader receipt is 8b3142861665d06d778649736813587f06d44540de13860c95fcada6dd753ab5. The original 65 manuscript files passed the exact check. All 1,933 previous ledger rows are unchanged at SHA-256 d8a45a948939a4fc8d88b8ea056502c30d55bb062b2d83713b7daa7a35fb1b34.

## Sign train-only calibration and record the false-reward tradeoff · 2026-12-20T07:26:48Z

The two 78,012-query training caches reproduced the strict fits. Only the MedGemma Derm7pt present cell needed a lower cutoff. Its mean supported first credit rose from 0.013937 to 0.265912. The positive-reward rate for contradicted first claims rose from 18.176% to 59.727%, exceeding the earlier 25% limit. This tradeoff follows the prespecified viability rule. It is a training calibration statistic, distinct from a clinical false-positive rate. No other cell changed. [Details](TASK-017_cfbind_core.md).

## Verify six launch configurations and decoder gradients · 2026-12-20T07:28:49Z

The CPU suite passed 120 focused checks, including an independent reconstruction of the binding loss, signed gradient directions, the detached intact score, frozen edits, duplicate weights and zero-pair rank participation. All 600 prompt batches on each backbone match both historical controls. Each run uses 19,200 prompt groups and 153,600 responses. [Details](TASK-017_cfbind_core.md).

## Start q9_cfbind_v1 · 2026-12-20T07:29:21Z

The 70-hour guard registered q9_cfbind_v1 at 2026-12-20T07:29:19.204199+00:00 with registered training source 003fb1209d5004cc7631ce9937c6dbd8a827cd8c. The launch revision is 003fb1209d5004cc7631ce9937c6dbd8a827cd8c. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.15. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f. [Details](TASK-017_cfbind_core.md).

## q9_cfbind_v1 step=3 elapsed=0.054h · 2026-12-20T07:33:14Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 80.99%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,339 tokens. Mean update time was 18.73 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## Register clinical estimates and 32 paired policy contrasts · 2026-12-20T07:34:34Z

Each new policy will be measured on the seven locked clinical panels. Each response is scored at its first answer. We report the raw and structured prompts and the separate structured closed-label retry. Structured first answers are primary on these retrospective panels. The prior [clinical protocol](TASK-013_clinical_protocol.md) defines cluster resampling, handling of invalid responses and stratification. Every signed difference below is left minus right, with a marginal 95% percentile interval from 10,000 paired draws at seed 2027. No contrast changes the deployed model or the final paper tables. The historical policies are internal references. For the two direct contrasts we subtract the new scalar arm from the binding arm, holding the calibration, training seed and ontology rule fixed. [Details](TASK-017_cfbind_core.md).

## q9_cfbind_v1 step=114 elapsed=0.529h · 2026-12-20T08:01:43Z

Verified 114 optimizer updates and 29,184 sampled responses. Mean training accuracy was 77.70%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,732,473 tokens. Mean update time was 15.46 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).


## Register the unified endpoint contract · 2026-12-20T08:04:37Z

[Feedback 020](../FEEDBACK/020_unified_metric_contract.md) fixes the primary columns across both backbones. The shared renderer reconstructs 19 endpoints from ten clinical slices and uses the fixed-input decoder effect on common-correct cases. Secondary metrics remain in the audit records. Training order, model selection rules and the frozen v2 manuscript are unchanged. The audit passed all 17 dedicated tests and 1777 ACL regression tests. Code 6ab3b2334fb21119a1326763589b620623273acd. Contract SHA-256 681529184a7e18b98b9c3289fd7c17d0c4f76e3a855d0e7fb0ee035c24479d44.

## q9_cfbind_v1 step=200 elapsed=0.892h · 2026-12-20T08:23:37Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 78.18%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,043,782 tokens. Mean update time was 15.35 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## Audit eight-card utilization through 2026-12-20T08:29Z · 2026-12-20T08:29:39Z

On all eight cards the latest time-weighted hour spans 48.33–92.42% utilization. The longest sampled interval continuously below 70% on any card was 143.22 s. The lowest complete rolling hour since TASK-017 monitoring began was 47.95%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 27.81 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 47.96 | 47.95 | 48.33 | 142.21 | 89.14 | 48.33 | 48.26 | 150.04 |
| 1 | 48.49 | 48.43 | 48.87 | 143.21 | 89.08 | 48.87 | 49.27 | 150.04 |
| 2 | 48.71 | 48.69 | 49.08 | 143.20 | 89.06 | 49.08 | 49.68 | 150.04 |
| 3 | 48.53 | 48.47 | 48.91 | 143.22 | 89.08 | 48.91 | 48.84 | 150.03 |
| 4 | 90.88 | 90.87 | 91.58 | 104.15 | 89.28 | 91.58 | 90.73 | 170.03 |
| 5 | 91.62 | 91.60 | 92.33 | 75.11 | 88.58 | 92.33 | 92.72 | 100.01 |
| 6 | 91.56 | 91.53 | 92.27 | 105.15 | 88.61 | 92.27 | 91.81 | 170.03 |
| 7 | 91.71 | 91.68 | 92.42 | 109.15 | 88.63 | 92.42 | 91.04 | 170.03 |

The fine series starts at 2026-12-20T07:29:11Z and ends at 2026-12-20T08:29:38Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 1.29 seconds. The combined series used 0 additional device observations. Its largest interval was 1.29 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings strictly inside each interval on the same device. Simultaneous readings at an endpoint are excluded.

No qualifying gaps.

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 87deed182720034a664e56c7a1e68db7de950b4725e3d941526f2aa32b4b7513.

## Server restart and recovery audit · 2026-12-20T08:53:02Z

The new session began at 2026-12-20T08:46:34Z. All eight devices were idle. Four stale guards covered training, clinical scheduling, GPU sampling and A1 collection. The scan found 1,390 guard manifests. Feedback 020 fixes the endpoints. The six-run order, frozen recipes, seed 2027 and 600-step horizon remain unchanged. TASK-014 and TASK-016 remain on hold.

The last complete q9_cfbind_v1 checkpoint was step 200. The CPU audit reproduced the registered snapshot 0e65a862e458fac05289c40c8adb8b86915739bc3e9b6f65fbd632e2f409bdba and audit 7f0b4e6abe4f6f155422257f4907795f8bca3d018dd0b69f95d52c18d52ea013. All four AdamW partitions, RNG archives and pending rank queues passed. The adapter reconstructed from FP32 masters matched bitwise. The local archive retains the pre-restart log through step 291 and 364 rank receipts from steps 201–291. Training will replay these 91 updates starting from the saved queues. Only the recovered trajectory counts. The last pre-restart one-second GPU reading was at 08:46:26 UTC. The restart gap is unobserved. No clinical estimates were added.

## q9_cfbind_v1 step=200 elapsed=0.892h · 2026-12-20T08:53:49Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 78.18%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,043,782 tokens. Mean update time was 15.35 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## Recheck the first resumed updates · 2026-12-20T09:00:57Z

All four policy ranks loaded the saved optimizer and RNG state and verified 256 adapter tensors each. The CPU replay verified 768 responses at steps 201–203, including the five binding statistics and combined objective against the new rank receipts. Their digest is 9cea247078c4855efeca893d0bb051beef6f5bcbb67fb7f0111f4c1c2709f56c. Live logs reached step 207 at 2026-12-20T09:00:47Z. The recovery pointer remains at the last complete checkpoint, step 200. The six-policy schedule and 70-hour guard are active.

The first resumed update reused the four saved queues. Compared with the archived, uncheckpointed step 201, all 256 prompt positions, signed finding scores, correctness, gates and assignments agreed. The same 114 pairs contributed. The recomputed log probabilities differed on 85 responses, binding records on 89 and scalar contrasts on 67. The total loss changed from 0.017178993 to 0.017331190. Exact checkpoint restoration did not produce a bitwise replay of subsequent computation. The cause of this numerical difference has not been isolated. The recovered branch is the only continuing trajectory. No held-out data informed this decision.

Each GPU supplied 60 one-second observations from 2026-12-20T08:59:54.367000+00:00 through 2026-12-20T09:00:53.423000+00:00. Mean utilization by device 0–7 was 51.6, 51.0, 50.7, 51.1, 95.2, 96.5, 96.7, 96.6 percent. The first four devices generate rollouts and the other four update the policy. These short-window readings are separate from the hourly audit. The recovery checks also passed 151 CPU tests on the current code with the staged forensic modules.

## Post-restart training and scheduling audit · 2026-12-20T09:09:44Z

Training receipts for steps 201–231 passed the registered CPU reconstruction on 7,936 responses. The prompt order matched the original schedule. The most recent 20 of these updates averaged 15.373 seconds. The checkpoint pointer remains at step 200 until the next complete save. Receipt digest a1d39337aa6be7d162ff1096d11c8d75bf10729b4b6909d9954b8d8fbf7ab550. The observed numerical differences on the first replayed update are recorded above.

From 2026-12-20T09:01:56+00:00 to 2026-12-20T09:06:56+00:00 each device produced 300–300 readings with no gap of three seconds or more. The time-weighted GPU utilizations were 47.90%, 48.03%, 49.51%, 48.01% for rollout workers and 95.71%, 95.07%, 95.98%, 96.20% for policy ranks. These measurements cover a five-minute window during training.

In a separate copy of the current source with the staged intervention and cross-check programs, the ACL cohort passed 1,854 tests. Each of the other three configurations passed 1,853 and skipped one. An isolated reporting check verified interleaved TASK-017 and TASK-018 ledger updates without writing fixture rows to the live ledger. The clinical scheduler and the conditional forensic stage are supervised. The latter requires all six verified endpoints, all 144 local rows and the paired comparisons. Transfer and replication remain deferred.

## q9_cfbind_v1 step=294 elapsed=1.377h · 2026-12-20T09:23:40Z

Verified 294 optimizer updates and 75,264 sampled responses. Mean training accuracy was 78.49%, with 3 invalid traces and 0 at the token limit. The ranks generated 4,491,628 tokens. Mean update time was 15.74 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## q9_cfbind_v1 step=400 elapsed=1.829h · 2026-12-20T09:50:43Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 79.12%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,131,998 tokens. Mean update time was 15.64 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## q9_cfbind_v1 step=512 elapsed=2.303h · 2026-12-20T10:19:12Z

Verified 512 optimizer updates and 131,072 sampled responses. Mean training accuracy was 79.72%, with 7 invalid traces and 0 at the token limit. The ranks generated 7,856,949 tokens. Mean update time was 15.54 seconds. Highest policy allocation was 42.62 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## q9_cfbind_v1 step=600 elapsed=2.673h · 2026-12-20T10:41:25Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 80.16%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,211,889 tokens. Mean update time was 15.48 seconds. Highest policy allocation was 42.62 GiB. Status COMPLETED. [Details](TASK-017_cfbind_core.md).

## Start q9_cfbind_v1 clinical evaluation · 2026-12-20T10:41:44Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-017_cfbind_core.md).

## Start mg4_cfbind_v1 · 2026-12-20T10:55:13Z

The 70-hour guard registered mg4_cfbind_v1 at 2026-12-20T10:55:11.047914+00:00 with registered training source 003fb1209d5004cc7631ce9937c6dbd8a827cd8c. The launch revision is 85bf97fc35f466802b8989e6f84d470d715b262d. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.15. Reader support. The paired intervention flag is True. The training recipe is cd782a93824ed3ab2d91f7723201f23e8688dc0014c983b6a868c77e868b08c6. [Details](TASK-017_cfbind_core.md).

## Verify first answers for q9_cfbind_v1 · 2026-12-20T10:55:27Z

Qwen3.5-9B with CausalDDx-Binding-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,060 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-017_cfbind_core.md).

## Pair clinical outcomes for q9_cfbind_v1 · 2026-12-20T10:56:36Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 9455714d00ea335e6278665b884bae4570db757758a6559dffbf0d00c8121951. [Details](TASK-017_cfbind_core.md).

## mg4_cfbind_v1 step=3 elapsed=0.066h · 2026-12-20T10:59:59Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.43%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,616 tokens. Mean update time was 20.24 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## mg4_cfbind_v1 step=101 elapsed=0.544h · 2026-12-20T11:28:41Z

Verified 101 optimizer updates and 25,856 sampled responses. Mean training accuracy was 73.14%, with 2 invalid traces and 0 at the token limit. The ranks generated 1,571,372 tokens. Mean update time was 17.59 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## mg4_cfbind_v1 step=199 elapsed=1.020h · 2026-12-20T11:57:17Z

Verified 199 optimizer updates and 50,944 sampled responses. Mean training accuracy was 73.50%, with 3 invalid traces and 0 at the token limit. The ranks generated 3,105,801 tokens. Mean update time was 17.53 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## mg4_cfbind_v1 step=200 elapsed=1.026h · 2026-12-20T11:58:00Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 73.49%, with 3 invalid traces and 0 at the token limit. The ranks generated 3,121,037 tokens. Mean update time was 17.53 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## mg4_cfbind_v1 step=299 elapsed=1.500h · 2026-12-20T12:26:03Z

Verified 299 optimizer updates and 76,544 sampled responses. Mean training accuracy was 73.25%, with 3 invalid traces and 0 at the token limit. The ranks generated 4,680,002 tokens. Mean update time was 17.42 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## mg4_cfbind_v1 step=398 elapsed=1.975h · 2026-12-20T12:54:35Z

Verified 398 optimizer updates and 101,888 sampled responses. Mean training accuracy was 73.20%, with 9 invalid traces and 0 at the token limit. The ranks generated 6,233,838 tokens. Mean update time was 17.38 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## mg4_cfbind_v1 step=400 elapsed=1.984h · 2026-12-20T12:55:19Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 73.18%, with 9 invalid traces and 0 at the token limit. The ranks generated 6,265,515 tokens. Mean update time was 17.37 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## mg4_cfbind_v1 step=499 elapsed=2.458h · 2026-12-20T13:23:38Z

Verified 499 optimizer updates and 127,744 sampled responses. Mean training accuracy was 72.87%, with 13 invalid traces and 1 at the token limit. The ranks generated 7,820,244 tokens. Mean update time was 17.34 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## mg4_cfbind_v1 step=600 elapsed=2.934h · 2026-12-20T13:52:11Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 72.45%, with 20 invalid traces and 1 at the token limit. The ranks generated 9,410,087 tokens. Mean update time was 17.27 seconds. Highest policy allocation was 32.40 GiB. Status COMPLETED. [Details](TASK-017_cfbind_core.md).

## Start mg4_cfbind_v1 clinical evaluation · 2026-12-20T13:52:30Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-017_cfbind_core.md).

## Start q9_cfbind_hybrid_v1 · 2026-12-20T14:07:39Z

The 70-hour guard registered q9_cfbind_hybrid_v1 at 2026-12-20T14:07:37.250693+00:00 with registered training source 003fb1209d5004cc7631ce9937c6dbd8a827cd8c. The launch revision is 85bf97fc35f466802b8989e6f84d470d715b262d. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.1 and binding coefficient 0.15. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f. [Details](TASK-017_cfbind_core.md).

## Verify first answers for mg4_cfbind_v1 · 2026-12-20T14:07:54Z

MedGemma-4B with CausalDDx-Binding-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 6,763 invalid responses and the structured prompt yielded 1,776. The structured first-answer invalid rate reached 1% on Derm7pt checklist, SkinCon, IU-Xray. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-017_cfbind_core.md).

## Pair clinical outcomes for mg4_cfbind_v1 · 2026-12-20T14:09:05Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 c4dceac9e34052187bdafc8e78f3e1959dbc00821a75edcad78184370fcba49c. [Details](TASK-017_cfbind_core.md).

## q9_cfbind_hybrid_v1 step=3 elapsed=0.075h · 2026-12-20T14:12:48Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.12%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,443 tokens. Mean update time was 18.67 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## q9_cfbind_hybrid_v1 step=115 elapsed=0.548h · 2026-12-20T14:41:12Z

Verified 115 optimizer updates and 29,440 sampled responses. Mean training accuracy was 77.79%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,747,557 tokens. Mean update time was 15.30 seconds. Highest policy allocation was 42.22 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## q9_cfbind_hybrid_v1 step=200 elapsed=0.897h · 2026-12-20T15:02:07Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 78.30%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,050,144 tokens. Mean update time was 15.06 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## q9_cfbind_hybrid_v1 step=319 elapsed=1.370h · 2026-12-20T15:30:30Z

Verified 319 optimizer updates and 81,664 sampled responses. Mean training accuracy was 78.93%, with 3 invalid traces and 0 at the token limit. The ranks generated 4,899,648 tokens. Mean update time was 14.78 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## q9_cfbind_hybrid_v1 step=400 elapsed=1.688h · 2026-12-20T15:49:37Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 79.03%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,161,275 tokens. Mean update time was 14.64 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## q9_cfbind_hybrid_v1 step=523 elapsed=2.162h · 2026-12-21T04:38:43Z

Verified 523 optimizer updates and 133,888 sampled responses. Mean training accuracy was 78.91%, with 8 invalid traces and 0 at the token limit. The ranks generated 8,072,516 tokens. Mean update time was 14.46 seconds. Highest policy allocation was 42.62 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## q9_cfbind_hybrid_v1 step=600 elapsed=2.463h · 2026-12-21T04:38:51Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 79.11%, with 8 invalid traces and 0 at the token limit. The ranks generated 9,264,172 tokens. Mean update time was 14.41 seconds. Highest policy allocation was 42.62 GiB. Status COMPLETED. [Details](TASK-017_cfbind_core.md).

## Restart after local completion of q9_cfbind_hybrid_v1 · 2026-12-21T04:38:59Z

The remote log stopped at 400 when the feedback changed. The local guard finished all 600 steps on 20 December at 16:35 UTC. Both subsequent checkpoints passed CPU inspection, including four Adam partitions, RNG, pending queues where applicable and adapter reconstruction. No update will be replayed. Scanned 1436 manifests and 63 snapshot trees. All eight cards were idle at inspection. There is no utilization estimate for the restart gap.

The detached supervisor will evaluate the Qwen hybrid, then launch the two scalar controls. mg4_cfbind_hybrid_v1 is SKIPPED (Controller stop-loss FEEDBACK/021). The five-run audit precedes TASK-019. TASK-014, TASK-016 Part B and A2 remain held. A4 has 111 paid receipts omitted from the previous relay. The signed ledger shows CNY 52.76500216 settled plus CNY 26.62400000 reserved. No primary estimate is available yet.

## Start q9_cfbind_hybrid_v1 clinical evaluation · 2026-12-21T04:39:15Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-017_cfbind_core.md).

## Runtime checkpoint · 2026-12-21T04:45:21Z

Active job d7_clinical_q9_cfbind_hybrid_v1, last verified step 600. Supervisor {'pid': 2221, 'alive': True}, idle guard PID 7827 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 357.5 | 39.04 | 112.2 |
| 1 | 357.4 | 38.56 | 112.1 |
| 2 | 357.4 | 39.12 | 109.1 |
| 3 | 357.4 | 39.29 | 111.1 |
| 4 | 357.4 | 39.65 | 111.1 |
| 5 | 357.4 | 37.94 | 111.1 |
| 6 | 357.4 | 39.13 | 111.1 |
| 7 | 357.4 | 39.34 | 111.1 |

A4 admitted 749/6,419 unique requests including unsettled calls. API process {'pid': 5026, 'alive': True}. Ledger through 2026-12-21T12:45:21.184235+08:00 has 13,087 settlements across modules, CNY 55.95382072 settled and CNY 43.66336000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results.

## Verify first answers for q9_cfbind_hybrid_v1 · 2026-12-21T04:54:41Z

Qwen3.5-9B with CausalDDx-Binding-Hybrid-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,225 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-017_cfbind_core.md).

## Start q9_cvc_enh_f015_v1 · 2026-12-21T04:55:03Z

The 70-hour guard registered q9_cvc_enh_f015_v1 at 2026-12-21T04:55:01.178570+00:00 with registered training source 003fb1209d5004cc7631ce9937c6dbd8a827cd8c. The launch revision is 0bc3b13ef0e6eb8b4723bf72738f997b692e1a9f. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.15 and binding coefficient 0.0. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f. [Details](TASK-017_cfbind_core.md).

## Pair clinical outcomes for q9_cfbind_hybrid_v1 · 2026-12-21T04:55:51Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 9da53d8f3f26e5f0af871998b1afadd6544148b3cf50c879e4772677df28521e. [Details](TASK-017_cfbind_core.md).

## Start q9_cvc_enh_f015_v1 · 2026-12-21T05:02:04Z

The 70-hour guard registered q9_cvc_enh_f015_v1 at 2026-12-21T05:02:02.575585+00:00 with registered training source 003fb1209d5004cc7631ce9937c6dbd8a827cd8c. The launch revision is 000fc360e9cd2eb0b715d0ffadc8cbe3946b940a. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.15 and binding coefficient 0.0. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f. [Details](TASK-017_cfbind_core.md).

## q9_cvc_enh_f015_v1 step=3 elapsed=0.070h · 2026-12-21T05:06:59Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.12%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,362 tokens. Mean update time was 12.92 seconds. Highest policy allocation was 41.83 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## Runtime checkpoint · 2026-12-21T05:08:07Z

Active job q9_cvc_enh_f015_v1, last verified step 3. Supervisor {'pid': 2221, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 1723.6 | 46.79 | 245.4 |
| 1 | 1723.6 | 47.43 | 244.4 |
| 2 | 1723.6 | 47.9 | 234.4 |
| 3 | 1723.6 | 47.72 | 235.4 |
| 4 | 1723.6 | 46.34 | 216.3 |
| 5 | 1723.6 | 46.82 | 208.3 |
| 6 | 1723.6 | 47.4 | 212.3 |
| 7 | 1723.6 | 46.58 | 217.3 |

A4 admitted 3,631/6,419 unique requests including unsettled calls. API process {'pid': 11139, 'alive': True}. Ledger through 2026-12-21T13:08:07.646740+08:00 has 15,970 settlements across modules, CNY 70.90481660 settled and CNY 42.59840000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 12. Only audited snapshots are eligible for resume.

## Verify the scalar restart and stage the matched follow-up · 2026-12-21T05:09:59Z

The first Qwen scalar attempt stopped before its first durable snapshot. Rank 0 reported a split-reference mean absolute gap of 0.0010991773 at the second update. The prior one-step log remains archived locally and contributes no results. The supervisor retried the same seed, recipe, launch command and thresholds. At step 2 the maximum and worst-rank mean reference differences were both zero. All four independent reader replays had zero discrepancy. The verified step 3 checkpoint contains four optimizer partitions, four RNG archives and four pending queues.

The detached job sequence under /225045038/.causalddx-local/dec21 continues with the scalar controls, then TASK-017 Part C. The main supervisor, idle monitor, sampler, API worker and reporting loop have separate 70-hour guards. The prior Qwen hybrid already has 78,302 verified first answers. The MedGemma hybrid stays cancelled. A4 has admitted 3,873 unique requests so far. The authenticated ledger shows no peak admissions. A2 remains held.

The server has staged revision 60d1201a00c0637f400e714d6fe42c734674bdb6 separately for TASK-019. Its local preflight checked the four fixed training streams, 18 clinical contrasts and 9,480 visual slots with an isolated state fixture. The TASK-017 preflight checked the historical seals and 11,455 visual slots. Both reports will include absent injection, present erasure and separate discordant signs. The dispatcher requires completion of the five-run clinical and forensic checks before it publishes the staged code and starts the descriptive split-specific counts. No TASK-019 result is claimed. It checks for controller changes before each stage. A new feedback digest requires review. After Part B, only monitoring, idle checks and polling continue.

## Reconcile ongoing training and the completed external reference · 2026-12-21T05:32:30Z

The controller and executor repositories were synchronized. The live server still has the original session start 2026-12-21T04:29:17Z. Its deadline is unchanged. The detached pipeline advanced beyond step 26 without a new interactive turn. At 2026-12-21T05:32:22Z the training log had 164 updates. The latest verified restore point was step 3. Do not restart a healthy worker from this earlier snapshot. The next scheduled full save is at 200.

The scan covered 1,469 guard manifests and 64 snapshot trees. The latest adapter and signed CPU receipt matched for every started TASK-017 arm. Two old monitor manifests labelled RUNNING predate this server session. The current supervisor, GPU sampler, idle monitor and reporting loop run in independent sessions. Per-card means over the latest 600 one-second samples ranged from 76.16% to 95.92%. The sample covers ongoing training.

A4 closed cleanly with 6,419 admissions and ten verified rows in the shared ledger. The audit covered 39,151 questions. No A4 reservations remain. A4 settled CNY 26.25138828. Cumulative settlements were CNY 78.45457344 with CNY 26.62400000 reserved. No peak requests. A2 is locked. A5 awaits both study audits and training-only candidate identification. The MedGemma hybrid remains cancelled. The supervisor will continue with the two scalar runs, the polarity analysis and TASK-019.

## q9_cvc_enh_f015_v1 step=181 elapsed=0.543h · 2026-12-21T05:35:21Z

Verified 181 optimizer updates and 46,336 sampled responses. Mean training accuracy was 81.10%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,765,943 tokens. Mean update time was 9.61 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## q9_cvc_enh_f015_v1 step=200 elapsed=0.591h · 2026-12-21T05:38:17Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 81.33%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,058,860 tokens. Mean update time was 9.56 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## Runtime checkpoint · 2026-12-21T05:40:53Z

Active job q9_cvc_enh_f015_v1, last verified step 200. Supervisor {'pid': 2221, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.2 | 64.22 | 245.4 |
| 1 | 3599.2 | 65.11 | 244.4 |
| 2 | 3599.2 | 65.63 | 234.4 |
| 3 | 3599.2 | 64.97 | 235.4 |
| 4 | 3599.2 | 73.63 | 216.3 |
| 5 | 3599.2 | 75.06 | 208.3 |
| 6 | 3599.2 | 74.95 | 212.3 |
| 7 | 3599.2 | 74.71 | 217.3 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. A4 completed and its ten audited rows are already in the ledger. Ledger through 2026-12-21T13:21:11.536290+08:00 has 18,773 settlements across modules, CNY 78.45457344 settled and CNY 26.62400000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 220. Only audited snapshots are eligible for resume.

## q9_cvc_enh_f015_v1 step=390 elapsed=1.065h · 2026-12-21T06:06:48Z

Verified 390 optimizer updates and 99,840 sampled responses. Mean training accuracy was 82.20%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,009,326 tokens. Mean update time was 9.28 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## q9_cvc_enh_f015_v1 step=400 elapsed=1.090h · 2026-12-21T06:08:12Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 82.21%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,161,914 tokens. Mean update time was 9.26 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## Runtime checkpoint · 2026-12-21T06:11:13Z

Active job q9_cvc_enh_f015_v1, last verified step 400. Supervisor {'pid': 2221, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.4 | 76.61 | 5.1 |
| 1 | 3599.4 | 78.77 | 4.1 |
| 2 | 3599.4 | 78.55 | 5.0 |
| 3 | 3599.4 | 77.81 | 4.0 |
| 4 | 3599.4 | 94.18 | 2.0 |
| 5 | 3599.4 | 96.03 | 2.0 |
| 6 | 3599.4 | 95.6 | 2.0 |
| 7 | 3599.4 | 96.08 | 2.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. A4 completed and its ten audited rows are already in the ledger. Ledger through 2026-12-21T13:21:11.536290+08:00 has 18,773 settlements across modules, CNY 78.45457344 settled and CNY 26.62400000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 423. Only audited snapshots are eligible for resume.

## q9_cvc_enh_f015_v1 step=594 elapsed=1.564h · 2026-12-21T06:36:42Z

Verified 594 optimizer updates and 152,064 sampled responses. Mean training accuracy was 82.83%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,128,395 tokens. Mean update time was 9.11 seconds. Highest policy allocation was 42.61 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## q9_cvc_enh_f015_v1 step=600 elapsed=1.578h · 2026-12-21T06:37:33Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 82.86%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,219,094 tokens. Mean update time was 9.10 seconds. Highest policy allocation was 42.61 GiB. Status COMPLETED. [Details](TASK-017_cfbind_core.md).

## Start q9_cvc_enh_f015_v1 clinical evaluation · 2026-12-21T06:37:51Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-017_cfbind_core.md).

## Runtime checkpoint · 2026-12-21T06:41:34Z

Active job d7_clinical_q9_cvc_enh_f015_v1, last verified step 600. Supervisor {'pid': 2221, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.1 | 73.66 | 160.6 |
| 1 | 3599.1 | 76.4 | 129.1 |
| 2 | 3599.1 | 76.31 | 145.1 |
| 3 | 3599.1 | 75.2 | 159.6 |
| 4 | 3599.1 | 90.38 | 149.1 |
| 5 | 3599.1 | 91.82 | 147.1 |
| 6 | 3599.1 | 91.65 | 131.1 |
| 7 | 3599.1 | 92.01 | 145.1 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. A4 completed and its ten audited rows are already in the ledger. Ledger through 2026-12-21T13:21:11.536290+08:00 has 18,773 settlements across modules, CNY 78.45457344 settled and CNY 26.62400000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results.

## Verify first answers for q9_cvc_enh_f015_v1 · 2026-12-21T06:51:11Z

Qwen3.5-9B with CausalDDx-Scalar-015-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,161 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-017_cfbind_core.md).

## Start mg4_cvc_enh_f015_v1 · 2026-12-21T06:51:33Z

The 70-hour guard registered mg4_cvc_enh_f015_v1 at 2026-12-21T06:51:31.223508+00:00 with registered training source 003fb1209d5004cc7631ce9937c6dbd8a827cd8c. The launch revision is 000fc360e9cd2eb0b715d0ffadc8cbe3946b940a. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.15 and binding coefficient 0.0. Reader support. The paired intervention flag is True. The training recipe is cd782a93824ed3ab2d91f7723201f23e8688dc0014c983b6a868c77e868b08c6. [Details](TASK-017_cfbind_core.md).

## Pair clinical outcomes for q9_cvc_enh_f015_v1 · 2026-12-21T06:52:28Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 2e9e8dc68d287e944d602ad966ebe1c5eae668a0fee1b9502423dee209a8ba2a. [Details](TASK-017_cfbind_core.md).

## mg4_cvc_enh_f015_v1 step=3 elapsed=0.081h · 2026-12-21T06:57:15Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.04%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,558 tokens. Mean update time was 12.21 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## Runtime checkpoint · 2026-12-21T07:11:55Z

Active job mg4_cvc_enh_f015_v1, last verified step 3. Supervisor {'pid': 2221, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.3 | 65.6 | 232.2 |
| 1 | 3599.3 | 66.83 | 247.3 |
| 2 | 3599.3 | 67.7 | 249.3 |
| 3 | 3599.3 | 66.69 | 225.3 |
| 4 | 3599.3 | 80.46 | 319.4 |
| 5 | 3599.3 | 81.49 | 188.2 |
| 6 | 3599.3 | 81.44 | 185.2 |
| 7 | 3599.3 | 81.37 | 327.4 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. A4 completed and its ten audited rows are already in the ledger. Ledger through 2026-12-21T13:21:11.536290+08:00 has 18,773 settlements across modules, CNY 78.45457344 settled and CNY 26.62400000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 97. Only audited snapshots are eligible for resume.

## mg4_cvc_enh_f015_v1 step=180 elapsed=0.556h · 2026-12-21T07:25:46Z

Verified 180 optimizer updates and 46,080 sampled responses. Mean training accuracy was 76.10%, with 2 invalid traces and 0 at the token limit. The ranks generated 2,838,249 tokens. Mean update time was 9.69 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## mg4_cvc_enh_f015_v1 step=200 elapsed=0.610h · 2026-12-21T07:28:58Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.27%, with 2 invalid traces and 0 at the token limit. The ranks generated 3,156,486 tokens. Mean update time was 9.68 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## Runtime checkpoint · 2026-12-21T07:42:16Z

Active job mg4_cvc_enh_f015_v1, last verified step 200. Supervisor {'pid': 2221, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.0 | 58.59 | 232.2 |
| 1 | 3599.0 | 59.82 | 247.3 |
| 2 | 3599.0 | 60.23 | 249.3 |
| 3 | 3599.0 | 59.64 | 225.3 |
| 4 | 3599.0 | 81.23 | 319.4 |
| 5 | 3599.0 | 82.1 | 188.2 |
| 6 | 3599.0 | 82.31 | 185.2 |
| 7 | 3599.0 | 82.3 | 327.4 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. A4 completed and its ten audited rows are already in the ledger. Ledger through 2026-12-21T13:21:11.536290+08:00 has 18,773 settlements across modules, CNY 78.45457344 settled and CNY 26.62400000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 285. Only audited snapshots are eligible for resume.

## mg4_cvc_enh_f015_v1 step=376 elapsed=1.085h · 2026-12-21T07:57:33Z

Verified 376 optimizer updates and 96,256 sampled responses. Mean training accuracy was 77.31%, with 2 invalid traces and 0 at the token limit. The ranks generated 5,985,544 tokens. Mean update time was 9.69 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## mg4_cvc_enh_f015_v1 step=400 elapsed=1.149h · 2026-12-21T08:01:23Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.46%, with 2 invalid traces and 0 at the token limit. The ranks generated 6,367,015 tokens. Mean update time was 9.68 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## Runtime checkpoint · 2026-12-21T08:12:37Z

Active job mg4_cvc_enh_f015_v1, last verified step 400. Supervisor {'pid': 2221, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.7 | 57.08 | 8.0 |
| 1 | 3599.7 | 59.4 | 7.0 |
| 2 | 3599.7 | 59.73 | 7.0 |
| 3 | 3599.7 | 58.52 | 8.0 |
| 4 | 3599.7 | 87.96 | 6.0 |
| 5 | 3599.7 | 89.42 | 5.0 |
| 6 | 3599.7 | 89.16 | 5.0 |
| 7 | 3599.7 | 89.28 | 4.0 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. A4 completed and its ten audited rows are already in the ledger. Ledger through 2026-12-21T13:21:11.536290+08:00 has 18,773 settlements across modules, CNY 78.45457344 settled and CNY 26.62400000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results. Live training log through step 474. Only audited snapshots are eligible for resume.

## mg4_cvc_enh_f015_v1 step=581 elapsed=1.623h · 2026-12-21T08:29:53Z

Verified 581 optimizer updates and 148,736 sampled responses. Mean training accuracy was 78.14%, with 2 invalid traces and 0 at the token limit. The ranks generated 9,254,035 tokens. Mean update time was 9.59 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## mg4_cvc_enh_f015_v1 step=600 elapsed=1.674h · 2026-12-21T08:32:54Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.29%, with 2 invalid traces and 0 at the token limit. The ranks generated 9,557,506 tokens. Mean update time was 9.59 seconds. Highest policy allocation was 32.65 GiB. Status COMPLETED. [Details](TASK-017_cfbind_core.md).

## Start mg4_cvc_enh_f015_v1 clinical evaluation · 2026-12-21T08:33:13Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-017_cfbind_core.md).

## Runtime checkpoint · 2026-12-21T08:42:58Z

Active job d7_clinical_mg4_cvc_enh_f015_v1, last verified step 600. Supervisor {'pid': 2221, 'alive': True}, idle guard PID 22760 (dormant), sampler {'pid': 3810, 'alive': True}. The guard polls every 15 seconds and yields to the real-job lock. The requested idle target is 50–70%. Keepalive periods are logged in outputs/d7_dec21_idle*.log and are excluded from claims of experimental throughput.

One-second hardware observations over up to one hour ending at this checkpoint include startup and idle periods. Gaps over three seconds are excluded. Short windows do not certify the hour target.

| Device | Covered s | Mean utilization % | Longest continuous <70% in s |
| --- | ---: | ---: | ---: |
| 0 | 3599.4 | 56.65 | 125.1 |
| 1 | 3599.4 | 58.68 | 129.3 |
| 2 | 3599.4 | 59.42 | 129.3 |
| 3 | 3599.4 | 58.17 | 124.1 |
| 4 | 3599.4 | 82.01 | 126.1 |
| 5 | 3599.4 | 83.53 | 125.1 |
| 6 | 3599.4 | 83.2 | 126.1 |
| 7 | 3599.4 | 83.1 | 126.1 |

A4 admitted 6,419/6,419 unique requests including unsettled calls. A4 completed and its ten audited rows are already in the ledger. Ledger through 2026-12-21T13:21:11.536290+08:00 has 18,773 settlements across modules, CNY 78.45457344 settled and CNY 26.62400000 reserved. No peak admissions. A2 remains held. No clinical rows are inferred from partial results.

## Verify first answers for mg4_cvc_enh_f015_v1 · 2026-12-21T08:48:04Z

MedGemma-4B with CausalDDx-Scalar-015-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 871 invalid responses and the structured prompt yielded 1. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-017_cfbind_core.md).

## Pair clinical outcomes for mg4_cvc_enh_f015_v1 · 2026-12-21T08:49:18Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 476489b863b1f0f5d4d104cfcd3411fde752ebc2747fe949355786d7c8016c68. [Details](TASK-017_cfbind_core.md).

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-21T08:49:39Z

For each family, compare each completed binding, hybrid or scalar decoder with the support-only decoder and separately with the outcome-only decoder. Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. Existing support-only and outcome-only measurements retain their original file hashes. This retrospective protocol uses only the frozen two-backbone clinical cohort. There is no model selection. [Details](TASK-017_cfbind_core.md).

## Bind nine policies to the first structured diagnosis responses · 2026-12-21T08:50:09Z

The five new, two support-only and two outcome-only policies share identical questions within each family. The frozen extraction covers 3,555 case traces. Each reference mapping agrees with the historical assignment. [Details](TASK-017_cfbind_core.md).

## Seal the pure text inversion measurements · 2026-12-21T08:54:08Z

The five new policies returned 1,975 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers. [Details](TASK-017_cfbind_core.md).

## Seal the own visual intervention measurements · 2026-12-21T08:57:27Z

The five new policies returned 1,975 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers. [Details](TASK-017_cfbind_core.md).

## Seal the full visual crossover before scoring · 2026-12-21T09:10:13Z

The eight ranks returned all 232 shards. Of 11,455 assigned slots, 11,455 admit interventions. The same edited tensor hashes were verified before and after each decoder change. The unit of inference is the lesion. Multiple decoder responses to the same case do not count as independent samples. [Details](TASK-017_cfbind_core.md).
