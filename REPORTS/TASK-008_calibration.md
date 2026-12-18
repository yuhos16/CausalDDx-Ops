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

## Verify the frozen q9 training calibration · 2026-12-18T03:30:23Z

The qwen3_5_9b training replay met the TASK-008 domain test. It is **eligible for matched RL**. On identical training claim frequencies Derm7pt true-positive reward moves from +0.05735 under v4 to +0.34559 under v6. The fraction of contradicted positive claims rewarded is 24.64%. In free diagnosis the mean normalized process contribution to truthful mentions in the single-positive subgroup is bounded by +0.03408 to +0.03507. Their raw reward with both prompt types pooled is -0.02964. Scoring the annotated positive once for each of the 76 cases gives raw reward -0.49019.

On the same observations, the Derm7pt signed-margin ROC-AUC changes from 0.87955 to 0.81628. SkinCon changes from 0.92056 to 0.84130. The controller's task gate tests the balance of rewards and the rate of rewarded errors. A pass does not establish improved ranking or identify the class prior as the sole cause. All calibration claims below concern the training fold.

### What the estimates measure

We measured 78,012 labelled training positions under two frozen SFT prompts, one base prompt, and both FiLM directions. Each image representation equals the corresponding policy training input bit for bit over 11,441 task prompts on 2,778 cases. Of 251,450 archived v3 mentions, 115,089 explicit annotations in the three source domains define the search. They represent 7,667 distinct case, concept and sign triples. Derm1M contributes no calibration observation. Unannotated findings are excluded. All ten withheld SkinCon concepts are absent. There are seven Derm7pt, 38 SkinCon and one eligible IU-Xray offset. Ineligible and unseen findings have no correction. The balanced class medians are training estimates. Neither source proportions nor posterior calibration identify an exact likelihood ratio here.

### Strict grid and deployment

| Domain | Eligible + | Eligible − | Strict pairs | Route | δ + | τ + | δ − | τ − |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | 40 | 434 | 8071 | Derm7pt | 1.5625 | 1.0 | 0.40625 | 2.5 |
| SkinCon | 152 | 251 | 19144 | SkinCon | 0.78125 | 1.25 | 1.34375 | 1.0 |
| IU-Xray | 11 | 776 | 541 | IU-Xray | 0.0 | 2.0 | 3.75 | 5.25 |
| global | 18 | 712 | 4491 | global | 1.375 | 1.0 | 0.4375 | 4.5 |

The search considers all 129 × 21 settings per sign. A pair must pass on every mention before repeat penalties, first mentions only, and all paid mentions with a −0.5 repeat payment. In each view both truthful means must exceed 0.20, both false means must lie below −0.15, both error fractions must be strictly below 0.25, and the absolute true-mean gap must be at most 0.05. We minimize the sum of squared distances of each true mean from 0.40 and the squared polarity gap, over the three views. There is no small-sample exception. Only a zero-pair source receives the strict pooled fit. A route certifies the source of its parameters, without implying a pass within the recipient population. The independent solver reconstructed the same pair counts and coefficients from the original verified packets.

### Matched training claims and individual criteria

ROC-AUC compares signed **margins** of truthful and contradicted claims, counting ties as one half. + and − are asserted presence and absence, respectively. An error fraction is the share of incorrect assertions of that sign that receive a strictly positive reward. Means are actual paid rewards after the repeat rule. Single-positive refers to the number of annotated positives in the case, including all seven criteria in its row. The positive column covers only the true finding. Dashes indicate an empty class. These measurements use the training split.

| Panel | Fit | ROC-AUC | AUC + | AUC − | True + n | True − n | True + | True − | False + | False − | Rewarded errors + | Rewarded errors − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | v4 | 0.87955 | 0.82020 | 0.89542 | 10054 | 59659 | +0.05735 | +0.33644 | -0.50997 | -0.18200 | 191/1891 (10.10%) | 668/5085 (13.14%) |
| Derm7pt | v5 | 0.87955 | 0.82020 | 0.89542 | 10054 | 59659 | +0.40835 | +0.39974 | -0.56416 | -0.28602 | 451/1891 (23.85%) | 429/5085 (8.44%) |
| Derm7pt | v6 | 0.81628 | 0.77774 | 0.86945 | 10054 | 59659 | +0.34559 | +0.37279 | -0.28647 | -0.34323 | 466/1891 (24.64%) | 911/5085 (17.92%) |
| SkinCon | v4 | 0.92056 | 0.88803 | 0.96348 | 9247 | 18497 | +0.82679 | +0.47415 | +0.10297 | -0.28150 | 456/807 (56.51%) | 16/249 (6.43%) |
| SkinCon | v5 | 0.92056 | 0.88803 | 0.96348 | 9247 | 18497 | +0.40131 | +0.39976 | -0.44103 | -0.76099 | 127/807 (15.74%) | 8/249 (3.21%) |
| SkinCon | v6 | 0.84130 | 0.82303 | 0.86417 | 9247 | 18497 | +0.39689 | +0.39873 | -0.40490 | -0.62596 | 190/807 (23.54%) | 39/249 (15.66%) |
| IU-Xray | v4 | 0.94468 | 0.95442 | 0.98229 | 1295 | 8225 | -0.00970 | +0.69638 | -0.95427 | +0.05765 | 0/39 (0.00%) | 24/41 (58.54%) |
| IU-Xray | v5 | 0.94468 | 0.95442 | 0.98229 | 1295 | 8225 | +0.01973 | +0.70213 | -0.93520 | +0.05036 | 0/39 (0.00%) | 24/41 (58.54%) |
| IU-Xray | v6 | 0.93921 | 0.92835 | 0.95805 | 1295 | 8225 | +0.21340 | +0.26331 | -0.81424 | -0.45413 | 1/39 (2.56%) | 0/41 (0.00%) |
| single-positive | v4 | 0.86270 | 0.67746 | 0.84833 | 646 | 13849 | -0.29199 | +0.28975 | -0.57333 | -0.13010 | 15/488 (3.07%) | 294/1133 (25.95%) |
| single-positive | v5 | 0.86270 | 0.67746 | 0.84833 | 646 | 13849 | -0.12775 | +0.34136 | -0.63299 | -0.21459 | 108/488 (22.13%) | 210/1133 (18.53%) |
| single-positive | v6 | 0.74579 | 0.67407 | 0.80337 | 646 | 13849 | -0.02964 | +0.31693 | -0.37218 | -0.17795 | 115/488 (23.57%) | 364/1133 (32.13%) |
| atypical pigment network | v4 | 0.83685 | 0.77735 | 0.86878 | 2666 | 15670 | +0.10368 | +0.26182 | -0.41961 | -0.11309 | 72/257 (28.02%) | 328/1512 (21.69%) |
| atypical pigment network | v5 | 0.83685 | 0.77735 | 0.86878 | 2666 | 15670 | +0.53155 | +0.32241 | -0.43666 | -0.19059 | 72/257 (28.02%) | 162/1512 (10.71%) |
| atypical pigment network | v6 | 0.85396 | 0.77501 | 0.88078 | 2666 | 15670 | +0.43255 | +0.39178 | -0.18550 | -0.19130 | 72/257 (28.02%) | 338/1512 (22.35%) |
| blue-whitish veil | v4 | 0.96045 | 0.87304 | 0.98147 | 1890 | 8240 | +0.12180 | +0.50029 | -0.59633 | -0.31335 | 0/342 (0.00%) | 0/335 (0.00%) |
| blue-whitish veil | v5 | 0.96045 | 0.87304 | 0.98147 | 1890 | 8240 | +0.41153 | +0.59073 | -0.82366 | -0.46542 | 30/342 (8.77%) | 0/335 (0.00%) |
| blue-whitish veil | v6 | 0.79322 | 0.85837 | 0.98096 | 1890 | 8240 | +0.88426 | +0.46442 | +0.60243 | -0.76349 | 329/342 (96.20%) | 0/335 (0.00%) |
| dotted or linear irregular vessels | v4 | 0.97167 | 0.96895 | 0.98100 | 416 | 19230 | -0.34164 | +0.53090 | -0.86952 | -0.18801 | 0/24 (0.00%) | 59/880 (6.70%) |
| dotted or linear irregular vessels | v5 | 0.97167 | 0.96895 | 0.98100 | 416 | 19230 | -0.09423 | +0.63702 | -1.00000 | -0.30057 | 0/24 (0.00%) | 0/880 (0.00%) |
| dotted or linear irregular vessels | v6 | 0.97097 | 0.92563 | 0.98457 | 416 | 19230 | +0.90447 | +0.36528 | +0.52854 | -0.80085 | 21/24 (87.50%) | 0/880 (0.00%) |
| irregular dots or globules | v4 | 0.79818 | 0.80046 | 0.83758 | 1546 | 2563 | +0.07079 | +0.20220 | -0.52183 | -0.17586 | 44/216 (20.37%) | 86/691 (12.45%) |
| irregular dots or globules | v5 | 0.79818 | 0.80046 | 0.83758 | 1546 | 2563 | +0.41039 | +0.24109 | -0.51634 | -0.27630 | 55/216 (25.46%) | 86/691 (12.45%) |
| irregular dots or globules | v6 | 0.83819 | 0.79570 | 0.84385 | 1546 | 2563 | +0.19396 | +0.36941 | -0.45710 | -0.21699 | 44/216 (20.37%) | 143/691 (20.69%) |
| irregular pigmentation | v4 | 0.80444 | 0.78559 | 0.82642 | 804 | 3695 | -0.25057 | +0.14412 | -0.58598 | -0.20225 | 0/265 (0.00%) | 126/947 (13.31%) |
| irregular pigmentation | v5 | 0.80444 | 0.78559 | 0.82642 | 804 | 3695 | -0.02492 | +0.16414 | -0.87239 | -0.31508 | 14/265 (5.28%) | 112/947 (11.83%) |
| irregular pigmentation | v6 | 0.79374 | 0.78216 | 0.82838 | 804 | 3695 | -0.05649 | +0.27308 | -0.45580 | -0.26130 | 0/265 (0.00%) | 219/947 (23.13%) |
| irregular streaks | v4 | 0.80742 | 0.88069 | 0.76756 | 867 | 3465 | +0.04521 | +0.13619 | -0.52177 | -0.14726 | 0/251 (0.00%) | 51/273 (18.68%) |
| irregular streaks | v5 | 0.80742 | 0.88069 | 0.76756 | 867 | 3465 | +0.48932 | +0.15281 | -0.67765 | -0.23521 | 43/251 (17.13%) | 51/273 (18.68%) |
| irregular streaks | v6 | 0.74831 | 0.89030 | 0.76455 | 867 | 3465 | +0.11073 | +0.35229 | -0.58135 | -0.05755 | 0/251 (0.00%) | 101/273 (37.00%) |
| regression structures | v4 | 0.81315 | 0.80874 | 0.84071 | 1865 | 6796 | +0.14206 | +0.01685 | -0.43419 | -0.29261 | 75/536 (13.99%) | 18/447 (4.03%) |
| regression structures | v5 | 0.81315 | 0.80874 | 0.84071 | 1865 | 6796 | +0.48856 | -0.01108 | -0.25393 | -0.43024 | 237/536 (44.22%) | 18/447 (4.03%) |
| regression structures | v6 | 0.77883 | 0.80533 | 0.84395 | 1865 | 6796 | -0.04105 | +0.30506 | -0.64798 | -0.18448 | 0/536 (0.00%) | 110/447 (24.61%) |

### Sensitivity to occurrence weights

Each explicit training label now contributes once under each asserted sign, so an observation need never have been generated to enter this table. These scores are diagnostic only.

| Panel | Fit | ROC-AUC | AUC + | AUC − | True + n | True − n | True + | True − | False + | False − | Rewarded errors + | Rewarded errors − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | v4 | 0.95962 | 0.94348 | 0.93873 | 578 | 1809 | -0.23153 | +0.27075 | -0.95011 | -0.39887 | 6/1809 (0.33%) | 27/578 (4.67%) |
| Derm7pt | v5 | 0.95962 | 0.94348 | 0.93873 | 578 | 1809 | -0.03449 | +0.31454 | -0.98232 | -0.55049 | 17/1809 (0.94%) | 22/578 (3.81%) |
| Derm7pt | v6 | 0.92098 | 0.92848 | 0.92847 | 578 | 1809 | -0.02615 | +0.36402 | -0.91029 | -0.55807 | 43/1809 (2.38%) | 42/578 (7.27%) |
| SkinCon | v4 | 0.97989 | 0.97669 | 0.97465 | 5543 | 69241 | +0.67407 | +0.40472 | -0.89045 | -0.63942 | 3367/69241 (4.86%) | 135/5543 (2.44%) |
| SkinCon | v5 | 0.97989 | 0.97669 | 0.97465 | 5543 | 69241 | +0.26638 | +0.30387 | -0.94171 | -0.92877 | 1069/69241 (1.54%) | 63/5543 (1.14%) |
| SkinCon | v6 | 0.91757 | 0.92252 | 0.90798 | 5543 | 69241 | +0.33543 | +0.30869 | -0.78041 | -0.89843 | 5629/69241 (8.13%) | 160/5543 (2.89%) |
| IU-Xray | v4 | 0.99894 | 0.99814 | 0.99924 | 125 | 716 | -0.04519 | +0.69151 | -0.99841 | -0.74787 | 0/716 (0.00%) | 2/125 (1.60%) |
| IU-Xray | v5 | 0.99894 | 0.99814 | 0.99924 | 125 | 716 | -0.01236 | +0.69718 | -0.99739 | -0.76022 | 0/716 (0.00%) | 2/125 (1.60%) |
| IU-Xray | v6 | 0.99805 | 0.99111 | 0.99881 | 125 | 716 | +0.19203 | +0.25825 | -0.95578 | -0.87883 | 1/716 (0.14%) | 0/125 (0.00%) |
| single-positive | v4 | 0.94832 | 0.86712 | 0.86246 | 76 | 456 | -0.64671 | +0.21773 | -0.95143 | -0.24010 | 1/456 (0.22%) | 11/76 (14.47%) |
| single-positive | v5 | 0.94832 | 0.86712 | 0.86246 | 76 | 456 | -0.65809 | +0.24649 | -0.98447 | -0.35750 | 4/456 (0.88%) | 10/76 (13.16%) |
| single-positive | v6 | 0.89525 | 0.84952 | 0.84952 | 76 | 456 | -0.49019 | +0.30336 | -0.91966 | -0.31819 | 10/456 (2.19%) | 15/76 (19.74%) |
| atypical pigment network | v4 | 0.96421 | 0.94661 | 0.93719 | 72 | 269 | -0.28250 | +0.24989 | -0.97071 | -0.35383 | 1/269 (0.37%) | 7/72 (9.72%) |
| atypical pigment network | v5 | 0.96421 | 0.94661 | 0.93719 | 72 | 269 | -0.04426 | +0.30804 | -0.99245 | -0.49099 | 1/269 (0.37%) | 4/72 (5.56%) |
| atypical pigment network | v6 | 0.94905 | 0.94179 | 0.94179 | 72 | 269 | -0.05281 | +0.37394 | -0.95387 | -0.52711 | 1/269 (0.37%) | 7/72 (9.72%) |
| blue-whitish veil | v4 | 0.99074 | 0.98551 | 0.98562 | 68 | 273 | -0.05625 | +0.50031 | -0.97380 | -0.48553 | 0/273 (0.00%) | 0/68 (0.00%) |
| blue-whitish veil | v5 | 0.99074 | 0.98551 | 0.98562 | 68 | 273 | +0.12164 | +0.58425 | -0.99217 | -0.65410 | 1/273 (0.37%) | 0/68 (0.00%) |
| blue-whitish veil | v6 | 0.93758 | 0.98575 | 0.98575 | 68 | 273 | +0.79144 | +0.46672 | -0.82547 | -0.86781 | 26/273 (9.52%) | 0/68 (0.00%) |
| dotted or linear irregular vessels | v4 | 0.99634 | 0.99115 | 0.98765 | 21 | 320 | -0.63633 | +0.57220 | -0.99511 | -0.23152 | 0/320 (0.00%) | 1/21 (4.76%) |
| dotted or linear irregular vessels | v5 | 0.99634 | 0.99115 | 0.98765 | 21 | 320 | -0.64455 | +0.67949 | -1.00000 | -0.35755 | 0/320 (0.00%) | 0/21 (0.00%) |
| dotted or linear irregular vessels | v6 | 0.92939 | 0.98981 | 0.98981 | 21 | 320 | +0.69778 | +0.44882 | -0.87948 | -0.82642 | 13/320 (4.06%) | 0/21 (0.00%) |
| irregular dots or globules | v4 | 0.91849 | 0.93071 | 0.92649 | 154 | 187 | -0.15818 | +0.18207 | -0.92952 | -0.40278 | 3/187 (1.60%) | 6/154 (3.90%) |
| irregular dots or globules | v5 | 0.91849 | 0.93071 | 0.92649 | 154 | 187 | +0.06293 | +0.21496 | -0.95957 | -0.55404 | 4/187 (2.14%) | 6/154 (3.90%) |
| irregular dots or globules | v6 | 0.92630 | 0.92897 | 0.92878 | 154 | 187 | -0.06409 | +0.33766 | -0.92503 | -0.54399 | 3/187 (1.60%) | 9/154 (5.84%) |
| irregular pigmentation | v4 | 0.89645 | 0.87166 | 0.87073 | 100 | 241 | -0.54214 | +0.12504 | -0.92194 | -0.30422 | 0/241 (0.00%) | 8/100 (8.00%) |
| irregular pigmentation | v5 | 0.89645 | 0.87166 | 0.87073 | 100 | 241 | -0.49277 | +0.13828 | -0.98964 | -0.44529 | 1/241 (0.41%) | 7/100 (7.00%) |
| irregular pigmentation | v6 | 0.86681 | 0.87189 | 0.87189 | 100 | 241 | -0.41811 | +0.24106 | -0.90047 | -0.42060 | 0/241 (0.00%) | 13/100 (13.00%) |
| irregular streaks | v4 | 0.95251 | 0.92446 | 0.92596 | 79 | 262 | -0.18489 | +0.13494 | -0.93087 | -0.42617 | 0/262 (0.00%) | 4/79 (5.06%) |
| irregular streaks | v5 | 0.95251 | 0.92446 | 0.92596 | 79 | 262 | +0.12655 | +0.15125 | -0.97797 | -0.58195 | 3/262 (1.15%) | 4/79 (5.06%) |
| irregular streaks | v6 | 0.93081 | 0.92545 | 0.92545 | 79 | 262 | -0.14359 | +0.34542 | -0.94729 | -0.49896 | 0/262 (0.00%) | 8/79 (10.13%) |
| regression structures | v4 | 0.95258 | 0.94453 | 0.94381 | 84 | 257 | -0.03708 | +0.01299 | -0.90833 | -0.48902 | 2/257 (0.78%) | 1/84 (1.19%) |
| regression structures | v5 | 0.95258 | 0.94453 | 0.94381 | 84 | 257 | +0.21552 | -0.01533 | -0.95336 | -0.65502 | 7/257 (2.72%) | 1/84 (1.19%) |
| regression structures | v6 | 0.94443 | 0.94465 | 0.94465 | 84 | 257 | -0.19955 | +0.29242 | -0.95392 | -0.51181 | 0/257 (0.00%) | 5/84 (5.95%) |

### Before the repeat penalty

| Panel | Fit | ROC-AUC | AUC + | AUC − | True + n | True − n | True + | True − | False + | False − | Rewarded errors + | Rewarded errors − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | v4 | 0.87955 | 0.82020 | 0.89542 | 10054 | 59659 | +0.05738 | +0.33650 | -0.50997 | -0.18200 | 191/1891 (10.10%) | 668/5085 (13.14%) |
| Derm7pt | v5 | 0.87955 | 0.82020 | 0.89542 | 10054 | 59659 | +0.40845 | +0.39981 | -0.56416 | -0.28602 | 451/1891 (23.85%) | 429/5085 (8.44%) |
| Derm7pt | v6 | 0.81628 | 0.77774 | 0.86945 | 10054 | 59659 | +0.34568 | +0.37286 | -0.28647 | -0.34323 | 466/1891 (24.64%) | 911/5085 (17.92%) |
| SkinCon | v4 | 0.92056 | 0.88803 | 0.96348 | 9247 | 18497 | +0.82679 | +0.47415 | +0.10297 | -0.28150 | 456/807 (56.51%) | 16/249 (6.43%) |
| SkinCon | v5 | 0.92056 | 0.88803 | 0.96348 | 9247 | 18497 | +0.40131 | +0.39976 | -0.44103 | -0.76099 | 127/807 (15.74%) | 8/249 (3.21%) |
| SkinCon | v6 | 0.84130 | 0.82303 | 0.86417 | 9247 | 18497 | +0.39689 | +0.39873 | -0.40490 | -0.62596 | 190/807 (23.54%) | 39/249 (15.66%) |
| IU-Xray | v4 | 0.94468 | 0.95442 | 0.98229 | 1295 | 8225 | -0.00970 | +0.69638 | -0.95427 | +0.05765 | 0/39 (0.00%) | 24/41 (58.54%) |
| IU-Xray | v5 | 0.94468 | 0.95442 | 0.98229 | 1295 | 8225 | +0.01973 | +0.70213 | -0.93520 | +0.05036 | 0/39 (0.00%) | 24/41 (58.54%) |
| IU-Xray | v6 | 0.93921 | 0.92835 | 0.95805 | 1295 | 8225 | +0.21340 | +0.26331 | -0.81424 | -0.45413 | 1/39 (2.56%) | 0/41 (0.00%) |
| single-positive | v4 | 0.86270 | 0.67746 | 0.84833 | 646 | 13849 | -0.29199 | +0.28986 | -0.57333 | -0.13010 | 15/488 (3.07%) | 294/1133 (25.95%) |
| single-positive | v5 | 0.86270 | 0.67746 | 0.84833 | 646 | 13849 | -0.12775 | +0.34148 | -0.63299 | -0.21459 | 108/488 (22.13%) | 210/1133 (18.53%) |
| single-positive | v6 | 0.74579 | 0.67407 | 0.80337 | 646 | 13849 | -0.02964 | +0.31707 | -0.37218 | -0.17795 | 115/488 (23.57%) | 364/1133 (32.13%) |

### Unique mentions within each response

| Panel | Fit | ROC-AUC | AUC + | AUC − | True + n | True − n | True + | True − | False + | False − | Rewarded errors + | Rewarded errors − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | v4 | 0.87955 | 0.82025 | 0.89542 | 10052 | 59654 | +0.05746 | +0.33651 | -0.50997 | -0.18200 | 191/1891 (10.10%) | 668/5085 (13.14%) |
| Derm7pt | v5 | 0.87955 | 0.82025 | 0.89542 | 10052 | 59654 | +0.40853 | +0.39982 | -0.56416 | -0.28602 | 451/1891 (23.85%) | 429/5085 (8.44%) |
| Derm7pt | v6 | 0.81627 | 0.77778 | 0.86944 | 10052 | 59654 | +0.34576 | +0.37286 | -0.28647 | -0.34323 | 466/1891 (24.64%) | 911/5085 (17.92%) |
| SkinCon | v4 | 0.92056 | 0.88803 | 0.96348 | 9247 | 18497 | +0.82679 | +0.47415 | +0.10297 | -0.28150 | 456/807 (56.51%) | 16/249 (6.43%) |
| SkinCon | v5 | 0.92056 | 0.88803 | 0.96348 | 9247 | 18497 | +0.40131 | +0.39976 | -0.44103 | -0.76099 | 127/807 (15.74%) | 8/249 (3.21%) |
| SkinCon | v6 | 0.84130 | 0.82303 | 0.86417 | 9247 | 18497 | +0.39689 | +0.39873 | -0.40490 | -0.62596 | 190/807 (23.54%) | 39/249 (15.66%) |
| IU-Xray | v4 | 0.94468 | 0.95442 | 0.98229 | 1295 | 8225 | -0.00970 | +0.69638 | -0.95427 | +0.05765 | 0/39 (0.00%) | 24/41 (58.54%) |
| IU-Xray | v5 | 0.94468 | 0.95442 | 0.98229 | 1295 | 8225 | +0.01973 | +0.70213 | -0.93520 | +0.05036 | 0/39 (0.00%) | 24/41 (58.54%) |
| IU-Xray | v6 | 0.93921 | 0.92835 | 0.95805 | 1295 | 8225 | +0.21340 | +0.26331 | -0.81424 | -0.45413 | 1/39 (2.56%) | 0/41 (0.00%) |
| single-positive | v4 | 0.86269 | 0.67746 | 0.84831 | 646 | 13847 | -0.29199 | +0.28987 | -0.57333 | -0.13010 | 15/488 (3.07%) | 294/1133 (25.95%) |
| single-positive | v5 | 0.86269 | 0.67746 | 0.84831 | 646 | 13847 | -0.12775 | +0.34148 | -0.63299 | -0.21459 | 108/488 (22.13%) | 210/1133 (18.53%) |
| single-positive | v6 | 0.74577 | 0.67407 | 0.80336 | 646 | 13847 | -0.02964 | +0.31705 | -0.37218 | -0.17795 | 115/488 (23.57%) | 364/1133 (32.13%) |

### Which change affects the margin ranking

| Panel | Raw min | Raw average | Centered min | Centered average | Centered support alone | Shift alone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | 0.87955 | 0.88838 | 0.81244 | 0.81628 | 0.81631 | 0.61093 |
| SkinCon | 0.92056 | 0.92289 | 0.83120 | 0.84130 | 0.83214 | 0.49440 |
| IU-Xray | 0.94468 | 0.94219 | 0.93941 | 0.93921 | 0.96636 | 0.88614 |
| single-positive | 0.86270 | 0.86577 | 0.74167 | 0.74579 | 0.74579 | 0.58477 |
| atypical pigment network | 0.83685 | 0.85555 | 0.84920 | 0.85396 | 0.85396 | 0.66765 |
| blue-whitish veil | 0.96045 | 0.95641 | 0.80728 | 0.79322 | 0.79322 | 0.59177 |
| dotted or linear irregular vessels | 0.97167 | 0.97553 | 0.96846 | 0.97097 | 0.97097 | 0.72203 |
| irregular dots or globules | 0.79818 | 0.81085 | 0.83924 | 0.83819 | 0.83857 | 0.64487 |
| irregular pigmentation | 0.80444 | 0.80944 | 0.79227 | 0.79374 | 0.79374 | 0.48218 |
| irregular streaks | 0.80742 | 0.80789 | 0.75019 | 0.74831 | 0.74831 | 0.55235 |
| regression structures | 0.81315 | 0.80477 | 0.77766 | 0.77883 | 0.77883 | 0.42394 |

The first four columns are ROC-AUC with the signed intervention cap. Only the first and fourth are the requested endpoints. The single-component columns omit the other component to diagnose differences in ranking. These are fixed training comparisons, with no second selection step.

### Why some truthful first positive claims earn zero or less

| Panel | Total | Positive reward | Only support ≤ δ | Only shift ≤ δ | Both ≤ δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | 10052 | 7242 | 2810 | 0 | 0 |
| SkinCon | 9247 | 6773 | 2449 | 0 | 25 |
| IU-Xray | 1295 | 667 | 12 | 616 | 0 |
| single-positive | 646 | 315 | 331 | 0 | 0 |
| atypical pigment network | 2665 | 2282 | 383 | 0 | 0 |
| blue-whitish veil | 1890 | 1866 | 24 | 0 | 0 |
| dotted or linear irregular vessels | 416 | 416 | 0 | 0 | 0 |
| irregular dots or globules | 1545 | 984 | 561 | 0 | 0 |
| irregular pigmentation | 804 | 342 | 462 | 0 | 0 |
| irregular streaks | 867 | 541 | 326 | 0 | 0 |
| regression structures | 1865 | 811 | 1054 | 0 | 0 |

The four payment columns are exclusive and exhaust every first truthful positive claim. Membership is based on strict comparison to the deployed positive margin threshold. The shift alone cannot rescue insufficient initial support.

### Empirical offsets



#### Derm7pt

| Concept | Present | Absent | Binary midpoint | Native midpoint | Eligible |
| --- | ---: | ---: | ---: | ---: | ---: |
| atypical pigment network | 72 | 269 | -0.53125 | -1.37500 | Yes |
| blue-whitish veil | 68 | 273 | -1.90625 | -2.40625 | Yes |
| dotted or linear irregular vessels | 21 | 320 | -2.68750 | -3.00000 | Yes |
| irregular dots or globules | 154 | 187 | -0.18750 | -1.18750 | Yes |
| irregular pigmentation | 100 | 241 | -0.18750 | -1.31250 | Yes |
| irregular streaks | 79 | 262 | 0.12500 | -1.00000 | Yes |
| regression structures | 84 | 257 | 0.56250 | -0.81250 | Yes |

#### IU-Xray

| Concept | Present | Absent | Binary midpoint | Native midpoint | Eligible |
| --- | ---: | ---: | ---: | ---: | ---: |
| atelectasis | 19 | 0 | 0.00000 | 0.00000 | No |
| cardiomegaly | 37 | 0 | 0.00000 | 0.00000 | No |
| consolidation | 4 | 15 | 0.00000 | 0.00000 | No |
| edema | 4 | 31 | 0.00000 | 0.00000 | No |
| enlarged cardiomediastinum | 1 | 9 | 0.00000 | 0.00000 | No |
| fracture | 13 | 3 | 0.00000 | 0.00000 | No |
| lung lesion | 2 | 3 | 0.00000 | 0.00000 | No |
| lung opacity | 11 | 6 | 0.00000 | 0.00000 | No |
| other pleural abnormality | 5 | 0 | 0.00000 | 0.00000 | No |
| pleural effusion | 15 | 256 | -2.40625 | -2.12500 | Yes |
| pneumonia | 1 | 10 | 0.00000 | 0.00000 | No |
| pneumothorax | 4 | 383 | 0.00000 | 0.00000 | No |
| support devices | 9 | 0 | 0.00000 | 0.00000 | No |

#### SkinCon

| Concept | Present | Absent | Binary midpoint | Native midpoint | Eligible |
| --- | ---: | ---: | ---: | ---: | ---: |
| abscess | 3 | 1965 | -1.12500 | -1.62500 | Yes |
| acuminate | 3 | 1965 | -4.93750 | -5.00000 | Yes |
| black | 50 | 1918 | -2.96875 | -2.31250 | Yes |
| blue | 1 | 1967 | -7.62500 | -6.00000 | Yes |
| brown(hyperpigmentation) | 455 | 1513 | 1.93750 | 0.75000 | Yes |
| burrow | 3 | 1965 | -4.06250 | -3.93750 | Yes |
| comedo | 16 | 1952 | -1.65625 | -2.06250 | Yes |
| crust | 286 | 1682 | 0.34375 | -0.43750 | Yes |
| cyst | 2 | 1966 | -2.84375 | -3.12500 | Yes |
| dome-shaped | 67 | 1901 | -2.87500 | -2.62500 | Yes |
| erosion | 114 | 1854 | -0.56250 | -1.59375 | Yes |
| erythema | 1314 | 654 | 3.06250 | 2.00000 | Yes |
| excoriation | 27 | 1941 | -1.56250 | -1.81250 | Yes |
| exophytic/fungating | 20 | 1948 | -3.84375 | -3.68750 | Yes |
| flat topped | 13 | 1955 | -2.50000 | -2.75000 | Yes |
| friable | 85 | 1883 | -2.43750 | -2.37500 | Yes |
| gray | 1 | 1967 | -6.18750 | -5.68750 | Yes |
| induration | 24 | 1944 | -2.75000 | -3.09375 | Yes |
| lichenification | 21 | 1947 | -2.50000 | -3.25000 | Yes |
| macule | 7 | 1961 | -2.37500 | -2.50000 | Yes |
| nodule | 100 | 1868 | -2.90625 | -2.28125 | Yes |
| papule | 712 | 1256 | 2.81250 | 1.81250 | Yes |
| patch | 91 | 1877 | -2.37500 | -2.31250 | Yes |
| pedunculated | 14 | 1954 | -2.96875 | -2.56250 | Yes |
| pigmented | 1 | 1967 | -7.31250 | -6.56250 | Yes |
| plaque | 1230 | 738 | 2.12500 | 1.43750 | Yes |
| poikiloderma | 3 | 1965 | -3.56250 | -3.56250 | Yes |
| purple | 41 | 1927 | -1.00000 | -1.31250 | Yes |
| purpura/petechiae | 6 | 1962 | -4.53125 | -4.34375 | Yes |
| salmon | 5 | 1963 | -3.25000 | -3.68750 | Yes |
| scale | 420 | 1548 | 1.06250 | 0.06250 | Yes |
| sclerosis | 17 | 1951 | -2.68750 | -2.68750 | Yes |
| translucent | 9 | 1959 | -4.12500 | -4.06250 | Yes |
| warty/papillomatous | 25 | 1943 | -3.50000 | -3.37500 | Yes |
| wheal | 16 | 1952 | -1.78125 | -2.28125 | Yes |
| white(hypopigmentation) | 167 | 1801 | 0.56250 | -0.43750 | Yes |
| xerosis | 23 | 1945 | -1.37500 | -2.06250 | Yes |
| yellow | 151 | 1817 | -0.50000 | -0.68750 | Yes |

### Group-normalized credit on the 76 single-positive cases

| Training stream | Rule | Free rewarded | Free raw | Free process | Free groups bounded | Direct rewarded | Direct process | Combined process |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| v3 | v4 | 104/410 | -0.28323 | -0.09425 to -0.09380 | 5/182 | 55/236 | -0.21719 | -0.13916 to -0.13888 |
| v3 | v5 | 197/410 | -0.09881 | +0.01170 to +0.01225 | 5/182 | 104/236 | -0.06313 | -0.01564 to -0.01528 |
| v3 | v6 | 214/410 | -0.00376 | +0.03408 to +0.03507 | 5/182 | 101/236 | -0.04028 | +0.00691 to +0.00754 |
| v4 | v4 | 35/227 | -0.33277 | -0.11180 to -0.11154 | 2/99 | 55/160 | -0.10009 | -0.10696 to -0.10681 |
| v4 | v5 | 98/227 | -0.19145 | -0.01221 to -0.01195 | 2/99 | 99/160 | +0.18266 | +0.06836 to +0.06851 |
| v4 | v6 | 157/227 | +0.27950 | +0.14310 to +0.14365 | 2/99 | 74/160 | -0.02318 | +0.07435 to +0.07468 |
| v4 | recorded | 41/227 | -0.32929 | -0.10995 | 0/99 | 55/160 | -0.09840 | -0.10517 |
| v5 | v4 | 34/249 | -0.38265 | -0.12723 to -0.12690 | 2/108 | 55/163 | -0.10688 | -0.11918 to -0.11898 |
| v5 | v5 | 96/249 | -0.27630 | -0.03984 to -0.03898 | 2/108 | 100/163 | +0.17729 | +0.04606 to +0.04658 |
| v5 | v6 | 172/249 | +0.26628 | +0.13021 to +0.13046 | 2/108 | 79/163 | +0.01490 | +0.08459 to +0.08474 |
| v5 | recorded | 97/249 | -0.27385 | -0.03879 | 0/108 | 97/163 | +0.16474 | +0.04173 |

The reported process term is the contribution of an aligned step to a token it covers. It is computed for first consistent, truthful positive mentions across all responses. Direct groups ask for the annotated positive. Free groups elicit diagnoses. We account for every paid observation in the group standard deviation, including duplicates. Unknown payments range from −1 to +1. Bounds are exact extrema over this range, independent of the unknown class. They are deterministic sensitivity bounds. Recorded rows retain the original on-policy payments. All other rows rescore the same replies with frozen references. Logged v4/v5 groups do not participate in fitting or model selection.

### Sensitivity to batched recomputation

| Domain | Labelled mentions | Same margin | Mean difference | Mean absolute difference | 95th absolute percentile | Maximum absolute |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | 76689 | 47495 | +0.00163 | 0.05002 | 0.12500 | 0.62500 |
| IU-Xray | 9600 | 5574 | -0.00391 | 0.05388 | 0.12500 | 0.37500 |
| SkinCon | 28800 | 13657 | +0.00136 | 0.07003 | 0.18750 | 0.50000 |

The historical v3 margin is recovered before applying any v4/v5 offset. We compare those scores to the original rule re-evaluated in the larger reference batches. The table reports the difference between recomputation and archived margins. Shapes can affect BF16 numerics. We do not assume identity of every score across shapes. For fair comparison all three rules use the same freshly measured log odds.

### Reproduction hashes

| Training artifact | SHA-256 |
| --- | --- |
| outputs/v6/calibration/q9.json | d545450cf5162793bcb63d6e37c26c0abbbddc821495de453452b8abd41531f4 |
| outputs/v6/calibration/q9_diagnostics.json | 519b3717bc0530d9a39c4d14f698a2ffc135048bfaccff30dc68cccb1626ca32 |
| outputs/v6/calibration/q9_verification.json | 7b564c71388653691416c5ea0aee1caa289239edec9d952d9a903d8bfb23f08a |
| outputs/v6/calibration/q9_credit.json | 6823fc1bbf3ac38f1b004ad16baa805a4253e4bff05c18513a9721bb082d3b7c |
| outputs/v6/reference/banks.json | 5e3e3ba0271c64f29706b5370a2df9bb82779a33c389107acdcd9ed300eda58b |
| v3 training packets | df744cc4abcd728fe433dfd4f88d86eaefdc6ba18f62d929b8ecc0a6a4c4ef91 |
| Original prompt schedule | 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5 |

## Verify the frozen mg4 training calibration · 2026-12-18T03:50:57Z

**No eligible pooled calibration.** For Derm7pt, SkinCon, global, neither a local nor a pooled pair is available. Each v6 row for these sources shows the uncalibrated transform tanh(m) at the origin of the specified grid. That transform is for diagnosis only, including in the credit table. No coefficients are stored for those sources. No policy launch is authorized. The counts of feasible grid points and the margin AUC remain directly interpretable.

The medgemma_4b training replay did not meet the TASK-008 domain test. It is **held out of matched RL**. On identical training claim frequencies Derm7pt true-positive reward moves from -0.04740 under v4 to +0.88758 under v6. The fraction of contradicted positive claims rewarded is 92.27%. In free diagnosis the mean normalized process contribution to truthful mentions in the single-positive subgroup is bounded by +0.23783 to +0.25105. Their raw reward with both prompt types pooled is +0.76446. Scoring the annotated positive once for each of the 76 cases gives raw reward -0.00886.

On the same observations, the Derm7pt signed-margin ROC-AUC changes from 0.79711 to 0.66038. SkinCon changes from 0.81016 to 0.73828. The controller's task gate tests the balance of rewards and the rate of rewarded errors. A pass does not establish improved ranking or identify the class prior as the sole cause. All calibration claims below concern the training fold.

### What the estimates measure

We measured 78,012 labelled training positions under two frozen SFT prompts, one base prompt, and both FiLM directions. Each image representation equals the corresponding policy training input bit for bit over 11,441 task prompts on 2,778 cases. Of 273,252 archived v3 mentions, 113,026 explicit annotations in the three source domains define the search. They represent 7,682 distinct case, concept and sign triples. Derm1M contributes no calibration observation. Unannotated findings are excluded. All ten withheld SkinCon concepts are absent. There are seven Derm7pt, 38 SkinCon and one eligible IU-Xray offset. Ineligible and unseen findings have no correction. The balanced class medians are training estimates. Neither source proportions nor posterior calibration identify an exact likelihood ratio here.

### Strict grid and deployment

| Domain | Eligible + | Eligible − | Strict pairs | Route | δ + | τ + | δ − | τ − |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | 0 | 4 | 0 | Unavailable | — | — | — | — |
| SkinCon | 12 | 0 | 0 | Unavailable | — | — | — | — |
| IU-Xray | 771 | 147 | 8278 | IU-Xray | 0.25 | 3.75 | 3.9375 | 6.0 |
| global | 0 | 108 | 0 | Unavailable | — | — | — | — |

The search considers all 129 × 21 settings per sign. A pair must pass on every mention before repeat penalties, first mentions only, and all paid mentions with a −0.5 repeat payment. In each view both truthful means must exceed 0.20, both false means must lie below −0.15, both error fractions must be strictly below 0.25, and the absolute true-mean gap must be at most 0.05. We minimize the sum of squared distances of each true mean from 0.40 and the squared polarity gap, over the three views. There is no small-sample exception. Only a zero-pair source receives the strict pooled fit. A route certifies the source of its parameters, without implying a pass within the recipient population. The independent solver reconstructed the same pair counts and coefficients from the original verified packets.

### Matched training claims and individual criteria

ROC-AUC compares signed **margins** of truthful and contradicted claims, counting ties as one half. + and − are asserted presence and absence, respectively. An error fraction is the share of incorrect assertions of that sign that receive a strictly positive reward. Means are actual paid rewards after the repeat rule. Single-positive refers to the number of annotated positives in the case, including all seven criteria in its row. The positive column covers only the true finding. Dashes indicate an empty class. These measurements use the training split.

| Panel | Fit | ROC-AUC | AUC + | AUC − | True + n | True − n | True + | True − | False + | False − | Rewarded errors + | Rewarded errors − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | v4 | 0.79711 | 0.69131 | 0.79223 | 6392 | 58160 | -0.04740 | +0.13168 | -0.49525 | -0.38397 | 515/3390 (15.19%) | 1226/6684 (18.34%) |
| Derm7pt | v5 | 0.79711 | 0.69131 | 0.79223 | 6392 | 58160 | -0.03085 | +0.14614 | -0.48009 | -0.26365 | 515/3390 (15.19%) | 1438/6684 (21.51%) |
| Derm7pt | v6 | 0.66038 | 0.58810 | 0.79967 | 6392 | 58160 | +0.88758 | +0.33173 | +0.76843 | -0.27118 | 3128/3390 (92.27%) | 2094/6684 (31.33%) |
| SkinCon | v4 | 0.81016 | 0.78366 | 0.85629 | 9118 | 18203 | +0.61340 | +0.40857 | -0.00114 | -0.45964 | 520/1101 (47.23%) | 80/378 (21.16%) |
| SkinCon | v5 | 0.81016 | 0.78366 | 0.85629 | 9118 | 18203 | +0.38546 | +0.39022 | -0.47196 | -0.21271 | 256/1101 (23.25%) | 88/378 (23.28%) |
| SkinCon | v6 | 0.73828 | 0.76952 | 0.68641 | 9118 | 18203 | +0.63424 | +0.58970 | -0.01562 | +0.13956 | 548/1101 (49.77%) | 208/378 (55.03%) |
| IU-Xray | v4 | 0.91724 | 0.92057 | 0.94854 | 1223 | 8208 | +0.40728 | +0.93291 | -0.92976 | +0.13259 | 0/56 (0.00%) | 72/113 (63.72%) |
| IU-Xray | v5 | 0.91724 | 0.92057 | 0.94854 | 1223 | 8208 | +0.39444 | +0.39961 | -0.41695 | -0.28769 | 0/56 (0.00%) | 24/113 (21.24%) |
| IU-Xray | v6 | 0.90714 | 0.90667 | 0.92222 | 1223 | 8208 | +0.40042 | +0.40102 | -0.32753 | -0.21774 | 12/56 (21.43%) | 24/113 (21.24%) |
| single-positive | v4 | 0.80686 | 0.50073 | 0.77952 | 420 | 13296 | -0.47955 | +0.10104 | -0.46936 | -0.36330 | 146/976 (14.96%) | 165/1016 (16.24%) |
| single-positive | v5 | 0.80686 | 0.50073 | 0.77952 | 420 | 13296 | -0.46649 | +0.11960 | -0.45518 | -0.22653 | 146/976 (14.96%) | 179/1016 (17.62%) |
| single-positive | v6 | 0.50775 | 0.43867 | 0.71875 | 420 | 13296 | +0.76446 | +0.35353 | +0.76909 | +0.04339 | 899/976 (92.11%) | 502/1016 (49.41%) |
| atypical pigment network | v4 | 0.64244 | 0.77027 | 0.60625 | 307 | 4786 | -0.32068 | -0.44528 | -0.78818 | -0.52593 | 0/205 (0.00%) | 0/949 (0.00%) |
| atypical pigment network | v5 | 0.64244 | 0.77027 | 0.60625 | 307 | 4786 | -0.30148 | -0.27887 | -0.77783 | -0.34893 | 0/205 (0.00%) | 0/949 (0.00%) |
| atypical pigment network | v6 | 0.66232 | 0.74770 | 0.75373 | 307 | 4786 | +0.93621 | +0.24117 | +0.74940 | -0.26692 | 187/205 (91.22%) | 333/949 (35.09%) |
| blue-whitish veil | v4 | 0.85976 | 0.65883 | 0.87975 | 2878 | 14843 | +0.09056 | +0.58877 | -0.30839 | -0.19980 | 405/1541 (26.28%) | 492/1185 (41.52%) |
| blue-whitish veil | v5 | 0.85976 | 0.65883 | 0.87975 | 2878 | 14843 | +0.10636 | +0.53855 | -0.29012 | -0.11016 | 405/1541 (26.28%) | 592/1185 (49.96%) |
| blue-whitish veil | v6 | 0.66800 | 0.60787 | 0.88779 | 2878 | 14843 | +0.94072 | +0.70153 | +0.97105 | -0.29339 | 1533/1541 (99.48%) | 330/1185 (27.85%) |
| dotted or linear irregular vessels | v4 | 0.80127 | 0.48276 | 0.79439 | 29 | 27717 | -0.83496 | +0.16229 | -0.83690 | -0.25437 | 0/74 (0.00%) | 572/1856 (30.82%) |
| dotted or linear irregular vessels | v5 | 0.80127 | 0.48276 | 0.79439 | 29 | 27717 | -0.83433 | +0.14263 | -0.83518 | -0.19575 | 0/74 (0.00%) | 572/1856 (30.82%) |
| dotted or linear irregular vessels | v6 | 0.83534 | 0.50023 | 0.86166 | 29 | 27717 | +0.50117 | +0.15406 | +0.38656 | -0.55529 | 47/74 (63.51%) | 249/1856 (13.42%) |
| irregular dots or globules | v4 | 0.77128 | 0.82454 | 0.78424 | 1280 | 2086 | +0.02031 | -0.13877 | -0.74737 | -0.51523 | 17/264 (6.44%) | 39/792 (4.92%) |
| irregular dots or globules | v5 | 0.77128 | 0.82454 | 0.78424 | 1280 | 2086 | +0.03596 | -0.04830 | -0.74082 | -0.35802 | 17/264 (6.44%) | 73/792 (9.22%) |
| irregular dots or globules | v6 | 0.80615 | 0.82716 | 0.78724 | 1280 | 2086 | +0.82208 | +0.60623 | +0.31771 | +0.05212 | 189/264 (71.59%) | 434/792 (54.80%) |
| irregular pigmentation | v4 | 0.72700 | 0.64196 | 0.72769 | 884 | 4004 | -0.39420 | -0.14517 | -0.63590 | -0.40931 | 16/570 (2.81%) | 106/1233 (8.60%) |
| irregular pigmentation | v5 | 0.72700 | 0.64196 | 0.72769 | 884 | 4004 | -0.37593 | -0.05093 | -0.62115 | -0.26309 | 16/570 (2.81%) | 184/1233 (14.92%) |
| irregular pigmentation | v6 | 0.65676 | 0.63080 | 0.75652 | 884 | 4004 | +0.87384 | +0.44597 | +0.73963 | -0.08830 | 526/570 (92.28%) | 541/1233 (43.88%) |
| irregular streaks | v4 | 0.69790 | 0.81514 | 0.64277 | 434 | 1983 | +0.10316 | -0.30548 | -0.60759 | -0.49604 | 17/268 (6.34%) | 17/234 (7.26%) |
| irregular streaks | v5 | 0.69790 | 0.81514 | 0.64277 | 434 | 1983 | +0.12208 | -0.17822 | -0.59254 | -0.33814 | 17/268 (6.34%) | 17/234 (7.26%) |
| irregular streaks | v6 | 0.60449 | 0.81388 | 0.66765 | 434 | 1983 | +0.85889 | +0.49209 | +0.57850 | +0.20115 | 236/268 (88.06%) | 155/234 (66.24%) |
| regression structures | v4 | 0.49040 | 0.63016 | 0.62422 | 580 | 2741 | -0.28143 | -0.71900 | -0.55036 | -0.75790 | 60/468 (12.82%) | 0/435 (0.00%) |
| regression structures | v5 | 0.49040 | 0.63016 | 0.62422 | 580 | 2741 | -0.26418 | -0.53088 | -0.53578 | -0.57517 | 60/468 (12.82%) | 0/435 (0.00%) |
| regression structures | v6 | 0.45230 | 0.68692 | 0.65567 | 580 | 2741 | +0.80445 | -0.20782 | +0.56807 | -0.36880 | 410/468 (87.61%) | 52/435 (11.95%) |

### Sensitivity to occurrence weights

Each explicit training label now contributes once under each asserted sign, so an observation need never have been generated to enter this table. These scores are diagnostic only.

| Panel | Fit | ROC-AUC | AUC + | AUC − | True + n | True − n | True + | True − | False + | False − | Rewarded errors + | Rewarded errors − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | v4 | 0.89451 | 0.86511 | 0.81291 | 578 | 1809 | -0.51404 | -0.12416 | -0.96137 | -0.68577 | 14/1809 (0.77%) | 28/578 (4.84%) |
| Derm7pt | v5 | 0.89451 | 0.86511 | 0.81291 | 578 | 1809 | -0.50430 | -0.04154 | -0.95995 | -0.54961 | 14/1809 (0.77%) | 36/578 (6.23%) |
| Derm7pt | v6 | 0.82217 | 0.85035 | 0.82789 | 578 | 1809 | +0.47028 | +0.30739 | -0.46809 | -0.51008 | 404/1809 (22.33%) | 118/578 (20.42%) |
| SkinCon | v4 | 0.95985 | 0.96313 | 0.96208 | 5543 | 69241 | +0.48161 | +0.28377 | -0.90973 | -0.92839 | 2869/69241 (4.14%) | 114/5543 (2.06%) |
| SkinCon | v5 | 0.95985 | 0.96313 | 0.96208 | 5543 | 69241 | +0.25174 | +0.29004 | -0.95092 | -0.81827 | 1613/69241 (2.33%) | 146/5543 (2.63%) |
| SkinCon | v6 | 0.88549 | 0.89895 | 0.88301 | 5543 | 69241 | +0.54669 | +0.50056 | -0.62977 | -0.62733 | 11057/69241 (15.97%) | 901/5543 (16.25%) |
| IU-Xray | v4 | 0.99747 | 0.99570 | 0.99512 | 125 | 716 | +0.26450 | +0.92068 | -0.99945 | -0.91349 | 0/716 (0.00%) | 5/125 (4.00%) |
| IU-Xray | v5 | 0.99747 | 0.99570 | 0.99512 | 125 | 716 | +0.29805 | +0.39100 | -0.98917 | -0.91400 | 0/716 (0.00%) | 2/125 (1.60%) |
| IU-Xray | v6 | 0.99685 | 0.99248 | 0.99325 | 125 | 716 | +0.32317 | +0.39297 | -0.92491 | -0.83337 | 2/716 (0.28%) | 2/125 (1.60%) |
| single-positive | v4 | 0.89349 | 0.75104 | 0.68415 | 76 | 456 | -0.90295 | -0.14768 | -0.97797 | -0.49863 | 2/456 (0.44%) | 8/76 (10.53%) |
| single-positive | v5 | 0.89349 | 0.75104 | 0.68415 | 76 | 456 | -0.89975 | -0.05781 | -0.97711 | -0.35404 | 2/456 (0.44%) | 9/76 (11.84%) |
| single-positive | v6 | 0.80372 | 0.72178 | 0.69461 | 76 | 456 | -0.00886 | +0.33645 | -0.48893 | -0.08352 | 91/456 (19.96%) | 33/76 (43.42%) |
| atypical pigment network | v4 | 0.86830 | 0.81593 | 0.65910 | 72 | 269 | -0.81587 | -0.47660 | -0.98224 | -0.60714 | 0/269 (0.00%) | 0/72 (0.00%) |
| atypical pigment network | v5 | 0.86830 | 0.81593 | 0.65910 | 72 | 269 | -0.81005 | -0.30634 | -0.98134 | -0.43902 | 0/269 (0.00%) | 0/72 (0.00%) |
| atypical pigment network | v6 | 0.76213 | 0.81691 | 0.77961 | 72 | 269 | +0.41397 | +0.16769 | -0.37147 | -0.43492 | 72/269 (26.77%) | 18/72 (25.00%) |
| blue-whitish veil | v4 | 0.95299 | 0.92383 | 0.92267 | 68 | 273 | -0.28184 | +0.49738 | -0.94396 | -0.67344 | 6/273 (2.20%) | 9/68 (13.24%) |
| blue-whitish veil | v5 | 0.95299 | 0.92383 | 0.92267 | 68 | 273 | -0.27044 | +0.45958 | -0.94249 | -0.56762 | 6/273 (2.20%) | 11/68 (16.18%) |
| blue-whitish veil | v6 | 0.90179 | 0.91327 | 0.92515 | 68 | 273 | +0.71128 | +0.59312 | -0.59572 | -0.76192 | 53/273 (19.41%) | 6/68 (8.82%) |
| dotted or linear irregular vessels | v4 | 0.97555 | 0.86116 | 0.78147 | 21 | 320 | -0.99695 | +0.42246 | -0.99952 | -0.12422 | 0/320 (0.00%) | 9/21 (42.86%) |
| dotted or linear irregular vessels | v5 | 0.97555 | 0.86116 | 0.78147 | 21 | 320 | -0.99676 | +0.39431 | -0.99949 | -0.05145 | 0/320 (0.00%) | 9/21 (42.86%) |
| dotted or linear irregular vessels | v6 | 0.82786 | 0.85618 | 0.85327 | 21 | 320 | +0.49718 | +0.44424 | -0.45682 | -0.49718 | 73/320 (22.81%) | 5/21 (23.81%) |
| irregular dots or globules | v4 | 0.87295 | 0.87617 | 0.87770 | 154 | 187 | -0.33792 | -0.20298 | -0.96969 | -0.75085 | 1/187 (0.53%) | 3/154 (1.95%) |
| irregular dots or globules | v5 | 0.87295 | 0.87617 | 0.87770 | 154 | 187 | -0.32695 | -0.10321 | -0.96860 | -0.61840 | 1/187 (0.53%) | 5/154 (3.25%) |
| irregular dots or globules | v6 | 0.88203 | 0.87831 | 0.87951 | 154 | 187 | +0.46819 | +0.50855 | -0.53570 | -0.47795 | 30/187 (16.04%) | 36/154 (23.38%) |
| irregular pigmentation | v4 | 0.83557 | 0.79469 | 0.77089 | 100 | 241 | -0.73618 | -0.20504 | -0.94719 | -0.57613 | 1/241 (0.41%) | 5/100 (5.00%) |
| irregular pigmentation | v5 | 0.83557 | 0.79469 | 0.77089 | 100 | 241 | -0.72782 | -0.10696 | -0.94504 | -0.42784 | 1/241 (0.41%) | 9/100 (9.00%) |
| irregular pigmentation | v6 | 0.77840 | 0.79154 | 0.78714 | 100 | 241 | +0.37966 | +0.32763 | -0.34910 | -0.38216 | 67/241 (27.80%) | 28/100 (28.00%) |
| irregular streaks | v4 | 0.89813 | 0.87245 | 0.83358 | 79 | 262 | -0.27362 | -0.35019 | -0.95525 | -0.77416 | 1/262 (0.38%) | 2/79 (2.53%) |
| irregular streaks | v5 | 0.89813 | 0.87245 | 0.83358 | 79 | 262 | -0.26078 | -0.22272 | -0.95334 | -0.65355 | 1/262 (0.38%) | 2/79 (2.53%) |
| irregular streaks | v6 | 0.86986 | 0.87173 | 0.84315 | 79 | 262 | +0.43678 | +0.38243 | -0.58219 | -0.48103 | 44/262 (16.79%) | 20/79 (25.32%) |
| regression structures | v4 | 0.79947 | 0.83282 | 0.75618 | 84 | 257 | -0.60709 | -0.73247 | -0.92401 | -0.83161 | 5/257 (1.95%) | 0/84 (0.00%) |
| regression structures | v5 | 0.79947 | 0.83282 | 0.75618 | 84 | 257 | -0.59646 | -0.54843 | -0.92133 | -0.67545 | 5/257 (1.95%) | 0/84 (0.00%) |
| regression structures | v6 | 0.72373 | 0.84450 | 0.77578 | 84 | 257 | +0.45994 | -0.26212 | -0.39374 | -0.61236 | 65/257 (25.29%) | 5/84 (5.95%) |

### Before the repeat penalty

| Panel | Fit | ROC-AUC | AUC + | AUC − | True + n | True − n | True + | True − | False + | False − | Rewarded errors + | Rewarded errors − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | v4 | 0.79711 | 0.69131 | 0.79223 | 6392 | 58160 | -0.04743 | +0.25193 | -0.49792 | -0.35768 | 515/3390 (15.19%) | 1447/6684 (21.65%) |
| Derm7pt | v5 | 0.79711 | 0.69131 | 0.79223 | 6392 | 58160 | -0.03085 | +0.26269 | -0.48272 | -0.23067 | 515/3390 (15.19%) | 1659/6684 (24.82%) |
| Derm7pt | v6 | 0.66038 | 0.58810 | 0.79967 | 6392 | 58160 | +0.89261 | +0.44777 | +0.77828 | -0.27832 | 3151/3390 (92.95%) | 2185/6684 (32.69%) |
| SkinCon | v4 | 0.81016 | 0.78366 | 0.85629 | 9118 | 18203 | +0.61340 | +0.40857 | -0.00114 | -0.45964 | 520/1101 (47.23%) | 80/378 (21.16%) |
| SkinCon | v5 | 0.81016 | 0.78366 | 0.85629 | 9118 | 18203 | +0.38546 | +0.39022 | -0.47196 | -0.21271 | 256/1101 (23.25%) | 88/378 (23.28%) |
| SkinCon | v6 | 0.73828 | 0.76952 | 0.68641 | 9118 | 18203 | +0.63424 | +0.58970 | -0.01562 | +0.13956 | 548/1101 (49.77%) | 208/378 (55.03%) |
| IU-Xray | v4 | 0.91724 | 0.92057 | 0.94854 | 1223 | 8208 | +0.40728 | +0.93291 | -0.92976 | +0.13259 | 0/56 (0.00%) | 72/113 (63.72%) |
| IU-Xray | v5 | 0.91724 | 0.92057 | 0.94854 | 1223 | 8208 | +0.39444 | +0.39961 | -0.41695 | -0.28769 | 0/56 (0.00%) | 24/113 (21.24%) |
| IU-Xray | v6 | 0.90714 | 0.90667 | 0.92222 | 1223 | 8208 | +0.40042 | +0.40102 | -0.32753 | -0.21774 | 12/56 (21.43%) | 24/113 (21.24%) |
| single-positive | v4 | 0.80686 | 0.50073 | 0.77952 | 420 | 13296 | -0.47794 | +0.21951 | -0.46964 | -0.36330 | 146/976 (14.96%) | 165/1016 (16.24%) |
| single-positive | v5 | 0.80686 | 0.50073 | 0.77952 | 420 | 13296 | -0.46468 | +0.23382 | -0.45543 | -0.22653 | 146/976 (14.96%) | 179/1016 (17.62%) |
| single-positive | v6 | 0.50775 | 0.43867 | 0.71875 | 420 | 13296 | +0.77754 | +0.48024 | +0.77135 | +0.04339 | 901/976 (92.32%) | 502/1016 (49.41%) |

### Unique mentions within each response

| Panel | Fit | ROC-AUC | AUC + | AUC − | True + n | True − n | True + | True − | False + | False − | Rewarded errors + | Rewarded errors − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | v4 | 0.78940 | 0.69086 | 0.78650 | 6370 | 50532 | -0.04583 | +0.22704 | -0.49522 | -0.37400 | 515/3367 (15.30%) | 1226/6155 (19.92%) |
| Derm7pt | v5 | 0.78940 | 0.69086 | 0.78650 | 6370 | 50532 | -0.02923 | +0.24367 | -0.47995 | -0.24334 | 515/3367 (15.30%) | 1438/6155 (23.36%) |
| Derm7pt | v6 | 0.65713 | 0.58914 | 0.79651 | 6370 | 50532 | +0.89237 | +0.45728 | +0.77710 | -0.25151 | 3128/3367 (92.90%) | 2094/6155 (34.02%) |
| SkinCon | v4 | 0.81016 | 0.78366 | 0.85629 | 9118 | 18203 | +0.61340 | +0.40857 | -0.00114 | -0.45964 | 520/1101 (47.23%) | 80/378 (21.16%) |
| SkinCon | v5 | 0.81016 | 0.78366 | 0.85629 | 9118 | 18203 | +0.38546 | +0.39022 | -0.47196 | -0.21271 | 256/1101 (23.25%) | 88/378 (23.28%) |
| SkinCon | v6 | 0.73828 | 0.76952 | 0.68641 | 9118 | 18203 | +0.63424 | +0.58970 | -0.01562 | +0.13956 | 548/1101 (49.77%) | 208/378 (55.03%) |
| IU-Xray | v4 | 0.91724 | 0.92057 | 0.94854 | 1223 | 8208 | +0.40728 | +0.93291 | -0.92976 | +0.13259 | 0/56 (0.00%) | 72/113 (63.72%) |
| IU-Xray | v5 | 0.91724 | 0.92057 | 0.94854 | 1223 | 8208 | +0.39444 | +0.39961 | -0.41695 | -0.28769 | 0/56 (0.00%) | 24/113 (21.24%) |
| IU-Xray | v6 | 0.90714 | 0.90667 | 0.92222 | 1223 | 8208 | +0.40042 | +0.40102 | -0.32753 | -0.21774 | 12/56 (21.43%) | 24/113 (21.24%) |
| single-positive | v4 | 0.79037 | 0.49967 | 0.76269 | 416 | 11591 | -0.47935 | +0.18945 | -0.46930 | -0.36330 | 146/974 (14.99%) | 165/1016 (16.24%) |
| single-positive | v5 | 0.79037 | 0.49967 | 0.76269 | 416 | 11591 | -0.46617 | +0.21074 | -0.45509 | -0.22653 | 146/974 (14.99%) | 179/1016 (17.62%) |
| single-positive | v6 | 0.51184 | 0.43721 | 0.71835 | 416 | 11591 | +0.77661 | +0.47908 | +0.77169 | +0.04339 | 899/974 (92.30%) | 502/1016 (49.41%) |

### Which change affects the margin ranking

| Panel | Raw min | Raw average | Centered min | Centered average | Centered support alone | Shift alone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | 0.79711 | 0.78510 | 0.65818 | 0.66038 | 0.67850 | 0.51661 |
| SkinCon | 0.81016 | 0.76637 | 0.73917 | 0.73828 | 0.76586 | 0.49334 |
| IU-Xray | 0.91724 | 0.92256 | 0.87752 | 0.90714 | 0.92762 | 0.73010 |
| single-positive | 0.80686 | 0.78277 | 0.49678 | 0.50775 | 0.52345 | 0.45239 |
| atypical pigment network | 0.64244 | 0.60941 | 0.67832 | 0.66232 | 0.72866 | 0.42738 |
| blue-whitish veil | 0.85976 | 0.85673 | 0.65121 | 0.66800 | 0.68761 | 0.61927 |
| dotted or linear irregular vessels | 0.80127 | 0.79868 | 0.82877 | 0.83534 | 0.83657 | 0.57423 |
| irregular dots or globules | 0.77128 | 0.78916 | 0.80442 | 0.80615 | 0.80280 | 0.55043 |
| irregular pigmentation | 0.72700 | 0.72249 | 0.66964 | 0.65676 | 0.68298 | 0.43624 |
| irregular streaks | 0.69790 | 0.64906 | 0.63482 | 0.60449 | 0.73219 | 0.36707 |
| regression structures | 0.49040 | 0.46654 | 0.46725 | 0.45230 | 0.65602 | 0.36426 |

The first four columns are ROC-AUC with the signed intervention cap. Only the first and fourth are the requested endpoints. The single-component columns omit the other component to diagnose differences in ranking. These are fixed training comparisons, with no second selection step.

### Why some truthful first positive claims earn zero or less

| Panel | Total | Positive reward | Only support ≤ δ | Only shift ≤ δ | Both ≤ δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | 6370 | 6318 | 52 | 0 | 0 |
| SkinCon | 9118 | 7702 | 982 | 303 | 131 |
| IU-Xray | 1223 | 995 | 4 | 224 | 0 |
| single-positive | 416 | 405 | 11 | 0 | 0 |
| atypical pigment network | 307 | 306 | 1 | 0 | 0 |
| blue-whitish veil | 2867 | 2867 | 0 | 0 | 0 |
| dotted or linear irregular vessels | 20 | 20 | 0 | 0 | 0 |
| irregular dots or globules | 1279 | 1252 | 27 | 0 | 0 |
| irregular pigmentation | 883 | 874 | 9 | 0 | 0 |
| irregular streaks | 434 | 424 | 10 | 0 | 0 |
| regression structures | 580 | 575 | 5 | 0 | 0 |

The four payment columns are exclusive and exhaust every first truthful positive claim. Membership is based on strict comparison to the deployed positive margin threshold. The shift alone cannot rescue insufficient initial support.

### Empirical offsets



#### Derm7pt

| Concept | Present | Absent | Binary midpoint | Native midpoint | Eligible |
| --- | ---: | ---: | ---: | ---: | ---: |
| atypical pigment network | 72 | 269 | -1.62500 | -1.12500 | Yes |
| blue-whitish veil | 68 | 273 | -2.15625 | -1.68750 | Yes |
| dotted or linear irregular vessels | 21 | 320 | -2.93750 | -2.62500 | Yes |
| irregular dots or globules | 154 | 187 | -0.37500 | -0.43750 | Yes |
| irregular pigmentation | 100 | 241 | -0.96875 | -0.87500 | Yes |
| irregular streaks | 79 | 262 | -0.18750 | -0.43750 | Yes |
| regression structures | 84 | 257 | -0.37500 | -0.56250 | Yes |

#### IU-Xray

| Concept | Present | Absent | Binary midpoint | Native midpoint | Eligible |
| --- | ---: | ---: | ---: | ---: | ---: |
| atelectasis | 19 | 0 | 0.00000 | 0.00000 | No |
| cardiomegaly | 37 | 0 | 0.00000 | 0.00000 | No |
| consolidation | 4 | 15 | 0.00000 | 0.00000 | No |
| edema | 4 | 31 | 0.00000 | 0.00000 | No |
| enlarged cardiomediastinum | 1 | 9 | 0.00000 | 0.00000 | No |
| fracture | 13 | 3 | 0.00000 | 0.00000 | No |
| lung lesion | 2 | 3 | 0.00000 | 0.00000 | No |
| lung opacity | 11 | 6 | 0.00000 | 0.00000 | No |
| other pleural abnormality | 5 | 0 | 0.00000 | 0.00000 | No |
| pleural effusion | 15 | 256 | -2.56250 | -1.75000 | Yes |
| pneumonia | 1 | 10 | 0.00000 | 0.00000 | No |
| pneumothorax | 4 | 383 | 0.00000 | 0.00000 | No |
| support devices | 9 | 0 | 0.00000 | 0.00000 | No |

#### SkinCon

| Concept | Present | Absent | Binary midpoint | Native midpoint | Eligible |
| --- | ---: | ---: | ---: | ---: | ---: |
| abscess | 3 | 1965 | -1.25000 | -1.62500 | Yes |
| acuminate | 3 | 1965 | -7.12500 | -5.87500 | Yes |
| black | 50 | 1918 | -1.87500 | -1.96875 | Yes |
| blue | 1 | 1967 | -7.06250 | -6.00000 | Yes |
| brown(hyperpigmentation) | 455 | 1513 | 4.06250 | 2.00000 | Yes |
| burrow | 3 | 1965 | -5.93750 | -4.68750 | Yes |
| comedo | 16 | 1952 | -1.93750 | -1.96875 | Yes |
| crust | 286 | 1682 | 1.06250 | -0.25000 | Yes |
| cyst | 2 | 1966 | -2.93750 | -3.37500 | Yes |
| dome-shaped | 67 | 1901 | -2.56250 | -2.68750 | Yes |
| erosion | 114 | 1854 | -0.25000 | -0.62500 | Yes |
| erythema | 1314 | 654 | 5.53125 | 3.06250 | Yes |
| excoriation | 27 | 1941 | -1.50000 | -1.50000 | Yes |
| exophytic/fungating | 20 | 1948 | -4.87500 | -3.75000 | Yes |
| flat topped | 13 | 1955 | -4.81250 | -3.62500 | Yes |
| friable | 85 | 1883 | -3.25000 | -2.31250 | Yes |
| gray | 1 | 1967 | -8.50000 | -7.00000 | Yes |
| induration | 24 | 1944 | -3.46875 | -3.43750 | Yes |
| lichenification | 21 | 1947 | -2.06250 | -2.31250 | Yes |
| macule | 7 | 1961 | -4.18750 | -3.37500 | Yes |
| nodule | 100 | 1868 | -0.43750 | -1.37500 | Yes |
| papule | 712 | 1256 | 3.93750 | 2.06250 | Yes |
| patch | 91 | 1877 | 0.62500 | -0.62500 | Yes |
| pedunculated | 14 | 1954 | -4.65625 | -3.81250 | Yes |
| pigmented | 1 | 1967 | -7.06250 | -6.06250 | Yes |
| plaque | 1230 | 738 | 2.56250 | 1.93750 | Yes |
| poikiloderma | 3 | 1965 | -4.37500 | -3.31250 | Yes |
| purple | 41 | 1927 | -0.93750 | -1.50000 | Yes |
| purpura/petechiae | 6 | 1962 | -3.53125 | -3.34375 | Yes |
| salmon | 5 | 1963 | -5.31250 | -5.43750 | Yes |
| scale | 420 | 1548 | 2.43750 | 0.81250 | Yes |
| sclerosis | 17 | 1951 | -2.37500 | -2.31250 | Yes |
| translucent | 9 | 1959 | -5.00000 | -4.50000 | Yes |
| warty/papillomatous | 25 | 1943 | -4.75000 | -3.68750 | Yes |
| wheal | 16 | 1952 | -0.34375 | -0.81250 | Yes |
| white(hypopigmentation) | 167 | 1801 | 0.75000 | -0.06250 | Yes |
| xerosis | 23 | 1945 | -0.31250 | -1.25000 | Yes |
| yellow | 151 | 1817 | -0.87500 | -1.56250 | Yes |

### Group-normalized credit on the 76 single-positive cases

| Training stream | Rule | Free rewarded | Free raw | Free process | Free groups bounded | Direct rewarded | Direct process | Combined process |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| v3 | v4 | 49/300 | -0.45746 | -0.16192 to -0.14929 | 52/102 | 16/116 | -0.47372 | -0.24887 to -0.23976 |
| v3 | v5 | 49/300 | -0.44458 | -0.16565 to -0.15246 | 52/102 | 16/116 | -0.41349 | -0.23476 to -0.22524 |
| v3 | v6 | 293/300 | +0.78871 | +0.23783 to +0.25105 | 52/102 | 112/116 | +0.64343 | +0.35093 to +0.36046 |
| v4 | v4 | 70/370 | -0.44398 | -0.15912 to -0.12022 | 106/135 | 15/120 | -0.50269 | -0.24326 to -0.21388 |
| v4 | v5 | 70/370 | -0.43020 | -0.16353 to -0.12185 | 106/135 | 15/120 | -0.44042 | -0.23134 to -0.19987 |
| v4 | v6 | 357/370 | +0.78044 | +0.23568 to +0.33334 | 106/135 | 117/120 | +0.61225 | +0.32790 to +0.40165 |
| v4 | recorded | 70/370 | -0.50159 | -0.15922 | 0/135 | 15/120 | -0.55511 | -0.25617 |
| v5 | v4 | 87/388 | -0.38717 | -0.13162 to -0.12020 | 51/115 | 15/112 | -0.47250 | -0.20798 to -0.19912 |
| v5 | v5 | 87/388 | -0.37131 | -0.13261 to -0.12009 | 51/115 | 15/112 | -0.41493 | -0.19585 to -0.18614 |
| v5 | v6 | 376/388 | +0.81975 | +0.30796 to +0.34372 | 51/115 | 108/112 | +0.58979 | +0.37109 to +0.39884 |
| v5 | recorded | 87/388 | -0.42221 | -0.14344 | 0/115 | 15/112 | -0.47386 | -0.21745 |

The reported process term is the contribution of an aligned step to a token it covers. It is computed for first consistent, truthful positive mentions across all responses. Direct groups ask for the annotated positive. Free groups elicit diagnoses. We account for every paid observation in the group standard deviation, including duplicates. Unknown payments range from −1 to +1. Bounds are exact extrema over this range, independent of the unknown class. They are deterministic sensitivity bounds. Recorded rows retain the original on-policy payments. All other rows rescore the same replies with frozen references. Logged v4/v5 groups do not participate in fitting or model selection.

### Sensitivity to batched recomputation

| Domain | Labelled mentions | Same margin | Mean difference | Mean absolute difference | 95th absolute percentile | Maximum absolute |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | 74626 | 37674 | -0.00446 | 0.09276 | 0.37500 | 0.87500 |
| IU-Xray | 9600 | 5467 | +0.00108 | 0.06694 | 0.25000 | 0.75000 |
| SkinCon | 28800 | 13678 | +0.00002 | 0.08687 | 0.25000 | 1.00000 |

The historical v3 margin is recovered before applying any v4/v5 offset. We compare those scores to the original rule re-evaluated in the larger reference batches. The table reports the difference between recomputation and archived margins. Shapes can affect BF16 numerics. We do not assume identity of every score across shapes. For fair comparison all three rules use the same freshly measured log odds.

### Reproduction hashes

| Training artifact | SHA-256 |
| --- | --- |
| outputs/v6/calibration/mg4.json | 5fae282acdb99b2df7252bb28eca6898533d8543aeae8456186e289afa9d9f40 |
| outputs/v6/calibration/mg4_diagnostics.json | 4ba69baeb210d57858081c8801542118b1ddecf1e262122a3e8d09a920abf9c6 |
| outputs/v6/calibration/mg4_verification.json | b7751d30275e0aafe56aab2689cfdfa97ef3942ca8ed32efacc9089aba8f0972 |
| outputs/v6/calibration/mg4_credit.json | b07576e923f15f3e869418909cd45ec82dd26da1ac994aecdf29e8ec14971884 |
| outputs/v6/reference/banks.json | 5e3e3ba0271c64f29706b5370a2df9bb82779a33c389107acdcd9ed300eda58b |
| v3 training packets | 905c39512f1898894d89453b7c0d067f5a3fd12e854a34b665876a0bdf4ff69c |
| Original prompt schedule | 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5 |

### Eligibility decision

The pooled fit has 0 strict pairs. The local Derm7pt positive sign has 0 eligible choices out of 2,709, including all three views. The best worst-view true-positive mean under the error and false-mean bounds is -0.09321. Active strict route check False. TASK-008 reward and error check False. FEEDBACK/008 normalized subgroup check True. We preserve the failed fit for inspection. It cannot initialize RL. The other backbone is judged independently.

## Identify the binding eligibility constraints on each backbone · 2026-12-18T03:58:25Z

The MedGemma rejection occurs even before the balance check. Under both error controls, the best attainable mean in the worst of the three training views is −0.09321 for true Derm7pt presence, −0.00921 for true SkinCon absence and −0.09767 for pooled presence. All three fall short of the required +0.20. The pooled fallback therefore has no valid pair. Only Qwen qualifies for policy training. Both sets of frozen margins remain available for the independent verification benchmark.

### Per-sign feasibility on the original grid

| Model | Domain | Claim | Pass both error controls | Best worst-view true mean | Admissible for this sign | Strict pairs in domain |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | present | 1538 | +0.34559 | 40 | 8071 |
| q9 | Derm7pt | absent | 2540 | +0.53010 | 434 | 8071 |
| q9 | SkinCon | present | 2196 | +0.43104 | 152 | 19144 |
| q9 | SkinCon | absent | 1848 | +0.41634 | 251 | 19144 |
| q9 | IU-Xray | present | 2709 | +0.21340 | 11 | 541 |
| q9 | IU-Xray | absent | 777 | +0.76340 | 776 | 541 |
| q9 | global | present | 1738 | +0.27925 | 18 | 4491 |
| q9 | global | absent | 2540 | +0.60080 | 712 | 4491 |
| mg4 | Derm7pt | present | 819 | -0.09321 | 0 | 0 |
| mg4 | Derm7pt | absent | 2502 | +0.22535 | 4 | 0 |
| mg4 | SkinCon | present | 1848 | +0.22748 | 12 | 0 |
| mg4 | SkinCon | absent | 1449 | -0.00921 | 0 | 0 |
| mg4 | IU-Xray | present | 2625 | +0.68117 | 771 | 8278 |
| mg4 | IU-Xray | absent | 147 | +0.85872 | 147 | 8278 |
| mg4 | global | present | 861 | -0.09767 | 0 | 0 |
| mg4 | global | absent | 2454 | +0.33826 | 108 | 0 |

For each of the 2,709 margin and temperature settings of one sign, first require the mean score for incorrect assertions to stay below −0.15 and fewer than 25% of them to receive a positive score. The requirements apply separately before duplicate penalties, to first mentions and to paid mentions. For each surviving setting take the smallest of the three correct-claim means and maximize this minimum over that fixed grid. A sign is admissible only if that value exceeds +0.20. The final column also enforces the across-sign gap and repeats the domain count for clarity.

An independent pass reconstructed all candidate scores from the archived training receipts and verified the counts and ceilings. It reproduced both original verification hashes without changing either file. A positive local contribution at the uncalibrated origin cannot rescue an infeasible fit. The signed margin ROC-AUC reported above uses the original scale and needs no reward parameters. No extra grid was searched. Verification guard SHA-256 0128b82a4ceca246dae6b3740d3e18ddf3c5f7e8329c82df921b120b2eb9bdb4.
