# TASK-004 · Training claim replay for q9_pilot_a

## Training claim replay for q9_pilot_a · 2026-12-16T10:21:28Z

This post-update check uses explicit training annotations. No clinical test labels or development scores participate. The policy, pilot ranking and final adapter selection are unaffected. Positive credit for contradicted claims is a failure mode. A missing label cannot establish falsity. Derm1M supplies only positive annotations. The AUC excludes unknowns and gives half credit for ties. A dash means that only one class or no labels were available. Counts include repeated observations from the same image.

### q9_cvc_pilot_a_acl_v2

Verified all 32 updates on four policy ranks. The replay matched the question sequence, answer accuracy, gate frequency and both polarity means at every update. The verifier was domain_aligned.

| Claims | Count | AUC × 100 | True with bonus | False with bonus | Unknown with bonus |
| --- | ---: | ---: | ---: | ---: | ---: |
| Occurrences | 13,153 | 64.93 | 5,654/8,562 (66.04%) | 355/809 (43.88%) | 2,389/3,782 (63.17%) |
| One per case, concept and polarity | 4,362 | 61.12 | 1,178/1,868 (63.06%) | 173/367 (47.14%) | 1,249/2,127 (58.72%) |
| present | 8,698 | 43.06 | 3,482/4,544 (76.63%) | 320/378 (84.66%) | 2,387/3,776 (63.22%) |
| absent | 4,455 | 82.47 | 2,172/4,018 (54.06%) | 35/431 (8.12%) | 2/6 (33.33%) |
| Derm1M | 7,009 | — | 2,343/3,234 (72.45%) | 0/0 | 2,386/3,775 (63.21%) |
| Derm7pt | 4,096 | 60.34 | 1,893/3,383 (55.96%) | 302/706 (42.78%) | 3/7 (42.86%) |
| IU-Xray | 512 | 88.41 | 437/502 (87.05%) | 6/10 (60.00%) | 0/0 |
| SkinCon | 1,536 | 62.68 | 981/1,443 (67.98%) | 47/93 (50.54%) | 0/0 |

Local summary at /225045038/CausalDDx/outputs/acl_audits/claims/q9_cvc_pilot_a_acl_v2.json. SHA-256 0834d882cac7809c69ed22e09e727985531f830ea845327a45d310c63f4a288e.
