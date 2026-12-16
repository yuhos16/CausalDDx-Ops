# TASK-004 · Verify 56,351 answer-format views for the matched arms

## Verify 56,351 answer-format views for the matched arms · 2026-12-16T06:35:15Z

The matched corpus now covers 56,351 training questions over all 47,688 previously retained cases. Validation is byte-identical across answer-format versions. The paired and single-image feature stores were checked against the original case IDs, views, grid order and projected token values for both backbones.

| Target | Questions | Details |
| --- | ---: | --- |
| Disease | 29,041 | Named diagnoses, including official Derm7pt training cases |
| Risk | 7,093 | 5,227 benign and 1,866 malignant labels from the source ontology |
| Choice | 9,117 | Options A through E drawn from retained training labels |
| Finding | 11,100 | 3,298 positive and 7,802 explicit negative findings |

The answer-format layer lives under the locked paired corpus. It excludes held-out concepts and their derived word forms, has no access to test labels and uses no additional images. The trace checker recovered all supervised targets. Generated invalid rates will be reported separately with all errors retained. The 697 validation cases include 182 paired examples with 1,274 checklist questions. Four cohort settings each passed 257 tests. See [versioned preparation and checks](https://github.com/yuhos16/CausalDDx/blob/main/docs/ACL_CORPUS.md).

## Verify both tokenizer mappings and inventory the independent calibration subset · 2026-12-16T07:12:54Z

The ACL training views are in `/225045038/CausalDDx/data/corpus_derm7pt_v1/acl_v1`. The 47,688 source cases yield 56,351 questions. These include 29,041 diagnostic, 7,093 explicit benign/malignant, 9,117 choice and 11,100 present/absent responses. All four views use training sources only. The 697 development records retain the parent split. The parent cohort and its sealed manifests are unchanged.

| Artifact | SHA-256 |
| --- | --- |
| Training | eaae2a153d1492d0cc0eae2474eecdb58210b2be6cabb584dc1d29365e0148ea |
| Validation | fa441d1491b7624909fb568425778ca69a0929ffaa023283d06c1fdcc55087ee |
| COCO128 archive | 61e5e3028863d8ffc3b81d6a514603954889f0edd5e4b44c4ce60b2da99aeb8e |
| COCO128 manifest | 4cc53f2e9209fd1b0c64d24ede918a10b832247d7a4a9e9b162c12a642b1c189 |

[COCO128](https://docs.ultralytics.com/datasets/detect/coco128/) is an independent natural-scene head-selection set for [VGRefine](https://arxiv.org/html/2603.14323v1). It is linked at `/225045038/CausalDDx/data/COCO128`. All 128 images and 941 boxes were verified. The earlier count of 129 text files included README.txt. Exactly 128 files are box annotations. The loader converts the single grayscale image to RGB in memory.

The executor replayed a deterministic sample of 2,966 training trajectories using each tokenizer. Both mapped 4,884 of 4,884 nonempty findings to sampled token ranges. The training-only clinical lookup accepts the correct answer on all 56,351 prompts. These are interface checks. Generated responses receive separate measured diagnostics.

Verified local step 3 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0000003`.

## Keep unconstrained coverage and additional label decisions distinct · 2026-12-16T07:16:18Z

The first structured generation is the primary endpoint. Invalid answers stay in its denominator as errors. We will also report an explicitly separate constrained-decision endpoint for the matched language policies. All settings are fixed before SFT test generation.

In the secondary condition only, an unrecognized structured answer triggers a direct second decision from the identical prompt and image, with the assistant answer tag already open. Decoding chooses the highest-probability allowed label branch. All labels in each task have distinct first tokens on both local tokenizers and round-trip to the label vocabulary. The 720 MedThinkVQA input prompts each contain A through E. No answer keys enter either pass. All valid first answers remain unchanged regardless of correctness. We will record the number of direct retries. This conditional coverage cannot establish first-pass compliance. Stochastic voting uses original samples only.

Replayed 273 automated tests in each of four cohort settings. The protocol and inference implementation are in [ACL_POLICY.md](https://github.com/yuhos16/CausalDDx/blob/main/docs/ACL_POLICY.md).

Verified local step 200 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0000200`.
