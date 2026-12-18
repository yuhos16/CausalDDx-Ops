# TASK-011 · Training budget and differential verification

## Schedule and comparison design · 2026-12-18T12:20:19Z

The initial publication export verified 23 files. The [scaling protocol](TASK-011_scaling_1800.md) seals 1,800 updates, a matched 19,200-slot prefix and the development-only selection rule. The planned 57,600 visits reach 34,851 unique prompts. All clinical horizons remain fixed. Matched learners will restore the four terminal optimizer states. Earlier checkpoints and all 968 historical ledger rows remain immutable.

## Start q9_outcome_acl_1800 from the independent terminal copy · 2026-12-18T12:20:53Z

Registered the four-plus-four guard for q9_outcome_acl_1800. All 13 checkpoint files were copied without shared inodes and compared to q9_outcome_acl_v2. The optimizer partitions and RNG archives were checked separately. The guard limits the job to 70 hours. The first post-boundary checkpoint at 603 must verify live optimizer, RNG and reference replays before the continuation is credited. Seed receipt bef159c3d5555bd73034ed61708ba083d062fc330dac41e3c4daa4a070731208. [Details](TASK-011_scaling_1800.md).
