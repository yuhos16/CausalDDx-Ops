# TASK-026 · Intact-image likelihood and in-domain counterfactual training

## Unified Canonical Scorecard

CausalDDx-GRPO-only (full outcome + finding-mediated process RL without counterfactual visual binding `L_CF-bind`).

### MedGemma-4B

| Policy (λ_proc, λ_cf) | Derm7pt BAcc | Derm7pt Mal. Sens. | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 55.62 | 52.48 | 61.97 | 53.22 | 54.91 | 37.50 | 76.77 | 66.47 | 44.31 |
| Occlusion-VPMI-GRPO | 54.32 | 50.50 | 61.83 | 47.37 | 58.81 | 33.33 | 72.87 | 57.60 | 43.89 |
| CausalDDx-GRPO-only (ontology) (0.25, 0) | 58.05 | 54.46 | 61.20 | 54.97 | 54.19 | 35.42 | 76.67 | 67.60 | 44.31 |
| CausalDDx-v1 (0.25, 0.015) | 54.42 | 53.47 | 63.76 | 55.56 | 57.21 | 39.58 | 75.23 | 63.67 | 44.31 |
| CausalDDx T025 obs (0.25, 0.045) | 52.45 | 32.67 | 62.42 | 52.05 | 58.04 | 43.75 | 72.30 | 62.13 | 42.08 |
| CausalDDx T025 hybrid (0.25, 0.025) | 53.52 | 46.53 | 63.03 | 52.05 | 58.88 | 41.67 | 73.73 | 60.73 | 43.19 |
| CausalDDx-GRPO-only (original) (0.25, 0) | 57.14 | 50.50 | 63.09 | 60.82 | 58.45 | 45.83 | 78.07 | 70.60 | 44.17 |
| CausalDDx T026 anchored hybrid (0.25, 0.020) | 55.20 | 49.50 | 64.20 | 54.39 | 56.39 | 35.42 | 75.40 | 63.93 | 44.03 |
| CausalDDx T026 anchored hybrid (0.25, 0.040) | 50.77 | 51.49 | 63.98 | 54.97 | 56.39 | 35.42 | 76.00 | 64.93 | 44.58 |

| Policy (λ_proc, λ_cf) | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 54.26 | 91.19 | 59.97 | 93.55 | 62.92 | 92.70 | 25.85 | 96.64 | 83.33 | 99.10 |
| Occlusion-VPMI-GRPO | 47.98 | 91.05 | 57.12 | 92.90 | 60.28 | 92.06 | 23.14 | 95.94 | 82.61 | 99.46 |
| CausalDDx-GRPO-only (ontology) (0.25, 0) | 53.53 | 92.64 | 49.82 | 89.84 | 63.30 | 93.12 | 8.72 | 77.97 | 83.87 | 99.46 |
| CausalDDx-v1 (0.25, 0.015) | 52.25 | 91.00 | 57.84 | 92.81 | 62.05 | 92.40 | 21.44 | 94.27 | 85.42 | 99.28 |
| CausalDDx T025 obs (0.25, 0.045) | 52.09 | 91.09 | 58.68 | 93.07 | 61.39 | 92.12 | 27.89 | 96.47 | 85.42 | 99.28 |
| CausalDDx T025 hybrid (0.25, 0.025) | 51.74 | 91.67 | 58.67 | 93.24 | 62.39 | 92.69 | 23.51 | 95.23 | 85.42 | 99.28 |
| CausalDDx-GRPO-only (original) (0.25, 0) | 47.74 | 94.63 | 57.38 | 92.91 | 64.06 | 93.37 | 15.56 | 91.25 | 83.87 | 99.46 |
| CausalDDx T026 anchored hybrid (0.25, 0.020) | 48.33 | 94.34 | 54.48 | 91.78 | 63.25 | 92.99 | 11.70 | 87.39 | 82.98 | 99.28 |
| CausalDDx T026 anchored hybrid (0.25, 0.040) | 52.15 | 92.26 | 51.67 | 90.60 | 63.16 | 92.97 | 9.52 | 82.06 | 83.87 | 99.46 |

| Policy (λ_proc, λ_cf) | FActScore All | Absent | Present | CoT Flip Rate All | Absent | Present | Visual ΔP All | Absent Injection | Present Erasure | Blind Win Rate | Clinical Score (1–5) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 79.83 | 85.17 | 56.56 | 47.59 | 55.79 | 7.46 | — | — | — | — | — |
| Occlusion-VPMI-GRPO | 59.34 | 84.16 | 47.06 | 23.65 | 17.04 | 33.13 | — | — | — | — | — |
| CausalDDx-GRPO-only (ontology) (0.25, 0) | 84.89 | 88.82 | 64.58 | 35.70 | 36.08 | 14.29 | -1.92 | -1.83 | -0.27 | — | — |
| CausalDDx-v1 (0.25, 0.015) | 82.87 | 87.36 | 59.04 | 23.29 | 22.51 | 46.15 | 0.07 | 1.16 | 1.92 | 26.18 | 3.14 |
| CausalDDx T025 obs (0.25, 0.045) | 84.89 | 87.11 | 62.62 | 18.99 | 18.58 | 100.00 | 0.70 | 1.48 | -36.42 | — | — |
| CausalDDx T025 hybrid (0.25, 0.025) | 85.57 | 88.61 | 67.07 | 0.25 | 0.00 | 8.33 | 0.91 | 1.36 | -0.47 | — | — |
| CausalDDx-GRPO-only (original) (0.25, 0) | 88.07 | 91.14 | 59.49 | 38.99 | — | — | — | — | — | — | — |
| CausalDDx T026 anchored hybrid (0.25, 0.020) | — | — | — | — | — | — | — | — | — | — | — |
| CausalDDx T026 anchored hybrid (0.25, 0.040) | — | — | — | — | — | — | — | — | — | — | — |

#### Head-to-head changes in percentage points

| Endpoint | Hybrid 0.020 − CausalDDx-GRPO-only (ontology) | Hybrid 0.020 − Outcome-GRPO | Hybrid 0.020 − CausalDDx-GRPO-only (original) | Hybrid 0.040 − CausalDDx-GRPO-only (ontology) | Hybrid 0.040 − Outcome-GRPO | Hybrid 0.040 − CausalDDx-GRPO-only (original) |
| --- | --- | --- | --- | --- | --- | --- |
| Derm7pt BAcc | -2.85 | -0.42 | -1.93 | -7.28 | -4.86 | -6.37 |
| Derm7pt Mal. Sens. | -4.95 | -2.97 | -0.99 | -2.97 | -0.99 | +0.99 |
| DDI BAcc | +3.01 | +2.23 | +1.11 | +2.78 | +2.01 | +0.89 |
| DDI Mal. Sens. | -0.58 | +1.17 | -6.43 | +0.00 | +1.75 | -5.85 |
| DDI V–VI BAcc | +2.20 | +1.47 | -2.06 | +2.20 | +1.47 | -2.06 |
| DDI V–VI Mal. Sens. | +0.00 | -2.08 | -10.42 | +0.00 | -2.08 | -10.42 |
| Fitzpatrick17k BAcc | -1.27 | -1.37 | -2.67 | -0.67 | -0.77 | -2.07 |
| Fitzpatrick17k Mal. Sens. | -3.67 | -2.53 | -6.67 | -2.67 | -1.53 | -5.67 |
| Checklist Pos. F1 | -5.20 | -5.93 | +0.58 | -1.38 | -2.11 | +4.41 |
| Checklist Neg. Spec. | +1.69 | +3.15 | -0.29 | -0.39 | +1.06 | -2.37 |
| SkinCon all Pos. F1 | +4.66 | -5.49 | -2.90 | +1.85 | -8.30 | -5.71 |
| SkinCon all Neg. Spec. | +1.94 | -1.78 | -1.14 | +0.77 | -2.95 | -2.31 |
| SkinCon seen Pos. F1 | -0.05 | +0.32 | -0.81 | -0.14 | +0.23 | -0.90 |
| SkinCon seen Neg. Spec. | -0.13 | +0.29 | -0.38 | -0.15 | +0.27 | -0.41 |
| SkinCon unseen Pos. F1 | +2.98 | -14.15 | -3.87 | +0.80 | -16.33 | -6.04 |
| SkinCon unseen Neg. Spec. | +9.42 | -9.26 | -3.87 | +4.09 | -14.59 | -9.19 |
| IU-Xray Pos. F1 | -0.89 | -0.35 | -0.89 | +0.00 | +0.54 | +0.00 |
| IU-Xray Neg. Spec. | -0.18 | +0.18 | -0.18 | +0.00 | +0.36 | +0.00 |
| MedThinkVQA Acc | -0.28 | -0.28 | -0.14 | +0.28 | +0.28 | +0.42 |

### Qwen3.5-9B

| Policy (λ_proc, λ_cf) | Derm7pt BAcc | Derm7pt Mal. Sens. | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 57.20 | 60.40 | 64.85 | 71.35 | 59.04 | 58.33 | 77.67 | 70.20 | 43.33 |
| Occlusion-VPMI-GRPO | 58.30 | 63.37 | 63.26 | 65.50 | 56.03 | 47.92 | 76.70 | 68.07 | 44.03 |
| CausalDDx-GRPO-only (ontology) (0.25, 0) | 61.58 | 67.33 | 64.13 | 74.85 | 61.01 | 66.67 | 78.87 | 74.53 | 43.19 |
| CausalDDx-v1 (0.25, 0.045) | 63.00 | 63.37 | 64.90 | 69.59 | 58.84 | 54.17 | 77.90 | 70.53 | 44.31 |
| CausalDDx T025 direct (0.25, 0.045) | 53.66 | 61.39 | 64.18 | 69.59 | 59.16 | 54.17 | 77.77 | 70.40 | 44.03 |
| CausalDDx T025 direct (0.25, 0.030) | 55.60 | 65.35 | 65.58 | 67.25 | 58.65 | 50.00 | 77.87 | 68.00 | 43.06 |
| CausalDDx T026 anchored direct (0.25, 0.045) | 55.24 | 64.36 | 64.64 | 67.84 | 59.16 | 54.17 | 77.83 | 70.13 | 43.47 |
| CausalDDx T026 anchored hybrid (0.25, 0.045) | 59.61 | 58.42 | 65.17 | 67.25 | 60.10 | 54.17 | 77.60 | 68.20 | 43.47 |

| Policy (λ_proc, λ_cf) | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 61.98 | 89.21 | 62.85 | 94.42 | 65.59 | 93.58 | 28.28 | 97.44 | 86.02 | 99.64 |
| Occlusion-VPMI-GRPO | 64.94 | 82.09 | 57.85 | 92.08 | 60.83 | 91.23 | 28.37 | 95.15 | 87.23 | 99.64 |
| CausalDDx-GRPO-only (ontology) (0.25, 0) | 58.00 | 93.90 | 64.52 | 95.30 | 67.13 | 94.50 | 28.57 | 98.17 | 86.02 | 99.64 |
| CausalDDx-v1 (0.25, 0.045) | 59.85 | 92.35 | 62.08 | 94.11 | 64.98 | 93.35 | 28.97 | 96.83 | 88.42 | 99.64 |
| CausalDDx T025 direct (0.25, 0.045) | 57.24 | 93.03 | 62.08 | 93.99 | 64.80 | 93.20 | 31.05 | 96.87 | 87.50 | 99.46 |
| CausalDDx T025 direct (0.25, 0.030) | 59.02 | 92.79 | 62.72 | 94.40 | 65.33 | 93.62 | 31.96 | 97.23 | 88.42 | 99.64 |
| CausalDDx T026 anchored direct (0.25, 0.045) | 58.83 | 92.26 | 62.15 | 93.96 | 65.04 | 93.21 | 29.91 | 96.69 | 88.42 | 99.64 |
| CausalDDx T026 anchored hybrid (0.25, 0.045) | 56.45 | 93.71 | 62.93 | 94.47 | 65.76 | 93.73 | 29.61 | 97.17 | 87.23 | 99.64 |

| Policy (λ_proc, λ_cf) | FActScore All | Absent | Present | CoT Flip Rate All | Absent | Present | Visual ΔP All | Absent Injection | Present Erasure | Blind Win Rate | Clinical Score (1–5) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 78.82 | 82.50 | 68.94 | 17.97 | 22.02 | 12.99 | — | — | — | — | — |
| Occlusion-VPMI-GRPO | 73.57 | 93.33 | 58.75 | 8.76 | 14.71 | 8.43 | — | — | — | — | — |
| CausalDDx-GRPO-only (ontology) (0.25, 0) | 80.47 | 81.45 | 76.42 | 49.87 | 63.64 | 13.76 | -1.28 | -1.56 | -0.73 | — | — |
| CausalDDx-v1 (0.25, 0.045) | 80.00 | 82.52 | 70.93 | 35.95 | 35.67 | 36.84 | 14.28 | 16.06 | 17.06 | 25.37 | 3.23 |
| CausalDDx T025 direct (0.25, 0.045) | 80.08 | 81.59 | 74.17 | 17.47 | 18.05 | 16.28 | 3.55 | 4.88 | 1.04 | — | — |
| CausalDDx T025 direct (0.25, 0.030) | 79.07 | 79.85 | 76.19 | 16.20 | 17.27 | 13.68 | 1.42 | 3.81 | -3.21 | — | — |
| CausalDDx T026 anchored direct (0.25, 0.045) | — | — | — | — | — | — | — | — | — | — | — |
| CausalDDx T026 anchored hybrid (0.25, 0.045) | — | — | — | — | — | — | — | — | — | — | — |

#### Head-to-head changes in percentage points

| Endpoint | Direct 0.045 − CausalDDx-GRPO-only (ontology) | Direct 0.045 − Outcome-GRPO | Hybrid 0.045 − CausalDDx-GRPO-only (ontology) | Hybrid 0.045 − Outcome-GRPO |
| --- | --- | --- | --- | --- |
| Derm7pt BAcc | -6.34 | -1.96 | -1.97 | +2.41 |
| Derm7pt Mal. Sens. | -2.97 | +3.96 | -8.91 | -1.98 |
| DDI BAcc | +0.51 | -0.21 | +1.04 | +0.32 |
| DDI Mal. Sens. | -7.02 | -3.51 | -7.60 | -4.09 |
| DDI V–VI BAcc | -1.85 | +0.12 | -0.90 | +1.06 |
| DDI V–VI Mal. Sens. | -12.50 | -4.17 | -12.50 | -4.17 |
| Fitzpatrick17k BAcc | -1.03 | +0.17 | -1.27 | -0.07 |
| Fitzpatrick17k Mal. Sens. | -4.40 | -0.07 | -6.33 | -2.00 |
| Checklist Pos. F1 | +0.83 | -3.14 | -1.55 | -5.53 |
| Checklist Neg. Spec. | -1.65 | +3.05 | -0.19 | +4.50 |
| SkinCon all Pos. F1 | -2.37 | -0.69 | -1.59 | +0.09 |
| SkinCon all Neg. Spec. | -1.33 | -0.46 | -0.82 | +0.06 |
| SkinCon seen Pos. F1 | -2.09 | -0.55 | -1.37 | +0.17 |
| SkinCon seen Neg. Spec. | -1.29 | -0.37 | -0.77 | +0.15 |
| SkinCon unseen Pos. F1 | +1.34 | +1.63 | +1.04 | +1.33 |
| SkinCon unseen Neg. Spec. | -1.48 | -0.75 | -1.00 | -0.27 |
| IU-Xray Pos. F1 | +2.40 | +2.40 | +1.21 | +1.21 |
| IU-Xray Neg. Spec. | +0.00 | +0.00 | +0.00 | +0.00 |
| MedThinkVQA Acc | +0.28 | +0.14 | +0.28 | +0.14 |

Cells use the first structured response. Invalid responses count as errors. Values are percentages except Visual ΔP in percentage points and the 1–5 Clinical Score. Dashes indicate pending, inapplicable or unavailable estimates. DDI V–VI is nested in DDI. Derm7pt Mal. Sens. measures melanoma recall.

All four in-domain policies use the seed-2027 training stream, including Derm1M reader support. Only Derm7pt, SkinCon and IU-Xray contribute counterfactual pairs. Hybrid uses the sampled observations for diagnosis and a direct answer prefix for binary findings. T026 uses outcome and process RL through update 250. The displayed binding weights apply to updates 251–600, with an additional intact-image NLL term of weight 0.50 capped at 2.00 before weighting. T025 and T026 differ in timing, objective and margin and sometimes in prefix, coefficient or tokenization. The clinical differences do not isolate the effect of the intact loss or domain inclusion. The original MedGemma CausalDDx-GRPO-only row uses its signed historical clinical and claim aggregates. The original study did not measure its reciprocal visual comparison against Outcome-GRPO.

FActScore is precision among mapped claims. CoT Flip Rate covers eligible text edits. Visual ΔP compares the fixed-input decoder with Outcome-GRPO on jointly correct, jointly eligible cases. Polarity slices require both source signs to agree. Case sets can differ across pairs. Only v1 has archived blind ratings against Outcome-GRPO. There were no new external calls.

### Signature C1 · Leading suggestions on absent and present findings

Pending sealed inference.

### Signature C2 · Retrospective rule-out and risk escalation

Pending sealed inference.

[Clinical intervals, polarity counts, training and audit receipts](TASK-026_details.md)

## Engineering log and audit appendix

## Register the intact-image anchor and the training schedule · 2026-12-24T08:31:54Z

The four policies follow FEEDBACK/033 and the original seed-2027 order. All keep 600 optimizer updates, the same frozen reader and editor per family, and the same training prompts. Derm1M retains global reader support with weight 1 and supplies zero counterfactual edits. Steps 1 through 250 use only the process and outcome objectives. Steps 251 through 600 add binding in microbatches of two unedited, cited and placebo triplets. The margin is 0.30, the Smooth-L1 transition is 0.25 and the contrast cap is 1.00. Only the target of the placebo term is detached. The live unedited score also contributes 0.50 times its negative log likelihood capped at 2.00. The process weight is 0.25 and the flip weight is zero.

The controller specified the new study after earlier test results had been reported. These benchmarks are reused. All four settings and fourteen clinical comparisons are fixed before training. We will report every assigned policy, avoid test-set tuning and retain the prior study in full. Both MedGemma arms include the original CausalDDx-GRPO-only control (`mg4_sonly_v1`) alongside the ontology variant. The new head-to-head tables report every registered endpoint. The clinical benefit of the live anchor remains a hypothesis. The single seed cannot establish variation across training runs. Case-bootstrap intervals do not cover that source of uncertainty.

C1 reuses the original SkinCon sample with digest ab6f6bdee4d2ae9f54b32ffe69b181e95cc7edab4443d0b22496af2928c3bd1b. C1 and C2 will reuse all twelve sealed reference policies and evaluate the four new adapters only. The secondary BF16 and FP32 comparison adds two new MedGemma adapters. Each new label join requires a complete seal. The 241 cases with three absent major criteria include 229 non-melanomas and 12 melanomas. The intervention criteria are a separate definition. Retrospective thresholds do not establish safety or biopsy reduction.

TASK-024 stays paused and the paid API stays closed. Revision 459f3393571630aebbd07b0e886caa04105ada86. TASK-025 primary seal 9aaef49d33f95d10dd77effaf4cc4d0dbd052ad0a60c3939ff037e3886a539f6. Secondary seal af7ebd313569d7e2929f0f7c578f3bd3dedf847bfea84a68fd57b537786514bb.

## Verify three domain-specific edit vocabularies and the frozen prompt order · 2026-12-24T08:32:34Z

All four settings match the fixed training recipe and seed-2027 stream. Three CPU passes produced identical receipts. Checks on all 56,351 training rows, two tokenizers and two prefix modes yielded zero token mismatches and zero empty scoring spans across 225,404 trials. Each policy produced zero eligible Derm1M pairs in 108 signed probes and 108 eligible in-domain probes. These are implementation checks. We report empirical counts separately at each checkpoint. [Details](TASK-026_details.md).

## Reserve screened development comparisons before the first clinical readout · 2026-12-24T08:33:21Z

The supplementary development audit uses the previously locked image screen. It will evaluate the two fixed 600-step policies and four matched controls per backbone. The audit has no effect on the training schedule, weights, clinical panels, signature specifications or task selection. Future decisions can use development evidence independently of clinical test estimates. [Details](TASK-026_details.md).

## Start mg4_anchor_hybrid_g020 · 2026-12-24T08:33:42Z

The 70-hour guard registered mg4_anchor_hybrid_g020 at 2026-12-24T08:33:40.691307+00:00 with registered training source 459f3393571630aebbd07b0e886caa04105ada86. The launch revision is 459f3393571630aebbd07b0e886caa04105ada86. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and a binding coefficient of zero through 250, then 0.02 from 251 through 600. The intact NLL weight inside binding is 0.50. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d. [Details](TASK-026_details.md).

## mg4_anchor_hybrid_g020 step=3 elapsed=0.072h · 2026-12-24T08:38:55Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.04%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,658 tokens. Mean update time was 18.82 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING. [Details](TASK-026_details.md).

## Register the fixed development likelihood comparison · 2026-12-24T08:55:08Z

We will measure the likelihood of the correct answer on 573 screened development cases at fixed checkpoints. This supplementary check addresses whether the probability assigned to a correct answer falls during training. It cannot select a model, change the training schedule or replace a free first answer. The registered clinical evaluation and the training release are unchanged. [Details](TASK-026_details.md).

## mg4_anchor_hybrid_g020 step=106 elapsed=0.545h · 2026-12-24T09:07:18Z

Verified 106 optimizer updates and 27,136 sampled responses. Mean training accuracy was 75.56%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,663,338 tokens. Mean update time was 16.58 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-026_details.md).

## mg4_anchor_hybrid_g020 step=200 elapsed=0.964h · 2026-12-24T09:32:27Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.33%, with 8 invalid traces and 0 at the token limit. The ranks generated 3,156,331 tokens. Mean update time was 16.30 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-026_details.md).

## Measure utilization by GPU role through step 200 · 2026-12-24T09:33:02Z

On the first MedGemma run, the two dedicated rollout engines averaged 36.34% across the two cards. The shared engine averaged 75.10%, and the four policy ranks averaged 73.75%. Rank 0 spent 60.1792% of logged step time in the post-update interval, which includes waiting for the queued rollout, verifying it and reducing the metrics. [Details](TASK-026_details.md).

## mg4_anchor_hybrid_g020 step=250 elapsed=1.188h · 2026-12-24T09:45:57Z

Verified 250 optimizer updates and 64,000 sampled responses. Mean training accuracy was 76.66%, with 8 invalid traces and 0 at the token limit. The ranks generated 3,965,109 tokens. Mean update time was 16.26 seconds. Highest policy allocation was 32.90 GiB. Status RUNNING. [Details](TASK-026_details.md).

## mg4_anchor_hybrid_g020 step=251 elapsed=1.194h · 2026-12-24T09:46:39Z

Verified 251 optimizer updates and 64,256 sampled responses. Mean training accuracy was 76.71%, with 8 invalid traces and 0 at the token limit. The ranks generated 3,980,836 tokens. Mean update time was 16.26 seconds. Highest policy allocation was 32.90 GiB. Status RUNNING. [Details](TASK-026_details.md).

## mg4_anchor_hybrid_g020 step=355 elapsed=1.670h · 2026-12-24T10:14:49Z

Verified 355 optimizer updates and 90,880 sampled responses. Mean training accuracy was 77.16%, with 32 invalid traces and 0 at the token limit. The ranks generated 5,667,095 tokens. Mean update time was 16.32 seconds. Highest policy allocation was 32.90 GiB. Status RUNNING. [Details](TASK-026_details.md).

## Check the two binding loss caps for mg4_anchor_hybrid_g020 through 355 · 2026-12-24T10:20:12Z

At updates 251–355 of mg4_anchor_hybrid_g020, the intact negative log likelihood exceeded 2 nats in 1578/2353 (67.06%) diagnosis pairs and 45/9271 (0.49%) finding pairs. All three score derivatives of the binding loss were zero for 1177/2353 (50.02%) diagnosis pairs and 36/9271 (0.39%) finding pairs. These training-only results describe the reach of the auxiliary objective. They do not establish clinical benefit or harm. [Details](TASK-026_details.md).

## mg4_anchor_hybrid_g020 step=400 elapsed=1.876h · 2026-12-24T10:27:06Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.39%, with 32 invalid traces and 0 at the token limit. The ranks generated 6,390,194 tokens. Mean update time was 16.33 seconds. Highest policy allocation was 32.90 GiB. Status RUNNING. [Details](TASK-026_details.md).

## Check the two binding loss caps for mg4_anchor_hybrid_g020 through 400 · 2026-12-24T10:28:09Z

At updates 251–400 of mg4_anchor_hybrid_g020, the intact negative log likelihood exceeded 2 nats in 2397/3422 (70.05%) diagnosis pairs and 66/13244 (0.50%) finding pairs. All three score derivatives of the binding loss were zero for 1699/3422 (49.65%) diagnosis pairs and 46/13244 (0.35%) finding pairs. These training-only results describe the reach of the auxiliary objective. They do not establish clinical benefit or harm. [Details](TASK-026_details.md).

## Register the matched training diagnosis context replay · 2026-12-24T10:37:26Z

The first two binding updates of mg4_anchor_hybrid_g020 yielded 46 assigned training diagnosis pairs from seven prompt occurrences. In every pair the sampled differential contained the correct label string. None of the observation prefixes contained it. The binding prefix skipped 14 to 19 tokens before the same scored label tokens. This prompted an exploratory comparison of fixed contexts on unchanged training images. No scores from this replay have been observed. [Details](TASK-026_details.md).

## mg4_anchor_hybrid_g020 step=504 elapsed=2.352h · 2026-12-24T10:55:48Z

Verified 504 optimizer updates and 129,024 sampled responses. Mean training accuracy was 77.57%, with 32 invalid traces and 0 at the token limit. The ranks generated 8,056,687 tokens. Mean update time was 16.35 seconds. Highest policy allocation was 32.90 GiB. Status RUNNING. [Details](TASK-026_details.md).

## Match training prompts and intact answer contexts for mg4_anchor_hybrid_g020 through 504 · 2026-12-24T11:00:47Z

Of 186 matched Derm7pt diagnosis prompts for mg4_anchor_hybrid_g020, 157 had higher intact answer NLL in updates 378–504 than in updates 251–377. The prompt-weighted mean changed from 77.365 to 157.572 nats. On those same prompts, the correct fraction across all sampled training answers went from 88.46% to 93.30%. This is an exploratory training comparison. It cannot establish clinical efficacy or identify an effect of the anchor. [Details](TASK-026_details.md).

## mg4_anchor_hybrid_g020 step=600 elapsed=2.788h · 2026-12-24T11:21:56Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 77.86%, with 32 invalid traces and 0 at the token limit. The ranks generated 9,602,300 tokens. Mean update time was 16.34 seconds. Highest policy allocation was 32.91 GiB. Status COMPLETED. [Details](TASK-026_details.md).

## Start mg4_anchor_hybrid_g020 clinical evaluation · 2026-12-24T11:22:21Z

Seven physical GPUs are processing eight logical evaluation shards for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-026_details.md).

## Check the two binding loss caps for mg4_anchor_hybrid_g020 through 600 · 2026-12-24T11:23:32Z

At updates 251–600 of mg4_anchor_hybrid_g020, the intact negative log likelihood exceeded 2 nats in 6279/8253 (76.08%) diagnosis pairs and 156/30819 (0.51%) finding pairs. All three score derivatives of the binding loss were zero for 4308/8253 (52.20%) diagnosis pairs and 108/30819 (0.35%) finding pairs. These training-only results describe the reach of the auxiliary objective. They do not establish clinical benefit or harm. [Details](TASK-026_details.md).

## Match training prompts and intact answer contexts for mg4_anchor_hybrid_g020 through 600 · 2026-12-24T11:23:40Z

Of 247 matched Derm7pt diagnosis prompts for mg4_anchor_hybrid_g020, 217 had higher intact answer NLL in updates 426–600 than in updates 251–425. The prompt-weighted mean changed from 105.701 to 192.120 nats. On those same prompts, the correct fraction across all sampled training answers went from 88.62% to 92.75%. This is an exploratory training comparison. It cannot establish clinical efficacy or identify an effect of the anchor. [Details](TASK-026_details.md).

## Check training gradient alignment for mg4_anchor_hybrid_g020 · 2026-12-24T11:39:16Z

MedGemma CausalDDx T026 hybrid 0.020. On the 34 fixed training cases at update 600, the median ratio of cited to placebo LoRA gradient norms was 56.543. A ratio between four and twenty accounted for 9.66% of the defined case-weighted mass. Under direct differentiation of the losses, an intact term increased the leave-one-case-out derivative on 3 cases and decreased it on 31. The mean change was 0.64898. These derivatives describe the direction at the saved parameters. They do not measure the effect of a training intervention on clinical accuracy. [Details](TASK-026_details.md).

## Replay training diagnosis contexts for mg4_anchor_hybrid_g020 · 2026-12-24T11:43:36Z

For mg4_anchor_hybrid_g020, 70 assigned training diagnosis pairs came from 10 prompt occurrences. The sampled differential contained the literal target on 70 pairs. Mean answer NLL changed by -77.2234 nats over 70 pairs for the sampled path relative to the observation prefix, and by +72.2785 nats over 70 pairs when replacing the target string in a re-encoded differential. These are conditional training measurements with no role in selection. [Details](TASK-026_details.md).

## Repeat the diagnosis context scores on different devices for mg4_anchor_hybrid_g020 · 2026-12-24T11:45:41Z

For mg4_anchor_hybrid_g020, repeating the training diagnosis replay on different physical devices changed 0 of 2940 stored option or target scores. The maximum absolute difference was 0 nats. We observed 0 changes to the set of highest-scoring candidates and 0 score crossings of 2 nats. Exactly 6 of six repeated output files were byte-identical. [Details](TASK-026_details.md).

## Verify first answers for mg4_anchor_hybrid_g020 · 2026-12-24T11:49:07Z

MedGemma-4B with CausalDDx-Anchor-hybrid-020-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 190 invalid responses and the structured prompt yielded 1. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-026_details.md).

## Start mg4_anchor_hybrid_g040 · 2026-12-24T11:49:32Z

The 70-hour guard registered mg4_anchor_hybrid_g040 at 2026-12-24T11:49:29.492860+00:00 with registered training source 459f3393571630aebbd07b0e886caa04105ada86. The launch revision is 459f3393571630aebbd07b0e886caa04105ada86. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and a binding coefficient of zero through 250, then 0.04 from 251 through 600. The intact NLL weight inside binding is 0.50. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d. [Details](TASK-026_details.md).

## Pair clinical outcomes for mg4_anchor_hybrid_g020 · 2026-12-24T11:50:11Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 72662a2ae3e6403ab5caa056826b34a7ed5238b0de6af248735592825487edac. [Details](TASK-026_details.md).

## mg4_anchor_hybrid_g040 step=3 elapsed=0.052h · 2026-12-24T11:53:32Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.17%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,620 tokens. Mean update time was 18.84 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING. [Details](TASK-026_details.md).

## Locate repeated diagnostic labels in saved training responses for mg4_anchor_hybrid_g020 · 2026-12-24T12:02:11Z

For mg4_anchor_hybrid_g020, the first literal class in the differential agreed with the final answer in 160 of 160 sampled Derm7pt training diagnoses. This included 42 of 42 incorrect completions. The differential named more than one distinct class in 0 draws. We found 0 earlier mentions, 160 aligned pairs and 160 usable pairs. The retained first and final label tokens were identical in 0 pairs. Mean sampled negative log likelihood for the whole emitted label was 0.17756 nats in the differential and 7.5251e-08 in the final answer. [Details](TASK-026_details.md).

## Register training-only visual edits at the first and final diagnosis mentions · 2026-12-24T12:10:50Z

The first recorded MedGemma training sample repeated its first named class on all 160 outputs, including 42 wrong ones. We will check how the assigned latent edits affect the emitted label when it first occurs in the differential and when it recurs in the answer. This is an exploratory training analysis motivated by the saved token audit. The analyses share prompts and do not constitute independent evidence. There is no change to training, clinical evaluation or selection. [Details](TASK-026_details.md).

## mg4_anchor_hybrid_g040 step=107 elapsed=0.527h · 2026-12-24T12:21:58Z

Verified 107 optimizer updates and 27,392 sampled responses. Mean training accuracy was 75.52%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,678,289 tokens. Mean update time was 16.48 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-026_details.md).

## mg4_anchor_hybrid_g040 step=200 elapsed=0.939h · 2026-12-24T12:46:45Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.41%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,153,390 tokens. Mean update time was 16.21 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-026_details.md).

## mg4_anchor_hybrid_g040 step=250 elapsed=1.161h · 2026-12-24T13:00:07Z

Verified 250 optimizer updates and 64,000 sampled responses. Mean training accuracy was 76.79%, with 3 invalid traces and 0 at the token limit. The ranks generated 3,962,011 tokens. Mean update time was 16.16 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-026_details.md).

## mg4_anchor_hybrid_g040 step=251 elapsed=1.167h · 2026-12-24T13:00:50Z

Verified 251 optimizer updates and 64,256 sampled responses. Mean training accuracy was 76.83%, with 3 invalid traces and 0 at the token limit. The ranks generated 3,977,728 tokens. Mean update time was 16.16 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-026_details.md).

## Compare all pre-binding training draws on mg4 · 2026-12-24T13:01:00Z

We paired all 64,000 warmup draws in mg4_anchor_hybrid_g020 (left) and mg4_anchor_hybrid_g040 (right) by update, rank, prompt occurrence and draw. The two inputs matched on all 8,000 ordered prompt occurrences, supervised initialization, recipe stream, seed and code. The auxiliary binding weight was zero throughout. The ordered concept and polarity lists differed for 4,386 draws, including 4,140 where the difference persisted after ignoring order. The correctness flag disagreed for 982 draws. The first difference in ordered signs occurred at update 1 and the first difference in correctness at update 3. Correct responses totalled 49,065 and 49,143, with 8 and 3 format failures respectively. [Details](TASK-026_details.md).

## mg4_anchor_hybrid_g040 step=354 elapsed=1.640h · 2026-12-24T13:28:49Z

Verified 354 optimizer updates and 90,624 sampled responses. Mean training accuracy was 77.11%, with 4 invalid traces and 1 at the token limit. The ranks generated 5,648,376 tokens. Mean update time was 16.26 seconds. Highest policy allocation was 33.91 GiB. Status RUNNING. [Details](TASK-026_details.md).

## mg4_anchor_hybrid_g040 step=400 elapsed=1.849h · 2026-12-24T13:41:23Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.36%, with 4 invalid traces and 1 at the token limit. The ranks generated 6,385,537 tokens. Mean update time was 16.27 seconds. Highest policy allocation was 33.91 GiB. Status RUNNING. [Details](TASK-026_details.md).

## Check the two binding loss caps for mg4_anchor_hybrid_g040 through 400 · 2026-12-24T13:42:29Z

At updates 251–400 of mg4_anchor_hybrid_g040, the intact negative log likelihood exceeded 2 nats in 2108/3334 (63.23%) diagnosis pairs and 54/13230 (0.41%) finding pairs. All three score derivatives of the binding loss were zero for 1469/3334 (44.06%) diagnosis pairs and 43/13230 (0.33%) finding pairs. These training-only results describe the reach of the auxiliary objective. They do not establish clinical benefit or harm. [Details](TASK-026_details.md).

## mg4_anchor_hybrid_g040 step=506 elapsed=2.323h · 2026-12-24T14:09:49Z

Verified 506 optimizer updates and 129,536 sampled responses. Mean training accuracy was 77.44%, with 4 invalid traces and 1 at the token limit. The ranks generated 8,075,360 tokens. Mean update time was 16.22 seconds. Highest policy allocation was 33.91 GiB. Status RUNNING. [Details](TASK-026_details.md).

## mg4_anchor_hybrid_g040 step=600 elapsed=2.747h · 2026-12-24T14:35:15Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 77.66%, with 4 invalid traces and 1 at the token limit. The ranks generated 9,572,578 tokens. Mean update time was 16.22 seconds. Highest policy allocation was 33.91 GiB. Status COMPLETED. [Details](TASK-026_details.md).

## Start mg4_anchor_hybrid_g040 clinical evaluation · 2026-12-24T14:35:43Z

Seven physical GPUs are processing eight logical evaluation shards for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-026_details.md).

## Pin six MedGemma development adapters · 2026-12-24T14:36:22Z

Six step-600 adapters are committed under e5605563b8dab22a42b72fe0bdf7d12989a96a288864dff51d10d793b396ebb8. Four supply sealed answers to the same 1,840 screened development questions, verified byte for byte. Two will run new inference. Neither a score nor a prediction determined the roster. [Details](TASK-026_details.md).

## Match training prompts and intact answer contexts for mg4_anchor_hybrid_g040 through 600 · 2026-12-24T14:37:19Z

Of 229 matched Derm7pt diagnosis prompts for mg4_anchor_hybrid_g040, 47 had higher intact answer NLL in updates 426–600 than in updates 251–425. The prompt-weighted mean changed from 48.838 to 1.443 nats. On those same prompts, the correct fraction across all sampled training answers went from 88.74% to 92.29%. This is an exploratory training comparison. It cannot establish clinical efficacy or identify an effect of the anchor. [Details](TASK-026_details.md).

## Locate repeated diagnostic labels in saved training responses for mg4_anchor_hybrid_g040 · 2026-12-24T14:37:36Z

For mg4_anchor_hybrid_g040, the first literal class in the differential agreed with the final answer in 160 of 160 sampled Derm7pt training diagnoses. This included 37 of 37 incorrect completions. The differential named more than one distinct class in 0 draws. We found 0 earlier mentions, 160 aligned pairs and 160 usable pairs. The retained first and final label tokens were identical in 0 pairs. Mean sampled negative log likelihood for the whole emitted label was 0.079685 nats in the differential and 9.0813e-06 in the final answer. [Details](TASK-026_details.md).

## Check the two binding loss caps for mg4_anchor_hybrid_g040 through 600 · 2026-12-24T14:37:49Z

At updates 251–600 of mg4_anchor_hybrid_g040, the intact negative log likelihood exceeded 2 nats in 2604/7888 (33.01%) diagnosis pairs and 109/30790 (0.35%) finding pairs. All three score derivatives of the binding loss were zero for 1852/7888 (23.48%) diagnosis pairs and 81/30790 (0.26%) finding pairs. These training-only results describe the reach of the auxiliary objective. They do not establish clinical benefit or harm. [Details](TASK-026_details.md).

## Check training gradient alignment for mg4_anchor_hybrid_g040 · 2026-12-24T14:56:51Z

MedGemma CausalDDx T026 hybrid 0.040. On the 34 fixed training cases at update 600, the median ratio of cited to placebo LoRA gradient norms was 17.042. A ratio between four and twenty accounted for 7.34% of the defined case-weighted mass. Under direct differentiation of the losses, an intact term increased the leave-one-case-out derivative on 14 cases and decreased it on 20. The mean change was -7.4163. These derivatives describe the direction at the saved parameters. They do not measure the effect of a training intervention on clinical accuracy. [Details](TASK-026_details.md).

## Verify the fixed development likelihood changes for MedGemma · 2026-12-24T15:00:19Z

On the screened MedGemma development inputs, the mean change in direct answer span negative log likelihood from step 250 to 600 was CausalDDx hybrid 0.020 +89.5520, +0.7301, +0.5970 and CausalDDx hybrid 0.040 +4.2497, +0.6320, +0.0776 nats, respectively for Derm7pt, SkinCon and IU-Xray. A negative value indicates higher likelihood for the correct answer. These fixed-prefix comparisons have no role in selection or in the free first-answer clinical scorecard. [Details](TASK-026_details.md).

## Replay training diagnosis contexts for mg4_anchor_hybrid_g040 · 2026-12-24T15:01:40Z

For mg4_anchor_hybrid_g040, 71 assigned training diagnosis pairs came from 9 prompt occurrences. The sampled differential contained the literal target on 71 pairs. Mean answer NLL changed by -11.7641 nats over 71 pairs for the sampled path relative to the observation prefix, and by +29.1961 nats over 71 pairs when replacing the target string in a re-encoded differential. These are conditional training measurements with no role in selection. [Details](TASK-026_details.md).

## Verify first answers for mg4_anchor_hybrid_g040 · 2026-12-24T15:03:24Z

MedGemma-4B with CausalDDx-Anchor-hybrid-040-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,086 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-026_details.md).

## Start q9_anchor_direct_g045 · 2026-12-24T15:03:54Z

The 70-hour guard registered q9_anchor_direct_g045 at 2026-12-24T15:03:52.411177+00:00 with registered training source 459f3393571630aebbd07b0e886caa04105ada86. The launch revision is 459f3393571630aebbd07b0e886caa04105ada86. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and a binding coefficient of zero through 250, then 0.045 from 251 through 600. The intact NLL weight inside binding is 0.50. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f. [Details](TASK-026_details.md).

## Check counterfactual training edits at two diagnosis mentions on mg4 · 2026-12-24T15:04:20Z

This exploratory check reuses the original training image tokens, signed assignments and frozen editor. All three image conditions within a row share exactly the same language input. The first occurrence and the final answer preserve their sampled text. The two constructed alternatives restrict the context to the answer tag or the sampled observations and the answer tag. The label is the emitted correct diagnosis. No model update or policy selection used these results. [Details](TASK-026_details.md).

## Pair clinical outcomes for mg4_anchor_hybrid_g040 · 2026-12-24T15:04:36Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 721f284dee395149b4ce3ffbc85fd710bcaeef634e2e305b1bd50abb9d16354e. [Details](TASK-026_details.md).

## q9_anchor_direct_g045 step=3 elapsed=0.072h · 2026-12-24T15:08:57Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.25%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,490 tokens. Mean update time was 21.15 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING. [Details](TASK-026_details.md).

## q9_anchor_direct_g045 step=103 elapsed=0.546h · 2026-12-24T15:37:19Z

Verified 103 optimizer updates and 26,368 sampled responses. Mean training accuracy was 79.63%, with 0 invalid traces and 0 at the token limit. The ranks generated 1,569,426 tokens. Mean update time was 17.18 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-026_details.md).

## Queue the two first-mention policies under FEEDBACK/035 · 2026-12-24T15:59:35Z

Both Qwen runs, their clinical panels and all TASK-026 Part C checks retain priority. We queued TASK-027 for MedGemma and Qwen in that order. TASK-024 remains staged and paused pending explicit release. TASK-018 stays closed with zero spend. [Details](TASK-026_details.md).

## q9_anchor_direct_g045 step=200 elapsed=0.996h · 2026-12-24T16:04:16Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 81.20%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,056,401 tokens. Mean update time was 16.93 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-026_details.md).

## q9_anchor_direct_g045 step=250 elapsed=1.224h · 2026-12-24T16:18:01Z

Verified 250 optimizer updates and 64,000 sampled responses. Mean training accuracy was 81.41%, with 3 invalid traces and 0 at the token limit. The ranks generated 3,832,579 tokens. Mean update time was 16.83 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-026_details.md).

## q9_anchor_direct_g045 step=251 elapsed=1.228h · 2026-12-24T16:18:35Z

Verified 251 optimizer updates and 64,256 sampled responses. Mean training accuracy was 81.44%, with 3 invalid traces and 0 at the token limit. The ranks generated 3,848,277 tokens. Mean update time was 16.82 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-026_details.md).

## Check the queued first-mention implementation on archived training queues · 2026-12-24T16:24:18Z

We tested the queued TASK-027 implementation in an isolated worktree. TASK-026 retains priority through both Qwen clinical evaluations, reciprocal interventions, C1, C2 and the arithmetic check. Its active revision 459f3393571630aebbd07b0e886caa04105ada86 is unchanged. The new training jobs have not started. The seven-card configuration and zero paid API spend remain in force. [Details](TASK-026_details.md).

## q9_anchor_direct_g045 step=356 elapsed=1.703h · 2026-12-24T16:46:45Z

Verified 356 optimizer updates and 91,136 sampled responses. Mean training accuracy was 81.89%, with 6 invalid traces and 0 at the token limit. The ranks generated 5,468,521 tokens. Mean update time was 16.65 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-026_details.md).

## Acknowledge the three standalone specialty benchmarks · 2026-12-24T16:55:51Z

FEEDBACK-036 permanently retires the previous cross-specialty matrix and OmniMedVQA. The TASK-024 queue entry records its supersession. The earlier acquisition record is preserved unchanged. [Details](TASK-026_details.md).

## Freeze the RFMiD vocabulary before acquiring test references · 2026-12-24T16:57:12Z

The RFMiD selection rule is now frozen. We used only the 1,920-row Training_Set CSV at ctmedtech/RFMID revision 16ee0cf528e9cb6ec38a6d7b1f3e4580172bc1da. Its 45 independent binary columns are explicit. The first training Parquet schema inspected at bumbledeep/rfmid exposes image, Disease_Risk and one string label field. We chose the named CSV to preserve all original findings. No test image or test reference has yet been acquired. [Details](TASK-026_details.md).

## q9_anchor_direct_g045 step=400 elapsed=1.904h · 2026-12-24T16:58:54Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 82.20%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,149,269 tokens. Mean update time was 16.63 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-026_details.md).

## Check the two binding loss caps for q9_anchor_direct_g045 through 400 · 2026-12-24T17:00:00Z

At updates 251–400 of q9_anchor_direct_g045, the intact negative log likelihood exceeded 2 nats in 14/4389 (0.32%) diagnosis pairs and 5/13561 (0.04%) finding pairs. All three score derivatives of the binding loss were zero for 14/4389 (0.32%) diagnosis pairs and 2/13561 (0.01%) finding pairs. These training-only results describe the reach of the auxiliary objective. They do not establish clinical benefit or harm. [Details](TASK-026_details.md).

## q9_anchor_direct_g045 step=506 elapsed=2.377h · 2026-12-24T17:27:17Z

Verified 506 optimizer updates and 129,536 sampled responses. Mean training accuracy was 82.58%, with 6 invalid traces and 0 at the token limit. The ranks generated 7,762,913 tokens. Mean update time was 16.51 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-026_details.md).

## q9_anchor_direct_g045 step=600 elapsed=2.796h · 2026-12-24T17:52:25Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 82.91%, with 6 invalid traces and 0 at the token limit. The ranks generated 9,198,419 tokens. Mean update time was 16.43 seconds. Highest policy allocation was 42.23 GiB. Status COMPLETED. [Details](TASK-026_details.md).

## Start q9_anchor_direct_g045 clinical evaluation · 2026-12-24T17:52:44Z

Seven physical GPUs are processing eight logical evaluation shards for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-026_details.md).

## Match training prompts and intact answer contexts for q9_anchor_direct_g045 through 600 · 2026-12-24T17:54:10Z

Of 301 matched Derm7pt diagnosis prompts for q9_anchor_direct_g045, 42 had higher intact answer NLL in updates 426–600 than in updates 251–425. The prompt-weighted mean changed from 0.114 to 0.043 nats. On those same prompts, the correct fraction across all sampled training answers went from 97.06% to 99.00%. This is an exploratory training comparison. It cannot establish clinical efficacy or identify an effect of the anchor. [Details](TASK-026_details.md).

## Check the two binding loss caps for q9_anchor_direct_g045 through 600 · 2026-12-24T17:54:24Z

At updates 251–600 of q9_anchor_direct_g045, the intact negative log likelihood exceeded 2 nats in 25/10336 (0.24%) diagnosis pairs and 8/31867 (0.03%) finding pairs. All three score derivatives of the binding loss were zero for 24/10336 (0.23%) diagnosis pairs and 3/31867 (0.01%) finding pairs. These training-only results describe the reach of the auxiliary objective. They do not establish clinical benefit or harm. [Details](TASK-026_details.md).

## Locate repeated diagnostic labels in saved training responses for q9_anchor_direct_g045 · 2026-12-24T17:54:36Z

For q9_anchor_direct_g045, the first literal class in the differential agreed with the final answer in 160 of 160 sampled Derm7pt training diagnoses. This included 15 of 15 incorrect completions. The differential named more than one distinct class in 0 draws. We found 0 earlier mentions, 160 aligned pairs and 160 usable pairs. The retained first and final label tokens were identical in 0 pairs. Mean sampled negative log likelihood for the whole emitted label was 0.041387 nats in the differential and 1.5818e-06 in the final answer. [Details](TASK-026_details.md).

## Check training gradient alignment for q9_anchor_direct_g045 · 2026-12-24T18:09:22Z

Qwen CausalDDx T026 direct 0.045. On the 34 fixed training cases at update 600, the median ratio of cited to placebo LoRA gradient norms was 1.2667e+05. A ratio between four and twenty accounted for 6.62% of the defined case-weighted mass. Under direct differentiation of the losses, an intact term increased the leave-one-case-out derivative on 33 cases and decreased it on 1. The mean change was -0.049147. These derivatives describe the direction at the saved parameters. They do not measure the effect of a training intervention on clinical accuracy. [Details](TASK-026_details.md).

## Replay training diagnosis contexts for q9_anchor_direct_g045 · 2026-12-24T18:13:51Z

For q9_anchor_direct_g045, 88 assigned training diagnosis pairs came from 11 prompt occurrences. The sampled differential contained the literal target on 88 pairs. Mean answer NLL changed by -0.0099 nats over 88 pairs for the sampled path relative to the observation prefix, and by +0.1429 nats over 88 pairs when replacing the target string in a re-encoded differential. These are conditional training measurements with no role in selection. [Details](TASK-026_details.md).

## Audit gradient scale and case influence for Qwen3.5-9B direct 0.045 · 2026-12-24T18:15:26Z

For Qwen3.5-9B direct 0.045 at step 600, a single training case contributed 99.875% of the sum of absolute changes in the 34 fixed directional derivatives. The mean change was -0.049147, with 33 increases and 1 decreases. Omitting each contribution once gave means from -0.050662 to 6.3467e-05. The median cited-to-placebo gradient norm ratio was 1.2667e+05 over all cases and 14.906 among the 8 cases with an active contrast term. These local measurements do not establish clinical benefit. [Details](TASK-026_details.md).

## Repeat the diagnosis context scores on different devices for q9_anchor_direct_g045 · 2026-12-24T18:16:02Z

For q9_anchor_direct_g045, repeating the training diagnosis replay on different physical devices changed 0 of 3696 stored option or target scores. The maximum absolute difference was 0 nats. We observed 0 changes to the set of highest-scoring candidates and 0 score crossings of 2 nats. Exactly 6 of six repeated output files were byte-identical. [Details](TASK-026_details.md).

## Verify first answers for q9_anchor_direct_g045 · 2026-12-24T18:18:23Z

Qwen3.5-9B with CausalDDx-Anchor-direct-045-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 928 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-026_details.md).

## Start q9_anchor_hybrid_g045 · 2026-12-24T18:18:49Z

The 70-hour guard registered q9_anchor_hybrid_g045 at 2026-12-24T18:18:47.431229+00:00 with registered training source 459f3393571630aebbd07b0e886caa04105ada86. The launch revision is 459f3393571630aebbd07b0e886caa04105ada86. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and a binding coefficient of zero through 250, then 0.045 from 251 through 600. The intact NLL weight inside binding is 0.50. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f. [Details](TASK-026_details.md).

## Pair clinical outcomes for q9_anchor_direct_g045 · 2026-12-24T18:19:13Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 a133dd6115703b1ecd32f519d6cd5e41dd027be56814c8c51b4aa2a46536a81b. [Details](TASK-026_details.md).

## q9_anchor_hybrid_g045 step=3 elapsed=0.060h · 2026-12-24T18:23:22Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.12%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,322 tokens. Mean update time was 21.08 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING. [Details](TASK-026_details.md).

## Fix cross-study comparisons on screened development cases · 2026-12-24T18:31:01Z

The screened development cases support direct paired comparisons between the fixed TASK-026 and TASK-027 policies. This supplement uses only completed development archives and commits the comparisons before either new development audit is scored. Training, clinical reporting and the champion decision remain separate. [Details](TASK-026_details.md).

## q9_anchor_hybrid_g045 step=103 elapsed=0.534h · 2026-12-24T18:51:36Z

Verified 103 optimizer updates and 26,368 sampled responses. Mean training accuracy was 79.66%, with 0 invalid traces and 0 at the token limit. The ranks generated 1,568,604 tokens. Mean update time was 17.17 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-026_details.md).

## Check how repeated training lesions affect the MedGemma comparison · 2026-12-24T19:02:17Z

In the exploratory MedGemma-4B training comparison, Hybrid 0.040 minus Hybrid 0.020, the change in the fraction of correct responses was -3.26 [-5.20, -1.25] percentage points when pooling all sampled responses and +0.44 [-1.33, +2.32] points when weighting lesions equally. The second interval includes zero. These are training observations from changing policies, with no use for checkpoint selection or clinical ranking. [Details](TASK-026_details.md).

## q9_anchor_hybrid_g045 step=200 elapsed=0.988h · 2026-12-24T19:18:58Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 81.20%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,051,612 tokens. Mean update time was 17.00 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-026_details.md).

## Replay both process weights on the same training mentions (initial) · 2026-12-24T19:26:07Z

A negative local credit can coexist with a positive combined advantage. The check below isolates the arithmetic of the two registered process weights on fixed training responses. It keeps the original terminal gate and uses no evaluation scores. It cannot predict how sampling, gradients or accuracy will change under retraining. [Details](TASK-026_details.md).

## q9_anchor_hybrid_g045 step=250 elapsed=1.215h · 2026-12-24T19:32:31Z

Verified 250 optimizer updates and 64,000 sampled responses. Mean training accuracy was 81.38%, with 3 invalid traces and 0 at the token limit. The ranks generated 3,824,141 tokens. Mean update time was 16.87 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-026_details.md).

## q9_anchor_hybrid_g045 step=251 elapsed=1.220h · 2026-12-24T19:33:09Z

Verified 251 optimizer updates and 64,256 sampled responses. Mean training accuracy was 81.40%, with 3 invalid traces and 0 at the token limit. The ranks generated 3,839,896 tokens. Mean update time was 16.86 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-026_details.md).

## Compare all pre-binding training draws on q9 · 2026-12-24T19:33:16Z

We paired all 64,000 warmup draws in q9_anchor_direct_g045 (left) and q9_anchor_hybrid_g045 (right) by update, rank, prompt occurrence and draw. The two inputs matched on all 8,000 ordered prompt occurrences, supervised initialization, recipe stream, seed and code. The auxiliary binding weight was zero throughout. The ordered concept and polarity lists differed for 3,010 draws, including 2,852 where the difference persisted after ignoring order. The correctness flag disagreed for 542 draws. The first difference in ordered signs occurred at update 3 and the first difference in correctness at update 3. Correct responses totalled 52,104 and 52,084, with 3 and 3 format failures respectively. [Details](TASK-026_details.md).

## q9_anchor_hybrid_g045 step=355 elapsed=1.696h · 2026-12-24T20:01:28Z

Verified 355 optimizer updates and 90,880 sampled responses. Mean training accuracy was 81.83%, with 6 invalid traces and 0 at the token limit. The ranks generated 5,441,767 tokens. Mean update time was 16.75 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-026_details.md).

## q9_anchor_hybrid_g045 step=400 elapsed=1.904h · 2026-12-24T20:13:56Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 82.12%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,139,168 tokens. Mean update time was 16.74 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-026_details.md).

## Check the two binding loss caps for q9_anchor_hybrid_g045 through 400 · 2026-12-24T20:14:52Z

At updates 251–400 of q9_anchor_hybrid_g045, the intact negative log likelihood exceeded 2 nats in 8/4323 (0.19%) diagnosis pairs and 8/13556 (0.06%) finding pairs. All three score derivatives of the binding loss were zero for 6/4323 (0.14%) diagnosis pairs and 3/13556 (0.02%) finding pairs. These training-only results describe the reach of the auxiliary objective. They do not establish clinical benefit or harm. [Details](TASK-026_details.md).

## q9_anchor_hybrid_g045 step=504 elapsed=2.377h · 2026-12-24T20:42:20Z

Verified 504 optimizer updates and 129,024 sampled responses. Mean training accuracy was 82.51%, with 6 invalid traces and 0 at the token limit. The ranks generated 7,727,892 tokens. Mean update time was 16.65 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING. [Details](TASK-026_details.md).

## q9_anchor_hybrid_g045 step=600 elapsed=2.813h · 2026-12-24T21:08:31Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 82.84%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,200,445 tokens. Mean update time was 16.60 seconds. Highest policy allocation was 42.60 GiB. Status COMPLETED. [Details](TASK-026_details.md).

## Start q9_anchor_hybrid_g045 clinical evaluation · 2026-12-24T21:08:57Z

Seven physical GPUs are processing eight logical evaluation shards for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-026_details.md).

## Pin six Qwen development adapters · 2026-12-24T21:09:22Z

Six step-600 adapters are committed under 81f07ff658a84425079782e577eb9026182e6db1f244bd23ede4553ca3cce4f1. Four supply sealed answers to the same 1,840 screened development questions, verified byte for byte. Two will run new inference. Neither a score nor a prediction determined the roster. [Details](TASK-026_details.md).

## Replay both process weights on the same training mentions (last) · 2026-12-24T21:11:18Z

A negative local credit can coexist with a positive combined advantage. The check below isolates the arithmetic of the two registered process weights on fixed training responses. It keeps the original terminal gate and uses no evaluation scores. It cannot predict how sampling, gradients or accuracy will change under retraining. [Details](TASK-026_details.md).

## Check the two binding loss caps for q9_anchor_hybrid_g045 through 600 · 2026-12-24T21:11:26Z

At updates 251–600 of q9_anchor_hybrid_g045, the intact negative log likelihood exceeded 2 nats in 20/10219 (0.20%) diagnosis pairs and 13/31877 (0.04%) finding pairs. All three score derivatives of the binding loss were zero for 15/10219 (0.15%) diagnosis pairs and 7/31877 (0.02%) finding pairs. These training-only results describe the reach of the auxiliary objective. They do not establish clinical benefit or harm. [Details](TASK-026_details.md).

## Locate repeated diagnostic labels in saved training responses for q9_anchor_hybrid_g045 · 2026-12-24T21:12:01Z

For q9_anchor_hybrid_g045, the first literal class in the differential agreed with the final answer in 160 of 160 sampled Derm7pt training diagnoses. This included 15 of 15 incorrect completions. The differential named more than one distinct class in 0 draws. We found 0 earlier mentions, 160 aligned pairs and 160 usable pairs. The retained first and final label tokens were identical in 0 pairs. Mean sampled negative log likelihood for the whole emitted label was 0.031057 nats in the differential and 1.7501e-06 in the final answer. [Details](TASK-026_details.md).

## Match training prompts and intact answer contexts for q9_anchor_hybrid_g045 through 600 · 2026-12-24T21:12:09Z

Of 274 matched Derm7pt diagnosis prompts for q9_anchor_hybrid_g045, 42 had higher intact answer NLL in updates 426–600 than in updates 251–425. The prompt-weighted mean changed from 0.023 to 0.003 nats. On those same prompts, the correct fraction across all sampled training answers went from 98.12% to 99.85%. This is an exploratory training comparison. It cannot establish clinical efficacy or identify an effect of the anchor. [Details](TASK-026_details.md).

## Compare scheduled training responses with equal lesion weights · 2026-12-24T21:13:21Z

On the same 341 training lesions, Qwen3.5-9B Hybrid 0.045 minus Direct 0.045 changed training correctness by -0.652 [-1.448, +0.060] percentage points and the fraction of responses with an assigned pair at or below the intact cap by -0.571 [-1.408, +0.187] points, with equal lesion weights. These exploratory comparisons describe one training trajectory per policy. They cannot establish clinical efficacy or isolate the contribution of any single change. [Details](TASK-026_details.md).

## Check training gradient alignment for q9_anchor_hybrid_g045 · 2026-12-24T21:29:51Z

Qwen CausalDDx T026 hybrid 0.045. On the 34 fixed training cases at update 600, the median ratio of cited to placebo LoRA gradient norms was 1.3515e+05. A ratio between four and twenty accounted for 4.96% of the defined case-weighted mass. Under direct differentiation of the losses, an intact term increased the leave-one-case-out derivative on 33 cases and decreased it on 1. The mean change was -0.044828. These derivatives describe the direction at the saved parameters. They do not measure the effect of a training intervention on clinical accuracy. [Details](TASK-026_details.md).

## Audit gradient scale and case influence for Qwen3.5-9B hybrid 0.045 · 2026-12-24T21:30:38Z

For Qwen3.5-9B hybrid 0.045 at step 600, a single training case contributed 99.829% of the sum of absolute changes in the 34 fixed directional derivatives. The mean change was -0.044828, with 33 increases and 1 decreases. Omitting each contribution once gave means from -0.04621 to 7.9252e-05. The median cited-to-placebo gradient norm ratio was 1.3515e+05 over all cases and 5.9933 among the 6 cases with an active contrast term. These local measurements do not establish clinical benefit. [Details](TASK-026_details.md).

## Verify the fixed development likelihood changes for Qwen · 2026-12-24T21:33:09Z

On the screened Qwen development inputs, the mean change in direct answer span negative log likelihood from step 250 to 600 was CausalDDx direct 0.045 +1.1757, +0.2664, +0.0058 and CausalDDx hybrid 0.045 +0.8103, +0.2084, +0.0082 nats, respectively for Derm7pt, SkinCon and IU-Xray. A negative value indicates higher likelihood for the correct answer. These fixed-prefix comparisons have no role in selection or in the free first-answer clinical scorecard. [Details](TASK-026_details.md).

## Replay training diagnosis contexts for q9_anchor_hybrid_g045 · 2026-12-24T21:34:28Z

For q9_anchor_hybrid_g045, 88 assigned training diagnosis pairs came from 11 prompt occurrences. The sampled differential contained the literal target on 88 pairs. Mean answer NLL changed by -0.0105 nats over 88 pairs for the sampled path relative to the observation prefix, and by +0.1278 nats over 88 pairs when replacing the target string in a re-encoded differential. These are conditional training measurements with no role in selection. [Details](TASK-026_details.md).

## Verify first answers for q9_anchor_hybrid_g045 · 2026-12-24T21:35:30Z

Qwen3.5-9B with CausalDDx-Anchor-hybrid-045-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 874 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-026_details.md).

## Audit seven GPU timelines through clinical inference · 2026-12-24T21:35:46Z

Across seven GPUs from 2026-12-24T08:31:54.000Z through the end of clinical inference at 2026-12-24T21:34:16.501Z, the wall-time weighted utilization was 68.25%. The four completed training windows averaged 70.33%. The overall figure includes keepalive periods and time outside the identified jobs. [Details](TASK-026_details.md).

## Separate clinical and concurrent work on the seven devices · 2026-12-24T21:36:26Z

The seven cards averaged 58.68% utilization over the four clinical windows and 74.56% during the clinical child processes themselves. The six devices outside each final shard supplied 5.11914 GPU-hours after their initial ranks exited. Named auxiliary jobs held those devices for 3.32832 GPU-hours, or 65.02% of the available time. Those jobs are reported separately below. [Details](TASK-026_details.md).

## Pair clinical outcomes for q9_anchor_hybrid_g045 · 2026-12-24T21:36:45Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 47eb117dc51382d1347dea9e11963d64e85dd17a28c501f8068d2ca90af440d8. [Details](TASK-026_details.md).

## Check counterfactual training edits at two diagnosis mentions on q9 · 2026-12-24T21:37:09Z

This exploratory check reuses the original training image tokens, signed assignments and frozen editor. All three image conditions within a row share exactly the same language input. The first occurrence and the final answer preserve their sampled text. The two constructed alternatives restrict the context to the answer tag or the sampled observations and the answer tag. The label is the emitted correct diagnosis. No model update or policy selection used these results. [Details](TASK-026_details.md).

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-24T21:37:34Z

Compare each of the four in-domain policies with Outcome-GRPO and CausalDDx-GRPO-only (ontology). Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. Existing support-only and outcome-only measurements retain their original file hashes. We retain the same 395 cases for both backbones. There is no model selection. [Details](TASK-026_details.md).

## Bind eight policies to the first structured diagnosis responses · 2026-12-24T21:38:30Z

The two new policies, ontology control and Outcome control share identical questions within each family. The frozen extraction covers 3,160 case traces. Each reference mapping agrees with the historical assignment. [Details](TASK-026_details.md).

## Verify training utilization for four matched runs · 2026-12-24T21:39:19Z

We isolated 4 training windows on seven devices. Logged wall-clock throughput ranged from 15.42 to 15.76 sampled responses per second across the four runs. Clinical and signature inference, compilation before the first update, and preemptible checks outside training are excluded from these windows. [Details](TASK-026_details.md).

## Replay training answer paths across twenty training snapshots · 2026-12-24T21:39:36Z

The saved rollout queues after updates 3, 200, 250, 251 and 400 supply updates 4, 201, 251, 252 and 401. The first two queues produced no edits. The 96 prompts shared with the prior audit matched its digest. Replaying all 160 matched prompt occurrences per policy recovers each selected training citation, the answer token sequence and the first scored position. For observation-conditioned pairs, an independent linear scan of the generated tokens located the last complete observation. All stored masked-prefix digests and scored-span lengths agreed with this reconstruction. Direct pairs had no observation-prefix receipt. The direct check compares tokenizer output with the registered path and does not observe the GPU input tensor. Every observed Derm1M claim carried unit information weight and every corresponding response had zero counterfactual pairs. [Details](TASK-026_details.md).

## Measure training agreement before and after the first binding update · 2026-12-24T21:39:48Z

Both pairs used the same registered prompt sequence through all six comparison points. At the end of warmup, the relative distance between the effective LoRA updates was 0.370129 for MedGemma and 0.263164 for Qwen. The pending training queues matched in 219 and 247 of 256 draws, respectively. This is a reproducibility check on a single seed. No training or evaluation decision depends on it. [Details](TASK-026_details.md).

## Compare training drift on the fixed prompt sequence · 2026-12-24T21:40:10Z

The four in-domain runs produced 162,049 eligible training pairs from 614,400 sampled traces. None used Derm1M. Absent injections accounted for 122,538 pairs (75.62%). Each policy saw the same 19,200 prompt occurrences. A separate scalar replay reproduced the full-domain per-step mean squared drift and all four domain contributions for each earlier policy. This analysis uses only training receipts. [Details](TASK-026_details.md).

## Seal the pure text inversion measurements · 2026-12-24T21:44:04Z

The four new policies returned 1,580 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers. [Details](TASK-026_details.md).

## Seal the own visual intervention measurements · 2026-12-24T21:48:48Z

The four new policies returned 1,580 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers. [Details](TASK-026_details.md).

## Verify development option sums at microbatch boundaries · 2026-12-24T21:58:17Z

We checked 13,752 case and snapshot combinations on the 573 screened development inputs across 24 frozen adapters. The maximum excess of the sum of the listed option scores over one was 0.06212781. All 26 excesses above 0.000001 occurred among the 3,312 combinations that crossed an eight-option batch boundary. None occurred among the 10,440 combinations within one forward call. These combinations include repeated cases across snapshots. The counts describe numerical behavior and do not estimate prevalence. [Details](TASK-026_details.md).

## Seal the full visual crossover before scoring · 2026-12-24T22:05:15Z

The eight logical ranks cover all 192 shards. Of 9,480 assigned slots, 9,480 admit interventions. The same edited tensor hashes were verified before and after each decoder change. We reproduced the control self-cell files byte for byte after restoring the old design pointer, including the original tensor hashes. The unit of inference is the lesion. Multiple decoder responses to the same case do not count as independent samples. [Details](TASK-026_details.md).

## Seal all 22,080 first answers on the screened development fold · 2026-12-24T22:06:44Z

Verified 96 logical shards and all six adapters per backbone against the input commitments. Each stored prompt matched its independently reconstructed template. The seal is 6a47330f2be1ef170146f856caf10fa219f82e12efb7e99a6d3ed20d010cac01. A separate CPU analysis can now join the frozen development references. [Details](TASK-026_details.md).
