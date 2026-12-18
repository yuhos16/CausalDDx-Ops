# TASK-009 · Investigate loss of checklist vocabulary in the fixed evidence score

## Investigate loss of checklist vocabulary in the fixed evidence score · 2026-12-18T09:01:11Z

Strict terminology is a material limitation of Joint. Occlusion supplied three distinct registered names in zero of 395 diagnoses on either backbone. Qwen VALOR also supplied fewer than three in every case, yet all 395 of its unmatched case and name pairs contained a complete checklist phrase inside a longer name. The initial audit covers nine completed policies. The final VALOR run on MedGemma is still in progress.

### Independent replay

We read the eight original shards per policy, rechecked input identities within each family, verified each prediction SHA-256 and scanned the structured responses with a separate opening and closing tag reader. Thirteen count fields were checked against the stored MedGemma pairs. Each name enters once per case regardless of repetition or polarity. The locked normalization decodes HTML entities, folds case and collapses whitespace. These columns count parsed observations, distinct case and concept pairs, exact matches, cases with at least one or at least three matches, supported and contradicted mentions, and true positives. Matching is necessary but insufficient for correctness. The number with at least three matches bounds how many diagnoses can satisfy the strict Joint definition.

| Family | Method | Parsed | Distinct pairs | Exact | Exact % | At least 1 / 395 | At least 3 / 395 | Supported | Contradicted | True + / 699 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | SFT | 1185 | 1185 | 1185 | 100.00 | 395 | 395 | 883 | 302 | 136 |
| q9 | Outcome | 1185 | 1185 | 1185 | 100.00 | 395 | 395 | 934 | 251 | 222 |
| q9 | Occlusion | 1131 | 1124 | 36 | 3.20 | 36 | 0 | 21 | 15 | 16 |
| q9 | VALOR | 1185 | 1185 | 790 | 66.67 | 395 | 0 | 399 | 391 | 215 |
| q9 | CausalDDx | 1185 | 1185 | 1185 | 100.00 | 395 | 395 | 1023 | 162 | 70 |
| mg4 | SFT | 1185 | 1184 | 1179 | 99.58 | 395 | 389 | 942 | 237 | 95 |
| mg4 | Outcome | 1185 | 1185 | 1181 | 99.66 | 395 | 391 | 943 | 238 | 125 |
| mg4 | Occlusion | 1170 | 1130 | 2 | 0.18 | 2 | 0 | 0 | 2 | 0 |
| mg4 | CausalDDx | 1185 | 1184 | 1041 | 87.92 | 395 | 251 | 892 | 149 | 150 |

### Why names failed to match

The first four categories after Unmatched partition that count in priority order. Spelling is a word-for-word match after Unicode normalization and replacing punctuation with spaces. Longer contains a complete checklist phrase within a larger word sequence. Training is an exact name from the training annotations after excluding the first two categories. Remaining covers the rest. Outside the training vocabulary, a complete phrase appearing in the observation body, distinct unmatched strings, the frequency of the most common unmatched name and median unmatched name length in characters are overlapping diagnostics. We exported no names or case data.

| Family | Method | Unmatched | Spelling | Longer | Training | Remaining | Outside training | Body phrase | Distinct strings | Most common | Median chars |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | SFT | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — |
| q9 | Outcome | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — |
| q9 | Occlusion | 1088 | 0 | 137 | 154 | 797 | 934 | 128 | 160 | 141 | 23.0 |
| q9 | VALOR | 395 | 0 | 395 | 0 | 0 | 395 | 395 | 8 | 167 | 35 |
| q9 | CausalDDx | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — |
| mg4 | SFT | 5 | 0 | 5 | 0 | 0 | 5 | 5 | 1 | 5 | 30 |
| mg4 | Outcome | 4 | 0 | 4 | 0 | 0 | 4 | 4 | 1 | 4 | 30.0 |
| mg4 | Occlusion | 1128 | 0 | 349 | 3 | 776 | 1125 | 349 | 855 | 28 | 72.0 |
| mg4 | CausalDDx | 143 | 0 | 0 | 0 | 143 | 143 | 0 | 2 | 142 | 18 |

In the MedGemma Occlusion arm, 1,125 of 1,128 unmatched pairs were outside the 136-name training inventory. Only two pairs matched the seven checklist concepts and both were false positives. There were 855 distinct unmatched strings. In contrast, 142 of 143 unmatched pairs for MedGemma CausalDDx used one name. The latter model had 251 cases with at least three exact matches and 150 true positives. Its own lexical coverage is therefore a limitation too.

A longer name can contain extra qualifiers, multiple findings, an unrelated claim or a synonym. The diagnostic does not establish semantic equivalence or prove that an unmatched name is false. The pre-existing Joint endpoint measures verifiable evidence in the specified vocabulary. It cannot by itself establish loss of clinical reasoning. Compare the separate direct checklist questions and controlled signed-assertion study for those claims. This is a post hoc failure analysis. All rules, primary decisions and ledger rows remain fixed.

### Provenance

The audit covers 3,555 diagnosis responses. The training source hash is eaae2a153d1492d0cc0eae2474eecdb58210b2be6cabb584dc1d29365e0148ea, program hash db9c3627d75d3cc2a7cef2e88827171b0bd6a5cc8e90c2f1028c80752429c05e and summary digest b0445c968aca092d2924498c738e023336d96991ded09e9f347174408167de07.

| Family | Method | Diagnosis prediction SHA-256 |
| --- | --- | ---: |
| q9 | SFT | b9b8df564b34023926ad97075fb0a6a626f4fef0b7094e45cd7b31209b6844fe |
| q9 | Outcome | bd93e07dc2adc2a5530324f03d6b748707a4152ae7de52713752a8410556a017 |
| q9 | Occlusion | 42d1f1010c6afdf96a182f82042fc91b138d55bf5d947a90a2d96f61d6b85dc0 |
| q9 | VALOR | 84f2ec1b4bb1002013cad5ade4c08a7d80029623b1caad8c1ea6743a9412d52a |
| q9 | CausalDDx | aea1157f7b42342f73f860e2336ddd2527c1dca098a2202132cf55c6e6c3b961 |
| mg4 | SFT | 55bbb330e7641e14f4edf415194bef60223c3fbd17bc6860fe632a748dc4c4a3 |
| mg4 | Outcome | 50cedd319f1f58f3ce9386e9f275b083346d0e12a6334ca4b72feaeb73451d25 |
| mg4 | Occlusion | 5e6e367679246187f4a562d5e883ad53ae85dd5c52fea22bee33576287fe8543 |
| mg4 | CausalDDx | 8da03bad2c8db1a165d4ef502c1a9cad45026be75a19345d7aa12fcf56740d94 |

## Reconcile vocabulary coverage in all ten matched policies · 2026-12-18T10:11:29Z

Strict terminology is a material limitation of Joint. Occlusion supplied three distinct registered names in zero of 395 diagnoses on either backbone. Qwen VALOR also supplied fewer than three in every case, yet all 395 of its unmatched case and name pairs contained a complete checklist phrase inside a longer name. The complete ten-policy audit reproduced the first nine records byte for byte and includes the MedGemma VALOR control.

### Independent replay

We read the eight original shards per policy, rechecked input identities within each family, verified each prediction SHA-256 and scanned the structured responses with a separate opening and closing tag reader. Thirteen count fields were checked against the stored MedGemma pairs. Each name enters once per case regardless of repetition or polarity. The locked normalization decodes HTML entities, folds case and collapses whitespace. These columns count parsed observations, distinct case and concept pairs, exact matches, cases with at least one or at least three matches, supported and contradicted mentions, and true positives. Matching is necessary but insufficient for correctness. The number with at least three matches bounds how many diagnoses can satisfy the strict Joint definition.

| Family | Method | Parsed | Distinct pairs | Exact | Exact % | At least 1 / 395 | At least 3 / 395 | Supported | Contradicted | True + / 699 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | SFT | 1185 | 1185 | 1185 | 100.00 | 395 | 395 | 883 | 302 | 136 |
| q9 | Outcome | 1185 | 1185 | 1185 | 100.00 | 395 | 395 | 934 | 251 | 222 |
| q9 | Occlusion | 1131 | 1124 | 36 | 3.20 | 36 | 0 | 21 | 15 | 16 |
| q9 | VALOR | 1185 | 1185 | 790 | 66.67 | 395 | 0 | 399 | 391 | 215 |
| q9 | CausalDDx | 1185 | 1185 | 1185 | 100.00 | 395 | 395 | 1023 | 162 | 70 |
| mg4 | SFT | 1185 | 1184 | 1179 | 99.58 | 395 | 389 | 942 | 237 | 95 |
| mg4 | Outcome | 1185 | 1185 | 1181 | 99.66 | 395 | 391 | 943 | 238 | 125 |
| mg4 | Occlusion | 1170 | 1130 | 2 | 0.18 | 2 | 0 | 0 | 2 | 0 |
| mg4 | VALOR | 1185 | 1185 | 1185 | 100.00 | 395 | 395 | 611 | 574 | 370 |
| mg4 | CausalDDx | 1185 | 1184 | 1041 | 87.92 | 395 | 251 | 892 | 149 | 150 |

### Why names failed to match

The first four categories after Unmatched partition that count in priority order. Spelling is a word-for-word match after Unicode normalization and replacing punctuation with spaces. Longer contains a complete checklist phrase within a larger word sequence. Training is an exact name from the training annotations after excluding the first two categories. Remaining covers the rest. Outside the training vocabulary, a complete phrase appearing in the observation body, distinct unmatched strings, the frequency of the most common unmatched name and median unmatched name length in characters are overlapping diagnostics. We exported no names or case data.

| Family | Method | Unmatched | Spelling | Longer | Training | Remaining | Outside training | Body phrase | Distinct strings | Most common | Median chars |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | SFT | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — |
| q9 | Outcome | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — |
| q9 | Occlusion | 1088 | 0 | 137 | 154 | 797 | 934 | 128 | 160 | 141 | 23.0 |
| q9 | VALOR | 395 | 0 | 395 | 0 | 0 | 395 | 395 | 8 | 167 | 35 |
| q9 | CausalDDx | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — |
| mg4 | SFT | 5 | 0 | 5 | 0 | 0 | 5 | 5 | 1 | 5 | 30 |
| mg4 | Outcome | 4 | 0 | 4 | 0 | 0 | 4 | 4 | 1 | 4 | 30.0 |
| mg4 | Occlusion | 1128 | 0 | 349 | 3 | 776 | 1125 | 349 | 855 | 28 | 72.0 |
| mg4 | VALOR | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — |
| mg4 | CausalDDx | 143 | 0 | 0 | 0 | 143 | 143 | 0 | 2 | 142 | 18 |

In the MedGemma Occlusion arm, 1,125 of 1,128 unmatched pairs were outside the 136-name training inventory. Only two pairs matched the seven checklist concepts and both were false positives. There were 855 distinct unmatched strings. In contrast, 142 of 143 unmatched pairs for MedGemma CausalDDx used one name. The latter model had 251 cases with at least three exact matches and 150 true positives. Its own lexical coverage is therefore a limitation too.

A longer name can contain extra qualifiers, multiple findings, an unrelated claim or a synonym. The diagnostic does not establish semantic equivalence or prove that an unmatched name is false. The pre-existing Joint endpoint measures verifiable evidence in the specified vocabulary. It cannot by itself establish loss of clinical reasoning. Compare the separate direct checklist questions and controlled signed-assertion study for those claims. This is a post hoc failure analysis. All rules, primary decisions and ledger rows remain fixed.

### Provenance

The audit covers 3,950 diagnosis responses. The training source hash is eaae2a153d1492d0cc0eae2474eecdb58210b2be6cabb584dc1d29365e0148ea, program hash db9c3627d75d3cc2a7cef2e88827171b0bd6a5cc8e90c2f1028c80752429c05e and summary digest 3cb8cb58a08a9137e170c4751d3619b9f79509e25bbaf44f5b832a075b6522f3.

| Family | Method | Diagnosis prediction SHA-256 |
| --- | --- | ---: |
| q9 | SFT | b9b8df564b34023926ad97075fb0a6a626f4fef0b7094e45cd7b31209b6844fe |
| q9 | Outcome | bd93e07dc2adc2a5530324f03d6b748707a4152ae7de52713752a8410556a017 |
| q9 | Occlusion | 42d1f1010c6afdf96a182f82042fc91b138d55bf5d947a90a2d96f61d6b85dc0 |
| q9 | VALOR | 84f2ec1b4bb1002013cad5ade4c08a7d80029623b1caad8c1ea6743a9412d52a |
| q9 | CausalDDx | aea1157f7b42342f73f860e2336ddd2527c1dca098a2202132cf55c6e6c3b961 |
| mg4 | SFT | 55bbb330e7641e14f4edf415194bef60223c3fbd17bc6860fe632a748dc4c4a3 |
| mg4 | Outcome | 50cedd319f1f58f3ce9386e9f275b083346d0e12a6334ca4b72feaeb73451d25 |
| mg4 | Occlusion | 5e6e367679246187f4a562d5e883ad53ae85dd5c52fea22bee33576287fe8543 |
| mg4 | VALOR | 966a88fb25bfc7095ccb7afbdf1cdb020e7d763cfb25ada872dc837737ff3233 |
| mg4 | CausalDDx | 8da03bad2c8db1a165d4ef502c1a9cad45026be75a19345d7aa12fcf56740d94 |
