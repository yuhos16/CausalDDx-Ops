# TASK-005 · Separate positive and absence-only Joint successes for q9

## Separate positive and absence-only Joint successes for q9 · 2026-12-17T06:14:45Z

Of 218 Joint successes for q9_cvc_acl_v4, 31 included a supported positive criterion. The remaining 187 cases cited only supported absences. Of those, 86 had at least one annotated positive criterion. Relative to v3 the count changes were +16 with positives and +13 with absences alone. Relative to Outcome they were -25 and +81 respectively.

This secondary breakdown follows inspection of the first Qwen result. It preserves the original Joint and positive-coverage definitions, all questions, and the fixed training and voting procedures. The analysis separates coverage of positives from the count of correct, supported diagnoses.

| Run | Joint of 395 | Joint with true + | Joint only − | Only − despite available + | Cases with positives | Cases with a true + mentioned |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_outcome_acl_v2 | 162 | 56 | 106 | 24 | 273 | 141 |
| q9_cvc_acl_v3 | 189 | 15 | 174 | 76 | 273 | 50 |
| q9_cvc_acl_v4 | 218 | 31 | 187 | 86 | 273 | 64 |

### Overlap on 699 positive case-criterion pairs

| Run | Trace TP | Direct TP | Both | Trace only | Direct only | Neither | No mention | Explicitly absent | Conflict |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_outcome_acl_v2 | 222 | 414 | 211 | 11 | 203 | 274 | 326 | 151 | 0 |
| q9_cvc_acl_v3 | 63 | 333 | 57 | 6 | 276 | 360 | 471 | 165 | 0 |
| q9_cvc_acl_v4 | 70 | 339 | 67 | 3 | 272 | 357 | 501 | 128 | 0 |

Both, trace only, direct only and neither partition the 699 annotated positives. No mention, explicitly absent and conflict partition positive pairs missed by the trace. A direct answer uses a separate explicit question on the same criterion. This comparison cannot distinguish a change in perception from a change in reporting strategy.

| Earlier arm | v4 minus earlier | Change in pp and paired 95% interval |
| --- | --- | ---: |
| q9_outcome_acl_v2 | joint | +14.18 [+9.11, +19.24] |
| q9_outcome_acl_v2 | joint with positive | -6.33 [-9.62, -3.29] |
| q9_outcome_acl_v2 | joint all absent | +20.51 [+16.71, +24.56] |
| q9_outcome_acl_v2 | joint absent despite positive | +15.70 [+12.15, +19.49] |
| q9_outcome_acl_v2 | any true present | -28.21 [-33.82, -22.81] |
| q9_outcome_acl_v2 | trace sensitivity | -21.75 [-24.63, -18.99] |
| q9_outcome_acl_v2 | direct sensitivity | -10.73 [-13.35, -8.08] |
| q9_outcome_acl_v2 | shared sensitivity | -20.60 [-23.43, -17.87] |
| q9_cvc_acl_v3 | joint | +7.34 [+3.29, +11.39] |
| q9_cvc_acl_v3 | joint with positive | +4.05 [+1.77, +6.33] |
| q9_cvc_acl_v3 | joint all absent | +3.29 [-0.51, +7.34] |
| q9_cvc_acl_v3 | joint absent despite positive | +2.53 [-1.01, +6.08] |
| q9_cvc_acl_v3 | any true present | +5.13 [+0.74, +9.63] |
| q9_cvc_acl_v3 | trace sensitivity | +1.00 [-0.92, +2.97] |
| q9_cvc_acl_v3 | direct sensitivity | +0.86 [-0.86, +2.61] |
| q9_cvc_acl_v3 | shared sensitivity | +1.43 [-0.44, +3.35] |

Intervals use 10,000 paired case resamples within diagnostic classes, with all seven criteria retained. The denominator of any true present is the number of cases with positive criteria. Each Joint component uses all 395 cases, and sensitivity uses 699 positive opportunities. These post hoc intervals are exploratory. The matched report digest is a1d1d7bc8e812ed3de33afc61f612d6cf18e38f30f4ae8f50871771fa0d9b911. The secondary summary digest is 82c38135e16b40867a65677f973049b522fdc3c41167015f95198618ab239249.
