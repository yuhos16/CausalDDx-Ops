# TASK-005 · Compare training claim mix for q9 through step 400

## Compare training claim mix for q9 through step 400 · 2026-12-17T05:27:56Z

Across the first 400 matched updates of q9_cvc_acl_v4, the frozen v4 rule rewarded 419/1,993 (21.02%) of contradicted present claims in archived v3 responses and 388/1,540 (25.19%) in the new responses. SkinCon contributed 299 of the 388 rewarded v4 errors, with 299/559 (53.49%) within its own stratum.

| Policy | Training prompt | Claims | Labeled | Extra | True + | True − | Rewarded + errors | Rewarded − errors | Mean true + | Mean true − | Process true + | Process true − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| v3 rescored | diagnosis | 38401 | 38321 | 6 | 4685 | 30259 | 94/955 (9.84%) | 297/2,422 (12.26%) | +0.0685 | +0.3502 | +0.0342 | +0.1694 |
| v3 rescored | checklist | 12799 | 12799 | 0 | 2041 | 9224 | 24/416 (5.77%) | 151/1,118 (13.51%) | +0.0625 | +0.2971 | +0.0903 | +0.3031 |
| v3 rescored | skin | 19200 | 19200 | 0 | 6136 | 12249 | 301/607 (49.59%) | 16/208 (7.69%) | +0.8306 | +0.4758 | +0.8169 | +0.4776 |
| v3 rescored | risk | 36288 | 12224 | 18 | 12224 | 0 | — | — | +0.3495 | — | +0.1525 | — |
| v3 rescored | choice | 35814 | 16401 | 6 | 16401 | 0 | — | — | +0.2876 | — | +0.1262 | — |
| v3 rescored | disease | 22914 | 8287 | 13 | 8287 | 0 | — | — | +0.4663 | — | +0.2011 | — |
| v3 rescored | xray | 6400 | 6400 | 0 | 927 | 5433 | 0/15 (0.00%) | 8/25 (32.00%) | -0.0049 | +0.6971 | -0.0011 | +0.6972 |
| v3 rescored | All | 171816 | 113632 | 43 | 50701 | 57165 | 419/1,993 (21.02%) | 472/3,773 (12.51%) | +0.3628 | +0.4015 | +0.2161 | +0.3072 |
| v4 | diagnosis | 38400 | 38322 | 9 | 4135 | 30888 | 65/633 (10.27%) | 248/2,666 (9.30%) | +0.1447 | +0.3922 | +0.0651 | +0.2008 |
| v4 | checklist | 12799 | 12799 | 0 | 1855 | 9307 | 24/333 (7.21%) | 159/1,304 (12.19%) | +0.1285 | +0.2919 | +0.1469 | +0.2970 |
| v4 | skin | 19200 | 19200 | 0 | 6116 | 12297 | 299/559 (53.49%) | 16/228 (7.02%) | +0.8339 | +0.4728 | +0.8206 | +0.4748 |
| v4 | risk | 38416 | 12126 | 15 | 12126 | 0 | — | — | +0.3853 | — | +0.1674 | — |
| v4 | choice | 37918 | 16518 | 10 | 16518 | 0 | — | — | +0.3088 | — | +0.1369 | — |
| v4 | disease | 24299 | 8293 | 12 | 8293 | 0 | — | — | +0.4919 | — | +0.2090 | — |
| v4 | xray | 6400 | 6400 | 0 | 926 | 5433 | 0/15 (0.00%) | 8/26 (30.77%) | -0.0036 | +0.6969 | -0.0007 | +0.6971 |
| v4 | All | 177432 | 113658 | 46 | 49969 | 57925 | 388/1,540 (25.19%) | 431/4,224 (10.20%) | +0.3960 | +0.4218 | +0.2318 | +0.3209 |

The two columns for rewarded errors display counts over contradicted claims of the respective sign. All claims come from the training stream on identical prompts and in the same order. Both columns use the same frozen v4 coefficients and charge every identifiable repeat −0.5. The older stream was rescored without changing its historical training. The last two columns isolate the additive process advantage per observation token after the group scaling. Cells with no annotated examples are undefined. Unlabeled claims do not become negatives.

| Restricted overlap | Shared keys | v3 rescored | v4 | Mean absolute difference |
| --- | ---: | ---: | ---: | ---: |
| present correct | 9318 | +0.2120 | +0.2121 | +0.0063 |
| present error | 414 | -0.5688 | -0.5690 | +0.0104 |
| absent correct | 5056 | +0.3920 | +0.3920 | +0.0032 |
| absent error | 609 | -0.2964 | -0.2968 | +0.0028 |

Overlap uses one mean per shared training case, prompt format, concept, polarity and correctness stratum with first mentions only. Each key has equal weight. This changes the estimand from the overall occurrence-weighted fit. The comparison distinguishes changes in the set and frequency of generated claims from changes in scores for the same claims. No label from a development or test partition was used, and this analysis does not modify the fit. Matched schedule digest 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Aggregate SHA-256 c21540df8487849fad47b76eb13477dc99cdabaeba443240a9477ab1b8d23a2c.
