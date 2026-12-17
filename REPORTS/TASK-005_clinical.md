# TASK-005 · Start q9_cvc_acl_v4 clinical evaluation

## Start q9_cvc_acl_v4 clinical evaluation · 2026-12-17T05:54:09Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_q9_cvc_acl_v4. Adapter SHA-256 is e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77.

## Verify q9_cvc_acl_v4 clinical endpoints · 2026-12-17T06:07:12Z

The Qwen3.5-9B CausalDDx (CVC-GRPO) 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 4.05 | 1.67 | 3.14 | 1.98 | – | – |
| Derm7pt official_test_diagnosis | structured | 76.20 | 60.73 | 58.18 | 62.38 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 76.20 | 60.73 | 58.18 | 62.38 | – | – |
| Derm7pt official_test_checklist | raw | 81.92 | – | 49.94 | – | 92.59 | 58.47 |
| Derm7pt official_test_checklist | structured | 82.06 | – | 49.23 | – | 93.42 | 57.75 |
| Derm7pt official_test_checklist | structured-closed-retry | 82.06 | – | 49.23 | – | 93.42 | 57.75 |
| SkinCon test_content_grouped | raw | 93.47 | – | 33.87 | – | 94.11 | 62.51 |
| SkinCon test_content_grouped | structured | 93.64 | – | 34.71 | – | 94.36 | 62.85 |
| SkinCon test_content_grouped | structured-closed-retry | 93.64 | – | 34.71 | – | 94.36 | 62.85 |
| DDI full_ood_656 | raw | 54.42 | 57.44 | 55.35 | 63.74 | – | – |
| DDI V-VI | raw | 48.31 | 46.72 | 49.09 | 43.75 | – | – |
| DDI full_ood_656 | structured | 63.57 | 64.95 | 60.42 | 67.84 | – | – |
| DDI V-VI | structured | 62.32 | 58.02 | 55.51 | 50.00 | – | – |
| DDI full_ood_656 | structured-closed-retry | 63.57 | 64.95 | 60.42 | 67.84 | – | – |
| DDI V-VI | structured-closed-retry | 62.32 | 58.02 | 55.51 | 50.00 | – | – |
| Fitzpatrick17k ood_3k | raw | 71.17 | 71.17 | 74.60 | 61.80 | – | – |
| Fitzpatrick17k ood_3k | structured | 78.27 | 78.27 | 78.13 | 70.40 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 78.27 | 78.27 | 78.13 | 70.40 | – | – |
| MedThinkVQA test | raw | 2.08 | – | – | – | – | – |
| MedThinkVQA test | structured | 45.14 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 45.14 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 97.86 | – | 57.26 | – | 99.64 | 86.02 |
| IU-Xray test_explicit | structured | 97.86 | – | 57.26 | – | 99.64 | 86.02 |
| IU-Xray test_explicit | structured-closed-retry | 97.86 | – | 57.26 | – | 99.64 | 86.02 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 0 | 395 | 0.00 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed first responses or all-invalid vote groups remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. The adapter digest is e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77. The scored data remain under /225045038/CausalDDx/outputs/q9_cvc_acl_v4_eval/qwen3_5_9b on the server.

The clinical matrix scores seven Derm7pt criteria separately from diagnosis. IU-Xray covers explicitly mentioned findings. Patient grouping is unavailable on some panels. The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 0 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 116 | 55 | 0 | 184 | 301 | 0 | 67.84 | 62.06 |
| I–II | 208 | 36 | 13 | 0 | 84 | 75 | 0 | 73.47 | 47.17 |
| III–IV | 241 | 56 | 18 | 0 | 46 | 121 | 0 | 75.68 | 72.46 |
| V–VI | 207 | 24 | 24 | 0 | 54 | 105 | 0 | 50.00 | 66.04 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

## Start mg4_cvc_acl_v4 clinical evaluation · 2026-12-17T07:47:21Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_mg4_cvc_acl_v4. Adapter SHA-256 is 25b624cc2f29b9fc57da8cdf0e6150b2f877fa4164d4f28bebd520c319be43ad.

## Verify mg4_cvc_acl_v4 clinical endpoints · 2026-12-17T08:01:12Z

The MedGemma-4B CausalDDx (CVC-GRPO) 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 2.78 | 3.23 | 5.18 | 9.90 | – | – |
| Derm7pt official_test_diagnosis | structured | 70.13 | 59.88 | 57.24 | 57.43 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 70.13 | 59.88 | 57.24 | 57.43 | – | – |
| Derm7pt official_test_checklist | raw | 79.86 | – | 47.49 | – | 90.80 | 54.38 |
| Derm7pt official_test_checklist | structured | 80.14 | – | 43.24 | – | 92.64 | 52.39 |
| Derm7pt official_test_checklist | structured-closed-retry | 80.14 | – | 43.24 | – | 92.64 | 52.39 |
| SkinCon test_content_grouped | raw | 91.09 | – | 27.77 | – | 91.45 | 55.46 |
| SkinCon test_content_grouped | structured | 88.95 | – | 24.91 | – | 89.24 | 49.82 |
| SkinCon test_content_grouped | structured-closed-retry | 88.95 | – | 24.91 | – | 89.24 | 49.82 |
| DDI full_ood_656 | raw | 65.24 | 48.48 | 52.10 | 13.45 | – | – |
| DDI V-VI | raw | 62.32 | 44.93 | 49.89 | 12.50 | – | – |
| DDI full_ood_656 | structured | 68.60 | 64.19 | 62.64 | 54.97 | – | – |
| DDI V-VI | structured | 67.15 | 55.35 | 55.17 | 33.33 | – | – |
| DDI full_ood_656 | structured-closed-retry | 68.60 | 64.19 | 62.64 | 54.97 | – | – |
| DDI V-VI | structured-closed-retry | 67.15 | 55.35 | 55.17 | 33.33 | – | – |
| Fitzpatrick17k ood_3k | raw | 52.93 | 52.93 | 51.84 | 21.07 | – | – |
| Fitzpatrick17k ood_3k | structured | 76.53 | 76.53 | 76.23 | 65.20 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 76.53 | 76.53 | 76.23 | 65.20 | – | – |
| MedThinkVQA test | raw | 22.50 | – | – | – | – | – |
| MedThinkVQA test | structured | 44.44 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 44.44 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 97.53 | – | 55.34 | – | 98.92 | 84.85 |
| IU-Xray test_explicit | structured | 97.36 | – | 54.19 | – | 99.10 | 83.33 |
| IU-Xray test_explicit | structured-closed-retry | 97.36 | – | 54.19 | – | 99.10 | 83.33 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 0 | 395 | 0.00 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed first responses or all-invalid vote groups remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. The adapter digest is 25b624cc2f29b9fc57da8cdf0e6150b2f877fa4164d4f28bebd520c319be43ad. The scored data remain under /225045038/CausalDDx/outputs/mg4_cvc_acl_v4_eval/medgemma_4b on the server.

The clinical matrix scores seven Derm7pt criteria separately from diagnosis. IU-Xray covers explicitly mentioned findings. Patient grouping is unavailable on some panels. The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 0 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 94 | 77 | 0 | 129 | 356 | 0 | 54.97 | 73.40 |
| I–II | 208 | 27 | 22 | 0 | 49 | 110 | 0 | 55.10 | 69.18 |
| III–IV | 241 | 51 | 23 | 0 | 44 | 123 | 0 | 68.92 | 73.65 |
| V–VI | 207 | 16 | 32 | 0 | 36 | 123 | 0 | 33.33 | 77.36 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

## Verify primary table, figures and both 2027 ledgers · 2026-12-17T08:13:19Z

Repaired the PDF check by parsing table rows alone. All 162 printed metric values now match the source in order. Both 2027 primary policies passed a separate replay of 50 new rows, 112 generation shards, 156,604 first responses across two styles and 790 diagnostic traces. The 578 earlier rows retained their exact bytes.

The MedGemma repetition collapse reversed on the fixed 395 diagnostic cases. Repeated responses dropped from 395 to one. Joint increased from zero to 102, including 57 with positive support. This remained below the 144 total for Outcome. The positive subset increased from 27 for Outcome to 57 for v4. Free-response positive coverage increased from 47 to 150 of 699 relative to v3. SkinCon F1 declined to 49.82% from 52.90% for v3 and 59.97% for Outcome. Unseen F1 fell to 10.61%. DDI V–VI malignant recall declined from 37.50% to 33.33%. The decline in positive detection outside the diagnostic trace is an important limitation.

The primary table and charts are local, with no weights, images, case records or PDFs in Git.

| Local artifact | SHA-256 |
| --- | ---: |
| /225045038/CausalDDx/outputs/v4/tables/primary.tex | 13ada292f1c47fb4be9a485e894b87214ea8ad3e503df4dbd533163356e9980e |
| /225045038/CausalDDx/outputs/v4/tables/tab_primary.pdf | 15c56f901f3e32eb0d7f3a0820845358df6335af828a43afe5683244434d2d52 |
| /225045038/CausalDDx/outputs/v4/figures/clinical.pdf | ac1aa1065bada4dc63cf0c1c0dec931f69ab8c6552cff97bd27c6c75a2d6eb02 |
| /225045038/CausalDDx/outputs/v4/figures/joint.pdf | 3bbe531540b5eda4adb88eb565bfd336c1ad5c2f68ae618857f4d18ddcd822fb |
| /225045038/CausalDDx/outputs/v4/ledger_primary.json | 97c0ffabe17530b1a815dda209e57bc879ab4a5e7016d576759d2738351b661a |

## Start q9_outcome_acl_v4_s2028 clinical evaluation · 2026-12-17T10:34:11Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_q9_outcome_acl_v4_s2028. Adapter SHA-256 is c25991db18cdede9eb08315d22f0ad60a62c4c29593a283392ab948533bfbaa7.

## Verify q9_outcome_acl_v4_s2028 clinical endpoints · 2026-12-17T10:53:33Z

The Qwen3.5-9B Outcome-GRPO 600 seed=2028 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 17.22 | 7.99 | 13.01 | 8.91 | – | – |
| Derm7pt official_test_diagnosis | structured | 74.94 | 58.63 | 57.64 | 65.35 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 74.94 | 58.63 | 57.64 | 65.35 | – | – |
| Derm7pt official_test_checklist | raw | 81.52 | – | 55.50 | – | 88.77 | 62.18 |
| Derm7pt official_test_checklist | structured | 81.88 | – | 53.99 | – | 89.93 | 61.84 |
| Derm7pt official_test_checklist | structured-closed-retry | 81.88 | – | 53.99 | – | 89.93 | 61.84 |
| SkinCon test_content_grouped | raw | 93.45 | – | 33.14 | – | 94.11 | 62.38 |
| SkinCon test_content_grouped | structured | 93.70 | – | 33.03 | – | 94.42 | 63.08 |
| SkinCon test_content_grouped | structured-closed-retry | 93.70 | – | 33.03 | – | 94.42 | 63.08 |
| DDI full_ood_656 | raw | 53.96 | 61.67 | 53.93 | 77.78 | – | – |
| DDI V-VI | raw | 48.79 | 52.85 | 48.01 | 60.42 | – | – |
| DDI full_ood_656 | structured | 58.08 | 64.08 | 56.65 | 76.61 | – | – |
| DDI V-VI | structured | 55.07 | 57.67 | 51.79 | 62.50 | – | – |
| DDI full_ood_656 | structured-closed-retry | 58.08 | 64.08 | 56.65 | 76.61 | – | – |
| DDI V-VI | structured-closed-retry | 55.07 | 57.67 | 51.79 | 62.50 | – | – |
| Fitzpatrick17k ood_3k | raw | 76.50 | 76.50 | 77.45 | 69.87 | – | – |
| Fitzpatrick17k ood_3k | structured | 77.97 | 77.97 | 77.88 | 71.73 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 77.97 | 77.97 | 77.88 | 71.73 | – | – |
| MedThinkVQA test | raw | 5.00 | – | – | – | – | – |
| MedThinkVQA test | structured | 44.44 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 44.44 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 98.02 | – | 57.25 | – | 99.46 | 87.50 |
| IU-Xray test_explicit | structured | 98.19 | – | 58.79 | – | 99.64 | 88.42 |
| IU-Xray test_explicit | structured-closed-retry | 98.19 | – | 58.79 | – | 99.64 | 88.42 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 0 | 395 | 0.00 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed first responses or all-invalid vote groups remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. The adapter digest is c25991db18cdede9eb08315d22f0ad60a62c4c29593a283392ab948533bfbaa7. The scored data remain under /225045038/CausalDDx/outputs/q9_outcome_acl_v4_s2028_eval/qwen3_5_9b on the server.

The clinical matrix scores seven Derm7pt criteria separately from diagnosis. IU-Xray covers explicitly mentioned findings. Patient grouping is unavailable on some panels. The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 0 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 131 | 40 | 0 | 235 | 250 | 0 | 76.61 | 51.55 |
| I–II | 208 | 39 | 10 | 0 | 93 | 66 | 0 | 79.59 | 41.51 |
| III–IV | 241 | 62 | 12 | 0 | 67 | 100 | 0 | 83.78 | 59.88 |
| V–VI | 207 | 30 | 18 | 0 | 75 | 84 | 0 | 62.50 | 52.83 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

## Start q9_cvc_acl_v4_s2028 clinical evaluation · 2026-12-17T12:33:57Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_q9_cvc_acl_v4_s2028. Adapter SHA-256 is 504129e21bf68ee649e77845be2e4dfbb859eacaf15d25e5fb3b7498942dd5bf.

## Verify q9_cvc_acl_v4_s2028 clinical endpoints · 2026-12-17T12:47:01Z

The Qwen3.5-9B CausalDDx (CVC-GRPO) 600 seed=2028 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 9.37 | 4.23 | 7.45 | 7.92 | – | – |
| Derm7pt official_test_diagnosis | structured | 74.43 | 55.96 | 55.03 | 61.39 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 74.43 | 55.96 | 55.03 | 61.39 | – | – |
| Derm7pt official_test_checklist | raw | 82.10 | – | 48.91 | – | 93.47 | 57.80 |
| Derm7pt official_test_checklist | structured | 82.17 | – | 48.50 | – | 94.00 | 57.24 |
| Derm7pt official_test_checklist | structured-closed-retry | 82.17 | – | 48.50 | – | 94.00 | 57.24 |
| SkinCon test_content_grouped | raw | 93.31 | – | 32.69 | – | 93.96 | 61.90 |
| SkinCon test_content_grouped | structured | 93.55 | – | 33.77 | – | 94.25 | 62.56 |
| SkinCon test_content_grouped | structured-closed-retry | 93.55 | – | 33.77 | – | 94.25 | 62.56 |
| DDI full_ood_656 | raw | 52.90 | 58.11 | 54.69 | 69.01 | – | – |
| DDI V-VI | raw | 45.89 | 47.33 | 48.46 | 50.00 | – | – |
| DDI full_ood_656 | structured | 61.43 | 64.26 | 58.90 | 70.18 | – | – |
| DDI V-VI | structured | 60.39 | 56.03 | 53.63 | 47.92 | – | – |
| DDI full_ood_656 | structured-closed-retry | 61.43 | 64.26 | 58.90 | 70.18 | – | – |
| DDI V-VI | structured-closed-retry | 60.39 | 56.03 | 53.63 | 47.92 | – | – |
| Fitzpatrick17k ood_3k | raw | 69.27 | 69.27 | 73.53 | 62.47 | – | – |
| Fitzpatrick17k ood_3k | structured | 78.57 | 78.57 | 78.44 | 71.00 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 78.57 | 78.57 | 78.44 | 71.00 | – | – |
| MedThinkVQA test | raw | 2.22 | – | – | – | – | – |
| MedThinkVQA test | structured | 45.00 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 45.00 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 98.19 | – | 58.79 | – | 99.64 | 88.42 |
| IU-Xray test_explicit | structured | 97.86 | – | 57.26 | – | 99.64 | 86.02 |
| IU-Xray test_explicit | structured-closed-retry | 97.86 | – | 57.26 | – | 99.64 | 86.02 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 0 | 395 | 0.00 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed first responses or all-invalid vote groups remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. The adapter digest is 504129e21bf68ee649e77845be2e4dfbb859eacaf15d25e5fb3b7498942dd5bf. The scored data remain under /225045038/CausalDDx/outputs/q9_cvc_acl_v4_s2028_eval/qwen3_5_9b on the server.

The clinical matrix scores seven Derm7pt criteria separately from diagnosis. IU-Xray covers explicitly mentioned findings. Patient grouping is unavailable on some panels. The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 0 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 120 | 51 | 0 | 202 | 283 | 0 | 70.18 | 58.35 |
| I–II | 208 | 38 | 11 | 0 | 88 | 71 | 0 | 77.55 | 44.65 |
| III–IV | 241 | 59 | 15 | 0 | 57 | 110 | 0 | 79.73 | 65.87 |
| V–VI | 207 | 23 | 25 | 0 | 57 | 102 | 0 | 47.92 | 64.15 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

## Start q9_outcome_acl_v4_s2029 clinical evaluation · 2026-12-17T14:02:06Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_q9_outcome_acl_v4_s2029. Adapter SHA-256 is 15889c05425829ebe19675026bdfcb20f6e617f97a3bdf3540b65a76c689b0f8.

## Verify q9_outcome_acl_v4_s2029 clinical endpoints · 2026-12-17T14:14:54Z

The Qwen3.5-9B Outcome-GRPO 600 seed=2029 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 16.71 | 8.11 | 13.37 | 7.92 | – | – |
| Derm7pt official_test_diagnosis | structured | 76.20 | 58.60 | 58.22 | 63.37 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 76.20 | 58.60 | 58.22 | 63.37 | – | – |
| Derm7pt official_test_checklist | raw | 81.59 | – | 56.70 | – | 88.92 | 62.21 |
| Derm7pt official_test_checklist | structured | 81.48 | – | 52.80 | – | 89.88 | 60.74 |
| Derm7pt official_test_checklist | structured-closed-retry | 81.48 | – | 52.80 | – | 89.88 | 60.74 |
| SkinCon test_content_grouped | raw | 93.19 | – | 33.39 | – | 93.77 | 61.67 |
| SkinCon test_content_grouped | structured | 93.39 | – | 33.30 | – | 94.05 | 62.16 |
| SkinCon test_content_grouped | structured-closed-retry | 93.39 | – | 33.30 | – | 94.05 | 62.16 |
| DDI full_ood_656 | raw | 56.40 | 62.38 | 56.04 | 74.85 | – | – |
| DDI V-VI | raw | 51.21 | 53.69 | 50.07 | 58.33 | – | – |
| DDI full_ood_656 | structured | 59.30 | 63.58 | 57.33 | 72.51 | – | – |
| DDI V-VI | structured | 56.04 | 56.11 | 51.71 | 56.25 | – | – |
| DDI full_ood_656 | structured-closed-retry | 59.30 | 63.58 | 57.33 | 72.51 | – | – |
| DDI V-VI | structured-closed-retry | 56.04 | 56.11 | 51.71 | 56.25 | – | – |
| Fitzpatrick17k ood_3k | raw | 76.60 | 76.60 | 77.69 | 70.13 | – | – |
| Fitzpatrick17k ood_3k | structured | 78.80 | 78.80 | 78.75 | 73.93 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 78.80 | 78.80 | 78.75 | 73.93 | – | – |
| MedThinkVQA test | raw | 5.83 | – | – | – | – | – |
| MedThinkVQA test | structured | 42.92 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 42.92 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 98.02 | – | 57.25 | – | 99.46 | 87.50 |
| IU-Xray test_explicit | structured | 98.02 | – | 58.29 | – | 99.64 | 87.23 |
| IU-Xray test_explicit | structured-closed-retry | 98.02 | – | 58.29 | – | 99.64 | 87.23 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 0 | 395 | 0.00 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed first responses or all-invalid vote groups remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. The adapter digest is 15889c05425829ebe19675026bdfcb20f6e617f97a3bdf3540b65a76c689b0f8. The scored data remain under /225045038/CausalDDx/outputs/q9_outcome_acl_v4_s2029_eval/qwen3_5_9b on the server.

The clinical matrix scores seven Derm7pt criteria separately from diagnosis. IU-Xray covers explicitly mentioned findings. Patient grouping is unavailable on some panels. The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 0 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 124 | 47 | 0 | 220 | 265 | 0 | 72.51 | 54.64 |
| I–II | 208 | 38 | 11 | 0 | 85 | 74 | 0 | 77.55 | 46.54 |
| III–IV | 241 | 59 | 15 | 0 | 65 | 102 | 0 | 79.73 | 61.08 |
| V–VI | 207 | 27 | 21 | 0 | 70 | 89 | 0 | 56.25 | 55.97 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

## Start q9_cvc_acl_v4_s2029 clinical evaluation · 2026-12-17T15:55:09Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_q9_cvc_acl_v4_s2029. Adapter SHA-256 is e0659c5aa4dce43fa67fe09377e47ffc05030e26bf41cf4ad2afbe347eeef1ed.

## Verify q9_cvc_acl_v4_s2029 clinical endpoints · 2026-12-17T16:08:12Z

The Qwen3.5-9B CausalDDx (CVC-GRPO) 600 seed=2029 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 10.89 | 5.81 | 10.25 | 9.90 | – | – |
| Derm7pt official_test_diagnosis | structured | 73.42 | 55.00 | 54.33 | 63.37 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 73.42 | 55.00 | 54.33 | 63.37 | – | – |
| Derm7pt official_test_checklist | raw | 82.13 | – | 50.69 | – | 92.59 | 59.17 |
| Derm7pt official_test_checklist | structured | 81.81 | – | 48.23 | – | 93.03 | 57.48 |
| Derm7pt official_test_checklist | structured-closed-retry | 81.81 | – | 48.23 | – | 93.03 | 57.48 |
| SkinCon test_content_grouped | raw | 93.27 | – | 32.90 | – | 93.90 | 61.81 |
| SkinCon test_content_grouped | structured | 93.54 | – | 33.97 | – | 94.27 | 62.47 |
| SkinCon test_content_grouped | structured-closed-retry | 93.54 | – | 33.97 | – | 94.27 | 62.47 |
| DDI full_ood_656 | raw | 53.35 | 57.10 | 54.37 | 64.91 | – | – |
| DDI V-VI | raw | 45.41 | 44.83 | 46.39 | 43.75 | – | – |
| DDI full_ood_656 | structured | 62.20 | 63.26 | 58.97 | 65.50 | – | – |
| DDI V-VI | structured | 60.39 | 56.76 | 54.02 | 50.00 | – | – |
| DDI full_ood_656 | structured-closed-retry | 62.20 | 63.26 | 58.97 | 65.50 | – | – |
| DDI V-VI | structured-closed-retry | 60.39 | 56.76 | 54.02 | 50.00 | – | – |
| Fitzpatrick17k ood_3k | raw | 70.67 | 70.67 | 74.08 | 61.20 | – | – |
| Fitzpatrick17k ood_3k | structured | 77.67 | 77.67 | 77.48 | 68.67 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 77.67 | 77.67 | 77.48 | 68.67 | – | – |
| MedThinkVQA test | raw | 2.36 | – | – | – | – | – |
| MedThinkVQA test | structured | 45.42 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 45.42 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 98.19 | – | 58.79 | – | 99.64 | 88.42 |
| IU-Xray test_explicit | structured | 98.19 | – | 58.79 | – | 99.64 | 88.42 |
| IU-Xray test_explicit | structured-closed-retry | 98.19 | – | 58.79 | – | 99.64 | 88.42 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 0 | 395 | 0.00 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed first responses or all-invalid vote groups remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. The adapter digest is e0659c5aa4dce43fa67fe09377e47ffc05030e26bf41cf4ad2afbe347eeef1ed. The scored data remain under /225045038/CausalDDx/outputs/q9_cvc_acl_v4_s2029_eval/qwen3_5_9b on the server.

The clinical matrix scores seven Derm7pt criteria separately from diagnosis. IU-Xray covers explicitly mentioned findings. Patient grouping is unavailable on some panels. The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 0 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 112 | 59 | 0 | 189 | 296 | 0 | 65.50 | 61.03 |
| I–II | 208 | 33 | 16 | 0 | 81 | 78 | 0 | 67.35 | 49.06 |
| III–IV | 241 | 55 | 19 | 0 | 50 | 117 | 0 | 74.32 | 70.06 |
| V–VI | 207 | 24 | 24 | 0 | 58 | 101 | 0 | 50.00 | 63.52 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

## Start q9_cvc_nogate_acl_v4 clinical evaluation · 2026-12-17T17:49:26Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_q9_cvc_nogate_acl_v4. Adapter SHA-256 is e75b3478dddc78934ac7b040e3e68573ebc63b3db18e191125f6fead14aff388.

## Start q9_cvc_nogate_acl_v4 clinical evaluation · 2026-12-17T18:05:47Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_q9_cvc_nogate_acl_v4. Adapter SHA-256 is e75b3478dddc78934ac7b040e3e68573ebc63b3db18e191125f6fead14aff388.

## Verify q9_cvc_nogate_acl_v4 clinical endpoints · 2026-12-17T18:13:02Z

The Qwen3.5-9B CVC w/o Faithfulness Gating and r_flip 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 11.90 | 5.96 | 10.41 | 7.92 | – | – |
| Derm7pt official_test_diagnosis | structured | 73.92 | 56.76 | 55.66 | 58.42 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 73.92 | 56.76 | 55.66 | 58.42 | – | – |
| Derm7pt official_test_checklist | raw | 81.30 | – | 47.78 | – | 92.35 | 56.81 |
| Derm7pt official_test_checklist | structured | 81.52 | – | 46.86 | – | 93.22 | 56.21 |
| Derm7pt official_test_checklist | structured-closed-retry | 81.52 | – | 46.86 | – | 93.22 | 56.21 |
| SkinCon test_content_grouped | raw | 93.63 | – | 33.30 | – | 94.35 | 62.87 |
| SkinCon test_content_grouped | structured | 93.96 | – | 33.92 | – | 94.78 | 63.79 |
| SkinCon test_content_grouped | structured-closed-retry | 93.96 | – | 33.92 | – | 94.78 | 63.79 |
| DDI full_ood_656 | raw | 55.34 | 59.19 | 55.91 | 67.25 | – | – |
| DDI V-VI | raw | 48.79 | 48.49 | 49.20 | 47.92 | – | – |
| DDI full_ood_656 | structured | 61.28 | 64.16 | 58.77 | 70.18 | – | – |
| DDI V-VI | structured | 59.42 | 57.59 | 54.01 | 54.17 | – | – |
| DDI full_ood_656 | structured-closed-retry | 61.28 | 64.16 | 58.77 | 70.18 | – | – |
| DDI V-VI | structured-closed-retry | 59.42 | 57.59 | 54.01 | 54.17 | – | – |
| Fitzpatrick17k ood_3k | raw | 73.07 | 73.07 | 75.45 | 64.73 | – | – |
| Fitzpatrick17k ood_3k | structured | 78.13 | 78.13 | 78.02 | 70.87 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 78.13 | 78.13 | 78.02 | 70.87 | – | – |
| MedThinkVQA test | raw | 2.64 | – | – | – | – | – |
| MedThinkVQA test | structured | 44.17 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 44.17 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 98.02 | – | 58.29 | – | 99.64 | 87.23 |
| IU-Xray test_explicit | structured | 97.86 | – | 57.26 | – | 99.64 | 86.02 |
| IU-Xray test_explicit | structured-closed-retry | 97.86 | – | 57.26 | – | 99.64 | 86.02 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 0 | 395 | 0.00 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed first responses or all-invalid vote groups remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. The adapter digest is e75b3478dddc78934ac7b040e3e68573ebc63b3db18e191125f6fead14aff388. The scored data remain under /225045038/CausalDDx/outputs/q9_cvc_nogate_acl_v4_eval/qwen3_5_9b on the server.

The clinical matrix scores seven Derm7pt criteria separately from diagnosis. IU-Xray covers explicitly mentioned findings. Patient grouping is unavailable on some panels. The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 0 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 120 | 51 | 0 | 203 | 282 | 0 | 70.18 | 58.14 |
| I–II | 208 | 36 | 13 | 0 | 84 | 75 | 0 | 73.47 | 47.17 |
| III–IV | 241 | 58 | 16 | 0 | 57 | 110 | 0 | 78.38 | 65.87 |
| V–VI | 207 | 26 | 22 | 0 | 62 | 97 | 0 | 54.17 | 61.01 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

## Start q9_cvc_norisk_acl_v4 clinical evaluation · 2026-12-17T20:06:00Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_q9_cvc_norisk_acl_v4. Adapter SHA-256 is bd46188ea6a72c8ec67749b81b59868badc9ffe6a807435c5effbc8f675fdeac.

## Verify q9_cvc_norisk_acl_v4 clinical endpoints · 2026-12-17T20:19:11Z

The Qwen3.5-9B CVC w/o Clinical Risk Penalty 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 4.56 | 1.64 | 3.01 | 0.00 | – | – |
| Derm7pt official_test_diagnosis | structured | 74.94 | 61.77 | 58.27 | 60.40 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 74.94 | 61.77 | 58.27 | 60.40 | – | – |
| Derm7pt official_test_checklist | raw | 82.10 | – | 48.98 | – | 93.71 | 57.44 |
| Derm7pt official_test_checklist | structured | 82.24 | – | 48.38 | – | 94.63 | 56.51 |
| Derm7pt official_test_checklist | structured-closed-retry | 82.24 | – | 48.38 | – | 94.63 | 56.51 |
| SkinCon test_content_grouped | raw | 93.17 | – | 33.96 | – | 93.76 | 61.60 |
| SkinCon test_content_grouped | structured | 93.42 | – | 34.42 | – | 94.09 | 62.24 |
| SkinCon test_content_grouped | structured-closed-retry | 93.42 | – | 34.42 | – | 94.09 | 62.24 |
| DDI full_ood_656 | raw | 52.44 | 55.91 | 53.40 | 63.16 | – | – |
| DDI V-VI | raw | 46.38 | 45.46 | 47.17 | 43.75 | – | – |
| DDI full_ood_656 | structured | 60.21 | 63.25 | 57.80 | 69.59 | – | – |
| DDI V-VI | structured | 57.49 | 55.60 | 52.17 | 52.08 | – | – |
| DDI full_ood_656 | structured-closed-retry | 60.21 | 63.25 | 57.80 | 69.59 | – | – |
| DDI V-VI | structured-closed-retry | 57.49 | 55.60 | 52.17 | 52.08 | – | – |
| Fitzpatrick17k ood_3k | raw | 72.97 | 72.97 | 75.92 | 65.33 | – | – |
| Fitzpatrick17k ood_3k | structured | 78.70 | 78.70 | 78.62 | 72.67 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 78.70 | 78.70 | 78.62 | 72.67 | – | – |
| MedThinkVQA test | raw | 2.50 | – | – | – | – | – |
| MedThinkVQA test | structured | 45.00 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 45.00 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 98.19 | – | 58.79 | – | 99.64 | 88.42 |
| IU-Xray test_explicit | structured | 97.86 | – | 57.26 | – | 99.64 | 86.02 |
| IU-Xray test_explicit | structured-closed-retry | 97.86 | – | 57.26 | – | 99.64 | 86.02 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 0 | 395 | 0.00 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed first responses or all-invalid vote groups remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. The adapter digest is bd46188ea6a72c8ec67749b81b59868badc9ffe6a807435c5effbc8f675fdeac. The scored data remain under /225045038/CausalDDx/outputs/q9_cvc_norisk_acl_v4_eval/qwen3_5_9b on the server.

The clinical matrix scores seven Derm7pt criteria separately from diagnosis. IU-Xray covers explicitly mentioned findings. Patient grouping is unavailable on some panels. The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 0 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 119 | 52 | 0 | 209 | 276 | 0 | 69.59 | 56.91 |
| I–II | 208 | 37 | 12 | 0 | 89 | 70 | 0 | 75.51 | 44.03 |
| III–IV | 241 | 57 | 17 | 0 | 55 | 112 | 0 | 77.03 | 67.07 |
| V–VI | 207 | 25 | 23 | 0 | 65 | 94 | 0 | 52.08 | 59.12 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.
