# TASK-007 · Start q9_cvc_acl_v5 clinical evaluation

## Start q9_cvc_acl_v5 clinical evaluation · 2026-12-17T22:03:20Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_q9_cvc_acl_v5. Adapter SHA-256 is 2ae6dab5e8ddd9354e9449f7b4bc860435831c2db348dd14290f60b604142599.

## Verify q9_cvc_acl_v5 clinical endpoints · 2026-12-17T22:16:23Z

The Qwen3.5-9B CausalDDx (CVC-GRPO) 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 8.86 | 3.82 | 6.76 | 1.98 | – | – |
| Derm7pt official_test_diagnosis | structured | 73.92 | 56.14 | 55.59 | 56.44 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 73.92 | 56.14 | 55.59 | 56.44 | – | – |
| Derm7pt official_test_checklist | raw | 81.88 | – | 47.29 | – | 94.34 | 55.70 |
| Derm7pt official_test_checklist | structured | 81.88 | – | 46.52 | – | 94.87 | 54.82 |
| Derm7pt official_test_checklist | structured-closed-retry | 81.88 | – | 46.52 | – | 94.87 | 54.82 |
| SkinCon test_content_grouped | raw | 93.60 | – | 34.61 | – | 94.33 | 62.72 |
| SkinCon test_content_grouped | structured | 93.86 | – | 34.22 | – | 94.66 | 63.40 |
| SkinCon test_content_grouped | structured-closed-retry | 93.86 | – | 34.22 | – | 94.66 | 63.40 |
| DDI full_ood_656 | raw | 55.49 | 58.35 | 56.49 | 64.33 | – | – |
| DDI V-VI | raw | 49.28 | 47.35 | 49.95 | 43.75 | – | – |
| DDI full_ood_656 | structured | 63.57 | 65.33 | 60.56 | 69.01 | – | – |
| DDI V-VI | structured | 63.29 | 60.83 | 57.39 | 56.25 | – | – |
| DDI full_ood_656 | structured-closed-retry | 63.57 | 65.33 | 60.56 | 69.01 | – | – |
| DDI V-VI | structured-closed-retry | 63.29 | 60.83 | 57.39 | 56.25 | – | – |
| Fitzpatrick17k ood_3k | raw | 71.33 | 71.33 | 74.46 | 61.87 | – | – |
| Fitzpatrick17k ood_3k | structured | 77.93 | 77.93 | 77.79 | 69.87 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 77.93 | 77.93 | 77.79 | 69.87 | – | – |
| MedThinkVQA test | raw | 2.64 | – | – | – | – | – |
| MedThinkVQA test | structured | 44.72 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 44.72 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 98.02 | – | 57.76 | – | 99.64 | 87.23 |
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

Unparsed first responses or all-invalid vote groups remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. The adapter digest is 2ae6dab5e8ddd9354e9449f7b4bc860435831c2db348dd14290f60b604142599. The scored data remain under /225045038/CausalDDx/outputs/q9_cvc_acl_v5_eval/qwen3_5_9b on the server.

The clinical matrix scores seven Derm7pt criteria separately from diagnosis. IU-Xray covers explicitly mentioned findings. Patient grouping is unavailable on some panels. The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 0 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 118 | 53 | 0 | 186 | 299 | 0 | 69.01 | 61.65 |
| I–II | 208 | 36 | 13 | 0 | 82 | 77 | 0 | 73.47 | 48.43 |
| III–IV | 241 | 55 | 19 | 0 | 49 | 118 | 0 | 74.32 | 70.66 |
| V–VI | 207 | 27 | 21 | 0 | 55 | 104 | 0 | 56.25 | 65.41 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

## Start mg4_cvc_acl_v5 clinical evaluation · 2026-12-17T23:59:30Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_mg4_cvc_acl_v5. Adapter SHA-256 is 2d6c4b2a241f2377f4158e15dc7c7888e13a25e0c8529062b99d1e2e87107552.

## Recheck the completed mg4_cvc_acl_v5 prediction shards · 2026-12-18T00:16:33Z

The original eight-rank invocation now checks all existing outputs. All seven panels passed the independent complete-shard check before this invocation. The comparison after this pass will require exact byte equality for all 112 archived prediction and metadata digests.

The 70-hour guard is d7_clinical_mg4_cvc_acl_v5. Adapter SHA-256 is 2d6c4b2a241f2377f4158e15dc7c7888e13a25e0c8529062b99d1e2e87107552.
