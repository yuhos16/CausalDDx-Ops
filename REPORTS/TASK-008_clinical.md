# TASK-008 · Start q9_cvc_acl_v6 clinical evaluation

## Start q9_cvc_acl_v6 clinical evaluation · 2026-12-18T05:38:00Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_q9_cvc_acl_v6. Adapter SHA-256 is f236ae8d0186cfe8f7693356f483fbe0d469f5b0bc620651739404574c2efe00.

## Verify q9_cvc_acl_v6 clinical endpoints · 2026-12-18T05:51:13Z

The Qwen3.5-9B CausalDDx (CVC-GRPO) 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 10.38 | 5.18 | 9.09 | 1.98 | – | – |
| Derm7pt official_test_diagnosis | structured | 74.68 | 57.99 | 56.05 | 60.40 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 74.68 | 57.99 | 56.05 | 60.40 | – | – |
| Derm7pt official_test_checklist | raw | 81.45 | – | 56.21 | – | 90.37 | 60.02 |
| Derm7pt official_test_checklist | structured | 81.41 | – | 55.32 | – | 91.14 | 58.88 |
| Derm7pt official_test_checklist | structured-closed-retry | 81.41 | – | 55.32 | – | 91.14 | 58.88 |
| SkinCon test_content_grouped | raw | 93.46 | – | 33.01 | – | 94.21 | 62.08 |
| SkinCon test_content_grouped | structured | 93.69 | – | 33.42 | – | 94.49 | 62.76 |
| SkinCon test_content_grouped | structured-closed-retry | 93.69 | – | 33.42 | – | 94.49 | 62.76 |
| DDI full_ood_656 | raw | 54.12 | 56.47 | 56.50 | 61.40 | – | – |
| DDI V-VI | raw | 45.41 | 44.10 | 48.18 | 41.67 | – | – |
| DDI full_ood_656 | structured | 65.09 | 66.36 | 61.86 | 69.01 | – | – |
| DDI V-VI | structured | 62.80 | 58.33 | 55.88 | 50.00 | – | – |
| DDI full_ood_656 | structured-closed-retry | 65.09 | 66.36 | 61.86 | 69.01 | – | – |
| DDI V-VI | structured-closed-retry | 62.80 | 58.33 | 55.88 | 50.00 | – | – |
| Fitzpatrick17k ood_3k | raw | 69.23 | 69.23 | 73.29 | 60.53 | – | – |
| Fitzpatrick17k ood_3k | structured | 78.47 | 78.47 | 78.32 | 70.33 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 78.47 | 78.47 | 78.32 | 70.33 | – | – |
| MedThinkVQA test | raw | 2.22 | – | – | – | – | – |
| MedThinkVQA test | structured | 44.44 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 44.44 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 97.69 | – | 55.73 | – | 99.46 | 85.11 |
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

Unparsed first responses or all-invalid vote groups remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. The adapter digest is f236ae8d0186cfe8f7693356f483fbe0d469f5b0bc620651739404574c2efe00. The scored data remain under /225045038/CausalDDx/outputs/q9_cvc_acl_v6_eval/qwen3_5_9b on the server.

The clinical matrix scores seven Derm7pt criteria separately from diagnosis. IU-Xray covers explicitly mentioned findings. Patient grouping is unavailable on some panels. The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 0 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 118 | 53 | 0 | 176 | 309 | 0 | 69.01 | 63.71 |
| I–II | 208 | 38 | 11 | 0 | 77 | 82 | 0 | 77.55 | 51.57 |
| III–IV | 241 | 56 | 18 | 0 | 46 | 121 | 0 | 75.68 | 72.46 |
| V–VI | 207 | 24 | 24 | 0 | 53 | 106 | 0 | 50.00 | 66.67 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.
