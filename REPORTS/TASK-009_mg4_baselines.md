# TASK-009 · Start mg4_occlusion_acl_v2

## Start mg4_occlusion_acl_v2 · 2026-12-18T06:41:12Z

The 70-hour guard registered mg4_occlusion_acl_v2 at 2026-12-18T06:41:10.779704+00:00. Four rollout and four policy ranks use the same locked SFT adapter and prompt schedule for 600 updates with training seed 2027. The fixed batch contains 32 prompts and eight continuations per prompt. The first extra snapshot is at step 3.

## mg4_occlusion_acl_v2 step=3 elapsed=0.065h · 2026-12-18T06:45:39Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 3/600 updates. Elapsed time is 232.2 seconds. Training accuracy averaged 79.17%, validity 100.00000% (0 invalid of 768) and update time 9.14 seconds. Peak policy allocation was 29.41 GiB. Status RUNNING.

The order digest is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. The adapter digest is e1e700c222905fe5df1af802d750e910cc8e416c60af0c5697e3b4b5dfd1ee80. Full checkpoint SHA-256 60d274ba7de239a2cc0a979c590931ce27ba769cb50064e53c1ae92923910756 across 17 files and 2,297,886,972 bytes. Local checkpoint /225045038/CausalDDx/checkpoints/mg4_occlusion_acl_v2/step_0000003.

After whole-case exclusions, development positive F1 and specificity are 87.54% and 87.73% on 301 SkinCon decisions and 48.42% and 89.88% on 1,267 checklist decisions. The terminal step is fixed.
