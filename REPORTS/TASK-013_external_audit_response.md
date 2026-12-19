# TASK-013 · Scope of the response to the independent audit

## Scope of the response to the independent audit · 2026-12-19T14:32:16Z

We received the [independent review](../AUDITS/EXTERNAL_AUDIT_REPORT.md) while running the component study. This reply will recheck three questions with the original files. All results below are retrospective diagnostics on previously seen outcomes. The review already gives several expected answers. The following specification fixes the scope of the reanalysis before we calculate its new contrasts. It has no role in choosing a policy, threshold, prompt, reported seed or training horizon. We will not relabel cases, generate new predictions or change any registered table, guard, checkpoint or historical ledger entry.

### Attribution of verification scores

Reopen both sealed sets of directed assertions only after validating all ranks against the original seal. Keep Derm7pt, SkinCon, its two nested concept partitions and explicit IU-Xray. Count IU-Xray studies and SkinCon content groups as the original analysis did. For each question let p denote the panel fraction with the finding and q = 1 − p. Score the two signed assertions with the original V-PMI, unedited two-prompt support S, edit E, and uncalibrated minimum of S and E. Include a constant-by-polarity reference giving 1 to absent and 0 to present. It uses no labels or pixels at prediction time. Never substitute these component scores for the trained process reward or for a clinical endpoint.

Report average-rank ROC-AUC for each polarity and the pooled signed score. Partition pooled comparisons by the polarity of the true and false assertions, in that order. The present/present, present/absent, absent/present and absent/absent cells have weights pq, p², q² and pq. Include within-query comparisons and give half credit to ties. Thus the polarity reference obtains pooled AUC q and within-polarity AUC 0.5. Show cell AUCs and weighted contributions, including the exact change from S to the minimum. Count strict changes by polarity and truth. Also report within-concept AUCs and their equally weighted means by polarity over concepts with both classes. Retain all one-class names with missing values. No bootstrap on sparse macro estimates.

Use the original 10,000 paired cluster draws with seed 2027 for pooled and polarity AUC differences of the minimum versus S and versus the polarity reference. Re-estimate the polarity reference on each resample. Check the archived within-polarity and pooled points, component differences and intervals. Require an independent rank calculation and explicitly verify the reference identity on the observed samples and in resamples. These are pointwise descriptive intervals. They cannot measure the effect of removing the editor during training.

### What the explanation mentions

Use every structured first answer on the 395 Derm7pt cases and the 2,765 direct checklist questions. Include the six Qwen CausalDDx and Outcome runs across seeds 2027, 2028 and 2029, the two corresponding MedGemma runs at 2027, and both 2027 supervised controls. Use the frozen parser and mapping, including the original matching priority, statuses and tag counts. Audit every case and criterion as one of mentioned present, mentioned absent, conflicting signs or omitted. Repeated identical signs count once here and retain their multiplicity for the original precision. Unmapped, ambiguous and malformed tags are reported separately. Tabulate all seven criteria and the full set, separately by true class. Keep omitted positions distinct from assertions of absence. Retain invalid direct responses in the direct error counts. Count ordered concept patterns and all-negative traces. Compare spontaneous statements with the corresponding direct answers on the same cases.

Report the counts of supported positive and negative statements, the respective reference denominators, and the number of eligible, wrong and unmentioned positions. Keep both occurrence-level and distinct-position counts. Compare CausalDDx to Outcome and to the supervised controls on the same cases. Reuse the original precision definition and show paired differences in the fraction of all reference positives and negatives explicitly stated with the correct sign as coverage diagnostics. For each pair resample cases within diagnosis 10,000 times using seed 2027. For the three Qwen pairs report per-seed values and mean paired differences. Draw one common case sample for all three pairs. Show uncertainty with and without resampling matched seeds. Do not count repeated visits to the same case as independent or treat a change in coverage as a clinical benefit.

### Parsing and limits of inference

Probe training and evaluation parser boundaries with synthetic strings in isolated tests. Count corresponding flags on the ten archived structured first-response sets across the seven clinical panels, with invalid first answers recorded separately from retries. Compare observed and aligned training counts where available, including the two historical Qwen ablations singled out in the review. Do not impute a specific failure cause from a missing alignment. The reply will distinguish model-based gate activation from observed annotation conflict, decoder sensitivity from edited-input selection, training randomness from case uncertainty, and retrospective selection from prospective generalization.

All checks run on CPU with read-only inputs and separate output commitments. They leave the controller's GPU sequence intact. We will publish negative and unresolved contrasts alongside positive ones.

Review SHA-256 a710df913369b88cce92681e32961ae051117a44cb5305dd17bd37945a022968. Scope SHA-256 c7878d6d19ec59577a03c7ad3c173052c54296a70b122c1f9deb299107b91cf4.

| Existing inputs | SHA-256 |
| --- | ---: |
| outputs/prop1/sealed.json | cbd4a9f1dd368c0875606aede59750011c300c2d9baf9d23928b2160fc981836 |
| outputs/prop1/summary.json | 56729f3aa588c6d906f7c97a78e3c46d3f036a4df5bff78605ec0f17c685786c |
| scripts/seal_prop1.py | a4ea3233ee6a92e573f34e9d35a655a97e1c7406c93ebb46235dd03dfc8a678c |
| scripts/score_prop1.py | f17a4ef1f3491d0c1bfc0b8d55b354464789df06d9448273760cdad51edf5e38 |
| scripts/prop1_metrics.py | 8b8afebd862a00b40db9cbbee8a6150715d99f63622d117f17ac75cfc9624e79 |
| scripts/v4_seed_summary.py | 3bb56c6e72fb5d4b6b5fe3871970cea498f265b3bf3fc23eecdfa523e9b7f85a |
| scripts/controlled_checklist.py | 9e5eb5da3260995768c6ed0370c81b252e985f884ae5e4dc68cb8f71b6b297ab |
| scripts/paired_acl.py | f9d540cec487ddb0acd33761d681ad2e0ffba03e05d1e70ccaad15e05bb7640c |
| causalddx/eval/atomic_claims.py | 5cc605b1d734abe22168b879fa782389186c1b47e2632c28eab9ffd8b76e45ad |
| causalddx/eval/zeroshot.py | 5a37759a3e8dad0a1d64fef145e876511868b5540dee8be2dd6cb508f596459a |
| causalddx/rl/baselines.py | 08a14b50e01a64fe6ca2e84d284c7fae92946abb8de6672b574ee7ad11df98b8 |
| causalddx/rl/rewards.py | 2d745d739babb1b3b7b2ab24186f29c885e5fcb4c4b169adaf4dfb62663599cf |
| causalddx/rl/interventions.py | 4823079cac2eb1b7c54355d114311902277088b103e096cd389786675f481916 |

## What the verifier, explanations and parser support · 2026-12-19T14:59:27Z

We reproduced all 137,520 signed scores on two backbones and reviewed 391,510 structured first answers. The unedited support component has a higher point estimate of pooled ROC-AUC than the complete uncalibrated score on each of the four main panels on both backbones. Across three Qwen runs, CausalDDx improves precision on the statements it makes while explicitly identifying fewer of the reference positives than Outcome-GRPO. The reversal does not hold on the single MedGemma pair. No test result in this reply changes a policy, threshold, endpoint, seed, table entry or voting rule.

### Reading the evidence

The [external review](../AUDITS/EXTERNAL_AUDIT_REPORT.md) describes an earlier snapshot. We agree that a response to an edit, overlap with checklist annotations, reliance on an explanation and clinical effectiveness are separate questions. Sections below distinguish recomputed quantities from previously reported diagnostics. All differences in this reply use the full method minus its comparator unless a table specifies a different score. Rates and ROC-AUC are percentages. Changes and pointwise intervals are percentage points. A negative sign denotes a lower value. Overlapping panels and analyses of the same cases do not provide independent replications.

**Selection history matters.** The initial controller plan in 2dc481b included a three-seed mean. The three pairs were reported in 80314b3 before the single-seed focus in 4b7cc9c. The method choice in a1a9e63 and retention of 600 steps in 6e219ec referred to observed results. We verified the ancestry of those revisions. Seed 2027 preceded those choices, but the later emphasis on it, selection across candidate methods and the horizon decision were informed by earlier test results. Calibration and voting used designated development inputs. Rechecking them does not convert previously inspected panels into new holdouts. Repeated use makes these results retrospective. No prospective clinical claim follows. The new evaluation prompt guidance applies to future work. The older SLAKE and PathVQA comparison remains a seen format diagnostic.

### A1 and A2. Direction, support and editing

For the same complete assertion and prefix, if its gray-image probability p0 is at least 1 − δ, the natural log of the image-to-gray likelihood ratio cannot exceed −log(1 − δ). The bound is one-sided because the image probability cannot exceed one. It gives no ordering between true and false assertions. A status token alone cannot substitute for an entire assertion. For example, log ratios of zero for the true claims and −1 for the false claims give perfect ranking despite satisfying the upper bound.

Every question contributes a true and a false assertion. Let p count reference positives as a fraction of questions and let q = 1 − p. For the four types of true/false comparisons, P denotes a present assertion and A an absent assertion. AP compares a true absence against a false presence. All comparisons including those within a question receive equal weight and ties count half. A score giving 1 to every absent assertion and 0 to every present assertion has AUC 0.5 within either sign and pooled AUC q² + pq = q. The reference is fixed independently of the data. It does not know the true sign at prediction time.

| Panel | Queries | Present | Units | q | AP weight | PA weight | PP or AA weight each | Both classes | All concepts |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | 2765 | 699 | 395 | 74.72 | 55.83 | 6.39 | 18.89 | 7 | 7 |
| SkinCon | 31008 | 2006 | 644 | 93.53 | 87.48 | 0.42 | 6.05 | 48 | 48 |
| SkinCon seen | 24548 | 1833 | 644 | 92.53 | 85.62 | 0.56 | 6.91 | 38 | 38 |
| SkinCon unseen | 6460 | 173 | 644 | 97.32 | 94.72 | 0.07 | 2.61 | 10 | 10 |
| IU-Xray | 607 | 51 | 338 | 91.60 | 83.90 | 0.71 | 7.70 | 6 | 13 |

The first two count columns in the next table refer to true absent statements, with the first column restricted to gray probability at least 0.90 for the complete event. Two columns then give within-absence AUC. The final five columns are pooled AUC. S is the smaller of two signed SFT log odds on the original input, using binary and native prompts. E is the signed base-model log-odds change from the original to the opposite edit. Minimum means min(S, E). The model used for the edit and the two-prompt reader need not be identical. Neither the thresholded on-policy training reward nor a diagnosis is scored in this table.

| Panel | Family | High gray | True absent | V-PMI absent | Minimum absent | Polarity | V-PMI | S | E | Minimum |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Qwen | 2066 | 2066 | 84.71 | 84.70 | 74.720 | 69.426 | 89.729 | 65.260 | 89.727 |
| Derm7pt | MedGemma | 1777 | 2066 | 81.93 | 76.14 | 74.720 | 52.756 | 87.673 | 36.660 | 85.978 |
| SkinCon | Qwen | 26307 | 29002 | 95.20 | 95.39 | 93.531 | 62.397 | 97.948 | 67.217 | 97.073 |
| SkinCon | MedGemma | 21498 | 29002 | 85.71 | 93.48 | 93.531 | 74.396 | 96.563 | 70.001 | 94.930 |
| SkinCon seen | Qwen | 20653 | 22715 | 96.16 | 96.67 | 92.533 | 65.747 | 97.793 | 74.316 | 97.694 |
| SkinCon seen | MedGemma | 17079 | 22715 | 87.76 | 95.18 | 92.533 | 77.681 | 96.489 | 73.227 | 95.640 |
| SkinCon unseen | Qwen | 5654 | 6287 | 83.45 | 77.25 | 97.322 | 49.445 | 98.713 | 49.419 | 97.130 |
| SkinCon unseen | MedGemma | 4419 | 6287 | 70.95 | 75.40 | 97.322 | 60.293 | 97.570 | 64.614 | 92.928 |
| IU-Xray | Qwen | 543 | 556 | 90.35 | 96.57 | 91.598 | 96.080 | 99.329 | 94.116 | 99.215 |
| IU-Xray | MedGemma | 540 | 556 | 90.82 | 97.76 | 91.598 | 96.547 | 99.483 | 97.659 | 99.451 |

A high gray probability and substantial within-absence ranking coexist on Derm7pt. On the ten held-out SkinCon concepts, the reference exceeds the minimum in both point estimates. The Qwen interval includes zero and the MedGemma interval lies below zero for the minimum minus the reference. The held-out panel has only 173 positive questions. We use whole-case, whole-content-group or whole-study bootstrap draws as in [the original comparison](TASK-009_prop1_verifier_auc.md). Each of the 10,000 draws with seed 2027 re-estimates the reference fraction and all paired AUCs together. The first three changes below compare the minimum with S.

| Panel | Family | Present Δ | Absent Δ | Pooled Δ | Pooled minimum minus polarity reference |
| --- | --- | ---: | ---: | ---: | ---: |
| Derm7pt | Qwen | +0.000 [+0.000, +0.001] | -0.010 [-0.038, +0.022] | -0.002 [-0.008, +0.004] | +15.007 [+13.049, +16.999] |
| Derm7pt | MedGemma | -0.003 [-0.010, +0.000] | -5.340 [-6.484, -4.255] | -1.695 [-1.958, -1.419] | +11.258 [+9.355, +13.244] |
| SkinCon | Qwen | -0.031 [-0.063, -0.004] | -0.873 [-1.080, -0.660] | -0.874 [-0.912, -0.836] | +3.543 [+3.319, +3.766] |
| SkinCon | MedGemma | -0.471 [-0.657, -0.311] | -1.392 [-1.679, -1.107] | -1.632 [-1.728, -1.537] | +1.400 [+1.126, +1.672] |
| SkinCon seen | Qwen | -0.013 [-0.028, +0.001] | -0.102 [-0.229, +0.043] | -0.098 [-0.115, -0.082] | +5.161 [+4.924, +5.404] |
| SkinCon seen | MedGemma | -0.546 [-0.662, -0.438] | -0.501 [-0.735, -0.260] | -0.849 [-0.911, -0.789] | +3.107 [+2.802, +3.414] |
| SkinCon unseen | Qwen | -0.130 [-0.384, +0.065] | -11.766 [-15.022, -8.609] | -1.582 [-1.798, -1.381] | -0.192 [-0.615, +0.237] |
| SkinCon unseen | MedGemma | +0.338 [-1.681, +1.978] | -7.637 [-10.179, -5.129] | -4.642 [-5.116, -4.167] | -4.394 [-5.075, -3.714] |
| IU-Xray | Qwen | -0.545 [-1.019, -0.184] | -0.146 [-0.335, -0.032] | -0.114 [-0.192, -0.053] | +7.617 [+5.403, +9.991] |
| IU-Xray | MedGemma | -0.090 [-0.256, +0.012] | +0.023 [-0.074, +0.165] | -0.032 [-0.065, -0.007] | +7.853 [+5.624, +10.240] |

Both scoring terms can carry information. The cap E < S can only decrease a particular score, yet its effect on ranking depends on which members of a pair change. Strict caps on the directed assertions are listed by truth status. Equality is counted as unchanged.

| Panel | Family | True present | False present | True absent | False absent | Changes | Assertions |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Qwen | 0/699 | 2/2066 | 49/2066 | 2/699 | 53 | 5530 |
| Derm7pt | MedGemma | 1/699 | 0/2066 | 878/2066 | 149/699 | 1028 | 5530 |
| SkinCon | Qwen | 65/2006 | 131/29002 | 17167/29002 | 77/2006 | 17440 | 62016 |
| SkinCon | MedGemma | 457/2006 | 1714/29002 | 13190/29002 | 146/2006 | 15507 | 62016 |
| SkinCon seen | Qwen | 27/1833 | 22/22715 | 11511/22715 | 11/1833 | 11571 | 49096 |
| SkinCon seen | MedGemma | 413/1833 | 587/22715 | 8476/22715 | 65/1833 | 9541 | 49096 |
| SkinCon unseen | Qwen | 38/173 | 109/6287 | 5656/6287 | 66/173 | 5869 | 12920 |
| SkinCon unseen | MedGemma | 44/173 | 1127/6287 | 4714/6287 | 81/173 | 5966 | 12920 |
| IU-Xray | Qwen | 28/51 | 2/556 | 13/556 | 0/51 | 43 | 1214 |
| IU-Xray | MedGemma | 28/51 | 1/556 | 5/556 | 2/51 | 36 | 1214 |

Conditional AUC of the minimum in each true/false sign block follows.

| Panel | Family | PP | PA | AP | AA |
| --- | --- | ---: | ---: | ---: | ---: |
| Derm7pt | Qwen | 85.18 | 53.63 | 97.10 | 84.70 |
| Derm7pt | MedGemma | 81.55 | 45.10 | 95.48 | 76.14 |
| SkinCon | Qwen | 96.30 | 93.47 | 97.26 | 95.39 |
| SkinCon | MedGemma | 94.51 | 92.76 | 95.07 | 93.48 |
| SkinCon seen | Qwen | 96.83 | 95.34 | 97.86 | 96.67 |
| SkinCon seen | MedGemma | 95.31 | 94.71 | 95.71 | 95.18 |
| SkinCon unseen | Qwen | 89.03 | 48.42 | 97.94 | 77.25 |
| SkinCon unseen | MedGemma | 82.55 | 53.60 | 93.73 | 75.40 |
| IU-Xray | Qwen | 96.05 | 72.16 | 99.98 | 96.57 |
| IU-Xray | MedGemma | 97.26 | 77.89 | 99.99 | 97.76 |

The four contributions below equal block AUC differences times their weights, in percentage points. They sum to the pooled difference before rounding. The large AP weight in a low-prevalence panel magnifies a change in this comparison. SkinCon includes both of its named subsets. Within-sign information and dependence on sign prevalence can coexist.

| Panel | Family | PP Δ | PA Δ | AP Δ | AA Δ | Minimum minus S |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Qwen | +0.000 | +0.000 | -0.000 | -0.002 | -0.002 |
| Derm7pt | MedGemma | -0.001 | +0.256 | -0.942 | -1.009 | -1.695 |
| SkinCon | Qwen | -0.002 | +0.004 | -0.824 | -0.053 | -0.874 |
| SkinCon | MedGemma | -0.029 | +0.003 | -1.522 | -0.084 | -1.632 |
| SkinCon seen | Qwen | -0.001 | +0.001 | -0.091 | -0.007 | -0.098 |
| SkinCon seen | MedGemma | -0.038 | +0.000 | -0.777 | -0.035 | -0.849 |
| SkinCon unseen | Qwen | -0.003 | +0.003 | -1.275 | -0.307 | -1.582 |
| SkinCon unseen | MedGemma | +0.009 | +0.007 | -4.459 | -0.199 | -4.642 |
| IU-Xray | Qwen | -0.042 | -0.063 | +0.003 | -0.011 | -0.114 |
| IU-Xray | MedGemma | -0.007 | -0.028 | +0.001 | +0.002 | -0.032 |

Within-concept means give equal weight to each concept with at least one observation of each class. We retain all named concepts and leave undefined entries missing. Seven IU-Xray concepts have only one class here, namely atelectasis, cardiomegaly, enlarged cardiomediastinum, fracture, other pleural abnormality, pneumonia, support devices. Their individual results remain in the signed file. These sparse means have no bootstrap intervals.

| Panel | Family | Scoring rule | Present | Absent | Pooled | Macro present | Macro absent |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Qwen | Polarity only | 50.00 | 50.00 | 74.72 | 50.00 | 50.00 |
| Derm7pt | Qwen | V-PMI | 85.00 | 84.71 | 69.43 | 84.04 | 84.07 |
| Derm7pt | Qwen | Support S | 85.18 | 84.70 | 89.73 | 84.02 | 83.70 |
| Derm7pt | Qwen | Edit E | 74.59 | 70.56 | 65.26 | 74.45 | 69.01 |
| Derm7pt | Qwen | Minimum | 85.18 | 84.70 | 89.73 | 84.02 | 83.75 |
| Derm7pt | MedGemma | Polarity only | 50.00 | 50.00 | 74.72 | 50.00 | 50.00 |
| Derm7pt | MedGemma | V-PMI | 79.69 | 81.93 | 52.76 | 79.13 | 79.10 |
| Derm7pt | MedGemma | Support S | 81.55 | 81.48 | 87.67 | 79.33 | 79.05 |
| Derm7pt | MedGemma | Edit E | 52.97 | 53.99 | 36.66 | 56.26 | 54.63 |
| Derm7pt | MedGemma | Minimum | 81.55 | 76.14 | 85.98 | 79.33 | 73.89 |
| SkinCon | Qwen | Polarity only | 50.00 | 50.00 | 93.53 | 50.00 | 50.00 |
| SkinCon | Qwen | V-PMI | 87.06 | 95.20 | 62.40 | 87.84 | 90.11 |
| SkinCon | Qwen | Support S | 96.33 | 96.26 | 97.95 | 89.96 | 89.83 |
| SkinCon | Qwen | Edit E | 83.61 | 56.29 | 67.22 | 67.46 | 73.33 |
| SkinCon | Qwen | Minimum | 96.30 | 95.39 | 97.07 | 89.93 | 88.05 |
| SkinCon | MedGemma | Polarity only | 50.00 | 50.00 | 93.53 | 50.00 | 50.00 |
| SkinCon | MedGemma | V-PMI | 82.55 | 85.71 | 74.40 | 84.51 | 83.05 |
| SkinCon | MedGemma | Support S | 94.98 | 94.88 | 96.56 | 84.73 | 84.58 |
| SkinCon | MedGemma | Edit E | 76.06 | 63.22 | 70.00 | 67.88 | 72.77 |
| SkinCon | MedGemma | Minimum | 94.51 | 93.48 | 94.93 | 84.26 | 81.51 |
| SkinCon seen | Qwen | Polarity only | 50.00 | 50.00 | 92.53 | 50.00 | 50.00 |
| SkinCon seen | Qwen | V-PMI | 88.11 | 96.16 | 65.75 | 87.70 | 91.02 |
| SkinCon seen | Qwen | Support S | 96.85 | 96.77 | 97.79 | 90.14 | 90.13 |
| SkinCon seen | Qwen | Edit E | 86.44 | 67.57 | 74.32 | 72.24 | 76.07 |
| SkinCon seen | Qwen | Minimum | 96.83 | 96.67 | 97.69 | 90.12 | 90.54 |
| SkinCon seen | MedGemma | Polarity only | 50.00 | 50.00 | 92.53 | 50.00 | 50.00 |
| SkinCon seen | MedGemma | V-PMI | 83.46 | 87.76 | 77.68 | 84.88 | 84.85 |
| SkinCon seen | MedGemma | Support S | 95.86 | 95.68 | 96.49 | 85.08 | 84.66 |
| SkinCon seen | MedGemma | Edit E | 75.43 | 67.87 | 73.23 | 68.56 | 74.24 |
| SkinCon seen | MedGemma | Minimum | 95.31 | 95.18 | 95.64 | 84.81 | 83.76 |
| SkinCon unseen | Qwen | Polarity only | 50.00 | 50.00 | 97.32 | 50.00 | 50.00 |
| SkinCon unseen | Qwen | V-PMI | 87.03 | 83.45 | 49.45 | 88.38 | 86.67 |
| SkinCon unseen | Qwen | Support S | 89.16 | 89.02 | 98.71 | 89.28 | 88.66 |
| SkinCon unseen | Qwen | Edit E | 55.05 | 58.96 | 49.42 | 49.27 | 62.92 |
| SkinCon unseen | Qwen | Minimum | 89.03 | 77.25 | 97.13 | 89.22 | 78.57 |
| SkinCon unseen | MedGemma | Polarity only | 50.00 | 50.00 | 97.32 | 50.00 | 50.00 |
| SkinCon unseen | MedGemma | V-PMI | 82.06 | 70.95 | 60.29 | 83.08 | 76.20 |
| SkinCon unseen | MedGemma | Support S | 82.22 | 83.04 | 97.57 | 83.39 | 84.27 |
| SkinCon unseen | MedGemma | Edit E | 67.76 | 69.92 | 64.61 | 65.28 | 67.17 |
| SkinCon unseen | MedGemma | Minimum | 82.55 | 75.40 | 92.93 | 82.19 | 72.95 |
| IU-Xray | Qwen | Polarity only | 50.00 | 50.00 | 91.60 | 50.00 | 50.00 |
| IU-Xray | Qwen | V-PMI | 95.33 | 90.35 | 96.08 | 66.45 | 67.26 |
| IU-Xray | Qwen | Support S | 96.59 | 96.72 | 99.33 | 83.72 | 87.11 |
| IU-Xray | Qwen | Edit E | 42.44 | 97.16 | 94.12 | 63.32 | 71.55 |
| IU-Xray | Qwen | Minimum | 96.05 | 96.57 | 99.22 | 88.87 | 81.43 |
| IU-Xray | MedGemma | Polarity only | 50.00 | 50.00 | 91.60 | 50.00 | 50.00 |
| IU-Xray | MedGemma | V-PMI | 94.44 | 90.82 | 96.55 | 84.68 | 85.41 |
| IU-Xray | MedGemma | Support S | 97.35 | 97.73 | 99.48 | 82.86 | 83.45 |
| IU-Xray | MedGemma | Edit E | 82.15 | 94.04 | 97.66 | 58.35 | 67.34 |
| IU-Xray | MedGemma | Minimum | 97.26 | 97.76 | 99.45 | 83.85 | 80.67 |

**What this identifies.** The cap provides no pooled point gain over S on these panels. Replacing the entire process reward during learning is a separate experiment. These fixed-score comparisons cannot isolate a training benefit or cost from removing the editor. Comparing with a verifier from a different family would not isolate that contribution either.

### A1, A3 and A4. Three kinds of intervention

On the archived Derm7pt checklist, gray-contrast decoding reduced specificity for all four policies. Positive F1 can rise at the same time. Each count is a transition among the same 2,066 reference negatives. The base is the matched clean decoding path. This is evidence for an operating-point change under a particular decoder. It does not prove a theorem about AUC.

| Policy | Lost true negatives | Gained true negatives | Clean specificity | Gray contrast specificity | Clean Pos F1 | Gray contrast Pos F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_sft | 393 | 0 | 97.48 | 78.46 | 46.89 | 61.58 |
| mg4_sft | 438 | 0 | 93.56 | 72.36 | 48.45 | 58.97 |
| q9_outcome | 125 | 0 | 89.11 | 83.06 | 61.99 | 65.86 |
| mg4_outcome | 117 | 0 | 91.14 | 85.48 | 54.46 | 58.90 |

The [spatial checks](TASK-009_grounding_maps.md) use region-positive queries. In the external review, the center point outperformed the first attention maximum on the full set, whereas a half-peak box had higher mean IoU than a whole-image box. They test different localization claims. No example heat map validates the absence of a finding. The probe, editor with a training-image bank, frozen reader and direct policy each see different inputs. Holdout of a concept from the editor supervision does not imply no exposure for every probe or teacher.

We also completed the [reciprocal input exchange](TASK-013_reciprocal.md) after the external review. The table below reverses the reference direction in that log to show full minus Step. On cases both originally diagnosed correctly, both decoders processed each identical pair of cited and placebo edits. The outcome is the reduction in reference-diagnosis probability after the cited edit minus the corresponding reduction after the placebo. Source averages over decoders. Decoder averages over the two sources. Their sum equals the diagonal difference. Changing the names of both levels leaves the interaction sign unchanged.

| Family | Cases | Own inputs and decoder | Input source | Decoder | Interaction |
| --- | ---: | ---: | ---: | ---: | ---: |
| Qwen | 293 | +5.48 [+2.78, +8.28] | +4.37 [+1.81, +7.01] | +1.11 [+0.50, +1.76] | -0.22 [-1.34, +0.91] |
| MedGemma | 259 | +6.01 [+2.74, +9.43] | +3.85 [+1.75, +6.04] | +2.17 [-0.41, +4.79] | -0.50 [-2.52, +1.55] |

A substantial part of the original visual contrast tracks which edits were chosen. The fixed-input gap is positive on Qwen against Step. Its interval includes zero on MedGemma. The [prior comparison with Outcome](TASK-012_faithfulness_audit.md) had fixed-input intervals crossing zero on both backbones. The text test inverts all eligible observation signs, the visual comparison edits the first eligible cited criterion, and the training bonus acts on a highest-scoring first mention. Do not present these as equivalent interventions. Evidence choice includes concept, direction, difficulty and magnitude. A change in diagnosis does not identify an indispensable reasoning step.

### B1 to B4. Three replication streams and who gets mentioned

Here are the [existing three matched Qwen pairs](TASK-005_three_seeds.md) for all 13 clinical columns. Each of the first three columns of results compares CausalDDx to Outcome. The means give each seed equal weight. The last interval resamples both cases and matched training streams using the archived clinical procedure. The three streams share the same prompt order. Neither the paired design nor a case bootstrap supplies more independent training runs. The DDI V–VI malignant denominator is 48. These results do not establish safety or a stable gain across training runs.

| Panel | Metric | 2027 Δ | 2028 Δ | 2029 Δ | Full mean | Outcome mean | Mean Δ and 95% interval |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | BAcc | +3.531 | -2.662 | -3.601 | 57.23 | 58.14 | -0.91 [-5.91, +3.64] |
| Derm7pt | Mel. Sens. | +1.980 | -3.960 | +0.000 | 62.38 | 63.04 | -0.66 [-4.95, +3.30] |
| Derm7pt findings | Pos F1 | -4.225 | -4.601 | -3.255 | 57.49 | 61.52 | -4.03 [-6.32, -1.92] |
| Derm7pt findings | Neg. Spec. | +4.211 | +4.066 | +3.146 | 93.48 | 89.67 | +3.81 [+2.80, +4.85] |
| SkinCon | Pos F1 | +0.005 | -0.515 | +0.307 | 62.63 | 62.69 | -0.07 [-0.60, +0.43] |
| SkinCon unseen | Pos F1 | +0.730 | +0.191 | +0.574 | 29.59 | 29.09 | +0.50 [-1.25, +2.32] |
| SkinCon | Neg. Spec. | -0.059 | -0.166 | +0.221 | 94.29 | 94.29 | -0.00 [-0.18, +0.20] |
| DDI | BAcc | +0.101 | +0.186 | -0.313 | 64.16 | 64.17 | -0.01 [-2.43, +2.42] |
| DDI-V-VI | Mal. Sens. | -8.333 | -14.583 | -6.250 | 49.31 | 59.03 | -9.72 [-20.74, +0.76] |
| Fitzpatrick17k | BAcc | +0.600 | +0.600 | -1.133 | 78.17 | 78.14 | +0.02 [-1.27, +1.24] |
| MedThinkVQA | Acc | +1.806 | +0.556 | +2.500 | 45.19 | 43.56 | +1.62 [+0.05, +3.38] |
| IU-Xray | Pos F1 | +0.000 | -2.400 | +1.187 | 86.82 | 87.23 | -0.40 [-3.22, +1.72] |
| IU-Xray | Neg. Spec. | +0.000 | +0.000 | +0.000 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |

**New coverage audit.** Full, Outcome and Step denote CausalDDx, Outcome-GRPO and Step-Label-GRPO. Each policy emits 1,185 observation tags on the same 395 cases. The original precision denominator includes every mapped occurrence. Repetitions remain counted here. There were no conflicting signs on the same case and criterion, malformed tags, ambiguous tags or body-only matches. A pattern is the sequence of criterion names ignoring sign, with identifiers for failed mapping. The negative-only count uses every signed tag, including unmapped tags.

| Policy and seed | Mapped | Supported | Precision | Unmapped | Repeats | Negative only | Patterns | Largest pattern |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Full 2027 | 1185 | 1023 | 86.33 | 0 | 0 | 305 | 1 | 395 |
| Qwen Outcome 2027 | 1185 | 934 | 78.82 | 0 | 0 | 190 | 15 | 127 |
| Qwen Full 2028 | 1185 | 1026 | 86.58 | 0 | 0 | 306 | 1 | 395 |
| Qwen Outcome 2028 | 1185 | 918 | 77.47 | 0 | 0 | 205 | 9 | 144 |
| Qwen Full 2029 | 1185 | 1027 | 86.67 | 0 | 0 | 299 | 1 | 395 |
| Qwen Outcome 2029 | 1185 | 910 | 76.79 | 0 | 0 | 210 | 9 | 141 |
| MedGemma Full 2027 | 1042 | 893 | 85.70 | 143 | 1 | 230 | 4 | 243 |
| MedGemma Outcome 2027 | 1185 | 946 | 79.83 | 0 | 4 | 251 | 12 | 241 |
| Qwen Step 2027 | 1185 | 965 | 81.43 | 0 | 0 | 178 | 3 | 384 |
| MedGemma Step 2027 | 1185 | 993 | 83.80 | 0 | 0 | 277 | 3 | 313 |

All three Qwen full-policy runs emit the same three criteria in the same order in every case. These are dotted or linear irregular vessels, blue-whitish veil, atypical pigment network. The MedGemma full policy has the most unmapped tags in this comparison. No inference about the correctness of unmapped text follows from these annotations.

**Position counts.** Every case has seven opportunities. Deduplicated, unambiguous statements count as correct or wrong on each position, with omissions recorded separately. Correct and wrong refer to checklist labels. A zero checklist label is not proof of clinical exclusion. The independent direct question uses a structured first answer, keeping invalid responses as errors. The final two columns count direct successes on omitted positions and on positions assigned the opposite sign in the diagnosis explanation. They describe output sensitivity to the question. A direct response is not evidence about a hidden mental state.

| Policy and seed | Truth | N | Stated correctly | Stated wrongly | Omitted | Direct correct | Direct invalid | Correct if asked on omissions | Correct if asked on errors |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Full 2027 | positive | 699 | 70 | 128 | 501 | 339 | 0 | 267 | 5 |
| Qwen Full 2027 | negative | 2066 | 953 | 34 | 1079 | 1930 | 0 | 974 | 10 |
| Qwen Outcome 2027 | positive | 699 | 222 | 151 | 326 | 414 | 0 | 171 | 32 |
| Qwen Outcome 2027 | negative | 2066 | 712 | 100 | 1254 | 1843 | 0 | 1138 | 13 |
| Qwen Full 2028 | positive | 699 | 71 | 127 | 501 | 330 | 0 | 257 | 5 |
| Qwen Full 2028 | negative | 2066 | 955 | 32 | 1079 | 1942 | 0 | 992 | 3 |
| Qwen Outcome 2028 | positive | 699 | 207 | 185 | 307 | 406 | 0 | 163 | 39 |
| Qwen Outcome 2028 | negative | 2066 | 711 | 82 | 1273 | 1858 | 0 | 1152 | 17 |
| Qwen Full 2029 | positive | 699 | 74 | 124 | 501 | 340 | 0 | 265 | 4 |
| Qwen Full 2029 | negative | 2066 | 953 | 34 | 1079 | 1922 | 0 | 981 | 4 |
| Qwen Outcome 2029 | positive | 699 | 200 | 196 | 303 | 396 | 0 | 164 | 46 |
| Qwen Outcome 2029 | negative | 2066 | 710 | 79 | 1277 | 1857 | 0 | 1160 | 9 |
| MedGemma Full 2027 | positive | 699 | 150 | 88 | 461 | 302 | 0 | 167 | 4 |
| MedGemma Full 2027 | negative | 2066 | 742 | 61 | 1263 | 1914 | 0 | 1157 | 18 |
| MedGemma Outcome 2027 | positive | 699 | 125 | 143 | 431 | 328 | 0 | 217 | 5 |
| MedGemma Outcome 2027 | negative | 2066 | 818 | 95 | 1153 | 1884 | 0 | 1035 | 33 |
| Qwen Step 2027 | positive | 699 | 175 | 99 | 425 | 398 | 0 | 224 | 8 |
| Qwen Step 2027 | negative | 2066 | 790 | 121 | 1155 | 1841 | 0 | 1050 | 20 |
| MedGemma Step 2027 | positive | 699 | 77 | 133 | 489 | 242 | 0 | 175 | 3 |
| MedGemma Step 2027 | negative | 2066 | 916 | 59 | 1091 | 1957 | 0 | 1021 | 21 |

Paired changes below use CausalDDx minus each comparator. The last two changes are in counts explicitly stated with the correct sign divided by **all** 699 positive positions or 2,066 negative positions. These describe how much supported content is volunteered. A silent response neither asserts nor denies that finding. These fractions are coverage diagnostics and do not replace clinical sensitivity, specificity or the original precision. We resampled cases within diagnosis 10,000 times with seed 2027 for each contrast.

| Full policy | Comparator | Precision Δ | Correct positives / all positives Δ | Correct negatives / all negatives Δ |
| --- | --- | ---: | ---: | ---: |
| Qwen Full 2027 | Qwen Outcome 2027 | +7.51 [+5.15, +9.96] | -21.75 [-24.58, -19.01] | +11.67 [+10.26, +13.10] |
| Qwen Full 2028 | Qwen Outcome 2028 | +9.11 [+6.50, +11.73] | -19.46 [-22.41, -16.64] | +11.81 [+10.19, +13.51] |
| Qwen Full 2029 | Qwen Outcome 2029 | +9.87 [+7.34, +12.32] | -18.03 [-20.84, -15.31] | +11.76 [+10.15, +13.39] |
| MedGemma Full 2027 | MedGemma Outcome 2027 | +5.87 [+3.39, +8.41] | +3.58 [+0.15, +6.96] | -3.68 [-5.10, -2.26] |
| Qwen Full 2027 | Qwen Step 2027 | +4.89 [+2.78, +7.00] | -15.02 [-17.57, -12.59] | +7.89 [+6.72, +9.09] |
| MedGemma Full 2027 | MedGemma Step 2027 | +1.90 [-0.07, +3.83] | +10.44 [+7.85, +13.05] | -8.42 [-9.45, -7.41] |

We then used the same case draw for all three Qwen pairs, comparing to Outcome only. In the final column we additionally resampled three paired seeds with replacement using the archived stream seed 2028. The 395 cases never become 1,185 independent cases. The three paired precision changes are positive, with a reduction in supported positive coverage and an increase in supported negative coverage on all three streams. On MedGemma the coverage changes go the other way. Detailed location counts below include all seven criteria regardless of frequency.

| Description | 2027 Δ | 2028 Δ | 2029 Δ | Mean Δ, cases | Mean Δ, cases and streams |
| --- | ---: | ---: | ---: | ---: | ---: |
| Precision | +7.511 | +9.114 | +9.873 | +8.83 [+6.55, +11.11] | +8.83 [+6.24, +11.39] |
| Explicitly supported positives / reference positives | -21.745 | -19.456 | -18.026 | -19.74 [-22.21, -17.36] | -19.74 [-22.94, -16.67] |
| Explicitly supported negatives / reference negatives | +11.665 | +11.810 | +11.762 | +11.75 [+10.33, +13.23] | +11.75 [+10.28, +13.27] |

Criterion key in the same order as the fixed checklist.

| Index | Criterion |
| --- | --- |
| 1 | atypical pigment network |
| 2 | blue-whitish veil |
| 3 | dotted or linear irregular vessels |
| 4 | irregular pigmentation |
| 5 | irregular streaks |
| 6 | irregular dots or globules |
| 7 | regression structures |

P and N denote the true class. Right, wrong and omitted refer to the diagnosis explanation, direct to a correct answer on a direct question. The underlying file includes the full cross-tabulation of all four spontaneous states and three direct outcomes.

| Policy and seed | Index | P | P right | P wrong | P omitted | P direct | N | N right | N wrong | N omitted | N direct |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Full 2027 | 1 | 93 | 23 | 70 | 0 | 24 | 302 | 284 | 18 | 0 | 290 |
| Qwen Full 2027 | 2 | 75 | 47 | 28 | 0 | 48 | 320 | 304 | 16 | 0 | 302 |
| Qwen Full 2027 | 3 | 30 | 0 | 30 | 0 | 0 | 365 | 365 | 0 | 0 | 364 |
| Qwen Full 2027 | 4 | 124 | 0 | 0 | 124 | 51 | 271 | 0 | 0 | 271 | 254 |
| Qwen Full 2027 | 5 | 94 | 0 | 0 | 94 | 44 | 301 | 0 | 0 | 301 | 278 |
| Qwen Full 2027 | 6 | 177 | 0 | 0 | 177 | 106 | 218 | 0 | 0 | 218 | 188 |
| Qwen Full 2027 | 7 | 106 | 0 | 0 | 106 | 66 | 289 | 0 | 0 | 289 | 254 |
| Qwen Outcome 2027 | 1 | 93 | 25 | 28 | 40 | 42 | 302 | 201 | 21 | 80 | 272 |
| Qwen Outcome 2027 | 2 | 75 | 55 | 20 | 0 | 57 | 320 | 276 | 36 | 8 | 283 |
| Qwen Outcome 2027 | 3 | 30 | 0 | 0 | 30 | 0 | 365 | 7 | 0 | 358 | 363 |
| Qwen Outcome 2027 | 4 | 124 | 28 | 40 | 56 | 65 | 271 | 56 | 2 | 213 | 249 |
| Qwen Outcome 2027 | 5 | 94 | 0 | 0 | 94 | 47 | 301 | 0 | 1 | 300 | 273 |
| Qwen Outcome 2027 | 6 | 177 | 113 | 63 | 1 | 123 | 218 | 172 | 40 | 6 | 174 |
| Qwen Outcome 2027 | 7 | 106 | 1 | 0 | 105 | 80 | 289 | 0 | 0 | 289 | 229 |
| Qwen Full 2028 | 1 | 93 | 20 | 73 | 0 | 20 | 302 | 292 | 10 | 0 | 290 |
| Qwen Full 2028 | 2 | 75 | 51 | 24 | 0 | 53 | 320 | 298 | 22 | 0 | 296 |
| Qwen Full 2028 | 3 | 30 | 0 | 30 | 0 | 0 | 365 | 365 | 0 | 0 | 364 |
| Qwen Full 2028 | 4 | 124 | 0 | 0 | 124 | 53 | 271 | 0 | 0 | 271 | 252 |
| Qwen Full 2028 | 5 | 94 | 0 | 0 | 94 | 39 | 301 | 0 | 0 | 301 | 284 |
| Qwen Full 2028 | 6 | 177 | 0 | 0 | 177 | 103 | 218 | 0 | 0 | 218 | 191 |
| Qwen Full 2028 | 7 | 106 | 0 | 0 | 106 | 62 | 289 | 0 | 0 | 289 | 265 |
| Qwen Outcome 2028 | 1 | 93 | 10 | 24 | 59 | 36 | 302 | 118 | 11 | 173 | 280 |
| Qwen Outcome 2028 | 2 | 75 | 14 | 10 | 51 | 54 | 320 | 121 | 5 | 194 | 289 |
| Qwen Outcome 2028 | 3 | 30 | 0 | 0 | 30 | 2 | 365 | 0 | 0 | 365 | 359 |
| Qwen Outcome 2028 | 4 | 124 | 34 | 90 | 0 | 60 | 271 | 261 | 4 | 6 | 254 |
| Qwen Outcome 2028 | 5 | 94 | 20 | 13 | 61 | 48 | 301 | 48 | 6 | 247 | 268 |
| Qwen Outcome 2028 | 6 | 177 | 129 | 48 | 0 | 134 | 218 | 163 | 55 | 0 | 168 |
| Qwen Outcome 2028 | 7 | 106 | 0 | 0 | 106 | 72 | 289 | 0 | 1 | 288 | 240 |
| Qwen Full 2029 | 1 | 93 | 19 | 74 | 0 | 17 | 302 | 293 | 9 | 0 | 294 |
| Qwen Full 2029 | 2 | 75 | 55 | 20 | 0 | 58 | 320 | 295 | 25 | 0 | 284 |
| Qwen Full 2029 | 3 | 30 | 0 | 30 | 0 | 0 | 365 | 365 | 0 | 0 | 363 |
| Qwen Full 2029 | 4 | 124 | 0 | 0 | 124 | 55 | 271 | 0 | 0 | 271 | 254 |
| Qwen Full 2029 | 5 | 94 | 0 | 0 | 94 | 44 | 301 | 0 | 0 | 301 | 273 |
| Qwen Full 2029 | 6 | 177 | 0 | 0 | 177 | 107 | 218 | 0 | 0 | 218 | 187 |
| Qwen Full 2029 | 7 | 106 | 0 | 0 | 106 | 59 | 289 | 0 | 0 | 289 | 267 |
| Qwen Outcome 2029 | 1 | 93 | 25 | 42 | 26 | 33 | 302 | 241 | 17 | 44 | 281 |
| Qwen Outcome 2029 | 2 | 75 | 28 | 2 | 45 | 59 | 320 | 92 | 8 | 220 | 284 |
| Qwen Outcome 2029 | 3 | 30 | 0 | 0 | 30 | 2 | 365 | 0 | 0 | 365 | 358 |
| Qwen Outcome 2029 | 4 | 124 | 25 | 94 | 5 | 50 | 271 | 198 | 4 | 69 | 259 |
| Qwen Outcome 2029 | 5 | 94 | 1 | 2 | 91 | 44 | 301 | 6 | 2 | 293 | 274 |
| Qwen Outcome 2029 | 6 | 177 | 121 | 56 | 0 | 130 | 218 | 171 | 47 | 0 | 166 |
| Qwen Outcome 2029 | 7 | 106 | 0 | 0 | 106 | 78 | 289 | 2 | 1 | 286 | 235 |
| MedGemma Full 2027 | 1 | 93 | 0 | 0 | 93 | 12 | 302 | 0 | 0 | 302 | 297 |
| MedGemma Full 2027 | 2 | 75 | 41 | 34 | 0 | 44 | 320 | 297 | 23 | 0 | 300 |
| MedGemma Full 2027 | 3 | 30 | 1 | 29 | 0 | 0 | 365 | 364 | 1 | 0 | 365 |
| MedGemma Full 2027 | 4 | 124 | 1 | 0 | 123 | 48 | 271 | 7 | 0 | 264 | 250 |
| MedGemma Full 2027 | 5 | 94 | 0 | 0 | 94 | 44 | 301 | 0 | 0 | 301 | 267 |
| MedGemma Full 2027 | 6 | 177 | 107 | 25 | 45 | 107 | 218 | 74 | 37 | 107 | 181 |
| MedGemma Full 2027 | 7 | 106 | 0 | 0 | 106 | 47 | 289 | 0 | 0 | 289 | 254 |
| MedGemma Outcome 2027 | 1 | 93 | 0 | 0 | 93 | 14 | 302 | 14 | 0 | 288 | 296 |
| MedGemma Outcome 2027 | 2 | 75 | 0 | 0 | 75 | 42 | 320 | 0 | 0 | 320 | 297 |
| MedGemma Outcome 2027 | 3 | 30 | 0 | 30 | 0 | 0 | 365 | 355 | 0 | 10 | 365 |
| MedGemma Outcome 2027 | 4 | 124 | 59 | 65 | 0 | 57 | 271 | 238 | 27 | 6 | 244 |
| MedGemma Outcome 2027 | 5 | 94 | 4 | 0 | 90 | 54 | 301 | 0 | 2 | 299 | 256 |
| MedGemma Outcome 2027 | 6 | 177 | 28 | 6 | 143 | 117 | 218 | 5 | 14 | 199 | 168 |
| MedGemma Outcome 2027 | 7 | 106 | 34 | 42 | 30 | 44 | 289 | 206 | 52 | 31 | 258 |
| Qwen Step 2027 | 1 | 93 | 55 | 38 | 0 | 52 | 302 | 261 | 41 | 0 | 261 |
| Qwen Step 2027 | 2 | 75 | 48 | 27 | 0 | 51 | 320 | 291 | 29 | 0 | 290 |
| Qwen Step 2027 | 3 | 30 | 0 | 0 | 30 | 10 | 365 | 0 | 0 | 365 | 348 |
| Qwen Step 2027 | 4 | 124 | 0 | 0 | 124 | 35 | 271 | 0 | 0 | 271 | 259 |
| Qwen Step 2027 | 5 | 94 | 0 | 0 | 94 | 47 | 301 | 0 | 0 | 301 | 273 |
| Qwen Step 2027 | 6 | 177 | 0 | 0 | 177 | 132 | 218 | 0 | 0 | 218 | 170 |
| Qwen Step 2027 | 7 | 106 | 72 | 34 | 0 | 71 | 289 | 238 | 51 | 0 | 240 |
| MedGemma Step 2027 | 1 | 93 | 0 | 0 | 93 | 4 | 302 | 1 | 0 | 301 | 301 |
| MedGemma Step 2027 | 2 | 75 | 36 | 38 | 1 | 34 | 320 | 300 | 20 | 0 | 307 |
| MedGemma Step 2027 | 3 | 30 | 0 | 30 | 0 | 0 | 365 | 365 | 0 | 0 | 365 |
| MedGemma Step 2027 | 4 | 124 | 0 | 0 | 124 | 26 | 271 | 0 | 0 | 271 | 263 |
| MedGemma Step 2027 | 5 | 94 | 0 | 0 | 94 | 46 | 301 | 0 | 0 | 301 | 270 |
| MedGemma Step 2027 | 6 | 177 | 0 | 0 | 177 | 98 | 218 | 0 | 0 | 218 | 188 |
| MedGemma Step 2027 | 7 | 106 | 41 | 65 | 0 | 34 | 289 | 250 | 39 | 0 | 263 |

**Scope of the supervised control.** The [26 clinical comparisons](TASK-013_steplabel_control.md) yield three in favor of Full and four in favor of Step after a single Holm correction. The other 19 do not establish equivalence. The arms change the evidence score, gate rule and flip bonus together. Outcome also differs in risk and parent credit. It is a bundled comparator even when plotted at zero process weight. Interpret neither as a single removal of the verifier. Matched component contrasts can separately examine gating conditional on no flip.

### B5 and C1. Inference cost, transfer and splits

Use [same-policy voting](TASK-005_vote_shifts.md) at the same sample count to isolate vote weighting. Higher results relative to a differently trained policy can combine sampling, training and voting effects. The verifier adds compute. Aggregate allocated GPU-hours in the [resource report](TASK-005_resources.md) cannot establish per-patient latency. Keep [the raw and structured transfer results](TASK-012_horizontal_and_ood.md) together with invalid-answer counts. A format effect does not by itself exclude other changes.

The [development screen](TASK-005_development_screen.md) and [exposure checks](TASK-013_exposure.md) operate on available identifiers, exact fingerprints and prespecified candidate links. They cannot establish patient disjointness without patient identifiers. Retain the full sample as the original analysis. Keep the screened subset as a sensitivity analysis, with no change of threshold, training or voting parameters.

### C2 and C3. Reward calibration and parser behavior

The first three ratios are the counts of false present claims assigned positive scores among false present claims with binary labels. They come from the [training-fold fit](TASK-005_v4_calibration.md), [generated policy responses](TASK-005_on_policy.md) and [SkinCon format breakdown](TASK-005_drift.md). Counts change with the distribution of policy outputs. The fourth through sixth columns cover Derm1M, where no matching binary checklist supervision is available. A model can score an observation without verifying its factual accuracy. A gate activation records an optimization decision.

| Family | Fit | Policy | Policy SkinCon | Derm1M replies | With claims | Gated |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen | 647/2737 (23.64%) | 565/2019 (27.98%) | 428/720 (59.44%) | 76800 | 76799 | 4839 |
| MedGemma | 992/4547 (21.82%) | 1033/4697 (21.99%) | 515/1036 (49.71%) | 76800 | 76800 | 7926 |

The fit-time objective does not guarantee a 25% ceiling after the policy changes, particularly for SkinCon. The [step coverage check](TASK-013_steplabel_control.md) establishes access to a score, with one Qwen Derm1M response lacking an observation. It cannot count how many gated examples contain real contradictions. Training and test criteria have different meanings.

In isolated tests, a response containing two answers, an empty observation and a nonempty differential can be valid for the training grammar, with the first answer selected. The structured evaluation parser rejects multiple answers. A reversed attribute order can match the checklist parser while failing the stricter training grammar. Other tests exercise empty bodies, excluded or long names, Unicode token fallback, corrupted byte alignment and multiple tags. No example is used for training or scoring.

In **391,510** structured first responses, including **427,931** observations, no response failed training format or had multiple or missing answers, invalid ordering under our tag-position check, duplicated ddx, empty observation bodies, overlong or empty concept names, unmatched observation tags or more than three observations. One Qwen Outcome diagnosis failed closed-set recognition despite valid training grammar. It stayed in the primary error denominator. The table gives invalid **raw** first responses per panel, then the invalid structured total and number of separately recorded retries. Nothing here attributes a clinical difference to these parser boundaries.

| Policy and seed | Derm7pt | Checklist | SkinCon | DDI | Fitzpatrick | MedThinkVQA | IU-Xray | Structured invalid | Retries |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Full 2027 | 375 | 0 | 0 | 68 | 299 | 685 | 0 | 0 | 0 |
| Qwen Outcome 2027 | 298 | 0 | 0 | 27 | 103 | 637 | 0 | 1 | 1 |
| Qwen Full 2028 | 351 | 0 | 0 | 72 | 360 | 682 | 0 | 0 | 0 |
| Qwen Outcome 2028 | 312 | 0 | 0 | 19 | 83 | 641 | 0 | 0 | 0 |
| Qwen Full 2029 | 343 | 0 | 0 | 65 | 299 | 682 | 0 | 0 | 0 |
| Qwen Outcome 2029 | 315 | 0 | 0 | 22 | 93 | 627 | 0 | 0 | 0 |
| MedGemma Full 2027 | 374 | 0 | 16 | 117 | 489 | 380 | 0 | 0 | 0 |
| MedGemma Outcome 2027 | 390 | 0 | 16 | 175 | 571 | 435 | 0 | 0 | 0 |
| Qwen Step 2027 | 247 | 0 | 0 | 27 | 105 | 623 | 0 | 0 | 0 |
| MedGemma Step 2027 | 390 | 0 | 11 | 204 | 645 | 331 | 0 | 0 | 0 |

We also read all 600 training log entries on each of the ten runs and two historical Qwen ablations. Alignment deficits are in the original observation counts. Aggregate logs cannot distinguish byte failure from concept filtering or an empty body. The three small deficits cannot establish the cause of any accuracy difference. The [large finite gradient on the MedGemma occlusion baseline](TASK-009_mg4_baselines.md) is a separate stability limitation. It remains reported.

| Training run | Observed | Aligned | Gap | Steps with gaps |
| --- | ---: | ---: | ---: | ---: |
| q9_cvc_acl_v4 | 265861 | 265861 | 0 | — |
| q9_outcome_acl_v2 | 243891 | 243891 | 0 | — |
| q9_cvc_acl_v4_s2028 | 266266 | 266266 | 0 | — |
| q9_outcome_acl_v4_s2028 | 244469 | 244469 | 0 | — |
| q9_cvc_acl_v4_s2029 | 263189 | 263188 | 1 | 533 |
| q9_outcome_acl_v4_s2029 | 246440 | 246440 | 0 | — |
| mg4_cvc_acl_v4 | 277919 | 277919 | 0 | — |
| mg4_outcome_acl_v2 | 249770 | 249770 | 0 | — |
| q9_steplabel_acl_v4 | 242950 | 242950 | 0 | — |
| mg4_steplabel_acl_v4 | 251597 | 251597 | 0 | — |
| q9_cvc_noflip_acl_v4 | 255472 | 255471 | 1 | 483 |
| q9_cvc_nogate_acl_v4 | 247345 | 247344 | 1 | 483 |

### C4. Reproduction and audit trail

Code 9daa371d27e461d11dcb5003291c04c6378ac320 adds two read-only analyses and their tests. Use the original ACL cohort in an environment with CPU visibility only, the project root and scripts on the import path and the dependency overlay available. With both repositories synchronized, run each of scripts/review_verifier.py and scripts/review_coverage.py under the project checkpoint guard with the Ops path as the --ops argument. A second run with --replay reads the saved result and requires byte identity. Neither script consumes the new evaluation task.

The verifier analysis checked every seal, both directional margins, all original component AUCs and paired intervals before writing its report. An independent implementation using scikit-learn and separate cluster win counts verified 200 ranking blocks, 100 within-concept means, 40 strict-change counts and 60 bootstrap intervals. Maximum absolute discrepancy was 2.23 × 10⁻¹⁶ or less. The coverage replay checked 27,650 positions, all 391,510 structured first answers and 12 complete logs. A second implementation using explicit case indices and seed draws agreed on all 168 reported numbers checked, including bootstrap endpoints. The second runs matched the saved hashes. No per-case answers are published here.

All 37 new tests passed. In the complete project suite, 1,380 tests passed in the active cohort. Three alternate cohort settings each passed 1,379 and skipped one. All four settings used Python 3.12.0 with the same dependency overlay. Running just the base interpreter omits packages including scikit-learn. The listed versions describe the tested installation. Installing only the minimum versions in the general requirements file does not reproduce this environment.

| Package | Version | Location | Source commit when recorded |
| --- | --- | --- | ---: |
| torch | 2.10.0 | base | — |
| torchvision | 0.25.0 | base | — |
| transformers | 5.5.0.dev0 | base | abc417a4b6cf05e474921449641f2ff0cc93d3dd |
| accelerate | 1.13.0 | base | — |
| peft | 0.18.1 | base | — |
| numpy | 1.26.4 | base | — |
| scipy | 1.17.1 | base | — |
| pillow | 12.1.1 | base | — |
| scikit-learn | 1.6.1 | overlay | — |
| pytest | 9.0.2 | base | — |
| joblib | 1.6.0 | overlay | — |
| threadpoolctl | 3.8.0 | overlay | — |
| safetensors | 0.7.0 | base | — |

The output files are under outputs/controlled_study/external. The two independent checks are server-side verifiers. The comparison programs, unit tests and their source revision are tracked. The supplied SHA-256 values bind the pass records and data artifacts. The original metric ledger is unchanged.

| Evidence | SHA-256 |
| --- | ---: |
| scripts/review_coverage.py | 1ed594a22a9aa47c3eeed415ff4188b1ef5bacb4a2e4b2963d0b603dbea85b69 |
| scripts/review_verifier.py | 04b0609845f6b676a5bd6726a85b2e64c048e6bae10442683d009636ace712a0 |
| tests/test_review_coverage.py | 61408625cf76a9eabb5c5683c70dfb5bb2dac6f1199454b20672748ec27cc2af |
| tests/test_review_verifier.py | 598c46d804daf7bd773d23765c0a2e4947bc41d9ec13655deacd5f25e7d86eea |
| scope_combined | 9a03f8902d494dae3ef8a3f2157287bb449f49859c5902629253d188e77ad101 |
| candidate_external | 58946b0397a4ae9fde6634a79c2c0df8f9228b82f897fd2a36233a948e490ccd |
| story_testdir_figures | 4e0910ed7ac07138ec390af89f20aa4a4a1aeb59bd188a45dfe460a7f7c81ad0 |
| archive_coverage | 8a2525a8d3486c4350ce2668ba203edf5145b0f4a0651f9a306123b6553c9fb8 |
| independent_coverage | a747d52ee70c26bbbea8875b43453f373a40684f4d5fdb9f60495cecb925e7e1 |
| archive_verifier | b5a6c33637e131a0e2f321cb7c52f32ab26a16c43422befe55248b21e23dac1f |
| independent_verifier | fdc9b0602bb3d822d304af75f508000a461480d066082d58c5954a236bfcc838 |
| archive_coverage_replay | 061880637acb8de119c453949f3891330c46d91e8fec57d0200dd59b99a67974 |
| archive_verifier_replay | abf691559dd1ca72400eb10ab65a3286ba13e6565f2729987975033e30d8640e |
| reports/coverage | 1baea7547d2a5b5396f1b7c9e343f1e344423af2817cb0910d5150dd240b60b3 |
| reports/verifier | 1d7ab49bd5e0579b87c785d2308ed534053bcee2e056c01fc2782586ab065098 |
| independent/coverage | 2a1f5b72bbfb5dd8abe872da5fdd37638b2084035e7d1bfd1bda390d4a1a1f36 |
| independent/verifier | 7f2ca954e7e8cfb131d808c51c82da739083f1656b59b518c39848e945a1e277 |
| prop1/summary.json | 56729f3aa588c6d906f7c97a78e3c46d3f036a4df5bff78605ec0f17c685786c |
| v4/seed_summary.json | 828c1e82c000c5cc088f237d4448fc343e323bd36f438ee39f181314460fb924 |
| controlled_study/training/step_coverage.json | 405b4ba80b44b624fba74a563961d9864750605edf52162e324b0e810d32915e |
| mechanism/decoding/scores.json | b86d21f9b17a6c78df6f0d2428e27f8098118f451582b25097db1e9e75cd01af |
| controlled_study/faithfulness/reciprocal/results.json | a6809a2d87c61d4a4d737f71dde9d1f19dfc0dc1b07371d7b9e9a3789c534ce7 |
| v4/calibration/q9.json | de2a08278787e1d6b53b79d4fa2306b96ec6c5c8f8b715c14dea256bb3c3b844 |
| v4/train/q9_cvc_acl_v4_600.json | 26c99634d7825ba989d48c6805def07f910a9e8f650a35f7c224ee4bc81c0fdc |
| v4/train/q9_drift_600.json | 0d90e07fec91da69085d11ec928f4eba2f8393314a408c2de0f30114f0d76604 |
| v4/calibration/mg4.json | 6fb926d126d0a3d24f4785af20d3dff520d6d11e28b9c5f52dba199068534b74 |
| v4/train/mg4_cvc_acl_v4_600.json | ae76ea6ba2645e4ac7b9123086f5157ccece1b29688699c60792d5c2fee6782a |
| v4/train/mg4_drift_600.json | 840da1f22bebc2648a4de9466c758a70533967d3e177de7000f58fc999341527 |
