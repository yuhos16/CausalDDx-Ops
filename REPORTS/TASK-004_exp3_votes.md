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

## Verify Qwen3.5-9B CVC-TTS scaling · 2026-12-16T21:07:23Z

The Qwen3.5-9B verifier scored 34,907 observations from 17,840 draws with the frozen editor and matched domain-specific binary verification prompts. All 1,115 questions contribute to every point. N=1 agrees exactly with majority on the same trace. The terminal reference is the 600-update CVC policy. The two frozen SFT margins and the frozen base FiLM shift use the same checkpoint hashes as training. All sixteen input files and their generation manifests were verified against the original ordered samples.

| Data | N | Acc % | BAcc % | Macro F1 % | Melanoma sensitivity % | Same-policy Maj Acc % | Wins/losses vs Maj | Change from one draw pp [95% CI] |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedThinkVQA | 1 | 45.00 | – | – | – | 45.00 | 0/0 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | 2 | 44.72 | – | – | – | 45.00 | 4/6 | -0.28 [-1.11, +0.56] |
| MedThinkVQA | 4 | 45.42 | – | – | – | 45.00 | 7/4 | +0.42 [-0.69, +1.53] |
| MedThinkVQA | 8 | 45.14 | – | – | – | 45.00 | 3/2 | +0.14 [-1.11, +1.39] |
| MedThinkVQA | 16 | 44.58 | – | – | – | 45.00 | 2/5 | -0.42 [-1.81, +0.83] |
| Derm7pt | 1 | 75.70 | 61.57 | 59.42 | 58.42 | 75.70 | 0/0 | +0.00 [+0.00, +0.00] |
| Derm7pt | 2 | 75.95 | 60.05 | 58.32 | 59.41 | 75.70 | 4/3 | +0.25 [-1.01, +1.52] |
| Derm7pt | 4 | 75.70 | 60.82 | 59.42 | 58.42 | 75.95 | 1/2 | +0.00 [-1.77, +1.77] |
| Derm7pt | 8 | 75.44 | 61.26 | 59.47 | 56.44 | 76.20 | 0/3 | -0.25 [-2.03, +1.52] |
| Derm7pt | 16 | 75.19 | 61.17 | 59.31 | 56.44 | 76.20 | 0/4 | -0.51 [-2.28, +1.27] |

Candidate evidence weights use the exponential of twice the mean step score. Scores use parsed observation polarities with original support and directed change under the frozen intervention. Exact sampled token IDs and prefixes stay local for replay. Omit invalid labels from voting, retain all-invalid groups as errors and prefer the first sampled valid label for exact ties. The 10,000 paired resamples use complete questions across all budgets.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_cvc_acl_v3/step_0000600`.

## Audit Qwen3.5-9B scaling paired comparisons · 2026-12-16T21:07:38Z

For Qwen3.5-9B we resampled 10,000 sets of complete questions with all three decisions and all five budgets kept together. Percentages are accuracies and differences are in percentage points with paired percentile intervals. The two CVC decisions use identical sampled traces.

| Dataset | N | Outcome Maj % | CVC Maj % | CVC-TTS % | vs Outcome Maj [95% CI] | vs CVC Maj [95% CI] |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| MedThinkVQA | 1 | 42.92 | 45.00 | 45.00 | +2.08 [+0.69, +3.61] | +0.00 [+0.00, +0.00] |
| MedThinkVQA | 2 | 42.92 | 45.00 | 44.72 | +1.81 [+0.42, +3.33] | -0.28 [-1.11, +0.56] |
| MedThinkVQA | 4 | 43.61 | 45.00 | 45.42 | +1.81 [+0.42, +3.33] | +0.42 [-0.42, +1.39] |
| MedThinkVQA | 8 | 43.89 | 45.00 | 45.14 | +1.25 [+0.00, +2.50] | +0.14 [-0.42, +0.69] |
| MedThinkVQA | 16 | 43.47 | 45.00 | 44.58 | +1.11 [+0.00, +2.36] | -0.42 [-1.11, +0.28] |
| Derm7pt | 1 | 73.42 | 75.70 | 75.70 | +2.28 [-0.51, +5.06] | +0.00 [+0.00, +0.00] |
| Derm7pt | 2 | 73.42 | 75.70 | 75.95 | +2.53 [-0.25, +5.32] | +0.25 [-1.01, +1.52] |
| Derm7pt | 4 | 74.43 | 75.95 | 75.70 | +1.27 [-1.27, +3.80] | -0.25 [-1.01, +0.51] |
| Derm7pt | 8 | 75.19 | 76.20 | 75.44 | +0.25 [-2.03, +2.53] | -0.76 [-1.77, +0.00] |
| Derm7pt | 16 | 74.68 | 76.20 | 75.19 | +0.51 [-1.77, +2.78] | -1.01 [-2.03, -0.25] |

Every point uses the first N of the same sixteen draws. No invalid answer receives a vote and each all-invalid group counts as wrong. The second difference isolates the effect of changing vote weights. The first difference also includes a change of policy. Neither comparison measures variability across training seeds.

Local plot /225045038/CausalDDx/outputs/acl_paper/fig2_qwen.pdf has SHA-256 629cd56e3ec69af449d1f82cf045dddd277b4495190cd4971d8fac531a45123f. The numerical summary has SHA-256 c38a3ae1562fc2087ee5e1fcbe58120986a982e5185d9f8ee032f464ed4521e0.
