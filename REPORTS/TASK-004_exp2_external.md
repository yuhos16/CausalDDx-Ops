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
