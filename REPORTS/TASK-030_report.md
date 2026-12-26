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
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 82.62 / 89.05 / 56.60 | 36.71 / 42.51 / 4.92 | -0.66 / -0.59 / -0.46 |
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
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 78.99 / 80.02 / 74.16 | 48.35 / 59.74 / 8.05 | 0.72 / 2.03 / -2.54 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 78.73 / 79.68 / 75.10 | 48.86 / 62.87 / 17.89 | 1.17 / 2.06 / -0.86 |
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

## Check calibration drift, checklist coverage and fixed-input effects · 2026-12-26T03:56:46Z

All three policies used process credit. Among nine comparisons on jointly correct cases, 2/9 Visual ΔP intervals were wholly positive. Each interval describes a fixed pair of policies. The next stage uses the frozen signature tasks. [Details](TASK-030_details.md).

### Polarity of the prespecified cited finding

Visual ΔP uses cited minus placebo gold-probability drop in percentage points. The fixed-input contrast averages the two within-source decoder differences. Both sources must select the same sign for the absent or present stratum. Mixed signs remain separate and contribute to All. The common-correct population is primary. Intervals use 10,000 diagnosis-stratified draws at seed 2027. Missing strata have no estimate. These post hoc slices do not select policies.

| Candidate | Reference | Population | Sign | N | Visual ΔP | Input source | Own diagonal |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | common_correct | All | 258 | -0.66 [-2.09, 0.73] | 8.00 [4.72, 11.28] | 7.33 [3.85, 10.74] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | common_correct | Absent injection | 203 | -0.59 [-2.31, 1.08] | 10.40 [6.64, 14.25] | 9.82 [5.69, 13.91] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | common_correct | Present erasure | 21 | -0.46 [-2.46, 1.34] | -6.33 [-9.29, -3.38] | -6.79 [-11.53, -2.22] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | common_correct | Mixed | 34 | -1.24 [-3.97, 1.24] | 2.47 [-0.02, 5.34] | 1.23 [-1.67, 4.86] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | all_eligible | All | 395 | -0.50 [-1.60, 0.56] | 5.24 [2.82, 7.65] | 4.73 [2.03, 7.39] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | all_eligible | Absent injection | 301 | -0.39 [-1.73, 0.94] | 7.31 [4.37, 10.23] | 6.92 [3.64, 10.19] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | all_eligible | Present erasure | 34 | -0.77 [-3.30, 1.21] | -6.82 [-12.16, -2.59] | -7.59 [-14.96, -2.08] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | all_eligible | Mixed | 60 | -0.91 [-2.64, 0.68] | 1.65 [-0.87, 3.83] | 0.74 [-2.58, 3.58] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | concordant | All | 139 | 0.01 [-1.94, 1.90] | 10.18 [5.66, 14.90] | 10.19 [5.32, 15.28] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | concordant | Absent injection | 133 | -0.01 [-2.05, 1.97] | 10.61 [5.92, 15.55] | 10.61 [5.53, 15.87] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | concordant | Present erasure | 6 | 0.36 [-0.04, 1.10] | 0.66 [0.01, 1.91] | 1.02 [-0.00, 3.01] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | concordant | Mixed | 0 | — | — | — |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | common_correct | All | 263 | 0.81 [-1.09, 2.68] | 3.76 [1.31, 6.32] | 4.57 [1.43, 7.80] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | common_correct | Absent injection | 224 | 1.38 [-0.70, 3.50] | 4.34 [1.69, 7.17] | 5.71 [2.06, 9.48] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | common_correct | Present erasure | 5 | 0.09 [0.04, 0.18] | 0.01 [0.00, 0.02] | 0.10 [0.04, 0.18] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | common_correct | Mixed | 34 | -2.84 [-9.06, 1.15] | 0.53 [-8.27, 8.45] | -2.32 [-10.26, 2.90] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | all_eligible | All | 395 | 0.25 [-1.20, 1.68] | 4.26 [2.21, 6.42] | 4.51 [1.91, 7.17] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | all_eligible | Absent injection | 334 | 0.54 [-1.07, 2.16] | 4.79 [2.51, 7.12] | 5.33 [2.35, 8.39] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | all_eligible | Present erasure | 7 | 0.26 [0.03, 0.64] | 0.00 [0.00, 0.01] | 0.26 [0.04, 0.64] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | all_eligible | Mixed | 54 | -1.54 [-5.44, 1.12] | 1.53 [-4.53, 7.14] | -0.01 [-5.58, 4.89] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | concordant | All | 170 | 2.07 [-0.40, 4.53] | 4.43 [1.46, 7.55] | 6.50 [2.35, 10.86] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | concordant | Absent injection | 168 | 2.09 [-0.40, 4.58] | 4.48 [1.49, 7.70] | 6.57 [2.43, 10.97] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | concordant | Present erasure | 1 | 0.03 | 0.03 | 0.06 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | concordant | Mixed | 1 | 0.00 | 0.02 | 0.02 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | common_correct | All | 260 | -5.80 [-8.06, -3.64] | 3.38 [0.57, 6.29] | -2.42 [-6.26, 1.28] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | common_correct | Absent injection | 221 | -6.38 [-9.00, -3.89] | 3.81 [0.56, 7.11] | -2.58 [-6.97, 1.68] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | common_correct | Present erasure | 4 | 0.06 [-0.00, 0.16] | 0.02 [0.00, 0.04] | 0.08 [-0.00, 0.19] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | common_correct | Mixed | 35 | -2.82 [-6.65, -0.26] | 1.09 [-5.41, 7.20] | -1.73 [-8.66, 4.16] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | all_eligible | All | 395 | -4.12 [-5.87, -2.47] | 3.79 [1.62, 6.12] | -0.33 [-3.26, 2.59] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | all_eligible | Absent injection | 334 | -4.44 [-6.39, -2.55] | 4.17 [1.58, 6.79] | -0.27 [-3.59, 3.01] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | all_eligible | Present erasure | 5 | 0.05 [0.00, 0.13] | 0.02 [0.00, 0.03] | 0.06 [0.00, 0.16] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | all_eligible | Mixed | 56 | -2.60 [-5.26, -0.60] | 1.87 [-2.54, 6.40] | -0.73 [-5.16, 3.44] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | concordant | All | 163 | -6.78 [-10.05, -3.67] | 4.02 [0.26, 7.99] | -2.77 [-8.03, 2.34] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | concordant | Absent injection | 162 | -6.82 [-10.03, -3.71] | 4.04 [0.28, 7.94] | -2.78 [-8.01, 2.37] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | concordant | Present erasure | 1 | 0.03 | 0.03 | 0.06 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | concordant | Mixed | 0 | — | — | — |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | common_correct | All | 289 | 0.72 [-0.75, 2.20] | 0.46 [-2.06, 2.95] | 1.18 [-1.46, 3.78] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | common_correct | Absent injection | 160 | 2.03 [0.16, 3.91] | -0.13 [-3.26, 2.88] | 1.90 [-1.14, 4.94] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | common_correct | Present erasure | 64 | -2.54 [-5.62, 0.35] | 1.16 [-2.31, 3.84] | -1.39 [-6.56, 3.14] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | common_correct | Mixed | 65 | 0.72 [-2.39, 3.79] | 1.22 [-6.62, 9.21] | 1.94 [-5.38, 9.31] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_eligible | All | 395 | 0.87 [-0.51, 2.23] | 0.92 [-1.25, 3.11] | 1.79 [-0.59, 4.15] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_eligible | Absent injection | 216 | 2.35 [0.47, 4.30] | -0.49 [-2.92, 1.95] | 1.86 [-0.96, 4.70] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_eligible | Present erasure | 85 | -3.20 [-5.64, -0.76] | -0.28 [-3.35, 2.49] | -3.48 [-7.78, 0.64] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_eligible | Mixed | 94 | 1.15 [-1.28, 3.55] | 5.25 [-0.60, 11.32] | 6.41 [0.80, 12.05] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | concordant | All | 140 | 1.53 [-0.33, 3.41] | -1.16 [-4.25, 1.80] | 0.38 [-2.41, 3.20] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | concordant | Absent injection | 118 | 2.05 [0.01, 4.16] | -1.17 [-4.86, 2.35] | 0.88 [-2.29, 4.14] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | concordant | Present erasure | 20 | -1.99 [-2.67, -0.71] | 0.14 [0.05, 0.25] | -1.85 [-2.58, -0.54] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | concordant | Mixed | 2 | 6.14 [6.14, 6.14] | -13.51 [-13.51, -13.51] | -7.38 [-7.38, -7.38] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | common_correct | All | 286 | 2.21 [0.65, 3.78] | 2.17 [0.40, 3.95] | 4.38 [1.90, 6.77] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | common_correct | Absent injection | 206 | 2.93 [1.05, 4.84] | 1.42 [0.40, 2.60] | 4.34 [2.17, 6.56] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | common_correct | Present erasure | 61 | -0.74 [-3.60, 2.17] | 1.61 [-2.63, 5.61] | 0.87 [-4.93, 6.55] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | common_correct | Mixed | 19 | 3.87 [-0.47, 8.46] | 12.09 [-5.54, 28.30] | 15.96 [-2.66, 32.77] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_eligible | All | 395 | 1.70 [0.24, 3.14] | 1.58 [0.20, 2.98] | 3.27 [1.22, 5.37] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_eligible | Absent injection | 280 | 2.78 [1.02, 4.52] | 0.91 [-0.03, 1.98] | 3.70 [1.61, 5.76] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_eligible | Present erasure | 81 | -2.11 [-4.94, 0.67] | 1.25 [-1.88, 4.28] | -0.86 [-5.64, 3.69] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_eligible | Mixed | 34 | 1.79 [-2.85, 6.07] | 7.82 [-2.53, 18.39] | 9.61 [-1.33, 20.74] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | concordant | All | 168 | 2.09 [0.35, 3.99] | 1.03 [0.02, 2.37] | 3.13 [1.02, 5.37] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | concordant | Absent injection | 145 | 2.35 [0.42, 4.40] | 0.82 [-0.10, 2.15] | 3.17 [0.98, 5.51] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | concordant | Present erasure | 22 | 0.48 [-1.00, 2.62] | 2.47 [0.00, 7.40] | 2.95 [-0.99, 10.05] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | concordant | Mixed | 1 | 0.00 | -0.02 | -0.02 |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | common_correct | All | 288 | -1.46 [-2.97, 0.11] | 4.84 [2.41, 7.46] | 3.38 [0.37, 6.53] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | common_correct | Absent injection | 191 | -0.60 [-2.19, 1.03] | 4.57 [2.09, 7.23] | 3.98 [1.06, 7.11] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | common_correct | Present erasure | 65 | -3.89 [-8.31, 0.50] | 4.75 [-0.06, 9.29] | 0.86 [-6.48, 8.21] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | common_correct | Mixed | 32 | -1.72 [-5.45, 2.10] | 6.62 [-6.15, 20.37] | 4.90 [-8.60, 19.27] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_eligible | All | 395 | -0.68 [-2.04, 0.75] | 3.93 [1.97, 5.98] | 3.25 [0.75, 5.84] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_eligible | Absent injection | 256 | -0.83 [-2.48, 0.80] | 3.05 [1.11, 5.17] | 2.22 [-0.29, 4.83] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_eligible | Present erasure | 86 | -1.72 [-5.36, 1.96] | 2.88 [-0.88, 6.45] | 1.16 [-4.80, 7.05] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_eligible | Mixed | 53 | 1.76 [-1.36, 5.01] | 9.85 [1.52, 18.92] | 11.61 [2.32, 21.53] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | concordant | All | 158 | 0.16 [-1.73, 2.04] | 4.11 [1.67, 6.77] | 4.27 [0.98, 7.73] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | concordant | Absent injection | 135 | -0.04 [-1.96, 1.81] | 4.14 [1.40, 7.12] | 4.09 [0.63, 7.62] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | concordant | Present erasure | 22 | 1.44 [-4.67, 8.05] | 4.12 [-0.01, 10.39] | 5.56 [-4.11, 17.40] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | concordant | Mixed | 1 | -0.01 | 0.00 | -0.00 |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | common_correct | All | 292 | 1.17 [-0.20, 2.58] | -2.90 [-5.02, -0.87] | -1.73 [-4.26, 0.75] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | common_correct | Absent injection | 159 | 2.06 [0.17, 4.04] | -3.62 [-6.48, -0.93] | -1.56 [-4.95, 1.74] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | common_correct | Present erasure | 88 | -0.86 [-3.09, 1.47] | -0.49 [-1.96, 0.60] | -1.35 [-3.89, 1.26] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | common_correct | Mixed | 45 | 1.97 [-1.81, 5.85] | -5.05 [-14.18, 4.20] | -3.08 [-13.23, 6.87] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_eligible | All | 395 | 1.11 [-0.19, 2.44] | -1.48 [-3.28, 0.29] | -0.36 [-2.53, 1.79] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_eligible | Absent injection | 215 | 2.38 [0.50, 4.33] | -2.17 [-4.41, -0.04] | 0.21 [-2.62, 3.02] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_eligible | Present erasure | 120 | -1.65 [-3.66, 0.34] | -1.28 [-3.03, 0.21] | -2.93 [-5.64, -0.33] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_eligible | Mixed | 60 | 2.08 [-0.86, 5.28] | 0.62 [-6.96, 8.45] | 2.70 [-5.40, 10.93] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | concordant | All | 144 | 0.69 [-1.24, 2.73] | -3.72 [-6.49, -1.16] | -3.03 [-6.20, 0.03] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | concordant | Absent injection | 118 | 1.22 [-1.06, 3.61] | -4.54 [-7.89, -1.52] | -3.32 [-7.10, 0.28] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | concordant | Present erasure | 26 | -1.74 [-1.82, -1.63] | 0.02 [0.00, 0.03] | -1.72 [-1.81, -1.61] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | concordant | Mixed | 0 | — | — | — |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | common_correct | All | 290 | 2.95 [1.62, 4.30] | -1.75 [-3.87, 0.33] | 1.20 [-1.29, 3.67] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | common_correct | Absent injection | 196 | 3.74 [2.14, 5.37] | -2.28 [-4.74, 0.12] | 1.45 [-1.59, 4.46] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | common_correct | Present erasure | 72 | 0.86 [-1.57, 3.34] | -0.77 [-2.39, 0.85] | 0.09 [-2.70, 3.35] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | common_correct | Mixed | 22 | 2.75 [-2.84, 8.47] | -0.24 [-13.73, 12.63] | 2.51 [-11.75, 15.74] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_eligible | All | 395 | 2.05 [0.74, 3.38] | -0.94 [-2.61, 0.70] | 1.11 [-1.02, 3.20] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_eligible | Absent injection | 260 | 3.17 [1.50, 4.84] | -1.17 [-3.24, 0.85] | 1.99 [-0.64, 4.60] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_eligible | Present erasure | 97 | -0.65 [-3.26, 1.78] | -0.51 [-1.90, 0.84] | -1.16 [-4.09, 1.74] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_eligible | Mixed | 38 | 1.31 [-2.08, 4.85] | -0.39 [-8.17, 7.87] | 0.92 [-7.44, 9.47] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | concordant | All | 159 | 2.26 [0.71, 3.75] | -2.75 [-5.30, -0.38] | -0.49 [-3.35, 2.29] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | concordant | Absent injection | 132 | 2.89 [1.09, 4.74] | -3.31 [-6.38, -0.54] | -0.42 [-3.95, 2.84] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | concordant | Present erasure | 27 | -0.84 [-1.53, -0.40] | 0.00 [-0.05, 0.05] | -0.84 [-1.54, -0.39] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | concordant | Mixed | 0 | — | — | — |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | common_correct | All | 292 | 1.49 [-0.54, 3.56] | -1.62 [-3.65, 0.34] | -0.13 [-2.81, 2.68] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | common_correct | Absent injection | 191 | 0.83 [-1.18, 2.90] | -1.43 [-4.03, 1.18] | -0.61 [-3.74, 2.58] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | common_correct | Present erasure | 86 | 2.74 [-2.13, 7.86] | -3.11 [-5.89, -0.84] | -0.37 [-5.25, 4.92] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | common_correct | Mixed | 15 | 2.77 [-1.19, 7.13] | 4.53 [-6.51, 15.63] | 7.30 [-6.82, 21.92] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_eligible | All | 395 | 2.00 [0.32, 3.80] | -0.91 [-2.51, 0.64] | 1.09 [-1.22, 3.48] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_eligible | Absent injection | 254 | 1.04 [-0.88, 2.96] | -0.96 [-3.06, 1.11] | 0.08 [-2.67, 2.89] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_eligible | Present erasure | 120 | 4.00 [0.06, 8.05] | -2.11 [-4.37, -0.16] | 1.89 [-2.45, 6.34] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_eligible | Mixed | 21 | 2.18 [-1.37, 5.99] | 6.52 [-1.63, 14.73] | 8.71 [-2.02, 19.85] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | concordant | All | 164 | 3.01 [0.45, 5.65] | -2.03 [-4.81, 0.63] | 0.98 [-2.48, 4.52] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | concordant | Absent injection | 133 | 2.29 [-0.10, 4.73] | -1.90 [-5.11, 1.18] | 0.39 [-3.30, 4.07] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | concordant | Present erasure | 31 | 6.12 [-2.15, 15.84] | -2.61 [-7.56, -0.02] | 3.50 [-5.08, 13.62] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | concordant | Mixed | 0 | — | — | — |

Text inversion reverses all closed claims. The strata use the original sign of the first unambiguous cited finding. They describe the trace and cannot isolate an individual text edit. No unambiguous finding means Unassigned.

| Policy | Population | Original sign | N | CoT Flip Rate (%) |
| --- | --- | --- | ---: | ---: |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | all_text | All | 395 | 35.19 [30.89, 39.75] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | all_text | Absent | 390 | 35.38 [31.03, 40.00] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | all_text | Present | 5 | 20.00 [0.00, 60.00] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | all_text | Unassigned | 0 | — |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | correct_text | All | 275 | 40.73 [35.64, 45.82] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | correct_text | Absent | 271 | 41.33 [36.16, 46.49] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | correct_text | Present | 4 | 0.00 [0.00, 0.00] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | correct_text | Unassigned | 0 | — |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | all_text | All | 395 | 36.71 [32.41, 41.27] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | all_text | Absent | 334 | 42.51 [37.43, 47.60] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | all_text | Present | 61 | 4.92 [0.00, 11.48] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | all_text | Unassigned | 0 | — |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | correct_text | All | 275 | 40.73 [35.64, 45.82] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | correct_text | Absent | 234 | 47.44 [41.88, 52.99] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | correct_text | Present | 41 | 2.44 [0.00, 7.32] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | correct_text | Unassigned | 0 | — |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | all_text | All | 395 | 47.59 [43.04, 52.15] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | all_text | Absent | 328 | 55.79 [50.91, 60.98] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | all_text | Present | 67 | 7.46 [1.49, 14.93] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | all_text | Unassigned | 0 | — |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | correct_text | All | 275 | 53.45 [48.36, 58.55] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | correct_text | Absent | 230 | 62.61 [56.96, 68.26] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | correct_text | Present | 45 | 6.67 [0.00, 15.56] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | correct_text | Unassigned | 0 | — |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | all_text | All | 395 | 35.70 [31.14, 40.25] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | all_text | Absent | 388 | 36.08 [31.70, 40.72] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | all_text | Present | 7 | 14.29 [0.00, 42.86] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | all_text | Unassigned | 0 | — |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | correct_text | All | 279 | 39.78 [34.41, 44.80] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | correct_text | Absent | 274 | 40.51 [35.40, 45.62] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | correct_text | Present | 5 | 0.00 [0.00, 0.00] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | correct_text | Unassigned | 0 | — |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | all_text | All | 395 | 48.35 [43.54, 53.16] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | all_text | Absent | 308 | 59.74 [54.22, 65.26] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | all_text | Present | 87 | 8.05 [3.45, 13.79] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | all_text | Unassigned | 0 | — |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | correct_text | All | 297 | 46.46 [41.41, 51.52] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | correct_text | Absent | 229 | 58.08 [51.97, 64.19] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | correct_text | Present | 68 | 7.35 [2.94, 13.24] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | correct_text | Unassigned | 0 | — |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | all_text | All | 395 | 48.86 [44.05, 53.67] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | all_text | Absent | 272 | 62.87 [56.99, 68.75] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | all_text | Present | 123 | 17.89 [11.38, 24.39] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | all_text | Unassigned | 0 | — |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | correct_text | All | 301 | 47.18 [42.19, 52.16] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | correct_text | Absent | 208 | 60.10 [53.85, 66.35] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | correct_text | Present | 93 | 18.28 [11.83, 24.73] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | correct_text | Unassigned | 0 | — |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_text | All | 395 | 29.87 [25.32, 34.43] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_text | Absent | 257 | 40.08 [34.24, 45.91] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_text | Present | 138 | 10.87 [5.80, 15.94] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_text | Unassigned | 0 | — |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | correct_text | All | 298 | 26.85 [22.15, 31.88] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | correct_text | Absent | 196 | 35.20 [29.08, 41.84] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | correct_text | Present | 102 | 10.78 [4.90, 16.67] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | correct_text | Unassigned | 0 | — |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_text | All | 395 | 17.97 [14.43, 21.77] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_text | Absent | 218 | 22.02 [16.97, 27.06] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_text | Present | 177 | 12.99 [8.47, 18.08] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_text | Unassigned | 0 | — |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | correct_text | All | 296 | 14.19 [10.47, 18.24] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | correct_text | Absent | 163 | 14.11 [9.20, 19.63] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | correct_text | Present | 133 | 14.29 [9.02, 20.30] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | correct_text | Unassigned | 0 | — |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_text | All | 395 | 49.87 [45.32, 54.68] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_text | Absent | 286 | 63.64 [58.39, 68.88] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_text | Present | 109 | 13.76 [8.26, 20.18] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_text | Unassigned | 0 | — |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | correct_text | All | 300 | 49.33 [44.67, 54.00] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | correct_text | Absent | 218 | 63.30 [57.34, 68.81] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | correct_text | Present | 82 | 12.20 [6.10, 18.29] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | correct_text | Unassigned | 0 | — |

## Bind the in-domain adapters and fourteen sealed reference policies · 2026-12-26T03:59:21Z

The three new adapters add 16,116 leading questions and 12,153 intact risk records. Fourteen prior policies contribute 672 files containing 131,922 responses. Each reused file and its original metadata must match the archived seal byte for byte. Both inference suites use the same original questions, option strings, protected input order and visual editors. Only new adapters can enter the inference pool. [Details](TASK-030_details.md).

## Seal both signature suites before reference joins · 2026-12-26T04:21:52Z

All 816 logical files and their metadata passed independent source and prompt reconstruction. The 144 new files and 672 sealed references contain 91,324 first responses and 68,867 risk records. The worker measured 3,876 candidate intervention pairs before any correctness filter. 0 edited tensors equaled their originals. Counts after clinical eligibility may be much smaller. [Details](TASK-030_details.md).

## Audit seven GPU timelines through analysis · 2026-12-26T04:22:35Z

Across seven GPUs from 2026-12-25T17:40:32.000Z through the end of analysis at 2026-12-26T04:17:09.790Z, the wall-time weighted utilization was 64.90%. The three completed training windows averaged 70.31%. The overall figure includes keepalive periods and time outside the identified jobs. [Details](TASK-030_details.md).

## Verify the leading-suggestion and retrospective risk estimates · 2026-12-26T04:24:27Z

The deterministic replay matched the statistical file byte for byte. A separate calculation checked 6,552 point estimates with 6,552 available intervals. Maximum absolute difference was 6.106e-15. The 241 lesions without the three major checklist criteria include 229 non-melanomas and 12 melanomas. Under the named risk categories there are 182 named benign, 25 named malignant and 34 other diagnoses. The scorecard summarizes these estimates. The tables below include all registered comparisons. [Details](TASK-030_details.md).

## Audit GPU utilization across the recorded windows · 2026-12-26T04:24:49Z

From 2026-12-25T17:40:32.306Z through 2026-12-26T04:24:50.339Z the seven devices averaged 40.90–78.46% utilization per card. The supervisor, sampler and preemptible guard have PIDs 1220454, 1903 and 3131. Guard mode at the last poll was keepalive. No optimizer step is inferred from telemetry. [Details](TASK-030_details.md).

## Verify all three training endpoints and the standard clinical and mechanism panels · 2026-12-26T04:25:19Z

The matched MedGemma process policy and the two Qwen policies completed 1,800 updates and 460,800 training draws. The matched MedGemma control used zero paired edits. The two Qwen schedules used 96,455 paired edits, excluding Derm1M. All three terminal checkpoints passed device-independent checks of the saved master weights, adapters, four optimizer shards and four random states. [Details](TASK-030_details.md).

## Verify the detached evaluation supervisor and seven device streams · 2026-12-26T04:26:01Z

From 2026-12-26T03:26:03.511Z through 2026-12-26T04:26:03.384Z the seven devices averaged 43.24–58.07% utilization per card. The supervisor, sampler and preemptible guard have PIDs 1390297, 1903 and 3131. Guard mode at the last poll was keepalive. No optimizer step is inferred from telemetry.

One-second telemetry is time weighted. We use the independent ten-second series only inside gaps above three seconds and omit intervals above thirty seconds. Hardware counters include startup, transitions, separate training-input parity checks and any idle numerical checks. They do not measure training throughput.

## Lock the held-out position and autonomous regeneration protocols · 2026-12-26T04:28:14Z

The registration covers 395 Derm7pt test lesions, 15 core policies and 41 distinct decoder–donor combinations. The two fixed text donors are Outcome-GRPO and the ontology version of CausalDDx-GRPO-only within each backbone. Both historical CausalDDx-v1 policies remain identifiable. Direct checklist and explanation counts add five references, including the original MedGemma process policy. [Details](TASK-030_details.md).

## Seal the held-out paired position scores · 2026-12-26T04:55:16Z

The position workers reconstructed all 5,925 original policy responses on 395 independent lesions. Of these policy–lesion pairs, 5,898 had a visual intervention and 5,898 also had an answer prefix. The two verification passes agreed on all 511 files. Checkpoint guards and immutable file digests cover every model family and device. [Details](TASK-030_details.md).

## Seal both autonomous regeneration protocols · 2026-12-26T05:08:59Z

All 23,592 greedy responses are sealed. Every eligible policy–lesion pair has four responses across two edit arms and two protocols. Both verification passes matched all 105 start records and 105 output files. Each generation was attempted once. The paired lesions and cited and placebo conditions were fixed before inspecting their diagnoses. [Details](TASK-030_details.md).

## Verify the held-out position, autonomous flip and coverage estimates · 2026-12-26T05:14:55Z

All 395 independent Derm7pt lesions were reviewed for each of 15 policies. The held-out comparison preserves both within-policy text and two common text sources. We report 6,633 marginal 95% intervals. An independent summation of the same stratified lesion draws checked the numeric results. The explanation analysis covers 20 policies. [Details](TASK-030_details.md).

## Verify the detached evaluation supervisor and seven device streams · 2026-12-26T05:15:31Z

From 2026-12-26T04:15:33.778Z through 2026-12-26T05:15:32.659Z the seven devices averaged 53.98–56.64% utilization per card. The supervisor, sampler and preemptible guard have PIDs 1405888, 1903 and 3131. Guard mode at the last poll was keepalive. No optimizer step is inferred from telemetry.

One-second telemetry is time weighted. We use the independent ten-second series only inside gaps above three seconds and omit intervals above thirty seconds. Hardware counters include startup, transitions, separate training-input parity checks and any idle numerical checks. They do not measure training throughput.

## Lock the specialty append against the original cohorts and controls · 2026-12-26T05:16:28Z

The specialty append commits three step-600 adapters and preserves all 17 archived policies, including 12 controls. All 20 policies share the original questions and image groups. The expanded comparison includes 29 new paired contrasts and preserves all 17 historical contrasts. No result will select a policy. [Details](TASK-030_details.md).

## Queue the CPU paper export after the specialty check · 2026-12-26T05:16:41Z

The controller requested a combined paper and dashboard milestone after both studies close. The presentation will show λ_cf 0.025 on both backbones and all four registered Qwen doses. This reporting choice followed the earlier benchmark readout. It does not establish prospective validation of a selected dose. We retain the frozen inputs, every clinical endpoint and the existing training registry. The current specialty check continues without any new training or paid requests.

## Verify the detached evaluation supervisor and seven device streams · 2026-12-26T05:43:45Z

From 2026-12-26T04:43:47.651Z through 2026-12-26T05:43:47.421Z the seven devices averaged 62.49–63.88% utilization per card. The supervisor, sampler and preemptible guard have PIDs 1405888, 1903 and 3131. Guard mode at the last poll was dormant. No optimizer step is inferred from telemetry.

One-second telemetry is time weighted. We use the independent ten-second series only inside gaps above three seconds and omit intervals above thirty seconds. Hardware counters include startup, transitions, separate training-input parity checks and any idle numerical checks. They do not measure training throughput.

## Seal all additional specialty answers · 2026-12-26T05:54:28Z

All 129,837 first answers passed the prompt, image span, adapter, question order and batch integrity checks. The seven ranks finished both model families and produced 1,113 immutable batches. Both checks returned cb6c67085f21337eea0edb72566d81e5be49bb6fe472ce72e59ab942c9987fdd. Risk estimation will reuse these structured observation prefixes. The reference join remains closed. [Details](TASK-030_details.md).

## Verify and seal the specialty risk estimates · 2026-12-26T06:00:03Z

The 4,260 risk estimates in 1,071 batches matched their exact structured observations and tokenized continuation paths. Both checks verified the complete seal 1245f87fc0701e9adb1386f2a64c30407bdc664c2563a429f4d449b838e0c832. The independent reference join can now proceed. No question or answer was removed on the basis of its prediction. [Details](TASK-030_details.md).

## Reconcile GPU time through the final specialty inference · 2026-12-26T06:00:45Z

From 2026-12-25T17:40:32.000Z to 2026-12-26T05:58:55.488Z, the end of specialty GPU inference, we observed 12.3065 wall hours on seven devices. The overall mean utilization was 64.04%. Training windows averaged 70.31%. Named training and evaluation windows, including the matched training replay and excluding the auxiliary numerical checks, averaged 65.64%. [Details](TASK-030_details.md).

## Verify the detached evaluation supervisor and seven device streams · 2026-12-26T06:02:08Z

From 2026-12-26T05:02:11.385Z through 2026-12-26T06:02:09.741Z the seven devices averaged 57.35–59.23% utilization per card. The supervisor, sampler and preemptible guard have PIDs 1433703, 1903 and 3131. Guard mode at the last poll was keepalive. No optimizer step is inferred from telemetry.

One-second telemetry is time weighted. We use the independent ten-second series only inside gaps above three seconds and omit intervals above thirty seconds. Hardware counters include startup, transitions, separate training-input parity checks and any idle numerical checks. They do not measure training throughput.

## Verify the complete five-specialty comparison · 2026-12-26T06:07:01Z

The three additional policies were evaluated on the frozen RFMiD, BUSI and PathVQA cohorts. We retained the 12 controls and five other previously evaluated policies. All 7,378 estimates and contrasts from the earlier 17-policy analysis reproduced exactly. A second implementation verified all 14,322 policy estimates and paired differences across 29 panels. [Details](TASK-030_details.md).

## Complete the matched process, dose, held-out and five-specialty comparisons · 2026-12-26T06:07:43Z

All three policies completed 600 updates at seed 2027. The training logs account for 460,800 sampled responses. The ledger grew by 72 clinical rows and 39 specialty rows to 3,091 rows. We kept all registered policies and did not use test results for training, threshold setting or checkpoint selection. The comparisons were specified with earlier benchmark results already known.

### A · Matched MedGemma process control

The process arms use λ_proc 0.125 and an unmapped floor of 1.0. The binding arms use λ_cf 0.025. The process factor includes risk shaping, the repeat penalty and the faithfulness gate. The interaction subtracts the process effect without binding from the process effect with binding. The earlier v1 and ontology v2 process references remain separate in the appendix.

| Policy (λ_proc, λ_cf) | Adapter SHA-256 | Derm7pt BAcc % | Derm7pt Melanoma Recall % |
| --- | --- | ---: | ---: |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 55.62 [48.20, 63.03] | 52.48 [42.57, 62.38] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 51.64 [44.83, 58.46] | 57.43 [47.52, 67.33] |
| MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 52.60 [45.37, 60.09] | 55.45 [45.54, 65.35] |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 55.87 [48.78, 63.04] | 57.43 [47.52, 67.33] |

Changing the process comparison changes the interpretation on DDI. The balanced accuracy difference against the earlier ontology process control was +3.37 points. The matched process control alone differed from that same reference by +3.51 points. With the process settings held fixed, the estimated increment from adding binding was -0.14 [-2.62, +2.28] points. These data do not establish a DDI balanced accuracy gain from binding. The three point estimates obey the same subtraction identity. Each interval comes from its own paired draws.

Differences below subtract the right policy from the left and use percentage points. The intervals are marginal 95% paired bootstrap intervals. The comparison with ontology v2 changes both process weight and unmapped floor, so it cannot isolate either factor.

| Left policy (λ_proc, λ_cf) | Adapter SHA-256 | Right policy (λ_proc, λ_cf) | Adapter SHA-256 | Derm7pt BAcc | DDI BAcc | DDI Mal. Sens. | Fitzpatrick17k Mal. Sens. |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -2.18 [-7.09, +2.75] | +3.37 [+0.79, +6.03] | +4.68 [+0.52, +9.25] | -0.80 [-2.08, +0.46] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -6.41 [-11.67, -1.37] | +3.51 [+1.01, +6.06] | +7.02 [+2.73, +11.54] | +0.47 [-0.65, +1.59] |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | +4.23 [-0.18, +8.72] | -0.14 [-2.62, +2.28] | -2.34 [-6.56, +1.81] | -1.27 [-2.47, -0.07] |

For Derm7pt BAcc, the estimated interaction is +7.26 [+0.46, +14.56] percentage points. The marginal interval excludes zero. The four-cell table and the interaction describe this training seed. Variation across independent training seeds remains unmeasured.

Training configurations and prompts were matched, but the sampled trajectories differed before the first binding update. In a post hoc check of 38,400 MedGemma warmup draw positions, 37,931 shared the same correctness indicator and 36,419 had identical ordered signed observations. These counts describe agreement between training records. They do not measure clinical performance. The appendix also documents configuration differences between the archived Qwen ontology control and the three binding runs.

### B · Four fixed Qwen binding doses

The two axes are prompt-averaged first-mention Visual ΔP on 176 training draws from 11 prompts and Derm7pt balanced accuracy. The frontier describes point estimates only. All four policies share λ_proc 0.25 and unmapped floor 0.25. Final refers to the repeated diagnosis in the sampled training continuation.

| Policy | Adapter SHA-256 | First (pp) | Final (pp) | Derm7pt BAcc (%) | Melanoma recall (%) | On frontier |
| --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +1.5965 | +0.0000 | 61.58 | 67.33 | Yes |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | +12.7752 | +0.0006 | 57.50 | 62.38 | Yes |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | +8.6831 | +0.0006 | 58.90 | 64.36 | Yes |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +22.2052 | +0.0010 | 55.70 | 62.38 | Yes |

### Paired Derm7pt contrasts

Each contrast uses the same 10,000 diagnosis-stratified lesion draws within the panel. Dose identifiers are in thousandths. Marginal 95% intervals condition on one training seed and omit multiplicity adjustment. The detailed report retains all 247 clinical contrasts and 152 policy intervals.

| Backbone | Endpoint | Paired contrast | Signed adapter SHA-256 values | Difference in pp and 95% CI |
| --- | --- | --- | --- | ---: |
| MedGemma-4B | Derm7pt BAcc | joint vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +4.23 [-0.08, +8.73] |
| MedGemma-4B | Derm7pt BAcc | joint vs binding | −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +3.27 [-2.66, +9.29] |
| MedGemma-4B | Derm7pt BAcc | difference of differences | +567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +7.26 [+0.46, +14.56] |
| MedGemma-4B | Derm7pt Melanoma Recall | joint vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.00 [-4.95, +4.95] |
| MedGemma-4B | Derm7pt Melanoma Recall | joint vs binding | −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +1.98 [-1.98, +6.93] |
| MedGemma-4B | Derm7pt Melanoma Recall | difference of differences | +567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -2.97 [-8.91, +1.98] |
| Qwen3.5-9B | Derm7pt BAcc | 015 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -4.08 [-6.94, -1.54] |
| Qwen3.5-9B | Derm7pt BAcc | 025 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -2.68 [-5.58, -0.01] |
| Qwen3.5-9B | Derm7pt BAcc | 045 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -5.88 [-12.07, -0.07] |
| Qwen3.5-9B | Derm7pt BAcc | 025 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | +1.40 [-0.51, +3.52] |
| Qwen3.5-9B | Derm7pt BAcc | 045 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -1.80 [-7.42, +3.54] |
| Qwen3.5-9B | Derm7pt BAcc | 045 minus 025 | −2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -3.20 [-8.79, +2.14] |
| Qwen3.5-9B | Derm7pt Melanoma Recall | 015 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -4.95 [-9.90, -0.99] |
| Qwen3.5-9B | Derm7pt Melanoma Recall | 025 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -2.97 [-6.93, +0.00] |
| Qwen3.5-9B | Derm7pt Melanoma Recall | 045 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -4.95 [-10.89, +0.00] |
| Qwen3.5-9B | Derm7pt Melanoma Recall | 025 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | +1.98 [+0.00, +4.95] |
| Qwen3.5-9B | Derm7pt Melanoma Recall | 045 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.00 [-4.95, +4.95] |
| Qwen3.5-9B | Derm7pt Melanoma Recall | 045 minus 025 | −2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -1.98 [-5.94, +1.98] |

### C-1 · First aligned mention and final answer

The analysis reviewed all 395 Derm7pt lesions. Each row uses the policy’s own original text, conditional on having an eligible intervention and two aligned positions. The effects equal placebo minus cited gold-string probability in percentage points. At fixed training prefixes, switching the cache alone reproduced the same contrasts. Changing sequence length and padding led to small mean and larger individual changes. The detailed report shows the sensitivity checks. Denominators vary by policy. The detailed report includes common-correct subsets, fixed donor texts, absent injections and present erasures.

| Policy (λ_proc, λ_cf) | Adapter SHA-256 | Aligned n | First ΔP pp | Final ΔP pp | First − final pp |
| --- | --- | ---: | ---: | ---: | ---: |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 275 | +1.264 [-0.421, +3.078] | +0.000 [+0.000, +0.000] | +1.264 [-0.421, +3.078] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) | f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 269 | +0.552 [-0.722, +1.807] | -0.000 [-0.000, +0.000] | +0.552 [-0.722, +1.807] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 279 | +8.013 [+5.516, +10.719] | -0.000 [-0.000, -0.000] | +8.013 [+5.516, +10.719] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 276 | +2.518 [+0.942, +4.134] | -0.000 [-0.000, +0.000] | +2.518 [+0.942, +4.134] |
| MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 278 | +8.584 [+5.586, +11.711] | -0.000 [-0.001, -0.000] | +8.584 [+5.587, +11.711] |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 275 | +19.699 [+15.663, +23.702] | -0.000 [-0.000, -0.000] | +19.699 [+15.664, +23.702] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) | fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 268 | +8.202 [+5.798, +10.706] | +0.276 [-0.046, +0.784] | +7.926 [+5.531, +10.455] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 296 | +0.339 [-1.224, +1.978] | -0.000 [-0.001, -0.000] | +0.340 [-1.223, +1.979] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) | 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 283 | +1.762 [-0.570, +4.182] | +0.000 [-0.000, +0.001] | +1.761 [-0.570, +4.182] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 300 | -0.065 [-1.906, +1.722] | -0.000 [-0.001, -0.000] | -0.064 [-1.906, +1.722] |
| Qwen3.5-9B CausalDDx-CFBind-only (0.000, 0.045) | 2648b343b4799f9215e2134a59558f3ddf659e97ffa4038f4a47cc21d037fbc4 | 297 | +0.758 [-1.296, +2.788] | -0.001 [-0.001, -0.000] | +0.758 [-1.295, +2.789] |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 297 | +3.686 [+1.980, +5.523] | -0.000 [-0.001, -0.000] | +3.686 [+1.980, +5.523] |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 301 | +2.175 [+0.342, +4.055] | -0.000 [-0.001, -0.000] | +2.176 [+0.342, +4.055] |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 298 | +3.669 [+1.329, +6.054] | -0.001 [-0.001, -0.000] | +3.670 [+1.330, +6.055] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) | b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 285 | +11.313 [+8.693, +13.975] | -0.001 [-0.002, -0.000] | +11.314 [+8.694, +13.976] |

### C-2 · Autonomous visual flips

We generated once per condition at temperature zero, keeping either the exact observation prefix or only the image and prompt. Each generation stopped at the closing answer tag or 512 tokens. Selective flip is the cited flip rate minus the placebo rate in percentage points. Invalid outputs remain errors and non-flips. Greedy generation used a fixed assignment. The detailed report gives the two rates, invalidity and polarity slices. Probability shifts and regenerated diagnoses measure different outcomes.

| Policy (λ_proc, λ_cf) | Adapter SHA-256 | Eligible n | Obs selective pp | Full selective pp | Original correct n | Obs correct selective pp | Full correct selective pp |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 395 | +2.278 [-0.253, +4.810] | +1.266 [-1.519, +4.051] | 275 | +1.455 [-1.091, +4.000] | +0.727 [-1.818, +3.273] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) | f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 386 | -0.518 [-3.109, +2.073] | +2.591 [-0.259, +5.440] | 269 | +0.743 [-2.230, +3.717] | +2.974 [+0.000, +6.320] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 395 | +8.354 [+5.063, +11.646] | +8.608 [+5.063, +12.152] | 279 | +7.168 [+3.943, +10.753] | +7.885 [+4.659, +11.470] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 395 | +2.532 [+0.253, +4.810] | +2.532 [+0.000, +5.316] | 275 | +1.818 [+0.000, +4.000] | +1.455 [-0.727, +4.000] |
| MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 395 | +9.114 [+6.076, +12.405] | +8.354 [+5.063, +11.899] | 278 | +7.554 [+4.317, +11.151] | +7.194 [+3.957, +10.791] |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 395 | +14.430 [+10.380, +18.734] | +15.443 [+11.139, +19.753] | 275 | +14.545 [+10.182, +18.909] | +15.273 [+10.909, +19.636] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) | fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 395 | +6.329 [+3.291, +9.367] | +8.354 [+5.063, +11.646] | 268 | +5.224 [+1.866, +8.582] | +6.716 [+3.358, +10.448] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 395 | -2.278 [-5.063, +0.506] | +0.506 [-2.785, +3.797] | 296 | -1.014 [-3.041, +1.014] | +0.676 [-2.027, +3.378] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) | 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 377 | +0.796 [-2.387, +3.979] | +1.061 [-2.653, +4.775] | 283 | +0.353 [-2.473, +3.180] | +0.353 [-3.180, +3.887] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 395 | +2.278 [-0.759, +5.316] | +0.759 [-2.532, +3.797] | 300 | +1.667 [-1.333, +5.000] | -0.667 [-4.000, +2.667] |
| Qwen3.5-9B CausalDDx-CFBind-only (0.000, 0.045) | 2648b343b4799f9215e2134a59558f3ddf659e97ffa4038f4a47cc21d037fbc4 | 395 | +0.253 [-3.038, +3.544] | +1.013 [-2.278, +4.304] | 297 | -0.337 [-3.367, +2.694] | +0.673 [-2.357, +3.704] |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 395 | +5.316 [+2.278, +8.354] | +6.835 [+3.291, +10.380] | 297 | +4.040 [+1.684, +6.734] | +4.714 [+1.347, +8.081] |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 395 | +3.038 [+0.000, +6.076] | +5.823 [+2.532, +9.114] | 301 | +1.993 [-0.332, +4.327] | +3.987 [+0.997, +6.977] |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 395 | +5.316 [+1.772, +8.861] | +6.835 [+3.291, +10.380] | 298 | +4.362 [+1.007, +7.718] | +5.369 [+2.013, +8.725] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) | b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 395 | +7.595 [+3.544, +11.646] | +12.658 [+8.354, +17.215] | 285 | +8.772 [+4.561, +12.982] | +13.684 [+9.123, +18.596] |

#### Greedy decoding reliability on one repeated training input

We checked the disagreement by condition after observing variation in the 228-request rehearsal. All 1,368 responses parsed. For Qwen at λ_cf 0.015, paired runs on two devices disagreed on the diagnosis at 29 of 228 corresponding request positions. The two cited conditions also varied within each device. Every count below comes from one repeated training input. These counts cannot estimate a clinical error rate or isolate a hardware effect. The held-out intervals describe lesion sampling with one realized decode per condition. They omit variability across repeated executions.

| Policy (λ_proc, λ_cf) | Adapter SHA-256 | Observation prefix, cited / 57 | Observation prefix, placebo / 57 | Full, cited / 57 | Full, placebo / 57 | Different diagnoses / 228 | Variable within a device / 8 device–condition pairs |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 18 | 0 | 11 | 0 | 29 | 4 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 0 | 0 | 0 | 0 | 0 | 0 |

### C-3 · Checklist errors, active coverage and claim precision

The 15 core policies and five additional references retain their own predictions. Zero-shot rows show the base revision. Invalid findings count as false negatives on positives and false positives on negatives. Free explanations can omit a finding or express conflicting signs. Neither case contributes a correct active slot.

| Policy (λ_proc, λ_cf) | Adapter SHA-256 or base revision | SkinCon TP / FP / FN / TN | Correct positive / 699 | Correct negative / 2,066 | FActScore % | Most common order / 395 | Agreement % |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 57 / 211 / 116 / 6076 | 125 | 818 | 79.83 | 241 | 95.00 |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) | f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 56 / 255 / 117 / 6032 | 64 | 57 | 59.34 | 181 | 69.11 |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 71 / 1385 / 102 / 4902 | 124 | 882 | 84.89 | 219 | 94.18 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 63 / 653 / 110 / 5634 | 133 | 846 | 82.62 | 195 | 95.61 |
| MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 56 / 296 / 117 / 5991 | 74 | 873 | 80.00 | 192 | 93.83 |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 59 / 609 / 114 / 5678 | 103 | 892 | 83.97 | 307 | 96.62 |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) | fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 64 / 360 / 109 / 5927 | 111 | 871 | 82.87 | 279 | 97.05 |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 55 / 161 / 118 / 6126 | 222 | 712 | 78.82 | 127 | 93.59 |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) | 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 79 / 305 / 94 / 5982 | 45 | 55 | 73.57 | 231 | 89.63 |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 48 / 115 / 125 / 6172 | 175 | 777 | 80.47 | 193 | 96.37 |
| Qwen3.5-9B CausalDDx-CFBind-only (0.000, 0.045) | 2648b343b4799f9215e2134a59558f3ddf659e97ffa4038f4a47cc21d037fbc4 | 68 / 229 / 105 / 6058 | 224 | 709 | 78.73 | 256 | 92.83 |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 64 / 181 / 109 / 6106 | 155 | 781 | 78.99 | 162 | 94.94 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 67 / 194 / 106 / 6093 | 184 | 749 | 78.73 | 124 | 94.60 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 69 / 203 / 104 / 6084 | 204 | 735 | 79.24 | 177 | 94.60 |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) | b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 63 / 199 / 110 / 6088 | 183 | 765 | 80.00 | 286 | 95.53 |
| MedGemma Zero-shot | 290cda5eeccbee130f987c4ad74a59ae6f196408 | 145 / 2903 / 28 / 3384 | 0 | 2 | 100.00 | 357 | 0.00 |
| Qwen Zero-shot | c202236235762e1c871ad0ccb60c8ee5ba337b9a | 154 / 2245 / 19 / 4042 | 11 | 143 | 76.73 | 46 | 62.00 |
| MedGemma SFT-Only | 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 63 / 350 / 110 / 5937 | 95 | 847 | 79.66 | 199 | 97.12 |
| Qwen SFT-Only | 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 54 / 122 / 119 / 6165 | 136 | 747 | 74.51 | 120 | 95.78 |
| MedGemma-4B CausalDDx-GRPO-only (original v1, 0.250, 0.000) | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 61 / 550 / 112 / 5737 | 47 | 669 | 88.07 | 295 | 96.92 |

### D · Specialty extension

The original RFMiD, BUSI and PathVQA manifests and 12 controls were reused. The complete table includes 17 archived and three newly evaluated policies. The cross-check matched 7,378 archived statistics and checked 14,322 values across the combined comparison.

### Primary endpoints on the official cohorts

Entries are percentages. The detailed report provides paired intervals and the additional clinical and diagnostic endpoints. Every column retains the same eligibility and grouping as the earlier evaluation. BUSI negative specificity denotes normal recall. PathVQA open questions use token overlap.

| Backbone | Policy (λ_proc, λ_cf) | Adapter SHA-256 or base revision | RFMiD screening BAcc | RFMiD findings Pos F1 | BUSI BAcc | BUSI Mal. Sens. | PathVQA closed BAcc | PathVQA open token F1 |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Zero-shot | c202236235762e1c871ad0ccb60c8ee5ba337b9a | 73.32 | 21.57 | 59.72 | 89.52 | 75.75 | 9.66 |
| Qwen3.5-9B | SFT-Only | 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 83.04 | 28.94 | 45.55 | 94.29 | 62.55 | 2.09 |
| Qwen3.5-9B | Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 82.98 | 25.56 | 52.14 | 89.05 | 62.64 | 2.67 |
| Qwen3.5-9B | Occlusion-GRPO (0.000, 0.000) | 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 84.25 | 23.78 | 51.82 | 90.00 | 62.50 | 2.81 |
| Qwen3.5-9B | CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 83.97 | 27.16 | 51.22 | 91.90 | 63.02 | 2.53 |
| Qwen3.5-9B | CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 83.43 | 23.93 | 54.08 | 89.52 | 62.29 | 2.75 |
| MedGemma-4B | Zero-shot | 290cda5eeccbee130f987c4ad74a59ae6f196408 | 83.06 | 14.51 | 48.68 | 15.24 | 62.88 | 2.55 |
| MedGemma-4B | SFT-Only | 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 83.05 | 8.70 | 35.12 | 8.57 | 67.02 | 1.77 |
| MedGemma-4B | Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 84.12 | 9.94 | 36.80 | 14.29 | 66.52 | 1.81 |
| MedGemma-4B | Occlusion-GRPO (0.000, 0.000) | f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 85.23 | 7.84 | 20.38 | 1.43 | 65.41 | 1.70 |
| MedGemma-4B | CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 83.71 | 9.00 | 33.78 | 4.76 | 67.21 | 1.71 |
| MedGemma-4B | CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 84.94 | 10.01 | 36.30 | 11.43 | 67.44 | 1.70 |
| HuatuoGPT-Vision-7B | External reference | 451ac32400e36cfd07b41b62cbe63e6894895b38 | 78.43 | 11.88 | 34.95 | 1.43 | 66.12 | 5.03 |
| Lingshu-7B | External reference | e7bf49cb87fd3f280f307ad8284ebf9570c841fbb0d25ec0ad4b7d88824c0b56 | 79.24 | 17.91 | 69.28 | 60.48 | 84.74 | 30.32 |
| Qwen3.5-9B | CausalDDx-v1 (0.250, 0.045) | b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 83.21 | 24.31 | 47.98 | 90.00 | 62.89 | 2.56 |
| MedGemma-4B | CausalDDx-v1 (0.250, 0.015) | fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 84.22 | 9.81 | 33.50 | 0.95 | 66.02 | 1.55 |
| MedGemma-4B | CausalDDx-GRPO-only (original v1, 0.250, 0.000) | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 82.80 | 9.10 | 33.93 | 4.76 | 67.35 | 1.77 |
| Qwen3.5-9B | CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 83.26 | 24.87 | 53.16 | 90.48 | 62.24 | 2.60 |
| Qwen3.5-9B | CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 83.53 | 24.38 | 53.18 | 90.48 | 62.52 | 2.57 |
| MedGemma-4B | CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 85.27 | 9.23 | 35.50 | 8.57 | 67.00 | 1.73 |

### Reproducibility

Between 2026-12-25T17:40:32.000Z and 2026-12-26T05:58:55.488Z the seven GPUs averaged 64.04% utilization across 12.307 hours, including handoffs. The training windows averaged 70.31%. The separate device accounting reconciles 88 jobs, attributes clinical tails by device and excludes preemptible keepalive from experiment time.

Ledger SHA-256 02afe9f625e596fcd04f04863d40c75fa1b2ba36945cd9e90200362c0c109283. [Complete tables and verification history](TASK-030_details.md) SHA-256 a0a7e3d5994084bb2f89fb11c34db1ade402cf48fcf5c3c0e84986208f6fc776. No paid calls were made for this study.
