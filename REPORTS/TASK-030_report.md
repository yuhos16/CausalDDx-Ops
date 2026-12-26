# TASK-030 · Matched process control, fixed binding doses and held-out mechanisms

## Unified Canonical Scorecard

The registered comparison uses 600 updates at seed 2027. Policy labels show (λ_proc, λ_cf). Each row identifies the adapter by its complete SHA-256. Structured first responses are primary. Invalid outputs count as errors. Estimates enter the tables only after paired verification. A dash marks a pending or inapplicable value, including Outcome-GRPO against itself.

The MedGemma comparison holds the process weight and unmapped floor fixed between the two process-enabled policies. The process factor includes clinical risk shaping, repeat penalties and gating. The Qwen series fixes process weight 0.25 and varies the binding dose. All four doses remain in the analysis. Procedures were registered after earlier benchmark results were available. Intervals condition on one fitted seed and omit multiplicity correction.

### MedGemma-4B

Registered order is Outcome-GRPO (0.000, 0.000) → MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) → CausalDDx-CFBind-only (0.000, 0.025) → MedGemma CausalDDx (0.125, 0.025).

#### Diagnosis and question answering (%)

| Policy | Adapter SHA-256 | Derm7pt BAcc | Derm7pt Melanoma Recall | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 55.62 | 52.48 | 61.97 | 53.22 | 54.91 | 37.50 | 76.77 | 66.47 | 44.31 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 51.64 | 57.43 | 64.71 | 61.99 | 58.45 | 45.83 | 76.30 | 68.07 | 43.47 |
| MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 52.60 | 55.45 | 62.50 | 49.12 | 57.74 | 37.50 | 75.47 | 61.47 | 43.89 |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 55.87 | 57.43 | 64.57 | 59.65 | 58.04 | 43.75 | 76.10 | 66.80 | 43.89 |

#### Binary findings (%)

| Policy | Adapter SHA-256 | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 54.26 | 91.19 | 59.97 | 93.55 | 62.92 | 92.70 | 25.85 | 96.64 | 83.33 | 99.10 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 54.84 | 90.66 | 55.55 | 92.24 | 62.90 | 92.97 | 14.17 | 89.61 | 83.87 | 99.46 |
| MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 45.08 | 95.74 | 58.57 | 93.15 | 62.38 | 92.56 | 21.33 | 95.29 | 84.21 | 99.28 |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 48.65 | 94.53 | 55.87 | 92.30 | 62.84 | 92.85 | 14.03 | 90.31 | 84.78 | 99.64 |

#### Mapped claims, CoT Flip Rate and reciprocal Visual ΔP

Each triple gives overall, absent and present values. FActScore groups mapped claims by their stated polarity. CoT Flip Rate groups text inversions by the selected finding. Visual ΔP compares decoders against Outcome-GRPO on common-correct Derm7pt lesions, overall and by absent injection or present erasure. Position sensitivity and autonomous regeneration are separate endpoints. Historical comparators use the same signed estimates as [TASK-029](TASK-029_report.md).

| Policy | Adapter SHA-256 | FActScore (%) | CoT Flip Rate (%) | Visual ΔP (pp) |
| --- | --- | --- | --- | --- |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 79.83 / 85.17 / 56.56 | 47.59 / 55.79 / 7.46 | — / — / — |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | — / — / — | — / — / — | — / — / — |
| MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 80.00 / 82.28 / 60.48 | 53.42 / 55.41 / 6.25 | 3.15 / 3.93 / 0.32 |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 83.97 / 87.19 / 63.58 | 35.19 / 35.38 / 20.00 | 1.97 / 2.17 / -0.27 |

### Qwen3.5-9B

Registered order is CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) → Qwen CausalDDx (0.250, 0.015) → Qwen CausalDDx (0.250, 0.025) → Qwen CausalDDx (0.250, 0.045).

#### Diagnosis and question answering (%)

| Policy | Adapter SHA-256 | Derm7pt BAcc | Derm7pt Melanoma Recall | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 61.58 | 67.33 | 64.13 | 74.85 | 61.01 | 66.67 | 78.87 | 74.53 | 43.19 |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 57.50 | 62.38 | 64.37 | 70.18 | 57.06 | 56.25 | 78.07 | 71.20 | 42.78 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 58.90 | 64.36 | 64.11 | 68.42 | 56.23 | 52.08 | 78.07 | 70.87 | 43.61 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 55.70 | 62.38 | 65.17 | 67.25 | 60.83 | 56.25 | 77.50 | 68.93 | 43.61 |

#### Binary findings (%)

| Policy | Adapter SHA-256 | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 58.00 | 93.90 | 64.52 | 95.30 | 67.13 | 94.50 | 28.57 | 98.17 | 86.02 | 99.64 |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 56.11 | 93.37 | 63.18 | 94.44 | 65.97 | 93.70 | 30.62 | 97.12 | 88.42 | 99.64 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 57.74 | 92.93 | 62.44 | 94.17 | 65.21 | 93.41 | 30.88 | 96.91 | 87.23 | 99.64 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 59.97 | 91.00 | 62.33 | 94.02 | 65.13 | 93.26 | 31.01 | 96.77 | 88.42 | 99.64 |

#### Mapped claims, CoT Flip Rate and reciprocal Visual ΔP

Each triple gives overall, absent and present values. FActScore groups mapped claims by their stated polarity. CoT Flip Rate groups text inversions by the selected finding. Visual ΔP compares decoders against Outcome-GRPO on common-correct Derm7pt lesions, overall and by absent injection or present erasure. Position sensitivity and autonomous regeneration are separate endpoints. Historical comparators use the same signed estimates as [TASK-029](TASK-029_report.md).

| Policy | Adapter SHA-256 | FActScore (%) | CoT Flip Rate (%) | Visual ΔP (pp) |
| --- | --- | --- | --- | --- |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 80.47 / 81.45 / 76.42 | 49.87 / 63.64 / 13.76 | -1.28 / -1.56 / -0.73 |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | — / — / — | — / — / — | — / — / — |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | — / — / — | — / — / — | — / — / — |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 79.24 / 81.13 / 73.12 | 29.87 / 40.08 / 10.87 | -0.98 / 2.90 / -6.55 |

DDI V–VI is a subset of DDI. Derm7pt Melanoma Recall uses melanoma as the positive diagnosis. DDI and Fitzpatrick17k use malignant sensitivity. All intervals use 10,000 paired cluster draws at seed 2027. Earlier policies remain versioned in the appendix. No paid queries or test-based model selection are permitted.

[Versioned results, paired intervals and implementation checks](TASK-030_details.md)

## Engineering log and audit appendix

## Registration · 2026-12-25T17:40:32Z

Training and clinical revision dfdaacdd19b53fc59d9dced512bc31db5565a539. [Fixed design](TASK-030_details.md).

## Verify sampled diagnosis spans and all three training recipes · 2026-12-25T17:41:06Z

The registered seed-2027 schedule preserves all prompt positions across the two backbones. The 54 editor directions at both polarities yielded 108 eligible probes in the three in-domain sources and zero of 108 in Derm1M per policy. The direct and observation answer encoders reproduced the reference token spans on both tokenizers across 338,106 checks including the second Qwen dose on the 56,351 training rows. These encoder checks cover legacy paths. We audited sampled diagnosis spans separately. [Details](TASK-030_details.md).

## Start mg4_grpo_only_p125_u100 · 2026-12-25T17:41:32Z

The 70-hour guard registered mg4_grpo_only_p125_u100 at 2026-12-25T17:41:28.643429+00:00 with registered training source dfdaacdd19b53fc59d9dced512bc31db5565a539. The launch revision is dfdaacdd19b53fc59d9dced512bc31db5565a539. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.125, flip coefficient 0.0 and a binding coefficient of zero through 150, then 0.0 from 151 through 600. The intact NLL weight inside binding is 0.50. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d. [Details](TASK-030_details.md).

## Lock the Qwen train-only projection before evaluating either gentle dose · 2026-12-25T17:42:38Z

The four doses use the same 176 correct historical training draws from 11 prompts. We fixed all six paired contrasts before looking at either new adapter. Each prompt contributes 16 draws. We average across draws within prompt and then across prompts. All four endpoints remain in the report. [Details](TASK-030_details.md).

## mg4_grpo_only_p125_u100 step=3 elapsed=0.053h · 2026-12-25T17:45:38Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.30%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,643 tokens. Mean update time was 19.21 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING. [Details](TASK-030_details.md).

## mg4_grpo_only_p125_u100 step=106 elapsed=0.528h · 2026-12-25T18:14:07Z

Verified 106 optimizer updates and 27,136 sampled responses. Mean training accuracy was 75.58%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,660,099 tokens. Mean update time was 16.63 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-030_details.md).

## mg4_grpo_only_p125_u100 step=150 elapsed=0.728h · 2026-12-25T18:26:16Z

Verified 150 optimizer updates and 38,400 sampled responses. Mean training accuracy was 76.19%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,353,442 tokens. Mean update time was 16.52 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-030_details.md).

## mg4_grpo_only_p125_u100 step=151 elapsed=0.733h · 2026-12-25T18:27:07Z

Verified 151 optimizer updates and 38,656 sampled responses. Mean training accuracy was 76.22%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,369,735 tokens. Mean update time was 16.52 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-030_details.md).

## mg4_grpo_only_p125_u100 step=200 elapsed=0.952h · 2026-12-25T18:39:37Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.59%, with 3 invalid traces and 1 at the token limit. The ranks generated 3,141,123 tokens. Mean update time was 16.39 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-030_details.md).

## mg4_grpo_only_p125_u100 step=308 elapsed=1.428h · 2026-12-25T19:08:03Z

Verified 308 optimizer updates and 78,848 sampled responses. Mean training accuracy was 77.39%, with 6 invalid traces and 1 at the token limit. The ranks generated 4,857,451 tokens. Mean update time was 16.18 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-030_details.md).

## mg4_grpo_only_p125_u100 step=400 elapsed=1.821h · 2026-12-25T19:31:49Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.90%, with 6 invalid traces and 1 at the token limit. The ranks generated 6,311,739 tokens. Mean update time was 16.00 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-030_details.md).

## mg4_grpo_only_p125_u100 step=511 elapsed=2.295h · 2026-12-25T20:00:09Z

Verified 511 optimizer updates and 130,816 sampled responses. Mean training accuracy was 78.31%, with 7 invalid traces and 1 at the token limit. The ranks generated 8,073,698 tokens. Mean update time was 15.85 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-030_details.md).

## mg4_grpo_only_p125_u100 step=600 elapsed=2.669h · 2026-12-25T20:22:36Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.67%, with 9 invalid traces and 1 at the token limit. The ranks generated 9,494,950 tokens. Mean update time was 15.74 seconds. Highest policy allocation was 32.65 GiB. Status COMPLETED. [Details](TASK-030_details.md).

## Start mg4_grpo_only_p125_u100 clinical evaluation · 2026-12-25T20:23:02Z

Seven physical GPUs are processing eight logical evaluation shards for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-030_details.md).

## Verify first answers for MedGemma-4B CausalDDx-GRPO-only · 2026-12-25T20:50:15Z

MedGemma-4B with CausalDDx-GRPO-only produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,116 invalid responses and the structured prompt yielded 1. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-030_details.md).

## Start q9_ddx_anchor_p250_g015 · 2026-12-25T20:50:43Z

The 70-hour guard registered q9_ddx_anchor_p250_g015 at 2026-12-25T20:50:39.951149+00:00 with registered training source dfdaacdd19b53fc59d9dced512bc31db5565a539. The launch revision is dfdaacdd19b53fc59d9dced512bc31db5565a539. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and a binding coefficient of zero through 200, then 0.015 from 201 through 600. The intact NLL weight inside binding is 0.50. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f. [Details](TASK-030_details.md).

## Pair clinical outcomes for MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · 2026-12-25T20:51:28Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 9442ee3e197c47de9ac1d057e272ffd8242c55156a3ca8db31b68810f65ed9c3. [Details](TASK-030_details.md).

## q9_ddx_anchor_p250_g015 step=3 elapsed=0.061h · 2026-12-25T20:55:00Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 80.99%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,476 tokens. Mean update time was 21.34 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING. [Details](TASK-030_details.md).

## q9_ddx_anchor_p250_g015 step=104 elapsed=0.537h · 2026-12-25T21:23:37Z

Verified 104 optimizer updates and 26,624 sampled responses. Mean training accuracy was 79.91%, with 0 invalid traces and 0 at the token limit. The ranks generated 1,584,227 tokens. Mean update time was 17.07 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-030_details.md).

## q9_ddx_anchor_p250_g015 step=200 elapsed=0.979h · 2026-12-25T21:50:11Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 81.26%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,049,293 tokens. Mean update time was 16.83 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-030_details.md).

## q9_ddx_anchor_p250_g015 step=201 elapsed=0.984h · 2026-12-25T21:50:47Z

Verified 201 optimizer updates and 51,456 sampled responses. Mean training accuracy was 81.26%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,064,420 tokens. Mean update time was 16.83 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-030_details.md).

## q9_ddx_anchor_p250_g015 step=305 elapsed=1.460h · 2026-12-25T22:19:12Z

Verified 305 optimizer updates and 78,080 sampled responses. Mean training accuracy was 81.72%, with 4 invalid traces and 0 at the token limit. The ranks generated 4,671,103 tokens. Mean update time was 16.71 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-030_details.md).

## q9_ddx_anchor_p250_g015 step=400 elapsed=1.896h · 2026-12-25T22:45:14Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 82.26%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,137,488 tokens. Mean update time was 16.65 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING. [Details](TASK-030_details.md).

## Verify the first-mention and fallback counts for q9_ddx_anchor_p250_g015 at 400 · 2026-12-25T22:45:54Z

Across the first 400 optimizer updates of q9_ddx_anchor_p250_g015, 5,855 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 18,096 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0196609 nats. The strict 2-nat ceiling was exceeded on 3/5855 (0.05%). Both terms exceeded their caps on 3/5855 (0.05%). Derm1M contributed 89,253 aligned claims with unit global weight and zero visual pairs. [Details](TASK-030_details.md).

## q9_ddx_anchor_p250_g015 step=505 elapsed=2.371h · 2026-12-25T23:13:46Z

Verified 505 optimizer updates and 129,280 sampled responses. Mean training accuracy was 82.66%, with 6 invalid traces and 0 at the token limit. The ranks generated 7,738,681 tokens. Mean update time was 16.57 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING. [Details](TASK-030_details.md).

## q9_ddx_anchor_p250_g015 step=600 elapsed=2.800h · 2026-12-25T23:39:33Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 82.99%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,184,839 tokens. Mean update time was 16.52 seconds. Highest policy allocation was 42.59 GiB. Status COMPLETED. [Details](TASK-030_details.md).

## Start q9_ddx_anchor_p250_g015 clinical evaluation · 2026-12-25T23:40:03Z

Seven physical GPUs are processing eight logical evaluation shards for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-030_details.md).

## Verify the first-mention and fallback counts for q9_ddx_anchor_p250_g015 at 600 · 2026-12-25T23:40:37Z

Across the first 600 optimizer updates of q9_ddx_anchor_p250_g015, 11,808 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 36,432 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0148507 nats. The strict 2-nat ceiling was exceeded on 9/11808 (0.08%). Both terms exceeded their caps on 8/11808 (0.07%). Derm1M contributed 132,527 aligned claims with unit global weight and zero visual pairs. [Details](TASK-030_details.md).

## Pin the Qwen training replay at binding weight 0.015 · 2026-12-25T23:40:59Z

We bound Qwen CausalDDx (0.250, 0.015) to its registered step-600 adapter 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b. The independent read of its weights, training source, model version, state, editor and fixed intervention settings agreed. Input registration 110a551f5f2b97d23e63d88ed627f73b043da413f5f0f03473f6ea66f99ce037. [Details](TASK-030_details.md).

## Verify first answers for Qwen3.5-9B CausalDDx · 2026-12-26T00:05:44Z

Qwen3.5-9B with CausalDDx produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,056 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-030_details.md).

## Start q9_ddx_anchor_p250_g025 · 2026-12-26T00:06:11Z

The 70-hour guard registered q9_ddx_anchor_p250_g025 at 2026-12-26T00:06:07.335162+00:00 with registered training source dfdaacdd19b53fc59d9dced512bc31db5565a539. The launch revision is dfdaacdd19b53fc59d9dced512bc31db5565a539. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and a binding coefficient of zero through 200, then 0.025 from 201 through 600. The intact NLL weight inside binding is 0.50. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f. [Details](TASK-030_details.md).

## Pair clinical outcomes for Qwen CausalDDx (0.250, 0.015) · 2026-12-26T00:06:37Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 412bdf1b3c6cb9ad589577a85434bb6acb317c744ba53183dfb1ad879c1c1bc7. [Details](TASK-030_details.md).

## q9_ddx_anchor_p250_g025 step=3 elapsed=0.076h · 2026-12-26T00:11:26Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 80.99%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,477 tokens. Mean update time was 20.49 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING. [Details](TASK-030_details.md).

## Seven-card runtime and progress · 2026-12-26T00:19:15Z

From 2026-12-25T23:19:18.188Z through 2026-12-26T00:19:17.222Z the seven devices averaged 40.28–75.08% utilization per card. The supervisor, sampler and preemptible guard have PIDs 1220454, 1903 and 3131. Guard mode at the last poll was dormant. The training stream has reached update 31. STATE retains only verified restore points.

One-second telemetry is time weighted. We use the independent ten-second series only inside gaps above three seconds and omit intervals above thirty seconds. Hardware counters include startup, transitions, separate training-input parity checks and any idle numerical checks. They do not measure training throughput.

## q9_ddx_anchor_p250_g025 step=104 elapsed=0.553h · 2026-12-26T00:40:05Z

Verified 104 optimizer updates and 26,624 sampled responses. Mean training accuracy was 79.96%, with 0 invalid traces and 0 at the token limit. The ranks generated 1,579,203 tokens. Mean update time was 17.09 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-030_details.md).

## q9_ddx_anchor_p250_g025 step=200 elapsed=0.996h · 2026-12-26T01:06:40Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 81.27%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,042,652 tokens. Mean update time was 16.84 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-030_details.md).

## q9_ddx_anchor_p250_g025 step=201 elapsed=1.000h · 2026-12-26T01:07:18Z

Verified 201 optimizer updates and 51,456 sampled responses. Mean training accuracy was 81.27%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,057,840 tokens. Mean update time was 16.84 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-030_details.md).

## q9_ddx_anchor_p250_g025 step=304 elapsed=1.474h · 2026-12-26T01:35:23Z

Verified 304 optimizer updates and 77,824 sampled responses. Mean training accuracy was 81.75%, with 4 invalid traces and 0 at the token limit. The ranks generated 4,645,901 tokens. Mean update time was 16.74 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-030_details.md).

## q9_ddx_anchor_p250_g025 step=400 elapsed=1.916h · 2026-12-26T02:02:20Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 82.30%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,120,840 tokens. Mean update time was 16.69 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING. [Details](TASK-030_details.md).

## Verify the first-mention and fallback counts for q9_ddx_anchor_p250_g025 at 400 · 2026-12-26T02:03:04Z

Across the first 400 optimizer updates of q9_ddx_anchor_p250_g025, 5,861 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 18,094 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0205528 nats. The strict 2-nat ceiling was exceeded on 5/5861 (0.09%). Both terms exceeded their caps on 3/5861 (0.05%). Derm1M contributed 88,635 aligned claims with unit global weight and zero visual pairs. [Details](TASK-030_details.md).

## q9_ddx_anchor_p250_g025 step=504 elapsed=2.389h · 2026-12-26T02:30:23Z

Verified 504 optimizer updates and 129,024 sampled responses. Mean training accuracy was 82.67%, with 6 invalid traces and 0 at the token limit. The ranks generated 7,701,935 tokens. Mean update time was 16.62 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING. [Details](TASK-030_details.md).

## q9_ddx_anchor_p250_g025 step=600 elapsed=2.822h · 2026-12-26T02:56:21Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 82.99%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,163,616 tokens. Mean update time was 16.56 seconds. Highest policy allocation was 42.59 GiB. Status COMPLETED. [Details](TASK-030_details.md).

## Start q9_ddx_anchor_p250_g025 clinical evaluation · 2026-12-26T02:56:51Z

Seven physical GPUs are processing eight logical evaluation shards for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-030_details.md).

## Verify the first-mention and fallback counts for q9_ddx_anchor_p250_g025 at 600 · 2026-12-26T02:57:29Z

Across the first 600 optimizer updates of q9_ddx_anchor_p250_g025, 11,792 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 36,423 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0157872 nats. The strict 2-nat ceiling was exceeded on 8/11792 (0.07%). Both terms exceeded their caps on 5/11792 (0.04%). Derm1M contributed 131,743 aligned claims with unit global weight and zero visual pairs. [Details](TASK-030_details.md).

## Pin the Qwen training replay at binding weight 0.025 · 2026-12-26T02:58:04Z

We bound Qwen CausalDDx (0.250, 0.025) to its registered step-600 adapter 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1. The independent read of its weights, training source, model version, state, editor and fixed intervention settings agreed. Input registration e2ae34234ff22f0a9f32a0a540d5ad579cb4c925a721175989ffcfae2a22a646. [Details](TASK-030_details.md).

## Verify matched settings and quantify training variation before binding · 2026-12-26T02:58:13Z

The process-control comparison holds the training settings and ordered inputs fixed. Sampled training trajectories can differ before any binding update. We compared post-update training records directly to document this source of variation. The checks were added after observing a difference in generated lengths. They use no clinical predictions or labels and make no model selection. [Details](TASK-030_details.md).

## Verify first answers for Qwen3.5-9B CausalDDx · 2026-12-26T03:23:00Z

Qwen3.5-9B with CausalDDx produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,094 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-030_details.md).

## Pair clinical outcomes for Qwen CausalDDx (0.250, 0.025) · 2026-12-26T03:23:54Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 bceacd21319fdb727eb32880d14cbdfdf10b8abf709a27ccd2022f1a70ddd3a3. [Details](TASK-030_details.md).

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-26T03:24:37Z

Compare the matched process policy and the two fixed Qwen doses with Outcome-GRPO, CausalDDx-GRPO-only and the corresponding TASK-027 CausalDDx policy within each backbone. Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. The three reference measurements per backbone retain their original file hashes. We retain the same 395 cases for both backbones. There is no model selection. [Details](TASK-030_details.md).

## Seal both Qwen training replay arms · 2026-12-26T03:25:10Z

All 12 guarded jobs returned complete records for the fixed 176 draws per new arm. The same 144 absent and 32 present assignments occur in each. We checked all draw identifiers, token lengths, source signatures and model bindings before computing contrasts. Receipt 23948a16042c934ebfaee3c8269ea3e729ae4d2662bb7379fef3f19a5c3f1b28. [Details](TASK-030_details.md).

## Bind nine policies to the first structured diagnosis responses · 2026-12-26T03:25:48Z

All policies share identical questions within each family. The frozen extraction covers 3,555 case traces. Each reference mapping agrees with the historical assignment. [Details](TASK-030_details.md).

## Verify training utilization for 3 matched runs · 2026-12-26T03:26:31Z

We isolated 3 training windows on seven devices. Logged wall-clock throughput ranged from 15.45 to 16.23 sampled responses per second across these runs. Clinical and signature inference, compilation before the first update, and preemptible checks outside training are excluded from these windows. [Details](TASK-030_details.md).

## Audit seven GPU timelines through clinical inference · 2026-12-26T03:26:39Z

Across seven GPUs from 2026-12-25T17:40:32.000Z through the end of clinical inference at 2026-12-26T03:22:31.262Z, the wall-time weighted utilization was 66.72%. The three completed training windows averaged 70.31%. The overall figure includes keepalive periods and time outside the identified jobs. [Details](TASK-030_details.md).

## Verify the matched MedGemma factorial and all six Qwen dose contrasts · 2026-12-26T03:26:47Z

The MedGemma comparison matches both process-enabled arms at λ_proc 0.125 and unmapped floor 1.0. The difference of differences is (CausalDDx − CausalDDx-CFBind-only) − (matched CausalDDx-GRPO-only − Outcome-GRPO). The process factor includes the clinical shaping, repetition and gate settings. The Qwen curves hold λ_proc at 0.25 and the unmapped floor at 0.25. Each three-digit dose denotes thousandths. Every contrast subtracts the second policy from the first. [Details](TASK-030_details.md).

## Replay the saved first-mention training queues · 2026-12-26T03:27:39Z

The queues after MedGemma updates 3, 150, 151, 200 and 400 and Qwen updates 3, 200, 201 and 400 provided the following updates. All 96 prompt occurrences in the three common snapshots matched the signed historical digest. The replay checked the sampled diagnosis against a decode-only tokenizer and independently located its token boundaries by exact prefix equality. It verified the prefix digest, length, assigned citation and signed claim records on the selected responses. Findings and diagnosis fallbacks use jointly encoded direct answers. Each Derm1M claim retained unit information weight and no Derm1M response supplied a counterfactual pair. [Details](TASK-030_details.md).

## Qwen dose response on matched training prompts and fixed clinical endpoints · 2026-12-26T03:28:54Z

All four registered endpoints are shown. The two displayed axes are mean first-mention training response and structured first-answer Derm7pt balanced accuracy. The frontier marks undominated point estimates on these two axes. It conveys neither statistical superiority nor a choice of dose. Melanoma recall is shown separately. We made no changes based on held-out outcomes. [Details](TASK-030_details.md).

## Seal the pure text inversion measurements · 2026-12-26T03:31:01Z

The three new policies returned 1,185 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers. [Details](TASK-030_details.md).

## Seal the own visual intervention measurements · 2026-12-26T03:35:41Z

The three new policies returned 1,185 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers. [Details](TASK-030_details.md).

## Reconcile all clinical endpoints and the historical mechanism controls · 2026-12-26T03:42:44Z

The primary scorecard now includes the three historical comparator rows that were missing from its mechanism panels. Their 27 values match the earlier display in [TASK-029](TASK-029_report.md). All 152 clinical values kept their previous display. This check used only archived first responses and the original evaluation rules. [Details](TASK-030_details.md).

## Seal the full visual crossover before scoring · 2026-12-26T03:54:46Z

The eight logical ranks cover all 216 shards. Of 10,665 assigned slots, 10,665 admit interventions. The same edited tensor hashes were verified before and after each decoder change. We reproduced the control self-cell files byte for byte after restoring the old design pointer, including the original tensor hashes. The unit of inference is the lesion. Multiple decoder responses to the same case do not count as independent samples. [Details](TASK-030_details.md).
