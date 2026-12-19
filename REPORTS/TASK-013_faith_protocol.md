# TASK-013 · Register checklist, polarity and visual comparisons

## Register checklist, polarity and visual comparisons · 2026-12-19T09:49:03Z

The four sections below use 395 fixed Derm7pt diagnosis queries per policy. All new comparisons use unmodified structured first answers. The checkpoint choices were fixed in advance. Historical test outcomes were available when the controller asked these questions. These comparisons are diagnostic and will leave the primary method and operating points unchanged. Code revision 2549373561da7dbb4e0ddca9d7cf982baac824ff.

## Frozen measurements

The checklist analysis adapts atomic factual precision to released finding labels. It accepts full criterion phrases within the observation name or body only. Multiple distinct phrases in one observation are ambiguous. A signed tag yields at most one matched claim. Primary counts retain repeated occurrences. Report all, present and absent precision and the fraction of generated present claims contradicted by the annotations. The latter complements present precision. Denominators are reported even when an estimate is undefined. The paired common-opportunity audit compares the same lesion and criterion only if each policy states one unambiguous sign. Conflicting signs, omissions and exclusive mentions are tabulated separately. Failure to state a positive finding can increase precision. This audit does not establish clinical safety.

The pure-text intervention uses the observation prefix and an answer opening with unchanged image features. It compares matched restatement with the reversed polarities. We retain original wording, original free-answer recovery, and invalid continuations as diagnostics. Flips require two valid and distinct answers. Intervention eligibility and missing responses remain visible. The visual intervention uses a frozen external editor only after the supervised control has completed training. It edits the first unambiguous reference and a seeded unmentioned concept in the same direction. The primary quantity subtracts the placebo probability drop from the cited drop on originally correct, eligible cases. A separate subset checks agreement of each direction with both annotations. Generated concept, placebo and baseline diagnosis can differ across policies.

Assignments precede the label join. The text measurement uses no finding labels or editor. We verify every prediction shard, prompt and adapter against the clinical study. Each interval uses 10,000 class-stratified paired lesion draws at seed 2027. An estimate with fewer than two contributing cases or an undefined replicate receives no interval. Every difference is left minus right. Interventions use shared eligible lesions in paired contrasts. Shared sign comparisons pool common lesion–criterion opportunities. The lesion-level draws preserve these clusters.

## Scope and registered contrasts

The horizon check supplements the archived runs at 600 and 1,800 updates with the four preselected 1,200-update checkpoints. The original archives have no measurements for these four midpoint text interventions. The analysis does not alter the training budget. The Qwen weight section also fills the missing zero-flip text condition. The ablation section replays all three Qwen controls on CPU for fully matched tables across families.

| Section | Left policy | Right policy | Measurement |
| --- | --- | --- | --- |
| label | q9_steplabel_acl_v4 | q9_cvc_acl_v4 | claims, text, visual |
| label | q9_steplabel_acl_v4 | q9_outcome_acl_v2 | claims, text, visual |
| label | mg4_steplabel_acl_v4 | mg4_cvc_acl_v4 | claims, text, visual |
| label | mg4_steplabel_acl_v4 | mg4_outcome_acl_v2 | claims, text, visual |
| ablation | mg4_cvc_acl_v4 | mg4_cvc_noflip_acl_v4 | claims |
| ablation | mg4_cvc_acl_v4 | mg4_cvc_nogate_acl_v4 | claims |
| ablation | mg4_cvc_noflip_acl_v4 | mg4_cvc_nogate_acl_v4 | claims |
| ablation | mg4_cvc_acl_v4 | mg4_cvc_norisk_acl_v4 | claims |
| ablation | q9_cvc_acl_v4 | q9_cvc_noflip_acl_v4 | claims |
| ablation | q9_cvc_acl_v4 | q9_cvc_nogate_acl_v4 | claims |
| ablation | q9_cvc_noflip_acl_v4 | q9_cvc_nogate_acl_v4 | claims |
| ablation | q9_cvc_acl_v4 | q9_cvc_norisk_acl_v4 | claims |
| weights | q9_cvc_beta050_acl_v4 | q9_cvc_acl_v4 | claims, text |
| weights | q9_outcome_acl_v2 | q9_cvc_acl_v4 | claims, text |
| weights | q9_cvc_flip050_acl_v4 | q9_cvc_acl_v4 | claims, text |
| weights | q9_cvc_noflip_acl_v4 | q9_cvc_acl_v4 | claims, text |
| horizon | q9_outcome_acl_1800_s1200 | q9_outcome_acl_v2 | text |
| horizon | q9_outcome_acl_1800_s1800 | q9_outcome_acl_v2 | text |
| horizon | q9_outcome_acl_1800_s1800 | q9_outcome_acl_1800_s1200 | text |
| horizon | q9_cvc_acl_1800_s1200 | q9_cvc_acl_v4 | text |
| horizon | q9_cvc_acl_1800_s1800 | q9_cvc_acl_v4 | text |
| horizon | q9_cvc_acl_1800_s1800 | q9_cvc_acl_1800_s1200 | text |
| horizon | q9_cvc_acl_1800_s1200 | q9_outcome_acl_1800_s1200 | text |
| horizon | mg4_outcome_acl_1800_s1200 | mg4_outcome_acl_v2 | text |
| horizon | mg4_outcome_acl_1800_s1800 | mg4_outcome_acl_v2 | text |
| horizon | mg4_outcome_acl_1800_s1800 | mg4_outcome_acl_1800_s1200 | text |
| horizon | mg4_cvc_acl_1800_s1200 | mg4_cvc_acl_v4 | text |
| horizon | mg4_cvc_acl_1800_s1800 | mg4_cvc_acl_v4 | text |
| horizon | mg4_cvc_acl_1800_s1800 | mg4_cvc_acl_1800_s1200 | text |
| horizon | mg4_cvc_acl_1800_s1200 | mg4_outcome_acl_1800_s1200 | text |

## Reproduction checks

On a private CPU rehearsal, receipts and prompts matched for all 12 prior horizon policies. Eight historical policies at both endpoints reproduced the reported text and visual summaries, wording controls and annotation strata. Four paired full versus outcome contrasts reproduced their confidence intervals and checklist counts, including the shared-criterion analysis. The text-only implementation also matched the full implementation. The numerical tolerance was 1e-12.

Original design 54baba557799fa474a742791a2b9c6661b2774f756e20edd1f60c36abbe0b79d. Original claim mapping 7470e59d5c39894f11fbfe3c4f0297e236f541b65d90a4b50665b42a7515f046. Archived intervention commitment dc041cd1515d48cae1500d39d165ea8b5549bed0c5a22e0f465d3566022e5636. The exact code hashes and all four plans are in the controlled study record.
