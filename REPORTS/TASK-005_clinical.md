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
