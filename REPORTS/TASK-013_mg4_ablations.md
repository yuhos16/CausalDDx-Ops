# TASK-013 · Start mg4_cvc_noflip_acl_v4

## Start mg4_cvc_noflip_acl_v4 · 2026-12-19T12:36:36Z

The 70-hour guard registered mg4_cvc_noflip_acl_v4 at 2026-12-19T12:36:34.425280+00:00 with registered training source 26820b43d36cb2bce69da0aedadb86e124ba86f2. The launch revision is 84e7af9512de72d6b2770d502e98c67243766260. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25 and flip coefficient 0.25 where enabled. This comparison changes mode, run in the full training command.

## mg4_cvc_noflip_acl_v4 step=3 elapsed=0.068h · 2026-12-19T12:41:21Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 78.91%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,622 tokens. Mean update time was 14.18 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 428cd11a257920588389e24fba359d22e0791c6e190a85094b463a8c0a48d8cb. Snapshot f64f008965e3fc6e59dab2966fe76371124f70259791d8f71dc68e7741158f83 across 17 files. Audit f6f615ce0b5bb796091f4e0fb841b7a5611c77030ebc80511a3435cbdb24b08c. Signed rank receipts fb49d226b5f2987f40a578e7a1c6709100c5a8278725be189c7cae84818f4a5a.

The screened development monitor reproduced 87.46% positive F1 and 88.34% specificity on SkinCon. The checklist values were 45.03% and 91.93%. The endpoint remains step 600. The audited training log has 0 flip-eligible responses and 86 attenuated responses.

## mg4_cvc_noflip_acl_v4 step=187 elapsed=0.552h · 2026-12-19T13:10:36Z

Verified 187 optimizer updates and 47,872 sampled responses. Mean training accuracy was 76.04%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,969,135 tokens. Mean update time was 9.34 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order ab610a67418c8a1d647ba0d98de2a006c3c7e8431a03b665b166201e802ef8ff. Adapter fbcc6cc224f395638f52395e9c34af6528a408aba48fe6d9c61a3fbd97c5a55e. Snapshot e94ae469c11099e44ef9b8b40a04c62ce7556c7196fc9f3b57019be36730df76 across 17 files. Audit 913d791c68b967bc85a257c9ebf8f385e8ba953f04a590590b22aa7fb3660037. Signed rank receipts baa9b9a967b9d2fac05ec79d0ea5c2fc90d5146ad20632c5fc6faa61bbfd181b.

The screened development monitor reproduced 87.14% positive F1 and 87.73% specificity on SkinCon. The checklist values were 35.37% and 95.80%. The endpoint remains step 600. The audited training log has 0 flip-eligible responses and 3,487 attenuated responses.

## mg4_cvc_noflip_acl_v4 step=200 elapsed=0.596h · 2026-12-19T13:13:08Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.25%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,176,789 tokens. Mean update time was 9.30 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 9636d4049d977bc311ba3979172296053fd9899e0bce9ce505a5a9aa226bf42e. Snapshot 18e7725272ad3799eadf0a713812cee3e2a8034df0de3fa1db6e9e99e5d8f81f across 17 files. Audit b5f16a3946e4fe4d45ec71e0029fbec2933353af14738316aee3c4b276838c7d. Signed rank receipts 0d5cdaaa14647db9a88da853a7c8e3900e4aa8e95979138aedfd498cac240773.

The screened development monitor reproduced 87.14% positive F1 and 87.73% specificity on SkinCon. The checklist values were 34.65% and 95.80%. The endpoint remains step 600. The audited training log has 0 flip-eligible responses and 3,627 attenuated responses.

## mg4_cvc_noflip_acl_v4 step=396 elapsed=1.080h · 2026-12-19T13:42:14Z

Verified 396 optimizer updates and 101,376 sampled responses. Mean training accuracy was 77.42%, with 16 invalid traces and 0 at the token limit. The ranks generated 6,367,337 tokens. Mean update time was 8.99 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 47fd416002985de0c507c405b57679631588523891c1d7e2a022ea0c7186586e. Adapter 2474d4698ffb456cd1cfe8fc078a5256d7a3d7bedf8b7d99b2dea5f0770d879e. Snapshot b4babf169194c38874679edf2825cd4dacf3bca68e514e3e331218142b2c7869 across 17 files. Audit 6f5955e3ad19dbf06ff359bb1a56f94af04c5df61090bcb1d89fa1f189105023. Signed rank receipts 5a6af69b9044610f656d7ba23ddad87536af3df89946de37831ac1f8426bdf81.

The screened development monitor reproduced 87.14% positive F1 and 87.73% specificity on SkinCon. The checklist values were 54.24% and 90.10%. The endpoint remains step 600. The audited training log has 0 flip-eligible responses and 5,661 attenuated responses.

## mg4_cvc_noflip_acl_v4 step=400 elapsed=1.101h · 2026-12-19T13:43:30Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.47%, with 16 invalid traces and 0 at the token limit. The ranks generated 6,433,175 tokens. Mean update time was 8.98 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter f9639790cb323d2638b56520af560b874ca3ef2ae5ceb7da4a4b260bfbf7b65f. Snapshot 53ee445af973e336bf2655b97dea899e843370fc84eb7e8745481176cea2f1ec across 17 files. Audit 9067e18b9fb20291ed21d16a98a975bf2286547cd18718d239b40ecd6e8ac9e5. Signed rank receipts 84728a213dba0e28b1ade20ea55a36df991925f5e7be4d46dafc55d9a7cabafd.

The screened development monitor reproduced 87.54% positive F1 and 87.73% specificity on SkinCon. The checklist values were 54.80% and 86.76%. The endpoint remains step 600. The audited training log has 0 flip-eligible responses and 5,675 attenuated responses.
