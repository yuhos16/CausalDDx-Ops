# TASK-005 · Start development draws for q9_cvc_acl_v4

## Start development draws for q9_cvc_acl_v4 · 2026-12-17T08:01:25Z

Both cached development sets passed the 697-question, 1,071-view, 11,152-unique-draw preflight on eight ranks. We now draw 16 completions per question for q9_cvc_acl_v4. The verification pass uses the locked SFT reference for calibrated evidence and a separate copy of the 600-update adapter for direct answer drops. No test data enter the fit. The corresponding training and clinical summaries are already recorded.

## Freeze the development vote for q9_cvc_acl_v4 · 2026-12-17T08:06:59Z

The q9_cvc_acl_v4 fit used only development responses, with all 11,152 candidate completions verified. Chosen eta 4.0, gamma_min 0.25 and gamma_flip 4.0. Development macro accuracy across domains and budgets 2, 4, 8 and 16 was 85.76% compared with 84.61% for majority. This score is in-sample.

| Development condition | Eta | Minimum penalty | Flip weight | Accuracy % |
| --- | ---: | ---: | ---: | ---: |
| majority | – | – | – | 84.61 |
| without_flip | 4.0 | 2.0 | 0.0 | 85.22 |
| with_flip | 4.0 | 0.25 | 4.0 | 85.76 |
| selected | 4.0 | 0.25 | 4.0 | 85.76 |

| Domain | Questions | Draws | Invalid | With scores | Original claims | Extra mentions | With negative score | With positive drop |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | 182 | 2912 | 2 | 2912 | 8733 | 2 | 1626 | 2740 |
| IU-Xray | 192 | 3072 | 0 | 3072 | 3072 | 0 | 272 | 2965 |
| SkinCon | 323 | 5168 | 0 | 5168 | 5168 | 0 | 765 | 4897 |

| Domain | Rule | N=1 | N=2 | N=4 | N=8 | N=16 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | majority | 66.48 | 66.48 | 67.58 | 68.13 | 68.68 |
| Derm7pt | selected | 66.48 | 69.78 | 70.33 | 69.78 | 70.33 |
| SkinCon | majority | 88.85 | 88.85 | 88.24 | 88.54 | 89.16 |
| SkinCon | selected | 88.85 | 88.54 | 89.47 | 89.47 | 89.78 |
| IU-Xray | majority | 97.40 | 97.40 | 97.40 | 97.40 | 97.40 |
| IU-Xray | selected | 97.40 | 97.92 | 97.92 | 97.92 | 97.92 |

Dev file SHA-256 b8d03b301ee6caa3f8b83677c4337912997541fe037711557dce72b528eaf8f1. This exact selection applies to both test panels without another search. The cached prefix digest 81f1152fafbc34a30ab5265ff46ac046bcb9d6555bf1079c31183df5724b69e9 and all eight input and score shards bind the fit to the chosen endpoint. Selection used neither MedThinkVQA cases nor test outcomes. All tied configurations were resolved by the fixed order in the protocol.

## Start development draws for mg4_cvc_acl_v4 · 2026-12-17T08:07:08Z

Both cached development sets passed the 697-question, 1,071-view, 11,152-unique-draw preflight on eight ranks. We now draw 16 completions per question for mg4_cvc_acl_v4. The verification pass uses the locked SFT reference for calibrated evidence and a separate copy of the 600-update adapter for direct answer drops. No test data enter the fit. The corresponding training and clinical summaries are already recorded.

## Freeze the development vote for mg4_cvc_acl_v4 · 2026-12-17T08:12:49Z

The mg4_cvc_acl_v4 fit used only development responses, with all 11,152 candidate completions verified. Chosen eta 0.5, gamma_min 0.25 and gamma_flip 0.5. Development macro accuracy across domains and budgets 2, 4, 8 and 16 was 85.22% compared with 85.03% for majority. This score is in-sample.

| Development condition | Eta | Minimum penalty | Flip weight | Accuracy % |
| --- | ---: | ---: | ---: | ---: |
| majority | – | – | – | 85.03 |
| without_flip | 0.5 | 0.25 | 0.0 | 85.20 |
| with_flip | 0.5 | 0.25 | 0.5 | 85.22 |
| selected | 0.5 | 0.25 | 0.5 | 85.22 |

| Domain | Questions | Draws | Invalid | With scores | Original claims | Extra mentions | With negative score | With positive drop |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | 182 | 2912 | 11 | 2912 | 8657 | 79 | 2191 | 2622 |
| IU-Xray | 192 | 3072 | 0 | 3072 | 3072 | 0 | 160 | 2811 |
| SkinCon | 323 | 5168 | 0 | 5168 | 5168 | 0 | 1506 | 2763 |

| Domain | Rule | N=1 | N=2 | N=4 | N=8 | N=16 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | majority | 67.58 | 68.13 | 68.13 | 69.78 | 69.78 |
| Derm7pt | selected | 67.58 | 68.13 | 68.68 | 69.78 | 70.33 |
| SkinCon | majority | 87.62 | 87.62 | 87.93 | 87.62 | 87.62 |
| SkinCon | selected | 87.62 | 88.24 | 87.93 | 88.24 | 87.62 |
| IU-Xray | majority | 98.44 | 98.44 | 98.44 | 98.44 | 98.44 |
| IU-Xray | selected | 98.44 | 98.44 | 98.44 | 98.44 | 98.44 |

Dev file SHA-256 7cfbfa2f8db6a99cb3f9fa649f849219f61bc0528ae33162a9a4f8f41eb7dcbb. This exact selection applies to both test panels without another search. The cached prefix digest fb42dd90e907d8dad04d0f969a94b785fa049bc9c15094d7034806f82226cee3 and all eight input and score shards bind the fit to the chosen endpoint. Selection used neither MedThinkVQA cases nor test outcomes. All tied configurations were resolved by the fixed order in the protocol.
