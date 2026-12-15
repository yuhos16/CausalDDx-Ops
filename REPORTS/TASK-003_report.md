# TASK-003 · Stage 1 alignment and independent probe audit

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

Sampling started at 2026-12-14T20:56:22 UTC. This snapshot ends at 2026-12-15T13:18:24 UTC. Every 10 seconds the executor sampled hardware GPU utilization and memory use with nvidia-smi. The audit weights the prior sample by the elapsed interval. It excludes gaps longer than 30 seconds. The rolling minimum uses only complete 60-minute windows. Memory use is reported separately. These hardware counters do not measure model accuracy or effective FLOPS.

| GPU | Session mean % | Lowest 60 min mean % | Last 60 min mean % | Longest continuous below 70% (min) | Mean VRAM % | Gaps |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 80.25 | 65.56 | 90.02 | 7.17 | 86.11 | 0 |
| 1 | 81.39 | 70.31 | 90.00 | 7.33 | 86.53 | 0 |
| 2 | 81.19 | 68.68 | 90.45 | 7.33 | 86.31 | 0 |
| 3 | 80.93 | 68.59 | 89.96 | 7.17 | 86.39 | 0 |
| 4 | 82.33 | 67.60 | 90.19 | 7.33 | 78.44 | 0 |
| 5 | 83.15 | 67.31 | 90.00 | 7.17 | 74.48 | 0 |
| 6 | 82.79 | 68.50 | 88.61 | 7.17 | 78.33 | 0 |
| 7 | 83.29 | 68.89 | 90.68 | 7.33 | 71.94 | 0 |

### Supplemental one-second utilization record

This independent series runs from 2026-12-14T23:46:58 to 2026-12-15T13:18:32 UTC. It starts during Outcome GRPO and excludes the earlier discovery, setup and restart periods. The full ten-second series above retains those periods. Both audits weight utilization by elapsed time and exclude gaps over 30 seconds.

| GPU | Samples | Mean % | Lowest 60 min mean % | Last 60 min mean % | Longest below 70% (s) | Gaps |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 48,605 | 81.70 | 66.56 | 89.44 | 164.14 | 0 |
| 1 | 48,605 | 82.74 | 68.22 | 90.42 | 147.31 | 0 |
| 2 | 48,605 | 82.99 | 67.46 | 90.27 | 153.37 | 0 |
| 3 | 48,605 | 82.09 | 68.80 | 89.62 | 153.37 | 0 |
| 4 | 48,605 | 84.23 | 67.81 | 89.95 | 169.45 | 0 |
| 5 | 48,605 | 84.76 | 67.58 | 89.99 | 143.37 | 0 |
| 6 | 48,605 | 84.58 | 68.71 | 88.76 | 169.45 | 0 |
| 7 | 48,605 | 85.33 | 68.63 | 89.94 | 147.31 | 0 |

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
