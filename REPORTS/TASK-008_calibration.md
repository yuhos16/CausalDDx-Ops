# TASK-008 · q9 Derm7pt training constraints

## q9 Derm7pt training constraints · 2026-12-18T03:09:41Z

The Derm7pt search has 8,071 strict pairs with 40 distinct positive settings. Of these, 0 pay a strictly positive average on truthful positive mentions from the 76 single-positive training cases. The maximum mean across strict pairs is -0.0152 on mentions and -0.3202 on the complete 76-case inventory. This is a preliminary training result. The full three-domain analysis is pending.

| Fit | Margin ROC-AUC | True + | True − | False + | False − | Positive errors rewarded | Single + mentions | Single + cases |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| v4 | 0.8795 | +0.0574 | +0.3364 | -0.5100 | -0.1820 | 191/1891 | -0.2920 | -0.6467 |
| v5 | 0.8795 | +0.4083 | +0.3997 | -0.5642 | -0.2860 | 451/1891 | -0.1277 | -0.6581 |
| v6 | 0.8163 | +0.3456 | +0.3728 | -0.2865 | -0.3432 | 466/1891 | -0.0296 | -0.4902 |

All methods use the same frozen measurements and labelled v3 training frequencies. The signed-margin ROC-AUC separates truthful from contradicted claims. Means include the fixed repeat penalty. The single-positive column weighted by mentions covers 646 truthful positive mentions across 54 cases. The other column tests each of the 76 annotated positives once, including cases where a policy never made the claim. The two columns estimate different quantities. Neither is an on-policy v6 result.

To make the mention-weighted mean strictly positive, even dropping the balance and mean constraints would require rewarding at least 481/1891 (25.436%) of contradicted positive claims on this grid. The strict cap allows at most 472/1891. The analogous minimum for the 76 equally weighted positives is 1424/1891 (75.304%). Rates always use the original occurrence weights for the contradicted claims. The subgroup minimum and the highest possible strict-pair mean are diagnostics only.

TASK-008 specifies a domain-level precondition. FEEDBACK/008 also requests positive credit for this subgroup before training. We keep both checks visible and do not use a fallback to override a feasible local calibration. The first run remains gated while training-only collection continues. The calculation uses no validation or test cases. Archive SHA-256 ad1f652a86264d5769681ac3ff20ecc86d189e84dc3ec95a3effab041a00b55a.
