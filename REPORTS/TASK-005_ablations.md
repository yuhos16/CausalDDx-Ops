# TASK-005 · Reconcile both matched component removals on 27 endpoints

## Reconcile both matched component removals on 27 endpoints · 2026-12-17T20:20:36Z

Removing the gate and flip reward together changed Derm7pt balanced accuracy by -3.97 points. Removing the risk penalty changed it by +1.04 points. In the same order, checklist F1 changed by -1.54 and -1.24 points, and DDI V–VI malignant recall changed by +4.17 and +2.08 points.

### Single-seed comparisons with the full method

All runs use the original Qwen initialization, 600 updates and the 2027 training stream. Both removals retain the polarity calibration and the repeated-concept penalty. No gate or flip removes two components together. Their effects cannot be separated by this comparison. No risk omits the false-negative cost only.

| Dataset | Endpoint | Full % | No gate or flip % | Change and interval in pp | No risk % | Change and interval in pp |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 60.73 | 56.76 | -3.97 [-7.21, -0.45] | 61.77 | +1.04 [-2.26, +5.07] |
| Derm7pt | macro_f1 | 58.18 | 55.66 | -2.52 [-6.18, +1.56] | 58.27 | +0.09 [-3.34, +4.13] |
| Derm7pt | acc | 76.20 | 73.92 | -2.28 [-4.30, -0.25] | 74.94 | -1.27 [-3.29, +0.76] |
| Derm7pt | mal_sens | 62.38 | 58.42 | -3.96 [-7.92, -0.99] | 60.40 | -1.98 [-5.94, +1.98] |
| Derm7pt_findings | pos_f1 | 57.75 | 56.21 | -1.54 [-3.36, +0.35] | 56.51 | -1.24 [-2.78, +0.28] |
| Derm7pt_findings | neg_spec | 93.42 | 93.22 | -0.19 [-0.87, +0.44] | 94.63 | +1.21 [+0.68, +1.78] |
| Diagnostic | correct_with_three | 55.19 | 52.91 | -2.28 [-4.56, +0.00] | 53.42 | -1.77 [-3.80, +0.25] |
| Diagnostic | true_present_coverage | 10.01 | 10.01 | +0.00 [-0.75, +0.78] | 9.30 | -0.72 [-1.47, +0.00] |
| Diagnostic | false_present_per_negative | 1.65 | 1.50 | -0.15 [-0.48, +0.15] | 1.26 | -0.39 [-0.68, -0.15] |
| SkinCon | pos_f1 | 62.85 | 63.79 | +0.94 [+0.54, +1.33] | 62.24 | -0.61 [-0.99, -0.23] |
| SkinCon | neg_spec | 94.36 | 94.78 | +0.42 [+0.33, +0.50] | 94.09 | -0.27 [-0.36, -0.19] |
| SkinCon_seen | pos_f1 | 65.56 | 66.47 | +0.92 [+0.53, +1.31] | 64.80 | -0.76 [-1.13, -0.38] |
| SkinCon_seen | neg_spec | 93.52 | 93.95 | +0.43 [+0.33, +0.53] | 93.20 | -0.32 [-0.41, -0.22] |
| SkinCon_unseen | pos_f1 | 29.01 | 28.49 | -0.51 [-2.72, +1.45] | 30.62 | +1.61 [-0.16, +3.67] |
| SkinCon_unseen | neg_spec | 97.41 | 97.77 | +0.37 [+0.19, +0.54] | 97.30 | -0.11 [-0.25, +0.03] |
| DDI | bacc | 64.95 | 64.16 | -0.79 [-3.07, +1.55] | 63.25 | -1.70 [-3.37, +0.00] |
| DDI | mal_sens | 67.84 | 70.18 | +2.34 [-1.64, +6.32] | 69.59 | +1.75 [-0.60, +4.40] |
| DDI | acc | 63.57 | 61.28 | -2.29 [-4.27, -0.30] | 60.21 | -3.35 [-5.18, -1.68] |
| DDI-V-VI | bacc | 58.02 | 57.59 | -0.43 [-4.81, +4.23] | 55.60 | -2.42 [-5.03, +0.59] |
| DDI-V-VI | mal_sens | 50.00 | 54.17 | +4.17 [-3.77, +12.77] | 52.08 | +2.08 [+0.00, +6.98] |
| DDI-V-VI | acc | 62.32 | 59.42 | -2.90 [-6.28, +0.48] | 57.49 | -4.83 [-8.21, -1.93] |
| Fitzpatrick17k | bacc | 78.27 | 78.13 | -0.13 [-0.88, +0.61] | 78.70 | +0.43 [-0.19, +1.07] |
| Fitzpatrick17k | mal_sens | 70.40 | 70.87 | +0.47 [-0.79, +1.71] | 72.67 | +2.27 [+1.29, +3.28] |
| Fitzpatrick17k | acc | 78.27 | 78.13 | -0.13 [-0.90, +0.60] | 78.70 | +0.43 [-0.20, +1.07] |
| MedThinkVQA | acc | 45.14 | 44.17 | -0.97 [-2.22, +0.14] | 45.00 | -0.14 [-1.25, +0.97] |
| IU-Xray | pos_f1 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | 99.64 | 99.64 | +0.00 [+0.00, +0.00] | 99.64 | +0.00 [+0.00, +0.00] |

Each contrast is the removal minus the complete method. Intervals are paired 95% percentile intervals over 10,000 draws of the same evaluation units. These exploratory intervals omit training variability and multiplicity adjustment. A decrease in false present per negative is favorable. The V–VI group has 48 malignant cases, so a single case changes its sensitivity by 2.08 percentage points. The [matched audits](TASK-005_matched.md) report gains, losses, invalid decisions and comparisons with Outcome as well.

### Positive and negative evidence on Derm7pt

| Arm | Joint / 395 | With positive | Absences only | Absences despite positive | Trace TP / 699 | Direct TP / 699 | TP in both |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_outcome_acl_v2 | 162 | 56 | 106 | 24 | 222 | 414 | 211 |
| q9_cvc_acl_v4 | 218 | 31 | 187 | 86 | 70 | 339 | 67 |
| q9_cvc_nogate_acl_v4 | 209 | 27 | 182 | 88 | 70 | 328 | 69 |
| q9_cvc_norisk_acl_v4 | 211 | 28 | 183 | 84 | 65 | 319 | 62 |

Joint counts correct diagnoses with at least three distinct, supported and uncontradicted findings. Absences despite positive is a subset of absences only. It counts cases where an annotated positive criterion was available. The last three columns count annotated criteria across all cases. Direct TP uses the separately prompted checklist question.

| Change from full policy in pp | No gate or flip | No risk |
| --- | ---: | ---: |
| joint | -2.28 [-4.56, +0.00] | -1.77 [-3.80, +0.25] |
| joint_with_positive | -1.01 [-2.53, +0.25] | -0.76 [-2.03, +0.51] |
| joint_all_absent | -1.27 [-3.04, +0.51] | -1.01 [-2.53, +0.51] |
| joint_absent_despite_positive | +0.51 [-0.51, +1.77] | -0.51 [-2.03, +0.76] |
| any_true_present | +0.37 [-1.49, +2.24] | -1.47 [-3.30, +0.00] |
| trace_sensitivity | +0.00 [-0.81, +0.81] | -0.72 [-1.48, +0.00] |
| direct_sensitivity | -1.57 [-3.54, +0.45] | -2.86 [-4.53, -1.27] |
| shared_sensitivity | +0.29 [-0.45, +1.11] | -0.72 [-1.67, +0.15] |

The partition and comparison were fixed before these two runs. Both reference arms reproduced the original evidence counts. This endpoint measures textual agreement with the annotated criteria and does not establish that the model used the cited evidence to make its decision.

| Aggregate evidence digest | SHA-256 |
| --- | ---: |
| q9_cvc_nogate_acl_v4 | 3c25e884f34955baa5ec45995aadaa8a92174cb20e8cfd904b4557f66af2a824 |
| q9_cvc_norisk_acl_v4 | 29c99b8198a3de9c5da7102cdd3047aefe49cf0ee1947f53e0c35ad8dd1959d7 |

### Did the intended components change?

| Policy | Eligible for flip | Gated | Negative risk rewards | Observed | Aligned | Repeat penalties |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v4 | 126483 | 7555 | 3648 | 265861 | 265861 | 65 |
| q9_cvc_nogate_acl_v4 | 0 | 0 | 3411 | 247345 | 247344 | 52 |
| q9_cvc_norisk_acl_v4 | 126669 | 7771 | 0 | 273365 | 273365 | 75 |

All 600 updates in each arm were compared for prompt identity, training seed, initialization, editor and calibration digests, learning rate, KL coefficient and process hyperparameters. Each run generated 153,600 training responses. The first three counts concern responses, and the last three concern observed or scored mentions. A zero under negative risk rewards for the last arm results from disabling the penalty. It conveys no information about the rate of false negatives on the test set. Parent-category partial credit remained enabled.

| Policy | False present | With positive reward | Share % | False absent | With positive reward | Share % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v4 | 2019 | 565 | 27.98 | 5956 | 613 | 10.29 |
| q9_cvc_nogate_acl_v4 | 2315 | 565 | 24.41 | 5170 | 598 | 11.57 |
| q9_cvc_norisk_acl_v4 | 2088 | 583 | 27.92 | 5935 | 643 | 10.83 |

The rewarded-error share for false positive claims fell from 27.98% to 24.41% when we removed the gate and flip reward. Both policies still rewarded 565 false positives. The smaller share reflects a larger denominator of 2,315 such errors instead of 2,019. Passing a rate check on policy-dependent training claims need not improve evaluation performance.

### Quality of the observed training credit

Each row below uses a cumulative prefix of exactly matched training prompts. The two Derm7pt formats each have 32 responses per update. Conditioning on a truthful claim, mean credit for presence remained smaller than mean credit for absence in all three policies through step 200. The source of this difference cannot be identified from that association alone.

| Through update | Policy | Diagnosis true + | Diagnosis true − | Checklist true + | Checklist true − |
| --- | --- | ---: | ---: | ---: | ---: |
| 200 | Full | +0.1377 | +0.3721 | +0.1823 | +0.2835 |
| 200 | No gate/flip | +0.1137 | +0.3812 | +0.1306 | +0.2889 |
| 200 | No risk | +0.1349 | +0.3737 | +0.1861 | +0.2836 |
| 400 | Full | +0.1447 | +0.3922 | +0.1285 | +0.2919 |
| 400 | No gate/flip | +0.0926 | +0.3991 | +0.0354 | +0.2956 |
| 400 | No risk | +0.1357 | +0.3906 | +0.1332 | +0.2912 |
| 600 | Full | +0.1458 | +0.4003 | +0.1127 | +0.2939 |
| 600 | No gate/flip | +0.0938 | +0.4046 | +0.0200 | +0.2991 |
| 600 | No risk | +0.1394 | +0.3978 | +0.1109 | +0.2941 |

### SkinCon training errors on a fixed response denominator

| Through update | Policy | Responses | False + | Rewarded false + | Share | Responses affected | Rewarded false + per 1,000 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 200 | Full | 9600 | 297 | 119 | 40.07% | 119 | 12.40 |
| 200 | No gate/flip | 9600 | 286 | 116 | 40.56% | 116 | 12.08 |
| 200 | No risk | 9600 | 300 | 118 | 39.33% | 118 | 12.29 |
| 400 | Full | 19200 | 559 | 299 | 53.49% | 299 | 15.57 |
| 400 | No gate/flip | 19200 | 556 | 289 | 51.98% | 289 | 15.05 |
| 400 | No risk | 19200 | 567 | 291 | 51.32% | 291 | 15.16 |
| 600 | Full | 28800 | 720 | 428 | 59.44% | 428 | 14.86 |
| 600 | No gate/flip | 28800 | 718 | 420 | 58.50% | 420 | 14.58 |
| 600 | No risk | 28800 | 756 | 442 | 58.47% | 442 | 15.35 |

False + counts aligned positive claims contradicted by a training label. The share divides the rewarded errors by all false positive claims. Affected responses contain at least one rewarded false positive. The last column divides rewarded errors by all generated responses in the same format. An individual response can contain multiple claims. A drop in the share can coexist with more rewarded errors per response. Unlabelled claims, including those about withheld concepts, receive no correctness label. All three policies used fixed settings. These comparisons are descriptive and did not select any endpoint.

### Final training receipts by format

| Policy | Format | Responses | Labelled claims | Repeats | Rewarded false + | Rewarded false − | Responses affected + | Responses affected − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Full | diagnosis | 19200 | 57498 | 12 | 90/789 | 358/3780 | 90 | 356 |
| Full | checklist | 19200 | 19199 | 0 | 47/474 | 215/1826 | 47 | 215 |
| Full | skin | 28800 | 28800 | 0 | 428/720 | 16/301 | 428 | 16 |
| Full | risk | 28800 | 17098 | 20 | — | — | 0 | 0 |
| Full | choice | 28800 | 23720 | 16 | — | — | 0 | 0 |
| Full | disease | 19200 | 12288 | 17 | — | — | 0 | 0 |
| Full | xray | 9600 | 9600 | 0 | 0/36 | 24/49 | 0 | 24 |
| No gate/flip | diagnosis | 19200 | 57435 | 22 | 97/948 | 344/3349 | 97 | 344 |
| No gate/flip | checklist | 19200 | 19199 | 0 | 48/619 | 214/1463 | 48 | 214 |
| No gate/flip | skin | 28800 | 28800 | 0 | 420/718 | 16/317 | 420 | 16 |
| No gate/flip | risk | 28800 | 16775 | 16 | — | — | 0 | 0 |
| No gate/flip | choice | 28800 | 23721 | 3 | — | — | 0 | 0 |
| No gate/flip | disease | 19200 | 11995 | 11 | — | — | 0 | 0 |
| No gate/flip | xray | 9600 | 9600 | 0 | 0/30 | 24/41 | 0 | 24 |
| No risk | diagnosis | 19200 | 57490 | 10 | 94/811 | 396/3765 | 94 | 394 |
| No risk | checklist | 19200 | 19199 | 0 | 47/484 | 215/1833 | 47 | 215 |
| No risk | skin | 28800 | 28800 | 0 | 442/756 | 8/291 | 442 | 8 |
| No risk | risk | 28800 | 17606 | 26 | — | — | 0 | 0 |
| No risk | choice | 28800 | 24215 | 19 | — | — | 0 | 0 |
| No risk | disease | 19200 | 12650 | 20 | — | — | 0 | 0 |
| No risk | xray | 9600 | 9600 | 0 | 0/37 | 24/46 | 0 | 24 |

Rewarded-error fractions report counts with positive credit over all contradicted claims of that sign. Repetition counts use exact receipt identifiers within a response. The affected-response counts for the two polarities may overlap.

| Through update | Local paired training replay SHA-256 |
| --- | ---: |
| 200 | e162d0395bfd57fdd24092e364d9113d45f535570aabb9ea56f16eecc051f806 |
| 400 | 41d1ee4ce675d149d03fce98cdf247ebe98d61688c0b9b7d2f3f87bb0081c273 |
| 600 | 4676e8fc8b52698b59a1a46b0d132bb2a09ed4af3cb098edcb69f285f49aa7a2 |

An exact check of the full policy at step 600 first flagged two X-ray process means. Replaying the scalar calculation reproduced the archived table exactly. Replaying the training tensor calculation reproduced the recorded claim values, labels and counts exactly. Across 265,861 aligned mentions, the largest absolute difference between these calculations in a normalized process contribution was 4.44e-16. The only aggregate differences were the means for true presence and false absence on X-rays, at most 1.39e-17. The paired tables use the training calculation. No saved reward or evaluation endpoint changed.
