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
