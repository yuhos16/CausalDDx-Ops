# TASK-010 · Count 3217 gates that disappear under tied terminal credit on fixed draws

## Count 3217 gates that disappear under tied terminal credit on fixed draws · 2026-12-18T10:35:47Z

At least 3,217 of 7,555 logged gate events (42.58%) in full Qwen training disappear when the flip term alone is set to zero on those same draws. The gate remains enabled in this calculation. The two prior runs are complete. The new arm is shown only through its first three verified updates. This exploratory lower bound uses training receipts only.

### Why the lower bound is observable

A correct answer has clinical reward 1. A valid format adds 0.1. The flip term adds 0.25 times a nonnegative change in answer probability. The gate is eligible only above the group mean terminal reward and with negative mean evidence. Take a group of eight valid, correct responses. Removing the flip term gives every response 1.1. The terminal advantage is then zero and none of the eight can trigger the gate. The additive observation reward still operates. An explicit replay through the training function confirmed that a tied group retains local observation credit.

We certified 13,953 of 19,200 full-policy prompt groups this way. We required the entire 256-response update to have valid formatting and the eight recorded exact-answer bits all to equal one. Two training targets containing an ampersand were excluded from certification to avoid any uncertainty from entity normalization. Neither appeared among these prompts. Of the certified groups, 1,332 contained at least one gate event. Every logged event also passed the sign test in the advantage implementation. We found zero sign disagreements between ordinary and compensated summation.

The bound counts events. It gives no estimate of gradient magnitude, net change in gate frequency after retraining, or attribution of a clinical effect. Gate decisions in other groups could move in either direction. The fixed-budget comparison captures the overall effect of adding flip credit with the gate enabled, including this dependence on the group mean. The fourth factorial cell is absent.

### Recorded decisions

Candidates are exact answers with at least one aligned observation. Eligible counts actual selections of an observation for the answer-flip comparison. Certified gates are the lower-bound events.

| Policy | Steps | Responses | All-valid updates | Candidates | Eligible | Gated correct | All gates | Certified gates |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Full | 600 | 153600 | 592 | 126483 | 126483 | 7484 | 7555 | 3217 |
| Without flip | 3 | 768 | 3 | 620 | 0 | 66 | 67 | 0 |
| Without gate and flip | 600 | 153600 | 594 | 127371 | 0 | 0 | 0 | 0 |

| Policy | Updates | Groups | Certified groups | Negative means in certified groups | Certified groups with gate | Certified gates | All gates |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Full | 1-200 | 6400 | 4391 | 7328 | 685 | 1596 | 4091 |
| Full | 201-400 | 6400 | 4680 | 5473 | 335 | 842 | 1957 |
| Full | 401-600 | 6400 | 4882 | 5107 | 312 | 779 | 1507 |
| Without flip | 1-3 | 96 | 54 | 148 | 0 | 0 | 67 |
| Without gate and flip | 1-200 | 6400 | 4405 | 7733 | 0 | 0 | 0 |
| Without gate and flip | 201-400 | 6400 | 4711 | 6017 | 0 | 0 | 0 |
| Without gate and flip | 401-600 | 6400 | 4940 | 5529 | 0 | 0 | 0 |

### What was matched at the start

For both of the first updates, all three pipelines recorded snapshot zero. The 64 prompts, their order, initialization, and seed match. A signature records the exact-answer bit and ordered concept hashes and polarities. It omits the score, gate, free text, and answer string. Common counts allow permutations within each group using multiplicity. Correctness changes compare corresponding draw positions. These are checks of recorded agreement, with no assumption of token-level identity or of paired random errors across training runs.

| Compared with full | Same position / 512 | Common / 512 | Same multiset / 64 | Correctness changes / 512 |
| --- | ---: | ---: | ---: | ---: |
| Without flip | 503 | 503 | 57 | 4 |
| Without gate and flip | 498 | 498 | 51 | 5 |

### Evidence

The syntax trees of nine functions implementing reward, normalization, gating, logging and seed assignment agreed at the recorded source revisions. Their combined digest is 98f31d4c5231ada719b96f9a807f7b68aa7b8fc80b4200032409225508c0bc06. The local program has SHA-256 0cb18f1e42525cf6509bf59062fa1f1b62d6b5bb0ad0864ffdfeec952dbff878. Aggregate SHA-256 989760d06ecefca5ef0d2e398c0b6aba007f1cfadc87bf4007863ae7deca6446. Guard SHA-256 4a0b05d619aef1ae356bbe0becf0a1c3ce456309583c5340799c8ff5780b1bee. Histories include exactly the stated number of updates and claim files are concatenated in update and rank order.

| Policy | Steps | Recorded code | History SHA-256 | Receipt SHA-256 |
| --- | ---: | ---: | ---: | ---: |
| Full | 600 | e1367136e24c504cec355c7a31ff09d76c63ebe4 | 936ab7daf4b2d75e701814ccef835725ec3e93ee690dafe47d22daa850c4c836 | 854f59362b0c78fa56958b123d2b2d2ccf62876ede8a9144b584ea499ebd858a |
| Without flip | 3 | b1f9a0d6b681395d3b55ef0b0707e66b37453e68 | 7d334043037529777dbe97ab08a821689a1e1e042e350b2af296011c4ac3bbc9 | 24a9a44ecc861d46108a9de932ca51f553e0cb50ac8257f5ca10214c3d6e9644 |
| Without gate and flip | 600 | ab51749d06ac16abbd73e4935610ee5afaa68e8d | e900d347581d7051d0c90cb098d8fcfb0f97e56bcfd97bd8a5556ca7f65a9b0f | f51f484bcf7b0c79e8f02e44ddc9c109ecc2cb98a7ea76c2244d4c82865c4da1 |

## Check training gates against explicit evidence on matched prompts · 2026-12-18T11:51:48Z

**Exploratory training diagnostic.** Of 7,555 Qwen gate events, 3,683 had only explicitly supported aligned claims, 489 had at least one known contradiction and 3,383 had incomplete annotations without a known contradiction. A gate event cannot serve as a factual error label. In the strictest matched subset of 91 training cases the gate fired on 12.83% of supported responses and 11.67% of responses with a contradiction, after equal weighting of cases. The difference was -1.16 percentage points. This subset gives no clear evidence of preferential gating of contradictions.

### Comparison within the same training prompt

Restrict to the previously certified groups with eight exact answers in a fully valid update. For each response, require at least one aligned claim and a known training label for every aligned claim. Exclude repeated logged concept keys and any score of exactly −0.5. This also drops any coincidental match to the duplicate penalty. Require one response of each kind in the same group. The second row additionally requires the same unordered set of concept keys. With these restrictions all informative groups came from Derm7pt.

For each group or matched concept set, calculate rates separately for supported and contradicted responses. Give each concept set equal weight within its prompt visit, then average visits within case and weight cases equally. S means all aligned concepts have the correct polarity. C means at least one has the wrong polarity. Negative means the arithmetic mean claim score is below zero. The gate additionally requires terminal reward above the group mean. The last three counts compare the two gate rates within each case. The two rows select different cases.

| Matching | Cases | Visits | Sets | S responses | C responses | S negative % | C negative % | S gate % | C gate % | C minus S pp | C higher | C lower | Equal |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Prompt | 196 | 552 | 552 | 2761 | 1628 | 18.54 | 27.62 | 6.12 | 9.66 | +3.55 | 44 | 29 | 123 |
| Prompt and concepts | 91 | 209 | 220 | 543 | 563 | 34.68 | 37.28 | 12.83 | 11.67 | -1.16 | 5 | 10 | 76 |

Matching the prompt alone gave +3.55 points. With the same concept set, the proportion with negative mean evidence changed by +2.60 points and gate rates were equal on 76 of 91 cases. These are observed comparisons among co-generated answers. They do not hold wording, ordering or response likelihood constant. The same case may recur during optimization. No causal effect or independent-sample interval is inferred.

### Accounting for every recorded event

Each category below concerns only logged, token-aligned claims. Supported and contradicted require complete labels. Partial contradiction includes both a known contradiction and an unlabelled claim. Unresolved means at least one unknown label and no known contradiction. Empty means no aligned claim. The all rows include repeats and the full set of available records, including unsupported and missing claims. Zero-sized categories are omitted. A certified row is a subset of its corresponding all row.

Retained is the mean fraction of positive terminal advantage left among gated responses. For mean score m below zero, it is 1 / (1 + exp(−3m)). Across all events the mean was 27.35%. Each event has equal weight in this average. Receipt data do not identify the original advantage magnitude, token-weighted loss or gradient. Additive process credit is separate. The last column gives counts excluded from matching by the repeat or score rule alone.

| Domain | Scope | Claims | Responses | Negative | Gated | Gate % | Retained % | Repeat filter |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| all | all | all | 153600 | 29289 | 7555 | 4.92 | 27.35 | 65 |
| all | all | supported | 87011 | 13953 | 3683 | 4.23 | 26.92 | 15 |
| all | all | contradicted | 7529 | 4097 | 484 | 6.43 | 38.49 | 5 |
| all | all | partial_contradiction | 15 | 11 | 5 | 33.33 | 41.22 | 0 |
| all | all | unresolved | 59043 | 11228 | 3383 | 5.73 | 26.20 | 45 |
| all | all | empty | 2 | 0 | 0 | 0.00 | — | 0 |
| all | certified | all | 111624 | 17908 | 3217 | 2.88 | 26.89 | 39 |
| all | certified | supported | 74871 | 10463 | 1123 | 1.50 | 24.23 | 10 |
| all | certified | contradicted | 2856 | 930 | 289 | 10.12 | 39.32 | 4 |
| all | certified | partial_contradiction | 10 | 7 | 3 | 30.00 | 41.33 | 0 |
| all | certified | unresolved | 33887 | 6508 | 1802 | 5.32 | 26.53 | 25 |
| Derm7pt | all | all | 38400 | 9628 | 2066 | 5.38 | 33.50 | 12 |
| Derm7pt | all | supported | 31874 | 6144 | 1573 | 4.94 | 31.93 | 7 |
| Derm7pt | all | contradicted | 6423 | 3459 | 484 | 7.54 | 38.49 | 5 |
| Derm7pt | all | partial_contradiction | 15 | 11 | 5 | 33.33 | 41.22 | 0 |
| Derm7pt | all | unresolved | 87 | 14 | 4 | 4.60 | 40.27 | 0 |
| Derm7pt | all | empty | 1 | 0 | 0 | 0.00 | — | 0 |
| Derm7pt | certified | all | 30264 | 5518 | 546 | 1.80 | 40.92 | 10 |
| Derm7pt | certified | supported | 27330 | 4571 | 252 | 0.92 | 42.73 | 6 |
| Derm7pt | certified | contradicted | 2856 | 930 | 289 | 10.12 | 39.32 | 4 |
| Derm7pt | certified | partial_contradiction | 10 | 7 | 3 | 30.00 | 41.33 | 0 |
| Derm7pt | certified | unresolved | 68 | 10 | 2 | 2.94 | 42.92 | 0 |
| SkinCon | all | all | 28800 | 2748 | 619 | 2.15 | 31.60 | 0 |
| SkinCon | all | supported | 27779 | 2171 | 619 | 2.23 | 31.60 | 0 |
| SkinCon | all | contradicted | 1021 | 577 | 0 | 0.00 | — | 0 |
| SkinCon | certified | all | 26400 | 1520 | 0 | 0.00 | — | 0 |
| SkinCon | certified | supported | 26400 | 1520 | 0 | 0.00 | — | 0 |
| IU-Xray | all | all | 9600 | 892 | 31 | 0.32 | 28.20 | 0 |
| IU-Xray | all | supported | 9515 | 831 | 31 | 0.33 | 28.20 | 0 |
| IU-Xray | all | contradicted | 85 | 61 | 0 | 0.00 | — | 0 |
| IU-Xray | certified | all | 9336 | 792 | 0 | 0.00 | — | 0 |
| IU-Xray | certified | supported | 9336 | 792 | 0 | 0.00 | — | 0 |
| Derm1M | all | all | 76800 | 16021 | 4839 | 6.30 | 24.17 | 53 |
| Derm1M | all | supported | 17843 | 4807 | 1460 | 8.18 | 19.51 | 8 |
| Derm1M | all | unresolved | 58956 | 11214 | 3379 | 5.73 | 26.19 | 45 |
| Derm1M | all | empty | 1 | 0 | 0 | 0.00 | — | 0 |
| Derm1M | certified | all | 45624 | 10078 | 2671 | 5.85 | 24.02 | 29 |
| Derm1M | certified | supported | 11805 | 3580 | 871 | 7.38 | 18.88 | 4 |
| Derm1M | certified | unresolved | 33819 | 6498 | 1800 | 5.32 | 26.51 | 25 |

### Verification

Used only training annotations and the 153,600 original training responses, with no new model calls. Labels were joined after the original policy had finished training. Unannotated concepts remain unknown. The independent tabular replay with pandas 3.0.1 matched 90 accounting cells and 10 matching schemes across the pooled and four domain panels, including empty sets. All four test configurations passed 795 tests each. No test outcome, reward or model selection enters this check.

- Reproducible script `scripts/audit_gate_support.py` at 076f502b9a8ebdeec6526de2de73c65b61521f261284def36e4b61d0a390e1c5.
- Training label digest 38455a8939b8706a35df7268bb476e991bcc571b58588f3acd91053d813f31fc.
- Input receipts 854f59362b0c78fa56958b123d2b2d2ccf62876ede8a9144b584ea499ebd858a.
- Aggregate 8ca4fbbb875be58b4a9a7ad6bb6bfdd17bd623e8b42b83fcf11f14b6f9d3c622.
- Independent check 7bc19ee84e491adf18fd434feea51aea7cc1fc9c39174ef5583f05f541aff157. The second implementation is a server-local validation script.

## Reconcile all three policy histories · 2026-12-18T11:58:42Z

At least 3,217 of 7,555 logged gate events (42.58%) in full Qwen training disappear when the flip term alone is set to zero on those same draws. The gate remains enabled in this calculation. All three runs have now been checked for all 600 updates. This exploratory lower bound uses training receipts only.

### Why the lower bound is observable

A correct answer has clinical reward 1. A valid format adds 0.1. The flip term adds 0.25 times a nonnegative change in answer probability. The gate is eligible only above the group mean terminal reward and with negative mean evidence. Take a group of eight valid, correct responses. Removing the flip term gives every response 1.1. The terminal advantage is then zero and none of the eight can trigger the gate. The additive observation reward still operates. An explicit replay through the training function confirmed that a tied group retains local observation credit.

We certified 13,953 of 19,200 full-policy prompt groups this way. We required the entire 256-response update to have valid formatting and the eight recorded exact-answer bits all to equal one. Two training targets containing an ampersand were excluded from certification to avoid any uncertainty from entity normalization. Neither appeared among these prompts. Of the certified groups, 1,332 contained at least one gate event. Every logged event also passed the sign test in the advantage implementation. We found zero sign disagreements between ordinary and compensated summation.

The bound counts events. It gives no estimate of gradient magnitude, net change in gate frequency after retraining, or attribution of a clinical effect. Gate decisions in other groups could move in either direction. The fixed-budget comparison captures the overall effect of adding flip credit with the gate enabled, including this dependence on the group mean. The fourth factorial cell is absent.

### Recorded decisions

Candidates are exact answers with at least one aligned observation. Eligible counts actual selections of an observation for the answer-flip comparison. Certified gates are the lower-bound events.

| Policy | Steps | Responses | All-valid updates | Candidates | Eligible | Gated correct | All gates | Certified gates |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Full | 600 | 153600 | 592 | 126483 | 126483 | 7484 | 7555 | 3217 |
| Without flip | 600 | 153600 | 594 | 127042 | 0 | 4120 | 4191 | 0 |
| Without gate and flip | 600 | 153600 | 594 | 127371 | 0 | 0 | 0 | 0 |

| Policy | Updates | Groups | Certified groups | Negative means in certified groups | Certified groups with gate | Certified gates | All gates |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Full | 1-200 | 6400 | 4391 | 7328 | 685 | 1596 | 4091 |
| Full | 201-400 | 6400 | 4680 | 5473 | 335 | 842 | 1957 |
| Full | 401-600 | 6400 | 4882 | 5107 | 312 | 779 | 1507 |
| Without flip | 1-200 | 6400 | 4440 | 7451 | 0 | 0 | 2417 |
| Without flip | 201-400 | 6400 | 4736 | 5646 | 0 | 0 | 1020 |
| Without flip | 401-600 | 6400 | 4950 | 5082 | 0 | 0 | 754 |
| Without gate and flip | 1-200 | 6400 | 4405 | 7733 | 0 | 0 | 0 |
| Without gate and flip | 201-400 | 6400 | 4711 | 6017 | 0 | 0 | 0 |
| Without gate and flip | 401-600 | 6400 | 4940 | 5529 | 0 | 0 | 0 |

### What was matched at the start

For both of the first updates, all three pipelines recorded snapshot zero. The 64 prompts, their order, initialization, and seed match. A signature records the exact-answer bit and ordered concept hashes and polarities. It omits the score, gate, free text, and answer string. Common counts allow permutations within each group using multiplicity. Correctness changes compare corresponding draw positions. These are checks of recorded agreement, with no assumption of token-level identity or of paired random errors across training runs.

| Compared with full | Same position / 512 | Common / 512 | Same multiset / 64 | Correctness changes / 512 |
| --- | ---: | ---: | ---: | ---: |
| Without flip | 503 | 503 | 57 | 4 |
| Without gate and flip | 498 | 498 | 51 | 5 |

### Evidence

The syntax trees of nine functions implementing reward, normalization, gating, logging and seed assignment agreed at the recorded source revisions. Their combined digest is 98f31d4c5231ada719b96f9a807f7b68aa7b8fc80b4200032409225508c0bc06. The local program has SHA-256 0cb18f1e42525cf6509bf59062fa1f1b62d6b5bb0ad0864ffdfeec952dbff878. Aggregate SHA-256 82fdcc743a62aa735536a61bf5aa6af9744169b7e1fe769ad6e7562aebdad2e5. Guard SHA-256 6e332d6fdf50a087cd57a833035dc0aa967128e06a2379562c1e8798de34b027. Histories include exactly the stated number of updates and claim files are concatenated in update and rank order.

| Policy | Steps | Recorded code | History SHA-256 | Receipt SHA-256 |
| --- | ---: | ---: | ---: | ---: |
| Full | 600 | e1367136e24c504cec355c7a31ff09d76c63ebe4 | 936ab7daf4b2d75e701814ccef835725ec3e93ee690dafe47d22daa850c4c836 | 854f59362b0c78fa56958b123d2b2d2ccf62876ede8a9144b584ea499ebd858a |
| Without flip | 600 | b1f9a0d6b681395d3b55ef0b0707e66b37453e68 | 5de5b346aaabeb6c71fa2bfeb076eb13f7c282976b3a3eac4ae88f278fc6bf0a | 0d3dd90b922f456f53f6a6a67488ec8e8e941f645bdf264877d46ca599e65a3d |
| Without gate and flip | 600 | ab51749d06ac16abbd73e4935610ee5afaa68e8d | e900d347581d7051d0c90cb098d8fcfb0f97e56bcfd97bd8a5556ca7f65a9b0f | f51f484bcf7b0c79e8f02e44ddc9c109ecc2cb98a7ea76c2244d4c82865c4da1 |
