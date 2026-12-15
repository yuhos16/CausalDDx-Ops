# TASK-002 · Supervised and reinforcement learning baselines

## Cross-split image review · 2026-12-15T08:19:29Z

**The unfiltered cohorts have evidence of image overlap.** The extended local feature search supersedes the first fixed-crop screen. There are 335 distinct pairs with geometric support, involving 274 training and 310 held-out paths. We also retained one unresolved grid candidate. Shared illustrations or templates may account for some matches. No patient identifier was recovered.

A locked sensitivity cohort keeps 654 of 656 DDI images, 2,754 of 3,000 Fitzpatrick17k images, 602 of 646 SkinCon images and 12,571 of 12,574 VGMED queries. It keeps all 720 MedThinkVQA and 607 IU-Xray questions. The exclusion list was frozen without reading affected prediction values. The same mask applies to every matching arm. Original scores remain in the leaderboard to document the full experiments. Use the [paired restricted-cohort analysis](TASK-002_overlap.md) alongside the original figures. Patient-level independence cannot be verified.

The locked 47,651-example training cohort is unchanged. Of 515 validation cases, 498 have no flagged image. For each arm the reported reference uses the final scheduled update, with no held-out checkpoint selection. Training trajectories on the original validation subset remain provisional. See the [integrity inventory](../INVENTORY/DATASETS.md) for coverage and limitations.

## Initial handoff

- Source code 8740695. Roots `/225045038/CausalDDx` and `/225045038/models`. GPU 0–7 are finishing the length and coordinate controls and IU-Xray baselines for the matched comparisons. Frozen vision extraction and training follow on the same eight cards.
- Training has 47,651 rows, including 45,000 Derm1M, 2,181 SkinCon and 470 IU-Xray. Validation has 515. The cohort has 130 unique lowercase observation strings across sources. See the [audited data inventory](../INVENTORY/DATASETS.md). Both backbone tokenization checks passed. No prior performance was used to choose a checkpoint.
- Local training manifest SHA-256 `4919413e07ab930e66d5ba40eae90f3decfb8fe3e2fddb1aa0c058104252d4c7`. No input text or response contains the ten held-out terms or their filtered aliases. The official Derm7pt download returned `HTTP/1.1 401 Unauthorized`. This excludes its training, validation and evaluation endpoints. SkinCon grouping uses image content. Report-derived IU-Xray labels are weak. See [task 001](TASK-001_report.md) for unrestricted and restricted resource status.
- Planned common 9B setup uses BF16 and rank-32 LoRA with alpha 64, a frozen visual encoder, three SFT epochs, global batch 64, and a constant learning rate of 0.0002. ZeRO-2 partitions optimizer state. The fixed-size final batch resamples 29 examples per epoch. All runs use the 70-hour guard. Checkpoints are local.
- Each GRPO branch starts from the same final SFT adapter. Four vLLM replicas generate eight samples each for 32 prompts globally at temperature 0.8 with a 512-token cap. Four training ranks update the policy with learning rate 0.000005, KL coefficient 0.02 and 2,000 steps per branch. The rollout queue is one update deep. Clipped ratios use stored sampling log probabilities.
- The outcome branch uses exact case-insensitive answer accuracy and 0.1 for parseable format. The occlusion branch adds a token-localized, group-normalized step signal with weight 0.5. Each log ratio sums evidence-token log probabilities under the fixed SFT reference on original versus normalized gray inputs. The two conditions share the same textual prefix and completion. No sign reversal is applied to absent findings.
- Training curves include positive F1 and negative specificity on fixed, presampled SkinCon validation queries. Final metrics query all 48 findings separately on every test image. For MedThinkVQA majority voting, take prefixes of lengths 1, 2, 4, 8 and 16 from each 16-sample group. Invalid votes abstain and ties go to the earliest valid sample. A case with no valid vote is incorrect.

No checkpoint or training outcome is claimed in this opening entry.

## GPU utilization audit

Sampling started at 2026-12-14T20:56:22 UTC. This snapshot ends at 2026-12-14T21:56:23 UTC. Every 10 seconds the executor sampled hardware GPU utilization and memory use with nvidia-smi. The audit weights the prior sample by the elapsed interval. It excludes gaps longer than 30 seconds. The rolling minimum uses only complete 60-minute windows. Memory use is reported separately. These hardware counters do not measure model accuracy or effective FLOPS.

| GPU | Session mean % | Lowest 60 min mean % | Last 60 min mean % | Longest continuous below 70% (min) | Mean VRAM % | Gaps |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 74.13 | 74.15 | 74.15 | 5.67 | 76.75 | 0 |
| 1 | 73.15 | 73.17 | 73.17 | 7.33 | 76.95 | 0 |
| 2 | 72.58 | 72.60 | 72.60 | 7.17 | 76.24 | 0 |
| 3 | 74.70 | 74.72 | 74.72 | 5.67 | 77.23 | 0 |
| 4 | 74.13 | 74.15 | 74.15 | 5.67 | 76.54 | 0 |
| 5 | 75.67 | 75.69 | 75.69 | 5.67 | 77.55 | 0 |
| 6 | 73.67 | 73.69 | 73.69 | 5.67 | 75.92 | 0 |
| 7 | 74.80 | 74.82 | 74.82 | 5.67 | 76.56 | 0 |

The first window includes environment discovery, model startup, Qwen baselines, warmup and the scheduled 4B follow-up jobs. No keepalive load was used. Reproduce the measurement with `scripts/summarize_gpus.py` and the local GPU CSV. See code 55988de for the [baseline runbook](https://github.com/yuhos16/CausalDDx/blob/55988de/docs/BASELINE_EXECUTION.md). The milestone includes 58 passing tests across the full codebase and the GPU audit test.

## 2026-12-14 22:10 UTC · BLOCKED · torchrun: error: ambiguous option: --run could match --run-path, --run_path

All eight Qwen3.5-9B visual workers exited 0. The first SFT launch stopped in the torchrun CLI parser before rank creation. Environment Python 3.12 and PyTorch 2.10.0. No update or checkpoint was written. Full launcher output follows.

```text
/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/cuda/__init__.py:65: FutureWarning: The pynvml package is deprecated. Please install nvidia-ml-py instead. If you did not install pynvml directly, please report this to the maintainers of the package that installed pynvml for you.
  import pynvml  # type: ignore[import]
usage: torchrun [-h] [--nnodes NNODES] [--nproc-per-node NPROC_PER_NODE] [--rdzv-backend RDZV_BACKEND]
                [--rdzv-endpoint RDZV_ENDPOINT] [--rdzv-id RDZV_ID] [--rdzv-conf RDZV_CONF] [--standalone]
                [--max-restarts MAX_RESTARTS] [--monitor-interval MONITOR_INTERVAL]
                [--start-method {spawn,fork,forkserver}] [--event-log-handler EVENT_LOG_HANDLER] [--role ROLE] [-m]
                [--no-python] [--run-path] [--log-dir LOG_DIR] [-r REDIRECTS] [-t TEE]
                [--local-ranks-filter LOCAL_RANKS_FILTER] [--duplicate-stdout-filters DUPLICATE_STDOUT_FILTERS]
                [--duplicate-stderr-filters DUPLICATE_STDERR_FILTERS] [--node-rank NODE_RANK]
                [--master-addr MASTER_ADDR] [--master-port MASTER_PORT] [--local-addr LOCAL_ADDR]
                [--logs-specs LOGS_SPECS] [--numa-binding {node,socket,exclusive,core-complex}]
                [--signals-to-handle SIGNALS_TO_HANDLE] [--virtual-local-rank]
                training_script ...
torchrun: error: ambiguous option: --run could match --run-path, --run_path
```

## 2026-12-14 22:11 UTC · IN_PROGRESS · SFT ranks launched, 9B projected feature cache complete

Code f9023b8 uses --experiment for SFT, eliminating the ambiguous abbreviation. All eight worker ranks launched. The 9B frozen projection pass completed all 47,651 training and 515 validation samples, with 8,082,824 and 102,476 projected tokens respectively. The local cache has 128 training and 8 validation chunks plus 222 distinct blank grids. Training starts with a checkpoint and reload test. Code 019cab9 independently recomputed 250,060 zero-shot and follow-up predictions from 144 shards. All 44 public metric rows agree, including the exploratory VGMED condition. There are 62 passing tests.

## 2026-12-14 22:12 UTC · BLOCKED · ValueError: Native projector mismatch, relative error 0.07444644719362259, mean cosine 0.9980943202972412

Qwen3.5-9B native BF16 visual audit before training, all ranks on RTX 4090 and Transformers 5.5.0.dev0. The visual cache differs from a native projector pass on at least one case. No optimizer step has been run. The acceptance test remains unchanged. Investigating the source of the difference.

```text
[rank4]: Traceback (most recent call last):
[rank4]:   File "/225045038/CausalDDx/scripts/train_sft.py", line 302, in <module>
[rank4]:     sys.exit(main())
[rank4]:              ^^^^^^
[rank4]:   File "/225045038/CausalDDx/scripts/train_sft.py", line 149, in main
[rank4]:     check = verify_embedding(net, train, val, model["local_path"])
[rank4]:             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[rank4]:   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
[rank4]:     return func(*args, **kwargs)
[rank4]:            ^^^^^^^^^^^^^^^^^^^^^
[rank4]:   File "/225045038/CausalDDx/scripts/train_sft.py", line 60, in verify_embedding
[rank4]:     raise ValueError(
[rank4]: ValueError: Native projector mismatch, relative error 0.07444644719362259, mean cosine 0.9980943202972412
```

## 2026-12-14 22:15 UTC · IN_PROGRESS · Native Qwen3.5-9B projector check passed on all eight ranks

Code 7ba8c5e. The vision-only loader originally cast the FP32 rotary frequency buffer to BF16 together with the weights. The corrected loader preserves the full precision frequency buffer and the original BF16 weights. All 128 train, 8 validation chunks and 222 blank grid projections were regenerated for 9B. The old directory was excluded. No optimizer updates used the old cache. Across 16 native comparisons on eight ranks, maximum relative L2 error was 0.0362720 and minimum mean token cosine similarity was 0.9992190. The thresholds of 0.05 and 0.998 were unchanged. A collective check now fails all ranks together on a mismatch. All 63 tests pass including the frequency precision regression test.

<!-- q9_sft_open_v1 start -->
## SFT-only · q9_sft_open_v1

Last verified at 2026-12-14T22:56:47Z. Step 2,235/2,235. Duration 0.712 hours across launches. All 8 optimizer and RNG partitions are present. The 256 LoRA tensors are finite.

Latest `/225045038/CausalDDx/checkpoints/q9_sft_open_v1/step_0002235`. Best `/225045038/CausalDDx/checkpoints/q9_sft_open_v1/step_0001800`. Latest adapter SHA-256 `fca01d731da4ebb53ef0a345e76d96404486d28e6c9c9407b5ca106ebe675aa9`.

Verified step 2,235 against the shared model state, standalone export and all 8 Adam partitions. The first and second moments are finite with nonnegative second moments, all optimizer counters agree, and every rank RNG archive passes its CRC check.

Compared 16 original and precomputed projected feature sequences across all eight cards. The largest relative L2 difference was 0.0362720. The smallest mean token cosine similarity was 0.9992190.

| Step | Training loss | Validation loss | Examples/s | Tokens/s | Peak GiB |
|---:|---:|---:|---:|---:|---:|
| 5 | 0.34281 | 0.39230 | 69.67 | 22241 | 29.29 |
| 200 | 0.20433 | 0.07856 | 64.26 | 21881 | 30.50 |
| 400 | 0.18725 | 0.07371 | 64.93 | 21986 | 30.91 |
| 600 | 0.18134 | 0.07184 | 63.70 | 21764 | 30.91 |
| 745 | 0.17717 | 0.07523 | 62.90 | 21755 | 30.91 |
| 800 | 0.16153 | 0.07393 | 62.20 | 20971 | 30.91 |
| 1000 | 0.16380 | 0.07123 | 65.34 | 22095 | 30.91 |
| 1200 | 0.16026 | 0.07393 | 63.94 | 22041 | 30.91 |
| 1400 | 0.16203 | 0.07373 | 65.28 | 22464 | 30.91 |
| 1490 | 0.16081 | 0.07229 | 63.62 | 21820 | 30.91 |
| 1600 | 0.13010 | 0.07196 | 63.97 | 21858 | 30.91 |
| 1800 | 0.12916 | 0.07094 | 63.36 | 22079 | 30.91 |
| 2000 | 0.13666 | 0.07165 | 65.63 | 22019 | 30.91 |
| 2200 | 0.13406 | 0.07149 | 63.10 | 21208 | 30.91 |
| 2235 | 0.13580 | 0.07191 | 64.63 | 22242 | 30.91 |

The training loss and throughput are recent logging-window means. Validation loss is the token-weighted mean over all 515 validation examples. Peak memory is the maximum allocated tensor memory across ranks.

<!-- q9_sft_open_v1 end -->

Initial five-step smoke used 58,195,968 trainable LoRA parameters. Training loss decreased from 1.350554 to 0.342813. All five global pre-clipping gradient norms were finite (3.2537 to 0.3810). The 4B projection cache was also built under the guard with the corrected precision while the 9B model was loading. It awaits an independent native audit before training. Corpus polarity is imbalanced. Of the 89,135 training observations, 83,198 (93.34%) are positive, including 81,755 from Derm1M. Only 227 of 1,309 validation observations are positive. The validation set contains SkinCon and IU-Xray. This distribution shift is a limitation when interpreting loss and specificity.

Resume test passed. A fresh eight-rank process restored step 5, including ZeRO-2 state, dataloader offsets and rank-specific RNG. On every rank all 256 restored adapter tensors matched the separately exported inference file exactly. The optimizer then continued through step 200. All results in this section use the corrected v2 projector features.

Both Qwen projected feature sets cover all 2,181 nonquarantined SkinCon training rows and 323 validation rows. Independent diagnostics collapse the duplicate pixel pair into one record, then mask the conflicting Erosion annotation. This leaves 2,180 training images and 104,639 usable binary labels for a separate frozen probe. Neither this probe nor its label matrix enters policy optimization.

Epoch 1 finished. The first 745 batches include 47,651 distinct training examples and 29 deterministic tail repeats. All eight ranks have used the corrected visual cache since the initial update. Observed compute utilization over the 10 minutes ending 22:30:43 UTC averaged 93.9–96.7% per GPU. The remaining two epochs use the same fixed learning rate. The independent probe and attention evaluation definitions are recorded in code revision 49df956 before any operator training.

The step 800 PEFT files passed a CPU load through the installed vLLM Qwen3.5 mapping. All 128 target modules, both BF16 factors for each module, and the scale of 2 matched exactly. The environment logs the same optional Triton import message recorded during zero-shot worker startup. The actual adapter inference pass follows the final supervised checkpoint. Code de6f2f1 adds GRPO timing, memory and finite gradient statistics. The test suite passed 76 tests.

<!-- live_GPU_start -->
## Updated GPU utilization through the latest training snapshot

Sampling started at 2026-12-14T20:56:22 UTC. This snapshot ends at 2026-12-15T12:16:03 UTC. Every 10 seconds the executor sampled hardware GPU utilization and memory use with nvidia-smi. The audit weights the prior sample by the elapsed interval. It excludes gaps longer than 30 seconds. The rolling minimum uses only complete 60-minute windows. Memory use is reported separately. These hardware counters do not measure model accuracy or effective FLOPS.

| GPU | Session mean % | Lowest 60 min mean % | Last 60 min mean % | Longest continuous below 70% (min) | Mean VRAM % | Gaps |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 79.78 | 65.56 | 72.25 | 7.17 | 88.36 | 0 |
| 1 | 81.00 | 70.31 | 78.30 | 7.33 | 88.81 | 0 |
| 2 | 80.76 | 68.68 | 76.61 | 7.33 | 88.56 | 0 |
| 3 | 80.51 | 68.59 | 76.29 | 7.17 | 88.67 | 0 |
| 4 | 81.99 | 67.60 | 74.62 | 7.33 | 80.14 | 0 |
| 5 | 82.88 | 67.31 | 74.67 | 7.17 | 75.95 | 0 |
| 6 | 82.59 | 68.50 | 74.53 | 7.17 | 80.01 | 0 |
| 7 | 82.98 | 68.89 | 76.50 | 7.33 | 73.23 | 0 |

### Supplemental one-second utilization record

This independent series runs from 2026-12-14T23:46:58 to 2026-12-15T12:16:14 UTC. It starts during Outcome GRPO and excludes the earlier discovery, setup and restart periods. The full ten-second series above retains those periods. Both audits weight utilization by elapsed time and exclude gaps over 30 seconds.

| GPU | Samples | Mean % | Lowest 60 min mean % | Last 60 min mean % | Longest below 70% (s) | Gaps |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 44,874 | 81.28 | 66.56 | 74.46 | 164.14 | 0 |
| 1 | 44,874 | 82.33 | 68.22 | 76.16 | 147.31 | 0 |
| 2 | 44,874 | 82.61 | 67.46 | 74.75 | 141.12 | 0 |
| 3 | 44,874 | 81.69 | 68.80 | 75.99 | 141.12 | 0 |
| 4 | 44,874 | 83.98 | 67.81 | 74.84 | 147.31 | 0 |
| 5 | 44,874 | 84.55 | 67.58 | 75.31 | 136.31 | 0 |
| 6 | 44,874 | 84.45 | 68.71 | 75.38 | 131.30 | 0 |
| 7 | 44,874 | 85.17 | 68.63 | 76.12 | 147.31 | 0 |

Research workloads only through this snapshot. This includes discovery, model initialization, compilation, evaluation, training, validation, checkpoint I/O and process restarts.
<!-- live_GPU_end -->

At the end of epoch 2 the latest and best model exports remain separate. The full CPU checkpoint checker in code 7500464 verifies the optimizer arrays, step counters, RNG archives and the correspondence between the model-state adapter and the standalone export. Ahead of the operator gate, a shape-only parameter count shows 218,182,657 operator parameters at D = 4,096 and 85,246,081 at D = 2,560, each in 33 tensors. The supplied architecture at native dimensions exceeds the approximate 18M in the early design. The implementation retains the provided architecture and uses the actual parameter counts for memory planning.

## 2026-12-14 22:56 UTC · IN_PROGRESS · SFT 3/3 epochs complete, final 9B adapter under eight-rank evaluation

### End of supervised training · q9_sft_open_v1

The 3 epochs comprised 2,235 updates and 143,040 example presentations, including 87 deterministic tail repeats. The immutable 47,651-row cohort and 515-row development set kept the same digests in all 230 logged training windows.

| Epoch | Step | Mean train loss | Validation SFT loss | Training examples/s |
|---:|---:|---:|---:|---:|
| 1 | 745 | 0.19817 | 0.07523 | 56.91 |
| 2 | 1,490 | 0.16191 | 0.07229 | 64.07 |
| 3 | 2,235 | 0.13375 | 0.07191 | 64.06 |

Train loss is the step-weighted mean of logged batch losses. Training throughput excludes validation, saving and initial model setup. Recorded time including these phases was 42.70 minutes, giving 55.84 examples/s. The peak allocated tensor memory was 30.91 GiB. The lowest development loss was 0.070943 at step 1,800.

All downstream comparisons start from the final step 2,235, including SFT-only testing and both independent GRPO branches. The best-development snapshot is also retained locally. No held-out test predictions were used to choose between these checkpoints.

### Separating reversals and invalid answers

In the 9B zero-shot control, the structured prompt reduced SkinCon negative specificity by 7.04 points compared with the raw prompt. There were 29,002 negative annotations. The raw-to-structured switch changed 1,355 correct exclusions to present and 965 present responses to correct exclusions, a net change of -390. Another 1,653 correct exclusions became unparsable and 0 changed in the opposite direction, a net change of -1,653. The conservative score therefore has a substantial formatting component. A drop alone cannot establish that the model more often asserted a finding. See code b94f7ec for the paired decomposition used below. All 85 tests passed before adapter evaluation.

## 2026-12-14 22:58 UTC · BLOCKED · IndexError: list index out of range

Evaluating the final 9B SFT LoRA on vLLM 0.17.1, PyTorch 2.10.0, Python 3.12 and eight RTX 4090 GPUs. All eight engines failed during warmup before any predictions were written. The full rank-zero worker and parent tracebacks follow. The final step 2235 checkpoint remains verified and intact.

```text
(EngineCore_DP0 pid=58114) Traceback (most recent call last):
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP0 pid=58114)     self.run()
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/multiprocessing/process.py", line 108, in run
(EngineCore_DP0 pid=58114)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/core.py", line 1104, in run_engine_core
(EngineCore_DP0 pid=58114)     raise e
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/core.py", line 1090, in run_engine_core
(EngineCore_DP0 pid=58114)     engine_core = EngineCoreProc(*args, engine_index=dp_rank, **kwargs)
(EngineCore_DP0 pid=58114)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore_DP0 pid=58114)     return func(*args, **kwargs)
(EngineCore_DP0 pid=58114)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/core.py", line 834, in __init__
(EngineCore_DP0 pid=58114)     super().__init__(
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/core.py", line 120, in __init__
(EngineCore_DP0 pid=58114)     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP0 pid=58114)                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore_DP0 pid=58114)     return func(*args, **kwargs)
(EngineCore_DP0 pid=58114)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/core.py", line 279, in _initialize_kv_caches
(EngineCore_DP0 pid=58114)     self.model_executor.initialize_from_config(kv_cache_configs)
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/executor/abstract.py", line 118, in initialize_from_config
(EngineCore_DP0 pid=58114)     compilation_times: list[float] = self.collective_rpc("compile_or_warm_up_model")
(EngineCore_DP0 pid=58114)                                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/executor/uniproc_executor.py", line 76, in collective_rpc
(EngineCore_DP0 pid=58114)     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=58114)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/serial_utils.py", line 459, in run_method
(EngineCore_DP0 pid=58114)     return func(*args, **kwargs)
(EngineCore_DP0 pid=58114)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore_DP0 pid=58114)     return func(*args, **kwargs)
(EngineCore_DP0 pid=58114)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/worker/gpu_worker.py", line 530, in compile_or_warm_up_model
(EngineCore_DP0 pid=58114)     cuda_graph_memory_bytes = self.model_runner.capture_model()
(EngineCore_DP0 pid=58114)                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore_DP0 pid=58114)     return func(*args, **kwargs)
(EngineCore_DP0 pid=58114)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/worker/gpu_model_runner.py", line 5363, in capture_model
(EngineCore_DP0 pid=58114)     self._capture_cudagraphs(
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/worker/gpu_model_runner.py", line 5456, in _capture_cudagraphs
(EngineCore_DP0 pid=58114)     dummy_run(
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
(EngineCore_DP0 pid=58114)     return func(*args, **kwargs)
(EngineCore_DP0 pid=58114)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/worker/gpu_model_runner.py", line 4933, in _dummy_run
(EngineCore_DP0 pid=58114)     with self.maybe_dummy_run_with_lora(
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/contextlib.py", line 137, in __enter__
(EngineCore_DP0 pid=58114)     return next(self.gen)
(EngineCore_DP0 pid=58114)            ^^^^^^^^^^^^^^
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/worker/lora_model_runner_mixin.py", line 254, in maybe_dummy_run_with_lora
(EngineCore_DP0 pid=58114)     with (
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/contextlib.py", line 137, in __enter__
(EngineCore_DP0 pid=58114)     return next(self.gen)
(EngineCore_DP0 pid=58114)            ^^^^^^^^^^^^^^
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/worker/lora_model_runner_mixin.py", line 224, in maybe_select_dummy_loras
(EngineCore_DP0 pid=58114)     self._set_active_loras(
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/worker/lora_model_runner_mixin.py", line 67, in _set_active_loras
(EngineCore_DP0 pid=58114)     self.lora_manager.set_active_adapters(lora_requests, lora_mapping)
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/lora/worker_manager.py", line 166, in set_active_adapters
(EngineCore_DP0 pid=58114)     self._apply_adapters(requests)
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/lora/worker_manager.py", line 253, in _apply_adapters
(EngineCore_DP0 pid=58114)     self.add_adapter(lora)
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/lora/worker_manager.py", line 288, in add_adapter
(EngineCore_DP0 pid=58114)     self._adapter_manager.activate_adapter(lora_request.lora_int_id)
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/lora/model_manager.py", line 848, in activate_adapter
(EngineCore_DP0 pid=58114)     result = super().activate_adapter(lora_id)
(EngineCore_DP0 pid=58114)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/lora/model_manager.py", line 258, in activate_adapter
(EngineCore_DP0 pid=58114)     module.set_lora(
(EngineCore_DP0 pid=58114)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/lora/layers/column_parallel_linear.py", line 268, in set_lora
(EngineCore_DP0 pid=58114)     if (lora_a_i := lora_a[i]) is not None:
(EngineCore_DP0 pid=58114)                     ~~~~~~^^^
(EngineCore_DP0 pid=58114) IndexError: list index out of range
[rank0]:[W1214 22:58:43.711733003 ProcessGroupNCCL.cpp:1553] Warning: WARNING: destroy_process_group() was not called before program exit, which can leak resources. For more info, please see https://pytorch.org/docs/stable/distributed.html#shutdown (function operator())
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/eval_zeroshot.py", line 459, in <module>
    sys.exit(main())
             ^^^^^^
  File "/225045038/CausalDDx/scripts/eval_zeroshot.py", line 414, in main
    return run(args)
           ^^^^^^^^^
  File "/225045038/CausalDDx/scripts/eval_zeroshot.py", line 376, in run
    processor, llm = load_engine(args, entry)
                     ^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/eval_zeroshot.py", line 134, in load_engine
    llm = LLM(
          ^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/entrypoints/llm.py", line 379, in __init__
    self.llm_engine = LLMEngine.from_engine_args(
                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/llm_engine.py", line 177, in from_engine_args
    return cls(
           ^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/llm_engine.py", line 111, in __init__
    self.engine_core = EngineCoreClient.make_client(
                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/core_client.py", line 98, in make_client
    return SyncMPClient(vllm_config, executor_class, log_stats)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/tracing/otel.py", line 178, in sync_wrapper
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/core_client.py", line 734, in __init__
    super().__init__(
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/core_client.py", line 569, in __init__
    with launch_core_engines(
  File "/225045038/miniconda3/envs/verl/lib/python3.12/contextlib.py", line 144, in __exit__
    next(self.gen)
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/utils.py", line 951, in launch_core_engines
    wait_for_engine_startup(
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/utils.py", line 1010, in wait_for_engine_startup
    raise RuntimeError(
RuntimeError: Engine core initialization failed. See root cause above. Failed core proc(s): {}
```

## 2026-12-14 23:00 UTC · BLOCKED · torch.distributed.DistNetworkError: EADDRINUSE on port 39821

While testing the LoRA fix, a separate rank-2 attempt collided with a local TCP rendezvous port during torch.distributed initialization. The other seven engines are loading. No output from that worker had been written. The rank is being relaunched separately with its original shard assignment and unchanged generation options.

```text
(EngineCore_DP0 pid=60121) Traceback (most recent call last):
(EngineCore_DP0 pid=60121)   File "/225045038/miniconda3/envs/verl/lib/python3.12/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP0 pid=60121)     self.run()
(EngineCore_DP0 pid=60121)   File "/225045038/miniconda3/envs/verl/lib/python3.12/multiprocessing/process.py", line 108, in run
(EngineCore_DP0 pid=60121)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=60121)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/core.py", line 1104, in run_engine_core
(EngineCore_DP0 pid=60121)     raise e
(EngineCore_DP0 pid=60121)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/core.py", line 1090, in run_engine_core
(EngineCore_DP0 pid=60121)     engine_core = EngineCoreProc(*args, engine_index=dp_rank, **kwargs)
(EngineCore_DP0 pid=60121)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60121)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore_DP0 pid=60121)     return func(*args, **kwargs)
(EngineCore_DP0 pid=60121)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60121)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/core.py", line 834, in __init__
(EngineCore_DP0 pid=60121)     super().__init__(
(EngineCore_DP0 pid=60121)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/core.py", line 110, in __init__
(EngineCore_DP0 pid=60121)     self.model_executor = executor_class(vllm_config)
(EngineCore_DP0 pid=60121)                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60121)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore_DP0 pid=60121)     return func(*args, **kwargs)
(EngineCore_DP0 pid=60121)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60121)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/executor/abstract.py", line 103, in __init__
(EngineCore_DP0 pid=60121)     self._init_executor()
(EngineCore_DP0 pid=60121)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/executor/uniproc_executor.py", line 48, in _init_executor
(EngineCore_DP0 pid=60121)     self.driver_worker.init_device()
(EngineCore_DP0 pid=60121)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/worker/worker_base.py", line 326, in init_device
(EngineCore_DP0 pid=60121)     self.worker.init_device()  # type: ignore
(EngineCore_DP0 pid=60121)     ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60121)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore_DP0 pid=60121)     return func(*args, **kwargs)
(EngineCore_DP0 pid=60121)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60121)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/worker/gpu_worker.py", line 265, in init_device
(EngineCore_DP0 pid=60121)     init_worker_distributed_environment(
(EngineCore_DP0 pid=60121)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/worker/gpu_worker.py", line 949, in init_worker_distributed_environment
(EngineCore_DP0 pid=60121)     init_distributed_environment(
(EngineCore_DP0 pid=60121)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/distributed/parallel_state.py", line 1415, in init_distributed_environment
(EngineCore_DP0 pid=60121)     torch.distributed.init_process_group(
(EngineCore_DP0 pid=60121)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/distributed/c10d_logger.py", line 83, in wrapper
(EngineCore_DP0 pid=60121)     return func(*args, **kwargs)
(EngineCore_DP0 pid=60121)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60121)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/distributed/c10d_logger.py", line 97, in wrapper
(EngineCore_DP0 pid=60121)     func_return = func(*args, **kwargs)
(EngineCore_DP0 pid=60121)                   ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60121)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/distributed/distributed_c10d.py", line 1806, in init_process_group
(EngineCore_DP0 pid=60121)     store, rank, world_size = next(rendezvous_iterator)
(EngineCore_DP0 pid=60121)                               ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60121)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/distributed/rendezvous.py", line 233, in _tcp_rendezvous_handler
(EngineCore_DP0 pid=60121)     store = _create_c10d_store(
(EngineCore_DP0 pid=60121)             ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60121)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/distributed/rendezvous.py", line 200, in _create_c10d_store
(EngineCore_DP0 pid=60121)     return TCPStore(
(EngineCore_DP0 pid=60121)            ^^^^^^^^^
(EngineCore_DP0 pid=60121) torch.distributed.DistNetworkError: The server socket has failed to listen on any local network address. port: 39821, useIpv6: false, code: -98, name: EADDRINUSE, message: address already in use
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/eval_zeroshot.py", line 462, in <module>
    sys.exit(main())
             ^^^^^^
  File "/225045038/CausalDDx/scripts/eval_zeroshot.py", line 417, in main
    return run(args)
           ^^^^^^^^^
  File "/225045038/CausalDDx/scripts/eval_zeroshot.py", line 379, in run
    processor, llm = load_engine(args, entry)
                     ^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/eval_zeroshot.py", line 134, in load_engine
    llm = LLM(
          ^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/entrypoints/llm.py", line 379, in __init__
    self.llm_engine = LLMEngine.from_engine_args(
                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/llm_engine.py", line 177, in from_engine_args
    return cls(
           ^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/llm_engine.py", line 111, in __init__
    self.engine_core = EngineCoreClient.make_client(
                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/core_client.py", line 98, in make_client
    return SyncMPClient(vllm_config, executor_class, log_stats)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/tracing/otel.py", line 178, in sync_wrapper
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/core_client.py", line 734, in __init__
    super().__init__(
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/core_client.py", line 569, in __init__
    with launch_core_engines(
  File "/225045038/miniconda3/envs/verl/lib/python3.12/contextlib.py", line 144, in __exit__
    next(self.gen)
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/utils.py", line 951, in launch_core_engines
    wait_for_engine_startup(
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/utils.py", line 1010, in wait_for_engine_startup
    raise RuntimeError(
RuntimeError: Engine core initialization failed. See root cause above. Failed core proc(s): {}
```

## 2026-12-14 23:01 UTC · BLOCKED · KeyError: 'base_layer'

The projection-restricted worker verified the 8 QKV, 8 attention output, 32 gate/up and 32 down projections. Torch then loaded the old compiled AOT function for the original, incompatible module tree. No predictions were made. The full worker and parent errors are below. An isolated compilation cache will be used for the corrected graph.

```text
(EngineCore_DP0 pid=60120) INFO 12-14 23:01:16 [decorators.py:465] Directly load AOT compilation from path /root/.cache/vllm/torch_compile_cache/torch_aot_compile/f485ea7832e9c86c838b85013a5911c537aba2032f5e491bc3a7ef256c7c2435/rank_0_0/model
(EngineCore_DP0 pid=60120) Traceback (most recent call last):
(EngineCore_DP0 pid=60120)   File "/225045038/miniconda3/envs/verl/lib/python3.12/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP0 pid=60120)     self.run()
(EngineCore_DP0 pid=60120)   File "/225045038/miniconda3/envs/verl/lib/python3.12/multiprocessing/process.py", line 108, in run
(EngineCore_DP0 pid=60120)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=60120)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/core.py", line 1104, in run_engine_core
(EngineCore_DP0 pid=60120)     raise e
(EngineCore_DP0 pid=60120)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/core.py", line 1090, in run_engine_core
(EngineCore_DP0 pid=60120)     engine_core = EngineCoreProc(*args, engine_index=dp_rank, **kwargs)
(EngineCore_DP0 pid=60120)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60120)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore_DP0 pid=60120)     return func(*args, **kwargs)
(EngineCore_DP0 pid=60120)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60120)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/core.py", line 834, in __init__
(EngineCore_DP0 pid=60120)     super().__init__(
(EngineCore_DP0 pid=60120)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/core.py", line 120, in __init__
(EngineCore_DP0 pid=60120)     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP0 pid=60120)                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60120)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/tracing/otel.py", line 178, in sync_wrapper
(EngineCore_DP0 pid=60120)     return func(*args, **kwargs)
(EngineCore_DP0 pid=60120)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60120)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/core.py", line 252, in _initialize_kv_caches
(EngineCore_DP0 pid=60120)     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP0 pid=60120)                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60120)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/executor/abstract.py", line 136, in determine_available_memory
(EngineCore_DP0 pid=60120)     return self.collective_rpc("determine_available_memory")
(EngineCore_DP0 pid=60120)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60120)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/executor/uniproc_executor.py", line 76, in collective_rpc
(EngineCore_DP0 pid=60120)     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=60120)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60120)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/serial_utils.py", line 459, in run_method
(EngineCore_DP0 pid=60120)     return func(*args, **kwargs)
(EngineCore_DP0 pid=60120)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60120)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
(EngineCore_DP0 pid=60120)     return func(*args, **kwargs)
(EngineCore_DP0 pid=60120)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60120)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/worker/gpu_worker.py", line 390, in determine_available_memory
(EngineCore_DP0 pid=60120)     self.model_runner.profile_run()
(EngineCore_DP0 pid=60120)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/worker/gpu_model_runner.py", line 5308, in profile_run
(EngineCore_DP0 pid=60120)     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP0 pid=60120)                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60120)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
(EngineCore_DP0 pid=60120)     return func(*args, **kwargs)
(EngineCore_DP0 pid=60120)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60120)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/worker/gpu_model_runner.py", line 5002, in _dummy_run
(EngineCore_DP0 pid=60120)     outputs = self.model(
(EngineCore_DP0 pid=60120)               ^^^^^^^^^^^
(EngineCore_DP0 pid=60120)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/compilation/cuda_graph.py", line 223, in __call__
(EngineCore_DP0 pid=60120)     return self.runnable(*args, **kwargs)
(EngineCore_DP0 pid=60120)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60120)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1776, in _wrapped_call_impl
(EngineCore_DP0 pid=60120)     return self._call_impl(*args, **kwargs)
(EngineCore_DP0 pid=60120)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60120)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1787, in _call_impl
(EngineCore_DP0 pid=60120)     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=60120)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60120)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/model_executor/models/qwen3_5.py", line 738, in forward
(EngineCore_DP0 pid=60120)     hidden_states = self.language_model.model(
(EngineCore_DP0 pid=60120)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60120)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/compilation/decorators.py", line 470, in __call__
(EngineCore_DP0 pid=60120)     return self.aot_compiled_fn(self, *args, **kwargs)
(EngineCore_DP0 pid=60120)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60120)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/_dynamo/aot_compile.py", line 124, in __call__
(EngineCore_DP0 pid=60120)     return self.fn(*args, **kwargs)
(EngineCore_DP0 pid=60120)            ^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=60120)   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/model_executor/models/qwen3_next.py", line 1132, in forward
(EngineCore_DP0 pid=60120)     def forward(
(EngineCore_DP0 pid=60120) KeyError: 'base_layer'
[rank0]:[W1214 23:01:17.329328742 ProcessGroupNCCL.cpp:1553] Warning: WARNING: destroy_process_group() was not called before program exit, which can leak resources. For more info, please see https://pytorch.org/docs/stable/distributed.html#shutdown (function operator())
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/eval_zeroshot.py", line 462, in <module>
    sys.exit(main())
             ^^^^^^
  File "/225045038/CausalDDx/scripts/eval_zeroshot.py", line 417, in main
    return run(args)
           ^^^^^^^^^
  File "/225045038/CausalDDx/scripts/eval_zeroshot.py", line 379, in run
    processor, llm = load_engine(args, entry)
                     ^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/eval_zeroshot.py", line 134, in load_engine
    llm = LLM(
          ^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/entrypoints/llm.py", line 379, in __init__
    self.llm_engine = LLMEngine.from_engine_args(
                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/llm_engine.py", line 177, in from_engine_args
    return cls(
           ^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/llm_engine.py", line 111, in __init__
    self.engine_core = EngineCoreClient.make_client(
                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/core_client.py", line 98, in make_client
    return SyncMPClient(vllm_config, executor_class, log_stats)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/tracing/otel.py", line 178, in sync_wrapper
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/core_client.py", line 734, in __init__
    super().__init__(
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/core_client.py", line 569, in __init__
    with launch_core_engines(
  File "/225045038/miniconda3/envs/verl/lib/python3.12/contextlib.py", line 144, in __exit__
    next(self.gen)
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/utils.py", line 951, in launch_core_engines
    wait_for_engine_startup(
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/vllm/v1/engine/utils.py", line 1010, in wait_for_engine_startup
    raise RuntimeError(
RuntimeError: Engine core initialization failed. See root cause above. Failed core proc(s): {}
```

## 2026-12-14 23:04 UTC · IN_PROGRESS · All eight vLLM engines initialized with the corrected Qwen graph

The final adapter matched all 256 expected factor keys. Each engine now wraps 32 gate/up, 32 down, eight QKV and eight attention output projections. Gated DeltaNet layers were frozen in SFT and require no LoRA wrappers. A new private compilation cache removed the incompatible AOT graph. The previous single-rank retry was interrupted before generation because it referenced that obsolete cache. All eight new ranks initialized on distinct ports with the original inference settings and started DDI. No records from failed attempts were used. Code 4d616ca adds these checks for evaluation and RL, with 86 tests passing. The restart gap is retained in the GPU audit, including the brief dip in one rolling-hour mean below 70 percent.

## 2026-12-14T23:04:43Z · SFT-Only metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | DDI full_ood_656 | raw | 656 | 34.30 | 54.05 | 32.93 | 95.32 | – | – | – | – |
| Qwen3.5-9B | DDI V-VI | raw | 207 | 26.57 | 49.29 | 25.13 | 91.67 | – | – | – | – |
| Qwen3.5-9B | DDI full_ood_656 | structured | 656 | 20.43 | 15.33 | 23.78 | 4.68 | – | – | – | – |
| Qwen3.5-9B | DDI V-VI | structured | 207 | 19.32 | 16.21 | 24.89 | 10.42 | – | – | – | – |

Qwen3.5-9B DDI raw at 512 tokens · 8/656 unparsed, 0 at cap.

Qwen3.5-9B DDI structured at 512 tokens · 478/656 unparsed, 0 at cap, 656 format-valid.

## 2026-12-14T23:05:23Z · SFT-Only metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | MedThinkVQA test | raw | 720 | 42.22 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test | structured | 720 | 0.00 | – | – | – | – | – | – | – |

Qwen3.5-9B MedThinkVQA raw at 512 tokens · 0/720 unparsed, 0 at cap.

Qwen3.5-9B MedThinkVQA structured at 512 tokens · 720/720 unparsed, 0 at cap, 720 format-valid.

### DDI output audit for SFT-only

All 656 structured outputs met the syntax checks. Of these, 478 failed the required binary decision parser, with zero length-capped traces. The model often returned a diagnosis name instead of a binary label. Of the 178 recognized decisions, 159 were benign and 19 were malignant. The raw prompt yielded 578 malignant, 70 benign and 8 unparsed responses. Disease names were never converted into binary labels after observing the results. Counts describe model outputs only.

## 2026-12-14T23:06:08Z · SFT-Only metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | Fitzpatrick17k ood_3k | raw | 3000 | 70.27 | 70.27 | 68.46 | 94.80 | – | – | – | – |
| Qwen3.5-9B | Fitzpatrick17k ood_3k | structured | 3000 | 37.93 | 37.93 | 39.33 | 5.20 | – | – | – | – |

Qwen3.5-9B Fitzpatrick17k raw at 512 tokens · 9/3000 unparsed, 0 at cap.

Qwen3.5-9B Fitzpatrick17k structured at 512 tokens · 1313/3000 unparsed, 0 at cap, 3000 format-valid.

### MedThinkVQA output audit and voting analysis plan

The SFT-only raw prompt returned a valid answer option for all 720 questions and got 304 right (42.22%). Predictions by option A through E were 112, 132, 144, 181 and 151. Structured outputs had 720 nonempty answer fields and 720 valid traces. None of these answers were parsed as a letter choice under the original rules. The resulting zero accuracy reflects failure to return the requested label, so it does not measure how often a textual diagnosis might have matched an option. No label mapping or post-hoc rescoring is used.

Before beginning GRPO, we retain the specified structured voting analysis for the 2,000-step outcome policy and add a clearly separated raw-prompt sensitivity analysis. Each uses 16 nested draws per case at temperature 0.8 and N = 1, 2, 4, 8 and 16, identical case seeds, 512 tokens and the corresponding original prediction parser. We will report no-valid-answer counts at every budget and the paired changes from the first sampled answer. The raw condition uses the original raw prompt and its normal model termination. These two curves are reported separately even if one is entirely unparseable.

## 2026-12-14T23:13:55Z · SFT-Only metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | SkinCon test_content_grouped | raw | 31008 | 93.57 | – | 34.94 | – | 94.33 | 62.46 | – | – |
| Qwen3.5-9B | SkinCon test_content_grouped | structured | 31008 | 94.14 | – | 36.52 | – | 94.98 | 64.41 | – | – |

Qwen3.5-9B SkinCon raw at 512 tokens · 0/31008 unparsed, 0 at cap.

Qwen3.5-9B SkinCon structured at 512 tokens · 0/31008 unparsed, 0 at cap, 31008 format-valid.

### Matched rollout order declared before optimization

Code aeaa077 reconstructed the planned order using the encoded case list, original eight cache partitions, four rollout ranks and seed 2027. Both GRPO runs use the final SFT adapter fca01d731da4ebb53ef0a345e76d96404486d28e6c9c9407b5ca106ebe675aa9. Each uses 64,000 prompt groups across 2,000 optimizer steps, or 512,000 sampled responses with G = 8. The planned sequence of prompt groups has SHA-256 f568f9b2134555201507994e4eecba569633d41289bb715395cb467e44bf721c. A per-update collective records the actual IDs as a digest after checking all eight samples per group. The local audit checks each committed update against this plan independently of training. These are prospective counts. Successful completion will be reported after verification.

The first three SFT benchmark checks reconciled 8,752 individual records over 24 rank files with eight leaderboard rows. A separate accounting found 478, 720 and 1,313 nonempty unrecognized structured answers on DDI, MedThinkVQA and Fitzpatrick17k respectively, with no missing fields on these tasks. No scores were changed. The test suite passes 91 checks.

## 2026-12-14T23:14:08Z · SFT-Only metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | IU-Xray test_explicit | raw | 607 | 98.35 | – | 64.10 | – | 99.46 | 89.80 | – | – |
| Qwen3.5-9B | IU-Xray test_explicit | structured | 607 | 98.02 | – | 61.61 | – | 99.64 | 87.23 | – | – |

Qwen3.5-9B IU-Xray raw at 512 tokens · 0/607 unparsed, 0 at cap.

Qwen3.5-9B IU-Xray structured at 512 tokens · 0/607 unparsed, 0 at cap, 607 format-valid.

## SFT-Only compared with Zero-shot on Qwen3.5-9B

All score changes are in percentage points. Estimates are paired by input. The 95% percentile intervals use 10,000 resamples with seed 2027, with the same sampled units for both methods. The units are complete questions for MedThinkVQA, studies for IU-Xray, images for the dermatology classification datasets and 644 content groups for SkinCon. The estimates cover the empirical evaluation sets and exclude training randomness. Multiple comparisons are unadjusted. Unparsed outputs count as errors.

### Structured prompt

| Model | Dataset | Metric | Units | Zero-shot | SFT-Only | Change [95% interval] |
|---|---|---|---:|---:|---:|---:|
| Qwen3.5-9B | DDI | BAcc | 656 | 53.76 | 15.33 | -38.43 [-43.24, -33.64] |
| Qwen3.5-9B | DDI | Mal. Sens. | 656 | 52.05 | 4.68 | -47.37 [-55.56, -39.02] |
| Qwen3.5-9B | DDI-V-VI | BAcc | 207 | 48.82 | 16.21 | -32.61 [-41.81, -23.00] |
| Qwen3.5-9B | DDI-V-VI | Mal. Sens. | 207 | 41.67 | 10.42 | -31.25 [-47.62, -14.28] |
| Qwen3.5-9B | Fitzpatrick17k | Acc | 3000 | 68.30 | 37.93 | -30.37 [-32.43, -28.27] |
| Qwen3.5-9B | Fitzpatrick17k | BAcc | 3000 | 68.30 | 37.93 | -30.37 [-32.31, -28.38] |
| Qwen3.5-9B | MedThinkVQA | Acc | 720 | 37.36 | 0.00 | -37.36 [-40.83, -33.75] |
| Qwen3.5-9B | IU-Xray | Pos F1 | 338 | 72.92 | 87.23 | +14.32 [+5.17, +25.06] |
| Qwen3.5-9B | IU-Xray | Neg. Spec. | 338 | 98.20 | 99.64 | +1.44 [+0.53, +2.51] |
| Qwen3.5-9B | SkinCon all | Pos F1 | 644 | 23.19 | 64.41 | +41.22 [+39.85, +42.61] |
| Qwen3.5-9B | SkinCon all | Neg. Spec. | 644 | 59.69 | 94.98 | +35.29 [+34.24, +36.35] |
| Qwen3.5-9B | SkinCon seen | Pos F1 | 644 | 25.42 | 66.88 | +41.46 [+40.15, +42.82] |
| Qwen3.5-9B | SkinCon seen | Neg. Spec. | 644 | 58.42 | 94.33 | +35.91 [+34.90, +36.93] |
| Qwen3.5-9B | SkinCon unseen | Pos F1 | 644 | 11.98 | 36.54 | +24.56 [+18.88, +30.25] |
| Qwen3.5-9B | SkinCon unseen | Neg. Spec. | 644 | 64.29 | 97.34 | +33.05 [+31.34, +34.80] |

SkinCon counts below pair the same image and concept across both methods. Rows use the reference annotation. A and P stand for absent and present. X means an unparsed answer. Arrows go from the first method to the second.

| Subset | Truth | N | A → P | P → A | A → X | X → A | P → X | X → P | Unchanged |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| all | present | 2006 | 47 | 275 | 0 | 21 | 0 | 76 | 1587 |
| all | absent | 29002 | 89 | 8182 | 0 | 2142 | 0 | 63 | 18526 |
| seen | present | 1833 | 47 | 196 | 0 | 16 | 0 | 75 | 1499 |
| seen | absent | 22715 | 86 | 6545 | 0 | 1698 | 0 | 58 | 14328 |
| unseen | present | 173 | 0 | 79 | 0 | 5 | 0 | 1 | 88 |
| unseen | absent | 6287 | 3 | 1637 | 0 | 444 | 0 | 5 | 4198 |

On 29,002 negative annotations, the change in correct exclusions is +8,093 from switches between labels and +2,142 from transitions involving an unparsed answer.

### Raw prompt

| Model | Dataset | Metric | Units | Zero-shot | SFT-Only | Change [95% interval] |
|---|---|---|---:|---:|---:|---:|
| Qwen3.5-9B | DDI | BAcc | 656 | 64.56 | 54.05 | -10.51 [-14.76, -6.25] |
| Qwen3.5-9B | DDI | Mal. Sens. | 656 | 42.11 | 95.32 | +53.22 [+45.76, +60.69] |
| Qwen3.5-9B | DDI-V-VI | BAcc | 207 | 58.18 | 49.29 | -8.88 [-16.61, -1.24] |
| Qwen3.5-9B | DDI-V-VI | Mal. Sens. | 207 | 33.33 | 91.67 | +58.33 [+44.19, +72.22] |
| Qwen3.5-9B | Fitzpatrick17k | Acc | 3000 | 72.83 | 70.27 | -2.57 [-4.87, -0.27] |
| Qwen3.5-9B | Fitzpatrick17k | BAcc | 3000 | 72.83 | 70.27 | -2.57 [-4.32, -0.81] |
| Qwen3.5-9B | MedThinkVQA | Acc | 720 | 23.61 | 42.22 | +18.61 [+14.58, +22.64] |
| Qwen3.5-9B | IU-Xray | Pos F1 | 338 | 75.73 | 89.80 | +14.07 [+7.39, +22.34] |
| Qwen3.5-9B | IU-Xray | Neg. Spec. | 338 | 97.66 | 99.46 | +1.80 [+0.71, +3.11] |
| Qwen3.5-9B | SkinCon all | Pos F1 | 644 | 27.58 | 62.46 | +34.88 [+33.58, +36.19] |
| Qwen3.5-9B | SkinCon all | Neg. Spec. | 644 | 66.74 | 94.33 | +27.59 [+26.57, +28.65] |
| Qwen3.5-9B | SkinCon seen | Pos F1 | 644 | 29.75 | 65.11 | +35.36 [+34.06, +36.67] |
| Qwen3.5-9B | SkinCon seen | Neg. Spec. | 644 | 65.06 | 93.73 | +28.67 [+27.69, +29.66] |
| Qwen3.5-9B | SkinCon unseen | Pos F1 | 644 | 15.39 | 35.83 | +20.44 [+15.59, +25.28] |
| Qwen3.5-9B | SkinCon unseen | Neg. Spec. | 644 | 72.80 | 96.48 | +23.68 [+22.13, +25.30] |

SkinCon counts below pair the same image and concept across both methods. Rows use the reference annotation. A and P stand for absent and present. X means an unparsed answer. Arrows go from the first method to the second.

| Subset | Truth | N | A → P | P → A | A → X | X → A | P → X | X → P | Unchanged |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| all | present | 2006 | 61 | 267 | 0 | 0 | 0 | 0 | 1678 |
| all | absent | 29002 | 117 | 8119 | 0 | 0 | 0 | 0 | 20766 |
| seen | present | 1833 | 61 | 196 | 0 | 0 | 0 | 0 | 1576 |
| seen | absent | 22715 | 102 | 6615 | 0 | 0 | 0 | 0 | 15998 |
| unseen | present | 173 | 0 | 71 | 0 | 0 | 0 | 0 | 102 |
| unseen | absent | 6287 | 15 | 1504 | 0 | 0 | 0 | 0 | 4768 |

On 29,002 negative annotations, the change in correct exclusions is +8,002 from switches between labels and +0 from transitions involving an unparsed answer.


The 9B SFT policy improved both finding endpoints on the available SkinCon annotations. Its structured positive F1 remained 30.34 percentage points lower for held-out concepts than for seen concepts. The ten-concept holdout applies to project supervision. There is no claim about the pretraining corpus. The prompt-specific MedThinkVQA reversal and the poor DDI results preclude a general conclusion about diagnostic performance. The separate IU-Xray numbers use report-derived labels with 338 study groups. This comparison precedes both RL runs and cannot test the effect of an occlusion reward.

## 2026-12-14T23:19:10Z · SFT-Only metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | VGMED localization_IoU50 | raw | 12574 | 6.64 | – | – | – | – | – | 25.99 | 13.24 |
| Qwen3.5-9B | VGMED localization_IoU50 | structured | 12574 | 0.00 | – | – | – | – | – | 0.00 | 0.00 |

Qwen3.5-9B VGMED raw at 512 tokens · 2120/12574 unparsed, 0 at cap.

Qwen3.5-9B VGMED structured at 512 tokens · 12574/12574 unparsed, 0 at cap, 12574 format-valid.

## 2026-12-14T23:24:14Z · SFT-Only metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | VGMED localization_IoU50_coords_sensitivity | raw | 12574 | 5.36 | – | – | – | – | – | 24.22 | 12.32 |
| Qwen3.5-9B | VGMED localization_IoU50_coords_sensitivity | structured | 12574 | 1.72 | – | – | – | – | – | 9.31 | 4.75 |

Qwen3.5-9B VGMED raw at 512 tokens · 110/12574 unparsed, 0 at cap.

Qwen3.5-9B VGMED structured at 512 tokens · 8185/12574 unparsed, 0 at cap, 12574 format-valid.

### Output audit · Qwen3.5-9B · SFT-Only

Recomputed 122,278 predictions from 56 shards and matched all 16 leaderboard rows including input identities, prediction digests, denominators and numerical values. Each table row below uses one structured output per question. Missing includes empty or ambiguous answer fields. Unrecognized means a unique nonempty value failed the original label or coordinate parser. The two columns sum to all unparsed outputs. The last column overlaps those totals.

| Task | Questions | Format valid | Missing | Unrecognized | Unparsed despite valid format |
|---|---:|---:|---:|---:|---:|
| DDI | 656 | 656 | 0 | 478 | 478 |
| MedThinkVQA | 720 | 720 | 0 | 720 | 720 |
| Fitzpatrick17k | 3,000 | 3,000 | 0 | 1,313 | 1,313 |
| SkinCon | 31,008 | 31,008 | 0 | 0 | 0 |
| IU-Xray | 607 | 607 | 0 | 0 | 0 |
| VGMED_Box | 12,574 | 12,574 | 0 | 12,574 | 12,574 |
| VGMED_Box_coords | 12,574 | 12,574 | 0 | 8,185 | 8,185 |

All unparsed responses count as errors. Voting diagnostics, when available, are reported by sample budget separately.

### Training answer audit

The 47,651 examples included 45,000 weak Derm1M diagnosis targets and 2,651 binary finding targets. Exact comparisons after trimming and case folding found no training answer consisting of one option letter A through E, either requested benign/malignant label, or a complete numeric coordinate array. This distribution is consistent with a possible target-vocabulary mismatch. It does not establish which part of adaptation caused any performance change.

An additional review screen flagged three possible placeholders in Derm1M. The source labels are absent, a question mark and indeterminate. This screen cannot establish the error rate in the remaining weak labels. The case IDs remain under the local outputs/answer_space directory. We keep the original frozen cohort across the three arms, including those rows, and recommend adjudication when defining a new cohort. Code in scripts/audit_training_answers.py checks both source digests and reports aggregate counts. The revised test suite passed 92 tests.

The explicit coordinate instruction recovered 4,389 parseable structured VGMED boxes, yielding 9.31% pointing hits and 1.72% of questions with IoU at least 0.5. It reduced raw pointing hits from 25.99% to 24.22%. These are separate, exploratory sensitivity results. All eight rank exit codes were zero. The eight GPUs have switched to the Outcome-GRPO launch with the final immutable SFT adapter.

<!-- q9_outcome_open_v1 start -->
## Outcome GRPO · q9_outcome_open_v1

Last verified at 2026-12-15T03:40:22Z. Step 2,000/2,000. Duration 4.258 hours across launches. All 4 optimizer and RNG partitions are present. The 256 LoRA tensors are finite.

Latest `/225045038/CausalDDx/checkpoints/q9_outcome_open_v1/step_0002000`. Best `/225045038/CausalDDx/checkpoints/q9_outcome_open_v1/step_0001000`. Latest adapter SHA-256 `e0514832da438403bad76a4afb43ee092099af3084c624fcbbad6deb255d1aba`.

Verified step 2,000 against the shared model state, standalone export and all 4 Adam partitions. The first and second moments are finite with nonnegative second moments, all optimizer counters agree, and every rank RNG archive passes its CRC check.

All 64,000 ordered prompt groups match the independent replay through update 2,000. They produced 512,000 responses, 31,017,381 completion tokens and 3 length stops. The digest of the checked prefix is f568f9b2134555201507994e4eecba569633d41289bb715395cb467e44bf721c. The first-update mean absolute log probability difference was 0.001938. Maximum observed gradient norm 0.65852. Mean wall time per optimizer step 7.480 s, excluding setup, validation and checkpointing.

Token alignment covered 893,604 of 893,604 parsed observations. 23,853 of 64,000 prompt groups had at least one nonzero standardized advantage. Deduplication reduced frozen reference work to 372,698 distinct sequences across updates, preserving all 512,000 terms in the loss.

Mean policy-rank-zero train time 6.809 s per update and remaining synchronization or wait time 0.672 s. The mean of the per-step maximum generation times was 4.885 s. The matching mean for reference scoring on the rollout cards was 2.524 s. These phases overlap. Minimum free rollout memory was 1.47 GiB. Peak allocated policy memory was 39.00 GiB.

The following means use each rollout process’s logged batches at offsets 10, 20 and so on, through the most recent consumed batch. The paired training rank receives those completions through a local socket.

| Generator GPU | Trainer GPU | Sampled batches | Generation s | Reference s |
|---:|---:|---:|---:|---:|
| 0 | 4 | 199 | 4.555 | 2.158 |
| 1 | 5 | 199 | 4.602 | 2.199 |
| 2 | 6 | 199 | 4.646 | 2.219 |
| 3 | 7 | 199 | 4.606 | 2.200 |

Independent replay rechecked all 10 published pending batches (155,483 sampled tokens) against updates 4, 201, 401, 601, 801, 1001, 1201, 1401, 1601, 1801. The first was consumed after a process restart. Later comparisons re-evaluated saved queues without restarting the optimizer. Token counts, behavior versions, ordered prompt groups, outcome and format scores, evidence spans and distinct reference counts agreed with the consumed updates.

| Step | Rolling rollout Acc % | Mean KL | Validation Acc % | Positive F1 % | Negative specificity % | Invalid |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | – | – | 88.24 | 87.16 | 89.14 | 0 |
| 3 | 27.47 | 0.000083 | 88.54 | 87.54 | 89.14 | 0 |
| 200 | 32.49 | 0.006393 | 88.85 | 88.24 | 86.86 | 0 |
| 400 | 35.27 | 0.011823 | 88.54 | 88.18 | 84.57 | 0 |
| 600 | 36.41 | 0.014357 | 88.85 | 88.46 | 85.14 | 0 |
| 800 | 36.20 | 0.015277 | 89.16 | 88.75 | 85.71 | 0 |
| 1000 | 38.91 | 0.016998 | 89.47 | 89.24 | 84.57 | 0 |
| 1200 | 39.16 | 0.016291 | 89.16 | 88.67 | 86.29 | 0 |
| 1400 | 38.45 | 0.019467 | 88.85 | 88.31 | 86.29 | 0 |
| 1600 | 44.70 | 0.019216 | 89.16 | 88.75 | 85.71 | 0 |
| 1800 | 44.41 | 0.023645 | 88.24 | 87.66 | 85.71 | 0 |
| 2000 | 43.95 | 0.022508 | 88.54 | 87.95 | 86.29 | 0 |

Training statistics use the last 50 optimizer steps or all available steps if fewer. Validation metrics are over 323 fixed SkinCon prompts. They are separate from the 31,008 held-out test questions.

<!-- q9_outcome_open_v1 end -->

## 2026-12-14 23:30 UTC · IN_PROGRESS · Outcome policy and queued rollouts restored and verified

Outcome-GRPO passed the stop and restart check. The guard exited cleanly at update 3 and the fresh four-rank ZeRO-2 process restored every optimizer partition, global step and RNG state. All four ranks verified all 256 adapter tensors exactly. Code 98b4f95 independently replayed the four saved rollout files and matched update 4 with the correct behavior version, ordered prompt digest, 16,816 response tokens, 501 aligned evidence spans, 231 unique reference evaluations, 14 informative groups and zero length stops. The first-step SFT versus behavior mean absolute log-probability gap was 0.001938. All 93 unit tests passed. The run is continuing toward 2,000 steps under the 70-hour guard.

## 2026-12-14 23:35 UTC · IN_PROGRESS · Reconciled image-clustered VGMED comparisons and rollout timing

### VGMED · SFT-Only compared with Zero-shot · Qwen3.5-9B

All 12,574 localized questions enter the comparison. The paired bootstrap resamples 12,252 image paths and keeps repeated queries from the same image together. Changes are in percentage points with 95% percentile intervals from 10,000 draws, seed 2027. Malformed or missing boxes receive zero. The explicit coordinate condition is exploratory.

| Prompt | Endpoint | Zero-shot % | SFT-Only % | Change [95% interval] |
|---|---|---:|---:|---:|
| raw original | Pointing | 39.40 | 25.99 | -13.41 [-14.27, -12.55] |
| raw original | Mean IoU | 22.72 | 13.24 | -9.47 [-9.84, -9.10] |
| raw original | Acc at IoU ≥ 0.5 | 20.57 | 6.64 | -13.93 [-14.62, -13.23] |
| structured original | Pointing | 0.01 | 0.00 | -0.01 [-0.02, 0.00] |
| structured original | Mean IoU | 0.00 | 0.00 | 0.00 [-0.01, 0.00] |
| structured original | Acc at IoU ≥ 0.5 | 0.00 | 0.00 | 0.00 [0.00, 0.00] |
| raw explicit | Pointing | 45.78 | 24.22 | -21.56 [-22.45, -20.67] |
| raw explicit | Mean IoU | 25.93 | 12.32 | -13.61 [-14.00, -13.24] |
| raw explicit | Acc at IoU ≥ 0.5 | 23.22 | 5.36 | -17.86 [-18.61, -17.14] |
| structured explicit | Pointing | 40.42 | 9.31 | -31.11 [-31.99, -30.23] |
| structured explicit | Mean IoU | 21.85 | 4.75 | -17.10 [-17.51, -16.68] |
| structured explicit | Acc at IoU ≥ 0.5 | 18.21 | 1.72 | -16.49 [-17.20, -15.80] |



The decrease in raw pointing is also visible under the coordinate-specific instruction, despite the improved availability of parseable SFT boxes. These are generation metrics, separate from the upcoming spatial operator audit. Code 4de04ec passes 96 tests.

A one-second supplementary hardware profile from 23:31:46 through 23:34:55 UTC recorded 190 samples per GPU on the restarted Outcome-GRPO run. Average utilization by GPU 0 through 7 was 86.9, 91.1, 90.1, 89.6, 86.9, 88.3, 86.0 and 87.5 percent. The independent ten-second series retains all earlier startup and retry intervals.

### Matched evaluation inputs · 2026-12-15T02:54:27Z

All 122,278 SFT-only case and style pairs in seven common conditions match the Qwen3.5-9B zero-shot records in prompt SHA-256 and actual input length. Sources and labels have matching manifest digests. Each prediction shard was read again against its saved digest. Code 2f20490 records the combined prompt digest `6ec4a3cbf77a6441c16b44f1e6ab90e0c920a8b4bc2354afb4339cad4cf0b85d`. The same checks will cover both GRPO adapters and greedy versus sampled MedThinkVQA inputs. These checks concern prompt text, case identity and length. They cannot establish patient independence.

## 2026-12-15T03:44:13Z · Outcome-GRPO metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | DDI full_ood_656 | raw | 656 | 44.51 | 59.07 | 44.52 | 89.47 | – | – | – | – |
| Qwen3.5-9B | DDI V-VI | raw | 207 | 36.23 | 51.95 | 36.22 | 81.25 | – | – | – | – |
| Qwen3.5-9B | DDI full_ood_656 | structured | 656 | 24.24 | 18.85 | 27.66 | 7.60 | – | – | – | – |
| Qwen3.5-9B | DDI V-VI | structured | 207 | 24.64 | 20.40 | 28.82 | 12.50 | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test | raw | 720 | 40.42 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test | structured | 720 | 0.00 | – | – | – | – | – | – | – |
| Qwen3.5-9B | Fitzpatrick17k ood_3k | raw | 3000 | 75.00 | 75.00 | 75.01 | 82.67 | – | – | – | – |
| Qwen3.5-9B | Fitzpatrick17k ood_3k | structured | 3000 | 42.97 | 42.97 | 43.33 | 7.47 | – | – | – | – |

Qwen3.5-9B DDI raw at 512 tokens · 1/656 unparsed, 0 at cap.

Qwen3.5-9B DDI structured at 512 tokens · 422/656 unparsed, 0 at cap, 656 format-valid.

Qwen3.5-9B MedThinkVQA raw at 512 tokens · 1/720 unparsed, 0 at cap.

Qwen3.5-9B MedThinkVQA structured at 512 tokens · 718/720 unparsed, 0 at cap, 719 format-valid.

Qwen3.5-9B Fitzpatrick17k raw at 512 tokens · 13/3000 unparsed, 0 at cap.

Qwen3.5-9B Fitzpatrick17k structured at 512 tokens · 1135/3000 unparsed, 0 at cap, 3000 format-valid.

## 2026-12-15T03:52:24Z · Outcome-GRPO metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | SkinCon test_content_grouped | raw | 31008 | 91.85 | – | 31.59 | – | 92.18 | 58.01 | – | – |
| Qwen3.5-9B | SkinCon test_content_grouped | structured | 31008 | 92.32 | – | 33.37 | – | 92.68 | 59.50 | – | – |
| Qwen3.5-9B | IU-Xray test_explicit | raw | 607 | 98.35 | – | 64.35 | – | 99.10 | 90.20 | – | – |
| Qwen3.5-9B | IU-Xray test_explicit | structured | 607 | 98.35 | – | 63.66 | – | 99.28 | 90.00 | – | – |

Qwen3.5-9B SkinCon raw at 512 tokens · 0/31008 unparsed, 0 at cap.

Qwen3.5-9B SkinCon structured at 512 tokens · 0/31008 unparsed, 0 at cap, 31008 format-valid.

Qwen3.5-9B IU-Xray raw at 512 tokens · 0/607 unparsed, 0 at cap.

Qwen3.5-9B IU-Xray structured at 512 tokens · 0/607 unparsed, 0 at cap, 607 format-valid.

## 2026-12-15T04:02:21Z · Outcome-GRPO metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | VGMED localization_IoU50 | raw | 12574 | 6.82 | – | – | – | – | – | 26.39 | 13.54 |
| Qwen3.5-9B | VGMED localization_IoU50 | structured | 12574 | 0.00 | – | – | – | – | – | 0.00 | 0.00 |
| Qwen3.5-9B | VGMED localization_IoU50_coords_sensitivity | raw | 12574 | 6.09 | – | – | – | – | – | 25.97 | 13.36 |
| Qwen3.5-9B | VGMED localization_IoU50_coords_sensitivity | structured | 12574 | 3.51 | – | – | – | – | – | 17.18 | 8.82 |

Qwen3.5-9B VGMED raw at 512 tokens · 2158/12574 unparsed, 0 at cap.

Qwen3.5-9B VGMED structured at 512 tokens · 12574/12574 unparsed, 0 at cap, 12574 format-valid.

Qwen3.5-9B VGMED raw at 512 tokens · 65/12574 unparsed, 0 at cap.

Qwen3.5-9B VGMED structured at 512 tokens · 5528/12574 unparsed, 0 at cap, 12574 format-valid.

## 2026-12-15T04:09:14Z · Outcome-GRPO metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | MedThinkVQA test_Maj@1 | structured | 720 | 0.14 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test_Maj@2 | structured | 720 | 0.14 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test_Maj@4 | structured | 720 | 0.28 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test_Maj@8 | structured | 720 | 0.56 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test_Maj@16 | structured | 720 | 1.11 | – | – | – | – | – | – | – |

Qwen3.5-9B MedThinkVQA structured at 512 tokens · 11483/11520 unparsed, 0 at cap.

## 2026-12-15T04:14:51Z · Outcome-GRPO metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | MedThinkVQA test_Maj@1 | raw | 720 | 39.03 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test_Maj@2 | raw | 720 | 39.31 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test_Maj@4 | raw | 720 | 39.86 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test_Maj@8 | raw | 720 | 39.72 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test_Maj@16 | raw | 720 | 40.42 | – | – | – | – | – | – | – |

Qwen3.5-9B MedThinkVQA raw at 512 tokens · 103/11520 unparsed, 0 at cap.

### Output audit · Qwen3.5-9B · Outcome-GRPO

Recomputed 145,318 predictions from 72 shards and matched all 26 leaderboard rows including input identities, prediction digests, denominators and numerical values. Each table row below uses one structured output per question. Missing includes empty or ambiguous answer fields. Unrecognized means a unique nonempty value failed the original label or coordinate parser. The two columns sum to all unparsed outputs. The last column overlaps those totals.

| Task | Questions | Format valid | Missing | Unrecognized | Unparsed despite valid format |
|---|---:|---:|---:|---:|---:|
| DDI | 656 | 656 | 0 | 422 | 422 |
| MedThinkVQA | 720 | 719 | 1 | 717 | 717 |
| Fitzpatrick17k | 3,000 | 3,000 | 0 | 1,135 | 1,135 |
| SkinCon | 31,008 | 31,008 | 0 | 0 | 0 |
| IU-Xray | 607 | 607 | 0 | 0 | 0 |
| VGMED_Box | 12,574 | 12,574 | 0 | 12,574 | 12,574 |
| VGMED_Box_coords | 12,574 | 12,574 | 0 | 5,528 | 5,528 |

All unparsed responses count as errors. Voting diagnostics, when available, are reported by sample budget separately.

Across seven conditions, all 122,278 case and style pairs matched the same backbone’s zero-shot evaluation in prompt SHA-256 and actual input length. The input and label manifest hashes agree. The joint prompt digest is `6ec4a3cbf77a6441c16b44f1e6ab90e0c920a8b4bc2354afb4339cad4cf0b85d`. All 1,440 MedThinkVQA sample groups also used the exact prompt, input length and adapter of the corresponding greedy evaluation.

## Outcome-GRPO compared with SFT-Only on Qwen3.5-9B

All score changes are in percentage points. Estimates are paired by input. The 95% percentile intervals use 10,000 resamples with seed 2027, with the same sampled units for both methods. The units are complete questions for MedThinkVQA, studies for IU-Xray, images for the dermatology classification datasets and 644 content groups for SkinCon. The estimates cover the empirical evaluation sets and exclude training randomness. Multiple comparisons are unadjusted. Unparsed outputs count as errors.

### Structured prompt

| Model | Dataset | Metric | Units | SFT-Only | Outcome-GRPO | Change [95% interval] |
|---|---|---|---:|---:|---:|---:|
| Qwen3.5-9B | DDI | BAcc | 656 | 15.33 | 18.85 | +3.52 [+0.53, +6.48] |
| Qwen3.5-9B | DDI | Mal. Sens. | 656 | 4.68 | 7.60 | +2.92 [-1.72, +7.83] |
| Qwen3.5-9B | DDI-V-VI | BAcc | 207 | 16.21 | 20.40 | +4.19 [-2.94, +11.25] |
| Qwen3.5-9B | DDI-V-VI | Mal. Sens. | 207 | 10.42 | 12.50 | +2.08 [-10.26, +14.29] |
| Qwen3.5-9B | Fitzpatrick17k | Acc | 3000 | 37.93 | 42.97 | +5.03 [+3.63, +6.40] |
| Qwen3.5-9B | Fitzpatrick17k | BAcc | 3000 | 37.93 | 42.97 | +5.03 [+3.64, +6.41] |
| Qwen3.5-9B | MedThinkVQA | Acc | 720 | 0.00 | 0.00 | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | IU-Xray | Pos F1 | 338 | 87.23 | 90.00 | +2.77 [-2.13, +8.39] |
| Qwen3.5-9B | IU-Xray | Neg. Spec. | 338 | 99.64 | 99.28 | -0.36 [-0.90, +0.00] |
| Qwen3.5-9B | SkinCon all | Pos F1 | 644 | 64.41 | 59.50 | -4.91 [-5.73, -4.08] |
| Qwen3.5-9B | SkinCon all | Neg. Spec. | 644 | 94.98 | 92.68 | -2.30 [-2.49, -2.11] |
| Qwen3.5-9B | SkinCon seen | Pos F1 | 644 | 66.88 | 62.28 | -4.60 [-5.42, -3.77] |
| Qwen3.5-9B | SkinCon seen | Neg. Spec. | 644 | 94.33 | 91.94 | -2.39 [-2.60, -2.19] |
| Qwen3.5-9B | SkinCon unseen | Pos F1 | 644 | 36.54 | 32.79 | -3.75 [-7.04, -0.25] |
| Qwen3.5-9B | SkinCon unseen | Neg. Spec. | 644 | 97.34 | 95.37 | -1.97 [-2.36, -1.59] |

SkinCon counts below pair the same image and concept across both methods. Rows use the reference annotation. A and P stand for absent and present. X means an unparsed answer. Arrows go from the first method to the second.

| Subset | Truth | N | A → P | P → A | A → X | X → A | P → X | X → P | Unchanged |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| all | present | 2006 | 105 | 1 | 0 | 0 | 0 | 0 | 1900 |
| all | absent | 29002 | 683 | 16 | 0 | 0 | 0 | 0 | 28303 |
| seen | present | 1833 | 90 | 1 | 0 | 0 | 0 | 0 | 1742 |
| seen | absent | 22715 | 555 | 12 | 0 | 0 | 0 | 0 | 22148 |
| unseen | present | 173 | 15 | 0 | 0 | 0 | 0 | 0 | 158 |
| unseen | absent | 6287 | 128 | 4 | 0 | 0 | 0 | 0 | 6155 |

On 29,002 negative annotations, the change in correct exclusions is -667 from switches between labels and +0 from transitions involving an unparsed answer.

### Raw prompt

| Model | Dataset | Metric | Units | SFT-Only | Outcome-GRPO | Change [95% interval] |
|---|---|---|---:|---:|---:|---:|
| Qwen3.5-9B | DDI | BAcc | 656 | 54.05 | 59.07 | +5.01 [+2.61, +7.36] |
| Qwen3.5-9B | DDI | Mal. Sens. | 656 | 95.32 | 89.47 | -5.85 [-9.50, -2.52] |
| Qwen3.5-9B | DDI-V-VI | BAcc | 207 | 49.29 | 51.95 | +2.65 [-2.72, +7.60] |
| Qwen3.5-9B | DDI-V-VI | Mal. Sens. | 207 | 91.67 | 81.25 | -10.42 [-19.57, -2.22] |
| Qwen3.5-9B | Fitzpatrick17k | Acc | 3000 | 70.27 | 75.00 | +4.73 [+3.30, +6.20] |
| Qwen3.5-9B | Fitzpatrick17k | BAcc | 3000 | 70.27 | 75.00 | +4.73 [+3.41, +6.08] |
| Qwen3.5-9B | MedThinkVQA | Acc | 720 | 42.22 | 40.42 | -1.81 [-3.75, +0.14] |
| Qwen3.5-9B | IU-Xray | Pos F1 | 338 | 89.80 | 90.20 | +0.40 [-3.61, +4.64] |
| Qwen3.5-9B | IU-Xray | Neg. Spec. | 338 | 99.46 | 99.10 | -0.36 [-0.91, +0.00] |
| Qwen3.5-9B | SkinCon all | Pos F1 | 644 | 62.46 | 58.01 | -4.45 [-5.18, -3.72] |
| Qwen3.5-9B | SkinCon all | Neg. Spec. | 644 | 94.33 | 92.18 | -2.15 [-2.33, -1.97] |
| Qwen3.5-9B | SkinCon seen | Pos F1 | 644 | 65.11 | 61.18 | -3.92 [-4.68, -3.16] |
| Qwen3.5-9B | SkinCon seen | Neg. Spec. | 644 | 93.73 | 91.58 | -2.15 [-2.35, -1.95] |
| Qwen3.5-9B | SkinCon unseen | Pos F1 | 644 | 35.83 | 30.50 | -5.34 [-7.68, -2.93] |
| Qwen3.5-9B | SkinCon unseen | Neg. Spec. | 644 | 96.48 | 94.35 | -2.13 [-2.53, -1.75] |

SkinCon counts below pair the same image and concept across both methods. Rows use the reference annotation. A and P stand for absent and present. X means an unparsed answer. Arrows go from the first method to the second.

| Subset | Truth | N | A → P | P → A | A → X | X → A | P → X | X → P | Unchanged |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| all | present | 2006 | 89 | 1 | 0 | 0 | 0 | 0 | 1916 |
| all | absent | 29002 | 647 | 24 | 0 | 0 | 0 | 0 | 28331 |
| seen | present | 1833 | 80 | 1 | 0 | 0 | 0 | 0 | 1752 |
| seen | absent | 22715 | 509 | 20 | 0 | 0 | 0 | 0 | 22186 |
| unseen | present | 173 | 9 | 0 | 0 | 0 | 0 | 0 | 164 |
| unseen | absent | 6287 | 138 | 4 | 0 | 0 | 0 | 0 | 6145 |

On 29,002 negative annotations, the change in correct exclusions is -623 from switches between labels and +0 from transitions involving an unparsed answer.

### VGMED · Outcome-GRPO compared with SFT-Only · Qwen3.5-9B

All 12,574 localized questions enter the comparison. The paired bootstrap resamples 12,252 image paths and keeps repeated queries from the same image together. Changes are in percentage points with 95% percentile intervals from 10,000 draws, seed 2027. Malformed or missing boxes receive zero. The explicit coordinate condition is exploratory.

| Prompt | Endpoint | SFT-Only % | Outcome-GRPO % | Change [95% interval] |
|---|---|---:|---:|---:|
| raw original | Pointing | 25.99 | 26.39 | +0.40 [-0.14, +0.94] |
| raw original | Mean IoU | 13.24 | 13.54 | +0.30 [+0.13, +0.47] |
| raw original | Acc at IoU ≥ 0.5 | 6.64 | 6.82 | +0.17 [-0.16, +0.51] |
| structured original | Pointing | 0.00 | 0.00 | 0.00 [0.00, 0.00] |
| structured original | Mean IoU | 0.00 | 0.00 | 0.00 [0.00, 0.00] |
| structured original | Acc at IoU ≥ 0.5 | 0.00 | 0.00 | 0.00 [0.00, 0.00] |
| raw explicit | Pointing | 24.22 | 25.97 | +1.74 [+1.22, +2.27] |
| raw explicit | Mean IoU | 12.32 | 13.36 | +1.04 [+0.88, +1.20] |
| raw explicit | Acc at IoU ≥ 0.5 | 5.36 | 6.09 | +0.73 [+0.40, +1.07] |
| structured explicit | Pointing | 9.31 | 17.18 | +7.87 [+7.24, +8.48] |
| structured explicit | Mean IoU | 4.75 | 8.82 | +4.06 [+3.83, +4.30] |
| structured explicit | Acc at IoU ≥ 0.5 | 1.72 | 3.51 | +1.79 [+1.47, +2.12] |


## MedThinkVQA test-time scaling · Outcome-GRPO · structured

Each of the 720 questions has 16 samples at temperature 0.8 with a 512-token cap, for 11,520 traces. Each budget takes a prefix of the same draws, with a per-question seed from the first 32 bits of SHA-256 over the string 2027/ID. The prompt and stopping rule match greedy evaluation for this style. Voting ignores invalid answers. An empty vote counts as incorrect. Ties use the earliest sampled valid label among tied winners. N = 1 is a single random draw. Reported changes compare to that draw in percentage points. Paired 95% percentile intervals resample questions 10,000 times with seed 2027. They omit training and resampling-of-completions variability.

| N | Correct / 720 | Acc % | No valid votes | Gains | Losses | Change [95% interval] |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 1 | 0.14 | 715 | 0 | 0 | +0.00 [+0.00, +0.00] |
| 2 | 1 | 0.14 | 714 | 0 | 0 | +0.00 [+0.00, +0.00] |
| 4 | 2 | 0.28 | 711 | 1 | 0 | +0.14 [+0.00, +0.42] |
| 8 | 4 | 0.56 | 707 | 3 | 0 | +0.42 [+0.00, +0.97] |
| 16 | 8 | 1.11 | 698 | 7 | 0 | +0.97 [+0.28, +1.67] |

The 11,520 traces included 11483 unparsed and 0 length-capped samples. Derm7pt voting is pending authorized source access. The prediction digest is 21e8ce28b382bcf2d423124faf47eff4c9e0d9fd67d92a3b5bea4fc50d3330cf.

## MedThinkVQA test-time scaling · Outcome-GRPO · raw

Each of the 720 questions has 16 samples at temperature 0.8 with a 512-token cap, for 11,520 traces. Each budget takes a prefix of the same draws, with a per-question seed from the first 32 bits of SHA-256 over the string 2027/ID. The prompt and stopping rule match greedy evaluation for this style. Voting ignores invalid answers. An empty vote counts as incorrect. Ties use the earliest sampled valid label among tied winners. N = 1 is a single random draw. Reported changes compare to that draw in percentage points. Paired 95% percentile intervals resample questions 10,000 times with seed 2027. They omit training and resampling-of-completions variability.

| N | Correct / 720 | Acc % | No valid votes | Gains | Losses | Change [95% interval] |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 281 | 39.03 | 6 | 0 | 0 | +0.00 [+0.00, +0.00] |
| 2 | 283 | 39.31 | 2 | 2 | 0 | +0.28 [+0.00, +0.69] |
| 4 | 287 | 39.86 | 0 | 16 | 10 | +0.83 [-0.56, +2.22] |
| 8 | 286 | 39.72 | 0 | 22 | 17 | +0.69 [-0.97, +2.36] |
| 16 | 291 | 40.42 | 0 | 26 | 16 | +1.39 [-0.42, +3.19] |

The 11,520 traces included 103 unparsed and 0 length-capped samples. Derm7pt voting is pending authorized source access. The prediction digest is e88d85fc58c45db615c8dc39ed2468edb32142c8d0d9b90e6dd837706c667c65.

The SkinCon structured comparison lost 4.91 points in positive F1 and 2.30 in specificity. Outcome GRPO recovered 105 missed positive annotations and lost one previously correct positive, alongside 683 new false positives and 16 recovered exclusions. The 16-draw raw MedThinkVQA vote gained 1.39 percentage points over the first random draw, with a paired 95% interval from -0.42 to +3.19. Structured voting returned no usable option on 698 of 720 cases even at 16 draws. Greedy scores and sampled scores are reported separately. The occlusion branch launched from the same final SFT adapter at 04:14:50 UTC. It uses the paired placement check in code 2b3d50e, with the same sampling settings and complete checkpoint queues.

<!-- q9_occlusion_open_v1 start -->
## Occlusion V-PMI GRPO · q9_occlusion_open_v1

Last verified at 2026-12-15T10:36:29Z. Step 2,000/2,000. Duration 6.348 hours across launches. All 4 optimizer and RNG partitions are present. The 256 LoRA tensors are finite.

Latest `/225045038/CausalDDx/checkpoints/q9_occlusion_open_v1/step_0002000`. Best `/225045038/CausalDDx/checkpoints/q9_occlusion_open_v1/step_0000600`. Latest adapter SHA-256 `916583d648531a0ef94883e92768e89b055ce0759eabf7dd2df2d7d61236bd15`.

Verified step 2,000 against the shared model state, standalone export and all 4 Adam partitions. The first and second moments are finite with nonnegative second moments, all optimizer counters agree, and every rank RNG archive passes its CRC check.

All 64,000 ordered prompt groups match the independent replay through update 2,000. They produced 512,000 responses, 34,563,149 completion tokens and 1,068 length stops. The digest of the checked prefix is f568f9b2134555201507994e4eecba569633d41289bb715395cb467e44bf721c. The first-update mean absolute log probability difference was 0.001915. Maximum observed gradient norm 21.70722. Mean wall time per optimizer step 11.163 s, excluding setup, validation and checkpointing.

The original observation-body comparison uses the span after the opening tag for both likelihood scoring and local advantage assignment.

Token alignment covered 851,270 of 851,278 parsed observations. 46,532 of 64,000 prompt groups had at least one nonzero standardized advantage. Deduplication reduced frozen reference work to 419,528 distinct sequences across updates, preserving all 512,000 terms in the loss.

Mean policy-rank-zero train time 9.067 s per update and remaining synchronization or wait time 2.096 s. The mean of the per-step maximum generation times was 7.179 s. The matching mean for reference scoring on the rollout cards was 3.738 s. These phases overlap. Minimum free rollout memory was 0.84 GiB. Peak allocated policy memory was 39.91 GiB.

Code 2b3d50e assigned both conditions of every third reference microbatch to the corresponding policy rank. This accounted for 140,746 distinct sequences (33.55%). The mean of the slowest policy reference calls was 1.951 s per step, included in training time. Each policy temporarily installed the frozen SFT adapter. Every checkpoint holds a fully scored pending batch until the final update.

After update 1 all four ranks rescored the entire next batch on their policy cards. Across both original and gray images, the maximum absolute difference in individual token log probabilities was 0. The largest rank mean absolute error was 0 against the prespecified 0.001 tolerance.

Mean original-minus-gray reference log probabilities, summed within each evidence span before standardization.

| Sign | Matched spans | Mean log probability difference |
|---|---:|---:|
| positive | 787,164 | 4.413559 |
| negative | 64,106 | 0.170713 |

The following means use each rollout process’s logged batches at offsets 10, 20 and so on, through the most recent consumed batch. The paired training rank receives those completions through a local socket.

| Generator GPU | Trainer GPU | Sampled batches | Generation s | Reference s |
|---:|---:|---:|---:|---:|
| 0 | 4 | 199 | 6.010 | 3.290 |
| 1 | 5 | 199 | 5.958 | 3.350 |
| 2 | 6 | 199 | 6.052 | 3.384 |
| 3 | 7 | 199 | 5.941 | 3.371 |

Independent replay rechecked all 21 published pending batches (365,024 sampled tokens) against updates 4, 184, 201, 395, 401, 599, 601, 800, 801, 999, 1001, 1196, 1201, 1380, 1401, 1518, 1601, 1704, 1801, 1901, 1999. The first was consumed after a process restart. Later comparisons re-evaluated saved queues without restarting the optimizer. Token counts, behavior versions, ordered prompt groups, outcome and format scores, evidence spans and distinct reference counts agreed with the consumed updates. Both polarity-specific log probability differences also matched on each replay.

| Step | Rolling rollout Acc % | Mean KL | Validation Acc % | Positive F1 % | Negative specificity % | Invalid |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | – | – | 88.24 | 87.16 | 89.14 | 0 |
| 3 | 27.08 | 0.000087 | 88.54 | 87.54 | 89.14 | 0 |
| 183 | 30.88 | 0.006015 | 88.54 | 87.87 | 86.86 | 0 |
| 200 | 32.38 | 0.006861 | 88.54 | 87.87 | 86.86 | 0 |
| 394 | 34.96 | 0.013221 | 88.54 | 88.25 | 84.00 | 0 |
| 400 | 35.60 | 0.013532 | 88.54 | 88.18 | 84.57 | 0 |
| 598 | 36.38 | 0.014145 | 89.47 | 89.24 | 84.57 | 0 |
| 600 | 36.49 | 0.014182 | 89.78 | 89.52 | 85.14 | 0 |
| 799 | 36.15 | 0.016062 | 89.47 | 89.17 | 85.14 | 0 |
| 800 | 36.18 | 0.016012 | 88.85 | 88.54 | 84.57 | 0 |
| 998 | 38.98 | 0.016529 | 89.78 | 89.59 | 84.57 | 0 |
| 1000 | 39.27 | 0.016465 | 89.78 | 89.59 | 84.57 | 0 |
| 1195 | 38.90 | 0.018108 | 89.16 | 88.75 | 85.71 | 0 |
| 1200 | 39.02 | 0.018354 | 89.16 | 88.75 | 85.71 | 0 |
| 1379 | 37.36 | 0.298679 | 89.16 | 88.60 | 86.86 | 0 |
| 1400 | 36.57 | 0.369120 | 88.85 | 88.31 | 86.29 | 0 |
| 1517 | 36.72 | 0.534102 | 87.93 | 87.38 | 85.14 | 1 |
| 1600 | 38.62 | 0.539319 | 88.54 | 88.03 | 85.71 | 0 |
| 1703 | 37.81 | 0.586893 | 87.62 | 86.93 | 85.71 | 3 |
| 1800 | 39.02 | 0.575268 | 87.31 | 86.56 | 85.71 | 4 |
| 1900 | 38.99 | 0.588276 | 85.76 | 84.97 | 84.00 | 10 |
| 1998 | 38.34 | 0.642767 | 86.07 | 85.25 | 84.57 | 12 |
| 2000 | 37.85 | 0.643249 | 86.38 | 85.62 | 84.57 | 11 |

Training statistics use the last 50 optimizer steps or all available steps if fewer. Validation metrics are over 323 fixed SkinCon prompts. They are separate from the 31,008 held-out test questions.

<!-- q9_occlusion_open_v1 end -->

The initial 323-question validation exactly matches the outcome branch. The full original and gray reference replay on all four policy ranks after update one had zero mean and maximum absolute discrepancy from the split scores. Sampled response lengths differ slightly even at the first update. Matching the prompt schedule and seed does not imply identical sampled text. The planned open-cohort arm uses the repository parser’s observation body span. We are checking for a potential limitation arising from the concept and status already appearing in the opening tag.

## Occlusion reward scope · diagnostic and sensitivity plan · 2026-12-15T04:19:57Z

The planned occlusion control is running. No held-out result from either occlusion condition was available when recording this additional comparison. The diagnostic below uses only the four pending training queues from the three-step checkpoint, with 32 prompts and 256 completions. All four policy ranks restored their 256 LoRA tensors. A full recomputation after the first optimizer step matched both conditions on all sampled tokens exactly.

The parser supplied with the project locates only the text inside the observation element. That text typically repeats the concept and polarity from the opening tag. Conditional on that tag, predicting the text can require almost no visual information. An original-minus-gray likelihood comparison over that range can miss the visual choice of concept and polarity. Matching the sampled BPE tokens preserved all 503 parsed observations in this diagnostic.

| Scored range | Sign | Spans | Mean absolute log probability difference | Absolute difference ≤ 0.00001 |
|---|---|---:|---:|---:|
| Body | Positive | 466 | 0.000000383 | 466 |
| Body | Negative | 37 | 0.000020506 | 27 |
| Concept, status and body | Positive | 466 | 2.420389 | 0 |
| Concept, status and body | Negative | 37 | 0.204908 | 0 |

Only 10 of 32 prompt groups had nonzero standardized process advantages using the body. All 32 did when scoring from the first byte of the concept value through the end of the observation text, including the status. The latter range omits the fixed markup prefix and closing delimiter. A sampled token overlapping a boundary is included in full. The magnitude cutoff in this table is descriptive. Training continues to use the existing standard deviation floor of 0.000001. These 32 groups are a diagnostic sample from training, with no estimate of held-out performance.

Preserve the original 2,000-step **Occlusion-VPMI-GRPO** body-only control. Separately run **Occlusion-FullStep-GRPO** from the identical final SFT checkpoint with the extended range for both likelihood and advantage assignment. Keep the original prompt order, objective weights, generation settings, gray images, KL term, optimizer and step count. Use the final model in each case. Report both conditions regardless of sign. Compare both with Outcome-GRPO and each other on the same available benchmarks, showing structured SkinCon positive F1 and negative specificity as the key paired endpoints. The additional analysis was motivated by this training diagnostic. It is a sensitivity test, separate from the original body-only result. No ground-truth sign or test labels enter the reward.

## 2026-12-15 06:00 UTC · BLOCKED · HTTP 403 GatedRepo for both MedGemma and DermLIP after successful HF login

Partial access blocker during the requested authenticated inventory refresh. Discovery again selected /225045038/models. The Hugging Face CLI authenticated and whoami returned exit code 0. Hub metadata was readable, but the authenticated config and weight requests below were denied. The MedGemma access form requires license acknowledgement, and the DermLIP access form requires researcher information and a noncommercial use commitment. No key, identity, token name or signed URL is included. Running Qwen experiments are unaffected.

```text
GET https://huggingface.co/google/medgemma-4b-it/resolve/290cda5eeccbee130f987c4ad74a59ae6f196408/config.json
HTTP 403 Forbidden
x-error-code: GatedRepo
x-error-message: Access to model google/medgemma-4b-it is restricted and you are not in the authorized list. Visit https://huggingface.co/google/medgemma-4b-it to ask for access.
Access to model google/medgemma-4b-it is restricted and you are not in the authorized list. Visit https://huggingface.co/google/medgemma-4b-it to ask for access.

GET https://huggingface.co/google/medgemma-4b-it/resolve/290cda5eeccbee130f987c4ad74a59ae6f196408/model-00001-of-00002.safetensors
HTTP 403 Forbidden
x-error-code: GatedRepo
x-error-message: Access to model google/medgemma-4b-it is restricted and you are not in the authorized list. Visit https://huggingface.co/google/medgemma-4b-it to ask for access.
Access to model google/medgemma-4b-it is restricted and you are not in the authorized list. Visit https://huggingface.co/google/medgemma-4b-it to ask for access.

GET https://huggingface.co/redlessone/DermLIP_PanDerm-base-w-PubMed-256/resolve/b455d4ca3b39a742ae9a8ea7d3246216c6d4bf4f/open_clip_model.safetensors
HTTP 403 Forbidden
x-error-code: GatedRepo
x-error-message: Access to model redlessone/DermLIP_PanDerm-base-w-PubMed-256 is restricted and you are not in the authorized list. Visit https://huggingface.co/redlessone/DermLIP_PanDerm-base-w-PubMed-256 to ask for access.
Access to model redlessone/DermLIP_PanDerm-base-w-PubMed-256 is restricted and you are not in the authorized list. Visit https://huggingface.co/redlessone/DermLIP_PanDerm-base-w-PubMed-256 to ask for access.
```

## 2026-12-15 06:00 UTC · IN_PROGRESS · Qwen controls continue

Only the two model downloads are blocked. The active occlusion arm passed step 680. The 600-step checkpoint and both pending evaluations remain on their original schedule. The inventory retains the exact unavailable revisions. Both weights will be rechecked if access changes.

## HF authorization restored · 2026-12-15T06:11:47Z

Both official model repositories now permit downloads. DermLIP safetensors and the standalone text config passed hash verification. MedGemma is downloading. The [model inventory](../INVENTORY/SERVER_MODELS.md) supersedes earlier authorization failures. Schedule the missing zero-shot evaluations as soon as the current eight-rank experiments release the GPUs. DermLIP is a two-tower similarity classifier and will receive a separate dermatology-only evaluation. The frozen training cohort remains unchanged.

## Run order after authorization · 2026-12-15T06:28:55Z

Finish and evaluate the original occlusion control first. Insert the newly authorized MedGemma zero-shot and DermLIP cosine baselines, then a single MedGemma frozen feature pass, before the prespecified full-observation control. Results for those two newly available models belong to [TASK-001](TASK-001_report.md). No training data, schedule, reward definition or starting weights have changed.

The original MedGemma has 476 LoRA tensors spanning all 34 layers and 59,604,992 adapter parameters. The standalone scaled concept embeddings agree exactly with the language model on four test names. A real-weight BF16 CPU check on one single-view and one two-view validation example found zero maximum absolute difference for both the projected tokens and the language hidden states. Tokenization matched the native multimodal template for 24 training and 16 validation cases. The 47,651 training rows encode to 20,218,389 tokens with maximum length 727. The 515 validation rows have 278,923 tokens with maximum length 717. GPU smoke training and the final audit remain pending for TASK-003.

## Interim check of the positive reward · update 1,200

The recent higher positive mean motivated a check for concentrated scores. At 13 saved queues through step 1,200 we re-evaluated 3,328 sampled responses from 416 prompt groups. Counts and raw means for the applied body range reconciled with the consumed updates for both polarities. Of 5,426 positive spans, 6 have absolute differences above 0.1. The median magnitude is 1.19209e-07 and the maximum is 11.9404.

The 55 largest magnitudes account for 99.992% of the absolute score total and 12.114% of the absolute standardized advantages on those same observations. Including the concept and status on the same saved responses, the corresponding shares for that range's own largest scores are 4.373% and 1.707%. This motivates reporting both raw and standardized concentrations. The observations are training data, the later arm has yet to run and these shares do not measure policy gradients. No optimizer settings changed. See code revision `eea2baa` for the definitions.

## Follow-up on the shift in phrasing · update 1,400

The earlier description of a few extreme scores applied to the saved samples through checkpoint 1,200. Behavior has since changed. We checked the queued positive and negative scores against all 15 corresponding updates through 1,401. The medians below use absolute log differences. A template match compares the generated body with the SFT wording for the same generated concept and status. It does not check the truth of the finding.

| Update | Positive template matches | Positive median | Positive above 0.1 | Negative template matches | Negative median |
|---:|---:|---:|---:|---:|---:|
| 1,201 | 430/434 | 1.19e-7 | 4/434 | 30/30 | 1.19e-7 |
| 1,380 | 136/400 | 1.645 | 267/400 | 45/45 | 3.58e-7 |
| 1,401 | 48/383 | 4.661 | 327/383 | 24/24 | 1.19e-7 |

Over updates 1,201–1,400, sampled training answers were 0.75 percentage points less accurate than Outcome-GRPO on the same 6,400 ordered prompts. The runs used independently sampled completions. The higher log differences coincided with changes in phrasing, KL and generation length. This association alone cannot show a gain in clinical accuracy or establish the positive versus negative hypothesis. Code revision `d9b8710` records both template and annotation counts per saved queue.

| Updates | Arm | Accuracy % | Format % | Tokens / response | Length stops | Mean KL | Time / update (s) |
|---|---|---:|---:|---:|---:|---:|---:|
| 1,001–1,200 | Outcome-GRPO | 38.160 | 99.998 | 61.75 | 1 | 0.01590 | 7.54 |
| 1,001–1,200 | Occlusion-VPMI-GRPO | 38.178 | 99.996 | 61.62 | 1 | 0.01712 | 8.71 |
| 1,201–1,400 | Outcome-GRPO | 38.738 | 100.000 | 60.33 | 0 | 0.01849 | 7.40 |
| 1,201–1,400 | Occlusion-VPMI-GRPO | 37.988 | 99.777 | 62.03 | 39 | 0.15489 | 9.92 |

## Execution order update · 2026-12-15T08:26:28Z

The longer tail of generated answers increased the last 15-step average to about 16.8 seconds per update. As of checkpoint 1,517 the original 323-prompt validation has positive F1 of 87.38% and specificity of 85.14% with one invalid answer. The subsequent screen flagged 16 of these validation images. The primary run still uses all 2,000 steps with no test-based checkpoint selection.

Complete the prescribed baseline evaluation and the newly authorized MedGemma and DermLIP evaluations. Give the dispatched three-backbone Stage 1 runs and probe audits priority over the additional full-span comparison. The latter remains specified as a separate 2,000-update comparison with the same prompts and initial SFT snapshot. No evaluation result has been used to select or discard a treatment. At Stage 1, report both the original 646-image audit and the 602-image sensitivity cohort using the same model, probe, editor and thresholds.

The [texture check](TASK-002_overlap.md#texture-agreement-on-flagged-images) found agreement in at least a quarter of the tiles on 245 of the 311 flagged validation or test paths. The original exclusion lock applies to all reported sensitivity analyses. Reported validation curves retain the 17 flagged validation cases.

**Further image review.** The training-side search identified one additional Fitzpatrick17k test image. The first evaluation-side selection remains locked at 2,754 images. A [follow-up](TASK-002_overlap.md#additional-fitzpatrick17k-exclusion) separately checks 2,753. The [training-side sensitivity analysis](TASK-002_filtered.md) preserves all original held-out inputs while removing 279 training cases.

## 2026-12-15T10:41:14Z · Occlusion-VPMI-GRPO metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | DDI full_ood_656 | raw | 656 | 41.46 | 57.38 | 41.79 | 90.64 | – | – | – | – |
| Qwen3.5-9B | DDI V-VI | raw | 207 | 31.88 | 49.84 | 32.68 | 83.33 | – | – | – | – |
| Qwen3.5-9B | DDI full_ood_656 | structured | 656 | 37.04 | 32.62 | 40.40 | 23.39 | – | – | – | – |
| Qwen3.5-9B | DDI V-VI | structured | 207 | 35.75 | 29.82 | 36.45 | 18.75 | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test | raw | 720 | 39.31 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test | structured | 720 | 0.83 | – | – | – | – | – | – | – |
| Qwen3.5-9B | Fitzpatrick17k ood_3k | raw | 3000 | 72.57 | 72.57 | 72.95 | 85.40 | – | – | – | – |
| Qwen3.5-9B | Fitzpatrick17k ood_3k | structured | 3000 | 57.10 | 57.10 | 58.16 | 28.80 | – | – | – | – |

Qwen3.5-9B DDI raw at 512 tokens · 16/656 unparsed, 0 at cap.

Qwen3.5-9B DDI structured at 512 tokens · 262/656 unparsed, 36 at cap, 618 format-valid.

Qwen3.5-9B MedThinkVQA raw at 512 tokens · 8/720 unparsed, 0 at cap.

Qwen3.5-9B MedThinkVQA structured at 512 tokens · 703/720 unparsed, 13 at cap, 707 format-valid.

Qwen3.5-9B Fitzpatrick17k raw at 512 tokens · 71/3000 unparsed, 2 at cap.

Qwen3.5-9B Fitzpatrick17k structured at 512 tokens · 496/3000 unparsed, 99 at cap, 2900 format-valid.

## 2026-12-15T10:52:15Z · Occlusion-VPMI-GRPO metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | SkinCon test_content_grouped | raw | 31008 | 91.75 | – | 31.50 | – | 92.10 | 57.60 | – | – |
| Qwen3.5-9B | SkinCon test_content_grouped | structured | 31008 | 91.00 | – | 26.52 | – | 91.54 | 54.50 | – | – |
| Qwen3.5-9B | IU-Xray test_explicit | raw | 607 | 98.35 | – | 64.02 | – | 99.10 | 90.20 | – | – |
| Qwen3.5-9B | IU-Xray test_explicit | structured | 607 | 98.35 | – | 63.66 | – | 99.28 | 90.00 | – | – |

Qwen3.5-9B SkinCon raw at 512 tokens · 0/31008 unparsed, 0 at cap.

Qwen3.5-9B SkinCon structured at 512 tokens · 463/31008 unparsed, 463 at cap, 30544 format-valid.

Qwen3.5-9B IU-Xray raw at 512 tokens · 0/607 unparsed, 0 at cap.

Qwen3.5-9B IU-Xray structured at 512 tokens · 0/607 unparsed, 0 at cap, 607 format-valid.

## 2026-12-15T11:04:24Z · Occlusion-VPMI-GRPO metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | VGMED localization_IoU50 | raw | 12574 | 7.09 | – | – | – | – | – | 26.67 | 13.90 |
| Qwen3.5-9B | VGMED localization_IoU50 | structured | 12574 | 0.00 | – | – | – | – | – | 0.00 | 0.00 |
| Qwen3.5-9B | VGMED localization_IoU50_coords_sensitivity | raw | 12574 | 6.26 | – | – | – | – | – | 26.31 | 13.63 |
| Qwen3.5-9B | VGMED localization_IoU50_coords_sensitivity | structured | 12574 | 4.64 | – | – | – | – | – | 22.25 | 11.17 |

Qwen3.5-9B VGMED raw at 512 tokens · 1946/12574 unparsed, 0 at cap.

Qwen3.5-9B VGMED structured at 512 tokens · 12574/12574 unparsed, 222 at cap, 12351 format-valid.

Qwen3.5-9B VGMED raw at 512 tokens · 78/12574 unparsed, 0 at cap.

Qwen3.5-9B VGMED structured at 512 tokens · 2339/12574 unparsed, 213 at cap, 12361 format-valid.

### Output audit · Qwen3.5-9B · Occlusion-VPMI-GRPO

Recomputed 122,278 predictions from 56 shards and matched all 16 leaderboard rows including input identities, prediction digests, denominators and numerical values. Each table row below uses one structured output per question. Missing includes empty or ambiguous answer fields. Unrecognized means a unique nonempty value failed the original label or coordinate parser. The two columns sum to all unparsed outputs. The last column overlaps those totals.

| Task | Questions | Format valid | Missing | Unrecognized | Unparsed despite valid format |
|---|---:|---:|---:|---:|---:|
| DDI | 656 | 618 | 36 | 226 | 226 |
| MedThinkVQA | 720 | 707 | 13 | 690 | 690 |
| Fitzpatrick17k | 3,000 | 2,900 | 99 | 397 | 397 |
| SkinCon | 31,008 | 30,544 | 463 | 0 | 0 |
| IU-Xray | 607 | 607 | 0 | 0 | 0 |
| VGMED_Box | 12,574 | 12,351 | 222 | 12,352 | 12,351 |
| VGMED_Box_coords | 12,574 | 12,361 | 213 | 2,126 | 2,126 |

All unparsed responses count as errors. Voting diagnostics, when available, are reported by sample budget separately.

Across seven conditions, all 122,278 case and style pairs matched the same backbone’s zero-shot evaluation in prompt SHA-256 and actual input length. The input and label manifest hashes agree. The joint prompt digest is `6ec4a3cbf77a6441c16b44f1e6ab90e0c920a8b4bc2354afb4339cad4cf0b85d`.

## Occlusion-VPMI-GRPO compared with SFT-Only on Qwen3.5-9B

All score changes are in percentage points. Estimates are paired by input. The 95% percentile intervals use 10,000 resamples with seed 2027, with the same sampled units for both methods. The units are complete questions for MedThinkVQA, studies for IU-Xray, images for the dermatology classification datasets and 644 content groups for SkinCon. The estimates cover the empirical evaluation sets and exclude training randomness. Multiple comparisons are unadjusted. Unparsed outputs count as errors.

### Structured prompt

| Model | Dataset | Metric | Units | SFT-Only | Occlusion-VPMI-GRPO | Change [95% interval] |
|---|---|---|---:|---:|---:|---:|
| Qwen3.5-9B | DDI | BAcc | 656 | 15.33 | 32.62 | +17.29 [+13.37, +21.39] |
| Qwen3.5-9B | DDI | Mal. Sens. | 656 | 4.68 | 23.39 | +18.71 [+11.95, +25.68] |
| Qwen3.5-9B | DDI-V-VI | BAcc | 207 | 16.21 | 29.82 | +13.60 [+6.06, +21.36] |
| Qwen3.5-9B | DDI-V-VI | Mal. Sens. | 207 | 10.42 | 18.75 | +8.33 [-4.35, +21.28] |
| Qwen3.5-9B | Fitzpatrick17k | Acc | 3000 | 37.93 | 57.10 | +19.17 [+17.47, +20.93] |
| Qwen3.5-9B | Fitzpatrick17k | BAcc | 3000 | 37.93 | 57.10 | +19.17 [+17.45, +20.90] |
| Qwen3.5-9B | MedThinkVQA | Acc | 720 | 0.00 | 0.83 | +0.83 [+0.28, +1.53] |
| Qwen3.5-9B | IU-Xray | Pos F1 | 338 | 87.23 | 90.00 | +2.77 [-2.13, +8.39] |
| Qwen3.5-9B | IU-Xray | Neg. Spec. | 338 | 99.64 | 99.28 | -0.36 [-0.90, +0.00] |
| Qwen3.5-9B | SkinCon all | Pos F1 | 644 | 64.41 | 54.50 | -9.91 [-10.93, -8.89] |
| Qwen3.5-9B | SkinCon all | Neg. Spec. | 644 | 94.98 | 91.54 | -3.45 [-3.69, -3.21] |
| Qwen3.5-9B | SkinCon seen | Pos F1 | 644 | 66.88 | 57.50 | -9.38 [-10.42, -8.33] |
| Qwen3.5-9B | SkinCon seen | Neg. Spec. | 644 | 94.33 | 90.79 | -3.54 [-3.81, -3.28] |
| Qwen3.5-9B | SkinCon unseen | Pos F1 | 644 | 36.54 | 27.97 | -8.56 [-12.27, -4.72] |
| Qwen3.5-9B | SkinCon unseen | Neg. Spec. | 644 | 97.34 | 94.24 | -3.10 [-3.57, -2.64] |

SkinCon counts below pair the same image and concept across both methods. Rows use the reference annotation. A and P stand for absent and present. X means an unparsed answer. Arrows go from the first method to the second.

| Subset | Truth | N | A → P | P → A | A → X | X → A | P → X | X → P | Unchanged |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| all | present | 2006 | 107 | 0 | 9 | 0 | 80 | 0 | 1810 |
| all | absent | 29002 | 724 | 5 | 281 | 0 | 93 | 0 | 27899 |
| seen | present | 1833 | 93 | 0 | 7 | 0 | 77 | 0 | 1656 |
| seen | absent | 22715 | 587 | 4 | 222 | 0 | 89 | 0 | 21813 |
| unseen | present | 173 | 14 | 0 | 2 | 0 | 3 | 0 | 154 |
| unseen | absent | 6287 | 137 | 1 | 59 | 0 | 4 | 0 | 6086 |

On 29,002 negative annotations, the change in correct exclusions is -719 from switches between labels and -281 from transitions involving an unparsed answer.

### Raw prompt

| Model | Dataset | Metric | Units | SFT-Only | Occlusion-VPMI-GRPO | Change [95% interval] |
|---|---|---|---:|---:|---:|---:|
| Qwen3.5-9B | DDI | BAcc | 656 | 54.05 | 57.38 | +3.33 [+1.15, +5.42] |
| Qwen3.5-9B | DDI | Mal. Sens. | 656 | 95.32 | 90.64 | -4.68 [-8.05, -1.76] |
| Qwen3.5-9B | DDI-V-VI | BAcc | 207 | 49.29 | 49.84 | +0.55 [-4.32, +4.90] |
| Qwen3.5-9B | DDI-V-VI | Mal. Sens. | 207 | 91.67 | 83.33 | -8.33 [-16.98, -1.89] |
| Qwen3.5-9B | Fitzpatrick17k | Acc | 3000 | 70.27 | 72.57 | +2.30 [+1.00, +3.57] |
| Qwen3.5-9B | Fitzpatrick17k | BAcc | 3000 | 70.27 | 72.57 | +2.30 [+1.06, +3.51] |
| Qwen3.5-9B | MedThinkVQA | Acc | 720 | 42.22 | 39.31 | -2.92 [-4.86, -0.97] |
| Qwen3.5-9B | IU-Xray | Pos F1 | 338 | 89.80 | 90.20 | +0.40 [-3.42, +4.70] |
| Qwen3.5-9B | IU-Xray | Neg. Spec. | 338 | 99.46 | 99.10 | -0.36 [-0.91, +0.00] |
| Qwen3.5-9B | SkinCon all | Pos F1 | 644 | 62.46 | 57.60 | -4.86 [-5.60, -4.14] |
| Qwen3.5-9B | SkinCon all | Neg. Spec. | 644 | 94.33 | 92.10 | -2.23 [-2.41, -2.04] |
| Qwen3.5-9B | SkinCon seen | Pos F1 | 644 | 65.11 | 60.80 | -4.31 [-5.07, -3.55] |
| Qwen3.5-9B | SkinCon seen | Neg. Spec. | 644 | 93.73 | 91.51 | -2.22 [-2.42, -2.02] |
| Qwen3.5-9B | SkinCon unseen | Pos F1 | 644 | 35.83 | 30.16 | -5.67 [-8.13, -3.14] |
| Qwen3.5-9B | SkinCon unseen | Neg. Spec. | 644 | 96.48 | 94.24 | -2.24 [-2.66, -1.83] |

SkinCon counts below pair the same image and concept across both methods. Rows use the reference annotation. A and P stand for absent and present. X means an unparsed answer. Arrows go from the first method to the second.

| Subset | Truth | N | A → P | P → A | A → X | X → A | P → X | X → P | Unchanged |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| all | present | 2006 | 83 | 3 | 0 | 0 | 0 | 0 | 1920 |
| all | absent | 29002 | 660 | 14 | 0 | 0 | 0 | 0 | 28328 |
| seen | present | 1833 | 74 | 3 | 0 | 0 | 0 | 0 | 1756 |
| seen | absent | 22715 | 515 | 10 | 0 | 0 | 0 | 0 | 22190 |
| unseen | present | 173 | 9 | 0 | 0 | 0 | 0 | 0 | 164 |
| unseen | absent | 6287 | 145 | 4 | 0 | 0 | 0 | 0 | 6138 |

On 29,002 negative annotations, the change in correct exclusions is -646 from switches between labels and +0 from transitions involving an unparsed answer.

### VGMED · Occlusion-VPMI-GRPO compared with SFT-Only · Qwen3.5-9B

All 12,574 localized questions enter the comparison. The paired bootstrap resamples 12,252 image paths and keeps repeated queries from the same image together. Changes are in percentage points with 95% percentile intervals from 10,000 draws, seed 2027. Malformed or missing boxes receive zero. The explicit coordinate condition is exploratory.

| Prompt | Endpoint | SFT-Only % | Occlusion-VPMI-GRPO % | Change [95% interval] |
|---|---|---:|---:|---:|
| raw original | Pointing | 25.99 | 26.67 | +0.68 [+0.11, +1.23] |
| raw original | Mean IoU | 13.24 | 13.90 | +0.66 [+0.48, +0.83] |
| raw original | Acc at IoU ≥ 0.5 | 6.64 | 7.09 | +0.45 [+0.10, +0.79] |
| structured original | Pointing | 0.00 | 0.00 | 0.00 [0.00, 0.00] |
| structured original | Mean IoU | 0.00 | 0.00 | 0.00 [0.00, 0.00] |
| structured original | Acc at IoU ≥ 0.5 | 0.00 | 0.00 | 0.00 [0.00, 0.00] |
| raw explicit | Pointing | 24.22 | 26.31 | +2.08 [+1.57, +2.60] |
| raw explicit | Mean IoU | 12.32 | 13.63 | +1.31 [+1.15, +1.47] |
| raw explicit | Acc at IoU ≥ 0.5 | 5.36 | 6.26 | +0.90 [+0.56, +1.23] |
| structured explicit | Pointing | 9.31 | 22.25 | +12.94 [+12.20, +13.68] |
| structured explicit | Mean IoU | 4.75 | 11.17 | +6.41 [+6.12, +6.70] |
| structured explicit | Acc at IoU ≥ 0.5 | 1.72 | 4.64 | +2.92 [+2.54, +3.31] |


## Occlusion-VPMI-GRPO compared with Outcome-GRPO on Qwen3.5-9B

All score changes are in percentage points. Estimates are paired by input. The 95% percentile intervals use 10,000 resamples with seed 2027, with the same sampled units for both methods. The units are complete questions for MedThinkVQA, studies for IU-Xray, images for the dermatology classification datasets and 644 content groups for SkinCon. The estimates cover the empirical evaluation sets and exclude training randomness. Multiple comparisons are unadjusted. Unparsed outputs count as errors.

### Structured prompt

| Model | Dataset | Metric | Units | Outcome-GRPO | Occlusion-VPMI-GRPO | Change [95% interval] |
|---|---|---|---:|---:|---:|---:|
| Qwen3.5-9B | DDI | BAcc | 656 | 18.85 | 32.62 | +13.77 [+9.82, +17.82] |
| Qwen3.5-9B | DDI | Mal. Sens. | 656 | 7.60 | 23.39 | +15.79 [+8.97, +22.86] |
| Qwen3.5-9B | DDI-V-VI | BAcc | 207 | 20.40 | 29.82 | +9.41 [+2.41, +16.30] |
| Qwen3.5-9B | DDI-V-VI | Mal. Sens. | 207 | 12.50 | 18.75 | +6.25 [-5.66, +18.42] |
| Qwen3.5-9B | Fitzpatrick17k | Acc | 3000 | 42.97 | 57.10 | +14.13 [+12.57, +15.67] |
| Qwen3.5-9B | Fitzpatrick17k | BAcc | 3000 | 42.97 | 57.10 | +14.13 [+12.59, +15.68] |
| Qwen3.5-9B | MedThinkVQA | Acc | 720 | 0.00 | 0.83 | +0.83 [+0.28, +1.53] |
| Qwen3.5-9B | IU-Xray | Pos F1 | 338 | 90.00 | 90.00 | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | IU-Xray | Neg. Spec. | 338 | 99.28 | 99.28 | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | SkinCon all | Pos F1 | 644 | 59.50 | 54.50 | -5.00 [-5.70, -4.31] |
| Qwen3.5-9B | SkinCon all | Neg. Spec. | 644 | 92.68 | 91.54 | -1.15 [-1.33, -0.98] |
| Qwen3.5-9B | SkinCon seen | Pos F1 | 644 | 62.28 | 57.50 | -4.79 [-5.51, -4.09] |
| Qwen3.5-9B | SkinCon seen | Neg. Spec. | 644 | 91.94 | 90.79 | -1.15 [-1.35, -0.97] |
| Qwen3.5-9B | SkinCon unseen | Pos F1 | 644 | 32.79 | 27.97 | -4.82 [-6.75, -3.09] |
| Qwen3.5-9B | SkinCon unseen | Neg. Spec. | 644 | 95.37 | 94.24 | -1.13 [-1.46, -0.81] |

SkinCon counts below pair the same image and concept across both methods. Rows use the reference annotation. A and P stand for absent and present. X means an unparsed answer. Arrows go from the first method to the second.

| Subset | Truth | N | A → P | P → A | A → X | X → A | P → X | X → P | Unchanged |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| all | present | 2006 | 14 | 6 | 4 | 0 | 85 | 0 | 1897 |
| all | absent | 29002 | 147 | 61 | 247 | 0 | 127 | 0 | 28420 |
| seen | present | 1833 | 13 | 5 | 3 | 0 | 81 | 0 | 1731 |
| seen | absent | 22715 | 111 | 48 | 199 | 0 | 112 | 0 | 22245 |
| unseen | present | 173 | 1 | 1 | 1 | 0 | 4 | 0 | 166 |
| unseen | absent | 6287 | 36 | 13 | 48 | 0 | 15 | 0 | 6175 |

On 29,002 negative annotations, the change in correct exclusions is -86 from switches between labels and -247 from transitions involving an unparsed answer.

### Raw prompt

| Model | Dataset | Metric | Units | Outcome-GRPO | Occlusion-VPMI-GRPO | Change [95% interval] |
|---|---|---|---:|---:|---:|---:|
| Qwen3.5-9B | DDI | BAcc | 656 | 59.07 | 57.38 | -1.68 [-2.91, -0.39] |
| Qwen3.5-9B | DDI | Mal. Sens. | 656 | 89.47 | 90.64 | +1.17 [+0.00, +3.05] |
| Qwen3.5-9B | DDI-V-VI | BAcc | 207 | 51.95 | 49.84 | -2.10 [-4.84, +1.01] |
| Qwen3.5-9B | DDI-V-VI | Mal. Sens. | 207 | 81.25 | 83.33 | +2.08 [+0.00, +7.02] |
| Qwen3.5-9B | Fitzpatrick17k | Acc | 3000 | 75.00 | 72.57 | -2.43 [-3.30, -1.57] |
| Qwen3.5-9B | Fitzpatrick17k | BAcc | 3000 | 75.00 | 72.57 | -2.43 [-3.28, -1.58] |
| Qwen3.5-9B | MedThinkVQA | Acc | 720 | 40.42 | 39.31 | -1.11 [-2.22, +0.00] |
| Qwen3.5-9B | IU-Xray | Pos F1 | 338 | 90.20 | 90.20 | +0.00 [-2.50, +2.59] |
| Qwen3.5-9B | IU-Xray | Neg. Spec. | 338 | 99.10 | 99.10 | +0.00 [-0.54, +0.53] |
| Qwen3.5-9B | SkinCon all | Pos F1 | 644 | 58.01 | 57.60 | -0.41 [-0.75, -0.06] |
| Qwen3.5-9B | SkinCon all | Neg. Spec. | 644 | 92.18 | 92.10 | -0.08 [-0.18, +0.02] |
| Qwen3.5-9B | SkinCon seen | Pos F1 | 644 | 61.18 | 60.80 | -0.39 [-0.74, -0.02] |
| Qwen3.5-9B | SkinCon seen | Neg. Spec. | 644 | 91.58 | 91.51 | -0.07 [-0.18, +0.04] |
| Qwen3.5-9B | SkinCon unseen | Pos F1 | 644 | 30.50 | 30.16 | -0.34 [-1.05, +0.35] |
| Qwen3.5-9B | SkinCon unseen | Neg. Spec. | 644 | 94.35 | 94.24 | -0.11 [-0.33, +0.11] |

SkinCon counts below pair the same image and concept across both methods. Rows use the reference annotation. A and P stand for absent and present. X means an unparsed answer. Arrows go from the first method to the second.

| Subset | Truth | N | A → P | P → A | A → X | X → A | P → X | X → P | Unchanged |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| all | present | 2006 | 6 | 14 | 0 | 0 | 0 | 0 | 1986 |
| all | absent | 29002 | 114 | 91 | 0 | 0 | 0 | 0 | 28797 |
| seen | present | 1833 | 6 | 14 | 0 | 0 | 0 | 0 | 1813 |
| seen | absent | 22715 | 83 | 67 | 0 | 0 | 0 | 0 | 22565 |
| unseen | present | 173 | 0 | 0 | 0 | 0 | 0 | 0 | 173 |
| unseen | absent | 6287 | 31 | 24 | 0 | 0 | 0 | 0 | 6232 |

On 29,002 negative annotations, the change in correct exclusions is -23 from switches between labels and +0 from transitions involving an unparsed answer.

### VGMED · Occlusion-VPMI-GRPO compared with Outcome-GRPO · Qwen3.5-9B

All 12,574 localized questions enter the comparison. The paired bootstrap resamples 12,252 image paths and keeps repeated queries from the same image together. Changes are in percentage points with 95% percentile intervals from 10,000 draws, seed 2027. Malformed or missing boxes receive zero. The explicit coordinate condition is exploratory.

| Prompt | Endpoint | Outcome-GRPO % | Occlusion-VPMI-GRPO % | Change [95% interval] |
|---|---|---:|---:|---:|
| raw original | Pointing | 26.39 | 26.67 | +0.28 [-0.20, +0.75] |
| raw original | Mean IoU | 13.54 | 13.90 | +0.36 [+0.20, +0.51] |
| raw original | Acc at IoU ≥ 0.5 | 6.82 | 7.09 | +0.27 [-0.04, +0.57] |
| structured original | Pointing | 0.00 | 0.00 | 0.00 [0.00, 0.00] |
| structured original | Mean IoU | 0.00 | 0.00 | 0.00 [0.00, 0.00] |
| structured original | Acc at IoU ≥ 0.5 | 0.00 | 0.00 | 0.00 [0.00, 0.00] |
| raw explicit | Pointing | 25.97 | 26.31 | +0.34 [-0.10, +0.79] |
| raw explicit | Mean IoU | 13.36 | 13.63 | +0.27 [+0.14, +0.40] |
| raw explicit | Acc at IoU ≥ 0.5 | 6.09 | 6.26 | +0.17 [-0.10, +0.43] |
| structured explicit | Pointing | 17.18 | 22.25 | +5.07 [+4.41, +5.74] |
| structured explicit | Mean IoU | 8.82 | 11.17 | +2.35 [+2.11, +2.59] |
| structured explicit | Acc at IoU ≥ 0.5 | 3.51 | 4.64 | +1.13 [+0.78, +1.47] |


### Paired structured answers · Occlusion-VPMI-GRPO versus Outcome-GRPO

This post hoc check uses the same set of questions for each arm. The subset with two readable answers depends on the model outputs. Changes on this subset use the same image-group bootstrap as the primary analysis. It cannot estimate how the models would respond with a different token budget.

| Evaluation | Arm | Invalid | Length stops | Invalid at limit | Invalid on positives | Invalid on negatives | Positive F1 upper bound % | Specificity upper bound % |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| full | Outcome-GRPO | 0 | 0 | 0 | 0 | 0 | 59.50 | 92.68 |
| full | Occlusion-VPMI-GRPO | 463 | 463 | 463 | 89 | 374 | 60.20 | 92.82 |
| restricted | Outcome-GRPO | 0 | 0 | 0 | 0 | 0 | 59.59 | 92.80 |
| restricted | Occlusion-VPMI-GRPO | 421 | 421 | 421 | 78 | 343 | 60.20 | 92.92 |

The two bounds credit all invalid answers as correct for that arm. The primary scores continue to count them as errors. Only the following differences are conditional on having two valid binary answers.

| Evaluation | Both parsed | Image groups | Positive F1 change [95% interval], pp | Specificity change [95% interval], pp |
|---|---:|---:|---:|---:|
| full | 30,545/31,008 | 644 | -0.71 [-1.06, -0.36] | -0.30 [-0.40, -0.21] |
| restricted | 28,475/28,896 | 600 | -0.72 [-1.09, -0.36] | -0.31 [-0.40, -0.21] |


### Fixed-response reward diagnostic · q9_occlusion_open_v1

The applied range was **body**. Re-evaluated 5,376 stored responses from 672 training prompts at 21 non-final checkpoints. The two calculations below share all original and gray reference likelihoods. They differ only in which sampled tokens are scored and receive a standardized advantage. The applied range reconciles with the recorded update means and counts for both signs. The body range produced a nonzero standardized advantage in 396/672 groups and the range including concept and status did so in 654/672.

| Range | Claimed sign | Spans | Mean log difference | Mean absolute difference | Absolute difference ≤ 0.00001 | Agree with label | Negative advantage among agreeing spans | Mean standardized advantage among agreeing spans |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| body | positive | 8,392 | 4.91583 | 4.98076 | 5,615 | 4,093 | 1,186/4,093 | 0.02611 |
| body | negative | 557 | 0.238661 | 0.279477 | 438 | 140 | 92/140 | -0.23317 |
| full | positive | 8,392 | 7.15069 | 7.25201 | 0 | 4,093 | 1,776/4,093 | 0.12219 |
| full | negative | 557 | 0.249061 | 0.473514 | 0 | 140 | 114/140 | -0.25541 |

There were 4,237 exact name matches to explicit observations in the training annotations and 0 parsed observations without a usable token range. Agreement uses only an explicitly recorded matching sign after exact case-folded name matching. Unknown concepts do not enter these agreement counts. The mechanism check covers the training queues saved for restart and does not measure generalization. The table uses the standardized step signal before adding the outcome term or applying its weight. The descriptive 0.00001 cutoff has no effect on training.

#### Concentration of the local signal

This secondary diagnostic followed a rise in the positive mean near update 1,200 of the body run. Within each row, select the largest 1% of absolute differences, rounding the count up and preserving input order for ties. The two shares use exactly the same observations. The first divides their total magnitude by that of all raw scores in the row. The second repeats this calculation after the per-prompt standardization across both signs. A dash denotes a zero denominator. Neither share measures the total gradient.

| Range | Sign | Median absolute | Maximum absolute | Above 0.1 | Selected | Raw share % | Standardized share % |
|---|---|---:|---:|---:|---:|---:|---:|
| body | positive | 2.38419e-07 | 99.0195 | 2,642/8,392 | 84 | 11.555 | 3.922 |
| body | negative | 5.96046e-07 | 23.85 | 32/557 | 6 | 47.013 | 2.856 |
| full | positive | 2.88776 | 100.304 | 8,208/8,392 | 84 | 8.314 | 2.064 |
| full | negative | 0.14946 | 23.9223 | 351/557 | 6 | 27.583 | 2.758 |

#### Changes in phrasing during training

Each row is a single saved batch of 32 prompts with eight answers each. A queue saved at step t supplies the next update. Template counts match the SFT phrasing for the generated concept and sign, ignoring case and outer whitespace after HTML unescaping. Annotation support counts exact name and sign matches. Some findings have no annotation. A change in phrasing or a higher difference in log probabilities does not establish a more accurate finding. Medians and threshold counts use the applied range.

| Update | Positive N | Template | Supported | Median absolute | Above 0.1 | Negative N | Template | Supported | Median absolute | Above 0.1 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 4 | 466 | 466 | 218 | 1.421e-14 | 0 | 37 | 37 | 9 | 3.576e-07 | 0 |
| 184 | 405 | 405 | 194 | 1.192e-07 | 0 | 14 | 14 | 0 | 1.073e-06 | 0 |
| 201 | 401 | 401 | 185 | 0 | 0 | 37 | 37 | 7 | 1.192e-07 | 0 |
| 395 | 451 | 451 | 185 | 1.192e-07 | 0 | 15 | 15 | 1 | 2.384e-07 | 0 |
| 401 | 379 | 379 | 175 | 1.192e-07 | 0 | 28 | 28 | 13 | 1.669e-06 | 0 |
| 599 | 422 | 422 | 196 | 1.192e-07 | 0 | 19 | 19 | 2 | 1.192e-07 | 0 |
| 601 | 403 | 403 | 179 | 1.192e-07 | 0 | 49 | 49 | 10 | 9.537e-07 | 0 |
| 800 | 409 | 409 | 214 | 1.192e-07 | 0 | 16 | 16 | 2 | 4.768e-07 | 0 |
| 801 | 373 | 373 | 178 | 1.192e-07 | 0 | 15 | 15 | 0 | 7.153e-07 | 0 |
| 999 | 417 | 417 | 211 | 1.192e-07 | 0 | 61 | 61 | 19 | 7.153e-07 | 0 |
| 1001 | 435 | 435 | 229 | 0 | 0 | 61 | 61 | 33 | 4.768e-07 | 0 |
| 1196 | 431 | 429 | 243 | 1.192e-07 | 2 | 23 | 23 | 8 | 3.576e-07 | 0 |
| 1201 | 434 | 430 | 247 | 1.192e-07 | 4 | 30 | 30 | 1 | 1.192e-07 | 0 |
| 1380 | 400 | 136 | 171 | 1.645 | 267 | 45 | 45 | 16 | 3.576e-07 | 0 |
| 1401 | 383 | 48 | 176 | 4.661 | 327 | 24 | 24 | 8 | 1.192e-07 | 0 |
| 1518 | 401 | 54 | 196 | 7.457 | 338 | 16 | 14 | 1 | 1.848e-06 | 2 |
| 1601 | 380 | 10 | 208 | 13.09 | 361 | 0 | 0 | 0 | – | 0 |
| 1704 | 361 | 10 | 155 | 13.76 | 340 | 0 | 0 | 0 | – | 0 |
| 1801 | 356 | 19 | 182 | 14.64 | 334 | 31 | 14 | 0 | 0.5407 | 17 |
| 1901 | 337 | 3 | 177 | 16.81 | 328 | 22 | 14 | 9 | 2.384e-06 | 8 |
| 1999 | 348 | 3 | 174 | 20.29 | 341 | 14 | 8 | 1 | 0.03686 | 5 |

**Interpretation.** Against matched outcome-only training, structured SkinCon positive F1 decreased 5.00 percentage points and negative specificity decreased 1.15 points. Proposition 1 requires an increase in positive F1. The observed comparison therefore does not demonstrate it. All 463 unreadable responses in the structured occlusion arm reached the 512-token cap. On negatives, 247 correct exclusions became unreadable. Among direct binary switches, 147 correct exclusions became positive calls and 61 false positives became correct exclusions. Across jointly parsed responses the deficits persisted with smaller magnitudes. Neither conditioning on two readable answers nor assigning every missing answer credit restores a measured prediction. The diagnostic holds the original primary endpoints fixed.

The 21 non-final checkpoint queues contained 5,376 sampled responses. Early body scores on templated observations often had nearly zero magnitude. At update 1,999 only 3 of 348 positive observations retained the template. The late change in wording, training KL, length stops and reward values is descriptive. The separate full-span comparison tests the definition of the reward without changing this run.

**Monitoring.** At about 10:38:38 UTC the ten-second utilization sampler and a score-waiting shell both exited with status 143. Both were restarted immediately. Adjacent ten-second samples were 14.66 seconds apart and the independent one-second record covers that interval. The inference guard and all eight evaluation processes continued. All outputs have been audited.

## 2026-12-15 11:34 UTC · BLOCKED · torchrun: error: ambiguous option: --run could match --run-path, --run_path

The optional paired scoring replay exited with status 2 before worker startup. This is torchrun argument abbreviation on the local PyTorch installation. The independent DermLIP and MedGemma jobs are unaffected. Use the unambiguous name --source-experiment, then repeat verification against the same saved responses.

```text
/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/cuda/__init__.py:65: FutureWarning: The pynvml package is deprecated. Please install nvidia-ml-py instead. If you did not install pynvml directly, please report this to the maintainers of the package that installed pynvml for you.
  import pynvml  # type: ignore[import]
usage: torchrun [-h] [--nnodes NNODES] [--nproc-per-node NPROC_PER_NODE] [--rdzv-backend RDZV_BACKEND]
                [--rdzv-endpoint RDZV_ENDPOINT] [--rdzv-id RDZV_ID] [--rdzv-conf RDZV_CONF] [--standalone]
                [--max-restarts MAX_RESTARTS] [--monitor-interval MONITOR_INTERVAL]
                [--start-method {spawn,fork,forkserver}] [--event-log-handler EVENT_LOG_HANDLER] [--role ROLE] [-m]
                [--no-python] [--run-path] [--log-dir LOG_DIR] [-r REDIRECTS] [-t TEE]
                [--local-ranks-filter LOCAL_RANKS_FILTER] [--duplicate-stdout-filters DUPLICATE_STDOUT_FILTERS]
                [--duplicate-stderr-filters DUPLICATE_STDERR_FILTERS] [--node-rank NODE_RANK]
                [--master-addr MASTER_ADDR] [--master-port MASTER_PORT] [--local-addr LOCAL_ADDR]
                [--logs-specs LOGS_SPECS] [--numa-binding {node,socket,exclusive,core-complex}]
                [--signals-to-handle SIGNALS_TO_HANDLE] [--virtual-local-rank]
                training_script ...
torchrun: error: ambiguous option: --run could match --run-path, --run_path
```

## 2026-12-15 11:35 UTC · IN_PROGRESS · eight replay workers connected after removing the ambiguous torchrun flag

Code revision 5e2edd2 uses --source-experiment. The replay relaunched under its 70-hour guard and all eight workers joined the process group. The MedGemma evaluation independently reconciled 125,030 predictions on 72 shards with 22 rows. DermLIP finished with status 0. MedGemma feature extraction is running alongside the replay.

## Verification of paired reference scoring for longer responses

The primary occlusion fit used a fixed one-third policy share for scoring the frozen reference. Its final 200 updates averaged over 16 seconds per update. Longer sampled responses increased the generation time and left policy workers waiting for their partners. Subsequent occlusion fits will use the [optional placement](https://github.com/yuhos16/CausalDDx/blob/5e2edd2/docs/BASELINE_EXECUTION.md) to shift whole microbatches of frozen reference scoring onto policy GPUs for responses of at least 320 tokens. Each pair retains the same model, generated answers, microbatch size, order and two image conditions. The alternative placement was tested on the original SFT model before enabling it. No observed speedup is claimed from this check.

Two 8-GPU replays used the non-final queues at steps 1,379, 1,400, 1,517, 1,600, 1,703, 1,800, 1,900 and 1,998. All 32 paired batches covered their 64 sampled answers exactly once. Of the 32 rank batches, 20 used two policy slots per six consecutive microbatches, two used four slots, and ten used five slots. The 256 prompts produced 2,048 saved answers with 162,263 tokens. All 324,526 original and blank token log probabilities matched the stored values exactly. Local aggregate and hashes are recorded in `STATE.json`. During training each newly used longer placement also requires exact agreement with an unpartitioned frozen pass for that pair. The application of the flag is tracked on the replacement runs. The original baseline uses the fixed allocation throughout.

## Validation replay checks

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

This is a fresh inference pass. Equality of aggregate results cannot establish equality of the individual answers. The first two GRPO runs retained aggregate validation metrics only. The individual choices from the new pass remain local. Subsequent GRPO jobs save the training-time decisions before reduction and can check those decisions directly against every logged metric. The original held-out endpoints already have their own saved, verified prediction files.

The frozen visual caches for all three models have been prepared while running independent jobs. Each contains 646 SkinCon and 12,574 VGMED inputs, verified against the original manifests and projector revisions. No probe or learned edit was evaluated on these inputs during caching. Both the full and training-filtered configurations passed 173 software tests.

The rolling 60-minute utilization averages dipped below 70% during the change from MedGemma to the additional backbone. This includes CPU-bound image processing, model loading, initialization and rank completion at different times. The longest uninterrupted period of readings below 70% is reported separately. The continuous and rolling statistics have different meanings.

## 2026-12-15 12:16 UTC · BLOCKED · ValueError: 'REPORTS/TASK-002_execution.md' is not in the subpath of '/225045038/CausalDDx-Ops'

The local report formatter used a repository-relative report path and an absolute root in pathlib. All three checkpoint and evaluation audits, including the rollout reconstruction, finished before this error. Resolve both paths from the repository and rebuild the archive. No model or score files have been modified.

```text
Traceback (most recent call last):
  File "<stdin>", line 33, in <module>
  File "/225045038/.causalddx-local/session/summarize_archives.py", line 51, in archive
    path=str(execution.relative_to(ops)), sha256=sha(execution)
             ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/pathlib.py", line 683, in relative_to
    raise ValueError(f"{str(self)!r} is not in the subpath of {str(other)!r}")
ValueError: 'REPORTS/TASK-002_execution.md' is not in the subpath of '/225045038/CausalDDx-Ops'
```

## 2026-12-15 12:16 UTC · IN_PROGRESS · resolved the local report path and preserved the uncommitted draft locally

The archive path now resolves under the absolute Ops root. Rechecking all final counts and regenerating the execution record from the committed report.
