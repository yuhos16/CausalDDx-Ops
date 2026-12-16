# TASK-004 · Start mg4_sft_acl_v1

## Start mg4_sft_acl_v1 · 2026-12-16T21:41:47Z

Eight ZeRO-2 ranks started the three-epoch SFT comparison on medgemma_4b. Each rank uses 8 examples per microbatch and eight workers. The global batch is 64 and the initial learning rate is 2e-4. The development-selected adapter will seed every matched RL arm. Training uses 56,351 format-diverse questions over 47,688 source cases. The 697 held-out validation items are unchanged. The first diagnostic save is at step 3.
