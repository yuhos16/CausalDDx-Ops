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

## Verify nested voting and test-time interventions for q9_cvc_acl_v4 · 2026-12-17T08:46:25Z

At N=16, q9_cvc_acl_v4 with CVC-TTS scored Derm7pt 75.19% vs 75.44% for CVC majority and 74.68% for Outcome majority. MedThinkVQA 44.86% vs 44.86% for CVC majority and 43.47% for Outcome majority. The two same-policy methods used the same 17,840 sampled traces. All paired changes below use 10,000 question bootstrap replicates.

| Task | N | Outcome Maj % | CVC Maj % | TTS % | vs Outcome pp | vs CVC Maj pp | vs CVC gains/losses | vs N=1 pp | TTS BAcc % | Macro F1 % | Melanoma sensitivity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | 1 | 73.42 | 73.16 | 73.16 | -0.25 [-3.04, +2.53] | +0.00 [+0.00, +0.00] | 0/0 | +0.00 [+0.00, +0.00] | 56.52 | 54.88 | 59.41 |
| Derm7pt | 2 | 73.42 | 73.16 | 74.18 | +0.76 [-2.28, +3.80] | +1.01 [-0.76, +2.78] | 8/4 | +1.01 [-0.76, +2.78] | 59.78 | 58.16 | 58.42 |
| Derm7pt | 4 | 74.43 | 74.94 | 75.44 | +1.01 [-1.77, +3.80] | +0.51 [-1.01, +2.03] | 6/4 | +2.28 [+0.25, +4.30] | 61.61 | 59.44 | 60.40 |
| Derm7pt | 8 | 75.19 | 74.43 | 74.94 | -0.25 [-2.78, +2.28] | +0.51 [-1.01, +2.03] | 6/4 | +1.77 [-0.25, +4.05] | 60.16 | 58.24 | 59.41 |
| Derm7pt | 16 | 74.68 | 75.44 | 75.19 | +0.51 [-2.03, +3.04] | -0.25 [-1.27, +0.76] | 2/3 | +2.03 [+0.00, +4.05] | 58.26 | 57.29 | 62.38 |
| MedThinkVQA | 1 | 42.92 | 44.58 | 44.58 | +1.67 [+0.14, +3.19] | +0.00 [+0.00, +0.00] | 0/0 | +0.00 [+0.00, +0.00] | – | – | – |
| MedThinkVQA | 2 | 42.92 | 44.58 | 44.17 | +1.25 [-0.28, +2.78] | -0.42 [-1.25, +0.42] | 3/6 | -0.42 [-1.25, +0.42] | – | – | – |
| MedThinkVQA | 4 | 43.61 | 45.28 | 45.42 | +1.81 [+0.28, +3.33] | +0.14 [-0.83, +1.11] | 6/5 | +0.83 [-0.42, +2.08] | – | – | – |
| MedThinkVQA | 8 | 43.89 | 45.00 | 45.00 | +1.11 [-0.28, +2.50] | +0.00 [-0.83, +0.83] | 5/5 | +0.42 [-0.69, +1.53] | – | – | – |
| MedThinkVQA | 16 | 43.47 | 44.86 | 44.86 | +1.39 [+0.00, +2.78] | +0.00 [-0.97, +0.97] | 6/6 | +0.28 [-0.83, +1.39] | – | – | – |

| Task | Draws | Invalid | With evidence | Unique claims | Extra claims | Draws with repeats | With negative score | With positive drop |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | 6320 | 5 | 6320 | 18957 | 3 | 3 | 3709 | 5999 |
| MedThinkVQA | 11520 | 0 | 11520 | 21800 | 1 | 1 | 10304 | 8832 |

The fitted weights were eta 4.0, gamma_min 0.25 and gamma_flip 4.0. The source of all test decisions is the frozen selection b8d03b301ee6caa3f8b83677c4337912997541fe037711557dce72b528eaf8f1. The majority baseline uses the original Outcome seed 2027 draws. In both panels all-invalid groups are errors and retained. The intervals are descriptive paired percentile intervals. Individual sampled completions are never treated as independent questions. Negative verifier scores can occur on true claims. A nonzero sensitivity to a latent edit does not establish a causal clinical explanation.

Aggregate SHA-256 4ae647c4670234c29fed8fa83358854fe6e00c864dd030b8cf6a871a1815b2e0.

## Start mg4_cvc_acl_v4 vote evaluation · 2026-12-17T08:46:37Z

All eight evaluation ranks are launching for medgemma_4b with 16 nested stochastic continuations for each of 720 MedThinkVQA and 395 Derm7pt questions. Conditional retries are disabled for the stochastic samples. Prefix IDs and sampled token IDs stay local for independent verification.

The 70-hour guard is d7_vote_mg4_cvc_acl_v4. Adapter SHA-256 is 25b624cc2f29b9fc57da8cdf0e6150b2f877fa4164d4f28bebd520c319be43ad.

## Verify mg4_cvc_acl_v4 vote endpoints · 2026-12-17T08:55:40Z

The MedGemma-4B CausalDDx (CVC-GRPO) 600 Maj evaluation verified 17,840 generated responses, 16 shards and 10 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis_Maj@1 | structured | 69.37 | 58.69 | 56.21 | 56.44 | – | – |
| Derm7pt official_test_diagnosis_Maj@2 | structured | 69.37 | 58.69 | 56.21 | 56.44 | – | – |
| Derm7pt official_test_diagnosis_Maj@4 | structured | 69.37 | 57.83 | 55.40 | 57.43 | – | – |
| Derm7pt official_test_diagnosis_Maj@8 | structured | 70.13 | 59.47 | 57.20 | 57.43 | – | – |
| Derm7pt official_test_diagnosis_Maj@16 | structured | 69.62 | 58.88 | 56.52 | 57.43 | – | – |
| MedThinkVQA test_Maj@1 | structured | 44.72 | – | – | – | – | – |
| MedThinkVQA test_Maj@2 | structured | 44.72 | – | – | – | – | – |
| MedThinkVQA test_Maj@4 | structured | 44.58 | – | – | – | – | – |
| MedThinkVQA test_Maj@8 | structured | 44.44 | – | – | – | – | – |
| MedThinkVQA test_Maj@16 | structured | 44.58 | – | – | – | – | – |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt_maj | 4 | 6320 | 0.06 |
| MedThinkVQA_maj | 1 | 11520 | 0.01 |

Unparsed first responses or all-invalid vote groups remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. The adapter digest is 25b624cc2f29b9fc57da8cdf0e6150b2f877fa4164d4f28bebd520c319be43ad. The scored data remain under /225045038/CausalDDx/outputs/mg4_cvc_acl_v4_eval/medgemma_4b on the server.

Nested stochastic draws use the same prefix and temperature 0.8 at each budget. In a tie the first sampled valid answer wins. Invalid votes are omitted, with all-invalid groups scored as failures.

## Verify nested voting and test-time interventions for mg4_cvc_acl_v4 · 2026-12-17T09:14:17Z

At N=16, mg4_cvc_acl_v4 with CVC-TTS scored Derm7pt 69.87% vs 69.62% for CVC majority and 69.62% for Outcome majority. MedThinkVQA 44.72% vs 44.58% for CVC majority and 44.31% for Outcome majority. The two same-policy methods used the same 17,840 sampled traces. All paired changes below use 10,000 question bootstrap replicates.

| Task | N | Outcome Maj % | CVC Maj % | TTS % | vs Outcome pp | vs CVC Maj pp | vs CVC gains/losses | vs N=1 pp | TTS BAcc % | Macro F1 % | Melanoma sensitivity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | 1 | 69.11 | 69.37 | 69.37 | +0.25 [-2.78, +3.29] | +0.00 [+0.00, +0.00] | 0/0 | +0.00 [+0.00, +0.00] | 58.69 | 56.21 | 56.44 |
| Derm7pt | 2 | 69.11 | 69.37 | 68.35 | -0.76 [-3.80, +2.53] | -1.01 [-2.53, +0.25] | 2/6 | -1.01 [-2.53, +0.25] | 56.40 | 54.29 | 54.46 |
| Derm7pt | 4 | 70.38 | 69.37 | 68.86 | -1.52 [-4.30, +1.27] | -0.51 [-1.52, +0.51] | 1/3 | -0.51 [-2.03, +1.01] | 56.90 | 54.69 | 57.43 |
| Derm7pt | 8 | 70.13 | 70.13 | 69.62 | -0.51 [-3.29, +2.28] | -0.51 [-1.27, +0.00] | 0/2 | +0.25 [-1.52, +2.03] | 58.33 | 55.90 | 57.43 |
| Derm7pt | 16 | 69.62 | 69.62 | 69.87 | +0.25 [-2.53, +3.04] | +0.25 [+0.00, +0.76] | 1/0 | +0.51 [-1.01, +2.03] | 59.38 | 57.02 | 57.43 |
| MedThinkVQA | 1 | 43.33 | 44.72 | 44.72 | +1.39 [-0.83, +3.61] | +0.00 [+0.00, +0.00] | 0/0 | +0.00 [+0.00, +0.00] | – | – | – |
| MedThinkVQA | 2 | 43.33 | 44.72 | 44.58 | +1.25 [-0.97, +3.47] | -0.14 [-1.25, +0.97] | 7/8 | -0.14 [-1.25, +0.97] | – | – | – |
| MedThinkVQA | 4 | 45.00 | 44.58 | 44.86 | -0.14 [-2.22, +1.94] | +0.28 [-0.69, +1.25] | 7/5 | +0.14 [-1.25, +1.53] | – | – | – |
| MedThinkVQA | 8 | 45.14 | 44.44 | 44.86 | -0.28 [-2.22, +1.67] | +0.42 [-0.14, +1.11] | 4/1 | +0.14 [-1.25, +1.39] | – | – | – |
| MedThinkVQA | 16 | 44.31 | 44.58 | 44.72 | +0.42 [-1.25, +2.08] | +0.14 [-0.42, +0.69] | 3/2 | +0.00 [-1.39, +1.39] | – | – | – |

| Task | Draws | Invalid | With evidence | Unique claims | Extra claims | Draws with repeats | With negative score | With positive drop |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | 6320 | 4 | 6320 | 18767 | 193 | 193 | 4459 | 5620 |
| MedThinkVQA | 11520 | 1 | 11520 | 24428 | 3 | 3 | 10742 | 7259 |

The fitted weights were eta 0.5, gamma_min 0.25 and gamma_flip 0.5. The source of all test decisions is the frozen selection 7cfbfa2f8db6a99cb3f9fa649f849219f61bc0528ae33162a9a4f8f41eb7dcbb. The majority baseline uses the original Outcome seed 2027 draws. In both panels all-invalid groups are errors and retained. The intervals are descriptive paired percentile intervals. Individual sampled completions are never treated as independent questions. Negative verifier scores can occur on true claims. A nonzero sensitivity to a latent edit does not establish a causal clinical explanation.

Aggregate SHA-256 2c4e47e680bc33e10cbd90ad31675985eaab7ab43bf5972b91df0b1afffa160e.

## Verify the four Fig. 2 scaling panels · 2026-12-17T09:14:46Z

Both models and both test tasks are in the local Fig. 2. The accuracy panels show all three methods for the same 1,115 questions at each budget. The lower strips use the paired change against Outcome majority with pointwise 95% intervals. Differences from majority on the same CVC draws are available separately in the voting report.

| Model | Dataset | Method | N=1 | N=2 | N=4 | N=8 | N=16 | 16 minus 1 pp |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| qwen3_5_9b | Derm7pt | Outcome Maj | 73.42 | 73.42 | 74.43 | 75.19 | 74.68 | +1.27 |
| qwen3_5_9b | Derm7pt | CVC Maj | 73.16 | 73.16 | 74.94 | 74.43 | 75.44 | +2.28 |
| qwen3_5_9b | Derm7pt | CVC-TTS v4 | 73.16 | 74.18 | 75.44 | 74.94 | 75.19 | +2.03 |
| qwen3_5_9b | MedThinkVQA | Outcome Maj | 42.92 | 42.92 | 43.61 | 43.89 | 43.47 | +0.56 |
| qwen3_5_9b | MedThinkVQA | CVC Maj | 44.58 | 44.58 | 45.28 | 45.00 | 44.86 | +0.28 |
| qwen3_5_9b | MedThinkVQA | CVC-TTS v4 | 44.58 | 44.17 | 45.42 | 45.00 | 44.86 | +0.28 |
| medgemma_4b | Derm7pt | Outcome Maj | 69.11 | 69.11 | 70.38 | 70.13 | 69.62 | +0.51 |
| medgemma_4b | Derm7pt | CVC Maj | 69.37 | 69.37 | 69.37 | 70.13 | 69.62 | +0.25 |
| medgemma_4b | Derm7pt | CVC-TTS v4 | 69.37 | 68.35 | 68.86 | 69.62 | 69.87 | +0.51 |
| medgemma_4b | MedThinkVQA | Outcome Maj | 43.33 | 43.33 | 45.00 | 45.14 | 44.31 | +0.97 |
| medgemma_4b | MedThinkVQA | CVC Maj | 44.72 | 44.72 | 44.58 | 44.44 | 44.58 | -0.14 |
| medgemma_4b | MedThinkVQA | CVC-TTS v4 | 44.72 | 44.58 | 44.86 | 44.86 | 44.72 | +0.00 |

Local PDF /225045038/CausalDDx/outputs/v4/fig2_scaling.pdf with SHA-256 71a59c9b49c18fd8c47d02351f9c4e1e2b52c4ea48d34929dd94ec969504d109.

Local PNG /225045038/CausalDDx/outputs/v4/fig2_scaling.png with SHA-256 6682450be22fc3b8364a2bc5803c7e3e0f4a8eaeb525a2ab253e9eade1bfda2f.
