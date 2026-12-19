# TASK-011 · Register prior scoring, label boundaries and paired sampling controls

## Register prior scoring, label boundaries and paired sampling controls · 2026-12-19T00:38:44Z

We will generate hypothesis traces for 3 frozen policy budgets. The matched Outcome control uses exactly the same update count. Training, stopping steps and inference settings remain fixed. The full plan SHA-256 is 94367b33bc05e6e8fd04904240930cd5866393faf35e8e02b87c51ca49a6cb4e and the clinical budget selection SHA-256 is 073020f9d1a6f923f71506fb399f10a708add8b3445b73b9cc8270ed90438527.

| Family | Updates | Development cases | Derm7pt candidates per case | MedThinkVQA candidates per case |
| --- | ---: | ---: | ---: | ---: |
| q9 | 600 | 573 | 3 | 4 |
| mg4 | 600 | 573 | 3 | 4 |
| mg4 | 1200 | 573 | 3 | 4 |

### Candidate generation and score

1. Teacher-force only the canonical label tokens following the opening answer tag, with the unaltered question and all views. Normalize the joint token probabilities over the five legal answers. Rank before generating evidence. Multi-token labels can be less likely than short labels. Ties follow label order in the prompt. On the two binary development domains both candidates enter.
2. For each candidate ask the policy to examine supporting and refuting visible signs and give its own answer. Generate one structured response per candidate at temperature 0.8 and top p 1, with a separate seed derived from case, hypothesis and seed 2027. The branch may reject the hypothesis. Store its free answer separately.
3. Use the first aligned mention of a concept once. Balance over represented polarities for the frozen calibrated visual score. The active policy measures the nonnegative drop in the original direct probability of the proposed label, averaged over edits. We score on the original question. Neither the branch instruction nor its generated prose enters that direct answer probe. The score is the normalized log prior plus the two weighted terms. Empty evidence contributes zero to both. Repeated names earn no additional term. Only the explicit two-coefficient rule ranks candidates. We record invalid and dissenting branch answers even when a candidate is selected.
4. Independently for each policy, maximize mean domain accuracy over the Cartesian product of 0, 0.5, 1, 2 and 4 for the two coefficients. Break development ties by smaller sum and then smaller flip coefficient. An inference tie returns the higher prior or, for equal priors, the earlier label. The original 697 development cases include 124 excluded by the recorded image screen. All new fits use 181 Derm7pt, 301 SkinCon and 91 IU-Xray cases. There are no MedThinkVQA calibration labels. Freeze every fit before any new test-time inference for this comparison.

### Development sensitivity

After freezing coefficients we will resample cases separately in each of the three admitted development domains. The 10,000 paired draws use seed 2027. We will report how often each pair wins after the registered tie rule, how often first place is tied and how many distinct prediction vectors the grid produces. For each resampled choice we will compare mean domain accuracy with the unweighted prior on the draw and on its omitted development cases. This diagnostic cannot change the production coefficients. The omitted cases belong to the existing development set.

### Blind sampling controls

We compare nested draws 1, 2, 4, 8 and 16 at temperature 0.8 with top p 1 and temperature 1.1 with top p 0.95. Both Outcome and CausalDDx use both temperatures. Match seeds across temperatures and controls. The first valid draw breaks a majority tie. All-invalid sets remain wrong. The weighted vote uses the original dev-calibrated coefficients without refitting. The original 600-update, temperature 0.8 traces are reused with their historical full job charges. These historical weights were fitted on the original development set. The new branch selection uses the screened subset.

| Family | Visual weight | Negative margin weight | Flip weight | Original fit SHA-256 |
| --- | ---: | ---: | ---: | ---: |
| q9 | 4.0 | 0.25 | 4.0 | b8d03b301ee6caa3f8b83677c4337912997541fe037711557dce72b528eaf8f1 |
| mg4 | 0.5 | 0.25 | 0.5 | 7cfbfa2f8db6a99cb3f9fa649f849219f61bc0528ae33162a9a4f8f41eb7dcbb |

### When the verifier can change an answer

For the two 16-draw blind comparisons and the differential rule, we will count baseline errors for which the reference answer never appeared, appeared but could not win under the frozen coefficients, remained possible and was missed, or was recovered. We will compute answer sets without labels and join the sealed results to targets only in the scoring pass. The coefficients, ordered candidates, evidence availability and repetition counts are fixed.

We bound an observed balanced visual score by ±1. The negative margin feature and probability drop lie in [0, 1]. For a differential branch we tighten the latter ceiling to the mean unedited probability from the actual paired probes. Empty evidence contributes zero. Each blind draw keeps its duplicate penalty. Sum lower and upper masses across valid draws of each answer. For each answer independently, give it its upper score and all rivals their lower scores, preserving the original tie order. Failure even in this favorable configuration rules out a win. This is an upper bound on which answers might be selected. The scores cannot generally vary independently. The calculation never reranks actual predictions for evaluation or chooses a new weight.

### Analysis and costs

Each blind sampling batch submits four cases with sixteen draws each. Conditional batches submit up to 21 Derm7pt cases with three branches or 16 MedThinkVQA cases with four branches, giving comparable concurrency of 63 or 64 answers. Mixed development batches use at most 21 cases. Each case and branch keeps its registered seed. Verification uses four cases at a time for both methods. Complete batches are committed to each rank file by atomic replacement, with all prior bytes preserved. A restarted shard must keep the same case boundaries.

Rerun one structured greedy answer in an independent two-task job to obtain its exact allocation. Report agreement with the original clinical first answer. For each outcome, retain all 395 Derm7pt and 720 MedThinkVQA questions. Use 10,000 paired case draws stratified by the correct diagnosis or option letter for all curves and contrasts. Report MedThinkVQA balanced accuracy and macro F1 over answer letters, with no melanoma endpoint. Disagreement means at least two distinct valid free answers on the same case. The intentionally different shortlisted labels do not count. Also report answer changes, rescue and harm relative to identified comparators.

Before appending inference rows, run a separate CPU calculation from sealed inputs. Reuse the registered data readers, answer parser and resampling stream. Independently reconstruct all nested decisions, ordered shortlists, dissent flags and the 33 rules per panel. Check the points with scikit-learn and recompute all 50 paired comparisons per panel from sampled class contingency tables. The agreement tolerance on unrounded rates and intervals is 2e-12.

Time each component under its own eight-card guard. Include model loading, all original images, generation and verification when applicable. The ratio compares both test panels together. Report separate development time and the cost of obtaining all 16 draws. A prefix of 16 has no independent measured cost. Historical clinical endpoints and paired analyses have already been reported. The comparison is prospective with respect to new inference and cannot be called an unseen benchmark.

## Seal all screened development branches before fitting · 2026-12-19T00:54:40Z

Verified the metadata, ordered identities, free assessments and intervention pairs across every rank for 3 policies. The aggregate SHA-256 is 9bd2c486e18a9322346f6139194390dc76fbe579e9de88c8bb6c14c36fa36516. The blind draw counts include both methods. They exclude reused historical draws. The branch counts cover all candidates even if the final assessment rejected the candidate.

| Family | Updates | Branches | New high-temperature draws | New standard draws | Greedy | Jobs |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | 600 | 1327 | 0 | 0 | 0 | 3 |
| mg4 | 600 | 1327 | 0 | 0 | 0 | 3 |
| mg4 | 1200 | 1327 | 0 | 0 | 0 | 3 |

## Freeze screened development weights for every inference budget · 2026-12-19T00:54:53Z

The fit is frozen for every policy before differential test generation. All candidates and both score components came from the screened development shard receipt 9bd2c486e18a9322346f6139194390dc76fbe579e9de88c8bb6c14c36fa36516. The complete parameter SHA-256 is dc617027dc94a886d7f3a4bde159bf62983c87270112e4574c93bf8a41174c58.

| Family | Updates | Rule | Visual | Flip | Derm7pt / 181 | SkinCon / 301 | IU-Xray / 91 | Mean domain Acc % |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | 600 | prior | 0.0 | 0.0 | 124 | 268 | 89 | 85.116 |
| q9 | 600 | selected | 1.0 | 4.0 | 124 | 273 | 89 | 85.669 |
| mg4 | 600 | prior | 0.0 | 0.0 | 87 | 272 | 88 | 78.378 |
| mg4 | 600 | selected | 0.0 | 0.0 | 87 | 272 | 88 | 78.378 |
| mg4 | 1200 | prior | 0.0 | 0.0 | 84 | 267 | 88 | 77.272 |
| mg4 | 1200 | selected | 1.0 | 1.0 | 86 | 268 | 88 | 77.751 |

These are in-sample selection values. A zero coefficient is retained if selected. All 25 candidates, including the prior-only rule, remain available for independent replay. Evidence quality, branch diversity and inference cost are reported separately from accuracy.

## Assess how often development resampling recovers each coefficient pair · 2026-12-19T00:55:14Z

Across policies, 21.01% to 55.87% of the 10,000 paired development resamples recovered the original choice after applying its tie rule. Every production decision was already frozen. The full diagnostic SHA-256 is 4252028e69c1041f55f1dcb2f2c130ed34b09cb1bcee3d71fec71ecd1dc27242.

The resampling unit is the case. We drew the same number of cases as in each domain, with replacement, separately for all three domains. The seed is 2027. We paired the alternatives on identical cases and kept all checklist items together. There are 840 distinct image paths among all 573 admitted cases. Within five Derm7pt cases two view references share one path. No path occurs in more than one case. We retained the original view inputs. Path uniqueness alone cannot rule out near duplicates.

For each draw, we applied the fixed rule for mean domain accuracy. Gains are relative to the prior alone, in percentage points. The in-draw column averages the gain of each resampled winner on its own draw. The omitted column measures the same decision on the development cases absent from that draw. The last two columns count positive and negative omitted differences. First-place ties include any draws with more than one maximizer, before applying the tie rule. The omitted cases come from the same development set. These diagnostics cannot establish an independent validation or test gain.

| Policy | Original choice | Same choice | Tied first | In-draw pp | Omitted pp | Above | Below |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_1200 | 1, 1 | 2101 | 8785 | +0.654 | +0.045 | 2612 | 1706 |
| mg4_600 | 0, 0 | 5587 | 5956 | +0.155 | -0.320 | 47 | 3874 |
| q9_600 | 1, 4 | 2421 | 7134 | +0.702 | +0.049 | 4754 | 3342 |

Both choice columns use visual weight followed by flip weight. Different pairs can predict exactly the same answers. The last column counts wins by any pair reproducing the original choice on all 573 questions.

| Policy | Unique prediction vectors out of 25 | Same coefficients | Same predictions |
| --- | ---: | ---: | ---: |
| mg4_1200 | 14 | 2101 | 2101 |
| mg4_600 | 16 | 5587 | 5587 |
| q9_600 | 17 | 2421 | 2421 |

The following paired percentile ranges compare each fixed alternative with the reference. Win counts reflect the registered tie rule. The ranges are descriptive, unadjusted for multiple comparisons and selection. They condition on one trained checkpoint per budget.

| Policy | Choice | Full dev % | Wins | Delta pp | 2.5% | 97.5% |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| mg4_1200 | 0, 0 | 77.27 | 243 | +0.000 | +0.000 | +0.000 |
| mg4_1200 | 0, 0.5 | 77.27 | 0 | +0.000 | +0.000 | +0.000 |
| mg4_1200 | 0, 1 | 77.38 | 432 | +0.111 | +0.000 | +0.332 |
| mg4_1200 | 0, 2 | 77.57 | 0 | +0.295 | +0.000 | +0.774 |
| mg4_1200 | 0, 4 | 77.57 | 0 | +0.295 | +0.000 | +0.774 |
| mg4_1200 | 0.5, 0 | 77.46 | 449 | +0.184 | +0.000 | +0.552 |
| mg4_1200 | 0.5, 0.5 | 77.46 | 0 | +0.184 | +0.000 | +0.552 |
| mg4_1200 | 0.5, 1 | 77.57 | 683 | +0.295 | +0.000 | +0.774 |
| mg4_1200 | 0.5, 2 | 77.57 | 0 | +0.295 | +0.000 | +0.774 |
| mg4_1200 | 0.5, 4 | 77.75 | 0 | +0.479 | +0.000 | +1.105 |
| mg4_1200 | 1, 0 | 77.46 | 0 | +0.184 | +0.000 | +0.552 |
| mg4_1200 | 1, 0.5 | 77.64 | 1163 | +0.368 | +0.000 | +0.921 |
| mg4_1200 | 1, 1 | 77.75 | 2101 | +0.479 | +0.000 | +1.105 |
| mg4_1200 | 1, 2 | 77.75 | 0 | +0.479 | +0.000 | +1.105 |
| mg4_1200 | 1, 4 | 77.75 | 1215 | +0.479 | -0.184 | +1.289 |
| mg4_1200 | 2, 0 | 77.46 | 226 | +0.184 | -0.552 | +0.921 |
| mg4_1200 | 2, 0.5 | 77.64 | 1155 | +0.368 | -0.552 | +1.289 |
| mg4_1200 | 2, 1 | 77.75 | 2333 | +0.479 | -0.368 | +1.437 |
| mg4_1200 | 2, 2 | 77.75 | 0 | +0.479 | -0.368 | +1.437 |
| mg4_1200 | 2, 4 | 77.75 | 0 | +0.479 | -0.368 | +1.437 |
| mg4_1200 | 4, 0 | 77.27 | 0 | +0.000 | -0.921 | +0.921 |
| mg4_1200 | 4, 0.5 | 77.46 | 0 | +0.184 | -0.737 | +1.105 |
| mg4_1200 | 4, 1 | 77.57 | 0 | +0.295 | -0.626 | +1.326 |
| mg4_1200 | 4, 2 | 77.57 | 0 | +0.295 | -0.626 | +1.326 |
| mg4_1200 | 4, 4 | 77.57 | 0 | +0.295 | -0.626 | +1.326 |
| mg4_600 | 0, 0 | 78.38 | 5587 | +0.000 | +0.000 | +0.000 |
| mg4_600 | 0, 0.5 | 78.01 | 0 | -0.368 | -0.921 | +0.000 |
| mg4_600 | 0, 1 | 78.19 | 0 | -0.184 | -0.737 | +0.368 |
| mg4_600 | 0, 2 | 78.27 | 2034 | -0.111 | -0.847 | +0.626 |
| mg4_600 | 0, 4 | 77.97 | 0 | -0.406 | -1.290 | +0.442 |
| mg4_600 | 0.5, 0 | 78.01 | 0 | -0.368 | -0.921 | +0.000 |
| mg4_600 | 0.5, 0.5 | 78.19 | 284 | -0.184 | -0.737 | +0.368 |
| mg4_600 | 0.5, 1 | 78.19 | 0 | -0.184 | -0.737 | +0.368 |
| mg4_600 | 0.5, 2 | 78.27 | 0 | -0.111 | -0.847 | +0.626 |
| mg4_600 | 0.5, 4 | 77.97 | 0 | -0.406 | -1.290 | +0.442 |
| mg4_600 | 1, 0 | 78.19 | 1489 | -0.184 | -0.921 | +0.552 |
| mg4_600 | 1, 0.5 | 78.19 | 0 | -0.184 | -0.921 | +0.552 |
| mg4_600 | 1, 1 | 78.19 | 0 | -0.184 | -0.921 | +0.552 |
| mg4_600 | 1, 2 | 78.08 | 606 | -0.295 | -1.289 | +0.626 |
| mg4_600 | 1, 4 | 77.97 | 0 | -0.406 | -1.437 | +0.552 |
| mg4_600 | 2, 0 | 78.01 | 0 | -0.368 | -1.289 | +0.552 |
| mg4_600 | 2, 0.5 | 78.01 | 0 | -0.368 | -1.289 | +0.552 |
| mg4_600 | 2, 1 | 78.01 | 0 | -0.368 | -1.289 | +0.552 |
| mg4_600 | 2, 2 | 78.08 | 0 | -0.295 | -1.289 | +0.626 |
| mg4_600 | 2, 4 | 77.97 | 0 | -0.406 | -1.437 | +0.552 |
| mg4_600 | 4, 0 | 77.64 | 0 | -0.737 | -1.842 | +0.184 |
| mg4_600 | 4, 0.5 | 77.83 | 0 | -0.552 | -1.473 | +0.368 |
| mg4_600 | 4, 1 | 77.83 | 0 | -0.552 | -1.473 | +0.368 |
| mg4_600 | 4, 2 | 77.72 | 0 | -0.663 | -1.695 | +0.258 |
| mg4_600 | 4, 4 | 77.97 | 0 | -0.406 | -1.437 | +0.552 |
| q9_600 | 0, 0 | 85.12 | 105 | +0.000 | +0.000 | +0.000 |
| q9_600 | 0, 0.5 | 85.04 | 34 | -0.073 | -0.737 | +0.590 |
| q9_600 | 0, 1 | 85.04 | 0 | -0.073 | -0.737 | +0.590 |
| q9_600 | 0, 2 | 84.97 | 13 | -0.147 | -0.994 | +0.591 |
| q9_600 | 0, 4 | 85.45 | 533 | +0.332 | -0.626 | +1.290 |
| q9_600 | 0.5, 0 | 85.23 | 235 | +0.111 | +0.000 | +0.332 |
| q9_600 | 0.5, 0.5 | 85.15 | 56 | +0.037 | -0.662 | +0.701 |
| q9_600 | 0.5, 1 | 85.15 | 0 | +0.037 | -0.662 | +0.701 |
| q9_600 | 0.5, 2 | 85.26 | 97 | +0.148 | -0.773 | +1.033 |
| q9_600 | 0.5, 4 | 85.56 | 933 | +0.443 | -0.552 | +1.438 |
| q9_600 | 1, 0 | 85.34 | 590 | +0.221 | +0.000 | +0.554 |
| q9_600 | 1, 0.5 | 85.26 | 118 | +0.148 | -0.589 | +0.849 |
| q9_600 | 1, 1 | 85.56 | 1850 | +0.443 | -0.404 | +1.290 |
| q9_600 | 1, 2 | 85.49 | 728 | +0.370 | -0.589 | +1.292 |
| q9_600 | 1, 4 | 85.67 | 2421 | +0.554 | -0.478 | +1.585 |
| q9_600 | 2, 0 | 85.52 | 2287 | +0.406 | -0.111 | +1.033 |
| q9_600 | 2, 0.5 | 85.45 | 0 | +0.332 | -0.515 | +1.217 |
| q9_600 | 2, 1 | 85.45 | 0 | +0.332 | -0.515 | +1.217 |
| q9_600 | 2, 2 | 85.37 | 0 | +0.259 | -0.737 | +1.217 |
| q9_600 | 2, 4 | 85.56 | 0 | +0.443 | -0.589 | +1.512 |
| q9_600 | 4, 0 | 85.52 | 0 | +0.406 | -0.111 | +1.033 |
| q9_600 | 4, 0.5 | 85.45 | 0 | +0.332 | -0.515 | +1.217 |
| q9_600 | 4, 1 | 85.45 | 0 | +0.332 | -0.515 | +1.217 |
| q9_600 | 4, 2 | 85.37 | 0 | +0.259 | -0.737 | +1.217 |
| q9_600 | 4, 4 | 85.56 | 0 | +0.443 | -0.589 | +1.512 |

## Seal all differential test outputs before label joins · 2026-12-19T04:49:41Z

Verified the metadata, ordered identities, free assessments and intervention pairs across every rank for 3 policies. The aggregate SHA-256 is 6b091856ac3f91bf82a490188f8a1d96eedecebfe9f9478c509194e093eabe12. The blind draw counts include both methods. They exclude reused historical draws. The branch counts cover all candidates even if the final assessment rejected the candidate.

| Family | Updates | Branches | New high-temperature draws | New standard draws | Greedy | Jobs |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | 600 | 4065 | 35680 | 0 | 1115 | 7 |
| mg4 | 600 | 4065 | 35680 | 0 | 1115 | 7 |
| mg4 | 1200 | 4065 | 35680 | 35680 | 1115 | 10 |

## Compare blind and candidate verification with measured costs · 2026-12-19T04:54:33Z

All 198 decision rows, 300 paired comparisons and 200 first-answer rows passed a second replay. We read the same development targets, verified the selected weights and reconstructed each choice from the sealed responses. No test comparison selected a policy, budget, sampling setting or coefficient.

An additional CPU implementation rebuilt all 110,385 individual decisions across these inference rules. It reproduced the frozen candidate lists, disagreement flags, class supports and changes of answer. It checked 693 classification estimates against scikit-learn. The largest difference across 11,214 numerical checks, including both interval endpoints, was 2.84e-14. This replication shares the sealed data readers, clinical parser and random draws, so it does not independently validate those inputs.

The entries below are percentages. Changes and paired 95% intervals are in percentage points. Every intervention is compared with the same-policy prior. The two blind estimates use their own draws at matching temperature. On MedThinkVQA, class summaries refer to answer letters. Greedy is measured separately on exactly the two evaluation panels. Invalid decisions remain in the denominator. The links include every draw budget, the complete comparison set, paired intervals and the frequency of conflicting branch answers.

### Qwen3.5-9B at 600 updates

[All rates and contrasts](TASK-011_differential_q9_600.md). The development fit gave weight 1.0 to visual verification and 4.0 to the proposed answer drop.

#### Derm7pt with 395 cases

| Rule | Correct | Acc | BAcc | Macro F1 | Mel. sens. | Disagree |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Greedy | 300 | 75.95 | 60.44 | 58.62 | 62.38 | — |
| Prior | 285 | 72.15 | 58.28 | 55.96 | 66.34 | — |
| Hypothesis | 287 | 72.66 | 59.21 | 57.34 | 64.36 | 14.68 |
| Outcome Maj T0.8 @16 | 295 | 74.68 | 57.75 | 57.02 | 57.43 | 25.06 |
| CausalDDx Maj T0.8 @16 | 298 | 75.44 | 59.60 | 57.33 | 61.39 | 23.29 |
| CVC-TTS T0.8 @16 | 297 | 75.19 | 58.26 | 57.29 | 62.38 | 23.29 |
| Outcome Maj T1.1 @16 | 298 | 75.44 | 58.54 | 57.60 | 58.42 | 26.58 |
| CausalDDx Maj T1.1 @16 | 298 | 75.44 | 58.03 | 56.40 | 61.39 | 22.53 |
| CVC-TTS T1.1 @16 | 296 | 74.94 | 59.22 | 58.07 | 61.39 | 22.53 |

| Base | Second minus base | Rescued | Harmed | Changed | Acc | BAcc | Macro F1 | Mel. sens. |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Greedy | Hypothesis | 11 | 24 | 42 | -3.29 [-6.08, -0.51] | -1.23 [-6.89, +4.20] | -1.27 [-6.76, +4.20] | +1.98 [-1.98, +5.94] |
| Prior | Hypothesis | 4 | 2 | 9 | +0.51 [-0.51, +1.77] | +0.93 [-0.61, +3.33] | +1.39 [-0.66, +4.59] | -1.98 [-4.95, +0.00] |
| CVC-TTS T0.8 @16 | Hypothesis | 10 | 20 | 35 | -2.53 [-5.06, +0.00] | +0.95 [-3.98, +5.74] | +0.05 [-4.76, +5.12] | +1.98 [-1.98, +5.94] |
| CVC-TTS T1.1 @16 | Hypothesis | 11 | 20 | 36 | -2.28 [-4.81, +0.25] | -0.01 [-5.47, +5.25] | -0.72 [-5.97, +4.59] | +2.97 [-0.99, +6.93] |
| CausalDDx Maj T0.8 @16 | CVC-TTS T0.8 @16 | 2 | 3 | 7 | -0.25 [-1.27, +0.76] | -1.34 [-5.18, +2.23] | -0.03 [-3.82, +3.96] | +0.99 [+0.00, +2.97] |
| CausalDDx Maj T1.1 @16 | CVC-TTS T1.1 @16 | 4 | 6 | 14 | -0.51 [-2.03, +1.01] | +1.19 [-2.84, +5.50] | +1.67 [-2.06, +6.00] | +0.00 [-2.97, +2.97] |
| CVC-TTS T0.8 @16 | CVC-TTS T1.1 @16 | 1 | 2 | 4 | -0.25 [-1.01, +0.51] | +0.96 [-0.59, +3.66] | +0.78 [-0.54, +3.00] | -0.99 [-2.97, +0.00] |

#### MedThinkVQA with 720 cases

| Rule | Correct | Acc | BAcc | Macro F1 | Mel. sens. | Disagree |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Greedy | 325 | 45.14 | 45.79 | 44.83 | — | — |
| Prior | 288 | 40.00 | 41.12 | 39.01 | — | — |
| Hypothesis | 287 | 39.86 | 41.01 | 38.82 | — | 20.56 |
| Outcome Maj T0.8 @16 | 313 | 43.47 | 44.28 | 43.00 | — | 23.19 |
| CausalDDx Maj T0.8 @16 | 323 | 44.86 | 45.54 | 44.60 | — | 24.31 |
| CVC-TTS T0.8 @16 | 323 | 44.86 | 45.57 | 44.61 | — | 24.31 |
| Outcome Maj T1.1 @16 | 316 | 43.89 | 44.70 | 43.46 | — | 26.53 |
| CausalDDx Maj T1.1 @16 | 326 | 45.28 | 45.96 | 45.02 | — | 28.06 |
| CVC-TTS T1.1 @16 | 326 | 45.28 | 46.02 | 45.06 | — | 28.06 |

| Base | Second minus base | Rescued | Harmed | Changed | Acc | BAcc | Macro F1 | Mel. sens. |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Greedy | Hypothesis | 29 | 67 | 180 | -5.28 [-7.92, -2.78] | -4.78 [-7.42, -2.19] | -6.00 [-8.69, -3.45] | — |
| Prior | Hypothesis | 5 | 6 | 17 | -0.14 [-1.11, +0.69] | -0.11 [-1.17, +0.92] | -0.18 [-1.20, +0.77] | — |
| CVC-TTS T0.8 @16 | Hypothesis | 30 | 66 | 178 | -5.00 [-7.50, -2.50] | -4.57 [-7.19, -1.95] | -5.79 [-8.40, -3.28] | — |
| CVC-TTS T1.1 @16 | Hypothesis | 27 | 66 | 171 | -5.42 [-7.92, -2.92] | -5.01 [-7.54, -2.52] | -6.24 [-8.81, -3.80] | — |
| CausalDDx Maj T0.8 @16 | CVC-TTS T0.8 @16 | 6 | 6 | 19 | +0.00 [-0.97, +0.97] | +0.03 [-0.96, +1.03] | +0.01 [-0.94, +0.95] | — |
| CausalDDx Maj T1.1 @16 | CVC-TTS T1.1 @16 | 9 | 9 | 31 | +0.00 [-1.11, +1.11] | +0.06 [-1.19, +1.30] | +0.04 [-1.15, +1.20] | — |
| CVC-TTS T0.8 @16 | CVC-TTS T1.1 @16 | 8 | 5 | 25 | +0.42 [-0.56, +1.39] | +0.45 [-0.58, +1.52] | +0.45 [-0.47, +1.42] | — |

#### Measured allocation for the two panels together

| Rule | GPU-hours | Ratio to blind T0.8 @16 | Ratio to blind T1.1 @16 |
| --- | ---: | ---: | ---: |
| Greedy | 0.365328 | 0.082887 | 0.072186 |
| Prior | 0.461008 | 0.104595 | 0.091092 |
| Hypothesis | 3.251721 | 0.737761 | 0.642516 |
| Outcome Maj T0.8 @16 | 1.433462 | 0.325229 | 0.283241 |
| CausalDDx Maj T0.8 @16 | 1.446159 | 0.328109 | 0.285750 |
| CVC-TTS T0.8 @16 | 4.407551 | 1.000000 | 0.870899 |
| Outcome Maj T1.1 @16 | 1.469282 | 0.333356 | 0.290319 |
| CausalDDx Maj T1.1 @16 | 1.476202 | 0.334926 | 0.291686 |
| CVC-TTS T1.1 @16 | 5.060921 | 1.148239 | 1.000000 |
| Hypothesis dev fit inputs | 0.761035 | 0.172666 | 0.150375 |

### MedGemma-4B at 600 updates

[All rates and contrasts](TASK-011_differential_mg4_600.md). The development fit gave weight 0.0 to visual verification and 0.0 to the proposed answer drop.

#### Derm7pt with 395 cases

| Rule | Correct | Acc | BAcc | Macro F1 | Mel. sens. | Disagree |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Greedy | 276 | 69.87 | 59.79 | 57.04 | 57.43 | — |
| Prior | 188 | 47.59 | 45.82 | 35.30 | 74.26 | — |
| Hypothesis | 188 | 47.59 | 45.82 | 35.30 | 74.26 | 44.56 |
| Outcome Maj T0.8 @16 | 275 | 69.62 | 56.46 | 54.87 | 49.50 | 22.28 |
| CausalDDx Maj T0.8 @16 | 275 | 69.62 | 58.88 | 56.52 | 57.43 | 18.73 |
| CVC-TTS T0.8 @16 | 276 | 69.87 | 59.38 | 57.02 | 57.43 | 18.73 |
| Outcome Maj T1.1 @16 | 273 | 69.11 | 53.95 | 52.02 | 49.50 | 24.30 |
| CausalDDx Maj T1.1 @16 | 275 | 69.62 | 57.51 | 55.07 | 57.43 | 22.28 |
| CVC-TTS T1.1 @16 | 274 | 69.37 | 57.42 | 54.96 | 57.43 | 22.28 |

| Base | Second minus base | Rescued | Harmed | Changed | Acc | BAcc | Macro F1 | Mel. sens. |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Greedy | Hypothesis | 27 | 115 | 160 | -22.28 [-26.84, -17.72] | -13.98 [-21.64, -6.58] | -21.75 [-28.23, -15.00] | +16.83 [+8.91, +25.74] |
| Prior | Hypothesis | 0 | 0 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| CVC-TTS T0.8 @16 | Hypothesis | 28 | 116 | 160 | -22.28 [-26.84, -17.72] | -13.57 [-21.25, -6.02] | -21.72 [-28.28, -14.83] | +16.83 [+8.91, +25.74] |
| CVC-TTS T1.1 @16 | Hypothesis | 30 | 116 | 163 | -21.77 [-26.33, -17.22] | -11.61 [-19.26, -4.15] | -19.66 [-26.37, -12.64] | +16.83 [+8.91, +25.74] |
| CausalDDx Maj T0.8 @16 | CVC-TTS T0.8 @16 | 1 | 0 | 2 | +0.25 [+0.00, +0.76] | +0.50 [+0.00, +1.50] | +0.50 [+0.00, +1.55] | +0.00 [+0.00, +0.00] |
| CausalDDx Maj T1.1 @16 | CVC-TTS T1.1 @16 | 0 | 1 | 1 | -0.25 [-0.76, +0.00] | -0.09 [-0.27, +0.00] | -0.12 [-0.36, +0.00] | +0.00 [+0.00, +0.00] |
| CVC-TTS T0.8 @16 | CVC-TTS T1.1 @16 | 1 | 3 | 5 | -0.51 [-1.52, +0.51] | -1.96 [-4.66, +0.09] | -2.06 [-5.13, +0.15] | +0.00 [+0.00, +0.00] |

#### MedThinkVQA with 720 cases

| Rule | Correct | Acc | BAcc | Macro F1 | Mel. sens. | Disagree |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Greedy | 321 | 44.58 | 43.58 | 43.35 | — | — |
| Prior | 300 | 41.67 | 41.49 | 41.05 | — | — |
| Hypothesis | 300 | 41.67 | 41.49 | 41.05 | — | 29.31 |
| Outcome Maj T0.8 @16 | 319 | 44.31 | 43.98 | 43.78 | — | 35.69 |
| CausalDDx Maj T0.8 @16 | 321 | 44.58 | 43.56 | 43.43 | — | 32.36 |
| CVC-TTS T0.8 @16 | 322 | 44.72 | 43.70 | 43.54 | — | 32.36 |
| Outcome Maj T1.1 @16 | 320 | 44.44 | 44.07 | 43.85 | — | 37.78 |
| CausalDDx Maj T1.1 @16 | 319 | 44.31 | 43.27 | 43.05 | — | 36.53 |
| CVC-TTS T1.1 @16 | 320 | 44.44 | 43.38 | 43.15 | — | 36.53 |

| Base | Second minus base | Rescued | Harmed | Changed | Acc | BAcc | Macro F1 | Mel. sens. |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Greedy | Hypothesis | 56 | 77 | 219 | -2.92 [-5.97, +0.14] | -2.09 [-5.16, +0.96] | -2.30 [-5.44, +0.88] | — |
| Prior | Hypothesis | 0 | 0 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | — |
| CVC-TTS T0.8 @16 | Hypothesis | 54 | 76 | 208 | -3.06 [-6.11, +0.00] | -2.21 [-5.23, +0.79] | -2.49 [-5.61, +0.62] | — |
| CVC-TTS T1.1 @16 | Hypothesis | 55 | 75 | 206 | -2.78 [-5.83, +0.28] | -1.88 [-4.88, +1.15] | -2.09 [-5.21, +1.00] | — |
| CausalDDx Maj T0.8 @16 | CVC-TTS T0.8 @16 | 3 | 2 | 8 | +0.14 [-0.42, +0.69] | +0.14 [-0.41, +0.72] | +0.11 [-0.49, +0.71] | — |
| CausalDDx Maj T1.1 @16 | CVC-TTS T1.1 @16 | 3 | 2 | 8 | +0.14 [-0.42, +0.69] | +0.11 [-0.47, +0.71] | +0.10 [-0.57, +0.78] | — |
| CVC-TTS T0.8 @16 | CVC-TTS T1.1 @16 | 2 | 4 | 14 | -0.28 [-0.97, +0.42] | -0.32 [-1.00, +0.29] | -0.39 [-1.08, +0.22] | — |

#### Measured allocation for the two panels together

| Rule | GPU-hours | Ratio to blind T0.8 @16 | Ratio to blind T1.1 @16 |
| --- | ---: | ---: | ---: |
| Greedy | 0.379112 | 0.104011 | 0.095816 |
| Prior | 0.423895 | 0.116297 | 0.107135 |
| Hypothesis | 2.869530 | 0.787265 | 0.725242 |
| Outcome Maj T0.8 @16 | 1.188032 | 0.325941 | 0.300262 |
| CausalDDx Maj T0.8 @16 | 1.201139 | 0.329537 | 0.303575 |
| CVC-TTS T0.8 @16 | 3.644933 | 1.000000 | 0.921216 |
| Outcome Maj T1.1 @16 | 1.219034 | 0.334446 | 0.308097 |
| CausalDDx Maj T1.1 @16 | 1.241144 | 0.340512 | 0.313685 |
| CVC-TTS T1.1 @16 | 3.956652 | 1.085521 | 1.000000 |
| Hypothesis dev fit inputs | 0.663239 | 0.181962 | 0.167626 |

### MedGemma-4B at 1200 updates

[All rates and contrasts](TASK-011_differential_mg4_1200.md). The development fit gave weight 1.0 to visual verification and 1.0 to the proposed answer drop.

#### Derm7pt with 395 cases

| Rule | Correct | Acc | BAcc | Macro F1 | Mel. sens. | Disagree |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Greedy | 279 | 70.63 | 56.27 | 55.53 | 56.44 | — |
| Prior | 185 | 46.84 | 43.72 | 33.99 | 71.29 | — |
| Hypothesis | 186 | 47.09 | 44.22 | 34.30 | 71.29 | 37.72 |
| Outcome Maj T0.8 @16 | 277 | 70.13 | 52.05 | 51.38 | 49.50 | 18.23 |
| CausalDDx Maj T0.8 @16 | 279 | 70.63 | 55.83 | 55.14 | 57.43 | 21.52 |
| CVC-TTS T0.8 @16 | 278 | 70.38 | 55.63 | 54.85 | 56.44 | 21.52 |
| Outcome Maj T1.1 @16 | 278 | 70.38 | 53.19 | 52.20 | 48.51 | 20.00 |
| CausalDDx Maj T1.1 @16 | 279 | 70.63 | 56.79 | 56.37 | 57.43 | 23.04 |
| CVC-TTS T1.1 @16 | 278 | 70.38 | 55.73 | 55.02 | 57.43 | 23.04 |

| Base | Second minus base | Rescued | Harmed | Changed | Acc | BAcc | Macro F1 | Mel. sens. |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Greedy | Hypothesis | 30 | 123 | 171 | -23.54 [-28.35, -18.99] | -12.05 [-19.93, -4.44] | -21.23 [-28.08, -14.19] | +14.85 [+6.93, +22.77] |
| Prior | Hypothesis | 1 | 0 | 2 | +0.25 [+0.00, +0.76] | +0.50 [+0.00, +1.50] | +0.31 [+0.00, +1.01] | +0.00 [+0.00, +0.00] |
| CVC-TTS T0.8 @16 | Hypothesis | 30 | 122 | 170 | -23.29 [-28.10, -18.73] | -11.41 [-19.19, -3.97] | -20.55 [-27.35, -13.45] | +14.85 [+6.93, +22.77] |
| CVC-TTS T1.1 @16 | Hypothesis | 30 | 122 | 169 | -23.29 [-28.10, -18.48] | -11.51 [-19.26, -3.99] | -20.72 [-27.61, -13.58] | +13.86 [+4.95, +22.77] |
| CausalDDx Maj T0.8 @16 | CVC-TTS T0.8 @16 | 0 | 1 | 1 | -0.25 [-0.76, +0.00] | -0.20 [-0.59, +0.00] | -0.28 [-0.91, +0.00] | -0.99 [-2.97, +0.00] |
| CausalDDx Maj T1.1 @16 | CVC-TTS T1.1 @16 | 0 | 1 | 1 | -0.25 [-0.76, +0.00] | -1.05 [-3.16, +0.00] | -1.34 [-4.41, +0.00] | +0.00 [+0.00, +0.00] |
| CVC-TTS T0.8 @16 | CVC-TTS T1.1 @16 | 2 | 2 | 4 | +0.00 [-1.01, +1.01] | +0.11 [-1.39, +1.61] | +0.17 [-1.74, +2.11] | +0.99 [+0.00, +2.97] |

#### MedThinkVQA with 720 cases

| Rule | Correct | Acc | BAcc | Macro F1 | Mel. sens. | Disagree |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Greedy | 321 | 44.58 | 43.94 | 43.79 | — | — |
| Prior | 297 | 41.25 | 41.29 | 40.81 | — | — |
| Hypothesis | 297 | 41.25 | 41.29 | 40.82 | — | 29.58 |
| Outcome Maj T0.8 @16 | 317 | 44.03 | 43.90 | 43.59 | — | 31.67 |
| CausalDDx Maj T0.8 @16 | 317 | 44.03 | 43.45 | 43.30 | — | 29.03 |
| CVC-TTS T0.8 @16 | 318 | 44.17 | 43.68 | 43.47 | — | 29.03 |
| Outcome Maj T1.1 @16 | 322 | 44.72 | 44.57 | 44.17 | — | 34.17 |
| CausalDDx Maj T1.1 @16 | 311 | 43.19 | 42.66 | 42.46 | — | 31.11 |
| CVC-TTS T1.1 @16 | 311 | 43.19 | 42.66 | 42.46 | — | 31.11 |

| Base | Second minus base | Rescued | Harmed | Changed | Acc | BAcc | Macro F1 | Mel. sens. |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Greedy | Hypothesis | 57 | 81 | 207 | -3.33 [-6.39, -0.14] | -2.65 [-5.75, +0.55] | -2.96 [-6.13, +0.32] | — |
| Prior | Hypothesis | 3 | 3 | 7 | +0.00 [-0.69, +0.69] | +0.00 [-0.66, +0.64] | +0.02 [-0.67, +0.70] | — |
| CVC-TTS T0.8 @16 | Hypothesis | 59 | 80 | 207 | -2.92 [-6.11, +0.28] | -2.39 [-5.52, +0.81] | -2.65 [-5.86, +0.62] | — |
| CVC-TTS T1.1 @16 | Hypothesis | 61 | 75 | 208 | -1.94 [-5.14, +1.25] | -1.37 [-4.49, +1.74] | -1.64 [-4.77, +1.56] | — |
| CausalDDx Maj T0.8 @16 | CVC-TTS T0.8 @16 | 3 | 2 | 6 | +0.14 [-0.42, +0.69] | +0.23 [-0.36, +0.90] | +0.17 [-0.44, +0.85] | — |
| CausalDDx Maj T1.1 @16 | CVC-TTS T1.1 @16 | 3 | 3 | 8 | +0.00 [-0.69, +0.69] | -0.00 [-0.62, +0.59] | +0.00 [-0.59, +0.60] | — |
| CVC-TTS T0.8 @16 | CVC-TTS T1.1 @16 | 2 | 9 | 18 | -0.97 [-1.94, -0.14] | -1.02 [-2.03, -0.11] | -1.01 [-2.01, -0.12] | — |

#### Measured allocation for the two panels together

| Rule | GPU-hours | Ratio to blind T0.8 @16 | Ratio to blind T1.1 @16 |
| --- | ---: | ---: | ---: |
| Greedy | 0.379665 | 0.113415 | 0.105684 |
| Prior | 0.418669 | 0.125066 | 0.116541 |
| Hypothesis | 2.669598 | 0.797472 | 0.743114 |
| Outcome Maj T0.8 @16 | 1.211912 | 0.362027 | 0.337350 |
| CausalDDx Maj T0.8 @16 | 1.200281 | 0.358552 | 0.334112 |
| CVC-TTS T0.8 @16 | 3.347575 | 1.000000 | 0.931836 |
| Outcome Maj T1.1 @16 | 1.221253 | 0.364817 | 0.339950 |
| CausalDDx Maj T1.1 @16 | 1.228146 | 0.366876 | 0.341869 |
| CVC-TTS T1.1 @16 | 3.592449 | 1.073150 | 1.000000 |
| Hypothesis dev fit inputs | 0.586780 | 0.175285 | 0.163337 |

### Reading the comparisons

Changing from T0.8 to T1.1 increased 16-draw disagreement in 5 of 6 settings. Candidate verification had higher point accuracy than the unmodified prior in 2 of 6. Against blind verification at T0.8, 0 paired accuracy intervals excluded zero on the positive side and 3 on the negative side. The remaining 3 included zero.

Hypothesis scoring cost less than T0.8 verification in 3 of 3 allocations and less than T1.1 verification in 3 of 3. Higher point accuracy and a lower aggregate allocation than T0.8 verification coincided in 0 of 6 panel comparisons. The same two-panel cost applies to both panels in a pair. These counts are descriptive and comparisons overlap.

Costs charge all eight allocated GPUs from guard start to finish, including startup. The 600-update T0.8 entries use historical measured costs. Greedy and prior include one component each. Blind verification adds the probe pass to the generation cost. Candidate verification includes ranking, conditional traces and both probes. Development is separate and the allocation excludes training and CPU statistics. A single draw from a cached 16-draw batch has no independently timed cost.

The full ledger receipt has SHA-256 3b4b2201c5330b5fa76f8da57049c766b77e1cedc7e142c86008b2d898d3be3f. All appendix tables preserve their own score digest. Reused clinical anchors and historical draws mean that the benchmarks cannot be described as previously unseen.
