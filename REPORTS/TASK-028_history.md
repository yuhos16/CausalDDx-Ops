# TASK-028 · Historical companion comparisons

## Register the three historical controls · 2026-12-25T09:18:51Z

The primary evaluation is complete and immutable. Its fourteen policies, including all twelve references, are reused without generation. These three historical adapters were assigned in FEEDBACK-037 before the first cross-specialty response. Their prompts, sample order, stopping rules, response parsing, duplicate handling and clinical metrics match the primary study.

| Backbone | Companion | Step | Adapter SHA-256 |
| --- | --- | ---: | ---: |
| Qwen3.5-9B | CausalDDx-v1 | 600 | b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 |
| MedGemma-4B | CausalDDx-v1 | 600 | fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c |
| MedGemma-4B | CausalDDx-GRPO-only (original) | 600 | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b |

The historical archive is separate. It requires 129,837 first responses and 4,260 retrospective risk records. Both phases use seven devices. Images, per-case records, adapters and labels remain local. Training, tuning, test-based selection and paid calls are disabled.

Two independent executions of the offline test suite passed 20 tests each. Two reference-free transport checks reconstructed 2,184 files and all response and risk slots with placeholders. Two synthetic 10,000-draw rehearsals recovered the primary statistics exactly and checked all 7,378 estimates and intervals in the expanded matrix. These checks used no model generation.

Source 775aeca5eaf04ebf111687712d5e8c293ed67d5b. Source digest 18423fa6ceab70461b9f5de6987bb3fd3f3678ced9eba69cdac8801494896e65. Companion protocol a4ce02beb291c67762b18dd8b283c9110f7ee876536843fa326a3639a15300e8. Primary ledger a80b138cde5e95e9106afb4cbf1fe4f6876e0bfb4bd27c9a2f57da9fb0628fe4.

| Primary receipt | SHA-256 |
| --- | --- |
| complete | 61e9e5357f8c79e423ba61a19288bb714a1005802c541757018220a92d878716 |
| protocol | 78a8dbb97464827df5066366258aee4319d20f915247ba434c3a2d2e11c9f1bc |
| release | aab619eeb48f349f8a531e78579df9be334cc146d87e043e5b1e85cd2dc007e5 |
| responses | 677ddb95e0a6ca38c0ae796601b70527d9fc777b18359ff0d6df6d28c2ba30cb |
| risk | 870c68bfca378e5881567ff4e25308777cf1d253903fa18cb369419c2cf80853 |
| scores | c04189b543fdb908c819c7a1a165c8e6a9a606bf6841984abcc4f5a3abfd3d95 |
| statistical_check | be401221db3b4f51f92c71f2f2db44f2c9381d9286bd05d8de51e3fcfbea8310 |

| Preflight guard | SHA-256 |
| --- | --- |
| fixture_full | aef4e99d126adf124c0f1f22958eefb91884d29eecdeaf00ead5f059246b7341 |
| fixture_full_replay | cd3515e167cca47f289d445044030f0d2656da4427e59f6f38e0e57e4af5744e |
| history_suite | 98bc97cdf117501c4e468acd4b9d8ef4a401198e5ac47624cbfb790f8b322698 |
| history_suite_replay | f9a51624d59b82379d10f8828bc776ade91dcc0797145dd7376b030da038d3d6 |
| history_transport | 210876ac2e1f35e67e3213bf5b3674d6b5e812a4677c6093556783a5e9c0f487 |
| history_transport_replay | edfc24a45cc5f6515331833f1a6dcd5877b65796a7812c13f8abcf188964d563 |

## Part B2 responses progress · 2026-12-25T09:46:02Z

Committed 115,582 of 129,837 new first responses in 949 atomic files. The seven devices averaged 58.77% utilization from 2026-12-25T09:19:18Z. The phase is open and no new scores have been released.

Qwen3.5-9B 43,279 · MedGemma-4B 72,303. 92 of 126 policy, panel and rank combinations are complete. Progress uses the committed filenames and signed batch sizes. The phase seal will verify every record. Guarded launch PID 1003160, sampler PID 1903, preemptible guard PID 3131 in dormant mode. Hardware counters include startup. Inventory of file names and byte counts 51068a0d05b4f8cbfdaf7cccef51a6ab3af984a98511399417e298dccd7f1846.

## Seal all historical first responses · 2026-12-25T09:50:47Z

The three historical adapters supplied 129,837 first answers on the primary inputs. Two passes verified every batch and its input order. The risk pass will reuse the frozen observation prefixes, retaining empty prefixes.

Phase commitment 8300938996eaa48be78b9de220a3ae236eecca033b57d50bf681718f757d4aca. Guard 2925e2c43d34614afd25b83c5f5c9b2b0b46a2781a9488c36c2782fa6654eb38.

## Seal all historical risk requests · 2026-12-25T09:55:24Z

The 4,260 risk estimates are bound to their original structured answers. Both response archives are now immutable. Joint commitment 80163a22c48529a5019a3ddc263f078f47adecaf2a065b2a497b0dfa7fe16c1d. The next stage joins references on CPU.

Phase commitment 0344c81f3e23ad9be8d048a2b476de787191d13add3cad3f6fee53de9d38b94a. Guard a469b64382e4bd89b351b1684d0d7a9336988392929f96a85a07c239787f9006.
