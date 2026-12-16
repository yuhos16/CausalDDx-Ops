# TASK-001 · Bootstrap and zero-shot evaluation

**Derm7pt update · 2026-12-16T04:28:29Z** — The authorized release is now on the server. See the [source checks and overlap review](TASK-001_derm7pt.md). Previous portal errors are historical.

## Cross-split image review · 2026-12-15T08:19:29Z

**The unfiltered cohorts have evidence of image overlap.** The extended local feature search supersedes the first fixed-crop screen. There are 335 distinct pairs with geometric support, involving 274 training and 310 held-out paths. We also retained one unresolved grid candidate. Shared illustrations or templates may account for some matches. No patient identifier was recovered.

A locked sensitivity cohort keeps 654 of 656 DDI images, 2,754 of 3,000 Fitzpatrick17k images, 602 of 646 SkinCon images and 12,571 of 12,574 VGMED queries. It keeps all 720 MedThinkVQA and 607 IU-Xray questions. The exclusion list was frozen without reading affected prediction values. The same mask applies to every matching arm. Original scores remain in the leaderboard to document the full experiments. Use the [paired restricted-cohort analysis](TASK-002_overlap.md) alongside the original figures. Patient-level independence cannot be verified.

The locked 47,651-example training cohort is unchanged. Of 515 validation cases, 498 have no flagged image. For each arm the reported reference uses the final scheduled update, with no held-out checkpoint selection. Training trajectories on the original validation subset remain provisional. See the [integrity inventory](../INVENTORY/DATASETS.md) for coverage and limitations.

## Current scope · 2026-12-15T12:16:04Z

All three required generative backbones were evaluated on five accessible primary benchmarks. The same two prompts and 512-token budget produced 287,748 responses from 120 rank files. The full record, including longer limits, explicit coordinates, IU-Xray and the separate DermLIP classifier and HuatuoGPT-Vision, contains 532,032 predictions in 296 shards and 86 verified CSV rows. All weights and per-case artifacts remain on the server.

| Model | Prompt | DDI BAcc | DDI V–VI BAcc | Fitz Acc | SkinCon Pos F1 | SkinCon Macro-F1 | SkinCon Neg. Spec. | MedThink Acc | VGMED IoU ≥ .50 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | raw | 64.56 | 58.18 | 72.83 | 27.58 | 17.11 | 66.74 | 23.61 | 20.57 |
| Qwen3.5-9B | structured | 53.76 | 48.82 | 68.30 | 23.19 | 13.99 | 59.69 | 37.36 | 0.00 |
| Qwen3.5-4B | raw | 64.81 | 53.03 | 73.50 | 17.06 | 12.52 | 33.88 | 14.86 | 12.02 |
| Qwen3.5-4B | structured | 57.70 | 52.32 | 71.47 | 21.36 | 14.47 | 51.16 | 24.86 | 0.14 |
| MedGemma-4B | raw | 60.43 | 58.37 | 70.03 | 20.90 | 14.20 | 63.56 | 33.89 | 2.85 |
| MedGemma-4B | structured | 63.19 | 56.27 | 71.37 | 18.95 | 13.30 | 57.86 | 31.39 | 0.00 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | raw | 61.01 | 52.08 | 73.87 | 20.43 | 15.67 | 52.14 | 36.94 | 3.49 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | structured | 54.33 | 50.45 | 65.17 | 14.99 | 12.05 | 24.89 | 35.28 | 1.66 |
| DermLIP | cosine | 55.46 | 57.88 | 69.40 | 14.99 | 10.93 | 63.41 | – | – |

Entries are percentages. VGMED reports box-localization success at IoU ≥ 0.5 on 12,574 questions. DermLIP directly classifies paired descriptions. Missing cells are outside its evaluated scope. Derm7pt remains unavailable. The SkinCon split uses content groups because patient IDs are absent. See [datasets](../INVENTORY/DATASETS.md) and [checkpoint verification](../INVENTORY/SERVER_MODELS.md) for limitations and provenance.

## Chronological execution record

2026-12-14 06:01 UTC. Initial Ops base d895d4e. Workspace /225045038, Git 2.34.1, eight RTX 4090s reporting 49140 MiB each and 2 MiB in use. No Git HTTPS credential helper available. Code repo and docs/SERVER_RULES.md returned HTTP 404 anonymously. The initial IN_PROGRESS commit could not be published. Please confirm repository visibility and enable server read/write access to both repositories.

## Exact Git errors

```text
$ GIT_TERMINAL_PROMPT=0 git clone https://github.com/yuhos16/CausalDDx.git
Cloning into 'CausalDDx'...
fatal: could not read Username for 'https://github.com': terminal prompts disabled

$ ssh -T git@github.com
ssh: connect to host github.com port 22: Connection timed out

$ git clone ssh://git@ssh.github.com:443/yuhos16/CausalDDx.git
Cloning into 'CausalDDx'...
git@ssh.github.com: Permission denied (publickey).
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.

$ GIT_TERMINAL_PROMPT=0 git push origin main
fatal: could not read Username for 'https://github.com': terminal prompts disabled
```

Official discovery, core tests, model downloads and guarded evaluation await code access. No metrics or checkpoints yet. TASK-002 depends on TASK-001.

## Independent preflight, 2026-12-14 06:05 UTC

- PyTorch saw eight CUDA devices. NVIDIA driver 570.124.06. Candidate environment `/225045038/miniconda3/envs/verl` has Python 3.12.0, torch 2.10.0+cu128, transformers 5.5.0.dev0, vllm 0.17.1, flash-linear-attention 0.5.0, flash-attn 2.8.3, accelerate 1.13.0 and peft 0.18.1. DeepSpeed absent in this environment. CPU quota 12 cores. Shared memory 4 GiB.
- See [models](../INVENTORY/SERVER_MODELS.md) and [datasets](../INVENTORY/DATASETS.md) for checksum results, actual counts and holdout risks. The 9B Base and MedGemma 1.5 variants were excluded. Do not treat the existing Fitzpatrick test partition as OOD 3K.
- No project tests or inference launched. Official scripts, project split definitions and checkpoint guard are unavailable until code access is restored. No leaderboard changes. Initial GPFS free space reported by df was 467 TiB, user quota unknown.
- Derm7pt requires a password request through the dataset site. The following partial blockers affect restricted model downloads only. Proceed with available Qwen models once bootstrap is possible.

```text
GET https://huggingface.co/google/medgemma-4b-it/resolve/main/config.json
HTTP 401
x-error-code: GatedRepo
x-error-message: Access to model google/medgemma-4b-it is restricted. You must have access to it and be authenticated to access it. Please log in.

GET https://huggingface.co/redlessone/DermLIP_PanDerm-base-w-PubMed-256/resolve/main/open_clip_config.json
HTTP 401
x-error-code: GatedRepo
x-error-message: Access to model redlessone/DermLIP_PanDerm-base-w-PubMed-256 is restricted. You must have access to it and be authenticated to access it. Please log in.
```

## 06:14 UTC · Public data staging

Public files and links are now under `/225045038/CausalDDx/data`. Only the data directory exists under that project path. A fresh clone must preserve it. No shared weights or source datasets were altered.

- MedThinkVQA test passed archive hash and image decoding checks. The local eight-way case allocation covers all 720 cases once with 730–732 images per shard.
- IU-Xray archive paths had a different prefix from the JSONL files. Relative manifests now resolve all 5,910 image paths. One training case has duplicate views. Keep this in view when constructing the training corpus.
- VGMED attributes and localization have question and organ label fields, but no explicit yes/no answer field. Verify the accuracy protocol in the code repository before scoring.
- Derm7pt archive request failed with `HTTP/1.1 401 Unauthorized` at https://derm.cs.sfu.ca/restricted/release_v0.zip.
- The initial MedThinkVQA download returned `curl: (28) Operation timed out after 90001 milliseconds with 20475556 out of 607574657 bytes received`. Resumable range requests recovered the full file and verified SHA-256.

## 06:29 UTC · Verification and handoff

- VGMED archive SHA-256 matched the dataset revision. Verified 25,619 referenced image and mask files, with no missing paths or shape conflicts. Attribute and localization files each contain 13,962 aligned records, including 1,388 without bounding boxes or masks. VGMED row allocations keep byte-identical images together.
- MedThinkVQA quality checks initially failed exact free-text equality and unique choice matching. For 47 cases the free-text answer differs from the selected option text. In eight cases two options repeat the keyed choice text. All 720 official letter keys are valid. No replacement labels or exclusions were applied. Local index files preserve both findings for review.
- DDI preflight uses only image references for input. Target values come from the original archive metadata. Each worker receives 82 rows. MedThinkVQA inputs exclude reference findings, captions, answer and discussion.
- GitHub HTTPS and SSH were retried. Same errors as above, including for the dedicated server key. Remote Ops was still at d895d4e, TASK-001 PENDING, at last fetch. This report records local progress during the access failure.
- Next steps after access is restored: reconcile remote state, read SERVER_RULES.md, publish the task claim, run official discovery and core tests, then prepare missing exact backbones, resolve split definitions and run guarded evaluation. No metrics, GPU runs, checkpoints or TASK-002 work are claimed.

## 06:32 UTC · Parallel data read verification

Eight CPU workers independently decoded all 5,845 MedThinkVQA images and 656 DDI images. All 720 MedThinkVQA and 656 DDI sample IDs matched their target manifests exactly once. The input-only Parquet shards contain sample ID, row number, clinical history, choices and ordered images. Their image bytes match the pinned source. An initial Arrow schema equality assertion detected the list child name change from item to element on Parquet round-trip. Setting the child name explicitly fixed it and the strict equality check passed. No model or GPU inference ran. GitHub read access to code and write access to Ops remain blocked.

## 2026-12-14T20:55:58Z · Resumed

Authenticated code checkout succeeded. Retained the verified data directory, read both repos’ operating rules, and resumed TASK-001. The Git authentication blocker above is historical.

## 20:57 UTC · Hardware and access audit

The supplied discovery script ran twice. With HOME=/root the default scan omitted shared models. Re-running with --extra_roots /225045038/models /225045038/PanDerm /225045038/SkinGPT-R1-hf selected /225045038/models. Qwen3.5-9B-Base was a substring match only. The exact Qwen3.5-9B download is in progress. Core modules including the torch backward test passed (3 passed, 1 pynvml deprecation warning). The cgroup CPU quota in this session is 12000000/100000 = 120 CPUs. GPU, torch, transformers, vLLM, FLA and PEFT match preflight. Discovery also found datasets 4.8.3. DeepSpeed, TRL and Swift are absent from this environment. The discovery process exited 0 with the following nonfatal shutdown diagnostic.
```text
Exception ignored in: <function ResourceTracker.__del__ at 0x7f1841a90540>
Traceback (most recent call last):
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/multiprocess/resource_tracker.py", line 80, in __del__
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/multiprocess/resource_tracker.py", line 89, in _stop
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/multiprocess/resource_tracker.py", line 102, in _stop_locked
AttributeError: '_thread.RLock' object has no attribute '_recursion_count'
```

Restricted resources were rechecked. No HF authentication is configured. Requesting authorized access to both model IDs and the official Derm7pt release. These are partial blockers. The available Qwen benchmarks proceed as specified in TASK-001. MIMIC-CXR deferred.
```text
google
HTTP/2 401
x-error-code: GatedRepo
x-error-message: Access to model google/medgemma-4b-it is restricted. You must have access to it and be authenticated to access it. Please log in.
redlessone
HTTP/2 401
x-error-code: GatedRepo
x-error-message: Access to model redlessone/DermLIP_PanDerm-base-w-PubMed-256 is restricted. You must have access to it and be authenticated to access it. Please log in.
derm7pt
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Basic realm="7-Point Criteria Skin Database Login"
```

## 21:00 UTC · Models

Qwen3.5-9B download and verification finished. Four shard checksums and tensor index match. The first guarded eight-way Qwen3.5-4B run is initializing (DDI and MedThinkVQA).

## 21:05 UTC · First eight-way inference checkpoint

- All eight Qwen3.5-4B ranks exited successfully. 656 DDI + 720 MedThinkVQA inputs were each processed twice (raw and structured) for 2,752 predictions. All eight GPUs sampled at 100% compute, 44,728–44,896 MiB in the 21:04:52 UTC snapshot. The CSV series including cold start is retained locally at /225045038/CausalDDx/logs/gpus-20261214.csv. Do not extrapolate one snapshot to the whole session.
- Qwen3.5-9B initialization started. Both models use greedy decoding, no thinking, 512 tokens per answer, all views. High MedThinkVQA truncation prompted a separate 2,048-token sensitivity run. No test responses were used to change the primary prompt. No synthetic workload counted as research.
- Isolated DeepSpeed 0.20.3 install and import succeeded in /225045038/.causalddx-local/session/deps without replacing the shared environment. The default OpenCV install lacked libGL. The content audit uses Pillow and SciPy. Headless OpenCV was also verified in that isolated directory.
- VGMED concurrent ZIP extraction raised a decompression error. A fresh archive SHA-256 check matched fd15be978f2b7102db881613a1c492252ea994e17bfd8b30b7d7668b2f9f5d58. Sequential extraction verified all 12,832 distinct image hashes. The initial cross-source near-duplicate assertion caught two SkinCon candidates touching DDI. They now stay in test only. All disjointness assertions on train/val vs test passed. Patient-level independence remains unverified. Please supply a patient grouping map if available.
- See [dataset inventory](../INVENTORY/DATASETS.md) for the fixed protocol. [VGMED authors](https://github.com/Guimeng-Leo-Liu/Medical-MLLMs-Fail) provide grounding supervision. A binary answer key is absent from the release. Requesting controller confirmation of the proposed localization accuracy definition or a validated answer key.

### Recovered errors

```text
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/image_audit.py", line 11, in <module>
    import cv2
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/cv2/__init__.py", line 181, in <module>
    bootstrap()
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/cv2/__init__.py", line 153, in bootstrap
    native_module = importlib.import_module("cv2")
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/importlib/__init__.py", line 90, in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
ImportError: libGL.so.1: cannot open shared object file: No such file or directory
```

```text
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/prepare_vgmed.py", line 47, in <module>
    main()
  File "/225045038/CausalDDx/scripts/prepare_vgmed.py", line 32, in main
    for i, _ in enumerate(ex.map(extract, ordered), 1):
  File "/225045038/miniconda3/envs/verl/lib/python3.12/concurrent/futures/_base.py", line 619, in result_iterator
    yield _result_or_cancel(fs.pop())
          ^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/concurrent/futures/_base.py", line 317, in _result_or_cancel
    return fut.result(timeout)
           ^^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/concurrent/futures/_base.py", line 449, in result
    return self.__get_result()
           ^^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/concurrent/futures/_base.py", line 401, in __get_result
    raise self._exception
  File "/225045038/miniconda3/envs/verl/lib/python3.12/concurrent/futures/thread.py", line 58, in run
    result = self.fn(*self.args, **self.kwargs)
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/prepare_vgmed.py", line 25, in extract
    raw = path.read_bytes() if path.exists() else z.read(images[key])
                                                  ^^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/zipfile/__init__.py", line 1550, in read
    return fp.read()
           ^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/zipfile/__init__.py", line 964, in read
    buf += self._read1(self.MAX_N)
           ^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/zipfile/__init__.py", line 1054, in _read1
    data = self._decompressor.decompress(data, n)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
zlib.error: Error -3 while decompressing data: invalid code lengths set
```

```text
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/prepare_dermatology.py", line 194, in <module>
    main()
  File "/225045038/CausalDDx/scripts/prepare_dermatology.py", line 150, in main
    assert not any(group[r["ImageID"]] in ddi for r in skin)
AssertionError
```

## 2026-12-14T21:08:45Z · Zero-shot metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-4B | DDI full_ood_656 | raw | 656 | 67.84 | 64.81 | 62.62 | 58.48 | – | – | – | – |
| Qwen3.5-4B | DDI V-VI | raw | 207 | 61.35 | 53.03 | 52.09 | 37.50 | – | – | – | – |
| Qwen3.5-4B | DDI full_ood_656 | structured | 656 | 52.29 | 57.70 | 50.98 | 69.01 | – | – | – | – |
| Qwen3.5-4B | DDI V-VI | structured | 207 | 46.86 | 52.32 | 45.11 | 62.50 | – | – | – | – |
| Qwen3.5-4B | MedThinkVQA test | raw | 720 | 14.86 | – | – | – | – | – | – | – |
| Qwen3.5-4B | MedThinkVQA test | structured | 720 | 24.86 | – | – | – | – | – | – | – |

Qwen3.5-4B DDI raw at 512 tokens · 0/656 unparsed, 0 at cap.

Qwen3.5-4B DDI structured at 512 tokens · 0/656 unparsed, 0 at cap, 656 format-valid.

Qwen3.5-4B MedThinkVQA raw at 512 tokens · 441/720 unparsed, 638 at cap.

Qwen3.5-4B MedThinkVQA structured at 512 tokens · 273/720 unparsed, 273 at cap, 370 format-valid.

All 22 tests passed, including backward and parser regression tests. Scoring uses complete ID joins against the held-out answer file. The raw parser prioritizes explicit verdicts or a final stand-alone choice letter. Structured scoring requires exactly one closed answer element. Format validity is audited separately. Unparsed outputs count as errors on the full denominator. The primary MedThinkVQA figures are strongly affected by truncation. A separate increased decode budget is queued for both models.

## 2026-12-14T21:10:50Z · Zero-shot metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | DDI full_ood_656 | raw | 656 | 75.30 | 64.56 | 65.48 | 42.11 | – | – | – | – |
| Qwen3.5-9B | DDI V-VI | raw | 207 | 71.50 | 58.18 | 58.45 | 33.33 | – | – | – | – |
| Qwen3.5-9B | DDI full_ood_656 | structured | 656 | 54.57 | 53.76 | 55.73 | 52.05 | – | – | – | – |
| Qwen3.5-9B | DDI V-VI | structured | 207 | 52.66 | 48.82 | 52.13 | 41.67 | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test | raw | 720 | 23.61 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test | structured | 720 | 37.36 | – | – | – | – | – | – | – |

Qwen3.5-9B DDI raw at 512 tokens · 0/656 unparsed, 0 at cap.

Qwen3.5-9B DDI structured at 512 tokens · 106/656 unparsed, 106 at cap, 476 format-valid.

Qwen3.5-9B MedThinkVQA raw at 512 tokens · 319/720 unparsed, 681 at cap.

Qwen3.5-9B MedThinkVQA structured at 512 tokens · 66/720 unparsed, 66 at cap, 563 format-valid.

All DDI and MedThinkVQA IDs were scored once per condition. The 9B structured DDI result includes 106 unclosed outputs at the token cap. No numerical advantage is assumed for the structured prompt. In 12 consecutive 10-second telemetry samples starting 21:08:42 UTC, per-GPU compute utilization averaged 99.7–100%. Model loading and compilation intervals are excluded from this two-minute summary and included in the local log. Next in the same running job are Fitzpatrick17k OOD, SkinCon, VGMED localization, then the longer MedThinkVQA sensitivity run.

## 2026-12-14T21:13:06Z · Zero-shot metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | Fitzpatrick17k ood_3k | raw | 3000 | 72.83 | 72.83 | 72.02 | 55.73 | – | – | – | – |
| Qwen3.5-9B | Fitzpatrick17k ood_3k | structured | 3000 | 68.30 | 68.30 | 70.40 | 54.87 | – | – | – | – |

Qwen3.5-9B Fitzpatrick17k raw at 512 tokens · 0/3000 unparsed, 4 at cap.

Qwen3.5-9B Fitzpatrick17k structured at 512 tokens · 233/3000 unparsed, 233 at cap, 2396 format-valid.

The 45K Derm1M cohort is fixed. See INVENTORY/DATASETS.md for the checksums, selection and limitations. Unlike the planning estimate of 130 concepts, this release contains 134 raw terms including noisy annotations. The filtered training set retains 115 finding names after unseen-concept exclusions. The exact ontology and patient group restrictions require independent confirmation. The 9B job is evaluating all 646 × 48 SkinCon pairs under both prompts.

## 21:16 UTC · Reproducibility and auxiliary data

All 35 unit tests passed. Rebuilding the eight MedThinkVQA shards matched all input image bytes in order and all 720 row IDs. A provisional restricted-to-available-data training corpus is ready for the dependent task. Its limitations and exact manifest hashes are in INVENTORY/DATASETS.md. No SFT results yet. For SkinCon, some generated observation bodies literally repeat the word "evidence" from the prompt. Format compliance is not a measure of visual faithfulness. The primary prompts remain fixed.

## 2026-12-14T21:24:10Z · Zero-shot metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | SkinCon test_content_grouped | raw | 31008 | 68.43 | – | 17.11 | – | 66.74 | 27.58 | – | – |
| Qwen3.5-9B | SkinCon test_content_grouped | structured | 31008 | 61.62 | – | 13.99 | – | 59.69 | 23.19 | – | – |

Qwen3.5-9B SkinCon raw at 512 tokens · 0/31008 unparsed, 0 at cap.

Qwen3.5-9B SkinCon structured at 512 tokens · 2302/31008 unparsed, 2302 at cap, 26418 format-valid.

SkinCon uses the content-grouped evaluation split pending patient identifiers. The unit of analysis is a (study, finding) pair. Macro-F1 averages the 48 per-finding positive F1 scores. Negative specificity and positive F1 use pooled decisions. Missing decisions count as errors for their target polarity. All 62,016 expected predictions joined exactly once. VGMED localization is running. The training preprocessor also reproduced native Qwen3.5 input IDs, grid shapes and M-RoPE positions on 40 single-view and multi-view checks. The 9B frozen projector was loaded independently and produced a finite BF16 CPU result at the expected 64 × 4096 shape. These are readiness checks only.

## 2026-12-14T21:31:06Z · Zero-shot metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | VGMED localization_IoU50 | raw | 12574 | 20.57 | – | – | – | – | – | 39.40 | 22.72 |
| Qwen3.5-9B | VGMED localization_IoU50 | structured | 12574 | 0.00 | – | – | – | – | – | 0.01 | 0.00 |

Qwen3.5-9B VGMED raw at 512 tokens · 1845/12574 unparsed, 254 at cap.

Qwen3.5-9B VGMED structured at 512 tokens · 12573/12574 unparsed, 39 at cap, 11625 format-valid.

The 9B original structured VGMED condition yielded a parseable coordinate answer in only 1 of 12,574 predictions despite 11,625 valid traces. Its localization score is dominated by format failure. The original prompt and full denominator remain unchanged. A separate exploratory coordinate-specific sensitivity check will explicitly request a numeric array in the answer. This was designed after inspecting outputs. It does not replace the primary comparison. The published VGMED files lack binary answer keys. The Acc column for this task is best-box IoU ≥ 0.50, with missing and invalid predictions treated as zero.

Code revision 901bae5 adds the frozen-vision feature and LoRA training pipeline, including a tested timeout path that returns exit 75 instead of launching the next job on an incomplete checkpoint. 43 tests passed. Native Qwen input IDs, image grids and M-RoPE indices matched on 40 corpus examples. The 9B training manifest has 16,186,514 tokens including 8,082,824 visual tokens. This is preflight only. No SFT or RL result is claimed yet.

## 2026-12-14T21:33:52Z · Zero-shot metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | MedThinkVQA test_2048 | raw | 720 | 41.25 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test_2048 | structured | 720 | 40.42 | – | – | – | – | – | – | – |

Qwen3.5-9B MedThinkVQA raw at 2048 tokens · 3/720 unparsed, 12 at cap.

Qwen3.5-9B MedThinkVQA structured at 2048 tokens · 21/720 unparsed, 21 at cap, 601 format-valid.

The 2,048-token sensitivity check uses the same 720 cases, all original image views, order and prompts as the 512-token condition. It was run because many unconstrained answers hit the generation cap. Do not select the better condition per case.

## 2026-12-14T21:37:53Z · Zero-shot metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-4B | Fitzpatrick17k ood_3k | raw | 3000 | 73.50 | 73.50 | 73.29 | 64.40 | – | – | – | – |
| Qwen3.5-4B | Fitzpatrick17k ood_3k | structured | 3000 | 71.47 | 71.47 | 71.36 | 62.87 | – | – | – | – |

Qwen3.5-4B Fitzpatrick17k raw at 512 tokens · 1/3000 unparsed, 1 at cap.

Qwen3.5-4B Fitzpatrick17k structured at 512 tokens · 9/3000 unparsed, 9 at cap, 2991 format-valid.

The 4B eager read reduced model loading on rank 2 from 44.70 to 14.59 seconds. Both Qwen sizes use dense paths. The optional GPT-OSS MoE extension logged the following non-fatal diagnostic on engine initialization. The eight workers continued with the selected dense attention backend.


```text
ERROR 12-14 21:34:27 [gpt_oss_triton_kernels_moe.py:61] Failed to import Triton kernels. Please make sure your triton version is compatible. Error: module 'triton.language' has no attribute 'constexpr_function'
```

## 2026-12-14T21:47:50Z · Zero-shot metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-4B | SkinCon test_content_grouped | raw | 31008 | 38.05 | – | 12.52 | – | 33.88 | 17.06 | – | – |
| Qwen3.5-4B | SkinCon test_content_grouped | structured | 31008 | 54.09 | – | 14.47 | – | 51.16 | 21.36 | – | – |

Qwen3.5-4B SkinCon raw at 512 tokens · 23/31008 unparsed, 4 at cap.

Qwen3.5-4B SkinCon structured at 512 tokens · 10/31008 unparsed, 10 at cap, 30964 format-valid.

The [VGMED paper](https://arxiv.org/pdf/2603.14323) in §2 describes 13,962 image–region pairs and measures attention alignment. The pinned public release has only 12,574 nonempty boxes in the localization file. No negatives have been inferred from the difference. Box-center pointing is an output-based diagnostic separate from the planned attention-map measurements.

The official [Derm7pt data portal](https://derm.cs.sfu.ca/Download.html) still requires a password request. The [authors' processing code](https://github.com/jeremykawahara/derm7pt) establishes official train, valid and test row indices. Code 5862fa8 includes a conditional importer, paired-image prompts and distinct five-way diagnosis and seven-criterion evaluations. The mappings and disjoint-split checks have fixture tests only. MedGemma and DermLIP remain gated. There is no new HF credential. No restricted benchmark or model results are imputed.

The expanded suite has 56 passing tests. A separate CPU interoperability check loaded all 128 target module pairs from the exact PEFT 9B architecture through the vLLM weight mapper. On all 47,651 provisional training examples the tokenizer aligned 89,135 of 89,135 labeled observation spans to target-token boundaries. This tests the reference corpus only. Alignment on model-generated text will be recorded during GRPO.

## Paired SkinCon prompt differences

The comparison is structured minus raw, in percentage points. Intervals are percentile estimates from 10,000 paired bootstrap replicates with seed 2027. Resampling all 48 questions together within each of the 644 content groups avoids counting the 31,008 prompts as independent patients. Intervals do not reflect training seed or subject-level uncertainty.

| Qwen3.5 | Concepts | Queries | Positive F1 change [95% interval] | Negative specificity change [95% interval] |
|---|---|---:|---:|---:|
| 4B | all | 31008 | +4.31 [+4.07, +4.56] | +17.28 [+16.63, +17.95] |
| 4B | seen | 24548 | +4.44 [+4.19, +4.70] | +17.64 [+16.95, +18.35] |
| 4B | unseen | 6460 | +2.90 [+2.36, +3.44] | +16.00 [+14.90, +17.13] |
| 9B | all | 31008 | -4.39 [-4.87, -3.92] | -7.04 [-7.71, -6.37] |
| 9B | seen | 24548 | -4.33 [-4.84, -3.83] | -6.64 [-7.34, -5.91] |
| 9B | unseen | 6460 | -3.42 [-4.22, -2.62] | -8.51 [-9.54, -7.48] |

These paired effects go in opposite directions across model sizes. Both prompts remain in the comparison. See the [cohort inventory](../INVENTORY/DATASETS.md) for checks on duplicate content and held-out terms.

## 2026-12-14T21:52:24Z · Zero-shot metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-4B | VGMED localization_IoU50 | raw | 12574 | 12.02 | – | – | – | – | – | 31.79 | 17.45 |
| Qwen3.5-4B | VGMED localization_IoU50 | structured | 12574 | 0.14 | – | – | – | – | – | 0.35 | 0.18 |

Qwen3.5-4B VGMED raw at 512 tokens · 1650/12574 unparsed, 17 at cap.

Qwen3.5-4B VGMED structured at 512 tokens · 12453/12574 unparsed, 48 at cap, 11865 format-valid.

## 2026-12-14T21:54:54Z · Zero-shot metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-4B | MedThinkVQA test_2048 | raw | 720 | 39.31 | – | – | – | – | – | – | – |
| Qwen3.5-4B | MedThinkVQA test_2048 | structured | 720 | 40.69 | – | – | – | – | – | – | – |
| Qwen3.5-4B | DDI full_ood_656_2048 | raw | 656 | 67.68 | 65.08 | 62.69 | 59.65 | – | – | – | – |
| Qwen3.5-4B | DDI V-VI_2048 | raw | 207 | 60.87 | 51.99 | 51.24 | 35.42 | – | – | – | – |
| Qwen3.5-4B | DDI full_ood_656_2048 | structured | 656 | 52.13 | 57.97 | 50.95 | 70.18 | – | – | – | – |
| Qwen3.5-4B | DDI V-VI_2048 | structured | 207 | 44.44 | 51.47 | 43.25 | 64.58 | – | – | – | – |
| Qwen3.5-4B | IU-Xray test_explicit | raw | 607 | 93.08 | – | 51.88 | – | 94.78 | 64.41 | – | – |
| Qwen3.5-4B | IU-Xray test_explicit | structured | 607 | 93.41 | – | 53.44 | – | 94.78 | 66.67 | – | – |

Qwen3.5-4B MedThinkVQA raw at 2048 tokens · 4/720 unparsed, 13 at cap.

Qwen3.5-4B MedThinkVQA structured at 2048 tokens · 3/720 unparsed, 3 at cap, 632 format-valid.

Qwen3.5-4B DDI raw at 2048 tokens · 0/656 unparsed, 0 at cap.

Qwen3.5-4B DDI structured at 2048 tokens · 0/656 unparsed, 0 at cap, 656 format-valid.

Qwen3.5-4B IU-Xray raw at 512 tokens · 0/607 unparsed, 0 at cap.

Qwen3.5-4B IU-Xray structured at 512 tokens · 0/607 unparsed, 0 at cap, 503 format-valid.

IU-Xray numbers are auxiliary results over 607 explicitly labeled findings from 338 held-out studies. Longer DDI and MedThinkVQA prompts retain identical inputs and grouping with a 2,048-token cap. The primary comparisons remain at 512 tokens.

## 2026-12-14T21:58:43Z · Zero-shot metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-4B | VGMED localization_IoU50_coords_sensitivity | raw | 12574 | 12.08 | – | – | – | – | – | 34.25 | 18.39 |
| Qwen3.5-4B | VGMED localization_IoU50_coords_sensitivity | structured | 12574 | 8.37 | – | – | – | – | – | 29.78 | 14.76 |

Qwen3.5-4B VGMED raw at 512 tokens · 2/12574 unparsed, 0 at cap.

Qwen3.5-4B VGMED structured at 512 tokens · 199/12574 unparsed, 20 at cap, 8721 format-valid.

The exploratory prompt explicitly requested one numeric coordinate array in each style. The original 512-token conditions remain the primary results. Both prompts and both denominator counts are unchanged in the primary table.

## 2026-12-14T22:01:24Z · Zero-shot metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | IU-Xray test_explicit | raw | 607 | 95.88 | – | 56.90 | – | 97.66 | 75.73 | – | – |
| Qwen3.5-9B | IU-Xray test_explicit | structured | 607 | 95.72 | – | 50.68 | – | 98.20 | 72.92 | – | – |

Qwen3.5-9B IU-Xray raw at 512 tokens · 2/607 unparsed, 0 at cap.

Qwen3.5-9B IU-Xray structured at 512 tokens · 0/607 unparsed, 0 at cap, 607 format-valid.

## 2026-12-14T22:02:20Z · Zero-shot metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | DDI full_ood_656_2048 | raw | 656 | 75.76 | 65.25 | 66.19 | 43.27 | – | – | – | – |
| Qwen3.5-9B | DDI V-VI_2048 | raw | 207 | 72.95 | 59.85 | 60.25 | 35.42 | – | – | – | – |
| Qwen3.5-9B | DDI full_ood_656_2048 | structured | 656 | 57.32 | 56.94 | 57.77 | 56.14 | – | – | – | – |
| Qwen3.5-9B | DDI V-VI_2048 | structured | 207 | 55.56 | 51.43 | 53.75 | 43.75 | – | – | – | – |

Qwen3.5-9B DDI raw at 2048 tokens · 0/656 unparsed, 0 at cap.

Qwen3.5-9B DDI structured at 2048 tokens · 85/656 unparsed, 85 at cap, 487 format-valid.

At the same temperature, model, inputs and template, changes in maximum length can alter batching. Different engine batch shapes can change the greedy result even if a case never hits the cap. These comparisons are descriptive.

## 2026-12-14T22:08:17Z · Zero-shot metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | VGMED localization_IoU50_coords_sensitivity | raw | 12574 | 23.22 | – | – | – | – | – | 45.78 | 25.93 |
| Qwen3.5-9B | VGMED localization_IoU50_coords_sensitivity | structured | 12574 | 18.21 | – | – | – | – | – | 40.42 | 21.85 |

Qwen3.5-9B VGMED raw at 512 tokens · 16/12574 unparsed, 4 at cap.

Qwen3.5-9B VGMED structured at 512 tokens · 491/12574 unparsed, 1 at cap, 8682 format-valid.

The explicit coordinate answer template is an exploratory output-format sensitivity comparison for the two Qwen models. It uses identical images, descriptions and boxes. These are localization endpoints. In a separate check of the structured DDI outputs, all 106 of 106 capped 9B responses at 512 tokens and all 85 of 85 capped responses at 2,048 tokens contained over ten opening observation tags without a differential or answer tag. The requested trace contained at most three observations. The 4B model had zero such DDI truncations. See code 2f5a9b2 for the exact detection rule. No main baseline scores were altered.

## Supplementary paired prompt effects at 512 tokens

The comparison holds model, examples and budget constant. All values are percentages. Changes use structured minus raw in percentage points. Intervals use 10,000 paired percentile bootstrap replicates with seed 2027. IU-Xray keeps all findings from the same study together. DDI and Fitzpatrick17k resample images. MedThinkVQA resamples complete questions with all views. The intervals quantify sampling variation over these units. They exclude training-seed variation and are unadjusted for multiple comparisons.

| Model | Dataset | Metric | Units | Raw | Structured | Change [95% interval] |
|---|---|---|---:|---:|---:|---:|
| Qwen3.5-9B | DDI | BAcc | 656 | 64.56 | 53.76 | -10.80 [-14.90, -6.62] |
| Qwen3.5-9B | DDI | Mal. Sens. | 656 | 42.11 | 52.05 | +9.94 [+2.94, +17.16] |
| Qwen3.5-9B | DDI-V-VI | BAcc | 207 | 58.18 | 48.82 | -9.36 [-16.56, -1.97] |
| Qwen3.5-9B | DDI-V-VI | Mal. Sens. | 207 | 33.33 | 41.67 | +8.33 [-4.35, +21.43] |
| Qwen3.5-9B | Fitzpatrick17k | Acc | 3000 | 72.83 | 68.30 | -4.53 [-6.00, -3.03] |
| Qwen3.5-9B | Fitzpatrick17k | BAcc | 3000 | 72.83 | 68.30 | -4.53 [-6.00, -3.07] |
| Qwen3.5-9B | MedThinkVQA | Acc | 720 | 23.61 | 37.36 | +13.75 [+10.14, +17.36] |
| Qwen3.5-9B | IU-Xray | Pos F1 | 338 | 75.73 | 72.92 | -2.81 [-9.47, +2.74] |
| Qwen3.5-9B | IU-Xray | Neg. Spec. | 338 | 97.66 | 98.20 | +0.54 [-0.18, +1.40] |
| Qwen3.5-4B | DDI | BAcc | 656 | 64.81 | 57.70 | -7.11 [-11.58, -2.52] |
| Qwen3.5-4B | DDI | Mal. Sens. | 656 | 58.48 | 69.01 | +10.53 [+2.67, +18.44] |
| Qwen3.5-4B | DDI-V-VI | BAcc | 207 | 53.03 | 52.32 | -0.71 [-9.43, +8.25] |
| Qwen3.5-4B | DDI-V-VI | Mal. Sens. | 207 | 37.50 | 62.50 | +25.00 [+9.09, +40.91] |
| Qwen3.5-4B | Fitzpatrick17k | Acc | 3000 | 73.50 | 71.47 | -2.03 [-3.47, -0.57] |
| Qwen3.5-4B | Fitzpatrick17k | BAcc | 3000 | 73.50 | 71.47 | -2.03 [-3.47, -0.56] |
| Qwen3.5-4B | MedThinkVQA | Acc | 720 | 14.86 | 24.86 | +10.00 [+6.53, +13.61] |
| Qwen3.5-4B | IU-Xray | Pos F1 | 338 | 64.41 | 66.67 | +2.26 [-5.23, +9.30] |
| Qwen3.5-4B | IU-Xray | Neg. Spec. | 338 | 94.78 | 94.78 | +0.00 [-1.65, +1.76] |

Both models lost balanced accuracy on DDI and gained accuracy on MedThinkVQA. The latter finding is sensitive to the completion limit, as shown in the separate 2,048-token comparison. On DDI, sensitivity and balanced accuracy can move in opposite directions. Unparsed answers count as incorrect. See `scripts/compare_endpoints.py` and the earlier SkinCon comparison for reproducibility.

Including separate prompt and length controls, the executor reconciled 250,060 predictions from 144 files with all 44 published rows. The main table is unchanged. Paired comparison code 00c0147.

## HF authorization restored · 2026-12-15T06:11:47Z

Both official model repositories now permit downloads. DermLIP safetensors and the standalone text config passed hash verification. MedGemma is downloading. The [model inventory](../INVENTORY/SERVER_MODELS.md) supersedes earlier authorization failures. Schedule the missing zero-shot evaluations as soon as the current eight-rank experiments release the GPUs. DermLIP is a two-tower similarity classifier and will receive a separate dermatology-only evaluation. The frozen training cohort remains unchanged.

## Four requested checkpoints available · 2026-12-15T06:18:55Z

Both Qwens, the original MedGemma-4B and DermLIP are present. See [verified paths and hashes](../INVENTORY/SERVER_MODELS.md). The 720 MedThinkVQA prompts all fit the MedGemma 16,384-token evaluation window with the original views intact. The largest structured input has 12,566 tokens. Use both prompt styles at 512 tokens and the same supplementary conditions as the two Qwen runs. Scores remain pending until all shards are complete.

## Verified implementations and fixed evaluation plan · 2026-12-15T06:28:55Z

The pending medical-backbone and two-tower runs will use all eight GPUs immediately after the active Qwen occlusion evaluation. Both implementations passed the full 115-test suite at [cb3b96f](https://github.com/yuhos16/CausalDDx/commit/cb3b96f). Model-specific CPU checks preceded the GPU jobs. No test metric was inspected to select the configurations.

### MedGemma-4B

The native chat template already emits BOS. In a preflight, vLLM added a duplicate when given a string. Passing unexpanded token IDs solved the issue. With one, two and 47 images, the raw prompts expanded to 282, 552 and 12,490 tokens. Structured versions had 358, 628 and 12,566. Every position agreed with the Hugging Face template. The runner enforces that equality for every output. Image processing uses one 896-pixel view per input and the two native stop IDs. Retain the 512-token caps for the primary matrix. Add the original longer DDI and MedThinkVQA conditions, IU-Xray and explicit VGMED coordinates as supplementary runs.

### DermLIP

Use the [authors' PanDerm-base and PubMedBERT definitions](https://github.com/SiyuanYan1/Derm1M/tree/92d8fa9d9775aaf65bf3150c998d32daf4f1d32f) as the reference for the independent local loader. All checkpoint keys were accounted for. Four synthetic images with seed 2027 and four paired texts gave maximum absolute differences of 2.02e-7 for normalized visual embeddings, 0 for text and 4.03e-7 for cosine similarities (rounded up). Use the pinned RGB, 224px crop and normalization. Each image is encoded once.

On DDI and Fitzpatrick17k compare “This is a skin image of a benign lesion” against “This is a skin image of a malignant lesion”. SkinCon uses “This is a skin image without {finding}” and “This is a skin image with {finding}”. Apply the positive label only when its cosine similarity is larger. The classifier produces one prediction per query, without generative trace scoring or threshold tuning. Use the same 656, 3,000 and 646-image cohorts. The latter has 48 queries per image. Report exact ties and verify all 34,664 outputs against the original manifests.

## 2026-12-15T11:10:08Z · Zero-shot metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| MedGemma-4B | DDI full_ood_656 | raw | 656 | 70.88 | 60.43 | 60.88 | 38.60 | – | – | – | – |
| MedGemma-4B | DDI V-VI | raw | 207 | 69.57 | 58.37 | 58.37 | 37.50 | – | – | – | – |
| MedGemma-4B | DDI full_ood_656 | structured | 656 | 67.68 | 63.19 | 62.27 | 53.80 | – | – | – | – |
| MedGemma-4B | DDI V-VI | structured | 207 | 65.22 | 56.27 | 55.91 | 39.58 | – | – | – | – |
| MedGemma-4B | MedThinkVQA test | raw | 720 | 33.89 | – | – | – | – | – | – | – |
| MedGemma-4B | MedThinkVQA test | structured | 720 | 31.39 | – | – | – | – | – | – | – |
| MedGemma-4B | Fitzpatrick17k ood_3k | raw | 3000 | 70.03 | 70.03 | 70.02 | 63.27 | – | – | – | – |
| MedGemma-4B | Fitzpatrick17k ood_3k | structured | 3000 | 71.37 | 71.37 | 71.76 | 71.40 | – | – | – | – |

MedGemma-4B DDI raw at 512 tokens · 2/656 unparsed, 0 at cap.

MedGemma-4B DDI structured at 512 tokens · 11/656 unparsed, 10 at cap, 566 format-valid.

MedGemma-4B MedThinkVQA raw at 512 tokens · 0/720 unparsed, 9 at cap.

MedGemma-4B MedThinkVQA structured at 512 tokens · 52/720 unparsed, 38 at cap, 614 format-valid.

MedGemma-4B Fitzpatrick17k raw at 512 tokens · 11/3000 unparsed, 0 at cap.

MedGemma-4B Fitzpatrick17k structured at 512 tokens · 33/3000 unparsed, 22 at cap, 2822 format-valid.

## 2026-12-15T11:21:46Z · Zero-shot metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| MedGemma-4B | SkinCon test_content_grouped | raw | 31008 | 64.18 | – | 14.20 | – | 63.56 | 20.90 | – | – |
| MedGemma-4B | SkinCon test_content_grouped | structured | 31008 | 58.92 | – | 13.30 | – | 57.86 | 18.95 | – | – |
| MedGemma-4B | IU-Xray test_explicit | raw | 607 | 96.71 | – | 51.54 | – | 99.10 | 78.26 | – | – |
| MedGemma-4B | IU-Xray test_explicit | structured | 607 | 97.03 | – | 52.52 | – | 99.10 | 80.85 | – | – |

MedGemma-4B SkinCon raw at 512 tokens · 80/31008 unparsed, 1 at cap.

MedGemma-4B SkinCon structured at 512 tokens · 641/31008 unparsed, 430 at cap, 29815 format-valid.

MedGemma-4B IU-Xray raw at 512 tokens · 1/607 unparsed, 0 at cap.

MedGemma-4B IU-Xray structured at 512 tokens · 0/607 unparsed, 0 at cap, 607 format-valid.

## 2026-12-15T11:34:20Z · Zero-shot metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| MedGemma-4B | VGMED localization_IoU50 | raw | 12574 | 2.85 | – | – | – | – | – | 14.89 | 9.10 |
| MedGemma-4B | VGMED localization_IoU50 | structured | 12574 | 0.00 | – | – | – | – | – | 0.00 | 0.00 |
| MedGemma-4B | VGMED localization_IoU50_coords_sensitivity | raw | 12574 | 1.99 | – | – | – | – | – | 17.23 | 9.12 |
| MedGemma-4B | VGMED localization_IoU50_coords_sensitivity | structured | 12574 | 1.30 | – | – | – | – | – | 17.12 | 7.18 |
| MedGemma-4B | DDI full_ood_656_2048 | raw | 656 | 70.73 | 60.52 | 60.92 | 39.18 | – | – | – | – |
| MedGemma-4B | DDI V-VI_2048 | raw | 207 | 69.57 | 58.37 | 58.37 | 37.50 | – | – | – | – |
| MedGemma-4B | DDI full_ood_656_2048 | structured | 656 | 68.29 | 63.22 | 62.56 | 52.63 | – | – | – | – |
| MedGemma-4B | DDI V-VI_2048 | structured | 207 | 64.73 | 55.96 | 55.71 | 39.58 | – | – | – | – |
| MedGemma-4B | MedThinkVQA test_2048 | raw | 720 | 33.89 | – | – | – | – | – | – | – |
| MedGemma-4B | MedThinkVQA test_2048 | structured | 720 | 30.69 | – | – | – | – | – | – | – |

MedGemma-4B VGMED raw at 512 tokens · 2432/12574 unparsed, 7 at cap.

MedGemma-4B VGMED structured at 512 tokens · 12573/12574 unparsed, 66 at cap, 7649 format-valid.

MedGemma-4B VGMED raw at 512 tokens · 44/12574 unparsed, 0 at cap.

MedGemma-4B VGMED structured at 512 tokens · 723/12574 unparsed, 78 at cap, 10496 format-valid.

MedGemma-4B DDI raw at 2048 tokens · 2/656 unparsed, 0 at cap.

MedGemma-4B DDI structured at 2048 tokens · 11/656 unparsed, 10 at cap, 565 format-valid.

MedGemma-4B MedThinkVQA raw at 2048 tokens · 0/720 unparsed, 4 at cap.

MedGemma-4B MedThinkVQA structured at 2048 tokens · 56/720 unparsed, 37 at cap, 606 format-valid.

## MedGemma-4B zero-shot audit · 2026-12-15T11:42:38Z

The independent scorer reproduced 125,030 predictions across 72 shards and confirmed the digests, counts and values of 22 leaderboard entries. Both prompt types use the same images and output budget. All unparsed outputs count as incorrect.

### Paired prompt effects · MedGemma-4B

Changes are structured minus raw, in percentage points. Intervals use 10,000 paired bootstrap replicates with seed 2027. Each MedThinkVQA case, IU-Xray study or dermatology content group stays together across the two prompts. The intervals reflect sampling variation conditional on this backbone.

| Model | Dataset | Metric | Units | Raw % | Structured % | Change [95% interval] |
|---|---|---|---:|---:|---:|---:|
| MedGemma-4B | DDI | BAcc | 656 | 60.43 | 63.19 | +2.76 [-0.49, +6.10] |
| MedGemma-4B | DDI | Mal. Sens. | 656 | 38.60 | 53.80 | +15.20 [+9.44, +21.20] |
| MedGemma-4B | DDI-V-VI | BAcc | 207 | 58.37 | 56.27 | -2.10 [-6.34, +2.23] |
| MedGemma-4B | DDI-V-VI | Mal. Sens. | 207 | 37.50 | 39.58 | +2.08 [-4.76, +9.76] |
| MedGemma-4B | Fitzpatrick17k | Acc | 3000 | 70.03 | 71.37 | +1.33 [+0.27, +2.40] |
| MedGemma-4B | Fitzpatrick17k | BAcc | 3000 | 70.03 | 71.37 | +1.33 [+0.30, +2.37] |
| MedGemma-4B | MedThinkVQA | Acc | 720 | 33.89 | 31.39 | -2.50 [-4.58, -0.42] |
| MedGemma-4B | IU-Xray | Pos F1 | 338 | 78.26 | 80.85 | +2.59 [+0.00, +7.09] |
| MedGemma-4B | IU-Xray | Neg. Spec. | 338 | 99.10 | 99.10 | +0.00 [+0.00, +0.00] |
| MedGemma-4B | SkinCon all | pos_f1 | 644 | 20.90 | 18.95 | -1.95 [-2.24, -1.67] |
| MedGemma-4B | SkinCon all | neg_spec | 644 | 63.56 | 57.86 | -5.70 [-6.10, -5.29] |
| MedGemma-4B | SkinCon seen | pos_f1 | 644 | 23.82 | 21.51 | -2.31 [-2.65, -1.97] |
| MedGemma-4B | SkinCon seen | neg_spec | 644 | 64.96 | 58.98 | -5.98 [-6.42, -5.54] |
| MedGemma-4B | SkinCon unseen | pos_f1 | 644 | 9.78 | 9.00 | -0.77 [-1.07, -0.46] |
| MedGemma-4B | SkinCon unseen | neg_spec | 644 | 58.50 | 53.83 | -4.68 [-5.32, -4.03] |

### Structured answer diagnostics

| Inputs | N | Format valid | Missing or ambiguous | Unrecognized value | Unparsed despite valid format |
|---|---:|---:|---:|---:|---:|
| DDI | 656 | 566 | 11 | 0 | 0 |
| MedThinkVQA | 720 | 614 | 52 | 0 | 0 |
| Fitzpatrick17k | 3,000 | 2,822 | 33 | 0 | 0 |
| SkinCon | 31,008 | 29,815 | 641 | 0 | 0 |
| IU-Xray | 607 | 607 | 0 | 0 | 0 |
| VGMED_Box | 12,574 | 7,649 | 2,186 | 10,387 | 7,648 |
| VGMED_Box_coords | 12,574 | 10,496 | 87 | 636 | 604 |
| DDI_long | 656 | 565 | 11 | 0 | 0 |
| MedThinkVQA_long | 720 | 606 | 56 | 0 | 0 |

The two middle failure categories sum to all unparsed responses. The last column overlaps those failures.

### DermLIP cosine baseline

The classifier uses the predeclared two-prompt pairs. All ties use the negative label. No language trace is generated. Each of the 646 SkinCon images has 48 binary queries. All values are percentages.

| Dataset | Split | N | Acc | BAcc | Mal. Sens. | Pos. F1 | Macro-F1 | Neg. Spec. | Ties in full dataset |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| DDI | full_ood_656 | 656 | 37.50 | 55.46 | 92.98 | – | 36.74 | – | 0 |
| DDI | V-VI | 207 | 38.65 | 57.88 | 93.75 | – | 38.50 | – | – |
| Fitzpatrick17k | ood_3k | 3000 | 69.40 | 69.40 | 92.33 | – | 67.70 | – | 0 |
| SkinCon | test_content_grouped | 31008 | 62.60 | – | – | 14.99 | 10.93 | 63.41 | 0 |

## 2026-12-15T11:52:48Z · Zero-shot metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| HuatuoGPT-Vision-7B-Qwen2.5VL | DDI full_ood_656 | raw | 656 | 64.18 | 61.01 | 58.90 | 54.39 | – | – | – | – |
| HuatuoGPT-Vision-7B-Qwen2.5VL | DDI V-VI | raw | 207 | 59.90 | 52.08 | 51.06 | 37.50 | – | – | – | – |
| HuatuoGPT-Vision-7B-Qwen2.5VL | DDI full_ood_656 | structured | 656 | 35.82 | 54.33 | 34.78 | 92.98 | – | – | – | – |
| HuatuoGPT-Vision-7B-Qwen2.5VL | DDI V-VI | structured | 207 | 29.47 | 50.45 | 28.42 | 89.58 | – | – | – | – |
| HuatuoGPT-Vision-7B-Qwen2.5VL | MedThinkVQA test | raw | 720 | 36.94 | – | – | – | – | – | – | – |
| HuatuoGPT-Vision-7B-Qwen2.5VL | MedThinkVQA test | structured | 720 | 35.28 | – | – | – | – | – | – | – |
| HuatuoGPT-Vision-7B-Qwen2.5VL | Fitzpatrick17k ood_3k | raw | 3000 | 73.87 | 73.87 | 73.87 | 74.40 | – | – | – | – |
| HuatuoGPT-Vision-7B-Qwen2.5VL | Fitzpatrick17k ood_3k | structured | 3000 | 65.17 | 65.17 | 62.03 | 93.93 | – | – | – | – |

HuatuoGPT-Vision-7B-Qwen2.5VL DDI raw at 512 tokens · 0/656 unparsed, 0 at cap.

HuatuoGPT-Vision-7B-Qwen2.5VL DDI structured at 512 tokens · 0/656 unparsed, 0 at cap, 654 format-valid.

HuatuoGPT-Vision-7B-Qwen2.5VL MedThinkVQA raw at 512 tokens · 0/720 unparsed, 0 at cap.

HuatuoGPT-Vision-7B-Qwen2.5VL MedThinkVQA structured at 512 tokens · 35/720 unparsed, 32 at cap, 589 format-valid.

HuatuoGPT-Vision-7B-Qwen2.5VL Fitzpatrick17k raw at 512 tokens · 0/3000 unparsed, 0 at cap.

HuatuoGPT-Vision-7B-Qwen2.5VL Fitzpatrick17k structured at 512 tokens · 1/3000 unparsed, 0 at cap, 2995 format-valid.

## 2026-12-15T12:03:27Z · Zero-shot metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| HuatuoGPT-Vision-7B-Qwen2.5VL | SkinCon test_content_grouped | raw | 31008 | 54.59 | – | 15.67 | – | 52.14 | 20.43 | – | – |
| HuatuoGPT-Vision-7B-Qwen2.5VL | SkinCon test_content_grouped | structured | 31008 | 29.50 | – | 12.05 | – | 24.89 | 14.99 | – | – |
| HuatuoGPT-Vision-7B-Qwen2.5VL | IU-Xray test_explicit | raw | 607 | 89.13 | – | 33.33 | – | 93.71 | 37.74 | – | – |
| HuatuoGPT-Vision-7B-Qwen2.5VL | IU-Xray test_explicit | structured | 607 | 21.75 | – | 38.34 | – | 15.65 | 15.93 | – | – |

HuatuoGPT-Vision-7B-Qwen2.5VL SkinCon raw at 512 tokens · 0/31008 unparsed, 0 at cap.

HuatuoGPT-Vision-7B-Qwen2.5VL SkinCon structured at 512 tokens · 233/31008 unparsed, 232 at cap, 25380 format-valid.

HuatuoGPT-Vision-7B-Qwen2.5VL IU-Xray raw at 512 tokens · 0/607 unparsed, 0 at cap.

HuatuoGPT-Vision-7B-Qwen2.5VL IU-Xray structured at 512 tokens · 3/607 unparsed, 3 at cap, 222 format-valid.

## 2026-12-15T12:15:49Z · Zero-shot metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| HuatuoGPT-Vision-7B-Qwen2.5VL | VGMED localization_IoU50 | raw | 12574 | 3.49 | – | – | – | – | – | 21.54 | 9.13 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | VGMED localization_IoU50 | structured | 12574 | 1.66 | – | – | – | – | – | 18.26 | 9.01 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | VGMED localization_IoU50_coords_sensitivity | raw | 12574 | 2.28 | – | – | – | – | – | 13.64 | 5.43 |
| HuatuoGPT-Vision-7B-Qwen2.5VL | VGMED localization_IoU50_coords_sensitivity | structured | 12574 | 0.58 | – | – | – | – | – | 10.96 | 4.19 |

HuatuoGPT-Vision-7B-Qwen2.5VL VGMED raw at 512 tokens · 2/12574 unparsed, 0 at cap.

HuatuoGPT-Vision-7B-Qwen2.5VL VGMED structured at 512 tokens · 83/12574 unparsed, 52 at cap, 12248 format-valid.

HuatuoGPT-Vision-7B-Qwen2.5VL VGMED raw at 512 tokens · 0/12574 unparsed, 0 at cap.

HuatuoGPT-Vision-7B-Qwen2.5VL VGMED structured at 512 tokens · 203/12574 unparsed, 180 at cap, 11531 format-valid.

## HuatuoGPT-Vision-7B-Qwen2.5VL zero-shot audit · 2026-12-15T12:16:04Z

The independent scorer reproduced 122,278 predictions across 56 shards and confirmed the digests, counts and values of 16 leaderboard entries. Both prompt types use the same images and output budget. All unparsed outputs count as incorrect.

### Paired prompt effects · HuatuoGPT-Vision-7B-Qwen2.5VL

Changes are structured minus raw, in percentage points. Intervals use 10,000 paired bootstrap replicates with seed 2027. Each MedThinkVQA case, IU-Xray study or dermatology content group stays together across the two prompts. The intervals reflect sampling variation conditional on this backbone.

| Model | Dataset | Metric | Units | Raw % | Structured % | Change [95% interval] |
|---|---|---|---:|---:|---:|---:|
| HuatuoGPT-Vision-7B-Qwen2.5VL | DDI | BAcc | 656 | 61.01 | 54.33 | -6.68 [-10.93, -2.43] |
| HuatuoGPT-Vision-7B-Qwen2.5VL | DDI | Mal. Sens. | 656 | 54.39 | 92.98 | +38.60 [+31.39, +46.11] |
| HuatuoGPT-Vision-7B-Qwen2.5VL | DDI-V-VI | BAcc | 207 | 52.08 | 50.45 | -1.63 [-10.03, +6.44] |
| HuatuoGPT-Vision-7B-Qwen2.5VL | DDI-V-VI | Mal. Sens. | 207 | 37.50 | 89.58 | +52.08 [+37.78, +66.67] |
| HuatuoGPT-Vision-7B-Qwen2.5VL | Fitzpatrick17k | Acc | 3000 | 73.87 | 65.17 | -8.70 [-10.60, -6.83] |
| HuatuoGPT-Vision-7B-Qwen2.5VL | Fitzpatrick17k | BAcc | 3000 | 73.87 | 65.17 | -8.70 [-10.31, -7.16] |
| HuatuoGPT-Vision-7B-Qwen2.5VL | MedThinkVQA | Acc | 720 | 36.94 | 35.28 | -1.67 [-4.86, +1.53] |
| HuatuoGPT-Vision-7B-Qwen2.5VL | IU-Xray | Pos F1 | 338 | 37.74 | 15.93 | -21.81 [-33.19, -8.50] |
| HuatuoGPT-Vision-7B-Qwen2.5VL | IU-Xray | Neg. Spec. | 338 | 93.71 | 15.65 | -78.06 [-81.90, -74.13] |
| HuatuoGPT-Vision-7B-Qwen2.5VL | SkinCon all | pos_f1 | 644 | 20.43 | 14.99 | -5.44 [-5.80, -5.08] |
| HuatuoGPT-Vision-7B-Qwen2.5VL | SkinCon all | neg_spec | 644 | 52.14 | 24.89 | -27.24 [-27.94, -26.54] |
| HuatuoGPT-Vision-7B-Qwen2.5VL | SkinCon seen | pos_f1 | 644 | 22.31 | 16.95 | -5.36 [-5.74, -4.99] |
| HuatuoGPT-Vision-7B-Qwen2.5VL | SkinCon seen | neg_spec | 644 | 49.97 | 24.47 | -25.50 [-26.20, -24.79] |
| HuatuoGPT-Vision-7B-Qwen2.5VL | SkinCon unseen | pos_f1 | 644 | 10.56 | 6.80 | -3.76 [-4.59, -2.94] |
| HuatuoGPT-Vision-7B-Qwen2.5VL | SkinCon unseen | neg_spec | 644 | 59.97 | 26.42 | -33.55 [-34.89, -32.20] |

### Structured answer diagnostics

| Inputs | N | Format valid | Missing or ambiguous | Unrecognized value | Unparsed despite valid format |
|---|---:|---:|---:|---:|---:|
| DDI | 656 | 654 | 0 | 0 | 0 |
| MedThinkVQA | 720 | 589 | 35 | 0 | 0 |
| Fitzpatrick17k | 3,000 | 2,995 | 1 | 0 | 0 |
| SkinCon | 31,008 | 25,380 | 233 | 0 | 0 |
| IU-Xray | 607 | 222 | 3 | 0 | 0 |
| VGMED_Box | 12,574 | 12,248 | 53 | 30 | 15 |
| VGMED_Box_coords | 12,574 | 11,531 | 182 | 21 | 6 |

The two middle failure categories sum to all unparsed responses. The last column overlaps those failures.

## Derm7pt access recheck · 2026-12-15T17:15:24Z

The archive remains a separate access dependency for the incomplete cells of TASK-001 and TASK-002. The earlier HTTP 401 challenge asked for a site-specific login. The Hugging Face login check still succeeded. No model credentials went to the data portal. There was no local archive or extracted release under the project data root. These retries could not verify a new authorization state. Keep the original experiment manifests and the reported scope unchanged.

The HTTPS portal and archive returned the following curl error.

```text
curl: (60) SSL certificate problem: unable to get local issuer certificate
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the web page mentioned above.
```

A metadata request to the published HTTP path timed out. A second HTTPS attempt using the system CA bundle also timed out. A Python HTTPS check confirmed the certificate failure.

```text
curl: (28) Connection timeout after 12001 ms
curl: (28) Connection timeout after 10000 ms
SSLError HTTPSConnectionPool(host='derm.cs.sfu.ca', port=443): Max retries exceeded with url: /restricted/release_v0.zip (Caused by SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1000)')))
```

Follow-up checks found an expired certificate on this connection and an HTTP 404 response to the plain HTTP metadata retry. The [official registration page](https://derm.cs.sfu.ca/Download.html) describes a separate password request. No credentials were submitted. The site responses do not establish anything about a user’s access rights.

```text
verify error:num=20:unable to get local issuer certificate
verify error:num=21:unable to verify the first certificate
verify error:num=10:certificate has expired
notAfter=Oct  2 20:26:37 2021 GMT
HTTP/1.1 404 Not Found
```

### Derm7pt access retry · 2026-12-16T04:06:29Z

The two HTTPS HEAD requests used normal certificate checks and no credentials. The portal and archive errors recur in the same order. There is still no local release. The ongoing filtered training and the leaderboard replay use the other sources.

```text
curl: (60) SSL certificate problem: unable to get local issuer certificate
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the web page mentioned above.
curl: (28) Connection timeout after 12001 ms
```
