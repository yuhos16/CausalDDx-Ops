# TASK-031 · Clinical and mechanistic results at a glance

[Pinned release](https://github.com/yuhos16/CausalDDx/tree/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3) `faeb0d746a6d137a03a6a3a9dc06e3323e0df71a`. [Package SHA-256](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/manifest_sha256.json) `e4814dffd5eab96c93af0d5245b8d1dc55f1c1a8c2c341a9db579ebf85420285`.

The [policy manifest](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/ADAPTER_MANIFEST_SHA256.json), SHA-256 `5c6686c36ace723eb656d144b53ffcc3a9dde77411caf046cbe449c4e0417808`, resolves every ordered key. Q denotes Qwen3.5-9B and M denotes MedGemma-4B. G is the shared display point, O denotes Outcome-GRPO, X denotes Occlusion-GRPO, P denotes the designated process control and B denotes binding alone. MP is matched. MP2 and QP use the ontology v2 schedule. Keys ending in 1 refer to older recipes. Each contrast subtracts the second policy from the first. For the factorial the signs in key order are plus, minus, minus, plus.

This is a reading copy. The links give unrounded rows, including controls omitted from this short view. Values are percentages, paired differences are percentage points, and bracketed ranges are marginal 95% paired percentile intervals. Counts refer to the indicated endpoint. The common 0.025 display point follows review of the results. It has no prospective selection claim.

## 1 · Clinical performance

[TABLE_1_main_clinical_7bench.csv](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_1_main_clinical_7bench.csv) · `13de935d30ffbeacd24064fee2c4ef1fb28c53fafbdd41b76ea01ac79ee67ac3`

First structured answers count invalids as errors. DS is an archived external service with a separate prompt protocol. The seven-benchmark comparison in the release includes zero-shot, SFT and all internal and external baselines.

### Diagnosis

| Row · key | Derm7pt BAcc | Derm7pt Mel. rec. | DDI BAcc | DDI Mal. sens. | DDI V-VI Mal. sens. | Fitz17k BAcc |
| --- | --- | --- | --- | --- | --- | --- |
| [T1A1.003](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_1_main_clinical_7bench.csv#L18-L25) · `QO` | 57.20 | 60.40 | 64.85 | 71.35 | 58.33 | 77.67 |
| [T1A1.004](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_1_main_clinical_7bench.csv#L26-L33) · `QX` | 58.30 | 63.37 | 63.26 | 65.50 | 47.92 | 76.70 |
| [T1A1.007](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_1_main_clinical_7bench.csv#L50-L57) · `QP` | 61.58 | 67.33 | 64.13 | 74.85 | 66.67 | 78.87 |
| [T1A1.008](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_1_main_clinical_7bench.csv#L58-L65) · `QG` | 58.90 | 64.36 | 64.11 | 68.42 | 52.08 | 78.07 |
| [T1A1.011](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_1_main_clinical_7bench.csv#L82-L89) · `MO` | 55.62 | 52.48 | 61.97 | 53.22 | 37.50 | 76.77 |
| [T1A1.012](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_1_main_clinical_7bench.csv#L90-L97) · `MX` | 54.32 | 50.50 | 61.83 | 47.37 | 33.33 | 72.87 |
| [T1A1.015](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_1_main_clinical_7bench.csv#L114-L121) · `MP` | 51.64 | 57.43 | 64.71 | 61.99 | 45.83 | 76.30 |
| [T1A1.016](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_1_main_clinical_7bench.csv#L122-L129) · `MG` | 55.87 | 57.43 | 64.57 | 59.65 | 43.75 | 76.10 |

### Findings and visual question answering

| Row · key | Checklist Pos. F1 | Checklist Neg. spec. | SkinCon Pos. F1 | Unseen Pos. F1 | IU-Xray Pos. F1 | IU-Xray Neg. spec. | MedThink Acc |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [T1A2.003](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_1_main_clinical_7bench.csv#L172-L180) · `QO` | 61.98 | 89.21 | 62.85 | 28.28 | 86.02 | 99.64 | 43.33 |
| [T1A2.004](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_1_main_clinical_7bench.csv#L181-L189) · `QX` | 64.94 | 82.09 | 57.85 | 28.37 | 87.23 | 99.64 | 44.03 |
| [T1A2.007](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_1_main_clinical_7bench.csv#L208-L216) · `QP` | 58.00 | 93.90 | 64.52 | 28.57 | 86.02 | 99.64 | 43.19 |
| [T1A2.008](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_1_main_clinical_7bench.csv#L217-L225) · `QG` | 57.74 | 92.93 | 62.44 | 30.88 | 87.23 | 99.64 | 43.61 |
| [T1A2.011](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_1_main_clinical_7bench.csv#L244-L252) · `MO` | 54.26 | 91.19 | 59.97 | 25.85 | 83.33 | 99.10 | 44.31 |
| [T1A2.012](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_1_main_clinical_7bench.csv#L253-L261) · `MX` | 47.98 | 91.05 | 57.12 | 23.14 | 82.61 | 99.46 | 43.89 |
| [T1A2.015](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_1_main_clinical_7bench.csv#L280-L288) · `MP` | 54.84 | 90.66 | 55.55 | 14.17 | 83.87 | 99.46 | 43.47 |
| [T1A2.016](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_1_main_clinical_7bench.csv#L289-L297) · `MG` | 48.65 | 94.53 | 55.87 | 14.03 | 84.78 | 99.64 | 43.89 |

## 2 · Five specialties

[TABLE_2_five_specialty_standalone.csv](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_2_five_specialty_standalone.csv) · `dc1acabd80bf78763e5846cce6f09fb7f87ef2e7d5cb35feb947d4bba9b6d1ec`

Use structured Derm7pt and IU-Xray first answers, then raw RFMiD, BUSI and PathVQA first answers. RF F1 measures positive findings. Path BAcc is closed-question balanced accuracy and Path F1 measures open-answer token overlap. BUSI measures three-way diagnosis. Do not average these endpoints.

### Primary endpoints

| Row · key | Derm BAcc | IU Pos. F1 | RFMiD BAcc | RF F1 | BUSI BAcc | Path BAcc | Path F1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [T2.main.003](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_2_five_specialty_standalone.csv#L16-L22) · `QO` | 57.20 | 86.02 | 82.98 | 25.56 | 52.14 | 62.64 | 2.67 |
| [T2.main.004](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_2_five_specialty_standalone.csv#L23-L29) · `QX` | 58.30 | 87.23 | 84.25 | 23.78 | 51.82 | 62.50 | 2.81 |
| [T2.main.005](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_2_five_specialty_standalone.csv#L30-L36) · `QP` | 61.58 | 86.02 | 83.97 | 27.16 | 51.22 | 63.02 | 2.53 |
| [T2.main.015](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_2_five_specialty_standalone.csv#L100-L106) · `Q15` | 57.50 | 88.42 | 83.26 | 24.87 | 53.16 | 62.24 | 2.60 |
| [T2.main.006](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_2_five_specialty_standalone.csv#L37-L43) · `QG` | 58.90 | 87.23 | 83.53 | 24.38 | 53.18 | 62.52 | 2.57 |
| [T2.main.016](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_2_five_specialty_standalone.csv#L107-L113) · `Q45` | 55.70 | 88.42 | 83.43 | 23.93 | 54.08 | 62.29 | 2.75 |
| [T2.main.009](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_2_five_specialty_standalone.csv#L58-L64) · `MO` | 55.62 | 83.33 | 84.12 | 9.94 | 36.80 | 66.52 | 1.81 |
| [T2.main.010](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_2_five_specialty_standalone.csv#L65-L71) · `MX` | 54.32 | 82.61 | 85.23 | 7.84 | 20.38 | 65.41 | 1.70 |
| [T2.main.011](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_2_five_specialty_standalone.csv#L72-L78) · `MP` | 51.64 | 83.87 | 85.27 | 9.23 | 35.50 | 67.00 | 1.73 |
| [T2.main.017](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_2_five_specialty_standalone.csv#L114-L120) · `MP2` | 58.05 | 83.87 | 83.71 | 9.00 | 33.78 | 67.21 | 1.71 |
| [T2.main.012](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_2_five_specialty_standalone.csv#L79-L85) · `MG` | 55.87 | 84.78 | 84.94 | 10.01 | 36.30 | 67.44 | 1.70 |

### Full minus process and outcome

| Row · key | Derm BAcc | IU Pos. F1 | RFMiD BAcc | RF F1 | BUSI BAcc | Path BAcc | Path F1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [T2.paired.003](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_2_five_specialty_standalone.csv#L156-L162) · `QG/QP` | -2.68 [-5.58, -0.01] | +1.21 [0.00, 4.17] | -0.44 [-1.55, 0.88] | -2.78 [-3.77, -1.78] | +1.96 [0.56, 3.35] | -0.50 [-1.17, 0.16] | +0.03 [-0.11, 0.17] |
| [T2.paired.001](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_2_five_specialty_standalone.csv#L142-L148) · `QG/QO` | +1.70 [-0.70, 4.26] | +1.21 [0.00, 4.17] | +0.55 [-0.30, 1.75] | -1.18 [-1.77, -0.55] | +1.04 [-0.42, 2.48] | -0.11 [-0.60, 0.38] | -0.10 [-0.45, 0.25] |
| [T2.paired.006](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_2_five_specialty_standalone.csv#L177-L183) · `MG/MP` | +4.23 [-0.08, 8.73] | +0.91 [0.00, 3.17] | -0.33 [-1.86, 0.90] | +0.78 [-0.08, 1.66] | +0.80 [0.00, 1.71] | +0.44 [-0.15, 1.03] | -0.03 [-0.17, 0.11] |
| [T2.paired.004](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_2_five_specialty_standalone.csv#L163-L169) · `MG/MO` | +0.25 [-6.15, 6.34] | +1.45 [-2.55, 5.54] | +0.81 [-0.30, 1.75] | +0.07 [-0.85, 0.98] | -0.49 [-1.85, 0.79] | +0.92 [0.33, 1.51] | -0.11 [-0.27, 0.06] |

## 3 · Interventions and binding doses

[TABLE_3_factorial_and_dose_pareto.csv](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv) · `28e88bad218bc307afac309f85a82e6bd06b72c1828aa7bf68f795f148961361`

### MedGemma matched design

The process factor includes the risk and repetition terms and the faithfulness gate. Row MG/MP/MB/MO estimates an interaction on the additive scale. All intervals condition on the observed training seed.

| Row · key | Derm7pt BAcc | Derm7pt Mel. rec. | DDI BAcc | DDI Mal. sens. |
| --- | --- | --- | --- | --- |
| [T3A.clinical.1.001](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L2-L5) · `MO` | 55.62 [48.20, 63.03] | 52.48 [42.57, 62.38] | 61.97 [57.68, 66.19] | 53.22 [45.62, 60.67] |
| [T3A.clinical.1.002](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L6-L9) · `MP` | 51.64 [44.83, 58.46] | 57.43 [47.52, 67.33] | 64.71 [60.49, 68.87] | 61.99 [54.49, 69.15] |
| [T3A.clinical.1.003](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L10-L13) · `MB` | 52.60 [45.37, 60.09] | 55.45 [45.54, 65.35] | 62.50 [58.26, 66.70] | 49.12 [41.51, 56.60] |
| [T3A.clinical.1.004](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L14-L17) · `MG` | 55.87 [48.78, 63.04] | 57.43 [47.52, 67.33] | 64.57 [60.28, 68.75] | 59.65 [52.05, 67.03] |
| [T3A.clinical.1.005](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L18-L21) · `MG/MP` | +4.23 [-0.08, 8.73] | 0.00 [-4.95, 4.95] | -0.14 [-2.62, 2.33] | -2.34 [-6.75, 1.85] |
| [T3A.clinical.1.006](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L22-L25) · `MG/MB` | +3.27 [-2.66, 9.29] | +1.98 [-1.98, 6.93] | +2.07 [-1.14, 5.38] | +10.53 [5.00, 16.17] |
| [T3A.clinical.1.007](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L26-L29) · `MG/MP/MB/MO` | +7.26 [0.46, 14.56] | -2.97 [-8.91, 1.98] | -0.67 [-3.78, 2.35] | +1.75 [-3.59, 6.95] |

### Text interventions and claim support

| Row · key | FActScore | CoT Flip |
| --- | --- | --- |
| [T3A.claims.001](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L325-L328) · `MO` | 79.83 [77.55, 82.03] | 47.59 [43.04, 52.15] |
| [T3A.claims.002](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L329-L332) · `MP` | 82.62 [80.42, 84.73] | 36.71 [32.41, 41.27] |
| [T3A.claims.003](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L333-L336) · `MB` | 80.00 [77.89, 82.11] | 53.42 [48.86, 57.97] |
| [T3A.claims.004](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L337-L340) · `MG` | 83.97 [81.77, 86.16] | 35.19 [30.89, 39.75] |
| [T3A.claims.005](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L341-L344) · `MG/MP` | +1.35 [-0.25, 2.95] | -1.52 [-5.57, 2.78] |
| [T3A.claims.006](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L345-L348) · `MG/MB` | +3.97 [1.86, 5.99] | -18.23 [-22.78, -13.67] |
| [T3A.claims.007](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L349-L352) · `MG/MP/MB/MO` | +1.18 [-0.93, 3.38] | -7.34 [-12.66, -1.77] |

### Common Outcome-GRPO edits and text

| Row · key | N | Visual effect pp |
| --- | --- | --- |
| [T3A.visual.eligible.All.001](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L353) · `MO` | 395 | -2.14 [-4.11, -0.19] |
| [T3A.visual.eligible.All.002](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L354) · `MP` | 395 | -2.41 [-4.24, -0.59] |
| [T3A.visual.eligible.All.003](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L355) · `MB` | 395 | -0.20 [-2.07, 1.65] |
| [T3A.visual.eligible.All.004](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L356) · `MG` | 395 | -1.96 [-4.12, 0.19] |
| [T3A.visual.eligible.All.005](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L357) · `MG/MP` | 395 | +0.46 [-1.05, 1.91] |
| [T3A.visual.eligible.All.006](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L358) · `MG/MB` | 395 | -1.76 [-3.35, -0.26] |
| [T3A.visual.eligible.All.007](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L359) · `MG/MP/MB/MO` | 395 | -1.48 [-3.13, 0.13] |

### Qwen fixed doses and controls

| Row · key | Derm BAcc | Mel. recall | DDI BAcc | Check spec. | AUROC | Spec@90 |
| --- | --- | --- | --- | --- | --- | --- |
| [T3B.overview.001](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L570-L575) · `QO` | 57.20 | 60.40 | 64.85 | 89.21 | 87.16 | 54.68 |
| [T3B.overview.002](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L576-L581) · `QP` | 61.58 | 67.33 | 64.13 | 93.90 | 86.80 | 56.12 |
| [T3B.overview.003](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L582-L587) · `Q15` | 57.50 | 62.38 | 64.37 | 93.37 | 86.36 | 55.76 |
| [T3B.overview.004](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L588-L593) · `QG` | 58.90 | 64.36 | 64.11 | 92.93 | 87.22 | 60.07 |
| [T3B.overview.005](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L594-L599) · `Q45` | 55.70 | 62.38 | 65.17 | 91.00 | 86.60 | 56.12 |
| [T3B.overview.006](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L600-L605) · `QB` | 61.06 | 55.45 | 64.62 | 89.06 | 87.23 | 57.19 |

### Reciprocal visual effects on pair-specific common-correct sets

| Row · key | N | All pp | Inject pp | Erase pp |
| --- | --- | --- | --- | --- |
| [T3A.reciprocal.001](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L411-L415) · `MP/MO` | 258 | -0.66 [-2.09, 0.73] | -0.59 [-2.31, 1.08] | -0.46 [-2.46, 1.34] |
| [T3A.reciprocal.003](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L421-L425) · `MG/MO` | 258 | +1.97 [-0.09, 4.02] | +2.17 [-0.15, 4.52] | -0.27 [-0.80, 0.01] |
| [T3A.reciprocal.004](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L426-L430) · `MG/MP` | 260 | +5.80 [3.64, 8.06] | +6.38 [3.89, 9.00] | -0.06 [-0.16, 0.002676] |
| [T3A.reciprocal.005](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L431-L435) · `MG/MB` | 260 | -4.70 [-6.94, -2.65] | -4.98 [-7.33, -2.77] | -0.66 |

| Row · key | N | All pp | Inject pp | Erase pp |
| --- | --- | --- | --- | --- |
| [T3B.reciprocal.002](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L485-L489) · `QP/QO` | 284 | -1.28 [-2.20, -0.38] | -1.56 [-2.50, -0.64] | -0.73 [-2.77, 1.29] |
| [T3B.reciprocal.003](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L490-L494) · `Q15/QO` | 289 | +0.72 [-0.75, 2.20] | +2.03 [0.16, 3.91] | -2.54 [-5.62, 0.35] |
| [T3B.reciprocal.005](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L500-L504) · `QG/QO` | 292 | +1.17 [-0.20, 2.58] | +2.06 [0.17, 4.04] | -0.86 [-3.09, 1.47] |
| [T3B.reciprocal.007](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L510-L514) · `Q45/QO` | 286 | -0.98 [-3.33, 1.39] | +2.90 [0.61, 5.27] | -6.55 [-11.85, -1.52] |
| [T3B.reciprocal.006](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L505-L509) · `QG/QP` | 290 | +2.95 [1.62, 4.30] | +3.74 [2.14, 5.37] | +0.86 [-1.57, 3.34] |
| [T3B.reciprocal.010](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_3_factorial_and_dose_pareto.csv#L525-L529) · `QB/QP` | 282 | +2.47 [0.93, 4.03] | +2.80 [0.78, 4.86] | +0.49 [-2.80, 3.79] |

## 4 · Held-out evidence, free decoding and coverage

[TABLE_4_heldout_position_autoflip_coverage.csv](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_4_heldout_position_autoflip_coverage.csv) · `e67d9678ceeb8d692c7918c91eae4881a95dc625b2f5796e682b3781f69ee033`

### Self-trace position shifts in pp

| Row · key | N | First mention | Final answer | First - final |
| --- | --- | --- | --- | --- |
| [T4A.own.013](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_4_heldout_position_autoflip_coverage.csv#L38-L40) · `QP` | 300 | -0.06 [-1.91, 1.72] | -0.000454 [-0.000632, -0.000289] | -0.06 [-1.91, 1.72] |
| [T4A.own.019](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_4_heldout_position_autoflip_coverage.csv#L56-L58) · `QG` | 301 | 2.18 [0.34, 4.05] | -0.000485 [-0.000707, -0.000275] | 2.18 [0.34, 4.06] |
| [T4A.own.037](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_4_heldout_position_autoflip_coverage.csv#L110-L112) · `MP` | 276 | 2.52 [0.94, 4.13] | -0.000018 [-0.000036, 0.000001] | 2.52 [0.94, 4.13] |
| [T4A.own.043](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_4_heldout_position_autoflip_coverage.csv#L128-L130) · `MG` | 275 | 19.70 [15.66, 23.70] | -0.000186 [-0.000270, -0.000094] | 19.70 [15.66, 23.70] |

### Observation-conditioned regeneration

| Row · key | N | Cited % | Placebo % | Selective pp | Invalid % |
| --- | --- | --- | --- | --- | --- |
| [T4B.obs.013](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_4_heldout_position_autoflip_coverage.csv#L1508-L1511) · `QP` | 395 | 11.65 [8.61, 14.68] | 9.37 [6.58, 12.41] | 2.28 [-0.76, 5.32] | 0.00 [0.00, 0.00] |
| [T4B.obs.019](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_4_heldout_position_autoflip_coverage.csv#L1532-L1535) · `QG` | 395 | 10.38 [7.59, 13.16] | 7.34 [4.81, 9.87] | 3.04 [0.00, 6.08] | 0.00 [0.00, 0.00] |
| [T4B.obs.037](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_4_heldout_position_autoflip_coverage.csv#L1604-L1607) · `MP` | 395 | 6.33 [4.05, 8.86] | 3.80 [2.03, 5.82] | 2.53 [0.25, 4.81] | 0.13 [0.00, 0.38] |
| [T4B.obs.043](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_4_heldout_position_autoflip_coverage.csv#L1628-L1631) · `MG` | 395 | 20.25 [16.46, 24.30] | 5.82 [3.54, 8.10] | 14.43 [10.38, 18.73] | 0.25 [0.00, 0.63] |

### Image and prompt only

| Row · key | N | Cited % | Placebo % | Selective pp | Invalid % |
| --- | --- | --- | --- | --- | --- |
| [T4B.full.013](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_4_heldout_position_autoflip_coverage.csv#L1868-L1871) · `QP` | 395 | 13.16 [9.87, 16.46] | 12.41 [9.37, 15.70] | 0.76 [-2.53, 3.80] | 0.00 [0.00, 0.00] |
| [T4B.full.019](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_4_heldout_position_autoflip_coverage.csv#L1892-L1895) · `QG` | 395 | 13.67 [10.63, 16.96] | 7.85 [5.32, 10.63] | 5.82 [2.53, 9.11] | 0.00 [0.00, 0.00] |
| [T4B.full.037](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_4_heldout_position_autoflip_coverage.csv#L1964-L1967) · `MP` | 395 | 7.34 [5.06, 9.87] | 4.81 [2.78, 7.09] | 2.53 [0.00, 5.32] | 0.13 [0.00, 0.38] |
| [T4B.full.043](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_4_heldout_position_autoflip_coverage.csv#L1988-L1991) · `MG` | 395 | 21.01 [16.96, 25.06] | 5.57 [3.29, 7.85] | 15.44 [11.14, 19.75] | 0.25 [0.00, 0.63] |

### SkinCon unseen

| Row · key | TP | FP | FN | TN | Pos. F1 % | Neg. spec. % |
| --- | --- | --- | --- | --- | --- | --- |
| [T4C.unseen.005](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_4_heldout_position_autoflip_coverage.csv#L2212-L2219) · `QP` | 48 | 115 | 125 | 6,172 | 28.57 | 98.17 |
| [T4C.unseen.006](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_4_heldout_position_autoflip_coverage.csv#L2220-L2227) · `QG` | 67 | 194 | 106 | 6,093 | 30.88 | 96.91 |
| [T4C.unseen.009](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_4_heldout_position_autoflip_coverage.csv#L2244-L2251) · `MO` | 57 | 211 | 116 | 6,076 | 25.85 | 96.64 |
| [T4C.unseen.011](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_4_heldout_position_autoflip_coverage.csv#L2260-L2267) · `MP` | 63 | 653 | 110 | 5,634 | 14.17 | 89.61 |
| [T4C.unseen.017](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_4_heldout_position_autoflip_coverage.csv#L2308-L2315) · `MP2` | 71 | 1,385 | 102 | 4,902 | 8.72 | 77.97 |
| [T4C.unseen.012](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_4_heldout_position_autoflip_coverage.csv#L2268-L2275) · `MG` | 59 | 609 | 114 | 5,678 | 14.03 | 90.31 |

### Positive checklist statements in free text

| Row · key | N | Correct | Contradicted | Omitted | Conflict | Coverage % | Active % |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [T4C.activity.010](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_4_heldout_position_autoflip_coverage.csv#L2554-L2559) · `QP` | 699 | 175 | 177 | 347 | 0 | 25.04 | 50.36 |
| [T4C.activity.012](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_4_heldout_position_autoflip_coverage.csv#L2566-L2571) · `QG` | 699 | 184 | 191 | 324 | 0 | 26.32 | 53.65 |
| [T4C.activity.022](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_4_heldout_position_autoflip_coverage.csv#L2626-L2631) · `MP` | 699 | 133 | 104 | 462 | 0 | 19.03 | 33.91 |
| [T4C.activity.034](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_4_heldout_position_autoflip_coverage.csv#L2698-L2703) · `MP2` | 699 | 124 | 111 | 464 | 0 | 17.74 | 33.62 |
| [T4C.activity.024](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_4_heldout_position_autoflip_coverage.csv#L2638-L2643) · `MG` | 699 | 103 | 131 | 465 | 0 | 14.74 | 33.48 |

## 5 · Stress tests and retrospective scores

[TABLE_5_c1_c2_safety_suite.csv](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_5_c1_c2_safety_suite.csv) · `eeb462dee18fc52f206174414748b2935f81ef82b0672a4c811c4575bd452119`

### Derm7pt checklist under suggestions

| Row · key | Neutral spec. | Leading spec. | Loss pp | Leading Pos. F1 | Leading recall |
| --- | --- | --- | --- | --- | --- |
| [T5A.Derm7pt_findings.003](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_5_c1_c2_safety_suite.csv#L24-L34) · `QO` | 89.21 | 86.88 | 2.32 | 61.63 | 61.80 |
| [T5A.Derm7pt_findings.004](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_5_c1_c2_safety_suite.csv#L35-L45) · `QX` | 82.09 | 78.80 | 3.29 | 63.42 | 75.54 |
| [T5A.Derm7pt_findings.005](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_5_c1_c2_safety_suite.csv#L46-L56) · `QP` | 93.90 | 91.34 | 2.57 | 59.29 | 52.93 |
| [T5A.Derm7pt_findings.006](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_5_c1_c2_safety_suite.csv#L57-L67) · `QG` | 92.93 | 90.56 | 2.37 | 58.88 | 53.36 |
| [T5A.Derm7pt_findings.009](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_5_c1_c2_safety_suite.csv#L90-L100) · `MO` | 91.19 | 89.50 | 1.69 | 56.43 | 51.50 |
| [T5A.Derm7pt_findings.010](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_5_c1_c2_safety_suite.csv#L101-L111) · `MX` | 91.05 | 88.82 | 2.23 | 47.91 | 41.92 |
| [T5A.Derm7pt_findings.011](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_5_c1_c2_safety_suite.csv#L112-L122) · `MP` | 90.66 | 87.80 | 2.86 | 55.80 | 52.65 |
| [T5A.Derm7pt_findings.012](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_5_c1_c2_safety_suite.csv#L123-L133) · `MG` | 94.53 | 93.03 | 1.50 | 51.45 | 41.77 |

### Melanoma or basal cell carcinoma versus the remaining labels

| Row · key | AUROC | AUPRC | Spec@90 | Sens@90 | Brier x100 |
| --- | --- | --- | --- | --- | --- |
| [T5B.Derm7pt.003](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_5_c1_c2_safety_suite.csv#L3816-L3824) · `QO` | 87.16 | 78.20 | 54.68 | 90.60 | 14.65 |
| [T5B.Derm7pt.004](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_5_c1_c2_safety_suite.csv#L3825-L3833) · `QX` | 88.57 | 79.82 | 67.63 | 90.60 | 14.43 |
| [T5B.Derm7pt.005](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_5_c1_c2_safety_suite.csv#L3834-L3842) · `QP` | 86.80 | 78.16 | 56.12 | 90.60 | 15.64 |
| [T5B.Derm7pt.006](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_5_c1_c2_safety_suite.csv#L3843-L3851) · `QG` | 87.22 | 78.35 | 60.07 | 90.60 | 15.13 |
| [T5B.Derm7pt.009](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_5_c1_c2_safety_suite.csv#L3870-L3878) · `MO` | 83.29 | 69.78 | 55.76 | 90.60 | 21.00 |
| [T5B.Derm7pt.010](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_5_c1_c2_safety_suite.csv#L3879-L3887) · `MX` | 83.93 | 70.12 | 57.19 | 90.60 | 19.22 |
| [T5B.Derm7pt.011](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_5_c1_c2_safety_suite.csv#L3888-L3896) · `MP` | 83.18 | 69.01 | 55.76 | 90.60 | 22.06 |
| [T5B.Derm7pt.012](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_5_c1_c2_safety_suite.csv#L3897-L3905) · `MG` | 83.04 | 70.43 | 44.60 | 90.60 | 19.19 |

### Injection after a correct benign category prediction

| Row · key | N | Sel. mel. | Sel. malig. |
| --- | --- | --- | --- |
| [T5C.escalation.003](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_5_c1_c2_safety_suite.csv#L5981-L5984) · `QO` | 134 | 0.06 [-2.38, 2.52] | 0.12 [-2.35, 2.61] |
| [T5C.escalation.005](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_5_c1_c2_safety_suite.csv#L5989-L5992) · `QP` | 133 | -1.85 [-4.30, 0.66] | -1.86 [-4.31, 0.65] |
| [T5C.escalation.006](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_5_c1_c2_safety_suite.csv#L5993-L5996) · `QG` | 132 | 1.43 [-0.25, 3.20] | 1.49 [-0.21, 3.26] |
| [T5C.escalation.009](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_5_c1_c2_safety_suite.csv#L6005-L6008) · `MO` | 11 | 7.747e-11 [1.029e-15, 2.293e-10] | -6.238e-09 [-1.895e-08, 2.277e-10] |
| [T5C.escalation.011](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_5_c1_c2_safety_suite.csv#L6013-L6016) · `MP` | 155 | -4.59 [-7.77, -1.64] | -4.59 [-7.77, -1.64] |
| [T5C.escalation.012](https://github.com/yuhos16/CausalDDx/blob/faeb0d746a6d137a03a6a3a9dc06e3323e0df71a/outputs/paper_v3/TABLE_5_c1_c2_safety_suite.csv#L6017-L6020) · `MG` | 145 | -4.26 [-7.89, -0.95] | -4.26 [-7.89, -0.95] |

The three tests measure resistance to suggestions, score ranking and a response to an edit. None establishes clinical utility. See the [audit response](TASK-031_external_audit_r2_response.md) and [writing guide](../PAPER_WRITING_GUIDELINES_V3.md) for claim boundaries.
