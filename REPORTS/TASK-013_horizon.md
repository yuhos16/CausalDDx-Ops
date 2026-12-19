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
