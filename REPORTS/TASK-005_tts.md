# TASK-005 · Start q9_cvc_acl_v4 vote evaluation

## Start q9_cvc_acl_v4 vote evaluation · 2026-12-17T08:13:01Z

All eight evaluation ranks are launching for qwen3_5_9b with 16 nested stochastic continuations for each of 720 MedThinkVQA and 395 Derm7pt questions. Conditional retries are disabled for the stochastic samples. Prefix IDs and sampled token IDs stay local for independent verification.

The 70-hour guard is d7_vote_q9_cvc_acl_v4. Adapter SHA-256 is e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77.

## Verify q9_cvc_acl_v4 vote endpoints · 2026-12-17T08:23:55Z

The Qwen3.5-9B CausalDDx (CVC-GRPO) 600 Maj evaluation verified 17,840 generated responses, 16 shards and 10 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis_Maj@1 | structured | 73.16 | 56.52 | 54.88 | 59.41 | – | – |
| Derm7pt official_test_diagnosis_Maj@2 | structured | 73.16 | 56.52 | 54.88 | 59.41 | – | – |
| Derm7pt official_test_diagnosis_Maj@4 | structured | 74.94 | 59.24 | 57.77 | 58.42 | – | – |
| Derm7pt official_test_diagnosis_Maj@8 | structured | 74.43 | 58.76 | 57.05 | 59.41 | – | – |
| Derm7pt official_test_diagnosis_Maj@16 | structured | 75.44 | 59.60 | 57.33 | 61.39 | – | – |
| MedThinkVQA test_Maj@1 | structured | 44.58 | – | – | – | – | – |
| MedThinkVQA test_Maj@2 | structured | 44.58 | – | – | – | – | – |
| MedThinkVQA test_Maj@4 | structured | 45.28 | – | – | – | – | – |
| MedThinkVQA test_Maj@8 | structured | 45.00 | – | – | – | – | – |
| MedThinkVQA test_Maj@16 | structured | 44.86 | – | – | – | – | – |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt_maj | 5 | 6320 | 0.08 |
| MedThinkVQA_maj | 0 | 11520 | 0.00 |

Unparsed first responses or all-invalid vote groups remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. The adapter digest is e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77. The scored data remain under /225045038/CausalDDx/outputs/q9_cvc_acl_v4_eval/qwen3_5_9b on the server.

Nested stochastic draws use the same prefix and temperature 0.8 at each budget. In a tie the first sampled valid answer wins. Invalid votes are omitted, with all-invalid groups scored as failures.
