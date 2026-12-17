# TASK-004 · COCO128 image mode assertion in VGRefine preparation

## COCO128 image mode assertion in VGRefine preparation · 2026-12-16T07:05:14Z

The optional independent COCO128 calibration file check assumed all JPEGs were RGB. Pillow identified 127 RGB and one valid grayscale file in the CRC-verified archive. Preparing to decode grayscale and RGB inputs as RGB in memory. The eight-rank Stage 1 official test remains active.

```text
Traceback (most recent call last):
  File "/225045038/.causalddx-local/session/acl/vg_coco.py", line 25, in <module>
    with Image.open(io.BytesIO(raw)) as im:im.load();assert im.mode=='RGB'
                                                     ^^^^^^^^^^^^^^^^^^^^^
AssertionError
```


Verified local step 800 at `/225045038/CausalDDx/checkpoints/q9_film_acl_v2/step_0000800`.

## COCO128 verified for independent attention calibration · 2026-12-16T07:05:22Z

The COCO128 archive now passes full CRC, path and image verification. The one grayscale input is converted in memory on read. Source files are preserved. This natural-scene subset is reserved for attention-head ranking, independent of all medical questions. Source [COCO128](https://docs.ultralytics.com/datasets/detect/coco128/).

Verified images 128 annotation files 129 archive 61e5e3028863d8ffc3b81d6a514603954889f0edd5e4b44c4ce60b2da99aeb8e digest 4cc53f2e9209fd1b0c64d24ede918a10b832247d7a4a9e9b162c12a642b1c189


Verified local step 800 at `/225045038/CausalDDx/checkpoints/q9_film_acl_v2/step_0000800`.

## Record a VALOR preflight assertion and correct the expected rank sum · 2026-12-16T17:09:48Z

A supplemental CPU-only check of the upcoming DermLIP comparison failed in my own expected value for the sum of normalized ranks. A group of six normalized ranks has mean 0.5 and sum 3, including ties. I compared the sum with 2.5. That was a mistake in the check. The training implementation, schedule and models are unchanged. The guard for d7_valor_preflight returned exit 1 after verifying the scheduled paths, expert features and finite cosine scores. The corrected check uses the actual group size divided by two and is running under a new guard. The risk ablation continues independently.

~~~text
/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/cuda/__init__.py:65: FutureWarning: The pynvml package is deprecated. Please install nvidia-ml-py instead. If you did not install pynvml directly, please report this to the maintainers of the package that installed pynvml for you.
  import pynvml  # type: ignore[import]
Traceback (most recent call last):
  File "/225045038/.causalddx-local/session/acl/valor_preflight.py", line 54, in <module>
    assert all(abs(sum(rank_norm(x.tolist()))-2.5)<1.e-5 for x in cosine)
AssertionError
~~~

## Verify scheduled DermLIP inputs and normalized ranks · 2026-12-16T17:10:16Z

The corrected check passed under d7_valor_preflight_v2. All 12,064 distinct scheduled dermatology image paths were present and nonempty. The frozen local DermLIP loaded on CPU and encoded eight views and six training captions. All 48 cosine scores were finite and the six-way normalized ranks summed to three for each view. All eight-way training groups will continue to use the original implementation.

The four-rank prompt schedule yields 144,000 dermatology continuations eligible for frozen expert reward. These comprise 76,800 Derm1M, 38,400 Derm7pt and 28,800 SkinCon continuations. The 9,600 IU-Xray samples use outcome and format reward alone. No clinical test input entered this check. The expert digest is c01315cc8bda77decb7bfaaafaf4668979d065d0ded33c1cb42108cd8d56fedf. Summary /225045038/CausalDDx/outputs/acl_audits/valor_preflight.json has SHA-256 dc1ac4d8f5f055b86fc6f0d2a1e1dda6bac702c0e4911d33876ecd3b57fde51e.

## VGRefine calibration FileNotFoundError for two unannotated COCO images · 2026-12-16T20:00:20Z

VGRefine stopped on COCO128 calibration before writing a ranking or generating any clinical predictions. The original archive has two images without a matching box annotation. My earlier inventory counted text files without checking the one-to-one match. I am checking all 128 images against the archive and will use the 126 images with genuine category boxes to score all 128 attention heads. The clinical inputs and the fixed method remain unchanged.

~~~
[rank2]: Traceback (most recent call last):
[rank2]:   File "/225045038/CausalDDx/scripts/eval_vgrefine.py", line 333, in <module>
[rank2]:     main()
[rank2]:   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
[rank2]:     return func(*args, **kwargs)
[rank2]:            ^^^^^^^^^^^^^^^^^^^^^
[rank2]:   File "/225045038/CausalDDx/scripts/eval_vgrefine.py", line 320, in main
[rank2]:     calibration(args, rank, policy, proc, f, identity)
[rank2]:   File "/225045038/CausalDDx/scripts/eval_vgrefine.py", line 68, in calibration
[rank2]:     for items in itertools.batched(natural(args.coco, rank, processor, info), 8):
[rank2]:   File "/225045038/CausalDDx/scripts/eval_vgrefine.py", line 47, in natural
[rank2]:     assert all(
[rank2]:            ^^^^
[rank2]:   File "/225045038/CausalDDx/scripts/eval_vgrefine.py", line 48, in <genexpr>
[rank2]:     sha(f) == manifest["files"][str(f.relative_to(folder))]
[rank2]:     ^^^^^^
[rank2]:   File "/225045038/CausalDDx/causalddx/data/packed.py", line 61, in sha
[rank2]:     with path.open("rb") as src:
[rank2]:          ^^^^^^^^^^^^^^^
[rank2]:   File "/225045038/miniconda3/envs/verl/lib/python3.12/pathlib.py", line 1014, in open
[rank2]:     return io.open(self, mode, buffering, encoding, errors, newline)
[rank2]:            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[rank2]: FileNotFoundError: [Errno 2] No such file or directory: '/225045038/Dataset/COCO128/labels/train2017/000000000250.txt'
[rank4]: Traceback (most recent call last):
[rank4]:   File "/225045038/CausalDDx/scripts/eval_vgrefine.py", line 333, in <module>
[rank4]:     main()
[rank4]:   File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
[rank4]:     return func(*args, **kwargs)
[rank4]:            ^^^^^^^^^^^^^^^^^^^^^
[rank4]:   File "/225045038/CausalDDx/scripts/eval_vgrefine.py", line 320, in main
[rank4]:     calibration(args, rank, policy, proc, f, identity)
[rank4]:   File "/225045038/CausalDDx/scripts/eval_vgrefine.py", line 68, in calibration
[rank4]:     for items in itertools.batched(natural(args.coco, rank, processor, info), 8):
[rank4]:   File "/225045038/CausalDDx/scripts/eval_vgrefine.py", line 47, in natural
[rank4]:     assert all(
[rank4]:            ^^^^
[rank4]:   File "/225045038/CausalDDx/scripts/eval_vgrefine.py", line 48, in <genexpr>
[rank4]:     sha(f) == manifest["files"][str(f.relative_to(folder))]
[rank4]:     ^^^^^^
[rank4]:   File "/225045038/CausalDDx/causalddx/data/packed.py", line 61, in sha
[rank4]:     with path.open("rb") as src:
[rank4]:          ^^^^^^^^^^^^^^^
[rank4]:   File "/225045038/miniconda3/envs/verl/lib/python3.12/pathlib.py", line 1014, in open
[rank4]:     return io.open(self, mode, buffering, encoding, errors, newline)
[rank4]:            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[rank4]: FileNotFoundError: [Errno 2] No such file or directory: '/225045038/Dataset/COCO128/labels/train2017/000000000508.txt'
W1216 19:59:52.621000 442714 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 442768 closing signal SIGTERM
W1216 19:59:52.622000 442714 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 442769 closing signal SIGTERM
W1216 19:59:52.623000 442714 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 442778 closing signal SIGTERM
W1216 19:59:52.624000 442714 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 442787 closing signal SIGTERM
W1216 19:59:52.624000 442714 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 442788 closing signal SIGTERM
W1216 19:59:52.624000 442714 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 442789 closing signal SIGTERM
W1216 19:59:52.625000 442714 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 442790 closing signal SIGTERM
E1216 19:59:56.208000 442714 site-packages/torch/distributed/elastic/multiprocessing/api.py:984] failed (exitcode: 1) local_rank: 2 (pid: 442770) of binary: /225045038/miniconda3/envs/verl/bin/python3.12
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
scripts/eval_vgrefine.py FAILED
------------------------------------------------------------
Failures:
[1]:
  time      : 2026-12-16_19:59:56
  host      : ab9ll68fkp0m0-0
  rank      : 0 (local_rank: 0)
  exitcode  : -15 (pid: 442768)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 442768
[2]:
  time      : 2026-12-16_19:59:56
  host      : ab9ll68fkp0m0-0
  rank      : 1 (local_rank: 1)
  exitcode  : -15 (pid: 442769)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 442769
[3]:
  time      : 2026-12-16_19:59:56
  host      : ab9ll68fkp0m0-0
  rank      : 3 (local_rank: 3)
  exitcode  : -15 (pid: 442778)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 442778
[4]:
  time      : 2026-12-16_19:59:56
  host      : ab9ll68fkp0m0-0
  rank      : 4 (local_rank: 4)
  exitcode  : -15 (pid: 442787)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 442787
[5]:
  time      : 2026-12-16_19:59:56
  host      : ab9ll68fkp0m0-0
  rank      : 5 (local_rank: 5)
  exitcode  : -15 (pid: 442788)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 442788
[6]:
  time      : 2026-12-16_19:59:56
  host      : ab9ll68fkp0m0-0
  rank      : 6 (local_rank: 6)
  exitcode  : -15 (pid: 442789)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 442789
[7]:
  time      : 2026-12-16_19:59:56
  host      : ab9ll68fkp0m0-0
  rank      : 7 (local_rank: 7)
  exitcode  : -15 (pid: 442790)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 442790
------------------------------------------------------------
Root Cause (first observed failure):
[0]:
  time      : 2026-12-16_19:59:52
  host      : ab9ll68fkp0m0-0
  rank      : 2 (local_rank: 2)
  exitcode  : 1 (pid: 442770)
  error_file: <N/A>
  traceback : To enable traceback see: https://pytorch.org/docs/stable/elastic/errors.html
============================================================
~~~

## Verify all 126 matched boxes and resume VGRefine · 2026-12-16T20:01:39Z

I compared the 128 images and 128 box files with both the original ZIP contents and their saved hashes. The ZIP contains no box files for images 250 and 508, and no images for box files 656 and 659. The earlier count of 129 text files also included a non-annotation file. All 126 genuine image and annotation pairs passed class and box validation. Code d2cd64a accepts only that exact manifest and those specific unmatched stems. It retains all 128 attention heads, averages KL over 126 objects with their same-category boxes, and rejects further mismatches. No synthetic label or replacement image was introduced. No clinical prediction had been made before this correction.

## Freeze the COCO128 head ranking for VGRefine · 2026-12-16T20:02:35Z

All 126 matched independent calibration images were processed before clinical scoring. Re-sorting the 128 finite KL scores from the archived file gave the same 20 full-attention heads. Head file SHA-256 is 53bba835fc54037c96ba1a3ce8b17eb15778b0a19d2d7eb996a049492b22e824. Eight workers are evaluating the common Qwen SFT checkpoint with no training updates.

A CPU preflight reconstructed the user text exactly for every distinct dataset, view count, question and style across 78,302 prompts. A separate check used actual image grids on the first case of every split in both styles. The question mask excludes visual markers, user-end and assistant tokens. The runtime checks that the mask has a user query, finite attention weights, the expected eight full-attention layers and half of the visual keys selected for suppression. No medical labels inform the head ordering.

## Verify q9_vgrefine_acl_v2 vg endpoints · 2026-12-16T20:32:57Z

The Qwen3.5-9B VGRefine (SFT) evaluation verified 78,302 generated responses, 56 shards and 16 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 19.49 | 12.22 | 17.00 | 40.59 | – | – |
| Derm7pt official_test_diagnosis | structured | 71.39 | 45.62 | 46.02 | 53.47 | – | – |
| Derm7pt official_test_checklist | raw | 81.23 | – | 42.89 | – | 95.98 | 50.33 |
| Derm7pt official_test_checklist | structured | 81.41 | – | 40.52 | – | 97.43 | 48.08 |
| SkinCon test_content_grouped | raw | 93.05 | – | 33.43 | – | 93.68 | 60.96 |
| SkinCon test_content_grouped | structured | 93.49 | – | 33.54 | – | 94.22 | 62.21 |
| DDI full_ood_656 | raw | 42.38 | 51.75 | 46.97 | 71.35 | – | – |
| DDI V-VI | raw | 37.20 | 45.30 | 44.23 | 60.42 | – | – |
| DDI full_ood_656 | structured | 51.98 | 60.14 | 51.31 | 77.19 | – | – |
| DDI V-VI | structured | 48.31 | 56.17 | 47.04 | 70.83 | – | – |
| Fitzpatrick17k ood_3k | raw | 66.40 | 66.40 | 71.31 | 60.80 | – | – |
| Fitzpatrick17k ood_3k | structured | 75.60 | 75.60 | 75.60 | 74.27 | – | – |
| MedThinkVQA test | raw | 8.47 | – | – | – | – | – |
| MedThinkVQA test | structured | 42.92 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 97.69 | – | 55.73 | – | 99.46 | 85.11 |
| IU-Xray test_explicit | structured | 98.02 | – | 57.44 | – | 100.00 | 86.67 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 0 | 395 | 0.00 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. Its seven explicit criteria are evaluated separately. IU-Xray includes only explicitly mentioned findings. Shared patient identities are unavailable. The adapter digest is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. The scored data remain under /225045038/CausalDDx/outputs/q9_vgrefine_acl_v2_eval/qwen3_5_9b on the server.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 132 | 39 | 0 | 276 | 209 | 0 | 77.19 | 43.09 |
| I–II | 208 | 39 | 10 | 0 | 96 | 63 | 0 | 79.59 | 39.62 |
| III–IV | 241 | 59 | 15 | 0 | 87 | 80 | 0 | 79.73 | 47.90 |
| V–VI | 207 | 34 | 14 | 0 | 93 | 66 | 0 | 70.83 | 41.51 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

This training-free adaptation estimates the top 20 of 128 attention heads by mean KL against labeled objects on 126 matched COCO128 images (two image stems have no annotation and two annotation stems have no image). The bottom half of the visual keys for the selected aggregate are suppressed only for question queries at block 16 in a second prefill. Both styles use native Transformers with the same terminal SFT adapter, all original views, greedy generation, and a 512-token cap. Unparsed answers are errors without any second decision. The terminal SFT row uses vLLM, so implementation differences can affect the comparison.

Head ranking SHA-256 is 53bba835fc54037c96ba1a3ce8b17eb15778b0a19d2d7eb996a049492b22e824. The full ranked scores are archived locally. Selected zero-based (block, head) indices are (3, 14), (19, 13), (27, 7), (19, 8), (3, 12), (27, 2), (27, 9), (31, 7), (31, 13), (23, 3), (11, 15), (11, 3), (15, 0), (15, 5), (31, 10), (3, 15), (11, 12), (31, 4), (19, 2), (11, 9).

## Check the input contracts for an engine-matched VGRefine comparison · 2026-12-16T23:11:08Z

The registered VGRefine row uses Transformers. The common SFT row uses vLLM. To quantify the contribution of that difference, the executor will repeat the attention model's 39,151 structured requests on the same adapter and Transformers backend with the intervention disabled. All 56 rank configurations, the original head digest and the SFT revision passed the input checks. This diagnostic was specified after the primary Qwen results. It follows the four core experiments and will remain outside the registered leaderboard. No checkpoint, head ranking or parameter will depend on its results.

[Protocol and replay commands](https://github.com/yuhos16/CausalDDx/blob/main/docs/ACL_POLICY.md#separating-the-vgrefine-intervention-from-inference-engine-differences). The audit keeps every original image, prompt, batch bound, token budget and order. Changes from vLLM to Transformers and from unmodified Transformers to VGRefine will be paired separately.

## Separate engine and attention differences for VGRefine · 2026-12-17T03:05:56Z

Switching the SFT evaluation from vLLM to Transformers changed 229 of 39,151 decisions. Enabling the VGRefine attention intervention under Transformers changed 269. The corresponding changes in Derm7pt balanced accuracy were +0.49 [+0.00, +1.17] and +0.85 [-0.79, +3.55] percentage points. This supplementary replay uses the selected Qwen adapter. It leaves the primary results unchanged.

Both contrasts use the first structured response, retain invalid answers as errors and match original prompt hashes. The two Transformers runs share identical case order, input lengths and batch settings. The engine contrast also includes numerical and batching differences. Switches count changes of label even when both labels are wrong. All scores are percentages. The differences are percentage points with 95% paired intervals from 10,000 draws under the main protocol.

| Set | Questions | Transformers SFT invalid | Engine switches | Attention switches |
| --- | ---: | ---: | ---: | ---: |
| Derm7pt | 395 | 0 | 4 | 3 |
| Derm7pt_findings | 2765 | 0 | 22 | 34 |
| SkinCon | 31008 | 0 | 92 | 154 |
| DDI | 656 | 0 | 20 | 13 |
| Fitzpatrick17k | 3000 | 0 | 76 | 45 |
| MedThinkVQA | 720 | 0 | 15 | 20 |
| IU-Xray | 607 | 0 | 0 | 0 |

| Set | Metric | vLLM SFT | Transformers SFT | VGRefine | Engine change | Attention change |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Accuracy | 70.89 | 71.65 | 71.39 | +0.76 [+0.00, +1.77] | -0.25 [-1.01, +0.51] |
| Derm7pt | Balanced accuracy | 44.28 | 44.77 | 45.62 | +0.49 [+0.00, +1.17] | +0.85 [-0.79, +3.55] |
| Derm7pt | Macro F1 | 44.54 | 45.45 | 46.02 | +0.91 [+0.11, +2.06] | +0.57 [-0.78, +2.93] |
| Derm7pt | Melanoma recall | 53.47 | 55.45 | 53.47 | +1.98 [+0.00, +4.95] | -1.98 [-4.95, +0.00] |
| Derm7pt_findings | Positive F1 | 47.87 | 47.14 | 48.08 | -0.73 [-1.94, +0.40] | +0.94 [-0.43, +2.36] |
| Derm7pt_findings | Negative specificity | 97.53 | 97.58 | 97.43 | +0.05 [-0.19, +0.29] | -0.15 [-0.48, +0.15] |
| SkinCon | Positive F1 | 62.30 | 62.50 | 62.21 | +0.20 [-0.09, +0.49] | -0.28 [-0.66, +0.09] |
| SkinCon | Negative specificity | 94.42 | 94.41 | 94.22 | -0.01 [-0.07, +0.04] | -0.20 [-0.27, -0.12] |
| DDI | Accuracy | 50.91 | 51.52 | 51.98 | +0.61 [-0.76, +1.98] | +0.46 [-0.61, +1.52] |
| DDI | Balanced accuracy | 59.23 | 59.83 | 60.14 | +0.60 [-0.90, +2.13] | +0.31 [-1.01, +1.62] |
| DDI | Malignant recall | 76.61 | 77.19 | 77.19 | +0.58 [-1.96, +3.18] | +0.00 [-2.35, +2.31] |
| Fitzpatrick17k | Accuracy | 74.77 | 75.23 | 75.60 | +0.47 [-0.10, +1.03] | +0.37 [-0.07, +0.80] |
| Fitzpatrick17k | Balanced accuracy | 74.77 | 75.23 | 75.60 | +0.47 [-0.10, +1.03] | +0.37 [-0.07, +0.80] |
| Fitzpatrick17k | Malignant recall | 73.07 | 73.80 | 74.27 | +0.73 [-0.07, +1.57] | +0.47 [-0.13, +1.08] |
| MedThinkVQA | Accuracy | 42.64 | 42.78 | 42.92 | +0.14 [-0.42, +0.83] | +0.14 [-0.83, +1.11] |
| IU-Xray | Positive F1 | 86.67 | 86.67 | 86.67 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| IU-Xray | Negative specificity | 100.00 | 100.00 | 100.00 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| SkinCon_seen | Positive F1 | 64.52 | 64.69 | 64.48 | +0.17 [-0.12, +0.46] | -0.21 [-0.57, +0.16] |
| SkinCon_seen | Negative specificity | 93.42 | 93.41 | 93.22 | -0.01 [-0.07, +0.06] | -0.19 [-0.27, -0.11] |
| SkinCon_unseen | Positive F1 | 30.95 | 31.82 | 31.52 | +0.87 [-0.92, +2.84] | -0.30 [-2.31, +1.87] |
| SkinCon_unseen | Negative specificity | 98.06 | 98.04 | 97.82 | -0.02 [-0.13, +0.10] | -0.22 [-0.38, -0.08] |
| DDI-V-VI | Accuracy | 46.86 | 47.83 | 48.31 | +0.97 [-1.45, +3.86] | +0.48 [-1.45, +2.42] |
| DDI-V-VI | Balanced accuracy | 55.23 | 55.13 | 56.17 | -0.10 [-3.02, +2.24] | +1.04 [-0.94, +3.75] |
| DDI-V-VI | Malignant recall | 70.83 | 68.75 | 70.83 | -2.08 [-7.14, +0.00] | +2.08 [+0.00, +6.98] |

The local report is /225045038/CausalDDx/outputs/acl_audits/vg_control/summary.json with SHA-256 f2506675e08189530dde96600c382c545acc9691b2d24f77f92ce2bfdc7bbe78. It includes the raw aggregate hashes and both paired analyses. This control was designed after the original comparisons. No extra clinical data entered training.
