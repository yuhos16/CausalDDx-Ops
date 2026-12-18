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

## Distinguish raw reward from the positive normalized Qwen process term · 2026-12-18T03:19:01Z

The preceding infeasibility result concerns mean **raw reward**. The specific −0.039 in FEEDBACK/008 is the **normalized local process contribution** on free diagnosis, which differs from raw reward. Replaying the historical v5 payments gives −0.038787 exactly as in [TASK-007](TASK-007_prompt_pairs.md). The frozen v6 rule on the v3 training stream gives a strictly positive lower bound of +0.03408 in free diagnosis, and +0.00691 across both prompt types. The direct checklist component alone is still negative on v3. No parameter or threshold changed.

| Training stream | Scoring | Free rewarded | Free raw | Free process | Direct process | Combined process |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| v3 | v6 | 214/410 | -0.00376 | +0.03408 to +0.03507 | -0.04028 to -0.04028 | +0.00691 to +0.00754 |
| v4 | v6 | 157/227 | +0.27950 | +0.14310 to +0.14365 | -0.02318 to -0.02318 | +0.07435 to +0.07468 |
| v4 | recorded | 41/227 | -0.32929 | -0.10995 to -0.10995 | -0.09840 to -0.09840 | -0.10517 to -0.10517 |
| v5 | v6 | 172/249 | +0.26628 | +0.13021 to +0.13046 | +0.01490 to +0.01490 | +0.08459 to +0.08474 |
| v5 | recorded | 97/249 | -0.27385 | -0.03879 to -0.03879 | +0.16474 to +0.16474 | +0.04173 to +0.04173 |

These 76 single-positive training cases were scheduled for direct and free diagnosis. The means cover truthful, unambiguous first mentions only. Holding all eight responses fixed, the additive term is 0.25 × paid reward / (population standard deviation of every paid score in the group + 0.25). A positive raw mean is neither necessary nor sufficient for a positive mean after the group scaling. Unknown scores in a group enter only through their variance. Assigning the known mean minimizes variance and assigning ±1 with total sum closest to zero maximizes it. Intervals bound every possible unknown payment, without guessing its sign. They are deterministic bounds, not confidence intervals.

We apply the explicit TASK-008 occurrence-weighted domain checks and the FEEDBACK/008 positive-credit requirement in its cited units, using the conservative lower bound on v3 free-diagnosis first-mention credit in this subgroup. We also report the raw reward over all 76 cases, where a hypothetical assertion can be scored for a case with no such mention. A group-normalized payment cannot be defined for an assertion that was never made. The v4 and v5 replays are cross-checks only. All outcomes here are training replays. No v6 clinical performance is implied. The final eligibility decision awaits the remaining domains. Replay SHA-256 b4496f4cda719b10c06235143026c9aa2c046606a125ed5a5cf1ce1ef1009d42.
