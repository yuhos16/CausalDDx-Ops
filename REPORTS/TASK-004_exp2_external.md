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
