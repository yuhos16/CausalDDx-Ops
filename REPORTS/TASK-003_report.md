# TASK-003 · Stage 1 alignment and independent probe audit

**Derm7pt follow-up** · The [authorized release](TASK-001_derm7pt.md) arrived after the original training cohorts were locked. Historic references to unavailable data describe those runs. The additional evaluation is reported separately.

## Final audit on the available data

All three models completed the 50-step checkpoint and restart, 2,235 optimizer updates, and independent eight-rank validation replay on 515 cases. Each audit tested 31,008 individual edits across 646 SkinCon images and 12,574 positive VGMED queries. The thresholds use the original point estimates. Completion records the measurements, including failures.

| Backbone | Seen flip % | Held-out flip % | Pooled preservation % | Joint success % | Thresholds |
|---|---:|---:|---:|---:|---|
| Qwen3.5-9B | 0.00 | 0.00 | 100.00 | 0.00 | FAIL |
| Qwen3.5-4B | 0.00 | 0.00 | 100.00 | 0.00 | FAIL |
| MedGemma-4B | 0.00 | 0.00 | 100.00 | 0.00 | FAIL |

| Backbone | Unchanged edits | Changed tokens / valid | Changed coordinates / total | Mean gate | Max gate |
|---|---:|---:|---:|---:|---:|
| Qwen3.5-9B | 30,864 / 31,008 | 144 / 5,308,848 | 144 / 21,745,041,408 | 1.264e-23 | 1.166e-22 |
| Qwen3.5-4B | 30,179 / 31,008 | 921 / 5,308,848 | 921 / 13,590,650,880 | 1.205e-10 | 7.567e-10 |
| MedGemma-4B | 2,004 / 31,008 | 42,204 / 7,938,048 | 101,977,295 / 20,321,402,880 | 0.004996 | 1 |

Preservation includes edits that change no visual features. A high preservation score alone cannot demonstrate selective editing. In the identity case, the two equally weighted hinge losses add to 0.3 when the score is within the margin. Their sum can stay flat even if neither edit direction works.

0 of 3 backbones cleared both thresholds of greater than 80% seen target flips and greater than 92% pooled co-occurring preservation. The current references do not meet the requested gate. Review the directional rates and probe discrimination before any Stage 2 use.

Joint success counts an eligible change to the target with every other originally detected positive retained. It conditions on a correct target and at least one detected positive peer. The detailed tables separate erasure and injection, supported denominators, per-concept transfer, uncertainty, and changes relative to controls.

| Backbone | Pointing % | Center % | Mean IoU % | Full frame % |
|---|---:|---:|---:|---:|
| Qwen3.5-9B | 22.32 | 19.80 | 4.89 | 4.80 |
| Qwen3.5-4B | 1.40 | 19.80 | 4.80 | 4.80 |
| MedGemma-4B | 0.41 | 19.80 | 0.02 | 4.80 |

### Results after excluding potential image matches

The restricted analysis retains 28,896 edits on 602 SkinCon images and 12,571 VGMED queries per backbone. Interpret this analysis alongside the original gate. The screening method can flag shared graphics or miss related images. Patient-level independence cannot be established from these files. We used the final fixed step, with no selection by validation scores. The 515 validation cases include 17 potential matches.

| Backbone | Seen flip % | Held-out flip % | Preservation % | Joint success % | Pointing % | IoU % | Thresholds |
|---|---:|---:|---:|---:|---:|---:|---|
| Qwen3.5-9B | 0.00 | 0.00 | 100.00 | 0.00 | 22.31 | 4.89 | FAIL |
| Qwen3.5-4B | 0.00 | 0.00 | 100.00 | 0.00 | 1.40 | 4.80 | FAIL |
| MedGemma-4B | 0.00 | 0.00 | 100.00 | 0.00 | 0.41 | 0.02 | FAIL |

### Training and replay

| Backbone | Operator parameters | Validation SFT | Validation total | Replay max abs. error | Train hours |
|---|---:|---:|---:|---:|---:|
| Qwen3.5-9B | 218,182,657 | 0.071494 | 0.369891 | 0 | 1.013 |
| Qwen3.5-4B | 85,246,081 | 0.071543 | 0.369993 | 0 | 1.448 |
| MedGemma-4B | 85,246,081 | 0.073282 | 0.128466 | 0 | 1.526 |

Validation SFT weights by supervised tokens. Total uses the case-weighted mean of the joint objective across validation batches. Hours cover training, validation and earlier checkpoint saves across both launches. The per-backbone sections include the complete component trajectories and frozen reference hashes.

Derm7pt still requires separate access. SkinCon groups use image content because patient identifiers are unavailable. VGMED supplies no independently verified negative regions, so the negative localization scores remain unavailable. The controller can review the three frozen references and the gate results before dispatching further training.

Local intervention figure files are in `/225045038/CausalDDx/outputs/figures/stage1_probes*`. The adjacent `stage1_gates` figure compares the first 50 training steps with the validation gate outputs. Reproduce them with `python scripts/plot_diagnostics.py operators restricted gates`. See the [runbook](https://github.com/yuhos16/CausalDDx/blob/main/docs/STAGE1_EXECUTION.md) and [leaderboard](../METRICS/leaderboard.csv).

### Final validation comparison

The following results are for the 38 seen validation findings. The internal score and the independent linear probe both had to agree with the original label. A joint flip requires both to switch on the same target. Counting only an internal flip could overstate transfer to the external probe.

| Model | Direction | Both initially correct / total | Internal flips | Probe flips | Joint flips |
|---|---|---:|---:|---:|---:|
| Qwen3.5-9B | Erase | 418 / 872 | 0 | 0 | 0 |
| Qwen3.5-9B | Inject | 3,193 / 11,402 | 0 | 0 | 0 |
| Qwen3.5-4B | Erase | 489 / 872 | 0 | 0 | 0 |
| Qwen3.5-4B | Inject | 831 / 11,402 | 0 | 0 | 0 |
| MedGemma-4B | Erase | 0 / 872 | 0 | 0 | 0 |
| MedGemma-4B | Inject | 10,987 / 11,402 | 10,955 | 0 | 0 |

MedGemma correctly signed 11,396 of 11,402 absent targets but none of the 872 present targets before editing. This leaves no eligible erasures for the matched analysis. On eligible injections its internal score changed sign 10,955 times out of 10,987, with zero independent flips. The margin objective alone gives a misleading impression of transfer. Preserve the negative results and review the loss and edit mechanism before using these references for a causal reward.


### Sensitivity to tied attention peaks

This exploratory check followed the Qwen3.5-4B result. We verified the primary scores against the original saved maps. The first peak is the primary row-major choice. The equal-peaks column gives the expected hit rate when choosing uniformly among cells with the exact maximum. The grid column uses all cells. The difference is equal peaks minus first peak in percentage points with 10,000 paired image resamples. The all-cells column counts maps where every cell reached half the maximum. The full-box column counts maps whose half-peak bounding rectangle spanned the image. Full rectangles may include gaps. None of these controls changes the primary metric.

| Cohort | Model | Tied / total | All cells | Full box | First peak % | Equal peaks % | Grid % | Difference [95% interval] |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Full | Qwen3.5-9B | 1,977 / 12,574 | 10,909 | 12,243 | 22.32 | 21.81 | 4.86 | -0.52 [-0.72, -0.32] |
| Restricted | Qwen3.5-9B | 1,976 / 12,571 | 10,906 | 12,240 | 22.31 | 21.80 | 4.86 | -0.52 [-0.72, -0.32] |
| Full | Qwen3.5-4B | 10,285 / 12,574 | 12,574 | 12,574 | 1.40 | 1.18 | 4.86 | -0.22 [-0.40, -0.05] |
| Restricted | Qwen3.5-4B | 10,284 / 12,571 | 12,571 | 12,571 | 1.40 | 1.18 | 4.86 | -0.22 [-0.40, -0.05] |
| Full | MedGemma-4B | 2 / 12,574 | 0 | 0 | 0.41 | 0.41 | 4.83 | +0.00 [+0.00, +0.00] |
| Restricted | MedGemma-4B | 2 / 12,571 | 0 | 0 | 0.41 | 0.41 | 4.82 | +0.00 [+0.00, +0.00] |

All 12,574 original Qwen3.5-4B maps produced a full-frame box at the fixed threshold. There were exact ties for the maximum on 10,285 maps. Averaging over tied maxima did not recover the center baseline. Qwen3.5-9B exceeded the center control on the original sample, but 12,243 of its boxes still covered the entire image. Box IoU and pointing answer different questions here.


## Opening handoff · 2026-12-15T12:17:00Z

The completed [matched controls](TASK-002_report.md) use the same 47,651 training rows and 515 validation rows. Train the operator and language adapter jointly from the two Qwen3.5 backbones and the original MedGemma-4B on the frozen cohort. Run Qwen 9B first, then Qwen 4B and MedGemma. MedGemma authorization has been restored. Derm7pt remains unavailable. The [bootstrap report](TASK-001_report.md) contains the exact access errors. No MIMIC-CXR data is included.

All three runs use eight ZeRO-2 ranks with BF16, frozen vision, two cases per microbatch, four accumulation steps, global batch 64, eight CPU workers per rank, pinning and a prefetch factor of four. Rank-32 LoRA uses alpha 64 and learning rate 0.0002. The operator uses 0.0005. The objective is SFT + 0.5 PAM + 0.5 CF + 0.2 (sparsity + invariance + cycle) with margin 0.3. Each run checks the actual projected tokens and insertion point before 50 smoke steps, then saves and restores before continuing to 2,235 total updates. The final three-epoch snapshot is fixed before testing. The guard uses a 70-hour soft deadline.

### Image overlap and the second evaluation cohort

The [cross-split review](TASK-002_overlap.md) found geometric matches involving both the original validation and held-out images. The original denominator and gate are retained for audit. Each trained operator will also be measured on the same restricted 602-image SkinCon cohort with 600 content groups and 12,571 VGMED queries. The learned models and probes are identical across analyses. The original 515-case replay is a numerical export check. Of those cases, 498 have no flagged view. The reported models use the terminal training step. Patient independence remains unverified.

### Architecture and evaluation plan

Use the repository operator at native hidden width after the projector. Gemma uses 256 tokens per 896-pixel view, its native image attention mask and scaled input embeddings. The full dense projections yield about 218 million parameters on Qwen 9B and 85 million on each 4B model, exceeding the early 18 million estimate. Each edit cross-attention block has a single conditioning key. Its normalized weight is constant before dropout. Concept-to-image attention is a separate distribution over valid visual tokens. The same unedited features feed the SFT loss. Both losses train separate parameter groups.

A class-balanced logistic readout uses mean frozen projected tokens, training-only normalization, L2 coefficient 0.01 and a zero threshold. It may use all 48 SkinCon labels for diagnosis of edited representations. The ten withheld concepts remain excluded from joint training. Pool the single pair of identical decoded training images and mask its conflicting Erosion label. This yields 2,180 unique images and 104,639 labeled training positions. Freeze each readout before validation. Confirm the exported reference with a complete eight-rank validation forward replay.

The primary target flip rate conditions on an originally correct decision. Erase positives and inject negatives. Preservation counts unchanged decisions on other annotated positive findings. Report seen and withheld concepts, both directions and preservation restricted to successful edits. The two specified point-estimate criteria are seen flip above 80% and pooled co-occurring preservation above 92%. Results use 646 test images in 644 image-content groups. No patient identifier is available. The pooled gate can pass only if both criteria are met. Report held-out transfer separately.

As a secondary control, compare each target flip with flips of the same probe after editing a different finding on that image in the same direction. Average across same-direction alternatives within the target first. Require an initially correct target decision and at least one alternative. Provide paired intervals for both full and restricted analyses. A high flip rate can also arise from a response that depends on the direction of the edit alone. The control has no role in the threshold decision. See the [evaluation specification](https://github.com/yuhos16/CausalDDx/blob/965f2d3/docs/STAGE1_EXECUTION.md).

For VGMED, the highest-attention token center gives the pointing prediction. The box encloses all cells with at least half the maximum attention. Compare with image-center pointing and full-frame IoU. The mapped release supplies 12,574 positive localization queries without verified exclusion regions. Negative-region metrics remain unavailable. Bootstrap intervals use 10,000 paired content-group or image resamples with seed 2027. See the [execution guide](https://github.com/yuhos16/CausalDDx/blob/main/docs/STAGE1_EXECUTION.md).

## 2026-12-15 12:21 UTC · BLOCKED · AssertionError verifying ZeRO optimizer group shape

Local CPU inspection of the step 50 ZeRO optimizer partitions blocked publication. The eight-rank smoke test and restore succeeded and training is running. Checking partition lengths against explicit padding and Adam buffers.

```text
Traceback (most recent call last):
  File "/225045038/.causalddx-local/session/sft_status.py", line 25, in <module>
    full=inspect_snapshot(folder,dest.name)
         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/inspect_checkpoint.py", line 168, in inspect
    numel += check_optimizer(data, step, world, lrs)
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/inspect_checkpoint.py", line 42, in check_optimizer
    assert tensor.numel() > 0 and tensor.shape == weights.shape
AssertionError
```

## 2026-12-15 12:22 UTC · IN_PROGRESS · validated all step 50 partitions with recorded padding

Step 50 verified on disk. DeepSpeed saves compact FP32 masters but keeps 15 tail elements in both Adam buffers of operator rank 7. The updated inspector requires exact group_paddings, equal partition widths, exact compact model sizes, finite moments and valid counters. All 8 partitions, 58,195,968 LoRA parameters and 218,182,657 operator parameters passed. Training continued after the successful restore without changing the model or optimizer.

<!-- q9_align_open_v1 start -->
## Stage 1 joint training · q9_align_open_v1

Last verified at 2026-12-15T13:18:28Z. Step 2,235/2,235. Duration 1.013 hours across launches. All 8 optimizer and RNG partitions are present. The 256 LoRA tensors are finite.

Latest `/225045038/CausalDDx/checkpoints/q9_align_open_v1/step_0002235`. Best `/225045038/CausalDDx/checkpoints/q9_align_open_v1/step_0002235`. Latest adapter SHA-256 `1f031b6affafe4fc27de7e81d99d334128db26feeb2f3987612eeb3dd90cfa13`.

Verified step 2,235 against the shared model state, standalone export and all 8 Adam partitions. The first and second moments are finite with nonnegative second moments, all optimizer counters agree, and every rank RNG archive passes its CRC check.

The operator contains 218,182,657 parameters in 33 tensors. Its SHA-256 is `0100914ab12f276a05642ce60a40f2a4b6fb7fde864b8529dc8f944f1c68999c`. The standalone operator and the ZeRO model state match. All gradient norms were finite through this update. Maximum norm 9.28596.

Compared 16 original and precomputed projected feature sequences across all eight cards. The largest relative L2 difference was 0.0362720. The smallest mean token cosine similarity was 0.9992190.

The native input insertion check passed on every rank for D = 4096. All scattered visual values and untouched text embeddings matched exactly.

| Step | SFT | PAM | CF | Sparse | Invariance | Cycle | Total | Validation SFT |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 50 | 0.226464 | 0.261143 | 0.338857 | 0.000000 | 0.000000 | 0.000000 | 0.526464 | 0.102883 |
| 200 | 0.193316 | 0.318725 | 0.281510 | 0.000000 | 0.000000 | 0.000000 | 0.493434 | 0.078830 |
| 400 | 0.189596 | 0.291525 | 0.308475 | 0.000000 | 0.000000 | 0.000000 | 0.489596 | 0.076235 |
| 600 | 0.184799 | 0.287315 | 0.312685 | 0.000000 | 0.000000 | 0.000000 | 0.484799 | 0.074577 |
| 745 | 0.184186 | 0.291069 | 0.308931 | 0.000000 | 0.000000 | 0.000000 | 0.484186 | 0.074781 |
| 800 | 0.160099 | 0.293011 | 0.306989 | 0.000000 | 0.000000 | 0.000000 | 0.460099 | 0.072576 |
| 1000 | 0.156478 | 0.292585 | 0.307415 | 0.000000 | 0.000000 | 0.000000 | 0.456478 | 0.073000 |
| 1200 | 0.159827 | 0.290267 | 0.309733 | 0.000000 | 0.000000 | 0.000000 | 0.459827 | 0.072545 |
| 1400 | 0.153461 | 0.294167 | 0.305833 | 0.000000 | 0.000000 | 0.000000 | 0.453461 | 0.072065 |
| 1490 | 0.159602 | 0.290954 | 0.309046 | 0.000000 | 0.000000 | 0.000000 | 0.459602 | 0.072329 |
| 1600 | 0.133130 | 0.289694 | 0.310306 | 0.000000 | 0.000000 | 0.000000 | 0.433130 | 0.072970 |
| 1800 | 0.131564 | 0.292604 | 0.307396 | 0.000000 | 0.000000 | 0.000000 | 0.431564 | 0.072751 |
| 2000 | 0.133971 | 0.293212 | 0.306789 | 0.000000 | 0.000000 | 0.000000 | 0.433971 | 0.072796 |
| 2200 | 0.135695 | 0.291552 | 0.308448 | 0.000000 | 0.000000 | 0.000000 | 0.435695 | 0.071509 |
| 2235 | 0.133055 | 0.289011 | 0.310989 | 0.000000 | 0.000000 | 0.000000 | 0.433055 | 0.071494 |

Components are mean unweighted term values in the recent train window. Total includes the specified coefficients. Validation SFT is a token-weighted mean.

<!-- q9_align_open_v1 end -->

<!-- live_GPU_start -->
## Updated GPU utilization through the latest training snapshot

Sampling started at 2026-12-14T20:56:22 UTC. This snapshot ends at 2026-12-15T15:01:08 UTC. Every 10 seconds the executor sampled hardware GPU utilization and memory use with nvidia-smi. The audit weights the prior sample by the elapsed interval. It excludes gaps longer than 30 seconds. The rolling minimum uses only complete 60-minute windows. Memory use is reported separately. These hardware counters do not measure model accuracy or effective FLOPS.

| GPU | Session mean % | Lowest 60 min mean % | Last 60 min mean % | Longest continuous below 70% (min) | Mean VRAM % | Gaps |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 81.06 | 65.56 | 92.08 | 7.17 | 83.68 | 0 |
| 1 | 82.14 | 70.31 | 92.13 | 7.33 | 84.06 | 0 |
| 2 | 81.93 | 68.68 | 91.73 | 7.33 | 83.89 | 0 |
| 3 | 81.70 | 68.59 | 91.73 | 7.17 | 83.93 | 0 |
| 4 | 82.96 | 67.60 | 91.55 | 7.33 | 76.77 | 0 |
| 5 | 83.66 | 67.31 | 91.53 | 7.17 | 73.16 | 0 |
| 6 | 83.37 | 68.50 | 91.30 | 7.17 | 76.67 | 0 |
| 7 | 83.84 | 68.89 | 92.14 | 7.33 | 70.85 | 0 |

### Supplemental one-second utilization record

This independent series runs from 2026-12-14T23:46:58 to 2026-12-15T15:01:18 UTC. It starts during Outcome GRPO and excludes the earlier discovery, setup and restart periods. The full ten-second series above retains those periods. Both audits weight utilization by elapsed time and exclude gaps over 30 seconds.

| GPU | Samples | Mean % | Lowest 60 min mean % | Last 60 min mean % | Longest below 70% (s) | Gaps |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 54,736 | 82.51 | 66.56 | 91.76 | 164.14 | 0 |
| 1 | 54,736 | 83.47 | 68.22 | 91.85 | 147.31 | 0 |
| 2 | 54,736 | 83.66 | 67.46 | 91.56 | 153.37 | 0 |
| 3 | 54,736 | 82.87 | 68.80 | 91.71 | 153.37 | 0 |
| 4 | 54,736 | 84.75 | 67.81 | 91.23 | 169.45 | 0 |
| 5 | 54,736 | 85.19 | 67.58 | 91.41 | 143.37 | 0 |
| 6 | 54,736 | 85.05 | 68.71 | 91.30 | 169.45 | 0 |
| 7 | 54,736 | 85.76 | 68.63 | 91.88 | 147.31 | 0 |

Research workloads only through this snapshot. This includes discovery, model initialization, compilation, evaluation, training, validation, checkpoint I/O and process restarts.
<!-- live_GPU_end -->

## 2026-12-15 12:28 UTC · BLOCKED · AssertionError matching validation digest in supplemental gate diagnostic

The supplemental validation-only diagnostic compared the step 50 validation identifier to the raw annotation hash. The main training guard remains RUNNING. Checking both raw and encoded input hashes independently.

```text
Traceback (most recent call last):
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 252, in <module>
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 252, in <module>
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 252, in <module>
        main()main()

    main()  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 222, in main

  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 222, in main
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 222, in main
    assert state["val"] == sha(CORPUS / "val.jsonl") and state["margin_gamma"] == 0.3
assert state["val"] == sha(CORPUS / "val.jsonl") and state["margin_gamma"] == 0.3
    assert state["val"] == sha(CORPUS / "val.jsonl") and state["margin_gamma"] == 0.3
AssertionError
AssertionError
AssertionError
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 252, in <module>
    main()
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 222, in main
    assert state["val"] == sha(CORPUS / "val.jsonl") and state["margin_gamma"] == 0.3
AssertionError
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 252, in <module>
Traceback (most recent call last):
      File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 252, in <module>
main()
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 222, in main
    assert state["val"] == sha(CORPUS / "val.jsonl") and state["margin_gamma"] == 0.3
    main()
AssertionError
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 222, in main
    assert state["val"] == sha(CORPUS / "val.jsonl") and state["margin_gamma"] == 0.3
AssertionError
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 252, in <module>
    main()
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 222, in main
    assert state["val"] == sha(CORPUS / "val.jsonl") and state["margin_gamma"] == 0.3
AssertionError
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 252, in <module>
    main()
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 222, in main
    assert state["val"] == sha(CORPUS / "val.jsonl") and state["margin_gamma"] == 0.3
AssertionError
W1215 12:28:13.605000 165899 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 165904 closing signal SIGTERM
W1215 12:28:13.606000 165899 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 165907 closing signal SIGTERM
W1215 12:28:13.606000 165899 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 165908 closing signal SIGTERM
W1215 12:28:13.607000 165899 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 165909 closing signal SIGTERM
W1215 12:28:13.607000 165899 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 165910 closing signal SIGTERM
W1215 12:28:13.607000 165899 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 165911 closing signal SIGTERM
E1215 12:28:13.672000 165899 site-packages/torch/distributed/elastic/multiprocessing/api.py:984] failed (exitcode: 1) local_rank: 1 (pid: 165905) of binary: /225045038/miniconda3/envs/verl/bin/python3.12
Traceback (most recent call last):
  File "/225045038/miniconda3/envs/verl/bin/torchrun", line 6, in <module>
    sys.exit(main())
             ^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/distributed/elastic/multiprocessing/errors/__init__.py", line 362, in wrapper
    return f(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/distributed/run.py", line 991, in main
    run(args)
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/distributed/run.py", line 982, in run
    elastic_launch(
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/distributed/launcher/api.py", line 170, in __call__
    return launch_agent(self._config, self._entrypoint, list(args))
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/distributed/launcher/api.py", line 317, in launch_agent
    raise ChildFailedError(
torch.distributed.elastic.multiprocessing.errors.ChildFailedError:
============================================================
scripts/diagnose_gates.py FAILED
------------------------------------------------------------
Failures:
[1]:
  time      : 2026-12-15_12:28:13
  host      : ab9ll68fkp0m0-0
  rank      : 2 (local_rank: 2)
  exitcode  : 1 (pid: 165906)
  error_file: <N/A>
  traceback : To enable traceback see: https://pytorch.org/docs/stable/elastic/errors.html
[2]:
  time      : 2026-12-15_12:28:13
  host      : ab9ll68fkp0m0-0
  rank      : 0 (local_rank: 0)
  exitcode  : -15 (pid: 165904)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 165904
[3]:
  time      : 2026-12-15_12:28:13
  host      : ab9ll68fkp0m0-0
  rank      : 3 (local_rank: 3)
  exitcode  : -15 (pid: 165907)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 165907
[4]:
  time      : 2026-12-15_12:28:13
  host      : ab9ll68fkp0m0-0
  rank      : 4 (local_rank: 4)
  exitcode  : -15 (pid: 165908)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 165908
[5]:
  time      : 2026-12-15_12:28:13
  host      : ab9ll68fkp0m0-0
  rank      : 5 (local_rank: 5)
  exitcode  : -15 (pid: 165909)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 165909
[6]:
  time      : 2026-12-15_12:28:13
  host      : ab9ll68fkp0m0-0
  rank      : 6 (local_rank: 6)
  exitcode  : -15 (pid: 165910)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 165910
[7]:
  time      : 2026-12-15_12:28:13
  host      : ab9ll68fkp0m0-0
  rank      : 7 (local_rank: 7)
  exitcode  : -15 (pid: 165911)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 165911
------------------------------------------------------------
Root Cause (first observed failure):
[0]:
  time      : 2026-12-15_12:28:13
  host      : ab9ll68fkp0m0-0
  rank      : 1 (local_rank: 1)
  exitcode  : 1 (pid: 165905)
  error_file: <N/A>
  traceback : To enable traceback see: https://pytorch.org/docs/stable/elastic/errors.html
============================================================
```

## 2026-12-15 12:28 UTC · IN_PROGRESS · verified the two validation hashes independently

The training loader records the encoded validation manifest SHA-256. It matches the encoded file and its metadata. The separate corpus SHA-256 also matches the annotations. Both comparisons passed before restarting the auxiliary validation audit. No inputs, model state or optimization settings changed.

## 2026-12-15 12:29 UTC · BLOCKED · ValueError: Inconsistent validation intervention

The validation-only intervention check stopped on every rank. Testing identical contiguous pre-edit and post-edit layouts against the expanded view. The joint training loop already uses indexed tensors and continues.

```text
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 257, in <module>
    main()
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 253, in main
    worker(args, rank, state, path, targets, names, dest, pin)
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 153, in worker
    observe(
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 70, in observe
    raise ValueError("Inconsistent validation intervention")
ValueError: Inconsistent validation intervention
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 257, in <module>
    main()
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 253, in main
    worker(args, rank, state, path, targets, names, dest, pin)
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 153, in worker
    observe(
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 70, in observe
    raise ValueError("Inconsistent validation intervention")
ValueError: Inconsistent validation intervention
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 257, in <module>
    main()
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 253, in main
    worker(args, rank, state, path, targets, names, dest, pin)
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 153, in worker
    observe(
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 70, in observe
    raise ValueError("Inconsistent validation intervention")
ValueError: Inconsistent validation intervention
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 257, in <module>
    main()
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 253, in main
    worker(args, rank, state, path, targets, names, dest, pin)
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 153, in worker
    observe(
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 70, in observe
    raise ValueError("Inconsistent validation intervention")
ValueError: Inconsistent validation intervention
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 257, in <module>
    main()
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 253, in main
    worker(args, rank, state, path, targets, names, dest, pin)
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 153, in worker
    observe(
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 70, in observe
    raise ValueError("Inconsistent validation intervention")
ValueError: Inconsistent validation intervention
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 257, in <module>
    main()
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 253, in main
    worker(args, rank, state, path, targets, names, dest, pin)
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 153, in worker
    observe(
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 70, in observe
    raise ValueError("Inconsistent validation intervention")
ValueError: Inconsistent validation intervention
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 257, in <module>
    main()
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 253, in main
    worker(args, rank, state, path, targets, names, dest, pin)
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 153, in worker
    observe(
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 70, in observe
    raise ValueError("Inconsistent validation intervention")
ValueError: Inconsistent validation intervention
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 257, in <module>
    main()
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 253, in main
    worker(args, rank, state, path, targets, names, dest, pin)
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 153, in worker
    observe(
  File "/225045038/CausalDDx/scripts/diagnose_gates.py", line 70, in observe
    raise ValueError("Inconsistent validation intervention")
ValueError: Inconsistent validation intervention
W1215 12:29:15.903000 166538 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 166585 closing signal SIGTERM
W1215 12:29:15.904000 166538 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 166586 closing signal SIGTERM
W1215 12:29:15.905000 166538 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 166587 closing signal SIGTERM
W1215 12:29:15.905000 166538 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 166588 closing signal SIGTERM
W1215 12:29:15.905000 166538 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 166589 closing signal SIGTERM
W1215 12:29:15.906000 166538 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 166590 closing signal SIGTERM
W1215 12:29:15.906000 166538 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 166591 closing signal SIGTERM
E1215 12:29:16.622000 166538 site-packages/torch/distributed/elastic/multiprocessing/api.py:984] failed (exitcode: 1) local_rank: 0 (pid: 166584) of binary: /225045038/miniconda3/envs/verl/bin/python3.12
Traceback (most recent call last):
  File "/225045038/miniconda3/envs/verl/bin/torchrun", line 6, in <module>
    sys.exit(main())
             ^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/distributed/elastic/multiprocessing/errors/__init__.py", line 362, in wrapper
    return f(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/distributed/run.py", line 991, in main
    run(args)
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/distributed/run.py", line 982, in run
    elastic_launch(
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/distributed/launcher/api.py", line 170, in __call__
    return launch_agent(self._config, self._entrypoint, list(args))
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/distributed/launcher/api.py", line 317, in launch_agent
    raise ChildFailedError(
torch.distributed.elastic.multiprocessing.errors.ChildFailedError:
============================================================
scripts/diagnose_gates.py FAILED
------------------------------------------------------------
Failures:
[1]:
  time      : 2026-12-15_12:29:16
  host      : ab9ll68fkp0m0-0
  rank      : 1 (local_rank: 1)
  exitcode  : -15 (pid: 166585)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 166585
[2]:
  time      : 2026-12-15_12:29:16
  host      : ab9ll68fkp0m0-0
  rank      : 2 (local_rank: 2)
  exitcode  : -15 (pid: 166586)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 166586
[3]:
  time      : 2026-12-15_12:29:16
  host      : ab9ll68fkp0m0-0
  rank      : 3 (local_rank: 3)
  exitcode  : -15 (pid: 166587)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 166587
[4]:
  time      : 2026-12-15_12:29:16
  host      : ab9ll68fkp0m0-0
  rank      : 4 (local_rank: 4)
  exitcode  : -15 (pid: 166588)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 166588
[5]:
  time      : 2026-12-15_12:29:16
  host      : ab9ll68fkp0m0-0
  rank      : 5 (local_rank: 5)
  exitcode  : -15 (pid: 166589)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 166589
[6]:
  time      : 2026-12-15_12:29:16
  host      : ab9ll68fkp0m0-0
  rank      : 6 (local_rank: 6)
  exitcode  : -15 (pid: 166590)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 166590
[7]:
  time      : 2026-12-15_12:29:16
  host      : ab9ll68fkp0m0-0
  rank      : 7 (local_rank: 7)
  exitcode  : 1 (pid: 166591)
  error_file: <N/A>
  traceback : To enable traceback see: https://pytorch.org/docs/stable/elastic/errors.html
------------------------------------------------------------
Root Cause (first observed failure):
[0]:
  time      : 2026-12-15_12:29:15
  host      : ab9ll68fkp0m0-0
  rank      : 0 (local_rank: 0)
  exitcode  : 1 (pid: 166584)
  error_file: <N/A>
  traceback : To enable traceback see: https://pytorch.org/docs/stable/elastic/errors.html
============================================================
```

## 2026-12-15 12:29 UTC · IN_PROGRESS · match the training tensor layout in the supplemental validation check

Retrying the validation readout with the same contiguous layout on both sides of each addition. Exact checks on score equality, finite features and token counts remain mandatory.

## Early gate check · q9_align_open_v1 · step 50

After the first low residual norms on the 9B model we added this validation diagnostic for all three runs. The 323 SkinCon validation images and 38 seen concepts are fixed. The check uses neither test data nor the linear probe. It does not select a checkpoint. The same BF16 delta is added in BF16 and separately in FP32. The wider sum tests only that last operation.

| Direction | Edits | Visual tokens | Gate logit min / mean / max | Max gate | Mean raw L2 | Nonzero delta tokens | Changed BF16 / FP32 tokens | Identical presence scores | Inside margin |
|---|---:|---:|---|---:|---:|---:|---:|---:|---:|
| all | 12,274 | 2,143,238 | -97 / -57.5 / -51 | 7.114e-23 | 47.43 | 2,135,254 | 0 / 0 | 12,274 | 12,274 |
| erase | 872 | 151,222 | -97 / -82.4 / -77.5 | 2.197e-34 | 87.21 | 143,238 | 0 / 0 | 872 | 872 |
| inject | 11,402 | 1,992,016 | -70.5 / -55.6 / -51 | 7.114e-23 | 44.41 | 1,992,016 | 0 / 0 | 11,402 | 11,402 |

**No validation token changed at step 50.** The raw generator produced nonzero residuals. The spatial gate attenuated them so strongly that even the FP32 sum left every token unchanged. Exactly 7,984 gates returned zero. The remainder were too small to yield a representable edit. Increasing only the precision of the final addition did not restore the signal.

The two weighted margin terms sum to 0.3 on every checked pair. For an unchanged signed score s in [−0.3, 0.3], the two terms are (0.3 − s)/2 and (0.3 + s)/2. This flat combined loss can be compatible with complete edit failure. We preserve the assigned configuration and will use the independent final audit to assess the gate.

The consistency error above was reproduced on four validation images. An expanded view with zero batch stride gave 7 different presence scores out of 152 on identical feature values, maximum absolute difference 0.00002251. With the indexed training layout on both sides, all 152 agreed exactly. The complete check also passed with the original equality assertion. Both the raw validation labels and the encoded input hashes have been verified.

Local aggregate `/225045038/CausalDDx/outputs/q9_align_open_v1_audit/gate_validation.json`. SHA-256 `16620e2e187d06051dcd1473ec2647fb6a77255c3df5ac552605b0e27eaefd7c`. [Validation and final-audit procedures](https://github.com/yuhos16/CausalDDx/blob/e6db89a/docs/STAGE1_EXECUTION.md).

## Frozen linear readouts before the test audits

All three independent classifiers used the same 2,181 SkinCon training rows, pooled to 2,180 unique pixel hashes. The conflicting label for one Erosion example is masked. Each probe includes all 48 findings. The alignment operator sees 38 of these. The remaining 10 are held out from alignment, while the probe still needs their training labels to measure transfer. L2 strength 0.01 and decision threshold zero were fixed in advance. After writing the weights, we loaded each probe again and reproduced every validation decision summary on 323 images. BAcc is a macro average across findings with both labels present. We do not use these results to choose a checkpoint.

| Frozen features | Seen BAcc % (findings) | Held-out BAcc % (findings) | All BAcc % (findings) | Largest solver iteration count | SHA-256 |
|---|---:|---:|---:|---:|---|
| Qwen3.5-9B | 69.49 (34/38) | 78.03 (10/10) | 71.43 (44/48) | 359 | `c88c62d79b7e63f6177fa7889abd43d6ebe81c414a9dba063e6f06fbe739ff84` |
| Qwen3.5-4B | 69.23 (34/38) | 74.41 (10/10) | 70.41 (44/48) | 274 | `7ff0985b71680cd5c62ef9e0b781fb0ca3cb1930a6d7f30f3dca63e24ddd2138` |
| MedGemma-4B | 68.91 (34/38) | 70.02 (10/10) | 69.17 (44/48) | 264 | `988807a21dc967f7c59fd9629aac3e0474d3bfde7bc67c2e41e2df42017cba41` |

## 2026-12-15 13:19 UTC · BLOCKED · TypeError: dict() got multiple values for keyword argument 'sha256'

Final 9B training and all eight optimizer shards are verified. The local manifest utility failed while rendering its output summary. No Stage 2 policy has been initialized.

```text
/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/cuda/__init__.py:65: FutureWarning: The pynvml package is deprecated. Please install nvidia-ml-py instead. If you did not install pynvml directly, please report this to the maintainers of the package that installed pynvml for you.
  import pynvml  # type: ignore[import]
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/freeze_reference.py", line 52, in <module>
    main()
  File "/225045038/CausalDDx/scripts/freeze_reference.py", line 48, in main
    print(json.dumps(dict(path=str(target), sha256=sha(target), **contents), indent=2))
                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
TypeError: dict() got multiple values for keyword argument 'sha256'
```

## 2026-12-15 13:19 UTC · IN_PROGRESS · 9B export and check both validated the existing frozen manifest

Separated manifest_sha256 from the nested sha256 map of files and tested export plus check mode. Both actual read-only 9B manifest passes produced identical summaries. The verified artifacts were never rewritten.

## Qwen3.5-9B · independent intervention and localization audit

**Threshold check FAIL** on the available SkinCon split. Seen target flip 0.00% (goal >80%), seen co-occurring preservation 100.00% and pooled co-occurring preservation 100.00% (goal >92%). The decision uses seen target flips and pooled co-occurring preservation. Subgroup preservation and held-out transfer are reported separately. The missing Derm7pt and negative-region data limit the scope of this audit. A saved reference alone does not authorize the next training stage.

Frozen reference manifest `/225045038/CausalDDx/checkpoints/q9_align_open_v1/step_0002235/frozen_reference.json`. SHA-256 `a154df181b74a9f5e236bd37a37801cb67ad83a4c700142fe706ea6dacf2f3e2`. Frozen probe SHA-256 `c88c62d79b7e63f6177fa7889abd43d6ebe81c414a9dba063e6f06fbe739ff84`. Local aggregate `/225045038/CausalDDx/outputs/q9_align_open_v1_audit/audit.json` with SHA-256 `d75bbbc737301ce5c9b84439ac3449520165ac3d2401a509ae90c80b52b37f1e`.

Independent forward replay loaded the exported policy and operator with all parameters frozen on 8 ranks. Across 515 validation cases and 40,464 response tokens, the largest absolute difference from the end-of-training validation was 0 over all seven component means and the token-weighted language loss.

### SkinCon interventions

Each proportion reports percent and numerator/denominator. The primary target flip counts only originally correct probe decisions. Erase targets annotated positives. Inject targets annotated negatives. BAcc is averaged over concepts with both classes. A high flip rate can be driven by injection on common negatives, so both directions are shown.

| Target concepts | Probe BAcc % | Flip | Erase | Inject | All decision changes |
|---|---:|---:|---:|---:|---:|
| all (48) | 66.98 | 0.00 (0/29,380) | 0.00 (0/1,365) | 0.00 (0/28,015) | 0.00 (0/31,008) |
| seen (38) | 65.99 | 0.00 (0/23,169) | 0.00 (0/1,282) | 0.00 (0/21,887) | 0.00 (0/24,548) |
| unseen (10) | 70.74 | 0.00 (0/6,211) | 0.00 (0/83) | 0.00 (0/6,128) | 0.00 (0/6,460) |

Preservation means an unchanged probe decision. Other findings include every non-target. Co-occurring findings are annotated positives among them. The detected columns also require the initial probe to have detected the positive. Success requires a target flip from a correct baseline. A failed edit can trivially leave all other decisions unchanged.

| Targets | All others | Co-occurring | Detected | Co-occurring on success | Detected on success |
|---|---:|---:|---:|---:|---:|
| all | 100.00 (1,457,376/1,457,376) | 100.00 (94,282/94,282) | 100.00 (64,155/64,155) | – (0/0) | – (0/0) |
| seen | 100.00 (1,153,756/1,153,756) | 100.00 (74,395/74,395) | 100.00 (50,588/50,588) | – (0/0) | – (0/0) |
| unseen | 100.00 (303,620/303,620) | 100.00 (19,887/19,887) | 100.00 (13,567/13,567) | – (0/0) | – (0/0) |

#### Ten concepts held out of joint training

| Name | Positive cases | Probe BAcc % | Flip | Erase | Inject | Co-occurring preservation |
|---|---:|---:|---:|---:|---:|---:|
| Atrophy | 13 | 59.96 | 0.00 (0/616) | 0.00 (0/3) | 0.00 (0/613) | 100.00 (1,993/1,993) |
| Bulla | 15 | 69.13 | 0.00 (0/626) | 0.00 (0/6) | 0.00 (0/620) | 100.00 (1,991/1,991) |
| Exudate | 29 | 81.22 | 0.00 (0/617) | 0.00 (0/19) | 0.00 (0/598) | 100.00 (1,977/1,977) |
| Fissure | 7 | 77.87 | 0.00 (0/634) | 0.00 (0/4) | 0.00 (0/630) | 100.00 (1,999/1,999) |
| Pustule | 21 | 77.21 | 0.00 (0/620) | 0.00 (0/12) | 0.00 (0/608) | 100.00 (1,985/1,985) |
| Scar | 21 | 66.65 | 0.00 (0/603) | 0.00 (0/8) | 0.00 (0/595) | 100.00 (1,985/1,985) |
| Telangiectasia | 21 | 70.15 | 0.00 (0/618) | 0.00 (0/9) | 0.00 (0/609) | 100.00 (1,985/1,985) |
| Ulcer | 28 | 78.82 | 0.00 (0/616) | 0.00 (0/17) | 0.00 (0/599) | 100.00 (1,978/1,978) |
| Umbilicated | 9 | 66.12 | 0.00 (0/633) | 0.00 (0/3) | 0.00 (0/630) | 100.00 (1,997/1,997) |
| Vesicle | 9 | 60.25 | 0.00 (0/628) | 0.00 (0/2) | 0.00 (0/626) | 100.00 (1,997/1,997) |

### VGMED presence maps

The maximum attention cell center is the prediction. The enclosing rectangle uses cells at or above half the maximum attention. IoU uses the highest overlap with an annotated target box. Image-center pointing and full-frame IoU provide controls. The attention map precedes conditioning on edit direction. The release has no verified negative spatial targets, so exclusion maps cannot be scored.

| Modality | Queries | Pointing % | Center % | Mean IoU % | Full-frame IoU % |
|---|---:|---:|---:|---:|---:|
| all | 12,574 | 22.32 | 19.80 | 4.89 | 4.80 |
| ct | 1,754 | 10.32 | 12.83 | 4.32 | 4.32 |
| dermoscopy | 1,014 | 45.17 | 89.55 | 11.82 | 11.82 |
| endoscopy | 1,711 | 18.64 | 23.03 | 5.59 | 5.59 |
| fundus_photography | 1,009 | 16.45 | 8.92 | 2.33 | 2.33 |
| mr | 1,757 | 37.34 | 17.13 | 4.26 | 3.64 |
| pet | 1,697 | 27.99 | 8.13 | 0.62 | 0.62 |
| ultrasound | 1,699 | 17.60 | 22.54 | 5.34 | 5.34 |
| x_ray | 1,933 | 13.09 | 2.64 | 6.42 | 6.42 |

### Paired group intervals

Descriptive 95% percentile intervals use 10,000 draws with seed 2027. Each draw keeps questions from a common image or content group together. No training-seed or unobserved patient variation is included. An interval remains undefined if a draw lacks a denominator. Threshold decisions use the original point estimates.

| Targets | Flip % | Erase % | Inject % | Co-occurring preservation % | Preservation on success % |
|---|---:|---:|---:|---:|---:|
| all | [0.00, 0.00] | [0.00, 0.00] | [0.00, 0.00] | [100.00, 100.00] | Undefined (0 supported) |
| seen | [0.00, 0.00] | [0.00, 0.00] | [0.00, 0.00] | [100.00, 100.00] | Undefined (0 supported) |
| unseen | [0.00, 0.00] | [0.00, 0.00] | [0.00, 0.00] | [100.00, 100.00] | Undefined (0 supported) |

### Joint success for a single edit

The starting target decision must be correct and at least one other annotated positive must already be detected. The denominator counts each eligible target once. Joint success requires both a target flip and retention of every such detected positive. The first two columns share the same denominator. This is a secondary diagnostic. It does not affect the gate.

| Targets | Flip with peer | Joint success | Joint 95% interval | Joint erasure | Joint injection |
|---|---:|---:|---:|---:|---:|
| all | 0.00 (0/28,093) | 0.00 (0/28,093) | [0.00, 0.00] | 0.00 (0/1,213) | 0.00 (0/26,880) |
| seen | 0.00 (0/22,132) | 0.00 (0/22,132) | [0.00, 0.00] | 0.00 (0/1,133) | 0.00 (0/20,999) |
| unseen | 0.00 (0/5,961) | 0.00 (0/5,961) | [0.00, 0.00] | 0.00 (0/80) | 0.00 (0/5,881) |

The intervention analysis resamples 644 content groups. Localization resamples 12,252 original image paths, including all queries per path. Changes are percentage points over the control.

| VGMED metric | Estimate and interval % | Control % | Change [95% interval] |
|---|---:|---:|---:|
| Pointing vs. image center | 22.32 [21.59, 23.08] | 19.80 | +2.52 [1.59, 3.44] |
| IoU vs. full frame | 4.89 [4.77, 5.01] | 4.80 | +0.09 [0.07, 0.11] |

### Sensitivity to possible training overlap

After excluding image matches, 602 SkinCon images in 600 groups remain, with 1,845 positive findings out of 28,896 targets. The same thresholds give **FAIL** on this subset. A separate calculation uses 12,571 VGMED queries on 12,250 image paths. We used the same frozen probe, operator, and predictions for both analyses. The restricted analysis uses the image review lock `b4f0d1ca77e7be97cee798fd23b613f3d4b9dd83873f61e29a99a0c5b49fdcca`. Aggregate SHA-256 `624508e2f37ea5513619cbf3e9f2ac5a9f6b5d8ca01e47c5ff03b2f8f99c07a4`.

| Targets | Probe BAcc % | Flip % [95% interval] | Erase | Inject | Preservation % [95% interval] | Joint success % [95% interval] |
|---|---:|---:|---:|---:|---:|---:|
| all | 66.94 | 0.00 [0.00, 0.00] | 0.00 (0/1,240) | 0.00 (0/26,130) | 100.00 [100.00, 100.00] | 0.00 [0.00, 0.00] |
| seen | 65.92 | 0.00 [0.00, 0.00] | 0.00 (0/1,166) | 0.00 (0/20,412) | 100.00 [100.00, 100.00] | 0.00 [0.00, 0.00] |
| unseen | 70.84 | 0.00 [0.00, 0.00] | 0.00 (0/74) | 0.00 (0/5,718) | 100.00 [100.00, 100.00] | 0.00 [0.00, 0.00] |

| VGMED metric | Estimate and interval % | Control % | Change [95% interval] |
|---|---:|---:|---:|
| Pointing vs. image center | 22.31 [21.57, 23.05] | 19.79 | +2.52 [1.59, 3.46] |
| IoU vs. full frame | 4.89 [4.77, 5.01] | 4.80 | +0.09 [0.07, 0.11] |

### Does editing the named finding change its own probe more often?

The same probe is read on the same image after a targeted edit and after every other edit in the same direction. Average the alternative flips for each target first, then average across eligible targets. The target decision must be correct before editing and at least one other finding must share its annotated polarity. Seen or held-out refers to the probe being read. The alternative edits may use either set. Differences use target minus alternative in percentage points with paired image-group intervals. This diagnostic does not affect the threshold check.

| Evaluation | Readout | Direction | Eligible targets | Other edits | Target flip % | Other edit flip % | Difference [95% interval] |
|---|---|---|---:|---:|---:|---:|---:|
| Full | all | erase | 1,355 | 3,418 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Full | all | inject | 28,015 | 1,230,775 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Full | seen | erase | 1,272 | 3,103 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Full | seen | inject | 21,887 | 961,453 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Full | unseen | erase | 83 | 315 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Full | unseen | inject | 6,128 | 269,322 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Restricted | all | erase | 1,231 | 3,022 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Restricted | all | inject | 26,130 | 1,148,959 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Restricted | seen | erase | 1,157 | 2,742 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Restricted | seen | inject | 20,412 | 897,437 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Restricted | unseen | erase | 74 | 280 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Restricted | unseen | inject | 5,718 | 251,522 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |

### Effective visual edits

This diagnostic was added after observing the early 9B losses and before scoring any frozen operator. We count all attempted edits, including initially wrong probe decisions. Each valid visual token counts once per attempt. The changed counts require a difference after BF16 addition. The rounding column counts tokens with a nonzero residual and no change after addition. The last column counts individual coordinates. A probe decision change on an identical sequence fails the audit.

| Cohort | Targets | Direction | Unchanged edits / attempted | Zero gates / valid tokens | Mean / max gate | Lost to rounding | Changed tokens | Changed coordinates / total |
|---|---|---|---:|---:|---:|---:|---:|---:|
| Full | all | all | 30,864 / 31,008 | 10,934 / 5,308,848 | 1.26e-23 / 1.17e-22 | 5,297,770 | 144 | 144 / 21,745,041,408 |
| Full | all | erase | 1,997 / 2,006 | 10,934 / 344,573 | 5.43e-35 / 5.99e-34 | 333,630 | 9 | 9 / 1,411,371,008 |
| Full | all | inject | 28,867 / 29,002 | 0 / 4,964,275 | 1.35e-23 / 1.17e-22 | 4,964,140 | 135 | 135 / 20,333,670,400 |
| Full | seen | erase | 1,826 / 1,833 | 9,999 / 315,428 | 5.44e-35 / 5.99e-34 | 305,422 | 7 | 7 / 1,291,993,088 |
| Full | seen | inject | 22,608 / 22,715 | 0 / 3,887,410 | 1.35e-23 / 1.17e-22 | 3,887,303 | 107 | 107 / 15,922,831,360 |
| Full | unseen | erase | 171 / 173 | 935 / 29,145 | 5.3e-35 / 5.99e-34 | 28,208 | 2 | 2 / 119,377,920 |
| Full | unseen | inject | 6,259 / 6,287 | 0 / 1,076,865 | 1.35e-23 / 1.17e-22 | 1,076,837 | 28 | 28 / 4,410,839,040 |
| Restricted | all | all | 28,752 / 28,896 | 9,955 / 4,951,584 | 1.27e-23 / 1.17e-22 | 4,941,485 | 144 | 144 / 20,281,688,064 |
| Restricted | all | erase | 1,836 / 1,845 | 9,955 / 317,292 | 5.44e-35 / 5.99e-34 | 307,328 | 9 | 9 / 1,299,628,032 |
| Restricted | all | inject | 26,916 / 27,051 | 0 / 4,634,292 | 1.35e-23 / 1.17e-22 | 4,634,157 | 135 | 135 / 18,982,060,032 |
| Restricted | seen | erase | 1,682 / 1,689 | 9,115 / 290,805 | 5.45e-35 / 5.99e-34 | 281,683 | 7 | 7 / 1,191,137,280 |
| Restricted | seen | inject | 21,080 / 21,187 | 0 / 3,629,199 | 1.35e-23 / 1.17e-22 | 3,629,092 | 107 | 107 / 14,865,199,104 |
| Restricted | unseen | erase | 154 / 156 | 840 / 26,487 | 5.31e-35 / 5.99e-34 | 25,645 | 2 | 2 / 108,490,752 |
| Restricted | unseen | inject | 5,836 / 5,864 | 0 / 1,005,093 | 1.36e-23 / 1.17e-22 | 1,005,065 | 28 | 28 / 4,116,860,928 |

In 30,864 attempts the input was identical after editing. Interpret preservation alongside actual target flips and joint success.

## 2026-12-15 13:24 UTC · BLOCKED · ValueError: Unexpected qwen3_5_4b adapter keys, extra output head in ZeRO state

The step 50 ZeRO model state for Qwen3.5-4B also lists an output head. The separate adapter file has 256 language LoRA tensors. Verifying the extra tensor against the frozen source embedding and checking both optimizer partitions before publication. The guard resumed training.

```text
Traceback (most recent call last):
  File "/225045038/.causalddx-local/session/sft_status.py", line 25, in <module>
    full=inspect_snapshot(folder,dest.name)
         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/inspect_checkpoint.py", line 138, in inspect
    check_keys(factors, state.get("model"))
  File "/225045038/CausalDDx/causalddx/training/qwen_targets.py", line 42, in check_keys
    raise ValueError(
ValueError: Unexpected qwen3_5_4b adapter keys: missing [], extra ['base_model.model.lm_head.weight']
```

## 2026-12-15 13:25 UTC · IN_PROGRESS · verified frozen output head alias and all trainable parameters

The saved shared_params entry maps the output head to the input embeddings. All 635,699,200 BF16 values match the pinned local Qwen3.5-4B source exactly. Neither embedding name appears in the trainable groups. The strict adapter check still requires 256 LoRA tensors. All eight optimizer partitions and both parameter counts passed.

<!-- q4_align_open_v1 start -->
## Stage 1 joint training · q4_align_open_v1

Last verified at 2026-12-15T14:48:40Z. Step 2,235/2,235. Duration 1.448 hours across launches. All 8 optimizer and RNG partitions are present. The 256 LoRA tensors are finite.

Latest `/225045038/CausalDDx/checkpoints/q4_align_open_v1/step_0002235`. Best `/225045038/CausalDDx/checkpoints/q4_align_open_v1/step_0002235`. Latest adapter SHA-256 `03577f9d87b21d144e2adf655b0d0290bcf2fb1c8f0deb18d7f0d0a36bc79a23`.

Verified step 2,235 against the shared model state, standalone export and all 8 Adam partitions. The first and second moments are finite with nonnegative second moments, all optimizer counters agree, and every rank RNG archive passes its CRC check.

The operator contains 85,246,081 parameters in 33 tensors. Its SHA-256 is `722d0700c75ebbf0ec8e265f4c84e0d9b3590f183f1d418df550ae444ddf017f`. The standalone operator and the ZeRO model state match. All gradient norms were finite through this update. Maximum norm 7.88396.

Compared 16 original and precomputed projected feature sequences across all eight cards. The largest relative L2 difference was 0.0475348. The smallest mean token cosine similarity was 0.9980471.

The native input insertion check passed on every rank for D = 2560. All scattered visual values and untouched text embeddings matched exactly.

| Step | SFT | PAM | CF | Sparse | Invariance | Cycle | Total | Validation SFT |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 50 | 0.231019 | 0.257720 | 0.342282 | 0.000000 | 0.000000 | 0.000000 | 0.531019 | 0.102275 |
| 200 | 0.200798 | 0.249247 | 0.350753 | 0.000000 | 0.000000 | 0.000000 | 0.500798 | 0.086504 |
| 400 | 0.196177 | 0.252642 | 0.347358 | 0.000000 | 0.000000 | 0.000000 | 0.496177 | 0.076816 |
| 600 | 0.189469 | 0.259134 | 0.340866 | 0.000000 | 0.000000 | 0.000000 | 0.489469 | 0.075015 |
| 745 | 0.186647 | 0.252400 | 0.347601 | 0.000000 | 0.000000 | 0.000000 | 0.486647 | 0.074795 |
| 800 | 0.166781 | 0.254843 | 0.345157 | 0.000000 | 0.000000 | 0.000000 | 0.466781 | 0.073557 |
| 1000 | 0.162281 | 0.251854 | 0.348146 | 0.000000 | 0.000000 | 0.000000 | 0.462281 | 0.073530 |
| 1200 | 0.165899 | 0.252082 | 0.347918 | 0.000000 | 0.000000 | 0.000000 | 0.465899 | 0.073053 |
| 1400 | 0.158372 | 0.252155 | 0.347845 | 0.000000 | 0.000000 | 0.000000 | 0.458372 | 0.073004 |
| 1490 | 0.163319 | 0.251467 | 0.348533 | 0.000000 | 0.000000 | 0.000000 | 0.463319 | 0.072632 |
| 1600 | 0.141425 | 0.254908 | 0.345092 | 0.000000 | 0.000000 | 0.000000 | 0.441426 | 0.073001 |
| 1800 | 0.141437 | 0.255845 | 0.344155 | 0.000000 | 0.000000 | 0.000000 | 0.441437 | 0.072054 |
| 2000 | 0.142610 | 0.252235 | 0.347766 | 0.000000 | 0.000000 | 0.000000 | 0.442610 | 0.072603 |
| 2200 | 0.145227 | 0.249791 | 0.350209 | 0.000000 | 0.000000 | 0.000000 | 0.445227 | 0.072029 |
| 2235 | 0.141441 | 0.251979 | 0.348021 | 0.000000 | 0.000000 | 0.000000 | 0.441441 | 0.071543 |

Components are mean unweighted term values in the recent train window. Total includes the specified coefficients. Validation SFT is a token-weighted mean.

<!-- q4_align_open_v1 end -->

## Early gate check · q4_align_open_v1 · step 50

After the first low residual norms on the 9B model we added this validation diagnostic for all three runs. The 323 SkinCon validation images and 38 seen concepts are fixed. The check uses neither test data nor the linear probe. It does not select a checkpoint. The same BF16 delta is added in BF16 and separately in FP32. The wider sum tests only that last operation.

| Direction | Edits | Visual tokens | Gate logit min / mean / max | Max gate | Mean raw L2 | Nonzero delta tokens | Changed BF16 / FP32 tokens | Identical presence scores | Inside margin |
|---|---:|---:|---|---:|---:|---:|---:|---:|---:|
| all | 12,274 | 2,143,238 | -60 / -23.5 / -18.8 | 7.189e-09 | 3.104 | 2,143,238 | 4,036 / 1,749,128 | 12,274 | 12,273 |
| erase | 872 | 151,222 | -60 / -51.3 / -48.5 | 8.669e-22 | 3.689 | 151,222 | 2 / 2 | 872 | 871 |
| inject | 11,402 | 1,992,016 | -30.1 / -21.4 / -18.8 | 7.189e-09 | 3.059 | 1,992,016 | 4,034 / 1,749,126 | 11,402 | 11,402 |

Local aggregate `/225045038/CausalDDx/outputs/q4_align_open_v1_audit/gate_validation.json`. SHA-256 `6732f14afb1dba87a9969599b1f1f58cedcbdb3ab619d249b4b1dc4930b3bfcc`. [Validation and final-audit procedures](https://github.com/yuhos16/CausalDDx/blob/e6db89a/docs/STAGE1_EXECUTION.md).

### Replaying the changed coordinates · q9_align_open_v1

An exploratory replay after the original 9B audit checked all eight input shards. Across 646 images, 3 input coordinates were exactly zero. The smallest nonzero magnitude was 4.6566e-10. Each input is counted once before editing.

Of 31,008 edits, 144 changed at least one coordinate across 3 images. Repeating all 3 original batches containing these changes reproduced the probe decisions and every measured edit count exactly. Across edits, 144 changed coordinates started at zero and 0 started at a nonzero value. Maximum absolute change 9.099e-24. The same input coordinate can be counted once per edit. This check cannot establish clinical relevance.

Local record `/225045038/CausalDDx/outputs/q9_align_open_v1_audit/coordinate_replay.json`. SHA-256 `0d5d67a397fc910b9a236a4aab294abb90cb8f8d2964eed7e890266dea3c03ef`. [Reproduction code](https://github.com/yuhos16/CausalDDx/blob/133c645/scripts/replay_feature_changes.py).

<!-- mg4_align_open_v1 start -->
## Stage 1 joint training · mg4_align_open_v1

Last verified at 2026-12-15T14:58:48Z. Step 2,235/2,235. Duration 1.526 hours across launches. All 8 optimizer and RNG partitions are present. The 476 LoRA tensors are finite.

Latest `/225045038/CausalDDx/checkpoints/mg4_align_open_v1/step_0002235`. Best `/225045038/CausalDDx/checkpoints/mg4_align_open_v1/step_0001490`. Latest adapter SHA-256 `e1617645e521067c7d507488ab87581848422edf3a526c43d3e5e2617c7e8e78`.

Verified step 2,235 against the shared model state, standalone export and all 8 Adam partitions. The first and second moments are finite with nonnegative second moments, all optimizer counters agree, and every rank RNG archive passes its CRC check.

The operator contains 85,246,081 parameters in 33 tensors. Its SHA-256 is `4eb7bcd3462ced7e750b5ce5330988b5f9f66ca4a761d063cacc16cd49500ebb`. The standalone operator and the ZeRO model state match. All gradient norms were finite through this update. Maximum norm 9.16785.

Compared 16 original and precomputed projected feature sequences across all eight cards. The largest relative L2 difference was 0.0169967. The smallest mean token cosine similarity was 0.9998896.

The native input insertion check passed on every rank for D = 2560. All scattered visual values and untouched text embeddings matched exactly.

| Step | SFT | PAM | CF | Sparse | Invariance | Cycle | Total | Validation SFT |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 50 | 0.238147 | 0.283493 | 0.316508 | 0.000000 | 0.000000 | 0.000000 | 0.538147 | 0.118280 |
| 200 | 0.210273 | 0.288062 | 0.311938 | 0.000000 | 0.000000 | 0.000000 | 0.510273 | 0.080633 |
| 400 | 0.201087 | 0.329004 | 0.270996 | 0.000000 | 0.000000 | 0.000000 | 0.501087 | 0.077621 |
| 600 | 0.187710 | 0.478630 | 0.097889 | 0.002396 | 0.000791 | 0.000088 | 0.476625 | 0.074519 |
| 745 | 0.194852 | 0.462313 | 0.121433 | 0.001114 | 0.000191 | 0.000054 | 0.486997 | 0.079924 |
| 800 | 0.170605 | 0.438613 | 0.139063 | 0.001751 | 0.000812 | 0.000088 | 0.459972 | 0.075179 |
| 1000 | 0.167633 | 0.496009 | 0.084768 | 0.001060 | 0.000193 | 0.000056 | 0.458284 | 0.074038 |
| 1200 | 0.168350 | 0.478929 | 0.102677 | 0.000655 | 0.000254 | 0.000032 | 0.459342 | 0.073842 |
| 1400 | 0.168988 | 0.502178 | 0.070929 | 0.001156 | 0.000403 | 0.000028 | 0.455859 | 0.075694 |
| 1490 | 0.164786 | 0.495373 | 0.079873 | 0.000779 | 0.000233 | 0.000017 | 0.452615 | 0.073041 |
| 1600 | 0.147042 | 0.497318 | 0.083881 | 0.000376 | 0.000075 | 0.000009 | 0.437733 | 0.073349 |
| 1800 | 0.144897 | 0.509495 | 0.069654 | 0.000968 | 0.000105 | 0.000017 | 0.434690 | 0.074553 |
| 2000 | 0.145662 | 0.518316 | 0.054867 | 0.000589 | 0.000117 | 0.000011 | 0.432397 | 0.073410 |
| 2200 | 0.144478 | 0.524649 | 0.051072 | 0.000987 | 0.000157 | 0.000017 | 0.432571 | 0.073084 |
| 2235 | 0.149242 | 0.529675 | 0.048390 | 0.000416 | 0.000112 | 0.000013 | 0.438383 | 0.073282 |

Components are mean unweighted term values in the recent train window. Total includes the specified coefficients. Validation SFT is a token-weighted mean.

<!-- mg4_align_open_v1 end -->

Both 4B jobs use independent eight-rank ZeRO-2 groups, local model caches, optimizer files and 70-hour guards. Their training overlaps to fill gaps in Qwen3.5-4B utilization. Shared-state writes are serialized. Each run retains its own verified resume path in the TASK-003 runs map. The global pointer identifies the most recently published checkpoint. All original data order, optimization and thresholds are unchanged.

## Early gate check · mg4_align_open_v1 · step 50

After the first low residual norms on the 9B model we added this validation diagnostic for all three runs. The 323 SkinCon validation images and 38 seen concepts are fixed. The check uses neither test data nor the linear probe. It does not select a checkpoint. The same BF16 delta is added in BF16 and separately in FP32. The wider sum tests only that last operation.

| Direction | Edits | Visual tokens | Gate logit min / mean / max | Max gate | Mean raw L2 | Nonzero delta tokens | Changed BF16 / FP32 tokens | Identical presence scores | Inside margin |
|---|---:|---:|---|---:|---:|---:|---:|---:|---:|
| all | 12,274 | 3,142,144 | -69.5 / -26.7 / -11.3 | 1.222e-05 | 39.19 | 3,142,144 | 4,917 / 2,150,960 | 12,255 | 12,274 |
| erase | 872 | 223,232 | -69.5 / -57.5 / -44.8 | 3.685e-20 | 19.03 | 223,232 | 3 / 3 | 872 | 872 |
| inject | 11,402 | 2,918,912 | -37.8 / -24.4 / -11.3 | 1.222e-05 | 40.73 | 2,918,912 | 4,914 / 2,150,957 | 11,383 | 11,402 |

Local aggregate `/225045038/CausalDDx/outputs/mg4_align_open_v1_audit/gate_validation.json`. SHA-256 `c6d1b159ec9fc3977a3a96cf71726e9d2ce3a21bcaf4b13256d2d7e0674d396a`. [Validation and final-audit procedures](https://github.com/yuhos16/CausalDDx/blob/e6db89a/docs/STAGE1_EXECUTION.md).

## Comparing the training score with an independent probe on validation

An exploratory follow-up was prompted by the MedGemma validation losses at steps 400–800 and by the 9B terminal audit. For all three backbones we will use the same 323 SkinCon validation images, all 38 seen findings and steps 50, 745, 1,490 and 2,235. The existing gate will still use the terminal test audit only. There is no checkpoint selection. This comparison uses the same validation labels and the previously frozen probe files.

For each edit, read the operator's internal signed presence score and the independent linear classifier before and after the same edit. Report flips on a shared denominator where both readouts initially match the known label. The internal score must cross zero strictly. The independent probe uses its fixed positive threshold of greater than zero. A separate count requires the internal score to reach both signed margins of 0.3. Results are broken out by erase and inject because most targets are absent. The comparison is descriptive and uses no new training or clinical labels.

### Validation readouts · q9_align_open_v1

Both margin conditions and the number of changed sequences use all attempts in each direction. Flip rates use the same subset of targets on which both readouts were initially correct. Joint means that both readouts crossed to the requested opposite decision. The last column gives the independent probe result over its own initially correct targets. The same frozen probe and unedited probe decisions were verified across all four snapshots.

| Step | Direction | Feature sequence changed | Both margins | Internal flip | Probe flip | Joint flip | Probe flip on own denominator |
|---:|---|---:|---:|---:|---:|---:|---:|
| 50 | erase | 0.00 (0/872) | 0.00 (0/872) | 0.00 (0/504) | 0.00 (0/504) | 0.00 (0/504) | 0.00 (0/616) |
| 50 | inject | 0.00 (0/11,402) | 0.00 (0/11,402) | 0.00 (0/5,337) | 0.00 (0/5,337) | 0.00 (0/5,337) | 0.00 (0/10,970) |
| 745 | erase | 0.00 (0/872) | 0.00 (0/872) | 0.00 (0/417) | 0.00 (0/417) | 0.00 (0/417) | 0.00 (0/616) |
| 745 | inject | 0.00 (0/11,402) | 0.00 (0/11,402) | 0.00 (0/3,229) | 0.00 (0/3,229) | 0.00 (0/3,229) | 0.00 (0/10,970) |
| 1490 | erase | 0.00 (0/872) | 0.00 (0/872) | 0.00 (0/418) | 0.00 (0/418) | 0.00 (0/418) | 0.00 (0/616) |
| 1490 | inject | 0.00 (0/11,402) | 0.00 (0/11,402) | 0.00 (0/3,219) | 0.00 (0/3,219) | 0.00 (0/3,219) | 0.00 (0/10,970) |
| 2235 | erase | 0.00 (0/872) | 0.00 (0/872) | 0.00 (0/418) | 0.00 (0/418) | 0.00 (0/418) | 0.00 (0/616) |
| 2235 | inject | 0.00 (0/11,402) | 0.00 (0/11,402) | 0.00 (0/3,193) | 0.00 (0/3,193) | 0.00 (0/3,193) | 0.00 (0/10,970) |

At the final checkpoint the two readouts agreed with the starting label on 3,611 of 12,274 targets. Among these, 0 crossed the internal decision boundary, 0 changed the probe decision and 0 did both. These are validation results. The main audit uses a separate test split. The local records and their hashes are in the task state.

## 2026-12-15 14:10 UTC · IN_PROGRESS · MedGemma internal flips rarely transfer to the frozen probe at epoch 1

At the end of epoch 1 on the 323 validation images, the MedGemma internal score flipped on 10,687 of 10,823 eligible injections. The independent probe flipped on only 2 of the same 10,823 targets, with 2 joint flips. For erasure there were just 37 initially correct pairs out of 872 positives and neither readout flipped. Qwen3.5-4B had no flips among 1,322 eligible pairs and Qwen3.5-9B had no flips either. All baseline independent decisions and step 50 summaries were reproduced. Treat the MedGemma internal result as an operator diagnostic only. Final test and restricted gates remain unchanged.

## 2026-12-15 14:49 UTC · IN_PROGRESS · Qwen3.5-4B terminal publication verified after local shell exit

The older Qwen3.5-4B publisher exited 2 while closing its shell loop after it had pushed the final verified step in commit 2114191. I had updated the local script in place to track the two active training runs separately. The new script passes bash -n and exits 0 when restarted at the published terminal step. Training exited 0. No step or Git update was lost. The MedGemma publisher started with the updated file. Future live scripts will be replaced atomically.

```text
/225045038/.causalddx-local/session/publish_next_snapshots: line 19: unexpected EOF while looking for matching `''
```

## Qwen3.5-4B · independent intervention and localization audit

**Threshold check FAIL** on the available SkinCon split. Seen target flip 0.00% (goal >80%), seen co-occurring preservation 100.00% and pooled co-occurring preservation 100.00% (goal >92%). The decision uses seen target flips and pooled co-occurring preservation. Subgroup preservation and held-out transfer are reported separately. The missing Derm7pt and negative-region data limit the scope of this audit. A saved reference alone does not authorize the next training stage.

Frozen reference manifest `/225045038/CausalDDx/checkpoints/q4_align_open_v1/step_0002235/frozen_reference.json`. SHA-256 `dcddfd54cc2c91d2aae94b49af53fa6f9f69953a33cee7f52391e739c92cd5a9`. Frozen probe SHA-256 `7ff0985b71680cd5c62ef9e0b781fb0ca3cb1930a6d7f30f3dca63e24ddd2138`. Local aggregate `/225045038/CausalDDx/outputs/q4_align_open_v1_audit/audit.json` with SHA-256 `1fb827be97ea8b2071ebacb39e18b52b166daa8b0c8e4707e286742cc56c668e`.

Independent forward replay loaded the exported policy and operator with all parameters frozen on 8 ranks. Across 515 validation cases and 40,464 response tokens, the largest absolute difference from the end-of-training validation was 0 over all seven component means and the token-weighted language loss.

### SkinCon interventions

Each proportion reports percent and numerator/denominator. The primary target flip counts only originally correct probe decisions. Erase targets annotated positives. Inject targets annotated negatives. BAcc is averaged over concepts with both classes. A high flip rate can be driven by injection on common negatives, so both directions are shown.

| Target concepts | Probe BAcc % | Flip | Erase | Inject | All decision changes |
|---|---:|---:|---:|---:|---:|
| all (48) | 69.09 | 0.00 (0/29,443) | 0.00 (0/1,411) | 0.00 (0/28,032) | 0.00 (0/31,008) |
| seen (38) | 68.01 | 0.00 (0/23,245) | 0.00 (0/1,318) | 0.00 (0/21,927) | 0.00 (0/24,548) |
| unseen (10) | 73.21 | 0.00 (0/6,198) | 0.00 (0/93) | 0.00 (0/6,105) | 0.00 (0/6,460) |

Preservation means an unchanged probe decision. Other findings include every non-target. Co-occurring findings are annotated positives among them. The detected columns also require the initial probe to have detected the positive. Success requires a target flip from a correct baseline. A failed edit can trivially leave all other decisions unchanged.

| Targets | All others | Co-occurring | Detected | Co-occurring on success | Detected on success |
|---|---:|---:|---:|---:|---:|
| all | 100.00 (1,457,376/1,457,376) | 100.00 (94,282/94,282) | 100.00 (66,317/66,317) | – (0/0) | – (0/0) |
| seen | 100.00 (1,153,756/1,153,756) | 100.00 (74,395/74,395) | 100.00 (52,300/52,300) | – (0/0) | – (0/0) |
| unseen | 100.00 (303,620/303,620) | 100.00 (19,887/19,887) | 100.00 (14,017/14,017) | – (0/0) | – (0/0) |

#### Ten concepts held out of joint training

| Name | Positive cases | Probe BAcc % | Flip | Erase | Inject | Co-occurring preservation |
|---|---:|---:|---:|---:|---:|---:|
| Atrophy | 13 | 67.26 | 0.00 (0/613) | 0.00 (0/5) | 0.00 (0/608) | 100.00 (1,993/1,993) |
| Bulla | 15 | 82.38 | 0.00 (0/629) | 0.00 (0/10) | 0.00 (0/619) | 100.00 (1,991/1,991) |
| Exudate | 29 | 80.89 | 0.00 (0/613) | 0.00 (0/19) | 0.00 (0/594) | 100.00 (1,977/1,977) |
| Fissure | 7 | 85.09 | 0.00 (0/636) | 0.00 (0/5) | 0.00 (0/631) | 100.00 (1,999/1,999) |
| Pustule | 21 | 79.19 | 0.00 (0/616) | 0.00 (0/13) | 0.00 (0/603) | 100.00 (1,985/1,985) |
| Scar | 21 | 69.03 | 0.00 (0/604) | 0.00 (0/9) | 0.00 (0/595) | 100.00 (1,985/1,985) |
| Telangiectasia | 21 | 67.29 | 0.00 (0/611) | 0.00 (0/8) | 0.00 (0/603) | 100.00 (1,985/1,985) |
| Ulcer | 28 | 86.45 | 0.00 (0/626) | 0.00 (0/21) | 0.00 (0/605) | 100.00 (1,978/1,978) |
| Umbilicated | 9 | 54.38 | 0.00 (0/623) | 0.00 (0/1) | 0.00 (0/622) | 100.00 (1,997/1,997) |
| Vesicle | 9 | 60.17 | 0.00 (0/627) | 0.00 (0/2) | 0.00 (0/625) | 100.00 (1,997/1,997) |

### VGMED presence maps

The maximum attention cell center is the prediction. The enclosing rectangle uses cells at or above half the maximum attention. IoU uses the highest overlap with an annotated target box. Image-center pointing and full-frame IoU provide controls. The attention map precedes conditioning on edit direction. The release has no verified negative spatial targets, so exclusion maps cannot be scored.

| Modality | Queries | Pointing % | Center % | Mean IoU % | Full-frame IoU % |
|---|---:|---:|---:|---:|---:|
| all | 12,574 | 1.40 | 19.80 | 4.80 | 4.80 |
| ct | 1,754 | 0.80 | 12.83 | 4.32 | 4.32 |
| dermoscopy | 1,014 | 4.73 | 89.55 | 11.82 | 11.82 |
| endoscopy | 1,711 | 0.88 | 23.03 | 5.59 | 5.59 |
| fundus_photography | 1,009 | 0.00 | 8.92 | 2.33 | 2.33 |
| mr | 1,757 | 0.06 | 17.13 | 3.64 | 3.64 |
| pet | 1,697 | 0.00 | 8.13 | 0.62 | 0.62 |
| ultrasound | 1,699 | 1.94 | 22.54 | 5.34 | 5.34 |
| x_ray | 1,933 | 3.36 | 2.64 | 6.42 | 6.42 |

### Paired group intervals

Descriptive 95% percentile intervals use 10,000 draws with seed 2027. Each draw keeps questions from a common image or content group together. No training-seed or unobserved patient variation is included. An interval remains undefined if a draw lacks a denominator. Threshold decisions use the original point estimates.

| Targets | Flip % | Erase % | Inject % | Co-occurring preservation % | Preservation on success % |
|---|---:|---:|---:|---:|---:|
| all | [0.00, 0.00] | [0.00, 0.00] | [0.00, 0.00] | [100.00, 100.00] | Undefined (0 supported) |
| seen | [0.00, 0.00] | [0.00, 0.00] | [0.00, 0.00] | [100.00, 100.00] | Undefined (0 supported) |
| unseen | [0.00, 0.00] | [0.00, 0.00] | [0.00, 0.00] | [100.00, 100.00] | Undefined (0 supported) |

### Joint success for a single edit

The starting target decision must be correct and at least one other annotated positive must already be detected. The denominator counts each eligible target once. Joint success requires both a target flip and retention of every such detected positive. The first two columns share the same denominator. This is a secondary diagnostic. It does not affect the gate.

| Targets | Flip with peer | Joint success | Joint 95% interval | Joint erasure | Joint injection |
|---|---:|---:|---:|---:|---:|
| all | 0.00 (0/28,242) | 0.00 (0/28,242) | [0.00, 0.00] | 0.00 (0/1,262) | 0.00 (0/26,980) |
| seen | 0.00 (0/22,278) | 0.00 (0/22,278) | [0.00, 0.00] | 0.00 (0/1,175) | 0.00 (0/21,103) |
| unseen | 0.00 (0/5,964) | 0.00 (0/5,964) | [0.00, 0.00] | 0.00 (0/87) | 0.00 (0/5,877) |

The intervention analysis resamples 644 content groups. Localization resamples 12,252 original image paths, including all queries per path. Changes are percentage points over the control.

| VGMED metric | Estimate and interval % | Control % | Change [95% interval] |
|---|---:|---:|---:|
| Pointing vs. image center | 1.40 [1.18, 1.62] | 19.80 | -18.40 [-19.16, -17.66] |
| IoU vs. full frame | 4.80 [4.69, 4.92] | 4.80 | +0.00 [0.00, 0.00] |

### Sensitivity to possible training overlap

After excluding image matches, 602 SkinCon images in 600 groups remain, with 1,845 positive findings out of 28,896 targets. The same thresholds give **FAIL** on this subset. A separate calculation uses 12,571 VGMED queries on 12,250 image paths. We used the same frozen probe, operator, and predictions for both analyses. The restricted analysis uses the image review lock `b4f0d1ca77e7be97cee798fd23b613f3d4b9dd83873f61e29a99a0c5b49fdcca`. Aggregate SHA-256 `d1c50787e99e5d577d4faf270b4a30881822187a1d8d45fe112fb94639dd7698`.

| Targets | Probe BAcc % | Flip % [95% interval] | Erase | Inject | Preservation % [95% interval] | Joint success % [95% interval] |
|---|---:|---:|---:|---:|---:|---:|
| all | 68.99 | 0.00 [0.00, 0.00] | 0.00 (0/1,288) | 0.00 (0/26,144) | 100.00 [100.00, 100.00] | 0.00 [0.00, 0.00] |
| seen | 68.01 | 0.00 [0.00, 0.00] | 0.00 (0/1,205) | 0.00 (0/20,452) | 100.00 [100.00, 100.00] | 0.00 [0.00, 0.00] |
| unseen | 72.71 | 0.00 [0.00, 0.00] | 0.00 (0/83) | 0.00 (0/5,692) | 100.00 [100.00, 100.00] | 0.00 [0.00, 0.00] |

| VGMED metric | Estimate and interval % | Control % | Change [95% interval] |
|---|---:|---:|---:|
| Pointing vs. image center | 1.40 [1.19, 1.62] | 19.79 | -18.39 [-19.15, -17.65] |
| IoU vs. full frame | 4.80 [4.68, 4.92] | 4.80 | +0.00 [0.00, 0.00] |

### Does editing the named finding change its own probe more often?

The same probe is read on the same image after a targeted edit and after every other edit in the same direction. Average the alternative flips for each target first, then average across eligible targets. The target decision must be correct before editing and at least one other finding must share its annotated polarity. Seen or held-out refers to the probe being read. The alternative edits may use either set. Differences use target minus alternative in percentage points with paired image-group intervals. This diagnostic does not affect the threshold check.

| Evaluation | Readout | Direction | Eligible targets | Other edits | Target flip % | Other edit flip % | Difference [95% interval] |
|---|---|---|---:|---:|---:|---:|---:|
| Full | all | erase | 1,404 | 3,583 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Full | all | inject | 28,032 | 1,231,520 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Full | seen | erase | 1,311 | 3,245 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Full | seen | inject | 21,927 | 963,231 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Full | unseen | erase | 93 | 338 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Full | unseen | inject | 6,105 | 268,289 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Restricted | all | erase | 1,282 | 3,191 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Restricted | all | inject | 26,144 | 1,149,585 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Restricted | seen | erase | 1,199 | 2,891 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Restricted | seen | inject | 20,452 | 899,225 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Restricted | unseen | erase | 83 | 300 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Restricted | unseen | inject | 5,692 | 250,360 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |

### Effective visual edits

This diagnostic was added after observing the early 9B losses and before scoring any frozen operator. We count all attempted edits, including initially wrong probe decisions. Each valid visual token counts once per attempt. The changed counts require a difference after BF16 addition. The rounding column counts tokens with a nonzero residual and no change after addition. The last column counts individual coordinates. A probe decision change on an identical sequence fails the audit.

| Cohort | Targets | Direction | Unchanged edits / attempted | Zero gates / valid tokens | Mean / max gate | Lost to rounding | Changed tokens | Changed coordinates / total |
|---|---|---|---:|---:|---:|---:|---:|---:|
| Full | all | all | 30,179 / 31,008 | 0 / 5,308,848 | 1.2e-10 / 7.57e-10 | 5,307,927 | 921 | 921 / 13,590,650,880 |
| Full | all | erase | 1,999 / 2,006 | 0 / 344,573 | 1.09e-23 / 7.11e-23 | 344,566 | 7 | 7 / 882,106,880 |
| Full | all | inject | 28,180 / 29,002 | 0 / 4,964,275 | 1.29e-10 / 7.57e-10 | 4,963,361 | 914 | 914 / 12,708,544,000 |
| Full | seen | erase | 1,826 / 1,833 | 0 / 315,428 | 1.09e-23 / 7.11e-23 | 315,421 | 7 | 7 / 807,495,680 |
| Full | seen | inject | 22,075 / 22,715 | 0 / 3,887,410 | 1.29e-10 / 7.57e-10 | 3,886,698 | 712 | 712 / 9,951,769,600 |
| Full | unseen | erase | 173 / 173 | 0 / 29,145 | 1.08e-23 / 5.54e-23 | 29,145 | 0 | 0 / 74,611,200 |
| Full | unseen | inject | 6,105 / 6,287 | 0 / 1,076,865 | 1.3e-10 / 7.57e-10 | 1,076,663 | 202 | 202 / 2,756,774,400 |
| Restricted | all | all | 28,111 / 28,896 | 0 / 4,951,584 | 1.21e-10 / 7.57e-10 | 4,950,707 | 877 | 877 / 12,676,055,040 |
| Restricted | all | erase | 1,838 / 1,845 | 0 / 317,292 | 1.09e-23 / 7.11e-23 | 317,285 | 7 | 7 / 812,267,520 |
| Restricted | all | inject | 26,273 / 27,051 | 0 / 4,634,292 | 1.29e-10 / 7.57e-10 | 4,633,422 | 870 | 870 / 11,863,787,520 |
| Restricted | seen | erase | 1,682 / 1,689 | 0 / 290,805 | 1.1e-23 / 7.11e-23 | 290,798 | 7 | 7 / 744,460,800 |
| Restricted | seen | inject | 20,581 / 21,187 | 0 / 3,629,199 | 1.29e-10 / 7.57e-10 | 3,628,521 | 678 | 678 / 9,290,749,440 |
| Restricted | unseen | erase | 156 / 156 | 0 / 26,487 | 1.08e-23 / 5.54e-23 | 26,487 | 0 | 0 / 67,806,720 |
| Restricted | unseen | inject | 5,692 / 5,864 | 0 / 1,005,093 | 1.3e-10 / 7.57e-10 | 1,004,901 | 192 | 192 / 2,573,038,080 |

In 30,179 attempts the input was identical after editing. Interpret preservation alongside actual target flips and joint success.

### Replaying the changed coordinates · q4_align_open_v1

An exploratory replay after the original 9B audit checked all eight input shards. Across 646 images, 3 input coordinates were exactly zero. The smallest nonzero magnitude was 4.6566e-10. Each input is counted once before editing.

Of 31,008 edits, 829 changed at least one coordinate across 20 images. Repeating all 20 original batches containing these changes reproduced the probe decisions and every measured edit count exactly. Across edits, 144 changed coordinates started at zero and 777 started at a nonzero value. Maximum absolute change 5.8208e-11. The same input coordinate can be counted once per edit. This check cannot establish clinical relevance.

Local record `/225045038/CausalDDx/outputs/q4_align_open_v1_audit/coordinate_replay.json`. SHA-256 `bbc348df1a5ed4bb8d1d8327e7f9bfc388cbff4dc207bf64f65cfe384e457bb9`. [Reproduction code](https://github.com/yuhos16/CausalDDx/blob/133c645/scripts/replay_feature_changes.py).

### Validation readouts · q4_align_open_v1

Both margin conditions and the number of changed sequences use all attempts in each direction. Flip rates use the same subset of targets on which both readouts were initially correct. Joint means that both readouts crossed to the requested opposite decision. The last column gives the independent probe result over its own initially correct targets. The same frozen probe and unedited probe decisions were verified across all four snapshots.

| Step | Direction | Feature sequence changed | Both margins | Internal flip | Probe flip | Joint flip | Probe flip on own denominator |
|---:|---|---:|---:|---:|---:|---:|---:|
| 50 | erase | 0.23 (2/872) | 0.00 (0/872) | 0.00 (0/427) | 0.00 (0/427) | 0.00 (0/427) | 0.00 (0/622) |
| 50 | inject | 28.99 (3,306/11,402) | 0.00 (0/11,402) | 0.00 (0/882) | 0.00 (0/882) | 0.00 (0/882) | 0.00 (0/10,992) |
| 745 | erase | 0.23 (2/872) | 0.00 (0/872) | 0.00 (0/488) | 0.00 (0/488) | 0.00 (0/488) | 0.00 (0/622) |
| 745 | inject | 5.90 (673/11,402) | 0.00 (0/11,402) | 0.00 (0/834) | 0.00 (0/834) | 0.00 (0/834) | 0.00 (0/10,992) |
| 1490 | erase | 0.23 (2/872) | 0.00 (0/872) | 0.00 (0/489) | 0.00 (0/489) | 0.00 (0/489) | 0.00 (0/622) |
| 1490 | inject | 1.87 (213/11,402) | 0.00 (0/11,402) | 0.00 (0/833) | 0.00 (0/833) | 0.00 (0/833) | 0.00 (0/10,992) |
| 2235 | erase | 0.23 (2/872) | 0.00 (0/872) | 0.00 (0/489) | 0.00 (0/489) | 0.00 (0/489) | 0.00 (0/622) |
| 2235 | inject | 0.93 (106/11,402) | 0.00 (0/11,402) | 0.00 (0/831) | 0.00 (0/831) | 0.00 (0/831) | 0.00 (0/10,992) |

At the final checkpoint the two readouts agreed with the starting label on 1,320 of 12,274 targets. Among these, 0 crossed the internal decision boundary, 0 changed the probe decision and 0 did both. These are validation results. The main audit uses a separate test split. The local records and their hashes are in the task state.

## MedGemma-4B · independent intervention and localization audit

**Threshold check FAIL** on the available SkinCon split. Seen target flip 0.00% (goal >80%), seen co-occurring preservation 100.00% and pooled co-occurring preservation 100.00% (goal >92%). The decision uses seen target flips and pooled co-occurring preservation. Subgroup preservation and held-out transfer are reported separately. The missing Derm7pt and negative-region data limit the scope of this audit. A saved reference alone does not authorize the next training stage.

Frozen reference manifest `/225045038/CausalDDx/checkpoints/mg4_align_open_v1/step_0002235/frozen_reference.json`. SHA-256 `93d0165c7fc6fbf18383ebb66abac483c1e39d6d1e435b46870137c6c0140fe4`. Frozen probe SHA-256 `988807a21dc967f7c59fd9629aac3e0474d3bfde7bc67c2e41e2df42017cba41`. Local aggregate `/225045038/CausalDDx/outputs/mg4_align_open_v1_audit/audit.json` with SHA-256 `c414e697e5384a6632668cf4363cd56cbd360327dbf99e3be187fbf8a45cb8c2`.

Independent forward replay loaded the exported policy and operator with all parameters frozen on 8 ranks. Across 515 validation cases and 40,008 response tokens, the largest absolute difference from the end-of-training validation was 0 over all seven component means and the token-weighted language loss.

### SkinCon interventions

Each proportion reports percent and numerator/denominator. The primary target flip counts only originally correct probe decisions. Erase targets annotated positives. Inject targets annotated negatives. BAcc is averaged over concepts with both classes. A high flip rate can be driven by injection on common negatives, so both directions are shown.

| Target concepts | Probe BAcc % | Flip | Erase | Inject | All decision changes |
|---|---:|---:|---:|---:|---:|
| all (48) | 68.12 | 0.00 (0/29,525) | 0.00 (0/1,410) | 0.00 (0/28,115) | 0.01 (3/31,008) |
| seen (38) | 67.30 | 0.00 (0/23,289) | 0.00 (0/1,325) | 0.00 (0/21,964) | 0.01 (3/24,548) |
| unseen (10) | 71.23 | 0.00 (0/6,236) | 0.00 (0/85) | 0.00 (0/6,151) | 0.00 (0/6,460) |

Preservation means an unchanged probe decision. Other findings include every non-target. Co-occurring findings are annotated positives among them. The detected columns also require the initial probe to have detected the positive. Success requires a target flip from a correct baseline. A failed edit can trivially leave all other decisions unchanged.

| Targets | All others | Co-occurring | Detected | Co-occurring on success | Detected on success |
|---|---:|---:|---:|---:|---:|
| all | 99.99 (1,457,239/1,457,376) | 100.00 (94,282/94,282) | 100.00 (66,270/66,270) | – (0/0) | – (0/0) |
| seen | 99.99 (1,153,649/1,153,756) | 100.00 (74,395/74,395) | 100.00 (52,255/52,255) | – (0/0) | – (0/0) |
| unseen | 99.99 (303,590/303,620) | 100.00 (19,887/19,887) | 100.00 (14,015/14,015) | – (0/0) | – (0/0) |

#### Ten concepts held out of joint training

| Name | Positive cases | Probe BAcc % | Flip | Erase | Inject | Co-occurring preservation |
|---|---:|---:|---:|---:|---:|---:|
| Atrophy | 13 | 64.28 | 0.00 (0/623) | 0.00 (0/4) | 0.00 (0/619) | 100.00 (1,993/1,993) |
| Bulla | 15 | 72.78 | 0.00 (0/631) | 0.00 (0/7) | 0.00 (0/624) | 100.00 (1,991/1,991) |
| Exudate | 29 | 77.69 | 0.00 (0/614) | 0.00 (0/17) | 0.00 (0/597) | 100.00 (1,977/1,977) |
| Fissure | 7 | 70.96 | 0.00 (0/636) | 0.00 (0/3) | 0.00 (0/633) | 100.00 (1,999/1,999) |
| Pustule | 21 | 77.37 | 0.00 (0/622) | 0.00 (0/12) | 0.00 (0/610) | 100.00 (1,985/1,985) |
| Scar | 21 | 77.21 | 0.00 (0/620) | 0.00 (0/12) | 0.00 (0/608) | 100.00 (1,985/1,985) |
| Telangiectasia | 21 | 65.31 | 0.00 (0/615) | 0.00 (0/7) | 0.00 (0/608) | 100.00 (1,985/1,985) |
| Ulcer | 28 | 80.69 | 0.00 (0/618) | 0.00 (0/18) | 0.00 (0/600) | 100.00 (1,978/1,978) |
| Umbilicated | 9 | 65.80 | 0.00 (0/629) | 0.00 (0/3) | 0.00 (0/626) | 100.00 (1,997/1,997) |
| Vesicle | 9 | 60.25 | 0.00 (0/628) | 0.00 (0/2) | 0.00 (0/626) | 100.00 (1,997/1,997) |

### VGMED presence maps

The maximum attention cell center is the prediction. The enclosing rectangle uses cells at or above half the maximum attention. IoU uses the highest overlap with an annotated target box. Image-center pointing and full-frame IoU provide controls. The attention map precedes conditioning on edit direction. The release has no verified negative spatial targets, so exclusion maps cannot be scored.

| Modality | Queries | Pointing % | Center % | Mean IoU % | Full-frame IoU % |
|---|---:|---:|---:|---:|---:|
| all | 12,574 | 0.41 | 19.80 | 0.02 | 4.80 |
| ct | 1,754 | 0.46 | 12.83 | 0.01 | 4.32 |
| dermoscopy | 1,014 | 0.10 | 89.55 | 0.00 | 11.82 |
| endoscopy | 1,711 | 0.23 | 23.03 | 0.01 | 5.59 |
| fundus_photography | 1,009 | 0.00 | 8.92 | 0.00 | 2.33 |
| mr | 1,757 | 0.00 | 17.13 | 0.00 | 3.64 |
| pet | 1,697 | 0.00 | 8.13 | 0.00 | 0.62 |
| ultrasound | 1,699 | 0.18 | 22.54 | 0.00 | 5.34 |
| x_ray | 1,933 | 1.81 | 2.64 | 0.07 | 6.42 |

### Paired group intervals

Descriptive 95% percentile intervals use 10,000 draws with seed 2027. Each draw keeps questions from a common image or content group together. No training-seed or unobserved patient variation is included. An interval remains undefined if a draw lacks a denominator. Threshold decisions use the original point estimates.

| Targets | Flip % | Erase % | Inject % | Co-occurring preservation % | Preservation on success % |
|---|---:|---:|---:|---:|---:|
| all | [0.00, 0.00] | [0.00, 0.00] | [0.00, 0.00] | [100.00, 100.00] | Undefined (0 supported) |
| seen | [0.00, 0.00] | [0.00, 0.00] | [0.00, 0.00] | [100.00, 100.00] | Undefined (0 supported) |
| unseen | [0.00, 0.00] | [0.00, 0.00] | [0.00, 0.00] | [100.00, 100.00] | Undefined (0 supported) |

### Joint success for a single edit

The starting target decision must be correct and at least one other annotated positive must already be detected. The denominator counts each eligible target once. Joint success requires both a target flip and retention of every such detected positive. The first two columns share the same denominator. This is a secondary diagnostic. It does not affect the gate.

| Targets | Flip with peer | Joint success | Joint 95% interval | Joint erasure | Joint injection |
|---|---:|---:|---:|---:|---:|
| all | 0.00 (0/28,174) | 0.00 (0/28,174) | [0.00, 0.00] | 0.00 (0/1,281) | 0.00 (0/26,893) |
| seen | 0.00 (0/22,210) | 0.00 (0/22,210) | [0.00, 0.00] | 0.00 (0/1,199) | 0.00 (0/21,011) |
| unseen | 0.00 (0/5,964) | 0.00 (0/5,964) | [0.00, 0.00] | 0.00 (0/82) | 0.00 (0/5,882) |

The intervention analysis resamples 644 content groups. Localization resamples 12,252 original image paths, including all queries per path. Changes are percentage points over the control.

| VGMED metric | Estimate and interval % | Control % | Change [95% interval] |
|---|---:|---:|---:|
| Pointing vs. image center | 0.41 [0.29, 0.52] | 19.80 | -19.40 [-20.15, -18.66] |
| IoU vs. full frame | 0.02 [0.01, 0.02] | 4.80 | -4.79 [-4.91, -4.67] |

### Sensitivity to possible training overlap

After excluding image matches, 602 SkinCon images in 600 groups remain, with 1,845 positive findings out of 28,896 targets. The same thresholds give **FAIL** on this subset. A separate calculation uses 12,571 VGMED queries on 12,250 image paths. We used the same frozen probe, operator, and predictions for both analyses. The restricted analysis uses the image review lock `b4f0d1ca77e7be97cee798fd23b613f3d4b9dd83873f61e29a99a0c5b49fdcca`. Aggregate SHA-256 `0415d74c197bdcfafe96ddbe9a3f22f721c8b29c61ba486324ea4fe68659afb8`.

| Targets | Probe BAcc % | Flip % [95% interval] | Erase | Inject | Preservation % [95% interval] | Joint success % [95% interval] |
|---|---:|---:|---:|---:|---:|---:|
| all | 68.22 | 0.00 [0.00, 0.00] | 0.00 (0/1,287) | 0.00 (0/26,226) | 100.00 [100.00, 100.00] | 0.00 [0.00, 0.00] |
| seen | 67.48 | 0.00 [0.00, 0.00] | 0.00 (0/1,211) | 0.00 (0/20,490) | 100.00 [100.00, 100.00] | 0.00 [0.00, 0.00] |
| unseen | 71.04 | 0.00 [0.00, 0.00] | 0.00 (0/76) | 0.00 (0/5,736) | 100.00 [100.00, 100.00] | 0.00 [0.00, 0.00] |

| VGMED metric | Estimate and interval % | Control % | Change [95% interval] |
|---|---:|---:|---:|
| Pointing vs. image center | 0.41 [0.30, 0.52] | 19.79 | -19.39 [-20.14, -18.65] |
| IoU vs. full frame | 0.02 [0.01, 0.02] | 4.80 | -4.79 [-4.90, -4.67] |

### Does editing the named finding change its own probe more often?

The same probe is read on the same image after a targeted edit and after every other edit in the same direction. Average the alternative flips for each target first, then average across eligible targets. The target decision must be correct before editing and at least one other finding must share its annotated polarity. Seen or held-out refers to the probe being read. The alternative edits may use either set. Differences use target minus alternative in percentage points with paired image-group intervals. This diagnostic does not affect the threshold check.

| Evaluation | Readout | Direction | Eligible targets | Other edits | Target flip % | Other edit flip % | Difference [95% interval] |
|---|---|---|---:|---:|---:|---:|---:|
| Full | all | erase | 1,402 | 3,547 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Full | all | inject | 28,115 | 1,235,184 | 0.00 | 0.00 | -0.00 [-0.00, 0.00] |
| Full | seen | erase | 1,317 | 3,233 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Full | seen | inject | 21,964 | 964,859 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Full | unseen | erase | 85 | 314 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Full | unseen | inject | 6,151 | 270,325 | 0.00 | 0.00 | -0.00 [-0.00, 0.00] |
| Restricted | all | erase | 1,280 | 3,157 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Restricted | all | inject | 26,226 | 1,153,197 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Restricted | seen | erase | 1,204 | 2,878 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Restricted | seen | inject | 20,490 | 900,887 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Restricted | unseen | erase | 76 | 279 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |
| Restricted | unseen | inject | 5,736 | 252,310 | 0.00 | 0.00 | +0.00 [0.00, 0.00] |

### Effective visual edits

This diagnostic was added after observing the early 9B losses and before scoring any frozen operator. We count all attempted edits, including initially wrong probe decisions. Each valid visual token counts once per attempt. The changed counts require a difference after BF16 addition. The rounding column counts tokens with a nonzero residual and no change after addition. The last column counts individual coordinates. A probe decision change on an identical sequence fails the audit.

| Cohort | Targets | Direction | Unchanged edits / attempted | Zero gates / valid tokens | Mean / max gate | Lost to rounding | Changed tokens | Changed coordinates / total |
|---|---|---|---:|---:|---:|---:|---:|---:|
| Full | all | all | 2,004 / 31,008 | 7,776,572 / 7,938,048 | 0.005 / 1 | 119,272 | 42,204 | 101,977,295 / 20,321,402,880 |
| Full | all | erase | 2,004 / 2,006 | 511,495 / 513,536 | 1.13e-09 / 0.000572 | 2,039 | 2 | 24 / 1,314,652,160 |
| Full | all | inject | 0 / 29,002 | 7,265,077 / 7,424,512 | 0.00534 / 1 | 117,233 | 42,202 | 101,977,271 / 19,006,750,720 |
| Full | seen | erase | 1,831 / 1,833 | 467,389 / 469,248 | 1.23e-09 / 0.000572 | 1,857 | 2 | 24 / 1,201,274,880 |
| Full | seen | inject | 0 / 22,715 | 5,677,083 / 5,815,040 | 0.00541 / 1 | 104,290 | 33,667 | 81,053,615 / 14,886,502,400 |
| Full | unseen | erase | 173 / 173 | 44,106 / 44,288 | 5.44e-31 / 2.38e-26 | 182 | 0 | 0 / 113,377,280 |
| Full | unseen | inject | 0 / 6,287 | 1,587,994 / 1,609,472 | 0.00508 / 1 | 12,943 | 8,535 | 20,923,656 / 4,120,248,320 |
| Restricted | all | all | 1,843 / 28,896 | 7,249,403 / 7,397,376 | 0.00494 / 1 | 109,201 | 38,772 | 93,870,842 / 18,937,282,560 |
| Restricted | all | erase | 1,843 / 1,845 | 470,450 / 472,320 | 1.22e-09 / 0.000572 | 1,868 | 2 | 24 / 1,209,139,200 |
| Restricted | all | inject | 0 / 27,051 | 6,778,953 / 6,925,056 | 0.00527 / 1 | 107,333 | 38,770 | 93,870,818 / 17,728,143,360 |
| Restricted | seen | erase | 1,687 / 1,689 | 430,678 / 432,384 | 1.34e-09 / 0.000572 | 1,704 | 2 | 24 / 1,106,903,040 |
| Restricted | seen | inject | 0 / 21,187 | 5,297,175 / 5,423,872 | 0.00534 / 1 | 95,796 | 30,901 | 74,548,426 / 13,885,112,320 |
| Restricted | unseen | erase | 156 / 156 | 39,772 / 39,936 | 6.02e-31 / 2.38e-26 | 164 | 0 | 0 / 102,236,160 |
| Restricted | unseen | inject | 0 / 5,864 | 1,481,778 / 1,501,184 | 0.00503 / 1 | 11,537 | 7,869 | 19,322,392 / 3,843,031,040 |

In 2,004 attempts the input was identical after editing. Interpret preservation alongside actual target flips and joint success.

### Replaying the changed coordinates · mg4_align_open_v1

An exploratory replay after the original 9B audit checked all eight input shards. Across 646 images, 3 input coordinates were exactly zero. The smallest nonzero magnitude was 1.8626e-09. Each input is counted once before editing.

Of 31,008 edits, 29,004 changed at least one coordinate across 646 images. Repeating all 326 original batches containing these changes reproduced the probe decisions and every measured edit count exactly. Across edits, 0 changed coordinates started at zero and 101,977,295 started at a nonzero value. Maximum absolute change 0.30371. The same input coordinate can be counted once per edit. This check cannot establish clinical relevance.

Local record `/225045038/CausalDDx/outputs/mg4_align_open_v1_audit/coordinate_replay.json`. SHA-256 `1a5b224986b0895e42bf5d71a12dd7f86dbe641ebba191684cc8586f3f3f510a`. [Reproduction code](https://github.com/yuhos16/CausalDDx/blob/133c645/scripts/replay_feature_changes.py).

### Validation readouts · mg4_align_open_v1

Both margin conditions and the number of changed sequences use all attempts in each direction. Flip rates use the same subset of targets on which both readouts were initially correct. Joint means that both readouts crossed to the requested opposite decision. The last column gives the independent probe result over its own initially correct targets. The same frozen probe and unedited probe decisions were verified across all four snapshots.

| Step | Direction | Feature sequence changed | Both margins | Internal flip | Probe flip | Joint flip | Probe flip on own denominator |
|---:|---|---:|---:|---:|---:|---:|---:|
| 50 | erase | 0.34 (3/872) | 0.00 (0/872) | 0.00 (0/422) | 0.00 (0/422) | 0.00 (0/422) | 0.00 (0/618) |
| 50 | inject | 26.42 (3,012/11,402) | 0.00 (0/11,402) | 0.00 (0/2,469) | 0.00 (0/2,469) | 0.00 (0/2,469) | 0.00 (0/10,992) |
| 745 | erase | 0.00 (0/872) | 0.00 (0/872) | 0.00 (0/37) | 0.00 (0/37) | 0.00 (0/37) | 0.00 (0/618) |
| 745 | inject | 100.00 (11,402/11,402) | 24.53 (2,797/11,402) | 98.74 (10,687/10,823) | 0.02 (2/10,823) | 0.02 (2/10,823) | 0.05 (5/10,992) |
| 1490 | erase | 0.00 (0/872) | 0.00 (0/872) | – (0/0) | – (0/0) | – (0/0) | 0.00 (0/618) |
| 1490 | inject | 100.00 (11,402/11,402) | 41.75 (4,760/11,402) | 100.00 (10,992/10,992) | 0.00 (0/10,992) | 0.00 (0/10,992) | 0.00 (0/10,992) |
| 2235 | erase | 0.00 (0/872) | 0.00 (0/872) | – (0/0) | – (0/0) | – (0/0) | 0.00 (0/618) |
| 2235 | inject | 100.00 (11,402/11,402) | 54.58 (6,223/11,402) | 99.71 (10,955/10,987) | 0.00 (0/10,987) | 0.00 (0/10,987) | 0.00 (0/10,992) |

At the final checkpoint the two readouts agreed with the starting label on 10,987 of 12,274 targets. Among these, 10,955 crossed the internal decision boundary, 0 changed the probe decision and 0 did both. These are validation results. The main audit uses a separate test split. The local records and their hashes are in the task state.
