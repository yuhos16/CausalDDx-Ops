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
