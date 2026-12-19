# TASK-013 · Start mg4_cvc_noflip_acl_v4

## Start mg4_cvc_noflip_acl_v4 · 2026-12-19T12:36:36Z

The 70-hour guard registered mg4_cvc_noflip_acl_v4 at 2026-12-19T12:36:34.425280+00:00 with registered training source 26820b43d36cb2bce69da0aedadb86e124ba86f2. The launch revision is 84e7af9512de72d6b2770d502e98c67243766260. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25 and flip coefficient 0.25 where enabled. This comparison changes mode, run in the full training command.

## mg4_cvc_noflip_acl_v4 step=3 elapsed=0.068h · 2026-12-19T12:41:21Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 78.91%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,622 tokens. Mean update time was 14.18 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 428cd11a257920588389e24fba359d22e0791c6e190a85094b463a8c0a48d8cb. Snapshot f64f008965e3fc6e59dab2966fe76371124f70259791d8f71dc68e7741158f83 across 17 files. Audit f6f615ce0b5bb796091f4e0fb841b7a5611c77030ebc80511a3435cbdb24b08c. Signed rank receipts fb49d226b5f2987f40a578e7a1c6709100c5a8278725be189c7cae84818f4a5a.

The screened development monitor reproduced 87.46% positive F1 and 88.34% specificity on SkinCon. The checklist values were 45.03% and 91.93%. The endpoint remains step 600. The audited training log has 0 flip-eligible responses and 86 attenuated responses.
