# TASK-008 · Start q9_cvc_acl_v6

## Start q9_cvc_acl_v6 · 2026-12-18T03:51:13Z

The 70-hour guard registered q9_cvc_acl_v6 at 2026-12-18T03:51:11.730563+00:00. Four rollout and four policy ranks use the same locked SFT adapter and prompt schedule for 600 updates with training seed 2027. The fixed batch contains 32 prompts and eight continuations per prompt. The first extra snapshot is at step 3.

## q9_cvc_acl_v6 step=3 elapsed=0.090h · 2026-12-18T03:56:56Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 3/600 updates. Elapsed time is 322.4 seconds. Training accuracy averaged 80.86%, validity 100.00% and update time 14.90 seconds. Peak policy allocation was 41.83 GiB. Status RUNNING.

The order digest is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. The adapter digest is bdcb776978e80b1d6602cb6feb7e0608b18c303ccca1011a080d35fa0afc1651. Full checkpoint SHA-256 9311ce45ef27e5aa72f5763104e1780df7eb898ee8eb3359239868b9ca900bc9 across 17 files and 932,377,594 bytes. Local checkpoint /225045038/CausalDDx/checkpoints/q9_cvc_acl_v6/step_0000003.

After whole-case exclusions, development positive F1 and specificity are 89.13% and 90.80% on 301 SkinCon decisions and 42.49% and 96.88% on 1,267 checklist decisions. The terminal step is fixed.

## q9_cvc_acl_v6 step=169 elapsed=0.572h · 2026-12-18T04:25:54Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 169/600 updates. Elapsed time is 2057.9 seconds. Training accuracy averaged 80.34%, validity 100.00% and update time 10.35 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING.

The order digest is 710e6e950eaa3fec615b197cfc301b0591ba6230c636d060e63ca8363a1f1689. The adapter digest is 6db6af6de7e38a32473309ec86daefd8ca7f5dee4a6fe25382ffa63ee5c0eec6. Full checkpoint SHA-256 f950e818c7dbbf174882b2b6c0eab6c0491a68cd5a8d5902cd8d89320f3616dd across 17 files and 932,432,942 bytes. Local checkpoint /225045038/CausalDDx/checkpoints/q9_cvc_acl_v6/step_0000169.

After whole-case exclusions, development positive F1 and specificity are 87.72% and 86.50% on 301 SkinCon decisions and 56.94% and 92.57% on 1,267 checklist decisions. The terminal step is fixed.
