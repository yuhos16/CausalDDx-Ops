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
