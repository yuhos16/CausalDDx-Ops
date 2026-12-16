# TASK-004 · Start q9_film_acl_v1 with frozen independent probe banks

## Start q9_film_acl_v1 with frozen independent probe banks · 2026-12-16T06:22:47Z

The executor completed all five official zero-shot evaluations. The fixed probe banks cover 38 seen and 10 withheld SkinCon names and all seven Derm7pt criteria. The executor verified the independent coefficients and the combined training manifest before launching the eight-rank editor fit.

| Set | Training | Validation | Frozen probe SHA-256 |
| --- | ---: | ---: | --- |
| SkinCon | 1968 | 323 | c1e10e7fdaf4d4107c87482a7cfa4ad5f82f984a2bc7e05ccfc57b5156d56efa |
| Derm7pt | 341 | 182 | dd45c73b97830b94670f79e2ba8a2a4d272ed4a52c7cc9a6d6d5d8102343ffd6 |

The editor uses paired examples from retained training IDs, including explicitly labeled IU-Xray findings. Its smooth support directions were fitted from training annotations with no access to the evaluation classifiers. The held-out columns are excluded. The direction magnitudes for SkinCon, Derm7pt and IU-Xray are 5.5, 5.5, 3.0 training margin units. Calibration used seen validation cases. The operator conditions spatial FiLM layers on frozen text embeddings and direction, and uses a learned patch gate and centered residual. The decoder remains frozen. Opposite-polarity feature pull and actual log-odds supervision use the same unpadded image tokens. The sparse penalty begins after step 300 and reaches 0.015 at 500. See the [training protocol](https://github.com/yuhos16/CausalDDx/blob/main/docs/ACL_STAGE1.md).

The independent probe is a diagnostic of pooled feature motion. The frozen language model receives the actual edits and its log-odds crossings will be reported separately. No test decisions select checkpoints.

## TypeError at step 3 saving duplicate 'lr' keyword · 2026-12-16T06:24:06Z

The first three training updates finished. At the first save, the configured learning rate and scheduled learning rate collided. No adapter or operator snapshot was committed. All eight ranks stopped. Restart from the same seed with distinct fields.

Qwen3.5-9B, eight RTX 4090 GPUs, BF16 ZeRO-2, microbatch 6. Complete rank-zero traceback follows.

```text
[rank0]: Traceback (most recent call last):
[rank0]:   File "/225045038/CausalDDx/scripts/train_film.py", line 200, in <module>
[rank0]:     main(p.parse_args())
[rank0]:   File "/225045038/CausalDDx/scripts/train_film.py", line 180, in main
[rank0]:     save(engine, dest, dict(**identity, **log), is_best=step == args.steps)
[rank0]:                        ^^^^^^^^^^^^^^^^^^^^^^^
[rank0]: TypeError: dict() got multiple values for keyword argument 'lr'
```

## Step 3 checkpoint verified after the learning-rate fix · 2026-12-16T06:25:38Z

The save collision has been fixed in 88eac3c. The restarted fit wrote a verified step 3 snapshot with distinct base and scheduled learning rates. The independent loader reopened the deployed FiLM file and all eight optimizer and RNG shards are present. The earlier interrupted log stays local.


Verified local step 3 at `/225045038/CausalDDx/checkpoints/q9_film_acl_v1/step_0000003`.
