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

## q9_film_acl_v1 val independent probe gate passed · 2026-12-16T06:42:45Z

The independent val audit of Qwen3.5-9B covers 16,778 edits. The seen flip rates are 98.55% on SkinCon and 98.57% on Derm7pt. Held-out SkinCon flip is 17.06%. The independent probe gate passed. This is a validation diagnostic.

### Independent probe results

| Subset | Flip % (n/N) | Erase % | Inject % | All peers preserved % | Positive peers preserved % | Positive peers on success % | Probe BAcc % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SkinCon seen | 98.55 (11,399/11,567) | 99.67 | 98.49 | 98.78 | 96.84 | 96.70 | 67.56 |
| SkinCon unseen | 17.06 (532/3,119) | 73.08 | 16.11 | 97.05 | 89.02 | 88.46 | 77.85 |
| Derm7pt seen | 98.57 (965/979) | 100.00 | 98.26 | 99.22 | 98.47 | 98.56 | 66.16 |

Flips require an initially correct readout. Positive peers are annotated co-occurring findings. The diagnostic BAcc is the average over findings with both classes represented. The trained editor never reads the diagnostic coefficients. Training and diagnostic readouts use the same eligible seen labels and the same representation, so crossing this gate cannot by itself demonstrate causal diagnostic validity.

### Same-direction controls

| Subset | Direction | Eligible | Target % | Other % | Difference pp [95% CI] |
| --- | ---: | ---: | ---: | ---: | ---: |
| SkinCon seen | erase | 604 | 99.67 | 2.09 | 97.57 [96.51, 98.55] |
| SkinCon seen | inject | 10961 | 98.49 | 0.66 | 97.82 [97.53, 98.10] |
| SkinCon unseen | erase | 52 | 73.08 | 21.19 | 51.89 [38.98, 64.01] |
| SkinCon unseen | inject | 3067 | 16.11 | 3.18 | 12.93 [11.57, 14.36] |
| SkinCon unseen vs unseen | erase | 29 | 75.86 | 60.34 | 15.52 [0.00, 32.61] |
| SkinCon unseen vs unseen | inject | 3067 | 16.11 | 2.59 | 13.51 [12.20, 14.90] |
| Derm7pt seen | erase | 164 | 100.00 | 1.22 | 98.78 [96.82, 100.00] |
| Derm7pt seen | inject | 802 | 98.25 | 0.59 | 97.66 [96.21, 98.87] |

The control averages over every other finding with matching direction, with equal weight per target. The last restriction for unseen transfer uses other withheld names as alternatives. Intervals resample content groups or official paired cases 10,000 times. The ten unseen directions use inference-time retrieval from unlabeled training images with frozen present/absent log odds, temperature 0.5 and relative gain 1.0. No withheld training label enters the editor.

### Actual decoder crossings

| Subset | Edit | Flip % (n/N) | Erase % | Inject % | Mean requested log-odds change | Moved in direction % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| SkinCon seen | target | 100.00 (7,164/7,164) | 100.00 | 100.00 | 16.226 | 100.00 |
| SkinCon seen | cyclic_control | 99.75 (7,146/7,164) | 98.76 | 99.87 | 14.966 | 99.86 |
| SkinCon unseen | target | 98.68 (2,162/2,191) | 88.46 | 99.05 | 11.320 | 99.13 |
| SkinCon unseen | cyclic_control | 100.00 (2,191/2,191) | 100.00 | 100.00 | 14.871 | 100.00 |
| Derm7pt seen | target | 99.86 (738/739) | 100.00 | 99.77 | 15.741 | 100.00 |
| Derm7pt seen | cyclic_control | 100.00 (739/739) | 100.00 | 100.00 | 15.283 | 100.00 |

The cyclic control edits the next name in a fixed order with the same sign, then asks about the original target. Comparable control rates indicate that the decoder may be responding to direction alone. These binary decisions are distinct from subsequent diagnosis generation.

### Per-concept transfer

| SkinCon withheld | Flip % (n/N) | Erase % (n/N) | Inject % (n/N) | Positive peers preserved % | BAcc % |
| --- | ---: | ---: | ---: | ---: | ---: |
| Atrophy | 4.81 (15/312) | 0.00 (0/2) | 4.84 (15/310) | 86.43 | 98.29 |
| Bulla | 21.70 (69/318) | 100.00 (4/4) | 20.70 (65/314) | 93.39 | 78.25 |
| Exudate | 17.20 (54/314) | 81.82 (9/11) | 14.85 (45/303) | 88.68 | 85.85 |
| Fissure | 9.78 (31/317) | 100.00 (1/1) | 9.49 (30/316) | 91.13 | 74.22 |
| Pustule | 18.45 (57/309) | 75.00 (3/4) | 17.70 (54/305) | 83.58 | 68.72 |
| Scar | 30.33 (91/300) | 83.33 (5/6) | 29.25 (86/294) | 88.71 | 72.27 |
| Telangiectasia | 18.24 (56/307) | 62.50 (5/8) | 17.06 (51/299) | 93.45 | 76.95 |
| Ulcer | 20.58 (64/311) | 58.33 (7/12) | 19.06 (57/299) | 90.37 | 88.54 |
| Umbilicated | 13.02 (41/315) | 100.00 (2/2) | 12.46 (39/313) | 84.70 | 66.04 |
| Vesicle | 17.09 (54/316) | 100.00 (2/2) | 16.56 (52/314) | 89.84 | 69.37 |

Local summary SHA-256 is b256a68ecaa87c065d95421e80d75b9624cce28aa581e62a960732a4cb335833. The controller receives only aggregate scores.

Verified local step 1000 at `/225045038/CausalDDx/checkpoints/q9_film_acl_v1/step_0001000`.

## Start q9_film_acl_v2 with frozen independent probe banks · 2026-12-16T06:43:22Z

The executor completed all five official zero-shot evaluations. The fixed probe banks cover 38 seen and 10 withheld SkinCon names and all seven Derm7pt criteria. The executor verified the independent coefficients and the combined training manifest before launching the eight-rank editor fit.

| Set | Training | Validation | Frozen probe SHA-256 |
| --- | ---: | ---: | --- |
| SkinCon | 1968 | 323 | c1e10e7fdaf4d4107c87482a7cfa4ad5f82f984a2bc7e05ccfc57b5156d56efa |
| Derm7pt | 341 | 182 | dd45c73b97830b94670f79e2ba8a2a4d272ed4a52c7cc9a6d6d5d8102343ffd6 |

The editor uses paired examples from retained training IDs, including explicitly labeled IU-Xray findings. Its smooth support directions were fitted from training annotations with no access to the evaluation classifiers. The held-out columns are excluded. The direction magnitudes for SkinCon, Derm7pt and IU-Xray are 5.5, 5.5, 3.0 training margin units. Calibration used seen validation cases. The operator conditions spatial FiLM layers on frozen text embeddings and direction, and uses a learned patch gate and centered residual. The decoder remains frozen. Opposite-polarity feature pull and actual log-odds supervision use the same unpadded image tokens. The sparse penalty begins after step 300 and reaches 0.015 at 500. See the [training protocol](https://github.com/yuhos16/CausalDDx/blob/main/docs/ACL_STAGE1.md).

The independent probe is a diagnostic of pooled feature motion. The frozen language model receives the actual edits and its log-odds crossings will be reported separately. No test decisions select checkpoints.

## Lock control loss and the unseen retrieval protocol before test · 2026-12-16T06:46:06Z

Version 2 pairs the targeted edit with another concept in the same domain and same direction on the same image. The same frozen prompt supervises both. The added loss is 0.8 times the sum of smooth L1 drift of control log odds from baseline and half the signed softplus ranking loss at margin 0.5. Eight GPUs have flushed the first checkpoint. Each of four cohort settings passed 259 tests.

The new retrieval step removes contributions to the 38 seen training scores. On the first frozen gallery we compared strengths 1, 1.5, 2, 2.5 and 3 on pooled validation representations. We fixed gain 2 by maximizing the weaker of the erasure and injection margins over other unseen edits of equal norm. Estimated margins were +25.86 pp and +30.22 pp. This validation choice is a global calibration, so only the actual independent test measurements will count as evidence. We will report matched controls against other unseen concepts separately from comparisons with all alternatives. The editor receives no held-out labels or diagnostic probe weights.


Verified local step 3 at `/225045038/CausalDDx/checkpoints/q9_film_acl_v2/step_0000003`.

## q9_film_acl_v2 step=200 elapsed=0.074h · 2026-12-16T06:47:51Z

The frozen qwen3_5_9b decoder crossed the present/absent boundary on 19.81% of initially correct **training** queries during steps 1–200. The guide loss averaged 1.4004 and the spatial gate averaged 0.2901. These are training diagnostics. The independent test gate is separate.

The editor has 15,757,314 trainable parameters. Global batch size is 48 on eight ZeRO-2 ranks. All exported files and eight RNG and optimizer partitions are present. The guard covers 70 hours. Peak memory on rank zero reached 35.98 GiB. The checkpoint records 266.0 seconds since worker initialization.

| Objective or diagnostic | Mean |
| --- | ---: |
| total | 2.192897 |
| pam | 0.216456 |
| cf | 0.055302 |
| llm | 1.400417 |
| proto | 1.007243 |
| sparse | 0.115856 |
| inv | 0.086396 |
| cyc | 0.079026 |
| gate | 0.290086 |
| gain | 1.146375 |
| shift | 0.603164 |
| rank_loss | 0.879620 |
| control_loss | 0.176804 |
| control_flip_eligible | 0.087212 |

Verified local step 200 at `/225045038/CausalDDx/checkpoints/q9_film_acl_v2/step_0000200`.

## q9_film_acl_v2 step=400 elapsed=0.140h · 2026-12-16T06:51:50Z

The frozen qwen3_5_9b decoder crossed the present/absent boundary on 77.48% of initially correct **training** queries during steps 201–400. The guide loss averaged 0.5636 and the spatial gate averaged 0.1824. These are training diagnostics. The independent test gate is separate.

The editor has 15,757,314 trainable parameters. Global batch size is 48 on eight ZeRO-2 ranks. All exported files and eight RNG and optimizer partitions are present. The guard covers 70 hours. Peak memory on rank zero reached 35.98 GiB. The checkpoint records 505.4 seconds since worker initialization.

| Objective or diagnostic | Mean |
| --- | ---: |
| total | 1.216355 |
| pam | 0.200751 |
| cf | 0.054337 |
| llm | 0.563555 |
| proto | 0.997856 |
| sparse | 0.181020 |
| inv | 0.080949 |
| cyc | 0.137067 |
| gate | 0.182400 |
| gain | 1.137946 |
| shift | 2.741647 |
| rank_loss | 0.376284 |
| control_loss | 0.258651 |
| control_flip_eligible | 0.155134 |

Verified local step 400 at `/225045038/CausalDDx/checkpoints/q9_film_acl_v2/step_0000400`.

## q9_film_acl_v2 step=600 elapsed=0.207h · 2026-12-16T06:55:50Z

The frozen qwen3_5_9b decoder crossed the present/absent boundary on 98.47% of initially correct **training** queries during steps 401–600. The guide loss averaged 0.1157 and the spatial gate averaged 0.1458. These are training diagnostics. The independent test gate is separate.

The editor has 15,757,314 trainable parameters. Global batch size is 48 on eight ZeRO-2 ranks. All exported files and eight RNG and optimizer partitions are present. The guard covers 70 hours. Peak memory on rank zero reached 35.98 GiB. The checkpoint records 744.9 seconds since worker initialization.

| Objective or diagnostic | Mean |
| --- | ---: |
| total | 0.593676 |
| pam | 0.196007 |
| cf | 0.057858 |
| llm | 0.115656 |
| proto | 0.985802 |
| sparse | 0.218768 |
| inv | 0.073845 |
| cyc | 0.122151 |
| gate | 0.145850 |
| gain | 1.117255 |
| shift | 4.792709 |
| rank_loss | 0.075835 |
| control_loss | 0.192605 |
| control_flip_eligible | 0.122479 |

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_film_acl_v2/step_0000600`.

## q9_film_acl_v2 step=800 elapsed=0.273h · 2026-12-16T06:59:53Z

The frozen qwen3_5_9b decoder crossed the present/absent boundary on 99.68% of initially correct **training** queries during steps 601–800. The guide loss averaged 0.0363 and the spatial gate averaged 0.1392. These are training diagnostics. The independent test gate is separate.

The editor has 15,757,314 trainable parameters. Global batch size is 48 on eight ZeRO-2 ranks. All exported files and eight RNG and optimizer partitions are present. The guard covers 70 hours. Peak memory on rank zero reached 35.98 GiB. The checkpoint records 984.1 seconds since worker initialization.

| Objective or diagnostic | Mean |
| --- | ---: |
| total | 0.422531 |
| pam | 0.189026 |
| cf | 0.059047 |
| llm | 0.036259 |
| proto | 0.983509 |
| sparse | 0.238187 |
| inv | 0.073896 |
| cyc | 0.113488 |
| gate | 0.139188 |
| gain | 1.117203 |
| shift | 5.859460 |
| rank_loss | 0.023638 |
| control_loss | 0.108298 |
| control_flip_eligible | 0.073998 |

The final editor is frozen. Independent probe and decoder audits follow on the locked splits.

Verified local step 800 at `/225045038/CausalDDx/checkpoints/q9_film_acl_v2/step_0000800`.

## q9_film_acl_v2 val independent probe gate passed · 2026-12-16T07:03:50Z

The independent val audit of Qwen3.5-9B covers 16,778 edits. The seen flip rates are 98.51% on SkinCon and 98.57% on Derm7pt. Held-out SkinCon flip is 42.51%. The independent probe gate passed. This is a validation diagnostic.

### Independent probe results

| Subset | Flip % (n/N) | Erase % | Inject % | All peers preserved % | Positive peers preserved % | Positive peers on success % | Probe BAcc % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SkinCon seen | 98.51 (11,395/11,567) | 99.67 | 98.45 | 98.83 | 96.95 | 96.82 | 67.56 |
| SkinCon unseen | 42.51 (1,326/3,119) | 90.38 | 41.70 | 98.20 | 95.92 | 95.35 | 77.85 |
| Derm7pt seen | 98.57 (965/979) | 100.00 | 98.26 | 99.20 | 98.47 | 98.56 | 66.16 |

Flips require an initially correct readout. Positive peers are annotated co-occurring findings. The diagnostic BAcc is the average over findings with both classes represented. The trained editor never reads the diagnostic coefficients. Training and diagnostic readouts use the same eligible seen labels and the same representation, so crossing this gate cannot by itself demonstrate causal diagnostic validity.

### Same-direction controls

| Subset | Direction | Eligible | Target % | Other % | Difference pp [95% CI] |
| --- | ---: | ---: | ---: | ---: | ---: |
| SkinCon seen | erase | 604 | 99.67 | 1.22 | 98.45 [97.57, 99.24] |
| SkinCon seen | inject | 10961 | 98.45 | 0.34 | 98.11 [97.80, 98.40] |
| SkinCon unseen | erase | 52 | 90.38 | 21.19 | 69.20 [59.18, 79.03] |
| SkinCon unseen | inject | 3067 | 41.70 | 3.56 | 38.14 [36.14, 40.14] |
| SkinCon unseen vs unseen | erase | 29 | 89.66 | 60.34 | 29.31 [11.90, 46.15] |
| SkinCon unseen vs unseen | inject | 3067 | 41.70 | 5.21 | 36.49 [34.63, 38.38] |
| Derm7pt seen | erase | 164 | 100.00 | 1.22 | 98.78 [96.82, 100.00] |
| Derm7pt seen | inject | 802 | 98.25 | 0.59 | 97.66 [96.21, 98.87] |

The control averages over every other finding with matching direction, with equal weight per target. The last restriction for unseen transfer uses other withheld names as alternatives. Intervals resample content groups or official paired cases 10,000 times. The ten unseen directions use inference-time retrieval from unlabeled training images with frozen present/absent log odds, temperature 0.5 and relative gain 2.0 and training-score projection True. No withheld training label enters the editor.

### Actual decoder crossings

| Subset | Edit | Flip % (n/N) | Erase % | Inject % | Mean requested log-odds change | Moved in direction % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| SkinCon seen | target | 99.51 (7,129/7,164) | 98.63 | 99.62 | 4.987 | 99.94 |
| SkinCon seen | cyclic_control | 23.88 (1,711/7,164) | 5.71 | 26.18 | 0.310 | 61.90 |
| SkinCon unseen | target | 97.08 (2,127/2,191) | 17.95 | 100.00 | 2.924 | 99.63 |
| SkinCon unseen | cyclic_control | 35.78 (784/2,191) | 10.26 | 36.73 | 0.521 | 67.59 |
| Derm7pt seen | target | 99.73 (737/739) | 99.67 | 99.77 | 6.579 | 100.00 |
| Derm7pt seen | cyclic_control | 2.98 (22/739) | 1.96 | 3.70 | 0.043 | 45.68 |

The cyclic control edits the next name in a fixed order with the same sign, then asks about the original target. Comparable control rates indicate that the decoder may be responding to direction alone. These binary decisions are distinct from subsequent diagnosis generation.

### Per-concept transfer

| SkinCon withheld | Flip % (n/N) | Erase % (n/N) | Inject % (n/N) | Positive peers preserved % | BAcc % |
| --- | ---: | ---: | ---: | ---: | ---: |
| Atrophy | 0.32 (1/312) | 0.00 (0/2) | 0.32 (1/310) | 96.14 | 98.29 |
| Bulla | 64.15 (204/318) | 100.00 (4/4) | 63.69 (200/314) | 96.75 | 78.25 |
| Exudate | 13.06 (41/314) | 81.82 (9/11) | 10.56 (32/303) | 95.56 | 85.85 |
| Fissure | 32.49 (103/317) | 100.00 (1/1) | 32.28 (102/316) | 96.14 | 74.22 |
| Pustule | 63.11 (195/309) | 100.00 (4/4) | 62.62 (191/305) | 94.74 | 68.72 |
| Scar | 64.00 (192/300) | 100.00 (6/6) | 63.27 (186/294) | 97.05 | 72.27 |
| Telangiectasia | 45.28 (139/307) | 100.00 (8/8) | 43.81 (131/299) | 97.04 | 76.95 |
| Ulcer | 37.62 (117/311) | 91.67 (11/12) | 35.45 (106/299) | 95.98 | 88.54 |
| Umbilicated | 42.22 (133/315) | 100.00 (2/2) | 41.85 (131/313) | 95.07 | 66.04 |
| Vesicle | 63.61 (201/316) | 100.00 (2/2) | 63.38 (199/314) | 94.76 | 69.37 |

Local summary SHA-256 is 3fc1d8e91743ca7b57261414db0aa8b6868ccc995375a8251c3509d5e6c18e82. The controller receives only aggregate scores.

Verified local step 800 at `/225045038/CausalDDx/checkpoints/q9_film_acl_v2/step_0000800`.

## Qwen3.5-9B passes the independent official test probe gate · 2026-12-16T07:05:45Z

The locked Qwen3.5-9B editor passed the specified independent gate on all 646 SkinCon and 395 Derm7pt test cases. The extra frozen-decoder audit is still processing the 31,008 SkinCon queries. Its results and the three leaderboard rows will follow immediately.

| Set | Target flip % | Non-target preservation % | Co-occurrence preservation % | Probe BAcc % |
| --- | ---: | ---: | ---: | ---: |
| SkinCon 38 seen | 98.69 (22,836/23,139) | 98.81 | 97.16 | 64.64 |
| SkinCon 10 held out | 43.09 (2,677/6,213) | 98.18 | 96.07 | 70.25 |
| Derm7pt 7 seen | 98.84 (2,134/2,159) | 98.98 | 98.24 | 68.63 |

Against the other nine held-out names alone, the unseen erasure difference is +14.06 pp (95% CI +1.67 to +30.26) and injection is +37.32 pp (+36.05 to +38.61). Against all alternatives, the margins are +62.18 pp and +38.92 pp. The reference weights and audit readouts were frozen before the test. Held-out directions come from unlabeled image retrieval, with one global gain selected on validation. Diagnostic accuracy is modest. Feature flips are not a clinical diagnosis endpoint.


Verified local step 800 at `/225045038/CausalDDx/checkpoints/q9_film_acl_v2/step_0000800`.

## q9_film_acl_v2 test independent probe gate passed · 2026-12-16T07:10:47Z

The independent test audit of Qwen3.5-9B covers 33,773 edits. The seen flip rates are 98.69% on SkinCon and 98.84% on Derm7pt. Held-out SkinCon flip is 43.09%. The independent probe gate passed. The evaluation uses the complete official test sets.

### Independent probe results

| Subset | Flip % (n/N) | Erase % | Inject % | All peers preserved % | Positive peers preserved % | Positive peers on success % | Probe BAcc % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SkinCon seen | 98.69 (22,836/23,139) | 100.00 | 98.62 | 98.81 | 97.16 | 97.07 | 64.64 |
| SkinCon unseen | 43.09 (2,677/6,213) | 79.01 | 42.61 | 98.18 | 96.07 | 95.80 | 70.25 |
| Derm7pt seen | 98.84 (2,134/2,159) | 100.00 | 98.59 | 98.98 | 98.24 | 98.08 | 68.63 |

Flips require an initially correct readout. Positive peers are annotated co-occurring findings. The diagnostic BAcc is the average over findings with both classes represented. The trained editor never reads the diagnostic coefficients. Training and diagnostic readouts use the same eligible seen labels and the same representation, so crossing this gate cannot by itself demonstrate causal diagnostic validity.

### Same-direction controls

| Subset | Direction | Eligible | Target % | Other % | Difference pp [95% CI] |
| --- | ---: | ---: | ---: | ---: | ---: |
| SkinCon seen | erase | 1245 | 100.00 | 0.72 | 99.28 [98.95, 99.57] |
| SkinCon seen | inject | 21884 | 98.62 | 0.33 | 98.29 [98.09, 98.48] |
| SkinCon unseen | erase | 81 | 79.01 | 16.83 | 62.18 [51.40, 72.89] |
| SkinCon unseen | inject | 6132 | 42.61 | 3.70 | 38.92 [37.57, 40.27] |
| SkinCon unseen vs unseen | erase | 32 | 59.38 | 45.31 | 14.06 [1.67, 30.26] |
| SkinCon unseen vs unseen | inject | 6132 | 42.61 | 5.30 | 37.32 [36.05, 38.61] |
| Derm7pt seen | erase | 346 | 100.00 | 2.92 | 97.08 [95.49, 98.46] |
| Derm7pt seen | inject | 1770 | 98.59 | 0.73 | 97.86 [97.10, 98.53] |

The control averages over every other finding with matching direction, with equal weight per target. The last restriction for unseen transfer uses other withheld names as alternatives. Intervals resample content groups or official paired cases 10,000 times. The ten unseen directions use inference-time retrieval from unlabeled training images with frozen present/absent log odds, temperature 0.5 and relative gain 2.0 and training-score projection True. No withheld training label enters the editor.

### Actual decoder crossings

| Subset | Edit | Flip % (n/N) | Erase % | Inject % | Mean requested log-odds change | Moved in direction % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| SkinCon seen | target | 99.56 (14,187/14,250) | 98.78 | 99.66 | 4.957 | 99.96 |
| SkinCon seen | cyclic_control | 24.20 (3,448/14,250) | 4.83 | 26.85 | 0.311 | 61.87 |
| SkinCon unseen | target | 97.45 (4,129/4,237) | 31.21 | 100.00 | 2.941 | 99.64 |
| SkinCon unseen | cyclic_control | 36.58 (1,550/4,237) | 19.11 | 37.25 | 0.524 | 69.07 |
| Derm7pt seen | target | 99.94 (1,580/1,581) | 100.00 | 99.89 | 6.627 | 100.00 |
| Derm7pt seen | cyclic_control | 3.10 (49/1,581) | 1.41 | 4.24 | 0.016 | 43.91 |

The cyclic control edits the next name in a fixed order with the same sign, then asks about the original target. Comparable control rates indicate that the decoder may be responding to direction alone. These binary decisions are distinct from subsequent diagnosis generation.

### Per-concept transfer

| SkinCon withheld | Flip % (n/N) | Erase % (n/N) | Inject % (n/N) | Positive peers preserved % | BAcc % |
| --- | ---: | ---: | ---: | ---: | ---: |
| Atrophy | 0.32 (2/616) | 0.00 (0/2) | 0.33 (2/614) | 95.13 | 56.19 |
| Bulla | 64.70 (405/626) | 100.00 (6/6) | 64.35 (399/620) | 97.89 | 69.13 |
| Exudate | 9.62 (60/624) | 38.89 (7/18) | 8.75 (53/606) | 96.21 | 80.14 |
| Fissure | 32.75 (207/632) | 100.00 (5/5) | 32.22 (202/627) | 96.15 | 84.78 |
| Pustule | 65.42 (403/616) | 100.00 (11/11) | 64.79 (392/605) | 95.21 | 74.59 |
| Scar | 65.07 (395/607) | 100.00 (6/6) | 64.73 (389/601) | 95.01 | 62.37 |
| Telangiectasia | 48.38 (299/618) | 100.00 (10/10) | 47.53 (289/608) | 97.43 | 72.45 |
| Ulcer | 36.26 (223/615) | 78.95 (15/19) | 34.90 (208/596) | 96.61 | 82.15 |
| Umbilicated | 46.75 (295/631) | 100.00 (2/2) | 46.58 (293/629) | 95.14 | 60.48 |
| Vesicle | 61.78 (388/628) | 100.00 (2/2) | 61.66 (386/626) | 95.89 | 60.25 |

Local summary SHA-256 is 285ec52fe3c5a65a79beaa0c702bd3dc29e7a80d2afd04052c5ea4bf8c7143a2. The controller receives only aggregate scores.

Verified local step 800 at `/225045038/CausalDDx/checkpoints/q9_film_acl_v2/step_0000800`.

## Verify the three-panel editor figure for q9_film_acl_v2 · 2026-12-16T08:57:34Z

The vector graphic for q9_film_acl_v2 was rebuilt from the locked test audit. All 21 numeric labels match the source after one-decimal rounding. The figure and source data stay local. Reproduce with scripts/plot_acl_editor.py --family q9 --out /225045038/CausalDDx/outputs/acl_paper/fig3_qwen.

**Proposed caption.** Independent probes and decoder response to a single latent intervention. A shows target flip, retention of other probe predictions and preservation of co-occurring findings. B compares the frozen decoder on the target intervention and a same-direction intervention on the next concept in a fixed cycle. C reports paired probe flip differences against edits to other findings in the same direction. In the bottom row of C, controls are restricted to the other nine withheld names. Bars show 95% percentile intervals from 10,000 paired case or content-group resamples. Intervals smaller than the point symbol may be hidden. The probes and binary language queries measure different conditional effects. They do not establish a change in clinical diagnostic accuracy.

**Denominators.** Unrestricted erasure on held-out names succeeds on 64/81 initially correct positive predictions (79.01%). The restricted comparison includes 32 erasures with eligible alternatives, target 59.38% versus control 45.31%, difference +14.06 pp [+1.67, +30.26]. The corresponding **injection** contrast uses 6,132 decisions, difference +37.32 pp [+36.05, +38.61]. Positive and negative counts are markedly imbalanced.

The audit digest is 285ec52fe3c5a65a79beaa0c702bd3dc29e7a80d2afd04052c5ea4bf8c7143a2. The vector PDF digest is 6cba69385de8ab9f2798c5ef259b7a38a7ba687f66ed8040a791893074a22d0b.

## Start mg4_film_acl_v2 with frozen independent probe banks · 2026-12-16T21:07:47Z

The executor completed all five official zero-shot evaluations. The fixed probe banks cover 38 seen and 10 withheld SkinCon names and all seven Derm7pt criteria. The executor verified the independent coefficients and the combined training manifest before launching the eight-rank editor fit.

| Set | Training | Validation | Frozen probe SHA-256 |
| --- | ---: | ---: | --- |
| SkinCon | 1968 | 323 | deb855421fbe263935e6d8c41d62325c98bf8e2febc23ab6248bd9946a85bce8 |
| Derm7pt | 341 | 182 | f558bbb9e584f00de5d6e1478455a779269ade8f1e8c75eaef167690012292c9 |

The editor uses paired examples from retained training IDs, including explicitly labeled IU-Xray findings. Its smooth support directions were fitted from training annotations with no access to the evaluation classifiers. The held-out columns are excluded. The direction magnitudes for SkinCon, Derm7pt and IU-Xray are 5.5, 5.5, 3.0 training margin units. Calibration used seen validation cases. The operator conditions spatial FiLM layers on frozen text embeddings and direction, and uses a learned patch gate and centered residual. The decoder remains frozen. Opposite-polarity feature pull and actual log-odds supervision use the same unpadded image tokens. The sparse penalty begins after step 300 and reaches 0.015 at 500. See the [training protocol](https://github.com/yuhos16/CausalDDx/blob/main/docs/ACL_STAGE1.md).

The independent probe is a diagnostic of pooled feature motion. The frozen language model receives the actual edits and its log-odds crossings will be reported separately. No test decisions select checkpoints.

This run pairs each target edit with a different concept from the same domain in the same direction on the same image, holding the question fixed. Weight .8 multiplies smooth L1 drift from unedited log odds plus half the softplus ranking loss at margin 0.5. The purpose is to reduce nonspecific decoder crossings observed on validation. The official test split remains locked during selection.

## mg4_film_acl_v2 step=3 elapsed=0.012h · 2026-12-16T21:08:42Z

The frozen medgemma_4b decoder crossed the present/absent boundary on 2.06% of initially correct **training** queries during steps 1–3. The guide loss averaged 4.8238 and the spatial gate averaged 0.5252. These are training diagnostics. The independent test gate is separate.

The editor has 11,031,042 trainable parameters. Global batch size is 48 on eight ZeRO-2 ranks. All exported files and eight RNG and optimizer partitions are present. The guard covers 70 hours. Peak memory on rank zero reached 37.15 GiB. The checkpoint records 42.8 seconds since worker initialization.

| Objective or diagnostic | Mean |
| --- | ---: |
| total | 5.824889 |
| pam | 0.241433 |
| cf | 0.097229 |
| llm | 4.823791 |
| proto | 0.988244 |
| sparse | 0.133317 |
| inv | 0.089265 |
| cyc | 0.000050 |
| gate | 0.525186 |
| gain | 0.996284 |
| shift | 0.121528 |
| rank_loss | 1.083832 |
| control_loss | 0.306912 |
| control_flip_eligible | 0.010309 |

Verified local step 3 at `/225045038/CausalDDx/checkpoints/mg4_film_acl_v2/step_0000003`.

## mg4_film_acl_v2 step=200 elapsed=0.101h · 2026-12-16T21:14:04Z

The frozen medgemma_4b decoder crossed the present/absent boundary on 22.77% of initially correct **training** queries during steps 1–200. The guide loss averaged 3.4322 and the spatial gate averaged 0.1808. These are training diagnostics. The independent test gate is separate.

The editor has 11,031,042 trainable parameters. Global batch size is 48 on eight ZeRO-2 ranks. All exported files and eight RNG and optimizer partitions are present. The guard covers 70 hours. Peak memory on rank zero reached 37.15 GiB. The checkpoint records 364.3 seconds since worker initialization.

| Objective or diagnostic | Mean |
| --- | ---: |
| total | 4.649790 |
| pam | 0.224180 |
| cf | 0.065125 |
| llm | 3.432186 |
| proto | 0.985103 |
| sparse | 0.132959 |
| inv | 0.091401 |
| cyc | 0.093406 |
| gate | 0.180750 |
| gain | 1.083438 |
| shift | 1.954219 |
| rank_loss | 0.868675 |
| control_loss | 0.704756 |
| control_flip_eligible | 0.052274 |

Verified local step 200 at `/225045038/CausalDDx/checkpoints/mg4_film_acl_v2/step_0000200`.

## mg4_film_acl_v2 step=400 elapsed=0.192h · 2026-12-16T21:19:30Z

The frozen medgemma_4b decoder crossed the present/absent boundary on 51.85% of initially correct **training** queries during steps 201–400. The guide loss averaged 1.7844 and the spatial gate averaged 0.0698. These are training diagnostics. The independent test gate is separate.

The editor has 11,031,042 trainable parameters. Global batch size is 48 on eight ZeRO-2 ranks. All exported files and eight RNG and optimizer partitions are present. The guard covers 70 hours. Peak memory on rank zero reached 37.15 GiB. The checkpoint records 690.1 seconds since worker initialization.

| Objective or diagnostic | Mean |
| --- | ---: |
| total | 3.200875 |
| pam | 0.216557 |
| cf | 0.058693 |
| llm | 1.784427 |
| proto | 0.983758 |
| sparse | 0.137889 |
| inv | 0.090268 |
| cyc | 0.177316 |
| gate | 0.069799 |
| gain | 1.107830 |
| shift | 4.747630 |
| rank_loss | 0.561912 |
| control_loss | 1.104978 |
| control_flip_eligible | 0.081068 |

Verified local step 400 at `/225045038/CausalDDx/checkpoints/mg4_film_acl_v2/step_0000400`.

## mg4_film_acl_v2 step=600 elapsed=0.282h · 2026-12-16T21:24:56Z

The frozen medgemma_4b decoder crossed the present/absent boundary on 73.64% of initially correct **training** queries during steps 401–600. The guide loss averaged 0.8236 and the spatial gate averaged 0.0545. These are training diagnostics. The independent test gate is separate.

The editor has 11,031,042 trainable parameters. Global batch size is 48 on eight ZeRO-2 ranks. All exported files and eight RNG and optimizer partitions are present. The guard covers 70 hours. Peak memory on rank zero reached 37.15 GiB. The checkpoint records 1016.8 seconds since worker initialization.

| Objective or diagnostic | Mean |
| --- | ---: |
| total | 2.173031 |
| pam | 0.209562 |
| cf | 0.058810 |
| llm | 0.823566 |
| proto | 0.980658 |
| sparse | 0.139032 |
| inv | 0.087936 |
| cyc | 0.176630 |
| gate | 0.054516 |
| gain | 1.106087 |
| shift | 6.545651 |
| rank_loss | 0.323133 |
| control_loss | 1.143800 |
| control_flip_eligible | 0.088693 |

Verified local step 600 at `/225045038/CausalDDx/checkpoints/mg4_film_acl_v2/step_0000600`.

## mg4_film_acl_v2 step=800 elapsed=0.373h · 2026-12-16T21:30:27Z

The frozen medgemma_4b decoder crossed the present/absent boundary on 84.97% of initially correct **training** queries during steps 601–800. The guide loss averaged 0.4890 and the spatial gate averaged 0.0493. These are training diagnostics. The independent test gate is separate.

The editor has 11,031,042 trainable parameters. Global batch size is 48 on eight ZeRO-2 ranks. All exported files and eight RNG and optimizer partitions are present. The guard covers 70 hours. Peak memory on rank zero reached 37.15 GiB. The checkpoint records 1342.2 seconds since worker initialization.

| Objective or diagnostic | Mean |
| --- | ---: |
| total | 1.659183 |
| pam | 0.206783 |
| cf | 0.058721 |
| llm | 0.488965 |
| proto | 0.979647 |
| sparse | 0.139370 |
| inv | 0.089339 |
| cyc | 0.168642 |
| gate | 0.049330 |
| gain | 1.105901 |
| shift | 7.507917 |
| rank_loss | 0.218195 |
| control_loss | 0.974774 |
| control_flip_eligible | 0.074569 |

The final editor is frozen. Independent probe and decoder audits follow on the locked splits.

Verified local step 800 at `/225045038/CausalDDx/checkpoints/mg4_film_acl_v2/step_0000800`.

## mg4_film_acl_v2 val independent probe gate passed · 2026-12-16T21:35:02Z

The independent val audit of MedGemma-4B covers 16,778 edits. The seen flip rates are 99.55% on SkinCon and 99.47% on Derm7pt. Held-out SkinCon flip is 33.22%. The independent probe gate passed. This is a validation diagnostic.

### Independent probe results

| Subset | Flip % (n/N) | Erase % | Inject % | All peers preserved % | Positive peers preserved % | Positive peers on success % | Probe BAcc % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SkinCon seen | 99.55 (11,547/11,599) | 100.00 | 99.53 | 98.89 | 96.91 | 96.84 | 66.36 |
| SkinCon unseen | 33.22 (1,034/3,113) | 80.39 | 32.43 | 97.43 | 93.84 | 93.62 | 70.89 |
| Derm7pt seen | 99.47 (947/952) | 100.00 | 99.36 | 98.27 | 97.98 | 97.92 | 64.44 |

Flips require an initially correct readout. Positive peers are annotated co-occurring findings. The diagnostic BAcc is the average over findings with both classes represented. The trained editor never reads the diagnostic coefficients. Training and diagnostic readouts use the same eligible seen labels and the same representation, so crossing this gate cannot by itself demonstrate causal diagnostic validity.

### Same-direction controls

| Subset | Direction | Eligible | Target % | Other % | Difference pp [95% CI] |
| --- | ---: | ---: | ---: | ---: | ---: |
| SkinCon seen | erase | 599 | 100.00 | 1.09 | 98.91 [98.29, 99.46] |
| SkinCon seen | inject | 10998 | 99.53 | 0.38 | 99.14 [98.99, 99.28] |
| SkinCon unseen | erase | 51 | 80.39 | 20.16 | 60.23 [49.48, 70.49] |
| SkinCon unseen | inject | 3062 | 32.43 | 3.51 | 28.92 [27.29, 30.59] |
| SkinCon unseen vs unseen | erase | 25 | 88.00 | 60.00 | 28.00 [10.00, 46.15] |
| SkinCon unseen vs unseen | inject | 3062 | 32.43 | 7.13 | 25.30 [23.90, 26.76] |
| Derm7pt seen | erase | 161 | 100.00 | 2.43 | 97.57 [95.16, 99.38] |
| Derm7pt seen | inject | 778 | 99.36 | 1.74 | 97.62 [96.65, 98.52] |

The control averages over every other finding with matching direction, with equal weight per target. The last restriction for unseen transfer uses other withheld names as alternatives. Intervals resample content groups or official paired cases 10,000 times. The ten unseen directions use inference-time retrieval from unlabeled training images with frozen present/absent log odds, temperature 0.5 and relative gain 2.0 and training-score projection True. No withheld training label enters the editor.

### Actual decoder crossings

| Subset | Edit | Flip % (n/N) | Erase % | Inject % | Mean requested log-odds change | Moved in direction % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| SkinCon seen | target | 78.42 (6,246/7,965) | 70.02 | 79.10 | 6.454 | 96.57 |
| SkinCon seen | cyclic_control | 16.55 (1,318/7,965) | 9.21 | 17.14 | 1.024 | 64.36 |
| SkinCon unseen | target | 83.64 (1,570/1,877) | 30.49 | 86.07 | 6.990 | 96.44 |
| SkinCon unseen | cyclic_control | 25.04 (470/1,877) | 7.32 | 25.85 | 1.640 | 70.43 |
| Derm7pt seen | target | 86.29 (409/474) | 81.91 | 92.71 | 5.471 | 88.93 |
| Derm7pt seen | cyclic_control | 5.91 (28/474) | 2.13 | 11.46 | 0.302 | 62.09 |

The cyclic control edits the next name in a fixed order with the same sign, then asks about the original target. Comparable control rates indicate that the decoder may be responding to direction alone. These binary decisions are distinct from subsequent diagnosis generation.

### Per-concept transfer

| SkinCon withheld | Flip % (n/N) | Erase % (n/N) | Inject % (n/N) | Positive peers preserved % | BAcc % |
| --- | ---: | ---: | ---: | ---: | ---: |
| Atrophy | 0.00 (0/312) | – (0/0) | 0.00 (0/312) | 94.78 | 48.60 |
| Bulla | 53.50 (168/314) | 100.00 (3/3) | 53.05 (165/311) | 94.02 | 70.64 |
| Exudate | 17.42 (54/310) | 70.00 (7/10) | 15.67 (47/300) | 91.53 | 82.03 |
| Fissure | 44.69 (143/320) | – (0/0) | 44.69 (143/320) | 93.42 | 49.84 |
| Pustule | 35.35 (111/314) | 80.00 (4/5) | 34.63 (107/309) | 93.05 | 74.36 |
| Scar | 48.66 (145/298) | 90.00 (9/10) | 47.22 (136/288) | 94.20 | 87.97 |
| Telangiectasia | 4.58 (14/306) | 37.50 (3/8) | 3.69 (11/298) | 93.02 | 76.79 |
| Ulcer | 57.10 (177/310) | 100.00 (11/11) | 55.52 (166/299) | 94.39 | 85.21 |
| Umbilicated | 16.56 (52/314) | 100.00 (3/3) | 15.76 (49/311) | 96.75 | 74.05 |
| Vesicle | 53.97 (170/315) | 100.00 (1/1) | 53.82 (169/314) | 93.19 | 59.37 |

Local summary SHA-256 is 39f673bae3956a83e540d82190eea6eaab0f3c85ec4f892ca1d343966b62e899. The controller receives only aggregate scores.

Verified local step 800 at `/225045038/CausalDDx/checkpoints/mg4_film_acl_v2/step_0000800`.

## mg4_film_acl_v2 test independent probe gate passed · 2026-12-16T21:41:37Z

The independent test audit of MedGemma-4B covers 33,773 edits. The seen flip rates are 99.61% on SkinCon and 99.72% on Derm7pt. Held-out SkinCon flip is 34.12%. The independent probe gate passed. The evaluation uses the complete official test sets.

### Independent probe results

| Subset | Flip % (n/N) | Erase % | Inject % | All peers preserved % | Positive peers preserved % | Positive peers on success % | Probe BAcc % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SkinCon seen | 99.61 (23,163/23,253) | 100.00 | 99.59 | 98.90 | 96.99 | 96.91 | 65.90 |
| SkinCon unseen | 34.12 (2,128/6,236) | 77.65 | 33.52 | 97.50 | 94.54 | 94.20 | 71.82 |
| Derm7pt seen | 99.72 (2,130/2,136) | 100.00 | 99.66 | 98.50 | 98.26 | 98.06 | 66.25 |

Flips require an initially correct readout. Positive peers are annotated co-occurring findings. The diagnostic BAcc is the average over findings with both classes represented. The trained editor never reads the diagnostic coefficients. Training and diagnostic readouts use the same eligible seen labels and the same representation, so crossing this gate cannot by itself demonstrate causal diagnostic validity.

### Same-direction controls

| Subset | Direction | Eligible | Target % | Other % | Difference pp [95% CI] |
| --- | ---: | ---: | ---: | ---: | ---: |
| SkinCon seen | erase | 1297 | 100.00 | 1.33 | 98.67 [98.21, 99.10] |
| SkinCon seen | inject | 21948 | 99.59 | 0.36 | 99.23 [99.13, 99.32] |
| SkinCon unseen | erase | 85 | 77.65 | 17.24 | 60.41 [51.00, 70.04] |
| SkinCon unseen | inject | 6151 | 33.52 | 3.64 | 29.88 [28.69, 31.10] |
| SkinCon unseen vs unseen | erase | 34 | 67.65 | 55.88 | 11.76 [2.63, 23.08] |
| SkinCon unseen vs unseen | inject | 6151 | 33.52 | 7.45 | 26.08 [25.05, 27.14] |
| Derm7pt seen | erase | 327 | 100.00 | 1.81 | 98.19 [96.82, 99.35] |
| Derm7pt seen | inject | 1765 | 99.66 | 1.63 | 98.03 [97.45, 98.58] |

The control averages over every other finding with matching direction, with equal weight per target. The last restriction for unseen transfer uses other withheld names as alternatives. Intervals resample content groups or official paired cases 10,000 times. The ten unseen directions use inference-time retrieval from unlabeled training images with frozen present/absent log odds, temperature 0.5 and relative gain 2.0 and training-score projection True. No withheld training label enters the editor.

### Actual decoder crossings

| Subset | Edit | Flip % (n/N) | Erase % | Inject % | Mean requested log-odds change | Moved in direction % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| SkinCon seen | target | 78.89 (12,409/15,729) | 70.84 | 79.63 | 6.458 | 96.86 |
| SkinCon seen | cyclic_control | 16.37 (2,575/15,729) | 10.40 | 16.92 | 0.992 | 63.76 |
| SkinCon unseen | target | 85.02 (3,060/3,599) | 31.29 | 87.31 | 6.830 | 96.25 |
| SkinCon unseen | cyclic_control | 26.65 (959/3,599) | 10.20 | 27.35 | 1.567 | 67.91 |
| Derm7pt seen | target | 88.62 (911/1,028) | 82.69 | 96.77 | 5.652 | 88.82 |
| Derm7pt seen | cyclic_control | 5.35 (55/1,028) | 1.01 | 11.32 | 0.276 | 60.69 |

The cyclic control edits the next name in a fixed order with the same sign, then asks about the original target. Comparable control rates indicate that the decoder may be responding to direction alone. These binary decisions are distinct from subsequent diagnosis generation.

### Per-concept transfer

| SkinCon withheld | Flip % (n/N) | Erase % (n/N) | Inject % (n/N) | Positive peers preserved % | BAcc % |
| --- | ---: | ---: | ---: | ---: | ---: |
| Atrophy | 0.00 (0/624) | 0.00 (0/5) | 0.00 (0/619) | 95.28 | 68.12 |
| Bulla | 50.40 (317/629) | 100.00 (6/6) | 49.92 (311/623) | 95.38 | 69.37 |
| Exudate | 16.83 (104/618) | 58.82 (10/17) | 15.64 (94/601) | 93.32 | 78.01 |
| Fissure | 45.84 (292/637) | 100.00 (4/4) | 45.50 (288/633) | 93.95 | 78.10 |
| Pustule | 39.55 (246/622) | 100.00 (13/13) | 38.26 (233/609) | 93.45 | 79.67 |
| Scar | 52.77 (324/614) | 100.00 (10/10) | 51.99 (314/604) | 94.41 | 72.13 |
| Telangiectasia | 4.85 (30/619) | 50.00 (4/8) | 4.26 (26/611) | 94.31 | 67.93 |
| Ulcer | 56.15 (347/618) | 82.35 (14/17) | 55.41 (333/601) | 95.05 | 78.98 |
| Umbilicated | 18.21 (114/626) | 100.00 (3/3) | 17.82 (111/623) | 96.19 | 65.57 |
| Vesicle | 56.28 (354/629) | 100.00 (2/2) | 56.14 (352/627) | 94.09 | 60.33 |

Local summary SHA-256 is a7047c97d985090bb8e21955a65e216e52eb90cb85a5e241d8bdfdce766b3657. The controller receives only aggregate scores.

Verified local step 800 at `/225045038/CausalDDx/checkpoints/mg4_film_acl_v2/step_0000800`.
