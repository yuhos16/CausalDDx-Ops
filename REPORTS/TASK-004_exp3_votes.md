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

## Explain matched CVC vote changes for Qwen3.5-9B · 2026-12-16T21:08:19Z

At 16 draws on MedThinkVQA, weighting changed 14/720 predictions, with 2 gains and 5 losses. Of the changes, 3 occurred on a tie for the top count. At 16 draws on Derm7pt, weighting changed 5/395 predictions, with 0 gains and 4 losses. Of the changes, 5 occurred on a tie for the top count.

Both decisions use identical CVC samples in the same order. The first valid answer among tied leaders wins the ordinary vote. Weighting uses the frozen prespecified rule at every budget. All-invalid prompts are scored as errors. Multiple labels means at least two distinct valid answers. The tie and strict columns split changed decisions according to whether the original top vote count was shared. Gains and losses compare the weighted decision with the original CVC vote. The remaining changed decisions switch between two errors.

| Dataset | N | Questions | All invalid | Multiple labels | Ties | Changed | Tie | Strict | Gains | Losses | Both wrong | Mixed | Concordance % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedThinkVQA | 1 | 720 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | – |
| MedThinkVQA | 2 | 720 | 0 | 54 | 54 | 18 | 18 | 0 | 4 | 6 | 8 | 26 | 42.31 |
| MedThinkVQA | 4 | 720 | 0 | 112 | 34 | 24 | 17 | 7 | 7 | 4 | 13 | 59 | 54.31 |
| MedThinkVQA | 8 | 720 | 0 | 143 | 10 | 10 | 6 | 4 | 3 | 2 | 5 | 82 | 50.90 |
| MedThinkVQA | 16 | 720 | 0 | 184 | 4 | 14 | 3 | 11 | 2 | 5 | 7 | 118 | 50.71 |
| Derm7pt | 1 | 395 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | – |
| Derm7pt | 2 | 395 | 0 | 29 | 29 | 9 | 9 | 0 | 4 | 3 | 2 | 23 | 47.83 |
| Derm7pt | 4 | 395 | 0 | 50 | 6 | 4 | 4 | 0 | 1 | 2 | 1 | 39 | 53.21 |
| Derm7pt | 8 | 395 | 0 | 67 | 8 | 3 | 3 | 0 | 0 | 3 | 0 | 54 | 51.75 |
| Derm7pt | 16 | 395 | 0 | 84 | 6 | 5 | 5 | 0 | 0 | 4 | 1 | 74 | 53.05 |

Mixed questions have both correct and incorrect valid draws. For each such question we compared every correct trace's mean verification score to every incorrect trace's. Concordance is the question-averaged fraction of wins, with a tie counting as one half. No evidence gives a neutral score. A dash indicates zero eligible questions. This conditional measure applies only to mixed samples and does not independently verify the claims in a trace.

[Replay method](https://github.com/yuhos16/CausalDDx/blob/main/docs/ACL_SPRINT2.md#explaining-changes-in-cvc-tts-votes). Local aggregate /225045038/CausalDDx/outputs/acl_paper/vote_details_q9.json has SHA-256 c0d7062d3952749ab42e61f0572fb15ef48b99a9c4b84b04ac12b111a23d72fa.

## Rebuild Qwen plots from numerical summaries · 2026-12-17T00:43:53Z

The offline reader reproduced the Qwen scaling plot and the frozen operator panel from aggregate values with identical PNG digests. The additional first-response plot includes all 24 paired clinical changes against Outcome. It shows improvements as well as declines, with descriptive 95% intervals. The provisional numeric digest is 400f0769eff2ad5892e439983a40502d2beaa1848abc0316d51cd83b2734b86e. The final report will include both backbones and a public block of measured values. The private images in Fig. 4 are excluded.

A draft with a single model failed its page bounds check. I shortened the footnote and verified the new layout and all limits. This was a rendering check. There was no change to scoring, prompts or training.

~~~
Traceback (most recent call last):
  File "<string>", line 1, in <module>
  File "/225045038/CausalDDx/scripts/plot_acl_effects.py", line 160, in draw
    raise ValueError("Off-page or overlapping label "+cells[i].get_text())
ValueError: Off-page or overlapping label Units are resampling groups. MedThinkVQA has 720 questions. DDI V–VI includes 48 malignant cases.
~~~

The new plot and table readers are in [the code checkout](https://github.com/yuhos16/CausalDDx/blob/d6e29ad/docs/ACL_SPRINT2.md#rebuild-aggregate-plots-on-a-machine-without-the-models). Each of the four cohort settings passed 363 tests. A scan through code d6e29ad and Ops d950780 checked both remote revisions and their reachable history. It found no credentials, weights, raw images or checkpoints.

## Start mg4_outcome_acl_v2 vote evaluation · 2026-12-17T02:08:41Z

All eight evaluation ranks are launching for medgemma_4b with 16 nested stochastic continuations for each of 720 MedThinkVQA and 395 Derm7pt questions. Conditional retries are disabled for the stochastic samples. Prefix IDs and sampled token IDs stay local for independent verification.

The 70-hour guard is d7_vote_mg4_outcome_acl_v2. Adapter SHA-256 is 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/mg4_outcome_acl_v2/step_0000600`.

## Verify mg4_outcome_acl_v2 vote endpoints · 2026-12-17T02:17:33Z

The MedGemma-4B Outcome-GRPO 600 Maj evaluation verified 17,840 generated responses, 16 shards and 10 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis_Maj@1 | structured | 69.11 | 53.09 | 51.60 | 48.51 | – | – |
| Derm7pt official_test_diagnosis_Maj@2 | structured | 69.11 | 53.09 | 51.60 | 48.51 | – | – |
| Derm7pt official_test_diagnosis_Maj@4 | structured | 70.38 | 56.09 | 55.22 | 50.50 | – | – |
| Derm7pt official_test_diagnosis_Maj@8 | structured | 70.13 | 55.89 | 54.91 | 49.50 | – | – |
| Derm7pt official_test_diagnosis_Maj@16 | structured | 69.62 | 56.46 | 54.87 | 49.50 | – | – |
| MedThinkVQA test_Maj@1 | structured | 43.33 | – | – | – | – | – |
| MedThinkVQA test_Maj@2 | structured | 43.33 | – | – | – | – | – |
| MedThinkVQA test_Maj@4 | structured | 45.00 | – | – | – | – | – |
| MedThinkVQA test_Maj@8 | structured | 45.14 | – | – | – | – | – |
| MedThinkVQA test_Maj@16 | structured | 44.31 | – | – | – | – | – |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt_maj | 1 | 6320 | 0.02 |
| MedThinkVQA_maj | 1 | 11520 | 0.01 |

Unparsed responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. Its seven explicit criteria are evaluated separately. IU-Xray includes only explicitly mentioned findings. Shared patient identities are unavailable. The adapter digest is 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2. The scored data remain under /225045038/CausalDDx/outputs/mg4_outcome_acl_v2_eval/medgemma_4b on the server.

Nested stochastic draws use the same prefix and temperature 0.8 at each budget. In a tie the first sampled valid answer wins. Invalid votes are omitted, with all-invalid groups scored as failures.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/mg4_outcome_acl_v2/step_0000600`.

## Start mg4_cvc_acl_v3 vote evaluation · 2026-12-17T02:17:43Z

All eight evaluation ranks are launching for medgemma_4b with 16 nested stochastic continuations for each of 720 MedThinkVQA and 395 Derm7pt questions. Conditional retries are disabled for the stochastic samples. Prefix IDs and sampled token IDs stay local for independent verification.

The 70-hour guard is d7_vote_mg4_cvc_acl_v3. Adapter SHA-256 is 1dcb5fd4efd595091dcf646702f2bdb675cdcc6b0d9a403e270c9c69b9a3bfaa.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/mg4_cvc_acl_v3/step_0000600`.

## Verify mg4_cvc_acl_v3 vote endpoints · 2026-12-17T02:26:48Z

The MedGemma-4B CausalDDx (CVC-GRPO) 600 Maj evaluation verified 17,840 generated responses, 16 shards and 10 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis_Maj@1 | structured | 68.35 | 59.54 | 55.54 | 54.46 | – | – |
| Derm7pt official_test_diagnosis_Maj@2 | structured | 68.35 | 59.54 | 55.54 | 54.46 | – | – |
| Derm7pt official_test_diagnosis_Maj@4 | structured | 67.85 | 59.94 | 55.52 | 51.49 | – | – |
| Derm7pt official_test_diagnosis_Maj@8 | structured | 69.37 | 61.92 | 57.67 | 53.47 | – | – |
| Derm7pt official_test_diagnosis_Maj@16 | structured | 68.61 | 61.13 | 56.95 | 52.48 | – | – |
| MedThinkVQA test_Maj@1 | structured | 44.58 | – | – | – | – | – |
| MedThinkVQA test_Maj@2 | structured | 44.58 | – | – | – | – | – |
| MedThinkVQA test_Maj@4 | structured | 44.58 | – | – | – | – | – |
| MedThinkVQA test_Maj@8 | structured | 44.86 | – | – | – | – | – |
| MedThinkVQA test_Maj@16 | structured | 45.00 | – | – | – | – | – |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt_maj | 0 | 6320 | 0.00 |
| MedThinkVQA_maj | 0 | 11520 | 0.00 |

Unparsed responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. Its seven explicit criteria are evaluated separately. IU-Xray includes only explicitly mentioned findings. Shared patient identities are unavailable. The adapter digest is 1dcb5fd4efd595091dcf646702f2bdb675cdcc6b0d9a403e270c9c69b9a3bfaa. The scored data remain under /225045038/CausalDDx/outputs/mg4_cvc_acl_v3_eval/medgemma_4b on the server.

Nested stochastic draws use the same prefix and temperature 0.8 at each budget. In a tie the first sampled valid answer wins. Invalid votes are omitted, with all-invalid groups scored as failures.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/mg4_cvc_acl_v3/step_0000600`.

## Verify MedGemma-4B CVC-TTS scaling · 2026-12-17T02:37:02Z

The MedGemma-4B verifier scored 42,535 observations from 17,840 draws with the frozen editor and matched domain-specific binary verification prompts. All 1,115 questions contribute to every point. N=1 agrees exactly with majority on the same trace. The terminal reference is the 600-update CVC policy. The two frozen SFT margins and the frozen base FiLM shift use the same checkpoint hashes as training. All sixteen input files and their generation manifests were verified against the original ordered samples.

| Data | N | Acc % | BAcc % | Macro F1 % | Melanoma sensitivity % | Same-policy Maj Acc % | Wins/losses vs Maj | Change from one draw pp [95% CI] |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedThinkVQA | 1 | 44.58 | – | – | – | 44.58 | 0/0 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | 2 | 44.58 | – | – | – | 44.58 | 9/9 | +0.00 [-1.11, +1.11] |
| MedThinkVQA | 4 | 44.31 | – | – | – | 44.58 | 7/9 | -0.28 [-1.67, +1.25] |
| MedThinkVQA | 8 | 45.14 | – | – | – | 44.86 | 9/7 | +0.56 [-0.97, +2.08] |
| MedThinkVQA | 16 | 44.44 | – | – | – | 45.00 | 2/6 | -0.14 [-1.81, +1.53] |
| Derm7pt | 1 | 68.35 | 59.54 | 55.54 | 54.46 | 68.35 | 0/0 | +0.00 [+0.00, +0.00] |
| Derm7pt | 2 | 68.61 | 61.20 | 56.87 | 52.48 | 68.35 | 4/3 | +0.25 [-1.01, +1.52] |
| Derm7pt | 4 | 68.10 | 60.54 | 55.94 | 52.48 | 67.85 | 2/1 | -0.25 [-2.03, +1.52] |
| Derm7pt | 8 | 69.11 | 61.83 | 57.36 | 53.47 | 69.37 | 0/1 | +0.76 [-1.27, +2.78] |
| Derm7pt | 16 | 68.61 | 61.13 | 56.95 | 52.48 | 68.61 | 0/0 | +0.25 [-1.77, +2.28] |

Candidate evidence weights use the exponential of twice the mean step score. Scores use parsed observation polarities with original support and directed change under the frozen intervention. Exact sampled token IDs and prefixes stay local for replay. Omit invalid labels from voting, retain all-invalid groups as errors and prefer the first sampled valid label for exact ties. The 10,000 paired resamples use complete questions across all budgets.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/mg4_cvc_acl_v3/step_0000600`.

## Audit MedGemma-4B scaling paired comparisons · 2026-12-17T02:37:18Z

For MedGemma-4B we resampled 10,000 sets of complete questions with all three decisions and all five budgets kept together. Percentages are accuracies and differences are in percentage points with paired percentile intervals. The two CVC decisions use identical sampled traces.

| Dataset | N | Outcome Maj % | CVC Maj % | CVC-TTS % | vs Outcome Maj [95% CI] | vs CVC Maj [95% CI] |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| MedThinkVQA | 1 | 43.33 | 44.58 | 44.58 | +1.25 [-0.83, +3.33] | +0.00 [+0.00, +0.00] |
| MedThinkVQA | 2 | 43.33 | 44.58 | 44.58 | +1.25 [-0.97, +3.47] | +0.00 [-1.11, +1.11] |
| MedThinkVQA | 4 | 45.00 | 44.58 | 44.31 | -0.69 [-2.50, +1.25] | -0.28 [-1.39, +0.83] |
| MedThinkVQA | 8 | 45.14 | 44.86 | 45.14 | +0.00 [-1.94, +1.81] | +0.28 [-0.83, +1.39] |
| MedThinkVQA | 16 | 44.31 | 45.00 | 44.44 | +0.14 [-1.39, +1.67] | -0.56 [-1.39, +0.14] |
| Derm7pt | 1 | 69.11 | 68.35 | 68.35 | -0.76 [-4.05, +2.53] | +0.00 [+0.00, +0.00] |
| Derm7pt | 2 | 69.11 | 68.35 | 68.61 | -0.51 [-3.80, +2.78] | +0.25 [-1.01, +1.52] |
| Derm7pt | 4 | 70.38 | 67.85 | 68.10 | -2.28 [-5.32, +0.76] | +0.25 [-0.51, +1.27] |
| Derm7pt | 8 | 70.13 | 69.37 | 69.11 | -1.01 [-4.05, +2.03] | -0.25 [-0.76, +0.00] |
| Derm7pt | 16 | 69.62 | 68.61 | 68.61 | -1.01 [-3.80, +1.77] | +0.00 [+0.00, +0.00] |

Every point uses the first N of the same sixteen draws. No invalid answer receives a vote and each all-invalid group counts as wrong. The second difference isolates the effect of changing vote weights. The first difference also includes a change of policy. Neither comparison measures variability across training seeds.

Local plot /225045038/CausalDDx/outputs/acl_paper/fig2_scaling.pdf has SHA-256 6f0627838644f91d06834a2f3941dbd63773cdd8b8eb22ccd5594f69447f160d. The numerical summary has SHA-256 499c0d07a9b5479e4c1078bb8eeb5ef0158411f01ffdfd8da71a2fa957c365b7.

## Explain matched CVC vote changes for MedGemma-4B · 2026-12-17T02:37:31Z

At 16 draws on MedThinkVQA, weighting changed 17/720 predictions, with 2 gains and 6 losses. Of the changes, 6 occurred on a tie for the top count. At 16 draws on Derm7pt, weighting changed 0/395 predictions, with 0 gains and 0 losses. Of the changes, 0 occurred on a tie for the top count.

Both decisions use identical CVC samples in the same order. The first valid answer among tied leaders wins the ordinary vote. Weighting uses the frozen prespecified rule at every budget. All-invalid prompts are scored as errors. Multiple labels means at least two distinct valid answers. The tie and strict columns split changed decisions according to whether the original top vote count was shared. Gains and losses compare the weighted decision with the original CVC vote. The remaining changed decisions switch between two errors.

| Dataset | N | Questions | All invalid | Multiple labels | Ties | Changed | Tie | Strict | Gains | Losses | Both wrong | Mixed | Concordance % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedThinkVQA | 1 | 720 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | – |
| MedThinkVQA | 2 | 720 | 0 | 63 | 63 | 31 | 31 | 0 | 9 | 9 | 13 | 42 | 52.38 |
| MedThinkVQA | 4 | 720 | 0 | 135 | 33 | 25 | 12 | 13 | 7 | 9 | 9 | 86 | 48.21 |
| MedThinkVQA | 8 | 720 | 0 | 183 | 20 | 22 | 10 | 12 | 9 | 7 | 6 | 112 | 49.07 |
| MedThinkVQA | 16 | 720 | 0 | 230 | 9 | 17 | 6 | 11 | 2 | 6 | 9 | 149 | 49.82 |
| Derm7pt | 1 | 395 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | – |
| Derm7pt | 2 | 395 | 0 | 32 | 32 | 8 | 8 | 0 | 4 | 3 | 1 | 27 | 53.70 |
| Derm7pt | 4 | 395 | 0 | 55 | 11 | 4 | 4 | 0 | 2 | 1 | 1 | 44 | 46.78 |
| Derm7pt | 8 | 395 | 0 | 79 | 4 | 1 | 0 | 1 | 0 | 1 | 0 | 62 | 44.75 |
| Derm7pt | 16 | 395 | 0 | 92 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 75 | 47.11 |

Mixed questions have both correct and incorrect valid draws. For each such question we compared every correct trace's mean verification score to every incorrect trace's. Concordance is the question-averaged fraction of wins, with a tie counting as one half. No evidence gives a neutral score. A dash indicates zero eligible questions. This conditional measure applies only to mixed samples and does not independently verify the claims in a trace.

[Replay method](https://github.com/yuhos16/CausalDDx/blob/main/docs/ACL_SPRINT2.md#explaining-changes-in-cvc-tts-votes). Local aggregate /225045038/CausalDDx/outputs/acl_paper/vote_details_mg4.json has SHA-256 856afefee3fe4fec352d1e8e005cdd6fcd9e467e7b5c4974eec36f7f6cb8e66a.
