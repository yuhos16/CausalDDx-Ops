# TASK-022 · Audit details

## Registered Qwen comparison · 2026-12-22T20:14:48Z

The first run uses the same 2027 prompt stream as the locked method. Direct CF binding remains active while accuracy and format are the only GRPO rewards. The other two policies use the full approved recipe at training seeds 2028 and 2029. The three schedules and per-run settings are pinned before training. No held-out result enters a training decision.

Code revision 548909830416d5af00c156b134fefd32ed2555de. Calibration and sample selection remain frozen. Additional clinical and mechanistic measurements will appear only after their paired checks.

| Frozen comparator | Training history | Step 600 audit |
| --- | ---: | ---: |
| q9_cfbind_g045_v2 | b968009dfe83f09b0d5cc12006b182ccdc188c187f28897557a168fa8a29a0fa | f5bbb1073fa87703aea324632225512e355a72c924ddfb53ad53749dc1199f89 |
| q9_sonly_ont_v2 | d49184976103004ff376b11f7c9bb8cbca4578a29cde3fed30d20ae219c93d73 | 51d028dfa3011ed3f4d072d59ed149704f7e89e8c81391233789d8d356a24760 |

## Verify the outcome-only path and three training streams · 2026-12-22T20:15:46Z

Three 600-update Qwen runs use direct binding at 0.045, a margin of 0.30, the detached intact anchor, Smooth L1 beta 0.25 and a unit loss cap. Gamma and the scalar flip coefficient are zero. Calibration, SFT and FiLM are unchanged. Design digest 64fdd4528bd1346ff134db819002115196adce98569b81bb998710ce376c49d8.

The 38 focused tests verify zero additional process gradient in the first cell, unchanged cited and placebo assignments on fixed trajectories, bitwise binding replay, the comparison graph and sample SD. The ACL regression suite passed 1,905 tests. The 2027 ablation reproduces the locked prompt stream. The other two runs have distinct prompt and rollout draws. Outcome and S-Only Ont comparisons use the 2027 controls in every run. The ablation also has a paired comparison against the full 2027 model. All intervals use 10,000 case resamples.

## Start q9_cfbind_noproc_g045_v2 · 2026-12-22T20:16:06Z

The 70-hour guard registered q9_cfbind_noproc_g045_v2 at 2026-12-22T20:16:04.269693+00:00 with registered training source 548909830416d5af00c156b134fefd32ed2555de. The launch revision is 548909830416d5af00c156b134fefd32ed2555de. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.0, flip coefficient 0.0 and binding coefficient 0.045. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f.
