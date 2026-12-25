# TASK-029 · First-diagnosis counterfactual binding and process rewards

## Unified Canonical Scorecard

All four policies use the same structured first-answer convention. Invalid responses count as errors. Clinical results, mapped claim precision (FActScore) and text CoT Flip Rate are percentages. Visual ΔP is the reciprocal fixed-input decoder contrast against Outcome-GRPO in percentage points. A dash denotes an unavailable or inapplicable estimate. The external audit remains closed.

Process denotes CausalDDx-GRPO-only. Binding denotes CausalDDx-CFBind-only. Full denotes CausalDDx. The binding-only cell uses exact outcome and format rewards, with the signed reader retained for pair nomination. Derm7pt malignant sensitivity measures melanoma recall. DDI V–VI is a subset of DDI.

### MedGemma-4B

Rows use (λ_proc, λ_cf) in order (0, 0), (0.25, 0), (0, 0.025), (0.125, 0.025).

| Policy | Derm7pt BAcc | Derm7pt Mal. Sens. | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 55.62 | 52.48 | 61.97 | 53.22 | 54.91 | 37.50 | 76.77 | 66.47 | 44.31 |
| CausalDDx-GRPO-only | 58.05 | 54.46 | 61.20 | 54.97 | 54.19 | 35.42 | 76.67 | 67.60 | 44.31 |
| CausalDDx-CFBind-only | 52.60 | 55.45 | 62.50 | 49.12 | 57.74 | 37.50 | 75.47 | 61.47 | 43.89 |
| CausalDDx | 55.87 | 57.43 | 64.57 | 59.65 | 58.04 | 43.75 | 76.10 | 66.80 | 43.89 |

| Policy | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 54.26 | 91.19 | 59.97 | 93.55 | 62.92 | 92.70 | 25.85 | 96.64 | 83.33 | 99.10 |
| CausalDDx-GRPO-only | 53.53 | 92.64 | 49.82 | 89.84 | 63.30 | 93.12 | 8.72 | 77.97 | 83.87 | 99.46 |
| CausalDDx-CFBind-only | 45.08 | 95.74 | 58.57 | 93.15 | 62.38 | 92.56 | 21.33 | 95.29 | 84.21 | 99.28 |
| CausalDDx | 48.65 | 94.53 | 55.87 | 92.30 | 62.84 | 92.85 | 14.03 | 90.31 | 84.78 | 99.64 |

| Policy | FActScore All | Absent | Present | CoT Flip Rate All | Absent | Present | Visual ΔP All | Absent Injection | Present Erasure | Blind Win Rate | Clinical Score (1–5) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 79.83 | 85.17 | 56.56 | 47.59 | 55.79 | 7.46 | — | — | — | — | — |
| CausalDDx-GRPO-only | 84.89 | 88.82 | 64.58 | 35.70 | 36.08 | 14.29 | -1.92 | -1.83 | -0.27 | — | — |
| CausalDDx-CFBind-only | — | — | — | — | — | — | — | — | — | — | — |
| CausalDDx | 83.97 | 87.19 | 63.58 | 35.19 | 35.38 | 20.00 | 1.97 | 2.17 | -0.27 | — | — |

### Qwen3.5-9B

Rows use (λ_proc, λ_cf) in order (0, 0), (0.25, 0), (0, 0.045), (0.25, 0.045).

| Policy | Derm7pt BAcc | Derm7pt Mal. Sens. | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 57.20 | 60.40 | 64.85 | 71.35 | 59.04 | 58.33 | 77.67 | 70.20 | 43.33 |
| CausalDDx-GRPO-only | 61.58 | 67.33 | 64.13 | 74.85 | 61.01 | 66.67 | 78.87 | 74.53 | 43.19 |
| CausalDDx-CFBind-only | 61.06 | 55.45 | 64.62 | 71.93 | 58.73 | 58.33 | 77.93 | 71.47 | 43.19 |
| CausalDDx | 55.70 | 62.38 | 65.17 | 67.25 | 60.83 | 56.25 | 77.50 | 68.93 | 43.61 |

| Policy | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 61.98 | 89.21 | 62.85 | 94.42 | 65.59 | 93.58 | 28.28 | 97.44 | 86.02 | 99.64 |
| CausalDDx-GRPO-only | 58.00 | 93.90 | 64.52 | 95.30 | 67.13 | 94.50 | 28.57 | 98.17 | 86.02 | 99.64 |
| CausalDDx-CFBind-only | 61.22 | 89.06 | 61.59 | 93.76 | 64.63 | 93.04 | 28.94 | 96.36 | 88.42 | 99.64 |
| CausalDDx | 59.97 | 91.00 | 62.33 | 94.02 | 65.13 | 93.26 | 31.01 | 96.77 | 88.42 | 99.64 |

| Policy | FActScore All | Absent | Present | CoT Flip Rate All | Absent | Present | Visual ΔP All | Absent Injection | Present Erasure | Blind Win Rate | Clinical Score (1–5) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outcome-GRPO | 78.82 | 82.50 | 68.94 | 17.97 | 22.02 | 12.99 | — | — | — | — | — |
| CausalDDx-GRPO-only | 80.47 | 81.45 | 76.42 | 49.87 | 63.64 | 13.76 | -1.28 | -1.56 | -0.73 | — | — |
| CausalDDx-CFBind-only | — | — | — | — | — | — | — | — | — | — | — |
| CausalDDx | 79.24 | 81.13 | 73.12 | 29.87 | 40.08 | 10.87 | -0.98 | 2.90 | -6.55 | — | — |

The last clinical contrast equals (full − binding) − (process − outcome). Qwen uses process weight 0.25 in both process-enabled cells. MedGemma uses 0.25 without binding and 0.125 with binding. Its four-policy contrast combines the change in process weight with any interaction. The process intervention also changes clinical shaping, repeat credit and gating. Differences describe these registered training recipes at seed 2027.

Brackets show marginal 95% percentile intervals from 10,000 paired cluster resamples at seed 2027. All four clinical cells share each draw. The unit is the lesion, image content group, study or question as appropriate. Derm7pt diagnosis preserves the class counts. Intervals condition on the fitted policies and omit training-seed uncertainty and multiplicity correction.

Visual comparisons use jointly eligible, jointly correct diagnoses on the same 395 Derm7pt cases. Both source signs must agree for a polarity slice. Mixed signs remain in All. The eligible subsets can differ between comparisons. The registered checkpoints and schedules were fixed before these runs. Earlier benchmark results were available to the controller. No checkpoint, policy or threshold is chosen from these results.

### C1 and C2

Pending sealed inference.

[Paired intervals, full signature panels, training checks and receipt hashes](TASK-029_details.md)

### What changes in each comparison

| Backbone | Policy | λ proc | Unmapped | FN cost | Gate | Damping | Repeat reward | λ cf | First active update |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma-4B | Outcome-GRPO | 0.0 | — | 0 | off | 0 | off | 0.0 | — |
| MedGemma-4B | CausalDDx-GRPO-only | 0.25 | 0.25 | 0.5 | mean | 0.25 | -0.5 | 0.0 | — |
| MedGemma-4B | CausalDDx-CFBind-only | 0.0 | 1.0 | 0.0 | off | 0.0 | off | 0.025 | 151 |
| MedGemma-4B | CausalDDx | 0.125 | 1.0 | 0.5 | mean | 0.25 | -0.5 | 0.025 | 151 |
| Qwen3.5-9B | Outcome-GRPO | 0.0 | — | 0 | off | 0 | off | 0.0 | — |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0.25 | 0.25 | 0.5 | mean | 0.25 | -0.5 | 0.0 | — |
| Qwen3.5-9B | CausalDDx-CFBind-only | 0.0 | 0.25 | 0.0 | off | 0.0 | off | 0.045 | 201 |
| Qwen3.5-9B | CausalDDx | 0.25 | 0.25 | 0.5 | mean | 0.25 | -0.5 | 0.045 | 201 |

The unmapped weight is the information weight used when the reader has no in-domain prior. It can affect which finding is selected. A mean gate uses the unweighted mean. CausalDDx-CFBind-only still excludes repeats during pair nomination. Its outcome and format advantages have no repeat penalty. Both binding policies score the first aligned diagnosis or a direct binary answer. The flip reward coefficient is zero throughout.

The process comparison changes a bundle of local rewards, risk adjustments and gating. MedGemma also changes the unmapped weight from 0.25 to 1 and the process coefficient from 0.25 to 0.125 across its process-enabled rows. We interpret the MedGemma results as four configurations. The Qwen interaction concerns the prescribed bundles at seed 2027. Neither comparison identifies the effect of the local step advantage alone.

## Engineering log and audit appendix

## Register the two CausalDDx-CFBind-only policies · 2026-12-25T10:01:21Z

The controller fixed both configurations before these runs. We preserve the 56,351-row training corpus, 19,200 ordered prompts, groups of eight, 600 updates, seed 2027, learning rate 0.000005 and KL coefficient 0.02. The reward is exact correctness plus 0.1 for format compliance. The finding reader nominates counterfactual pairs. Process bonuses, repeat penalties in the reward, risk shaping, the faithfulness gate and the flip bonus are disabled.

MedGemma starts binding at update 151 with weight 0.025. Qwen starts at update 201 with weight 0.045. The first aligned diagnostic mention is the target. Unaligned diagnoses and binary findings use direct answers. The live intact penalty has weight 0.50 and cap 2.0. The contrast uses margin 0.30, Smooth-L1 transition 0.25 and cap 1.0. Only the placebo target is detached. Derm1M contributes no counterfactual pairs.

Both policies are evaluated against Outcome-GRPO, CausalDDx-GRPO-only and CausalDDx on the registered panels. All four clinical predictions share each of 10,000 cluster draws. MedGemma changes the process weight between its two process-enabled cells. Its difference of differences includes this dose change. We reuse the 14 sealed C1 and C2 reference policies and generate only the two new policies. Earlier benchmark results were available to the controller. No adapter, checkpoint, threshold or dose selection is performed here.

## Verify sampled diagnosis spans and both training transitions · 2026-12-25T10:01:54Z

The registered seed-2027 schedule preserves all prompt positions across the two backbones. The 54 editor directions at both polarities yielded 108 eligible probes in the three in-domain sources and zero of 108 in Derm1M per policy. The direct and observation answer encoders reproduced the reference token spans on both tokenizers across 225,404 checks on the 56,351 training rows. These encoder checks cover legacy paths. We audited sampled diagnosis spans separately. [Details](TASK-029_details.md).

## Start mg4_ddx_cfbind_only_g025 · 2026-12-25T10:02:18Z

The 70-hour guard registered mg4_ddx_cfbind_only_g025 at 2026-12-25T10:02:14.809868+00:00 with registered training source 6e9c87a894f8f9031ec15badc5e4a9ceac8e9aaf. The launch revision is 6e9c87a894f8f9031ec15badc5e4a9ceac8e9aaf. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.0, flip coefficient 0.0 and a binding coefficient of zero through 150, then 0.025 from 151 through 600. The intact NLL weight inside binding is 0.50. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d. [Details](TASK-029_details.md).

## mg4_ddx_cfbind_only_g025 step=3 elapsed=0.075h · 2026-12-25T10:07:41Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.17%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,589 tokens. Mean update time was 19.31 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING. [Details](TASK-029_details.md).

## mg4_ddx_cfbind_only_g025 step=103 elapsed=0.550h · 2026-12-25T10:36:19Z

Verified 103 optimizer updates and 26,368 sampled responses. Mean training accuracy was 75.39%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,595,818 tokens. Mean update time was 17.15 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-029_details.md).

## mg4_ddx_cfbind_only_g025 step=150 elapsed=0.771h · 2026-12-25T10:49:31Z

Verified 150 optimizer updates and 38,400 sampled responses. Mean training accuracy was 76.22%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,321,363 tokens. Mean update time was 17.04 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-029_details.md).

## mg4_ddx_cfbind_only_g025 step=151 elapsed=0.776h · 2026-12-25T10:50:21Z

Verified 151 optimizer updates and 38,656 sampled responses. Mean training accuracy was 76.24%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,337,409 tokens. Mean update time was 17.05 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-029_details.md).

## Verify the first active CausalDDx-CFBind-only optimizer update for MedGemma-4B · 2026-12-25T10:51:41Z

We checked the first update that used binding against the two adjacent ZeRO-2 checkpoints. The new update included 123 assigned pairs. On MedGemma-4B, 59,590,147 of 59,604,992 FP32 master values changed. The relative L2 discrepancy between the observed change and an independent double-precision AdamW calculation was 0.04096%. [Details](TASK-029_details.md).

## mg4_ddx_cfbind_only_g025 step=200 elapsed=1.007h · 2026-12-25T11:03:41Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.59%, with 2 invalid traces and 0 at the token limit. The ranks generated 3,089,797 tokens. Mean update time was 17.00 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING. [Details](TASK-029_details.md).

## mg4_ddx_cfbind_only_g025 step=301 elapsed=1.485h · 2026-12-25T11:32:22Z

Verified 301 optimizer updates and 77,056 sampled responses. Mean training accuracy was 77.39%, with 6 invalid traces and 0 at the token limit. The ranks generated 4,646,751 tokens. Mean update time was 17.00 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-029_details.md).

## Check the stored second moments around MedGemma-4B step 208 · 2026-12-25T11:33:38Z

For MedGemma-4B CausalDDx-CFBind-only, the largest logged global gradient norm in updates 201 through 301 was 6.4653 at step 208. There were 1 updates above one. The sampled KL at the peak was 0.0090257. The separate policy ratio clip fraction was 0.041065%. [Details](TASK-029_details.md).

## mg4_ddx_cfbind_only_g025 step=400 elapsed=1.952h · 2026-12-25T12:00:28Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 78.06%, with 7 invalid traces and 0 at the token limit. The ranks generated 6,150,575 tokens. Mean update time was 16.98 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-029_details.md).

## Verify the first-mention and fallback counts for mg4_ddx_cfbind_only_g025 at 400 · 2026-12-25T12:01:10Z

Across the first 400 optimizer updates of mg4_ddx_cfbind_only_g025, 6,117 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 22,029 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0645298 nats. The strict 2-nat ceiling was exceeded on 18/6117 (0.29%). Both terms exceeded their caps on 6/6117 (0.10%). Derm1M contributed 93,333 aligned claims with unit global weight and zero visual pairs. [Details](TASK-029_details.md).

## mg4_ddx_cfbind_only_g025 step=501 elapsed=2.428h · 2026-12-25T12:29:01Z

Verified 501 optimizer updates and 128,256 sampled responses. Mean training accuracy was 78.50%, with 7 invalid traces and 0 at the token limit. The ranks generated 7,684,603 tokens. Mean update time was 16.98 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING. [Details](TASK-029_details.md).

## Lock the screened development comparison and paired view checks · 2026-12-25T12:40:06Z

The supplementary development comparison fixes both CausalDDx-CFBind-only adapters at step 600. We reuse the screened validation fold and the first responses of Outcome-GRPO, CausalDDx-GRPO-only (ontology reward) and CausalDDx. All checkpoints and training settings were fixed before this check. No result affects policy selection or the clinical leaderboard. [Details](TASK-029_details.md).

## Fix the training intervention pairs and development text contexts · 2026-12-25T12:48:26Z

The supplementary diagnostic asks whether the four endpoints differ when the input text is identical. It reuses three archived policies. The only new inference is on the two step-600 CausalDDx-CFBind-only adapters. The contexts belong to the earlier study. We fixed the comparisons before reading either new endpoint's clinical predictions. No configuration or checkpoint depends on these results. [Details](TASK-029_details.md).

## mg4_ddx_cfbind_only_g025 step=600 elapsed=2.898h · 2026-12-25T12:57:14Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.93%, with 9 invalid traces and 0 at the token limit. The ranks generated 9,189,735 tokens. Mean update time was 16.99 seconds. Highest policy allocation was 32.65 GiB. Status COMPLETED. [Details](TASK-029_details.md).

## Start mg4_ddx_cfbind_only_g025 clinical evaluation · 2026-12-25T12:57:51Z

Seven physical GPUs are processing eight logical evaluation shards for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-029_details.md).

## Bind the fixed MedGemma-4B endpoint to the screened development prompts · 2026-12-25T12:58:17Z

Two CPU checks linked the step-600 MedGemma-4B CausalDDx-CFBind-only adapter to the original development questions and the three registered view permutations. No responses or targets enter this binding. Its SHA-256 is ca896f62175556273797c57ac806cd22933a534c3fd0528b4ace96f252b236db. The archived controls need no further inference. [Details](TASK-029_details.md).

## Verify the first-mention and fallback counts for mg4_ddx_cfbind_only_g025 at 600 · 2026-12-25T12:58:40Z

Across the first 600 optimizer updates of mg4_ddx_cfbind_only_g025, 11,485 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 39,590 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0400806 nats. The strict 2-nat ceiling was exceeded on 20/11485 (0.17%). Both terms exceeded their caps on 7/11485 (0.06%). Derm1M contributed 137,947 aligned claims with unit global weight and zero visual pairs. [Details](TASK-029_details.md).

## Check the fixed training and development inputs for MedGemma-4B · 2026-12-25T12:59:39Z

Both CPU passes confirm the step-600 MedGemma-4B CausalDDx-CFBind-only adapter matches the one bound for screened development. The archived training and validation controls have matching step-600 weights, with their original cases and prompts intact. Binding 67b6423398950359dae9b4c5dad2f7a22e5a079014c12fb4d2780fae783b6b65. [Details](TASK-029_details.md).

## Predefine a multiplicity check for the 266 clinical contrasts · 2026-12-25T13:05:07Z

Before either new clinical scorecard was available, we fixed a secondary check on all 266 registered clinical contrasts. The original 95% paired percentile intervals remain the primary estimates. The additional analysis uses the same four registered policies, first answers, endpoints and case draws. It does not choose a policy or a checkpoint. [Details](TASK-029_details.md).

## Verify first answers for MedGemma-4B CausalDDx-CFBind-only · 2026-12-25T13:26:01Z

MedGemma-4B with CausalDDx-CFBind-only-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,439 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-029_details.md).

## Start q9_ddx_cfbind_only_g045 · 2026-12-25T13:26:31Z

The 70-hour guard registered q9_ddx_cfbind_only_g045 at 2026-12-25T13:26:27.193274+00:00 with registered training source 6e9c87a894f8f9031ec15badc5e4a9ceac8e9aaf. The launch revision is 6e9c87a894f8f9031ec15badc5e4a9ceac8e9aaf. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.0, flip coefficient 0.0 and a binding coefficient of zero through 200, then 0.045 from 201 through 600. The intact NLL weight inside binding is 0.50. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f. [Details](TASK-029_details.md).

## Pair clinical outcomes for MedGemma CausalDDx-CFBind-only · 2026-12-25T13:26:57Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 5cce0218a4ba7d845d7dfcb0bc724f16a4a716485412bc6a68a6ef49ae48e2c7. [Details](TASK-029_details.md).

## q9_ddx_cfbind_only_g045 step=3 elapsed=0.079h · 2026-12-25T13:31:52Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 80.99%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,431 tokens. Mean update time was 21.08 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING. [Details](TASK-029_details.md).

## q9_ddx_cfbind_only_g045 step=102 elapsed=0.554h · 2026-12-25T14:00:28Z

Verified 102 optimizer updates and 26,112 sampled responses. Mean training accuracy was 79.78%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,544,952 tokens. Mean update time was 17.37 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-029_details.md).

## q9_ddx_cfbind_only_g045 step=200 elapsed=1.017h · 2026-12-25T14:28:17Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 81.28%, with 2 invalid traces and 0 at the token limit. The ranks generated 3,015,088 tokens. Mean update time was 17.19 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-029_details.md).

## q9_ddx_cfbind_only_g045 step=201 elapsed=1.022h · 2026-12-25T14:28:54Z

Verified 201 optimizer updates and 51,456 sampled responses. Mean training accuracy was 81.28%, with 2 invalid traces and 0 at the token limit. The ranks generated 3,029,925 tokens. Mean update time was 17.18 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-029_details.md).

## Verify the first active CausalDDx-CFBind-only optimizer update for Qwen3.5-9B · 2026-12-25T14:29:51Z

We checked the first update that used binding against the two adjacent ZeRO-2 checkpoints. The new update included 119 assigned pairs. On Qwen3.5-9B, 58,184,099 of 58,195,968 FP32 master values changed. The relative L2 discrepancy between the observed change and an independent double-precision AdamW calculation was 0.0359%. [Details](TASK-029_details.md).

## q9_ddx_cfbind_only_g045 step=301 elapsed=1.497h · 2026-12-25T14:57:06Z

Verified 301 optimizer updates and 77,056 sampled responses. Mean training accuracy was 81.76%, with 4 invalid traces and 0 at the token limit. The ranks generated 4,536,248 tokens. Mean update time was 17.15 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING. [Details](TASK-029_details.md).

## q9_ddx_cfbind_only_g045 step=400 elapsed=1.965h · 2026-12-25T15:25:13Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 82.40%, with 5 invalid traces and 0 at the token limit. The ranks generated 6,032,644 tokens. Mean update time was 17.11 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING. [Details](TASK-029_details.md).

## Verify the first-mention and fallback counts for q9_ddx_cfbind_only_g045 at 400 · 2026-12-25T15:25:59Z

Across the first 400 optimizer updates of q9_ddx_cfbind_only_g045, 5,899 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 18,151 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0217557 nats. The strict 2-nat ceiling was exceeded on 3/5899 (0.05%). Both terms exceeded their caps on 3/5899 (0.05%). Derm1M contributed 86,490 aligned claims with unit global weight and zero visual pairs. [Details](TASK-029_details.md).

## Check the stored second moments around Qwen3.5-9B step 363 · 2026-12-25T15:26:27Z

For Qwen3.5-9B CausalDDx-CFBind-only, the largest logged global gradient norm in updates 302 through 400 was 1.09809 at step 363. There were 1 updates above one. The sampled KL at the peak was 0.0033152. The separate policy ratio clip fraction was 0%. [Details](TASK-029_details.md).

## q9_ddx_cfbind_only_g045 step=501 elapsed=2.442h · 2026-12-25T15:53:50Z

Verified 501 optimizer updates and 128,256 sampled responses. Mean training accuracy was 82.79%, with 5 invalid traces and 0 at the token limit. The ranks generated 7,550,783 tokens. Mean update time was 17.08 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING. [Details](TASK-029_details.md).

## Queue the matched process control, fixed Qwen doses and held-out checks · 2026-12-25T16:00:02Z

FEEDBACK-039 leaves the active run, its clinical evaluation and all TASK-029 mechanism and signature checks in place. TASK-030 is queued for execution after their verification. The only preparation during the current run is isolated implementation and CPU validation. We will preserve the controller’s dashboard edits. [Details](TASK-029_details.md).

## q9_ddx_cfbind_only_g045 step=600 elapsed=2.907h · 2026-12-25T16:21:44Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 83.15%, with 5 invalid traces and 0 at the token limit. The ranks generated 9,035,703 tokens. Mean update time was 17.05 seconds. Highest policy allocation was 42.60 GiB. Status COMPLETED. [Details](TASK-029_details.md).

## Start q9_ddx_cfbind_only_g045 clinical evaluation · 2026-12-25T16:22:20Z

Seven physical GPUs are processing eight logical evaluation shards for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes. [Details](TASK-029_details.md).

## Verify the first-mention and fallback counts for q9_ddx_cfbind_only_g045 at 600 · 2026-12-25T16:23:11Z

Across the first 600 optimizer updates of q9_ddx_cfbind_only_g045, 11,903 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 36,477 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0142793 nats. The strict 2-nat ceiling was exceeded on 6/11903 (0.05%). Both terms exceeded their caps on 5/11903 (0.04%). Derm1M contributed 129,036 aligned claims with unit global weight and zero visual pairs. [Details](TASK-029_details.md).

## Bind the fixed Qwen3.5-9B endpoint to the screened development prompts · 2026-12-25T16:23:34Z

Two CPU checks linked the step-600 Qwen3.5-9B CausalDDx-CFBind-only adapter to the original development questions and the three registered view permutations. No responses or targets enter this binding. Its SHA-256 is 3673dd8cf43f3bf48d2e29a4625c46e50bf8b58837926b253a8a685fd3544261. The archived controls need no further inference. [Details](TASK-029_details.md).

## Distinguish citation selection from diagnostic span fallback · 2026-12-25T16:23:50Z

The reader selects the cited finding even when the process coefficient is zero. A calibrated score above zero can influence this selection. No observation earned a positive process reward, and no generated answer was attenuated by a faithfulness gate. We report nonpositive citation candidates and direct diagnostic fallbacks separately. The scores describe training coverage and provide no ground truth about a claim. [Details](TASK-029_details.md).

## How closely do the sampled training responses match? · 2026-12-25T16:23:57Z

All eight runs used the same ordered 19,200 prompt occurrences with eight responses each. Within each backbone, the initial supervised adapter, sampling temperature, seed and prompt order matched. This checks the inputs. Repeated sampling can yield different token sequences before the first binding update. The training logs cannot identify the source of a given discrepancy. [Details](TASK-029_details.md).

## Check selected diagnosis citations against the seven training annotations · 2026-12-25T16:24:23Z

We reconstructed the single selected finding in each bound Derm7pt diagnosis response. We checked the repeat flag, priority for a score above zero, information weight, score tie and seeded tie break before consulting seven explicit training annotations per lesion. A positive reader score and an assertion that a finding is present have different meanings. A score can be positive for an assertion of absence. A nonpositive selected score means that no nonduplicate candidate scored above zero. [Details](TASK-029_details.md).

## Check the fixed training and development inputs for Qwen3.5-9B · 2026-12-25T16:24:45Z

Both CPU passes confirm the step-600 Qwen3.5-9B CausalDDx-CFBind-only adapter matches the one bound for screened development. The archived training and validation controls have matching step-600 weights, with their original cases and prompts intact. Binding a195e9c0b09cb9d42616cb26f5a1663c66c789a1876d68cd22dc83e01a00c187. [Details](TASK-029_details.md).

## Seal development responses before joining targets · 2026-12-25T16:41:09Z

We verified 12,674 first structured responses across 52 shards on the two fixed endpoints. Each generated 1,840 original answers and 4,497 answers with a within-case image change. All twelve workers completed under the guard. Two CPU passes verified the prompt hashes, the original token counts and the archived controls. Response seal 3570bf0905cd05643221ad26aed3baeb45a510e36ee3264b8f63a9fa3bfc2024. [Details](TASK-029_details.md).

## Compare screened development answers and changes under paired view perturbations · 2026-12-25T16:42:18Z

The two fixed CausalDDx-CFBind-only endpoints answered the screened development questions. We recomputed all three archived controls and verified 252 estimates and paired differences across both backbones. The maximum absolute discrepancy between the two CPU implementations was 1.1e-16. The development comparisons have no role in model or checkpoint selection. [Details](TASK-029_details.md).

## Verify fixed training traces and validation likelihood coverage · 2026-12-25T16:46:06Z

Two CPU passes verified the identity and coverage of 317 training traces and 6,998 validation option scores across the twelve workers. The three earlier arms were reused with no further inference. The seal dc4e72b5b2ceeb8b15860fda8ee6588237f20e12109ce3f200162f1d9d15f257 precedes joining validation targets. [Details](TASK-029_details.md).

## Check option order and output precision on fixed validation inputs · 2026-12-25T16:46:34Z

This exploratory numerical audit uses the step-600 CausalDDx-CFBind-only adapters and the fixed validation inputs. We did not use target labels or alter scores, weights or predictions. Each of the 181 Derm7pt questions occurs in all three text conditions. The 573 direct questions also include 301 SkinCon and 91 IU-Xray. Do not pool the conditions as distinct cases. [Details](TASK-029_details.md).

## Verify first answers for Qwen3.5-9B CausalDDx-CFBind-only · 2026-12-25T16:47:39Z

Qwen3.5-9B with CausalDDx-CFBind-only-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 953 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation. [Details](TASK-029_details.md).

## Compare matched training interventions and validation likelihoods at fixed text prefixes · 2026-12-25T16:48:05Z

The fixed-input comparison covers 317 historical training traces in total and 573 screened development cases per backbone. The three controls reuse earlier scores. Two CPU implementations agreed on 490 development estimates and intervals across both backbones, with a maximum absolute discrepancy of 7.1e-15 across the comparisons. The results are exploratory and excluded from endpoint selection. [Details](TASK-029_details.md).

## Pair clinical outcomes for Qwen CausalDDx-CFBind-only · 2026-12-25T16:48:42Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 f7a8719b23469c4a88c1b5fd303610d5d62964aba9a9a0873ade08930ef780c9. [Details](TASK-029_details.md).

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-25T16:49:15Z

Compare CausalDDx-CFBind-only with Outcome-GRPO, CausalDDx-GRPO-only and CausalDDx within each backbone. Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. The three reference measurements per backbone retain their original file hashes. We retain the same 395 cases for both backbones. There is no model selection. [Details](TASK-029_details.md).

## Bind eight policies to the first structured diagnosis responses · 2026-12-25T16:50:12Z

The four policies share identical questions within each family. The frozen extraction covers 3,160 case traces. Each reference mapping agrees with the historical assignment. [Details](TASK-029_details.md).

## Verify training utilization for 2 matched runs · 2026-12-25T16:50:50Z

We isolated 2 training windows on seven devices. Logged wall-clock throughput ranged from 15.01 to 15.04 sampled responses per second across these runs. Clinical and signature inference, compilation before the first update, and preemptible checks outside training are excluded from these windows. [Details](TASK-029_details.md).

## Audit seven GPU timelines through clinical inference · 2026-12-25T16:50:59Z

Across seven GPUs from 2026-12-25T10:01:21.000Z through the end of clinical inference at 2026-12-25T16:47:15.723Z, the wall-time weighted utilization was 68.46%. The two completed training windows averaged 71.14%. The overall figure includes keepalive periods and time outside the identified jobs. [Details](TASK-029_details.md).
