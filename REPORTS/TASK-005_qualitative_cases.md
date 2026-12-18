# TASK-005 · Structured trace contrasts

## Audit annotated negatives and failure patterns from saved v4 answers · 2026-12-18T00:22:34Z

Completed after TASK-007 as specified in FEEDBACK/007. The first 818 rows still match the signed v4 ledger digest. This audit uses no new generation.

Among 2,066 annotated negative checklist entries, v4 corrected 234 explicit false positives from Occlusion and made 0 switches in the reverse direction. Outcome was already correct in 146 of the recoveries. On 699 positive entries v4 lost 175 correct answers relative to Occlusion and gained 0.

### Derm7pt · verified negative findings

Outcome, Occlusion and Qwen v4 reached specificities of 89.21%, 82.09% and 93.42%. The most frequent restored pattern was **irregular streaks**. On 43 negative entries the structured answers were absent, present and absent in that order. Of these, 0 also had the same finding marked absent in a v4 diagnostic trace meeting Joint. Each criterion occurs once per case.

| Criterion | Negatives | Corrected | Reverse | Restored | Also in valid Joint |
| --- | ---: | ---: | ---: | ---: | ---: |
| atypical pigment network | 302 | 38 | 0 | 19 | 11 |
| blue-whitish veil | 320 | 21 | 0 | 3 | 2 |
| dotted or linear irregular vessels | 365 | 17 | 0 | 16 | 7 |
| irregular dots or globules | 218 | 38 | 0 | 24 | 0 |
| irregular pigmentation | 271 | 37 | 0 | 32 | 0 |
| irregular streaks | 301 | 51 | 0 | 43 | 0 |
| regression structures | 289 | 32 | 0 | 9 | 0 |

The corrected column counts a change from present under Occlusion to absent under v4. Reverse counts the opposite change. Restored additionally requires Outcome to have answered correctly. The final column is a subset of restored. The number of negative questions with an invalid decision in any arm was 0. Joint also requires a correct diagnosis and at least three distinct supported findings without contradiction. Across **all** diagnostic traces the three methods explicitly cited 222, 16 and 70 of 699 positives. Stronger specificity can coincide with omitted positive evidence.

In the separate free diagnosis prompt, **8 cases** showed the same contrast on blue-whitish veil. Occlusion explicitly cited presence, while v4 correctly cited absence and met Joint. Of these, 4 also changed the direct checklist response from present to absent. These counts are compatible with the error pattern in Proposition 1. They do not measure the blank-image probability required by the proposition.

On the direct positive questions the correct counts were 414, 514 and 339 of 699 for Outcome, Occlusion and v4. Together with 223, 370 and 136 false positives, these yield positive F1 scores of 61.98%, 64.94% and 57.75%. The loss of sensitivity matters when interpreting the specificity gain.

### MedThinkVQA · option changes and model evidence

All 2,160 first-answer traces across the three arms passed the format check. None explicitly cited an absent concept. The accuracy improvements on this panel therefore supply no direct evidence for pertinent-negative verification. Of 720 questions, 17 were answered incorrectly by Occlusion and correctly by v4. 5 of these restored an already correct Outcome response. 9 changed from correct to incorrect. The following counts require a structurally valid trace for the stated evidence.

| Answer pattern | Questions | Outcome cites absence | Occlusion cites absence | v4 cites absence | New absence in v4 | Same concept flips to absent |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Both controls wrong, v4 correct | 12 | 0 | 0 | 0 | 0 | 0 |
| Only Occlusion wrong | 5 | 0 | 0 | 0 | 0 | 0 |
| Occlusion correct, v4 wrong | 9 | 0 | 0 | 0 | 0 | 0 |
| All correct | 296 | 0 | 0 | 0 | 0 | 0 |

New absence means v4 mentions an absence while the valid Occlusion response mentions none. A flip requires the same normalized concept to be present under Occlusion and absent under v4. Reference labels verify the selected option only. These switches cannot confirm the visual finding itself.

| Draws | Weighted corrections | With negative support | Weighted new errors | With negative support |
| --- | ---: | ---: | ---: | ---: |
| 1 | 0 | 0 | 0 | 0 |
| 2 | 3 | 0 | 6 | 0 |
| 4 | 6 | 0 | 5 | 0 |
| 8 | 5 | 0 | 5 | 0 |
| 16 | 6 | 0 | 6 | 0 |

This separate vote comparison uses the same saved Qwen v4 samples for majority and weighted voting. Support requires a draw for the new winner with both a positive calibrated score on an absence and a positive answer-probability drop when that same observation is edited. It is a model check and does not establish why the vote changed.

### Failure patterns

On 48 malignant DDI V–VI cases, 17 were marked benign by all three Qwen policies. 3 were marked benign only by v4. The last four columns partition false negatives by the signs of cited observations. The annotations establish malignancy and do not validate individual claims.

| Qwen | Detected | Missed | Invalid | Only absent | Only present | Both signs | Incomplete or conflict |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Outcome | 28 | 20 | 0 | 0 | 20 | 0 | 0 |
| Occlusion | 23 | 25 | 0 | 0 | 25 | 0 | 0 |
| v4 | 24 | 24 | 0 | 0 | 24 | 0 | 0 |

The [three-seed comparison](TASK-005_three_seeds.md) separates persistent misses from changes between training streams. Each miss here counts once in the 2027 stream.

On MedGemma's ten unseen SkinCon concepts the 2027 false-positive counts were 211 for Outcome, 794 for v3 and 1184 for v4 out of 6287 annotated negatives. 413 were false positives only under v4. Of the 1184 v4 errors, 199 traces explicitly called the queried concept present, 0 called it absent, 985 omitted the exact concept and 0 were conflicting or incomplete. The largest number of new false positives relative to Outcome occurred on **Bulla**, with 347 new errors and 2 corrections among 631 negatives.

The [training audit](TASK-005_drift.md) and [domain feasibility analysis](TASK-006_v5_calibration.md) document pooled calibration errors and the constraints on alternative fits. They cannot prove the cause of a particular test error. All contrasts here are exploratory summaries of the original structured answers or frozen votes. We selected the example criteria by the largest aggregate counts, breaking ties alphabetically. No case identifiers, images or generated narratives are included.

Local evidence digest c426b7ca43c0096bc6e59ff2e1cd126c5230f4caf11b0262117703216b44c71d. Independent trace overlap and format counts in `outputs/v4/qualitative_overlap.json` have digest 7f6c062d6157c3e0bd61746e98ecf71d09f579cf293d5eb8580dba7e49c53c18.
