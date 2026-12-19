# TASK-013 · Account for fitted policies, sampling and verification

## Account for fitted policies, sampling and verification · 2026-12-19T15:48:26Z

We recovered 159.719 GPU hours for 35 disjoint jobs and bounded one interrupted job separately. At 16 draws, sampling plus verification occupied 3.048 times the same-policy sampling reservation on Qwen and 3.035 times on MedGemma. Compared with a vote over those exact candidates, the net changes were −1 and 0 correct answers on Qwen, +1 and +1 on MedGemma for Derm7pt and MedThinkVQA respectively. All four paired intervals included zero.

### Allocation by component

| Component | Qwen3.5-9B | MedGemma-4B |
| --- | ---: | ---: |
| Shared SFT | 6.260 | 7.123 |
| FiLM fitting | 2.232 | 3.023 |
| Outcome RL | 9.928 | 9.354 |
| CausalDDx RL | 13.463 | 13.304 |
| SFT + Outcome RL | 16.187 | 16.477 |
| SFT + editor + CausalDDx RL | 21.954 | 23.450 |
| RL ratio | 1.356× | 1.422× |
| Combined fitting ratio | 1.356× | 1.423× |
| CausalDDx clinical, both prompts including retries | 1.733 | 1.840 |
| Development draws and verification | 0.710 | 0.723 |
| Outcome test draws | 1.433 | 1.188 |
| CausalDDx test draws | 1.446 | 1.201 |
| CausalDDx test verification | 2.961 | 2.444 |
| CausalDDx draws and verification | 4.408 | 3.645 |
| Draws and verification / draws | 3.048× | 3.035× |

The fitting comparison charges SFT to either model built separately and the selected FiLM operator to CausalDDx. Adding the two alternatives would count SFT twice. The ledger below counts every shared job once. The combined fitting ratio compares those two build paths. The RL ratio divides CausalDDx by Outcome on the same backbone. Rows for sampling and verification use the complete pair of test sets at 16 draws. None of these are per-patient latencies.

The unit is eight reserved boards times elapsed hours, including loading, synchronization and checkpointing inside each guard. The full-method RL job includes its own scoring work. These measurements omit data and cache preparation, calibration outside the timed jobs, CPU selection and scoring, exploratory policies, other seeds, later ablations and all transfer experiments. They do not estimate the entire project cost. Some work appears in prior summaries. In particular 22 jobs were checked against three earlier resource manifests. Never add this reconstruction to those totals or to the current task's resource ledger.

### What the verification step changes

| Backbone | Panel | Questions | Draws | Outcome | Majority | Weighted | Rescued | Lost | Acc change in points [95% CI] |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Derm7pt | 395 | 1 | 290 | 289 | 289 | 0 | 0 | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Derm7pt | 395 | 2 | 290 | 289 | 293 | 8 | 4 | +1.01 [-0.76, +2.78] |
| Qwen3.5-9B | Derm7pt | 395 | 4 | 294 | 296 | 298 | 6 | 4 | +0.51 [-1.01, +2.03] |
| Qwen3.5-9B | Derm7pt | 395 | 8 | 297 | 294 | 296 | 6 | 4 | +0.51 [-1.01, +2.03] |
| Qwen3.5-9B | Derm7pt | 395 | 16 | 295 | 298 | 297 | 2 | 3 | -0.25 [-1.27, +0.76] |
| Qwen3.5-9B | MedThinkVQA | 720 | 1 | 309 | 321 | 321 | 0 | 0 | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | MedThinkVQA | 720 | 2 | 309 | 321 | 318 | 3 | 6 | -0.42 [-1.25, +0.42] |
| Qwen3.5-9B | MedThinkVQA | 720 | 4 | 314 | 326 | 327 | 6 | 5 | +0.14 [-0.83, +1.11] |
| Qwen3.5-9B | MedThinkVQA | 720 | 8 | 316 | 324 | 324 | 5 | 5 | +0.00 [-0.83, +0.83] |
| Qwen3.5-9B | MedThinkVQA | 720 | 16 | 313 | 323 | 323 | 6 | 6 | +0.00 [-0.97, +0.97] |
| MedGemma-4B | Derm7pt | 395 | 1 | 273 | 274 | 274 | 0 | 0 | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Derm7pt | 395 | 2 | 273 | 274 | 270 | 2 | 6 | -1.01 [-2.53, +0.25] |
| MedGemma-4B | Derm7pt | 395 | 4 | 278 | 274 | 272 | 1 | 3 | -0.51 [-1.52, +0.51] |
| MedGemma-4B | Derm7pt | 395 | 8 | 277 | 277 | 275 | 0 | 2 | -0.51 [-1.27, +0.00] |
| MedGemma-4B | Derm7pt | 395 | 16 | 275 | 275 | 276 | 1 | 0 | +0.25 [+0.00, +0.76] |
| MedGemma-4B | MedThinkVQA | 720 | 1 | 312 | 322 | 322 | 0 | 0 | +0.00 [+0.00, +0.00] |
| MedGemma-4B | MedThinkVQA | 720 | 2 | 312 | 322 | 321 | 7 | 8 | -0.14 [-1.25, +0.97] |
| MedGemma-4B | MedThinkVQA | 720 | 4 | 324 | 321 | 323 | 7 | 5 | +0.28 [-0.69, +1.25] |
| MedGemma-4B | MedThinkVQA | 720 | 8 | 325 | 320 | 323 | 4 | 1 | +0.42 [-0.14, +1.11] |
| MedGemma-4B | MedThinkVQA | 720 | 16 | 319 | 321 | 322 | 3 | 2 | +0.14 [-0.42, +0.69] |

Cells under the three voting rules count correct answers. Outcome uses its own policy and samples. Majority and Weighted share the full method's ordered candidates and differ only in aggregation. Each smaller budget uses the corresponding prefix of the same draw file. At one draw, this is a sample at temperature 0.8. Greedy decoding is a separate condition. The paired difference is Weighted minus Majority. We preserved unresolved outputs as errors, ignored invalid labels in voting and used the earliest tied winner. The 10,000 question resamples with seed 2027 preserve each row of decisions across all budgets. The 20 pointwise intervals all include zero and do not cover variation across training runs. They support neither a reliable improvement nor an equivalence claim.

For each backbone the locked weights came from 697 development questions, with 182 from Derm7pt, 323 from SkinCon and 192 from IU-Xray. Both development phases cover the same 11,152 candidates. Each policy's test sampling covered 395 and 720 questions with 17,840 candidates. Only the CausalDDx candidates underwent verification. We did not fit weights again, choose a winning prefix or infer the duration of shorter runs by prorating the nested file. This review of previously inspected panels leaves the training configuration, votes, main tables and leaderboard unchanged.

### Matched RL work

| Backbone | Policy | Generated tokens | At cap | GPU hours |
| --- | --- | ---: | ---: | ---: |
| Qwen3.5-9B | Outcome | 9,025,844 | 0 | 9.928 |
| Qwen3.5-9B | Occlusion | 9,176,684 | 2 | 11.733 |
| Qwen3.5-9B | VALOR | 9,004,362 | 0 | 9.584 |
| Qwen3.5-9B | Step-Label | 8,982,936 | 0 | 9.494 |
| Qwen3.5-9B | CausalDDx | 9,614,399 | 0 | 13.463 |
| MedGemma-4B | Outcome | 9,128,483 | 0 | 9.354 |
| MedGemma-4B | Occlusion | 10,923,634 | 175 | 14.985 |
| MedGemma-4B | VALOR | 8,726,278 | 2 | 8.589 |
| MedGemma-4B | Step-Label | 9,211,152 | 0 | 8.635 |
| MedGemma-4B | CausalDDx | 9,880,122 | 1 | 13.304 |

Each entry uses 600 steps, 32 prompts per global batch and eight draws per prompt, yielding 153,600 responses. The training seed is 2027. Output lengths and processing time can differ. The [input plan and ordered prompt digest](TASK-013_report.md) agree across all ten runs. Each SFT training job reaches step 2,643 and has 272 progress log entries. The operator jobs reach 800 updates.

### Job accounting

| Backbone | Policy | Phase | GPU hours | Wall s | Util. % | Min. coverage % | Peak MiB | Board kWh | Answers or candidates | Retries |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | SFT | Fit | 6.2597 | 2816.86 | 94.32 | 100.000 | 33,182 | 2.3716 | — | — |
| Qwen3.5-9B | SFT | Clinical | ≤1.7243 | 775.91 | 81.71 | 100.000 | 46,232 | — | 78,302 | 0 |
| Qwen3.5-9B | FiLM | Fit | 2.2318 | 1004.30 | 92.00 | 100.000 | 37,796 | 0.9204 | — | — |
| Qwen3.5-9B | Outcome | Fit | 9.9276 | 4467.40 | 86.65 | 100.000 | 45,808 | 3.3913 | — | — |
| Qwen3.5-9B | Outcome | Clinical | 1.6662 | 749.78 | 82.67 | 100.000 | 46,042 | 0.6285 | 78,302 | 1 |
| Qwen3.5-9B | Outcome | Test sampling | 1.4335 | 645.06 | 82.54 | 100.000 | 45,466 | 0.5257 | 17,840 | 0 |
| Qwen3.5-9B | Occlusion | Fit | 11.7327 | 5279.73 | 84.19 | 100.000 | 45,926 | 3.9444 | — | — |
| Qwen3.5-9B | Occlusion | Clinical | 1.7047 | 767.13 | 81.95 | 100.000 | 46,250 | 0.6362 | 78,302 | 1 |
| Qwen3.5-9B | VALOR | Fit | 9.5843 | 4312.94 | 84.97 | 99.518 | 46,214 | 3.1258 | — | — |
| Qwen3.5-9B | VALOR | Clinical | 1.7010 | 765.43 | 81.55 | 100.000 | 46,256 | 0.6322 | 78,302 | 1 |
| Qwen3.5-9B | Step-Label | Fit | 9.4939 | 4272.25 | 87.13 | 100.000 | 45,456 | 3.2153 | — | — |
| Qwen3.5-9B | Step-Label | Clinical | 1.6869 | 759.10 | 81.77 | 100.000 | 45,874 | 0.6294 | 78,302 | 0 |
| Qwen3.5-9B | CausalDDx | Fit | 13.4627 | 6058.22 | 84.13 | 100.000 | 45,452 | 4.6616 | — | — |
| Qwen3.5-9B | CausalDDx | Clinical | 1.7325 | 779.63 | 82.95 | 100.000 | 46,208 | 0.6503 | 78,302 | 0 |
| Qwen3.5-9B | CausalDDx | Dev sampling | 0.4819 | 216.84 | 52.96 | 100.000 | 43,948 | 0.1122 | 11,152 | — |
| Qwen3.5-9B | CausalDDx | Dev verification | 0.2283 | 102.73 | 42.03 | 100.000 | 23,203 | 0.0522 | 11,152 | — |
| Qwen3.5-9B | CausalDDx | Test sampling | 1.4462 | 650.77 | 82.49 | 100.000 | 45,466 | 0.5317 | 17,840 | 0 |
| Qwen3.5-9B | CausalDDx | Test verification | 2.9614 | 1332.63 | 87.00 | 100.000 | 24,329 | 1.1859 | 17,840 | — |
| MedGemma-4B | SFT | Fit | 7.1233 | 3205.49 | 93.27 | 100.000 | 34,772 | 2.1294 | — | — |
| MedGemma-4B | SFT | Clinical | 1.8492 | 832.14 | 65.81 | 100.000 | 48,456 | 0.6108 | 78,302 | 0 |
| MedGemma-4B | FiLM | Fit | 3.0231 | 1360.38 | 89.02 | 100.000 | 39,122 | 0.8930 | — | — |
| MedGemma-4B | Outcome | Fit | 9.3542 | 4209.38 | 76.42 | 100.000 | 42,027 | 2.9408 | — | — |
| MedGemma-4B | Outcome | Clinical | 1.8543 | 834.44 | 65.68 | 100.000 | 48,372 | 0.6102 | 78,302 | 0 |
| MedGemma-4B | Outcome | Test sampling | 1.1880 | 534.61 | 66.13 | 100.000 | 47,586 | 0.3817 | 17,840 | 0 |
| MedGemma-4B | Occlusion | Fit | 14.9852 | 6743.32 | 73.74 | 100.000 | 42,027 | 4.6288 | — | — |
| MedGemma-4B | Occlusion | Clinical | 2.2465 | 1010.94 | 67.52 | 100.000 | 48,460 | 0.7206 | 78,302 | 364 |
| MedGemma-4B | VALOR | Fit | 8.5894 | 3865.22 | 74.24 | 100.000 | 42,027 | 2.5356 | — | — |
| MedGemma-4B | VALOR | Clinical | 1.8018 | 810.82 | 66.65 | 100.000 | 48,116 | 0.6029 | 78,302 | 2 |
| MedGemma-4B | Step-Label | Fit | 8.6352 | 3885.85 | 78.89 | 100.000 | 39,681 | 2.7194 | — | — |
| MedGemma-4B | Step-Label | Clinical | 1.8219 | 819.86 | 66.85 | 100.000 | 47,872 | 0.6072 | 78,302 | 0 |
| MedGemma-4B | CausalDDx | Fit | 13.3039 | 5986.73 | 74.19 | 100.000 | 42,031 | 4.1980 | — | — |
| MedGemma-4B | CausalDDx | Clinical | 1.8404 | 828.19 | 67.43 | 100.000 | 48,440 | 0.6187 | 78,302 | 0 |
| MedGemma-4B | CausalDDx | Dev sampling | 0.4381 | 197.14 | 38.54 | 100.000 | 42,260 | 0.0878 | 11,152 | — |
| MedGemma-4B | CausalDDx | Dev verification | 0.2845 | 128.02 | 54.10 | 100.000 | 13,533 | 0.0766 | 11,152 | — |
| MedGemma-4B | CausalDDx | Test sampling | 1.2011 | 540.51 | 66.59 | 100.000 | 48,512 | 0.3876 | 17,840 | 0 |
| MedGemma-4B | CausalDDx | Test verification | 2.4438 | 1099.71 | 81.71 | 100.000 | 14,435 | 0.9170 | 17,840 | — |

The physical SFT checkpoint for MedGemma is mg4_sft_acl_v1 step 2,643. Its evaluation alias mg4_sft_acl_v2 points to the same adapter and state. For Qwen occlusion, we counted both runs up to and after the step 25 pause, excluding the gap. The original Qwen SFT evaluation lacks an end timestamp. Its replay guard lasted 2.969 seconds, which cannot represent the entire evaluation. The span from the first start through replay completion is 775.906 seconds including any gap. This gives a separate upper envelope of 1.724236 GPU hours. Its wall and utilization columns describe that span, excluded from both exact totals.

The 35 jobs with complete reservations account for 159.719037 GPU hours. Measured board power integrated over available segments gives 52.880872 kWh, excluding host and facility energy. Minimum per-board coverage was 99.5178%. We integrated each reading until its successor, clipped to each job. For gaps longer than three seconds in the one-second stream, we included ten-second readings inside the gap. We excluded intervals longer than fifteen seconds around secondary readings and any uncovered time. Utilization is weighted by observed board seconds. Peak refers to the highest sampled memory on an individual device.

### Closed retry counts

| Backbone | Policy | Panel | Retries |
| --- | --- | --- | ---: |
| Qwen3.5-9B | Outcome | Derm7pt | 1 |
| Qwen3.5-9B | Occlusion | Derm7pt | 1 |
| Qwen3.5-9B | VALOR | Derm7pt | 1 |
| MedGemma-4B | Occlusion | DDI | 13 |
| MedGemma-4B | Occlusion | Derm7pt | 4 |
| MedGemma-4B | Occlusion | Derm7pt_findings | 69 |
| MedGemma-4B | Occlusion | Fitzpatrick17k | 55 |
| MedGemma-4B | Occlusion | MedThinkVQA | 6 |
| MedGemma-4B | Occlusion | SkinCon | 217 |
| MedGemma-4B | VALOR | Derm7pt | 2 |

The table lists only panels with retries. Twelve clinical policies each covered 39,151 questions twice, once per prompt, for 939,624 initial answers. The four sampling jobs generated 71,360 test candidates. Together these archives contain 30,540,444 output tokens before the 369 one-token retries. The clinical clocks already include these constrained retries. There is no independent timer for them. Their incremental GPU hours are unknown. We preserve the original prediction and count each retry separately.

### Checkpoint and software bindings

| Backbone | Model or component | Physical name | Step | Artifact SHA-256 |
| --- | --- | --- | ---: | ---: |
| Qwen3.5-9B | SFT | q9_sft_acl_v1 | 2643 | 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd |
| Qwen3.5-9B | FiLM | q9_film_acl_v2 | 800 | c0c4a7b9e5b10aeb2d1befb5680437f753fb1f963579ae4890c1241c9db901a2 |
| Qwen3.5-9B | Outcome | q9_outcome_acl_v2 | 600 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e |
| Qwen3.5-9B | Occlusion | q9_occlusion_acl_v2 | 600 | 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 |
| Qwen3.5-9B | VALOR | q9_valor_acl_v2 | 600 | f1501422015c8e3f03ef6fdedb3260d9e903f24642d1ab4fc5097d814cc5fe31 |
| Qwen3.5-9B | Step-Label | q9_steplabel_acl_v4 | 600 | c04272f65857d128f47927f0d4cf9e185ca853801accdaf672cc8212ef99e4d0 |
| Qwen3.5-9B | CausalDDx | q9_cvc_acl_v4 | 600 | e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77 |
| MedGemma-4B | SFT | mg4_sft_acl_v1 | 2643 | 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 |
| MedGemma-4B | FiLM | mg4_film_acl_v2 | 800 | ca5228bff651d9756b12a8d3e51f7e6471067464175916f7fcf6cc386d5391da |
| MedGemma-4B | Outcome | mg4_outcome_acl_v2 | 600 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 |
| MedGemma-4B | Occlusion | mg4_occlusion_acl_v2 | 600 | f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 |
| MedGemma-4B | VALOR | mg4_valor_acl_v2 | 600 | f938a8375b5bb373c12d0bac5311957e1f4289a15eda8156f76cb5e1715f4809 |
| MedGemma-4B | Step-Label | mg4_steplabel_acl_v4 | 600 | f3eef2831968991eafa6fe6312cbb1b3a11c8d14ea8f9d9707970b490d105d4a |
| MedGemma-4B | CausalDDx | mg4_cvc_acl_v4 | 600 | 25b624cc2f29b9fc57da8cdf0e6150b2f877fa4164d4f28bebd520c319be43ad |

- [Accounting code](https://github.com/yuhos16/CausalDDx/blob/daa994e98ed83987e63e9e44beded023e0d9b84d/scripts/audit_policy_budget.py) at daa994e98ed83987e63e9e44beded023e0d9b84d. Program SHA-256 eb60fbd498f15f502f97e07e850a2fa792a8cd97b3054c3ac563a0305b15f32b. We ran 30 dedicated tests, followed by 1,411 passing tests in the primary environment and 1,410 with one skip on each alternative cohort.
- Local file outputs/controlled_study/policy_budget.json, SHA-256 0462e2740ddf525ed5dcaa40be46a66cc782b359f670e79bd3f7394ce8c5ac78. The receipt covers 36 guard identities, 14 fitted artifacts, 16 evaluation packages, telemetry digests and vote comparisons. The two completed passes reproduced the reviewed file byte for byte.
- Independent checker SHA-256 33661cfca9fd7b365a276dac868dba0b6ae02b2624184b1b0dce090e25e8120c. Integer timestamps and centiwatts reproduced all 288 device records across 37 windows including the bounded span. Maximum absolute error was below 0.000001 second and 0.000000002 kWh. We independently counted every output, checked development draw identities, parsed the test rolls with the frozen extractor and recalculated decisions, transitions and paired intervals. Maximum absolute difference across vote changes and limits was below 1e-15.
