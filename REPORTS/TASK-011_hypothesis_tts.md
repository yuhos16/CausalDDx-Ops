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
