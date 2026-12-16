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

## q9_film_acl_v1 step=200 elapsed=0.048h · 2026-12-16T06:27:46Z

The frozen qwen3_5_9b decoder crossed the present/absent boundary on 74.47% of initially correct **training** queries during steps 1–200. The guide loss averaged 0.6356 and the spatial gate averaged 0.0782. These are training diagnostics. The independent test gate is separate.

The editor has 15,757,314 trainable parameters. Global batch size is 48 on eight ZeRO-2 ranks. All exported files and eight RNG and optimizer partitions are present. The guard covers 70 hours. Peak memory on rank zero reached 27.00 GiB. The checkpoint records 172.2 seconds since worker initialization.

| Objective or diagnostic | Mean |
| --- | ---: |
| total | 0.954524 |
| pam | 0.219191 |
| cf | 0.056369 |
| llm | 0.635595 |
| proto | 1.001984 |
| sparse | 0.187576 |
| inv | 0.083926 |
| cyc | 0.266559 |
| gate | 0.078155 |
| gain | 1.138801 |
| shift | 3.864012 |

Verified local step 200 at `/225045038/CausalDDx/checkpoints/q9_film_acl_v1/step_0000200`.

## q9_film_acl_v1 step=400 elapsed=0.088h · 2026-12-16T06:29:58Z

The frozen qwen3_5_9b decoder crossed the present/absent boundary on 99.65% of initially correct **training** queries during steps 201–400. The guide loss averaged 0.0235 and the spatial gate averaged 0.0339. These are training diagnostics. The independent test gate is separate.

The editor has 15,757,314 trainable parameters. Global batch size is 48 on eight ZeRO-2 ranks. All exported files and eight RNG and optimizer partitions are present. The guard covers 70 hours. Peak memory on rank zero reached 27.00 GiB. The checkpoint records 315.2 seconds since worker initialization.

| Objective or diagnostic | Mean |
| --- | ---: |
| total | 0.318139 |
| pam | 0.214225 |
| cf | 0.056374 |
| llm | 0.023550 |
| proto | 0.988029 |
| sparse | 0.131271 |
| inv | 0.076165 |
| cyc | 0.070353 |
| gate | 0.033853 |
| gain | 1.124975 |
| shift | 10.500711 |

Verified local step 400 at `/225045038/CausalDDx/checkpoints/q9_film_acl_v1/step_0000400`.

## q9_film_acl_v1 step=600 elapsed=0.127h · 2026-12-16T06:32:20Z

The frozen qwen3_5_9b decoder crossed the present/absent boundary on 99.94% of initially correct **training** queries during steps 401–600. The guide loss averaged 0.0039 and the spatial gate averaged 0.0370. These are training diagnostics. The independent test gate is separate.

The editor has 15,757,314 trainable parameters. Global batch size is 48 on eight ZeRO-2 ranks. All exported files and eight RNG and optimizer partitions are present. The guard covers 70 hours. Peak memory on rank zero reached 27.00 GiB. The checkpoint records 457.5 seconds since worker initialization.

| Objective or diagnostic | Mean |
| --- | ---: |
| total | 0.292833 |
| pam | 0.210275 |
| cf | 0.055899 |
| llm | 0.003934 |
| proto | 0.987986 |
| sparse | 0.111979 |
| inv | 0.076022 |
| cyc | 0.023566 |
| gate | 0.037037 |
| gain | 1.126244 |
| shift | 13.195867 |

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_film_acl_v1/step_0000600`.

## q9_film_acl_v1 step=800 elapsed=0.167h · 2026-12-16T06:34:44Z

The frozen qwen3_5_9b decoder crossed the present/absent boundary on 99.94% of initially correct **training** queries during steps 601–800. The guide loss averaged 0.0015 and the spatial gate averaged 0.0396. These are training diagnostics. The independent test gate is separate.

The editor has 15,757,314 trainable parameters. Global batch size is 48 on eight ZeRO-2 ranks. All exported files and eight RNG and optimizer partitions are present. The guard covers 70 hours. Peak memory on rank zero reached 27.00 GiB. The checkpoint records 600.5 seconds since worker initialization.

| Objective or diagnostic | Mean |
| --- | ---: |
| total | 0.286078 |
| pam | 0.202951 |
| cf | 0.056954 |
| llm | 0.001500 |
| proto | 0.986234 |
| sparse | 0.094109 |
| inv | 0.076568 |
| cyc | 0.014499 |
| gate | 0.039568 |
| gain | 1.125766 |
| shift | 14.466628 |

Verified local step 800 at `/225045038/CausalDDx/checkpoints/q9_film_acl_v1/step_0000800`.

## q9_film_acl_v1 step=1000 elapsed=0.206h · 2026-12-16T06:37:12Z

The frozen qwen3_5_9b decoder crossed the present/absent boundary on 99.97% of initially correct **training** queries during steps 801–1000. The guide loss averaged 0.0006 and the spatial gate averaged 0.0416. These are training diagnostics. The independent test gate is separate.

The editor has 15,757,314 trainable parameters. Global batch size is 48 on eight ZeRO-2 ranks. All exported files and eight RNG and optimizer partitions are present. The guard covers 70 hours. Peak memory on rank zero reached 27.00 GiB. The checkpoint records 742.8 seconds since worker initialization.

| Objective or diagnostic | Mean |
| --- | ---: |
| total | 0.282178 |
| pam | 0.199871 |
| cf | 0.055412 |
| llm | 0.000569 |
| proto | 0.986299 |
| sparse | 0.082286 |
| inv | 0.076934 |
| cyc | 0.009409 |
| gate | 0.041601 |
| gain | 1.125615 |
| shift | 15.381900 |

The final editor is frozen. Independent probe and decoder audits follow on the locked splits.

Verified local step 1000 at `/225045038/CausalDDx/checkpoints/q9_film_acl_v1/step_0001000`.

## Validation exposes a same-direction decoder shortcut · 2026-12-16T06:40:25Z

The frozen validation probes show 98.55% seen flips and 96.84% co-occurring preservation on SkinCon, and 98.57% flips with 98.47% preservation on Derm7pt. Novel SkinCon queries flip 17.06% with positive matched margins. However the Derm7pt decoder flips on 738 of 739 originally correct target queries and 739 of 739 cyclic same-direction controls. This fails to establish concept specificity in the actual decoder. No official test results have been used for selection.

A second editor fit will add direct same-image, same-direction wrong-concept supervision. Match unrelated decoder scores to the clean scores while optimizing target crossings. The separate probes and their thresholds remain frozen. The inference-only gallery will remove projections onto training axes to reduce collateral edits on observed peers. Keep v1 as the fixed comparison.


Verified local step 1000 at `/225045038/CausalDDx/checkpoints/q9_film_acl_v1/step_0001000`.
