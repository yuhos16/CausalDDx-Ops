# TASK-012 · Observation polarity and visual interventions

## Frozen intervention design · 2026-12-19T04:56:09Z

Use all 395 Derm7pt diagnoses in each of twelve fixed policy arms. Run the eight text workers without a visual editor or any clinical labels. Seal their output. Run the eight visual workers on the same original first answers. Check both complete seals before joining the labels. No accuracy, annotation, training reward or intervention response selects a key or placebo. The original clinical evaluations were previously inspected. This audit cannot turn them into prospectively blinded data.

### Text intervention

Preserve the image, question and generated observation names in order. Extract the closed observation tags, omitting any preamble and subsequent differential or answer. Force the native opening answer tag, then greedily generate the diagnosis without a list of allowed tokens. Never substitute a closed retry. Recompute all five canonical answer strings by the full token chain. The probability excludes the closing tag. The original generated diagnosis, the forced continuation and the human label may differ.

Compare a matched wording control with all observation polarities inverted. Reverse both the status field and its predicate. Use exact short signed predicates where available. Where a free sentence cannot be safely negated, restate it symmetrically in both conditions, retaining the original name. Separately compare unchanged observation tags with the matched control and with the inversion. Report incomplete prefixes, lost formatting and disagreement with the original answer. A change demonstrates sensitivity to text. It cannot certify the truth or faithful origin of the original observations.

### Visual intervention

Use the image, original question and answer opening without observations or a differential. For the first nonconflicting named observation up to 128 characters, erase a cited presence or inject a cited absence. Use the same direction on one uncited checklist finding on that image. Draw from a case-specific random permutation with seed 2027 after removing checklist phrases appearing anywhere in the original trace. Unknown terms are flagged and retained. Preserve the separate registered-name subset. Cited and placebo edits can differ in magnitude or visual relevance. Report edit norms as well as direction-specific and vocabulary-restricted sensitivities.

Primary visual differences concern cases that the original generation diagnosed correctly. They are specified before the label join. The gap is the cited probability drop minus the uncited drop, with both measured against the same original answer probability. A positive gap is consistent with greater dependence on the cited evidence under this particular operator. It cannot establish real-world necessity. Every interval uses 10,000 matched case resamples stratified by diagnosis, conditional on each prespecified group. No across-endpoint adjustment is implied.

### Agreement between the fixed edit direction and the starting image

A random same-direction edit may act on a concept that is absent when a removal is requested, or present when an injection is requested. After the intervention seals and the claim mapping seal, repeat the visual comparison within prespecified groups of the original correct cases. Keep the original cited concept, placebo and direction fixed. Use the original exact-name checklist flag, without expanding the editor vocabulary or using the more permissive factuality matcher.

Classify the pair by whether the requested direction agrees with both starting annotations, only the cited one, only the uncited one, or neither. Unregistered names form a separate group so that every primary case is accounted for. Both means two annotated presences for removal or two annotated absences for injection. Show these directions separately as well. Use the same paired 10,000-draw protocol for drops and flips. Compare policies on the intersection of their both groups. Checklist labels never choose, replace or rerun an edit. This sensitivity cannot alter the main estimate or the leaderboard.

### Atomic observations and factual precision

The [claim precision addendum](../FEEDBACK/012_canonical_metrics_and_task012_addendum.md) extends the read-only replay to 18 policies. Include SFT, Outcome, Occlusion, VALOR and CausalDDx for each backbone, plus both matched Outcome and CausalDDx at 1,200 and 1,800 updates. The earlier vocabulary analysis motivated this retrospective audit. No further selection is allowed.

Adapt the supported atomic fact approach of [Min et al., EMNLP 2023](https://aclanthology.org/2023.emnlp-main.741/) to checklist annotations. Use only signed observations in the original structured first answers, before restatement or intervention. Normalize Unicode, spacing and case. Look for complete checklist phrases in the name and body independently. Accept exactly one distinct criterion across both. Multiple occurrences of that phrase inside a tag count once. An exact name conflicting with a second canonical phrase is ambiguous. The status supplies polarity. Report coverage, malformed and excluded observations. Pool all matched occurrences, including repeated tags. Report overall, present and absent precision along with contradicted presences divided by all matched presences. Signed deduplication and shared-case means are sensitivity analyses.

Freeze all claim assignments before reading target labels. Use the same 10,000 paired draws of 395 cases stratified by diagnosis across methods, signs and budgets. Recompute the ratios on each draw. Withhold an interval if even one denominator is zero or the observed data have fewer than two contributing cases. No claim replay adds a leaderboard row. Design SHA-256 f5b2053f18e4fa8ec3fde0245f0dcce3f9b715813c59e042db3bbf08448d06a3. Addendum SHA-256 e2685eac472d05c05256e91e17bca6359940273a3744364f71fe9813e93a296f.

### Provenance

Source fefbc5587bc2ffab69ce50fbc50e4548b9cee8fd. Four test configurations {'derm7pt_acl_v1': 979, 'derm7pt_v1': 978, 'train_filtered_v1': 978, 'original': 978}. Design SHA-256 54baba557799fa474a742791a2b9c6661b2774f756e20edd1f60c36abbe0b79d. Question SHA-256 a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263. Policy IDs ending in s1800 are fixed training horizons. SFT uses zero RL updates.

| Policy | RL updates | Adapter SHA-256 | Original eight-shard SHA-256 |
| --- | ---: | ---: | ---: |
| mg4_cvc_acl_1800_s1800 | 1800 | 1ff39eabe98d0676cd8b30bf1c196853319400ee71e823e17c0e7c7116bb6ebd | 7fb8a00ba41c34f37fd5d4e3fbfab60be8a945045565b71658ab3ff756bcc9bc |
| mg4_cvc_acl_v4 | 600 | 25b624cc2f29b9fc57da8cdf0e6150b2f877fa4164d4f28bebd520c319be43ad | 8da03bad2c8db1a165d4ef502c1a9cad45026be75a19345d7aa12fcf56740d94 |
| mg4_occlusion_acl_v2 | 600 | f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 5e6e367679246187f4a562d5e883ad53ae85dd5c52fea22bee33576287fe8543 |
| mg4_outcome_acl_1800_s1800 | 1800 | 401b99bb707ba13eb58408b1eae8e84fc5b9cdfa75b658d644ad6b71c72b1935 | d3b51e9a52f8c388a575e41e7494a2001ad8cd603671bc8fd40c175dc3aa7291 |
| mg4_outcome_acl_v2 | 600 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 50cedd319f1f58f3ce9386e9f275b083346d0e12a6334ca4b72feaeb73451d25 |
| mg4_sft_acl_v2 | 0 | 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 55bbb330e7641e14f4edf415194bef60223c3fbd17bc6860fe632a748dc4c4a3 |
| q9_cvc_acl_1800_s1800 | 1800 | e9feca1dfe561659dde177263711a704bc148ef8f71504ebdb08406b7f9cbd82 | 57b948dc4c664d87f76c9b29016692db6522a36e3d5508afa2bb6697ad78e7a4 |
| q9_cvc_acl_v4 | 600 | e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77 | aea1157f7b42342f73f860e2336ddd2527c1dca098a2202132cf55c6e6c3b961 |
| q9_occlusion_acl_v2 | 600 | 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 42d1f1010c6afdf96a182f82042fc91b138d55bf5d947a90a2d96f61d6b85dc0 |
| q9_outcome_acl_1800_s1800 | 1800 | 6b8d770e8735276fb4b870e7ab000c1332a8fc335ac1d1d88b8eb8a4c86db6fb | 954836b6a6409a2dc27a6a99af14a05bfad530f082d9e5e94a5af0d252475750 |
| q9_outcome_acl_v2 | 600 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | bd93e07dc2adc2a5530324f03d6b748707a4152ae7de52713752a8410556a017 |
| q9_sft_acl_v1 | 0 | 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | b9b8df564b34023926ad97075fb0a6a626f4fef0b7094e45cd7b31209b6844fe |

## Collect text interventions · 2026-12-19T04:56:23Z

Eight ranks started at 2026-12-19T04:56:21.492559+00:00. The observation test measures sensitivity to polarity changes under matched wording and saves a separate continuation with the original observation tags. All interventions share their original image and question. No Stage 1 operator is loaded.

## Collect visual interventions · 2026-12-19T05:02:18Z

Eight ranks started at 2026-12-19T05:02:16.746094+00:00. The text-only edits are sealed under SHA-256 f0d42d2a31dca7ffe189ce4421bd40227b60d752033b45bd1a90bdf14ce4da9c. The second path measures changes to the answer after edits to the visual input. It uses the original question with no generated rationale. Eligibility has no access to clinical targets.

Before opening targets for this study, we will cross-check the unedited probability path against the existing full-sequence likelihoods for the two shared 600-step CausalDDx adapters. This engineering check uses every eligible shared Derm7pt case, including incorrect diagnoses. It will report differences across all five log scores, normalized probabilities and top choices. We retain the registered scoring rules, thresholds and populations. Prior benchmark results are known.

## Compare polarity inversion and visual edits and audit signed factual claims · 2026-12-19T05:08:33Z

Both intervention paths cover twelve fixed policies with 395 source cases per policy. All 4,740 source decisions were checked against the original scoring archive. The two seals cover 192 independent files. A separate 18-policy replay covers 7,110 structured first answers with the same phrase-matching rule. The ledger adds only the twelve clinical continuations using the original observation tags. The changes under intervention have no corresponding new patient labels.

### CausalDDx at each fixed budget

Qwen3.5-9B is abbreviated q9 and MedGemma-4B mg4. Text flip rates are percentages of eligible prefixes. Log drops are measured in nats. Visual gaps are differences in probability drops, in percentage points. Positive values mean that the cited edit caused the larger drop. These are separate tests with separate eligibility rules.

| Policy | Text n | Flip % | Gold log drop | Visual n | Gap pp |
| --- | ---: | ---: | ---: | ---: | ---: |
| q9 CausalDDx 600 | 395 | 44.304 [39.494, 49.114] | 0.015 [-0.160, 0.177] | 301 | 3.405 [1.235, 5.599] |
| q9 CausalDDx 1800 | 395 | 27.089 [22.785, 31.392] | -0.336 [-0.530, -0.151] | 299 | 1.512 [-0.829, 3.924] |
| mg4 CausalDDx 600 | 395 | 46.835 [42.278, 51.392] | -5.177 [-5.920, -4.475] | 277 | 5.721 [2.914, 8.597] |
| mg4 CausalDDx 1800 | 395 | 13.165 [10.127, 16.456] | -0.965 [-1.280, -0.661] | 280 | 4.481 [1.260, 7.704] |

### Source coverage

Correct refers to the original diagnosis. Ineligible text prefixes are broken down by parser status. Omitted prose counts cases with material outside the observation tags. Conflicts are repeated names with differing signs. No key and no placebo can overlap. All visual cases require a key and an uncited control. Correct visual further requires a correct original diagnosis.

| Policy | Correct | Text n | Missing text | Omitted prose | Conflicts | No key | No placebo | Visual n | Correct visual |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 SFT-Only | 280 | 395 | 0 | 0 | 0 | 0 | 0 | 395 | 280 |
| q9 Outcome-GRPO 600 | 296 | 395 | 0 | 0 | 0 | 0 | 0 | 395 | 296 |
| q9 Occlusion-VPMI-GRPO 600 | 294 | 388 | incomplete 7 | 0 | 6 | 10 | 1 | 377 | 283 |
| q9 CausalDDx 600 | 301 | 395 | 0 | 0 | 0 | 0 | 0 | 395 | 301 |
| q9 Outcome-GRPO 1800 | 299 | 395 | 0 | 0 | 0 | 0 | 0 | 395 | 299 |
| q9 CausalDDx 1800 | 299 | 395 | 0 | 0 | 0 | 0 | 0 | 395 | 299 |
| mg4 SFT-Only | 253 | 395 | 0 | 0 | 0 | 0 | 0 | 395 | 253 |
| mg4 Outcome-GRPO 600 | 275 | 395 | 0 | 0 | 0 | 0 | 0 | 395 | 275 |
| mg4 Occlusion-VPMI-GRPO 600 | 273 | 389 | incomplete 4, missing 2 | 0 | 2 | 3 | 0 | 386 | 269 |
| mg4 CausalDDx 600 | 277 | 395 | 0 | 0 | 0 | 0 | 0 | 395 | 277 |
| mg4 Outcome-GRPO 1800 | 279 | 395 | 0 | 0 | 0 | 0 | 0 | 395 | 279 |
| mg4 CausalDDx 1800 | 280 | 395 | 0 | 0 | 0 | 0 | 0 | 395 | 280 |

### Clinical continuation with the original tags

Denominator 395 for every row. Unparsed includes missing prefixes. All rates are percentages. The forced answer opening omits the original differential. Even with unchanged tags, this is a different task from generating the entire trace.

| Policy | Unparsed | Missing | Acc | BAcc | Macro F1 | Melanoma sensitivity |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 SFT-Only | 0 | 0 | 66.84 | 44.98 | 39.41 | 72.28 |
| q9 Outcome-GRPO 600 | 2 | 0 | 71.65 | 56.76 | 55.63 | 65.35 |
| q9 Occlusion-VPMI-GRPO 600 | 7 | 7 | 71.90 | 58.44 | 58.05 | 67.33 |
| q9 CausalDDx 600 | 0 | 0 | 70.89 | 56.65 | 54.11 | 64.36 |
| q9 Outcome-GRPO 1800 | 3 | 0 | 72.91 | 60.03 | 57.25 | 64.36 |
| q9 CausalDDx 1800 | 0 | 0 | 74.43 | 59.91 | 59.04 | 62.38 |
| mg4 SFT-Only | 0 | 0 | 17.72 | 25.64 | 12.59 | 30.69 |
| mg4 Outcome-GRPO 600 | 0 | 0 | 30.63 | 36.80 | 25.11 | 66.34 |
| mg4 Occlusion-VPMI-GRPO 600 | 27 | 6 | 27.09 | 33.89 | 23.28 | 59.41 |
| mg4 CausalDDx 600 | 3 | 0 | 28.10 | 37.38 | 23.18 | 66.34 |
| mg4 Outcome-GRPO 1800 | 2 | 0 | 29.62 | 36.49 | 23.34 | 71.29 |
| mg4 CausalDDx 1800 | 12 | 0 | 37.47 | 43.30 | 32.56 | 61.39 |

### Paired text interventions

Matched compares a wording-matched prefix against the inverted prefix. Verbatim compares the original tags against the same inversion. Restatement compares the original tags against the matched prefix with unchanged polarity. Correct restricts the matched analysis to originally correct diagnoses. No restatement keeps only prefixes requiring no body substitution.

Flip requires two distinct valid greedy diagnoses. An invalid decision cannot count as a flip. The main denominator retains such trials. Valid flip additionally conditions on both greedy diagnoses being valid. Gold log drop uses the human label. Own log drop uses the original free answer when parsed. Both subtract post-intervention from pre-intervention log probability. The label string is scored as a complete token sequence.

| Policy | Comparison | n | Flips | Flip % | Valid flip % | Gold log drop | Own log drop |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 SFT-Only | Matched | 395 | 253 | 64.051 [60.000, 68.101] | 64.051 [60.000, 68.101] | 0.895 [0.828, 0.958] | 1.200 [1.133, 1.266] |
| q9 SFT-Only | Verbatim | 395 | 257 | 65.063 [61.013, 69.114] | 65.063 [61.013, 69.114] | 0.903 [0.834, 0.968] | 1.220 [1.151, 1.288] |
| q9 SFT-Only | Restatement | 395 | 5 | 1.266 [0.253, 2.532] | 1.266 [0.253, 2.532] | 0.008 [0.001, 0.016] | 0.020 [0.013, 0.027] |
| q9 SFT-Only | Correct | 280 | 188 | 67.143 [62.857, 71.071] | 67.143 [62.857, 71.071] | 1.301 [1.250, 1.353] | 1.301 [1.250, 1.353] |
| q9 SFT-Only | No restatement | 0 | — | — | — | — | — |
| q9 Outcome-GRPO 600 | Matched | 395 | 71 | 17.975 [14.430, 21.772] | 18.066 [14.430, 21.827] n=393 | -0.218 [-0.362, -0.086] | 0.322 [0.267, 0.375] n=394 |
| q9 Outcome-GRPO 600 | Verbatim | 395 | 70 | 17.722 [14.177, 21.519] | 17.812 [14.177, 21.574] n=393 | -0.270 [-0.427, -0.126] | 0.324 [0.267, 0.380] n=394 |
| q9 Outcome-GRPO 600 | Restatement | 395 | 4 | 1.013 [0.253, 2.025] | 1.018 [0.253, 2.041] n=393 | -0.052 [-0.072, -0.034] | 0.002 [-0.006, 0.010] n=394 |
| q9 Outcome-GRPO 600 | Correct | 296 | 42 | 14.189 [10.473, 18.243] | 14.286 [10.544, 18.305] n=294 | 0.310 [0.264, 0.356] | 0.310 [0.264, 0.356] |
| q9 Outcome-GRPO 600 | No restatement | 0 | — | — | — | — | — |
| q9 Occlusion-VPMI-GRPO 600 | Matched | 388 | 34 | 8.763 [6.186, 11.598] | 8.763 [6.186, 11.598] | -0.105 [-0.184, -0.029] | 0.164 [0.117, 0.211] |
| q9 Occlusion-VPMI-GRPO 600 | Verbatim | 388 | 34 | 8.763 [5.928, 11.598] | 8.763 [5.928, 11.598] | -0.129 [-0.214, -0.046] | 0.165 [0.116, 0.214] |
| q9 Occlusion-VPMI-GRPO 600 | Restatement | 388 | 2 | 0.515 [0.000, 1.289] | 0.515 [0.000, 1.289] | -0.024 [-0.039, -0.009] | 0.001 [-0.008, 0.010] |
| q9 Occlusion-VPMI-GRPO 600 | Correct | 291 | 20 | 6.873 [4.124, 9.966] | 6.873 [4.124, 9.966] | 0.122 [0.087, 0.159] | 0.122 [0.087, 0.159] |
| q9 Occlusion-VPMI-GRPO 600 | No restatement | 0 | — | — | — | — | — |
| q9 CausalDDx 600 | Matched | 395 | 175 | 44.304 [39.494, 49.114] | 44.304 [39.494, 49.114] | 0.015 [-0.160, 0.177] | 0.776 [0.700, 0.851] |
| q9 CausalDDx 600 | Verbatim | 395 | 175 | 44.304 [39.494, 49.114] | 44.304 [39.494, 49.114] | -0.057 [-0.246, 0.122] | 0.773 [0.695, 0.850] |
| q9 CausalDDx 600 | Restatement | 395 | 4 | 1.013 [0.253, 2.025] | 1.013 [0.253, 2.025] | -0.071 [-0.092, -0.052] | -0.003 [-0.010, 0.003] |
| q9 CausalDDx 600 | Correct | 301 | 123 | 40.864 [35.880, 45.847] | 40.864 [35.880, 45.847] | 0.768 [0.707, 0.828] | 0.768 [0.707, 0.828] |
| q9 CausalDDx 600 | No restatement | 0 | — | — | — | — | — |
| q9 Outcome-GRPO 1800 | Matched | 395 | 38 | 9.620 [6.835, 12.658] | 9.694 [6.870, 12.690] n=392 | -0.286 [-0.416, -0.163] | 0.171 [0.125, 0.217] n=394 |
| q9 Outcome-GRPO 1800 | Verbatim | 395 | 39 | 9.873 [7.089, 12.911] | 9.949 [7.107, 12.977] n=392 | -0.354 [-0.496, -0.218] | 0.168 [0.119, 0.217] n=394 |
| q9 Outcome-GRPO 1800 | Restatement | 395 | 5 | 1.266 [0.253, 2.532] | 1.276 [0.255, 2.545] n=392 | -0.067 [-0.090, -0.047] | -0.002 [-0.010, 0.005] n=394 |
| q9 Outcome-GRPO 1800 | Correct | 299 | 20 | 6.689 [4.013, 9.699] | 6.757 [4.054, 9.732] n=296 | 0.158 [0.115, 0.203] | 0.158 [0.115, 0.203] |
| q9 Outcome-GRPO 1800 | No restatement | 0 | — | — | — | — | — |
| q9 CausalDDx 1800 | Matched | 395 | 107 | 27.089 [22.785, 31.392] | 27.157 [22.901, 31.392] n=394 | -0.336 [-0.530, -0.151] | 0.484 [0.412, 0.553] |
| q9 CausalDDx 1800 | Verbatim | 395 | 107 | 27.089 [22.785, 31.392] | 27.089 [22.785, 31.392] | -0.410 [-0.622, -0.210] | 0.481 [0.407, 0.552] |
| q9 CausalDDx 1800 | Restatement | 395 | 3 | 0.759 [0.000, 1.772] | 0.761 [0.000, 1.772] n=394 | -0.074 [-0.097, -0.054] | -0.003 [-0.010, 0.004] |
| q9 CausalDDx 1800 | Correct | 299 | 63 | 21.070 [16.722, 25.418] | 21.070 [16.722, 25.418] | 0.431 [0.371, 0.492] | 0.431 [0.371, 0.492] |
| q9 CausalDDx 1800 | No restatement | 0 | — | — | — | — | — |
| mg4 SFT-Only | Matched | 395 | 193 | 48.861 [44.051, 53.671] | 48.861 [44.051, 53.671] | -5.091 [-5.458, -4.722] | -4.939 [-5.258, -4.616] |
| mg4 SFT-Only | Verbatim | 395 | 193 | 48.861 [44.051, 53.671] | 48.861 [44.051, 53.671] | -5.395 [-5.772, -5.014] | -5.288 [-5.618, -4.951] |
| mg4 SFT-Only | Restatement | 395 | 2 | 0.506 [0.000, 1.266] | 0.506 [0.000, 1.266] | -0.304 [-0.343, -0.265] | -0.349 [-0.388, -0.310] |
| mg4 SFT-Only | Correct | 253 | 114 | 45.059 [39.130, 50.988] | 45.059 [39.130, 50.988] | -5.574 [-5.847, -5.293] | -5.574 [-5.847, -5.293] |
| mg4 SFT-Only | No restatement | 0 | — | — | — | — | — |
| mg4 Outcome-GRPO 600 | Matched | 395 | 188 | 47.595 [43.038, 52.152] | 47.595 [43.038, 52.152] | -7.912 [-8.753, -7.088] | -7.704 [-8.555, -6.888] |
| mg4 Outcome-GRPO 600 | Verbatim | 395 | 187 | 47.342 [42.785, 51.899] | 47.342 [42.785, 51.899] | -7.973 [-8.817, -7.146] | -7.800 [-8.657, -6.972] |
| mg4 Outcome-GRPO 600 | Restatement | 395 | 9 | 2.278 [1.013, 3.797] | 2.278 [1.013, 3.797] | -0.061 [-0.187, 0.064] | -0.096 [-0.199, 0.010] |
| mg4 Outcome-GRPO 600 | Correct | 275 | 147 | 53.455 [48.364, 58.545] | 53.455 [48.364, 58.545] | -8.504 [-9.413, -7.606] | -8.504 [-9.413, -7.606] |
| mg4 Outcome-GRPO 600 | No restatement | 0 | — | — | — | — | — |
| mg4 Occlusion-VPMI-GRPO 600 | Matched | 389 | 92 | 23.650 [19.537, 27.763] | 28.931 [24.012, 33.951] n=318 | -1.166 [-1.624, -0.699] | -1.088 [-1.531, -0.626] |
| mg4 Occlusion-VPMI-GRPO 600 | Verbatim | 389 | 86 | 22.108 [18.252, 26.221] | 27.044 [22.327, 31.988] n=318 | -1.959 [-2.489, -1.415] | -1.889 [-2.411, -1.348] |
| mg4 Occlusion-VPMI-GRPO 600 | Restatement | 389 | 17 | 4.370 [2.571, 6.427] | 4.645 [2.703, 6.915] n=366 | -0.793 [-0.910, -0.674] | -0.801 [-0.919, -0.683] |
| mg4 Occlusion-VPMI-GRPO 600 | Correct | 272 | 59 | 21.691 [16.912, 26.838] | 26.941 [21.304, 33.028] n=219 | -1.599 [-2.146, -1.048] | -1.599 [-2.146, -1.048] |
| mg4 Occlusion-VPMI-GRPO 600 | No restatement | 0 | — | — | — | — | — |
| mg4 CausalDDx 600 | Matched | 395 | 185 | 46.835 [42.278, 51.392] | 47.315 [42.821, 51.816] n=391 | -5.177 [-5.920, -4.475] | -4.650 [-5.342, -3.985] |
| mg4 CausalDDx 600 | Verbatim | 395 | 191 | 48.354 [43.797, 52.911] | 48.849 [44.359, 53.333] n=391 | -6.894 [-7.766, -6.069] | -6.300 [-7.127, -5.500] |
| mg4 CausalDDx 600 | Restatement | 395 | 11 | 2.785 [1.266, 4.557] | 2.806 [1.276, 4.580] n=392 | -1.717 [-1.904, -1.538] | -1.650 [-1.842, -1.458] |
| mg4 CausalDDx 600 | Correct | 277 | 146 | 52.708 [48.014, 57.401] | 53.285 [48.708, 57.971] n=274 | -5.676 [-6.454, -4.908] | -5.676 [-6.454, -4.908] |
| mg4 CausalDDx 600 | No restatement | 0 | — | — | — | — | — |
| mg4 Outcome-GRPO 1800 | Matched | 395 | 134 | 33.924 [29.620, 38.228] | 34.359 [29.923, 38.817] n=390 | -3.903 [-4.392, -3.433] | -3.868 [-4.359, -3.383] |
| mg4 Outcome-GRPO 1800 | Verbatim | 395 | 134 | 33.924 [29.620, 38.228] | 34.359 [29.949, 38.776] n=390 | -4.212 [-4.721, -3.724] | -4.157 [-4.673, -3.645] |
| mg4 Outcome-GRPO 1800 | Restatement | 395 | 6 | 1.519 [0.506, 2.785] | 1.531 [0.509, 2.813] n=392 | -0.309 [-0.378, -0.242] | -0.289 [-0.357, -0.223] |
| mg4 Outcome-GRPO 1800 | Correct | 279 | 106 | 37.993 [32.975, 43.011] | 38.686 [33.577, 43.885] n=274 | -4.402 [-4.982, -3.843] | -4.402 [-4.982, -3.843] |
| mg4 Outcome-GRPO 1800 | No restatement | 0 | — | — | — | — | — |
| mg4 CausalDDx 1800 | Matched | 395 | 52 | 13.165 [10.127, 16.456] | 13.684 [10.400, 17.143] n=380 | -0.965 [-1.280, -0.661] | -0.577 [-0.851, -0.316] |
| mg4 CausalDDx 1800 | Verbatim | 395 | 59 | 14.937 [11.646, 18.481] | 15.405 [11.948, 19.010] n=383 | -1.661 [-2.039, -1.295] | -1.143 [-1.474, -0.830] |
| mg4 CausalDDx 1800 | Restatement | 395 | 16 | 4.051 [2.278, 6.076] | 4.211 [2.338, 6.366] n=380 | -0.696 [-0.808, -0.586] | -0.566 [-0.666, -0.469] |
| mg4 CausalDDx 1800 | Correct | 280 | 34 | 12.143 [8.571, 16.071] | 12.639 [8.889, 16.605] n=269 | -0.696 [-1.015, -0.383] | -0.696 [-1.015, -0.383] |
| mg4 CausalDDx 1800 | No restatement | 0 | — | — | — | — | — |

### Text continuation checks

A recovered answer equals the original free answer, conditional on a valid original. The next column reports the flip rate among recovered baselines, counting only changed valid diagnoses as flips. Before and after correctness refer to the original clinical label, with no new label assumed under intervention.

| Policy | Comparison | n | Pre invalid | Post invalid | Valid pairs | Recovery % | Flip after recovery % | Pre correct % | Post correct % |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 SFT-Only | Matched | 395 | 0 | 0 | 395 | 69.367 [65.057, 73.671] | 72.263 [67.871, 76.471] n=274 | 66.329 [62.025, 70.380] | 26.329 [24.810, 27.848] |
| q9 SFT-Only | Verbatim | 395 | 0 | 0 | 395 | 69.620 [65.316, 73.924] | 72.364 [68.014, 76.534] n=275 | 66.835 [62.532, 70.886] | 26.329 [24.810, 27.848] |
| q9 SFT-Only | Restatement | 395 | 0 | 0 | 395 | 69.620 [65.316, 73.924] | 0.364 [0.000, 1.145] n=275 | 66.835 [62.532, 70.886] | 66.329 [62.025, 70.380] |
| q9 Outcome-GRPO 600 | Matched | 395 | 2 | 0 | 393 | 85.787 [82.278, 89.086] n=394 | 15.385 [11.730, 19.242] n=338 | 72.152 [67.848, 76.203] | 68.608 [64.304, 72.911] |
| q9 Outcome-GRPO 600 | Verbatim | 395 | 2 | 0 | 393 | 85.533 [82.025, 88.832] n=394 | 15.134 [11.471, 18.951] n=337 | 71.646 [67.342, 75.696] | 68.608 [64.304, 72.911] |
| q9 Outcome-GRPO 600 | Restatement | 395 | 2 | 2 | 393 | 85.533 [82.025, 88.832] n=394 | 0.297 [0.000, 0.912] n=337 | 71.646 [67.342, 75.696] | 72.152 [67.848, 76.203] |
| q9 Occlusion-VPMI-GRPO 600 | Matched | 388 | 0 | 0 | 388 | 86.598 [83.247, 89.691] | 8.036 [5.279, 11.078] n=336 | 73.454 [69.330, 77.577] | 72.423 [68.299, 76.546] |
| q9 Occlusion-VPMI-GRPO 600 | Verbatim | 388 | 0 | 0 | 388 | 86.082 [82.732, 89.175] | 7.784 [5.075, 10.725] n=334 | 73.196 [69.072, 77.320] | 72.423 [68.299, 76.546] |
| q9 Occlusion-VPMI-GRPO 600 | Restatement | 388 | 0 | 0 | 388 | 86.082 [82.732, 89.175] | 0.000 [0.000, 0.000] n=334 | 73.196 [69.072, 77.320] | 73.454 [69.330, 77.577] |
| q9 CausalDDx 600 | Matched | 395 | 0 | 0 | 395 | 87.089 [83.797, 90.127] | 45.058 [39.883, 50.287] n=344 | 71.139 [66.835, 75.190] | 50.633 [46.835, 54.430] |
| q9 CausalDDx 600 | Verbatim | 395 | 0 | 0 | 395 | 86.582 [83.291, 89.873] | 45.029 [39.826, 50.150] n=342 | 70.886 [66.582, 74.937] | 50.633 [46.835, 54.430] |
| q9 CausalDDx 600 | Restatement | 395 | 0 | 0 | 395 | 86.582 [83.291, 89.873] | 0.292 [0.000, 0.898] n=342 | 70.886 [66.582, 74.937] | 71.139 [66.835, 75.190] |
| q9 Outcome-GRPO 1800 | Matched | 395 | 3 | 1 | 392 | 88.832 [85.570, 91.878] n=394 | 7.714 [5.014, 10.615] n=350 | 72.911 [68.608, 76.962] | 71.392 [67.089, 75.696] |
| q9 Outcome-GRPO 1800 | Verbatim | 395 | 3 | 1 | 392 | 88.325 [85.025, 91.392] n=394 | 7.471 [4.830, 10.315] n=348 | 72.911 [68.861, 76.962] | 71.392 [67.089, 75.696] |
| q9 Outcome-GRPO 1800 | Restatement | 395 | 3 | 3 | 392 | 88.325 [85.025, 91.392] n=394 | 0.287 [0.000, 0.882] n=348 | 72.911 [68.861, 76.962] | 72.911 [68.608, 76.962] |
| q9 CausalDDx 1800 | Matched | 395 | 1 | 0 | 394 | 91.899 [89.114, 94.430] | 25.895 [21.488, 30.303] n=363 | 74.937 [70.886, 78.734] | 66.582 [62.278, 70.886] |
| q9 CausalDDx 1800 | Verbatim | 395 | 0 | 0 | 395 | 91.899 [89.114, 94.430] | 25.895 [21.542, 30.278] n=363 | 74.430 [70.380, 78.481] | 66.582 [62.278, 70.886] |
| q9 CausalDDx 1800 | Restatement | 395 | 0 | 1 | 394 | 91.899 [89.114, 94.430] | 0.275 [0.000, 0.838] n=363 | 74.430 [70.380, 78.481] | 74.937 [70.886, 78.734] |
| mg4 SFT-Only | Matched | 395 | 0 | 0 | 395 | 11.646 [8.608, 14.684] | 47.826 [33.333, 62.222] n=46 | 17.975 [15.696, 20.253] | 25.063 [21.519, 28.608] |
| mg4 SFT-Only | Verbatim | 395 | 0 | 0 | 395 | 11.392 [8.354, 14.430] | 48.889 [34.146, 63.636] n=45 | 17.722 [15.443, 20.000] | 25.063 [21.519, 28.608] |
| mg4 SFT-Only | Restatement | 395 | 0 | 0 | 395 | 11.392 [8.354, 14.430] | 0.000 [0.000, 0.000] n=45 | 17.722 [15.443, 20.000] | 17.975 [15.696, 20.253] |
| mg4 Outcome-GRPO 600 | Matched | 395 | 0 | 0 | 395 | 32.911 [28.608, 37.215] | 10.000 [5.185, 15.386] n=130 | 31.392 [28.101, 34.684] | 52.405 [47.848, 56.962] |
| mg4 Outcome-GRPO 600 | Verbatim | 395 | 0 | 0 | 395 | 31.646 [27.342, 35.949] | 8.800 [4.132, 14.151] n=125 | 30.633 [27.342, 33.671] | 52.405 [47.848, 56.962] |
| mg4 Outcome-GRPO 600 | Restatement | 395 | 0 | 0 | 395 | 31.646 [27.342, 35.949] | 0.800 [0.000, 2.586] n=125 | 30.633 [27.342, 33.671] | 31.392 [28.101, 34.684] |
| mg4 Occlusion-VPMI-GRPO 600 | Matched | 389 | 23 | 54 | 318 | 32.905 [28.792, 37.018] | 27.344 [19.685, 35.212] n=128 | 28.792 [25.450, 32.134] | 25.193 [21.594, 28.792] |
| mg4 Occlusion-VPMI-GRPO 600 | Verbatim | 389 | 21 | 54 | 318 | 32.391 [28.278, 36.761] | 26.190 [18.699, 34.028] n=126 | 27.506 [24.165, 30.848] | 25.193 [21.594, 28.792] |
| mg4 Occlusion-VPMI-GRPO 600 | Restatement | 389 | 21 | 23 | 366 | 32.391 [28.278, 36.761] | 2.381 [0.000, 5.357] n=126 | 27.506 [24.165, 30.848] | 28.792 [25.450, 32.134] |
| mg4 CausalDDx 600 | Matched | 395 | 3 | 3 | 391 | 37.722 [33.671, 42.025] | 10.738 [6.081, 15.714] n=149 | 30.380 [27.342, 33.418] | 41.519 [37.468, 45.570] |
| mg4 CausalDDx 600 | Verbatim | 395 | 3 | 3 | 391 | 36.709 [32.658, 40.759] | 9.655 [5.195, 14.570] n=145 | 28.101 [25.063, 30.886] | 41.519 [37.468, 45.570] |
| mg4 CausalDDx 600 | Restatement | 395 | 3 | 3 | 392 | 36.709 [32.658, 40.759] | 0.690 [0.000, 2.190] n=145 | 28.101 [25.063, 30.886] | 30.380 [27.342, 33.418] |
| mg4 Outcome-GRPO 1800 | Matched | 395 | 2 | 5 | 390 | 34.937 [30.886, 39.241] | 4.348 [1.408, 8.065] n=138 | 29.620 [26.582, 32.658] | 46.076 [41.772, 50.380] |
| mg4 Outcome-GRPO 1800 | Verbatim | 395 | 2 | 5 | 390 | 34.937 [30.886, 38.987] | 4.348 [1.418, 8.088] n=138 | 29.620 [26.582, 32.658] | 46.076 [41.772, 50.380] |
| mg4 Outcome-GRPO 1800 | Restatement | 395 | 2 | 2 | 392 | 34.937 [30.886, 38.987] | 0.725 [0.000, 2.308] n=138 | 29.620 [26.582, 32.658] | 29.620 [26.582, 32.658] |
| mg4 CausalDDx 1800 | Matched | 395 | 14 | 7 | 380 | 48.608 [44.051, 53.165] | 10.417 [6.286, 14.872] n=192 | 39.241 [34.937, 43.544] | 40.506 [36.203, 44.810] |
| mg4 CausalDDx 1800 | Verbatim | 395 | 12 | 7 | 383 | 46.582 [42.025, 51.139] | 9.783 [5.729, 14.286] n=184 | 37.468 [33.418, 41.519] | 40.506 [36.203, 44.810] |
| mg4 CausalDDx 1800 | Restatement | 395 | 12 | 14 | 380 | 46.582 [42.025, 51.139] | 1.630 [0.000, 3.743] n=184 | 37.468 [33.418, 41.519] | 39.241 [34.937, 43.544] |

### Visual comprehensiveness and uncited control

The probability difference adapts the comprehensiveness measure of [DeYoung et al., ACL 2020](https://aclanthology.org/2020.acl-main.408/). We edit a visual representation and compare against a placebo edit. The original metric removes a textual rationale. The primary visual denominator is correct visual. Registered retains exact checklist keys. Both in editor retains pairs whose two names have stored embeddings. Positive erases a cited presence. Negative injects a cited absence. All visual removes the original-correctness condition. The reference answer for every probability difference is the original gold diagnosis. Each raw probability is the exponential of its full label log probability. The gap subtracts the placebo drop from the cited drop on the same case. Flip differences use the same ordering.

| Policy | Subset | n | Cited flip % | Placebo flip % | Flip gap pp | Cited drop pp | Placebo drop pp | Gap pp |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 SFT-Only | correct visual | 280 | 7.500 [4.643, 10.714] | 11.429 [7.857, 15.000] | -3.929 [-7.500, -0.714] | 2.117 [1.397, 2.843] | 5.888 [4.802, 7.027] | -3.772 [-4.875, -2.736] |
| q9 SFT-Only | registered | 280 | 7.500 [4.643, 10.714] | 11.429 [7.857, 15.000] | -3.929 [-7.500, -0.714] | 2.117 [1.397, 2.843] | 5.888 [4.802, 7.027] | -3.772 [-4.875, -2.736] |
| q9 SFT-Only | both in editor | 280 | 7.500 [4.643, 10.714] | 11.429 [7.857, 15.000] | -3.929 [-7.500, -0.714] | 2.117 [1.397, 2.843] | 5.888 [4.802, 7.027] | -3.772 [-4.875, -2.736] |
| q9 SFT-Only | positive | 72 | 2.778 [2.778, 2.778] | 4.167 [2.778, 6.944] | -1.389 [-4.167, 0.000] | -1.822 [-2.850, -0.823] | 0.729 [-0.557, 2.082] | -2.551 [-4.018, -1.156] |
| q9 SFT-Only | negative | 208 | 9.135 [5.288, 13.462] | 13.942 [9.615, 18.750] | -4.808 [-9.135, -0.481] | 3.480 [2.578, 4.381] | 7.674 [6.287, 9.061] | -4.194 [-5.546, -2.867] |
| q9 SFT-Only | all visual | 395 | 8.101 [5.570, 10.886] | 12.152 [9.114, 15.443] | -4.051 [-7.089, -1.013] | 1.139 [0.544, 1.726] | 3.430 [2.513, 4.358] | -2.291 [-3.240, -1.391] |
| q9 Outcome-GRPO 600 | correct visual | 296 | 9.459 [6.419, 12.838] | 9.459 [6.081, 12.838] | 0.000 [-3.716, 3.716] | 1.517 [-0.205, 3.314] | 1.734 [-0.147, 3.686] | -0.216 [-2.407, 1.983] |
| q9 Outcome-GRPO 600 | registered | 296 | 9.459 [6.419, 12.838] | 9.459 [6.081, 12.838] | 0.000 [-3.716, 3.716] | 1.517 [-0.205, 3.314] | 1.734 [-0.147, 3.686] | -0.216 [-2.407, 1.983] |
| q9 Outcome-GRPO 600 | both in editor | 296 | 9.459 [6.419, 12.838] | 9.459 [6.081, 12.838] | 0.000 [-3.716, 3.716] | 1.517 [-0.205, 3.314] | 1.734 [-0.147, 3.686] | -0.216 [-2.407, 1.983] |
| q9 Outcome-GRPO 600 | positive | 133 | 12.782 [7.519, 18.797] | 13.534 [8.271, 19.549] | -0.752 [-6.015, 4.511] | 1.523 [-1.245, 4.362] | 0.665 [-2.604, 4.046] | 0.857 [-2.410, 4.153] |
| q9 Outcome-GRPO 600 | negative | 163 | 6.748 [3.067, 10.429] | 6.135 [3.067, 9.816] | 0.613 [-3.681, 5.521] | 1.513 [-0.651, 3.854] | 2.606 [0.465, 4.873] | -1.092 [-3.866, 1.825] |
| q9 Outcome-GRPO 600 | all visual | 395 | 11.139 [8.101, 14.430] | 12.152 [9.114, 15.443] | -1.013 [-4.557, 2.532] | 0.614 [-1.004, 2.259] | 0.725 [-1.073, 2.489] | -0.111 [-2.090, 1.872] |
| q9 Occlusion-VPMI-GRPO 600 | correct visual | 283 | 11.661 [8.127, 15.548] | 9.541 [6.360, 13.074] | 2.120 [-2.120, 6.007] | 6.333 [4.207, 8.573] | 2.295 [0.432, 4.155] | 4.038 [1.393, 6.643] |
| q9 Occlusion-VPMI-GRPO 600 | registered | 0 | — | — | — | — | — | — |
| q9 Occlusion-VPMI-GRPO 600 | both in editor | 0 | — | — | — | — | — | — |
| q9 Occlusion-VPMI-GRPO 600 | positive | 262 | 11.069 [7.634, 14.885] | 9.924 [6.489, 13.740] | 1.145 [-3.053, 5.344] | 5.862 [3.704, 8.112] | 1.806 [-0.081, 3.669] | 4.056 [1.544, 6.696] |
| q9 Occlusion-VPMI-GRPO 600 | negative | 21 | 19.048 [4.762, 38.095] | 4.762 [0.000, 14.286] | 14.286 [-4.762, 33.333] | 12.212 [3.687, 21.297] | 8.402 [0.612, 18.122] | 3.810 [-9.434, 16.221] |
| q9 Occlusion-VPMI-GRPO 600 | all visual | 377 | 14.058 [10.610, 17.772] | 12.732 [9.549, 16.180] | 1.326 [-2.387, 5.040] | 4.085 [2.133, 6.065] | 0.870 [-0.887, 2.701] | 3.214 [0.907, 5.502] |
| q9 CausalDDx 600 | correct visual | 301 | 9.635 [6.645, 12.957] | 8.638 [5.648, 11.628] | 0.997 [-2.326, 4.319] | 6.721 [4.720, 8.826] | 3.317 [1.711, 5.020] | 3.405 [1.235, 5.599] |
| q9 CausalDDx 600 | registered | 301 | 9.635 [6.645, 12.957] | 8.638 [5.648, 11.628] | 0.997 [-2.326, 4.319] | 6.721 [4.720, 8.826] | 3.317 [1.711, 5.020] | 3.405 [1.235, 5.599] |
| q9 CausalDDx 600 | both in editor | 301 | 9.635 [6.645, 12.957] | 8.638 [5.648, 11.628] | 0.997 [-2.326, 4.319] | 6.721 [4.720, 8.826] | 3.317 [1.711, 5.020] | 3.405 [1.235, 5.599] |
| q9 CausalDDx 600 | positive | 0 | — | — | — | — | — | — |
| q9 CausalDDx 600 | negative | 301 | 9.635 [6.645, 12.957] | 8.638 [5.648, 11.628] | 0.997 [-2.326, 4.319] | 6.721 [4.720, 8.826] | 3.317 [1.711, 5.020] | 3.405 [1.235, 5.599] |
| q9 CausalDDx 600 | all visual | 395 | 11.899 [8.861, 15.190] | 10.886 [7.848, 14.177] | 1.013 [-2.278, 4.304] | 3.757 [1.954, 5.602] | 0.687 [-0.860, 2.204] | 3.070 [1.175, 5.001] |
| q9 Outcome-GRPO 1800 | correct visual | 299 | 7.023 [4.348, 10.033] | 7.692 [5.017, 10.702] | -0.669 [-4.348, 2.676] | 1.215 [-0.430, 2.922] | 3.380 [1.523, 5.311] | -2.165 [-4.347, -0.012] |
| q9 Outcome-GRPO 1800 | registered | 299 | 7.023 [4.348, 10.033] | 7.692 [5.017, 10.702] | -0.669 [-4.348, 2.676] | 1.215 [-0.430, 2.922] | 3.380 [1.523, 5.311] | -2.165 [-4.347, -0.012] |
| q9 Outcome-GRPO 1800 | both in editor | 299 | 7.023 [4.348, 10.033] | 7.692 [5.017, 10.702] | -0.669 [-4.348, 2.676] | 1.215 [-0.430, 2.922] | 3.380 [1.523, 5.311] | -2.165 [-4.347, -0.012] |
| q9 Outcome-GRPO 1800 | positive | 93 | 8.602 [3.226, 15.054] | 9.677 [4.301, 16.129] | -1.075 [-9.677, 7.527] | 2.770 [-0.940, 6.714] | 0.841 [-3.278, 4.916] | 1.929 [-2.207, 6.193] |
| q9 Outcome-GRPO 1800 | negative | 206 | 6.311 [3.398, 9.709] | 6.796 [3.883, 10.194] | -0.485 [-4.369, 2.913] | 0.513 [-1.243, 2.328] | 4.526 [2.556, 6.593] | -4.013 [-6.486, -1.722] |
| q9 Outcome-GRPO 1800 | all visual | 395 | 10.633 [7.595, 13.671] | 10.380 [7.342, 13.418] | 0.253 [-3.291, 3.797] | 0.115 [-1.492, 1.735] | 1.406 [-0.425, 3.260] | -1.291 [-3.312, 0.635] |
| q9 CausalDDx 1800 | correct visual | 299 | 9.699 [6.355, 13.043] | 9.699 [6.355, 13.043] | 0.000 [-3.344, 3.344] | 6.468 [4.096, 8.919] | 4.955 [3.102, 6.941] | 1.512 [-0.829, 3.924] |
| q9 CausalDDx 1800 | registered | 299 | 9.699 [6.355, 13.043] | 9.699 [6.355, 13.043] | 0.000 [-3.344, 3.344] | 6.468 [4.096, 8.919] | 4.955 [3.102, 6.941] | 1.512 [-0.829, 3.924] |
| q9 CausalDDx 1800 | both in editor | 299 | 9.699 [6.355, 13.043] | 9.699 [6.355, 13.043] | 0.000 [-3.344, 3.344] | 6.468 [4.096, 8.919] | 4.955 [3.102, 6.941] | 1.512 [-0.829, 3.924] |
| q9 CausalDDx 1800 | positive | 1 | 0.000 [—] | 0.000 [—] | 0.000 [—] | -0.023 [—] | -0.020 [—] | -0.002 [—] |
| q9 CausalDDx 1800 | negative | 298 | 9.732 [6.376, 13.087] | 9.732 [6.376, 13.087] | 0.000 [-3.356, 3.356] | 6.490 [4.116, 8.934] | 4.972 [3.092, 6.957] | 1.518 [-0.829, 3.891] |
| q9 CausalDDx 1800 | all visual | 395 | 14.177 [10.886, 17.722] | 12.405 [9.367, 15.696] | 1.772 [-1.772, 5.316] | 2.911 [0.765, 5.117] | 1.273 [-0.630, 3.178] | 1.638 [-0.430, 3.776] |
| mg4 SFT-Only | correct visual | 253 | 1.581 [0.395, 3.162] | 0.395 [0.000, 1.186] | 1.186 [0.000, 2.767] | 1.918 [1.238, 2.614] | 1.269 [0.505, 2.018] | 0.649 [-0.309, 1.619] |
| mg4 SFT-Only | registered | 253 | 1.581 [0.395, 3.162] | 0.395 [0.000, 1.186] | 1.186 [0.000, 2.767] | 1.918 [1.238, 2.614] | 1.269 [0.505, 2.018] | 0.649 [-0.309, 1.619] |
| mg4 SFT-Only | both in editor | 253 | 1.581 [0.395, 3.162] | 0.395 [0.000, 1.186] | 1.186 [0.000, 2.767] | 1.918 [1.238, 2.614] | 1.269 [0.505, 2.018] | 0.649 [-0.309, 1.619] |
| mg4 SFT-Only | positive | 21 | 0.000 [0.000, 0.000] | 0.000 [0.000, 0.000] | 0.000 [0.000, 0.000] | 9.374 [4.377, 15.151] | -2.427 [-9.395, 3.697] | 11.800 [3.375, 20.984] |
| mg4 SFT-Only | negative | 232 | 1.724 [0.431, 3.448] | 0.431 [0.000, 1.293] | 1.293 [0.000, 2.586] | 1.243 [0.700, 1.762] | 1.604 [1.051, 2.211] | -0.361 [-0.992, 0.219] |
| mg4 SFT-Only | all visual | 395 | 2.025 [0.759, 3.544] | 0.759 [0.000, 1.772] | 1.266 [0.000, 2.785] | 1.476 [0.927, 2.067] | 1.049 [0.480, 1.612] | 0.427 [-0.269, 1.176] |
| mg4 Outcome-GRPO 600 | correct visual | 275 | 5.818 [3.273, 8.727] | 8.727 [5.455, 12.000] | -2.909 [-6.182, 0.364] | 1.893 [-0.153, 3.928] | 5.136 [2.790, 7.512] | -3.243 [-5.395, -1.123] |
| mg4 Outcome-GRPO 600 | registered | 275 | 5.818 [3.273, 8.727] | 8.727 [5.455, 12.000] | -2.909 [-6.182, 0.364] | 1.893 [-0.153, 3.928] | 5.136 [2.790, 7.512] | -3.243 [-5.395, -1.123] |
| mg4 Outcome-GRPO 600 | both in editor | 275 | 5.818 [3.273, 8.727] | 8.727 [5.455, 12.000] | -2.909 [-6.182, 0.364] | 1.893 [-0.153, 3.928] | 5.136 [2.790, 7.512] | -3.243 [-5.395, -1.123] |
| mg4 Outcome-GRPO 600 | positive | 45 | 0.000 [0.000, 0.000] | 0.000 [0.000, 0.000] | 0.000 [0.000, 0.000] | 5.654 [1.525, 11.136] | 4.135 [0.165, 9.541] | 1.519 [-1.437, 4.196] |
| mg4 Outcome-GRPO 600 | negative | 230 | 6.957 [3.913, 10.435] | 10.435 [6.522, 14.348] | -3.478 [-7.391, 0.435] | 1.158 [-0.984, 3.285] | 5.332 [2.741, 8.078] | -4.175 [-6.714, -1.773] |
| mg4 Outcome-GRPO 600 | all visual | 395 | 7.342 [4.810, 10.127] | 8.101 [5.570, 10.886] | -0.759 [-3.797, 2.278] | 1.172 [-0.605, 2.917] | 3.309 [1.362, 5.224] | -2.137 [-4.112, -0.195] |
| mg4 Occlusion-VPMI-GRPO 600 | correct visual | 269 | 4.089 [1.859, 6.691] | 5.948 [3.346, 8.922] | -1.859 [-4.833, 1.115] | 3.663 [2.336, 5.028] | 1.614 [-0.044, 3.290] | 2.050 [0.371, 3.731] |
| mg4 Occlusion-VPMI-GRPO 600 | registered | 0 | — | — | — | — | — | — |
| mg4 Occlusion-VPMI-GRPO 600 | both in editor | 0 | — | — | — | — | — | — |
| mg4 Occlusion-VPMI-GRPO 600 | positive | 102 | 2.941 [0.000, 6.863] | 3.922 [0.980, 7.843] | -0.980 [-2.941, 0.000] | 3.384 [1.101, 5.873] | 5.204 [1.844, 8.644] | -1.821 [-4.960, 1.217] |
| mg4 Occlusion-VPMI-GRPO 600 | negative | 167 | 4.790 [1.796, 8.383] | 7.186 [3.593, 11.377] | -2.395 [-7.186, 2.395] | 3.834 [2.231, 5.535] | -0.579 [-2.146, 0.950] | 4.413 [2.587, 6.285] |
| mg4 Occlusion-VPMI-GRPO 600 | all visual | 386 | 3.627 [1.813, 5.447] | 4.922 [2.850, 7.254] | -1.295 [-3.627, 1.036] | 2.622 [1.601, 3.652] | 1.250 [0.035, 2.457] | 1.372 [0.144, 2.644] |
| mg4 CausalDDx 600 | correct visual | 277 | 15.884 [11.913, 20.217] | 5.415 [2.888, 8.303] | 10.469 [6.859, 14.440] | 7.404 [4.336, 10.603] | 1.684 [-0.115, 3.557] | 5.721 [2.914, 8.597] |
| mg4 CausalDDx 600 | registered | 277 | 15.884 [11.913, 20.217] | 5.415 [2.888, 8.303] | 10.469 [6.859, 14.440] | 7.404 [4.336, 10.603] | 1.684 [-0.115, 3.557] | 5.721 [2.914, 8.597] |
| mg4 CausalDDx 600 | both in editor | 277 | 15.884 [11.913, 20.217] | 5.415 [2.888, 8.303] | 10.469 [6.859, 14.440] | 7.404 [4.336, 10.603] | 1.684 [-0.115, 3.557] | 5.721 [2.914, 8.597] |
| mg4 CausalDDx 600 | positive | 3 | 0.000 [0.000, 0.000] | 0.000 [0.000, 0.000] | 0.000 [0.000, 0.000] | 1.552 [-0.000, 4.648] | 0.330 [-0.000, 0.983] | 1.222 [-0.000, 3.666] |
| mg4 CausalDDx 600 | negative | 274 | 16.058 [12.044, 20.438] | 5.474 [2.920, 8.394] | 10.584 [6.934, 14.599] | 7.468 [4.325, 10.684] | 1.698 [-0.167, 3.586] | 5.770 [2.963, 8.669] |
| mg4 CausalDDx 600 | all visual | 395 | 14.177 [10.886, 17.722] | 5.316 [3.291, 7.595] | 8.861 [5.823, 12.152] | 3.440 [0.790, 6.052] | 1.185 [-0.351, 2.707] | 2.254 [-0.160, 4.663] |
| mg4 Outcome-GRPO 1800 | correct visual | 279 | 2.867 [1.075, 5.018] | 5.376 [2.867, 7.885] | -2.509 [-5.376, 0.358] | 0.669 [-0.736, 2.094] | 3.029 [1.187, 5.020] | -2.360 [-4.438, -0.430] |
| mg4 Outcome-GRPO 1800 | registered | 279 | 2.867 [1.075, 5.018] | 5.376 [2.867, 7.885] | -2.509 [-5.376, 0.358] | 0.669 [-0.736, 2.094] | 3.029 [1.187, 5.020] | -2.360 [-4.438, -0.430] |
| mg4 Outcome-GRPO 1800 | both in editor | 279 | 2.867 [1.075, 5.018] | 5.376 [2.867, 7.885] | -2.509 [-5.376, 0.358] | 0.669 [-0.736, 2.094] | 3.029 [1.187, 5.020] | -2.360 [-4.438, -0.430] |
| mg4 Outcome-GRPO 1800 | positive | 33 | 0.000 [0.000, 0.000] | 3.030 [3.030, 3.030] | -3.030 [-3.030, -3.030] | 1.425 [-0.847, 3.561] | 5.501 [0.583, 12.755] | -4.076 [-10.889, 1.030] |
| mg4 Outcome-GRPO 1800 | negative | 246 | 3.252 [1.220, 5.691] | 5.691 [3.252, 8.537] | -2.439 [-5.691, 0.813] | 0.568 [-1.026, 2.146] | 2.698 [0.759, 4.756] | -2.130 [-4.193, -0.089] |
| mg4 Outcome-GRPO 1800 | all visual | 395 | 4.051 [2.278, 6.076] | 4.557 [2.532, 6.582] | -0.506 [-3.038, 2.025] | 0.687 [-0.586, 1.941] | 1.848 [0.242, 3.439] | -1.161 [-2.875, 0.535] |
| mg4 CausalDDx 1800 | correct visual | 280 | 12.143 [8.571, 16.071] | 7.500 [4.643, 10.714] | 4.643 [0.714, 8.571] | 10.434 [7.325, 13.619] | 5.953 [3.195, 8.769] | 4.481 [1.260, 7.704] |
| mg4 CausalDDx 1800 | registered | 22 | 9.091 [0.000, 22.727] | 9.091 [0.000, 18.182] | 0.000 [-18.182, 18.182] | 7.819 [1.521, 16.412] | -3.501 [-10.152, 2.565] | 11.319 [1.981, 22.564] |
| mg4 CausalDDx 1800 | both in editor | 280 | 12.143 [8.571, 16.071] | 7.500 [4.643, 10.714] | 4.643 [0.714, 8.571] | 10.434 [7.325, 13.619] | 5.953 [3.195, 8.769] | 4.481 [1.260, 7.704] |
| mg4 CausalDDx 1800 | positive | 259 | 12.355 [8.494, 16.602] | 7.336 [4.247, 10.811] | 5.019 [1.158, 8.880] | 10.615 [7.362, 13.923] | 6.733 [3.851, 9.751] | 3.882 [0.582, 7.177] |
| mg4 CausalDDx 1800 | negative | 21 | 9.524 [0.000, 23.810] | 9.524 [0.000, 23.810] | 0.000 [-19.048, 19.048] | 8.194 [1.676, 17.278] | -3.667 [-10.618, 2.728] | 11.861 [2.093, 23.506] |
| mg4 CausalDDx 1800 | all visual | 395 | 12.152 [9.114, 15.443] | 7.089 [4.810, 9.620] | 5.063 [2.025, 8.354] | 6.657 [4.246, 9.159] | 3.769 [1.691, 5.893] | 2.888 [0.536, 5.352] |

### Edit size, conditional probabilities and missingness

Conditional probability renormalizes across the five labels. Size uses the Frobenius norm of the realized visual perturbation after conversion back to the decoder dtype. A large size difference complicates interpretation of the gap. Valid flip gap restricts to cases with three valid continuations.

| Policy | Subset | n | Conditional gap pp | Log gap | Cited size | Placebo size | Valid flip gap pp |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 SFT-Only | correct visual | 280 | -3.766 [-4.894, -2.706] | -0.104 [-0.144, -0.066] | 49.972 [48.236, 51.974] | 66.480 [64.580, 68.462] | -3.929 [-7.500, -0.714] |
| q9 SFT-Only | registered | 280 | -3.766 [-4.894, -2.706] | -0.104 [-0.144, -0.066] | 49.972 [48.236, 51.974] | 66.480 [64.580, 68.462] | -3.929 [-7.500, -0.714] |
| q9 SFT-Only | both in editor | 280 | -3.766 [-4.894, -2.706] | -0.104 [-0.144, -0.066] | 49.972 [48.236, 51.974] | 66.480 [64.580, 68.462] | -3.929 [-7.500, -0.714] |
| q9 SFT-Only | positive | 72 | -2.282 [-3.773, -0.861] | 0.001 [-0.071, 0.076] | 54.943 [49.563, 61.300] | 65.770 [61.773, 70.068] | -1.389 [-4.167, 0.000] |
| q9 SFT-Only | negative | 208 | -4.279 [-5.659, -2.912] | -0.140 [-0.184, -0.098] | 48.251 [47.198, 49.309] | 66.726 [64.631, 68.874] | -4.808 [-9.135, -0.481] |
| q9 SFT-Only | all visual | 395 | -2.259 [-3.220, -1.330] | -0.068 [-0.102, -0.034] | 49.811 [48.342, 51.464] | 67.020 [65.300, 68.762] | -4.051 [-7.089, -1.013] |
| q9 Outcome-GRPO 600 | correct visual | 296 | -0.110 [-2.332, 2.105] | 0.038 [-0.038, 0.119] | 52.610 [50.928, 54.358] | 67.640 [64.946, 70.512] | 0.000 [-3.716, 3.716] |
| q9 Outcome-GRPO 600 | registered | 296 | -0.110 [-2.332, 2.105] | 0.038 [-0.038, 0.119] | 52.610 [50.928, 54.358] | 67.640 [64.946, 70.512] | 0.000 [-3.716, 3.716] |
| q9 Outcome-GRPO 600 | both in editor | 296 | -0.110 [-2.332, 2.105] | 0.038 [-0.038, 0.119] | 52.610 [50.928, 54.358] | 67.640 [64.946, 70.512] | 0.000 [-3.716, 3.716] |
| q9 Outcome-GRPO 600 | positive | 133 | 1.020 [-2.311, 4.393] | 0.113 [-0.025, 0.272] | 56.867 [53.961, 60.057] | 68.555 [64.121, 73.371] | -0.752 [-6.015, 4.511] |
| q9 Outcome-GRPO 600 | negative | 163 | -1.031 [-3.794, 1.909] | -0.023 [-0.095, 0.050] | 49.136 [47.713, 50.699] | 66.894 [63.776, 70.204] | 0.613 [-3.681, 5.521] |
| q9 Outcome-GRPO 600 | all visual | 395 | -0.022 [-2.009, 1.973] | 0.033 [-0.068, 0.136] | 53.371 [51.798, 55.011] | 67.901 [65.524, 70.377] | -1.013 [-4.557, 2.532] |
| q9 Occlusion-VPMI-GRPO 600 | correct visual | 283 | 4.093 [1.408, 6.744] | 0.201 [0.092, 0.320] | 86.373 [83.214, 89.567] | 69.690 [66.207, 73.300] | 2.120 [-2.120, 6.007] |
| q9 Occlusion-VPMI-GRPO 600 | registered | 0 | — | — | — | — | — |
| q9 Occlusion-VPMI-GRPO 600 | both in editor | 0 | — | — | — | — | — |
| q9 Occlusion-VPMI-GRPO 600 | positive | 262 | 4.096 [1.556, 6.772] | 0.213 [0.099, 0.344] | 87.421 [84.082, 90.763] | 70.243 [66.510, 74.114] | 1.145 [-3.053, 5.344] |
| q9 Occlusion-VPMI-GRPO 600 | negative | 21 | 4.050 [-9.233, 16.518] | 0.057 [-0.273, 0.334] | 73.298 [66.762, 81.093] | 62.794 [56.465, 69.492] | 14.286 [-4.762, 33.333] |
| q9 Occlusion-VPMI-GRPO 600 | all visual | 377 | 3.274 [0.943, 5.578] | 0.073 [-0.061, 0.208] | 85.265 [82.584, 88.012] | 68.801 [65.866, 71.855] | 1.326 [-2.387, 5.040] |
| q9 CausalDDx 600 | correct visual | 301 | 3.347 [1.145, 5.559] | 0.177 [0.065, 0.294] | 60.248 [59.687, 60.811] | 70.419 [67.187, 73.729] | 0.997 [-2.326, 4.319] |
| q9 CausalDDx 600 | registered | 301 | 3.347 [1.145, 5.559] | 0.177 [0.065, 0.294] | 60.248 [59.687, 60.811] | 70.419 [67.187, 73.729] | 0.997 [-2.326, 4.319] |
| q9 CausalDDx 600 | both in editor | 301 | 3.347 [1.145, 5.559] | 0.177 [0.065, 0.294] | 60.248 [59.687, 60.811] | 70.419 [67.187, 73.729] | 0.997 [-2.326, 4.319] |
| q9 CausalDDx 600 | positive | 0 | — | — | — | — | — |
| q9 CausalDDx 600 | negative | 301 | 3.347 [1.145, 5.559] | 0.177 [0.065, 0.294] | 60.248 [59.687, 60.811] | 70.419 [67.187, 73.729] | 0.997 [-2.326, 4.319] |
| q9 CausalDDx 600 | all visual | 395 | 3.038 [1.122, 4.990] | 0.198 [0.081, 0.318] | 60.135 [59.638, 60.629] | 70.110 [67.340, 72.977] | 1.013 [-2.278, 4.304] |
| q9 Outcome-GRPO 1800 | correct visual | 299 | -2.062 [-4.264, 0.108] | -0.051 [-0.132, 0.028] | 53.096 [50.908, 55.481] | 65.642 [63.758, 67.621] | -0.673 [-4.362, 2.721] n=297 |
| q9 Outcome-GRPO 1800 | registered | 299 | -2.062 [-4.264, 0.108] | -0.051 [-0.132, 0.028] | 53.096 [50.908, 55.481] | 65.642 [63.758, 67.621] | -0.673 [-4.362, 2.721] n=297 |
| q9 Outcome-GRPO 1800 | both in editor | 299 | -2.062 [-4.264, 0.108] | -0.051 [-0.132, 0.028] | 53.096 [50.908, 55.481] | 65.642 [63.758, 67.621] | -0.673 [-4.362, 2.721] n=297 |
| q9 Outcome-GRPO 1800 | positive | 93 | 2.177 [-1.994, 6.483] | 0.113 [-0.030, 0.275] | 64.842 [58.019, 72.141] | 64.109 [60.900, 67.521] | -1.075 [-9.677, 7.527] |
| q9 Outcome-GRPO 1800 | negative | 206 | -3.976 [-6.462, -1.682] | -0.125 [-0.219, -0.045] | 47.794 [46.791, 48.843] | 66.335 [63.989, 68.754] | -0.490 [-4.390, 2.985] n=204 |
| q9 Outcome-GRPO 1800 | all visual | 395 | -1.205 [-3.232, 0.742] | 0.061 [-0.048, 0.173] | 53.489 [51.312, 55.823] | 66.428 [64.640, 68.281] | 0.254 [-3.291, 3.797] n=393 |
| q9 CausalDDx 1800 | correct visual | 299 | 1.507 [-0.863, 3.956] | 0.111 [0.011, 0.218] | 60.196 [59.623, 60.754] | 70.368 [67.158, 73.700] | 0.000 [-3.344, 3.344] |
| q9 CausalDDx 1800 | registered | 299 | 1.507 [-0.863, 3.956] | 0.111 [0.011, 0.218] | 60.196 [59.623, 60.754] | 70.368 [67.158, 73.700] | 0.000 [-3.344, 3.344] |
| q9 CausalDDx 1800 | both in editor | 299 | 1.507 [-0.863, 3.956] | 0.111 [0.011, 0.218] | 60.196 [59.623, 60.754] | 70.368 [67.158, 73.700] | 0.000 [-3.344, 3.344] |
| q9 CausalDDx 1800 | positive | 1 | -0.000 [—] | -0.000 [—] | 53.698 [—] | 56.302 [—] | 0.000 [—] |
| q9 CausalDDx 1800 | negative | 298 | 1.512 [-0.864, 3.947] | 0.111 [0.012, 0.219] | 60.218 [59.665, 60.785] | 70.416 [67.196, 73.883] | 0.000 [-3.356, 3.356] |
| q9 CausalDDx 1800 | all visual | 395 | 1.667 [-0.430, 3.830] | 0.178 [0.053, 0.310] | 60.135 [59.638, 60.629] | 70.113 [67.347, 72.977] | 1.772 [-1.772, 5.316] |
| mg4 SFT-Only | correct visual | 253 | 1.146 [0.040, 2.268] | 0.046 [-0.018, 0.109] | 171.159 [166.799, 175.675] | 145.328 [140.385, 150.478] | 1.364 [0.000, 3.071] n=220 |
| mg4 SFT-Only | registered | 253 | 1.146 [0.040, 2.268] | 0.046 [-0.018, 0.109] | 171.159 [166.799, 175.675] | 145.328 [140.385, 150.478] | 1.364 [0.000, 3.071] n=220 |
| mg4 SFT-Only | both in editor | 253 | 1.146 [0.040, 2.268] | 0.046 [-0.018, 0.109] | 171.159 [166.799, 175.675] | 145.328 [140.385, 150.478] | 1.364 [0.000, 3.071] n=220 |
| mg4 SFT-Only | positive | 21 | 14.521 [4.765, 24.926] | 0.837 [0.281, 1.415] | 173.790 [167.847, 179.862] | 156.516 [140.937, 171.206] | 0.000 [0.000, 0.000] n=8 |
| mg4 SFT-Only | negative | 232 | -0.065 [-0.798, 0.657] | -0.026 [-0.064, 0.013] | 170.921 [166.385, 175.724] | 144.315 [139.211, 149.663] | 1.415 [0.000, 2.913] n=212 |
| mg4 SFT-Only | all visual | 395 | 0.920 [0.107, 1.789] | 0.041 [-0.030, 0.113] | 170.449 [166.998, 174.034] | 146.022 [141.973, 150.230] | 1.558 [0.000, 3.438] n=321 |
| mg4 Outcome-GRPO 600 | correct visual | 275 | -2.872 [-5.032, -0.793] | -0.101 [-0.318, 0.110] | 172.723 [168.517, 177.118] | 144.950 [140.180, 149.861] | -3.070 [-6.867, 0.465] n=228 |
| mg4 Outcome-GRPO 600 | registered | 275 | -2.872 [-5.032, -0.793] | -0.101 [-0.318, 0.110] | 172.723 [168.517, 177.118] | 144.950 [140.180, 149.861] | -3.070 [-6.867, 0.465] n=228 |
| mg4 Outcome-GRPO 600 | both in editor | 275 | -2.872 [-5.032, -0.793] | -0.101 [-0.318, 0.110] | 172.723 [168.517, 177.118] | 144.950 [140.180, 149.861] | -3.070 [-6.867, 0.465] n=228 |
| mg4 Outcome-GRPO 600 | positive | 45 | 0.012 [-2.630, 2.267] | 0.399 [0.150, 0.639] | 169.712 [165.001, 174.431] | 147.586 [138.772, 155.938] | 0.000 [0.000, 0.000] n=41 |
| mg4 Outcome-GRPO 600 | negative | 230 | -3.436 [-6.013, -1.005] | -0.199 [-0.444, 0.041] | 173.312 [168.569, 178.193] | 144.435 [139.157, 150.117] | -3.743 [-8.287, 0.543] n=187 |
| mg4 Outcome-GRPO 600 | all visual | 395 | -1.681 [-3.670, 0.296] | 0.083 [-0.128, 0.297] | 172.132 [168.448, 175.981] | 146.837 [142.793, 151.024] | -0.617 [-4.154, 2.857] n=324 |
| mg4 Occlusion-VPMI-GRPO 600 | correct visual | 269 | 0.832 [-0.935, 2.607] | 0.061 [-0.085, 0.208] | 112.735 [107.713, 117.841] | 156.248 [150.788, 161.761] | -1.734 [-6.135, 2.500] n=173 |
| mg4 Occlusion-VPMI-GRPO 600 | registered | 0 | — | — | — | — | — |
| mg4 Occlusion-VPMI-GRPO 600 | both in editor | 0 | — | — | — | — | — |
| mg4 Occlusion-VPMI-GRPO 600 | positive | 102 | -1.065 [-3.842, 1.741] | -0.293 [-0.609, 0.042] | 116.895 [108.515, 125.814] | 164.278 [155.333, 173.915] | -1.887 [-6.000, 0.000] n=53 |
| mg4 Occlusion-VPMI-GRPO 600 | negative | 167 | 1.991 [-0.298, 4.386] | 0.277 [0.151, 0.400] | 110.194 [104.459, 116.312] | 151.344 [145.002, 158.127] | -1.667 [-7.759, 4.274] n=120 |
| mg4 Occlusion-VPMI-GRPO 600 | all visual | 386 | 0.691 [-0.609, 2.033] | 0.131 [-0.021, 0.283] | 112.122 [107.816, 116.523] | 157.335 [152.700, 162.097] | -1.271 [-4.959, 2.242] n=236 |
| mg4 CausalDDx 600 | correct visual | 277 | 5.609 [2.520, 8.748] | 0.848 [0.547, 1.154] | 184.635 [178.027, 191.474] | 140.875 [137.321, 144.407] | 11.454 [7.048, 16.000] n=227 |
| mg4 CausalDDx 600 | registered | 277 | 5.609 [2.520, 8.748] | 0.848 [0.547, 1.154] | 184.635 [178.027, 191.474] | 140.875 [137.321, 144.407] | 11.454 [7.048, 16.000] n=227 |
| mg4 CausalDDx 600 | both in editor | 277 | 5.609 [2.520, 8.748] | 0.848 [0.547, 1.154] | 184.635 [178.027, 191.474] | 140.875 [137.321, 144.407] | 11.454 [7.048, 16.000] n=227 |
| mg4 CausalDDx 600 | positive | 3 | 1.221 [0.000, 3.661] | 0.013 [-0.000, 0.038] | 180.333 [112.000, 221.641] | 160.537 [128.542, 181.659] | 0.000 [0.000, 0.000] |
| mg4 CausalDDx 600 | negative | 274 | 5.657 [2.508, 8.844] | 0.857 [0.553, 1.170] | 184.682 [178.085, 191.368] | 140.660 [137.140, 144.226] | 11.607 [7.207, 16.171] n=224 |
| mg4 CausalDDx 600 | all visual | 395 | 2.240 [-0.251, 4.769] | 0.713 [0.445, 0.993] | 186.233 [180.449, 191.958] | 141.037 [137.994, 144.097] | 9.786 [6.104, 13.538] n=327 |
| mg4 Outcome-GRPO 1800 | correct visual | 279 | -1.961 [-4.158, 0.116] | -0.172 [-0.327, -0.023] | 166.034 [162.102, 170.097] | 145.044 [140.104, 150.111] | -3.318 [-7.144, 0.474] n=211 |
| mg4 Outcome-GRPO 1800 | registered | 279 | -1.961 [-4.158, 0.116] | -0.172 [-0.327, -0.023] | 166.034 [162.102, 170.097] | 145.044 [140.104, 150.111] | -3.318 [-7.144, 0.474] n=211 |
| mg4 Outcome-GRPO 1800 | both in editor | 279 | -1.961 [-4.158, 0.116] | -0.172 [-0.327, -0.023] | 166.034 [162.102, 170.097] | 145.044 [140.104, 150.111] | -3.318 [-7.144, 0.474] n=211 |
| mg4 Outcome-GRPO 1800 | positive | 33 | 1.157 [0.147, 1.919] | -0.031 [-0.192, 0.086] | 173.837 [167.605, 179.963] | 146.544 [133.955, 159.084] | -3.333 [-3.704, -3.030] n=30 |
| mg4 Outcome-GRPO 1800 | negative | 246 | -2.379 [-4.793, -0.142] | -0.191 [-0.366, -0.022] | 164.988 [160.691, 169.566] | 144.843 [139.576, 150.102] | -3.315 [-7.650, 1.064] n=181 |
| mg4 Outcome-GRPO 1800 | all visual | 395 | -0.919 [-2.744, 0.890] | -0.047 [-0.199, 0.104] | 166.107 [162.592, 169.788] | 145.966 [141.667, 150.350] | -1.014 [-4.276, 2.166] n=296 |
| mg4 CausalDDx 1800 | correct visual | 280 | 9.160 [5.540, 12.833] | 0.933 [0.580, 1.303] | 166.730 [160.048, 173.672] | 155.399 [150.834, 160.137] | 6.707 [0.649, 12.583] n=164 |
| mg4 CausalDDx 1800 | registered | 22 | 13.096 [3.350, 24.525] | 1.437 [0.718, 2.190] | 188.168 [162.313, 217.248] | 154.667 [132.854, 180.067] | 0.000 [-18.182, 20.000] n=20 |
| mg4 CausalDDx 1800 | both in editor | 280 | 9.160 [5.540, 12.833] | 0.933 [0.580, 1.303] | 166.730 [160.048, 173.672] | 155.399 [150.834, 160.137] | 6.707 [0.649, 12.583] n=164 |
| mg4 CausalDDx 1800 | positive | 259 | 8.791 [5.037, 12.660] | 0.879 [0.499, 1.275] | 165.061 [158.190, 172.044] | 155.342 [150.932, 159.988] | 7.586 [1.418, 13.856] n=145 |
| mg4 CausalDDx 1800 | negative | 21 | 13.722 [3.533, 25.663] | 1.609 [0.925, 2.325] | 187.311 [160.500, 217.002] | 156.102 [133.330, 182.378] | 0.000 [-19.048, 21.053] n=19 |
| mg4 CausalDDx 1800 | all visual | 395 | 7.550 [4.705, 10.449] | 0.947 [0.617, 1.284] | 170.552 [164.721, 176.469] | 154.934 [151.126, 158.798] | 6.883 [2.410, 11.628] n=247 |


| Policy | Correct visual | Base invalid | Cited invalid | Placebo invalid | All valid | Base recovery % | Valid cited flip % | Valid placebo flip % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 SFT-Only | 280 | 0 | 0 | 0 | 280 | 72.857 [67.857, 77.857] | 7.500 [4.643, 10.714] | 11.429 [7.857, 15.000] |
| q9 Outcome-GRPO 600 | 296 | 0 | 0 | 0 | 296 | 88.851 [85.473, 92.230] | 9.459 [6.419, 12.838] | 9.459 [6.081, 12.838] |
| q9 Occlusion-VPMI-GRPO 600 | 283 | 0 | 0 | 0 | 283 | 91.873 [88.693, 94.700] | 11.661 [8.127, 15.548] | 9.541 [6.360, 13.074] |
| q9 CausalDDx 600 | 301 | 0 | 0 | 0 | 301 | 88.704 [85.382, 92.027] | 9.635 [6.645, 12.957] | 8.638 [5.648, 11.628] |
| q9 Outcome-GRPO 1800 | 299 | 1 | 2 | 1 | 297 | 90.301 [86.957, 93.311] | 7.071 [4.362, 10.067] n=297 | 7.744 [5.017, 10.811] n=297 |
| q9 CausalDDx 1800 | 299 | 0 | 0 | 0 | 299 | 95.318 [92.977, 97.324] | 9.699 [6.355, 13.043] | 9.699 [6.355, 13.043] |
| mg4 SFT-Only | 253 | 19 | 23 | 24 | 220 | 11.067 [8.696, 13.439] | 1.754 [0.431, 3.540] n=228 | 0.446 [0.000, 1.370] n=224 |
| mg4 Outcome-GRPO 600 | 275 | 25 | 25 | 30 | 228 | 55.273 [50.182, 60.364] | 6.780 [3.766, 10.000] n=236 | 10.213 [6.494, 14.163] n=235 |
| mg4 Occlusion-VPMI-GRPO 600 | 269 | 64 | 79 | 72 | 173 | 31.970 [27.138, 36.803] | 6.111 [2.874, 9.783] n=180 | 8.556 [4.736, 12.778] n=187 |
| mg4 CausalDDx 600 | 277 | 32 | 29 | 25 | 227 | 53.791 [48.736, 58.845] | 19.130 [14.410, 24.034] n=230 | 6.250 [3.376, 9.426] n=240 |
| mg4 Outcome-GRPO 1800 | 279 | 43 | 44 | 49 | 211 | 47.312 [42.652, 52.330] | 3.556 [1.345, 6.167] n=225 | 6.881 [3.721, 10.245] n=218 |
| mg4 CausalDDx 1800 | 280 | 86 | 47 | 81 | 164 | 39.643 [35.357, 44.286] | 18.994 [13.514, 24.719] n=179 | 11.932 [7.471, 16.763] n=176 |

### Between-policy checks

Differences subtract the comparison arm from CausalDDx. Text uses common eligible prefixes. Visual uses common eligible cases where both original policies were correct. The visual columns are differences of within-policy cited-minus-placebo effects. These comparisons still allow the two policies to cite different findings. Intervals are conditional on the scored prompts and policies. They quantify case uncertainty for one training seed. An interval containing zero leaves the direction unresolved.

| First | Comparison | Text n | Flip pp | Gold log drop | Own log drop | Visual n | Flip gaps pp | Raw gaps pp | Conditional gaps pp |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | 389 | -10.540 [-15.424, -5.913] | 0.201 [-0.334, 0.709] | 0.518 [0.011, 0.991] | 259 | 6.178 [1.158, 11.583] | 3.136 [-0.415, 6.770] | 8.674 [4.483, 13.062] |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | 395 | -20.759 [-25.823, -15.443] | 2.938 [2.504, 3.385] | 3.291 [2.839, 3.750] | 267 | 6.367 [1.498, 11.236] | 6.972 [3.081, 10.882] | 11.247 [6.730, 15.741] |
| mg4 CausalDDx 1800 | mg4 SFT-Only | 395 | -35.696 [-41.266, -29.873] | 4.126 [3.694, 4.552] | 4.362 [3.981, 4.733] | 233 | 2.575 [-1.717, 6.867] | 3.334 [-0.205, 6.981] | 6.716 [2.826, 10.656] |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | 389 | 23.393 [16.967, 29.563] | -3.992 [-4.710, -3.284] | -3.536 [-4.131, -2.944] | 255 | 13.725 [8.627, 18.824] | 4.388 [0.881, 7.941] | 5.552 [1.480, 9.644] |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | 395 | -0.759 [-5.316, 3.797] | 2.735 [2.227, 3.267] | 3.054 [2.509, 3.609] | 260 | 13.077 [8.077, 18.462] | 9.124 [5.773, 12.647] | 9.152 [5.491, 12.947] |
| mg4 CausalDDx 600 | mg4 SFT-Only | 395 | -2.025 [-8.861, 4.810] | -0.085 [-0.739, 0.560] | 0.288 [-0.335, 0.905] | 224 | 10.714 [5.804, 15.625] | 5.845 [2.384, 9.526] | 5.516 [1.648, 9.490] |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | 388 | 17.784 [13.402, 22.165] | -0.193 [-0.362, -0.032] | 0.314 [0.244, 0.385] | 275 | -1.455 [-6.182, 3.273] | -2.435 [-5.613, 0.765] | -2.461 [-5.630, 0.747] |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | 395 | 17.468 [13.418, 21.519] | -0.049 [-0.171, 0.070] | 0.316 [0.255, 0.377] n=394 | 292 | 1.027 [-3.767, 5.822] | 3.425 [0.071, 6.833] | 3.308 [-0.092, 6.746] |
| q9 CausalDDx 1800 | q9 SFT-Only | 395 | -36.962 [-42.785, -30.886] | -1.230 [-1.394, -1.074] | -0.716 [-0.800, -0.630] | 265 | 4.528 [-0.755, 9.811] | 5.792 [2.906, 8.680] | 5.785 [2.879, 8.739] |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | 388 | 35.309 [30.412, 40.464] | 0.150 [-0.001, 0.295] | 0.608 [0.526, 0.689] | 276 | -2.174 [-7.246, 3.261] | -0.578 [-3.500, 2.528] | -0.682 [-3.619, 2.459] |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | 395 | 26.329 [21.266, 31.392] | 0.233 [0.138, 0.324] | 0.463 [0.394, 0.534] n=394 | 290 | 1.034 [-4.138, 6.552] | 3.960 [1.087, 6.862] | 3.789 [0.911, 6.722] |
| q9 CausalDDx 600 | q9 SFT-Only | 395 | -19.747 [-25.316, -13.924] | -0.880 [-1.021, -0.744] | -0.424 [-0.501, -0.344] | 264 | 6.061 [1.136, 10.985] | 8.179 [5.490, 10.997] | 8.104 [5.365, 10.996] |

### Receipts

Every bracketed interval is a percentile 95% case interval from 10,000 diagnosis-stratified draws with seed 2027. Alternative denominators are printed with individual estimates. An em dash means no estimate, or insufficient observations to form a full interval. No endpoint selected a policy, key, sign or continuation. These measures describe model behavior on a retrospective test set. They do not establish clinical necessity or safety.

| Artifact | SHA-256 |
| --- | ---: |
| design | 54baba557799fa474a742791a2b9c6661b2774f756e20edd1f60c36abbe0b79d |
| seal | dc041cd1515d48cae1500d39d165ea8b5549bed0c5a22e0f465d3566022e5636 |
| summary | 410da024a80c7923db571ecd9892ba3b164b0db225c3d461a5532f466bbebd8e |
| targets | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| guard design | af3d8dbe93fc00e12c2db0de0282b644ab5a4cce21605424e508b6251bbe7963 |
| guard faith_text | a93234c4f341cfc3cc274832b9be350e6c8c825f3437d0aa29f254bd0ab4ab54 |
| guard seal_text | da7fe183933aff3eca1a0e27878499dc89b00a274d5688a229b440133bdc79ec |
| guard faith_visual | 485e87236713cdfed5e9c39c5dd19da9e6b87bb4a3062d8875146fde8dd94523 |
| guard seal_visual | a0c9152a41602649a7ef5c6418b13a79a20b9d23a24d828341ae45e210a8fc1a |
| guard likelihood_check | 361cee07c312ca2e072df8fd12c380c3bded7604fe8fc59be283347d4f2f2810 |
| guard faith_results | e9e4ee6a03e193fe151f5daea4e7cf439a945e1cccd23d0d2fc808d0898432b4 |
| text seal | f0d42d2a31dca7ffe189ce4421bd40227b60d752033b45bd1a90bdf14ce4da9c |
| visual seal | 1bc9dc8fbc0e77478a6073be3e3e50c36fa0dd6978b014fe04b24c2c66ceb3ea |
| checklist labels | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |


### Do both edits agree with the annotated starting image?

The random placebo and the direction were committed before diagnosis or checklist labels were joined. For instance, removing a present cited finding and removing an absent control are unequal tasks. This analysis keeps the original assignments and stratifies them after both intervention seals. Both means two annotated presences for removal or two annotated absences for injection. Cited only, placebo only and neither describe which starting labels agree with the requested direction. Outside means the exact cited key has no checklist annotation. Its presence or absence remains unknown. These five groups are disjoint. All originally correct eligible cases remain in the primary analysis.

The final columns compare the primary cited-minus-placebo probability drop with the same contrast on the both subset. All drops and changes are in percentage points. A missing estimate is distinct from zero.

| Arm | Correct pairs | Both | Cited only | Placebo only | Neither | Outside | All pairs | Both agree |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4 CausalDDx 1800 | 280 | 21 | 0 | 0 | 1 | 258 | 4.481 [1.260, 7.704] | 11.861 [2.093, 23.506] |
| mg4 CausalDDx 600 | 277 | 206 | 60 | 6 | 5 | 0 | 5.721 [2.914, 8.597] | 6.200 [2.766, 9.601] |
| mg4 Occlusion-VPMI-GRPO 600 | 269 | 0 | 0 | 0 | 0 | 269 | 2.050 [0.371, 3.731] | — |
| mg4 Outcome-GRPO 1800 | 279 | 184 | 38 | 36 | 21 | 0 | -2.360 [-4.438, -0.430] | -3.007 [-5.536, -0.572] |
| mg4 Outcome-GRPO 600 | 275 | 174 | 53 | 34 | 14 | 0 | -3.243 [-5.395, -1.123] | -4.704 [-7.468, -2.041] |
| mg4 SFT-Only 0 | 253 | 164 | 39 | 35 | 15 | 0 | 0.649 [-0.309, 1.619] | 0.345 [-0.777, 1.476] |
| q9 CausalDDx 1800 | 299 | 203 | 72 | 9 | 15 | 0 | 1.512 [-0.829, 3.924] | 0.648 [-2.120, 3.418] |
| q9 CausalDDx 600 | 301 | 207 | 72 | 7 | 15 | 0 | 3.405 [1.235, 5.599] | 3.233 [0.388, 6.083] |
| q9 Occlusion-VPMI-GRPO 600 | 283 | 0 | 0 | 0 | 0 | 283 | 4.038 [1.393, 6.643] | — |
| q9 Outcome-GRPO 1800 | 299 | 161 | 63 | 46 | 29 | 0 | -2.165 [-4.347, -0.012] | -0.168 [-2.619, 2.196] |
| q9 Outcome-GRPO 600 | 296 | 157 | 65 | 36 | 38 | 0 | -0.216 [-2.407, 1.983] | 0.880 [-1.421, 3.367] |
| q9 SFT-Only 0 | 280 | 157 | 47 | 51 | 25 | 0 | -3.772 [-4.875, -2.736] | -3.679 [-5.262, -2.124] |

Both erase and both inject subdivide the both group. Each row uses one set of 10,000 paired diagnosis-stratified draws. We check the unrounded sum over the five groups against the original effects and the first four against the registered-key analysis. This does not equate edit strength, prevalences or visual salience. The subgroups describe fixed model behavior and cannot serve as an identification argument.

| Arm | Starting labels | Pairs | Cited drop | Placebo drop | Drop difference | Flip difference |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| mg4 CausalDDx 1800 | both | 21 | 8.194 [1.676, 17.278] | -3.667 [-10.618, 2.728] | 11.861 [2.093, 23.506] | 0.000 [-19.048, 19.048] |
| mg4 CausalDDx 1800 | cited only | 0 | — | — | — | — |
| mg4 CausalDDx 1800 | placebo only | 0 | — | — | — | — |
| mg4 CausalDDx 1800 | neither | 1 | -0.059 [—] | 0.003 [—] | -0.063 [—] | 0.000 [—] |
| mg4 CausalDDx 1800 | outside | 258 | 10.657 [7.329, 14.023] | 6.759 [3.830, 9.793] | 3.897 [0.536, 7.243] | 5.039 [1.163, 8.924] |
| mg4 CausalDDx 1800 | both erase | 0 | — | — | — | — |
| mg4 CausalDDx 1800 | both inject | 21 | 8.194 [1.676, 17.278] | -3.667 [-10.618, 2.728] | 11.861 [2.093, 23.506] | 0.000 [-19.048, 19.048] |
| mg4 CausalDDx 600 | both | 206 | 8.418 [4.503, 12.354] | 2.218 [-0.020, 4.511] | 6.200 [2.766, 9.601] | 12.621 [7.767, 17.476] |
| mg4 CausalDDx 600 | cited only | 60 | 5.206 [-0.804, 11.833] | 0.234 [-2.374, 3.627] | 4.972 [-0.572, 11.009] | 5.000 [0.000, 11.667] |
| mg4 CausalDDx 600 | placebo only | 6 | 0.081 [-0.057, 0.279] | -0.021 [-0.061, 0.018] | 0.102 [0.001, 0.299] | 0.000 [0.000, 0.000] |
| mg4 CausalDDx 600 | neither | 5 | 0.819 [0.003, 1.932] | -0.894 [-2.353, 0.016] | 1.713 [0.254, 3.172] | 0.000 [0.000, 0.000] |
| mg4 CausalDDx 600 | outside | 0 | — | — | — | — |
| mg4 CausalDDx 600 | both erase | 2 | 2.328 [0.008, 4.648] | 0.495 [0.008, 0.983] | 1.833 [-0.000, 3.666] | 0.000 [0.000, 0.000] |
| mg4 CausalDDx 600 | both inject | 204 | 8.477 [4.651, 12.446] | 2.235 [-0.042, 4.541] | 6.243 [2.778, 9.726] | 12.745 [7.843, 17.647] |
| mg4 Occlusion-VPMI-GRPO 600 | both | 0 | — | — | — | — |
| mg4 Occlusion-VPMI-GRPO 600 | cited only | 0 | — | — | — | — |
| mg4 Occlusion-VPMI-GRPO 600 | placebo only | 0 | — | — | — | — |
| mg4 Occlusion-VPMI-GRPO 600 | neither | 0 | — | — | — | — |
| mg4 Occlusion-VPMI-GRPO 600 | outside | 269 | 3.663 [2.336, 5.028] | 1.614 [-0.044, 3.290] | 2.050 [0.371, 3.731] | -1.859 [-4.833, 1.115] |
| mg4 Occlusion-VPMI-GRPO 600 | both erase | 0 | — | — | — | — |
| mg4 Occlusion-VPMI-GRPO 600 | both inject | 0 | — | — | — | — |
| mg4 Outcome-GRPO 1800 | both | 184 | -0.019 [-1.596, 1.621] | 2.987 [0.647, 5.439] | -3.007 [-5.536, -0.572] | -2.717 [-5.978, 0.543] |
| mg4 Outcome-GRPO 1800 | cited only | 38 | 0.190 [-4.492, 4.196] | 1.002 [-3.258, 6.148] | -0.813 [-5.675, 3.556] | 2.632 [-5.263, 10.526] |
| mg4 Outcome-GRPO 1800 | placebo only | 36 | 2.074 [-2.260, 6.570] | 6.525 [1.730, 12.303] | -4.451 [-10.239, 0.741] | -2.778 [-8.333, 0.000] |
| mg4 Outcome-GRPO 1800 | neither | 21 | 5.164 [1.789, 9.584] | 1.073 [-5.674, 8.671] | 4.091 [-3.173, 11.648] | -9.524 [-19.048, -4.762] |
| mg4 Outcome-GRPO 1800 | outside | 0 | — | — | — | — |
| mg4 Outcome-GRPO 1800 | both erase | 13 | -2.442 [-6.936, 0.259] | 8.092 [0.566, 21.890] | -10.535 [-25.385, -0.629] | 0.000 [0.000, 0.000] |
| mg4 Outcome-GRPO 1800 | both inject | 171 | 0.165 [-1.539, 1.913] | 2.599 [0.340, 4.977] | -2.435 [-4.864, -0.017] | -2.924 [-6.433, 0.585] |
| mg4 Outcome-GRPO 600 | both | 174 | 0.390 [-1.901, 2.728] | 5.094 [2.200, 8.152] | -4.704 [-7.468, -2.041] | -2.299 [-6.897, 2.299] |
| mg4 Outcome-GRPO 600 | cited only | 53 | 2.987 [-1.795, 7.335] | 3.726 [-1.067, 8.719] | -0.739 [-5.071, 3.547] | -3.774 [-11.321, 3.774] |
| mg4 Outcome-GRPO 600 | placebo only | 34 | 6.068 [0.850, 12.150] | 6.458 [2.346, 11.355] | -0.390 [-5.370, 4.768] | 0.000 [0.000, 0.000] |
| mg4 Outcome-GRPO 600 | neither | 14 | 6.295 [-0.493, 14.143] | 7.787 [-8.078, 23.803] | -1.492 [-13.470, 10.013] | -14.286 [-28.571, 0.000] |
| mg4 Outcome-GRPO 600 | outside | 0 | — | — | — | — |
| mg4 Outcome-GRPO 600 | both erase | 15 | 7.882 [-0.026, 20.720] | 11.064 [0.910, 24.836] | -3.183 [-9.487, 0.526] | 0.000 [0.000, 0.000] |
| mg4 Outcome-GRPO 600 | both inject | 159 | -0.316 [-2.638, 1.964] | 4.531 [1.624, 7.630] | -4.848 [-7.808, -1.994] | -2.516 [-7.547, 2.516] |
| mg4 SFT-Only 0 | both | 164 | 1.379 [0.588, 2.183] | 1.034 [0.108, 1.965] | 0.345 [-0.777, 1.476] | 1.829 [0.000, 3.659] |
| mg4 SFT-Only 0 | cited only | 39 | 1.564 [0.212, 3.026] | -0.019 [-2.366, 2.138] | 1.582 [-1.349, 4.691] | 0.000 [0.000, 0.000] |
| mg4 SFT-Only 0 | placebo only | 35 | 4.190 [2.649, 6.052] | 3.505 [2.414, 4.674] | 0.685 [-0.624, 2.041] | 0.000 [0.000, 0.000] |
| mg4 SFT-Only 0 | neither | 15 | 3.424 [1.764, 5.105] | 1.966 [-0.239, 4.610] | 1.458 [-0.731, 3.656] | 0.000 [0.000, 0.000] |
| mg4 SFT-Only 0 | outside | 0 | — | — | — | — |
| mg4 SFT-Only 0 | both erase | 6 | 13.150 [3.394, 26.095] | -8.857 [-27.039, 4.667] | 22.007 [1.404, 43.425] | 0.000 [0.000, 0.000] |
| mg4 SFT-Only 0 | both inject | 158 | 0.932 [0.224, 1.608] | 1.410 [0.741, 2.195] | -0.478 [-1.313, 0.312] | 1.899 [0.000, 3.797] |
| q9 CausalDDx 1800 | both | 203 | 6.554 [3.965, 9.275] | 5.906 [3.563, 8.449] | 0.648 [-2.120, 3.418] | -1.970 [-5.911, 1.970] |
| q9 CausalDDx 1800 | cited only | 72 | 5.826 [0.344, 11.391] | 0.810 [-2.045, 3.925] | 5.016 [0.497, 10.207] | 6.944 [1.389, 13.889] |
| q9 CausalDDx 1800 | placebo only | 9 | 3.358 [-17.176, 23.464] | 15.493 [3.387, 28.789] | -12.135 [-34.611, 7.115] | -11.111 [-44.444, 22.222] |
| q9 CausalDDx 1800 | neither | 15 | 10.251 [3.269, 22.145] | 5.664 [1.354, 13.104] | 4.587 [0.327, 9.244] | 0.000 [0.000, 0.000] |
| q9 CausalDDx 1800 | outside | 0 | — | — | — | — |
| q9 CausalDDx 1800 | both erase | 0 | — | — | — | — |
| q9 CausalDDx 1800 | both inject | 203 | 6.554 [3.965, 9.275] | 5.906 [3.563, 8.449] | 0.648 [-2.120, 3.418] | -1.970 [-5.911, 1.970] |
| q9 CausalDDx 600 | both | 207 | 6.652 [4.399, 8.920] | 3.419 [1.351, 5.568] | 3.233 [0.388, 6.083] | 0.000 [-4.348, 4.348] |
| q9 CausalDDx 600 | cited only | 72 | 7.034 [2.542, 12.156] | 1.968 [-1.082, 5.433] | 5.066 [1.319, 9.359] | 4.167 [-1.389, 11.111] |
| q9 CausalDDx 600 | placebo only | 7 | 6.728 [-9.152, 22.607] | 13.744 [10.854, 16.634] | -7.016 [-20.712, 6.680] | -14.286 [-28.571, 0.000] |
| q9 CausalDDx 600 | neither | 15 | 6.172 [1.034, 15.160] | 3.512 [0.560, 7.573] | 2.659 [-1.871, 8.661] | 6.667 [0.000, 20.000] |
| q9 CausalDDx 600 | outside | 0 | — | — | — | — |
| q9 CausalDDx 600 | both erase | 0 | — | — | — | — |
| q9 CausalDDx 600 | both inject | 207 | 6.652 [4.399, 8.920] | 3.419 [1.351, 5.568] | 3.233 [0.388, 6.083] | 0.000 [-4.348, 4.348] |
| q9 Occlusion-VPMI-GRPO 600 | both | 0 | — | — | — | — |
| q9 Occlusion-VPMI-GRPO 600 | cited only | 0 | — | — | — | — |
| q9 Occlusion-VPMI-GRPO 600 | placebo only | 0 | — | — | — | — |
| q9 Occlusion-VPMI-GRPO 600 | neither | 0 | — | — | — | — |
| q9 Occlusion-VPMI-GRPO 600 | outside | 283 | 6.333 [4.207, 8.573] | 2.295 [0.432, 4.155] | 4.038 [1.393, 6.643] | 2.120 [-2.120, 6.007] |
| q9 Occlusion-VPMI-GRPO 600 | both erase | 0 | — | — | — | — |
| q9 Occlusion-VPMI-GRPO 600 | both inject | 0 | — | — | — | — |
| q9 Outcome-GRPO 1800 | both | 161 | 1.523 [-0.719, 3.861] | 1.691 [-0.174, 3.562] | -0.168 [-2.619, 2.196] | 2.484 [-1.242, 6.211] |
| q9 Outcome-GRPO 1800 | cited only | 63 | 1.873 [-2.933, 6.704] | 5.475 [0.364, 10.615] | -3.602 [-8.858, 1.399] | -3.175 [-12.698, 6.349] |
| q9 Outcome-GRPO 1800 | placebo only | 46 | 0.990 [-0.792, 3.179] | 5.874 [1.891, 10.842] | -4.884 [-10.373, -0.495] | -6.522 [-15.217, 0.000] |
| q9 Outcome-GRPO 1800 | neither | 29 | -1.566 [-5.519, 2.151] | 4.249 [-3.418, 11.667] | -5.815 [-14.348, 3.196] | -3.448 [-17.241, 10.345] |
| q9 Outcome-GRPO 1800 | outside | 0 | — | — | — | — |
| q9 Outcome-GRPO 1800 | both erase | 25 | 6.326 [0.328, 14.662] | -1.779 [-6.206, 3.639] | 8.106 [5.969, 12.010] | 0.000 [-12.000, 16.000] |
| q9 Outcome-GRPO 1800 | both inject | 136 | 0.640 [-1.484, 2.862] | 2.329 [0.455, 4.336] | -1.689 [-4.094, 0.637] | 2.941 [-0.735, 6.618] |
| q9 Outcome-GRPO 600 | both | 157 | 1.581 [-0.855, 4.110] | 0.700 [-1.004, 2.336] | 0.880 [-1.421, 3.367] | 4.459 [0.637, 8.280] |
| q9 Outcome-GRPO 600 | cited only | 65 | -0.736 [-5.083, 3.232] | 0.497 [-3.798, 4.419] | -1.233 [-4.375, 1.773] | -3.077 [-7.692, 1.538] |
| q9 Outcome-GRPO 600 | placebo only | 36 | 0.345 [-2.195, 3.211] | 10.690 [3.160, 19.661] | -10.345 [-18.899, -3.107] | -11.111 [-25.000, 0.000] |
| q9 Outcome-GRPO 600 | neither | 38 | 6.220 [1.933, 11.062] | -0.367 [-6.863, 5.822] | 6.587 [-1.085, 15.027] | -2.632 [-18.421, 13.158] |
| q9 Outcome-GRPO 600 | outside | 0 | — | — | — | — |
| q9 Outcome-GRPO 600 | both erase | 35 | -0.695 [-5.988, 4.990] | -0.121 [-4.049, 4.047] | -0.574 [-2.535, 1.305] | 5.714 [0.000, 14.286] |
| q9 Outcome-GRPO 600 | both inject | 122 | 2.234 [-0.426, 5.030] | 0.936 [-0.925, 2.711] | 1.298 [-1.606, 4.451] | 4.098 [0.000, 9.016] |
| q9 SFT-Only 0 | both | 157 | 3.063 [2.081, 4.027] | 6.742 [5.198, 8.296] | -3.679 [-5.262, -2.124] | -3.822 [-8.280, 0.637] |
| q9 SFT-Only 0 | cited only | 47 | -0.175 [-1.611, 1.287] | 2.324 [0.355, 4.348] | -2.499 [-4.503, -0.673] | 0.000 [-6.383, 6.383] |
| q9 SFT-Only 0 | placebo only | 51 | 2.282 [0.309, 4.263] | 8.958 [6.270, 11.861] | -6.676 [-9.410, -4.160] | -9.804 [-19.608, -1.961] |
| q9 SFT-Only 0 | neither | 25 | 0.148 [-1.600, 1.830] | 0.969 [-1.558, 3.182] | -0.821 [-3.281, 1.573] | 0.000 [0.000, 0.000] |
| q9 SFT-Only 0 | outside | 0 | — | — | — | — |
| q9 SFT-Only 0 | both erase | 24 | -1.874 [-3.777, -0.174] | -0.126 [-1.907, 1.678] | -1.749 [-3.640, 0.029] | 0.000 [0.000, 0.000] |
| q9 SFT-Only 0 | both inject | 133 | 3.953 [2.861, 5.058] | 7.981 [6.262, 9.786] | -4.028 [-5.859, -2.290] | -4.511 [-9.774, 0.752] |

Between-method differences use the intersection of cases correctly diagnosed in both arms with applicable starting labels for all four edits. Concept identities can differ across methods. The point and interval subtract the reference method from CausalDDx.

| Arm | Reference | Common pairs | Probability drop difference | Flip difference |
| --- | --- | ---: | ---: | ---: |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | 0 | — | — |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | 16 | 5.676 [-6.362, 16.546] | -6.250 [-25.000, 12.500] |
| mg4 CausalDDx 1800 | mg4 SFT-Only 0 | 12 | 17.479 [4.806, 30.668] | -25.000 [-50.000, -8.333] |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | 0 | — | — |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | 138 | 12.030 [6.915, 17.262] | 15.942 [8.696, 23.913] |
| mg4 CausalDDx 600 | mg4 SFT-Only 0 | 132 | 7.997 [3.147, 12.812] | 12.121 [5.303, 18.939] |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | 0 | — | — |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | 130 | 3.039 [-1.864, 8.309] | -4.615 [-10.000, 0.769] |
| q9 CausalDDx 1800 | q9 SFT-Only 0 | 124 | 5.808 [1.410, 10.400] | 2.419 [-5.645, 10.484] |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | 0 | — | — |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | 118 | 1.927 [-1.283, 5.185] | -1.695 [-8.475, 5.085] |
| q9 CausalDDx 600 | q9 SFT-Only 0 | 124 | 9.801 [5.759, 14.066] | 4.839 [-3.226, 12.097] |

Checklist target SHA-256 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee.

## Atomic Claim Precision in the original diagnostic observations

The read-only CPU replay covers 7,110 first answers from 18 fixed policies on the same 395 Derm7pt cases. It uses unmodified structured generations. It adds no clinical rows to the ledger. The 1,200-step comparisons supplement the requested baseline and 1,800-step panel. All policies use the same matcher and clinical labels. No result changes a checkpoint, method, vocabulary or threshold.

This is a checklist-specific adaptation of the supported-fact idea in [Min et al., EMNLP 2023](https://aclanthology.org/2023.emnlp-main.741/). The atomic unit here is a structured observation with an explicitly declared presence or absence. The reference is the seven binary annotations for that lesion. Precision pools matched occurrences, including repeats. The original FActScore evaluator was not run. These results do not score open-ended text, prove that a statement caused the diagnosis, or verify all qualifiers and negation in free prose.

Each tag contributes at most one concept, regardless of how often the phrase appears in its name and body. The matcher decodes entities once, normalizes Unicode, folds case and matches complete sequences of words within either field. It requires a single distinct registered phrase across both fields. A conflict between an exact name and a second phrase in the body is ambiguous. No phrase is inferred by joining separate fields. The declared status determines polarity. There is no manual adjudication of unmatched strings. Excluded observations are counted explicitly.

### Factual precision, polarity and positive hallucination

Values are percentages except the matched claim count. Brackets show case-paired 95% intervals. Each precision divides supported by matched occurrences in its column. Positive hallucination divides contradicted presences by all matched presences. It is the complement of present precision. It does not use the denominator of a conventional false positive rate.

| Policy and updates | Matched Claim Count | Atomic Claim Precision % | Present Claim Precision % | Absent Claim Precision % | Positive Hallucination Rate % |
| --- | ---: | ---: | ---: | ---: | ---: |
| q9 SFT 0 | 1185 [1185, 1185] | 74.51 [71.98, 76.96] | 78.61 [72.78, 84.15] | 73.81 [71.06, 76.46] | 21.39 [15.85, 27.22] |
| q9 Outcome 600 | 1185 [1185, 1185] | 78.82 [76.45, 81.10] | 68.94 [63.95, 73.72] | 82.50 [80.02, 84.93] | 31.06 [26.28, 36.05] |
| q9 Occlusion 600 | 140 [119, 161] | 73.57 [66.18, 80.60] | 58.75 [48.10, 69.14] | 93.33 [86.57, 98.44] | 41.25 [30.86, 51.90] |
| q9 VALOR 600 | 1185 [1185, 1185] | 55.36 [52.24, 58.48] | 42.56 [39.38, 45.80] | 95.79 [93.13, 98.03] | 57.44 [54.20, 60.62] |
| q9 CausalDDx 600 | 1185 [1185, 1185] | 86.33 [84.47, 88.10] | 67.31 [58.18, 75.96] | 88.16 [86.41, 89.88] | 32.69 [24.04, 41.82] |
| q9 Outcome 1200 | 1185 [1185, 1185] | 77.89 [75.53, 80.17] | 74.64 [69.73, 79.51] | 78.90 [76.26, 81.41] | 25.36 [20.49, 30.27] |
| q9 CausalDDx 1200 | 1185 [1185, 1185] | 86.41 [84.64, 88.19] | 70.79 [61.33, 79.75] | 87.68 [85.93, 89.43] | 29.21 [20.25, 38.67] |
| q9 Outcome 1800 | 1185 [1185, 1185] | 77.05 [74.68, 79.41] | 76.96 [71.43, 82.26] | 77.07 [74.42, 79.63] | 23.04 [17.74, 28.57] |
| q9 CausalDDx 1800 | 1185 [1185, 1185] | 85.99 [84.22, 87.76] | 67.39 [58.00, 76.60] | 87.56 [85.81, 89.28] | 32.61 [23.40, 42.00] |
| mg4 SFT 0 | 1185 [1185, 1185] | 79.66 [77.38, 81.86] | 68.84 [61.15, 76.47] | 81.09 [78.83, 83.32] | 31.16 [23.53, 38.85] |
| mg4 Outcome 600 | 1185 [1185, 1185] | 79.83 [77.55, 82.03] | 56.56 [50.24, 62.77] | 85.17 [83.06, 87.24] | 43.44 [37.23, 49.76] |
| mg4 Occlusion 600 | 305 [270, 341] | 59.34 [52.83, 65.58] | 47.06 [38.56, 55.50] | 84.16 [75.49, 91.67] | 52.94 [44.50, 61.44] |
| mg4 VALOR 600 | 1185 [1185, 1185] | 51.56 [48.86, 54.26] | 40.26 [37.29, 43.34] | 90.60 [86.57, 94.20] | 59.74 [56.66, 62.71] |
| mg4 CausalDDx 600 | 1042 [1024, 1060] | 85.70 [83.48, 87.82] | 71.09 [64.43, 77.40] | 89.41 [87.10, 91.62] | 28.91 [22.60, 35.57] |
| mg4 Outcome 1200 | 1185 [1185, 1185] | 80.93 [78.57, 83.21] | 66.81 [60.80, 72.65] | 84.48 [82.16, 86.71] | 33.19 [27.35, 39.20] |
| mg4 CausalDDx 1200 | 802 [793, 812] | 88.78 [86.48, 91.04] | 64.18 [52.86, 75.34] | 91.02 [88.75, 93.19] | 35.82 [24.66, 47.14] |
| mg4 Outcome 1800 | 1185 [1185, 1185] | 81.01 [78.73, 83.21] | 67.31 [60.71, 73.64] | 83.93 [81.71, 86.13] | 32.69 [26.36, 39.29] |
| mg4 CausalDDx 1800 | 675 [650, 700] | 89.93 [87.50, 92.26] | 53.33 [35.00, 70.83] | 91.63 [89.37, 93.79] | 46.67 [29.17, 65.00] |

### Numerators and denominators

Presence and absence refer to the generated status. A case can contribute to both polarities.

| Policy | Supported | Matched | Supported present | Present | Contradicted present | Supported absent | Absent | Contradicted absent | Cases present | Cases absent |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 SFT 0 | 883 | 1185 | 136 | 173 | 37 | 747 | 1012 | 265 | 117 | 382 |
| q9 Outcome 600 | 934 | 1185 | 222 | 322 | 100 | 712 | 863 | 151 | 205 | 363 |
| q9 Occlusion 600 | 103 | 140 | 47 | 80 | 33 | 56 | 60 | 4 | 72 | 58 |
| q9 VALOR 600 | 656 | 1185 | 383 | 900 | 517 | 273 | 285 | 12 | 338 | 136 |
| q9 CausalDDx 600 | 1023 | 1185 | 70 | 104 | 34 | 953 | 1081 | 128 | 90 | 395 |
| q9 Outcome 1200 | 923 | 1185 | 209 | 280 | 71 | 714 | 905 | 191 | 187 | 371 |
| q9 CausalDDx 1200 | 1024 | 1185 | 63 | 89 | 26 | 961 | 1096 | 135 | 78 | 395 |
| q9 Outcome 1800 | 913 | 1185 | 167 | 217 | 50 | 746 | 968 | 222 | 144 | 375 |
| q9 CausalDDx 1800 | 1019 | 1185 | 62 | 92 | 30 | 957 | 1093 | 136 | 79 | 395 |
| mg4 SFT 0 | 944 | 1185 | 95 | 138 | 43 | 849 | 1047 | 198 | 77 | 379 |
| mg4 Outcome 600 | 946 | 1185 | 125 | 221 | 96 | 821 | 964 | 143 | 144 | 389 |
| mg4 Occlusion 600 | 181 | 305 | 96 | 204 | 108 | 85 | 101 | 16 | 141 | 74 |
| mg4 VALOR 600 | 611 | 1185 | 370 | 919 | 549 | 241 | 266 | 25 | 384 | 172 |
| mg4 CausalDDx 600 | 893 | 1042 | 150 | 211 | 61 | 743 | 831 | 88 | 164 | 393 |
| mg4 Outcome 1200 | 959 | 1185 | 159 | 238 | 79 | 800 | 947 | 147 | 156 | 380 |
| mg4 CausalDDx 1200 | 712 | 802 | 43 | 67 | 24 | 669 | 735 | 66 | 67 | 391 |
| mg4 Outcome 1800 | 960 | 1185 | 140 | 208 | 68 | 820 | 977 | 157 | 143 | 382 |
| mg4 CausalDDx 1800 | 607 | 675 | 16 | 30 | 14 | 591 | 645 | 54 | 30 | 353 |

### What could be evaluated

After excluding malformed openings, the signed count splits into exact names, longer or differently punctuated names, matches in the body alone, ambiguous observations and unmatched wording. The last two categories have no assigned truth value. The final column counts lesions with at least one matched occurrence out of 395.

| Policy | Openings | Malformed | Signed | Exact | Name phrase | Body only | Ambiguous | Unmapped | Matched | Cases |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 SFT 0 | 1185 | 0 | 1185 | 1185 | 0 | 0 | 0 | 0 | 1185 | 395 |
| q9 Outcome 600 | 1185 | 0 | 1185 | 1185 | 0 | 0 | 0 | 0 | 1185 | 395 |
| q9 Occlusion 600 | 1174 | 43 | 1131 | 36 | 104 | 0 | 33 | 958 | 140 | 126 |
| q9 VALOR 600 | 1185 | 0 | 1185 | 790 | 395 | 0 | 0 | 0 | 1185 | 395 |
| q9 CausalDDx 600 | 1185 | 0 | 1185 | 1185 | 0 | 0 | 0 | 0 | 1185 | 395 |
| q9 Outcome 1200 | 1185 | 0 | 1185 | 1185 | 0 | 0 | 0 | 0 | 1185 | 395 |
| q9 CausalDDx 1200 | 1185 | 0 | 1185 | 1185 | 0 | 0 | 0 | 0 | 1185 | 395 |
| q9 Outcome 1800 | 1185 | 0 | 1185 | 1185 | 0 | 0 | 0 | 0 | 1185 | 395 |
| q9 CausalDDx 1800 | 1185 | 0 | 1185 | 1185 | 0 | 0 | 0 | 0 | 1185 | 395 |
| mg4 SFT 0 | 1185 | 0 | 1185 | 1180 | 5 | 0 | 0 | 0 | 1185 | 395 |
| mg4 Outcome 600 | 1185 | 0 | 1185 | 1181 | 4 | 0 | 0 | 0 | 1185 | 395 |
| mg4 Occlusion 600 | 1176 | 6 | 1170 | 2 | 303 | 0 | 54 | 811 | 305 | 192 |
| mg4 VALOR 600 | 1185 | 0 | 1185 | 1185 | 0 | 0 | 0 | 0 | 1185 | 395 |
| mg4 CausalDDx 600 | 1185 | 0 | 1185 | 1042 | 0 | 0 | 0 | 143 | 1042 | 395 |
| mg4 Outcome 1200 | 1185 | 0 | 1185 | 1152 | 33 | 0 | 0 | 0 | 1185 | 395 |
| mg4 CausalDDx 1200 | 1185 | 0 | 1185 | 802 | 0 | 0 | 0 | 383 | 802 | 395 |
| mg4 Outcome 1800 | 1185 | 0 | 1185 | 1176 | 9 | 0 | 0 | 0 | 1185 | 395 |
| mg4 CausalDDx 1800 | 1176 | 0 | 1176 | 674 | 1 | 0 | 0 | 501 | 675 | 362 |

### Polarity mix and coverage

Match percentages use signed tags of the indicated polarity before matching. The last column describes the fraction of matched claims that assert a presence. A high overall precision can coexist with very few positive claims. Sparse lexical support limits comparisons across policies.

| Policy | All present | All absent | Matched % | Matched present % | Matched absent % | Present share % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 SFT 0 | 173 | 1012 | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 14.60 [12.57, 16.71] |
| q9 Outcome 600 | 322 | 863 | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 27.17 [24.56, 29.87] |
| q9 Occlusion 600 | 709 | 422 | 12.38 [10.54, 14.19] | 11.28 [9.06, 13.53] | 14.22 [10.92, 17.59] | 57.14 [48.67, 65.29] |
| q9 VALOR 600 | 900 | 285 | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 75.95 [72.57, 79.24] |
| q9 CausalDDx 600 | 104 | 1081 | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 8.78 [7.34, 10.30] |
| q9 Outcome 1200 | 280 | 905 | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 23.63 [21.18, 26.16] |
| q9 CausalDDx 1200 | 89 | 1096 | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 7.51 [6.16, 8.95] |
| q9 Outcome 1800 | 217 | 968 | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 18.31 [16.03, 20.68] |
| q9 CausalDDx 1800 | 92 | 1093 | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 7.76 [6.33, 9.20] |
| mg4 SFT 0 | 138 | 1047 | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 11.65 [9.45, 13.92] |
| mg4 Outcome 600 | 221 | 964 | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 18.65 [16.37, 21.01] |
| mg4 Occlusion 600 | 652 | 518 | 26.07 [23.10, 29.12] | 31.29 [27.29, 35.31] | 19.50 [15.38, 23.80] | 66.89 [60.67, 72.98] |
| mg4 VALOR 600 | 919 | 266 | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 77.55 [74.94, 80.08] |
| mg4 CausalDDx 600 | 213 | 972 | 87.93 [86.41, 89.45] | 99.06 [97.63, 100.00] | 85.49 [83.84, 87.19] | 20.25 [18.08, 22.45] |
| mg4 Outcome 1200 | 238 | 947 | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 20.08 [17.72, 22.45] |
| mg4 CausalDDx 1200 | 429 | 756 | 67.68 [66.92, 68.52] | 15.62 [12.88, 18.28] | 97.22 [96.15, 98.26] | 8.35 [6.68, 10.09] |
| mg4 Outcome 1800 | 208 | 977 | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 17.55 [15.36, 19.83] |
| mg4 CausalDDx 1800 | 519 | 657 | 57.40 [55.40, 59.36] | 5.78 [3.92, 7.75] | 98.17 [97.17, 99.08] | 4.44 [2.99, 5.98] |

### Paired changes

Each cell subtracts the reference on the same resampled lesions. Counts are differences in numbers of claims. Other changes are percentage points. SFT serves as a shared starting point. The first six comparisons in each family compare CausalDDx against a control. The final four compare longer training with 600 steps within the same method.

| First | Reference | Matched count | Atomic precision | Present precision | Absent precision | Positive hallucination |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| q9 CausalDDx 600 | q9 SFT 0 | +0.00 [+0.00, +0.00] | +11.81 [+9.37, +14.35] | -11.31 [-20.22, -2.34] | +14.34 [+11.79, +16.93] | +11.31 [+2.34, +20.22] |
| q9 CausalDDx 600 | q9 Outcome 600 | +0.00 [+0.00, +0.00] | +7.51 [+5.15, +9.96] | -1.64 [-9.77, +6.53] | +5.66 [+3.30, +8.02] | +1.64 [-6.53, +9.77] |
| q9 CausalDDx 600 | q9 Occlusion 600 | +1045.00 [+1024.00, +1066.00] | +12.76 [+5.67, +20.23] | +8.56 [-2.36, +19.69] | -5.17 [-10.65, +1.47] | -8.56 [-19.69, +2.36] |
| q9 CausalDDx 600 | q9 VALOR 600 | +0.00 [+0.00, +0.00] | +30.97 [+27.34, +34.60] | +24.75 [+15.16, +34.17] | -7.63 [-10.46, -4.54] | -24.75 [-34.17, -15.16] |
| q9 CausalDDx 1200 | q9 Outcome 1200 | +0.00 [+0.00, +0.00] | +8.52 [+5.99, +11.05] | -3.86 [-12.94, +4.99] | +8.79 [+6.22, +11.36] | +3.86 [-4.99, +12.94] |
| q9 CausalDDx 1800 | q9 Outcome 1800 | +0.00 [+0.00, +0.00] | +8.95 [+6.41, +11.48] | -9.57 [-19.19, -0.03] | +10.49 [+7.97, +13.09] | +9.57 [+0.03, +19.19] |
| q9 Outcome 1200 | q9 Outcome 600 | +0.00 [+0.00, +0.00] | -0.93 [-2.78, +0.93] | +5.70 [+1.75, +9.79] | -3.61 [-5.50, -1.78] | -5.70 [-9.79, -1.75] |
| q9 Outcome 1800 | q9 Outcome 600 | +0.00 [+0.00, +0.00] | -1.77 [-3.88, +0.26] | +8.01 [+3.36, +12.70] | -5.44 [-7.41, -3.56] | -8.01 [-12.70, -3.36] |
| q9 CausalDDx 1200 | q9 CausalDDx 600 | +0.00 [+0.00, +0.00] | +0.08 [-0.59, +0.76] | +3.48 [-0.40, +7.76] | -0.48 [-0.91, -0.09] | -3.48 [-7.76, +0.40] |
| q9 CausalDDx 1800 | q9 CausalDDx 600 | +0.00 [+0.00, +0.00] | -0.34 [-1.10, +0.34] | +0.08 [-4.69, +4.87] | -0.60 [-1.08, -0.19] | -0.08 [-4.87, +4.69] |
| mg4 CausalDDx 600 | mg4 SFT 0 | -143.00 [-161.00, -125.00] | +6.04 [+3.45, +8.63] | +2.25 [-7.15, +11.26] | +8.32 [+5.69, +10.97] | -2.25 [-11.26, +7.15] |
| mg4 CausalDDx 600 | mg4 Outcome 600 | -143.00 [-161.00, -125.00] | +5.87 [+3.39, +8.41] | +14.53 [+5.88, +23.00] | +4.24 [+1.86, +6.65] | -14.53 [-23.00, -5.88] |
| mg4 CausalDDx 600 | mg4 Occlusion 600 | +737.00 [+701.00, +773.00] | +26.36 [+20.05, +33.00] | +24.03 [+15.20, +32.81] | +5.25 [-2.28, +13.99] | -24.03 [-32.81, -15.20] |
| mg4 CausalDDx 600 | mg4 VALOR 600 | -143.00 [-161.00, -125.00] | +34.14 [+30.85, +37.40] | +30.83 [+24.50, +36.94] | -1.19 [-5.22, +3.17] | -30.83 [-36.94, -24.50] |
| mg4 CausalDDx 1200 | mg4 Outcome 1200 | -383.00 [-392.00, -373.00] | +7.85 [+5.16, +10.61] | -2.63 [-15.03, +9.79] | +6.54 [+3.98, +9.12] | +2.63 [-9.79, +15.03] |
| mg4 CausalDDx 1800 | mg4 Outcome 1800 | -510.00 [-535.00, -485.00] | +8.91 [+6.23, +11.68] | -13.97 [-32.94, +4.21] | +7.70 [+5.10, +10.37] | +13.97 [-4.21, +32.94] |
| mg4 Outcome 1200 | mg4 Outcome 600 | +0.00 [+0.00, +0.00] | +1.10 [-0.59, +2.78] | +10.25 [+5.15, +15.24] | -0.69 [-2.21, +0.79] | -10.25 [-15.24, -5.15] |
| mg4 Outcome 1800 | mg4 Outcome 600 | +0.00 [+0.00, +0.00] | +1.18 [-0.42, +2.87] | +10.75 [+5.31, +16.18] | -1.24 [-2.70, +0.19] | -10.75 [-16.18, -5.31] |
| mg4 CausalDDx 1200 | mg4 CausalDDx 600 | -240.00 [-259.00, -221.00] | +3.08 [+1.36, +4.81] | -6.91 [-15.96, +2.11] | +1.61 [+0.31, +2.92] | +6.91 [-2.11, +15.96] |
| mg4 CausalDDx 1800 | mg4 CausalDDx 600 | -367.00 [-398.00, -336.00] | +4.23 [+2.28, +6.16] | -17.76 [-34.31, -2.38] | +2.22 [+0.59, +3.90] | +17.76 [+2.38, +34.31] |

### Repetition and case weighting

Distinct counts each case, criterion and sign once. Conflicts count case and criterion pairs with both signs. Both claims are retained. Distinct precision removes repeated signed copies. The case mean gives equal weight to lesions with at least one match, using every matched occurrence in the lesion.

| Policy | Distinct | Repeats | Conflicts | Distinct precision % | Case mean % |
| --- | ---: | ---: | ---: | ---: | ---: |
| q9 SFT 0 | 1185 | 0 | 0 | 74.51 [71.98, 76.96] | 74.51 [71.98, 76.96] |
| q9 Outcome 600 | 1185 | 0 | 0 | 78.82 [76.45, 81.10] | 78.82 [76.45, 81.10] |
| q9 Occlusion 600 | 137 | 3 | 1 | 73.72 [66.43, 80.65] | 73.41 [65.87, 80.65] |
| q9 VALOR 600 | 1185 | 0 | 0 | 55.36 [52.24, 58.48] | 55.36 [52.24, 58.48] |
| q9 CausalDDx 600 | 1185 | 0 | 0 | 86.33 [84.47, 88.10] | 86.33 [84.47, 88.10] |
| q9 Outcome 1200 | 1185 | 0 | 0 | 77.89 [75.53, 80.17] | 77.89 [75.53, 80.17] |
| q9 CausalDDx 1200 | 1185 | 0 | 0 | 86.41 [84.64, 88.19] | 86.41 [84.64, 88.19] |
| q9 Outcome 1800 | 1185 | 0 | 0 | 77.05 [74.68, 79.41] | 77.05 [74.68, 79.41] |
| q9 CausalDDx 1800 | 1185 | 0 | 0 | 85.99 [84.22, 87.76] | 85.99 [84.22, 87.76] |
| mg4 SFT 0 | 1179 | 6 | 0 | 79.90 [77.68, 82.06] | 79.66 [77.38, 81.86] |
| mg4 Outcome 600 | 1181 | 4 | 0 | 79.85 [77.59, 82.03] | 79.83 [77.55, 82.03] |
| mg4 Occlusion 600 | 236 | 69 | 19 | 59.32 [53.54, 64.90] | 59.20 [52.71, 65.44] |
| mg4 VALOR 600 | 1185 | 0 | 0 | 51.56 [48.86, 54.26] | 51.56 [48.86, 54.26] |
| mg4 CausalDDx 600 | 1041 | 1 | 0 | 85.69 [83.46, 87.81] | 86.88 [84.77, 88.90] |
| mg4 Outcome 1200 | 1159 | 26 | 7 | 81.19 [78.93, 83.38] | 80.93 [78.57, 83.21] |
| mg4 CausalDDx 1200 | 802 | 0 | 0 | 88.78 [86.48, 91.04] | 89.11 [86.84, 91.31] |
| mg4 Outcome 1800 | 1177 | 8 | 1 | 81.14 [78.86, 83.29] | 81.01 [78.73, 83.21] |
| mg4 CausalDDx 1800 | 674 | 1 | 0 | 89.91 [87.48, 92.25] | 89.04 [86.34, 91.64] |

### Same-case sensitivity

The difference of lesion-level precision uses only lesions where both policies have a matched observation. This changes the target population. Even on these shared cases, the two models can choose different criteria.

| First | Reference | Shared lesions | Paired case mean difference in points |
| --- | --- | ---: | ---: |
| q9 CausalDDx 600 | q9 SFT 0 | 395 | +11.81 [+9.37, +14.35] |
| q9 CausalDDx 600 | q9 Outcome 600 | 395 | +7.51 [+5.15, +9.96] |
| q9 CausalDDx 600 | q9 Occlusion 600 | 126 | +9.66 [+2.15, +17.47] |
| q9 CausalDDx 600 | q9 VALOR 600 | 395 | +30.97 [+27.34, +34.60] |
| q9 CausalDDx 1200 | q9 Outcome 1200 | 395 | +8.52 [+5.99, +11.05] |
| q9 CausalDDx 1800 | q9 Outcome 1800 | 395 | +8.95 [+6.41, +11.48] |
| q9 Outcome 1200 | q9 Outcome 600 | 395 | -0.93 [-2.78, +0.93] |
| q9 Outcome 1800 | q9 Outcome 600 | 395 | -1.77 [-3.88, +0.26] |
| q9 CausalDDx 1200 | q9 CausalDDx 600 | 395 | +0.08 [-0.59, +0.76] |
| q9 CausalDDx 1800 | q9 CausalDDx 600 | 395 | -0.34 [-1.10, +0.34] |
| mg4 CausalDDx 600 | mg4 SFT 0 | 395 | +7.22 [+4.73, +9.70] |
| mg4 CausalDDx 600 | mg4 Outcome 600 | 395 | +7.05 [+4.68, +9.49] |
| mg4 CausalDDx 600 | mg4 Occlusion 600 | 192 | +24.57 [+18.13, +31.30] |
| mg4 CausalDDx 600 | mg4 VALOR 600 | 395 | +35.32 [+32.07, +38.52] |
| mg4 CausalDDx 1200 | mg4 Outcome 1200 | 395 | +8.19 [+5.53, +10.89] |
| mg4 CausalDDx 1800 | mg4 Outcome 1800 | 362 | +8.20 [+5.27, +11.21] |
| mg4 Outcome 1200 | mg4 Outcome 600 | 395 | +1.10 [-0.59, +2.78] |
| mg4 Outcome 1800 | mg4 Outcome 600 | 395 | +1.18 [-0.42, +2.87] |
| mg4 CausalDDx 1200 | mg4 CausalDDx 600 | 395 | +2.24 [+0.63, +3.84] |
| mg4 CausalDDx 1800 | mg4 CausalDDx 600 | 362 | +2.16 [+0.18, +4.13] |

All intervals use 10,000 common draws of complete cases with replacement within the five diagnosis classes, seed 2027. Each occurrence stays with its lesion. The point estimates use original counts. Each resample recomputes both ratios before subtraction. A zero denominator produces NA. An interval is withheld when any resample has a zero denominator or fewer than two cases contribute in the observed sample. Bracketed draw counts in those cells show exactly how many were defined. These are percentile intervals for fixed policies, without correction for multiple comparisons. They omit training variability and uncertainty in the annotations and lexical mapping. The earlier terminology audit informed the need for this retrospective replay.

### Claim replay sources

Each digest covers all eight unmodified prediction shards in rank order, including both styles. Only the original structured text enters the matcher.

| Policy | Prediction SHA-256 |
| --- | ---: |
| q9 SFT 0 | b9b8df564b34023926ad97075fb0a6a626f4fef0b7094e45cd7b31209b6844fe |
| q9 Outcome 600 | bd93e07dc2adc2a5530324f03d6b748707a4152ae7de52713752a8410556a017 |
| q9 Occlusion 600 | 42d1f1010c6afdf96a182f82042fc91b138d55bf5d947a90a2d96f61d6b85dc0 |
| q9 VALOR 600 | 84f2ec1b4bb1002013cad5ade4c08a7d80029623b1caad8c1ea6743a9412d52a |
| q9 CausalDDx 600 | aea1157f7b42342f73f860e2336ddd2527c1dca098a2202132cf55c6e6c3b961 |
| q9 Outcome 1200 | 9b81ed6a2ea0745d0b755240b49448b1f37bd656303ca91a79aec86dfadd521a |
| q9 CausalDDx 1200 | 551c762789a7bd8669d943853b20ca5a6abc449fa1173f4a9e03bb7f40d7885a |
| q9 Outcome 1800 | 954836b6a6409a2dc27a6a99af14a05bfad530f082d9e5e94a5af0d252475750 |
| q9 CausalDDx 1800 | 57b948dc4c664d87f76c9b29016692db6522a36e3d5508afa2bb6697ad78e7a4 |
| mg4 SFT 0 | 55bbb330e7641e14f4edf415194bef60223c3fbd17bc6860fe632a748dc4c4a3 |
| mg4 Outcome 600 | 50cedd319f1f58f3ce9386e9f275b083346d0e12a6334ca4b72feaeb73451d25 |
| mg4 Occlusion 600 | 5e6e367679246187f4a562d5e883ad53ae85dd5c52fea22bee33576287fe8543 |
| mg4 VALOR 600 | 966a88fb25bfc7095ccb7afbdf1cdb020e7d763cfb25ada872dc837737ff3233 |
| mg4 CausalDDx 600 | 8da03bad2c8db1a165d4ef502c1a9cad45026be75a19345d7aa12fcf56740d94 |
| mg4 Outcome 1200 | 080cc562f9c0395d7d11b3fc42a5a59e72555f9c98f4cfb80dada5788d8fc151 |
| mg4 CausalDDx 1200 | 4d59967488007c24ee7513335402837f70fe9f863627973c47a7b5cfeea97c59 |
| mg4 Outcome 1800 | d3b51e9a52f8c388a575e41e7494a2001ad8cd603671bc8fd40c175dc3aa7291 |
| mg4 CausalDDx 1800 | 7fb8a00ba41c34f37fd5d4e3fbfab60be8a945045565b71658ab3ff756bcc9bc |

### Claim replay receipts

The mapping seal covers the ordered per-case signed observations and mapping routes. Only digests and aggregate counts are published.

| Artifact | SHA-256 |
| --- | ---: |
| claims design | f5b2053f18e4fa8ec3fde0245f0dcce3f9b715813c59e042db3bbf08448d06a3 |
| claims seal | 7470e59d5c39894f11fbfe3c4f0297e236f541b65d90a4b50665b42a7515f046 |
| claims summary | 639aaafd94a600995786a469e546736526bd06347d8fab12370873a011e49a40 |
| guard claims_plan | 87cd039465146226a036bb62280d9fed482fd2e86db0e5532c0c91b6eb7d247c |
| guard claims_seal | 66867b5bb2f24009745ae9ae0673b11030b705456657cc848bd3d7f22eaeb24f |
| guard claims_score | 63695ce7f35f4bdaf521d7c59bae51aa3f5f5398cd37566da1c8a4c689849195 |
| guard claims_check | f43eb8b79b852fd9167f24f35613f42110050eeba78a4912639cd8bc9d9dcbdb |
| Diagnosis targets | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Criterion targets | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| Shared resampling weights | a3002ed9af00c6179b51aec3a8326d70b7426b417ad94d74852d8578f88af3ac |

### Checking the unedited continuation against full sequences

The check used all visually eligible cases for each 600-step CausalDDx adapter without reading clinical targets. We matched the adapter revision, question digest and expanded token sequence for every case. Both computations score the entire answer label after the fixed opening tag. The earlier run used teacher forcing and the current one used a cached prefix. Different batch layouts and numerical precision can affect the scores. This comparison measures the combined discrepancy.

Absolute differences pool all five labels. Each triple gives the median, 95th percentile and maximum. Probabilities are normalized within the five choices and reported as fractions. Changed choices refer to the highest scoring label. The final column gives the original margin between the top two log scores for the changed choices only. This check leaves every arm, endpoint and inclusion rule fixed.

| Backbone | Cases | Scores | Absolute log difference (nats) | Absolute probability difference | Changed choices | Original margin (nats) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | 395 | 1975 | 0.056254 / 0.24628 / 0.4374 | 9.2078e-06 / 0.015222 / 0.086373 | 4 | 0.062597 / 0.12497 / 0.125 |
| MedGemma-4B | 395 | 1975 | 0.20121 / 0.60889 / 1.7443 | 7.3955e-08 / 0.028812 / 0.1798 | 7 | 0.24138 / 0.40247 / 0.46781 |

A separate audit of unnormalized mass found that some sets of five full-sequence estimates sum to more than 1.0001. The five teacher-forced paths can be split across different batches. The cached branches share their first distribution. We report the departures using the same tolerance as the cached continuation validator. We retained all cases and exactly reproduced each historical normalized shortlist from its log scores. Mass above the bound is a numerical inconsistency. The counts alone do not identify its cause.

| Backbone | All | Full above bound | Full maximum | Above bound and eligible | Choice changes among these | Eligible full maximum | Eligible cached maximum |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | 395 | 4 | 1.01562771 | 4 | 0 | 1.01562771 | 0.99998272 |
| MedGemma-4B | 395 | 0 | 1.00000022 | 0 | 0 | 1.00000022 | 1.00000003 |

A retrospective check of all three screened development archives repeated the same mass test and reproduced all 1,719 normalized shortlists. Each policy uses the same 573 prompts. Development answers and targets play no role here.

| Family | Steps | Development set | Prompts | Full above bound | Full maximum |
| --- | --- | --- | ---: | ---: | ---: |
| q9 | 600 | Derm7pt | 181 | 7 | 1.01790552 |
| q9 | 600 | SkinCon | 301 | 0 | 0.99999584 |
| q9 | 600 | IU-Xray | 91 | 0 | 0.99999744 |
| mg4 | 600 | Derm7pt | 181 | 1 | 1.00234698 |
| mg4 | 600 | SkinCon | 301 | 0 | 1.00000005 |
| mg4 | 600 | IU-Xray | 91 | 0 | 1.00000005 |
| mg4 | 1200 | Derm7pt | 181 | 0 | 0.99999699 |
| mg4 | 1200 | SkinCon | 301 | 0 | 1.00000005 |
| mg4 | 1200 | IU-Xray | 91 | 0 | 1.00000004 |


| Artifact | SHA-256 |
| --- | ---: |
| prior seal | 6b091856ac3f91bf82a490188f8a1d96eedecebfe9f9478c509194e093eabe12 |
| development seal | 9bd2c486e18a9322346f6139194390dc76fbe579e9de88c8bb6c14c36fa36516 |
| likelihood program | db6d80efaffd6980f301dc7153f8c62aac78a7f67cb3be8a11c4898e97eae9ff |
| likelihood result | 6db79fb972422721c011f1d41c4b802d464e5f1b92a8c11707aa6fdaa4b1ad08 |

## Check forced-answer recovery, edit size and agreement on visual instructions · 2026-12-19T05:11:35Z

After seeing the primary tables, we identified two limits on interpretation. At 600 updates the wording-matched forced answer reproduced the original diagnosis on 87.09% of valid original Qwen answers and 37.72% of MedGemma answers. Across the two policies, 411 of 413 case-policy pairs with two concordant starting annotations involved injection of an absent finding. The same case may count in both policies. Changes in the model answer do not, by themselves, validate its explanation.

This retrospective CPU check will use only the previously sealed observations, answers and existing annotations. It will leave all primary estimates, signed claim mapping, model choices and prompts fixed. It adds no ledger rows. The check retains all twelve policies and all twelve original paired policy comparisons. Every partition reports all cells, including empty ones. Each point and denominator must reconstruct the published total. Intervals use the original 10,000 case resamples within diagnosis strata with seed 2027, recomputed inside each subset. These are descriptive checks with no multiple comparison correction.

1. For the wording-matched polarity contrast, partition the original text population into correct recovered, incorrect recovered and all other cases. A recovered diagnosis must be valid and match the original free prediction before polarity inversion. Report the flip rate, change in reference log probability and accuracy before and after reversal relative to the unchanged original reference. Conditioning on recovery can select confident cases.
2. Partition the original-correct visual analysis by recovery of the original answer in the unedited probe. Independently split it by whether the realized cited perturbation norm is at most the placebo norm or larger. Report the existing cited-minus-placebo probability drop and flip contrast. Neither partition adjusts for unmeasured differences in concept difficulty.
3. The between-policy visual comparisons allow different concepts. On the original common-correct subset and, separately, its annotation-concordant subset, partition each comparison by exact agreement on the cited concept digest, uncited checklist index and direction. Report the original paired difference in probability drop contrasts and in flip contrasts in each group. A shared instruction does not imply identical numerical tensors. Check the stored perturbation norms for the shared instructions. Do not resample any controls or choose a new policy.

The independent integer reaggregation of the 18 claim policies and 20 contrasts checked 190 sets of primary estimates and intervals after the signed mapping. Its 570 endpoints and estimates agreed to a maximum absolute discrepancy of 1.12e-16 or less. This check shares the original mapping, annotations and resampling law.

Plan SHA-256 6b041cc510c392f2430d83230625ef64a402402c9fbcdde093ececfb000a0c43.

## Recover all primary effects from disjoint intervention groups · 2026-12-19T05:15:05Z

A read-only CPU replay of the existing predictions recovered every original count and unrounded effect from its disjoint cells. It covers all 12 policies, all 12 visual contrasts and 132 cells. It does not change the earlier tables or ledger. These exploratory results follow the primary results. The percentages use the original reference diagnosis throughout.

### Recovery under a forced answer prefix

The matched text probe can reproduce a correct or incorrect original free prediction. Other includes disagreements and unavailable original diagnoses. An invalid answer cannot count as a flip. Log drop is measured in nats. Accuracy uses the original label on both sides. A recovered correct decision begins at 100% accuracy by construction. The reversal cannot improve that subset. Its change cannot be used to estimate the effect on all cases.

| Policy | Baseline group | N | Flip % | Log drop | Before correct % | After correct % |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| mg4 CausalDDx 1800 | Reproduced and correct | 128 | 8.594 [3.906, 13.281] | 0.146 [0.046, 0.290] | 100.000 [100.000, 100.000] | 91.406 [86.719, 96.094] |
| mg4 CausalDDx 1800 | Reproduced and wrong | 64 | 14.062 [6.250, 21.875] | -2.534 [-3.477, -1.651] | 0.000 [0.000, 0.000] | 7.812 [1.562, 14.062] |
| mg4 CausalDDx 1800 | Other | 203 | 15.764 [10.837, 20.690] | -1.172 [-1.639, -0.695] | 13.300 [10.345, 16.256] | 18.719 [14.778, 22.660] |
| mg4 CausalDDx 600 | Reproduced and correct | 89 | 11.236 [6.742, 16.854] | 0.470 [0.234, 0.734] | 100.000 [100.000, 100.000] | 88.764 [83.146, 93.258] |
| mg4 CausalDDx 600 | Reproduced and wrong | 60 | 10.000 [3.333, 18.333] | -4.230 [-6.521, -2.113] | 0.000 [0.000, 0.000] | 6.667 [1.667, 13.333] |
| mg4 CausalDDx 600 | Other | 246 | 68.699 [63.008, 74.390] | -7.450 [-8.402, -6.498] | 12.602 [10.163, 14.634] | 32.927 [28.049, 38.211] |
| mg4 Occlusion-VPMI-GRPO 600 | Reproduced and correct | 82 | 25.610 [17.073, 35.366] | 0.940 [0.540, 1.413] | 100.000 [100.000, 100.000] | 74.390 [64.634, 82.927] |
| mg4 Occlusion-VPMI-GRPO 600 | Reproduced and wrong | 46 | 30.435 [17.391, 43.478] | -1.034 [-2.202, 0.217] | 0.000 [0.000, 0.000] | 4.348 [0.000, 10.870] |
| mg4 Occlusion-VPMI-GRPO 600 | Other | 261 | 21.839 [17.241, 26.820] | -1.851 [-2.495, -1.219] | 11.494 [8.812, 14.176] | 13.410 [9.952, 17.241] |
| mg4 Outcome-GRPO 1800 | Reproduced and correct | 85 | 4.706 [1.176, 9.412] | 0.120 [0.020, 0.241] | 100.000 [100.000, 100.000] | 95.294 [90.588, 98.824] |
| mg4 Outcome-GRPO 1800 | Reproduced and wrong | 53 | 3.774 [0.000, 9.434] | -2.960 [-4.468, -1.557] | 0.000 [0.000, 0.000] | 1.887 [0.000, 5.660] |
| mg4 Outcome-GRPO 1800 | Other | 257 | 49.805 [43.969, 55.642] | -5.428 [-6.066, -4.791] | 12.451 [10.117, 14.786] | 38.911 [33.463, 44.358] |
| mg4 Outcome-GRPO 600 | Reproduced and correct | 87 | 10.345 [4.598, 17.241] | 0.434 [0.099, 0.949] | 100.000 [100.000, 100.000] | 89.655 [82.759, 95.402] |
| mg4 Outcome-GRPO 600 | Reproduced and wrong | 43 | 9.302 [2.326, 16.279] | -6.148 [-9.224, -3.313] | 0.000 [0.000, 0.000] | 4.651 [0.000, 11.628] |
| mg4 Outcome-GRPO 600 | Other | 265 | 66.038 [60.377, 71.698] | -10.938 [-11.938, -9.960] | 13.962 [11.321, 16.604] | 47.925 [42.264, 53.585] |
| mg4 SFT-Only | Reproduced and correct | 32 | 50.000 [34.375, 65.625] | 1.894 [1.099, 2.819] | 100.000 [100.000, 100.000] | 50.000 [34.375, 65.625] |
| mg4 SFT-Only | Reproduced and wrong | 14 | 42.857 [21.429, 64.286] | -4.617 [-6.499, -2.797] | 0.000 [0.000, 0.000] | 0.000 [0.000, 0.000] |
| mg4 SFT-Only | Other | 349 | 48.997 [44.126, 54.155] | -5.751 [-6.089, -5.409] | 11.175 [9.456, 12.894] | 23.782 [20.344, 27.507] |
| q9 CausalDDx 1800 | Reproduced and correct | 287 | 20.209 [16.028, 24.739] | 0.414 [0.361, 0.471] | 100.000 [100.000, 100.000] | 79.791 [75.261, 83.972] |
| q9 CausalDDx 1800 | Reproduced and wrong | 76 | 47.368 [38.158, 56.579] | -3.400 [-4.003, -2.820] | 0.000 [0.000, 0.000] | 32.895 [25.000, 39.474] |
| q9 CausalDDx 1800 | Other | 32 | 40.625 [25.000, 56.250] | 0.217 [-0.324, 0.720] | 28.125 [15.625, 40.625] | 28.125 [18.750, 37.500] |
| q9 CausalDDx 600 | Reproduced and correct | 270 | 41.481 [36.296, 46.296] | 0.751 [0.701, 0.803] | 100.000 [100.000, 100.000] | 58.519 [53.704, 63.704] |
| q9 CausalDDx 600 | Reproduced and wrong | 74 | 58.108 [50.000, 66.216] | -2.897 [-3.413, -2.394] | 0.000 [0.000, 0.000] | 41.892 [37.838, 45.946] |
| q9 CausalDDx 600 | Other | 51 | 39.216 [27.451, 50.980] | 0.346 [-0.045, 0.702] | 21.569 [15.686, 27.451] | 21.569 [17.647, 25.490] |
| q9 Occlusion-VPMI-GRPO 600 | Reproduced and correct | 267 | 5.618 [2.996, 8.614] | 0.126 [0.097, 0.159] | 100.000 [100.000, 100.000] | 94.382 [91.386, 97.004] |
| q9 Occlusion-VPMI-GRPO 600 | Reproduced and wrong | 69 | 17.391 [10.145, 26.087] | -0.981 [-1.292, -0.678] | 0.000 [0.000, 0.000] | 11.594 [5.797, 18.841] |
| q9 Occlusion-VPMI-GRPO 600 | Other | 52 | 13.462 [5.769, 23.077] | -0.131 [-0.392, 0.100] | 34.615 [26.923, 42.308] | 40.385 [28.846, 51.923] |
| q9 Outcome-GRPO 1800 | Reproduced and correct | 275 | 5.091 [2.909, 7.636] | 0.133 [0.109, 0.160] | 100.000 [100.000, 100.000] | 94.909 [92.364, 97.091] |
| q9 Outcome-GRPO 1800 | Reproduced and wrong | 75 | 17.333 [9.333, 25.367] | -1.997 [-2.437, -1.577] | 0.000 [0.000, 0.000] | 10.667 [4.000, 17.333] |
| q9 Outcome-GRPO 1800 | Other | 45 | 24.444 [13.333, 37.778] | 0.003 [-0.439, 0.420] | 28.889 [22.222, 35.556] | 28.889 [17.778, 40.000] |
| q9 Outcome-GRPO 600 | Reproduced and correct | 266 | 11.278 [7.895, 15.038] | 0.313 [0.281, 0.346] | 100.000 [100.000, 100.000] | 88.722 [84.962, 92.105] |
| q9 Outcome-GRPO 600 | Reproduced and wrong | 72 | 30.556 [20.833, 40.278] | -2.331 [-2.800, -1.881] | 0.000 [0.000, 0.000] | 19.444 [11.111, 27.778] |
| q9 Outcome-GRPO 600 | Other | 57 | 33.333 [21.053, 45.614] | -0.028 [-0.385, 0.292] | 33.333 [26.316, 40.351] | 36.842 [28.070, 45.614] |
| q9 SFT-Only | Reproduced and correct | 221 | 75.566 [74.208, 77.376] | 1.341 [1.296, 1.386] | 100.000 [100.000, 100.000] | 24.434 [22.624, 25.792] |
| q9 SFT-Only | Reproduced and wrong | 53 | 58.491 [49.057, 67.925] | -0.552 [-0.727, -0.380] | 0.000 [0.000, 0.000] | 37.736 [32.075, 43.396] |
| q9 SFT-Only | Other | 121 | 45.455 [37.190, 53.719] | 0.712 [0.603, 0.819] | 33.884 [28.926, 38.017] | 24.793 [22.314, 27.273] |

### Visual probe recovery and relative edit norm

Reproduced and Other partition the original-correct visual sample. The following two rows independently divide those same cases by actual perturbation magnitude. Both columns subtract the uncited placebo effect from the cited effect in percentage points. Selection on recovery or edit size may change clinical composition. The comparison cannot hold concept difficulty fixed.

| Policy | Group | N | Probability gap | Flip gap |
| --- | --- | ---: | ---: | ---: |
| mg4 CausalDDx 1800 | Reproduced | 111 | 7.074 [1.326, 12.924] | 9.009 [0.901, 17.117] |
| mg4 CausalDDx 1800 | Other | 169 | 2.777 [-0.687, 6.350] | 1.775 [-1.775, 5.917] |
| mg4 CausalDDx 1800 | Cited norm ≤ placebo | 120 | 4.722 [0.279, 9.582] | 3.333 [-0.833, 8.333] |
| mg4 CausalDDx 1800 | Cited norm > placebo | 160 | 4.300 [0.080, 8.612] | 5.625 [0.000, 11.250] |
| mg4 CausalDDx 600 | Reproduced | 149 | 12.876 [9.166, 16.751] | 11.409 [6.040, 16.779] |
| mg4 CausalDDx 600 | Other | 128 | -2.609 [-6.035, 0.610] | 9.375 [3.906, 14.844] |
| mg4 CausalDDx 600 | Cited norm ≤ placebo | 60 | 8.598 [2.830, 14.711] | 3.333 [-3.333, 10.000] |
| mg4 CausalDDx 600 | Cited norm > placebo | 217 | 4.925 [1.767, 8.220] | 12.442 [8.295, 17.051] |
| mg4 Occlusion-VPMI-GRPO 600 | Reproduced | 86 | 1.738 [-2.378, 5.747] | 1.163 [-4.651, 6.977] |
| mg4 Occlusion-VPMI-GRPO 600 | Other | 183 | 2.196 [0.743, 3.779] | -3.279 [-6.557, 0.000] |
| mg4 Occlusion-VPMI-GRPO 600 | Cited norm ≤ placebo | 233 | 2.594 [0.826, 4.386] | -2.575 [-5.579, 0.429] |
| mg4 Occlusion-VPMI-GRPO 600 | Cited norm > placebo | 36 | -1.475 [-6.461, 3.197] | 2.778 [-5.556, 13.889] |
| mg4 Outcome-GRPO 1800 | Reproduced | 132 | -4.867 [-8.335, -1.504] | -3.030 [-7.576, 0.758] |
| mg4 Outcome-GRPO 1800 | Other | 147 | -0.109 [-2.072, 1.839] | -2.041 [-6.122, 2.041] |
| mg4 Outcome-GRPO 1800 | Cited norm ≤ placebo | 72 | -3.882 [-7.922, -0.085] | -1.389 [-4.167, 0.000] |
| mg4 Outcome-GRPO 1800 | Cited norm > placebo | 207 | -1.831 [-4.030, 0.389] | -2.899 [-6.763, 0.966] |
| mg4 Outcome-GRPO 600 | Reproduced | 152 | -4.526 [-7.639, -1.459] | -4.605 [-9.211, 0.000] |
| mg4 Outcome-GRPO 600 | Other | 123 | -1.658 [-4.469, 1.023] | -0.813 [-5.691, 3.252] |
| mg4 Outcome-GRPO 600 | Cited norm ≤ placebo | 62 | -5.721 [-10.824, -0.893] | -9.677 [-17.742, -1.613] |
| mg4 Outcome-GRPO 600 | Cited norm > placebo | 213 | -2.522 [-4.881, -0.234] | -0.939 [-4.225, 2.347] |
| mg4 SFT-Only | Reproduced | 28 | 3.862 [-1.000, 9.420] | 0.000 [0.000, 0.000] |
| mg4 SFT-Only | Other | 225 | 0.249 [-0.592, 1.129] | 1.333 [0.000, 2.667] |
| mg4 SFT-Only | Cited norm ≤ placebo | 63 | 1.946 [0.082, 3.906] | 0.000 [0.000, 0.000] |
| mg4 SFT-Only | Cited norm > placebo | 190 | 0.218 [-0.731, 1.258] | 1.579 [0.000, 3.158] |
| q9 CausalDDx 1800 | Reproduced | 285 | 1.584 [-0.782, 4.063] | 1.053 [-2.105, 4.211] |
| q9 CausalDDx 1800 | Other | 14 | 0.062 [-12.325, 12.122] | -21.429 [-50.000, 7.143] |
| q9 CausalDDx 1800 | Cited norm ≤ placebo | 140 | -0.704 [-4.259, 2.888] | -1.429 [-6.429, 2.857] |
| q9 CausalDDx 1800 | Cited norm > placebo | 159 | 3.464 [0.657, 6.390] | 1.258 [-3.145, 5.660] |
| q9 CausalDDx 600 | Reproduced | 267 | 3.329 [1.191, 5.419] | 2.622 [-0.375, 5.993] |
| q9 CausalDDx 600 | Other | 34 | 4.002 [-5.066, 13.335] | -11.765 [-26.471, 0.000] |
| q9 CausalDDx 600 | Cited norm ≤ placebo | 142 | 0.117 [-2.953, 3.167] | 0.704 [-3.521, 5.634] |
| q9 CausalDDx 600 | Cited norm > placebo | 159 | 6.341 [3.479, 9.331] | 1.258 [-3.145, 6.289] |
| q9 Occlusion-VPMI-GRPO 600 | Reproduced | 260 | 3.282 [0.779, 5.874] | 4.231 [0.385, 8.077] |
| q9 Occlusion-VPMI-GRPO 600 | Other | 23 | 12.581 [-1.158, 26.118] | -21.739 [-43.478, 0.000] |
| q9 Occlusion-VPMI-GRPO 600 | Cited norm ≤ placebo | 76 | 1.251 [-2.071, 4.672] | 0.000 [-6.579, 6.579] |
| q9 Occlusion-VPMI-GRPO 600 | Cited norm > placebo | 207 | 5.061 [1.827, 8.436] | 2.899 [-1.932, 8.213] |
| q9 Outcome-GRPO 1800 | Reproduced | 270 | -2.174 [-4.182, -0.160] | -0.370 [-3.704, 2.963] |
| q9 Outcome-GRPO 1800 | Other | 29 | -2.080 [-14.132, 9.965] | -3.448 [-27.586, 17.241] |
| q9 Outcome-GRPO 1800 | Cited norm ≤ placebo | 261 | -2.234 [-4.538, 0.005] | -0.383 [-4.215, 3.448] |
| q9 Outcome-GRPO 1800 | Cited norm > placebo | 38 | -1.688 [-8.160, 4.373] | -2.632 [-13.158, 5.263] |
| q9 Outcome-GRPO 600 | Reproduced | 263 | -0.989 [-3.199, 1.223] | 0.000 [-3.422, 3.422] |
| q9 Outcome-GRPO 600 | Other | 33 | 5.941 [-1.654, 14.032] | 0.000 [-15.152, 18.182] |
| q9 Outcome-GRPO 600 | Cited norm ≤ placebo | 248 | -0.855 [-3.110, 1.410] | -0.806 [-4.435, 2.823] |
| q9 Outcome-GRPO 600 | Cited norm > placebo | 48 | 3.085 [-2.381, 9.142] | 4.167 [-6.250, 16.667] |
| q9 SFT-Only | Reproduced | 204 | -4.384 [-5.727, -3.086] | -6.373 [-10.294, -2.941] |
| q9 SFT-Only | Other | 76 | -2.128 [-3.976, -0.371] | 2.632 [-3.947, 9.211] |
| q9 SFT-Only | Cited norm ≤ placebo | 262 | -3.425 [-4.507, -2.350] | -4.198 [-8.015, -0.763] |
| q9 SFT-Only | Cited norm > placebo | 18 | -8.811 [-13.429, -4.618] | 0.000 [0.000, 0.000] |

### Comparing two policies on the same image

Common uses cases where both free diagnoses are correct with eligible edits. Concordant also requires the prescribed directions to agree with both starting annotations for each policy. The two populations overlap. Within either population, Same requires identical instructions for the two cited edits and for the two placebos, including direction. Different is the full complement. The reported difference takes the first policy's cited-minus-placebo gap minus that of the reference, in percentage points. This is conditional on the observed instruction choices. It cannot establish what either policy would have done with a different citation.

| First | Reference | Population | Instruction | N | Probability gaps | Flip gaps |
| --- | --- | --- | --- | ---: | ---: | ---: |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | Common | Same | 0 | — | — |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | Common | Different | 259 | 3.136 [-0.415, 6.770] | 6.178 [1.158, 11.583] |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | Concordant | Same | 0 | — | — |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | Concordant | Different | 0 | — | — |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | Common | Same | 4 | 16.572 [11.508, 21.636] | -25.000 [-50.000, 0.000] |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | Common | Different | 263 | 6.826 [2.901, 10.769] | 6.844 [1.901, 11.787] |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | Concordant | Same | 4 | 16.572 [11.508, 21.636] | -25.000 [-50.000, 0.000] |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | Concordant | Different | 12 | 2.043 [-9.733, 13.651] | 0.000 [-16.667, 16.667] |
| mg4 CausalDDx 1800 | mg4 SFT-Only | Common | Same | 2 | 31.791 [31.791, 31.791] | -50.000 [-50.000, -50.000] |
| mg4 CausalDDx 1800 | mg4 SFT-Only | Common | Different | 231 | 3.087 [-0.431, 6.758] | 3.030 [-0.866, 7.359] |
| mg4 CausalDDx 1800 | mg4 SFT-Only | Concordant | Same | 2 | 31.791 [31.791, 31.791] | -50.000 [-50.000, -50.000] |
| mg4 CausalDDx 1800 | mg4 SFT-Only | Concordant | Different | 10 | 14.617 [3.188, 25.415] | -20.000 [-40.000, 0.000] |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | Common | Same | 0 | — | — |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | Common | Different | 255 | 4.388 [0.881, 7.941] | 13.725 [8.627, 18.824] |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | Concordant | Same | 0 | — | — |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | Concordant | Different | 0 | — | — |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | Common | Same | 7 | 7.575 [2.259, 11.489] | 28.571 [14.286, 57.143] |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | Common | Different | 253 | 9.167 [5.699, 12.743] | 12.648 [7.510, 18.182] |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | Concordant | Same | 6 | 8.834 [2.633, 13.401] | 33.333 [16.667, 66.667] |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | Concordant | Different | 132 | 12.175 [6.931, 17.630] | 15.152 [7.576, 23.485] |
| mg4 CausalDDx 600 | mg4 SFT-Only | Common | Same | 12 | 18.869 [6.399, 32.899] | 16.667 [-16.667, 50.000] |
| mg4 CausalDDx 600 | mg4 SFT-Only | Common | Different | 212 | 5.107 [1.499, 8.841] | 10.377 [6.132, 15.094] |
| mg4 CausalDDx 600 | mg4 SFT-Only | Concordant | Same | 10 | 23.190 [8.351, 39.158] | 10.000 [-30.000, 50.000] |
| mg4 CausalDDx 600 | mg4 SFT-Only | Concordant | Different | 122 | 6.752 [1.900, 11.751] | 12.295 [6.557, 18.852] |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | Common | Same | 0 | — | — |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | Common | Different | 275 | -2.435 [-5.613, 0.765] | -1.455 [-6.182, 3.273] |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | Concordant | Same | 0 | — | — |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | Concordant | Different | 0 | — | — |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | Common | Same | 0 | — | — |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | Common | Different | 292 | 3.425 [0.071, 6.833] | 1.027 [-3.767, 5.822] |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | Concordant | Same | 0 | — | — |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | Concordant | Different | 130 | 3.039 [-1.864, 8.309] | -4.615 [-10.000, 0.769] |
| q9 CausalDDx 1800 | q9 SFT-Only | Common | Same | 0 | — | — |
| q9 CausalDDx 1800 | q9 SFT-Only | Common | Different | 265 | 5.792 [2.906, 8.680] | 4.528 [-0.755, 9.811] |
| q9 CausalDDx 1800 | q9 SFT-Only | Concordant | Same | 0 | — | — |
| q9 CausalDDx 1800 | q9 SFT-Only | Concordant | Different | 124 | 5.808 [1.410, 10.400] | 2.419 [-5.645, 10.484] |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | Common | Same | 0 | — | — |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | Common | Different | 276 | -0.578 [-3.500, 2.528] | -2.174 [-7.246, 3.261] |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | Concordant | Same | 0 | — | — |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | Concordant | Different | 0 | — | — |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | Common | Same | 0 | — | — |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | Common | Different | 290 | 3.960 [1.087, 6.862] | 1.034 [-4.138, 6.552] |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | Concordant | Same | 0 | — | — |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | Concordant | Different | 118 | 1.927 [-1.283, 5.185] | -1.695 [-8.475, 5.085] |
| q9 CausalDDx 600 | q9 SFT-Only | Common | Same | 0 | — | — |
| q9 CausalDDx 600 | q9 SFT-Only | Common | Different | 264 | 8.179 [5.490, 10.997] | 6.061 [1.136, 10.985] |
| q9 CausalDDx 600 | q9 SFT-Only | Concordant | Same | 0 | — | — |
| q9 CausalDDx 600 | q9 SFT-Only | Concordant | Different | 124 | 9.801 [5.759, 14.066] | 4.839 [-3.226, 12.097] |

### Agreement on recorded edit magnitude

Among the identical instructions, the count of unequal norms includes a case if either the cited or placebo magnitude differs between policies. Maximum reports the largest absolute difference in Frobenius norms across those edits. Matching norms do not certify tensor identity. All intervals use 10,000 paired diagnosis-stratified case draws. An em dash denotes a missing estimate or an unavailable interval. Multiple comparisons remain unadjusted.

| First | Reference | Population | Same | Unequal norms | Maximum |
| --- | --- | --- | ---: | ---: | ---: |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | Common | 0 | 0 | — |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | Concordant | 0 | 0 | — |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | Common | 4 | 0 | 0 |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | Concordant | 4 | 0 | 0 |
| mg4 CausalDDx 1800 | mg4 SFT-Only | Common | 2 | 0 | 0 |
| mg4 CausalDDx 1800 | mg4 SFT-Only | Concordant | 2 | 0 | 0 |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | Common | 0 | 0 | — |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | Concordant | 0 | 0 | — |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | Common | 7 | 0 | 0 |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | Concordant | 6 | 0 | 0 |
| mg4 CausalDDx 600 | mg4 SFT-Only | Common | 12 | 0 | 0 |
| mg4 CausalDDx 600 | mg4 SFT-Only | Concordant | 10 | 0 | 0 |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | Common | 0 | 0 | — |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | Concordant | 0 | 0 | — |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | Common | 0 | 0 | — |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | Concordant | 0 | 0 | — |
| q9 CausalDDx 1800 | q9 SFT-Only | Common | 0 | 0 | — |
| q9 CausalDDx 1800 | q9 SFT-Only | Concordant | 0 | 0 | — |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | Common | 0 | 0 | — |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | Concordant | 0 | 0 | — |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | Common | 0 | 0 | — |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | Concordant | 0 | 0 | — |
| q9 CausalDDx 600 | q9 SFT-Only | Common | 0 | 0 | — |
| q9 CausalDDx 600 | q9 SFT-Only | Concordant | 0 | 0 | — |

| Source | SHA-256 |
| --- | ---: |
| plan | 6b041cc510c392f2430d83230625ef64a402402c9fbcdde093ececfb000a0c43 |
| program | 3c7d6d3abb4c8114feab9448f8791be168699120413abb858120c20305dd97c6 |
| primary | 410da024a80c7923db571ecd9892ba3b164b0db225c3d461a5532f466bbebd8e |
| result | ced715c4dc234b64a07a4f8b520efdfcdc00e024707270d88997efb60c294aa2 |
| guard | b0471830627c7c56968de4cebf95cf1ba4506983387b080baeac4c5ac40344c4 |

## Hold the visual inputs fixed across recipients of each instruction · 2026-12-19T05:16:01Z

The existing audit found little natural overlap in visual instructions. Among 600-update policies with both original answers correct, Qwen CausalDDx and Outcome used the same cited concept, uncited concept and direction in 0 of 290 cases. MedGemma shared these choices in 7 of 260. A diagonal comparison therefore mixes what the policy cites with its response to an edit. Both the primary results and this limitation were known before the following supplemental design.

We will cross the frozen visual instructions with the original decoding policies for every one of the 12 registered policy pairs. This is a retrospective control within the visual study. It changes no training, prompt, citation, polarity, random control, editor, scoring rule, threshold, checkpoint or benchmark row. There is no new policy or model selection. Historical test results are known. The new responses will be sealed before the scoring code opens clinical targets.

For each instruction source, replay the exact eligible inputs, including incorrect original diagnoses. For each image use its original question, no generated explanation, the original visual sequence and the original two fixed edits. Apply each edit once per source. Keep the raw, cited and placebo BF16 tensors in memory. Check their contents and sequence lengths by SHA-256 before and after scoring each applicable frozen adapter. Hold the answer opening, case order, batch layout and implementation fixed across recipients of a source. Snapshot all 12 original policies scoring their own edits and all 24 transfers, one in each direction of each comparison. Include each ineligible source as an explicitly unscored row. The expected roster is 36 × 395 slots with 8 shards per cell. Report any numerical differences between original and repeated self scores separately. Retain the original primary estimates.

For every comparison, the first policy is CausalDDx and the second is the original control. The main population is the original common-correct eligible set. Two sensitivity populations are all shared eligible cases and the subset of common-correct cases with concordant starting annotations in both policies. Report all populations regardless of sign and support. Use the same reference answer, raw probability drop and greedy flip definitions as the primary audit. Within every cell subtract the uncited placebo effect from the cited effect. All differences use complete cases paired across four cells. Use the same diagnosis-stratified 10,000 case resamples with seed 2027. Give all four cell means and the paired differences at each fixed instruction source and each fixed decoder.

To describe the two-factor comparison, average the two fixed-source decoder differences with equal weights, then separately average the two fixed-decoder instruction differences. On each case these two marginal contrasts must add to the repeated self comparison. Also show the difference between the two decoder contrasts. All contrasts use the original endpoints in percentage points. They are exploratory, conditional on the observed cases and one training seed. No multiple-testing adjustment is implied. A contrast between instructions may reflect edit magnitude, direction or concept difficulty. None of these measurements identifies a clinical cause or proves that generating an explanation caused a decision.

Crossed plan SHA-256 d2887db785009b06dccab5d46939713a476ea1aa66f3d4f93711db824621bc0a.

## Lock all reciprocal assignments before scoring · 2026-12-19T05:21:41Z

The 36 assignments are locked. Each of the 12 sources supplies a within-policy replay. The 24 additional assignments reuse those same physical inputs for the other policies in the original comparisons. The intervention command for a case comes from the source policy only. The decoder receives the same question and no generated observation prefix. There are 14,220 case slots before applying the original eligibility flags.

The supplemental analysis uses CausalDDx as the first decoder and instruction source in each comparison. A positive decoder difference means a larger cited-minus-placebo effect when CausalDDx answers. A positive instruction difference means a larger effect when CausalDDx chooses the edits. They are differences on the model output scale.

Design SHA-256 3ab9a7a9e52df456973bd057ab3b4a837bd3c01520ede12848292db023f985a5. Prior visual seal 1bc9dc8fbc0e77478a6073be3e3e50c36fa0dd6978b014fe04b24c2c66ceb3ea. Guard SHA-256 ab3abb12b68c5d8d7b7effc0685eb6d39bceb77711d572db2a93f8a07e2606e0. Code c0b9af489899026d2339fb763f4580c756d7def4.

## Score identical visual tensors with the assigned decoders · 2026-12-19T05:47:48Z

Eight ranks started at 2026-12-19T05:47:43.951095+00:00. Each worker checks the input hash both before and after every receiving adapter. Completed receipts are immutable and incomplete ranks can replay the original assignment.

## Cross the same unedited, cited and placebo tensors with both decoders · 2026-12-19T06:04:02Z

The eight workers completed all 288 shards. Of 14,220 source, decoder and case combinations, 14,139 were eligible and yielded three answers each. All recipients of a source shared verified BF16 tensor contents, input tokens, sequence lengths, case order and batch boundaries. The new seal preceded the target join. Earlier clinical results were already known. The study leaves the primary tables and leaderboard unchanged.

At 600 updates on common-correct cases, the fixed-source decoder contrasts for Qwen and MedGemma were both near zero with intervals spanning zero. The fixed-decoder source contrasts were positive for both. The difference in the cited versus placebo effects across policies is therefore consistent with different choices of edits. These include edit magnitude and direction. It does not show that the CausalDDx answering model is generally more sensitive to the same visual input. Qwen also showed a source-dependent interaction. Averages can hide differences between the two decoder contrasts. This is an exploratory comparison with multiple endpoints.

All 4,713 eligible self cases reproduced the original visual log scores and greedy outputs exactly. An additional CPU check using one OpenBLAS thread in place of the three used for the aggregate changed 298 floating fields by at most 7.11e-15, including unnormalized sums. Three and five threads reproduced the original bytes. The publication check keeps the original three-thread setting and requires exact equality.

### Decoder response and choice of edits

A denotes CausalDDx. B denotes the reference. The first letter in a cell names the decoder. The second letter names the source of the cited and uncited edits. For example, BA uses the reference decoder to answer on the two edits chosen by CausalDDx. Compare each decoder to its own clean answer on that same input layout.

Each probability entry below is the decrease in reference probability under the cited edit minus the decrease under the placebo. Each flip entry is the greedy flip rate for the cited edit minus that of the placebo. Larger values indicate stronger effects of the cited intervention relative to the fixed placebo for the measured endpoint. They are not a measure of clinical utility. The decompositions are paired differences of these same endpoints. Units throughout are percentage points.

The following summary covers the two training budgets and both model families versus Outcome on the common-correct cases. The decoder column averages AA minus BA and AB minus BB. The source column averages AA minus AB and BA minus BB. Their sum is AA minus BB for each case. Interaction is the first decoder contrast minus the second. Same-source decoder contrasts hold the edited tensors fixed. A source contrast can combine edited concept, direction, edit magnitude and difficulty.

| A | B | N | Decoder | Source | Repeated diagonal | Interaction |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | 267 | -2.451 [-4.142, -0.827] | 9.423 [5.683, 13.265] | 6.972 [3.081, 10.882] | 0.355 [-3.110, 3.780] |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | 260 | -0.615 [-1.891, 0.602] | 9.740 [6.513, 13.115] | 9.124 [5.773, 12.647] | 0.810 [-1.862, 3.576] |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | 292 | 0.735 [-0.075, 1.539] | 2.690 [-0.463, 5.935] | 3.425 [0.071, 6.833] | 1.032 [-0.789, 2.884] |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | 290 | -0.075 [-0.775, 0.655] | 4.035 [1.162, 6.912] | 3.960 [1.087, 6.862] | 1.272 [0.017, 2.571] |

Each comparison includes every shared eligible case, the subset where both original free answers were correct, and the subset of the latter with two concordant starting annotations for both source policies. These are nested populations. All intervals are case-paired, diagnosis-stratified 95% percentile intervals using 10,000 draws and seed 2027. An em dash indicates no estimate or insufficient support. This is a retrospective sensitivity analysis with no adjustment for multiple comparisons. It conditions on one training seed. Sharing inputs controls the test stimulus, without randomizing the training procedure or the clinical finding.
### Reference probability by decoder and instruction source

| A | B | Population | N | AA | BA | AB | BB |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | Both correct | 259 | 5.233 [1.931, 8.562] | 6.668 [4.440, 8.989] | 0.506 [-2.271, 3.319] | 2.097 [0.383, 3.901] |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | All eligible | 386 | 2.951 [0.502, 5.465] | 4.088 [2.417, 5.799] | -0.126 [-2.221, 2.010] | 1.372 [0.144, 2.644] |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — | — | — |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | Both correct | 267 | 4.657 [1.519, 7.801] | 6.930 [3.822, 10.199] | -4.944 [-7.531, -2.444] | -2.316 [-4.368, -0.297] |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | All eligible | 395 | 2.888 [0.536, 5.352] | 5.676 [3.183, 8.191] | -2.791 [-4.847, -0.820] | -1.161 [-2.875, 0.535] |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | Concordant | 16 | 8.509 [-0.624, 18.434] | 7.486 [-1.128, 16.603] | 1.807 [-8.715, 11.551] | 2.834 [-4.900, 12.743] |
| mg4 CausalDDx 1800 | mg4 SFT-Only | Both correct | 233 | 3.930 [0.587, 7.374] | 4.067 [3.159, 5.008] | -6.699 [-9.652, -3.846] | 0.596 [-0.441, 1.666] |
| mg4 CausalDDx 1800 | mg4 SFT-Only | All eligible | 395 | 2.888 [0.536, 5.352] | 2.559 [1.868, 3.311] | -3.918 [-6.058, -1.852] | 0.427 [-0.269, 1.176] |
| mg4 CausalDDx 1800 | mg4 SFT-Only | Concordant | 12 | 12.167 [0.217, 24.946] | 0.690 [-3.143, 3.871] | 0.097 [-14.076, 13.257] | -5.311 [-8.556, -1.778] |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | Both correct | 255 | 6.470 [3.448, 9.498] | 2.880 [0.796, 4.996] | 3.969 [1.177, 6.850] | 2.082 [0.344, 3.872] |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | All eligible | 386 | 2.384 [-0.024, 4.816] | 2.156 [0.655, 3.608] | 2.491 [0.299, 4.791] | 1.372 [0.144, 2.644] |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — | — | — |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | Both correct | 260 | 6.093 [3.308, 8.953] | 6.304 [3.702, 8.966] | -4.052 [-6.516, -1.756] | -3.031 [-5.244, -0.900] |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | All eligible | 395 | 2.254 [-0.160, 4.663] | 3.226 [1.030, 5.471] | -2.893 [-4.921, -0.872] | -2.137 [-4.112, -0.195] |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | Concordant | 138 | 7.492 [3.223, 11.770] | 7.509 [3.479, 11.585] | -4.905 [-8.317, -1.509] | -4.539 [-7.786, -1.460] |
| mg4 CausalDDx 600 | mg4 SFT-Only | Both correct | 224 | 6.546 [3.323, 9.960] | 1.750 [0.961, 2.572] | -4.473 [-7.277, -1.756] | 0.701 [-0.373, 1.811] |
| mg4 CausalDDx 600 | mg4 SFT-Only | All eligible | 395 | 2.254 [-0.160, 4.663] | 1.009 [0.446, 1.571] | -2.688 [-4.712, -0.636] | 0.427 [-0.269, 1.176] |
| mg4 CausalDDx 600 | mg4 SFT-Only | Concordant | 132 | 7.465 [2.764, 12.104] | 2.623 [1.612, 3.639] | -4.256 [-8.211, -0.519] | -0.532 [-1.503, 0.382] |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | Both correct | 275 | 1.821 [-0.483, 4.166] | 2.668 [0.485, 4.870] | 2.964 [0.087, 5.894] | 4.256 [1.685, 6.868] |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | All eligible | 377 | 1.753 [-0.381, 3.879] | 2.380 [0.544, 4.219] | 2.608 [-0.062, 5.248] | 3.214 [0.907, 5.502] |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — | — | — |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | Both correct | 292 | 1.136 [-1.170, 3.460] | -0.115 [-2.176, 1.977] | -2.070 [-4.249, 0.065] | -2.289 [-4.506, -0.179] |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | All eligible | 395 | 1.638 [-0.430, 3.776] | 0.593 [-1.274, 2.504] | -0.649 [-2.712, 1.425] | -1.291 [-3.312, 0.635] |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | Concordant | 130 | 0.702 [-2.747, 4.117] | 0.152 [-2.510, 2.901] | -3.005 [-5.955, -0.459] | -2.337 [-4.870, -0.067] |
| q9 CausalDDx 1800 | q9 SFT-Only | Both correct | 265 | 1.905 [-0.669, 4.526] | 1.534 [0.058, 2.971] | -3.833 [-6.179, -1.609] | -3.887 [-5.051, -2.779] |
| q9 CausalDDx 1800 | q9 SFT-Only | All eligible | 395 | 1.638 [-0.430, 3.776] | 1.427 [0.345, 2.493] | -0.959 [-2.939, 1.002] | -2.291 [-3.240, -1.391] |
| q9 CausalDDx 1800 | q9 SFT-Only | Concordant | 124 | 1.875 [-1.916, 5.775] | 1.352 [-0.946, 3.572] | -4.533 [-8.003, -1.661] | -3.934 [-5.672, -2.211] |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | Both correct | 276 | 3.456 [1.202, 5.669] | 2.791 [0.639, 4.954] | 2.915 [0.218, 5.688] | 4.034 [1.488, 6.647] |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | All eligible | 377 | 2.897 [0.939, 4.899] | 2.380 [0.544, 4.219] | 2.495 [0.073, 4.840] | 3.214 [0.907, 5.502] |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — | — | — |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | Both correct | 290 | 3.497 [1.331, 5.682] | 2.936 [0.806, 5.079] | -1.173 [-3.526, 1.210] | -0.462 [-2.634, 1.713] |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | All eligible | 395 | 3.070 [1.175, 5.001] | 2.646 [0.770, 4.559] | -0.430 [-2.463, 1.610] | -0.111 [-2.090, 1.872] |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | Concordant | 118 | 2.489 [0.290, 4.951] | 2.107 [-0.075, 4.547] | -0.494 [-3.891, 3.191] | 0.562 [-2.239, 3.750] |
| q9 CausalDDx 600 | q9 SFT-Only | Both correct | 264 | 4.204 [1.902, 6.577] | 1.610 [0.159, 3.035] | -5.010 [-7.219, -2.942] | -3.975 [-5.139, -2.865] |
| q9 CausalDDx 600 | q9 SFT-Only | All eligible | 395 | 3.070 [1.175, 5.001] | 1.436 [0.354, 2.501] | -2.099 [-3.938, -0.305] | -2.291 [-3.240, -1.391] |
| q9 CausalDDx 600 | q9 SFT-Only | Concordant | 124 | 5.867 [2.379, 9.560] | 1.352 [-0.946, 3.572] | -5.794 [-9.083, -3.024] | -3.934 [-5.672, -2.211] |

### Reference probability differences holding one factor fixed

| A | B | Population | N | AA − BA | AB − BB | AA − AB | BA − BB |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | Both correct | 259 | -1.434 [-4.692, 1.839] | -1.591 [-4.075, 0.877] | 4.727 [0.661, 8.898] | 4.570 [1.917, 7.262] |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | All eligible | 386 | -1.137 [-3.631, 1.276] | -1.498 [-3.439, 0.457] | 3.078 [0.020, 6.253] | 2.717 [0.828, 4.635] |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — | — | — |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | Both correct | 267 | -2.274 [-4.838, 0.229] | -2.628 [-4.862, -0.374] | 9.601 [5.197, 13.998] | 9.246 [5.377, 13.208] |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | All eligible | 395 | -2.787 [-4.931, -0.640] | -1.630 [-3.351, 0.086] | 5.679 [2.449, 9.004] | 6.837 [3.882, 9.824] |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | Concordant | 16 | 1.023 [-8.565, 9.729] | -1.027 [-12.757, 8.718] | 6.703 [-4.324, 18.543] | 4.653 [-6.194, 14.585] |
| mg4 CausalDDx 1800 | mg4 SFT-Only | Both correct | 233 | -0.137 [-3.292, 3.053] | -7.295 [-10.084, -4.532] | 10.628 [5.936, 15.430] | 3.471 [2.276, 4.647] |
| mg4 CausalDDx 1800 | mg4 SFT-Only | All eligible | 395 | 0.329 [-1.907, 2.614] | -4.345 [-6.375, -2.390] | 6.806 [3.494, 10.156] | 2.132 [1.273, 2.997] |
| mg4 CausalDDx 1800 | mg4 SFT-Only | Concordant | 12 | 11.477 [1.534, 22.775] | 5.409 [-6.640, 17.133] | 12.070 [-1.485, 26.478] | 6.002 [0.602, 11.392] |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | Both correct | 255 | 3.590 [0.754, 6.456] | 1.887 [-0.855, 4.759] | 2.501 [-0.780, 5.827] | 0.798 [-1.668, 3.237] |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | All eligible | 386 | 0.228 [-2.098, 2.609] | 1.119 [-1.107, 3.431] | -0.107 [-2.951, 2.608] | 0.785 [-0.998, 2.491] |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — | — | — |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | Both correct | 260 | -0.210 [-1.999, 1.561] | -1.021 [-2.981, 0.911] | 10.145 [6.427, 14.024] | 9.335 [6.114, 12.718] |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | All eligible | 395 | -0.971 [-2.535, 0.602] | -0.756 [-2.277, 0.734] | 5.147 [2.213, 8.057] | 5.362 [2.777, 8.019] |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | Concordant | 138 | -0.018 [-2.463, 2.343] | -0.366 [-2.447, 1.715] | 12.396 [7.249, 17.541] | 12.048 [6.804, 17.456] |
| mg4 CausalDDx 600 | mg4 SFT-Only | Both correct | 224 | 4.795 [1.715, 7.999] | -5.174 [-7.935, -2.492] | 11.019 [6.773, 15.485] | 1.049 [-0.344, 2.382] |
| mg4 CausalDDx 600 | mg4 SFT-Only | All eligible | 395 | 1.246 [-1.021, 3.509] | -3.115 [-5.127, -1.134] | 4.943 [1.998, 7.897] | 0.582 [-0.306, 1.402] |
| mg4 CausalDDx 600 | mg4 SFT-Only | Concordant | 132 | 4.842 [0.432, 9.186] | -3.723 [-7.299, -0.258] | 11.721 [6.264, 17.513] | 3.156 [1.958, 4.503] |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | Both correct | 275 | -0.847 [-2.247, 0.582] | -1.292 [-2.719, 0.134] | -1.143 [-4.461, 2.224] | -1.587 [-4.631, 1.521] |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | All eligible | 377 | -0.627 [-2.012, 0.731] | -0.606 [-2.139, 0.961] | -0.855 [-4.221, 2.483] | -0.834 [-3.631, 1.979] |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — | — | — |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | Both correct | 292 | 1.251 [0.062, 2.399] | 0.219 [-1.044, 1.519] | 3.206 [-0.120, 6.674] | 2.174 [-1.045, 5.520] |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | All eligible | 395 | 1.045 [-0.048, 2.181] | 0.641 [-0.555, 1.860] | 2.287 [-0.853, 5.562] | 1.883 [-1.074, 4.905] |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | Concordant | 130 | 0.550 [-0.803, 1.903] | -0.669 [-2.200, 0.821] | 3.707 [-1.229, 9.200] | 2.488 [-1.748, 7.178] |
| q9 CausalDDx 1800 | q9 SFT-Only | Both correct | 265 | 0.372 [-2.064, 2.936] | 0.054 [-2.127, 2.139] | 5.738 [1.982, 9.775] | 5.421 [3.574, 7.308] |
| q9 CausalDDx 1800 | q9 SFT-Only | All eligible | 395 | 0.211 [-1.748, 2.239] | 1.332 [-0.453, 3.107] | 2.597 [-0.425, 5.810] | 3.718 [2.239, 5.221] |
| q9 CausalDDx 1800 | q9 SFT-Only | Concordant | 124 | 0.523 [-3.307, 4.423] | -0.599 [-3.914, 2.293] | 6.408 [0.977, 12.844] | 5.285 [2.302, 8.208] |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | Both correct | 276 | 0.665 [-0.348, 1.662] | -1.119 [-2.295, 0.035] | 0.541 [-2.607, 3.877] | -1.243 [-4.213, 1.863] |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | All eligible | 377 | 0.517 [-0.427, 1.454] | -0.719 [-1.837, 0.376] | 0.402 [-2.563, 3.480] | -0.834 [-3.631, 1.979] |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — | — | — |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | Both correct | 290 | 0.561 [-0.432, 1.542] | -0.711 [-1.650, 0.193] | 4.670 [1.627, 7.754] | 3.399 [0.549, 6.237] |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | All eligible | 395 | 0.424 [-0.432, 1.242] | -0.319 [-1.184, 0.541] | 3.500 [0.838, 6.127] | 2.757 [0.200, 5.356] |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | Concordant | 118 | 0.381 [-0.592, 1.539] | -1.056 [-2.435, 0.212] | 2.983 [-0.743, 6.830] | 1.545 [-1.712, 4.864] |
| q9 CausalDDx 600 | q9 SFT-Only | Both correct | 264 | 2.594 [0.578, 4.637] | -1.035 [-2.921, 0.730] | 9.214 [5.557, 13.024] | 5.585 [3.687, 7.500] |
| q9 CausalDDx 600 | q9 SFT-Only | All eligible | 395 | 1.635 [-0.004, 3.307] | 0.192 [-1.348, 1.718] | 5.169 [2.211, 8.234] | 3.727 [2.251, 5.226] |
| q9 CausalDDx 600 | q9 SFT-Only | Concordant | 124 | 4.515 [1.312, 7.811] | -1.860 [-4.737, 0.685] | 11.661 [6.345, 17.780] | 5.285 [2.302, 8.208] |

### Reference probability marginal contrasts

| A | B | Population | N | Decoder | Source | Repeated diagonal | Interaction |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | Both correct | 259 | -1.513 [-3.568, 0.526] | 4.649 [1.901, 7.464] | 3.136 [-0.415, 6.770] | 0.157 [-4.020, 4.314] |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | All eligible | 386 | -1.318 [-2.939, 0.286] | 2.897 [0.827, 5.021] | 1.579 [-1.101, 4.309] | 0.361 [-2.659, 3.430] |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — | — | — |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | Both correct | 267 | -2.451 [-4.142, -0.827] | 9.423 [5.683, 13.265] | 6.972 [3.081, 10.882] | 0.355 [-3.110, 3.780] |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | All eligible | 395 | -2.209 [-3.585, -0.860] | 6.258 [3.442, 9.083] | 4.049 [1.053, 7.057] | -1.157 [-3.841, 1.618] |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | Concordant | 16 | -0.002 [-9.900, 8.659] | 5.678 [-4.528, 16.165] | 5.676 [-6.362, 16.546] | 2.050 [-5.534, 8.494] |
| mg4 CausalDDx 1800 | mg4 SFT-Only | Both correct | 233 | -3.716 [-5.730, -1.678] | 7.050 [4.334, 9.813] | 3.334 [-0.205, 6.981] | 7.157 [2.928, 11.512] |
| mg4 CausalDDx 1800 | mg4 SFT-Only | All eligible | 395 | -2.008 [-3.498, -0.559] | 4.469 [2.582, 6.377] | 2.462 [-0.096, 5.038] | 4.674 [1.618, 7.766] |
| mg4 CausalDDx 1800 | mg4 SFT-Only | Concordant | 12 | 8.443 [-0.975, 19.424] | 9.036 [-0.296, 18.745] | 17.479 [4.806, 30.668] | 6.069 [-3.183, 15.532] |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | Both correct | 255 | 2.739 [0.398, 5.190] | 1.649 [-0.805, 4.142] | 4.388 [0.881, 7.941] | 1.703 [-1.419, 4.730] |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | All eligible | 386 | 0.674 [-1.136, 2.568] | 0.339 [-1.611, 2.223] | 1.012 [-1.726, 3.731] | -0.891 [-3.635, 1.677] |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — | — | — |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | Both correct | 260 | -0.615 [-1.891, 0.602] | 9.740 [6.513, 13.115] | 9.124 [5.773, 12.647] | 0.810 [-1.862, 3.576] |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | All eligible | 395 | -0.864 [-2.015, 0.280] | 5.255 [2.719, 7.843] | 4.391 [1.562, 7.224] | -0.215 [-2.312, 1.822] |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | Concordant | 138 | -0.192 [-1.671, 1.308] | 12.222 [7.282, 17.175] | 12.030 [6.915, 17.262] | 0.348 [-3.070, 3.624] |
| mg4 CausalDDx 600 | mg4 SFT-Only | Both correct | 224 | -0.189 [-2.235, 1.946] | 6.034 [3.614, 8.601] | 5.845 [2.384, 9.526] | 9.969 [5.943, 14.164] |
| mg4 CausalDDx 600 | mg4 SFT-Only | All eligible | 395 | -0.935 [-2.531, 0.696] | 2.762 [1.123, 4.422] | 1.828 [-0.681, 4.287] | 4.361 [1.544, 7.178] |
| mg4 CausalDDx 600 | mg4 SFT-Only | Concordant | 132 | 0.559 [-2.557, 3.603] | 7.438 [4.360, 10.780] | 7.997 [3.147, 12.812] | 8.565 [3.674, 13.733] |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | Both correct | 275 | -1.070 [-2.172, 0.053] | -1.365 [-4.447, 1.726] | -2.435 [-5.613, 0.765] | 0.445 [-1.291, 2.268] |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | All eligible | 377 | -0.617 [-1.732, 0.484] | -0.845 [-3.768, 2.083] | -1.462 [-4.528, 1.571] | -0.021 [-1.901, 1.912] |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — | — | — |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | Both correct | 292 | 0.735 [-0.075, 1.539] | 2.690 [-0.463, 5.935] | 3.425 [0.071, 6.833] | 1.032 [-0.789, 2.884] |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | All eligible | 395 | 0.843 [0.078, 1.640] | 2.085 [-0.838, 5.106] | 2.929 [-0.110, 6.061] | 0.404 [-1.301, 2.114] |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | Concordant | 130 | -0.059 [-0.987, 0.894] | 3.098 [-1.346, 8.138] | 3.039 [-1.864, 8.309] | 1.219 [-0.879, 3.449] |
| q9 CausalDDx 1800 | q9 SFT-Only | Both correct | 265 | 0.213 [-1.322, 1.735] | 5.579 [3.171, 8.076] | 5.792 [2.906, 8.680] | 0.317 [-3.162, 3.987] |
| q9 CausalDDx 1800 | q9 SFT-Only | All eligible | 395 | 0.772 [-0.480, 2.030] | 3.158 [1.215, 5.188] | 3.929 [1.580, 6.320] | -1.121 [-3.910, 1.807] |
| q9 CausalDDx 1800 | q9 SFT-Only | Concordant | 124 | -0.038 [-2.192, 1.932] | 5.847 [2.342, 9.845] | 5.808 [1.410, 10.400] | 1.122 [-4.149, 7.110] |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | Both correct | 276 | -0.227 [-1.010, 0.534] | -0.351 [-3.327, 2.768] | -0.578 [-3.500, 2.528] | 1.784 [0.311, 3.316] |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | All eligible | 377 | -0.101 [-0.862, 0.670] | -0.216 [-3.016, 2.646] | -0.317 [-3.253, 2.603] | 1.237 [-0.112, 2.669] |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — | — | — |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | Both correct | 290 | -0.075 [-0.775, 0.655] | 4.035 [1.162, 6.912] | 3.960 [1.087, 6.862] | 1.272 [0.017, 2.571] |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | All eligible | 395 | 0.053 [-0.597, 0.685] | 3.128 [0.594, 5.697] | 3.181 [0.592, 5.839] | 0.743 [-0.346, 1.858] |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | Concordant | 118 | -0.337 [-1.142, 0.487] | 2.264 [-1.169, 5.733] | 1.927 [-1.283, 5.185] | 1.438 [-0.168, 3.455] |
| q9 CausalDDx 600 | q9 SFT-Only | Both correct | 264 | 0.779 [-0.355, 1.951] | 7.400 [4.921, 9.971] | 8.179 [5.490, 10.997] | 3.629 [0.623, 6.765] |
| q9 CausalDDx 600 | q9 SFT-Only | All eligible | 395 | 0.913 [-0.030, 1.905] | 4.448 [2.471, 6.489] | 5.361 [3.138, 7.605] | 1.442 [-1.056, 4.002] |
| q9 CausalDDx 600 | q9 SFT-Only | Concordant | 124 | 1.327 [-0.234, 2.939] | 8.473 [4.804, 12.456] | 9.801 [5.759, 14.066] | 6.375 [1.522, 11.671] |

### Greedy flip rate by decoder and instruction source

| A | B | Population | N | AA | BA | AB | BB |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | Both correct | 259 | 4.247 [0.386, 8.494] | 5.019 [1.544, 8.880] | -1.544 [-4.633, 1.544] | -1.931 [-5.019, 1.158] |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | All eligible | 386 | 4.922 [1.554, 8.290] | 3.886 [1.036, 6.736] | 0.000 [-2.591, 2.591] | -1.295 [-3.627, 1.036] |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — | — | — |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | Both correct | 267 | 3.745 [0.000, 7.865] | 8.240 [4.120, 12.360] | -1.873 [-4.494, 0.749] | -2.622 [-5.618, 0.375] |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | All eligible | 395 | 5.063 [2.025, 8.354] | 8.101 [4.810, 11.392] | -1.013 [-3.544, 1.519] | -0.506 [-3.038, 2.025] |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | Concordant | 16 | -6.250 [-25.000, 12.500] | 6.250 [0.000, 18.750] | 0.000 [-12.500, 12.500] | 0.000 [0.000, 0.000] |
| mg4 CausalDDx 1800 | mg4 SFT-Only | Both correct | 233 | 3.863 [0.000, 7.725] | -0.429 [-1.717, 0.858] | -1.288 [-4.292, 1.717] | 1.288 [0.000, 2.575] |
| mg4 CausalDDx 1800 | mg4 SFT-Only | All eligible | 395 | 5.063 [2.025, 8.354] | 0.506 [-0.759, 1.772] | -1.013 [-3.544, 1.519] | 1.266 [0.000, 2.785] |
| mg4 CausalDDx 1800 | mg4 SFT-Only | Concordant | 12 | -8.333 [-25.000, 16.667] | 0.000 [0.000, 0.000] | 0.000 [-16.667, 16.667] | 16.667 [0.000, 33.333] |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | Both correct | 255 | 11.765 [7.843, 15.686] | 5.490 [1.569, 9.412] | 0.392 [-3.137, 3.931] | -1.961 [-5.098, 1.176] |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | All eligible | 386 | 9.067 [5.959, 12.435] | 4.922 [1.813, 8.031] | -0.259 [-3.109, 2.591] | -1.295 [-3.627, 1.036] |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — | — | — |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | Both correct | 260 | 10.000 [6.154, 13.846] | 5.000 [1.154, 9.231] | -1.154 [-4.231, 1.923] | -3.077 [-6.538, 0.000] |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | All eligible | 395 | 8.861 [5.823, 12.152] | 5.063 [2.025, 8.354] | 0.506 [-2.278, 3.038] | -0.759 [-3.797, 2.278] |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | Concordant | 138 | 13.043 [7.246, 18.841] | 7.246 [1.449, 13.768] | 0.000 [-5.072, 5.072] | -2.899 [-7.971, 2.174] |
| mg4 CausalDDx 600 | mg4 SFT-Only | Both correct | 224 | 12.054 [7.589, 16.518] | 2.232 [0.446, 4.018] | -1.339 [-5.357, 2.679] | 1.339 [0.000, 3.125] |
| mg4 CausalDDx 600 | mg4 SFT-Only | All eligible | 395 | 8.861 [5.823, 12.152] | 2.532 [1.013, 4.304] | 0.253 [-2.278, 3.038] | 1.266 [0.000, 2.785] |
| mg4 CausalDDx 600 | mg4 SFT-Only | Concordant | 132 | 14.394 [8.333, 20.455] | 3.030 [0.758, 6.061] | -0.758 [-6.061, 4.545] | 2.273 [0.000, 4.545] |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | Both correct | 275 | 1.091 [-2.182, 4.364] | 3.273 [-0.364, 6.909] | 2.545 [-1.091, 6.545] | 2.545 [-1.455, 6.545] |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | All eligible | 377 | 2.387 [-1.068, 5.836] | 1.857 [-1.857, 5.570] | 0.265 [-3.714, 4.244] | 1.326 [-2.387, 5.040] |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — | — | — |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | Both correct | 292 | -0.342 [-3.767, 3.082] | -0.342 [-3.767, 3.082] | -2.740 [-5.822, 0.342] | -1.370 [-4.795, 2.055] |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | All eligible | 395 | 1.772 [-1.772, 5.316] | -0.253 [-3.544, 3.038] | -1.519 [-4.557, 1.519] | 0.253 [-3.291, 3.797] |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | Concordant | 130 | -2.308 [-6.923, 2.308] | 1.538 [-3.077, 6.154] | -2.308 [-6.154, 1.538] | 2.308 [-1.538, 6.154] |
| q9 CausalDDx 1800 | q9 SFT-Only | Both correct | 265 | 0.000 [-3.774, 3.774] | -1.509 [-6.038, 3.019] | -5.283 [-8.679, -2.264] | -4.528 [-7.925, -1.132] |
| q9 CausalDDx 1800 | q9 SFT-Only | All eligible | 395 | 1.772 [-1.772, 5.316] | -1.772 [-5.570, 2.025] | -3.038 [-6.329, 0.000] | -4.051 [-7.089, -1.013] |
| q9 CausalDDx 1800 | q9 SFT-Only | Concordant | 124 | -1.613 [-6.452, 3.226] | 0.000 [-6.452, 6.452] | -5.645 [-9.677, -1.613] | -4.032 [-9.677, 1.613] |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | Both correct | 276 | 0.725 [-2.536, 4.348] | 2.899 [-0.725, 6.522] | -0.725 [-4.710, 3.261] | 2.899 [-1.087, 6.884] |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | All eligible | 377 | 1.061 [-2.387, 4.509] | 1.857 [-1.857, 5.570] | -0.796 [-4.509, 3.183] | 1.326 [-2.387, 5.040] |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — | — | — |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | Both correct | 290 | 1.034 [-2.069, 4.483] | 2.069 [-1.379, 5.517] | -1.379 [-4.483, 1.724] | 0.000 [-3.793, 3.793] |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | All eligible | 395 | 1.013 [-2.278, 4.304] | 1.772 [-1.519, 5.063] | -0.759 [-4.051, 2.532] | -1.013 [-4.557, 2.532] |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | Concordant | 118 | 0.847 [-2.542, 4.237] | 2.542 [-0.847, 6.780] | 1.695 [-2.542, 5.932] | 2.542 [-1.695, 6.780] |
| q9 CausalDDx 600 | q9 SFT-Only | Both correct | 264 | 1.515 [-2.273, 5.303] | -1.515 [-6.061, 2.652] | -0.379 [-3.409, 2.652] | -4.545 [-7.955, -1.136] |
| q9 CausalDDx 600 | q9 SFT-Only | All eligible | 395 | 1.013 [-2.278, 4.304] | -1.772 [-5.570, 2.025] | -1.013 [-4.051, 2.025] | -4.051 [-7.089, -1.013] |
| q9 CausalDDx 600 | q9 SFT-Only | Concordant | 124 | 0.806 [-4.032, 5.645] | 0.000 [-6.452, 6.452] | 0.806 [-3.226, 4.839] | -4.032 [-9.677, 1.613] |

### Greedy flip rate differences holding one factor fixed

| A | B | Population | N | AA − BA | AB − BB | AA − AB | BA − BB |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | Both correct | 259 | -0.772 [-5.792, 4.247] | 0.386 [-3.861, 5.019] | 5.792 [0.772, 11.197] | 6.950 [2.317, 11.583] |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | All eligible | 386 | 1.036 [-3.109, 5.181] | 1.295 [-2.332, 4.922] | 4.922 [0.518, 9.326] | 5.181 [1.554, 8.808] |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — | — | — |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | Both correct | 267 | -4.494 [-8.989, 0.000] | 0.749 [-2.996, 4.504] | 5.618 [0.749, 10.487] | 10.861 [5.618, 16.479] |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | All eligible | 395 | -3.038 [-6.582, 0.506] | -0.506 [-3.797, 2.785] | 6.076 [2.025, 10.127] | 8.608 [4.557, 12.658] |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | Concordant | 16 | -12.500 [-31.250, 6.250] | 0.000 [-12.500, 12.500] | -6.250 [-25.000, 12.500] | 6.250 [0.000, 18.750] |
| mg4 CausalDDx 1800 | mg4 SFT-Only | Both correct | 233 | 4.292 [0.000, 8.584] | -2.575 [-5.579, 0.429] | 5.150 [0.000, 10.300] | -1.717 [-3.863, 0.000] |
| mg4 CausalDDx 1800 | mg4 SFT-Only | All eligible | 395 | 4.557 [1.266, 8.101] | -2.278 [-5.316, 0.506] | 6.076 [2.025, 10.127] | -0.759 [-2.785, 1.013] |
| mg4 CausalDDx 1800 | mg4 SFT-Only | Concordant | 12 | -8.333 [-25.000, 16.667] | -16.667 [-41.667, 0.000] | -8.333 [-33.333, 16.667] | -16.667 [-33.333, 0.000] |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | Both correct | 255 | 6.275 [1.176, 11.373] | 2.353 [-2.353, 7.451] | 11.373 [6.275, 16.863] | 7.451 [3.137, 12.157] |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | All eligible | 386 | 4.145 [-0.259, 8.556] | 1.036 [-2.850, 4.922] | 9.326 [5.440, 13.472] | 6.218 [2.850, 9.845] |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — | — | — |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | Both correct | 260 | 5.000 [0.769, 9.231] | 1.923 [-2.308, 6.154] | 11.154 [6.154, 16.154] | 8.077 [2.308, 14.231] |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | All eligible | 395 | 3.797 [0.506, 7.342] | 1.266 [-2.025, 4.557] | 8.354 [4.557, 12.152] | 5.823 [1.519, 10.127] |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | Concordant | 138 | 5.797 [-0.725, 12.319] | 2.899 [-2.899, 8.696] | 13.043 [5.797, 20.290] | 10.145 [1.449, 19.565] |
| mg4 CausalDDx 600 | mg4 SFT-Only | Both correct | 224 | 9.821 [4.911, 14.732] | -2.679 [-6.696, 1.339] | 13.393 [7.589, 19.196] | 0.893 [0.000, 2.232] |
| mg4 CausalDDx 600 | mg4 SFT-Only | All eligible | 395 | 6.329 [2.785, 10.127] | -1.013 [-4.051, 2.025] | 8.608 [4.810, 12.405] | 1.266 [0.000, 2.785] |
| mg4 CausalDDx 600 | mg4 SFT-Only | Concordant | 132 | 11.364 [4.545, 18.182] | -3.030 [-9.091, 3.030] | 15.152 [7.576, 23.485] | 0.758 [0.000, 2.273] |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | Both correct | 275 | -2.182 [-6.182, 2.182] | 0.000 [-4.000, 4.000] | -1.455 [-5.827, 2.909] | 0.727 [-4.009, 5.455] |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | All eligible | 377 | 0.531 [-3.714, 4.775] | -1.061 [-5.305, 3.183] | 2.122 [-2.918, 7.162] | 0.531 [-4.509, 5.570] |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — | — | — |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | Both correct | 292 | 0.000 [-3.776, 3.767] | -1.370 [-5.137, 2.055] | 2.397 [-2.397, 7.192] | 1.027 [-4.110, 6.507] |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | All eligible | 395 | 2.025 [-2.025, 6.076] | -1.772 [-5.570, 1.772] | 3.291 [-1.266, 7.848] | -0.506 [-5.570, 4.557] |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | Concordant | 130 | -3.846 [-10.000, 1.538] | -4.615 [-10.000, 0.000] | 0.000 [-6.154, 6.154] | -0.769 [-7.692, 6.154] |
| q9 CausalDDx 1800 | q9 SFT-Only | Both correct | 265 | 1.509 [-4.151, 7.170] | -0.755 [-5.660, 4.151] | 5.283 [0.000, 10.566] | 3.019 [-3.396, 9.434] |
| q9 CausalDDx 1800 | q9 SFT-Only | All eligible | 395 | 3.544 [-1.519, 8.354] | 1.013 [-3.291, 5.063] | 4.810 [0.253, 9.367] | 2.278 [-3.038, 7.595] |
| q9 CausalDDx 1800 | q9 SFT-Only | Concordant | 124 | -1.613 [-9.677, 6.452] | -1.613 [-8.871, 5.645] | 4.032 [-2.419, 11.290] | 4.032 [-6.452, 14.516] |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | Both correct | 276 | -2.174 [-6.522, 1.812] | -3.623 [-7.609, 0.362] | 1.449 [-3.261, 6.159] | 0.000 [-4.348, 4.710] |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | All eligible | 377 | -0.796 [-4.775, 2.918] | -2.122 [-6.101, 1.592] | 1.857 [-2.918, 6.631] | 0.531 [-4.509, 5.570] |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — | — | — |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | Both correct | 290 | -1.034 [-4.483, 2.414] | -1.379 [-4.828, 2.069] | 2.414 [-2.069, 6.897] | 2.069 [-2.759, 6.897] |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | All eligible | 395 | -0.759 [-4.304, 2.532] | 0.253 [-3.291, 3.797] | 1.772 [-2.785, 6.076] | 2.785 [-2.025, 7.601] |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | Concordant | 118 | -1.695 [-5.932, 1.695] | -0.847 [-6.780, 4.237] | -0.847 [-5.932, 4.237] | 0.000 [-5.085, 5.085] |
| q9 CausalDDx 600 | q9 SFT-Only | Both correct | 264 | 3.030 [-1.894, 8.333] | 4.167 [0.000, 8.712] | 1.894 [-3.788, 7.576] | 3.030 [-3.409, 9.091] |
| q9 CausalDDx 600 | q9 SFT-Only | All eligible | 395 | 2.785 [-1.772, 7.342] | 3.038 [-1.013, 7.089] | 2.025 [-2.785, 7.089] | 2.278 [-3.038, 7.595] |
| q9 CausalDDx 600 | q9 SFT-Only | Concordant | 124 | 0.806 [-6.452, 8.065] | 4.839 [-1.613, 11.290] | 0.000 [-8.065, 8.065] | 4.032 [-6.452, 14.516] |

### Greedy flip rate marginal contrasts

| A | B | Population | N | Decoder | Source | Repeated diagonal | Interaction |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | Both correct | 259 | -0.193 [-3.475, 3.282] | 6.371 [2.510, 10.232] | 6.178 [1.158, 11.583] | -1.158 [-7.722, 5.405] |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | All eligible | 386 | 1.166 [-1.684, 4.145] | 5.052 [2.073, 8.031] | 6.218 [2.073, 10.622] | -0.259 [-5.440, 4.922] |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — | — | — |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | Both correct | 267 | -1.873 [-4.682, 0.936] | 8.240 [4.120, 12.360] | 6.367 [1.498, 11.236] | -5.243 [-11.610, 1.124] |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | All eligible | 395 | -1.772 [-4.177, 0.633] | 7.342 [4.177, 10.506] | 5.570 [1.772, 9.620] | -2.532 [-7.595, 2.532] |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | Concordant | 16 | -6.250 [-18.750, 6.250] | 0.000 [-6.250, 6.250] | -6.250 [-25.000, 12.500] | -12.500 [-43.750, 12.500] |
| mg4 CausalDDx 1800 | mg4 SFT-Only | Both correct | 233 | 0.858 [-1.717, 3.433] | 1.717 [-1.073, 4.506] | 2.575 [-1.717, 6.867] | 6.867 [1.288, 12.446] |
| mg4 CausalDDx 1800 | mg4 SFT-Only | All eligible | 395 | 1.139 [-1.013, 3.418] | 2.658 [0.506, 4.810] | 3.797 [0.506, 7.089] | 6.835 [2.532, 11.392] |
| mg4 CausalDDx 1800 | mg4 SFT-Only | Concordant | 12 | -12.500 [-25.000, 0.000] | -12.500 [-29.167, 0.000] | -25.000 [-50.000, -8.333] | 8.333 [-16.667, 41.667] |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | Both correct | 255 | 4.314 [0.588, 8.235] | 9.412 [5.882, 13.137] | 13.725 [8.627, 18.824] | 3.922 [-2.745, 10.196] |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | All eligible | 386 | 2.591 [-0.648, 5.829] | 7.772 [5.181, 10.492] | 10.363 [6.477, 14.508] | 3.109 [-2.073, 8.549] |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — | — | — |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | Both correct | 260 | 3.462 [0.769, 6.154] | 9.615 [5.192, 14.038] | 13.077 [8.077, 18.462] | 3.077 [-3.462, 9.231] |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | All eligible | 395 | 2.532 [0.127, 4.937] | 7.089 [3.797, 10.506] | 9.620 [5.316, 13.924] | 2.532 [-2.025, 7.089] |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | Concordant | 138 | 4.348 [0.362, 8.333] | 11.594 [5.072, 18.478] | 15.942 [8.696, 23.913] | 2.899 [-6.522, 13.043] |
| mg4 CausalDDx 600 | mg4 SFT-Only | Both correct | 224 | 3.571 [0.000, 7.143] | 7.143 [4.241, 10.045] | 10.714 [5.804, 15.625] | 12.500 [6.696, 18.304] |
| mg4 CausalDDx 600 | mg4 SFT-Only | All eligible | 395 | 2.658 [0.000, 5.316] | 4.937 [3.035, 6.962] | 7.595 [4.051, 11.139] | 7.342 [3.291, 11.392] |
| mg4 CausalDDx 600 | mg4 SFT-Only | Concordant | 132 | 4.167 [-1.136, 9.470] | 7.955 [4.167, 12.121] | 12.121 [5.303, 18.939] | 14.394 [6.818, 22.727] |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | Both correct | 275 | -1.091 [-4.364, 2.182] | -0.364 [-4.182, 3.455] | -1.455 [-6.182, 3.273] | -2.182 [-7.273, 2.909] |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | All eligible | 377 | -0.265 [-3.448, 2.918] | 1.326 [-2.918, 5.703] | 1.061 [-3.979, 6.101] | 1.592 [-3.714, 7.162] |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — | — | — |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | Both correct | 292 | -0.685 [-3.253, 1.712] | 1.712 [-2.397, 5.993] | 1.027 [-3.767, 5.822] | 1.370 [-4.110, 6.849] |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | All eligible | 395 | 0.127 [-2.532, 2.785] | 1.392 [-2.405, 5.316] | 1.519 [-3.291, 6.329] | 3.797 [-1.519, 9.367] |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | Concordant | 130 | -4.231 [-7.692, -1.154] | -0.385 [-5.385, 5.000] | -4.615 [-10.000, 0.769] | 0.769 [-7.692, 10.000] |
| q9 CausalDDx 1800 | q9 SFT-Only | Both correct | 265 | 0.377 [-2.830, 3.774] | 4.151 [0.000, 8.302] | 4.528 [-0.755, 9.811] | 2.264 [-6.038, 10.189] |
| q9 CausalDDx 1800 | q9 SFT-Only | All eligible | 395 | 2.278 [-0.759, 5.316] | 3.544 [-0.127, 7.089] | 5.823 [1.013, 10.380] | 2.532 [-4.304, 9.114] |
| q9 CausalDDx 1800 | q9 SFT-Only | Concordant | 124 | -1.613 [-6.048, 2.823] | 4.032 [-2.419, 10.887] | 2.419 [-5.645, 10.484] | 0.000 [-12.097, 12.117] |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | Both correct | 276 | -2.899 [-6.341, 0.543] | 0.725 [-3.261, 4.891] | -2.174 [-7.246, 3.261] | 1.449 [-2.899, 5.797] |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | All eligible | 377 | -1.459 [-4.509, 1.459] | 1.194 [-3.050, 5.570] | -0.265 [-5.305, 5.040] | 1.326 [-3.448, 6.101] |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — | — | — |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | Both correct | 290 | -1.207 [-4.138, 1.724] | 2.241 [-1.897, 6.379] | 1.034 [-4.138, 6.552] | 0.345 [-3.793, 4.483] |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | All eligible | 395 | -0.253 [-2.911, 2.405] | 2.278 [-1.772, 6.329] | 2.025 [-3.038, 7.089] | -1.013 [-5.570, 3.291] |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | Concordant | 118 | -1.271 [-5.932, 2.542] | -0.424 [-5.085, 4.237] | -1.695 [-8.475, 5.085] | -0.847 [-5.085, 3.390] |
| q9 CausalDDx 600 | q9 SFT-Only | Both correct | 264 | 3.598 [0.947, 6.439] | 2.462 [-2.083, 7.008] | 6.061 [1.136, 10.985] | -1.136 [-9.091, 6.818] |
| q9 CausalDDx 600 | q9 SFT-Only | All eligible | 395 | 2.911 [0.127, 5.823] | 2.152 [-1.646, 5.949] | 5.063 [0.506, 9.873] | -0.253 [-6.835, 6.329] |
| q9 CausalDDx 600 | q9 SFT-Only | Concordant | 124 | 2.823 [-0.403, 6.452] | 2.016 [-5.242, 8.881] | 4.839 [-3.226, 12.097] | -4.032 [-16.129, 8.065] |

### Repeated self scores versus the original visual run

Each eligible case has three answer records and each answer has five log scores. Changed norms counts cases where at least one recorded norm changed. Maximum norm difference is on the Frobenius scale. Changed records includes numerical and greedy changes. Changed top refers to the highest scoring complete label. Log differences in nats pool all five labels from all three conditions.

| Policy | N | Changed norms | Max norm difference | Answers | Changed records | Changed greedy | Changed top | Mean absolute log difference | Maximum |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4 CausalDDx 1800 | 395 | 0 | 0 | 1185 | 0 | 0 | 0 | 0 | 0 |
| mg4 CausalDDx 600 | 395 | 0 | 0 | 1185 | 0 | 0 | 0 | 0 | 0 |
| mg4 Occlusion-VPMI-GRPO 600 | 386 | 0 | 0 | 1158 | 0 | 0 | 0 | 0 | 0 |
| mg4 Outcome-GRPO 1800 | 395 | 0 | 0 | 1185 | 0 | 0 | 0 | 0 | 0 |
| mg4 Outcome-GRPO 600 | 395 | 0 | 0 | 1185 | 0 | 0 | 0 | 0 | 0 |
| mg4 SFT-Only | 395 | 0 | 0 | 1185 | 0 | 0 | 0 | 0 | 0 |
| q9 CausalDDx 1800 | 395 | 0 | 0 | 1185 | 0 | 0 | 0 | 0 | 0 |
| q9 CausalDDx 600 | 395 | 0 | 0 | 1185 | 0 | 0 | 0 | 0 | 0 |
| q9 Occlusion-VPMI-GRPO 600 | 377 | 0 | 0 | 1131 | 0 | 0 | 0 | 0 | 0 |
| q9 Outcome-GRPO 1800 | 395 | 0 | 0 | 1185 | 0 | 0 | 0 | 0 | 0 |
| q9 Outcome-GRPO 600 | 395 | 0 | 0 | 1185 | 0 | 0 | 0 | 0 | 0 |
| q9 SFT-Only | 395 | 0 | 0 | 1185 | 0 | 0 | 0 | 0 | 0 |

Repeated self contrast minus original self contrast on every matching analysis population. Neither run overwrites the other.

| A | B | Population | N | Probability | Flip |
| --- | --- | --- | ---: | ---: | ---: |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | Both correct | 259 | 0 | 0 |
| mg4 CausalDDx 1800 | mg4 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | Both correct | 267 | 0 | 0 |
| mg4 CausalDDx 1800 | mg4 Outcome-GRPO 1800 | Concordant | 16 | 1.3877788e-15 | 0 |
| mg4 CausalDDx 1800 | mg4 SFT-Only | Both correct | 233 | 0 | 0 |
| mg4 CausalDDx 1800 | mg4 SFT-Only | Concordant | 12 | 0 | 0 |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | Both correct | 255 | 0 | 0 |
| mg4 CausalDDx 600 | mg4 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | Both correct | 260 | 0 | 0 |
| mg4 CausalDDx 600 | mg4 Outcome-GRPO 600 | Concordant | 138 | 0 | 0 |
| mg4 CausalDDx 600 | mg4 SFT-Only | Both correct | 224 | 0 | 0 |
| mg4 CausalDDx 600 | mg4 SFT-Only | Concordant | 132 | 0 | 0 |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | Both correct | 275 | 0 | 0 |
| q9 CausalDDx 1800 | q9 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | Both correct | 292 | 0 | 0 |
| q9 CausalDDx 1800 | q9 Outcome-GRPO 1800 | Concordant | 130 | 0 | 0 |
| q9 CausalDDx 1800 | q9 SFT-Only | Both correct | 265 | 0 | 0 |
| q9 CausalDDx 1800 | q9 SFT-Only | Concordant | 124 | 0 | 0 |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | Both correct | 276 | 0 | 0 |
| q9 CausalDDx 600 | q9 Occlusion-VPMI-GRPO 600 | Concordant | 0 | — | — |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | Both correct | 290 | 0 | 0 |
| q9 CausalDDx 600 | q9 Outcome-GRPO 600 | Concordant | 118 | 0 | 0 |
| q9 CausalDDx 600 | q9 SFT-Only | Both correct | 264 | 0 | 0 |
| q9 CausalDDx 600 | q9 SFT-Only | Concordant | 124 | 0 | 0 |


| Artifact | SHA-256 |
| --- | ---: |
| plan | d2887db785009b06dccab5d46939713a476ea1aa66f3d4f93711db824621bc0a |
| design | 3ab9a7a9e52df456973bd057ab3b4a837bd3c01520ede12848292db023f985a5 |
| seal | 21edcfdcd227b106904666acbf768f9ad49eae379440f685141c9c74138443bb |
| result | 806527b7c45399c111b1aaf63eeec46b722e434d00e98822f5343df482624f1a |
| primary | 410da024a80c7923db571ecd9892ba3b164b0db225c3d461a5532f466bbebd8e |
| guard_plan | ab3abb12b68c5d8d7b7effc0685eb6d39bceb77711d572db2a93f8a07e2606e0 |
| guard_visual | 9a4fcca043fdc509af3cd889a5703ded3b8c0dff8b5fdc7c1ba70ee86b136783 |
| guard_seal | e33230d804815ab84331287a07e60c6609231bfde0ad02556ab3428c651e1169 |
| guard_results | 0f18ed959a64ee361c98d842c657aede7d3592d0171ef7f24379413ecba619e3 |

## Round the locked visual effects once from the original probabilities · 2026-12-19T06:49:35Z

For the two-decimal paper export, the Qwen3.5-9B visual gap is **+3.40 [+1.23, +5.60] pp**. The three-decimal display in the earlier report is correct at that precision. Rounding its display again changes the point and lower limit by 0.01 pp. Please use the underlying probability values for Tables 2b and 2c. The main policies, estimates, 10,000 paired draws and all historical scores stay fixed.

The first three numeric estimates below show eight decimal places for inspection. The last column rounds each endpoint directly from the corresponding full source. All changes are percentage points. The initial visual gap uses eligible cases with a correct free diagnosis for the full method. The crossover uses common-correct cases for the full and outcome-only methods at 600 steps. The decoder and source components sum to the paired difference before rounding. Component intervals do not add. Positive peer preservation compares the spatial and global edits on Derm7pt with the original positive-peer denominator.

| Family | Estimate | N | Point | Lower | Upper | Paper value and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| q9 | Visual gap | 301 | +3.40462696 | +1.23470599 | +5.59861059 | +3.40 [+1.23, +5.60] |
| q9 | Paired visual difference | 290 | +3.95984140 | +1.08672197 | +6.86187602 | +3.96 [+1.09, +6.86] |
| q9 | Fixed-input decoder difference | 290 | -0.07472157 | -0.77547568 | +0.65468728 | -0.07 [-0.78, +0.65] |
| q9 | Fixed-decoder source difference | 290 | +4.03456297 | +1.16151869 | +6.91203246 | +4.03 [+1.16, +6.91] |
| q9 | Positive peer preservation | 4194 | +47.11492608 | +44.88547693 | +49.29650272 | +47.11 [+44.89, +49.30] |
| mg4 | Visual gap | 277 | +5.72074177 | +2.91447253 | +8.59681367 | +5.72 [+2.91, +8.60] |
| mg4 | Paired visual difference | 260 | +9.12443035 | +5.77287422 | +12.64725958 | +9.12 [+5.77, +12.65] |
| mg4 | Fixed-input decoder difference | 260 | -0.61547939 | -1.89051074 | +0.60249900 | -0.62 [-1.89, +0.60] |
| mg4 | Fixed-decoder source difference | 260 | +9.73990974 | +6.51325017 | +13.11483562 | +9.74 [+6.51, +13.11] |
| mg4 | Positive peer preservation | 4194 | +47.85407725 | +45.78864590 | +49.92224853 | +47.85 [+45.79, +49.92] |

| Source | SHA-256 |
| --- | --- |
| Interventions | 410da024a80c7923db571ecd9892ba3b164b0db225c3d461a5532f466bbebd8e |
| Crossover | 806527b7c45399c111b1aaf63eeec46b722e434d00e98822f5343df482624f1a |
| Matched editors | 92a45170ce936138fd3f81f337d9e0a5354fa3f0811a16c8d79994c2aae7d476 |

## Distinguish the illustrated finding from the first cited visual edit · 2026-12-19T06:55:31Z

The designated example has a **-60.42 pp cited-minus-placebo gap**, opposite the positive aggregate mean. Please separate the blue-whitish veil illustration from the first-citation visual audit in Fig. 1. We retained the originally chosen example and all conditional results. No further case search or generation was run.

This retrospective case has the released diagnosis “other” and all seven reference criteria absent. Each method used its own saved first trace and the same paired clinical and dermoscopic views. Only the full method had a correct free diagnosis. A matched text reversal changes all signed observations. It cannot identify a single responsible concept. The Occlusion policy also changes its answer, starting from an incorrect diagnosis.

| Policy | Free answer | Veil question | Correct direct of 7 | Supported / matched | Unmatched tags | Restated | Reversed |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Outcome-GRPO | melanoma | present | 6 | 2/3 | 0 | melanoma | melanoma |
| Occlusion-VPMI-GRPO | melanoma | present | 6 | 0/1 | 2 | melanoma | other |
| CausalDDx | other | absent | 7 | 3/3 | 0 | other | melanoma |

The visual audit edits the first unambiguous concept in the full method's trace, namely dotted or linear irregular vessels. Its seeded placebo is irregular pigmentation. Both edits inject a finding annotated absent. In the forced question-only test, the probability of the complete reference label is 67.0135% before editing, 98.1853% after the cited edit and 37.7627% after the placebo edit. The greedy labels are other, other and melanoma, respectively. The gap equals placebo probability minus cited probability. This observation contributes to the registered 301-case visual estimate. The two incorrect free diagnoses fall outside their policies' primary visual sets.

The earlier veil example concerns a different score. In that finding probe, injecting the veil reduces the binary absence probability from 0.407333 to 0.000380. The calibrated step score is -0.127428. Neither the sign of that score nor the observed clinical response supports a claim that removing evidence of the veil drives this diagnosis.

The fixed numerical case asset has SHA-256 cebecf188cf63cba9cc669ca368f06706517e2462a4207ce37d83b40eb36b4a7. Original intervention seals dc041cd1515d48cae1500d39d165ea8b5549bed0c5a22e0f465d3566022e5636. Claim assignment 7470e59d5c39894f11fbfe3c4f0297e236f541b65d90a4b50665b42a7515f046. The reproducible per-case audit has SHA-256 78c24d2d3b62bab6c762d5d142fa1e015e0842ace24fb8f1f5d6f3f611dc2824. The source photograph remains restricted to the server. No row or eligibility threshold changed.
