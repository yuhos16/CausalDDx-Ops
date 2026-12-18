# TASK-007 · Verify 50 new rows after Qwen missed the workload condition

## Verify 50 new rows after Qwen missed the workload condition · 2026-12-18T00:20:31Z

Qwen missed the registered workload condition (1/5 criteria). From v4 to v5, checklist positive F1 changed from 57.75% to 54.82% (-2.93 pp), true positives from 70 to 68 of 699 and joint diagnoses with positive support from 31 to 27 of 395. Derm7pt balanced accuracy was 56.14%. On DDI V–VI the model correctly identified 27 of 48 malignant lesions (56.25%). GPU launches stopped after both endpoints. Voting and component removals were conditional and were skipped. Awaiting the next controller audit.

MedGemma SkinCon positive F1 changed from 49.82% to 54.41% (+4.59 pp). For unseen concepts, positive F1 changed from 10.61% to 12.87% (+2.26 pp) and specificity from 81.17% to 87.48% (+6.31 pp). The full comparison includes possible trade-offs with diagnosis and malignant sensitivity.

### Paired changes from the pooled v4 policy

| Endpoint | Qwen v5 % | Change [95% interval] in pp | MedGemma v5 % | Change [95% interval] in pp |
| --- | ---: | ---: | ---: | ---: |
| Derm7pt BAcc | 56.14 | -4.59 [-7.98, -1.05] | 56.01 | -3.87 [-8.21, -0.16] |
| Melanoma recall | 56.44 | -5.94 [-10.89, -1.98] | 56.44 | -0.99 [-4.95, +1.98] |
| Checklist positive F1 | 54.82 | -2.93 [-4.67, -1.28] | 48.69 | -3.69 [-5.34, -2.02] |
| True positive evidence | 9.73 | -0.29 [-1.01, +0.42] | 16.02 | -5.44 [-7.44, -3.50] |
| Joint with positive support | 6.84 | -1.01 [-2.53, +0.51] | 9.62 | -4.81 [-7.59, -2.28] |
| SkinCon positive F1 | 63.40 | +0.55 [+0.08, +1.02] | 54.41 | +4.59 [+4.11, +5.07] |
| Unseen positive F1 | 29.89 | +0.88 [-0.73, +2.21] | 12.87 | +2.26 [+1.01, +3.48] |
| Unseen specificity | 97.77 | +0.37 [+0.22, +0.52] | 87.48 | +6.31 [+5.72, +6.93] |
| DDI BAcc | 65.33 | +0.38 [-1.85, +2.64] | 65.36 | +1.17 [-1.29, +3.71] |
| DDI V–VI malignant sensitivity | 56.25 | +6.25 [-2.22, +15.69] | 41.67 | +8.33 [+0.00, +18.75] |

The [matched analysis](TASK-007_matched.md) uses 10,000 paired case or group bootstrap draws for each comparison with Outcome, v3 and v4 on both models and VALOR on Qwen. The intervals describe sampling of cases at one training seed. They omit training variability and multiplicity adjustments. Shared evaluation panels have been inspected in previous studies. These findings are exploratory.

### Diagnostic evidence

| Backbone | Policy | Joint /395 | With positive /395 | Absence only /395 | True positive /699 |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | q9_outcome_acl_v2 | 162 | 56 | 106 | 222 |
| Qwen3.5-9B | q9_cvc_acl_v3 | 189 | 15 | 174 | 63 |
| Qwen3.5-9B | q9_cvc_acl_v4 | 218 | 31 | 187 | 70 |
| Qwen3.5-9B | q9_valor_acl_v2 | 0 | 0 | 0 | 215 |
| Qwen3.5-9B | q9_cvc_acl_v5 | 209 | 27 | 182 | 68 |
| MedGemma-4B | mg4_outcome_acl_v2 | 144 | 27 | 117 | 125 |
| MedGemma-4B | mg4_cvc_acl_v3 | 0 | 0 | 0 | 47 |
| MedGemma-4B | mg4_cvc_acl_v4 | 102 | 57 | 45 | 150 |
| MedGemma-4B | mg4_cvc_acl_v5 | 151 | 38 | 113 | 112 |

The two Joint subgroups partition correctly diagnosed cases with at least three distinct supported criteria and no invalid or contradicted claims. The last column counts distinct supported present criteria across all cases. A gain confined to absence-only traces does not establish better coverage of positive findings.

### Scope and calibration

TASK-006 retained its failed all-domains check. [The v5 calibration report](TASK-007_calibration.md) documents six strict fits from original v3 training receipts, verified on every registered view. Qwen uses local fits for Derm7pt and SkinCon. MedGemma uses local fits for SkinCon and IU-Xray. Each uses its pooled fit for the other target domain, Derm1M and unknown domains. Eligibility applies to the population used to fit each cell. A pooled fit does not establish that the rejected domain passes the local inequalities. See [on-policy evidence](TASK-007_on_policy.md) for actual training drift, repeat penalties and error counts.

All training used seed 2027, a fixed 600 updates, the same supervised adapters, editors, prompt sequence and predefined reward settings as v4. The [five workload criteria](TASK-007_decision.md) controlled only whether additional evaluations and removals would run. No test result selected reward parameters, clinical thresholds, training schedules or checkpoints.

All percentages below count invalid structured answers as errors. Classification Macro F1 averages F1 across classes. Checklist, SkinCon and IU-Xray Macro F1 average positive F1 over concepts. The corresponding positive F1 and specificity pool all questions within each panel. SFT is the original supervised policy. Outcome denotes Outcome-GRPO, Occlusion denotes Occlusion-VPMI-GRPO, VALOR uses DermLIP and VGRefine uses SFT. The v3–v5 policies use CVC-GRPO. Every RL policy listed used 600 updates. Only controls present in the verified ledger are shown. MedGemma lacks matched Occlusion, VALOR and VGRefine arms.

### Qwen3.5-9B structured first answers

| Dataset | Measure | SFT | Outcome | Occlusion | VALOR | VGRefine | v3 | v4 | v5 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Accuracy | 70.89 | 74.94 | 74.43 | 74.43 | 71.39 | 75.95 | 76.20 | 73.92 |
| Derm7pt | Balanced accuracy | 44.28 | 57.20 | 58.30 | 63.82 | 45.62 | 63.22 | 60.73 | 56.14 |
| Derm7pt | Macro F1 | 44.54 | 55.76 | 57.49 | 59.76 | 46.02 | 61.41 | 58.18 | 55.59 |
| Derm7pt | Melanoma recall | 53.47 | 60.40 | 63.37 | 63.37 | 53.47 | 56.44 | 62.38 | 56.44 |
| Checklist | Accuracy | 81.41 | 81.63 | 79.93 | 82.57 | 81.41 | 82.06 | 82.06 | 81.88 |
| Checklist | Macro F1 | 40.58 | 53.16 | 62.16 | 55.49 | 40.52 | 48.07 | 49.23 | 46.52 |
| Checklist | Positive F1 | 47.87 | 61.98 | 64.94 | 62.81 | 48.08 | 57.31 | 57.75 | 54.82 |
| Checklist | Specificity | 97.53 | 89.21 | 82.09 | 90.80 | 97.43 | 93.71 | 93.42 | 94.87 |
| SkinCon | Accuracy | 93.60 | 93.67 | 91.77 | 93.68 | 93.49 | 93.41 | 93.64 | 93.86 |
| SkinCon | Macro F1 | 33.63 | 33.95 | 30.60 | 31.86 | 33.54 | 34.12 | 34.71 | 34.22 |
| SkinCon | Positive F1 | 62.30 | 62.85 | 57.85 | 62.89 | 62.21 | 62.18 | 62.85 | 63.40 |
| SkinCon | Specificity | 94.42 | 94.42 | 92.08 | 94.42 | 94.22 | 94.08 | 94.36 | 94.66 |
| DDI | Accuracy | 50.91 | 61.74 | 62.20 | 63.87 | 51.98 | 59.76 | 63.57 | 63.57 |
| DDI | Balanced accuracy | 59.23 | 64.85 | 63.26 | 64.40 | 60.14 | 62.75 | 64.95 | 65.33 |
| DDI | Macro F1 | 50.32 | 59.29 | 58.97 | 60.37 | 51.31 | 57.34 | 60.42 | 60.56 |
| DDI | Malignant recall | 76.61 | 71.35 | 65.50 | 65.50 | 77.19 | 69.01 | 67.84 | 69.01 |
| DDI V–VI | Accuracy | 46.86 | 59.42 | 60.39 | 58.45 | 48.31 | 58.94 | 62.32 | 63.29 |
| DDI V–VI | Balanced accuracy | 55.23 | 59.04 | 56.03 | 53.32 | 56.17 | 57.27 | 58.02 | 60.83 |
| DDI V–VI | Macro F1 | 45.80 | 54.67 | 53.63 | 51.37 | 47.04 | 53.64 | 55.51 | 57.39 |
| DDI V–VI | Malignant recall | 70.83 | 58.33 | 47.92 | 43.75 | 70.83 | 54.17 | 50.00 | 56.25 |
| Fitzpatrick17k | Accuracy | 74.77 | 77.67 | 76.70 | 76.13 | 75.60 | 78.93 | 78.27 | 77.93 |
| Fitzpatrick17k | Balanced accuracy | 74.77 | 77.67 | 76.70 | 76.13 | 75.60 | 78.93 | 78.27 | 77.93 |
| Fitzpatrick17k | Macro F1 | 74.76 | 77.54 | 76.53 | 75.91 | 75.60 | 78.84 | 78.13 | 77.79 |
| Fitzpatrick17k | Malignant recall | 73.07 | 70.20 | 68.07 | 66.53 | 74.27 | 72.47 | 70.40 | 69.87 |
| MedThinkVQA | Accuracy | 42.64 | 43.33 | 44.03 | 44.31 | 42.92 | 45.14 | 45.14 | 44.72 |
| IU-Xray | Accuracy | 98.02 | 97.86 | 98.02 | 97.86 | 98.02 | 97.86 | 97.86 | 97.86 |
| IU-Xray | Macro F1 | 57.44 | 57.26 | 58.29 | 57.26 | 57.44 | 57.26 | 57.26 | 57.26 |
| IU-Xray | Positive F1 | 86.67 | 86.02 | 87.23 | 86.02 | 86.67 | 86.02 | 86.02 | 86.02 |
| IU-Xray | Specificity | 100.00 | 99.64 | 99.64 | 99.64 | 100.00 | 99.64 | 99.64 | 99.64 |

### MedGemma-4B structured first answers

| Dataset | Measure | SFT | Outcome | v3 | v4 | v5 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Accuracy | 64.05 | 69.62 | 68.10 | 70.13 | 69.37 |
| Derm7pt | Balanced accuracy | 43.96 | 55.62 | 60.03 | 59.88 | 56.01 |
| Derm7pt | Macro F1 | 38.13 | 54.40 | 55.39 | 57.24 | 53.95 |
| Derm7pt | Melanoma recall | 22.77 | 52.48 | 51.49 | 57.43 | 56.44 |
| Checklist | Accuracy | 79.57 | 80.00 | 79.89 | 80.14 | 79.42 |
| Checklist | Macro F1 | 41.18 | 44.60 | 43.27 | 43.24 | 40.03 |
| Checklist | Positive F1 | 48.59 | 54.26 | 51.99 | 52.39 | 48.69 |
| Checklist | Specificity | 93.56 | 91.19 | 92.35 | 92.64 | 93.22 |
| SkinCon | Accuracy | 91.75 | 92.85 | 90.09 | 88.95 | 91.02 |
| SkinCon | Macro F1 | 25.32 | 29.01 | 27.68 | 24.91 | 26.62 |
| SkinCon | Positive F1 | 56.60 | 59.97 | 52.90 | 49.82 | 54.41 |
| SkinCon | Specificity | 92.35 | 93.55 | 90.37 | 89.24 | 91.59 |
| DDI | Accuracy | 61.28 | 66.16 | 66.77 | 68.60 | 67.53 |
| DDI | Balanced accuracy | 59.24 | 61.97 | 63.71 | 64.19 | 65.36 |
| DDI | Macro F1 | 56.67 | 60.30 | 61.53 | 62.64 | 62.75 |
| DDI | Malignant recall | 54.97 | 53.22 | 57.31 | 54.97 | 60.82 |
| DDI V–VI | Accuracy | 59.90 | 64.25 | 66.18 | 67.15 | 66.18 |
| DDI V–VI | Balanced accuracy | 57.90 | 54.91 | 56.17 | 55.35 | 57.63 |
| DDI V–VI | Macro F1 | 54.38 | 54.19 | 55.62 | 55.17 | 56.67 |
| DDI V–VI | Malignant recall | 54.17 | 37.50 | 37.50 | 33.33 | 41.67 |
| Fitzpatrick17k | Accuracy | 72.37 | 76.77 | 76.70 | 76.53 | 76.93 |
| Fitzpatrick17k | Balanced accuracy | 72.37 | 76.77 | 76.70 | 76.53 | 76.93 |
| Fitzpatrick17k | Macro F1 | 72.33 | 76.52 | 76.48 | 76.23 | 76.72 |
| Fitzpatrick17k | Malignant recall | 68.53 | 66.47 | 67.13 | 65.20 | 67.47 |
| MedThinkVQA | Accuracy | 44.17 | 44.31 | 44.72 | 44.44 | 43.75 |
| IU-Xray | Accuracy | 97.69 | 97.36 | 97.69 | 97.36 | 97.69 |
| IU-Xray | Macro F1 | 55.51 | 54.19 | 55.05 | 54.19 | 55.05 |
| IU-Xray | Positive F1 | 85.11 | 83.33 | 85.11 | 83.33 | 85.11 |
| IU-Xray | Specificity | 99.46 | 99.10 | 99.46 | 99.10 | 99.46 |

### Development comparisons at fixed updates

| Model | Development panel | Cases | Step 0 disagreements | Step 600 disagreements | v4 Pos F1 % | v5 Pos F1 % | F1 change [95% interval] | Specificity change [95% interval] | Acc change [95% interval] |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | SkinCon | 301 | 1 | 3 | 88.09 | 88.32 | +0.23 [-0.92, +1.47] | +1.23 [+0.00, +3.16] | +0.33 [-0.66, +1.66] |
| Qwen3.5-9B | Derm7pt | 181 | 4 | 37 | 59.69 | 55.02 | -4.67 [-7.39, -2.18] | +1.29 [+0.45, +2.22] | -0.87 [-1.89, +0.16] |
| MedGemma-4B | SkinCon | 301 | 2 | 3 | 87.94 | 86.74 | -1.20 [-2.76, +0.00] | +0.00 [+0.00, +0.00] | -1.00 [-2.33, +0.00] |
| MedGemma-4B | Derm7pt | 181 | 10 | 56 | 49.56 | 45.64 | -3.92 [-6.84, -1.12] | +1.61 [+0.54, +2.67] | -0.32 [-1.50, +0.87] |

The last three columns report v5 minus v4 in percentage points, with 10,000 paired case draws. Derm7pt disagreements count decisions out of 1,267, with seven decisions resampled together per case. SkinCon contributes one decision per case. The initial adapter and validation prompts were matched. A difference at step 0 precedes any policy update. We cannot attribute the cause or estimate training variability with these comparisons. The [development replay and training audits](TASK-007_on_policy.md) include the other controls, initial disagreements, gains and losses at update 600 and invalid answers. These development cases contributed to method design.

### What entered the process reward during training

| Backbone | Policy | Single-positive hit / 3,968 | Supported | Missing | Contradicted | Conflicting | Supported and rewarded |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | q9_cvc_acl_v4 | 227 | 6058 | 23100 | 3776 | 2 | 3745 |
| Qwen3.5-9B | q9_cvc_acl_v5 | 249 | 6209 | 23127 | 3598 | 2 | 4678 |
| MedGemma-4B | mg4_cvc_acl_v4 | 370 | 5165 | 23338 | 4432 | 1 | 2353 |
| MedGemma-4B | mg4_cvc_acl_v5 | 388 | 5622 | 21923 | 5390 | 1 | 2786 |

We compared aligned mentions of annotated positive criteria in 19,200 free diagnostic responses per policy. The first count is the subset with an uncontradicted hit when only one positive was available. The four sign categories partition all 32,936 positive criterion occurrences across the 19,200 responses. The final column counts a subset of supported mentions. The diagnosis target names three of seven findings, so leaving some unmentioned is expected. These repeated training samples cannot estimate generalization. See the [supervised examples](TASK-007_training_mentions.md) and [sampled policy comparisons](TASK-007_on_policy.md).

### Training cases with a single positive criterion

| Model | Policy | Groups with no hit /496 | Responses with hit /3,968 | Exact answer and hit | Selected positive | Groups reached /496 | Cases reached /76 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | v4 | 397 | 227 | 204 | 9 | 6 | 3 |
| Qwen3.5-9B | v5 | 388 | 249 | 220 | 47 | 30 | 13 |
| MedGemma-4B | v4 | 361 | 370 | 303 | 54 | 21 | 3 |
| MedGemma-4B | v5 | 381 | 388 | 321 | 73 | 20 | 2 |

For each eight-response group, a hit requires a supported mention of the sole annotated positive with no conflicting sign. Among responses with a correct answer and a hit, the answer-flip check selects the first highest-scoring original claim. Groups and cases reached count those with at least one positive selection. The [training audit](TASK-007_intervention_targets.md) also holds v4 responses fixed and changes only the scoring rule. Counts describe target choice. They do not measure the size of the flip reward or the clinical benefit of the policy.

### Reconciliation

The [additional image overlap screen](TASK-005_development_screen.md) withheld 124 development cases from selection and retained 573. Each run used the resulting 301 SkinCon and 1,267 Derm7pt checklist questions for validation after generating the unchanged batches. No test score selected a training step, calibration parameter or vote weight. Image checks cannot establish patient independence.

The [leaderboard](../METRICS/leaderboard.csv) preserves 818 previous rows byte for byte and appends 50 TASK-007 rows. The audit verified 2 final adapters and 307,200 training responses, including 371 repeated claims. Across 112 generation shards it checked 156,604 clinical responses across two prompt styles, 790 diagnostic traces and 0 nested samples. There were 0 invalid structured responses out of 78,302. All remain errors in the primary analysis. The [clinical report](TASK-007_clinical.md) separates closed retries and reports DDI skin-tone strata.

Reopening all 14 stored snapshots verified the originally registered SHA-256 digests for 230 files (22.609 GB). The checks covered each adapter, all optimizer and RNG partitions, pending work before the terminal step and both validation summaries from the four saved decision shards. File consistency does not establish bitwise deterministic continuation after a hardware restart.

A local port collision interrupted MedGemma rank 1 before its first answer. A [single-rank retry](TASK-007_reconciliation.md) recovered the missing shard. The complete-shard recheck confirmed 112 unchanged prediction and metadata files. The resource totals count the overlap once and include the final verification guard.

The [full-node accounting](TASK-007_resources.md) totals 30.777 allocated GPU-hours. The [device audit](TASK-007_gpu.md) covers 2026-12-17T20:19:44Z to 2026-12-18T00:17:43Z. Time-weighted card means ranged from 70.54–79.03%. The lowest complete trailing hour was 61.98%. The longest continuous period with a trailing-hour average below 70% was 96.59 minutes. The longest sampled interval of individual readings below 70% was 318.32 seconds. Loading and transitions are included.

Code 32a8236da779793912109507af519612e41d1332. The local PDF has 6 pages. We checked the signs and order of 899 printed table values and 174 numbers in the two comparison charts. Each chart shows both shared references and all 29 matched endpoints for that model. The archive includes a guide to the denominators and CSV units, editable LaTeX, vector and high-resolution charts, 377 structured scores and 203 paired contrasts in CSV format, and aggregate checksums.

| Test cohort | Passed | Warnings |
| --- | ---: | ---: |
| original | 492 | 5 |
| train_filtered_v1 | 492 | 5 |
| derm7pt_v1 | 492 | 5 |
| derm7pt_acl_v1 | 492 | 5 |

| Local artifact | SHA-256 |
| --- | ---: |
| /225045038/CausalDDx/outputs/v5/checkpoint_inventory.json | a74a01b43f1a7cd33b1b33b5f33188f9f09c2391d27677feaa891c1da06fd9fc |
| /225045038/CausalDDx/outputs/v5/CausalDDx-ACL-v5.pdf | 8668a2937e4b5bb0146687e26e7e6d05a290e7b00485d4311dd1b3efa7802e57 |
| /225045038/CausalDDx/outputs/v5/CausalDDx-ACL-v5.zip | f6a2a0f2fd39f85cd6984f82f5d32aa0c2b5e54692437ce3ed35e734524b8c0d |
| /225045038/CausalDDx/outputs/v5/tables/manifest.json | 31879960e4ad4af41fe848e217ecf61aeed308d8813321e814d32fe2b321a0d4 |
| /225045038/CausalDDx/outputs/v5/figures/manifest.json | 2d998eca276643615c7cd2d03671421a134fdf19d56acae24b6d8993345cc840 |
| /225045038/CausalDDx/outputs/v5/ledger.json | 83c85623021dbeeb4d6690d4ee1e0c335c352e2fa6e54233ed0c75d623b3b98a |
| /225045038/CausalDDx/outputs/v5/resources.json | 25ae44ce9349d2b1f178ca28eba1e287defe003364f45707d0d2dc89fb92446f |
| /225045038/CausalDDx/outputs/v5/workload.json | 1e489874f6fdb98a221db56dc55c238ebdf5c38a8a3280287e079b71baa9df12 |
| /225045038/CausalDDx-Ops/METRICS/leaderboard.csv | fe1d2cb6c91c6eedaefd8e47d7b35bdc6933ece7cb532fc9932072eeb6d014c1 |
