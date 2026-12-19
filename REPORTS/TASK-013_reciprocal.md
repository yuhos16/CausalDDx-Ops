# TASK-013 · Measure overlap in the chosen edits and register a reciprocal visual comparison

## Measure overlap in the chosen edits and register a reciprocal visual comparison · 2026-12-19T12:46:58Z

The supervised and visual policies rarely issued the same intervention. A comparison on common correct diagnoses can therefore reflect both the evidence selected and the response to that evidence. We have seen all primary clinical and mechanistic results, including the direction of the gaps. This is a retrospective control. Its results do not participate in method choice.

We will replay each of the four frozen supervised comparisons. A is Step-Label-GRPO and B is CausalDDx or Outcome-GRPO on the same backbone. Use the six original 600-update adapters, their original free answers and the original signed cited and placebo edits. Do not resample, change prompts or select cases by intervention success. Score every eligible input, including original diagnostic errors. Keep shared self cells only once. This gives 14 cells across the two families with 395 cases per cell, or 5,530 slots with eight shards each. All patient-level inputs and outputs stay on the server.

For each source, form the visual inputs once per batch with the locked editor. Hold the original question, image layout, order, batching and empty explanation prefix fixed across recipients. Hash the actual original, cited and placebo BF16 tensors, layout and question before and after every adapter. Reject unequal commitments. Repeat every source on its own decoder and report any changes from the archived measurements. Seal all self and transferred responses before scoring with either the reference diagnoses or the checklist annotations.

Measure the cited-minus-placebo gold probability drop and greedy answer flip gap under each decoder and source. Use the original common-correct population for the main contrast. Also report the entire shared eligible population and the subset of common-correct cases where both edits in each source agree with the starting annotations. Within each population retain all four cells on the same cases. Use the original diagnosis-stratified paired bootstrap with 10,000 draws and seed 2027. Intervals are pointwise. Report every comparison and population.

For A minus B, average the two differences between decoders holding each source fixed. Separately average the two differences between sources holding each decoder fixed. The two averages sum to the repeated diagonal difference. Report their interaction and both conditional contrasts along with the archived gap. Use the same computation as in the earlier [reciprocal audit](TASK-012_faithfulness_audit.md). These are conditional descriptions of the frozen edits and decoders. They cannot establish a unique mediation pathway or the validity of an individual feature intervention.

The original endpoints, score rules and supplied cases remain unchanged. The added inference is an eight-card diagnostic with its own guard and an explicit entry in the combined compute audit. It produces no new clinical leaderboard rows.

Reciprocal protocol SHA-256 6c85cea4fe806ab68605232aa572f54c9e4d47480347aa5ce77eea06b15ccea8.

### Natural overlap before transfer

In each row, N counts cases. Cited, placebo and direction count exact agreements for each choice individually. The fifth numeric column requires the cited concept and direction both to agree. All three requires the same signed pair. The final count also checks equality of the two recorded edit norms. The new replay checks the underlying tensor bytes.

| A | B | Population | N | Cited | Placebo | Direction | Cited and direction | All three | Both norms equal as well |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_steplabel_acl_v4 | q9_cvc_acl_v4 | available | 395 | 0 | 254 | 270 | 0 | 0 | 0 |
| q9_steplabel_acl_v4 | q9_cvc_acl_v4 | correct | 293 | 0 | 187 | 202 | 0 | 0 | 0 |
| q9_steplabel_acl_v4 | q9_cvc_acl_v4 | concordant | 139 | 0 | 85 | 139 | 0 | 0 | 0 |
| q9_steplabel_acl_v4 | q9_outcome_acl_v2 | available | 395 | 7 | 197 | 239 | 5 | 1 | 1 |
| q9_steplabel_acl_v4 | q9_outcome_acl_v2 | correct | 290 | 4 | 145 | 178 | 3 | 1 | 1 |
| q9_steplabel_acl_v4 | q9_outcome_acl_v2 | concordant | 109 | 1 | 56 | 109 | 1 | 1 | 1 |
| mg4_steplabel_acl_v4 | mg4_cvc_acl_v4 | available | 395 | 251 | 274 | 392 | 249 | 150 | 150 |
| mg4_steplabel_acl_v4 | mg4_cvc_acl_v4 | correct | 259 | 150 | 175 | 256 | 148 | 82 | 82 |
| mg4_steplabel_acl_v4 | mg4_cvc_acl_v4 | concordant | 175 | 90 | 127 | 175 | 90 | 53 | 53 |
| mg4_steplabel_acl_v4 | mg4_outcome_acl_v2 | available | 395 | 93 | 216 | 328 | 93 | 51 | 51 |
| mg4_steplabel_acl_v4 | mg4_outcome_acl_v2 | correct | 261 | 44 | 136 | 220 | 44 | 25 | 25 |
| mg4_steplabel_acl_v4 | mg4_outcome_acl_v2 | concordant | 142 | 27 | 81 | 142 | 27 | 19 | 19 |

The Qwen supervised and full policies had no identical cited concept among their 293 common correct answers. The MedGemma policies shared all three choices on 82 of 259 cases. This selection difference motivated the control. All primary results retain their own populations.

Overlap receipt 35fe0cdacaf1b6e43d89c02d27bb801c05eec681a87b9794de2e7d57756d1a6d. Primary summary 55330598b1563a9625f045234e93d9c438dc6a38cfda8e37bc91bae11a64f7a0. Source 939a26f3944f5128ed4d64b2ae18309d7973a2ec. The preflight used disposable test inputs to verify all 112 file commitments, the two-way layout and rejection of a changed tensor fingerprint. No test calculation is included as evidence.

## Lock all six sources and fourteen visual cells · 2026-12-19T12:47:24Z

Each source supplies its own decoder and the decoder of each compared policy. For each family the supervised decoder receives three sources, the full and outcome-only decoders two each. All eight workers will verify the assignment and preserve the individual edits. The current training and its clinical evaluation finish first.

Assignment SHA-256 de5a4302ac99e21299cd3696a4c14acfee01f91785fd9e53022e57abf2175a53. Guard SHA-256 874870c501a5ab2a63f198f79550bf8bf9989132901150c659cb6c7222bc2ed6.

## Run the registered intervention transfer · 2026-12-19T14:26:55Z

Eight ranks started at 2026-12-19T14:26:53.289228+00:00. No target join is permitted until the transfer outputs are sealed.

## Seal every receiving decoder before the target join · 2026-12-19T14:33:30Z

All 112 rank files were present and canonical. They contain 5,530 eligible cases among 5,530 assigned slots. The same source inputs had matching SHA-256 digests across recipients and before and after use. The next stage will join the original reference labels for scoring.

Assignment de5a4302ac99e21299cd3696a4c14acfee01f91785fd9e53022e57abf2175a53. Matrix aa0548c04f2ddefd0587a0247460b5074f03b089f0343796a1e810d40e02c33c. Inference guard 35dc7bef8cb8ec6edfdb282e428d41006a9728f5d4d7f386c29c275fb9e32362. Seal guard 786a14f2335b13f8d60c3aeb3f3063f9d06234856a23ca613cddf14b7d354200.
