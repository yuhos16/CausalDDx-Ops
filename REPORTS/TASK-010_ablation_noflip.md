# TASK-010 · Start q9_cvc_noflip_acl_v4

## Start q9_cvc_noflip_acl_v4 · 2026-12-18T10:21:03Z

The 70-hour guard registered q9_cvc_noflip_acl_v4 at 2026-12-18T10:21:01.128860+00:00. Four rollout and four policy ranks use the same locked SFT adapter and prompt schedule for 600 updates with training seed 2027. The fixed batch contains 32 prompts and eight continuations per prompt. The first extra snapshot is at step 3. Disable key selection and the answer-flip term. Retain the faithfulness gate, malignant miss penalty, parent credit, duplicate suppression and all other process rewards.

## q9_cvc_noflip_acl_v4 step=3 elapsed=0.066h · 2026-12-18T10:25:23Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 3/600 updates. Elapsed time is 236.0 seconds. Training accuracy averaged 80.73%, validity 100.00000% (0 invalid of 768) and update time 13.28 seconds. Peak policy allocation was 41.84 GiB. Status RUNNING.

The order digest is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. The adapter digest is 5a5b9605d4755272310ab25ea7e3ca632d9396e64dc0630c0ded7c8bd6a3b3d1. Full checkpoint SHA-256 3994e733af12cc11749374f4614efcf1acc7d7db4e922e31427fff2ab368ec06 across 17 files and 932,378,036 bytes. Local checkpoint /225045038/CausalDDx/checkpoints/q9_cvc_noflip_acl_v4/step_0000003.

No answer-flip key or contribution across 768 continuations. Logged 67 gated responses, 15 clinical penalties and 5 partial credits.

After whole-case exclusions, development positive F1 and specificity are 89.13% and 90.80% on 301 SkinCon decisions and 43.40% and 96.77% on 1,267 checklist decisions. The terminal step is fixed.
