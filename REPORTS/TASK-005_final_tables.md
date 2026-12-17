# TASK-005 · Three paired Qwen runs increase specificity by 3.81 pp and reduce positive F1 by 4.03 pp

## Three paired Qwen runs increase specificity by 3.81 pp and reduce positive F1 by 4.03 pp · 2026-12-17T20:21:10Z

Across three matched Qwen comparisons, v4 improved checklist specificity by 3.81 percentage points and MedThinkVQA accuracy by 1.62 points. Positive checklist F1 fell by 4.03 points. The Derm7pt balanced accuracy gain on seed 2027 reversed in 2028 and 2029. Mean DDI V–VI malignant recall fell by 9.72 points. These results support a narrower claim about negative findings and expose a cost to positive detection.

### Matched primary comparison

| Endpoint | Outcome % | CVC v4 % | Change in pp | 95% interval in pp |
| --- | ---: | ---: | ---: | ---: |
| Derm7pt balanced accuracy | 58.14 ± 0.82 | 57.23 ± 3.07 | -0.91 ± 3.87 | [-5.91, +3.64] |
| Derm7pt melanoma recall | 63.04 ± 2.49 | 62.38 ± 0.99 | -0.66 ± 3.02 | [-4.95, +3.30] |
| Checklist specificity | 89.67 ± 0.41 | 93.48 ± 0.49 | +3.81 ± 0.58 | [+2.80, +4.85] |
| Checklist positive F1 | 61.52 ± 0.68 | 57.49 ± 0.25 | -4.03 ± 0.69 | [-6.32, -1.92] |
| Joint diagnosis and evidence | 39.92 ± 0.96 | 54.09 ± 1.02 | +14.18 ± 0.25 | [+9.37, +18.82] |
| Positive coverage in traces | 30.00 ± 1.61 | 10.25 ± 0.30 | -19.74 ± 1.88 | [-22.87, -16.64] |
| SkinCon positive F1 | 62.69 ± 0.48 | 62.63 ± 0.20 | -0.07 ± 0.42 | [-0.60, +0.43] |
| Unseen positive F1 | 29.09 ± 0.92 | 29.59 ± 0.65 | +0.50 ± 0.28 | [-1.25, +2.32] |
| DDI balanced accuracy | 64.17 ± 0.64 | 64.16 ± 0.85 | -0.01 ± 0.27 | [-2.43, +2.42] |
| DDI V–VI malignant recall | 59.03 ± 3.18 | 49.31 ± 1.20 | -9.72 ± 4.34 | [-20.74, +0.76] |
| Fitzpatrick17k balanced accuracy | 78.14 ± 0.59 | 78.17 ± 0.46 | +0.02 ± 1.00 | [-1.27, +1.24] |
| MedThinkVQA accuracy | 43.56 ± 0.79 | 45.19 ± 0.21 | +1.62 ± 0.99 | [+0.05, +3.38] |
| IU-Xray positive F1 | 87.23 ± 1.20 | 86.82 ± 1.39 | -0.40 ± 1.83 | [-3.22, +1.72] |

The means and sample standard deviations use the same three 600-update training streams per method. The change uses paired differences before rounding. Intervals resample shared cases or groups and matched training seeds in 10,000 draws. These comparisons are exploratory with only three seeds and no adjustment for multiple testing. The [three-seed analysis](TASK-005_three_seeds.md) includes all 27 endpoints, per-seed values, case-only intervals and label switches. All six arms shared the locked SFT initialization and prompt order. The original 2027 Outcome arm was reused unchanged.

- **Evidence quality.** Joint requires a correct diagnosis and at least three distinct supported criteria without a contradicted, malformed or unrecognized claim. Its 14.18-point gain comprises an 18.48-point increase in absence-only successes and a 4.30-point decrease in successes with positive support. This pattern recurred in all three streams. The positive coverage denominator is 699 findings in 395 cases.
- **Subgroup.** The 48 malignant V–VI cases yielded 28, 30 and 27 correct Outcome predictions versus 24, 23 and 24 for v4. Seven cases became new misses in at least two streams. The interval for the mean change includes zero. The 48 cases are shared across seeds. [Feedback 007](../FEEDBACK/007_single_seed_focus_and_v5_domain_fallback.md) defers qualitative analysis until after the single-seed fallback experiment.
- **Transfer.** On the 2027 MedGemma comparison, repeated diagnostic responses fell from 395 under v3 to one under v4. Joint rose from zero to 102, below Outcome's 144. The positive-supported subset reached 57 versus 27 for Outcome. Derm7pt balanced accuracy was 59.88% versus 55.62%. SkinCon F1 fell to 49.82% from 59.97%, with unseen F1 at 10.61% versus 25.85%. See [primary evaluation](TASK-005_clinical.md), [paired comparisons](TASK-005_matched.md) and [evidence counts](TASK-005_joint.md).

### Locked credit and component tests

Both families passed the [training-only v3 calibration](TASK-005_v4_calibration.md). All identifiable repeats in v4 CVC training received −0.5. At step 600 the Qwen gap between mean rewards for truthful polarities was below 0.012 on every seed. However, 27.98%, 28.29% and 28.39% of contradicted positive claims received positive rewards, exceeding the original 25% calibration criterion. See [training diagnostics](TASK-005_on_policy.md) and [domain drift](TASK-005_drift.md).

The [domain feasibility gate](TASK-006_v5_calibration.md) failed on the stipulated grid before training. Under the false-claim constraints, the best minimum truthful positive mean was 0.13421 for Qwen IU-Xray and 0.12490 for MedGemma Derm7pt. Both were below the required 0.20. TASK-006 stopped before v5 training and kept the prespecified thresholds. TASK-007 separately authorizes a training-only global fallback for domains with no feasible pair. [Feedback 006](../FEEDBACK/006_confirm_v4_lock_3seed_and_ablations.md) confirmed v4 and authorized the two matched removals.

| Qwen 2027 | Full % | No gate or flip % | Change in pp | No risk % | Change in pp |
| --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt balanced accuracy | 60.73 | 56.76 | -3.97 | 61.77 | +1.04 |
| Derm7pt melanoma recall | 62.38 | 58.42 | -3.96 | 60.40 | -1.98 |
| Checklist specificity | 93.42 | 93.22 | -0.19 | 94.63 | +1.21 |
| Checklist positive F1 | 57.75 | 56.21 | -1.54 | 56.51 | -1.24 |
| Joint diagnosis and evidence | 55.19 | 52.91 | -2.28 | 53.42 | -1.77 |
| Positive coverage in traces | 10.01 | 10.01 | +0.00 | 9.30 | -0.72 |
| SkinCon positive F1 | 62.85 | 63.79 | +0.94 | 62.24 | -0.61 |
| Unseen positive F1 | 29.01 | 28.49 | -0.51 | 30.62 | +1.61 |
| DDI balanced accuracy | 64.95 | 64.16 | -0.79 | 63.25 | -1.70 |
| DDI V–VI malignant recall | 50.00 | 54.17 | +4.17 | 52.08 | +2.08 |
| Fitzpatrick17k balanced accuracy | 78.27 | 78.13 | -0.13 | 78.70 | +0.43 |
| MedThinkVQA accuracy | 45.14 | 44.17 | -0.97 | 45.00 | -0.14 |
| IU-Xray positive F1 | 86.02 | 86.02 | +0.00 | 86.02 | +0.00 |

Each change subtracts the full method. The first removal switches off both gating and flip reward, so it cannot isolate their individual contributions. No risk disables the malignant-to-benign penalty. The [two ablation audits](TASK-005_ablations.md) include the full set, paired intervals and train-time flag checks.

### CVC-TTS at 16 draws

| Family | Dataset | Outcome Maj % | CVC Maj % | Weighted % | vs CVC Maj in pp | Gains | Losses | Family cost ratio |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen | Derm7pt | 74.68 | 75.44 | 75.19 | -0.25 | 2 | 3 | 3.048× |
| Qwen | MedThinkVQA | 43.47 | 44.86 | 44.86 | +0.00 | 6 | 6 | 3.048× |
| MedGemma | Derm7pt | 69.62 | 69.62 | 69.87 | +0.25 | 1 | 0 | 3.035× |
| MedGemma | MedThinkVQA | 44.31 | 44.58 | 44.72 | +0.14 | 3 | 2 | 3.035× |

The weighted vote exceeded Outcome majority numerically in all four panels. Against the same-policy majority it changed net correct answers by at most one per panel while requiring approximately triple the test GPU time. Each family-level cost ratio uses both test sets together and repeats on the two rows for that family. Runtimes for shorter prefixes were not measured separately. The [development fit](TASK-005_tts_dev.md) used 697 questions. The [scaling curves](TASK-005_tts.md) and [vote audit](TASK-005_vote_shifts.md) use the same candidates for CVC majority and weighted voting across five nested budgets. No weight was selected on test answers.

### Final checks

The [leaderboard](../METRICS/leaderboard.csv) contains 818 rows. We added 240 v4 rows and verified both the 578-row original prefix and the later 668-row snapshot byte for byte. The six CVC variants and two additional Outcome runs produced 1,228,800 training responses. The CVC receipt checks covered 921,600 responses and 561 repeat penalties. We replayed 480 generation shards, 626,416 clinical responses across two styles, 3,160 diagnostic traces and 35,680 nested draws. The eight new runs had 0 invalid structured first answers out of 313,208. The archived Outcome comparator has one invalid Derm7pt answer, counted as an error.

A later [development image screen and sensitivity check](TASK-005_development_screen.md) excluded 124 of the 697 development cases for a retrospective replay. The supervised choices within the archived candidate sets, the CVC pilot and risk coefficient were unchanged. Qwen voting weights also stayed fixed. On MedGemma, the archived weight and the new tie winner scored identically on the 573 retained cases. The new 16-draw rule changed net correct answers by zero on Derm7pt and one on MedThinkVQA. All budgets are reported separately. TTS entries in this main table retain their original choices. Neither image screening nor the replay establishes patient independence.

The [compute accounting](TASK-005_resources.md) includes both nogate evaluation attempts through the last common sample before restart and from relaunch. It includes failed norisk guard time with no extra training units and excludes the unobserved gap. The measured total is 124.53 allocated GPU-hours. The [device log](TASK-005_gpu.md) covers 2026-12-17T04:12:52Z to 2026-12-17T20:19:42Z. Time-weighted per-device means were 77.28–81.42%. The lowest complete trailing hour was 59.84%. The longest continuous stretch with a trailing-hour average below 70% was 99.52 minutes on GPU 0. Individual readings stayed below 70% for at most 566.46 seconds. The stricter rolling-hour target was missed. The measurements include transitions, loading and pauses. No synthetic workloads were used. See [operational notes](TASK-005_environment.md) for corrections and recovery.

Code revision 97ebcf00052d77d6fd1ab1924a333bd055913c5e. All final adapters and trainer states remain local. The review PDF contains three tables and four charts. The archive also includes editable table sources, vector and raster figures, four numerical CSV files with 209 rows, and checksums. All 567 printed table values were checked in order with signs and standard deviation markers.

| Test cohort | Passed | Warnings |
| --- | ---: | ---: |
| original | 426 | 5 |
| train_filtered_v1 | 426 | 5 |
| derm7pt_v1 | 426 | 5 |
| derm7pt_acl_v1 | 426 | 5 |

| Local artifact | SHA-256 |
| --- | ---: |
| /225045038/CausalDDx/outputs/v4/CausalDDx-ACL-v4.pdf | b094849f1dec627b407c037ece0fc4e57a5f6b9016a6d585b21294bf2b5c8a9b |
| /225045038/CausalDDx/outputs/v4/CausalDDx-ACL-v4.zip | dc44a59e05549a5ee6b6091bcfa05eab4d2ccba5c10b224a5514201ac30a1f37 |
| /225045038/CausalDDx/outputs/v4/review/manifest.json | ef18a346e9823fb921fbb7220caf95e5ece2f722cd58c9479e44e5be86624fa4 |
| /225045038/CausalDDx/outputs/v4/ledger.json | eabb35cc8703b7e0c1f48852d2bbc6a30df5c5c69ef18042afd81089ad601fc8 |
| /225045038/CausalDDx/outputs/v4/resources.json | fdb1b8a66c82cda5ffca7848974d8b7891ec6c2e0c2da8b52fc37a27a97c8915 |
| /225045038/CausalDDx-Ops/METRICS/leaderboard.csv | b09dfa98b861bffeb80004b12a69642d29f2cc5739aeced0efff655f80e3ef7e |
