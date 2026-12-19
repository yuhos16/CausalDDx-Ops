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
