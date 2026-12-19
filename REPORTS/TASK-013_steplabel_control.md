# TASK-013 · Start q9_steplabel_acl_v4

## Start q9_steplabel_acl_v4 · 2026-12-19T09:47:03Z

The 70-hour guard registered q9_steplabel_acl_v4 at 2026-12-19T09:47:00.761937+00:00 under revision 26820b43d36cb2bce69da0aedadb86e124ba86f2. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25 and flip coefficient 0.25 where enabled. This comparison changes cvc_signal, editor, mode, run, split_cvc, v4_fit, v4_sha256 in the full training command.

## q9_steplabel_acl_v4 step=3 elapsed=0.046h · 2026-12-19T09:50:23Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.12%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,438 tokens. Mean update time was 8.56 seconds. Highest policy allocation was 41.80 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter cefebb28efb4468b9c7a740148cb04f41d444190cff39eb7ebc5ba0607b1c805. Snapshot e4c19d752770add0bac7918f0a379cf2da3fe8ddf8c63db48a17a05f8e9ef3db across 17 files. Audit b8ebb0520aa7fb6dcc0de54fee9eff3cbf6d38a69ded3e746401d2f804cc656d. Signed rank receipts f4babdc8ad3bb45ca608db2bd13aaf95cd17e0e51d99be36b32328cb7e5e4d0b.

The CPU replay matched all 1,273 signed rewards. First occurrences included 487 supported statements, 88 contradictions and 698 unknowns. Another 0 mentions received the duplicate penalty. The explicit rule attenuated 17 positive terminal advantages. Applying the mean rule to the same sampled groups would have attenuated 5. Only the explicit trigger fired on 12 responses and only the mean trigger on 0. This comparison holds the observed samples fixed. It cannot recover a policy trained with the other rule. No visual verification, flip reward or development loader was used.

## q9_steplabel_acl_v4 step=200 elapsed=0.427h · 2026-12-19T10:13:11Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 81.28%, with 2 invalid traces and 0 at the token limit. The ranks generated 3,009,619 tokens. Mean update time was 6.98 seconds. Highest policy allocation was 42.20 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter ee8416a9a332c61cd283fbf21fe586e573c30d581029f739cdb50d81ba918a2f. Snapshot 51f9630eb75b95a6703071c418c049ae94609cc22a20652c6ed4bc885dbcf4cf across 17 files. Audit e491904e3275e5c170f3864e13848fb451c9330eecaf8515c0c37e80bfdbe2c8. Signed rank receipts 866f1b050e860a8cc13ae71c85e0d00b80bb7f48aa59e13c88bdce4957e0926d.

The CPU replay matched all 81,463 signed rewards. First occurrences included 35,414 supported statements, 2,940 contradictions and 43,100 unknowns. Another 9 mentions received the duplicate penalty. The explicit rule attenuated 248 positive terminal advantages. Applying the mean rule to the same sampled groups would have attenuated 38. Only the explicit trigger fired on 213 responses and only the mean trigger on 3. This comparison holds the observed samples fixed. It cannot recover a policy trained with the other rule. No visual verification, flip reward or development loader was used.

## Check the supervised gate on fixed training responses · 2026-12-19T10:19:47Z

This retrospective check follows inspection of the first 200 Qwen updates. The two trigger rules fired different numbers of times. For this prefix we now check the direction of credit as well. We will repeat the same calculation for each complete 600-update supervised stream. The 200-update observations overlap the complete Qwen stream.

Qwen3.5-9B had 1,209 contradicted first mentions in responses with correct final answers. Of these, 278 kept positive combined credit without a gate, 225 with the mean gate and 0 with the explicit trigger.

For each first mention with a signed training label and a contradictory polarity, we add the normalized terminal advantage to that observation's own local term. The fixed group comprises eight responses to the same prompt. The off calculation preserves local rewards and removes attenuation. The mean calculation uses the sign and size of the mean of all supervised step scores, including repeat penalties and zeros. The explicit trigger uses −1 if any annotated statement is contradicted. Both operate on positive outcome advantage only.

The explicit sign is guaranteed by the settings. Across eight draws the standardized terminal value is at most √7. For standardized values, the sum of the other seven equals the negative of the chosen value. Cauchy–Schwarz bounds their sum of squares below by one seventh of its square, and the total is at most eight. Attenuation therefore caps the positive part at √7/(1 + exp(3)) = 0.125477. All local scores fall in [−1, 1], so their population standard deviation is at most one. A first contradiction scores −1, hence its uncentered local term is at most −0.25/(1 + 0.25) = −0.20. The sum is at most -0.074523. A repeat scores −0.5 and need not satisfy this bound. A continuous verifier need not satisfy it either.

The calculation uses one position per aligned observation to separate its local term. Real token overlap, policy ratios, clipping, the KL term and the optimizer may change the eventual update. A sign guarantee does not prove correct annotations, improve accuracy by itself or identify an alternative training trajectory. The receipts are from training only.

### Counts of contradictory first mentions

Each column counts claims. Positive and negative exclude absolute values at most 1e−8, which appear under near zero. Correctness is agreement of the final answer with the training target. Positive terminal means above the group average using integer tenths of a reward unit before attenuation. The answer, terminal and data-source partitions each sum to the same total.

| Model | Stratum | N | Off positive | Mean positive | Explicit positive | Explicit negative | Off near zero | Mean near zero | Explicit near zero |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | all | 2940 | 281 | 228 | 0 | 2940 | 0 | 0 | 0 |
| Qwen3.5-9B | correct | 1209 | 278 | 225 | 0 | 1209 | 0 | 0 | 0 |
| Qwen3.5-9B | incorrect | 1731 | 3 | 3 | 0 | 1731 | 0 | 0 | 0 |
| Qwen3.5-9B | positive_terminal | 285 | 281 | 228 | 0 | 285 | 0 | 0 | 0 |
| Qwen3.5-9B | nonpositive_terminal | 2655 | 0 | 0 | 0 | 2655 | 0 | 0 | 0 |
| Qwen3.5-9B | Derm7pt | 2507 | 281 | 228 | 0 | 2507 | 0 | 0 | 0 |
| Qwen3.5-9B | SkinCon | 404 | 0 | 0 | 0 | 404 | 0 | 0 | 0 |
| Qwen3.5-9B | IU-Xray | 29 | 0 | 0 | 0 | 29 | 0 | 0 | 0 |
| Qwen3.5-9B | Derm1M | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

### Trigger counts by response

The trigger columns include all responses, including contradictions on repeated mentions. Roundoff counts exact ties classified as positive in the actual floating-point reduction. The last two columns count affected trigger decisions.

| Model | Updates | Groups | Responses | Explicit | Mean | Roundoff | Explicit affected | Mean affected |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | 200 | 6400 | 51200 | 248 | 38 | 0 | 0 | 0 |

[Replay code](https://github.com/yuhos16/CausalDDx/blob/84e7af9512de72d6b2770d502e98c67243766260/scripts/controlled_gate_replay.py) 59c40959c153048d3ac669b4beb2a797f844cc2dba646ee583d44dc42c6c18ad. Result SHA-256 7561e8e6736c0ff1959476a6d5a8e334949bd36fe1be1943a4604b8ec862e164. Guard SHA-256 1b8db1e8a6b0f2ec86b13392815e3a9baef842ab317c8d9d14f4e21ad9f480bd.

| Model | Training checkpoint audit SHA-256 | Ordered rank receipts SHA-256 |
| --- | --- | --- |
| Qwen3.5-9B | e491904e3275e5c170f3864e13848fb451c9330eecaf8515c0c37e80bfdbe2c8 | 866f1b050e860a8cc13ae71c85e0d00b80bb7f48aa59e13c88bdce4957e0926d |

## q9_steplabel_acl_v4 step=400 elapsed=0.807h · 2026-12-19T10:36:01Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 82.41%, with 5 invalid traces and 0 at the token limit. The ranks generated 6,010,493 tokens. Mean update time was 6.90 seconds. Highest policy allocation was 42.20 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter 45f4cb88a4bda5e66b378c7aab1e342113498dfa3f132966bb0488dd828a05e7. Snapshot 2884b24a55b30f3d70b615b8e64dbe73916d22274be8047d384dcc93e5f4c937 across 17 files. Audit b0b241d2c43d6e05f511f873f42c92d494b1c8c27c55c7fa4b1df879724645da. Signed rank receipts 4e8a333729f1fc98e6ece4a28f424d5a1224fee92d23cfde563190889db407ed.

The CPU replay matched all 162,937 signed rewards. First occurrences included 72,089 supported statements, 4,636 contradictions and 86,192 unknowns. Another 20 mentions received the duplicate penalty. The explicit rule attenuated 286 positive terminal advantages. Applying the mean rule to the same sampled groups would have attenuated 42. Only the explicit trigger fired on 250 responses and only the mean trigger on 6. This comparison holds the observed samples fixed. It cannot recover a policy trained with the other rule. No visual verification, flip reward or development loader was used.

## q9_steplabel_acl_v4 step=600 elapsed=1.180h · 2026-12-19T10:58:30Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 83.22%, with 5 invalid traces and 0 at the token limit. The ranks generated 8,982,936 tokens. Mean update time was 6.84 seconds. Highest policy allocation was 42.57 GiB. Status COMPLETED.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter c04272f65857d128f47927f0d4cf9e185ca853801accdaf672cc8212ef99e4d0. Snapshot dc825063feeb12fcb0d0961048e024404829e2566e523a508460a338ab009bc5 across 13 files. Audit 682c371a3d31cc23335e9ceebf1201d1aea460342a3f010415494294d013dd07. Signed rank receipts 04144a9b48d1a235fd9908c62e1575a19b5f7b946c9529168412372e121b0d90.

The CPU replay matched all 242,950 signed rewards. First occurrences included 109,124 supported statements, 5,987 contradictions and 127,816 unknowns. Another 23 mentions received the duplicate penalty. The explicit rule attenuated 312 positive terminal advantages. Applying the mean rule to the same sampled groups would have attenuated 43. Only the explicit trigger fired on 276 responses and only the mean trigger on 7. This comparison holds the observed samples fixed. It cannot recover a policy trained with the other rule. No visual verification, flip reward or development loader was used.

## Start mg4_steplabel_acl_v4 · 2026-12-19T10:58:46Z

The 70-hour guard registered mg4_steplabel_acl_v4 at 2026-12-19T10:58:44.417532+00:00 with registered training source 26820b43d36cb2bce69da0aedadb86e124ba86f2. The launch revision is 84e7af9512de72d6b2770d502e98c67243766260. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25 and flip coefficient 0.25 where enabled. This comparison changes balance_cvc, cvc_signal, editor, mode, run, split_cvc, v4_fit, v4_sha256 in the full training command.

## mg4_steplabel_acl_v4 step=3 elapsed=0.037h · 2026-12-19T11:01:42Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.04%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,632 tokens. Mean update time was 7.55 seconds. Highest policy allocation was 29.41 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 2bb15e83e0a519f307fe6bbb8c92c4d18581c6fbdaa1bb28fbd210e3b8edcc0b. Snapshot 8edcc460d2ed5cdc137a2cf7d3b6c087569933fef34c0f12e77a22eeb9de5af9 across 17 files. Audit 45706394df574f28ad44248a682b6e7568e1dfe10ce5aa4314717e293e703a7f. Signed rank receipts 35ca818988094f2ad91b61bbff78dedb78ba5e8c5b6145527b8d601b293d5847.

The CPU replay matched all 1,293 signed rewards. First occurrences included 488 supported statements, 81 contradictions and 722 unknowns. Another 2 mentions received the duplicate penalty. The explicit rule attenuated 11 positive terminal advantages. Applying the mean rule to the same sampled groups would have attenuated 1. Only the explicit trigger fired on 10 responses and only the mean trigger on 0. This comparison holds the observed samples fixed. It cannot recover a policy trained with the other rule. No visual verification, flip reward or development loader was used.

## mg4_steplabel_acl_v4 step=200 elapsed=0.388h · 2026-12-19T11:22:44Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.57%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,094,430 tokens. Mean update time was 6.41 seconds. Highest policy allocation was 32.63 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 0e27e1cdc7a313eb2f5b8629f25fdbf06ec4b0b9c1018557213fe40755fdb900. Snapshot 3f806aaefa1c1a85e81f14c1b12f49c31d6a124701b37f09b59225e0c6866f67 across 17 files. Audit 8d656a6522c878966e934f58ef5e4cec41a561c070f991e71e40f69227cad928. Signed rank receipts 82888e40544663c262963262d3b1e3ae439558e1e678805c88a7bf579744978d.

The CPU replay matched all 85,110 signed rewards. First occurrences included 33,322 supported statements, 4,916 contradictions and 46,834 unknowns. Another 38 mentions received the duplicate penalty. The explicit rule attenuated 547 positive terminal advantages. Applying the mean rule to the same sampled groups would have attenuated 154. Only the explicit trigger fired on 402 responses and only the mean trigger on 9. This comparison holds the observed samples fixed. It cannot recover a policy trained with the other rule. No visual verification, flip reward or development loader was used.

## mg4_steplabel_acl_v4 step=400 elapsed=0.737h · 2026-12-19T11:43:42Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.91%, with 5 invalid traces and 0 at the token limit. The ranks generated 6,164,550 tokens. Mean update time was 6.34 seconds. Highest policy allocation was 32.63 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter d274d6db9d26fac178fc88f3e7020c678149ba684731c2370e7abd36642e55f7. Snapshot 3bcb339d7670fc22a021f73fc8061fb4d5d7cecd780683a37bb7bc64cd6adead across 17 files. Audit 04a13e2b369cfbc1c0a45d1fbb843bed84257e1036a6c81332b3600e44181f53. Signed rank receipts 2dd43066075578c368c275b5d7161bd63bef3039f4fe8d97807a49f8375ea2da.

The CPU replay matched all 168,881 signed rewards. First occurrences included 67,663 supported statements, 8,895 contradictions and 92,264 unknowns. Another 59 mentions received the duplicate penalty. The explicit rule attenuated 815 positive terminal advantages. Applying the mean rule to the same sampled groups would have attenuated 221. Only the explicit trigger fired on 606 responses and only the mean trigger on 12. This comparison holds the observed samples fixed. It cannot recover a policy trained with the other rule. No visual verification, flip reward or development loader was used.

## mg4_steplabel_acl_v4 step=600 elapsed=1.073h · 2026-12-19T12:03:58Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.82%, with 8 invalid traces and 0 at the token limit. The ranks generated 9,211,152 tokens. Mean update time was 6.24 seconds. Highest policy allocation was 32.63 GiB. Status COMPLETED.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter f3eef2831968991eafa6fe6312cbb1b3a11c8d14ea8f9d9707970b490d105d4a. Snapshot fee40c1cc8fbe5c7bcc6c66b8db9b187ce6d9f7a5ee687c9818826f8c40163e5 across 13 files. Audit 9713836ce8cba433a5d3146cf474f176b4f6e18e03bedd82f2fe6769423d81e4. Signed rank receipts 6476af27d92afca9f97ac795fd2d172ed6ec902b765c569d9fa3320847def697.

The CPU replay matched all 251,597 signed rewards. First occurrences included 102,188 supported statements, 12,740 contradictions and 136,589 unknowns. Another 80 mentions received the duplicate penalty. The explicit rule attenuated 916 positive terminal advantages. Applying the mean rule to the same sampled groups would have attenuated 237. Only the explicit trigger fired on 692 responses and only the mean trigger on 13. This comparison holds the observed samples fixed. It cannot recover a policy trained with the other rule. No visual verification, flip reward or development loader was used.

## Start q9_steplabel_acl_v4 clinical evaluation · 2026-12-19T12:04:11Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_steplabel_acl_v4. Adapter SHA-256 is c04272f65857d128f47927f0d4cf9e185ca853801accdaf672cc8212ef99e4d0.
