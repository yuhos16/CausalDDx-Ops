# TASK-004 · Start q9_outcome_acl_v2 vote evaluation

## Start q9_outcome_acl_v2 vote evaluation · 2026-12-16T20:33:10Z

All eight evaluation ranks are launching for qwen3_5_9b with 16 nested stochastic continuations for each of 720 MedThinkVQA and 395 Derm7pt questions. Conditional retries are disabled for the stochastic samples. Prefix IDs and sampled token IDs stay local for independent verification.

The 70-hour guard is d7_vote_q9_outcome_acl_v2. Adapter SHA-256 is 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_outcome_acl_v2/step_0000600`.

## Verify q9_outcome_acl_v2 vote endpoints · 2026-12-16T20:43:58Z

The Qwen3.5-9B Outcome-GRPO 600 Maj evaluation verified 17,840 generated responses, 16 shards and 10 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis_Maj@1 | structured | 73.42 | 58.12 | 54.17 | 54.46 | – | – |
| Derm7pt official_test_diagnosis_Maj@2 | structured | 73.42 | 58.12 | 53.80 | 54.46 | – | – |
| Derm7pt official_test_diagnosis_Maj@4 | structured | 74.43 | 58.50 | 55.75 | 56.44 | – | – |
| Derm7pt official_test_diagnosis_Maj@8 | structured | 75.19 | 58.64 | 56.65 | 58.42 | – | – |
| Derm7pt official_test_diagnosis_Maj@16 | structured | 74.68 | 57.75 | 57.02 | 57.43 | – | – |
| MedThinkVQA test_Maj@1 | structured | 42.92 | – | – | – | – | – |
| MedThinkVQA test_Maj@2 | structured | 42.92 | – | – | – | – | – |
| MedThinkVQA test_Maj@4 | structured | 43.61 | – | – | – | – | – |
| MedThinkVQA test_Maj@8 | structured | 43.89 | – | – | – | – | – |
| MedThinkVQA test_Maj@16 | structured | 43.47 | – | – | – | – | – |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt_maj | 10 | 6320 | 0.16 |
| MedThinkVQA_maj | 1 | 11520 | 0.01 |

Unparsed responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. Its seven explicit criteria are evaluated separately. IU-Xray includes only explicitly mentioned findings. Shared patient identities are unavailable. The adapter digest is 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e. The scored data remain under /225045038/CausalDDx/outputs/q9_outcome_acl_v2_eval/qwen3_5_9b on the server.

Nested stochastic draws use the same prefix and temperature 0.8 at each budget. In a tie the first sampled valid answer wins. Invalid votes are omitted, with all-invalid groups scored as failures.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_outcome_acl_v2/step_0000600`.

## Start q9_cvc_acl_v3 vote evaluation · 2026-12-16T20:44:08Z

All eight evaluation ranks are launching for qwen3_5_9b with 16 nested stochastic continuations for each of 720 MedThinkVQA and 395 Derm7pt questions. Conditional retries are disabled for the stochastic samples. Prefix IDs and sampled token IDs stay local for independent verification.

The 70-hour guard is d7_vote_q9_cvc_acl_v3. Adapter SHA-256 is 3ebf2671219eebb18104c9629ace0033a275aec22f45b5dcece66c0fd9f132c4.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_cvc_acl_v3/step_0000600`.

## Verify q9_cvc_acl_v3 vote endpoints · 2026-12-16T20:54:55Z

The Qwen3.5-9B CausalDDx (CVC-GRPO) 600 Maj evaluation verified 17,840 generated responses, 16 shards and 10 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis_Maj@1 | structured | 75.70 | 61.57 | 59.42 | 58.42 | – | – |
| Derm7pt official_test_diagnosis_Maj@2 | structured | 75.70 | 61.57 | 59.42 | 58.42 | – | – |
| Derm7pt official_test_diagnosis_Maj@4 | structured | 75.95 | 60.91 | 59.51 | 58.42 | – | – |
| Derm7pt official_test_diagnosis_Maj@8 | structured | 76.20 | 61.75 | 59.98 | 58.42 | – | – |
| Derm7pt official_test_diagnosis_Maj@16 | structured | 76.20 | 62.60 | 61.19 | 57.43 | – | – |
| MedThinkVQA test_Maj@1 | structured | 45.00 | – | – | – | – | – |
| MedThinkVQA test_Maj@2 | structured | 45.00 | – | – | – | – | – |
| MedThinkVQA test_Maj@4 | structured | 45.00 | – | – | – | – | – |
| MedThinkVQA test_Maj@8 | structured | 45.00 | – | – | – | – | – |
| MedThinkVQA test_Maj@16 | structured | 45.00 | – | – | – | – | – |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt_maj | 2 | 6320 | 0.03 |
| MedThinkVQA_maj | 0 | 11520 | 0.00 |

Unparsed responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. Its seven explicit criteria are evaluated separately. IU-Xray includes only explicitly mentioned findings. Shared patient identities are unavailable. The adapter digest is 3ebf2671219eebb18104c9629ace0033a275aec22f45b5dcece66c0fd9f132c4. The scored data remain under /225045038/CausalDDx/outputs/q9_cvc_acl_v3_eval/qwen3_5_9b on the server.

Nested stochastic draws use the same prefix and temperature 0.8 at each budget. In a tie the first sampled valid answer wins. Invalid votes are omitted, with all-invalid groups scored as failures.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_cvc_acl_v3/step_0000600`.
