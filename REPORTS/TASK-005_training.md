# TASK-005 · Start q9_cvc_acl_v4

## Start q9_cvc_acl_v4 · 2026-12-17T04:12:58Z

The 70-hour guard registered q9_cvc_acl_v4 at 2026-12-17T04:12:56.294465+00:00. Four rollout and four policy ranks use the same locked SFT adapter and prompt schedule for 600 updates with training seed 2027. The fixed batch contains 32 prompts and eight continuations per prompt. The first extra snapshot is at step 3.

## q9_cvc_acl_v4 step=3 elapsed=0.088h · 2026-12-17T04:18:25Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 3/600 updates. Elapsed time is 315.3 seconds. Training accuracy averaged 81.25%, validity 100.00% and update time 14.99 seconds. Peak policy allocation was 41.84 GiB. Status RUNNING.

The order digest is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. The adapter digest is 4fffbd6a80007a64c304454681974712106ef03b8f42ffcd2c58195d38da51f5. Local checkpoint /225045038/CausalDDx/checkpoints/q9_cvc_acl_v4/step_0000003.

Development F1 and specificity are 88.89% and 90.29% on 323 SkinCon decisions and 42.15% and 96.90% on 1,274 checklist decisions. The terminal step is fixed.
