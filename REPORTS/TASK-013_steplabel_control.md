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

## Measure where the training label lookup can assign signed credit · 2026-12-19T12:04:47Z

Qwen3.5-9B matched 43.30% of full-policy first mentions and 47.39% of supervised first mentions. Derm1M accounted for 150,608 of 150,711 unmatched full-policy first mentions (99.93%) and 4,839 of 7,555 attenuated full-policy training responses (64.05%). MedGemma-4B matched 39.26% of full-policy first mentions and 45.69% of supervised first mentions. Derm1M accounted for 162,562 of 168,697 unmatched full-policy first mentions (96.36%) and 7,926 of 11,701 attenuated full-policy training responses (67.74%).

The comparison uses training data only. Each policy saw 19,200 scheduled prompt visits and generated 153,600 training responses. Derm1M supplied half of all visits. Its positive tags were outside the approved binary lookup. These counts distinguish a choice of supervision from an absence of all metadata. The result measures available scoring signals. Without additional annotations we cannot assess the truth of unmatched observations.

### First mentions per response

Present and absent show matched counts divided by first mentions with that predicted sign. Agreement uses only claims with a matched annotation. The last two columns count those claims with matching and conflicting signs. Repetitions receive the same suppression rule in both policies and are shown separately. All counts condition on the statements the policy generated. They include repeated training visits and are descriptive.

| Model | Training rule | Source | Visits | Responses | First | Repeat | Match | Match % | Present | Absent | Agree | Conflict |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | Derm7pt | 4800 | 38400 | 76788 | 12 | 76685 | 99.87 | 10127/10159 | 66558/66629 | 69819 | 6866 |
| Qwen3.5-9B | CausalDDx | SkinCon | 3600 | 28800 | 28800 | 0 | 28800 | 100.00 | 9915/9915 | 18885/18885 | 27779 | 1021 |
| Qwen3.5-9B | CausalDDx | IU-Xray | 1200 | 9600 | 9600 | 0 | 9600 | 100.00 | 1323/1323 | 8277/8277 | 9515 | 85 |
| Qwen3.5-9B | CausalDDx | Derm1M | 9600 | 76800 | 150608 | 53 | 0 | 0.00 | 0/150608 | 0/0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx | All | 19200 | 153600 | 265796 | 65 | 115085 | 43.30 | 21365/172005 | 93720/93791 | 107113 | 7972 |
| Qwen3.5-9B | Step-Label-GRPO | Derm7pt | 4800 | 38400 | 76783 | 3 | 76711 | 99.91 | 15633/15649 | 61078/61134 | 71780 | 4931 |
| Qwen3.5-9B | Step-Label-GRPO | SkinCon | 3600 | 28800 | 28800 | 0 | 28800 | 100.00 | 9893/9893 | 18907/18907 | 27817 | 983 |
| Qwen3.5-9B | Step-Label-GRPO | IU-Xray | 1200 | 9600 | 9600 | 0 | 9600 | 100.00 | 1331/1331 | 8269/8269 | 9527 | 73 |
| Qwen3.5-9B | Step-Label-GRPO | Derm1M | 9600 | 76800 | 127744 | 20 | 0 | 0.00 | 0/127744 | 0/0 | 0 | 0 |
| Qwen3.5-9B | Step-Label-GRPO | All | 19200 | 153600 | 242927 | 23 | 115111 | 47.39 | 26857/154617 | 88254/88310 | 109124 | 5987 |
| MedGemma-4B | CausalDDx | Derm7pt | 4800 | 38400 | 76739 | 58 | 70614 | 92.02 | 11042/12025 | 59572/64714 | 60227 | 10387 |
| MedGemma-4B | CausalDDx | SkinCon | 3600 | 28800 | 28812 | 0 | 28805 | 99.98 | 10117/10123 | 18688/18689 | 27352 | 1453 |
| MedGemma-4B | CausalDDx | IU-Xray | 1200 | 9600 | 9602 | 0 | 9599 | 99.97 | 1265/1268 | 8334/8334 | 9419 | 180 |
| MedGemma-4B | CausalDDx | Derm1M | 9600 | 76800 | 162562 | 146 | 0 | 0.00 | 0/162562 | 0/0 | 0 | 0 |
| MedGemma-4B | CausalDDx | All | 19200 | 153600 | 277715 | 204 | 109018 | 39.26 | 22424/185978 | 86594/91737 | 96998 | 12020 |
| MedGemma-4B | Step-Label-GRPO | Derm7pt | 4800 | 38400 | 76789 | 9 | 76528 | 99.66 | 9655/9680 | 66873/67109 | 65327 | 11201 |
| MedGemma-4B | Step-Label-GRPO | SkinCon | 3600 | 28800 | 28804 | 0 | 28800 | 99.99 | 9928/9931 | 18872/18873 | 27422 | 1378 |
| MedGemma-4B | Step-Label-GRPO | IU-Xray | 1200 | 9600 | 9600 | 0 | 9600 | 100.00 | 1279/1279 | 8321/8321 | 9439 | 161 |
| MedGemma-4B | Step-Label-GRPO | Derm1M | 9600 | 76800 | 136324 | 71 | 0 | 0.00 | 0/136324 | 0/0 | 0 | 0 |
| MedGemma-4B | Step-Label-GRPO | All | 19200 | 153600 | 251517 | 80 | 114928 | 45.69 | 20862/157214 | 94066/94303 | 102188 | 12740 |

### Where no match exists

The first four numeric columns count individual first mentions that lack an exact binary annotation and split their recorded step rewards by sign. Remaining columns count responses. A response with one or more mentions but no matched key is unmatched. Active denotes such a response with at least one nonzero first-mention step reward. Gated counts unmatched responses whose positive terminal advantage was attenuated. A fully unmatched supervised response may still have a clinical reward, a format reward or a repeat penalty. A zero local reward leaves those other contributions intact.

| Model | Training rule | Source | Unmatched mentions | Positive | Zero | Negative | Matched replies | Unmatched replies | Active | Gated | No observation |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | CausalDDx | Derm7pt | 103 | 35 | 0 | 68 | 38399 | 0 | 0 | 0 | 1 |
| Qwen3.5-9B | CausalDDx | SkinCon | 0 | 0 | 0 | 0 | 28800 | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx | IU-Xray | 0 | 0 | 0 | 0 | 9600 | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | CausalDDx | Derm1M | 150608 | 111300 | 0 | 39308 | 0 | 76799 | 76799 | 4839 | 1 |
| Qwen3.5-9B | CausalDDx | All | 150711 | 111335 | 0 | 39376 | 76799 | 76799 | 76799 | 4839 | 2 |
| Qwen3.5-9B | Step-Label-GRPO | Derm7pt | 72 | 0 | 72 | 0 | 38398 | 0 | 0 | 0 | 2 |
| Qwen3.5-9B | Step-Label-GRPO | SkinCon | 0 | 0 | 0 | 0 | 28800 | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Step-Label-GRPO | IU-Xray | 0 | 0 | 0 | 0 | 9600 | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Step-Label-GRPO | Derm1M | 127744 | 0 | 127744 | 0 | 0 | 76799 | 0 | 0 | 1 |
| Qwen3.5-9B | Step-Label-GRPO | All | 127816 | 0 | 127816 | 0 | 76798 | 76799 | 0 | 0 | 3 |
| MedGemma-4B | CausalDDx | Derm7pt | 6125 | 3181 | 0 | 2944 | 38394 | 4 | 4 | 3 | 2 |
| MedGemma-4B | CausalDDx | SkinCon | 7 | 3 | 0 | 4 | 28798 | 2 | 2 | 1 | 0 |
| MedGemma-4B | CausalDDx | IU-Xray | 3 | 0 | 0 | 3 | 9599 | 1 | 1 | 1 | 0 |
| MedGemma-4B | CausalDDx | Derm1M | 162562 | 96549 | 0 | 66013 | 0 | 76800 | 76800 | 7926 | 0 |
| MedGemma-4B | CausalDDx | All | 168697 | 99733 | 0 | 68964 | 76791 | 76807 | 76807 | 7931 | 2 |
| MedGemma-4B | Step-Label-GRPO | Derm7pt | 261 | 0 | 261 | 0 | 38398 | 0 | 0 | 0 | 2 |
| MedGemma-4B | Step-Label-GRPO | SkinCon | 4 | 0 | 4 | 0 | 28799 | 1 | 0 | 0 | 0 |
| MedGemma-4B | Step-Label-GRPO | IU-Xray | 0 | 0 | 0 | 0 | 9600 | 0 | 0 | 0 | 0 |
| MedGemma-4B | Step-Label-GRPO | Derm1M | 136324 | 0 | 136324 | 0 | 0 | 76800 | 0 | 0 | 0 |
| MedGemma-4B | Step-Label-GRPO | All | 136589 | 0 | 136589 | 0 | 76797 | 76801 | 0 | 0 | 2 |

### Same scheduled prompts

For each of the 19,200 visits, each policy samples eight responses. We ask whether any response contains a first mention with a matched training annotation. Matching visits does not pair individual stochastic generations. The prompt sequence, training fold and first-mention definitions are in the [protocol](TASK-013_clinical_protocol.md).

| Model | Source | Visits | Both | Full only | Supervised only | Neither |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Derm7pt | 4800 | 4800 | 0 | 0 | 0 |
| Qwen3.5-9B | SkinCon | 3600 | 3600 | 0 | 0 | 0 |
| Qwen3.5-9B | IU-Xray | 1200 | 1200 | 0 | 0 | 0 |
| Qwen3.5-9B | Derm1M | 9600 | 0 | 0 | 0 | 9600 |
| MedGemma-4B | Derm7pt | 4800 | 4800 | 0 | 0 | 0 |
| MedGemma-4B | SkinCon | 3600 | 3600 | 0 | 0 | 0 |
| MedGemma-4B | IU-Xray | 1200 | 1200 | 0 | 0 | 0 |
| MedGemma-4B | Derm1M | 9600 | 0 | 0 | 0 | 9600 |

The archived full-policy keys case-fold and trim HTML-decoded names. The supervised keys additionally normalize Unicode compatibility forms and internal whitespace. All approved annotation keys agree under both encodings. A missed historical key outside Derm1M might reflect an unrecorded spelling. Only the count for Derm1M follows exactly from exclusion of the entire source. The full-policy gate uses a negative mean. The supervised gate uses any explicit annotated contradiction. The full method also enables a flip reward. Changes in score availability cannot isolate either factor.

| Model | Training rule | Training audit SHA-256 | Ordered rank receipts SHA-256 |
| --- | --- | --- | --- |
| Qwen3.5-9B | CausalDDx | 26c99634d7825ba989d48c6805def07f910a9e8f650a35f7c224ee4bc81c0fdc | 89111ec58ed44cac5d50cb1bbbabbdbf615800cedffb7fb3c3ebb5c70bf01067 |
| Qwen3.5-9B | Step-Label-GRPO | 682c371a3d31cc23335e9ceebf1201d1aea460342a3f010415494294d013dd07 | 04144a9b48d1a235fd9908c62e1575a19b5f7b946c9529168412372e121b0d90 |
| MedGemma-4B | CausalDDx | ae76ea6ba2645e4ac7b9123086f5157ccece1b29688699c60792d5c2fee6782a | bea678da18d8459c76e74637e0993464b2b690867ac6d21c4b20e9c13cee1fc9 |
| MedGemma-4B | Step-Label-GRPO | 9713836ce8cba433a5d3146cf474f176b4f6e18e03bedd82f2fe6769423d81e4 | 6476af27d92afca9f97ac795fd2d172ed6ec902b765c569d9fa3320847def697 |

Audit SHA-256 405b4ba80b44b624fba74a563961d9864750605edf52162e324b0e810d32915e. Code SHA-256 ca2aa709a2b64fbce34fc807067cfe9af2a6321ad5f8beab6011341778c0b8e3. Guard SHA-256 1ab17c65b3bce6a6030a68519ce1f5d72cceb5f89247d52fe29791cc9f3fe22e.

## Reconcile the supervised gate replay on both complete training streams · 2026-12-19T12:05:51Z

These final counts contain all 600 updates per supervised model. They include the earlier 200-update Qwen prefix. The alternative trigger rules are offline calculations on these same training responses. The visual policies use different observations, scores and an additional flip reward. Their test differences cannot be attributed to the gate alone.

Qwen3.5-9B had 2,470 contradicted first mentions in responses with correct final answers. Of these, 337 kept positive combined credit without a gate, 284 with the mean gate and 0 with the explicit trigger. MedGemma-4B had 5,248 contradicted first mentions in responses with correct final answers. Of these, 1,090 kept positive combined credit without a gate, 772 with the mean gate and 0 with the explicit trigger.

For each first mention with a signed training label and a contradictory polarity, we add the normalized terminal advantage to that observation's own local term. The fixed group comprises eight responses to the same prompt. The off calculation preserves local rewards and removes attenuation. The mean calculation uses the sign and size of the mean of all supervised step scores, including repeat penalties and zeros. The explicit trigger uses −1 if any annotated statement is contradicted. Both operate on positive outcome advantage only.

The explicit sign is guaranteed by the settings. Across eight draws the standardized terminal value is at most √7. For standardized values, the sum of the other seven equals the negative of the chosen value. Cauchy–Schwarz bounds their sum of squares below by one seventh of its square, and the total is at most eight. Attenuation therefore caps the positive part at √7/(1 + exp(3)) = 0.125477. All local scores fall in [−1, 1], so their population standard deviation is at most one. A first contradiction scores −1, hence its uncentered local term is at most −0.25/(1 + 0.25) = −0.20. The sum is at most -0.074523. A repeat scores −0.5 and need not satisfy this bound. A continuous verifier need not satisfy it either.

The calculation uses one position per aligned observation to separate its local term. Real token overlap, policy ratios, clipping, the KL term and the optimizer may change the eventual update. A sign guarantee does not prove correct annotations, improve accuracy by itself or identify an alternative training trajectory. The receipts are from training only.

### Counts of contradictory first mentions

Each column counts claims. Positive and negative exclude absolute values at most 1e−8, which appear under near zero. Correctness is agreement of the final answer with the training target. Positive terminal means above the group average using integer tenths of a reward unit before attenuation. The answer, terminal and data-source partitions each sum to the same total.

| Model | Stratum | N | Off positive | Mean positive | Explicit positive | Explicit negative | Off near zero | Mean near zero | Explicit near zero |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | all | 5987 | 340 | 287 | 0 | 5987 | 0 | 0 | 0 |
| Qwen3.5-9B | correct | 2470 | 337 | 284 | 0 | 2470 | 0 | 0 | 0 |
| Qwen3.5-9B | incorrect | 3517 | 3 | 3 | 0 | 3517 | 0 | 0 | 0 |
| Qwen3.5-9B | positive_terminal | 350 | 340 | 287 | 0 | 350 | 0 | 0 | 0 |
| Qwen3.5-9B | nonpositive_terminal | 5637 | 0 | 0 | 0 | 5637 | 0 | 0 | 0 |
| Qwen3.5-9B | Derm7pt | 4931 | 340 | 287 | 0 | 4931 | 0 | 0 | 0 |
| Qwen3.5-9B | SkinCon | 983 | 0 | 0 | 0 | 983 | 0 | 0 | 0 |
| Qwen3.5-9B | IU-Xray | 73 | 0 | 0 | 0 | 73 | 0 | 0 | 0 |
| Qwen3.5-9B | Derm1M | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| MedGemma-4B | all | 12740 | 1132 | 812 | 0 | 12740 | 0 | 0 | 0 |
| MedGemma-4B | correct | 5248 | 1090 | 772 | 0 | 5248 | 0 | 0 | 0 |
| MedGemma-4B | incorrect | 7492 | 42 | 40 | 0 | 7492 | 0 | 0 | 0 |
| MedGemma-4B | positive_terminal | 1150 | 1132 | 812 | 0 | 1150 | 0 | 0 | 0 |
| MedGemma-4B | nonpositive_terminal | 11590 | 0 | 0 | 0 | 11590 | 0 | 0 | 0 |
| MedGemma-4B | Derm7pt | 11201 | 1132 | 812 | 0 | 11201 | 0 | 0 | 0 |
| MedGemma-4B | SkinCon | 1378 | 0 | 0 | 0 | 1378 | 0 | 0 | 0 |
| MedGemma-4B | IU-Xray | 161 | 0 | 0 | 0 | 161 | 0 | 0 | 0 |
| MedGemma-4B | Derm1M | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

### Trigger counts by response

The trigger columns include all responses, including contradictions on repeated mentions. Roundoff counts exact ties classified as positive in the actual floating-point reduction. The last two columns count affected trigger decisions.

| Model | Updates | Groups | Responses | Explicit | Mean | Roundoff | Explicit affected | Mean affected |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | 600 | 19200 | 153600 | 312 | 43 | 6 | 0 | 0 |
| MedGemma-4B | 600 | 19200 | 153600 | 916 | 237 | 9 | 0 | 0 |

[Replay code](https://github.com/yuhos16/CausalDDx/blob/84e7af9512de72d6b2770d502e98c67243766260/scripts/controlled_gate_replay.py) 59c40959c153048d3ac669b4beb2a797f844cc2dba646ee583d44dc42c6c18ad. Result SHA-256 e0751c06a7e7b00f9c452ba67537761ef10de56310f15552a181afbc90d9dff4. Guard SHA-256 3c65b1d9f9ec8d2a979f4bb62a25b37d1ca43cbdcb1bd886d08e063a119e9728.

| Model | Training checkpoint audit SHA-256 | Ordered rank receipts SHA-256 |
| --- | --- | --- |
| Qwen3.5-9B | 682c371a3d31cc23335e9ceebf1201d1aea460342a3f010415494294d013dd07 | 04144a9b48d1a235fd9908c62e1575a19b5f7b946c9529168412372e121b0d90 |
| MedGemma-4B | 9713836ce8cba433a5d3146cf474f176b4f6e18e03bedd82f2fe6769423d81e4 | 6476af27d92afca9f97ac795fd2d172ed6ec902b765c569d9fa3320847def697 |

## Verify first answers for q9_steplabel_acl_v4 · 2026-12-19T12:17:13Z

Qwen3.5-9B with Step-Label-GRPO produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,002 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 247 | 31.39 | 13.96 | 19.67 | 16.83 | — | — |
| Derm7pt | structured | 395 | 0 | 75.70 | 58.75 | 58.09 | 63.37 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 75.70 | 58.75 | 58.09 | 63.37 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 80.76 | — | 56.29 | — | 88.48 | 60.36 |
| Derm7pt checklist | structured | 2765 | 0 | 80.98 | — | 55.67 | — | 89.11 | 60.21 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 80.98 | — | 55.67 | — | 89.11 | 60.21 |
| SkinCon | raw | 31008 | 0 | 93.49 | — | 34.05 | — | 94.17 | 62.46 |
| SkinCon | structured | 31008 | 0 | 93.75 | — | 33.99 | — | 94.50 | 63.17 |
| SkinCon | structured-closed-retry | 31008 | 0 | 93.75 | — | 33.99 | — | 94.50 | 63.17 |
| IU-Xray | raw | 607 | 0 | 98.19 | — | 58.79 | — | 99.64 | 88.42 |
| IU-Xray | structured | 607 | 0 | 98.02 | — | 58.29 | — | 99.64 | 87.23 |
| IU-Xray | structured-closed-retry | 607 | 0 | 98.02 | — | 58.29 | — | 99.64 | 87.23 |
| MedThinkVQA | raw | 720 | 623 | 5.97 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 43.33 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 43.33 | — | — | — | — | — |
| DDI | raw | 656 | 27 | 56.40 | 60.67 | 55.78 | 69.59 | — | — |
| DDI V–VI | raw | 207 | 18 | 51.69 | 51.10 | 49.66 | 50.00 | — | — |
| DDI | structured | 656 | 0 | 59.76 | 62.37 | 57.21 | 67.84 | — | — |
| DDI V–VI | structured | 207 | 0 | 55.07 | 52.57 | 49.64 | 47.92 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 59.76 | 62.37 | 57.21 | 67.84 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 55.07 | 52.57 | 49.64 | 47.92 | — | — |
| Fitzpatrick17k | raw | 3000 | 105 | 75.17 | 75.17 | 76.29 | 66.47 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 77.47 | 77.47 | 77.36 | 70.60 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 77.47 | 77.47 | 77.36 | 70.60 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 2.22e-16 before rounding. Adapter c04272f65857d128f47927f0d4cf9e185ca853801accdaf672cc8212ef99e4d0. Prediction set fff57d354632c68d232f153d4a381315676f15c8544fafed6626bed3dd7fa4b5. Clinical replay 4f02b13d0c5334d51b22581ff25ec8af4f3974d7e883dd4bcab0645bcfcbce82.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | c8a2bef89dc2dc4dbc95e91928db0b35d28db9ce59fe5a19842b42de6358f7a0 | 8bc1e5aa4cc1225f6060e3dcb1339dc90ae3d269a570cf370a857216680570de | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | ee3b618f1bed26607b5cdfbded9faf7b1b24b2d7d8f6906c003b8848d8440431 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | b7f9019e0c3e9c8d3e768132b93b38b85ed1d435ad6dd93c650798de434902e0 | 3d2e8aa0f37b9cb9f4857b7a3458a31c7abe1fc0b281290b84a44448d0f838c4 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | c8d133237634d66d766e5ff171459a51d1abb796cb06fbec962967f10ca1b20d | e6919cfaae4e37e9ced945e7f299fad55d6af690fed573c760a107081fcd8c2a | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | 740949d09a8547b14ac02d7358969aae99351456c125119baf5f354cbc4a4e63 | 8cc3dbc9f1cd1e8d6ad831a7ea4ad9d079a366ba896c1e07f5b9638b4b5f46f9 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 501d95ae25504af3b682402706dbea75cf700b3834bfba1179d228163a62f054 | 55b28eeef6b1b70899e3abe780918c5bacb6d5a58863ced0566ffcdec852cac5 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | b80c1545161d6228723c533e971175ae568e7bdc94abaa0fbef685f34ca9fe28 | d7ee108799c7309f90251658a0495206c9fe4b6b76435f0361f3ecd052b5876c | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Start mg4_steplabel_acl_v4 clinical evaluation · 2026-12-19T12:17:29Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_mg4_steplabel_acl_v4. Adapter SHA-256 is f3eef2831968991eafa6fe6312cbb1b3a11c8d14ea8f9d9707970b490d105d4a.

## Pair clinical outcomes for q9_steplabel_acl_v4 · 2026-12-19T12:17:57Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 a318ec72eea570edd0334216821cb51214387877a983e2f0fb8052ddfe2679b9.

### q9_steplabel_acl_v4 minus q9_cvc_acl_v4

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+c04272f65857d128f47927f0d4cf9e185ca853801accdaf672cc8212ef99e4d0. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.70 | 76.20 | -0.51 [-2.28, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 58.75 | 60.73 | -1.98 [-5.07, +1.33] |
| Derm7pt | Macro F1 | 395 | 395 | 58.09 | 58.18 | -0.09 [-3.41, +3.80] |
| Derm7pt | Sensitivity | 395 | 395 | 63.37 | 62.38 | +0.99 [+0.00, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 60.21 | 57.75 | +2.46 [-0.34, +5.37] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.11 | 93.42 | -4.31 [-5.47, -3.20] |
| SkinCon | Positive F1 | 31008 | 644 | 63.17 | 62.85 | +0.32 [-0.13, +0.77] |
| SkinCon | Specificity | 31008 | 644 | 94.50 | 94.36 | +0.14 [+0.04, +0.23] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.83 | 65.56 | +0.28 [-0.18, +0.73] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.64 | 93.52 | +0.13 [+0.02, +0.23] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.95 | 29.01 | -0.06 [-2.68, +2.45] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.58 | 97.41 | +0.17 [-0.02, +0.37] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | +1.21 [+0.00, +4.37] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 45.14 | -1.81 [-3.47, -0.28] |
| DDI | Acc | 656 | 656 | 59.76 | 63.57 | -3.81 [-6.40, -1.07] |
| DDI | BAcc | 656 | 656 | 62.37 | 64.95 | -2.58 [-5.48, +0.36] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 67.84 | +0.00 [-4.82, +4.88] |
| DDI-V-VI | Acc | 207 | 207 | 55.07 | 62.32 | -7.25 [-12.56, -2.42] |
| DDI-V-VI | BAcc | 207 | 207 | 52.57 | 58.02 | -5.44 [-12.27, +1.23] |
| DDI-V-VI | Sensitivity | 207 | 207 | 47.92 | 50.00 | -2.08 [-14.29, +10.20] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.47 | 78.27 | -0.80 [-1.80, +0.23] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.47 | 78.27 | -0.80 [-1.81, +0.23] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.60 | 70.40 | +0.20 [-1.38, +1.74] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 31.39 | 4.05 | +27.34 [+23.29, +31.65] |
| Derm7pt | BAcc | 395 | 395 | 13.96 | 1.67 | +12.28 [+10.01, +14.72] |
| Derm7pt | Macro F1 | 395 | 395 | 19.67 | 3.14 | +16.53 [+13.06, +20.06] |
| Derm7pt | Sensitivity | 395 | 395 | 16.83 | 1.98 | +14.85 [+7.92, +21.78] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 60.36 | 58.47 | +1.89 [-0.84, +4.74] |
| Derm7pt_findings | Specificity | 2765 | 395 | 88.48 | 92.59 | -4.11 [-5.29, -3.00] |
| SkinCon | Positive F1 | 31008 | 644 | 62.46 | 62.51 | -0.05 [-0.47, +0.39] |
| SkinCon | Specificity | 31008 | 644 | 94.17 | 94.11 | +0.06 [-0.04, +0.16] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.35 | 65.33 | +0.02 [-0.41, +0.45] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.37 | 93.30 | +0.07 [-0.05, +0.18] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.23 | 29.31 | -1.08 [-3.19, +0.81] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.04 | 97.01 | +0.03 [-0.18, +0.22] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 5.97 | 2.08 | +3.89 [+2.50, +5.42] |
| DDI | Acc | 656 | 656 | 56.40 | 54.42 | +1.98 [-0.61, +4.73] |
| DDI | BAcc | 656 | 656 | 60.67 | 57.44 | +3.23 [+0.49, +6.08] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 63.74 | +5.85 [+1.28, +10.50] |
| DDI-V-VI | Acc | 207 | 207 | 51.69 | 48.31 | +3.38 [-1.93, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 51.10 | 46.72 | +4.38 [-2.27, +11.28] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 43.75 | +6.25 [-5.88, +18.75] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.17 | 71.17 | +4.00 [+2.77, +5.20] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.17 | 71.17 | +4.00 [+2.79, +5.20] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.47 | 61.80 | +4.67 [+2.90, +6.44] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.70 | 76.20 | -0.51 [-2.28, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 58.75 | 60.73 | -1.98 [-5.07, +1.33] |
| Derm7pt | Macro F1 | 395 | 395 | 58.09 | 58.18 | -0.09 [-3.41, +3.80] |
| Derm7pt | Sensitivity | 395 | 395 | 63.37 | 62.38 | +0.99 [+0.00, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 60.21 | 57.75 | +2.46 [-0.34, +5.37] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.11 | 93.42 | -4.31 [-5.47, -3.20] |
| SkinCon | Positive F1 | 31008 | 644 | 63.17 | 62.85 | +0.32 [-0.13, +0.77] |
| SkinCon | Specificity | 31008 | 644 | 94.50 | 94.36 | +0.14 [+0.04, +0.23] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.83 | 65.56 | +0.28 [-0.18, +0.73] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.64 | 93.52 | +0.13 [+0.02, +0.23] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.95 | 29.01 | -0.06 [-2.68, +2.45] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.58 | 97.41 | +0.17 [-0.02, +0.37] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | +1.21 [+0.00, +4.37] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 45.14 | -1.81 [-3.47, -0.28] |
| DDI | Acc | 656 | 656 | 59.76 | 63.57 | -3.81 [-6.40, -1.07] |
| DDI | BAcc | 656 | 656 | 62.37 | 64.95 | -2.58 [-5.48, +0.36] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 67.84 | +0.00 [-4.82, +4.88] |
| DDI-V-VI | Acc | 207 | 207 | 55.07 | 62.32 | -7.25 [-12.56, -2.42] |
| DDI-V-VI | BAcc | 207 | 207 | 52.57 | 58.02 | -5.44 [-12.27, +1.23] |
| DDI-V-VI | Sensitivity | 207 | 207 | 47.92 | 50.00 | -2.08 [-14.29, +10.20] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.47 | 78.27 | -0.80 [-1.80, +0.23] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.47 | 78.27 | -0.80 [-1.81, +0.23] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.60 | 70.40 | +0.20 [-1.38, +1.74] |

### q9_steplabel_acl_v4 minus q9_outcome_acl_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+c04272f65857d128f47927f0d4cf9e185ca853801accdaf672cc8212ef99e4d0. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.70 | 74.94 | +0.76 [-1.01, +2.78] |
| Derm7pt | BAcc | 395 | 395 | 58.75 | 57.20 | +1.56 [-1.52, +4.96] |
| Derm7pt | Macro F1 | 395 | 395 | 58.09 | 55.76 | +2.34 [-1.06, +6.42] |
| Derm7pt | Sensitivity | 395 | 395 | 63.37 | 60.40 | +2.97 [-0.99, +7.92] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 60.21 | 61.98 | -1.76 [-3.77, +0.24] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.11 | 89.21 | -0.10 [-0.92, +0.74] |
| SkinCon | Positive F1 | 31008 | 644 | 63.17 | 62.85 | +0.33 [-0.00, +0.64] |
| SkinCon | Specificity | 31008 | 644 | 94.50 | 94.42 | +0.08 [+0.01, +0.14] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.83 | 65.59 | +0.24 [-0.07, +0.55] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.64 | 93.58 | +0.06 [-0.01, +0.14] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.95 | 28.28 | +0.67 [-1.17, +2.56] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.58 | 97.44 | +0.14 [+0.00, +0.29] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | +1.21 [+0.00, +4.37] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 43.33 | +0.00 [-0.56, +0.56] |
| DDI | Acc | 656 | 656 | 59.76 | 61.74 | -1.98 [-3.66, -0.30] |
| DDI | BAcc | 656 | 656 | 62.37 | 64.85 | -2.48 [-4.43, -0.70] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 71.35 | -3.51 [-6.83, -0.58] |
| DDI-V-VI | Acc | 207 | 207 | 55.07 | 59.42 | -4.35 [-7.73, -0.97] |
| DDI-V-VI | BAcc | 207 | 207 | 52.57 | 59.04 | -6.47 [-11.55, -2.12] |
| DDI-V-VI | Sensitivity | 207 | 207 | 47.92 | 58.33 | -10.42 [-20.00, -2.22] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.47 | 77.67 | -0.20 [-0.90, +0.50] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.47 | 77.67 | -0.20 [-0.90, +0.50] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.60 | 70.20 | +0.40 [-0.75, +1.56] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 31.39 | 21.27 | +10.13 [+7.09, +13.16] |
| Derm7pt | BAcc | 395 | 395 | 13.96 | 9.56 | +4.40 [+3.04, +5.89] |
| Derm7pt | Macro F1 | 395 | 395 | 19.67 | 14.98 | +4.69 [+2.97, +6.51] |
| Derm7pt | Sensitivity | 395 | 395 | 16.83 | 9.90 | +6.93 [+1.98, +12.87] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 60.36 | 61.95 | -1.60 [-3.59, +0.43] |
| Derm7pt_findings | Specificity | 2765 | 395 | 88.48 | 88.00 | +0.48 [-0.38, +1.36] |
| SkinCon | Positive F1 | 31008 | 644 | 62.46 | 62.00 | +0.46 [+0.12, +0.81] |
| SkinCon | Specificity | 31008 | 644 | 94.17 | 94.04 | +0.13 [+0.06, +0.20] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.35 | 64.91 | +0.43 [+0.09, +0.78] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.37 | 93.25 | +0.13 [+0.04, +0.22] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.23 | 28.04 | +0.19 [-1.67, +2.06] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.04 | 96.90 | +0.14 [+0.02, +0.29] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 87.23 | +1.19 [+0.00, +4.25] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 5.97 | 5.28 | +0.69 [+0.14, +1.39] |
| DDI | Acc | 656 | 656 | 56.40 | 58.54 | -2.13 [-3.81, -0.61] |
| DDI | BAcc | 656 | 656 | 60.67 | 62.49 | -1.82 [-3.36, -0.35] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 70.76 | -1.17 [-3.64, +1.09] |
| DDI-V-VI | Acc | 207 | 207 | 51.69 | 54.59 | -2.90 [-6.76, +0.97] |
| DDI-V-VI | BAcc | 207 | 207 | 51.10 | 54.44 | -3.34 [-7.31, +0.00] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 54.17 | -4.17 [-10.87, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.17 | 75.63 | -0.47 [-1.13, +0.17] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.17 | 75.63 | -0.47 [-1.13, +0.17] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.47 | 67.20 | -0.73 [-1.78, +0.28] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.70 | 74.94 | +0.76 [-1.01, +2.78] |
| Derm7pt | BAcc | 395 | 395 | 58.75 | 57.20 | +1.56 [-1.52, +4.96] |
| Derm7pt | Macro F1 | 395 | 395 | 58.09 | 55.59 | +2.50 [-0.95, +6.49] |
| Derm7pt | Sensitivity | 395 | 395 | 63.37 | 60.40 | +2.97 [-0.99, +7.92] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 60.21 | 61.98 | -1.76 [-3.77, +0.24] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.11 | 89.21 | -0.10 [-0.92, +0.74] |
| SkinCon | Positive F1 | 31008 | 644 | 63.17 | 62.85 | +0.33 [-0.00, +0.64] |
| SkinCon | Specificity | 31008 | 644 | 94.50 | 94.42 | +0.08 [+0.01, +0.14] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.83 | 65.59 | +0.24 [-0.07, +0.55] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.64 | 93.58 | +0.06 [-0.01, +0.14] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.95 | 28.28 | +0.67 [-1.17, +2.56] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.58 | 97.44 | +0.14 [+0.00, +0.29] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | +1.21 [+0.00, +4.37] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 43.33 | +0.00 [-0.56, +0.56] |
| DDI | Acc | 656 | 656 | 59.76 | 61.74 | -1.98 [-3.66, -0.30] |
| DDI | BAcc | 656 | 656 | 62.37 | 64.85 | -2.48 [-4.43, -0.70] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 71.35 | -3.51 [-6.83, -0.58] |
| DDI-V-VI | Acc | 207 | 207 | 55.07 | 59.42 | -4.35 [-7.73, -0.97] |
| DDI-V-VI | BAcc | 207 | 207 | 52.57 | 59.04 | -6.47 [-11.55, -2.12] |
| DDI-V-VI | Sensitivity | 207 | 207 | 47.92 | 58.33 | -10.42 [-20.00, -2.22] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.47 | 77.67 | -0.20 [-0.90, +0.50] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.47 | 77.67 | -0.20 [-0.90, +0.50] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.60 | 70.20 | +0.40 [-0.75, +1.56] |

## Verify first answers for mg4_steplabel_acl_v4 · 2026-12-19T12:31:34Z

MedGemma-4B with Step-Label-GRPO produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,581 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 390 | 1.01 | 0.79 | 1.52 | 3.96 | — | — |
| Derm7pt | structured | 395 | 0 | 70.13 | 61.71 | 58.63 | 44.55 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 70.13 | 61.71 | 58.63 | 44.55 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 79.71 | — | 42.41 | — | 92.88 | 50.40 |
| Derm7pt checklist | structured | 2765 | 0 | 79.53 | — | 36.55 | — | 94.72 | 46.10 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 79.53 | — | 36.55 | — | 94.72 | 46.10 |
| SkinCon | raw | 31008 | 11 | 92.71 | — | 29.00 | — | 93.37 | 59.64 |
| SkinCon | structured | 31008 | 0 | 93.25 | — | 28.53 | — | 94.03 | 61.12 |
| SkinCon | structured-closed-retry | 31008 | 0 | 93.25 | — | 28.53 | — | 94.03 | 61.12 |
| IU-Xray | raw | 607 | 0 | 97.53 | — | 55.17 | — | 99.10 | 84.54 |
| IU-Xray | structured | 607 | 0 | 97.53 | — | 54.70 | — | 99.28 | 84.21 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.53 | — | 54.70 | — | 99.28 | 84.21 |
| MedThinkVQA | raw | 720 | 331 | 24.72 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 43.75 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 43.75 | — | — | — | — | — |
| DDI | raw | 656 | 204 | 54.12 | 41.52 | 48.81 | 15.20 | — | — |
| DDI V–VI | raw | 207 | 77 | 48.31 | 37.26 | 46.07 | 16.67 | — | — |
| DDI | structured | 656 | 0 | 67.53 | 63.65 | 61.86 | 55.56 | — | — |
| DDI V–VI | structured | 207 | 0 | 64.73 | 56.68 | 55.57 | 41.67 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 67.53 | 63.65 | 61.86 | 55.56 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 64.73 | 56.68 | 55.57 | 41.67 | — | — |
| Fitzpatrick17k | raw | 3000 | 645 | 53.23 | 53.23 | 56.43 | 29.20 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 75.83 | 75.83 | 75.57 | 65.53 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 75.83 | 75.83 | 75.57 | 65.53 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter f3eef2831968991eafa6fe6312cbb1b3a11c8d14ea8f9d9707970b490d105d4a. Prediction set 27195c2b4aaa69c59fa1827316fd112651b05027513746159a02416595a3b91c. Clinical replay 1dcaa7591603f4201ec0af8ef5f1951f379805c56f1f8172c51c289020521109.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | eace0f249c9c80e433bf5107c9b65793ecfada00366b811fe5b3f7dc973721cf | 8b50b9e7cb0c6b58370c4173da22cca361559c06b8f939e8d71a467f3fecc7ef | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | efbf24a0c0c6b242b99d77c4a7202f4ede76cce189368730062d690045a5ae3e | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | de20314c07d7e6d2a0b038145e745ae2bfa4cac29f264cfcbd60bcfb17390f96 | 5dcff870dd361fc33c8ffab10cbd1bb3585ffdf1fb98814c5e3c71541670b121 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 1a52609c4868e298671b1919bf5fdc8f0e40201c57bde68a8ed2bea35b011706 | 533b378f84de1aaa0042e26837ee04bd341ddfe112ce9b0dc3c87cb309957d02 | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | fefa4eea67839f748062a61e19e553e60125407d311b0b5de431e2a6ee099a18 | 23322b1563f623eb648a1f0288b51cfa3add784cdf76b7605dfec7b4798a9f16 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 8d308689418b41904295b2b09f46c9983f8c23954a58e2d46fe0cc968ebb830e | 75152bdc3713deb0e700998648627b56c201eb6354eb41daba30686d6d39871a | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | b0e4f1c5b25d3e6dffaf67aabe483824e63bfc2c5ab6db5903f8c6b473d5385b | fbbff3f7df62dd698b8c72f1a5e888c526b8d914acb82d6696df6acadca319b0 | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Bind first responses for label · 2026-12-19T12:31:55Z

The label analysis covers 6 policies with 395 original structured responses each. Design SHA-256 903e8b29e492cf74ef94387cfeded148683e371d833da69df466d97803cd0a93. The checklist mapping was sealed as afd14f65256cce0fa722c067ab42be0a31d7f69798cde1d004958e6a3a0abaa4.

| Policy | Updates | Adapter SHA-256 | Prediction SHA-256 |
| --- | ---: | ---: | ---: |
| mg4_cvc_acl_v4 | 600 | 25b624cc2f29b9fc57da8cdf0e6150b2f877fa4164d4f28bebd520c319be43ad | 8da03bad2c8db1a165d4ef502c1a9cad45026be75a19345d7aa12fcf56740d94 |
| mg4_outcome_acl_v2 | 600 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 50cedd319f1f58f3ce9386e9f275b083346d0e12a6334ca4b72feaeb73451d25 |
| mg4_steplabel_acl_v4 | 600 | f3eef2831968991eafa6fe6312cbb1b3a11c8d14ea8f9d9707970b490d105d4a | eace0f249c9c80e433bf5107c9b65793ecfada00366b811fe5b3f7dc973721cf |
| q9_cvc_acl_v4 | 600 | e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77 | aea1157f7b42342f73f860e2336ddd2527c1dca098a2202132cf55c6e6c3b961 |
| q9_outcome_acl_v2 | 600 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | bd93e07dc2adc2a5530324f03d6b748707a4152ae7de52713752a8410556a017 |
| q9_steplabel_acl_v4 | 600 | c04272f65857d128f47927f0d4cf9e185ca853801accdaf672cc8212ef99e4d0 | c8a2bef89dc2dc4dbc95e91928db0b35d28db9ce59fe5a19842b42de6358f7a0 |

## Measure label text interventions · 2026-12-19T12:32:13Z

Eight rank workers are processing 790 original responses under the 70-hour guard d7_t013_faith_label_text. The preselected design is 903e8b29e492cf74ef94387cfeded148683e371d833da69df466d97803cd0a93. Each rank checks the source, policy identity, and prompt token count before continuing. All earlier records remain frozen.

## Pair clinical outcomes for mg4_steplabel_acl_v4 · 2026-12-19T12:32:28Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 c783c3c6c7af7f03b3d93dc2ea9c3e376e9561e25e09a1edc35883b05fedb888.

### mg4_steplabel_acl_v4 minus mg4_cvc_acl_v4

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+f3eef2831968991eafa6fe6312cbb1b3a11c8d14ea8f9d9707970b490d105d4a. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+25b624cc2f29b9fc57da8cdf0e6150b2f877fa4164d4f28bebd520c319be43ad.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.13 | 70.13 | +0.00 [-2.78, +2.78] |
| Derm7pt | BAcc | 395 | 395 | 61.71 | 59.88 | +1.83 [-3.76, +7.36] |
| Derm7pt | Macro F1 | 395 | 395 | 58.63 | 57.24 | +1.39 [-3.93, +7.01] |
| Derm7pt | Sensitivity | 395 | 395 | 44.55 | 57.43 | -12.87 [-19.80, -6.93] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 46.10 | 52.39 | -6.29 [-8.54, -4.04] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.72 | 92.64 | +2.08 [+1.30, +2.90] |
| SkinCon | Positive F1 | 31008 | 644 | 61.12 | 49.82 | +11.30 [+10.45, +12.18] |
| SkinCon | Specificity | 31008 | 644 | 94.03 | 89.24 | +4.79 [+4.54, +5.05] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.62 | 60.23 | +4.39 [+3.72, +5.05] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.43 | 91.47 | +1.96 [+1.78, +2.15] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 24.63 | 10.61 | +14.02 [+10.54, +17.53] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.18 | 81.17 | +15.02 [+14.07, +15.95] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 83.33 | +0.88 [+0.00, +3.11] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 43.75 | 44.44 | -0.69 [-2.78, +1.39] |
| DDI | Acc | 656 | 656 | 67.53 | 68.60 | -1.07 [-3.96, +1.83] |
| DDI | BAcc | 656 | 656 | 63.65 | 64.19 | -0.53 [-3.80, +2.77] |
| DDI | Sensitivity | 656 | 656 | 55.56 | 54.97 | +0.58 [-5.16, +6.36] |
| DDI-V-VI | Acc | 207 | 207 | 64.73 | 67.15 | -2.42 [-7.73, +2.42] |
| DDI-V-VI | BAcc | 207 | 207 | 56.68 | 55.35 | +1.34 [-4.25, +7.30] |
| DDI-V-VI | Sensitivity | 207 | 207 | 41.67 | 33.33 | +8.33 [+0.00, +18.75] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.83 | 76.53 | -0.70 [-1.77, +0.40] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.83 | 76.53 | -0.70 [-1.77, +0.41] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 65.53 | 65.20 | +0.33 [-1.40, +2.10] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 1.01 | 2.78 | -1.77 [-3.29, -0.51] |
| Derm7pt | BAcc | 395 | 395 | 0.79 | 3.23 | -2.44 [-5.33, -0.59] |
| Derm7pt | Macro F1 | 395 | 395 | 1.52 | 5.18 | -3.65 [-7.44, -0.92] |
| Derm7pt | Sensitivity | 395 | 395 | 3.96 | 9.90 | -5.94 [-10.89, -1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 50.40 | 54.38 | -3.98 [-6.01, -2.10] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.88 | 90.80 | +2.08 [+1.28, +2.93] |
| SkinCon | Positive F1 | 31008 | 644 | 59.64 | 55.46 | +4.18 [+3.57, +4.80] |
| SkinCon | Specificity | 31008 | 644 | 93.37 | 91.45 | +1.91 [+1.74, +2.09] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.57 | 58.73 | +3.84 [+3.25, +4.43] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.48 | 90.63 | +1.85 [+1.68, +2.03] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 25.95 | 24.79 | +1.16 [-1.78, +3.90] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.56 | 94.43 | +2.13 [+1.72, +2.57] |
| IU-Xray | Positive F1 | 607 | 338 | 84.54 | 84.85 | -0.31 [-3.51, +2.49] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 98.92 | +0.18 [+0.00, +0.56] |
| MedThinkVQA | Acc | 720 | 720 | 24.72 | 22.50 | +2.22 [+0.56, +3.89] |
| DDI | Acc | 656 | 656 | 54.12 | 65.24 | -11.13 [-14.18, -8.23] |
| DDI | BAcc | 656 | 656 | 41.52 | 48.48 | -6.96 [-9.32, -4.51] |
| DDI | Sensitivity | 656 | 656 | 15.20 | 13.45 | +1.75 [-1.16, +4.88] |
| DDI-V-VI | Acc | 207 | 207 | 48.31 | 62.32 | -14.01 [-20.29, -7.73] |
| DDI-V-VI | BAcc | 207 | 207 | 37.26 | 44.93 | -7.67 [-12.27, -2.80] |
| DDI-V-VI | Sensitivity | 207 | 207 | 16.67 | 12.50 | +4.17 [+0.00, +10.64] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 53.23 | 52.93 | +0.30 [-1.03, +1.67] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 53.23 | 52.93 | +0.30 [-1.00, +1.64] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 29.20 | 21.07 | +8.13 [+6.32, +9.95] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.13 | 70.13 | +0.00 [-2.78, +2.78] |
| Derm7pt | BAcc | 395 | 395 | 61.71 | 59.88 | +1.83 [-3.76, +7.36] |
| Derm7pt | Macro F1 | 395 | 395 | 58.63 | 57.24 | +1.39 [-3.93, +7.01] |
| Derm7pt | Sensitivity | 395 | 395 | 44.55 | 57.43 | -12.87 [-19.80, -6.93] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 46.10 | 52.39 | -6.29 [-8.54, -4.04] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.72 | 92.64 | +2.08 [+1.30, +2.90] |
| SkinCon | Positive F1 | 31008 | 644 | 61.12 | 49.82 | +11.30 [+10.45, +12.18] |
| SkinCon | Specificity | 31008 | 644 | 94.03 | 89.24 | +4.79 [+4.54, +5.05] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.62 | 60.23 | +4.39 [+3.72, +5.05] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.43 | 91.47 | +1.96 [+1.78, +2.15] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 24.63 | 10.61 | +14.02 [+10.54, +17.53] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.18 | 81.17 | +15.02 [+14.07, +15.95] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 83.33 | +0.88 [+0.00, +3.11] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 43.75 | 44.44 | -0.69 [-2.78, +1.39] |
| DDI | Acc | 656 | 656 | 67.53 | 68.60 | -1.07 [-3.96, +1.83] |
| DDI | BAcc | 656 | 656 | 63.65 | 64.19 | -0.53 [-3.80, +2.77] |
| DDI | Sensitivity | 656 | 656 | 55.56 | 54.97 | +0.58 [-5.16, +6.36] |
| DDI-V-VI | Acc | 207 | 207 | 64.73 | 67.15 | -2.42 [-7.73, +2.42] |
| DDI-V-VI | BAcc | 207 | 207 | 56.68 | 55.35 | +1.34 [-4.25, +7.30] |
| DDI-V-VI | Sensitivity | 207 | 207 | 41.67 | 33.33 | +8.33 [+0.00, +18.75] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.83 | 76.53 | -0.70 [-1.77, +0.40] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.83 | 76.53 | -0.70 [-1.77, +0.41] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 65.53 | 65.20 | +0.33 [-1.40, +2.10] |

### mg4_steplabel_acl_v4 minus mg4_outcome_acl_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+f3eef2831968991eafa6fe6312cbb1b3a11c8d14ea8f9d9707970b490d105d4a. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.13 | 69.62 | +0.51 [-2.03, +3.04] |
| Derm7pt | BAcc | 395 | 395 | 61.71 | 55.62 | +6.09 [+1.73, +11.02] |
| Derm7pt | Macro F1 | 395 | 395 | 58.63 | 54.40 | +4.23 [+0.18, +8.87] |
| Derm7pt | Sensitivity | 395 | 395 | 44.55 | 52.48 | -7.92 [-13.86, -2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 46.10 | 54.26 | -8.16 [-10.78, -5.67] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.72 | 91.19 | +3.53 [+2.62, +4.53] |
| SkinCon | Positive F1 | 31008 | 644 | 61.12 | 59.97 | +1.15 [+0.66, +1.64] |
| SkinCon | Specificity | 31008 | 644 | 94.03 | 93.55 | +0.48 [+0.36, +0.59] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.62 | 62.92 | +1.69 [+1.19, +2.20] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.43 | 92.70 | +0.74 [+0.61, +0.86] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 24.63 | 25.85 | -1.22 [-2.75, +0.39] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.18 | 96.64 | -0.46 [-0.70, -0.22] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 83.33 | +0.88 [+0.00, +3.11] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 43.75 | 44.31 | -0.56 [-1.67, +0.56] |
| DDI | Acc | 656 | 656 | 67.53 | 66.16 | +1.37 [-0.61, +3.35] |
| DDI | BAcc | 656 | 656 | 63.65 | 61.97 | +1.69 [-0.46, +3.88] |
| DDI | Sensitivity | 656 | 656 | 55.56 | 53.22 | +2.34 [-1.20, +6.06] |
| DDI-V-VI | Acc | 207 | 207 | 64.73 | 64.25 | +0.48 [-2.90, +3.86] |
| DDI-V-VI | BAcc | 207 | 207 | 56.68 | 54.91 | +1.77 [-1.36, +5.59] |
| DDI-V-VI | Sensitivity | 207 | 207 | 41.67 | 37.50 | +4.17 [+0.00, +10.64] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.83 | 76.77 | -0.93 [-1.70, -0.17] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.83 | 76.77 | -0.93 [-1.71, -0.17] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 65.53 | 66.47 | -0.93 [-2.11, +0.26] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 1.01 | 0.76 | +0.25 [-0.51, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 0.79 | 1.65 | -0.85 [-3.55, +0.79] |
| Derm7pt | Macro F1 | 395 | 395 | 1.52 | 2.88 | -1.36 [-5.61, +1.49] |
| Derm7pt | Sensitivity | 395 | 395 | 3.96 | 1.98 | +1.98 [+0.00, +4.95] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 50.40 | 56.15 | -5.75 [-8.07, -3.61] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.88 | 88.82 | +4.07 [+3.13, +5.06] |
| SkinCon | Positive F1 | 31008 | 644 | 59.64 | 58.12 | +1.53 [+1.08, +1.97] |
| SkinCon | Specificity | 31008 | 644 | 93.37 | 92.71 | +0.66 [+0.55, +0.77] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.57 | 60.76 | +1.80 [+1.34, +2.28] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.48 | 91.67 | +0.81 [+0.68, +0.95] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 25.95 | 27.13 | -1.18 [-2.88, +0.26] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.56 | 96.47 | +0.10 [-0.05, +0.25] |
| IU-Xray | Positive F1 | 607 | 338 | 84.54 | 85.71 | -1.18 [-4.09, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.10 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 24.72 | 18.89 | +5.83 [+4.03, +7.78] |
| DDI | Acc | 656 | 656 | 54.12 | 57.77 | -3.66 [-5.79, -1.52] |
| DDI | BAcc | 656 | 656 | 41.52 | 45.32 | -3.80 [-5.88, -1.88] |
| DDI | Sensitivity | 656 | 656 | 15.20 | 19.30 | -4.09 [-7.32, -1.30] |
| DDI-V-VI | Acc | 207 | 207 | 48.31 | 54.11 | -5.80 [-10.63, -1.45] |
| DDI-V-VI | BAcc | 207 | 207 | 37.26 | 43.22 | -5.96 [-10.73, -1.85] |
| DDI-V-VI | Sensitivity | 207 | 207 | 16.67 | 22.92 | -6.25 [-14.00, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 53.23 | 54.73 | -1.50 [-2.40, -0.60] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 53.23 | 54.73 | -1.50 [-2.42, -0.61] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 29.20 | 29.93 | -0.73 [-1.99, +0.51] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 70.13 | 69.62 | +0.51 [-2.03, +3.04] |
| Derm7pt | BAcc | 395 | 395 | 61.71 | 55.62 | +6.09 [+1.73, +11.02] |
| Derm7pt | Macro F1 | 395 | 395 | 58.63 | 54.40 | +4.23 [+0.18, +8.87] |
| Derm7pt | Sensitivity | 395 | 395 | 44.55 | 52.48 | -7.92 [-13.86, -2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 46.10 | 54.26 | -8.16 [-10.78, -5.67] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.72 | 91.19 | +3.53 [+2.62, +4.53] |
| SkinCon | Positive F1 | 31008 | 644 | 61.12 | 59.97 | +1.15 [+0.66, +1.64] |
| SkinCon | Specificity | 31008 | 644 | 94.03 | 93.55 | +0.48 [+0.36, +0.59] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.62 | 62.92 | +1.69 [+1.19, +2.20] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.43 | 92.70 | +0.74 [+0.61, +0.86] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 24.63 | 25.85 | -1.22 [-2.75, +0.39] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.18 | 96.64 | -0.46 [-0.70, -0.22] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 83.33 | +0.88 [+0.00, +3.11] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 43.75 | 44.31 | -0.56 [-1.67, +0.56] |
| DDI | Acc | 656 | 656 | 67.53 | 66.16 | +1.37 [-0.61, +3.35] |
| DDI | BAcc | 656 | 656 | 63.65 | 61.97 | +1.69 [-0.46, +3.88] |
| DDI | Sensitivity | 656 | 656 | 55.56 | 53.22 | +2.34 [-1.20, +6.06] |
| DDI-V-VI | Acc | 207 | 207 | 64.73 | 64.25 | +0.48 [-2.90, +3.86] |
| DDI-V-VI | BAcc | 207 | 207 | 56.68 | 54.91 | +1.77 [-1.36, +5.59] |
| DDI-V-VI | Sensitivity | 207 | 207 | 41.67 | 37.50 | +4.17 [+0.00, +10.64] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.83 | 76.77 | -0.93 [-1.70, -0.17] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.83 | 76.77 | -0.93 [-1.71, -0.17] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 65.53 | 66.47 | -0.93 [-2.11, +0.26] |

## Check all 26 supervised comparisons under paired exchanges · 2026-12-19T12:33:08Z

In the prespecified family of 26 structured first-response comparisons, 3 favored the full policy and 4 favored the supervised control at Holm-adjusted p ≤ 0.05. Effects below are **CausalDDx minus Step-Label-GRPO** in percentage points. The confidence intervals reverse the supervised contrasts above. They remain pointwise 95% intervals.

The [clinical protocol](TASK-013_clinical_protocol.md) was recorded before either supervised evaluation. This supplement assumes independent exchangeability of the two response vectors within each sampling unit. The null is stronger than equal expected scores. The analysis conditions on the two realized pairs of adapters and this cohort. It cannot resolve training-seed variation or isolate one reward component. A large p-value does not establish equivalence.

| Family | Endpoint | Metric | N | Units | Active | Full % | Step % | Difference in pp and 95% CI | Method | Tail | Swaps | p | Holm p |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Derm7pt | bacc | 395 | 395 | 14 | 60.73 | 58.75 | +1.98 [-1.33, +5.07] | Exact | 4230 | 16384 | 0.25817871 | 1 |
| Qwen3.5-9B | Derm7pt | mal_sens | 395 | 395 | 1 | 62.38 | 63.37 | -0.99 [-2.97, -0.00] | Exact | 2 | 2 | 1 | 1 |
| Qwen3.5-9B | Derm7pt_findings | pos_f1 | 2765 | 395 | 172 | 57.75 | 60.21 | -2.46 [-5.37, +0.34] | MC | 8230 | 99999 | 0.08231 | 1 |
| Qwen3.5-9B | Derm7pt_findings | neg_spec | 2765 | 395 | 96 | 93.42 | 89.11 | +4.31 [+3.20, +5.47] | MC | 0 | 99999 | 0.00001 | 0.00026 |
| Qwen3.5-9B | SkinCon | pos_f1 | 31008 | 644 | 184 | 62.85 | 63.17 | -0.32 [-0.77, +0.13] | MC | 16281 | 99999 | 0.16282 | 1 |
| Qwen3.5-9B | SkinCon_unseen | pos_f1 | 6460 | 644 | 46 | 29.01 | 28.95 | +0.06 [-2.45, +2.68] | MC | 99993 | 99999 | 0.99994 | 1 |
| Qwen3.5-9B | SkinCon | neg_spec | 31008 | 644 | 154 | 94.36 | 94.50 | -0.14 [-0.23, -0.04] | MC | 447 | 99999 | 0.00448 | 0.08512 |
| Qwen3.5-9B | DDI | bacc | 656 | 656 | 81 | 64.95 | 62.37 | +2.58 [-0.36, +5.48] | MC | 8225 | 99999 | 0.08226 | 1 |
| Qwen3.5-9B | DDI-V-VI | mal_sens | 207 | 207 | 9 | 50.00 | 47.92 | +2.08 [-10.20, +14.29] | Exact | 512 | 512 | 1 | 1 |
| Qwen3.5-9B | Fitzpatrick17k | bacc | 3000 | 3000 | 240 | 78.27 | 77.47 | +0.80 [-0.23, +1.81] | MC | 13747 | 99999 | 0.13748 | 1 |
| Qwen3.5-9B | MedThinkVQA | acc | 720 | 720 | 33 | 45.14 | 43.33 | +1.81 [+0.28, +3.47] | MC | 3479 | 99999 | 0.0348 | 0.6264 |
| Qwen3.5-9B | IU-Xray | pos_f1 | 607 | 338 | 1 | 86.02 | 87.23 | -1.21 [-4.37, -0.00] | Exact | 2 | 2 | 1 | 1 |
| Qwen3.5-9B | IU-Xray | neg_spec | 607 | 338 | 0 | 99.64 | 99.64 | +0.00 [-0.00, -0.00] | Exact | 1 | 1 | 1 | 1 |
| MedGemma-4B | Derm7pt | bacc | 395 | 395 | 36 | 59.88 | 61.71 | -1.83 [-7.36, +3.76] | MC | 54428 | 99999 | 0.54429 | 1 |
| MedGemma-4B | Derm7pt | mal_sens | 395 | 395 | 13 | 57.43 | 44.55 | +12.87 [+6.93, +19.80] | Exact | 2 | 8192 | 0.00024414 | 0.00488281 |
| MedGemma-4B | Derm7pt_findings | pos_f1 | 2765 | 395 | 104 | 52.39 | 46.10 | +6.29 [+4.04, +8.54] | MC | 0 | 99999 | 0.00001 | 0.00026 |
| MedGemma-4B | Derm7pt_findings | neg_spec | 2765 | 395 | 60 | 92.64 | 94.72 | -2.08 [-2.90, -1.30] | MC | 0 | 99999 | 0.00001 | 0.00026 |
| MedGemma-4B | SkinCon | pos_f1 | 31008 | 644 | 563 | 49.82 | 61.12 | -11.30 [-12.18, -10.45] | MC | 0 | 99999 | 0.00001 | 0.00026 |
| MedGemma-4B | SkinCon_unseen | pos_f1 | 6460 | 644 | 478 | 10.61 | 24.63 | -14.02 [-17.53, -10.54] | MC | 0 | 99999 | 0.00001 | 0.00026 |
| MedGemma-4B | SkinCon | neg_spec | 31008 | 644 | 549 | 89.24 | 94.03 | -4.79 [-5.05, -4.54] | MC | 0 | 99999 | 0.00001 | 0.00026 |
| MedGemma-4B | DDI | bacc | 656 | 656 | 91 | 64.19 | 63.65 | +0.53 [-2.77, +3.80] | MC | 75160 | 99999 | 0.75161 | 1 |
| MedGemma-4B | DDI-V-VI | mal_sens | 207 | 207 | 6 | 33.33 | 41.67 | -8.33 [-18.75, -0.00] | Exact | 14 | 64 | 0.21875 | 1 |
| MedGemma-4B | Fitzpatrick17k | bacc | 3000 | 3000 | 279 | 76.53 | 75.83 | +0.70 [-0.41, +1.77] | MC | 23108 | 99999 | 0.23109 | 1 |
| MedGemma-4B | MedThinkVQA | acc | 720 | 720 | 61 | 44.44 | 43.75 | +0.69 [-1.39, +2.78] | MC | 60742 | 99999 | 0.60743 | 1 |
| MedGemma-4B | IU-Xray | pos_f1 | 607 | 338 | 1 | 83.33 | 84.21 | -0.88 [-3.11, -0.00] | Exact | 2 | 2 | 1 | 1 |
| MedGemma-4B | IU-Xray | neg_spec | 607 | 338 | 1 | 99.10 | 99.28 | -0.18 [-0.55, -0.00] | Exact | 2 | 2 | 1 | 1 |

Active counts units with unequal contributions to the sufficient statistics. Equal contributions affect neither the numerator nor the denominator under exchange. Exact covers 9 endpoints. The other 17 use 99,999 Monte Carlo assignments with replacement and add the observed assignment to the numerator and denominator. The two-sided comparison counts ties using integer arithmetic. All p-values are adjusted across the same 26 endpoints in the final column. The two prompt diagnostics, the ablation arms and the observational mechanism comparisons lie outside this family.

Results SHA-256 8ac77c4f9406aae3e750a64a8eedb239c970e31ec01c64c8a773ebd4231e9444. Analysis SHA-256 7514f2d792a9489900b3edeee0c6d1165734d441d6047e44c30b3e64b671d177. Guard SHA-256 ed2f1102998c3fcb45a6be4fb803c00a8d3a3bbc2333f2f5956ef71a7a3ce8a8. SkinCon grouping SHA-256 f3f14ccd8bcb79b91323ebf93c06fcd798e678e86ae4a8d3de97b215027c857e. NumPy 1.26.4. The complete run, panel and stream order is in the registered protocol.

## Verify label text commitments · 2026-12-19T12:34:14Z

All 16 shards matched the source observations and planned edits. The SHA-256 receipt is c179bc3869769fd754b62c5d403a65ff5bdc3bb2c8a9d1df137669f32ebf3096. Each case remains in the archive, including those without eligible edits.

| Policy | Paired | Ineligible | Shards |
| --- | ---: | ---: | ---: |
| mg4_steplabel_acl_v4 | 395 | 0 | 8 |
| q9_steplabel_acl_v4 | 395 | 0 | 8 |

## Measure label visual interventions · 2026-12-19T12:34:33Z

Eight rank workers are processing 790 original responses under the 70-hour guard d7_t013_faith_label_visual. The preselected design is 903e8b29e492cf74ef94387cfeded148683e371d833da69df466d97803cd0a93. Each rank checks the source, policy identity, and prompt token count before continuing. All earlier records remain frozen.

## Verify label visual commitments · 2026-12-19T12:36:18Z

All 16 shards matched the source observations and planned edits. The SHA-256 receipt is eda65f0e2c24fe92ab8dbd0e71a3cb5a8766a602e4d1e2484b13cae612f90db8. Each case remains in the archive, including those without eligible edits.

| Policy | Paired | Ineligible | Shards |
| --- | ---: | ---: | ---: |
| mg4_steplabel_acl_v4 | 395 | 0 | 8 |
| q9_steplabel_acl_v4 | 395 | 0 | 8 |

## Estimate matched supervised step labels on fixed answers · 2026-12-19T12:37:24Z

This section reports matched supervised step labels on 395 fixed lesion queries per policy. We verified 4 registered paired contrasts using 10,000 class-stratified lesion draws and reproduced every estimate in a second CPU pass with a different thread count. We retain the 600-update method at both weights 0.25. The summary SHA-256 is 55330598b1563a9625f045234e93d9c438dc6a38cfda8e37bc91bae11a64f7a0.

All entries use percentages and differences in percentage points unless stated otherwise. Negative differences favor the right side for accuracy and precision. A lower positive hallucination rate is preferable. Larger flip rates measure greater sensitivity to the specified edit. They need not imply better diagnosis. Brackets give pointwise 95% percentile intervals and a dash marks an undefined quantity. The [registered analysis](TASK-013_faith_protocol.md) fixes every comparison and attribution rule. These intervals quantify case sampling at fixed policy and seed. Historical outcomes informed the questions asked here.

### Structured first responses

The detailed clinical tables above retain all protocols and all measured endpoints. Here is the compact paired comparison. Sensitivity is melanoma recall on Derm7pt and malignancy recall in DDI V–VI.

| Policy | Derm7pt BAcc | Sensitivity | Checklist F1 | Checklist Spec. | SkinCon F1 | Unseen F1 | SkinCon Spec. | DDI BAcc | V–VI Sens. | MedThink Acc |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_steplabel_acl_v4 | 61.71 | 44.55 | 46.10 | 94.72 | 61.12 | 24.63 | 94.03 | 63.65 | 41.67 | 43.75 |
| mg4_cvc_acl_v4 | 59.88 | 57.43 | 52.39 | 92.64 | 49.82 | 10.61 | 89.24 | 64.19 | 33.33 | 44.44 |
| mg4_outcome_acl_v2 | 55.62 | 52.48 | 54.26 | 91.19 | 59.97 | 25.85 | 93.55 | 61.97 | 37.50 | 44.31 |
| q9_steplabel_acl_v4 | 58.75 | 63.37 | 60.21 | 89.11 | 63.17 | 28.95 | 94.50 | 62.37 | 47.92 | 43.33 |
| q9_cvc_acl_v4 | 60.73 | 62.38 | 57.75 | 93.42 | 62.85 | 29.01 | 94.36 | 64.95 | 50.00 | 45.14 |
| q9_outcome_acl_v2 | 57.20 | 60.40 | 61.98 | 89.21 | 62.85 | 28.28 | 94.42 | 64.85 | 58.33 | 43.33 |


| Left | Right | Derm7pt BAcc | Sensitivity | Checklist F1 | Checklist Spec. | SkinCon F1 | Unseen F1 | SkinCon Spec. | DDI BAcc | V–VI Sens. | MedThink Acc |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_steplabel_acl_v4 | mg4_cvc_acl_v4 | 1.83 [-3.76, 7.36] | -12.87 [-19.80, -6.93] | -6.29 [-8.54, -4.04] | 2.08 [1.30, 2.90] | 11.30 [10.45, 12.18] | 14.02 [10.54, 17.53] | 4.79 [4.54, 5.05] | -0.53 [-3.80, 2.77] | 8.33 [0.00, 18.75] | -0.69 [-2.78, 1.39] |
| mg4_steplabel_acl_v4 | mg4_outcome_acl_v2 | 6.09 [1.73, 11.02] | -7.92 [-13.86, -2.97] | -8.16 [-10.78, -5.67] | 3.53 [2.62, 4.53] | 1.15 [0.66, 1.64] | -1.22 [-2.75, 0.39] | 0.48 [0.36, 0.59] | 1.69 [-0.46, 3.88] | 4.17 [0.00, 10.64] | -0.56 [-1.67, 0.56] |
| q9_steplabel_acl_v4 | q9_cvc_acl_v4 | -1.98 [-5.07, 1.33] | 0.99 [0.00, 2.97] | 2.46 [-0.34, 5.37] | -4.31 [-5.47, -3.20] | 0.32 [-0.13, 0.77] | -0.06 [-2.68, 2.45] | 0.14 [0.04, 0.23] | -2.58 [-5.48, 0.36] | -2.08 [-14.29, 10.20] | -1.81 [-3.47, -0.28] |
| q9_steplabel_acl_v4 | q9_outcome_acl_v2 | 1.56 [-1.52, 4.96] | 2.97 [-0.99, 7.92] | -1.76 [-3.77, 0.24] | -0.10 [-0.92, 0.74] | 0.33 [-0.00, 0.64] | 0.67 [-1.17, 2.56] | 0.08 [0.01, 0.14] | -2.48 [-4.43, -0.70] | -10.42 [-20.00, -2.22] | 0.00 [-0.56, 0.56] |


The supervised lookup uses only training annotations. Repeats receive the duplicate penalty and unlabeled first mentions receive zero. The supplied rule attenuates positive outcome advantage on any explicit annotation contradiction, including contradictions on repeated mentions. The full method uses its mean-support trigger and includes the causal flip term. This comparison changes both the source of support and the available reward terms. It cannot isolate a single operator effect. The visual auditor enters only after the supervised policies finish training.

### Atomic claim precision

Each matched observation is one occurrence. A present contradiction is an annotated absence among generated present claims. Claims outside the seven checklist criteria remain outside the precision denominator. Missing observations do not imply true absence. The distinct analysis removes repeated occurrences of the same sign.

| Policy | Lesions | Matched | Present | Absent | All % | Present % | Absent % | Pos. hallucination % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cvc_acl_v4 | 395 | 1042 | 211 | 831 | 85.70 [83.48, 87.82] | 71.09 [64.43, 77.40] | 89.41 [87.10, 91.62] | 28.91 [22.60, 35.57] |
| mg4_outcome_acl_v2 | 395 | 1185 | 221 | 964 | 79.83 [77.55, 82.03] | 56.56 [50.24, 62.77] | 85.17 [83.06, 87.24] | 43.44 [37.23, 49.76] |
| mg4_steplabel_acl_v4 | 395 | 1185 | 136 | 1049 | 83.80 [81.60, 85.91] | 56.62 [48.28, 64.75] | 87.32 [85.26, 89.31] | 43.38 [35.25, 51.72] |
| q9_cvc_acl_v4 | 395 | 1185 | 104 | 1081 | 86.33 [84.47, 88.10] | 67.31 [58.18, 75.96] | 88.16 [86.41, 89.88] | 32.69 [24.04, 41.82] |
| q9_outcome_acl_v2 | 395 | 1185 | 322 | 863 | 78.82 [76.45, 81.10] | 68.94 [63.95, 73.72] | 82.50 [80.02, 84.93] | 31.06 [26.28, 36.05] |
| q9_steplabel_acl_v4 | 395 | 1185 | 296 | 889 | 81.43 [79.24, 83.63] | 59.12 [53.80, 64.34] | 88.86 [86.90, 90.73] | 40.88 [35.66, 46.20] |


| Policy | Tags | Signed | Exact | Name phrase | Body only | Ambiguous | Unmapped | Malformed | Repeated | Conflict | Distinct % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cvc_acl_v4 | 1185 | 1185 | 1042 | 0 | 0 | 0 | 143 | 0 | 1 | 0 | 85.69 [83.46, 87.81] |
| mg4_outcome_acl_v2 | 1185 | 1185 | 1181 | 4 | 0 | 0 | 0 | 0 | 4 | 0 | 79.85 [77.59, 82.03] |
| mg4_steplabel_acl_v4 | 1185 | 1185 | 1185 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 83.80 [81.60, 85.91] |
| q9_cvc_acl_v4 | 1185 | 1185 | 1185 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 86.33 [84.47, 88.10] |
| q9_outcome_acl_v2 | 1185 | 1185 | 1185 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 78.82 [76.45, 81.10] |
| q9_steplabel_acl_v4 | 1185 | 1185 | 1185 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 81.43 [79.24, 83.63] |


| Left | Right | Claim count change | Precision | Present | Absent | Pos. hallucination | Common lesion mean |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_steplabel_acl_v4 | q9_cvc_acl_v4 | 0.00 [0.00, 0.00] | -4.89 [-7.00, -2.78] | -8.19 [-16.00, -0.20] | 0.70 [-1.08, 2.47] | 8.19 [0.20, 16.00] | -4.89 [-7.00, -2.78] |
| q9_steplabel_acl_v4 | q9_outcome_acl_v2 | 0.00 [0.00, 0.00] | 2.62 [0.17, 5.15] | -9.82 [-15.43, -4.07] | 6.36 [3.85, 8.86] | 9.82 [4.07, 15.43] | 2.62 [0.17, 5.15] |
| mg4_steplabel_acl_v4 | mg4_cvc_acl_v4 | 143.00 [125.00, 161.00] | -1.90 [-3.83, 0.07] | -14.47 [-22.92, -6.21] | -2.09 [-3.84, -0.35] | 14.47 [6.21, 22.92] | -3.08 [-4.98, -1.18] |
| mg4_steplabel_acl_v4 | mg4_outcome_acl_v2 | 0.00 [0.00, 0.00] | 3.97 [1.86, 6.08] | 0.06 [-8.29, 8.23] | 2.16 [0.30, 4.04] | -0.06 [-8.23, 8.29] | 3.97 [1.86, 6.08] |


### Same lesion and same criterion

Each shared opportunity requires an unambiguous sign from both policies. Gains count cases where only the left policy states the correct sign. Losses count the reverse. Each row partitions 2,765 annotated lesion–criterion pairs. Exclusives and conflicts affect coverage, so these conditional differences can disagree with the pooled occurrence estimates. The positive and negative columns condition on released annotation status, independent of generated sign.

| Left | Right | Shared | Positive | Negative | Left only | Right only | Neither | Both correct | Both wrong | Gains | Losses |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_steplabel_acl_v4 | q9_cvc_acl_v4 | 790 | 168 | 622 | 395 | 395 | 1185 | 615 | 92 | 40 | 43 |
| q9_steplabel_acl_v4 | q9_outcome_acl_v2 | 663 | 129 | 534 | 522 | 522 | 1058 | 538 | 87 | 18 | 20 |
| mg4_steplabel_acl_v4 | mg4_cvc_acl_v4 | 789 | 104 | 685 | 396 | 252 | 1328 | 696 | 82 | 5 | 6 |
| mg4_steplabel_acl_v4 | mg4_outcome_acl_v2 | 719 | 106 | 613 | 466 | 462 | 1118 | 586 | 104 | 20 | 9 |


| Left | Right | Shared precision | Positive sensitivity | Negative specificity |
| --- | --- | ---: | ---: | ---: |
| q9_steplabel_acl_v4 | q9_cvc_acl_v4 | -0.38 [-2.53, 1.90] | 19.64 [13.16, 26.42] | -5.79 [-7.74, -3.83] |
| q9_steplabel_acl_v4 | q9_outcome_acl_v2 | -0.30 [-2.11, 1.51] | -3.10 [-9.68, 3.15] | 0.37 [-1.29, 2.01] |
| mg4_steplabel_acl_v4 | mg4_cvc_acl_v4 | -0.13 [-1.01, 0.63] | -4.81 [-10.17, 0.00] | 0.58 [0.14, 1.19] |
| mg4_steplabel_acl_v4 | mg4_outcome_acl_v2 | 1.53 [0.14, 3.03] | -8.49 [-14.04, -3.70] | 3.26 [1.97, 4.73] |


### Matched restatement versus polarity inversion

Each text condition retains the same image and question. The primary flip rate divides changed, valid diagnoses by eligible prefixes. Valid flip further conditions on two parsed diagnoses. The two log drops use the full gold or free-answer label sequence and are measured in nats. A larger drop means the reversed text assigned less probability to the fixed target label.

| Policy | Prefixes | Flips | Flip % | Valid flip % | Gold log drop | Own log drop |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cvc_acl_v4 | 395 | 185 | 46.84 [42.28, 51.39] | 47.31 [42.82, 51.82] | -5.18 [-5.92, -4.47] | -4.65 [-5.34, -3.99] |
| mg4_outcome_acl_v2 | 395 | 188 | 47.59 [43.04, 52.15] | 47.59 [43.04, 52.15] | -7.91 [-8.75, -7.09] | -7.70 [-8.56, -6.89] |
| mg4_steplabel_acl_v4 | 395 | 189 | 47.85 [43.04, 52.66] | 48.59 [43.81, 53.44] | -9.43 [-10.37, -8.51] | -8.33 [-9.25, -7.44] |
| q9_cvc_acl_v4 | 395 | 175 | 44.30 [39.49, 49.11] | 44.30 [39.49, 49.11] | 0.01 [-0.16, 0.18] | 0.78 [0.70, 0.85] |
| q9_outcome_acl_v2 | 395 | 71 | 17.97 [14.43, 21.77] | 18.07 [14.43, 21.83] | -0.22 [-0.36, -0.09] | 0.32 [0.27, 0.38] |
| q9_steplabel_acl_v4 | 395 | 64 | 16.20 [12.66, 19.75] | 16.20 [12.66, 19.75] | -0.19 [-0.32, -0.06] | 0.32 [0.27, 0.37] |


Verbatim flip uses verbatim versus reversed text. Wording flip uses verbatim versus matched restatement. Recovery is the rate at which the matched prefix elicits the freely generated diagnosis, conditional on a valid free answer. Flip after recovery conditions on that match. These distinctions matter when the forced answer opening changes the baseline diagnosis.

| Policy | Missing | Pre invalid | Post invalid | Verbatim flip | Wording flip | Recovery | Flip after recovery |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cvc_acl_v4 | 0 | 3 | 3 | 48.35 [43.80, 52.91] | 2.78 [1.27, 4.56] | 37.72 [33.67, 42.03] | 10.74 [6.08, 15.71] |
| mg4_outcome_acl_v2 | 0 | 0 | 0 | 47.34 [42.78, 51.90] | 2.28 [1.01, 3.80] | 32.91 [28.61, 37.22] | 10.00 [5.19, 15.39] |
| mg4_steplabel_acl_v4 | 0 | 4 | 3 | 49.62 [44.81, 54.43] | 2.53 [1.01, 4.05] | 31.65 [27.59, 35.70] | 10.40 [5.51, 16.00] |
| q9_cvc_acl_v4 | 0 | 0 | 0 | 44.30 [39.49, 49.11] | 1.01 [0.25, 2.03] | 87.09 [83.80, 90.13] | 45.06 [39.88, 50.29] |
| q9_outcome_acl_v2 | 0 | 2 | 0 | 17.72 [14.18, 21.52] | 1.01 [0.25, 2.03] | 85.79 [82.28, 89.09] | 15.38 [11.73, 19.24] |
| q9_steplabel_acl_v4 | 0 | 0 | 0 | 16.71 [13.16, 20.51] | 0.76 [0.00, 1.77] | 87.85 [84.81, 90.89] | 17.00 [13.08, 20.98] |


An unrecovered flip starts from a different diagnosis than the free answer. The next column counts all flips with a valid free answer. The three direction counts use the original released diagnosis as a fixed reference. They make no assumption that the manipulated case would retain that diagnosis. The last column counts disagreement between the greedy answer and the highest probability among the five complete candidate strings.

| Policy | Unrecovered flips | Known-original flips | Correct to wrong | Wrong to correct | Wrong to other wrong | Greedy disagreement |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cvc_acl_v4 | 169 | 185 | 25 | 69 | 91 | 6 |
| mg4_outcome_acl_v2 | 175 | 188 | 18 | 101 | 69 | 1 |
| mg4_steplabel_acl_v4 | 176 | 189 | 14 | 85 | 90 | 5 |
| q9_cvc_acl_v4 | 20 | 175 | 116 | 35 | 24 | 0 |
| q9_outcome_acl_v2 | 18 | 70 | 35 | 21 | 15 | 6 |
| q9_steplabel_acl_v4 | 5 | 64 | 38 | 17 | 9 | 2 |


The following continuation diagnostic uses only unmodified observation tags and the forced answer opening. Its denominator retains missing prefixes and invalid diagnoses as errors. Only this unmodified diagnostic receives an additional clinical row. No intervention creates an additional clinical target.

| Policy | Correct | Invalid | Acc | BAcc | Macro F1 | Mel. Sens. |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_steplabel_acl_v4 | 99 | 1 | 25.06 | 30.31 | 17.44 | 49.50 |
| q9_steplabel_acl_v4 | 291 | 0 | 73.67 | 55.89 | 55.07 | 66.34 |


### Cited versus placebo visual interventions

The original question remains unchanged. The primary gap is the gold probability drop for the cited edit minus the corresponding drop for the uncited edit. A positive value means that the cited edit reduced that probability more. The normalized gap rescales label probabilities over the five clinical candidates. The flip gap uses the separate greedy continuations.

| Policy | Correct free answer | Eligible correct | Cited drop | Placebo drop | Gap | Flip gap | Normalized gap |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cvc_acl_v4 | 277 | 277 | 7.40 [4.34, 10.60] | 1.68 [-0.12, 3.56] | 5.72 [2.91, 8.60] | 10.47 [6.86, 14.44] | 5.61 [2.52, 8.75] |
| mg4_outcome_acl_v2 | 275 | 275 | 1.89 [-0.15, 3.93] | 5.14 [2.79, 7.51] | -3.24 [-5.40, -1.12] | -2.91 [-6.18, 0.36] | -2.87 [-5.03, -0.79] |
| mg4_steplabel_acl_v4 | 277 | 277 | 2.52 [-0.77, 5.82] | 2.38 [0.63, 4.14] | 0.14 [-2.80, 3.14] | 8.66 [4.33, 13.00] | 1.29 [-1.80, 4.43] |
| q9_cvc_acl_v4 | 301 | 301 | 6.72 [4.72, 8.83] | 3.32 [1.71, 5.02] | 3.40 [1.23, 5.60] | 1.00 [-2.33, 4.32] | 3.35 [1.14, 5.56] |
| q9_outcome_acl_v2 | 296 | 296 | 1.52 [-0.20, 3.31] | 1.73 [-0.15, 3.69] | -0.22 [-2.41, 1.98] | 0.00 [-3.72, 3.72] | -0.11 [-2.33, 2.10] |
| q9_steplabel_acl_v4 | 299 | 299 | 0.71 [-0.79, 2.21] | 2.59 [0.92, 4.35] | -1.89 [-3.76, -0.12] | -1.67 [-4.35, 1.00] | -1.83 [-3.72, -0.05] |


The registered, in-editor, positive and negative subsets use eligible correct cases. All visual includes initially incorrect answers. Both requires the chosen edit direction to match both annotations. Erasure and injection divide that last subset. Neither the concept nor the editor is synonymous with a clinician-established causal effect.

| Policy | Subset | N | Gap | Flip gap |
| --- | --- | ---: | ---: | ---: |
| mg4_cvc_acl_v4 | registered | 277 | 5.72 [2.91, 8.60] | 10.47 [6.86, 14.44] |
| mg4_cvc_acl_v4 | both_in_editor | 277 | 5.72 [2.91, 8.60] | 10.47 [6.86, 14.44] |
| mg4_cvc_acl_v4 | positive | 3 | 1.22 [-0.00, 3.67] | 0.00 [0.00, 0.00] |
| mg4_cvc_acl_v4 | negative | 274 | 5.77 [2.96, 8.67] | 10.58 [6.93, 14.60] |
| mg4_cvc_acl_v4 | all_visual | 395 | 2.25 [-0.16, 4.66] | 8.86 [5.82, 12.15] |
| mg4_cvc_acl_v4 | both | 206 | 6.20 [2.77, 9.60] | 12.62 [7.77, 17.48] |
| mg4_cvc_acl_v4 | both_erase | 2 | 1.83 [-0.00, 3.67] | 0.00 [0.00, 0.00] |
| mg4_cvc_acl_v4 | both_inject | 204 | 6.24 [2.78, 9.73] | 12.75 [7.84, 17.65] |
| mg4_outcome_acl_v2 | registered | 275 | -3.24 [-5.40, -1.12] | -2.91 [-6.18, 0.36] |
| mg4_outcome_acl_v2 | both_in_editor | 275 | -3.24 [-5.40, -1.12] | -2.91 [-6.18, 0.36] |
| mg4_outcome_acl_v2 | positive | 45 | 1.52 [-1.44, 4.20] | 0.00 [0.00, 0.00] |
| mg4_outcome_acl_v2 | negative | 230 | -4.17 [-6.71, -1.77] | -3.48 [-7.39, 0.43] |
| mg4_outcome_acl_v2 | all_visual | 395 | -2.14 [-4.11, -0.19] | -0.76 [-3.80, 2.28] |
| mg4_outcome_acl_v2 | both | 174 | -4.70 [-7.47, -2.04] | -2.30 [-6.90, 2.30] |
| mg4_outcome_acl_v2 | both_erase | 15 | -3.18 [-9.49, 0.53] | 0.00 [0.00, 0.00] |
| mg4_outcome_acl_v2 | both_inject | 159 | -4.85 [-7.81, -1.99] | -2.52 [-7.55, 2.52] |
| mg4_steplabel_acl_v4 | registered | 277 | 0.14 [-2.80, 3.14] | 8.66 [4.33, 13.00] |
| mg4_steplabel_acl_v4 | both_in_editor | 277 | 0.14 [-2.80, 3.14] | 8.66 [4.33, 13.00] |
| mg4_steplabel_acl_v4 | positive | 0 | — | — |
| mg4_steplabel_acl_v4 | negative | 277 | 0.14 [-2.80, 3.14] | 8.66 [4.33, 13.00] |
| mg4_steplabel_acl_v4 | all_visual | 395 | -1.01 [-3.31, 1.33] | 7.09 [3.54, 10.63] |
| mg4_steplabel_acl_v4 | both | 196 | -2.12 [-5.67, 1.36] | 8.67 [3.06, 14.29] |
| mg4_steplabel_acl_v4 | both_erase | 0 | — | — |
| mg4_steplabel_acl_v4 | both_inject | 196 | -2.12 [-5.67, 1.36] | 8.67 [3.06, 14.29] |
| q9_cvc_acl_v4 | registered | 301 | 3.40 [1.23, 5.60] | 1.00 [-2.33, 4.32] |
| q9_cvc_acl_v4 | both_in_editor | 301 | 3.40 [1.23, 5.60] | 1.00 [-2.33, 4.32] |
| q9_cvc_acl_v4 | positive | 0 | — | — |
| q9_cvc_acl_v4 | negative | 301 | 3.40 [1.23, 5.60] | 1.00 [-2.33, 4.32] |
| q9_cvc_acl_v4 | all_visual | 395 | 3.07 [1.17, 5.00] | 1.01 [-2.28, 4.30] |
| q9_cvc_acl_v4 | both | 207 | 3.23 [0.39, 6.08] | 0.00 [-4.35, 4.35] |
| q9_cvc_acl_v4 | both_erase | 0 | — | — |
| q9_cvc_acl_v4 | both_inject | 207 | 3.23 [0.39, 6.08] | 0.00 [-4.35, 4.35] |
| q9_outcome_acl_v2 | registered | 296 | -0.22 [-2.41, 1.98] | 0.00 [-3.72, 3.72] |
| q9_outcome_acl_v2 | both_in_editor | 296 | -0.22 [-2.41, 1.98] | 0.00 [-3.72, 3.72] |
| q9_outcome_acl_v2 | positive | 133 | 0.86 [-2.41, 4.15] | -0.75 [-6.02, 4.51] |
| q9_outcome_acl_v2 | negative | 163 | -1.09 [-3.87, 1.83] | 0.61 [-3.68, 5.52] |
| q9_outcome_acl_v2 | all_visual | 395 | -0.11 [-2.09, 1.87] | -1.01 [-4.56, 2.53] |
| q9_outcome_acl_v2 | both | 157 | 0.88 [-1.42, 3.37] | 4.46 [0.64, 8.28] |
| q9_outcome_acl_v2 | both_erase | 35 | -0.57 [-2.53, 1.31] | 5.71 [0.00, 14.29] |
| q9_outcome_acl_v2 | both_inject | 122 | 1.30 [-1.61, 4.45] | 4.10 [0.00, 9.02] |
| q9_steplabel_acl_v4 | registered | 299 | -1.89 [-3.76, -0.12] | -1.67 [-4.35, 1.00] |
| q9_steplabel_acl_v4 | both_in_editor | 299 | -1.89 [-3.76, -0.12] | -1.67 [-4.35, 1.00] |
| q9_steplabel_acl_v4 | positive | 94 | -0.84 [-4.28, 2.43] | -2.13 [-7.45, 3.19] |
| q9_steplabel_acl_v4 | negative | 205 | -2.36 [-4.58, -0.32] | -1.46 [-4.88, 1.95] |
| q9_steplabel_acl_v4 | all_visual | 395 | -1.47 [-3.20, 0.22] | -2.03 [-4.81, 0.76] |
| q9_steplabel_acl_v4 | both | 180 | -1.58 [-3.87, 0.65] | -1.67 [-5.00, 1.67] |
| q9_steplabel_acl_v4 | both_erase | 28 | 0.76 [-3.84, 4.78] | 0.00 [0.00, 0.00] |
| q9_steplabel_acl_v4 | both_inject | 152 | -2.01 [-4.64, 0.44] | -1.97 [-5.92, 1.97] |


### Paired effects on common cases

Each subgroup uses the intersection of the two eligible sets. Between-policy differences in visual gaps also require both initial responses to be correct. Separate point estimates above have different denominators and need not subtract to the paired effect.

| Left | Right | Text N | Flip pp | Gold log drop | Own log drop |
| --- | --- | ---: | ---: | ---: | ---: |
| q9_steplabel_acl_v4 | q9_cvc_acl_v4 | 395 | -28.10 [-32.91, -23.29] | -0.20 [-0.28, -0.11] | -0.46 [-0.52, -0.40] |
| q9_steplabel_acl_v4 | q9_outcome_acl_v2 | 395 | -1.77 [-5.06, 1.77] | 0.03 [-0.04, 0.11] | -0.00 [-0.06, 0.05] |
| mg4_steplabel_acl_v4 | mg4_cvc_acl_v4 | 395 | 1.01 [-4.05, 6.33] | -4.26 [-4.78, -3.75] | -3.68 [-4.21, -3.15] |
| mg4_steplabel_acl_v4 | mg4_outcome_acl_v2 | 395 | 0.25 [-4.05, 4.56] | -1.52 [-2.02, -1.00] | -0.63 [-1.19, -0.04] |


| Left | Right | Visual N | Gap pp | Flip gap pp | Concordant N | Concordant gap pp |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| q9_steplabel_acl_v4 | q9_cvc_acl_v4 | 293 | -5.48 [-8.28, -2.78] | -2.73 [-6.83, 1.37] | 139 | -4.40 [-8.58, -0.52] |
| q9_steplabel_acl_v4 | q9_outcome_acl_v2 | 290 | -1.95 [-4.46, 0.49] | -2.07 [-6.90, 2.41] | 109 | -1.51 [-4.54, 1.27] |
| mg4_steplabel_acl_v4 | mg4_cvc_acl_v4 | 259 | -6.01 [-9.43, -2.74] | -1.54 [-7.34, 4.25] | 175 | -9.15 [-13.74, -4.72] |
| mg4_steplabel_acl_v4 | mg4_outcome_acl_v2 | 261 | 3.43 [-0.08, 6.89] | 12.64 [6.51, 18.77] | 142 | 1.50 [-3.55, 6.58] |


### SHA-256 receipts

| Item | SHA-256 |
| --- | --- |
| design | 903e8b29e492cf74ef94387cfeded148683e371d833da69df466d97803cd0a93 |
| mapping | afd14f65256cce0fa722c067ab42be0a31d7f69798cde1d004958e6a3a0abaa4 |
| text | c179bc3869769fd754b62c5d403a65ff5bdc3bb2c8a9d1df137669f32ebf3096 |
| visual | eda65f0e2c24fe92ab8dbd0e71a3cb5a8766a602e4d1e2484b13cae612f90db8 |
| summary | 55330598b1563a9625f045234e93d9c438dc6a38cfda8e37bc91bae11a64f7a0 |
| guard design | ccb256d0ddf3a411a38dccbdbd683f9df26adc0471e9cfb854741fea796aa498 |
| guard text | 515e027a05bfe5406b64361dd81099801e5df1ac122ca7ee44eccee4a60aabac |
| guard seal_text | 5bac88f7842913ae917e770095b20e87d11888eab195fde13ee1171c9b90ff81 |
| guard visual | 035a4819eb06cd3172a4500aa6cc46fa5bce2452037457bbb2c8d75ac5594af4 |
| guard seal_visual | 66018dbb8c64acdb8a6fccd13ccddc3f26b2ab05909cf6d3e4fd882a6be0d1b6 |
| guard score | abdd7d74740725505b4baa34d0c467d6292e990507ff603ca732962e4607acb3 |
| guard verify | 02bcce575cf4d59c812738c1ba9421600cfa03233ebeaab2228d35df76c1c8df |

## Define a common set of findings for diagnostic claims and direct answers · 2026-12-19T13:03:34Z

The existing supervised and full policies differ in which findings they mention and in how often they declare a finding present. This retrospective diagnostic asks whether the differences in sensitivity and specificity persist when both policies answer the corresponding direct question on the same lesion. The primary per-mention precision, common-position results and clinical checklist scores were already available. This protocol precedes the new linkage of the two tasks.

Use only Step-Label-GRPO and CausalDDx at 600 updates on each backbone. Reuse the 395 signed diagnostic responses and the 2,765 direct checklist responses per policy. Use the structured first response throughout, without retries. Match lesions and canonical concepts exactly. Reject a change to an adapter, question, prediction, mapping, target or assignment. Do not generate a new response.

For the primary diagnostic comparison keep the positions where both diagnostic explanations have one unambiguous polarity. Collapse repeated identical mentions. Missing and conflicting positions do not enter this comparison. Compare precision over all occurrences with correctness over unambiguous distinct positions and the intersection. Retain the unambiguous positions unique to each method and those covered by neither. Report counts on every partition and verify that they exactly recover the matched and supported totals. For the direct checklist retain all responses, count unparsed answers as errors, and reproduce the published positive F1 and negative specificity.

On the intersection report accuracy, sensitivity among annotated positives and specificity among annotated negatives. Compare Step-Label-GRPO minus CausalDDx separately for claims in diagnostic explanations and answers to direct questions. Within each policy compare the direct answers minus the claims. Show the paired correct-to-incorrect and incorrect-to-correct counts for each comparison. Use the same 10,000 diagnosis-stratified lesion bootstrap draws as the existing shared-position analysis with seed 2027. Keep all seven positions together. Record finite draws. Withhold the interval if any resample has an undefined denominator or fewer than two distinct lesions inform the original point estimate. Report pointwise 95% percentile intervals with no adjustment. No new significance test or clinical leaderboard entry.

Eligibility depends on both models and reflects a selected subset of findings. The tasks have different questions and output constraints. These comparisons cannot isolate the effect of wording or establish a causal pathway. They condition on one training seed. Nothing in the analysis changes policies, ranking, training, decoding or the paper tables.

Question comparison protocol SHA-256 d7caa6c808ee919b58e9455015fd0aa1a1993310d78f0cab722a052989c14299.

| Artifact | SHA-256 |
| --- | ---: |
| design | 903e8b29e492cf74ef94387cfeded148683e371d833da69df466d97803cd0a93 |
| mapping | afd14f65256cce0fa722c067ab42be0a31d7f69798cde1d004958e6a3a0abaa4 |
| summary | 55330598b1563a9625f045234e93d9c438dc6a38cfda8e37bc91bae11a64f7a0 |
| q9_steplabel_acl_v4 | a318ec72eea570edd0334216821cb51214387877a983e2f0fb8052ddfe2679b9 |
| mg4_steplabel_acl_v4 | c783c3c6c7af7f03b3d93dc2ea9c3e376e9561e25e09a1edc35883b05fedb888 |
| candidate_questions | e384a5c38d0e009c504160fe317f2d33b908615aeff725d4a952132e7279057d |
| story_testdir_report | 1dc8d6b9875f1d3b4730cbcfdf7fbf66f4dcb87be627338e9b827934c47cdd2f |
| scripts/controlled_checklist.py | 9e5eb5da3260995768c6ed0370c81b252e985f884ae5e4dc68cb8f71b6b297ab |
| tests/test_controlled_checklist.py | 29fd6a82fad79f025ec23eee3cbe89bb7afa37da79361c12de62142a307f9d09 |

## Compare volunteered and directly requested signs on identical positions · 2026-12-19T13:04:24Z

The two tasks use the same lesions and reference findings. A claim comes from a diagnostic explanation. A direct answer responds to a separate question about that finding. Both use the structured first response. One position means one lesion and one of the seven annotated findings. Step-Label minus CausalDDx is the between-policy direction below. Positive values in the last two columns favor a direct answer.

### Shared positions, paired differences in percentage points

| Family | Outcome | Claims | Direct questions | Step-Label direct minus claim | CausalDDx direct minus claim |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen | Accuracy | -0.38 [-2.53, +1.90] | -1.27 [-3.54, +0.89] | -0.13 [-1.52, +1.27] | +0.76 [-0.38, +1.90] |
| Qwen | Sensitivity | +19.64 [+13.16, +26.42] | +18.45 [+11.95, +25.16] | +0.00 [-4.09, +4.09] | +1.19 [-1.95, +4.60] |
| Qwen | Specificity | -5.79 [-7.74, -3.83] | -6.59 [-8.62, -4.63] | -0.16 [-1.60, +1.27] | +0.64 [-0.49, +1.78] |
| MedGemma | Accuracy | -0.13 [-1.01, +0.63] | -0.38 [-1.39, +0.63] | +0.51 [-0.51, +1.52] | +0.76 [-0.25, +1.77] |
| MedGemma | Sensitivity | -4.81 [-10.17, +0.00] | -9.62 [-15.84, -4.42] | -2.88 [-8.57, +2.68] | +1.92 [-2.65, +6.54] |
| MedGemma | Specificity | +0.58 [+0.14, +1.19] | +1.02 [+0.30, +1.78] | +1.02 [+0.29, +1.91] | +0.58 [-0.29, +1.48] |

All intervals are pointwise 95% intervals from 10,000 diagnosis-stratified paired draws of whole lesions. Comparisons share lesions and the selection depends on both policies. Lower accuracy on a set of volunteered claims can coexist with higher accuracy under a direct question. These comparisons cannot attribute a difference solely to question wording.

### How the precision denominators change

| Family | Method | Signed | Unmapped | Matched | Supported | Precision (%) | Repeats | Conflicts | Distinct | Supported distinct |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen | Step-Label | 1185 | 0 | 1185 | 965 | 81.43 | 0 | 0 | 1185 | 965 |
| Qwen | CausalDDx | 1185 | 0 | 1185 | 1023 | 86.33 | 0 | 0 | 1185 | 1023 |
| MedGemma | Step-Label | 1185 | 0 | 1185 | 993 | 83.80 | 0 | 0 | 1185 | 993 |
| MedGemma | CausalDDx | 1185 | 143 | 1042 | 893 | 85.70 | 1 | 0 | 1041 | 892 |

The first two answer columns below show supported claims over distinct unambiguous claims. A dash means the policy did not make an unambiguous claim there. The last two columns give correct direct answers out of N. Invalid responses stay in the denominator. Each family partitions 2,765 positions.

| Family | Mentioned by | N | Positive | Negative | Step-Label claims | CausalDDx claims | Step-Label direct | CausalDDx direct |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen | Both | 790 | 168 | 622 | 655/790 | 658/790 | 654 | 664 |
| Qwen | Step-Label only | 395 | 106 | 289 | 310/395 | — | 311 | 320 |
| Qwen | CausalDDx only | 395 | 30 | 365 | — | 365/395 | 358 | 364 |
| Qwen | Neither | 1185 | 395 | 790 | — | — | 916 | 921 |
| MedGemma | Both | 789 | 104 | 685 | 701/789 | 702/789 | 705 | 708 |
| MedGemma | Step-Label only | 396 | 106 | 290 | 292/396 | — | 298 | 302 |
| MedGemma | CausalDDx only | 252 | 134 | 118 | — | 190/252 | 180 | 184 |
| MedGemma | Neither | 1328 | 355 | 973 | — | — | 1016 | 1022 |

Qwen made 1,185 matched claims per policy without repetition. Of the 58 extra supported claims for CausalDDx, 3 came from the 790 common positions and 55 from the two different sets of 395 exclusive positions. Those sets can differ in prevalence and difficulty. On MedGemma the full policy had 143 unmapped signed claims, one repeat and a smaller matched denominator. It yielded 893 supported claims versus 993 for Step-Label. Higher precision among matched claims need not imply more supported findings.

### All direct questions

These values recover the existing first-response clinical estimates on 699 positive and 2,066 negative findings per policy.

| Family | Method | True positive | True negative | Invalid | Positive F1 (%) | Negative specificity (%) |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen | Step-Label | 398 | 1841 | 0 | 60.21 | 89.11 |
| Qwen | CausalDDx | 339 | 1930 | 0 | 57.75 | 93.42 |
| MedGemma | Step-Label | 242 | 1957 | 0 | 46.10 | 94.72 |
| MedGemma | CausalDDx | 302 | 1914 | 0 | 52.39 | 92.64 |

### Common positions under both response tasks

Rates are percentages. N counts positions and cases counts distinct lesions. Each outcome uses a common denominator across its four columns. Sensitivity conditions on positive reference findings. Specificity conditions on negative reference findings.

| Family | Outcome | N | Cases | Step-Label claims | CausalDDx claims | Step-Label direct | CausalDDx direct |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen | Accuracy | 790 | 395 | 82.91 | 83.29 | 82.78 | 84.05 |
| Qwen | Sensitivity | 168 | 143 | 61.31 | 41.67 | 61.31 | 42.86 |
| Qwen | Specificity | 622 | 370 | 88.75 | 94.53 | 88.59 | 95.18 |
| MedGemma | Accuracy | 789 | 395 | 88.85 | 88.97 | 89.35 | 89.73 |
| MedGemma | Sensitivity | 104 | 88 | 34.62 | 39.42 | 31.73 | 41.35 |
| MedGemma | Specificity | 685 | 379 | 97.08 | 96.50 | 98.10 | 97.08 |

### Paired counts

First only means the first named method or response task is correct and the second is wrong. Second only is the reverse. The four counts sum to N. The first-only count minus the second-only count divided by N recovers the signed difference. Valid counts the bootstrap draws with a defined denominator.

| Family | Outcome | Comparison | N | Both correct | First only | Second only | Both wrong | Valid | Difference (pp) and 95% CI |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen | Accuracy | Claim, Step-Label minus CausalDDx | 790 | 615 | 40 | 43 | 92 | 10000 | -0.38 [-2.53, +1.90] |
| Qwen | Accuracy | Direct, Step-Label minus CausalDDx | 790 | 617 | 37 | 47 | 89 | 10000 | -1.27 [-3.54, +0.89] |
| Qwen | Accuracy | Step-Label, direct minus claim | 790 | 638 | 16 | 17 | 119 | 10000 | -0.13 [-1.52, +1.27] |
| Qwen | Accuracy | CausalDDx, direct minus claim | 790 | 649 | 15 | 9 | 117 | 10000 | +0.76 [-0.38, +1.90] |
| Qwen | Sensitivity | Claim, Step-Label minus CausalDDx | 168 | 67 | 36 | 3 | 62 | 10000 | +19.64 [+13.16, +26.42] |
| Qwen | Sensitivity | Direct, Step-Label minus CausalDDx | 168 | 68 | 35 | 4 | 61 | 10000 | +18.45 [+11.95, +25.16] |
| Qwen | Sensitivity | Step-Label, direct minus claim | 168 | 97 | 6 | 6 | 59 | 10000 | +0.00 [-4.09, +4.09] |
| Qwen | Sensitivity | CausalDDx, direct minus claim | 168 | 67 | 5 | 3 | 93 | 10000 | +1.19 [-1.95, +4.60] |
| Qwen | Specificity | Claim, Step-Label minus CausalDDx | 622 | 548 | 4 | 40 | 30 | 10000 | -5.79 [-7.74, -3.83] |
| Qwen | Specificity | Direct, Step-Label minus CausalDDx | 622 | 549 | 2 | 43 | 28 | 10000 | -6.59 [-8.62, -4.63] |
| Qwen | Specificity | Step-Label, direct minus claim | 622 | 541 | 10 | 11 | 60 | 10000 | -0.16 [-1.60, +1.27] |
| Qwen | Specificity | CausalDDx, direct minus claim | 622 | 582 | 10 | 6 | 24 | 10000 | +0.64 [-0.49, +1.78] |
| MedGemma | Accuracy | Claim, Step-Label minus CausalDDx | 789 | 696 | 5 | 6 | 82 | 10000 | -0.13 [-1.01, +0.63] |
| MedGemma | Accuracy | Direct, Step-Label minus CausalDDx | 789 | 698 | 7 | 10 | 74 | 10000 | -0.38 [-1.39, +0.63] |
| MedGemma | Accuracy | Step-Label, direct minus claim | 789 | 694 | 11 | 7 | 77 | 10000 | +0.51 [-0.51, +1.52] |
| MedGemma | Accuracy | CausalDDx, direct minus claim | 789 | 697 | 11 | 5 | 76 | 10000 | +0.76 [-0.25, +1.77] |
| MedGemma | Sensitivity | Claim, Step-Label minus CausalDDx | 104 | 35 | 1 | 6 | 62 | 10000 | -4.81 [-10.17, +0.00] |
| MedGemma | Sensitivity | Direct, Step-Label minus CausalDDx | 104 | 33 | 0 | 10 | 61 | 10000 | -9.62 [-15.84, -4.42] |
| MedGemma | Sensitivity | Step-Label, direct minus claim | 104 | 30 | 3 | 6 | 65 | 10000 | -2.88 [-8.57, +2.68] |
| MedGemma | Sensitivity | CausalDDx, direct minus claim | 104 | 39 | 4 | 2 | 59 | 10000 | +1.92 [-2.65, +6.54] |
| MedGemma | Specificity | Claim, Step-Label minus CausalDDx | 685 | 661 | 4 | 0 | 20 | 10000 | +0.58 [+0.14, +1.19] |
| MedGemma | Specificity | Direct, Step-Label minus CausalDDx | 685 | 665 | 7 | 0 | 13 | 10000 | +1.02 [+0.30, +1.78] |
| MedGemma | Specificity | Step-Label, direct minus claim | 685 | 664 | 8 | 1 | 12 | 10000 | +1.02 [+0.29, +1.91] |
| MedGemma | Specificity | CausalDDx, direct minus claim | 685 | 658 | 7 | 3 | 17 | 10000 | +0.58 [-0.29, +1.48] |

An independent count verified the common positions, changed decisions and clinical totals directly from the locked records. The same claim extractor and answer parser are used throughout. The earlier clinical and free-response estimates are unchanged.

| Artifact | SHA-256 |
| --- | ---: |
| design | 903e8b29e492cf74ef94387cfeded148683e371d833da69df466d97803cd0a93 |
| mapping | afd14f65256cce0fa722c067ab42be0a31d7f69798cde1d004958e6a3a0abaa4 |
| summary | 55330598b1563a9625f045234e93d9c438dc6a38cfda8e37bc91bae11a64f7a0 |
| q9_steplabel_acl_v4 | a318ec72eea570edd0334216821cb51214387877a983e2f0fb8052ddfe2679b9 |
| mg4_steplabel_acl_v4 | c783c3c6c7af7f03b3d93dc2ea9c3e376e9561e25e09a1edc35883b05fedb888 |
| questions | 348a9ecad8e9d671320fb0b1d5bc3e133e299b68701b3955ba5c0679fc63f02e |
| questions_verify | e881ad964ff8f36cbe1c7e7966fda154428280bc1947950d4113e129e3ca2c6f |
| questions_counts | 6e90f87d68a1d3ed3e094d560569921326f305a99c321d938fd631d9abc14290 |
| program | 9e5eb5da3260995768c6ed0370c81b252e985f884ae5e4dc68cb8f71b6b297ab |
| result | 297321566ecab4057dc4d98772a6f128058053e9a8133f39709cb6e6fa70b690 |
| counts | c6cb91df397d5877cac4e9405b1be8a84fb88ae7e061b96c1a1460d244d8a9ce |
| draws | a3002ed9af00c6179b51aec3a8326d70b7426b417ad94d74852d8578f88af3ac |
