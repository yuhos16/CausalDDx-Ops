# TASK-013 · Preserve the clinical denominators and register prior image exclusions

## Preserve the clinical denominators and register prior image exclusions · 2026-12-19T09:55:42Z

We will check all 12 registered clinical contrasts and the two historical CausalDDx minus Outcome-GRPO contrasts on previously frozen input subsets. The seven new policies have no test responses at registration. The two historical contrasts are retrospective and were already known. This supplement cannot change the primary denominators, selection or leaderboard.

### What the subsets mean

The current training fold already excludes potentially matching training views. The earlier review flags reflect older input pools. A flag concerns a candidate image match and does not demonstrate exposure during training. Lack of a flag cannot establish independence of patients or of pretraining data.

Derm7pt has three distinct checks. Frozen train removes cases flagged against the earlier training pool. Conservative also removes cases flagged against the official training and validation pools. The single-view exclusion drops the two cases with only one unique input path. It examines view availability. Each mask keeps or removes all seven checklist questions and the associated diagnosis together.

We use the extended review on the other panels. The 602 retained SkinCon images form 600 content clusters. Each retains its 38 seen and 10 unseen questions. Fitzpatrick17k uses the follow-up list of 2,753 retained cases. All remaining DDI cases enter the overall comparison and the V–VI subgroup is recomputed within it. Both MedThinkVQA and IU-Xray retain all original questions, so we do not repeat their unchanged comparisons.

| Panel | Exclusion | Original questions | Retained questions | SHA-256 of sorted retained identifiers |
| --- | --- | ---: | ---: | ---: |
| Derm7pt | frozen_train | 395 | 386 | 5768f71c06000cd113f5152cdfa3a2631a32a06579f03d83d4b1181c5b5dbdc8 |
| Derm7pt | conservative | 395 | 342 | e9a11cb6ead9f98c182affd78182944c4339281d6690b651b6ad920f579dae37 |
| Derm7pt | single_view | 395 | 393 | a5abd6fa51eb3af34da158417250ef707e907cc064512d8a256524d10cf17947 |
| Derm7pt_findings | frozen_train | 2765 | 2702 | 01bb79c208fa6f8a33149cf0b07465616b9e067788d2b4a4018e2c6988a9f5d8 |
| Derm7pt_findings | conservative | 2765 | 2394 | 9628b01971c4e46f6773257239322b483f6c59268f829151edb866c6cd46c4bc |
| Derm7pt_findings | single_view | 2765 | 2751 | 2595551e2de8244a01c95b2feac72d371d59c05b14cda570f3f8d4b83b4d2beb |
| SkinCon | reviewed | 31008 | 28896 | b618caac3c68fdcfbaf213ce3d84687a733b481ef1e00c4cbbc9b0cd8594e7c6 |
| DDI | reviewed | 656 | 654 | ac2da479c0eacb71e2297ed1b83e18b5f688a05e4dc9feda4dc4c5f71938f390 |
| Fitzpatrick17k | reviewed | 3000 | 2753 | efeb73dbccb95e90e66c9340aa938c3806c50568c25525a911aabc2b2f838d47 |
| IU-Xray | reviewed | 607 | 607 | 5b46309299adaea2755d8f3239e7795ea81e432351277218118d2b75d2b04b72 |
| MedThinkVQA | reviewed | 720 | 720 | 82b32725fa64237458b41857b29d8fce8aa9e43c31c60a997d69fbff6cffc7dd |

### Comparison plan

We keep structured first answers and count invalid calls as errors. Each contrast reports the same left-minus-right direction as the [paired clinical protocol](TASK-013_clinical_protocol.md). We will reuse 10,000 paired bootstrap draws with seed 2027 within each analysis. We stratify Derm7pt diagnostic outcomes by reference diagnosis and resample the checklist by case. Other panels use the original content groups or cases. Every new full-set estimate and interval must reproduce the primary comparison exactly. A separate scikit-learn path checks every point estimate. Intervals are pointwise and the subsets overlap. We will show all masks without ranking them.

The two historical anchors were used to test the replay path. Input checks read the earlier review and question identifiers independently of classifications or answers. Earlier Derm7pt review 46c9ba6aed5a7687dd6da1b9a492feae9fdfedc15403d4c4fd00567e5a03f189. Original geometry review b4f0d1ca77e7be97cee798fd23b613f3d4b9dd83873f61e29a99a0c5b49fdcca. Follow-up review ff84a2dd59f01537ba935f0179ccbf399c31ee47da4c5857bb4551d631e5accd. Plan 8613b4bd295a3d8b0a6f11a07a5b9db7be735ea43481ae29c13eacc2ee83afa6. Program b4145c3b73e23b2bb526224bc678bf4a59a3859cdefb7e5183ff44979bedc40f. Revision a62d9a612a39bb7cc414341ab71a397ab2830521.

## Check image exclusions for the two historical CausalDDx comparisons · 2026-12-19T09:56:23Z

We checked 2 comparisons and 38 paired differences on the registered subsets. The original and screened estimates use fixed structured first answers. No model, threshold or test cohort has changed.

The full and restricted differences are in percentage points. The two policy columns give restricted levels in percent. The final two columns count restricted invalid decisions. N counts questions and clusters count bootstrap units. All differences use left minus right with 10,000 paired draws.

### q9_cvc_acl_v4 minus q9_outcome_acl_v2

| Panel | Exclusion | Metric | N | Clusters | Full difference [95% CI] | Left | Right | Restricted difference [95% CI] | Invalid left | Invalid right |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Diagnosis | Frozen train | BAcc | 386 | 386 | +3.53 [+0.74, +6.41] | 60.50 | 57.40 | +3.11 [+0.45, +6.00] | 0 | 1 |
| Diagnosis | Frozen train | Sens. | 386 | 386 | +1.98 [-1.98, +5.94] | 61.62 | 59.60 | +2.02 [-2.02, +6.06] | 0 | 1 |
| Diagnosis | Conservative | BAcc | 342 | 342 | +3.53 [+0.74, +6.41] | 61.44 | 58.62 | +2.82 [+0.13, +5.74] | 0 | 1 |
| Diagnosis | Conservative | Sens. | 342 | 342 | +1.98 [-1.98, +5.94] | 64.44 | 62.22 | +2.22 [-2.22, +6.67] | 0 | 1 |
| Diagnosis | Single-view exclusion | BAcc | 393 | 393 | +3.53 [+0.74, +6.41] | 60.71 | 57.09 | +3.62 [+0.82, +6.50] | 0 | 1 |
| Diagnosis | Single-view exclusion | Sens. | 393 | 393 | +1.98 [-1.98, +5.94] | 63.00 | 61.00 | +2.00 [-2.00, +6.00] | 0 | 1 |
| Checklist | Frozen train | Pos F1 | 2702 | 386 | -4.22 [-6.70, -1.97] | 57.74 | 62.02 | -4.28 [-6.69, -2.02] | 0 | 0 |
| Checklist | Frozen train | Spec. | 2702 | 386 | +4.21 [+3.21, +5.24] | 93.45 | 89.34 | +4.12 [+3.16, +5.13] | 0 | 0 |
| Checklist | Conservative | Pos F1 | 2394 | 342 | -4.22 [-6.70, -1.97] | 58.61 | 62.20 | -3.59 [-6.14, -1.27] | 0 | 0 |
| Checklist | Conservative | Spec. | 2394 | 342 | +4.21 [+3.21, +5.24] | 93.43 | 89.44 | +3.99 [+2.95, +5.07] | 0 | 0 |
| Checklist | Single-view exclusion | Pos F1 | 2751 | 393 | -4.22 [-6.70, -1.97] | 57.78 | 61.91 | -4.13 [-6.56, -1.86] | 0 | 0 |
| Checklist | Single-view exclusion | Spec. | 2751 | 393 | +4.21 [+3.21, +5.24] | 93.38 | 89.15 | +4.23 [+3.23, +5.26] | 0 | 0 |
| SkinCon | Reviewed | Pos F1 | 28896 | 600 | +0.01 [-0.44, +0.44] | 62.57 | 62.78 | -0.21 [-0.66, +0.25] | 0 | 0 |
| SkinCon | Reviewed | Spec. | 28896 | 600 | -0.06 [-0.15, +0.03] | 94.37 | 94.46 | -0.09 [-0.19, +0.00] | 0 | 0 |
| SkinCon unseen | Reviewed | Pos F1 | 6020 | 600 | +0.73 [-1.57, +3.11] | 28.41 | 28.17 | +0.24 [-2.15, +2.59] | 0 | 0 |
| SkinCon seen | Reviewed | Pos F1 | 22876 | 600 | -0.04 [-0.47, +0.41] | 65.27 | 65.50 | -0.23 [-0.69, +0.23] | 0 | 0 |
| DDI | Reviewed | BAcc | 654 | 654 | +0.10 [-2.86, +2.98] | 65.08 | 64.97 | +0.11 [-2.85, +2.98] | 0 | 0 |
| DDI V–VI | Reviewed | Sens. | 207 | 207 | -8.33 [-20.00, +2.50] | 50.00 | 58.33 | -8.33 [-20.00, +2.50] | 0 | 0 |
| Fitzpatrick17k | Reviewed | BAcc | 2753 | 2753 | +0.60 [-0.40, +1.60] | 78.47 | 77.96 | +0.51 [-0.54, +1.56] | 0 | 0 |

### mg4_cvc_acl_v4 minus mg4_outcome_acl_v2

| Panel | Exclusion | Metric | N | Clusters | Full difference [95% CI] | Left | Right | Restricted difference [95% CI] | Invalid left | Invalid right |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Diagnosis | Frozen train | BAcc | 386 | 386 | +4.26 [-1.57, +10.26] | 59.77 | 55.47 | +4.30 [-1.78, +10.38] | 0 | 0 |
| Diagnosis | Frozen train | Sens. | 386 | 386 | +4.95 [+0.00, +10.89] | 56.57 | 51.52 | +5.05 [+0.00, +10.10] | 0 | 0 |
| Diagnosis | Conservative | BAcc | 342 | 342 | +4.26 [-1.57, +10.26] | 59.96 | 55.60 | +4.35 [-2.00, +11.10] | 0 | 0 |
| Diagnosis | Conservative | Sens. | 342 | 342 | +4.95 [+0.00, +10.89] | 56.67 | 52.22 | +4.44 [+0.00, +10.00] | 0 | 0 |
| Diagnosis | Single-view exclusion | BAcc | 393 | 393 | +4.26 [-1.57, +10.26] | 59.73 | 55.42 | +4.31 [-1.48, +10.41] | 0 | 0 |
| Diagnosis | Single-view exclusion | Sens. | 393 | 393 | +4.95 [+0.00, +10.89] | 58.00 | 53.00 | +5.00 [+0.00, +11.00] | 0 | 0 |
| Checklist | Frozen train | Pos F1 | 2702 | 386 | -1.87 [-3.99, +0.16] | 51.90 | 53.85 | -1.95 [-4.15, +0.14] | 0 | 0 |
| Checklist | Frozen train | Spec. | 2702 | 386 | +1.45 [+0.69, +2.25] | 92.56 | 91.22 | +1.34 [+0.58, +2.13] | 0 | 0 |
| Checklist | Conservative | Pos F1 | 2394 | 342 | -1.87 [-3.99, +0.16] | 51.54 | 53.88 | -2.34 [-4.67, -0.17] | 0 | 0 |
| Checklist | Conservative | Spec. | 2394 | 342 | +1.45 [+0.69, +2.25] | 92.42 | 91.07 | +1.35 [+0.54, +2.17] | 0 | 0 |
| Checklist | Single-view exclusion | Pos F1 | 2751 | 393 | -1.87 [-3.99, +0.16] | 52.44 | 54.32 | -1.88 [-4.07, +0.16] | 0 | 0 |
| Checklist | Single-view exclusion | Spec. | 2751 | 393 | +1.45 [+0.69, +2.25] | 92.65 | 91.19 | +1.46 [+0.69, +2.26] | 0 | 0 |
| SkinCon | Reviewed | Pos F1 | 28896 | 600 | -10.15 [-10.95, -9.36] | 49.59 | 59.70 | -10.11 [-10.93, -9.30] | 0 | 0 |
| SkinCon | Reviewed | Spec. | 28896 | 600 | -4.32 [-4.58, -4.06] | 89.24 | 93.52 | -4.28 [-4.55, -4.01] | 0 | 0 |
| SkinCon unseen | Reviewed | Pos F1 | 6020 | 600 | -15.24 [-19.20, -11.33] | 10.47 | 25.81 | -15.34 [-19.44, -11.06] | 0 | 0 |
| SkinCon seen | Reviewed | Pos F1 | 22876 | 600 | -2.69 [-3.26, -2.14] | 59.89 | 62.59 | -2.70 [-3.25, -2.13] | 0 | 0 |
| DDI | Reviewed | BAcc | 654 | 654 | +2.22 [-1.00, +5.42] | 64.23 | 62.01 | +2.22 [-1.00, +5.46] | 0 | 0 |
| DDI V–VI | Reviewed | Sens. | 207 | 207 | -4.17 [-14.63, +5.77] | 33.33 | 37.50 | -4.17 [-14.63, +5.77] | 0 | 0 |
| Fitzpatrick17k | Reviewed | BAcc | 2753 | 2753 | -0.23 [-1.28, +0.78] | 76.47 | 76.66 | -0.18 [-1.26, +0.88] | 0 | 0 |

The DDI V–VI subgroup is unchanged by this review. Sensitivity refers to melanoma on Derm7pt and malignant lesions on DDI. Analysis SHA-256 027ac8f90807d7035fc9fdba7005735631ba164603675bedf30ca45e1ceb313c. Guard 419fdcd117e697e3151fd30b95cbe380dd3a9c64b3f24a71a654ba7d08ce65a8.

## Check image exclusions for both supervised step controls · 2026-12-19T12:34:06Z

We checked 4 comparisons and 76 paired differences on the registered subsets. The original and screened estimates use fixed structured first answers. No model, threshold or test cohort has changed.

The full and restricted differences are in percentage points. The two policy columns give restricted levels in percent. The final two columns count restricted invalid decisions. N counts questions and clusters count bootstrap units. All differences use left minus right with 10,000 paired draws.

### q9_steplabel_acl_v4 minus q9_cvc_acl_v4

| Panel | Exclusion | Metric | N | Clusters | Full difference [95% CI] | Left | Right | Restricted difference [95% CI] | Invalid left | Invalid right |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Diagnosis | Frozen train | BAcc | 386 | 386 | -1.98 [-5.07, +1.33] | 58.51 | 60.50 | -2.00 [-5.14, +1.48] | 0 | 0 |
| Diagnosis | Frozen train | Sens. | 386 | 386 | +0.99 [+0.00, +2.97] | 62.63 | 61.62 | +1.01 [+0.00, +3.03] | 0 | 0 |
| Diagnosis | Conservative | BAcc | 342 | 342 | -1.98 [-5.07, +1.33] | 59.35 | 61.44 | -2.09 [-5.40, +1.59] | 0 | 0 |
| Diagnosis | Conservative | Sens. | 342 | 342 | +0.99 [+0.00, +2.97] | 65.56 | 64.44 | +1.11 [+0.00, +3.33] | 0 | 0 |
| Diagnosis | Single-view exclusion | BAcc | 393 | 393 | -1.98 [-5.07, +1.33] | 58.65 | 60.71 | -2.06 [-5.15, +1.25] | 0 | 0 |
| Diagnosis | Single-view exclusion | Sens. | 393 | 393 | +0.99 [+0.00, +2.97] | 64.00 | 63.00 | +1.00 [+0.00, +3.00] | 0 | 0 |
| Checklist | Frozen train | Pos F1 | 2702 | 386 | +2.46 [-0.34, +5.37] | 60.19 | 57.74 | +2.45 [-0.41, +5.46] | 0 | 0 |
| Checklist | Frozen train | Spec. | 2702 | 386 | -4.31 [-5.47, -3.20] | 89.09 | 93.45 | -4.37 [-5.52, -3.25] | 0 | 0 |
| Checklist | Conservative | Pos F1 | 2394 | 342 | +2.46 [-0.34, +5.37] | 60.09 | 58.61 | +1.48 [-1.42, +4.49] | 0 | 0 |
| Checklist | Conservative | Spec. | 2394 | 342 | -4.31 [-5.47, -3.20] | 89.10 | 93.43 | -4.33 [-5.59, -3.12] | 0 | 0 |
| Checklist | Single-view exclusion | Pos F1 | 2751 | 393 | +2.46 [-0.34, +5.37] | 60.14 | 57.78 | +2.36 [-0.48, +5.26] | 0 | 0 |
| Checklist | Single-view exclusion | Spec. | 2751 | 393 | -4.31 [-5.47, -3.20] | 89.05 | 93.38 | -4.33 [-5.49, -3.22] | 0 | 0 |
| SkinCon | Reviewed | Pos F1 | 28896 | 600 | +0.32 [-0.13, +0.77] | 63.09 | 62.57 | +0.52 [+0.07, +0.99] | 0 | 0 |
| SkinCon | Reviewed | Spec. | 28896 | 600 | +0.14 [+0.04, +0.23] | 94.54 | 94.37 | +0.17 [+0.08, +0.27] | 0 | 0 |
| SkinCon unseen | Reviewed | Pos F1 | 6020 | 600 | -0.06 [-2.68, +2.45] | 28.82 | 28.41 | +0.41 [-2.22, +3.10] | 0 | 0 |
| SkinCon seen | Reviewed | Pos F1 | 22876 | 600 | +0.28 [-0.18, +0.73] | 65.73 | 65.27 | +0.46 [+0.01, +0.94] | 0 | 0 |
| DDI | Reviewed | BAcc | 654 | 654 | -2.58 [-5.48, +0.36] | 62.49 | 65.08 | -2.59 [-5.50, +0.35] | 0 | 0 |
| DDI V–VI | Reviewed | Sens. | 207 | 207 | -2.08 [-14.29, +10.20] | 47.92 | 50.00 | -2.08 [-14.29, +10.20] | 0 | 0 |
| Fitzpatrick17k | Reviewed | BAcc | 2753 | 2753 | -0.80 [-1.81, +0.23] | 77.96 | 78.47 | -0.51 [-1.52, +0.52] | 0 | 0 |

### q9_steplabel_acl_v4 minus q9_outcome_acl_v2

| Panel | Exclusion | Metric | N | Clusters | Full difference [95% CI] | Left | Right | Restricted difference [95% CI] | Invalid left | Invalid right |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Diagnosis | Frozen train | BAcc | 386 | 386 | +1.56 [-1.52, +4.96] | 58.51 | 57.40 | +1.11 [-1.93, +4.48] | 0 | 1 |
| Diagnosis | Frozen train | Sens. | 386 | 386 | +2.97 [-0.99, +7.92] | 62.63 | 59.60 | +3.03 [-1.01, +8.08] | 0 | 1 |
| Diagnosis | Conservative | BAcc | 342 | 342 | +1.56 [-1.52, +4.96] | 59.35 | 58.62 | +0.73 [-2.38, +4.31] | 0 | 1 |
| Diagnosis | Conservative | Sens. | 342 | 342 | +2.97 [-0.99, +7.92] | 65.56 | 62.22 | +3.33 [-1.11, +8.89] | 0 | 1 |
| Diagnosis | Single-view exclusion | BAcc | 393 | 393 | +1.56 [-1.52, +4.96] | 58.65 | 57.09 | +1.56 [-1.54, +5.05] | 0 | 1 |
| Diagnosis | Single-view exclusion | Sens. | 393 | 393 | +2.97 [-0.99, +7.92] | 64.00 | 61.00 | +3.00 [-1.00, +8.00] | 0 | 1 |
| Checklist | Frozen train | Pos F1 | 2702 | 386 | -1.76 [-3.77, +0.24] | 60.19 | 62.02 | -1.84 [-3.86, +0.20] | 0 | 0 |
| Checklist | Frozen train | Spec. | 2702 | 386 | -0.10 [-0.92, +0.74] | 89.09 | 89.34 | -0.25 [-1.05, +0.55] | 0 | 0 |
| Checklist | Conservative | Pos F1 | 2394 | 342 | -1.76 [-3.77, +0.24] | 60.09 | 62.20 | -2.11 [-4.31, +0.03] | 0 | 0 |
| Checklist | Conservative | Spec. | 2394 | 342 | -0.10 [-0.92, +0.74] | 89.10 | 89.44 | -0.34 [-1.23, +0.55] | 0 | 0 |
| Checklist | Single-view exclusion | Pos F1 | 2751 | 393 | -1.76 [-3.77, +0.24] | 60.14 | 61.91 | -1.77 [-3.78, +0.19] | 0 | 0 |
| Checklist | Single-view exclusion | Spec. | 2751 | 393 | -0.10 [-0.92, +0.74] | 89.05 | 89.15 | -0.10 [-0.93, +0.73] | 0 | 0 |
| SkinCon | Reviewed | Pos F1 | 28896 | 600 | +0.33 [+0.00, +0.64] | 63.09 | 62.78 | +0.31 [-0.03, +0.66] | 0 | 0 |
| SkinCon | Reviewed | Spec. | 28896 | 600 | +0.08 [+0.01, +0.14] | 94.54 | 94.46 | +0.08 [+0.01, +0.15] | 0 | 0 |
| SkinCon unseen | Reviewed | Pos F1 | 6020 | 600 | +0.67 [-1.17, +2.56] | 28.82 | 28.17 | +0.65 [-1.34, +2.71] | 0 | 0 |
| SkinCon seen | Reviewed | Pos F1 | 22876 | 600 | +0.24 [-0.07, +0.55] | 65.73 | 65.50 | +0.23 [-0.09, +0.57] | 0 | 0 |
| DDI | Reviewed | BAcc | 654 | 654 | -2.48 [-4.43, -0.70] | 62.49 | 64.97 | -2.48 [-4.42, -0.70] | 0 | 0 |
| DDI V–VI | Reviewed | Sens. | 207 | 207 | -10.42 [-20.00, -2.22] | 47.92 | 58.33 | -10.42 [-20.00, -2.22] | 0 | 0 |
| Fitzpatrick17k | Reviewed | BAcc | 2753 | 2753 | -0.20 [-0.90, +0.50] | 77.96 | 77.96 | +0.00 [-0.72, +0.71] | 0 | 0 |

### mg4_steplabel_acl_v4 minus mg4_cvc_acl_v4

| Panel | Exclusion | Metric | N | Clusters | Full difference [95% CI] | Left | Right | Restricted difference [95% CI] | Invalid left | Invalid right |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Diagnosis | Frozen train | BAcc | 386 | 386 | +1.83 [-3.76, +7.36] | 61.75 | 59.77 | +1.98 [-3.84, +7.63] | 0 | 0 |
| Diagnosis | Frozen train | Sens. | 386 | 386 | -12.87 [-19.80, -6.93] | 43.43 | 56.57 | -13.13 [-20.20, -7.07] | 0 | 0 |
| Diagnosis | Conservative | BAcc | 342 | 342 | +1.83 [-3.76, +7.36] | 62.22 | 59.96 | +2.26 [-4.06, +8.44] | 0 | 0 |
| Diagnosis | Conservative | Sens. | 342 | 342 | -12.87 [-19.80, -6.93] | 43.33 | 56.67 | -13.33 [-20.00, -6.67] | 0 | 0 |
| Diagnosis | Single-view exclusion | BAcc | 393 | 393 | +1.83 [-3.76, +7.36] | 61.61 | 59.73 | +1.88 [-3.73, +7.33] | 0 | 0 |
| Diagnosis | Single-view exclusion | Sens. | 393 | 393 | -12.87 [-19.80, -6.93] | 45.00 | 58.00 | -13.00 [-20.00, -7.00] | 0 | 0 |
| Checklist | Frozen train | Pos F1 | 2702 | 386 | -6.29 [-8.54, -4.04] | 45.87 | 51.90 | -6.03 [-8.35, -3.78] | 0 | 0 |
| Checklist | Frozen train | Spec. | 2702 | 386 | +2.08 [+1.30, +2.90] | 94.69 | 92.56 | +2.13 [+1.34, +2.99] | 0 | 0 |
| Checklist | Conservative | Pos F1 | 2394 | 342 | -6.29 [-8.54, -4.04] | 45.65 | 51.54 | -5.88 [-8.36, -3.43] | 0 | 0 |
| Checklist | Conservative | Spec. | 2394 | 342 | +2.08 [+1.30, +2.90] | 94.61 | 92.42 | +2.19 [+1.36, +3.07] | 0 | 0 |
| Checklist | Single-view exclusion | Pos F1 | 2751 | 393 | -6.29 [-8.54, -4.04] | 46.27 | 52.44 | -6.17 [-8.43, -3.91] | 0 | 0 |
| Checklist | Single-view exclusion | Spec. | 2751 | 393 | +2.08 [+1.30, +2.90] | 94.74 | 92.65 | +2.09 [+1.32, +2.91] | 0 | 0 |
| SkinCon | Reviewed | Pos F1 | 28896 | 600 | +11.30 [+10.45, +12.18] | 60.72 | 49.59 | +11.13 [+10.25, +12.00] | 0 | 0 |
| SkinCon | Reviewed | Spec. | 28896 | 600 | +4.79 [+4.54, +5.05] | 93.97 | 89.24 | +4.74 [+4.46, +5.00] | 0 | 0 |
| SkinCon unseen | Reviewed | Pos F1 | 6020 | 600 | +14.02 [+10.54, +17.53] | 24.65 | 10.47 | +14.18 [+10.40, +17.82] | 0 | 0 |
| SkinCon seen | Reviewed | Pos F1 | 22876 | 600 | +4.39 [+3.72, +5.05] | 64.12 | 59.89 | +4.23 [+3.56, +4.90] | 0 | 0 |
| DDI | Reviewed | BAcc | 654 | 654 | -0.53 [-3.80, +2.77] | 63.70 | 64.23 | -0.54 [-3.81, +2.79] | 0 | 0 |
| DDI V–VI | Reviewed | Sens. | 207 | 207 | +8.33 [+0.00, +18.75] | 41.67 | 33.33 | +8.33 [+0.00, +18.75] | 0 | 0 |
| Fitzpatrick17k | Reviewed | BAcc | 2753 | 2753 | -0.70 [-1.77, +0.41] | 75.75 | 76.47 | -0.73 [-1.86, +0.44] | 0 | 0 |

### mg4_steplabel_acl_v4 minus mg4_outcome_acl_v2

| Panel | Exclusion | Metric | N | Clusters | Full difference [95% CI] | Left | Right | Restricted difference [95% CI] | Invalid left | Invalid right |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Diagnosis | Frozen train | BAcc | 386 | 386 | +6.09 [+1.73, +11.02] | 61.75 | 55.47 | +6.28 [+1.81, +11.29] | 0 | 0 |
| Diagnosis | Frozen train | Sens. | 386 | 386 | -7.92 [-13.86, -2.97] | 43.43 | 51.52 | -8.08 [-14.14, -3.03] | 0 | 0 |
| Diagnosis | Conservative | BAcc | 342 | 342 | +6.09 [+1.73, +11.02] | 62.22 | 55.60 | +6.62 [+1.84, +11.96] | 0 | 0 |
| Diagnosis | Conservative | Sens. | 342 | 342 | -7.92 [-13.86, -2.97] | 43.33 | 52.22 | -8.89 [-15.56, -3.33] | 0 | 0 |
| Diagnosis | Single-view exclusion | BAcc | 393 | 393 | +6.09 [+1.73, +11.02] | 61.61 | 55.42 | +6.19 [+1.81, +11.14] | 0 | 0 |
| Diagnosis | Single-view exclusion | Sens. | 393 | 393 | -7.92 [-13.86, -2.97] | 45.00 | 53.00 | -8.00 [-14.00, -3.00] | 0 | 0 |
| Checklist | Frozen train | Pos F1 | 2702 | 386 | -8.16 [-10.78, -5.67] | 45.87 | 53.85 | -7.98 [-10.68, -5.53] | 0 | 0 |
| Checklist | Frozen train | Spec. | 2702 | 386 | +3.53 [+2.62, +4.53] | 94.69 | 91.22 | +3.47 [+2.56, +4.47] | 0 | 0 |
| Checklist | Conservative | Pos F1 | 2394 | 342 | -8.16 [-10.78, -5.67] | 45.65 | 53.88 | -8.22 [-11.07, -5.56] | 0 | 0 |
| Checklist | Conservative | Spec. | 2394 | 342 | +3.53 [+2.62, +4.53] | 94.61 | 91.07 | +3.54 [+2.55, +4.57] | 0 | 0 |
| Checklist | Single-view exclusion | Pos F1 | 2751 | 393 | -8.16 [-10.78, -5.67] | 46.27 | 54.32 | -8.05 [-10.69, -5.52] | 0 | 0 |
| Checklist | Single-view exclusion | Spec. | 2751 | 393 | +3.53 [+2.62, +4.53] | 94.74 | 91.19 | +3.55 [+2.63, +4.54] | 0 | 0 |
| SkinCon | Reviewed | Pos F1 | 28896 | 600 | +1.15 [+0.66, +1.64] | 60.72 | 59.70 | +1.02 [+0.55, +1.51] | 0 | 0 |
| SkinCon | Reviewed | Spec. | 28896 | 600 | +0.48 [+0.36, +0.59] | 93.97 | 93.52 | +0.45 [+0.34, +0.57] | 0 | 0 |
| SkinCon unseen | Reviewed | Pos F1 | 6020 | 600 | -1.22 [-2.75, +0.39] | 24.65 | 25.81 | -1.16 [-2.81, +0.57] | 0 | 0 |
| SkinCon seen | Reviewed | Pos F1 | 22876 | 600 | +1.69 [+1.19, +2.20] | 64.12 | 62.59 | +1.53 [+1.04, +2.05] | 0 | 0 |
| DDI | Reviewed | BAcc | 654 | 654 | +1.69 [-0.46, +3.88] | 63.70 | 62.01 | +1.69 [-0.44, +3.87] | 0 | 0 |
| DDI V–VI | Reviewed | Sens. | 207 | 207 | +4.17 [+0.00, +10.64] | 41.67 | 37.50 | +4.17 [+0.00, +10.64] | 0 | 0 |
| Fitzpatrick17k | Reviewed | BAcc | 2753 | 2753 | -0.93 [-1.71, -0.17] | 75.75 | 76.66 | -0.91 [-1.70, -0.12] | 0 | 0 |

The DDI V–VI subgroup is unchanged by this review. Sensitivity refers to melanoma on Derm7pt and malignant lesions on DDI. Analysis SHA-256 12597ac365aea1dc27384ff970e6f744a0c371297fd253128692a20ba5a08fde. Guard 46131e28abba596d923916a3129d88ec170a2068e133d25cf8a6f5d779fb2a0f.

## Check image exclusions for the matched MedGemma ablations · 2026-12-19T18:18:55Z

We checked 4 comparisons and 76 paired differences on the registered subsets. The original and screened estimates use fixed structured first answers. No model, threshold or test cohort has changed.

The full and restricted differences are in percentage points. The two policy columns give restricted levels in percent. The final two columns count restricted invalid decisions. N counts questions and clusters count bootstrap units. All differences use left minus right with 10,000 paired draws.

### mg4_cvc_acl_v4 minus mg4_cvc_noflip_acl_v4

| Panel | Exclusion | Metric | N | Clusters | Full difference [95% CI] | Left | Right | Restricted difference [95% CI] | Invalid left | Invalid right |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Diagnosis | Frozen train | BAcc | 386 | 386 | -2.95 [-7.36, +0.96] | 59.77 | 62.90 | -3.13 [-7.69, +1.12] | 0 | 0 |
| Diagnosis | Frozen train | Sens. | 386 | 386 | +6.93 [+1.98, +12.87] | 56.57 | 49.49 | +7.07 [+2.02, +13.13] | 0 | 0 |
| Diagnosis | Conservative | BAcc | 342 | 342 | -2.95 [-7.36, +0.96] | 59.96 | 63.45 | -3.49 [-8.48, +1.00] | 0 | 0 |
| Diagnosis | Conservative | Sens. | 342 | 342 | +6.93 [+1.98, +12.87] | 56.67 | 48.89 | +7.78 [+2.22, +14.44] | 0 | 0 |
| Diagnosis | Single-view exclusion | BAcc | 393 | 393 | -2.95 [-7.36, +0.96] | 59.73 | 62.70 | -2.97 [-7.36, +1.10] | 0 | 0 |
| Diagnosis | Single-view exclusion | Sens. | 393 | 393 | +6.93 [+1.98, +12.87] | 58.00 | 51.00 | +7.00 [+2.00, +13.00] | 0 | 0 |
| Checklist | Frozen train | Pos F1 | 2702 | 386 | +5.38 [+3.04, +7.91] | 51.90 | 46.60 | +5.30 [+2.95, +7.82] | 0 | 0 |
| Checklist | Frozen train | Spec. | 2702 | 386 | -2.27 [-3.18, -1.42] | 92.56 | 94.84 | -2.28 [-3.21, -1.42] | 0 | 0 |
| Checklist | Conservative | Pos F1 | 2394 | 342 | +5.38 [+3.04, +7.91] | 51.54 | 46.47 | +5.06 [+2.54, +7.84] | 0 | 0 |
| Checklist | Conservative | Spec. | 2394 | 342 | -2.27 [-3.18, -1.42] | 92.42 | 94.78 | -2.36 [-3.37, -1.39] | 0 | 0 |
| Checklist | Single-view exclusion | Pos F1 | 2751 | 393 | +5.38 [+3.04, +7.91] | 52.44 | 47.04 | +5.40 [+3.01, +7.93] | 0 | 0 |
| Checklist | Single-view exclusion | Spec. | 2751 | 393 | -2.27 [-3.18, -1.42] | 92.65 | 94.94 | -2.29 [-3.18, -1.43] | 0 | 0 |
| SkinCon | Reviewed | Pos F1 | 28896 | 600 | -3.63 [-4.15, -3.13] | 49.59 | 53.24 | -3.65 [-4.19, -3.13] | 0 | 0 |
| SkinCon | Reviewed | Spec. | 28896 | 600 | -1.50 [-1.69, -1.30] | 89.24 | 90.75 | -1.51 [-1.71, -1.31] | 0 | 0 |
| SkinCon unseen | Reviewed | Pos F1 | 6020 | 600 | -4.57 [-5.81, -3.29] | 10.47 | 15.03 | -4.56 [-5.85, -3.23] | 0 | 0 |
| SkinCon seen | Reviewed | Pos F1 | 22876 | 600 | +0.12 [-0.30, +0.53] | 59.89 | 59.77 | +0.11 [-0.32, +0.55] | 0 | 0 |
| DDI | Reviewed | BAcc | 654 | 654 | +0.34 [-2.68, +3.33] | 64.23 | 63.99 | +0.25 [-2.77, +3.20] | 0 | 0 |
| DDI V–VI | Reviewed | Sens. | 207 | 207 | -2.08 [-13.04, +8.89] | 33.33 | 35.42 | -2.08 [-13.04, +8.89] | 0 | 0 |
| Fitzpatrick17k | Reviewed | BAcc | 2753 | 2753 | -0.43 [-1.27, +0.41] | 76.47 | 76.98 | -0.51 [-1.40, +0.38] | 0 | 0 |

### mg4_cvc_acl_v4 minus mg4_cvc_nogate_acl_v4

| Panel | Exclusion | Metric | N | Clusters | Full difference [95% CI] | Left | Right | Restricted difference [95% CI] | Invalid left | Invalid right |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Diagnosis | Frozen train | BAcc | 386 | 386 | +4.70 [+1.32, +8.72] | 59.77 | 54.85 | +4.92 [+1.32, +9.12] | 0 | 0 |
| Diagnosis | Frozen train | Sens. | 386 | 386 | +2.97 [-0.99, +7.92] | 56.57 | 53.54 | +3.03 [-1.01, +8.08] | 0 | 0 |
| Diagnosis | Conservative | BAcc | 342 | 342 | +4.70 [+1.32, +8.72] | 59.96 | 54.58 | +5.38 [+1.45, +10.03] | 0 | 0 |
| Diagnosis | Conservative | Sens. | 342 | 342 | +2.97 [-0.99, +7.92] | 56.67 | 54.44 | +2.22 [-2.22, +6.67] | 0 | 0 |
| Diagnosis | Single-view exclusion | BAcc | 393 | 393 | +4.70 [+1.32, +8.72] | 59.73 | 55.49 | +4.24 [+0.92, +8.21] | 0 | 0 |
| Diagnosis | Single-view exclusion | Sens. | 393 | 393 | +2.97 [-0.99, +7.92] | 58.00 | 55.00 | +3.00 [-1.00, +8.00] | 0 | 0 |
| Checklist | Frozen train | Pos F1 | 2702 | 386 | -1.57 [-3.15, -0.09] | 51.90 | 53.57 | -1.66 [-3.30, -0.13] | 0 | 0 |
| Checklist | Frozen train | Spec. | 2702 | 386 | +0.34 [-0.25, +0.96] | 92.56 | 92.26 | +0.30 [-0.30, +0.91] | 0 | 0 |
| Checklist | Conservative | Pos F1 | 2394 | 342 | -1.57 [-3.15, -0.09] | 51.54 | 53.41 | -1.88 [-3.59, -0.25] | 0 | 0 |
| Checklist | Conservative | Spec. | 2394 | 342 | +0.34 [-0.25, +0.96] | 92.42 | 92.25 | +0.17 [-0.49, +0.79] | 0 | 0 |
| Checklist | Single-view exclusion | Pos F1 | 2751 | 393 | -1.57 [-3.15, -0.09] | 52.44 | 54.02 | -1.58 [-3.21, -0.10] | 0 | 0 |
| Checklist | Single-view exclusion | Spec. | 2751 | 393 | +0.34 [-0.25, +0.96] | 92.65 | 92.31 | +0.34 [-0.29, +0.95] | 0 | 0 |
| SkinCon | Reviewed | Pos F1 | 28896 | 600 | -3.16 [-3.62, -2.70] | 49.59 | 52.75 | -3.16 [-3.63, -2.69] | 0 | 0 |
| SkinCon | Reviewed | Spec. | 28896 | 600 | -1.77 [-1.93, -1.61] | 89.24 | 91.00 | -1.76 [-1.93, -1.60] | 0 | 0 |
| SkinCon unseen | Reviewed | Pos F1 | 6020 | 600 | -0.94 [-1.70, -0.13] | 10.47 | 11.29 | -0.82 [-1.61, +0.06] | 0 | 0 |
| SkinCon seen | Reviewed | Pos F1 | 22876 | 600 | -2.66 [-3.18, -2.15] | 59.89 | 62.61 | -2.72 [-3.25, -2.19] | 0 | 0 |
| DDI | Reviewed | BAcc | 654 | 654 | +1.51 [-1.15, +4.14] | 64.23 | 62.82 | +1.42 [-1.23, +4.08] | 0 | 0 |
| DDI V–VI | Reviewed | Sens. | 207 | 207 | -2.08 [-11.36, +7.14] | 33.33 | 35.42 | -2.08 [-11.36, +7.14] | 0 | 0 |
| Fitzpatrick17k | Reviewed | BAcc | 2753 | 2753 | +0.10 [-0.73, +0.95] | 76.47 | 76.36 | +0.11 [-0.77, +1.01] | 0 | 0 |

### mg4_cvc_noflip_acl_v4 minus mg4_cvc_nogate_acl_v4

| Panel | Exclusion | Metric | N | Clusters | Full difference [95% CI] | Left | Right | Restricted difference [95% CI] | Invalid left | Invalid right |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Diagnosis | Frozen train | BAcc | 386 | 386 | +7.66 [+2.99, +12.61] | 62.90 | 54.85 | +8.05 [+3.13, +13.18] | 0 | 0 |
| Diagnosis | Frozen train | Sens. | 386 | 386 | -3.96 [-9.90, +1.98] | 49.49 | 53.54 | -4.04 [-10.10, +2.02] | 0 | 0 |
| Diagnosis | Conservative | BAcc | 342 | 342 | +7.66 [+2.99, +12.61] | 63.45 | 54.58 | +8.87 [+3.54, +14.38] | 0 | 0 |
| Diagnosis | Conservative | Sens. | 342 | 342 | -3.96 [-9.90, +1.98] | 48.89 | 54.44 | -5.56 [-12.22, +1.11] | 0 | 0 |
| Diagnosis | Single-view exclusion | BAcc | 393 | 393 | +7.66 [+2.99, +12.61] | 62.70 | 55.49 | +7.20 [+2.54, +11.97] | 0 | 0 |
| Diagnosis | Single-view exclusion | Sens. | 393 | 393 | -3.96 [-9.90, +1.98] | 51.00 | 55.00 | -4.00 [-10.00, +2.00] | 0 | 0 |
| Checklist | Frozen train | Pos F1 | 2702 | 386 | -6.95 [-9.70, -4.46] | 46.60 | 53.57 | -6.96 [-9.71, -4.42] | 0 | 0 |
| Checklist | Frozen train | Spec. | 2702 | 386 | +2.61 [+1.84, +3.43] | 94.84 | 92.26 | +2.58 [+1.79, +3.41] | 0 | 0 |
| Checklist | Conservative | Pos F1 | 2394 | 342 | -6.95 [-9.70, -4.46] | 46.47 | 53.41 | -6.94 [-9.97, -4.18] | 0 | 0 |
| Checklist | Conservative | Spec. | 2394 | 342 | +2.61 [+1.84, +3.43] | 94.78 | 92.25 | +2.53 [+1.68, +3.41] | 0 | 0 |
| Checklist | Single-view exclusion | Pos F1 | 2751 | 393 | -6.95 [-9.70, -4.46] | 47.04 | 54.02 | -6.98 [-9.74, -4.43] | 0 | 0 |
| Checklist | Single-view exclusion | Spec. | 2751 | 393 | +2.61 [+1.84, +3.43] | 94.94 | 92.31 | +2.63 [+1.85, +3.44] | 0 | 0 |
| SkinCon | Reviewed | Pos F1 | 28896 | 600 | +0.47 [-0.10, +1.06] | 53.24 | 52.75 | +0.49 [-0.12, +1.10] | 0 | 0 |
| SkinCon | Reviewed | Spec. | 28896 | 600 | -0.27 [-0.48, -0.07] | 90.75 | 91.00 | -0.25 [-0.47, -0.04] | 0 | 0 |
| SkinCon unseen | Reviewed | Pos F1 | 6020 | 600 | +3.62 [+2.38, +4.91] | 15.03 | 11.29 | +3.74 [+2.38, +5.09] | 0 | 0 |
| SkinCon seen | Reviewed | Pos F1 | 22876 | 600 | -2.78 [-3.35, -2.21] | 59.77 | 62.61 | -2.83 [-3.41, -2.26] | 0 | 0 |
| DDI | Reviewed | BAcc | 654 | 654 | +1.17 [-1.56, +3.99] | 63.99 | 62.82 | +1.17 [-1.61, +3.96] | 0 | 0 |
| DDI V–VI | Reviewed | Sens. | 207 | 207 | +0.00 [-11.76, +12.07] | 35.42 | 35.42 | +0.00 [-11.76, +12.07] | 0 | 0 |
| Fitzpatrick17k | Reviewed | BAcc | 2753 | 2753 | +0.53 [-0.33, +1.36] | 76.98 | 76.36 | +0.62 [-0.29, +1.48] | 0 | 0 |

### mg4_cvc_acl_v4 minus mg4_cvc_norisk_acl_v4

| Panel | Exclusion | Metric | N | Clusters | Full difference [95% CI] | Left | Right | Restricted difference [95% CI] | Invalid left | Invalid right |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Diagnosis | Frozen train | BAcc | 386 | 386 | +4.90 [-1.37, +11.65] | 59.77 | 54.82 | +4.95 [-1.71, +11.90] | 0 | 0 |
| Diagnosis | Frozen train | Sens. | 386 | 386 | +11.88 [+5.94, +18.81] | 56.57 | 44.44 | +12.12 [+6.06, +19.19] | 0 | 0 |
| Diagnosis | Conservative | BAcc | 342 | 342 | +4.90 [-1.37, +11.65] | 59.96 | 56.05 | +3.91 [-2.98, +10.89] | 0 | 0 |
| Diagnosis | Conservative | Sens. | 342 | 342 | +11.88 [+5.94, +18.81] | 56.67 | 44.44 | +12.22 [+5.56, +18.89] | 0 | 0 |
| Diagnosis | Single-view exclusion | BAcc | 393 | 393 | +4.90 [-1.37, +11.65] | 59.73 | 54.83 | +4.90 [-1.54, +11.71] | 0 | 0 |
| Diagnosis | Single-view exclusion | Sens. | 393 | 393 | +11.88 [+5.94, +18.81] | 58.00 | 46.00 | +12.00 [+6.00, +19.00] | 0 | 0 |
| Checklist | Frozen train | Pos F1 | 2702 | 386 | +4.00 [+1.83, +6.33] | 51.90 | 48.21 | +3.69 [+1.52, +6.02] | 0 | 0 |
| Checklist | Frozen train | Spec. | 2702 | 386 | -1.45 [-2.12, -0.83] | 92.56 | 94.05 | -1.49 [-2.18, -0.84] | 0 | 0 |
| Checklist | Conservative | Pos F1 | 2394 | 342 | +4.00 [+1.83, +6.33] | 51.54 | 48.59 | +2.95 [+0.73, +5.36] | 0 | 0 |
| Checklist | Conservative | Spec. | 2394 | 342 | -1.45 [-2.12, -0.83] | 92.42 | 93.88 | -1.46 [-2.19, -0.77] | 0 | 0 |
| Checklist | Single-view exclusion | Pos F1 | 2751 | 393 | +4.00 [+1.83, +6.33] | 52.44 | 48.47 | +3.97 [+1.77, +6.34] | 0 | 0 |
| Checklist | Single-view exclusion | Spec. | 2751 | 393 | -1.45 [-2.12, -0.83] | 92.65 | 94.16 | -1.51 [-2.16, -0.88] | 0 | 0 |
| SkinCon | Reviewed | Pos F1 | 28896 | 600 | -3.25 [-3.70, -2.77] | 49.59 | 52.91 | -3.32 [-3.80, -2.83] | 0 | 0 |
| SkinCon | Reviewed | Spec. | 28896 | 600 | -1.47 [-1.65, -1.29] | 89.24 | 90.72 | -1.48 [-1.66, -1.30] | 0 | 0 |
| SkinCon unseen | Reviewed | Pos F1 | 6020 | 600 | -3.26 [-4.58, -1.90] | 10.47 | 13.76 | -3.29 [-4.67, -1.86] | 0 | 0 |
| SkinCon seen | Reviewed | Pos F1 | 22876 | 600 | -0.05 [-0.43, +0.35] | 59.89 | 60.08 | -0.19 [-0.60, +0.22] | 0 | 0 |
| DDI | Reviewed | BAcc | 654 | 654 | -1.74 [-4.07, +0.55] | 64.23 | 65.97 | -1.74 [-4.08, +0.52] | 0 | 0 |
| DDI V–VI | Reviewed | Sens. | 207 | 207 | -4.17 [-12.77, +3.92] | 33.33 | 37.50 | -4.17 [-12.77, +3.92] | 0 | 0 |
| Fitzpatrick17k | Reviewed | BAcc | 2753 | 2753 | +0.80 [+0.11, +1.48] | 76.47 | 75.64 | +0.84 [+0.15, +1.54] | 0 | 0 |

The DDI V–VI subgroup is unchanged by this review. Sensitivity refers to melanoma on Derm7pt and malignant lesions on DDI. Analysis SHA-256 474481589e67211092198c932825ab04b4a42eaff716ea69862c6992c86e347a. Guard 57e0e6267c249b7cfece61784b39b80c88e8787ecf212d983791619360001937.

## Check image exclusions for both fixed Qwen weight variations · 2026-12-19T22:12:18Z

We checked 4 comparisons and 76 paired differences on the registered subsets. The original and screened estimates use fixed structured first answers. No model, threshold or test cohort has changed.

The full and restricted differences are in percentage points. The two policy columns give restricted levels in percent. The final two columns count restricted invalid decisions. N counts questions and clusters count bootstrap units. All differences use left minus right with 10,000 paired draws.

### q9_cvc_beta050_acl_v4 minus q9_cvc_acl_v4

| Panel | Exclusion | Metric | N | Clusters | Full difference [95% CI] | Left | Right | Restricted difference [95% CI] | Invalid left | Invalid right |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Diagnosis | Frozen train | BAcc | 386 | 386 | -1.59 [-5.18, +2.39] | 59.45 | 60.50 | -1.06 [-4.71, +2.99] | 0 | 0 |
| Diagnosis | Frozen train | Sens. | 386 | 386 | -0.99 [-4.98, +2.97] | 60.61 | 61.62 | -1.01 [-5.05, +3.03] | 0 | 0 |
| Diagnosis | Conservative | BAcc | 342 | 342 | -1.59 [-5.18, +2.39] | 61.12 | 61.44 | -0.32 [-4.12, +3.92] | 0 | 0 |
| Diagnosis | Conservative | Sens. | 342 | 342 | -0.99 [-4.98, +2.97] | 62.22 | 64.44 | -2.22 [-6.67, +2.22] | 0 | 0 |
| Diagnosis | Single-view exclusion | BAcc | 393 | 393 | -1.59 [-5.18, +2.39] | 59.03 | 60.71 | -1.68 [-5.31, +2.27] | 0 | 0 |
| Diagnosis | Single-view exclusion | Sens. | 393 | 393 | -0.99 [-4.98, +2.97] | 62.00 | 63.00 | -1.00 [-5.00, +3.00] | 0 | 0 |
| Checklist | Frozen train | Pos F1 | 2702 | 386 | -2.64 [-4.52, -0.83] | 54.97 | 57.74 | -2.77 [-4.61, -0.97] | 0 | 0 |
| Checklist | Frozen train | Spec. | 2702 | 386 | +1.98 [+1.38, +2.65] | 95.29 | 93.45 | +1.84 [+1.25, +2.46] | 0 | 0 |
| Checklist | Conservative | Pos F1 | 2394 | 342 | -2.64 [-4.52, -0.83] | 55.79 | 58.61 | -2.82 [-4.81, -0.86] | 0 | 0 |
| Checklist | Conservative | Spec. | 2394 | 342 | +1.98 [+1.38, +2.65] | 95.28 | 93.43 | +1.85 [+1.24, +2.51] | 0 | 0 |
| Checklist | Single-view exclusion | Pos F1 | 2751 | 393 | -2.64 [-4.52, -0.83] | 55.13 | 57.78 | -2.65 [-4.50, -0.85] | 0 | 0 |
| Checklist | Single-view exclusion | Spec. | 2751 | 393 | +1.98 [+1.38, +2.65] | 95.38 | 93.38 | +2.00 [+1.39, +2.66] | 0 | 0 |
| SkinCon | Reviewed | Pos F1 | 28896 | 600 | -0.20 [-0.59, +0.18] | 62.47 | 62.57 | -0.10 [-0.50, +0.30] | 0 | 0 |
| SkinCon | Reviewed | Spec. | 28896 | 600 | -0.09 [-0.17, -0.01] | 94.30 | 94.37 | -0.07 [-0.15, +0.02] | 0 | 0 |
| SkinCon unseen | Reviewed | Pos F1 | 6020 | 600 | +1.28 [-0.36, +3.00] | 30.29 | 28.41 | +1.87 [+0.53, +3.55] | 0 | 0 |
| SkinCon seen | Reviewed | Pos F1 | 22876 | 600 | -0.41 [-0.80, -0.01] | 64.93 | 65.27 | -0.34 [-0.73, +0.07] | 0 | 0 |
| DDI | Reviewed | BAcc | 654 | 654 | +1.05 [-0.92, +2.97] | 66.13 | 65.08 | +1.05 [-0.91, +2.98] | 0 | 0 |
| DDI V–VI | Reviewed | Sens. | 207 | 207 | +0.00 [-6.12, +6.12] | 50.00 | 50.00 | +0.00 [-6.12, +6.12] | 0 | 0 |
| Fitzpatrick17k | Reviewed | BAcc | 2753 | 2753 | -0.20 [-0.91, +0.54] | 78.29 | 78.47 | -0.18 [-0.91, +0.54] | 0 | 0 |

### q9_outcome_acl_v2 minus q9_cvc_acl_v4

| Panel | Exclusion | Metric | N | Clusters | Full difference [95% CI] | Left | Right | Restricted difference [95% CI] | Invalid left | Invalid right |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Diagnosis | Frozen train | BAcc | 386 | 386 | -3.53 [-6.50, -0.73] | 57.40 | 60.50 | -3.11 [-6.05, -0.34] | 1 | 0 |
| Diagnosis | Frozen train | Sens. | 386 | 386 | -1.98 [-5.94, +1.98] | 59.60 | 61.62 | -2.02 [-6.06, +2.02] | 1 | 0 |
| Diagnosis | Conservative | BAcc | 342 | 342 | -3.53 [-6.50, -0.73] | 58.62 | 61.44 | -2.82 [-5.74, -0.01] | 1 | 0 |
| Diagnosis | Conservative | Sens. | 342 | 342 | -1.98 [-5.94, +1.98] | 62.22 | 64.44 | -2.22 [-6.67, +2.22] | 1 | 0 |
| Diagnosis | Single-view exclusion | BAcc | 393 | 393 | -3.53 [-6.50, -0.73] | 57.09 | 60.71 | -3.62 [-6.68, -0.82] | 1 | 0 |
| Diagnosis | Single-view exclusion | Sens. | 393 | 393 | -1.98 [-5.94, +1.98] | 61.00 | 63.00 | -2.00 [-6.00, +2.00] | 1 | 0 |
| Checklist | Frozen train | Pos F1 | 2702 | 386 | +4.22 [+1.97, +6.70] | 62.02 | 57.74 | +4.28 [+2.02, +6.69] | 0 | 0 |
| Checklist | Frozen train | Spec. | 2702 | 386 | -4.21 [-5.24, -3.21] | 89.34 | 93.45 | -4.12 [-5.13, -3.16] | 0 | 0 |
| Checklist | Conservative | Pos F1 | 2394 | 342 | +4.22 [+1.97, +6.70] | 62.20 | 58.61 | +3.59 [+1.27, +6.14] | 0 | 0 |
| Checklist | Conservative | Spec. | 2394 | 342 | -4.21 [-5.24, -3.21] | 89.44 | 93.43 | -3.99 [-5.07, -2.95] | 0 | 0 |
| Checklist | Single-view exclusion | Pos F1 | 2751 | 393 | +4.22 [+1.97, +6.70] | 61.91 | 57.78 | +4.13 [+1.86, +6.56] | 0 | 0 |
| Checklist | Single-view exclusion | Spec. | 2751 | 393 | -4.21 [-5.24, -3.21] | 89.15 | 93.38 | -4.23 [-5.26, -3.23] | 0 | 0 |
| SkinCon | Reviewed | Pos F1 | 28896 | 600 | -0.01 [-0.44, +0.44] | 62.78 | 62.57 | +0.21 [-0.25, +0.66] | 0 | 0 |
| SkinCon | Reviewed | Spec. | 28896 | 600 | +0.06 [-0.03, +0.15] | 94.46 | 94.37 | +0.09 [+0.00, +0.19] | 0 | 0 |
| SkinCon unseen | Reviewed | Pos F1 | 6020 | 600 | -0.73 [-3.11, +1.57] | 28.17 | 28.41 | -0.24 [-2.59, +2.15] | 0 | 0 |
| SkinCon seen | Reviewed | Pos F1 | 22876 | 600 | +0.04 [-0.41, +0.47] | 65.50 | 65.27 | +0.23 [-0.23, +0.69] | 0 | 0 |
| DDI | Reviewed | BAcc | 654 | 654 | -0.10 [-3.01, +2.77] | 64.97 | 65.08 | -0.11 [-3.03, +2.76] | 0 | 0 |
| DDI V–VI | Reviewed | Sens. | 207 | 207 | +8.33 [-2.50, +20.00] | 58.33 | 50.00 | +8.33 [-2.50, +20.00] | 0 | 0 |
| Fitzpatrick17k | Reviewed | BAcc | 2753 | 2753 | -0.60 [-1.60, +0.40] | 77.96 | 78.47 | -0.51 [-1.56, +0.51] | 0 | 0 |

### q9_cvc_flip050_acl_v4 minus q9_cvc_acl_v4

| Panel | Exclusion | Metric | N | Clusters | Full difference [95% CI] | Left | Right | Restricted difference [95% CI] | Invalid left | Invalid right |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Diagnosis | Frozen train | BAcc | 386 | 386 | +1.70 [-2.88, +6.64] | 62.21 | 60.50 | +1.71 [-2.79, +6.70] | 0 | 0 |
| Diagnosis | Frozen train | Sens. | 386 | 386 | -1.98 [-4.95, +0.00] | 59.60 | 61.62 | -2.02 [-5.05, +0.00] | 0 | 0 |
| Diagnosis | Conservative | BAcc | 342 | 342 | +1.70 [-2.88, +6.64] | 63.62 | 61.44 | +2.18 [-2.33, +7.23] | 0 | 0 |
| Diagnosis | Conservative | Sens. | 342 | 342 | -1.98 [-4.95, +0.00] | 62.22 | 64.44 | -2.22 [-5.56, +0.00] | 0 | 0 |
| Diagnosis | Single-view exclusion | BAcc | 393 | 393 | +1.70 [-2.88, +6.64] | 62.33 | 60.71 | +1.61 [-2.95, +6.69] | 0 | 0 |
| Diagnosis | Single-view exclusion | Sens. | 393 | 393 | -1.98 [-4.95, +0.00] | 61.00 | 63.00 | -2.00 [-5.00, +0.00] | 0 | 0 |
| Checklist | Frozen train | Pos F1 | 2702 | 386 | -3.51 [-5.11, -1.93] | 54.13 | 57.74 | -3.61 [-5.26, -2.01] | 0 | 0 |
| Checklist | Frozen train | Spec. | 2702 | 386 | +0.87 [+0.30, +1.47] | 94.20 | 93.45 | +0.74 [+0.15, +1.32] | 0 | 0 |
| Checklist | Conservative | Pos F1 | 2394 | 342 | -3.51 [-5.11, -1.93] | 55.06 | 58.61 | -3.55 [-5.22, -1.87] | 0 | 0 |
| Checklist | Conservative | Spec. | 2394 | 342 | +0.87 [+0.30, +1.47] | 94.27 | 93.43 | +0.84 [+0.22, +1.49] | 0 | 0 |
| Checklist | Single-view exclusion | Pos F1 | 2751 | 393 | -3.51 [-5.11, -1.93] | 54.25 | 57.78 | -3.53 [-5.12, -1.98] | 0 | 0 |
| Checklist | Single-view exclusion | Spec. | 2751 | 393 | +0.87 [+0.30, +1.47] | 94.26 | 93.38 | +0.88 [+0.29, +1.49] | 0 | 0 |
| SkinCon | Reviewed | Pos F1 | 28896 | 600 | +0.18 [-0.16, +0.50] | 62.83 | 62.57 | +0.26 [-0.10, +0.62] | 0 | 0 |
| SkinCon | Reviewed | Spec. | 28896 | 600 | +0.10 [+0.02, +0.17] | 94.47 | 94.37 | +0.11 [+0.03, +0.19] | 0 | 0 |
| SkinCon unseen | Reviewed | Pos F1 | 6020 | 600 | +1.80 [+0.65, +3.28] | 30.37 | 28.41 | +1.96 [+0.68, +3.64] | 0 | 0 |
| SkinCon seen | Reviewed | Pos F1 | 22876 | 600 | -0.01 [-0.36, +0.33] | 65.34 | 65.27 | +0.07 [-0.30, +0.42] | 0 | 0 |
| DDI | Reviewed | BAcc | 654 | 654 | -1.65 [-4.04, +0.86] | 63.42 | 65.08 | -1.66 [-4.07, +0.86] | 0 | 0 |
| DDI V–VI | Reviewed | Sens. | 207 | 207 | +8.33 [+0.00, +18.52] | 58.33 | 50.00 | +8.33 [+0.00, +18.52] | 0 | 0 |
| Fitzpatrick17k | Reviewed | BAcc | 2753 | 2753 | -0.10 [-0.84, +0.63] | 78.50 | 78.47 | +0.03 [-0.69, +0.76] | 0 | 0 |

### q9_cvc_noflip_acl_v4 minus q9_cvc_acl_v4

| Panel | Exclusion | Metric | N | Clusters | Full difference [95% CI] | Left | Right | Restricted difference [95% CI] | Invalid left | Invalid right |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Diagnosis | Frozen train | BAcc | 386 | 386 | -2.41 [-5.00, +0.00] | 58.03 | 60.50 | -2.47 [-5.13, +0.00] | 0 | 0 |
| Diagnosis | Frozen train | Sens. | 386 | 386 | +0.00 [+0.00, +0.00] | 61.62 | 61.62 | +0.00 [+0.00, +0.00] | 0 | 0 |
| Diagnosis | Conservative | BAcc | 342 | 342 | -2.41 [-5.00, +0.00] | 59.49 | 61.44 | -1.94 [-4.65, +0.54] | 0 | 0 |
| Diagnosis | Conservative | Sens. | 342 | 342 | +0.00 [+0.00, +0.00] | 64.44 | 64.44 | +0.00 [+0.00, +0.00] | 0 | 0 |
| Diagnosis | Single-view exclusion | BAcc | 393 | 393 | -2.41 [-5.00, +0.00] | 58.24 | 60.71 | -2.47 [-5.13, +0.00] | 0 | 0 |
| Diagnosis | Single-view exclusion | Sens. | 393 | 393 | +0.00 [+0.00, +0.00] | 63.00 | 63.00 | +0.00 [+0.00, +0.00] | 0 | 0 |
| Checklist | Frozen train | Pos F1 | 2702 | 386 | -0.88 [-2.09, +0.34] | 56.85 | 57.74 | -0.89 [-2.12, +0.36] | 0 | 0 |
| Checklist | Frozen train | Spec. | 2702 | 386 | -0.39 [-0.84, +0.05] | 93.06 | 93.45 | -0.40 [-0.83, +0.05] | 0 | 0 |
| Checklist | Conservative | Pos F1 | 2394 | 342 | -0.88 [-2.09, +0.34] | 57.58 | 58.61 | -1.02 [-2.33, +0.30] | 0 | 0 |
| Checklist | Conservative | Spec. | 2394 | 342 | -0.39 [-0.84, +0.05] | 93.09 | 93.43 | -0.34 [-0.80, +0.11] | 0 | 0 |
| Checklist | Single-view exclusion | Pos F1 | 2751 | 393 | -0.88 [-2.09, +0.34] | 56.90 | 57.78 | -0.88 [-2.11, +0.36] | 0 | 0 |
| Checklist | Single-view exclusion | Spec. | 2751 | 393 | -0.39 [-0.84, +0.05] | 92.99 | 93.38 | -0.39 [-0.85, +0.05] | 0 | 0 |
| SkinCon | Reviewed | Pos F1 | 28896 | 600 | -0.63 [-1.02, -0.24] | 62.17 | 62.57 | -0.41 [-0.79, -0.02] | 0 | 0 |
| SkinCon | Reviewed | Spec. | 28896 | 600 | -0.24 [-0.33, -0.15] | 94.17 | 94.37 | -0.19 [-0.28, -0.11] | 0 | 0 |
| SkinCon unseen | Reviewed | Pos F1 | 6020 | 600 | +0.82 [-0.77, +2.74] | 29.57 | 28.41 | +1.16 [-0.58, +3.26] | 0 | 0 |
| SkinCon seen | Reviewed | Pos F1 | 22876 | 600 | -0.67 [-1.08, -0.28] | 64.81 | 65.27 | -0.46 [-0.85, -0.08] | 0 | 0 |
| DDI | Reviewed | BAcc | 654 | 654 | +0.14 [-1.53, +1.90] | 65.21 | 65.08 | +0.13 [-1.53, +1.89] | 0 | 0 |
| DDI V–VI | Reviewed | Sens. | 207 | 207 | +4.17 [+0.00, +10.64] | 54.17 | 50.00 | +4.17 [+0.00, +10.64] | 0 | 0 |
| Fitzpatrick17k | Reviewed | BAcc | 2753 | 2753 | -0.13 [-0.84, +0.59] | 78.32 | 78.47 | -0.15 [-0.86, +0.58] | 0 | 0 |

The DDI V–VI subgroup is unchanged by this review. Sensitivity refers to melanoma on Derm7pt and malignant lesions on DDI. Analysis SHA-256 c7e9b00e49408726aa8beab5cc86ec2a4b68ec3b67bad18cd5166608db2195bb. Guard 909124ed6891964696f991ecec86d593c98534bb3e28a7ba01e6dd867871fbe5.
