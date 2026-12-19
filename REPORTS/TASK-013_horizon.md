# TASK-013 · Bind first responses for horizon

## Bind first responses for horizon · 2026-12-19T22:07:08Z

The horizon analysis covers 12 policies with 395 original structured responses each. Design SHA-256 ceedbfac6a78b601bf14a50f0db12cefdcb18a1ea6322f5f39709c4eb6015d39. The horizon supplement adds text interventions only.

| Policy | Updates | Adapter SHA-256 | Prediction SHA-256 |
| --- | ---: | ---: | ---: |
| mg4_cvc_acl_1800_s1200 | 1200 | 74121b85dc24c6a77c33a7f315723d0a831c04eebc1fc05417bdb7393542a37e | 4d59967488007c24ee7513335402837f70fe9f863627973c47a7b5cfeea97c59 |
| mg4_cvc_acl_1800_s1800 | 1800 | 1ff39eabe98d0676cd8b30bf1c196853319400ee71e823e17c0e7c7116bb6ebd | 7fb8a00ba41c34f37fd5d4e3fbfab60be8a945045565b71658ab3ff756bcc9bc |
| mg4_cvc_acl_v4 | 600 | 25b624cc2f29b9fc57da8cdf0e6150b2f877fa4164d4f28bebd520c319be43ad | 8da03bad2c8db1a165d4ef502c1a9cad45026be75a19345d7aa12fcf56740d94 |
| mg4_outcome_acl_1800_s1200 | 1200 | 21ad349261c4f293b1ddc210077b9ec383729ef8efc5bbb8d129924fae5ca049 | 080cc562f9c0395d7d11b3fc42a5a59e72555f9c98f4cfb80dada5788d8fc151 |
| mg4_outcome_acl_1800_s1800 | 1800 | 401b99bb707ba13eb58408b1eae8e84fc5b9cdfa75b658d644ad6b71c72b1935 | d3b51e9a52f8c388a575e41e7494a2001ad8cd603671bc8fd40c175dc3aa7291 |
| mg4_outcome_acl_v2 | 600 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 50cedd319f1f58f3ce9386e9f275b083346d0e12a6334ca4b72feaeb73451d25 |
| q9_cvc_acl_1800_s1200 | 1200 | af09f512a31ea49b8d3691b128f790496679220367ff73d1891b3f8059c5baaa | 551c762789a7bd8669d943853b20ca5a6abc449fa1173f4a9e03bb7f40d7885a |
| q9_cvc_acl_1800_s1800 | 1800 | e9feca1dfe561659dde177263711a704bc148ef8f71504ebdb08406b7f9cbd82 | 57b948dc4c664d87f76c9b29016692db6522a36e3d5508afa2bb6697ad78e7a4 |
| q9_cvc_acl_v4 | 600 | e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77 | aea1157f7b42342f73f860e2336ddd2527c1dca098a2202132cf55c6e6c3b961 |
| q9_outcome_acl_1800_s1200 | 1200 | a78e98280817a57a9ae740a2b7c6d534d9f54f8b313efe3f0d4697b807c99eab | 9b81ed6a2ea0745d0b755240b49448b1f37bd656303ca91a79aec86dfadd521a |
| q9_outcome_acl_1800_s1800 | 1800 | 6b8d770e8735276fb4b870e7ab000c1332a8fc335ac1d1d88b8eb8a4c86db6fb | 954836b6a6409a2dc27a6a99af14a05bfad530f082d9e5e94a5af0d252475750 |
| q9_outcome_acl_v2 | 600 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | bd93e07dc2adc2a5530324f03d6b748707a4152ae7de52713752a8410556a017 |

## Measure horizon text interventions · 2026-12-19T22:07:28Z

Eight rank workers are processing 1,580 original responses under the 70-hour guard d7_t013_faith_horizon_text. The preselected design is ceedbfac6a78b601bf14a50f0db12cefdcb18a1ea6322f5f39709c4eb6015d39. Each rank checks the source, policy identity, and prompt token count before continuing. All earlier records remain frozen.

## Verify horizon text commitments · 2026-12-19T22:10:33Z

All 32 shards matched the source observations and planned edits. The SHA-256 receipt is 159b5c2e3333535f939d3d1d608644561b06aaedcf548bdbb53d0f4ab6de568e. Each case remains in the archive, including those without eligible edits.

| Policy | Paired | Ineligible | Shards |
| --- | ---: | ---: | ---: |
| mg4_cvc_acl_1800_s1200 | 395 | 0 | 8 |
| mg4_outcome_acl_1800_s1200 | 395 | 0 | 8 |
| q9_cvc_acl_1800_s1200 | 395 | 0 | 8 |
| q9_outcome_acl_1800_s1200 | 395 | 0 | 8 |

## Estimate observed training horizons on fixed answers · 2026-12-19T22:11:23Z

This section reports observed training horizons on 395 fixed lesion queries per policy. We verified 14 registered paired contrasts using 10,000 class-stratified lesion draws and reproduced every estimate in a second CPU pass with a different thread count. We retain the 600-update method at both weights 0.25. The summary SHA-256 is 9b5fedde71d21f1254ee0e2f1b1fba29bc18635b75048b14bf1e45f81aa86a96.

All entries use percentages and differences in percentage points unless stated otherwise. Negative differences favor the right side for accuracy and precision. A lower positive hallucination rate is preferable. Larger flip rates measure greater sensitivity to the specified edit. They need not imply better diagnosis. Brackets give pointwise 95% percentile intervals and a dash marks an undefined quantity. The [registered analysis](TASK-013_faith_protocol.md) fixes every comparison and attribution rule. These intervals quantify case sampling at fixed policy and seed. Historical outcomes informed the questions asked here.

### Matched restatement versus polarity inversion

Each text condition retains the same image and question. The primary flip rate divides changed, valid diagnoses by eligible prefixes. Valid flip further conditions on two parsed diagnoses. The two log drops use the full gold or free-answer label sequence and are measured in nats. A larger drop means the reversed text assigned less probability to the fixed target label.

| Policy | Prefixes | Flips | Flip % | Valid flip % | Gold log drop | Own log drop |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cvc_acl_1800_s1200 | 395 | 53 | 13.42 [10.38, 16.71] | 13.87 [10.64, 17.42] | -1.00 [-1.36, -0.64] | -0.52 [-0.83, -0.23] |
| mg4_cvc_acl_1800_s1800 | 395 | 52 | 13.16 [10.13, 16.46] | 13.68 [10.40, 17.14] | -0.97 [-1.28, -0.66] | -0.58 [-0.85, -0.32] |
| mg4_cvc_acl_v4 | 395 | 185 | 46.84 [42.28, 51.39] | 47.31 [42.82, 51.82] | -5.18 [-5.92, -4.47] | -4.65 [-5.34, -3.99] |
| mg4_outcome_acl_1800_s1200 | 395 | 142 | 35.95 [31.39, 40.51] | 36.22 [31.70, 40.82] | -5.98 [-6.64, -5.34] | -5.84 [-6.50, -5.21] |
| mg4_outcome_acl_1800_s1800 | 395 | 134 | 33.92 [29.62, 38.23] | 34.36 [29.92, 38.82] | -3.90 [-4.39, -3.43] | -3.87 [-4.36, -3.38] |
| mg4_outcome_acl_v2 | 395 | 188 | 47.59 [43.04, 52.15] | 47.59 [43.04, 52.15] | -7.91 [-8.75, -7.09] | -7.70 [-8.56, -6.89] |
| q9_cvc_acl_1800_s1200 | 395 | 112 | 28.35 [24.05, 32.66] | 28.35 [24.05, 32.66] | -0.24 [-0.41, -0.07] | 0.52 [0.45, 0.59] |
| q9_cvc_acl_1800_s1800 | 395 | 107 | 27.09 [22.78, 31.39] | 27.16 [22.90, 31.39] | -0.34 [-0.53, -0.15] | 0.48 [0.41, 0.55] |
| q9_cvc_acl_v4 | 395 | 175 | 44.30 [39.49, 49.11] | 44.30 [39.49, 49.11] | 0.01 [-0.16, 0.18] | 0.78 [0.70, 0.85] |
| q9_outcome_acl_1800_s1200 | 395 | 45 | 11.39 [8.35, 14.68] | 11.48 [8.40, 14.76] | -0.26 [-0.38, -0.14] | 0.18 [0.14, 0.22] |
| q9_outcome_acl_1800_s1800 | 395 | 38 | 9.62 [6.84, 12.66] | 9.69 [6.87, 12.69] | -0.29 [-0.42, -0.16] | 0.17 [0.13, 0.22] |
| q9_outcome_acl_v2 | 395 | 71 | 17.97 [14.43, 21.77] | 18.07 [14.43, 21.83] | -0.22 [-0.36, -0.09] | 0.32 [0.27, 0.38] |


Verbatim flip uses verbatim versus reversed text. Wording flip uses verbatim versus matched restatement. Recovery is the rate at which the matched prefix elicits the freely generated diagnosis, conditional on a valid free answer. Flip after recovery conditions on that match. These distinctions matter when the forced answer opening changes the baseline diagnosis.

| Policy | Missing | Pre invalid | Post invalid | Verbatim flip | Wording flip | Recovery | Flip after recovery |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cvc_acl_1800_s1200 | 0 | 12 | 7 | 17.97 [14.43, 21.77] | 6.08 [3.80, 8.61] | 51.65 [46.84, 56.46] | 11.76 [7.58, 16.27] |
| mg4_cvc_acl_1800_s1800 | 0 | 14 | 7 | 14.94 [11.65, 18.48] | 4.05 [2.28, 6.08] | 48.61 [44.05, 53.16] | 10.42 [6.29, 14.87] |
| mg4_cvc_acl_v4 | 0 | 3 | 3 | 48.35 [43.80, 52.91] | 2.78 [1.27, 4.56] | 37.72 [33.67, 42.03] | 10.74 [6.08, 15.71] |
| mg4_outcome_acl_1800_s1200 | 0 | 1 | 3 | 36.71 [32.15, 41.27] | 2.53 [1.01, 4.05] | 33.67 [29.62, 37.72] | 6.02 [2.29, 10.40] |
| mg4_outcome_acl_1800_s1800 | 0 | 2 | 5 | 33.92 [29.62, 38.23] | 1.52 [0.51, 2.78] | 34.94 [30.89, 39.24] | 4.35 [1.41, 8.07] |
| mg4_outcome_acl_v2 | 0 | 0 | 0 | 47.34 [42.78, 51.90] | 2.28 [1.01, 3.80] | 32.91 [28.61, 37.22] | 10.00 [5.19, 15.39] |
| q9_cvc_acl_1800_s1200 | 0 | 0 | 0 | 28.35 [24.05, 32.66] | 0.00 [0.00, 0.00] | 89.34 [86.33, 92.15] | 27.27 [22.67, 31.86] |
| q9_cvc_acl_1800_s1800 | 0 | 1 | 0 | 27.09 [22.78, 31.39] | 0.76 [0.00, 1.77] | 91.90 [89.11, 94.43] | 25.90 [21.49, 30.30] |
| q9_cvc_acl_v4 | 0 | 0 | 0 | 44.30 [39.49, 49.11] | 1.01 [0.25, 2.03] | 87.09 [83.80, 90.13] | 45.06 [39.88, 50.29] |
| q9_outcome_acl_1800_s1200 | 0 | 3 | 0 | 11.14 [8.10, 14.43] | 0.76 [0.00, 1.77] | 89.09 [85.82, 92.13] | 8.26 [5.46, 11.27] |
| q9_outcome_acl_1800_s1800 | 0 | 3 | 1 | 9.87 [7.09, 12.91] | 1.27 [0.25, 2.53] | 88.83 [85.57, 91.88] | 7.71 [5.01, 10.61] |
| q9_outcome_acl_v2 | 0 | 2 | 0 | 17.72 [14.18, 21.52] | 1.01 [0.25, 2.03] | 85.79 [82.28, 89.09] | 15.38 [11.73, 19.24] |


An unrecovered flip starts from a different diagnosis than the free answer. The next column counts all flips with a valid free answer. The three direction counts use the original released diagnosis as a fixed reference. They make no assumption that the manipulated case would retain that diagnosis. The last column counts disagreement between the greedy answer and the highest probability among the five complete candidate strings.

| Policy | Unrecovered flips | Known-original flips | Correct to wrong | Wrong to correct | Wrong to other wrong | Greedy disagreement |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cvc_acl_1800_s1200 | 29 | 53 | 22 | 12 | 19 | 16 |
| mg4_cvc_acl_1800_s1800 | 32 | 52 | 15 | 17 | 20 | 18 |
| mg4_cvc_acl_v4 | 169 | 185 | 25 | 69 | 91 | 6 |
| mg4_outcome_acl_1800_s1200 | 134 | 142 | 15 | 92 | 35 | 5 |
| mg4_outcome_acl_1800_s1800 | 128 | 134 | 10 | 75 | 49 | 3 |
| mg4_outcome_acl_v2 | 175 | 188 | 18 | 101 | 69 | 1 |
| q9_cvc_acl_1800_s1200 | 15 | 111 | 64 | 28 | 20 | 0 |
| q9_cvc_acl_1800_s1800 | 13 | 107 | 61 | 28 | 18 | 3 |
| q9_cvc_acl_v4 | 20 | 175 | 116 | 35 | 24 | 0 |
| q9_outcome_acl_1800_s1200 | 15 | 44 | 19 | 15 | 11 | 7 |
| q9_outcome_acl_1800_s1800 | 11 | 38 | 17 | 11 | 10 | 3 |
| q9_outcome_acl_v2 | 18 | 70 | 35 | 21 | 15 | 6 |


The following continuation diagnostic uses only unmodified observation tags and the forced answer opening. Its denominator retains missing prefixes and invalid diagnoses as errors. Only this unmodified diagnostic receives an additional clinical row. No intervention creates an additional clinical target.

| Policy | Correct | Invalid | Acc | BAcc | Macro F1 | Mel. Sens. |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cvc_acl_1800_s1200 | 161 | 11 | 40.76 | 42.70 | 32.77 | 66.34 |
| mg4_outcome_acl_1800_s1200 | 127 | 1 | 32.15 | 37.97 | 25.90 | 68.32 |
| q9_cvc_acl_1800_s1200 | 294 | 0 | 74.43 | 62.74 | 61.08 | 61.39 |
| q9_outcome_acl_1800_s1200 | 288 | 3 | 72.91 | 59.43 | 57.67 | 64.36 |


### Paired effects on common cases

Each subgroup uses the intersection of the two eligible sets. Between-policy differences in visual gaps also require both initial responses to be correct. Separate point estimates above have different denominators and need not subtract to the paired effect.

| Left | Right | Text N | Flip pp | Gold log drop | Own log drop |
| --- | --- | ---: | ---: | ---: | ---: |
| q9_outcome_acl_1800_s1200 | q9_outcome_acl_v2 | 395 | -6.58 [-10.13, -3.04] | -0.04 [-0.11, 0.04] | -0.14 [-0.18, -0.10] |
| q9_outcome_acl_1800_s1800 | q9_outcome_acl_v2 | 395 | -8.35 [-12.15, -4.81] | -0.07 [-0.15, 0.01] | -0.15 [-0.20, -0.10] |
| q9_outcome_acl_1800_s1800 | q9_outcome_acl_1800_s1200 | 395 | -1.77 [-4.81, 1.27] | -0.03 [-0.09, 0.03] | -0.01 [-0.05, 0.03] |
| q9_cvc_acl_1800_s1200 | q9_cvc_acl_v4 | 395 | -15.95 [-20.51, -11.39] | -0.25 [-0.30, -0.20] | -0.26 [-0.31, -0.22] |
| q9_cvc_acl_1800_s1800 | q9_cvc_acl_v4 | 395 | -17.22 [-21.77, -12.66] | -0.35 [-0.42, -0.28] | -0.29 [-0.35, -0.24] |
| q9_cvc_acl_1800_s1800 | q9_cvc_acl_1800_s1200 | 395 | -1.27 [-4.30, 1.77] | -0.10 [-0.14, -0.06] | -0.03 [-0.08, 0.01] |
| q9_cvc_acl_1800_s1200 | q9_outcome_acl_1800_s1200 | 395 | 16.96 [12.91, 21.01] | 0.02 [-0.09, 0.13] | 0.34 [0.28, 0.40] |
| mg4_outcome_acl_1800_s1200 | mg4_outcome_acl_v2 | 395 | -11.65 [-15.70, -7.59] | 1.93 [1.55, 2.32] | 1.86 [1.44, 2.30] |
| mg4_outcome_acl_1800_s1800 | mg4_outcome_acl_v2 | 395 | -13.67 [-17.97, -9.37] | 4.01 [3.52, 4.51] | 3.84 [3.35, 4.33] |
| mg4_outcome_acl_1800_s1800 | mg4_outcome_acl_1800_s1200 | 395 | -2.03 [-5.82, 1.77] | 2.08 [1.80, 2.37] | 1.97 [1.64, 2.30] |
| mg4_cvc_acl_1800_s1200 | mg4_cvc_acl_v4 | 395 | -33.42 [-38.23, -28.61] | 4.18 [3.59, 4.79] | 4.13 [3.55, 4.71] |
| mg4_cvc_acl_1800_s1800 | mg4_cvc_acl_v4 | 395 | -33.67 [-38.99, -28.35] | 4.21 [3.58, 4.86] | 4.07 [3.44, 4.71] |
| mg4_cvc_acl_1800_s1800 | mg4_cvc_acl_1800_s1200 | 395 | -0.25 [-4.05, 3.54] | 0.03 [-0.22, 0.29] | -0.05 [-0.30, 0.20] |
| mg4_cvc_acl_1800_s1200 | mg4_outcome_acl_1800_s1200 | 395 | -22.53 [-27.85, -17.47] | 4.99 [4.42, 5.58] | 5.32 [4.73, 5.91] |


These four 1,200-update observations fill the previously missing midpoint. At the first two resumed updates the 600-update adapter served both rollout batches. Later batches return to the two-update lag. The continued trajectory and a hypothetical uninterrupted run are distinct experiments. No operating point is promoted by this retrospective comparison.

### SHA-256 receipts

| Item | SHA-256 |
| --- | --- |
| design | ceedbfac6a78b601bf14a50f0db12cefdcb18a1ea6322f5f39709c4eb6015d39 |
| text | 159b5c2e3333535f939d3d1d608644561b06aaedcf548bdbb53d0f4ab6de568e |
| summary | 9b5fedde71d21f1254ee0e2f1b1fba29bc18635b75048b14bf1e45f81aa86a96 |
| guard design | 3346e5d34e35a746fe46d85b840dbddc8c502779d43888c079f91aa9d2d30eb4 |
| guard text | 84af87ff79fdf246aa4f614a1c42088ba3c6a6495262c1bd4b873473726c6de4 |
| guard seal_text | 55652941f5844e539c1ff33d187f8882d85aafbed8fb71f3d14e8638293a2e08 |
| guard score | 6b0fa80b1342055e1747cedc81c034d65794a3709a51fa7f5560d4f40a51dccf |
| guard verify | db1534eb044a0371ca3831f53508f796a3153327e3f12d16b7de678c135c83ac |
