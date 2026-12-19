# TASK-013 · Prespecify clinical endpoints and paired directions

## Prespecify clinical endpoints and paired directions · 2026-12-19T09:47:56Z

The seven new terminal adapters will use the same generation and scoring protocol. The primary structured analysis counts invalid first answers as errors. Raw prompting and the separately labeled constrained retry are diagnostics. Each contrast uses the left policy minus the right policy across the three protocols. We will keep every estimate regardless of sign. Each 95% interval uses 10,000 paired draws at seed 2027. Judgment of tuning is excluded. Revision 5ec8b474cc2cb1ce159e0bbe69544f169924e4c0.

The registered families compare the supervised step rule with the full and outcome-only policies, isolate the MedGemma component changes, and compare shifted weights with the fixed Qwen policy. At zero process weight the outcome-only baseline omits multiple components. At zero flip weight the matched no-flip policy disables the flip calculation entirely. Both endpoints provide contextual anchors.

| Study arm | Left | Right |
| --- | --- | --- |
| q9_steplabel_acl_v4 | q9_steplabel_acl_v4 | q9_cvc_acl_v4 |
| q9_steplabel_acl_v4 | q9_steplabel_acl_v4 | q9_outcome_acl_v2 |
| mg4_steplabel_acl_v4 | mg4_steplabel_acl_v4 | mg4_cvc_acl_v4 |
| mg4_steplabel_acl_v4 | mg4_steplabel_acl_v4 | mg4_outcome_acl_v2 |
| mg4_cvc_noflip_acl_v4 | mg4_cvc_acl_v4 | mg4_cvc_noflip_acl_v4 |
| mg4_cvc_nogate_acl_v4 | mg4_cvc_acl_v4 | mg4_cvc_nogate_acl_v4 |
| mg4_cvc_nogate_acl_v4 | mg4_cvc_noflip_acl_v4 | mg4_cvc_nogate_acl_v4 |
| mg4_cvc_norisk_acl_v4 | mg4_cvc_acl_v4 | mg4_cvc_norisk_acl_v4 |
| q9_cvc_beta050_acl_v4 | q9_cvc_beta050_acl_v4 | q9_cvc_acl_v4 |
| q9_cvc_beta050_acl_v4 | q9_outcome_acl_v2 | q9_cvc_acl_v4 |
| q9_cvc_flip050_acl_v4 | q9_cvc_flip050_acl_v4 | q9_cvc_acl_v4 |
| q9_cvc_flip050_acl_v4 | q9_cvc_noflip_acl_v4 | q9_cvc_acl_v4 |

Derm7pt diagnoses use class-stratified lesion sampling. Checklist findings share a lesion draw. SkinCon draws share a content group, and IU-Xray findings share a study. We retain the released group or question identifier for the remaining panels. DDI V–VI is a subgroup of DDI. Conditional intervals address case sampling for these fixed models. They do not cover optimization across prompts, test-informed hypotheses, multiple testing or variation across training seeds.

A CPU rehearsal replayed 24 rows for each existing full policy against a separate scikit-learn implementation. The largest absolute discrepancy in the 174 estimates was at most 1.12e-16. Both existing Outcome comparisons also matched their recorded point estimates under each answer protocol. These checks reuse the answer extractor.

### Supervised comparison across all main clinical endpoints

Before producing supervised test responses, we register one supplementary family of 26 two-sided tests of CausalDDx minus Step-Label-GRPO. It contains every Table 1 endpoint on both fixed 600-step backbones. The direction here reverses the earlier supervised contrasts so a positive value favors the full policy. We keep the entire family, including ties, correlated subgroups and differences in either direction. This check leaves decoding, training, pointwise intervals and table membership unchanged.

The working null assumes that the two complete response vectors are exchangeable independently within each analysis unit. It requires more than equality of average scores. Each paired exchange keeps all questions from a lesion, content group, study or other registered unit together. Class counts stay fixed. Positive F1 is recomputed from the exchanged counts. The two-sided tail includes equality. See [Dror et al. on paired tests](https://aclanthology.org/P18-1128/).

We enumerate the full swap distribution if at most 17 units change the sufficient statistics. Otherwise we draw 99,999 independent swaps per test with replacement. Each stream uses seed 2027 followed by the zero-based backbone and endpoint indices in the order below. The [simulated p-value](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.permutation_test.html) includes the observed assignment in both numerator and denominator. Its minimum is 0.00001. See [Phipson and Smyth on sampled permutations](https://pubmed.ncbi.nlm.nih.gov/21044043/). We use [Holm adjustment](https://stat.ethz.ch/R-manual/R-devel/library/stats/help/p.adjust.html) across all 26 tests at a familywise threshold of 0.05. Monte Carlo results near that threshold retain simulation uncertainty.

The analysis conditions on these weights, cases and prompts and covers neither entire-program search nor variation across training seeds. Both full policies were already evaluated. The new supervised outputs are unavailable at registration. The comparison jointly changes step scoring, the gate trigger and the flip term, so it cannot identify the effect of a single switch. Other contrasts remain descriptive.

| Backbone index | Supervised control | Endpoint index | Analysis set | Metric |
| --- | --- | --- | --- | --- |
| 0 | q9_steplabel_acl_v4 | 0 | Derm7pt | bacc |
| 0 | q9_steplabel_acl_v4 | 1 | Derm7pt | mal_sens |
| 0 | q9_steplabel_acl_v4 | 2 | Derm7pt_findings | pos_f1 |
| 0 | q9_steplabel_acl_v4 | 3 | Derm7pt_findings | neg_spec |
| 0 | q9_steplabel_acl_v4 | 4 | SkinCon | pos_f1 |
| 0 | q9_steplabel_acl_v4 | 5 | SkinCon_unseen | pos_f1 |
| 0 | q9_steplabel_acl_v4 | 6 | SkinCon | neg_spec |
| 0 | q9_steplabel_acl_v4 | 7 | DDI | bacc |
| 0 | q9_steplabel_acl_v4 | 8 | DDI-V-VI | mal_sens |
| 0 | q9_steplabel_acl_v4 | 9 | Fitzpatrick17k | bacc |
| 0 | q9_steplabel_acl_v4 | 10 | MedThinkVQA | acc |
| 0 | q9_steplabel_acl_v4 | 11 | IU-Xray | pos_f1 |
| 0 | q9_steplabel_acl_v4 | 12 | IU-Xray | neg_spec |
| 1 | mg4_steplabel_acl_v4 | 0 | Derm7pt | bacc |
| 1 | mg4_steplabel_acl_v4 | 1 | Derm7pt | mal_sens |
| 1 | mg4_steplabel_acl_v4 | 2 | Derm7pt_findings | pos_f1 |
| 1 | mg4_steplabel_acl_v4 | 3 | Derm7pt_findings | neg_spec |
| 1 | mg4_steplabel_acl_v4 | 4 | SkinCon | pos_f1 |
| 1 | mg4_steplabel_acl_v4 | 5 | SkinCon_unseen | pos_f1 |
| 1 | mg4_steplabel_acl_v4 | 6 | SkinCon | neg_spec |
| 1 | mg4_steplabel_acl_v4 | 7 | DDI | bacc |
| 1 | mg4_steplabel_acl_v4 | 8 | DDI-V-VI | mal_sens |
| 1 | mg4_steplabel_acl_v4 | 9 | Fitzpatrick17k | bacc |
| 1 | mg4_steplabel_acl_v4 | 10 | MedThinkVQA | acc |
| 1 | mg4_steplabel_acl_v4 | 11 | IU-Xray | pos_f1 |
| 1 | mg4_steplabel_acl_v4 | 12 | IU-Xray | neg_spec |

### Which training observations can receive supervised credit

We will also tabulate the two logged training streams at the same 19,200 prompt positions per policy. The full policies already have completed training receipts. This is a retrospective support audit. The two new supervised policies will log the same steps, four ranks, eight prompts per rank and eight responses per prompt. The analysis excludes every development and test response.

Each matched key requires an explicit binary label for the same training image or study. Derm1M has positive tags but no entries in the approved three-source binary table. By design it supplies 9,600 prompt visits per policy. We will separate those visits from the other three training sources. We will count only the first archived mention per key in each response and retain repeats separately. The historical method keyed names after HTML decoding, case folding and trimming. The supervised control also normalizes Unicode compatibility characters and internal whitespace. We checked that these key rules agree on the 78,012 approved label names with repetitions across cases. Unrecorded variants of generated names cannot be recovered from their hashes.

Within each source we report absolute counts of archived first mentions, exact label matches by polarity, unpaired scores by sign and responses with no matched annotation. We also align prompt positions with at least one matched claim in the eight sampled responses. The samples themselves can differ. Extra score coverage cannot establish that the scores are correct.
