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
