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
