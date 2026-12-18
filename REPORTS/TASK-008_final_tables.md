# TASK-008 · Close the eligible v6 primary study and proceed to TASK-009

## Close the eligible v6 primary study and proceed to TASK-009 · 2026-12-18T05:53:12Z

Qwen v6 reached 57.99% Derm7pt balanced accuracy, 58.88% checklist positive F1 and 91.14% checklist specificity. It met 0/4 descriptive groups. MedGemma failed the prespecified training gate for positive Derm7pt claims, negative SkinCon claims and pooled positive claims. Its v6 policy was excluded before training. All approved endpoints are complete. Controller feedback 009 defers votes and ablations. The next study is TASK-009.

### Qwen structured first answers

Numbers are percentages. This table contains all paired scalar clinical endpoints on the locked panels. The [clinical report](TASK-008_clinical.md) also includes direct prompts and constrained retries. A structured first response failed to parse in 0 of 39,151 questions. All failures count against the model in the primary analysis.

| Panel | Measure | Outcome | Occlusion | VALOR | v3 | v4 | v5 | v6 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 57.20 | 58.30 | 63.82 | 63.22 | 60.73 | 56.14 | 57.99 |
| Derm7pt | mal_sens | 60.40 | 63.37 | 63.37 | 56.44 | 62.38 | 56.44 | 60.40 |
| Derm7pt | acc | 74.94 | 74.43 | 74.43 | 75.95 | 76.20 | 73.92 | 74.68 |
| Derm7pt | macro_f1 | 55.76 | 57.49 | 59.76 | 61.41 | 58.18 | 55.59 | 56.05 |
| Derm7pt_findings | pos_f1 | 61.98 | 64.94 | 62.81 | 57.31 | 57.75 | 54.82 | 58.88 |
| Derm7pt_findings | neg_spec | 89.21 | 82.09 | 90.80 | 93.71 | 93.42 | 94.87 | 91.14 |
| SkinCon | pos_f1 | 62.85 | 57.85 | 62.89 | 62.18 | 62.85 | 63.40 | 62.76 |
| SkinCon | neg_spec | 94.42 | 92.08 | 94.42 | 94.08 | 94.36 | 94.66 | 94.49 |
| SkinCon_seen | pos_f1 | 65.59 | 60.83 | 65.46 | 64.69 | 65.56 | 65.95 | 65.68 |
| SkinCon_seen | neg_spec | 93.58 | 91.23 | 93.55 | 93.20 | 93.52 | 93.80 | 93.74 |
| SkinCon_unseen | pos_f1 | 28.28 | 28.37 | 29.92 | 31.63 | 29.01 | 29.89 | 28.01 |
| SkinCon_unseen | neg_spec | 97.44 | 95.15 | 97.60 | 97.25 | 97.41 | 97.77 | 97.18 |
| DDI | acc | 61.74 | 62.20 | 63.87 | 59.76 | 63.57 | 63.57 | 65.09 |
| DDI | bacc | 64.85 | 63.26 | 64.40 | 62.75 | 64.95 | 65.33 | 66.36 |
| DDI | mal_sens | 71.35 | 65.50 | 65.50 | 69.01 | 67.84 | 69.01 | 69.01 |
| DDI-V-VI | acc | 59.42 | 60.39 | 58.45 | 58.94 | 62.32 | 63.29 | 62.80 |
| DDI-V-VI | bacc | 59.04 | 56.03 | 53.32 | 57.27 | 58.02 | 60.83 | 58.33 |
| DDI-V-VI | mal_sens | 58.33 | 47.92 | 43.75 | 54.17 | 50.00 | 56.25 | 50.00 |
| Fitzpatrick17k | acc | 77.67 | 76.70 | 76.13 | 78.93 | 78.27 | 77.93 | 78.47 |
| Fitzpatrick17k | bacc | 77.67 | 76.70 | 76.13 | 78.93 | 78.27 | 77.93 | 78.47 |
| Fitzpatrick17k | mal_sens | 70.20 | 68.07 | 66.53 | 72.47 | 70.40 | 69.87 | 70.33 |
| MedThinkVQA | acc | 43.33 | 44.03 | 44.31 | 45.14 | 45.14 | 44.72 | 44.44 |
| IU-Xray | pos_f1 | 86.02 | 87.23 | 86.02 | 86.02 | 86.02 | 86.02 | 86.02 |
| IU-Xray | neg_spec | 99.64 | 99.64 | 99.64 | 99.64 | 99.64 | 99.64 | 99.64 |

### Joint diagnostic evidence

| Arm | Joint /395 | With positive /395 | Absence only /395 | Trace TP /699 | Checklist TP /699 | False presence | False absence |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Outcome | 162 | 56 | 106 | 222 | 414 | 100 | 151 |
| Occlusion | 0 | 0 | 0 | 16 | 514 | 14 | 1 |
| VALOR | 0 | 0 | 0 | 215 | 407 | 388 | 3 |
| v3 | 189 | 15 | 174 | 63 | 333 | 35 | 165 |
| v4 | 218 | 31 | 187 | 70 | 339 | 34 | 128 |
| v5 | 209 | 27 | 182 | 68 | 304 | 31 | 130 |
| v6 | 166 | 40 | 126 | 110 | 368 | 89 | 129 |

A Joint success requires the correct diagnosis and at least three distinct supported criteria without an invalid or contradicted observation under the fixed parser. A success can contain only supported absences. The two subgroups above form a partition. Checklist and free-trace coverage have the same denominator but come from different responses.

### Single-positive training cases

| Response source | Scorer | Truthful mentions | Rewarded | Mean raw | Process lower | Process upper |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| v4 | v4 | 227 | 41 | -0.32929 | -0.10995 | -0.10995 |
| v4 | v6 replay | 227 | 157 | +0.27950 | +0.14310 | +0.14365 |
| v5 | v5 | 249 | 97 | -0.27385 | -0.03879 | -0.03879 |
| v5 | v6 replay | 249 | 172 | +0.26628 | +0.13021 | +0.13046 |
| v6 | v6 | 517 | 305 | +0.10953 | +0.09884 | +0.09884 |

The 76 single-positive training cases contributed 3,968 free diagnosis replies. The policy mentioned the truthful positive in 49 distinct cases. The mean process contribution is conditional on a first consistent, aligned positive mention. A replay keeps the old replies and bounds unknown scores in the normalization group. The actual v6 row also includes changes to the generated claims. See the [training replay](TASK-008_calibration.md) and [on-policy measurements](TASK-008_on_policy.md) for direct questions, omission counts and observed errors.

### Rewarded positive claims over training

Both policies saw the same prompt groups. Each row gives the number of positive payments on the indicated claims per 1,000 generated responses, accumulated from the beginning of training. The three components add to the change in reward frequency. The [replay analysis](TASK-008_reward_drift.md) defines the two-rule comparison, its numerical residual, the 95% cluster intervals and the negative-claim breakdown. It describes the two saved streams. It cannot isolate the causal effect of a new training run.

| Through step | Panel | Claim | v4 | v6 | Change per 1,000 and 95% CI | Scoring | Replies | Residual |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 200 | Derm7pt | true present | 154.92 | 221.56 | +66.64 [+47.45, +87.21] | +48.16 | +20.35 | -1.88 |
| 200 | Derm7pt | false present | 3.59 | 24.53 | +20.94 [+12.61, +30.18] | +13.95 | +6.84 | +0.16 |
| 200 | SkinCon | true present | 297.71 | 224.38 | -73.33 [-88.72, -58.19] | -75.10 | +0.52 | +1.25 |
| 200 | SkinCon | false present | 12.40 | 10.83 | -1.56 [-7.80, +4.32] | -2.86 | +1.09 | +0.21 |
| 200 | IU-Xray | true present | 69.06 | 69.38 | +0.31 [+0.00, +0.97] | +0.00 | +0.31 | +0.00 |
| 200 | IU-Xray | false present | 0.00 | 0.31 | +0.31 [+0.00, +0.96] | +0.31 | +0.00 | +0.00 |
| 400 | Derm7pt | true present | 145.35 | 222.54 | +77.19 [+56.35, +99.53] | +58.75 | +20.98 | -2.54 |
| 400 | Derm7pt | false present | 3.48 | 32.85 | +29.38 [+18.64, +40.99] | +18.79 | +10.66 | -0.08 |
| 400 | SkinCon | true present | 308.07 | 235.83 | -72.24 [-83.73, -61.69] | -72.08 | +0.47 | -0.62 |
| 400 | SkinCon | false present | 15.57 | 9.32 | -6.25 [-10.94, -1.79] | -7.34 | +0.99 | +0.10 |
| 400 | IU-Xray | true present | 67.03 | 72.81 | +5.78 [+1.38, +11.41] | +7.03 | +0.00 | -1.25 |
| 400 | IU-Xray | false present | 0.00 | 0.16 | +0.16 [+0.00, +0.48] | +0.16 | +0.00 | +0.00 |
| 600 | Derm7pt | true present | 141.41 | 224.06 | +82.66 [+61.26, +105.10] | +60.21 | +23.49 | -1.04 |
| 600 | Derm7pt | false present | 3.57 | 35.78 | +32.21 [+20.27, +44.72] | +19.87 | +12.40 | -0.05 |
| 600 | SkinCon | true present | 309.24 | 234.34 | -74.90 [-84.13, -65.86] | -74.97 | +0.17 | -0.10 |
| 600 | SkinCon | false present | 14.86 | 7.64 | -7.22 [-10.87, -3.53] | -8.23 | +0.66 | +0.35 |
| 600 | IU-Xray | true present | 62.19 | 68.54 | +6.35 [+1.93, +11.86] | +6.35 | -0.00 | +0.00 |
| 600 | IU-Xray | false present | 0.00 | 0.10 | +0.10 [+0.00, +0.32] | +0.10 | +0.00 | +0.00 |

The v6 training set of 153,600 continuations contained 8 malformed and 0 length-capped responses. Eligibility was decided on the frozen training bank before sampling this stream. A change in on-policy error rates limits how well the original gate generalizes.

### Where did incorrect training evidence receive positive credit?

In 19,200 free diagnosis replies the v6 run had 1170 rewarded false positive mentions across 35 training cases. A correct diagnosis accompanied 1046 of them. The blue-whitish veil criterion accounted for 869 such payments. The [opportunity analysis](TASK-008_opportunities.md) is post hoc. It includes all seven annotated criteria per response, even those the policy omitted. These counts describe training trajectories and cannot establish out-of-sample performance.

| False presence by criterion | Opportunities | v4 asserted | v6 asserted | v4 paid | v6 paid | v6 paid with correct diagnosis |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| atypical pigment network | 15216 | 177 | 241 | 57 | 65 | 65 |
| blue-whitish veil | 15336 | 299 | 1094 | 0 | 869 | 770 |
| dotted or linear irregular vessels | 17984 | 10 | 264 | 0 | 210 | 185 |
| irregular dots or globules | 10120 | 50 | 132 | 11 | 26 | 26 |
| irregular pigmentation | 13160 | 71 | 119 | 0 | 0 | 0 |
| irregular streaks | 14760 | 33 | 54 | 0 | 0 | 0 |
| regression structures | 14888 | 149 | 258 | 22 | 0 | 0 |

### Paired differences for Qwen v6

Values are changes in percentage points with 95% intervals from 10,000 paired draws. The [full matched tables](TASK-008_matched.md) give independent units and DDI counts. The [decision record](TASK-008_decision.md) gives all eight checks on unrounded scores. Repeated evaluation of these benchmarks and one seed limit interpretation. These intervals describe case sampling only. Image grouping does not establish patient independence.

| Panel | Measure | vs Outcome | vs Occlusion | vs VALOR | vs v3 | vs v4 | vs v5 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | +0.79 [-2.63, +3.83] | -0.31 [-6.71, +6.00] | -5.82 [-11.06, -1.13] | -5.23 [-10.36, -0.68] | -2.74 [-6.19, +0.04] | +1.85 [-2.70, +5.97] |
| Derm7pt | mal_sens | +0.00 [-4.95, +4.95] | -2.97 [-7.92, +1.98] | -2.97 [-7.92, +1.98] | +3.96 [+0.99, +7.92] | -1.98 [-4.95, +0.00] | +3.96 [-0.99, +9.90] |
| Derm7pt | acc | -0.25 [-2.28, +1.77] | +0.25 [-2.03, +2.78] | +0.25 [-2.03, +2.53] | -1.27 [-3.29, +0.76] | -1.52 [-3.29, +0.25] | +0.76 [-1.77, +3.29] |
| Derm7pt | macro_f1 | +0.30 [-2.57, +3.03] | -1.44 [-6.99, +3.67] | -3.70 [-8.43, +0.24] | -5.36 [-10.54, -0.80] | -2.13 [-4.94, +0.21] | +0.46 [-4.06, +4.52] |
| Derm7pt_findings | pos_f1 | -3.10 [-5.60, -0.71] | -6.06 [-9.23, -3.06] | -3.93 [-6.45, -1.42] | +1.57 [-0.16, +3.33] | +1.13 [-0.50, +2.81] | +4.06 [+2.01, +6.13] |
| Derm7pt_findings | neg_spec | +1.94 [+0.88, +3.00] | +9.05 [+7.58, +10.53] | +0.34 [-0.69, +1.36] | -2.57 [-3.35, -1.81] | -2.27 [-3.06, -1.53] | -3.73 [-4.68, -2.86] |
| SkinCon | pos_f1 | -0.09 [-0.65, +0.48] | +4.91 [+4.10, +5.74] | -0.14 [-0.66, +0.40] | +0.58 [+0.01, +1.16] | -0.09 [-0.63, +0.46] | -0.64 [-1.24, -0.04] |
| SkinCon | neg_spec | +0.07 [-0.04, +0.19] | +2.41 [+2.23, +2.60] | +0.07 [-0.04, +0.18] | +0.41 [+0.30, +0.53] | +0.13 [+0.02, +0.24] | -0.17 [-0.29, -0.05] |
| SkinCon_seen | pos_f1 | +0.08 [-0.48, +0.66] | +4.84 [+4.05, +5.66] | +0.22 [-0.30, +0.75] | +0.99 [+0.40, +1.58] | +0.12 [-0.45, +0.71] | -0.27 [-0.89, +0.35] |
| SkinCon_seen | neg_spec | +0.16 [+0.03, +0.30] | +2.51 [+2.31, +2.73] | +0.20 [+0.07, +0.32] | +0.55 [+0.42, +0.68] | +0.23 [+0.10, +0.36] | -0.05 [-0.19, +0.09] |
| SkinCon_unseen | pos_f1 | -0.27 [-2.92, +2.38] | -0.36 [-4.01, +3.12] | -1.91 [-4.26, +0.49] | -3.62 [-6.47, -1.24] | -1.00 [-2.41, +0.38] | -1.88 [-3.86, +0.19] |
| SkinCon_unseen | neg_spec | -0.25 [-0.48, -0.05] | +2.04 [+1.67, +2.42] | -0.41 [-0.64, -0.21] | -0.06 [-0.24, +0.10] | -0.22 [-0.38, -0.06] | -0.59 [-0.80, -0.40] |
| DDI | acc | +3.35 [+0.76, +5.95] | +2.90 [+0.30, +5.64] | +1.22 [-1.98, +4.42] | +5.34 [+3.05, +7.62] | +1.52 [-0.30, +3.35] | +1.52 [-0.46, +3.66] |
| DDI | bacc | +1.51 [-1.48, +4.39] | +3.09 [+0.03, +6.20] | +1.96 [-1.57, +5.58] | +3.61 [+1.33, +5.91] | +1.41 [-0.38, +3.27] | +1.03 [-1.27, +3.34] |
| DDI | mal_sens | -2.34 [-7.55, +2.79] | +3.51 [-1.75, +8.84] | +3.51 [-2.48, +9.73] | +0.00 [-3.64, +3.57] | +1.17 [-1.72, +4.02] | +0.00 [-4.09, +3.91] |
| DDI-V-VI | acc | +3.38 [-1.45, +8.21] | +2.42 [-2.90, +7.73] | +4.35 [-1.93, +11.11] | +3.86 [-0.48, +8.21] | +0.48 [-2.90, +4.35] | -0.48 [-4.83, +3.86] |
| DDI-V-VI | bacc | -0.71 [-6.97, +5.46] | +2.30 [-4.45, +9.14] | +5.01 [-2.47, +12.84] | +1.06 [-3.10, +4.76] | +0.31 [-3.34, +4.07] | -2.50 [-7.92, +2.57] |
| DDI-V-VI | mal_sens | -8.33 [-20.00, +2.50] | +2.08 [-10.20, +14.58] | +6.25 [-7.14, +20.00] | -4.17 [-10.64, +0.00] | +0.00 [-6.12, +6.12] | -6.25 [-15.91, +2.27] |
| Fitzpatrick17k | acc | +0.80 [-0.23, +1.80] | +1.77 [+0.63, +2.87] | +2.33 [+1.17, +3.50] | -0.47 [-1.37, +0.40] | +0.20 [-0.53, +0.93] | +0.53 [-0.20, +1.27] |
| Fitzpatrick17k | bacc | +0.80 [-0.22, +1.80] | +1.77 [+0.63, +2.88] | +2.33 [+1.16, +3.48] | -0.47 [-1.35, +0.41] | +0.20 [-0.53, +0.93] | +0.53 [-0.21, +1.27] |
| Fitzpatrick17k | mal_sens | +0.13 [-1.46, +1.72] | +2.27 [+0.47, +4.02] | +3.80 [+1.93, +5.63] | -2.13 [-3.53, -0.79] | -0.07 [-1.13, +1.02] | +0.47 [-0.66, +1.61] |
| MedThinkVQA | acc | +1.11 [-0.28, +2.50] | +0.42 [-0.83, +1.67] | +0.14 [-1.39, +1.67] | -0.69 [-1.67, +0.28] | -0.69 [-1.94, +0.56] | -0.28 [-1.39, +0.83] |
| IU-Xray | pos_f1 | +0.00 [+0.00, +0.00] | -1.21 [-4.25, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| IU-Xray | neg_spec | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |

### Reproduction record

The reference passes, 600-step Qwen run and its clinical evaluation used 22.207 allocated GPU-hours. The [resource ledger](TASK-008_compute.md) includes both reference passes. The [GPU report](TASK-008_gpu.md) includes transition time. Independent inspection reopened 115 files and 6,526,218,792 bytes across 7 complete snapshots. The prompt digest matches Outcome at all 600 steps. We replayed 153,600 training continuations and 78,302 clinical generations. The ledger has 25 new rows and all 868 prior rows have their original bytes. Prefix SHA-256 fe1d2cb6c91c6eedaefd8e47d7b35bdc6933ece7cb532fc9932072eeb6d014c1. Full SHA-256 bf4fa4a7cfc10337b277fe29269c89353bbcaefb7cb090db8cf15d0938a88c2d. Training revision 5b9f59b5f203b0c8392f2e6dfb9f855a82673f65. Terminal adapter SHA-256 f236ae8d0186cfe8f7693356f483fbe0d469f5b0bc620651739404574c2efe00.

| Cohort | Tests passed | Warnings |
| --- | ---: | ---: |
| derm7pt_acl_v1 | 581 | 5 |
| derm7pt_v1 | 581 | 5 |
| train_filtered_v1 | 581 | 5 |
| original | 581 | 5 |

| Local file under outputs/v6 | SHA-256 |
| --- | --- |
| workload.json | c78deed9fd8aaa042fa9dd78d804a5feb90cc8f250fc705784cce5cb9c541435 |
| checkpoint_inventory.json | 407f6e2ae260c253d9c563d6c6fdbf5ba4eaca0299d330e15ac59df3dbfff3a0 |
| ledger.json | b6369ceb9347b98087d4a1bdac152a7cfe0b9720eabc16182bb8794a965eaa2b |
| resources.json | e615230ad9877d62a242b6ef1710835abc3d4858751332dedb33cd45ab0cffd9 |
| gpu_summary.json | 4b49ac05c904156adac4aba5aa7821f1d474bcc5ca87a1cd1d94841cb913136a |
| calibration/q9.json | d545450cf5162793bcb63d6e37c26c0abbbddc821495de453452b8abd41531f4 |
| calibration/mg4.json | 5fae282acdb99b2df7252bb28eca6898533d8543aeae8456186e289afa9d9f40 |
| train/q9_cvc_acl_v6_600.json | 48d8e57302bd824e88fc955601b2d5a3f30b5db0cc416ce4d256344a1b8bfb4c |
| clinical/q9_cvc_acl_v6.json | 29c9626a668c9cec5598bb6b89e4c55e55da0490839ae230a8ba94a97a830a3d |
| clinical/q9_cvc_acl_v6_joint_detail.json | acf58a835446636e039a1efbad32ba62431698777fd20f11a3a960247ce12054 |
| development/q9_cvc_acl_v6.json | 4f58ce33413735219a8b4c03777a18624c00c7d552490d18e154d35f0319b988 |
| mentions/q9_cvc_acl_v6.json | 620803f6822051942db8139b0c6463e1d097bcfd846886047db2b240fd74cdcf |
| train/reward_drift_200.json | 7208d31f98ba4370ead866fadf95a07dad2dd88beccf496a5456ead39b7c43d4 |
| train/reward_drift_400.json | e7613ef592e5b0ad93e6e5fd48fb87d3e9f549253ec20d616a2c968d01ad1cec |
| train/reward_drift_600.json | a4d9ecd5292b93b4f086acea59665e8e3c0556f2d639dfebc2938842815f856d |
| train/opportunities_400.json | 45b5af46a7ae69aeb7b5bef5f01a5db08247fa1d4b7bbf35c9f1c143b5d9a6dc |
| train/opportunities_600.json | 2b345ab1ec394e73c9efcd71af6499f55cec1e367256c76a7c0ec321ba30f824 |
