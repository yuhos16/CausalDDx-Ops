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
