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
