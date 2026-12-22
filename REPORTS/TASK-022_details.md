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

## q9_cfbind_noproc_g045_v2 step=3 elapsed=0.054h · 2026-12-22T20:20:05Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 80.47%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,402 tokens. Mean update time was 18.59 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 5eb79855fd4f4989a1bf9bd2c458c8344bd57851785cc1f47d4b4ef65a3b9664. Snapshot d609ada00f44e1bca0cc20dd320f080edcca0fc8ca4e268a4868c97a08509be2 across 17 files. Audit 18ca91791a41772bc0c44dc30b59f2d588cc9570e531c013d6ffe7e836dfdd4f. Signed rank receipts 8e52f7814f6adcbe0094b559401660821c52347d13eae32d68a43a540b5aad42.

The independent receipt calculation verified 1,269 directed observations, 0 repeated observations, 0 attenuated responses and 321 cited and placebo comparisons. Positive unscaled contrasts occurred on 290 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.133522, mean placebo minus cited log probability 1.035148, active fraction 0.444583, and mean squared placebo drift 0.052063. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 321 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.
