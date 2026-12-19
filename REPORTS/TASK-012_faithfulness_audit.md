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
