# TASK-004 · Start q9_film_acl_v1 with frozen independent probe banks

## Start q9_film_acl_v1 with frozen independent probe banks · 2026-12-16T06:22:47Z

The executor completed all five official zero-shot evaluations. The fixed probe banks cover 38 seen and 10 withheld SkinCon names and all seven Derm7pt criteria. The executor verified the independent coefficients and the combined training manifest before launching the eight-rank editor fit.

| Set | Training | Validation | Frozen probe SHA-256 |
| --- | ---: | ---: | --- |
| SkinCon | 1968 | 323 | c1e10e7fdaf4d4107c87482a7cfa4ad5f82f984a2bc7e05ccfc57b5156d56efa |
| Derm7pt | 341 | 182 | dd45c73b97830b94670f79e2ba8a2a4d272ed4a52c7cc9a6d6d5d8102343ffd6 |

The editor uses paired examples from retained training IDs, including explicitly labeled IU-Xray findings. Its smooth support directions were fitted from training annotations with no access to the evaluation classifiers. The held-out columns are excluded. The direction magnitudes for SkinCon, Derm7pt and IU-Xray are 5.5, 5.5, 3.0 training margin units. Calibration used seen validation cases. The operator conditions spatial FiLM layers on frozen text embeddings and direction, and uses a learned patch gate and centered residual. The decoder remains frozen. Opposite-polarity feature pull and actual log-odds supervision use the same unpadded image tokens. The sparse penalty begins after step 300 and reaches 0.015 at 500. See the [training protocol](https://github.com/yuhos16/CausalDDx/blob/main/docs/ACL_STAGE1.md).

The independent probe is a diagnostic of pooled feature motion. The frozen language model receives the actual edits and its log-odds crossings will be reported separately. No test decisions select checkpoints.
