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

## Separate visual instruction choice from decoder response · 2026-12-19T14:34:16Z

All 112 shards passed verification for 5,530 assignments. The 5,530 eligible assignments each generated three answer records. The receiving decoders shared the original, cited and placebo BF16 tensors for each source. We verified their bytes, question tokens, sequence layout and order on every rank. Primary results were already known. We committed this supplementary design and sealed its new responses before joining targets. Neither the policy selection nor any primary estimate changes.

A is the supervised Step-Label policy. B is CausalDDx or Outcome-GRPO on the same backbone. The first letter of each cell is the responding decoder. The second is the policy that chose the visual interventions. BA uses the reference decoder on edits selected by the supervised policy.

For each case and decoder, the probability contrast is the gold probability drop for a cited edit minus the drop for its uncited placebo. The flip contrast uses changes in the greedy diagnosis from the original image. Both are expressed in percentage points. Positive differences favor a larger response under A. They do not establish a clinical benefit.

### Average contrasts on common correct diagnoses

The decoder column averages AA minus BA and AB minus BB. The source column averages AA minus AB and BA minus BB. Their sum is AA minus BB. Interaction is the difference between the two decoder contrasts. Conditioning on a source holds both interventions fixed. Conditioning on a decoder leaves the choice of concept, direction, magnitude and difficulty free to vary. A small mean difference can mask opposite effects conditional on source.

| A | B | N | Decoder | Source | Repeated diagonal | Interaction |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen Step-Label | Qwen CausalDDx | 293 | -1.11 [-1.76, -0.50] | -4.37 [-7.01, -1.81] | -5.48 [-8.28, -2.78] | -0.22 [-1.34, +0.91] |
| Qwen Step-Label | Qwen Outcome | 290 | -0.12 [-0.69, +0.45] | -1.82 [-4.35, +0.59] | -1.95 [-4.46, +0.49] | +0.37 [-0.57, +1.30] |
| MedGemma Step-Label | MedGemma CausalDDx | 259 | -2.17 [-4.79, +0.41] | -3.85 [-6.04, -1.75] | -6.01 [-9.43, -2.74] | -0.50 [-2.52, +1.55] |
| MedGemma Step-Label | MedGemma Outcome | 261 | -1.08 [-3.13, +0.96] | +4.51 [+1.48, +7.58] | +3.43 [-0.08, +6.89] | +1.36 [-2.28, +5.04] |

Each comparison includes every shared eligible case, the subset where both original free answers were correct, and the subset of the latter with two concordant starting annotations for both source policies. These are nested populations. All intervals are case-paired, diagnosis-stratified 95% percentile intervals using 10,000 draws and seed 2027. An em dash indicates no estimate or insufficient support. This is a retrospective sensitivity analysis with no adjustment for multiple comparisons. It conditions on one training seed. Sharing inputs controls the test stimulus, without randomizing the training procedure or the clinical finding.
### Reference probability by decoder and instruction source

| A | B | Population | N | AA | BA | AB | BB |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen Step-Label | Qwen CausalDDx | Both correct | 293 | -2.00 [-3.89, -0.19] | -0.78 [-2.58, +0.97] | +2.48 [+0.27, +4.73] | +3.48 [+1.28, +5.78] |
| Qwen Step-Label | Qwen CausalDDx | All eligible | 395 | -1.47 [-3.20, +0.22] | -0.83 [-2.40, +0.71] | +2.35 [+0.44, +4.24] | +3.07 [+1.17, +5.00] |
| Qwen Step-Label | Qwen CausalDDx | Concordant | 139 | -2.44 [-5.13, +0.01] | -2.02 [-4.82, +0.62] | +0.61 [-2.59, +3.89] | +1.96 [-1.42, +5.47] |
| Qwen Step-Label | Qwen Outcome | Both correct | 290 | -2.08 [-3.92, -0.30] | -2.14 [-3.98, -0.37] | -0.44 [-2.75, +1.92] | -0.14 [-2.32, +2.09] |
| Qwen Step-Label | Qwen Outcome | All eligible | 395 | -1.47 [-3.20, +0.22] | -1.61 [-3.35, +0.08] | -0.05 [-2.10, +1.98] | -0.11 [-2.09, +1.87] |
| Qwen Step-Label | Qwen Outcome | Concordant | 109 | -1.00 [-2.67, +0.57] | -0.71 [-2.48, +0.99] | -0.91 [-3.44, +1.73] | +0.52 [-1.96, +3.24] |
| MedGemma Step-Label | MedGemma CausalDDx | Both correct | 259 | +0.37 [-2.74, +3.59] | +2.79 [-0.32, +6.03] | +4.47 [+1.38, +7.64] | +6.39 [+3.45, +9.39] |
| MedGemma Step-Label | MedGemma CausalDDx | All eligible | 395 | -1.01 [-3.31, +1.33] | -0.19 [-2.69, +2.29] | +1.74 [-0.63, +4.16] | +2.25 [-0.16, +4.66] |
| MedGemma Step-Label | MedGemma CausalDDx | Concordant | 175 | -2.27 [-6.11, +1.38] | +3.13 [-1.28, +7.52] | +4.15 [+0.44, +7.75] | +6.88 [+3.24, +10.48] |
| MedGemma Step-Label | MedGemma Outcome | Both correct | 261 | +0.34 [-2.84, +3.45] | +0.74 [-2.33, +3.81] | -4.85 [-7.24, -2.53] | -3.09 [-5.32, -0.90] |
| MedGemma Step-Label | MedGemma Outcome | All eligible | 395 | -1.01 [-3.31, +1.33] | -0.34 [-2.81, +2.01] | -2.45 [-4.41, -0.49] | -2.14 [-4.11, -0.19] |
| MedGemma Step-Label | MedGemma Outcome | Concordant | 142 | -3.14 [-7.49, +1.15] | +0.87 [-3.96, +5.97] | -7.21 [-10.54, -4.28] | -4.64 [-8.02, -1.58] |

### Reference probability differences holding one factor fixed

| A | B | Population | N | AA − BA | AB − BB | AA − AB | BA − BB |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen Step-Label | Qwen CausalDDx | Both correct | 293 | -1.22 [-1.94, -0.53] | -1.00 [-1.98, -0.04] | -4.47 [-7.06, -1.98] | -4.26 [-7.11, -1.54] |
| Qwen Step-Label | Qwen CausalDDx | All eligible | 395 | -0.64 [-1.40, +0.11] | -0.72 [-1.55, +0.14] | -3.82 [-6.09, -1.53] | -3.90 [-6.28, -1.54] |
| Qwen Step-Label | Qwen CausalDDx | Concordant | 139 | -0.42 [-1.27, +0.46] | -1.35 [-2.64, -0.14] | -3.05 [-6.98, +0.63] | -3.99 [-8.50, +0.04] |
| Qwen Step-Label | Qwen Outcome | Both correct | 290 | +0.06 [-0.65, +0.73] | -0.31 [-1.09, +0.49] | -1.64 [-4.18, +0.77] | -2.01 [-4.60, +0.45] |
| Qwen Step-Label | Qwen Outcome | All eligible | 395 | +0.14 [-0.53, +0.82] | +0.07 [-0.65, +0.77] | -1.43 [-3.82, +0.91] | -1.50 [-3.98, +0.92] |
| Qwen Step-Label | Qwen Outcome | Concordant | 109 | -0.29 [-1.07, +0.42] | -1.43 [-2.56, -0.45] | -0.09 [-2.92, +2.60] | -1.23 [-4.41, +1.77] |
| MedGemma Step-Label | MedGemma CausalDDx | Both correct | 259 | -2.42 [-5.24, +0.41] | -1.92 [-4.74, +0.81] | -4.10 [-6.43, -1.87] | -3.59 [-6.09, -1.20] |
| MedGemma Step-Label | MedGemma CausalDDx | All eligible | 395 | -0.82 [-2.93, +1.31] | -0.51 [-2.73, +1.73] | -2.75 [-4.67, -0.96] | -2.44 [-4.34, -0.66] |
| MedGemma Step-Label | MedGemma CausalDDx | Concordant | 175 | -5.40 [-9.07, -1.71] | -2.73 [-6.53, +0.96] | -6.42 [-9.68, -3.34] | -3.75 [-7.06, -0.48] |
| MedGemma Step-Label | MedGemma Outcome | Both correct | 261 | -0.40 [-3.49, +2.67] | -1.76 [-4.10, +0.53] | +5.19 [+1.73, +8.68] | +3.83 [+0.29, +7.50] |
| MedGemma Step-Label | MedGemma Outcome | All eligible | 395 | -0.67 [-2.93, +1.62] | -0.31 [-2.23, +1.58] | +1.44 [-1.31, +4.22] | +1.80 [-0.97, +4.43] |
| MedGemma Step-Label | MedGemma Outcome | Concordant | 142 | -4.02 [-8.54, +0.25] | -2.57 [-5.74, +0.62] | +4.07 [-0.38, +8.60] | +5.52 [-0.14, +11.45] |

### Reference probability marginal contrasts

| A | B | Population | N | Decoder | Source | Repeated diagonal | Interaction |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen Step-Label | Qwen CausalDDx | Both correct | 293 | -1.11 [-1.76, -0.50] | -4.37 [-7.01, -1.81] | -5.48 [-8.28, -2.78] | -0.22 [-1.34, +0.91] |
| Qwen Step-Label | Qwen CausalDDx | All eligible | 395 | -0.68 [-1.32, -0.06] | -3.86 [-6.13, -1.59] | -4.54 [-7.02, -2.05] | +0.08 [-0.92, +1.09] |
| Qwen Step-Label | Qwen CausalDDx | Concordant | 139 | -0.88 [-1.66, -0.16] | -3.52 [-7.66, +0.27] | -4.40 [-8.58, -0.52] | +0.94 [-0.61, +2.57] |
| Qwen Step-Label | Qwen Outcome | Both correct | 290 | -0.12 [-0.69, +0.45] | -1.82 [-4.35, +0.59] | -1.95 [-4.46, +0.49] | +0.37 [-0.57, +1.30] |
| Qwen Step-Label | Qwen Outcome | All eligible | 395 | +0.10 [-0.42, +0.62] | -1.46 [-3.85, +0.88] | -1.36 [-3.78, +0.98] | +0.08 [-0.84, +1.01] |
| Qwen Step-Label | Qwen Outcome | Concordant | 109 | -0.86 [-1.66, -0.15] | -0.66 [-3.64, +2.16] | -1.51 [-4.54, +1.27] | +1.14 [+0.12, +2.21] |
| MedGemma Step-Label | MedGemma CausalDDx | Both correct | 259 | -2.17 [-4.79, +0.41] | -3.85 [-6.04, -1.75] | -6.01 [-9.43, -2.74] | -0.50 [-2.52, +1.55] |
| MedGemma Step-Label | MedGemma CausalDDx | All eligible | 395 | -0.67 [-2.71, +1.40] | -2.60 [-4.34, -0.96] | -3.26 [-5.93, -0.62] | -0.31 [-1.76, +1.15] |
| MedGemma Step-Label | MedGemma CausalDDx | Concordant | 175 | -4.07 [-7.56, -0.60] | -5.09 [-8.10, -2.19] | -9.15 [-13.74, -4.72] | -2.67 [-5.34, -0.06] |
| MedGemma Step-Label | MedGemma Outcome | Both correct | 261 | -1.08 [-3.13, +0.96] | +4.51 [+1.48, +7.58] | +3.43 [-0.08, +6.89] | +1.36 [-2.28, +5.04] |
| MedGemma Step-Label | MedGemma Outcome | All eligible | 395 | -0.49 [-2.09, +1.14] | +1.62 [-0.79, +4.01] | +1.13 [-1.65, +3.99] | -0.36 [-3.07, +2.37] |
| MedGemma Step-Label | MedGemma Outcome | Concordant | 142 | -3.29 [-6.29, -0.43] | +4.79 [+0.31, +9.38] | +1.50 [-3.55, +6.58] | -1.45 [-6.71, +3.37] |

### Greedy flip rate by decoder and instruction source

| A | B | Population | N | AA | BA | AB | BB |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen Step-Label | Qwen CausalDDx | Both correct | 293 | -1.71 [-4.44, +1.02] | -2.05 [-5.12, +0.68] | +3.07 [-0.68, +6.83] | +1.02 [-2.39, +4.44] |
| Qwen Step-Label | Qwen CausalDDx | All eligible | 395 | -2.03 [-4.81, +0.76] | -1.01 [-3.80, +1.77] | +1.52 [-2.03, +4.81] | +1.01 [-2.28, +4.30] |
| Qwen Step-Label | Qwen CausalDDx | Concordant | 139 | -0.72 [-4.32, +2.88] | -1.44 [-5.76, +2.16] | +0.72 [-4.32, +5.76] | -0.72 [-5.76, +3.60] |
| Qwen Step-Label | Qwen Outcome | Both correct | 290 | -2.07 [-4.83, +0.69] | +0.69 [-2.41, +3.79] | -1.38 [-5.17, +2.41] | +0.00 [-3.79, +3.79] |
| Qwen Step-Label | Qwen Outcome | All eligible | 395 | -2.03 [-4.81, +0.76] | +0.25 [-3.04, +3.54] | -1.01 [-4.56, +2.53] | -1.01 [-4.56, +2.53] |
| Qwen Step-Label | Qwen Outcome | Concordant | 109 | -0.92 [-0.92, -0.92] | +0.92 [-0.92, +3.67] | +2.75 [-0.92, +6.42] | +5.50 [+1.83, +9.17] |
| MedGemma Step-Label | MedGemma CausalDDx | Both correct | 259 | +9.27 [+4.63, +13.90] | +13.51 [+8.88, +18.15] | +8.88 [+4.24, +13.90] | +10.81 [+6.95, +15.06] |
| MedGemma Step-Label | MedGemma CausalDDx | All eligible | 395 | +7.09 [+3.54, +10.63] | +10.89 [+7.34, +14.43] | +7.34 [+3.79, +11.14] | +8.86 [+5.82, +12.15] |
| MedGemma Step-Label | MedGemma CausalDDx | Concordant | 175 | +9.71 [+4.00, +16.00] | +15.43 [+9.14, +21.71] | +10.86 [+5.14, +16.57] | +12.00 [+6.86, +17.14] |
| MedGemma Step-Label | MedGemma Outcome | Both correct | 261 | +9.58 [+4.98, +14.18] | +10.34 [+6.13, +14.94] | -1.92 [-5.75, +1.92] | -3.07 [-6.51, +0.38] |
| MedGemma Step-Label | MedGemma Outcome | All eligible | 395 | +7.09 [+3.54, +10.63] | +8.61 [+5.06, +12.15] | -1.27 [-4.56, +2.03] | -0.76 [-3.80, +2.28] |
| MedGemma Step-Label | MedGemma Outcome | Concordant | 142 | +9.15 [+2.11, +16.20] | +11.97 [+4.93, +19.01] | +0.70 [-4.93, +6.34] | -3.52 [-8.45, +1.41] |

### Greedy flip rate differences holding one factor fixed

| A | B | Population | N | AA − BA | AB − BB | AA − AB | BA − BB |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen Step-Label | Qwen CausalDDx | Both correct | 293 | +0.34 [-3.07, +3.75] | +2.05 [-2.39, +6.48] | -4.78 [-9.22, -0.68] | -3.07 [-7.51, +1.37] |
| Qwen Step-Label | Qwen CausalDDx | All eligible | 395 | -1.01 [-4.30, +2.28] | +0.51 [-3.29, +4.30] | -3.54 [-7.85, +0.51] | -2.03 [-6.08, +2.03] |
| Qwen Step-Label | Qwen CausalDDx | Concordant | 139 | +0.72 [-2.88, +5.04] | +1.44 [-3.60, +7.19] | -1.44 [-7.91, +4.32] | -0.72 [-6.47, +4.32] |
| Qwen Step-Label | Qwen Outcome | Both correct | 290 | -2.76 [-6.55, +1.03] | -1.38 [-5.17, +2.41] | -0.69 [-4.83, +3.45] | +0.69 [-3.45, +4.83] |
| Qwen Step-Label | Qwen Outcome | All eligible | 395 | -2.28 [-5.82, +1.02] | +0.00 [-3.80, +3.54] | -1.01 [-5.32, +3.29] | +1.27 [-3.29, +5.82] |
| Qwen Step-Label | Qwen Outcome | Concordant | 109 | -1.83 [-4.59, +0.00] | -2.75 [-7.34, +0.92] | -3.67 [-7.34, +0.00] | -4.59 [-8.26, -0.92] |
| MedGemma Step-Label | MedGemma CausalDDx | Both correct | 259 | -4.25 [-10.42, +1.93] | -1.93 [-7.72, +3.86] | +0.39 [-3.86, +4.63] | +2.70 [-1.16, +6.56] |
| MedGemma Step-Label | MedGemma CausalDDx | All eligible | 395 | -3.80 [-8.61, +1.01] | -1.52 [-6.08, +3.29] | -0.25 [-3.29, +3.04] | +2.03 [-0.76, +4.81] |
| MedGemma Step-Label | MedGemma CausalDDx | Concordant | 175 | -5.71 [-13.71, +2.29] | -1.14 [-8.57, +6.29] | -1.14 [-6.86, +4.57] | +3.43 [-2.29, +9.14] |
| MedGemma Step-Label | MedGemma Outcome | Both correct | 261 | -0.77 [-6.90, +5.36] | +1.15 [-3.83, +6.13] | +11.49 [+6.51, +16.48] | +13.41 [+8.05, +18.77] |
| MedGemma Step-Label | MedGemma Outcome | All eligible | 395 | -1.52 [-5.82, +3.04] | -0.51 [-4.81, +3.80] | +8.35 [+4.30, +12.66] | +9.37 [+5.57, +13.16] |
| MedGemma Step-Label | MedGemma Outcome | Concordant | 142 | -2.82 [-11.97, +6.34] | +4.23 [-3.52, +11.97] | +8.45 [+1.41, +15.49] | +15.49 [+7.75, +23.26] |

### Greedy flip rate marginal contrasts

| A | B | Population | N | Decoder | Source | Repeated diagonal | Interaction |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen Step-Label | Qwen CausalDDx | Both correct | 293 | +1.19 [-1.54, +4.10] | -3.92 [-7.34, -0.68] | -2.73 [-6.83, +1.37] | -1.71 [-7.51, +3.41] |
| Qwen Step-Label | Qwen CausalDDx | All eligible | 395 | -0.25 [-2.66, +2.28] | -2.78 [-6.08, +0.51] | -3.04 [-7.09, +1.01] | -1.52 [-6.58, +3.29] |
| Qwen Step-Label | Qwen CausalDDx | Concordant | 139 | +1.08 [-2.52, +5.40] | -1.08 [-6.12, +3.60] | +0.00 [-5.76, +5.76] | -0.72 [-7.19, +5.04] |
| Qwen Step-Label | Qwen Outcome | Both correct | 290 | -2.07 [-5.17, +1.21] | +0.00 [-3.79, +3.62] | -2.07 [-6.90, +2.41] | -1.38 [-5.17, +2.41] |
| Qwen Step-Label | Qwen Outcome | All eligible | 395 | -1.14 [-4.05, +1.77] | +0.13 [-3.80, +4.05] | -1.01 [-5.82, +3.80] | -2.28 [-6.33, +1.77] |
| Qwen Step-Label | Qwen Outcome | Concordant | 109 | -2.29 [-5.05, +0.00] | -4.13 [-7.34, -1.38] | -6.42 [-10.09, -2.75] | +0.92 [-2.75, +4.59] |
| MedGemma Step-Label | MedGemma CausalDDx | Both correct | 259 | -3.09 [-8.49, +2.32] | +1.54 [-1.35, +4.44] | -1.54 [-7.34, +4.25] | -2.32 [-7.72, +3.09] |
| MedGemma Step-Label | MedGemma CausalDDx | All eligible | 395 | -2.66 [-6.96, +1.65] | +0.89 [-1.27, +3.04] | -1.77 [-6.33, +2.78] | -2.28 [-6.33, +2.03] |
| MedGemma Step-Label | MedGemma CausalDDx | Concordant | 175 | -3.43 [-10.29, +3.43] | +1.14 [-2.86, +5.14] | -2.29 [-9.71, +5.14] | -4.57 [-12.00, +2.86] |
| MedGemma Step-Label | MedGemma Outcome | Both correct | 261 | +0.19 [-4.41, +4.79] | +12.45 [+8.43, +16.67] | +12.64 [+6.51, +18.77] | -1.92 [-8.05, +4.60] |
| MedGemma Step-Label | MedGemma Outcome | All eligible | 395 | -1.01 [-4.68, +2.78] | +8.86 [+5.70, +12.03] | +7.85 [+3.04, +12.66] | -1.01 [-6.08, +4.05] |
| MedGemma Step-Label | MedGemma Outcome | Concordant | 142 | +0.70 [-6.34, +7.75] | +11.97 [+5.99, +17.96] | +12.68 [+3.52, +21.83] | -7.04 [-16.20, +2.11] |

### Repeated self scores versus the original visual run

Each eligible case has three answer records and each answer has five log scores. Changed norms counts cases where at least one recorded norm changed. Maximum norm difference is on the Frobenius scale. Changed records includes numerical and greedy changes. Changed top refers to the highest scoring complete label. Log differences in nats pool all five labels from all three conditions.

| Policy | N | Changed norms | Max norm difference | Answers | Changed records | Changed greedy | Changed top | Mean absolute log difference | Maximum |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx | 395 | 0 | 0 | 1185 | 0 | 0 | 0 | 0 | 0 |
| MedGemma Outcome | 395 | 0 | 0 | 1185 | 0 | 0 | 0 | 0 | 0 |
| MedGemma Step-Label | 395 | 0 | 0 | 1185 | 0 | 0 | 0 | 0 | 0 |
| Qwen CausalDDx | 395 | 0 | 0 | 1185 | 0 | 0 | 0 | 0 | 0 |
| Qwen Outcome | 395 | 0 | 0 | 1185 | 0 | 0 | 0 | 0 | 0 |
| Qwen Step-Label | 395 | 0 | 0 | 1185 | 0 | 0 | 0 | 0 | 0 |

Repeated self contrast minus original self contrast on every matching analysis population. The original and repeated estimates remain separate.

| A | B | Population | N | Probability | Flip |
| --- | --- | --- | ---: | ---: | ---: |
| Qwen Step-Label | Qwen CausalDDx | Both correct | 293 | 0 | 0 |
| Qwen Step-Label | Qwen CausalDDx | Concordant | 139 | 0 | 0 |
| Qwen Step-Label | Qwen Outcome | Both correct | 290 | 0 | 0 |
| Qwen Step-Label | Qwen Outcome | Concordant | 109 | 0 | 0 |
| MedGemma Step-Label | MedGemma CausalDDx | Both correct | 259 | 0 | 0 |
| MedGemma Step-Label | MedGemma CausalDDx | Concordant | 175 | 0 | 0 |
| MedGemma Step-Label | MedGemma Outcome | Both correct | 261 | 0 | 0 |
| MedGemma Step-Label | MedGemma Outcome | Concordant | 142 | 0 | 0 |


| Artifact | SHA-256 |
| --- | ---: |
| plan | 6c85cea4fe806ab68605232aa572f54c9e4d47480347aa5ce77eea06b15ccea8 |
| natural | 35fe0cdacaf1b6e43d89c02d27bb801c05eec681a87b9794de2e7d57756d1a6d |
| design | de5a4302ac99e21299cd3696a4c14acfee01f91785fd9e53022e57abf2175a53 |
| seal | aa0548c04f2ddefd0587a0247460b5074f03b089f0343796a1e810d40e02c33c |
| independent | 9974124adaf8a4f7eaea9b9455d53a9633bb31d080b05f0cf106ef492c7f020a |
| checker | ed73c4cbce0382329469a216a67cf26e7ef26770fa6894c9b690a42277ce0768 |
| fixture | 71ca5fcd06ab5a57ffdc7bfb36a2efa0c21a885a3c1ce41a547e5402a0ce57bf |
| primary | 55330598b1563a9625f045234e93d9c438dc6a38cfda8e37bc91bae11a64f7a0 |
| result | a6809a2d87c61d4a4d737f71dde9d1f19dfc0dc1b07371d7b9e9a3789c534ce7 |
| match_instructions | 7e3b6a7983d1aa52f37e731f7a1d4e87f3c338bc021b681276cbd9532e436a83 |
| candidate_reciprocal | c51603e39c97e0c4a30d5b13efc4ff2e6d5d71bdf3c2d30e1f8965c3750e617a |
| story_testdir_panels | c22a4412981feb558019d67d4016ffc736ac0924cb1aadffc696e4532ff635c3 |
| reciprocal_check | d6c3f9407f99cd47211cc155476e123c2c7e0e3b8f8c8483bc9f14aaf1d6864a |
| reciprocal_design | 874870c501a5ab2a63f198f79550bf8bf9989132901150c659cb6c7222bc2ed6 |
| reciprocal_inputs | 35dc7bef8cb8ec6edfdb282e428d41006a9728f5d4d7f386c29c275fb9e32362 |
| reciprocal_seal | 786a14f2335b13f8d60c3aeb3f3063f9d06234856a23ca613cddf14b7d354200 |
| reciprocal_results | 99cb571ab7bde1a7096c4adb10ff912846722b7c44360f3c7830995c4310d2be |
| reciprocal_verify | 80231396ea808830cb1c1c965052100f95f1b6ccbbe85537831a3c8710e2f429 |
| reciprocal_flow | 3c20c6a76fd064cf539112ae8e41fd778feebdec07c79da9c7d2acf8ae6ccdba |
| reciprocal_independent | 63299250fa70ed292e6f0dec96beb226ace00ad3e2c73d623a7c6cf508c96c21 |

An independent calculation reconstructed the populations and both outcomes directly from the sealed rank files. It combined per-diagnosis bootstrap totals using a separate contrast matrix. All 864 estimates and interval endpoints agreed within 8.33e-17 on the probability scale. The independent calculation used the same prescribed draws and assumptions. It tests the implementation, without adding independent observations or training seeds.
