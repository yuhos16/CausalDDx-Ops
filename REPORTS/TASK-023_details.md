# TASK-023 · Audit details

## Registered MedGemma comparison · 2026-12-23T05:17:21Z

The first run uses the same 2027 prompt stream as the locked method. Observation-conditioned CF binding remains active while accuracy and format are the only GRPO rewards. The other two policies use the full approved recipe at training seeds 2028 and 2029. The three schedules and per-run settings are pinned before training. No held-out result enters a training decision.

Code revision 06207379d448db674a2a3d3cd6af6e1a89a29c6d. Calibration and sample selection remain frozen. Additional clinical and mechanistic measurements will appear only after their paired checks.

| Frozen comparator | Training history | Step 600 audit |
| --- | ---: | ---: |
| mg4_cfbind_obs_g015_v3 | 1fc51441ba4cede7bcee6043113d8cd7adcee611ea034741acd5bdb9d89a88da | 6d22972ef9af64211a5f072f35b1b74fb6914f6969480875d63d9448a4adc711 |
| mg4_sonly_ont_v2 | d670a90e6d2cbfd1168fec64f3d8c5d56e7b67540e43a88a9d350a651a756c1d | 2efc7ed2692923e57e04949b8cd665aa50d71b1636896f6f67892eec03925315 |

## Verify the outcome-only path and three training streams · 2026-12-23T05:18:31Z

Three 600-update MedGemma runs use observation-conditioned binding at 0.015, a margin of 0.30, the detached intact anchor, Smooth L1 beta 0.25 and a unit loss cap. Gamma and the scalar flip coefficient are zero. Calibration, SFT and FiLM are unchanged. Design digest ada0dab5f76ea5d7309656960d4c25ab7941c0a9c66214fbbe8e9003b854c2f8.

The 41 focused tests verify zero additional process gradient in the first cell, unchanged cited and placebo assignments on fixed trajectories, bitwise binding replay, the comparison graph and sample SD. The ACL regression suite passed 1,909 tests. The 2027 ablation reproduces the locked prompt stream. The other two runs have distinct prompt and rollout draws. Outcome and S-Only Ont comparisons use the 2027 controls in every run. The ablation also has a paired comparison against the full 2027 model. All intervals use 10,000 case resamples.

## Start mg4_cfbind_obs_noproc_g015_v3 · 2026-12-23T05:18:50Z

The 70-hour guard registered mg4_cfbind_obs_noproc_g015_v3 at 2026-12-23T05:18:48.725553+00:00 with registered training source 06207379d448db674a2a3d3cd6af6e1a89a29c6d. The launch revision is 06207379d448db674a2a3d3cd6af6e1a89a29c6d. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.0, flip coefficient 0.0 and binding coefficient 0.015. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d.
