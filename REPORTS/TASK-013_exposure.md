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
