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
