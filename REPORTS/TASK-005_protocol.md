# TASK-005 · Verify archived trace counts and specify the development vote

## Verify archived trace counts and specify the development vote · 2026-12-17T04:44:36Z

An independent CPU replay on the prior four arms matched all archived Joint and true-positive counts. The paired runner keeps every structured first answer and the original splits. The upgraded vote will select one rule per backbone using only 697 development questions before sampling the new test curves.

### Matched evidence replay

| Model | Policy | Joint of 395 | True present of 699 | Responses repeating a concept |
| --- | --- | ---: | ---: | ---: |
| Qwen | Outcome | 162 | 222 | 0 |
| Qwen | CVC v3 | 189 | 63 | 0 |
| MedGemma | Outcome | 144 | 125 | 0 |
| MedGemma | CVC v3 | 0 | 47 | 395 |

For each new arm we verify all 39,151 first-pass question IDs and prefix hashes against its comparator. The clinical report separates direct retries from these first responses. Joint and the two counts are also recorded in a distinct diagnostic row. We will report the direction of both comparisons for Derm7pt balanced accuracy and the previously weak checklist F1, melanoma sensitivity, DDI and positive coverage. The two Qwen ablations are conditional on clean gains over both previous comparators. Mixed results will be shown in full.

### Development-only weighting

The 697 questions cover 182 Derm7pt diagnoses, 323 SkinCon and 192 IU-Xray decisions. There is no MedThinkVQA tuning. Both test tasks use the same selected rule for a given backbone. Sixteen draws per prompt use temperature 0.8 and per-question seeds. For the first occurrence of each normalized concept the frozen reference supplies the signed margin. Apply the existing v4 training calibration. Average within each represented sign, then average the sign means. An extra mention counts once as a −0.5 contribution to the log weight even when polarity changes.

Compute the largest negative magnitude across first mentions. For the predicted answer, measure the positive part of the drop in direct answer sequence probability after flipping each cited concept separately with the locked FiLM editor. Use the actual v4 policy and the original question with an answer prefix, withholding all generated reasoning. Average the drops over distinct first mentions. The score is a sensitivity proxy. It cannot establish that the narrative caused the prediction.

The vote adds exp(eta × balanced mean − gamma_min × largest negative magnitude + gamma_flip × average drop − 0.5 × extra mentions) for each valid answer. No evidence gives a neutral log weight. Invalid answers cast no votes, all-invalid groups fail, and equal mass favors the first valid label. Use eta in {0.5, 1, 2, 4}, gamma_min in {0.25, 0.5, 1, 2}, and gamma_flip in {0, 0.5, 1, 2, 4}. Select by mean development accuracy with equal weight for the three domains and budgets 2, 4, 8 and 16. A tie favors smaller gamma_flip, then gamma_min, then eta. Report the best setting with and without flip and its majority reference. Freeze before evaluating either test curve. At N=1 both same-policy aggregations must agree exactly.

### Matched seeds

Keep all 600 prompt batches in the same order and retain the 2027 Outcome reference. Use the additional Qwen seed pairs 2028 and 2029 for the user's explicit reproducibility request. Report every seed, sample standard deviation and paired differences, including negative comparisons. Three random streams cannot by themselves establish statistical significance.
