# TASK-009 · Bound the possible benefit of correcting only unparsed answers

## Bound the possible benefit of correcting only unparsed answers · 2026-12-18T10:11:54Z

Audited 391,510 first structured answers from ten fixed policies across seven tasks. The 207 DDI V–VI questions per policy form an overlapping subgroup. No answer files, thresholds, weights or ledger entries were changed. The upper limits are arithmetic sensitivity checks, not model scores.

### What a parsing failure can explain

The primary rule leaves a missing or unrecognized answer wrong. We then compute the largest attainable score if every invalid response alone could be made correct. All parsed answers stay fixed, even when wrong. The difference in accuracy equals the invalid count divided by panel size. For other measures, we recompute the original metric on the original denominator. A correct substitution can only increase true positives or true negatives for these measures. Outcomes are never returned to the model.

The contrast below is CausalDDx minus Occlusion in percentage points. The fourth and fifth columns give the two primary rates in percent. The penultimate column grants perfect recovery to Occlusion only. The last column grants it to CausalDDx only. If the sign holds at both extremes, no subset of corrections to invalid answers alone erases that direction in these data. The endpoints are deterministic and do not quantify sampling uncertainty. Parsed errors, policy drift and model variation remain possible explanations.

| Family | Panel | Metric | CausalDDx | Occlusion | Observed difference | Only Occlusion repaired | Only CausalDDx repaired |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| q9 | Checklist | pos_f1 | 57.75 | 64.94 | -7.19 | -7.19 | -7.19 |
| q9 | Checklist | neg_spec | 93.42 | 82.09 | +11.33 | +11.33 | +11.33 |
| q9 | SkinCon | pos_f1 | 62.85 | 57.85 | +5.00 | +5.00 | +5.00 |
| q9 | SkinCon | neg_spec | 94.36 | 92.08 | +2.28 | +2.28 | +2.28 |
| q9 | IU-Xray | pos_f1 | 86.02 | 87.23 | -1.21 | -1.21 | -1.21 |
| q9 | IU-Xray | neg_spec | 99.64 | 99.64 | +0.00 | +0.00 | +0.00 |
| mg4 | Checklist | pos_f1 | 52.39 | 47.98 | +4.41 | -0.35 | +4.41 |
| mg4 | Checklist | neg_spec | 92.64 | 91.05 | +1.60 | -0.77 | +1.60 |
| mg4 | SkinCon | pos_f1 | 49.82 | 57.12 | -7.30 | -9.87 | -7.30 |
| mg4 | SkinCon | neg_spec | 89.24 | 92.90 | -3.67 | -4.34 | -3.67 |
| mg4 | IU-Xray | pos_f1 | 83.33 | 82.61 | +0.72 | +0.72 | +0.72 |
| mg4 | IU-Xray | neg_spec | 99.10 | 99.46 | -0.36 | -0.36 | -0.36 |

### Invalid answer patterns

Missing means no single nonempty answer span under the frozen parser. An unrecognized span is nonempty but lacks a unique allowed label. Capped means reaching the configured generation limit. The loop heuristic requires more than ten observation openings, a length stop, and neither a differential nor an answer opening. These counts refer only to invalid responses and can overlap. Token summaries use all first structured answers. Each family has 39,151 questions per method. The warning column also checks the nested DDI subgroup.

| Family | Method | Invalid | Missing | Unrecognized | Capped | Loop | Mean tokens | At least 1% invalid |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | SFT | 0 | 0 | 0 | 0 | 0 | 44.72 | none |
| q9 | Outcome | 1 | 0 | 1 | 0 | 0 | 44.04 | none |
| q9 | Occlusion | 1 | 1 | 0 | 1 | 1 | 45.34 | none |
| q9 | VALOR | 1 | 0 | 1 | 0 | 0 | 44.84 | none |
| q9 | CausalDDx | 0 | 0 | 0 | 0 | 0 | 45.58 | none |
| mg4 | SFT | 0 | 0 | 0 | 0 | 0 | 45.99 | none |
| mg4 | Outcome | 0 | 0 | 0 | 0 | 0 | 45.46 | none |
| mg4 | Occlusion | 364 | 364 | 0 | 364 | 0 | 69.61 | Derm7pt, Checklist, DDI, Fitzpatrick17k |
| mg4 | VALOR | 2 | 0 | 2 | 0 | 0 | 45.30 | none |
| mg4 | CausalDDx | 0 | 0 | 0 | 0 | 0 | 48.44 | none |

| Family | Method | Panel | Total | Invalid | Invalid % | Missing | Capped | Both | Loop | Median tokens | Mean tokens |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | SFT | Derm7pt | 395 | 0 | 0.00 | 0 | 0 | 0 | 0 | 98.0 | 98.32 |
| q9 | SFT | Checklist | 2765 | 0 | 0.00 | 0 | 0 | 0 | 0 | 45.0 | 45.20 |
| q9 | SFT | SkinCon | 31008 | 0 | 0.00 | 0 | 0 | 0 | 0 | 41.0 | 41.67 |
| q9 | SFT | DDI | 656 | 0 | 0.00 | 0 | 0 | 0 | 0 | 53.0 | 61.59 |
| q9 | SFT | Fitzpatrick17k | 3000 | 0 | 0.00 | 0 | 0 | 0 | 0 | 55.0 | 61.15 |
| q9 | SFT | MedThinkVQA | 720 | 0 | 0.00 | 0 | 0 | 0 | 0 | 53.5 | 60.15 |
| q9 | SFT | IU-Xray | 607 | 0 | 0.00 | 0 | 0 | 0 | 0 | 47.0 | 45.44 |
| q9 | SFT | DDI V–VI | 207 | 0 | 0.00 | 0 | 0 | 0 | 0 | 56.0 | 62.01 |
| q9 | Outcome | Derm7pt | 395 | 1 | 0.25 | 0 | 0 | 0 | 0 | 100.0 | 99.91 |
| q9 | Outcome | Checklist | 2765 | 0 | 0.00 | 0 | 0 | 0 | 0 | 45.0 | 44.91 |
| q9 | Outcome | SkinCon | 31008 | 0 | 0.00 | 0 | 0 | 0 | 0 | 41.0 | 41.67 |
| q9 | Outcome | DDI | 656 | 0 | 0.00 | 0 | 0 | 0 | 0 | 52.0 | 57.28 |
| q9 | Outcome | Fitzpatrick17k | 3000 | 0 | 0.00 | 0 | 0 | 0 | 0 | 52.0 | 54.91 |
| q9 | Outcome | MedThinkVQA | 720 | 0 | 0.00 | 0 | 0 | 0 | 0 | 48.0 | 53.73 |
| q9 | Outcome | IU-Xray | 607 | 0 | 0.00 | 0 | 0 | 0 | 0 | 47.0 | 45.42 |
| q9 | Outcome | DDI V–VI | 207 | 0 | 0.00 | 0 | 0 | 0 | 0 | 52.0 | 57.57 |
| q9 | Occlusion | Derm7pt | 395 | 1 | 0.25 | 1 | 1 | 1 | 1 | 104.0 | 105.96 |
| q9 | Occlusion | Checklist | 2765 | 0 | 0.00 | 0 | 0 | 0 | 0 | 44.0 | 44.71 |
| q9 | Occlusion | SkinCon | 31008 | 0 | 0.00 | 0 | 0 | 0 | 0 | 41.0 | 41.61 |
| q9 | Occlusion | DDI | 656 | 0 | 0.00 | 0 | 0 | 0 | 0 | 73.0 | 73.70 |
| q9 | Occlusion | Fitzpatrick17k | 3000 | 0 | 0.00 | 0 | 0 | 0 | 0 | 64.0 | 66.47 |
| q9 | Occlusion | MedThinkVQA | 720 | 0 | 0.00 | 0 | 0 | 0 | 0 | 53.0 | 61.31 |
| q9 | Occlusion | IU-Xray | 607 | 0 | 0.00 | 0 | 0 | 0 | 0 | 47.0 | 45.42 |
| q9 | Occlusion | DDI V–VI | 207 | 0 | 0.00 | 0 | 0 | 0 | 0 | 71.0 | 72.36 |
| q9 | VALOR | Derm7pt | 395 | 1 | 0.25 | 0 | 0 | 0 | 0 | 99.0 | 99.28 |
| q9 | VALOR | Checklist | 2765 | 0 | 0.00 | 0 | 0 | 0 | 0 | 45.0 | 44.94 |
| q9 | VALOR | SkinCon | 31008 | 0 | 0.00 | 0 | 0 | 0 | 0 | 41.0 | 41.67 |
| q9 | VALOR | DDI | 656 | 0 | 0.00 | 0 | 0 | 0 | 0 | 63.0 | 63.61 |
| q9 | VALOR | Fitzpatrick17k | 3000 | 0 | 0.00 | 0 | 0 | 0 | 0 | 62.0 | 62.79 |
| q9 | VALOR | MedThinkVQA | 720 | 0 | 0.00 | 0 | 0 | 0 | 0 | 51.0 | 58.35 |
| q9 | VALOR | IU-Xray | 607 | 0 | 0.00 | 0 | 0 | 0 | 0 | 47.0 | 45.42 |
| q9 | VALOR | DDI V–VI | 207 | 0 | 0.00 | 0 | 0 | 0 | 0 | 64.0 | 63.82 |
| q9 | CausalDDx | Derm7pt | 395 | 0 | 0.00 | 0 | 0 | 0 | 0 | 101.0 | 100.79 |
| q9 | CausalDDx | Checklist | 2765 | 0 | 0.00 | 0 | 0 | 0 | 0 | 45.0 | 45.05 |
| q9 | CausalDDx | SkinCon | 31008 | 0 | 0.00 | 0 | 0 | 0 | 0 | 41.0 | 41.68 |
| q9 | CausalDDx | DDI | 656 | 0 | 0.00 | 0 | 0 | 0 | 0 | 68.0 | 67.30 |
| q9 | CausalDDx | Fitzpatrick17k | 3000 | 0 | 0.00 | 0 | 0 | 0 | 0 | 68.0 | 69.49 |
| q9 | CausalDDx | MedThinkVQA | 720 | 0 | 0.00 | 0 | 0 | 0 | 0 | 65.0 | 66.36 |
| q9 | CausalDDx | IU-Xray | 607 | 0 | 0.00 | 0 | 0 | 0 | 0 | 47.0 | 45.42 |
| q9 | CausalDDx | DDI V–VI | 207 | 0 | 0.00 | 0 | 0 | 0 | 0 | 71.0 | 68.63 |
| mg4 | SFT | Derm7pt | 395 | 0 | 0.00 | 0 | 0 | 0 | 0 | 92.0 | 92.18 |
| mg4 | SFT | Checklist | 2765 | 0 | 0.00 | 0 | 0 | 0 | 0 | 47.0 | 45.44 |
| mg4 | SFT | SkinCon | 31008 | 0 | 0.00 | 0 | 0 | 0 | 0 | 43.0 | 43.39 |
| mg4 | SFT | DDI | 656 | 0 | 0.00 | 0 | 0 | 0 | 0 | 63.0 | 63.23 |
| mg4 | SFT | Fitzpatrick17k | 3000 | 0 | 0.00 | 0 | 0 | 0 | 0 | 57.0 | 60.26 |
| mg4 | SFT | MedThinkVQA | 720 | 0 | 0.00 | 0 | 0 | 0 | 0 | 54.0 | 60.93 |
| mg4 | SFT | IU-Xray | 607 | 0 | 0.00 | 0 | 0 | 0 | 0 | 45.0 | 44.21 |
| mg4 | SFT | DDI V–VI | 207 | 0 | 0.00 | 0 | 0 | 0 | 0 | 63.0 | 63.00 |
| mg4 | Outcome | Derm7pt | 395 | 0 | 0.00 | 0 | 0 | 0 | 0 | 92.0 | 91.87 |
| mg4 | Outcome | Checklist | 2765 | 0 | 0.00 | 0 | 0 | 0 | 0 | 46.0 | 45.32 |
| mg4 | Outcome | SkinCon | 31008 | 0 | 0.00 | 0 | 0 | 0 | 0 | 43.0 | 43.28 |
| mg4 | Outcome | DDI | 656 | 0 | 0.00 | 0 | 0 | 0 | 0 | 55.0 | 58.32 |
| mg4 | Outcome | Fitzpatrick17k | 3000 | 0 | 0.00 | 0 | 0 | 0 | 0 | 52.0 | 56.99 |
| mg4 | Outcome | MedThinkVQA | 720 | 0 | 0.00 | 0 | 0 | 0 | 0 | 49.0 | 55.57 |
| mg4 | Outcome | IU-Xray | 607 | 0 | 0.00 | 0 | 0 | 0 | 0 | 45.0 | 44.20 |
| mg4 | Outcome | DDI V–VI | 207 | 0 | 0.00 | 0 | 0 | 0 | 0 | 56.0 | 58.81 |
| mg4 | Occlusion | Derm7pt | 395 | 4 | 1.01 | 4 | 4 | 4 | 0 | 150.0 | 157.77 |
| mg4 | Occlusion | Checklist | 2765 | 69 | 2.50 | 69 | 69 | 69 | 0 | 65.0 | 78.39 |
| mg4 | Occlusion | SkinCon | 31008 | 217 | 0.70 | 217 | 217 | 217 | 0 | 53.0 | 62.01 |
| mg4 | Occlusion | DDI | 656 | 13 | 1.98 | 13 | 13 | 13 | 0 | 110.0 | 116.94 |
| mg4 | Occlusion | Fitzpatrick17k | 3000 | 55 | 1.83 | 55 | 55 | 55 | 0 | 107.5 | 114.42 |
| mg4 | Occlusion | MedThinkVQA | 720 | 6 | 0.83 | 6 | 6 | 6 | 0 | 97.0 | 98.48 |
| mg4 | Occlusion | IU-Xray | 607 | 0 | 0.00 | 0 | 0 | 0 | 0 | 55.0 | 54.18 |
| mg4 | Occlusion | DDI V–VI | 207 | 2 | 0.97 | 2 | 2 | 2 | 0 | 107.0 | 110.42 |
| mg4 | VALOR | Derm7pt | 395 | 2 | 0.51 | 0 | 0 | 0 | 0 | 84.0 | 85.59 |
| mg4 | VALOR | Checklist | 2765 | 0 | 0.00 | 0 | 0 | 0 | 0 | 46.0 | 45.42 |
| mg4 | VALOR | SkinCon | 31008 | 0 | 0.00 | 0 | 0 | 0 | 0 | 43.0 | 43.27 |
| mg4 | VALOR | DDI | 656 | 0 | 0.00 | 0 | 0 | 0 | 0 | 50.0 | 58.04 |
| mg4 | VALOR | Fitzpatrick17k | 3000 | 0 | 0.00 | 0 | 0 | 0 | 0 | 50.0 | 56.03 |
| mg4 | VALOR | MedThinkVQA | 720 | 0 | 0.00 | 0 | 0 | 0 | 0 | 49.0 | 54.89 |
| mg4 | VALOR | IU-Xray | 607 | 0 | 0.00 | 0 | 0 | 0 | 0 | 45.0 | 44.20 |
| mg4 | VALOR | DDI V–VI | 207 | 0 | 0.00 | 0 | 0 | 0 | 0 | 51.0 | 57.60 |
| mg4 | CausalDDx | Derm7pt | 395 | 0 | 0.00 | 0 | 0 | 0 | 0 | 102.0 | 101.89 |
| mg4 | CausalDDx | Checklist | 2765 | 0 | 0.00 | 0 | 0 | 0 | 0 | 46.0 | 45.38 |
| mg4 | CausalDDx | SkinCon | 31008 | 0 | 0.00 | 0 | 0 | 0 | 0 | 43.0 | 44.50 |
| mg4 | CausalDDx | DDI | 656 | 0 | 0.00 | 0 | 0 | 0 | 0 | 75.0 | 75.14 |
| mg4 | CausalDDx | Fitzpatrick17k | 3000 | 0 | 0.00 | 0 | 0 | 0 | 0 | 73.0 | 74.13 |
| mg4 | CausalDDx | MedThinkVQA | 720 | 0 | 0.00 | 0 | 0 | 0 | 0 | 81.0 | 72.98 |
| mg4 | CausalDDx | IU-Xray | 607 | 0 | 0.00 | 0 | 0 | 0 | 0 | 45.0 | 44.20 |
| mg4 | CausalDDx | DDI V–VI | 207 | 0 | 0.00 | 0 | 0 | 0 | 0 | 75.0 | 75.62 |

### First-answer rates and perfect-recovery limits

Only panels with invalid decisions appear here. Each entry gives the actual percentage and then the maximum if all invalid answers were correct. The arithmetic does not amend any stored decision or imply that a recoverable answer existed. The image-conditioned constrained retry is reported separately. This diagnostic does not change trace validity, joint evidence or repetition.

| Family | Method | Panel | Acc | BAcc | Macro F1 | Mal. sens. | Pos F1 | Neg. spec. |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | Outcome | Derm7pt | 74.94 → 75.19 | 57.20 → 58.25 | 55.76 → 57.17 | 60.40 → 60.40 | — | — |
| q9 | Occlusion | Derm7pt | 74.43 → 74.68 | 58.30 → 58.50 | 57.49 → 57.63 | 63.37 → 64.36 | — | — |
| q9 | VALOR | Derm7pt | 74.43 → 74.68 | 63.82 → 64.87 | 59.76 → 61.03 | 63.37 → 63.37 | — | — |
| mg4 | Occlusion | Derm7pt | 69.11 → 70.13 | 54.32 → 54.79 | 53.11 → 53.42 | 50.50 → 51.49 | — | — |
| mg4 | Occlusion | Checklist | 78.12 → 80.61 | — | 40.86 → 45.45 | — | 47.98 → 52.73 | 91.05 → 93.42 |
| mg4 | Occlusion | SkinCon | 92.13 → 92.83 | — | 23.79 → 28.43 | — | 57.12 → 59.69 | 92.90 → 93.58 |
| mg4 | Occlusion | DDI | 68.75 → 70.73 | 61.83 → 64.30 | 61.90 → 63.62 | 47.37 → 50.88 | — | — |
| mg4 | Occlusion | Fitzpatrick17k | 72.87 → 74.70 | 72.87 → 74.70 | 72.88 → 74.13 | 57.60 → 59.87 | — | — |
| mg4 | Occlusion | MedThinkVQA | 43.89 → 44.72 | — | — | — | — | — |
| mg4 | Occlusion | DDI V–VI | 72.46 → 73.43 | 58.81 → 60.89 | 59.46 → 61.27 | 33.33 → 37.50 | — | — |
| mg4 | VALOR | Derm7pt | 69.62 → 70.13 | 58.73 → 58.92 | 54.99 → 55.10 | 61.39 → 61.39 | — | — |

The aggregate SHA-256 is 2f511d0b3cb01acb80854fe23c30b1ff27e3c216a491f5ea6cc243a4447c7df7. The audit program digest is 3f142624a2fca8f2bcb8bc27ac6defa7ca2b542be7ca6aabc580d4094eced402. All traces remain local.
