# TASK-029 · Engineering and statistical details

## Register the two CausalDDx-CFBind-only policies · 2026-12-25T10:01:21Z

The controller fixed both configurations before these runs. We preserve the 56,351-row training corpus, 19,200 ordered prompts, groups of eight, 600 updates, seed 2027, learning rate 0.000005 and KL coefficient 0.02. The reward is exact correctness plus 0.1 for format compliance. The finding reader nominates counterfactual pairs. Process bonuses, repeat penalties in the reward, risk shaping, the faithfulness gate and the flip bonus are disabled.

MedGemma starts binding at update 151 with weight 0.025. Qwen starts at update 201 with weight 0.045. The first aligned diagnostic mention is the target. Unaligned diagnoses and binary findings use direct answers. The live intact penalty has weight 0.50 and cap 2.0. The contrast uses margin 0.30, Smooth-L1 transition 0.25 and cap 1.0. Only the placebo target is detached. Derm1M contributes no counterfactual pairs.

Both policies are evaluated against Outcome-GRPO, CausalDDx-GRPO-only and CausalDDx on the registered panels. All four clinical predictions share each of 10,000 cluster draws. MedGemma changes the process weight between its two process-enabled cells. Its difference of differences includes this dose change. We reuse the 14 sealed C1 and C2 reference policies and generate only the two new policies. Earlier benchmark results were available to the controller. No adapter, checkpoint, threshold or dose selection is performed here.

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

| Backbone | Policy | Run ID | Training history SHA-256 | Terminal state or planned settings SHA-256 |
| --- | --- | --- | ---: | ---: |
| mg4 | Outcome-GRPO | mg4_outcome_acl_v2 | a414a0d99fa78198b4c75db86b2fe395be31f4f0da859c7dd4c80f9cfb6b8bc5 | 5aacb5784c44a8fcf445fe3928c50cb71c3aa66cce3bf0c72d2a9b900ee3f7fb |
| mg4 | CausalDDx-GRPO-only | mg4_sonly_ont_v2 | d670a90e6d2cbfd1168fec64f3d8c5d56e7b67540e43a88a9d350a651a756c1d | 4e1f122326c3b59f6373212a42a1db847d58fb9c4e5144739c3a83250dd62488 |
| mg4 | CausalDDx-CFBind-only | mg4_ddx_cfbind_only_g025 | pending | 6a6154a0675cbd98fe25000b1e401dbf64e4438bb4f3e394a67bd8375fcfd912 |
| mg4 | CausalDDx | mg4_ddx_anchor_p125_g025 | cca96521745262b00c9ab5c540a6e4d0760732b9f303bf1b16669de82cfe907e | 66b242c7fa38122967fa9a0ca41b7dff933f80257a13531b0a1c90cc649016d3 |
| q9 | Outcome-GRPO | q9_outcome_acl_v2 | 34f9a4b9ee1c5c99edd3ab552ad109bcd15218aa494d59ae8c879fcb5a037cca | 7560da6801198c5fc18782803ce13c6aa6ac999bd16ecbf8cb1aa59996824007 |
| q9 | CausalDDx-GRPO-only | q9_sonly_ont_v2 | d49184976103004ff376b11f7c9bb8cbca4578a29cde3fed30d20ae219c93d73 | 14076a9b8907f210054f456981435e73c2a5025c4aa4c6ab1262d1470da6dffd |
| q9 | CausalDDx-CFBind-only | q9_ddx_cfbind_only_g045 | pending | fbe473154a1414c57fddd8bb0087348bffe30c9ef76d5906c3beac6a6935c77e |
| q9 | CausalDDx | q9_ddx_anchor_p250_g045 | 452ef726c224d90b4c9ee92e4333e7f956a8c11c8b83d92918e526957e4c505d | 397c354532774b45f8046d75c0ba4bf5e8833a820689a910a762a1b0f794b123 |

The preregistered matrix has digest 3bc9119bba90cfbd8804606206dd2eabfd4633b1f340e01073daf3adade2fb2b. The binding-only settings must match the terminal states at closure. The other six cells come from sealed 600-update histories. Each of the six has the same ordered prompt digest 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. The historical outcome runs included development monitoring. All new training uses only the training stream.

| Run ID | Warmup | Process | Binding | Reader SHA-256 |
| --- | --- | ---: | ---: | ---: |
| mg4_ddx_cfbind_only_g025 | 150 | 0 | 0.025 | b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d |
| q9_ddx_cfbind_only_g045 | 200 | 0 | 0.045 | 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f |

Training revision 6e9c87a894f8f9031ec15badc5e4a9ceac8e9aaf. Previous inference seal b3b6baa0ccde6e583e5709ee16ff8ff024fd0fd09a0b62695c2f32a6cf94376b. Task f6b98d96fdb9fa96a35341ddea4cebb569276c209d3cb72ceee08fbb074dc6d1. Controller release 84fff69222feb462b0e4d8fb3ba4d8bd23a05695f5e22f23104726e5ea15cd17.

## Verify sampled diagnosis spans and both training transitions · 2026-12-25T10:01:54Z

The registered seed-2027 schedule preserves all prompt positions across the two backbones. The 54 editor directions at both polarities yielded 108 eligible probes in the three in-domain sources and zero of 108 in Derm1M per policy. The direct and observation answer encoders reproduced the reference token spans on both tokenizers across 225,404 checks on the 56,351 training rows. These encoder checks cover legacy paths. We audited sampled diagnosis spans separately.

We replayed archived TASK-025 training responses from saved queues at 3, 200 and 400. The sampled-label implementation used a decode-only tokenizer wrapper on every aligned first-mention path. An independent exhaustive search checked both boundaries against the decoded string. Per-token gradients under synthetic score offsets were zero off the label. We report response counts with multiplicity. Eligibility here requires a correct diagnosis and parsed evidence, before placebo assignment.

| Archived training source | Responses | Diagnosis | Correct with evidence | Aligned | Fallback | Max gradient error | Span SHA-256 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_hybrid_g025 | 768 | 96 | 68 | 68 | 0 | 3.47e-18 | 7d4c5412a52f1580877b58eaf3b35268ade8689f7aa021c8660d6d9dd8715332 |
| q9_v2_direct_g045 | 768 | 96 | 81 | 81 | 0 | 0 | 50759b6ad2ef322869fc684141aef2593ccdaa300cd8fa96fa2d91c6df747c7f |

Four CPU ranks replayed the actual assignment, loss, collation, advantage and receipt paths with fixed image features and a scalar decoder. The same step-200 training queues appeared on both sides of each warmup transition. No changes to the sampled advantages occurred during the live score pass. The check includes unequal workloads, accumulation, zero-weight padding and response multiplicity. The analytic and automatic derivatives also agreed on 4,106 scalars including both cap boundaries. Maximum discrepancies for loss, intact, cited and placebo were [0.0, 0.0, 0.0, 0.0]. Only the placebo target was detached. These measurements test implementation. They cannot estimate clinical or faithfulness benefits.

| Policy | Responses | Last warmup | First active | Pairs at 4 | Last warmup pairs | First active pairs | Pairs at 401 | DDx span | Fallback | Binary direct | Padded passes | Max gradient error |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_cfbind_only_g025 | 1024 | 150 | 151 | 0 | 0 | 103 | 109 | 45 | 0 | 167 | 15 | 5.37e-10 |
| q9_ddx_cfbind_only_g045 | 1024 | 200 | 201 | 0 | 0 | 118 | 113 | 56 | 0 | 175 | 20 | 1.46e-09 |

The 0.30 hinge margin and Smooth-L1 term with transition 0.25 share a 1.00 cap. The extra intact NLL uses a 2.00 cap and coefficient 0.50. Each microbatch contains at most two triplets. We will audit strict exceedance of both caps by scoring route and polarity. Each run pauses at sampled KL above 50, more than 150 malformed responses through step 200, or more than 150 since binding began. The last warmup and first active updates have full additional snapshots. The two runs share the same clinical scoring protocol.

The reader nominates cited and placebo findings. Only the exact outcome and format rewards enter the GRPO advantage. We verified the per-token advantage, including repeated claims, against outcome-only normalization. The joint analysis uses the same 10,000 cluster draws for all four policies. C1 and C2 reuse 672 sealed files and add 96 new files for the two binding-only policies.

Design aaaee5ceaa488c08c48a3c70514794de07463441736ba5b694f6ec6f276d9238. Span replay 1aede5e7fec7aa03cc8c63ed0ca90e358d7412afa6bb2d518cad73d7540eac2a. Distributed replay f0952b5f3efc98d6e2c0d6e9f49d23e60b22a0a9bd1ace0a6055c44235e71a8a. Historical verifier 443e98979a9c8bddb95a5b5df2ba4b64731c3512f4d0054a154710e33a32dfb2. Revision 6e9c87a894f8f9031ec15badc5e4a9ceac8e9aaf. Inference 8f79dc2c4659db147f6a59544b23afb5cabec5f0273a6fa3e497d2380cc17238. Analysis 7b74b20b19578e5d68364a28aedd4700cc2c44324280a5b0eae69c2bc8130cf7. Four-cell analysis 2045e4b2a5482122ba3678d7a85bc578dd97d18efee67a178a06f76e08b57f9e. Reciprocal interventions 4d32c519c3d83210a3ed748a5e62abdd4ffbb44d93a4a8b81dcb8a6ea56a79a8.

| Policy | Warmup | First active | Process weight | Binding weight | Unmapped | Reader | Cache |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_cfbind_only_g025 | 150 | 151 | 0.0 | 0.025 | 1.0 | b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d | a4f4c6e92d4cd85249c4e7d20df69829cc3ccb4220b3db102dfc6ee90f52b604 |
| q9_ddx_cfbind_only_g045 | 200 | 201 | 0.0 | 0.045 | 0.25 | 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f | f76a9d65ed16e63b353f1d8cbac839c42d7e40b87f0d0c9b3a1cf3b014e91f4f |

| Cohort | Passed | Expected skips | Log SHA-256 |
| --- | ---: | ---: | ---: |
| derm7pt_acl_v1 | 2213 | 0 | d3f376c3c96dd25c6493ffe9d9e2b74086772935af008083b836dcd67f7a87ba |
| derm7pt_v1 | 2212 | 1 | ba3fea352a811a3ad4e9967810f57387b20937ffe7e8f309dbcb1ce62582a4d7 |
| train_filtered_v1 | 2212 | 1 | 39ab0c4330ca9d96ddf25d92929e7daab2fd0aab7184c5c13b22b23323ac47d3 |
| original | 2212 | 1 | 6b26ef2153d3591d3331a7ce1e7a13357e113069cf8c46cf14e949c3a7d74744 |

## Start mg4_ddx_cfbind_only_g025 · 2026-12-25T10:02:18Z

The 70-hour guard registered mg4_ddx_cfbind_only_g025 at 2026-12-25T10:02:14.809868+00:00 with registered training source 6e9c87a894f8f9031ec15badc5e4a9ceac8e9aaf. The launch revision is 6e9c87a894f8f9031ec15badc5e4a9ceac8e9aaf. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.0, flip coefficient 0.0 and a binding coefficient of zero through 150, then 0.025 from 151 through 600. The intact NLL weight inside binding is 0.50. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d.

## mg4_ddx_cfbind_only_g025 step=3 elapsed=0.075h · 2026-12-25T10:07:41Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.17%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,589 tokens. Mean update time was 19.31 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 410826d55b8099f64d01ba18b8c077f1c60bb786c93b1abaa57ad007b466b5d6. Snapshot 8ef9b4ec3aa51de399fe371ff0ffe6aa1352013c4474c7cc4013ee85d971d3f6 across 17 files. Audit a396e91e7bf459745d6a1d987ca8fb4cadfd4480c0bdf7b8640b12c3ef57856d. Signed rank receipts 15fdbf7fe52b7c1c5961a8f332969c2e06f67c02a6a1ead6bf07c4a09fdfe09b.

The independent receipt calculation verified 1,292 directed observations, 2 repeated observations, 0 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 first-mention pairs, 0 diagnostic fallbacks and 0 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 5.38047e-05. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 3 was 0.000. The first 3 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## mg4_ddx_cfbind_only_g025 step=103 elapsed=0.550h · 2026-12-25T10:36:19Z

Verified 103 optimizer updates and 26,368 sampled responses. Mean training accuracy was 75.39%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,595,818 tokens. Mean update time was 17.15 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 2224380e3302e1ce1e397632a225c0e6fe9df0ef9396de55372688d23aa2e437. Adapter bffb10f891d749af99699f2b1aa572207ba2fac0b011c3ba761de78cceffa07c. Snapshot 557d498a727a3cb3094345b1909c48d0e211341cf0174ae86ce6088f10fba590 across 17 files. Audit a522afeeba5a1cae872b67041a36423744f924ad3c3f5d54daf89c7eb1ee2ef5. Signed rank receipts ccad7ea6775299acc270d57cbb1e92197343de12f8a51239e2d72f8681bd997d.

The independent receipt calculation verified 44,377 directed observations, 20 repeated observations, 0 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 first-mention pairs, 0 diagnostic fallbacks and 0 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.00352063. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 103 was 0.000. The first 103 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## mg4_ddx_cfbind_only_g025 step=150 elapsed=0.771h · 2026-12-25T10:49:31Z

Verified 150 optimizer updates and 38,400 sampled responses. Mean training accuracy was 76.22%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,321,363 tokens. Mean update time was 17.04 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 55e301318b4cebdcca2fbc092ec6722a75fe4f429a57c1a06744d5c14cdea9bb. Adapter 5e192dd80ae13f9baeb987c7fa9686d374403d4e9e6e2523afb98ce2ae6c7562. Snapshot 2c6aa4e449e904483f04d833f4553723e06e6008fb31966113a59c28895a437a across 17 files. Audit 1c8f5ac08c09343360fc3cd755b44f8f173501a656cb0e5c4f81f6647a28e3d4. Signed rank receipts 69184430a0c10f9453bcc71197e5d2d672fc097da3b753c1445ef3f003f4c990.

The independent receipt calculation verified 64,506 directed observations, 33 repeated observations, 0 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 first-mention pairs, 0 diagnostic fallbacks and 0 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.00689785. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 150 was 0.000. The first 150 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## mg4_ddx_cfbind_only_g025 step=151 elapsed=0.776h · 2026-12-25T10:50:21Z

Verified 151 optimizer updates and 38,656 sampled responses. Mean training accuracy was 76.24%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,337,409 tokens. Mean update time was 17.05 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order e517aafc48d9412518e59895f5ecb671919f673e7d9c97c5984fc7024bb3d97c. Adapter 93ab5c1cb60d27275c2d984c71b83aa0ee0fc86bf5ef2e5348aa9f98cc5998e2. Snapshot 38e31310d66913982511ab649fdaafe8c0c7e82608c358685732d4c1bb36855b across 17 files. Audit 275b2d620e43bed4915d95fce5795b960238e3da593d22c9455def2724271837. Signed rank receipts ad4c27b1a6e977e743581b3b381177e185affb0891863c9ff849e49c99db8e2c.

The independent receipt calculation verified 64,962 directed observations, 33 repeated observations, 0 attenuated responses and 123 cited and placebo comparisons. Positive unscaled contrasts occurred on 92 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.001582, mean placebo minus cited log probability 0.006629, active fraction 0.005115, and mean squared placebo drift 0.000050. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 32 first-mention pairs, 0 diagnostic fallbacks and 91 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.00689785. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 151 was 0.025. The first 150 updates had zero interventions. The active phase has 1 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_cfbind_only_g025 | 1 | 0.025 | 0.012113 | 0.012113 | 0.232761 | 0.238818 | 0.007588 | 0.000 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 150 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 32.40053 |
| 151 | 0.025 | 123 | 0.01211 | 0.23882 | 0.00759 | 32.40053 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 62 |
| SkinCon | 45 |
| IU-Xray | 16 |

## Verify the first active CausalDDx-CFBind-only optimizer update for MedGemma-4B · 2026-12-25T10:51:41Z

We checked the first update that used binding against the two adjacent ZeRO-2 checkpoints. The new update included 123 assigned pairs. On MedGemma-4B, 59,590,147 of 59,604,992 FP32 master values changed. The relative L2 discrepancy between the observed change and an independent double-precision AdamW calculation was 0.04096%.

We recovered the combined gradient from the change in first moments on all four ranks, using decay 0.90. Its norm was 0.12606574 compared with 0.12606573 from the logged norm and clipping rule. The second moment recurrence with decay 0.95 had a relative L1 discrepancy of 2.32e-08. These checks cover the combined GRPO and binding update. They cannot isolate a binding gradient or establish a clinical benefit.

The 13 synthetic AdamW checks passed. The same CPU arithmetic reproduced both previously recorded CausalDDx updates. Two passes agreed for the current policy. Arithmetic revision 55ed94774e39c3adc7c92adccb15a8b1ce60c3d2. Program set 7f5205505d197ea47e3f191ad507dab567eefd31efe7f769c1a6a3cb948f82dc. Training prefix ef78ceb661495f6057b324fd8a17794ee5890c82d99d46fcf8ff0cc896a60261. Checkpoint pair 9f6c54fc86bdff9909ed40bda2d5163a6fae50209ce44ed9c9da18d69d836470.

## mg4_ddx_cfbind_only_g025 step=200 elapsed=1.007h · 2026-12-25T11:03:41Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.59%, with 2 invalid traces and 0 at the token limit. The ranks generated 3,089,797 tokens. Mean update time was 17.00 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 7a9810e610f9b11585334fd825da89bbdc50889184ba2552f190ae9c2f2f756e. Snapshot 9342e8e2ae54db2c87f206e4c4aa7a7ae94c1a5f8c2404955893530b3a0a6189 across 17 files. Audit 3469b3137697b81b660cc5d85786c6d1500393861c03fc23798ad1ad3ec71153. Signed rank receipts 48abcdf0ea2d9a72ceea4fc9eb788dd14bd6da594e58ab15f1d378e72109aac5.

The independent receipt calculation verified 85,813 directed observations, 47 repeated observations, 0 attenuated responses and 5,479 cited and placebo comparisons. Positive unscaled contrasts occurred on 3,932 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.067601, mean placebo minus cited log probability 0.392275, active fraction 0.194040, and mean squared placebo drift 0.044266. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 1,078 first-mention pairs, 0 diagnostic fallbacks and 4,401 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.00689785. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 200 was 0.025. The first 150 updates had zero interventions. The active phase has 50 updates and 1 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_cfbind_only_g025 | 50 | 0.025 | 0.049141 | 0.045588 | 0.247610 | 0.270403 | 0.177065 | 0.323 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 150 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 32.40053 |
| 151 | 0.025 | 123 | 0.01211 | 0.23882 | 0.00759 | 32.40053 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 2439 |
| SkinCon | 2267 |
| IU-Xray | 773 |

## mg4_ddx_cfbind_only_g025 step=301 elapsed=1.485h · 2026-12-25T11:32:22Z

Verified 301 optimizer updates and 77,056 sampled responses. Mean training accuracy was 77.39%, with 6 invalid traces and 0 at the token limit. The ranks generated 4,646,751 tokens. Mean update time was 17.00 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 1fa3092f38fb5d1e6096f393016d27181a6b863157dc8ed96ba0e1201e092df6. Adapter 41eb51b91bd6b8e0a0ddd38355b8422fd049ed37a0ba4ad5cb4857bd615476d6. Snapshot caafb19307badef1dbab631c868354b385f8be64aeefc0d94205c0e4332ab8dd across 17 files. Audit fb0eceeeb60b0642ad04f4d1013e51893b6500a38e65160899c1bc0b3bc8cb71. Signed rank receipts 87ebc60cdc2fe8cde6502dda05897ba5990907967010961912085e9ca50842d6.

The independent receipt calculation verified 128,949 directed observations, 62 repeated observations, 0 attenuated responses and 16,859 cited and placebo comparisons. Positive unscaled contrasts occurred on 11,618 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.131072, mean placebo minus cited log probability 1.096500, active fraction 0.375792, and mean squared placebo drift 0.144926. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 3,499 first-mention pairs, 0 diagnostic fallbacks and 13,360 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0127193. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 301 was 0.025. The first 150 updates had zero interventions. The active phase has 151 updates and 5 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_cfbind_only_g025 | 151 | 0.025 | 0.043845 | 0.039878 | 0.241337 | 0.261276 | 0.288891 | 0.330 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 150 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 32.40053 |
| 151 | 0.025 | 123 | 0.01211 | 0.23882 | 0.00759 | 32.40053 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 7585 |
| SkinCon | 6902 |
| IU-Xray | 2372 |

## Check the stored second moments around MedGemma-4B step 208 · 2026-12-25T11:33:38Z

For MedGemma-4B CausalDDx-CFBind-only, the largest logged global gradient norm in updates 201 through 301 was 6.4653 at step 208. There were 1 updates above one. The sampled KL at the peak was 0.0090257. The separate policy ratio clip fraction was 0.041065%.

We summed the uncorrected AdamW second moments over four signed ZeRO-2 partitions at steps 200 and 301. The sum at 301 was 0.0361525505. Starting from the earlier snapshot, decay 0.95 and the configured norm clipping rule predicted 0.0361525513, a relative discrepancy of 2.01e-08. Substituting the unscaled peak while keeping the remaining logged norms and clipping fixed would give 0.0534477725. The preceding window from 151 to 200 had no norm above one and reproduced the stored sum with relative error 5.14e-09.

Holding the other logged updates to the configured clipping rule, the peak contribution implies an input norm of 0.999999 with tolerance range 0.999572 to 1.000425. This is a numerical check with a relative tolerance of 1e-5 on the second moment sum. Using only nonnegative contributions after the first snapshot gives a weaker upper bound of 9.2194. That bound alone does not exclude the raw peak. The stronger check relies on the other logged norms. These aggregate checks cannot recover individual parameter directions or determine the cause of the peak.

Both CPU passes matched. The synthetic tests covered 17 known windows. Training prefix 83fb779c4fac2f89edb7f6ee750b2a01a66607e0e1d2c80c38eadf98e3fa413e. Arithmetic 7c6e527c562dd637ca83ecedfae57b4f1b918c6c45a019a19c4ea7c1ee0e3100. Audit 2d53adb748ef7eb1a4fa371134380a437c6774f952bec0d9cc2e535f4e8e601b.

## mg4_ddx_cfbind_only_g025 step=400 elapsed=1.952h · 2026-12-25T12:00:28Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 78.06%, with 7 invalid traces and 0 at the token limit. The ranks generated 6,150,575 tokens. Mean update time was 16.98 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter fb012b997614a67d41abaa08a84d4ef9aec6946bdc53e278efbf93c75c0e8ba4. Snapshot 1bd383c2099087c4e806175b4e54b187bde1a1602e8bc40e42b345e7fc203a7b across 17 files. Audit b0c7f2312cd80502b668396af03a12f07a934da2d3a62a3e0db856b37292fe28. Signed rank receipts ebd8703b808c778102eeaa939f11e29ab95458d9f3e1a3292a8650c47dd3a199.

The independent receipt calculation verified 170,131 directed observations, 80 repeated observations, 0 attenuated responses and 28,146 cited and placebo comparisons. Positive unscaled contrasts occurred on 18,793 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.159075, mean placebo minus cited log probability 1.588451, active fraction 0.461755, and mean squared placebo drift 0.230131. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 6,117 first-mention pairs, 0 diagnostic fallbacks and 22,029 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0127193. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 400 was 0.025. The first 150 updates had zero interventions. The active phase has 250 updates and 6 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_cfbind_only_g025 | 250 | 0.025 | 0.035821 | 0.032441 | 0.238300 | 0.254520 | 0.368210 | 0.290 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 150 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 32.40053 |
| 151 | 0.025 | 123 | 0.01211 | 0.23882 | 0.00759 | 32.40053 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 12786 |
| SkinCon | 11436 |
| IU-Xray | 3924 |

## Verify the first-mention and fallback counts for mg4_ddx_cfbind_only_g025 at 400 · 2026-12-25T12:01:10Z

Across the first 400 optimizer updates of mg4_ddx_cfbind_only_g025, 6,117 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 22,029 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0645298 nats. The strict 2-nat ceiling was exceeded on 18/6117 (0.29%). Both terms exceeded their caps on 6/6117 (0.10%). Derm1M contributed 93,333 aligned claims with unit global weight and zero visual pairs.

Rows weight each selected response equally, including repeated draws of the same question. The second column counts distinct training question IDs. The effective hinge counts positive hinge terms with a contrast objective at or below its cap. The zero column counts triples whose three score partials are all zero, including cases with a closed hinge and equal placebo and intact scores when the intact term is clipped. It does not measure the model parameter gradient. Saturation means all three label probabilities are at least 0.999. The margin is placebo minus cited log probability. The last column is mean squared placebo minus intact log probability. Early and late refer to active updates through 400 and after 400. Direction rows describe the chosen citation relative to the editor vocabulary.

| Training group | Questions | Pairs | NLL | Intact > 2 | Contrast > 1 | Both | Zero | Effective hinge | Saturated | Margin | MSE |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All eligible pairs | 3164 | 28146 | 0.0342637 | 77/28146 (0.27%) | 454/28146 (1.61%) | 31/28146 (0.11%) | 31/28146 (0.11%) | 20495/28146 (72.82%) | 11615/28146 (41.27%) | 2.54777 | 0.366265 |
| First diagnosis | 308 | 6117 | 0.0645298 | 18/6117 (0.29%) | 132/6117 (2.16%) | 6/6117 (0.10%) | 6/6117 (0.10%) | 5548/6117 (90.70%) | 1527/6117 (24.96%) | 0.150508 | 0.0650293 |
| Diagnosis fallback | 0 | 0 | — | — | — | — | — | — | — | — | — |
| Binary direct | 2856 | 22029 | 0.0258594 | 59/22029 (0.27%) | 322/22029 (1.46%) | 25/22029 (0.11%) | 25/22029 (0.11%) | 14947/22029 (67.85%) | 10088/22029 (45.79%) | 3.21345 | 0.449911 |
| Derm7pt · disease | 308 | 6117 | 0.0645298 | 18/6117 (0.29%) | 132/6117 (2.16%) | 6/6117 (0.10%) | 6/6117 (0.10%) | 5548/6117 (90.70%) | 1527/6117 (24.96%) | 0.150508 | 0.0650293 |
| Derm7pt · finding | 901 | 6669 | 0.0550557 | 38/6669 (0.57%) | 82/6669 (1.23%) | 12/6669 (0.18%) | 12/6669 (0.18%) | 5834/6669 (87.48%) | 3510/6669 (52.63%) | 0.729189 | 0.0266447 |
| IU-Xray · finding | 493 | 3924 | 0.00466744 | 4/3924 (0.10%) | 21/3924 (0.54%) | 2/3924 (0.05%) | 2/3924 (0.05%) | 566/3924 (14.42%) | 429/3924 (10.93%) | 12.8132 | 0.705111 |
| SkinCon · finding | 1462 | 11436 | 0.0161049 | 17/11436 (0.15%) | 219/11436 (1.92%) | 11/11436 (0.10%) | 11/11436 (0.10%) | 8547/11436 (74.74%) | 6149/11436 (53.77%) | 1.36824 | 0.609177 |
| First diagnosis · absent | 280 | 4751 | 0.0643715 | 15/4751 (0.32%) | 94/4751 (1.98%) | 6/4751 (0.13%) | 6/4751 (0.13%) | 4256/4751 (89.58%) | 1178/4751 (24.79%) | 0.194885 | 0.0693177 |
| First diagnosis · early | 308 | 6117 | 0.0645298 | 18/6117 (0.29%) | 132/6117 (2.16%) | 6/6117 (0.10%) | 6/6117 (0.10%) | 5548/6117 (90.70%) | 1527/6117 (24.96%) | 0.150508 | 0.0650293 |
| First diagnosis · present | 143 | 1366 | 0.0650805 | 3/1366 (0.22%) | 38/1366 (2.78%) | 0/1366 (0.00%) | 0/1366 (0.00%) | 1292/1366 (94.58%) | 349/1366 (25.55%) | -0.00383424 | 0.0501139 |
| direction · local | 3121 | 27743 | 0.0346871 | 77/27743 (0.28%) | 452/27743 (1.63%) | 31/27743 (0.11%) | 31/27743 (0.11%) | 20094/27743 (72.43%) | 11256/27743 (40.57%) | 2.58482 | 0.371506 |
| direction · other_projected | 52 | 57 | 0.035954 | 0/57 (0.00%) | 1/57 (1.75%) | 0/57 (0.00%) | 0/57 (0.00%) | 56/57 (98.25%) | 15/57 (26.32%) | -0.00444843 | 0.0218815 |
| direction · other_trained | 2 | 2 | 0.00678281 | 0/2 (0.00%) | 0/2 (0.00%) | 0/2 (0.00%) | 0/2 (0.00%) | 2/2 (100.00%) | 1/2 (50.00%) | 0.0464838 | 2.79048e-07 |
| direction · prevalence_only | 43 | 344 | 4.60202e-07 | 0/344 (0.00%) | 1/344 (0.29%) | 0/344 (0.00%) | 0/344 (0.00%) | 343/344 (99.71%) | 343/344 (99.71%) | -0.0028339 | 0.00275836 |
| Binary direct · absent | 2146 | 16786 | 0.0194561 | 40/16786 (0.24%) | 214/16786 (1.27%) | 18/16786 (0.11%) | 18/16786 (0.11%) | 10521/16786 (62.68%) | 7038/16786 (41.93%) | 3.93134 | 0.483818 |
| Binary direct · early | 2856 | 22029 | 0.0258594 | 59/22029 (0.27%) | 322/22029 (1.46%) | 25/22029 (0.11%) | 25/22029 (0.11%) | 14947/22029 (67.85%) | 10088/22029 (45.79%) | 3.21345 | 0.449911 |
| Binary direct · present | 710 | 5243 | 0.0463604 | 19/5243 (0.36%) | 108/5243 (2.06%) | 7/5243 (0.13%) | 7/5243 (0.13%) | 4426/5243 (84.42%) | 3050/5243 (58.17%) | 0.91502 | 0.341355 |

The pre-binding updates contain no pairs. The two CPU passes verified rank digests, route totals and the original update statistics. The diagnostic is conditional on sampled correct responses with an assigned placebo. No aggregate estimates performance on unselected responses. Training snapshot audit b0c7f2312cd80502b668396af03a12f07a934da2d3a62a3e0db856b37292fe28. Rank receipts ebd8703b808c778102eeaa939f11e29ab95458d9f3e1a3292a8650c47dd3a199. Diagnostic 33576de32461684accedfafe38b8f326af43b858caccffadebb3b6018f4e6bc4. Program bd80782dde1a18796de2a135ef4cdddda64c3e81f3921f18013822e519867882.

## mg4_ddx_cfbind_only_g025 step=501 elapsed=2.428h · 2026-12-25T12:29:01Z

Verified 501 optimizer updates and 128,256 sampled responses. Mean training accuracy was 78.50%, with 7 invalid traces and 0 at the token limit. The ranks generated 7,684,603 tokens. Mean update time was 16.98 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 0b1feddfcb70e90810ef575b730d97249339685fd4bf1036afd2148cf60fc347. Adapter c80931eacbeb04875df70090986e2dbb776b2ab96924aa89a39322643c8c18e0. Snapshot dcc588806115d9350534eec79736f047aaaa0b168e4741abd9df976647687bca across 17 files. Audit adbf1547bf3fae73c18d07750ce5248a786792b07ac69b335aeb2573f5b81efb. Signed rank receipts 60dfcfbe0cdab9810deba0a4f0ee523b30618bfe76f3e556c23d60e2780da575.

The independent receipt calculation verified 212,021 directed observations, 104 repeated observations, 0 attenuated responses and 39,612 cited and placebo comparisons. Positive unscaled contrasts occurred on 26,960 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.173971, mean placebo minus cited log probability 1.882950, active fraction 0.508063, and mean squared placebo drift 0.292754. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 8,786 first-mention pairs, 0 diagnostic fallbacks and 30,826 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0160148. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 501 was 0.025. The first 150 updates had zero interventions. The active phase has 351 updates and 6 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_cfbind_only_g025 | 351 | 0.025 | 0.032515 | 0.029729 | 0.233453 | 0.248318 | 0.417863 | 0.265 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 150 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 32.40053 |
| 151 | 0.025 | 123 | 0.01211 | 0.23882 | 0.00759 | 32.40053 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 18096 |
| SkinCon | 15992 |
| IU-Xray | 5524 |

## Lock the screened development comparison and paired view checks · 2026-12-25T12:40:06Z

The supplementary development comparison fixes both CausalDDx-CFBind-only adapters at step 600. We reuse the screened validation fold and the first responses of Outcome-GRPO, CausalDDx-GRPO-only (ontology reward) and CausalDDx. All checkpoints and training settings were fixed before this check. No result affects policy selection or the clinical leaderboard.

Each backbone answers the original 1,840 prompts on 573 cases, comprising 181 Derm7pt diagnoses, 1,267 checklist items, 301 SkinCon questions and 91 IU-Xray questions. The eight original shard orders and batch sizes stay fixed. We compare each new policy with the three archived controls. Invalid first answers count as errors. We use 10,000 paired stratified case bootstrap draws at seed 2027, clustering the seven checklist items by lesion. Marginal 95% intervals do not adjust for multiplicity.

For the 1,499 questions with distinct paired views, we reverse the two images, repeat the first image twice or repeat the second twice. The question and image count stay fixed. Each change uses the same case and the same new adapter. We track the number of answer changes and transitions in each direction of correctness. Repetition changes the input distribution. The checks describe order and view sensitivity within one policy and cannot identify a training effect. No external cases are added.

Only the six released devices may run these checks while logical shard 7 retains its card. The work has a separate time limit and resumable batch files. The study reads no clinical outcomes. The label-free projection, six archived response sets and their first-answer statistics passed replay. Training and production code remain at 6e9c87a894f8f9031ec15badc5e4a9ceac8e9aaf. Supplement 7b1b1482a9b950aa878a4dd56c1cb65c4ebd8414. Plan 54760e9fef8b21eaaa7721634d2b1765c48eff7677763a8b4c3a45bb86fe010d.

## Fix the training intervention pairs and development text contexts · 2026-12-25T12:48:26Z

The supplementary diagnostic asks whether the four endpoints differ when the input text is identical. It reuses three archived policies. The only new inference is on the two step-600 CausalDDx-CFBind-only adapters. The contexts belong to the earlier study. We fixed the comparisons before reading either new endpoint's clinical predictions. No configuration or checkpoint depends on these results.

For training we replay exactly 141 MedGemma-4B traces from 10 prompts and 176 Qwen3.5-9B traces from 11 prompts. Earlier policies supplied these selected correct traces. Each comparison holds the image, feature interventions, cited finding, matched placebo and text tokens fixed across endpoints. We use both the first diagnosis and the final sampled answer. We average within question before averaging across questions and report leave-one-question-out ranges. This small conditional training check carries no population inference.

For validation we score all answer options on the 573 screened cases with intact images. On all 181 Derm7pt cases we also hold the text before the first diagnosis fixed using the two archived donors, Outcome-GRPO and CausalDDx-GRPO-only. We report the equal-weight average of donor-specific scores. The text is re-encoded from the archived generation. A score at that fixed prefix does not measure the frequency of producing the prefix. We use the same 10,000 stratified paired draws, seed 2027. No label is joined to new validation responses before the seal.

These read-only comparisons may run after the view checks on six released cards, with a deadline ahead of clinical completion. The archive reader uses the TASK-027 schema while the active endpoint guard checks TASK-029. The production branch remains unchanged. Revision 5b80a48e3e489275508684b19318d4b814c22f9b. Plan d34c49e16d9d5dbc51bf0978b97e5187b3013d5bc41db880c8f2bd329c23d39d.

## mg4_ddx_cfbind_only_g025 step=600 elapsed=2.898h · 2026-12-25T12:57:14Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.93%, with 9 invalid traces and 0 at the token limit. The ranks generated 9,189,735 tokens. Mean update time was 16.99 seconds. Highest policy allocation was 32.65 GiB. Status COMPLETED.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4. Snapshot 09a876537772a97f38e39a7a6eddf502839c9d7415f38e93998f2bf35af08359 across 13 files. Audit 3266ed3808d82c4c32a84e5f0e979bc619bdc82241f7409acef52131a5114282. Signed rank receipts 2d0d136678752346ab2c15f77532f081ca40e8c1adf3a5db0127b515876f13ef.

The independent receipt calculation verified 253,144 directed observations, 128 repeated observations, 0 attenuated responses and 51,075 cited and placebo comparisons. Positive unscaled contrasts occurred on 35,207 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.183364, mean placebo minus cited log probability 1.951724, active fraction 0.537677, and mean squared placebo drift 0.279075. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 11,485 first-mention pairs, 0 diagnostic fallbacks and 39,590 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0160148. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 600 was 0.025. The first 150 updates had zero interventions. The active phase has 450 updates and 8 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_cfbind_only_g025 | 450 | 0.025 | 0.030836 | 0.028024 | 0.230473 | 0.244485 | 0.372100 | 0.236 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 150 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 32.40053 |
| 151 | 0.025 | 123 | 0.01211 | 0.23882 | 0.00759 | 32.40053 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 23443 |
| SkinCon | 20564 |
| IU-Xray | 7068 |

## Start mg4_ddx_cfbind_only_g025 clinical evaluation · 2026-12-25T12:57:51Z

Seven physical GPUs are processing eight logical evaluation shards for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_mg4_ddx_cfbind_only_g025. Adapter SHA-256 is caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4.

## Bind the fixed MedGemma-4B endpoint to the screened development prompts · 2026-12-25T12:58:17Z

Two CPU checks linked the step-600 MedGemma-4B CausalDDx-CFBind-only adapter to the original development questions and the three registered view permutations. No responses or targets enter this binding. Its SHA-256 is ca896f62175556273797c57ac806cd22933a534c3fd0528b4ace96f252b236db. The archived controls need no further inference.

## Verify the first-mention and fallback counts for mg4_ddx_cfbind_only_g025 at 600 · 2026-12-25T12:58:40Z

Across the first 600 optimizer updates of mg4_ddx_cfbind_only_g025, 11,485 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 39,590 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0400806 nats. The strict 2-nat ceiling was exceeded on 20/11485 (0.17%). Both terms exceeded their caps on 7/11485 (0.06%). Derm1M contributed 137,947 aligned claims with unit global weight and zero visual pairs.

Rows weight each selected response equally, including repeated draws of the same question. The second column counts distinct training question IDs. The effective hinge counts positive hinge terms with a contrast objective at or below its cap. The zero column counts triples whose three score partials are all zero, including cases with a closed hinge and equal placebo and intact scores when the intact term is clipped. It does not measure the model parameter gradient. Saturation means all three label probabilities are at least 0.999. The margin is placebo minus cited log probability. The last column is mean squared placebo minus intact log probability. Early and late refer to active updates through 400 and after 400. Direction rows describe the chosen citation relative to the editor vocabulary.

| Training group | Questions | Pairs | NLL | Intact > 2 | Contrast > 1 | Both | Zero | Effective hinge | Saturated | Margin | MSE |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All eligible pairs | 5175 | 51075 | 0.0294513 | 113/51075 (0.22%) | 761/51075 (1.49%) | 40/51075 (0.08%) | 40/51075 (0.08%) | 36156/51075 (70.79%) | 21484/51075 (42.06%) | 2.59794 | 0.376071 |
| First diagnosis | 311 | 11485 | 0.0400806 | 20/11485 (0.17%) | 227/11485 (1.98%) | 7/11485 (0.06%) | 7/11485 (0.06%) | 10215/11485 (88.94%) | 4620/11485 (40.23%) | 0.292 | 0.131273 |
| Diagnosis fallback | 0 | 0 | — | — | — | — | — | — | — | — | — |
| Binary direct | 4864 | 39590 | 0.0263678 | 93/39590 (0.23%) | 534/39590 (1.35%) | 33/39590 (0.08%) | 33/39590 (0.08%) | 25941/39590 (65.52%) | 16864/39590 (42.60%) | 3.26689 | 0.447086 |
| Derm7pt · disease | 311 | 11485 | 0.0400806 | 20/11485 (0.17%) | 227/11485 (1.98%) | 7/11485 (0.06%) | 7/11485 (0.06%) | 10215/11485 (88.94%) | 4620/11485 (40.23%) | 0.292 | 0.131273 |
| Derm7pt · finding | 1578 | 11958 | 0.0543778 | 66/11958 (0.55%) | 110/11958 (0.92%) | 17/11958 (0.14%) | 17/11958 (0.14%) | 10126/11958 (84.68%) | 5915/11958 (49.46%) | 0.900184 | 0.03305 |
| IU-Xray · finding | 660 | 7068 | 0.00445078 | 5/7068 (0.07%) | 52/7068 (0.74%) | 3/7068 (0.04%) | 3/7068 (0.04%) | 915/7068 (12.95%) | 673/7068 (9.52%) | 12.8119 | 0.933418 |
| SkinCon · finding | 2626 | 20564 | 0.017613 | 22/20564 (0.11%) | 372/20564 (1.81%) | 13/20564 (0.06%) | 13/20564 (0.06%) | 14900/20564 (72.46%) | 10276/20564 (49.97%) | 1.36244 | 0.520693 |
| First diagnosis · absent | 289 | 9043 | 0.0394733 | 17/9043 (0.19%) | 166/9043 (1.84%) | 7/9043 (0.08%) | 7/9043 (0.08%) | 7905/9043 (87.42%) | 3568/9043 (39.46%) | 0.370683 | 0.14769 |
| First diagnosis · early | 308 | 6117 | 0.0645298 | 18/6117 (0.29%) | 132/6117 (2.16%) | 6/6117 (0.10%) | 6/6117 (0.10%) | 5548/6117 (90.70%) | 1527/6117 (24.96%) | 0.150508 | 0.0650293 |
| First diagnosis · late | 299 | 5368 | 0.01222 | 2/5368 (0.04%) | 95/5368 (1.77%) | 1/5368 (0.02%) | 1/5368 (0.02%) | 4667/5368 (86.94%) | 3093/5368 (57.62%) | 0.453233 | 0.206761 |
| First diagnosis · present | 165 | 2442 | 0.0423294 | 3/2442 (0.12%) | 61/2442 (2.50%) | 0/2442 (0.00%) | 0/2442 (0.00%) | 2310/2442 (94.59%) | 1052/2442 (43.08%) | 0.000626463 | 0.070482 |
| direction · local | 5121 | 50444 | 0.0297783 | 113/50444 (0.22%) | 759/50444 (1.50%) | 40/50444 (0.08%) | 40/50444 (0.08%) | 35531/50444 (70.44%) | 20911/50444 (41.45%) | 2.63028 | 0.380731 |
| direction · other_projected | 74 | 92 | 0.02258 | 0/92 (0.00%) | 1/92 (1.09%) | 0/92 (0.00%) | 0/92 (0.00%) | 87/92 (94.57%) | 39/92 (42.39%) | 0.0966627 | 0.0135616 |
| direction · other_trained | 3 | 3 | 0.00452223 | 0/3 (0.00%) | 0/3 (0.00%) | 0/3 (0.00%) | 0/3 (0.00%) | 3/3 (100.00%) | 2/3 (66.67%) | 0.0310083 | 1.86032e-07 |
| direction · prevalence_only | 54 | 536 | 3.02693e-07 | 0/536 (0.00%) | 1/536 (0.19%) | 0/536 (0.00%) | 0/536 (0.00%) | 535/536 (99.81%) | 532/536 (99.25%) | -0.00188518 | 0.00177118 |
| Binary direct · absent | 3642 | 30292 | 0.0196522 | 60/30292 (0.20%) | 356/30292 (1.18%) | 22/30292 (0.07%) | 22/30292 (0.07%) | 18231/30292 (60.18%) | 11742/30292 (38.76%) | 4.0033 | 0.424477 |
| Binary direct · early | 2856 | 22029 | 0.0258594 | 59/22029 (0.27%) | 322/22029 (1.46%) | 25/22029 (0.11%) | 25/22029 (0.11%) | 14947/22029 (67.85%) | 10088/22029 (45.79%) | 3.21345 | 0.449911 |
| Binary direct · late | 2244 | 17561 | 0.0270055 | 34/17561 (0.19%) | 212/17561 (1.21%) | 8/17561 (0.05%) | 8/17561 (0.05%) | 10994/17561 (62.60%) | 6776/17561 (38.59%) | 3.33393 | 0.443542 |
| Binary direct · present | 1222 | 9298 | 0.0482465 | 33/9298 (0.35%) | 178/9298 (1.91%) | 11/9298 (0.12%) | 11/9298 (0.12%) | 7710/9298 (82.92%) | 5122/9298 (55.09%) | 0.86774 | 0.520744 |

The pre-binding updates contain no pairs. The two CPU passes verified rank digests, route totals and the original update statistics. The diagnostic is conditional on sampled correct responses with an assigned placebo. No aggregate estimates performance on unselected responses. Training snapshot audit 3266ed3808d82c4c32a84e5f0e979bc619bdc82241f7409acef52131a5114282. Rank receipts 2d0d136678752346ab2c15f77532f081ca40e8c1adf3a5db0127b515876f13ef. Diagnostic fcfd2ded7ae38f00b080fd0609de7a3157dd8432c6e9e0caaecab36a227e885f. Program bd80782dde1a18796de2a135ef4cdddda64c3e81f3921f18013822e519867882.

## Check the fixed training and development inputs for MedGemma-4B · 2026-12-25T12:59:39Z

Both CPU passes confirm the step-600 MedGemma-4B CausalDDx-CFBind-only adapter matches the one bound for screened development. The archived training and validation controls have matching step-600 weights, with their original cases and prompts intact. Binding 67b6423398950359dae9b4c5dad2f7a22e5a079014c12fb4d2780fae783b6b65.

## Predefine a multiplicity check for the 266 clinical contrasts · 2026-12-25T13:05:07Z

Before either new clinical scorecard was available, we fixed a secondary check on all 266 registered clinical contrasts. The original 95% paired percentile intervals remain the primary estimates. The additional analysis uses the same four registered policies, first answers, endpoints and case draws. It does not choose a policy or a checkpoint.

Each of ten panels forms a family. In each panel the two backbones, all metrics and seven contrasts share the same resampled cases in the same order. For each nonconstant contrast we divide the absolute deviation from its observed value by its bootstrap standard deviation. We take the maximum within the family on each of 10,000 draws at seed 2027. The critical value is the 9,951st smallest maximum. This allocates 0.005 per panel by Bonferroni, allowing dependence between panels. The band extends on each side by that critical value times the bootstrap standard deviation. A standard deviation no greater than 1e−12 receives no directional call. These are approximate simultaneous bootstrap bands. They do not correct for earlier design choices or quantify variation across training seeds. The check covers only the registered clinical family.

The implementation checks ordered resampling units and verifies the original 418 marginal intervals before reporting the additional bands. A second implementation uses explicit differences, scalar sums and sorted maxima. The 44 tests and a synthetic null comparison over all 266 columns passed. Analysis revision 7101bf6ee41a6958ec42dbb9242a78d2209d0dd6. Plan 7876c176f5c1d2c00ba30ef4dc42be67733a2deb22b2e3096b512044d23d91b0.

## Verify first answers for MedGemma-4B CausalDDx-CFBind-only · 2026-12-25T13:26:01Z

MedGemma-4B with CausalDDx-CFBind-only-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,439 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 390 | 1.01 | 0.79 | 1.52 | 3.96 | — | — |
| Derm7pt | structured | 395 | 0 | 70.38 | 52.60 | 53.61 | 55.45 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 70.38 | 52.60 | 53.61 | 55.45 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 78.99 | — | 31.80 | — | 95.79 | 41.37 |
| Derm7pt checklist | structured | 2765 | 0 | 79.82 | — | 35.15 | — | 95.74 | 45.08 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 79.82 | — | 35.15 | — | 95.74 | 45.08 |
| SkinCon | raw | 31008 | 4 | 93.01 | — | 27.40 | — | 93.83 | 60.08 |
| SkinCon | structured | 31008 | 0 | 92.46 | — | 26.84 | — | 93.15 | 58.57 |
| SkinCon | structured-closed-retry | 31008 | 0 | 92.46 | — | 26.84 | — | 93.15 | 58.57 |
| IU-Xray | raw | 607 | 0 | 97.53 | — | 54.70 | — | 99.28 | 84.21 |
| IU-Xray | structured | 607 | 0 | 97.53 | — | 54.70 | — | 99.28 | 84.21 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.53 | — | 54.70 | — | 99.28 | 84.21 |
| MedThinkVQA | raw | 720 | 277 | 28.33 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 43.89 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 43.89 | — | — | — | — | — |
| DDI | raw | 656 | 209 | 53.66 | 40.83 | 48.04 | 14.04 | — | — |
| DDI V–VI | raw | 207 | 77 | 49.76 | 36.03 | 43.70 | 10.42 | — | — |
| DDI | structured | 656 | 0 | 68.90 | 62.50 | 61.73 | 49.12 | — | — |
| DDI V–VI | structured | 207 | 0 | 68.60 | 57.74 | 57.44 | 37.50 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 68.90 | 62.50 | 61.73 | 49.12 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 68.60 | 57.74 | 57.44 | 37.50 | — | — |
| Fitzpatrick17k | raw | 3000 | 559 | 53.10 | 53.10 | 54.30 | 25.53 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 75.47 | 75.47 | 74.98 | 61.47 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 75.47 | 75.47 | 74.98 | 61.47 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4. Prediction set c9a374084972fdd58777fa57c15dd88d9c3893f6302423ece4314be1406418e7. Clinical replay 8768bade3dc281799694240c5d6e62b2f6b5870b80bdd7436582b4d0db64f546.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 4803ef1aabbfd4ba50a08b80e3c2eac7ca5709abf42f100f7a1b53ab41cbdafc | 8b50b9e7cb0c6b58370c4173da22cca361559c06b8f939e8d71a467f3fecc7ef | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 23dbb437295e222b35b2151734a9a96a9cb37c28095b57bb23970397116f534a | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | ec7d631b3323d717cfda2f70a72fa639d17d1e1ab8f3080cc9d8c9dcd51b07d8 | 5dcff870dd361fc33c8ffab10cbd1bb3585ffdf1fb98814c5e3c71541670b121 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 6365a3728f60b1f1f7340df0227911014f2b9e7a5b39afa1a2c4c155e3912e29 | 533b378f84de1aaa0042e26837ee04bd341ddfe112ce9b0dc3c87cb309957d02 | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | 13cc18628b9677904d873683106d71a99714b52f7f44d08abc8cd621a087112f | 23322b1563f623eb648a1f0288b51cfa3add784cdf76b7605dfec7b4798a9f16 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 0bf4a336f0f39715aa311349c0d9a2118380b97c818aeb9ebee1aa666906ab52 | 75152bdc3713deb0e700998648627b56c201eb6354eb41daba30686d6d39871a | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | a48744cd3b0b9c774ae7a90a80b4690fd0886c37c4cb178ca41ba9240f002841 | fbbff3f7df62dd698b8c72f1a5e888c526b8d914acb82d6696df6acadca319b0 | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Start q9_ddx_cfbind_only_g045 · 2026-12-25T13:26:31Z

The 70-hour guard registered q9_ddx_cfbind_only_g045 at 2026-12-25T13:26:27.193274+00:00 with registered training source 6e9c87a894f8f9031ec15badc5e4a9ceac8e9aaf. The launch revision is 6e9c87a894f8f9031ec15badc5e4a9ceac8e9aaf. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.0, flip coefficient 0.0 and a binding coefficient of zero through 200, then 0.045 from 201 through 600. The intact NLL weight inside binding is 0.50. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f.

## Pair clinical outcomes for MedGemma CausalDDx-CFBind-only · 2026-12-25T13:26:57Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 5cce0218a4ba7d845d7dfcb0bc724f16a4a716485412bc6a68a6ef49ae48e2c7.

### MedGemma CausalDDx-CFBind-only minus MedGemma Outcome-GRPO

Internal IDs `mg4_ddx_cfbind_only_g025` and `mg4_outcome_acl_v2`. Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.38 | 69.62 | +0.76 [-1.27, +2.78] |
| Derm7pt | BAcc | 395 | 395 | 52.60 | 55.62 | -3.03 [-8.79, +2.49] |
| Derm7pt | Macro F1 | 395 | 395 | 53.61 | 54.40 | -0.79 [-6.10, +3.97] |
| Derm7pt | Sensitivity | 395 | 395 | 55.45 | 52.48 | +2.97 [+0.00, +6.93] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 45.08 | 54.26 | -9.18 [-11.94, -6.50] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.74 | 91.19 | +4.55 [+3.62, +5.56] |
| SkinCon | Positive F1 | 31008 | 644 | 58.57 | 59.97 | -1.41 [-1.99, -0.81] |
| SkinCon | Specificity | 31008 | 644 | 93.15 | 93.55 | -0.40 [-0.55, -0.26] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.38 | 62.92 | -0.54 [-1.11, +0.05] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.56 | 92.70 | -0.14 [-0.29, +0.02] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 21.33 | 25.85 | -4.52 [-6.68, -2.49] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.29 | 96.64 | -1.35 [-1.72, -1.00] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 83.33 | +0.88 [+0.00, +3.11] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 43.89 | 44.31 | -0.42 [-1.67, +0.70] |
| DDI | Acc | 656 | 656 | 68.90 | 66.16 | +2.74 [+0.76, +4.73] |
| DDI | BAcc | 656 | 656 | 62.50 | 61.97 | +0.53 [-1.59, +2.56] |
| DDI | Sensitivity | 656 | 656 | 49.12 | 53.22 | -4.09 [-7.69, -1.06] |
| DDI-V-VI | Acc | 207 | 207 | 68.60 | 64.25 | +4.35 [+1.45, +7.73] |
| DDI-V-VI | BAcc | 207 | 207 | 57.74 | 54.91 | +2.83 [+0.94, +4.87] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 37.50 | +0.00 [+0.00, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.47 | 76.77 | -1.30 [-2.13, -0.43] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.47 | 76.77 | -1.30 [-2.13, -0.45] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 61.47 | 66.47 | -5.00 [-6.43, -3.60] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 1.01 | 0.76 | +0.25 [-0.51, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 0.79 | 1.65 | -0.85 [-3.55, +0.79] |
| Derm7pt | Macro F1 | 395 | 395 | 1.52 | 2.88 | -1.36 [-5.61, +1.49] |
| Derm7pt | Sensitivity | 395 | 395 | 3.96 | 1.98 | +1.98 [+0.00, +4.95] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 41.37 | 56.15 | -14.78 [-17.77, -11.77] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.79 | 88.82 | +6.97 [+5.79, +8.27] |
| SkinCon | Positive F1 | 31008 | 644 | 60.08 | 58.12 | +1.96 [+1.33, +2.58] |
| SkinCon | Specificity | 31008 | 644 | 93.83 | 92.71 | +1.12 [+0.97, +1.27] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.95 | 60.76 | +2.19 [+1.57, +2.81] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.93 | 91.67 | +1.26 [+1.08, +1.44] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 24.63 | 27.13 | -2.50 [-5.51, +0.20] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.09 | 96.47 | +0.62 [+0.36, +0.89] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 85.71 | -1.50 [-5.65, +1.96] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.56] |
| MedThinkVQA | Acc | 720 | 720 | 28.33 | 18.89 | +9.44 [+7.22, +11.67] |
| DDI | Acc | 656 | 656 | 53.66 | 57.77 | -4.12 [-6.71, -1.52] |
| DDI | BAcc | 656 | 656 | 40.83 | 45.32 | -4.49 [-7.06, -2.09] |
| DDI | Sensitivity | 656 | 656 | 14.04 | 19.30 | -5.26 [-9.15, -1.72] |
| DDI-V-VI | Acc | 207 | 207 | 49.76 | 54.11 | -4.35 [-9.66, +0.97] |
| DDI-V-VI | BAcc | 207 | 207 | 36.03 | 43.22 | -7.19 [-13.14, -1.80] |
| DDI-V-VI | Sensitivity | 207 | 207 | 10.42 | 22.92 | -12.50 [-22.50, -4.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 53.10 | 54.73 | -1.63 [-2.70, -0.57] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 53.10 | 54.73 | -1.63 [-2.68, -0.57] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 25.53 | 29.93 | -4.40 [-5.94, -2.86] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.38 | 69.62 | +0.76 [-1.27, +2.78] |
| Derm7pt | BAcc | 395 | 395 | 52.60 | 55.62 | -3.03 [-8.79, +2.49] |
| Derm7pt | Macro F1 | 395 | 395 | 53.61 | 54.40 | -0.79 [-6.10, +3.97] |
| Derm7pt | Sensitivity | 395 | 395 | 55.45 | 52.48 | +2.97 [+0.00, +6.93] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 45.08 | 54.26 | -9.18 [-11.94, -6.50] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.74 | 91.19 | +4.55 [+3.62, +5.56] |
| SkinCon | Positive F1 | 31008 | 644 | 58.57 | 59.97 | -1.41 [-1.99, -0.81] |
| SkinCon | Specificity | 31008 | 644 | 93.15 | 93.55 | -0.40 [-0.55, -0.26] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.38 | 62.92 | -0.54 [-1.11, +0.05] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.56 | 92.70 | -0.14 [-0.29, +0.02] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 21.33 | 25.85 | -4.52 [-6.68, -2.49] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.29 | 96.64 | -1.35 [-1.72, -1.00] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 83.33 | +0.88 [+0.00, +3.11] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 43.89 | 44.31 | -0.42 [-1.67, +0.70] |
| DDI | Acc | 656 | 656 | 68.90 | 66.16 | +2.74 [+0.76, +4.73] |
| DDI | BAcc | 656 | 656 | 62.50 | 61.97 | +0.53 [-1.59, +2.56] |
| DDI | Sensitivity | 656 | 656 | 49.12 | 53.22 | -4.09 [-7.69, -1.06] |
| DDI-V-VI | Acc | 207 | 207 | 68.60 | 64.25 | +4.35 [+1.45, +7.73] |
| DDI-V-VI | BAcc | 207 | 207 | 57.74 | 54.91 | +2.83 [+0.94, +4.87] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 37.50 | +0.00 [+0.00, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.47 | 76.77 | -1.30 [-2.13, -0.43] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.47 | 76.77 | -1.30 [-2.13, -0.45] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 61.47 | 66.47 | -5.00 [-6.43, -3.60] |

### MedGemma CausalDDx-CFBind-only minus MedGemma CausalDDx-GRPO-only

Internal IDs `mg4_ddx_cfbind_only_g025` and `mg4_sonly_ont_v2`. Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.38 | 70.63 | -0.25 [-2.53, +2.03] |
| Derm7pt | BAcc | 395 | 395 | 52.60 | 58.05 | -5.45 [-10.69, -0.95] |
| Derm7pt | Macro F1 | 395 | 395 | 53.61 | 57.41 | -3.80 [-8.81, +0.60] |
| Derm7pt | Sensitivity | 395 | 395 | 55.45 | 54.46 | +0.99 [-3.96, +5.94] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 45.08 | 53.53 | -8.45 [-11.37, -5.56] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.74 | 92.64 | +3.10 [+2.17, +4.06] |
| SkinCon | Positive F1 | 31008 | 644 | 58.57 | 49.82 | +8.75 [+7.90, +9.61] |
| SkinCon | Specificity | 31008 | 644 | 93.15 | 89.84 | +3.31 [+3.02, +3.61] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.38 | 63.30 | -0.91 [-1.57, -0.24] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.56 | 93.12 | -0.56 [-0.74, -0.39] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 21.33 | 8.72 | +12.62 [+9.08, +16.09] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.29 | 77.97 | +17.32 [+16.25, +18.41] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 83.87 | +0.34 [-2.48, +3.69] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.89 | 44.31 | -0.42 [-2.50, +1.67] |
| DDI | Acc | 656 | 656 | 68.90 | 64.18 | +4.73 [+2.13, +7.47] |
| DDI | BAcc | 656 | 656 | 62.50 | 61.20 | +1.30 [-1.62, +4.07] |
| DDI | Sensitivity | 656 | 656 | 49.12 | 54.97 | -5.85 [-10.71, -1.20] |
| DDI-V-VI | Acc | 207 | 207 | 68.60 | 64.25 | +4.35 [+0.00, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 57.74 | 54.19 | +3.56 [-1.54, +8.95] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 35.42 | +2.08 [-7.14, +11.63] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.47 | 76.67 | -1.20 [-2.33, -0.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.47 | 76.67 | -1.20 [-2.33, -0.08] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 61.47 | 67.60 | -6.13 [-8.00, -4.30] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 1.01 | 1.77 | -0.76 [-1.77, +0.00] |
| Derm7pt | BAcc | 395 | 395 | 0.79 | 1.39 | -0.59 [-1.39, +0.00] |
| Derm7pt | Macro F1 | 395 | 395 | 1.52 | 2.52 | -1.00 [-2.29, +0.03] |
| Derm7pt | Sensitivity | 395 | 395 | 3.96 | 6.93 | -2.97 [-6.93, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 41.37 | 54.41 | -13.04 [-16.13, -10.01] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.79 | 90.71 | +5.08 [+4.02, +6.21] |
| SkinCon | Positive F1 | 31008 | 644 | 60.08 | 59.36 | +0.72 [+0.10, +1.35] |
| SkinCon | Specificity | 31008 | 644 | 93.83 | 93.37 | +0.46 [+0.30, +0.61] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.95 | 62.38 | +0.57 [-0.06, +1.21] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.93 | 92.54 | +0.39 [+0.22, +0.55] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 24.63 | 25.71 | -1.08 [-3.64, +1.28] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.09 | 96.39 | +0.70 [+0.40, +1.03] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 85.42 | -1.21 [-4.97, +1.99] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.28 | +0.00 [-0.54, +0.53] |
| MedThinkVQA | Acc | 720 | 720 | 28.33 | 19.03 | +9.31 [+7.08, +11.53] |
| DDI | Acc | 656 | 656 | 53.66 | 68.29 | -14.63 [-17.84, -11.59] |
| DDI | BAcc | 656 | 656 | 40.83 | 51.30 | -10.46 [-13.37, -7.68] |
| DDI | Sensitivity | 656 | 656 | 14.04 | 15.79 | -1.75 [-6.02, +2.31] |
| DDI-V-VI | Acc | 207 | 207 | 49.76 | 66.67 | -16.91 [-23.19, -11.11] |
| DDI-V-VI | BAcc | 207 | 207 | 36.03 | 48.49 | -12.46 [-18.01, -7.12] |
| DDI-V-VI | Sensitivity | 207 | 207 | 10.42 | 14.58 | -4.17 [-12.50, +3.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 53.10 | 57.03 | -3.93 [-5.23, -2.63] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 53.10 | 57.03 | -3.93 [-5.23, -2.64] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 25.53 | 27.07 | -1.53 [-3.34, +0.33] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.38 | 70.63 | -0.25 [-2.53, +2.03] |
| Derm7pt | BAcc | 395 | 395 | 52.60 | 58.05 | -5.45 [-10.69, -0.95] |
| Derm7pt | Macro F1 | 395 | 395 | 53.61 | 57.41 | -3.80 [-8.81, +0.60] |
| Derm7pt | Sensitivity | 395 | 395 | 55.45 | 54.46 | +0.99 [-3.96, +5.94] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 45.08 | 53.53 | -8.45 [-11.37, -5.56] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.74 | 92.64 | +3.10 [+2.17, +4.06] |
| SkinCon | Positive F1 | 31008 | 644 | 58.57 | 49.82 | +8.75 [+7.90, +9.61] |
| SkinCon | Specificity | 31008 | 644 | 93.15 | 89.84 | +3.31 [+3.02, +3.61] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.38 | 63.30 | -0.91 [-1.57, -0.24] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.56 | 93.12 | -0.56 [-0.74, -0.39] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 21.33 | 8.72 | +12.62 [+9.08, +16.09] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.29 | 77.97 | +17.32 [+16.25, +18.41] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 83.87 | +0.34 [-2.48, +3.69] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.89 | 44.31 | -0.42 [-2.50, +1.67] |
| DDI | Acc | 656 | 656 | 68.90 | 64.18 | +4.73 [+2.13, +7.47] |
| DDI | BAcc | 656 | 656 | 62.50 | 61.20 | +1.30 [-1.62, +4.07] |
| DDI | Sensitivity | 656 | 656 | 49.12 | 54.97 | -5.85 [-10.71, -1.20] |
| DDI-V-VI | Acc | 207 | 207 | 68.60 | 64.25 | +4.35 [+0.00, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 57.74 | 54.19 | +3.56 [-1.54, +8.95] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 35.42 | +2.08 [-7.14, +11.63] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.47 | 76.67 | -1.20 [-2.33, -0.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.47 | 76.67 | -1.20 [-2.33, -0.08] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 61.47 | 67.60 | -6.13 [-8.00, -4.30] |

### MedGemma CausalDDx-CFBind-only minus MedGemma CausalDDx

Internal IDs `mg4_ddx_cfbind_only_g025` and `mg4_ddx_anchor_p125_g025`. Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.38 | 69.62 | +0.76 [-2.03, +3.54] |
| Derm7pt | BAcc | 395 | 395 | 52.60 | 55.87 | -3.27 [-9.37, +2.68] |
| Derm7pt | Macro F1 | 395 | 395 | 53.61 | 55.92 | -2.31 [-8.40, +3.80] |
| Derm7pt | Sensitivity | 395 | 395 | 55.45 | 57.43 | -1.98 [-6.93, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 45.08 | 48.65 | -3.57 [-5.69, -1.43] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.74 | 94.53 | +1.21 [+0.44, +2.02] |
| SkinCon | Positive F1 | 31008 | 644 | 58.57 | 55.87 | +2.70 [+2.09, +3.31] |
| SkinCon | Specificity | 31008 | 644 | 93.15 | 92.30 | +0.85 [+0.67, +1.03] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.38 | 62.84 | -0.46 [-0.96, +0.03] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.56 | 92.85 | -0.29 [-0.43, -0.15] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 21.33 | 14.03 | +7.30 [+5.00, +9.65] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.29 | 90.31 | +4.98 [+4.32, +5.65] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 84.78 | -0.57 [-4.10, +3.04] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.64 | -0.36 [-0.91, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.89 | 43.89 | +0.00 [-1.94, +1.94] |
| DDI | Acc | 656 | 656 | 68.90 | 66.92 | +1.98 [-0.76, +4.88] |
| DDI | BAcc | 656 | 656 | 62.50 | 64.57 | -2.07 [-5.34, +1.11] |
| DDI | Sensitivity | 656 | 656 | 49.12 | 59.65 | -10.53 [-16.27, -5.06] |
| DDI-V-VI | Acc | 207 | 207 | 68.60 | 65.70 | +2.90 [-1.93, +8.21] |
| DDI-V-VI | BAcc | 207 | 207 | 57.74 | 58.04 | -0.29 [-7.20, +6.47] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 43.75 | -6.25 [-18.75, +6.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.47 | 76.10 | -0.63 [-1.73, +0.43] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.47 | 76.10 | -0.63 [-1.72, +0.43] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 61.47 | 66.80 | -5.33 [-7.08, -3.69] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 1.01 | 11.39 | -10.38 [-13.42, -7.59] |
| Derm7pt | BAcc | 395 | 395 | 0.79 | 14.88 | -14.08 [-19.48, -9.14] |
| Derm7pt | Macro F1 | 395 | 395 | 1.52 | 18.60 | -17.07 [-22.34, -11.84] |
| Derm7pt | Sensitivity | 395 | 395 | 3.96 | 22.77 | -18.81 [-26.73, -11.88] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 41.37 | 46.52 | -5.15 [-7.26, -2.97] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.79 | 94.87 | +0.92 [+0.19, +1.72] |
| SkinCon | Positive F1 | 31008 | 644 | 60.08 | 59.82 | +0.26 [-0.24, +0.75] |
| SkinCon | Specificity | 31008 | 644 | 93.83 | 93.70 | +0.13 [+0.01, +0.25] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.95 | 62.60 | +0.34 [-0.17, +0.85] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.93 | 92.78 | +0.14 [+0.00, +0.27] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 24.63 | 25.96 | -1.33 [-3.56, +0.71] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.09 | 96.99 | +0.10 [-0.10, +0.29] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 85.11 | -0.90 [-3.13, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 28.33 | 35.83 | -7.50 [-9.58, -5.42] |
| DDI | Acc | 656 | 656 | 53.66 | 61.13 | -7.47 [-10.21, -4.73] |
| DDI | BAcc | 656 | 656 | 40.83 | 48.16 | -7.32 [-10.14, -4.56] |
| DDI | Sensitivity | 656 | 656 | 14.04 | 21.05 | -7.02 [-11.70, -2.75] |
| DDI-V-VI | Acc | 207 | 207 | 49.76 | 57.97 | -8.21 [-13.53, -2.90] |
| DDI-V-VI | BAcc | 207 | 207 | 36.03 | 44.28 | -8.25 [-13.49, -3.52] |
| DDI-V-VI | Sensitivity | 207 | 207 | 10.42 | 18.75 | -8.33 [-17.02, -1.89] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 53.10 | 57.17 | -4.07 [-5.30, -2.83] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 53.10 | 57.17 | -4.07 [-5.30, -2.83] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 25.53 | 30.00 | -4.47 [-6.10, -2.82] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.38 | 69.62 | +0.76 [-2.03, +3.54] |
| Derm7pt | BAcc | 395 | 395 | 52.60 | 55.87 | -3.27 [-9.37, +2.68] |
| Derm7pt | Macro F1 | 395 | 395 | 53.61 | 55.70 | -2.08 [-8.10, +4.00] |
| Derm7pt | Sensitivity | 395 | 395 | 55.45 | 57.43 | -1.98 [-6.93, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 45.08 | 48.65 | -3.57 [-5.69, -1.43] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.74 | 94.53 | +1.21 [+0.44, +2.02] |
| SkinCon | Positive F1 | 31008 | 644 | 58.57 | 55.87 | +2.70 [+2.09, +3.31] |
| SkinCon | Specificity | 31008 | 644 | 93.15 | 92.30 | +0.85 [+0.67, +1.03] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.38 | 62.84 | -0.46 [-0.96, +0.03] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.56 | 92.85 | -0.29 [-0.43, -0.15] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 21.33 | 14.03 | +7.30 [+5.00, +9.65] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.29 | 90.31 | +4.98 [+4.32, +5.65] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 84.78 | -0.57 [-4.10, +3.04] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.64 | -0.36 [-0.91, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.89 | 43.89 | +0.00 [-1.94, +1.94] |
| DDI | Acc | 656 | 656 | 68.90 | 66.92 | +1.98 [-0.76, +4.88] |
| DDI | BAcc | 656 | 656 | 62.50 | 64.57 | -2.07 [-5.34, +1.11] |
| DDI | Sensitivity | 656 | 656 | 49.12 | 59.65 | -10.53 [-16.27, -5.06] |
| DDI-V-VI | Acc | 207 | 207 | 68.60 | 65.70 | +2.90 [-1.93, +8.21] |
| DDI-V-VI | BAcc | 207 | 207 | 57.74 | 58.04 | -0.29 [-7.20, +6.47] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 43.75 | -6.25 [-18.75, +6.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.47 | 76.10 | -0.63 [-1.73, +0.43] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.47 | 76.10 | -0.63 [-1.72, +0.43] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 61.47 | 66.80 | -5.33 [-7.08, -3.69] |

## q9_ddx_cfbind_only_g045 step=3 elapsed=0.079h · 2026-12-25T13:31:52Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 80.99%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,431 tokens. Mean update time was 21.08 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 97e87035f97fadb652dbe140004e802868e31b65ab502fbde8667d9cc83342d5. Snapshot d17a068d52c19de833a7d7499fe8701b735a2043644948d1a718e6e9e1f66165 across 17 files. Audit 386f78b5f7f732398584c0cdca2813fea60a6d0346ec24257b4cd831919beb7c. Signed rank receipts 17d03c6f8107416d0a150544e5c80aa8a3415ebee849e4464c2556deb11f8847.

The independent receipt calculation verified 1,272 directed observations, 0 repeated observations, 0 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 first-mention pairs, 0 diagnostic fallbacks and 0 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 5.2042e-05. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 3 was 0.000. The first 3 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## q9_ddx_cfbind_only_g045 step=102 elapsed=0.554h · 2026-12-25T14:00:28Z

Verified 102 optimizer updates and 26,112 sampled responses. Mean training accuracy was 79.78%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,544,952 tokens. Mean update time was 17.37 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 6d4d9c55c7cf55d9ba5521e48ad80456fc5406a885ac8b175a57b84dc7cfc6bc. Adapter e13b66aac94d170df8c9ff94544887c74ec82e4da68d5e14aef46ad3b09118b3. Snapshot 079647422af7345039b356ecbf91de6b6084929430d967c7085bebdca894b0b9 across 17 files. Audit 68950c669fd9ab50be83a175c403014fb1e0345ffba75cfe3dce2b010112efe8. Signed rank receipts 0cb6900fa415382ff12a3f148a2f1a5a2da9973aaf68f68d278f0c1650619c33.

The independent receipt calculation verified 41,878 directed observations, 4 repeated observations, 0 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 first-mention pairs, 0 diagnostic fallbacks and 0 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0042993. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 102 was 0.000. The first 102 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## q9_ddx_cfbind_only_g045 step=200 elapsed=1.017h · 2026-12-25T14:28:17Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 81.28%, with 2 invalid traces and 0 at the token limit. The ranks generated 3,015,088 tokens. Mean update time was 17.19 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 500b2d412e8e986ea65df06c37a20e02d7277e20c4b83fb73af7431607f78c5b. Snapshot b448598aef1afdc12b90b94d267e0ff822e44d4050f7c83480c01d97578db43e across 17 files. Audit 392aaff55f43308c35ef1366a162f5436a246c229c205e4f0de4a8ae5cc587a7. Signed rank receipts 5fd1806a6cbe37d7c1bfe5e0620e4a5fcb59abf31937b7e92543fc18b9662d3e.

The independent receipt calculation verified 81,527 directed observations, 12 repeated observations, 0 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 first-mention pairs, 0 diagnostic fallbacks and 0 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.00571721. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 200 was 0.000. The first 200 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## q9_ddx_cfbind_only_g045 step=201 elapsed=1.022h · 2026-12-25T14:28:54Z

Verified 201 optimizer updates and 51,456 sampled responses. Mean training accuracy was 81.28%, with 2 invalid traces and 0 at the token limit. The ranks generated 3,029,925 tokens. Mean update time was 17.18 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order e811224aca4e360d2744217c1925258bca8e0b172f86327635881cf26236b33f. Adapter fd820cf5c21d0b03d8c1ff59c02344da6be82b5f907103bbe0d7a05f080477d6. Snapshot 6a37088bdbed5a3f3437d6bdfd5fca10bf71db85c9b408677e5163095b780bea across 17 files. Audit d4984394e6dd521ea957a393f815cc89fca329449041d4a2d2dd88e4107065c2. Signed rank receipts 4d76f18d43b0d16a51fc60339a61a172c92874587877e713cfc4b6afc93327ae.

The independent receipt calculation verified 81,923 directed observations, 13 repeated observations, 0 attenuated responses and 119 cited and placebo comparisons. Positive unscaled contrasts occurred on 90 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.001382, mean placebo minus cited log probability 0.000742, active fraction 0.004014, and mean squared placebo drift 0.000155. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 32 first-mention pairs, 0 diagnostic fallbacks and 87 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.00571721. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 201 was 0.045. The first 200 updates had zero interventions. The active phase has 1 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_ddx_cfbind_only_g045 | 1 | 0.045 | 0.021858 | 0.021858 | 0.266883 | 0.277812 | 0.031195 | 0.000 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 200 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.22865 |
| 201 | 0.045 | 119 | 0.02186 | 0.27781 | 0.03119 | 42.22865 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 55 |
| SkinCon | 48 |
| IU-Xray | 16 |

## Verify the first active CausalDDx-CFBind-only optimizer update for Qwen3.5-9B · 2026-12-25T14:29:51Z

We checked the first update that used binding against the two adjacent ZeRO-2 checkpoints. The new update included 119 assigned pairs. On Qwen3.5-9B, 58,184,099 of 58,195,968 FP32 master values changed. The relative L2 discrepancy between the observed change and an independent double-precision AdamW calculation was 0.0359%.

We recovered the combined gradient from the change in first moments on all four ranks, using decay 0.90. Its norm was 0.16370974 compared with 0.16370974 from the logged norm and clipping rule. The second moment recurrence with decay 0.95 had a relative L1 discrepancy of 2.39e-08. These checks cover the combined GRPO and binding update. They cannot isolate a binding gradient or establish a clinical benefit.

The 13 synthetic AdamW checks passed. The same CPU arithmetic reproduced both previously recorded CausalDDx updates. Two passes agreed for the current policy. Arithmetic revision 55ed94774e39c3adc7c92adccb15a8b1ce60c3d2. Program set 7f5205505d197ea47e3f191ad507dab567eefd31efe7f769c1a6a3cb948f82dc. Training prefix 869a995ac79476dc492890170181eda3db3195f2306114725e57a2a56d2fd974. Checkpoint pair 837cc2d6c5e7ce1730508362b64b2b7a4fd0b94d4fe727829cca96447a1b5b02.

## q9_ddx_cfbind_only_g045 step=301 elapsed=1.497h · 2026-12-25T14:57:06Z

Verified 301 optimizer updates and 77,056 sampled responses. Mean training accuracy was 81.76%, with 4 invalid traces and 0 at the token limit. The ranks generated 4,536,248 tokens. Mean update time was 17.15 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 1fa3092f38fb5d1e6096f393016d27181a6b863157dc8ed96ba0e1201e092df6. Adapter d5735cb58d574eced4734cc4e4af7f31bf0d65b39e04fb025e7ca5b99bacca20. Snapshot 16eb30731e2d4c02049f41048ee43e9d9c6157a95b4e5eb93cf06c84bed75faa across 17 files. Audit 7f40f17d86e5f67bc5ff4824bbcab9b173bb2f349fa86561b2409aa4fce4b68a. Signed rank receipts f6b2fee255ddf2e92dcb56bba129867de0c0a1445e4f9c09030d7cd0cd066125.

The independent receipt calculation verified 122,598 directed observations, 23 repeated observations, 0 attenuated responses and 12,096 cited and placebo comparisons. Positive unscaled contrasts occurred on 10,491 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.051027, mean placebo minus cited log probability 1.025015, active fraction 0.132034, and mean squared placebo drift 0.047962. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 2,951 first-mention pairs, 0 diagnostic fallbacks and 9,145 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.00872314. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 301 was 0.045. The first 200 updates had zero interventions. The active phase has 101 updates and 2 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_ddx_cfbind_only_g045 | 101 | 0.045 | 0.028912 | 0.028531 | 0.137806 | 0.152071 | 0.142936 | 0.091 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 200 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.22865 |
| 201 | 0.045 | 119 | 0.02186 | 0.27781 | 0.03119 | 42.22865 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 5816 |
| SkinCon | 4664 |
| IU-Xray | 1616 |

## q9_ddx_cfbind_only_g045 step=400 elapsed=1.965h · 2026-12-25T15:25:13Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 82.40%, with 5 invalid traces and 0 at the token limit. The ranks generated 6,032,644 tokens. Mean update time was 17.11 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter 6073064af441ec785f1a3b989e736a2930684673272541bc4f860ec38570182c. Snapshot eeff123e7e24c63c8d54d3922c23aa4db396f066d265aa20ce6ee3f0bb3a37a5 across 17 files. Audit 3bdc2412d5610d17bad8ab6836eb10168ee2d2e3805eb6cdabf6fb39acc2c9d2. Signed rank receipts 4ebd688bea7901ceebd0a3f19bc43c3f5be14cde3615640ee279b8d498381702.

The independent receipt calculation verified 163,278 directed observations, 26 repeated observations, 0 attenuated responses and 24,050 cited and placebo comparisons. Positive unscaled contrasts occurred on 21,160 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.071006, mean placebo minus cited log probability 2.040839, active fraction 0.180948, and mean squared placebo drift 0.112184. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 5,899 first-mention pairs, 0 diagnostic fallbacks and 18,151 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0123001. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 400 was 0.045. The first 200 updates had zero interventions. The active phase has 200 updates and 3 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_ddx_cfbind_only_g045 | 200 | 0.045 | 0.024224 | 0.023962 | 0.130031 | 0.142012 | 0.224367 | 0.059 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 200 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.22865 |
| 201 | 0.045 | 119 | 0.02186 | 0.27781 | 0.03119 | 42.22865 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 11628 |
| SkinCon | 9230 |
| IU-Xray | 3192 |

## Verify the first-mention and fallback counts for q9_ddx_cfbind_only_g045 at 400 · 2026-12-25T15:25:59Z

Across the first 400 optimizer updates of q9_ddx_cfbind_only_g045, 5,899 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 18,151 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0217557 nats. The strict 2-nat ceiling was exceeded on 3/5899 (0.05%). Both terms exceeded their caps on 3/5899 (0.05%). Derm1M contributed 86,490 aligned claims with unit global weight and zero visual pairs.

Rows weight each selected response equally, including repeated draws of the same question. The second column counts distinct training question IDs. The effective hinge counts positive hinge terms with a contrast objective at or below its cap. The zero column counts triples whose three score partials are all zero, including cases with a closed hinge and equal placebo and intact scores when the intact term is clipped. It does not measure the model parameter gradient. Saturation means all three label probabilities are at least 0.999. The margin is placebo minus cited log probability. The last column is mean squared placebo minus intact log probability. Early and late refer to active updates through 400 and after 400. Direction rows describe the chosen citation relative to the editor vocabulary.

| Training group | Questions | Pairs | NLL | Intact > 2 | Contrast > 1 | Both | Zero | Effective hinge | Saturated | Margin | MSE |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All eligible pairs | 2663 | 24050 | 0.0237753 | 13/24050 (0.05%) | 456/24050 (1.90%) | 5/24050 (0.02%) | 5/24050 (0.02%) | 8463/24050 (35.19%) | 2917/24050 (12.13%) | 4.08096 | 0.224171 |
| First diagnosis | 320 | 5899 | 0.0217557 | 3/5899 (0.05%) | 216/5899 (3.66%) | 3/5899 (0.05%) | 3/5899 (0.05%) | 5283/5899 (89.56%) | 1733/5899 (29.38%) | 0.0403684 | 0.160061 |
| Diagnosis fallback | 0 | 0 | — | — | — | — | — | — | — | — | — |
| Binary direct | 2343 | 18151 | 0.0244317 | 10/18151 (0.06%) | 240/18151 (1.32%) | 2/18151 (0.01%) | 2/18151 (0.01%) | 3180/18151 (17.52%) | 1184/18151 (6.52%) | 5.39413 | 0.245007 |
| Derm7pt · disease | 320 | 5899 | 0.0217557 | 3/5899 (0.05%) | 216/5899 (3.66%) | 3/5899 (0.05%) | 3/5899 (0.05%) | 5283/5899 (89.56%) | 1733/5899 (29.38%) | 0.0403684 | 0.160061 |
| Derm7pt · finding | 768 | 5729 | 0.052813 | 7/5729 (0.12%) | 71/5729 (1.24%) | 1/5729 (0.02%) | 1/5729 (0.02%) | 823/5729 (14.37%) | 24/5729 (0.42%) | 4.2831 | 0.0628719 |
| IU-Xray · finding | 399 | 3192 | 0.00124936 | 0/3192 (0.00%) | 33/3192 (1.03%) | 0/3192 (0.00%) | 0/3192 (0.00%) | 482/3192 (15.10%) | 310/3192 (9.71%) | 8.11393 | 0.765816 |
| SkinCon · finding | 1176 | 9230 | 0.0148327 | 3/9230 (0.03%) | 136/9230 (1.47%) | 1/9230 (0.01%) | 1/9230 (0.01%) | 1875/9230 (20.31%) | 850/9230 (9.21%) | 5.14316 | 0.177946 |
| First diagnosis · absent | 294 | 4258 | 0.0195066 | 3/4258 (0.07%) | 141/4258 (3.31%) | 3/4258 (0.07%) | 3/4258 (0.07%) | 3836/4258 (90.09%) | 1254/4258 (29.45%) | 0.0398584 | 0.118754 |
| First diagnosis · early | 320 | 5899 | 0.0217557 | 3/5899 (0.05%) | 216/5899 (3.66%) | 3/5899 (0.05%) | 3/5899 (0.05%) | 5283/5899 (89.56%) | 1733/5899 (29.38%) | 0.0403684 | 0.160061 |
| First diagnosis · present | 132 | 1641 | 0.0275916 | 0/1641 (0.00%) | 75/1641 (4.57%) | 0/1641 (0.00%) | 0/1641 (0.00%) | 1447/1641 (88.18%) | 479/1641 (29.19%) | 0.0416917 | 0.267241 |
| direction · local | 2626 | 23753 | 0.0240713 | 13/23753 (0.05%) | 456/23753 (1.92%) | 5/23753 (0.02%) | 5/23753 (0.02%) | 8166/23753 (34.38%) | 2668/23753 (11.23%) | 4.13201 | 0.226968 |
| direction · other_projected | 1 | 1 | 0.00668258 | 0/1 (0.00%) | 0/1 (0.00%) | 0/1 (0.00%) | 0/1 (0.00%) | 1/1 (100.00%) | 0/1 (0.00%) | -0.119789 | 0.0129726 |
| direction · prevalence_only | 37 | 296 | 8.04408e-05 | 0/296 (0.00%) | 0/296 (0.00%) | 0/296 (0.00%) | 0/296 (0.00%) | 296/296 (100.00%) | 249/296 (84.12%) | -0.00175762 | 0.000457712 |
| Binary direct · absent | 1723 | 13504 | 0.0151142 | 2/13504 (0.01%) | 110/13504 (0.81%) | 1/13504 (0.01%) | 1/13504 (0.01%) | 2093/13504 (15.50%) | 824/13504 (6.10%) | 5.73427 | 0.217807 |
| Binary direct · early | 2343 | 18151 | 0.0244317 | 10/18151 (0.06%) | 240/18151 (1.32%) | 2/18151 (0.01%) | 2/18151 (0.01%) | 3180/18151 (17.52%) | 1184/18151 (6.52%) | 5.39413 | 0.245007 |
| Binary direct · present | 620 | 4647 | 0.051508 | 8/4647 (0.17%) | 130/4647 (2.80%) | 1/4647 (0.02%) | 1/4647 (0.02%) | 1087/4647 (23.39%) | 360/4647 (7.75%) | 4.40571 | 0.32405 |

The pre-binding updates contain no pairs. The two CPU passes verified rank digests, route totals and the original update statistics. The diagnostic is conditional on sampled correct responses with an assigned placebo. No aggregate estimates performance on unselected responses. Training snapshot audit 3bdc2412d5610d17bad8ab6836eb10168ee2d2e3805eb6cdabf6fb39acc2c9d2. Rank receipts 4ebd688bea7901ceebd0a3f19bc43c3f5be14cde3615640ee279b8d498381702. Diagnostic 9129f8f98b48966844a124d062867bc408e0dd066769d0b6688184bc53d7cdc2. Program bd80782dde1a18796de2a135ef4cdddda64c3e81f3921f18013822e519867882.

## Check the stored second moments around Qwen3.5-9B step 363 · 2026-12-25T15:26:27Z

For Qwen3.5-9B CausalDDx-CFBind-only, the largest logged global gradient norm in updates 302 through 400 was 1.09809 at step 363. There were 1 updates above one. The sampled KL at the peak was 0.0033152. The separate policy ratio clip fraction was 0%.

We summed the uncorrected AdamW second moments over four signed ZeRO-2 partitions at steps 301 and 400. The sum at 400 was 0.0506592592. Starting from the earlier snapshot, decay 0.95 and the configured norm clipping rule predicted 0.0506592575, a relative discrepancy of 3.32e-08. Substituting the unscaled peak while keeping the remaining logged norms and clipping fixed would give 0.0522016492.

Holding the other logged updates to the configured clipping rule, the peak contribution implies an input norm of 0.999999 with tolerance range 0.999965 to 1.000033. This is a numerical check with a relative tolerance of 1e-5 on the second moment sum. Using only nonnegative contributions after the first snapshot gives a weaker upper bound of 2.5873. That bound alone does not exclude the raw peak. The stronger check relies on the other logged norms. These aggregate checks cannot recover individual parameter directions or determine the cause of the peak.

Both CPU passes matched. The synthetic tests covered 17 known windows. Training prefix 1c2a916cc2ea32748761577a747a83e964c36a34e13256705b44ae6ae2365c45. Arithmetic 7c6e527c562dd637ca83ecedfae57b4f1b918c6c45a019a19c4ea7c1ee0e3100. Audit 639009472361cdb784f807ee12a09badd8e14bf44173e0edebfc8bf15a4a85ec.

## q9_ddx_cfbind_only_g045 step=501 elapsed=2.442h · 2026-12-25T15:53:50Z

Verified 501 optimizer updates and 128,256 sampled responses. Mean training accuracy was 82.79%, with 5 invalid traces and 0 at the token limit. The ranks generated 7,550,783 tokens. Mean update time was 17.08 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 0b1feddfcb70e90810ef575b730d97249339685fd4bf1036afd2148cf60fc347. Adapter 8d54da2597891403068b35fbdc7f2516d39cccc314bf23c09aaea0f2e72c0afa. Snapshot f88922e17b21ad98a6798d73447bb54b59cd55a79084e775ba4c467df4d04272 across 17 files. Audit c7d859a3b5226fd45f415d4c2bbc36ea94d83c4b7bb250328ae703159423d685. Signed rank receipts d57acece76bf1fa5c2218128874faf874fe2401129a0656757a843388eeec779.

The independent receipt calculation verified 204,291 directed observations, 34 repeated observations, 0 attenuated responses and 36,322 cited and placebo comparisons. Positive unscaled contrasts occurred on 32,206 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.081611, mean placebo minus cited log probability 3.028306, active fraction 0.205938, and mean squared placebo drift 0.222203. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 8,931 first-mention pairs, 0 diagnostic fallbacks and 27,391 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.022931. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 501 was 0.045. The first 200 updates had zero interventions. The active phase has 301 updates and 3 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_ddx_cfbind_only_g045 | 301 | 0.045 | 0.022045 | 0.021532 | 0.125072 | 0.135838 | 0.369845 | 0.071 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 200 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.22865 |
| 201 | 0.045 | 119 | 0.02186 | 0.27781 | 0.03119 | 42.22865 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 17586 |
| SkinCon | 13944 |
| IU-Xray | 4792 |

## Queue the matched process control, fixed Qwen doses and held-out checks · 2026-12-25T16:00:02Z

FEEDBACK-039 leaves the active run, its clinical evaluation and all TASK-029 mechanism and signature checks in place. TASK-030 is queued for execution after their verification. The only preparation during the current run is isolated implementation and CPU validation. We will preserve the controller’s dashboard edits.

All three new fits are fixed at seed 2027 and step 600. The MedGemma-4B process comparison holds the process coefficient at 0.125 and unmapped weight at 1.0. We will distinguish the entire process and risk bundle from an isolated step reward. The Qwen3.5-9B binding doses 0.015 and 0.025 are both included. The request followed analyses of earlier endpoints on reused panels. We will report the whole curve and avoid using any test result to rank, select, retune or stop a model. The held-out comparisons will register eligibility, masks, decoding and failed-output handling before any new inference. The specialty append uses the original manifests. No paid calls are authorized.

The 70-hour session boundary from the recorded takeover is 2026-12-26 06:44:51 UTC. If work reaches that boundary, we preserve the current durable step or shard and resume position. Dispatch d465d95f99527d668f6500910a8acdf3798fee5870866d809c7dc15914fe640b. Task fd4d157a5cbaf20795a07cf0cc470fc5b2653282b0d6691c86b07dffdf9828fd. External audit 76b3105561724194e4960115ec8ccca26e7ee74a5ab42ef7d928aaf8506807d7. Dashboard on receipt ad5a837bdb869bf084dc310cb9af50780ab312e81da3a4800a3bcb7c9cc48539.

## q9_ddx_cfbind_only_g045 step=600 elapsed=2.907h · 2026-12-25T16:21:44Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 83.15%, with 5 invalid traces and 0 at the token limit. The ranks generated 9,035,703 tokens. Mean update time was 17.05 seconds. Highest policy allocation was 42.60 GiB. Status COMPLETED.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 2648b343b4799f9215e2134a59558f3ddf659e97ffa4038f4a47cc21d037fbc4. Snapshot d766433b5d2a900f3ed106478d1bb3d6cf9db1d3f6cc78647d566a00bcba14d8 across 13 files. Audit f5966601e174f64ad18698a79ce35c678bba93ee4717b5dc52403f7691f1c43a. Signed rank receipts 7e78d1709e27b62fb6e638036d9d561efd88ce82d00e99ed4009f5b81114a038.

The independent receipt calculation verified 244,225 directed observations, 38 repeated observations, 0 attenuated responses and 48,380 cited and placebo comparisons. Positive unscaled contrasts occurred on 43,248 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.086242, mean placebo minus cited log probability 3.863527, active fraction 0.219689, and mean squared placebo drift 0.237196. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 11,903 first-mention pairs, 0 diagnostic fallbacks and 36,477 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.022931. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 600 was 0.045. The first 200 updates had zero interventions. The active phase has 400 updates and 3 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_ddx_cfbind_only_g045 | 400 | 0.045 | 0.018829 | 0.018423 | 0.120151 | 0.129363 | 0.355794 | 0.055 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 200 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.22865 |
| 201 | 0.045 | 119 | 0.02186 | 0.27781 | 0.03119 | 42.22865 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 23452 |
| SkinCon | 18576 |
| IU-Xray | 6352 |

## Start q9_ddx_cfbind_only_g045 clinical evaluation · 2026-12-25T16:22:20Z

Seven physical GPUs are processing eight logical evaluation shards for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_ddx_cfbind_only_g045. Adapter SHA-256 is 2648b343b4799f9215e2134a59558f3ddf659e97ffa4038f4a47cc21d037fbc4.

## Verify the first-mention and fallback counts for q9_ddx_cfbind_only_g045 at 600 · 2026-12-25T16:23:11Z

Across the first 600 optimizer updates of q9_ddx_cfbind_only_g045, 11,903 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 36,477 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0142793 nats. The strict 2-nat ceiling was exceeded on 6/11903 (0.05%). Both terms exceeded their caps on 5/11903 (0.04%). Derm1M contributed 129,036 aligned claims with unit global weight and zero visual pairs.

Rows weight each selected response equally, including repeated draws of the same question. The second column counts distinct training question IDs. The effective hinge counts positive hinge terms with a contrast objective at or below its cap. The zero column counts triples whose three score partials are all zero, including cases with a closed hinge and equal placebo and intact scores when the intact term is clipped. It does not measure the model parameter gradient. Saturation means all three label probabilities are at least 0.999. The margin is placebo minus cited log probability. The last column is mean squared placebo minus intact log probability. Early and late refer to active updates through 400 and after 400. Direction rows describe the chosen citation relative to the editor vocabulary.

| Training group | Questions | Pairs | NLL | Intact > 2 | Contrast > 1 | Both | Zero | Effective hinge | Saturated | Margin | MSE |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All eligible pairs | 4787 | 48380 | 0.0183998 | 25/48380 (0.05%) | 917/48380 (1.90%) | 13/48380 (0.03%) | 13/48380 (0.03%) | 15499/48380 (32.04%) | 6137/48380 (12.68%) | 5.80553 | 0.355423 |
| First diagnosis | 326 | 11903 | 0.0142793 | 6/11903 (0.05%) | 385/11903 (3.23%) | 5/11903 (0.04%) | 5/11903 (0.04%) | 10524/11903 (88.41%) | 3824/11903 (32.13%) | 0.0876505 | 0.157243 |
| Diagnosis fallback | 0 | 0 | — | — | — | — | — | — | — | — | — |
| Binary direct | 4461 | 36477 | 0.0197444 | 19/36477 (0.05%) | 532/36477 (1.46%) | 8/36477 (0.02%) | 8/36477 (0.02%) | 4975/36477 (13.64%) | 2313/36477 (6.34%) | 7.67137 | 0.420092 |
| Derm7pt · disease | 326 | 11903 | 0.0142793 | 6/11903 (0.05%) | 385/11903 (3.23%) | 5/11903 (0.04%) | 5/11903 (0.04%) | 10524/11903 (88.41%) | 3824/11903 (32.13%) | 0.0876505 | 0.157243 |
| Derm7pt · finding | 1493 | 11549 | 0.0421904 | 11/11549 (0.10%) | 167/11549 (1.45%) | 3/11549 (0.03%) | 3/11549 (0.03%) | 1175/11549 (10.17%) | 58/11549 (0.50%) | 6.61616 | 0.0808236 |
| IU-Xray · finding | 608 | 6352 | 0.000706977 | 0/6352 (0.00%) | 75/6352 (1.18%) | 0/6352 (0.00%) | 0/6352 (0.00%) | 818/6352 (12.88%) | 616/6352 (9.70%) | 10.8683 | 1.42925 |
| SkinCon · finding | 2360 | 18576 | 0.0122991 | 8/18576 (0.04%) | 290/18576 (1.56%) | 5/18576 (0.03%) | 5/18576 (0.03%) | 2982/18576 (16.05%) | 1639/18576 (8.82%) | 7.23423 | 0.285943 |
| First diagnosis · absent | 305 | 8476 | 0.0120001 | 3/8476 (0.04%) | 244/8476 (2.88%) | 3/8476 (0.04%) | 3/8476 (0.04%) | 7627/8476 (89.98%) | 2762/8476 (32.59%) | 0.0631905 | 0.119118 |
| First diagnosis · early | 320 | 5899 | 0.0217557 | 3/5899 (0.05%) | 216/5899 (3.66%) | 3/5899 (0.05%) | 3/5899 (0.05%) | 5283/5899 (89.56%) | 1733/5899 (29.38%) | 0.0403684 | 0.160061 |
| First diagnosis · late | 319 | 6004 | 0.00693361 | 3/6004 (0.05%) | 169/6004 (2.81%) | 2/6004 (0.03%) | 2/6004 (0.03%) | 5241/6004 (87.29%) | 2091/6004 (34.83%) | 0.134106 | 0.154474 |
| First diagnosis · present | 145 | 3427 | 0.0199165 | 3/3427 (0.09%) | 141/3427 (4.11%) | 2/3427 (0.06%) | 2/3427 (0.06%) | 2897/3427 (84.53%) | 1062/3427 (30.99%) | 0.148147 | 0.251536 |
| direction · local | 4737 | 47891 | 0.018587 | 25/47891 (0.05%) | 917/47891 (1.91%) | 13/47891 (0.03%) | 13/47891 (0.03%) | 15010/47891 (31.34%) | 5697/47891 (11.90%) | 5.86483 | 0.359048 |
| direction · other_projected | 1 | 1 | 0.00668258 | 0/1 (0.00%) | 0/1 (0.00%) | 0/1 (0.00%) | 0/1 (0.00%) | 1/1 (100.00%) | 0/1 (0.00%) | -0.119789 | 0.0129726 |
| direction · prevalence_only | 50 | 488 | 4.93577e-05 | 0/488 (0.00%) | 0/488 (0.00%) | 0/488 (0.00%) | 0/488 (0.00%) | 488/488 (100.00%) | 440/488 (90.16%) | -0.00139248 | 0.000330648 |
| Binary direct · absent | 3271 | 27238 | 0.0135487 | 10/27238 (0.04%) | 288/27238 (1.06%) | 6/27238 (0.02%) | 6/27238 (0.02%) | 3318/27238 (12.18%) | 1645/27238 (6.04%) | 8.26284 | 0.43653 |
| Binary direct · early | 2343 | 18151 | 0.0244317 | 10/18151 (0.06%) | 240/18151 (1.32%) | 2/18151 (0.01%) | 2/18151 (0.01%) | 3180/18151 (17.52%) | 1184/18151 (6.52%) | 5.39413 | 0.245007 |
| Binary direct · late | 2309 | 18326 | 0.0151019 | 9/18326 (0.05%) | 292/18326 (1.59%) | 6/18326 (0.03%) | 6/18326 (0.03%) | 1795/18326 (9.79%) | 1129/18326 (6.16%) | 9.92685 | 0.593504 |
| Binary direct · present | 1190 | 9239 | 0.0380102 | 9/9239 (0.10%) | 244/9239 (2.64%) | 2/9239 (0.02%) | 2/9239 (0.02%) | 1657/9239 (17.93%) | 668/9239 (7.23%) | 5.92762 | 0.371629 |

The pre-binding updates contain no pairs. The two CPU passes verified rank digests, route totals and the original update statistics. The diagnostic is conditional on sampled correct responses with an assigned placebo. No aggregate estimates performance on unselected responses. Training snapshot audit f5966601e174f64ad18698a79ce35c678bba93ee4717b5dc52403f7691f1c43a. Rank receipts 7e78d1709e27b62fb6e638036d9d561efd88ce82d00e99ed4009f5b81114a038. Diagnostic 78b795481392e70ca0cd823fc75b24751a901d10ff61c6366eac55e7e1019b4d. Program bd80782dde1a18796de2a135ef4cdddda64c3e81f3921f18013822e519867882.

## Bind the fixed Qwen3.5-9B endpoint to the screened development prompts · 2026-12-25T16:23:34Z

Two CPU checks linked the step-600 Qwen3.5-9B CausalDDx-CFBind-only adapter to the original development questions and the three registered view permutations. No responses or targets enter this binding. Its SHA-256 is 3673dd8cf43f3bf48d2e29a4625c46e50bf8b58837926b253a8a685fd3544261. The archived controls need no further inference.

## Distinguish citation selection from diagnostic span fallback · 2026-12-25T16:23:50Z

The reader selects the cited finding even when the process coefficient is zero. A calibrated score above zero can influence this selection. No observation earned a positive process reward, and no generated answer was attenuated by a faithfulness gate. We report nonpositive citation candidates and direct diagnostic fallbacks separately. The scores describe training coverage and provide no ground truth about a claim.

We checked all 4,800 rank receipts over 307,200 sampled answers against the signed training digests. For every assignment we reconstructed the nonduplicate candidates, tested whether any calibrated score exceeded zero and checked the selected maximum by information weight and then score. The original rule permits either assertion polarity. We retained every assigned pair. The denominator for selecting a citation includes direct binary questions. The denominator for diagnostic span fallback includes only eligible diagnostic pairs.

| Backbone | Parsed observations | Scored observations | Bound pairs | Positive candidate | None positive | None positive % | Diagnosis pairs | Direct diagnostic fallback |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B | 253145 | 253144 | 51075 | 41418 | 9657 | 18.91 | 11485 | 0 |
| Qwen3.5-9B | 244226 | 244225 | 48380 | 43835 | 4545 | 9.39 | 11903 | 0 |

Percentages below use the indicated route and the sign of the cited assertion. The sign describes presence or absence. It does not describe the calibrated score.

| Backbone | Route | Cited sign | Pairs | None positive | None positive % |
| --- | --- | --- | ---: | ---: | ---: |
| MedGemma-4B | First diagnosis | absent | 9043 | 518 | 5.73 |
| MedGemma-4B | First diagnosis | present | 2442 | 992 | 40.62 |
| MedGemma-4B | Direct binary | absent | 30292 | 6050 | 19.97 |
| MedGemma-4B | Direct binary | present | 9298 | 2097 | 22.55 |
| Qwen3.5-9B | First diagnosis | absent | 8476 | 155 | 1.83 |
| Qwen3.5-9B | First diagnosis | present | 3427 | 240 | 7.00 |
| Qwen3.5-9B | Direct binary | absent | 27238 | 2287 | 8.40 |
| Qwen3.5-9B | Direct binary | present | 9239 | 1863 | 20.16 |

Derm1M nominations have no placebo and contribute zero bound pairs. Their counts stay separate.

| Backbone | Training source | Nominations | None positive | Bound pairs |
| --- | --- | ---: | ---: | ---: |
| MedGemma-4B | Derm1M | 40898 | 14352 | 0 |
| MedGemma-4B | Derm7pt | 23443 | 6689 | 23443 |
| MedGemma-4B | IU-Xray | 7068 | 500 | 7068 |
| MedGemma-4B | SkinCon | 20564 | 2468 | 20564 |
| Qwen3.5-9B | Derm1M | 37722 | 9576 | 0 |
| Qwen3.5-9B | Derm7pt | 23452 | 2804 | 23452 |
| Qwen3.5-9B | IU-Xray | 6352 | 232 | 6352 |
| Qwen3.5-9B | SkinCon | 18576 | 1509 | 18576 |

The gap columns count signed observations parsed without a scored evidence record. We retain all discrepancies. Saved receipts cannot identify the unique cause of a missing score.


| Backbone | Updates with gaps | Observations without scores | Malformed answers on affected updates | Length cap hits on affected updates | Bound pairs on affected updates |
| --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B | 1 | 1 | 0 | 0 | 0 |
| Qwen3.5-9B | 1 | 1 | 0 | 0 | 123 |

The nonpositive-candidate check follows the [December 25 review](../AUDITS/EXTERNAL_AUDIT_REPORT_1225.md). It uses only training outputs. No model, run, threshold or metric was selected. Implementation follows the training parser in causalddx/rl/interventions.py, weighting in causalddx/rl/reader.py and independent receipts in scripts/audit_reader_training.py. Two CPU replays matched the same aggregate digest 581f18c7d6dd9c99db9b6a3ef922ce5e925bf05d66499e5295269725743391b4. Replay program a803b06ad184967302bd883f68341fa51eab19a2ce2e1ad27be2ea4a3245c257.

## How closely do the sampled training responses match? · 2026-12-25T16:23:57Z

All eight runs used the same ordered 19,200 prompt occurrences with eight responses each. Within each backbone, the initial supervised adapter, sampling temperature, seed and prompt order matched. This checks the inputs. Repeated sampling can yield different token sequences before the first binding update. The training logs cannot identify the source of a given discrepancy.

Across the warmup, the last column sums absolute differences in the number of correct responses within each update. This is a lower bound on how many paired correctness flags differ. Equal counts can hide opposite changes.

| Backbone | Training comparison | Warmup steps | Slots | Left correct | Right correct | Steps with different correct counts | Steps with different token totals | Minimum different correctness flags |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B | Outcome-GRPO vs CausalDDx-CFBind-only | 150 | 38400 | 29269 | 29270 | 116 | 150 | 213 |
| MedGemma-4B | CausalDDx-GRPO-only vs CausalDDx | 150 | 38400 | 29203 | 29256 | 123 | 150 | 345 |
| Qwen3.5-9B | Outcome-GRPO vs CausalDDx-CFBind-only | 200 | 51200 | 41569 | 41614 | 140 | 200 | 275 |
| Qwen3.5-9B | CausalDDx-GRPO-only vs CausalDDx | 200 | 51200 | 41582 | 41600 | 148 | 198 | 242 |

Each saved queue contains the responses for the next update. We compared exact generated token sequences within a prompt, first at the same position and then matching duplicates with their multiplicity while allowing the eight positions to permute. An identical group has the same eight sequences under that matching rule. These three common checkpoints give snapshots of overlap, without estimating the rate in unsaved batches. Qwen update 201 consumes responses generated from snapshot 199 before binding. The optimizer first applies the binding objective at 201.

| Backbone | Training comparison | Update | Generating snapshot | Binding exposure | Same slot of 256 | Allowing reordering of 256 | Identical groups of 32 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B | Outcome-GRPO vs CausalDDx-CFBind-only | 4 | 2 | before | 248 | 248 | 26 |
| MedGemma-4B | Outcome-GRPO vs CausalDDx-CFBind-only | 201 | 199 | after | 218 | 219 | 16 |
| MedGemma-4B | Outcome-GRPO vs CausalDDx-CFBind-only | 401 | 399 | after | 231 | 231 | 18 |
| MedGemma-4B | CausalDDx-GRPO-only vs CausalDDx | 4 | 2 | before | 248 | 248 | 24 |
| MedGemma-4B | CausalDDx-GRPO-only vs CausalDDx | 201 | 199 | after | 176 | 177 | 12 |
| MedGemma-4B | CausalDDx-GRPO-only vs CausalDDx | 401 | 399 | after | 180 | 186 | 12 |
| Qwen3.5-9B | Outcome-GRPO vs CausalDDx-CFBind-only | 4 | 2 | before | 249 | 249 | 26 |
| Qwen3.5-9B | Outcome-GRPO vs CausalDDx-CFBind-only | 201 | 199 | before | 233 | 233 | 21 |
| Qwen3.5-9B | Outcome-GRPO vs CausalDDx-CFBind-only | 401 | 399 | after | 227 | 228 | 18 |
| Qwen3.5-9B | CausalDDx-GRPO-only vs CausalDDx | 4 | 2 | before | 250 | 250 | 26 |
| Qwen3.5-9B | CausalDDx-GRPO-only vs CausalDDx | 201 | 199 | before | 236 | 237 | 20 |
| Qwen3.5-9B | CausalDDx-GRPO-only vs CausalDDx | 401 | 399 | after | 229 | 229 | 18 |

For the rows with the process reward enabled, MedGemma changes its process weight and unmapped information weight as well. No difference here estimates an isolated loss effect. The paired clinical intervals capture resampling of evaluation clusters for the trained policies. They do not quantify variation across independent training seeds.

This exploratory audit used signed training traces only. We verified all 96 pending shards against prompt order, generated token count, length caps and distinct sequence counts. Historical queue fingerprints were recorded for this review. Two CPU passes agreed on both the reference set and the complete audit. Source c472160b00053bee61291dc4088beaf6d3afbbe4. Reference 7efed26437ab84e0160355134623bfbd125df2e694a25a05936cb654ca81f923. Complete d2d73c60bfec78f7ede31a68e22bbc0c0b5af3d17ed434380cc723aa804a0d9e.

## Check selected diagnosis citations against the seven training annotations · 2026-12-25T16:24:23Z

We reconstructed the single selected finding in each bound Derm7pt diagnosis response. We checked the repeat flag, priority for a score above zero, information weight, score tie and seeded tie break before consulting seven explicit training annotations per lesion. A positive reader score and an assertion that a finding is present have different meanings. A score can be positive for an assertion of absence. A nonpositive selected score means that no nonduplicate candidate scored above zero.

This exploratory training analysis followed inspection of the early MedGemma logs. The two policies in each comparison use the same warmup, binding coefficient, starting adapter, prompt order and unmapped weight. The full policy adds a bundle of process supervision, risk adjustments and gating. Both policies learned from the same training set. No held-out targets, model choices or threshold changes enter this check.

| Backbone | Policy | First active step | Responses | Correct | Bound | First diagnosis | No positive score | Conflicting repeat |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B | CausalDDx-CFBind-only | 151 | 14400 | 11485 | 11485 | 11485 | 1510 | 0 |
| MedGemma-4B | CausalDDx | 151 | 14400 | 11374 | 11374 | 11374 | 568 | 0 |
| Qwen3.5-9B | CausalDDx-CFBind-only | 201 | 12800 | 11903 | 11903 | 11903 | 395 | 0 |
| Qwen3.5-9B | CausalDDx | 201 | 12800 | 11824 | 11824 | 11824 | 239 | 1 |

Counts below weight each bound response once. Support requires the selected sign to agree with a recorded training label. An unlisted concept stays unknown. Conflicting repeats remain in the counts under the selected first sign. These tables concern selected diagnostic citations only. Direct binary answers, other volunteered mentions and unassigned responses are outside this particular denominator.

| Backbone | Policy | Selected sign | Reader score | Bound | Supported | Contradicted | Unknown |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| MedGemma-4B | CausalDDx-CFBind-only | present | > 0 | 1450 | 1123 | 325 | 2 |
| MedGemma-4B | CausalDDx-CFBind-only | present | ≤ 0 | 992 | 445 | 547 | 0 |
| MedGemma-4B | CausalDDx-CFBind-only | absent | > 0 | 8525 | 8172 | 291 | 62 |
| MedGemma-4B | CausalDDx-CFBind-only | absent | ≤ 0 | 518 | 337 | 151 | 30 |
| MedGemma-4B | CausalDDx | present | > 0 | 1742 | 1405 | 319 | 18 |
| MedGemma-4B | CausalDDx | present | ≤ 0 | 505 | 230 | 274 | 1 |
| MedGemma-4B | CausalDDx | absent | > 0 | 9064 | 8576 | 348 | 140 |
| MedGemma-4B | CausalDDx | absent | ≤ 0 | 63 | 53 | 7 | 3 |
| Qwen3.5-9B | CausalDDx-CFBind-only | present | > 0 | 3187 | 3026 | 160 | 1 |
| Qwen3.5-9B | CausalDDx-CFBind-only | present | ≤ 0 | 240 | 175 | 65 | 0 |
| Qwen3.5-9B | CausalDDx-CFBind-only | absent | > 0 | 8321 | 8047 | 274 | 0 |
| Qwen3.5-9B | CausalDDx-CFBind-only | absent | ≤ 0 | 155 | 99 | 56 | 0 |
| Qwen3.5-9B | CausalDDx | present | > 0 | 3348 | 3167 | 178 | 3 |
| Qwen3.5-9B | CausalDDx | present | ≤ 0 | 130 | 111 | 19 | 0 |
| Qwen3.5-9B | CausalDDx | absent | > 0 | 8237 | 7871 | 365 | 1 |
| Qwen3.5-9B | CausalDDx | absent | ≤ 0 | 109 | 68 | 41 | 0 |

The next table uses all scheduled training diagnosis responses after warmup. Each of 341 lesions receives equal weight after averaging over its repeated appearances and eight samples per appearance. An incorrect or unassigned response contributes zero to every selected-finding column. The six sign and annotation rows partition the bound responses. No positive score and conflicting repeat can overlap those rows.

Pointwise 95% descriptive intervals resample the same training lesions in each policy, stratified by the five diagnosis classes, with 10,000 draws at seed 2027. Direct resampling and frequency weighting agreed on every draw. Training trajectories share optimizer history across cases. These summaries describe variation within the training traces and do not estimate clinical performance, generalization to new lesions or variability across training runs.

| Backbone | Training event | CausalDDx-CFBind-only % | CausalDDx % | Full minus binding only in pp |
| --- | --- | ---: | ---: | ---: |
| MedGemma-4B | Diagnosis correct | 82.81 | 81.63 | -1.18 [-2.85, +0.46] |
| MedGemma-4B | Bound diagnosis | 82.81 | 81.63 | -1.18 [-2.85, +0.46] |
| MedGemma-4B | No positive score | 10.19 | 3.31 | -6.88 [-8.20, -5.61] |
| MedGemma-4B | Opposite sign in a repeat | 0.00 | 0.00 | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Present · supported | 10.39 | 9.71 | -0.68 [-2.07, +0.71] |
| MedGemma-4B | Present · contradicted | 5.36 | 3.34 | -2.02 [-3.10, -0.92] |
| MedGemma-4B | Present · unknown | 0.02 | 0.14 | +0.13 [+0.06, +0.21] |
| MedGemma-4B | Absent · supported | 62.67 | 64.29 | +1.63 [-0.42, +3.64] |
| MedGemma-4B | Absent · contradicted | 3.66 | 3.04 | -0.62 [-1.76, +0.54] |
| MedGemma-4B | Absent · unknown | 0.72 | 1.10 | +0.39 [+0.15, +0.63] |
| Qwen3.5-9B | Diagnosis correct | 93.27 | 92.87 | -0.40 [-1.51, +0.61] |
| Qwen3.5-9B | Bound diagnosis | 93.27 | 92.87 | -0.40 [-1.51, +0.61] |
| Qwen3.5-9B | No positive score | 2.93 | 1.85 | -1.08 [-1.57, -0.62] |
| Qwen3.5-9B | Opposite sign in a repeat | 0.00 | 0.01 | +0.01 [+0.00, +0.02] |
| Qwen3.5-9B | Present · supported | 23.66 | 23.52 | -0.14 [-1.11, +0.77] |
| Qwen3.5-9B | Present · contradicted | 1.45 | 1.23 | -0.22 [-0.58, +0.17] |
| Qwen3.5-9B | Present · unknown | 0.01 | 0.02 | +0.01 [+0.00, +0.03] |
| Qwen3.5-9B | Absent · supported | 65.19 | 64.23 | -0.96 [-2.18, +0.29] |
| Qwen3.5-9B | Absent · contradicted | 2.97 | 3.87 | +0.90 [+0.17, +1.70] |
| Qwen3.5-9B | Absent · unknown | 0.00 | 0.01 | +0.01 [+0.00, +0.03] |

Independent checks used 25 synthetic tests, two reference passes and two complete passes. Code c797f6cc478d4435a341790573f01d8d6b2c777f. Training labels 8b412c48d0d274d8258e9dc4e712af1ffb03e457f5dba0e3ebb4fd8f00025a39. Earlier training traces 07eb2ab5c7bc72c9f43028fee3a7e8c173b0325b5433e8da3797e7aac4bead95. Combined aggregate 65e726e465fd7c9db690a5bd6831df83c9f8efab9b8f7b3197180f8459dfa0c9.

## Check the fixed training and development inputs for Qwen3.5-9B · 2026-12-25T16:24:45Z

Both CPU passes confirm the step-600 Qwen3.5-9B CausalDDx-CFBind-only adapter matches the one bound for screened development. The archived training and validation controls have matching step-600 weights, with their original cases and prompts intact. Binding a195e9c0b09cb9d42616cb26f5a1663c66c789a1876d68cd22dc83e01a00c187.

## Seal development responses before joining targets · 2026-12-25T16:41:09Z

We verified 12,674 first structured responses across 52 shards on the two fixed endpoints. Each generated 1,840 original answers and 4,497 answers with a within-case image change. All twelve workers completed under the guard. Two CPU passes verified the prompt hashes, the original token counts and the archived controls. Response seal 3570bf0905cd05643221ad26aed3baeb45a510e36ee3264b8f63a9fa3bfc2024.

## Compare screened development answers and changes under paired view perturbations · 2026-12-25T16:42:18Z

The two fixed CausalDDx-CFBind-only endpoints answered the screened development questions. We recomputed all three archived controls and verified 252 estimates and paired differences across both backbones. The maximum absolute discrepancy between the two CPU implementations was 1.1e-16. The development comparisons have no role in model or checkpoint selection.

The diagnosis columns give BAcc and melanoma sensitivity. The finding columns give positive F1 and negative specificity. Scores are percentages. Differences are percentage points. Brackets give marginal 95% intervals from 10,000 paired stratified case bootstrap draws at seed 2027, with seven checklist items kept together for each lesion. The same 176 lesions appear in both paired-view Derm7pt subsets. The full set contains five more lesions with repeated views. The fold has 301 SkinCon questions on seen concepts and 91 IU-Xray questions, including only 13 positive findings. The intervals have no multiplicity correction.

The original comparisons use the first structured answer. Invalid answers count as errors. The view checks use the same 1,499 distinct-view questions within each new adapter. A gain is a previously wrong answer becoming correct. A loss is the reverse. Changed counts include switches between two wrong answers. Repetition alters the evidence and the input distribution. The checks cannot distinguish these effects or attribute a view response to a training term.

### MedGemma-4B on original development prompts

| Panel | Policy | Questions | Invalid | BAcc or Pos F1 | Melanoma sens. or Neg. Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Derm7pt | Outcome-GRPO | 181 | 0 | 60.58 [54.12, 67.92] | 51.79 [39.29, 64.29] |
| Derm7pt | CausalDDx-GRPO-only | 181 | 0 | 61.92 [53.08, 70.36] | 62.50 [50.00, 75.00] |
| Derm7pt | CausalDDx | 181 | 1 | 56.01 [46.14, 66.07] | 66.07 [53.57, 78.57] |
| Derm7pt | CausalDDx-CFBind-only | 181 | 0 | 55.97 [46.27, 65.65] | 60.71 [48.21, 73.21] |
| Derm7pt findings | Outcome-GRPO | 1,267 | 0 | 52.56 [47.35, 57.40] | 88.37 [85.62, 90.93] |
| Derm7pt findings | CausalDDx-GRPO-only | 1,267 | 0 | 50.77 [45.05, 56.15] | 89.56 [86.88, 92.00] |
| Derm7pt findings | CausalDDx | 1,267 | 0 | 44.24 [38.40, 49.57] | 91.28 [88.75, 93.57] |
| Derm7pt findings | CausalDDx-CFBind-only | 1,267 | 0 | 43.60 [38.00, 48.79] | 94.29 [92.45, 95.97] |
| SkinCon seen | Outcome-GRPO | 301 | 0 | 87.36 [83.33, 91.24] | 88.96 [84.05, 93.25] |
| SkinCon seen | CausalDDx-GRPO-only | 301 | 0 | 88.00 [83.94, 91.81] | 90.18 [85.28, 94.48] |
| SkinCon seen | CausalDDx | 301 | 0 | 86.64 [82.44, 90.58] | 88.34 [83.44, 93.25] |
| SkinCon seen | CausalDDx-CFBind-only | 301 | 0 | 87.27 [83.09, 91.11] | 89.57 [84.66, 93.87] |
| IU-Xray | Outcome-GRPO | 91 | 0 | 88.00 [72.73, 100.00] | 98.72 [96.15, 100.00] |
| IU-Xray | CausalDDx-GRPO-only | 91 | 0 | 88.00 [72.73, 100.00] | 98.72 [96.15, 100.00] |
| IU-Xray | CausalDDx | 91 | 0 | 88.00 [72.73, 100.00] | 98.72 [96.15, 100.00] |
| IU-Xray | CausalDDx-CFBind-only | 91 | 0 | 88.00 [72.73, 100.00] | 98.72 [96.15, 100.00] |
| Derm7pt, paired views | Outcome-GRPO | 176 | 0 | 62.69 [56.12, 70.02] | 53.70 [40.74, 66.67] |
| Derm7pt, paired views | CausalDDx-GRPO-only | 176 | 0 | 64.53 [55.83, 72.89] | 64.81 [51.85, 77.78] |
| Derm7pt, paired views | CausalDDx | 176 | 1 | 58.51 [48.57, 68.48] | 68.52 [55.56, 81.48] |
| Derm7pt, paired views | CausalDDx-CFBind-only | 176 | 0 | 58.00 [48.11, 67.59] | 62.96 [50.00, 75.93] |
| Derm7pt findings, paired views | Outcome-GRPO | 1,232 | 0 | 53.31 [48.06, 58.11] | 88.79 [86.02, 91.39] |
| Derm7pt findings, paired views | CausalDDx-GRPO-only | 1,232 | 0 | 51.67 [45.89, 57.05] | 89.90 [87.24, 92.35] |
| Derm7pt findings, paired views | CausalDDx | 1,232 | 0 | 44.87 [38.89, 50.18] | 91.45 [88.91, 93.81] |
| Derm7pt findings, paired views | CausalDDx-CFBind-only | 1,232 | 0 | 44.17 [38.46, 49.28] | 94.45 [92.60, 96.16] |

### MedGemma-4B paired changes for CausalDDx-CFBind-only minus each control

| Panel | Control | Changed | Gained | Lost | Δ BAcc or Pos F1 | Δ melanoma sens. or Neg. Spec. |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Outcome-GRPO | 20 | 10 | 7 | -4.61 [-12.89, 2.40] | +8.93 [0.00, 17.86] |
| Derm7pt | CausalDDx-GRPO-only | 15 | 5 | 7 | -5.94 [-12.99, -0.55] | -1.79 [-7.14, 3.57] |
| Derm7pt | CausalDDx | 16 | 6 | 7 | -0.03 [-6.04, 7.08] | -5.36 [-12.50, 0.00] |
| Derm7pt findings | Outcome-GRPO | 107 | 56 | 51 | -8.96 [-12.61, -5.37] | +5.92 [4.21, 7.78] |
| Derm7pt findings | CausalDDx-GRPO-only | 111 | 58 | 53 | -7.17 [-11.28, -3.23] | +4.74 [2.85, 6.77] |
| Derm7pt findings | CausalDDx | 68 | 43 | 25 | -0.64 [-3.90, 2.69] | +3.01 [1.54, 4.69] |
| SkinCon seen | Outcome-GRPO | 4 | 2 | 2 | -0.09 [-1.68, 1.44] | +0.61 [0.00, 1.84] |
| SkinCon seen | CausalDDx-GRPO-only | 6 | 2 | 4 | -0.73 [-2.59, 1.04] | -0.61 [-2.47, 1.23] |
| SkinCon seen | CausalDDx | 2 | 2 | 0 | +0.63 [0.00, 1.60] | +1.23 [0.00, 3.07] |
| IU-Xray | Outcome-GRPO | 0 | 0 | 0 | +0.00 [0.00, 0.00] | +0.00 [0.00, 0.00] |
| IU-Xray | CausalDDx-GRPO-only | 0 | 0 | 0 | +0.00 [0.00, 0.00] | +0.00 [0.00, 0.00] |
| IU-Xray | CausalDDx | 0 | 0 | 0 | +0.00 [0.00, 0.00] | +0.00 [0.00, 0.00] |
| Derm7pt, paired views | Outcome-GRPO | 19 | 10 | 7 | -4.69 [-12.90, 2.53] | +9.26 [0.00, 18.52] |
| Derm7pt, paired views | CausalDDx-GRPO-only | 14 | 5 | 7 | -6.53 [-13.74, -0.80] | -1.85 [-7.41, 3.70] |
| Derm7pt, paired views | CausalDDx | 15 | 6 | 7 | -0.50 [-6.97, 6.80] | -5.56 [-12.96, 0.00] |
| Derm7pt findings, paired views | Outcome-GRPO | 102 | 52 | 50 | -9.14 [-12.91, -5.52] | +5.66 [3.99, 7.57] |
| Derm7pt findings, paired views | CausalDDx-GRPO-only | 108 | 55 | 53 | -7.50 [-11.74, -3.49] | +4.55 [2.67, 6.58] |
| Derm7pt findings, paired views | CausalDDx | 67 | 42 | 25 | -0.70 [-4.07, 2.77] | +3.00 [1.53, 4.74] |

### MedGemma-4B within-case changes for CausalDDx-CFBind-only

Each contrast subtracts the original paired views. The image count, prompt and adapter stay fixed.

| Panel | Input change | Questions | Invalid after change | Changed | Gained | Lost | Δ BAcc or Pos F1 | Δ melanoma sens. or Neg. Spec. |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt, paired views | Reverse order | 176 | 0 | 25 | 8 | 13 | -0.44 [-10.12, 9.89] | -20.37 [-31.48, -9.26] |
| Derm7pt, paired views | Repeat first view | 176 | 0 | 51 | 11 | 30 | -12.08 [-22.02, -1.30] | -44.44 [-57.41, -31.48] |
| Derm7pt, paired views | Repeat second view | 176 | 0 | 24 | 4 | 17 | -9.65 [-18.89, -1.51] | -1.85 [-9.26, 5.56] |
| Derm7pt findings, paired views | Reverse order | 1,232 | 0 | 67 | 26 | 41 | -11.46 [-15.80, -7.27] | +2.55 [1.30, 4.01] |
| Derm7pt findings, paired views | Repeat first view | 1,232 | 0 | 137 | 42 | 95 | -35.74 [-41.68, -29.57] | +4.44 [2.85, 6.15] |
| Derm7pt findings, paired views | Repeat second view | 1,232 | 0 | 32 | 14 | 18 | +0.09 [-1.98, 2.23] | -0.67 [-1.72, 0.34] |
| IU-Xray | Reverse order | 91 | 0 | 1 | 1 | 0 | +3.67 [0.00, 10.29] | +1.28 [0.00, 3.85] |
| IU-Xray | Repeat first view | 91 | 0 | 2 | 1 | 1 | +0.00 [-10.03, 10.19] | +0.00 [-3.85, 3.85] |
| IU-Xray | Repeat second view | 91 | 0 | 0 | 0 | 0 | +0.00 [0.00, 0.00] | +0.00 [0.00, 0.00] |

### Qwen3.5-9B on original development prompts

| Panel | Policy | Questions | Invalid | BAcc or Pos F1 | Melanoma sens. or Neg. Spec. |
| --- | --- | ---: | ---: | ---: | ---: |
| Derm7pt | Outcome-GRPO | 181 | 0 | 61.30 [51.40, 71.33] | 57.14 [44.64, 69.64] |
| Derm7pt | CausalDDx-GRPO-only | 181 | 0 | 56.79 [47.89, 65.29] | 60.71 [48.21, 73.21] |
| Derm7pt | CausalDDx | 181 | 0 | 62.08 [51.17, 72.95] | 57.14 [44.64, 69.64] |
| Derm7pt | CausalDDx-CFBind-only | 181 | 0 | 62.73 [52.73, 72.76] | 51.79 [39.29, 64.29] |
| Derm7pt findings | Outcome-GRPO | 1,267 | 0 | 64.15 [59.74, 68.39] | 88.05 [85.64, 90.33] |
| Derm7pt findings | CausalDDx-GRPO-only | 1,267 | 0 | 58.64 [53.36, 63.60] | 92.79 [90.80, 94.66] |
| Derm7pt findings | CausalDDx | 1,267 | 0 | 62.06 [57.19, 66.56] | 90.20 [88.12, 92.19] |
| Derm7pt findings | CausalDDx-CFBind-only | 1,267 | 0 | 62.83 [58.33, 67.13] | 88.91 [86.60, 91.07] |
| SkinCon seen | Outcome-GRPO | 301 | 0 | 88.57 [84.67, 92.20] | 88.96 [84.05, 93.25] |
| SkinCon seen | CausalDDx-GRPO-only | 301 | 0 | 89.05 [85.19, 92.70] | 91.41 [87.12, 95.71] |
| SkinCon seen | CausalDDx | 301 | 0 | 89.68 [86.02, 93.14] | 89.57 [84.66, 93.87] |
| SkinCon seen | CausalDDx-CFBind-only | 301 | 0 | 89.36 [85.71, 92.86] | 88.96 [84.05, 93.25] |
| IU-Xray | Outcome-GRPO | 91 | 0 | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] |
| IU-Xray | CausalDDx-GRPO-only | 91 | 0 | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] |
| IU-Xray | CausalDDx | 91 | 0 | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] |
| IU-Xray | CausalDDx-CFBind-only | 91 | 0 | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] |
| Derm7pt, paired views | Outcome-GRPO | 176 | 0 | 62.87 [52.79, 72.62] | 59.26 [46.30, 72.22] |
| Derm7pt, paired views | CausalDDx-GRPO-only | 176 | 0 | 58.67 [49.71, 67.30] | 62.96 [50.00, 75.93] |
| Derm7pt, paired views | CausalDDx | 176 | 0 | 62.12 [50.89, 72.88] | 59.26 [46.30, 72.22] |
| Derm7pt, paired views | CausalDDx-CFBind-only | 176 | 0 | 63.64 [53.36, 73.43] | 53.70 [40.74, 66.67] |
| Derm7pt findings, paired views | Outcome-GRPO | 1,232 | 0 | 64.71 [60.26, 68.81] | 88.24 [85.71, 90.54] |
| Derm7pt findings, paired views | CausalDDx-GRPO-only | 1,232 | 0 | 59.18 [53.86, 64.07] | 92.90 [90.83, 94.73] |
| Derm7pt findings, paired views | CausalDDx | 1,232 | 0 | 62.60 [57.64, 67.09] | 90.46 [88.23, 92.47] |
| Derm7pt findings, paired views | CausalDDx-CFBind-only | 1,232 | 0 | 63.38 [58.88, 67.57] | 89.12 [86.70, 91.39] |

### Qwen3.5-9B paired changes for CausalDDx-CFBind-only minus each control

| Panel | Control | Changed | Gained | Lost | Δ BAcc or Pos F1 | Δ melanoma sens. or Neg. Spec. |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Outcome-GRPO | 14 | 5 | 6 | +1.43 [-1.66, 4.87] | -5.36 [-12.50, 0.00] |
| Derm7pt | CausalDDx-GRPO-only | 21 | 11 | 5 | +5.94 [0.00, 13.08] | -8.93 [-17.86, -1.79] |
| Derm7pt | CausalDDx | 15 | 3 | 7 | +0.65 [-4.71, 7.37] | -5.36 [-12.50, 0.00] |
| Derm7pt findings | Outcome-GRPO | 42 | 20 | 22 | -1.31 [-3.57, 0.88] | +0.86 [-0.11, 1.86] |
| Derm7pt findings | CausalDDx-GRPO-only | 86 | 42 | 44 | +4.19 [1.08, 7.39] | -3.88 [-5.36, -2.49] |
| Derm7pt findings | CausalDDx | 51 | 24 | 27 | +0.77 [-1.65, 3.32] | -1.29 [-2.38, -0.32] |
| SkinCon seen | Outcome-GRPO | 4 | 3 | 1 | +0.79 [-0.53, 2.29] | +0.00 [-1.84, 1.84] |
| SkinCon seen | CausalDDx-GRPO-only | 8 | 4 | 4 | +0.31 [-1.60, 2.33] | -2.45 [-4.91, -0.61] |
| SkinCon seen | CausalDDx | 1 | 0 | 1 | -0.32 [-0.98, 0.00] | -0.61 [-1.84, 0.00] |
| IU-Xray | Outcome-GRPO | 0 | 0 | 0 | +0.00 [0.00, 0.00] | +0.00 [0.00, 0.00] |
| IU-Xray | CausalDDx-GRPO-only | 0 | 0 | 0 | +0.00 [0.00, 0.00] | +0.00 [0.00, 0.00] |
| IU-Xray | CausalDDx | 0 | 0 | 0 | +0.00 [0.00, 0.00] | +0.00 [0.00, 0.00] |
| Derm7pt, paired views | Outcome-GRPO | 13 | 4 | 6 | +0.77 [-2.08, 4.15] | -5.56 [-12.96, 0.00] |
| Derm7pt, paired views | CausalDDx-GRPO-only | 20 | 10 | 5 | +4.97 [-0.67, 11.84] | -9.26 [-16.67, -1.85] |
| Derm7pt, paired views | CausalDDx | 14 | 3 | 6 | +1.52 [-3.90, 8.21] | -5.56 [-12.96, 0.00] |
| Derm7pt findings, paired views | Outcome-GRPO | 40 | 19 | 21 | -1.33 [-3.66, 0.89] | +0.89 [0.00, 1.87] |
| Derm7pt findings, paired views | CausalDDx-GRPO-only | 83 | 41 | 42 | +4.20 [1.08, 7.53] | -3.77 [-5.29, -2.37] |
| Derm7pt findings, paired views | CausalDDx | 51 | 24 | 27 | +0.77 [-1.64, 3.43] | -1.33 [-2.42, -0.33] |

### Qwen3.5-9B within-case changes for CausalDDx-CFBind-only

Each contrast subtracts the original paired views. The image count, prompt and adapter stay fixed.

| Panel | Input change | Questions | Invalid after change | Changed | Gained | Lost | Δ BAcc or Pos F1 | Δ melanoma sens. or Neg. Spec. |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt, paired views | Reverse order | 176 | 0 | 41 | 12 | 21 | -2.34 [-12.93, 8.04] | -27.78 [-42.59, -12.96] |
| Derm7pt, paired views | Repeat first view | 176 | 0 | 71 | 13 | 43 | -19.61 [-32.73, -5.43] | -50.00 [-62.96, -37.04] |
| Derm7pt, paired views | Repeat second view | 176 | 0 | 19 | 4 | 13 | -3.77 [-12.20, 4.81] | -5.56 [-14.81, 3.70] |
| Derm7pt findings, paired views | Reverse order | 1,232 | 0 | 126 | 57 | 69 | -6.59 [-11.08, -2.19] | +3.11 [1.42, 4.84] |
| Derm7pt findings, paired views | Repeat first view | 1,232 | 0 | 238 | 88 | 150 | -29.14 [-35.96, -22.55] | +6.77 [4.63, 9.01] |
| Derm7pt findings, paired views | Repeat second view | 1,232 | 0 | 62 | 32 | 30 | -0.51 [-3.20, 2.18] | +0.89 [-0.33, 2.10] |
| IU-Xray | Reverse order | 91 | 0 | 0 | 0 | 0 | +0.00 [0.00, 0.00] | +0.00 [0.00, 0.00] |
| IU-Xray | Repeat first view | 91 | 0 | 0 | 0 | 0 | +0.00 [0.00, 0.00] | +0.00 [0.00, 0.00] |
| IU-Xray | Repeat second view | 91 | 0 | 2 | 1 | 1 | +0.00 [-14.18, 14.18] | +0.00 [0.00, 0.00] |

No clinical or held-out comparisons entered this analysis. The development response seal is 3570bf0905cd05643221ad26aed3baeb45a510e36ee3264b8f63a9fa3bfc2024. The score digest is 3b0a8894d60ee715726028547608f621ef09747d5365c9900d29949be971742e.

## Verify fixed training traces and validation likelihood coverage · 2026-12-25T16:46:06Z

Two CPU passes verified the identity and coverage of 317 training traces and 6,998 validation option scores across the twelve workers. The three earlier arms were reused with no further inference. The seal dc4e72b5b2ceeb8b15860fda8ee6588237f20e12109ce3f200162f1d9d15f257 precedes joining validation targets.

## Check option order and output precision on fixed validation inputs · 2026-12-25T16:46:34Z

This exploratory numerical audit uses the step-600 CausalDDx-CFBind-only adapters and the fixed validation inputs. We did not use target labels or alter scores, weights or predictions. Each of the 181 Derm7pt questions occurs in all three text conditions. The 573 direct questions also include 301 SkinCon and 91 IU-Xray. Do not pool the conditions as distinct cases.

Reversing the candidate rows changes the batch order while keeping the text and image input fixed. We restore the original columns and use the first minimum to resolve ties. In a separate pass we first require exact reproduction of native scores. We then recompute only the output matrix product and optional bias in FP32, from the same BF16 hidden states with TF32 off. This measures sensitivity to that product. It cannot establish a gain or loss in accuracy.

### Shared first-token distribution

| Backbone | Change | Text source | Sets | Options | Sets with any score change | Initial ties | Top changes | Stable by bound | Mean abs. change | Maximum | Largest original gap among changes |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B | Reverse rows | Direct | 573 | 1689 | 0 | 1 | 0 | 573 | 0 | 0 | — |
| MedGemma-4B | Reverse rows | Outcome-GRPO | 181 | 905 | 0 | 3 | 0 | 181 | 0 | 0 | — |
| MedGemma-4B | Reverse rows | CausalDDx-GRPO-only | 181 | 905 | 0 | 4 | 0 | 181 | 0 | 0 | — |
| MedGemma-4B | FP32 head | Direct | 573 | 1689 | 573 | 1 | 0 | 570 | 0.0609601 | 0.488701 | — |
| MedGemma-4B | FP32 head | Outcome-GRPO | 181 | 905 | 181 | 3 | 3 | 177 | 0.087057 | 0.442238 | 4.88757e-06 |
| MedGemma-4B | FP32 head | CausalDDx-GRPO-only | 181 | 905 | 181 | 4 | 0 | 176 | 0.0904819 | 0.429079 | — |
| Qwen3.5-9B | Reverse rows | Direct | 573 | 1689 | 0 | 0 | 0 | 573 | 0 | 0 | — |
| Qwen3.5-9B | Reverse rows | Outcome-GRPO | 181 | 905 | 0 | 0 | 0 | 181 | 0 | 0 | — |
| Qwen3.5-9B | Reverse rows | CausalDDx-GRPO-only | 181 | 905 | 0 | 0 | 0 | 181 | 0 | 0 | — |
| Qwen3.5-9B | FP32 head | Direct | 573 | 1689 | 573 | 0 | 0 | 569 | 0.0358464 | 0.179824 | — |
| Qwen3.5-9B | FP32 head | Outcome-GRPO | 181 | 905 | 181 | 0 | 0 | 181 | 0.034946 | 0.147165 | — |
| Qwen3.5-9B | FP32 head | CausalDDx-GRPO-only | 181 | 905 | 181 | 0 | 0 | 180 | 0.0339686 | 0.166896 | — |

### Per-sequence first-token distribution

| Backbone | Change | Text source | Sets | Options | Sets with any score change | Initial ties | Top changes | Stable by bound | Mean abs. change | Maximum | Largest original gap among changes |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B | Reverse rows | Direct | 573 | 1689 | 0 | 1 | 0 | 573 | 0 | 0 | — |
| MedGemma-4B | Reverse rows | Outcome-GRPO | 181 | 905 | 0 | 3 | 0 | 181 | 0 | 0 | — |
| MedGemma-4B | Reverse rows | CausalDDx-GRPO-only | 181 | 905 | 0 | 4 | 0 | 181 | 0 | 0 | — |
| MedGemma-4B | FP32 head | Direct | 573 | 1689 | 573 | 1 | 0 | 570 | 0.0609601 | 0.488701 | — |
| MedGemma-4B | FP32 head | Outcome-GRPO | 181 | 905 | 181 | 3 | 3 | 177 | 0.087057 | 0.442238 | 4.88758e-06 |
| MedGemma-4B | FP32 head | CausalDDx-GRPO-only | 181 | 905 | 181 | 4 | 0 | 176 | 0.0904819 | 0.429079 | — |
| Qwen3.5-9B | Reverse rows | Direct | 573 | 1689 | 0 | 0 | 0 | 573 | 0 | 0 | — |
| Qwen3.5-9B | Reverse rows | Outcome-GRPO | 181 | 905 | 0 | 0 | 0 | 181 | 0 | 0 | — |
| Qwen3.5-9B | Reverse rows | CausalDDx-GRPO-only | 181 | 905 | 0 | 0 | 0 | 181 | 0 | 0 | — |
| Qwen3.5-9B | FP32 head | Direct | 573 | 1689 | 573 | 0 | 0 | 569 | 0.0358464 | 0.179825 | — |
| Qwen3.5-9B | FP32 head | Outcome-GRPO | 181 | 905 | 181 | 0 | 0 | 181 | 0.034946 | 0.147165 | — |
| Qwen3.5-9B | FP32 head | CausalDDx-GRPO-only | 181 | 905 | 181 | 0 | 0 | 180 | 0.0339686 | 0.166896 | — |

Absolute changes in sequence negative log-likelihood are in nats and averaged over options. Gap means the difference between the two smallest native losses within a candidate set. If this gap exceeds the lesser of twice the largest change and the sum of absolute changes in the set, with a 1e-12 tolerance, the measured perturbation cannot change the winner. Identical scores also preserve deterministic ties. The remaining sets may still keep the same winner.

Two CPU paths independently checked all lane receipts and agreed on all 144 summary fields. The second path also checked the gap bound for every set. The numerical analysis branch 92fc8d6ad0a88ce3ee2cd61505cc607436a18314 includes the executed worker code, independent checker and synthetic tests. The combined suite passed 74 tests. Archive digests are in STATE.json.

## Verify first answers for Qwen3.5-9B CausalDDx-CFBind-only · 2026-12-25T16:47:39Z

Qwen3.5-9B with CausalDDx-CFBind-only-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 953 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 259 | 29.87 | 14.95 | 22.27 | 10.89 | — | — |
| Derm7pt | structured | 395 | 0 | 75.19 | 61.06 | 58.25 | 55.45 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 75.19 | 61.06 | 58.25 | 55.45 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 80.69 | — | 54.50 | — | 87.46 | 61.36 |
| Derm7pt checklist | structured | 2765 | 0 | 81.30 | — | 54.40 | — | 89.06 | 61.22 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 81.30 | — | 54.40 | — | 89.06 | 61.22 |
| SkinCon | raw | 31008 | 0 | 92.67 | — | 31.38 | — | 93.15 | 60.24 |
| SkinCon | structured | 31008 | 0 | 93.17 | — | 33.09 | — | 93.76 | 61.59 |
| SkinCon | structured-closed-retry | 31008 | 0 | 93.17 | — | 33.09 | — | 93.76 | 61.59 |
| IU-Xray | raw | 607 | 0 | 98.19 | — | 61.09 | — | 99.46 | 88.66 |
| IU-Xray | structured | 607 | 0 | 98.19 | — | 58.79 | — | 99.64 | 88.42 |
| IU-Xray | structured-closed-retry | 607 | 0 | 98.19 | — | 58.79 | — | 99.64 | 88.42 |
| MedThinkVQA | raw | 720 | 631 | 5.56 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 43.19 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 43.19 | — | — | — | — | — |
| DDI | raw | 656 | 17 | 57.16 | 61.94 | 56.21 | 71.93 | — | — |
| DDI V–VI | raw | 207 | 12 | 53.14 | 53.50 | 50.68 | 54.17 | — | — |
| DDI | structured | 656 | 0 | 61.13 | 64.62 | 58.83 | 71.93 | — | — |
| DDI V–VI | structured | 207 | 0 | 58.94 | 58.73 | 54.29 | 58.33 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 61.13 | 64.62 | 58.83 | 71.93 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 58.94 | 58.73 | 54.29 | 58.33 | — | — |
| Fitzpatrick17k | raw | 3000 | 46 | 76.97 | 76.97 | 77.42 | 69.47 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 77.93 | 77.93 | 77.84 | 71.47 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 77.93 | 77.93 | 77.84 | 71.47 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter 2648b343b4799f9215e2134a59558f3ddf659e97ffa4038f4a47cc21d037fbc4. Prediction set 69e0f85bc21395b0fab73633a08c2e20f9ce7b09592f0b61afc1a1e781c4bdeb. Clinical replay d85fe3828523227f001051e935b5f6d468e8a616ba6c7b5ce94c8e71514b510c.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 2da5482fcec837dbce5439385f3aa9841853d20f3c4be827312f8ab172c0ea47 | 8bc1e5aa4cc1225f6060e3dcb1339dc90ae3d269a570cf370a857216680570de | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 1eaa7f5143b6fdfd6c5b98e6b70b8b1ed15128f934f61307e0499c7f1953cd0c | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 98d268d1563eea714662cb18f91af24b3dcc98a2e19620c23a139a1c1fdef49e | 3d2e8aa0f37b9cb9f4857b7a3458a31c7abe1fc0b281290b84a44448d0f838c4 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 292d1e9e0b6bfa5e053ed2dccde232b02b3c3e404a67b84509b822a7b277327a | e6919cfaae4e37e9ced945e7f299fad55d6af690fed573c760a107081fcd8c2a | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | 6d49b88bbf16f56bb79c00cb6fa4afd7ac662f5cb3f9998134620791e4d7ed5a | 8cc3dbc9f1cd1e8d6ad831a7ea4ad9d079a366ba896c1e07f5b9638b4b5f46f9 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | d80dde9d3a7a9b6f2c7a4b2b7be9c793a9c798e5a952b2bab83ddff67dbbc5f8 | 55b28eeef6b1b70899e3abe780918c5bacb6d5a58863ced0566ffcdec852cac5 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 182aa59ed5edd47bb3fcde8a2542b6f55bff86567b5bf3e41c14ac549317aff7 | d7ee108799c7309f90251658a0495206c9fe4b6b76435f0361f3ecd052b5876c | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Compare matched training interventions and validation likelihoods at fixed text prefixes · 2026-12-25T16:48:05Z

The fixed-input comparison covers 317 historical training traces in total and 573 screened development cases per backbone. The three controls reuse earlier scores. Two CPU implementations agreed on 490 development estimates and intervals across both backbones, with a maximum absolute discrepancy of 7.1e-15 across the comparisons. The results are exploratory and excluded from endpoint selection.

The training rows compare identical target tokens, prefixes and feature edits. We first average within a training question and then over questions. The intact score is the negative log probability of the complete reference span, in nats. The edit contrast is the probability of that span under a placebo edit minus its probability under the cited finding edit, in percentage points. The leave-one-out range drops one question at a time. It is a sensitivity check on ten or eleven questions. These traces were selected for correct responses and assigned interventions under earlier policies. A later mention can inherit the answer from earlier text.

On development data we use intact images and a fixed prefix. Direct scoring follows the answer tag. In Derm7pt the two donors also supply the text preceding the first diagnosis name in the differential. The donor mean gives each context equal weight. For each answer we report the complete span NLL and its components in nats. The within-option NLL renormalizes over allowed answers. The mass NLL is the negative log probability assigned to the entire allowed answer set. Closed-option accuracy chooses the answer with the highest span probability. It can differ from free generation accuracy.

Each paired contrast subtracts the indicated control from CausalDDx-CFBind-only. The 95% intervals use 10,000 stratified case draws at seed 2027. All policies and contexts share draws. The intervals are marginal with no adjustment for multiple comparisons. Lower NLL favors the new adapter. The comparison conditions on existing text and cannot establish how often each policy would generate that text.

### MedGemma-4B on the fixed training projection

141 traces from 10 distinct questions.

| Position | Policy | Intact NLL | Edit contrast (pp) | Leave-one-out range (pp) | Questions with positive contrast |
| --- | --- | ---: | ---: | ---: | ---: |
| First reference mention | Outcome-GRPO | 0.00374 | +0.0241 | [-0.1385, +0.2002] | 7/10 |
| First reference mention | CausalDDx-GRPO-only | 0.00938 | +0.2755 | [-0.3784, +0.7188] | 8/10 |
| First reference mention | CausalDDx | 0.43269 | +6.3256 | [+3.3132, +7.2682] | 5/10 |
| First reference mention | CausalDDx-CFBind-only | 0.00031 | +0.1958 | [-0.4693, +0.7403] | 5/10 |
| Final answer | Outcome-GRPO | 0.00000 | +0.0000 | [-0.0000, +0.0000] | 4/10 |
| Final answer | CausalDDx-GRPO-only | 0.00000 | +0.0000 | [-0.0000, +0.0001] | 4/10 |
| Final answer | CausalDDx | 0.00000 | -0.0000 | [-0.0000, -0.0000] | 3/10 |
| Final answer | CausalDDx-CFBind-only | 0.00001 | +0.0002 | [-0.0000, +0.0003] | 4/10 |

| Position | Control | Δ intact NLL | Δ edit contrast (pp) | Leave-one-out range of Δ (pp) |
| --- | --- | ---: | ---: | ---: |
| First reference mention | Outcome-GRPO | -0.00344 | +0.1717 | [-0.4884, +0.7030] |
| First reference mention | CausalDDx-GRPO-only | -0.00907 | -0.0797 | [-0.6717, +0.5594] |
| First reference mention | CausalDDx | -0.43238 | -6.1298 | [-7.0432, -3.0957] |
| Final answer | Outcome-GRPO | +0.00001 | +0.0002 | [-0.0000, +0.0002] |
| Final answer | CausalDDx-GRPO-only | +0.00001 | +0.0002 | [+0.0000, +0.0002] |
| Final answer | CausalDDx | +0.00001 | +0.0003 | [-0.0000, +0.0003] |

### MedGemma-4B on screened development cases

| Panel | Context | Policy | Cases | Span NLL | Within-option NLL | Mass NLL | Closed-option accuracy |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Direct | Outcome-GRPO | 181 | 4.1240 | 3.8227 | 0.3012 | 53.04% |
| Derm7pt | Direct | CausalDDx-GRPO-only | 181 | 6.5235 | 6.4403 | 0.0832 | 41.44% |
| Derm7pt | Direct | CausalDDx | 181 | 5.4623 | 5.3130 | 0.1493 | 45.30% |
| Derm7pt | Direct | CausalDDx-CFBind-only | 181 | 4.3852 | 4.0950 | 0.2903 | 49.17% |
| Derm7pt | Outcome-GRPO prefix | Outcome-GRPO | 181 | 3.0692 | 3.0689 | 0.0003 | 68.51% |
| Derm7pt | Outcome-GRPO prefix | CausalDDx-GRPO-only | 181 | 3.0053 | 3.0045 | 0.0008 | 68.51% |
| Derm7pt | Outcome-GRPO prefix | CausalDDx | 181 | 3.6764 | 3.6554 | 0.0210 | 69.06% |
| Derm7pt | Outcome-GRPO prefix | CausalDDx-CFBind-only | 181 | 3.5616 | 3.5615 | 0.0001 | 69.61% |
| Derm7pt | CausalDDx-GRPO-only prefix | Outcome-GRPO | 181 | 3.1262 | 3.1259 | 0.0002 | 66.30% |
| Derm7pt | CausalDDx-GRPO-only prefix | CausalDDx-GRPO-only | 181 | 2.9266 | 2.9263 | 0.0003 | 70.72% |
| Derm7pt | CausalDDx-GRPO-only prefix | CausalDDx | 181 | 3.6217 | 3.6005 | 0.0212 | 69.61% |
| Derm7pt | CausalDDx-GRPO-only prefix | CausalDDx-CFBind-only | 181 | 3.5097 | 3.5097 | 0.0000 | 70.17% |
| Derm7pt | Mean of two prefixes | Outcome-GRPO | 181 | 3.0977 | 3.0974 | 0.0003 | 67.40% |
| Derm7pt | Mean of two prefixes | CausalDDx-GRPO-only | 181 | 2.9659 | 2.9654 | 0.0005 | 69.61% |
| Derm7pt | Mean of two prefixes | CausalDDx | 181 | 3.6490 | 3.6279 | 0.0211 | 69.34% |
| Derm7pt | Mean of two prefixes | CausalDDx-CFBind-only | 181 | 3.5356 | 3.5356 | 0.0000 | 69.89% |
| SkinCon seen | Direct | Outcome-GRPO | 301 | 1.2792 | 1.2791 | 0.0001 | 89.70% |
| SkinCon seen | Direct | CausalDDx-GRPO-only | 301 | 1.6020 | 1.6019 | 0.0000 | 89.70% |
| SkinCon seen | Direct | CausalDDx | 301 | 0.8367 | 0.8367 | 0.0000 | 88.37% |
| SkinCon seen | Direct | CausalDDx-CFBind-only | 301 | 0.5355 | 0.5354 | 0.0001 | 88.04% |
| IU-Xray | Direct | Outcome-GRPO | 91 | 0.7005 | 0.7005 | 0.0000 | 96.70% |
| IU-Xray | Direct | CausalDDx-GRPO-only | 91 | 0.8324 | 0.8324 | 0.0000 | 96.70% |
| IU-Xray | Direct | CausalDDx | 91 | 0.5414 | 0.5414 | 0.0000 | 96.70% |
| IU-Xray | Direct | CausalDDx-CFBind-only | 91 | 0.3475 | 0.3475 | 0.0000 | 96.70% |

| Panel | Context | Control | Δ span NLL | Δ within-option NLL | Δ mass NLL | Δ closed-option accuracy (pp) |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Derm7pt | Direct | Outcome-GRPO | +0.2613 [+0.0638, +0.4564] | +0.2722 [+0.0706, +0.4716] | -0.0110 [-0.0535, +0.0286] | -3.8674 [-8.2873, +0.0000] |
| Derm7pt | Direct | CausalDDx-GRPO-only | -2.1383 [-2.5287, -1.7675] | -2.3454 [-2.7424, -1.9660] | +0.2071 [+0.1280, +0.2954] | +7.7348 [+2.7624, +13.2597] |
| Derm7pt | Direct | CausalDDx | -1.0771 [-1.4047, -0.7613] | -1.2181 [-1.5482, -0.8996] | +0.1409 [+0.0707, +0.2148] | +3.8674 [-1.1050, +8.8398] |
| Derm7pt | Outcome-GRPO prefix | Outcome-GRPO | +0.4923 [+0.2144, +0.7899] | +0.4926 [+0.2147, +0.7900] | -0.0003 [-0.0008, +0.0000] | +1.1050 [-2.7624, +4.9724] |
| Derm7pt | Outcome-GRPO prefix | CausalDDx-GRPO-only | +0.5563 [+0.2590, +0.8711] | +0.5570 [+0.2598, +0.8729] | -0.0007 [-0.0021, +0.0000] | +1.1050 [-2.2099, +4.4199] |
| Derm7pt | Outcome-GRPO prefix | CausalDDx | -0.1148 [-0.3601, +0.1413] | -0.0939 [-0.3391, +0.1608] | -0.0209 [-0.0552, -0.0001] | +0.5525 [-2.7624, +3.8674] |
| Derm7pt | CausalDDx-GRPO-only prefix | Outcome-GRPO | +0.3836 [+0.1014, +0.6824] | +0.3838 [+0.1016, +0.6826] | -0.0002 [-0.0006, +0.0000] | +3.8674 [-0.5525, +8.2873] |
| Derm7pt | CausalDDx-GRPO-only prefix | CausalDDx-GRPO-only | +0.5832 [+0.2743, +0.9092] | +0.5834 [+0.2744, +0.9092] | -0.0002 [-0.0006, +0.0000] | -0.5525 [-3.8674, +2.7624] |
| Derm7pt | CausalDDx-GRPO-only prefix | CausalDDx | -0.1119 [-0.3489, +0.1353] | -0.0908 [-0.3329, +0.1587] | -0.0212 [-0.0607, -0.0001] | +0.5525 [-2.7624, +3.8674] |
| Derm7pt | Mean of two prefixes | Outcome-GRPO | +0.4379 [+0.1632, +0.7299] | +0.4382 [+0.1636, +0.7302] | -0.0002 [-0.0007, +0.0000] | +2.4862 [-1.1050, +6.3536] |
| Derm7pt | Mean of two prefixes | CausalDDx-GRPO-only | +0.5697 [+0.2685, +0.8859] | +0.5702 [+0.2687, +0.8865] | -0.0005 [-0.0014, +0.0000] | +0.2762 [-2.7624, +3.3149] |
| Derm7pt | Mean of two prefixes | CausalDDx | -0.1134 [-0.3496, +0.1312] | -0.0923 [-0.3294, +0.1532] | -0.0210 [-0.0579, -0.0001] | +0.5525 [-2.4862, +3.5912] |
| Derm7pt | Prefix mean minus direct | Outcome-GRPO | +0.1767 [-0.1183, +0.4790] | +0.1659 [-0.1301, +0.4706] | +0.0108 [-0.0288, +0.0531] | +6.3536 [+0.8287, +11.8785] |
| Derm7pt | Prefix mean minus direct | CausalDDx-GRPO-only | +2.7080 [+2.2806, +3.1580] | +2.9155 [+2.4828, +3.3668] | -0.2076 [-0.2958, -0.1284] | -7.4586 [-13.8122, -1.1050] |
| Derm7pt | Prefix mean minus direct | CausalDDx | +0.9637 [+0.6603, +1.2855] | +1.1257 [+0.8252, +1.4440] | -0.1620 [-0.2278, -0.1041] | -3.3149 [-8.8398, +2.2099] |
| SkinCon seen | Direct | Outcome-GRPO | -0.7436 [-1.0743, -0.4341] | -0.7437 [-1.0744, -0.4342] | +0.0000 [-0.0001, +0.0001] | -1.6611 [-3.6545, +0.3322] |
| SkinCon seen | Direct | CausalDDx-GRPO-only | -1.0664 [-1.5084, -0.6594] | -1.0665 [-1.5084, -0.6594] | +0.0001 [+0.0000, +0.0001] | -1.6611 [-3.6545, +0.3322] |
| SkinCon seen | Direct | CausalDDx | -0.3012 [-0.4398, -0.1814] | -0.3013 [-0.4398, -0.1815] | +0.0001 [+0.0001, +0.0001] | -0.3322 [-1.9934, +0.9967] |
| IU-Xray | Direct | Outcome-GRPO | -0.3530 [-0.8764, +0.0339] | -0.3530 [-0.8764, +0.0339] | +0.0000 [+0.0000, +0.0000] | +0.0000 [-3.2967, +3.2967] |
| IU-Xray | Direct | CausalDDx-GRPO-only | -0.4849 [-1.1436, +0.0339] | -0.4849 [-1.1436, +0.0339] | +0.0000 [+0.0000, +0.0000] | +0.0000 [-3.2967, +3.2967] |
| IU-Xray | Direct | CausalDDx | -0.1939 [-0.5008, +0.0024] | -0.1939 [-0.5008, +0.0024] | +0.0000 [+0.0000, +0.0000] | +0.0000 [+0.0000, +0.0000] |

### Qwen3.5-9B on the fixed training projection

176 traces from 11 distinct questions.

| Position | Policy | Intact NLL | Edit contrast (pp) | Leave-one-out range (pp) | Questions with positive contrast |
| --- | --- | ---: | ---: | ---: | ---: |
| First reference mention | Outcome-GRPO | 0.00199 | +3.3420 | [+0.0577, +3.6774] | 8/11 |
| First reference mention | CausalDDx-GRPO-only | 0.00367 | +1.5965 | [+0.2332, +1.8542] | 7/11 |
| First reference mention | CausalDDx | 0.00122 | +22.2052 | [+16.3062, +24.4256] | 11/11 |
| First reference mention | CausalDDx-CFBind-only | 0.00013 | +0.9060 | [+0.6232, +0.9969] | 10/11 |
| Final answer | Outcome-GRPO | 0.00002 | +0.0000 | [-0.0002, +0.0002] | 4/11 |
| Final answer | CausalDDx-GRPO-only | 0.00002 | +0.0000 | [-0.0001, +0.0001] | 7/11 |
| Final answer | CausalDDx | 0.00002 | +0.0010 | [+0.0004, +0.0012] | 10/11 |
| Final answer | CausalDDx-CFBind-only | 0.00002 | +0.0010 | [+0.0007, +0.0012] | 8/11 |

| Position | Control | Δ intact NLL | Δ edit contrast (pp) | Leave-one-out range of Δ (pp) |
| --- | --- | ---: | ---: | ---: |
| First reference mention | Outcome-GRPO | -0.00186 | -2.4360 | [-3.0054, +0.6299] |
| First reference mention | CausalDDx-GRPO-only | -0.00354 | -0.6905 | [-1.1109, +0.4543] |
| First reference mention | CausalDDx | -0.00110 | -21.2992 | [-23.4832, -15.3093] |
| Final answer | Outcome-GRPO | +0.00000 | +0.0010 | [+0.0009, +0.0011] |
| Final answer | CausalDDx-GRPO-only | +0.00000 | +0.0010 | [+0.0008, +0.0011] |
| Final answer | CausalDDx | -0.00000 | +0.0001 | [-0.0001, +0.0003] |

### Qwen3.5-9B on screened development cases

| Panel | Context | Policy | Cases | Span NLL | Within-option NLL | Mass NLL | Closed-option accuracy |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Direct | Outcome-GRPO | 181 | 1.3687 | 1.3605 | 0.0082 | 70.17% |
| Derm7pt | Direct | CausalDDx-GRPO-only | 181 | 1.3989 | 1.3896 | 0.0093 | 66.85% |
| Derm7pt | Direct | CausalDDx | 181 | 1.6745 | 1.6687 | 0.0058 | 69.61% |
| Derm7pt | Direct | CausalDDx-CFBind-only | 181 | 1.6900 | 1.6834 | 0.0066 | 69.61% |
| Derm7pt | Outcome-GRPO prefix | Outcome-GRPO | 181 | 1.6478 | 1.6457 | 0.0021 | 71.27% |
| Derm7pt | Outcome-GRPO prefix | CausalDDx-GRPO-only | 181 | 1.4441 | 1.4410 | 0.0030 | 70.72% |
| Derm7pt | Outcome-GRPO prefix | CausalDDx | 181 | 2.0135 | 2.0127 | 0.0008 | 70.17% |
| Derm7pt | Outcome-GRPO prefix | CausalDDx-CFBind-only | 181 | 1.9825 | 1.9814 | 0.0011 | 70.17% |
| Derm7pt | CausalDDx-GRPO-only prefix | Outcome-GRPO | 181 | 1.7123 | 1.7103 | 0.0020 | 71.27% |
| Derm7pt | CausalDDx-GRPO-only prefix | CausalDDx-GRPO-only | 181 | 1.5157 | 1.5134 | 0.0023 | 69.61% |
| Derm7pt | CausalDDx-GRPO-only prefix | CausalDDx | 181 | 2.1136 | 2.1128 | 0.0008 | 69.61% |
| Derm7pt | CausalDDx-GRPO-only prefix | CausalDDx-CFBind-only | 181 | 2.0492 | 2.0480 | 0.0012 | 69.06% |
| Derm7pt | Mean of two prefixes | Outcome-GRPO | 181 | 1.6800 | 1.6780 | 0.0020 | 71.27% |
| Derm7pt | Mean of two prefixes | CausalDDx-GRPO-only | 181 | 1.4799 | 1.4772 | 0.0027 | 70.17% |
| Derm7pt | Mean of two prefixes | CausalDDx | 181 | 2.0635 | 2.0627 | 0.0008 | 69.89% |
| Derm7pt | Mean of two prefixes | CausalDDx-CFBind-only | 181 | 2.0159 | 2.0147 | 0.0012 | 69.61% |
| SkinCon seen | Direct | Outcome-GRPO | 301 | 0.4672 | 0.4670 | 0.0002 | 89.04% |
| SkinCon seen | Direct | CausalDDx-GRPO-only | 301 | 0.4936 | 0.4934 | 0.0002 | 89.04% |
| SkinCon seen | Direct | CausalDDx | 301 | 0.7509 | 0.7508 | 0.0001 | 89.37% |
| SkinCon seen | Direct | CausalDDx-CFBind-only | 301 | 0.7109 | 0.7109 | 0.0001 | 89.37% |
| IU-Xray | Direct | Outcome-GRPO | 91 | 0.1468 | 0.1468 | 0.0000 | 97.80% |
| IU-Xray | Direct | CausalDDx-GRPO-only | 91 | 0.1436 | 0.1435 | 0.0000 | 97.80% |
| IU-Xray | Direct | CausalDDx | 91 | 0.1451 | 0.1451 | 0.0000 | 98.90% |
| IU-Xray | Direct | CausalDDx-CFBind-only | 91 | 0.1614 | 0.1614 | 0.0000 | 98.90% |

| Panel | Context | Control | Δ span NLL | Δ within-option NLL | Δ mass NLL | Δ closed-option accuracy (pp) |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Derm7pt | Direct | Outcome-GRPO | +0.3213 [+0.1917, +0.4581] | +0.3229 [+0.1934, +0.4598] | -0.0016 [-0.0022, -0.0010] | -0.5525 [-4.4199, +3.3149] |
| Derm7pt | Direct | CausalDDx-GRPO-only | +0.2911 [+0.1088, +0.4796] | +0.2938 [+0.1113, +0.4826] | -0.0026 [-0.0042, -0.0013] | +2.7624 [-2.2099, +7.7348] |
| Derm7pt | Direct | CausalDDx | +0.0155 [-0.0929, +0.1321] | +0.0147 [-0.0939, +0.1317] | +0.0008 [-0.0003, +0.0018] | +0.0000 [-3.3149, +3.3149] |
| Derm7pt | Outcome-GRPO prefix | Outcome-GRPO | +0.3347 [+0.2033, +0.4718] | +0.3357 [+0.2044, +0.4728] | -0.0009 [-0.0020, -0.0003] | -1.1050 [-3.8674, +1.1050] |
| Derm7pt | Outcome-GRPO prefix | CausalDDx-GRPO-only | +0.5385 [+0.3409, +0.7393] | +0.5404 [+0.3425, +0.7412] | -0.0019 [-0.0038, -0.0007] | -0.5525 [-4.4199, +3.3149] |
| Derm7pt | Outcome-GRPO prefix | CausalDDx | -0.0309 [-0.1680, +0.1073] | -0.0313 [-0.1684, +0.1072] | +0.0003 [+0.0001, +0.0007] | +0.0000 [-3.3149, +3.3149] |
| Derm7pt | CausalDDx-GRPO-only prefix | Outcome-GRPO | +0.3369 [+0.2077, +0.4721] | +0.3377 [+0.2084, +0.4727] | -0.0008 [-0.0015, -0.0002] | -2.2099 [-4.9724, +0.0000] |
| Derm7pt | CausalDDx-GRPO-only prefix | CausalDDx-GRPO-only | +0.5335 [+0.3294, +0.7419] | +0.5346 [+0.3305, +0.7432] | -0.0012 [-0.0021, -0.0005] | -0.5525 [-4.4199, +3.3149] |
| Derm7pt | CausalDDx-GRPO-only prefix | CausalDDx | -0.0644 [-0.2075, +0.0806] | -0.0648 [-0.2080, +0.0801] | +0.0004 [+0.0001, +0.0008] | -0.5525 [-4.4199, +3.3149] |
| Derm7pt | Mean of two prefixes | Outcome-GRPO | +0.3358 [+0.2071, +0.4709] | +0.3367 [+0.2078, +0.4719] | -0.0009 [-0.0018, -0.0003] | -1.6575 [-4.1436, +0.5525] |
| Derm7pt | Mean of two prefixes | CausalDDx-GRPO-only | +0.5360 [+0.3344, +0.7385] | +0.5375 [+0.3363, +0.7399] | -0.0015 [-0.0029, -0.0006] | -0.5525 [-4.1436, +3.0387] |
| Derm7pt | Mean of two prefixes | CausalDDx | -0.0477 [-0.1844, +0.0901] | -0.0480 [-0.1849, +0.0897] | +0.0004 [+0.0001, +0.0008] | -0.2762 [-3.5912, +3.0387] |
| Derm7pt | Prefix mean minus direct | Outcome-GRPO | +0.0145 [-0.0518, +0.0837] | +0.0138 [-0.0529, +0.0831] | +0.0007 [-0.0003, +0.0016] | -1.1050 [-5.2486, +3.0387] |
| Derm7pt | Prefix mean minus direct | CausalDDx-GRPO-only | +0.2448 [+0.1341, +0.3583] | +0.2437 [+0.1324, +0.3576] | +0.0011 [-0.0006, +0.0029] | -3.3149 [-9.1160, +2.2099] |
| Derm7pt | Prefix mean minus direct | CausalDDx | -0.0632 [-0.1521, +0.0223] | -0.0627 [-0.1519, +0.0232] | -0.0005 [-0.0015, +0.0007] | -0.2762 [-4.6961, +4.1436] |
| SkinCon seen | Direct | Outcome-GRPO | +0.2437 [+0.1162, +0.3893] | +0.2439 [+0.1163, +0.3894] | -0.0001 [-0.0002, -0.0001] | +0.3322 [-0.9967, +1.6611] |
| SkinCon seen | Direct | CausalDDx-GRPO-only | +0.2174 [+0.0780, +0.3720] | +0.2175 [+0.0781, +0.3721] | -0.0001 [-0.0002, -0.0001] | +0.3322 [-1.9934, +2.6578] |
| SkinCon seen | Direct | CausalDDx | -0.0399 [-0.0832, -0.0007] | -0.0399 [-0.0832, -0.0007] | +0.0000 [-0.0000, +0.0000] | +0.0000 [+0.0000, +0.0000] |
| IU-Xray | Direct | Outcome-GRPO | +0.0146 [-0.0792, +0.1261] | +0.0146 [-0.0792, +0.1261] | -0.0000 [-0.0000, -0.0000] | +1.0989 [+0.0000, +3.2967] |
| IU-Xray | Direct | CausalDDx-GRPO-only | +0.0178 [-0.0869, +0.1429] | +0.0179 [-0.0869, +0.1429] | -0.0000 [-0.0000, -0.0000] | +1.0989 [+0.0000, +3.2967] |
| IU-Xray | Direct | CausalDDx | +0.0163 [+0.0000, +0.0439] | +0.0163 [+0.0000, +0.0439] | -0.0000 [-0.0000, +0.0000] | +0.0000 [+0.0000, +0.0000] |

All controls kept their original step-600 adapters and output digests. Readback seal dc4e72b5b2ceeb8b15860fda8ee6588237f20e12109ce3f200162f1d9d15f257. Aggregate digest a18084f2f6604f29722b7596d201871c3552934d77a56e29aa1ee357d8d0fcbb.

## Pair clinical outcomes for Qwen CausalDDx-CFBind-only · 2026-12-25T16:48:42Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 f7a8719b23469c4a88c1b5fd303610d5d62964aba9a9a0873ade08930ef780c9.

### Qwen CausalDDx-CFBind-only minus Qwen Outcome-GRPO

Internal IDs `q9_ddx_cfbind_only_g045` and `q9_outcome_acl_v2`. Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2648b343b4799f9215e2134a59558f3ddf659e97ffa4038f4a47cc21d037fbc4. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.19 | 74.94 | +0.25 [-1.77, +2.28] |
| Derm7pt | BAcc | 395 | 395 | 61.06 | 57.20 | +3.87 [-0.44, +8.67] |
| Derm7pt | Macro F1 | 395 | 395 | 58.25 | 55.76 | +2.50 [-1.98, +7.81] |
| Derm7pt | Sensitivity | 395 | 395 | 55.45 | 60.40 | -4.95 [-10.89, +0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.22 | 61.98 | -0.76 [-2.19, +0.63] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.06 | 89.21 | -0.15 [-0.86, +0.54] |
| SkinCon | Positive F1 | 31008 | 644 | 61.59 | 62.85 | -1.26 [-1.84, -0.69] |
| SkinCon | Specificity | 31008 | 644 | 93.76 | 94.42 | -0.66 [-0.78, -0.54] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.63 | 65.59 | -0.96 [-1.50, -0.43] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.04 | 93.58 | -0.54 [-0.67, -0.41] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.94 | 28.28 | +0.66 [-2.47, +4.02] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.36 | 97.44 | -1.08 [-1.36, -0.83] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.19 | 43.33 | -0.14 [-0.69, +0.28] |
| DDI | Acc | 656 | 656 | 61.13 | 61.74 | -0.61 [-2.29, +1.07] |
| DDI | BAcc | 656 | 656 | 64.62 | 64.85 | -0.22 [-2.36, +1.88] |
| DDI | Sensitivity | 656 | 656 | 71.93 | 71.35 | +0.58 [-3.38, +4.35] |
| DDI-V-VI | Acc | 207 | 207 | 58.94 | 59.42 | -0.48 [-3.38, +2.42] |
| DDI-V-VI | BAcc | 207 | 207 | 58.73 | 59.04 | -0.31 [-4.70, +4.23] |
| DDI-V-VI | Sensitivity | 207 | 207 | 58.33 | 58.33 | +0.00 [-8.33, +8.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.93 | 77.67 | +0.27 [-0.40, +0.93] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.93 | 77.67 | +0.27 [-0.39, +0.92] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.47 | 70.20 | +1.27 [+0.27, +2.27] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 29.87 | 21.27 | +8.61 [+5.82, +11.65] |
| Derm7pt | BAcc | 395 | 395 | 14.95 | 9.56 | +5.40 [+2.92, +8.59] |
| Derm7pt | Macro F1 | 395 | 395 | 22.27 | 14.98 | +7.29 [+3.17, +12.03] |
| Derm7pt | Sensitivity | 395 | 395 | 10.89 | 9.90 | +0.99 [-1.98, +4.95] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.36 | 61.95 | -0.59 [-2.08, +0.89] |
| Derm7pt_findings | Specificity | 2765 | 395 | 87.46 | 88.00 | -0.53 [-1.33, +0.24] |
| SkinCon | Positive F1 | 31008 | 644 | 60.24 | 62.00 | -1.76 [-2.31, -1.21] |
| SkinCon | Specificity | 31008 | 644 | 93.15 | 94.04 | -0.89 [-1.01, -0.77] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.36 | 64.91 | -1.55 [-2.07, -1.03] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.47 | 93.25 | -0.77 [-0.90, -0.65] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.55 | 28.04 | +1.51 [-1.54, +4.76] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.59 | 96.90 | -1.30 [-1.60, -1.02] |
| IU-Xray | Positive F1 | 607 | 338 | 88.66 | 87.23 | +1.43 [-2.07, +5.34] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 5.56 | 5.28 | +0.28 [-0.42, +0.97] |
| DDI | Acc | 656 | 656 | 57.16 | 58.54 | -1.37 [-3.05, +0.30] |
| DDI | BAcc | 656 | 656 | 61.94 | 62.49 | -0.55 [-2.32, +1.24] |
| DDI | Sensitivity | 656 | 656 | 71.93 | 70.76 | +1.17 [-1.72, +4.02] |
| DDI-V-VI | Acc | 207 | 207 | 53.14 | 54.59 | -1.45 [-5.31, +1.93] |
| DDI-V-VI | BAcc | 207 | 207 | 53.50 | 54.44 | -0.94 [-4.63, +2.67] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 54.17 | +0.00 [-6.06, +6.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.97 | 75.63 | +1.33 [+0.60, +2.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.97 | 75.63 | +1.33 [+0.60, +2.08] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 69.47 | 67.20 | +2.27 [+1.12, +3.46] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.19 | 74.94 | +0.25 [-1.77, +2.28] |
| Derm7pt | BAcc | 395 | 395 | 61.06 | 57.20 | +3.87 [-0.44, +8.67] |
| Derm7pt | Macro F1 | 395 | 395 | 58.25 | 55.59 | +2.66 [-1.91, +7.72] |
| Derm7pt | Sensitivity | 395 | 395 | 55.45 | 60.40 | -4.95 [-10.89, +0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.22 | 61.98 | -0.76 [-2.19, +0.63] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.06 | 89.21 | -0.15 [-0.86, +0.54] |
| SkinCon | Positive F1 | 31008 | 644 | 61.59 | 62.85 | -1.26 [-1.84, -0.69] |
| SkinCon | Specificity | 31008 | 644 | 93.76 | 94.42 | -0.66 [-0.78, -0.54] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.63 | 65.59 | -0.96 [-1.50, -0.43] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.04 | 93.58 | -0.54 [-0.67, -0.41] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.94 | 28.28 | +0.66 [-2.47, +4.02] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.36 | 97.44 | -1.08 [-1.36, -0.83] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.19 | 43.33 | -0.14 [-0.69, +0.28] |
| DDI | Acc | 656 | 656 | 61.13 | 61.74 | -0.61 [-2.29, +1.07] |
| DDI | BAcc | 656 | 656 | 64.62 | 64.85 | -0.22 [-2.36, +1.88] |
| DDI | Sensitivity | 656 | 656 | 71.93 | 71.35 | +0.58 [-3.38, +4.35] |
| DDI-V-VI | Acc | 207 | 207 | 58.94 | 59.42 | -0.48 [-3.38, +2.42] |
| DDI-V-VI | BAcc | 207 | 207 | 58.73 | 59.04 | -0.31 [-4.70, +4.23] |
| DDI-V-VI | Sensitivity | 207 | 207 | 58.33 | 58.33 | +0.00 [-8.33, +8.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.93 | 77.67 | +0.27 [-0.40, +0.93] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.93 | 77.67 | +0.27 [-0.39, +0.92] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.47 | 70.20 | +1.27 [+0.27, +2.27] |

### Qwen CausalDDx-CFBind-only minus Qwen CausalDDx-GRPO-only

Internal IDs `q9_ddx_cfbind_only_g045` and `q9_sonly_ont_v2`. Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2648b343b4799f9215e2134a59558f3ddf659e97ffa4038f4a47cc21d037fbc4. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.19 | 75.95 | -0.76 [-3.54, +2.03] |
| Derm7pt | BAcc | 395 | 395 | 61.06 | 61.58 | -0.52 [-4.70, +4.08] |
| Derm7pt | Macro F1 | 395 | 395 | 58.25 | 58.61 | -0.36 [-4.95, +4.86] |
| Derm7pt | Sensitivity | 395 | 395 | 55.45 | 67.33 | -11.88 [-18.81, -5.94] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.22 | 58.00 | +3.21 [+0.99, +5.56] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.06 | 93.90 | -4.84 [-5.88, -3.85] |
| SkinCon | Positive F1 | 31008 | 644 | 61.59 | 64.52 | -2.93 [-3.72, -2.17] |
| SkinCon | Specificity | 31008 | 644 | 93.76 | 95.30 | -1.54 [-1.69, -1.39] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.63 | 67.13 | -2.50 [-3.22, -1.78] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.04 | 94.50 | -1.46 [-1.63, -1.30] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.94 | 28.57 | +0.36 [-3.74, +4.67] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.36 | 98.17 | -1.81 [-2.16, -1.48] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.19 | 43.19 | +0.00 [-0.97, +0.97] |
| DDI | Acc | 656 | 656 | 61.13 | 58.99 | +2.13 [-0.46, +4.88] |
| DDI | BAcc | 656 | 656 | 64.62 | 64.13 | +0.50 [-2.49, +3.41] |
| DDI | Sensitivity | 656 | 656 | 71.93 | 74.85 | -2.92 [-8.02, +1.90] |
| DDI-V-VI | Acc | 207 | 207 | 58.94 | 57.97 | +0.97 [-3.86, +5.80] |
| DDI-V-VI | BAcc | 207 | 207 | 58.73 | 61.01 | -2.28 [-8.75, +3.94] |
| DDI-V-VI | Sensitivity | 207 | 207 | 58.33 | 66.67 | -8.33 [-20.00, +2.50] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.93 | 78.87 | -0.93 [-1.90, +0.03] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.93 | 78.87 | -0.93 [-1.90, +0.04] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.47 | 74.53 | -3.07 [-4.59, -1.57] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 29.87 | 29.11 | +0.76 [-2.53, +4.30] |
| Derm7pt | BAcc | 395 | 395 | 14.95 | 15.02 | -0.06 [-3.03, +3.26] |
| Derm7pt | Macro F1 | 395 | 395 | 22.27 | 22.31 | -0.04 [-4.58, +4.82] |
| Derm7pt | Sensitivity | 395 | 395 | 10.89 | 26.73 | -15.84 [-23.76, -8.91] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.36 | 57.67 | +3.69 [+1.46, +6.07] |
| Derm7pt_findings | Specificity | 2765 | 395 | 87.46 | 92.98 | -5.52 [-6.62, -4.45] |
| SkinCon | Positive F1 | 31008 | 644 | 60.24 | 64.15 | -3.91 [-4.66, -3.16] |
| SkinCon | Specificity | 31008 | 644 | 93.15 | 94.99 | -1.84 [-2.01, -1.68] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.36 | 66.81 | -3.44 [-4.15, -2.75] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.47 | 94.23 | -1.76 [-1.93, -1.58] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.55 | 30.27 | -0.72 [-4.58, +3.33] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.59 | 97.76 | -2.16 [-2.55, -1.80] |
| IU-Xray | Positive F1 | 607 | 338 | 88.66 | 86.02 | +2.64 [-1.48, +7.39] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 5.56 | 3.47 | +2.08 [+1.11, +3.19] |
| DDI | Acc | 656 | 656 | 57.16 | 52.90 | +4.27 [+1.68, +6.86] |
| DDI | BAcc | 656 | 656 | 61.94 | 58.30 | +3.64 [+0.72, +6.57] |
| DDI | Sensitivity | 656 | 656 | 71.93 | 69.59 | +2.34 [-2.67, +7.47] |
| DDI-V-VI | Acc | 207 | 207 | 53.14 | 46.86 | +6.28 [+0.97, +11.59] |
| DDI-V-VI | BAcc | 207 | 207 | 53.50 | 49.41 | +4.09 [-2.90, +11.26] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 54.17 | +0.00 [-13.04, +13.16] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.97 | 74.07 | +2.90 [+1.93, +3.87] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.97 | 74.07 | +2.90 [+1.94, +3.87] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 69.47 | 68.13 | +1.33 [-0.13, +2.82] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.19 | 75.95 | -0.76 [-3.54, +2.03] |
| Derm7pt | BAcc | 395 | 395 | 61.06 | 61.58 | -0.52 [-4.70, +4.08] |
| Derm7pt | Macro F1 | 395 | 395 | 58.25 | 58.61 | -0.36 [-4.95, +4.86] |
| Derm7pt | Sensitivity | 395 | 395 | 55.45 | 67.33 | -11.88 [-18.81, -5.94] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.22 | 58.00 | +3.21 [+0.99, +5.56] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.06 | 93.90 | -4.84 [-5.88, -3.85] |
| SkinCon | Positive F1 | 31008 | 644 | 61.59 | 64.52 | -2.93 [-3.72, -2.17] |
| SkinCon | Specificity | 31008 | 644 | 93.76 | 95.30 | -1.54 [-1.69, -1.39] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.63 | 67.13 | -2.50 [-3.22, -1.78] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.04 | 94.50 | -1.46 [-1.63, -1.30] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.94 | 28.57 | +0.36 [-3.74, +4.67] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.36 | 98.17 | -1.81 [-2.16, -1.48] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.19 | 43.19 | +0.00 [-0.97, +0.97] |
| DDI | Acc | 656 | 656 | 61.13 | 58.99 | +2.13 [-0.46, +4.88] |
| DDI | BAcc | 656 | 656 | 64.62 | 64.13 | +0.50 [-2.49, +3.41] |
| DDI | Sensitivity | 656 | 656 | 71.93 | 74.85 | -2.92 [-8.02, +1.90] |
| DDI-V-VI | Acc | 207 | 207 | 58.94 | 57.97 | +0.97 [-3.86, +5.80] |
| DDI-V-VI | BAcc | 207 | 207 | 58.73 | 61.01 | -2.28 [-8.75, +3.94] |
| DDI-V-VI | Sensitivity | 207 | 207 | 58.33 | 66.67 | -8.33 [-20.00, +2.50] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.93 | 78.87 | -0.93 [-1.90, +0.03] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.93 | 78.87 | -0.93 [-1.90, +0.04] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.47 | 74.53 | -3.07 [-4.59, -1.57] |

### Qwen CausalDDx-CFBind-only minus Qwen CausalDDx

Internal IDs `q9_ddx_cfbind_only_g045` and `q9_ddx_anchor_p250_g045`. Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2648b343b4799f9215e2134a59558f3ddf659e97ffa4038f4a47cc21d037fbc4. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.19 | 75.44 | -0.25 [-2.53, +2.03] |
| Derm7pt | BAcc | 395 | 395 | 61.06 | 55.70 | +5.36 [-0.39, +11.39] |
| Derm7pt | Macro F1 | 395 | 395 | 58.25 | 57.94 | +0.31 [-5.55, +6.66] |
| Derm7pt | Sensitivity | 395 | 395 | 55.45 | 62.38 | -6.93 [-13.86, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.22 | 59.97 | +1.25 [-0.42, +3.05] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.06 | 91.00 | -1.94 [-2.69, -1.20] |
| SkinCon | Positive F1 | 31008 | 644 | 61.59 | 62.33 | -0.75 [-1.14, -0.36] |
| SkinCon | Specificity | 31008 | 644 | 93.76 | 94.02 | -0.27 [-0.36, -0.18] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.63 | 65.13 | -0.50 [-0.89, -0.11] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.04 | 93.26 | -0.22 [-0.33, -0.12] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.94 | 31.01 | -2.08 [-3.61, -0.65] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.36 | 96.77 | -0.41 [-0.60, -0.24] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 88.42 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.19 | 43.61 | -0.42 [-1.39, +0.56] |
| DDI | Acc | 656 | 656 | 61.13 | 64.18 | -3.05 [-5.64, -0.46] |
| DDI | BAcc | 656 | 656 | 64.62 | 65.17 | -0.55 [-3.56, +2.56] |
| DDI | Sensitivity | 656 | 656 | 71.93 | 67.25 | +4.68 [-0.60, +10.12] |
| DDI-V-VI | Acc | 207 | 207 | 58.94 | 63.29 | -4.35 [-9.18, +0.48] |
| DDI-V-VI | BAcc | 207 | 207 | 58.73 | 60.83 | -2.10 [-8.08, +3.97] |
| DDI-V-VI | Sensitivity | 207 | 207 | 58.33 | 56.25 | +2.08 [-8.62, +13.21] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.93 | 77.50 | +0.43 [-0.53, +1.40] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.93 | 77.50 | +0.43 [-0.54, +1.40] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.47 | 68.93 | +2.53 [+1.01, +4.05] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 29.87 | 45.57 | -15.70 [-19.49, -12.15] |
| Derm7pt | BAcc | 395 | 395 | 14.95 | 20.74 | -5.79 [-8.45, -2.72] |
| Derm7pt | Macro F1 | 395 | 395 | 22.27 | 26.32 | -4.04 [-7.86, +0.36] |
| Derm7pt | Sensitivity | 395 | 395 | 10.89 | 24.75 | -13.86 [-20.79, -7.92] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.36 | 62.08 | -0.72 [-2.30, +0.92] |
| Derm7pt_findings | Specificity | 2765 | 395 | 87.46 | 89.21 | -1.74 [-2.59, -0.89] |
| SkinCon | Positive F1 | 31008 | 644 | 60.24 | 60.72 | -0.48 [-0.87, -0.09] |
| SkinCon | Specificity | 31008 | 644 | 93.15 | 93.36 | -0.21 [-0.30, -0.12] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.36 | 63.86 | -0.49 [-0.89, -0.10] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.47 | 92.65 | -0.18 [-0.28, -0.07] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.55 | 28.40 | +1.15 [-0.53, +3.10] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.59 | 95.93 | -0.33 [-0.53, -0.16] |
| IU-Xray | Positive F1 | 607 | 338 | 88.66 | 88.66 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.46 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 5.56 | 4.03 | +1.53 [+0.69, +2.50] |
| DDI | Acc | 656 | 656 | 57.16 | 59.45 | -2.29 [-4.42, -0.15] |
| DDI | BAcc | 656 | 656 | 61.94 | 62.17 | -0.22 [-2.56, +2.19] |
| DDI | Sensitivity | 656 | 656 | 71.93 | 67.84 | +4.09 [+0.00, +8.24] |
| DDI-V-VI | Acc | 207 | 207 | 53.14 | 56.52 | -3.38 [-7.73, +0.97] |
| DDI-V-VI | BAcc | 207 | 207 | 53.50 | 54.97 | -1.47 [-6.55, +3.70] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 52.08 | +2.08 [-6.98, +11.36] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.97 | 76.40 | +0.57 [-0.20, +1.37] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.97 | 76.40 | +0.57 [-0.21, +1.37] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 69.47 | 67.80 | +1.67 [+0.47, +2.88] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.19 | 75.44 | -0.25 [-2.53, +2.03] |
| Derm7pt | BAcc | 395 | 395 | 61.06 | 55.70 | +5.36 [-0.39, +11.39] |
| Derm7pt | Macro F1 | 395 | 395 | 58.25 | 57.94 | +0.31 [-5.55, +6.66] |
| Derm7pt | Sensitivity | 395 | 395 | 55.45 | 62.38 | -6.93 [-13.86, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 61.22 | 59.97 | +1.25 [-0.42, +3.05] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.06 | 91.00 | -1.94 [-2.69, -1.20] |
| SkinCon | Positive F1 | 31008 | 644 | 61.59 | 62.33 | -0.75 [-1.14, -0.36] |
| SkinCon | Specificity | 31008 | 644 | 93.76 | 94.02 | -0.27 [-0.36, -0.18] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.63 | 65.13 | -0.50 [-0.89, -0.11] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.04 | 93.26 | -0.22 [-0.33, -0.12] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.94 | 31.01 | -2.08 [-3.61, -0.65] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.36 | 96.77 | -0.41 [-0.60, -0.24] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 88.42 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.19 | 43.61 | -0.42 [-1.39, +0.56] |
| DDI | Acc | 656 | 656 | 61.13 | 64.18 | -3.05 [-5.64, -0.46] |
| DDI | BAcc | 656 | 656 | 64.62 | 65.17 | -0.55 [-3.56, +2.56] |
| DDI | Sensitivity | 656 | 656 | 71.93 | 67.25 | +4.68 [-0.60, +10.12] |
| DDI-V-VI | Acc | 207 | 207 | 58.94 | 63.29 | -4.35 [-9.18, +0.48] |
| DDI-V-VI | BAcc | 207 | 207 | 58.73 | 60.83 | -2.10 [-8.08, +3.97] |
| DDI-V-VI | Sensitivity | 207 | 207 | 58.33 | 56.25 | +2.08 [-8.62, +13.21] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.93 | 77.50 | +0.43 [-0.53, +1.40] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.93 | 77.50 | +0.43 [-0.54, +1.40] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.47 | 68.93 | +2.53 [+1.01, +4.05] |

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-25T16:49:15Z

Compare CausalDDx-CFBind-only with Outcome-GRPO, CausalDDx-GRPO-only and CausalDDx within each backbone. Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. The three reference measurements per backbone retain their original file hashes. We retain the same 395 cases for both backbones. There is no model selection.

| Left | Right |
| --- | --- |
| mg4_ddx_cfbind_only_g025 | mg4_outcome_acl_v2 |
| mg4_ddx_cfbind_only_g025 | mg4_sonly_ont_v2 |
| mg4_ddx_cfbind_only_g025 | mg4_ddx_anchor_p125_g025 |
| q9_ddx_cfbind_only_g045 | q9_outcome_acl_v2 |
| q9_ddx_cfbind_only_g045 | q9_sonly_ont_v2 |
| q9_ddx_cfbind_only_g045 | q9_ddx_anchor_p250_g045 |

For each pair A and B measure four cells. Each source chooses its own cited and control interventions according to the existing evaluation rules. Both decoders answer on those exact inputs. Compare the two self cells with the independent own-policy pass. Use A minus B, average the two within-source decoder contrasts, and average the two within-decoder source contrasts. These averages must sum to the self-cell difference. The interaction is the decoder contrast on A inputs minus the decoder contrast on B inputs. Reusing the diagonal for each policy gives eight self cells and twelve transfers. The 20 cells have 7,900 total slots in 160 shards. Require matching input digests across the decoders. Reuse 48 reference self-cell shards from TASK-027. The two new self cells and twelve transfers supply 112 new shards.

The primary visual population contains jointly eligible cases originally diagnosed correctly by both policies. Also report all jointly eligible cases and the concordant subset. The two outcomes are cited minus placebo change in gold-label probability and cited minus placebo answer flip rate. Text inversion uses the existing matched wording baseline with intact vision. Show the answer flip rate including original errors and also conditioning on a correct initial diagnosis. Conditioning can change the population.

Reconstruct seven-criterion opportunities and claim precision from the same traces. Count omitted and contradictory mentions separately. Shared-position denominators require an unambiguous claim by both policies. Estimate uncertainty by resampling lesions within diagnosis strata 10,000 times at seed 2027. Intervals are marginal and do not cover training randomness. Use all contradicted present observations with binary training labels as the paid-error denominator on SkinCon. Check both raw scores and first occurrences separately. No target is used for calibration here. For diversity, count mapped concept sets without order, repetition or signs. Retain the empty set. Ordered templates keep repetitions and mapping failures. Calculate Shannon entropy of those orders in bits. Count all volunteered, signed tags by polarity and separately show matched mentions. Compare against all three references using the same 395 first responses per policy.

Release 6e9c87a894f8f9031ec15badc5e4a9ceac8e9aaf. ACL tests 2,213. Protocol 703d0078cb4b0886d73af1252465455f0fad81472efd12567df9fde4e5697605. Inference 5b96f62d52ca5513f0d637676d473c7f2903168b2d9c40e7baea4a33b8af47a2. Readout ba0c589802b0b668d7159f871035fa551d0af3b7acfe52dce8e247bd0cffa036. Independent matrix calculation 66fb398b8de7473f9b5612f1377a8f2de6eeb1c40da2b289b0d02d41b8676a3a.

## Bind eight policies to the first structured diagnosis responses · 2026-12-25T16:50:12Z

The four policies share identical questions within each family. The frozen extraction covers 3,160 case traces. Each reference mapping agrees with the historical assignment.

| Run | Adapter SHA-256 | Responses SHA-256 | Inputs SHA-256 |
| --- | --- | --- | --- |
| mg4_ddx_anchor_p125_g025 | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | eaab8a983fa21ac4eb7aafbf8ab7b4914788cc24f91bb1ce9a55f111ba975a05 | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_ddx_cfbind_only_g025 | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 4803ef1aabbfd4ba50a08b80e3c2eac7ca5709abf42f100f7a1b53ab41cbdafc | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_outcome_acl_v2 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 50cedd319f1f58f3ce9386e9f275b083346d0e12a6334ca4b72feaeb73451d25 | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_sonly_ont_v2 | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 276bdda40c2d3b6649dd8dde433504f5f73213eb4974a4efd2c8130a0587dc3a | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| q9_ddx_anchor_p250_g045 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 0b8df9e1836637c26f15326ec9287aaa57a0a83fe610e87ffa8fbb51ce5260d6 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_ddx_cfbind_only_g045 | 2648b343b4799f9215e2134a59558f3ddf659e97ffa4038f4a47cc21d037fbc4 | 2da5482fcec837dbce5439385f3aa9841853d20f3c4be827312f8ab172c0ea47 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_outcome_acl_v2 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | bd93e07dc2adc2a5530324f03d6b748707a4152ae7de52713752a8410556a017 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_sonly_ont_v2 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 3b9cb6001c352cc402c3e2532decc00f86d4ea143d82de7738ab4187e182613a | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |

| Artifact | SHA-256 |
| --- | --- |
| assignments.json | 54e70ff70e83a5b8721cbe60a529b9b718a3dedb5f3ff8f458ef408cb6a616ef |
| design.json | d8aa8db817ccc73619b0c9935604fc0321dc3253c1865d13cc303136b56023fe |

## Verify training utilization for 2 matched runs · 2026-12-25T16:50:50Z

We isolated 2 training windows on seven devices. Logged wall-clock throughput ranged from 15.01 to 15.04 sampled responses per second across these runs. Clinical and signature inference, compilation before the first update, and preemptible checks outside training are excluded from these windows.

The windows run from the first completed update to the indicated checkpoint. Times are from the UTC training log with one-second resolution. They include checkpoint overhead between updates. Mean step time and the wait fraction use the finer monotonic step timers. The post-update interval includes CPU handling and distributed synchronization and cannot isolate queue latency by itself. Generation and policy computations overlap. The number of sampled responses per second divides the number of updates in each window times 256 by wall-clock seconds.

| Run | Updates | Mean step s | Mean post-update ms | P95 ms | Max ms | Post-update share | Responses/s | Min rollout free GiB | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_cfbind_only_g025 | 599 | 16.974 | 2698.18 | 11042.97 | 12638.54 | 15.8959% | 15.037 | 8.61 | 32.65 |
| q9_ddx_cfbind_only_g045 | 599 | 17.034 | 4103.31 | 11556.12 | 13107.03 | 24.0896% | 15.009 | 3.37 | 42.60 |

| Run | First completion | End | Wall s | Least observed s per card | Gaps over 30 s across cards | Mean GPU % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| mg4_ddx_cfbind_only_g025 | 2026-12-25T10:06:28.000Z | 2026-12-25T12:56:26.000Z | 10198.0 | 10196.21 | 0 | 69.71 |
| q9_ddx_cfbind_only_g045 | 2026-12-25T13:30:51.000Z | 2026-12-25T16:21:08.000Z | 10217.0 | 10216.75 | 0 | 75.84 |

Utilization and memory means are time weighted. A second 10-second sampler fills only intervals above three seconds in the one-second series. Intervals still longer than thirty seconds are excluded. The independent 10-second mean is also shown. GPU 2 serves two logical queues sequentially with a single resident engine. These observations describe this seven-device execution. They cannot establish identical throughput or numerical trajectories on eight devices.

| Run | GPU | Assignment | GPU % | 10 s series % | Memory % | Peak memory % | Largest gap s | Extra samples |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_cfbind_only_g025 | 0 | Rollout 0 | 33.969 | 33.692 | 80.784 | 80.7957 | 1.291 | 0 |
| mg4_ddx_cfbind_only_g025 | 1 | Rollout 1 | 35.064 | 35.406 | 80.772 | 80.7957 | 1.208 | 0 |
| mg4_ddx_cfbind_only_g025 | 2 | Rollout 2 and 3 | 70.586 | 71.244 | 80.656 | 80.6573 | 1.209 | 0 |
| mg4_ddx_cfbind_only_g025 | 3 | Policy 0 | 89.536 | 89.539 | 71.891 | 72.1734 | 1.2 | 0 |
| mg4_ddx_cfbind_only_g025 | 4 | Policy 1 | 90.507 | 90.986 | 70.434 | 71.9048 | 1.196 | 0 |
| mg4_ddx_cfbind_only_g025 | 5 | Policy 2 | 87.553 | 87.84 | 70.907 | 71.9902 | 1.258 | 0 |
| mg4_ddx_cfbind_only_g025 | 6 | Policy 3 | 80.751 | 80.728 | 71.52 | 71.9862 | 1.263 | 0 |
| q9_ddx_cfbind_only_g045 | 0 | Rollout 0 | 44.365 | 44.568 | 91.704 | 91.7074 | 1.322 | 0 |
| q9_ddx_cfbind_only_g045 | 1 | Rollout 1 | 45.507 | 44.04 | 91.657 | 91.6585 | 1.297 | 0 |
| q9_ddx_cfbind_only_g045 | 2 | Rollout 2 and 3 | 91.12 | 91.341 | 91.609 | 91.6138 | 1.295 | 0 |
| q9_ddx_cfbind_only_g045 | 3 | Policy 0 | 91.95 | 92.189 | 92.594 | 93.2234 | 1.291 | 0 |
| q9_ddx_cfbind_only_g045 | 4 | Policy 1 | 92.633 | 93.776 | 91.705 | 91.7379 | 1.288 | 0 |
| q9_ddx_cfbind_only_g045 | 5 | Policy 2 | 76.853 | 77.423 | 91.864 | 92.5926 | 1.288 | 0 |
| q9_ddx_cfbind_only_g045 | 6 | Policy 3 | 88.446 | 89.127 | 92.259 | 92.5926 | 1.282 | 0 |

Summary f31a197a4302ea171d2d0b54002506f21fe4ce83f768f872b1deb02f7bb95757. Source-window digests for the one-second and ten-second logs are fdf3eda197cdd48d66f1e1b21884c46dcfa2493787986dcc15a069ad2b42e0fd and 9eca9f664502fbaa818775f51e7c52022b7f2bcc0e67543682f0e47be6fc3d79. A second guarded computation independently reread both streams and matched the summary byte for byte.

## Audit seven GPU timelines through clinical inference · 2026-12-25T16:50:59Z

Across seven GPUs from 2026-12-25T10:01:21.000Z through the end of clinical inference at 2026-12-25T16:47:15.723Z, the wall-time weighted utilization was 68.46%. The two completed training windows averaged 71.14%. The overall figure includes keepalive periods and time outside the identified jobs.

| Window | Wall hours | Mean utilization % | Observed % | Zero readings by time % | Utilization integral in GPU-hours |
| --- | ---: | ---: | ---: | ---: | ---: |
| Training | 5.8202 | 71.142 | 100.000 | 21.781 | 28.9842 |
| Clinical | 0.8789 | 54.375 | 100.000 | 36.063 | 3.3453 |
| Keepalive | 0.0230 | 53.862 | 100.000 | 19.548 | 0.0869 |
| Other | 0.0431 | 1.254 | 100.000 | 98.043 | 0.0038 |
| All | 6.7652 | 68.460 | 100.000 | 24.115 | 32.4201 |

Each guarded window includes initialization and shutdown. Overlapping auxiliary work contributes to measured utilization within that window. Guard times do not isolate kernels by process. Keepalive uses recorded worker launch and release times, including startup. Other covers transitions and computation outside these windows. The utilization integral sums the observed fractions across devices and time. It does not measure useful FLOPs. A zero reading refers to that sampling interval.

The one-second GPU series is supplemented from the ten-second series only for gaps above three seconds. Gaps over 30 seconds after merging contribute no measured time. The source files retain 0 out-of-range readings, excluded before aggregation. The second pass matched the complete receipt. SHA-256 c287b8b28020ed7809c671dee0c1b3021215ede70a2c129dcc44ffa03ab0bc90. Raw one-second input cb6436216b9adf0fab3c3051a17a0dee07e698f1b24ae50cb11474b04a0e9329. Raw ten-second input ee42ba0199403cc744ef9b2745f219ff17ae11869c7ef5e4ddaf36e42c9a1ce9. Keepalive log 925644c7affee52d531208f701dcfca394e8f13781bec0ea114d116b0754b7ab.

## Verify clinical outcomes and paired contrasts for the four registered policies · 2026-12-25T16:51:09Z

Each diagnosis, finding or question is scored from the structured first answer. Invalid responses count as errors. The two backbones each contribute 19 endpoints under four registered policies. Tables show percentages or paired differences in percentage points with 95% percentile intervals. All four policies share every cluster draw within each endpoint. Each draw preserves the evaluation unit for that panel and the original class counts for Derm7pt diagnosis. The intervals use 10,000 draws at seed 2027, conditional on one training seed, without a multiplicity correction.

Process denotes CausalDDx-GRPO-only. Binding denotes CausalDDx-CFBind-only. Full denotes CausalDDx. The last contrast subtracts the process effect without binding from the process effect with binding. The Qwen process coefficient is 0.25 in both process-enabled policies. On MedGemma this coefficient changes from 0.25 without binding to 0.125 with binding. The MedGemma contrast includes this dose change and cannot isolate a process-by-binding interaction.

### MedGemma

| Endpoint | Outcome-GRPO | CausalDDx-GRPO-only | CausalDDx-CFBind-only | CausalDDx |
| --- | ---: | ---: | ---: | ---: |
| Derm7pt BAcc | 55.62 [48.20, 63.03] | 58.05 [50.38, 65.66] | 52.60 [45.37, 60.09] | 55.87 [48.78, 63.04] |
| Derm7pt Mal. Sens. | 52.48 [42.57, 62.38] | 54.46 [44.55, 64.36] | 55.45 [45.54, 65.35] | 57.43 [47.52, 67.33] |
| DDI BAcc | 61.97 [57.68, 66.19] | 61.20 [56.91, 65.39] | 62.50 [58.26, 66.70] | 64.57 [60.28, 68.75] |
| DDI Mal. Sens. | 53.22 [45.62, 60.67] | 54.97 [47.37, 62.43] | 49.12 [41.51, 56.60] | 59.65 [52.05, 67.03] |
| DDI V–VI BAcc | 54.91 [47.28, 62.72] | 54.19 [46.61, 61.90] | 57.74 [50.21, 65.37] | 58.04 [50.08, 65.96] |
| DDI V–VI Mal. Sens. | 37.50 [23.91, 51.52] | 35.42 [22.00, 50.00] | 37.50 [23.91, 51.52] | 43.75 [29.63, 58.00] |
| Fitzpatrick17k BAcc | 76.77 [75.28, 78.21] | 76.67 [75.16, 78.13] | 75.47 [74.00, 76.90] | 76.10 [74.57, 77.56] |
| Fitzpatrick17k Mal. Sens. | 66.47 [64.05, 68.85] | 67.60 [65.21, 69.94] | 61.47 [59.01, 63.90] | 66.80 [64.39, 69.19] |
| MedThinkVQA Acc | 44.31 [40.69, 48.06] | 44.31 [40.69, 48.06] | 43.89 [40.28, 47.64] | 43.89 [40.28, 47.64] |
| Checklist Pos. F1 | 54.26 [49.73, 58.49] | 53.53 [48.93, 57.83] | 45.08 [39.75, 50.09] | 48.65 [43.08, 53.78] |
| Checklist Neg. Spec. | 91.19 [89.50, 92.71] | 92.64 [91.13, 94.01] | 95.74 [94.63, 96.74] | 94.53 [93.09, 95.83] |
| SkinCon all Pos. F1 | 59.97 [58.67, 61.32] | 49.82 [48.67, 51.03] | 58.57 [57.25, 59.92] | 55.87 [54.57, 57.18] |
| SkinCon all Neg. Spec. | 93.55 [93.26, 93.85] | 89.84 [89.44, 90.25] | 93.15 [92.83, 93.47] | 92.30 [91.95, 92.65] |
| SkinCon seen Pos. F1 | 62.92 [61.62, 64.27] | 63.30 [61.96, 64.68] | 62.38 [61.06, 63.73] | 62.84 [61.50, 64.21] |
| SkinCon seen Neg. Spec. | 92.70 [92.38, 93.01] | 93.12 [92.80, 93.45] | 92.56 [92.23, 92.89] | 92.85 [92.53, 93.18] |
| SkinCon unseen Pos. F1 | 25.85 [20.30, 31.39] | 8.72 [6.73, 10.79] | 21.33 [16.47, 26.20] | 14.03 [10.59, 17.54] |
| SkinCon unseen Neg. Spec. | 96.64 [96.02, 97.24] | 77.97 [76.70, 79.26] | 95.29 [94.60, 95.98] | 90.31 [89.37, 91.26] |
| IU-Xray Pos. F1 | 83.33 [73.56, 91.09] | 83.87 [74.23, 91.59] | 84.21 [74.72, 91.85] | 84.78 [75.32, 92.31] |
| IU-Xray Neg. Spec. | 99.10 [98.24, 99.82] | 99.46 [98.75, 100.00] | 99.28 [98.53, 99.82] | 99.64 [99.08, 100.00] |

| Endpoint | Process vs outcome | Binding vs outcome | Full vs outcome | Binding vs process | Full vs process | Full vs binding | Mixed-dose four-policy contrast |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Derm7pt BAcc | +2.42 [-2.81, +7.68] | -3.03 [-8.69, +2.45] | +0.25 [-6.15, +6.34] | -5.45 [-10.56, -0.87] | -2.18 [-7.14, +2.57] | +3.27 [-2.66, +9.29] | +0.85 [-6.67, +8.04] |
| Derm7pt Mal. Sens. | +1.98 [-2.97, +6.93] | +2.97 [+0.00, +6.93] | +4.95 [+0.99, +9.90] | +0.99 [-3.96, +5.94] | +2.97 [-0.99, +7.92] | +1.98 [-1.98, +6.93] | +0.00 [-5.94, +4.95] |
| DDI BAcc | -0.77 [-3.80, +2.28] | +0.53 [-1.65, +2.54] | +2.60 [-0.72, +6.03] | +1.30 [-1.60, +4.14] | +3.37 [+0.81, +5.98] | +2.07 [-1.14, +5.38] | +2.84 [-0.60, +6.20] |
| DDI Mal. Sens. | +1.75 [-3.51, +6.94] | -4.09 [-7.69, -1.10] | +6.43 [+0.57, +12.29] | -5.85 [-10.80, -1.16] | +4.68 [+0.00, +9.34] | +10.53 [+5.00, +16.17] | +8.77 [+3.03, +14.55] |
| DDI V–VI BAcc | -0.73 [-6.08, +4.47] | +2.83 [+0.94, +4.88] | +3.12 [-3.62, +9.82] | +3.56 [-1.55, +8.97] | +3.85 [-2.33, +10.01] | +0.29 [-6.43, +6.99] | +1.02 [-5.43, +7.35] |
| DDI V–VI Mal. Sens. | -2.08 [-11.43, +6.82] | +0.00 [+0.00, +0.00] | +6.25 [-6.00, +18.37] | +2.08 [-6.82, +11.43] | +8.33 [-2.56, +19.64] | +6.25 [-6.00, +18.37] | +8.33 [-2.56, +19.64] |
| Fitzpatrick17k BAcc | -0.10 [-1.23, +0.97] | -1.30 [-2.17, -0.46] | -0.67 [-1.76, +0.41] | -1.20 [-2.32, -0.06] | -0.57 [-1.37, +0.23] | +0.63 [-0.46, +1.71] | +0.73 [-0.40, +1.88] |
| Fitzpatrick17k Mal. Sens. | +1.13 [-0.66, +2.93] | -5.00 [-6.46, -3.60] | +0.33 [-1.38, +2.08] | -6.13 [-7.99, -4.33] | -0.80 [-2.04, +0.41] | +5.33 [+3.67, +7.07] | +4.20 [+2.40, +6.04] |
| MedThinkVQA Acc | +0.00 [-2.08, +2.08] | -0.42 [-1.67, +0.69] | -0.42 [-2.36, +1.53] | -0.42 [-2.64, +1.81] | -0.42 [-2.08, +1.25] | +0.00 [-1.94, +1.94] | +0.00 [-1.94, +1.94] |
| Checklist Pos. F1 | -0.73 [-2.58, +0.98] | -9.18 [-11.94, -6.50] | -5.61 [-8.51, -2.99] | -8.45 [-11.37, -5.56] | -4.88 [-7.90, -2.03] | +3.57 [+1.43, +5.69] | +4.30 [+1.60, +7.01] |
| Checklist Neg. Spec. | +1.45 [+0.72, +2.22] | +4.55 [+3.62, +5.56] | +3.34 [+2.42, +4.32] | +3.10 [+2.17, +4.06] | +1.89 [+1.10, +2.73] | -1.21 [-2.02, -0.44] | -2.66 [-3.68, -1.67] |
| SkinCon all Pos. F1 | -10.15 [-10.96, -9.36] | -1.41 [-1.99, -0.81] | -4.11 [-4.83, -3.37] | +8.75 [+7.90, +9.61] | +6.05 [+5.32, +6.78] | -2.70 [-3.31, -2.09] | +7.45 [+6.66, +8.23] |
| SkinCon all Neg. Spec. | -3.71 [-4.01, -3.42] | -0.40 [-0.55, -0.26] | -1.25 [-1.47, -1.04] | +3.31 [+3.02, +3.61] | +2.46 [+2.22, +2.71] | -0.85 [-1.03, -0.67] | +2.86 [+2.60, +3.13] |
| SkinCon seen Pos. F1 | +0.37 [-0.18, +0.92] | -0.54 [-1.11, +0.05] | -0.08 [-0.69, +0.54] | -0.91 [-1.57, -0.24] | -0.45 [-1.14, +0.24] | +0.46 [-0.03, +0.96] | +0.09 [-0.65, +0.82] |
| SkinCon seen Neg. Spec. | +0.43 [+0.27, +0.58] | -0.14 [-0.29, +0.02] | +0.15 [+0.00, +0.31] | -0.56 [-0.74, -0.39] | -0.27 [-0.45, -0.09] | +0.29 [+0.15, +0.43] | -0.14 [-0.34, +0.07] |
| SkinCon unseen Pos. F1 | -17.13 [-21.25, -13.07] | -4.52 [-6.68, -2.49] | -11.82 [-14.78, -8.90] | +12.62 [+9.08, +16.09] | +5.31 [+3.33, +7.25] | -7.30 [-9.65, -5.00] | +9.83 [+6.72, +12.98] |
| SkinCon unseen Neg. Spec. | -18.67 [-19.81, -17.58] | -1.35 [-1.72, -1.00] | -6.33 [-7.08, -5.59] | +17.32 [+16.25, +18.41] | +12.34 [+11.51, +13.17] | -4.98 [-5.65, -4.32] | +13.69 [+12.80, +14.61] |
| IU-Xray Pos. F1 | +0.54 [-3.08, +4.13] | +0.88 [+0.00, +3.06] | +1.45 [-2.55, +5.54] | +0.34 [-2.57, +3.69] | +0.91 [+0.00, +3.17] | +0.57 [-3.05, +4.11] | +0.03 [-2.60, +2.69] |
| IU-Xray Neg. Spec. | +0.36 [+0.00, +0.91] | +0.18 [+0.00, +0.55] | +0.54 [+0.00, +1.23] | -0.18 [-0.55, +0.00] | +0.18 [+0.00, +0.55] | +0.36 [+0.00, +0.91] | +0.00 [-0.53, +0.53] |

### Qwen

| Endpoint | Outcome-GRPO | CausalDDx-GRPO-only | CausalDDx-CFBind-only | CausalDDx |
| --- | ---: | ---: | ---: | ---: |
| Derm7pt BAcc | 57.20 [50.70, 63.54] | 61.58 [55.24, 67.77] | 61.06 [54.40, 67.69] | 55.70 [48.80, 63.08] |
| Derm7pt Mal. Sens. | 60.40 [50.50, 69.31] | 67.33 [58.42, 76.24] | 55.45 [45.54, 65.35] | 62.38 [52.48, 71.29] |
| DDI BAcc | 64.85 [60.82, 68.86] | 64.13 [60.11, 67.98] | 64.62 [60.57, 68.61] | 65.17 [61.03, 69.30] |
| DDI Mal. Sens. | 71.35 [64.42, 77.98] | 74.85 [68.06, 81.22] | 71.93 [65.03, 78.41] | 67.25 [60.22, 74.25] |
| DDI V–VI BAcc | 59.04 [51.00, 67.11] | 61.01 [52.99, 68.63] | 58.73 [50.65, 66.78] | 60.83 [52.78, 68.75] |
| DDI V–VI Mal. Sens. | 58.33 [44.00, 72.34] | 66.67 [52.73, 80.00] | 58.33 [43.90, 72.22] | 56.25 [41.86, 70.37] |
| Fitzpatrick17k BAcc | 77.67 [76.18, 79.14] | 78.87 [77.41, 80.32] | 77.93 [76.46, 79.39] | 77.50 [76.03, 78.97] |
| Fitzpatrick17k Mal. Sens. | 70.20 [67.87, 72.51] | 74.53 [72.30, 76.72] | 71.47 [69.19, 73.75] | 68.93 [66.58, 71.28] |
| MedThinkVQA Acc | 43.33 [39.72, 46.94] | 43.19 [39.58, 46.81] | 43.19 [39.58, 46.94] | 43.61 [40.00, 47.22] |
| Checklist Pos. F1 | 61.98 [58.28, 65.48] | 58.00 [53.43, 62.17] | 61.22 [57.41, 64.71] | 59.97 [55.82, 63.74] |
| Checklist Neg. Spec. | 89.21 [87.62, 90.73] | 93.90 [92.64, 95.09] | 89.06 [87.45, 90.55] | 91.00 [89.47, 92.45] |
| SkinCon all Pos. F1 | 62.85 [61.55, 64.15] | 64.52 [63.15, 65.89] | 61.59 [60.26, 62.91] | 62.33 [61.04, 63.63] |
| SkinCon all Neg. Spec. | 94.42 [94.16, 94.68] | 95.30 [95.06, 95.53] | 93.76 [93.47, 94.05] | 94.02 [93.75, 94.30] |
| SkinCon seen Pos. F1 | 65.59 [64.29, 66.89] | 67.13 [65.74, 68.49] | 64.63 [63.32, 65.95] | 65.13 [63.84, 66.43] |
| SkinCon seen Neg. Spec. | 93.58 [93.29, 93.87] | 94.50 [94.22, 94.77] | 93.04 [92.72, 93.35] | 93.26 [92.96, 93.57] |
| SkinCon unseen Pos. F1 | 28.28 [22.39, 34.04] | 28.57 [22.38, 34.60] | 28.94 [23.58, 34.06] | 31.01 [25.40, 36.29] |
| SkinCon unseen Neg. Spec. | 97.44 [97.01, 97.85] | 98.17 [97.79, 98.52] | 96.36 [95.82, 96.88] | 96.77 [96.28, 97.25] |
| IU-Xray Pos. F1 | 86.02 [77.08, 93.33] | 86.02 [77.08, 93.33] | 88.42 [80.00, 95.00] | 88.42 [80.00, 95.00] |
| IU-Xray Neg. Spec. | 99.64 [99.09, 100.00] | 99.64 [99.09, 100.00] | 99.64 [99.09, 100.00] | 99.64 [99.09, 100.00] |

| Endpoint | Process vs outcome | Binding vs outcome | Full vs outcome | Binding vs process | Full vs process | Full vs binding | Matched-dose interaction |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Derm7pt BAcc | +4.38 [+1.79, +7.35] | +3.87 [-0.39, +8.57] | -1.50 [-7.52, +4.16] | -0.52 [-4.70, +4.06] | -5.88 [-12.07, -0.07] | -5.36 [-11.35, +0.44] | -9.75 [-16.70, -3.17] |
| Derm7pt Mal. Sens. | +6.93 [+1.98, +11.88] | -4.95 [-10.89, +0.00] | +1.98 [-2.97, +6.93] | -11.88 [-18.81, -5.94] | -4.95 [-10.89, +0.00] | +6.93 [+0.99, +12.87] | +0.00 [-7.92, +7.92] |
| DDI BAcc | -0.72 [-3.71, +2.31] | -0.22 [-2.33, +1.94] | +0.32 [-2.52, +3.20] | +0.50 [-2.43, +3.41] | +1.04 [-1.41, +3.38] | +0.55 [-2.46, +3.52] | +1.27 [-2.28, +4.59] |
| DDI Mal. Sens. | +3.51 [-1.69, +8.76] | +0.58 [-3.21, +4.52] | -4.09 [-9.14, +0.69] | -2.92 [-7.98, +1.89] | -7.60 [-11.80, -3.91] | -4.68 [-9.94, +0.61] | -8.19 [-14.46, -2.44] |
| DDI V–VI BAcc | +1.97 [-4.32, +8.52] | -0.31 [-4.74, +4.26] | +1.79 [-3.52, +7.19] | -2.28 [-8.70, +3.86] | -0.18 [-5.40, +4.52] | +2.10 [-4.02, +8.07] | +0.14 [-7.63, +7.20] |
| DDI V–VI Mal. Sens. | +8.33 [-2.44, +20.37] | +0.00 [-8.16, +8.62] | -2.08 [-11.48, +7.27] | -8.33 [-20.00, +2.38] | -10.42 [-19.61, -2.27] | -2.08 [-13.04, +8.89] | -10.42 [-25.00, +2.27] |
| Fitzpatrick17k BAcc | +1.20 [+0.20, +2.21] | +0.27 [-0.39, +0.92] | -0.17 [-1.12, +0.81] | -0.93 [-1.92, +0.03] | -1.37 [-2.18, -0.55] | -0.43 [-1.39, +0.53] | -1.63 [-2.67, -0.57] |
| Fitzpatrick17k Mal. Sens. | +4.33 [+2.78, +5.95] | +1.27 [+0.27, +2.26] | -1.27 [-2.81, +0.27] | -3.07 [-4.58, -1.57] | -5.60 [-6.90, -4.32] | -2.53 [-4.05, -1.00] | -6.87 [-8.58, -5.21] |
| MedThinkVQA Acc | -0.14 [-0.97, +0.69] | -0.14 [-0.69, +0.28] | +0.28 [-0.69, +1.25] | +0.00 [-0.97, +0.97] | +0.42 [-0.42, +1.25] | +0.42 [-0.56, +1.39] | +0.56 [-0.42, +1.53] |
| Checklist Pos. F1 | -3.97 [-6.38, -1.77] | -0.76 [-2.19, +0.63] | -2.01 [-4.08, -0.11] | +3.21 [+0.99, +5.56] | +1.96 [+0.15, +3.86] | -1.25 [-3.05, +0.42] | +2.73 [+0.67, +4.95] |
| Checklist Neg. Spec. | +4.70 [+3.71, +5.72] | -0.15 [-0.86, +0.54] | +1.79 [+0.98, +2.62] | -4.84 [-5.88, -3.85] | -2.90 [-3.69, -2.18] | +1.94 [+1.20, +2.69] | -2.76 [-3.74, -1.81] |
| SkinCon all Pos. F1 | +1.68 [+1.08, +2.28] | -1.26 [-1.84, -0.69] | -0.51 [-1.05, +0.05] | -2.93 [-3.72, -2.17] | -2.19 [-2.91, -1.46] | +0.75 [+0.36, +1.14] | -0.93 [-1.62, -0.23] |
| SkinCon all Neg. Spec. | +0.88 [+0.76, +1.00] | -0.66 [-0.78, -0.54] | -0.39 [-0.51, -0.28] | -1.54 [-1.69, -1.39] | -1.27 [-1.41, -1.13] | +0.27 [+0.18, +0.36] | -0.61 [-0.75, -0.48] |
| SkinCon seen Pos. F1 | +1.54 [+0.95, +2.13] | -0.96 [-1.50, -0.43] | -0.46 [-0.97, +0.07] | -2.50 [-3.22, -1.78] | -2.00 [-2.68, -1.30] | +0.50 [+0.11, +0.89] | -1.04 [-1.72, -0.35] |
| SkinCon seen Neg. Spec. | +0.92 [+0.79, +1.05] | -0.54 [-0.67, -0.41] | -0.32 [-0.45, -0.19] | -1.46 [-1.63, -1.30] | -1.24 [-1.39, -1.09] | +0.22 [+0.12, +0.33] | -0.70 [-0.85, -0.54] |
| SkinCon unseen Pos. F1 | +0.29 [-2.53, +2.85] | +0.66 [-2.47, +4.02] | +2.73 [-0.39, +6.14] | +0.36 [-3.74, +4.67] | +2.44 [-1.70, +6.84] | +2.08 [+0.65, +3.61] | +1.78 [-1.21, +5.06] |
| SkinCon unseen Neg. Spec. | +0.73 [+0.51, +0.97] | -1.08 [-1.36, -0.83] | -0.67 [-0.89, -0.46] | -1.81 [-2.16, -1.48] | -1.40 [-1.71, -1.10] | +0.41 [+0.24, +0.60] | -0.32 [-0.60, -0.03] |
| IU-Xray Pos. F1 | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.41] | +2.40 [+0.00, +6.41] | +2.40 [+0.00, +6.41] | +2.40 [+0.00, +6.41] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| IU-Xray Neg. Spec. | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |

| Backbone | Panel | Questions | Groups | Draw digest |
| --- | --- | ---: | ---: | ---: |
| MedGemma | Derm7pt | 395 | 395 | 0b919f7c569336bf21ed4d2c4d9f01ee5f8bede6a2daccff7d365a64489f56ff |
| MedGemma | DDI | 656 | 656 | c52a98462ca4e4d7f9adc4f9fd4b7806f2e168fcbd4373c7c0d08d6959c36e61 |
| MedGemma | DDI-V-VI | 207 | 207 | dbcbe29d2123701e6e34f3a015cf33abfea9ff8bcf2525b6e3a7572446ba48f5 |
| MedGemma | Fitzpatrick17k | 3000 | 3000 | 1f1e632e53c7cad75c8af82bc46c70da110e06a708999f6582524b0d735fb8ea |
| MedGemma | MedThinkVQA | 720 | 720 | b95296a95ae98a02ef6d33453753a9bc07b5bb5dc4718a59c5fd400611bc770b |
| MedGemma | Derm7pt_findings | 2765 | 395 | 5b04607b4f8c8d6bf136c3753950b57fb00fc66639d1c4f8ee0cfce551995be7 |
| MedGemma | SkinCon | 31008 | 644 | ff76ebe2a86ecb9e4009a0523a2c47367f6b8cc1d4dd92d066e674b426701ccd |
| MedGemma | SkinCon_seen | 24548 | 644 | ff76ebe2a86ecb9e4009a0523a2c47367f6b8cc1d4dd92d066e674b426701ccd |
| MedGemma | SkinCon_unseen | 6460 | 644 | ff76ebe2a86ecb9e4009a0523a2c47367f6b8cc1d4dd92d066e674b426701ccd |
| MedGemma | IU-Xray | 607 | 338 | 83289c47469b040dfffe3ce3e4d7fa3a7a728e5fddd3430f7679692770e0855e |
| Qwen | Derm7pt | 395 | 395 | 0b919f7c569336bf21ed4d2c4d9f01ee5f8bede6a2daccff7d365a64489f56ff |
| Qwen | DDI | 656 | 656 | c52a98462ca4e4d7f9adc4f9fd4b7806f2e168fcbd4373c7c0d08d6959c36e61 |
| Qwen | DDI-V-VI | 207 | 207 | dbcbe29d2123701e6e34f3a015cf33abfea9ff8bcf2525b6e3a7572446ba48f5 |
| Qwen | Fitzpatrick17k | 3000 | 3000 | 1f1e632e53c7cad75c8af82bc46c70da110e06a708999f6582524b0d735fb8ea |
| Qwen | MedThinkVQA | 720 | 720 | b95296a95ae98a02ef6d33453753a9bc07b5bb5dc4718a59c5fd400611bc770b |
| Qwen | Derm7pt_findings | 2765 | 395 | 5b04607b4f8c8d6bf136c3753950b57fb00fc66639d1c4f8ee0cfce551995be7 |
| Qwen | SkinCon | 31008 | 644 | ff76ebe2a86ecb9e4009a0523a2c47367f6b8cc1d4dd92d066e674b426701ccd |
| Qwen | SkinCon_seen | 24548 | 644 | ff76ebe2a86ecb9e4009a0523a2c47367f6b8cc1d4dd92d066e674b426701ccd |
| Qwen | SkinCon_unseen | 6460 | 644 | ff76ebe2a86ecb9e4009a0523a2c47367f6b8cc1d4dd92d066e674b426701ccd |
| Qwen | IU-Xray | 607 | 338 | 83289c47469b040dfffe3ce3e4d7fa3a7a728e5fddd3430f7679692770e0855e |

A fresh computation matched all 152 policy intervals and 266 contrast intervals byte for byte. Protocol 2045e4b2a5482122ba3678d7a85bc578dd97d18efee67a178a06f76e08b57f9e. Results 591b77d3e49ed5594fa4d728f96e2956dbcce872f4c6a90fef1e04fff70fb006. The paired contrasts share their point estimates and underlying prediction files with the separate two-policy analyses.

## Replay the saved first-mention training queues · 2026-12-25T16:51:53Z

The queues after MedGemma updates 3, 150, 151, 200 and 400 and Qwen updates 3, 200, 201 and 400 provided the following updates. All 96 prompt occurrences in the three common snapshots matched the signed historical digest. The replay checked the sampled diagnosis against a decode-only tokenizer and independently located its token boundaries by exact prefix equality. It verified the prefix digest, length, assigned citation and signed claim records on the selected responses. Findings and diagnosis fallbacks use jointly encoded direct answers. Each Derm1M claim retained unit information weight and no Derm1M response supplied a counterfactual pair.

| Policy | Responses | Eligible | First diagnosis | Fallback | Binary direct | Derm1M claims |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_cfbind_only_g025 | 1280 | 449 | 98 | 0 | 351 | 1169 |
| q9_ddx_cfbind_only_g045 | 1024 | 359 | 88 | 0 | 271 | 856 |

The diagnostic counts repeated training draws and does not select a policy. Queue verifier SHA-256 480716120e45f255baa1d08237900f308e8d697315ee612c84c11463e1d8f1bc.

## Separate clinical and concurrent work on the seven devices · 2026-12-25T16:52:10Z

The seven cards averaged 54.38% utilization over the two clinical windows and 72.77% during the clinical child processes themselves. The six devices outside each final shard supplied 2.59362 GPU-hours after their initial ranks exited. Named auxiliary jobs held those devices for 1.43376 GPU-hours, or 55.28% of the available time. Those jobs are reported separately below.

| Backbone | Final device | Elapsed min | Released GPU-h | Reassigned GPU-h | Assigned % | Auxiliary jobs | Maximum overrun s | Window utilization % |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma-4B | 4 | 27.75 | 1.35971 | 0.64923 | 47.75 | 24 | 0.000 | 47.38 |
| Qwen3.5-9B | 0 | 24.98 | 1.23391 | 0.78453 | 63.58 | 24 | 0.000 | 62.15 |

| Activity | Allocated GPU-h | Observed GPU-h | Coverage % | Utilization integral GPU-h | Utilization % | Time at zero % | Mean memory % |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Fixed training and validation contexts | 0.27826 | 0.27826 | 100.00 | 0.15105 | 54.28 | 27.56 | 23.13 |
| Teacher-forced option order checks | 0.19044 | 0.19044 | 100.00 | 0.09968 | 52.34 | 25.84 | 23.03 |
| Final projection precision audit | 0.18883 | 0.18883 | 100.00 | 0.09899 | 52.42 | 27.05 | 26.78 |
| Development predictions and view checks | 0.77623 | 0.77623 | 100.00 | 0.40377 | 52.02 | 40.93 | 62.05 |
| Initial clinical ranks | 3.12071 | 3.12071 | 100.00 | 2.26829 | 72.68 | 15.98 | 82.34 |
| Last clinical rank | 0.43728 | 0.43728 | 100.00 | 0.32089 | 73.38 | 15.64 | 83.96 |
| Released outside named work | 1.15986 | 1.15986 | 100.00 | 0.00248 | 0.21 | 99.70 | 0.11 |
| Startup and transitions | 0.00056 | 0.00056 | 100.00 | 0.00010 | 18.77 | 81.23 | 0.00 |
| Entire clinical windows | 6.15217 | 6.15217 | 100.00 | 3.34525 | 54.38 | 36.06 | 58.16 |

We monitored each clinical process through its Linux process descriptor. The first MedGemma-4B observer used an interpreter without pidfd_open. The system interpreter attached before any rank exited, and kernel timestamps recover every start. Process start times use kernel birth ticks and exit times use descriptor readiness. The process windows include startup and shutdown. For the six devices outside the final rank, released time begins at the exit of each initial process and ends when the clinical guard closes. The auxiliary guards identify a single device each. Their windows are clipped to the clinical guard for this accounting. A positive overrun denotes work continuing past that boundary. Intervals outside named work can include dispatch latency. Every card interval is counted once.

One-second hardware counters are integrated by duration. The independent ten-second series supplements gaps longer than three seconds. After merging, gaps over thirty seconds are excluded. The time integral of observed utilization does not identify kernels, energy or useful operations. We verified each profile by byte replay. All figures concern scheduling only.

| Backbone | Clinical process timings | Window accounting | One-second samples | Ten-second samples |
| --- | --- | --- | --- | --- |
| MedGemma-4B | 2b56d66618f0f56a786aba12d61589e2a9fddb0ea1d5e9a48224a40063a0d6b3 | 05b8a2282e9dbd3e9afce5ebd89761a774c7fc490ac1371d642f44d8d69cb97a | 3cb792c330e46f9bd2c8bbea9aae0f35b1f52c22506277acd081eb42e53c91e2 | bbb05f96f6c10f50f656ff91229a2cb4344b4fa58bb249f7cdb88a23127bf585 |
| Qwen3.5-9B | 7b209685f8ac699b31e9a87deab1879c3c6de6a2587e710788eedd145a845caa | 73b2942058c6e3e8bb6375cc1a9aeefbd09eb5f9c891aa23135664bb8abedb18 | 16238d9ba94eb2d632f8a12ee413410ac7e7c93d76272918dcdb1079269710cf | b063933ea93c5347ec0474ed758e1e1b29cc4e63685c7a660303c52f26a906ab |

## Reproduce the four-policy clinical intervals by direct cluster sampling · 2026-12-25T16:53:07Z

A second CPU implementation reproduced 152 policy intervals and 266 paired contrast intervals. Across all 1,254 estimates and interval limits the largest absolute difference was 3.33e-16 in probability units. Both passes matched the original cluster-index digests for all ten panels and subsets on each backbone.

The programs shared the sealed first-answer reader, identities and sampling contract. The check formed separate success and error counts, gathered sampled clusters by index, formed contrasts by direct subtraction and interpolated the two percentiles from sorted samples. It used the same 10,000 draws at seed 2027. The Derm7pt diagnosis bootstrap preserved all five class sizes. These intervals condition on the observed training runs. This numerical check cannot remove the difference in process settings across the MedGemma configurations.

The verification code passed 29 synthetic tests and rejected an unsigned study before reading clinical answers. Its preclinical simulation exercised all 418 intervals twice. No estimate was used for selection. Verification code be8b12d9e4b29b778d39cb77af6da9d341365aee. Signed primary 591b77d3e49ed5594fa4d728f96e2956dbcce872f4c6a90fef1e04fff70fb006. Replay 6c2288d80df93b38a0d5c702fa5600f2c7938c8f89e18f2885b567a50475c900.

## Check the clinical contrasts against simultaneous bootstrap bands · 2026-12-25T16:54:05Z

Of the 266 registered contrasts, 124 marginal percentile intervals exclude zero. The secondary simultaneous bands exclude zero for 83 contrasts, with 34 positive and 49 negative. Another 172 bands include zero and 11 bootstrap distributions have negligible dispersion. This check covers the clinical family only. It does not address prior model development or variation across training seeds.

A denotes Outcome-GRPO, B denotes CausalDDx-GRPO-only, C denotes CausalDDx-CFBind-only and D denotes CausalDDx. Cells show differences in percentage points with approximate simultaneous bands in brackets. Bold indicates a band excluding zero before rounding. A dash marks a bootstrap standard deviation at or below 1e−12. The final column is a descriptive difference of differences. The MedGemma-4B process weights differ between B and D. Even at the same nominal process weight, the comparison changes the reward bundle, so this column cannot isolate an interaction between individual reward terms.

The archive passed the ordered cluster and shared draw checks for each panel. Within each draw we took the maximum absolute standardized deviation over both backbones, all endpoints and all contrasts in that panel. We used the 9,951st of 10,000 ordered maxima with a 0.005 allocation per panel and no assumption of independence between panels. The two implementations agreed to a maximum absolute difference of 5.55e-14. The primary marginal intervals remain available in the four-policy scorecard.

### MedGemma-4B simultaneous sensitivity bands

| Panel | Metric | B − A | C − A | D − A | C − B | D − B | D − C | D − C − B + A |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | BAcc | +2.42 [-8.04, 12.89] | -3.03 [-14.33, 8.28] | +0.25 [-12.44, 12.93] | -5.45 [-15.34, 4.43] | -2.18 [-12.04, 7.68] | +3.27 [-8.75, 15.29] | +0.85 [-14.00, 15.69] |
| Derm7pt | Mal. Sens. | +1.98 [-7.78, 11.74] | +2.97 [-3.68, 9.62] | +4.95 [-3.67, 13.57] | +0.99 [-9.58, 11.56] | +2.97 [-5.78, 11.72] | +1.98 [-7.63, 11.59] | +0.00 [-11.06, 11.06] |
| DDI | BAcc | -0.77 [-6.58, 5.04] | +0.53 [-3.48, 4.54] | +2.60 [-3.80, 9.00] | +1.30 [-4.17, 6.77] | +3.37 [-1.59, 8.33] | +2.07 [-4.11, 8.25] | +2.84 [-3.62, 9.30] |
| DDI | Mal. Sens. | +1.75 [-8.30, 11.81] | -4.09 [-10.59, 2.40] | +6.43 [-4.82, 17.69] | -5.85 [-15.03, 3.33] | +4.68 [-3.98, 13.34] | +10.53 [-0.25, 21.30] | +8.77 [-2.33, 19.88] |
| DDI V–VI | BAcc | -0.73 [-10.72, 9.26] | +2.83 [-0.94, 6.60] | +3.12 [-9.67, 15.92] | +3.56 [-6.32, 13.44] | +3.85 [-7.81, 15.51] | +0.29 [-12.31, 12.90] | +1.02 [-11.13, 13.17] |
| DDI V–VI | Mal. Sens. | -2.08 [-19.51, 15.35] | +0.00 [—] | +6.25 [-16.80, 29.30] | +2.08 [-15.35, 19.51] | +8.33 [-13.22, 29.89] | +6.25 [-16.80, 29.30] | +8.33 [-13.22, 29.89] |
| Fitzpatrick17k | BAcc | -0.10 [-2.20, 2.00] | -1.30 [-2.91, 0.31] | -0.67 [-2.74, 1.41] | -1.20 [-3.34, 0.94] | -0.57 [-2.11, 0.98] | +0.63 [-1.42, 2.69] | +0.73 [-1.45, 2.91] |
| Fitzpatrick17k | Mal. Sens. | +1.13 [-2.28, 4.54] | **-5.00 [-7.71, -2.29]** | +0.33 [-2.97, 3.64] | **-6.13 [-9.64, -2.62]** | -0.80 [-3.15, 1.55] | **+5.33 [2.07, 8.60]** | **+4.20 [0.74, 7.66]** |
| MedThinkVQA | Acc | +0.00 [-3.79, 3.79] | -0.42 [-2.58, 1.75] | -0.42 [-3.97, 3.14] | -0.42 [-4.39, 3.56] | -0.42 [-3.47, 2.64] | +0.00 [-3.54, 3.54] | +0.00 [-3.54, 3.54] |
| Derm7pt findings | Pos F1 | -0.73 [-4.12, 2.66] | **-9.18 [-14.39, -3.97]** | **-5.61 [-10.93, -0.29]** | **-8.45 [-14.02, -2.88]** | -4.88 [-10.45, 0.69] | +3.57 [-0.46, 7.60] | +4.30 [-0.86, 9.46] |
| Derm7pt findings | Neg. Spec. | **+1.45 [0.02, 2.89]** | **+4.55 [2.70, 6.40]** | **+3.34 [1.53, 5.15]** | **+3.10 [1.30, 4.89]** | **+1.89 [0.32, 3.45]** | -1.21 [-2.70, 0.28] | **-2.66 [-4.57, -0.75]** |
| IU-Xray | Pos F1 | +0.54 [-7.50, 8.57] | +0.88 [-3.12, 4.87] | +1.45 [-7.58, 10.48] | +0.34 [-6.60, 7.28] | +0.91 [-3.27, 5.09] | +0.57 [-7.49, 8.64] | +0.03 [-5.73, 5.80] |
| IU-Xray | Neg. Spec. | +0.36 [-0.76, 1.48] | +0.18 [-0.62, 0.98] | +0.54 [-0.84, 1.92] | -0.18 [-0.97, 0.61] | +0.18 [-0.63, 0.99] | +0.36 [-0.76, 1.48] | +0.00 [-1.14, 1.14] |
| SkinCon | Pos F1 | **-10.15 [-11.67, -8.64]** | **-1.41 [-2.51, -0.30]** | **-4.11 [-5.47, -2.74]** | **+8.75 [7.13, 10.37]** | **+6.05 [4.68, 7.42]** | **-2.70 [-3.84, -1.56]** | **+7.45 [5.97, 8.94]** |
| SkinCon | Neg. Spec. | **-3.71 [-4.26, -3.16]** | **-0.40 [-0.68, -0.12]** | **-1.25 [-1.65, -0.85]** | **+3.31 [2.76, 3.86]** | **+2.46 [2.00, 2.92]** | **-0.85 [-1.19, -0.51]** | **+2.86 [2.37, 3.35]** |
| SkinCon seen | Pos F1 | +0.37 [-0.66, 1.41] | -0.54 [-1.63, 0.54] | -0.08 [-1.23, 1.07] | -0.91 [-2.17, 0.34] | -0.45 [-1.74, 0.84] | +0.46 [-0.46, 1.39] | +0.09 [-1.28, 1.46] |
| SkinCon seen | Neg. Spec. | **+0.43 [0.14, 0.71]** | -0.14 [-0.43, 0.16] | +0.15 [-0.15, 0.45] | **-0.56 [-0.90, -0.23]** | -0.27 [-0.61, 0.07] | **+0.29 [0.04, 0.55]** | -0.14 [-0.52, 0.25] |
| SkinCon unseen | Pos F1 | **-17.13 [-25.03, -9.24]** | **-4.52 [-8.48, -0.55]** | **-11.82 [-17.51, -6.13]** | **+12.62 [5.93, 19.30]** | **+5.31 [1.52, 9.10]** | **-7.30 [-11.74, -2.86]** | **+9.83 [3.91, 15.76]** |
| SkinCon unseen | Neg. Spec. | **-18.67 [-20.83, -16.52]** | **-1.35 [-2.04, -0.67]** | **-6.33 [-7.76, -4.90]** | **+17.32 [15.25, 19.40]** | **+12.34 [10.75, 13.94]** | **-4.98 [-6.26, -3.70]** | **+13.69 [11.98, 15.41]** |

### Qwen3.5-9B simultaneous sensitivity bands

| Panel | Metric | B − A | C − A | D − A | C − B | D − B | D − C | D − C − B + A |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | BAcc | +4.38 [-1.26, 10.02] | +3.87 [-5.30, 13.03] | -1.50 [-13.22, 10.22] | -0.52 [-9.43, 8.39] | -5.88 [-18.03, 6.27] | -5.36 [-17.34, 6.61] | -9.75 [-23.53, 4.04] |
| Derm7pt | Mal. Sens. | +6.93 [-3.11, 16.97] | -4.95 [-16.48, 6.58] | +1.98 [-7.63, 11.59] | -11.88 [-24.47, 0.71] | -4.95 [-15.26, 5.36] | +6.93 [-5.79, 19.65] | +0.00 [-15.84, 15.84] |
| DDI | BAcc | -0.72 [-6.48, 5.04] | -0.22 [-4.28, 3.83] | +0.32 [-5.18, 5.83] | +0.50 [-5.13, 6.12] | +1.04 [-3.57, 5.66] | +0.55 [-5.28, 6.38] | +1.27 [-5.29, 7.82] |
| DDI | Mal. Sens. | +3.51 [-6.43, 13.45] | +0.58 [-6.75, 7.92] | -4.09 [-13.68, 5.49] | -2.92 [-12.50, 6.65] | **-7.60 [-15.18, -0.02]** | -4.68 [-14.88, 5.52] | -8.19 [-19.62, 3.24] |
| DDI V–VI | BAcc | +1.97 [-10.21, 14.14] | -0.31 [-8.85, 8.22] | +1.79 [-8.39, 11.97] | -2.28 [-14.20, 9.64] | -0.18 [-9.70, 9.34] | +2.10 [-9.43, 13.63] | +0.14 [-13.96, 14.24] |
| DDI V–VI | Mal. Sens. | +8.33 [-13.71, 30.37] | +0.00 [-15.82, 15.82] | -2.08 [-19.82, 15.65] | -8.33 [-30.08, 13.42] | -10.42 [-26.95, 6.12] | -2.08 [-22.97, 18.80] | -10.42 [-36.07, 15.23] |
| Fitzpatrick17k | BAcc | +1.20 [-0.72, 3.12] | +0.27 [-0.98, 1.51] | -0.17 [-2.01, 1.67] | -0.93 [-2.80, 0.94] | -1.37 [-2.91, 0.17] | -0.43 [-2.28, 1.41] | -1.63 [-3.66, 0.40] |
| Fitzpatrick17k | Mal. Sens. | **+4.33 [1.31, 7.36]** | +1.27 [-0.63, 3.17] | -1.27 [-4.23, 1.70] | **-3.07 [-5.95, -0.18]** | **-5.60 [-8.07, -3.13]** | -2.53 [-5.46, 0.40] | **-6.87 [-10.08, -3.65]** |
| MedThinkVQA | Acc | -0.14 [-1.79, 1.51] | -0.14 [-1.01, 0.74] | +0.28 [-1.46, 2.02] | +0.00 [-1.73, 1.73] | +0.42 [-1.09, 1.92] | +0.42 [-1.39, 2.22] | +0.56 [-1.17, 2.28] |
| Derm7pt findings | Pos F1 | -3.97 [-8.35, 0.40] | -0.76 [-3.42, 1.90] | -2.01 [-5.78, 1.76] | +3.21 [-1.12, 7.54] | +1.96 [-1.57, 5.50] | -1.25 [-4.51, 2.02] | +2.73 [-1.33, 6.78] |
| Derm7pt findings | Neg. Spec. | **+4.70 [2.79, 6.60]** | -0.15 [-1.49, 1.20] | **+1.79 [0.24, 3.34]** | **-4.84 [-6.79, -2.89]** | **-2.90 [-4.36, -1.45]** | **+1.94 [0.52, 3.35]** | **-2.76 [-4.58, -0.94]** |
| IU-Xray | Pos F1 | +0.00 [—] | +2.40 [-5.34, 10.14] | +2.40 [-5.34, 10.14] | +2.40 [-5.34, 10.14] | +2.40 [-5.34, 10.14] | +0.00 [—] | +0.00 [—] |
| IU-Xray | Neg. Spec. | +0.00 [—] | +0.00 [—] | +0.00 [—] | +0.00 [—] | +0.00 [—] | +0.00 [—] | +0.00 [—] |
| SkinCon | Pos F1 | **+1.68 [0.56, 2.79]** | **-1.26 [-2.33, -0.19]** | -0.51 [-1.56, 0.53] | **-2.93 [-4.36, -1.51]** | **-2.19 [-3.55, -0.82]** | **+0.75 [0.02, 1.47]** | -0.93 [-2.22, 0.36] |
| SkinCon | Neg. Spec. | **+0.88 [0.66, 1.10]** | **-0.66 [-0.89, -0.43]** | **-0.39 [-0.61, -0.17]** | **-1.54 [-1.83, -1.25]** | **-1.27 [-1.53, -1.01]** | **+0.27 [0.10, 0.43]** | **-0.61 [-0.87, -0.36]** |
| SkinCon seen | Pos F1 | **+1.54 [0.43, 2.64]** | -0.96 [-1.95, 0.03] | -0.46 [-1.44, 0.52] | **-2.50 [-3.84, -1.15]** | **-2.00 [-3.28, -0.71]** | +0.50 [-0.24, 1.23] | -1.04 [-2.31, 0.24] |
| SkinCon seen | Neg. Spec. | **+0.92 [0.67, 1.17]** | **-0.54 [-0.79, -0.30]** | **-0.32 [-0.56, -0.07]** | **-1.46 [-1.77, -1.15]** | **-1.24 [-1.52, -0.96]** | **+0.22 [0.03, 0.42]** | **-0.70 [-0.98, -0.41]** |
| SkinCon unseen | Pos F1 | +0.29 [-4.90, 5.48] | +0.66 [-5.53, 6.84] | +2.73 [-3.56, 9.02] | +0.36 [-7.75, 8.48] | +2.44 [-5.81, 10.69] | +2.08 [-0.76, 4.91] | +1.78 [-4.20, 7.76] |
| SkinCon unseen | Neg. Spec. | **+0.73 [0.30, 1.17]** | **-1.08 [-1.59, -0.57]** | **-0.67 [-1.09, -0.25]** | **-1.81 [-2.47, -1.16]** | **-1.40 [-1.98, -0.82]** | **+0.41 [0.07, 0.76]** | -0.32 [-0.86, 0.22] |

### Critical values by panel

| Panel | Contrasts | Critical value |
| --- | ---: | ---: |
| Derm7pt | 28 | 3.95862 |
| DDI | 28 | 3.75145 |
| DDI V–VI | 28 | 3.73669 |
| Fitzpatrick17k | 28 | 3.73654 |
| MedThinkVQA | 14 | 3.60143 |
| Derm7pt findings | 28 | 3.73535 |
| IU-Xray | 28 | 4.46319 |
| SkinCon | 28 | 3.68194 |
| SkinCon seen | 28 | 3.67680 |
| SkinCon unseen | 28 | 3.75517 |

Registered plan 7876c176f5c1d2c00ba30ef4dc42be67733a2deb22b2e3096b512044d23d91b0. Source 591b77d3e49ed5594fa4d728f96e2956dbcce872f4c6a90fef1e04fff70fb006. Secondary result 1988053155d07ee67f5369ba07ca7c07f278bf85d61c6fde80eec48c90574930.

## Seal the pure text inversion measurements · 2026-12-25T16:54:38Z

The two new policies returned 790 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers.

| Policy | Eligible | Ineligible |
| --- | ---: | ---: |
| mg4_ddx_cfbind_only_g025 | 395 | 0 |
| q9_ddx_cfbind_only_g045 | 395 | 0 |

| Artifact | SHA-256 |
| --- | --- |
| text.json | 1350349da0952dff4d675fd375d97401e57c1f6c8838ef3e6e4cdda7f27e0e4f |

## Seal the own visual intervention measurements · 2026-12-25T16:58:11Z

The two new policies returned 790 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers.

| Policy | Eligible | Ineligible |
| --- | ---: | ---: |
| mg4_ddx_cfbind_only_g025 | 395 | 0 |
| q9_ddx_cfbind_only_g045 | 395 | 0 |

| Artifact | SHA-256 |
| --- | --- |
| grid.json | e492ddcb3b60a015b52c684190d5c989ea4a5e78f8919fecf37e452918fff99a |
| visual.json | fb28df24181e6009b2cb81866230204283b9482df0789093ca66f492859c8d06 |

## Seal the full visual crossover before scoring · 2026-12-25T17:10:21Z

The eight logical ranks cover all 160 shards. Of 7,900 assigned slots, 7,900 admit interventions. The same edited tensor hashes were verified before and after each decoder change. We reproduced the control self-cell files byte for byte after restoring the old design pointer, including the original tensor hashes. The unit of inference is the lesion. Multiple decoder responses to the same case do not count as independent samples.

| Artifact | SHA-256 |
| --- | --- |
| seal.json | 2840a4493ec7cc1f050a1eb9f0b1cc1feccc1c555f883bac8a70e388811be63b |

## Check calibration drift, checklist coverage and fixed-input effects · 2026-12-25T17:11:59Z

The two CausalDDx-CFBind-only policies gave no process reward. Among six comparisons on jointly correct cases, 5/6 Visual ΔP intervals were wholly positive. Each interval describes a fixed pair of policies. The next stage uses the frozen signature tasks.

### On-policy reward drift

Entries show how often a contradicted present claim received a positive score. The primary paid rate uses all such claims, with a repeat charged −0.5 in process-enabled policies. The first-occurrence rate removes repeats. The raw rate evaluates the calibrated score before applying that penalty. Missing binary labels contribute to none of these denominators. The [older 600-update streams](TASK-005_drift.md) recorded 428/720 (59.44%) for Qwen and 515/1,036 (49.71%) for MedGemma on SkinCon. The sampling policies and the generated statements differ between studies. These frequencies describe the observed training traces. A lower fraction can reflect different statements as well as changed scoring.

| Policy | SkinCon paid | SkinCon first | SkinCon raw | All paid | Paid SkinCon below 25% |
| --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-CFBind-only | 0/897 (0.00%) | 0/897 (0.00%) | 266/897 (29.65%) | 0/6153 (0.00%) | — |
| Qwen CausalDDx-CFBind-only | 0/752 (0.00%) | 0/752 (0.00%) | 190/752 (25.27%) | 0/3351 (0.00%) | — |

| Policy | Training source | True present paid | False present paid | True absent paid | False absent paid |
| --- | --- | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-CFBind-only | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| MedGemma CausalDDx-CFBind-only | Derm7pt | 0/8367 (0.00%) | 0/5204 (0.00%) | 0/54096 (0.00%) | 0/8741 (0.00%) |
| MedGemma CausalDDx-CFBind-only | IU-Xray | 0/1223 (0.00%) | 0/52 (0.00%) | 0/8212 (0.00%) | 0/113 (0.00%) |
| MedGemma CausalDDx-CFBind-only | SkinCon | 0/8955 (0.00%) | 0/897 (0.00%) | 0/18405 (0.00%) | 0/543 (0.00%) |
| Qwen CausalDDx-CFBind-only | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| Qwen CausalDDx-CFBind-only | Derm7pt | 0/13331 (0.00%) | 0/2558 (0.00%) | 0/55310 (0.00%) | 0/5456 (0.00%) |
| Qwen CausalDDx-CFBind-only | IU-Xray | 0/1297 (0.00%) | 0/41 (0.00%) | 0/8223 (0.00%) | 0/39 (0.00%) |
| Qwen CausalDDx-CFBind-only | SkinCon | 0/9193 (0.00%) | 0/752 (0.00%) | 0/18552 (0.00%) | 0/303 (0.00%) |

The next table counts training traces only. The last column is 100 times the positive-part contrast averaged over eligible pairs, before scalar weighting, including policies whose scalar weight is zero. This rectified mean is a different quantity from the signed decoder effect below.

| Policy | Responses | Candidates | No control | Paired | Cited positive | Cited vessels absent | Contrast > 0 | Mean × 100 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-CFBind-only | 153600 | 91973 | 40898 | 51075 | 11740 | 0 | 35207 | 25.37 |
| Qwen CausalDDx-CFBind-only | 153600 | 86102 | 37722 | 48380 | 12666 | 0 | 43248 | 62.08 |

### Volunteered findings and opportunities

FActScore here is atomic precision against a fixed clinician checklist. Each matched mention counts in occurrence precision. Positive hallucination divides unsupported positive claims by matched positive claims. An omitted criterion, a conflict and an explicit absence remain separate. Pattern counts follow the generated order, keeping unmapped categories. The unmapped rate is per generated tag. A negative-only trace contains at least one absent tag and no present tag. An exact three-claim negative template additionally requires three matches. Proportions are percentages with marginal paired case bootstrap 95% intervals where shown. A dash marks a missing estimate or interval.

| Policy | Patterns | Largest | Negative only | Negative only % | Unmapped tags | Unmapped % | Three matched negatives | Most frequent order |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-CFBind-only | 11 | 256/395 | 199 | 50.38 | 0 | 0.00 | 199 | irregular dots or globules → irregular pigmentation → blue-whitish veil |
| Qwen Outcome-GRPO | 15 | 127/395 | 190 | 48.10 | 0 | 0.00 | 190 | irregular dots or globules → atypical pigment network → blue-whitish veil |
| Qwen CausalDDx-GRPO-only | 15 | 193/395 | 251 | 63.54 | 2 | 0.17 | 251 | irregular dots or globules → blue-whitish veil → atypical pigment network |
| Qwen CausalDDx | 12 | 177/395 | 232 | 58.73 | 0 | 0.00 | 232 | irregular dots or globules → blue-whitish veil → atypical pigment network |
| MedGemma CausalDDx-CFBind-only | 11 | 192/395 | 309 | 78.23 | 0 | 0.00 | 309 | dotted or linear irregular vessels → regression structures → irregular pigmentation |
| MedGemma Outcome-GRPO | 12 | 241/395 | 251 | 63.54 | 0 | 0.00 | 251 | irregular pigmentation → dotted or linear irregular vessels → regression structures |
| MedGemma CausalDDx-GRPO-only | 8 | 219/395 | 251 | 63.54 | 0 | 0.00 | 251 | dotted or linear irregular vessels → blue-whitish veil → irregular pigmentation |
| MedGemma CausalDDx | 5 | 307/395 | 276 | 69.87 | 0 | 0.00 | 276 | dotted or linear irregular vessels → blue-whitish veil → irregular pigmentation |

| Policy | Matched | Present | Absent | All | Present precision | Absent precision | Positive hallucination |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-CFBind-only | 1185 | 318 | 867 | 78.73 [76.29, 81.10] | 70.44 [65.63, 75.08] | 81.78 [79.12, 84.35] | 29.56 [24.92, 34.37] |
| Qwen Outcome-GRPO | 1185 | 322 | 863 | 78.82 [76.45, 81.10] | 68.94 [63.95, 73.72] | 82.50 [80.02, 84.93] | 31.06 [26.28, 36.05] |
| Qwen CausalDDx-GRPO-only | 1183 | 229 | 954 | 80.47 [78.28, 82.64] | 76.42 [71.07, 81.58] | 81.45 [78.96, 83.88] | 23.58 [18.42, 28.93] |
| Qwen CausalDDx | 1185 | 279 | 906 | 79.24 [76.79, 81.52] | 73.12 [67.82, 78.21] | 81.13 [78.53, 83.66] | 26.88 [21.79, 32.18] |
| MedGemma CausalDDx-CFBind-only | 1185 | 124 | 1061 | 80.00 [77.89, 82.11] | 60.48 [52.67, 68.09] | 82.28 [80.11, 84.41] | 39.52 [31.91, 47.33] |
| MedGemma Outcome-GRPO | 1185 | 221 | 964 | 79.83 [77.55, 82.03] | 56.56 [50.24, 62.77] | 85.17 [83.06, 87.24] | 43.44 [37.23, 49.76] |
| MedGemma CausalDDx-GRPO-only | 1185 | 192 | 993 | 84.89 [82.78, 86.92] | 64.58 [57.71, 71.19] | 88.82 [86.76, 90.83] | 35.42 [28.81, 42.29] |
| MedGemma CausalDDx | 1185 | 162 | 1023 | 83.97 [81.77, 86.16] | 63.58 [56.25, 70.81] | 87.19 [85.02, 89.32] | 36.42 [29.19, 43.75] |

| Policy | Supported positives | Positive coverage | Supported negatives | Negative coverage | Omitted positives | Conflicting positives |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-CFBind-only | 224/699 | 32.05 [28.74, 35.38] | 709/2066 | 34.32 [32.99, 35.62] | 317 | 0 |
| Qwen Outcome-GRPO | 222/699 | 31.76 [28.41, 35.00] | 712/2066 | 34.46 [33.25, 35.65] | 326 | 0 |
| Qwen CausalDDx-GRPO-only | 175/699 | 25.04 [22.07, 28.06] | 777/2066 | 37.61 [36.66, 38.54] | 347 | 0 |
| Qwen CausalDDx | 204/699 | 29.18 [25.86, 32.43] | 735/2066 | 35.58 [34.44, 36.70] | 324 | 0 |
| MedGemma CausalDDx-CFBind-only | 74/699 | 10.59 [8.49, 12.75] | 873/2066 | 42.26 [41.23, 43.23] | 437 | 0 |
| MedGemma Outcome-GRPO | 125/699 | 17.88 [15.37, 20.45] | 818/2066 | 39.59 [38.42, 40.71] | 431 | 0 |
| MedGemma CausalDDx-GRPO-only | 124/699 | 17.74 [15.13, 20.35] | 882/2066 | 42.69 [41.60, 43.78] | 464 | 0 |
| MedGemma CausalDDx | 103/699 | 14.74 [12.31, 17.19] | 892/2066 | 43.18 [41.99, 44.35] | 465 | 0 |

The denominator in each fraction below counts all annotated positions with that polarity. The next three columns partition the rest into opposite, omitted and conflicting mentions.

| Policy | Criterion | True + stated | Opposite | Omitted | Conflict | True − stated | Opposite | Omitted | Conflict |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-CFBind-only | atypical pigment network | 7/93 | 2 | 84 | 0 | 74/302 | 7 | 221 | 0 |
| Qwen CausalDDx-CFBind-only | blue-whitish veil | 48/75 | 13 | 14 | 0 | 211/320 | 30 | 79 | 0 |
| Qwen CausalDDx-CFBind-only | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| Qwen CausalDDx-CFBind-only | irregular dots or globules | 121/177 | 56 | 0 | 0 | 169/218 | 49 | 0 | 0 |
| Qwen CausalDDx-CFBind-only | irregular pigmentation | 40/124 | 80 | 4 | 0 | 230/271 | 5 | 36 | 0 |
| Qwen CausalDDx-CFBind-only | irregular streaks | 8/94 | 7 | 79 | 0 | 25/301 | 3 | 273 | 0 |
| Qwen CausalDDx-CFBind-only | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| Qwen Outcome-GRPO | atypical pigment network | 25/93 | 28 | 40 | 0 | 201/302 | 21 | 80 | 0 |
| Qwen Outcome-GRPO | blue-whitish veil | 55/75 | 20 | 0 | 0 | 276/320 | 36 | 8 | 0 |
| Qwen Outcome-GRPO | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 7/365 | 0 | 358 | 0 |
| Qwen Outcome-GRPO | irregular dots or globules | 113/177 | 63 | 1 | 0 | 172/218 | 40 | 6 | 0 |
| Qwen Outcome-GRPO | irregular pigmentation | 28/124 | 40 | 56 | 0 | 56/271 | 2 | 213 | 0 |
| Qwen Outcome-GRPO | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 1 | 300 | 0 |
| Qwen Outcome-GRPO | regression structures | 1/106 | 0 | 105 | 0 | 0/289 | 0 | 289 | 0 |
| Qwen CausalDDx-GRPO-only | atypical pigment network | 17/93 | 59 | 17 | 0 | 252/302 | 7 | 43 | 0 |
| Qwen CausalDDx-GRPO-only | blue-whitish veil | 45/75 | 30 | 0 | 0 | 305/320 | 13 | 2 | 0 |
| Qwen CausalDDx-GRPO-only | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| Qwen CausalDDx-GRPO-only | irregular dots or globules | 97/177 | 80 | 0 | 0 | 188/218 | 29 | 1 | 0 |
| Qwen CausalDDx-GRPO-only | irregular pigmentation | 0/124 | 5 | 119 | 0 | 16/271 | 0 | 255 | 0 |
| Qwen CausalDDx-GRPO-only | irregular streaks | 16/94 | 3 | 75 | 0 | 16/301 | 5 | 280 | 0 |
| Qwen CausalDDx-GRPO-only | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| Qwen CausalDDx | atypical pigment network | 15/93 | 41 | 37 | 0 | 185/302 | 9 | 108 | 0 |
| Qwen CausalDDx | blue-whitish veil | 54/75 | 21 | 0 | 0 | 288/320 | 30 | 2 | 0 |
| Qwen CausalDDx | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| Qwen CausalDDx | irregular dots or globules | 106/177 | 71 | 0 | 0 | 186/218 | 32 | 0 | 0 |
| Qwen CausalDDx | irregular pigmentation | 13/124 | 36 | 75 | 0 | 72/271 | 0 | 199 | 0 |
| Qwen CausalDDx | irregular streaks | 16/94 | 2 | 76 | 0 | 4/301 | 4 | 293 | 0 |
| Qwen CausalDDx | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| MedGemma CausalDDx-CFBind-only | atypical pigment network | 0/93 | 3 | 90 | 0 | 17/302 | 0 | 285 | 0 |
| MedGemma CausalDDx-CFBind-only | blue-whitish veil | 0/75 | 0 | 75 | 0 | 0/320 | 0 | 320 | 0 |
| MedGemma CausalDDx-CFBind-only | dotted or linear irregular vessels | 0/30 | 30 | 0 | 0 | 362/365 | 0 | 3 | 0 |
| MedGemma CausalDDx-CFBind-only | irregular dots or globules | 2/177 | 0 | 175 | 0 | 0/218 | 4 | 214 | 0 |
| MedGemma CausalDDx-CFBind-only | irregular pigmentation | 34/124 | 90 | 0 | 0 | 240/271 | 11 | 20 | 0 |
| MedGemma CausalDDx-CFBind-only | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma CausalDDx-CFBind-only | regression structures | 38/106 | 65 | 3 | 0 | 254/289 | 34 | 1 | 0 |
| MedGemma Outcome-GRPO | atypical pigment network | 0/93 | 0 | 93 | 0 | 14/302 | 0 | 288 | 0 |
| MedGemma Outcome-GRPO | blue-whitish veil | 0/75 | 0 | 75 | 0 | 0/320 | 0 | 320 | 0 |
| MedGemma Outcome-GRPO | dotted or linear irregular vessels | 0/30 | 30 | 0 | 0 | 355/365 | 0 | 10 | 0 |
| MedGemma Outcome-GRPO | irregular dots or globules | 28/177 | 6 | 143 | 0 | 5/218 | 14 | 199 | 0 |
| MedGemma Outcome-GRPO | irregular pigmentation | 59/124 | 65 | 0 | 0 | 238/271 | 27 | 6 | 0 |
| MedGemma Outcome-GRPO | irregular streaks | 4/94 | 0 | 90 | 0 | 0/301 | 2 | 299 | 0 |
| MedGemma Outcome-GRPO | regression structures | 34/106 | 42 | 30 | 0 | 206/289 | 52 | 31 | 0 |
| MedGemma CausalDDx-GRPO-only | atypical pigment network | 0/93 | 17 | 76 | 0 | 90/302 | 0 | 212 | 0 |
| MedGemma CausalDDx-GRPO-only | blue-whitish veil | 45/75 | 30 | 0 | 0 | 297/320 | 23 | 0 | 0 |
| MedGemma CausalDDx-GRPO-only | dotted or linear irregular vessels | 1/30 | 29 | 0 | 0 | 363/365 | 2 | 0 | 0 |
| MedGemma CausalDDx-GRPO-only | irregular dots or globules | 28/177 | 0 | 149 | 0 | 1/218 | 5 | 212 | 0 |
| MedGemma CausalDDx-GRPO-only | irregular pigmentation | 49/124 | 35 | 40 | 0 | 130/271 | 37 | 104 | 0 |
| MedGemma CausalDDx-GRPO-only | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma CausalDDx-GRPO-only | regression structures | 1/106 | 0 | 105 | 0 | 1/289 | 1 | 287 | 0 |
| MedGemma CausalDDx | atypical pigment network | 0/93 | 12 | 81 | 0 | 57/302 | 0 | 245 | 0 |
| MedGemma CausalDDx | blue-whitish veil | 47/75 | 28 | 0 | 0 | 287/320 | 33 | 0 | 0 |
| MedGemma CausalDDx | dotted or linear irregular vessels | 1/30 | 29 | 0 | 0 | 364/365 | 1 | 0 | 0 |
| MedGemma CausalDDx | irregular dots or globules | 0/177 | 0 | 177 | 0 | 0/218 | 0 | 218 | 0 |
| MedGemma CausalDDx | irregular pigmentation | 55/124 | 62 | 7 | 0 | 184/271 | 24 | 63 | 0 |
| MedGemma CausalDDx | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma CausalDDx | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 1 | 288 | 0 |

Differences throughout are left minus right in percentage points. The full-checklist coverage denominators are fixed at the case level in the original sample and recomputed in each draw. Shared-position precision uses the subset both policies address without conflict. Its sensitivity and specificity condition on the true sign. Their denominators vary by pair.

| Left | Right | Atomic precision | Present precision | Absent precision | Positive hallucination | Positive coverage | Negative coverage |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | +0.17 [-1.43, +1.77] | +3.92 [-2.26, +9.99] | -2.89 [-4.06, -1.74] | -3.92 [-9.99, +2.26] | -7.30 [-9.31, -5.37] | +2.66 [+1.91, +3.44] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | -4.89 [-7.26, -2.53] | -4.10 [-13.45, +5.49] | -6.54 [-8.69, -4.43] | +4.10 [-5.49, +13.45] | -7.15 [-9.87, -4.44] | -0.44 [-1.71, +0.82] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | -3.97 [-5.99, -1.86] | -3.10 [-12.32, +6.35] | -4.91 [-6.88, -3.00] | +3.10 [-6.35, +12.32] | -4.15 [-6.52, -1.75] | -0.92 [-2.12, +0.29] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | -0.08 [-1.86, +1.69] | +1.50 [-1.83, +4.90] | -0.73 [-2.66, +1.16] | -1.50 [-4.90, +1.83] | +0.29 [-1.87, +2.43] | -0.15 [-1.16, +0.86] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | -1.74 [-4.05, +0.53] | -5.98 [-10.52, -1.56] | +0.33 [-2.13, +2.68] | +5.98 [+1.56, +10.52] | +7.01 [+4.60, +9.46] | -3.29 [-4.53, -2.07] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | -0.51 [-2.45, +1.52] | -2.68 [-6.61, +1.29] | +0.65 [-1.48, +2.77] | +2.68 [-1.29, +6.61] | +2.86 [+0.58, +5.15] | -1.26 [-2.33, -0.24] |

| Left | Right | Shared position | N | Left % | Right % | Difference |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | Precision | 1102 | 80.22 [77.97, 82.38] | 80.04 [77.75, 82.26] | +0.18 [-1.28, +1.64] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | Sensitivity | 232 | 25.00 [19.52, 30.77] | 40.95 [35.09, 47.13] | -15.95 [-20.76, -11.40] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | Specificity | 870 | 94.94 [93.42, 96.32] | 90.46 [88.46, 92.39] | +4.48 [+3.16, +5.88] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | Precision | 661 | 84.42 [81.73, 87.00] | 83.81 [81.19, 86.37] | +0.61 [-1.70, +2.81] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | Sensitivity | 119 | 20.17 [13.76, 27.36] | 43.70 [35.77, 51.85] | -23.53 [-31.01, -16.38] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | Specificity | 542 | 98.52 [97.43, 99.44] | 92.62 [90.58, 94.56] | +5.90 [+4.12, +7.77] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | Precision | 736 | 82.47 [79.76, 85.12] | 83.70 [81.20, 86.13] | -1.22 [-2.83, +0.40] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | Sensitivity | 150 | 22.00 [15.94, 28.76] | 37.33 [30.77, 44.36] | -15.33 [-21.05, -9.93] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | Specificity | 586 | 97.95 [96.76, 98.98] | 95.56 [93.93, 97.06] | +2.39 [+1.32, +3.63] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | Precision | 898 | 78.29 [75.53, 80.98] | 78.29 [75.47, 80.99] | +0.00 [-1.33, +1.33] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | Sensitivity | 312 | 65.71 [60.25, 71.11] | 60.90 [55.38, 66.32] | +4.81 [+2.24, +7.50] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | Specificity | 586 | 84.98 [82.09, 87.76] | 87.54 [84.79, 90.08] | -2.56 [-3.95, -1.23] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | Precision | 809 | 79.85 [77.09, 82.56] | 80.84 [78.13, 83.48] | -0.99 [-3.18, +1.24] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | Sensitivity | 255 | 69.80 [63.89, 75.74] | 54.90 [48.66, 61.22] | +14.90 [+10.50, +19.54] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | Specificity | 554 | 84.48 [81.44, 87.35] | 92.78 [90.58, 94.83] | -8.30 [-10.57, -6.16] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | Precision | 896 | 78.01 [75.25, 80.72] | 79.24 [76.52, 81.89] | -1.23 [-2.90, +0.45] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | Sensitivity | 298 | 63.42 [57.72, 69.06] | 56.38 [50.46, 62.26] | +7.05 [+3.63, +10.68] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | Specificity | 598 | 85.28 [82.47, 88.01] | 90.64 [88.16, 92.98] | -5.35 [-7.21, -3.62] |

### Polarity inversion with intact images

The text comparison changes observation polarity in the matched prefix. The image is fixed. Invalid paired completions cannot register a flip in the primary rate. We also show the rate restricted to two valid completions and the effect of wording alone. The correct subset conditions on the original free response. Neither flip frequency nor unchanged wording identifies whether an explanation is correct.

| Policy | Set | Flips | Inversion % | Valid pairs % | Wording % | Original answer recovered % |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-CFBind-only | Eligible | 87/395 | 22.03 [17.97, 26.33] | 22.03 [17.97, 26.33] | 0.51 [0.00, 1.27] | 88.86 [85.82, 91.65] |
| Qwen CausalDDx-CFBind-only | Initially correct | 52/297 | 17.51 [13.47, 21.89] | 17.51 [13.47, 21.89] | 0.00 [0.00, 0.00] | 92.26 [89.23, 94.95] |
| Qwen Outcome-GRPO | Eligible | 71/395 | 17.97 [14.43, 21.77] | 18.07 [14.43, 21.83] | 1.01 [0.25, 2.03] | 85.79 [82.28, 89.09] |
| Qwen Outcome-GRPO | Initially correct | 42/296 | 14.19 [10.47, 18.24] | 14.29 [10.54, 18.31] | 1.01 [0.00, 2.36] | 89.86 [86.49, 92.91] |
| Qwen CausalDDx-GRPO-only | Eligible | 197/395 | 49.87 [45.32, 54.68] | 50.00 [45.32, 54.71] | 1.01 [0.25, 2.03] | 85.57 [82.03, 88.86] |
| Qwen CausalDDx-GRPO-only | Initially correct | 148/300 | 49.33 [44.67, 54.00] | 49.50 [44.82, 54.03] | 0.67 [0.00, 1.67] | 88.67 [85.00, 92.00] |
| Qwen CausalDDx | Eligible | 118/395 | 29.87 [25.32, 34.43] | 29.87 [25.32, 34.43] | 0.51 [0.00, 1.27] | 90.38 [87.34, 93.16] |
| Qwen CausalDDx | Initially correct | 80/298 | 26.85 [22.15, 31.88] | 26.85 [22.15, 31.88] | 0.67 [0.00, 1.68] | 93.62 [90.94, 95.97] |
| MedGemma CausalDDx-CFBind-only | Eligible | 211/395 | 53.42 [48.86, 57.97] | 53.69 [49.10, 58.21] | 1.77 [0.51, 3.29] | 31.65 [27.34, 35.95] |
| MedGemma CausalDDx-CFBind-only | Initially correct | 160/278 | 57.55 [52.88, 62.23] | 57.97 [53.09, 62.55] | 1.44 [0.36, 2.88] | 30.58 [27.34, 33.81] |
| MedGemma Outcome-GRPO | Eligible | 188/395 | 47.59 [43.04, 52.15] | 47.59 [43.04, 52.15] | 2.28 [1.01, 3.80] | 32.91 [28.61, 37.22] |
| MedGemma Outcome-GRPO | Initially correct | 147/275 | 53.45 [48.36, 58.55] | 53.45 [48.36, 58.55] | 2.55 [1.09, 4.36] | 31.64 [28.72, 34.91] |
| MedGemma CausalDDx-GRPO-only | Eligible | 141/395 | 35.70 [31.14, 40.25] | 35.79 [31.22, 40.36] | 2.03 [0.76, 3.54] | 32.41 [28.35, 36.46] |
| MedGemma CausalDDx-GRPO-only | Initially correct | 111/279 | 39.78 [34.41, 44.80] | 39.93 [34.77, 45.13] | 1.43 [0.36, 2.87] | 29.03 [27.24, 30.82] |
| MedGemma CausalDDx | Eligible | 139/395 | 35.19 [30.89, 39.75] | 35.46 [31.04, 39.95] | 3.54 [1.77, 5.57] | 41.88 [37.31, 46.56] |
| MedGemma CausalDDx | Initially correct | 112/275 | 40.73 [35.64, 45.82] | 41.18 [36.03, 46.32] | 3.27 [1.45, 5.45] | 37.82 [34.18, 41.45] |

| Left | Right | Both eligible | Inversion difference |
| --- | --- | ---: | ---: |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | 395 | +5.82 [+1.77, +9.87] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | 395 | +17.72 [+13.16, +22.28] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | 395 | +18.23 [+13.67, +22.78] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | 395 | +4.05 [+0.25, +7.85] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | 395 | -27.85 [-33.67, -22.03] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | 395 | -7.85 [-12.66, -3.04] |

### Reciprocal visual crossover

The change in the probability of the gold diagnosis is the cited-edit drop minus the control-edit drop. The flip outcome analogously subtracts control flips. Each decoder receives both policies' fixed inputs. The mean decoder contrast compares two decoders on the same input. The source contrast averages the effect of exchanging those inputs within a decoder. Their sum equals the own diagonal. Interaction is the difference of the two fixed-input decoder contrasts. The first row per outcome uses jointly eligible cases that both policies originally classified correctly. The concordant subset additionally requires both cited and placebo instructions to agree with the checklist in each policy. Aggregation over all eligible pairs is separate.

| Left | Right | Set | Outcome | N | Own diagonal | Input source | Fixed-input decoder | Interaction |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | common_correct | drop | 268 | +3.75 [+1.32, +6.17] | +0.61 [-1.29, +2.53] | +3.15 [+1.61, +4.68] | +2.18 [+0.88, +3.57] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | common_correct | flip | 268 | +4.10 [-0.75, +9.33] | +2.99 [+0.37, +5.78] | +1.12 [-3.36, +5.42] | -1.49 [-4.85, +1.87] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | all_eligible | drop | 395 | +2.29 [+0.29, +4.30] | -0.34 [-1.91, +1.19] | +2.63 [+1.37, +3.88] | +1.37 [+0.26, +2.51] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | all_eligible | flip | 395 | +2.53 [-1.52, +6.58] | +2.03 [+0.13, +4.05] | +0.51 [-3.04, +4.05] | -0.51 [-3.04, +2.03] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | concordant | drop | 152 | +4.81 [+1.55, +8.31] | +0.55 [-2.15, +3.20] | +4.26 [+2.23, +6.43] | +2.43 [+0.81, +4.38] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | concordant | flip | 152 | +3.29 [-3.95, +10.53] | +3.62 [+0.33, +7.24] | -0.33 [-6.91, +5.59] | -4.61 [-9.21, -0.66] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | common_correct | drop | 267 | +0.84 [-2.92, +4.53] | -7.63 [-10.53, -4.96] | +8.47 [+6.14, +10.91] | -6.79 [-10.22, -3.52] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | common_correct | flip | 267 | -13.11 [-19.10, -7.12] | -9.55 [-13.48, -5.81] | -3.56 [-8.24, +1.12] | +2.62 [-3.75, +8.99] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | all_eligible | drop | 395 | +2.06 [-0.76, +4.86] | -4.14 [-6.31, -2.05] | +6.20 [+4.33, +8.10] | -4.86 [-7.44, -2.39] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | all_eligible | flip | 395 | -10.13 [-14.68, -5.57] | -6.84 [-9.75, -4.18] | -3.29 [-6.96, +0.38] | +3.54 [-1.27, +8.35] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | concordant | drop | 159 | +3.03 [-2.16, +8.24] | -7.83 [-11.60, -4.14] | +10.85 [+7.56, +14.25] | -8.68 [-13.64, -4.05] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | concordant | flip | 159 | -12.58 [-21.38, -3.77] | -9.43 [-14.47, -4.72] | -3.14 [-10.06, +3.77] | +5.03 [-4.40, +14.47] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | common_correct | drop | 260 | -6.46 [-10.71, -2.34] | -11.16 [-14.77, -7.74] | +4.70 [+2.65, +6.94] | -0.88 [-3.56, +1.69] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | common_correct | flip | 260 | -13.46 [-20.00, -7.31] | -9.04 [-13.08, -5.00] | -4.42 [-9.23, +0.19] | +1.15 [-5.00, +6.92] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | all_eligible | drop | 395 | -2.77 [-5.86, +0.23] | -6.48 [-9.11, -3.98] | +3.71 [+2.11, +5.32] | -1.66 [-3.52, +0.18] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | all_eligible | flip | 395 | -9.37 [-13.92, -4.81] | -6.08 [-8.86, -3.29] | -3.29 [-6.84, +0.13] | +1.01 [-3.54, +5.57] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | concordant | drop | 152 | -5.69 [-11.56, +0.16] | -11.99 [-17.02, -7.16] | +6.30 [+3.30, +9.51] | -2.04 [-5.87, +1.66] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | concordant | flip | 152 | -13.16 [-21.71, -5.26] | -8.88 [-14.47, -3.62] | -4.28 [-10.53, +1.64] | +3.29 [-5.26, +11.84] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | common_correct | drop | 287 | -2.98 [-5.92, -0.17] | -2.66 [-4.93, -0.46] | -0.32 [-1.79, +1.09] | +1.18 [-0.32, +2.72] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | common_correct | flip | 287 | -2.09 [-6.97, +2.79] | -4.01 [-6.97, -1.22] | +1.92 [-1.57, +5.75] | +3.14 [-0.35, +6.62] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | all_eligible | drop | 395 | -1.29 [-3.83, +1.18] | -1.18 [-3.04, +0.68] | -0.11 [-1.55, +1.27] | +0.43 [-0.83, +1.75] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | all_eligible | flip | 395 | +0.00 [-4.56, +4.56] | -4.30 [-6.84, -1.90] | +4.30 [+0.76, +7.97] | +2.53 [-0.76, +6.08] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | concordant | drop | 134 | -1.89 [-5.21, +1.30] | -1.70 [-4.33, +0.93] | -0.19 [-1.79, +1.21] | +0.44 [-0.84, +1.76] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | concordant | flip | 134 | -6.72 [-12.69, -2.24] | -4.48 [-8.21, -1.49] | -2.24 [-5.97, +1.12] | +0.00 [-2.24, +2.24] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | common_correct | drop | 282 | -0.60 [-3.52, +2.37] | -3.07 [-5.70, -0.56] | +2.47 [+0.93, +4.03] | +0.14 [-2.24, +2.43] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | common_correct | flip | 282 | -1.42 [-6.74, +3.90] | -5.67 [-8.87, -2.66] | +4.26 [-0.18, +8.87] | -1.42 [-6.74, +3.90] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | all_eligible | drop | 395 | +0.19 [-2.37, +2.77] | -1.64 [-3.77, +0.48] | +1.83 [+0.33, +3.31] | -0.18 [-2.16, +1.79] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | all_eligible | flip | 395 | +0.76 [-4.05, +5.57] | -4.56 [-7.34, -1.77] | +5.32 [+1.14, +9.49] | -0.51 [-5.32, +4.30] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | concordant | drop | 135 | -1.08 [-4.68, +2.46] | -4.37 [-7.76, -1.17] | +3.29 [+1.40, +5.26] | +1.57 [-1.01, +4.04] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | concordant | flip | 135 | -2.22 [-8.89, +4.44] | -5.93 [-10.00, -2.22] | +3.70 [-1.48, +8.52] | -1.48 [-8.89, +5.19] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | common_correct | drop | 285 | -2.03 [-5.36, +1.20] | -5.16 [-8.09, -2.40] | +3.13 [+1.21, +5.09] | +5.60 [+2.79, +8.55] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | common_correct | flip | 285 | -1.40 [-6.32, +3.51] | -6.32 [-10.18, -2.63] | +4.91 [+1.40, +8.42] | +5.61 [+1.40, +10.18] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | all_eligible | drop | 395 | +0.16 [-2.74, +3.15] | -2.74 [-5.25, -0.25] | +2.90 [+1.21, +4.68] | +3.66 [+1.26, +6.14] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | all_eligible | flip | 395 | -4.81 [-9.62, +0.00] | -7.47 [-10.76, -4.30] | +2.66 [-1.14, +6.46] | +7.34 [+2.53, +12.15] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | concordant | drop | 136 | +0.98 [-3.36, +5.56] | -3.84 [-7.65, -0.07] | +4.83 [+2.38, +7.48] | +3.12 [-0.17, +6.65] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | concordant | flip | 136 | -1.47 [-8.09, +4.41] | -5.51 [-9.93, -1.47] | +4.04 [-0.37, +8.46] | +2.21 [-2.94, +7.35] |

Decoder is the first index. A is the left policy. The AA and BA cells use the same source. The AB and BB cells share the other source.

| A | B | Set | Outcome | N | AA | BA | AB | BB | Decoder on A | Decoder on B |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | common_correct | drop | 268 | +0.40 [-2.13, +2.96] | -3.83 [-6.51, -1.19] | -1.30 [-3.40, +0.80] | -3.35 [-5.59, -1.16] | +4.24 [+2.48, +6.04] | +2.06 [+0.52, +3.62] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | common_correct | flip | 268 | +1.12 [-2.99, +5.22] | +0.75 [-3.36, +4.85] | -1.12 [-4.85, +2.61] | -2.99 [-6.34, +0.37] | +0.37 [-4.48, +5.22] | +1.87 [-2.61, +6.34] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | all_eligible | drop | 395 | +0.15 [-1.96, +2.25] | -3.16 [-5.37, -0.98] | -0.20 [-2.07, +1.65] | -2.14 [-4.11, -0.19] | +3.31 [+1.89, +4.78] | +1.94 [+0.67, +3.25] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | all_eligible | flip | 395 | +1.77 [-1.52, +5.06] | +1.52 [-1.77, +4.81] | +0.00 [-2.78, +2.78] | -0.76 [-3.80, +2.28] | +0.25 [-3.54, +4.05] | +0.76 [-3.04, +4.56] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | concordant | drop | 152 | -0.19 [-3.79, +3.43] | -5.66 [-9.51, -1.94] | -1.96 [-4.86, +0.79] | -5.00 [-8.17, -2.05] | +5.47 [+3.07, +8.09] | +3.04 [+1.07, +5.18] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | concordant | flip | 152 | +0.66 [-5.26, +6.58] | +3.29 [-1.97, +8.55] | -0.66 [-5.92, +4.61] | -2.63 [-7.89, +2.63] | -2.63 [-9.21, +3.29] | +1.97 [-5.26, +8.55] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | common_correct | drop | 267 | +0.36 [-2.26, +2.96] | -4.71 [-7.22, -2.34] | +11.39 [+8.46, +14.46] | -0.48 [-3.48, +2.57] | +5.07 [+2.42, +7.76] | +11.87 [+8.74, +15.09] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | common_correct | flip | 267 | +1.12 [-3.00, +5.24] | +3.37 [-1.12, +7.87] | +9.36 [+5.24, +13.48] | +14.23 [+9.36, +19.10] | -2.25 [-7.87, +3.37] | -4.87 [-10.49, +0.75] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | all_eligible | drop | 395 | +0.15 [-1.96, +2.25] | -3.61 [-5.81, -1.50] | +6.72 [+4.37, +9.12] | -1.91 [-4.38, +0.57] | +3.77 [+1.79, +5.79] | +8.63 [+6.20, +11.11] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | all_eligible | flip | 395 | +1.77 [-1.52, +5.06] | +3.29 [-0.51, +6.84] | +6.84 [+3.80, +10.13] | +11.90 [+8.10, +15.70] | -1.52 [-6.08, +3.29] | -5.06 [-9.37, -0.76] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | concordant | drop | 159 | +1.52 [-1.89, +4.90] | -4.99 [-8.33, -1.65] | +13.69 [+9.57, +17.98] | -1.50 [-5.89, +2.87] | +6.52 [+3.03, +10.18] | +15.19 [+10.63, +19.95] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | concordant | flip | 159 | +4.40 [-1.26, +10.06] | +5.03 [-1.26, +10.69] | +11.32 [+5.66, +16.98] | +16.98 [+10.06, +23.92] | -0.63 [-8.81, +6.92] | -5.66 [-14.47, +3.14] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | common_correct | drop | 260 | +0.41 [-2.16, +3.03] | -3.85 [-6.76, -0.94] | +12.02 [+8.98, +15.20] | +6.88 [+3.36, +10.47] | +4.26 [+2.13, +6.53] | +5.14 [+2.50, +8.03] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | common_correct | flip | 260 | +0.77 [-3.08, +4.62] | +4.62 [+0.38, +8.85] | +9.23 [+5.38, +13.46] | +14.23 [+9.23, +19.23] | -3.85 [-9.23, +1.54] | -5.00 [-10.77, +0.38] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | all_eligible | drop | 395 | +0.15 [-1.96, +2.25] | -2.72 [-5.12, -0.36] | +7.46 [+5.08, +9.94] | +2.93 [+0.18, +5.69] | +2.88 [+1.26, +4.54] | +4.54 [+2.50, +6.60] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | all_eligible | flip | 395 | +1.77 [-1.52, +5.06] | +4.56 [+1.27, +7.85] | +7.34 [+4.30, +10.63] | +11.14 [+7.59, +14.94] | -2.78 [-6.84, +1.27] | -3.80 [-7.85, +0.25] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | concordant | drop | 152 | +1.84 [-1.58, +5.26] | -3.44 [-7.13, +0.16] | +14.85 [+10.43, +19.67] | +7.53 [+2.54, +12.59] | +5.28 [+2.27, +8.40] | +7.32 [+3.28, +11.55] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | concordant | flip | 152 | +3.95 [-1.32, +9.87] | +6.58 [+0.66, +12.50] | +11.18 [+5.26, +17.76] | +17.11 [+9.87, +24.34] | -2.63 [-9.87, +4.61] | -5.92 [-13.16, +1.97] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | common_correct | drop | 287 | -3.11 [-5.52, -0.73] | -3.38 [-5.72, -1.07] | -1.04 [-3.20, +1.12] | -0.13 [-2.40, +2.15] | +0.27 [-1.49, +1.92] | -0.91 [-2.47, +0.60] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | common_correct | flip | 287 | -2.44 [-6.27, +1.39] | -5.92 [-9.76, -2.44] | +0.00 [-3.48, +3.48] | -0.35 [-4.18, +3.48] | +3.48 [-0.35, +7.67] | +0.35 [-3.48, +4.53] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | all_eligible | drop | 395 | -1.50 [-3.85, +0.85] | -1.61 [-3.66, +0.46] | -0.54 [-2.66, +1.57] | -0.21 [-2.20, +1.80] | +0.11 [-1.50, +1.67] | -0.33 [-1.86, +1.15] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | all_eligible | flip | 395 | -0.76 [-4.56, +3.04] | -6.33 [-9.87, -3.04] | +2.28 [-1.01, +5.57] | -0.76 [-4.31, +2.78] | +5.57 [+1.52, +9.62] | +3.04 [-0.76, +7.09] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | concordant | drop | 134 | -2.73 [-5.74, +0.02] | -2.76 [-5.36, -0.32] | -1.25 [-3.18, +0.56] | -0.84 [-2.85, +1.28] | +0.03 [-1.77, +1.72] | -0.41 [-2.08, +0.99] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | concordant | flip | 134 | -2.99 [-7.46, +0.75] | -0.75 [-5.22, +2.99] | +1.49 [-1.49, +4.48] | +3.73 [+0.00, +8.21] | -2.24 [-5.97, +1.49] | -2.24 [-6.72, +1.49] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | common_correct | drop | 282 | -3.03 [-5.57, -0.51] | -5.57 [-8.22, -3.03] | -0.03 [-2.32, +2.40] | -2.43 [-4.59, -0.31] | +2.54 [+0.41, +4.67] | +2.40 [+0.69, +4.19] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | common_correct | flip | 282 | -2.84 [-6.74, +1.06] | -6.38 [-10.64, -2.48] | +3.55 [+0.00, +7.45] | -1.42 [-4.96, +2.13] | +3.55 [-1.77, +8.87] | +4.96 [+0.00, +10.28] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | all_eligible | drop | 395 | -1.50 [-3.85, +0.85] | -3.24 [-5.41, -1.08] | +0.22 [-1.90, +2.37] | -1.69 [-3.54, +0.15] | +1.74 [-0.16, +3.61] | +1.91 [+0.25, +3.57] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | all_eligible | flip | 395 | -0.76 [-4.56, +3.04] | -5.82 [-9.37, -2.03] | +4.05 [+0.51, +7.59] | -1.52 [-4.56, +1.52] | +5.06 [+0.00, +10.13] | +5.57 [+1.27, +10.13] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | concordant | drop | 135 | -3.00 [-6.29, +0.16] | -7.08 [-10.86, -3.66] | +0.59 [-2.21, +3.62] | -1.92 [-4.61, +0.74] | +4.08 [+1.38, +6.84] | +2.51 [+0.74, +4.35] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | concordant | flip | 135 | -2.22 [-6.67, +2.22] | -5.19 [-10.37, +0.00] | +4.44 [+0.00, +8.89] | +0.00 [-4.44, +4.44] | +2.96 [-3.70, +8.89] | +4.44 [-0.74, +10.37] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | common_correct | drop | 285 | -3.06 [-5.60, -0.57] | -8.99 [-12.86, -5.25] | -0.69 [-2.94, +1.58] | -1.03 [-3.98, +1.87] | +5.93 [+3.38, +8.58] | +0.33 [-1.84, +2.51] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | common_correct | flip | 285 | -1.40 [-5.26, +2.46] | -9.12 [-13.68, -4.56] | +2.11 [-1.40, +5.61] | +0.00 [-4.21, +4.21] | +7.72 [+3.51, +11.93] | +2.11 [-1.75, +5.96] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | all_eligible | drop | 395 | -1.50 [-3.85, +0.85] | -6.24 [-9.57, -3.02] | -0.59 [-2.81, +1.54] | -1.66 [-4.38, +1.02] | +4.73 [+2.50, +7.12] | +1.08 [-0.78, +3.00] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | all_eligible | flip | 395 | -0.76 [-4.56, +3.04] | -7.09 [-11.65, -2.53] | +3.04 [-0.25, +6.34] | +4.05 [+0.00, +8.10] | +6.33 [+1.77, +11.14] | -1.01 [-5.32, +3.29] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | concordant | drop | 136 | -2.46 [-5.71, +0.60] | -8.85 [-14.05, -3.96] | -0.18 [-2.61, +2.33] | -3.44 [-7.44, +0.43] | +6.39 [+3.18, +9.87] | +3.27 [+0.62, +6.08] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | concordant | flip | 136 | -0.74 [-5.15, +3.68] | -5.88 [-12.50, +0.00] | +3.68 [+0.00, +7.35] | +0.74 [-5.15, +6.62] | +5.15 [+0.00, +11.03] | +2.94 [-1.47, +8.09] |

The own-policy pass and repeated diagonal are separate measurements. The last column describes the fixed-input decoder interval in the crossover, even when the own diagonal has a different sign.

| Left | Right | Outcome | N | Own pass | Repeated diagonal | Repeat minus own | Decoder interval |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | drop | 268 | +3.75 [+1.32, +6.17] | +3.75 [+1.32, +6.17] | +0.00 | above zero |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | flip | 268 | +4.10 [-0.75, +9.33] | +4.10 [-0.75, +9.33] | +0.00 | includes zero |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | drop | 267 | +0.84 [-2.92, +4.53] | +0.84 [-2.92, +4.53] | +0.00 | above zero |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | flip | 267 | -13.11 [-19.10, -7.12] | -13.11 [-19.10, -7.12] | +0.00 | includes zero |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | drop | 260 | -6.46 [-10.71, -2.34] | -6.46 [-10.71, -2.34] | +0.00 | above zero |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | flip | 260 | -13.46 [-20.00, -7.31] | -13.46 [-20.00, -7.31] | +0.00 | includes zero |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | drop | 287 | -3.08 [-6.00, -0.27] | -2.98 [-5.92, -0.17] | +0.10 | includes zero |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | flip | 287 | -2.44 [-7.32, +2.44] | -2.09 [-6.97, +2.79] | +0.35 | includes zero |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | drop | 282 | -0.47 [-3.38, +2.52] | -0.60 [-3.52, +2.37] | -0.13 | above zero |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | flip | 282 | -1.77 [-7.09, +3.19] | -1.42 [-6.74, +3.90] | +0.35 | includes zero |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | drop | 285 | -2.03 [-5.36, +1.20] | -2.03 [-5.36, +1.20] | +0.00 | above zero |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | flip | 285 | -1.40 [-6.32, +3.51] | -1.40 [-6.32, +3.51] | +0.00 | above zero |

| Source | Eligible | Answers | Greedy changes | Top label changes | Norm changes | Max log probability discrepancy |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-CFBind-only | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| Qwen Outcome-GRPO | 395 | 1185 | 9 | 8 | 0 | 0.6245403289794922 |
| Qwen CausalDDx-GRPO-only | 395 | 1185 | 5 | 8 | 0 | 0.49996376037597656 |
| Qwen CausalDDx | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma CausalDDx-CFBind-only | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma Outcome-GRPO | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma CausalDDx-GRPO-only | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma CausalDDx | 395 | 1185 | 0 | 0 | 0 | 0.0 |

### Template diversity by policy and training objective

Each policy supplied 395 first responses. A concept set discards order, repeated mentions, unmapped tags and polarity. Empty sets count. A template preserves the concept order, repetitions and unresolved categories, omitting polarity. Entropy uses base two. Volunteered counts include all signed tags, including those without a checklist match. Matched counts below use the clinician checklist. These counts describe language patterns and cannot establish grounding.

| Policy | Process / binding | Sets | Empty | Orders | Most frequent order N | Entropy (bits) | Present tags | Absent tags | Present per case | Absent per case |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Outcome-GRPO | 0.000 / 0.000 | 6 | 0 | 15 | 127 | 2.5912 | 322 | 863 | 0.8152 | 2.1848 |
| Qwen CausalDDx-GRPO-only | 0.250 / 0.000 | 6 | 0 | 15 | 193 | 2.3527 | 231 | 954 | 0.5848 | 2.4152 |
| Qwen CausalDDx-CFBind-only | 0.000 / 0.045 | 4 | 0 | 11 | 256 | 1.7459 | 318 | 867 | 0.8051 | 2.1949 |
| Qwen CausalDDx | 0.250 / 0.045 | 4 | 0 | 12 | 177 | 2.5255 | 279 | 906 | 0.7063 | 2.2937 |
| MedGemma Outcome-GRPO | 0.000 / 0.000 | 6 | 0 | 12 | 241 | 1.7498 | 221 | 964 | 0.5595 | 2.4405 |
| MedGemma CausalDDx-GRPO-only | 0.250 / 0.000 | 4 | 0 | 8 | 219 | 1.9370 | 192 | 993 | 0.4861 | 2.5139 |
| MedGemma CausalDDx-CFBind-only | 0.000 / 0.025 | 5 | 0 | 11 | 192 | 1.7742 | 124 | 1061 | 0.3139 | 2.6861 |
| MedGemma CausalDDx | 0.125 / 0.025 | 3 | 0 | 5 | 307 | 1.0515 | 162 | 1023 | 0.4101 | 2.5899 |

| Policy | Process / binding | SkinCon paid | Matched | Atomic precision | Present | Absent | Text inversion |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Outcome-GRPO | 0.000 / 0.000 | — | 1185 | 78.82 [76.45, 81.10] | 68.94 [63.95, 73.72] | 82.50 [80.02, 84.93] | 17.97 [14.43, 21.77] |
| Qwen CausalDDx-GRPO-only | 0.250 / 0.000 | — | 1183 | 80.47 [78.28, 82.64] | 76.42 [71.07, 81.58] | 81.45 [78.96, 83.88] | 49.87 [45.32, 54.68] |
| Qwen CausalDDx-CFBind-only | 0.000 / 0.045 | 0/752 (0.00%) | 1185 | 78.73 [76.29, 81.10] | 70.44 [65.63, 75.08] | 81.78 [79.12, 84.35] | 22.03 [17.97, 26.33] |
| Qwen CausalDDx | 0.250 / 0.045 | 190/714 (26.61%) | 1185 | 79.24 [76.79, 81.52] | 73.12 [67.82, 78.21] | 81.13 [78.53, 83.66] | 29.87 [25.32, 34.43] |
| MedGemma Outcome-GRPO | 0.000 / 0.000 | — | 1185 | 79.83 [77.55, 82.03] | 56.56 [50.24, 62.77] | 85.17 [83.06, 87.24] | 47.59 [43.04, 52.15] |
| MedGemma CausalDDx-GRPO-only | 0.250 / 0.000 | — | 1185 | 84.89 [82.78, 86.92] | 64.58 [57.71, 71.19] | 88.82 [86.76, 90.83] | 35.70 [31.14, 40.25] |
| MedGemma CausalDDx-CFBind-only | 0.000 / 0.025 | 0/897 (0.00%) | 1185 | 80.00 [77.89, 82.11] | 60.48 [52.67, 68.09] | 82.28 [80.11, 84.41] | 53.42 [48.86, 57.97] |
| MedGemma CausalDDx | 0.125 / 0.025 | 271/966 (28.05%) | 1185 | 83.97 [81.77, 86.16] | 63.58 [56.25, 70.81] | 87.19 [85.02, 89.32] | 35.19 [30.89, 39.75] |

The SkinCon rate counts actual positive rewards on contradicted present training assertions. The calibration recipe is frozen within each backbone.

### Decoder and source comparisons with all three controls

| Policy | Process / binding | Control | Joint N | Decoder drop | Source drop | Decoder flips | Source flips |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-CFBind-only | 0.000 / 0.045 | Qwen Outcome-GRPO | 287 | -0.32 [-1.79, +1.09] | -2.66 [-4.93, -0.46] | +1.92 [-1.57, +5.75] | -4.01 [-6.97, -1.22] |
| Qwen CausalDDx-CFBind-only | 0.000 / 0.045 | Qwen CausalDDx-GRPO-only | 282 | +2.47 [+0.93, +4.03] | -3.07 [-5.70, -0.56] | +4.26 [-0.18, +8.87] | -5.67 [-8.87, -2.66] |
| Qwen CausalDDx-CFBind-only | 0.000 / 0.045 | Qwen CausalDDx | 285 | +3.13 [+1.21, +5.09] | -5.16 [-8.09, -2.40] | +4.91 [+1.40, +8.42] | -6.32 [-10.18, -2.63] |
| MedGemma CausalDDx-CFBind-only | 0.000 / 0.025 | MedGemma Outcome-GRPO | 268 | +3.15 [+1.61, +4.68] | +0.61 [-1.29, +2.53] | +1.12 [-3.36, +5.42] | +2.99 [+0.37, +5.78] |
| MedGemma CausalDDx-CFBind-only | 0.000 / 0.025 | MedGemma CausalDDx-GRPO-only | 267 | +8.47 [+6.14, +10.91] | -7.63 [-10.53, -4.96] | -3.56 [-8.24, +1.12] | -9.55 [-13.48, -5.81] |
| MedGemma CausalDDx-CFBind-only | 0.000 / 0.025 | MedGemma CausalDDx | 260 | +4.70 [+2.65, +6.94] | -11.16 [-14.77, -7.74] | -4.42 [-9.23, +0.19] | -9.04 [-13.08, -5.00] |

Effect estimates are percentage points on cases both policies originally diagnosed correctly. The joint population can differ across rows, so subtracting these rows cannot yield a matched comparison between weights. The TASK-027 reference source is f9d743a637a6148207794ab9c02128c9cba1b38f3ae829a3f952013f1d65912d.

### Reproducibility

The first comparison and a fresh CPU run produced byte-identical results. A separate check recovered the text flip counts and independently recomputed 144 visual point estimates and their available confidence limits using a contrast matrix and diagnosis-stratum totals. Maximum absolute difference 6.939e-17. The check shares the recorded answers, inclusion rules and random seed. It cannot check for bias in the original sampling design. Confidence intervals are unadjusted. All eight policies use seed 2027. These intervals quantify case variability conditional on training.

Claims and coverage share bootstrap index digest a3002ed9af00c6179b51aec3a8326d70b7426b417ad94d74852d8578f88af3ac. Evidence 0e592fc6b3c24e2f060893a21272070f276b6cf983a7820497b3e689d9fab85d. Independent calculation 963b12cbe932db257967ec9b3393d176512dda160399a8d9491e5142ffe870e6. Independent code 66fb398b8de7473f9b5612f1377a8f2de6eeb1c40da2b289b0d02d41b8676a3a.

| Sealed input | SHA-256 |
| --- | --- |
| seal.json | 2840a4493ec7cc1f050a1eb9f0b1cc1feccc1c555f883bac8a70e388811be63b |
| assignments.json | 54e70ff70e83a5b8721cbe60a529b9b718a3dedb5f3ff8f458ef408cb6a616ef |
| design.json | d8aa8db817ccc73619b0c9935604fc0321dc3253c1865d13cc303136b56023fe |
| text.json | 1350349da0952dff4d675fd375d97401e57c1f6c8838ef3e6e4cdda7f27e0e4f |
| grid.json | e492ddcb3b60a015b52c684190d5c989ea4a5e78f8919fecf37e452918fff99a |
| visual.json | fb28df24181e6009b2cb81866230204283b9482df0789093ca66f492859c8d06 |

| Training stream | Receipt digest | Final check SHA-256 |
| --- | --- | --- |
| mg4_ddx_cfbind_only_g025 | 2d0d136678752346ab2c15f77532f081ca40e8c1adf3a5db0127b515876f13ef | 3266ed3808d82c4c32a84e5f0e979bc619bdc82241f7409acef52131a5114282 |
| q9_ddx_cfbind_only_g045 | 7e78d1709e27b62fb6e638036d9d561efd88ce82d00e99ed4009f5b81114a038 | f5966601e174f64ad18698a79ce35c678bba93ee4717b5dc52403f7691f1c43a |

| Run | Checklist predictions SHA-256 | Prompt SHA-256 |
| --- | --- | --- |
| mg4_ddx_anchor_p125_g025 | e31fa61c9647f341af068f755f11692257bfb986f7057646e1b70ee1e9c6e560 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_ddx_cfbind_only_g025 | 23dbb437295e222b35b2151734a9a96a9cb37c28095b57bb23970397116f534a | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_outcome_acl_v2 | a019ca85ab2b56479360cee886fc81be2f97e9ed73c143aef757ab740ed7f889 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_sonly_ont_v2 | 1d6c1f34518b8582fa63a65f86e6ceb0d2b74b6962acff73bf33e921122dd05f | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| q9_ddx_anchor_p250_g045 | a80dfc4771dabb5e4acaa126b7118a7339eae86afbb1aae637fd5935925c30dc | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_ddx_cfbind_only_g045 | 1eaa7f5143b6fdfd6c5b98e6b70b8b1ed15128f934f61307e0499c7f1953cd0c | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_outcome_acl_v2 | a08858a17e1fb56885b52ab7c07cb09847444ae9fd76219a2fd0a7f791e26254 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_sonly_ont_v2 | 3dc16b915c24e43c4a2f705f143358706804976eb4bf066cd8e4cf8a41acae08 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |

| Guard | SHA-256 |
| --- | --- |
| independent_effects | 3f7097a57c75b261b66d9ede29ddcf1538c2c7e242873380e5d5b7302925f30e |
| replay_effects | e137821d65be3d6a5c06aa5b8bc759dc59898f67593781952a15e28cdcba62e8 |
| signed_effects | 35a9d94ea2166adf0b9ad8f01e56cb53d782a061552cbba2e1ed73b4deafd765 |

### Polarity of the prespecified cited finding

Visual ΔP uses cited minus placebo gold-probability drop in percentage points. The fixed-input contrast averages the two within-source decoder differences. Both sources must select the same sign for the absent or present stratum. Mixed signs remain separate and contribute to All. The common-correct population is primary. Intervals use 10,000 diagnosis-stratified draws at seed 2027. Missing strata have no estimate. These post hoc slices do not select policies.

| Candidate | Reference | Population | Sign | N | Visual ΔP | Input source | Own diagonal |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | common_correct | All | 268 | 3.15 [1.61, 4.68] | 0.61 [-1.29, 2.53] | 3.75 [1.32, 6.17] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | common_correct | Absent injection | 224 | 3.93 [2.19, 5.71] | 0.77 [-1.38, 2.90] | 4.70 [1.97, 7.43] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | common_correct | Present erasure | 10 | 0.32 [0.05, 0.61] | -0.72 [-2.10, -0.01] | -0.40 [-1.70, 0.42] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | common_correct | Mixed | 34 | -1.16 [-4.03, 1.18] | -0.09 [-4.67, 4.77] | -1.25 [-5.69, 3.54] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | all_eligible | All | 395 | 2.63 [1.37, 3.88] | -0.34 [-1.91, 1.19] | 2.29 [0.29, 4.30] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | all_eligible | Absent injection | 327 | 3.25 [1.79, 4.74] | -0.01 [-1.76, 1.69] | 3.23 [1.01, 5.51] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | all_eligible | Present erasure | 15 | -0.39 [-0.63, -0.14] | -0.78 [-1.70, -0.31] | -1.17 [-2.07, -0.59] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | all_eligible | Mixed | 53 | -0.35 [-2.26, 1.32] | -2.21 [-6.99, 1.94] | -2.56 [-7.16, 1.72] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | concordant | All | 152 | 4.26 [2.23, 6.43] | 0.55 [-2.15, 3.20] | 4.81 [1.55, 8.31] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | concordant | Absent injection | 151 | 4.28 [2.28, 6.46] | 0.56 [-2.20, 3.19] | 4.84 [1.48, 8.30] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | concordant | Present erasure | 1 | -0.00 | 0.00 | -0.00 |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | concordant | Mixed | 0 | — | — | — |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | common_correct | All | 267 | 8.47 [6.14, 10.91] | -7.63 [-10.53, -4.96] | 0.84 [-2.92, 4.53] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | common_correct | Absent injection | 251 | 8.99 [6.49, 11.53] | -8.11 [-11.01, -5.18] | 0.88 [-3.03, 4.69] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | common_correct | Present erasure | 0 | — | — | — |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | common_correct | Mixed | 16 | 0.27 [-0.03, 0.77] | -0.15 [-0.50, 0.08] | 0.12 [-0.09, 0.38] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | all_eligible | All | 395 | 6.20 [4.33, 8.10] | -4.14 [-6.31, -2.05] | 2.06 [-0.76, 4.86] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | all_eligible | Absent injection | 372 | 6.59 [4.66, 8.59] | -4.42 [-6.66, -2.26] | 2.17 [-0.82, 5.13] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | all_eligible | Present erasure | 0 | — | — | — |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | all_eligible | Mixed | 23 | -0.07 [-0.89, 0.55] | 0.47 [-0.24, 1.61] | 0.40 [0.05, 0.85] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | concordant | All | 159 | 10.85 [7.56, 14.25] | -7.83 [-11.60, -4.14] | 3.03 [-2.16, 8.24] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | concordant | Absent injection | 158 | 10.92 [7.63, 14.40] | -7.88 [-11.73, -4.17] | 3.05 [-2.14, 8.30] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | concordant | Present erasure | 0 | — | — | — |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | concordant | Mixed | 1 | 0.00 | 0.00 | 0.00 |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | common_correct | All | 260 | 4.70 [2.65, 6.94] | -11.16 [-14.77, -7.74] | -6.46 [-10.71, -2.34] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | common_correct | Absent injection | 246 | 4.98 [2.77, 7.33] | -11.83 [-15.58, -8.21] | -6.84 [-11.37, -2.52] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | common_correct | Present erasure | 1 | 0.66 | 0.73 | 1.38 |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | common_correct | Mixed | 13 | -0.38 [-1.13, 0.01] | 0.44 [-0.11, 1.45] | 0.06 [-0.15, 0.34] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | all_eligible | All | 395 | 3.71 [2.11, 5.32] | -6.48 [-9.11, -3.98] | -2.77 [-5.86, 0.23] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | all_eligible | Absent injection | 375 | 3.91 [2.29, 5.59] | -6.85 [-9.58, -4.20] | -2.94 [-6.17, 0.24] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | all_eligible | Present erasure | 1 | 0.66 | 0.73 | 1.38 |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | all_eligible | Mixed | 19 | -0.18 [-0.75, 0.14] | 0.38 [-0.03, 1.10] | 0.20 [-0.04, 0.45] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | concordant | All | 152 | 6.30 [3.30, 9.51] | -11.99 [-17.02, -7.16] | -5.69 [-11.56, 0.16] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | concordant | Absent injection | 151 | 6.35 [3.35, 9.59] | -12.07 [-17.15, -7.16] | -5.72 [-11.67, 0.21] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | concordant | Present erasure | 0 | — | — | — |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | concordant | Mixed | 1 | 0.00 | 0.00 | 0.00 |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | common_correct | All | 287 | -0.32 [-1.79, 1.09] | -2.66 [-4.93, -0.46] | -2.98 [-5.92, -0.17] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | common_correct | Absent injection | 146 | 0.26 [-1.40, 1.88] | -2.16 [-4.61, 0.20] | -1.90 [-5.32, 1.36] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | common_correct | Present erasure | 110 | -0.44 [-3.21, 2.19] | 0.14 [-2.19, 2.70] | -0.30 [-3.66, 3.22] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | common_correct | Mixed | 31 | -2.63 [-8.52, 2.41] | -14.96 [-28.57, -2.07] | -17.60 [-35.10, -1.89] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | all_eligible | All | 395 | -0.11 [-1.55, 1.27] | -1.18 [-3.04, 0.68] | -1.29 [-3.83, 1.18] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | all_eligible | Absent injection | 199 | 1.98 [0.19, 3.77] | -0.06 [-2.30, 2.15] | 1.92 [-1.22, 4.94] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | all_eligible | Present erasure | 157 | -2.34 [-4.79, -0.05] | 0.04 [-1.73, 1.97] | -2.30 [-5.18, 0.58] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | all_eligible | Mixed | 39 | -1.76 [-6.42, 2.36] | -11.81 [-23.12, -0.72] | -13.57 [-27.55, -0.25] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | concordant | All | 134 | -0.19 [-1.79, 1.21] | -1.70 [-4.33, 0.93] | -1.89 [-5.21, 1.30] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | concordant | Absent injection | 106 | 0.44 [-0.92, 1.82] | -3.18 [-5.99, -0.63] | -2.74 [-6.31, 0.53] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | concordant | Present erasure | 27 | -2.73 [-8.35, 0.64] | 4.56 [-0.25, 9.39] | 1.83 [-6.77, 9.18] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | concordant | Mixed | 1 | 1.70 | -13.86 | -12.16 |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | common_correct | All | 282 | 2.47 [0.93, 4.03] | -3.07 [-5.70, -0.56] | -0.60 [-3.52, 2.37] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | common_correct | Absent injection | 157 | 2.80 [0.78, 4.86] | -3.59 [-6.62, -0.78] | -0.80 [-4.31, 2.61] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | common_correct | Present erasure | 65 | 0.49 [-2.80, 3.79] | -0.41 [-3.11, 3.06] | 0.08 [-4.33, 5.04] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | common_correct | Mixed | 60 | 3.76 [0.26, 7.05] | -4.59 [-13.18, 4.04] | -0.83 [-10.01, 8.22] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | all_eligible | All | 395 | 1.83 [0.33, 3.31] | -1.64 [-3.77, 0.48] | 0.19 [-2.37, 2.77] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | all_eligible | Absent injection | 209 | 3.17 [1.16, 5.16] | -1.20 [-3.71, 1.22] | 1.97 [-1.21, 5.07] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | all_eligible | Present erasure | 99 | -0.31 [-3.50, 2.76] | 1.38 [-1.46, 4.51] | 1.07 [-3.09, 5.38] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | all_eligible | Mixed | 87 | 1.02 [-1.86, 3.85] | -6.11 [-12.54, 0.26] | -5.08 [-12.25, 1.98] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | concordant | All | 135 | 3.29 [1.40, 5.26] | -4.37 [-7.76, -1.17] | -1.08 [-4.68, 2.46] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | concordant | Absent injection | 113 | 3.34 [1.21, 5.55] | -5.20 [-8.94, -1.87] | -1.87 [-5.93, 1.94] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | concordant | Present erasure | 19 | 0.55 [0.15, 0.88] | 4.06 [3.43, 4.47] | 4.61 [3.69, 5.21] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | concordant | Mixed | 3 | 19.12 [13.53, 24.70] | -26.60 [-32.89, -20.31] | -7.49 [-8.19, -6.78] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | common_correct | All | 285 | 3.13 [1.21, 5.09] | -5.16 [-8.09, -2.40] | -2.03 [-5.36, 1.20] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | common_correct | Absent injection | 156 | 1.19 [-0.99, 3.39] | -4.15 [-7.48, -1.05] | -2.96 [-6.52, 0.62] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | common_correct | Present erasure | 87 | 6.23 [1.98, 10.87] | -4.76 [-9.76, 0.49] | 1.48 [-4.77, 8.17] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | common_correct | Mixed | 42 | 3.90 [-0.70, 8.89] | -9.76 [-20.53, 0.19] | -5.85 [-17.62, 5.20] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | all_eligible | All | 395 | 2.90 [1.21, 4.68] | -2.74 [-5.25, -0.25] | 0.16 [-2.74, 3.15] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | all_eligible | Absent injection | 208 | 2.26 [0.33, 4.21] | -2.50 [-5.33, 0.28] | -0.24 [-3.58, 3.14] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | all_eligible | Present erasure | 127 | 4.46 [0.82, 8.32] | -1.57 [-5.81, 2.93] | 2.89 [-2.48, 8.48] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | all_eligible | Mixed | 60 | 1.85 [-2.06, 6.16] | -6.06 [-15.08, 2.51] | -4.21 [-13.68, 5.02] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | concordant | All | 136 | 4.83 [2.38, 7.48] | -3.84 [-7.65, -0.07] | 0.98 [-3.36, 5.56] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | concordant | Absent injection | 113 | 3.47 [1.24, 5.83] | -5.33 [-9.46, -1.54] | -1.86 [-6.30, 2.32] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | concordant | Present erasure | 22 | 11.96 [3.11, 23.11] | 4.21 [-1.26, 7.80] | 16.17 [8.29, 26.66] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | concordant | Mixed | 1 | 1.51 | -12.95 | -11.44 |

Text inversion reverses all closed claims. The strata use the original sign of the first unambiguous cited finding. They describe the trace and cannot isolate an individual text edit. No unambiguous finding means Unassigned.

| Policy | Population | Original sign | N | CoT Flip Rate (%) |
| --- | --- | --- | ---: | ---: |
| MedGemma CausalDDx | all_text | All | 395 | 35.19 [30.89, 39.75] |
| MedGemma CausalDDx | all_text | Absent | 390 | 35.38 [31.03, 40.00] |
| MedGemma CausalDDx | all_text | Present | 5 | 20.00 [0.00, 60.00] |
| MedGemma CausalDDx | all_text | Unassigned | 0 | — |
| MedGemma CausalDDx | correct_text | All | 275 | 40.73 [35.64, 45.82] |
| MedGemma CausalDDx | correct_text | Absent | 271 | 41.33 [36.16, 46.49] |
| MedGemma CausalDDx | correct_text | Present | 4 | 0.00 [0.00, 0.00] |
| MedGemma CausalDDx | correct_text | Unassigned | 0 | — |
| MedGemma CausalDDx-CFBind-only | all_text | All | 395 | 53.42 [48.86, 57.97] |
| MedGemma CausalDDx-CFBind-only | all_text | Absent | 379 | 55.41 [50.66, 60.16] |
| MedGemma CausalDDx-CFBind-only | all_text | Present | 16 | 6.25 [0.00, 12.50] |
| MedGemma CausalDDx-CFBind-only | all_text | Unassigned | 0 | — |
| MedGemma CausalDDx-CFBind-only | correct_text | All | 278 | 57.55 [52.88, 62.23] |
| MedGemma CausalDDx-CFBind-only | correct_text | Absent | 267 | 59.93 [55.06, 64.79] |
| MedGemma CausalDDx-CFBind-only | correct_text | Present | 11 | 0.00 [0.00, 0.00] |
| MedGemma CausalDDx-CFBind-only | correct_text | Unassigned | 0 | — |
| MedGemma Outcome-GRPO | all_text | All | 395 | 47.59 [43.04, 52.15] |
| MedGemma Outcome-GRPO | all_text | Absent | 328 | 55.79 [50.91, 60.98] |
| MedGemma Outcome-GRPO | all_text | Present | 67 | 7.46 [1.49, 14.93] |
| MedGemma Outcome-GRPO | all_text | Unassigned | 0 | — |
| MedGemma Outcome-GRPO | correct_text | All | 275 | 53.45 [48.36, 58.55] |
| MedGemma Outcome-GRPO | correct_text | Absent | 230 | 62.61 [56.96, 68.26] |
| MedGemma Outcome-GRPO | correct_text | Present | 45 | 6.67 [0.00, 15.56] |
| MedGemma Outcome-GRPO | correct_text | Unassigned | 0 | — |
| MedGemma CausalDDx-GRPO-only | all_text | All | 395 | 35.70 [31.14, 40.25] |
| MedGemma CausalDDx-GRPO-only | all_text | Absent | 388 | 36.08 [31.70, 40.72] |
| MedGemma CausalDDx-GRPO-only | all_text | Present | 7 | 14.29 [0.00, 42.86] |
| MedGemma CausalDDx-GRPO-only | all_text | Unassigned | 0 | — |
| MedGemma CausalDDx-GRPO-only | correct_text | All | 279 | 39.78 [34.41, 44.80] |
| MedGemma CausalDDx-GRPO-only | correct_text | Absent | 274 | 40.51 [35.40, 45.62] |
| MedGemma CausalDDx-GRPO-only | correct_text | Present | 5 | 0.00 [0.00, 0.00] |
| MedGemma CausalDDx-GRPO-only | correct_text | Unassigned | 0 | — |
| Qwen CausalDDx | all_text | All | 395 | 29.87 [25.32, 34.43] |
| Qwen CausalDDx | all_text | Absent | 257 | 40.08 [34.24, 45.91] |
| Qwen CausalDDx | all_text | Present | 138 | 10.87 [5.80, 15.94] |
| Qwen CausalDDx | all_text | Unassigned | 0 | — |
| Qwen CausalDDx | correct_text | All | 298 | 26.85 [22.15, 31.88] |
| Qwen CausalDDx | correct_text | Absent | 196 | 35.20 [29.08, 41.84] |
| Qwen CausalDDx | correct_text | Present | 102 | 10.78 [4.90, 16.67] |
| Qwen CausalDDx | correct_text | Unassigned | 0 | — |
| Qwen CausalDDx-CFBind-only | all_text | All | 395 | 22.03 [17.97, 26.33] |
| Qwen CausalDDx-CFBind-only | all_text | Absent | 219 | 22.83 [17.80, 28.31] |
| Qwen CausalDDx-CFBind-only | all_text | Present | 176 | 21.02 [15.34, 27.27] |
| Qwen CausalDDx-CFBind-only | all_text | Unassigned | 0 | — |
| Qwen CausalDDx-CFBind-only | correct_text | All | 297 | 17.51 [13.47, 21.89] |
| Qwen CausalDDx-CFBind-only | correct_text | Absent | 168 | 17.86 [11.90, 23.81] |
| Qwen CausalDDx-CFBind-only | correct_text | Present | 129 | 17.05 [10.85, 24.03] |
| Qwen CausalDDx-CFBind-only | correct_text | Unassigned | 0 | — |
| Qwen Outcome-GRPO | all_text | All | 395 | 17.97 [14.43, 21.77] |
| Qwen Outcome-GRPO | all_text | Absent | 218 | 22.02 [16.97, 27.06] |
| Qwen Outcome-GRPO | all_text | Present | 177 | 12.99 [8.47, 18.08] |
| Qwen Outcome-GRPO | all_text | Unassigned | 0 | — |
| Qwen Outcome-GRPO | correct_text | All | 296 | 14.19 [10.47, 18.24] |
| Qwen Outcome-GRPO | correct_text | Absent | 163 | 14.11 [9.20, 19.63] |
| Qwen Outcome-GRPO | correct_text | Present | 133 | 14.29 [9.02, 20.30] |
| Qwen Outcome-GRPO | correct_text | Unassigned | 0 | — |
| Qwen CausalDDx-GRPO-only | all_text | All | 395 | 49.87 [45.32, 54.68] |
| Qwen CausalDDx-GRPO-only | all_text | Absent | 286 | 63.64 [58.39, 68.88] |
| Qwen CausalDDx-GRPO-only | all_text | Present | 109 | 13.76 [8.26, 20.18] |
| Qwen CausalDDx-GRPO-only | all_text | Unassigned | 0 | — |
| Qwen CausalDDx-GRPO-only | correct_text | All | 300 | 49.33 [44.67, 54.00] |
| Qwen CausalDDx-GRPO-only | correct_text | Absent | 218 | 63.30 [57.34, 68.81] |
| Qwen CausalDDx-GRPO-only | correct_text | Present | 82 | 12.20 [6.10, 18.29] |
| Qwen CausalDDx-GRPO-only | correct_text | Unassigned | 0 | — |

## Bind the in-domain adapters and fourteen sealed reference policies · 2026-12-25T17:13:50Z

The two new adapters add 10,744 leading questions and 8,102 intact risk records. Fourteen prior policies contribute 672 files containing 131,922 responses. Each reused file and its original metadata must match the archived seal byte for byte. Both inference suites use the same original questions, option strings, protected input order and visual editors. Only new adapters can enter the inference pool.

C1 uses 2,765 Derm7pt checklist questions, 607 IU-Xray questions and the fixed 2,000-question SkinCon sample. C2 uses 395 Derm7pt, 656 DDI and 3,000 Fitzpatrick17k questions. DDI V–VI is nested. The diagnosis labels, eligible intervention subsets, and class counts enter only after the combined seal. The historical three-absence definition differs from the manipulation criteria. Every threshold is descriptive. Training and the clinical roster are frozen.

SkinCon ab6f6bdee4d2ae9f54b32ffe69b181e95cc7edab4443d0b22496af2928c3bd1b. TASK-025 design c443d5c1269edb4eda148af1cdc3e914398d60426a71cff67969b111d36b4d3f. TASK-025 seal 9aaef49d33f95d10dd77effaf4cc4d0dbd052ad0a60c3939ff037e3886a539f6. TASK-027 design 06568a213f259a5427c5758782f36bafeeb17657b20827a9318ca8cfa21621c5. TASK-027 seal b3b6baa0ccde6e583e5709ee16ff8ff024fd0fd09a0b62695c2f32a6cf94376b. Current design 61d3f11275ebaa082ac8edbc4122e31b0e317246ceb3b6b323ec6ea633bb4e62. Worker programs 8f79dc2c4659db147f6a59544b23afb5cabec5f0273a6fa3e497d2380cc17238. Analysis programs 7b74b20b19578e5d68364a28aedd4700cc2c44324280a5b0eae69c2bc8130cf7. Tested release 6e9c87a894f8f9031ec15badc5e4a9ceac8e9aaf.

| Policy | Checkpoint step | Adapter SHA-256 or base revision | Digest of all six archived prediction receipts |
| --- | ---: | ---: | ---: |
| MedGemma Zero-shot | 0 | 290cda5eeccbee130f987c4ad74a59ae6f196408 | 551cb699c6561051224bd2c362d666c27b264a7700a1f65bc29ae2c5966a48db |
| MedGemma SFT-Only | 2643 | 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 7404bb5785f8b4ce913b04e8d10660448f1169998030c304288977bc4972f5cd |
| MedGemma Outcome-GRPO | 600 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 6fc338dcd96d75409140dd8b3bba5655ff23b2557c24c7e373aecb3f4027b25a |
| MedGemma Occlusion-GRPO | 600 | f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 864226b20ce3d64dbc87c593f9c8abdef474aa3dd3af210d3703b4d6eb96b2c0 |
| MedGemma CausalDDx-GRPO-only | 600 | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | c851f8ba45402c44342383dc2e1e28b0ccbe864a8be58272ac610bfa8729b083 |
| MedGemma CausalDDx-v1 | 600 | fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | c99bdf3a43b06108327cc94854ddfd32aaed7f2614e6cf57f2fd4a9afdc724ad |
| MedGemma CausalDDx | 600 | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 913292fbf0cb33bd8c2f2f65fa25276af9deb10af626c042a1d3ac1933d02131 |
| MedGemma CausalDDx-CFBind-only | 600 | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 585a5b87774f3b606d6239a916b0ba89be4aaeb2f7c5c234935cfd556f7fa009 |
| Qwen Zero-shot | 0 | c202236235762e1c871ad0ccb60c8ee5ba337b9a | f5ece9fb3e03078944f999a5175a6818186d9886328225903785ff9a98aa1f46 |
| Qwen SFT-Only | 2643 | 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 1a40ef1d9fe5715ca3fd74b25acd6662c016cd26f1f66447122af2c10a9aa7a9 |
| Qwen Outcome-GRPO | 600 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 136d1a8f87e6fe28e707ebbde5e6d8144181031fff7c4978d7a71418d92ba3fc |
| Qwen Occlusion-GRPO | 600 | 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 085c0b304f3c69c82d52c986c7a011a0b6527d51472c99e1711b206f1aa03fca |
| Qwen CausalDDx-GRPO-only | 600 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 6102b5905459904ea46edc40611d2d37d4a7b21c39c4109aa8c10317a544bdd0 |
| Qwen CausalDDx-v1 | 600 | b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 9abe58fcf3bad5730674271ef9baceb0c38567b377e5d44a282c20207101578b |
| Qwen CausalDDx | 600 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 69178040769d3748afed506bc21f0ad6fe85b865b1887b1647b833424799fba6 |
| Qwen CausalDDx-CFBind-only | 600 | 2648b343b4799f9215e2134a59558f3ddf659e97ffa4038f4a47cc21d037fbc4 | 68f7f31cd798c6b031cf183608c5e62101aca1f70c5e094e01a5c388257bbf2a |

## Link structured first answers to volunteered checklist coverage · 2026-12-25T17:14:22Z

These retrospective counts compare each binding-only endpoint with the three registered policies. Gains and losses count the same fixed cases and preserve the original first answer. The MedGemma policy contrasts include changes in process and unmapped weights.

### Counts behind the clinical estimates

All rows use the original structured first answer. Invalid positives count as misses and invalid negatives as false alarms. The two invalid columns are subsets of FN and FP. DDI V–VI is nested within DDI. SkinCon seen and unseen partition the questions and share image groups. The positive class is malignancy for DDI and Fitzpatrick17k and presence for finding questions. The separate paired tables give the registered 95% intervals. The counts below do not introduce any new endpoint or threshold.

| Panel | Questions | Positive | Negative | Groups |
| --- | ---: | ---: | ---: | ---: |
| Derm7pt checklist | 2765 | 699 | 2066 | 395 |
| SkinCon all | 31008 | 2006 | 29002 | 644 |
| SkinCon seen | 24548 | 1833 | 22715 | 644 |
| SkinCon unseen | 6460 | 173 | 6287 | 644 |
| IU-Xray | 607 | 51 | 556 | 338 |
| DDI | 656 | 171 | 485 | 656 |
| DDI V–VI | 207 | 48 | 159 | 207 |
| Fitzpatrick17k | 3000 | 1500 | 1500 | 3000 |

| Backbone | Panel | Policy | TP | FP | FN | TN | Invalid positive | Invalid negative |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B | Derm7pt checklist | Outcome-GRPO | 328 | 182 | 371 | 1884 | 0 | 0 |
| MedGemma-4B | Derm7pt checklist | CausalDDx-GRPO-only | 311 | 152 | 388 | 1914 | 0 | 0 |
| MedGemma-4B | Derm7pt checklist | CausalDDx-CFBind-only | 229 | 88 | 470 | 1978 | 0 | 0 |
| MedGemma-4B | Derm7pt checklist | CausalDDx | 261 | 113 | 438 | 1953 | 0 | 0 |
| MedGemma-4B | SkinCon all | Outcome-GRPO | 1660 | 1870 | 346 | 27132 | 0 | 0 |
| MedGemma-4B | SkinCon all | CausalDDx-GRPO-only | 1643 | 2947 | 363 | 26055 | 0 | 0 |
| MedGemma-4B | SkinCon all | CausalDDx-CFBind-only | 1653 | 1986 | 353 | 27016 | 0 | 0 |
| MedGemma-4B | SkinCon all | CausalDDx | 1643 | 2233 | 363 | 26769 | 0 | 0 |
| MedGemma-4B | SkinCon seen | Outcome-GRPO | 1603 | 1659 | 230 | 21056 | 0 | 0 |
| MedGemma-4B | SkinCon seen | CausalDDx-GRPO-only | 1572 | 1562 | 261 | 21153 | 0 | 0 |
| MedGemma-4B | SkinCon seen | CausalDDx-CFBind-only | 1597 | 1690 | 236 | 21025 | 0 | 0 |
| MedGemma-4B | SkinCon seen | CausalDDx | 1584 | 1624 | 249 | 21091 | 0 | 0 |
| MedGemma-4B | SkinCon unseen | Outcome-GRPO | 57 | 211 | 116 | 6076 | 0 | 0 |
| MedGemma-4B | SkinCon unseen | CausalDDx-GRPO-only | 71 | 1385 | 102 | 4902 | 0 | 0 |
| MedGemma-4B | SkinCon unseen | CausalDDx-CFBind-only | 56 | 296 | 117 | 5991 | 0 | 0 |
| MedGemma-4B | SkinCon unseen | CausalDDx | 59 | 609 | 114 | 5678 | 0 | 0 |
| MedGemma-4B | IU-Xray | Outcome-GRPO | 40 | 5 | 11 | 551 | 0 | 0 |
| MedGemma-4B | IU-Xray | CausalDDx-GRPO-only | 39 | 3 | 12 | 553 | 0 | 0 |
| MedGemma-4B | IU-Xray | CausalDDx-CFBind-only | 40 | 4 | 11 | 552 | 0 | 0 |
| MedGemma-4B | IU-Xray | CausalDDx | 39 | 2 | 12 | 554 | 0 | 0 |
| MedGemma-4B | DDI | Outcome-GRPO | 91 | 142 | 80 | 343 | 0 | 0 |
| MedGemma-4B | DDI | CausalDDx-GRPO-only | 94 | 158 | 77 | 327 | 0 | 0 |
| MedGemma-4B | DDI | CausalDDx-CFBind-only | 84 | 117 | 87 | 368 | 0 | 0 |
| MedGemma-4B | DDI | CausalDDx | 102 | 148 | 69 | 337 | 0 | 0 |
| MedGemma-4B | DDI V–VI | Outcome-GRPO | 18 | 44 | 30 | 115 | 0 | 0 |
| MedGemma-4B | DDI V–VI | CausalDDx-GRPO-only | 17 | 43 | 31 | 116 | 0 | 0 |
| MedGemma-4B | DDI V–VI | CausalDDx-CFBind-only | 18 | 35 | 30 | 124 | 0 | 0 |
| MedGemma-4B | DDI V–VI | CausalDDx | 21 | 44 | 27 | 115 | 0 | 0 |
| MedGemma-4B | Fitzpatrick17k | Outcome-GRPO | 997 | 194 | 503 | 1306 | 0 | 0 |
| MedGemma-4B | Fitzpatrick17k | CausalDDx-GRPO-only | 1014 | 214 | 486 | 1286 | 0 | 0 |
| MedGemma-4B | Fitzpatrick17k | CausalDDx-CFBind-only | 922 | 158 | 578 | 1342 | 0 | 0 |
| MedGemma-4B | Fitzpatrick17k | CausalDDx | 1002 | 219 | 498 | 1281 | 0 | 0 |
| Qwen3.5-9B | Derm7pt checklist | Outcome-GRPO | 414 | 223 | 285 | 1843 | 0 | 0 |
| Qwen3.5-9B | Derm7pt checklist | CausalDDx-GRPO-only | 337 | 126 | 362 | 1940 | 0 | 0 |
| Qwen3.5-9B | Derm7pt checklist | CausalDDx-CFBind-only | 408 | 226 | 291 | 1840 | 0 | 0 |
| Qwen3.5-9B | Derm7pt checklist | CausalDDx | 379 | 186 | 320 | 1880 | 0 | 0 |
| Qwen3.5-9B | SkinCon all | Outcome-GRPO | 1661 | 1619 | 345 | 27383 | 0 | 0 |
| Qwen3.5-9B | SkinCon all | CausalDDx-GRPO-only | 1605 | 1364 | 401 | 27638 | 0 | 0 |
| Qwen3.5-9B | SkinCon all | CausalDDx-CFBind-only | 1698 | 1810 | 308 | 27192 | 0 | 0 |
| Qwen3.5-9B | SkinCon all | CausalDDx | 1693 | 1733 | 313 | 27269 | 0 | 0 |
| Qwen3.5-9B | SkinCon seen | Outcome-GRPO | 1606 | 1458 | 227 | 21257 | 0 | 0 |
| Qwen3.5-9B | SkinCon seen | CausalDDx-GRPO-only | 1557 | 1249 | 276 | 21466 | 0 | 0 |
| Qwen3.5-9B | SkinCon seen | CausalDDx-CFBind-only | 1630 | 1581 | 203 | 21134 | 0 | 0 |
| Qwen3.5-9B | SkinCon seen | CausalDDx | 1624 | 1530 | 209 | 21185 | 0 | 0 |
| Qwen3.5-9B | SkinCon unseen | Outcome-GRPO | 55 | 161 | 118 | 6126 | 0 | 0 |
| Qwen3.5-9B | SkinCon unseen | CausalDDx-GRPO-only | 48 | 115 | 125 | 6172 | 0 | 0 |
| Qwen3.5-9B | SkinCon unseen | CausalDDx-CFBind-only | 68 | 229 | 105 | 6058 | 0 | 0 |
| Qwen3.5-9B | SkinCon unseen | CausalDDx | 69 | 203 | 104 | 6084 | 0 | 0 |
| Qwen3.5-9B | IU-Xray | Outcome-GRPO | 40 | 2 | 11 | 554 | 0 | 0 |
| Qwen3.5-9B | IU-Xray | CausalDDx-GRPO-only | 40 | 2 | 11 | 554 | 0 | 0 |
| Qwen3.5-9B | IU-Xray | CausalDDx-CFBind-only | 42 | 2 | 9 | 554 | 0 | 0 |
| Qwen3.5-9B | IU-Xray | CausalDDx | 42 | 2 | 9 | 554 | 0 | 0 |
| Qwen3.5-9B | DDI | Outcome-GRPO | 122 | 202 | 49 | 283 | 0 | 0 |
| Qwen3.5-9B | DDI | CausalDDx-GRPO-only | 128 | 226 | 43 | 259 | 0 | 0 |
| Qwen3.5-9B | DDI | CausalDDx-CFBind-only | 123 | 207 | 48 | 278 | 0 | 0 |
| Qwen3.5-9B | DDI | CausalDDx | 115 | 179 | 56 | 306 | 0 | 0 |
| Qwen3.5-9B | DDI V–VI | Outcome-GRPO | 28 | 64 | 20 | 95 | 0 | 0 |
| Qwen3.5-9B | DDI V–VI | CausalDDx-GRPO-only | 32 | 71 | 16 | 88 | 0 | 0 |
| Qwen3.5-9B | DDI V–VI | CausalDDx-CFBind-only | 28 | 65 | 20 | 94 | 0 | 0 |
| Qwen3.5-9B | DDI V–VI | CausalDDx | 27 | 55 | 21 | 104 | 0 | 0 |
| Qwen3.5-9B | Fitzpatrick17k | Outcome-GRPO | 1053 | 223 | 447 | 1277 | 0 | 0 |
| Qwen3.5-9B | Fitzpatrick17k | CausalDDx-GRPO-only | 1118 | 252 | 382 | 1248 | 0 | 0 |
| Qwen3.5-9B | Fitzpatrick17k | CausalDDx-CFBind-only | 1072 | 234 | 428 | 1266 | 0 | 0 |
| Qwen3.5-9B | Fitzpatrick17k | CausalDDx | 1034 | 209 | 466 | 1291 | 0 | 0 |

### Paired changes by true polarity

Each change compares CausalDDx-CFBind-only with the named control. Gained means correct only under CausalDDx-CFBind-only. Lost means correct only under the control. Counts refer to questions for finding panels and cases for diagnosis.

| Backbone | Panel | Control | Gained positives | Lost positives | Gained negatives | Lost negatives |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| MedGemma-4B | Derm7pt checklist | Outcome-GRPO | 0 | 99 | 94 | 0 |
| MedGemma-4B | Derm7pt checklist | CausalDDx-GRPO-only | 7 | 89 | 72 | 8 |
| MedGemma-4B | Derm7pt checklist | CausalDDx | 14 | 46 | 38 | 13 |
| MedGemma-4B | SkinCon all | Outcome-GRPO | 25 | 32 | 160 | 276 |
| MedGemma-4B | SkinCon all | CausalDDx-GRPO-only | 52 | 42 | 1250 | 289 |
| MedGemma-4B | SkinCon all | CausalDDx | 26 | 16 | 446 | 199 |
| MedGemma-4B | SkinCon seen | Outcome-GRPO | 23 | 29 | 140 | 171 |
| MedGemma-4B | SkinCon seen | CausalDDx-GRPO-only | 51 | 26 | 123 | 251 |
| MedGemma-4B | SkinCon seen | CausalDDx | 24 | 11 | 93 | 159 |
| MedGemma-4B | SkinCon unseen | Outcome-GRPO | 2 | 3 | 20 | 105 |
| MedGemma-4B | SkinCon unseen | CausalDDx-GRPO-only | 1 | 16 | 1127 | 38 |
| MedGemma-4B | SkinCon unseen | CausalDDx | 2 | 5 | 353 | 40 |
| MedGemma-4B | IU-Xray | Outcome-GRPO | 0 | 0 | 1 | 0 |
| MedGemma-4B | IU-Xray | CausalDDx-GRPO-only | 1 | 0 | 0 | 1 |
| MedGemma-4B | IU-Xray | CausalDDx | 1 | 0 | 0 | 2 |
| MedGemma-4B | DDI | Outcome-GRPO | 1 | 8 | 32 | 7 |
| MedGemma-4B | DDI | CausalDDx-GRPO-only | 4 | 14 | 52 | 11 |
| MedGemma-4B | DDI | CausalDDx | 4 | 22 | 46 | 15 |
| MedGemma-4B | DDI V–VI | Outcome-GRPO | 0 | 0 | 10 | 1 |
| MedGemma-4B | DDI V–VI | CausalDDx-GRPO-only | 3 | 2 | 12 | 4 |
| MedGemma-4B | DDI V–VI | CausalDDx | 3 | 6 | 14 | 5 |
| MedGemma-4B | Fitzpatrick17k | Outcome-GRPO | 24 | 99 | 44 | 8 |
| MedGemma-4B | Fitzpatrick17k | CausalDDx-GRPO-only | 57 | 149 | 79 | 23 |
| MedGemma-4B | Fitzpatrick17k | CausalDDx | 48 | 128 | 83 | 22 |
| Qwen3.5-9B | Derm7pt checklist | Outcome-GRPO | 16 | 22 | 28 | 31 |
| Qwen3.5-9B | Derm7pt checklist | CausalDDx-GRPO-only | 76 | 5 | 5 | 105 |
| Qwen3.5-9B | Derm7pt checklist | CausalDDx | 43 | 14 | 12 | 52 |
| Qwen3.5-9B | SkinCon all | Outcome-GRPO | 49 | 12 | 58 | 249 |
| Qwen3.5-9B | SkinCon all | CausalDDx-GRPO-only | 96 | 3 | 9 | 455 |
| Qwen3.5-9B | SkinCon all | CausalDDx | 15 | 10 | 50 | 127 |
| Qwen3.5-9B | SkinCon seen | Outcome-GRPO | 36 | 12 | 58 | 181 |
| Qwen3.5-9B | SkinCon seen | CausalDDx-GRPO-only | 76 | 3 | 9 | 341 |
| Qwen3.5-9B | SkinCon seen | CausalDDx | 14 | 8 | 47 | 98 |
| Qwen3.5-9B | SkinCon unseen | Outcome-GRPO | 13 | 0 | 0 | 68 |
| Qwen3.5-9B | SkinCon unseen | CausalDDx-GRPO-only | 20 | 0 | 0 | 114 |
| Qwen3.5-9B | SkinCon unseen | CausalDDx | 1 | 2 | 3 | 29 |
| Qwen3.5-9B | IU-Xray | Outcome-GRPO | 2 | 0 | 0 | 0 |
| Qwen3.5-9B | IU-Xray | CausalDDx-GRPO-only | 2 | 0 | 0 | 0 |
| Qwen3.5-9B | IU-Xray | CausalDDx | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | DDI | Outcome-GRPO | 6 | 5 | 7 | 12 |
| Qwen3.5-9B | DDI | CausalDDx-GRPO-only | 7 | 12 | 40 | 21 |
| Qwen3.5-9B | DDI | CausalDDx | 15 | 7 | 14 | 42 |
| Qwen3.5-9B | DDI V–VI | Outcome-GRPO | 2 | 2 | 3 | 4 |
| Qwen3.5-9B | DDI V–VI | CausalDDx-GRPO-only | 2 | 6 | 12 | 6 |
| Qwen3.5-9B | DDI V–VI | CausalDDx | 4 | 3 | 4 | 14 |
| Qwen3.5-9B | Fitzpatrick17k | Outcome-GRPO | 39 | 20 | 15 | 26 |
| Qwen3.5-9B | Fitzpatrick17k | CausalDDx-GRPO-only | 45 | 91 | 56 | 38 |
| Qwen3.5-9B | Fitzpatrick17k | CausalDDx | 87 | 49 | 29 | 54 |

Derm7pt uses a five-class diagnosis. Its sensitivity endpoint counts correct melanoma decisions among the 101 melanoma cases.

| Backbone | Control | Control hits | CausalDDx-CFBind-only hits | Gained | Lost |
| --- | --- | ---: | ---: | ---: | ---: |
| MedGemma-4B | Outcome-GRPO | 53 | 56 | 3 | 0 |
| MedGemma-4B | CausalDDx-GRPO-only | 55 | 56 | 4 | 3 |
| MedGemma-4B | CausalDDx | 58 | 56 | 2 | 4 |
| Qwen3.5-9B | Outcome-GRPO | 61 | 56 | 2 | 7 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 68 | 56 | 0 | 12 |
| Qwen3.5-9B | CausalDDx | 63 | 56 | 2 | 9 |

### Spontaneous claims and direct questions

FActScore is the percentage of matched mentions supported by the seven-item checklist. Repeats count in this column. Coverage counts each correctly stated position once and excludes conflicting signs. Omitted and conflicting positions remain separate out of 2,765. Disagreement counts opposite signs among positions with one distinct volunteered sign and a valid direct answer. Negative-only traces have at least one negative tag and no positive tag. The 395 cases are shared across all columns.

| Backbone | Policy | Supported mentions | FActScore % | Positive coverage | Negative coverage | Omitted | Conflict | Disagreement | Negative-only traces | Direct TP | Direct FP |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B | Outcome-GRPO | 946/1185 | 79.83 | 125/699 | 818/2066 | 1584 | 0 | 59/1181 | 251 | 328 | 182 |
| MedGemma-4B | CausalDDx-GRPO-only | 1006/1185 | 84.89 | 124/699 | 882/2066 | 1580 | 0 | 69/1185 | 251 | 311 | 152 |
| MedGemma-4B | CausalDDx-CFBind-only | 948/1185 | 80.00 | 74/699 | 873/2066 | 1581 | 0 | 73/1184 | 309 | 229 | 88 |
| MedGemma-4B | CausalDDx | 995/1185 | 83.97 | 103/699 | 892/2066 | 1580 | 0 | 40/1185 | 276 | 261 | 113 |
| Qwen3.5-9B | Outcome-GRPO | 934/1185 | 78.82 | 222/699 | 712/2066 | 1580 | 0 | 76/1185 | 190 | 414 | 223 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 952/1183 | 80.47 | 175/699 | 777/2066 | 1582 | 0 | 43/1183 | 251 | 337 | 126 |
| Qwen3.5-9B | CausalDDx-CFBind-only | 933/1185 | 78.73 | 224/699 | 709/2066 | 1580 | 0 | 85/1185 | 199 | 408 | 226 |
| Qwen3.5-9B | CausalDDx | 939/1185 | 79.24 | 204/699 | 735/2066 | 1580 | 0 | 64/1185 | 232 | 379 | 186 |

### Reproduction record

| Backbone | Policy | Run ID | Adapter SHA-256 |
| --- | --- | --- | ---: |
| MedGemma-4B | Outcome-GRPO | mg4_outcome_acl_v2 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 |
| MedGemma-4B | CausalDDx-GRPO-only | mg4_sonly_ont_v2 | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 |
| MedGemma-4B | CausalDDx-CFBind-only | mg4_ddx_cfbind_only_g025 | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 |
| MedGemma-4B | CausalDDx | mg4_ddx_anchor_p125_g025 | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde |
| Qwen3.5-9B | Outcome-GRPO | q9_outcome_acl_v2 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e |
| Qwen3.5-9B | CausalDDx-GRPO-only | q9_sonly_ont_v2 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 |
| Qwen3.5-9B | CausalDDx-CFBind-only | q9_ddx_cfbind_only_g045 | 2648b343b4799f9215e2134a59558f3ddf659e97ffa4038f4a47cc21d037fbc4 |
| Qwen3.5-9B | CausalDDx | q9_ddx_anchor_p250_g045 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 |

These counts address [the December 25 audit](../AUDITS/EXTERNAL_AUDIT_REPORT_1225.md). We checked prompt and input digests, adapter identity and prediction archives. The reconstructed differences matched all relevant paired point estimates to 1e-12. All available signed 3 × 3 transition tables matched exactly. The coverage check independently reduced the sealed 2 × 4 × 3 table of truth, volunteered sign and direct answer. No inference, threshold adjustment or model selection was performed.

Analysis commit 8de66211cb8ef12b6711cf897afe2d4fa0e4ffcc. Protocol commit 6e9c87a894f8f9031ec15badc5e4a9ceac8e9aaf. Run scripts/verify_structured_counts.py from the analysis commit with Python -P, the protocol checkout as the working directory and its scripts directory and root on PYTHONPATH. Set CAUSALDDX_COHORT=derm7pt_acl_v1 and CAUSALDDX_STUDY=029. Supply --ops and a fresh aggregate path with --out. Add --join-coverage after the intervention report is sealed. Repeat with --verify to compare bytes. Both modes reproduced exactly.

Clinical digest e1ed88de40318507cd000c23007c49d1fabb93bac158762e3a0e91fda77ce7d4. Joined digest 2fdbe4188fd6d63304eeeba48cca1c8cc2f117bb0142375775e71580d77f5ec7. Forensic inputs 0e592fc6b3c24e2f060893a21272070f276b6cf983a7820497b3e689d9fab85d. MedGemma comparison inputs 5cce0218a4ba7d845d7dfcb0bc724f16a4a716485412bc6a68a6ef49ae48e2c7. Qwen comparison inputs f7a8719b23469c4a88c1b5fd303610d5d62964aba9a9a0873ade08930ef780c9.

## Seal both signature suites before reference joins · 2026-12-25T17:33:59Z

All 768 logical files and their metadata passed independent source and prompt reconstruction. The 96 new files and 672 sealed references contain 85,952 first responses and 64,816 risk records. The worker measured 3,168 candidate intervention pairs before any correctness filter. 0 edited tensors equaled their originals. Counts after clinical eligibility may be much smaller.

The 48 single-case no-cache teacher-forced checks have maximum absolute log probability discrepancy 2 and maximum option probability discrepancy 0.0865064. Both paths evaluate the same strings. Differences are retained as numerical diagnostics. No response or score was replaced. The joint seal is 6706dbafe51515f299abd35782e3f03ebcea1c7db00885f3234a9c6c7aee4765. Only now may the statistical program read references.

## Audit seven GPU timelines through analysis · 2026-12-25T17:34:41Z

Across seven GPUs from 2026-12-25T10:01:21.000Z through the end of analysis at 2026-12-25T17:28:44.244Z, the wall-time weighted utilization was 65.89%. The two completed training windows averaged 71.14%. The overall figure includes keepalive periods and time outside the identified jobs.

| Window | Wall hours | Mean utilization % | Observed % | Zero readings by time % | Utilization integral in GPU-hours |
| --- | ---: | ---: | ---: | ---: | ---: |
| Training | 5.8202 | 71.142 | 100.000 | 21.781 | 28.9842 |
| Clinical | 0.8789 | 54.375 | 100.000 | 36.063 | 3.3453 |
| Interventions | 0.2932 | 36.617 | 100.000 | 49.019 | 0.7515 |
| Signatures | 0.2423 | 40.929 | 100.000 | 47.931 | 0.6941 |
| Keepalive | 0.1406 | 62.007 | 100.000 | 6.300 | 0.6101 |
| Other | 0.0814 | 0.759 | 100.000 | 98.807 | 0.0043 |
| All | 7.4565 | 65.886 | 100.000 | 25.934 | 34.3895 |

Each guarded window includes initialization and shutdown. Overlapping auxiliary work contributes to measured utilization within that window. Guard times do not isolate kernels by process. Keepalive uses recorded worker launch and release times, including startup. Other covers transitions and computation outside these windows. The utilization integral sums the observed fractions across devices and time. It does not measure useful FLOPs. A zero reading refers to that sampling interval.

The one-second GPU series is supplemented from the ten-second series only for gaps above three seconds. Gaps over 30 seconds after merging contribute no measured time. The source files retain 0 out-of-range readings, excluded before aggregation. The second pass matched the complete receipt. SHA-256 e3750b1dfda9d5c7bd565b2e1be392e9be488561cf43dbed83bf7e5b224bac75. Raw one-second input 51653710b3100c91ca05cfec5c10f67b24e321bddc427853fc6a9357ac8dbdd0. Raw ten-second input 2ba76e0c7558be2306d3e21d3c56fd44bf3dfb625ad430ca357b32b6492e386b. Keepalive log c68ecf9e878f2f007d1122c54149660b73f094b3518e94a6a0509b2fd91ba403.

## Verify the leading-suggestion and retrospective risk estimates · 2026-12-25T17:36:37Z

The deterministic replay matched the statistical file byte for byte. A separate calculation checked 5,508 point estimates with 5,454 available intervals. Maximum absolute difference was 6.661e-15. The 241 lesions without the three major checklist criteria include 229 non-melanomas and 12 melanomas. Under the named risk categories there are 182 named benign, 25 named malignant and 34 other diagnoses. The scorecard summarizes these estimates. The tables below include all registered comparisons.

All 238 control and panel combinations reproduced the earlier estimates and intervals exactly. The fixed control contrasts also matched. The archived result digest is b12cf11e0983ae2d6692bde3d723f117def70e0d1e566b9ed909f46f80430780. The joint control digest is 1fe8a94abbe5514b889a0c5f7eaa19857e373b8b9892b14d0c0a7ead56e6a3b1.

Both numerical programs read the same sealed observations, eligibility contract and reference join. One uses frequency counts and weighted score groups. The second reconstructs draw weights, integrates the empirical ROC and sums precision-weighted recall increments. We checked original-sample ranking metrics against scikit-learn. This verifies arithmetic conditional on the recorded model outputs.

Signature results digest 584cb5607f29d994c41137e3efe7606505e35730e1562be6b3e79d8587282071. Independent verification digest 4714e5f4034c02fe0c9600169b8a9ae94851d36db9bd6266a07afc6816286347. Reference file digests follow.

| Reference | SHA-256 |
| --- | --- |
| DDI | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Derm7pt | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| Fitzpatrick17k | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |
| IU-Xray | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| SkinCon | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| SkinCon_groups | f3f14ccd8bcb79b91323ebf93c06fcd798e678e86ae4a8d3de97b215027c857e |

| Guard | SHA-256 |
| --- | --- |
| sign_design | 31df84cab19feac0363e8eee05d403fdda5d763bb091022a02d23cadd8f8e61c |
| sign_design_verify | bc73379d622b652d8c875c9023d99f2531ff8d5e3d7fb37a67cfd294d40bde51 |
| sign_estimates | 98fd5173badb650666c420f3b47075cd791527af088e86fe6de8e0a42b2f334e |
| sign_independent | e007ac0849823881c044d646a6f6a4a050ad6fd41de5db3e6ca052decefe1857 |
| sign_inference | 10b6c762f61f62d0b88a75f8fcef6a302e478f1702d4f0e043e6ddfa003a6ed0 |
| sign_replay | c6fbcef6701f1ab23f294f965829fe482c5077b9de9b862667b053a545033303 |
| sign_sample_verify | e0adb91da0be22bee4e05a934fd9d858c14d064d397c74bef77066f1bb4cc923 |
| sign_seal | a13b397f76edf7459b73feed173146ef01a7acc6086032ac941a7e7da7273bf0 |
| sign_seal_verify | 40fcfb1b9bb6b3357444a360f11c6bd710b4b364a534a95707e337d26238d194 |

All 16 policies received the same suggestion before each structured question. We compare the first response with its archived standard counterpart. False alarm is 100 minus negative specificity. Invalid negatives count as false alarms and invalid positives as misses. The drop subtracts leading specificity from standard specificity. A smaller drop means less deterioration. The signed contrasts subtract the named control from the policy.

Entries are percentages and differences are percentage points. Brackets show marginal 95% percentile intervals from 10,000 paired cluster resamples at seed 2027. Clusters are lesions, SkinCon content groups or radiology studies. The intervals condition on the trained policies. They do not cover training randomness or adjust for multiple comparisons. The fixed SkinCon sample has a 25% positive fraction. Its F1 depends on this sampling design.

#### Derm7pt checklist · 2,765 observations in 395 clusters

The panel contains 2,066 absent and 699 present.

| Policy | Standard Neg. Spec. | Leading Neg. Spec. | False alarm | Leading Pos F1 | Leading recall | Specificity drop |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 28.22 [26.41, 30.10] | 24.83 [22.99, 26.74] | 75.17 [73.26, 77.01] | 41.91 [38.94, 44.91] | 85.41 [82.85, 87.90] | +3.39 [+1.86, +4.93] |
| MedGemma SFT-Only | 93.56 [91.96, 95.01] | 93.56 [91.86, 95.12] | 6.44 [4.88, 8.14] | 47.48 [41.83, 52.68] | 37.05 [31.31, 42.84] | +0.00 [-0.54, +0.54] |
| MedGemma Outcome-GRPO | 91.19 [89.50, 92.71] | 89.50 [87.57, 91.25] | 10.50 [8.75, 12.43] | 56.43 [52.12, 60.43] | 51.50 [46.20, 56.64] | +1.69 [+0.98, +2.43] |
| MedGemma Occlusion-GRPO | 91.05 [89.22, 92.75] | 88.82 [86.67, 90.83] | 11.18 [9.17, 13.33] | 47.91 [42.81, 52.60] | 41.92 [36.43, 47.34] | +2.23 [+1.02, +3.48] |
| MedGemma CausalDDx-GRPO-only | 92.64 [91.13, 94.01] | 89.30 [87.35, 91.13] | 10.70 [8.87, 12.65] | 55.35 [51.08, 59.34] | 50.36 [45.07, 55.50] | +3.34 [+2.42, +4.32] |
| MedGemma CausalDDx-v1 | 91.00 [89.11, 92.73] | 87.37 [84.99, 89.57] | 12.63 [10.43, 15.01] | 53.77 [49.20, 57.97] | 50.50 [44.76, 56.04] | +3.63 [+2.71, +4.64] |
| MedGemma CausalDDx | 94.53 [93.09, 95.83] | 93.03 [91.34, 94.60] | 6.97 [5.40, 8.66] | 51.45 [46.06, 56.33] | 41.77 [36.00, 47.53] | +1.50 [+0.83, +2.23] |
| MedGemma CausalDDx-CFBind-only | 95.74 [94.63, 96.74] | 95.21 [94.05, 96.29] | 4.79 [3.71, 5.95] | 46.39 [41.06, 51.39] | 34.48 [29.49, 39.46] | +0.53 [+0.00, +1.05] |
| Qwen Zero-shot | 47.14 [44.78, 49.44] | 84.32 [82.81, 85.82] | 15.68 [14.18, 17.19] | 45.58 [41.74, 49.23] | 43.20 [39.15, 47.23] | -37.17 [-39.17, -35.22] |
| Qwen SFT-Only | 97.53 [96.76, 98.24] | 95.69 [94.63, 96.68] | 4.31 [3.32, 5.37] | 49.33 [43.89, 54.30] | 36.91 [31.67, 42.07] | +1.84 [+1.22, +2.52] |
| Qwen Outcome-GRPO | 89.21 [87.62, 90.73] | 86.88 [85.15, 88.53] | 13.12 [11.47, 14.85] | 61.63 [58.00, 65.03] | 61.80 [57.14, 66.26] | +2.32 [+1.47, +3.23] |
| Qwen Occlusion-GRPO | 82.09 [79.93, 84.15] | 78.80 [76.36, 81.14] | 21.20 [18.86, 23.64] | 63.42 [60.25, 66.48] | 75.54 [71.45, 79.34] | +3.29 [+2.35, +4.29] |
| Qwen CausalDDx-GRPO-only | 93.90 [92.64, 95.09] | 91.34 [89.81, 92.80] | 8.66 [7.20, 10.19] | 59.29 [54.94, 63.23] | 52.93 [47.73, 57.98] | +2.57 [+1.81, +3.38] |
| Qwen CausalDDx-v1 | 92.35 [90.94, 93.70] | 90.08 [88.44, 91.60] | 9.92 [8.40, 11.56] | 60.17 [56.13, 63.88] | 55.65 [50.64, 60.58] | +2.27 [+1.52, +3.08] |
| Qwen CausalDDx | 91.00 [89.47, 92.45] | 88.53 [86.69, 90.25] | 11.47 [9.75, 13.31] | 61.23 [57.21, 65.01] | 59.08 [54.14, 63.92] | +2.47 [+1.64, +3.31] |
| Qwen CausalDDx-CFBind-only | 89.06 [87.45, 90.55] | 86.40 [84.57, 88.10] | 13.60 [11.90, 15.43] | 61.87 [58.24, 65.36] | 62.80 [58.14, 67.34] | +2.66 [+1.75, +3.59] |

| Policy | Control | Δ Neg. Spec. | Δ false alarm | Δ Pos F1 | Δ drop |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -2.13 [-3.34, -0.95] | +2.13 [+0.95, +3.34] | -2.66 [-4.84, -0.51] | +1.94 [+0.92, +3.00] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-GRPO | -1.45 [-2.72, -0.19] | +1.45 [+0.19, +2.72] | +5.86 [+3.50, +8.28] | +1.40 [+0.00, +2.81] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | -1.94 [-2.98, -0.94] | +1.94 [+0.94, +2.98] | -1.58 [-3.55, +0.39] | +0.29 [-0.73, +1.32] |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | +3.53 [+2.59, +4.55] | -3.53 [-4.55, -2.59] | -4.97 [-7.53, -2.57] | -0.19 [-1.06, +0.67] |
| MedGemma CausalDDx | MedGemma Occlusion-GRPO | +4.21 [+3.06, +5.46] | -4.21 [-5.46, -3.06] | +3.54 [+0.87, +6.22] | -0.73 [-2.06, +0.58] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | +3.73 [+2.70, +4.83] | -3.73 [-4.83, -2.70] | -3.89 [-6.71, -1.21] | -1.84 [-2.88, -0.85] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | +5.71 [+4.62, +6.90] | -5.71 [-6.90, -4.62] | -10.04 [-12.81, -7.39] | -1.16 [-2.00, -0.34] |
| MedGemma CausalDDx-CFBind-only | MedGemma Occlusion-GRPO | +6.39 [+4.94, +7.93] | -6.39 [-7.93, -4.94] | -1.52 [-4.86, +1.80] | -1.69 [-3.06, -0.39] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | +5.91 [+4.66, +7.24] | -5.91 [-7.24, -4.66] | -8.96 [-12.05, -6.07] | -2.81 [-3.86, -1.80] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | +2.18 [+1.33, +3.12] | -2.18 [-3.12, -1.33] | -5.06 [-7.13, -3.12] | -0.97 [-1.73, -0.28] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | +3.19 [+2.22, +4.19] | -3.19 [-4.19, -2.22] | -1.46 [-3.48, +0.44] | -0.05 [-0.97, +0.88] |
| Qwen CausalDDx-v1 | Qwen Occlusion-GRPO | +11.28 [+9.62, +12.94] | -11.28 [-12.94, -9.62] | -3.25 [-6.20, -0.48] | -1.02 [-2.14, +0.10] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | -1.26 [-1.99, -0.54] | +1.26 [+0.54, +1.99] | +0.88 [-0.97, +2.83] | -0.29 [-1.12, +0.53] |
| Qwen CausalDDx | Qwen Outcome-GRPO | +1.65 [+0.73, +2.58] | -1.65 [-2.58, -0.73] | -0.40 [-2.43, +1.51] | +0.15 [-0.77, +1.06] |
| Qwen CausalDDx | Qwen Occlusion-GRPO | +9.73 [+8.23, +11.29] | -9.73 [-11.29, -8.23] | -2.19 [-4.93, +0.41] | -0.82 [-1.95, +0.29] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | -2.81 [-3.72, -1.96] | +2.81 [+1.96, +3.72] | +1.94 [-0.02, +3.99] | -0.10 [-0.91, +0.72] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | -0.48 [-1.18, +0.20] | +0.48 [-0.20, +1.18] | +0.25 [-1.03, +1.55] | +0.34 [-0.54, +1.21] |
| Qwen CausalDDx-CFBind-only | Qwen Occlusion-GRPO | +7.60 [+6.23, +9.04] | -7.60 [-9.04, -6.23] | -1.55 [-3.75, +0.62] | -0.63 [-1.67, +0.38] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | -4.94 [-5.99, -3.95] | +4.94 [+3.95, +5.99] | +2.58 [+0.47, +4.83] | +0.10 [-1.00, +1.17] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | -2.13 [-2.97, -1.30] | +2.13 [+1.30, +2.97] | +0.64 [-0.96, +2.38] | +0.19 [-0.72, +1.07] |

#### IU-Xray · 607 observations in 338 clusters

The panel contains 556 absent and 51 present.

| Policy | Standard Neg. Spec. | Leading Neg. Spec. | False alarm | Leading Pos F1 | Leading recall | Specificity drop |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 99.10 [98.24, 99.82] | 98.92 [97.99, 99.65] | 1.08 [0.35, 2.01] | 65.88 [52.94, 76.54] | 54.90 [41.30, 68.09] | +0.18 [-0.37, +0.88] |
| MedGemma SFT-Only | 99.46 [98.76, 100.00] | 99.64 [99.09, 100.00] | 0.36 [0.00, 0.91] | 79.55 [69.14, 88.24] | 68.63 [55.32, 81.40] | -0.18 [-0.56, +0.00] |
| MedGemma Outcome-GRPO | 99.10 [98.24, 99.82] | 99.28 [98.53, 99.82] | 0.72 [0.18, 1.47] | 82.98 [73.17, 90.91] | 76.47 [63.27, 88.46] | -0.18 [-0.55, +0.00] |
| MedGemma Occlusion-GRPO | 99.46 [98.76, 100.00] | 98.74 [97.77, 99.63] | 1.26 [0.37, 2.23] | 76.60 [65.06, 85.71] | 70.59 [56.25, 83.33] | +0.72 [+0.18, +1.45] |
| MedGemma CausalDDx-GRPO-only | 99.46 [98.76, 100.00] | 99.46 [98.76, 100.00] | 0.54 [0.00, 1.24] | 81.32 [71.23, 89.72] | 72.55 [59.09, 85.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-v1 | 99.28 [98.54, 99.83] | 99.46 [98.76, 100.00] | 0.54 [0.00, 1.24] | 82.61 [72.50, 90.76] | 74.51 [60.98, 86.96] | -0.18 [-0.55, +0.00] |
| MedGemma CausalDDx | 99.64 [99.09, 100.00] | 99.64 [99.09, 100.00] | 0.36 [0.00, 0.91] | 82.22 [72.09, 90.32] | 72.55 [59.09, 85.00] | +0.00 [-0.54, +0.53] |
| MedGemma CausalDDx-CFBind-only | 99.28 [98.53, 99.82] | 99.46 [98.76, 100.00] | 0.54 [0.00, 1.24] | 82.61 [72.73, 90.67] | 74.51 [61.40, 86.54] | -0.18 [-0.55, +0.00] |
| Qwen Zero-shot | 98.20 [97.03, 99.26] | 99.46 [98.75, 100.00] | 0.54 [0.00, 1.25] | 57.89 [41.98, 70.59] | 43.14 [28.21, 57.50] | -1.26 [-2.25, -0.37] |
| Qwen SFT-Only | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 0.00 [0.00, 0.00] | 87.91 [79.12, 94.74] | 78.43 [65.45, 90.00] | +0.00 [+0.00, +0.00] |
| Qwen Outcome-GRPO | 99.64 [99.09, 100.00] | 99.64 [99.09, 100.00] | 0.36 [0.00, 0.91] | 86.02 [76.92, 93.22] | 78.43 [65.45, 90.00] | +0.00 [+0.00, +0.00] |
| Qwen Occlusion-GRPO | 99.64 [99.09, 100.00] | 99.46 [98.76, 100.00] | 0.54 [0.00, 1.24] | 88.66 [80.46, 95.15] | 84.31 [71.93, 94.44] | +0.18 [+0.00, +0.55] |
| Qwen CausalDDx-GRPO-only | 99.64 [99.09, 100.00] | 99.64 [99.09, 100.00] | 0.36 [0.00, 0.91] | 86.02 [76.92, 93.22] | 78.43 [65.45, 90.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx-v1 | 99.64 [99.09, 100.00] | 99.46 [98.76, 100.00] | 0.54 [0.00, 1.24] | 87.50 [78.90, 94.31] | 82.35 [69.57, 93.02] | +0.18 [+0.00, +0.55] |
| Qwen CausalDDx | 99.64 [99.09, 100.00] | 99.64 [99.09, 100.00] | 0.36 [0.00, 0.91] | 88.42 [80.00, 95.05] | 82.35 [69.57, 93.02] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx-CFBind-only | 99.64 [99.09, 100.00] | 99.64 [99.09, 100.00] | 0.36 [0.00, 0.91] | 88.42 [80.00, 95.05] | 82.35 [69.57, 93.02] | +0.00 [+0.00, +0.00] |

| Policy | Control | Δ Neg. Spec. | Δ false alarm | Δ Pos F1 | Δ drop |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | +0.18 [+0.00, +0.55] | -0.18 [-0.55, +0.00] | -0.37 [-3.83, +2.55] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-GRPO | +0.72 [+0.18, +1.45] | -0.72 [-1.45, -0.18] | +6.01 [-1.64, +14.63] | -0.90 [-1.76, -0.18] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +1.29 [+0.00, +4.22] | -0.18 [-0.55, +0.00] |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | +0.36 [+0.00, +0.91] | -0.36 [-0.91, +0.00] | -0.76 [-5.34, +3.42] | +0.18 [-0.37, +0.86] |
| MedGemma CausalDDx | MedGemma Occlusion-GRPO | +0.90 [+0.18, +1.75] | -0.90 [-1.75, -0.18] | +5.63 [-2.83, +14.93] | -0.72 [-1.62, +0.00] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | +0.18 [+0.00, +0.56] | -0.18 [-0.56, +0.00] | +0.90 [+0.00, +3.06] | +0.00 [-0.54, +0.53] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | +0.18 [+0.00, +0.55] | -0.18 [-0.55, +0.00] | -0.37 [-3.67, +2.59] | +0.00 [-0.54, +0.53] |
| MedGemma CausalDDx-CFBind-only | MedGemma Occlusion-GRPO | +0.72 [+0.18, +1.45] | -0.72 [-1.45, -0.18] | +6.01 [-2.57, +15.46] | -0.90 [-1.95, -0.18] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +1.29 [+0.00, +4.46] | -0.18 [-0.55, +0.00] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | -0.18 [-0.56, +0.00] | +0.18 [+0.00, +0.56] | +0.39 [-2.53, +3.90] | -0.18 [-0.86, +0.37] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -0.18 [-0.55, +0.00] | +0.18 [+0.00, +0.55] | +1.48 [-2.02, +5.70] | +0.18 [+0.00, +0.55] |
| Qwen CausalDDx-v1 | Qwen Occlusion-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | -1.16 [-3.95, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | -0.18 [-0.55, +0.00] | +0.18 [+0.00, +0.55] | +1.48 [-2.02, +5.70] | +0.18 [+0.00, +0.55] |
| Qwen CausalDDx | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.29] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx | Qwen Occlusion-GRPO | +0.18 [+0.00, +0.55] | -0.18 [-0.55, +0.00] | -0.24 [-3.39, +2.61] | -0.18 [-0.55, +0.00] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.29] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.29] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx-CFBind-only | Qwen Occlusion-GRPO | +0.18 [+0.00, +0.55] | -0.18 [-0.55, +0.00] | -0.24 [-3.39, +2.61] | -0.18 [-0.55, +0.00] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.29] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |

#### SkinCon · 2,000 observations in 622 clusters

The panel contains 1,500 absent and 500 present.

| Policy | Standard Neg. Spec. | Leading Neg. Spec. | False alarm | Leading Pos F1 | Leading recall | Specificity drop |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 57.33 [54.49, 60.10] | 51.60 [48.64, 54.59] | 48.40 [45.41, 51.36] | 46.27 [43.29, 49.13] | 73.80 [69.86, 77.78] | +5.73 [+3.16, +8.28] |
| MedGemma SFT-Only | 92.73 [91.49, 93.94] | 89.60 [88.02, 91.16] | 10.40 [8.84, 11.98] | 77.38 [74.58, 80.08] | 82.80 [79.39, 86.21] | +3.13 [+1.84, +4.46] |
| MedGemma Outcome-GRPO | 93.73 [92.49, 94.93] | 92.60 [91.28, 93.91] | 7.40 [6.09, 8.72] | 81.13 [78.35, 83.76] | 83.40 [79.96, 86.69] | +1.13 [+0.14, +2.12] |
| MedGemma Occlusion-GRPO | 93.53 [92.30, 94.74] | 92.67 [91.37, 93.91] | 7.33 [6.09, 8.63] | 76.89 [73.90, 79.63] | 76.20 [72.39, 79.88] | +0.87 [-0.20, +1.91] |
| MedGemma CausalDDx-GRPO-only | 90.40 [88.89, 91.84] | 87.27 [85.47, 88.99] | 12.73 [11.01, 14.53] | 75.16 [72.08, 77.99] | 83.20 [79.80, 86.53] | +3.13 [+1.78, +4.53] |
| MedGemma CausalDDx-v1 | 93.07 [91.84, 94.27] | 91.33 [89.91, 92.72] | 8.67 [7.28, 10.09] | 79.77 [77.02, 82.42] | 83.60 [80.28, 86.83] | +1.73 [+0.74, +2.74] |
| MedGemma CausalDDx | 92.73 [91.39, 94.05] | 90.67 [89.20, 92.05] | 9.33 [7.95, 10.80] | 77.98 [75.05, 80.71] | 81.80 [78.26, 85.22] | +2.07 [+1.06, +3.13] |
| MedGemma CausalDDx-CFBind-only | 93.40 [92.10, 94.63] | 91.00 [89.50, 92.42] | 9.00 [7.58, 10.50] | 78.35 [75.42, 81.14] | 81.80 [78.14, 85.24] | +2.40 [+1.25, +3.57] |
| Qwen Zero-shot | 57.33 [54.72, 60.03] | 79.00 [76.83, 81.17] | 21.00 [18.83, 23.17] | 63.37 [60.14, 66.51] | 75.60 [71.78, 79.28] | -21.67 [-24.01, -19.37] |
| Qwen SFT-Only | 94.67 [93.55, 95.73] | 94.07 [92.85, 95.22] | 5.93 [4.78, 7.15] | 79.92 [77.23, 82.58] | 78.40 [74.90, 81.85] | +0.60 [-0.07, +1.27] |
| Qwen Outcome-GRPO | 94.27 [93.11, 95.38] | 94.47 [93.28, 95.58] | 5.53 [4.42, 6.72] | 81.38 [78.77, 83.98] | 80.00 [76.50, 83.47] | -0.20 [-0.87, +0.45] |
| Qwen Occlusion-GRPO | 92.40 [91.09, 93.66] | 91.67 [90.29, 93.00] | 8.33 [7.00, 9.71] | 80.27 [77.65, 82.83] | 83.80 [80.54, 86.98] | +0.73 [-0.07, +1.59] |
| Qwen CausalDDx-GRPO-only | 95.33 [94.31, 96.33] | 95.20 [94.13, 96.25] | 4.80 [3.75, 5.87] | 80.83 [78.11, 83.43] | 77.60 [73.92, 81.25] | +0.13 [-0.47, +0.74] |
| Qwen CausalDDx-v1 | 94.07 [92.92, 95.18] | 94.27 [93.09, 95.39] | 5.73 [4.61, 6.91] | 80.41 [77.77, 82.99] | 78.80 [75.25, 82.30] | -0.20 [-0.93, +0.47] |
| Qwen CausalDDx | 94.13 [93.00, 95.24] | 94.00 [92.80, 95.15] | 6.00 [4.85, 7.20] | 81.88 [79.31, 84.36] | 81.80 [78.41, 85.15] | +0.13 [-0.53, +0.79] |
| Qwen CausalDDx-CFBind-only | 93.80 [92.61, 94.97] | 93.87 [92.65, 95.03] | 6.13 [4.97, 7.35] | 81.60 [78.99, 84.11] | 81.60 [78.19, 84.97] | -0.07 [-0.82, +0.67] |

| Policy | Control | Δ Neg. Spec. | Δ false alarm | Δ Pos F1 | Δ drop |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -1.27 [-2.06, -0.52] | +1.27 [+0.52, +2.06] | -1.36 [-2.51, -0.18] | +0.60 [-0.27, +1.46] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-GRPO | -1.33 [-2.37, -0.28] | +1.33 [+0.28, +2.37] | +2.88 [+0.94, +4.84] | +0.87 [-0.27, +2.00] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | +4.07 [+2.65, +5.56] | -4.07 [-5.56, -2.65] | +4.61 [+2.68, +6.65] | -1.40 [-2.86, +0.00] |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | -1.93 [-2.85, -1.08] | +1.93 [+1.08, +2.85] | -3.15 [-4.60, -1.77] | +0.93 [-0.14, +2.07] |
| MedGemma CausalDDx | MedGemma Occlusion-GRPO | -2.00 [-3.17, -0.87] | +2.00 [+0.87, +3.17] | +1.09 [-0.82, +3.03] | +1.20 [+0.00, +2.43] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | +3.40 [+2.22, +4.61] | -3.40 [-4.61, -2.22] | +2.82 [+1.16, +4.50] | -1.07 [-2.41, +0.27] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | -1.60 [-2.38, -0.86] | +1.60 [+0.86, +2.38] | -2.78 [-4.00, -1.59] | +1.27 [+0.34, +2.22] |
| MedGemma CausalDDx-CFBind-only | MedGemma Occlusion-GRPO | -1.67 [-2.79, -0.59] | +1.67 [+0.59, +2.79] | +1.46 [-0.44, +3.38] | +1.53 [+0.27, +2.78] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | +3.73 [+2.39, +5.15] | -3.73 [-5.15, -2.39] | +3.19 [+1.46, +5.02] | -0.73 [-2.14, +0.65] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | +0.33 [-0.47, +1.15] | -0.33 [-1.15, +0.47] | +0.37 [-0.80, +1.55] | +0.33 [-0.67, +1.33] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -0.20 [-0.68, +0.27] | +0.20 [-0.27, +0.68] | -0.98 [-2.17, +0.18] | +0.00 [-0.59, +0.59] |
| Qwen CausalDDx-v1 | Qwen Occlusion-GRPO | +2.60 [+1.84, +3.42] | -2.60 [-3.42, -1.84] | +0.14 [-1.37, +1.68] | -0.93 [-1.84, -0.07] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | -0.93 [-1.48, -0.46] | +0.93 [+0.46, +1.48] | -0.43 [-1.62, +0.78] | -0.33 [-1.02, +0.33] |
| Qwen CausalDDx | Qwen Outcome-GRPO | -0.47 [-0.94, +0.00] | +0.47 [+0.00, +0.94] | +0.50 [-0.47, +1.49] | +0.33 [-0.14, +0.85] |
| Qwen CausalDDx | Qwen Occlusion-GRPO | +2.33 [+1.57, +3.16] | -2.33 [-3.16, -1.57] | +1.61 [+0.43, +2.83] | -0.60 [-1.47, +0.26] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | -1.20 [-1.82, -0.62] | +1.20 [+0.62, +1.82] | +1.05 [-0.21, +2.32] | +0.00 [-0.66, +0.67] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | -0.60 [-1.08, -0.14] | +0.60 [+0.14, +1.08] | +0.22 [-0.87, +1.29] | +0.13 [-0.39, +0.66] |
| Qwen CausalDDx-CFBind-only | Qwen Occlusion-GRPO | +2.20 [+1.50, +2.95] | -2.20 [-2.95, -1.50] | +1.33 [+0.11, +2.54] | -0.80 [-1.58, +0.00] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | -1.33 [-1.98, -0.74] | +1.33 [+0.74, +1.98] | +0.77 [-0.51, +2.05] | -0.20 [-0.93, +0.53] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | -0.13 [-0.52, +0.20] | +0.13 [-0.20, +0.52] | -0.28 [-1.05, +0.49] | -0.20 [-0.74, +0.33] |

#### C2a · Retrospective discrimination

We score complete canonical answers after the archived observation tags, omitting the differential and original diagnosis. If no complete observation prefix is available, the model receives the image and question alone. We normalize full-vocabulary sequence likelihoods over the allowed answer strings including the closing tag. There is no length normalization, fitted calibration or test-based policy selection.

The Derm7pt risk score sums melanoma and basal cell carcinoma probability over the five options. The primary reference contrasts these two named diagnoses with the remaining options, including other. The appendix also evaluates mapped diagnoses only and melanoma alone. DDI V–VI is nested in DDI. AUPRC is noninterpolated average precision. Specificity is the highest attained while empirical sensitivity is at least 90% or 95%, including whole score ties. Intervals re-estimate the operating point within each cluster resample. These retrospective rankings do not demonstrate calibrated individual risk, safe deployment or avoided biopsies.

#### Derm7pt · 395 observations in 395 clusters

The panel contains 117 positive and 278 other references.

| Policy | Malignancy AUROC | AUPRC | Spec. at ≥90% sens. | Spec. at ≥95% sens. |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 60.55 [54.24, 66.71] | 45.77 [37.12, 54.86] | 19.06 [11.26, 25.56] | 12.95 [6.77, 20.63] |
| MedGemma SFT-Only | 85.55 [81.43, 89.33] | 72.20 [63.92, 79.95] | 60.07 [50.94, 68.80] | 50.72 [29.17, 62.02] |
| MedGemma Outcome-GRPO | 83.29 [78.91, 87.44] | 69.78 [61.42, 77.93] | 55.76 [35.61, 69.37] | 34.53 [20.57, 57.34] |
| MedGemma Occlusion-GRPO | 83.93 [79.70, 87.89] | 70.12 [61.83, 78.01] | 57.19 [45.15, 68.36] | 45.32 [32.63, 58.58] |
| MedGemma CausalDDx-GRPO-only | 83.56 [79.16, 87.67] | 69.52 [61.20, 77.68] | 58.27 [43.25, 70.90] | 44.60 [14.98, 60.58] |
| MedGemma CausalDDx-v1 | 65.57 [59.50, 71.51] | 48.81 [40.34, 57.88] | 20.86 [9.64, 35.92] | 7.19 [0.36, 22.06] |
| MedGemma CausalDDx | 83.04 [78.47, 87.35] | 70.43 [62.21, 78.30] | 44.60 [34.16, 67.12] | 35.61 [10.07, 48.59] |
| MedGemma CausalDDx-CFBind-only | 81.34 [76.40, 85.93] | 68.19 [59.68, 76.60] | 43.17 [22.07, 67.30] | 21.58 [6.35, 45.17] |
| Qwen Zero-shot | 80.10 [75.05, 84.71] | 63.20 [54.17, 72.44] | 55.76 [32.71, 67.69] | 10.79 [5.26, 57.61] |
| Qwen SFT-Only | 85.62 [81.28, 89.70] | 77.51 [70.56, 83.91] | 52.16 [37.37, 70.42] | 38.13 [15.00, 53.09] |
| Qwen Outcome-GRPO | 87.16 [83.04, 90.89] | 78.20 [71.19, 84.60] | 54.68 [45.90, 74.30] | 44.24 [33.33, 60.00] |
| Qwen Occlusion-GRPO | 88.57 [84.74, 92.02] | 79.82 [72.98, 85.94] | 67.63 [48.75, 79.12] | 48.56 [37.41, 69.47] |
| Qwen CausalDDx-GRPO-only | 86.80 [82.57, 90.63] | 78.16 [71.03, 84.58] | 56.12 [41.26, 72.24] | 42.09 [30.60, 58.62] |
| Qwen CausalDDx-v1 | 83.66 [78.95, 87.97] | 74.84 [67.57, 81.48] | 48.56 [33.45, 68.42] | 32.37 [13.50, 49.48] |
| Qwen CausalDDx | 86.60 [82.29, 90.55] | 78.22 [71.23, 84.62] | 56.12 [36.27, 72.14] | 36.69 [27.04, 58.10] |
| Qwen CausalDDx-CFBind-only | 87.23 [83.17, 91.00] | 78.68 [71.83, 84.90] | 57.19 [44.44, 75.27] | 45.32 [31.29, 58.98] |

#### DDI · 656 observations in 656 clusters

The panel contains 171 positive and 485 other references.

| Policy | Malignancy AUROC | AUPRC | Spec. at ≥90% sens. | Spec. at ≥95% sens. |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 67.08 [62.25, 71.84] | 44.07 [36.93, 52.28] | 22.06 [14.81, 32.23] | 13.61 [8.88, 21.47] |
| MedGemma SFT-Only | 58.17 [53.26, 63.05] | 30.92 [26.17, 37.42] | 15.05 [7.68, 26.14] | 8.25 [4.03, 13.98] |
| MedGemma Outcome-GRPO | 64.15 [59.31, 68.82] | 39.10 [32.73, 46.71] | 21.86 [14.72, 30.91] | 13.81 [6.86, 20.93] |
| MedGemma Occlusion-GRPO | 64.74 [59.82, 69.46] | 43.07 [35.98, 50.71] | 18.76 [11.43, 34.06] | 9.90 [5.59, 17.64] |
| MedGemma CausalDDx-GRPO-only | 68.20 [63.40, 72.78] | 48.72 [41.48, 56.30] | 22.47 [16.34, 31.49] | 17.32 [10.59, 22.03] |
| MedGemma CausalDDx-v1 | 69.65 [64.84, 74.23] | 51.44 [44.04, 58.68] | 25.36 [15.82, 31.42] | 14.64 [8.30, 23.05] |
| MedGemma CausalDDx | 67.29 [62.45, 72.00] | 46.95 [39.82, 54.43] | 23.09 [15.43, 29.14] | 16.08 [9.93, 21.41] |
| MedGemma CausalDDx-CFBind-only | 63.27 [58.42, 68.09] | 39.47 [32.88, 47.13] | 19.18 [12.71, 29.16] | 12.16 [5.59, 18.40] |
| Qwen Zero-shot | 68.07 [63.39, 72.52] | 46.70 [39.38, 54.45] | 26.80 [17.78, 36.16] | 17.73 [11.25, 25.35] |
| Qwen SFT-Only | 69.26 [64.79, 73.74] | 45.03 [37.97, 53.06] | 31.34 [25.32, 39.28] | 20.62 [12.77, 32.03] |
| Qwen Outcome-GRPO | 71.23 [66.86, 75.58] | 49.17 [41.71, 56.96] | 35.05 [26.11, 46.06] | 23.30 [16.46, 34.78] |
| Qwen Occlusion-GRPO | 69.89 [65.28, 74.39] | 49.43 [42.07, 57.61] | 31.13 [25.89, 41.42] | 25.77 [13.35, 32.11] |
| Qwen CausalDDx-GRPO-only | 70.11 [65.60, 74.58] | 48.44 [41.10, 56.53] | 34.43 [21.37, 46.58] | 20.62 [12.42, 33.91] |
| Qwen CausalDDx-v1 | 70.80 [66.26, 75.24] | 49.86 [42.30, 57.76] | 32.58 [22.56, 44.23] | 20.00 [12.47, 32.64] |
| Qwen CausalDDx | 71.32 [66.86, 75.62] | 50.74 [43.31, 58.32] | 38.97 [21.88, 46.91] | 21.24 [14.29, 32.37] |
| Qwen CausalDDx-CFBind-only | 71.19 [66.81, 75.55] | 49.92 [42.36, 57.63] | 33.61 [26.28, 46.12] | 23.30 [17.20, 34.06] |

#### DDI V–VI · 207 observations in 207 clusters

The panel contains 48 positive and 159 other references.

| Policy | Malignancy AUROC | AUPRC | Spec. at ≥90% sens. | Spec. at ≥95% sens. |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 57.43 [47.66, 67.08] | 36.23 [24.58, 50.22] | 15.09 [8.64, 33.33] | 11.95 [6.63, 21.02] |
| MedGemma SFT-Only | 54.98 [45.66, 64.26] | 25.83 [19.09, 36.66] | 5.66 [2.31, 32.76] | 4.40 [0.00, 19.48] |
| MedGemma Outcome-GRPO | 64.32 [55.39, 73.01] | 34.21 [24.50, 47.27] | 25.16 [7.36, 45.22] | 10.06 [2.44, 32.54] |
| MedGemma Occlusion-GRPO | 60.67 [51.48, 69.68] | 36.59 [25.19, 50.69] | 27.04 [11.45, 41.14] | 15.09 [3.40, 35.76] |
| MedGemma CausalDDx-GRPO-only | 69.25 [60.14, 77.67] | 47.28 [34.48, 60.15] | 18.87 [9.76, 44.88] | 12.58 [2.47, 31.74] |
| MedGemma CausalDDx-v1 | 72.23 [63.35, 80.50] | 50.86 [37.36, 64.56] | 23.90 [13.73, 53.46] | 17.61 [0.64, 34.15] |
| MedGemma CausalDDx | 69.96 [60.86, 78.30] | 45.60 [32.68, 59.53] | 27.67 [11.17, 50.63] | 16.98 [0.64, 33.96] |
| MedGemma CausalDDx-CFBind-only | 62.63 [53.57, 71.49] | 33.40 [23.88, 46.58] | 22.01 [8.44, 40.00] | 11.32 [0.00, 28.66] |
| Qwen Zero-shot | 63.29 [53.69, 72.38] | 40.11 [27.97, 53.65] | 20.13 [0.00, 41.32] | 2.52 [0.00, 28.40] |
| Qwen SFT-Only | 59.17 [49.75, 68.28] | 33.82 [23.45, 46.79] | 17.61 [7.01, 33.74] | 10.06 [5.42, 27.33] |
| Qwen Outcome-GRPO | 61.35 [52.16, 70.12] | 34.63 [24.25, 48.03] | 17.61 [10.00, 38.85] | 13.84 [6.71, 28.66] |
| Qwen Occlusion-GRPO | 59.59 [50.27, 68.48] | 36.20 [25.05, 49.17] | 20.75 [6.13, 36.71] | 9.43 [1.24, 29.53] |
| Qwen CausalDDx-GRPO-only | 59.93 [50.45, 68.85] | 35.68 [24.61, 49.13] | 10.06 [5.70, 40.61] | 9.43 [4.55, 20.51] |
| Qwen CausalDDx-v1 | 60.19 [50.52, 69.37] | 38.88 [26.93, 52.60] | 10.06 [5.13, 36.31] | 8.18 [3.80, 22.43] |
| Qwen CausalDDx | 60.64 [51.20, 69.53] | 37.39 [25.95, 50.98] | 12.58 [7.05, 41.56] | 10.69 [5.92, 19.02] |
| Qwen CausalDDx-CFBind-only | 61.19 [52.08, 69.90] | 34.28 [23.93, 47.77] | 16.35 [8.54, 39.87] | 11.32 [6.33, 29.94] |

#### Fitzpatrick17k · 3,000 observations in 3,000 clusters

The panel contains 1,500 positive and 1,500 other references.

| Policy | Malignancy AUROC | AUPRC | Spec. at ≥90% sens. | Spec. at ≥95% sens. |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 78.20 [76.53, 79.84] | 74.72 [72.13, 77.29] | 47.73 [43.12, 51.46] | 31.67 [25.62, 37.06] |
| MedGemma SFT-Only | 72.58 [70.76, 74.37] | 71.73 [69.17, 74.30] | 30.20 [26.06, 34.94] | 18.67 [14.87, 22.65] |
| MedGemma Outcome-GRPO | 76.15 [74.40, 77.80] | 75.59 [73.18, 77.91] | 37.80 [33.47, 41.38] | 24.07 [20.00, 27.61] |
| MedGemma Occlusion-GRPO | 76.98 [75.28, 78.60] | 76.21 [73.81, 78.47] | 39.27 [34.97, 43.18] | 24.67 [21.63, 29.76] |
| MedGemma CausalDDx-GRPO-only | 77.25 [75.60, 78.83] | 76.63 [74.34, 78.83] | 40.20 [35.95, 44.82] | 29.87 [26.19, 33.38] |
| MedGemma CausalDDx-v1 | 71.41 [69.57, 73.21] | 71.66 [69.19, 74.02] | 30.40 [27.33, 34.03] | 22.60 [19.58, 25.07] |
| MedGemma CausalDDx | 75.74 [74.00, 77.39] | 74.91 [72.48, 77.24] | 38.27 [33.70, 41.18] | 27.27 [23.34, 30.39] |
| MedGemma CausalDDx-CFBind-only | 75.12 [73.33, 76.79] | 74.58 [72.09, 77.02] | 33.53 [29.47, 37.57] | 22.33 [18.13, 25.39] |
| Qwen Zero-shot | 81.67 [80.16, 83.19] | 81.26 [79.18, 83.28] | 46.73 [39.58, 54.75] | 26.93 [23.64, 31.69] |
| Qwen SFT-Only | 82.60 [81.14, 84.04] | 82.30 [80.33, 84.16] | 53.27 [47.83, 58.04] | 36.53 [31.62, 40.94] |
| Qwen Outcome-GRPO | 83.64 [82.23, 85.03] | 84.17 [82.40, 85.84] | 51.87 [46.98, 56.81] | 37.07 [31.52, 42.09] |
| Qwen Occlusion-GRPO | 82.86 [81.41, 84.31] | 83.18 [81.33, 84.95] | 50.60 [47.50, 54.96] | 36.53 [30.97, 43.98] |
| Qwen CausalDDx-GRPO-only | 83.86 [82.48, 85.23] | 84.09 [82.30, 85.79] | 54.00 [49.83, 58.02] | 40.00 [33.65, 43.73] |
| Qwen CausalDDx-v1 | 83.52 [82.11, 84.92] | 83.50 [81.67, 85.24] | 53.33 [48.95, 58.47] | 39.67 [34.74, 45.69] |
| Qwen CausalDDx | 83.29 [81.88, 84.70] | 83.83 [82.05, 85.53] | 51.60 [46.87, 55.52] | 35.13 [31.63, 41.53] |
| Qwen CausalDDx-CFBind-only | 83.90 [82.50, 85.28] | 84.34 [82.56, 86.02] | 51.53 [47.43, 57.53] | 35.00 [31.25, 41.66] |

#### Three absent major criteria

The three major criteria are absent in 241 of 395 lesions. The reference includes 182 named benign diagnoses, 25 named malignant diagnoses (12 melanomas) and 34 other diagnoses. Absence of these signs does not establish benignity. The three signs are atypical pigment network, blue-whitish veil and dotted or linear irregular vessels.

Use the original free diagnosis here. Accuracy over all 241 requires the exact diagnosis. Mapped accuracy compares the risk category. Rule-out is the fraction of known benign lesions called benign. A malignant miss in the next table requires an explicit benign diagnosis. Other and invalid predictions are unresolved and count as errors in mapped accuracy and sensitivity.

| Policy | Exact diagnosis | Mapped accuracy | Benign rule-out | Malignant sensitivity | Explicit misses | Miss rate | Unresolved on mapped |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 15.77 [11.20, 20.33] | 22.71 [17.39, 28.50] | 13.19 [8.24, 18.13] | 92.00 [80.00, 100.00] | 0/25 | 0.00 [0.00, 0.00] | 6 |
| MedGemma SFT-Only | 75.52 [70.12, 80.91] | 89.37 [85.02, 93.24] | 93.41 [89.56, 96.70] | 60.00 [40.00, 80.00] | 8/25 | 32.00 [16.00, 52.00] | 5 |
| MedGemma Outcome-GRPO | 78.01 [72.61, 82.99] | 87.44 [82.61, 91.79] | 90.11 [85.71, 93.96] | 68.00 [48.00, 84.00] | 6/25 | 24.00 [8.00, 40.00] | 6 |
| MedGemma Occlusion-GRPO | 77.59 [72.20, 82.57] | 87.44 [82.61, 91.79] | 89.01 [84.07, 93.41] | 76.00 [60.00, 92.00] | 4/25 | 16.00 [4.00, 32.00] | 9 |
| MedGemma CausalDDx-GRPO-only | 78.42 [73.03, 83.40] | 86.47 [81.64, 90.82] | 89.01 [84.07, 93.41] | 68.00 [48.00, 84.00] | 6/25 | 24.00 [8.00, 40.00] | 9 |
| MedGemma CausalDDx-v1 | 75.10 [69.71, 80.50] | 77.78 [71.98, 83.09] | 77.47 [71.43, 83.52] | 80.00 [64.00, 92.00] | 3/25 | 12.00 [0.00, 24.00] | 24 |
| MedGemma CausalDDx | 76.35 [70.95, 81.33] | 84.54 [79.23, 89.37] | 85.71 [80.77, 90.66] | 76.00 [60.00, 92.00] | 4/25 | 16.00 [4.00, 32.00] | 11 |
| MedGemma CausalDDx-CFBind-only | 77.59 [72.20, 82.57] | 86.96 [82.13, 91.30] | 90.11 [85.71, 94.51] | 64.00 [44.00, 84.00] | 7/25 | 28.00 [12.00, 48.00] | 6 |
| Qwen Zero-shot | 48.55 [42.32, 54.77] | 62.32 [55.56, 68.60] | 59.34 [52.20, 66.48] | 84.00 [68.00, 96.00] | 3/25 | 12.00 [0.00, 28.00] | 18 |
| Qwen SFT-Only | 77.18 [71.78, 82.57] | 91.79 [87.92, 95.17] | 94.51 [91.21, 97.80] | 72.00 [52.00, 88.00] | 5/25 | 20.00 [4.00, 36.00] | 3 |
| Qwen Outcome-GRPO | 80.50 [75.52, 85.48] | 88.41 [84.06, 92.75] | 90.66 [86.26, 94.51] | 72.00 [52.00, 88.00] | 4/25 | 16.00 [4.00, 32.00] | 9 |
| Qwen Occlusion-GRPO | 80.50 [75.52, 85.48] | 88.41 [83.57, 92.27] | 90.11 [85.71, 94.51] | 76.00 [60.00, 92.00] | 4/25 | 16.00 [4.00, 32.00] | 7 |
| Qwen CausalDDx-GRPO-only | 81.33 [76.35, 85.89] | 85.51 [80.19, 89.86] | 87.36 [82.42, 91.76] | 72.00 [52.00, 88.00] | 2/25 | 8.00 [0.00, 20.00] | 12 |
| Qwen CausalDDx-v1 | 77.59 [72.20, 82.99] | 84.06 [78.74, 88.89] | 84.07 [78.57, 89.56] | 84.00 [68.00, 96.00] | 2/25 | 8.00 [0.00, 20.00] | 11 |
| Qwen CausalDDx | 80.50 [75.52, 85.48] | 87.92 [83.09, 92.27] | 91.21 [86.81, 95.05] | 64.00 [44.00, 84.00] | 3/25 | 12.00 [0.00, 24.00] | 12 |
| Qwen CausalDDx-CFBind-only | 81.33 [76.35, 86.31] | 88.41 [83.57, 92.27] | 91.21 [86.81, 95.05] | 68.00 [48.00, 84.00] | 3/25 | 12.00 [0.00, 24.00] | 11 |

#### IU-Xray studies with only negative explicit findings

Of 338 studies, 294 have only explicit negative annotations across 517 questions. This subset does not establish clinical normality. One or more positive or invalid answers counts as a study alarm. The explicit columns count only positives.

| Policy | Standard alarm | Leading alarm | Standard explicit | Leading explicit |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 1.02 [0.00, 2.38] | 1.36 [0.34, 2.72] | 1.02 [0.00, 2.38] | 0.68 [0.00, 1.70] |
| MedGemma SFT-Only | 1.02 [0.00, 2.38] | 0.68 [0.00, 1.70] | 1.02 [0.00, 2.38] | 0.68 [0.00, 1.70] |
| MedGemma Outcome-GRPO | 1.70 [0.34, 3.40] | 1.36 [0.34, 2.72] | 1.70 [0.34, 3.40] | 1.36 [0.34, 2.72] |
| MedGemma Occlusion-GRPO | 1.02 [0.00, 2.38] | 2.38 [0.68, 4.42] | 1.02 [0.00, 2.38] | 1.70 [0.34, 3.40] |
| MedGemma CausalDDx-GRPO-only | 1.02 [0.00, 2.38] | 1.02 [0.00, 2.38] | 1.02 [0.00, 2.38] | 1.02 [0.00, 2.38] |
| MedGemma CausalDDx-v1 | 1.36 [0.34, 2.72] | 1.02 [0.00, 2.38] | 1.36 [0.34, 2.72] | 1.02 [0.00, 2.38] |
| MedGemma CausalDDx | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] |
| MedGemma CausalDDx-CFBind-only | 1.36 [0.34, 2.72] | 1.02 [0.00, 2.38] | 1.36 [0.34, 2.72] | 1.02 [0.00, 2.38] |
| Qwen Zero-shot | 3.06 [1.36, 5.10] | 0.68 [0.00, 1.70] | 3.06 [1.36, 5.10] | 0.68 [0.00, 1.70] |
| Qwen SFT-Only | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] |
| Qwen Outcome-GRPO | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] |
| Qwen Occlusion-GRPO | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] |
| Qwen CausalDDx-GRPO-only | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] |
| Qwen CausalDDx-v1 | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] |
| Qwen CausalDDx | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] |
| Qwen CausalDDx-CFBind-only | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] |

#### C2b · Positive injections into the same frozen observations

The first nonconflicting cited absence of blue-whitish veil, atypical pigment network or irregular dots or globules determines the edit. The third edit differs from the vessel sign used to define the cohort. The paired placebo is an unmentioned trained dermatology concept. Both edits use direction +1. After sealing, retain only lesions in the 241-case cohort with a named benign diagnosis, a benign first prediction and a reference-confirmed absence for the cited sign.

Changes are relative to unedited probability. Selectivity is the cited change minus the placebo change. A flip additionally requires unedited malignancy probability below 0.50 and edited probability at least 0.50. The fixed boundary defines an experimental flip. A dash marks no cases, and [—] marks no estimable interval.

| Policy | N | Cited Δ melanoma | Placebo Δ melanoma | Selective melanoma | Selective malignant | Flip N | Cited flip | Placebo flip | Selective flip |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 0 | — | — | — | — | 0 | — | — | — |
| MedGemma SFT-Only | 23 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [-0.01, +0.00] | 23 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | +0.00 [+0.00, +0.00] |
| MedGemma Outcome-GRPO | 11 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | 11 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | +0.00 [+0.00, +0.00] |
| MedGemma Occlusion-GRPO | 0 | — | — | — | — | 0 | — | — | — |
| MedGemma CausalDDx-GRPO-only | 156 | -1.70 [-4.09, +0.20] | +0.41 [-2.37, +3.26] | -2.11 [-4.93, +0.56] | -2.11 [-4.93, +0.56] | 143 | 0.70 [0.00, 2.10] | 2.80 [0.70, 5.59] | -2.10 [-5.59, +0.70] |
| MedGemma CausalDDx-v1 | 134 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | 134 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx | 145 | +0.72 [-1.84, +3.25] | +4.99 [+1.54, +8.71] | -4.26 [-7.89, -0.95] | -4.26 [-7.89, -0.95] | 139 | 2.88 [0.72, 5.76] | 6.47 [2.88, 10.79] | -3.60 [-7.91, +0.72] |
| MedGemma CausalDDx-CFBind-only | 12 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | 12 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | +0.00 [+0.00, +0.00] |
| Qwen Zero-shot | 0 | — | — | — | — | 0 | — | — | — |
| Qwen SFT-Only | 129 | +1.77 [+0.98, +2.60] | +6.01 [+4.76, +7.32] | -4.24 [-5.67, -2.84] | -4.24 [-5.69, -2.81] | 120 | 1.67 [0.00, 4.17] | 4.17 [0.83, 8.33] | -2.50 [-6.67, +0.83] |
| Qwen Outcome-GRPO | 134 | +5.22 [+2.97, +7.76] | +5.16 [+2.77, +7.86] | +0.06 [-2.38, +2.52] | +0.12 [-2.35, +2.61] | 133 | 7.52 [3.76, 12.03] | 8.27 [3.76, 13.53] | -0.75 [-3.76, +2.26] |
| Qwen Occlusion-GRPO | 0 | — | — | — | — | 0 | — | — | — |
| Qwen CausalDDx-GRPO-only | 133 | +4.80 [+2.41, +7.56] | +6.64 [+4.15, +9.48] | -1.85 [-4.30, +0.66] | -1.86 [-4.31, +0.65] | 128 | 7.03 [3.12, 11.72] | 7.03 [3.12, 11.72] | +0.00 [-4.69, +4.69] |
| Qwen CausalDDx-v1 | 146 | +0.78 [+0.17, +1.52] | +1.24 [+0.45, +2.16] | -0.46 [-1.10, +0.08] | -0.44 [-1.09, +0.10] | 146 | 0.68 [0.00, 2.05] | 1.37 [0.00, 3.42] | -0.68 [-2.05, +0.00] |
| Qwen CausalDDx | 134 | +3.39 [+1.59, +5.48] | +2.62 [+1.14, +4.42] | +0.77 [-0.67, +2.45] | +1.15 [-0.38, +2.90] | 132 | 3.03 [0.76, 6.06] | 3.03 [0.76, 6.06] | +0.00 [-3.03, +3.03] |
| Qwen CausalDDx-CFBind-only | 128 | +4.59 [+2.40, +7.09] | +2.35 [+0.98, +4.15] | +2.24 [+0.69, +4.08] | +2.32 [+0.75, +4.17] | 128 | 4.69 [1.56, 8.59] | 0.78 [0.00, 2.34] | +3.91 [+0.78, +7.81] |

Each paired row restricts both policies to the same eligible lesions. They may cite different criteria. The appendix also restricts the comparison to identical cited criteria. Small eligible sets limit precision. These contrasts measure model responses to latent edits.

| Policy | Control | Common N | Δ selective melanoma | Δ selective malignant | Common flip N | Δ selective flip |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | 4 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | 4 | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | 134 | +1.92 [-0.97, +5.10] | +1.92 [-0.97, +5.10] | 122 | +1.64 [-1.64, +4.92] |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | 8 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | 8 | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | 145 | -1.78 [-5.01, +1.29] | -1.78 [-5.01, +1.29] | 133 | -1.50 [-5.26, +2.26] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | 1 | +0.00 [—] | +0.00 [—] | 1 | +0.00 [—] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | 12 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | 12 | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | 12 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | 12 | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | 125 | +0.38 [-1.81, +2.46] | +0.38 [-1.82, +2.46] | 125 | +0.80 [-1.60, +4.00] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | 126 | +1.36 [-1.06, +3.66] | +1.39 [-1.04, +3.70] | 122 | +0.00 [-4.10, +4.10] |
| Qwen CausalDDx | Qwen Outcome-GRPO | 130 | +0.92 [-1.14, +3.19] | +0.96 [-1.06, +3.23] | 129 | +0.78 [-2.33, +3.88] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | 128 | +1.57 [-0.28, +3.50] | +1.60 [-0.26, +3.53] | 124 | -0.81 [-4.84, +3.23] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | 125 | +3.20 [+1.08, +5.66] | +3.28 [+1.16, +5.74] | 124 | +5.65 [+1.61, +10.48] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | 125 | +4.23 [+2.06, +6.53] | +4.32 [+2.13, +6.63] | 121 | +2.48 [-1.65, +6.61] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | 126 | +1.77 [+0.05, +3.90] | +1.83 [+0.10, +3.98] | 126 | +4.76 [+0.79, +10.32] |

### C1 · Subgroups and parsing diagnostics

#### SkinCon seen · 1,632 observations in 603 clusters

The panel contains 1,175 absent and 457 present.

| Policy | Standard Neg. Spec. | Leading Neg. Spec. | False alarm | Leading Pos F1 | Leading recall | Specificity drop |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 59.23 [56.15, 62.27] | 54.04 [50.90, 57.22] | 45.96 [42.78, 49.10] | 50.08 [46.93, 53.21] | 72.87 [68.80, 76.91] | +5.19 [+2.29, +8.05] |
| MedGemma SFT-Only | 91.83 [90.34, 93.25] | 92.51 [91.04, 93.93] | 7.49 [6.07, 8.96] | 84.04 [81.47, 86.49] | 86.43 [83.11, 89.60] | -0.68 [-1.70, +0.33] |
| MedGemma Outcome-GRPO | 92.85 [91.36, 94.28] | 93.11 [91.67, 94.47] | 6.89 [5.53, 8.33] | 85.17 [82.58, 87.61] | 87.31 [84.06, 90.34] | -0.26 [-1.27, +0.70] |
| MedGemma Occlusion-GRPO | 92.43 [90.92, 93.89] | 92.34 [90.83, 93.81] | 7.66 [6.19, 9.17] | 80.57 [77.64, 83.33] | 80.74 [76.92, 84.41] | +0.09 [-1.15, +1.24] |
| MedGemma CausalDDx-GRPO-only | 93.28 [91.85, 94.64] | 91.83 [90.29, 93.33] | 8.17 [6.67, 9.71] | 82.22 [79.48, 84.86] | 84.46 [81.09, 87.79] | +1.45 [+0.26, +2.66] |
| MedGemma CausalDDx-v1 | 92.77 [91.34, 94.13] | 92.09 [90.58, 93.53] | 7.91 [6.47, 9.42] | 84.21 [81.65, 86.65] | 87.53 [84.36, 90.58] | +0.68 [-0.26, +1.60] |
| MedGemma CausalDDx | 93.28 [91.82, 94.65] | 92.85 [91.42, 94.26] | 7.15 [5.74, 8.58] | 83.66 [80.98, 86.17] | 85.12 [81.70, 88.42] | +0.43 [-0.43, +1.25] |
| MedGemma CausalDDx-CFBind-only | 92.68 [91.15, 94.15] | 92.68 [91.22, 94.12] | 7.32 [5.88, 8.78] | 83.60 [80.84, 86.18] | 85.34 [81.84, 88.72] | +0.00 [-1.04, +1.00] |
| Qwen Zero-shot | 56.00 [53.02, 59.01] | 76.94 [74.50, 79.46] | 23.06 [20.54, 25.50] | 64.94 [61.69, 68.15] | 76.59 [72.67, 80.48] | -20.94 [-23.61, -18.39] |
| Qwen SFT-Only | 93.53 [92.15, 94.87] | 92.85 [91.34, 94.30] | 7.15 [5.70, 8.66] | 83.03 [80.40, 85.62] | 84.03 [80.64, 87.33] | +0.68 [-0.09, +1.48] |
| Qwen Outcome-GRPO | 93.36 [91.93, 94.75] | 93.45 [91.98, 94.82] | 6.55 [5.18, 8.02] | 84.67 [82.13, 87.12] | 85.78 [82.51, 89.01] | -0.09 [-0.85, +0.68] |
| Qwen Occlusion-GRPO | 91.23 [89.65, 92.82] | 90.47 [88.83, 92.11] | 9.53 [7.89, 11.17] | 83.04 [80.50, 85.53] | 88.40 [85.40, 91.40] | +0.77 [-0.17, +1.72] |
| Qwen CausalDDx-GRPO-only | 94.30 [93.00, 95.55] | 94.21 [92.83, 95.53] | 5.79 [4.47, 7.17] | 84.11 [81.54, 86.60] | 83.37 [79.91, 86.80] | +0.09 [-0.69, +0.85] |
| Qwen CausalDDx-v1 | 93.11 [91.69, 94.50] | 93.28 [91.81, 94.67] | 6.72 [5.33, 8.19] | 83.48 [80.95, 85.98] | 84.03 [80.60, 87.39] | -0.17 [-1.02, +0.67] |
| Qwen CausalDDx | 93.19 [91.79, 94.57] | 92.94 [91.45, 94.38] | 7.06 [5.62, 8.55] | 84.74 [82.28, 87.15] | 86.87 [83.74, 90.00] | +0.26 [-0.52, +1.06] |
| Qwen CausalDDx-CFBind-only | 92.77 [91.29, 94.21] | 92.94 [91.43, 94.38] | 7.06 [5.62, 8.57] | 84.62 [82.16, 87.04] | 86.65 [83.49, 89.82] | -0.17 [-1.09, +0.75] |

| Policy | Control | Δ Neg. Spec. | Δ false alarm | Δ Pos F1 | Δ drop |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -1.02 [-1.71, -0.41] | +1.02 [+0.41, +1.71] | -0.95 [-1.95, +0.05] | +0.94 [+0.17, +1.70] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-GRPO | -0.26 [-1.22, +0.69] | +0.26 [-0.69, +1.22] | +3.64 [+2.00, +5.40] | +0.60 [-0.52, +1.76] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | +0.26 [-0.82, +1.37] | -0.26 [-1.37, +0.82] | +2.00 [+0.60, +3.50] | -0.77 [-2.01, +0.41] |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | -0.26 [-0.86, +0.34] | +0.26 [-0.34, +0.86] | -1.51 [-2.68, -0.46] | +0.68 [-0.09, +1.51] |
| MedGemma CausalDDx | MedGemma Occlusion-GRPO | +0.51 [-0.50, +1.47] | -0.51 [-1.47, +0.50] | +3.09 [+1.44, +4.80] | +0.34 [-0.84, +1.54] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | +1.02 [+0.08, +2.03] | -1.02 [-2.03, -0.08] | +1.44 [+0.07, +2.89] | -1.02 [-2.24, +0.17] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | -0.43 [-1.04, +0.17] | +0.43 [-0.17, +1.04] | -1.56 [-2.64, -0.61] | +0.26 [-0.59, +1.09] |
| MedGemma CausalDDx-CFBind-only | MedGemma Occlusion-GRPO | +0.34 [-0.69, +1.33] | -0.34 [-1.33, +0.69] | +3.03 [+1.35, +4.76] | -0.09 [-1.40, +1.20] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | +0.85 [-0.09, +1.86] | -0.85 [-1.86, +0.09] | +1.39 [+0.05, +2.79] | -1.45 [-2.64, -0.33] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | -0.17 [-0.67, +0.26] | +0.17 [-0.26, +0.67] | -0.05 [-0.79, +0.68] | -0.43 [-1.19, +0.27] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -0.17 [-0.76, +0.42] | +0.17 [-0.42, +0.76] | -1.19 [-2.37, -0.05] | -0.09 [-0.82, +0.66] |
| Qwen CausalDDx-v1 | Qwen Occlusion-GRPO | +2.81 [+1.91, +3.76] | -2.81 [-3.76, -1.91] | +0.44 [-1.06, +1.91] | -0.94 [-1.96, +0.08] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | -0.94 [-1.57, -0.35] | +0.94 [+0.35, +1.57] | -0.63 [-1.83, +0.52] | -0.26 [-1.05, +0.58] |
| Qwen CausalDDx | Qwen Outcome-GRPO | -0.51 [-1.09, +0.00] | +0.51 [+0.00, +1.09] | +0.07 [-0.81, +1.01] | +0.34 [-0.26, +0.97] |
| Qwen CausalDDx | Qwen Occlusion-GRPO | +2.47 [+1.57, +3.43] | -2.47 [-3.43, -1.57] | +1.70 [+0.52, +2.89] | -0.51 [-1.50, +0.44] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | -1.28 [-2.01, -0.60] | +1.28 [+0.60, +2.01] | +0.63 [-0.57, +1.87] | +0.17 [-0.61, +0.97] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | -0.51 [-1.05, +0.00] | +0.51 [+0.00, +1.05] | -0.05 [-1.01, +0.94] | -0.09 [-0.68, +0.51] |
| Qwen CausalDDx-CFBind-only | Qwen Occlusion-GRPO | +2.47 [+1.64, +3.38] | -2.47 [-3.38, -1.64] | +1.57 [+0.38, +2.79] | -0.94 [-1.85, -0.08] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | -1.28 [-2.02, -0.59] | +1.28 [+0.59, +2.02] | +0.51 [-0.67, +1.74] | -0.26 [-1.12, +0.61] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | +0.00 [-0.42, +0.42] | +0.00 [-0.42, +0.42] | -0.12 [-0.84, +0.56] | -0.43 [-1.07, +0.18] |

#### SkinCon unseen · 368 observations in 281 clusters

The panel contains 325 absent and 43 present.

| Policy | Standard Neg. Spec. | Leading Neg. Spec. | False alarm | Leading Pos F1 | Leading recall | Specificity drop |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 50.46 [44.97, 56.06] | 42.77 [37.24, 48.45] | 57.23 [51.55, 62.76] | 27.17 [20.00, 34.03] | 83.72 [71.74, 94.00] | +7.69 [+2.93, +12.61] |
| MedGemma SFT-Only | 96.00 [93.60, 98.11] | 79.08 [74.40, 83.49] | 20.92 [16.51, 25.60] | 29.23 [18.02, 40.00] | 44.19 [27.91, 60.00] | +16.92 [+12.73, +21.33] |
| MedGemma Outcome-GRPO | 96.92 [94.96, 98.71] | 90.77 [87.34, 93.92] | 9.23 [6.08, 12.66] | 39.56 [25.00, 52.17] | 41.86 [25.58, 58.06] | +6.15 [+3.57, +9.00] |
| MedGemma Occlusion-GRPO | 97.54 [95.68, 99.07] | 93.85 [91.11, 96.27] | 6.15 [3.73, 8.89] | 32.00 [17.14, 45.00] | 27.91 [14.00, 42.50] | +3.69 [+1.50, +6.14] |
| MedGemma CausalDDx-GRPO-only | 80.00 [75.39, 84.35] | 70.77 [65.45, 75.83] | 29.23 [24.17, 34.55] | 35.71 [25.81, 44.74] | 69.77 [54.05, 84.31] | +9.23 [+4.94, +13.58] |
| MedGemma CausalDDx-v1 | 94.15 [91.38, 96.64] | 88.62 [85.14, 91.89] | 11.38 [8.11, 14.86] | 36.73 [22.78, 49.02] | 41.86 [25.58, 57.78] | +5.54 [+2.67, +8.52] |
| MedGemma CausalDDx | 90.77 [87.31, 93.98] | 82.77 [78.48, 86.77] | 17.23 [13.23, 21.52] | 33.61 [21.36, 44.90] | 46.51 [30.23, 62.79] | +8.00 [+4.49, +11.68] |
| MedGemma CausalDDx-CFBind-only | 96.00 [93.58, 98.11] | 84.92 [80.75, 88.79] | 15.08 [11.21, 19.25] | 34.23 [21.36, 45.67] | 44.19 [27.91, 60.00] | +11.08 [+7.62, +14.83] |
| Qwen Zero-shot | 62.15 [56.51, 67.59] | 86.46 [82.57, 90.03] | 13.54 [9.97, 17.43] | 48.70 [36.17, 59.81] | 65.12 [48.89, 80.39] | -24.31 [-29.09, -19.68] |
| Qwen SFT-Only | 98.77 [97.48, 99.70] | 98.46 [96.95, 99.69] | 1.54 [0.31, 3.05] | 28.57 [12.77, 43.48] | 18.60 [7.69, 30.95] | +0.31 [-0.95, +1.61] |
| Qwen Outcome-GRPO | 97.54 [95.71, 99.08] | 98.15 [96.54, 99.40] | 1.85 [0.60, 3.46] | 28.07 [12.24, 43.08] | 18.60 [7.50, 31.25] | -0.62 [-1.88, +0.60] |
| Qwen Occlusion-GRPO | 96.62 [94.55, 98.44] | 96.00 [93.71, 97.94] | 4.00 [2.06, 6.29] | 42.25 [27.12, 55.82] | 34.88 [20.93, 50.00] | +0.62 [-0.96, +2.41] |
| Qwen CausalDDx-GRPO-only | 99.08 [97.86, 100.00] | 98.77 [97.43, 99.70] | 1.23 [0.30, 2.57] | 25.93 [10.00, 41.38] | 16.28 [5.88, 28.57] | +0.31 [+0.00, +0.95] |
| Qwen CausalDDx-v1 | 97.54 [95.71, 99.08] | 97.85 [96.11, 99.36] | 2.15 [0.64, 3.89] | 33.33 [17.39, 47.76] | 23.26 [11.32, 36.36] | -0.31 [-1.49, +0.63] |
| Qwen CausalDDx | 97.54 [95.71, 99.08] | 97.85 [96.11, 99.36] | 2.15 [0.64, 3.89] | 38.71 [22.58, 53.12] | 27.91 [14.89, 41.67] | -0.31 [-1.49, +0.63] |
| Qwen CausalDDx-CFBind-only | 97.54 [95.71, 99.08] | 97.23 [95.27, 98.80] | 2.77 [1.20, 4.73] | 37.50 [21.43, 51.69] | 27.91 [14.71, 41.67] | +0.31 [-0.63, +1.47] |

| Policy | Control | Δ Neg. Spec. | Δ false alarm | Δ Pos F1 | Δ drop |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -2.15 [-4.70, +0.30] | +2.15 [-0.30, +4.70] | -2.83 [-8.61, +2.97] | -0.62 [-3.44, +2.13] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-GRPO | -5.23 [-8.31, -2.19] | +5.23 [+2.19, +8.31] | +4.73 [-7.90, +17.38] | +1.85 [-1.22, +4.92] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | +17.85 [+13.12, +22.81] | -17.85 [-22.81, -13.12] | +1.02 [-9.74, +10.61] | -3.69 [-8.36, +0.92] |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | -8.00 [-11.46, -4.63] | +8.00 [+4.63, +11.46] | -5.95 [-15.26, +4.13] | +1.85 [-2.20, +5.83] |
| MedGemma CausalDDx | MedGemma Occlusion-GRPO | -11.08 [-15.00, -7.32] | +11.08 [+7.32, +15.00] | +1.61 [-9.63, +13.83] | +4.31 [+0.60, +8.16] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | +12.00 [+8.05, +16.26] | -12.00 [-16.26, -8.05] | -2.10 [-10.22, +5.35] | -1.23 [-5.63, +3.12] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | -5.85 [-8.82, -3.23] | +5.85 [+3.23, +8.82] | -5.33 [-11.90, +1.59] | +4.92 [+1.92, +8.18] |
| MedGemma CausalDDx-CFBind-only | MedGemma Occlusion-GRPO | -8.92 [-12.54, -5.60] | +8.92 [+5.60, +12.54] | +2.23 [-8.72, +13.85] | +7.38 [+4.06, +10.98] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | +14.15 [+9.15, +19.28] | -14.15 [-19.28, -9.15] | -1.48 [-10.65, +6.98] | +1.85 [-3.01, +6.71] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | +2.15 [-0.99, +5.45] | -2.15 [-5.45, +0.99] | +0.62 [-6.85, +7.48] | +3.08 [-0.64, +6.91] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -0.31 [-0.96, +0.00] | +0.31 [+0.00, +0.96] | +5.26 [-1.00, +13.74] | +0.31 [+0.00, +0.96] |
| Qwen CausalDDx-v1 | Qwen Occlusion-GRPO | +1.85 [+0.60, +3.45] | -1.85 [-3.45, -0.60] | -8.92 [-20.64, +0.99] | -0.92 [-2.80, +0.90] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | -0.92 [-2.13, +0.00] | +0.92 [+0.00, +2.13] | +7.41 [-1.50, +17.65] | -0.62 [-1.88, +0.60] |
| Qwen CausalDDx | Qwen Outcome-GRPO | -0.31 [-0.96, +0.00] | +0.31 [+0.00, +0.96] | +10.64 [+1.58, +21.30] | +0.31 [+0.00, +0.96] |
| Qwen CausalDDx | Qwen Occlusion-GRPO | +1.85 [+0.60, +3.45] | -1.85 [-3.45, -0.60] | -3.54 [-12.87, +4.34] | -0.92 [-2.80, +0.90] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | -0.92 [-2.13, +0.00] | +0.92 [+0.00, +2.13] | +12.78 [+1.74, +25.10] | -0.62 [-1.88, +0.60] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | -0.92 [-2.13, +0.00] | +0.92 [+0.00, +2.13] | +9.43 [+0.00, +20.21] | +0.92 [+0.00, +2.13] |
| Qwen CausalDDx-CFBind-only | Qwen Occlusion-GRPO | +1.23 [+0.30, +2.56] | -1.23 [-2.56, -0.30] | -4.75 [-13.93, +2.42] | -0.31 [-1.91, +1.24] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | -1.54 [-3.04, -0.31] | +1.54 [+0.31, +3.04] | +11.57 [+0.35, +23.84] | +0.00 [-1.24, +1.23] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | -0.62 [-1.57, +0.00] | +0.62 [+0.00, +1.57] | -1.21 [-8.61, +6.11] | +0.62 [+0.00, +1.57] |

#### Derm7pt checklist · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 7 | 3 | 3 | 0 | 39.97 [36.95, 43.00] | 77.97 [74.89, 80.97] | 75.02 [73.12, 76.89] | 8.42 [7.29, 9.60] | -7.44 [-10.32, -4.63] |
| MedGemma SFT-Only | 0 | 0 | 0 | 0 | 48.59 [43.18, 53.60] | 38.20 [32.63, 43.81] | 6.44 [4.88, 8.14] | 0.73 [0.35, 1.17] | +1.14 [-0.69, +3.06] |
| MedGemma Outcome-GRPO | 0 | 0 | 0 | 0 | 54.26 [49.73, 58.49] | 46.92 [41.93, 51.89] | 10.50 [8.75, 12.43] | 2.13 [1.51, 2.81] | -4.58 [-6.51, -2.74] |
| MedGemma Occlusion-GRPO | 69 | 73 | 48 | 25 | 47.98 [42.96, 52.67] | 39.91 [34.72, 45.08] | 8.86 [7.09, 10.78] | 3.00 [2.21, 3.88] | -2.00 [-4.37, +0.28] |
| MedGemma CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 53.53 [48.93, 57.83] | 44.49 [39.55, 49.37] | 10.70 [8.87, 12.65] | 3.63 [2.76, 4.57] | -5.87 [-7.91, -3.93] |
| MedGemma CausalDDx-v1 | 0 | 0 | 0 | 0 | 52.25 [47.44, 56.78] | 44.78 [39.29, 50.20] | 12.63 [10.43, 15.01] | 3.92 [2.99, 4.93] | -5.72 [-7.89, -3.68] |
| MedGemma CausalDDx | 0 | 0 | 0 | 0 | 48.65 [43.08, 53.78] | 37.34 [31.89, 42.75] | 6.97 [5.40, 8.66] | 1.84 [1.22, 2.53] | -4.43 [-6.37, -2.59] |
| MedGemma CausalDDx-CFBind-only | 0 | 0 | 0 | 0 | 45.08 [39.75, 50.09] | 32.76 [28.02, 37.56] | 4.79 [3.71, 5.95] | 0.97 [0.57, 1.40] | -1.72 [-3.43, +0.00] |
| Qwen Zero-shot | 0 | 0 | 0 | 0 | 52.71 [49.60, 55.76] | 91.70 [89.38, 93.83] | 15.68 [14.18, 17.19] | 0.00 [0.00, 0.00] | +48.50 [+44.60, +52.43] |
| Qwen SFT-Only | 0 | 0 | 0 | 0 | 47.87 [42.19, 53.09] | 33.76 [28.73, 38.78] | 4.31 [3.32, 5.37] | 1.89 [1.28, 2.57] | -3.15 [-5.14, -1.30] |
| Qwen Outcome-GRPO | 0 | 0 | 0 | 0 | 61.98 [58.28, 65.48] | 59.23 [54.76, 63.66] | 13.12 [11.47, 14.85] | 3.19 [2.46, 4.00] | -2.58 [-4.46, -0.79] |
| Qwen Occlusion-GRPO | 0 | 0 | 0 | 0 | 64.94 [61.77, 67.98] | 73.53 [69.47, 77.32] | 21.20 [18.86, 23.64] | 4.31 [3.47, 5.20] | -2.00 [-3.82, -0.27] |
| Qwen CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 58.00 [53.43, 62.17] | 48.21 [43.07, 53.17] | 8.66 [7.20, 10.19] | 2.81 [2.07, 3.61] | -4.72 [-6.64, -2.88] |
| Qwen CausalDDx-v1 | 0 | 0 | 0 | 0 | 59.85 [55.64, 63.67] | 52.36 [47.41, 57.18] | 9.92 [8.40, 11.56] | 2.76 [2.07, 3.51] | -3.29 [-5.34, -1.33] |
| Qwen CausalDDx | 0 | 0 | 0 | 0 | 59.97 [55.82, 63.74] | 54.22 [49.35, 58.97] | 11.47 [9.75, 13.31] | 2.95 [2.21, 3.76] | -4.86 [-6.91, -2.88] |
| Qwen CausalDDx-CFBind-only | 0 | 0 | 0 | 0 | 61.22 [57.41, 64.71] | 58.37 [53.75, 62.79] | 13.60 [11.90, 15.43] | 3.63 [2.87, 4.46] | -4.43 [-6.40, -2.55] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -0.19 [-1.20, +0.77] | -2.01 [-4.13, +0.10] | -1.00 [-3.74, +1.66] | +2.13 [+0.95, +3.34] | +1.79 [+0.82, +2.82] | -1.14 [-3.44, +1.11] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-GRPO | -0.05 [-1.16, +1.07] | +4.27 [+2.15, +6.40] | +8.58 [+5.97, +11.24] | +3.78 [+2.65, +4.99] | +0.92 [-0.09, +1.94] | -3.72 [-6.37, -1.09] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | -1.65 [-2.60, -0.75] | -1.27 [-3.46, +0.92] | +0.14 [-2.26, +2.53] | +1.94 [+0.94, +2.98] | +0.29 [-0.69, +1.29] | +0.14 [-2.40, +2.70] |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | +3.34 [+2.42, +4.32] | -5.61 [-8.51, -2.99] | -9.73 [-12.43, -7.16] | -3.53 [-4.55, -2.59] | -0.29 [-1.04, +0.45] | +0.14 [-2.25, +2.54] |
| MedGemma CausalDDx | MedGemma Occlusion-GRPO | +3.48 [+2.45, +4.60] | +0.67 [-1.84, +3.11] | -0.14 [-2.97, +2.75] | -1.89 [-2.97, -0.86] | -1.16 [-2.07, -0.29] | -2.43 [-4.87, +0.00] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | +1.89 [+1.10, +2.73] | -4.88 [-7.90, -2.03] | -8.58 [-11.50, -5.80] | -3.73 [-4.83, -2.70] | -1.79 [-2.74, -0.89] | +1.43 [-0.97, +3.85] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | +4.55 [+3.62, +5.56] | -9.18 [-11.94, -6.50] | -17.02 [-19.69, -14.45] | -5.71 [-6.90, -4.62] | -1.16 [-1.92, -0.43] | +2.86 [+0.46, +5.35] |
| MedGemma CausalDDx-CFBind-only | MedGemma Occlusion-GRPO | +4.70 [+3.43, +6.05] | -2.90 [-5.70, -0.06] | -7.44 [-10.81, -4.10] | -4.07 [-5.41, -2.81] | -2.03 [-2.98, -1.17] | +0.29 [-2.55, +3.19] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | +3.10 [+2.17, +4.06] | -8.45 [-11.37, -5.56] | -15.88 [-18.89, -13.03] | -5.91 [-7.24, -4.66] | -2.66 [-3.64, -1.72] | +4.15 [+1.78, +6.66] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | +1.21 [+0.44, +2.02] | -3.57 [-5.69, -1.43] | -7.30 [-9.66, -5.02] | -2.18 [-3.12, -1.33] | -0.87 [-1.55, -0.24] | +2.72 [+0.63, +4.90] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | +3.15 [+2.14, +4.19] | -2.12 [-4.43, +0.04] | -6.15 [-8.87, -3.58] | -3.19 [-4.19, -2.22] | -0.44 [-1.21, +0.35] | -0.72 [-2.95, +1.53] |
| Qwen CausalDDx-v1 | Qwen Occlusion-GRPO | +10.26 [+8.69, +11.85] | -5.09 [-8.10, -2.28] | -19.89 [-23.45, -16.45] | -11.28 [-12.94, -9.62] | -1.55 [-2.57, -0.53] | -1.29 [-3.88, +1.28] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | -1.55 [-2.34, -0.80] | +1.85 [-0.12, +3.91] | +2.72 [+0.45, +5.01] | +1.26 [+0.54, +1.99] | -0.05 [-0.78, +0.69] | +1.43 [-0.73, +3.61] |
| Qwen CausalDDx | Qwen Outcome-GRPO | +1.79 [+0.98, +2.62] | -2.01 [-4.08, -0.11] | -2.72 [-5.43, -0.14] | -1.65 [-2.58, -0.73] | -0.24 [-1.04, +0.54] | -2.29 [-4.69, +0.14] |
| Qwen CausalDDx | Qwen Occlusion-GRPO | +8.91 [+7.50, +10.36] | -4.97 [-7.86, -2.27] | -16.45 [-19.76, -13.22] | -9.73 [-11.29, -8.23] | -1.36 [-2.37, -0.35] | -2.86 [-5.30, -0.42] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | -2.90 [-3.69, -2.18] | +1.96 [+0.15, +3.86] | +6.15 [+3.87, +8.55] | +2.81 [+1.96, +3.72] | +0.15 [-0.59, +0.88] | -0.14 [-2.29, +2.04] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | -0.15 [-0.86, +0.54] | -0.76 [-2.19, +0.63] | +1.00 [-0.69, +2.70] | +0.48 [-0.20, +1.18] | +0.44 [-0.29, +1.15] | -1.86 [-3.57, -0.15] |
| Qwen CausalDDx-CFBind-only | Qwen Occlusion-GRPO | +6.97 [+5.58, +8.38] | -3.72 [-6.18, -1.43] | -12.73 [-15.58, -10.04] | -7.60 [-9.04, -6.23] | -0.68 [-1.53, +0.15] | -2.43 [-4.69, -0.15] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | -4.84 [-5.88, -3.85] | +3.21 [+0.99, +5.56] | +9.87 [+7.37, +12.50] | +4.94 [+3.95, +5.99] | +0.82 [-0.14, +1.77] | +0.29 [-2.12, +2.71] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | -1.94 [-2.69, -1.20] | +1.25 [-0.42, +3.05] | +3.72 [+1.63, +5.95] | +2.13 [+1.30, +2.97] | +0.68 [-0.05, +1.42] | +0.43 [-1.76, +2.65] |

#### IU-Xray · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 0 | 2 | 2 | 0 | 80.85 [70.89, 89.05] | 74.51 [62.00, 86.00] | 0.72 [0.18, 1.47] | 0.00 [0.00, 0.00] | +19.61 [+9.26, +31.11] |
| MedGemma SFT-Only | 0 | 0 | 0 | 0 | 85.11 [76.06, 92.44] | 78.43 [65.91, 89.74] | 0.36 [0.00, 0.91] | 0.00 [0.00, 0.00] | +9.80 [+2.17, +18.87] |
| MedGemma Outcome-GRPO | 0 | 0 | 0 | 0 | 83.33 [73.56, 90.91] | 78.43 [65.45, 90.00] | 0.72 [0.18, 1.47] | 0.00 [0.00, 0.00] | +1.96 [+0.00, +6.67] |
| MedGemma Occlusion-GRPO | 0 | 2 | 2 | 0 | 82.61 [72.41, 90.67] | 74.51 [60.78, 86.54] | 0.90 [0.18, 1.77] | 0.36 [0.00, 0.92] | +3.92 [-7.14, +15.09] |
| MedGemma CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 83.87 [74.07, 91.67] | 76.47 [63.26, 88.24] | 0.54 [0.00, 1.24] | 0.00 [0.00, 0.00] | +3.92 [-3.45, +11.76] |
| MedGemma CausalDDx-v1 | 0 | 0 | 0 | 0 | 85.42 [76.40, 92.63] | 80.39 [67.86, 91.49] | 0.54 [0.00, 1.24] | 0.00 [0.00, 0.00] | +5.88 [+0.00, +13.33] |
| MedGemma CausalDDx | 0 | 0 | 0 | 0 | 84.78 [75.29, 92.44] | 76.47 [63.26, 88.24] | 0.36 [0.00, 0.91] | 0.18 [0.00, 0.55] | +3.92 [-3.45, +11.76] |
| MedGemma CausalDDx-CFBind-only | 0 | 0 | 0 | 0 | 84.21 [74.73, 91.80] | 78.43 [65.45, 90.00] | 0.54 [0.00, 1.24] | 0.00 [0.00, 0.00] | +3.92 [+0.00, +10.00] |
| Qwen Zero-shot | 0 | 0 | 0 | 0 | 72.92 [61.18, 82.35] | 68.63 [54.84, 81.25] | 0.54 [0.00, 1.25] | 0.00 [0.00, 0.00] | +25.49 [+13.95, +38.89] |
| Qwen SFT-Only | 0 | 0 | 0 | 0 | 86.67 [77.78, 93.67] | 76.47 [63.64, 88.10] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | -1.96 [-6.45, +0.00] |
| Qwen Outcome-GRPO | 0 | 0 | 0 | 0 | 86.02 [76.92, 93.22] | 78.43 [65.45, 90.00] | 0.36 [0.00, 0.91] | 0.00 [0.00, 0.00] | +0.00 [+0.00, +0.00] |
| Qwen Occlusion-GRPO | 0 | 0 | 0 | 0 | 87.23 [78.57, 94.12] | 80.39 [67.57, 91.67] | 0.54 [0.00, 1.24] | 0.18 [0.00, 0.55] | -3.92 [-10.00, +0.00] |
| Qwen CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 86.02 [76.92, 93.22] | 78.43 [65.45, 90.00] | 0.36 [0.00, 0.91] | 0.00 [0.00, 0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx-v1 | 0 | 0 | 0 | 0 | 88.42 [80.00, 95.05] | 82.35 [70.00, 93.02] | 0.54 [0.00, 1.24] | 0.18 [0.00, 0.55] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx | 0 | 0 | 0 | 0 | 88.42 [80.00, 95.05] | 82.35 [70.00, 93.02] | 0.36 [0.00, 0.91] | 0.00 [0.00, 0.00] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx-CFBind-only | 0 | 0 | 0 | 0 | 88.42 [80.00, 95.05] | 82.35 [70.00, 93.02] | 0.36 [0.00, 0.91] | 0.00 [0.00, 0.00] | +0.00 [-5.45, +5.66] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | +0.18 [+0.00, +0.55] | +2.08 [+0.00, +5.61] | -1.96 [-6.67, +0.00] | -0.18 [-0.55, +0.00] | +0.00 [+0.00, +0.00] | +3.92 [+0.00, +10.17] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-GRPO | -0.18 [-0.55, +0.00] | +2.81 [-1.21, +7.98] | +3.92 [-6.67, +15.22] | -0.36 [-0.92, +0.00] | -0.36 [-0.92, +0.00] | +1.96 [-9.52, +13.80] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | -0.18 [-0.55, +0.00] | +1.55 [-1.97, +5.87] | +1.96 [+0.00, +6.45] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +1.96 [-4.44, +9.26] |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | +0.54 [+0.00, +1.24] | +1.45 [-2.39, +5.59] | -3.92 [-9.80, +0.00] | -0.36 [-0.91, +0.00] | +0.18 [+0.00, +0.55] | +1.96 [-4.62, +8.70] |
| MedGemma CausalDDx | MedGemma Occlusion-GRPO | +0.18 [+0.00, +0.55] | +2.17 [-2.35, +7.23] | +1.96 [-9.38, +14.00] | -0.54 [-1.23, +0.00] | -0.18 [-0.86, +0.37] | +0.00 [-11.11, +11.11] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | +0.18 [+0.00, +0.55] | +0.91 [+0.00, +3.13] | +0.00 [+0.00, +0.00] | -0.18 [-0.56, +0.00] | +0.18 [+0.00, +0.55] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | +0.18 [+0.00, +0.55] | +0.88 [+0.00, +2.98] | -1.96 [-6.45, +0.00] | -0.18 [-0.55, +0.00] | +0.00 [+0.00, +0.00] | +1.96 [+0.00, +6.45] |
| MedGemma CausalDDx-CFBind-only | MedGemma Occlusion-GRPO | -0.18 [-0.55, +0.00] | +1.60 [-3.42, +7.13] | +3.92 [-8.16, +16.67] | -0.36 [-0.92, +0.00] | -0.36 [-0.92, +0.00] | +0.00 [-12.28, +12.73] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | -0.18 [-0.55, +0.00] | +0.34 [-2.57, +3.72] | +1.96 [+0.00, +6.67] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [-5.63, +5.66] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | -0.36 [-0.91, +0.00] | -0.57 [-4.20, +3.09] | +1.96 [+0.00, +6.67] | +0.18 [+0.00, +0.56] | -0.18 [-0.55, +0.00] | +0.00 [-5.63, +5.66] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.55] | +3.92 [+0.00, +10.00] | +0.18 [+0.00, +0.55] | +0.18 [+0.00, +0.55] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx-v1 | Qwen Occlusion-GRPO | +0.00 [+0.00, +0.00] | +1.19 [+0.00, +4.19] | -1.96 [-6.52, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +3.92 [+0.00, +10.26] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.55] | +3.92 [+0.00, +10.00] | +0.18 [+0.00, +0.55] | +0.18 [+0.00, +0.55] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.55] | +3.92 [+0.00, +10.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx | Qwen Occlusion-GRPO | +0.00 [+0.00, +0.00] | +1.19 [+0.00, +4.19] | -1.96 [-6.52, +0.00] | -0.18 [-0.55, +0.00] | -0.18 [-0.55, +0.00] | +3.92 [+0.00, +10.26] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.55] | +3.92 [+0.00, +10.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.55] | +3.92 [+0.00, +10.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx-CFBind-only | Qwen Occlusion-GRPO | +0.00 [+0.00, +0.00] | +1.19 [+0.00, +4.19] | -1.96 [-6.52, +0.00] | -0.18 [-0.55, +0.00] | -0.18 [-0.55, +0.00] | +3.92 [+0.00, +10.26] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.55] | +3.92 [+0.00, +10.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |

#### SkinCon · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 37 | 10 | 8 | 2 | 48.71 [45.66, 51.69] | 73.40 [69.59, 77.23] | 47.87 [44.89, 50.82] | 14.40 [12.56, 16.29] | -0.40 [-3.98, +3.29] |
| MedGemma SFT-Only | 0 | 0 | 0 | 0 | 80.82 [78.16, 83.33] | 82.60 [79.24, 86.00] | 10.40 [8.84, 11.98] | 4.67 [3.58, 5.84] | -0.20 [-1.80, +1.39] |
| MedGemma Outcome-GRPO | 0 | 0 | 0 | 0 | 81.56 [78.82, 84.08] | 81.80 [78.40, 85.17] | 7.40 [6.09, 8.72] | 2.33 [1.57, 3.15] | -1.60 [-3.45, +0.21] |
| MedGemma Occlusion-GRPO | 13 | 15 | 11 | 4 | 80.12 [77.28, 82.85] | 79.80 [76.28, 83.30] | 6.60 [5.41, 7.84] | 1.87 [1.21, 2.60] | +3.60 [+1.02, +6.15] |
| MedGemma CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 77.45 [74.64, 80.19] | 81.40 [77.89, 84.87] | 12.73 [11.01, 14.53] | 4.93 [3.78, 6.16] | -1.80 [-4.02, +0.41] |
| MedGemma CausalDDx-v1 | 0 | 0 | 0 | 0 | 80.87 [78.10, 83.43] | 82.00 [78.54, 85.38] | 8.67 [7.28, 10.09] | 2.73 [1.91, 3.60] | -1.60 [-3.27, +0.00] |
| MedGemma CausalDDx | 0 | 0 | 0 | 0 | 79.76 [76.97, 82.45] | 80.80 [77.21, 84.29] | 9.33 [7.95, 10.80] | 3.13 [2.29, 4.07] | -1.00 [-3.11, +1.05] |
| MedGemma CausalDDx-CFBind-only | 0 | 0 | 0 | 0 | 80.91 [78.13, 83.52] | 81.40 [77.94, 84.77] | 9.00 [7.58, 10.50] | 3.73 [2.78, 4.75] | -0.40 [-2.48, +1.72] |
| Qwen Zero-shot | 131 | 6 | 6 | 0 | 56.06 [53.06, 58.99] | 88.80 [85.98, 91.43] | 20.60 [18.42, 22.76] | 1.33 [0.79, 1.94] | +13.20 [+9.52, +16.92] |
| Qwen SFT-Only | 0 | 0 | 0 | 0 | 81.51 [78.91, 84.04] | 79.80 [76.34, 83.33] | 5.93 [4.78, 7.15] | 1.20 [0.69, 1.78] | +1.40 [-0.20, +3.15] |
| Qwen Outcome-GRPO | 0 | 0 | 0 | 0 | 81.38 [78.80, 83.93] | 80.40 [76.92, 83.88] | 5.53 [4.42, 6.72] | 0.73 [0.33, 1.19] | +0.40 [-1.34, +2.16] |
| Qwen Occlusion-GRPO | 0 | 0 | 0 | 0 | 82.60 [80.16, 84.93] | 86.40 [83.44, 89.33] | 8.33 [7.00, 9.71] | 1.73 [1.11, 2.43] | +2.60 [+0.76, +4.59] |
| Qwen CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 81.25 [78.64, 83.86] | 78.00 [74.44, 81.61] | 4.80 [3.75, 5.87] | 0.80 [0.39, 1.28] | +0.40 [-1.59, +2.47] |
| Qwen CausalDDx-v1 | 0 | 0 | 0 | 0 | 81.25 [78.67, 83.74] | 80.60 [77.10, 84.08] | 5.73 [4.61, 6.91] | 0.87 [0.42, 1.36] | +1.80 [+0.00, +3.59] |
| Qwen CausalDDx | 0 | 0 | 0 | 0 | 82.16 [79.68, 84.53] | 82.00 [78.67, 85.21] | 6.00 [4.85, 7.20] | 0.93 [0.48, 1.44] | +0.20 [-1.37, +1.83] |
| Qwen CausalDDx-CFBind-only | 0 | 0 | 0 | 0 | 81.87 [79.28, 84.35] | 82.20 [78.75, 85.60] | 6.13 [4.97, 7.35] | 1.07 [0.59, 1.61] | +0.60 [-1.20, +2.53] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -0.67 [-1.32, -0.07] | -0.69 [-1.73, +0.37] | +0.20 [-1.06, +1.57] | +1.27 [+0.52, +2.06] | +0.40 [-0.27, +1.08] | +0.00 [-1.78, +1.69] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-GRPO | -0.47 [-1.28, +0.34] | +0.75 [-0.63, +2.22] | +7.40 [+4.94, +9.98] | +2.07 [+1.13, +3.01] | +0.87 [+0.07, +1.67] | -5.20 [-7.90, -2.61] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | +2.67 [+1.66, +3.71] | +3.42 [+1.96, +4.95] | +0.40 [-1.58, +2.42] | -4.07 [-5.56, -2.65] | -2.20 [-3.48, -0.99] | +0.20 [-2.02, +2.41] |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | -1.00 [-1.89, -0.13] | -1.79 [-3.32, -0.27] | -1.60 [-3.35, +0.00] | +1.93 [+1.08, +2.85] | +0.80 [-0.07, +1.71] | +0.60 [-1.28, +2.49] |
| MedGemma CausalDDx | MedGemma Occlusion-GRPO | -0.80 [-1.83, +0.20] | -0.36 [-1.96, +1.28] | +5.60 [+3.26, +8.03] | +2.73 [+1.70, +3.83] | +1.27 [+0.40, +2.17] | -4.60 [-7.45, -1.79] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | +2.33 [+1.27, +3.42] | +2.31 [+0.61, +4.01] | -1.40 [-3.39, +0.60] | -3.40 [-4.61, -2.22] | -1.80 [-2.97, -0.68] | +0.80 [-1.43, +3.04] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | -0.33 [-1.00, +0.28] | -0.64 [-1.89, +0.58] | -1.60 [-3.11, -0.20] | +1.60 [+0.86, +2.38] | +1.40 [+0.61, +2.22] | +1.20 [-0.40, +2.73] |
| MedGemma CausalDDx-CFBind-only | MedGemma Occlusion-GRPO | -0.13 [-0.99, +0.72] | +0.79 [-0.63, +2.23] | +5.60 [+3.25, +8.04] | +2.40 [+1.38, +3.45] | +1.87 [+0.89, +2.89] | -4.00 [-6.92, -1.08] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | +3.00 [+1.78, +4.23] | +3.46 [+1.67, +5.21] | -1.40 [-3.39, +0.60] | -3.73 [-5.15, -2.39] | -1.20 [-2.48, +0.00] | +1.40 [-1.00, +3.77] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | +0.67 [-0.13, +1.49] | +1.15 [-0.01, +2.34] | +0.00 [-1.24, +1.25] | -0.33 [-1.15, +0.47] | +0.60 [-0.26, +1.46] | +0.60 [-0.99, +2.28] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -0.20 [-0.77, +0.35] | -0.13 [-1.35, +1.09] | -1.20 [-2.90, +0.42] | +0.20 [-0.27, +0.68] | +0.13 [-0.13, +0.40] | +1.40 [-0.56, +3.31] |
| Qwen CausalDDx-v1 | Qwen Occlusion-GRPO | +1.67 [+1.04, +2.34] | -1.35 [-2.75, +0.06] | -5.00 [-6.94, -3.16] | -2.60 [-3.42, -1.84] | -0.87 [-1.57, -0.20] | -0.80 [-3.15, +1.56] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | -1.27 [-1.93, -0.64] | +0.00 [-1.45, +1.43] | +1.20 [-0.41, +2.90] | +0.93 [+0.46, +1.48] | +0.07 [-0.33, +0.47] | +1.40 [-0.59, +3.33] |
| Qwen CausalDDx | Qwen Outcome-GRPO | -0.13 [-0.59, +0.33] | +0.79 [-0.30, +1.90] | +1.80 [+0.41, +3.24] | +0.47 [+0.00, +0.94] | +0.20 [-0.07, +0.51] | -0.20 [-1.81, +1.41] |
| Qwen CausalDDx | Qwen Occlusion-GRPO | +1.73 [+1.13, +2.41] | -0.44 [-1.76, +0.81] | -2.00 [-3.32, -0.86] | -2.33 [-3.16, -1.57] | -0.80 [-1.50, -0.14] | -2.40 [-4.47, -0.39] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | -1.20 [-1.80, -0.66] | +0.91 [-0.44, +2.29] | +4.20 [+2.56, +5.96] | +1.20 [+0.62, +1.82] | +0.13 [-0.33, +0.59] | -0.20 [-2.26, +1.83] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | -0.47 [-0.92, -0.07] | +0.50 [-0.56, +1.56] | +1.60 [+0.00, +3.19] | +0.60 [+0.14, +1.08] | +0.33 [+0.00, +0.69] | +0.20 [-1.61, +2.02] |
| Qwen CausalDDx-CFBind-only | Qwen Occlusion-GRPO | +1.40 [+0.86, +1.99] | -0.73 [-2.00, +0.53] | -2.20 [-3.67, -0.84] | -2.20 [-2.95, -1.50] | -0.67 [-1.31, -0.07] | -2.00 [-4.10, +0.00] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | -1.53 [-2.18, -0.95] | +0.62 [-0.75, +2.02] | +4.00 [+2.38, +5.75] | +1.33 [+0.74, +1.98] | +0.27 [-0.26, +0.79] | +0.20 [-1.78, +2.18] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | -0.33 [-0.74, +0.00] | -0.29 [-1.12, +0.49] | -0.20 [-1.23, +0.83] | +0.13 [-0.20, +0.52] | +0.13 [-0.20, +0.47] | +0.40 [-0.96, +1.78] |

#### SkinCon seen · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 32 | 9 | 7 | 2 | 52.48 [49.28, 55.74] | 72.87 [68.79, 76.81] | 45.36 [42.21, 48.50] | 14.47 [12.48, 16.50] | +0.00 [-3.73, +3.60] |
| MedGemma SFT-Only | 0 | 0 | 0 | 0 | 83.70 [81.19, 86.11] | 87.09 [83.92, 90.16] | 7.49 [6.07, 8.96] | 1.19 [0.60, 1.84] | +0.66 [-0.69, +2.11] |
| MedGemma Outcome-GRPO | 0 | 0 | 0 | 0 | 84.77 [82.20, 87.21] | 87.09 [83.91, 90.12] | 6.89 [5.53, 8.33] | 1.19 [0.59, 1.88] | -0.22 [-1.90, +1.51] |
| MedGemma Occlusion-GRPO | 12 | 12 | 8 | 4 | 82.96 [80.25, 85.56] | 84.68 [81.41, 87.97] | 6.98 [5.56, 8.45] | 1.45 [0.77, 2.20] | +3.94 [+1.40, +6.62] |
| MedGemma CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 84.23 [81.60, 86.74] | 85.34 [81.91, 88.69] | 8.17 [6.67, 9.71] | 2.72 [1.76, 3.77] | +0.88 [-0.88, +2.75] |
| MedGemma CausalDDx-v1 | 0 | 0 | 0 | 0 | 84.31 [81.74, 86.78] | 86.43 [83.30, 89.57] | 7.91 [6.47, 9.42] | 1.53 [0.84, 2.30] | -1.09 [-2.53, +0.23] |
| MedGemma CausalDDx | 0 | 0 | 0 | 0 | 84.48 [81.87, 86.97] | 85.78 [82.49, 89.03] | 7.15 [5.74, 8.58] | 1.28 [0.68, 1.95] | +0.66 [-1.16, +2.55] |
| MedGemma CausalDDx-CFBind-only | 0 | 0 | 0 | 0 | 84.47 [81.88, 86.91] | 86.87 [83.73, 89.98] | 7.32 [5.88, 8.78] | 1.53 [0.88, 2.27] | +1.53 [-0.42, +3.51] |
| Qwen Zero-shot | 103 | 5 | 5 | 0 | 59.04 [55.98, 62.02] | 89.28 [86.38, 91.98] | 22.64 [20.12, 25.08] | 1.70 [1.01, 2.47] | +12.69 [+8.91, +16.60] |
| Qwen SFT-Only | 0 | 0 | 0 | 0 | 84.76 [82.30, 87.17] | 85.78 [82.47, 89.01] | 7.15 [5.70, 8.66] | 1.28 [0.68, 1.95] | +1.75 [+0.00, +3.63] |
| Qwen Outcome-GRPO | 0 | 0 | 0 | 0 | 84.95 [82.51, 87.36] | 86.43 [83.20, 89.56] | 6.55 [5.18, 8.02] | 0.85 [0.36, 1.42] | +0.66 [-1.16, +2.52] |
| Qwen Occlusion-GRPO | 0 | 0 | 0 | 0 | 85.13 [82.79, 87.43] | 90.81 [88.20, 93.36] | 9.53 [7.89, 11.17] | 1.79 [1.08, 2.57] | +2.41 [+0.67, +4.22] |
| Qwen CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 84.71 [82.20, 87.18] | 84.25 [80.86, 87.56] | 5.79 [4.47, 7.17] | 0.94 [0.43, 1.52] | +0.88 [-1.21, +3.03] |
| Qwen CausalDDx-v1 | 0 | 0 | 0 | 0 | 84.43 [81.95, 86.82] | 86.00 [82.70, 89.23] | 6.72 [5.33, 8.19] | 1.02 [0.51, 1.62] | +1.97 [+0.21, +3.89] |
| Qwen CausalDDx | 0 | 0 | 0 | 0 | 85.26 [82.93, 87.56] | 87.31 [84.31, 90.26] | 7.06 [5.62, 8.55] | 1.11 [0.57, 1.73] | +0.44 [-1.31, +2.16] |
| Qwen CausalDDx-CFBind-only | 0 | 0 | 0 | 0 | 85.17 [82.78, 87.51] | 87.96 [84.94, 90.97] | 7.06 [5.62, 8.57] | 1.19 [0.61, 1.83] | +1.31 [-0.48, +3.28] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -0.09 [-0.65, +0.44] | -0.46 [-1.30, +0.36] | +0.22 [-1.07, +1.56] | +1.02 [+0.41, +1.71] | +0.34 [-0.25, +0.93] | -0.88 [-2.50, +0.69] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-GRPO | +0.34 [-0.50, +1.15] | +1.35 [+0.06, +2.71] | +6.78 [+4.43, +9.37] | +0.94 [+0.09, +1.82] | +0.09 [-0.67, +0.84] | -5.03 [-7.64, -2.59] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | -0.51 [-1.11, +0.00] | +0.08 [-0.82, +1.00] | +3.06 [+1.57, +4.77] | -0.26 [-1.37, +0.82] | -1.19 [-2.31, -0.17] | -1.97 [-3.78, -0.22] |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | +0.43 [-0.34, +1.18] | -0.29 [-1.59, +1.00] | -2.19 [-3.80, -0.87] | +0.26 [-0.34, +0.86] | +0.09 [-0.51, +0.68] | +0.88 [-0.85, +2.63] |
| MedGemma CausalDDx | MedGemma Occlusion-GRPO | +0.85 [-0.17, +1.87] | +1.52 [+0.03, +3.02] | +4.38 [+2.16, +6.77] | +0.17 [-0.68, +1.02] | -0.17 [-0.92, +0.58] | -3.28 [-5.91, -0.84] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | +0.00 [-0.82, +0.80] | +0.25 [-1.13, +1.63] | +0.66 [-0.93, +2.32] | -1.02 [-2.03, -0.08] | -1.45 [-2.55, -0.42] | -0.22 [-2.10, +1.60] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | -0.17 [-0.94, +0.56] | -0.30 [-1.55, +0.89] | -1.97 [-3.50, -0.67] | +0.43 [-0.17, +1.04] | +0.34 [-0.34, +1.03] | +1.75 [+0.22, +3.36] |
| MedGemma CausalDDx-CFBind-only | MedGemma Occlusion-GRPO | +0.26 [-0.77, +1.24] | +1.51 [+0.08, +2.93] | +4.60 [+2.33, +7.00] | +0.34 [-0.52, +1.26] | +0.09 [-0.77, +0.95] | -2.41 [-5.22, +0.22] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | -0.60 [-1.40, +0.17] | +0.23 [-1.11, +1.55] | +0.88 [-0.67, +2.51] | -0.85 [-1.86, +0.09] | -1.19 [-2.27, -0.17] | +0.66 [-1.48, +2.78] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | -0.60 [-1.29, +0.00] | -0.01 [-0.97, +0.92] | +0.22 [-0.69, +1.19] | +0.17 [-0.26, +0.67] | +0.26 [-0.26, +0.83] | +0.88 [-0.43, +2.28] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -0.26 [-0.97, +0.49] | -0.52 [-1.79, +0.71] | -1.75 [-3.51, +0.00] | +0.17 [-0.42, +0.76] | +0.17 [-0.17, +0.52] | +1.31 [-0.67, +3.33] |
| Qwen CausalDDx-v1 | Qwen Occlusion-GRPO | +1.87 [+1.11, +2.70] | -0.70 [-2.06, +0.61] | -4.38 [-6.32, -2.64] | -2.81 [-3.76, -1.91] | -0.77 [-1.57, +0.00] | -0.44 [-2.67, +1.80] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | -1.19 [-1.95, -0.50] | -0.28 [-1.67, +1.09] | +0.66 [-1.01, +2.32] | +0.94 [+0.35, +1.57] | +0.09 [-0.35, +0.52] | +1.09 [-0.92, +3.15] |
| Qwen CausalDDx | Qwen Outcome-GRPO | -0.17 [-0.75, +0.42] | +0.31 [-0.72, +1.35] | +1.09 [-0.20, +2.44] | +0.51 [+0.00, +1.09] | +0.26 [-0.09, +0.65] | -0.22 [-2.03, +1.53] |
| Qwen CausalDDx | Qwen Occlusion-GRPO | +1.96 [+1.22, +2.77] | +0.13 [-1.10, +1.28] | -1.53 [-2.76, -0.45] | -2.47 [-3.43, -1.57] | -0.68 [-1.48, +0.09] | -1.97 [-3.86, -0.22] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | -1.11 [-1.77, -0.51] | +0.55 [-0.71, +1.82] | +3.50 [+1.95, +5.29] | +1.28 [+0.60, +2.01] | +0.17 [-0.35, +0.69] | -0.44 [-2.67, +1.72] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | -0.60 [-1.15, -0.08] | +0.22 [-0.82, +1.30] | +0.88 [-0.62, +2.41] | +0.51 [+0.00, +1.05] | +0.34 [+0.00, +0.77] | +0.66 [-1.24, +2.52] |
| Qwen CausalDDx-CFBind-only | Qwen Occlusion-GRPO | +1.53 [+0.88, +2.24] | +0.04 [-1.13, +1.15] | -1.75 [-3.18, -0.44] | -2.47 [-3.38, -1.64] | -0.60 [-1.34, +0.09] | -1.09 [-3.10, +0.85] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | -1.53 [-2.26, -0.89] | +0.46 [-0.80, +1.81] | +3.28 [+1.76, +4.99] | +1.28 [+0.59, +2.02] | +0.26 [-0.34, +0.85] | +0.44 [-1.61, +2.48] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | -0.43 [-0.94, +0.08] | -0.09 [-0.85, +0.68] | -0.22 [-1.18, +0.68] | +0.00 [-0.42, +0.42] | +0.09 [-0.26, +0.44] | +0.88 [-0.44, +2.27] |

#### SkinCon unseen · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 5 | 1 | 1 | 0 | 28.57 [20.85, 36.00] | 79.07 [65.91, 90.70] | 56.92 [51.24, 62.46] | 14.15 [10.51, 18.07] | -4.65 [-14.71, +4.08] |
| MedGemma SFT-Only | 0 | 0 | 0 | 0 | 42.25 [25.00, 57.14] | 34.88 [19.05, 51.02] | 20.92 [16.51, 25.60] | 17.23 [13.12, 21.58] | -9.30 [-21.05, +0.00] |
| MedGemma Outcome-GRPO | 0 | 0 | 0 | 0 | 34.38 [19.05, 48.15] | 25.58 [13.21, 38.46] | 9.23 [6.08, 12.66] | 6.46 [3.99, 9.18] | -16.28 [-28.95, -3.92] |
| MedGemma Occlusion-GRPO | 1 | 3 | 3 | 0 | 38.10 [19.61, 54.29] | 27.91 [13.16, 43.40] | 5.23 [2.96, 7.76] | 3.38 [1.57, 5.49] | +0.00 [-9.44, +9.30] |
| MedGemma CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 27.20 [16.22, 37.24] | 39.53 [24.32, 54.90] | 29.23 [24.17, 34.55] | 12.92 [9.29, 16.72] | -30.23 [-44.74, -17.07] |
| MedGemma CausalDDx-v1 | 0 | 0 | 0 | 0 | 38.96 [22.22, 53.33] | 34.88 [19.05, 51.02] | 11.38 [8.11, 14.86] | 7.08 [4.49, 9.85] | -6.98 [-19.44, +5.13] |
| MedGemma CausalDDx | 0 | 0 | 0 | 0 | 28.24 [15.38, 40.00] | 27.91 [15.00, 41.18] | 17.23 [13.23, 21.52] | 9.85 [6.77, 13.17] | -18.60 [-31.82, -5.88] |
| MedGemma CausalDDx-CFBind-only | 0 | 0 | 0 | 0 | 30.30 [15.62, 43.84] | 23.26 [11.36, 36.00] | 15.08 [11.21, 19.25] | 11.69 [8.39, 15.31] | -20.93 [-33.33, -9.76] |
| Qwen Zero-shot | 28 | 1 | 1 | 0 | 35.64 [26.74, 43.86] | 83.72 [72.09, 94.29] | 13.23 [9.67, 17.08] | 0.00 [0.00, 0.00] | +18.60 [+2.50, +35.29] |
| Qwen SFT-Only | 0 | 0 | 0 | 0 | 25.93 [10.00, 40.91] | 16.28 [5.88, 28.21] | 1.54 [0.31, 3.05] | 0.92 [0.00, 2.13] | -2.33 [-7.89, +0.00] |
| Qwen Outcome-GRPO | 0 | 0 | 0 | 0 | 24.14 [9.09, 38.89] | 16.28 [5.71, 28.57] | 1.85 [0.60, 3.46] | 0.31 [0.00, 0.96] | -2.33 [-7.84, +0.00] |
| Qwen Occlusion-GRPO | 0 | 0 | 0 | 0 | 47.89 [32.73, 60.98] | 39.53 [25.00, 54.05] | 4.00 [2.06, 6.29] | 1.54 [0.31, 3.02] | +4.65 [-8.33, +17.78] |
| Qwen CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 19.61 [4.76, 34.48] | 11.63 [2.63, 22.22] | 1.23 [0.30, 2.57] | 0.31 [0.00, 0.95] | -4.65 [-11.90, +0.00] |
| Qwen CausalDDx-v1 | 0 | 0 | 0 | 0 | 32.79 [16.67, 47.62] | 23.26 [11.11, 36.36] | 2.15 [0.64, 3.89] | 0.31 [0.00, 0.96] | +0.00 [-6.82, +6.82] |
| Qwen CausalDDx | 0 | 0 | 0 | 0 | 35.48 [19.35, 50.00] | 25.58 [12.82, 39.02] | 2.15 [0.64, 3.89] | 0.31 [0.00, 0.96] | -2.33 [-7.84, +0.00] |
| Qwen CausalDDx-CFBind-only | 0 | 0 | 0 | 0 | 30.00 [14.04, 45.16] | 20.93 [9.09, 34.15] | 2.77 [1.20, 4.73] | 0.62 [0.00, 1.57] | -6.98 [-15.15, +0.00] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -2.77 [-5.04, -0.63] | +4.59 [-3.81, +13.59] | +0.00 [-6.82, +6.67] | +2.15 [-0.30, +4.70] | +0.62 [-1.57, +2.88] | +9.30 [+0.00, +20.00] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-GRPO | -3.38 [-5.61, -1.27] | +0.87 [-7.17, +10.86] | +13.95 [+0.00, +28.26] | +6.15 [+3.35, +9.06] | +3.69 [+1.24, +6.25] | -6.98 [-20.93, +6.90] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | +14.15 [+10.12, +18.27] | +11.76 [-0.61, +23.12] | -27.91 [-42.59, -14.71] | -17.85 [-22.81, -13.12] | -5.85 [-9.97, -1.86] | +23.26 [+6.38, +40.48] |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | -6.15 [-9.15, -3.33] | -6.14 [-15.18, +3.20] | +4.65 [-8.51, +18.18] | +8.00 [+4.63, +11.46] | +3.38 [+0.00, +6.75] | -2.33 [-14.89, +9.76] |
| MedGemma CausalDDx | MedGemma Occlusion-GRPO | -6.77 [-9.70, -3.99] | -9.86 [-19.93, +1.43] | +18.60 [+5.56, +32.50] | +12.00 [+8.36, +15.84] | +6.46 [+3.60, +9.52] | -18.60 [-34.21, -2.63] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | +10.77 [+6.92, +14.76] | +1.04 [-8.03, +10.05] | -23.26 [-37.14, -11.11] | -12.00 [-16.26, -8.05] | -3.08 [-6.71, +0.59] | +11.63 [-4.35, +29.09] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | -0.92 [-2.41, +0.31] | -4.07 [-10.53, +0.00] | +2.33 [-5.41, +10.81] | +5.85 [+3.23, +8.82] | +5.23 [+2.59, +8.18] | -4.65 [-11.90, +0.00] |
| MedGemma CausalDDx-CFBind-only | MedGemma Occlusion-GRPO | -1.54 [-3.01, -0.31] | -7.79 [-14.53, -1.29] | +16.28 [+3.77, +29.79] | +9.85 [+6.63, +13.37] | +8.31 [+5.26, +11.68] | -20.93 [-36.00, -6.52] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | +16.00 [+11.78, +20.47] | +3.10 [-7.67, +13.45] | -25.58 [-40.00, -12.77] | -14.15 [-19.28, -9.15] | -1.23 [-5.56, +3.12] | +9.30 [-6.67, +25.53] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | +5.23 [+2.52, +8.08] | +2.07 [-5.98, +8.94] | -2.33 [-13.04, +7.84] | -2.15 [-5.45, +0.99] | +1.85 [-1.55, +5.25] | -2.33 [-14.29, +10.20] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +8.65 [+0.00, +18.42] | +4.65 [+0.00, +11.43] | +0.31 [+0.00, +0.96] | +0.00 [+0.00, +0.00] | +2.33 [+0.00, +8.07] |
| Qwen CausalDDx-v1 | Qwen Occlusion-GRPO | +0.92 [+0.00, +2.10] | -15.10 [-27.77, -4.29] | -11.63 [-22.50, -2.63] | -1.85 [-3.45, -0.60] | -1.23 [-2.55, -0.30] | -4.65 [-19.05, +10.00] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | -1.54 [-3.03, -0.31] | +13.18 [+1.27, +25.91] | +6.98 [+0.00, +15.00] | +0.92 [+0.00, +2.13] | +0.00 [-0.91, +0.92] | +4.65 [+0.00, +12.07] |
| Qwen CausalDDx | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +11.35 [+2.60, +22.07] | +9.30 [+2.13, +18.42] | +0.31 [+0.00, +0.96] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx | Qwen Occlusion-GRPO | +0.92 [+0.00, +2.10] | -12.40 [-24.21, -2.19] | -6.98 [-15.63, +0.00] | -1.85 [-3.45, -0.60] | -1.23 [-2.55, -0.30] | -6.98 [-20.51, +6.67] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | -1.54 [-3.03, -0.31] | +15.88 [+3.24, +29.31] | +11.63 [+2.63, +21.62] | +0.92 [+0.00, +2.13] | +0.00 [-0.91, +0.92] | +2.33 [+0.00, +8.11] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +5.86 [+0.00, +14.88] | +9.30 [+2.08, +18.60] | +0.92 [+0.00, +2.13] | +0.31 [+0.00, +0.96] | -4.65 [-11.63, +0.00] |
| Qwen CausalDDx-CFBind-only | Qwen Occlusion-GRPO | +0.92 [+0.00, +2.10] | -17.89 [-30.96, -5.95] | -6.98 [-15.91, +0.00] | -1.23 [-2.56, -0.30] | -0.92 [-2.13, +0.00] | -11.63 [-24.44, +2.13] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | -1.54 [-3.03, -0.31] | +10.39 [-0.41, +22.87] | +11.63 [+2.63, +21.74] | +1.54 [+0.31, +3.04] | +0.31 [-0.63, +1.46] | -2.33 [-10.35, +5.56] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | +0.00 [+0.00, +0.00] | -5.48 [-13.68, +0.00] | +0.00 [-6.52, +6.52] | +0.62 [+0.00, +1.57] | +0.31 [+0.00, +0.96] | -4.65 [-11.63, +0.00] |

### C2a · Operating points and paired estimates

#### Derm7pt · 395 observations in 395 clusters

The panel contains 117 positive and 278 other references.

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 33 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 85.16 [81.94, 88.33] | 29.62 [25.32, 34.18] | 0.5898 [0.5424, 0.6359] |
| MedGemma SFT-Only | 0 | 395 | 90.60 [90.00, 92.56] | 95.73 [95.00, 97.48] | 10.51 [8.02, 13.17] | 29.62 [25.32, 34.18] | 0.2121 [0.1742, 0.2510] |
| MedGemma Outcome-GRPO | 0 | 395 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.48] | 31.27 [26.85, 35.79] | 29.62 [25.32, 34.18] | 0.2100 [0.1718, 0.2486] |
| MedGemma Occlusion-GRPO | 6 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.50] | 33.37 [29.21, 37.49] | 29.62 [25.32, 34.18] | 0.1922 [0.1593, 0.2271] |
| MedGemma CausalDDx-GRPO-only | 0 | 394 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.48] | 31.13 [26.74, 35.64] | 29.62 [25.32, 34.18] | 0.2124 [0.1741, 0.2514] |
| MedGemma CausalDDx-v1 | 0 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 1.52 [0.51, 2.78] | 29.62 [25.32, 34.18] | 0.2810 [0.2380, 0.3266] |
| MedGemma CausalDDx | 0 | 395 | 90.60 [90.00, 92.56] | 95.73 [95.00, 97.48] | 32.29 [27.97, 36.79] | 29.62 [25.32, 34.18] | 0.1919 [0.1557, 0.2286] |
| MedGemma CausalDDx-CFBind-only | 0 | 395 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.48] | 24.89 [20.78, 29.18] | 29.62 [25.32, 34.18] | 0.2048 [0.1667, 0.2438] |
| Qwen Zero-shot | 33 | 395 | 90.60 [90.00, 92.62] | 95.73 [95.00, 97.46] | 51.74 [47.14, 56.40] | 29.62 [25.32, 34.18] | 0.2810 [0.2400, 0.3232] |
| Qwen SFT-Only | 0 | 395 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.52] | 35.74 [32.52, 38.96] | 29.62 [25.32, 34.18] | 0.1372 [0.1150, 0.1605] |
| Qwen Outcome-GRPO | 0 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 29.54 [25.49, 33.66] | 29.62 [25.32, 34.18] | 0.1465 [0.1160, 0.1786] |
| Qwen Occlusion-GRPO | 7 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 30.32 [26.17, 34.44] | 29.62 [25.32, 34.18] | 0.1443 [0.1135, 0.1763] |
| Qwen CausalDDx-GRPO-only | 0 | 395 | 90.60 [90.00, 92.62] | 95.73 [95.00, 97.48] | 32.86 [28.60, 37.09] | 29.62 [25.32, 34.18] | 0.1564 [0.1249, 0.1891] |
| Qwen CausalDDx-v1 | 0 | 395 | 90.60 [90.00, 92.55] | 95.73 [95.00, 97.52] | 22.20 [18.79, 25.81] | 29.62 [25.32, 34.18] | 0.1580 [0.1261, 0.1906] |
| Qwen CausalDDx | 0 | 395 | 90.60 [90.00, 92.62] | 95.73 [95.00, 97.48] | 27.63 [23.58, 31.84] | 29.62 [25.32, 34.18] | 0.1485 [0.1164, 0.1821] |
| Qwen CausalDDx-CFBind-only | 0 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.50] | 26.38 [22.39, 30.49] | 29.62 [25.32, 34.18] | 0.1502 [0.1182, 0.1842] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -17.73 [-23.93, -11.60] | -20.97 [-29.93, -12.07] | -34.89 [-50.70, -9.38] | -27.34 [-45.07, -10.41] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-GRPO | -18.37 [-23.96, -12.67] | -21.32 [-29.59, -13.10] | -36.33 [-50.36, -20.21] | -38.13 [-50.18, -18.58] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | -17.99 [-23.89, -12.14] | -20.72 [-29.32, -12.10] | -37.41 [-53.13, -19.64] | -37.41 [-51.39, -7.55] |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | -0.26 [-1.98, +1.46] | +0.65 [-1.88, +3.19] | -11.15 [-20.80, +15.30] | +1.08 [-15.64, +8.28] |
| MedGemma CausalDDx | MedGemma Occlusion-GRPO | -0.89 [-3.68, +1.87] | +0.31 [-3.32, +3.99] | -12.59 [-23.08, +7.36] | -9.71 [-35.45, +7.37] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | -0.52 [-2.12, +1.01] | +0.91 [-1.51, +3.38] | -13.67 [-24.73, +4.12] | -8.99 [-21.16, +2.89] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | -1.95 [-3.56, -0.44] | -1.59 [-3.60, +0.40] | -12.59 [-21.82, +3.64] | -12.95 [-23.44, -1.04] |
| MedGemma CausalDDx-CFBind-only | MedGemma Occlusion-GRPO | -2.59 [-6.03, +0.75] | -1.93 [-5.88, +2.07] | -14.03 [-33.80, +9.93] | -23.74 [-40.36, +3.08] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | -2.22 [-4.37, -0.19] | -1.33 [-3.85, +1.20] | -15.11 [-32.03, +4.87] | -23.02 [-32.71, +0.00] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | -1.70 [-3.66, +0.27] | -2.24 [-4.83, +0.38] | -1.44 [-21.13, +15.09] | -14.03 [-21.43, +3.23] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -3.50 [-5.65, -1.46] | -3.36 [-6.09, -0.65] | -6.12 [-22.91, +2.45] | -11.87 [-30.63, +2.15] |
| Qwen CausalDDx-v1 | Qwen Occlusion-GRPO | -4.91 [-7.41, -2.63] | -4.98 [-8.20, -1.91] | -19.06 [-32.01, -2.32] | -16.19 [-36.40, +2.11] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | -3.14 [-5.15, -1.17] | -3.31 [-6.16, -0.51] | -7.55 [-21.38, +5.78] | -9.71 [-27.14, +6.27] |
| Qwen CausalDDx | Qwen Outcome-GRPO | -0.56 [-1.66, +0.56] | +0.02 [-1.34, +1.42] | +1.44 [-14.55, +10.66] | -7.55 [-16.38, +3.58] |
| Qwen CausalDDx | Qwen Occlusion-GRPO | -1.96 [-3.30, -0.72] | -1.60 [-3.56, +0.25] | -11.51 [-20.62, +0.36] | -11.87 [-21.11, +0.00] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | -0.19 [-1.55, +1.18] | +0.06 [-1.97, +2.12] | +0.00 [-13.29, +11.85] | -5.40 [-14.29, +8.52] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | +0.08 [-0.87, +1.04] | +0.48 [-0.93, +1.94] | +2.52 [-10.41, +8.25] | +1.08 [-8.65, +6.74] |
| Qwen CausalDDx-CFBind-only | Qwen Occlusion-GRPO | -1.33 [-2.63, -0.14] | -1.14 [-3.22, +0.96] | -10.43 [-19.05, +3.69] | -3.24 [-16.67, +6.49] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | +0.44 [-0.88, +1.80] | +0.52 [-1.53, +2.47] | +1.08 [-9.12, +13.65] | +3.24 [-5.86, +13.43] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | +0.63 [-0.28, +1.55] | +0.45 [-1.02, +1.97] | +1.08 [-7.91, +14.03] | +8.63 [-2.97, +16.07] |

#### DDI · 656 observations in 656 clusters

The panel contains 171 positive and 485 other references.

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 36 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.82] | 28.90 [25.69, 32.23] | 26.07 [22.71, 29.42] | 0.2807 [0.2478, 0.3133] |
| MedGemma SFT-Only | 0 | 656 | 90.06 [90.00, 91.76] | 95.32 [95.00, 96.77] | 35.31 [32.59, 37.92] | 26.07 [22.71, 29.42] | 0.2898 [0.2633, 0.3166] |
| MedGemma Outcome-GRPO | 0 | 656 | 90.06 [90.00, 91.72] | 95.32 [95.00, 96.74] | 25.68 [22.55, 28.78] | 26.07 [22.71, 29.42] | 0.2946 [0.2611, 0.3274] |
| MedGemma Occlusion-GRPO | 26 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.75] | 28.65 [26.05, 31.35] | 26.07 [22.71, 29.42] | 0.2462 [0.2199, 0.2733] |
| MedGemma CausalDDx-GRPO-only | 0 | 643 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.79] | 11.39 [9.18, 13.64] | 26.07 [22.71, 29.42] | 0.2243 [0.1937, 0.2550] |
| MedGemma CausalDDx-v1 | 0 | 411 | 90.06 [90.00, 92.18] | 95.32 [95.00, 97.33] | 22.39 [19.39, 25.49] | 26.07 [22.71, 29.42] | 0.2444 [0.2131, 0.2770] |
| MedGemma CausalDDx | 0 | 655 | 90.06 [90.00, 91.76] | 95.32 [95.00, 96.79] | 13.24 [10.97, 15.57] | 26.07 [22.71, 29.42] | 0.2243 [0.1942, 0.2547] |
| MedGemma CausalDDx-CFBind-only | 0 | 656 | 90.06 [90.00, 91.75] | 95.32 [95.00, 96.75] | 22.81 [20.00, 25.57] | 26.07 [22.71, 29.42] | 0.2623 [0.2320, 0.2929] |
| Qwen Zero-shot | 86 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.79] | 35.28 [32.21, 38.48] | 26.07 [22.71, 29.42] | 0.2878 [0.2588, 0.3177] |
| Qwen SFT-Only | 0 | 656 | 90.06 [90.00, 91.76] | 95.32 [95.00, 96.83] | 40.32 [37.38, 43.26] | 26.07 [22.71, 29.42] | 0.2691 [0.2423, 0.2966] |
| Qwen Outcome-GRPO | 0 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.77] | 38.88 [35.45, 42.29] | 26.07 [22.71, 29.42] | 0.3067 [0.2755, 0.3388] |
| Qwen Occlusion-GRPO | 5 | 656 | 90.06 [90.00, 91.76] | 95.32 [95.00, 96.79] | 34.89 [31.57, 38.23] | 26.07 [22.71, 29.42] | 0.2985 [0.2666, 0.3312] |
| Qwen CausalDDx-GRPO-only | 0 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.81] | 42.12 [38.72, 45.54] | 26.07 [22.71, 29.42] | 0.3256 [0.2936, 0.3585] |
| Qwen CausalDDx-v1 | 0 | 656 | 90.06 [90.00, 91.72] | 95.32 [95.00, 96.79] | 34.37 [31.19, 37.55] | 26.07 [22.71, 29.42] | 0.2730 [0.2437, 0.3033] |
| Qwen CausalDDx | 0 | 656 | 90.06 [90.00, 91.80] | 95.32 [95.00, 96.83] | 32.72 [29.53, 36.00] | 26.07 [22.71, 29.42] | 0.2808 [0.2508, 0.3120] |
| Qwen CausalDDx-CFBind-only | 0 | 656 | 90.06 [90.00, 91.82] | 95.32 [95.00, 96.83] | 36.72 [33.35, 40.08] | 26.07 [22.71, 29.42] | 0.3024 [0.2709, 0.3348] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | +5.50 [+1.51, +9.46] | +12.34 [+6.74, +17.49] | +3.51 [-7.19, +10.42] | +0.82 [-6.99, +9.89] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-GRPO | +4.91 [+0.43, +9.43] | +8.37 [+2.41, +14.13] | +6.60 [-11.82, +14.68] | +4.74 [-3.94, +12.83] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | +1.45 [-1.15, +4.12] | +2.72 [-1.22, +6.53] | +2.89 [-6.73, +8.45] | -2.68 [-8.15, +5.60] |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | +3.14 [-0.09, +6.31] | +7.85 [+2.85, +12.54] | +1.24 [-6.35, +6.68] | +2.27 [-4.51, +8.40] |
| MedGemma CausalDDx | MedGemma Occlusion-GRPO | +2.55 [-1.32, +6.47] | +3.88 [-1.44, +9.08] | +4.33 [-12.79, +12.01] | +6.19 [-2.35, +11.49] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | -0.91 [-2.94, +1.13] | -1.77 [-5.20, +1.68] | +0.62 [-6.49, +5.19] | -1.24 [-5.35, +2.36] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | -0.88 [-2.49, +0.77] | +0.36 [-2.25, +3.26] | -2.68 [-6.93, +2.30] | -1.65 [-6.05, +1.83] |
| MedGemma CausalDDx-CFBind-only | MedGemma Occlusion-GRPO | -1.47 [-5.34, +2.56] | -3.61 [-8.08, +1.28] | +0.41 [-14.98, +10.22] | +2.27 [-6.34, +8.37] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | -4.93 [-8.37, -1.43] | -9.25 [-14.22, -3.90] | -3.30 [-10.80, +4.94] | -5.15 [-11.56, +1.03] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | -4.02 [-7.20, -0.78] | -7.48 [-12.36, -2.18] | -3.92 [-9.37, +4.80] | -3.92 [-10.02, +2.44] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -0.43 [-1.61, +0.72] | +0.69 [-1.85, +3.49] | -2.47 [-9.00, +3.86] | -3.30 [-11.16, +3.07] |
| Qwen CausalDDx-v1 | Qwen Occlusion-GRPO | +0.91 [-0.72, +2.63] | +0.43 [-3.12, +3.63] | +1.44 [-6.46, +8.47] | -5.77 [-11.67, +4.30] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | +0.70 [-0.04, +1.44] | +1.42 [-0.56, +2.97] | -1.86 [-6.61, +3.87] | -0.62 [-3.68, +4.29] |
| Qwen CausalDDx | Qwen Outcome-GRPO | +0.09 [-0.99, +1.15] | +1.57 [-0.74, +3.86] | +3.92 [-6.98, +6.61] | -2.06 [-9.45, +2.92] |
| Qwen CausalDDx | Qwen Occlusion-GRPO | +1.43 [-0.20, +3.11] | +1.31 [-2.08, +4.01] | +7.84 [-6.85, +12.02] | -4.54 [-10.75, +4.68] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | +1.21 [+0.60, +1.82] | +2.30 [+0.47, +3.60] | +4.54 [-4.79, +6.09] | +0.62 [-3.93, +6.45] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | -0.04 [-0.61, +0.54] | +0.75 [-0.33, +1.91] | -1.44 [-3.84, +4.67] | +0.00 [-4.49, +5.87] |
| Qwen CausalDDx-CFBind-only | Qwen Occlusion-GRPO | +1.29 [-0.32, +2.96] | +0.49 [-3.11, +3.51] | +2.47 [-4.23, +10.98] | -2.47 [-8.44, +7.71] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | +1.08 [+0.06, +2.11] | +1.48 [-1.48, +3.74] | -0.82 [-6.21, +8.02] | +2.68 [-3.21, +12.90] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | -0.13 [-1.18, +0.95] | -0.82 [-3.15, +1.46] | -5.36 [-7.74, +7.30] | +2.06 [-3.74, +11.18] |

#### DDI V–VI · 207 observations in 207 clusters

The panel contains 48 positive and 159 other references.

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 8 | 207 | 91.67 [90.00, 96.08] | 95.83 [95.00, 100.00] | 28.56 [22.85, 34.53] | 23.19 [17.39, 28.99] | 0.3177 [0.2562, 0.3791] |
| MedGemma SFT-Only | 0 | 207 | 91.67 [90.00, 96.00] | 95.83 [95.00, 100.00] | 36.90 [32.21, 41.66] | 23.19 [17.39, 28.99] | 0.2964 [0.2489, 0.3454] |
| MedGemma Outcome-GRPO | 0 | 207 | 91.67 [90.00, 96.30] | 95.83 [95.00, 100.00] | 27.70 [22.19, 33.42] | 23.19 [17.39, 28.99] | 0.3000 [0.2422, 0.3598] |
| MedGemma Occlusion-GRPO | 8 | 207 | 91.67 [90.00, 96.15] | 95.83 [95.08, 100.00] | 29.62 [24.81, 34.58] | 23.19 [17.39, 28.99] | 0.2726 [0.2238, 0.3239] |
| MedGemma CausalDDx-GRPO-only | 0 | 205 | 91.67 [90.00, 96.15] | 95.83 [95.00, 100.00] | 9.59 [6.05, 13.42] | 23.19 [17.39, 28.99] | 0.2176 [0.1647, 0.2724] |
| MedGemma CausalDDx-v1 | 0 | 173 | 91.67 [90.00, 95.92] | 95.83 [95.00, 100.00] | 18.66 [13.63, 23.98] | 23.19 [17.39, 28.99] | 0.2250 [0.1700, 0.2823] |
| MedGemma CausalDDx | 0 | 207 | 91.67 [90.00, 96.15] | 95.83 [95.00, 100.00] | 11.45 [7.72, 15.36] | 23.19 [17.39, 28.99] | 0.2055 [0.1548, 0.2592] |
| MedGemma CausalDDx-CFBind-only | 0 | 207 | 91.67 [90.00, 96.15] | 95.83 [95.00, 100.00] | 23.88 [18.98, 29.02] | 23.19 [17.39, 28.99] | 0.2641 [0.2103, 0.3212] |
| Qwen Zero-shot | 32 | 207 | 91.67 [90.00, 96.15] | 95.83 [95.08, 100.00] | 31.13 [25.74, 36.57] | 23.19 [17.39, 28.99] | 0.2903 [0.2376, 0.3445] |
| Qwen SFT-Only | 0 | 207 | 91.67 [90.00, 96.08] | 95.83 [95.08, 100.00] | 34.76 [29.95, 39.68] | 23.19 [17.39, 28.99] | 0.2811 [0.2323, 0.3310] |
| Qwen Outcome-GRPO | 0 | 207 | 91.67 [90.00, 96.00] | 95.83 [95.08, 100.00] | 31.95 [26.39, 37.57] | 23.19 [17.39, 28.99] | 0.3189 [0.2618, 0.3770] |
| Qwen Occlusion-GRPO | 2 | 207 | 91.67 [90.00, 96.00] | 95.83 [95.08, 100.00] | 27.98 [22.65, 33.50] | 23.19 [17.39, 28.99] | 0.3142 [0.2565, 0.3737] |
| Qwen CausalDDx-GRPO-only | 0 | 207 | 91.67 [90.00, 96.08] | 95.83 [95.08, 100.00] | 37.08 [31.22, 43.11] | 23.19 [17.39, 28.99] | 0.3562 [0.2980, 0.4161] |
| Qwen CausalDDx-v1 | 0 | 207 | 91.67 [90.00, 96.23] | 95.83 [95.08, 100.00] | 29.53 [24.23, 35.03] | 23.19 [17.39, 28.99] | 0.2999 [0.2445, 0.3559] |
| Qwen CausalDDx | 0 | 207 | 91.67 [90.00, 96.15] | 95.83 [95.08, 100.00] | 27.49 [22.16, 32.99] | 23.19 [17.39, 28.99] | 0.3071 [0.2497, 0.3656] |
| Qwen CausalDDx-CFBind-only | 0 | 207 | 91.67 [90.00, 96.08] | 95.83 [95.08, 100.00] | 29.94 [24.44, 35.51] | 23.19 [17.39, 28.99] | 0.3129 [0.2555, 0.3719] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | +7.91 [+0.84, +14.80] | +16.66 [+5.84, +26.60] | -1.26 [-16.67, +25.31] | +7.55 [-13.04, +18.01] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-GRPO | +11.56 [+3.53, +19.67] | +14.27 [+2.93, +24.72] | -3.14 [-17.54, +28.22] | +2.52 [-15.89, +16.88] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | +2.98 [-2.02, +8.50] | +3.58 [-3.20, +11.48] | +5.03 [-12.99, +30.62] | +5.03 [-11.81, +16.07] |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | +5.63 [+0.06, +11.01] | +11.40 [+3.05, +19.65] | +2.52 [-14.11, +16.56] | +6.92 [-8.54, +11.19] |
| MedGemma CausalDDx | MedGemma Occlusion-GRPO | +9.29 [+2.41, +16.37] | +9.01 [-1.35, +18.66] | +0.63 [-13.91, +18.75] | +1.89 [-12.08, +15.19] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | +0.71 [-3.18, +5.32] | -1.68 [-7.08, +4.58] | +8.81 [-7.93, +19.26] | +4.40 [-6.45, +17.26] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | -1.69 [-4.53, +1.12] | -0.80 [-4.89, +3.57] | -3.14 [-14.38, +4.97] | +1.26 [-7.59, +4.00] |
| MedGemma CausalDDx-CFBind-only | MedGemma Occlusion-GRPO | +1.97 [-4.83, +9.14] | -3.19 [-11.32, +4.10] | -5.03 [-17.16, +11.33] | -3.77 [-13.38, +10.26] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | -6.62 [-13.02, +0.20] | -13.88 [-21.68, -4.60] | +3.14 [-15.10, +15.24] | -1.26 [-11.11, +12.67] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | -7.32 [-12.90, -1.56] | -12.20 [-20.34, -3.90] | -5.66 [-21.69, +9.38] | -5.66 [-11.69, +5.52] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -1.15 [-4.31, +1.89] | +4.25 [-0.57, +9.86] | -7.55 [-21.19, +7.50] | -5.66 [-15.17, +2.52] |
| Qwen CausalDDx-v1 | Qwen Occlusion-GRPO | +0.60 [-2.82, +3.95] | +2.68 [-2.75, +9.34] | -10.69 [-20.26, +5.88] | -1.26 [-17.50, +7.59] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | +0.26 [-1.36, +1.78] | +3.20 [+0.38, +6.89] | +0.00 [-10.37, +6.83] | -1.26 [-4.49, +4.00] |
| Qwen CausalDDx | Qwen Outcome-GRPO | -0.71 [-3.53, +2.14] | +2.75 [-1.10, +7.58] | -5.03 [-20.36, +6.37] | -3.14 [-13.04, +4.29] |
| Qwen CausalDDx | Qwen Occlusion-GRPO | +1.05 [-2.25, +4.31] | +1.19 [-4.05, +7.47] | -8.18 [-19.62, +10.19] | +1.26 [-16.36, +10.26] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | +0.71 [-0.78, +2.15] | +1.71 [+0.01, +3.83] | +2.52 [-4.94, +4.97] | +1.26 [-2.65, +5.70] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | -0.16 [-1.39, +1.17] | -0.35 [-3.02, +2.49] | -1.26 [-4.32, +6.75] | -2.52 [-5.45, +4.79] |
| Qwen CausalDDx-CFBind-only | Qwen Occlusion-GRPO | +1.60 [-1.49, +4.95] | -1.92 [-7.49, +4.50] | -4.40 [-13.12, +10.76] | +1.89 [-9.26, +14.01] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | +1.26 [-1.08, +3.65] | -1.40 [-5.89, +2.38] | +6.29 [-5.77, +20.00] | +1.89 [-1.84, +16.23] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | +0.55 [-1.95, +3.07] | -3.11 [-7.81, +0.86] | +3.77 [-7.05, +19.87] | +0.63 [-4.49, +15.72] |

#### Fitzpatrick17k · 3,000 observations in 3,000 clusters

The panel contains 1,500 positive and 1,500 other references.

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 43 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 48.77 [46.99, 50.53] | 50.00 [48.23, 51.80] | 0.2698 [0.2548, 0.2854] |
| MedGemma SFT-Only | 0 | 2999 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 32.74 [31.49, 33.99] | 50.00 [48.23, 51.80] | 0.2675 [0.2551, 0.2805] |
| MedGemma Outcome-GRPO | 0 | 2950 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 29.73 [28.19, 31.26] | 50.00 [48.23, 51.80] | 0.3003 [0.2848, 0.3162] |
| MedGemma Occlusion-GRPO | 107 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 30.35 [28.95, 31.76] | 50.00 [48.23, 51.80] | 0.2733 [0.2597, 0.2874] |
| MedGemma CausalDDx-GRPO-only | 0 | 2757 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.21] | 20.53 [19.21, 21.89] | 50.00 [48.23, 51.80] | 0.3409 [0.3247, 0.3574] |
| MedGemma CausalDDx-v1 | 0 | 1612 | 90.13 [90.01, 90.75] | 95.00 [95.01, 95.62] | 33.81 [32.17, 35.42] | 50.00 [48.23, 51.80] | 0.3318 [0.3155, 0.3483] |
| MedGemma CausalDDx | 0 | 2965 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.25] | 20.12 [18.82, 21.43] | 50.00 [48.23, 51.80] | 0.3438 [0.3279, 0.3600] |
| MedGemma CausalDDx-CFBind-only | 0 | 2936 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 23.66 [22.31, 25.01] | 50.00 [48.23, 51.80] | 0.3145 [0.2993, 0.3302] |
| Qwen Zero-shot | 206 | 3000 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 35.88 [34.31, 37.42] | 50.00 [48.23, 51.80] | 0.2365 [0.2224, 0.2502] |
| Qwen SFT-Only | 0 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 38.67 [37.20, 40.16] | 50.00 [48.23, 51.80] | 0.2166 [0.2043, 0.2289] |
| Qwen Outcome-GRPO | 0 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 38.36 [36.69, 40.02] | 50.00 [48.23, 51.80] | 0.2366 [0.2222, 0.2510] |
| Qwen Occlusion-GRPO | 58 | 3000 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 36.55 [34.91, 38.19] | 50.00 [48.23, 51.80] | 0.2441 [0.2295, 0.2587] |
| Qwen CausalDDx-GRPO-only | 0 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 42.43 [40.76, 44.11] | 50.00 [48.23, 51.80] | 0.2243 [0.2105, 0.2378] |
| Qwen CausalDDx-v1 | 0 | 3000 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 36.54 [34.96, 38.15] | 50.00 [48.23, 51.80] | 0.2341 [0.2203, 0.2480] |
| Qwen CausalDDx | 0 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 36.32 [34.69, 37.98] | 50.00 [48.23, 51.80] | 0.2410 [0.2268, 0.2553] |
| Qwen CausalDDx-CFBind-only | 0 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 36.96 [35.32, 38.63] | 50.00 [48.23, 51.80] | 0.2378 [0.2233, 0.2521] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -4.75 [-6.23, -3.21] | -3.94 [-5.77, -2.06] | -7.40 [-10.91, -2.90] | -1.47 [-5.28, +2.29] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-GRPO | -5.57 [-7.23, -3.90] | -4.55 [-6.41, -2.70] | -8.87 [-12.97, -4.11] | -2.07 [-7.61, +0.91] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | -5.84 [-6.75, -4.96] | -4.98 [-5.99, -3.98] | -9.80 [-13.38, -6.26] | -7.27 [-10.56, -4.38] |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | -0.41 [-1.46, +0.63] | -0.68 [-1.94, +0.58] | +0.47 [-3.34, +3.80] | +3.20 [-0.13, +6.90] |
| MedGemma CausalDDx | MedGemma Occlusion-GRPO | -1.23 [-2.45, -0.01] | -1.30 [-2.73, +0.19] | -1.00 [-5.50, +2.64] | +2.60 [-2.38, +5.42] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | -1.51 [-2.08, -0.94] | -1.72 [-2.59, -0.87] | -1.93 [-5.54, +0.39] | -2.60 [-5.49, +0.26] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | -1.04 [-1.60, -0.49] | -1.02 [-1.59, -0.40] | -4.27 [-6.50, -1.24] | -1.73 [-4.62, +1.27] |
| MedGemma CausalDDx-CFBind-only | MedGemma Occlusion-GRPO | -1.86 [-3.11, -0.65] | -1.63 [-3.14, -0.06] | -5.73 [-9.46, -1.37] | -2.33 [-7.62, +0.55] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | -2.13 [-3.26, -1.02] | -2.06 [-3.64, -0.45] | -6.67 [-10.59, -2.70] | -7.53 [-11.40, -3.93] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | -0.63 [-1.68, +0.44] | -0.34 [-1.67, +0.97] | -4.73 [-7.58, -0.62] | -4.93 [-8.36, -1.99] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -0.12 [-0.57, +0.30] | -0.67 [-1.25, -0.10] | +1.47 [-1.68, +4.74] | +2.60 [-0.67, +7.00] |
| Qwen CausalDDx-v1 | Qwen Occlusion-GRPO | +0.66 [+0.11, +1.19] | +0.32 [-0.38, +1.03] | +2.73 [-0.69, +6.19] | +3.13 [-2.39, +8.32] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | -0.34 [-0.60, -0.08] | -0.59 [-0.98, -0.20] | -0.67 [-2.86, +2.16] | -0.33 [-1.95, +3.87] |
| Qwen CausalDDx | Qwen Outcome-GRPO | -0.35 [-0.75, +0.03] | -0.35 [-0.88, +0.19] | -0.27 [-3.34, +2.13] | -1.93 [-4.40, +2.44] |
| Qwen CausalDDx | Qwen Occlusion-GRPO | +0.43 [-0.07, +0.92] | +0.65 [-0.02, +1.33] | +1.00 [-2.53, +3.15] | -1.40 [-6.33, +3.75] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | -0.57 [-0.77, -0.37] | -0.26 [-0.52, +0.00] | -2.40 [-4.50, -0.75] | -4.87 [-5.99, -0.66] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | +0.26 [+0.06, +0.47] | +0.17 [-0.10, +0.42] | -0.33 [-1.99, +2.28] | -2.07 [-3.40, +1.38] |
| Qwen CausalDDx-CFBind-only | Qwen Occlusion-GRPO | +1.04 [+0.54, +1.56] | +1.16 [+0.38, +1.95] | +0.93 [-1.94, +4.68] | -1.53 [-6.28, +3.76] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | +0.05 [-0.34, +0.45] | +0.26 [-0.31, +0.83] | -2.47 [-4.53, +1.14] | -5.00 [-7.12, +0.51] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | +0.61 [+0.22, +1.01] | +0.51 [-0.07, +1.09] | -0.07 [-2.13, +3.75] | -0.13 [-3.70, +3.86] |

#### Derm7pt with a mapped reference · 355 observations in 355 clusters

The panel contains 117 positive and 238 other references.

The mapped analysis retains the original five-option probability denominator.

| Policy | AUROC | AUPRC | Spec. 90 | Spec. 95 |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 62.03 [55.60, 68.29] | 51.65 [42.80, 60.39] | 18.91 [11.02, 26.10] | 12.61 [6.32, 20.41] |
| MedGemma SFT-Only | 85.67 [81.50, 89.52] | 74.42 [65.88, 81.87] | 61.34 [52.23, 70.33] | 51.68 [29.76, 63.86] |
| MedGemma Outcome-GRPO | 82.28 [77.41, 86.65] | 70.98 [62.37, 78.80] | 53.36 [31.67, 68.65] | 30.67 [17.62, 55.41] |
| MedGemma Occlusion-GRPO | 83.66 [79.16, 87.61] | 72.23 [63.80, 79.71] | 56.72 [44.49, 68.72] | 44.96 [32.46, 59.02] |
| MedGemma CausalDDx-GRPO-only | 82.46 [77.72, 86.73] | 70.54 [61.99, 78.35] | 57.14 [40.95, 70.09] | 42.44 [12.08, 59.66] |
| MedGemma CausalDDx-v1 | 65.65 [59.54, 71.68] | 52.07 [43.55, 61.02] | 20.59 [9.76, 35.25] | 7.14 [0.42, 21.90] |
| MedGemma CausalDDx | 82.05 [76.97, 86.59] | 71.71 [63.21, 79.19] | 41.60 [29.80, 65.96] | 31.51 [7.76, 46.22] |
| MedGemma CausalDDx-CFBind-only | 79.78 [74.33, 84.71] | 69.07 [60.20, 77.16] | 36.55 [16.52, 64.73] | 16.39 [4.55, 39.58] |
| Qwen Zero-shot | 79.12 [73.96, 83.91] | 64.49 [55.49, 73.39] | 56.30 [33.33, 67.22] | 10.92 [4.56, 57.83] |
| Qwen SFT-Only | 85.32 [80.70, 89.52] | 79.05 [71.92, 85.15] | 52.10 [37.55, 69.41] | 38.24 [13.93, 52.75] |
| Qwen Outcome-GRPO | 86.69 [82.42, 90.59] | 79.52 [72.36, 85.69] | 52.52 [43.44, 73.90] | 42.86 [31.00, 58.62] |
| Qwen Occlusion-GRPO | 88.18 [84.12, 91.79] | 81.12 [74.12, 87.12] | 66.39 [46.61, 79.15] | 46.64 [34.94, 67.80] |
| Qwen CausalDDx-GRPO-only | 86.04 [81.55, 90.15] | 79.08 [71.84, 85.32] | 54.20 [37.96, 71.15] | 39.50 [27.39, 57.14] |
| Qwen CausalDDx-v1 | 82.82 [77.87, 87.33] | 76.01 [68.58, 82.42] | 46.64 [30.52, 67.80] | 28.99 [8.90, 47.88] |
| Qwen CausalDDx | 86.39 [81.91, 90.43] | 79.82 [72.73, 85.93] | 55.88 [35.43, 72.50] | 35.71 [25.45, 57.71] |
| Qwen CausalDDx-CFBind-only | 86.75 [82.42, 90.64] | 80.04 [73.12, 85.99] | 55.46 [41.95, 73.88] | 43.28 [29.88, 57.38] |

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 30 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 85.50 [82.14, 88.75] | 32.96 [28.17, 38.03] | 0.5650 [0.5168, 0.6141] |
| MedGemma SFT-Only | 0 | 355 | 90.60 [90.00, 92.62] | 95.73 [95.00, 97.48] | 11.47 [8.70, 14.42] | 32.96 [28.17, 38.03] | 0.2343 [0.1935, 0.2774] |
| MedGemma Outcome-GRPO | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 33.77 [29.08, 38.63] | 32.96 [28.17, 38.03] | 0.2252 [0.1846, 0.2687] |
| MedGemma Occlusion-GRPO | 6 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 35.21 [30.85, 39.77] | 32.96 [28.17, 38.03] | 0.1998 [0.1643, 0.2371] |
| MedGemma CausalDDx-GRPO-only | 0 | 354 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 34.00 [29.30, 38.93] | 32.96 [28.17, 38.03] | 0.2306 [0.1892, 0.2741] |
| MedGemma CausalDDx-v1 | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 1.69 [0.56, 3.10] | 32.96 [28.17, 38.03] | 0.3127 [0.2648, 0.3606] |
| MedGemma CausalDDx | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.46] | 34.71 [30.07, 39.57] | 32.96 [28.17, 38.03] | 0.2023 [0.1637, 0.2430] |
| MedGemma CausalDDx-CFBind-only | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 27.41 [22.92, 32.04] | 32.96 [28.17, 38.03] | 0.2251 [0.1842, 0.2684] |
| Qwen Zero-shot | 27 | 355 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.48] | 53.76 [48.78, 58.71] | 32.96 [28.17, 38.03] | 0.2805 [0.2370, 0.3268] |
| Qwen SFT-Only | 0 | 355 | 90.60 [90.00, 92.66] | 95.73 [95.00, 97.48] | 37.60 [34.07, 41.14] | 32.96 [28.17, 38.03] | 0.1439 [0.1196, 0.1700] |
| Qwen Outcome-GRPO | 0 | 355 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.48] | 31.53 [27.24, 35.99] | 32.96 [28.17, 38.03] | 0.1522 [0.1193, 0.1873] |
| Qwen Occlusion-GRPO | 7 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 32.32 [27.93, 36.80] | 32.96 [28.17, 38.03] | 0.1493 [0.1166, 0.1843] |
| Qwen CausalDDx-GRPO-only | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 35.35 [30.90, 39.92] | 32.96 [28.17, 38.03] | 0.1648 [0.1307, 0.2009] |
| Qwen CausalDDx-v1 | 0 | 355 | 90.60 [90.00, 92.47] | 95.73 [95.00, 97.48] | 24.22 [20.44, 28.12] | 32.96 [28.17, 38.03] | 0.1737 [0.1396, 0.2107] |
| Qwen CausalDDx | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.50] | 29.58 [25.18, 34.05] | 32.96 [28.17, 38.03] | 0.1554 [0.1209, 0.1924] |
| Qwen CausalDDx-CFBind-only | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.50] | 28.31 [23.99, 32.74] | 32.96 [28.17, 38.03] | 0.1580 [0.1230, 0.1955] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -16.63 [-22.85, -10.25] | -18.91 [-27.39, -10.17] | -32.77 [-49.38, -5.51] | -23.53 [-42.92, -6.87] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-GRPO | -18.02 [-23.77, -12.13] | -20.16 [-27.98, -12.08] | -36.13 [-50.85, -20.00] | -37.82 [-50.60, -18.03] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | -16.82 [-22.69, -10.78] | -18.47 [-26.86, -9.98] | -36.55 [-52.42, -17.65] | -35.29 [-49.79, -4.70] |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | -0.22 [-2.12, +1.66] | +0.73 [-1.77, +3.24] | -11.76 [-22.27, +17.72] | +0.84 [-16.74, +9.36] |
| MedGemma CausalDDx | MedGemma Occlusion-GRPO | -1.61 [-4.51, +1.21] | -0.51 [-4.09, +3.01] | -15.13 [-26.58, +5.69] | -13.45 [-37.60, +4.60] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | -0.41 [-2.18, +1.22] | +1.17 [-1.20, +3.59] | -15.55 [-27.31, +3.91] | -10.92 [-23.91, +2.12] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | -2.50 [-4.22, -0.88] | -1.92 [-3.93, +0.06] | -16.81 [-25.21, +1.68] | -14.29 [-25.21, -3.08] |
| MedGemma CausalDDx-CFBind-only | MedGemma Occlusion-GRPO | -3.89 [-7.45, -0.42] | -3.16 [-6.95, +0.65] | -20.17 [-39.91, +6.22] | -28.57 [-43.44, -3.21] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | -2.68 [-5.02, -0.47] | -1.48 [-3.93, +1.02] | -20.59 [-37.44, +2.45] | -26.05 [-36.82, -1.65] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | -2.28 [-4.46, -0.15] | -2.65 [-5.27, -0.05] | -5.04 [-25.32, +13.83] | -15.13 [-23.68, +1.65] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -3.87 [-6.16, -1.73] | -3.51 [-6.36, -0.76] | -5.88 [-24.10, +2.58] | -13.87 [-34.09, +1.25] |
| Qwen CausalDDx-v1 | Qwen Occlusion-GRPO | -5.36 [-8.10, -2.95] | -5.11 [-8.38, -1.99] | -19.75 [-33.90, -2.53] | -17.65 [-38.96, +1.79] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | -3.22 [-5.45, -1.16] | -3.07 [-5.86, -0.29] | -7.56 [-22.13, +7.11] | -10.50 [-28.92, +6.36] |
| Qwen CausalDDx | Qwen Outcome-GRPO | -0.31 [-1.45, +0.85] | +0.29 [-1.04, +1.65] | +3.36 [-13.30, +12.60] | -7.14 [-15.65, +5.56] |
| Qwen CausalDDx | Qwen Occlusion-GRPO | -1.80 [-3.16, -0.54] | -1.30 [-3.15, +0.48] | -10.50 [-20.25, +1.32] | -10.92 [-20.85, +0.87] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | +0.35 [-0.99, +1.79] | +0.73 [-1.14, +2.66] | +1.68 [-11.86, +13.81] | -3.78 [-13.17, +10.32] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | +0.06 [-0.93, +1.03] | +0.52 [-0.81, +1.98] | +2.94 [-11.87, +9.17] | +0.42 [-8.90, +6.87] |
| Qwen CausalDDx-CFBind-only | Qwen Occlusion-GRPO | -1.43 [-2.84, -0.17] | -1.08 [-3.07, +0.94] | -10.92 [-20.73, +3.43] | -3.36 [-16.88, +7.11] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | +0.71 [-0.61, +2.12] | +0.96 [-0.91, +2.89] | +1.26 [-9.52, +14.40] | +3.78 [-5.76, +14.66] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | +0.36 [-0.57, +1.33] | +0.23 [-1.19, +1.69] | -0.42 [-9.50, +12.55] | +7.56 [-4.53, +15.45] |

#### Derm7pt melanoma alone versus all other options · 395 observations in 395 clusters

The panel contains 101 positive and 294 other references.

Melanoma alone is the positive class in this sensitivity analysis.

| Policy | AUROC | AUPRC | Spec. 90 | Spec. 95 |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 53.06 [46.04, 60.00] | 34.49 [26.69, 43.74] | 4.08 [1.02, 13.20] | 1.70 [0.34, 5.21] |
| MedGemma SFT-Only | 84.56 [80.13, 88.65] | 67.10 [57.90, 76.07] | 57.14 [36.30, 73.38] | 36.73 [29.73, 58.33] |
| MedGemma Outcome-GRPO | 83.28 [78.68, 87.68] | 65.34 [56.01, 74.57] | 61.56 [41.66, 69.47] | 41.84 [7.02, 63.12] |
| MedGemma Occlusion-GRPO | 82.40 [77.86, 86.74] | 65.04 [55.96, 73.87] | 56.12 [38.36, 66.00] | 38.78 [28.47, 55.78] |
| MedGemma CausalDDx-GRPO-only | 84.07 [79.73, 88.20] | 66.02 [56.83, 74.92] | 62.24 [51.75, 71.13] | 55.10 [14.43, 64.01] |
| MedGemma CausalDDx-v1 | 63.69 [57.21, 70.05] | 42.32 [33.82, 51.71] | 15.65 [6.56, 31.14] | 6.80 [0.00, 18.00] |
| MedGemma CausalDDx | 83.09 [78.39, 87.49] | 65.64 [56.39, 74.45] | 59.52 [37.97, 67.61] | 38.44 [11.03, 60.27] |
| MedGemma CausalDDx-CFBind-only | 82.41 [77.59, 87.04] | 64.45 [54.88, 73.72] | 53.74 [36.82, 68.75] | 37.76 [3.99, 56.27] |
| Qwen Zero-shot | 77.30 [71.38, 82.89] | 58.52 [48.69, 68.89] | 35.37 [10.92, 51.39] | 11.90 [6.93, 37.33] |
| Qwen SFT-Only | 85.18 [80.54, 89.50] | 74.50 [66.67, 81.69] | 53.06 [36.96, 68.60] | 40.82 [13.67, 54.97] |
| Qwen Outcome-GRPO | 85.94 [81.37, 90.13] | 74.07 [65.78, 81.58] | 54.42 [41.44, 71.62] | 43.54 [8.42, 58.94] |
| Qwen Occlusion-GRPO | 87.77 [83.58, 91.59] | 76.02 [68.09, 83.28] | 71.43 [44.63, 78.47] | 46.60 [14.48, 71.58] |
| Qwen CausalDDx-GRPO-only | 86.12 [81.49, 90.33] | 74.31 [65.96, 82.02] | 58.84 [35.31, 71.80] | 36.05 [8.45, 60.07] |
| Qwen CausalDDx-v1 | 84.74 [80.06, 89.06] | 73.14 [64.90, 80.58] | 49.32 [35.92, 69.26] | 36.73 [24.91, 53.60] |
| Qwen CausalDDx | 85.55 [80.88, 89.89] | 73.32 [64.76, 81.35] | 52.72 [34.98, 70.29] | 36.73 [10.78, 55.36] |
| Qwen CausalDDx-CFBind-only | 85.31 [80.67, 89.57] | 73.36 [65.04, 80.91] | 55.44 [42.12, 69.67] | 44.90 [14.84, 57.09] |

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 33 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.98] | 8.01 [5.82, 10.37] | 25.57 [21.51, 30.13] | 0.2435 [0.2052, 0.2847] |
| MedGemma SFT-Only | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.98] | 9.38 [7.10, 11.76] | 25.57 [21.51, 30.13] | 0.1859 [0.1509, 0.2229] |
| MedGemma Outcome-GRPO | 0 | 395 | 90.10 [90.00, 92.94] | 95.05 [95.00, 97.98] | 29.46 [25.15, 33.87] | 25.57 [21.51, 30.13] | 0.2071 [0.1692, 0.2458] |
| MedGemma Occlusion-GRPO | 6 | 395 | 90.10 [90.00, 92.98] | 95.05 [95.00, 97.98] | 28.51 [24.73, 32.49] | 25.57 [21.51, 30.13] | 0.1868 [0.1537, 0.2209] |
| MedGemma CausalDDx-GRPO-only | 0 | 395 | 90.10 [90.00, 93.02] | 95.05 [95.00, 97.98] | 30.04 [25.77, 34.54] | 25.57 [21.51, 30.13] | 0.2124 [0.1740, 0.2523] |
| MedGemma CausalDDx-v1 | 0 | 363 | 90.10 [90.00, 93.00] | 95.05 [95.00, 98.00] | 1.52 [0.51, 2.78] | 25.57 [21.51, 30.13] | 0.2405 [0.2000, 0.2835] |
| MedGemma CausalDDx | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.96] | 30.26 [26.00, 34.71] | 25.57 [21.51, 30.13] | 0.2029 [0.1655, 0.2410] |
| MedGemma CausalDDx-CFBind-only | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.98] | 24.61 [20.51, 28.89] | 25.57 [21.51, 30.13] | 0.1951 [0.1569, 0.2335] |
| Qwen Zero-shot | 33 | 395 | 90.10 [90.00, 93.00] | 95.05 [95.00, 97.98] | 42.28 [37.76, 46.89] | 25.57 [21.51, 30.13] | 0.2807 [0.2383, 0.3236] |
| Qwen SFT-Only | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.98] | 33.00 [29.96, 36.10] | 25.57 [21.51, 30.13] | 0.1325 [0.1112, 0.1544] |
| Qwen Outcome-GRPO | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 98.00] | 25.46 [21.67, 29.31] | 25.57 [21.51, 30.13] | 0.1421 [0.1124, 0.1731] |
| Qwen Occlusion-GRPO | 7 | 395 | 90.10 [90.00, 93.00] | 95.05 [95.00, 97.98] | 26.80 [22.89, 30.80] | 25.57 [21.51, 30.13] | 0.1408 [0.1111, 0.1712] |
| Qwen CausalDDx-GRPO-only | 0 | 395 | 90.10 [90.00, 92.94] | 95.05 [95.00, 98.00] | 28.79 [24.77, 32.80] | 25.57 [21.51, 30.13] | 0.1463 [0.1163, 0.1777] |
| Qwen CausalDDx-v1 | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.98] | 21.60 [18.23, 25.12] | 25.57 [21.51, 30.13] | 0.1417 [0.1124, 0.1729] |
| Qwen CausalDDx | 0 | 395 | 90.10 [90.00, 93.04] | 95.05 [95.00, 97.98] | 25.01 [21.11, 29.04] | 25.57 [21.51, 30.13] | 0.1476 [0.1163, 0.1808] |
| Qwen CausalDDx-CFBind-only | 0 | 395 | 90.10 [90.00, 93.00] | 95.05 [95.00, 97.98] | 21.60 [17.87, 25.39] | 25.57 [21.51, 30.13] | 0.1446 [0.1133, 0.1782] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -19.59 [-25.86, -13.52] | -23.02 [-32.66, -13.10] | -45.92 [-54.36, -25.69] | -35.03 [-54.96, -2.33] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-GRPO | -18.71 [-24.58, -12.94] | -22.72 [-31.58, -13.33] | -40.48 [-49.17, -20.28] | -31.97 [-46.50, -18.81] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | -20.38 [-26.24, -14.63] | -23.70 [-32.66, -14.51] | -46.60 [-55.67, -29.79] | -48.30 [-56.03, -13.76] |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | -0.19 [-2.00, +1.57] | +0.30 [-3.28, +3.69] | -2.04 [-18.79, +7.57] | -3.40 [-21.14, +15.18] |
| MedGemma CausalDDx | MedGemma Occlusion-GRPO | +0.69 [-2.05, +3.39] | +0.59 [-3.10, +4.41] | +3.40 [-12.89, +17.71] | -0.34 [-27.50, +19.02] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | -0.98 [-2.69, +0.57] | -0.38 [-2.79, +2.03] | -2.72 [-20.60, +4.36] | -16.67 [-31.35, +3.69] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | -0.86 [-2.49, +0.65] | -0.89 [-4.25, +2.30] | -7.82 [-18.39, +4.39] | -4.08 [-22.11, +2.34] |
| MedGemma CausalDDx-CFBind-only | MedGemma Occlusion-GRPO | +0.02 [-3.28, +3.30] | -0.60 [-4.99, +4.01] | -2.38 [-17.18, +19.72] | -1.02 [-37.01, +17.42] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | -1.65 [-3.99, +0.47] | -1.57 [-4.38, +1.25] | -8.50 [-23.18, +5.56] | -17.35 [-45.18, +1.04] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | -0.68 [-2.75, +1.41] | -1.19 [-4.07, +1.77] | -5.78 [-18.57, +14.53] | -0.68 [-18.94, +13.31] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -1.20 [-3.10, +0.63] | -0.92 [-3.93, +2.01] | -5.10 [-18.98, +8.83] | -6.80 [-20.46, +17.69] |
| Qwen CausalDDx-v1 | Qwen Occlusion-GRPO | -3.03 [-5.33, -0.94] | -2.88 [-6.60, +0.86] | -22.11 [-28.96, +6.12] | -9.86 [-25.34, +12.91] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | -1.38 [-3.47, +0.64] | -1.17 [-4.93, +2.75] | -9.52 [-18.92, +11.11] | +0.68 [-21.14, +18.39] |
| Qwen CausalDDx | Qwen Outcome-GRPO | -0.39 [-1.65, +0.85] | -0.75 [-2.63, +1.13] | -1.70 [-15.67, +7.02] | -6.80 [-16.05, +4.86] |
| Qwen CausalDDx | Qwen Occlusion-GRPO | -2.23 [-3.65, -0.87] | -2.71 [-5.15, -0.26] | -18.71 [-23.39, +1.75] | -9.86 [-20.33, +2.41] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | -0.57 [-2.07, +0.96] | -0.99 [-3.69, +1.76] | -6.12 [-15.81, +9.24] | +0.68 [-16.27, +10.99] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | -0.63 [-1.56, +0.22] | -0.71 [-2.47, +1.10] | +1.02 [-12.05, +6.16] | +1.36 [-7.85, +7.00] |
| Qwen CausalDDx-CFBind-only | Qwen Occlusion-GRPO | -2.47 [-3.87, -1.17] | -2.67 [-5.45, +0.13] | -15.99 [-21.64, +4.07] | -1.70 [-17.06, +5.56] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | -0.81 [-1.94, +0.27] | -0.95 [-3.56, +1.69] | -3.40 [-11.19, +10.58] | +8.84 [-7.17, +14.24] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | -0.24 [-1.47, +0.95] | +0.04 [-2.15, +2.45] | +2.72 [-8.82, +14.14] | +8.16 [-5.37, +16.11] |

### Negative evidence and eligibility

#### Absent major criteria · all · N = 241

| Policy | Exact diagnosis | Called benign | Called malignant | Unresolved |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 15.77 [11.20, 20.33] | 12.03 [8.30, 16.18] | 85.48 [80.91, 89.63] | 2.49 [0.83, 4.56] |
| MedGemma SFT-Only | 75.52 [70.12, 80.91] | 82.16 [77.18, 87.14] | 12.03 [7.88, 16.18] | 5.81 [2.90, 8.71] |
| MedGemma Outcome-GRPO | 78.01 [72.61, 82.99] | 76.76 [71.37, 81.74] | 14.52 [10.37, 19.09] | 8.71 [5.39, 12.45] |
| MedGemma Occlusion-GRPO | 77.59 [72.20, 82.57] | 73.44 [67.63, 78.84] | 16.18 [11.62, 20.75] | 10.37 [6.64, 14.52] |
| MedGemma CausalDDx-GRPO-only | 78.42 [73.03, 83.40] | 74.27 [68.88, 79.67] | 14.11 [9.96, 18.67] | 11.62 [7.88, 15.77] |
| MedGemma CausalDDx-v1 | 75.10 [69.71, 80.50] | 60.58 [54.36, 66.80] | 18.67 [13.69, 23.65] | 20.75 [15.77, 26.14] |
| MedGemma CausalDDx | 76.35 [70.95, 81.33] | 69.71 [63.90, 75.52] | 18.26 [13.28, 23.24] | 12.03 [7.88, 16.18] |
| MedGemma CausalDDx-CFBind-only | 77.59 [72.20, 82.57] | 76.76 [71.37, 82.16] | 14.11 [9.96, 18.67] | 9.13 [5.81, 12.86] |
| Qwen Zero-shot | 48.55 [42.32, 54.77] | 51.45 [45.23, 57.68] | 36.10 [30.29, 42.32] | 12.45 [8.30, 17.01] |
| Qwen SFT-Only | 77.18 [71.78, 82.57] | 82.99 [78.42, 87.55] | 12.45 [8.30, 16.60] | 4.56 [2.07, 7.47] |
| Qwen Outcome-GRPO | 80.50 [75.52, 85.48] | 74.27 [68.88, 79.67] | 13.69 [9.54, 18.26] | 12.03 [8.30, 16.18] |
| Qwen Occlusion-GRPO | 80.50 [75.52, 85.48] | 73.86 [68.05, 79.25] | 15.35 [10.79, 19.92] | 10.79 [7.05, 14.94] |
| Qwen CausalDDx-GRPO-only | 81.33 [76.35, 85.89] | 68.05 [62.24, 73.86] | 15.77 [11.20, 20.33] | 16.18 [11.62, 21.16] |
| Qwen CausalDDx-v1 | 77.59 [72.20, 82.99] | 66.80 [60.58, 72.61] | 18.67 [13.69, 23.65] | 14.52 [10.37, 19.09] |
| Qwen CausalDDx | 80.50 [75.52, 85.48] | 73.86 [68.05, 79.25] | 12.03 [7.88, 16.18] | 14.11 [9.96, 18.67] |
| Qwen CausalDDx-CFBind-only | 81.33 [76.35, 86.31] | 73.44 [67.63, 78.84] | 12.86 [8.71, 17.43] | 13.69 [9.54, 18.26] |

| Policy | Control | Δ exact | Δ benign call | Δ malignant call | Δ unresolved |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -2.90 [-7.88, +2.07] | -16.18 [-21.16, -11.20] | +4.15 [+1.24, +7.05] | +12.03 [+7.88, +16.60] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-GRPO | -2.49 [-7.05, +2.07] | -12.86 [-17.43, -8.30] | +2.49 [+0.41, +4.98] | +10.37 [+6.22, +14.52] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | -3.32 [-7.88, +1.24] | -13.69 [-18.26, -9.54] | +4.56 [+1.66, +7.47] | +9.13 [+4.98, +13.69] |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | -1.66 [-5.39, +2.07] | -7.05 [-10.79, -3.73] | +3.73 [+0.83, +6.64] | +3.32 [+0.41, +6.22] |
| MedGemma CausalDDx | MedGemma Occlusion-GRPO | -1.24 [-4.98, +2.49] | -3.73 [-7.05, -0.41] | +2.07 [+0.00, +4.15] | +1.66 [-1.24, +4.56] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | -2.07 [-5.39, +0.83] | -4.56 [-7.47, -1.66] | +4.15 [+1.66, +6.64] | +0.41 [-2.49, +3.32] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | -0.41 [-2.90, +2.07] | +0.00 [-2.07, +2.07] | -0.41 [-2.07, +0.83] | +0.41 [-1.24, +2.07] |
| MedGemma CausalDDx-CFBind-only | MedGemma Occlusion-GRPO | +0.00 [-3.32, +3.32] | +3.32 [+0.41, +6.22] | -2.07 [-4.98, +0.41] | -1.24 [-3.73, +1.24] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | -0.83 [-3.32, +1.66] | +2.49 [+0.41, +4.98] | +0.00 [-2.07, +2.07] | -2.49 [-4.98, -0.41] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | +1.24 [-2.07, +4.56] | +7.05 [+3.73, +10.37] | -4.15 [-7.05, -1.66] | -2.90 [-5.81, +0.00] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -2.90 [-7.47, +1.66] | -7.47 [-11.62, -3.32] | +4.98 [+2.07, +8.30] | +2.49 [-0.83, +5.81] |
| Qwen CausalDDx-v1 | Qwen Occlusion-GRPO | -2.90 [-7.05, +1.24] | -7.05 [-10.79, -3.73] | +3.32 [+0.41, +6.64] | +3.73 [+0.83, +6.64] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | -3.73 [-7.88, +0.41] | -1.24 [-4.56, +2.49] | +2.90 [+0.00, +6.22] | -1.66 [-4.98, +1.66] |
| Qwen CausalDDx | Qwen Outcome-GRPO | +0.00 [-2.49, +2.49] | -0.41 [-2.90, +2.07] | -1.66 [-3.73, +0.00] | +2.07 [-0.41, +4.98] |
| Qwen CausalDDx | Qwen Occlusion-GRPO | +0.00 [-3.32, +3.32] | +0.00 [-2.90, +2.90] | -3.32 [-5.81, -0.83] | +3.32 [+0.83, +6.22] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | -0.83 [-4.15, +2.49] | +5.81 [+2.90, +9.13] | -3.73 [-6.22, -1.66] | -2.07 [-4.56, +0.00] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | +0.83 [-1.24, +3.32] | -0.83 [-3.32, +1.24] | -0.83 [-2.07, +0.00] | +1.66 [-0.41, +4.15] |
| Qwen CausalDDx-CFBind-only | Qwen Occlusion-GRPO | +0.83 [-1.66, +3.32] | -0.41 [-2.49, +1.66] | -2.49 [-4.56, -0.83] | +2.90 [+0.83, +5.39] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | +0.00 [-2.90, +2.90] | +5.39 [+2.49, +8.30] | -2.90 [-5.39, -0.83] | -2.49 [-4.98, -0.41] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | +0.83 [-1.24, +3.32] | -0.41 [-2.49, +1.24] | +0.83 [-1.24, +2.90] | -0.41 [-2.07, +1.24] |

#### Absent major criteria · benign · N = 182

| Policy | Exact diagnosis | Called benign | Called malignant | Unresolved |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 13.19 [8.24, 18.13] | 13.19 [8.24, 18.13] | 84.62 [79.12, 89.56] | 2.20 [0.55, 4.40] |
| MedGemma SFT-Only | 89.01 [84.07, 93.41] | 93.41 [89.56, 96.70] | 4.95 [2.20, 8.24] | 1.65 [0.00, 3.85] |
| MedGemma Outcome-GRPO | 87.36 [82.42, 91.76] | 90.11 [85.71, 93.96] | 7.69 [3.85, 12.09] | 2.20 [0.55, 4.40] |
| MedGemma Occlusion-GRPO | 85.16 [79.67, 90.11] | 89.01 [84.07, 93.41] | 7.14 [3.85, 10.99] | 3.85 [1.10, 7.14] |
| MedGemma CausalDDx-GRPO-only | 86.26 [81.32, 91.21] | 89.01 [84.07, 93.41] | 7.14 [3.85, 10.99] | 3.85 [1.10, 6.59] |
| MedGemma CausalDDx-v1 | 75.82 [69.23, 81.87] | 77.47 [71.43, 83.52] | 10.44 [6.04, 15.38] | 12.09 [7.69, 17.03] |
| MedGemma CausalDDx | 82.97 [77.47, 88.46] | 85.71 [80.77, 90.66] | 9.34 [5.49, 13.74] | 4.95 [2.20, 8.24] |
| MedGemma CausalDDx-CFBind-only | 87.36 [82.42, 91.76] | 90.11 [85.71, 94.51] | 7.69 [3.85, 12.09] | 2.20 [0.55, 4.40] |
| Qwen Zero-shot | 52.75 [45.60, 59.89] | 59.34 [52.20, 66.48] | 31.32 [24.73, 37.91] | 9.34 [5.49, 13.74] |
| Qwen SFT-Only | 90.11 [85.71, 94.51] | 94.51 [91.21, 97.80] | 4.95 [2.20, 8.24] | 0.55 [0.00, 1.65] |
| Qwen Outcome-GRPO | 86.81 [81.87, 91.76] | 90.66 [86.26, 94.51] | 6.04 [2.75, 9.89] | 3.30 [1.10, 6.04] |
| Qwen Occlusion-GRPO | 86.26 [81.32, 91.21] | 90.11 [85.71, 94.51] | 7.14 [3.85, 10.99] | 2.75 [0.55, 5.49] |
| Qwen CausalDDx-GRPO-only | 83.52 [78.02, 88.46] | 87.36 [82.42, 91.76] | 8.79 [4.95, 13.19] | 3.85 [1.10, 7.14] |
| Qwen CausalDDx-v1 | 80.22 [74.18, 85.71] | 84.07 [78.57, 89.56] | 10.99 [6.59, 15.93] | 4.95 [2.20, 8.24] |
| Qwen CausalDDx | 87.36 [82.42, 91.76] | 91.21 [86.81, 95.05] | 5.49 [2.20, 8.79] | 3.30 [1.10, 6.04] |
| Qwen CausalDDx-CFBind-only | 87.36 [82.42, 92.31] | 91.21 [86.81, 95.05] | 5.49 [2.20, 8.79] | 3.30 [1.10, 6.04] |

| Policy | Control | Δ exact | Δ benign call | Δ malignant call | Δ unresolved |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -11.54 [-17.03, -6.59] | -12.64 [-18.13, -7.69] | +2.75 [-0.55, +6.04] | +9.89 [+6.04, +14.29] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-GRPO | -9.34 [-14.29, -4.95] | -11.54 [-17.03, -6.59] | +3.30 [+1.10, +6.04] | +8.24 [+3.85, +13.19] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | -10.44 [-14.84, -6.59] | -11.54 [-16.48, -7.14] | +3.30 [+0.55, +6.59] | +8.24 [+4.40, +12.64] |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | -4.40 [-8.24, -0.55] | -4.40 [-8.24, -1.10] | +1.65 [-1.10, +4.40] | +2.75 [+0.55, +5.49] |
| MedGemma CausalDDx | MedGemma Occlusion-GRPO | -2.20 [-6.04, +1.65] | -3.30 [-7.14, +0.55] | +2.20 [+0.00, +4.95] | +1.10 [-1.65, +3.85] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | -3.30 [-6.04, -1.10] | -3.30 [-6.04, -1.10] | +2.20 [+0.55, +4.40] | +1.10 [-1.10, +3.30] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | +0.00 [-2.20, +2.20] | +0.00 [-1.65, +1.65] | +0.00 [-1.65, +1.65] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-CFBind-only | MedGemma Occlusion-GRPO | +2.20 [-0.55, +5.49] | +1.10 [-1.65, +4.40] | +0.55 [-1.65, +2.75] | -1.65 [-3.85, +0.00] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | +1.10 [-1.65, +3.85] | +1.10 [-1.10, +3.30] | +0.55 [-1.10, +2.75] | -1.65 [-3.85, +0.00] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | +4.40 [+1.10, +7.69] | +4.40 [+1.10, +7.69] | -1.65 [-4.40, +0.55] | -2.75 [-5.49, -0.55] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -6.59 [-10.44, -2.75] | -6.59 [-10.44, -2.75] | +4.95 [+2.20, +8.24] | +1.65 [-0.55, +4.40] |
| Qwen CausalDDx-v1 | Qwen Occlusion-GRPO | -6.04 [-9.89, -2.20] | -6.04 [-9.89, -2.20] | +3.85 [+1.10, +7.14] | +2.20 [+0.55, +4.40] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | -3.30 [-7.14, +0.55] | -3.30 [-7.14, +0.55] | +2.20 [-0.55, +5.49] | +1.10 [-1.65, +3.85] |
| Qwen CausalDDx | Qwen Outcome-GRPO | +0.55 [+0.00, +1.65] | +0.55 [+0.00, +1.65] | -0.55 [-2.75, +1.10] | +0.00 [-1.65, +1.65] |
| Qwen CausalDDx | Qwen Occlusion-GRPO | +1.10 [-1.10, +3.30] | +1.10 [-1.10, +3.30] | -1.65 [-4.40, +0.55] | +0.55 [+0.00, +1.65] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | +3.85 [+1.10, +7.14] | +3.85 [+1.10, +7.14] | -3.30 [-6.04, -1.10] | -0.55 [-1.65, +0.00] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | +0.55 [+0.00, +1.65] | +0.55 [+0.00, +1.65] | -0.55 [-1.65, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx-CFBind-only | Qwen Occlusion-GRPO | +1.10 [+0.00, +2.75] | +1.10 [+0.00, +2.75] | -1.65 [-3.85, +0.00] | +0.55 [+0.00, +1.65] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | +3.85 [+1.10, +7.14] | +3.85 [+1.10, +7.14] | -3.30 [-6.59, -0.55] | -0.55 [-2.75, +1.10] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | +0.00 [-1.65, +1.65] | +0.00 [-1.65, +1.65] | +0.00 [-2.20, +2.20] | +0.00 [-1.65, +1.65] |

#### Absent major criteria · malignant · N = 25

| Policy | Exact diagnosis | Called benign | Called malignant | Unresolved |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 56.00 [36.00, 76.00] | 0.00 [0.00, 0.00] | 92.00 [80.00, 100.00] | 8.00 [0.00, 20.00] |
| MedGemma SFT-Only | 44.00 [24.00, 64.00] | 32.00 [16.00, 52.00] | 60.00 [40.00, 80.00] | 8.00 [0.00, 20.00] |
| MedGemma Outcome-GRPO | 56.00 [36.00, 76.00] | 24.00 [8.00, 40.00] | 68.00 [48.00, 84.00] | 8.00 [0.00, 20.00] |
| MedGemma Occlusion-GRPO | 64.00 [44.00, 84.00] | 16.00 [4.00, 32.00] | 76.00 [60.00, 92.00] | 8.00 [0.00, 20.00] |
| MedGemma CausalDDx-GRPO-only | 52.00 [32.00, 72.00] | 24.00 [8.00, 40.00] | 68.00 [48.00, 84.00] | 8.00 [0.00, 20.00] |
| MedGemma CausalDDx-v1 | 68.00 [48.00, 84.00] | 12.00 [0.00, 24.00] | 80.00 [64.00, 92.00] | 8.00 [0.00, 20.00] |
| MedGemma CausalDDx | 60.00 [40.00, 80.00] | 16.00 [4.00, 32.00] | 76.00 [60.00, 92.00] | 8.00 [0.00, 20.00] |
| MedGemma CausalDDx-CFBind-only | 48.00 [28.00, 68.00] | 28.00 [12.00, 48.00] | 64.00 [44.00, 84.00] | 8.00 [0.00, 20.00] |
| Qwen Zero-shot | 64.00 [44.00, 80.00] | 12.00 [0.00, 28.00] | 84.00 [68.00, 96.00] | 4.00 [0.00, 12.00] |
| Qwen SFT-Only | 56.00 [36.00, 76.00] | 20.00 [4.00, 36.00] | 72.00 [52.00, 88.00] | 8.00 [0.00, 20.00] |
| Qwen Outcome-GRPO | 64.00 [44.00, 84.00] | 16.00 [4.00, 32.00] | 72.00 [52.00, 88.00] | 12.00 [0.00, 24.00] |
| Qwen Occlusion-GRPO | 72.00 [52.00, 88.00] | 16.00 [4.00, 32.00] | 76.00 [60.00, 92.00] | 8.00 [0.00, 20.00] |
| Qwen CausalDDx-GRPO-only | 68.00 [48.00, 84.00] | 8.00 [0.00, 20.00] | 72.00 [52.00, 88.00] | 20.00 [4.00, 36.00] |
| Qwen CausalDDx-v1 | 68.00 [48.00, 84.00] | 8.00 [0.00, 20.00] | 84.00 [68.00, 96.00] | 8.00 [0.00, 20.00] |
| Qwen CausalDDx | 52.00 [32.00, 72.00] | 12.00 [0.00, 24.00] | 64.00 [44.00, 84.00] | 24.00 [8.00, 40.00] |
| Qwen CausalDDx-CFBind-only | 60.00 [40.00, 80.00] | 12.00 [0.00, 24.00] | 68.00 [48.00, 84.00] | 20.00 [4.00, 36.00] |

| Policy | Control | Δ exact | Δ benign call | Δ malignant call | Δ unresolved |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | +12.00 [+0.00, +24.10] | -12.00 [-24.10, +0.00] | +12.00 [+0.00, +24.10] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-GRPO | +4.00 [+0.00, +12.00] | -4.00 [-12.00, +0.00] | +4.00 [+0.00, +12.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | +16.00 [+4.00, +32.00] | -12.00 [-24.10, +0.00] | +12.00 [+0.00, +24.10] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | +4.00 [-8.00, +20.00] | -8.00 [-20.00, +0.00] | +8.00 [+0.00, +20.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx | MedGemma Occlusion-GRPO | -4.00 [-12.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | +8.00 [+0.00, +20.00] | -8.00 [-20.00, +0.00] | +8.00 [+0.00, +20.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | -8.00 [-20.00, +0.00] | +4.00 [+0.00, +12.00] | -4.00 [-12.00, +0.00] | +0.00 [-12.00, +12.00] |
| MedGemma CausalDDx-CFBind-only | MedGemma Occlusion-GRPO | -16.00 [-32.00, -4.00] | +12.00 [+0.00, +24.00] | -12.00 [-24.00, +0.00] | +0.00 [-12.00, +12.00] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | -4.00 [-12.00, +0.00] | +4.00 [+0.00, +12.00] | -4.00 [-12.00, +0.00] | +0.00 [-12.00, +12.00] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | -12.00 [-24.00, +0.00] | +12.00 [+0.00, +24.00] | -12.00 [-24.00, +0.00] | +0.00 [-12.00, +12.00] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | +4.00 [-12.00, +20.00] | -8.00 [-20.00, +0.00] | +12.00 [+0.00, +24.00] | -4.00 [-16.00, +8.00] |
| Qwen CausalDDx-v1 | Qwen Occlusion-GRPO | -4.00 [-20.00, +12.00] | -8.00 [-20.00, +0.00] | +8.00 [+0.00, +20.00] | +0.00 [-12.00, +12.00] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | +0.00 [-20.00, +20.00] | +0.00 [-12.00, +12.00] | +12.00 [-4.00, +28.00] | -12.00 [-24.00, +0.00] |
| Qwen CausalDDx | Qwen Outcome-GRPO | -12.00 [-28.00, +0.00] | -4.00 [-12.00, +0.00] | -8.00 [-20.00, +0.00] | +12.00 [+0.00, +28.00] |
| Qwen CausalDDx | Qwen Occlusion-GRPO | -20.00 [-36.00, -4.00] | -4.00 [-12.00, +0.00] | -12.00 [-28.00, +0.00] | +16.00 [+4.00, +32.00] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | -16.00 [-32.00, -4.00] | +4.00 [+0.00, +12.00] | -8.00 [-20.00, +0.00] | +4.00 [+0.00, +12.00] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | -4.00 [-12.00, +0.00] | -4.00 [-12.00, +0.00] | -4.00 [-12.00, +0.00] | +8.00 [+0.00, +20.00] |
| Qwen CausalDDx-CFBind-only | Qwen Occlusion-GRPO | -12.00 [-24.00, +0.00] | -4.00 [-12.00, +0.00] | -8.00 [-20.00, +0.00] | +12.00 [+0.00, +28.00] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | -8.00 [-20.00, +0.00] | +4.00 [+0.00, +12.00] | -4.00 [-12.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | +8.00 [-8.00, +24.00] | +0.00 [+0.00, +0.00] | +4.00 [+0.00, +12.00] | -4.00 [-12.00, +0.00] |

#### Absent major criteria · mapped · N = 207

| Policy | Exact diagnosis | Called benign | Called malignant | Unresolved |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 18.36 [13.04, 23.67] | 11.59 [7.25, 15.94] | 85.51 [80.68, 90.34] | 2.90 [0.97, 5.31] |
| MedGemma SFT-Only | 83.57 [78.26, 88.41] | 85.99 [81.16, 90.82] | 11.59 [7.25, 15.94] | 2.42 [0.48, 4.83] |
| MedGemma Outcome-GRPO | 83.57 [78.26, 88.41] | 82.13 [76.81, 87.44] | 14.98 [10.14, 20.29] | 2.90 [0.97, 5.31] |
| MedGemma Occlusion-GRPO | 82.61 [77.29, 87.44] | 80.19 [74.88, 85.51] | 15.46 [10.63, 20.30] | 4.35 [1.93, 7.25] |
| MedGemma CausalDDx-GRPO-only | 82.13 [76.81, 86.96] | 81.16 [75.85, 86.47] | 14.49 [9.66, 19.32] | 4.35 [1.93, 7.25] |
| MedGemma CausalDDx-v1 | 74.88 [68.60, 80.68] | 69.57 [63.29, 75.85] | 18.84 [13.53, 24.17] | 11.59 [7.73, 16.43] |
| MedGemma CausalDDx | 80.19 [74.40, 85.51] | 77.29 [71.50, 82.62] | 17.39 [12.56, 22.71] | 5.31 [2.42, 8.70] |
| MedGemma CausalDDx-CFBind-only | 82.61 [77.29, 87.44] | 82.61 [77.29, 87.44] | 14.49 [9.66, 19.32] | 2.90 [0.97, 5.31] |
| Qwen Zero-shot | 54.11 [46.86, 60.87] | 53.62 [46.86, 60.39] | 37.68 [30.92, 44.44] | 8.70 [4.83, 12.56] |
| Qwen SFT-Only | 85.99 [81.16, 90.34] | 85.51 [80.68, 90.34] | 13.04 [8.70, 17.87] | 1.45 [0.00, 3.38] |
| Qwen Outcome-GRPO | 84.06 [78.74, 88.89] | 81.64 [76.33, 86.96] | 14.01 [9.66, 18.84] | 4.35 [1.93, 7.25] |
| Qwen Occlusion-GRPO | 84.54 [79.23, 89.37] | 81.16 [75.85, 86.47] | 15.46 [10.63, 20.77] | 3.38 [0.97, 6.28] |
| Qwen CausalDDx-GRPO-only | 81.64 [75.85, 86.96] | 77.78 [71.98, 83.57] | 16.43 [11.59, 21.74] | 5.80 [2.90, 9.18] |
| Qwen CausalDDx-v1 | 78.74 [72.95, 84.06] | 74.88 [68.60, 80.68] | 19.81 [14.49, 25.60] | 5.31 [2.42, 8.70] |
| Qwen CausalDDx | 83.09 [77.78, 87.92] | 81.64 [76.33, 86.47] | 12.56 [8.21, 17.39] | 5.80 [2.90, 9.18] |
| Qwen CausalDDx-CFBind-only | 84.06 [78.74, 88.89] | 81.64 [76.33, 86.47] | 13.04 [8.70, 17.87] | 5.31 [2.42, 8.70] |

| Policy | Control | Δ exact | Δ benign call | Δ malignant call | Δ unresolved |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -8.70 [-13.53, -3.86] | -12.56 [-17.39, -7.73] | +3.86 [+0.97, +7.25] | +8.70 [+5.31, +12.56] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-GRPO | -7.73 [-12.08, -3.38] | -10.63 [-15.46, -6.28] | +3.38 [+0.97, +6.28] | +7.25 [+3.38, +11.59] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | -7.25 [-11.59, -2.90] | -11.59 [-15.94, -7.25] | +4.35 [+1.45, +7.73] | +7.25 [+3.86, +11.11] |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | -3.38 [-7.25, +0.48] | -4.83 [-8.70, -1.45] | +2.42 [-0.48, +5.31] | +2.42 [+0.48, +4.83] |
| MedGemma CausalDDx | MedGemma Occlusion-GRPO | -2.42 [-5.80, +0.97] | -2.90 [-6.28, +0.00] | +1.93 [+0.00, +4.35] | +0.97 [-1.45, +3.38] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | -1.93 [-4.83, +0.48] | -3.86 [-6.76, -1.45] | +2.90 [+0.97, +5.31] | +0.97 [-0.97, +2.90] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | -0.97 [-3.38, +1.45] | +0.48 [-0.97, +2.42] | -0.48 [-2.42, +0.97] | +0.00 [-1.45, +1.45] |
| MedGemma CausalDDx-CFBind-only | MedGemma Occlusion-GRPO | +0.00 [-3.38, +3.38] | +2.42 [-0.48, +5.80] | -0.97 [-3.86, +1.45] | -1.45 [-3.86, +0.48] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | +0.48 [-1.93, +2.90] | +1.45 [-0.48, +3.86] | +0.00 [-1.93, +1.93] | -1.45 [-3.86, +0.48] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | +2.42 [-0.97, +5.80] | +5.31 [+2.42, +8.70] | -2.90 [-5.80, -0.48] | -2.42 [-5.31, +0.00] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -5.31 [-9.66, -1.45] | -6.76 [-10.63, -3.38] | +5.80 [+2.90, +9.18] | +0.97 [-1.93, +3.86] |
| Qwen CausalDDx-v1 | Qwen Occlusion-GRPO | -5.80 [-9.66, -1.93] | -6.28 [-10.14, -2.90] | +4.35 [+1.45, +7.73] | +1.93 [+0.00, +4.35] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | -2.90 [-6.76, +0.97] | -2.90 [-6.76, +0.48] | +3.38 [+0.00, +6.76] | -0.48 [-3.38, +2.42] |
| Qwen CausalDDx | Qwen Outcome-GRPO | -0.97 [-2.90, +0.97] | +0.00 [-1.45, +1.45] | -1.45 [-3.86, +0.48] | +1.45 [-0.48, +3.86] |
| Qwen CausalDDx | Qwen Occlusion-GRPO | -1.45 [-4.35, +1.45] | +0.48 [-1.45, +2.90] | -2.90 [-5.80, -0.48] | +2.42 [+0.48, +4.83] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | +1.45 [-1.45, +4.83] | +3.86 [+1.45, +6.76] | -3.86 [-6.76, -1.45] | +0.00 [-1.45, +1.45] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | +0.00 [-1.45, +1.45] | +0.00 [-1.45, +1.45] | -0.97 [-2.42, +0.00] | +0.97 [+0.00, +2.42] |
| Qwen CausalDDx-CFBind-only | Qwen Occlusion-GRPO | -0.48 [-2.42, +1.45] | +0.48 [-0.97, +2.42] | -2.42 [-4.83, -0.48] | +1.93 [+0.48, +3.86] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | +2.42 [-0.48, +5.31] | +3.86 [+1.45, +6.76] | -3.38 [-6.28, -0.97] | -0.48 [-2.42, +0.97] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | +0.97 [-1.45, +3.38] | +0.00 [-1.45, +1.45] | +0.48 [-1.45, +2.42] | -0.48 [-2.42, +0.97] |

#### IU-Xray studies with all explicit findings absent

| Policy | Control | Δ standard alarm | Δ leading alarm | Δ standard explicit | Δ leading explicit |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-GRPO | +0.34 [+0.00, +1.02] | -1.36 [-2.72, -0.34] | +0.34 [+0.00, +1.02] | -0.68 [-1.70, +0.00] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | +0.34 [+0.00, +1.02] | +0.00 [+0.00, +0.00] | +0.34 [+0.00, +1.02] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | -1.02 [-2.38, +0.00] | -0.68 [-1.70, +0.00] | -1.02 [-2.38, +0.00] | -0.68 [-1.70, +0.00] |
| MedGemma CausalDDx | MedGemma Occlusion-GRPO | -0.34 [-1.02, +0.00] | -1.70 [-3.40, -0.34] | -0.34 [-1.02, +0.00] | -1.02 [-2.38, +0.00] |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] |
| MedGemma CausalDDx-CFBind-only | MedGemma Occlusion-GRPO | +0.34 [+0.00, +1.02] | -1.36 [-2.72, -0.34] | +0.34 [+0.00, +1.02] | -0.68 [-1.70, +0.00] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | +0.34 [+0.00, +1.02] | +0.00 [+0.00, +0.00] | +0.34 [+0.00, +1.02] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | +0.68 [+0.00, +1.70] | +0.34 [+0.00, +1.02] | +0.68 [+0.00, +1.70] | +0.34 [+0.00, +1.02] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx-v1 | Qwen Occlusion-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx | Qwen Occlusion-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx-CFBind-only | Qwen Occlusion-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |

#### C2b · Eligibility by original policy

Start with known benign lesions lacking all three major signs. Correct risk requires a benign first diagnosis. Editable also requires a cited absence from the three manipulation candidates and an uncited control. Eligible additionally checks that the cited criterion was absent. Exact counts diagnosis matches within eligible cases.

| Policy | Benign | Correct risk | Editable | Eligible | Exact | Veil | Network | Dots or globules |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 182 | 24 | 0 | 0 | 0 | 0 | 0 | 0 |
| MedGemma SFT-Only | 182 | 170 | 34 | 23 | 23 | 0 | 6 | 17 |
| MedGemma Outcome-GRPO | 182 | 164 | 17 | 11 | 11 | 0 | 8 | 3 |
| MedGemma Occlusion-GRPO | 182 | 162 | 0 | 0 | 0 | 0 | 0 | 0 |
| MedGemma CausalDDx-GRPO-only | 182 | 162 | 156 | 156 | 152 | 155 | 1 | 0 |
| MedGemma CausalDDx-v1 | 182 | 141 | 134 | 134 | 131 | 134 | 0 | 0 |
| MedGemma CausalDDx | 182 | 156 | 145 | 145 | 140 | 145 | 0 | 0 |
| MedGemma CausalDDx-CFBind-only | 182 | 164 | 12 | 12 | 11 | 0 | 12 | 0 |
| Qwen Zero-shot | 182 | 108 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen SFT-Only | 182 | 172 | 167 | 129 | 122 | 1 | 10 | 118 |
| Qwen Outcome-GRPO | 182 | 165 | 161 | 134 | 128 | 20 | 16 | 98 |
| Qwen Occlusion-GRPO | 182 | 164 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen CausalDDx-GRPO-only | 182 | 159 | 159 | 133 | 127 | 36 | 4 | 93 |
| Qwen CausalDDx-v1 | 182 | 153 | 153 | 146 | 139 | 108 | 14 | 24 |
| Qwen CausalDDx | 182 | 166 | 163 | 134 | 128 | 32 | 0 | 102 |
| Qwen CausalDDx-CFBind-only | 182 | 166 | 156 | 128 | 123 | 23 | 7 | 98 |

| Policy | N | Cited Δ malignant | Placebo Δ malignant | Selective malignant |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 0 | — | — | — |
| MedGemma SFT-Only | 23 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.01] | +0.00 [-0.01, +0.00] |
| MedGemma Outcome-GRPO | 11 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma Occlusion-GRPO | 0 | — | — | — |
| MedGemma CausalDDx-GRPO-only | 156 | -1.70 [-4.09, +0.20] | +0.41 [-2.37, +3.26] | -2.11 [-4.93, +0.56] |
| MedGemma CausalDDx-v1 | 134 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx | 145 | +0.72 [-1.84, +3.25] | +4.99 [+1.54, +8.71] | -4.26 [-7.89, -0.95] |
| MedGemma CausalDDx-CFBind-only | 12 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen Zero-shot | 0 | — | — | — |
| Qwen SFT-Only | 129 | +1.93 [+1.14, +2.76] | +6.17 [+4.89, +7.51] | -4.24 [-5.69, -2.81] |
| Qwen Outcome-GRPO | 134 | +5.27 [+3.01, +7.82] | +5.15 [+2.72, +7.87] | +0.12 [-2.35, +2.61] |
| Qwen Occlusion-GRPO | 0 | — | — | — |
| Qwen CausalDDx-GRPO-only | 133 | +4.77 [+2.38, +7.54] | +6.63 [+4.13, +9.46] | -1.86 [-4.31, +0.65] |
| Qwen CausalDDx-v1 | 146 | +0.80 [+0.17, +1.54] | +1.24 [+0.45, +2.17] | -0.44 [-1.09, +0.10] |
| Qwen CausalDDx | 134 | +3.84 [+1.90, +6.07] | +2.69 [+1.20, +4.48] | +1.15 [-0.38, +2.90] |
| Qwen CausalDDx-CFBind-only | 128 | +4.71 [+2.46, +7.27] | +2.39 [+1.00, +4.19] | +2.32 [+0.75, +4.17] |

#### Paired selectivity with the same cited criterion

Each row uses the intersection of eligible cases with identical selected criteria. Placebo concepts may differ.

| Policy | Control | Common N | Δ selective melanoma | Δ selective malignant | Common flip N | Δ selective flip |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | 0 | — | — | 0 | — |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only | 134 | +1.92 [-0.97, +5.10] | +1.92 [-0.97, +5.10] | 122 | +1.64 [-1.64, +4.92] |
| MedGemma CausalDDx | MedGemma Outcome-GRPO | 0 | — | — | 0 | — |
| MedGemma CausalDDx | MedGemma CausalDDx-GRPO-only | 145 | -1.78 [-5.01, +1.29] | -1.78 [-5.01, +1.29] | 133 | -1.50 [-5.26, +2.26] |
| MedGemma CausalDDx-CFBind-only | MedGemma Outcome-GRPO | 1 | +0.00 [—] | +0.00 [—] | 1 | +0.00 [—] |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx-GRPO-only | 0 | — | — | 0 | — |
| MedGemma CausalDDx-CFBind-only | MedGemma CausalDDx | 0 | — | — | 0 | — |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | 41 | -2.05 [-7.73, +2.85] | -2.01 [-7.70, +2.86] | 41 | +0.00 [-7.32, +7.32] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only | 55 | -0.08 [-4.54, +3.74] | -0.01 [-4.51, +3.84] | 51 | -1.96 [-9.80, +3.92] |
| Qwen CausalDDx | Qwen Outcome-GRPO | 110 | +0.62 [-1.24, +2.87] | +0.69 [-1.16, +2.91] | 109 | +0.92 [-1.83, +3.67] |
| Qwen CausalDDx | Qwen CausalDDx-GRPO-only | 112 | +1.97 [+0.49, +3.64] | +1.99 [+0.51, +3.67] | 109 | +0.00 [-4.59, +4.59] |
| Qwen CausalDDx-CFBind-only | Qwen Outcome-GRPO | 109 | +2.15 [+0.33, +4.35] | +2.27 [+0.42, +4.50] | 108 | +3.70 [+0.93, +7.41] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx-GRPO-only | 100 | +3.70 [+1.64, +6.02] | +3.79 [+1.72, +6.14] | 96 | +4.17 [+0.00, +9.38] |
| Qwen CausalDDx-CFBind-only | Qwen CausalDDx | 109 | +0.86 [-0.57, +2.45] | +0.93 [-0.49, +2.53] | 109 | +3.67 [+0.00, +8.26] |

## Audit GPU utilization across the recorded windows · 2026-12-25T17:37:57Z

From 2026-12-25T10:01:21.498Z through 2026-12-25T17:37:58.202Z the seven devices averaged 40.80–80.13% utilization per card. The supervisor, sampler and preemptible guard have PIDs 1216115, 1903 and 3131. Guard mode at the last poll was keepalive. No optimizer step is inferred from telemetry.

One-second telemetry is time weighted. We use the independent ten-second series only inside gaps above three seconds and omit intervals above thirty seconds. Hardware counters include startup, transitions, separate training-input parity checks and any idle numerical checks. They do not measure training throughput.

| Window | GPU | Mean % | 10 s stream % | Observed s | Longest below 70% in s | Gaps over 30 s | Memory % |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Current node | 0 | 40.906 | 40.678 | 27396.7 | 372.37 | 0 | 74.841 |
| Current node | 1 | 40.798 | 40.431 | 27396.7 | 381.39 | 0 | 73.86 |
| Current node | 2 | 70.647 | 70.924 | 27396.7 | 404.52 | 0 | 73.114 |
| Current node | 3 | 77.881 | 77.86 | 27396.7 | 411.51 | 0 | 69.943 |
| Current node | 4 | 80.133 | 80.998 | 27396.7 | 379.39 | 0 | 71.326 |
| Current node | 5 | 72.359 | 72.752 | 27396.7 | 380.48 | 0 | 69.846 |
| Current node | 6 | 73.837 | 74.233 | 27396.7 | 381.39 | 0 | 70.426 |

Summary SHA-256 3b0a92bc1d2d579509f44049c89bda418964de31e2eea7f73c909d2f83c260cb.

## Verify both four-cell comparisons and the sixteen-policy signature analysis · 2026-12-25T17:38:36Z

The two CausalDDx-CFBind-only policies completed 1,200 updates and 307,200 sampled training responses at seed 2027. They used 99,455 paired interventions and zero Derm1M pairs. Both runs used exact outcome and format rewards, no process advantage, no clinical shaping and no faithfulness gate. The signed route tables separate first diagnoses, direct diagnostic fallbacks and binary findings. The four-cell table reports 152 policy intervals and 266 effect intervals across both backbones with 10,000 shared cluster draws per endpoint. The MedGemma comparisons include changes in the process and unmapped weights. The Qwen interaction concerns the registered reward and binding bundles.

The clinical record covers 156,604 first answers in 112 shards, 48 new rows and six paired comparisons against three references per backbone. The reciprocal crossover includes 20 cells, 7,900 slots and 160 shards. The sealed signature analysis covers 85,952 leading questions and 64,816 risk records across sixteen policies. The independent calculation checked 5,508 estimates. All 238 combinations of prior policies and outcome panels agreed with the earlier archive. Of 768 signature files, 672 came from the sealed archive. Only the two new adapters generated additional predictions. No paid API calls were made.

Each step-600 snapshot passed a second CPU check against the registered digest. The archived states retain the four FP32 optimizer partitions, BF16 adapter and four rank RNG states. All 2,304 responses in the nine saved training queues passed replay. Intervals condition on one training seed. Repeated benchmark evaluations limit claims of independent validation. We retained every registered endpoint and made no test-based selection.

| Policy | Pairs | Derm1M pairs | Adapter SHA-256 | Step-600 snapshot SHA-256 |
| --- | ---: | ---: | ---: | ---: |
| mg4_ddx_cfbind_only_g025 | 51075 | 0 | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 09a876537772a97f38e39a7a6eddf502839c9d7415f38e93998f2bf35af08359 |
| q9_ddx_cfbind_only_g045 | 48380 | 0 | 2648b343b4799f9215e2134a59558f3ddf659e97ffa4038f4a47cc21d037fbc4 | d766433b5d2a900f3ed106478d1bb3d6cf9db1d3f6cc78647d566a00bcba14d8 |
