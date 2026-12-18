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
