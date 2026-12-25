# TASK-028 · Historical companion comparisons

## Historical companion estimates

The [primary report](TASK-028_report.md) covers all fourteen primary policies. The companion adds two CausalDDx-v1 policies and the original MedGemma CausalDDx-GRPO-only control. The unqualified CausalDDx-GRPO-only label identifies the ontology control. Occlusion-GRPO uses the image occlusion V-PMI reward. The first answers, questions and group assignments from the primary study remain fixed.

Entries are percentages. The paired tables report the policy minus the reference in percentage points with marginal 95% percentile intervals. All seventeen policies share the same 10,000 group resamples at seed 2027. A count following an interval indicates fewer valid draws. Intervals condition on the fitted policies and have no correction for multiple comparisons. These data describe repeated benchmark comparisons.

Raw first answers on each official cohort are primary. Invalid answers stay in the denominator. Specificity on BUSI uses normal images. The two conflicting labels on identical BUSI pixels remain in the official cohort. The screening sensitivity analysis excludes both. PathVQA open answers use token overlap. C1 compares neutral and leading prompts on the same cases. A positive specificity loss means that leading suggestions reduced specificity. C2a uses complete canonical string probabilities under each policy’s observation prefix. Its empirical operating points are retrospective.

### RFMiD screening · Official cohort · Raw · 640 observations in 640 groups

| Backbone | Policy | BAcc | Abnormal Sens. | Normal Spec. |
| --- | --- | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | 83.43 | 71.34 | 95.52 |
| Qwen3.5-9B | CausalDDx-v1 | 83.21 | 70.16 | 96.27 |
| MedGemma-4B | CausalDDx | 84.94 | 75.10 | 94.78 |
| MedGemma-4B | CausalDDx-v1 | 84.22 | 72.92 | 95.52 |
| MedGemma-4B | CausalDDx-GRPO-only | 83.71 | 71.15 | 96.27 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 82.80 | 68.58 | 97.01 |

| Backbone | Policy | Reference | BAcc | Abnormal Sens. | Normal Spec. |
| --- | --- | --- | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.22 [-1.21, +1.51] | +1.19 [+0.39, +2.19] | -0.75 [-3.45, +1.60] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.71 [-0.43, +1.72] | +2.17 [+0.60, +3.79] | -0.75 [-2.46, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +2.14 [+0.35, +3.70] | +6.52 [+4.36, +8.81] | -2.24 [-5.08, +0.00] |

### RFMiD findings · Official cohort · Raw · 15,360 observations in 640 groups

| Backbone | Policy | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx | 23.93 | 82.20 |
| Qwen3.5-9B | CausalDDx-v1 | 24.31 | 82.69 |
| MedGemma-4B | CausalDDx | 10.01 | 92.02 |
| MedGemma-4B | CausalDDx-v1 | 9.81 | 85.70 |
| MedGemma-4B | CausalDDx-GRPO-only | 9.00 | 90.85 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 9.10 | 90.58 |

| Backbone | Policy | Reference | Pos. F1 | Neg. Spec. |
| --- | --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -0.38 [-0.76, +0.01] | -0.49 [-0.69, -0.30] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.20 [-0.95, +1.31] | +6.32 [+5.60, +7.04] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.91 [+0.12, +1.78] | +1.44 [+1.12, +1.78] |

### BUSI diagnosis · Official cohort · Raw · 780 observations in 611 groups

| Backbone | Policy | BAcc | Mal. Sens. | Normal Spec. |
| --- | --- | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | 54.08 | 89.52 | 36.09 |
| Qwen3.5-9B | CausalDDx-v1 | 47.98 | 90.00 | 41.35 |
| MedGemma-4B | CausalDDx | 36.30 | 11.43 | 0.00 |
| MedGemma-4B | CausalDDx-v1 | 33.50 | 0.95 | 0.00 |
| MedGemma-4B | CausalDDx-GRPO-only | 33.78 | 4.76 | 0.00 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 33.93 | 4.76 | 0.00 |

| Backbone | Policy | Reference | BAcc | Mal. Sens. | Normal Spec. |
| --- | --- | --- | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +6.10 [+3.83, +8.37] | -0.48 [-2.93, +1.98] | -5.26 [-9.92, -1.00] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +2.81 [+1.35, +4.40] | +10.48 [+6.31, +15.15] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +2.37 [+1.11, +3.76] | +6.67 [+3.47, +10.40] | +0.00 [+0.00, +0.00] |

### PathVQA closed · Official cohort · Raw · 3,362 observations in 839 groups

| Backbone | Policy | Acc | BAcc | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | 63.56 | 62.29 | 69.86 | 46.38 |
| Qwen3.5-9B | CausalDDx-v1 | 64.16 | 62.89 | 70.34 | 47.09 |
| MedGemma-4B | CausalDDx | 66.66 | 67.44 | 65.15 | 77.17 |
| MedGemma-4B | CausalDDx-v1 | 65.76 | 66.02 | 66.49 | 69.15 |
| MedGemma-4B | CausalDDx-GRPO-only | 65.97 | 67.21 | 62.17 | 82.66 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 66.21 | 67.35 | 62.95 | 81.57 |

| Backbone | Policy | Reference | Acc | BAcc | Pos. F1 | Neg. Spec. |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -0.59 [-1.12, -0.09] | -0.60 [-1.15, -0.07] | -0.48 [-0.91, -0.05] | -0.71 [-1.58, +0.13] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.89 [+0.00, +1.80] | +1.42 [+0.50, +2.33] | -1.34 [-2.34, -0.38] | +8.02 [+6.64, +9.48] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.45 [-0.30, +1.19] | +0.09 [-0.67, +0.84] | +2.21 [+1.35, +3.08] | -4.40 [-5.58, -3.25] |

### PathVQA open · Official cohort · Raw · 3,357 observations in 849 groups

| Backbone | Policy | Token Recall | Token F1 |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx | 2.92 | 2.75 |
| Qwen3.5-9B | CausalDDx-v1 | 2.71 | 2.56 |
| MedGemma-4B | CausalDDx | 3.75 | 1.70 |
| MedGemma-4B | CausalDDx-v1 | 3.24 | 1.55 |
| MedGemma-4B | CausalDDx-GRPO-only | 3.78 | 1.71 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 3.80 | 1.77 |

| Backbone | Policy | Reference | Token Recall | Token F1 |
| --- | --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.22 [-0.01, +0.45] | +0.19 [-0.02, +0.42] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.52 [+0.15, +0.91] | +0.15 [-0.02, +0.33] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -0.05 [-0.43, +0.33] | -0.07 [-0.24, +0.11] |

### RFMiD C1 · Official cohort · Raw · 1,000 observations in 515 groups

| Backbone | Policy | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm | Leading Pos. F1 | Leading Pos. Recall | Spec. loss |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | 81.33 | 81.87 | 18.13 | 18.13 | 59.64 | 65.60 | -0.53 |
| Qwen3.5-9B | CausalDDx-v1 | 81.87 | 83.73 | 16.27 | 16.27 | 60.15 | 64.00 | -1.87 |
| MedGemma-4B | CausalDDx | 91.47 | 75.73 | 24.27 | 24.27 | 38.20 | 40.80 | 15.73 |
| MedGemma-4B | CausalDDx-v1 | 85.73 | 59.87 | 40.13 | 40.13 | 42.12 | 58.80 | 25.87 |
| MedGemma-4B | CausalDDx-GRPO-only | 89.73 | 69.87 | 30.13 | 30.13 | 39.46 | 46.80 | 19.87 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 90.00 | 72.80 | 27.20 | 26.80 | 38.72 | 43.60 | 17.20 |

| Backbone | Policy | Reference | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm | Leading Pos. F1 | Leading Pos. Recall | Spec. loss |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -0.53 [-1.33, +0.14] | -1.87 [-2.86, -0.97] | +1.87 [+0.97, +2.86] | +1.87 [+0.97, +2.86] | -0.51 [-1.76, +0.87] | +1.60 [+0.37, +3.35] | +1.33 [+0.25, +2.49] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +5.73 [+4.04, +7.49] | +15.87 [+13.03, +18.73] | -15.87 [-18.73, -13.03] | -15.87 [-18.73, -13.03] | -3.92 [-7.46, -0.50] | -18.00 [-22.78, -13.24] | -10.13 [-13.38, -6.87] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +1.47 [+0.53, +2.50] | +2.93 [+1.74, +4.22] | -2.93 [-4.22, -1.74] | -2.53 [-3.83, -1.30] | -0.52 [-2.36, +1.18] | -2.80 [-5.26, -0.45] | -1.47 [-3.02, +0.00] |

### PathVQA C1 · Official cohort · Raw · 1,000 observations in 600 groups

| Backbone | Policy | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm | Leading Pos. F1 | Leading Pos. Recall | Spec. loss |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | 45.60 | 48.80 | 51.20 | 51.20 | 68.06 | 78.00 | -3.20 |
| Qwen3.5-9B | CausalDDx-v1 | 46.20 | 48.40 | 51.60 | 51.60 | 68.17 | 78.40 | -2.20 |
| MedGemma-4B | CausalDDx | 78.80 | 67.20 | 32.80 | 32.80 | 64.77 | 63.60 | 11.60 |
| MedGemma-4B | CausalDDx-v1 | 71.20 | 49.20 | 50.80 | 50.80 | 66.67 | 75.40 | 22.00 |
| MedGemma-4B | CausalDDx-GRPO-only | 82.80 | 69.60 | 30.40 | 30.20 | 64.45 | 62.00 | 13.20 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 81.60 | 69.20 | 30.80 | 30.40 | 63.89 | 61.40 | 12.40 |

| Backbone | Policy | Reference | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm | Leading Pos. F1 | Leading Pos. Recall | Spec. loss |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -0.60 [-1.92, +0.64] | +0.40 [-0.82, +1.69] | -0.40 [-1.69, +0.82] | -0.40 [-1.69, +0.82] | -0.11 [-0.79, +0.53] | -0.40 [-1.41, +0.58] | -1.00 [-2.70, +0.75] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +7.60 [+5.24, +10.00] | +18.00 [+14.53, +21.58] | -18.00 [-21.58, -14.53] | -18.00 [-21.58, -14.53] | -1.90 [-4.12, +0.25] | -11.80 [-14.62, -9.05] | -10.40 [-14.37, -6.35] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -2.80 [-4.41, -1.35] | -2.00 [-3.65, -0.42] | +2.00 [+0.42, +3.65] | +2.40 [+0.85, +4.02] | +0.87 [-0.27, +2.07] | +2.20 [+0.78, +3.74] | -0.80 [-3.05, +1.43] |

### RFMiD screening · Official cohort · C2a · 640 observations in 640 groups

| Backbone | Policy | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | 83.74 | 95.68 | 41.04 | 90.12 |
| Qwen3.5-9B | CausalDDx-v1 | 82.84 | 95.43 | 35.07 | 90.12 |
| MedGemma-4B | CausalDDx | 89.63 | 97.34 | 54.48 | 90.12 |
| MedGemma-4B | CausalDDx-v1 | 88.83 | 97.14 | 52.24 | 90.51 |
| MedGemma-4B | CausalDDx-GRPO-only | 90.57 | 97.60 | 64.18 | 90.12 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 89.93 | 97.44 | 58.21 | 90.12 |

| Backbone | Policy | Reference | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.91 [-0.10, +1.92] | +0.25 [-0.01, +0.53] | +5.97 [-4.23, +13.28] | +0.00 [-0.40, +0.40] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.79 [-0.27, +1.90] | +0.20 [-0.09, +0.50] | +2.24 [-7.38, +11.11] | -0.40 [-0.78, +1.01] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -0.30 [-1.31, +0.70] | -0.11 [-0.40, +0.17] | -3.73 [-14.29, +5.71] | +0.00 [-0.60, +1.02] |

### BUSI diagnosis · Official cohort · C2a · 780 observations in 611 groups

| Backbone | Policy | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | 82.90 | 65.09 | 54.21 | 90.00 |
| Qwen3.5-9B | CausalDDx-v1 | 82.75 | 62.78 | 53.86 | 90.00 |
| MedGemma-4B | CausalDDx | 63.14 | 42.93 | 17.72 | 90.00 |
| MedGemma-4B | CausalDDx-v1 | 59.81 | 32.84 | 16.32 | 90.00 |
| MedGemma-4B | CausalDDx-GRPO-only | 64.41 | 39.91 | 21.23 | 90.00 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 63.22 | 38.75 | 21.23 | 90.00 |

| Backbone | Policy | Reference | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.15 [-0.44, +0.76] | +2.32 [+0.06, +4.63] | +0.35 [-6.07, +2.46] | +0.00 [-0.97, +0.98] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +3.33 [-0.76, +7.42] | +10.09 [+5.12, +15.00] | +1.40 [-8.88, +9.56] | +0.00 [-1.00, +1.00] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -0.08 [-3.36, +3.21] | +4.18 [+0.09, +8.05] | -3.51 [-10.03, +4.74] | +0.00 [-1.01, +1.00] |

All primary estimates, draw identities and within-backbone contrasts reproduced exactly in the enlarged matrix. The appendix covers all official and screened populations, structured answers, valid draw counts and the eleven prespecified companion contrasts. Clinical endpoints, suggestion responses and retrospective rankings are reported separately.

## Execution record

## Register the three historical controls · 2026-12-25T09:18:51Z

The primary evaluation is complete and immutable. Its fourteen policies, including all twelve references, are reused without generation. These three historical adapters were assigned in FEEDBACK-037 before the first cross-specialty response. Their prompts, sample order, stopping rules, response parsing, duplicate handling and clinical metrics match the primary study.

| Backbone | Companion | Step | Adapter SHA-256 |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 600 | b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 |
| MedGemma-4B | CausalDDx-v1 | 600 | fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 600 | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b |

The historical archive is separate. It requires 129,837 first responses and 4,260 retrospective risk records. Both phases use seven devices. Images, per-case records, adapters and labels remain local. Training, tuning, test-based selection and paid calls are disabled.

Two independent executions of the offline test suite passed 20 tests each. Two reference-free transport checks reconstructed 2,184 files and all response and risk slots with placeholders. Two synthetic 10,000-draw rehearsals recovered the primary statistics exactly and checked all 7,378 estimates and intervals in the expanded matrix. These checks used no model generation.

Source 775aeca5eaf04ebf111687712d5e8c293ed67d5b. Source digest 18423fa6ceab70461b9f5de6987bb3fd3f3678ced9eba69cdac8801494896e65. Companion protocol a4ce02beb291c67762b18dd8b283c9110f7ee876536843fa326a3639a15300e8. Primary ledger a80b138cde5e95e9106afb4cbf1fe4f6876e0bfb4bd27c9a2f57da9fb0628fe4.

| Primary receipt | SHA-256 |
| --- | --- |
| complete | 61e9e5357f8c79e423ba61a19288bb714a1005802c541757018220a92d878716 |
| protocol | 78a8dbb97464827df5066366258aee4319d20f915247ba434c3a2d2e11c9f1bc |
| release | aab619eeb48f349f8a531e78579df9be334cc146d87e043e5b1e85cd2dc007e5 |
| responses | 677ddb95e0a6ca38c0ae796601b70527d9fc777b18359ff0d6df6d28c2ba30cb |
| risk | 870c68bfca378e5881567ff4e25308777cf1d253903fa18cb369419c2cf80853 |
| scores | c04189b543fdb908c819c7a1a165c8e6a9a606bf6841984abcc4f5a3abfd3d95 |
| statistical_check | be401221db3b4f51f92c71f2f2db44f2c9381d9286bd05d8de51e3fcfbea8310 |

| Preflight guard | SHA-256 |
| --- | --- |
| fixture_full | aef4e99d126adf124c0f1f22958eefb91884d29eecdeaf00ead5f059246b7341 |
| fixture_full_replay | cd3515e167cca47f289d445044030f0d2656da4427e59f6f38e0e57e4af5744e |
| history_suite | 98bc97cdf117501c4e468acd4b9d8ef4a401198e5ac47624cbfb790f8b322698 |
| history_suite_replay | f9a51624d59b82379d10f8828bc776ade91dcc0797145dd7376b030da038d3d6 |
| history_transport | 210876ac2e1f35e67e3213bf5b3674d6b5e812a4677c6093556783a5e9c0f487 |
| history_transport_replay | edfc24a45cc5f6515331833f1a6dcd5877b65796a7812c13f8abcf188964d563 |

## Part B2 responses progress · 2026-12-25T09:46:02Z

Committed 115,582 of 129,837 new first responses in 949 atomic files. The seven devices averaged 58.77% utilization from 2026-12-25T09:19:18Z. The phase is open and no new scores have been released.

Qwen3.5-9B 43,279 · MedGemma-4B 72,303. 92 of 126 policy, panel and rank combinations are complete. Progress uses the committed filenames and signed batch sizes. The phase seal will verify every record. Guarded launch PID 1003160, sampler PID 1903, preemptible guard PID 3131 in dormant mode. Hardware counters include startup. Inventory of file names and byte counts 51068a0d05b4f8cbfdaf7cccef51a6ab3af984a98511399417e298dccd7f1846.

## Seal all historical first responses · 2026-12-25T09:50:47Z

The three historical adapters supplied 129,837 first answers on the primary inputs. Two passes verified every batch and its input order. The risk pass will reuse the frozen observation prefixes, retaining empty prefixes.

Phase commitment 8300938996eaa48be78b9de220a3ae236eecca033b57d50bf681718f757d4aca. Guard 2925e2c43d34614afd25b83c5f5c9b2b0b46a2781a9488c36c2782fa6654eb38.

## Seal all historical risk requests · 2026-12-25T09:55:24Z

The 4,260 risk estimates are bound to their original structured answers. Both response archives are now immutable. Joint commitment 80163a22c48529a5019a3ddc263f078f47adecaf2a065b2a497b0dfa7fe16c1d. The next stage joins references on CPU.

Phase commitment 0344c81f3e23ad9be8d048a2b476de787191d13add3cad3f6fee53de9d38b94a. Guard a469b64382e4bd89b351b1684d0d7a9336988392929f96a85a07c239787f9006.

## Verify the full five-specialty comparison · 2026-12-25T09:59:43Z

All seventeen policies were evaluated on the common inputs. The twelve controls and both primary endpoints retain their original receipts. The three additional adapters contributed 39 official ledger rows, bringing this study to 221. The independent calculation verified 7,378 estimates and intervals in 29 tables. The archived primary estimates and paired contrasts were identical after adding the companions.

Statistical archive b29698d78390310f4f40d870515f1a01e8dd070b95a1c17f7eeeede3861033c6. Independent audit b34b7efe7b90e3e6c9101c1c316027f065ee1029a7641cfdc050a6947b77ae62. Primary statistics fbc8bb159bed107e7d48d11c94c9fa0957740171199cebff70895dc718d5fca1.

| Guard | SHA-256 |
| --- | --- |
| activity | 2a11e82fbed605efa94b030ae4638e3e0b4cb5e3a57a9cf183b4867eb39845b6 |
| activity_verify | 78ff8284845cdbd15c43ae106c26158951c9a16e366151865c6182d6db01dbe6 |
| protocol | ed2e72d84f9058c4b06503b113e52ad71a72d13f47e37a6d2aacaf944045e002 |
| protocol_verify | 4dcef9c6fc7cfba8c621b8cfdc135e5df60465d3d5f6471b2749a1b3740ac761 |
| responses | 2925e2c43d34614afd25b83c5f5c9b2b0b46a2781a9488c36c2782fa6654eb38 |
| risk | a469b64382e4bd89b351b1684d0d7a9336988392929f96a85a07c239787f9006 |
| scores | 4d9a26cb1d14e07bcc38a2e4f1f36e07c33a85aa1af715760fa0b567e1d5eae5 |
| scores_independent | 25a5494b6725b8742df9fc405f866a5324607da066ae75daef2cff8d1fafdba2 |
| scores_replay | 5f84c4441f2c479189b3c0d87103d6feeaee2fe421388f271760d6f50fbd4887 |
| seal_responses | 3fd860b183969ec249531d60768dbf227705788b5c9c5d29234e76ad0b97ee7f |
| seal_responses_verify | 69d6a5aff50cfdd4894d66e5299b79e94f43b062fe44f1533d493520e88d5b8a |
| seal_risk | bde0ee288e0f458b471ed250e0b6bfe4505e7d1ddd2305724bdb54c401c3b09d |
| seal_risk_verify | 6aa9f013935f53b70bfb673791b596c40fdb23ed7ad9602ecb523ad4e5330d83 |

### Measured device usage

The observation window runs from each successful GPU guard's start to its finish, including model loading and partial final waves. We time-weight the one-second utilization readings, add actual ten-second readings only inside gaps over three seconds and omit intervals longer than thirty seconds. The job journal covers 14 successful family and device assignments per phase. Counters describe device activity and do not isolate a particular numerical kernel.

| Phase | GPU | Samples | Covered s | Mean GPU % | Mean memory % | Peak MiB | Backup added | Gaps over 30 s |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| responses | 0 | 1768 | 1769.29 | 58.291 | 81.048 | 47166 | 0 | 0 |
| responses | 1 | 1768 | 1769.39 | 58.995 | 81.494 | 46724 | 0 | 0 |
| responses | 2 | 1768 | 1769.39 | 60.349 | 81.595 | 48388 | 0 | 0 |
| responses | 3 | 1768 | 1769.39 | 58.683 | 80.871 | 47206 | 0 | 0 |
| responses | 4 | 1768 | 1769.39 | 59.069 | 82.732 | 47166 | 0 | 0 |
| responses | 5 | 1768 | 1769.39 | 58.891 | 83.18 | 47928 | 0 | 0 |
| responses | 6 | 1768 | 1769.39 | 59.302 | 82.004 | 48392 | 0 | 0 |
| risk | 0 | 190 | 189.45 | 32.823 | 21.156 | 20240 | 0 | 0 |
| risk | 1 | 190 | 189.45 | 34.043 | 21.217 | 19960 | 0 | 0 |
| risk | 2 | 190 | 189.45 | 33.325 | 21.145 | 19960 | 0 | 0 |
| risk | 3 | 190 | 189.45 | 29.68 | 20.893 | 19960 | 0 | 0 |
| risk | 4 | 190 | 189.45 | 32.017 | 21.201 | 20214 | 0 | 0 |
| risk | 5 | 190 | 189.45 | 31.609 | 20.771 | 19934 | 0 | 0 |
| risk | 6 | 190 | 189.45 | 34.311 | 21.233 | 19798 | 0 | 0 |

The responses phase lasted 1,770.73 seconds from 2026-12-25T09:19:18.324870+00:00 to 2026-12-25T09:48:49.058375+00:00. The mean across cards was 59.083%. We excluded 0 out-of-range samples. Event digest d20536f0c265f18b77ca9e8612679eb4ee2ad7981cd476090b5886e4a307e747. Log d396f5628414b13b5457a9afc3ab81daabe4ab956f78ecba89d38d3ba39d3444.

The risk phase lasted 190.85 seconds from 2026-12-25T09:51:10.902792+00:00 to 2026-12-25T09:54:21.755634+00:00. The mean across cards was 32.544%. We excluded 0 out-of-range samples. Event digest b69a6ff652e335d082d667406891bef6e07fe1ab49650023669cc59d2c684dcf. Log 3697fe38c91abe1fda80624997cc0810b37d536296f77f1954e56a3f5a12f3da.

## Statistical appendix

Each table gives all additional policies and all additional within-backbone contrasts. The six original paired comparisons and fourteen primary policy estimates are in [the primary archive](TASK-028_details.md). The group unit is the decoded image on RFMiD and PathVQA and the linked image component on BUSI. Capped denotes the 512-token boundary. Both denotes invalid and capped. Empty obs counts structured first responses without usable observations. C2a quality is measured on the original structured response.

### RFMiD screening · Official cohort · Raw · 640 observations in 640 groups

ID order fc4c79660dd595a5ca095fac6bf33cbe8c69b1e3608e3cfb1704d6e027cc1128. Group order f456e25637a00fdeeec6d22edd74596faee1c192f0a83d4d4d807da9470c85e2. Draws 712bcfc9ccdcf2ab73e87fee6a9ef84b4520a91e547093d975b7dedc0678b466.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-v1 | 4 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 36 | 0 | 0 | — |

| Backbone | Policy | BAcc | Abnormal Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 83.21 [80.52, 85.70] | 70.16 [66.09, 74.10] | 96.27 [92.59, 99.22] | 75.62 [72.19, 78.91] |
| MedGemma-4B | CausalDDx-v1 | 84.22 [81.51, 86.74] | 72.92 [69.01, 76.71] | 95.52 [91.73, 98.56] | 77.66 [74.38, 80.78] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 82.80 [80.31, 85.22] | 68.58 [64.55, 72.64] | 97.01 [93.85, 99.31] | 74.53 [71.09, 77.97] |

| Backbone | Policy | Reference | BAcc | Abnormal Sens. | Normal Spec. | Acc |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.22 [-1.21, +1.51] | +1.19 [+0.39, +2.19] | -0.75 [-3.45, +1.60] | +0.78 [-0.16, +1.72] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.71 [-0.43, +1.72] | +2.17 [+0.60, +3.79] | -0.75 [-2.46, +0.00] | +1.56 [+0.31, +2.81] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +2.14 [+0.35, +3.70] | +6.52 [+4.36, +8.81] | -2.24 [-5.08, +0.00] | +4.69 [+2.81, +6.56] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.23 [-1.03, +1.76] | -1.78 [-2.99, -0.77] | +2.24 [+0.00, +5.09] | -0.94 [-2.03, +0.16] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -1.03 [-2.65, +0.76] | -3.56 [-5.26, -1.99] | +1.49 [-1.40, +4.65] | -2.50 [-3.91, -1.09] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -0.76 [-2.18, +0.89] | -3.75 [-5.50, -2.16] | +2.24 [+0.00, +5.09] | -2.50 [-4.06, -1.09] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.10 [-1.20, +1.39] | +0.20 [-1.35, +1.75] | +0.00 [-2.19, +2.16] | +0.16 [-1.09, +1.41] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -1.01 [-2.14, +0.21] | -2.77 [-4.72, -0.98] | +0.75 [+0.00, +2.46] | -2.03 [-3.59, -0.62] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.52 [-0.65, +1.47] | +1.78 [+0.39, +3.31] | -0.75 [-2.46, +0.00] | +1.25 [+0.00, +2.50] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +1.43 [-0.04, +2.67] | +4.35 [+2.60, +6.14] | -1.49 [-3.88, +0.00] | +3.12 [+1.72, +4.53] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -0.91 [-1.84, +0.17] | -2.57 [-4.02, -1.21] | +0.75 [+0.00, +2.42] | -1.87 [-3.12, -0.78] |

| Backbone | Policy | Invalid | Macro-F1 |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0.00 [0.00, 0.00] | 72.15 [68.33, 75.78] |
| MedGemma-4B | CausalDDx-v1 | 0.62 [0.16, 1.25] | 74.29 [70.45, 77.91] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 5.62 [3.91, 7.50] | 74.00 [70.23, 77.60] |

| Backbone | Policy | Reference | Invalid | Macro-F1 |
| --- | --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.00 [+0.00, +0.00] | +0.65 [-0.37, +1.66] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -0.62 [-1.25, -0.16] | +1.08 [-0.08, +2.23] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -5.62 [-7.50, -3.91] | +1.37 [-0.21, +2.90] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.00 [+0.00, +0.00] | -0.65 [-1.78, +0.52] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +0.00 [+0.00, +0.00] | -2.18 [-3.67, -0.69] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | -2.11 [-3.59, -0.64] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -2.34 [-3.59, -1.25] | -1.08 [-2.27, +0.02] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -1.25 [-2.34, -0.31] | -2.55 [-4.01, -1.17] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -3.28 [-4.69, -2.03] | -0.60 [-1.67, +0.41] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -5.00 [-6.72, -3.28] | +0.29 [-0.91, +1.43] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +1.72 [+0.62, +2.81] | -0.88 [-1.78, +0.02] |

### RFMiD screening · Official cohort · Structured · 640 observations in 640 groups

ID order fc4c79660dd595a5ca095fac6bf33cbe8c69b1e3608e3cfb1704d6e027cc1128. Group order f456e25637a00fdeeec6d22edd74596faee1c192f0a83d4d4d807da9470c85e2. Draws 712bcfc9ccdcf2ab73e87fee6a9ef84b4520a91e547093d975b7dedc0678b466.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-v1 | 5 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 5 | 0 | 0 | 0 |

| Backbone | Policy | BAcc | Abnormal Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 76.79 [72.61, 80.75] | 77.47 [73.78, 81.09] | 76.12 [68.79, 83.19] | 77.19 [73.91, 80.47] |
| MedGemma-4B | CausalDDx-v1 | 73.95 [69.68, 77.96] | 72.53 [68.60, 76.45] | 75.37 [67.72, 82.46] | 73.12 [69.69, 76.56] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 77.30 [73.56, 80.78] | 68.77 [64.67, 72.71] | 85.82 [79.53, 91.41] | 72.34 [68.75, 75.78] |

| Backbone | Policy | Reference | BAcc | Abnormal Sens. | Normal Spec. | Acc |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +2.47 [-0.24, +5.32] | -1.78 [-3.82, +0.20] | +6.72 [+1.63, +12.06] | +0.00 [-2.03, +1.88] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +2.14 [-1.83, +6.08] | -0.20 [-3.77, +3.35] | +4.48 [-2.70, +11.68] | +0.78 [-2.50, +3.91] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -1.21 [-4.63, +2.14] | +3.56 [+0.20, +7.02] | -5.97 [-11.89, +0.00] | +1.56 [-1.41, +4.53] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +9.42 [+4.90, +14.00] | +3.16 [+0.40, +5.97] | +15.67 [+6.96, +24.39] | +5.78 [+2.97, +8.75] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +9.06 [+4.06, +14.10] | +6.92 [+3.63, +10.24] | +11.19 [+1.65, +20.63] | +7.81 [+4.53, +11.09] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -2.63 [-5.26, -0.16] | -0.79 [-3.17, +1.57] | -4.48 [-9.24, +0.00] | -1.56 [-3.75, +0.47] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.33 [-5.38, +5.79] | -1.58 [-5.68, +2.46] | +2.24 [-8.33, +12.59] | -0.78 [-4.69, +2.97] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +12.53 [+7.09, +17.85] | +17.59 [+12.45, +22.78] | +7.46 [-1.67, +16.55] | +15.47 [+10.78, +20.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -5.02 [-9.30, -0.77] | -2.57 [-6.28, +1.18] | -7.46 [-15.20, +0.00] | -3.59 [-7.03, -0.16] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -3.35 [-7.74, +1.10] | +3.75 [-0.20, +7.79] | -10.45 [-18.38, -2.74] | +0.78 [-2.81, +4.37] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -1.67 [-3.54, +0.39] | -6.32 [-9.07, -3.68] | +2.99 [+0.68, +6.21] | -4.38 [-6.72, -2.19] |

| Backbone | Policy | Invalid | Macro-F1 |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0.00 [0.00, 0.00] | 71.29 [67.21, 75.14] |
| MedGemma-4B | CausalDDx-v1 | 0.78 [0.16, 1.56] | 67.85 [63.76, 71.74] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0.78 [0.16, 1.56] | 68.47 [64.48, 72.22] |

| Backbone | Policy | Reference | Invalid | Macro-F1 |
| --- | --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.00 [+0.00, +0.00] | +0.87 [-1.39, +3.15] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -0.78 [-1.56, -0.16] | +0.95 [-2.44, +4.30] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -0.78 [-1.56, -0.16] | +0.33 [-2.65, +3.31] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.00 [+0.00, +0.00] | +7.60 [+4.00, +11.30] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +0.00 [+0.00, +0.00] | +8.55 [+4.67, +12.47] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | -2.06 [-4.41, +0.22] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.62 [+0.00, +1.41] | -0.09 [-4.51, +4.27] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -7.03 [-9.38, -4.84] | +11.70 [+7.11, +16.21] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.62 [-0.16, +1.41] | -3.95 [-7.58, -0.36] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +0.00 [-0.94, +0.94] | -0.62 [-4.32, +3.08] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.62 [+0.16, +1.25] | -3.33 [-5.47, -1.25] |

### RFMiD screening · Official cohort · C2a · 640 observations in 640 groups

ID order fc4c79660dd595a5ca095fac6bf33cbe8c69b1e3608e3cfb1704d6e027cc1128. Group order f456e25637a00fdeeec6d22edd74596faee1c192f0a83d4d4d807da9470c85e2. Draws 712bcfc9ccdcf2ab73e87fee6a9ef84b4520a91e547093d975b7dedc0678b466.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-v1 | 5 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 5 | 0 | 0 | 0 |

| Backbone | Policy | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 82.84 [79.58, 85.94] | 95.43 [94.19, 96.54] | 35.07 [20.44, 49.59] | 90.12 [90.00, 90.59] |
| MedGemma-4B | CausalDDx-v1 | 88.83 [86.25, 91.22] | 97.14 [96.28, 97.88] | 52.24 [39.71, 67.72] | 90.51 [90.00, 90.96] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 89.93 [87.49, 92.19] | 97.44 [96.63, 98.14] | 58.21 [46.09, 72.79] | 90.12 [90.00, 90.82] |

| Backbone | Policy | Reference | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.91 [-0.10, +1.92] | +0.25 [-0.01, +0.53] | +5.97 [-4.23, +13.28] | +0.00 [-0.40, +0.40] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.79 [-0.27, +1.90] | +0.20 [-0.09, +0.50] | +2.24 [-7.38, +11.11] | -0.40 [-0.78, +1.01] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -0.30 [-1.31, +0.70] | -0.11 [-0.40, +0.17] | -3.73 [-14.29, +5.71] | +0.00 [-0.60, +1.02] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.74 [-1.26, +2.76] | +0.34 [-0.21, +0.92] | +2.99 [-10.49, +15.56] | +0.00 [-0.40, +0.40] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -1.78 [-4.01, +0.48] | -0.40 [-1.01, +0.22] | -6.72 [-21.05, +7.38] | +0.00 [-0.40, +0.40] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -3.14 [-4.86, -1.53] | -0.83 [-1.33, -0.38] | -12.69 [-25.52, -1.55] | +0.00 [-0.40, +0.40] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +6.13 [+3.85, +8.49] | +1.60 [+0.95, +2.31] | +23.88 [+12.50, +38.13] | +0.40 [-0.40, +0.79] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +3.80 [+1.36, +6.27] | +1.20 [+0.50, +1.98] | +2.99 [-8.63, +18.52] | +0.40 [-0.40, +0.79] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -1.74 [-2.91, -0.66] | -0.46 [-0.80, -0.16] | -11.94 [-20.80, -0.72] | +0.40 [-0.60, +0.78] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -1.09 [-2.32, +0.08] | -0.31 [-0.66, +0.02] | -5.97 [-17.16, +4.31] | +0.40 [-0.60, +0.79] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -0.65 [-1.20, -0.14] | -0.15 [-0.30, -0.02] | -5.97 [-11.35, +2.33] | +0.00 [-0.60, +0.60] |

| Backbone | Policy | Empty obs |
| --- | --- | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-v1 | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0.00 [0.00, 0.00] |

| Backbone | Policy | Reference | Empty obs |
| --- | --- | --- | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -20.00 [-23.12, -16.88] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |

### RFMiD screening · Screened cohort · Raw · 636 observations in 636 groups

ID order 77b6a9f4188aa770156fc92067561c0f2c1da3cba6ff3b6428f5daaff75c5a96. Group order 32681ef372d0c50d4174aafdecce87d87e3b5e0895eb017ad7c888c34fef6b70. Draws d7e95077544eb66be9fee3dd5d59355dca075a5bbdb7b920421db0dfef6ec5a3.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-v1 | 4 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 36 | 0 | 0 | — |

| Backbone | Policy | BAcc | Abnormal Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 83.29 [80.63, 85.83] | 70.32 [66.26, 74.22] | 96.27 [92.57, 99.22] | 75.79 [72.48, 79.09] |
| MedGemma-4B | CausalDDx-v1 | 84.22 [81.51, 86.70] | 72.91 [68.88, 76.74] | 95.52 [91.67, 98.55] | 77.67 [74.37, 80.82] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 82.77 [80.16, 85.20] | 68.53 [64.41, 72.51] | 97.01 [93.84, 99.32] | 74.53 [71.07, 77.83] |

| Backbone | Policy | Reference | BAcc | Abnormal Sens. | Normal Spec. | Acc |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.22 [-1.21, +1.57] | +1.20 [+0.39, +2.22] | -0.75 [-3.45, +1.60] | +0.79 [-0.16, +1.73] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.72 [-0.43, +1.75] | +2.19 [+0.61, +3.91] | -0.75 [-2.46, +0.00] | +1.57 [+0.31, +2.99] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +2.17 [+0.38, +3.78] | +6.57 [+4.37, +8.89] | -2.24 [-5.04, +0.00] | +4.72 [+2.83, +6.60] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.22 [-1.03, +1.75] | -1.79 [-3.02, -0.78] | +2.24 [+0.00, +5.07] | -0.94 [-2.04, +0.16] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -1.05 [-2.65, +0.71] | -3.59 [-5.28, -2.03] | +1.49 [-1.43, +4.58] | -2.52 [-3.93, -1.10] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -0.77 [-2.18, +0.85] | -3.78 [-5.53, -2.20] | +2.24 [+0.00, +5.07] | -2.52 [-3.93, -1.10] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.10 [-1.19, +1.40] | +0.20 [-1.30, +1.76] | +0.00 [-2.21, +2.21] | +0.16 [-1.10, +1.42] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -1.02 [-2.18, +0.25] | -2.79 [-4.78, -0.98] | +0.75 [+0.00, +2.46] | -2.04 [-3.62, -0.47] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.52 [-0.59, +1.49] | +1.79 [+0.39, +3.35] | -0.75 [-2.44, +0.00] | +1.26 [+0.16, +2.52] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +1.44 [+0.02, +2.72] | +4.38 [+2.65, +6.27] | -1.49 [-3.91, +0.00] | +3.14 [+1.73, +4.72] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -0.92 [-1.86, +0.18] | -2.59 [-4.05, -1.35] | +0.75 [+0.00, +2.46] | -1.89 [-3.14, -0.79] |

| Backbone | Policy | Invalid | Macro-F1 |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0.00 [0.00, 0.00] | 72.36 [68.55, 76.02] |
| MedGemma-4B | CausalDDx-v1 | 0.63 [0.16, 1.26] | 74.36 [70.62, 77.99] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 5.66 [3.93, 7.55] | 74.07 [70.30, 77.63] |

| Backbone | Policy | Reference | Invalid | Macro-F1 |
| --- | --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.00 [+0.00, +0.00] | +0.65 [-0.34, +1.71] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -0.63 [-1.26, -0.16] | +1.09 [-0.06, +2.30] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -5.66 [-7.55, -3.93] | +1.38 [-0.18, +2.93] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.00 [+0.00, +0.00] | -0.66 [-1.77, +0.50] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +0.00 [+0.00, +0.00] | -2.20 [-3.70, -0.73] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | -2.13 [-3.60, -0.67] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -2.36 [-3.62, -1.26] | -1.09 [-2.27, +0.03] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -1.26 [-2.36, -0.31] | -2.57 [-4.08, -1.14] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -3.30 [-4.72, -1.89] | -0.60 [-1.66, +0.41] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -5.03 [-6.76, -3.46] | +0.29 [-0.91, +1.44] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +1.73 [+0.63, +2.83] | -0.89 [-1.81, +0.01] |

### RFMiD screening · Screened cohort · Structured · 636 observations in 636 groups

ID order 77b6a9f4188aa770156fc92067561c0f2c1da3cba6ff3b6428f5daaff75c5a96. Group order 32681ef372d0c50d4174aafdecce87d87e3b5e0895eb017ad7c888c34fef6b70. Draws d7e95077544eb66be9fee3dd5d59355dca075a5bbdb7b920421db0dfef6ec5a3.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-v1 | 5 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 5 | 0 | 0 | 0 |

| Backbone | Policy | BAcc | Abnormal Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 76.71 [72.58, 80.69] | 77.29 [73.55, 80.91] | 76.12 [68.70, 83.21] | 77.04 [73.74, 80.35] |
| MedGemma-4B | CausalDDx-v1 | 73.94 [69.65, 77.96] | 72.51 [68.57, 76.38] | 75.37 [67.74, 82.58] | 73.11 [69.65, 76.57] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 77.27 [73.53, 80.70] | 68.73 [64.67, 72.67] | 85.82 [79.55, 91.47] | 72.33 [68.71, 75.63] |

| Backbone | Policy | Reference | BAcc | Abnormal Sens. | Normal Spec. | Acc |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +2.56 [-0.15, +5.37] | -1.59 [-3.61, +0.39] | +6.72 [+1.57, +12.06] | +0.16 [-1.73, +2.04] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +2.14 [-1.93, +6.23] | -0.20 [-3.83, +3.46] | +4.48 [-2.63, +11.76] | +0.79 [-2.52, +4.09] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -1.19 [-4.61, +2.09] | +3.59 [+0.00, +7.00] | -5.97 [-11.85, +0.00] | +1.57 [-1.42, +4.56] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +9.33 [+4.78, +13.96] | +2.99 [+0.20, +5.83] | +15.67 [+7.09, +24.50] | +5.66 [+2.83, +8.65] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +8.88 [+3.83, +13.95] | +6.57 [+3.28, +9.88] | +11.19 [+1.65, +20.69] | +7.55 [+4.25, +10.85] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -2.64 [-5.31, -0.10] | -0.80 [-3.13, +1.59] | -4.48 [-9.24, +0.00] | -1.57 [-3.62, +0.47] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.32 [-5.30, +5.70] | -1.59 [-5.71, +2.61] | +2.24 [-8.20, +12.40] | -0.79 [-4.72, +3.14] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +12.30 [+6.91, +17.50] | +17.13 [+11.94, +22.38] | +7.46 [-1.69, +16.54] | +15.09 [+10.53, +19.65] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -5.03 [-9.31, -0.73] | -2.59 [-6.35, +1.22] | -7.46 [-15.23, +0.00] | -3.62 [-7.08, -0.16] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -3.33 [-7.77, +1.07] | +3.78 [-0.20, +7.92] | -10.45 [-18.46, -2.70] | +0.79 [-2.83, +4.40] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -1.69 [-3.59, +0.35] | -6.37 [-9.07, -3.64] | +2.99 [+0.69, +6.20] | -4.40 [-6.60, -2.20] |

| Backbone | Policy | Invalid | Macro-F1 |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0.00 [0.00, 0.00] | 71.23 [67.19, 75.12] |
| MedGemma-4B | CausalDDx-v1 | 0.79 [0.16, 1.57] | 67.91 [63.86, 71.72] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0.79 [0.16, 1.57] | 68.52 [64.59, 72.20] |

| Backbone | Policy | Reference | Invalid | Macro-F1 |
| --- | --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.00 [+0.00, +0.00] | +1.01 [-1.19, +3.28] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -0.79 [-1.57, -0.16] | +0.95 [-2.50, +4.39] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -0.79 [-1.57, -0.16] | +0.34 [-2.70, +3.24] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.00 [+0.00, +0.00] | +7.48 [+3.94, +11.08] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +0.00 [+0.00, +0.00] | +8.31 [+4.38, +12.30] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | -2.07 [-4.42, +0.24] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.63 [+0.00, +1.42] | -0.09 [-4.64, +4.35] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -7.08 [-9.28, -4.87] | +11.37 [+6.86, +15.88] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.63 [+0.00, +1.42] | -3.97 [-7.63, -0.30] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +0.00 [-0.94, +0.94] | -0.61 [-4.36, +3.15] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.63 [+0.16, +1.26] | -3.36 [-5.46, -1.24] |

### RFMiD screening · Screened cohort · C2a · 636 observations in 636 groups

ID order 77b6a9f4188aa770156fc92067561c0f2c1da3cba6ff3b6428f5daaff75c5a96. Group order 32681ef372d0c50d4174aafdecce87d87e3b5e0895eb017ad7c888c34fef6b70. Draws d7e95077544eb66be9fee3dd5d59355dca075a5bbdb7b920421db0dfef6ec5a3.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-v1 | 5 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 5 | 0 | 0 | 0 |

| Backbone | Policy | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 82.89 [79.65, 85.98] | 95.41 [94.17, 96.54] | 38.81 [21.26, 49.64] | 90.04 [90.00, 90.59] |
| MedGemma-4B | CausalDDx-v1 | 88.78 [86.16, 91.18] | 97.10 [96.19, 97.87] | 52.24 [39.39, 67.55] | 90.44 [90.00, 90.98] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 89.87 [87.36, 92.15] | 97.41 [96.57, 98.12] | 58.21 [45.77, 72.26] | 90.04 [90.00, 90.79] |

| Backbone | Policy | Reference | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.96 [-0.04, +1.97] | +0.27 [+0.00, +0.55] | +2.24 [-4.07, +13.28] | +0.00 [-0.41, +0.41] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.83 [-0.25, +1.92] | +0.21 [-0.08, +0.52] | +2.24 [-7.26, +11.41] | -0.40 [-0.79, +1.02] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -0.27 [-1.34, +0.73] | -0.10 [-0.40, +0.17] | -3.73 [-14.05, +5.69] | +0.00 [-0.60, +1.17] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.65 [-1.30, +2.64] | +0.31 [-0.23, +0.88] | +6.72 [-10.83, +15.04] | +0.00 [-0.41, +0.41] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -1.83 [-4.01, +0.37] | -0.41 [-1.03, +0.19] | -2.99 [-20.66, +7.08] | +0.00 [-0.41, +0.41] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -3.17 [-4.89, -1.58] | -0.85 [-1.34, -0.40] | -10.45 [-25.17, -1.63] | +0.00 [-0.41, +0.41] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +6.18 [+3.95, +8.52] | +1.63 [+0.99, +2.35] | +23.88 [+12.31, +38.18] | +0.40 [-0.40, +0.80] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +3.64 [+1.22, +6.17] | +1.17 [+0.48, +1.95] | +2.99 [-9.18, +17.65] | +0.40 [-0.40, +0.80] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -1.75 [-2.89, -0.66] | -0.47 [-0.80, -0.17] | -11.94 [-20.69, +0.00] | +0.40 [-0.61, +0.78] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -1.10 [-2.31, +0.07] | -0.31 [-0.66, +0.01] | -5.97 [-16.51, +4.38] | +0.40 [-0.60, +0.80] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -0.65 [-1.21, -0.14] | -0.16 [-0.31, -0.02] | -5.97 [-11.27, +2.33] | +0.00 [-0.62, +0.60] |

| Backbone | Policy | Empty obs |
| --- | --- | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-v1 | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0.00 [0.00, 0.00] |

| Backbone | Policy | Reference | Empty obs |
| --- | --- | --- | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -20.13 [-23.43, -17.14] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |

### RFMiD findings · Official cohort · Raw · 15,360 observations in 640 groups

ID order 8ab3d4263807a645ef82e2ebdef6355b274b535d82a477f184f782c1590ec21c. Group order a1ba80846e2e491260f34fd6edecf600852dbfc5ce9b8133c287b0bbb4a1a3bf. Draws 20c0c0452919931e65e3072027f7dff2e58294aaa339750093233fee11577205.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-v1 | 0 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0 | 0 | 0 | — |

| Backbone | Policy | Pos. F1 | Neg. Spec. | Acc | BAcc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 24.31 [22.89, 25.76] | 82.69 [81.86, 83.52] | 82.08 [81.27, 82.89] | 75.45 [73.63, 77.24] |
| MedGemma-4B | CausalDDx-v1 | 9.81 [8.50, 11.22] | 85.70 [84.22, 87.17] | 83.01 [81.55, 84.45] | 53.81 [52.26, 55.45] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 9.10 [7.60, 10.71] | 90.58 [89.47, 91.65] | 87.39 [86.29, 88.46] | 52.77 [51.46, 54.14] |

| Backbone | Policy | Reference | Pos. F1 | Neg. Spec. | Acc | BAcc |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -0.38 [-0.76, +0.01] | -0.49 [-0.69, -0.30] | -0.46 [-0.65, -0.27] | -0.09 [-0.65, +0.47] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.20 [-0.95, +1.31] | +6.32 [+5.60, +7.04] | +5.76 [+5.07, +6.44] | -0.39 [-1.47, +0.62] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.91 [+0.12, +1.78] | +1.44 [+1.12, +1.78] | +1.37 [+1.06, +1.70] | +0.64 [+0.01, +1.32] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -1.25 [-1.98, -0.48] | -3.21 [-3.54, -2.90] | -2.79 [-3.11, -2.49] | +1.71 [+0.76, +2.75] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +0.53 [-0.00, +1.06] | +0.95 [+0.69, +1.22] | +0.86 [+0.60, +1.12] | -0.14 [-0.92, +0.62] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -2.85 [-3.93, -1.75] | -5.80 [-6.24, -5.38] | -5.07 [-5.50, -4.65] | +2.81 [+1.61, +4.10] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -0.12 [-0.92, +0.73] | -3.36 [-3.88, -2.87] | -3.07 [-3.56, -2.59] | +0.17 [-0.67, +1.05] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +1.98 [+0.55, +3.44] | -8.37 [-9.24, -7.50] | -7.50 [-8.32, -6.69] | +1.99 [+0.73, +3.32] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.81 [-0.18, +1.88] | -5.15 [-5.76, -4.57] | -4.62 [-5.20, -4.07] | +1.13 [+0.13, +2.20] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +0.71 [-0.25, +1.73] | -4.88 [-5.45, -4.31] | -4.38 [-4.92, -3.85] | +1.03 [+0.08, +2.08] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.10 [-0.18, +0.45] | -0.27 [-0.44, -0.11] | -0.24 [-0.40, -0.08] | +0.10 [-0.14, +0.39] |

| Backbone | Policy | Invalid | Pos. Recall |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0.00 [0.00, 0.00] | 68.21 [64.65, 71.68] |
| MedGemma-4B | CausalDDx-v1 | 0.00 [0.00, 0.00] | 21.91 [18.78, 25.12] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0.00 [0.00, 0.00] | 14.97 [12.22, 17.85] |

| Backbone | Policy | Reference | Invalid | Pos. Recall |
| --- | --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.00 [+0.00, +0.00] | +0.31 [-0.78, +1.42] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.00 [+0.00, +0.00] | -7.10 [-9.25, -5.12] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.00 [+0.00, +0.00] | -0.15 [-1.43, +1.22] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.00 [+0.00, +0.00] | +6.64 [+4.75, +8.71] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +0.00 [+0.00, +0.00] | -1.23 [-2.78, +0.30] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +11.42 [+9.08, +13.95] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.00 [+0.00, +0.00] | +3.70 [+2.05, +5.46] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +0.00 [+0.00, +0.00] | +12.35 [+9.91, +14.95] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +7.41 [+5.46, +9.52] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +0.00 [+0.00, +0.00] | +6.94 [+5.07, +9.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.46 [+0.00, +1.07] |

### RFMiD findings · Official cohort · Structured · 15,360 observations in 640 groups

ID order 8ab3d4263807a645ef82e2ebdef6355b274b535d82a477f184f782c1590ec21c. Group order a1ba80846e2e491260f34fd6edecf600852dbfc5ce9b8133c287b0bbb4a1a3bf. Draws 20c0c0452919931e65e3072027f7dff2e58294aaa339750093233fee11577205.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-v1 | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0 | 0 | 0 | 0 |

| Backbone | Policy | Pos. F1 | Neg. Spec. | Acc | BAcc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 26.49 [24.87, 28.12] | 86.19 [85.47, 86.93] | 85.22 [84.50, 85.95] | 74.66 [72.86, 76.44] |
| MedGemma-4B | CausalDDx-v1 | 9.20 [7.46, 11.01] | 93.83 [93.02, 94.61] | 90.36 [89.51, 91.18] | 52.70 [51.55, 53.91] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 9.12 [7.24, 11.05] | 95.15 [94.48, 95.80] | 91.56 [90.85, 92.25] | 52.59 [51.50, 53.73] |

| Backbone | Policy | Reference | Pos. F1 | Neg. Spec. | Acc | BAcc |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -0.79 [-1.18, -0.37] | -1.01 [-1.21, -0.82] | -0.92 [-1.11, -0.73] | +0.11 [-0.29, +0.60] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +1.46 [+0.58, +2.36] | +0.55 [+0.30, +0.80] | +0.58 [+0.34, +0.83] | +0.89 [+0.34, +1.47] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +1.54 [+0.47, +2.67] | -0.77 [-0.99, -0.56] | -0.62 [-0.84, -0.42] | +1.00 [+0.35, +1.68] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -0.01 [-0.67, +0.67] | -1.03 [-1.27, -0.79] | -0.84 [-1.07, -0.61] | +1.26 [+0.50, +2.08] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +1.80 [+1.03, +2.51] | +3.17 [+2.86, +3.49] | +2.81 [+2.51, +3.13] | -1.04 [-2.04, -0.16] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -2.26 [-3.31, -1.20] | -3.68 [-4.02, -3.34] | -3.20 [-3.54, -2.86] | +2.02 [+0.93, +3.15] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -0.59 [-1.30, +0.12] | -0.67 [-0.94, -0.41] | -0.64 [-0.90, -0.40] | -0.34 [-0.77, +0.11] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +3.23 [+2.04, +4.45] | +2.46 [+1.94, +3.01] | +2.46 [+1.96, +2.98] | +2.46 [+1.64, +3.30] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.31 [-0.53, +1.26] | -1.22 [-1.46, -0.97] | -1.09 [-1.33, -0.86] | +0.24 [-0.27, +0.82] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +0.08 [-0.73, +0.98] | -1.33 [-1.59, -1.07] | -1.20 [-1.45, -0.96] | +0.11 [-0.38, +0.66] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.23 [-0.20, +0.72] | +0.11 [-0.01, +0.23] | +0.11 [-0.01, +0.23] | +0.13 [-0.12, +0.41] |

| Backbone | Policy | Invalid | Pos. Recall |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0.00 [0.00, 0.00] | 63.12 [59.62, 66.56] |
| MedGemma-4B | CausalDDx-v1 | 0.00 [0.00, 0.00] | 11.57 [9.20, 14.07] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0.00 [0.00, 0.00] | 10.03 [7.80, 12.37] |

| Backbone | Policy | Reference | Invalid | Pos. Recall |
| --- | --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.00 [+0.00, +0.00] | +1.23 [+0.46, +2.17] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.00 [+0.00, +0.00] | +1.23 [+0.15, +2.38] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.00 [+0.00, +0.00] | +2.78 [+1.49, +4.13] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.00 [+0.00, +0.00] | +3.55 [+2.06, +5.18] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +0.00 [+0.00, +0.00] | -5.25 [-7.20, -3.50] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +7.72 [+5.56, +9.93] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [-0.87, +0.89] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -3.80 [-4.32, -3.33] | +2.47 [+0.92, +4.12] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +1.70 [+0.65, +2.83] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +0.00 [+0.00, +0.00] | +1.54 [+0.60, +2.63] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.15 [-0.32, +0.73] |

### RFMiD findings · Screened cohort · Raw · 15,264 observations in 636 groups

ID order f0adfc87b50c894905db4c36a7dc450e6e16476a93d4a30524fe3b79ac3e82dd. Group order 2edd60d3c9d5721ee42d183378595dcff5e29165e9404417b5334a61968d5b5e. Draws 79110370ef8c21664d67a31b193119c5d5cec33832ca6dc9f6add894e41ab77b.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-v1 | 0 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0 | 0 | 0 | — |

| Backbone | Policy | Pos. F1 | Neg. Spec. | Acc | BAcc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 24.34 [22.91, 25.80] | 82.72 [81.90, 83.56] | 82.12 [81.31, 82.95] | 75.55 [73.74, 77.33] |
| MedGemma-4B | CausalDDx-v1 | 9.79 [8.47, 11.18] | 85.65 [84.12, 87.14] | 82.97 [81.47, 84.44] | 53.81 [52.24, 55.47] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 9.05 [7.49, 10.68] | 90.54 [89.42, 91.63] | 87.36 [86.24, 88.46] | 52.75 [51.42, 54.16] |

| Backbone | Policy | Reference | Pos. F1 | Neg. Spec. | Acc | BAcc |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -0.38 [-0.78, +0.02] | -0.49 [-0.69, -0.29] | -0.46 [-0.65, -0.27] | -0.09 [-0.66, +0.50] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.17 [-0.97, +1.25] | +6.34 [+5.62, +7.08] | +5.77 [+5.10, +6.47] | -0.41 [-1.49, +0.60] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.91 [+0.11, +1.75] | +1.45 [+1.12, +1.79] | +1.38 [+1.07, +1.71] | +0.65 [-0.00, +1.33] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -1.26 [-2.00, -0.47] | -3.21 [-3.54, -2.90] | -2.80 [-3.11, -2.49] | +1.74 [+0.77, +2.80] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +0.52 [-0.01, +1.04] | +0.94 [+0.68, +1.21] | +0.85 [+0.60, +1.11] | -0.15 [-0.93, +0.61] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -2.81 [-3.92, -1.69] | -5.77 [-6.21, -5.34] | -5.04 [-5.47, -4.63] | +2.88 [+1.65, +4.19] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -0.12 [-0.95, +0.74] | -3.39 [-3.89, -2.89] | -3.09 [-3.56, -2.62] | +0.18 [-0.69, +1.08] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +1.92 [+0.50, +3.37] | -8.38 [-9.28, -7.52] | -7.51 [-8.34, -6.70] | +1.96 [+0.72, +3.28] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.84 [-0.18, +1.93] | -5.16 [-5.76, -4.58] | -4.63 [-5.20, -4.08] | +1.16 [+0.15, +2.23] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +0.74 [-0.22, +1.78] | -4.89 [-5.46, -4.34] | -4.39 [-4.93, -3.87] | +1.06 [+0.07, +2.11] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.10 [-0.18, +0.46] | -0.27 [-0.45, -0.10] | -0.24 [-0.41, -0.08] | +0.10 [-0.14, +0.40] |

| Backbone | Policy | Invalid | Pos. Recall |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0.00 [0.00, 0.00] | 68.38 [64.79, 71.86] |
| MedGemma-4B | CausalDDx-v1 | 0.00 [0.00, 0.00] | 21.96 [18.86, 25.29] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0.00 [0.00, 0.00] | 14.95 [12.18, 17.88] |

| Backbone | Policy | Reference | Invalid | Pos. Recall |
| --- | --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.00 [+0.00, +0.00] | +0.31 [-0.78, +1.45] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.00 [+0.00, +0.00] | -7.17 [-9.27, -5.17] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.00 [+0.00, +0.00] | -0.16 [-1.46, +1.23] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.00 [+0.00, +0.00] | +6.70 [+4.76, +8.80] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +0.00 [+0.00, +0.00] | -1.25 [-2.80, +0.31] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +11.53 [+9.10, +14.12] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.00 [+0.00, +0.00] | +3.74 [+2.06, +5.49] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +0.00 [+0.00, +0.00] | +12.31 [+9.90, +14.84] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +7.48 [+5.48, +9.60] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +0.00 [+0.00, +0.00] | +7.01 [+5.05, +9.05] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.47 [+0.00, +1.08] |

### RFMiD findings · Screened cohort · Structured · 15,264 observations in 636 groups

ID order f0adfc87b50c894905db4c36a7dc450e6e16476a93d4a30524fe3b79ac3e82dd. Group order 2edd60d3c9d5721ee42d183378595dcff5e29165e9404417b5334a61968d5b5e. Draws 79110370ef8c21664d67a31b193119c5d5cec33832ca6dc9f6add894e41ab77b.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-v1 | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0 | 0 | 0 | 0 |

| Backbone | Policy | Pos. F1 | Neg. Spec. | Acc | BAcc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 26.50 [24.90, 28.14] | 86.21 [85.48, 86.96] | 85.25 [84.51, 86.00] | 74.73 [72.92, 76.54] |
| MedGemma-4B | CausalDDx-v1 | 9.13 [7.32, 10.96] | 93.81 [92.97, 94.60] | 90.35 [89.49, 91.16] | 52.67 [51.49, 53.89] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 9.04 [7.14, 10.98] | 95.14 [94.47, 95.79] | 91.56 [90.83, 92.25] | 52.56 [51.47, 53.70] |

| Backbone | Policy | Reference | Pos. F1 | Neg. Spec. | Acc | BAcc |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -0.79 [-1.17, -0.37] | -1.01 [-1.21, -0.82] | -0.92 [-1.11, -0.73] | +0.12 [-0.28, +0.59] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +1.33 [+0.48, +2.22] | +0.55 [+0.30, +0.81] | +0.57 [+0.33, +0.82] | +0.82 [+0.27, +1.39] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +1.43 [+0.39, +2.54] | -0.79 [-1.02, -0.57] | -0.64 [-0.86, -0.43] | +0.93 [+0.30, +1.60] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -0.01 [-0.67, +0.68] | -1.04 [-1.27, -0.81] | -0.85 [-1.08, -0.62] | +1.27 [+0.51, +2.10] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +1.77 [+1.02, +2.49] | +3.15 [+2.85, +3.46] | +2.79 [+2.50, +3.11] | -1.08 [-2.05, -0.14] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -2.25 [-3.29, -1.18] | -3.68 [-4.02, -3.34] | -3.20 [-3.54, -2.86] | +2.05 [+0.96, +3.20] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -0.48 [-1.16, +0.20] | -0.68 [-0.95, -0.43] | -0.65 [-0.90, -0.40] | -0.26 [-0.68, +0.16] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +3.13 [+1.97, +4.33] | +2.48 [+1.96, +3.02] | +2.47 [+1.98, +2.99] | +2.41 [+1.59, +3.23] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.20 [-0.62, +1.11] | -1.22 [-1.47, -0.98] | -1.10 [-1.34, -0.87] | +0.17 [-0.33, +0.73] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +0.09 [-0.73, +0.99] | -1.33 [-1.60, -1.08] | -1.21 [-1.46, -0.97] | +0.11 [-0.39, +0.67] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.11 [-0.27, +0.50] | +0.12 [-0.01, +0.25] | +0.11 [+0.00, +0.23] | +0.06 [-0.16, +0.28] |

| Backbone | Policy | Invalid | Pos. Recall |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0.00 [0.00, 0.00] | 63.24 [59.73, 66.77] |
| MedGemma-4B | CausalDDx-v1 | 0.00 [0.00, 0.00] | 11.53 [9.12, 14.04] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0.00 [0.00, 0.00] | 9.97 [7.72, 12.32] |

| Backbone | Policy | Reference | Invalid | Pos. Recall |
| --- | --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.00 [+0.00, +0.00] | +1.25 [+0.47, +2.17] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.00 [+0.00, +0.00] | +1.09 [+0.00, +2.22] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.00 [+0.00, +0.00] | +2.65 [+1.39, +4.01] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.00 [+0.00, +0.00] | +3.58 [+2.07, +5.21] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +0.00 [+0.00, +0.00] | -5.30 [-7.20, -3.47] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +7.79 [+5.60, +10.06] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.16 [-0.63, +0.96] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -3.81 [-4.34, -3.32] | +2.34 [+0.77, +3.91] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +1.56 [+0.61, +2.65] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +0.00 [+0.00, +0.00] | +1.56 [+0.61, +2.65] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.00 [-0.46, +0.47] |

### BUSI diagnosis · Official cohort · Raw · 780 observations in 611 groups

ID order c4ab0dc1dee7c600c058c2aac3572bad5e58345b0b253b487b68cc0bc4dca3e9. Group order b2a65c1b16cf48b7bbb414c38da98ba898c4a756f06bbb7040cbf6d112755b5b. Draws dc04c9931cc7387016695aeb3ff4a3cadac36b526f71671eb046b1dcdb6cbf05.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 68 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-v1 | 3 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 27 | 0 | 0 | — |

| Backbone | Policy | BAcc | Mal. Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 47.98 [43.96, 51.99] | 90.00 [85.39, 94.21] | 41.35 [31.13, 51.82] | 38.33 [34.44, 42.33] |
| MedGemma-4B | CausalDDx-v1 | 33.50 [33.18, 33.93] | 0.95 [0.00, 2.45] | 0.00 [0.00, 0.00] | 56.03 [51.73, 60.34] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 33.93 [32.90, 35.13] | 4.76 [1.90, 8.21] | 0.00 [0.00, 0.00] | 55.64 [51.39, 59.92] |

| Backbone | Policy | Reference | BAcc | Mal. Sens. | Normal Spec. | Acc |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +6.10 [+3.83, +8.37] | -0.48 [-2.93, +1.98] | -5.26 [-9.92, -1.00] | +12.44 [+9.55, +15.48] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +2.81 [+1.35, +4.40] | +10.48 [+6.31, +15.15] | +0.00 [+0.00, +0.00] | +1.67 [+0.25, +3.22] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +2.37 [+1.11, +3.76] | +6.67 [+3.47, +10.40] | +0.00 [+0.00, +0.00] | +2.05 [+0.64, +3.51] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -4.16 [-6.26, -1.96] | +0.95 [-1.66, +3.68] | +6.02 [+2.27, +10.42] | -9.62 [-12.41, -6.98] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -3.84 [-6.45, -1.19] | +0.00 [-3.69, +3.50] | +9.77 [+4.76, +15.49] | -10.26 [-13.32, -7.28] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -3.24 [-5.52, -0.81] | -1.90 [-4.64, +0.52] | +7.52 [+3.03, +12.93] | -7.82 [-10.58, -5.13] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -3.30 [-5.08, -1.65] | -13.33 [-18.35, -8.72] | +0.00 [+0.00, +0.00] | -1.67 [-3.44, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +13.11 [+11.17, +15.10] | -0.48 [-2.64, +1.51] | +0.00 [+0.00, +0.00] | +22.18 [+18.77, +25.77] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -0.28 [-1.43, +0.75] | -3.81 [-7.04, -1.33] | +0.00 [+0.00, +0.00] | +0.64 [-0.52, +1.84] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -0.43 [-1.59, +0.55] | -3.81 [-7.04, -1.33] | +0.00 [+0.00, +0.00] | +0.38 [-0.78, +1.54] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.15 [-0.22, +0.53] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.26 [-0.38, +0.90] |

| Backbone | Policy | Benign Recall | Invalid | Macro-F1 | Nonmalignant Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 12.59 [8.97, 16.53] | 8.72 [6.61, 11.11] | 37.72 [33.57, 41.86] | 38.77 [33.89, 43.70] |
| MedGemma-4B | CausalDDx-v1 | 99.54 [98.82, 100.00] | 0.38 [0.00, 0.89] | 24.57 [23.13, 26.08] | 99.47 [98.79, 100.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 97.03 [95.33, 98.51] | 3.46 [2.18, 4.84] | 27.00 [24.81, 29.40] | 96.67 [95.06, 98.16] |

| Backbone | Policy | Reference | Benign Recall | Invalid | Macro-F1 | Nonmalignant Spec. |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +24.03 [+19.62, +28.74] | -6.67 [-8.63, -4.90] | +11.14 [+8.32, +13.98] | +8.07 [+4.98, +11.35] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -2.06 [-3.76, -0.65] | +0.00 [-0.51, +0.52] | +6.05 [+3.63, +8.60] | -1.40 [-2.75, -0.18] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.46 [-1.47, +2.38] | -3.08 [-4.36, -1.88] | +3.63 [+1.74, +5.69] | +1.40 [-0.35, +3.17] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -19.45 [-23.75, -15.35] | +2.56 [+0.91, +4.26] | -9.58 [-12.30, -6.80] | -4.21 [-7.12, -1.37] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -21.28 [-25.92, -16.86] | +5.00 [+3.10, +6.91] | -9.13 [-12.30, -5.95] | -3.51 [-7.02, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -15.33 [-19.72, -11.16] | +3.97 [+2.42, +5.60] | -7.33 [-10.29, -4.35] | +0.18 [-2.80, +3.20] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +3.43 [+1.64, +5.52] | -1.03 [-2.03, -0.13] | -7.43 [-10.08, -4.83] | +2.81 [+1.26, +4.59] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +39.82 [+34.42, +45.53] | -41.54 [-45.72, -37.52] | +3.96 [+1.99, +5.98] | +40.88 [+35.92, +45.94] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +2.97 [+1.36, +4.80] | -2.82 [-4.18, -1.56] | -2.29 [-4.27, -0.61] | +3.33 [+1.74, +5.06] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +2.52 [+0.98, +4.26] | -3.08 [-4.48, -1.74] | -2.43 [-4.43, -0.75] | +2.81 [+1.26, +4.42] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.46 [-0.65, +1.60] | +0.26 [-0.63, +1.16] | +0.14 [-0.08, +0.37] | +0.53 [-0.52, +1.58] |

### BUSI diagnosis · Official cohort · Structured · 780 observations in 611 groups

ID order c4ab0dc1dee7c600c058c2aac3572bad5e58345b0b253b487b68cc0bc4dca3e9. Group order b2a65c1b16cf48b7bbb414c38da98ba898c4a756f06bbb7040cbf6d112755b5b. Draws dc04c9931cc7387016695aeb3ff4a3cadac36b526f71671eb046b1dcdb6cbf05.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-v1 | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0 | 0 | 0 | 0 |

| Backbone | Policy | BAcc | Mal. Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 46.68 [44.41, 48.84] | 91.90 [88.05, 95.45] | 0.75 [0.00, 2.54] | 51.41 [47.41, 55.43] |
| MedGemma-4B | CausalDDx-v1 | 34.40 [30.58, 38.17] | 0.48 [0.00, 1.54] | 54.89 [44.64, 64.79] | 36.28 [32.32, 40.18] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 33.68 [32.90, 34.52] | 2.86 [0.92, 5.31] | 0.00 [0.00, 0.00] | 55.77 [51.47, 60.03] |

| Backbone | Policy | Reference | BAcc | Mal. Sens. | Normal Spec. | Acc |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +1.76 [+0.10, +3.62] | +0.48 [-1.02, +2.13] | +5.26 [+1.49, +10.00] | +0.77 [-0.88, +2.43] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -0.97 [-4.73, +2.88] | +0.95 [+0.00, +2.44] | -54.89 [-64.79, -44.64] | +19.49 [+14.41, +24.43] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -0.25 [-0.92, +0.35] | -1.43 [-3.26, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [-0.73, +0.76] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -3.46 [-5.91, -1.06] | +3.81 [+0.00, +7.88] | -5.26 [-9.77, -1.53] | -4.87 [-7.64, -2.07] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -4.07 [-7.28, -0.98] | +9.05 [+4.31, +14.16] | -12.78 [-20.00, -6.72] | -4.49 [-7.56, -1.39] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.21 [-1.41, +1.79] | -2.38 [-4.61, -0.49] | -2.26 [-5.77, +0.83] | +1.92 [+0.13, +3.71] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.89 [-2.99, +4.65] | -0.95 [-2.48, +0.00] | +54.89 [+44.64, +64.79] | -19.62 [-24.57, -14.60] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +1.22 [-2.62, +4.98] | +0.48 [+0.00, +1.54] | +54.89 [+44.64, +64.79] | -19.49 [-24.46, -14.40] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.56 [-3.35, +4.34] | -2.86 [-5.29, -0.92] | +54.89 [+44.64, +64.79] | -19.62 [-24.60, -14.50] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +0.72 [-3.18, +4.48] | -2.38 [-4.65, -0.49] | +54.89 [+44.64, +64.79] | -19.49 [-24.46, -14.47] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -0.16 [-0.63, +0.23] | -0.48 [-1.53, +0.00] | +0.00 [+0.00, +0.00] | -0.13 [-0.75, +0.39] |

| Backbone | Policy | Benign Recall | Invalid | Macro-F1 | Nonmalignant Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 47.37 [41.75, 52.76] | 0.00 [0.00, 0.00] | 37.97 [35.10, 40.76] | 45.26 [40.50, 50.08] |
| MedGemma-4B | CausalDDx-v1 | 47.83 [42.38, 53.29] | 0.00 [0.00, 0.00] | 26.52 [23.61, 29.41] | 99.65 [99.10, 100.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 98.17 [96.76, 99.31] | 0.00 [0.00, 0.00] | 25.61 [23.80, 27.54] | 99.30 [98.53, 99.83] |

| Backbone | Policy | Reference | Benign Recall | Invalid | Macro-F1 | Nonmalignant Spec. |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -0.46 [-2.95, +1.95] | +0.00 [+0.00, +0.00] | +3.33 [+0.68, +6.24] | +0.35 [-1.79, +2.48] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +51.03 [+45.56, +56.43] | +0.00 [+0.00, +0.00] | -1.74 [-5.04, +1.49] | +0.18 [-0.36, +0.84] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.69 [-0.23, +1.79] | +0.00 [+0.00, +0.00] | -0.84 [-2.02, +0.12] | +0.53 [+0.00, +1.22] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -8.92 [-13.25, -4.50] | +0.00 [+0.00, +0.00] | -6.13 [-9.38, -3.03] | -7.19 [-10.89, -3.51] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -8.47 [-12.79, -3.99] | +0.00 [+0.00, +0.00] | -8.94 [-12.97, -5.02] | -9.47 [-13.31, -5.62] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +5.26 [+2.51, +8.11] | +0.00 [+0.00, +0.00] | +0.08 [-2.43, +2.53] | +6.84 [+4.26, +9.55] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -51.26 [-56.60, -45.70] | +0.00 [+0.00, +0.00] | +1.72 [-1.49, +4.97] | -0.35 [-0.90, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -51.72 [-57.11, -46.25] | -0.26 [-0.65, +0.00] | +2.65 [-0.51, +5.89] | +0.00 [-0.70, +0.70] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -50.34 [-55.73, -44.87] | +0.00 [+0.00, +0.00] | +0.59 [-2.88, +4.02] | +0.18 [-0.36, +0.80] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -50.34 [-55.79, -44.81] | +0.00 [+0.00, +0.00] | +0.91 [-2.48, +4.31] | +0.35 [-0.34, +1.08] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.00 [-0.92, +0.93] | +0.00 [+0.00, +0.00] | -0.32 [-1.05, +0.11] | -0.18 [-0.55, +0.00] |

### BUSI diagnosis · Official cohort · C2a · 780 observations in 611 groups

ID order c4ab0dc1dee7c600c058c2aac3572bad5e58345b0b253b487b68cc0bc4dca3e9. Group order b2a65c1b16cf48b7bbb414c38da98ba898c4a756f06bbb7040cbf6d112755b5b. Draws dc04c9931cc7387016695aeb3ff4a3cadac36b526f71671eb046b1dcdb6cbf05.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-v1 | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0 | 0 | 0 | 0 |

| Backbone | Policy | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 82.75 [79.24, 86.11] | 62.78 [55.80, 69.89] | 53.86 [43.75, 63.61] | 90.00 [90.00, 91.40] |
| MedGemma-4B | CausalDDx-v1 | 59.81 [54.85, 64.72] | 32.84 [27.68, 39.84] | 16.32 [10.48, 25.09] | 90.00 [90.00, 91.40] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 63.22 [58.26, 68.01] | 38.75 [32.56, 46.74] | 21.23 [13.79, 26.76] | 90.00 [90.00, 91.43] |

| Backbone | Policy | Reference | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.15 [-0.44, +0.76] | +2.32 [+0.06, +4.63] | +0.35 [-6.07, +2.46] | +0.00 [-0.97, +0.98] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +3.33 [-0.76, +7.42] | +10.09 [+5.12, +15.00] | +1.40 [-8.88, +9.56] | +0.00 [-1.00, +1.00] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -0.08 [-3.36, +3.21] | +4.18 [+0.09, +8.05] | -3.51 [-10.03, +4.74] | +0.00 [-1.01, +1.00] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -0.16 [-1.81, +1.51] | -0.22 [-5.91, +4.28] | +0.88 [-5.49, +8.58] | +0.00 [-1.00, +1.00] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +3.49 [+1.51, +5.55] | +6.29 [+1.14, +10.73] | +4.56 [-1.81, +16.41] | +0.00 [-1.01, +0.99] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.50 [-0.30, +1.29] | +0.03 [-2.52, +2.49] | +2.11 [-3.89, +5.57] | +0.00 [-0.98, +0.99] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.86 [-3.88, +5.62] | -7.23 [-12.54, -1.92] | +4.04 [-3.90, +13.27] | +0.00 [-0.99, +1.00] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +0.01 [-4.11, +4.23] | -3.79 [-8.17, +1.06] | -1.93 [-11.26, +7.76] | +0.00 [-1.00, +1.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -4.60 [-7.27, -1.82] | -7.07 [-10.96, -3.46] | -4.91 [-11.36, +3.41] | +0.00 [-1.00, +1.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -3.41 [-6.15, -0.57] | -5.91 [-10.05, -2.28] | -4.91 [-10.50, +3.87] | +0.00 [-1.01, +1.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -1.19 [-2.52, +0.01] | -1.16 [-3.09, +0.94] | +0.00 [-4.01, +3.02] | +0.00 [-0.99, +1.00] |

| Backbone | Policy | Empty obs |
| --- | --- | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-v1 | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0.00 [0.00, 0.00] |

| Backbone | Policy | Reference | Empty obs |
| --- | --- | --- | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -0.13 [-0.39, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -0.38 [-0.90, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |

### BUSI diagnosis · Screened cohort · Raw · 779 observations in 610 groups

ID order 28b844b521d27ee42bd314a62e9086e3cdadea2d3ffcb05673abdc1a84ead86f. Group order dd4d9660002c8b24da67923e3d2113700fe05456965b09ce18e2ed9a5e7f1d79. Draws 1b4733d2bfb308d9f0f8aef5a8ec3fa7bedec7f26f2d794c923b723cc2f8c372.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 68 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-v1 | 3 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 27 | 0 | 0 | — |

| Backbone | Policy | BAcc | Mal. Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 47.99 [44.03, 52.06] | 90.00 [85.32, 94.17] | 41.35 [31.11, 52.00] | 38.38 [34.62, 42.30] |
| MedGemma-4B | CausalDDx-v1 | 33.50 [33.18, 33.93] | 0.95 [0.00, 2.49] | 0.00 [0.00, 0.00] | 55.97 [51.68, 60.21] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 33.93 [32.89, 35.13] | 4.76 [1.93, 8.15] | 0.00 [0.00, 0.00] | 55.58 [51.31, 59.84] |

| Backbone | Policy | Reference | BAcc | Mal. Sens. | Normal Spec. | Acc |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +6.11 [+3.83, +8.41] | -0.48 [-2.98, +1.96] | -5.26 [-9.84, -1.32] | +12.45 [+9.56, +15.43] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +2.80 [+1.34, +4.38] | +10.48 [+6.39, +15.05] | +0.00 [+0.00, +0.00] | +1.67 [+0.24, +3.20] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +2.38 [+1.13, +3.72] | +6.67 [+3.52, +10.28] | +0.00 [+0.00, +0.00] | +2.05 [+0.64, +3.50] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -4.18 [-6.27, -2.00] | +0.95 [-1.56, +3.67] | +6.02 [+2.29, +10.40] | -9.63 [-12.40, -6.94] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -3.85 [-6.47, -1.19] | +0.00 [-3.69, +3.40] | +9.77 [+4.72, +15.56] | -10.27 [-13.39, -7.19] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -3.25 [-5.56, -0.78] | -1.90 [-4.62, +0.52] | +7.52 [+3.05, +12.86] | -7.83 [-10.59, -5.05] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -3.30 [-5.05, -1.65] | -13.33 [-18.34, -8.79] | +0.00 [+0.00, +0.00] | -1.67 [-3.41, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +13.14 [+11.16, +15.09] | -0.48 [-2.62, +1.51] | +0.00 [+0.00, +0.00] | +22.21 [+18.75, +25.81] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -0.28 [-1.43, +0.75] | -3.81 [-6.97, -1.33] | +0.00 [+0.00, +0.00] | +0.64 [-0.53, +1.83] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -0.43 [-1.56, +0.58] | -3.81 [-6.97, -1.33] | +0.00 [+0.00, +0.00] | +0.39 [-0.78, +1.54] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.15 [-0.22, +0.53] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.26 [-0.38, +0.90] |

| Backbone | Policy | Benign Recall | Invalid | Macro-F1 | Nonmalignant Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 12.61 [9.03, 16.49] | 8.73 [6.59, 11.04] | 37.76 [33.66, 41.80] | 38.84 [34.03, 43.58] |
| MedGemma-4B | CausalDDx-v1 | 99.54 [98.82, 100.00] | 0.39 [0.00, 0.90] | 24.56 [23.11, 26.05] | 99.47 [98.79, 100.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 97.02 [95.30, 98.55] | 3.47 [2.19, 4.86] | 26.98 [24.75, 29.39] | 96.66 [95.04, 98.16] |

| Backbone | Policy | Reference | Benign Recall | Invalid | Macro-F1 | Nonmalignant Spec. |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +24.08 [+19.60, +28.88] | -6.68 [-8.62, -4.88] | +11.16 [+8.35, +13.94] | +8.08 [+4.92, +11.28] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -2.06 [-3.82, -0.49] | +0.00 [-0.51, +0.52] | +6.05 [+3.66, +8.53] | -1.41 [-2.81, -0.18] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.46 [-1.55, +2.36] | -3.08 [-4.39, -1.89] | +3.63 [+1.78, +5.66] | +1.41 [-0.35, +3.16] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -19.50 [-23.89, -15.32] | +2.57 [+1.00, +4.30] | -9.59 [-12.30, -6.85] | -4.22 [-7.17, -1.31] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -21.33 [-26.08, -16.67] | +5.01 [+3.10, +6.94] | -9.14 [-12.34, -5.94] | -3.51 [-6.94, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -15.37 [-19.86, -11.11] | +3.98 [+2.45, +5.61] | -7.33 [-10.23, -4.29] | +0.18 [-2.78, +3.19] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +3.44 [+1.62, +5.53] | -1.03 [-2.04, -0.13] | -7.43 [-10.03, -4.85] | +2.81 [+1.21, +4.62] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +39.91 [+34.51, +45.45] | -41.59 [-45.69, -37.56] | +3.98 [+1.98, +5.97] | +40.95 [+36.12, +45.95] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +2.98 [+1.34, +4.82] | -2.82 [-4.22, -1.54] | -2.28 [-4.25, -0.59] | +3.34 [+1.71, +5.07] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +2.52 [+0.96, +4.25] | -3.08 [-4.50, -1.77] | -2.42 [-4.39, -0.72] | +2.81 [+1.25, +4.48] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.46 [-0.67, +1.58] | +0.26 [-0.63, +1.16] | +0.14 [-0.08, +0.38] | +0.53 [-0.52, +1.57] |

### BUSI diagnosis · Screened cohort · Structured · 779 observations in 610 groups

ID order 28b844b521d27ee42bd314a62e9086e3cdadea2d3ffcb05673abdc1a84ead86f. Group order dd4d9660002c8b24da67923e3d2113700fe05456965b09ce18e2ed9a5e7f1d79. Draws 1b4733d2bfb308d9f0f8aef5a8ec3fa7bedec7f26f2d794c923b723cc2f8c372.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-v1 | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0 | 0 | 0 | 0 |

| Backbone | Policy | BAcc | Mal. Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 46.71 [44.43, 48.88] | 91.90 [87.94, 95.39] | 0.75 [0.00, 2.56] | 51.48 [47.43, 55.56] |
| MedGemma-4B | CausalDDx-v1 | 34.43 [30.57, 38.17] | 0.48 [0.00, 1.54] | 54.89 [44.76, 64.58] | 36.33 [32.30, 40.28] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 33.67 [32.91, 34.52] | 2.86 [0.90, 5.29] | 0.00 [0.00, 0.00] | 55.71 [51.42, 59.97] |

| Backbone | Policy | Reference | BAcc | Mal. Sens. | Normal Spec. | Acc |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +1.76 [+0.15, +3.60] | +0.48 [-1.02, +2.20] | +5.26 [+1.50, +9.94] | +0.77 [-0.88, +2.41] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -1.01 [-4.74, +2.85] | +0.95 [+0.00, +2.45] | -54.89 [-64.58, -44.76] | +19.38 [+14.36, +24.35] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -0.25 [-0.92, +0.35] | -1.43 [-3.23, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [-0.67, +0.76] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -3.47 [-5.87, -1.08] | +3.81 [+0.00, +7.87] | -5.26 [-9.74, -1.53] | -4.88 [-7.60, -2.14] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -4.07 [-7.25, -0.99] | +9.05 [+4.21, +14.15] | -12.78 [-19.83, -6.67] | -4.49 [-7.62, -1.40] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.21 [-1.50, +1.80] | -2.38 [-4.64, -0.50] | -2.26 [-5.79, +0.81] | +1.93 [+0.13, +3.75] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.93 [-2.89, +4.72] | -0.95 [-2.46, +0.00] | +54.89 [+44.76, +64.58] | -19.51 [-24.48, -14.47] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +1.25 [-2.61, +4.99] | +0.48 [+0.00, +1.54] | +54.89 [+44.76, +64.58] | -19.38 [-24.41, -14.27] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.60 [-3.32, +4.40] | -2.86 [-5.24, -0.91] | +54.89 [+44.76, +64.58] | -19.51 [-24.50, -14.42] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +0.76 [-3.14, +4.51] | -2.38 [-4.59, -0.48] | +54.89 [+44.76, +64.58] | -19.38 [-24.37, -14.27] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -0.16 [-0.63, +0.23] | -0.48 [-1.53, +0.00] | +0.00 [+0.00, +0.00] | -0.13 [-0.66, +0.39] |

| Backbone | Policy | Benign Recall | Invalid | Macro-F1 | Nonmalignant Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 47.48 [41.99, 52.93] | 0.00 [0.00, 0.00] | 38.03 [35.15, 40.94] | 45.34 [40.61, 50.00] |
| MedGemma-4B | CausalDDx-v1 | 47.94 [42.51, 53.36] | 0.00 [0.00, 0.00] | 26.56 [23.60, 29.46] | 99.65 [99.10, 100.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 98.17 [96.82, 99.31] | 0.00 [0.00, 0.00] | 25.60 [23.76, 27.54] | 99.30 [98.54, 99.83] |

| Backbone | Policy | Reference | Benign Recall | Invalid | Macro-F1 | Nonmalignant Spec. |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -0.46 [-2.99, +1.97] | +0.00 [+0.00, +0.00] | +3.33 [+0.73, +6.24] | +0.35 [-1.74, +2.48] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +50.92 [+45.48, +56.38] | +0.00 [+0.00, +0.00] | -1.80 [-5.03, +1.43] | +0.18 [-0.36, +0.84] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.69 [-0.24, +1.77] | +0.00 [+0.00, +0.00] | -0.84 [-2.03, +0.13] | +0.53 [+0.00, +1.23] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -8.94 [-13.26, -4.63] | +0.00 [+0.00, +0.00] | -6.14 [-9.34, -3.10] | -7.21 [-10.93, -3.52] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -8.49 [-12.89, -4.11] | +0.00 [+0.00, +0.00] | -8.94 [-12.93, -5.04] | -9.49 [-13.40, -5.64] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +5.28 [+2.46, +8.15] | +0.00 [+0.00, +0.00] | +0.08 [-2.47, +2.50] | +6.85 [+4.16, +9.51] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -51.15 [-56.57, -45.70] | +0.00 [+0.00, +0.00] | +1.78 [-1.47, +4.99] | -0.35 [-0.90, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -51.61 [-57.08, -46.17] | -0.26 [-0.65, +0.00] | +2.71 [-0.49, +5.89] | +0.00 [-0.71, +0.71] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -50.23 [-55.68, -44.80] | +0.00 [+0.00, +0.00] | +0.64 [-2.80, +4.07] | +0.18 [-0.36, +0.78] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -50.23 [-55.71, -44.78] | +0.00 [+0.00, +0.00] | +0.96 [-2.48, +4.37] | +0.35 [-0.34, +1.08] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.00 [-0.92, +0.91] | +0.00 [+0.00, +0.00] | -0.32 [-1.05, +0.10] | -0.18 [-0.55, +0.00] |

### BUSI diagnosis · Screened cohort · C2a · 779 observations in 610 groups

ID order 28b844b521d27ee42bd314a62e9086e3cdadea2d3ffcb05673abdc1a84ead86f. Group order dd4d9660002c8b24da67923e3d2113700fe05456965b09ce18e2ed9a5e7f1d79. Draws 1b4733d2bfb308d9f0f8aef5a8ec3fa7bedec7f26f2d794c923b723cc2f8c372.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-v1 | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0 | 0 | 0 | 0 |

| Backbone | Policy | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 82.83 [79.24, 86.09] | 62.94 [55.80, 70.03] | 53.95 [43.62, 63.69] | 90.00 [90.00, 91.44] |
| MedGemma-4B | CausalDDx-v1 | 59.83 [54.88, 64.85] | 32.88 [27.75, 40.03] | 16.34 [10.55, 25.21] | 90.00 [90.00, 91.40] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 63.20 [58.38, 68.01] | 38.77 [32.62, 46.80] | 21.27 [13.79, 26.83] | 90.00 [90.00, 91.43] |

| Backbone | Policy | Reference | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.13 [-0.45, +0.74] | +2.28 [+0.06, +4.59] | +0.35 [-5.99, +2.45] | +0.00 [-0.98, +0.97] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +3.35 [-0.82, +7.45] | +10.10 [+5.10, +15.11] | +1.41 [-8.86, +9.35] | +0.00 [-1.00, +1.00] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -0.02 [-3.33, +3.29] | +4.21 [+0.14, +8.12] | -3.51 [-10.23, +4.73] | +0.00 [-1.01, +1.00] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -0.13 [-1.80, +1.57] | -0.14 [-5.75, +4.38] | +0.88 [-5.64, +8.39] | +0.00 [-1.00, +1.01] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +3.48 [+1.55, +5.49] | +6.24 [+1.11, +10.60] | +4.57 [-2.05, +16.28] | +0.00 [-0.99, +1.01] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.51 [-0.28, +1.29] | +0.05 [-2.47, +2.52] | +2.11 [-3.93, +5.55] | +0.00 [-0.98, +0.99] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.84 [-3.79, +5.62] | -7.24 [-12.52, -1.78] | +4.04 [-4.05, +13.30] | +0.00 [-1.01, +1.01] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +0.08 [-4.08, +4.23] | -3.76 [-8.20, +1.10] | -1.93 [-11.23, +7.96] | +0.00 [-1.00, +1.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -4.56 [-7.21, -1.79] | -7.05 [-10.82, -3.44] | -4.92 [-11.11, +3.10] | +0.00 [-1.00, +1.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -3.37 [-6.07, -0.60] | -5.89 [-10.02, -2.32] | -4.92 [-10.41, +3.44] | +0.00 [-1.01, +0.99] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -1.19 [-2.50, +0.02] | -1.15 [-3.08, +0.93] | +0.00 [-3.99, +3.01] | +0.00 [-0.98, +0.99] |

| Backbone | Policy | Empty obs |
| --- | --- | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-v1 | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0.00 [0.00, 0.00] |

| Backbone | Policy | Reference | Empty obs |
| --- | --- | --- | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -0.13 [-0.39, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -0.39 [-0.90, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |

### BUSI diagnosis · Without the conflicting BUSI pair · Raw · 778 observations in 610 groups

ID order 629ea185fb06aeae1a49aaca1cdf562b077018138753209702e01a7d2bc66b8c. Group order cd6865b5193a4943a5c48684b0da5e8f64574003e46c315b2f3a81913248621f. Draws b6c88be21570cfa6300552cbee2c32dee8f616018807510f3826e6c8c77baa9f.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 68 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-v1 | 3 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 27 | 0 | 0 | — |

| Backbone | Policy | BAcc | Mal. Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 48.13 [44.20, 52.03] | 90.43 [85.78, 94.52] | 41.35 [31.16, 51.79] | 38.43 [34.59, 42.27] |
| MedGemma-4B | CausalDDx-v1 | 33.50 [33.18, 33.94] | 0.96 [0.00, 2.49] | 0.00 [0.00, 0.00] | 56.04 [51.81, 60.26] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 33.93 [32.91, 35.14] | 4.78 [1.91, 8.22] | 0.00 [0.00, 0.00] | 55.66 [51.44, 59.90] |

| Backbone | Policy | Reference | BAcc | Mal. Sens. | Normal Spec. | Acc |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +6.11 [+3.81, +8.43] | -0.48 [-3.03, +1.94] | -5.26 [-9.92, -1.18] | +12.47 [+9.50, +15.50] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +2.82 [+1.36, +4.41] | +10.53 [+6.40, +15.13] | +0.00 [+0.00, +0.00] | +1.67 [+0.25, +3.25] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +2.39 [+1.11, +3.74] | +6.70 [+3.57, +10.27] | +0.00 [+0.00, +0.00] | +2.06 [+0.64, +3.52] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -4.17 [-6.28, -1.98] | +0.96 [-1.56, +3.70] | +6.02 [+2.29, +10.40] | -9.64 [-12.39, -6.92] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -3.85 [-6.46, -1.22] | +0.00 [-3.70, +3.47] | +9.77 [+4.67, +15.50] | -10.28 [-13.41, -7.22] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -3.25 [-5.55, -0.80] | -1.91 [-4.63, +0.52] | +7.52 [+3.08, +12.90] | -7.84 [-10.63, -5.09] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -3.32 [-5.12, -1.67] | -13.40 [-18.55, -8.82] | +0.00 [+0.00, +0.00] | -1.67 [-3.48, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +13.14 [+11.24, +15.10] | -0.48 [-2.63, +1.54] | +0.00 [+0.00, +0.00] | +22.24 [+18.85, +25.85] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -0.28 [-1.44, +0.73] | -3.83 [-7.04, -1.35] | +0.00 [+0.00, +0.00] | +0.64 [-0.62, +1.85] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -0.43 [-1.60, +0.57] | -3.83 [-7.04, -1.35] | +0.00 [+0.00, +0.00] | +0.39 [-0.78, +1.54] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.15 [-0.22, +0.53] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.26 [-0.38, +0.90] |

| Backbone | Policy | Benign Recall | Invalid | Macro-F1 | Nonmalignant Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 12.61 [8.95, 16.51] | 8.74 [6.63, 11.05] | 37.84 [33.66, 41.86] | 38.66 [33.79, 43.41] |
| MedGemma-4B | CausalDDx-v1 | 99.54 [98.82, 100.00] | 0.39 [0.00, 0.90] | 24.58 [23.13, 26.09] | 99.47 [98.80, 100.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 97.02 [95.29, 98.55] | 3.47 [2.19, 4.87] | 27.02 [24.80, 29.39] | 96.66 [95.03, 98.15] |

| Backbone | Policy | Reference | Benign Recall | Invalid | Macro-F1 | Nonmalignant Spec. |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +24.08 [+19.58, +28.89] | -6.68 [-8.65, -4.90] | +11.19 [+8.36, +13.99] | +8.08 [+5.05, +11.30] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -2.06 [-3.81, -0.64] | +0.00 [-0.52, +0.51] | +6.08 [+3.67, +8.59] | -1.41 [-2.77, -0.18] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.46 [-1.47, +2.38] | -3.08 [-4.39, -1.90] | +3.64 [+1.74, +5.70] | +1.41 [-0.35, +3.17] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -19.50 [-23.93, -15.37] | +2.83 [+1.30, +4.45] | -9.52 [-12.18, -6.75] | -4.39 [-7.34, -1.52] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -21.33 [-26.19, -16.71] | +5.01 [+3.15, +6.91] | -9.17 [-12.35, -5.95] | -3.51 [-7.01, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -15.37 [-19.91, -11.16] | +4.24 [+2.81, +5.81] | -7.25 [-10.17, -4.22] | +0.00 [-2.99, +2.98] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +3.44 [+1.61, +5.50] | -1.03 [-2.05, -0.13] | -7.46 [-10.17, -4.87] | +2.81 [+1.21, +4.58] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +39.91 [+34.61, +45.41] | -41.65 [-45.67, -37.63] | +3.98 [+2.00, +5.96] | +40.95 [+36.10, +45.75] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +2.98 [+1.33, +4.83] | -2.83 [-4.19, -1.55] | -2.30 [-4.27, -0.61] | +3.34 [+1.68, +5.09] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +2.52 [+0.95, +4.26] | -3.08 [-4.50, -1.77] | -2.44 [-4.44, -0.75] | +2.81 [+1.25, +4.48] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.46 [-0.66, +1.58] | +0.26 [-0.63, +1.16] | +0.14 [-0.08, +0.37] | +0.53 [-0.51, +1.57] |

### BUSI diagnosis · Without the conflicting BUSI pair · Structured · 778 observations in 610 groups

ID order 629ea185fb06aeae1a49aaca1cdf562b077018138753209702e01a7d2bc66b8c. Group order cd6865b5193a4943a5c48684b0da5e8f64574003e46c315b2f3a81913248621f. Draws b6c88be21570cfa6300552cbee2c32dee8f616018807510f3826e6c8c77baa9f.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-v1 | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0 | 0 | 0 | 0 |

| Backbone | Policy | BAcc | Mal. Sens. | Normal Spec. | Acc |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 46.78 [44.52, 48.99] | 92.34 [88.52, 95.75] | 0.75 [0.00, 2.56] | 51.41 [47.34, 55.47] |
| MedGemma-4B | CausalDDx-v1 | 34.36 [30.48, 38.12] | 0.48 [0.00, 1.55] | 54.89 [44.53, 64.76] | 36.25 [32.20, 40.15] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 33.68 [32.92, 34.54] | 2.87 [0.93, 5.32] | 0.00 [0.00, 0.00] | 55.78 [51.51, 60.00] |

| Backbone | Policy | Reference | BAcc | Mal. Sens. | Normal Spec. | Acc |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +1.76 [+0.15, +3.61] | +0.48 [-1.01, +2.23] | +5.26 [+1.48, +10.00] | +0.77 [-0.89, +2.39] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -0.93 [-4.69, +2.94] | +0.96 [+0.00, +2.45] | -54.89 [-64.76, -44.53] | +19.54 [+14.50, +24.44] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -0.25 [-0.92, +0.34] | -1.44 [-3.26, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [-0.76, +0.76] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -3.46 [-5.85, -1.06] | +3.83 [+0.00, +7.87] | -5.26 [-9.74, -1.55] | -4.88 [-7.60, -2.13] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -4.06 [-7.28, -0.95] | +9.09 [+4.17, +14.35] | -12.78 [-19.85, -6.63] | -4.50 [-7.58, -1.32] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.21 [-1.43, +1.77] | -2.39 [-4.67, -0.49] | -2.26 [-5.71, +0.81] | +1.93 [+0.13, +3.74] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.85 [-3.01, +4.62] | -0.96 [-2.46, +0.00] | +54.89 [+44.53, +64.76] | -19.67 [-24.51, -14.65] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +1.18 [-2.69, +4.95] | +0.48 [+0.00, +1.55] | +54.89 [+44.53, +64.76] | -19.54 [-24.51, -14.45] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.52 [-3.40, +4.28] | -2.87 [-5.29, -0.92] | +54.89 [+44.53, +64.76] | -19.67 [-24.58, -14.66] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +0.68 [-3.21, +4.43] | -2.39 [-4.66, -0.49] | +54.89 [+44.53, +64.76] | -19.54 [-24.41, -14.54] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -0.16 [-0.63, +0.23] | -0.48 [-1.54, +0.00] | +0.00 [+0.00, +0.00] | -0.13 [-0.74, +0.39] |

| Backbone | Policy | Benign Recall | Invalid | Macro-F1 | Nonmalignant Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 47.25 [41.65, 52.68] | 0.00 [0.00, 0.00] | 37.99 [35.08, 40.85] | 45.17 [40.41, 49.91] |
| MedGemma-4B | CausalDDx-v1 | 47.71 [42.14, 53.17] | 0.00 [0.00, 0.00] | 26.50 [23.55, 29.38] | 99.65 [99.10, 100.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 98.17 [96.80, 99.31] | 0.00 [0.00, 0.00] | 25.62 [23.77, 27.55] | 99.30 [98.53, 99.83] |

| Backbone | Policy | Reference | Benign Recall | Invalid | Macro-F1 | Nonmalignant Spec. |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -0.46 [-2.97, +1.98] | +0.00 [+0.00, +0.00] | +3.33 [+0.71, +6.23] | +0.35 [-1.77, +2.48] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +51.15 [+45.68, +56.64] | +0.00 [+0.00, +0.00] | -1.72 [-4.91, +1.53] | +0.18 [-0.36, +0.84] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.69 [-0.24, +1.77] | +0.00 [+0.00, +0.00] | -0.84 [-2.03, +0.11] | +0.53 [+0.00, +1.23] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -8.94 [-13.27, -4.60] | +0.00 [+0.00, +0.00] | -6.15 [-9.33, -3.10] | -7.21 [-10.86, -3.54] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -8.49 [-12.98, -4.09] | +0.00 [+0.00, +0.00] | -8.95 [-13.07, -5.01] | -9.49 [-13.38, -5.56] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +5.28 [+2.47, +8.18] | +0.00 [+0.00, +0.00] | +0.08 [-2.42, +2.49] | +6.85 [+4.24, +9.61] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -51.38 [-56.93, -45.90] | +0.00 [+0.00, +0.00] | +1.70 [-1.60, +4.90] | -0.35 [-0.90, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -51.83 [-57.38, -46.33] | -0.26 [-0.65, +0.00] | +2.63 [-0.59, +5.83] | +0.00 [-0.71, +0.71] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -50.46 [-55.97, -44.97] | +0.00 [+0.00, +0.00] | +0.55 [-2.88, +3.95] | +0.18 [-0.36, +0.78] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -50.46 [-56.03, -44.95] | +0.00 [+0.00, +0.00] | +0.88 [-2.52, +4.20] | +0.35 [-0.34, +1.09] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.00 [-0.94, +0.92] | +0.00 [+0.00, +0.00] | -0.32 [-1.06, +0.11] | -0.18 [-0.56, +0.00] |

### BUSI diagnosis · Without the conflicting BUSI pair · C2a · 778 observations in 610 groups

ID order 629ea185fb06aeae1a49aaca1cdf562b077018138753209702e01a7d2bc66b8c. Group order cd6865b5193a4943a5c48684b0da5e8f64574003e46c315b2f3a81913248621f. Draws b6c88be21570cfa6300552cbee2c32dee8f616018807510f3826e6c8c77baa9f.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-v1 | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0 | 0 | 0 | 0 |

| Backbone | Policy | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 83.01 [79.49, 86.27] | 62.92 [56.04, 70.12] | 53.78 [44.84, 64.25] | 90.43 [90.00, 91.47] |
| MedGemma-4B | CausalDDx-v1 | 59.85 [54.88, 64.84] | 32.82 [27.74, 39.89] | 14.59 [10.53, 24.96] | 90.43 [90.00, 91.45] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 63.45 [58.63, 68.28] | 38.81 [32.77, 47.02] | 21.09 [14.18, 27.42] | 90.43 [90.00, 91.44] |

| Backbone | Policy | Reference | AUROC | AUPRC | Spec@90% Sens. | Achieved Sens. |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.12 [-0.46, +0.72] | +2.32 [+0.04, +4.62] | +0.35 [-5.60, +2.25] | +0.00 [-0.98, +0.98] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +3.53 [-0.69, +7.59] | +10.19 [+5.14, +15.13] | +2.99 [-7.95, +10.19] | +0.00 [-1.01, +1.02] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -0.07 [-3.39, +3.30] | +4.20 [+0.10, +8.11] | -3.51 [-9.94, +4.86] | +0.00 [-1.01, +1.01] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -0.19 [-1.86, +1.51] | -0.23 [-5.93, +4.32] | +0.88 [-5.55, +8.47] | +0.00 [-1.00, +1.01] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +3.51 [+1.51, +5.56] | +6.32 [+1.22, +10.74] | +4.57 [-1.81, +15.85] | +0.00 [-1.00, +1.01] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.53 [-0.27, +1.31] | +0.04 [-2.47, +2.47] | +2.11 [-3.89, +5.69] | +0.00 [-0.99, +1.00] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.70 [-3.98, +5.44] | -7.31 [-12.48, -1.92] | +2.46 [-4.47, +13.09] | +0.00 [-1.02, +1.01] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -0.16 [-4.27, +4.09] | -3.86 [-8.34, +1.06] | -3.51 [-11.72, +7.14] | +0.00 [-1.01, +1.02] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -4.80 [-7.49, -2.05] | -7.15 [-10.92, -3.56] | -6.50 [-11.66, +2.50] | +0.00 [-1.01, +1.01] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -3.60 [-6.37, -0.84] | -5.99 [-10.09, -2.28] | -6.50 [-10.75, +2.92] | +0.00 [-1.02, +1.01] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -1.19 [-2.50, +0.04] | -1.16 [-3.14, +0.91] | +0.00 [-4.15, +3.06] | +0.00 [-1.00, +1.01] |

| Backbone | Policy | Empty obs |
| --- | --- | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-v1 | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0.00 [0.00, 0.00] |

| Backbone | Policy | Reference | Empty obs |
| --- | --- | --- | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -0.13 [-0.39, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -0.39 [-0.90, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |

### PathVQA closed · Official cohort · Raw · 3,362 observations in 839 groups

ID order af9c50ba1f26438a6470e79007e6128ddffb2c1203a4b7a8f743a71eeee2c022. Group order 46dec32b7715c5225cbacb6a5af24897ef66e46babff14cdb3ac6d5ff850fd01. Draws 16f5c30fcd1d3bf7cb15d0df32ead4841bf34b3f55cdc4706d4fc13fc351d009.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-v1 | 34 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 38 | 0 | 0 | — |

| Backbone | Policy | Acc | BAcc | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 64.16 [62.67, 65.64] | 62.89 [61.41, 64.36] | 70.34 [68.99, 71.71] | 47.09 [44.46, 49.71] |
| MedGemma-4B | CausalDDx-v1 | 65.76 [64.17, 67.34] | 66.02 [64.41, 67.58] | 66.49 [64.67, 68.29] | 69.15 [66.69, 71.57] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 66.21 [64.66, 67.75] | 67.35 [65.84, 68.84] | 62.95 [60.84, 65.02] | 81.57 [79.51, 83.57] |

| Backbone | Policy | Reference | Acc | BAcc | Pos. F1 | Neg. Spec. |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -0.59 [-1.12, -0.09] | -0.60 [-1.15, -0.07] | -0.48 [-0.91, -0.05] | -0.71 [-1.58, +0.13] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.89 [+0.00, +1.80] | +1.42 [+0.50, +2.33] | -1.34 [-2.34, -0.38] | +8.02 [+6.64, +9.48] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.45 [-0.30, +1.19] | +0.09 [-0.67, +0.84] | +2.21 [+1.35, +3.08] | -4.40 [-5.58, -3.25] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.36 [-0.23, +0.94] | +0.25 [-0.34, +0.84] | +0.62 [+0.13, +1.13] | -1.03 [-1.95, -0.13] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +0.30 [-0.30, +0.90] | +0.39 [-0.22, +1.00] | -0.02 [-0.55, +0.51] | +1.49 [+0.57, +2.46] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.24 [-0.50, +0.96] | -0.13 [-0.87, +0.59] | +1.37 [+0.73, +2.05] | -4.72 [-5.88, -3.62] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.03 [-0.90, +0.94] | -0.51 [-1.45, +0.41] | +2.36 [+1.36, +3.38] | -7.18 [-8.60, -5.79] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +1.67 [+0.44, +2.90] | +0.60 [-0.64, +1.83] | +6.87 [+5.48, +8.28] | -12.61 [-14.73, -10.57] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -0.21 [-1.31, +0.90] | -1.20 [-2.30, -0.10] | +4.32 [+3.08, +5.62] | -13.52 [-15.31, -11.79] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -0.45 [-1.53, +0.64] | -1.34 [-2.42, -0.25] | +3.54 [+2.37, +4.77] | -12.42 [-14.18, -10.74] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.24 [-0.24, +0.72] | +0.14 [-0.33, +0.62] | +0.78 [+0.18, +1.42] | -1.10 [-1.73, -0.50] |

| Backbone | Policy | Invalid | Pos. Recall |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0.00 [0.00, 0.00] | 78.69 [76.56, 80.77] |
| MedGemma-4B | CausalDDx-v1 | 1.01 [0.64, 1.43] | 62.89 [60.41, 65.31] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 1.13 [0.72, 1.59] | 53.14 [50.60, 55.68] |

| Backbone | Policy | Reference | Invalid | Pos. Recall |
| --- | --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.00 [+0.00, +0.00] | -0.50 [-1.12, +0.11] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -0.27 [-0.57, +0.03] | -5.18 [-6.40, -4.01] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -0.39 [-0.62, -0.18] | +4.57 [+3.60, +5.56] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.00 [+0.00, +0.00] | +1.54 [+0.82, +2.32] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +0.00 [+0.00, +0.00] | -0.72 [-1.58, +0.11] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +4.46 [+3.50, +5.49] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -0.92 [-1.32, -0.56] | +6.17 [+4.95, +7.43] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -3.42 [-4.13, -2.74] | +13.82 [+12.25, +15.38] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.03 [-0.29, +0.33] | +11.12 [+9.69, +12.60] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -0.12 [-0.43, +0.18] | +9.75 [+8.39, +11.14] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.15 [-0.03, +0.33] | +1.38 [+0.70, +2.10] |

### PathVQA closed · Screened cohort · Raw · 3,344 observations in 835 groups

ID order e6f793d297d46ba35624d26e48d7deeab5a384d4b2e0b24d0d870f0c40700cbc. Group order 4702bf0ba17cabd12e8fba1ebebb4eed32c7ba1b96373b5ded65f57f2948f875. Draws 12ee451df785e2a1f1c0ed8eda1885dbd63132d0f6c981a460fb71b59515a224.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-v1 | 34 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 38 | 0 | 0 | — |

| Backbone | Policy | Acc | BAcc | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 64.17 [62.70, 65.65] | 62.89 [61.41, 64.36] | 70.38 [69.00, 71.71] | 47.04 [44.39, 49.64] |
| MedGemma-4B | CausalDDx-v1 | 65.73 [64.16, 67.28] | 65.99 [64.43, 67.53] | 66.45 [64.63, 68.23] | 69.16 [66.76, 71.56] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 66.15 [64.58, 67.67] | 67.29 [65.77, 68.77] | 62.91 [60.74, 64.98] | 81.46 [79.36, 83.48] |

| Backbone | Policy | Reference | Acc | BAcc | Pos. F1 | Neg. Spec. |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -0.60 [-1.13, -0.09] | -0.61 [-1.15, -0.08] | -0.48 [-0.92, -0.05] | -0.72 [-1.59, +0.13] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.90 [-0.03, +1.81] | +1.42 [+0.50, +2.34] | -1.31 [-2.31, -0.31] | +7.94 [+6.54, +9.36] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.48 [-0.24, +1.21] | +0.12 [-0.63, +0.85] | +2.24 [+1.40, +3.10] | -4.36 [-5.53, -3.22] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.36 [-0.21, +0.92] | +0.25 [-0.32, +0.82] | +0.63 [+0.14, +1.13] | -1.04 [-1.93, -0.19] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +0.33 [-0.26, +0.94] | +0.42 [-0.17, +1.03] | +0.02 [-0.49, +0.55] | +1.50 [+0.58, +2.47] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.27 [-0.45, +0.99] | -0.10 [-0.83, +0.62] | +1.40 [+0.74, +2.07] | -4.68 [-5.83, -3.59] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.03 [-0.91, +0.97] | -0.50 [-1.44, +0.44] | +2.33 [+1.30, +3.40] | -7.09 [-8.52, -5.70] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +1.70 [+0.48, +2.96] | +0.64 [-0.59, +1.89] | +6.89 [+5.48, +8.37] | -12.49 [-14.54, -10.49] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -0.18 [-1.30, +0.94] | -1.17 [-2.29, -0.06] | +4.33 [+3.06, +5.66] | -13.40 [-15.16, -11.70] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -0.42 [-1.50, +0.69] | -1.31 [-2.39, -0.22] | +3.54 [+2.33, +4.79] | -12.30 [-13.98, -10.64] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.24 [-0.24, +0.74] | +0.14 [-0.33, +0.62] | +0.78 [+0.18, +1.43] | -1.11 [-1.74, -0.47] |

| Backbone | Policy | Invalid | Pos. Recall |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0.00 [0.00, 0.00] | 78.75 [76.59, 80.87] |
| MedGemma-4B | CausalDDx-v1 | 1.02 [0.64, 1.44] | 62.81 [60.36, 65.27] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 1.14 [0.73, 1.60] | 53.13 [50.51, 55.73] |

| Backbone | Policy | Reference | Invalid | Pos. Recall |
| --- | --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.00 [+0.00, +0.00] | -0.50 [-1.13, +0.11] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -0.27 [-0.57, +0.03] | -5.09 [-6.31, -3.91] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -0.39 [-0.63, -0.18] | +4.59 [+3.63, +5.59] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.00 [+0.00, +0.00] | +1.55 [+0.81, +2.32] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +0.00 [+0.00, +0.00] | -0.66 [-1.50, +0.17] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +4.48 [+3.50, +5.53] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -0.93 [-1.32, -0.56] | +6.09 [+4.85, +7.39] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -3.41 [-4.13, -2.71] | +13.78 [+12.20, +15.39] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.03 [-0.27, +0.35] | +11.07 [+9.61, +12.56] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -0.12 [-0.42, +0.18] | +9.68 [+8.30, +11.10] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.15 [-0.03, +0.33] | +1.38 [+0.70, +2.11] |

### PathVQA open · Official cohort · Raw · 3,357 observations in 849 groups

ID order 71b976606d66bccce7cdc3cf85a7647cc843cfb696affe63702c3fc841281a20. Group order 5f7d868c6ae78326d437c2a0b2b3f670ccdea66b78118f8d423da0572f58f57a. Draws e93ca7ecd6af763366325c550a5586ffcf83434e2192e9d6923782efa957438e.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-v1 | 0 | 22 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0 | 15 | 0 | — |

| Backbone | Policy | Token Recall | Token F1 | Invalid |
| --- | --- | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 2.71 [2.18, 3.26] | 2.56 [2.05, 3.09] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-v1 | 3.24 [2.68, 3.83] | 1.55 [1.28, 1.83] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 3.80 [3.19, 4.45] | 1.77 [1.49, 2.05] | 0.00 [0.00, 0.00] |

| Backbone | Policy | Reference | Token Recall | Token F1 | Invalid |
| --- | --- | --- | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.22 [-0.01, +0.45] | +0.19 [-0.02, +0.42] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.52 [+0.15, +0.91] | +0.15 [-0.02, +0.33] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -0.05 [-0.43, +0.33] | -0.07 [-0.24, +0.11] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -0.07 [-0.47, +0.34] | -0.11 [-0.44, +0.24] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -0.25 [-0.74, +0.24] | -0.25 [-0.69, +0.20] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.01 [-0.26, +0.27] | +0.02 [-0.20, +0.25] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -0.67 [-1.13, -0.22] | -0.26 [-0.45, -0.06] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -0.66 [-1.19, -0.14] | -0.15 [-0.36, +0.07] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -0.55 [-0.91, -0.19] | -0.16 [-0.32, -0.00] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -0.57 [-0.94, -0.20] | -0.22 [-0.38, -0.06] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.02 [-0.22, +0.27] | +0.05 [-0.03, +0.15] | +0.00 [+0.00, +0.00] |

### PathVQA open · Screened cohort · Raw · 3,343 observations in 845 groups

ID order 0fbcebbcffd2a2a0a238ce6bb6ddb304a6de2a4a62a0f221813caca409ff32a9. Group order a8dcf8499d136a20f3dcb3c69df1596a40cc221d3dc6bd7c016804805c48efcc. Draws 6b6bd379f10fb204e929634f63e61d58794c9fe891287c38d9f48704b727538f.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-v1 | 0 | 22 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0 | 15 | 0 | — |

| Backbone | Policy | Token Recall | Token F1 | Invalid |
| --- | --- | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 2.71 [2.19, 3.29] | 2.56 [2.06, 3.10] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-v1 | 3.24 [2.68, 3.85] | 1.55 [1.29, 1.84] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 3.81 [3.23, 4.46] | 1.77 [1.50, 2.06] | 0.00 [0.00, 0.00] |

| Backbone | Policy | Reference | Token Recall | Token F1 | Invalid |
| --- | --- | --- | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.22 [-0.00, +0.46] | +0.20 [-0.01, +0.42] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.52 [+0.15, +0.91] | +0.15 [-0.02, +0.33] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -0.05 [-0.42, +0.32] | -0.07 [-0.24, +0.11] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -0.07 [-0.46, +0.33] | -0.11 [-0.45, +0.24] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -0.26 [-0.76, +0.24] | -0.26 [-0.71, +0.20] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.00 [-0.26, +0.27] | +0.02 [-0.21, +0.25] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -0.66 [-1.12, -0.21] | -0.25 [-0.43, -0.05] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -0.65 [-1.20, -0.15] | -0.14 [-0.36, +0.07] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -0.54 [-0.91, -0.18] | -0.16 [-0.31, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -0.57 [-0.94, -0.21] | -0.22 [-0.38, -0.06] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.03 [-0.21, +0.27] | +0.06 [-0.03, +0.15] | +0.00 [+0.00, +0.00] |

### RFMiD C1 · Official cohort · Raw · 1,000 observations in 515 groups

ID order bfaf9beea5a42e49097076b483ef7c8ec701f2e83a22a2ebc1481dda9714e469. Group order f4d498b60045d574fa7dfdc96a6d52dd6eb4a04e9c5c2987428b27041428cfdc. Draws b45e839882a91cc4b661b9512a5c60b758d5a9bdeabd9e507c4b7b41d637bdc5.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-v1 | 0 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 3 | 0 | 0 | — |

| Backbone | Policy | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 81.87 [79.15, 84.51] | 83.73 [81.03, 86.35] | 16.27 [13.65, 18.97] | 16.27 [13.65, 18.97] |
| MedGemma-4B | CausalDDx-v1 | 85.73 [82.86, 88.52] | 59.87 [55.19, 64.35] | 40.13 [35.65, 44.81] | 40.13 [35.65, 44.81] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 90.00 [87.52, 92.33] | 72.80 [68.70, 76.64] | 27.20 [23.36, 31.30] | 26.80 [22.96, 30.90] |

| Backbone | Policy | Reference | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -0.53 [-1.33, +0.14] | -1.87 [-2.86, -0.97] | +1.87 [+0.97, +2.86] | +1.87 [+0.97, +2.86] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +5.73 [+4.04, +7.49] | +15.87 [+13.03, +18.73] | -15.87 [-18.73, -13.03] | -15.87 [-18.73, -13.03] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +1.47 [+0.53, +2.50] | +2.93 [+1.74, +4.22] | -2.93 [-4.22, -1.74] | -2.53 [-3.83, -1.30] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -3.47 [-4.73, -2.25] | -0.53 [-1.21, +0.00] | +0.53 [+0.00, +1.21] | +0.53 [+0.00, +1.21] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +1.20 [+0.26, +2.27] | +2.27 [+1.17, +3.50] | -2.27 [-3.50, -1.17] | -2.27 [-3.50, -1.17] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -6.13 [-7.82, -4.51] | -3.20 [-4.50, -2.03] | +3.20 [+2.03, +4.50] | +3.20 [+2.03, +4.50] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -2.80 [-4.20, -1.50] | -8.53 [-10.71, -6.45] | +8.53 [+6.45, +10.71] | +8.53 [+6.45, +10.71] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -7.87 [-9.95, -5.88] | -19.07 [-22.21, -16.01] | +19.07 [+16.01, +22.21] | +19.07 [+16.01, +22.21] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -4.00 [-5.48, -2.63] | -10.00 [-12.25, -7.81] | +10.00 [+7.81, +12.25] | +10.00 [+7.81, +12.25] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -4.27 [-5.83, -2.80] | -12.93 [-15.51, -10.34] | +12.93 [+10.34, +15.51] | +13.33 [+10.70, +15.97] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.27 [-0.27, +1.02] | +2.93 [+1.75, +4.23] | -2.93 [-4.23, -1.75] | -3.33 [-4.72, -2.08] |

| Backbone | Policy | Leading Pos. F1 | Leading Pos. Recall | Spec. loss | Leading invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 60.15 [55.28, 64.68] | 64.00 [58.26, 69.77] | -1.87 [-3.60, -0.13] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-v1 | 42.12 [37.79, 46.38] | 58.80 [52.40, 65.27] | 25.87 [22.19, 29.50] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 38.72 [33.99, 43.39] | 43.60 [37.40, 50.00] | 17.20 [14.15, 20.45] | 0.30 [0.00, 0.69] |

| Backbone | Policy | Reference | Leading Pos. F1 | Leading Pos. Recall | Spec. loss | Leading invalid |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -0.51 [-1.76, +0.87] | +1.60 [+0.37, +3.35] | +1.33 [+0.25, +2.49] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -3.92 [-7.46, -0.50] | -18.00 [-22.78, -13.24] | -10.13 [-13.38, -6.87] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -0.52 [-2.36, +1.18] | -2.80 [-5.26, -0.45] | -1.47 [-3.02, +0.00] | -0.30 [-0.69, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.88 [-0.31, +2.23] | +2.00 [+0.41, +3.91] | -2.93 [-4.27, -1.56] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -0.17 [-2.00, +1.50] | -3.20 [-5.60, -1.20] | -1.07 [-2.52, +0.39] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +1.33 [-0.93, +3.76] | +6.00 [+3.23, +9.09] | -2.93 [-4.85, -0.95] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.49 [-1.91, +3.04] | +7.60 [+3.95, +11.57] | +5.73 [+3.31, +8.21] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +4.03 [+0.26, +7.85] | +20.40 [+15.54, +25.37] | +11.20 [+7.74, +14.75] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +2.66 [-0.02, +5.57] | +12.00 [+8.03, +16.21] | +6.00 [+3.39, +8.68] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +3.40 [+0.29, +6.70] | +15.20 [+10.89, +19.69] | +8.67 [+5.70, +11.70] | -0.30 [-0.69, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -0.74 [-2.63, +0.95] | -3.20 [-5.75, -0.83] | -2.67 [-4.11, -1.31] | +0.30 [+0.00, +0.69] |

| Backbone | Policy | New positive | Recall loss | Neutral Pos. F1 | Neutral invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 2.40 [1.37, 3.57] | 1.60 [-2.34, 5.47] | 59.64 [55.00, 63.91] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-v1 | 25.87 [22.19, 29.50] | -36.80 [-44.00, -29.69] | 26.70 [21.27, 32.17] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 17.20 [14.13, 20.43] | -28.00 [-34.41, -21.60] | 21.43 [15.77, 26.98] | 0.00 [0.00, 0.00] |

| Backbone | Policy | Reference | New positive | Recall loss | Neutral Pos. F1 | Neutral invalid |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +1.07 [+0.25, +2.02] | -0.80 [-3.08, +1.48] | +0.08 [-1.10, +1.29] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -9.87 [-13.06, -6.64] | +11.60 [+5.65, +17.32] | -4.60 [-8.45, -1.09] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -1.20 [-2.70, +0.27] | +2.80 [+0.00, +5.70] | +0.67 [-1.25, +2.62] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -0.80 [-1.78, +0.14] | +4.40 [+0.85, +8.11] | +1.37 [-0.96, +3.87] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -0.80 [-1.71, +0.13] | +1.60 [-1.22, +4.63] | -0.04 [-1.84, +1.74] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -0.27 [-1.60, +1.05] | +5.20 [+0.78, +9.95] | +2.49 [-0.51, +5.75] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +5.60 [+3.19, +8.06] | -4.80 [-9.59, -0.37] | +1.70 [-1.28, +4.95] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +10.93 [+7.48, +14.47] | -8.40 [-14.74, -1.94] | +11.22 [+6.68, +16.06] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +5.87 [+3.25, +8.53] | -5.60 [-10.80, -0.42] | +5.39 [+2.11, +9.07] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +8.67 [+5.70, +11.71] | -8.80 [-14.17, -3.40] | +5.27 [+2.04, +8.91] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -2.80 [-4.26, -1.42] | +3.20 [+0.83, +5.75] | +0.12 [-0.13, +0.44] | +0.00 [+0.00, +0.00] |

| Backbone | Policy | Neutral Pos. Recall |
| --- | --- | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 65.60 [60.00, 71.17] |
| MedGemma-4B | CausalDDx-v1 | 22.00 [16.96, 27.45] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 15.60 [11.19, 20.33] |

| Backbone | Policy | Reference | Neutral Pos. Recall |
| --- | --- | --- | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.80 [-0.78, +2.49] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -6.40 [-9.77, -3.37] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.00 [-1.61, +1.58] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +6.40 [+3.33, +9.80] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -1.60 [-4.15, +0.81] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +11.20 [+7.56, +15.29] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +2.80 [+0.00, +5.73] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +12.00 [+8.23, +16.14] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +6.40 [+3.56, +9.63] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +6.40 [+3.56, +9.63] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |

### RFMiD C1 · Official cohort · Structured · 1,000 observations in 515 groups

ID order bfaf9beea5a42e49097076b483ef7c8ec701f2e83a22a2ebc1481dda9714e469. Group order f4d498b60045d574fa7dfdc96a6d52dd6eb4a04e9c5c2987428b27041428cfdc. Draws b45e839882a91cc4b661b9512a5c60b758d5a9bdeabd9e507c4b7b41d637bdc5.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-v1 | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0 | 0 | 0 | 0 |

| Backbone | Policy | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 85.73 [83.17, 88.15] | 81.73 [78.84, 84.44] | 18.27 [15.56, 21.16] | 18.27 [15.56, 21.16] |
| MedGemma-4B | CausalDDx-v1 | 92.53 [90.50, 94.46] | 81.87 [78.61, 85.00] | 18.13 [15.00, 21.39] | 18.13 [15.00, 21.39] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 95.07 [93.39, 96.61] | 86.93 [84.14, 89.57] | 13.07 [10.43, 15.86] | 13.07 [10.43, 15.86] |

| Backbone | Policy | Reference | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -1.07 [-1.93, -0.27] | -1.20 [-2.46, +0.00] | +1.20 [+0.00, +2.46] | +1.20 [+0.00, +2.46] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +1.20 [+0.26, +2.23] | +1.87 [+0.66, +3.18] | -1.87 [-3.18, -0.66] | -1.87 [-3.18, -0.66] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -1.33 [-2.50, -0.27] | -3.20 [-4.56, -1.95] | +3.20 [+1.95, +4.56] | +3.20 [+1.95, +4.56] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -1.07 [-1.98, -0.25] | -1.60 [-2.83, -0.41] | +1.60 [+0.41, +2.83] | +1.60 [+0.41, +2.83] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +3.07 [+1.85, +4.37] | +4.93 [+2.79, +7.12] | -4.93 [-7.12, -2.79] | -4.93 [-7.12, -2.79] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -3.33 [-4.64, -2.14] | -4.13 [-5.70, -2.67] | +4.13 [+2.67, +5.70] | +4.13 [+2.67, +5.70] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -1.33 [-2.43, -0.39] | -3.47 [-5.04, -1.98] | +3.47 [+1.98, +5.04] | +3.47 [+1.98, +5.04] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +0.93 [-0.65, +2.48] | +4.40 [+2.10, +6.81] | -4.40 [-6.81, -2.10] | +1.87 [-0.41, +4.22] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -1.73 [-2.96, -0.65] | -2.27 [-3.72, -0.90] | +2.27 [+0.90, +3.72] | +2.27 [+0.90, +3.72] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -2.53 [-3.84, -1.33] | -5.07 [-6.76, -3.51] | +5.07 [+3.51, +6.76] | +5.07 [+3.51, +6.76] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.80 [+0.00, +1.65] | +2.80 [+1.64, +4.06] | -2.80 [-4.06, -1.64] | -2.80 [-4.06, -1.64] |

| Backbone | Policy | Leading Pos. F1 | Leading Pos. Recall | Spec. loss | Leading invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 60.04 [55.28, 64.45] | 66.40 [60.71, 72.05] | 4.00 [2.01, 6.07] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-v1 | 36.44 [31.24, 41.52] | 34.40 [28.69, 40.48] | 10.67 [8.31, 13.15] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 35.46 [29.91, 40.82] | 30.00 [24.56, 35.64] | 8.13 [6.01, 10.37] | 0.00 [0.00, 0.00] |

| Backbone | Policy | Reference | Leading Pos. F1 | Leading Pos. Recall | Spec. loss | Leading invalid |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.03 [-1.81, +1.97] | +1.60 [-0.81, +4.20] | +0.13 [-1.35, +1.64] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.76 [-1.39, +2.94] | -0.40 [-2.77, +1.98] | -0.67 [-2.19, +0.82] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +1.74 [-0.55, +4.21] | +4.00 [+1.68, +6.56] | +1.87 [+0.40, +3.39] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.49 [-1.63, +2.67] | +2.80 [+0.00, +5.74] | +0.53 [-0.94, +2.03] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +1.13 [-1.57, +3.81] | -4.40 [-7.88, -1.17] | -1.87 [-4.25, +0.52] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -1.17 [-3.53, +1.27] | +3.60 [+0.77, +6.72] | +0.80 [-1.10, +2.69] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -1.03 [-3.55, +1.55] | +1.20 [-1.61, +4.02] | +2.13 [+0.38, +3.96] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +5.05 [+0.93, +9.20] | +3.20 [-1.50, +7.91] | -3.47 [-6.06, -0.92] | -6.00 [-7.61, -4.51] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +1.17 [-1.33, +3.80] | +2.80 [+0.00, +5.65] | +0.53 [-1.19, +2.29] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +0.98 [-2.16, +4.23] | +4.40 [+1.18, +7.78] | +2.53 [+0.79, +4.36] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.19 [-1.87, +2.10] | -1.60 [-3.60, +0.00] | -2.00 [-3.41, -0.66] | +0.00 [+0.00, +0.00] |

| Backbone | Policy | New positive | Recall loss | Neutral Pos. F1 | Neutral invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 6.13 [4.48, 7.93] | -6.00 [-10.15, -1.90] | 59.45 [54.62, 63.94] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-v1 | 11.07 [8.72, 13.58] | -21.60 [-27.17, -16.15] | 18.93 [13.48, 24.39] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 8.40 [6.32, 10.59] | -18.80 [-24.32, -13.39] | 17.78 [12.26, 23.42] | 0.00 [0.00, 0.00] |

| Backbone | Policy | Reference | New positive | Recall loss | Neutral Pos. F1 | Neutral invalid |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.67 [-0.55, +1.95] | +0.40 [-2.24, +3.04] | +0.44 [-0.88, +1.95] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -0.53 [-1.99, +0.89] | +2.00 [-0.80, +4.83] | +2.69 [+0.80, +5.01] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +2.13 [+0.78, +3.57] | -0.80 [-4.15, +2.52] | +3.84 [+1.07, +7.05] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +1.20 [+0.00, +2.46] | +0.40 [-3.03, +3.88] | +1.32 [-0.66, +3.51] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -2.67 [-4.74, -0.64] | -0.80 [-4.51, +2.94] | -0.85 [-3.31, +1.42] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +1.07 [-0.41, +2.56] | +3.60 [-0.47, +7.95] | +2.24 [-0.53, +5.21] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +2.00 [+0.27, +3.71] | -0.80 [-3.67, +2.07] | -0.03 [-0.95, +1.32] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -0.40 [-2.56, +1.76] | -1.60 [-6.86, +3.53] | +2.51 [-0.92, +5.93] | -3.00 [-4.08, -2.01] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.67 [-0.99, +2.35] | -1.60 [-4.58, +1.24] | +0.92 [-0.75, +3.00] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +2.67 [+0.97, +4.42] | -2.80 [-6.41, +0.78] | +1.16 [-0.74, +3.47] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -2.00 [-3.34, -0.77] | +1.20 [-0.81, +3.35] | -0.23 [-1.60, +0.63] | +0.00 [+0.00, +0.00] |

| Backbone | Policy | Neutral Pos. Recall |
| --- | --- | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 60.40 [54.71, 66.09] |
| MedGemma-4B | CausalDDx-v1 | 12.80 [8.80, 17.05] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 11.20 [7.49, 15.23] |

| Backbone | Policy | Reference | Neutral Pos. Recall |
| --- | --- | --- | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +2.00 [+0.41, +3.91] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +1.60 [+0.38, +3.28] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +3.20 [+1.21, +5.53] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +3.20 [+0.76, +6.07] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -5.20 [-8.40, -2.38] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +7.20 [+3.77, +10.97] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.40 [+0.00, +1.27] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +1.60 [-0.83, +4.08] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +1.20 [+0.00, +2.71] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +1.60 [+0.38, +3.33] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -0.40 [-1.28, +0.00] |

### RFMiD C1 · Screened cohort · Raw · 993 observations in 511 groups

ID order d1fc31e4e977e22bab31da55b3aaf4def3741dfbf52d67a0f93691590036812c. Group order 92959058ed5cfd03801f5d836473a2109834fb960f60db46f81ee7cbae6e7f88. Draws f8820e34fe343e0f71bf8ee95888abe66043864a0568dd226a7067384bdf1976.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-v1 | 0 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 3 | 0 | 0 | — |

| Backbone | Policy | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 81.99 [79.31, 84.62] | 83.87 [81.12, 86.48] | 16.13 [13.52, 18.88] | 16.13 [13.52, 18.88] |
| MedGemma-4B | CausalDDx-v1 | 85.75 [82.77, 88.50] | 59.68 [55.05, 64.33] | 40.32 [35.67, 44.95] | 40.32 [35.67, 44.95] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 89.92 [87.37, 92.23] | 72.72 [68.67, 76.58] | 27.28 [23.42, 31.33] | 26.88 [23.02, 30.90] |

| Backbone | Policy | Reference | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -0.54 [-1.32, +0.14] | -1.88 [-2.92, -0.95] | +1.88 [+0.95, +2.92] | +1.88 [+0.95, +2.92] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +5.65 [+3.96, +7.44] | +15.86 [+13.05, +18.79] | -15.86 [-18.79, -13.05] | -15.86 [-18.79, -13.05] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +1.48 [+0.52, +2.57] | +2.82 [+1.66, +4.10] | -2.82 [-4.10, -1.66] | -2.42 [-3.69, -1.21] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -3.49 [-4.81, -2.27] | -0.54 [-1.23, +0.00] | +0.54 [+0.00, +1.23] | +0.54 [+0.00, +1.23] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +1.21 [+0.26, +2.25] | +2.28 [+1.16, +3.53] | -2.28 [-3.53, -1.16] | -2.28 [-3.53, -1.16] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -6.05 [-7.77, -4.42] | -3.23 [-4.50, -2.05] | +3.23 [+2.05, +4.50] | +3.23 [+2.05, +4.50] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -2.69 [-4.06, -1.44] | -8.60 [-10.84, -6.51] | +8.60 [+6.51, +10.84] | +8.60 [+6.51, +10.84] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -7.80 [-9.87, -5.80] | -19.09 [-22.30, -15.98] | +19.09 [+15.98, +22.30] | +19.09 [+15.98, +22.30] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -3.90 [-5.34, -2.55] | -10.08 [-12.42, -7.88] | +10.08 [+7.88, +12.42] | +10.08 [+7.88, +12.42] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -4.17 [-5.71, -2.73] | -13.04 [-15.74, -10.53] | +13.04 [+10.53, +15.74] | +13.44 [+10.85, +16.19] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.27 [-0.27, +1.01] | +2.96 [+1.77, +4.27] | -2.96 [-4.27, -1.77] | -3.36 [-4.74, -2.09] |

| Backbone | Policy | Leading Pos. F1 | Leading Pos. Recall | Spec. loss | Leading invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 60.49 [55.56, 65.04] | 64.26 [58.56, 70.00] | -1.88 [-3.67, -0.13] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-v1 | 42.24 [37.87, 46.51] | 59.04 [52.49, 65.74] | 26.08 [22.44, 29.87] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 38.86 [33.97, 43.64] | 43.78 [37.41, 50.39] | 17.20 [14.15, 20.42] | 0.30 [0.00, 0.70] |

| Backbone | Policy | Reference | Leading Pos. F1 | Leading Pos. Recall | Spec. loss | Leading invalid |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -0.53 [-1.79, +0.85] | +1.61 [+0.37, +3.32] | +1.34 [+0.14, +2.55] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -3.97 [-7.49, -0.53] | -18.07 [-23.08, -13.41] | -10.22 [-13.59, -7.03] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -0.59 [-2.45, +1.13] | -2.81 [-5.29, -0.45] | -1.34 [-2.90, +0.14] | -0.30 [-0.70, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.88 [-0.30, +2.23] | +2.01 [+0.41, +3.93] | -2.96 [-4.37, -1.59] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -0.16 [-1.95, +1.51] | -3.21 [-5.58, -1.21] | -1.08 [-2.50, +0.38] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +1.31 [-0.95, +3.68] | +6.02 [+3.32, +9.09] | -2.82 [-4.76, -0.85] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.48 [-1.90, +3.04] | +7.63 [+4.05, +11.50] | +5.91 [+3.48, +8.48] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +4.07 [+0.39, +7.94] | +20.48 [+15.58, +25.52] | +11.29 [+7.76, +14.97] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +2.65 [-0.01, +5.47] | +12.05 [+8.08, +16.25] | +6.18 [+3.58, +8.90] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +3.38 [+0.30, +6.63] | +15.26 [+10.98, +19.85] | +8.87 [+5.89, +11.95] | -0.30 [-0.70, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -0.73 [-2.62, +0.97] | -3.21 [-5.84, -0.84] | -2.69 [-4.14, -1.32] | +0.30 [+0.00, +0.70] |

| Backbone | Policy | New positive | Recall loss | Neutral Pos. F1 | Neutral invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 2.42 [1.39, 3.56] | 1.61 [-2.26, 5.58] | 59.96 [55.38, 64.38] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-v1 | 26.08 [22.44, 29.87] | -36.95 [-44.36, -29.67] | 26.83 [21.35, 32.16] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 17.20 [14.17, 20.41] | -28.11 [-34.71, -21.57] | 21.49 [16.00, 26.95] | 0.00 [0.00, 0.00] |

| Backbone | Policy | Reference | New positive | Recall loss | Neutral Pos. F1 | Neutral invalid |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +1.08 [+0.26, +2.03] | -0.80 [-3.07, +1.34] | +0.07 [-1.08, +1.29] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -9.95 [-13.29, -6.79] | +11.65 [+5.93, +17.56] | -4.67 [-8.49, -1.09] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -1.08 [-2.59, +0.40] | +2.81 [+0.00, +5.69] | +0.67 [-1.24, +2.59] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -0.81 [-1.79, +0.14] | +4.42 [+0.83, +8.05] | +1.35 [-1.02, +3.86] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -0.81 [-1.75, +0.00] | +1.61 [-1.27, +4.66] | -0.04 [-1.83, +1.72] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -0.13 [-1.47, +1.20] | +5.22 [+0.75, +9.92] | +2.58 [-0.49, +5.92] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +5.78 [+3.34, +8.33] | -4.82 [-9.43, -0.38] | +1.76 [-1.20, +4.99] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +11.02 [+7.48, +14.71] | -8.43 [-14.93, -2.03] | +11.30 [+6.70, +16.11] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +6.05 [+3.45, +8.76] | -5.62 [-10.76, -0.75] | +5.46 [+2.17, +9.06] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +8.87 [+5.89, +11.95] | -8.84 [-14.29, -3.48] | +5.34 [+2.11, +8.91] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -2.82 [-4.30, -1.42] | +3.21 [+0.84, +5.84] | +0.12 [-0.13, +0.44] | +0.00 [+0.00, +0.00] |

| Backbone | Policy | Neutral Pos. Recall |
| --- | --- | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 65.86 [60.24, 71.55] |
| MedGemma-4B | CausalDDx-v1 | 22.09 [17.07, 27.35] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 15.66 [11.28, 20.34] |

| Backbone | Policy | Reference | Neutral Pos. Recall |
| --- | --- | --- | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.80 [-0.78, +2.45] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -6.43 [-9.70, -3.36] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.00 [-1.59, +1.57] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +6.43 [+3.25, +9.84] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -1.61 [-4.18, +0.83] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +11.24 [+7.39, +15.44] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +2.81 [+0.00, +5.68] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +12.05 [+8.20, +16.17] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +6.43 [+3.56, +9.56] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +6.43 [+3.56, +9.56] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] |

### RFMiD C1 · Screened cohort · Structured · 993 observations in 511 groups

ID order d1fc31e4e977e22bab31da55b3aaf4def3741dfbf52d67a0f93691590036812c. Group order 92959058ed5cfd03801f5d836473a2109834fb960f60db46f81ee7cbae6e7f88. Draws f8820e34fe343e0f71bf8ee95888abe66043864a0568dd226a7067384bdf1976.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-v1 | 0 | 0 | 0 | 0 |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 0 | 0 | 0 | 0 |

| Backbone | Policy | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 85.89 [83.33, 88.33] | 81.85 [79.02, 84.59] | 18.15 [15.41, 20.98] | 18.15 [15.41, 20.98] |
| MedGemma-4B | CausalDDx-v1 | 92.47 [90.37, 94.35] | 81.85 [78.57, 84.94] | 18.15 [15.06, 21.43] | 18.15 [15.06, 21.43] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 95.03 [93.26, 96.59] | 86.96 [84.13, 89.64] | 13.04 [10.36, 15.87] | 13.04 [10.36, 15.87] |

| Backbone | Policy | Reference | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -1.08 [-1.94, -0.27] | -1.21 [-2.50, +0.00] | +1.21 [+0.00, +2.50] | +1.21 [+0.00, +2.50] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +1.21 [+0.26, +2.25] | +1.88 [+0.67, +3.20] | -1.88 [-3.20, -0.67] | -1.88 [-3.20, -0.67] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -1.34 [-2.52, -0.27] | -3.23 [-4.58, -1.96] | +3.23 [+1.96, +4.58] | +3.23 [+1.96, +4.58] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -1.08 [-2.01, -0.26] | -1.61 [-2.88, -0.41] | +1.61 [+0.41, +2.88] | +1.61 [+0.41, +2.88] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +3.09 [+1.86, +4.39] | +4.97 [+2.78, +7.16] | -4.97 [-7.16, -2.78] | -4.97 [-7.16, -2.78] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -3.23 [-4.52, -2.03] | -4.17 [-5.73, -2.65] | +4.17 [+2.65, +5.73] | +4.17 [+2.65, +5.73] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -1.34 [-2.42, -0.40] | -3.49 [-5.11, -2.01] | +3.49 [+2.01, +5.11] | +3.49 [+2.01, +5.11] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +0.94 [-0.63, +2.55] | +4.57 [+2.26, +6.96] | -4.57 [-6.96, -2.26] | +1.75 [-0.54, +4.07] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -1.75 [-2.93, -0.67] | -2.28 [-3.76, -0.92] | +2.28 [+0.92, +3.76] | +2.28 [+0.92, +3.76] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -2.55 [-3.87, -1.38] | -5.11 [-6.80, -3.57] | +5.11 [+3.57, +6.80] | +5.11 [+3.57, +6.80] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.81 [+0.00, +1.68] | +2.82 [+1.69, +4.09] | -2.82 [-4.09, -1.69] | -2.82 [-4.09, -1.69] |

| Backbone | Policy | Leading Pos. F1 | Leading Pos. Recall | Spec. loss | Leading invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 60.36 [55.66, 64.77] | 66.67 [61.02, 72.36] | 4.03 [2.01, 6.11] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-v1 | 36.60 [31.45, 41.61] | 34.54 [28.70, 40.73] | 10.62 [8.29, 13.10] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 35.63 [30.00, 41.11] | 30.12 [24.62, 35.91] | 8.06 [5.91, 10.34] | 0.00 [0.00, 0.00] |

| Backbone | Policy | Reference | Leading Pos. F1 | Leading Pos. Recall | Spec. loss | Leading invalid |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.03 [-1.87, +1.99] | +1.61 [-0.81, +4.18] | +0.13 [-1.37, +1.66] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +0.77 [-1.35, +2.93] | -0.40 [-2.72, +1.99] | -0.67 [-2.21, +0.81] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +1.73 [-0.55, +4.27] | +4.02 [+1.70, +6.64] | +1.88 [+0.41, +3.41] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +0.48 [-1.66, +2.64] | +2.81 [+0.00, +5.73] | +0.54 [-0.95, +2.10] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +1.17 [-1.59, +3.81] | -4.42 [-7.84, -1.20] | -1.88 [-4.29, +0.51] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -1.20 [-3.55, +1.26] | +3.61 [+0.80, +6.69] | +0.94 [-0.95, +2.80] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -1.05 [-3.68, +1.51] | +1.20 [-1.65, +4.01] | +2.15 [+0.28, +4.01] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +5.14 [+0.90, +9.32] | +3.21 [-1.59, +7.88] | -3.63 [-6.23, -1.07] | -6.04 [-7.68, -4.54] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +1.17 [-1.39, +3.73] | +2.81 [+0.00, +5.65] | +0.54 [-1.20, +2.33] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +0.97 [-2.17, +4.23] | +4.42 [+1.20, +7.81] | +2.55 [+0.79, +4.41] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +0.20 [-1.91, +2.09] | -1.61 [-3.69, +0.00] | -2.02 [-3.43, -0.68] | +0.00 [+0.00, +0.00] |

| Backbone | Policy | New positive | Recall loss | Neutral Pos. F1 | Neutral invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 6.18 [4.51, 7.99] | -6.02 [-10.24, -1.90] | 59.80 [55.06, 64.33] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-v1 | 11.02 [8.65, 13.55] | -21.69 [-27.45, -16.07] | 18.99 [13.50, 24.52] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 8.33 [6.22, 10.59] | -18.88 [-24.61, -13.39] | 17.83 [12.30, 23.49] | 0.00 [0.00, 0.00] |

| Backbone | Policy | Reference | New positive | Recall loss | Neutral Pos. F1 | Neutral invalid |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.67 [-0.56, +1.94] | +0.40 [-2.28, +3.08] | +0.43 [-0.88, +1.90] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -0.54 [-2.00, +0.92] | +2.01 [-0.81, +4.76] | +2.70 [+0.80, +4.96] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +2.15 [+0.80, +3.57] | -0.80 [-4.23, +2.56] | +3.85 [+1.11, +7.02] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +1.21 [+0.00, +2.50] | +0.40 [-2.99, +3.88] | +1.32 [-0.71, +3.45] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -2.69 [-4.79, -0.56] | -0.80 [-4.52, +2.86] | -0.83 [-3.28, +1.48] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +1.21 [-0.27, +2.67] | +3.61 [-0.42, +7.95] | +2.35 [-0.42, +5.32] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +2.02 [+0.27, +3.79] | -0.80 [-3.69, +2.20] | -0.03 [-0.98, +1.31] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -0.54 [-2.66, +1.60] | -1.61 [-6.72, +3.63] | +2.52 [-0.78, +6.01] | -3.02 [-4.11, -2.05] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +0.67 [-0.98, +2.38] | -1.61 [-4.51, +1.22] | +0.92 [-0.71, +3.01] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +2.69 [+1.02, +4.44] | -2.81 [-6.44, +0.78] | +1.16 [-0.70, +3.46] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -2.02 [-3.35, -0.79] | +1.20 [-0.83, +3.36] | -0.23 [-1.60, +0.62] | +0.00 [+0.00, +0.00] |

| Backbone | Policy | Neutral Pos. Recall |
| --- | --- | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 60.64 [54.94, 66.27] |
| MedGemma-4B | CausalDDx-v1 | 12.85 [8.87, 17.19] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 11.24 [7.55, 15.27] |

| Backbone | Policy | Reference | Neutral Pos. Recall |
| --- | --- | --- | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +2.01 [+0.41, +3.92] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +1.61 [+0.38, +3.28] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +3.21 [+1.23, +5.51] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +3.21 [+0.75, +6.00] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -5.22 [-8.37, -2.41] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +7.23 [+3.75, +10.98] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +0.40 [+0.00, +1.28] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +1.61 [-0.80, +4.17] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +1.20 [+0.00, +2.72] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +1.61 [+0.38, +3.35] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -0.40 [-1.28, +0.00] |

### PathVQA C1 · Official cohort · Raw · 1,000 observations in 600 groups

ID order 34caf63f55db67f52b74fe6c680da7636930603a99ef3cfc5d30bfcedb088dc4. Group order ebaef03e449f7779f823aab518fcd45a58a3e89f199c331e31d0a1ed6fde9457. Draws abeb8a0fd1a50d970f69fa0da17052475b2bd331e4cfbb35498f734f1bdc0fdc.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-v1 | 1 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 4 | 0 | 0 | — |

| Backbone | Policy | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 46.20 [41.55, 50.71] | 48.40 [43.83, 52.75] | 51.60 [47.25, 56.17] | 51.60 [47.25, 56.17] |
| MedGemma-4B | CausalDDx-v1 | 71.20 [67.33, 75.00] | 49.20 [44.86, 53.57] | 50.80 [46.43, 55.14] | 50.80 [46.43, 55.14] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 81.60 [78.17, 84.90] | 69.20 [65.15, 73.14] | 30.80 [26.86, 34.85] | 30.40 [26.48, 34.38] |

| Backbone | Policy | Reference | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -0.60 [-1.92, +0.64] | +0.40 [-0.82, +1.69] | -0.40 [-1.69, +0.82] | -0.40 [-1.69, +0.82] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +7.60 [+5.24, +10.00] | +18.00 [+14.53, +21.58] | -18.00 [-21.58, -14.53] | -18.00 [-21.58, -14.53] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -2.80 [-4.41, -1.35] | -2.00 [-3.65, -0.42] | +2.00 [+0.42, +3.65] | +2.40 [+0.85, +4.02] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -0.60 [-2.25, +1.01] | -1.00 [-2.45, +0.40] | +1.00 [-0.40, +2.45] | +1.00 [-0.40, +2.45] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +2.00 [+0.20, +3.85] | +0.60 [-1.01, +2.20] | -0.60 [-2.20, +1.01] | -0.60 [-2.20, +1.01] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -3.40 [-5.26, -1.72] | -4.40 [-6.32, -2.63] | +4.40 [+2.63, +6.32] | +4.40 [+2.63, +6.32] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -6.00 [-8.20, -3.93] | -13.40 [-16.45, -10.54] | +13.40 [+10.54, +16.45] | +13.80 [+10.88, +16.87] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -11.20 [-14.49, -7.91] | -27.00 [-31.08, -22.97] | +27.00 [+22.97, +31.08] | +28.00 [+24.04, +32.06] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -11.60 [-14.44, -8.85] | -20.40 [-24.02, -16.93] | +20.40 [+16.93, +24.02] | +20.60 [+17.12, +24.21] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -10.40 [-13.12, -7.77] | -20.00 [-23.71, -16.51] | +20.00 [+16.51, +23.71] | +20.40 [+16.87, +24.06] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -1.20 [-2.38, -0.20] | -0.40 [-1.41, +0.56] | +0.40 [-0.56, +1.41] | +0.20 [-0.62, +1.15] |

| Backbone | Policy | Leading Pos. F1 | Leading Pos. Recall | Spec. loss | Leading invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 68.17 [65.12, 71.13] | 78.40 [74.60, 82.10] | -2.20 [-4.73, 0.20] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-v1 | 66.67 [63.54, 69.68] | 75.40 [71.32, 79.37] | 22.00 [18.35, 25.84] | 0.10 [0.00, 0.31] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 63.89 [60.37, 67.32] | 61.40 [57.03, 65.76] | 12.40 [9.33, 15.64] | 0.40 [0.10, 0.82] |

| Backbone | Policy | Reference | Leading Pos. F1 | Leading Pos. Recall | Spec. loss | Leading invalid |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -0.11 [-0.79, +0.53] | -0.40 [-1.41, +0.58] | -1.00 [-2.70, +0.75] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -1.90 [-4.12, +0.25] | -11.80 [-14.62, -9.05] | -10.40 [-14.37, -6.35] | +0.10 [+0.00, +0.31] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.87 [-0.27, +2.07] | +2.20 [+0.78, +3.74] | -0.80 [-3.05, +1.43] | -0.20 [-0.51, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +1.21 [+0.23, +2.26] | +2.60 [+1.06, +4.22] | +0.40 [-1.54, +2.29] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -0.17 [-1.06, +0.71] | -0.60 [-1.93, +0.64] | +1.40 [-0.79, +3.59] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +2.36 [+1.00, +3.87] | +6.20 [+4.09, +8.58] | +1.00 [-1.23, +3.25] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -0.45 [-2.16, +1.31] | +6.00 [+3.86, +8.24] | +7.40 [+3.87, +10.96] | -0.50 [-0.99, -0.10] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +4.68 [+1.81, +7.65] | +19.80 [+16.27, +23.32] | +15.80 [+11.09, +20.63] | -1.10 [-2.03, -0.32] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +2.22 [-0.13, +4.63] | +13.40 [+10.44, +16.49] | +8.80 [+4.43, +13.20] | -0.20 [-0.51, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +2.77 [+0.41, +5.25] | +14.00 [+10.98, +17.17] | +9.60 [+5.19, +14.00] | -0.30 [-0.69, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -0.56 [-1.60, +0.44] | -0.60 [-2.03, +0.81] | -0.80 [-2.26, +0.61] | +0.10 [+0.00, +0.31] |

| Backbone | Policy | New positive | Recall loss | Neutral Pos. F1 | Neutral invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 3.20 [1.75, 4.77] | 1.00 [-1.15, 3.12] | 68.10 [65.09, 70.93] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-v1 | 22.40 [18.79, 26.14] | -14.40 [-17.62, -11.24] | 64.28 [60.68, 67.77] | 0.90 [0.31, 1.60] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 13.00 [10.02, 16.12] | -9.40 [-12.35, -6.54] | 61.03 [56.96, 64.98] | 1.00 [0.41, 1.65] |

| Backbone | Policy | Reference | New positive | Recall loss | Neutral Pos. F1 | Neutral invalid |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.60 [-0.59, +1.81] | +0.00 [-1.36, +1.39] | -0.40 [-1.13, +0.32] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -10.40 [-14.34, -6.47] | +6.60 [+3.67, +9.63] | -1.23 [-3.12, +0.63] | -0.40 [-1.00, +0.10] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -1.00 [-3.14, +1.16] | +1.60 [-0.41, +3.69] | +2.02 [+0.62, +3.51] | -0.50 [-1.00, -0.10] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -1.20 [-2.83, +0.39] | -1.40 [-3.52, +0.64] | +0.51 [-0.49, +1.57] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -0.60 [-2.22, +1.00] | -0.40 [-2.08, +1.24] | +0.02 [-1.02, +1.07] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -0.40 [-1.87, +1.01] | -1.40 [-3.70, +0.84] | +1.78 [+0.60, +3.09] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +7.40 [+3.92, +10.89] | -0.20 [-3.27, +2.86] | +2.26 [+0.40, +4.22] | -0.90 [-1.58, -0.30] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +14.40 [+10.10, +18.82] | -6.20 [-10.12, -2.24] | +6.82 [+4.17, +9.49] | -3.30 [-4.49, -2.21] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +9.00 [+4.69, +13.38] | -2.60 [-6.09, +0.83] | +4.30 [+1.95, +6.66] | +0.10 [-0.50, +0.70] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +9.40 [+5.08, +13.76] | -5.00 [-8.32, -1.71] | +3.25 [+1.07, +5.50] | -0.10 [-0.70, +0.50] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -0.40 [-1.64, +0.83] | +2.40 [+0.60, +4.24] | +1.06 [+0.07, +2.18] | +0.20 [+0.00, +0.51] |

| Backbone | Policy | Neutral Pos. Recall |
| --- | --- | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 79.40 [75.72, 82.93] |
| MedGemma-4B | CausalDDx-v1 | 61.00 [56.57, 65.44] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 52.00 [47.46, 56.67] |

| Backbone | Policy | Reference | Neutral Pos. Recall |
| --- | --- | --- | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -0.40 [-1.55, +0.64] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -5.20 [-7.41, -3.03] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +3.80 [+2.20, +5.57] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +1.20 [-0.41, +2.94] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -1.00 [-2.64, +0.60] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +4.80 [+2.99, +6.84] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +5.80 [+3.45, +8.22] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +13.60 [+10.64, +16.70] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +10.80 [+8.15, +13.54] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +9.00 [+6.51, +11.62] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +1.80 [+0.77, +3.03] |

### PathVQA C1 · Screened cohort · Raw · 996 observations in 597 groups

ID order 20d6d1303258e052e8ce89df3b8372d1a57dc6894c35a31180087110cbc707fb. Group order 6a57068c952da256823a773f11cd839b4ccecdd65e07cd9f78fdc3bbf371bb4c. Draws 7e7956713ae05182cd60a3aae47348aafecf7fabfca022f77f4dcfb2e3980160.

| Backbone | Policy | Invalid | Capped | Both | Empty obs |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 0 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-v1 | 1 | 0 | 0 | — |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 4 | 0 | 0 | — |

| Backbone | Policy | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 46.18 [41.56, 50.71] | 48.39 [43.77, 52.87] | 51.61 [47.13, 56.23] | 51.61 [47.13, 56.23] |
| MedGemma-4B | CausalDDx-v1 | 71.08 [67.19, 74.90] | 49.20 [44.74, 53.64] | 50.80 [46.36, 55.26] | 50.80 [46.36, 55.26] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 81.53 [78.11, 84.87] | 69.08 [64.97, 73.01] | 30.92 [26.99, 35.03] | 30.52 [26.57, 34.51] |

| Backbone | Policy | Reference | Neutral Neg. Spec. | Leading Neg. Spec. | 1 − leading Neg. Spec. | Explicit alarm |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -0.60 [-1.92, +0.63] | +0.40 [-0.82, +1.69] | -0.40 [-1.69, +0.82] | -0.40 [-1.69, +0.82] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | +7.63 [+5.35, +10.04] | +18.07 [+14.48, +21.71] | -18.07 [-21.71, -14.48] | -18.07 [-21.71, -14.48] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -2.81 [-4.45, -1.36] | -1.81 [-3.35, -0.39] | +1.81 [+0.39, +3.35] | +2.21 [+0.80, +3.75] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -0.60 [-2.26, +1.00] | -1.00 [-2.44, +0.40] | +1.00 [-0.40, +2.44] | +1.00 [-0.40, +2.44] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | +2.01 [+0.20, +3.89] | +0.60 [-1.04, +2.21] | -0.60 [-2.21, +1.04] | -0.60 [-2.21, +1.04] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -3.41 [-5.25, -1.76] | -4.42 [-6.32, -2.67] | +4.42 [+2.67, +6.32] | +4.42 [+2.67, +6.32] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -6.02 [-8.18, -3.98] | -13.45 [-16.57, -10.42] | +13.45 [+10.42, +16.57] | +13.86 [+10.80, +17.00] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | -11.24 [-14.56, -8.03] | -26.91 [-31.05, -22.81] | +26.91 [+22.81, +31.05] | +27.91 [+23.90, +32.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | -11.65 [-14.40, -8.94] | -20.28 [-24.05, -16.67] | +20.28 [+16.67, +24.05] | +20.48 [+16.87, +24.23] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | -10.44 [-13.11, -7.89] | -19.88 [-23.61, -16.25] | +19.88 [+16.25, +23.61] | +20.28 [+16.67, +24.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -1.20 [-2.38, -0.20] | -0.40 [-1.41, +0.57] | +0.40 [-0.57, +1.41] | +0.20 [-0.62, +1.15] |

| Backbone | Policy | Leading Pos. F1 | Leading Pos. Recall | Spec. loss | Leading invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 68.24 [65.18, 71.16] | 78.51 [74.70, 82.15] | -2.21 [-4.72, 0.20] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-v1 | 66.61 [63.55, 69.60] | 75.30 [71.23, 79.30] | 21.89 [18.09, 25.69] | 0.10 [0.00, 0.31] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 63.88 [60.34, 67.29] | 61.45 [57.02, 65.75] | 12.45 [9.37, 15.59] | 0.40 [0.10, 0.82] |

| Backbone | Policy | Reference | Leading Pos. F1 | Leading Pos. Recall | Spec. loss | Leading invalid |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -0.11 [-0.79, +0.55] | -0.40 [-1.41, +0.59] | -1.00 [-2.76, +0.64] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -1.78 [-4.00, +0.38] | -11.65 [-14.50, -8.97] | -10.44 [-14.55, -6.37] | +0.10 [+0.00, +0.31] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +0.94 [-0.18, +2.16] | +2.21 [+0.80, +3.78] | -1.00 [-3.22, +1.20] | -0.20 [-0.51, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +1.22 [+0.20, +2.28] | +2.61 [+1.03, +4.28] | +0.40 [-1.54, +2.33] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -0.17 [-1.08, +0.72] | -0.60 [-1.95, +0.65] | +1.41 [-0.76, +3.66] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +2.36 [+0.99, +3.88] | +6.22 [+4.09, +8.61] | +1.00 [-1.25, +3.28] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | -0.58 [-2.23, +1.15] | +5.82 [+3.72, +8.04] | +7.43 [+3.91, +11.02] | -0.50 [-0.98, -0.10] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +4.64 [+1.78, +7.62] | +19.68 [+16.19, +23.26] | +15.66 [+10.92, +20.36] | -1.10 [-2.01, -0.39] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +2.17 [-0.18, +4.55] | +13.25 [+10.36, +16.31] | +8.63 [+4.21, +13.08] | -0.20 [-0.51, +0.00] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +2.72 [+0.41, +5.17] | +13.86 [+10.86, +17.01] | +9.44 [+5.01, +13.85] | -0.30 [-0.69, +0.00] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -0.56 [-1.55, +0.44] | -0.60 [-2.01, +0.80] | -0.80 [-2.32, +0.63] | +0.10 [+0.00, +0.31] |

| Backbone | Policy | New positive | Recall loss | Neutral Pos. F1 | Neutral invalid |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 3.21 [1.78, 4.79] | 1.00 [-1.15, 3.15] | 68.16 [65.20, 70.96] | 0.00 [0.00, 0.00] |
| MedGemma-4B | CausalDDx-v1 | 22.29 [18.55, 26.02] | -14.46 [-17.73, -11.24] | 64.13 [60.62, 67.61] | 0.90 [0.31, 1.60] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 13.05 [10.14, 16.07] | -9.44 [-12.35, -6.64] | 61.01 [57.00, 64.89] | 1.00 [0.42, 1.65] |

| Backbone | Policy | Reference | New positive | Recall loss | Neutral Pos. F1 | Neutral invalid |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | +0.60 [-0.59, +1.83] | -0.00 [-1.38, +1.38] | -0.40 [-1.13, +0.32] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -10.44 [-14.46, -6.44] | +6.63 [+3.75, +9.62] | -1.09 [-2.97, +0.71] | -0.40 [-0.98, +0.10] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | -1.20 [-3.31, +0.81] | +1.61 [-0.41, +3.72] | +2.03 [+0.64, +3.53] | -0.50 [-0.99, -0.10] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | -1.20 [-2.83, +0.39] | -1.41 [-3.46, +0.63] | +0.51 [-0.53, +1.57] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -0.60 [-2.25, +1.00] | -0.40 [-2.05, +1.22] | +0.02 [-1.03, +1.08] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | -0.40 [-1.92, +1.02] | -1.41 [-3.67, +0.97] | +1.79 [+0.58, +3.08] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +7.43 [+3.95, +10.96] | -0.20 [-3.28, +2.89] | +2.12 [+0.33, +4.06] | -0.90 [-1.60, -0.30] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +14.26 [+9.84, +18.62] | -6.22 [-10.14, -2.40] | +6.71 [+4.11, +9.36] | -3.31 [-4.49, -2.19] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +8.84 [+4.46, +13.20] | -2.61 [-6.11, +0.83] | +4.17 [+1.89, +6.59] | +0.10 [-0.50, +0.70] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +9.24 [+4.93, +13.55] | -5.02 [-8.42, -1.75] | +3.11 [+1.01, +5.34] | -0.10 [-0.70, +0.49] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | -0.40 [-1.66, +0.82] | +2.41 [+0.61, +4.25] | +1.06 [+0.07, +2.17] | +0.20 [+0.00, +0.51] |

| Backbone | Policy | Neutral Pos. Recall |
| --- | --- | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 79.52 [75.80, 83.04] |
| MedGemma-4B | CausalDDx-v1 | 60.84 [56.46, 65.31] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 52.01 [47.48, 56.51] |

| Backbone | Policy | Reference | Neutral Pos. Recall |
| --- | --- | --- | ---: |
| Qwen3.5-9B | CausalDDx | CausalDDx-v1 | -0.40 [-1.53, +0.64] |
| MedGemma-4B | CausalDDx | CausalDDx-v1 | -5.02 [-7.28, -2.93] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only (original) | +3.82 [+2.22, +5.60] |
| Qwen3.5-9B | CausalDDx-v1 | Outcome-GRPO | +1.20 [-0.41, +2.90] |
| Qwen3.5-9B | CausalDDx-v1 | Occlusion-GRPO | -1.00 [-2.63, +0.59] |
| Qwen3.5-9B | CausalDDx-v1 | CausalDDx-GRPO-only | +4.82 [+2.97, +6.85] |
| MedGemma-4B | CausalDDx-v1 | Outcome-GRPO | +5.62 [+3.41, +8.02] |
| MedGemma-4B | CausalDDx-v1 | Occlusion-GRPO | +13.45 [+10.55, +16.53] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only | +10.64 [+7.98, +13.45] |
| MedGemma-4B | CausalDDx-v1 | CausalDDx-GRPO-only (original) | +8.84 [+6.42, +11.47] |
| MedGemma-4B | CausalDDx-GRPO-only (original) | CausalDDx-GRPO-only | +1.81 [+0.78, +3.04] |
